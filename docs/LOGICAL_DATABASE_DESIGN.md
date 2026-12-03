# Logical Database Design Foundation

**Status:** Milestone D proposal for independent review. This is logical documentation, not a frozen schema or implementation. No SQL, migration, database object, or security control is created or claimed here.

## Authority and notation

Approved product requirements and [PRE_MILESTONE_D_DECISION_RECORD.md](PRE_MILESTONE_D_DECISION_RECORD.md) control where this proposal differs from a design recommendation. The record's 4 December 2026 Decisions A–C are incorporated. Table names, key shapes, data types, indexing and transaction recommendations below remain reviewable. Unresolved school practices are not defaults.

- **Approved** means a confirmed product/security requirement.
- **Proposed** means a relational design suggestion for review.
- **Open** means a decision or validation input is still required.
- PostgreSQL types are proposed. `uuid` is used for surrogate identifiers; identity values reference Supabase Auth only where explicitly noted. Application passwords, MFA secrets and recovery tokens do not belong in these tables.

## Relational organization

The proposal uses one shared PostgreSQL database for the initial release and `schools.id` as the stable tenant identifier. Each school-owned relation has a required `school_id` for clear ownership and RLS evaluation, including join, event, version, delegation, report and storage metadata relations. Relationships between tenant rows must enforce matching `school_id` using composite keys or an equivalent database-enforced design. A client-supplied school ID is never authorization.

Logical domains:

1. Platform identity and administration.
2. School profile, branding and paid-module entitlement.
3. Membership, role and permission authorization.
4. Configurable academic structures and participation.
5. Student, guardian and account links.
6. Assessment and grading configuration versions.
7. Result roots, drafts, submissions, reviews, approvals and publications.
8. Auditing, report artifacts and private file metadata.

The catalogue defines 55 proposed relations. Boundaries represent distinct ownership, many-to-many associations, immutable versions or independently audited lifecycle events. Related concepts are not split solely because they appear under separate product headings. No campus relation is proposed for release one.

## Proposed logical ERD

This ERD shows major ownership and lifecycle relationships; the table catalogue is authoritative for the complete proposed relation set. Optionality reflects the proposal, and some cardinalities remain open pending school validation.

```mermaid
erDiagram
  SCHOOLS ||--o{ SCHOOL_MEMBERSHIPS : owns
  PLATFORM_IDENTITIES ||--o{ SCHOOL_MEMBERSHIPS : joins
  SCHOOL_MEMBERSHIPS ||--o{ MEMBERSHIP_ROLE_ASSIGNMENTS : receives
  SCHOOL_ROLES ||--o{ MEMBERSHIP_ROLE_ASSIGNMENTS : assigned
  SCHOOL_ROLES ||--o{ SCHOOL_ROLE_PERMISSIONS : grants
  PERMISSION_DEFINITIONS ||--o{ SCHOOL_ROLE_PERMISSIONS : defines
  SCHOOLS ||--o{ PROGRAMMES : configures
  SCHOOLS ||--o{ ACADEMIC_SESSIONS : configures
  ACADEMIC_SESSIONS ||--o{ ACADEMIC_PERIODS : contains
  PROGRAMMES ||--o{ ACADEMIC_LEVELS : defines
  SCHOOLS ||--o{ SCHOOL_CLASSES : configures
  PROGRAMMES ||--o{ CLASS_PROGRAMME_CONTEXTS : associates
  SCHOOL_CLASSES ||--o{ CLASS_PROGRAMME_CONTEXTS : associates
  CLASS_PROGRAMME_CONTEXTS ||--o{ CLASS_ARMS : contains
  SCHOOLS ||--o{ SUBJECTS : configures
  CLASS_PROGRAMME_CONTEXTS ||--o{ SUBJECT_OFFERINGS : offers
  SUBJECTS ||--o{ SUBJECT_OFFERINGS : offered_as
  SCHOOL_MEMBERSHIPS ||--o{ TEACHING_ASSIGNMENTS : assigned
  SUBJECT_OFFERINGS ||--o{ TEACHING_ASSIGNMENTS : staffed
  SCHOOLS ||--o{ STUDENTS : owns
  STUDENTS ||--o{ ENROLMENTS : history
  SCHOOL_MEMBERSHIPS ||--o{ STUDENT_ACCOUNT_LINKS : linked
  STUDENTS ||--o{ STUDENT_ACCOUNT_LINKS : linked
  STUDENTS ||--o{ STUDENT_GUARDIAN_LINKS : related
  SCHOOL_GUARDIAN_PROFILES ||--o{ STUDENT_GUARDIAN_LINKS : related
  SCHOOLS ||--o{ ASSESSMENT_CONFIGURATION_VERSIONS : configures
  ASSESSMENT_CONFIGURATION_VERSIONS ||--o{ ASSESSMENT_COMPONENTS : contains
  SCHOOLS ||--o{ GRADING_CONFIGURATION_VERSIONS : configures
  GRADING_CONFIGURATION_VERSIONS ||--o{ GRADE_BANDS : contains
  SUBJECT_OFFERINGS ||--o{ ASSESSMENT_PLANS : assesses
  ASSESSMENT_PLANS ||--o{ RESULT_BATCH_ASSESSMENT_PLANS : referenced
  RESULT_BATCHES ||--|| RESULT_BATCH_CONTEXTS : context
  RESULT_BATCHES ||--o{ RESULT_DRAFTS : drafts
  RESULT_DRAFTS ||--o| RESULT_SUBMISSION_VERSIONS : submitted_as
  RESULT_SUBMISSION_VERSIONS ||--o{ SUBMISSION_RESULT_ENTRIES : contains
  RESULT_SUBMISSION_VERSIONS ||--o{ RESULT_REVIEW_EVENTS : reviewed
  RESULT_SUBMISSION_VERSIONS ||--o{ RESULT_APPROVAL_EVENTS : approved
  RESULT_SUBMISSION_VERSIONS ||--o{ RESULT_PUBLICATIONS : published
  RESULT_APPROVAL_DELEGATIONS ||--|{ DELEGATION_SCOPE_CLAUSES : defines
  RESULT_BATCHES ||--o{ DELEGATION_SCOPE_CLAUSES : exact_target
  PROGRAMMES ||--o{ DELEGATION_SCOPE_CLAUSES : tuple_target
  SCHOOL_CLASSES ||--o{ DELEGATION_SCOPE_CLAUSES : tuple_target
  ACADEMIC_SESSIONS ||--o{ DELEGATION_SCOPE_CLAUSES : tuple_target
  RESULT_APPROVAL_DELEGATIONS ||--o{ RESULT_APPROVAL_EVENTS : authorizes
  RESULT_SUBMISSION_VERSIONS ||--o{ RESULT_SNAPSHOTS : calculates
  RESULT_SNAPSHOTS ||--o{ REPORT_ARTIFACTS : rendered
  STORAGE_OBJECTS ||--o{ REPORT_ARTIFACTS : stores
  SCHOOLS ||--o{ AUDIT_EVENTS : scopes
```

