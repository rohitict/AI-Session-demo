# Agents Design: Shopify Theme Subagents

Design for five Claude Code subagents that run the theme workflow:
**understand → check standard → plan → approve → implement → verify → report**.

This is a design only. No agent files exist yet for these names.

## Assumptions and sources

- **Workflow source.** The request refers to "rule 00", but `.claude/rules/` starts at
  `01-project-governance.md`. The seven steps above are taken from the request. They
  extend the five steps in `.claude/CLAUDE.md` (`development_workflow`): Understand,
  Plan, Implement, Validate, Report.
- **Database.** The request says agents touch no database "other than {}". The list was
  left empty. A Shopify theme has no database, so this design treats it as **no database
  at all**: no agent reads or writes any database.
- **Existing agent file.** `.claude/agents/shopify-theme-reviewer.md` exists but is empty
  (0 bytes), and its name differs from `shopifytheme-reviewer`. This design does not
  change it. Whether to replace or rename it is an open decision for the user.
- **Rules applied.** Governance and approvals come from `.claude/rules/01-project-governance.md`,
  validation from `07-qa-deployment.md`, and coding standards from `02` to `06`.

## Hard limits for every agent

No agent, at any step:

1. **Approves a plan.** Only a person approves (see Section 3).
2. **Commits, pushes, merges, rebases or creates branches** in Git.
3. **Installs modules.** No `npm`, `yarn`, `pnpm`, `pip` or `composer` installs, no Shopify
   app installs, no CDN scripts or libraries added.
4. **Touches a database.** None, in any form.
5. Runs `shopify theme push`, `shopify theme pull` or `shopify theme publish`, or uses
   `--allow-live` or `--publish`.
6. Edits `.claude/`, `.git/`, `.shopify/`, `.env` or any credentials file.
7. Claims a check passed that it did not run in this session.

---

## Section 1: Roster

| Name | Job in one line | When to delegate | Inputs | Output | Read-only or write | Write scope | Tools |
|---|---|---|---|---|---|---|---|
| `shopifytheme-analyst` | Turns a request into a clear task brief grounded in the existing theme code. | At the start of every task, before any standard check or plan. | The user's request; `.claude/PROJECT.md`; the theme folders (`assets/`, `blocks/`, `config/`, `layout/`, `locales/`, `sections/`, `snippets/`, `templates/`); `git status` and `git log`. | **Task brief:** requirements, affected files, existing sections, blocks and snippets to reuse, dependencies, assumptions, open questions. | Read-only | None | Read, Grep, Glob, Bash (read-only: `ls`, `git status`, `git log`, `git diff`) |
| `shopifytheme-reviewer` | Checks work against the project standards: the brief before planning, and the finished change before the report. | (1) After the analyst, to check the brief against the rules. (2) After the tester, to review the diff and write the final report. | (1) The task brief and `.claude/rules/01` to `07`, `.claude/CLAUDE.md`. (2) The approved plan, the developer's change set, the tester's validation results, `git diff`. | (1) **Standards check:** rules that apply to each affected file, actions that need approval under rule 01, conflicts between sources, risks and blockers. (2) **Final report** in the rule 01 `report_format`. | Read-only | None | Read, Grep, Glob, Bash (read-only: `git diff`, `git status`, `shopify theme check`) |
| `shopifytheme-planner` | Writes the implementation plan a person can approve or reject. | After the standards check passes with no open blockers. | The task brief and the standards check. | **Implementation plan:** files to create or modify with a reason each, the change per file, new or changed section, block and setting IDs, merchant-data impact, risks, test plan, and the list of approvals needed. | Read-only | None | Read, Grep, Glob |
| `shopifytheme-developer` | Implements the approved plan and nothing else. | Only after a person has approved the plan (Gate G2) and any gated actions in it (Gate G3). | The approved plan with the person's approvals. | **Change set:** files created and modified, a one-line reason each, a summary of the diff, its own Theme Check output, and any deviation from the plan. | Write | Only the files listed in the approved plan, inside `assets/`, `blocks/`, `layout/`, `locales/`, `sections/`, `snippets/`, `templates/`. `config/settings_schema.json` only if the plan says so and nothing is removed or renamed. `config/settings_data.json` only with explicit approval. No deletes or renames without approval. | Read, Grep, Glob, Edit, Write, Bash (`shopify theme check`, JSON validation only) |
| `shopifytheme-tester` | Verifies the change set against the plan's test plan and rule 07, and records real results. | After the developer hands over a change set. | The change set, the test plan from the approved plan, and the store name for `shopify theme dev` if the user gave one. | **Validation results:** each check as passed, failed (with output) or not run (with reason). Covers Theme Check, JSON validity, setting blank and filled, 375/768/1024/1440/1920 px, console errors, keyboard use, Theme Editor reload, Lighthouse scores. | Read-only | None in the repository | Read, Grep, Glob, Bash (`shopify theme check`, JSON validation, `shopify theme dev` in the background against a development theme only), Chrome browser tools |

---

## Section 2: Handoffs

In order. Each arrow is one handoff, and each one carries exactly the artifact named.

