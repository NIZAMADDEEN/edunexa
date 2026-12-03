# Tenant Ownership and RLS Mapping

**Status:** Proposed policy mapping for later database/security review. It contains no executable policy and does not claim implementation or testing.

## Enforcement layers

1. **Database integrity:** non-null immutable `school_id`; same-school composite FK or equivalent for every tenant relationship; constrained scope/status shape; grants and RLS both configured. Constraints reject cross-school references even when an application check is missed.
2. **RLS:** limits rows accessible under the verified Supabase Auth identity and current school membership/permission. Fail closed when identity, membership, permission or owner path is missing. RLS does not provide table grants by itself.
3. **Server authorization:** on each operation resolve persisted resource tenant, active global account, current membership, permission, assignment/guardian/student relationship, academic scope and workflow state. Never trust client-supplied school, actor, role or delegation claims.
4. **Storage:** private bucket policies separately check object, school and owning record. A path prefix is organization only, never proof of authorization.

The school selected in the UI is navigation context. Platform Super Admin is not a school membership and does not imply access to school records. Support access is separately authorized, tenant/resource scoped, purpose-bound, time-limited and audited.

## School-owned table policy map

Abbreviations: **Owner path** = how school ownership is resolved; **Membership** = active same-school membership and permission; **Relationship** = additional resource/workflow check. Operations are high-level proposed policy classes; exact role-permission combinations remain subject to `USER_ROLES_AND_PERMISSIONS.md` and server policy.

| Tables | Owner path / cross-school prevention | Read policy | Create/update/delete policy |
|---|---|---|---|
| `school_profile_versions`, `school_brand_versions`, `school_entitlements`, `school_module_configurations` | Direct required `school_id`; composite FKs to school, entitlement, module and membership; brand storage owner must share school | Active members only for fields allowed by role; commercial entitlements restricted to owners/admins | School owner/admin permission for profile/brand/module; platform billing process for entitlement transitions. No ordinary delete of referenced versions/assets. |
| `storage_objects` | Direct `school_id`, typed owner relation and same-school owner; storage object's tenant must match metadata row | Authorized owner-scope readers only; public brand exposure requires separate explicit surface | Server upload/replace/delete authorization plus private Storage RLS; no cross-school move/copy; preserve report evidence. |
| `school_memberships`, `school_roles`, `school_role_permissions`, `membership_role_assignments`, `school_invitations` | Direct tenant plus same-school identity/role/member refs; composite uniqueness prevents linking another tenant | User sees own memberships; authorized owner/admin/Principal sees minimum colleague data needed | Authorized membership/role administration; no self elevation; invite redemption is single-use and school-bound; revoke/suspend not delete. Privilege transitions audited and relevant sessions revoked. |
| `programmes`, `academic_sessions`, `academic_periods`, `academic_levels`, `school_classes`, `class_programme_contexts`, `class_arms`, `subjects`, `subject_offerings` | Direct school owner; all academic refs same-school; class/programme valid association requires `ClassProgrammeContext` | Academic setup readers in own tenant | Authorized school academic configuration permission; updates cannot rewrite submitted context/config provenance. No fixed programme/class taxonomy. |
| `students`, `enrolments` | Direct school; enrolment-to-student/programme/session/period/context/arm same-school; student identity not Auth identity | Admins with student permission; teachers only assigned roster/scope; guardian/student only explicitly linked/published subset | Authorized student administration; placement changes append history; ordinary delete denied. |
| `school_guardian_profiles`, `student_guardian_links`, `guardian_link_verification_events` | Direct school; link joins same-school student and guardian; identity ref alone grants no access | Guardian sees only verified active linked learner; staff sees per permitted duty; verification evidence tightly restricted | Authorized relationship verification/revocation; sibling links separate; audit every verification/status transition. Evidence scope remains open. |
| `student_account_links` | Direct school; same-school student and membership | Linked student membership sees own learner row; linkage administration restricted | Authorized verified account-link action; requires Student permission; revoke access without deleting academic history. Active cardinality open. |
| `teaching_assignments` | Direct school; membership and subject offering same school | Teacher sees own assignments; authorized admin sees relevant staff scope | Authorized administrator; effective dates and teacher permission validated. History preserved after reassignment. |
| `assessment_configuration_versions`, `assessment_components`, `grading_configuration_versions`, `grade_bands`, `assessment_plans` | Direct school; versions, children, offering and plan refs same school | Academic/examination roles within school | Config permission; before use editable by lifecycle, after submitted use immutable/new version. Evaluation of config semantics server-side. |
| `result_batches`, `result_batch_contexts`, `result_batch_assessment_plans` | Direct school; root/context/all context dimensions and plans same school; stable root cannot migrate | School academic roles within assigned scope; teacher/reviewer/Principal roles restricted by assignment and workflow | Authorized batch/academic operation; context edit Decision A guard (active matching grants block until explicit Principal revocation); after submission immutable. Context shape according to school-validated batch type. |
| `result_drafts`, `draft_result_entries` | Direct school; root/draft/student/enrolment/component/member refs same school | Creator/assigned teachers and authorized reviewers as needed; draft scope checked against current assignment | Assigned teacher or authorized editor before submission only; validate component/enrolment/student context; no cross-school IDs; mutable draft only. |
| `result_submission_versions`, `submission_result_entries`, `submission_configuration_references`, `result_snapshots` | Direct school; immutable version, entries, student/enrolment, exact config and batch references same school | Staff authorized for exact academic/result scope; parent/student only after valid publication and own relationship | Created by authorized submit operation; no ordinary update/delete after submit. Snapshot produced from pinned scheme; no silent recalculation. |
| `result_review_events` | Direct school and exact submission version; actor same-school membership | Examination Officer/Principal and restricted audit readers | Only authorized Examination Officer action for exact version; append event; no score mutation. |
| `result_approval_delegations`, `delegation_scope_clauses` | Direct school; delegator/delegate, permission, batch or tuple targets same school; tuple validated through ClassProgrammeContext | Principal/authorized governance roles; delegate can view grants relevant to them as policy allows | Principal explicitly creates/revokes; require active Principal and selected active staff/permission. Scope clause is exactly exact root OR complete tuple. Dates/revocation/state checked server-side. No automatic grant/revocation. |
| `result_approval_events` | Direct school; exact version and actor same school; optional single grant same school | School roles permitted to see approval history; parents/students see only approved published result, not internal evidence | Principal directly or eligible delegate under exactly one matching active grant; teacher submitter forbidden; serialize approval with revocation; record actual identity/capacity/grant. Domain event and audit atomic. |
| `result_publications`, `publication_status_events` | Direct school; publication references exact approved version/event; status event same school | Staff per results permission; parent/student only currently accessible publication for exact linked student | Authorized publisher only after approval; invalidation/withdrawal restricts normal access while retaining historical/audit access. Family notification and exception process open. |
| `report_template_versions`, `report_artifacts` | Direct school; template, brand, snapshot, student, publication and storage object same school | Staff permitted by class/subject/result scope; parent requires verified guardian link; student requires own active link; published visibility applies | Generate only from approved/published snapshot under permission. At download time freshly recheck current guardian-child relation or staff membership/permission and academic scope; short-lived delivery, audit allowed/denied access. |
| `school_audit_events` | Direct `school_id`; actor membership same school; target school must match if resolved | Restricted audit/security readers; user's own-event view only if product approves | Trusted server/domain writes append-only; ordinary update/delete denied. Minimize student detail; target registry/typed FK remains open. |