`RESULT_BATCHES` does not have a universal dimension set. `RESULT_BATCH_CONTEXTS` is proposed as one context record per stable root, with nullable typed associations where a validated school batch type does not require them. Batch grouping and mandatory dimensions remain open. A batch spanning multiple values of a dimension requires explicit association relations when validated; it must not be represented by overloaded text or inferred scope.

## Key design decisions

### Tenant ownership and integrity

**Approved:** shared database, stable unique school tenant identifiers, RLS, server authorization, storage isolation, same-school relationship constraints and automated cross-tenant security tests are required. Future physical per-school databases remain an enterprise option, not the initial design.

**Proposed:** every school-owned table stores non-null `school_id` and has both `id` and `(school_id,id)` candidate keys. Tenant-to-tenant foreign keys include `school_id`, e.g. `(school_id, student_id)` to `(school_id,id)`. This allows the database to reject cross-school references independently of application filtering. `school_id` is immutable for ordinary operations. The precise key form must be reviewed against Supabase/PostgreSQL behavior before implementation.

Identity is separate from authorization: `platform_identities.auth_user_id` references the Auth provider subject. Memberships, role assignments, active permissions and resource relationships authorize school actions. Auth user metadata and a selected school do not authorize access.

### Configurable academic structure

Programmes, sessions, periods, levels, `SchoolClass`, class arms, subjects, offerings, enrolments and assignments are school-owned records. Names, count and applicability are data, not hardcoded constants. `ClassProgrammeContext` represents the configured association of programme and class (and optional level). Its exact relational key/FK pattern remains open: Decision C requires the association to be valid but expressly did not approve a physical constraint shape.

An enrolment is a historical placement, not a mutable pointer to the learner's current class. Subject offering and teaching assignment establish school-defined academic and staff scope. Period hierarchy, concurrent enrolments, effective dating and cross-session class identity need school validation.

### Assessment and grading provenance

Assessment and grading configuration versions have immutable child components/bands after use. Assessment plans select exact versions for a school-defined applicability scope. A submitted version references the exact plans/configuration versions used. Schools decide whether a scheme varies by programme, level, subject or period; no programme-specific grading override is mandatory.

Result inputs preserve numeric score and explicit statuses separately: blank/no entry, missing, absent, exempt and numeric zero are distinct. The schema must not turn missing into zero. Raw entries, deterministic calculation output, precision/rounding settings and exact configuration versions remain reproducible. The exact policy enum for school-specific extra statuses remains open.

### Result identity, versions and corrections

`result_batches` is the stable school-owned root; its UUID is not a version ID. It has academic identity through typed references in `result_batch_contexts`, a collection of result entries across submitted versions and chronological workflow events. Applicable programme, class and subject relationships are optional unless the validated batch type requires them. Root correction linkage is to another root in the same school.

