# Academic Workflow Specification

This is the proposed end-to-end workflow to validate with schools. Confirmed constraints are identified below; local structure, terminology, and policy remain configurable.

## Confirmed constraints

- One school may configure multiple programmes; Nursery, Primary, Secondary, and Islamiyya are in scope.
- Schools configure levels, classes, arms, subjects, assessment and grading rules.
- Multiple campuses are not in the initial release.
- Each school configures grading; the system does not require programme-specific schemes.
- Teacher submission, Examination Officer review, Principal approval, and authorized publication are separate standard stages. A teacher cannot approve their own submission.
- The Principal may explicitly delegate final approval to a selected staff member with an active account and the required scoped approval permission. Delegation defines exact scope values for applicable classes, programmes, academic sessions and/or result batches, has start and expiry dates, and may be revoked by the Principal before expiry. Expired or revoked delegation cannot authorize approval. Record delegator, delegate, scope, validity, revocation details, actual approving identity, and whether they acted as Principal or delegate. A delegate cannot approve a result they personally submitted. No automatic, unrestricted delegation or additional approval stage is allowed.
- Preserve configuration and published-result history.

## Proposed end-to-end workflow

### 1. School academic setup

An authorized school administrator creates or reviews the school academic configuration. Configuration changes are versioned and effective-dated. The school verifies that the academic year, periods, programmes, levels, classes/arms, subjects, and reporting needs are ready before enrolling learners or opening result entry.

### 2. Academic session and term creation

Create a session/year and its periods with school-chosen names, dates, order, and status. Validate date relationships and overlapping periods according to a policy established by that school. Lock or archive a period only through a defined administrative action; never silently rewrite its history.

### 3. Programme and level configuration

Create one or more school programmes and their configured academic levels. Names, ordering, and progression relationships are school-defined. Do not assume all programmes share a level structure.

### 4. Class and subject configuration

Configure classes and arms for the appropriate programme/level/period. Configure a subject catalog and period-specific subject offerings. Validate that offerings refer to the same school and an active period. Whether a subject is mandatory, elective, or otherwise grouped is a school policy decision.

### 5. Student enrolment

Create or import a student record, resolve possible duplicates, then create a period-scoped enrolment linked to the selected programme/class/arm. Record changes as history rather than overwriting past placements. Rules for partial-period changes and concurrent programme enrolment require validation.

### 6. Teacher and subject assignment

Assign an active school member with teacher permissions to a class/subject offering and effective dates. Validate tenant membership, assignment scope, and period. Reassignment does not rewrite past authorship or submissions.

### 7. Assessment configuration

Authorized staff select or create school-configured assessment and grading versions. Define components, maxima, aggregation, precision, rounding, grade boundaries, remarks, and missing/absent/exempt behavior. Validate the configuration and preview representative results before opening entry. A grading scheme may be reused across programmes if the school chooses; separate schemes are not required by product policy.

### 8. Score entry

An assigned teacher opens the correct school, period, offering, and roster. The interface displays the active scheme/version and allowed maximum per component. Teacher saves a draft; each entry records its author and version. Numeric zero is distinct from blank, absent, exempt, or not assessed.

### 9. Score validation

Validate enrolment and offering scope, component membership, numeric range, permitted precision, required-value policy, and configuration version. Show errors before submission. Rules for incomplete batches and exceptions are school-configured after validation research; the system must not silently fill blanks.

### 10. Teacher submission

Teacher confirms the target period/offering and submits a specific immutable set/version of entries. Server verifies current assignment and membership, completeness policy, and that no conflicting edit occurred. Submission records actor, time, configuration versions, validation outcome, and stable entry-set reference. Teacher can no longer edit that submitted version.

### 11. Examination Officer review

An authorized Examination Officer reviews the exact submitted version, scope, validation summary, exceptions, and sampled/full values according to school policy. They may return it with a reason or record review complete. Review completion is not principal approval. The Officer cannot alter teacher-authored marks in place or approve as Principal. In the proposed model, rejection as a final decision is reserved for the Principal stage; the school must validate whether a separate rejection outcome is needed.

