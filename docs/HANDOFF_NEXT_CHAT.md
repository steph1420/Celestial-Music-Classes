# Celestial — Next Chat Handoff

**Read this first when continuing the project in a new conversation.**  
**Current repository:** https://github.com/steph1420/Celestial-Music-Classes  
**Branch:** `main`  
**Project stage:** UX screen-by-screen prototyping and approval  
**Current screen:** A03 Administrator Student Create/Edit — interactive prototype in `prototype/class-register.html`; awaiting review

## 1. Immediate status

Six teacher-facing experiences are approved:

1. **Class Register v1.3** — approved and locked.
2. **Lesson Notes pop-up** — current design explicitly approved; retain it, do not reinvent it.
3. **History v1.2** — approved and locked, containing both By date and By student views.
4. **Teacher Student Directory v1.2** — approved and locked; specification: `docs/locked-student-directory-v1.2.md`; prototype: `prototype/teacher-student-directory-v1.2.html`.
5. **Teacher Student Profile v2** — approved and locked; specification: `docs/locked-student-profile-v2.md`; prototype: `prototype/teacher-student-profile-v2.html`.
6. **T09 Lesson Detail / Edit** — approved and locked; specification: `docs/locked-lesson-detail-t09.md`; prototype: `prototype/teacher-lesson-detail-t09.html`.

T01 Home / Today has been tested on the user's device and the user said it works and is good for now. It is integrated in `prototype/class-register.html`, but has not been formally locked.

**T10 Profile & Preferences** has been reviewed and approved. It is locked in `docs/locked-teacher-profile-preferences-t10.md`.

T05 v1 remains preserved as a historical locked baseline. The current locked version is T05 v1.2, which opens T06 directly from the student row. T06 v2 is also approved and locked. Previous review prototypes v1/v1.1 remain in the repository as historical files.

## 2. Files in GitHub

- `prototype/class-register.html` — Class Register v1.3 (existing approved file; do not overwrite casually).
- `prototype/history-v1.2.html` — History v1.2 (approved and locked).
- `prototype/teacher-student-directory-v1.2.html` — current locked T05 Student Directory.
- `prototype/teacher-student-profile-v2.html` — current locked T06 Student Profile.
- `prototype/teacher-lesson-detail-t09.html` — approved and locked T09 lesson-only detail/edit.
- `prototype/class-register.html` — existing Celestial app; includes teacher T01/T10 and administrator A01 as workspace-specific routes.
- `docs/locked-teacher-profile-preferences-t10.md` — approved T10 specification.
- `docs/locked-admin-school-overview-a01.md` — approved A01 specification.
- `docs/locked-admin-student-directory-a02.md` — approved A02 specification.
- `docs/a02-student-directory-review.md` — superseded A02 review notes.
- `docs/a03-student-create-edit-review.md` — A03 review specification.
- `docs/locked-lesson-detail-t09.md` — T09 locked specification.
- `docs/locked-class-register.md` — locked Class Register specification.
- `docs/locked-lesson-notes-panel.md` — locked pop-up decision.
- `docs/locked-history.md` — locked History behaviour.
- `docs/PROJECT_PLAN.md` — product and delivery plan.
- `docs/BUILD_TRACKER.md` — teacher/admin screen tracker.
- `docs/ARCHITECTURE_BASELINE.md` — 19-tab data model and technical invariants.
- `docs/UX_BASELINE.md` — 10 teacher and 17 administrator screen inventory, updated for approvals.
- `docs/DECISION_LOG.md` — approved decisions and constraints.
- `docs/OPEN_DECISIONS.md` — unresolved release gates.
- `README.md` — project entry point.

## 3. Approved Class Register details

- Prototype v1.3 is locked; preserve its exact visual/interaction result.
- Compact header; no “Teacher Workspace”; no teacher selector/name on a teacher's own register.
- Subject and Class Date selectors; count label “N students”.
- P/A buttons act immediately without popup/confirmation.
- Tapping student row opens the Lesson Notes pop-up.
- Leave and Unmarked are inside the pop-up.
- Long-press enables multi-select; bulk changes affect selected students only.
- Common notes remain separate per-student records.
- Copy/paste fills empty fields by default; replacement requires confirmation.
- Light/Dark/System themes.

## 4. Approved Lesson Notes pop-up

The user said the existing pop-up is perfect and there is no need to reinvent the wheel. Keep its current design and interaction. Do not create a second lesson editor or change it to a full-screen panel unless explicitly asked.

## 5. Approved History v1.2 behaviour

### By date (default)
- Newest dates first.
- Entries grouped under date headings.
- Each record identifies student, time, subject, attendance and a short topic preview.
- Tap a record to see full details.

### By student
- A student selector appears first.
- Select one student; only that student's lesson/attendance history is displayed.
- Group by date, with multiple lessons/subjects on one date shown within that date group.
- Present is the default filter.
- All records includes Absent, Leave, Unmarked and provisional entries with clear labels.
- Tap a lesson for full detail using the established detail/pop-up pattern.

The user tested v1.2 and said: **“Looks perfect!”** Treat it as approved and locked.

## 6. Current task — A03 Administrator Student Create/Edit

