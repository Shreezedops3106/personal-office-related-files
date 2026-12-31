# Takeoff Tool — Phased Implementation Roadmap

## Instructions for Claude

Implement the following improvements incrementally in the existing Takeoff module. This roadmap is based on the previous documentation review, not a source-code audit. Before implementing each phase, inspect the current repository, latest Takeoff documentation, migrations, routes, services, policies, frontend components and tests. Mark each requirement as existing, partial or missing; do not duplicate working functionality.

- Preserve existing tenant isolation, project permissions, package locks, approval workflows, revision history and BOQ integration.
- Keep native PDF coordinates as the geometry source of truth and calculate authoritative quantities server-side.
- Reuse existing services and components where practical. Use backward-compatible migrations and preserve historical data.
- Do not silently change approved quantities, pricing or measurement rules. Use existing staging, approval and audit mechanisms.
- Implement one phase at a time. Before coding, identify affected files, dependencies and migration risks. After coding, run relevant tests and report completed items, remaining gaps and blockers. Stop for review before proceeding to the next phase.
- Priorities below are proposed; confirm product decisions where requirements are ambiguous.

## Phase 0 — Repository audit and baseline

- [ ] Verify all roadmap items against the actual implementation, especially undo/redo, calibration, revision carry-over, auto-count, layers and BOQ staging.
- [ ] Map existing measurement, formula, material, assembly, revision, package and BOQ data flows.
- [ ] Establish regression tests for geometry, permissions, approval, recalibration, revision transfer and BOQ synchronization.
- [ ] Identify rounding boundaries, concurrency risks and performance bottlenecks.

**Exit criteria:** Existing versus missing functionality documented; baseline tests and implementation plan available.

## Phase 1 — Critical measurement accuracy and BOQ integrity (P0)

### Measurement and calibration
- [ ] Add area cutouts/deductions linked to parent measurements; expose gross, deducted and net quantities. Support shafts, voids and openings, including wall opening deductions where applicable.
- [ ] Validate polygon geometry, duplicate points, self-intersections, invalid dimensions and deductions outside the parent. Prevent double subtraction of overlapping deductions.
- [ ] Add multiple calibration regions per sheet, each with its own boundary, scale ratio, units and reference dimensions. Resolve the applicable region automatically; reject or explicitly split measurements crossing incompatible scales.
- [ ] Add independent calibration reference checks, horizontal/vertical verification, tolerance warnings and calibration history.
- [ ] Preview recalibration impacts before confirmation; preserve fixed manual adjustments and respect approval locks.
- [ ] Add endpoint, midpoint, intersection, nearest-point and existing-vertex snapping; support vector PDFs and a safe manual fallback for scans.
- [ ] Add orthogonal and configurable angle locking.

### Commercial integrity
- [ ] Reconcile applied measurement contributions, manual adjustments and BOQ line totals; expose discrepancies without silently correcting approved data.
- [ ] Audit decimal precision and aggregate before final rounding where appropriate; prevent cumulative rounding drift.
- [ ] Verify atomic, idempotent revision BOQ transfers and approval retries.
- [ ] Prevent superseded revisions from double-counting in operational totals while preserving historical reports.
- [ ] Expose BOQ synchronization states: pending, applied, partially applied and blocked, with actionable reasons.

**Acceptance tests:** 80 m² gross minus 8 m² valid deductions = 72 m² net; overlapping deductions counted once; 1:100 and 1:20 regions produce correct quantities; zoom/rotation do not change values; recalibration preserves fixed adjustments; 100 contributions of 0.0049 total 0.49 before final rounding; repeated approval or carry-over does not duplicate quantities; unauthorized edits are rejected.

## Phase 2 — Estimator productivity and material calculations (P1)

### Workspace
- [ ] Verify or extend undo/redo, including safe BOQ reversal/staging for persisted changes.
- [ ] Support moving shapes, editing/inserting/removing vertices, splitting and merging compatible measurements.
- [ ] Add multi-select, bulk editing, bulk material/assembly assignment, copy/paste and duplication.
- [ ] Add continuous measurement, live quantity preview, keyboard shortcuts and cancellation of unfinished geometry.
- [ ] Add measurement layers with show/hide, lock and isolate controls; dynamic legends and quantity labels.
- [ ] Add measurement search/filtering and navigation from Register/BOQ to highlighted canvas geometry.
- [ ] Add side-by-side viewing, magnifier, full-screen mode, autosave and recovery of unfinished work.
- [ ] Add drawing measurement completion tracking.

### Quantity calculations
- [ ] Separate measured gross/net quantity, repetition factor, material consumption, wastage percentage, fixed allowance and audited manual adjustment. Keep derived values server-calculated.
- [ ] Add repeated-floor/typical-area multiplication with explicit applicable floors and individual overrides; prevent duplicate counting.
- [ ] Support multiple geometry variables and linked measurements in formulas, with dependency tracking, cycle prevention, unit validation and recalculation.
- [ ] Add formula version history and preserve historical formula snapshots.
- [ ] Add procurement packaging, stock lengths and rounding rules; keep purchase quantities separate from measured and BOQ quantities.
- [ ] Support configurable measurement rules (e.g. IS 1200, RICS NRM and contract-specific rules). Validate actual rules with domain experts before shipping presets.

**Acceptance tests:** Bulk edits respect permissions and package locks; undo/redo keeps BOQ consistent; 200 m² across eight identical floors totals 1,600 m²; 100 m² with 10% wastage gives 110 m² material requirement without changing measured area; 100 m of pipe sold in 6 m lengths requires 17 lengths; formula dependencies reject cycles and incompatible units.

