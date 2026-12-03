# Figma Design Brief

## Goal

Validate the information architecture and highest-risk school/result workflows with real users before implementation. Figma is the source of truth for approved interaction patterns and design tokens during the initial design phase.

## Foundations and library

- Color styles from `BRAND_GUIDELINES.md`, including accessible semantic variants.
- Typography scale with readable body text and tabular/numeric mark styles.
- Spacing, grid, radii, elevation, responsive breakpoints, and icon rules.
- Components: buttons, inputs, selects, search, tables/cards, navigation, dialogs, status badges, tabs, pagination, toast/inline alerts, empty/loading/error states, permission-denied states, and accessible form validation.
- Document interaction states, keyboard behavior, touch dimensions, responsive variants, and content guidance.

## Required design areas

1. **School administration:** registration, school profile/branding, programmes, academic setup, users/memberships, student roster, teacher assignment.
2. **Teacher mobile portal:** Android-sized navigation, assigned classes, roster, assessment context, mark entry grid/form, autosave/offline interruption, submission confirmation and status.
3. **Results management:** exam officer validation/review, return feedback, principal approval, publication, revision, and audit view.
4. **Report cards:** school-branded report preview, accessible PDF hierarchy, marks/grades/remarks, status and version context.
5. **Parent/student portal:** authentication, linked learner selection, published results, report download, empty/not-yet-published state.
6. **Optional chatbot:** configuration/entitlement, entry point, consent/notice, safe handoff, unavailable state, and admin controls; do not imply student-data access.

## Prototype paths

Build clickable owner setup, teacher result entry on a small Android viewport, officer-to-principal approval, and guardian report viewing. Cover interruption, invalid score, returned batch, and unpublished result states.

## Validation

Test with teachers, examination officers, school administrators, principals, and a small group of parents/guardians. Include varied programmes and connectivity. Record task completion, confusion points, terminology, accessibility issues, and design decisions. Do not use real student records in prototype content.

