# Test Plan & Coverage

## Table of Contents

- [1. Overview](#1-overview)
- [2. Testing Strategy](#2-testing-strategy)
- [3. Testing Frameworks & Tools](#3-testing-frameworks--tools)
- [4. Test Architecture](#4-test-architecture)
- [5. Backend Test Plan](#5-backend-test-plan)
- [6. Frontend Test Plan](#6-frontend-test-plan)
- [7. CI/CD Integration](#7-cicd-integration)
- [8. Core Use Case Scenarios](#8-core-use-case-scenarios)
- [9. Acceptance Criteria](#9-acceptance-criteria)
- [10. Traceability Matrix](#10-traceability-matrix)
- [11. Current Coverage Report](#11-current-coverage-report)

---

## 1. Overview

This document defines the testing strategy, test plan, acceptance criteria, and current coverage status for the **Local History Story Map** project. The project follows a monorepo structure with a Django REST Framework backend and a React (Vite) frontend.

**Testing Philosophy:**
- Every feature must include unit tests (enforced via PR checklist)
- Test-driven development (TDD) is the preferred workflow: write tests first, then implement
- Tests must pass locally before opening a pull request
- CI pipeline gates merges on test results

---

## 2. Testing Strategy

### 2.1 Test Pyramid

| Level | Scope | Backend | Frontend | Status |
|-------|-------|---------|----------|--------|
| **Unit Tests** | Individual functions, models, serializers, validators, components | pytest + pytest-django | Vitest + Testing Library | Active |
| **Integration Tests** | API endpoints, service layer, multi-model interactions | pytest + DRF APIClient | Vitest + mocked services | Partial |
| **E2E Tests** | Full user flows across frontend and backend | Not yet implemented | Not yet implemented | Planned |

### 2.2 Testing Principles

1. **Isolation**: Each test is independent. `setup_method` / `beforeEach` resets state between tests.
2. **Real Database**: Backend tests run against a real MySQL 8.0 instance (via `pytest-django`), not mocks. This catches migration and constraint issues early.
3. **Fast Hashing**: Test settings use `MD5PasswordHasher` instead of production bcrypt/argon2 to keep the test suite fast.
4. **In-Memory Email**: Tests use Django's `locmem.EmailBackend` so email-sending logic is tested without external SMTP.
5. **DOM Simulation**: Frontend tests run in a `jsdom` environment simulating browser behavior.
6. **User-Centric Frontend Tests**: Frontend tests interact with components the way a user would — via labels, roles, and visible text — following Testing Library best practices.

---

## 3. Testing Frameworks & Tools

### 3.1 Backend

| Tool | Version | Purpose |
|------|---------|---------|
| `pytest` | latest | Test runner and assertion framework |
| `pytest-django` | 4.x | Django integration (DB access, settings, fixtures) |
| `factory-boy` | 3.x | Model factories (installed, not yet adopted) |
| `coverage` | 7.x | Code coverage measurement (installed, not yet configured) |
| `unittest.mock` | stdlib | Mocking for unit tests that don't need DB |

**Configuration** (`backend/pytest.ini`):
```ini
[pytest]
addopts = --ds=config.settings.test
python_files = tests/test_*.py
python_classes = Test*
python_functions = test_*
```

**Test settings** (`backend/config/settings/test.py`):
- `DEBUG = False` — mirrors production behavior
- Strips `debug_toolbar` from apps and middleware
- Uses in-memory email backend
- Uses fast password hasher (MD5) for speed

### 3.2 Frontend

| Tool | Version | Purpose |
|------|---------|---------|
| `vitest` | 4.1.1 | Test runner (integrated with Vite) |
| `@testing-library/react` | 16.3.2 | Component rendering and querying |
| `@testing-library/user-event` | 14.6.1 | Realistic user interaction simulation |
| `@testing-library/jest-dom` | 6.9.1 | Custom DOM assertion matchers |
| `jsdom` | 29.0.1 | Browser DOM environment for Node.js |

**Configuration** (in `frontend/vite.config.js`):
```js
test: {
  globals: true,
  environment: "jsdom",
  setupFiles: "./src/test/setup.js",
  css: true,
}
```

**Test setup** (`frontend/src/test/setup.js`):
```js
import "@testing-library/jest-dom";
```

### 3.3 Commands

| Action | Command |
|--------|---------|
| Run backend tests | `cd backend && pytest -v` |
| Run frontend tests (watch) | `cd frontend && npm test` |
| Run frontend tests (single run) | `cd frontend && npm run test:run` |
| Run frontend lint | `cd frontend && npm run lint` |

---

## 4. Test Architecture

### 4.1 Backend Test Organization

```
backend/
├── conftest.py                    # Shared fixtures (user, second_user, story)
├── users/
│   └── tests/
│       ├── test_models.py         # 23 tests
│       ├── test_serializers.py    # 11 tests
│       ├── test_services.py       # 12 tests
│       ├── test_views.py          # 14 tests
│       └── test_permissions.py    #  4 tests
├── stories/
│   └── tests/
│       ├── test_models.py         # 16 tests
│       ├── test_views.py          # placeholder
│       └── test_filters.py        # placeholder
├── interactions/
│   └── tests/
│       ├── test_models.py         # 26 tests
│       ├── test_services.py       # placeholder
│       └── test_views.py          # placeholder
├── gamification/
│   └── tests/
│       ├── test_models.py         # 21 tests
│       ├── test_services.py       # placeholder
│       └── test_views.py          # placeholder
├── media/
│   └── tests/
│       ├── test_models.py         #  9 tests
│       └── test_views.py          # placeholder
├── notifications/
│   └── tests/
│       ├── test_models.py         # 14 tests
│       └── test_views.py          # placeholder
├── reports/
│   └── tests/
│       ├── test_models.py         # 14 tests
│       └── test_views.py          # placeholder
├── tags/
│   └── tests/
│       ├── test_models.py         # 16 tests
│       └── test_views.py          # placeholder
└── common/
    └── tests/
        ├── test_exceptions.py     #  7 tests
        ├── test_validators.py     #  6 tests
        └── test_permissions.py    # 11 tests
```

**Total backend tests: ~205** (across model, serializer, service, view, and utility layers)

### 4.2 Frontend Test Organization

```
frontend/src/
├── test/
│   └── setup.js                   # Global test setup
└── pages/
    └── __tests__/
        ├── LoginPage.test.jsx     # 11 tests
        └── RegisterPage.test.jsx  # 21 tests
```

**Total frontend tests: 32**

### 4.3 Shared Fixtures & Helpers

**Backend global fixtures** (`conftest.py`):

| Fixture | Description |
|---------|-------------|
| `user(db)` | Creates a basic `User` instance |
| `second_user(db)` | Creates a second distinct `User` |
| `story(user)` | Creates a published `Story` linked to `user` |

**Backend per-module helpers** (defined locally in each test file):
- `_make_story()`, `_make_item()`, `make_user()` — convenience factories for test data
- `make_request(role, is_authenticated)`, `make_anon_request()` — mock request builders for permission tests
- `auth_client` — DRF `APIClient` with JWT Bearer token set

**Frontend helpers** (defined in each test file):
- `renderLoginPage()` / `renderRegisterPage()` — wraps component in `BrowserRouter`
- `fillForm()` — fills all registration form fields with valid data
- `vi.mock()` — mocks `authService` and `react-router-dom`

---

## 5. Backend Test Plan

### 5.1 Model Layer Tests

Every Django app has comprehensive model tests covering:

| Test Category | What's Verified |
|---------------|-----------------|
| **Creation** | Objects can be created with required fields |
| **Defaults** | Default values are applied correctly (status, counters, flags) |
| **Constraints** | Unique constraints, required fields, and validation rules |
| **Relationships** | ForeignKey cascading (CASCADE, SET_NULL), OneToOne links |
| **Signals** | Like/Save count increment/decrement via Django signals |
| **Validation** | `clean()` methods, regex validators, password strength rules |
| **Ordering** | Default model ordering (e.g., newest-first) |

**Apps with model tests:** users, stories, interactions, gamification, media, notifications, reports, tags

### 5.2 Serializer Tests (Users App)

| Test Area | Tests |
|-----------|-------|
| `RegisterSerializer` | Email/username/password validation, duplicate detection, write-only fields |
| `LoginSerializer` | Required field validation |

### 5.3 Service Layer Tests (Users App)

| Service | Tests |
|---------|-------|
| `register_user` | User creation, password hashing, verification code generation |
| `login_user` | Token generation, wrong credentials, inactive user, anti-enumeration |
| `logout_user` | Token blacklisting, double-logout prevention, invalid token handling |

### 5.4 API View Tests (Users App)

| Endpoint | Tests |
|----------|-------|
| `POST /register` | Success (201), DB persistence, duplicate email/username (409), weak password (400), mismatched passwords (400), password not in response |
| `POST /login` | Success (200), user info in response, wrong credentials (401), anti-enumeration, password not in response |
| `POST /logout` | Success (205), unauthenticated (401), already-blacklisted token (400) |

### 5.5 Permission Tests

| Module | Permissions Tested |
|--------|-------------------|
| `common` | `IsRegisteredUser`, `IsAdminUser`, `IsGuest`, `IsOwnerOrAdmin` (both `has_permission` and `has_object_permission`) |
| `users` | `CanManageOwnProfile` (owner, admin, non-owner, unauthenticated) |

### 5.6 Utility Tests

| Module | Tests |
|--------|-------|
| `common/test_exceptions.py` | Custom DRF exception handler: field errors, auth errors, permission errors, non-field errors, non-DRF exceptions |
| `common/test_validators.py` | Password strength validator: length, digit, uppercase, lowercase, multiple violations |

---

## 6. Frontend Test Plan

### 6.1 LoginPage Tests (11 tests)

| Category | Test Cases |
|----------|------------|
| **Rendering** | All form fields and buttons render correctly |
| **Validation** | Empty email, empty password, invalid email format |
| **Submission** | Successful login calls API, navigates to home |
| **Loading State** | Submit button disabled and shows loading text during API call |
| **Error Handling** | API error message displayed with `role="alert"` |
| **UI Interactions** | Password visibility toggle works |
| **Navigation** | Registration redirect banner shown when coming from register, link to register page works |

### 6.2 RegisterPage Tests (21 tests)

| Category | Test Cases |
|----------|------------|
| **Rendering** | All form fields and buttons render correctly |
| **Validation** | Empty username, empty email, invalid email, short password, missing uppercase, missing lowercase, missing digit, password mismatch, empty confirm password |
| **Submission** | Successful registration calls API with correct data, navigates to login |
| **Loading State** | Submit button disabled during API call |
| **Error Handling** | Generic API error display, backend field-specific errors (duplicate email, duplicate username) |
| **UI Interactions** | Password visibility toggle, confirm password visibility toggle, errors clear on new input |
| **Navigation** | Link to login page |
| **Accessibility** | Error messages have `role="alert"` |

### 6.3 Frontend Testing Patterns

- **Mocking Strategy**: API service calls are mocked at the module level (`vi.mock`); router hooks are mocked to test navigation without actual routing
- **User Event Simulation**: All interactions use `@testing-library/user-event` for realistic event sequences (type, click, clear)
- **Accessibility**: Tests query elements by role and label text, verify ARIA attributes

---

## 7. CI/CD Integration

### 7.1 Current Pipeline (`.github/workflows/ci.yml`)

```
Trigger: push to main, PR targeting main
┌─────────────────────────────────┐  ┌─────────────────────────────────┐
│  backend-tests                  │  │  frontend-checks                │
│  ─────────────                  │  │  ────────────────                │
│  • Ubuntu latest, Python 3.12   │  │  • Ubuntu latest, Node.js 20    │
│  • MySQL 8.0 service container  │  │  • npm ci                       │
│  • pip install requirements     │  │  • npm run lint                  │
│  • pytest -v                    │  │  • npm run build                 │
│  ✅ Tests executed              │  │  ⚠️  Tests NOT executed          │
└─────────────────────────────────┘  └─────────────────────────────────┘
```

### 7.2 Known CI Gap

The frontend CI job runs `lint` and `build` but **does not run `npm run test:run`**. This means the 32 frontend tests are never executed in the CI pipeline. This is a known gap to be addressed.

---

## 8. Core Use Case Scenarios

This section defines the end-to-end user journeys the MVP must successfully handle. Each scenario describes a realistic user flow, the steps involved, and the current test status of each step.

### 8.1 Scenario 1: Guest Browses Stories on the Map

> **Actor:** Unregistered visitor
> **Goal:** Discover local history stories by exploring a map

| Step | Action | Backend Test | Frontend Test | E2E Test |
|------|--------|:---:|:---:|:---:|
| 1 | Guest opens the application | — | Not Tested | Not Tested |
| 2 | Map view loads with story pins | Story model tested | Not Tested | Not Tested |
| 3 | Guest clicks a pin to see preview popup (title, place, time) | — | Not Tested | Not Tested |
| 4 | Guest opens the full story page | — | Not Tested | Not Tested |
| 5 | Guest reads narrative, sees image, location, time, contributor name | — | Not Tested | Not Tested |
| 6 | Guest views comments section (read-only) | Comment model tested | Not Tested | Not Tested |
| 7 | Guest switches to Feed view and browses story cards | — | Not Tested | Not Tested |
| 8 | Guest uses search bar to find stories by title or location | — | Not Tested | Not Tested |
| 9 | Guest filters stories by time period | — | Not Tested | Not Tested |

**Overall Status:** Model layer tested; no API, frontend, or E2E coverage for this flow.

---

### 8.2 Scenario 2: User Registers, Logs In, and Creates a Story

> **Actor:** New user
> **Goal:** Create an account, log in, and submit a local history story

| Step | Action | Backend Test | Frontend Test | E2E Test |
|------|--------|:---:|:---:|:---:|
| 1 | User opens the registration page | — | Tested (21 tests) | Not Tested |
| 2 | User fills in username, email, password, confirm password | Serializer validated | Tested (field validation) | Not Tested |
| 3 | Registration rejected if duplicate email/username | Tested (409 response) | Tested (backend error display) | Not Tested |
| 4 | Registration rejected if password too weak | Tested (400 response) | Tested (all rules) | Not Tested |
| 5 | Registration succeeds, user redirected to login | Tested (201 response) | Tested (navigation) | Not Tested |
| 6 | User logs in with credentials | Tested (200 + JWT) | Tested (11 tests) | Not Tested |
| 7 | Login rejected if wrong credentials | Tested (401, anti-enum) | Tested (error display) | Not Tested |
| 8 | User sees story submission form | — | Not Tested | Not Tested |
| 9 | User fills in title, narrative, selects map location, adds time info | — | Not Tested | Not Tested |
| 10 | User uploads an image (.jpg/.png, max 2MB) | Media model tested | Not Tested | Not Tested |
| 11 | Story is created and visible on map/feed | Story model tested | Not Tested | Not Tested |

**Overall Status:** Registration and login fully tested (backend + frontend). Story creation only has model-level tests.

---

### 8.3 Scenario 3: User Interacts with Stories (Like, Comment)

> **Actor:** Registered, logged-in user
> **Goal:** Engage with stories through likes and comments

| Step | Action | Backend Test | Frontend Test | E2E Test |
|------|--------|:---:|:---:|:---:|
| 1 | User opens a story page | — | Not Tested | Not Tested |
| 2 | User clicks "Like" on a story | Like model + signal tested | Not Tested | Not Tested |
| 3 | Like count increments on the story | Signal tested (increment) | Not Tested | Not Tested |
| 4 | User unlikes the story | Signal tested (decrement) | Not Tested | Not Tested |
| 5 | User writes and submits a comment | Comment model tested | Not Tested | Not Tested |
| 6 | Comment appears under the story | — | Not Tested | Not Tested |
| 7 | User deletes own comment | Cascade tested | Not Tested | Not Tested |

**Overall Status:** Model and signal layers tested. No API endpoint, frontend, or E2E tests.

---

### 8.4 Scenario 4: User Views and Manages Profile

> **Actor:** Registered user
> **Goal:** View profile with username, contribution count, and submitted stories

| Step | Action | Backend Test | Frontend Test | E2E Test |
|------|--------|:---:|:---:|:---:|
| 1 | User navigates to their profile page | — | Not Tested | Not Tested |
| 2 | Profile displays username and contribution count | User model tested | Not Tested | Not Tested |
| 3 | Profile shows list of submitted stories | — | Not Tested | Not Tested |
| 4 | User clicks a story to navigate to story page | — | Not Tested | Not Tested |
| 5 | Profile privacy settings are respected | UserProfile model + permissions tested | Not Tested | Not Tested |

**Overall Status:** Model and permission layers tested. No API or frontend tests.

---

### 8.5 Scenario 5: User Logs Out

> **Actor:** Logged-in user
> **Goal:** Securely end session

| Step | Action | Backend Test | Frontend Test | E2E Test |
|------|--------|:---:|:---:|:---:|
| 1 | User clicks logout | Tested (205 response, token blacklisted) | Not Tested | Not Tested |
| 2 | User is redirected to login/home | Tested (blacklist verified) | Not Tested | Not Tested |
| 3 | Accessing protected routes fails after logout | Tested (401 for blacklisted token) | Not Tested | Not Tested |

**Overall Status:** Backend fully tested. Frontend logout flow not yet tested.

---

### 8.6 Scenario 6: Search and Filter Stories

> **Actor:** Any user (guest or registered)
> **Goal:** Find specific stories by title, location, or time period

| Step | Action | Backend Test | Frontend Test | E2E Test |
|------|--------|:---:|:---:|:---:|
| 1 | User enters a search term in the search bar | — | Not Tested | Not Tested |
| 2 | Results are filtered by story title match | — | Not Tested | Not Tested |
| 3 | Results are filtered by location name match | — | Not Tested | Not Tested |
| 4 | User applies time period filter (year/decade) | Story time types model tested | Not Tested | Not Tested |
| 5 | User applies location filter | — | Not Tested | Not Tested |
| 6 | Combined filters return correct results | — | Not Tested | Not Tested |

**Overall Status:** Only time type model validation tested. Search/filter endpoints and frontend not yet tested.

---

### 8.7 Use Case Scenario Summary

| Scenario | Backend | Frontend | E2E | Overall |
|----------|:---:|:---:|:---:|---------|
| 1. Guest browses stories on map | Partial (models) | None | None | Low |
| 2. Register, login, create story | High (auth full) | High (auth pages) | None | Medium |
| 3. Like and comment on stories | Partial (models/signals) | None | None | Low |
| 4. View and manage profile | Partial (models/perms) | None | None | Low |
| 5. Logout | Full | None | None | Medium |
| 6. Search and filter stories | Minimal | None | None | Low |

---

## 9. Acceptance Criteria

### 9.1 Per-PR Acceptance Criteria

Every pull request must satisfy these criteria (from PR template):

- [ ] Project builds successfully
- [ ] Code follows the style guidelines of this project
- [ ] Code is commented in hard-to-understand parts
- [ ] Self-review has been performed
- [ ] Tests have been added or updated for the change
- [ ] New and existing unit tests pass locally

### 9.2 Per-Feature Acceptance Criteria

#### Authentication (Users App) — Complete

| Criteria | Status |
|----------|--------|
| User can register with valid email, username, and password | Tested |
| Registration rejects duplicate email/username | Tested |
| Registration enforces password strength (8+ chars, uppercase, lowercase, digit) | Tested |
| Registration rejects mismatched passwords | Tested |
| User can log in with valid credentials | Tested |
| Login returns JWT tokens and user info | Tested |
| Login does not leak user existence (anti-enumeration) | Tested |
| User can log out (token blacklisted) | Tested |
| Double logout returns appropriate error | Tested |
| Login page renders correctly and validates inputs | Tested |
| Register page renders correctly and validates all fields | Tested |
| Password visibility toggles work | Tested |
| Navigation between login and register works | Tested |
| Error messages are accessible (`role="alert"`) | Tested |

#### Stories — Partial

| Criteria | Status |
|----------|--------|
| Story model supports all time types (exact, range, decade, approximate) | Tested |
| Story has correct defaults (draft status, counters at 0) | Tested |
| Deleting a user sets story author to NULL | Tested |
| Story CRUD API endpoints | Not Tested |
| Story filtering and search | Not Tested |

#### Interactions (Comments, Likes, Saves) — Partial

| Criteria | Status |
|----------|--------|
| Like/unlike updates story `like_count` via signals | Tested |
| Save/unsave updates story `save_count` via signals | Tested |
| Unique constraint prevents duplicate likes/saves | Tested |
| Cascade deletes work correctly | Tested |
| Interaction API endpoints | Not Tested |

#### Gamification — Partial

| Criteria | Status |
|----------|--------|
| Badge creation with criteria types | Tested |
| Point transactions with positive/negative amounts | Tested |
| UserBadge uniqueness (one badge per user) | Tested |
| Point values match requirements | Tested |
| Gamification API endpoints and badge awarding logic | Not Tested |

#### Media — Partial

| Criteria | Status |
|----------|--------|
| Media item supports all types (image, video, audio, document) | Tested |
| File size tracking and cascade delete | Tested |
| Media upload/download API | Not Tested |

#### Notifications — Partial

| Criteria | Status |
|----------|--------|
| All notification types supported | Tested |
| Notification preferences per user | Tested |
| Notification API endpoints | Not Tested |

#### Reports — Partial

| Criteria | Status |
|----------|--------|
| Reports on stories and comments | Tested |
| Duplicate report prevention per user | Tested |
| Report API endpoints | Not Tested |

#### Tags — Partial

| Criteria | Status |
|----------|--------|
| Tag format validation (lowercase, hyphens, no spaces) | Tested |
| Story-tag relationship with uniqueness constraint | Tested |
| Tag API endpoints | Not Tested |

---

## 10. Traceability Matrix

This section maps every major feature from the GitHub Project Roadmap to its associated test plan, ensuring full traceability between requirements and tests.

### 10.1 MVP Milestone (Due: April 7, 2026)

| Feature Area | GitHub Issue(s) | Unit Tests | Integration/API Tests | Frontend Tests | Use Case Scenario |
|---|---|:---:|:---:|:---:|---|
| **User Registration** | #117, #122 | `users/test_models.py` (23), `test_serializers.py` (11), `test_services.py` (12) | `users/test_views.py` — POST /register (6 tests) | `RegisterPage.test.jsx` (21 tests) | Scenario 2, Steps 1-5 |
| **User Login** | #114, #117 | `users/test_models.py`, `test_services.py` | `users/test_views.py` — POST /login (5 tests) | `LoginPage.test.jsx` (11 tests) | Scenario 2, Steps 6-7 |
| **User Logout** | #117 | `users/test_services.py` (logout_user) | `users/test_views.py` — POST /logout (3 tests) | Not tested | Scenario 5 |
| **Password Hashing** | #115 | `users/test_models.py` (password hash check), `test_services.py` | — | — | Scenario 2 |
| **JWT Auth & Role Guards** | #119 | `common/test_permissions.py` (11), `users/test_permissions.py` (4) | Authenticated endpoint tests in `users/test_views.py` | — | Scenarios 3, 4, 5 |
| **Initial Database Schema** | #116, #138 | All `test_models.py` files across 9 apps (~155 tests) | — | — | All scenarios |
| **Story Model & Creation** | #129, #138 | `stories/test_models.py` (16 tests) | Placeholder (`stories/test_views.py`) | Not tested | Scenario 2, Steps 8-11 |
| **Story CRUD Endpoints** | #129 | Model layer only | Placeholder | Not tested | Scenarios 1, 2 |
| **Story Feed Endpoint** | #140 | — | Placeholder | Not tested | Scenario 1, Step 7 |
| **Story Search Endpoint** | #141 | — | Placeholder | Not tested | Scenario 6 |
| **Map Data Endpoint** | #130 | Story model tested | Placeholder | Not tested | Scenario 1, Steps 2-3 |
| **Image Upload** | #172 | `media/test_models.py` (9 tests) | Placeholder (`media/test_views.py`) | Not tested | Scenario 2, Step 10 |
| **Like Endpoints** | #171 | `interactions/test_models.py` (like tests, signals) | Placeholder (`interactions/test_views.py`) | Not tested | Scenario 3, Steps 2-4 |
| **Comment Endpoints** | #150 | `interactions/test_models.py` (comment tests) | Placeholder (`interactions/test_views.py`) | Not tested | Scenario 3, Steps 5-7 |
| **User Profile Endpoint** | #173, #155 | `users/test_models.py` (UserProfile tests) | Placeholder | Not tested | Scenario 4 |
| **Frontend App Shell & Nav** | #153 | — | — | Not tested | All scenarios |
| **Frontend Map View** | #156 | — | — | Not tested | Scenario 1 |
| **Frontend Feed View** | #158 | — | — | Not tested | Scenario 1, Step 7 |
| **Frontend Story Detail Page** | #159 | — | — | Not tested | Scenarios 1, 3 |
| **Frontend Story Submission** | #157 | — | — | Not tested | Scenario 2, Steps 8-11 |
| **Frontend Like & Comment** | #160 | — | — | Not tested | Scenario 3 |
| **Frontend Search & Filters** | #161 | — | — | Not tested | Scenario 6 |
| **Frontend Profile Page** | #155 | — | — | Not tested | Scenario 4 |
| **Frontend Auth Context & Routing** | #152 | — | — | Not tested | Scenarios 2, 5 |
| **Frontend Shared UI States** | #151 | — | — | Not tested | All scenarios |
| **CI Pipeline** | #118 | Backend tests in CI | pytest -v in CI | Lint + build only (no test run) | — |
| **Docker (Backend)** | #131 | — | — | — | — |
| **Docker (Frontend)** | #133 | — | — | — | — |
| **CORS Configuration** | #147 | — | — | — | — |
| **User Account Deletion** | #176 | — | Placeholder | Not tested | — |

### 10.2 Final Release Milestone (Due: May 14, 2026)

| Feature Area | GitHub Issue(s) | Unit Tests | Integration/API Tests | Frontend Tests | Use Case Scenario |
|---|---|:---:|:---:|:---:|---|
| **Email Verification** | #179 | `users/test_models.py` (EmailVerificationCode tests) | Not tested | Not tested | — |
| **Password Reset** | #180 | — | Not tested | Not tested | — |
| **Account Deletion + Anonymization** | #181 | — | Not tested | Not tested | — |
| **Story Bookmark/Save** | #185 | `interactions/test_models.py` (SavedStory tests, signals) | Placeholder | Not tested | — |
| **Tags** | — | `tags/test_models.py` (16 tests) | Placeholder (`tags/test_views.py`) | Not tested | — |
| **Timeline View** | #183 | Story time types model tested | Not tested | Not tested | — |
| **Reporting & Moderation** | — | `reports/test_models.py` (14 tests) | Placeholder (`reports/test_views.py`) | Not tested | — |
| **Notifications** | #184 | `notifications/test_models.py` (14 tests) | Placeholder (`notifications/test_views.py`) | Not tested | — |
| **Audio/Video Upload** | #182 | `media/test_models.py` (all types tested) | Placeholder | Not tested | — |
| **Gamification (Points & Badges)** | #178, #186 | `gamification/test_models.py` (21 tests) | Placeholder (`gamification/test_views.py`) | Not tested | — |
| **Advanced Search (Narrative Text)** | — | — | Not tested | Not tested | — |
| **Feed Sort by Popularity** | — | — | Not tested | Not tested | — |

### 10.3 Mobile App Features

| Feature Area | GitHub Issue(s) | Tests | Status |
|---|---|---|---|
| **Mobile App Skeleton** | #112 | — | Not tested |
| **Mobile Login Page** | #120 | — | Not tested |
| **Mobile Registration Page** | #174 | — | Not tested |
| **Mobile Auth Context & Routing** | #165 | — | Not tested |
| **Mobile Map View** | #167 | — | Not tested |
| **Mobile Feed View** | #164 | — | Not tested |
| **Mobile Story Detail** | #162 | — | Not tested |
| **Mobile Story Submission** | #169 | — | Not tested |
| **Mobile Like & Comment** | #175 | — | Not tested |
| **Mobile Search & Filters** | #177 | — | Not tested |
| **Mobile Profile Page** | #168 | — | Not tested |
| **Mobile UI State Components** | #163 | — | Not tested |
| **Mobile App Layout Shell** | #166 | — | Not tested |

### 10.4 Traceability Summary

| Milestone | Total Features | With Unit Tests | With API Tests | With Frontend Tests | With E2E Tests |
|-----------|:-:|:-:|:-:|:-:|:-:|
| **MVP** | 28 | 12 (43%) | 3 (11%) | 2 (7%) | 0 (0%) |
| **Final Release** | 12 | 7 (58%) | 0 (0%) | 0 (0%) | 0 (0%) |
| **Mobile** | 13 | 0 (0%) | 0 (0%) | 0 (0%) | 0 (0%) |
| **Total** | 53 | 19 (36%) | 3 (6%) | 2 (4%) | 0 (0%) |

> **Note:** Many features have placeholder test files created (view tests for all backend apps), indicating the team has planned for test coverage but implementation is pending alongside the feature development.

---

## 11. Current Coverage Report

### 11.1 Test Count Summary

| Layer | Tests | Status |
|-------|-------|--------|
| Backend — Model tests | ~155 | Active |
| Backend — Serializer tests | 11 | Active |
| Backend — Service tests | 12 | Active |
| Backend — View/API tests | 14 | Active |
| Backend — Permission tests | 15 | Active |
| Backend — Utility tests | 13 | Active |
| Frontend — Page tests | 32 | Active |
| **Total** | **~252** | |

### 11.2 Coverage by Layer

| Layer | Apps Covered | Apps Missing |
|-------|-------------|--------------|
| **Models** | All 9 apps | — |
| **Serializers** | users | stories, interactions, gamification, media, notifications, reports, tags |
| **Services** | users | interactions, gamification |
| **Views/API** | users | stories, interactions, gamification, media, notifications, reports, tags |
| **Frontend Pages** | Login, Register | (future pages) |
| **Frontend Components** | — | Button, Input, Label, Card |
| **Frontend Services** | — | authService (tested indirectly via mocks) |

### 11.3 Code Coverage Tooling

| Tool | Installed | Configured | Running in CI |
|------|-----------|------------|---------------|
| `coverage` (Python) | Yes (7.x) | No | No |
| `@vitest/coverage-v8` (JS) | No | No | No |

