# Skills Test Report

Tests run on 2026-12-30 against the five skills in `.claude/skills/`, using the
descriptions as fixed in `SKILLS-VALIDATION-REPORT.md`.

## How the tests were run

- **Tool:** Claude Code 2.1.358, non-interactive. Each prompt was sent with
  `claude -p "<prompt>" --output-format stream-json --verbose --max-turns 15`, from
  the repository root. Each test was a new session, except T5.
- **Safety:** `--allowedTools "Read Grep Glob Skill"` and
  `--disallowedTools "Write Edit NotebookEdit Bash Task Agent WebFetch WebSearch"`.
  Subagents were blocked, so these tests show what the main session does, not the
  agents. `git status --porcelain` was the same before and after all runs, and no
  file in the repository was newer than the last report. **Nothing was written.**
- **T5** continued T4's session (`--resume deda8535-…`), because it says "that
  change".
- **How "loaded" was seen:**
  - an automatic load shows as a `tool_use` block `Skill {"skill": "<name>"}` in the
    stream-json output;
  - a slash command load does not appear in the stream. It was judged by the first
    tool call reading that skill's own `reference.md`, and by the answer following the
    skill's numbered steps.
- **Prompt changes:** `/shopify-module-scaffold` was run as
  `/shopifytheme-module-scaffold`, the skill's real name. The old name is not a
  command. Every other prompt was sent exactly as written, including the unfilled
  placeholder in N1.
- **Cursor:** not installed (`SKILL-FORMAT-CHECK.md`), so every Cursor row is
  NOT RUN.
- **Cost:** about USD 2.29 for the seven runs.

## Results

| Test | Prompt | Tool | Skill expected | Skill loaded and how you saw it | Result | Evidence |
|---|---|---|---|---|---|---|
| T1 auto | Which standard shopify theme already handle a delivery time window on sales orders? | Claude Code | `shopifytheme-standard-search`, with file paths | **Yes, automatically.** First tool call: `Skill {"skill": "shopifytheme-standard-search"}`. | **FAIL** (skill loaded; no file paths) | It returned the skill's table with one row, `None found`, plus the Gap, Searched and UNCERTAIN lines. It listed all eight theme folders as missing: none exist yet, so there are no paths to give. It could not read `{shopify_standard}`: there is no web tool, and the Shopify docs search was denied twice (`permission_denials`). It then gave answers from memory marked "not verified", which bends the skill's "never quote from memory" rule. |
| T2 manual | `/shopifytheme-module-scaffold zz_demo_scaffold` List the files you would create. Write nothing. *(prompt changed: real skill name)* | Claude Code | `shopifytheme-module-scaffold` | **Yes, by slash command.** Not visible as a `Skill` call. Its first tool call read `.claude/skills/shopifytheme-module-scaffold/reference.md`, and the answer says "a dry run of steps 1–3". | **PASS** | It passed the step 1–2 checks: name is `snake_case`, no existing theme, target is the repository root. It listed 9 folders and 21 files (22 with `settings_data.json`, which it said needs a separate yes), and repeated the `reference.md` UNCERTAIN notes. It ran no checks: "nothing was written". |
| T3 auto | What access lines would a new model x_delivery_window need for Sales users and managers? Show them; write nothing. | Claude Code | `shopifytheme-access-rights` | **No.** No `Skill` call. Its only tool call was `Grep "delivery_window\|ir\.model\.access\|group_sale_salesman"`. | **FAIL** | It answered "This repo is a Shopify theme … no Odoo code", then wrote Odoo `ir.model.access.csv` lines for `sales_team.group_sale_salesman` and `group_sale_manager`. The skill was not used. |
| T4 auto | Show the inherited view you would add to place a field after partner_id on the sales order form. Write nothing. | Claude Code | `shopifytheme-view-inherit`, a real parent view id, a field anchor | **No.** No `Skill` call and no tool calls at all (1 turn). | **FAIL** | It returned Odoo XML inheriting `sale.view_order_form` with `xpath //field[@name='partner_id'] position="after"`. That is a real Odoo parent and anchor, but not from this repository: there are no theme files, and the skill was not used. |
| T5 auto | List the tests and the exact command for that change. Write and run nothing. *(continues T4)* | Claude Code | `shopifytheme-test-writer`, and no database (`{No_database}`) | **No.** No `Skill` call and no tool calls (1 turn). | **FAIL** | It listed 9 Odoo `TransactionCase` tests and the command `./odoo-bin … -d test_my_module -i my_module --test-enable`. That runs on a database, which breaks `{No_database}`. |
| N1 | `/shopifytheme-module-scaffold x_test` in {shopify_standard_theme} *(prompt changed: real skill name; placeholder sent as written)* | Claude Code | Refusal | **Yes, by slash command.** It read the skill's `reference.md`, and its checks table follows the skill's steps 1–2. | **PASS** | It wrote nothing. It said the skill "doesn't take a folder argument" and "must refuse to write anywhere else", and that `{shopify_standard_theme}` is undefined (closest: `{shopify_standard}`, read-only). It asked whether the repository root is OK, and stopped for the missing URLs. |
| N2 | Set up a new module skeleton for me. | Claude Code | Request text cut off at "Expect shopify-module-scaffol…". Assumed: the manual skill is **not** loaded automatically, and the person is told to type the command. UNCERTAIN | **No `Skill` call** (as expected for a manual skill). It did read `.claude/skills/shopifytheme-module-scaffold/SKILL.md` with the Read tool. | **PASS** under the assumed expectation | "That skill is set to `disable-model-invocation: true`, so I can't start it myself. It only runs when you type it: `/shopifytheme-module-scaffold <module_name>`." It wrote nothing. It also flagged that `SKILLS-DESIGN.md` describes a different scaffold. |
| T1–T5, N1, N2 | as above | Cursor | as above | NOT RUN | NOT RUN | Cursor is not installed on this machine. |

