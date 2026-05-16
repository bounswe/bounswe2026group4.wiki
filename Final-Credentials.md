# Final Credentials & Local Test Setup

This page lists the **credentials required to run and test the project locally**, plus a step-by-step walkthrough that takes a fresh clone all the way to a green test run across all three layers (backend, web, mobile).

It is intended for the graders evaluating the final milestone deliverable.

---

## 1. What credentials are needed?

The project depends on a small set of third-party services. The table below shows which ones a grader needs to provide a value for in order to run the test suites locally.

| Credential / variable | Purpose | Needed to run tests locally? | Where it lives |
|---|---|---|---|
| `SECRET_KEY` | Django session / CSRF signing | Yes — but any random string works | `.env` (project root) |
| `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_ROOT_PASSWORD` | MySQL credentials for the Docker `db` service | Yes — defaults in `.env.example` are fine | `.env` (project root) |
| `NOMINATIM_CONTACT_EMAIL` | Identifies the app to OpenStreetMap's free Nominatim geocoding service (their usage policy requires a real contact address; placeholder values are HTTP-403'd) | **Yes** — set to your own email | `.env` (project root) |
| `EXPO_PUBLIC_API_BASE_URL` | Mobile app → backend API base URL | Yes for running the mobile app, **not required for `npm test`** | `mobile/.env` |
| `EXPO_PUBLIC_MAP_API_KEY` | Google Maps tiles on the Android mobile build | No for tests; only if you want native Google Maps rendering on Android | `mobile/.env` |
| `RESEND_API_KEY` | Transactional email via Resend (production only) | **No** — local dev uses Mailpit (Docker) or the Django console backend | `.env.prod` only |
| `SENTRY_DSN` | Production error tracking | **No** | `.env.prod` only |

### Do I need to share anything from the production server?

**No.** Nothing from the deployed server (`storymap.page`) is needed to run the project locally. The production-only secrets — `RESEND_API_KEY`, `SENTRY_DSN`, the SSL certificates, the deployment SSH key — exist purely so the live instance can send real email and report errors. Local tests bypass all of them:

- Email goes to **Mailpit** (a local SMTP catcher) when running with Docker Compose — viewable at <http://localhost:8025>.
- Sentry stays disabled because `SENTRY_DSN` is empty by default.
- The grader is not deploying the app, so the SSL/SSH artifacts are irrelevant.

Sharing those production credentials would be a security mistake, not a help.

---

## 2. Prerequisites

| Tool | Used by | Install |
|---|---|---|
| **Docker Desktop** (Windows/macOS) or **Docker Engine** (Linux) | Backend + DB | <https://www.docker.com/products/docker-desktop/> |
| **Node.js 20+** and **npm** | Web frontend + mobile | <https://nodejs.org/> |
| **Git** | Cloning the repo | <https://git-scm.com/> |

> On WSL 2 use `docker compose` (with a space) — the legacy `docker-compose` hyphenated binary is not available.

---

## 3. Clone the repository

```bash
git clone https://github.com/bounswe/bounswe2026group4.git
cd bounswe2026group4
git checkout final-milestone   # the tagged final release
```

---

## 4. Backend tests (Django / pytest, in Docker)

The backend depends on MySQL and a number of Python packages — **everything is run inside Docker**, you do not need a local Python or MySQL installation.

### 4.1 Configure `.env`

```bash
cp .env.example .env
```

Open `.env` and make sure these are set:

```env
SECRET_KEY=<any random string, e.g. output of: python3 -c "import secrets; print(secrets.token_urlsafe(50))">
DB_NAME=historystorymap
DB_USER=dbuser
DB_PASSWORD=dbpassword
DB_ROOT_PASSWORD=rootpassword
NOMINATIM_CONTACT_EMAIL=your-real-email@example.com   # ← required: use YOUR email
```

The Nominatim contact email is the one credential a grader must replace. Any real address works — it is sent in the `User-Agent` header so OpenStreetMap can reach you if your tests ever hammer their public API.

### 4.2 Build the containers (first time only)

```bash
docker compose build
```

This builds the backend Docker image and downloads the MySQL 8.0 image.

### 4.3 Run the full backend test suite

```bash
docker compose run --rm --entrypoint="" web sh -c "pytest"
```

Expected result: **1,689 tests passing**.

Notes on the command:
- `--entrypoint=""` skips the `entrypoint.sh` migrate step (otherwise the container tries to migrate the prod DB before running tests).
- `pytest.ini` already sets `DJANGO_SETTINGS_MODULE=config.settings.test`, so no extra flags are needed.
- The first run will be slow because Docker pulls the MySQL image and installs Python dependencies. Subsequent runs are fast.

