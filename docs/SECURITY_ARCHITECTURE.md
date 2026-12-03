# Security Architecture

**Status:** Conceptual specification for review; not implementation guidance at SQL/API level.  
**Scope:** EduNexa's initial shared SaaS platform and future-compatible security boundaries.

## Decision labels

- **Confirmed requirement:** Explicitly approved product constraint in the project brief.
- **Approved security policy:** Required target behavior; this document does not imply that the control is currently implemented or tested.
- **Proposed design:** Architecture recommendation to review before implementation.
- **Open decision:** Requires product, school, operational, legal, or vendor review.

## Confirmed requirements

- Every school is an isolated tenant. Tenant authorization must be enforced by the server and PostgreSQL RLS.
- Initial release uses one shared PostgreSQL database with logical school-level isolation. Future physical per-school databases may be considered as an enterprise option, but are not part of the initial release.
- The canonical platform role title is **Platform Super Admin**. Platform administration is separated from school-record access; exceptional support access must be explicitly authorized, time-limited, and audited.
- MFA is required for Platform Super Admins, School Owners, and Principals; it is strongly recommended for other staff. Session expiry is configurable; suspension and security-sensitive account changes revoke sessions.
- Sensitive student reports require fresh authorization at download time, relationship or staff-permission checks, short-lived access, and audit records.
- Schools independently configure grading and academic structures.
- The result approval path remains Teacher → Examination Officer → Principal → authorized publication. A Principal may explicitly delegate the existing final approval action to an active staff member with the required permission. Delegation is scoped, dated, revocable, and auditable; it adds no stage. Teachers cannot approve results they personally submitted.
- Delegations become invalid when their Principal loses active account status or Principal approval authority. A successor must create new delegations. Historical approvals remain available for accountability.
- Multiple campuses are deferred from the first release. Missing scores are not automatically zero.

## Proposed deployment shape

Use the planned modular monolith: one Next.js application and one Supabase project per environment (development, staging, production), with one shared PostgreSQL database for school tenants. Each school is a **logical tenant**, isolated through unique school identifiers, strict record ownership, same-school constraints, server authorization, RLS, storage policies, and automated cross-tenant tests. This is the confirmed initial-release architecture. A separate database/project per school remains a possible future enterprise option, not an initial-release requirement.

Core security domains:

1. Identity: Supabase Auth user identity, session, account state.
2. School tenancy: school record, active membership, school-scoped role and permission.
3. Academic scope: programme, class, session, assignment, result batch and workflow state.
4. Data plane: PostgreSQL tables/views/functions and private Storage objects.
5. Privileged operations: narrowly controlled service-role/background operations and platform support.
6. Evidence: audit events, security logs, backups and incident records.

## Trust boundaries and request flow

```text
Untrusted browser
  → authenticated session / verified identity
  → Next.js server operation
  → current account + school membership + permission + resource-scope check
  → user-scoped Supabase/PostgreSQL transaction with RLS
  → state change + audit event in one transaction
  → response containing only authorized data

Private Storage is a separate authorization boundary and requires its own object policies.
Service-role paths are separate, server-only boundaries because they bypass ordinary RLS.
```

The browser's selected school, URL identifiers, form fields, hidden controls, cached profile, and client metadata are untrusted. Resolve ownership from persisted records and authorize the requested action at execution time. The UI may hide actions for clarity but never grants permission.

## Identity and authorization layers

1. **Authentication:** establish the Supabase Auth user and validate the session on the server.
2. **Account status:** deny a suspended/disabled account.
3. **Tenant membership:** require an active membership in the target school for school operations.
4. **Permission:** require the action permission in the context of that school; platform roles are separate.
5. **Resource scope:** verify assignment, student/guardian relationship, academic period, delegation scope and current record owner.
6. **Workflow state:** permit only transitions valid for the current version and state.
7. **Database enforcement:** RLS and same-school constraints independently restrict rows and relationships.

Avoid treating long-lived token metadata as the authoritative source for mutable memberships, role grants, assignments, or delegation. Re-read current authorization data for sensitive operations.

## Next.js and Supabase interaction

**Proposed:** Use Supabase's server-side session integration for Next.js and create a request-scoped server client that carries the verified user's session. Use the browser client only for explicitly approved operations whose table grants and RLS policies are complete. Result submission, review, approval, publication, membership changes and delegation management should use server-controlled domain operations and transactional database procedures where needed.

Every server operation must derive the actor from the verified session, not a caller-supplied user ID. Every write checks authorization and resource state in the same transaction as the change. Use short-lived signed links for authorized private documents; link possession alone must not replace correct recipient, tenant and document checks at link issuance.

### Sensitive student reports

