# Database Schema — Conceptual Model

This is a domain model for review, **not a migration**. Names and cardinalities are provisional. Every school-owned entity must be tenant-scoped and protected by RLS.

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
- `result_submissions`: immutable submitted batch/version, submitter, submitted entry set or stable version reference, validation summary, status. The submitting teacher cannot approve this submission.
- `result_reviews`: examination officer review/return decision and principal approval decision, kept distinct by action and actor, with comments/reasons and timestamps.
- `result_snapshots`: approved/published per-student outcome with pinned assessment and grading configuration versions, input version references, and calculated breakdown.
- `result_publications`: publication/revision event and audience/visibility settings.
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
- Model status transitions transactionally so a score edit cannot race with submission, approval, or publication. Submission freezes the submitted version; later corrections create a new version.
- Keep school scope explicit even on join tables. Deletion behavior should favor soft archival where academic history is needed; legal retention rules remain to be established.
- Keep audit history and published snapshots; corrections create a new revision with a reason and invalidate/replace artifacts deliberately.
- Define data classification, retention, export, deletion, and backup policies before pilot.

## Open schema questions

Future campus representation; whether guardians can access siblings across school tenants; student transfer and duplicate identity handling; import identifiers; periods and calendar variants; whether grading schemes may be shared or overridden across programmes (without assuming separate schemes); record retention/deletion; and whether phone/email are mandatory or unique.

