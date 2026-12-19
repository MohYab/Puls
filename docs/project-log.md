# Project log – Puls

Format for each entry: what I did, why, problems and solutions, technical
decisions, what I learned, scope changes.

---

## Week 1 – Pre-study and scope

### Summary of the week

This week I defined what Puls is and what it is not. I created the repository,
wrote a project brief, put the backlog and the most important acceptance
criteria into the repo, and prepared the first meeting with my supervisor.
No application code has been written yet, on purpose: the goal of week 1 was
to make sure the scope is clear before design and setup start.

The result is a defined MVP (login, dashboard, calendar, appointment booking,
patients, documentation) with 15 user stories, prioritised into P1 (must have)
and P2 (should have), and a clear list of what is out of scope.

### Entry 1: Repository and project structure

**What I did**

- Created the GitHub repository "Puls".
- Added README.md, .gitignore and this project log.

**Why**

- To have a clear starting point and to document the work from day one, so
  the final report can be based on this log.
- .gitignore was added early so that .env files and node_modules are never
  committed by mistake.

**Technical decisions**

- Project name: Puls.
- Monorepo with separate /frontend and /backend folders (to be created in
  week 3, not before).
- README states clearly that this is a prototype using test data only.

### Entry 2: Project brief

**What I did**

- Wrote docs/project-brief.md: problem, goal, target users, roles, MVP scope
  and constraints.

**Why**

- To agree on one shared description of the project before designing
  anything. It also becomes the base for the Introduction in the report.

**Technical decisions**

- Definition of done for the MVP: a ~5 minute demo (login → dashboard →
  create appointment → open appointment → write documentation → view history)
  that runs without errors.

### Entry 3: Backlog and user stories

**What I did**

- Wrote docs/backlog.md with 15 user stories (US-01 to US-15) and a list of
  future development that is out of scope.
- Set up a GitHub Project board (ToDo / In Progress / Review / Done).

**Why**

- To have a prioritised list of work that I can follow during the project.

**Technical decisions**

- The backlog is a Markdown file in the repo, not 15 GitHub issues created
  upfront. Requirements often change, so I will write acceptance criteria and
  create an issue right before each story is built. This avoids planning work
  in detail that may be changed later.
- Priorities: P1 = US-01 to US-10, P2 = US-11 to US-15. P3 features (AI,
  speech-to-text, video, SMS, integrations, patient portal, mobile app) are
  out of scope.

### Entry 4: Acceptance criteria

**What I did**

- Wrote docs/acceptance-criteria.md for US-01 (log in), US-05 (create appointment) and US-08 (create documentation).

**Why**

- These three stories cover the core of the system: authentication, booking
  and documentation. They also show how the parts connect.
- The criteria will be reused as test cases in week 13.

**Technical decisions (proposed, to be confirmed with supervisor)**

- Doctors can only book for themselves; admins can book for any doctor.
- Booking in the past is not allowed.
- Overlapping appointments for the same doctor are rejected (HTTP 409);
  cancelled appointments do not block a time slot.
- One clinical note per appointment.
- Admins cannot read clinical notes (403). Reason: authentication (who you
  are) and authorization (what you may see) are separate, and an
  administrator should not need access to clinical text.

### Entry 5: Supervisor meeting preparation

**What I did**

- Prepared an agenda and 11 questions about scope, requirements and practical
  matters.

**Why**

- To get concrete feedback on scope and to settle open design questions
  (one note per visit, bookings in the past, admin access to notes) before
  the database is designed.

### Problems and solutions

- No problems this week; the work was planning and documentation.

### What I learned

- Acceptance criteria make it clear when a story is done, and I can reuse them
  as test cases.
- Deciding early what is outside the MVP protects the scope.
- Authentication (who you are) and authorization (what you may see) are
  separate questions.

### Scope changes

- No changes to the MVP scope yet.
- Open questions that may change scope after the supervisor meeting:
  one note per visit, bookings in the past, admin access to notes.

### Next week (week 2)

- User flows and wireframes (login, dashboard, calendar, booking form,
  documentation).
- ER diagram and architecture diagram.
- Write docs/decisions.md with the key technical decisions.

## Week 2 – UX/UI and architecture

### Summary of the week

This week I moved from "what are we building" to "how will it work and look".
I mapped out the five core user flows, sketched low-fidelity wireframes for
the five main screens, designed the database as an ER diagram, documented
the system architecture and folder structure, wrote a complete API
reference, ran a short spike to decide how the calendar should be built, and
collected every technical decision so far in one document.

By the end of the week there is a full design foundation to build from in
week 3: user flows, wireframes, ER diagram, architecture overview, API
reference and a decisions log. No application code has been written yet —
that starts in week 3 with the project setup.

### Entry 1: User flows

**What I did**

- Wrote docs/user-flows.md with five flows as Mermaid diagrams: login,
  creating an appointment, documenting a visit, looking up patient history,
  and admin managing appointment types.

**Why**

- To check that every screen has a clear entry and exit point before
  designing the screens themselves, and to make sure no step was missing
  between booking and documentation.

### Entry 2: Wireframes

**What I did**

- Sketched low-fidelity wireframes for Login, Dashboard, Calendar,
  Appointment form and Documentation using Excalidraw.
- Added them to docs/wireframes/ with a README linking all five.

**Why**

- To agree on layout and the key UI decisions (e.g. dropdown-based time
  selection instead of free text) before writing any frontend code.

**Technical decisions**

- Appointment time is selected from a list of available slots rather than a
  free text field, to prevent conflicts already in the UI.
- Labels are placed above form fields rather than beside them, for simpler
  responsive behaviour later.

### Entry 3: ER diagram

**What I did**

- Wrote docs/er-diagram.md with a Mermaid ER diagram covering User, Doctor,
  Patient, Appointment, AppointmentType, ClinicalNote and
  DocumentationTemplate.

**Why**

- To validate the data model from the original plan against the wireframes,
  and to have a single source of truth before writing the Prisma schema in
  week 4.

### Entry 4: Architecture and API reference

**What I did**

- Wrote docs/architecture.md: system overview diagram, backend request flow
  (route → middleware → controller → service → Prisma), and the frontend/
  backend folder structure.
- Wrote docs/api.md: a complete table of all endpoints with method, role and
  notes, plus the shared error response format.

**Why**

- To have one reference document to build against in week 4–5, instead of
  deciding endpoint shape and error handling ad hoc while coding.

### Entry 5: Calendar spike and decision

**What I did**

- Ran a short, timeboxed spike comparing a custom-built calendar grid
  against a library (react-big-calendar).
- Decided to build a **custom grid**.

**Why**

- The positioning logic (time → vertical position, duration → height) felt
  manageable within scope during the spike. Building it myself also
  demonstrates more of my own problem-solving for the report, compared to
  wiring up a library.

**Alternative considered**

- react-big-calendar — faster to start with, but less control over styling
  and less technical substance to show in the report.

### Entry 6: Technical decisions log

**What I did**

- Wrote docs/decisions.md, collecting all technical decisions made so far:
  no repository layer, soft-cancel instead of delete, one note per
  appointment, admins blocked from clinical notes, JSON-based note content,
  UTC timestamps, custom calendar grid, and the still-open JWT storage
  decision for week 5.

**Why**

- To have one place that explains _why_ the system is built the way it is,
  which will become the base for the report's Technical Choices chapter.

### Scope changes

- No changes to the MVP scope.

### Next week (week 3)

- Set up /frontend (Vite, React, TypeScript, Tailwind, ESLint, Prettier).
- Set up /backend (Express, TypeScript, ESLint, Prettier).
- Configure PostgreSQL locally.
- Set up Prisma and write the first schema based on docs/er-diagram.md.
- Run the first migration.
- Goal: a working development environment, no features yet.

## Week 3–4 – Project setup, database and backend foundation

### Summary

These two weeks were combined because setting up the project turned into
far more troubleshooting than expected — almost every tool in the stack had
released a new major version in the days or weeks before this project
started, and none of them were compatible with each other yet. By the end,
both frontend and backend scaffolds exist, PostgreSQL is running with a
seeded database, Prisma is fully wired up with a working driver adapter, and
the first real API endpoint works end to end (route → controller → service →
Prisma → database).

This turned into the most valuable troubleshooting experience of the project
so far, and a good example of working with a fast-moving ecosystem rather
than a frozen tutorial stack.

### Entry 1: Frontend scaffold

**What I did**

- Created the frontend with Vite (React + TypeScript template).
- Configured Tailwind CSS, ESLint and Prettier.
- Created the folder structure from docs/architecture.md.

**Problem and solution**

- `npm install tailwindcss postcss autoprefixer` installed Tailwind v4,
  which no longer uses `npx tailwindcss init -p` or a `postcss.config.js`.
  Solved by switching to Tailwind v4's own Vite plugin (`@tailwindcss/vite`)
  and a single `@import "tailwindcss";` line in the CSS file instead of the
  v3 setup.
- The installed TypeScript version (6.0.3) was newer than VS Code's bundled
  language server, which didn't recognise the new `erasableSyntaxOnly`
  compiler option. Solved by selecting "Use Workspace Version" in the
  editor, and by opening the `frontend/` folder directly as the workspace
  root instead of the repository root.

**What I learned**

- A tutorial or instruction set written even a few months ago can assume an
  older major version of a tool. Checking `npx <tool> -v` and reading the
  actual error message is more reliable than assuming the setup steps are
  still accurate.

