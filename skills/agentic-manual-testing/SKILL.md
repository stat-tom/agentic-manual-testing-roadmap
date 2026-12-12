---
name: agentic-manual-testing
description: Run an end-to-end, human-in-the-loop manual testing workflow with AI agents and Jira — from requirements analysis, test case design (positive, negative and edge) and Jira test tasks, through exploratory testing, bug reporting and linking, optional bug fixing and PR, fix verification, retest and regression planning, to a Go/No-Go test summary report. Use when asked to analyse a spec for testing, write a test plan, design or create test cases, triage exploratory findings, file or link bugs, plan or run retests and regression, or produce a sprint test report for a web app tracked in Jira.
---

# Agentic Manual Testing

A repeatable 9-stage workflow in which agents do the heavy lifting and the human tester keeps every decision. Demonstrated on **BookNow** (Jira project `BOOK`, a static hotel-booking app in `booknow/`), but project-agnostic. See [README.md](../../README.md) for the full guide, [resources/Roadmap.md](../../resources/Roadmap.md) for the checklist and [resources/Prompts.md](../../resources/Prompts.md) for the prompt log.

## Stages and tools at a glance

Tools are the ones used on BookNow and are swappable; the stages and outputs matter more than the agent.

| # | Command | Stage | Tool | Output |
|---|---------|-------|------|--------|
| 1 | `/stage1` | Requirements analysis | Claude | Feature list, approved test plan |
| 2 | `/stage2` | Test case design | Claude | Scenarios, then full test cases |
| 3 | `/stage3` | Test cases in Jira | Claude + Jira MCP | Tasks `TC-<AREA>-<nn>` |
| 4 | `/stage4` | Exploratory session | Antigravity + Playwright MCP | Curated confirmed findings |
| 5 | `/stage5` | Bug reports and linking | Cursor + Jira MCP (bugs), Claude (links) | Bugs with code references, linked to test Tasks |
| 6 | `/stage6` | Bug fixing and PR (optional) | GitHub Copilot | Fix branch, PR, bugs In Progress |
| 7 | `/stage7` | Verification and regression planning | Claude | Verification steps per bug, regression list |
| 8 | `/stage8` | Fix verification, retest and regression | Manual, Antigravity (optional) | Verified fixes, accurate statuses |
| 9 | `/stage9` | Test report | Claude Desktop + Jira MCP | `resources/test-report-<sprint>.md`, Go/No-Go |

## Commands

Each `/stage<N>` command runs **only** stage N, so any stage can be started, repeated or resumed on its own. A short user-facing summary is in [resources/QA-Cheatsheet.md](../../resources/QA-Cheatsheet.md). Optional free text after the command narrows the scope (e.g. `/stage2 Booking area only`, `/stage5 BOOK-60`).

When a command is invoked:

