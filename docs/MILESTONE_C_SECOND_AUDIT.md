# Milestone C Second Independent Design Audit

**Audit scope:** Corrected conceptual database documentation and consistency with approved EduNexa product, academic workflow, grading, result approval, tenancy and security requirements.

**Limit:** This is a documentation audit. It does not establish that any architecture, authorization, database, or security control has been implemented or tested.

## 1. Executive summary

The second review confirms that the six major findings from the first audit have been addressed in the conceptual documentation. The draft/submission split, session/period distinction, configurable relationship optionality, student and guardian identity links, and stable batch-context rule are now consistently explained across the main model, relationship specification, ownership guidance and schema inventory.

No Critical or Major design defect was found. One **Minor** modeling clarification remains: delegation scope clauses are well specified in prose and in the schema inventory, but the ERD does not draw their typed references to the batch or programme/class/session selector entities, and the relationship catalog names `ClassProgrammeContext` where the approved scope wording says `class`. The conceptual intent is recoverable, but the selector identity should be made explicit before keys and foreign keys are selected.

Several **Open decisions** are intentionally retained. In particular, the delegation guard on draft context changes and the new-root treatment of a materially incorrect submitted context are still recommendations requiring product-owner sign-off. School-specific academic structures, batch grain, entry grain and identity verification also need evidence. These are not design defects where the documents correctly leave them open.

**Final decision: Ready to close with minor issues carried into logical design.** This closes the conceptual documentation pass, not the product decisions or school validation. Do not freeze logical keys, relationships or RLS mappings until the open gates in Section 6 are resolved or explicitly accepted by their decision owners.

## 2. Documents inspected

### Milestone C documents

- `docs/MILESTONE_C_DESIGN_AUDIT.md`
- `docs/MILESTONE_C_REFINEMENT_REPORT.md`
- `docs/CONCEPTUAL_DATA_MODEL.md`
- `docs/ENTITY_RELATIONSHIP_SPEC.md`
- `docs/DATA_OWNERSHIP_AND_RELATIONSHIPS.md`
- `docs/DATABASE_DESIGN_DECISIONS.md`
- `docs/DATABASE_OPEN_QUESTIONS.md`
- `docs/DATABASE_SCHEMA.md`

### Authoritative requirements consulted

- `docs/PRODUCT_REQUIREMENTS.md`
- `docs/ACADEMIC_WORKFLOW_SPEC.md`
- `docs/GRADING_CONFIGURATION_SPEC.md`
- `docs/RESULT_CALCULATION_RULES.md`
- `docs/RESULT_APPROVAL_WORKFLOW.md`
- `docs/USER_ROLES_AND_PERMISSIONS.md`
- `docs/TENANT_ISOLATION_SPEC.md`
- `docs/RLS_POLICY_DESIGN.md`
- `docs/SECURITY_ARCHITECTURE.md`
- `docs/SECURITY_REQUIREMENTS.md`
- `docs/AUTHENTICATION_AND_AUTHORIZATION.md`

The first audit and refinement report were used as review history, not treated as proof that their recommendations had been correctly applied.

## 3. Verification of the six original findings

