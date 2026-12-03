# Conceptual Data Model

**Status:** Milestone C conceptual design. This document describes domain concepts and integrity expectations; it is not a physical schema, SQL specification, or claim of implementation.

## Decision labels

- **Confirmed requirement:** Approved product, academic, or security decision already present in project documentation.
- **Design recommendation:** A conceptual modeling choice proposed here to satisfy those requirements; review it before physical design.
- **Unresolved:** A policy or school-practice question that requires product or school validation.

Use this document with [ENTITY_RELATIONSHIP_SPEC.md](ENTITY_RELATIONSHIP_SPEC.md), [DATA_OWNERSHIP_AND_RELATIONSHIPS.md](DATA_OWNERSHIP_AND_RELATIONSHIPS.md), [DATABASE_DESIGN_DECISIONS.md](DATABASE_DESIGN_DECISIONS.md), and [DATABASE_OPEN_QUESTIONS.md](DATABASE_OPEN_QUESTIONS.md). Existing [DATABASE_SCHEMA.md](DATABASE_SCHEMA.md) remains the concise domain inventory; this set expands it.

## Modeling principles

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
| **School subscription and module entitlement** | Commercial plan, subscription state, module entitlement and enablement history | Tenant-owned commercial relationship; references platform catalog concepts where needed. | Commercially sensitive. Entitlement can gate availability but never substitutes for action authorization. |
| **School module configuration** | Settings for an enabled module (for example optional chatbot), with module-specific lifecycle | School-owned and associated with an entitlement. | May contain operational or content data. Disabled modules must not be a dependency of core workflows. |

Platform-wide product catalog, plan definitions, and platform security events are platform-owned. They are not school data. A platform operator accessing a school's records needs a separate, explicitly authorized, narrow, time-limited support authorization and audit trail.

### School profile, branding, and configurable academics

| Entity/concept | Purpose and important attributes | Relationships and ownership | Sensitivity and authorization |
|---|---|---|---|
| **School profile/configuration** | School name, contact/locale settings, configured timezone, optional institution-type/profile label | One tenant-owned configuration with history for consequential changes. | Administrative. Do not infer programmes or structures from institution type. |
| **School brand configuration** | Logo/brand asset reference, permitted colors, report identity and effective/version metadata | Tenant-owned; assets reference private storage metadata owned by that tenant. | Brand asset may be intended for public display only through an explicit published surface; it cannot authorize access to another school's object. |
| **Academic programme** | A school-defined programme such as Nursery, Primary, Secondary, Islamiyya, a combination, or another locally named programme | Tenant-owned; one school may configure several. Names/type labels are data/configuration, not hardcoded structural rules. | Academic configuration. Authorized school staff only. |
| **Academic calendar/session and period** | School-defined academic year/session and sub-periods such as terms, dates, order, names, status | Tenant-owned; a session may contain zero or more configured periods. Exact hierarchy is not fixed. | Academic history; edits after use must preserve referenced historical context. |
| **Academic level** | Configurable level/stage within a programme with school-defined name and order | Tenant-owned; associated with one programme. | Academic configuration; no global class list. |
| **Class and arm/section** | Configured class/group and optional subdivisions with school-defined names and ordering | Tenant-owned; class associated with programme/level; arm belongs to a class. Effective-period modeling remains a design question. | Student/roster data is sensitive; scope reads and writes by current membership and duties. |
| **Subject catalog item** | A school-defined subject/learning area with local naming and optional metadata | Tenant-owned; can be offered in different programme/class/period contexts through a separate offering relation. | Academic configuration. |
| **Subject/class offering** | A configured subject available to a programme, class/arm as applicable, and period | Tenant-owned; relates only to same-school academic structures. | Controls teacher/learner/result scope; relationship and effective dates need server/RLS checks. |
| **Assessment/grading configuration and version** | School-defined components and maxima, aggregation parameters, precision/rounding, grade bands/remarks and explicit missing/absent/exempt rules | Tenant-owned; immutable version after use in a submitted result; applicable to an assessment plan/result context as school policy allows. | High integrity. Do not presume programme-specific override or universal scheme. Preserve the exact version used for each result. |
| **Report configuration/version** | School-selected report fields, layout and brand references | Tenant-owned, versioned when referenced by a generated/published report. | Can expose student outcomes; enforce authorization at generation and download. |

