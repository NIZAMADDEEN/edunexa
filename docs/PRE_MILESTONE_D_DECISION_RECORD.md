# Pre-Milestone D Product-Owner Decision Record

**Decision date:** 4 December 2026  
**Status:** Approved  
**Project:** EduNexa — School Management SaaS Platform

This record captures the product-owner approvals that authorize consistent updates to the conceptual database documentation. It does not authorize SQL, migrations, database or application implementation, security testing, or design work in Figma.

## Decision A — Active delegation and draft context changes

**Approved rule:** A draft result batch's academic context cannot be changed while an active delegation matches either its existing or proposed context. The Principal must explicitly revoke each matching delegation before the edit proceeds.

The system must identify matching grants; must not revoke them silently; must check each grant independently; and must audit the attempted context change and relevant authorized revocations. Exact-batch and complete academic-context scopes retain distinct meanings. Separate grants must not be combined to broaden authorization.

An exact-batch grant remains associated with its stable batch root. An academic-context grant matches only the complete programme/class/academic-session tuple.

## Decision B — Materially incorrect academic context after submission

**Approved with clarification:** When a materially incorrect academic context is discovered after submission, preserve the original batch and its history and correct it under a new stable batch root linked to the original. Never silently change or replace submitted context under the original root.

A context error is material when correction changes the academic identity or authorization meaning of the batch. Examples include an incorrect programme, class, academic session, period where it changes result identity, subject, or another association affecting result ownership or applicability. A minor descriptive correction that does not change academic identity does not automatically require a new root. Record the classification, reason, responsible authority, and correction history.

The new root must have corrected context, identify the original root, record the reason and authorized actor, and complete a new submission, Examination Officer review, and Principal approval cycle. It does not inherit approval. Preserve the original batch, approvals, publications, and audit history. Evaluate grants independently against the new root and its context. An exact-batch grant for the original root does not transfer. A tuple grant may authorize the new root only if the full tuple matches and the grant remains valid, active, unrevoked, permitted, and otherwise authorized at approval time.

### Materially incorrect published results

**Approved policy:** Restrict normal access to the incorrect publication while preserving its historical snapshot, approval, publication, and audit records. Record invalidation or withdrawal status. Retain the record for authorized historical and audit access. Process the corrected result under a new batch root and normal workflow; publish it only after required review and approval.

Parent/student notification and exceptional historical access remain open product decisions.

## Decision C — Conceptual class selector

**Approved rule:** Use `SchoolClass` as the conceptual class target and `class_id` as its reference. `ClassProgrammeContext` establishes the valid association between that class and a programme, with optional level where applicable. A tuple scope requires all of `programme_id`, `class_id`, and `academic_session_id`. The logical database must enforce that the selected programme and class have a valid association through `ClassProgrammeContext`.

No partial tuple, inferred relationship, or omitted dimension acts as a wildcard. ERD, relationship specification, and schema terminology must be consistent.

## Existing requirements retained

These decisions do not change tenant isolation, immutable submissions, the Teacher → Examination Officer → Principal approval workflow, teacher self-approval prohibition, exact delegation scope and validity, revocation and Principal authority lifecycle, version-specific approval/publication history, historical grading configuration, or audit requirements.

## Still open

- School-specific academic batch grouping and required dimensions.
- Detailed academic-period structures.
- Parent/student notification for invalidated or corrected publications.
- Exceptional historical access to restricted publications.
- Student and guardian identity/relationship verification.
- Retention, backup, recovery, and other operational or school-validation questions already tracked in project documentation.

Milestone C remains accepted with minor carry-forward items. The approved rules must be incorporated before Milestone D's logical relational design is frozen.
