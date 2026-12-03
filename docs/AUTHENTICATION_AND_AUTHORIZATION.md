# Authentication and Authorization

**Status:** Approved security policy and proposed controls. Requirements in this document are targets; they are not evidence of implemented or tested features.

## Authentication model

Supabase Auth is the proposed identity provider. Authentication proves the account identity; it does not prove school membership, role, student/guardian relationship, teaching assignment, or approval authority.

### Registration and invitation

- Independent school owner registration creates an account and a school only after required verification; school creation and initial owner membership must be consistent and auditable.
- Staff, parent/guardian and student access should be invitation or verified-link driven by an authorized school process; do not let a user self-assign to a school or learner.
- Invitation is single-use, time-limited, school-bound, and bound to the intended email/contact/account and proposed permission scope. Store a verifier/hash rather than a reusable raw token where supported.
- Avoid account enumeration in sign-in, invitation redemption and recovery messages.
- The exact identity verification and guardian relationship verification methods remain open pending school and privacy review.

### Account lifecycle and sessions

Proposed global account states: pending verification, active, suspended/disabled, closed. Proposed membership states: invited, active, suspended, revoked. Global suspension blocks all school access; membership suspension/revocation blocks only that school. Reinstatement and recovery require verified, auditable administrative actions.

Use the current Supabase SSR session pattern for the selected Next.js version. Validate session server-side on each protected request; refresh/revoke through supported Auth flows. Use secure cookie settings and prevent authenticated responses from being shared-cached.

### Approved MFA and session policy

- MFA is mandatory for every Platform Super Admin, School Owner, and Principal account.
- MFA is strongly recommended for other staff. Define an enforcement or exception policy before pilot; do not imply it is mandatory for those roles today.
- Session expiry is configurable. Set a platform-defined baseline and an approved configuration range; exact duration values and whether school owners can choose shorter durations remain unresolved. A school setting must not weaken any platform security minimum.
- Revoke affected sessions after global account suspension, school membership suspension/revocation, password or recovery changes, credential/MFA reset, or other security-sensitive account changes. Revalidate account and membership state on protected requests, even if a token has not expired.
- Require reauthentication/step-up for high-impact actions such as changing privileged roles, managing delegations, approving/publishing results, and sensitive exports; exact triggers and timeout remain to be set.

These are approved policy requirements and proposed operational controls. MFA enrollment, enforcement, session configuration, and session revocation have not been implemented or tested by this documentation work.

### Secure account recovery

Require a verified recovery channel, single-use time-limited recovery challenge, generic responses that do not disclose whether an account exists, rate limits, and notification of completed security-sensitive recovery. Do not expose or log recovery tokens. After password, recovery-channel, or MFA reset, revoke existing sessions and require fresh authentication. Provide a secure recovery path for mandatory-MFA administrators that does not silently bypass MFA; recovery approval and any exceptional override must be attributable and audited. Exact identity-proofing and recovery support procedures require operational validation.

## School membership lifecycle

An account can belong to multiple schools with different roles. Each membership has one `school_id`, user identity, state, invitation/activation dates, and audit history. Enforce unique membership per user/school unless a future approved model needs history rows separate from current membership. On membership removal, deny subsequent requests promptly, revoke related invitations/sessions as appropriate, and retain attribution/audit history. Selecting another school changes context only after membership is revalidated.

## Authorization evaluation

For a request, evaluate in order:

1. Valid authenticated identity and active global account.
2. Active membership in the school that owns the resource.
3. Permission for the requested action under that school membership.
4. Resource relationship: teaching assignment, guardian link, own student record, delegation or administrative responsibility.
5. Academic period and workflow state.
6. Database RLS, constraints and storage object policy as independent enforcement.

Default deny. Resolve permissions on the server from trusted records. Do not treat UI visibility, request user IDs, school selectors, auth user metadata, or role values supplied by the browser as authorization.

## Role and resource boundaries

| Actor | Authorized scope (proposed within approved roles) | Key denial rules |
|---|---|---|
| Platform Super Admin | Platform tenant lifecycle, service health and support metadata | MFA mandatory. No routine student/result access; no implicit bypass of tenant rules. Exceptional support access requires explicit authorization, purpose and tenant/resource scope, time limit, reason, and audit record. |
| School owner | School settings, membership administration and broad school configuration within own tenant | No other school; no silent editing/deletion of published result history. |
| School administrator | Student/staff administration and academic setup as granted | Only own school and granted actions; no automatic result approval. |
| Principal | Oversight and final approval of reviewed result versions; may create/revoke scoped delegations | Only own school and exact reviewed version. Cannot approve a version they submitted as Teacher. |
| Examination Officer | Configure/coordinate assessments, inspect submissions, return or mark review complete | Review completion is not final approval; no Principal approval by role inference. |
| Teacher | Assigned class/subject rosters and result entry/submission for active periods | No unassigned roster/results; cannot approve a result they personally submitted, including as delegate. |
| Delegated approver (temporary permission, not permanent role) | Final approval only for a Principal-created active grant whose scope matches | Requires active account/membership/permission and valid grant; no authority outside it; cannot approve own submission. Principal loss of active account status or approval authority invalidates outstanding grants. |
| Parent/guardian | Published records for a verified linked learner, limited to school-approved visibility | No drafts, review notes, unrelated students, or sibling access by inference. |
| Student | Own published records only, after verified school link | No peers, drafts, or internal review content. |

## Delegated approval authorization

Use the scope clause model in `RESULT_APPROVAL_WORKFLOW.md`. At each attempted approval, validate the Principal's current active account and approval authority; if either has been lost, invalidate their outstanding delegations. Invalidation is terminal: later restoration of that Principal's account or authority does not revive the grant. Verify delegate active account, active same-school membership, required permission, date boundaries in the school's timezone, not revoked, result batch tenant and exact scope, exact reviewed version, and delegate is not the submitter. A successor or restored Principal must explicitly create a new grant. Keep old grant and approval events for accountability; do not rewrite prior approvals.

Serialize grant revocation, Principal authority/account status changes, expiry checks and approval. Record the actual actor and capacity. A successful or denied request cannot be authorized by combining scope selectors from separate grants.

## Platform support boundary

Platform staff normally use tenant-safe operational metadata. Any exceptional school-record access must be an explicit separate capability with named authorizer, customer/incident purpose, narrow tenant/resource scope, start/end time, reason, and mandatory audit trail. It must not be a general-purpose role permission or bypass of all school controls. The exact break-glass approval process and customer notification policy remain open. Do not use casual impersonation or shared admin accounts.

## Sensitive student report downloads

At each download request, re-check current identity and account status, then:

- For a parent/guardian, verify the active, school-scoped relationship to the learner and that the requested report is published and visible to that relationship.
- For staff, verify active school membership, report/download permission, academic assignment or administrative scope, and report ownership.
- For a student, verify the authenticated student-to-record link and published visibility.

Prefer a server-mediated authenticated download that performs a fresh check before streaming the private object. If a short-lived signed URL is used, mint it only after fresh authorization and use a minimal expiry. Do not rely on long-lived signed URLs alone. Revocation prevents subsequent app-mediated downloads immediately; an already issued signed URL remains a temporary bearer capability until it expires. Audit both allowed and denied sensitive report access with actor, school, report/result version, time and outcome, without logging the URL/token or report contents.

