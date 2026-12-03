# Logical Database Design Open Questions

**Status:** Open decisions carried into and discovered during Milestone D. This list does not replace the authoritative requirements or approve a default. Resolve each item with the named decision owner before freezing the affected relational choices.

## A. Product-owner or security-operation decisions

| Question | Why it affects design | Owner / consequence if unresolved |
|---|---|---|
| Who is authorized to classify a post-submission context error as material and initiate/correct the new root? | Determines actor FK, permissions and correction-event requirements. Product Owner decision requires responsible authority/reason to be recorded but does not assign a role. | Product Owner + academic operations. Keep responsible authority generic; do not encode one assumed role. |
| Which actors may access an invalidated publication for exceptional historical purposes, and what approval/audit is required? | Affects RLS access predicate and publication status handling. Normal access restriction and authorized historical/audit access are approved; detailed exception is open. | Product Owner + privacy/security. Do not define a broader family-access exception. |
| Must guardians/students receive a notification when a published result is invalidated or corrected? | Affects notification event/preferences and privacy/contact data. | Product Owner + school validation. Do not create a mandatory notification workflow. |
| What operational approval/notice process governs time-limited Platform Super Admin support access? | Affects support authorization, approver/notice references and audit requirements. Access must remain explicit, narrow, timed and audited. | Security operations + Product Owner. No automatic support access. |
| What are session duration bounds, reauthentication triggers/timeouts and mandatory MFA exception/recovery steps? | Affects account/session policy and privileged authorization but not core academic entities. | Security owner. Existing policy targets remain requirements, not implemented behavior. |
| What retention, archival, legal hold, erasure, backup and recovery rules apply to minor/student data, audit, results, reports and withdrawn publications? | Determines deletion constraints, storage lifecycle and audit retention. | Product Owner + privacy/legal/operations. Default design preserves history and denies ordinary deletion. |
| Are rejected/withdrawn result states required separately from return, and can publication be partial? | Affects state domains, unique active publication patterns and event cardinality. Existing workflow labels some as proposed/open. | Product Owner + participating schools. Do not treat proposed states as universal. |

## B. School-validation questions

| Question | Logical consequence |
|---|---|
| What programmes, levels, classes, arms, academic sessions and periods does each pilot school use? Can a class be shared across programmes or recreated each session? | Determines natural keys, context cardinality, period hierarchy, effective dates and scope association. Names/counts remain configurable. |
| Does each academic period belong to exactly one session? Are nested periods used? | Determines period parent/session requiredness and FK/cardinality. |
| Which academic dimensions are mandatory for each result-batch type, and can one batch span multiple classes, sessions, subjects, offerings or assessment plans? | Determines whether `result_batch_contexts` is truly one-to-one and which dimensions/collection joins exist. The model must not impose one universal shape. |
| What is the unique result-entry grain, including multiple assessments, attempts/resits, shared offerings, learners with concurrent programmes and missing/exempt entries? | Determines uniqueness, enrolment reference, snapshots and indexes. Do not add an overly restrictive unique key before validation. |
| What rules govern incomplete/empty submissions and draft collaboration/concurrent editing? | Determines draft uniqueness, version locking, optimistic concurrency and completeness validation. |
| Can a learner have overlapping enrolments across programmes or classes; how are transfer, repeat, re-entry and partial-period placement recorded? | Determines constraints on enrolment intervals and current placement queries. History should be append-oriented. |
| Are assessment and grading configurations scoped by programme, level, subject, period or offering? Can a shared configuration be reused? | Determines plan/configuration reference cardinality, not the base ability to configure independently per school. Separate per-programme schemes are not mandatory. |
| Provide real worked examples for component maxima, aggregation, precision, rounding stage/mode, grade boundaries and remarks. What do missing, absent, exempt, unentered and zero mean? | Determines numeric precision, status representation, interval convention and calculation snapshot fields. Illustrative examples in docs are not validated evidence. |
| What student and guardian identity-verification evidence is collected, who verifies it, and how is revocation handled? | Determines link verification fields, evidence storage sensitivity and guardian access policy. A global identity alone never authorizes a child record. |
| May one student account link to multiple student records, and may one student have more than one active login? | Determines cardinality/partial uniqueness for `student_account_links`. Current one-link concept is a recommendation only. |
| How are shared/substitute teachers, assignment effective dates and exam officer coverage represented? | Determines teaching assignment relation cardinality and historical authority checks. |

## C. Logical/physical design decisions still requiring review

