# Pre-Milestone D Decision Brief

**Status:** Product-owner decisions approved on 4 December 2026.  
**Record:** [PRE_MILESTONE_D_DECISION_RECORD.md](PRE_MILESTONE_D_DECISION_RECORD.md)

This brief summarizes the approved conceptual rules and the questions that remain open. It does not authorize implementation or freeze a logical database design.

## 1. Delegation scope selector

Every delegation scope clause is one of two explicit typed forms:

| Clause type | Required target | Meaning |
|---|---|---|
| Exact batch | One stable school-owned `ResultBatch` root (`result_batch_id`) | Covers submissions belonging to that root only. It does not use a submission/version ID or transfer to a corrected new root. |
| Academic context | Complete `programme_id` + `class_id` + `academic_session_id` tuple | Each value must exist in the batch's captured context and match exactly. `class_id` references `SchoolClass`; the programme/class pair must be valid through `ClassProgrammeContext`. The session selector may match across periods within that session. |

The approved rule fixes the conceptual target and valid association. It does not select the logical key, foreign-key, or constraint pattern; that remains for Milestone D design.

All tuple dimensions are mandatory. An omitted dimension is not a wildcard; no parent/child inference or combining of separate grants is allowed. Each grant is independently evaluated. If multiple grants match, record the single grant used. Every target and relationship must be same-school. Explicit Principal assignment, active account/membership and required permission, dates, revocation, Principal authority lifecycle, approval audit, and teacher self-approval prohibition remain in force.

## 2. Approved academic-context rules

| State or case | Approved rule | History and approval effect |
|---|---|---|
| Draft before first submission | Context may be edited only if no active delegation matches the old or proposed context. Otherwise block the edit until the Principal explicitly revokes each matching grant. Never revoke silently; audit the attempted edit and revocations. | Keeps delegation meaning stable while the draft remains mutable. Each grant is evaluated independently. |
| Submitted / under review | First submission freezes context and the submitted version. Review, return, and completion apply to that exact immutable version. A return creates a new correction draft; submitted content is not edited in place. | Preserves what was reviewed. A returned correction must be resubmitted and reviewed again. |
| Approved | Approval belongs to the exact reviewed version. A same-context correction creates a new version and requires a new review and approval cycle. | Earlier approvals remain tied to the earlier version; approval is not inherited. |
| Published | Preserve the published snapshot and event history. A correction follows a new submission/review/approval cycle and is published as a new result. | New publication does not rewrite the prior snapshot. |
| Material context error after submission | Material means a correction changes academic identity or authorization meaning. Examples: wrong programme, class, session, period if result identity changes, subject, or another association affecting ownership/applicability. A minor descriptive correction that does not change academic identity does not automatically require a new root. Create a new stable root linked to the original; record classification, reason, responsible authority, authorized actor, and correction history. | Original root and complete history remain. The new root requires a new submission and approval cycle and inherits no approval. Do not change submitted context under the original root. |
| Materially incorrect result already published | Preserve the snapshot and approval/publication/audit records; record invalidation or withdrawal status; restrict normal access; retain it for authorized historical/audit purposes. Publish corrected results only after required review and approval under the new root. | Protects history while preventing ordinary access to a result with incorrect academic identity. Notification and exceptional historical access remain open. |
| Existing delegation grants | An exact-batch grant remains with its original root and does not transfer. Evaluate tuple grants independently against the new root's complete context and current validity/permission. | No broader scope is inferred; record the grant used for any delegated approval. Earlier valid approvals remain historical records. |

## 3. Still-open decisions and validation

- Parent/student notification when a published result is restricted or corrected.
- Exceptional historical access to a restricted publication, including the responsible authority and audit expectations.
- Operational assignment of the authority responsible for materiality classification and correction approval; the record must capture that authority.
- School-specific batch dimensions/grouping and period structures.
- Other school-validation, retention, backup, recovery, identity-verification and operational questions in [DATABASE_OPEN_QUESTIONS.md](DATABASE_OPEN_QUESTIONS.md).

The approved decisions are captured in [PRE_MILESTONE_D_DECISION_RECORD.md](PRE_MILESTONE_D_DECISION_RECORD.md) and incorporated into the related conceptual specifications. Milestone C is accepted with minor carry-forward items; logical relational design must incorporate these rules before it is frozen.
