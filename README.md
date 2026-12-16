# TrustGate

TrustGate is a human-in-the-loop AI test agent that turns Jira-style stories into Playwright tests and refuses to trust them until they pass governance gates, kill planted mutants and, when in doubt, get a recorded human sign-off. It also stress-tests a tool-using AI support agent.

**Status:** spec phase. See [REQUIREMENTS.md](REQUIREMENTS.md). No product code until the CTO approves the spec.

## How this repo is built

This repo is built by a small team of Claude Code agents (see [CLAUDE.md](CLAUDE.md)):

- `.claude/agents/pm.md` writes the spec.
- `.claude/agents/developer.md` builds one story per PR.
- `.claude/agents/tester.md` verifies each acceptance criterion with evidence.

The CTO approves the spec and merges every PR.
