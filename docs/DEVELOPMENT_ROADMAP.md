# Development Roadmap

This roadmap is gated by discovery and review. Dates and estimates are intentionally omitted until pilot scope and team capacity are known.

## Milestone 0 — Validate product and policy

Interview representative Nigerian schools across Nursery, Primary, Secondary, and Islamiyya. Confirm terminology, academic calendars, assessment/result rules, approval workflows, report cards, connectivity/device realities, privacy expectations, and willingness to pilot/pay. Resolve initial release boundaries and measurable success criteria.

## Milestone A — Academic validation (current planning milestone)

Use `ACADEMIC_VALIDATION_PLAN.md`, `SCHOOL_VALIDATION_QUESTIONNAIRE.md`, and the workflow and grading specifications to gather practices from the four institution profiles. Record differences and evidence without generalizing one school's practice to all schools. Resolve the standard result lifecycle and obtain school-reviewed illustrative calculation examples. Campuses remain out of the initial release; preserve only future-compatible boundaries.

## Milestone B — Security and system architecture specification

Complete and review `SECURITY_ARCHITECTURE.md`, `THREAT_MODEL.md`, `TENANT_ISOLATION_SPEC.md`, `AUTHENTICATION_AND_AUTHORIZATION.md`, `RLS_POLICY_DESIGN.md`, and `SECURITY_TEST_PLAN.md`. The initial shared-database logical isolation decision and future enterprise physical-isolation option are set; define identity/session and support-access operations, data location, retention, monitoring, incident response, availability, and recovery objectives. Refine result-batch context and version relationships and ensure tenant/RLS policy coverage is reviewable before schema sign-off. This milestone produces design artifacts only; no implementation or migrations are implied.

## Milestone 1 — Approve domain and security design

Finalize action-level permissions, initial no-campus tenant model with future-compatible boundaries, student/guardian identity and linkage, conceptual schema, result state machine, grading examples, threat model, retention, recovery, and environment plan. Review RLS strategy before schema work.

## Milestone 2 — Figma prototype and usability validation

Create foundations and clickable flows for school setup, Android teacher result entry, examination review/publication, report preview, and later portal concepts. Test with teachers and administrators before coding.

## Milestone 3 — Technical foundation (only after approval)

Create the Next.js modular monolith, environments, auth, tenant membership, schema baseline, RLS policies, audit foundation, CI, and authorization tests. No feature breadth until isolation is demonstrated.

## Milestone 4 — Core academic pilot slice

Implement school setup, configurable academics, students/enrolments, teacher assignments, assessment configuration, results workflow, approved snapshots, and branded reports for a narrow pilot cohort. Validate Android and low-bandwidth behavior.

## Milestone 5 — Pilot stabilization and release decision

Measure acceptance criteria, fix integrity/security/usability issues, rehearse restore and support processes, train pilot schools, and decide whether to expand.

## Later modules

Parent/student portals, attendance, timetable, fees, communication, analytics, and optional chatbot each require separate discovery, privacy/access design, and an explicit release decision.

