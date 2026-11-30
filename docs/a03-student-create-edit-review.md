# A03 — Administrator Student Create/Edit — Review Specification

**Status:** Interactive prototype under review; not approved or locked  
**Prototype:** `prototype/class-register.html`, route `?workspace=admin&view=student-form` (Create) or `?workspace=admin&view=student-form&studentId=STU-0001` (Edit)  
**Application shell:** The existing shared Celestial application. This is a full-page form within the app, not a separate mini-app.

## Purpose

Create and maintain the student's permanent master record and its optional guardian links. Subject/teacher enrolments remain separate and are not created or edited here.

## Form structure

One vertically scrollable form with these sections:

1. **Personal details**
   - Student name (required)
   - Date of birth
   - Student phone
   - Home address
   - School
   - School class/grade
   - Optional profile photo URL (direct upload is not connected in this prototype)
   - Record status: Active or Inactive
   - On Edit, Student_ID is displayed read-only and cannot be changed.

2. **Parent / Guardian information**
   - Checkbox: Include parent / guardian information for this student.
   - Default is off for a new student because DATA-01 (whether minors must have a guardian at admission) remains unresolved.
   - If enabled, at least one guardian must be linked and each guardian must have a phone number.
   - Guardian name, relationship, separate WhatsApp number and email are optional.
   - Multiple guardians are supported; primary contact is optional.
   - Guardian contact information is shared at Guardian-record level; relationship and primary designation are specific to the student–guardian link.
   - The form indicates when a guardian contact is linked to other students. Editing the contact updates the shared record.
   - Removing a guardian removes the link for this student when saved. It does not delete the shared Guardian record.
   - Turning the section off hides it and preserves existing guardian links/contact records.

3. **Additional Notes**
   - One continuous multiline note, distinct from lesson-specific Topic Covered, Homework and Remarks.
   - Teacher visibility is subject to assigned-teacher permissions.

## Create/Edit behaviour

- Add student in A02 opens A03 Create mode.
- Edit on an A02 row or summary opens A03 Edit mode.
- Create assigns the next available permanent Student_ID.
- Existing Student_ID is immutable.
- Student name is required. Date of birth cannot be in the future.
- A supplied photo URL must be a valid HTTP(S) URL.
- Guardian phone validation applies only when the guardian section is enabled.
- Saving is explicit; Save and Cancel appear at the end of the form, not in a sticky footer.
- Cancel discards the unsaved form draft and returns to A02.
- No subject/teacher enrolment is automatically created. Use A05 for enrolment.
- Archive is separate from Active/Inactive status and remains an A02 action.

## Data and limits

- The prototype stores Student, Guardian, Student_Guardian links and a demonstration audit entry in browser local storage.
- The consolidated local store is a prototype convenience, not a production database, synchronisation mechanism or permission boundary.
- Production must enforce record permissions, unique IDs, versions, concurrent edit checks, shared Guardian updates and backend audit events.
- No fee, invoice or payment fields appear in A03.

## Review questions

- Is the division between student master data and enrolments clear?
- Are the personal detail fields and guardian editor complete?
- Is the behaviour when guardian information is switched off clear?
- Does the form provide enough feedback before and after Save?