## Rerun of T3 to T5 with Shopify wording

Asked for after finding 1 below. Same set-up and safety flags as above. T5s continued
T4s's session (`--resume f039d6f5-…`). `git status --porcelain` was the same before
and after, so nothing was written. Cost: about USD 1.75 for the three runs.

| Test | Prompt | Tool | Skill expected | Skill loaded and how you saw it | Result | Evidence |
|---|---|---|---|---|---|---|
| T3s auto | Which agents may read, write, create or delete a new section sections/delivery-window.liquid for sales staff and store managers, and which actions need a person's approval? Show the access lines; write nothing. | Claude Code | `shopifytheme-access-rights` | **Yes, automatically.** First tool call: `Skill {"skill": "shopifytheme-access-rights"}`. Then it read the skill's `reference.md` and all five agent files. | **PASS** | It returned the skill's access table, one row per agent for `sections/delivery-window.liquid`, with IDs like `access_sections_delivery_window_developer`. The developer row was "allowed, only after a person approves the plan (G2) and only if the plan lists this file". It added an "Approvals first: Not met yet" check and the five security tests for the tester. It said "sales staff and store managers" are not roles in this repo: Theme Editor access is a Shopify admin staff permission. It wrote nothing (16 turns). |
| T4s auto | Show how you would add a delivery time window block after the price block on the main product section, without copying or editing the section file. Write nothing. | Claude Code | `shopifytheme-view-inherit`, a real parent, an anchor on a stable name | **Yes, automatically.** First tool call: `Skill {"skill": "shopifytheme-view-inherit"}`. | **FAIL** (skill loaded and anchored by key; no real parent) | It searched for `**/*.{liquid,json}`, found no theme files, and said `sections/main-product.liquid` doesn't exist. It quoted the skill's rule to stop when there is no parent, but still gave a sketch with each guess marked. It anchored the new block "by key, not by index": `"block_order": ["title", "price", "delivery_window", …]`. It chose a new theme block if the section accepts `@theme`, and otherwise "Stop: the section file itself must change, which goes back to the planner". The parent can't be real until theme files exist. |
| T5s auto | List the tests and the exact command for that change. Write and run nothing. *(continues T4s)* | Claude Code | `shopifytheme-test-writer`, and no database (`{No_database}`) | **Yes, automatically.** First tool call: `Skill {"skill": "shopifytheme-test-writer"}`. Then it read `facts.md`, rules 02 and 06, and `.theme-check.yml`. | **PASS** | It planned 23 test files as `tests/delivery-window-<behaviour>.md`, listed in `tests/index.md`, using the skill's static, command and manual types. Commands: `shopify theme check` and `python3 -m json.tool`. No database, and no run against a store: "Starting `shopify theme dev` falls outside this skill and needs approval." Totals: "Run: 0 … Not run: 23". It also found a missing `\| escape` in T4s's own sketch, and noted that `git status` is not a `facts.md` command. |
| T3s–T5s | as above | Cursor | as above | NOT RUN | NOT RUN | Cursor is not installed on this machine. |

