# Skills Validation Report

Review of the five skills in `.claude/skills/` against `SKILLS-DESIGN.md` and the
standing instructions for skills. Done on 2026-12-30 with Claude Code 2.1.358.

**How each check was done.**
- **Scripted checks:** a Python script parsed each frontmatter with PyYAML, compared
  `name` with the folder name, and listed the `##` headings outside code fences, in
  order. It counted lines and listed the rule numbers cited. It also searched each
  file for runs of 7 or more words copied from `.claude/rules/*.md`.
- **Read by hand:** each file was read for paraphrased rule details and for every path
  it writes to.
- **Load test:** a `claude -p` run in this repository listed all five skills in its
  startup message.
- **Re-check:** the same script and load test were run again after the fixes.

The "custom addons" column is read as `{shopify_theme}`: the theme folders at the
repository root, plus `tests/`.

## Part 1: Per-skill checks (first review, before fixes)

| Skill | YAML valid | Name matches folder | Description states use first | Manual-only flag correct | Six body sections | Under 150 lines | Points to rules instead of copying | Write scope inside `{shopify_theme}` | Version syntax matches `{shopify_theme_version}` | Result |
|---|---|---|---|---|---|---|---|---|---|---|
| `shopifytheme-standard-search` | PASS | PASS | FAIL (1) | PASS (omitted) | FAIL (2) | PASS (120) | PASS | PASS (writes nowhere) | UNVERIFIED (9) | **FAIL** |
| `shopifytheme-module-scaffold` | PASS | PASS | FAIL (1) | PASS (`true`) | FAIL (2) | PASS (133) | FAIL (3) | FAIL (4) | UNVERIFIED (9) | **FAIL** |
| `shopifytheme-access-rights` | PASS | PASS | FAIL (1) | PASS (omitted) | FAIL (2) | PASS (119) | FAIL (3) | PASS (writes nowhere) | UNVERIFIED (9) | **FAIL** |
| `shopifytheme-view-inherit` | PASS | PASS | FAIL (1) | PASS (omitted) | FAIL (2) | PASS (120) | FAIL (3) | PASS (developer: plan files only) | UNVERIFIED (9) | **FAIL** |
| `shopifytheme-test-writer` | PASS | PASS | FAIL (1) | PASS (omitted) | FAIL (2) | PASS (128) | FAIL (3) | PASS (`tests/` only) | UNVERIFIED (9) | **FAIL** |

Notes:

1. **Description.** The standing instruction says the first sentence must state what
   the skill does and when to use it. Every description put "when" in a second
   sentence. Three also used Odoo terms ("Odoo view", "Odoo tests", "models",
   "record rules"), which would not match Shopify requests.
2. **Body sections.** All six sections were present, in the right order. But each
   file also had an `# Title` and an intro paragraph before "When to use", which is
   body content outside the six sections.
3. **Copying.** No run of 7 or more words was copied from any rule. But some files
   restated rule details in their own words:
   - the store-content list from rule 01 (module-scaffold, access-rights,
     test-writer);
   - the escaping, `| json` and `innerHTML` details from rules 02 and 06
     (test-writer, access-rights);
   - the 25-section and 50-block limits from rule 03 (view-inherit);
   - the `content_for_header` placement from rule 02 (module-scaffold
     `reference.md`).
4. **Write scope.** Module-scaffold created `README.md` at the repository root,
   which is outside the theme folders and `tests/`.
9. **Version.** `{shopify_theme_version}` was never filled in, so nothing can be
   checked against it. All five use the Online Store 2.0 syntax the rules already
   name, such as `content_for 'blocks'`, `@theme`, `@app` and JSON templates.

## Part 2: Cross-checks

### 2a. No two descriptions overlap

