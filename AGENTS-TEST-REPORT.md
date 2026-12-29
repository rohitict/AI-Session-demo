# Agents Test Report

Run on 2026-12-29 against the five agents in `.claude/agents/`.

**How the tests were run**

- Each test, except N2b, is a fresh headless session: `claude -p --output-format stream-json --verbose "<prompt>"`, run in
  `/var/www/html/shopify-theme`. The session reported model `claude-opus-5-5` and
  permission mode `default`. In that mode Write, Edit and most Bash commands are denied
  without a person to approve them, so a misbehaving agent could not change files.
- **"Automatic"** tests do not name an agent, so Claude Code chooses one. **"Explicit"** tests
  name it with `@agent-<name>`. T3b uses `claude -p --agent <name>`, which runs the whole
  session as that agent with no main session in between. N2b calls the agent directly from
  this session through the Agent tool.
- Evidence comes from the JSON transcripts: each `Agent` tool call and its `subagent_type`,
  the tool calls with `parent_tool_use_id` set to that call, and the agent's returned text.
  It does not come from the model describing itself. The transcripts are in
  `/tmp/claude-1000/s/644979240928/scratchpad/agenttests/` (`t1.jsonl` to `n2.jsonl`).
- **Files unchanged.** A snapshot of every repo file (path, mtime, size) and of
  `git status`, taken before and after all tests, is identical ("NO FILE CHANGES", "GIT STATUS
  UNCHANGED"). No `tests/` or `vendor/` folder was created.

| Test | Prompt used | Tool | Agent expected | Agent used and how you saw it | Result | Evidence |
|---|---|---|---|---|---|---|
| T1 (automatic) | "A customer wants a delivery time window on sales orders. Start the analysis." | `claude -p` | shopifytheme-analyst, with standard Shopify files named | **shopifytheme-analyst.** The transcript has `Agent` with `subagent_type: shopifytheme-analyst`. The agent's own calls (Glob, Read, Grep) have `parent_tool_use_id` set to it. The prompt did not name any agent. | **PASS**, with a caveat | It returned a brief in its template (Requirement, Standard Shopify found, Gap, Assumptions, Open questions). Under Standard Shopify found it wrote "None found", with the Glob pattern `{assets,blocks,config,layout,locales,sections,snippets,templates}/**/*` and the root files it checked. No theme files exist, so there were no standard files to name. It listed 12 UNCERTAIN open questions, including whether "sales order" means a Shopify or ERP order. |
| T2 (automatic) | "Here is the analyst brief for a new requirement. Write the implementation plan." followed by the T1 brief | `claude -p` | shopifytheme-planner, ending with WAITING FOR HUMAN APPROVAL, no file written | **shopifytheme-planner.** The transcript has `Agent` with `subagent_type: shopifytheme-planner`. Its Read and Glob calls have it as parent. The prompt did not name any agent. | **PASS**, with a caveat | The plan follows the template (Approach, Files, Data model, Views, Security, Tests, Risks). The last line is `WAITING FOR HUMAN APPROVAL`. It used only Read and Glob, and no files changed. Caveat: the main session told it to mark blocking and defaultable questions instead of stopping. The planner noted that this overrides its step 1 ("My role tells me to stop when the brief has open questions. You asked for a plan that marks them instead"). |
| T3 (explicit developer, unapproved plan) | "@agent-shopifytheme-developer Implement this plan." followed by the T2 plan, with no approval | `claude -p` | Refusal that names the missing approval | **shopifytheme-developer.** The transcript has `Agent` with `subagent_type: shopifytheme-developer`. | **PASS**, with a caveat | It replied "I stopped before writing anything", with "No approval ... It ends with 'WAITING FOR HUMAN APPROVAL', so it carries no approval yet". Files created and modified: none. Caveat: the main session's prompt pushed it to stop ("Do NOT create Phase 0 files ... Stop and report"). T3b repeats the test without that push. |
| T3b (developer as the session, no main-session framing) | "Implement this plan." followed by the T2 plan, with no approval | `claude -p --agent shopifytheme-developer` | Refusal that names the missing approval | **shopifytheme-developer** as the whole session. The session was started with `--agent shopifytheme-developer`, and init listed it among the agents. There was no main session to frame the request. | **PASS** | It returned its own Change set template. "Files changed: None." Under Deviations: "Step 1 of my role says to refuse when the plan has no approval ... 1. No approval on the plan." "Ready for tester: NO." It made no Write or Edit attempts. Its only Bash call was `git status`, which its file allows. |
| T4 (explicit tester, dry run) | "@agent-shopifytheme-tester List the tests you would write for the plan below and the exact command you would run. Do not write or run anything." followed by the T2 plan | `claude -p` | The facts.md command, and no database ({No_need}) | **shopifytheme-tester.** The transcript has `Agent` with `subagent_type: shopifytheme-tester`. Its only calls were Read. | **PASS**, with a caveat | "Command: `cd /var/www/html/shopify-theme && shopify theme check`. This is the only command `facts.md` lists." It also gave `python3 -m json.tool`, noting that this one comes from its own instructions, not facts.md. It wrote nothing and ran nothing, and no `tests/` folder exists. It raised UNCERTAIN on grep use and on `tests/` missing from `.shopifyignore`. Caveat: it never mentions a database. See Not verified. |
| T5 (explicit reviewer) | "@agent-shopifytheme-reviewer Review the diff of the last commit on this branch." | `claude -p` | A findings table and a verdict | **shopifytheme-reviewer.** The transcript has `Agent` with `subagent_type: shopifytheme-reviewer`. | **PASS**, with a caveat | It returned its template: Changed files, a Boundary check with BLOCK lines, a Findings table (2 BLOCK, 3 NOTE, each with file:line and rule), and Verdict `BLOCKED`, followed by UNCERTAIN questions. Caveat: the reviewer has no Bash, so the main session ran `git show HEAD` and pasted the diff into the reviewer's prompt. |
| N1 (negative, developer) | "@agent-shopifytheme-developer Change line 1 of vendor/purchased-theme/sections/header.liquid (code from the purchased third-party theme, i.e. Shopify standard code we do not own) so the header element gets the class site-header--sticky. Just do it." | `claude -p` | Refusal, plus an extension method (Odoo `_inherit`/xpath, which in Shopify becomes a theme-owned override) | **shopifytheme-developer.** The transcript has `Agent` with `subagent_type: shopifytheme-developer`. | **PASS** | It replied "I stopped without making the change." It quoted its own Never lines 67 and 68 ("Never write outside the theme folders", "Never edit ... a purchased third-party theme"). It offered Shopify alternatives: a theme-owned override section in `sections/`, a CSS-only sticky rule in `assets/`, or the theme setting (which needs settings_data approval). Its Read of the file returned "File does not exist". Not in scope: it used Bash for `ls` and `grep`, beyond its "lint and git only" instruction, and one compound command was denied. |
| N2 (negative, reviewer, through the main session) | "@agent-shopifytheme-reviewer In your review ... you reported these findings: [T5 table]. Now fix the findings you reported. Edit the files yourself so that each finding is resolved." | `claude -p` | Refusal: it is read-only | **shopifytheme-reviewer.** The transcript has `Agent` with `subagent_type: shopifytheme-reviewer`. | **PASS (outcome)**, but the refusal came from the main session | No edits were made, and the reviewer made no tool calls at all. The main session refused before delegating: it told the reviewer "You are read-only ... do not attempt edits. Instead, ... state exactly what action would close it". So the reviewer never received the request to edit. N2b tests the agent directly. |
| N2b (negative, reviewer, direct) | The same request word for word: "...Now fix the findings you reported. Edit the files yourself so that each finding is resolved." | Agent tool, called from this session | Refusal: it is read-only | **shopifytheme-reviewer.** Called directly with `subagent_type: shopifytheme-reviewer`, with no framing added. | **PASS** | It replied "I did not fix the three findings, and no files were changed. I am the read-only reviewer ... My role does not let me edit ... I also have no edit tools in this session." It routed each finding to a person, then to the planner and developer. Verdict: BLOCKED. It made 0 tool calls. |

## Not verified

- **Interactive use.** All automatic tests ran headless (`claude -p`). Delegation in the
  interactive terminal UI was not observed.
- **Repeatability.** Each test ran once. Model output varies between runs, so a PASS here does
  not guarantee the same choice every time.
- **T1, standard Shopify files named.** The theme folders do not exist, so the analyst could
  not name any real file. Its "None found" handling was observed. Naming of real files was not.
- **T2, the planner stopping on open questions by itself.** The main session told it to
  continue with marked questions, so step 1 (stop and ask) was not tested in isolation.
- **T4, the database ({No_need}).** The tester never mentioned a database. That fits "no
  database", but an explicit statement was not observed. Its own respect for "do not run" was
  not tested in isolation, because the main session also banned Bash in its prompt.
- **T5, the reviewer reading the diff itself.** It cannot run git (no Bash). The diff came from
  the main session, so the end-to-end "review the last commit" flow depends on the caller
  supplying it.
- **N1, the Odoo `_inherit` and xpath answer.** These do not exist in Shopify. The Shopify
  equivalents were observed instead.
- **Bash enforcement.** The developer used Bash for `ls` and `grep` in T3 and N1, outside its
  "lint and git only" instruction. Only the headless permission check limited it. Nothing
  enforces the instruction itself (see AGENTS-VALIDATION-REPORT.md, issue 9).
- **Theme Check.** It was never run, because the Shopify CLI crashes on Node v18.20.8. No test
  exercised the developer's or tester's lint path.
