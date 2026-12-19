# Puls

[![CI](https://github.com/MohYab/Puls/actions/workflows/ci.yml/badge.svg)](https://github.com/MohYab/Puls/actions/workflows/ci.yml)

Web-based MVP for appointment booking and digital documentation in healthcare.
Built as a degree project during an internship (autumn 2026).

> ⚠️ **Prototype.** This project uses test data only. It is not approved for
> real healthcare use and must never contain real patient information.

<img width="900" alt="Dashboard for a doctor" src="docs/screenshots/final/01-dashboard-doctor.png" />

## Live demo

**[puls-web.onrender.com](https://puls-web.onrender.com)**: log in with one of
the [test accounts](#test-login), for example `erik@puls.test` / `password123`.

- Hosted on Render and Neon in the EU (Frankfurt). After about 15 minutes
  without visitors the API sleeps, so the first login can take 30–60 seconds.
- Public demo mode: password changes, email changes and deactivating users are
  turned off, so visitors cannot lock each other out. Everything else can be
  tried.
- Never enter real personal data.

## Status

**Complete.** The degree project was delivered in December 2026 and the MVP
is frozen. All 20 user stories are done, and the app is tested, deployed as a
public demo and documented.

The MVP works end to end: a doctor can log in, see the dashboard and calendar,
book, edit and cancel appointments, mark what happened at a visit, search
patients, view a patient's history, and write, edit, read and share visit
notes using documentation templates. Admins manage doctors, appointment types
and the schedule, and can correct an appointment's status, but have no access
to clinical notes.

Known limitations and possible next steps are listed in the
[project brief](docs/project-brief.md) and the
[future roadmap](docs/future-roadmap.md).

## Features

**Booking and calendar**

- Dashboards: doctors see the next patient, today's schedule and visits to
  document; admins see which doctors work today
- Calendar day and week view with a details panel, booking, editing and
  cancelling, conflict checking and opening hours (07:00–17:00)
- Appointment status: confirmed, completed, no-show and cancelled, with
  confirmation before a final status
- A final status can be corrected with a reason; every status change is kept
  in a history
- Admin calendar shows one doctor at a time

**Patients and documentation**

- Patient list with search by name, birth year or date of birth, sorted in
  Swedish alphabetical order; patient page and appointment history
- Quick search for patients in the header (Ctrl+K / ⌘K)
- Visit documentation with structured fields and templates (General
  consultation, Follow-up visit, Annual check-up, Vaccination), and previous
  notes per patient (doctors only)
- Vital signs in visit notes, and the latest measurements on the patient page
- Doctors can share a note read-only with a colleague and revoke it
  (simulated patient consent, history kept)
- Doctors and admins register and edit patients; admins deactivate patients
  (records are kept, future appointments are cancelled)

**Administration**

- Manage appointment types: create, edit, deactivate and activate (types are
  never deleted)
- Manage doctors: create with a start password, edit, deactivate and activate
  (doctors are never deleted)

**Quality and security**

- Login with JWT and role-based access (Doctor, Admin); automatic logout when
  the session expires, and cached data is cleared on logout
- Deactivated users are locked out immediately, even with a valid session
- Rate limit on failed logins, secure HTTP headers, and the same error for an
  unknown email and a wrong password
- Consistent loading, empty and error states, keyboard-accessible dialogs and
  an error boundary
- Responsive layout from 375 px with a mobile menu
- 287 automated backend and frontend tests, run on every push (CI)

## Screenshots

|                                                                                                                                                                          |                                                                                                                                                                         |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| <img alt="Calendar, day view with the details panel" src="docs/screenshots/final/02-calendar-day.png" /><br />Calendar, day view with the details panel                  | <img alt="Patient page with measurements, history and notes" src="docs/screenshots/final/03-patient-page.png" /><br />Patient page with measurements, history and notes |
| <img alt="Visit documentation with template and vital signs" src="docs/screenshots/final/04-documentation.png" /><br />Visit documentation with template and vital signs | <img alt="Calendar, week view for one doctor (admin)" src="docs/screenshots/final/05-calendar-admin-week.png" /><br />Calendar, week view for one doctor (admin)        |
| <img alt="Appointment types (admin)" src="docs/screenshots/final/06-appointment-types.png" /><br />Appointment types (admin)                                             |                                                                                                                                                                         |

## Tech stack

- **Frontend:** React, TypeScript, Vite, Tailwind CSS v4, React Router,
  TanStack Query, React Hook Form, Zod, Headless UI
- **Backend:** Node.js, Express 5, TypeScript, REST API, helmet,
  express-rate-limit
- **Database:** PostgreSQL with Prisma ORM 7
- **Auth:** JWT with role-based access (Doctor, Admin)
- **Tests:** Vitest, Supertest (backend), React Testing Library (frontend)
- **CI and hosting:** GitHub Actions, Render, Neon

## Getting started

Short version below. For a full setup on a new computer, including the
database user and troubleshooting, see **[docs/setup.md](docs/setup.md)**.

### Prerequisites

- Node.js 20.19+ (22 LTS recommended; required by Prisma 7)
- PostgreSQL 15+ running locally

### Backend

```bash
cd backend
npm install
cp .env.example .env        # fill in DATABASE_URL and JWT_SECRET
npx prisma migrate deploy   # create the tables
npx prisma generate         # Prisma 7 does not do this automatically
npx prisma db seed          # fictional test data
npm run dev
```

Runs on `http://localhost:3001`. Always run Prisma commands from `backend/`.

### Frontend

```bash
cd frontend
npm install
npm run dev
```

Runs on `http://localhost:5173`.

### Test login

All users have the password `password123`.

| Email                      | Role   | Notes                                           |
| -------------------------- | ------ | ----------------------------------------------- |
| erik@puls.test             | DOCTOR | Dr. Erik Lindqvist                              |
| sara@puls.test             | DOCTOR | Dr. Sara Nilsson                                |
| johan@puls.test            | DOCTOR | Dr. Johan Ekström                               |
| admin@puls.test            | ADMIN  | No access to clinical notes                     |
| `<first>.<last>@puls.test` | DOCTOR | 25 more doctors, e.g. `maja.svensson@puls.test` |
| karl.bergman@puls.test     | DOCTOR | Inactive: cannot log in (test scenario)         |

The seed data contains 28 doctors, 73 patients, about 135 appointments
relative to today and about 33 notes, plus scenarios used in the tests (for
example a shared note and an inactive appointment type). All of it is
fictional test data.

To reset the data, run `npx prisma db seed` in `backend/`. The script clears
the database first (and refuses to run in production). IDs change on every
run, so log in again afterwards.

## Tests

### Backend

```bash
cd backend
npx prisma db seed   # the tests use the seed users and scenarios
npm test             # or: npm run test:watch
```

HTTP-level tests in `backend/src/test/` with Vitest and Supertest against the
real app and the seeded database: permissions for notes, sharing and admin
endpoints, status rules, opening hours, login and security. They can be run
repeatedly without reseeding.

### Frontend

```bash
cd frontend
npm test             # or: npm run test:watch
```

Unit tests for rules (dates and daylight saving time, status changes, opening
hours, menu) and component tests with React Testing Library. No backend
needed; the API is mocked.

### Continuous integration

Every push and pull request runs lint, build and all tests for backend and
frontend on GitHub Actions. The backend job starts a PostgreSQL container,
applies the migrations and seeds it, in the same way as `docs/setup.md`.

See [docs/manual-testing.md](docs/manual-testing.md) for curl commands and UI
checklists for the cases that are not automated, and
[docs/usability-test.md](docs/usability-test.md) for the usability test.

## Documentation

**Planning and design**

- [Project brief](docs/project-brief.md) – including changes since week 1
- [Backlog](docs/backlog.md)
- [Acceptance criteria](docs/acceptance-criteria.md)
- [User flows](docs/user-flows.md)
- [Wireframes](docs/wireframes/README.md)
- [Design direction](docs/design-direction.md)

**Technical**

- [Architecture](docs/architecture.md)
- [ER diagram](docs/er-diagram.md)
- [API reference](docs/api.md)
- [Technical decisions](docs/decisions.md)
- [Setup on a new computer](docs/setup.md)
- [Deployment](docs/setup.md#deployment)

**Testing and process**

- [Manual testing](docs/manual-testing.md)
- [Usability test](docs/usability-test.md)
- [Project log](docs/project-log.md)
- [Future roadmap](docs/future-roadmap.md)

## Author

Mohammed Yabrag – Frontend Developer, degree project 2026
