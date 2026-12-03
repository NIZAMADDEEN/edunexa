# Tenant Isolation Specification

## Purpose and boundary

**Confirmed initial-release decision:** Use one shared PostgreSQL database with logical school-level tenant isolation. Every school is a separate authorization boundary. A unique, stable `schools.id` is the tenant identifier; it must not be reused or changed through ordinary operations. Future physical per-school database isolation may be considered as an enterprise option, but is not part of the first release.

## Tenant identification

- `schools.id` is the globally unique, stable tenant key. Enforce uniqueness and non-reuse; keep it immutable after creation except through a controlled exceptional process that does not reassign it to another school.
- The authenticated user's active school selection is navigation context only.
- A request may name a school or resource ID, but the server resolves the resource's persisted `school_id` and checks current membership and permission.
- Never trust a request parameter, URL, browser storage, custom profile field, or school name as proof of tenant membership.
- For parent/student records, scope is determined by a verified school-scoped guardian/student relationship and the school owning the academic record.

## Identity and membership relationship

One Auth identity can have multiple school memberships. Each membership has its own lifecycle and school-scoped role/permission grants. A global account suspension blocks all school sessions/actions; suspension or revocation of one membership blocks that school but need not silently change other memberships. Role or membership changes take effect in current authorization checks; stale UI and stale claims do not preserve access.

Platform Super Admin identity and privileges are separate from school membership. Platform operations do not create an implicit school membership or routine access to tenant rows. Exceptional support access must be explicitly authorized, purpose- and tenant-scoped, time-limited, and audited.

## Tenant ownership

Every school-owned table must have a non-null `school_id`, or a rigorously documented parent reference whose same-school ownership is database-enforced and tested. Add school scope to join, audit, delegation, report, and result tables. For public/global reference data, document why it is not tenant-owned and prevent tenant-specific values from being mixed into it.

All relationships between school-owned records must enforce same-school linkage using composite tenant keys/foreign keys or equivalent constraints. Examples include:

- Student ↔ enrolment ↔ programme/class/arm/period.
- Teacher membership ↔ teaching assignment ↔ subject offering.
- Assessment plan ↔ offering/period/configuration version.
- Result entry ↔ enrolment/component/submission/batch.
- Result snapshot/publication ↔ approved submission and report artifact.
- Delegation ↔ delegator membership, delegate membership, scope references and approval event.

Application checks alone are not sufficient to prevent cross-school relationships.

## Application access rules

For each operation: authenticate; check global account status; resolve active membership for the resource tenant; check action permission; verify relationship/assignment and workflow state; validate inputs; perform a tenant-scoped transaction; record audit. Do not fetch by untrusted ID and then rely on a UI filter. Queries, mutation predicates, search, aggregation, bulk import, exports, background tasks and report generation must preserve tenant scope.

## Database enforcement

- Enable RLS on every exposed tenant-owned table; policy uses authenticated identity and current membership/permission data and fails closed if missing or ambiguous.
- Use grants as well as policies: a row policy does not grant table privileges by itself.
- Constrain inserts/updates so `school_id` cannot be changed to another tenant and referenced rows share the same school.
- Keep sensitive domain tables out of broadly exposed schemas where possible; expose narrow views/RPCs only after access review.
- Test with at least two schools and users who are members of one, both, neither, and whose membership was revoked.

## Storage and report files

Use private buckets. Object metadata or a server-controlled relation must map each file to a school and its owning document/student/report. Object paths may include a tenant prefix for organization, but path text is not authorization. Policies must cover select/download, list, insert/upload, update/overwrite, move/copy, delete, and signed URL creation. Verify both the object and referenced database entity belong to the caller's school. For each sensitive report download, perform a fresh server-side check of the current parent-child relationship or staff membership/permission and academic scope. Prefer an authenticated application endpoint that checks and streams the file. If a short-lived signed URL is used, mint it only after the fresh check; do not rely on a long-lived URL as the sole control. App-mediated access can be denied immediately after revocation; an already-issued signed URL may remain usable until expiry. Audit allowed and denied sensitive report access without logging signed URL secrets. Reports and exports must not be placed in public buckets or served from guessable permanent URLs.

## School branding

Logos and brand assets are school-owned objects. Validate upload type/size and keep them private unless a public-facing school page explicitly requires a separate public asset. Branding must not give a school the ability to reference or overwrite another school's logo/template. Generated report templates and PDFs inherit the tenant of the source school and result snapshot.

## Cross-tenant denial requirements

The server and database must both deny read/write attempts when an authenticated user changes the school ID, substitutes a foreign record ID, creates a cross-school foreign key, queries a join/search/export path, invokes an RPC, or requests a file for another tenant. Return minimal errors that do not confirm sensitive record existence.

## Future enterprise option

Physical per-school database isolation is not part of the initial release. It may be evaluated later as an enterprise option while preserving the same tenant ownership and authorization model within each deployment.

