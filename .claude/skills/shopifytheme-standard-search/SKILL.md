---
name: shopifytheme-standard-search
description: Find existing Shopify features and theme sections, blocks, snippets, templates and settings that already cover a requirement, before planning any custom code.
---

## When to use

Search what already exists before anyone plans new code. This skill reads only. It
writes nowhere.

- Before any plan for custom code, so the plan reuses what exists (rule 01,
  `reuse_before_create`).
- `shopifytheme-analyst`, steps 2 to 4: list the Shopify objects, search, state the gap.
- `shopifytheme-planner`, step 2: re-check before choosing an approach.
- Not for reviewing a finished change. That is `shopifytheme-reviewer`'s job.

## Inputs

- The requirement, or the analyst's restated requirement.
- `facts.md` and `.claude/PROJECT.md` for project facts.
- The theme folders at the repository root: `assets/`, `blocks/`, `config/`,
  `layout/`, `locales/`, `sections/`, `snippets/`, `templates/`.
- `{shopify_standard}`, read-only: the Shopify Theme Store requirements,
  <https://shopify.dev/docs/storefronts/themes/store/requirements>. It is a web page,
  not code. Read the live page with WebFetch where the agent has it. The analyst and
  planner do not (see their `tools` lines). For them, the main session reads the page
  and passes on the sections that apply. If nobody has read it, write
  `UNCERTAIN: standard not read` and ask. Do not answer from memory.

## Steps

1. **Turn the requirement into search terms.**
   - Business objects → Shopify objects: `product`, `variant`, `collection`, `cart`,
     `customer`, `order`, `article`, `blog`, `page`, `shop`, `metaobject`.
   - Field ideas → setting IDs and properties in `snake_case`
     (`show_vendor`, `compare_at_price`), and metafield keys (`namespace.key`).
   - Menu names → Theme Editor labels, section and preset names, and navigation
     menu handles (`linklists`, `link_list` settings).
   - Write each term in `snake_case`, `kebab-case` and plain words. File names use
     `kebab-case` (`main-product.liquid`), and IDs use `snake_case` (rule 03).

2. **Search `{shopify_standard}` first, then the theme folders.**
   In the standard, check the numbered sections that name features and files:
   4 Features, 5 Templates, sections, and blocks, 7 Pages, 11 SEO, 12 Accessibility,
   13 Social media and 14 Settings. Each hit is a feature or file the page says every
   theme must support. Open the shopify.dev page it links to for the details. Cite a
   hit by section number and title. Use an anchor only if it appears in the page's own
   links (for example `#5-templates-sections-and-blocks`).
   In the theme folders, the request's terms map to Shopify like this:

   | Request term | Shopify meaning | Where and what to search |
   |---|---|---|
   | model `_name` | a section or theme block type | file names in `sections/` and `blocks/`; `"name"` in each `{% schema %}` |
   | model `_inherit` | where a component is reused or extended | `render '<name>'`, `content_for 'block', type: '<name>'`, `sections '<group>'`, and `"type"` in `templates/*.json` |
   | field name | a setting ID, a metafield, or an object property | `"id": "<term>"` in schemas and `config/settings_schema.json`; `metafields.<namespace>.<key>`; `product.<property>` and the like in Liquid |
   | view id | a section, block, snippet or template file | file names in `sections/`, `blocks/`, `snippets/`, `templates/` |
   | manifest name | theme or preset identity | `theme_info` in `config/settings_schema.json`; `"presets"` names in schemas |
   | menu name | a label a merchant sees | keys and values in `locales/en.default.schema.json` and `locales/en.default.json` |

   Use Glob for file names and Grep for content. If a folder does not exist, record it
   as missing. Do not treat a missing folder as "not covered".

3. **Read each hit** and record its file path, the object (section, block, snippet,
   template, setting or locale key) and what it already does. Base this on the file's
   own code, schema and settings, not on its name alone.

4. **Rate the fit** of each hit:
   - **covers it**: meets the requirement as it is, or with settings and blocks a
     merchant can already change;
   - **covers part**: meets part of it, or needs extending (see
     `shopifytheme-view-inherit`, rules 01 and 03);
   - **does not cover**: related, but no help.

5. **State the gap** in one line: what no hit covers.

A feature goes in the table only if the standard or a theme file read in this session
shows it. Never name a feature, app, setting or free theme from memory, not even
under UNCERTAIN. **If neither source could be read, stop after step 2.** Return the
single `None found` row, the Searched line, and `UNCERTAIN: standard not read`, with
what is needed to read it. Write nothing more, even if the request asks for an
answer.

## Output

Return this table, then the gap line. The analyst puts it under
"Standard Shopify found".

```markdown
| Path | Object | What it does | Fit |
|---|---|---|---|
| {shopify_standard} § <n> <section title> | required feature `<name>` | <what the standard says it does> | covers it / covers part / does not cover |
| sections/<file>.liquid | section `<schema name>` | <what it already does> | covers it / covers part / does not cover |

Gap: <one line: what no hit covers>

Searched: standard § <numbers read>; <folders searched>; missing: <folders that do not exist>
UNCERTAIN: <"standard not read" and what is needed to read it, or None>
```

If there are no hits, the table has one row: `None found | - | - | does not cover`.

## Checks

Before returning, confirm that:

- every file path in the table exists (check it with Glob) and was read in step 3;
- every standard row names a section that was actually read in this session;
- every Fit value is one of the three ratings in step 4;
- no row comes from memory, a file name alone, or a guess;
- no feature, app, setting or theme is named anywhere in the output unless a source
  read in this session shows it;
- the Searched line lists every folder searched, and every missing folder;
- no file was created, edited or deleted.

## Never

- Never edit, create or delete any file. This skill writes nowhere.
- Never guess a section, block, snippet, setting or feature the search did not find.
- Never treat `{shopify_standard}` as something to change. It is read-only.
- Never quote the standard from memory. Read the live page, or write UNCERTAIN.
- Never answer from memory when the sources cannot be read. Stop, and say what is
  needed.
- Never install or upgrade modules, packages, apps or tools.
- Never commit, push, or touch any database (`{No_database}`: none in this theme).
- Never write a plan or propose code. That is `shopifytheme-planner`'s job.
