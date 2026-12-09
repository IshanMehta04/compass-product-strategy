# Compass | Product strategy

A working, dependency-free product portfolio prototype.

![Compass — sample analysis preview](docs/sample-analysis.svg)

*Illustrative visualization of the included synthetic dataset, not a live application screenshot.*

**Validation:** 7/7 automated core checks passed. [See the test plan](docs/QA.md) for remaining validation.

## Example product decision

The synthetic backlog ranks Instrument activation events (360) and Guided onboarding checklist (320) highest. Self-service account changes (160) is blocked by the permissions refactor; contextual tips (125) depends on activation instrumentation. Use value estimates and sequencing constraints together.

**Decision to explore:** Sequence prerequisites before dependent work, even when scores are high.

## Product problem
Cross-functional teams accumulate requests without a consistent way to explain priority, capacity and dependencies.

## What it does
- Rank initiatives using RICE with editable reach, impact, confidence and effort.
- Create initiatives and change status or Now/Next/Later horizon.
- Show transitive incomplete dependencies, goal progress and planned relative effort.
- Persist the workspace locally, import validated JSON and export the roadmap.

## Run locally

Use Node.js 18+ for tests and Python 3 for the local static server.

```bash
python -m http.server 8000
```

Open http://localhost:8000 in a browser. No API key, external service or package installation is required. To run automated checks:

```bash
npm test
```

## Data contract
`data/sample.json` has goals (id, name, unit, current, target) and items (id, title, goal, reach, impact, confidence, effort, horizon, status, depends). Goals assume increasing targets; depends lists initiative IDs.

## Product artifacts
- [Case study](docs/CASE_STUDY.md)
- [Product requirements](docs/PRD.md)
- [Discovery plan](docs/DISCOVERY.md)
- [Roadmap](docs/ROADMAP.md)
- [Metrics definitions](docs/METRICS.md)
- [QA & test plan](docs/QA.md)

## Scope & limitations
Reach estimates may be incomparable across time horizons; score precision may hide uncertainty; local-only persistence and no multiuser conflict resolution.

This is an independent portfolio concept using synthetic data, not a commissioned product or a production case study. Proposed targets and research activities have not been measured with real customers.
