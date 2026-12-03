# Development Roadmap

This roadmap is gated by discovery and review. Dates and estimates are intentionally omitted until pilot scope and team capacity are known.

## Milestone 0 — Validate product and policy (recommended next)

Interview representative Nigerian schools across Nursery, Primary, Secondary, and Islamiyya. Confirm terminology, academic calendars, assessment/result rules, approval workflows, report cards, connectivity/device realities, privacy expectations, and willingness to pilot/pay. Resolve initial release boundaries and measurable success criteria.

## Milestone 1 — Approve domain and security design

Finalize action-level permissions, tenant/campus model, student/guardian identity and linkage, conceptual schema, result state machine, grading examples, threat model, retention, recovery, and environment plan. Review RLS strategy before schema work.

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

