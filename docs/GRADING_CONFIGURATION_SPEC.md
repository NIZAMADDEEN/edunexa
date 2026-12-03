# Grading Configuration Specification

This specification defines the configurable data and validation behavior to confirm with schools. It does not prescribe a Nigerian grading standard or formula.

## Confirmed product requirements

- Each school independently configures grading.
- A school defines assessment components and maximum scores, grade boundaries and remarks, missing/absent/exempt handling, precision, and rounding.
- Do not hardcode a universal formula or require separate grading systems for separate programmes.
- Preserve historical configurations referenced by published results.

## Proposed configuration model

A versioned configuration may contain:

1. **Scope and effective period:** school, selected academic periods, optional programme/level/offering applicability chosen by the school, effective dates, status, and version identifier. The UI must not imply that programme-specific schemes are mandatory.
2. **Assessment components:** school-defined label/order, maximum score, permitted precision, required/optional status, and any component-specific missing/absent/exempt rules.
3. **Aggregation:** selected method and all parameters. Possible methods (such as direct sum or normalized/weighted aggregation) are examples for discovery, not required capabilities until validated. Define handling of excluded components and denominators explicitly.
4. **Grade boundaries:** ordered, non-overlapping intervals, boundary inclusivity, label, and school-authored remark. A grade label must not silently imply a pass/promotion decision.
5. **Missing/absent/exempt behavior:** explicit entry status, calculation treatment, completeness impact, display label, and any authorized override/reason. Blank/no entry remains distinct from numeric zero.
6. **Precision and rounding:** input precision, intermediate calculation precision, final precision, rounding mode, and stage at which rounding occurs.
7. **Lifecycle:** draft, validated, effective, and retired versions. Once used in a submitted result set, a version is immutable; changes create a new version.

## Configuration validation

- Component maxima are positive and scores cannot exceed their configured maximum or fall below allowed minimum.
- Component and grade-band ordering is explicit; grade intervals have no gaps/overlaps unless school policy explicitly defines an unmapped outcome.
- Aggregation parameters are complete and internally consistent; do not assume weights must sum to a particular value unless the selected method requires it.
- Missing, absent, and exempt states have defined behavior before the scheme can be activated.
- A configuration change cannot retroactively alter an already submitted, approved, or published result version.
- Show a preview with school-supplied test values and require an authorized confirmation before activation.

## Calculation and result provenance

For every calculated outcome retain references to the exact assessment and grading configuration versions, input values/statuses, calculation method/version, output precision, grade mapping, and relevant actor/time. Preserve both raw entries and derived values. A new scheme affects only results explicitly created under it.

## Decisions for school validation

Whether schemes can vary by programme, level, subject, or period; acceptable aggregation methods; incomplete-batch policy; absent and exempt semantics; grade interval conventions; remarks; decimal formats; whether rankings or promotion outcomes are needed; and when configuration becomes locked. No choice is assumed here.

