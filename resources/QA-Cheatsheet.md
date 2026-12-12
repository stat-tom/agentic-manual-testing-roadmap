# QA Cheatsheet — Stage Commands

How to run the [agentic-manual-testing skill](../skills/agentic-manual-testing/SKILL.md) one stage at a time. Agents propose; **you** decide.

## Commands

| Command | Stage | Run it when | You need first | You get | Next |
|---------|-------|-------------|----------------|---------|------|
| `/stage1` | Requirements analysis | Starting a sprint or the spec changed | Requirements doc, app source or running app | Feature list, test plan with exit criteria | `/stage2` |
| `/stage2` | Test case design | Plan approved | Approved feature list and plan | Scenarios (positive, negative, edge), then full test cases | `/stage3` |
| `/stage3` | Test cases in Jira | Test cases approved | Approved cases, Jira project, sprint, Jira MCP | Jira Tasks `TC-<AREA>-<nn>` | `/stage4` |
| `/stage4` | Exploratory session | Test cases exist | Running app, spec, Playwright MCP | Findings (title + one sentence) | `/stage5` |
| `/stage5` | Bug reports and linking | Findings confirmed | Confirmed findings, Jira MCP, source code | Bugs with code references, linked to test Tasks | `/stage6` or `/stage7` |
| `/stage6` | Bug fixing and PR *(optional)* | Developers are not fixing the bugs | Bugs, repository write access | Fix branch, PR, bugs *In Progress* | `/stage7` |
| `/stage7` | Verification and regression planning | Bugs are fixed | Bugs marked fixed in Jira | Verification steps per bug, prioritised regression list | `/stage8` |
| `/stage8` | Fix verification, retest and regression | Fixed build available | Stage 7 output, fixed build | Verified or reopened bugs, accurate statuses | `/stage9` |
| `/stage9` | Test report | Retest finished | Live Jira data | `resources/test-report-<sprint>.md`, Go/No-Go recommendation | — |

## Using commands in VS Code Agent Chat

The slash commands are available as skills in `.github/skills/`. Open this repository in VS Code, start a fresh chat with the **Copilot** harness, type `/`, and select `/stage1` through `/stage9` from the suggestions. You can add a scope after the command, for example `/stage2 Booking area only`.

The prompt files in `.github/prompts/` are for the deprecated Local harness; they are not available in Copilot harness sessions. If the skills do not appear in a fresh Copilot chat, use **Chat: Open Customizations** to check that the workspace skills are discovered.

Each prompt follows the matching stage in [the agentic manual testing skill](../skills/agentic-manual-testing/SKILL.md), checks prerequisites and stops at that stage's human checkpoint.

## Rules

1. **One command = one stage.** A command never continues into the next stage. Run the next command yourself.
2. **Any order, any time.** Stages can be repeated or resumed, but each checks its prerequisites first. If an input is missing, the agent says what and asks whether to run the earlier stage; it will not invent data.
3. **Add scope after the command.** Free text narrows a run:
   - `/stage2 Booking area only`
   - `/stage5 BOOK-60`
   - `/stage9 Sprint 2`
4. **Every run stops at a checkpoint.** Nothing moves on until you confirm. Typical checks:

   | Stage | You check |
   |-------|-----------|
   | 1 | Inventory matches the spec; scope, risks and exit criteria |
   | 2 | Remove duplicates and low-value scenarios **before** Jira |
   | 3 | Created Tasks match the approved set |
   | 4 | Reproduce each finding, verify against the spec, filter noise |
   | 5 | Severity, wording, proposed links |
   | 6 | The PR; each fix matches its bug |
   | 7 | Reasoning behind the risk ranking |
   | 8 | You have **seen** each fix work; reopen what still fails |
   | 9 | Listed assumptions; the final Go/No-Go is yours |

5. **Jira is read live.** Statuses and reports come from Jira, never from earlier output.
6. **Spec first.** Tests, findings and bugs cite a spec section (e.g. `§1.3`). Code/spec mismatches are flagged, not silently resolved.
7. **Ask, don't guess.** Unclear scope, bug-to-test matches or ambiguous data (e.g. no Passed/Failed status in Jira) → the agent asks.
8. **Prompts are logged** under the matching stage in [Prompts.md](Prompts.md).
9. **No secrets.** Credentials stay in the git-ignored `mcp_config.json`; never paste them into prompts, tickets or reports.

## Conventions used by the commands

| Item | Convention |
|------|------------|
| Test case | Jira **Task**, `TC-<AREA>-<nn>`, label = feature area |
| Bug | Jira **Bug**, label `severity-<critical\|high\|medium\|low>`, steps, expected vs. actual, spec ref, file and line |
| Traceability | Each bug "relates to" its test Task(s) |
| Statuses | *To Do*, *In Progress*, *Done* |
| Report | `resources/test-report-<sprint>.md` |

## Before closing a sprint

- Negative and edge cases exist, not only positive ones.
- Exit criteria were defined in `/stage1` and the Go/No-Go is judged against them.
- Every non-executed test case is listed with its key.
- Fixes have evidence: build, browser/OS, retest result.
- Priority matches severity, or the report states which one it uses.
