# Locked UX Specification — A02 Administrator Student Directory

**Status:** Approved and locked  
**Approval:** User reviewed A02 and said: “It's good. Next.”  
**Prototype:** `prototype/class-register.html`, route `?workspace=admin&view=students`

## Purpose

Allow administrators to find, inspect and safely archive permanent student records. A student appears once regardless of how many subject/teacher enrolments exist.

## Directory

- Summary counts: Current records, Active students and Archived records.
- Search by student name, Student_ID, school or school class.
- Subject filters: All, Piano, Vocals and Guitar.
- Status filters: Active (default), Inactive, Archived and All.
- Alphabetical ordering.
- Each row shows name, permanent Student_ID, unique subject tags and status.
- One row per Student_ID; enrolments remain separate relationships.

## Actions

- **View** opens a compact A02 Student Summary, including available master details, guardian-link count and enrolments.
- **Edit** opens A03 Student Create/Edit.
- **Add student** opens A03 in Create mode. A02 no longer uses a separate abbreviated create modal.
- **Archive** requires confirmation. It marks the record archived without deleting the student, history or enrolments.
- **Restore** is available from the Archived filter.

## Boundaries

- Full administrator Student Profile is A04.
- Student master create/edit is A03.
- Enrolments are managed separately in A05; adding a student does not create an enrolment.
- Active/Inactive is a record status. Archived is a separate non-destructive lifecycle flag.
- Demonstration data and changes are browser-local only; production permissions and audit are backend responsibilities.

## Preservation

A02 is approved and locked. Keep it inside the existing Celestial application shell and preserve one row per permanent Student_ID.