**Approved security policy; implementation status: not implemented unless later verified.** On every report download request, perform a fresh server-side authorization check: for a parent, confirm the current verified parent-child link and allowed publication state; for staff, confirm active account, school membership, permission, academic scope, and report/result ownership. Prefer an authenticated application download endpoint that checks authorization and then streams the private object. If a short-lived signed URL is used, issue it only after a fresh check, keep its lifetime minimal, and do not treat a long-lived URL as the sole control. A URL already issued may remain usable until expiry; immediate revocation is guaranteed for app-mediated download requests, while signed-link revocation behavior is bounded by its expiry. Audit report access attempts with actor, tenant, report/result version, outcome, and time, without recording the URL/token or report contents.

## Supabase security boundaries

- **PostgreSQL:** revoke unnecessary table privileges; enable RLS on exposed tenant-owned tables; use fail-closed policies and composite same-school foreign keys. RLS is defense in depth and does not replace server-side workflow validation.
- **Views:** expose only needed columns and rows; review view security mode and grants. Do not assume base-table RLS protects a view without checking its execution context.
- **Functions/RPCs:** treat every function as an API. Validate `auth.uid()`/verified caller, school membership, permissions, ownership and workflow state. Keep function privileges and search path narrow. Avoid `SECURITY DEFINER` unless a reviewed need exists, with fixed search path and explicit authorization.
- **Storage:** private buckets for student documents, reports, exports and user uploads. Apply `storage.objects` policies separately for each operation; metadata row access does not automatically authorize file access.
- **Authentication:** session is identity evidence, not school authorization. Account and membership status remain separate checks.
- **Service role:** secret/service-role keys bypass RLS. Never put them in browser code, public environment variables, logs or user-facing error output. Prefer user-scoped credentials. If a trusted job requires bypass, isolate the code path, validate an explicit job purpose, constrain the operation, log it, and test it.

## Delegated approval controls

At approval time verify current Principal authority lifecycle, delegate active account and membership, required permission, one matching explicit delegation scope clause, inclusive school-timezone dates, no revocation/invalidation, exact reviewed result version, and actor is not that version's submitter. Delegation revocation and invalidation following Principal account/authority loss are serialized with approval. Such invalidation is terminal; restoring the Principal's account/authority does not revive a grant. A currently authorized Principal must explicitly create a new grant. Record the actual actor, actor capacity, delegation reference, result version and outcome. Do not make delegation automatic or broaden it through combined scopes.

## Audit, privacy and operations

Keep academic history (submitted versions, reviews, approvals, publications, corrections and configuration versions) distinct from editable operational state. Record high-risk security and administrative actions with actor, tenant, action, target, outcome, time and correlation ID; limit sensitive payloads. Restrict audit reads, define retention and export policy, and protect audit records from ordinary update/delete privileges.

Audit event categories must include: sign-in and account recovery/security events; account activation/suspension; membership invitation, activation, role/permission change, suspension and revocation; delegation creation, scope/permission/date change, revocation, expiry and invalidation after Principal authority loss; result submission, review, return, approval authorization outcome (approved/denied), publication, unpublication if later allowed, and correction; report/export generation and sensitive download; platform support/emergency access; security configuration and secret/key administration. Include actor identity/capacity, tenant, target/version, outcome, timestamp, reason where required, and correlation ID. Do not store passwords, tokens, signed URL query strings, or unnecessary student data in event payloads. Approval/status transition and audit write are atomic. Authentication provider events may be retained separately, but must be correlated and access-controlled.

Historical submitted/approved/published academic versions and audit events are immutable to ordinary users. Operational drafts, active memberships and current configuration pointers may change through authorized actions, while their consequential changes are recorded. Define who can read and export audit events, the retention period, legal hold/deletion behavior, and tamper-evidence requirements before pilot.

Before live data, define data classification, retention/deletion/export, incident roles, monitoring, support access, vulnerability reporting, availability objective, recovery point/time targets, and tested restoration. Supabase database backups do not include Storage API object contents, so database and file restoration must be planned together. The selected hosting regions and data locations require legal and operational review; this document makes no compliance claim.

## Open decisions

- Whether and when a future enterprise offering should provide physical per-school database isolation; this is not an initial-release requirement.
- Exact table/API exposure and which non-sensitive read operations, if any, may run directly from the browser.
- Exact configurable session-expiry ranges, reauthentication thresholds, and provider-specific session revocation guarantees.
- Whether storage files require coordinated off-site backup and retention tooling.
- Application/database/storage regions, data residency, vendor terms and subprocessors.
- Availability commitments, incident response times, RPO/RTO, audit retention and support break-glass rules.
- How a Principal's account suspension, deletion, or loss of approval authority is represented and propagated; the approved behavior is that outstanding delegations become invalid.

## Official technical references

These vendor references describe current behavior and should be rechecked during implementation because product documentation can change:

- [Supabase SSR client for Next.js](https://supabase.com/docs/guides/auth/server-side/creating-a-client)
- [Supabase Row Level Security](https://supabase.com/docs/guides/database/postgres/row-level-security)
- [Supabase Storage access control](https://supabase.com/docs/guides/storage/security/access-control)
- [Supabase database backups](https://supabase.com/docs/guides/platform/backups)

