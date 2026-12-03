# Milestone C Independent Conceptual Database Design Audit

**Audit scope:** Conceptual data model and database documentation only. Reviewed the six requested database documents and cross-checked the product, academic workflow, grading, tenancy, RLS, authentication, security, permissions, and result approval specifications.

**Limit:** This is a documentation review. It does not establish that any security control is implemented or tested.

## 1. Executive assessment

The Milestone C documents form a strong conceptual baseline. They cover the approved shared-database tenant model, configurable academic structures, school-scoped memberships, versioned results, delegated approval, private report ownership, audit requirements, and the separation between platform and school authority. They also distinguish confirmed decisions from recommendations and school-validation questions in most places.

No critical gap was found that invalidates the overall conceptual model. However, several **Major** issues should be resolved before logical relational design is treated as authoritative: draft-versus-submission version semantics are ambiguous; academic session and period identity is not consistently modeled; the ER diagram imposes some mandatory relationships that the prose leaves optional; the student account-to-learner link is not represented; and result-batch context-change rules conflict across documents.

## 2. Confirmed strengths

- **Tenant ownership is explicit.** `DATA_OWNERSHIP_AND_RELATIONSHIPS.md` distinguishes platform-, school-, identity-provider-, and externally stored tenant-owned data. It states same-school invariants across memberships, academic structures, results, delegation, reports, and storage.
- **Membership is separate from identity and authorization.** A global authenticated identity can have separate school memberships; school roles and permissions flow through the membership. The active school selector is not treated as authority.
- **RLS and server authorization are both represented.** The conceptual design is consistent with `TENANT_ISOLATION_SPEC.md` and `RLS_POLICY_DESIGN.md`: server checks, database constraints/RLS, and storage policy are distinct enforcement layers. It does not claim they are implemented.
- **Academic structures remain configurable.** Programme, level, class, arm, subject, offering, period, and grading configuration are not presented as universal Nigerian structures. The model does not require a grading scheme per programme, consistent with `PRODUCT_REQUIREMENTS.md` and `GRADING_CONFIGURATION_SPEC.md`.
- **Result root and version identities are distinguished.** The stable school-owned batch root is separate from submission versions, and result entries, configuration references, review, approval, publication, and report artifacts retain version provenance.
- **Delegated approval preserves the approved controls.** The documentation includes same-school Principal and delegate memberships, required permission, exact batch or complete programme/class/session scope, validity/timezone, revocation and Principal-authority invalidation, actual actor/capacity, delegation reference, self-approval prohibition, serialization, and audit. This matches `RESULT_APPROVAL_WORKFLOW.md` and `ACADEMIC_WORKFLOW_SPEC.md`.
- **Privacy and file access are considered.** Student/report objects have tenant and owner relationships; report download requires fresh authorization and audit, with short-lived signed access not treated as the sole control.
- **Platform privileges are separated.** Platform Super Admin authority is not a school membership or implicit access to school records. Exceptional support authorization is explicit, scoped, time-limited, and audited.
- **Security policy is not conflated with database implementation.** MFA/session policy is delegated to the authentication boundary and relevant docs state controls are requirements, not implementation evidence.

## 3. Critical design gaps

**None identified.** The main risks are resolvable conceptual-definition and relationship-cardinality issues rather than a failure of the tenant or academic model as a whole.

## 4. Major design concerns

### M1 — Mutable drafts and immutable submission versions are not cleanly separated

`CONCEPTUAL_DATA_MODEL.md`, **Assessment, result, and governance** and **Data lifecycle and immutability**, describes a “Result submission/version” as an immutable submitted collection, but also says a batch can contain “ordered draft/submitted correction versions.” `DATABASE_SCHEMA.md`, **Assessment and results**, separately lists editable `assessment_entries` and immutable `result_batch_entry_versions`, but does not make their lifecycle/identity relationship explicit. The ER diagram then requires at least one `RESULT_SUBMISSION_VERSION` per batch and at least one entry per version (`||--|{`), although the prose describes draft/zero-or-more version histories and school-configured completeness behavior.

This affects what is mutable, what receives a version number, what a review references, and how empty/incomplete drafts are represented. Before logical design, distinguish the mutable draft workspace/entry set from the immutable submission snapshot, and state whether review and approval reference only the immutable snapshot. Align the diagram’s minimum cardinalities with that lifecycle and with validated completeness rules.

### M2 — Academic session and academic period are not consistently distinct

