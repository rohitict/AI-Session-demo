# Skills Overview

A short guide to the five Claude Code skills in this repository. A skill is a
reusable procedure that an agent, or a person, loads when it is needed. The details
are in `SKILLS-DESIGN.md`, `SKILL-FORMAT-CHECK.md`, `SKILLS-VALIDATION-REPORT.md` and
`SKILLS-TEST-REPORT.md`.

## 1. The skills

| Skill | Procedure | Auto or manual | Used by agent | Writes where | How to call |
|---|---|---|---|---|---|
| `shopifytheme-standard-search` | Before any custom code is planned, find what already covers a requirement: the Shopify Theme Store requirements page (`{shopify_standard}`), then the theme's sections, blocks, snippets, templates, settings and locale keys. Returns a table (path, object, what it does, fit) and a one-line gap. If neither source can be read, it stops with `UNCERTAIN: standard not read` and names nothing from memory. | Auto | Analyst (design; its file does not name the skill yet, because editing it awaits the owner's OK); planner (design) | Nowhere (read-only) | Loads automatically for a Shopify "what already exists" question (tests T1, T1r). A person can type `/shopifytheme-standard-search <requirement>`. |
| `shopifytheme-module-scaffold` | Create the empty Online Store 2.0 skeleton of a new theme: the theme folders, `theme_info` in `config/settings_schema.json`, the two layouts, empty header and footer groups, the required templates and empty locale files. It refuses a missing, non-`snake_case` or existing name, and any other path. It asks for the inputs and waits for a yes before writing. | **Manual only** (`disable-model-invocation: true`) | Developer, in a session a person runs; it is named in the developer's step 2 | The theme folders at the repository root, plus `tests/`. `config/settings_data.json` only with a separate yes (rule 01). It never overwrites a file. | A person types `/shopifytheme-module-scaffold <module_name>`, for example `/shopifytheme-module-scaffold ict_theme`. No agent can start it (test N2). |
| `shopifytheme-access-rights` | For every planned or changed file and action, write one access row per agent (read, write, create, delete), and decide whether it is allowed, gated (needs a person's yes) or blocked, under rule 01. It flags merchant-data impact, writes an approval record for each gated item, checks that approvals come first, and lists the security tests for the tester. | Auto | Planner (step 4) and developer (step 2), both named in their files; reviewer (design, not named yet) | Nowhere (read-only). Its table goes into the agent's own output. | Loads automatically for a question about which agent may change which theme file (test T3s). |
| `shopifytheme-view-inherit` | Add or move settings, blocks or buttons on an existing section, block or template without copying or editing it: a block instance, a theme block, an app block or an alternate template. It anchors on keys, never on positions. If the parent file does not exist, it reports `Parent: MISSING` and stops. If the parent must change, it hands the work to the planner. | Auto | Developer (step 2), named in its file; planner and reviewer (design, not named yet) | Developer: only files the approved plan lists, inside the theme folders. Planner and reviewer: nowhere. | Loads automatically for "add or move a block on an existing section" (tests T4s, T4r). |
| `shopifytheme-test-writer` | Turn the plan's tests into one test file per behaviour in `tests/`, listed in `tests/index.md`, plus boundary and security tests. It runs only the local commands in `facts.md` (`shopify theme check`) and `python3 -m json.tool`, never against a store or a database, and reports every result word for word. | Auto | Tester (step 2), named in its file | `tests/` only | Loads automatically for "list or write the tests for this change" (tests T5s, T5r). |

## 2. Where skills live in each tool

**Claude Code** (2.1.358, checked on this machine; see `SKILL-FORMAT-CHECK.md`):

- **Project skills:** `.claude/skills/<skill-name>/SKILL.md`, one folder per skill,
  directly under `.claude/skills/`. Supporting files such as `reference.md` sit beside
  `SKILL.md`, and are read only when `SKILL.md` says to open them.
- **Folders it does not read:**
  - nested folders such as `.claude/skills/shopifytheme/<skill>/` (tested: they do
    not load);
  - `.claude/skill/` (singular);
  - `.cursor/skills/`.
- **Other sources:** user skills in `~/.claude/skills/<name>/SKILL.md`, and plugin
  skills, named `plugin:skill`.
- **To list loaded skills:**
  - `/skills` in an interactive session;
  - non-interactively, the `skills` and `slash_commands` fields of the startup
    message from `claude -p "…" --output-format stream-json --verbose`.

**Cursor:** not installed on this machine, so nothing about Cursor skills has been
checked. UNVERIFIED.

## 3. How to add or change a skill

1. **Read the rules for skills.**
   - The standing instructions (summarised in `SKILLS-VALIDATION-REPORT.md`, Part 1).
   - `.claude/rules/01` to `07`. Point to them by number. Never copy their text.
2. **Create or edit `.claude/skills/<skill-name>/SKILL.md`.**
   - Name: `shopifytheme-<purpose>`, matching the folder name. A renamed folder must
     also be renamed in every agent file that names it.
   - Frontmatter keys: only `name`, `description`, and
     `disable-model-invocation: true` for manual-only skills.
   - Description: one sentence, in Shopify terms, saying what the skill does and when
     to use it. Tests showed that Odoo-style wording, such as "model" or "view id",
     stops a skill from loading (`SKILLS-TEST-REPORT.md`, T3 to T5).
   - Body: exactly six sections, in order: When to use, Inputs, Steps, Output, Checks,
     Never.
   - Length: under 150 lines. Put long tables or templates in a `reference.md` beside
     it, and say at which step to open it.
   - Scope: write only inside the theme folders and `tests/`, or nowhere. When a
     source cannot be read, write UNCERTAIN and stop. Never guess.
3. **Validate.**
   - The YAML parses, the name matches the folder, the six sections are in order, and
     the file is under 150 lines.
   - The skill loads: a `claude -p` startup message lists it in `skills`.
   - The method is in `SKILLS-VALIDATION-REPORT.md`.
4. **Test.**
   - Run a Shopify-worded prompt with `claude -p` using only the read tools,
     `--allowedTools "Read Grep Glob Skill"`, and confirm a `Skill` call in the
     stream-json output.
   - Check that `git status` did not change.
   - Record the result in `SKILLS-TEST-REPORT.md`.
5. **Wire it up.** If an agent should use the skill, add one line naming it in that
   agent's Steps. `shopifytheme-analyst.md` is read-only on disk, and is edited only
   with the owner's agreement.
6. **Update the documents.** Update this overview and `SKILLS-DESIGN.md`. Commit only
   with the owner's approval (rule 01).

## 4. Owner

**Owner: Rohit Parmar.** This is the same owner named in `AGENTS-OVERVIEW.md`. Changes
to skills, and the commits that carry them, need the owner's approval.

## 5. Known limits

- **Agent tools.** No agent's `tools` line includes `Skill`. All tests ran in the main
  session with subagents blocked, so whether the agents can load these skills
  themselves is UNVERIFIED.
- **Analyst and reviewer.** `shopifytheme-analyst.md` does not name standard-search
  yet. `shopifytheme-reviewer.md` names no skill.
- **No theme files yet.** The repository holds no theme files, so standard-search
  and view-inherit can only report "None found" or "Parent: MISSING".
- **Theme Check.** `shopify theme check` does not run on this machine: the Shopify CLI
  fails to start with a Node error.
- **Version.** `{shopify_theme_version}` was never filled in. The skills use the
  Online Store 2.0 syntax the rules name.
- **Outdated design.** `SKILLS-DESIGN.md` is out of date on module-scaffold (now a
  whole theme) and on supporting files.
