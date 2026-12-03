# Database Schema — Conceptual Model

This is a domain model for review, **not a migration**. Names and cardinalities are provisional. Every school-owned entity must be tenant-scoped and protected by RLS.

Milestone C expands this inventory in [CONCEPTUAL_DATA_MODEL.md](CONCEPTUAL_DATA_MODEL.md), with relationship rules in [ENTITY_RELATIONSHIP_SPEC.md](ENTITY_RELATIONSHIP_SPEC.md), tenant ownership constraints in [DATA_OWNERSHIP_AND_RELATIONSHIPS.md](DATA_OWNERSHIP_AND_RELATIONSHIPS.md), modeling trade-offs in [DATABASE_DESIGN_DECISIONS.md](DATABASE_DESIGN_DECISIONS.md), and unresolved inputs in [DATABASE_OPEN_QUESTIONS.md](DATABASE_OPEN_QUESTIONS.md). Read the five together; they remain implementation-independent and do not define SQL tables or migrations.

## Identity and tenancy

- `users`: application profile keyed to Supabase Auth identity; avoid duplicating auth secrets.
- `schools`: tenant identity, status, locale/time zone, subscription reference, and branding configuration.
- `school_memberships`: `(school_id, user_id)`, membership status, and invitation/activation metadata.
- `membership_roles` / `role_permissions`: school-scoped role grants, subject to final permission model.
- `platform_roles`: separate, tightly restricted platform-level authority.
- `school_entitlements`: enabled modules and subscription state; never use entitlement as authorization by itself.

## Configurable academics

- `programmes`: tenant-owned Nursery/Primary/Secondary/Islamiyya (custom labels/types allowed).
- Programme membership and academic structure are school-owned. Do not require one grading scheme per programme; a school may apply a configured scheme to multiple programmes where its policy allows. Campus entities are not part of the initial release; keep future school-to-campus scoping possible without adding campus behavior now.
- `academic_periods`: school-owned session/year and term/calendar periods with dates and status; define parent/child period relationships and overlap rules during schema design.
- `academic_levels`: school/programme-defined levels.
- `classes` and `class_arms`: period-aware class groupings, configurable names.
- `subjects`: tenant-owned catalog; `subject_offerings` associates subjects with programme/level/class/period.
- `grading_schemes`, `grading_bands`, `assessment_schemes`, `assessment_components`: versioned, effective-dated configuration.
- `report_templates`: school branding and configured fields, versioned.

## People and assignments

- `students`: tenant-owned identity/profile with minimal necessary personal data.
- `guardians` and `student_guardians`: relationship, contact, and verification/status data; a guardian may relate to multiple students in the same or multiple schools only with explicit tenant-safe linking rules.
- `enrolments`: student-to-programme/class/arm/period association and status history. Preserve prior enrolments; do not overwrite academic history when a learner advances, transfers class, or leaves.
- `teacher_profiles` (optional role-specific profile) and `teaching_assignments`: teacher-to-offering/class assignment with effective dates.

## Assessment and results

- `assessment_plans`: offering, period, school-configured scheme version, completeness policy, workflow status.
- `assessment_entries`: student enrolment, component, value/status (including configured missing/absent/exempt cases), author, timestamps, optimistic-lock version. Constrain entry to same-school enrolment and offering/period.
- `result_batches`: stable, uniquely identifiable, school-owned academic submission unit with a globally unique immutable `id` and non-null `school_id`. Its identifier is distinct from all submission/version IDs and is never reassigned to another school. Each batch points to a captured school-owned academic context; context has optional typed associations to programme, class, subject and academic session/period as applicable. The school-specific batch type defines which context dimensions are required; do not impose one universal grouping across programmes or schools.
- `result_batch_contexts` (conceptual typed associations): preserve the batch's academic context and relevant programme/class/subject/period IDs. Each target has a same-school foreign-key constraint. Context used by an existing batch/version is immutable; a changed context requires a new batch or explicitly versioned context, never silent reassignment.
- `result_submissions`: immutable submission version for a stable `result_batch_id`, with school-scoped version number, submitter, submission time, validation summary and state. One batch has an ordered history of submission versions; a correction creates a new version under the same batch identity where context is unchanged. The submitting teacher cannot approve that version.
- `result_batch_entry_versions`: the defined collection of student result entries frozen for a particular submission version. Each entry references a same-school enrolment and the applicable assessment component/context, and stores numeric value or configured status plus relevant configuration references. The collection is immutable after submission; draft entries can change before submission.
- `result_reviews`: Examination Officer review/return decisions for an exact submission version, kept distinct by action and actor, with comments/reasons and timestamps.
- `result_approval_delegations`: school-scoped grant created by a Principal membership for a selected delegate membership. Store required approval permission, school timezone at grant, inclusive local start/expiry dates and resolved UTC boundary instants, created time, status, revocation actor/time (plus any recorded revocation detail), and invalidation reason/time when the delegator loses active account status or Principal approval authority. Both memberships must be active members of the same school when the grant is created; delegator must hold Principal authority and delegate must have an active account and required permission. A successor Principal creates new grants; historical approval events remain unchanged.
- Delegation scope: conceptually use `result_approval_delegation_scope_clauses` with either one exact stable `result_batch_id`, or exact `programme_id` + `class_id` + `academic_session_id` references. Use typed scope relations (or an equivalent design with enforceable foreign keys) so every target is school-owned and references the same `school_id`; do not rely on an unchecked polymorphic ID. An incomplete tuple is invalid. Multiple clauses are an explicit list of authorized slices, not a Cartesian product of independently selected value lists. An exact academic tuple covers only result batches belonging to that tuple; it does not imply access to another class, programme, or session. A result-batch selector references the stable batch root and never substitutes a submission-version identifier.
- `result_approval_events`: immutable approval decision for an exact reviewed `result_submission` version and its stable `result_batch_id`, with tenant, actual approving membership/user, approval capacity (`principal` or `delegated_approver`), optional `delegation_id` (required for delegated capacity), decision/time, and audit/request reference. The event references the same-school batch, submission version and membership; a delegated event references a same-school delegation whose delegate is the actual actor.
- `result_snapshots`: approved/published per-student outcome with pinned assessment and grading configuration versions, input version references, and calculated breakdown.
- `result_publications`: publication/revision event tied to an exact approved submission version and result snapshot, plus audience/visibility settings. Preserve prior publication events when a new correction version supersedes the prior result.
- `report_artifacts`: generated document metadata, snapshot reference, storage object key, checksum, expiry/purge status.