`CONCEPTUAL_DATA_MODEL.md`, **School profile, branding, and configurable academics**, defines one “Academic calendar/session and period” concept. `ENTITY_RELATIONSHIP_SPEC.md`, **Configurable academic structure**, uses `AcademicSession/Period` and suggests a session may contain subordinate periods. The ER diagram instead has a single `ACADEMIC_PERIOD` node. Elsewhere, delegated scope requires the exact `academic_session_id` tuple, while batch context can contain session/period associations.

The documentation needs one unambiguous conceptual distinction between an academic session/year and its periods (terms or school-defined equivalents), or an explicit decision that some schools use a flat period model. This is necessary to define enrolment, subject offering, batch context, configuration applicability, and how the confirmed session-level delegation tuple matches results across periods. Do not infer a Nigerian calendar structure.

### M3 — ERD mandatory links conflict with “as applicable” academic structures

The prose in `ENTITY_RELATIONSHIP_SPEC.md`, **Configurable academic structure** and **Learners, guardians, and staff relationships**, says programme/level, class, arm, and enrolment context are applicable as configured and may vary. In contrast, the ERD in `CONCEPTUAL_DATA_MODEL.md`, **Conceptual relationship diagram**, encodes a required level for every class (`ACADEMIC_LEVEL ||--o{ SCHOOL_CLASS`) and a required class for every enrolment (`SCHOOL_CLASS ||--o{ ENROLMENT`). This may force structures the prose explicitly leaves optional.

Reconcile relationship optionality before using the ERD as a logical-design input. Keep mandatory links only where confirmed product requirements require them; otherwise show optional/configuration-dependent links or mark the diagram as non-cardinality-authoritative.

### M4 — Authenticated student identity is referenced but not modeled as a relationship

`CONCEPTUAL_DATA_MODEL.md`, **People and academic participation**, says student access may use an “own-account link,” and `PRODUCT_REQUIREMENTS.md` includes a planned student portal. However, no explicit student-account relationship appears in the entity tables or ER diagram. The guardian link is represented, but the student's authenticated identity-to-student-record mapping is not.

Before logical design, specify whether a student account is a school membership, a separate student-to-auth-identity link, or another validated model. Define tenant scope, verification, uniqueness, lifecycle/revocation, and whether one identity can link to multiple student records. The model must prevent guessing another learner's ID from becoming access. This is an authorization relationship, not necessarily a new global student entity.

### M5 — Material result-context changes have conflicting identity rules

`CONCEPTUAL_DATA_MODEL.md`, **Result identity and version relationship**, allows a materially different context to use “a new root identity or a separately approved, explicit context-version model.” `DATABASE_SCHEMA.md`, **Assessment and results**, allows a new batch or explicitly versioned context, but **Integrity and lifecycle rules** says materially different context requires a new root identity. The options are not reconciled.

This affects batch immutability, historical report interpretation, and delegated authority: an exact-batch delegation covers a stable root, so allowing that root’s academic context to change can change what that grant denotes. Obtain a product decision and use one rule consistently. Until decided, do not silently reassign or broaden a batch context.

### M6 — Guardian identity scope is ambiguous across the model

`CONCEPTUAL_DATA_MODEL.md` describes either a school-scoped guardian record or a tenant-scoped identity link. Its ERD names `GUARDIAN_IDENTITY` without showing a school relationship, while `DATA_OWNERSHIP_AND_RELATIONSHIPS.md` says the guardian context must be same-school and the global identity is only a reference. These are compatible only if the global identity is clearly separated from the tenant-scoped guardian/contact record and relationship.

Keep guardian identity verification open for school/privacy research, but clarify the conceptual ownership pattern before relational modeling. A global login identity may be referenced by multiple explicit school-scoped guardian links; that must never itself grant cross-school access.

## 5. Minor improvements

