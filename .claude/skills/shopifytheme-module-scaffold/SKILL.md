---
name: shopifytheme-module-scaffold
description: Create the empty skeleton of a new custom Shopify theme, only when a person types /shopifytheme-module-scaffold <module_name>.
disable-model-invocation: true
---

## When to use

Create the empty Online Store 2.0 skeleton of a new theme: the folders, the files
Shopify requires, and `theme_info`. Add nothing else. This skill is manual only. No
agent loads it by itself.

- Only when a person types `/shopifytheme-module-scaffold <module_name>`.
- Only for a new theme, in a theme root that does not yet hold theme files.
- Not for adding a section, block or snippet to an existing theme. That needs a plan
  approved by a person (`AGENTS-DESIGN.md`, gate G2).

## Inputs

- `<module_name>`: the theme's identifier, in `snake_case` (for example `ict_theme`).
- Asked from the person before writing, and never invented:
  - display name for `theme_info` (default: the words of `<module_name>`, each
    capitalised);
  - `theme_author` (default: Company in `facts.md`);
  - `theme_documentation_url`;
  - `theme_support_url` or `theme_support_email`;
  - any dependencies (apps, libraries, fonts) the theme will need. Usually none.
- `theme_version`: `project.version` in `.claude/PROJECT.md` (rule 04). UNCERTAIN:
  `{shopify_theme_version}` was never filled in. Ask if it should differ.
- The target is `{shopify_theme}`: the theme folders at the repository root, plus
  `tests/`.
- Open `reference.md` (beside this file) at step 3. It holds the folder tree, the
  `theme_info` template and every file's starting content.

## Steps

1. **Check the name and the target, and refuse if any check fails.** Refuse if:
   - `<module_name>` is missing;
   - it is not `snake_case` (`^[a-z][a-z0-9]*(_[a-z0-9]+)*$`);
   - a theme already exists: `layout/theme.liquid` or `config/settings_schema.json`
     is present, or any file in the `reference.md` tree already exists.
   Say which check failed. Never overwrite a file.

2. **Check the path.** Write only inside `{shopify_theme}`. This skill takes no path
   argument. Refuse any request to write elsewhere, including a subfolder named after
   the theme, `.claude/`, `.git/`, `.shopify/` or a home folder.

3. **Collect the inputs, show the plan, and wait.**
   - Ask the person for every input still missing. If a URL or an email is not given,
     write UNCERTAIN and stop. Do not invent it.
   - Open `reference.md`. List every folder and file from its tree, with its
     starting content.
   - `config/settings_data.json` holds merchant data. Rule 01 needs approval before
     writing it. Ask for a separate yes or no for that file.
   - Wait for the person's yes before writing anything.

4. **Create the skeleton** exactly as `reference.md` shows, with the inputs filled in:
   - folders: `assets/`, `blocks/`, `config/`, `layout/`, `locales/`, `sections/`,
     `snippets/`, `templates/`, `tests/`;
   - `config/settings_schema.json`, holding only `theme_info` as its first and only
     entry (rule 04);
   - `config/settings_data.json`, only if the person said yes to it;
   - `layout/theme.liquid` and `layout/password.liquid` (rule 02,
     `shopify_required`);
   - `sections/header-group.json` and `sections/footer-group.json`, empty;
   - the JSON templates in the tree, each with no sections, plus
     `templates/gift_card.liquid` (rule 04);
   - `locales/en.default.json` and `locales/en.default.schema.json`, empty
     (rule 04);

5. **Validate and list.**
   - Validate every created `.json` file with `python3 -m json.tool` (rule 04).
   - Run `shopify theme check` (rule 07). If it cannot run, record NOT RUN with the
     error.
   - List every file and folder created.

Shopify themes have no manifest, no `depends` and no data load order, and rule 01
defines none. Their Shopify counterparts here are `theme_info` (the manifest), the
"Dependencies" list in the output (`depends`), and `theme_info` placed first in
`settings_schema.json` (load order, rule 04).

## Output

```markdown
# Scaffold: <module_name>

## Created
- folder: <path>
- file: <path>

## Skipped
- config/settings_data.json - <person said no> or None

## Dependencies
- <each dependency the person named in step 3, or None>. Not added to the theme.

## Validation
- JSON: <file> - PASSED / FAILED with output
- shopify theme check: PASSED / FAILED with output / NOT RUN with error

## Next
- Main sections for each template need an approved plan (rule 04, Theme Store § 5).
```

## Checks

- Every created path is inside `{shopify_theme}` and appears in the `reference.md`
  tree.
- No file existed before. Nothing was overwritten.
- `settings_schema.json` holds `theme_info` and no other setting.
- No section (other than the two empty groups), block, snippet, setting, asset,
  locale key or script was added.
- `settings_data.json` exists only if the person said yes to it.
- Every JSON file passed `python3 -m json.tool`, and the Theme Check result is
  reported as run.

## Never

- Never add sections, blocks, snippets, settings or templates beyond the skeleton in
  `reference.md`. Those are the theme's "models, fields and views", and they come
  only from an approved plan.
- Never install, push or publish the theme, or run `shopify theme push`, `pull` or
  `publish` (rules 01 and 07).
- Never write outside `{shopify_theme}`. Never change `{shopify_standard}`.
- Never add a dependency, library, CDN script, font service or tracking code
  (rule 01).
- Never hardcode store content (rule 01 `never`). `theme_info` holds only the values
  the person gave.
- Never commit, push, install modules, or touch any database (`{No_database}`: none
  in this theme).
