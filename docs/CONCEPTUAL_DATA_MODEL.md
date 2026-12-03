# Conceptual Data Model

**Status:** Milestone C conceptual design. This document describes domain concepts and integrity expectations; it is not a physical schema, SQL specification, or claim of implementation.

## Decision labels

- **Confirmed requirement:** Approved product, academic, or security decision already present in project documentation.
- **Design recommendation:** A conceptual modeling choice proposed here to satisfy those requirements; review it before physical design.
- **Unresolved:** A policy or school-practice question that requires product or school validation.

Use this document with [ENTITY_RELATIONSHIP_SPEC.md](ENTITY_RELATIONSHIP_SPEC.md), [DATA_OWNERSHIP_AND_RELATIONSHIPS.md](DATA_OWNERSHIP_AND_RELATIONSHIPS.md), [DATABASE_DESIGN_DECISIONS.md](DATABASE_DESIGN_DECISIONS.md), and [DATABASE_OPEN_QUESTIONS.md](DATABASE_OPEN_QUESTIONS.md). Existing [DATABASE_SCHEMA.md](DATABASE_SCHEMA.md) remains the concise domain inventory; this set expands it.

## Modeling principles

Approved result-context and delegation-selector clarifications are recorded in [PRE_MILESTONE_D_DECISION_RECORD.md](PRE_MILESTONE_D_DECISION_RECORD.md).

1. **Confirmed:** one shared PostgreSQL database initially, with logical school-level tenant isolation, stable unique school identifiers, same-school relationships, server authorization, RLS, and isolated storage access. Physical per-school databases are a possible future enterprise option only.
2. **Design recommendation:** treat a school-owned record's tenant as an explicit, immutable ownership dimension. On every relationship between tenant-owned records, require the same tenant. Authorization must derive ownership and actor permissions from trusted records, not request fields or UI state.
3. **Confirmed:** structures and grading are configurable. Institution profile, programmes offered, and activated commercial modules are separate concepts. Do not encode Nursery/Primary/Secondary/Islamiyya class names, term counts, subjects, grading boundaries, or components as universal rows or logic.
4. **Confirmed:** the standard result path is Teacher submission → Examination Officer review → Principal approval (or an eligible explicitly delegated approver performing that same final approval) → authorized publication. Keep each action and its evidence distinct.
5. Preserve stable business identities separately from immutable historical versions. Do not overwrite a submitted result, approved result, publication, or configuration version used by historical results.
6. Keep authentication secrets and MFA factors in the authentication provider's security boundary; the conceptual application model stores only the identity reference and any required non-secret lifecycle metadata.

## Entity groups

### Platform and tenant foundation

| Entity/concept | Purpose and important attributes | Relationships and ownership | Sensitivity and authorization |
|---|---|---|---|
| **Platform identity** | Reference to an authenticated person/account; stable auth-provider subject, account status, and minimal profile fields | Platform identity is global. A person may have separate school memberships. | Personal data. Never use the identity reference alone as school authorization. Authentication credentials/factors remain with the auth provider. |
| **Platform role grant** | Separates Platform Super Admin authority from school roles; role, grantor, effective period, status | Platform-owned; refers to a platform identity, not a school membership. | Highly privileged. Restrict role changes and audit them. Platform role does not grant routine access to school records or imply RLS bypass. |
| **School tenant** | Stable globally unique tenant identifier, name/status, locale and configured timezone, institution profile classification if used, registration metadata | Root owner of school data. Identifier is not reused or ordinarily changed. | Tenant directory data; administrative changes restricted and audited. |
| **School membership** | Link between one platform identity and one school; active/invited/suspended/revoked status, activation and lifecycle metadata | Tenant-owned; same-school scoped. A person can have multiple memberships, each with its own role/permission grants. | Authorization root. Check current membership at request time for protected operations. |
| **School role/permission grant** | School-scoped roles and permission grants, including effective state and source | Child of one school membership and one tenant. | Privilege data. No self-elevation; sensitive changes audited and sessions revoked as required. |
| **Student account link** | Optional link from a school-owned student record to an authenticated school membership with the Student permission | Tenant-owned link; both student and membership must belong to the same school. A student record exists independently of this link. The recommended model allows at most one active student link per student; whether accounts may link to multiple learner records requires product validation. | Access is restricted to the linked learner and published visibility. Global account suspension blocks authentication; membership suspension or link removal blocks access without deleting the student record or academic history. |
| **School subscription and module entitlement** | Commercial plan, subscription state, module entitlement and enablement history | Tenant-owned commercial relationship; references platform catalog concepts where needed. | Commercially sensitive. Entitlement can gate availability but never substitutes for action authorization. |
| **School module configuration** | Settings for an enabled module (for example optional chatbot), with module-specific lifecycle | School-owned and associated with an entitlement. | May contain operational or content data. Disabled modules must not be a dependency of core workflows. |

