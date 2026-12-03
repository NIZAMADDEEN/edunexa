# Database Schema — Conceptual Model

This is a domain model for review, **not a migration**. Names and cardinalities are provisional. Every school-owned entity must be tenant-scoped and protected by RLS.

Milestone C expands this inventory in [CONCEPTUAL_DATA_MODEL.md](CONCEPTUAL_DATA_MODEL.md), with relationship rules in [ENTITY_RELATIONSHIP_SPEC.md](ENTITY_RELATIONSHIP_SPEC.md), tenant ownership constraints in [DATA_OWNERSHIP_AND_RELATIONSHIPS.md](DATA_OWNERSHIP_AND_RELATIONSHIPS.md), modeling trade-offs in [DATABASE_DESIGN_DECISIONS.md](DATABASE_DESIGN_DECISIONS.md), and unresolved inputs in [DATABASE_OPEN_QUESTIONS.md](DATABASE_OPEN_QUESTIONS.md). Read the five together; they remain implementation-independent and do not define SQL tables or migrations.

## Identity and tenancy

- `users`: application profile keyed to Supabase Auth identity; avoid duplicating auth secrets.
- `schools`: tenant identity, status, locale/time zone, subscription reference, and branding configuration.
- `school_memberships`: `(school_id, user_id)`, membership status, and invitation/activation metadata.
- `membership_roles` / `role_permissions`: school-scoped role grants, subject to final permission model.
- Optional `student_account_links`: tenant-owned link between one student academic record and a same-school membership with Student permission. A student can exist without a login; the recommended maximum of one active link per student is not yet a confirmed product rule.
- `platform_roles`: separate, tightly restricted platform-level authority.
- `school_entitlements`: enabled modules and subscription state; never use entitlement as authorization by itself.

## Configurable academics

- `programmes`: tenant-owned Nursery/Primary/Secondary/Islamiyya (custom labels/types allowed).
- Programme membership and academic structure are school-owned. Do not require one grading scheme per programme; a school may apply a configured scheme to multiple programmes where its policy allows. Campus entities are not part of the initial release; keep future school-to-campus scoping possible without adding campus behavior now.
- `academic_sessions`: school-owned overarching academic cycles with stable identity. `academic_periods`: separate school-defined terms or other periods associated with a session; period type, count, hierarchy and overlap rules are school-specific. Do not assume three terms.
- `academic_levels`: school/programme-defined levels.
- `classes`, optional `class_programme_contexts`, and optional `class_arms`: school-configured class identity and applicable programme/optional level context. Whether a class identity is shared across programme contexts remains to validate.
- `subjects`: tenant-owned catalog; `subject_offerings` associates subjects with programme/level/class/period.
- `grading_schemes`, `grading_bands`, `assessment_schemes`, `assessment_components`: versioned, effective-dated configuration.
- `report_templates`: school branding and configured fields, versioned.

## People and assignments

- `students`: tenant-owned identity/profile with minimal necessary personal data.
- `school_guardian_profiles` and `student_guardian_links`: a school-owned guardian profile optionally references an authenticated global identity; explicit same-school links associate each guardian with each learner. A guardian may have multiple learner links and a learner multiple guardian links; verification belongs to each relationship. One link grants no sibling or cross-school access.
- `student_account_links`: optional same-school association from a student academic record to a school membership with Student permission. Account suspension, membership suspension, or link closure revokes access without deleting academic history.
- `enrolments`: student-to-programme/class/arm/period association and status history. Preserve prior enrolments; do not overwrite academic history when a learner advances, transfers class, or leaves.
- `teacher_profiles` (optional role-specific profile) and `teaching_assignments`: teacher-to-offering/class assignment with effective dates.

## Assessment and results

- `assessment_plans`: offering, period, school-configured scheme version, completeness policy, workflow status.
- `result_batches`: stable, uniquely identifiable, school-owned academic submission unit with a globally unique immutable `id` and non-null `school_id`. Its identifier is distinct from all submission/version IDs and is never reassigned to another school. Each batch points to a captured school-owned academic context; context has optional typed associations to programme, class, subject and academic session/period as applicable. The school-specific batch type defines which context dimensions are required; do not impose one universal grouping across programmes or schools.
- `result_batch_contexts` (one per root in the recommended model): typed same-school references to applicable academic session, period, programme/class context, arm and subject offering. Required dimensions vary by validated batch type. Draft context may be corrected only when no active delegation matches the old or proposed context, or after the Principal explicitly revokes each matching grant; first submission freezes context for the root. Assessment plans are linked through explicit batch-plan references when a validated batch type needs one or more plans.
- `result_drafts` and `assessment_entries`: mutable pre-submission workspace and entry set; a draft may be submitted once. Submission creates a version snapshot. Minimum entry count and incomplete/empty submission behavior remain school-specific.
- `result_submissions`: immutable submitted version for a stable `result_batch_id`, with school-scoped version number, source draft, submitter, submission time, validation summary and exact configuration references. Under-review, reviewed, approved and published are workflow events/state for this same version, not mutable copies. A correction with unchanged context creates another version under the same root. The submitting teacher cannot approve that version.
- `result_batch_entry_versions`: zero or more entry snapshots for a particular submission version at the conceptual level; each references one same-school student/enrolment and assessment component and stores numeric value or configured status plus provenance. School completeness rules determine whether a particular draft can be submitted. Submitted entries are immutable; blank/no entry remains distinct from missing, absent, exempt and zero.
- Submission-to-configuration references pin every assessment/grading version used. If one batch may span multiple plans, represent that collection explicitly after school validation; do not assume one plan per batch.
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
- Recommended context lifecycle: correct draft context before first submission only when no active delegation matches its old or proposed context, or after the Principal has explicitly revoked each matching grant. First submission freezes root context. A material context error discovered after submission is corrected with a new root linked to the retained prior root and an audited reason. This recommendation requires product sign-off; do not use context versions to silently change what a batch-scoped delegation denotes.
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

Future campus representation; school-specific result-batch grouping rules and required dimensions; calendar types, session/period rules, and nesting; identity verification, student-account link uniqueness and guardian identity sharing; student transfer and duplicate handling; import identifiers; grading-configuration applicability by programme/level/subject/period (without requiring programme-specific schemes); entry grain and completeness; record retention/deletion; and whether phone/email are mandatory or unique.

