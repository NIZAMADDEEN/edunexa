# Entity Relationship Specification

**Status:** Conceptual relationship specification for Milestone C. Cardinalities and names are proposed for review and do not define SQL tables or migrations.

See [CONCEPTUAL_DATA_MODEL.md](CONCEPTUAL_DATA_MODEL.md) for entity purpose and attributes. This document focuses on relationship meaning, cardinality, and invariants.

## Relationship conventions

- **Tenant root:** `School` is the root owner for all school-owned data.
- **Global identity:** `PlatformIdentity` represents an authenticated account; school roles are granted by `SchoolMembership` and never inferred from global identity.
- **Same-school rule:** every relationship between school-owned records must resolve to the same `school_id`. Use enforceable composite references or an equivalent constraint design in physical modeling; server checks alone are insufficient.
- **Historical relationship:** if a record is needed to explain an old result, preserve its identity/version and effective context rather than redirecting the relationship to current data.
- **Cardinality:** `1`, `0..1`, and `0..*` below express conceptual minimum/maximum; school-specific data may refine optionality.

## Identity and tenant relationships

| Relationship | Cardinality and meaning | Integrity rule |
|---|---|---|
| PlatformIdentity — SchoolMembership | Identity `0..*` memberships; each membership references exactly one identity and one school. | Membership identity/school pair is unique for the active membership model. A user's active school selection is context only. Rejoining/history representation remains a physical-design choice. |
| School — SchoolMembership | School `0..*` memberships; each membership is tenant-owned by exactly one school. | All role and assignment grants through a membership inherit its tenant. Deactivated/revoked memberships no longer authorize later requests. |
| SchoolMembership — Role/PermissionGrant | Membership `0..*` grants; each grant applies to exactly one membership and permission/role definition. | No tenant staff identity can create their own privileged grant. Separate platform role grants from school membership grants. |
| School — Subscription/Entitlement — ModuleConfiguration | School `0..*` entitlement history; enabled module configuration belongs to that school and module. | Entitlement controls feature availability, not resource-level permission. A module's school data remains tenant-owned. |
| PlatformIdentity — PlatformRoleGrant | Identity `0..*` platform grants; grant has platform scope, grantor, lifecycle. | No implied school membership or access to student records. Exceptional support access is a different explicit authorization. |

## Configurable academic structure

| Relationship | Cardinality and meaning | Integrity rule |
|---|---|---|
| School — Programme | School `0..*`; each programme belongs to exactly one school. | Programme labels and types are configurable. A school may have multiple programmes; no universal hierarchy. |
| Programme — AcademicLevel | Programme `0..*`; each configured level is associated with one same-school programme. | Names/order/progression are data, not hardcoded enums. Cross-programme level sharing is not assumed. |
| School — AcademicSession/Period | School `0..*`; a session may have `0..*` subordinate periods; period hierarchy is not fixed. | Same-school and date integrity. Period count, names, calendar system and overlap policy are unresolved. |
| Programme/Level — Class | Programme may define `0..*` levels and classes; each class uses school-defined programme/level context as applicable. | Required associations and historical class identity semantics require school validation. |
| Class — Arm | Class `0..*` arms; an arm belongs to one class and school. | Arms/sections may be absent where a school does not use them. Do not create a mandatory arm dimension. |
| School — Subject — SubjectOffering | School owns subject catalog items; a subject can have `0..*` offerings; an offering references same-school subject and applicable programme/class/period context. | Do not assume each subject is offered to every class or that every school has a subject concept identical to another. |
| School — GradingConfiguration — Version | School owns configuration families and ordered versions; each version has school-approved scope/applicability and lifecycle. | No version used by a submitted result may be silently edited. Scheme reuse across programmes is allowed if chosen by the school; programme-specific overrides are not required by product policy. |
| Offering/Period — AssessmentPlan — ConfigurationVersion | Assessment plan binds applicable academic context to exact assessment and grading configuration versions. | Every referenced object is same-school. Which dimensions select a configuration remains open. |

Academic structures may be optional or differently named in Nursery, Primary, Secondary, Islamiyya, and combined institutions. Any requirement for a level, class, arm, subject, period, or offering must come from the configured school model and validated workflow, not a universal database assumption.

## Learners, guardians, and staff relationships

| Relationship | Cardinality and meaning | Integrity rule |
|---|---|---|
| School — Student | School `0..*` students; each initial-release student record belongs to one school. | Do not assume globally shared learner records across tenants. Cross-school transfer/history handling is unresolved. |
| Student — Enrolment — Academic context | Student `0..*` enrolment history records; each record references one same-school student and configured programme/period/class/arm context as applicable. | Placement change creates history; no update that erases prior placement. Exact effective-date and multiple concurrent enrolment rules are open. |
| Student — Guardian — StudentGuardianLink | Many-to-many via explicit school-scoped links. | Link carries verification/status/effective metadata. Guardian access is derived from the current link plus permissions; no sibling or cross-school inference. |
| SchoolMembership — TeachingAssignment — Offering/Class | A staff membership `0..*` assignments; each assignment references an active same-school member and exact academic scope. | An assignment grants only the defined actions and periods; assignment effective history retained for authorship/audit. |
| Student/Enrolment — Assessment/Result Entry | Each entry version belongs to a specific student in a valid same-school enrollment/context. | Validate entry's enrollment and offering compatibility at write/submit. A student ID alone does not confer roster/result access. |