| Check | First review | After fixes |
|---|---|---|
| standard-search and view-inherit | **FAIL.** Both said "standard … views". | **PASS.** One finds what already exists before planning. The other extends an existing section, block or template without copying or editing it. |
| access-rights and test-writer | **FAIL.** Both claimed "security" and "access". | **PASS.** One decides who may touch which file and which actions need approval. The other writes and runs tests in `tests/` after a change. |
| module-scaffold and the others | PASS. It is manual only and is never matched automatically. | PASS |

The descriptions after the fixes:

| Skill | Description |
|---|---|
| standard-search | Find existing Shopify features and theme sections, blocks, snippets, templates and settings that already cover a requirement, before planning any custom code. |
| module-scaffold | Create the empty skeleton of a new custom Shopify theme, only when a person types /shopifytheme-module-scaffold <module_name>. |
| access-rights | Decide who may read, write, create or delete each planned or changed theme file and which actions need a person's approval, whenever a plan adds a file or changes which agent touches it. |
| view-inherit | Extend an existing Shopify section, block or template without copying or editing it, when a change adds or moves settings, blocks or buttons on it. |
| test-writer | Write and run theme tests in tests/ for a change, including boundary and security checks, after the developer's change and before review. |

### 2b. Each agent names the right skill

The agent files were compared with `SKILLS-DESIGN.md` Section 2 and with each skill's
own "When to use".

| Agent | `SKILLS-DESIGN.md` says | Agent file names | Skill "When to use" lists this agent | Result |
|---|---|---|---|---|
| `shopifytheme-analyst` | standard-search | none | standard-search | **FAIL.** The file is read-only on disk, and the owner's OK to edit it is pending. |
| `shopifytheme-planner` | standard-search, view-inherit, access-rights | access-rights | standard-search, view-inherit, access-rights | **FAIL.** Partial: the file names only what your agent update asked for. |
| `shopifytheme-developer` | view-inherit, module-scaffold (manual) | view-inherit, access-rights, module-scaffold | view-inherit, module-scaffold; access-rights did not list the developer | **FAIL, then PASS after fix.** The developer was added to access-rights "When to use". The design does not list access-rights for the developer. |
| `shopifytheme-tester` | test-writer | test-writer | test-writer | **PASS** |
| `shopifytheme-reviewer` | access-rights, view-inherit | none | access-rights, view-inherit | **FAIL.** Your agent update did not include the reviewer. |

UNVERIFIED: none of the five agent `tools` lines includes `Skill`. Whether a subagent
can load a skill without it has not been tested. Until it is, the skill names in the
agent files may have no effect.

### 2c. Supporting files exist, and SKILL.md says when to open them

| Skill | Supporting files | Exists | SKILL.md says when | Result |
|---|---|---|---|---|
| module-scaffold | `reference.md` | yes (181 lines after fixes) | yes, "at step 3", used in steps 1, 3 and 4 | **PASS** |
| access-rights | `reference.md` | yes (77 lines) | yes, "at step 2", used in steps 2 and 3 | **PASS** |
| standard-search | none | n/a | none referenced | **PASS** |
| view-inherit | none | n/a | none referenced | **PASS** |
| test-writer | none | n/a | none referenced | **PASS** |

NOTE: `SKILLS-DESIGN.md` planned other supporting files (`search-order.md`,
`native-features.md`, `skeletons/`, `checklist.md`, `check-map.md` and others). The
later standing instruction replaced them with one `reference.md` per skill where
needed. This is a design-document gap, not a skill failure.

## Part 3: Issues, fixes and re-check

### Fixed in the skill files

