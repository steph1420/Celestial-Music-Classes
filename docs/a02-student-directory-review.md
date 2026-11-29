# A02 — Administrator Student Directory — Review Specification

**Status:** Interactive prototype under review; not approved or locked  
**Prototype:** `prototype/class-register.html`, direct route `?workspace=admin&view=students`  
**Application shell:** The existing shared Celestial application. No standalone page or second shell.

## Purpose

Let an administrator find and manage permanent student master records, independent of the student's number of subject/teacher enrolments.

## Directory content

- Summary counts: Current records, Active students and Archived records.
- Search by student name, Student_ID, school or school class.
- Subject filter: All, Piano, Vocals, Guitar.
- Status filter: Active (default), Inactive, Archived and All.
- One list row per Student_ID. Each row displays name, Student_ID, a compact list of unique enrolled subjects and record status.
- Alphabetical name ordering.

## Row and summary interaction

- Selecting a row or View opens an A02 Student Summary modal, showing available master details, guardian-link count and separate enrolments.
- The modal explicitly identifies itself as an A02 summary. The full administrator Student Profile is a separate planned screen, A04; it is not fabricated inside A02.

## Create action

- Add student opens a compact create form.
- Student name is required; date of birth, student phone, school, school class and address are optional in this prototype.
- A permanent Student_ID is allocated to the new record.
- No enrolment is created automatically. Subject/teacher relationships are managed separately through enrolment.
- Guardian information is not made mandatory because DATA-01 (guardian requirements for minors) remains unresolved.
- This is a lightweight directory create action; full student create/edit UX remains A03.

## Archive / restore

- Archive always requires explicit confirmation.
- Archive marks the existing record as archived; it does not delete it, remove history, or silently end enrolments.
- Archived records disappear from the default Active view and remain available through the Archived filter.
- Restore is available for archived demonstration records.

## Data and limitations

- All records are illustrative and stored in a dedicated browser-local prototype store. They are not live school data and are not connected to the teacher prototype's local dataset or a backend.
- Search, filters, create, summary, archive and restore operate in this browser prototype.
- Backend permissions, duplicate matching, concurrent edits, record versions and audit events remain production requirements.

## Review questions

- Is the summary information sufficient before opening the full A04 profile?
- Are the search fields and subject/status filters appropriate?
- Is the archive confirmation clear that enrolments and history are retained?
- Does the quick create form capture only the right minimum fields before A03?

