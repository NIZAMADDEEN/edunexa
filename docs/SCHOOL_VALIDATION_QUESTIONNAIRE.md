# School Validation Questionnaire

Use this guide to learn actual school practice. Ask participants to describe a recent real process, then compare their description with any written policy or redacted artifact they choose to share. Do not lead with EduNexa's proposed workflow as if it were already decided. Do not record identifiable student details.

## Confirmed product rules versus research evidence

The following are confirmed EduNexa requirements and are not questions about whether the product should support them: school-configured grading; no automatic conversion of missing scores to zero; Teacher → Examination Officer → Principal approval; explicit, scoped, dated, revocable, auditable Principal delegation to an active staff member with the required permission; no teacher approval of their own submitted result; no automatic or unrestricted delegation or extra approval stage; configurable academic structures; and no campuses in the first release.

Interview questions below investigate what each school currently does and what configuration values or operational details it needs. Record existing practice separately from the confirmed product rule and from a requested product change. If practices differ from the confirmed rules, document the gap; do not treat the interview as changing the requirement.

## Interview record

| Field | Response |
|---|---|
| Institution code (no student names) | |
| Profile(s): Nursery/Primary, Secondary, Islamiyya, combined | |
| Location/context and date | |
| Participant role(s) | |
| Interviewer | |
| Academic period discussed | |
| Evidence reviewed (redacted artifact / walkthrough / verbal) | |
| Participant-approved summary date | |

For each answer, note: **practice described**, **variation/exceptions**, **written or informal**, **evidence/source**, **confidence (high/medium/low)**, **product implication**, and **follow-up owner/date**.

## Questions for school owners and administrators

1. What education programmes does the school operate? Which academic structures are shared, and which differ?
2. How are sessions/years and terms named and dated? Are there exceptions or non-standard periods?
3. How do learners enter, move between classes/programmes, transfer, pause, or leave? What history must remain available?
4. How are classes, arms/sections, levels, subjects, and learning areas defined and changed during a year?
5. How are teachers assigned and reassigned? Who can see each learner's personal information and academic records?
6. What student information is essential for administration? What should never be collected or shown broadly?
7. Which reports do you issue, to whom, and how are branding and report layouts decided?
8. How are results corrected after publication? Who authorizes the change, and what history must be retained?
9. What devices and connectivity do staff commonly rely on? What happens when entry work is interrupted?
10. What would make a school consider adopting or not adopting a paid SaaS service? Which support and subscription expectations matter?
11. How are final result-approval responsibilities currently assigned and communicated? What records show who is authorized?
12. What exact programme, class, academic-session, or result-batch references would an approval assignment need to identify? Which dimensions are meaningful in your process?

## Questions for principals

1. Walk through the last result cycle from assessment setup to families receiving reports. Who acted at each step?
2. What does approval mean in your school, and what evidence do you need before approving?
3. Can the same person ever enter, review, approve, or publish? Under what circumstances and safeguards?
4. What should happen when you return a result for correction? How should reasons and changes be recorded?
5. What changes, if any, may be made after approval or publication? Who must approve them?
6. What does a report need to communicate? Which content is required, optional, or inappropriate?
7. How are progression decisions made and recorded? Which are based on results versus other school policy?
8. What delays or errors occur in the current process, and how do you know?
9. How are approval responsibilities assigned today? If you were selecting a staff member for a temporary delegated approval, which staff member(s) would you select and why? Record the school role and duties, not personal details beyond what research requires.
10. Which exact programmes, classes, academic sessions, and/or result batches should that person be able to approve? Give a concrete example and explain how you would know a result is outside the intended scope.
11. How are temporary responsibilities started, communicated, monitored, and ended today? What timezone is configured for this school, and is it appropriate for displaying inclusive start/expiry dates? How would you revoke early, and what confirmation or record would you expect?
12. If two temporary approval assignments overlap, how is the authorized approver chosen or how should the system avoid confusion? The product must evaluate each delegation independently and must not combine them into a broader scope; ask how that behavior fits school operations.
13. What evidence should show who delegated, to whom, the scope and validity dates, any revocation, and who actually approved a result?

## Questions for Examination Officers

1. What defines a result batch in your school: subject, class, period, programme, or another unit?
2. What information and checks do you use when reviewing a submitted set?
3. How do you identify missing, absent, exempt, duplicate, invalid, or late scores?
4. What grading configuration is used, and who defines and approves changes to it?
5. Are assessment components or maxima different by subject, class, programme, or period? Please describe a real example.
6. How do you return results for correction and verify that the correction addressed the issue?
7. What prevents marks changing after you complete review? What evidence should be retained?
8. What reports, summaries, or exception lists would help, and what should remain restricted?
9. Please walk through one recent result example using redacted or synthetic values: list each component, maximum score, entered score/status, any aggregation, grade boundary and remark. What checks did you perform?
10. Show (or describe) a value exactly on either side of a grade boundary. Which grade/remark did the school assign, and was the boundary inclusive or exclusive?
11. Give an example where rounding changed or could change the displayed total or grade. At what calculation stage and to what precision was rounding applied?
12. For missing, absent, exempt, and numeric-zero cases, what does each mean in this school, who records it, and how does it affect completeness, calculation, review, and the report? Do not infer behavior for cases the school does not use.

## Questions for teachers

1. How do you receive your class/subject roster and assessment requirements?
2. How do you currently record, calculate, check, and submit results?
3. What are the most common causes of entry or calculation errors?
4. How do you represent missing work, absence, exemption, or a score of zero? Who decides the meaning?
5. What feedback do you receive when results are returned? What is confusing or difficult to correct?
6. Which phone/device and browser do you use for school work? How reliable is connectivity in the places you work?
7. What should happen if a connection drops while entering or saving marks?
8. What information do you need to see to avoid entering marks for the wrong period, class, subject, or learner?
9. What should remain locked after submission, and what correction path is practical?
10. For a real or synthetic example, what component maximums and score precision do you work with? How do you calculate totals, apply rounding, and decide a grade at a boundary? Please describe the steps rather than only giving the final answer.
11. How do you distinguish no entry, a missing score, absence, exemption, and a numeric zero in your current records? What happens to each before you submit?

## Difference and decision log

| Topic | School/profile | Practice A | Practice B / exception | Evidence | Confirmed product need or local variation? | Open question / owner |
|---|---|---|---|---|---|---|
| | | | | | | |

Do not resolve differences by selecting the most common answer without review. Identify whether EduNexa should support configuration, define an initial release boundary, or defer a capability. Escalate privacy, permission, and academic-integrity conflicts for explicit product decision.

## Grading example capture sheet

Use one row per assessment component and avoid student identifiers. Capture an actual redacted example only with permission; otherwise mark it **synthetic**.

| Field | Record |
|---|---|
| School/profile and participant role | |
| Example source: redacted artifact / walkthrough / synthetic | |
| Assessment component and maximum | |
| Score or status (zero / missing / absent / exempt / other) | |
| Aggregation steps and intermediate values | |
| Precision at entry and calculation stages | |
| Rounding method and stage | |
| Grade boundary value and expected grade/remark | |
| Reported final value and participant-confirmed explanation | |
| Exception, confidence, and follow-up question | |

