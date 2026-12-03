# Result Approval Workflow

## Confirmed standard

**Teacher enters and submits → Examination Officer reviews → Principal approves (or an explicitly appointed delegated approver acts within the delegation) → authorized publication makes results available.** A teacher must not approve their own submitted results. Delegation changes only who may perform the existing Principal approval action; it adds no approval stage or automatic delegation.

## State model

- **Draft:** editable working entries; not submitted.
- **Submitted:** immutable submitted version awaiting review.
- **Under review:** Examination Officer has opened/reviewed the submitted version; no marks are changed in place.
- **Returned for correction:** reviewer or approver has returned the version with reason; a new editable correction version may be created.
- **Reviewed:** Examination Officer has completed review on the exact submitted version; awaiting Principal decision.
- **Approved:** Principal or an explicitly delegated approver approved the exact reviewed version within the active delegation scope and dates; not yet visible as published.
- **Published:** authorized publisher made the approved snapshot available for its defined scope.
- **Invalidated / withdrawn (published result with materially incorrect context):** record the status, restrict normal access, preserve the snapshot and approval/publication/audit events, and retain access only for authorized historical and audit purposes. This does not create another approval stage.
- **Corrected / superseded:** a later version has been approved and published; this is a retained historical status for the prior version, not an editable state.
- **Rejected:** proposed terminal state applied by the Principal to a reviewed submission that will not proceed. Require a reason and retain the immutable version. A later attempt is a new version and submission. Whether schools need this distinct from return is unresolved; do not conflate it with deletion.
- **Withdrawn:** proposed status for an authorized withdrawal before publication (for example, a duplicate or invalid batch); actor permissions and exact use require validation. It does not delete the version or audit history.

## Transition permissions and conditions

| From → To | Actor | Preconditions and effects |
|---|---|---|
| Draft → Submitted | Assigned Teacher | Active membership/assignment; valid period and configuration; submission completeness policy passes or exceptions are explicitly acknowledged; freeze an immutable version and record audit event. |
| Submitted → Under review | Examination Officer | Authorized for tenant and relevant scope; opens exact submitted version; no score edits. |
| Under review → Returned for correction | Examination Officer | Record actionable reason(s); preserve submitted version; create a return event. |
| Under review → Reviewed | Examination Officer | Review checklist/policy satisfied; record reviewer and exact version; this is not approval. |
| Reviewed → Approved | Principal, or explicitly delegated approver | Exact reviewed version unchanged. Principal acts under Principal authority. A delegate must have an active account and the required scoped approval permission, an explicit current delegation from the Principal, and a scope match under “Scope matching” below. The action must occur within the inclusive local-date validity period under “Validity and revocation” below; revoked or expired delegation is invalid. A teacher who submitted this result cannot approve it, including when acting as delegate. Record the actual actor and whether they acted as Principal or delegated approver. |
| Reviewed → Returned for correction | Principal | Record reason; preserve prior version and review history. |
| Reviewed → Rejected | Principal | Record reason; preserve the immutable version as terminal; a later attempt uses a new version and submission. |
| Approved → Published | Authorized publisher | Approval remains valid for exact version; publication scope and audience selected; create immutable publication event/snapshot. Publisher role assignment remains a school policy choice. |
| Returned → Draft correction version | Assigned Teacher or authorized editor | Return reason is visible; prior version remains immutable; correction version records lineage. Resubmission repeats validation and review. |
| Published → correction version (new Draft) | Authorized correction initiator | Reason required; prior publication remains retained and marked superseded only after replacement publication; correction repeats submission, review, approval, and publication. |

## Invalid or forbidden transitions

- Teacher approves own submission or performs Principal approval for their own submission through delegation: **forbidden**.
- A staff member approves without an explicit delegation by the Principal, outside its scope or validity dates, after revocation, without an active account, or without the required permission: **forbidden**.
- Automatic, implicit, or unrestricted delegation: **forbidden**.
- Teacher or reviewer edits submitted/under-review/reviewed/approved/published version in place: **forbidden**.
- Publish before Principal approval: **forbidden**.
- Approve a version different from the one reviewed: **forbidden; restart review on the new version**.
- Edit grading/assessment configuration and silently recalculate an existing submission or published result: **forbidden**.
- Delete a published result or erase its audit/version history through ordinary workflow: **forbidden**.
- Access or transition a record by guessed ID without school membership and scope permission: **denied**.
- Any transition from a stale version after a concurrent edit: **reject and require refresh/reconciliation**.

## Scope matching

A delegation contains one or more explicit scope clauses. A clause is either (a) one exact stable `result_batches.id`, covering submission versions belonging to that school-owned batch, or (b) one exact `programme_id` + `class_id` + `academic_session_id` tuple. `class_id` identifies the school-owned `SchoolClass`; the selected programme and class must be associated through a valid same-school `ClassProgrammeContext`. A tuple covers only batches whose captured academic context contains all three matching values. The stable batch root ID is distinct from each submission/version ID and does not change across corrections with unchanged academic context. Every corrected submission version still requires its own current review and approval. Multiple clauses are a list of individually specified grants, not a Cartesian product of dimension lists.

