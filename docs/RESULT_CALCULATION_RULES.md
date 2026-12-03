# Result Calculation Rules

This defines a safe configurable framework, not a universal Nigerian grading policy. Each school owns its grading and assessment policy. Confirm all behavior with pilot schools before any implementation.

## Configuration

Each assessment scheme defines components, maximum marks, weights or aggregation method, permitted precision, missing-score handling, rounding mode, grading bands, pass rules, and effective academic period. Store a version; a result references the exact version used. Prevent invalid configurations such as negative maxima, overlapping/ambiguous grade bands, or weight totals inconsistent with the chosen method.

## Calculation pipeline

1. Validate the learner is enrolled in the offering for the relevant period.
2. Validate each score is numeric, within the configured range, and attached to the correct component/configuration version.
3. Apply the configured missing/absent/exempt policy; never silently treat blank as zero.
4. Normalize or weight scores according to the chosen scheme. Preserve raw marks and show the applied formula.
5. Aggregate using configured precision and deterministic arithmetic; round only at the configured stage and mode.
6. Map the final value to a single configured grade band; boundaries must be explicit and non-overlapping.
7. Compute pass/status and remarks only from school-configured rules; do not infer a pass rule from grade labels.
8. Persist calculation inputs, output, scheme version, and audit metadata in a reviewable snapshot.

## Workflow and corrections

Draft values may be edited by authorized assignees. Submission freezes a version for review. Returning reopens the permitted correction path and requires clear feedback. Approval operates on the reviewed version; any subsequent change invalidates that approval. Publication exposes only the approved snapshot. Post-publication correction creates a new revision with reason and renewed approval; retain previous revision for audit and define whether families can see correction history.

## Display and reports

Show component marks and maxima where configured, total, grade, and remarks from the same snapshot. Distinguish missing, absent, exempt, not assessed, and zero. Ensure PDF and portal display match. Define rules for class positions/ranking, ties, aggregate averages, conduct/affective domains, comments, promotion decisions, and rounding before supporting them; none are assumed by this document.

## Required validation cases

Boundary scores at every grade cut-off; zero and maximum; decimal precision; missing/absent/exempt cases; weights and normalized components; rounding ties; changed scheme after entry; concurrent edits; return after submission; reapproval; and report snapshot reproduction. Every calculation should have a worked example approved by the school.

