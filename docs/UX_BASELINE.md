# Celestial — UX Baseline and Screen Inventory

This inventory is based on the Complete Application UX v1.0, then updated with the user's later screen-by-screen decisions. The approved interactive prototypes take precedence over earlier wireframes when they intentionally streamline a workflow.

## Teacher workspace — original inventory and current treatment

| ID | UX v1.0 screen | Current status / treatment |
|---|---|---|
| T01 | Home / Today | Integrated into the exact existing Celestial teacher app at `prototype/class-register.html`; reuses the existing header, drawer, theme and register data. User confirmed it works and is good for now; not formally locked. No timetable model exists yet. |
| T02 | Record lesson — context | Streamlined into the approved Class Register context; review if any separate step remains useful |
| T03 | Lesson record editor | Implemented as the approved Class Register + integrated Lesson Notes pop-up |
| T04 | Save result / session detail | To reconcile; avoid duplicate confirmation screens if status can be shown in the current workflow |
| T05 | Student directory | v1.2 approved and locked; student row opens the matching T06 profile directly. See `docs/locked-student-directory-v1.2.md` |
| T06 | Student profile — teacher view | v2 approved and locked; conditional guardian information, one Edit profile form and shared Additional Notes. See `docs/locked-student-profile-v2.md` |
| T07 | History — by date | Combined into approved History screen, default mode |
| T08 | History — by student | Combined into approved History screen, select a student then inspect that student's timeline |
| T09 | Lesson detail/edit | Approved and locked. Lesson-only detail/edit for Topic Covered, Homework and Remarks; lesson change history; no attendance controls. See `docs/locked-lesson-detail-t09.md`. |
| T10 | Profile & preferences | Interactive prototype added to the existing Account & Preferences route in `prototype/class-register.html`; teacher identity, theme preference, sign-out shown as unavailable until authentication exists. Awaiting review. |

## Administrator workspace — 17 screens

| ID | Screen | Main purpose |
|---|---|---|
| A01 | School overview | Students, teachers, recent lessons, provisional items and finance exceptions |
| A02 | Student directory | Search, filter, create, archive and open student |
| A03 | Student create/edit | Student master and guardians/contact details |
| A04 | Student profile | Overview, guardians, enrolments, lessons, attendance, fees, invoices, payments and changes |
| A05 | Enrolment editor | Create, Change Teacher, end/re-enrol and fee mode |
| A06 | Teacher directory/profile | Staff records, app-user association and workload |
| A07 | Subject catalogue | Create/edit/archive subjects |
| A08 | Session manager | List/calendar, create, complete, cancel, reschedule and participants |
| A09 | Session detail | Attendance and lesson records by participation |
| A10 | Finance overview | Receivables, issued invoices, payments, previews and exceptions |
| A11 | Fee schemes | Reusable templates and charge basis |
| A12 | Student financial setup | Student-level and enrolment-level assignments and effective dates |
| A13 | Invoice preview/detail | Recalculate, compare, issue and void/reissue |
| A14 | Payments | Record receipts, partial allocations, unallocated balance and reverse allocation |
| A15 | Reports | Date, student, teacher, subject and financial filters |
| A16 | Settings | Timezone, currency, defaults, schema status and app preferences |
| A17 | Audit & change history | Search changes, compare versions, inspect operations and archive/restore |

## Shared UX rules

- One application shell and one data model; role determines navigation, actions and visibility.
- Teacher selector is fixed/implicit for a teacher account; administrator may select the responsible teacher.
- Student selector is searchable by name or ID and displays relevant enrolment context.
- Require explicit subject/enrolment choice if a student has multiple eligible enrolments.
- Reuse a matching existing session where possible; do not create duplicate occurrences without review.
- School-local dates are required; future attendance is provisional.
- Use inline labels, clear optional/required markers and field-level validation.
- Use date-only controls for dates, time-only controls for times, and the configured currency for money.
- Confirm consequential actions, not ordinary edits.
- History is read-only by default; deliberate Edit action opens the current record with values preloaded.
- If data changed elsewhere, offer reload/compare rather than silent overwrite.
- Provisional status must be explicit; never display as confirmed presence.
- Teacher history must not expose other teachers' private notes by default until visibility policy is resolved.

## Current approved prototypes

- Class Register v1.3: `prototype/class-register.html`
- History v1.2: `prototype/history-v1.2.html`
- T09 Lesson Detail / Edit: `prototype/teacher-lesson-detail-t09.html` (approved and locked)
- Existing Celestial teacher app with T01 Home / Today integrated: `prototype/class-register.html` (T01 under review)
- Lesson Notes pop-up: integrated into the Class Register; do not redesign.

## Locked Teacher Student Directory and Profile

T05 Student Directory v1.2 is approved and locked: `prototype/teacher-student-directory-v1.2.html`; specification: `docs/locked-student-directory-v1.2.md`. T06 Student Profile v2 is approved and locked: `prototype/teacher-student-profile-v2.html`; specification: `docs/locked-student-profile-v2.md`. T09 Lesson Detail / Edit is approved and locked. T01 Home / Today works and is accepted for now, but is not formally locked. The next teacher screen under review is T10 Profile & Preferences, integrated into the same existing application shell.
