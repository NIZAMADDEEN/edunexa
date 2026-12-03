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
| Reviewed → Approved | Principal, or explicitly delegated approver | Exact reviewed version unchanged. Principal acts under Principal authority. A delegate must have an active account and the required scoped approval permission, an explicit current delegation from the Principal, and scope values covering each applicable result dimension (class, programme, academic session, and/or result batch). No school-wide wildcard scope. The action must occur on or after the start date and before/at the defined expiry boundary; revoked or expired delegation is invalid. A teacher who submitted this result cannot approve it, including when acting as delegate. Record the actual actor and whether they acted as Principal or delegated approver. |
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

## Audit and version requirements

For every delegation, record tenant, Principal delegator, selected staff member, exact scope values for applicable classes, programmes, academic sessions and/or result batches, start date, expiry date, creation time, and any revocation actor and time. Grant only the scoped approval permission needed for that delegation; do not grant broader role permissions implicitly. The Principal may revoke before expiry; revocation immediately removes that delegation's authority for subsequent approval attempts. Preserve the delegation record and its history.

For every approval, record tenant, result-set/version identifier, actual approving user, whether they acted as Principal or delegated approver, the delegation reference when applicable, timestamp, action, configuration versions, and request/correlation reference. Record other transitions, reasons/comments where applicable, and state changes as well. Audit append/immutability controls and retention must be defined. Transition and audit write must succeed or fail together. Do not copy unnecessary student personal data into audit payloads.

## Unresolved policy choices

Whether rejection is needed in addition to return; whether withdrawal is needed; exact batch granularity; reviewer checklist; who receives publication permission; whether publication can be withdrawn; partial publication behavior; and what families see about corrections. Delegation itself is confirmed: the Principal explicitly selects an active staff account, grants the required permission for a defined scope and start/expiry dates, may revoke it before expiry, and all delegation and approval actions are audited. No automatic or unrestricted delegation is allowed.

