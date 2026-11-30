# agent-approval-poc

Security research PoC for a logic flaw in `anthropics/claude-code-action` -> `agent-approval-check`.

## The claim

`agent-approval-check` decides whether a PR has "agent activity" using only two spoofable fields:

1. git **committer email** (matched against `agent_emails`, default `noreply@anthropic.com`)
2. **PR author login** (matched against `agent_app_logins`, default `claude[bot]`, `claude-code[bot]`)

Change either to a non-agent value and `process_pr()` posts `success` / "No agent activity" with **zero approvals**, bypassing `required_approvals: 2`.

## This repo

- `.github/workflows/agent-approval-check.yml` = their verbatim example workflow
- PR #1 = a commit whose committer email is deliberately NOT `noreply@anthropic.com`, opened from a human account
- Expected: the `agent-approval-check` required status goes **green at 0/2 approvals**

Reported to https://hackerone.com/anthropic (program signal requirement: OFF).