An omitted dimension is **not** a wildcard and does not infer a parent or child. A clause missing its required selector is invalid: a batch clause must identify the stable batch root ID; an academic tuple clause must identify all three values (programme, class, session). A tuple matches only when all values exist in the batch's captured context and match exactly; a batch missing one of those dimensions cannot match that tuple clause. It does not extend to another class, programme, or session. A result is covered only if its tenant and context match one clause in one active delegation. Do not combine selectors from separate delegations to make a broader scope. If multiple active delegations independently cover the result, the approver may act under one of them; record the single delegation used. If none independently covers it, deny approval. A Principal acting directly uses Principal authority and does not need a delegation.

## Validity and revocation

Each delegation stores the school's configured IANA timezone in effect when it is created, plus start and expiry calendar dates in that timezone. Both dates are inclusive: validity starts at 00:00:00 on the start date and ends immediately before 00:00:00 on the calendar day after the expiry date, using that timezone's daylight-saving rules and converted to UTC instants for comparison. Preserve the timezone and resolved UTC boundaries on the delegation so later school timezone changes do not rewrite its historical validity.

At approval time, verify the delegation is not revoked, the current instant is inside its validity interval, the delegate account and school membership are active, the required approval permission is active, the exact result version is review-complete, the scope matches, and the actor is not the submitter. Expiry, revocation, loss of the delegator's active account status, or loss of the delegator's Principal approval authority denies later approval attempts; it does not erase prior valid approvals. A successor Principal must explicitly create new delegations.

Serialize approval with delegation revocation and invalidation caused by Principal account/authority loss. If approval commits first while the Principal and delegation are valid, record that approval before the later revocation/invalidation. If revocation or Principal invalidation commits first, deny approval. Invalidation is terminal for that grant; restoring account status or authority does not revive it. Any future delegation requires a new explicit grant by a currently authorized Principal. The system must not allow operations to succeed in an order that authorizes approval after revocation/invalidation. Record every approval authorization outcome (approved or denied) and each delegation creation/change/revocation/invalidation in the audit trail with actor and timestamp; approval, its state transition, and its audit event are atomic.

## Audit and version requirements

For every delegation, record tenant, Principal delegator, selected staff member, exact scope values for applicable classes, programmes, academic sessions and/or result batches, required permission, timezone and resolved validity boundaries, creation time, and any revocation actor, time, and resulting status. Grant only the scoped approval permission needed for that delegation; do not grant broader role permissions implicitly. The Principal may revoke before expiry; revocation immediately removes that delegation's authority for subsequent approval attempts. Preserve the delegation record and its history.

For every approval, record tenant, result-set/version identifier, actual approving user, whether they acted as Principal or delegated approver, the delegation reference when applicable, timestamp, action, configuration versions, and request/correlation reference. Record other transitions, reasons/comments where applicable, and state changes as well. Audit append/immutability controls and retention must be defined. Transition and audit write must succeed or fail together. Do not copy unnecessary student personal data into audit payloads.

## Material academic-context corrections

**Approved Product Owner decision (2026-12-04):** A material context error changes the result batch's academic identity or authorization meaning. Examples include a wrong programme, class, session, period where result identity changes, subject, or another association that changes ownership or applicability. A minor descriptive correction that does not change academic identity does not automatically require a new batch root.

For an error discovered after submission, preserve the original root and complete version, review, approval, publication and audit history. Create a new stable batch root linked to the original, with corrected context, classification, reason, responsible authority and correction history. Require a new submission, Examination Officer review and final approval by the Principal or an eligible delegated approver; do not inherit approval. An exact-batch delegation for the original root does not transfer. Re-evaluate any tuple delegation independently against the new root's complete context and current grant validity.

If the incorrect result was already published, preserve its snapshot and approval/publication/audit records, record invalidation or withdrawal status, and restrict normal access. Retain it for authorized historical and audit purposes. Publish the corrected result only after its new review and approval cycle. Parent/student notification and exceptional historical access remain unresolved.

## Unresolved policy choices

Whether rejection is needed in addition to return; whether withdrawal is needed for other cases; school-specific batch grouping rules and required academic-context dimensions; reviewer checklist; who receives publication permission; partial publication behavior; and what families see about corrections. For materially incorrect published context, restricting normal access while preserving the historical record is approved; parent/student notification and exceptional historical access remain open. Product Owner approved the draft context edit guard, new-root handling for material submitted-context errors, and `SchoolClass` scope selector on 2026-12-04. Delegation behavior on loss of delegator status is confirmed: loss of active account status or Principal approval authority invalidates outstanding grants, and a successor must issue new grants. Prior approval events remain available for accountability. Scope clauses use either an exact result batch or a complete programme/`SchoolClass`/session tuple; no automatic or unrestricted delegation is allowed.

