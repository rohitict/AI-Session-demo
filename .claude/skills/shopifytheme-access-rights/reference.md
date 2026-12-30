# Access rights reference

Open this at step 2 of `SKILL.md`. It holds the access table's column order, the row
ID pattern, the approval record template (the theme's "record rule") and a summary of
each agent's scope.

## Access table column order

The access table is this theme's counterpart of an access CSV. Its columns, in order:

| # | Column | Values |
|---|---|---|
| 1 | `ID` | the row ID pattern below |
| 2 | `Path or action` | a repository path (`sections/hero.liquid`) or an action (`shopify theme push`) |
| 3 | `Agent` | `analyst`, `planner`, `developer`, `tester`, `reviewer` or `person` |
| 4 | `R` | read: `yes` / `no` |
| 5 | `W` | write (change an existing file): `yes` / `no` |
| 6 | `C` | create (a new file): `yes` / `no` |
| 7 | `D` | delete or rename: `yes` / `no` |
| 8 | `Decision` | `allowed` / `gated` / `blocked` |
| 9 | `Rule` | rule numbers, for example `01`, `01, 03` |
| 10 | `Merchant data` | IDs renamed or removed, merchant files touched, or `None` |

## Row ID pattern

`access_<path_slug>_<agent>`

- `<path_slug>`: the path in lowercase, with `/`, `.` and `-` replaced by `_`, and the
  file extension dropped.
- `<agent>`: the short agent name from column 3.

Examples:

| Path or action | Agent | ID |
|---|---|---|
| `sections/hero-banner.liquid` | developer | `access_sections_hero_banner_developer` |
| `config/settings_data.json` | developer | `access_config_settings_data_developer` |
| `tests/hero-banner.md` | tester | `access_tests_hero_banner_tester` |
| `shopify theme push` | developer | `access_shopify_theme_push_developer` |

The ID is stable, so a reviewer finding can point to it.

## Approval record template

This is the theme's counterpart of a record rule. Write one record for each gated row.

```markdown
- ID: access_<path_slug>_<agent>
  Action: <create / change / delete / rename / run> <path or command>
  Why gated: <rule 01 approval_required_before item, or rule 03 / 04 reason>
  Merchant data: <IDs renamed or removed, or merchant files touched, or None>
  Store-specific content: <None, or what must move into settings, metafields or locales>
  Approved by a person: <yes / no / pending>
  Evidence: <where the yes is recorded, for example the plan approval message>
```

`Approved by a person` is filled in only from a person's own words. An agent never
writes `yes` for itself.

## Agent scope summary

This is a summary of the agent files in `.claude/agents/` as of 2026-12-30. **If an
agent file differs from this table, the agent file wins.** Re-read the files before
relying on it.

| Agent | R | W / C | D | Scope and limits |
|---|---|---|---|---|
| `shopifytheme-analyst` | yes | no | no | Read-only (`Read, Grep, Glob`). |
| `shopifytheme-planner` | yes | no | no | Read-only (`Read, Grep, Glob`). Plans paths only inside the theme folders. |
| `shopifytheme-developer` | yes | yes, only files the approved plan lists, inside `assets/`, `blocks/`, `config/`, `layout/`, `locales/`, `sections/`, `snippets/`, `templates/` | gated | Delete, rename and `config/settings_data.json` only with that exact approval. |
| `shopifytheme-tester` | yes | yes, only inside `tests/` | no | Never changes theme code to pass a test. |
| `shopifytheme-reviewer` | yes | no | no | Read-only (`Read, Grep, Glob`). Finds problems, never fixes them. |
| person | yes | yes | yes | The only one who approves (gates G1 to G7 in `AGENTS-DESIGN.md`). |

Always blocked, for every agent: anything in rule 01 `never` and rule 07
`forbidden_flags`. Gated for every agent: anything in rule 01
`approval_required_before`.
