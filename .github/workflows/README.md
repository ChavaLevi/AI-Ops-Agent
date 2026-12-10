# CI Workflows

| Workflow | Trigger | Purpose |
|---|---|---|
| `ci.yml` | Push and PR to main | Lint, format, type check, tests, infra validation |
| `labels-sync.yml` | Change to `labels.yml` | Keep repository labels in sync with the manifest |
| `project-automation.yml` | Issue and PR events | Placeholder — project automation is configured natively |

## Adding a Workflow

1. Create `.github/workflows/<name>.yml`.
2. Keep the `permissions` block minimal and explicit.
3. Add a row to the table above.
