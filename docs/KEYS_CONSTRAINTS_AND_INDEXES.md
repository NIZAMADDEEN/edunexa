# Keys, Constraints, and Indexes

**Status:** Proposed logical integrity strategy for review. No physical keys, SQL constraints or indexes have been created.

## Key conventions

- Surrogate identifiers are proposed as UUIDs. Identifier generation and exposure policy remain implementation decisions.
- Every tenant-owned relation has `id` as primary key and proposed candidate key `(school_id,id)`. The composite key makes school identity available to dependent relationships.
- `schools.id` is the stable tenant root. It is globally unique and non-reused. Ordinary updates cannot transfer a record to another school.
- Supabase Auth subject is referenced by `platform_identities.auth_user_id`; passwords, MFA factors, recovery secrets and reusable session tokens are not modeled locally.
- Natural keys (school-defined programme/class/subject labels) are unique only within their school and preferably use stable school-defined codes rather than mutable names.

## Same-school relationship constraints

For each FK between school-owned records, proposed pattern is `(school_id, referenced_id)` to `(school_id,id)`. This covers membership, academic structures, enrolment, result entries, configs, events, delegations, report metadata and files. It prevents a valid ID from another school from being attached even if an application check is missed. Where a parent path is used instead of a direct `school_id`, the complete tenant path still must be constrained and RLS-evaluable.

Composite FKs are proposed integrity requirements, not a final selection of exact physical key layouts. A review must verify Supabase Auth/RLS policy joins, index cost and PostgreSQL constraint support before implementation. A server-side check alone is insufficient for cross-school relationship integrity.

### Membership and permission relations

- Proposed current membership uniqueness: `(school_id, identity_id)`. If membership rows are event-history rather than current-state rows, model that explicitly rather than weakening the uniqueness accidentally.
- Role keys unique per school; role-permission pairs unique; membership-role assignments can have historical intervals and revocation. Overlapping role assignment behavior and permission precedence need explicit rules (default deny; never infer a broader role by label).
- Permission definitions use controlled platform keys. An approval delegation references the precise permission key and delegate membership; entitlement to a module does not grant a permission.
- Privileged role grants, role assignment changes, account/membership suspension and sessions are audited. MFA/session controls are policy requirements, not relational proof of authentication strength.

### Academic relationships and unresolved class association key

`ClassProgrammeContext` is the required conceptual association for a valid programme/class pairing. `SchoolClass` is the class target; `class_id` references it. The tuple selector is exactly `programme_id + class_id + academic_session_id`.

Candidate enforcement patterns for review:

1. Store `class_programme_context_id` alongside tuple values and constrain the values to equal that association; or
2. Give `class_programme_contexts` a candidate composite key containing school, programme and class (and a separately defined level discriminator) and reference that key; or
3. Use a different database-enforced equivalent that validates the association and same school.

The product-owner record requires valid association but leaves the exact logical/physical constraint structure for design. This document does not choose one. Avoid nullable columns inside a unique key whose NULL behavior can permit duplicates; settle level optionality and context cardinality before selecting uniqueness. Where periods and arms are present, constraints must ensure period belongs to session and arm belongs to selected class context.

### Scope clause constraints

Each `delegation_scope_clauses` row must satisfy an exclusive-or:

- `scope_kind = exact_batch`: `result_batch_id` set; all tuple fields null; or
- `scope_kind = academic_context`: batch target null; `programme_id`, `class_id`, `academic_session_id` all set.

No partial tuple, wildcard or inferred dimension. `result_batch_id` is a stable root ID, not a submission-version ID. All references must belong to the delegation's school. Tuple's class and programme must have a valid `ClassProgrammeContext` relationship. The association-enforcement pattern above remains open. Separate grants cannot be combined. If overlapping grants independently match, the approval event references exactly one grant actually used.

### Dates, validity and lifecycle checks

- Use `timestamptz` for event instants and `date` for school-entered start/expiry calendar dates.
- Delegation stores the school's IANA timezone at grant creation, inclusive local dates, and resolved UTC interval `[valid_from_utc, valid_until_exclusive_utc)`. Enforce `valid_until_exclusive_utc > valid_from_utc`; preserve captured zone and boundaries if school timezone later changes.
- A check constraint can enforce interval ordering but cannot establish current Principal authority, active membership/account, permission or scope match; those are current authorization checks within a serialized server/domain transaction.
- Revocation is terminal and timestamped. Expiry/revocation/Principal authority loss denies subsequent use. Approval and revocation race semantics follow commit serialization: whichever authorized operation commits first determines result; both attempts are audited.
- For date spans (`valid_from`, `valid_until`), require `valid_until >= valid_from` when both exist. Partial dates need documented meaning before constraints are finalized.

## Result integrity and versioning

