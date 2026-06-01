# Atlas architecture

Atlas is a harness around AI coding tools, not a replacement for engineering controls.

## High-level architecture

```mermaid
flowchart TD
    A[Human operator\nDiscord / voice / CLI] --> B[Hermes orchestrator]
    B --> C[Kanban queue]
    C --> D[Builder task]
    C --> E[Reviewer task]
    D --> F[Isolated Git worktree]
    F --> G[Claude Code builder]
    G --> H[Local verification]
    H --> I[GitHub PR]
    I --> E
    E --> J{Reviewer verdict}
    J -->|Blocker| K[Fix loop]
    K --> F
    J -->|Approve| L[Human merge decision]
    I --> M[CI checks]
    M --> L
```

## Design principles

### 1. Separation of roles

Atlas separates responsibilities:

- Hermes orchestrates, dispatches, monitors, and reports.
- Claude Code implements changes.
- Reviewer lane reviews read-only and posts findings.
- Human operator approves merges.

### 2. Worktree isolation

Code changes happen in per-task Git worktrees, not in the main clone. This allows multiple agents to work safely without corrupting the canonical checkout.

Example layout:

```text
/workspaces/repos/personal/<repo>/
/workspaces/worktrees/personal/<repo>/<branch>/
/workspaces/context/personal/<repo>/PIPELINE.md
```

### 3. Durable task routing

Kanban tasks are durable records of work, review, status, and comments. They are not just chat messages.

Task records include:

- assignee profile
- workspace path
- branch / PR context
- review instructions
- blocker comments
- completion summaries

### 4. Human-in-the-loop gate

Agents can build, verify, review, and report. They do not merge without operator approval.

## Failure mode handled by the harness

The useful proof is not that an agent wrote code. The useful proof is that the reviewer caught a real blocker, Atlas routed the fix, and the follow-up was approved.

That demonstrates an agentic engineering loop:

```text
build → verify → review → detect blocker → fix → verify → re-review → approve
```