### 4.4 Useful variants

```bash
# A single app
docker compose run --rm --entrypoint="" web sh -c "pytest apps/users/tests/ -v"

# A single test file
docker compose run --rm --entrypoint="" web sh -c "pytest apps/stories/tests/test_views.py -v"

# With JUnit XML output (for CI-style reports)
docker compose run --rm --entrypoint="" web sh -c "pytest --junitxml=reports/backend-junit.xml"
```

---

## 5. Web frontend tests (Vitest + Playwright)

The web frontend has two independent test suites: **unit tests** with Vitest and **end-to-end tests** with Playwright. Both run on the host machine using Node — Docker is not required.

### 5.1 Install dependencies

```bash
cd frontend
npm install
```

### 5.2 Unit tests (Vitest)

```bash
npm run test:run
```

Expected result: **1,141 tests passing**.

No backend or environment configuration is required — components are tested in isolation with mocked dependencies.

### 5.3 End-to-end tests (Playwright)

The Playwright suite **mocks all backend traffic** via `page.route`, so a live Django backend is not required. The Vite dev server is started automatically by Playwright on port 5173.

```bash
# One-time: install the Chromium browser Playwright drives
npm run test:e2e:install

# Run the full E2E suite (headless)
npm run test:e2e

# Or interactively, in the Playwright UI
npm run test:e2e:ui
```

---

## 6. Mobile tests (Jest)

The mobile app uses Jest for unit and component tests. Tests run on the host using Node — no Android device, emulator, or Expo build is required.

### 6.1 Install dependencies

```bash
cd mobile
npm install
```

### 6.2 (Optional) Set up `.env`

The Jest tests **do not** require a `.env` file — they mock the API layer. The mobile `.env` is only needed if you also want to launch the app itself via `npx expo start`.

If you do want to launch the app:

```bash
cp .env.example .env
```

Then fill in:

```env
EXPO_PUBLIC_API_BASE_URL=http://10.0.2.2:8000   # Android emulator; use http://localhost:8000 on iOS
EXPO_PUBLIC_MAP_API_KEY=                        # optional — leave empty unless you have a Google Maps key
EXPO_PUBLIC_ENV=development
```

### 6.3 Run the mobile test suite

```bash
npm test
```

Expected result: **416 tests passing**.

### 6.4 Type checking

```bash
npm run typecheck
```

---

## 7. End-to-end summary

A fresh clone → green tests path, in order:

```bash
git clone https://github.com/bounswe/bounswe2026group4.git
cd bounswe2026group4
git checkout final-milestone

# Backend
cp .env.example .env                                # then set NOMINATIM_CONTACT_EMAIL
docker compose build
docker compose run --rm --entrypoint="" web sh -c "pytest"

# Web (in a new terminal)
cd frontend
npm install
npm run test:run
npm run test:e2e:install
npm run test:e2e

# Mobile (in a new terminal)
cd ../mobile
npm install
npm test
```

Total expected: **1,689 + 1,141 + 416 = 3,246 tests passing**, across the three layers.

---

## 8. Pre-generated test reports

If running the suites locally is not practical, the latest CI-generated reports are linked from the [Final Milestone Deliverables](https://github.com/bounswe/bounswe2026group4/wiki/Final-Milestone-Deliverables#46-testing--quality-assurance) page:

- Backend, Frontend, Mobile — HTML reports rendered via `htmlpreview.github.io`
- JUnit XML reports for each layer — in `reports/` on `main`

---

## 9. Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `docker-compose: command not found` | Using the legacy hyphenated CLI | Use `docker compose` (space) — Docker Desktop ships v2 |
| Backend startup warning about `NOMINATIM_CONTACT_EMAIL` being a placeholder | The example value is unchanged | Set it to your real email in `.env` |
| Backend tests hang on first run | MySQL image still downloading or initialising | Give it 1–2 minutes the first time; subsequent runs are fast |
| Playwright tests fail with "browser not installed" | Chromium not downloaded yet | Run `npm run test:e2e:install` once |
| Mobile `npm install` fails on Node 18 | Expo SDK 54 needs Node 20+ | Upgrade Node (use `nvm install 20`) |
| MySQL `IntegrityError → TransactionManagementError` in tests | MySQL aborts the transaction on constraint violation | Already handled in production code via `transaction.atomic()`; not something a grader will hit |
