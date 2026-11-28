# Locked UX Specification — T09 Lesson Detail / Edit

**Status:** Approved and locked  
**Approval:** User reviewed the interactive prototype and said: “Looks good.”  
**Prototype:** `prototype/teacher-lesson-detail-t09.html`

## Purpose

Let a teacher inspect a saved lesson record and deliberately edit its lesson information without changing attendance.

## Detail view

Show the student, subject, date, time and responsible teacher as contextual metadata. Show the lesson fields:
- Topic Covered
- Homework
- Remarks

The detail view is read-only by default. The user must choose **Edit lesson** to enter edit mode.

## Edit interaction

- Edit mode makes the three lesson fields editable.
- **Save changes** saves the changed lesson fields and returns to detail mode.
- **Cancel** discards unsaved changes after confirmation.
- Closing the panel while unsaved changes exist also asks for confirmation.
- Saving unchanged values does not create a change-history entry.
- The record context remains visible and unchanged during editing.

## Lesson change history

A separate **Change history** disclosure lists lesson-record changes, including the action, timestamp and actor. It is lesson-only history.

## Separation from attendance

- Attendance status is not shown in T09.
- T09 does not create, update or delete attendance.
- A lesson note may originally have been entered in the Class Register attendance pop-up; that capture context does not make T09 an attendance editor.
- The Class Register and its approved Lesson Notes pop-up remain unchanged.
- History v1.2 remains unchanged.

## Permissions and persistence

The prototype demonstrates the screen interaction using illustrative in-memory data. It is not production storage or authentication. Whether a particular user may edit a particular lesson remains subject to the eventual backend permission check. Production saving must use the approved version/audit controls and report success only after server confirmation.

## Scope lock

This approval locks the T09 detail/edit screen design and lesson-only interaction. It does not authorise production implementation or change the underlying data model.