Platform-wide product catalog, plan definitions, and platform security events are platform-owned. They are not school data. A platform operator accessing a school's records needs a separate, explicitly authorized, narrow, time-limited support authorization and audit trail.

### School profile, branding, and configurable academics

| Entity/concept | Purpose and important attributes | Relationships and ownership | Sensitivity and authorization |
|---|---|---|---|
| **School profile/configuration** | School name, contact/locale settings, configured timezone, optional institution-type/profile label | One tenant-owned configuration with history for consequential changes. | Administrative. Do not infer programmes or structures from institution type. |
| **School brand configuration** | Logo/brand asset reference, permitted colors, report identity and effective/version metadata | Tenant-owned; assets reference private storage metadata owned by that tenant. | Brand asset may be intended for public display only through an explicit published surface; it cannot authorize access to another school's object. |
| **Academic programme** | A school-defined programme such as Nursery, Primary, Secondary, Islamiyya, a combination, or another locally named programme | Tenant-owned; one school may configure several. Names/type labels are data/configuration, not hardcoded structural rules. | Academic configuration. Authorized school staff only. |
| **Academic session** | School-defined overarching academic cycle with its own stable identity, label and dates/status as configured by the school | Tenant-owned; a session may have zero or more configured periods. It is distinct from a term or other period. | Academic history; identifiers and dates referenced by submitted results remain historical context. |
| **Academic period** | School-defined term or other configurable period, with name/type/order/dates/status and optional parent period if the school uses nesting | Tenant-owned; belongs to a session in the recommended model. Number, type, nesting and dates are school-defined. | Do not assume three terms or a universal calendar. A period referenced by submitted results cannot be silently reassigned. |
| **Academic level** | Configurable level/stage within a programme with school-defined name and order | Tenant-owned; associated with one programme. | Academic configuration; no global class list. |
| **Class and arm/section** | Configured class/group and optional subdivisions with school-defined names and ordering | Tenant-owned. Use a programme/class context association where needed; a context may refer to an optional level. Arm belongs to one class. Whether classes are shared across programme contexts and how they are effective-dated remain open. | Student/roster data is sensitive; scope reads and writes by current membership and duties. |
| **Subject catalog item** | A school-defined subject/learning area with local naming and optional metadata | Tenant-owned; can be offered in different programme/class/period contexts through a separate offering relation. | Academic configuration. |
| **Subject/class offering** | A configured subject available to a programme, class/arm as applicable, and period | Tenant-owned; relates only to same-school academic structures. | Controls teacher/learner/result scope; relationship and effective dates need server/RLS checks. |
| **Assessment configuration version** | School-defined assessment components, maxima, ordering and component behavior needed by calculation | Tenant-owned; has component definitions; immutable after referenced by a submitted version. | High integrity. Preserve the exact version used for each result. |
| **Grading configuration version** | School-defined aggregation parameters, precision/rounding, grade bands/remarks and missing/absent/exempt calculation rules | Tenant-owned; has grade-band definitions and explicit configuration values; immutable after referenced by a submitted version. | High integrity. Do not presume programme-specific overrides or universal schemes. |
| **Assessment component / grade band** | Version-owned child definitions for component maxima/labels and grade interval/label/remarks respectively | Each belongs to exactly one same-school configuration version. | Values and interpretation are version-specific; no hardcoded global set. |
| **Report configuration/version** | School-selected report fields, layout and brand references | Tenant-owned, versioned when referenced by a generated/published report. | Can expose student outcomes; enforce authorization at generation and download. |

Institution profile, programme, and module entitlement are intentionally separate: a profile is descriptive, programmes define school academic offerings, and entitlements control commercial feature availability.

### People and academic participation

