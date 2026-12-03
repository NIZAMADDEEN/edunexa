# Security Requirements

## Security objectives

Protect tenant isolation, student and guardian personal data, assessment records, account credentials, and the integrity and availability of published results. Adopt least privilege, defense in depth, secure defaults, and auditable administration.

## Tenant isolation and access

- Enforce authorization in server operations and PostgreSQL RLS; client-side checks are UX only.
- Scope every school-owned entity and object to a school. Validate membership, permission, assignment, and resource state on every request.
- Use deny-by-default policies and composite ownership constraints. Test anonymous, unauthenticated, removed-member, cross-school, and guessed-ID access.
- Cover tables, views, functions/RPCs, joins, bulk operations, search, exports, and Storage policies. Avoid security-definer functions unless reviewed and narrowly constrained.
- Never expose Supabase service-role secrets in browser code or logs.
- Treat the active school selector and every request parameter as untrusted input. Resolve the requested resource's school from persisted ownership and verify the caller's current membership; a supplied `school_id` is a filter/context, not authority.
- Apply same-school foreign-key constraints to relationships and apply RLS to every exposed tenant-owned table. Explicitly review views, RPCs, storage objects, exports, and background jobs as separate authorization surfaces.
- Keep platform super-admin access separate from school membership. Platform operations must not imply routine access to student records; any approved emergency access is purpose-bound, time-limited, attributable, and audited.

## Authentication and sessions

### Approved MFA, session, and recovery policy

This approved policy supersedes any general wording above that leaves MFA undecided. MFA is mandatory for Platform Super Admins, School Owners, and Principals, and strongly recommended for other staff. Session expiry is configurable; exact durations and allowed configuration ranges remain to be specified. Revoke affected sessions after account suspension and security-sensitive account changes, and re-check account and membership state on protected requests. Secure recovery requires a verified channel, a single-use time-limited challenge, rate limits, non-enumerating responses, session revocation after recovery, and audit records for sensitive recovery actions. These are target requirements and are not implemented or tested by this documentation work.

Use Supabase Auth with verified server-side session handling and secure recovery. Set policies for registration, invitations, account activation/suspension, session expiry/revocation, and school membership lifecycle. Require strong authentication for privileged administrators; set MFA and step-up rules before pilot. Re-check active account and membership for sensitive actions. Protect invitation flows and avoid account enumeration.

## Sensitive data and privacy

Minimize collection, restrict student data in logs/analytics, encrypt in transit and at rest using provider capabilities, define retention/deletion/export rules, and document incident response. Apply stronger controls to child data and results. Guardian-student links require verification. No school or support user gets unnecessary access.

## Academic integrity

Use validated state transitions, transaction boundaries, optimistic concurrency, immutable audit events, versioned grading/assessment configuration, approved result snapshots, and controlled correction/republication. Log actor, time, tenant, action, entity, reason, and correlation ID without duplicating excessive personal content.

Delegated approval is a narrow scoped grant. At approval time verify delegate account/membership/permission, exact scope, school-timezone validity boundaries, revocation state, exact reviewed result-batch version, and submitter identity. Principal loss of active account status or Principal approval authority terminally invalidates that Principal's outstanding delegations; restoring status does not revive them, and a currently authorized Principal must create new grants. Serialize approval with revocation and Principal authority-status changes, and audit both allowed and denied authorization outcomes.

## Audit events and historical data

Audit login/account security events; membership invitations, role/permission changes and revocations; delegation creation, change, expiry, revocation and Principal-authority invalidation; result submission, review, approval/denial, publication and correction; sensitive exports/downloads; and privileged platform/support access. Record actor, tenant, action, target/version, outcome, time, reason where applicable, and correlation ID while excluding credentials, session tokens, signed URL secrets and unnecessary student details. Restrict audit reads and exports; ordinary users cannot update/delete historical events. Keep editable operational state distinct from immutable submitted, approved, published and audit history. Define retention, legal hold/deletion, and tamper-evidence policy before pilot.

The canonical platform role is **Platform Super Admin**. Platform administration does not grant routine access to school records. Exceptional support access to school data requires explicit authorization, defined tenant/resource scope and purpose, a time limit, and mandatory audit of the authorizer, actor, target, and outcome. MFA is mandatory for Platform Super Admin accounts. This is a security policy specification, not an implemented access path.

## Storage and documents

### Sensitive student report access

At each download request, perform a fresh authorization check: verify parent-child relationship and publication visibility for a parent/guardian; active staff membership, permission, academic scope and report ownership for staff; and own-record linkage for a student. Prefer an authenticated app-mediated download that rechecks access before streaming. If a short-lived signed URL is used, mint it only after a fresh check. Do not rely on long-lived signed URLs as the only authorization mechanism. Revocation blocks subsequent app-mediated downloads immediately; an already issued signed URL may remain usable until expiry. Audit allowed and denied sensitive report access without storing URL tokens or report contents.

Use private buckets, non-guessable object keys, RLS/object authorization, short-lived signed download links, content-type/size validation, and retention cleanup. Report generation must use authorized snapshots and avoid public URLs. Protect exports as sensitive records.

Database backups do not by themselves preserve Supabase Storage object contents. Define coordinated recovery for database metadata and stored files, then test that restored report artifacts and access controls remain consistent.

## Application and operations

Validate inputs server-side; encode output; protect against injection, CSRF where applicable, XSS, insecure direct object references, abuse, and rate-limit exhaustion. Use dependency review, secret management, environment separation, least-privilege deployment credentials, security headers, monitoring, backups, restore exercises, and incident procedures. Avoid sensitive data in error messages.

## Verification before pilot

Threat model tenant boundaries, privileged support, account recovery, result transitions, document links, and imports. Perform automated RLS tests with multiple tenants and roles, API authorization tests, manual access-control review, dependency/secrets scan, backup restore rehearsal, and incident contact review. Define vulnerability reporting and response ownership. Use `SECURITY_TEST_PLAN.md` as the minimum pilot gate. Do not pilot with real student data until cross-tenant denial, student/guardian and teacher scope controls, delegated approval lifecycle, private document access, restore, and incident response have evidence and named owners.

## Risks requiring resolution

Applicable Nigerian privacy and child-data obligations and controller/processor roles; data residency; retention schedules; guardian consent/verification; breach notification process; detailed support-access approval process; exact configurable session-expiry ranges; backup RPO/RTO; and audit log retention. Obtain qualified legal/security review before production data is used.