1. **`ClassProgrammeContext` key and same-school FK pattern.** Decision C approves the association requirement and selector (`programme_id + class_id + academic_session_id`) but not exact constraints. Compare a context-ID reference plus value-consistency check, composite candidate key, or database-enforced equivalent. Include optional level behavior and ensure `class_id` directly identifies `SchoolClass`.
2. **Explicit tenant column vs parent-derived ownership on every relation.** This proposal uses direct non-null `school_id` throughout; assess redundancy versus RLS simplicity. Any alternative must still guarantee same-school integrity in PostgreSQL and be tested.
3. **Result context shape and version capture.** Confirm one context record per root or explicit collections/versioned context. It must not allow submitted context mutation. Batch type determines required dimensions; unknown batch grouping is not a license to infer.
4. **Membership history model.** Decide one stable membership row with lifecycle/audit or separate historical episodes, and resulting uniqueness/reinstatement/session behavior.
5. **Role/permission lifecycle and authority resolution.** Define precedence when users have multiple roles, grant/revoke effective time, delegation permission semantics, and how default-deny permission resolution is transactionally current.
6. **Active draft and submission sequence concurrency.** Select unique active-draft policy (if any), transaction/locking strategy and version conflict behavior. Do not allow concurrent submission sequence collisions or stale approvals.
7. **Submission entry grain and configuration references.** Decide one/many plans/config versions per batch and one/many rows per learner/component/attempt. Pin exact versions for reproduction.
8. **Delegation grant scope representation.** Exact-batch and full tuple clause shapes are approved. Decide whether clauses are immutable and how scope edits (if ever allowed) are audited; preserve no automatic delegation, no wildcards and no combining grants.
9. **Audit target integrity and correlation.** Decide generic target type/id plus resolution registry vs typed target FKs/domain event links. Define correlation, append-only privileges and retention without embedding unnecessary student data.
10. **Storage object ownership.** Replace or constrain proposed `owner_kind + owner_id` polymorphic reference with typed owner tables or equivalent. Define object lifecycle, private bucket mapping and orphan cleanup without cascading historical deletion.
11. **JSON payload boundaries.** Validate schemas and decide whether scope, calculation parameters, profile/contact, template and audit payloads contain stable fields that should be normalized/indexed. Never place authorization-critical keys only in unvalidated JSON.
12. **PostgreSQL/Supabase policy mechanics.** Confirm supported composite constraints, RLS helper strategy, auth subject reference, grants, views/RPC behavior, service role boundaries, timezone handling and Storage policy mapping for selected platform versions. This is not settled by the docs.

## D. Confirmed decisions that are not open

- Shared PostgreSQL with logical tenant isolation; stable school identifier; same-school data integrity; server authorization, RLS, storage isolation and cross-tenant tests.
- Configurable programmes/academic structures/grading; no hardcoded universal school hierarchy or formula.
- Teacher → Examination Officer → Principal final approval (eligible delegate may exercise that same final authority) → authorized publication; no added approval stage.
- Delegation explicitly assigned by Principal, selected active same-school staff with required permission; scoped to exact stable batch OR complete programme/class/session tuple; dated, revocable, audited, current at use; no automatic/unrestricted/combined grant; teacher cannot approve own submission.
- Class selector uses `SchoolClass` and `class_id`; `ClassProgrammeContext` establishes valid programme/class association, exact constraint design open.
- Draft context change is blocked while any active delegation matches existing or proposed context until Principal explicitly revokes each matching grant; no automatic revocation; audit attempts/revocations.
- Submitted context is immutable; material identity/authorization error after submission uses linked new stable root, preserves old history, runs a new approval cycle, carries no approval; exact-batch grant does not transfer, tuple grant is independently rechecked.
- Materially incorrect published result is preserved historically, marked invalidated/withdrawn, excluded from normal access, retained for authorized history/audit; corrected publication follows new approval cycle. Notification and exceptional access details remain open.
- Missing, absent, exempt, blank and numeric zero are distinct; missing is never automatically zero.
- MFA/session/recovery and sensitive report fresh authorization are approved security requirements, not claims of implementation.

## E. Readiness recommendation

The proposed domains and lifecycle can be reviewed now as a logical relational foundation. It is **not ready to freeze**. Prioritize decision 1 (ClassProgrammeContext integrity) and school validation items 1–4 before locking academic FKs or result uniqueness. Decide audit and storage target integrity before production-grade RLS/storage policy design. Unresolved policy items must remain visibly open in later milestones.