| Entity/concept | Purpose and important attributes | Relationships and ownership | Sensitivity and authorization |
|---|---|---|---|
| **Student** | Stable school-owned learner record with only necessary identity/profile fields and lifecycle status | Belongs to one school tenant in this initial model. A global cross-school student identity is not assumed. | Highly sensitive minor data. Access by active role, assignment, guardian relationship, or own-account link; audit sensitive reads/exports as required. |
| **School guardian profile** | School-scoped contact/relationship profile, with minimal contact data and optional reference to a platform identity | Tenant-owned; one profile belongs to one school. Its optional identity reference is not an access grant. The same platform identity may have separate school-specific profiles. | Sensitive family data. Do not use a global identity row as a cross-school relationship. |
| **Student-guardian relationship** | Explicit link between one school student and one school guardian profile, with relationship label if needed and verification/status/source/effective metadata | Tenant-owned association. One guardian profile can have explicit links to multiple learners; one learner can have explicit links to multiple guardians. Sibling relationships are separate links for each learner. | Authorization evidence. Verify this exact active relationship and school on each sensitive read/download; one learner's link never implies access to another. |
| **Enrolment/placement history** | Student participation in a programme, academic period, class/arm and status with effective dates and change reason | Tenant-owned; links a same-school student to same-school academic structure. New placements/history rows preserve prior academic context. | Sensitive academic history; do not overwrite progression, transfer, withdrawal, or re-entry history. |
| **Teaching assignment** | Active/effective teacher responsibility for one offering, class, or other validated school-defined scope | Tenant-owned; teacher must have active same-school membership with appropriate permission. | Controls student/result visibility and entry; assignment changes must not rewrite past authorship. |

A separate teacher profile is optional if teacher-specific attributes emerge; teacher status and authorization must still be grounded in the school membership and its permission/assignment relationships. Avoid a second identity source.

### Assessment, result, and governance

| Entity/concept | Purpose and important attributes | Relationships and ownership | Sensitivity and authorization |
|---|---|---|---|
| **Assessment plan** | Connects an academic offering/period to the exact assessment and grading configuration versions, completeness behavior, and lifecycle | Tenant-owned; same-school references to offering and configuration versions. | Sensitive academic setup; changes after submission create new versioned configuration/use rather than silent recalculation. |
| **Batch-assessment-plan reference** | Optional typed association from a batch context to each applicable assessment plan | Same-school association. Multiple plans are represented as an explicit collection only if a validated batch type can span them; the base model does not assume one plan per batch. | Supports configuration provenance without an unchecked polymorphic link. |
| **Result batch** | Stable root identity for a school-defined result submission unit; stable globally unique identifier, school owner, batch type if needed, captured academic context, and optional same-school correction link to a prior root with materiality classification/reason/authority metadata | Tenant-owned; owns ordered submission versions and references applicable same-school academic objects. The academic dimensions and grouping vary by school; no universal batch shape is imposed. | Sensitive results. Resolve tenant from root record; never accept a client-supplied school ID as proof. Batch root identity is distinct from each version and is not reused for a material context correction. |
| **Result-batch academic context** | One captured context for the batch root: school ownership plus applicable session, period, programme, `SchoolClass` (`class_id`), class/programme association, arm, subject/offering and assessment-plan references; a school-validated batch definition determines which optional dimensions are required | Same-school typed relations to the batch and each referenced academic entity. Draft context cannot be changed while an active delegation matches its existing or proposed context; the Principal must explicitly revoke each matching grant first. First submission freezes context for the root. | Used for result authorization, interpretation and delegation matching. Missing dimensions are not inferred; exact required dimensions remain school-specific. A tuple scope's programme/class association must be valid through `ClassProgrammeContext`. |
| **Result draft** | Mutable working set of result entries and editable pre-submission values, with creator/editor and optional correction source | Child of one stable batch. Drafts may be edited before submission. A returned submission can seed a new correction draft; prior submitted content is not reopened or edited. | Sensitive. Current draft edits may be replaced; authorship/provenance needed for conflict handling and eventual submission must be retained. |
| **Result submission version** | Immutable snapshot created when a draft is submitted; stable version ID/sequence, submitter membership, time, validation outcome, correction lineage and pinned configuration references | Child of one stable batch and created from one draft. Under-review, reviewed, approved and published describe workflow state/events for this same submitted snapshot; they are not mutable copies. | Highly sensitive and high integrity. Entry content and submitted context/configuration references are immutable after submission. |
| **Submission configuration reference** | Typed link from one submitted version to each exact assessment/grading configuration version used | Each reference links one submission version to one same-school config version; a submission can reference zero or more until validated entry grain is settled. | Preserves reproducibility and prevents substituting current configuration for historical configuration. |
| **Student result entry version** | Per-student/per-component input in one submission version; numeric score or explicit state (missing, absent, exempt, and other school-approved states), author/provenance | Same-school student/enrolment and assessment component references; belongs to exactly one submission version. Blank/no entry is distinct from numeric zero. | Highly sensitive. Preserve source values and state; validate against pinned scheme and enrollment context. |
| **Calculated result snapshot** | Derived outcome, component breakdown, grade/remark, calculation method/version and exact source/configuration references | Immutable outcome for a student within a submitted/approved version; built from that version's inputs. | High integrity and sensitive. Must be reproducible from retained inputs/configuration; not recomputed silently from current settings. |
| **Submission/review event** | Ordered event for submission, examination review, return, review completion, reason/comment and actor/time | Tenant-owned and tied to exact batch version; reviewer must be authorized Examination Officer. | Immutable audit/history; review completion is not approval. Restrict internal comments from parent/student portals. |
| **Approval delegation and scope clause** | Principal-created scoped grant to active staff membership; exact permission, one or more explicit clauses, validity/timezone, revocation/invalidation metadata | Tenant-owned; delegator and delegate memberships must belong to same school. Each clause is either an exact stable batch root ID or a complete `programme_id` + `class_id` (`SchoolClass`) + `academic_session_id` tuple. The programme/class pair must be valid through `ClassProgrammeContext`. | Privilege data. Incomplete or combined/inferred scopes never authorize; active account, membership, permission, time, revocation and self-approval checks required at approval. |
| **Approval event** | Immutable final approval decision, actual approving identity, capacity (Principal or delegated approver), exact version, time, and delegation reference when delegated | Tied to exact reviewed batch version and same-school membership; delegated capacity references the one matching delegation used. | High integrity. Teacher cannot approve their own submitted version. Preserve denied authorization events in security audit as specified. |
| **Publication event** | Publication of an exact approved snapshot/version, actor, time, audience/visibility and supersession/correction relationship; invalidation/withdrawal status where applicable | Tenant-owned; references exact approval and version. A corrected result uses a new root when submitted academic context was materially wrong. | Sensitive; publication is separate and permissioned. A materially incorrect published result is restricted from normal access while its historical snapshot and events are retained for authorized historical/audit use. |
| **Report artifact** | Generated PDF metadata, exact snapshot/report-config references, private object reference, checksum/status and retention metadata | Tenant-owned; references published/authorized outcome. Underlying object stored privately with tenant ownership mapping. | Sensitive minor records. Fresh authorization at each download; short-lived access and no sole reliance on long-lived signed URLs. |

