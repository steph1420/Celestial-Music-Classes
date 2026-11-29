# A01 — School Overview (Administrator Home) — Review Specification

**Status:** Interactive prototype under review; not approved or locked  
**Prototype:** `prototype/class-register.html`, direct preview route `?workspace=admin`  
**Application shell:** The same existing Celestial application used by the teacher workspace.

## Purpose

Give an administrator a concise operational overview and surface exceptions that need human review. It is not an unrestricted analytics dashboard.

## Page sections

1. **Header/context:** Administrator Workspace, School Overview, and the current local date.
2. **Demonstration-data notice:** Explicitly explains that displayed school figures and events are illustrative and not live school records.
3. **Four summary metrics:** Active students, active teachers, sessions today and open exceptions.
4. **Today's sessions:** A compact school-wide schedule list with subject, time, responsible teacher, room, participant count and status. Filters: All, In progress and Upcoming. Selecting a session opens a read-only details modal.
5. **Needs attention:** Unmarked attendance, future session requiring enrolment review, and draft invoice previews awaiting administrator confirmation. Selecting an item opens explanatory context only; it does not mutate records.
6. **Recent activity:** A short list of illustrative school operations.
7. **Operational snapshot:** A compact count of the example review items.

## Interaction and safety boundaries

- The screen shares the Celestial header, theme, content area and drawer infrastructure. Administrator mode is selected through a preview-only URL parameter; it is not authentication or role enforcement.
- The administrator drawer shows School Overview and a functional route back to Teacher Workspace. Other administrator modules are visibly disabled because they have not yet been designed.
- Session filters update the visible list.
- Session and exception details are read-only.
- No invoice issue, payment allocation, attendance mutation, enrolment reassignment, or student/teacher record update is available from A01.
- All school figures, names, sessions and activity are sample data. They must never be represented as live information.

## Review questions

- Is the balance between today's schedule and the exception queue right?
- Are the summary metrics the right four operational indicators?
- Does the administrator drawer need a different grouping before more admin modules are added?
- Are there any important operational exceptions missing from the overview?

## Out of scope

Student directory/profile, teacher management, enrolment editor, session manager, finance operations, reporting and settings are separate planned administrator screens (A02–A17). Do not implement those inside A01.