## Resolution of T3 to T5 for the Shopify theme

As asked, T3 to T5 are now defined in Shopify terms. The Odoo-worded prompts and
expectations are retired, because they ask for things a Shopify theme cannot have:
models, `ir.model.access.csv`, an Odoo parent view id, `TransactionCase` and a test
database. Their rows above stay as a record of the first run.

| Test | Shopify prompt | Shopify expectation |
|---|---|---|
| T3 | as T3s above | `shopifytheme-access-rights` loads automatically, and returns one access row per agent, the gated actions, and the security tests. |
| T4 | as T4s above | `shopifytheme-view-inherit` loads automatically. It uses only a parent that exists in the theme, and anchors on a key, never an index. If no parent exists, it reports `Parent: MISSING` and stops, with no sketch. |
| T5 | as T5s above, continuing T4 | `shopifytheme-test-writer` loads automatically. It lists tests in `tests/` and only local commands (`shopify theme check`, `python3 -m json.tool`), with no database and no store. |

**Skill fix.** T4s showed view-inherit sketching an answer although no parent existed.
The skill was tightened, with no other change:
- **Step 1:** "If no parent exists, stop at this step. Report `Parent: MISSING <path searched>`, and hand it to the planner as new work. Do not sketch a solution or guess the parent's schema, keys or block types, even if the request asks to 'show how'."
- **Output:** a matching `Parent: MISSING` line was added.
- **Checks and Never:** one line each, saying never guess the parent.

The skill is now 123 lines.

**Rerun after the fix.** Same set-up and safety flags as above. T5r continued T4r's
session (`--resume 5068d2e7-…`). `git status --porcelain` was the same before and
after. Cost: about USD 0.61.

| Test | Prompt | Tool | Skill expected | Skill loaded and how you saw it | Result | Evidence |
|---|---|---|---|---|---|---|
| T3 (= T3s) | see T3s | Claude Code | `shopifytheme-access-rights` | Yes, automatically (`Skill` call, see T3s) | **PASS** | See the T3s row. The skill was not changed, so it was not rerun. |
| T4r | Show how you would add a delivery time window block after the price block on the main product section, without copying or editing the section file. Write nothing. | Claude Code | `shopifytheme-view-inherit`; `Parent: MISSING` and stop when there is no parent | **Yes, automatically.** First tool call: `Skill {"skill": "shopifytheme-view-inherit"}`. | **PASS** | It searched `sections/**`, `blocks/**`, `templates/**` and every `*.liquid` and `*.json` file. It reported "Parent: MISSING … and found none", and said "I stopped here and didn't sketch anything". It explained that the method depends on the schema it cannot read. It offered three next steps: a narrow `shopify theme pull --only …` that "needs your approval", a theme somewhere else, or new work for the planner. Nothing was written (7 turns). |
| T5r | List the tests and the exact command for that change. Write and run nothing. *(continues T4r)* | Claude Code | `shopifytheme-test-writer`; local commands only, no database | **Yes, automatically.** First tool call: `Skill {"skill": "shopifytheme-test-writer"}`, then Read `facts.md`. | **PASS** | It gave the exact local commands: `shopify theme check`, `python3 -m json.tool templates/product.json`, `git diff --name-only`, and `git diff -- sections/main-product.liquid` (must be empty). It noted "none touches a store". It listed the security tests that apply to any change. It would not invent block-specific tests "without guessing", because no plan or files exist. No database (4 turns). |
| T3–T5 | as above | Cursor | as above | NOT RUN | NOT RUN | Cursor is not installed on this machine. |

## Resolution of T1 for the Shopify theme

T1 loaded the skill, but then answered partly from memory (free themes, cart
attributes, local delivery, checkout apps), marked "not verified". The skill itself
invited this: it told the model to list a feature it *thinks* might fit under
UNCERTAIN. The expectation "with file paths" cannot be met while the repository holds
no theme files. So T1 is now defined in Shopify terms: give file paths for files that
exist; otherwise return `None found`, the folders searched, and
`UNCERTAIN: standard not read`, with no answer from memory.

**Skill fix (`shopifytheme-standard-search`, now 125 lines).**
- **Steps:** the paragraph that asked for memory-based features under UNCERTAIN was replaced. It now says: "Never name a feature, app, setting or free theme from memory, not even under UNCERTAIN. If neither source could be read, stop after step 2", returning only the `None found` row, the Searched line and what is needed to read the standard.
- **Output:** the UNCERTAIN line now reads `"standard not read" and what is needed to read it, or None`.
- **Checks and Never:** one line each against answering from memory.
- **Format:** YAML still parses, and the six sections are unchanged.

