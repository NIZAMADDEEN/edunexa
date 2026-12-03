# Product Requirements

**Status:** Product baseline with Milestone A decisions incorporated
**Product:** EduNexa — *Every School. One Smarter System.*

## Vision

Give Nigerian schools a dependable, configurable system for student administration, teaching assignments, examinations, and terminal results. Make routine school work clearer for staff and make approved information easier for families to access.

## Users and customers

Independent schools and school groups are the customers. A school account may contain several educational programmes. Multiple campuses are excluded from the initial release; the data model should avoid blocking future campus support. Users may belong to one or more schools with different roles in each. Platform operations are separate from school operations.

Roles in scope: Platform Super Admin, school owner, school administrator, principal, examination officer, teacher, parent/guardian, and student. See `USER_ROLES_AND_PERMISSIONS.md`.

## Product scope

### Initial release priority

1. Independent school registration, account setup, and configurable school identity.
2. Multiple configurable programmes per school: Nursery, Primary, Secondary, and Islamiyya.
3. School-defined academic years/terms, levels, classes, arms/sections, subjects, enrolments, and grading rules.
4. Student records and class/subject teacher assignments.
5. Assessment setup and result entry, validation, submission, review, approval, and publication.
6. Branded, access-controlled PDF terminal report cards.
7. Android-first responsive teacher experience, including clear entry and review states.
8. Role-aware school administration and an auditable change history for important academic actions.

### Planned, not initial-release commitments

- Parent and student portals.
- Attendance, timetable, fees, communication, and analytics modules.
- Optional, configurable paid chatbot module, described in `CHATBOT_REQUIREMENTS.md`.
- Future campus support and integrations, subject to separate discovery; multiple campuses are excluded from the initial release.

## Functional requirements

- A school can configure more than one programme, and programme-specific structures may differ.
- Grading is configured independently by each school. Schools define assessment components and maximum scores, grade boundaries and remarks, handling of missing/absent/exempt scores, and precision/rounding rules. Do not assume programmes within one school need separate grading schemes.
- Authorized school staff can define academic levels, classes, arms, subjects, assessment components, grading bands, rounding rules, and report layouts within explicit effective periods. Preserve historical configuration versions referenced by published results.
- A school can import or enter student information, assign students to a programme/class/arm, and record status changes while retaining historical context.
- Administrators can assign teachers to classes and subjects with effective dates.
- Teachers can enter only assigned results for the relevant class/subject/term, save drafts, resolve validation errors, and submit for review.
- A result batch has a globally unique, stable, school-owned identifier that is never reassigned. It preserves academic context, a defined collection of student result entries, submission/review history, and versioned approval/publication history. Programme, class, and subject associations are recorded where applicable; batch dimensions may vary by school and programme. Product-owner decision (2026-12-04): if submitted academic context is materially incorrect because it changes academic identity or authorization meaning, preserve the original batch and create a linked new root with corrected context, classification, reason, responsible authority, and correction history. Minor descriptive corrections that do not change academic identity do not automatically require a new root.
- Standard result workflow: assigned teacher submits; examination officer reviews and may return or complete review; principal approves or explicitly delegates final approval to a selected staff member; an authorized publisher publishes. A delegated approver must have an active account and required permission, with a defined scope (applicable classes, programmes, academic sessions and/or result batches), start date, and expiry date. The Principal may revoke before expiry; expired or revoked delegation cannot authorize approval. Each delegation and approval is audited, including delegator, delegate, scope, dates, revocation details, actual approving user, and whether the person acted as Principal or delegated approver. A teacher cannot approve results they personally submitted, even when delegated. Delegation is never automatic or unrestricted and does not add an approval stage.
- Published results are immutable snapshots from the user's perspective. Corrections use a controlled, audited revision and republishing process. If published results have materially incorrect academic context, preserve historical snapshots and approval/publication/audit records, record invalidation or withdrawal status, and restrict normal access. Retain records for authorized historical and audit purposes; publish corrected results only after their new approval cycle. Parent/student notification and exceptional historical access remain open product decisions.
- Report cards identify the school and academic period, show configured assessment breakdowns and comments where enabled, and are generated from the approved result snapshot.
- Every school-owned record is scoped to its tenant. Users may hold different permissions in different school memberships.
- Chatbot capabilities are off unless purchased and enabled by an authorized school; the module can be unavailable without affecting core workflows.

## Non-functional requirements

- Clear, responsive, accessible UI; prioritize common teacher work on Android phones and constrained connections.
- Secure-by-default authorization, least privilege, auditability, backups/recovery, and privacy-conscious data collection.
- Reliable handling of concurrent result entry and publication; prevent lost updates and stale approvals.
- Store times consistently (UTC) and display in school-configured locale/time zone; confirm calendar and time-zone policy.
- Design for low-bandwidth operation. Offline entry is not promised until conflict and device-security behavior is validated.
- Localize number/date formats and terminology where useful; English is the initial interface language unless pilot research changes this.

## Success measures (targets to set during pilot)

Measure setup completion, time to enter and approve a class set of results, validation error rate, report-card correctness, teacher task completion on Android, support burden, and cross-tenant authorization test results. Numerical targets and baseline comparisons remain unresolved.

## Out of scope for initial release

Payroll, accounting, government reporting, biometric attendance, payments, messaging delivery, admissions CRM, native mobile apps, AI-generated academic decisions, and automated chatbot access to student data.

## Acceptance principles

- No user can access another tenant's records through UI, API, storage, exports, or guessed identifiers.
- School-specific academic settings drive calculations and displays; defaults are editable and never silently imposed.
- Each result transition records actor, time, prior/new state, relevant configuration version, and reason where applicable.
- An approved report card can be reproduced from its recorded data/configuration versions.
- Approval is performed by the Principal or an explicitly delegated approver acting within current, scoped authority, and is distinct from teacher submission; teacher self-approval is denied. Publication is a separate permissioned action.
- Critical teacher tasks are validated on representative Android devices and low-bandwidth conditions before pilot expansion.

