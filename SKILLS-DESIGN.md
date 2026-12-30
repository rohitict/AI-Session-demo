# Skills Design: Shopify Theme Skills

Design for five skills that the subagents in `.claude/agents/` load when they need them.
A skill is a reusable procedure. It adds a method to an agent's step. It never adds a
permission, a tool or a write scope the agent does not already have.

This is a design only. `.claude/skills/` is empty, and no skill file exists yet.

## Assumptions and open items

- **Rules 00 to 09.** The request says skills follow rules 00 to 09. `.claude/rules/` holds
  only `01` to `07`. This design points only to rules that exist. Rules 00, 08 and 09 are
  not cited. UNCERTAIN: confirm whether 00, 08 and 09 are still to be written.
- **`{shopify_theme}`.** The placeholder was left unfilled. This design reads it as the
  theme folders at the repository root (`assets/`, `blocks/`, `config/`, `layout/`,
  `locales/`, `sections/`, `snippets/`, `templates/`) plus `tests/`. That is the same area
  the agents may already write to. None of these folders exist yet. UNCERTAIN: confirm.
- **Odoo names.** `module-scaffold`, `access-rights` and `view-inherit` are Odoo terms.
  The names are kept as given and mapped to Shopify like this:
  - module → one section or one theme block, with its locale keys and its own assets;
  - access rights → who may write which path, which actions need approval, and what
    storefront content is shown only to some customers;
  - view inheritance → extending an existing section, block, snippet or template instead
    of copying it.
  UNCERTAIN: confirm the mapping.
- **Loading.** A skill would live in `.claude/skills/<name>/SKILL.md`, with `name` and
  `description` in its frontmatter. Agents load skills automatically by matching that
  description. A skill made manual only gets `disable-model-invocation: true`. None of
  the five agent files has a `skills` key or the `Skill` tool on its `tools` line.
  UNVERIFIED: whether a subagent with these `tools` lines can load a skill at all. Test
  this before the skills are built. Changing the agent files is outside this task.
