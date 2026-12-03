# Database Design Decisions

**Status:** Milestone C conceptual decisions. Entries marked confirmed include product-owner approvals recorded on 2026-12-04; remaining recommendations are not settled product policy. See [PRE_MILESTONE_D_DECISION_RECORD.md](PRE_MILESTONE_D_DECISION_RECORD.md).

## Confirmed architectural and product decisions

| Decision | Status | Consequence for the conceptual model |
|---|---|---|
| Shared PostgreSQL with logical school tenant isolation for initial release | Confirmed | All school records have explicit tenant ownership; same-school relationships, server authorization, RLS, storage isolation, and automated cross-tenant testing are required. |
| Stable unique school tenant identifier | Confirmed | School identity is a root boundary; do not reuse tenant IDs or trust client selection as authority. |
| Physical per-school databases | Future enterprise option only | Do not model or implement physical isolation as an initial-release requirement. Preserve a possible future path without adding a second tenancy mode now. |
| Schools configure academic structures and grading | Confirmed | Programme, level, class, arm, subject, period, assessment and grade labels/rules are school configuration, not universal constants. |
| Programme and commercial module concepts differ | Confirmed product direction | Institution profile describes the school; programmes describe academic offerings; entitlement/configuration gates optional modules. Do not derive one from another. |
| No mandatory programme-specific grading override | Confirmed | A school may reuse a grading configuration across its programmes. This model does not require a per-programme scheme record. Actual applicability scope remains school-validation input. |
| One stable, globally unique school-owned result-batch ID | Confirmed | Batch root identity is separate from immutable submission/version IDs. The root is never reassigned; corrections with unchanged academic context remain under it. |
| School-specific result-batch dimensions | Confirmed | Capture typed academic context as applicable; do not impose one universal batch grouping or assume all dimensions are present. Required dimensions by batch type remain unresolved. |
| Teacher → Examination Officer → Principal approval → authorized publication | Confirmed | Model submission, review, final approval, and publication as distinct actions/events. Delegation changes the final approver only and adds no stage. |
| Delegated final approval | Confirmed | Principal-created explicit grant to selected active same-school staff with required permission; scope is exact batch OR full programme/class/session tuple; dated, revocable, audited. No wildcard/combined scope. |
| Teacher self-approval prohibited | Confirmed | Approval checks compare actual actor with submitter of exact version, regardless of other roles/delegation. |
| Missing, absent, exempt, blank, and numeric zero are distinct | Confirmed | Result inputs carry either a numeric value or an explicit configured state; no implicit missing-to-zero conversion. |
| Published results and grading configuration history preserved | Confirmed | Snapshots reference immutable input and configuration versions; correction creates a new cycle and retains superseded versions/publications. |
| Multiple campuses deferred | Confirmed | No campus entity/scope is needed for release one. Keep the school as the tenant root. |
| Draft context edit guard with active delegations | Product Owner approved 2026-12-04 | Block a draft context change when any active grant matches the existing or proposed context; the Principal must explicitly revoke each matching grant. Audit attempt and revocations. |
| Material academic-context error after submission | Product Owner approved 2026-12-04 | Preserve the original root/history and create a linked new stable root with corrected context, classification, reason, responsible authority and correction history. Do not alter submitted context under the original root. |
| Materially incorrect published result | Product Owner approved 2026-12-04 | Preserve historical snapshot and approval/publication/audit records, record invalidation/withdrawal, and restrict normal access; retain authorized historical/audit access. Parent/student notification and exceptional historical access remain open. |
| Delegation class selector | Product Owner approved 2026-12-04 | Conceptual target is `SchoolClass`, referenced by `class_id`; its association to `programme_id` must be valid through `ClassProgrammeContext`. The complete tuple also requires `academic_session_id`. |

## Proposed conceptual modeling choices

These recommendations translate confirmed requirements into relationships; they require review before physical design. Product-owner-approved conceptual rules are identified separately and are not recommendations.

### Tenant key on school-owned records

**Recommendation:** retain explicit school ownership on tenant-owned records, even where tenant can be reached through a parent. Use same-school composite relationship enforcement or an equivalent database-supported mechanism. Redundant tenant references can aid RLS and indexing but create consistency risk; if used, a constraint must prove equality with the parent's tenant.