- **Canonical entity vocabulary:** Across `DATABASE_SCHEMA.md` and the new documents, “users”/“Platform identity,” “assessment entries”/“result entry versions,” and “grading scheme”/“grading configuration” vary. Publish a small glossary or map conceptual names to the inventory names before choosing table names.
- **Entry grain and constraints:** `ENTITY_RELATIONSHIP_SPEC.md`, **Result workflow relationships**, leaves result-entry uniqueness grain open. That is appropriate, but logical design cannot set keys until a school-validated entry grain is known (for example, the relevant enrollment, offering, component, and version combination).
- **Audit event target strategy:** `DATABASE_DESIGN_DECISIONS.md`, **Approval and audit event separation**, recognizes possible duplication between workflow events and security audit events. Define a canonical event/correlation reference, target-retention behavior, and whether typed target references or durable target snapshots are needed. Avoid unbounded generic references that become unintelligible after record archival.
- **Publication linkage/cardinality:** The ERD links `APPROVAL_EVENT` to `PUBLICATION_EVENT`, while `ENTITY_RELATIONSHIP_SPEC.md` describes publication as referring to an approved version/snapshot. State whether publication must reference the exact approval event, the approved submission version, or both, and whether a single approval can authorize more than one publication event.
- **Session/configuration audit detail:** `CONCEPTUAL_DATA_MODEL.md`, **Audit coverage by entity group**, provides broad audit coverage. Retain a matrix tying each stateful entity/event to the existing required actor, tenant, outcome, time, and version fields during logical design.
- **MFA/session boundary:** Keeping MFA factors in Supabase Auth is appropriate; no factor table is needed in the school schema. Link the conceptual identity/account lifecycle explicitly to the approved session-revocation policy in `AUTHENTICATION_AND_AUTHORIZATION.md`, while leaving provider-specific session representation as an implementation choice.
- **Orphan and retention behavior:** The documents correctly defer retention/deletion policy. Before design sign-off, define what happens when a school, membership, student, storage artifact, or referenced configuration is archived or legally deleted, without cascading away protected academic/audit history.

## 6. Cross-document inconsistencies

| Finding | Documents/sections | Classification |
|---|---|---|
| Draft versions are included in the “Result submission/version” concept, but that concept is also defined as immutable after submission; prior schema inventory separately uses editable `assessment_entries` and immutable `result_batch_entry_versions`. | `CONCEPTUAL_DATA_MODEL.md` **Assessment, result, and governance** / **Data lifecycle and immutability**; `DATABASE_SCHEMA.md` **Assessment and results** | Major |
| Text describes zero-or-more/optional result context and workflow stages, but the Mermaid ERD requires at least one submission version per batch and one entry per version. | `CONCEPTUAL_DATA_MODEL.md` **Assessment, result, and governance** / **Conceptual relationship diagram**; `ENTITY_RELATIONSHIP_SPEC.md` **Result workflow relationships** | Major |
| Session and period are combined in one concept in one file, hierarchical in another, and represented by one ERD node, although delegation scope names an exact academic session. | `CONCEPTUAL_DATA_MODEL.md` **School profile, branding, and configurable academics**; `ENTITY_RELATIONSHIP_SPEC.md` **Configurable academic structure**; `RESULT_APPROVAL_WORKFLOW.md` **Scope matching** | Major |
| Class-to-level and enrolment-to-class are mandatory in the ERD but configuration-dependent in relationship prose. | `CONCEPTUAL_DATA_MODEL.md` **Conceptual relationship diagram**; `ENTITY_RELATIONSHIP_SPEC.md` **Configurable academic structure** / **Learners, guardians, and staff relationships** | Major |
| A materially changed batch context may retain the root under a context-version model in some passages, while another passage requires a new root. | `CONCEPTUAL_DATA_MODEL.md` **Result identity and version relationship**; `DATABASE_SCHEMA.md` **Assessment and results** / **Integrity and lifecycle rules** | Major / Open decision |
| Guardian identity is represented as a possibly global identity in the diagram but tenant-scoped guardian/contact context in ownership prose. | `CONCEPTUAL_DATA_MODEL.md` **People and academic participation** / ERD; `DATA_OWNERSHIP_AND_RELATIONSHIPS.md` **Students, guardians, enrolments** | Major / Open decision |
| Entity terms differ between the inventory and expanded model, without a canonical mapping. | `DATABASE_SCHEMA.md` versus `CONCEPTUAL_DATA_MODEL.md` and `ENTITY_RELATIONSHIP_SPEC.md` | Minor |

Other reviewed controls—tenant isolation, no programme-specific grading requirement, delegated scope rules, teacher self-approval prohibition, private report access, and Platform Super Admin separation—are consistent with their authoritative product/security documents.

## 7. Unresolved questions that must remain open

The audit does not choose school policy. Keep these open until evidence or an explicit product decision resolves them:

