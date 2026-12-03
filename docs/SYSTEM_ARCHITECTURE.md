# System Architecture

## Direction

Start as a **modular monolith**: one deployable Next.js application and one Supabase PostgreSQL project, organized by business capability. This keeps early operations and transactions simple while allowing modules to be extracted later if measured scale or team boundaries justify it.

## Proposed stack

- Next.js + TypeScript for web application and server-side routes/actions.
- Tailwind CSS + shadcn/ui for the design system implementation.
- Supabase PostgreSQL, Authentication, and private Storage.
- PostgreSQL RLS as the database authorization boundary, complemented by server-side membership/permission checks.
- Vercel for application hosting; environment separation for development, staging, and production.
- Vitest for domain/unit tests; Playwright for end-to-end and authorization journeys.

## Logical modules

1. Identity and school tenancy: accounts, memberships, invitations, roles, entitlements.
2. School configuration: branding, campuses if approved, programmes, academic calendars, levels, classes, arms, subjects, grading policies.
3. Student information: profiles, guardians, enrolments, status history.
4. Staffing and assignments.
5. Assessment and results: assessment plans, marks, workflow, computed outcomes, publication snapshots.
6. Documents: report generation and private file access.
7. Audit and operations.
8. Optional modules: chatbot and future attendance, timetable, fees, communication, analytics.

Modules own their domain rules and expose explicit server-side operations; avoid direct cross-module table manipulation from UI code. Keep database transactions for result transitions and related audit records.

## Tenant model and authorization

Every tenant-owned row carries a non-null `school_id` (or references a parent row whose school ownership is enforced with a documented, tested policy). Memberships link authenticated users to schools and hold school-scoped roles. Platform roles are distinct from school roles. A user-selected active school is context only, never proof of authorization.

Every server operation must authenticate the caller, resolve membership and permission for the requested school, validate record ownership, and perform a scoped operation. PostgreSQL RLS must independently enforce tenant membership and action-specific access. Do not expose service-role credentials to browsers; service-role operations, if any, must be server-only, narrow, audited, and carry explicit authorization checks. Policies must fail closed for missing identity or membership.

For related records, enforce same-school relationships using composite keys/constraints where feasible (for example `(school_id, id)` references), and write RLS policies that avoid trusting user-supplied school IDs. Test reads, inserts, updates, deletes, joins, RPCs, storage objects, and exports across tenant boundaries.

## Data and configuration principles

- Academic structures and grade bands are tenant-configured, effective-dated, and versioned.
- Result records pin the applicable assessment and grading configuration versions.
- Published result/report snapshots preserve what was approved, even if settings later change.
- Use explicit status transitions and concurrency controls for review/approval/publication.
- Use append-only audit events for security-sensitive and academic transitions; restrict access and define retention.
- Store files in private buckets with tenant-scoped object paths and policy checks; use short-lived authorized links.

## Request flow

Browser → authenticated Next.js server operation → identity and school permission check → domain validation → scoped PostgreSQL transaction under RLS → audit event → response. The client never decides permissions or computes authoritative grades.

## Environments and operations

Separate local, staging, and production Supabase projects and Vercel deployments. Apply reviewed schema changes through version control only after implementation is authorized. Add structured logs with request correlation and tenant identifiers that do not expose student details. Define backup, restore, incident response, monitoring, and retention procedures before pilot use.

## Scale and evolution

Use indexes on tenant and common academic-period keys; assess query plans with realistic data. Add queues only when proven needs arise (for report batches, email, or exports). Keep module interfaces and ownership boundaries clear. Any later service extraction must preserve tenant authorization, audit semantics, and transactional guarantees.