### Audit, support, and storage concepts

| Entity/concept | Purpose and important attributes | Ownership and relationships | Sensitivity and authorization |
|---|---|---|---|
| **Audit/security event** | Append-only record of actor, capacity, tenant/platform scope, action, target/version, outcome, time, reason/correlation reference; minimize payload | Tenant events carry `school_id`; platform events are platform-owned. A platform event about authorized support access references the relevant support authorization. | Highly sensitive. Restricted read, protected from ordinary update/delete, and retained under a policy still to be defined. Avoid credentials, URLs/tokens, and unnecessary student content. |
| **Support-access authorization** | Explicit exceptional grant for a Platform Super Admin to access a narrowly defined school resource for a purpose, by an authorizer, during a time interval | Platform governance record references actor, authorizer, tenant/resource scope and time-bounded audit trail. It is not a school membership or routine role. | Highly privileged. Deny by default; the access itself and outcome are audited. Approval/notification operation remains open. |
| **Storage object metadata/ownership relation** | Private object key, tenant, owning record, type, size/checksum and lifecycle metadata | Every school object has an explicit same-school owning record relation. The object path is not the authorization source. | Apply private bucket/object controls and fresh report-download authorization; no public bucket for student/result/report data. |

## Result identity and version relationship

**Confirmed:** a result batch has a stable, globally unique school-owned root identifier that is not reused. It represents a school-defined collection of result entries in an academic context. A submitted version is an ordered immutable snapshot; it owns a frozen entry collection, exact configuration references, submission/review history, and version-specific approval/publication history. A correction with unchanged context keeps the batch root and creates a new draft and submission version.

**Approved conceptual rule (Product Owner, 4 December 2026):** batch context can be corrected while the batch remains an unsubmitted draft, except when an active delegation matches either the existing or proposed context. In that case, block the edit until the Principal explicitly revokes each matching grant. Audit the attempted edit and relevant revocations. First submission freezes context for that root. A material context error discovered after submission requires a new batch root linked to the preserved original root, with correction reason, classification, responsible authority and correction history recorded. Do not create a context-version path under the submitted root.

A context error is material when correction changes the academic identity or authorization meaning of the result batch. Examples include a wrong programme, class, session, period that changes result identity, subject, or another association that changes ownership or applicability. A minor descriptive correction that does not change academic identity does not automatically require a new root.

