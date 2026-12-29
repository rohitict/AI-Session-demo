# Agents Validation Report

Checked on 2026-12-29. Scope: the five agent files in `.claude/agents/`, checked against
`AGENTS-DESIGN.md` and the standing instructions given for the agent files.

**How it was checked**

- A Python script with PyYAML parsed every file. It checked: frontmatter keys and their
  order, `name` against the filename, the description, `tools`, `readonly`, `model`, quoted
  values, body sections outside code fences, balanced code fences, and body line count.
- Each Never section, each handoff and each description was read by hand.
- Shadowing: `~/.claude/agents/`, `/var/www/html/.claude/agents/`,
  `/var/www/.claude/agents/`, plugin agents under `~/.claude/plugins/` and
  `/etc/claude-code/` were checked.
- Loading: as each file was created, this Claude Code session listed it as an available
  agent type. That shows all five load. The four files edited in Part 3 were not reloaded
  in a new session.

**Scoring rule.** Where an agent file differs from `AGENTS-DESIGN.md` because a later
explicit user instruction required it, the cell reads "Deviation (user instruction)" and
counts as a pass. User instructions rank above the design (rule 01 precedence). Any other
difference is a FAIL.

---

## Part 1: Per-agent checks (before fixes)

| File | YAML valid | Name matches file | Description says when to delegate | Tools match design | readonly matches design | model is inherit | Five body sections in order | Never section covers the code boundary | Line count (body) | PASS or FAIL |
|---|---|---|---|---|---|---|---|---|---|---|
| `shopifytheme-analyst.md` | Yes | Yes | Yes ("Use first for any new Shopify requirement...") | Deviation (user instruction): design had read-only Bash, the standing rule gives read-only agents `Read, Grep, Glob` | Yes (`true`) | Yes | Yes | Yes ("Never edit, create or delete any file") | 61 | **PASS** |
| `shopifytheme-planner.md` | Yes | Yes | Yes ("Use after shopifytheme-analyst has produced a brief...") | Yes (`Read, Grep, Glob`) | Yes (`true`) | Yes | Yes | Yes ("Never plan a path outside the theme folders") | 77 | **PASS** |
| `shopifytheme-developer.md` | Yes | Yes | Yes ("Use only after a person has approved...") | Yes (`Read, Grep, Glob, Edit, Write, Bash`) | Yes (`false`) | Yes | Yes | **No.** It bans platform, purchased-theme and app code, but the theme-folder limit appears only in Steps | 66 | **FAIL** |
| `shopifytheme-tester.md` | Yes | Yes | Yes ("Use after shopifytheme-developer finishes...") | Deviation (user instruction): the design had read-only tools plus Chrome; the user's request asked for `Edit, Write, Bash` | Deviation (user instruction): the design had read-only, the user's request asked for `false` | Yes | Yes | Yes ("Never write or edit any file outside a tests/ folder") | 62 | **PASS** |
| `shopifytheme-reviewer.md` | Yes | Yes | Yes ("Use proactively before any merge or approval...") | Deviation (user instruction): design had read-only Bash, the standing rule gives `Read, Grep, Glob` | Yes (`true`) | Yes | Yes | Yes ("Never edit, create or delete any file") | 68 | **PASS** |

All five files also pass these standing-instruction checks:
- The five keys appear in the required order.
- No value is quoted.
- Each description is two sentences and starts with "Use".
- Each body is 30 to 80 lines.
- Code fences are balanced.

---

## Part 2: Cross-checks

| Cross-check | Result | Evidence |
|---|---|---|
| No two descriptions claim the same trigger | **PASS after fix** | The five triggers are distinct: new requirement; after a brief; after approval; after the developer; before merge or approval. One overlap was found: the reviewer's "before any ... approval" also matches the plan-approval gate, so Claude might hand it a plan. Fixed in Part 3 (issue 5). |
| Every workflow step in AGENTS-DESIGN.md has exactly one owning agent | **FAIL (open)** | Understand: analyst. **Check standard: no file claims it.** Plan: planner. Approve: a person, by design. Implement: developer. Verify: tester. Report: unclaimed until fixed (issue 6). Check standard stays open (issue 7). |
| Each agent's Output format matches the next agent's Inputs | **FAIL (open)** | Analyst Brief to planner: matches the planner's Inputs, but **the analyst says it hands to shopifytheme-reviewer**, which takes no brief (issue 8, open). The planner listed a reviewer "standards check" that no agent produces (issue 2, fixed). Planner Plan to person to developer: matches; Risks lists the approvals and the developer takes a yes or no for each. Developer Change set to tester: matches. The tester expected a "test plan" while the planner's heading is "Tests" (issue 3, fixed). Tester Test report to reviewer: matches. Reviewer Review to person: matches, but it is not the rule 01 report the design calls for (issue 10, open). |
| No agent can approve, commit, push, or touch a database other than {No_need} (none) | **FAIL (open, enforcement)** | All five Never sections forbid approving, committing, pushing, installing and any database. The analyst, planner and reviewer have no Bash, Edit or Write, so they **cannot** do these things. The developer and tester have `Bash`, so the limit for them is only an instruction: Bash could still run `git commit`, `git push` or `shopify theme push`. Only five frontmatter keys are allowed, so `disallowedTools` and `hooks` can't block it (issue 9, open). No agent has a database tool. |
| .claude/agents/ does not contain a file that shadows ours | **PASS** | The folder holds six files: our five plus `shopify-theme-reviewer.md` (0 bytes, no frontmatter, a different name). Claude Code takes an agent's identity from `name`, and this session's agent list never showed it, so it shadows nothing. No other agent folder exists (user, parent folders, plugins, managed). It is clutter only (issue 14). |

