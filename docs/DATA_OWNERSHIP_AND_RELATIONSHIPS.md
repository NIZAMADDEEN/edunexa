# Data Ownership and Relationships

**Status:** Conceptual tenant ownership and referential-integrity rules for Milestone C. This is a design specification, not SQL or implementation evidence.

## Ownership model

Initial release uses a shared PostgreSQL database and logical school-level isolation. A stable, globally unique school identifier is the tenant key. Every tenant-owned record has one owning school, directly or through an unambiguous same-school parent. All relationships between school-owned records must remain inside that tenant.

| Ownership class | Examples | Boundary |
|---|---|---|
| **Platform-owned** | Platform product/module catalog, plan definitions, platform role grants, platform operational/security events, support-access authorizations | No school ownership; does not imply access to school content. Platform Super Admin is a platform authority, not a tenant membership. |
| **School-owned** | School profile/configuration, academic structure, membership/roles, students, guardian links, enrollments, assignments, assessments, grading versions, batches/results, reports, chatbot configuration/content, audit events about school activity | Exactly one `school_id`, either direct or inherited through a parent with an enforceable same-school relationship. |
| **Identity-provider-owned** | Password credentials, MFA factors/secrets, authentication tokens and recovery secrets | Remain in the authentication provider's protected system. Application records only identity references and necessary account/membership lifecycle status. |
| **Externally stored but tenant-owned** | Logos, report PDFs, imports/exports, permitted school files | Storage object must map to one tenant and one owning record. Storage path is not proof of ownership or access. |

## Explicit ownership by domain

| Domain | Ownership rule | Required relationship checks | Sensitive data / access notes |
|---|---|---|---|
| School identity and configuration | The school row is the tenant root. School settings, timezone and brand config belong to one school. | Tenant identifier is stable and unique; school update cannot reassign child records. | Contact and commercial metadata; restrict administrative updates and audit consequential changes. |
| Membership and school permission | Membership belongs to exactly one school and one global identity. Every school role, permission, assignment, and school invitation resolves through that membership. | Inviter/grantor must hold authority in same school; a user cannot self-create a membership or elevate it. | Privilege metadata; immediately re-evaluate status and revoke relevant sessions after suspension/security change. |
| Programmes and academic structures | Programme, period, level, class, arm, subject, offering and grading configuration are owned by one school. | Every parent-child and cross-reference resolves to same school. No reference to another school's subject, class, period, member, scheme or assignment. | Academic configuration. Effective/versioned history retained when used by result history. |
| Students, guardians, enrolments | Student/enrolment belongs to one school. Guardian relationship is a school-scoped authorization link. | Link target student and guardian context belong to same school; any global guardian identity is only an identity reference, never an authorization grant. | Minor/family records; verify guardian link and current state per request. Do not imply cross-school/sibling visibility. |
| Teaching assignments | Assignment belongs to one school and references a same-school active staff membership plus same-school offering/class scope. | Validate membership status, staff permission, period, and assignment on every sensitive operation. | Controls roster and result access; retain effective periods and authorship. |
| Assessments and grading | Assessment plan, component, scheme and version belong to one school. | Referenced offering, component, period, and enrolment are same school and context-compatible. | Result calculations must use exact version; no cross-school scheme reuse. |
| Result batches and versions | Stable batch root, captured context, submission versions, entries, review, approvals, snapshots and publications are all owned by one school. | Same-school checks extend through every join: batch→context, version→batch, entries→enrolment/component, actors→membership, approval→delegation, publication→approval/snapshot. | Highest integrity and student privacy class. Tenant derived from root; never from client-supplied ID alone. |
| Approval delegations | Grant and every clause belong to one school; delegator and delegate are school memberships in that same school. | Scope target batch or tuple dimensions must belong to grant's school. Required permission is scoped; check active account, membership, permission, dates, revocation and Principal authority. | Privileged. Separate immutable grant lifecycle/audit history. One matching grant clause is sufficient; never combine multiple grants. |
| Report templates and artifacts | Template/config and artifact belong to one school; artifact references an authorized snapshot/publication. | Verify object metadata's tenant matches owner record and user authorization at generation and download. | Student reports are sensitive; private storage, fresh checks, short-lived access, audit. |
| Chatbot and future module data | Any future conversation/configuration/content is school-owned and separately entitlement-gated. | Same-school and user/module permission checks; do not use entitlement as data authorization. | No student/result context by default; retention and provider handling unresolved. |
| Audit/security events | School workflow events carry school scope; platform operational events are platform scope. Support-access event references its separate grant. | Event tenant must match target tenant. Actor identity/capacity is captured; ordinary users cannot edit/delete history. | Minimize sensitive payload; restrict query/export; retention and tamper evidence unresolved. |