If an already published result has materially incorrect context, preserve its snapshot and approval/publication/audit history, record invalidation or withdrawal status, and restrict normal access. Retain it for authorized historical and audit purposes. Corrected results use the new root and normal review/approval before publication. Parent/student notification and exceptional historical access remain open decisions.

Delegation by batch ID matches only the stable root within the same school; submitted context is frozen, so the scope cannot drift across its versions. A draft context edit is blocked if any active delegation matches its old or proposed context; an authorized Principal must revoke each matching grant explicitly before the edit. A new batch root is not covered by a batch-ID grant for the prior root. Tuple delegation matches only a complete exact programme/`SchoolClass`/academic-session tuple captured in the context, with the programme/class pair validated through `ClassProgrammeContext`; it can cover matching batches across periods because the approved tuple names session rather than period. Every corrected submission version still needs current review and approval. Never match by a partial tuple or union selectors across grants.

## Conceptual relationship diagram

The diagram shows the conceptual relationships listed in `ENTITY_RELATIONSHIP_SPEC.md`. A relationship to a link entity represents a many-to-many association. Optional edges reflect configurable structures; exact required context dimensions remain subject to school validation. Mermaid crow's-foot notation is used: `||` exactly one, `o|` zero or one, and `o{` zero or many.

```mermaid
erDiagram
    PLATFORM_IDENTITY ||--o{ SCHOOL_MEMBERSHIP : holds
    SCHOOL ||--o{ SCHOOL_MEMBERSHIP : owns
    SCHOOL_MEMBERSHIP ||--o{ SCHOOL_ROLE_GRANT : receives
    PLATFORM_IDENTITY ||--o{ PLATFORM_ROLE_GRANT : receives
    SCHOOL ||--o{ SCHOOL_PROFILE_VERSION : configures
    SCHOOL ||--o{ SCHOOL_BRAND_VERSION : brands
    SCHOOL ||--o{ SCHOOL_ENTITLEMENT : entitles
    SCHOOL_ENTITLEMENT ||--o{ SCHOOL_MODULE_CONFIGURATION : configures
    SCHOOL ||--o{ PROGRAMME : configures
    PROGRAMME ||--o{ ACADEMIC_LEVEL : defines
    SCHOOL ||--o{ ACADEMIC_SESSION : defines
    ACADEMIC_SESSION ||--o{ ACADEMIC_PERIOD : contains
    ACADEMIC_PERIOD o|--o{ ACADEMIC_PERIOD : nests
    SCHOOL ||--o{ SCHOOL_CLASS : configures
    SCHOOL_CLASS ||--o{ CLASS_PROGRAMME_CONTEXT : contextualizes
    PROGRAMME ||--o{ CLASS_PROGRAMME_CONTEXT : applies_to
    ACADEMIC_LEVEL o|--o{ CLASS_PROGRAMME_CONTEXT : may_identify_level
    SCHOOL_CLASS ||--o{ CLASS_ARM : may_have
    SCHOOL ||--o{ SUBJECT : catalogs
    SUBJECT ||--o{ SUBJECT_OFFERING : offered_as
    CLASS_PROGRAMME_CONTEXT o|--o{ SUBJECT_OFFERING : scopes
    CLASS_ARM o|--o{ SUBJECT_OFFERING : scopes
    ACADEMIC_PERIOD o|--o{ SUBJECT_OFFERING : applies_in
    SCHOOL ||--o{ SCHOOL_STUDENT : owns
    SCHOOL_STUDENT ||--o{ ENROLMENT : has_history
    ACADEMIC_SESSION o|--o{ ENROLMENT : applies_to
    ACADEMIC_PERIOD o|--o{ ENROLMENT : applies_to
    CLASS_PROGRAMME_CONTEXT o|--o{ ENROLMENT : places
    CLASS_ARM o|--o{ ENROLMENT : subdivides
    PLATFORM_IDENTITY o|--o{ SCHOOL_GUARDIAN_PROFILE : may_identify
    SCHOOL ||--o{ SCHOOL_GUARDIAN_PROFILE : scopes
    SCHOOL_STUDENT ||--o{ STUDENT_GUARDIAN_LINK : has_links
    SCHOOL_GUARDIAN_PROFILE ||--o{ STUDENT_GUARDIAN_LINK : has_links
    SCHOOL_STUDENT ||--o{ STUDENT_ACCOUNT_LINK : may_link
    SCHOOL_MEMBERSHIP ||--o{ STUDENT_ACCOUNT_LINK : grants_access
    SCHOOL_MEMBERSHIP ||--o{ TEACHING_ASSIGNMENT : assigned
    SUBJECT_OFFERING ||--o{ TEACHING_ASSIGNMENT : covered_by
    SCHOOL ||--o{ ASSESSMENT_CONFIGURATION_VERSION : configures
    ASSESSMENT_CONFIGURATION_VERSION ||--o{ ASSESSMENT_COMPONENT : contains
    SCHOOL ||--o{ GRADING_CONFIGURATION_VERSION : configures
    GRADING_CONFIGURATION_VERSION ||--o{ GRADING_BAND : contains
    SCHOOL ||--o{ ASSESSMENT_PLAN : configures
    SUBJECT_OFFERING ||--o{ ASSESSMENT_PLAN : assessed_by
    ACADEMIC_PERIOD o|--o{ ASSESSMENT_PLAN : applies_in
    ASSESSMENT_CONFIGURATION_VERSION ||--o{ ASSESSMENT_PLAN : uses
    GRADING_CONFIGURATION_VERSION ||--o{ ASSESSMENT_PLAN : uses
    SCHOOL ||--o{ RESULT_BATCH : owns
    RESULT_BATCH o|--o{ RESULT_BATCH : corrected_by
    RESULT_BATCH ||--|| RESULT_BATCH_CONTEXT : captures
    ACADEMIC_SESSION o|--o{ RESULT_BATCH_CONTEXT : identifies
    ACADEMIC_PERIOD o|--o{ RESULT_BATCH_CONTEXT : identifies
    PROGRAMME o|--o{ RESULT_BATCH_CONTEXT : identifies
    CLASS_PROGRAMME_CONTEXT o|--o{ RESULT_BATCH_CONTEXT : identifies
    CLASS_ARM o|--o{ RESULT_BATCH_CONTEXT : identifies
    SUBJECT_OFFERING o|--o{ RESULT_BATCH_CONTEXT : identifies
    RESULT_BATCH_CONTEXT ||--o{ BATCH_ASSESSMENT_PLAN_REFERENCE : selects
    ASSESSMENT_PLAN ||--o{ BATCH_ASSESSMENT_PLAN_REFERENCE : selected_by
    RESULT_BATCH ||--o{ RESULT_DRAFT : has
    RESULT_SUBMISSION_VERSION o|--o{ RESULT_DRAFT : correction_source
    RESULT_DRAFT ||--o| RESULT_SUBMISSION_VERSION : may_submit_as
    RESULT_DRAFT ||--o{ DRAFT_RESULT_ENTRY : contains
    SCHOOL_STUDENT ||--o{ DRAFT_RESULT_ENTRY : receives
    ENROLMENT ||--o{ DRAFT_RESULT_ENTRY : contextualizes
    ASSESSMENT_COMPONENT ||--o{ DRAFT_RESULT_ENTRY : scored_as
    RESULT_SUBMISSION_VERSION ||--o{ RESULT_ENTRY_VERSION : freezes
    SCHOOL_STUDENT ||--o{ RESULT_ENTRY_VERSION : receives
    ENROLMENT ||--o{ RESULT_ENTRY_VERSION : contextualizes
    ASSESSMENT_COMPONENT ||--o{ RESULT_ENTRY_VERSION : scored_as
    RESULT_SUBMISSION_VERSION ||--o{ SUBMISSION_CONFIGURATION_REFERENCE : pins
    ASSESSMENT_CONFIGURATION_VERSION ||--o{ SUBMISSION_CONFIGURATION_REFERENCE : referenced_by
    GRADING_CONFIGURATION_VERSION ||--o{ SUBMISSION_CONFIGURATION_REFERENCE : referenced_by
    RESULT_SUBMISSION_VERSION ||--o{ REVIEW_EVENT : reviewed
    SCHOOL_MEMBERSHIP ||--o{ REVIEW_EVENT : acts
    SCHOOL_MEMBERSHIP ||--o{ APPROVAL_DELEGATION : delegator
    SCHOOL_MEMBERSHIP ||--o{ APPROVAL_DELEGATION : delegate
    APPROVAL_DELEGATION ||--|{ DELEGATION_SCOPE_CLAUSE : scopes
    RESULT_BATCH o|--o{ DELEGATION_SCOPE_CLAUSE : exact_batch_target
    PROGRAMME o|--o{ DELEGATION_SCOPE_CLAUSE : tuple_programme
    SCHOOL_CLASS o|--o{ DELEGATION_SCOPE_CLAUSE : tuple_class
    ACADEMIC_SESSION o|--o{ DELEGATION_SCOPE_CLAUSE : tuple_session
    RESULT_SUBMISSION_VERSION ||--o{ APPROVAL_EVENT : approved
    SCHOOL_MEMBERSHIP ||--o{ APPROVAL_EVENT : actual_actor
    APPROVAL_DELEGATION o|--o{ APPROVAL_EVENT : authorizes
    APPROVAL_EVENT ||--o{ PUBLICATION_EVENT : permits
    RESULT_SUBMISSION_VERSION ||--o{ RESULT_SNAPSHOT : produces
    RESULT_SUBMISSION_VERSION ||--o{ PUBLICATION_EVENT : publishes
    RESULT_SNAPSHOT ||--o{ PUBLICATION_EVENT : publishes
    PUBLICATION_EVENT o|--o{ PUBLICATION_EVENT : supersedes
    REPORT_TEMPLATE_VERSION ||--o{ REPORT_ARTIFACT : renders
    RESULT_SNAPSHOT ||--o{ REPORT_ARTIFACT : rendered_as
    SCHOOL ||--o{ REPORT_TEMPLATE_VERSION : configures
    SCHOOL_BRAND_VERSION o|--o{ STORAGE_OBJECT : uses_asset
    REPORT_TEMPLATE_VERSION o|--o{ STORAGE_OBJECT : uses_asset
    SCHOOL o|--o{ AUDIT_EVENT : scopes_school_events
    PLATFORM_IDENTITY o|--o{ AUDIT_EVENT : acts
    PLATFORM_IDENTITY ||--o{ SUPPORT_ACCESS_AUTHORIZATION : support_actor
    PLATFORM_IDENTITY ||--o{ SUPPORT_ACCESS_AUTHORIZATION : authorizer
    SCHOOL ||--o{ SUPPORT_ACCESS_AUTHORIZATION : scopes
    SCHOOL ||--o{ STORAGE_OBJECT : owns
    STORAGE_OBJECT ||--o| REPORT_ARTIFACT : stores
```

