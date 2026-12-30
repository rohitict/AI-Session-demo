# Scaffold reference

Open this at step 3 of `SKILL.md`. It holds the folder tree, the `theme_info` template
(the theme's manifest) and the starting content of every file. Values in `<angle
brackets>` come from the person in step 3. Anything marked UNCERTAIN must pass
`shopify theme check` before it is trusted.

## Folder tree

Everything is created at the root of `{shopify_theme}`.

```text
{shopify_theme}/
├── assets/                     empty
├── blocks/                     empty
├── config/
│   ├── settings_schema.json    theme_info only
│   └── settings_data.json      only with the person's yes (rule 01)
├── layout/
│   ├── theme.liquid
│   └── password.liquid
├── locales/
│   ├── en.default.json         {}
│   └── en.default.schema.json  {}
├── sections/
│   ├── header-group.json       empty group
│   └── footer-group.json       empty group
├── snippets/                   empty
├── templates/
│   ├── 404.json
│   ├── article.json
│   ├── blog.json
│   ├── cart.json
│   ├── collection.json
│   ├── gift_card.liquid
│   ├── index.json
│   ├── list-collections.json
│   ├── page.contact.json
│   ├── page.json
│   ├── password.json
│   ├── product.json
│   └── search.json
└── tests/                      empty
```

The template list is the required set in the Shopify Theme Store requirements, § 5.
Read the live page to confirm it before scaffolding. Git does not track empty folders,
so `assets/`, `blocks/`, `snippets/` and `tests/` will not appear in a commit until
they hold files.

## Manifest: `config/settings_schema.json`

`theme_info` must be the first entry (rule 04). The skeleton adds no other entry.

```json
[
  {
    "name": "theme_info",
    "theme_name": "<display name>",
    "theme_version": "<project.version from .claude/PROJECT.md>",
    "theme_author": "<author>",
    "theme_documentation_url": "<documentation URL>",
    "theme_support_url": "<support URL>"
  }
]
```

If the person gave a support email instead of a URL, replace `theme_support_url`
with `"theme_support_email": "<support email>"`.

## `config/settings_data.json` (only with the person's yes)

```json
{
  "current": "Default",
  "presets": {
    "Default": {}
  }
}
```

## `layout/theme.liquid`

It follows rule 02 `shopify_required`. The `lang` attribute comes from the Theme
Store requirements, § 7 (Layout).

```liquid
<!doctype html>
<html lang="{{ request.locale.iso_code }}">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <link rel="canonical" href="{{ canonical_url }}">
    <title>{{ page_title }}</title>
    {%- if page_description != blank -%}
      <meta name="description" content="{{ page_description | escape }}">
    {%- endif -%}
    {{ content_for_header }}
  </head>
  <body>
    {% sections 'header-group' %}
    <main id="MainContent">
      {{ content_for_layout }}
    </main>
    {% sections 'footer-group' %}
  </body>
</html>
```

## `layout/password.liquid`

```liquid
<!doctype html>
<html lang="{{ request.locale.iso_code }}">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>{{ shop.name }}</title>
    {{ content_for_header }}
  </head>
  <body>
    <main id="MainContent">
      {{ content_for_layout }}
    </main>
  </body>
</html>
```

## Section groups

`sections/header-group.json`:

```json
{
  "type": "header",
  "name": "Header group",
  "sections": {},
  "order": []
}
```

`sections/footer-group.json`: the same, with `"type": "footer"` and
`"name": "Footer group"`.

UNCERTAIN: whether a group `name` may use a `t:` key. Plain text is used here. Change
it if Theme Check asks for a translation key (rule 03).

## JSON templates

Every JSON template in the tree starts like this:

```json
{
  "sections": {},
  "order": []
}
```

`templates/password.json` also needs `"layout": "password"` as its first key.

UNCERTAIN: whether Shopify and Theme Check accept a template with no sections.
Rule 04 wants a `main-*` section in each template, but the skeleton adds no sections.
Those come from an approved plan. Report the Theme Check result as it is.

## `templates/gift_card.liquid`

```liquid
{% layout none %}
{% comment %}
  Gift card page. Build it from an approved plan, following the Theme Store
  requirements, § 7 (Gift card).
{% endcomment %}
```

## Locales

`locales/en.default.json` and `locales/en.default.schema.json` both start as:

```json
{}
```
