# Architecture – Puls

## Overview

```mermaid
flowchart LR
    subgraph Frontend["Frontend (React + Vite)"]
        UI[Pages / Components]
        RQ[TanStack Query]
        UI --> RQ
    end

    RQ -- HTTP (JSON) --> API

    subgraph Backend["Backend (Express + TypeScript)"]
        API[Routes] --> MW[Middleware: auth, role, validate]
        MW --> CTRL[Controllers]
        CTRL --> SVC[Services]
        SVC --> PRISMA[Prisma Client]
    end

    PRISMA --> DB[(PostgreSQL)]
```

## Backend request flow

1. **Route** – maps an HTTP method + path to a controller.
2. **Middleware** – `authenticate` (verifies JWT), `authorize(role)` (checks
   role), `validate(schema)` (checks request body with Zod).
3. **Controller** – reads the request, calls a service, sends the response.
   No business logic here.
   Async errors are forwarded to `errorHandler` by Express 5, so controllers
   have no try/catch.
4. **Service** – contains the business logic (e.g. conflict checking) and
   calls Prisma directly. No separate repository layer — Prisma is the data
   access layer.
5. **Prisma Client** – talks to PostgreSQL.

Example for `POST /api/appointments`:

```
routes/appointments.ts
  → authenticate
  → validate(createAppointmentSchema)
  → createAppointmentHandler (controller)
      → createAppointment (service)
          → checks for time conflicts
          → prisma.appointment.create(...)
```

## Folder structure

```
/frontend
  src/
    components/     Reusable, domain-agnostic UI (Button, Card, Modal...)
    features/        One folder per domain with its components, hooks and API calls (account, appointments,
                     appointmentTypes, auth, calendar, clinic, dashboard, doctors, documentationTemplates,
                     notes, patients)
    layouts/         AppLayout, AuthLayout, Sidebar, navItems (role filter), MobileNavDrawer
    pages/           Route-level components
    hooks/           Shared hooks (e.g. useFocusTrap, useDebouncedValue)
    services/        apiClient (fetch wrapper) and authEvents (expired session)
    schemas/         Zod schemas for form validation
    types/           Shared TypeScript types
    utils/           Date formatting, status rules, etc.
    config/          Constants (opening hours, vital sign limits, demo mode)
    assets/          Static images
    test/            Test setup, fixtures and render helper (tests sit next to the code)

/backend
  src/
    app.ts            createApp() – Express app without listen (used by index.ts and by tests)
    index.ts          Loads env, calls createApp(), starts the server
    routes/           Express routers, one file per resource
    controllers/      Request/response handling
    services/         Business logic
    middleware/       authenticate, authorize, validate, errorHandler
    validators/       Zod schemas for request bodies
    types/            Shared TypeScript types
    utils/            Helpers (status rules, opening hours, time zone, errors, demo mode, Prisma client)
    generated/        Prisma client (generated, not in Git)
    test/             HTTP-level tests (Vitest + Supertest) and shared helpers
  prisma/             schema.prisma, migrations, seed.ts, usability-seed.ts
```

### createApp()

`createApp()` sets up the app in this order: `trust proxy` (production only),
`helmet`, CORS (`CORS_ORIGIN`), JSON parsing, `GET /api/health`, the rate limit
on `/api/auth/login` (off in tests), the routers under `/api`, and last
`errorHandler`.

## Cross-cutting decisions

- **Time zones:** all timestamps stored in UTC in PostgreSQL. The frontend
  converts to `Europe/Stockholm` for display using a small date utility.
- **Errors:** every error response has the shape
  `{ "error": { "code": "STRING_CODE", "message": "human readable" } }`.
  Known error codes are listed in `docs/api.md`.
- **Auth:** JWT sent as `Authorization: Bearer <token>`. localStorage, see decisions #13
- **No delete of appointments:** cancelling sets `status = CANCELLED`
  instead of removing the row.
- **Automated tests:** Vitest + Supertest hit the real app and seeded DB.
  Note access rules are covered first; see `docs/decisions.md` (#28) and
  `docs/manual-testing.md`.