`RESULT_BATCH_CONTEXT` is one typed context record per batch root, with optional same-school context references whose required combination is defined by the validated batch type. It is not an unchecked polymorphic ID. `CLASS_PROGRAMME_CONTEXT` is an association, not a new universal class level: it relates `SCHOOL_CLASS` to a valid programme and optional level. Whether a school shares a class identity across programmes remains open. A batch may encompass multiple offerings only if a validated batch definition explicitly models that collection; this diagram does not impose one offering per batch.

Each `DELEGATION_SCOPE_CLAUSE` has exactly one selector form: one exact stable `RESULT_BATCH` root, or one complete tuple of `PROGRAMME`, `SCHOOL_CLASS` (`class_id`) and `ACADEMIC_SESSION`. Tuple programme/class must be linked by a valid same-school `CLASS_PROGRAMME_CONTEXT`. The ERD draws possible target relationships; the exactly-one selector form and complete-tuple rule must be enforced by the eventual logical design. Omitted dimensions are never wildcards.

## Result version states and lifecycle

These stages describe one batch and its submission versions; approved and published are not separate mutable copies of submitted scores.

| Stage | Conceptual representation | Mutation/history rule |
|---|---|---|
| Working draft | `ResultDraft` and mutable draft entries under a stable `ResultBatch` | Entries and context may be corrected before first submission. A context edit is blocked while an active delegation matches the old or proposed context; the Principal must revoke each matching grant explicitly. A draft is not reviewable, approvable, or publishable. |
| Submitted version | New immutable `ResultSubmissionVersion` snapshot from one draft | Freeze entries, captured context, submitter, time, validation outcome and exact configuration references. Later actions do not mutate this content. |
| Under Examination Officer review | Review event/state referring to that exact version | Officer may return with reason or record review complete. Neither action edits the submitted values. |
| Approved version | Approval event/state for that same immutable, review-complete version | Principal acts directly or an eligible delegated approver acts under one matching current grant. Record actual actor, capacity, and grant reference when delegated. |
| Published version | Publication event for the exact approved version and its snapshots | Authorized publisher controls visibility. Result content remains unchanged; report artifacts retain snapshot/template provenance. If material context error is found, restrict normal access and record invalidation/withdrawal while preserving history. |
| Returned/corrected version | New mutable draft sourced from the prior immutable submitted version | Resubmission creates the next version and repeats review and final approval. The prior submitted version is not reopened. |
| Corrected/superseding result | New submission version under the same batch if context is unchanged; new batch root if submitted context was materially wrong | Preserve prior versions, approvals, publication events and artifacts. Material context correction records classification, reason, responsible authority and correction history. For an incorrect published result, restrict normal access but retain the historical publication for authorized access. New publication does not rewrite historical records. |