- `result_batches.id` remains stable and unique; any optional school batch key is tenant-unique. A material context correction after submission creates a new root with same-school `corrects_batch_id`; it does not overwrite the old context.
- `result_batch_contexts` proposed one-to-one with root: unique `(school_id,result_batch_id)`. This is a design recommendation; validated batch definitions may require a different explicit collection model.
- Submission version unique `(school_id,result_batch_id,version_number)` with positive sequence. Version creation and allocation must be serialized for a root. Concurrent stale submissions are rejected and reconciled, not silently merged.
- A submitted version captures context and configuration references. Freeze submitted entries and context; review, approval and publication events reference exact version ID. Correction versions require a new review/approval cycle; approvals are never inherited.
- Result entry score/state must be exclusive: a row has numeric score or one explicit state such as missing/absent/exempt, not both. No row represents blank/not entered; numeric zero is an actual score. Range/precision checks use the referenced component version. School-specific additional states need validation.
- Avoid defining unique result-entry grain until school validation settles duplicate attempts, multi-offering batches, resits and component applicability.
- Grade bounds can be checked per row for lower/upper ordering, but no-overlap/gap behavior spans rows and requires configuration validation or a database-enforced aggregate mechanism. Do not assume a universal grade scale.
- Configuration versions become immutable when referenced by a submitted result. Historical snapshot stores raw values, result/calculation outputs and exact config references; do not recompute published history under current settings.

### Result context correction constraints

Decision A blocks draft context edits while an active grant matches either old or proposed context. The Principal explicitly revokes each matching grant. Exact-batch and tuple selectors are independently evaluated. The edit attempt and each revocation need audit records. Do not combine grants to widen the set.

Decision B: submitted context is immutable. Material academic identity/authorization error requires new stable root linked to original; preserve roots, versions, reviews, approvals, publication snapshots and audit. New root requires new submission/review/Principal approval. A minor descriptive correction does not automatically create a new root. Invalid published outcome retains historical snapshot with invalidation/withdrawal status and normal-access restriction; authorized history/audit access remains.

The database can constrain lineage to same school and prevent direct mutation of frozen content, but materiality, authority and workflow state require a policy/domain transaction and audit evidence. Actor permission and policy for determining materiality remain open.

## Approval and delegation constraints

- Delegation FK to delegator and delegate memberships must be same-school; delegate has an active account/membership and required permission at approval time.
- Delegator must be an active Principal when granting and at approval. Loss of Principal authority/account status invalidates outstanding grants terminally; a successor issues a new grant.
- Direct approval: capacity `principal`, no delegation FK. Delegated approval: capacity `delegated_approver`, exactly one delegation FK. Enforce the shape with a check.
- Every approval references exact reviewed submission version and actual actor identity/membership. Self-approval is denied by comparing actor to the version's submitter, regardless of role.
- Revoked, expired, invalidated, out-of-scope or permissionless grants deny. Check active status, dates, scope and submitter in the serialized approval operation; FKs/checks alone cannot establish these dynamic facts.
- Teacher → Examination Officer → Principal (or eligible delegate for the final approval) → authorized publication remains the process. Delegation is not a new stage.
- Context edit and approval race checks must lock/serialize all relevant grant/context/version state. Commit the transition and domain/audit events atomically. Exact lock protocol is implementation design, not selected here.

## Audit, storage and deletion constraints

- Domain event rows (review, approval, publication, delegation, relationship verification) are append-oriented and identify actor, tenant, target, time, action and reason where appropriate.
- Target-type/target-ID audit references are not ordinary FKs. A typed target registry or domain-specific FK strategy may improve referential integrity; this is unresolved. Correlation IDs link domain events to broader security events without copying student data.
- Report artifact, result snapshot, publication, template and storage object must share the same school. Storage metadata must identify a typed owner; a generic owner pair requires an additional integrity design. Never treat object path as authorization.
- Default deny physical deletion for student history, submissions, approval/publication history, audit, membership and report evidence. Retention, deletion/erasure, legal hold, backup and recovery rules remain open.

## Index strategy

The catalogue suggests indexes for expected authorization and lifecycle lookups. Proposed patterns to review:

| Access path | Candidate index |
|---|---|
| Tenant scoped list/status | `(school_id, state, created_at)` where applicable |
| Current membership lookup | `(school_id, identity_id)` unique candidate; reverse `(identity_id, state)` |
| Role and permission resolution | `(school_id, membership_id, state/validity)` and `(school_id, role_id, permission_id)` unique |
| Academic selector lookup | `(school_id, programme_id, class_id, academic_session_id)` on typed context/scope reference where denormalized consistently |
| Student rosters | `(school_id, class_programme_context_id, state)` and `(school_id, student_id, valid_from)` |
| Teacher assignment | `(school_id, membership_id, state)` and `(school_id, subject_offering_id, state)` |
| Result workflow | `(school_id, state, created_at)`, `(school_id, result_batch_id, version_number)` unique, `(school_id, submission_version_id, occurred_at)` on event tables |
| Delegation authorization | `(school_id, delegate_membership_id, revoked_at, valid_until_exclusive_utc)`, plus scope target indexes for batch and tuple |
| Parent/student access | `(school_id, student_id, verification_state)` and `(school_id, guardian_profile_id, verification_state)` |
| Report access | `(school_id, student_id, generated_at)`, publication/snapshot references; storage owner lookup |
| Audit investigation | `(school_id, occurred_at)`, `(actor_membership_id, occurred_at)`, `(correlation_id)` |

Do not index sensitive payloads without a demonstrated query need. Partial indexes for “active” rows can help but depend on state lifecycle semantics and should be selected only after query/policy review. Index design must include RLS predicates and common joins; it is not performance-validated.

## Review gates

Before logical design is treated as approved, resolve or assign owners for: `ClassProgrammeContext` FK/key pattern, batch/context cardinality, result entry uniqueness, active draft/version concurrency, membership history, guardian/student account cardinalities, policy payload normalization, audit target integrity, deletion/retention and exact operational lock semantics. No physical database should be created from this proposal without review.