**Trade-off:** direct tenant keys make row authorization and query scoping clearer; they require stricter consistency constraints. Pure parent inheritance reduces duplicated tenant values but can make policy joins and ownership audits more complex. Physical design should choose one consistent pattern and demonstrate same-school enforcement.

### Global account identity and school memberships

**Recommendation:** keep the authentication-provider identity global and school membership/roles tenant-scoped. Avoid storing an application password or MFA secret. Do not treat a global user role as a school permission.

**Trade-off:** one account can work with multiple schools without merging their access. Membership lifecycle, session refresh/revocation, and per-school permission resolution must be explicit.

### Configurable academic graph

**Recommendation:** separate academic programme, session, period, level, class, optional arm, subject catalog item, and context-specific subject offering. Represent programme/level applicability through a `ClassProgrammeContext` association rather than requiring every class to have a level or embedding programme identity in a global class label. Use school-defined labels/order and effective/version metadata where historical results need it.

**Trade-off:** normalized configuration supports diverse Nursery, Primary, Secondary, Islamiyya and combined schools, but requires onboarding validation and constraints for incomplete structures. Whether a class identity is shared across programme contexts, and whether every class context uses a level, remain open. Do not assume all schools use every node.

### Academic session and period distinction

**Recommendation:** model a school-defined `AcademicSession` as an overarching cycle and `AcademicPeriod` as a term or other configurable subdivision. A session may have zero or more periods; period names, types, ordering, nesting, number, and use are school-configured. The delegation tuple's `academic_session_id` references the session concept, not a term/period.

**Trade-off:** explicit identities clarify enrolment history, result context, and delegated scope while preserving calendar variation. Validate whether every period belongs to a session and whether periods need nesting before logical design; no three-term structure is assumed.

### Student and guardian account links

**Recommendation:** keep the school-owned student academic record independent from authentication. A student can exist without a login. When student portal access is provided, use an optional same-school link from the student to a school membership with student permission. Global account suspension, membership suspension, or link closure blocks future access but does not delete the academic record.

Represent a guardian's relationship through a school-owned `SchoolGuardianProfile` and separate explicit `StudentGuardianLink` records. A profile may optionally reference a global platform identity; that reference is not an authorization grant. Each link is for exactly one learner and one guardian profile, with verification status/source/time on that relationship. Siblings have separate links; one learner's verified link grants no access to another learner.

**Trade-off/open:** this separates authentication and school-specific authority but leaves identity verification, whether one platform identity has multiple school profiles, active student-link uniqueness, and whether one student account can access multiple learner records for explicit validation.

### Draft and submitted result lifecycle

**Recommendation:** distinguish a mutable `ResultDraft` workspace and its draft entries from an immutable `ResultSubmissionVersion`. A draft may be edited and may be submitted once; submission creates a new ordered version and freezes entries, context, actor/time, validation outcome, and configuration references. Review, approval, and publication are events/state projections against that exact immutable version, not copies. A return creates a new correction draft linked to the prior version. Resubmission creates the next version and repeats the approved workflow. Approved and published history never mutates.

**Trade-off:** this keeps classroom edits practical while giving review/approval a stable audit target. Empty/incomplete submission acceptance and the exact result-entry uniqueness grain remain school-validation questions. The recommendation does not set a universal minimum number of entries.

### Assessment and grading version pinning

**Recommendation:** represent an assessment plan as the link from configured offering/period to exact assessment and grading configuration versions. A submitted result retains those references and source inputs.

**Trade-off:** immutable versions make historical reproduction possible and prevent silent recalculation, while requiring controlled activation/version lifecycle and configuration provenance. The product does not require separate schemes for every programme.

### Stable result batch and immutable versions

**Recommendation:** model `ResultBatch` as stable school-owned root and `ResultSubmissionVersion` as an immutable ordered child. Place frozen student/component entries under each version; store review, approval and publication as events against the precise version. Store a calculation snapshot tied to exact inputs/config versions.

**Trade-off:** stable root identity supports scope and correction history; version-level events prevent a later correction from rewriting what was reviewed, approved, or published. The entry uniqueness grain and required batch dimensions must be validated before physical keys are chosen.

