# Row Level Security Policy Design

**Purpose:** Define expected policy behavior for later SQL design. This document contains no executable SQL and is not a migration.

## Core policy model

For each exposed table, configure database grants and RLS together. A request must have a verified Supabase Auth identity. Tenant policies resolve the caller's current active school membership and required permission from trusted database records; they do not trust a client-provided `school_id`, role, assignment, or delegation claim. Missing identity, membership, policy row, or resource relationship means deny.

RLS protects row access but does not replace server-side validation of business transitions, score rules, or approval lifecycle. Use both. Keep tenant-sensitive data in schemas/tables not broadly exposed by the Data API unless needed.

## Policy classes

| Data class | Read expectation | Write expectation |
|---|---|---|
| School and branding | Active school members see allowed settings; selected public branding only through explicit public surface | Owner/admin permissions for own school; school ID immutable through ordinary client operations |
| Memberships and roles | User sees own memberships and minimal colleague identity needed for work | Principal/owner/admin according to role policy; cannot self-grant or create cross-school membership |
| Academic structures/configuration | Members with academic role; scope to own school | Explicit configuration permission; immutable version once used by submitted results |
| Student/enrolment/guardian links | Teachers only assigned rosters; parent/student verified own links; admins per school permission | Authorized staff only; same-school relationships enforced |
| Teaching assignments | Teacher sees own assignments; administrators see assigned school scope | Authorized admin; assignment effective dates and membership validated |
| Result batch roots and context | School-scoped readers permitted by role/assignment and batch academic context | Stable `result_batch_id` is tenant-owned; context references same-school programme/class/subject/period rows where applicable; no cross-school or client-chosen context |
| Draft assessment entries | Assigned teacher and authorized reviewers per current workflow state | Assigned teacher may edit own permitted draft scope; cross-school, unassigned, submitted-version edits denied |
| Batch submissions/reviews/approvals | Only actors authorized for that school, stable batch, version and workflow stage | Server-controlled state transitions; immutable submitted entry collection per version; approval event ties actor/capacity/delegation to exact version |
| Audit and security events | Restricted audit readers; user may see only permitted own-event views if product approves | Append through trusted transactional operations; ordinary update/delete denied |
| Reports and exports metadata | Same visibility as authorized result snapshot/document | Create only from authorized approved/published snapshot; tenant and version immutable |

## Operation rules

- **SELECT:** row must belong to an active tenant membership and the caller's resource scope. Parents/students require verified relationship and published state. Teachers require current assignment/period access.
- **INSERT:** check the caller may create that entity in that school; force/validate `school_id` from trusted context; verify every referenced row is in the same school. Do not permit account users to create their own elevated role, delegation, approval, or audit rows.
- **UPDATE:** require action permission, ownership, state precondition, and unchanged tenant ownership. Restrict fields where a broad update policy could alter `school_id`, submitter, approver, or version references. Sensitive transitions use atomic server operations.
- **DELETE:** default deny for academic, audit, membership, result, and published document history. Use an approved archive/retention process instead of ordinary delete.
- **Bulk/import/export:** authorize the whole operation and every row; reject mixed-tenant batches; audit source, actor, scope and outcome without logging student details unnecessarily.

## Views and functions/RPCs

Treat each view/RPC as a separately exposed endpoint. Review owner/invoker security behavior, underlying grants, and whether RLS still applies. Prefer invoker-safe views where supported by the selected PostgreSQL version. A function must derive the caller from verified auth context, validate membership/permission and record ownership itself, and avoid trusting caller-supplied actor IDs. If `SECURITY DEFINER` is required, isolate it in a non-exposed schema, use a fixed `search_path`, grant execute narrowly, minimize owner privileges, and test bypass behavior. Never let a generic RPC accept arbitrary tenant IDs and return rows based only on them.

Result approval/revocation functions should lock or otherwise serialize the exact delegation, stable result-batch root, and submission-version records and coordinate with Principal account/authority changes. Re-evaluate current account/Principal authority/delegate membership/permission/scope/dates, reject self-approval, and commit state transition plus approval/audit event together. Principal-loss invalidation is terminal; restoring authority must not reactivate old grants.

## Supabase Storage

Storage has its own RLS policies on `storage.objects`; table policies do not automatically authorize object access. Use private buckets. For select/download, list, insert, update/upsert, move/copy and delete, verify user, tenant, object owner relation and requested action. The object path can help locate the school but is never the security check. For sensitive reports, prefer an authenticated app-mediated download that performs a fresh parent-child or staff permission/scope check on every request. Signed URL creation is itself an authorization-sensitive operation and should occur only after server-side checks; links must be short-lived and cannot be the only authorization mechanism. Public buckets are prohibited for student/result/report files.

## Service-role and platform access

Supabase service/secret keys bypass RLS. Do not use them for ordinary user requests or expose them to a browser. If a background task requires bypass, use a separate server-side entry point with narrow job authorization, explicit tenant/resource IDs from trusted input, independent validation, audit and alerts. Test that user-controlled requests cannot route into that bypass. Platform Super Admin does not equal database `BYPASSRLS`.

## Testing and review checklist

- RLS enabled and grants reviewed for every exposed relation.
- Policy matrix covers authenticated, anonymous, inactive user, one-school member, multi-school member, revoked member, assigned/unassigned teacher, linked/unlinked guardian and student, Principal, delegate, and platform staff.
- Same-school foreign-key constraints block cross-tenant insert/update relationships.
- Views, functions, triggers, RPCs, policies with helper functions, and Storage operations receive separate tests.
- RLS results are verified through the same API/credentials used in production, not only as table owner.
- No secret key is used in user-scoped tests; privileged tasks have isolated tests and explicit audit expectations.

## Official reference

See the current [Supabase RLS guide](https://supabase.com/docs/guides/database/postgres/row-level-security) and [Storage access-control guide](https://supabase.com/docs/guides/storage/security/access-control). Both must be rechecked when selecting the implementation versions.