| Original finding | Correction and exact location | Result | Remaining weakness or ambiguity |
|---|---|---|---|
| **M1 — Drafts and immutable submissions were conflated.** | `CONCEPTUAL_DATA_MODEL.md`, “Assessment, result, and governance,” “Result version states and lifecycle,” and “Data lifecycle and immutability”; `ENTITY_RELATIONSHIP_SPEC.md`, “Assessment and result lifecycle”; `DATABASE_SCHEMA.md`, “Assessment and results.” Mutable `ResultDraft` and draft entries are separate from immutable `ResultSubmissionVersion` and entry snapshots. Review, approval and publication target the exact submitted version. A returned version seeds a new correction draft; resubmission creates a new version and repeats review and approval. | **Complete at conceptual level.** A batch can have no draft/version yet; a draft can produce zero or one submitted version; a submitted version can contain zero or more entries until batch-specific validation rules are settled. | Concurrent active drafts and the exact entry uniqueness grain remain intentionally unspecified. The model correctly says server workflow must prevent conflicting submissions and school policy determines completeness; logical design must define concurrency/version sequencing. These are not contradictions. |
| **M2 — Academic session and period were not consistently distinguished.** | `CONCEPTUAL_DATA_MODEL.md`, “School profile, branding, and configurable academics” and ERD; `ENTITY_RELATIONSHIP_SPEC.md`, “Configurable academic structure”; `DATABASE_DESIGN_DECISIONS.md`, “Academic session and period distinction”; `DATABASE_SCHEMA.md`, “Configurable academics.” Session is the overarching cycle; period is a configurable subdivision. Delegation `academic_session_id` is explicitly the session concept. | **Complete as a conceptual distinction.** No term count, naming convention or universal calendar is imposed. | The recommended relationship has every period belong to one session, while the open questions correctly ask whether participating schools require exceptions. The ERD encodes the recommended cardinality. Confirm the recommendation against schools before logical design; this is an open practice question, not an inconsistency. |
| **M3 — ERD mandatory academic links conflicted with configurable/optional prose.** | `CONCEPTUAL_DATA_MODEL.md`, ERD and note immediately below it; `ENTITY_RELATIONSHIP_SPEC.md`, “Configurable academic structure,” “Students, enrolments, guardians, and staff,” and result lifecycle; `DATABASE_SCHEMA.md`, “Configurable academics” and “People and assignments.” Programme/class applicability uses optional `ClassProgrammeContext`; level, arm, enrolment placement, period, subject offering, draft, submission and entry participation are optional where requirements do not establish a minimum. | **Complete.** The ERD no longer requires every class to have a level or every enrolment to have a class. Its crow’s-foot legend defines optionality. | Some model cardinalities remain recommendations (notably one period per session and one context record per batch). The documents label these as recommended and preserve the relevant questions. No remaining contradictory mandatory class/level/enrolment edge was found. |
| **M4 — Student portal identity link was missing.** | `CONCEPTUAL_DATA_MODEL.md`, “Platform and tenant foundation,” “People and academic participation,” and ERD; `ENTITY_RELATIONSHIP_SPEC.md`, student account relationship; `DATA_OWNERSHIP_AND_RELATIONSHIPS.md`, “Students, guardians, enrolments and student accounts”; `DATABASE_DESIGN_DECISIONS.md`, “Student and guardian account links.” An optional `StudentAccountLink` connects the school student to a same-school membership with Student permission. | **Complete at conceptual level.** The academic record can exist without login; suspension or link removal revokes access without erasing history. Student access is to the linked record. | Whether one student record can have multiple active logins, or one membership can link to several student records, remains open. The recommended one-active-link constraint is not presented as confirmed policy. Verification and lifecycle procedures must be settled before student portal authorization is finalized. |
| **M5 — Batch-context mutation rules conflicted.** | `CONCEPTUAL_DATA_MODEL.md`, “Result identity and version relationship,” ERD note, lifecycle table and immutability rules; `DATA_OWNERSHIP_AND_RELATIONSHIPS.md`, “Result context and lifecycle ownership”; `DATABASE_DESIGN_DECISIONS.md`, “Result-batch context lifecycle”; `DATABASE_SCHEMA.md`, “Assessment and results” and “Integrity and lifecycle rules.” Unchanged-context corrections keep the stable root and create a new draft/version. The proposed rule freezes context at first submission; a materially wrong submitted context uses a new linked root with an audited reason. | **Consistent as a recommendation; not yet an approved product decision.** The model no longer offers conflicting same-root context-version alternatives. Batch-ID delegation cannot transfer to a new root; tuple delegation matches a complete context tuple. | The pre-submission rule blocking context edits while an active grant matches old or proposed context, and the post-submission new-root rule, both explicitly require product sign-off. They affect batch identity and delegation semantics and must be ratified before logical design treats them as requirements. This is classified as **Open decision**, not a defect in cross-document consistency. |
| **M6 — Guardian identity ownership was ambiguous.** | `CONCEPTUAL_DATA_MODEL.md`, guardian profile and student-guardian entities plus ERD; `ENTITY_RELATIONSHIP_SPEC.md`, identity and relationship rows; `DATA_OWNERSHIP_AND_RELATIONSHIPS.md`, same-school invariants and “Global identity and multi-school membership”; `DATABASE_DESIGN_DECISIONS.md`, “Student and guardian account links.” The model uses a school-owned guardian profile, an optional global identity reference, and explicit per-learner `StudentGuardianLink`. | **Complete at conceptual level.** A global identity alone is not an authorization edge. Each sibling relationship is separate, same-school and independently verified. | Verification method, evidence retention, identity sharing across schools and relationship revocation remain open privacy/operational decisions. The model does not infer sibling or cross-school access. |

