---
name: shopifytheme-access-rights
description: Decide who may read, write, create or delete each planned or changed theme file and which actions need a person's approval, whenever a plan adds a file or changes which agent touches it.
---

## When to use

Decide, for every planned or changed file and action, who may read, write, create or
delete it, and whether it needs a person's approval. In this theme the "groups" are
the five agents plus the person, the "access rights" are each agent's write scope, and
the "record rules" are the approval and merchant-data rules. This skill reads only.
It writes nowhere: its table goes into the agent's own output.

- `shopifytheme-planner`, steps 3 to 5: list the files, fill Security, list
  "Approvals needed".
- `shopifytheme-developer`, step 2: confirm each path is allowed or approved
  before writing it.
- `shopifytheme-reviewer`, step 2: the boundary check.
- Whenever a plan adds a file (the theme's "model is created"), or the agent that
  will touch a file changes (its "users change").
- Not for storefront visibility, meaning which customers see which content. That is
  outside this skill.

## Inputs

- The plan (planner) or the change set and test report (reviewer).
- The agent files in `.claude/agents/`. Each agent's `tools` line, Steps and Never
  list are its access rights. If they differ from `reference.md`, the agent file
  wins.
- Rule 01 (`approval_required_before`, `never`, `change_scope`), rule 03 (stable
  setting IDs), rule 04 (merchant-owned templates and `settings_data.json`) and
  rule 07 (`forbidden_flags`, `git`).
- UNCERTAIN: the request pointed to rule 06 for access rights. Rule 06 is the
  JavaScript rule, so this skill uses only its `security` part, in step 5. Access
  rights come from rule 01 and the agent files.
- Open `reference.md` (beside this file) at step 2. It holds the access table's
  column order, the row ID pattern, the approval record template and the agent scope
  summary.

## Steps

1. **List what has no access decision yet.** Collect every path to be created,
   changed, deleted or renamed, and every action (for example `shopify theme push`, a
   new library, an edit to `config/settings_data.json`). Mark each one that has no
   row in the plan's Files or "Approvals needed", or in the reviewer's boundary check.

2. **Write one access row per path and agent.** Open `reference.md`. For each path,
   write a row for every agent that will touch it, with read, write, create and
   delete set to yes or no, and one decision:
   - **allowed**: inside that agent's scope, and no rule 01 approval applies;
   - **gated**: allowed only after a person's yes. Name the rule 01
     `approval_required_before` item;
   - **blocked**: outside every agent's scope, or a rule 01 `never` or rule 07
     `forbidden_flags` item. No approval unlocks it.
   Delete or rename is gated by default (rule 01).

3. **Apply the multi-store rules** (the theme's "multi-company record rules"). This
   is a reusable multi-store theme (rule 01). For each path, flag:
   - store-specific content, as rule 01 `never` defines it. This is blocked;
   - renamed or removed section, block or setting IDs, which lose merchant data
     (rules 01 and 03). This is gated;
   - edits to `templates/*.json` or `config/settings_data.json`, which are merchant
     content (rule 04). These are gated, and need a pull approved first.
   Write an approval record for each gated item, using the template in
   `reference.md`.

4. **Check that approvals come first** (the theme's "security files load first").
   Every gated item must appear in the plan's "Approvals needed", and must have a
   person's yes before `shopifytheme-developer` starts (gates G2 and G3 in
   `AGENTS-DESIGN.md`). For the reviewer: a gated change made without a recorded yes
   is BLOCK.

5. **List the security tests `shopifytheme-tester` must write:**
   - the changed files match the plan's list, and nothing outside it changed
     (rule 01);
   - output is escaped (rule 02, `escaping_and_security`);
   - changed scripts follow rule 06 `security`;
   - no store-specific content in changed files (rule 01);
   - no section, block or setting ID was renamed or removed without approval (rules 01
     and 03).

## Output

```markdown
## Access rights
| ID | Path or action | Agent | R | W | C | D | Decision | Rule | Merchant data |
|---|---|---|---|---|---|---|---|---|---|
| access_<path_slug>_<agent> | <path> | <agent> | yes/no | yes/no | yes/no | yes/no | allowed / gated / blocked | <01-07> | <IDs or None> |

## Approval records
- <one record per gated item, from reference.md>

## Approvals first
- <PASSED / BLOCK: gated item without a recorded yes>

## Security tests for shopifytheme-tester
- <test> - <rule>
```

## Checks

- Every path and action from step 1 has at least one access row.
- Every gated row names its rule 01 item, and has an approval record.
- No row is allowed for every agent unless a written reason sits beside it.
- Every decision matches the agent file. Where `reference.md` disagrees, the agent
  file was used.
- No file was created, edited or deleted.

## Never

- Never mark a path allowed for every agent, or a gated action allowed, without a
  written reason and the rule it rests on.
- Never change an agent's `tools` line, write scope or Never list (the theme's
  "users in groups"), and never record a yes on a person's behalf.
- Never approve a plan or a gated action. Only a person does.
- Never edit, create or delete any file. This skill writes nowhere.
- Never install modules, commit, push, or touch any database (`{No_database}`: none
  in this theme).
