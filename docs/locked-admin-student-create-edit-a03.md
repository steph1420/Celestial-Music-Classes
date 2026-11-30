# Locked UX Specification — A03 Administrator Student Create/Edit

**Status:** Approved and locked  
**Approval:** User reviewed the deployed A03 form and said: “Looks good enough for now. Lock it. Next.”  
**Prototype:** `prototype/class-register.html`, inside the existing Celestial app shell.

## Purpose

Create and maintain a student's permanent master record and optional Guardian links. Subject/teacher enrolments remain separate and are not created or edited here.

## Form structure

One full-page, vertically scrollable form with three sections:

### 1. Personal details
- Student name is required.
- Date of birth, student phone, home address, school, school class/grade and profile photo URL are optional.
- Record status is Active or Inactive.
- Edit mode displays the permanent Student_ID as read-only.
- A supplied date of birth cannot be in the future.
- A supplied photo URL must use HTTP or HTTPS. Direct photo upload is not part of this prototype.

### 2. Parent / Guardian information
- Checkbox: Include parent / guardian information for this student.
- Default is off for new students because DATA-01 (whether minors must have a guardian contact at admission) remains unresolved.
- When enabled, at least one Guardian link is required and every linked Guardian must have a phone number.
- Guardian name, relationship, separate WhatsApp number and email are optional.
- Multiple Guardians are supported. Primary contact is optional.
- Guardian contact details belong to the shared Guardian record; relationship and primary designation belong to the Student_Guardians link.
- The form identifies a Guardian contact linked to other students. Editing that contact updates the shared record.
- Removing a link removes it for this student on Save; it does not delete the shared Guardian record.
- Turning the section off hides it but preserves existing Guardian links and shared contact records.

### 3. Additional Notes
- One continuous multiline note, distinct from lesson-specific Topic Covered, Homework and Remarks.
- Teacher visibility is subject to assigned-teacher permissions.

## Create / Edit behaviour
- A02 Add student opens A03 Create mode.
- A02 Edit actions and the A02 summary's Edit action open A03 Edit mode.
- Create generates the next available permanent Student_ID.
- Student_ID cannot be changed in Edit mode.
- Save is explicit. Save and Cancel appear at the end of the form; neither is sticky.
- Cancel discards the unsaved draft and returns to A02.
- No subject/teacher enrolment is created automatically. Use A05.
- Archive is a separate A02 lifecycle action.
- Profile photo upload is not implemented in this prototype.

## Data and production boundaries
- Prototype data is stored in one browser-local demonstration store for Students, Guardians, Student_Guardians links and local change entries.
- Browser local storage is not a production database, multi-user sync, backend permission check or authoritative audit log.
- Production must enforce unique stable IDs, versions, concurrent-edit checks, shared Guardian updates, role permissions and backend audit events.
- DATA-01 remains unresolved; A03 must not impose a school-wide guardian admission requirement.
- No fees, invoices or payment fields appear in A03.

## Preservation
A03 is approved and locked. Preserve the form structure and behaviour. Any change requires an explicit versioned revision.
