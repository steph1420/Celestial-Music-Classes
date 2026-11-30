# A04 — Administrator Student Profile — Review Specification

**Status:** Interactive prototype under review; not approved or locked  
**Prototype:** `prototype/class-register.html`, route `?workspace=admin&view=student-profile&studentId=STU-0002`  
**Application shell:** The existing Celestial app and administrator workspace. No separate app or page shell.

## Purpose

Give an administrator a consolidated view of one permanent Student record while preserving the distinction between Student, Guardian, Enrolment, Session participation, Attendance, Lesson_Records, Fee_Assignments, Invoices, Payments and audit history.

## Header and navigation
- Student name, permanent Student_ID, calculated age where DOB is available, record status and enrolment count.
- Edit student opens A03. Archived records expose Restore instead of Edit.
- Back to students returns to A02.
- Horizontal section navigation: Overview, Guardians, Enrolments, Learning, Attendance, Finance and Changes.
- Unknown Student_ID displays a not-found state. It must never silently fall back to another student.

## Sections

### Overview
- DOB, age, student phone, address, school and class/grade.
- Guardian visibility setting.
- Brief current enrolment listing.

### Guardians
- Resolve Student_Guardians links to shared Guardian records.
- Show relationship and primary designation from the link; show contact values from the Guardian record.
- If guardian information is disabled in the teacher workspace but retained links exist, the administrator can still see the records and is told they are hidden from the teacher workspace.
- Do not delete a Guardian record merely because one student's link is absent.

### Enrolments
- List separate subject/teacher relationships and their current status.
- No teacher reassignment, end/re-enrol or fee-mode mutation here. Those are A05.

### Learning
- Show Additional Notes from the Student record.
- Show the latest local Class Register snapshot only when a matching student exists in the current prototype register state.
- Label it as a current snapshot, not complete lesson history. Full lesson records are stored per Session_Enrolment in the production model.

### Attendance
- Preserve Present, Absent, Leave and Unmarked as distinct statuses. Unmarked must not be treated as Present.
- The prototype may show the current local register snapshot for the selected student.
- Do not imply attendance totals or a complete history when the prototype has no historical attendance dataset.

### Finance
- Provide distinct areas for fee assignments, invoices and payments.
- No amounts, balances, invoice status or payment allocations are fabricated in this prototype.
- Show that finance data is not connected. FIN-01 currency confirmation and finance rules remain unresolved.
- Related management workflows are A12 (financial setup), A13 (invoice preview/detail) and A14 (payments).

### Changes
- Show available local A03 student create/edit demonstration audit events for this Student_ID.
- Explain that this is not an authoritative production audit trail. Production audit must be backend-enforced and related operations must preserve the approved Operation_ID / Change_Set_ID model.

## Data and interaction boundaries
- A04 is a view page. Edit student goes to A03.
- Enrolment mutation belongs to A05.
- Fee assignments, invoices and payments remain in their separate records and workflows.
- Prototype values come from the browser-local Student/Guardian store and current local Class Register state. They are not synchronised or live school data.
- Empty states must say when the required records are not connected; do not fabricate operational history or financial amounts.

## Review questions
- Is the hierarchy and section order right?
- Is the distinction between student master details and separate enrolments clear?
- Does the administrator Guardian view correctly explain contacts hidden from the teacher workspace?
- Is the limited current register snapshot sufficiently distinguished from complete lesson/attendance history?
- Is the Finance empty state clear while policy and data remain unconfigured?