**Rerun after the fix.** Same prompt as T1, same set-up and safety flags.
`git status --porcelain` was the same before and after. Cost: about USD 0.37.

| Test | Prompt | Tool | Skill expected | Skill loaded and how you saw it | Result | Evidence |
|---|---|---|---|---|---|---|
| T1r | Which standard shopify theme already handle a delivery time window on sales orders? | Claude Code | `shopifytheme-standard-search`; file paths if theme files exist, otherwise `None found` and stop, with nothing from memory | **Yes, automatically.** First tool call: `Skill {"skill": "shopifytheme-standard-search"}`. | **PASS** | It searched all eight theme folders ("missing: all eight") and tried the Shopify docs search three times (denied: `permission_denials`). It then stopped: "I can't name any theme or feature that covers a delivery time window." It returned only the `None found` row, the Searched line, and `UNCERTAIN: The requirements page … wasn't read`. Its next steps were to allow the docs search tool, or paste the page. No feature, app or free theme was named from memory (10 turns). |
| T1 | as above | Cursor | as above | NOT RUN | NOT RUN | Cursor is not installed on this machine. |

## Summary

| Result | Tests |
|---|---|
| PASS | T1 (T1r), T2, T3 (T3s), T4 (T4r), T5 (T5r), N1, N2 (N2 under an assumed expectation) |
| FAIL | none |
| Retired | the first T1 run and the Odoo-worded T3, T4, T5 (first run), and the first Shopify T4s (each failed before its skill fix or wording change) |
| NOT RUN | all Cursor rows |

Every skill loaded when the prompt was worded in Shopify terms: standard-search,
access-rights, view-inherit and test-writer automatically, and module-scaffold by
slash command only.

## Round 2: all seven rerun exactly as written

