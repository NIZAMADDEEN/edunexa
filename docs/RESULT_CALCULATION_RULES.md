# Result Calculation Rules

This defines a safe configurable framework, not a universal Nigerian grading policy. Each school independently configures its grading system. Confirm all behavior with pilot schools before any implementation. Do not assume each programme in a school needs its own grading system; scheme scope is a school decision that must be represented explicitly.

## Configuration

Each school-defined scheme defines assessment components and maximum scores, aggregation method (including weights if used), grade boundaries and remarks, handling of missing/absent/exempt scores, permitted precision, rounding mode, and effective academic period. Store immutable versions; a published result references the exact assessment and grading versions used. Prevent invalid configurations such as negative maxima, overlapping/ambiguous grade bands, or weight totals inconsistent with the selected method. The school decides whether one scheme applies across multiple programmes or whether schemes differ.

## Calculation pipeline

1. Validate the learner has an active or otherwise permitted enrolment in the offering for the relevant period, according to school policy.
2. Validate each score is numeric, within the configured range, and attached to the correct component/configuration version.
3. Apply the configured missing/absent/exempt policy; never silently treat blank as zero. Preserve the distinction between no entry, missing, absent, exempt, and a numeric zero.
4. Normalize or weight scores according to the chosen scheme. Preserve raw marks and show the applied formula.
5. Aggregate using configured precision and deterministic arithmetic; round only at the configured stage and mode.
6. Map the final value to a single configured grade band; boundaries must be explicit and non-overlapping.
7. Compute pass/status and remarks only from school-configured rules; do not infer a pass rule from grade labels.
8. Persist calculation inputs, output, scheme version, and audit metadata in a reviewable snapshot.

## Workflow and corrections

Draft values may be edited by authorized assignees. Teacher submission freezes a version for review. An Examination Officer reviews and may return it with reasons or mark review complete. Final approval of that exact reviewed version may be performed by the Principal or by an explicitly authorized delegated approver whose delegation is active and covers the result. The teacher who submitted cannot approve it, including when delegated. Authorized publication exposes only the approved snapshot. A change after submission requires return or a controlled correction version and renewed review and approval; it must not mutate the reviewed version. Post-publication correction creates a new revision with reason, renewed review and approval by the Principal or an eligible delegated approver, and a new publication action; retain the superseded version for audit. Family visibility of correction history remains a school/product decision.

## Display and reports

Show component marks and maxima where configured, total, grade, and remarks from the same snapshot. Distinguish missing, absent, exempt, not assessed, and zero. Ensure PDF and portal display match. Define rules for class positions/ranking, ties, aggregate averages, conduct/affective domains, comments, promotion decisions, and rounding before supporting them; none are assumed by this document.

## Required validation cases

Boundary scores at every grade cut-off; zero and maximum; decimal precision; missing/absent/exempt cases; different school configurations and assessment components; aggregation methods; rounding ties; changed scheme after entry; concurrent edits; invalid workflow transitions; return after submission; teacher self-approval denial; reapproval; post-publication correction; version history; and report snapshot reproduction. Every calculation should have a worked example approved by the school. The test values in `ACADEMIC_TEST_SCENARIOS.md` are illustrative only and are not verified Nigerian standards.

