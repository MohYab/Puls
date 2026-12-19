# Setup – Puls

Tested on Linux, notes for macOS and Windows where they
differ.

## 1. Install the tools

| Tool       | Version                                           | Check            |
| ---------- | ------------------------------------------------- | ---------------- |
| Git        | any recent                                        | `git --version`  |
| Node.js    | 20.19+ (22 LTS recommended, required by Prisma 7) | `node -v`        |
| PostgreSQL | 15 or newer                                       | `psql --version` |
| jq         | optional, for the curl examples                   | `jq --version`   |

- **Node:** use [nvm](https://github.com/nvm-sh/nvm) (`nvm install 22`) or the
  installer from nodejs.org. Package managers sometimes ship an older version.
- **PostgreSQL:** Linux via the package manager (then start the service, e.g.
  `sudo systemctl enable --now postgresql`), macOS via Postgres.app or
  Homebrew, Windows via the installer from postgresql.org.
- **Tests:** Vitest 5 needs Node 22.12 or newer, so use Node 22 LTS to run
  `npm test`. CI also runs on Node 22.

## 2. Clone the repository

```bash
git clone https://github.com/MohYab/Puls.git
cd Puls
```

## 3. Create the database and user

Open psql as the PostgreSQL superuser:

```bash
sudo -u postgres psql      # Linux
psql postgres              # macOS
```

Then run (choose your own password):

```sql
CREATE USER puls_user WITH PASSWORD 'change-me' CREATEDB;
CREATE DATABASE puls_dev OWNER puls_user;
\q
```

- `CREATEDB` is needed because `prisma migrate dev` creates a temporary
  "shadow database".
- Making `puls_user` the owner gives it the rights on the `public` schema that
  PostgreSQL 15+ no longer grants by default.

## 4. Backend

```bash
cd backend
npm install
cp .env.example .env
```

Edit `backend/.env`:

```env
DATABASE_URL="postgresql://puls_user:change-me@localhost:5432/puls_dev?schema=public"
JWT_SECRET="<a long random string>"
PORT=3001
TZ=Europe/Stockholm
```

Generate a secret with `openssl rand -base64 32`.

Create the tables, generate the Prisma client and add test data:

```bash
npx prisma migrate deploy   # applies the existing migrations
npx prisma generate         # Prisma 7 does not do this automatically
npx prisma db seed          # fictional test data, can be run again at any time
npm test                    # should be green
npm run dev                 # http://localhost:3001
```

`migrate deploy` only applies migrations that already exist. Use
`npx prisma migrate dev --name <name>` only when you change `schema.prisma`.

**Always run Prisma commands from `backend/`.** From the repo root, `npx`
does not find the local Prisma and offers to install Prisma 8, which does not
work with this project. Answer `n`.

## 5. Frontend

In a new terminal:

```bash
cd frontend
npm install
npm run dev                 # http://localhost:5173
```

The frontend expects the backend at `http://localhost:3001/api`.

## 6. Log in

All test users have the password `password123`: `erik@puls.test`,
`sara@puls.test`, `johan@puls.test` (doctors) and `admin@puls.test`. See the
README for all seed users and scenarios.

## Working on more than one computer

- `git pull` before you start, commit and push before you leave.
- `.env` is not in git. Create it on each computer (step 4).
- The database is not synced between computers. Run `npx prisma db seed`
  after pulling; all test data is recreated relative to today.
- After pulling changes to `schema.prisma`: `npx prisma migrate deploy` and
  `npx prisma generate`, then restart `npm run dev`.
- After pulling changes to `package.json`: `npm install` in that folder.

## Testing on a phone

1. Find the computer's IP on the local network:
   `ip route get 1.1.1.1 | awk '{for (i = 1; i <= NF; i++) if ($i == "src") print $(i + 1)}'`
   (or look for a `192.168.…` or `10.…` address in `ip -4 -brief addr show`).
   `hostname -I` is not available on every distribution.
2. Create `frontend/.env.local` with `VITE_API_URL=http://<ip>:3001/api`
3. Start the backend as usual and the frontend with `npm run dev -- --host`
4. Open `http://<ip>:5173` on a phone on the same Wi-Fi

If the phone cannot reach the page, the computer's firewall is probably
blocking ports 5173 and 3001. Delete `.env.local` afterwards.

## Troubleshooting

| Error                                               | Cause                                             | Fix                                                                                       |
| --------------------------------------------------- | ------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `role "<your username>" does not exist` (psql)      | psql logs in with your OS user name by default    | `psql -h localhost -U puls_user -d puls_dev`                                              |
| `P1010: User was denied access`                     | `DATABASE_URL` is not loaded or password is wrong | Check `backend/.env`, run commands from `backend/`                                        |
| `P3014` (shadow database)                           | `puls_user` cannot create databases               | `ALTER USER puls_user CREATEDB;` as superuser                                             |
| `permission denied for schema public`               | The database is owned by another user             | Superuser in `puls_dev`: `ALTER SCHEMA public OWNER TO puls_user;`                        |
| `Need to install the following packages: prisma@8…` | Command run outside `backend/`                    | Answer `n`, `cd backend`, run again                                                       |
| `Prisma only supports Node.js versions 20.19+…`     | Node is too old                                   | Install Node 22 LTS                                                                       |
| Cannot find module `../generated/prisma/...`        | Prisma client not generated                       | `npx prisma generate`                                                                     |
| `EADDRINUSE: :::3001`                               | Backend already running in another terminal       | Stop the other process or change `PORT`                                                   |
| Login works but pages show 401                      | Token from an old seed (IDs changed)              | Log out and log in again                                                                  |
| Frontend shows "Failed to fetch"                    | Backend is not running                            | `npm run dev` in `backend/`                                                               |
| `ECONNREFUSED`, every login in the tests gives 500  | PostgreSQL is not running (e.g. after a restart)  | `sudo systemctl start postgresql`; `sudo systemctl enable postgresql` to start it on boot |
| Editor: "Unknown at rule @theme"                    | The built-in CSS linter does not know Tailwind    | Install Tailwind CSS IntelliSense; `.vscode/settings.json` maps `*.css` to Tailwind       |

## Server refuses to start: "The server must run with TZ=Europe/Stockholm"

The calendar counts days in the clinic's time zone (decision #57). Make sure
`backend/.env` has the line `TZ=Europe/Stockholm` (it is in `.env.example`).
A `TZ` set in the terminal wins over `.env`; remove it with `unset TZ`.

## Deployment

The public demo runs on free plans, all in Frankfurt (decision #71):

| Part     | Service                  | Address                                |
| -------- | ------------------------ | -------------------------------------- |
| Frontend | Render, static site      | https://puls-web.onrender.com          |
| API      | Render, web service      | https://puls-api-bazo.onrender.com/api |
| Database | Neon, PostgreSQL project | `puls` (direct connection, no pooling) |

Both Render services deploy `main` automatically, but only after CI has
passed. Secrets (`DATABASE_URL`, `JWT_SECRET`) are stored only in Render's
environment variables: never in the repository or in `.env` files.

### Render: API (web service)

| Setting           | Value                                                                                       |
| ----------------- | ------------------------------------------------------------------------------------------- |
| Root directory    | `backend`                                                                                   |
| Build command     | `npm ci --include=dev && npx prisma generate && npx prisma migrate deploy && npm run build` |
| Start command     | `npm start`                                                                                 |
| Health check path | `/api/health`                                                                               |
| Auto-deploy       | After CI checks pass                                                                        |

Environment variables: `NODE_ENV=production`, `DEMO_MODE=true`,
`TZ=Europe/Stockholm`, `DATABASE_URL` (Neon), `JWT_SECRET`
(`openssl rand -base64 48`), and `CORS_ORIGIN` (the frontend's exact address,
without a trailing `/`).

- `--include=dev`: with `NODE_ENV=production`, `npm ci` skips devDependencies,
  and the build needs TypeScript and Prisma.
- Migrations run in the build command because the pre-deploy command is only
  available on paid plans. `migrate deploy` only applies missing migrations.
- The server refuses to start if `DATABASE_URL`, `JWT_SECRET` or `CORS_ORIGIN`
  is missing, or if the secret is the example value (decision #71).

### Render: frontend (static site)

| Setting           | Value                                 |
| ----------------- | ------------------------------------- |
| Root directory    | `frontend`                            |
| Build command     | `npm ci && npm run build`             |
| Publish directory | `dist`                                |
| Rewrite           | `/*` → `/index.html` (action Rewrite) |
| Auto-deploy       | After CI checks pass                  |

Environment variables: `VITE_API_URL=https://puls-api-bazo.onrender.com/api`
and `VITE_DEMO_MODE=true`. `VITE_` variables are built into the files, so
deploy again after changing them.

### Before a demo: reset the data

Run from `backend/` on your own computer. Get the address from Neon
(Connect, pooling off). Read it into a variable on its own line, so it never
ends up on the command line or in the shell history:

```bash
read -rs NEON_URL            # press Enter, then paste the address and press Enter
DATABASE_URL="$NEON_URL" npx prisma db seed
```

Open the site a minute before the demo, so the API has woken up.

### If a secret leaks

- Database address: Neon → Roles → Reset password, then update
  `DATABASE_URL` in Render.
- `JWT_SECRET`: generate a new one and update it in Render. Everyone is logged
  out, which is harmless in the demo.

### Deployment troubleshooting

| Problem                                        | Cause                                           | Fix                                                   |
| ---------------------------------------------- | ----------------------------------------------- | ----------------------------------------------------- |
| Login fails with a CORS error in the Console   | `CORS_ORIGIN` differs from the frontend address | Copy the exact address from Render, no trailing `/`   |
| "Not Found" when reloading `/patients/<id>`    | The rewrite to `index.html` is missing          | Add `/*` → `/index.html` (Rewrite) to the static site |
| Frontend still calls the old API address       | `VITE_` variables are built in                  | Deploy the static site again                          |
| Build fails: `tsc` or `prisma` not found       | `npm ci` skipped devDependencies                | Use `npm ci --include=dev` in the build command       |
| Server stops: "Missing environment variables…" | A required variable is not set in Render        | Add it under Environment                              |
| First request takes 30–60 seconds              | The free API sleeps after 15 minutes            | Expected; open the site before a demo                 |