Institution profile, programme, and module entitlement are intentionally separate: a profile is descriptive, programmes define school academic offerings, and entitlements control commercial feature availability.

### People and academic participation

| Entity/concept | Purpose and important attributes | Relationships and ownership | Sensitivity and authorization |
|---|---|---|---|
| **Student** | Stable school-owned learner record with only necessary identity/profile fields and lifecycle status | Belongs to one school tenant in this initial model. A global cross-school student identity is not assumed. | Highly sensitive minor data. Access by active role, assignment, guardian relationship, or own-account link; audit sensitive reads/exports as required. |
| **Guardian contact/identity reference** | Contact/identity information needed to establish a guardian relationship; may refer to an authenticated platform identity when available | A school-scoped guardian record or tenant-scoped identity link is recommended; do not imply one person has cross-school access. | Sensitive family data; relationship verification and sharing across schools remain open. |
| **Student-guardian relationship** | Explicit link between a student and guardian, relationship label if needed, verification/source/status/effective dates | Tenant-owned link joining records in the same school. A guardian can link to multiple students only through explicit links. | Authorization evidence. Verify current link and permitted visibility on each sensitive read/download. |
| **Enrolment/placement history** | Student participation in a programme, academic period, class/arm and status with effective dates and change reason | Tenant-owned; links a same-school student to same-school academic structure. New placements/history rows preserve prior academic context. | Sensitive academic history; do not overwrite progression, transfer, withdrawal, or re-entry history. |
| **Teaching assignment** | Active/effective teacher responsibility for one offering, class, or other validated school-defined scope | Tenant-owned; teacher must have active same-school membership with appropriate permission. | Controls student/result visibility and entry; assignment changes must not rewrite past authorship. |

A separate teacher profile is optional if teacher-specific attributes emerge; teacher status and authorization must still be grounded in the school membership and its permission/assignment relationships. Avoid a second identity source.

### Assessment, result, and governance

