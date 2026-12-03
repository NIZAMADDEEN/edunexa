# EduNexa workspace guidance

## Project stage

EduNexa is at the documentation and product definition stage. The next implementation step requires review and approval of this foundation. Until then, do not create an application, install dependencies, create migrations, or implement product features.

## Product constraints

- Build a multi-tenant school management SaaS for Nigerian institutions.
- Support Nursery, Primary, Secondary, and Islamiyya programmes, including multiple programmes in one school account.
- School operators configure academic structures, grading rules, and branding. Never assume a universal school structure or grading scale.
- Keep the initial system a modular monolith. School membership and permissions must be checked on the server and enforced again by PostgreSQL Row Level Security (RLS).
- Treat student records, assessment data, and results as sensitive. Follow `docs/SECURITY_REQUIREMENTS.md` and `docs/RESULT_CALCULATION_RULES.md`.
- The chatbot is an optional, configurable paid module, not a core dependency.

## Working conventions

- Read relevant product and architecture documents before proposing implementation.
- Keep tenant scope explicit in queries and mutations. Do not rely on client-provided school IDs as authorization.
- Add or change database policies alongside any future schema work; test cross-tenant denial cases.
- Use accessible, responsive, Android-first teacher workflows.
- Do not change approved academic calculations or published records silently; use versioning and audit history.
- Avoid committing secrets. `.env.example` contains variable names and safe placeholders only.