A01 School Overview and A02 Student Directory are approved and locked. A02 is available at `?workspace=admin&view=students`.

A03 is integrated into the same Celestial app shell in `prototype/class-register.html`.
- Create route: `?workspace=admin&view=student-form`.
- Edit route: `?workspace=admin&view=student-form&studentId=STU-0001` (replace with the selected permanent ID).
- A02 Add student and Edit actions open A03.
- Full-page form sections: Personal Details, Parent / Guardian information and Additional Notes.
- Student_ID is generated on Create and immutable on Edit.
- Guardian section is optional because DATA-01 remains unresolved. If enabled, at least one guardian is required and each linked guardian must have a phone number; other guardian fields are optional.
- Guardian contact fields are shared at Guardian-record level; student relationship/primary flag belongs to the link. Removing a link does not delete the shared Guardian record.
- Turning guardian information off hides it but preserves existing links/contact records.
- Enrolments remain separate in A05. Do not create enrolments when saving A03.
- Active/Inactive is record status; archive remains an A02 lifecycle action.
- Save is explicit, Cancel discards the draft; both appear at the end of the form.
- Sample data and changes are browser-local only. No backend, production permissions or sync.
- Review and obtain explicit approval before locking.
- Specification: `docs/a03-student-create-edit-review.md`.

A04 Administrator Student Profile follows after A03 approval.

## 6A. Navigation stability baseline — 28 November 2026

All teacher-facing pages must retain the same drawer, in this order:
1. Today
2. Class Register
3. My Students
4. History
5. Account & Preferences

Canonical destinations:
- Today: main teacher app at `index.html?view=today`
- Class Register: main teacher app at `index.html?view=register`
- My Students: `student-directory.html` (T05 v1.2)
- History: `history.html` (History v1.2)
- Student Profile: `student-profile.html?studentId=...` (T06 v2)

The GitHub Pages entry point now opens the actual teacher app / Class Register, not T05. Do not reintroduce the prior root redirect from My Students to the site root. Keep the route helper consistent on all pages. A local preview must contain all four top-level HTML files in one folder; do not distribute a single isolated page as if the entire app were included. The site build and JavaScript/navigation contract checks passed in Actions run 46168293794.

## T01 rendering fix — 29 November 2026

The Today page initially showed the Class Register body because the renderer wrote to the browser-native `window.screen` object instead of the app content element. Both unsafe assignments in `prototype/class-register.html` were corrected to `document.getElementById('screen').innerHTML`. The build now has a CI regression assertion for this.

Browser-tested against the deployed artifact: Today content is distinct; Class Register controls and Add button return when switching back; Today → Class Register CTA works; five drawer routes remain present; no runtime JS errors. GitHub Actions run: 46214193019 (success). Continue to preserve the single shared teacher drawer and do not mark T01 approved until the user verifies it on-device.

## 7. Overall plan and architecture

- V1 product scope is frozen.
- Approved 19-tab model and Technical Blueprint v1.1 are the architecture baseline.
- Teacher and admin are two role-aware workspaces in one application.
- Google Sheets + Apps Script is conditionally approved for a small-school initial backend, with concurrency/recovery/audit limitations.
- Full installable/offline PWA is not proven or approved.
- Do not start production implementation until all UX screens/flows are reviewed and the user signs off.
- Build and approve screens incrementally; preserve locked screens.
- Update GitHub plan/tracker/handoff at every major approval.

Read `docs/PROJECT_PLAN.md`, `docs/BUILD_TRACKER.md`, `docs/ARCHITECTURE_BASELINE.md` and `docs/OPEN_DECISIONS.md` before making architecture or scope changes.

## 8. User collaboration preferences

- Accuracy over plausibility; verify technical claims.
- If corrected, reconsider from scratch; do not argue.
- Be direct and avoid unnecessary explanation or overcomplication.
- Use all clues and prior decisions; do not ask the same question again.
- When the user asks for a prototype, add it to the existing Celestial app shell and make it interactive; do not create a separate standalone mini-app.
- Do not move to the next screen until the current one is tested and approved.
- Do not redesign locked screens.
- Avoid excessive gradients, glow, ornamental decoration and AI-dashboard visuals.
- Use the existing repository and extend it rather than starting over.

## 9. Important unresolved gates

See `docs/OPEN_DECISIONS.md`. Especially authentication/deployment identity, timezone, currency, future session reassignment, provisional attendance, billing/no-show/tax/refund rules, group sessions, guardian admission requirements and PWA proof.

## 10. Handoff prompt

Continue Celestial from this repository and these documents. Class Register v1.3, Lesson Notes pop-up, History v1.2, T05 Student Directory v1.2, T06 Student Profile v2 and T09 Lesson Detail / Edit are approved and locked. Continue by reviewing A03 Administrator Student Create/Edit in `prototype/class-register.html` at `?workspace=admin&view=student-form`. A01 School Overview and A02 Student Directory are approved and locked. T10 Profile & Preferences is approved and locked; T01 Home / Today works on the user's device and is accepted for now. This is the exact teacher app shell from the user's screenshots. Extend it; do not replace it with another app. Preserve all locked screens. Do not start production coding yet.
