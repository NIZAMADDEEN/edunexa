# UI/UX Guidelines

## Experience principles

- Professional, calm, clear, and accessible; use plain language and familiar school terms validated with Nigerian users.
- Android-first for teacher work, with responsive layouts and touch targets suitable for phones.
- Reduce typing and navigation for repeated class result entry; provide visible progress, autosave status, and recoverable errors.
- Make school/programme/term context visible to prevent work in the wrong class or period.
- Distinguish draft, submitted, returned, approved, and published states in text and iconography as well as color.
- Never present a result as final until the approved workflow and calculation are complete.

## Accessibility and responsive behavior

Target WCAG 2.2 AA as the design goal. Ensure keyboard operation, labeled controls, visible focus, semantic headings, screen-reader status updates, sufficient contrast, scalable text, and non-color cues. Test on small screens, common Android browsers, and low-bandwidth connections. Avoid hover-only actions and dense desktop-style tables on phones.

## Key patterns

- Dashboard: role-specific tasks, selected school and period, clear outstanding work.
- Student lists: search/filter, pagination, privacy-conscious fields, clear empty/loading/error states.
- Forms: grouped fields, inline validation, save draft, confirmation before irreversible workflow changes.
- Result grids: sticky identity/context where useful, numeric keypad-friendly entry, per-cell validation, clear maximum marks, save feedback, and safe recovery from network interruption.
- Review: compare submitted values and validation summary; require reason for return/correction.
- Report preview: show student, school, period, and status; mark preview versus published document.
- Destructive/major actions: explain consequence and require confirmation; no dark patterns.

## Internationalization

Start with English UI. Validate terminology with public/private, faith-based, and different programme schools. Support configurable school name, logo, address, colors within accessible limits, date and number formats, and timezone. Additional languages and calendar conventions need discovery.

## States to design

Loading, empty, offline/interrupted, permission denied, validation failure, stale/conflicting edit, submission pending, returned with feedback, approved, published, and archived. Error messaging should be actionable without revealing sensitive data.

