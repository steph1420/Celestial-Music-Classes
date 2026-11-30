# Celestial — Build Tracker

**Last updated:** 30 November 2026  
**Current phase:** UX design + interactive prototype approval  
**Next item:** A04 — Administrator Student Profile

Legend: ✅ complete/approved · 🔒 approved and locked · 🟡 in progress · ⬜ not started · ⏸ blocked by policy/decision

## 1. Stage tracker

| Stage | Workstream | Status | Notes |
|---:|---|---|---|
| 0 | Product requirements and scope | ✅ | V1 scope baseline frozen |
| 1 | Database architecture | ✅ | Approved 19-tab model |
| 2 | Continuity architecture | ✅ | Effective dating, successor enrolments, traceability |
| 3 | Technical blueprint v1.1 | ✅ | Approved with conditions; open gates remain |
| 4 | Complete application UX | 🟡 | Screen-by-screen refinement; earlier UX v1.0 is a baseline, not final screen approval |
| 4.5 | Interactive prototypes and user approval | 🟡 | Register, Notes, History, Student Directory/Profile and T09 approved |
| 5 | Application foundation/design system | ⬜ | Wait for UX sign-off |
| 6 | Feature implementation | ⬜ | Production code not yet authorised |
| 7 | Testing, sync and deployment | ⬜ | Backend/auth/PWA decisions and implementation pending |

## 2. Teacher workspace tracker

| ID | Screen / flow | Status | Current decision / next action |
|---|---|---|---|
| T01 | Home / Today | 🟡 | User confirmed it works and is good for now; not formally locked. Distinct Today/Register switching and five-tab navigation browser-tested; summarizes existing register data; no timetable model exists yet |
| T02 | Record lesson — context | 🔄 | Original multi-screen concept streamlined into Class Register. Reconcile remaining context selection during UX review; do not reintroduce unnecessary steps |
| T03 | Lesson capture / Class Register | 🔒 | Class Register v1.3 approved and locked |
| T03a | Lesson Notes pop-up | 🔒 | Existing pop-up design approved; preserve it exactly unless user asks to change it |
| T04 | Save result / session detail | 🔄 | Determine which confirmation/status details are integrated into register/history versus needing a separate view |
| T05 | Student Directory | 🔒 | v1.2 approved and locked; direct row-to-profile navigation. See `docs/locked-student-directory-v1.2.md` |
| T06 | Student Profile — teacher view | 🔒 | v2 approved and locked; conditional guardians, unified editing and shared Additional Notes. See `docs/locked-student-profile-v2.md` |
| T07 | History — by date | 🔒 | Combined History screen v1.2; default view |
| T08 | History — by student | 🔒 | Combined History screen v1.2; select a student, then show that student's dates; Present default, All records switch |
| T09 | Lesson detail / edit | 🔒 | Approved and locked; lesson-only detail/edit, lesson change history, no attendance controls. See `docs/locked-lesson-detail-t09.md` |
| T10 | Profile & preferences | 🔒 | Approved and locked. Teacher identity, Light/Dark/System and sign-out disabled until AUTH-01 is resolved. See `docs/locked-teacher-profile-preferences-t10.md` |

Notes:
- T07 and T08 are now two modes of one History screen, not separate navigation destinations.
- T03/T03a reflect the approved streamlined register experience, not a commitment to preserve every older UX v1.0 wireframe as a separate screen.
- 🔄 means intentionally merged, streamlined or awaiting confirmation against the approved prototype—not a production feature.

## 3. Administrator workspace tracker

| ID | Screen | Status | Notes |
|---|---|---|---|
| A01 | School overview | 🔒 | Approved and locked. Operational overview, sessions, attention queue and recent activity; illustrative/read-only. See `docs/locked-admin-school-overview-a01.md` |
| A02 | Student directory | 🔒 | Approved and locked. One row per Student_ID, search/filters, summary, A03 create/edit entry points, archive/restore. See `docs/locked-admin-student-directory-a02.md` |
| A03 | Student create/edit | 🔒 | Approved and locked. Full-page create/edit, personal details, optional shared Guardian links, Additional Notes, immutable Student_ID, explicit Save/Cancel. See `docs/locked-admin-student-create-edit-a03.md` |
| A04 | Student profile | 🟡 | Integrated at `?workspace=admin&view=student-profile&studentId=...`; overview, guardians, enrolments, current learning/attendance snapshot, finance empty states and local changes. Await review |
| A05 | Enrolment editor | ⬜ | Create, Change Teacher, end/re-enrol and fee mode |
| A06 | Teacher directory/profile | ⬜ | Teacher records and app-user association |
| A07 | Subject catalogue | ⬜ | Create/edit/archive |
| A08 | Session manager | ⬜ | Occurrence list/calendar, create, complete, cancel, reschedule |
| A09 | Session detail | ⬜ | Participation-level attendance and lesson records |
| A10 | Finance overview | ⬜ | Receivables, payments, invoice previews and exceptions |
| A11 | Fee schemes | ⬜ | Reusable templates and charge basis |
| A12 | Student financial setup | ⬜ | Student/enrolment-level fee assignments |
| A13 | Invoice preview/detail | ⬜ | Recalculate, compare, issue, void/reissue |
| A14 | Payments | ⬜ | Record receipts, allocate, reverse allocations |
| A15 | Reports | ⬜ | Operational and finance filters |
| A16 | Settings | ⬜ | Timezone, currency, defaults, schema/app settings |
| A17 | Audit & change history | ⬜ | Search/compare versions, operations, archive/restore |

## 4. Repository artefacts

