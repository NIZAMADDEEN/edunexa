# Milestone C Corrective Refinement Report

**Status:** Corrective documentation pass complete; ready for a second independent audit. This report records conceptual recommendations and open decisions. It does not indicate implementation or school validation.

## Executive summary

The six major findings from `MILESTONE_C_DESIGN_AUDIT.md` have been addressed across the conceptual database documents. The model now separates mutable result drafts from immutable submitted versions, distinguishes academic sessions from periods, aligns optional academic relationships with the ERD, models explicit student and guardian account links, and gives result-batch context one consistent proposed lifecycle.

No confirmed product or security decision was changed. Recommendations that require school evidence or product sign-off remain labeled as such. The original audit was not edited. The revised conceptual model is ready for a second audit; it is not yet a frozen logical relational design.

## Resolution of the six audit findings

| Audit finding | Refinement |
|---|---|
| **M1 — Drafts versus immutable submissions** | `ResultDraft` and mutable draft entries are separate from immutable, ordered `ResultSubmissionVersion` snapshots. A draft can create at most one submitted version; review, approval and publication refer to that exact version. A returned result creates a correction draft; resubmission creates the next immutable version and approval cycle. Empty or incomplete submission eligibility remains school-configured and open. |
| **M2 — Session versus period** | `AcademicSession` is the overarching school-defined cycle; `AcademicPeriod` is a separately identified, optionally nested term or other subdivision. The recommended relationship is zero or more periods per session, with each period belonging to one session. No period count or term pattern is assumed. The delegation tuple’s `academic_session_id` refers to the session. |
| **M3 — ERD cardinality conflicts** | The ERD and relationship catalog now allow configured structures to be absent where requirements do not mandate them: optional `ClassProgrammeContext`, optional level association, optional enrolment placement references, and zero-or-many drafts/submissions/entries where lifecycle or school validation permits. The relationship specification states participation and tenant constraints explicitly. |
| **M4 — Student identity link missing** | Added optional `StudentAccountLink` between one school-owned student record and one same-school membership carrying the Student permission. Student login is not required for an academic record. Disabling access closes the link or membership without deleting academic history. Active-link uniqueness and one-account-to-multiple-learner behavior remain open decisions. |
| **M5 — Batch context mutation conflict** | The proposed rule is consistent across the conceptual model, schema inventory and ownership documents: context is editable before first submission subject to the delegation guard, then freezes for the root. Unchanged-context corrections keep the stable batch root and create a new draft/version. A material context error discovered after submission uses a new root linked to the preserved prior root with an audited reason. This rule and the pre-submission delegation guard require explicit product sign-off. |
| **M6 — Guardian ownership ambiguity** | Added school-owned `SchoolGuardianProfile`, optional reference to a global `PlatformIdentity`, and explicit same-school many-to-many `StudentGuardianLink` relationships. A global identity reference alone grants no access. Each learner relationship must be independently established; sibling or cross-school access is never inferred. Verification methods and identity-sharing policy remain open. |

## Documents updated

- [CONCEPTUAL_DATA_MODEL.md](CONCEPTUAL_DATA_MODEL.md) — updated entity definitions, lifecycle semantics and Mermaid relationship diagram; added result-version lifecycle summary.
- [ENTITY_RELATIONSHIP_SPEC.md](ENTITY_RELATIONSHIP_SPEC.md) — expanded cardinality, participation, ownership, same-school and lifecycle descriptions.
- [DATA_OWNERSHIP_AND_RELATIONSHIPS.md](DATA_OWNERSHIP_AND_RELATIONSHIPS.md) — clarified session/period ownership, account links and result-context lifecycle.
- [DATABASE_DESIGN_DECISIONS.md](DATABASE_DESIGN_DECISIONS.md) — recorded proposed lifecycle and identity-link modeling choices and their trade-offs.
- [DATABASE_OPEN_QUESTIONS.md](DATABASE_OPEN_QUESTIONS.md) — preserved and expanded school-validation and product sign-off questions.
- [DATABASE_SCHEMA.md](DATABASE_SCHEMA.md) — aligned the conceptual entity inventory and authorization/lifecycle checks without adding SQL or physical schema.
- [MILESTONE_C_REFINEMENT_REPORT.md](MILESTONE_C_REFINEMENT_REPORT.md) — this report.