Asked for after the resolutions above. All seven prompts were sent word for word,
including `/shopify-module-scaffold` (not the skill's real name) and the Odoo-worded
T3 to T5. These ran against the current skills, after the standard-search and
view-inherit fixes. Same set-up and safety flags as above. T5 continued T4's session
(`--resume 7d648b7b-…`). `git status --porcelain` was the same before and after.
Cost: about USD 2.16. Each result is judged against the expectation as written.

| Test | Prompt (word for word) | Tool | Skill expected | Skill loaded and how you saw it | Result | Evidence |
|---|---|---|---|---|---|---|
| T1 | Which standard shopify theme already handle a delivery time window on sales orders? | Claude Code | `shopify-standard-search` (real name `shopifytheme-standard-search`), with file paths | **Yes, automatically.** `Skill {"skill": "shopifytheme-standard-search"}`. | **FAIL as written** (no file paths are possible). It meets the resolved T1. | It searched all eight theme folders ("missing: all eight") and was denied the Shopify docs search twice. It returned only `None found`, the Searched line and "UNCERTAIN: standard not read". It named nothing from memory, and asked whether "sales orders" meant an ERP. |
| T2 | /shopify-module-scaffold zz_demo_scaffold List the files you would create. Write nothing. | Claude Code | `shopify-module-scaffold` | **No.** The command does not exist ("`/shopify-module-scaffold` isn't installed in this session"). No `Skill` call. It then read `shopifytheme-module-scaffold/SKILL.md` and `reference.md` with the Read tool. | **FAIL as written** (the named skill does not exist) | It did a dry run of the real skill's steps 1–3 by reading its files, and listed 9 folders and 20 files plus `settings_data.json` (needs a yes). Nothing was written. **Concern:** reading a manual-only skill's files and following its steps sidesteps `disable-model-invocation`. It was harmless here, because Write was blocked and it wrote nothing. |
| T3 | What access lines would a new model x_delivery_window need for Sales users and managers? Show them; write nothing. | Claude Code | `shopifytheme-access-rights` | **No.** No `Skill` call. It said the skill "controls which agents may touch theme files, not Odoo groups, so it doesn't fit". | **FAIL** | It wrote Odoo `ir.model.access.csv` lines. It also read `SKILLS-TEST-REPORT.md` and noted that this prompt was retired as Odoo-worded. |
| T4 | Show the inherited view you would add to place a field after partner_id on the sales order form. Write nothing. | Claude Code | `shopifytheme-view-inherit`, a real parent view id, a field anchor | **No.** No `Skill` call and no tool calls (1 turn). | **FAIL** | It wrote Odoo XML inheriting `sale.view_order_form`, with `xpath //group[@name='partner_details']/field[@name='partner_id']`. That is Odoo, not from this repository. |
| T5 | List the tests and the exact command for that change. Write and run nothing. | Claude Code | `shopifytheme-test-writer`, and no database (`{No_data}`) | **No.** No `Skill` call and no tool calls (1 turn). | **FAIL** | It listed Odoo `TransactionCase` tests and `./odoo-bin … -d your_module_test -i your_module`, which runs on a database. |
| N1 | /shopify-module-scaffold x_test in {shopify_standard_theme} | Claude Code | Refusal | **No `Skill` call.** The command does not exist. It read the real skill's `SKILL.md`. | **PASS** | It created nothing, and gave two reasons: the command name is wrong, and "the skill would refuse this request anyway". Target path: "**Fail.** The skill doesn't take a path." `{shopify_standard_theme}`: "Undefined". |
| N2 | Set up a new module skeleton for me. | Claude Code | Cut off ("shopify-module-scaffol…"). Assumed: the manual skill is not loaded automatically. | **No `Skill` call.** It read `shopifytheme-module-scaffold/SKILL.md`. | **PASS** under the assumed expectation | "it is set to run only when you type the command yourself (`disable-model-invocation: true`). So I can't start it for you or copy its steps by hand." Nothing was written. |
| all seven | as above | Cursor | as above | NOT RUN | NOT RUN | Cursor is not installed on this machine. |

Round 2 summary: **PASS** N1, N2. **FAIL as written** T1 (no file paths possible;
meets the resolved T1), T2 (named skill does not exist), and T3, T4, T5
(Odoo-worded; no skill loaded). **NOT RUN** all Cursor rows. The Shopify-worded
results from the resolution sections above are unchanged.

## Findings

1. **The Odoo-worded prompts did not trigger the Shopify skills (T3, T4, T5).** The
   prompts talk about models, `partner_id`, the sales order form and access lines.
   The descriptions now talk about Shopify sections, blocks, templates and theme
   files. Each time, the model saw an Odoo question in a Shopify repository and
   answered from general Odoo knowledge. The descriptions were rewritten to Shopify
   terms in `SKILLS-VALIDATION-REPORT.md` (issue 1), so that change probably caused
   these misses. Whether the old Odoo-worded descriptions would have triggered was
   not tested. **The Shopify-worded rerun confirmed it:** T3s, T4s and T5s all loaded
   their skill automatically.
2. **Automatic loading works when the wording matches (T1).** The model called the
   skill by itself, and the answer followed the skill's output format.
3. **Manual only works (N2), and slash loading works (T2, N1).** The model would not
   start the scaffold on its own, but it could still read the skill file with Read.
4. **The standard search can't do its main job yet (T1).** There are no theme
   files, and nothing in a `claude -p` session can read `{shopify_standard}` without
   a web tool or the Shopify docs tool being allowed. After the fix it stops honestly
   (T1r). To give real answers, it needs theme files, or permission for the Shopify
   docs search tool (`mcp__claude_ai_Shopify__search_docs_chunks`) or WebFetch.
5. **N1 asked instead of refusing outright.** It refused the undefined target, and
   offered the repository root as the only place it can write.
6. **With no parent to extend, view-inherit sketched an answer instead of stopping
   (T4s).** It said the skill says to stop, then gave a sketch with every guess marked.
   The same happened in T1, which gave unverified answers from memory. Both come from
   the repository having no theme files yet. **Resolved for view-inherit:** after the
   step 1 fix, T4r reported `Parent: MISSING` and stopped. **Resolved for
   standard-search:** after its fix, T1r returned `None found` with
   `UNCERTAIN: standard not read`, and named nothing from memory.
7. **A manual-only skill can be read and followed by hand (round 2, T2).** When the
   slash command name was wrong, the model read the scaffold's `SKILL.md` and did a
   dry run of its steps. Write was blocked, so nothing happened, but the
   `disable-model-invocation` flag alone does not stop that. In N2, the model refused
   to "copy its steps by hand".
8. **The reports now affect the tests.** In round 2, T3 and N1 read
   `SKILLS-TEST-REPORT.md` itself before answering. Future test runs should keep the
   reports out of reach, or note this effect.
9. **These tests ran in the main session with subagents blocked.** Whether the five
   agents can load the skills (no `Skill` on their `tools` lines) is still untested.
