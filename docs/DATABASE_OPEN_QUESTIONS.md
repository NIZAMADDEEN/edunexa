# Database Open Questions

**Status:** Unresolved product, school-validation, privacy, and physical-design questions after Milestone C conceptual modeling. This list is not permission to assume an answer. Confirmed product decisions remain in their source documents and are summarized in [DATABASE_DESIGN_DECISIONS.md](DATABASE_DESIGN_DECISIONS.md) and [PRE_MILESTONE_D_DECISION_RECORD.md](PRE_MILESTONE_D_DECISION_RECORD.md).

## Questions requiring school validation

### Academic structure and calendars

- What session names, period types, dates, ordering, nesting and calendar rules do participating schools use? The conceptual model separates an overarching academic session from zero or more school-defined periods, but actual labels and whether periods always belong to a session need validation.
- Which academic context is mandatory for a learner's placement in each programme? Can a programme operate without levels, classes, arms, or subjects?
- Can a learner have concurrent enrolments across programmes in the same school? How do shared classes, combined programmes, transfers, repeat placements, re-entry, and partial-period changes work?
- Are classes and arms stable across sessions, recreated each year, or versioned/effective-dated? When is a class/arm rename considered historical versus display-only?
- How are subjects cataloged and offered: shared catalog, programme-specific catalogs, elective/required flags, or other school-specific patterns?
- What does a typical result submission unit contain for each school profile? Is it class + subject + period, a student set, a whole class set, a programme grouping, or something else? Which context dimensions are mandatory for each batch type?
- Can one batch span multiple classes, subjects, programmes, or sessions? If yes, what is the authorization and correction boundary? Current conceptual design does not assume that it can.
- Which fields form the entry uniqueness grain (student, enrolment, subject offering, component, period, etc.) and how are duplicate attempts represented?
- What incomplete/empty submission policy applies? The conceptual lifecycle now separates editable draft workspaces from immutable submitted snapshots; school validation determines when a draft can be submitted and the minimum required entry set.

### Student and guardian identity

- What student fields are necessary for each participating school and report? Which are optional, confidential, or not required?
- How do schools detect duplicates without a national or universal identifier? Who can resolve a suspected duplicate, and is merging ever allowed?
- What history should follow a student transfer between schools? Does a receiving school receive any data, and under whose authorization?
- What evidence verifies a guardian-to-learner relationship, how is it revoked, and who can change it? Verification status belongs to each explicit school-scoped link; verification method and acceptable evidence require school/privacy review.
- Can a single authenticated guardian identity be associated with multiple school-specific guardian profiles? If so, what identity fields may be shared while keeping relationships and authorization separate by school?
- Should a student membership ever link to multiple student records, or may a student record have more than one active login? The recommended baseline is one active student link per learner; exceptions require an approved product decision. Student login remains optional.
- What happens to parent/student access when the school relationship, enrolment, guardian link, membership, or account changes? The academic record remains; access links/status must be rechecked and revocable.

### Grading and result policy

- At which scope can a school choose a grading configuration (school, programme, level, subject, offering, period, or another scope)? Existing product direction does not require programme-specific overrides.
- Which calculation methods and component structures are actually used by participating schools? Are weighted/normalized methods needed, and what exact precision and rounding behavior applies?
- What are the explicit consequences of missing, absent, exempt, blank, incomplete, and numeric-zero entries in each validated school workflow?
- Beyond the approved handling of materially incorrect academic context, what is the policy for rejected/withdrawn batches, partial publication, other publication withdrawal cases, and family-visible correction history?
- For a materially incorrect published result, what notification is sent to parents/students, and what exceptional historical access should be available after normal access is restricted? The approved policy preserves the publication and audit history, records invalidation/withdrawal status, and restricts normal access.
- Who is the responsible authority for classifying a context error as material and authorizing the correction record? The approved definition is based on change to academic identity or authorization meaning; operational responsibility remains to be specified.
- Which report fields and calculations must be reproducible, and which version of report template/branding should historical report artifacts preserve?
- How long must drafts, raw entries, submitted versions, rejected results, published snapshots, reports, approvals, and audit records be kept? What are deletion, legal hold, export, and school offboarding rules?

### Roles and operations

- Which staff positions may submit, review, configure grading, approve directly as Principal, publish, export, manage members, or access audit records? The standard stages remain fixed, but action-level boundaries and publisher assignment are unresolved.
- What approval and user-notification process authorizes exceptional Platform Super Admin support access? Who may authorize it, how is urgency handled, and what notice/review follows?
- What MFA/session/recovery workflows are feasible for school staff and families? Exact session expiry configuration range and account recovery identity-proofing remain open.
- What audit records may school users inspect, and who can request exports or corrections to inaccurate identity metadata without altering history?

