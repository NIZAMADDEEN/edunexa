# Pre-Milestone D Decision Incorporation Report

**Status:** Approved product-owner decisions incorporated into the current documentation baseline.  
**Authority:** [PRE_MILESTONE_D_DECISION_RECORD.md](PRE_MILESTONE_D_DECISION_RECORD.md), dated 4 December 2026.  
**Limit:** Documentation only. No logical schema or security control is implemented or tested by this work.

## 1. Documents created and updated

### Created

- `docs/PRE_MILESTONE_D_DECISION_IMPLEMENTATION_REPORT.md` — this report.

### Updated in this incorporation pass

- `docs/USER_ROLES_AND_PERMISSIONS.md` — canonical `SchoolClass` selector and approved draft-context revocation guard.
- `docs/DATABASE_SCHEMA.md` — clarified typed scope meaning, material-context correction, published-result restriction, and that the exact key/constraint structure remains a logical-design decision.
- `docs/ENTITY_RELATIONSHIP_SPEC.md` — clarified `SchoolClass` as the class target and marked the association constraint shape as open.
- `docs/PRE_MILESTONE_D_DECISION_BRIEF.md` — clarified the logical key/constraint pattern is not selected by the conceptual decision.
- `docs/MILESTONE_C_SECOND_AUDIT.md` — appended a dated addendum that resolves the audit's then-open context and selector findings.
- `docs/MILESTONE_C_REFINEMENT_REPORT.md` — appended a dated addendum recording subsequent approvals without rewriting the earlier report.

### Reviewed and verified as already aligned

- `docs/PRE_MILESTONE_D_DECISION_RECORD.md` (authoritative; unchanged)
- `docs/CONCEPTUAL_DATA_MODEL.md`
- `docs/DATA_OWNERSHIP_AND_RELATIONSHIPS.md`
- `docs/DATABASE_DESIGN_DECISIONS.md`
- `docs/DATABASE_OPEN_QUESTIONS.md`
- `docs/RESULT_APPROVAL_WORKFLOW.md`
- `docs/ACADEMIC_WORKFLOW_SPEC.md`
- `docs/PRODUCT_REQUIREMENTS.md`

The older `docs/MILESTONE_C_DESIGN_AUDIT.md` remains a historical record of the earlier design state; it was not rewritten as a current requirements document.

## 2. Decision A — Active delegation and draft-context changes

The current specifications state that a draft context edit is blocked when an active delegation matches either its existing or proposed context. The Principal must explicitly revoke each matching grant before the edit proceeds. The system does not revoke automatically, evaluates each grant independently, and records the attempted edit and relevant revocations.

Exact-batch scope remains attached to the stable batch root. Academic-context scope remains the complete programme/class/session tuple. Separate grants cannot be combined, and the established delegation requirements remain: explicit Principal assignment, active selected staff account and required permission, scoped validity dates, revocation, Principal-authority lifecycle checks, actual approver/grant audit, and teacher self-approval prohibition.

## 3. Decision B — Material context errors after submission

The conceptual lifecycle now states that submitted academic context is immutable. A material context error is one that changes the batch's academic identity or authorization meaning. Examples include a wrong programme, class, session, period where result identity changes, subject, or other association affecting ownership or applicability. Minor descriptive corrections that do not change academic identity do not automatically require a new root.

For a material error discovered after submission, the original batch and its versions, approvals, publication history, and audit history are preserved. A new stable batch root links to the original and records corrected context, classification, reason, responsible authority, authorized actor, and correction history. The new root requires a new submission, Examination Officer review, and final approval by the Principal or an eligible delegated approver. Approval is not inherited.

An exact-batch delegation remains tied to the original root and does not transfer. A tuple delegation is evaluated independently against all tuple values in the new root's captured context and must still be active, valid, unrevoked, permission-bearing, and otherwise authorized at approval time.

## 4. Materially incorrect published results

The published-result policy is consistent across the conceptual model, relationship specification, schema inventory, product requirements, and result workflow: preserve the historical publication snapshot and approval/publication/audit records; record invalidation or withdrawal status; restrict normal access; and retain access for authorized historical and audit purposes. The corrected result follows the new-root approval cycle before publication.

Parent/student notifications and exceptional historical-access policy remain open. No procedure for either has been invented.

## 5. Decision C — Conceptual class selector

The ERD, relationship specification, schema inventory, role/workflow documents, and decision brief use `SchoolClass` as the conceptual class target and `class_id` as its reference. The academic-context scope is exactly:

`programme_id + class_id + academic_session_id`

`ClassProgrammeContext` establishes that the selected class and programme are validly associated in the same school. All three selector values are required; partial, inferred, wildcard, or combined scopes do not authorize approval.

The documents express this as a conceptual relationship requirement. They do not select a particular foreign-key, composite-key, or constraint implementation. The precise integrity pattern remains for logical database design, consistent with the open physical-design questions.

## 6. Cross-document consistency checks

- Checked the approved rules against the decision record, decision brief, conceptual model, entity relationship specification, ownership rules, design decisions, open questions, schema inventory, approval workflow, role permissions, and academic workflow.
- Verified that draft-context blocking, explicit revocation, independent grant evaluation, and audit requirements are consistent.
- Verified that submitted context remains immutable; material errors create a linked new root; approvals are version-specific and not inherited; and exact-batch delegations do not transfer.
- Verified that tuple grants are independently rechecked against the complete new context and current grant validity.
- Verified that materially incorrect published results are restricted from normal access while historical records remain available for authorized audit/history purposes.
- Verified consistent `SchoolClass` / `class_id` / `ClassProgrammeContext` terminology without selecting a physical key or foreign-key structure.
- Added dated addenda to the second audit and refinement report so their earlier “open decision” conclusions remain historically accurate but are not read as current policy.
- Confirmed that school-specific batch grouping, academic periods, notification, exceptional history access, identity verification, retention, backup, and recovery questions remain open rather than being converted into product policy.

## 7. Remaining open decisions

- Parent/student notification when a published result is restricted or corrected.
- Exceptional historical access to restricted publications, including authority and audit expectations.
- Which operational role is responsible for materiality classification and correction authorization; the record requires it to be captured but does not assign that role.
- School-specific batch dimensions/grouping, academic period structures, and related validation questions.
- Exact logical key, foreign-key, and constraint structure for same-school `ClassProgrammeContext` validation.
- Other retention, backup/recovery, identity verification, and operational questions in `DATABASE_OPEN_QUESTIONS.md`.

## 8. Unresolved contradictions

No unresolved contradiction was found in the current, active specifications for Decisions A, B, or C. Earlier audit conclusions that describe those choices as open are explicitly marked as historical and superseded by the dated product-owner decision update. Remaining questions concern implementation structure or policies the owner deliberately left open.

## 9. Readiness recommendation for Milestone D

**Ready to begin logical relational database design; not ready to freeze it.** The conceptual decisions are incorporated and the selector meaning is consistent. Logical design must preserve the approved semantics while determining an enforceable same-school key/constraint pattern. It must not treat the remaining notification, exceptional-access, materiality-authority, school-validation, retention, or recovery questions as settled defaults. No SQL, migrations, application code, or security-test evidence is part of this documentation update.
