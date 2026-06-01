# Atlas — Multi-Agent SDLC Harness

Atlas is a VPS-hosted, human-in-the-loop software delivery harness for coordinating AI coding agents through a controlled SDLC pipeline.

It is not a single app. It is an engineering workflow that turns a human request into a verified, reviewed, merge-ready pull request using role-separated agents, isolated worktrees, CI gates, and explicit human approval.

## What Atlas coordinates

```text
Human operator / Discord
        ↓
Hermes orchestrator
        ↓
Kanban task queue + dispatcher
        ↓
Isolated Git worktree
        ↓
Claude Code builder
        ↓
Verification gate / CI
        ↓
GitHub pull request
        ↓
Codex / reviewer lane
        ↓
Blocker fix loop or approval
        ↓
Human merge decision
```

## Why this exists

AI coding agents are useful but risky when they run as an unstructured chat session. Atlas adds the missing engineering controls:

- role separation: orchestrator, builder, reviewer, human approver
- isolated per-task Git worktrees
- repo-specific instructions and verification gates
- Kanban task routing and status tracking
- independent reviewer-agent handoff
- CI-backed merge readiness
- Discord/mobile operator interface
- explicit human approval before merge

## Real delivery trace

A recent Atlas run followed this loop:

1. Operator requested a repository cleanup through Discord.
2. Hermes synced the repo and created an isolated worktree.
3. Claude Code performed a refactor.
4. Hermes ran local verification.
5. Hermes opened a GitHub pull request.
6. Reviewer lane found a blocker.
7. Atlas created a follow-up fix.
8. CI passed.
9. Reviewer lane approved the follow-up.
10. Operator stayed the final merge authority.

The sanitized evidence is in [`docs/evidence-delivery-trace.md`](docs/evidence-delivery-trace.md).

## Core components

| Component | Role |
|---|---|
| Hermes | Orchestrator: plans, dispatches, monitors, reports |
| Claude Code | Builder: edits code inside isolated worktrees |
| Reviewer lane | Independent read-only PR reviewer |
| Git worktrees | Safe per-task implementation sandboxes |
| GitHub PRs | Delivery and review gate |
| CI | Automated verification gate |
| Kanban | Durable task queue and status board |
| Discord | Operator interface and notifications |

## Resume wording

> Designed and operated Atlas, a VPS-hosted multi-agent SDLC harness coordinating Hermes orchestration, Claude Code builders, reviewer-agent lanes, Git worktrees, GitHub PR automation, CI verification, Kanban task routing, and human approval gates.

Short version:

> Built a human-in-the-loop AI engineering harness with role-separated agents, isolated worktrees, automated verification, reviewer-agent blocker detection, Discord notifications, and PR-based delivery controls.

## Repository contents

- [`docs/architecture.md`](docs/architecture.md) — system architecture
- [`docs/workflow.md`](docs/workflow.md) — delivery workflow
- [`docs/evidence-delivery-trace.md`](docs/evidence-delivery-trace.md) — sanitized proof trace
- [`docs/resume.md`](docs/resume.md) — resume bullets and interview pitch

## Status

This repository is a public, sanitized proof artifact. Private project code, secrets, and client/research data are intentionally excluded.