| Entity/concept | Purpose and important attributes | Relationships and ownership | Sensitivity and authorization |
|---|---|---|---|
| **Assessment plan** | Connects an academic offering/period to the exact assessment and grading configuration versions, completeness behavior, and lifecycle | Tenant-owned; same-school references to offering and configuration versions. | Sensitive academic setup; changes after submission create new versioned configuration/use rather than silent recalculation. |
| **Result batch** | Stable root identity for a school-defined result submission unit; stable globally unique identifier, school owner, batch type if needed, captured academic context | Tenant-owned; owns ordered submission versions and references applicable same-school academic objects. The academic dimensions and grouping vary by school; no universal batch shape is imposed. | Sensitive results. Resolve tenant from root record; never accept a client-supplied school ID as proof. Batch root identity is distinct from each version. |
| **Result-batch academic context** | Typed associations to session/period, programme, class, subject/offering and other validated dimensions where applicable; identifies which dimensions this school's batch type requires | Same-school relations to the batch and each referenced academic entity. Immutable for a batch/version once submitted; materially changed context requires a new root or explicitly reviewed context version. | Used for result authorization and delegation match. Missing dimensions are not inferred; exact required dimensions need school validation. |
| **Result submission/version** | Immutable submitted collection with version number, submitter membership, time, validation outcome, lineage/correction reason, and pinned configuration references | Child of one stable batch. One batch can have ordered draft/submitted correction versions. The exact entry collection and submitter are version-specific. | Highly sensitive and high integrity. Only authorized server-controlled state transitions; no in-place edits after submit. |
| **Student result entry version** | Per-student/per-component input in one submission version; numeric score or explicit state (missing, absent, exempt, and other school-approved states), author/provenance | Same-school student/enrolment and assessment component references; belongs to exactly one submission version. Blank/no entry is distinct from numeric zero. | Highly sensitive. Preserve source values and state; validate against pinned scheme and enrollment context. |
| **Calculated result snapshot** | Derived outcome, component breakdown, grade/remark, calculation method/version and exact source/configuration references | Immutable outcome for a student within a submitted/approved version; built from that version's inputs. | High integrity and sensitive. Must be reproducible from retained inputs/configuration; not recomputed silently from current settings. |
| **Submission/review event** | Ordered event for submission, examination review, return, review completion, reason/comment and actor/time | Tenant-owned and tied to exact batch version; reviewer must be authorized Examination Officer. | Immutable audit/history; review completion is not approval. Restrict internal comments from parent/student portals. |
| **Approval delegation and scope clause** | Principal-created scoped grant to active staff membership; exact permission, one or more explicit clauses, validity/timezone, revocation/invalidation metadata | Tenant-owned; delegator and delegate memberships must belong to same school. Each clause is either exact stable batch ID or complete programme + class + academic-session tuple. | Privilege data. Incomplete or combined/inferred scopes never authorize; active account, membership, permission, time, revocation and self-approval checks required at approval. |
| **Approval event** | Immutable final approval decision, actual approving identity, capacity (Principal or delegated approver), exact version, time, and delegation reference when delegated | Tied to exact reviewed batch version and same-school membership; delegated capacity references the one matching delegation used. | High integrity. Teacher cannot approve their own submitted version. Preserve denied authorization events in security audit as specified. |
| **Publication event** | Publication of an exact approved snapshot/version, actor, time, audience/visibility and supersession/correction relationship | Tenant-owned; references exact approval and version. Later correction creates another event and retains prior published history. | Sensitive; publication is a separate permissioned action and must not change historic content. |
| **Report artifact** | Generated PDF metadata, exact snapshot/report-config references, private object reference, checksum/status and retention metadata | Tenant-owned; references published/authorized outcome. Underlying object stored privately with tenant ownership mapping. | Sensitive minor records. Fresh authorization at each download; short-lived access and no sole reliance on long-lived signed URLs. |

### Audit, support, and storage concepts

| Entity/concept | Purpose and important attributes | Ownership and relationships | Sensitivity and authorization |
|---|---|---|---|
| **Audit/security event** | Append-only record of actor, capacity, tenant/platform scope, action, target/version, outcome, time, reason/correlation reference; minimize payload | Tenant events carry `school_id`; platform events are platform-owned. A platform event about authorized support access references the relevant support authorization. | Highly sensitive. Restricted read, protected from ordinary update/delete, and retained under a policy still to be defined. Avoid credentials, URLs/tokens, and unnecessary student content. |
| **Support-access authorization** | Explicit exceptional grant for a Platform Super Admin to access a narrowly defined school resource for a purpose, by an authorizer, during a time interval | Platform governance record references actor, authorizer, tenant/resource scope and time-bounded audit trail. It is not a school membership or routine role. | Highly privileged. Deny by default; the access itself and outcome are audited. Approval/notification operation remains open. |
| **Storage object metadata/ownership relation** | Private object key, tenant, owning record, type, size/checksum and lifecycle metadata | Every school object has an explicit same-school owning record relation. The object path is not the authorization source. | Apply private bucket/object controls and fresh report-download authorization; no public bucket for student/result/report data. |

## Result identity and version relationship

**Confirmed:** a result batch has a stable, globally unique school-owned root identifier that is not reused. It represents a school-defined collection of result entries in an academic context. Its `submission/version` records are ordered immutable snapshots; each snapshot owns a frozen entry collection, exact configuration references, submission/review history, and version-specific approval/publication history. A correction with unchanged context keeps the batch root and creates a new submission version. A materially different academic context requires a new root identity or a separately approved, explicit context-version model; it must not silently repurpose the existing root.

Delegation by batch ID matches only the batch root within the same school, and every corrected version still needs current review and approval. Tuple delegation matches only a complete exact programme/class/session tuple captured in the batch context. Never match by a partial tuple or union selectors across grants.

## Conceptual relationship diagram

