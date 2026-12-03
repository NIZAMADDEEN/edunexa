# Academic Test Scenarios

All numbers and grade bands below are **illustrative only**. They are not verified Nigerian school standards and must not become defaults. Replace them with school-approved examples during validation.

## Illustrative configurations

### Configuration A — direct total (illustrative)

- Components: Coursework maximum 20; Examination maximum 80.
- Aggregation: add valid numeric component scores.
- Grade bands (illustrative): 70–100 = A / “Excellent”; 50–<70 = B / “Good”; 0–<50 = C / “Needs review”.
- Precision: whole-number marks; no intermediate rounding.
- Missing/absent/exempt: deliberately unresolved until the school specifies behavior; never infer zero.

### Configuration B — normalized component average (illustrative)

- Components: Portfolio maximum 25; Examination maximum 75.
- Aggregation: normalize each numeric score to a percentage and average the two equally, if and only if the school configures this method.
- Illustrative grade bands: 80–100 = A; 60–<80 = B; 0–<60 = C.
- Precision and rounding: final percentage to one decimal using an explicitly selected school rule.
- Missing/absent/exempt: school-defined; test each selected behavior independently.

## Calculation and entry cases

| ID | Scenario | Expected behavior to verify |
|---|---|---|
| G01 | Same raw scores processed under Configuration A and B | Outcomes follow each selected method; system does not apply one universal formula. |
| G02 | Different component sets and maxima in two school configurations | Validate against the active configuration; no component/maxima hardcoding. |
| G03 | Score equals zero | Accept as numeric zero when within range; distinguish it from blank, absent, and exempt. |
| G04 | Score equals configured maximum | Accept and calculate using the pinned configuration. |
| G05 | Score exceeds maximum or is below minimum | Reject or require an explicitly configured exception path; no silent clamping. |
| G06 | Input has more decimal places than allowed | Apply the configured entry rule (reject or permitted precision); do not silently round unless policy says so. |
| G07 | Missing score | Do not treat as zero automatically. Apply configured completeness and calculation behavior or block activation/submission if undefined. |
| G08 | Student marked absent | Preserve absence state; apply only the school's configured consequence. |
| G09 | Component marked exempt | Preserve exemption; use configured denominator/aggregation behavior. |
| G10 | Grade value exactly at each lower/upper boundary | Map to exactly one grade using explicit inclusivity; no overlaps or gaps unless policy defines an unmapped outcome. |
| G11 | Rounding tie at selected precision | Produce deterministic result using the configured stage and mode; retain inputs and output provenance. |
| G12 | Scheme edited after draft creation | Draft remains tied to its original version or is explicitly migrated through an authorized action; never silently recalculate. |

## Worked illustrative examples

- **Configuration A:** Coursework 14/20 and Examination 61/80 give a direct total of 75/100 under that example's configured sum rule. The example A band maps 75 to A. This is not a recommended grading standard.
- **Configuration B:** Portfolio 20/25 is 80%; Examination 60/75 is 80%; equal average is 80.0% before any configured final rounding. The example B band maps 80.0% to A. This is not a recommended grading standard.
- **Missing case:** If Coursework is blank and Examination is 61/80, expected output is not “61” or an automatic zero contribution unless the school's configured missing-score rule explicitly defines that outcome. If undefined, validation should flag the result as unresolved.
- **Exemption case:** If Portfolio is exempt in Configuration B, do not average the remaining component automatically unless the approved school rule specifies denominator adjustment.

## Workflow and history cases

| ID | Scenario | Expected behavior to verify |
|---|---|---|
| W01 | Assigned Teacher submits complete valid entries | Create immutable submitted version with actor, time, and configuration references. |
| W02 | Unassigned teacher submits | Deny; no state change. |
| W03 | Teacher attempts to approve own submission | Deny regardless of UI; record security-relevant attempt according to audit policy. |
| W04 | Examination Officer returns submission | Require reason; preserve original submitted version; create correction path. |
| W05 | Officer marks review complete | Mark exact version Reviewed, not Approved. |
| W06 | Principal approves different/stale version | Deny; require review of current submitted version. |
| W07 | Teacher edits a submitted version directly | Deny; correction must use returned/new version path. |
| W08 | Authorized publisher publishes before approval | Deny. |
| W09 | Score changes after approval but before publication | Invalidate approval for old version; require renewed review and approval. |
| W10 | Published score correction | Preserve prior publication; create reasoned new version, re-review, re-approval, and explicit new publication. |
| W11 | Historical result opened after grading scheme changes | Reproduce outcome from the original pinned scheme version. |
| W12 | Concurrent stale save during submission | Prevent overwrite; return conflict and require refresh/reconciliation. |
| W13 | Cross-school user guesses result ID | Deny at server and database policy; no detail leakage. |
| W14 | Generated report compared with published snapshot | Identity, period, marks, grade, remarks, and version match; artifact remains access-controlled. |

## Delegated approval acceptance cases

For date-based cases, use the school's configured timezone and the documented inclusive local-date interval. Tests must verify server authorization and database enforcement, not only UI behavior.

| ID | Scenario | Expected behavior to verify |
|---|---|---|
| D01 | Active staff delegate with required permission approves a reviewed result fully covered by one current delegation | Allow the existing Principal approval transition; record actual actor, delegated capacity, delegation ID, result version, scope and time. |
| D02 | Result is outside one or more explicitly selected scope identifiers | Deny approval; do not infer scope from a parent programme/class/session or another matching partial selector. Record the denied attempt per audit policy. |
| D03 | A scope clause omits a required dimension | Deny an incomplete programme/class/session tuple. An exact batch clause is valid by itself; a complete tuple covers only batches in that exact tuple. Omitted dimensions never act as wildcards or infer parent/child scope. |
| D04 | Approval attempted before start date or after expiry date in the school's timezone | Deny. Verify start and expiry dates are inclusive local dates and that converted UTC boundaries are applied correctly. |
| D05 | Delegation has been revoked before expiry | Deny subsequent approval immediately after revocation commits; retain delegation and revocation audit details. |
| D06 | Selected delegate's account or school membership is inactive at approval time | Deny, even if the delegation date range otherwise covers the result. |
| D07 | Delegate lacks the required approval permission | Deny; delegation must not create unrelated or broader role permissions. |
| D08 | Two active delegations overlap and each independently covers the result | Permit under one individually matching delegation; record exactly which delegation authorized it. Do not merge scope selectors from separate records. If neither independently covers the result, deny. |
| D09 | Teacher who submitted the result attempts approval using a valid delegation | Deny based on actual actor versus submitter for that exact version. |
| D10 | Approval and revocation requests reach the system concurrently | Serialize against the delegation: if approval commits first while valid, it is recorded before revocation; if revocation commits first, approval is denied. Never authorize an approval after committed revocation; audit both outcomes. |
| D11 | Published result is corrected and republished | Preserve the original publication as superseded; create a new version and require submission, Examination Officer review, Principal or eligible delegated approval, then explicit publication. |
| D12 | Approval records inspected after a direct Principal approval and after delegated approval | Both identify the actual approving user and capacity; delegated approval also references the one delegation used. |

## School acceptance record

For each adopted scenario record school/profile, approved configuration version, input, expected output, reviewer role, approval date, exceptions, and evidence. A school-approved example validates that school's policy only; it does not establish a universal rule.

