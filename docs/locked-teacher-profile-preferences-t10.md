# Locked UX Specification — T10 Profile & Preferences

**Status:** Approved and locked  
**Approval:** User reviewed the deployed T10 screen and said: “If it's it, then continue to next.”  
**Prototype:** `prototype/class-register.html` — Account & Preferences route in the existing Celestial teacher app.

## Purpose

Provide the signed-in teacher with a simple view of their account identity and personal app appearance preference. This is not the administrator's teacher-management screen.

## Teacher profile

- Shows the teacher's name and a generated initials avatar.
- Identifies the current workspace as Teacher.
- Read-only in this prototype. It does not edit the Teachers table or App_Users identity.

## Appearance

- Light, Dark and System are available.
- Selection updates the existing Celestial theme preference and persists to local browser storage.
- Uses the existing app theme implementation.

## Account access

- Sign out is visible but disabled.
- Do not enable or simulate sign-out until AUTH-01 authentication and deployment identity have been resolved and implemented.

## Scope boundaries

- No teacher record administration, contact editing, finance data, role assignment or administrator-only actions.
- The teacher's identity in the current prototype is demonstration/local state, not verified account identity.
- Preserve the existing compact Celestial header, drawer, shared app shell and other locked screens.

## Production gates

Authentication, server-backed profile identity and sign-out remain blocked by AUTH-01. Browser-local appearance preference is a prototype behaviour, not an account-wide synced preference.
