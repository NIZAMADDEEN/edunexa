# System Architecture

## Direction

Start as a **modular monolith**: one deployable Next.js application and one Supabase PostgreSQL project, organized by business capability. This keeps early operations and transactions simple while allowing modules to be extracted later if measured scale or team boundaries justify it.

## Proposed stack

- Next.js + TypeScript for web application and server-side routes/actions.
- Tailwind CSS + shadcn/ui for the design system implementation.
- Supabase PostgreSQL, Authentication, and private Storage, with logical school isolation enforced at application and database layers.
- PostgreSQL RLS as the database authorization boundary, complemented by server-side membership/permission checks.
- Vercel for application hosting; environment separation for development, staging, and production.
- Vitest for domain/unit tests; Playwright for end-to-end and authorization journeys.

## Logical modules

1. Identity and school tenancy: accounts, memberships, invitations, roles, entitlements.
2. School configuration: branding, programmes, academic calendars, levels, classes, arms, subjects, grading policies. Campuses are deferred from the first release; preserve future-compatible school ownership without implementing campus features.
3. Student information: profiles, guardians, enrolments, status history.
4. Staffing and assignments.
5. Assessment and results: assessment plans, marks, workflow, computed outcomes, publication snapshots.
6. Documents: report generation and private file access.
7. Audit and operations.
8. Optional modules: chatbot and future attendance, timetable, fees, communication, analytics.

Modules own their domain rules and expose explicit server-side operations; avoid direct cross-module table manipulation from UI code. Keep database transactions for result transitions and related audit records.

## Tenant model and authorization

The initial release uses one shared PostgreSQL database with logical school-level tenant isolation. Each school has a globally unique, stable tenant identifier. Every tenant-owned row carries a non-null `school_id` (or references a parent row whose school ownership is database-enforced and tested). Memberships link authenticated users to schools and hold school-scoped roles. Platform Super Admin privileges are separate from school roles. A user-selected active school is context only, never proof of authorization. Future physical per-school databases may be considered for an enterprise offering; do not implement that in the first release.

Every server operation must authenticate the caller, resolve membership and permission for the requested school, validate record ownership, and perform a scoped operation. PostgreSQL RLS must independently enforce tenant membership and action-specific access. Do not expose service-role credentials to browsers; service-role operations, if any, must be server-only, narrow, audited, and carry explicit authorization checks. Policies must fail closed for missing identity or membership.

For browser/server-rendered sessions, use the Supabase SSR cookie integration for the selected Next.js version. For a user request, the server-side Supabase client should carry the user's verified session so PostgreSQL evaluates the user's RLS context. Avoid relying on role claims copied into long-lived client metadata; authorization derives from current account, membership, permission, assignment, and record state. Prefer user-scoped database access for user operations. Any service-role use bypasses RLS and requires a dedicated server-only boundary with a documented reason and an independent authorization check.

For related records, enforce same-school relationships using composite keys/constraints where feasible (for example `(school_id, id)` references), and write RLS policies that avoid trusting user-supplied school IDs. Isolate Storage objects by school and owning record. Test reads, inserts, updates, deletes, joins, RPCs, storage objects, and exports across tenant boundaries with automated tests.

## Data and configuration principles

- Academic structures and grade bands are tenant-configured, effective-dated, and versioned.
- Result records pin the applicable assessment and grading configuration versions.
- Published result/report snapshots preserve what was approved, even if settings later change.
- Use explicit status transitions and concurrency controls for review/approval/publication.
- Use append-only audit events for security-sensitive and academic transitions; restrict access and define retention.
- Store files in private buckets with tenant-scoped object paths and policy checks; use short-lived authorized links.

## Request flow

Browser → authenticated Next.js server operation → verified identity/session → active school membership and action permission → domain and ownership validation → scoped PostgreSQL transaction under RLS → atomic result/audit event → response. The client never decides permissions or computes authoritative grades. Direct browser database access, if later chosen for specific reads, must still be protected by table grants and RLS and must not replace server authorization for sensitive transitions.

## Security architecture reference

See `SECURITY_ARCHITECTURE.md`, `TENANT_ISOLATION_SPEC.md`, `AUTHENTICATION_AND_AUTHORIZATION.md`, `RLS_POLICY_DESIGN.md`, `THREAT_MODEL.md`, and `SECURITY_TEST_PLAN.md` for detailed trust boundaries, policy patterns, threat cases, and release gates. These documents are conceptual; they do not contain executable policy SQL.

## Environments and operations

Separate local, staging, and production Supabase projects and Vercel deployments. Apply reviewed schema changes through version control only after implementation is authorized. Add structured logs with request correlation and tenant identifiers that do not expose student details. Define backup, restore, incident response, monitoring, and retention procedures before pilot use. Select and verify deployment regions and data locations across application, database, and object storage; legal and school review is still required. Set availability objectives and recovery-point/recovery-time targets before live data.

## Scale and evolution

Use indexes on tenant and common academic-period keys; assess query plans with realistic data. Add queues only when proven needs arise (for report batches, email, or exports). Keep module interfaces and ownership boundaries clear. Any later service extraction must preserve tenant authorization, audit semantics, and transactional guarantees.

