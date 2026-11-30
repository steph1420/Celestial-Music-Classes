# Celestial — Music School Management

**Guiding principle: Simple by default. Powerful underneath.**

Celestial is a mobile-first music-school management application for teachers and administrators. It is being designed screen by screen, with interactive prototypes reviewed and approved before production implementation.

## Project status

- Product scope: baseline frozen.
- Data architecture: 19-tab relational model approved with operational conditions.
- Technical blueprint v1.1: approved with conditions.
- UX: in screen-by-screen review and prototype validation.
- **Teacher Screen 1 — Class Register: approved and locked (prototype v1.3).**
- **Lesson Notes pop-up: existing design approved and locked.**
- **Teacher History — By date and By student: approved and locked (prototype v1.2).**
- **Teacher Student Directory v1.2: approved and locked.**
- **Teacher Student Directory v1.1: superseded review refinement.**
- **Teacher Student Profile v2: approved and locked.**
- **T09 Lesson Detail / Edit: approved and locked.**
- **T01 Home / Today: working on the user's device; accepted for now (not formally locked).**
- **T10 Profile & Preferences: approved and locked.**
- **A01 School Overview: approved and locked.**
- **A02 Administrator Student Directory: approved and locked.**
- **A03 Administrator Student Create/Edit: approved and locked.**
- **A04 Administrator Student Profile: interactive prototype under review in the same application.**
- **Teacher navigation:** unified across Today, Class Register, My Students, History and Account & Preferences.
- Production implementation, backend sync, authentication and deployment: not yet authorised/completed.

## Start here

1. [Project plan](docs/PROJECT_PLAN.md) — product scope, architecture, workflows, implementation stages and release strategy.
2. [Build tracker](docs/BUILD_TRACKER.md) — current status of every planned teacher and administrator screen.
3. [Next-chat handoff](docs/HANDOFF_NEXT_CHAT.md) — exact continuation point and instructions for resuming work.
4. [Decision log](docs/DECISION_LOG.md) — locked decisions and constraints.
5. [Open decisions](docs/OPEN_DECISIONS.md) — policies that must be resolved before affected production features.
6. [Architecture baseline](docs/ARCHITECTURE_BASELINE.md) — 19-tab data model and technical invariants.
7. [UX baseline](docs/UX_BASELINE.md) — teacher/admin screen inventory and workflow rules.

## Existing application and interactive prototypes

The GitHub Pages entry point is the actual teacher app (Class Register). My Students, History and Student Profile are available through the same five-item teacher drawer. For local/offline preview, keep `index.html`, `student-directory.html`, `history.html` and `student-profile.html` together in one folder.

- [Celestial app: Teacher workspace, T01/T10 and administrator A01](prototype/class-register.html)
- A01 administrator preview: append `?workspace=admin`. A02 Student Directory preview: append `?workspace=admin&view=students`.

## Approved screen prototypes

- [Class Register v1.3](prototype/class-register.html)
- [History v1.2](prototype/history-v1.2.html)
- [Teacher Student Directory v1.2 — locked](prototype/teacher-student-directory-v1.2.html)
- [T05 v1.2 locked specification](docs/locked-student-directory-v1.2.md)
- [Teacher Student Profile v2 — locked](prototype/teacher-student-profile-v2.html)
- [T06 v2 locked specification](docs/locked-student-profile-v2.md)
- [T10 Profile & Preferences locked specification](docs/locked-teacher-profile-preferences-t10.md)
- [A01 School Overview locked specification](docs/locked-admin-school-overview-a01.md)
- [A02 Student Directory locked specification](docs/locked-admin-student-directory-a02.md)
- [A03 Student Create/Edit locked specification](docs/locked-admin-student-create-edit-a03.md)
- [A04 Student Profile review specification](docs/a04-student-profile-review.md)

Historical T05/T06 review prototypes remain in the repository but are not the current approved versions.

The Lesson Notes pop-up is part of the approved Class Register experience. Keep its existing appearance and interaction; do not redesign it.

## Non-negotiable product principles

- One shared application and data model with role-aware teacher and administrator workspaces.
- One permanent Student record; a student can have multiple subject/teacher enrolments.
- One class occurrence is a Session; each student's participation, attendance and lesson record remain individual.
- Current records should be easy to use; important changes remain traceable.
- No silent destructive edits to historical financial or teaching records. Archive/deactivate rather than hard-delete referenced records.
- Backend permission checks are authoritative; hiding a UI control is not security.
- Existing approved screens are locked. Extend the application without rebuilding or replacing them.
- Keep the phone experience as the reference; tablet and desktop adapt the same workflows.
- Avoid an AI-dashboard aesthetic, excess decoration and unnecessary complexity.

## Prototype limitations

The approved HTML prototypes are interactive UI demonstrations using illustrative data and browser-local persistence. They are not connected to the production database, do not establish multi-user sync or authentication, and must not be treated as production code.

See the [handoff document](docs/HANDOFF_NEXT_CHAT.md) before continuing work.
