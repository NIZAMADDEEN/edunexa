# User Roles and Permissions

Authorization is scoped by school membership unless explicitly identified as a platform operation. Roles are starting templates; each school may receive carefully bounded permission configuration after product discovery. Server checks and RLS both enforce access.

| Role | Typical permissions | Boundaries |
|---|---|---|
| Platform Super Admin | Manage platform operations, tenant lifecycle, subscription support, incident response | Restricted platform privileges; MFA is mandatory. No routine access to school records. Exceptional support access requires explicit authorization, specific purpose and school/resource scope, a time limit, and audit. |
| School owner | School settings, branding, membership administration, module entitlements, broad school oversight | Cannot bypass audit or silently alter published result history |
| School administrator | Student/staff records, academic setup, assignments, operational settings | Access limited to granted school and assigned duties |
| Principal | Oversight, approval of reviewed result versions, school reports; explicitly delegate final approval authority | Approves only the authorized school's exact reviewed version. May explicitly select an active staff account, grant required permission for a defined scope and start/expiry dates, and revoke before expiry. Loss of the Principal's active account status or approval authority terminally invalidates outstanding delegations; restoring status does not revive them, and a currently authorized Principal must create new grants. Delegation is audited; publication remains a separate permission. |
| Examination officer | Assessment setup, result validation, review, return for correction, mark review complete | Cannot modify school ownership/security settings or approve results as Principal; cannot approve a teacher's submission |
| Teacher | Assigned class/subject rosters, result entry and submission, permitted comments | Only assigned students/offerings and active periods; cannot approve their own submitted results |
| Parent/guardian | View linked student's published information and reports; future communications | Verified relationship and school-defined visibility; no access to drafts or other students |
| Student | View own published information and reports | Own record only; no access to drafts, peers, or internal review notes |

## Permission principles

- Deny by default; combine role grants with membership status, resource ownership, assignment, period, and workflow state.
- Separate platform staff from tenant staff; no implicit cross-tenant privileges.
- Require step-up authentication for sensitive administration where supported.
- Onboarding, role changes, invitations, and removals are auditable and take effect promptly.
- A user's multiple roles resolve to the minimum necessary union, with explicit deny/guard rules for protected actions.
- Impersonation, if ever introduced, is disabled by default and requires a visible, time-limited, audited support procedure.

## Result workflow permissions

Standard workflow: assigned teacher enters and submits → Examination Officer reviews and either returns for correction or records review completion → Principal approves the exact reviewed submission, or an explicitly delegated approver acts within a current delegation → authorized publisher publishes the approved snapshot. Delegation does not add an approval stage. The Principal must explicitly select the staff member and define scope clauses plus start and expiry dates; the selected person must have an active account and the required scoped approval permission. Each clause must identify either one stable school-owned result-batch root ID or an exact programme + class + academic-session tuple matching the batch's captured context. A batch ID remains stable across its submission versions; every corrected version requires a new review and approval, and the delegation must still be current and cover that batch. Omitting the batch dimension from a complete tuple covers only batches in that exact tuple; it does not cover another class, programme, or session. Incomplete clauses, implicit parent/child expansion, and Cartesian combinations of separate value lists are invalid. Separate delegations cannot be combined to broaden access. If several delegations independently match, the approver acts under one and that delegation is recorded. Delegation dates are inclusive local calendar dates in the school's configured timezone: authority begins at local midnight on the start date and ends immediately before local midnight on the day after the expiry date. Revocation takes effect when recorded; expiry, revocation, loss of the delegator's active account status, or loss of Principal approval authority invalidates the grant for later approval. A successor must create new grants; prior approvals remain available for accountability. If approval and revocation or Principal status change race, the system serializes both: whichever commits first determines authorization, and both outcomes are audited. Every delegation and approval is audited, including delegator, delegate, scope, validity, revocation/invalidation details, actual approving identity, and whether the actor acted as Principal or delegate. A teacher cannot approve a result they personally submitted, even if delegated. No automatic or unrestricted delegation is permitted. The publisher may be a separately authorized role-holder; who holds that permission is a school policy decision. Changes after submission invalidate the submitted version; post-publication corrections require a new version, reason, renewed review and approval by the Principal or eligible delegated approver, and audit history.

## Authorization matrix to validate

For each action define actor, tenant scope, assignment scope, record state, and audit requirement: view/edit student; configure academic structure; enter/edit/submit score; validate; return; approve; publish/unpublish; export/download report; manage members; view audit; manage subscription/module; exceptional support access. Detailed action-level matrix is a pre-build deliverable.