| Artefact | Repository path | Status |
|---|---|---|
| Project overview | `README.md` | ✅ Committed |
| Class Register prototype | `prototype/class-register.html` | 🔒 v1.3 approved |
| Class Register specification | `docs/locked-class-register.md` | 🔒 |
| History prototype | `prototype/history-v1.2.html` | 🔒 v1.2 approved and committed |
| T09 Lesson Detail / Edit | `prototype/teacher-lesson-detail-t09.html` | 🔒 Approved and locked |
| T09 locked specification | `docs/locked-lesson-detail-t09.md` | 🔒 Approved and committed |
| T10 Profile & Preferences specification | `docs/locked-teacher-profile-preferences-t10.md` | 🔒 Approved and committed |
| A01 School Overview locked specification | `docs/locked-admin-school-overview-a01.md` | 🔒 Approved and committed |
| A01 School Overview review notes | `docs/a01-school-overview-review.md` | ✅ Superseded by locked specification |
| A02 Student Directory locked specification | `docs/locked-admin-student-directory-a02.md` | 🔒 Approved and committed |
| A02 Student Directory review specification | `docs/a02-student-directory-review.md` | ✅ Superseded by locked specification |
| A03 Student Create/Edit locked specification | `docs/locked-admin-student-create-edit-a03.md` | 🔒 Approved and committed |
| A03 Student Create/Edit review specification | `docs/a03-student-create-edit-review.md` | ✅ Superseded by locked specification |
| A04 Student Profile review specification | `docs/a04-student-profile-review.md` | 🟡 Awaiting approval |
| Existing Celestial app: Teacher T01/T10 + Admin A01/A02/A03/A04 | `prototype/class-register.html` | T01 accepted for now; T10/A01/A02/A03 locked; A04 under review |
| Teacher Student Directory prototype | `prototype/teacher-student-directory-v1.html` | 🔒 v1 approved and committed |
| Teacher Student Directory v1.1 | `prototype/teacher-student-directory-v1.1.html` | ⏸ Superseded by v1.2 |
| Teacher Student Directory v1.2 | `prototype/teacher-student-directory-v1.2.html` | 🔒 Approved and locked |
| T05 v1.2 locked specification | `docs/locked-student-directory-v1.2.md` | 🔒 |
| T05 v1.2 review notes | `docs/student-directory-v1.2-review.md` | ✅ Approval record |
| Teacher Student Profile v1 | `prototype/teacher-student-profile-v1.html` | ⏸ Superseded by v2 |
| Teacher Student Profile v2 | `prototype/teacher-student-profile-v2.html` | 🔒 Approved and locked |
| T06 v2 locked specification | `docs/locked-student-profile-v2.md` | 🔒 |
| Teacher Student Profile v2 review notes | `docs/student-profile-v2-review.md` | ✅ Approval record |
| Lesson Notes pop-up specification | `docs/locked-lesson-notes-panel.md` | 🔒 Approved and committed |
| History specification | `docs/locked-history.md` | 🔒 Approved and committed |
| Whole project plan | `docs/PROJECT_PLAN.md` | ✅ Committed |
| Architecture baseline | `docs/ARCHITECTURE_BASELINE.md` | ✅ Committed |
| UX screen inventory | `docs/UX_BASELINE.md` | ✅ Committed |
| Decision log | `docs/DECISION_LOG.md` | ✅ Committed |
| Open policy decisions | `docs/OPEN_DECISIONS.md` | ✅ Committed |
| Student Directory specification | `docs/locked-student-directory.md` | 🔒 Approved and committed |
| This tracker | `docs/BUILD_TRACKER.md` | ✅ Committed |
| Next-chat handoff | `docs/HANDOFF_NEXT_CHAT.md` | ✅ Committed |

## 5. Release gates (do not mark complete until actually resolved)

- ⏸ Authentication/deployment identity method.
- Teacher visibility of other teachers' lesson notes: resolved — only explicitly shared notes are visible.
- ⏸ Future-session reassignment policy and workflow.
- ⏸ Provisional attendance expiry/confirmation policy.
- ⏸ Student-level per-lesson fee scope.
- ⏸ Cancellation/no-show billing policy.
- ⏸ Invoice cadence.
- ⏸ Discount permissions and limits.
- ⏸ GST/tax rules.
- ⏸ Refunds/credit notes/payment reversals scope.
- ⏸ Advance/unallocated payment handling.
- ⏸ School timezone.
- ⏸ Currency confirmation.
- ⏸ Installable/offline PWA deployment proof.
- ⏸ Group session activation in V1.
- ⏸ Guardian requirements for minors.

## 6. Navigation stability checkpoint (28 November 2026)\n\n- All teacher pages now use the same drawer order: Today, Class Register, My Students, History, Account & Preferences.\n- Canonical routes: Today and Class Register are views inside the main teacher app; My Students, History and Student Profile use their matching approved pages.\n- GitHub Pages entry point now opens the actual teacher app/Class Register, not the Student Directory.\n- Automated JavaScript syntax and navigation-contract checks passed in GitHub Actions run `46214193019`. Browser test also confirmed Today/Register content switching, drawer routes, Preferences rendering and zero runtime exceptions.\n- Local preview must be distributed as a complete same-folder package; opening a single isolated HTML file cannot provide all cross-screen links.\n\n## 7. Next actions

1. Review A04 Administrator Student Profile at `?workspace=admin&view=student-profile&studentId=STU-0002` inside `prototype/class-register.html`; inspect each section and verify the A02 summary → full profile route. Lock only after explicit approval.
2. Continue with A05 Enrolment Editor after A04 approval. Keep T02/T04 reconciled with the approved Register/History workflows; do not create redundant teacher screens.
3. Complete remaining administrator UX before production implementation is considered.
