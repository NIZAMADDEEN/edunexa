# User Roles and Permissions

Authorization is scoped by school membership unless explicitly identified as a platform operation. Roles are starting templates; each school may receive carefully bounded permission configuration after product discovery. Server checks and RLS both enforce access.

| Role | Typical permissions | Boundaries |
|---|---|---|
| Platform administrator | Manage platform operations, tenant lifecycle, subscription support, incident response | No routine access to student records; any exceptional support access must be approved, time-limited, justified, and audited |
| School owner | School settings, branding, membership administration, module entitlements, broad school oversight | Cannot bypass audit or silently alter published result history |
| School administrator | Student/staff records, academic setup, assignments, operational settings | Access limited to granted school and assigned duties |
| Principal | Oversight, review/approval, school reports, publication authorization | Scope and delegation are school-configured; high-impact actions audited |
| Examination officer | Assessment setup, result validation, submission coordination, review workflow | Cannot modify school ownership/security settings; approval separation policy applies |
| Teacher | Assigned class/subject rosters, result entry and submission, permitted comments | Only assigned students/offerings and active periods; no final approval unless separately granted |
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

Teacher (assigned) enters and submits → examination officer validates/reviews and returns or recommends approval → authorized principal/approver approves → authorized publisher makes the approved snapshot visible. Schools may define a simpler workflow, but enabling the same person to enter and approve is a documented exception. Corrections after publication require revision permission, reason, new approval, and audit history.

## Authorization matrix to validate

For each action define actor, tenant scope, assignment scope, record state, and audit requirement: view/edit student; configure academic structure; enter/edit/submit score; validate; return; approve; publish/unpublish; export/download report; manage members; view audit; manage subscription/module; exceptional support access. Detailed action-level matrix is a pre-build deliverable.