## 4. Additional consistency review

### Result lifecycle and historical reproducibility

The conceptual documents consistently distinguish the stable school-owned batch root from immutable ordered submission versions. Submission freezes entries, captured context, submitter and exact configuration references. Examination Officer review/return/completion, Principal approval, and authorized publication are actions against the exact version; publication is a separate permission. Approval and publication are linked to the specific submission version and snapshots. Corrections preserve the old history and create a new approval cycle. The grading and calculation documents require exact configuration provenance and distinguish blank, missing, absent, exempt and numeric zero; the conceptual entries and snapshots retain these distinctions.

No contradiction was found with the approved Teacher → Examination Officer → Principal or eligible delegate → authorized publication path. Whether one version may receive multiple successful approvals, partial publication is allowed, or a publication can be withdrawn remains policy/open workflow detail rather than a conceptual model defect.

### Delegated approval

The model preserves the confirmed rule set in `RESULT_APPROVAL_WORKFLOW.md`, `USER_ROLES_AND_PERMISSIONS.md`, `DATABASE_SCHEMA.md` and `ENTITY_RELATIONSHIP_SPEC.md`: a scope clause is one exact stable batch ID or one complete programme/class/session tuple; missing values are not wildcards; scopes from separate grants are never combined; validity uses captured school timezone boundaries; revocation and Principal authority loss are serialized with approval; the actor and exact grant are recorded; and a teacher cannot approve their own submitted version. Overlapping grants allow one individually matching grant to be selected and recorded.

The main ERD shows delegation-to-clause and delegation-to-approval relationships, but does not draw clause-to-selector relationships. The schema inventory names `programme_id`, `class_id` and `academic_session_id`, while the relationship catalog describes the academic selector through `ClassProgrammeContext`. Because a class can be associated with a programme through that context, the intent is plausible, but the exact stable class target is not visually or terminologically canonicalized. See Minor finding N1.

### Tenant isolation, identity and security boundaries

The documents consistently require shared PostgreSQL with logical school isolation, stable tenant identity, same-school relationships, server-side authorization, RLS, private storage and cross-tenant tests. Identity is distinct from school membership and school data ownership. Student/guardian access depends on explicit same-school links. Platform Super Admin authority is separate from school authority; exceptional support access has a distinct, narrow, time-limited authorization and audit trail. MFA/session and secure recovery policies are described as requirements, not implementation evidence.

No implicit access path from a platform identity, school selector, URL, storage path, platform role, or sibling relationship was identified in the conceptual model. The relationship and ownership documents require same-school checks on associations, versions, actors, delegation, reports and storage owners.

### Academic flexibility

The model does not hardcode programme hierarchies, class names, subject catalogs, class arms, period counts, assessment components, or grading scales. `ClassProgrammeContext` permits a school-configured relationship between class and programme with optional level. Subject offerings and assessment plans express context without requiring programme-specific grading configurations. Batch context dimensions and multi-offering cases are left to validated batch types. This aligns with Nursery, Primary, Secondary, Islamiyya and combined institutions without asserting school practices.

### Terminology and cross-document consistency

The main lifecycle and identity terms are now broadly consistent: `ResultBatch`, `ResultDraft`, `ResultSubmissionVersion`, `ResultEntryVersion`, `AcademicSession`, `AcademicPeriod`, `SchoolStudent`, `SchoolGuardianProfile`, and explicit link entities. The schema inventory uses table-style plural names for these concepts; that is a naming translation, not a lifecycle contradiction. The remaining class versus class-programme-context wording in delegation scope is captured as N1. No other contradiction with the consulted approved requirements was found.

## 5. Remaining findings

