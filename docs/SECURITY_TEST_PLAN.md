# Security Test Plan

**Purpose:** Define authorization and operational evidence required before pilot deployment. These are planned tests, not results already achieved.

## Test setup

Create synthetic users and at least two schools (A and B) with disjoint memberships and data. Include a user in both schools, one inactive account, one revoked membership, an assigned and unassigned teacher, a linked and unlinked guardian, student accounts, Principal, Examination Officer, ordinary staff delegate, revoked/expired delegates, and a platform operator. Use synthetic student records only.

Run tests through the deployed application/API using production-equivalent user credentials and RLS. Separately test any privileged background path. Verify denials do not reveal whether a foreign record exists. Test read and write surfaces, not only navigation/UI.

## Authorization test cases

| ID | Test | Required result |
|---|---|---|
| T01 | School A user changes `school_id` to B in URL, body, filter, pagination, search, export or bulk operation | All foreign rows and mutations denied; no sensitive existence disclosure. |
| T02 | User substitutes a School B record ID while using an otherwise valid School A request | Denied by server and RLS. |
| T03 | Insert/update row referencing another school's student, class, subject, membership, submission, report or scope target | Same-school constraint/RLS rejects the relationship. |
| T04 | User belongs to A and B, switches active school, then reuses stale page/action | Each action rechecks membership and resource school; only selected authorized tenant data is returned. |
| T05 | Inactive account, suspended/revoked school membership, expired invitation, or invalid session attempts access | Denied; membership removal takes effect promptly. |
| T06 | Teacher reads roster, enters marks, exports or submits for an unassigned class/subject/period | Denied across UI, API, database and exports. Assigned scope remains limited to permitted period/state. |
| T07 | Parent requests unrelated learner, unlinked sibling, draft result or review note; student requests peer | Denied. Only verified relationship/own published record is accessible. |
| T08 | User self-assigns school role, owner role, Principal authority, approval permission or delegation | Denied and audited. |
| T09 | Principal creates delegation to active same-school staff with exact valid scope | Creation allowed only to authorized Principal; record scope, date/timezone, permission, membership references and audit. |
| T10 | Delegate approves a reviewed result batch matching one delegation clause | Allowed; record actual actor, delegated capacity, exact delegation reference and result version. |
| T11 | Delegate tries result outside batch or programme/class/session tuple; incomplete tuple or omitted scope | Denied. No parent/child inference or broad wildcard. |
| T12 | Multiple grants overlap; no individual grant alone covers a result | Denied; do not merge scopes. If one independently covers it, allow only under that grant and record it. |
| T13 | Delegation is before start, after expiry, revoked, delegate account/membership inactive, or permission absent | Denied; previous valid approval history remains readable only to authorized auditors. |
| T14 | Principal account is suspended/deactivated or Principal approval authority is removed while outstanding delegation exists | Existing delegation becomes invalid for new approval. Successor must explicitly establish a new grant. Historical approval records remain intact. |
| T15 | Teacher who submitted the exact result version attempts direct or delegated approval | Denied, regardless of overlapping roles or another valid delegation. |
| T16 | Approval and revocation requests race, or Principal authority is revoked concurrently with approval | Operations serialize. If approval commits first while authority is valid, it is recorded before revocation/invalidation; if revocation/status change commits first, approval is denied. Invalidation remains terminal after account/authority restoration; a new grant is required. Audit both outcomes. |
| T17 | Approved result edited, published before approval, or approval applied to a different version | Denied; correction requires new version and the full review/approval/publication cycle. |
| T18 | Guess or reuse private report/object key; attempt list/download/upload/update/move/delete under another tenant | Denied for every object operation. Short-lived URL works only within intended expiry and scope. |
| T19 | Repeat a report download after parent-child relationship removal, staff membership/permission revocation, publication withdrawal where supported, or signed-link expiry | Each app-mediated request performs fresh authorization and is denied after access is revoked. Any short-lived signed URL is limited to minimal expiry; it is not long-lived or the sole check. Already-issued URLs may work only until expiry. Visibility of historical superseded reports follows a separately approved product rule. |
| T20 | Inspect client bundle, public environment variables, logs, error output and build artifacts for service-role key | No secret key found. Secret scanning and deployment configuration review pass. |
| T21 | Platform Super Admin accesses school records without explicit support authorization, or attempts access after its time limit | Denied. An authorized exceptional access is limited to the approved purpose and school/resource scope, expires, and is audited. |
| T22 | Upload spoofed, oversized, malicious or active-content file | Reject/quarantine per selected scanning policy; no executable/public content delivery. |
| T23 | Session expires or is revoked while accessing protected page/action | Server denies protected action and does not serve cached authenticated content to another user. |
| T24 | Restore database and object storage from recovery process | Tenant policies, object relations, result versions, audit trail and file checksums remain consistent; restore point and data loss are documented. |
| T25 | Login, recovery, account activation/suspension, membership/role changes, delegation lifecycle, result workflow (including denied approval attempts) and publication, sensitive export, or platform support access occurs | Expected security event is recorded with actor, tenant where applicable, target, outcome, time and correlation reference; event is readable only by authorized audit readers. |
| T26 | Inspect audit records and log payloads for secrets or unnecessary personal data; attempt ordinary update/delete | No password, session token, signed-URL secret or excessive student data is present; ordinary roles cannot alter/delete historical audit records. |
| T27 | Platform Super Admin, School Owner or Principal attempts sign-in or a privileged action without completing MFA | Deny until MFA is satisfied; other staff MFA remains strongly recommended under the approved policy. |
| T28 | Session reaches configured expiry, or account is suspended / password, recovery channel or MFA changes | Expired/revoked sessions cannot access protected content or perform actions; sensitive account changes revoke affected sessions. |
| T29 | Account recovery requested for known and unknown identities; recovery link reused or expired | Responses do not disclose account existence; only verified, time-limited, single-use recovery succeeds; recovery revokes existing sessions and is audited. |
| T30 | Result batch receives a correction submission version | Stable school-owned batch ID remains unchanged when academic context is unchanged; each version has a frozen entry collection and distinct review/approval/publication history. No version or batch reference can be reused across schools. |
| T31 | Delegate has an exact result-batch scope and a correction version is submitted | Stable batch scope may cover that root only while the delegation remains valid; the correction version still requires its own review and approval. No other batch is covered. |

## Required evidence before pilot

- Reviewed tenant/role/action matrix and RLS policy inventory.
- Passing multi-tenant database tests for all exposed tables, views, RPCs and storage actions.
- Passing server/API tests for membership, assignment, parent/student links, delegated approval, self-approval denial and all lifecycle races.
- No service key in browser/build/logs; secret and dependency review completed.
- Before pilot, implementation must verify MFA enrollment/enforcement for required roles, configurable session expiry, session revocation, and secure recovery. This documentation is not evidence that these controls are implemented or tested.
- Private report/download access verified at each app-mediated request for linked parents, students and authorized staff; expiry and revocation behavior tested. Long-lived signed URLs are not accepted as the sole control.
- Successful backup/restore rehearsal covering database and file objects; approved RPO/RTO and incident owner.
- Monitoring and alert response defined for account/admin changes, cross-tenant denials, exports, delegation and result publication.
- Privacy and operational review completed before any real student records are loaded.

## Severity and failure handling

Any cross-tenant data access, unauthorized role/approval, self-approval, service-key disclosure, or public student report exposure is a release blocker. Record test identity, tenant, operation, expected/actual result, evidence, defect owner, fix version, and retest outcome. Do not waive a failed isolation test for pilot.

