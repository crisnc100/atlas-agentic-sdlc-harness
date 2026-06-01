# Operator proof commands

These are the kinds of commands used to inspect Atlas during operation.

They are included as documentation only. Private repo names and secrets are intentionally omitted.

## Show a reviewer task

```bash
hermes kanban show <review-task-id>
```

Useful fields:

```text
status: done
assignee: reviewer
workspace: dir @ /workspaces/repos/<scope>/<repo>
Latest summary: ... verdict APPROVE or REQUEST_CHANGES
Comments: structured findings
```

## Show a pull request and CI status

```bash
gh pr view <number> --json url,state,headRefName,headRefOid,statusCheckRollup
```

Useful fields:

```text
state: MERGED or OPEN
check: lint-and-test
conclusion: SUCCESS
```

## Show workspace layout

```bash
find /workspaces -maxdepth 2 -type d | sort
```

Expected Atlas layout:

```text
/workspaces/repos
/workspaces/worktrees
/workspaces/context
/workspaces/secrets
/workspaces/kanban
/workspaces/logs
```

## Show local verification

```bash
bash scripts/check.sh
```

Example result:

```text
ruff passed
mypy passed
pytest passed
CI passed
```