### Entry 2: Backend scaffold

**What I did**

- Created the backend with Express, TypeScript, `tsx` for development, and
  a minimal `/api/health` endpoint.
- Configured ESLint and Prettier, matching the frontend's settings.

**Problem and solution**

- `eslint.config.js` failed with `Cannot use import statement outside a
module`, because `backend/package.json` was missing `"type": "module"`
  (Vite sets this automatically for the frontend, but a plain `npm init -y`
  backend does not). Solved by adding `"type": "module"` to `package.json`.
- Installing ESLint tooling failed with an `ERESOLVE` conflict: `npm install
typescript` had pulled in TypeScript 7.0.2, a brand-new major version
  (a new Go-based compiler) that `typescript-eslint` does not support yet
  (its own support request for TS 7 was closed as "not planned"). Solved by
  pinning `typescript` to `6.0.3` in both frontend and backend. See
  docs/decisions.md #9.

### Entry 3: PostgreSQL setup

**What I did**

- Installed PostgreSQL locally, created a `puls_dev` database and a
  `puls_user` role for the project.

**What I learned**

- PostgreSQL 15+ changed the default privileges on the `public` schema,
  which caused a permission error later during migrations (see Entry 4).
  This was new to me — in older PostgreSQL versions, granting privileges on
  the database used to be enough.

### Entry 4: Prisma setup, schema and first migration

**What I did**

- Installed Prisma and ran `prisma init`.
- Wrote `prisma/schema.prisma` based on docs/er-diagram.md: 7 models, 2
  enums (`Role`, `AppointmentStatus`), JSON fields for clinical note content
  and documentation template content, and a unique `appointmentId` on
  `ClinicalNote` to enforce one note per appointment.
- Ran the first migration and generated Prisma Client.

**Problems and solutions**

- `npm install prisma` installed Prisma 8 (a release candidate) by default.
  Prisma 8 has a completely new CLI that does not read `schema.prisma` and
  has no `migrate dev` command, which is why `prisma init` produced no
  schema file on the first attempt. Solved by pinning `prisma` and
  `@prisma/client` to `^7`, the current recommended stable version. See
  docs/decisions.md #10.
- `prisma migrate dev` failed with `P3014` (could not create the shadow
  database) because `puls_user` lacked the `CREATEDB` privilege. Solved with
  `ALTER USER puls_user CREATEDB`.
- The next attempt failed with `permission denied for schema public`, caused
  by the PostgreSQL 15+ privilege change noted in Entry 3. Solved with
  `GRANT ALL ON SCHEMA public TO puls_user` and `ALTER SCHEMA public OWNER
TO puls_user`. See docs/decisions.md #11.
- After the migration succeeded, `prisma generate` had to be run explicitly
  to produce the Prisma Client, it was not generated automatically.

**What I learned**

- Database permission errors are rarely about the application code; they
  are almost always about what the database user is actually allowed to do.
  Reading the exact error code (e.g. `P3014`) and looking it up directly
  was faster than guessing.

### Entry 5: Seed data

**What I did**

- Wrote `prisma/seed.ts`: 2 users (1 doctor, 1 admin), 3 dummy patients,
  4 appointment types, 4 documentation templates, 3 appointments and 1
  clinical note.
- Configured the seed command in `prisma7.config.ts` (Prisma 7 moved this
  out of `package.json`).

**Problem and solution**

- The seed script failed with `PrismaClientInitializationError`: Prisma 7
  requires `PrismaClient` to be given an explicit driver adapter
  (`@prisma/adapter-pg`) — `DATABASE_URL` alone is no longer enough. Solved
  by creating a single shared Prisma Client in `src/utils/prisma.ts`, which
  all future services will import instead of creating their own client
  instances. See docs/decisions.md #12.

### Entry 6: First real API endpoint

**What I did**

- Built `GET /api/appointment-types` end to end: route → controller →
  service → Prisma → database, plus a central `AppError` class and an
  Express error-handling middleware matching the error format in
  docs/api.md.

**Problem and solution**

- The endpoint failed with `P1010: User was denied access` even though the
  same database user worked fine for migrations and seeding. Cause:
  `src/utils/prisma.ts` read `process.env.DATABASE_URL` before `.env` had
  been loaded, because ES module imports run before the rest of a file's
  code `dotenv.config()` in `index.ts` ran too late. Solved by adding
  `import "dotenv/config";` directly at the top of `src/utils/prisma.ts`,
  so the environment is loaded as soon as that file is imported, regardless
  of import order elsewhere.

**What I learned**

- This was the same root cause as the earlier `prisma7.config.ts` issue,
  just in a different file — environment variables must be loaded before
  anything that reads them, including indirectly through imports. I now
  check this first whenever something that depends on `.env` behaves as if
  a variable is missing.

### Also cleaned up

- Prisma 7's `prisma init` automatically generated AI-agent "skills"
  documentation folders (`.claude/`, `.cursor/`, `.devin/`, `.windsurf/`,
  `.agents/`, `skills-lock.json`) and a `postinstall` script to keep them in
  sync. These were removed and ignored in `.gitignore` — they are not
  needed in the repository.

### Scope changes

- No changes to the MVP scope.

### What I would do differently

- I would check installed major versions (`npx tsc -v`, `npx prisma -v`)
  immediately after every fresh `npm install`, before writing any code
  against them. Most of the problems this week came from assuming a tool
  behaved like its last known stable version, when a brand-new major
  version had actually been installed.

## Week 5–7 – Authentication, frontend foundation and dashboard

### Summary

These three weeks took the project from a backend-only API to a working,
end-to-end application: a doctor can now log in through the browser and see
a real dashboard populated with data from the database. Authentication
(JWT, password hashing, role-based middleware) was built first, since
almost every other endpoint depends on it. The frontend then got routing,
a global auth state, protected routes, and its first two real layouts. The
week closed with the dashboard, the first feature a user actually sees
after logging in, fully wired to the backend.

### Entry 1: Authentication (week 5)

**What I did**

- Added password hashing (bcryptjs) and JWT-based login
  (`POST /api/auth/login`, `GET /api/auth/me`).
- Built `authenticate` middleware (verifies the JWT) and `authorize`
  middleware (checks role), and protected `GET /api/appointment-types`
  with `authenticate` as the first real use of the pattern.
- Decided JWT storage: `localStorage`, documented as a deliberate trade-off
  for a prototype. See docs/decisions.md #13.
- Wrote docs/manual-testing.md with a repeatable set of curl commands to
  verify the whole auth flow.

**Problem and solution**

- `tsconfig.json` still used the deprecated `"moduleResolution": "node"`
  option, which TypeScript 6 warned would stop working in TS 7, and which
  also did not actually match `"type": "module"` in `package.json`. Fixed
  by switching both `module` and `moduleResolution` to `"NodeNext"`, which
  matches the ESM imports (`.js` extensions) already used throughout the
  backend.

**What I learned**

- Authentication is a good example of "build the thing everything else
  depends on first", almost every subsequent endpoint in the backlog
  needs `authenticate`, so getting it right early avoided rework.

### Entry 2: Frontend foundation (week 6)

**What I did**

- Set up React Router with a login page and a dashboard page.
- Built a `fetch`-based API client with a shared `ApiError` type, and
  connected TanStack Query's provider.
