# Skill Format Check

Checked on 2026-12-30 against the tools installed on this machine. Claude Code is
**2.1.358** (`claude --version`), installed at `~/.local/bin/claude`. **Cursor is not
installed:** `which cursor cursor-agent` found nothing, and `~/.cursor`,
`~/.config/Cursor` and `/opt/cursor*` do not exist. So only Claude Code could be tested.

Test setup: a throwaway git project in the session scratchpad, outside this repository,
held five probe skills. They were run with `claude -p`.

| Probe | Where | Frontmatter |
|---|---|---|
| `probe-auto` | `.claude/skills/` | `name` and `description`, plus a supporting file `ref.md` holding a token |
| `probe-manual` | `.claude/skills/` | `name`, `description` and `disable-model-invocation: true` |
| `probe-noname` | `.claude/skills/` | `description` only |
| `probe-nodesc` | `.claude/skills/` | `name` only |
| `probe-cursor` | `.cursor/skills/` | `name` and `description` |

| Item | Claude Code | VERIFIED or UNVERIFIED | How you checked |
|---|---|---|---|
| Skill folders each tool reads | **Claude Code reads:** project `.claude/skills/<name>/SKILL.md`; user `~/.claude/skills/<name>/SKILL.md`; skills from installed plugins, named `plugin:skill` (for example `expo:eas-hosting`). **It does not read** `.cursor/skills/`. **Cursor:** not installed, so not checked. | VERIFIED for Claude Code. UNVERIFIED for Cursor. | The `system/init` message of `claude -p --output-format stream-json --verbose` lists the loaded skills. It listed all four `.claude/skills/` probes, both user skills in `~/.claude/skills/` (`icreative-instagram-flow`, `shopify-app-audit`) and plugin skills such as `expo:*`. `probe-cursor` was missing from the list. |
| Whether Claude loads `.claude/skills/` | **Yes**, from the project folder Claude Code runs in. | VERIFIED | All four probes appeared in `slash_commands` in the init message. Asking "Give me the probe-auto token." made the model call `Skill {"skill":"probe-auto"}` by itself (seen in the stream-json `tool_use`). This repository's own `.claude/skills/` is empty, so nothing from it loads today. |
| Required frontmatter fields | **None are strictly required for the skill to load and run.** With no `name`, the skill takes the folder name: `/probe-noname` worked. With no `description`, the skill still loads and runs: `/probe-nodesc` worked, and the model called `Skill {"skill":"probe-nodesc"}` when asked for it by name. But a skill with no `description` was left out of the init message's `skills` list. So in practice `description` is needed for the model to find a skill by what it does. | VERIFIED | Ran `/probe-noname` (returned `NONAME-TOKEN-2290`) and `/probe-nodesc` (returned `NODESC-TOKEN-8812`). Compared the init message's `skills` field (`probe-auto`, `probe-manual`, `probe-noname`) with `slash_commands` (all four). Not tested: whether a skill with no description is ever picked automatically when the request doesn't name it. |
| Field that makes a skill manual only | **`disable-model-invocation: true`.** The model's Skill tool refuses it, but a person can still type it. The binary also contains a related key, `user-invocable-only`, which was not tested. | VERIFIED (`disable-model-invocation`). UNVERIFIED (`user-invocable-only`). | Asked the model to run `probe-manual`. It answered that the Skill tool refused, because only the user can start it. Typing `/probe-manual` returned `MANUAL-TOKEN-4410`. The binary contains the strings `disable-model-invocation`, `user-invocable-only` and "Claude cannot run a skill set to `disable-model-invocation` or `user-invocable-only`". |
| How to call a skill by name | **A person** types `/<name>`, for example `/probe-auto`, with optional text after it as arguments. Plugin skills are `/<plugin>:<skill>`. **The model** calls the `Skill` tool with `{"skill": "<name>"}`. | VERIFIED (both, and the `/<plugin>:<skill>` naming). UNVERIFIED (passing arguments). | `/probe-manual`, `/probe-noname` and `/probe-nodesc` ran through `claude -p`. The model's `Skill` tool calls showed up in the stream-json `tool_use` blocks. Plugin skill names with a colon appear in the init `slash_commands`. Arguments were not tested. |
| How to list loaded skills | **Interactive session:** the built-in `/skills` command (binary text: "List available skills"). **Non-interactive:** the `skills` and `slash_commands` fields of the `system/init` message from `claude -p --output-format stream-json --verbose`. | VERIFIED that `/skills` exists and is interactive only. UNVERIFIED what `/skills` shows in an interactive session. VERIFIED for the init-message fields. | `claude -p "/skills"` replied "/skills isn't available in this environment" with cost 0 and 0 turns: the CLI recognised it and ran no model. A made-up `/zzqnotacommand` instead got "isn't a command in this session" and used a model turn. The init-message fields were read with Python (see the first row). No interactive session was opened. |
| Supporting-file support | **Yes.** Extra files can sit in the skill folder next to `SKILL.md`. They are **not loaded automatically**: the model reads them with the `Read` tool when `SKILL.md` tells it to. | VERIFIED | `probe-auto/SKILL.md` said to read `ref.md`. Stream-json showed `Skill {"skill":"probe-auto"}` followed by `Read …/.claude/skills/probe-auto/ref.md`, and the answer was `SUPPORT-TOKEN-7731`, a token that exists only in `ref.md`. The user skill `icreative-instagram-flow` also keeps `references/` and `project/` folders next to its `SKILL.md`. |

**Not tested, and relevant to `SKILLS-DESIGN.md`:** whether a subagent from
`.claude/agents/` can load a skill. All five agent `tools` lines leave out `Skill`.