## Same-school relationship invariants

These invariants should be enforceable in the eventual database design, in addition to server-side authorization and RLS:

1. A tenant-owned child cannot refer to a parent from another school, even if the actor is privileged in both schools.
2. Membership-scoped objects must use the membership's school, not merely the user's global identity. For a user with memberships in schools A and B, an A operation cannot use a B membership or B academic object.
3. A teaching assignment's member, offering, class, subject, period, students and result context must resolve within one school.
4. A result batch root owns its submission versions. Every entry's student/enrolment, assessment component, configuration version, and academic context must be same-school and internally compatible.
5. Approval event actor membership, batch, submission version, and delegation reference must share a tenant. A delegated approval's recorded actor must be the delegate membership on the referenced grant; the grant's Principal must be the recorded delegator.
6. A scope clause must be fully typed: either one exact same-school batch root, or one complete tuple of same-school programme, class and academic session. Do not store unchecked type+ID pairs whose target school is ambiguous.
7. A publication and report artifact must refer to the same-school approved version/snapshot. The storage object must point back to that owning artifact/document and tenant.
8. Audit target and tenant must agree. If a platform event references a school resource, keep the platform event's actor authority and support authorization separately identifiable.
9. A school identifier on a client request is a selector, not authority. Resolve the resource's real tenant and the caller's current membership/permission server-side, then let RLS independently enforce the row boundary.

## Global identity and multi-school membership

One authenticated account may have distinct active or inactive school memberships. Authorization is the intersection of authenticated identity, active membership in the resource's school, granted permission, resource relationship/assignment, academic period, workflow state, and database policy. Selecting a school in the UI changes request context only. Do not merge two memberships' permissions into a cross-tenant permission set.

Whether guardian identities or a real-world student's identity should be shared across schools is unresolved. Until explicit policy exists, model each student's academic record as school-owned and link guardian access explicitly within each school. Any future transfer mechanism must preserve source-school history while preventing destination access to source data by implication.

## Storage ownership and access

- Use private storage for student, result, report, and import/export objects.
- Persist an explicit relation from each object to tenant and owning application record. A folder prefix can support organization but is never the security decision.
- Enforce tenant, owner-record, actor, and operation authorization for object listing, download, upload, overwrite, move/copy, and deletion.
- For reports, re-check current parent-child relationship or staff/student access at each app-mediated download. Signed access is short-lived and minted only after a fresh authorization check. An issued signed URL may remain usable until expiry; do not describe this as immediate revocation.
- Do not put secret tokens, signed URL query strings, report contents, or unnecessary child data in audit records.

## Platform support boundary

Platform administration and school-record access are distinct. Exceptional support access requires an explicit authorization naming an actor and authorizer, school/resource scope, purpose, start and expiry, and required audit. It must not be represented as an ordinary school membership or broad Platform Super Admin permission. The exact break-glass approval and customer-notification process remains unresolved.

## Enforcement layers

The eventual design must use all three layers together:

1. **Server authorization:** current authenticated identity, active account/membership, permission and relationship/state checks for each operation.
2. **Database integrity and RLS:** same-school constraints for relationships and row-level policies for exposed reads/writes. Sensitive state transitions use trusted, narrow server-side operations.
3. **Storage authorization:** private bucket/object policy plus a current application-level check for sensitive reports.

Frontend hiding and client-provided tenant IDs do not satisfy any of these requirements. Automated cross-tenant tests are a release requirement, but no such implementation or test result is claimed by this document.