### 12. Principal approval

An authorized Principal reviews the version marked review-complete and approves, returns for correction, or rejects it with a recorded reason. The Principal may instead have a currently authorized delegated approver perform the same final approval action, within that delegation's exact scope and validity period. The Principal explicitly selects the staff member, who must have an active account and the required permission. Each delegation scope clause must identify either one stable result-batch ID or one exact `programme_id` + `class_id` (`SchoolClass`) + `academic_session_id` tuple. The class and programme must have a valid same-school `ClassProgrammeContext` association. A result matches one clause in one delegation; multiple clauses are an explicit list, not a Cartesian product. An omitted dimension is not a wildcard: an incomplete tuple is invalid, while an omitted batch in a complete tuple covers only batches belonging to that exact tuple. No parent/child scope is inferred and separate delegations cannot be combined to broaden access. If more than one delegation independently covers the result, the approver acts under one recorded delegation. Dates are inclusive local calendar dates in the school's configured timezone, converted to stable UTC boundaries. The Principal may revoke before expiry; revocation takes effect when recorded, and expired or revoked delegation no longer authorizes a subsequent approval. Approval and revocation are serialized: the first committed action determines whether approval is permitted, and both outcomes are audited. Record delegator, delegate, scope, validity, revocation details, and for each approval the actual approving user's identity and whether they acted as Principal or delegated approver. A teacher may not approve a result they personally submitted, including through delegation. Delegation does not create an additional approval stage and is never automatic or unrestricted. Return means the result may be corrected through a new version and resubmitted. Rejection means this submitted version will not proceed; it remains immutable and retained, and any later attempt requires a new version and a new submission. Approval applies only to that exact immutable version. Any score/configuration change requires a new submission/review path.

### 13. Result publication

An authorized publisher publishes only an approved snapshot for an explicitly selected scope. The system verifies approval, version consistency, audience/scope, and publication permission. Record publisher, time, scope, and snapshot. Publication visibility for each future portal or report channel must follow its own authorization rules.

### 14. Report generation

Generate a branded report from the published snapshot and pinned template/configuration version. Verify that identity, period, values, grades, and remarks match the snapshot. Store artifacts privately, tenant-scoped, and access-controlled. Regeneration must preserve or clearly supersede artifact versions without changing the academic result.

### 15. Corrections and historical records

Before publication, correct through the authorized workflow, creating a new version and repeating review/approval. After publication, a same-context correction creates a new version with reason, retains the prior snapshot, repeats review and Principal or eligible delegated approval, then explicitly republishes. Do not edit a published snapshot in place.

**Approved Product Owner decision (2026-12-04):** If a context error discovered after submission changes the result's academic identity or authorization meaning, preserve the original batch/history and create a new stable batch root linked to it. Record materiality classification, reason, responsible authority, authorized actor and correction history; the new root requires a new submission, Examination Officer review and final approval by the Principal or eligible delegated approver. A minor descriptive correction that does not change academic identity does not automatically require a new root. If a materially incorrect result has already been published, preserve its snapshot and approval/publication/audit records, record invalidation or withdrawal status, restrict normal access, and retain it for authorized historical/audit use. Parent/student notification and exceptional historical access remain open. The exact new-root and publication restrictions are also specified in `PRE_MILESTONE_D_DECISION_RECORD.md`.

## Required system controls

- Every action is scoped to tenant, active membership, permission, assignment, period, and record state.
- Every state-changing action is atomic with its audit event and version reference.
- Use optimistic concurrency or equivalent detection so stale edits cannot overwrite later work.
- RLS independently enforces tenant data access; service/UI checks alone are insufficient.
- Published output is reproducible from retained input and configuration versions.

## School-specific items to validate

Batch definition (per class/subject/term or other), completeness rules, reviewer checklist, who may publish, return versus rejection language, report visibility, progression and transfer handling, and correction-history visibility. Delegation controls are confirmed requirements; school validation should inform how the specified scope is expressed in school workflows, without removing the required scope, dates, revocation, audit, or self-approval protection.