### Critical

None identified.

### Major

None identified. The six first-audit Major findings are resolved as documentation inconsistencies. The context lifecycle policy remains an Open decision and is not silently treated as confirmed.

### Minor

**N1 — Canonicalize typed delegation-scope relationships.** `CONCEPTUAL_DATA_MODEL.md`, “Conceptual relationship diagram,” connects `APPROVAL_DELEGATION` to `DELEGATION_SCOPE_CLAUSE`, but does not depict the clause’s selector edges. `DATABASE_SCHEMA.md`, “Assessment and results,” identifies the tuple as `programme_id + class_id + academic_session_id`; `ENTITY_RELATIONSHIP_SPEC.md`, “Assessment and result lifecycle,” names `ClassProgrammeContext` as the class-side selector. State whether the clause references a stable `SchoolClass` plus programme separately, or a `ClassProgrammeContext` that identifies the class/programme pair, and make the same-school FK path explicit in the ERD/spec. This is a minor refinement because the exact tuple and same-school intent are already documented, but it should be canonical before logical keys are selected.

### Open decisions

These are deliberately not classified as defects because the documents preserve them as unresolved rather than inventing school policy:

- Product owner to approve or reject the draft-context delegation guard and the new-root rule for materially incorrect submitted context (`DATABASE_OPEN_QUESTIONS.md`, “Academic structure and calendars”; `DATABASE_DESIGN_DECISIONS.md`, “Result-batch context lifecycle”).
- School validation of session/period calendars, optional structures, class identity sharing, enrolment placement, batch grouping, required batch dimensions, multi-offering behavior, entry grain, completeness and empty-submission rules.
- Product and school decision on student account-link cardinalities and guardian verification/identity sharing.
- School validation of grading scope, aggregation, precision/rounding and missing/absent/exempt semantics; examples remain unvalidated until supplied by schools.
- Product/security operations decisions on audit correlation/retention, archival/deletion, legal hold, report correction visibility, support-access operations and publication/withdrawal policy.

## 6. Recommended corrections and gates

1. Before logical key design, update `CONCEPTUAL_DATA_MODEL.md`’s ERD and `ENTITY_RELATIONSHIP_SPEC.md` so each `DelegationScopeClause` has explicit typed references to either the stable batch root or the exact academic selector. Use one canonical definition for the class dimension (`SchoolClass` or `ClassProgrammeContext`) across `DATABASE_SCHEMA.md` and the relationship catalog, with same-school invariants stated.
2. Obtain product-owner approval for the two context-lifecycle recommendations in `DATABASE_DESIGN_DECISIONS.md`, “Result-batch context lifecycle.” If not approved, record the replacement behavior and re-check its effect on batch-ID delegation and historical result versions.
3. Carry the school-validation questions in `DATABASE_OPEN_QUESTIONS.md` into field research. Do not convert example data or one school's terminology into universal defaults.
4. During logical design, define uniqueness/concurrency for active drafts and submission version sequence, and identify the durable event/correlation references linking workflow events to security audit events.

## 7. Final readiness decision

**Ready to close with minor issues carried into logical design.** The original six major inconsistencies are corrected, the model aligns with confirmed requirements, and unresolved school practices are represented as open questions instead of invented rules. N1 can be resolved while defining logical relationships.

Closure does not mean that the context-lifecycle recommendations have become approved requirements, or that the relational design is ready to freeze. Before logical keys, foreign keys, transaction boundaries or RLS mappings are treated as authoritative, product owners must decide the context-lifecycle behavior and the team must canonicalize the delegation class selector. No implementation or security test evidence is claimed.

## Subsequent product-owner decision update — 4 December 2026

The findings above describe the documentation state at the time of this audit. The Product Owner subsequently approved Decisions A, B and C, including the published-result access restriction, in [PRE_MILESTONE_D_DECISION_RECORD.md](PRE_MILESTONE_D_DECISION_RECORD.md). The draft-context guard and new-root rule are therefore no longer open product decisions, and N1's `SchoolClass` selector has been resolved conceptually. Remaining school-validation and operational questions are still open. The original audit findings are retained as historical review evidence; current specifications carry the approved decisions forward.