The diagram highlights principal relationships, not every attribute or possible cardinality. `1`, `0..*`, and `1..*` are conceptual cardinalities; school practice may refine optional academic context.

```mermaid
erDiagram
    PLATFORM_IDENTITY ||--o{ SCHOOL_MEMBERSHIP : holds
    SCHOOL ||--o{ SCHOOL_MEMBERSHIP : owns
    SCHOOL_MEMBERSHIP ||--o{ SCHOOL_ROLE_GRANT : receives
    SCHOOL ||--o{ PROGRAMME : configures
    PROGRAMME ||--o{ ACADEMIC_LEVEL : defines
    SCHOOL ||--o{ ACADEMIC_PERIOD : defines
    ACADEMIC_LEVEL ||--o{ SCHOOL_CLASS : organizes
    SCHOOL_CLASS ||--o{ CLASS_ARM : may_have
    SCHOOL ||--o{ SUBJECT : catalogs
    SUBJECT ||--o{ SUBJECT_OFFERING : offered_as
    SCHOOL_CLASS ||--o{ SUBJECT_OFFERING : schedules
    ACADEMIC_PERIOD ||--o{ SUBJECT_OFFERING : applies_in
    SCHOOL ||--o{ STUDENT : owns
    STUDENT ||--o{ ENROLMENT : has_history
    SCHOOL_CLASS ||--o{ ENROLMENT : places
    SCHOOL_MEMBERSHIP ||--o{ TEACHING_ASSIGNMENT : assigned
    SUBJECT_OFFERING ||--o{ TEACHING_ASSIGNMENT : covered_by
    STUDENT ||--o{ STUDENT_GUARDIAN_LINK : linked
    GUARDIAN_IDENTITY ||--o{ STUDENT_GUARDIAN_LINK : linked
    SCHOOL ||--o{ ASSESSMENT_PLAN : configures
    SUBJECT_OFFERING ||--o{ ASSESSMENT_PLAN : assessed_by
    SCHOOL ||--o{ RESULT_BATCH : owns
    RESULT_BATCH ||--|{ RESULT_SUBMISSION_VERSION : versions
    RESULT_SUBMISSION_VERSION ||--|{ RESULT_ENTRY_VERSION : freezes
    STUDENT ||--o{ RESULT_ENTRY_VERSION : receives
    RESULT_SUBMISSION_VERSION ||--o{ REVIEW_EVENT : reviewed
    SCHOOL_MEMBERSHIP ||--o{ REVIEW_EVENT : acts
    SCHOOL_MEMBERSHIP ||--o{ APPROVAL_DELEGATION : delegator
    SCHOOL_MEMBERSHIP ||--o{ APPROVAL_DELEGATION : delegate
    APPROVAL_DELEGATION ||--|{ DELEGATION_SCOPE_CLAUSE : scopes
    RESULT_SUBMISSION_VERSION ||--o{ APPROVAL_EVENT : approved
    SCHOOL_MEMBERSHIP ||--o{ APPROVAL_EVENT : actual_actor
    APPROVAL_DELEGATION o|--o{ APPROVAL_EVENT : authorizes
    APPROVAL_EVENT ||--o{ PUBLICATION_EVENT : permits
    RESULT_SUBMISSION_VERSION ||--o{ RESULT_SNAPSHOT : produces
    RESULT_SNAPSHOT ||--o{ REPORT_ARTIFACT : rendered_as
    SCHOOL ||--o{ AUDIT_EVENT : scopes
```

An assessment plan may be related to a batch through that batch's captured context where the school defines such a relationship; the diagram does not impose one offering per batch. `RESULT_BATCH` academic context may have optional typed associations and a school-validated batch type. Avoid implementing it as an unchecked polymorphic reference.

## Data lifecycle and immutability

- Mutable setup drafts become versioned/effective configuration. Once a configuration is referenced by submitted results, preserve that version.
- Draft result entries may be edited only within authorized pre-submission scope. Submission freezes the set and its provenance.
- Review, approval, and publication are separate events against exact versions. Correction creates a new version and replays the required workflow; prior versions and publications remain attributable.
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