---

## Part 3: Issues

| # | Issue | File | Status | Action |
|---|---|---|---|---|
| 1 | The Never section did not state the theme-folder write limit. | developer | **Fixed** | Added "Never write outside the theme folders listed in Steps." |
| 2 | Inputs listed a reviewer "standards check" that no agent produces. | planner | **Fixed** | Removed that input line. |
| 3 | The input asked for the plan's "test plan", but the planner's heading is "Tests". | tester | **Fixed** | Changed to "with its Tests section". |
| 4 | The UNCERTAIN rule covered only missing commands. The standing instruction covers anything uncertain. | tester | **Fixed** | Added "Never guess. Write UNCERTAIN and ask." |
| 5 | The trigger "before any merge or approval" also matched plan approval. | reviewer | **Fixed** | The second sentence of the description now reads "It reviews a finished change set, not a plan, ...". The required opening sentence is unchanged. |
| 6 | The Report step had no owner. | reviewer | **Fixed** | Added "You own step 7 of the workflow: Report." to Role. |
| 7 | The Check standard step has no owner. Your analyst request said the analyst covers "checking standard shopify", and analyst step 3 does it. The design assigns it to the reviewer instead. | analyst | **Open, blocked** | `shopifytheme-analyst.md` is read-only (`-r--r--r--`, locked at 15:59 by someone other than me). Proposed fix: Role becomes "You own steps 1 and 2 of the workflow: Understand and Check standard." Needs your OK to unlock the file. |
| 8 | The analyst hands its brief to shopifytheme-reviewer, but the planner is the agent that takes the brief. | analyst | **Open, blocked** | Same lock. Proposed fix: "You hand your brief to shopifytheme-planner." |
| 9 | The developer and tester have unrestricted `Bash`, so their bans on commit, push and deploy are instructions only. `readonly` does not enforce anything: Claude Code ignores unknown keys (see AGENT-FORMAT-CHECK.md). | developer, tester | **Open, needs approval** | Cannot be fixed inside the five allowed frontmatter keys. Option: deny rules in `.claude/settings.json` for `git commit`, `git push`, `shopify theme push`, `shopify theme publish`, `shopify theme pull`, and package installs. Changing settings needs your approval. |
| 10 | The reviewer output (Changed files, Boundary check, Findings table, Verdict) is not the rule 01 report the design expects for step 7. | reviewer | **Open, your decision** | You specified this output format. Either accept the verdict as the report, or add the rule 01 report fields. |
| 11 | AGENTS-DESIGN.md is out of date. It still shows read-only Bash for the analyst and reviewer, a read-only tester with Chrome, and the reviewer owning Check standard. | AGENTS-DESIGN.md | **Open** | Not an agent file, so not changed here. Update it if you want the design to match. |
| 12 | The tester has no browser tools, so rule 07's 375 to 1920 px, console and keyboard checks are not covered. | tester | **Open, your decision** | Add browser tools to the tester, or assign these checks to a person. |
| 13 | The Shopify CLI crashes on this machine's Node v18.20.8, so the developer and tester will report Theme Check as NOT RUN. | environment | **Open, needs approval** | Upgrade Node. Agents may not install or upgrade tools. |
| 14 | The empty `shopify-theme-reviewer.md` sits next to our files. | .claude/agents/ | **Open, needs approval** | Shadows nothing. Deleting it needs approval under rule 01. |

### Part 1 re-run for the fixed files (after fixes)

| File | YAML valid | Name matches file | Description says when to delegate | Tools match design | readonly matches design | model is inherit | Five body sections in order | Never section covers the code boundary | Line count (body) | PASS or FAIL |
|---|---|---|---|---|---|---|---|---|---|---|
| `shopifytheme-planner.md` | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | 76 | **PASS** |
| `shopifytheme-developer.md` | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes (new Never line) | 67 | **PASS** |
| `shopifytheme-tester.md` | Yes | Yes | Yes | Deviation (user instruction) | Deviation (user instruction) | Yes | Yes | Yes | 63 | **PASS** |
| `shopifytheme-reviewer.md` | Yes | Yes | Yes (sentence 2 clarified, still two sentences) | Deviation (user instruction) | Yes | Yes | Yes | Yes | 69 | **PASS** |
| `shopifytheme-analyst.md` | Not re-run: unchanged, because the file is locked | | | | | | | | 61 | **PASS** (Part 1); issues 7 and 8 open |

**Overall:** all five files pass Part 1. Part 2 still has three open failures: Check standard
has no owner, the analyst names the wrong handoff target, and Bash limits are not enforced.
Two of these need the analyst file unlocked. The third needs a settings change.