The school-owned relation list above includes all tenant tables proposed in `LOGICAL_TABLE_CATALOG.md`. **Platform-owned** `platform_identities`, `permission_definitions`, `module_catalog`, `platform_role_grants`, `platform_support_authorizations` and `platform_audit_events` use separate platform policy and do not inherit school access. They require their own least-privilege grants/RLS review. A platform role does not confer `BYPASSRLS` or routine student/result access.

## Parent/student and report authorization

- A guardian identity alone is insufficient. Require active authenticated identity, active school membership/access model, verified active `student_guardian_links` row for the specific child, current publication visibility and applicable school scope.
- A student account link must identify the student's own academic record and active Student permission.
- Staff access must check current same-school membership, permission, teaching/administrative assignment and current workflow/publication status.
- Re-run these checks at report download, not only generation or link creation. Prefer authenticated application-mediated streaming. If signed URL delivery is used, mint after the fresh check and keep short-lived; revocation can immediately deny app-mediated requests, but an issued URL may remain usable until expiry. Audit both allowed and denied sensitive report accesses without storing URL secrets.

## Delegation authorization evaluation

For a delegated approval candidate, server-side checks should resolve in one serialized operation:

1. Auth identity and global account active.
2. Result root and immutable submission version belong to the same school; version is review-complete and is the exact version being approved.
3. Actor has active same-school membership and required approval permission; delegated account is active.
4. Grant was explicitly made by a Principal, and delegator account/membership/Principal authority remains valid; no revocation/invalidation has committed.
5. Current instant is within the captured timezone's resolved inclusive-start/exclusive-end interval.
6. One scope clause within that grant matches independently: exact stable root OR complete programme/class/session tuple. Tuple references `SchoolClass` by `class_id` and valid programme/class association. No omitted dimension, wildcard, scope union or cross-grant inference.
7. Actor is not the teacher who submitted this exact version.
8. Record actual actor/capacity/grant and audit outcome atomically with approval. If overlapping grants independently match, select one and record it; do not synthesize broader access.

Direct Principal approval uses Principal capacity and no delegation reference. Expired/revoked/inactivated grants are denied. Delegation cannot add approval stages or unrestricted role permission.

## Platform support boundary and authentication

Platform Super Admin MFA is mandatory, as is MFA for School Owners and Principals; strongly recommend MFA to other staff. Sessions expire under a configurable policy and affected sessions are revoked after suspension or security-sensitive account changes. Account recovery uses verified, time-limited, single-use challenges, rate limiting, generic responses, notifications and auditable recovery. These are approved/proposed security policy requirements; no enrollment, session or recovery feature is claimed implemented.

Exceptional support requires explicit purpose/resource scope, authorization by an appropriate actor, time limit, least privilege and mandatory audit of every sensitive action. Exact authorizer/notice procedures remain open. Privileged service credentials that bypass RLS are not used for ordinary user access and are never exposed to clients.

## Required future verification coverage

Before implementation release, automated security tests should cover two or more schools; members of one/both/neither; revoked and suspended memberships; guessed foreign IDs; cross-school insert/update links; teacher assignment boundaries; verified/unverified guardian links; students; batch/version scope; overlapping/expired/revoked delegations; teacher self-approval; approval/revocation race; invalid publication; report download after relationship/permission revocation; storage list/upload/copy/delete; platform role vs support grant; and privileged service paths. This is a test plan, not evidence those tests exist or pass.
