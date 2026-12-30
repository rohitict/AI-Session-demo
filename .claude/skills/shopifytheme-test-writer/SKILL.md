---
name: shopifytheme-test-writer
description: Write and run theme tests in tests/ for a change, including boundary and security checks, after the developer's change and before review.
---

## When to use

Turn a plan's behaviours into test files in `tests/`, run only the commands
`facts.md` lists, and report every result word for word. A Shopify theme has no
`TransactionCase`, no `AccessError` and no database. Its tests are static checks on
the changed files, the lint commands, and manual checks for what no command can reach.

- `shopifytheme-tester`, steps 2 to 4: write the tests, run them, report.
- After `shopifytheme-developer` hands over a change set, and before
  `shopifytheme-reviewer` runs.
- Not for fixing code. A failing test goes back to the developer.

## Inputs

- The approved plan, with its Tests section, and the change set with every changed
  file.
- The access-rights output from `shopifytheme-access-rights`, step 5, if it ran.
- `facts.md` for the test commands. UNCERTAIN: the request names `PROJECT-FACTS.md`,
  which does not exist. `facts.md` is used instead. Today it lists one command,
  `shopify theme check`. The tester agent also allows `python3 -m json.tool` for
  JSON files.
- Rule 07 (`validation_by_change_type`, `honest_reporting`), rule 02 (escaping,
  translations), rule 03 (stable IDs) and rule 06 (`security`).
- UNCERTAIN: the request points to rule 08 for tests. `.claude/rules/` has no rule 08,
  so rule 07 is used.

## Steps

1. **List the behaviours the plan changes.** Take each item in the plan's Tests and
   Files sections, and write one line per behaviour, for example "hero heading hides
   when blank". Read every changed file.

2. **Write one test file per behaviour** in `tests/`, named
   `tests/<plan-slug>-<behaviour>.md` in `kebab-case`. Each file uses this format:

   ```markdown
   # Test: <behaviour>
   - Plan: <plan title>
   - Type: static / command / manual
   - Files: <changed files it covers>
   - Rule: <rule number and part, for example 07 validation_by_change_type.liquid>
   ## Steps
   1. <exact check, Grep pattern or command>
   ## Expected
   - <result that means PASSED>
   ```

   Choose the type from rule 07 for that change type:
   - **static**: a Read or Grep check on the changed files, for example a setting
     checked with `!= blank`, or every storefront string going through `| t`;
   - **command**: `shopify theme check`, or `python3 -m json.tool <file>`;
   - **manual**: browser widths, Theme Editor reload, keyboard use, Lighthouse.
     Written now, and marked NOT RUN until a person or a browser session runs it.
   Then add one line per file to `tests/index.md` (the theme's `tests/__init__.py`),
   creating it if it is missing: `- <file> - <behaviour>`.

3. **Add the security and access tests** (the theme's `AccessError` and ACL tests).
   Write one test file each, as in step 2:
   - **boundary**: `git diff --name-only` shows only the files the plan lists, and
     nothing outside the developer's scope (rule 01; `shopifytheme-access-rights`);
   - **gated actions**: every delete, rename, `config/settings_data.json` edit or new
     dependency has a person's recorded yes (rule 01);
   - **IDs**: no section, block or setting ID was renamed or removed, checked against
     `git diff` (rules 01 and 03);
   - **escaping**: changed Liquid output follows rule 02 `escaping_and_security`;
   - **scripts**: changed `assets/*.js` files follow rule 06 `security`;
   - **store content**: changed files hold no store-specific content, as rule 01
     `never` defines it.

4. **Run only the `facts.md` commands, locally.** Run `shopify theme check`, and
   `python3 -m json.tool` for each changed `.json` file. Static tests use the Read and
   Grep tools. Nothing runs against a store or a database (`{No_database}`: none in
   this theme). If a test needs any other command, write UNCERTAIN and ask. If a
   command cannot run, mark it NOT RUN and paste the error.

5. **Report** each test with its result: PASSED, FAILED, ERROR, SKIPPED or NOT RUN,
   with evidence. Paste every failure and error message exactly as it appears.

## Output

The tester's report template, filled in:

```markdown
## Tests written
- tests/<file>.md - <behaviour>

## Command
- `<command exactly as run>`

## Results table
| Test | Result | Evidence |
|---|---|---|
| <test file> | PASSED / FAILED / ERROR / SKIPPED / NOT RUN | <output line or reason> |

## Totals
- Run: <n> - Failed: <n> - Errors: <n> - Skipped: <n> - Not run: <n>

## Failures verbatim
<every failure and error message, pasted unchanged, or None>
```

## Checks

- Every behaviour from step 1 has a test file, and every test file is listed in
  `tests/index.md`.
- Every security test from step 3 exists.
- Every result came from a run in this session. Nothing was marked PASSED without
  being run (rule 07 `honest_reporting`).
- Every failure is pasted verbatim.
- Only files inside `tests/` were created or changed.

## Never

- Never change theme code, or any file outside `tests/`, to make a test pass.
- Never skip, weaken or delete a failing test.
- Never run anything against a store or any database (`{No_database}`: none). No
  `shopify theme dev`, `push`, `pull` or `publish`.
- Never claim a test passed that did not run.
- Never install modules, packages, apps or tools. Never commit or push.