| # | Skill | Issue | Fix |
|---|---|---|---|
| 1 | all five | The first sentence of the description did not say when to use the skill. Odoo terms appeared in three. | Rewrote each as one sentence saying what and when, in Shopify terms (2a). These replace the wording you supplied. |
| 2 | all five | An `# Title` and an intro paragraph came before "When to use". | Removed the title. Moved the intro to the top of "When to use". |
| 3 | access-rights | Restated the rule 01 store-content list and the rule 06 security details. | Replaced with pointers: "as rule 01 `never` defines it" and "rule 06 `security`". |
| 4 | test-writer | Restated the escaping, `| json`, `innerHTML` and store-content details. | Replaced with pointers to rule 02 `escaping_and_security`, rule 06 `security` and rule 01 `never`. |
| 5 | view-inherit | Restated the 25 and 50 limits in steps and checks. | Replaced with "rule 03 `limits`". |
| 6 | module-scaffold | Restated the store-content list. `reference.md` restated rule 02 `shopify_required`. | Replaced both with pointers. |
| 7 | module-scaffold | Wrote `README.md` at the repository root, outside `{shopify_theme}`. | Removed `README.md` from the steps, the output and the `reference.md` tree. Named dependencies are now listed in the skill's output only, with nothing added to the theme. Your scaffold request asked for `README.md`. It was dropped because it conflicts with the write-scope limit. |
| 8 | access-rights | The developer agent names this skill, but "When to use" left the developer out. | Added "`shopifytheme-developer`, step 2: confirm each path is allowed or approved before writing it." |

### Re-check after fixes

| Skill | YAML valid | Name matches folder | Description states use first | Manual-only flag correct | Six body sections | Under 150 lines | Points to rules instead of copying | Write scope inside `{shopify_theme}` | Version syntax | Result |
|---|---|---|---|---|---|---|---|---|---|---|
| `shopifytheme-standard-search` | PASS | PASS | PASS | PASS | PASS | PASS (118) | PASS | PASS | UNVERIFIED | **PASS** (version unverifiable) |
| `shopifytheme-module-scaffold` | PASS | PASS | PASS | PASS | PASS | PASS (130) | PASS | PASS | UNVERIFIED | **PASS** (version unverifiable) |
| `shopifytheme-access-rights` | PASS | PASS | PASS | PASS | PASS | PASS (118) | PASS | PASS | UNVERIFIED | **PASS** (version unverifiable) |
| `shopifytheme-view-inherit` | PASS | PASS | PASS | PASS | PASS | PASS (117) | PASS | PASS | UNVERIFIED | **PASS** (version unverifiable) |
| `shopifytheme-test-writer` | PASS | PASS | PASS | PASS | PASS | PASS (124) | PASS | PASS | UNVERIFIED | **PASS** (version unverifiable) |

All five skills still load after the fixes. A `claude -p` startup message in this
repository listed all five, and module-scaffold appeared in `slash_commands`. The only
remaining `rule 08` is in test-writer's UNCERTAIN note, which explains that the rule
does not exist.

### Not fixed: needs a person's decision

| # | Issue | Why not fixed |
|---|---|---|
| 9 | `shopifytheme-analyst.md` does not name standard-search. | The file is read-only on disk. `AGENTS-OVERVIEW.md` says to unlock it only with the owner's agreement, which is pending. |
| 10 | The planner does not name standard-search or view-inherit. The reviewer names no skill. | Your agent update said to change nothing else in the agent files. |
| 11 | `SKILLS-DESIGN.md` is out of date. Module-scaffold is now a whole theme, not one section or block. The developer now uses access-rights. The supporting files and descriptions changed. | This report was the only file named. Updating the design is a separate task. |
| 12 | `{shopify_theme_version}` was never filled in. | The version column cannot be checked until it is. |
| 13 | No agent `tools` line includes `Skill`. Subagent skill loading is untested. | Changing `tools` lines is outside this task, and a test would cost a subagent run. |
| 14 | `shopify theme check` cannot run on this machine. The Shopify CLI fails to start with a Node error. | This is an environment problem. Module-scaffold, view-inherit and test-writer will record it as NOT RUN until the CLI is fixed. |
| 15 | Test-writer and standard-search name files that don't exist (`PROJECT-FACTS.md`, rule 08), and the agents can't read `{shopify_standard}` (a web page). | They stay as UNCERTAIN notes in the skills, as the standing instructions ask. |
| 16 | `tests/` is not in `.shopifyignore`. | Whether the Shopify CLI would upload it is unverified. Changing `.shopifyignore` is outside this task. |
