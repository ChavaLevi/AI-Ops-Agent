# GitHub Project Setup

## Create the Project

1. Repository -> Projects -> New project -> **Board**
2. Name: `AI Ops Agent`
3. Link the repository: Project -> Settings -> Linked repositories

## Columns

Create these in order:

| Column | Purpose |
|---|---|
| Backlog | Not yet scheduled |
| Todo | Scheduled for the current phase |
| In Progress | Actively being worked |
| In Review | PR open and awaiting review |
| Blocked | Waiting on a dependency |
| Done | Merged and verified |

## Built-in Workflows

Enable in Project -> Settings -> Workflows:

- **Item added to project** -> set status to `Todo`
- **Item reopened** -> set status to `In Progress`
- **Pull request opened** -> set status to `In Review`
- **Pull request merged** -> set status to `Done`
- **Item closed** -> set status to `Done`
- **Auto-archive items** -> after 2 weeks in `Done`

## Custom Fields

Add in Project -> Settings -> Custom fields:

| Field | Type | Values |
|---|---|---|
| Phase | Single select | 0-Setup, 1-Detection, 2-Proposal, 3-Execution, 4-Deployment, 5-Learning |
| Area | Single select | Python, DevOps, Shared |
| Estimate | Number | Days |

## Milestones

Create one milestone per phase in Issues -> Milestones:

- `Phase 0 - Setup`
- `Phase 1 - Detection`
- `Phase 2 - Proposal`
- `Phase 3 - Execution`
- `Phase 4 - Deployment`
- `Phase 5 - Learning`

## Working Agreement

- One active issue per person at a time.
- Every PR references its issue with `Closes #N`.
- Every PR is reviewed by the other team member.
- Spikes must produce a written artifact or they are not complete.
- The execution layer (`src/execution/`) is never merged without the safety checklist in the PR.