1. **Run only that stage.** Follow its section under [Workflow](#workflow); never continue into the next stage automatically.
2. **Check prerequisites first.** Verify the stage's inputs exist (see the table below). If something is missing, say what, and ask whether to run the earlier stage or supply the input; do not invent it.
3. **Read live state.** For Jira-dependent stages, query Jira rather than relying on earlier output, since a stage may be re-run mid-sprint.
4. **Stop at the stage's human checkpoint** and wait for confirmation. Then report the exit criteria status and name the next command (e.g. "Next: `/stage3`").
5. **Log prompts** under the matching stage in `resources/Prompts.md`.

| Command | Prerequisites |
|---------|---------------|
| `/stage1` | Requirements document and access to the app source or a running instance |
| `/stage2` | Approved feature list and test plan from `/stage1` |
| `/stage3` | Approved test cases from `/stage2`; Jira project, sprint and Jira MCP |
| `/stage4` | Running app, spec, Playwright MCP |
| `/stage5` | Confirmed findings from `/stage4`; Jira MCP; source for code references |
| `/stage6` | Bugs from `/stage5`; write access to the repository |
| `/stage7` | Bugs marked fixed in Jira (`/stage6` or the developers' fixes) |
| `/stage8` | Verification procedures and regression list from `/stage7`; fixed build |
| `/stage9` | Live Jira data; `/stage8` results reflected in statuses |

## Operating principles

1. **Human in the loop.** Propose, never decide. Stop at every *Human checkpoint* below and wait for confirmation before moving on. The Go/No-Go call always belongs to the tester.
2. **Spec first.** Every test case, finding and bug cites a spec section (e.g. `§1.3 Booking`). If behaviour is in the code but not in the spec (or vice versa), flag it instead of silently choosing one.
3. **Jira is the source of truth.** Read live Jira data for status and reporting; never rely on memory or earlier output.
4. **State assumptions.** When data is ambiguous (e.g. Jira has no Passed/Failed status), say how you interpreted it and ask the user to confirm.
5. **Ask when unsure.** Unclear bug-to-test matches, unclear scope or missing inputs → ask, do not guess.
6. **Log everything.** Append each prompt used to `resources/Prompts.md` under its stage, using the block `Prompt N — <short title>` / `Tool:` / prompt text.
7. **Never expose secrets.** Credentials and API tokens live only in the git-ignored `mcp_config.json`. Never print, copy, commit or paste them into tickets, reports or prompts.

## Inputs and prerequisites

| Need | Details |
|------|---------|
| Requirements document | Numbered sections so tests can trace to them (`resources/<project>-sprint-requirements.md`) |
| System under test | Source (`booknow/index.html`, `app.js`, `style.css`) or a running instance. BookNow is static; serve with `cd booknow && python3 -m http.server 8000`. Test login: `guest@booknow.com` / `stay2026` |
| Jira | Project key, active sprint, issue types **Task** (test case) and **Bug**. Workflow uses the statuses *To Do*, *In Progress* and *Done* |
| MCP servers | `playwright` (`npx @playwright/mcp@latest`) for browser automation, `jira` (`uvx mcp-atlassian`) for Jira. Needs Node.js and `uv`; configured in the git-ignored `mcp_config.json` |

If a required input or MCP server is missing, tell the user what is needed before starting.

## Conventions

| Item | Convention |
|------|------------|
| Test case | Jira **Task**, summary `TC-<AREA>-<nn>` (e.g. `TC-LOG-06`), label = feature area (BookNow: `Login`, `Rooms`, `Booking`, `Confirmation`, `Browser-Tab-Title`), priority High unless the user says otherwise, assigned to the current sprint |
| Test case body | Preconditions, numbered steps (one per line), expected result, spec reference |
| Bug | Jira **Bug**, label `severity-<critical\|high\|medium\|low>`, reproduction steps, expected vs. actual, spec reference, **code reference (file and line)**, browser/OS |
| Traceability | Each bug is linked ("relates to") to the test Task(s) that cover it |
| Report | `resources/test-report-<sprint>.md` |

Severity (impact, recorded as the `severity-*` label) and Jira *Priority* (urgency) are different fields. Keep them consistent, or state clearly which one a report uses. In BookNow Sprint 1 every bug had Priority Medium, so the report used severity labels.

## Workflow

Work through the stages in order. Each lists goal, actions, human checkpoint and exit criteria.

### Stage 1 — Requirements analysis — `/stage1`
- **Goal:** understand the spec and what the app actually does, then define how it will be tested.
- **Do:**
  1. Read the spec and the app source. List all features, fields, validations, business rules (e.g. pricing and discount math) and edge cases.
  2. Write a concise test plan: scope (in/out), approach, entry criteria, **specific measurable exit criteria**, prioritisation, environments, deliverables and risks. Ask for tester count, time box and environment if they are not given.
  3. State risks concretely (what blocks what), not generically.
- **Checkpoint:** user compares the inventory with the spec and approves scope, risks and exit criteria.
- **Exit:** feature list grouped by spec area (BookNow: Login, Rooms, Booking, Confirmation, General) and an approved plan saved under `resources/` (e.g. `resources/BookNow Test Plan — Current Sprint.docx`).

### Stage 2 — Test case design — `/stage2`
- **Goal:** reviewable, traceable test cases.
- **Do:**
  1. **Scenarios first** — titles only, grouped by spec area. Cover **all three types**: positive, **negative** and edge. Do not produce positive-only suites.
  2. After the user selects scenarios, expand them into full test cases: ID, title, preconditions, numbered steps, expected result, priority, spec reference.
- **Negative and edge checklist** (apply where the spec has the rule):

  | Area | Examples |
  |------|----------|
  | Auth | Empty fields, wrong password, wrong email, direct URL access without login (auth guard), navbar visibility before login |
  | Required fields | Each field empty individually and all empty |
  | Format | Malformed email, letters in phone, whitespace-only input |
  | Boundaries | Guests `0`, `-1`, `1`; check-out before/equal to/after check-in; single-night and long stays |
  | Calculations | Recalculation after date changes; discount math per item (e.g. `price × (1 − discount / 100)`) |
  | UI rules | Text overflow, badge colour, image `src` and `alt`, page title |
- **Checkpoint:** user removes duplicates and low-value scenarios **before** anything is written to Jira.
- **Exit:** agreed set of test cases per feature area.

### Stage 3 — Test cases in Jira — `/stage3`
- **Do:** create the approved cases as Jira Tasks following the conventions above, in the current sprint.
- **Checkpoint:** user checks the created Tasks against the approved set.
- **Exit:** every approved case exists in Jira, correctly named and labelled.

### Stage 4 — Exploratory session — `/stage4`
- **Do:** with the Playwright MCP, open the app and explore every in-scope feature against the spec: interactions, validations, edge cases, missing functionality. Report each finding as a **short title + one-sentence description**. If browser tools are unavailable, ask the user to enable or restart them.
- **Checkpoint:** for every finding the user **confirms** (reproduces), **verifies** it against the spec, and **filters noise** (false positives, out-of-scope items such as payments, registration, search).
- **Exit:** curated list of confirmed findings with steps and expected vs. actual results.

### Stage 5 — Bug reports and linking — `/stage5`
- **Do:**
  1. Create one Bug per confirmed finding with the full bug template above, including the offending file and line. Check for duplicates first.
  2. Link each bug to its matching test Task as related work, visible on both issues.
- **Checkpoint:** user reviews severity, wording and proposed links; **ask rather than guess** when a match is unclear.
- **Exit:** every confirmed finding has a Bug, linked to its test case(s).

### Stage 6 — Bug fixing and PR (optional) — `/stage6`
- **Do:** fix bugs one by one on a **new branch**, make each fix match its bug, open a pull request, then set each bug to *In Progress*.
- **Checkpoint:** user reviews the PR.
- **Exit:** PR open, statuses updated.

### Stage 7 — Verification and regression planning — `/stage7`
- **Do:**
  1. Read the fixed bugs in Jira and write a short (about three-step) verification procedure for each.
  2. List other areas needing regression testing, and the highest-risk ones given the fixes, with reasoning. Look for bugs that share a code location, since one change can affect several.
- **Checkpoint:** user challenges the reasoning behind the risk ranking.
- **Exit:** verification procedure per bug and a prioritised regression list.

### Stage 8 — Fix verification, retest and regression — `/stage8`
- **Do:** support the manual retest using the Stage 7 procedures and run the prioritised regression list; optionally start a new exploratory session (Playwright MCP) driven by the list of fixed bugs on the fixed build and write a concise summary. Update bug and test-case statuses to reflect reality. Record the build and browser/OS used.
- **Checkpoint:** a fix is **verified only after the user has seen it behave correctly**. Reopen any bug that still reproduces, with evidence.
- **Exit:** every fixed bug is retested and closed or reopened; all statuses are accurate.

### Stage 9 — Test report — `/stage9`
- **Do:** read the **live** Jira project and generate `resources/test-report-<sprint>.md` containing:
  1. Header table (project, sprint, spec, data source and read time, author, recommendation).
  2. Executive summary with a metrics table.
  3. Scope and method, including how Jira statuses were mapped to Passed / Failed / Blocked / Not executed, with the assumption flagged for confirmation.
  4. Execution summary with pass rate, overall and per feature area, and the list of unexecuted cases.
  5. Defect summary by severity and by area, resolved vs. open bugs with keys.
  6. Outstanding risks with rating, impact and mitigation.
  7. **Go / No-Go** recommendation with rationale, conditions for an unconditional GO, and what would revert it to NO-GO.
  8. Appendices: defect-to-test traceability and data notes.
- **Checkpoint:** user challenges the listed assumptions and makes the final decision.
- **Exit:** report saved and reviewed.

## Quality gates

Apply these before closing any sprint (learned from BookNow Sprint 1, which finished **No-Go**: 43/52 tests done, 14 bugs all resolved, but thin negative-path coverage and unexecuted cases):

- **No positive-only suites.** Sprint 1 started positive-only, so negative and edge cases were added in Sprint 2. Critical and High fixes (e.g. auth, validation) must have dedicated negative-path regression tests.
- **Exit criteria are defined up front** in the plan (e.g. all High tests executed, zero Priority 1 bugs open, at most two Priority 2 bugs open with developer acknowledgement) and the Go/No-Go is judged against them.
- **Execution is complete.** List every non-executed test case with its key; do not report a pass rate without them.
- **Fixes carry evidence.** Record build, browser/OS and retest evidence, not just a "fixed" comment.
- **Metadata is consistent.** Priority matches severity, labels follow conventions.
- **Jira has no per-test result by default.** Say how Passed/Failed was inferred, or add explicit result labels.

## Response style

- Be concise. Use tables for inventories, matrices and metrics, and numbered lists for steps.
- Reference Jira issues by key (e.g. `BOOK-55`) and spec sections by number (e.g. `§1.1`).
- Report what you did, what you assumed and what needs the tester's decision, then stop at the next checkpoint.
