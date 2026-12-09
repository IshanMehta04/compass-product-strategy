# QA & release checklist | Compass

## Automated tests
Run `npm test` from repository root (Node 18+). Tests exercise pure calculation and validation functions in `core.mjs`.

## Manual acceptance scenarios
1. **Scenario:** Rank initiatives using RICE with editable reach, impact, confidence and effort.
   - Expected: Scores reorder when valid RICE inputs change; zero effort is rejected.
2. **Scenario:** Create initiatives and change status or Now/Next/Later horizon.
   - Expected: Unknown, self and circular dependencies are rejected; indirect incomplete blockers surface.
3. **Scenario:** Show transitive incomplete dependencies, goal progress and planned relative effort.
   - Expected: Completed work is excluded from remaining effort.
4. **Scenario:** Persist the workspace locally, import validated JSON and export the roadmap.
   - Expected: Local edits persist on reload; reset restores the example.
5. Serve the app locally, reload the sample, check no console errors, and confirm CSV headers and values.
6. Import a malformed JSON file, then a valid one; verify recovery and no silent corruption.
7. Check keyboard navigation, labels, narrow viewport and contrast.

## Release risks
Reach estimates may be incomparable across time horizons; score precision may hide uncertainty; local-only persistence and no multiuser conflict resolution.

Automated fixture coverage is not a substitute for a real-data audit, user acceptance testing or browser accessibility review. Manual checks are listed as a test plan rather than claims of completed testing.