## Phase 3 — Revision, drawing management and enterprise controls (P2)

### Revision workflow
- [ ] Add automatic visual change detection for added, removed and modified drawing regions; identify intersecting measurements for review.
- [ ] Improve carry-over alignment validation, boundary checks and accept/modify/reject actions; require verified alignment for bulk confirmation.
- [ ] Separate latest revision, under-review revision, approved baseline, issued-for-construction and superseded status. Preserve the approved commercial baseline until authorized replacement.
- [ ] Warn when revision comparison is incomplete; distinguish unconfirmed quantities from actual removals.
- [ ] Separate quantity impact, rate impact and total cost impact; flag unpriced items rather than treating unknown costs as zero.
- [ ] Preserve approved quantity and rate snapshots; apply revision changes through appropriate approval workflows.

### Commercial controls
- [ ] Categorize manual adjustments and add configurable approval requirements for significant changes.
- [ ] Add granular measurement, adjustment, review and commercial permissions; verify source and target authorization during carry-over.
- [ ] Integrate approved revision differences with variation/change orders where the existing system supports them.
- [ ] Expand audit history for geometry, calibration, formula, assignment, adjustment and approval changes.

### Drawing Register
- [ ] Add bulk PDF registration and multi-page sheet creation.
- [ ] Extend existing metadata suggestions with OCR title-block extraction and automatic revision matching; require confirmation for uncertain matches.
- [ ] Add duplicate drawing detection, folders/hierarchical organization, drawing issue status (tender, construction, as-built), estimator assignment and completion percentage.
- [ ] Add missing-drawing checklist and package pre-submission QA checks.

### Reports and exports
- [ ] Enhance existing report tabs rather than duplicating pages: summary, item-wise, BOQ mapping, revision and audit.
- [ ] Add gross/deduction/net/wastage breakdowns, unassigned material reporting, BOQ reconciliation, revision completeness and approved snapshots.
- [ ] Export annotated PDF drawings with measurement overlays and legends; provide detailed quantity calculation sheets.
- [ ] Add configurable Excel templates, background export processing and export history.

**Acceptance tests:** Unconfirmed carry-over cannot appear as a final scope reduction; approved baseline remains traceable; unauthorized source BOQ modifications fail; quantity and rate changes reconcile to total cost change; exported annotations match native drawing coordinates and reported quantities.

## Phase 4 — Performance, scalability and reliability (P2; apply throughout)

- [ ] Optimize large PDF rendering, viewport-based geometry rendering and canvas responsiveness.
- [ ] Refactor oversized frontend components incrementally; centralize editing state where useful.
- [ ] Profile database queries and add justified indexes; paginate large registers and QA results.
- [ ] Queue expensive exports, OCR and AI operations with progress, failure handling and safe retries.
- [ ] Add concurrent-edit conflict detection to prevent silent overwrites.
- [ ] Verify tenant isolation, cross-project references, authorization and transaction-safe retries.
- [ ] Expand automated geometry, formula, calibration, revision, BOQ, approval, export and frontend regression tests.

**Acceptance tests:** Test representative large drawings and registers (including 10,000 measurements); establish measurable performance targets from the baseline; verify concurrent edits, failed jobs, retries, tenant isolation and locked estimation behavior.

## Phase 5 — AI and advanced automation (P3)

- [ ] Add automatic room/boundary detection with editable area suggestions.
- [ ] Add wall, door and window detection; suggest lengths, counts and deductions.
- [ ] Improve existing automatic symbol counting with confidence scores, duplicate suppression and rotated-symbol matching.
- [ ] Add dimension extraction, AI-assisted calibration and measurement suggestions.
- [ ] Require explicit estimator confirmation before AI suggestions contribute to official quantities or BOQ.

**Acceptance tests:** Low-confidence detections remain reviewable; duplicate suggestions are suppressed; rejected suggestions never affect quantities; accepted suggestions use normal geometry validation and approval rules.

## Phase 6 — Future CAD, BIM and collaboration (P3)

- [ ] Evaluate and implement DWG/DXF support with appropriate parsing and licensing.
- [ ] Add IFC/BIM model import, object selection, property extraction and model-based quantity takeoff.
- [ ] Support combined 2D/3D takeoff with source traceability and duplicate-count prevention.
- [ ] Add real-time collaboration, presence and conflict-safe updates.
- [ ] Add advanced procurement quantity optimization.

**Acceptance tests:** Validate imported units and geometry; preserve model object references; reconcile 2D and 3D quantities without double-counting; verify collaborative edits respect permissions and approvals.

## Definition of done for every phase

- Requirements verified against existing code; completed features are reused rather than rebuilt.
- Backend, frontend, migrations, validation, authorization and audit behavior implemented as applicable.
- Existing data and approved records remain intact; migration and rollback strategy documented.
- Unit, integration and relevant frontend tests pass; manual verification steps provided.
- Update Takeoff system overview and API documentation to reflect actual behavior.
- Report changed files, tests run/results, known limitations, unresolved product decisions and remaining tasks. Do not claim completion for untested or partially implemented work.

## Suggested first prompt to Claude

Read this roadmap and inspect the latest repository implementation. Start with Phase 0 only. Produce a feature-gap matrix with evidence from actual files, identify risks and propose the Phase 1 implementation plan. Do not modify code until the audit and plan are reviewed.