### Result-batch context lifecycle

**Approved conceptual rule (Product Owner, 2026-12-04):** one typed context definition belongs to each stable batch root. It distinguishes session from period and may carry applicable period, programme, `SchoolClass`, class/programme context, arm, subject/offering, and assessment-plan references. A school-validated batch type determines required dimensions; never infer missing dimensions. A draft context edit is blocked if an active delegation matches the existing or proposed context until the Principal explicitly revokes each matching grant. First submission freezes context for that root. Corrections with unchanged context retain the root and create a new draft/version. A material error changes academic identity or authorization meaning and requires a new root linked to the retained prior root, with classification, responsible authority, reason and correction history. A materially incorrect published result is restricted from normal access while historical data/events are retained and marked invalidated/withdrawn.

**Remaining open:** This rule protects historical interpretation and grant scope. Whether a batch type spans multiple offerings/classes and the exact context dimensions must be learned from schools. Parent/student notification and exceptional historical access for invalidated publications remain product decisions. This model does not use a context-version path under the same root.

### Typed delegation scope clauses

**Recommendation:** represent each grant as one delegator, one delegate, one required permission, captured timezone/date boundaries, lifecycle metadata, and one-or-more typed clauses. A clause is exactly one stable batch ID or a complete `programme_id` + `class_id` (`SchoolClass`) + `academic_session_id` tuple. Enforce a valid same-school programme/class association through `ClassProgrammeContext`; use typed same-school references rather than an unchecked object ID.

**Trade-off:** typed clauses make validation and same-school enforcement explicit, at the cost of more structured relationships. No clause means no authority. Multiple clauses enumerate independent grants; separate delegations never union to create a new scope.

### Approval and audit event separation

**Recommendation:** approval event records the actual actor identity/membership and capacity (`Principal` or `delegated approver`); delegated approvals include one delegation reference. A separate append-oriented security/audit event records decision outcomes and relevant transitions. Keep each tied to tenant and exact version.

**Trade-off:** domain approval history supports workflow and reports; security audit captures attempted/denied access and operational actions. Duplication of event metadata is possible, so define a canonical event reference/correlation model and retention policy before implementation.

### Student and guardian boundary

**Recommendation:** initially treat learner records as school-owned and guardian access as an explicit same-school relationship. Do not create a global student profile or infer access across sibling, school, or transfer relationships. The more specific optional student account link and per-school guardian profile/link model above is the conceptual baseline for review.

**Trade-off:** this protects tenant privacy and keeps ownership clear but leaves duplicate resolution and transfer history unresolved. Those workflows require validated policy before any cross-school identity linkage.

### Platform support boundary

**Recommendation:** keep Platform Super Admin grants separate from tenant memberships. Represent exceptional support authorization as a separate, narrow, time-bounded grant and audit every attempted access. Do not use a platform role to bypass RLS.

**Trade-off:** strong separation reduces routine data exposure but requires an operational approval and customer-notification process that is still undecided.

## Design constraints for physical modeling

- Every exposed school-owned row must have a predictable tenant ownership path for RLS.
- Every tenant relationship must be enforceably same-school; application checks alone do not suffice.
- State transitions, version creation, approval/revocation races, and audit writes need transactional semantics, but this document does not prescribe SQL, RPC, or framework shape.
- Submitted inputs, calculation snapshots, approval events, and publication events must be immutable to ordinary operations.
- Sensitive report download requires fresh authorization; object keys and long-lived signed URLs cannot be the only access control.
- Cross-tenant security tests must cover database relations, server routes, exports, joins/search, RPCs/functions, and storage actions.
- Platform security records and school academic records must remain distinguishable by ownership and authorization.

## Decisions intentionally not made here

This document does not select table names/types, UUID implementation, partitioning, indexes, physical schema layout, a particular soft-delete pattern, exact audit-storage technology, mandatory academic hierarchy, school-specific batch key, global identity strategy for learners/guardians, retention/deletion policy, or authorization endpoint design. Track these in [DATABASE_OPEN_QUESTIONS.md](DATABASE_OPEN_QUESTIONS.md).
