# Security Requirements

## Security objectives

Protect tenant isolation, student and guardian personal data, assessment records, account credentials, and the integrity and availability of published results. Adopt least privilege, defense in depth, secure defaults, and auditable administration.

## Tenant isolation and access

- Enforce authorization in server operations and PostgreSQL RLS; client-side checks are UX only.
- Scope every school-owned entity and object to a school. Validate membership, permission, assignment, and resource state on every request.
- Use deny-by-default policies and composite ownership constraints. Test anonymous, unauthenticated, removed-member, cross-school, and guessed-ID access.
- Cover tables, views, functions/RPCs, joins, bulk operations, search, exports, and Storage policies. Avoid security-definer functions unless reviewed and narrowly constrained.
- Never expose Supabase service-role secrets in browser code or logs.

## Authentication and sessions

Use Supabase Auth with secure recovery and session handling. Require strong authentication for administrators; evaluate MFA and step-up checks for publishing, role management, and sensitive exports. Revoke access promptly on membership removal. Protect invitation flows and avoid account enumeration.

## Sensitive data and privacy

Minimize collection, restrict student data in logs/analytics, encrypt in transit and at rest using provider capabilities, define retention/deletion/export rules, and document incident response. Apply stronger controls to child data and results. Guardian-student links require verification. No school or support user gets unnecessary access.

## Academic integrity

Use validated state transitions, transaction boundaries, optimistic concurrency, immutable audit events, versioned grading/assessment configuration, approved result snapshots, and controlled correction/republication. Log actor, time, tenant, action, entity, reason, and correlation ID without duplicating excessive personal content.

## Storage and documents

Use private buckets, non-guessable object keys, RLS/object authorization, short-lived signed download links, content-type/size validation, and retention cleanup. Report generation must use authorized snapshots and avoid public URLs. Protect exports as sensitive records.

## Application and operations

Validate inputs server-side; encode output; protect against injection, CSRF where applicable, XSS, insecure direct object references, abuse, and rate-limit exhaustion. Use dependency review, secret management, environment separation, least-privilege deployment credentials, security headers, monitoring, backups, restore exercises, and incident procedures. Avoid sensitive data in error messages.

## Verification before pilot

Threat model tenant boundaries, privileged support, account recovery, result transitions, document links, and imports. Perform automated RLS tests with multiple tenants and roles, API authorization tests, manual access-control review, dependency/secrets scan, backup restore rehearsal, and incident contact review. Define vulnerability reporting and response ownership.

## Risks requiring resolution

Applicable Nigerian privacy and child-data obligations and controller/processor roles; data residency; retention schedules; guardian consent/verification; breach notification process; support access; MFA policy; backup RPO/RTO; and audit log retention. Obtain qualified legal/security review before production data is used.