- Which session/year and period hierarchy each participating school uses, and which identifiers are needed for the confirmed delegation tuple.
- Which programmes require levels, classes, arms, subjects, or offering periods, and whether each student enrolment must have a class.
- What constitutes a result batch for each validated school context, which academic-context dimensions are required, and whether batches may span classes/subjects/periods.
- Whether a materially changed context always creates a new batch root or can use a context version; ensure batch-scoped delegations cannot silently gain scope through a context change.
- Whether draft editing is represented by a mutable workspace plus immutable submitted snapshots, or another model that makes the same lifecycle guarantees; define entry grain and incomplete/empty submission policy from school validation.
- How student and guardian authenticated accounts link to school-owned records, including identity verification, multiple links, revocation, duplicate handling, and cross-school privacy.
- Which staff permissions perform publication and access audit records; exact role-action matrix remains a pre-build deliverable.
- Which grading configuration scopes schools actually need; no programme-specific override is required by product policy.
- Audit event correlation, retention, deletion/legal hold, tamper evidence, storage/report retention, backup and recovery objectives.
- The support-access approval/notification procedure and provider-specific MFA/session enforcement details.

## 8. Recommended corrections, with exact document references

These are recommendations for a follow-up approval pass; no existing conceptual document was changed during this audit.

1. **Separate draft and submission identities.** In `CONCEPTUAL_DATA_MODEL.md` **Assessment, result, and governance** and **Conceptual relationship diagram**, define mutable draft state separately from an immutable submitted version. Align `DATABASE_SCHEMA.md` **Assessment and results** so `assessment_entries` and `result_batch_entry_versions` have an explicit relationship and clear ownership. Update `ENTITY_RELATIONSHIP_SPEC.md` **Result workflow relationships** to define the submitted snapshot as the review/approval target.
2. **Correct diagram cardinalities.** In `CONCEPTUAL_DATA_MODEL.md` **Conceptual relationship diagram**, replace mandatory minimums for batch→submission, submission→entry, level→class, and class→enrolment where those minimums are not confirmed. Make diagram semantics match the prose and distinguish optional/configuration-dependent links.
3. **Separate academic session from period in terminology.** Align `CONCEPTUAL_DATA_MODEL.md` **School profile, branding, and configurable academics**, `ENTITY_RELATIONSHIP_SPEC.md` **Configurable academic structure**, `DATABASE_SCHEMA.md` **Configurable academics**, and the ERD. Map the `academic_session_id` in `RESULT_APPROVAL_WORKFLOW.md` **Scope matching** to the conceptual session identifier, not an ambiguous term/period identifier.
4. **Add the student-to-authenticated-identity relationship.** In `CONCEPTUAL_DATA_MODEL.md` **People and academic participation** and `ENTITY_RELATIONSHIP_SPEC.md` **Learners, guardians, and staff relationships**, add the concept and authorization/lifecycle rules for the student portal's “own-account link.” Do not make it global or cross-tenant by implication.
5. **Resolve batch context mutation once.** Harmonize `CONCEPTUAL_DATA_MODEL.md` **Result identity and version relationship** with `DATABASE_SCHEMA.md` **Assessment and results** and **Integrity and lifecycle rules**. Record the chosen product rule and explain the impact on batch ID delegation scope and historical version provenance.
6. **Clarify guardian ownership.** In `CONCEPTUAL_DATA_MODEL.md` **People and academic participation** and the ERD, distinguish a global auth identity reference from the school-owned guardian/contact and relationship records; keep identity-sharing policy open until validated.
7. **Add a compact conceptual glossary.** Map entities in `DATABASE_SCHEMA.md` to their names in the expanded conceptual documents and explicitly distinguish mutable draft entries from submitted result-entry versions.
8. **Clarify publication and audit references.** In `ENTITY_RELATIONSHIP_SPEC.md` **Result workflow relationships** and `DATABASE_DESIGN_DECISIONS.md` **Approval and audit event separation**, specify which exact approval/version a publication references and how workflow events correlate with security audit without duplicating or losing history.

## 9. Final readiness decision

**Milestone C is not ready to close as an approved conceptual baseline.** The tenant and security foundation is sound, but the major lifecycle, academic-context, cardinality, and identity-link ambiguities should be resolved and reviewed first.

**The project should not yet proceed to a frozen logical relational database design.** It may proceed with a bounded design-resolution pass and school validation using the questions above. Once those major decisions are settled, the current documentation is a strong foundation for logical entities, keys, same-school constraints, and RLS mapping. No SQL, migrations, implementation, or test evidence is part of this audit.