## Data lifecycle and immutability

- Mutable setup drafts become versioned/effective configuration. Once a configuration is referenced by submitted results, preserve that version.
- Draft entries and draft context may be edited before first submission, except any active delegation matching the old or proposed context blocks a context edit until the Principal explicitly revokes it. Submission freezes the entry set, context, submitter and configuration provenance for that version/root.
- Review/return, approval and publication are events or state projections against the exact immutable submission version. Return creates a new draft sourced from the returned version; submission of that draft creates the next version. Approval and publication do not copy or mutate submitted entries. Corrections repeat the required workflow; prior versions and publications remain attributable.
- If the submitted root's academic context is materially wrong, create a new batch root linked to the retained prior root rather than changing submitted context. Materiality means a change to academic identity or authorization meaning; record classification, reason, responsible authority and correction history. This is approved by the Product Owner on 4 December 2026.
- If a published result has materially incorrect context, preserve the snapshot and approval/publication/audit records, record invalidation or withdrawal status, and restrict normal access. Keep it available only for authorized historical and audit purposes; notification and exceptional-access rules remain open.
- Storage artifacts may have retention/purge lifecycle separate from academic event history; exact legal and contractual requirements are unresolved. Purging an artifact must not silently rewrite approval or publication history.
- Audit/security events are append-oriented. Tamper evidence, retention, and deletion exceptions need a policy before implementation.