- **Step 2, Check standard.** `AGENTS-DESIGN.md` gives this step to the reviewer. The
  agent files give it to the analyst (its description says it "checks what standard
  Shopify and this theme already provide"), and the reviewer runs only at step 7.
  Section 2 follows the agent files.

## Rules every skill follows

1. **It points to rules and never restates them.** Each skill cites the rule number (for
   example "rule 03, presets") and leaves the rule text in `.claude/rules/`.
2. **It writes only inside `{shopify_theme}`, or nowhere.** Three skills write nowhere.
3. **It narrows and never widens.** Where a skill and its agent differ, the stricter one
   wins. A read-only agent stays read-only while it uses a skill.
4. **It keeps the human gates.** No skill approves a plan, commits, pushes, installs
   anything, touches a database, or runs `shopify theme push`, `pull` or `publish`
   (rules 01 and 07, `AGENTS-DESIGN.md` hard limits).
5. **It does not guess.** When an input is missing, the skill writes UNCERTAIN and asks.

---

## Section 1: Skills

| Name | Procedure in one line | Auto or manual only | Used by which agent | Inputs | Output | Supporting files | Writes where |
|---|---|---|---|---|---|---|---|
| `shopifytheme-standard-search` | Before anything new is built, check native Shopify features, then the theme's settings, sections, blocks, snippets, templates and locale keys, for what already meets the requirement. | Auto | `shopifytheme-analyst` (main user); `shopifytheme-planner` (re-check before choosing an approach) | The requirement in plain words; the Shopify objects involved; the theme folders; rule 01 `reuse_before_create`. | A **Standard found** list: each hit as `path - what it already does`, plus any native Shopify feature that covers it. If nothing is found: `None found. Searched: <folders>`. | `search-order.md`: the order to search, from native feature to theme setting, section, block, snippet, template and locale. `native-features.md`: Shopify features often rebuilt by mistake (for example metafield dynamic sources, app blocks, predictive search, filters, product recommendations, selling plans). `report-template.md`: matches the analyst's "Standard Shopify found" block. | Nowhere (read-only) |
| `shopifytheme-module-scaffold` | Create the starting files for one new section or theme block that an approved plan lists: the Liquid file with its schema and preset, its locale keys, and its own CSS or JS file only if the plan lists one. | **Manual only.** A person types `/shopifytheme-module-scaffold <name> <section\|block>`. Frontmatter sets `disable-model-invocation: true`, so no agent loads it by itself. | `shopifytheme-developer`, in a session a person runs (for example `claude --agent shopifytheme-developer`), after plan approval (gate G2) | The approved plan, which names the component, its type (section or theme block), its setting IDs and its files; the component name. It refuses if the plan is not approved, if the component is not in the plan, or if a target file already exists. | The created files, each listed as `created: <path> - <reason from plan>`, handed to the developer's step 4 (lint). It follows rules 02 (Liquid), 03 (schema, blocks, presets, `@app`), 04 (locales), 05 (CSS) and 06 (JS). | `skeletons/section.liquid`, `skeletons/theme-block.liquid`, `skeletons/component.css`, `skeletons/component.js`: generic placeholders with no store content (rule 01, no hardcoding). `locale-keys.md`: where each new key goes, pointing to rule 04. | Only paths the approved plan lists, inside `sections/` or `blocks/`, `assets/`, `locales/en.default.json` and `locales/en.default.schema.json`. It never overwrites a file. |
| `shopifytheme-access-rights` | Classify every planned or changed path and action: allowed for the agent, gated (needs a person's approval) or blocked. Also mark any change to merchant data or to customer-only storefront content. | Auto | `shopifytheme-planner` (Security, and "Approvals needed" under Risks); `shopifytheme-reviewer` (boundary check) | The plan or the change set; the write scope on each agent's `tools` line and in its Never list in `.claude/agents/`; rule 01 `approval_required_before` and `never`; rule 07 `forbidden_flags`. | An **access table**: `path or action \| allowed / gated (approval needed) / blocked \| rule number \| merchant-data impact (IDs renamed or removed) \| storefront visibility note`. A visibility note warns that hiding content from logged-out or untagged customers controls display only. It is not security, so no private data goes in the theme (rules 01 and 06). | `checklist.md`: the questions to ask of each path and action, each pointing to a rule number or agent file. `output-template.md`: the access table. | Nowhere (read-only) |
| `shopifytheme-view-inherit` | Change an existing section, block, snippet or template by extending it, never by copying it, and keep every existing section, block and setting ID. Ways to extend: a new setting, a `visible_if`, a new block type, a theme block, a snippet parameter, or an alternate `type.suffix.json` template. | Auto | `shopifytheme-planner` (choosing an approach); `shopifytheme-developer` (implementing); `shopifytheme-reviewer` (checking that no file was copied and no ID changed) | The existing file or files to extend; the gap from the brief; for the developer, the approved plan. | **Planner:** the way to extend each file, with the reason and the rule. **Developer:** the edited files, with the IDs kept and the IDs added. **Reviewer:** findings for any copied file or changed ID. | `extension-points.md`: the ways to extend, in order of preference, ending with "new component" (rules 01, 03, 04). `id-safety.md`: checks that existing IDs stay unchanged (rules 01 and 03). | Planner and reviewer: nowhere. Developer: only files the approved plan lists, inside the theme folders. |
| `shopifytheme-test-writer` | Turn the plan's Tests section and rule 07 into test files in `tests/`, run only the commands `facts.md` lists, and record every result word for word. | Auto | `shopifytheme-tester` | The approved plan's Tests section; the change set and the changed files; the test commands in `facts.md` (today only `shopify theme check`, plus `python3 -m json.tool` per the tester agent). | Test files in `tests/`, and rows for the tester's Results table: `PASSED / FAILED / ERROR / SKIPPED / NOT RUN` with evidence. Checks no command can run (browser widths, Theme Editor reload, keyboard use) are written as manual checks and marked NOT RUN until a person or a browser session runs them. | `test-case-template.md`: one test per file. `check-map.md`: maps each change type to rule 07 `validation_by_change_type`, plus security checks from rule 02 (escaping) and rule 06 (no unsafe `innerHTML`, no secrets). `manual-check-template.md`: browser and Theme Editor checks. | `tests/` only |

---

## Section 2: Agent steps each skill serves

Step numbers are the numbered Steps in each agent file in `.claude/agents/`. Workflow
steps are from `AGENTS-DESIGN.md`: 1 Understand, 3 Plan, 4 Approve, 5 Implement,
6 Verify, 7 Report.

| Agent | Agent step | Workflow step | Skill | What the skill does at that step |
|---|---|---|---|---|
| `shopifytheme-analyst` | 2. List the Shopify objects involved | 1 Understand | `shopifytheme-standard-search` | `native-features.md` shows which native feature each object already offers. |
| `shopifytheme-analyst` | 3. Search the theme folders | 1 Understand | `shopifytheme-standard-search` | Runs the search in `search-order.md` and fills "Standard Shopify found". |
| `shopifytheme-analyst` | 4. State the gap | 1 Understand | `shopifytheme-standard-search` | The search's output is the "already exists" side of the gap. |
| `shopifytheme-planner` | 2. Choose one approach | 3 Plan | `shopifytheme-standard-search`, `shopifytheme-view-inherit` | Re-checks that nothing covers the requirement, then picks the first way to extend that works. "New component" is the last choice. |
| `shopifytheme-planner` | 3. List every file | 3 Plan | `shopifytheme-view-inherit`, `shopifytheme-access-rights` | Each file is marked "extend" or "create", and each path is checked against the developer's write scope. |
| `shopifytheme-planner` | 4. Data model, views, security, tests | 3 Plan | `shopifytheme-access-rights` | Fills Security: merchant-data impact and storefront visibility notes. |
| `shopifytheme-planner` | 5. Risks and approvals | 3 Plan | `shopifytheme-access-rights` | Every gated action goes into "Approvals needed", with its rule number. |
| *Person* | *Approve (gates G2, G3)* | 4 Approve | none | No skill serves this step. Only a person approves. |
| `shopifytheme-developer` | 1. Check the plan carries approval | 5 Implement | `shopifytheme-module-scaffold` (manual) | If a person typed the command, the skill checks approval itself and refuses without it. |
| `shopifytheme-developer` | 2. Change only the listed files | 5 Implement | `shopifytheme-view-inherit` (auto); `shopifytheme-module-scaffold` (manual only) | Edits existing files without copying them or changing IDs. A new section or block is scaffolded only when a person types the command. Otherwise the developer writes it by hand from the plan. |
| `shopifytheme-developer` | 4. Lint every changed file | 5 Implement | none | The scaffold's files go into this step like any other change. |
| `shopifytheme-tester` | 2. Write tests in `tests/` | 6 Verify | `shopifytheme-test-writer` | Builds the tests from the plan and `check-map.md`, including the security checks. |
| `shopifytheme-tester` | 3. Run only the `facts.md` commands | 6 Verify | `shopifytheme-test-writer` | Runs the listed commands. Anything else is written UNCERTAIN, or as a manual check. |
| `shopifytheme-tester` | 4. Report every result | 6 Verify | `shopifytheme-test-writer` | Fills the Results table and pastes failures exactly as they appear. |
| `shopifytheme-reviewer` | 2. Boundary check | 7 Report | `shopifytheme-access-rights` | Every changed path is classified. Blocked or unapproved gated items become BLOCK. |
| `shopifytheme-reviewer` | 3. Check each file against the rules | 7 Report | `shopifytheme-view-inherit` | `id-safety.md` finds copied files and changed IDs, as BLOCK or FIX with the rule number. |

### Coverage

| Skill | Agents | Workflow steps |
|---|---|---|
| `shopifytheme-standard-search` | analyst, planner | 1, 3 |
| `shopifytheme-module-scaffold` | developer, only when a person types it | 5 |
| `shopifytheme-access-rights` | planner, reviewer | 3, 7 |
| `shopifytheme-view-inherit` | planner, developer, reviewer | 3, 5, 7 |
| `shopifytheme-test-writer` | tester | 6 |

| Agent | Skills it uses |
|---|---|
| `shopifytheme-analyst` | standard-search |
| `shopifytheme-planner` | standard-search, view-inherit, access-rights |
| `shopifytheme-developer` | view-inherit; module-scaffold (manual only) |
| `shopifytheme-tester` | test-writer |
| `shopifytheme-reviewer` | access-rights, view-inherit |

- Every skill serves at least one agent step, and every agent uses at least one skill.
- Only three skills write: module-scaffold and view-inherit (developer only, inside the
  theme folders) and test-writer (`tests/` only). The other two write nowhere.
- `shopifytheme-module-scaffold` is the only manual skill. No agent step triggers it.
- Step 4, Approve, has no skill by design.
