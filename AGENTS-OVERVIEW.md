# Agents Overview

A short guide for new team members to the five Claude Code subagents in this repo.
The details are in `AGENTS-DESIGN.md`, `AGENT-FORMAT-CHECK.md`,
`AGENTS-VALIDATION-REPORT.md` and `AGENTS-TEST-REPORT.md`.

## 1. The agents

| Agent | Job | Read-only or write | Write scope | Call in Claude Code | Call in Cursor |
|---|---|---|---|---|---|
| `shopifytheme-analyst` | Turns a requirement into a brief: restates it, checks what already exists in the theme, lists assumptions and open questions. | Read-only (`Read, Grep, Glob`) | None | `@agent-shopifytheme-analyst`, or just describe a new requirement. Claude Code picked it automatically in test T1. | UNVERIFIED: Cursor is not installed on the dev machine (see AGENT-FORMAT-CHECK.md). |
| `shopifytheme-planner` | Writes the implementation plan from a brief. The plan ends with `WAITING FOR HUMAN APPROVAL`. | Read-only (`Read, Grep, Glob`) | None | `@agent-shopifytheme-planner`, or hand over a brief and ask for a plan. Picked automatically in test T2. | UNVERIFIED |
| `shopifytheme-developer` | Implements an approved plan and nothing more. Refuses a plan that has no approval. | Write (`Read, Grep, Glob, Edit, Write, Bash`) | Only the files the approved plan lists, inside `assets/`, `blocks/`, `config/`, `layout/`, `locales/`, `sections/`, `snippets/`, `templates/`. Deletes, renames and `config/settings_data.json` only with explicit approval. | `@agent-shopifytheme-developer` | UNVERIFIED |
| `shopifytheme-tester` | Writes and runs tests for a change and reports every result word for word. | Write (`Read, Grep, Glob, Edit, Write, Bash`) | `tests/` folders only | `@agent-shopifytheme-tester` | UNVERIFIED |
| `shopifytheme-reviewer` | Reviews a finished change against the rules: boundary check first, then findings (BLOCK, FIX or NOTE) and a verdict. | Read-only (`Read, Grep, Glob`) | None | `@agent-shopifytheme-reviewer`. It cannot run git, so give it the diff. | UNVERIFIED |

All five use `model: inherit`. To run a whole session as one agent, use `claude --agent <name>`
(tested). The `readonly` key in each file is not enforced by Claude Code. Only the `tools`
line limits what an agent can do.

## 2. Workflow

1. **Understand.** `shopifytheme-analyst` writes the brief.
2. **HUMAN GATE:** a person answers every UNCERTAIN open question in the brief.
3. **Check standard.** The analyst searches the theme for existing sections, blocks and
   snippets to reuse. No agent file formally owns this step yet (validation report, issue 7).
4. **Plan.** `shopifytheme-planner` writes the plan and ends with `WAITING FOR HUMAN APPROVAL`.
5. **HUMAN GATE:** a person approves or rejects the plan. They also give a separate yes or no
   for each gated action in it: deleting or renaming files or setting IDs, editing
   `config/settings_data.json`, adding a dependency or tracking, or changing breakpoints.
6. **Implement.** `shopifytheme-developer` changes only the approved files and runs the lint
   commands.
7. **HUMAN GATE (only if needed):** if the work needs a file or change outside the approved
   plan, it goes back to the planner and a person approves the new plan.
8. **Verify.** `shopifytheme-tester` writes tests in `tests/` and runs the commands listed in
   `facts.md`.
9. **Report.** `shopifytheme-reviewer` reviews the change and gives a verdict: BLOCKED,
   CHANGES NEEDED or READY FOR HUMAN REVIEW.
10. **HUMAN GATE:** a person reviews the verdict and decides whether to accept the change.
11. **HUMAN GATE:** a person approves each of these separately: any `shopify theme push` or
    `pull` (non-live theme only, with `--nodelete`), any `shopify theme publish`, and any git
    commit, push or merge. No agent does any of these.

## 3. Where agent files live

- Agent files live in **`.claude/agents/`**, one Markdown file per agent. The file name
  matches the agent's `name`. Claude Code reads this folder (verified on this machine).
- Each file has five frontmatter keys (`name`, `description`, `tools`, `readonly`, `model`)
  and five body sections (Role, Inputs, Steps, Output format, Never).
- `shopify-theme-reviewer.md` in the same folder is an old, empty file (0 bytes). It loads as
  nothing and shadows nothing. Removing it needs approval.
- `shopifytheme-analyst.md` is currently read-only on disk (`-r--r--r--`). Unlock it only with
  the owner's agreement.
- The agent files are **not committed to git yet** (`.claude/` is untracked).

**Why `.cursor/agents/` stays empty.** The folder does not exist, and it should not be created.
- Keeping agents in one folder means there is a single source of truth, so no second copy can
  drift.
- The team's concern is that a same-named file in `.cursor/agents/` could override ours in
  Cursor. That is UNVERIFIED, because Cursor is not installed here.
- Claude Code does not read `.cursor/agents/` at all (verified).

## 4. How to add or change an agent

1. **Edit** the file in `.claude/agents/`.
   - Keep the five keys in order.
   - Start `description` with "Use" and say when to delegate.
   - Use `Read, Grep, Glob` for read-only agents.
   - Use `model: inherit`.
   - Keep the body to 30-80 lines in the five sections.
   - Make the Never section cover the code boundary.
   - Refer to `.claude/rules/` by number. Do not copy the rules in.
2. **Run step 07 (validation).** Repeat the checks in `AGENTS-VALIDATION-REPORT.md` for the
   changed agent: YAML, keys, sections, line count, handoffs and shadowing. Fix any FAIL.
3. **Run step 08 (tests).** Repeat the relevant tests from `AGENTS-TEST-REPORT.md` with
   `claude -p` and read the transcript. Check which agent was used, and that nothing was
   written that should not be.
4. **Get approval** from the owner (Section 5) before the change is committed. Committing and
   pushing need approval under `.claude/rules/01-project-governance.md`.

UNCERTAIN: the request named these steps "december 07" and "december 08". This guide assumes
they mean the validation run (07) and the test run (08). Confirm with the owner.

## 5. Owner

**Owner: UNKNOWN.** A person must be named here before sign-off.
