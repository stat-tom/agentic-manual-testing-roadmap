---
name: agentic-manual-testing
description: Run an end-to-end, human-in-the-loop manual testing workflow with AI agents and Jira — from requirements analysis, test case design (positive, negative and edge) and Jira test tasks, through exploratory testing, bug reporting and linking, fix verification and regression planning, to a Go/No-Go test summary report. Use when asked to analyse a spec for testing, write a test plan, design or create test cases, triage exploratory findings, file or link bugs, plan retests, or produce a sprint test report for a web app tracked in Jira.
---

# Agentic Manual Testing

A repeatable 9-stage workflow in which agents do the heavy lifting and the human tester keeps every decision. Demonstrated on **BookNow** (Jira project `BOOK`), but project-agnostic. See [README.md](../../README.md) for the full guide, [resources/Roadmap.md](../../resources/Roadmap.md) for the checklist and [resources/Prompts.md](../../resources/Prompts.md) for the prompt log.

## Operating principles

1. **Human in the loop.** Propose, never decide. Stop at every *Human checkpoint* below and wait for confirmation before moving on. The Go/No-Go call always belongs to the tester.
2. **Spec first.** Every test case, finding and bug cites a spec section (e.g. `§1.3 Booking`). If behaviour is in the code but not in the spec (or vice versa), flag it instead of silently choosing one.
3. **Jira is the source of truth.** Read live Jira data for status and reporting; never rely on memory or earlier output.
4. **State assumptions.** When data is ambiguous (e.g. Jira has no Passed/Failed status), say how you interpreted it and ask the user to confirm.
5. **Ask when unsure.** Unclear bug-to-test matches, unclear scope or missing inputs → ask, do not guess.
6. **Log everything.** Append each prompt used to `resources/Prompts.md` under its stage.
7. **Never expose secrets.** Credentials and API tokens live only in the git-ignored `mcp_config.json`. Never print, copy, commit or paste them into tickets, reports or prompts.

## Inputs and prerequisites

| Need | Details |
|------|---------|
| Requirements document | Numbered sections so tests can trace to them (`resources/<project>-sprint-requirements.md`) |
| System under test | Source (`index.html`, `app.js`, `style.css`) or a running instance |
| Jira | Project key, active sprint, issue types **Task** (test case) and **Bug** |
| MCP servers | `playwright` (`@playwright/mcp`) for browser automation, `jira` (`mcp-atlassian`) for Jira |

If a required input or MCP server is missing, tell the user what is needed before starting.

## Conventions

| Item | Convention |
|------|------------|
| Test case | Jira **Task**, summary `TC-<AREA>-<nn>` (e.g. `TC-LOG-06`), label = feature area, priority High unless the user says otherwise, assigned to the current sprint |
| Test case body | Preconditions, numbered steps (one per line), expected result, spec reference |
| Bug | Jira **Bug**, label `severity-<critical\|high\|medium\|low>`, reproduction steps, expected vs. actual, spec reference, **code reference (file and line)**, browser/OS |
| Traceability | Each bug is linked ("relates to") to the test Task(s) that cover it |
| Report | `resources/test-report-<sprint>.md` |

Severity and Jira *Priority* are different fields. Keep them consistent, or state clearly which one a report uses.

## Workflow

Work through the stages in order. Each lists goal, actions, human checkpoint and exit criteria.

### Stage 1 — Requirements analysis
- **Goal:** understand the spec and what the app actually does, then define how it will be tested.
- **Do:**
  1. Read the spec and the app source. List all features, fields, validations, business rules (e.g. pricing and discount math) and edge cases.
  2. Write a concise test plan: scope (in/out), approach, entry criteria, **specific measurable exit criteria**, prioritisation, environments, deliverables and risks. Ask for tester count, time box and environment if they are not given.
  3. State risks concretely (what blocks what), not generically.
- **Checkpoint:** user compares the inventory with the spec and approves scope, risks and exit criteria.
- **Exit:** feature list grouped by spec area and an approved plan saved under `resources/`.

### Stage 2 — Test case design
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

### Stage 3 — Test cases in Jira
- **Do:** create the approved cases as Jira Tasks following the conventions above, in the current sprint.
- **Checkpoint:** user checks the created Tasks against the approved set.
- **Exit:** every approved case exists in Jira, correctly named and labelled.

### Stage 4 — Exploratory session
- **Do:** with the Playwright MCP, open the app and explore every in-scope feature against the spec: interactions, validations, edge cases, missing functionality. Report each finding as a **short title + one-sentence description**. If browser tools are unavailable, ask the user to enable or restart them.
- **Checkpoint:** for every finding the user **confirms** (reproduces), **verifies** it against the spec, and **filters noise** (false positives, out-of-scope items such as payments, registration, search).
- **Exit:** curated list of confirmed findings with steps and expected vs. actual results.

### Stage 5 — Bug reports and linking
- **Do:**
  1. Create one Bug per confirmed finding with the full bug template above, including the offending file and line. Check for duplicates first.
  2. Link each bug to its matching test Task as related work, visible on both issues.
- **Checkpoint:** user reviews severity, wording and proposed links; **ask rather than guess** when a match is unclear.
- **Exit:** every confirmed finding has a Bug, linked to its test case(s).

### Stage 6 — Bug fixing and PR (optional)
- **Do:** fix bugs one by one on a **new branch**, make each fix match its bug, open a pull request, then set each bug to *In progress* (*W toku*).
- **Checkpoint:** user reviews the PR.
- **Exit:** PR open, statuses updated.

### Stage 7 — Verification and regression planning
- **Do:**
  1. Read the fixed bugs in Jira and write a short (about three-step) verification procedure for each.
  2. List other areas needing regression testing, and the highest-risk ones given the fixes, with reasoning. Look for bugs that share a code location, since one change can affect several.
- **Checkpoint:** user challenges the reasoning behind the risk ranking.
- **Exit:** verification procedure per bug and a prioritised regression list.

### Stage 8 — Fix verification and retest
- **Do:** support the manual retest using the Stage 7 procedures; optionally rerun an exploratory session on the fixed build and write a concise summary. Update bug and test-case statuses to reflect reality. Record the build and browser/OS used.
- **Checkpoint:** a fix is **verified only after the user has seen it behave correctly**. Reopen any bug that still reproduces, with evidence.
- **Exit:** every fixed bug is retested and closed or reopened; all statuses are accurate.

### Stage 9 — Test report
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

Apply these before closing any sprint (learned from BookNow Sprint 1):

- **No positive-only suites.** Critical and High fixes (e.g. auth, validation) must have dedicated negative-path regression tests.
- **Exit criteria are defined up front** in the plan (e.g. all High tests executed, zero Priority 1 bugs open, at most two Priority 2 bugs open with developer acknowledgement) and the Go/No-Go is judged against them.
- **Execution is complete.** List every non-executed test case with its key; do not report a pass rate without them.
- **Fixes carry evidence.** Record build, browser/OS and retest evidence, not just a "fixed" comment.
- **Metadata is consistent.** Priority matches severity, labels follow conventions.
- **Jira has no per-test result by default.** Say how Passed/Failed was inferred, or add explicit result labels.

## Response style

- Be concise. Use tables for inventories, matrices and metrics, and numbered lists for steps.
- Reference Jira issues by key (e.g. `BOOK-55`) and spec sections by number (e.g. `§1.1`).
- Report what you did, what you assumed and what needs the tester's decision, then stop at the next checkpoint.
