# Locked UX Specification — A01 School Overview (Administrator)

**Status:** Approved and locked  
**Approval:** User reviewed A01 and said: “It's good. Next.”  
**Prototype:** `prototype/class-register.html`, administrator route `?workspace=admin`

## Purpose

Provide an operational, school-wide administrator landing page that highlights the day's schedule and issues needing review. It is not an unbounded analytics dashboard.

## Sections

- School Overview heading and local date.
- Clear demonstration-data notice.
- Four summary metrics: Active students, Active teachers, Sessions today and Open exceptions.
- Today's sessions list, with All / In progress / Upcoming filters.
- Needs attention queue: attendance not yet marked, future session requiring enrolment review and draft invoice previews awaiting confirmation.
- Recent activity and a compact operational snapshot.

## Interactions

- Session rows open read-only session context.
- Attention items open read-only explanatory context.
- The administrator drawer links to School Overview and the next implemented admin destination; unbuilt modules remain disabled.
- Switch to Teacher Workspace returns to the teacher workspace.

## Data and safety

- All displayed metrics, names, sessions and events are illustrative; the screen is not connected to live school records.
- No attendance, enrolment, invoice or payment mutation can be performed from A01.
- Draft invoice previews are never presented as issued invoices.
- This preview-only workspace selector is not authentication or role enforcement.

## Scope lock

A01's layout and interaction are approved and locked. Preserve the shared Celestial application shell and do not turn this screen into a broad analytics dashboard.