## Privacy, security, and service questions

- What data classification and retention schedule applies to each record and object category? Which deletion exceptions and student/guardian rights require support?
- What are the approved hosting/data-location expectations, subprocessors, incident response process, and customer notification obligations?
- What recovery point and recovery time objectives (RPO/RTO) should be set, and how will database and object storage restoration remain consistent?
- How will audit history be made tamper-evident, monitored, reviewed, and retained? What correlation IDs link auth-provider, server, database, storage, and approval events?
- Which download mechanism is the default for reports: authenticated app-mediated streaming or short-lived signed URLs? How short is the permitted URL lifetime? Already-issued links remain usable until expiry unless the selected provider supports a tested revocation mechanism.
- What file types, import formats, retention, malware scanning/quarantine and public-branding behavior are required? Which school assets, if any, are intentionally public?

## Physical database design questions

These questions follow conceptual sign-off and must not become implementation assumptions prematurely:

- Which relational pattern will enforce same-school foreign keys for each relationship, and which denormalized tenant keys need equality constraints?
- What are the primary/alternate key conventions and uniqueness scopes for memberships, academic configuration versions, enrolments, result entries, batch versions, delegations, and event sequence numbers?
- How will immutability and controlled transitions be implemented, and how will concurrency between approval, revocation, Principal authority change, correction, and publication be serialized?
- Which indexes and query patterns are needed for roster entry, school-scoped history, result publication, and audit review without weakening tenant boundaries?
- Which data needs partitioning or archival at scale, and what are the measured thresholds? No scale assumption is established here.
- How will versioned configuration and result snapshots remain queryable while honoring retention/deletion policy?
- Which objects/tables are exposed through the Supabase Data API, which operations remain server-only, and how will functions/views be reviewed for RLS bypass?

## Confirmed decisions that are not open questions

- Initial shared PostgreSQL database with logical school-level isolation; physical per-school databases only a possible future enterprise option.
- Stable, unique school tenant identifiers, strict tenant ownership, same-school constraints, server authorization, RLS, storage isolation, and automated cross-tenant security tests are required.
- Platform Super Admin is the canonical platform role title; no routine school-record access. Exceptional support access is explicit, narrow, time-limited, and audited.
- MFA is mandatory for Platform Super Admins, School Owners, and Principals; strongly recommended for other staff. Session expiry is configurable; suspension/security changes revoke sessions. These are policy requirements, not evidence of implementation.
- Sensitive student report downloads require fresh authorization, relationship/permission checks, short-lived access, revocation behavior, and audit. Long-lived signed URLs cannot be the only control.
- School-specific structures and grading are configurable. Missing scores are not automatically zero.
- Standard approval path is Teacher → Examination Officer → Principal approval (or eligible explicit delegate for that same final action) → authorized publication. Teachers cannot approve their own submission.
- Delegation is explicit, scoped, time-limited, revocable and auditable; scope is exact batch ID or complete programme/class/session tuple; no inferred, wildcard, or combined scopes.
- Result batch has a stable globally unique school-owned root identity, context as applicable, defined entry collection, and versioned submission/review/approval/publication history. Correction keeps the root only when context remains unchanged and needs a new approval cycle.
- Multiple campuses are deferred from the first release.
- Product Owner approved on 2026-12-04: block draft-context edits when an active delegation matches the old or proposed context until the Principal explicitly revokes each matching grant; audit the attempted change and revocations.
- Product Owner approved on 2026-12-04: a material context error discovered after submission requires a new stable batch root linked to the preserved original. Materiality changes academic identity or authorization meaning. A materially incorrect published result is marked invalidated/withdrawn and restricted from normal access while retained for authorized historical/audit access.
- Product Owner approved on 2026-12-04: delegation tuple class selector is `SchoolClass` via `class_id`; programme/class must be associated through a valid same-school `ClassProgrammeContext`, and the tuple also requires `programme_id` and `academic_session_id`.

## How to close this list

For school-practice questions, collect evidence through interviews and redacted artifacts using the academic validation plan and questionnaire. Record participant role, school context, evidence type, exact terminology, exceptions, and whether the item is observed practice or requested product behavior. Do not generalize one school's practice or convert an example into a default.

For product/security policy questions, identify the decision owner and document an approved decision before physical schema or application implementation depends on it. For physical-design questions, record the chosen option, integrity proof, trade-off, and security-test evidence required; do not treat a design recommendation as a confirmed requirement.