- Built a global auth state (`AuthProvider` + `useAuth`), a login form with
  React Hook Form and Zod validation, a `ProtectedRoute` that redirects to
  `/login` when no user is logged in, and two layouts: `AuthLayout` (for
  login) and `AppLayout` (sidebar, header with the "Prototype – test data
  only" banner, user name and log out).

**Problems and solutions**

- A `ReactNode` type error appeared because the project's TypeScript
  config has `verbatimModuleSyntax` enabled, which requires type-only
  imports to be marked explicitly (`import type { ... }`).
- ESLint flagged `setUser` being called synchronously inside a `useEffect`
  reading from `localStorage`. Solved by reading `localStorage` with a
  lazy `useState` initializer instead of an effect, since the read is
  synchronous and does not need to be an effect at all.
- A "Fast refresh only works when a file only exports components" warning
  appeared because one file exported both a component and a hook. Solved
  by splitting auth into three files: `AuthContext.ts` (the context
  object), `AuthProvider.tsx` (the component), and `useAuth.ts` (the hook)
  — a pattern I will reuse for any other context going forward.

**What I learned**

- Several of this week's warnings came from React and TypeScript tooling
  enforcing good practice (type-only imports, no synchronous state updates
  in effects, one-component-per-file for Fast Refresh) rather than from
  mistakes in the business logic. Reading _why_ a lint rule exists made
  the fix obvious each time, rather than just silencing the warning.

### Entry 3: Dashboard (week 7)

**What I did**

- Built `GET /api/appointments?date=` on the backend, scoped to the
  logged-in doctor (or all doctors for Admin), with patient and
  appointment type included.
- Built the frontend data layer (types, service, a `useAppointments` query
  hook) and two dashboard components, `TodaySchedule` and
  `NextAppointment`, each with explicit loading and empty states, plus
  shared `Card` and `StatusBadge` components for reuse in later features.
- Wired it all into `DashboardPage`, with "next appointment" computed as
  the first non-cancelled, non-completed appointment after the current
  time.

**Problem and solution**

- `prisma/seed.ts` uses `create`, not `upsert`, so running it a second
  time failed with a unique constraint error on `email`. Running
  `npx prisma migrate reset` is meant to re-run the seed automatically,
  but did not do so reliably on one occasion, the seed had to be run
  manually afterward (`npx prisma db seed`). Documented as a known
  limitation. See docs/decisions.md #14.

**What I learned**

- Seeing the dashboard correctly show "No upcoming appointments today" in
  the evening, after all of today's appointments had already passed, was
  a good real confirmation that the time-based filtering logic works
  correctly, not just that the UI renders.

### Scope changes

- No changes to the MVP scope.

## Week 8 – Calendar and the appointment booking flow

### Summary

This was the heaviest week in the plan, and it delivered the core of the
MVP: a doctor can now view a day-based calendar, create a new appointment
through a full form (patient, doctor, type, date, time), see it appear
instantly in the calendar grid, open any appointment to view its details,
edit it, or cancel it — all backed by real conflict checking on the
backend, so the same doctor can never be double-booked.

The backend half of the week (conflict logic, update/cancel endpoints,
patients and doctors endpoints) went smoothly and was fully curl-tested
before any frontend work began, which made the frontend half mostly a
matter of wiring up forms and the calendar grid to endpoints that were
already known to behave correctly.

### Entry 1: Conflict checking and appointment creation

**What I did**

- Implemented `POST /api/appointments`: calculates `endTime` from the
  appointment type's duration, rejects bookings in the past, and rejects
  overlapping appointments for the same doctor (except cancelled ones)
  with `409 APPOINTMENT_CONFLICT` — using the overlap rule from
  docs/api.md (`newStart < existingEnd AND newEnd > existingStart`).
- Added `PUT /api/appointments/:id` (reuses the same conflict check,
  excluding the appointment being edited) and
  `PATCH /api/appointments/:id/status` (used for cancelling).
- Added `GET /api/patients` (with `?search=`) and `GET /api/doctors` for
  the booking form's dropdowns.

**Problems and solutions**

- ESLint flagged an unused `_next` parameter in `errorHandler`, despite the
  underscore convention, because the default rule only ignores the _last_
  unused argument. Fixed by setting `argsIgnorePattern: "^_"` explicitly.
  See docs/decisions.md #15.
- TypeScript failed to build with `string | string[]` errors on every
  `req.params.id` usage. Cause: Express 5 (installed by default) has
  stricter parameter types via a newer `path-to-regexp`. Fixed with an
  explicit `as string` cast, safe here since no route uses repeated
  parameters. See docs/decisions.md #16.

### Entry 2: Calendar day view

**What I did**

- Built a custom calendar grid (per the week 2 decision): a 07:00–17:00
  time axis with appointments rendered as absolutely positioned blocks,
  `top` based on minutes since the calendar start and `height` based on
  appointment duration, colour-coded by status.
- Added day navigation (prev/next) and a toolbar with a "+ New
  appointment" button.

**What I learned**

- Positioning blocks with plain CSS (`top`/`height` in pixels, computed
  from time) was indeed manageable, confirming the outcome of the week 2
  spike — no library was needed for this.

### Entry 3: Booking form and appointment detail

**What I did**

- Built the full booking form (patient, doctor — only shown for Admin,
  appointment type, date, time) with React Hook Form and Zod validation,
  opened in a reusable `Modal` component, and connected to
  `POST /api/appointments` via TanStack Query, with the calendar
  automatically refreshing on success (`invalidateQueries`).
- Built an appointment detail view, opened by clicking a calendar block,
  with an edit mode (pre-filled form, same conflict handling) and a cancel
  action (confirmation dialog, then `PATCH .../status`).

**What I learned**

- Surfacing the backend's `409 APPOINTMENT_CONFLICT` message directly in
  the form's error state, rather than a generic "something went wrong",
  made the conflict rule feel like a real, understandable part of the UI
  instead of just a failed request — and was very little extra code since
  the API already returned a clear message.

### Problems and solutions

- The calendar page felt very slow to load once, showing "Loading..." for
  an extended time. Resolved by logging out and back in, which refreshed
  an outdated JWT (from an earlier `prisma migrate reset`/seed cycle) and
  coincided with Vite's one-time compilation of the new calendar files on
  first visit. Not a code bug, but a reminder to always get a fresh token
  after resetting the database during development.

### Scope changes

- No changes to the MVP scope. US-05, US-06 and US-07 (create, edit,
  cancel an appointment) are now fully implemented and manually verified.

### Next (week 9)

- Patient list with search.
- Patient detail page.
- Patient appointment history.

## Week 9–10 – Patients and clinical documentation

### Summary

These two weeks completed the link between booking and documentation,
which is the central idea of the MVP. A doctor can now search for a
patient, open the patient page and see the appointment history, then open
any visit, write a visit note in four structured fields, save it, edit it
later, and read the patient's earlier notes as context for the next visit.
The same flow works from the calendar, the patient history and the
patient's note list, so documentation is one click from wherever the doctor
finds the visit.

As in week 8, the backend came first and was curl-tested for success and
error cases in both roles before the frontend was built. The most
important design choice was to treat clinical notes as sensitive from the
start: admins have no access to notes at all, a doctor can only read and
write notes for their own appointments, all read permissions live in one
function, and notes are never deleted. I also extended the seed data from
one doctor to 28 doctors and 73 patients, so rules between doctors could
finally be tested instead of assumed.

The weeks also produced two scope decisions. Sharing a note with another
doctor (with the patient's consent) was classified as SHOULD HAVE and
planned for week 12, while a patient login was classified as out of scope
and moved to future development, because it would need strong
identification and access logging. Templates for documentation, UX polish
and automated tests remain for weeks 11–13.

### Entry 1: Patient list, search and detail (week 9)

**What I did**

- Backend: added `GET /api/patients/:id` and
  `GET /api/patients/:id/appointments` (a doctor only sees their own
  appointments with the patient, an admin sees all). Both were tested
  with curl for success and error cases (200, 401, 404).
- Frontend: types, service functions and TanStack Query hooks for the
  patient list, a single patient and the appointment history. Built the
  patient list with a debounced search field (300 ms), a patient detail
  page with an information card and appointment history, and replaced
  the plain `<a>` links in the sidebar with `NavLink` (no full page
  reload, active link highlighted).
- Added loading, empty, error and "not found" states to every view.

**What I learned**

- Debouncing the search value (not the input itself) keeps typing
  responsive while limiting API requests. `keepPreviousData` stops the
  table from flashing a loading state on every new search.
- The patient detail endpoint returns fewer fields than the list, and the
  appointment history has a different shape than calendar appointments,
  so I used one TypeScript type per response shape instead of one type
  with many optional fields.
- A 404 should not be retried. Skipping retries for client errors (4xx)
  makes "Patient not found" appear immediately instead of after several
  seconds of automatic retries.

### Entry 2: Clinical notes API (week 10)

**What I did**

- Built four endpoints: `GET` and `POST /api/appointments/:id/notes`,
  `PUT /api/notes/:id` and `GET /api/patients/:id/notes`. Input is
  validated with Zod (four text fields, at least one must be filled in,
  max 5000 characters each).
- Put all read permissions in one place (`canReadNote` and
  `readableNotesWhere` in `noteService.ts`) and added a rule that admins
  have no access at all. Added `authorize("DOCTOR")` on the routes as a
  second layer.
- Added explicit error codes: `NOTE_EXISTS` (one note per appointment)
  and `APPOINTMENT_CANCELLED` (a cancelled appointment cannot be
  documented), both 409.
- Tested 11 cases with curl in both roles: 200, 201, 400, 401, 403, 404
  and 409.

**What I learned**

- Keeping the permission rule in one function means a later change (for
  example sharing notes between doctors) touches one place instead of
  every endpoint.
- The `validate` middleware writes the parsed result back to `req.body`,
  so Zod's `trim()` and `default("")` apply before the service runs. That
  is why a note always has all four keys.

### Entry 3: Documentation page and previous notes (week 10)

**What I did**

- Built `/documentation/:appointmentId` with the appointment details
  (patient, time, type, status) and a form (React Hook Form + Zod) for
  the four note fields. The same form creates the first note and edits
  it afterwards, and shows when it was created and last updated.
- Added `PreviousNotes` (collapsible entries, line breaks preserved)
  on the patient page and beside the form, and a "Documentation" link in
  the calendar's appointment detail and in the patient's appointment
  history. The links are only shown to doctors and not for cancelled
  appointments.
- "No note yet" (404) is treated as a normal state in the frontend, not
  as an error. Admins see an explanation instead of notes, and no note
  requests are sent for them.

**What I learned**

- With a synchronous submit handler and `useMutation`, `isSubmitting` is
  never true while the request is running, so the button is not disabled
  and a double click can send two creates (the second fails with 409).
  `mutation.isPending` is the right signal. My older forms (booking and
  edit) should be changed the same way.
- Resetting the form with the saved values after a save makes the form
  "clean" again, so the "saved" message disappears when the user starts
  typing.

### Entry 4: Larger seed data (week 10)

**What I did**

- Extended the seed script from one doctor to 28 doctors, 73 patients,
  about 135 appointments and about 33 notes, so access rules between
  doctors can be tested. Appointment dates are relative to today so the
  dashboard always has "today" and upcoming appointments.
- Built test cases into the data: Anna has appointments and notes with
  two doctors, two completed appointments have no note yet, and there is
  a no-show, cancelled appointments and patients without phone or email.
- The seed now clears the database first (and refuses to run in
  production), so it can be run repeatedly.
- Phone numbers come from the range that the Swedish regulator (PTS)
  reserves for fictional use, and e-mail addresses are generated from
  names as plain ASCII.

**What I learned**

- Test data should be designed for the test cases you need. With only one
  doctor, "doctor B cannot read doctor A's note" could not be verified
  until week 10.
- Even random-looking dummy phone numbers can belong to real people, so
  fictional ranges are the safer choice for a healthcare prototype.

### Problems and solutions

- **"Cannot GET /api/patients/:id" as an HTML page.** A route that is not
  registered gives Express's default HTML 404, while my own errors are
  JSON. The route was missing in the router file. Lesson: an HTML 404
  means "no route matched", a JSON 404 means "the route ran".
- **A TypeScript error on `Prisma.AppointmentWhereInput`.** I had used a
  Prisma type that was never imported. The existing services filter with
  a plain `doctorId`, so I removed the type and followed the existing
  pattern.
- **Empty `$TOKEN` in curl tests (`No token provided`).** Shell variables
  only live in the terminal window where they were set, and tokens
  expire. Log in again and set the tokens in the same window. After
  reseeding the database, the browser also needs a fresh login because
  the old JWT points to a user that no longer exists.
- **TS18046 `error is of type unknown`** on `query.error.message`. The
  parameter types of the `retry` callback decide the error type TanStack
  Query infers. Typing the callback parameter as `Error` fixed it.
- **Duplicate route definitions.** I added new route lines with
  `authorize` but kept the old ones, so the first matching route silently
  won and the new one never ran. No error is shown, so it was found by
  comparing the 403 message in testing.

### Scope changes

- **Sharing notes between doctors** (the author gives another doctor
  read access, with the patient's consent) is classified SHOULD HAVE and
  planned for week 12 (permissions). If time is short it moves to future
  development. Author-only read access stays the rule until then.
- **Patient login** (see bookings, read notes, update contact details,
  grant and revoke access) is OUT OF SCOPE and listed under future
  development. A real patient portal needs strong identification
  (for example BankID) and access logging.
- Appointment rows in the patient history do not open the detail modal
  (COULD). They link to the documentation instead.
- The seed data was extended beyond the plan (small effort, high value
  for testing).
- Candidates noticed from the larger data, not yet decided: a doctor
  filter in the admin calendar (SHOULD, week 12) and searchable patient
  and doctor selects in the booking form (COULD, week 11).
- Known limitation for the report: the patient data protection law
  requirements (access logging, patient consent, blocking) are not met by
  the MVP.

### What I would do differently

- Create seed data with more than one doctor from the start, so access
  rules can be tested while they are built.
- Use `isPending` from the beginning in forms that submit through a
  mutation.
- Always check the HTML-versus-JSON difference first when an endpoint
  returns 404.

### Next (week 11)

- Documentation templates (the template selection in the documentation
  form).
- UX polish: consistent loading, empty and error states, confirmation
  dialogs, and fixing the older forms (`isPending`, accessible labels).

## Week 11 – Documentation templates and UX polish

### Summary

Week 11 added the last piece of the documentation flow, templates, and then
spent most of its time on quality. A doctor now chooses a template when
writing a new note (General consultation, Follow-up visit, Annual check-up
or Vaccination), and the form shows only the fields of that template. The
template is stored on the note and is locked after the first save.

The second half of the week was a deliberate pause in new features. When I
reviewed the screens I found the same markup repeated in many places, forms
whose labels were not connected to their fields, dialogs without keyboard
support, and a dashboard that showed an error as "No appointments today".
I built a few small shared components (`FormField`, `ConfirmDialog`,
`StateMessage` and loading, empty and error messages), made `Modal` work
with the keyboard, and moved the older forms and pages over to them. The
patient search was also improved so that a full name finds the patient.

None of this changes what the application does on a good day, but it
changes what the user sees when something goes wrong, which matters in a
healthcare context.

Two pieces of later work were started early: automated tests for the note
permissions (planned for week 13) and a responsive layout with a separate
sidebar component, which the admin pages in week 12 needed anyway.

### Entry 1: Documentation templates

**What I did**

- Backend: added `GET /api/documentation-templates` (doctors only) and an
  optional `templateId` on `POST /api/appointments/:id/notes`. An unknown
  template gives 400. The templates in the seed data now list field keys
  (`reasonForVisit`, `observation`, ...) instead of display labels.
- Frontend: a template select above the form for a new note (General
  consultation preselected), fields rendered from the template, and a
  read-only "Template: ..." line once the note exists. Changing template
  clears the fields the new template does not have, and a field that
  already contains text is always shown.
- 8 curl tests (200, 201, 400, 401, 403) and a manual UI checklist.

**What I learned**

- Storing keys instead of labels in the template content gives stable
  identifiers, and the frontend keeps one list of labels (`NOTE_FIELDS`).
- Locking the template after the first save avoids the hard question of
  what happens to text in fields that the new template does not have.
- The API only checks that the template exists, not that the content follows
  it. That is a documented limitation, not an oversight.

### Entry 2: Shared building blocks and accessibility

**What I did**

- Built `FormField` (label, field and error message, connected with `id`,
  `aria-invalid` and `aria-describedby`), `StateMessage`, `ConfirmDialog`
  and the small `LoadingMessage`, `EmptyMessage` and `ErrorMessage`.
- Improved `Modal`: `role="dialog"`, a title connected to the dialog,
  Escape closes only the topmost dialog, focus moves into the dialog and
  returns to the element that opened it, and the close button has a label.
- Moved `AppointmentForm`, `AppointmentDetail` and the documentation form
  to `FormField`, and replaced `window.confirm` with `ConfirmDialog` when
  cancelling an appointment (it now also shows an error if the request
  fails, which it did not before).

**What I learned**

- A render prop in `FormField` makes it impossible for a label and its field
  to get different ids.
- `useId` gives each form its own field ids. Two forms with a field called
  `date` would otherwise create duplicate ids.
- A synchronous submit handler with `useMutation` needs `mutation.isPending`
  to disable the button. `isSubmitting` is never true while the request runs.

### Entry 3: Consistent states and better patient search

**What I did**

- The dashboard now handles failed requests with an error message and a
  retry button. Before, a failed request showed "No appointments today."
- The patient pages (list, detail, history, previous notes) use the same
  loading, empty and error components, with the same retry rule for failed
  queries.
- Patient search: every word of the search must match the first or last name,
  so "anna andersson" finds Anna Andersson. The list is sorted by last name
  and then first name, so patients with the same last name keep a stable order.

**What I learned**

- An error must never look like an empty list. In a healthcare application
  "you have no appointments" and "the schedule could not be loaded" mean
  very different things.
- Searching for a full name is the first thing a user tries, so a search that
  matches the whole string against one column is not enough.

### Entry 4: Automated note permission tests (early start on week 13)

**What I did**

- Extracted `createApp()` to `backend/src/app.ts` so the Express app can be
  imported in tests without starting the HTTP server.
- Added Vitest and Supertest (`npm test`, `npm run test:watch`).
- Wrote an HTTP-level suite for clinical note access rules against seed
  data: author can read, no token → 401, admin → 403, other doctor cannot
  read or edit, and each doctor only sees their own notes for Anna.
- Documented the choice in `docs/decisions.md` (#28).

**What I learned**

- The seed scenarios (Anna + Erik + Sara) pay off as soon as the same cases
  become automated tests — no extra fixtures were needed.
- Starting with the highest-risk rules (journal access) gives more value
  than a broad but shallow suite.

### Entry 5: Responsive layout and Sidebar component (step 25b)

**What I did**

- Moved the navigation into a `Sidebar` component with menu items in
  `navItems.ts` and a role filter, as preparation for admin pages in week 12.
- Built mobile navigation: a menu button in the header opens the sidebar as a
  drawer below 768 px (Escape, click outside, link click, scroll lock, focus
  handling). I added a focus trap myself after keyboard testing showed that
  Tab left the drawer.
- Calendar on mobile: wrapping toolbar, "Today" button, labelled arrow
  buttons, an error state instead of an empty day, and DST-safe day navigation.
- Fixed horizontal overflow on the patient page, reordered the documentation
  page for mobile, made dialogs fit the visible screen height, and gave the
  login page margins, a card, the prototype label and autofill attributes.
- Used a small Console snippet to measure horizontal overflow on every page
  instead of judging it by eye.

**What I learned**

- Flex and grid children do not shrink below their content by default. Two
  different mobile bugs had this same cause (`min-w-0`, `grid-cols-1`).
- Tab order follows the DOM, not the visual position. A close button placed
  last in the DOM but shown at the top made the first Tab leave the drawer.
- Adding 24 hours is not the same as "next day" around daylight saving time.
- Device emulation is not a real device: a native select popup was misplaced
  only in Chromium's device mode.

### Problems and solutions

| Problem                                                                | Cause                                                                            | Solution                                                                              |
| ---------------------------------------------------------------------- | -------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| The dashboard showed an error as an empty schedule                     | The page only read `isLoading`, so a failed request left the list undefined      | Handle `isError`                                                                      |
| `Modal` could not be closed with the keyboard and lost focus           | No Escape handling or focus management                                           | Escape closes only the topmost modal (a list of open modals); focus moves in and back |
| A full name found nothing, and equal last names moved between requests | The whole string was matched against one column; sorting used the last name only | Word-by-word search, sort by last and first name (Entry 3)                            |
| The same route was registered twice in `index.ts`                      | Express shows no error for a duplicate route                                     | Removed it; found by reading the file, the same silent problem as in week 10          |
| `/documentation/null` in curl tests                                    | A new terminal window without the login token                                    | Log in again and set the variables in the same window                                 |
| A 30–40 second page load when testing loading states                   | The development server sends hundreds of files                                   | Load the app first, then throttle the network; the production build is three files    |
| Patient page scrolled sideways at 375 px                               | Grid column sized to the table's width                                           | `grid-cols-1` (`minmax(0, 1fr)`)                                                      |
| Tab left the drawer immediately                                        | Close button last in the DOM                                                     | Moved it first; focus trap                                                            |
| Calendar stuck on 25 October                                           | ±24 hours across the DST change                                                  | `addDays` with `setDate`                                                              |
| Calendar showed an empty day when the API was down                     | Only `isLoading` handled                                                         | `ErrorMessage` with "Try again"                                                       |
| Form below all previous notes on mobile                                | DOM order followed the desktop columns                                           | DOM order = mobile order, `lg:row-span-2` on desktop                                  |
| Select popup shifted left                                              | Chromium device emulation                                                        | None needed; checked in Firefox (real device week 13)                                 |

### Scope changes

- Delivered as planned: templates, shared components, confirmation dialog,
  consistent states and the older forms moved over.
- **Warning about unsaved changes** is OUT OF SCOPE. In-app navigation
  blocking needs a data router (`useBlocker`), which means rebuilding the
  routing for a small gain. It is listed as a limitation.
- **Searchable patient and doctor selects** (73 patients and 28 doctors in
  plain selects) are COULD, week 14 if time allows.
- **Marking the visit as completed when a note is saved** and **a "to
  document" list on the dashboard** (completed visits without a note) are
  COULD.
- **A doctor filter in the admin calendar** moves to week 12, where it
  belongs with permissions and admin features.
- Known limitation: the dialog does not trap Tab focus, so Tab can leave an
  open dialog. A production version should use a dialog library or the
  native `<dialog>` element.
- Step 25b was added before week 12 because the role-filtered `Sidebar` is
  needed for the admin pages anyway.
- Focus trap was planned out of scope but added for the drawer; a shared
  `useFocusTrap` for `Modal` moved to week 13.
- A week view is still missing from the calendar (MVP in the project brief);
  decide in week 12 or 14 whether to build a simple one or document the day
  view as enough.

### What I would do differently

- Handle `isError` in every view that fetches data from the start, instead of
  finding it when reviewing.
- Create the shared components earlier. The red error box existed in four
  places before I made one component for it.
- Build `Modal` with keyboard and focus support from the beginning.

### Next (week 12)

- Admin features: manage appointment types, a doctor filter in the admin
  calendar.
- Permissions and role-based UI (admin menu items via `roles` in `navItems.ts`).
- Decide on the calendar week view (build a simple one or document why the
  day view is enough).
- Sharing notes between doctors (SHOULD, with a cut-off: if the week is
  behind schedule it moves to future development).
- Continue automated tests in week 13 (conflicts, validation, more note
  cases); the permission suite is already in place as a foundation.

## Week 12 – Admin features and note sharing

### Summary

This week gave admins tools to manage the organisation's data: appointment
types can be created, edited, deactivated and activated again, and the
calendar shows one doctor at a time instead of overlapping blocks. The admin
pages are protected by a role-based route and only appear in the admin menu.

Doctors can now share a note with a colleague and revoke it again. Sharing is
read-only, needs a (simulated) consent confirmation and keeps a history of who
had access. The design was adjusted before building it so that a future patient
login could let patients share or give consent without changing the table.

Building the admin features uncovered three hidden problems: a Prisma type
update showed that a missing `doctorId` could have removed the doctor filter,
editing an appointment recalculated its end time from the type, and calendar
blocks used the type's duration. All three were fixed and the new rules are
covered by automated tests (33 tests in four suites).

### Entry 6: Appointment types and the doctor filter

**What I did**

- Added `isActive` to appointment types and admin endpoints to create, edit
  and change status, with validation (5–240 minutes in 5-minute steps,
  case-insensitive unique names).
- Built the admin page with a table, a form in a dialog and confirmation
  before deactivating, behind a `RequireRole` route and an admin-only menu item.
- Added a `doctorId` filter for admins and a doctor selector in the calendar
  that also preselects the doctor when booking.
- Kept the booked length when editing appointments and drew calendar blocks
  from `endTime`.

**What I learned**

- A stricter type after `prisma generate` pointed at a real security gap: the
  convenient fix would have made it worse.
- `Record<string, unknown>` as a Prisma `where` type switches off the checks
  that would have caught the same gap.
- When data can change over time (a type's duration), store what was booked and
  use that, not the current setting.

### Entry 7: Sharing notes between doctors

**What I did**

- Added `NoteShare` with history (`revokedAt`, new row when sharing again),
  `createdByUserId` and `consentConfirmedAt`.
- Extended `readableNotesWhere` (author OR active share) and derived
  `canReadNote` from it; added `canManageShares` for who may share.
- Built the sharing card on the documentation page and a "Shared by …" label
  without edit link on the patient page.
- Added a seed scenario (Sara shares with Johan) and Supertest suites for the
  admin rules and sharing.

**What I learned**

- Having the read rule in one function since week 10 meant sharing changed
  one function, not every endpoint.
- Thinking about a possible future feature (patient consent) is worth it before
  the table exists, but only to keep decisions cheap, not to build them early.
- Top-level code after `main()` in a script does not wait for `main` to finish.

### Problems and solutions

| Problem                                                    | Cause                                                       | Solution                                                              |
| ---------------------------------------------------------- | ----------------------------------------------------------- | --------------------------------------------------------------------- |
| TS2322 on `doctorId` after `prisma generate`               | A nullable value as filter on a required column             | `ownDoctorFilter` with 403 instead of `?? undefined`                  |
| Editing an old appointment would change its end time       | `updateAppointment` always used the type's current duration | Keep `endTime − startTime` unless the type changes                    |
| Blocks drawn with the wrong height after a duration change | Height from `appointmentType.duration`                      | Height from `endTime − startTime`                                     |
| Appointment with an inactive type could not be edited      | Its type was not among the options                          | Extra "(inactive)" option for the booked type                         |
| Seed failed with P2025                                     | Sharing scenario ran outside `main()`, before notes existed | `seedNoteShares()` awaited inside `main()`, lookups through relations |
| `npx prisma` offered to install Prisma 8                   | Command run from the repo root, not `backend/`              | Run Prisma commands in `backend/`                                     |

### Scope changes

- Note sharing between doctors (SHOULD) was built, since the checkpoint showed
  the week was ahead of schedule.
- The calendar week view was moved to future development (#41). It was
  built later after all, in phase 3 (#57).
- Patient-controlled sharing and consent stay out of scope; the data model
  leaves room for it (#38).
- `/admin/users` (COULD) was not built.

### What I would do differently

- Ask for the seed file before giving placement instructions for new seed
  data, instead of "add it at the end".
- Type Prisma `where` objects from the start instead of `Record<string, unknown>`.

## Week 12 (continued) – Quality, security, tests and redesign

### Summary

With the planned features done about three weeks early, this period was spent
on quality instead of new features, following a written plan
(`docs/archive/plan-v43-v46.md`). Finished work was merged to `main` through a pull
request, screenshots of the current design were saved before a planned
redesign, and setup instructions for a new computer were written.

A review of screenshots and the requirements found several gaps, which were
fixed: all borders were black because of a Tailwind v4 change, booking with an
unknown patient gave a database error, appointments could not change status in
the UI, completed appointments could still be edited, and bookings outside
opening hours were saved but never shown. Status changes now follow fixed
rules; admins can correct a final status with a reason, and every change is
kept in a history. Security was improved with a login rate limit, secure
headers, automatic logout on an expired session and clearing cached data on
logout.

The backend was cleaned up (no try/catch in controllers, one shared user type,
Swedish sorting), the frontend got its first tests (unit and component tests),
and a CI workflow now runs lint, build and all tests on every push. An
accessibility review with Lighthouse, axe and the keyboard, and a test on a
real phone, completed the quality phase.

Phase 3 then rebuilt the whole interface after a new design: design tokens
and self-hosted fonts, a calendar week view with a details panel, new
dashboards for doctors and admins, a rebuilt patient list and patient page,
vital signs in the visit note, status changes from the schedule and a
searchable select for patients and doctors (entries 13–18). The phase was
merged to `main` through a pull request.

### Entry 8: Plan, merge and documentation for others

**What I did**

- Wrote `docs/archive/plan-v43-v46.md` with phases and a status column, and merged the
  work from weeks 8–12 to `main` through a pull request.
- Took screenshots of every page before the redesign.
- Wrote `docs/setup.md` (setup on a new computer and troubleshooting),
  and updated the README.
- Updated the backlog with a status column, acceptance criteria for US-15 and
  US-16, the ER diagram, and a "Changes since week 1" section in the project
  brief instead of rewriting the original plan.

**What I learned**

- Planning documents are worth keeping unchanged: the difference between plan
  and result is useful material for the report.
- A setup guide needs to be tested on another machine; `hostname -I` in my
  guide did not exist on my own distribution.

### Entry 9: Bugs and gaps

**What I did**

- Restored a light default border colour (Tailwind v4 uses `currentColor`),
  with a darker colour for form controls for contrast.
- Made unknown ids in a request body return 400 everywhere (decisions #42).
- Added status changes in the UI with fixed rules, locked final statuses, admin
  corrections with a reason and a status history in the same transaction
  (decisions #43).
- Restricted bookings to opening hours, checked in the clinic's time zone
  (decisions #44).
- Logged users out automatically on 401, cleared the query cache on logout,
  and added an error boundary.

**What I learned**

- The user need (correcting mistakes) and traceability can both be met: allow
  corrections, but require a reason and log them. A strict lock would have
  made mistakes permanent.
- A minimum length matters: the first version accepted "." as a reason.
- Times stored in UTC must be checked against the clinic's time zone, not the
  server's.

### Entry 10: Security and clean-up

**What I did**

- Added a rate limit on failed logins and secure headers with helmet
  (decisions #45), and a test that both login error branches give the same
  response.
- Removed try/catch from every controller, since Express 5 forwards async
  errors (decisions #46), about 100 lines less.
- Replaced four copies of the requesting-user type with one, and sorted
  patients in Swedish order with `Intl.Collator` (decisions #47).
- Moved the booking form to the shared hooks and made `queryFn` always call the
  service through an arrow function.

**What I learned**

- Counting only failed logins protects against guessing without blocking a
  demo where users are switched often.

### Entry 11: Tests, CI, accessibility and a real device

**What I did**

- Set up Vitest and React Testing Library in the frontend: unit tests for
  dates, status rules, opening hours and the menu, and component tests for the
  status actions, the login form and the focus trap.
- Added a GitHub Actions workflow that lints, builds and tests both projects,
  with a PostgreSQL container for the backend tests (decisions #48).
- Replaced the mobile menu's own focus trap with a shared `useFocusTrap` used
  by every dialog (decisions #49).
- Ran Lighthouse, axe and a keyboard review; added a `main` landmark, better
  contrast, page titles and a skip link (decisions #50).
- Made the API URL configurable (`VITE_API_URL`) and tested the app on a
  Fairphone 6 (/e/OS) with Firefox over the local network.

**What I learned**

- A test only proves something if it can fail. I checked this by temporarily
  breaking the code the test protects.
- A component test that finds buttons by their name noticed that the status
  button labels had changed without anyone deciding it.
- CI found on its first run that the frontend could not be built on a clean
  machine: the test packages, scripts and config had disappeared from the
  committed files, but still worked locally from `node_modules`.
- Automated accessibility tools found two problems; the review of the code
  found two more (a constant page title, no skip link).

### Entry 12: Patient, doctor and account management

**What I did**

- Noticed that patients and doctors could only come from the seed and that
  users could not change their password, and added a phase 2b before the
  redesign.
- Patients: create and edit (doctors and admins), deactivate and reactivate
  (admins) with automatic, logged cancellation of future appointments.
- Doctors: create with a start password, edit, deactivate and reactivate;
  inactive users are locked out immediately, even with a valid token.
- My account: name, work phone, specialization and password change.
- Tests for the rejected cases and docs (decisions #51–#54).

**What I learned**

- In healthcare almost nothing is deleted. Patient records must be kept, and
  only IVO can decide to destroy them, so patients and doctors are deactivated.
- A decision in one layer can break another: a 401 for a wrong current password
  would have logged the user out, because the frontend treats 401 as an expired
  session.
- Tests that change seed users cannot run in parallel with the other test
  files, so those changes are tested manually.

### Entry 13: Calendar week view and the details panel (phase 3)

**What I did**

- Added `from`/`to` to `GET /api/appointments` (inclusive calendar days, at
  most 7, validated with Zod) so the week view needs one request
  (decision #57).
- Built the week view with a Day/Week switch, on screens from 768 px. The
  time axis, hour lines, now line and appointment list moved to a shared
  `CalendarGrid.tsx` used by both views.
- Made the details panel appear only when an appointment is chosen. Escape
  closes it, unless a modal is open, and focus goes back to the block that
  opened it.

**What I learned**

- Time zones belong in one place. The frontend sends the days it shows; the
  backend turns them into UTC limits. "Next calendar day" and "+24 hours" are
  not the same in a week with a daylight saving change.
- Two components listening for Escape on `document` run in the order they
  were registered, so the panel cannot rely on a modal stopping the event.
  Sharing the stack of open modals (`modalStack.ts`) solved it.
- Accessibility for a side panel is mostly about focus: where it goes when
  the panel opens, and where it comes back when it closes.

### Entry 14: Dashboards for doctors and admins (phase 3)

**What I did**

- Added `GET /api/appointments/to-document`: a doctor's completed visits
  without a note, oldest first (decision #58), and the patient's date of birth
  in every appointment response (decision #59).
- Rebuilt the doctor's dashboard after the mockup: a greeting, the next
  patient in a dark card with "Starts in …", today's schedule with date of
  birth and age, visits to document and today by status.
- Built the admin dashboard: today by status for the whole clinic and a table
  of the doctors working today. Each doctor links to their calendar through
  `/calendar?doctor=<id>` (decisions #60 and #61).
- Moved the dashboard logic into pure functions with unit tests, and added a
  Prettier check to CI.

**What I learned**

- A hypothesis must be tested. I first thought the array form of
  `$transaction` caused a warning from the database driver; the stack trace
  showed that any transaction with relations did, a known issue in Prisma 7.
- Automated and manual tests should not share a database. A test failed
  because I had documented the visits it expected while testing by hand.
- A test that is fine alone can time out when every file runs in parallel.
  This happened twice, so the frontend got a longer timeout for all tests.
- Where a component belongs depends on what it knows, not on how many pages
  use it: `components/` for building blocks, `features/` for anything that
  knows about appointments or patients.
- Formatting is only consistent when a machine checks it.

### Entry 15: Patients (phase 3)

**What I did**

- Added `hasNote` for doctors to a patient's appointment history, with the
  same function as the appointment list, so the rule lives in one place.
- Rebuilt the patient page after the mockup: a header with age, contact
  details, Book appointment with the patient preselected and the next
  appointment; the history as a table with links to notes (decision #62).
- Rebuilt the patient list, and made the duplicate warning explain the risk
  and link to the existing patient instead of letting it be accepted
  (decision #63).
- Moved "Latest measurements" to the documentation step, since the values do
  not exist until notes have vital signs.

**What I learned**

- A function that two features need belongs in `utils/`, not in one of the
  features.
- Two components can call the same query hook: TanStack Query sends one
  request and both read the same cache.
- A test describes what I decided, so it also catches code that drifted from
  the decision: the duplicate warning in the file was not the version I had
  planned, and the test found it.

### Entry 16: Documentation and vital signs (phase 3)

**What I did**

- Added eight optional vital signs to the clinical note, stored in the existing
  JSON content with plausibility limits in the API and the same limits in the
  form (decision #64).
- Rebuilt the visit note with numbered sections and the documentation page
  after the mockup: a visit header, the note in the main column, sharing and
  earlier documentation with a line of vital signs in a side column.
- Added Latest measurements to the patient page for doctors (decision #65).

**What I learned**

- Adding a field to a type can change what other code means. `keyof
NoteContent` suddenly included `vitals`, and TypeScript stopped code that
  assumed every key was text. A separate type for the text fields fixed it.
- Dependencies should point one way: `types/` and `config/` never import from
  `features/`. The limits moved to `config/vitals.ts` so the form schema and
  the features can share them.
- A form holds what the user typed, the API needs numbers. Validating the text
  and converting it in one place keeps both sides simple.
- I skipped a whole sub-step without noticing, because the page looked
  finished. The checklist at the end of each step is there to catch that.

### Entry 17: The remaining pages, and status changes from the schedule (phase 3)

**What I did**

- Moved the shared components, every form and dialog, the login page, My
  account and the admin pages to the design system, with a grep for old
  colour classes as the measurable "done" (decision #68).
- Made the user's name in the sidebar the link to My account.
- Let doctors change statuses from today's schedule and the calendar with one
  status menu (decision #67), and changed the rules: no-show → completed is
  part of the workflow, and doctors may correct their own final statuses with
  a reason (decision #66, changes #43).

**What I learned**

- Rules belong in the backend. The frontend only mirrors them, to show the
  right choices; "turning a rule off" in the frontend would only lead to
  errors from the API.
- A decision can be right for its time and wrong later. Locking final
  statuses was safe, but a one-doctor clinic has no administrator to ask.
- A browser computes table column widths from the content of every row, so
  a badge in one row moved the other columns. A fixed table layout fixed it.
- Where tests live is a convention: backend keeps them in `src/test/`, the
  frontend next to the file. Following the convention that is already there
  matters more than which one it is.

### Entry 18: A searchable select, and phase 3 done

**What I did**

- Built `SearchSelect` on Headless UI `Combobox`, with a search helper that
  ignores case and diacritics, and used it for patients and doctors in
  booking, the admin calendar and note sharing (decision #69).
- Moved note sharing to the new style.
- Finished phase 3: every page now follows the redesign.

**What I learned**

- An accessibility library can also break accessibility. Headless UI
  replaced my `aria-describedby`, so a screen reader would not have read the
  field's error. Only a test that checked the attribute found it.
- Vitest removes types without checking them. A missing export (an unsaved
  file) became `undefined` and a confusing runtime error, which `tsc` would
  have named at once.
- `register` in React Hook Form only works for native fields; a controlled
  component needs `Controller`.

### Problems and solutions

| Problem                                                          | Cause                                                                                        | Solution                                                                                     |
| ---------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| All borders black                                                | Tailwind v4 default border colour is `currentColor`                                          | Base layer default (gray-200, gray-500 for controls)                                         |
| Booking with unknown patient gave 500                            | Ids in the body were not checked                                                             | Check before writing; 400 for unknown ids (#42)                                              |
| "." accepted as a correction reason                              | Only "not empty" was required                                                                | Minimum 10 characters in both layers                                                         |
| Every backend test failed with `ECONNREFUSED`                    | PostgreSQL had not started after a restart                                                   | Start and enable the service; better hint in the test helper                                 |
| Frontend tests: "Found multiple elements"                        | No automatic cleanup without Vitest globals                                                  | `cleanup()` in `afterEach` in the setup file                                                 |
| CI: "Cannot find module 'vitest'"                                | Test dependencies, scripts and config not in the committed files                             | Declared them again; read `git status` before every commit                                   |
| Editor: unknown option `erasableSyntaxOnly`                      | The editor used an older built-in TypeScript                                                 | Use the workspace TypeScript (`.vscode/settings.json`)                                       |
| `hostname -I` not found                                          | Not available on every Linux distribution                                                    | Use `ip route get` in the setup guide                                                        |
| Booking from curl gave 400                                       | `date --iso-8601` sends `+02:00`, the API only accepted `Z`                                  | The API accepts offsets; show the full response with `jq`                                    |
| Two different 400s looked the same                               | Only the status code was printed                                                             | Print the error body                                                                         |
| Test expected undocumented visits, found none                    | Manual tests had documented them in the shared database                                      | Reseed; a message in the test; separate test database in phase 5                             |
| pg warning "client is already executing a query"                 | Prisma 7 sends a read with relations in parallel inside a transaction                        | No transaction for the read; pg stays on ^8                                                  |
| Login test timed out only in the full run                        | jsdom per file and typing character by character under load                                  | 15 s test timeout in the frontend                                                            |
| 26 files not formatted                                           | Prettier was only run by hand                                                                | `format:check` script and a CI step                                                          |
| `package.json` appeared in the repository root                   | An npm command was run from the root                                                         | Deleted; run npm commands inside `frontend/` or `backend/`                                   |
| `hasNote` missing on `PatientAppointment`                        | The type change went into the wrong interface                                                | TypeScript pointed at every use; added it to the right type                                  |
| Duplicate warning test failed                                    | The component file held a different version than planned                                     | Replaced it with the planned version                                                         |
| Build errors after adding `vitals` to the note type              | `keyof NoteContent` included the new field                                                   | A `NoteTextField` type for the four text fields                                              |
| `types/note.ts` imported from `features/`                        | Types were placed where they were first used                                                 | Types to `types/`, limits to `config/vitals.ts`                                              |
| Documentation page had the old form                              | Sub-step 3 was skipped                                                                       | Done afterwards, follow each step's checklist                                                |
| Test query for `term` found two elements                         | A `dt` gets no accessible name from its text                                                 | Compare the list of term texts instead                                                       |
| Columns moved when inactive patients were shown                  | Automatic table layout sizes columns from all rows                                           | `table-fixed`, long names are cut with "…"                                                   |
| An old test expected no changes from no-show                     | The rule changed (no-show → completed)                                                       | Updated the test to the new rule                                                             |
| The field's error was not in the select's accessible description | Headless UI sets `aria-describedby` from its own components and overwrote ours               | Set the attribute on the element with a ref after each render, a test checks the description |
| "undefined is not a function" in the booking form                | The new file was not saved, so the named import was `undefined`; Vitest does not check types | Saved the file; run `tsc -b` when an error looks strange; auto-save on focus change          |

### Scope changes

- A written plan for v.43–v.46 replaced the remaining roadmap weeks, since the
  features were done early.
- Added: admin corrections of a final status with a history (after deciding
  that a strict lock would make mistakes permanent).
- Moved to future development: logging time changes (COULD), a reason for
  cancellation, and a separate `RESCHEDULED` status (rejected).
- The redesign built in phase 3 (entries 13–18).
- Added phase 2b (patients, doctors, My account) before the redesign.
- Clinic settings (name, address, phone) added as COULD (2b.7).
- Phase 3.7 was meant to be visual only. Added after review: changing the
  status from the schedule, and doctors correcting their own final statuses
  (#66, #67).
- Headless UI was added in 3.7 instead of 3.8.
- The doctor in the booking form (admin) also got the searchable select, so
  the form uses one kind of select for people.

### What I would do differently

- Run `git status` and read the list before every commit; it would have caught
  the missing test setup before CI did.
- Check that a new test can fail as soon as I write it, not afterwards.

### Next

- Polish and MVP freeze.

## Week 13 – Polish: measurements fix and patient quick search (phase 5)

### Summary

Phase 5 started with two smaller pieces of work. The first was a layout bug on
the patient page: at exactly 1280 px the blood pressure value and its unit
stuck out of their box in "Latest measurements". The fix let the browser
decide the number of columns and made sure a number and its unit never break
apart.

The second was a patient quick search in the dashboard header for doctors
and admins (plan #46, decision #70). The server search now also matches a
birth year or a full date of birth, and the dashboard can find and open a
patient without going through the Patients page. Most of the time went to
keyboard and screen reader behaviour: the component library's defaults for
Tab and for hiding the rest of the page fit a form field, but not a search
that opens a page.

The week ended with the app deployed as a public demo on Render and Neon
(decisions #71 and #72). Since the demo accounts are public, a demo mode
stops visitors from locking each other out. The most useful lesson was not
technical: a database address with its password ended up in the shell
history, and handling secrets became part of the setup guide.

### Entry 1: Latest measurements overflowed their boxes

**What I did**

- Found that "138/86 mmHg" stuck out of its box on the patient page at a
  window width of exactly 1280 px, where `xl:grid-cols-7` split the main area
  into seven columns of about 125 px even when only five measurements existed.
- Replaced the fixed columns with an auto-fill grid
  (`repeat(auto-fill, minmax(10rem, 1fr))`), so the browser fits as many
  columns as there is room for, without breakpoints.
- Let the unit wrap below the value when a box is still too narrow
  (`flex-wrap` with `gap-x-1` instead of a margin), and put a non-breaking
  space between a number and its unit in `formatVitals`.

**What I learned**

- A layout bug can show up at a single width only. Checking exactly at the
  breakpoints finds what "desktop" and "mobile" checks miss.
- jsdom has no layout engine, so the width can only be checked by hand. The
  non-breaking space rule is covered by a unit test instead.
- A margin moves with an element to the next line; a gap only sits between
  items on the same line.

### Entry 2: Patient quick search on the dashboard

**What I did**

- Made the patient search on the server match a birth year (`1985`) or a date
  of birth (`1985-03-12`) as well as names, word by word, with a test that
  only reads data.
- Built `PatientQuickSearch` on Headless UI `Combobox` and placed it in the
  dashboard header: at least two characters, a 250 ms debounce, at most eight
  results with "Born YYYY-MM-DD", an "Inactive" badge, and Enter opens the
  patient's page (decision #70).
- Added Ctrl+K / ⌘K to move focus to the field, swallowed while a modal is
  open.
- Fixed three keyboard problems found in the browser and in tests: Tab opened
  the first patient, the shortcut opened the browser's own search while a
  modal was open, and the label and status message were hidden from screen
  readers while the list was open.
- Wrote 12 component tests, and checked that the new ones fail without their
  fix.

**What I learned**

- Library defaults are made for the common case. Headless UI selects the
  active option on Tab and hides the rest of the page while a list is open.
  Both suit a form field, but not a search that opens a page.
- A test that looks for elements by role (`getByRole("status")`) only finds
  what is in the accessibility tree. That is how it found the hidden status
  message.
- A shortcut handler has to decide every time whether the app or the browser
  owns the key. Returning early before `preventDefault` hands the key back to
  the browser.

### Entry 3: Deployment and a public demo

**What I did**

- Decided to deploy (plan #32) with a time box of 1.5 days, after comparing
  the current free plans: Render for the API and the frontend, Neon for
  PostgreSQL, all in Frankfurt (decision #71).
- Prepared the backend for production: start-up checks for the required
  variables, a CORS allow-list, and `trust proxy` so the login rate limit
  counts per visitor.
- Added a demo mode (decision #72): password changes, email changes and
  deactivating users are turned off, and My account shows a notice.
- Ran the migrations and the seed against Neon from my computer, deployed the
  API (migrations in the build command) and the frontend (rewrite to
  `index.html`), with auto-deploy only after CI passes.
- Tested the public site with both roles, on a phone, and after the API had
  slept (the first login took about 30 seconds).

**What I learned**

- A secret pasted on the command line ends up in the shell history. Read it
  into a variable with `read -rs` on its own line, and change the password if
  it leaks.
- `NODE_ENV=production` makes `npm ci` skip devDependencies, so the build
  needs `--include=dev`.
- Service names on a shared host are global: `puls-api` was taken and got a
  suffix, so addresses must be copied from the dashboard, not guessed.
- Free plans have limits that shape the demo, such as an API that sleeps
  after 15 minutes.

### Problems and solutions

| Problem                                                                                   | Cause                                                                                 | Solution                                                                              |
| ----------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| A unit stuck out of its measurement box at 1280 px                                        | Seven fixed columns at `xl`, about 125 px each                                        | Auto-fill grid with `minmax(10rem, 1fr)`, wrapping unit, non-breaking space           |
| A wrapped unit was indented                                                               | The `ms-1` margin followed the unit to the next line                                  | `gap-x-1` on the flex row                                                             |
| A test could not find the role `status`                                                   | Headless UI hides everything outside an open list by default (modal)                  | `modal={false}` on `ComboboxOptions`                                                  |
| Tab opened the first patient                                                              | Headless UI selects the active option on Tab                                          | Stop Tab in the capture phase and keep the browser's default, so focus moves on       |
| Ctrl+K opened the browser's search while a modal was open                                 | The handler returned before `preventDefault`                                          | `preventDefault` on every Ctrl+K; only the focus move is skipped                      |
| `SearchSelect` lost its label while the list was open                                     | Same Headless UI modal default; the old tests found the field before opening the list | `modal={false}` and a test that checks the name with the list open                    |
| Errors after switching computers (`lucide-react`, `clinicSettings`, `erasableSyntaxOnly`) | `node_modules`, the Prisma client and the editor's TypeScript are not in Git          | `npm ci`, `prisma migrate dev` and `prisma generate`, workspace TypeScript            |
| The Neon address ended up in the shell history                                            | Pasted on the same line as `read`; `&` in the address split the command               | Removed the line, cleared the history, reset the password; `read -rs` on its own line |
| A commit landed on `main`                                                                 | The feature branch was not created first                                              | Created the branch from it, moved `main` back with `git branch -f main origin/main`   |
| `isDemoMode is not a function` in a test                                                  | The new file was not saved                                                            | Saved it; run `tsc -b` when an error looks strange                                    |
| `useAuth must be used within an AuthProvider`                                             | The page test rendered `ProfileForm`, which needs the auth context                    | Replaced `ProfileForm` with a stand-in in that test                                   |

### Scope changes

- Added: a patient quick search on the dashboard (plan #46, COULD) and search
  by birth year or date of birth on the server.
- Rejected: a global search in the app's top bar on every page.
- Added: deployment to Render and Neon with a demo mode (plan #32–33).

### What I would do differently

- Test the keyboard (Tab, Escape, shortcuts with a modal open) in the first
  checklist, not after the feature works with the mouse.

### Next

- Screenshots (#36), usability test (#35b), documentation (#35) and the MVP
  freeze after v.46.

## Week 14 – Final fixes, screenshots and MVP freeze

**Period:** 9–15 November 2026 (calendar week 46)

### Summary

The last development week. Vulnerable packages were updated, layout problems on
phones and tablets were fixed, and smaller bugs on the dashboard, in the
calendar and in the appointment dialog were corrected. Screenshots of the
redesigned app were saved, and the usability test was planned and opened. The
MVP was frozen after this week: no new features, only fixes, tests and
documentation.

### Entry 1: Security updates and mobile layout

**What I did**

- Fixed vulnerabilities in production dependencies with `npm audit fix`,
  without `--force`, so only compatible updates were installed (plan #43).
- Fixed pages that were wider than the phone screen, a mobile menu that hid
  Log out behind the browser toolbar, and the admin and patient lists on a
  phone (plan #44).
- Used the mobile menu up to 1024 px instead of 768 px, so tablets in portrait
  get the full width.

**What I learned**

- Text that is only for screen readers can still affect the layout: it is
  absolutely positioned and needs a positioned ancestor to stay inside a
  scrolling table.

### Entry 2: Status menu, calendar and dashboard

**What I did**

- Made the status menu visible inside the appointment dialog, and added it to
  the appointment history on the patient page.
- Removed a duplicate separator in the calendar's appointment blocks.
- Limited "To document" on the dashboard to the five oldest visits, with a
  show-more toggle.

**What I learned**

- A menu rendered in a portal does not inherit the dialog's layer; it needs
  its own matching `z-index`.

### Entry 3: Screenshots and usability test plan

**What I did**

- Saved screenshots of the redesigned app on desktop and mobile in
  `docs/screenshots/after/`.
- Wrote the plan in `docs/usability-test.md`: five tasks, an ease rating per
  task and the System Usability Scale (SUS).
- Added a separate seed script with 30 completed visits without a note, so
  participants do not run out of visits to document.
- Opened the web form on 11 November, run against the public demo.

**What I learned**

- A shared demo has to be prepared for a test: tasks must not collide, and an
  answer that will be checked must not change during the test.

### Problems and solutions

| Problem                                       | Cause                                                                      | Solution                                 |
| --------------------------------------------- | -------------------------------------------------------------------------- | ---------------------------------------- |
| Pages were 519 px wide on a 393 px screen     | Screen-reader text in table headers escaped the scrolling table boxes      | A positioned ancestor on the table boxes |
| Log out was hidden behind the browser toolbar | The mobile menu did not use the visible height                             | `h-dvh`                                  |
| Badges on two admin pages looked wrong        | `Badge` was imported from the icon library instead of the app's components | Import the app's own `Badge`             |
| The status menu was not visible in the dialog | The menu (`z-30`) was rendered behind the dialog (`z-50`)                  | `z-50` on the menu                       |

### Scope changes

- MVP freeze after calendar week 46.
- Moved to future development: admin statistics, recently added patients,
  trends for vital signs, a separate test database, one constant for the time
  zone and server-side search in the patient select (plan #38–#42, #45).

### What I would do differently

- Test every page on a phone and a tablet directly after the redesign, instead
  of in the last week before the freeze.

### Next

- Collect the usability test results, strengthen the tests and write the
  report.

## Week 15–16 – Usability test and backend tests

**Period:** 16 November – 6 December 2026 (calendar weeks 47–49)

### Summary

After the freeze, the work was about checking the MVP. The usability test ran
until 1 December with good results, and the backend tests got better coverage
of appointment conflicts and became deterministic.

### Entry 1: Backend tests

**What I did**

- Added tests for the conflict check when an appointment is created, edited
  and cancelled.
- Made the backend tests deterministic: test files run one at a time, the time
  zone is fixed, and the conflict tests clean up after themselves.
- Reset mocks and environment variables after every test.

**What I learned**

- Test files that share one database can affect each other when they run in
  parallel. Running them one at a time removes that source of random failures.

### Entry 2: Usability test

**What I did**

- Ran the test as a web form from 11 November to 1 December 2026, with 9
  participants.
- Result: a SUS score of 92 and an average Single Ease Question (SEQ) score of
  6.8 out of 7. See `docs/usability-test.md`.

**What I learned**

- The participants rated the core workflow as easy, but with only 9
  participants the result is an indication and not proof.

### Problems and solutions

| Problem                                    | Cause                                                | Solution                                                       |
| ------------------------------------------ | ---------------------------------------------------- | -------------------------------------------------------------- |
| Backend tests could give different results | Parallel files shared one database; time zone varied | One file at a time, fixed `TZ`, tests that clean up after them |

### Scope changes

- None. The MVP was frozen.

### What I would do differently

- Make the tests independent of each other from the start, instead of after
  the freeze.

### Next

- Final fixes, the report and the presentation.

## Week 17 – Final fixes, report and presentation

**Period:** 7–18 December 2026 (calendar weeks 50–51)

### Summary

The project was finished. Two layout problems were fixed, the report was
submitted on 18 December, and the presentation was held in week 51. The app
stays available as a public demo on Render and Neon in the EU (Frankfurt).

### Entry 1: Final UI fixes

**What I did**

- Aligned the vital sign inputs when a label wraps onto two lines. The first
  fix aligned the fields to the bottom, but then an error message below one
  field lifted its input. The final solution uses CSS subgrid with separate
  rows for label, input and error.
- Kept the status column visible in the patient's appointment history at a
  window width of 1280 px, where the table overflowed.

**What I learned**

- With subgrid, separate fields can share the same rows, so a long label or an
  error message does not move the neighbouring inputs.

### Entry 2: Delivery

**What I did**

- Submitted the report on 18 December 2026 and held the presentation in week 51.
- Updated the README with screenshots and the final status, and cleaned up the
  documentation.

### Problems and solutions

| Problem                                            | Cause                                               | Solution                                         |
| -------------------------------------------------- | --------------------------------------------------- | ------------------------------------------------ |
| Vital sign inputs were not level at 1280 px        | The label "Respiratory rate" wrapped onto two lines | CSS subgrid with rows for label, input and error |
| The status column was cut off in the history table | The table was wider than its box at 1280 px         | Tighter column gaps, and text cells may wrap     |

### Scope changes

- None. Only fixes and documentation after the freeze.

### What I would do differently

- Check every page at 1280 px as a fixed step, since several layout bugs
  showed up at exactly that width.

### Next

- The project is finished. Ideas for further development are in
  `docs/future-roadmap.md`.