## Audit coverage by entity group

This table distinguishes confirmed audit needs from the recommended event granularity. It does not require an audit row for every read or keystroke unless the listed policy or a later privacy decision requires it.

| Entity group | Audit expectation |
|---|---|
| Platform role grants and support-access authorizations | Record grant, change, revocation/expiry, authorizer, actor, purpose/scope, and every exceptional access attempt/outcome. Sensitive platform actions are mandatory audit subjects. |
| School profile, tenant lifecycle, subscription and module entitlements | Record registration/status, ownership/security-sensitive settings, subscription/entitlement changes, and module enable/disable changes. |
| School memberships, roles and permissions | Record invitation, activation, suspension/revocation, role/permission grant or removal, and actor/time; apply session revocation rules where required. |
| Academic structures, branding, report configuration, assessment/grading configuration | Record create/change/activation/retirement and effective/version transitions, especially when configuration is referenced by results. Preserve prior versions rather than overwriting used configuration. |
| Student, guardian relationship, enrolment and teaching assignment | Record identity/status, relationship verification/revocation, placement/history, and assignment changes with actor/time/reason where applicable. Sensitive read/export auditing is required by applicable security policy; exact coverage/retention remains to be set. |
| Draft assessment entries | Capture authorship and version/provenance needed for conflict resolution and submission. Whether to audit every draft edit or only significant events is unresolved; submission freezes exact values and their author/time/configuration provenance. |
| Result batch and submission versions | Record batch creation/context, submission, return/correction, and each workflow transition against the exact version. Submitted entry collections and version lineage remain immutable. |
| Review, approval, delegation and publication | Record every review decision, approval (including direct/delegated capacity and exact actor/version), delegation creation/scope/date change/revocation/expiry/invalidation, denied approval attempt, and publication/correction event. Approval/state transition and its audit record must be atomic per existing security requirements. |
| Result snapshots and report artifacts/storage objects | Record generation, replacement/supersession, deletion/purge where allowed, and sensitive report access/download outcomes. Do not log report content, secrets, or signed URL tokens. |
| Audit/security events | Append with actor, tenant/platform scope, action, target/version, outcome, time and correlation/reason as applicable. Restrict reads/exports; ordinary application roles cannot update/delete prior events. Retention and tamper-evidence rules remain unresolved. |

The underlying actor, target, tenant, and version references for an audit event must themselves satisfy ownership constraints. Audit a denied cross-tenant or privileged access attempt without revealing the foreign record's existence or copying unnecessary student details into the event payload.

## Known limitations and open dependencies

This model deliberately does not settle global student identity, duplicate resolution, required result-batch dimensions, period hierarchy, grading applicability scope, school-specific approval/rejection states, publication audiences, retention, or support-access operations. Track those in [DATABASE_OPEN_QUESTIONS.md](DATABASE_OPEN_QUESTIONS.md). The detailed owning-side and relationship constraints are in [DATA_OWNERSHIP_AND_RELATIONSHIPS.md](DATA_OWNERSHIP_AND_RELATIONSHIPS.md).
