# Threat Model

**Status:** Initial qualitative model. Likelihood and residual risk must be assessed with the implemented design and operational environment. No legal compliance conclusions are made here.

## Assets

- Student and guardian identity/contact data; enrolments and academic history.
- Assessment entries, grading configurations, submitted result batches, approvals and reports.
- School memberships, roles, permissions, approval delegations and school branding.
- Auth sessions, reset/invitation tokens, service credentials, storage files and audit records.
- Availability and recoverability of the platform and school data.

## Trust boundaries

Browser/device; Next.js server; Supabase Auth; exposed PostgreSQL/Data API; private Storage; trusted background/service-role operations; platform support; third-party hosting and operational providers.

## Threat register

| Threat | Asset / attack surface | Potential impact | Main mitigations |
|---|---|---|---|
| Cross-tenant read or write | Tables, joins, search, exports, functions, Storage | Exposure or alteration of another school's student/results data | Mandatory tenant ownership, same-school FKs, RLS on exposed tables, server membership checks, tenant-isolation tests across all paths |
| Manipulated school/resource identifiers (IDOR) | URLs, request bodies, RPC arguments, batch/report IDs | Unauthorized access despite hidden UI controls | Derive tenant from stored resource; authorize requested action and resource; fail closed on mismatch; test guessed IDs |
| Privilege escalation or stale role | Membership/role changes, client metadata, session claims | User gains school admin, approval or platform powers | Current server/database permission lookup, least privilege, auditable role changes, revoke sessions/access on account/member changes, no client-trusted role claims |
| Unauthorized or self result approval | Approval endpoint/state transition, delegation grants | Incorrect or fraudulent published grades | Exact version and state checks; active Principal/delegate checks; scope/date/revocation checks; immutable approval event; reject submitter-as-approver; concurrency control |
| Delegation misuse or expiry race | Delegation management and approval transaction | Approval outside scope or after expiry/revocation/Principal authority loss | Explicit scoped clauses; one grant must independently match; expiry/timezone boundaries; Principal lifecycle invalidates grants; serialize approval/revocation/status change; audit outcomes |
| Account takeover | Password reset, weak credentials, session theft, phishing | Child data exposure, grade changes or role abuse | Supabase Auth recovery controls, secure session handling, mandatory MFA for Platform Super Admins, School Owners and Principals, strongly recommended MFA for other staff, rate limits, session revocation and alerts |
| Parent accesses another learner | Guardian/student mapping, sibling/portal queries | Child privacy breach | Verified school-scoped relationship; default own/linked records only; no guessed student IDs; test parent with multiple unrelated learners/tenants |
| Teacher accesses unassigned class | Roster/result queries and exports | Privacy breach or unauthorized marks entry | Current active teaching assignment and period checks server-side and in RLS; assignment scope tests |
| Insecure report/download link | Storage object URLs, signed links, exports | Unauthorized report disclosure or long-lived access | Fresh parent-child/staff/student authorization on each app-mediated download; private bucket and RLS; short-lived links only after check; no public reports; audit access; test after relationship/permission revocation |
| Exposed service-role or deployment credential | Environment config, source bundles, logs, CI | RLS bypass and broad database/file access | Server-only secret store; least privilege; secret scanning; no `NEXT_PUBLIC_` service secret; restricted operators and rotation; test build/log outputs |
| Platform Super Admin overreach | Support console, database operations, impersonation | Cross-school sensitive access without need or trace | Separate platform role; no routine student record access; purpose-bound approval, time limit, reason, customer visibility where feasible, audit and review |
| Malicious file upload | Logo/import/document upload path | Malware, stored XSS, resource exhaustion, data leakage | Size/type allow-list, content validation/re-encoding where appropriate, quarantine/scanning decision, safe download headers, private bucket, rate limits |
| RLS bypass through view/function | Views, RPCs, triggers, privileged function owner | Hidden broad access path despite table policies | Inventory and review grants/security mode, fixed search path, caller authorization, minimal privileges, dedicated tests for each function/view |
| Data loss or inconsistent recovery | Database and Storage backups/restores | Lost grades/reports or DB metadata that references missing files | Set RPO/RTO; coordinate DB and object recovery; restore rehearsals; versioned result/audit exports under protected policy |
| Sensitive data in telemetry | Logs, analytics, error reporting | Unintended disclosure to staff/vendors | Data minimization, redaction, tenant-scoped access, retention, safe error messages and log review |

## Abuse cases to walk through

1. Teacher changes `school_id` and submits another school's result.
2. Parent changes learner ID in a report URL or reuses a signed link after relationship removal.
3. Delegate approves a result outside the selected scope, after expiry, after revocation, or after the delegating Principal loses authority.
4. Teacher attempts to approve their own batch through a different account role or delegate grant.
5. A user discovers a report object key and calls Storage directly, bypassing the application UI.
6. A support operator uses a service key to inspect student data without a ticket or approved purpose.
7. A public-facing server action accepts a forged user ID or stale school-membership claim.

## Residual risks and validation

RLS bugs, compromised privileged accounts, provider incidents, offline-device exposure, and policy misconfiguration remain possible. Assess likelihood/impact after design and before pilot. Verify mitigations through `SECURITY_TEST_PLAN.md`, restore rehearsals, access reviews, and incident exercises. Do not put identifiable student records into test fixtures unless a separately approved data process allows it.

