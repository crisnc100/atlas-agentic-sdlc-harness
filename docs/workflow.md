# Atlas delivery workflow

This is the standard Atlas workflow for a code-changing task.

## 1. Operator request

The operator sends a request from Discord, voice, or CLI.

Example:

```text
Start the cleanup process, then we will QA test more.
```

## 2. Orchestrator context load

Hermes reads:

- workspace rules
- repo pipeline policy
- repo-local agent instructions
- current Git status
- recent PR state

## 3. Worktree creation

Hermes creates a task branch in an isolated worktree.

```text
/workspaces/worktrees/<scope>/<repo>/<branch>/
```

## 4. Builder delegation

Hermes delegates implementation to Claude Code with bounded instructions:

- worktree path
- task scope
- acceptance criteria
- files/modules likely involved
- verification command
- no secrets / no direct main edits

## 5. Verification

Hermes runs repo verification from the worktree.

Typical gates:

- lint
- format check
- type check
- tests
- invariant scans
- CI after push

## 6. Pull request

Hermes commits, pushes, and opens a PR.

The PR is not the end of the workflow. It is the handoff point to review.

## 7. Reviewer task

Hermes creates a reviewer-lane Kanban task with:

- PR URL
- branch
- head SHA
- scope summary
- review instructions
- cap on findings
- read-only rule

## 8. Reviewer verdict

Reviewer posts one of:

- no findings / approve
- blocker
- major issue
- minor issue
- nit

## 9. Fix loop

If the reviewer finds a blocker, Atlas routes a follow-up fix through the same loop:

```text
fix branch → verify → PR → review → approve
```

## 10. Human merge

The operator remains final authority. Atlas reports merge readiness; the human decides whether to merge.