`MILESTONE_C_DESIGN_AUDIT.md` and other authoritative product/security documents were not modified.

## ERD and relationship changes

The ERD now shows session and period as different entities; class/programme applicability through an optional association; optional enrolment placements; explicit student-account and guardian-profile relationship paths; and separate result batch, context, mutable draft, immutable submission version, entry versions and pinned configuration references. It also represents correction lineage and the delegation/approval relationships without making each batch require a submitted version or every submission require an entry.

The relationship specification documents which endpoint is mandatory for each association, where participation is optional, and where same-school integrity is required. Its cardinality marks are conceptual recommendations; they are not SQL constraints or proof that the model has been implemented.

## Confirmed requirements preserved

- Each school independently configures grading; academic structures remain configurable.
- Result flow remains Teacher → Examination Officer → Principal final approval, with the existing explicitly authorized delegated-approver option for that same final action.
- Delegation remains explicit, scoped, dated, revocable and auditable; no automatic or inferred scope is added.
- A teacher cannot approve their own submitted version.
- Missing scores do not automatically become zero.
- Initial tenant isolation remains logical school-level isolation with same-school relationships and RLS/server authorization requirements.
- Multiple campuses remain deferred from the first release.

The refinement does not claim that any security control has been implemented or tested.

## Remaining open questions

These remain open because the documents do not contain school-validated evidence or an approved product decision:

- Which session and period structures, period nesting, and placement requirements apply across participating schools and programmes?
- Do schools share class identities across programme contexts, and which academic structures may be omitted for each programme?
- What is the result-entry grain, batch grouping, required context per batch type, and policy for incomplete or empty submission?
- Should an active matching delegation block pre-submission context edits until the Principal revokes it?
- Should a materially incorrect submitted context always be represented by a new linked batch root, as recommended here?
- Can one student membership link to multiple learner records, and what uniqueness rule applies to active student logins?
- How are guardian relationships verified, what evidence is retained, and can one guardian identity be shared across schools?
- Which assessment and grading configurations apply to each validated batch type, and can a batch span offerings or periods?
- What retention, archival, correction reason, audit correlation, deletion/legal-hold and event history policies are required?

These questions must be answered through school interviews, redacted examples and explicit product decisions, as applicable. Illustrative model examples are not evidence of school practice.

## Conflicts and consistency

No conflict with the confirmed product decisions was introduced. The context-edit guard and new-root correction rule are recommendations, not newly confirmed requirements. Their pending approval is stated in the model, design decisions, open questions and schema inventory. School-specific cardinalities and calendar behavior remain validation questions rather than asserted policy.

## Readiness

**Ready for a second independent conceptual-design audit:** Yes. The six major audit findings have been addressed in the documentation, with recommendations and open decisions visible for review.

**Ready to freeze logical relational database design:** Not yet. The model can inform bounded logical-design exploration, but batch shape, context correction policy, calendar/placement needs, identity-link cardinalities, and school-validated entry/completeness rules remain unresolved. Resolve those decisions or explicitly accept documented defaults before freezing keys, constraints and RLS mappings.

## Subsequent product-owner decision update — 4 December 2026

This report records the refinement status before the product-owner approvals. Decisions A, B and C, including the policy for materially incorrect published results, were subsequently approved and are recorded in [PRE_MILESTONE_D_DECISION_RECORD.md](PRE_MILESTONE_D_DECISION_RECORD.md). The context-edit guard, new-root correction rule and conceptual `SchoolClass` selector are no longer open decisions. School-validation questions, parent/student notification, exceptional historical access, and other operational questions remain open. This addendum preserves the report as a dated record and does not indicate implementation.
