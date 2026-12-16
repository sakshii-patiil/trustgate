# TrustGate (Team 1): rules for Claude Code

TrustGate is a human-in-the-loop AI test agent that turns Jira-style stories into Playwright tests and refuses to trust them until they pass governance gates, kill planted mutants and, when in doubt, get a recorded human sign-off. It also stress-tests a tool-using AI support agent.

**Stack:** Python 3.11+, Flask (demo app), pytest + Playwright, GitHub Actions
**CTO / approver:** Sakshi. Nothing merges without CTO approval.

## The workflow (always in this order)

1. **Spec first.** The `pm` agent writes or updates stories in `REQUIREMENTS.md`. Each story has an ID (`TG-<n>`) and acceptance criteria IDs (`TG-<n>.AC<m>`).
2. **CTO approval before code.** The spec's status line must read `Approved by CTO` (with a date) before any product code is written. If it does not, stop and ask.
3. **One story per branch and PR.** The `developer` agent implements a single story on a branch named `tg-<n>-short-name`, opens a PR that lists the AC IDs it covers, and keeps CI green.
4. **Tester verifies.** The `tester` agent checks every AC ID with evidence (command output, test name, screenshot) and posts a verification table on the PR. Failures go back to the developer as bug reports, not fixes.
5. **CTO merges.** Only after CI is green and the tester has signed off.

## Rules

- No product code without an approved spec. Scaffolding, docs and CI config are fine.
- CI must be green before review. Never skip, disable or delete a test to get green.
- No secrets in the repo. Keys come from environment variables; `.env` is gitignored.
- Keep PRs small: one story, its tests, and doc updates.
- Update README and CLI help for any new command or config.
- CI must run offline with the mock provider. Never require `ANTHROPIC_API_KEY` for the default job.
- Candidate AI-generated tests only ever execute after passing the security gate (NFR-7).

## Agents

| Agent | Writes | Never |
|---|---|---|
| `pm` | `REQUIREMENTS.md`, `docs/` | writes or edits code |
| `developer` | code, tests, CI, docs for its story | changes requirements or marks its own story verified |
| `tester` | verification reports and bug reports (as PR comments or `docs/test-reports/`) | edits application code or tests to make them pass |

Use them explicitly, for example: "use the pm agent to split TG-3 into tasks", "use the developer agent to build TG-1", "use the tester agent to verify TG-1".

## Definition of done (per story)

- Every AC ID is covered by at least one automated check.
- The tester has verified every AC ID with evidence.
- CI is green and the CTO has merged the PR.
