---
name: shopifytheme-view-inherit
description: Extend an existing Shopify section, block or template without copying or editing it, when a change adds or moves settings, blocks or buttons on it.
---

## When to use

Add or move settings, blocks or buttons on an existing section, block or template
without copying it and without editing its file. Shopify has no `inherit_id` and no
`xpath`. The parent stays untouched, and the change sits next to it: in a template's
JSON, in a new theme block, or in an alternate template.

- A change adds or moves something on an existing section, block or template (the
  theme's "fields or buttons on an existing view").
- `shopifytheme-planner`, steps 2 and 3: choose how to extend, and list the files.
- `shopifytheme-developer`, step 2: make the change.
- `shopifytheme-reviewer`, step 3: check that no parent was copied or edited.
- Not when the parent file itself must change, for example a new setting in its
  `{% schema %}`. That is an edit, not an inherit. Hand it back to the planner
  (step 2 below).

## Inputs

- The requirement or the approved plan, and the parent named in it.
- The output of `shopifytheme-standard-search`, if it ran.
- The theme folders at the repository root (`{shopify_theme}`).
- Rule 01 (`reuse_before_create`, `change_scope`), rule 03 (blocks, app blocks,
  limits) and rule 04 (templates, merchant-owned JSON).
- UNCERTAIN: `{Shopify_theme_VERSION}` was never filled in, and rule 03 has no
  version lookup table. This skill uses the Online Store 2.0 syntax rule 03 already
  names: `content_for 'blocks'`, `{"type": "@theme"}`, `{"type": "@app"}` and
  `content_for 'block'`.

## Steps

1. **Find the parent** in `{shopify_theme}`, and give its file path:
   `sections/<name>.liquid`, `blocks/<name>.liquid` or `templates/<type>[.<suffix>].json`.
   Read its `{% schema %}`: its settings, the block types it accepts, and whether it
   accepts `@theme` or `@app`. **If no parent exists, stop at this step.** Report
   `Parent: MISSING <path searched>`, and hand it to the planner as new work. Do not
   sketch a solution or guess the parent's schema, keys or block types, even if the
   request asks to "show how".

2. **Choose the first way that works without touching the parent:**
   1. a setting or block the merchant can already use: no file change;
   2. a block instance of a type the parent already accepts, added in the template's
      JSON (`blocks` and `block_order`);
   3. a new theme block in `blocks/`, if the parent accepts `{"type": "@theme"}`;
   4. an app block, if the parent accepts `{"type": "@app"}` (rule 03);
   5. a section instance (an existing section type) added to the template's JSON;
   6. an alternate template, `templates/<type>.<suffix>.json` (rule 04), which reuses
      the parent's sections with other settings or blocks;
   7. a new section that composes existing snippets with `render`, without copying
      the parent's markup.
   If none works, the parent itself must change. Stop and report "needs a parent
   edit" to the planner. Never edit the parent here.

3. **Anchor on stable names, never on position.** Refer to sections and blocks by
   their JSON keys and `type`, never by an index. To move something, change its place
   in `order` or `block_order` relative to a named neighbour key. Never rename an
   existing key or setting ID (rules 01 and 03).

4. **Name what you add.** UNCERTAIN: rule 03 has no
   `view_<model>_<type>_inherit_<module>` pattern. Use these Shopify counterparts:
   - alternate template: `<type>.<suffix>.json`, with `<suffix>` in `kebab-case`
     naming its purpose (rule 04), for example `product.preorder.json`;
   - new section or block key in a template's JSON: `snake_case`, `<type>_<purpose>`,
     unique in that file and stable once saved;
   - new theme block file: `blocks/<purpose>.liquid`, in `kebab-case`;
   - setting IDs: `snake_case`, unique and stable (rule 03).

5. **Put it in the right order** (the theme's "manifest data list"). Add each new
   key once to the template's or group's `order`, or to the section's `block_order`,
   at the place the plan gives. Stay within rule 03 `limits`.

`templates/*.json` is merchant content once a store uses the theme. Editing it needs a
pull approved first (rules 01 and 04). Record it as gated (see
`shopifytheme-access-rights`).

## Output

```markdown
## View inherit: <parent path>
- Parent: <path> - accepts: <block types, @theme, @app>
  (or `Parent: MISSING <path searched>`, and nothing else below this line)
- Way chosen: <1-7 from step 2> - why: <reason, rule>
- Files: <create / change> <path> - <reason>
- Keys added: <key> in <file> (<order / block_order> after <neighbour key>)
- IDs kept: <existing keys and setting IDs, unchanged>
- Parent file changed: no
- Gated: <templates/*.json pull, or None>
```

The reviewer reports a finding for each copied parent, edited parent, renamed key or
position-based reference, with its rule number.

## Checks

- The parent exists and was read. If it does not, the output is only
  `Parent: MISSING`, with no sketch.
- The parent file is unchanged (`git diff` shows nothing for it).
- No new file repeats the parent's markup or schema.
- Every reference uses a key or `type`, never an index.
- Each new key appears once in `order` or `block_order`, and rule 03 `limits`
  hold.
- No existing key or setting ID was renamed or removed.
- Every changed `.json` file passes `python3 -m json.tool` (rule 04). `shopify theme
  check` was run, or recorded as NOT RUN with the error (rule 07).

## Never

- Never copy or replace the parent: section, block, snippet or template.
- Never guess a parent's schema, keys or block types. Read the file, or stop.
- Never edit the parent file. If the change needs it, stop and hand it to the
  planner.
- Never anchor on a position or an array index.
- Never rename or remove an existing key or setting ID (rules 01 and 03).
- Never edit `templates/*.json` on a live store's theme without an approved pull
  first (rule 04).
- Never write outside `{shopify_theme}`. Planner and reviewer write nowhere.
  Developer writes only files the approved plan lists.
- Never install modules, commit, push, or touch any database (`{No_database}`: none
  in this theme).