| # | From | To | What is passed |
|---|---|---|---|
| 1 | User | `shopifytheme-analyst` | The task request. |
| 2 | `shopifytheme-analyst` | `shopifytheme-reviewer` | **Task brief:** requirements, affected files and dependencies, existing components to reuse (rule 01 `reuse_before_create`), assumptions, open questions. |
| 3 | `shopifytheme-reviewer` | `shopifytheme-planner` | **Standards check:** the brief plus the rules that apply to each file, every action that needs approval under rule 01, conflicts found, risks and blockers. |
| 4 | `shopifytheme-planner` | Person (Gates G2 and G3) | **Implementation plan:** files to change and why, change per file, setting and ID impact, risks, test plan, approvals needed. |
| 5 | Person | `shopifytheme-developer` | **Approved plan:** the plan marked approved, plus a yes or no for each gated action in it. |
| 6 | `shopifytheme-developer` | `shopifytheme-tester` | **Change set:** files created and modified, diff summary, the developer's Theme Check output, any deviation from the plan. |
| 7 | `shopifytheme-tester` | `shopifytheme-reviewer` | **Validation results:** every check with its real result and evidence, plus the change set unchanged. |
| 8 | `shopifytheme-reviewer` | Person | **Final report** in the rule 01 format: summary, files created, files modified, Theme Editor impact, validation, open issues, approval needed. |

**Return paths**

- **Tester finds a failure** inside the approved scope: the results go back to the
  developer (step 6 again). The tester never fixes code.
- **A fix needs files or changes outside the approved plan:** the work goes back to the
  planner, and the new plan goes to a person again (Gate G4).
- **Analyst or reviewer finds an ambiguity or a conflict between sources:** the work stops
  and the question goes to a person (Gate G1).
- **Any agent finds an unrelated bug:** it is recorded in the final report under open
  issues and is not fixed (rule 01 `change_scope`).

---

## Section 3: Human gates

Work stops at each gate until a person answers. No agent can pass a gate for itself.

| Gate | When it is reached | Raised by | What the person decides | Source |
|---|---|---|---|---|
| G1: Clarify | A requirement is ambiguous, or two sources conflict (user, `PROJECT.md`, rules, `CLAUDE.md`). | Analyst or reviewer | The intended requirement, or which source wins. | Rule 01 `precedence`, `change_scope` |
| G2: Plan approval | The plan is ready. Always reached, on every task. | Planner | Approve, reject or change the plan. The developer starts only after approval. | Request; `CLAUDE.md` workflow |
| G3: Gated actions | The plan includes any of: deleting or renaming a section, block, snippet, template, asset or locale file; renaming or removing a section, block or setting ID; removing or renaming a setting in `config/settings_schema.json`; editing `config/settings_data.json`; adding a library, CDN script, font service or other dependency; adding tracking or analytics; changing the CSS breakpoints; pulling `templates/*.json` before editing merchant-owned templates. | Planner, listed in the plan | A separate yes or no for each action. | Rules 01, 04, 05, 06 |
| G4: Scope change | During implement or verify, the work needs a file or change not in the approved plan. | Developer or tester, through the planner | Approve the revised plan, or stop. | Rule 01 `change_scope` |
| G5: Deploy to a store | After the report, if the change should go to a Shopify store with `shopify theme push` (any flags) or `shopify theme pull`. | Reviewer, in "approval needed" | The exact command and a confirmed non-live theme ID. `--nodelete` is used unless the person says otherwise. | Rules 01, 07 |
| G6: Publish | Any request to make a theme live with `shopify theme publish`. | Reviewer, in "approval needed" | Explicit approval for that specific theme. `--allow-live` and `--publish` are never used. | Rules 01, 07 |
| G7: Git | After the report, if the work should be committed, pushed, merged or branched. | Reviewer, in "approval needed" | Whether to commit and push, and to which branch. The person, or the main session with their approval, does it. No subagent does. | Rule 01, rule 07 `git` |

---

## Section 4: Ownership check

Each workflow step has exactly one owner.

| Step | Owner | What the owner produces | Done when |
|---|---|---|---|
| 1. Understand | `shopifytheme-analyst` | Task brief | Requirements, affected files and reusable components are listed, and open questions are answered (G1) or there are none. |
| 2. Check standard | `shopifytheme-reviewer` | Standards check | Every affected file is mapped to its rules, gated actions are listed, and no conflict is unresolved. |
| 3. Plan | `shopifytheme-planner` | Implementation plan | The plan lists files, changes, ID impact, risks, test plan and approvals needed. |
| 4. Approve | **A person (no agent)** | Approval or rejection (G2, G3) | The person has approved the plan and answered each gated action. |
| 5. Implement | `shopifytheme-developer` | Change set | Only approved files are changed and the developer's Theme Check run shows no errors. |
| 6. Verify | `shopifytheme-tester` | Validation results | Every check in the test plan and rule 07 is marked passed, failed with output, or not run with a reason. |
| 7. Report | `shopifytheme-reviewer` | Final report | The report follows the rule 01 format and lists every pending approval (G5, G6, G7). |

**Coverage**

| Agent | Steps owned |
|---|---|
| `shopifytheme-analyst` | 1. Understand |
| `shopifytheme-reviewer` | 2. Check standard; 7. Report |
| `shopifytheme-planner` | 3. Plan |
| `shopifytheme-developer` | 5. Implement |
| `shopifytheme-tester` | 6. Verify |
| Person | 4. Approve |

- Every step has exactly one owner, and every agent owns at least one step.
- Only `shopifytheme-developer` writes to the repository, and only after Step 4.
- Step 4 has no agent owner by design: no agent approves a plan.