Drafts are mutable; a submission creates an immutable `result_submission_versions` row and frozen entry set. Version numbering is unique within a root. Review, approval and publication each identify the exact immutable version. Configuration references and calculation snapshots attach to that version. Return/correction creates a new draft and next submission version; it does not edit old input or inherit approval.

Under the approved Decision B, a material academic-context error found after submission requires a new stable root linked to the original. Material means changing academic identity or authorization meaning. The original root, versions, approvals, publication snapshots and audit trail remain. The new root records reason, materiality, authorized actor and correction lineage, then passes new teacher submission, Examination Officer review and final Principal approval (or eligible delegate); no approval carries over. A minor descriptive correction that leaves academic identity unchanged does not automatically create a new root.

If a materially incorrect result was published, preserve its historical snapshot, record invalidation/withdrawal, restrict normal access and retain authorized historical/audit access. Corrected results are published only after the new approval cycle. Family notification and exceptional historical-access policy remain open.

### Delegated approval relational semantics

`result_approval_delegations` records one explicit Principal grant to a selected same-school staff membership, required permission, timezone captured at grant, local start/expiry dates and resolved UTC boundaries, creator and revocation/invalidation metadata. Delegate membership/account and permission must be active when approval is attempted. Loss of Principal authority/account invalidates outstanding grants terminally; prior approvals remain.

Each `delegation_scope_clauses` row is exactly one of:

1. Exact stable `result_batch_id`, tied to that root; or
2. Complete `programme_id + class_id + academic_session_id`, where `class_id` references `SchoolClass` and the programme/class pairing must be established by `ClassProgrammeContext`.

Omitted values are not wildcards. Separate grants are evaluated independently and never combined. If multiple grants separately match, record the one used. Exact-batch scope does not transfer to a corrected new root; a tuple scope is reevaluated against all dimensions of that root and current grant state. Draft context change is blocked if a matching active grant matches old or proposed context until the Principal explicitly revokes each grant. Revocation is not automatic. Attempt and revocation events are audited.

An approval event records actual actor identity and membership, exact submission version, capacity (`principal` or `delegated_approver`), selected grant if delegated, time and authorization outcome. Teacher self-approval is forbidden even via delegation. Serialize approval with revocation and Principal authority invalidation: first committed operation determines whether the grant is valid; approval, state transition and audit record commit together. Direct Principal approval has no delegation reference. Delegation adds no workflow stage.

### RLS, server authorization and storage

RLS is a database row-access boundary; PostgreSQL constraints enforce ownership/reference integrity; server-side authorization validates current account, membership, permission, resource relation, workflow and business invariants. These controls are complementary. RLS alone does not grant privileges or safely implement workflows. Platform Super Admin privileges remain separate from school access; exceptional support access requires explicit narrow, time-limited authorization and audit. Sensitive report access is freshly authorized at download time; long-lived signed URLs cannot be the only control. MFA/session/recovery requirements remain target policy, not implementation evidence.

## Integrity patterns proposed for review

- Root table `UNIQUE(id)` and `UNIQUE(school_id,id)`; school-owned references use same-school composite keys where feasible.
- Membership unique by `(school_id, platform_identity_id)` for the current membership representation; lifecycle history is captured through audit/events. Whether reinstatement should create a separate membership identity is open.
- `class_programme_contexts` should identify a unique same-school programme/class association, with optional level under validated policy. Candidate FK enforcement is not selected.
- Scope clause uses an exclusive-or check: exact batch reference present and tuple fields absent, or batch reference absent and all tuple fields present. All scope targets must share grant school. No partial tuple.
- Submission version has `UNIQUE(school_id, result_batch_id, version_number)` and immutable content after submission. Draft concurrency and sequence allocation require transactional serialization.
- Result entry uniqueness is not finalized until schools validate its grain (learner × subject/offering × component × attempt or other pattern). Do not create a uniqueness constraint that forbids a validated multi-attempt workflow.
- Domain transitions append review/approval/publication/delegation/audit history. Ordinary delete/update of immutable history is denied; retention and erasure rules remain open.
- Storage metadata has one school and typed owning relation. Object paths are not authorization. Reports use private storage and fresh download checks.

## Explicit assumptions and exclusions

- UUIDs are proposed identifiers, not an approved requirement for a particular generator.
- This proposal includes platform catalogs, roles/permissions, subscriptions and optional module configuration at a conceptual level; exact billing provider and plan model are not decided.
- No campus, universal period type, Nigerian grading scheme, fixed programme list, one-batch-per-class rule, ranking, promotion logic, or universal parent notification workflow is assumed.
- `audit_events` may use a target type/id pair for heterogeneous audited resources. A stronger typed target registry is an alternative; durable FK strategy and event correlation remain open.

## Review status

This foundation is ready for independent logical-design review, not for schema freeze or implementation. Open decisions in [LOGICAL_DATABASE_OPEN_QUESTIONS.md](LOGICAL_DATABASE_OPEN_QUESTIONS.md) constrain keys, uniqueness, deletion and scope details and must be resolved or explicitly accepted by their owners before corresponding physical choices are frozen.