## Governance and future modules

- `audit_events`: actor, tenant, action, entity reference, timestamp, request ID, change summary, reason; minimize sensitive payload.
- If chatbot persistence is later approved, every configuration, content item, conversation, and message must have an explicit tenant/entitlement and access model. Avoid shared cross-tenant conversation stores; do not include student/result data by default. Specify retention and provider handling before adding tables.
- `attendance_records`, `timetable_items`, `fee_accounts/transactions`, `messages`, `analytics` are future modules and require separate discovery.
- Chatbot conversations and configuration require a separate minimization, retention, and access design before implementation.

## Integrity and lifecycle rules

- Use immutable stable IDs, foreign keys, check constraints for score ranges and valid states, and uniqueness constraints scoped by school/period.
- Use composite tenant keys or equivalent enforcement to prevent cross-school foreign-key links.
- For each relationship, enforce tenant consistency in the database (for example, same-school composite foreign keys for enrolment, offering, assessment, and result references), not only in application code. Require every published snapshot to reference an immutable submission/input version and the exact configuration versions used.
- A result-batch identifier is a stable, unique school-owned root ID. Submission, review, approval and publication versions reference that root and their own immutable version IDs. Keep the root ID unchanged across a correction cycle if its academic context is unchanged; a materially different context requires a new root identity.
- Delegation scope may identify the exact stable `result_batches.id` or an explicit programme/class/session tuple. Exact batch scope covers only versions belonging to that batch, and each version still needs its own valid reviewed/approval transition. A tuple scope is evaluated against the batch's captured academic context; it matches only when all named values are present and equal. Omitted values are not inferred or treated as wildcards. A batch without the required context dimensions cannot match a tuple clause.
- A result must match one complete scope clause within one delegation. Never combine clauses from separate delegations to produce a broader grant. If several individual grants independently match, record exactly which one authorized the approval.
- At approval time, verify Principal/delegate membership and permission state, active delegate account, delegation not revoked or invalidated, current instant within stored validity boundaries, exact reviewed submission version, scope match, and that the actor is not that version's submitter. Loss of the delegator's active account status or Principal approval authority invalidates outstanding grants. A successor Principal must create new grants. Direct Principal approval records Principal capacity and no delegation reference; prior approval events remain available for accountability.
- Resolve delegation dates using the school's configured IANA timezone at grant creation. Start and expiry dates are inclusive local dates; store the timezone and UTC instants for local midnight at the start and local midnight after expiry. A later school timezone change must not alter an existing grant's validity.
- Serialize approval with delegation revocation and invalidation caused by Principal account/authority loss. If approval commits first while authority is valid, retain it before the later lifecycle change; if revocation/invalidation commits first, deny approval. Invalidation is terminal and does not reverse if account/authority later returns; a new explicit grant is required. Persist approval state and event atomically; record every approval authorization outcome and each delegation creation/change/revocation/invalidation in audit history.
- Model status transitions transactionally so a score edit cannot race with submission, approval, or publication. Submission freezes the submitted version; later corrections create a new version.
- Keep school scope explicit even on join tables. Deletion behavior should favor soft archival where academic history is needed; legal retention rules remain to be established.
- Keep audit history and published snapshots; corrections create a new revision with a reason and invalidate/replace artifacts deliberately.
- Define data classification, retention, export, deletion, and backup policies before pilot.

## Open schema questions

Future campus representation; school-specific result-batch grouping rules and which academic context dimensions are required for each batch type; guardian access across school tenants; student transfer and duplicate identity handling; import identifiers; periods and calendar variants; grading-configuration applicability by programme/level/subject/period (without requiring programme-specific schemes); record retention/deletion; and whether phone/email are mandatory or unique.

