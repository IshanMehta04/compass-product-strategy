# Product requirements | Compass

Status: implemented prototype; future releases are proposals.

## Objective
When planning a quarter, compare initiative value, expose prerequisites and connect work to a measurable goal without pretending estimates are commitments.

## Functional scope and acceptance criteria
| Priority | User story | Acceptance criteria |
|---|---|---|
| P0 | As the target user, I want to rank initiatives using RICE with editable reach, impact, confidence and effort. | Scores reorder when valid RICE inputs change; zero effort is rejected. |
| P0 | As the target user, I want to create initiatives and change status or Now/Next/Later horizon. | Unknown, self and circular dependencies are rejected; indirect incomplete blockers surface. |
| P0 | As the target user, I want to show transitive incomplete dependencies, goal progress and planned relative effort. | Completed work is excluded from remaining effort. |
| P0 | As the target user, I want to persist the workspace locally, import validated JSON and export the roadmap. | Local edits persist on reload; reset restores the example. |

## Nonfunctional requirements
- Browser-based, no account or server-side storage needed; use sample data on first load.
- Validate inputs, surface actionable errors and preserve meaning of undefined metrics.
- Keyboard-accessible native form controls; responsive tables and readable labels.
- No real customer identifiers or credentials required for demonstration.

## Out of scope
Production authentication, shared workspaces, integrations, live ingestion and guarantees of production-scale performance.

## Launch gate
Core calculation tests green; sample workflow and invalid input reviewed; metric semantics documented. Production rollout requires research, accessibility assessment, security review and real-data validation.
