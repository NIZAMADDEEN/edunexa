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
- `academic_periods`: session/year and term/calendar periods with dates and status.
- `academic_levels`: school/programme-defined levels.
- `classes` and `class_arms`: period-aware class groupings, configurable names.
- `subjects`: tenant-owned catalog; `subject_offerings` associates subjects with programme/level/class/period.
- `grading_schemes`, `grading_bands`, `assessment_schemes`, `assessment_components`: versioned, effective-dated configuration.
- `report_templates`: school branding and configured fields, versioned.

## People and assignments

- `students`: tenant-owned identity/profile with minimal necessary personal data.
- `guardians` and `student_guardians`: relationship, contact, and verification/status data; a guardian may relate to multiple students in the same or multiple schools only with explicit tenant-safe linking rules.
- `enrolments`: student-to-programme/class/arm/period association and status history.
- `teacher_profiles` (optional role-specific profile) and `teaching_assignments`: teacher-to-offering/class assignment with effective dates.

## Assessment and results

- `assessment_plans`: offering, period, scheme version, workflow status.
- `assessment_entries`: student/enrolment, component, score, draft state, author, timestamps, optimistic-lock version.
- `result_submissions`: submitted batch, submitter, validation summary, status.
- `result_reviews`: review decisions, reviewer, comments, timestamps.
- `result_snapshots`: approved/published per-student outcome with pinned configuration versions and calculated breakdown.
- `result_publications`: publication/revision event and audience/visibility settings.
- `report_artifacts`: generated document metadata, snapshot reference, storage object key, checksum, expiry/purge status.

## Governance and future modules

- `audit_events`: actor, tenant, action, entity reference, timestamp, request ID, change summary, reason; minimize sensitive payload.
- `attendance_records`, `timetable_items`, `fee_accounts/transactions`, `messages`, `analytics` are future modules and require separate discovery.
- Chatbot conversations and configuration require a separate minimization, retention, and access design before implementation.

## Integrity and lifecycle rules

- Use immutable stable IDs, foreign keys, check constraints for score ranges and valid states, and uniqueness constraints scoped by school/period.
- Use composite tenant keys or equivalent enforcement to prevent cross-school foreign-key links.
- Keep school scope explicit even on join tables. Deletion behavior should favor soft archival where academic history is needed; legal retention rules remain to be established.
- Keep audit history and published snapshots; corrections create a new revision with a reason and invalidate/replace artifacts deliberately.
- Define data classification, retention, export, deletion, and backup policies before pilot.

## Open schema questions

Multi-campus model; whether guardians can access siblings across school tenants; student transfer and duplicate identity handling; import identifiers; periods and calendar variants; grading scheme effective dates; record retention/deletion; and whether phone/email are mandatory or unique.

