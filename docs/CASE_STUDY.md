# Compass — Product case study

## Context and opportunity
Cross-functional teams accumulate requests without a consistent way to explain priority, capacity and dependencies.

**Target user:** Product lead managing multiple teams; engineering lead reviewing scope and blocking work.

**Job to be done:** When planning a quarter, compare initiative value, expose prerequisites and connect work to a measurable goal without pretending estimates are commitments.

## Solution and tradeoffs
- Rank initiatives using RICE with editable reach, impact, confidence and effort.
- Create initiatives and change status or Now/Next/Later horizon.
- Show transitive incomplete dependencies, goal progress and planned relative effort.
- Persist the workspace locally, import validated JSON and export the roadmap.

**Key decision:** Use RICE as a discussion starter, not an automatic roadmap. Move prerequisites ahead of dependent work and reconcile relative effort with actual team capacity before committing.

## Evaluation
Prototype evaluation: check ordering, validation and transitive blockers; target four of five reviewers identifying a blocked high-priority initiative in under two minutes (not measured).

## Limitations and iteration
Reach estimates may be incomparable across time horizons; score precision may hide uncertainty; local-only persistence and no multiuser conflict resolution.

Next: goal editing and dependency graph; then scenario comparison and capacity budgets; later collaborative review and revision history.

The prototype demonstrates the workflow on synthetic inputs; results do not represent actual business impact. See [requirements](PRD.md) for acceptance and [metrics](METRICS.md) for measurement.