Whether guardian identity is an authenticated global account, one school-scoped contact record, or a separate identity plus school links is unresolved. The physical design must prevent a guardian's association in one school from implying visibility in another.

## Result workflow relationships

| Relationship | Cardinality and meaning | Integrity rule |
|---|---|---|
| School — ResultBatch | School `0..*` batches; each batch belongs to exactly one school. | Root ID is globally unique and stable, never reassigned. Tenant is derived from stored root. |
| ResultBatch — BatchAcademicContext | Batch has one captured context definition, potentially with optional typed associations. | Same-school academic references only. Required dimensions vary by school-defined batch type. Context is not silently changed after a version is submitted. |
| ResultBatch — SubmissionVersion | Batch `0..*` ordered versions; each version belongs to one root and has a stable version identity/number within that root. | Correction with unchanged context keeps root ID; each version has its own submitter, immutable entries, review, approval, publication evidence. |
| SubmissionVersion — ResultEntryVersion — Student/Component | Version `0..*` entries; each entry belongs to one version and identifies one student/component result and status/value. | Enforce uniqueness at the school-approved entry grain; exact grain is open. Numeric zero, blank/no entry, missing, absent and exempt remain distinguishable. |
| SubmissionVersion — ConfigurationVersion | Each submission references exact assessment/grading versions needed to reproduce calculations. | Same-school references; historical values remain available. No current-config recalculation of prior published outcomes. |
| SubmissionVersion — ReviewEvent | Version `0..*` chronological review events, each by an authorized Examination Officer membership. | Review is not approval. Each decision references the exact version and records reason/action/time. |
| SubmissionVersion — ApprovalEvent | Version `0..*` decision history; successful final approval references the exact reviewed version. | Actual actor and capacity recorded. Direct Principal approval has Principal capacity and no delegation reference; delegated approval references exactly one same-school delegation. Teacher submitter self-approval is prohibited. |
| PrincipalMembership — Delegation — DelegateMembership | Principal may create `0..*` grants; each grant has one delegator and one selected delegate, both same-school. | Active Principal authority at creation; delegate active account, same-school membership, and required permission. Grant records permission, scope clauses, dates/timezone, revocation/invalidation. |
| Delegation — ScopeClause — ResultBatch/AcademicTuple | One delegation has `1..*` explicit clauses. A clause identifies either a batch root or a complete programme/class/session tuple. | Clause is not an unchecked polymorphic foreign key. Exactly one clause form is populated. No partial/wildcard selectors or union of grants. |
| ApprovalEvent — Delegation | Direct Principal approval references none; delegated approval references one grant. | Grant must be active and independently cover the batch at approval time. A stable batch scope covers only that root, including its correction versions while grant valid. |
| ApprovalEvent — PublicationEvent — Snapshot | Publication event refers to one exact approved version/snapshot; a snapshot may have `0..*` artifacts. | Publication never changes the approved version. New correction publication supersedes but does not erase prior history. |

The date interval for delegation is the inclusive local calendar interval in the school's timezone captured when granted: starts at local midnight on start date and ends immediately before local midnight after expiry date. Persist resolved boundaries conceptually so later timezone changes do not alter the historical grant. Revocation and approval are serialized; whichever transaction commits first controls subsequent authorization and both decisions are audited.

## Governance, audit, and storage relationships

| Relationship | Cardinality and meaning | Integrity rule |
|---|---|---|
| Actor — AuditEvent — Target | One actor may generate many events; event identifies target type/reference, version where applicable, action, outcome, tenant/platform scope and time. | Append-only for ordinary roles; actor and tenant derived from trusted request context. No secrets/unnecessary student payload. |
| PlatformSupportAuthorization — SupportActor/Authorizer/SchoolResource | Time-bounded grant identifies authorizer, Platform Super Admin, purpose, tenant/resource scope and validity. | Not a standing membership. Every access attempt is checked against grant and audited. Approval/notification workflow is open. |
| School — StorageObject — OwningRecord | Each school-owned object has one tenant and explicit same-school owner relation. | Private storage. Object path is not authorization. Sensitive report access rechecks identity/relationship/permission at download time. |
| ReportArtifact — ResultSnapshot/Publication | Artifact is generated from exact authorized snapshot/report configuration and retains checksum/object lifecycle metadata. | Private by default; fresh download authorization; short-lived capability only after authorization; audit allowed/denied sensitive access. |

## Candidate entities intentionally not mandated

- **Teacher profile:** separate entity only if validated teacher-only attributes require it; membership plus permissions/assignments are sufficient for authorization.
- **Campus:** excluded from initial release; future-compatible school ownership is enough. Do not add a campus scope now.
- **Separate table per school type/programme:** rejected as a conceptual direction because academic structures are configurable.
- **Separate grading scheme per programme:** not required. A school may choose applicability differences only if validated and modeled through configuration scope.
- **Per-score audit table:** whether every draft keystroke needs history is unresolved; immutable submission versions, workflow events, and security audit are required concepts.
- **Platform-wide global student/guardian person graph:** not assumed; privacy and cross-tenant implications require explicit product decisions.
