# Metrics & measurement | Compass

Primary: percentage of active initiatives linked to a goal (enforced by schema). Secondary: blocked active initiatives, effort by horizon, goal progress. RICE = reach × impact × confidence / effort.

## Data definitions
`data/sample.json` has goals (id, name, unit, current, target) and items (id, title, goal, reach, impact, confidence, effort, horizon, status, depends). Goals assume increasing targets; depends lists initiative IDs.

## Measurement plan
Instrument sample loaded, import accepted/rejected, analysis viewed and export completed if a production version is built. Use unique workspace/session identifiers rather than user names; event telemetry is not implemented in this local prototype. Establish baseline before setting targets. Report denominators and exclude unobservable periods.

## Decision and limitations
Use RICE as a discussion starter, not an automatic roadmap. Move prerequisites ahead of dependent work and reconcile relative effort with actual team capacity before committing.

Reach estimates may be incomparable across time horizons; score precision may hide uncertainty; local-only persistence and no multiuser conflict resolution.
