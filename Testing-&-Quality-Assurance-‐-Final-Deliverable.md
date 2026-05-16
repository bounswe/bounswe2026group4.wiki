# Testing & Quality Assurance — Final Deliverable

This page reports the validation status of the Final Milestone release of **Local History Story Map**. It covers verbose test reports across all three layers, the new tests added since the previous milestone, and an impact analysis of what those tests bought us.

---

## 1. Test Execution Summary (Verbose Reports)

The test suite is partitioned into three independent layers, each with its own runner, executed end-to-end on every push to `main` by the **[Generate Test Reports](https://github.com/bounswe/bounswe2026group4/actions/workflows/test-reports.yml)** GitHub Action.

| Layer | Runner | Result | Total | Duration |
|---|---|---|---|---|
| 🐍 Backend API | pytest + Django | ✅ All passed | **1,689** | ~110 s |
| ⚛️ Web Application | Vitest + React Testing Library | ✅ All passed | **1,141** | ~87 s |
| 📱 Mobile Application | Jest + React Native Testing Library | ✅ All passed | **416** | ~58 s |
| **Combined** | | ✅ **All passed** | **3,246** | ~4 min 15 s |

### Verbose reports (human-readable HTML)

These are the canonical artifacts. Each page contains the full per-test breakdown with status, duration and a per-suite progress bar.

- **Backend** — [📄 HTML](https://htmlpreview.github.io/?https://raw.githubusercontent.com/wiki/bounswe/bounswe2026group4/Backend-Generated-Unit-Test-Reports.html) · [Wiki page](https://github.com/bounswe/bounswe2026group4/wiki/Backend-Generated-Unit-Test-Reports)
- **Frontend** — [📄 HTML](https://htmlpreview.github.io/?https://raw.githubusercontent.com/wiki/bounswe/bounswe2026group4/Frontend-Generated-Unit-Test-Reports.html) · [Wiki page](https://github.com/bounswe/bounswe2026group4/wiki/Frontend-Generated-Unit-Test-Reports)
- **Mobile** — [📄 HTML](https://htmlpreview.github.io/?https://raw.githubusercontent.com/wiki/bounswe/bounswe2026group4/Mobile-Generated-Unit-Test-Reports.html) · [Wiki page](https://github.com/bounswe/bounswe2026group4/wiki/Mobile-Generated-Unit-Test-Reports)
- **Index of all three** — [Generated Unit Test Reports](https://github.com/bounswe/bounswe2026group4/wiki/Generated-Unit-Test-Reports)

### Machine-readable exports (JUnit XML)

JUnit XML snapshots of the final-milestone commit are committed to the repository under [`reports/`](https://github.com/bounswe/bounswe2026group4/tree/main/reports):

- [`reports/backend-junit.xml`](https://github.com/bounswe/bounswe2026group4/blob/main/reports/backend-junit.xml) — `pytest --junitxml` (1,689 testcases)
- [`reports/frontend-junit.xml`](https://github.com/bounswe/bounswe2026group4/blob/main/reports/frontend-junit.xml) — `vitest run --reporter=junit`
- [`reports/mobile-junit.xml`](https://github.com/bounswe/bounswe2026group4/blob/main/reports/mobile-junit.xml) — `jest --reporters=jest-junit`

These are also regenerated on every push to `main` by the [Generate Test Reports](https://github.com/bounswe/bounswe2026group4/actions/workflows/test-reports.yml) workflow and uploaded as a `junit-reports` artifact attached to each run, so the latest XMLs are always one click away from the CI run page.

In CI all three suites additionally emit structured JSON (`pytest-json-report`, `vitest --reporter=json`, `jest --json`); that JSON is what feeds [`generate_test_report.py`](https://github.com/bounswe/bounswe2026group4/blob/main/.github/scripts/generate_test_report.py) to render the HTML wiki pages linked above.

### How the pipeline works

The [`test-reports.yml`](https://github.com/bounswe/bounswe2026group4/blob/main/.github/workflows/test-reports.yml) workflow spins up a MySQL 8 service container, runs all three test suites with structured reporters (`pytest-json-report`, `vitest --reporter=json`, `jest --json`), then invokes [`generate_test_report.py`](https://github.com/bounswe/bounswe2026group4/blob/main/.github/scripts/generate_test_report.py) to render the per-suite HTML pages plus a combined Markdown index and push them straight into this wiki. This means the HTML reports linked above are never hand-edited — they are a live mirror of the latest `main` test run.

### Verification

The reports cover **all** tests, including every regression added in earlier milestones (we did not remove or skip any). Both the dedicated **Generate Test Reports** workflow and the gating **[CI](https://github.com/bounswe/bounswe2026group4/actions/workflows/ci.yml)** workflow are green on the final-milestone commit.

---

## 2. New Test Evidence

The previous milestone (*MVP Milestone*, 2026-04-07) closed with auth, the map and the basic story flow under test. Since then we added the entire Week-1–5 final-milestone feature set, with three new categories of test coverage.

### 2.1 Integration tests (new API and service interactions)

Backend integration tests live next to their app under `backend/apps/<app>/tests/test_views.py` and `test_services.py`. New highlights:

| Feature | Files |
|---|---|
| Story timeline endpoint (with tag & proximity filters) | [`apps/stories/tests/test_views.py`](https://github.com/bounswe/bounswe2026group4/blob/main/backend/apps/stories/tests/test_views.py) — `TestStoryTimelineView*` classes |
| Negative-year (BC) temporal coverage helper | [`apps/stories/tests/test_temporal.py`](https://github.com/bounswe/bounswe2026group4/blob/main/backend/apps/stories/tests/test_temporal.py) |
| Tags app (CRUD + filtering) | [`apps/tags/tests/`](https://github.com/bounswe/bounswe2026group4/tree/main/backend/apps/tags/tests) |
| Reports / moderation | [`apps/reports/tests/test_views.py`](https://github.com/bounswe/bounswe2026group4/blob/main/backend/apps/reports/tests/test_views.py), [`test_services.py`](https://github.com/bounswe/bounswe2026group4/blob/main/backend/apps/reports/tests/test_services.py), [`test_serializers.py`](https://github.com/bounswe/bounswe2026group4/blob/main/backend/apps/reports/tests/test_serializers.py) |
| Notifications | [`apps/notifications/tests/`](https://github.com/bounswe/bounswe2026group4/tree/main/backend/apps/notifications/tests) |
| Gamification (points, badges) | [`apps/gamification/tests/`](https://github.com/bounswe/bounswe2026group4/tree/main/backend/apps/gamification/tests) |
| Geocoding proxy (Nominatim) | [`apps/geocoding/tests/test_services.py`](https://github.com/bounswe/bounswe2026group4/blob/main/backend/apps/geocoding/tests/test_services.py), [`test_views.py`](https://github.com/bounswe/bounswe2026group4/blob/main/backend/apps/geocoding/tests/test_views.py) |
| Email backend (Resend) + startup config warnings | [`common/tests/test_email_backend.py`](https://github.com/bounswe/bounswe2026group4/blob/main/backend/common/tests/test_email_backend.py), [`apps/users/tests/test_startup_warnings.py`](https://github.com/bounswe/bounswe2026group4/blob/main/backend/apps/users/tests/test_startup_warnings.py) |
| Password reset & email-verified registration flow | [`apps/users/tests/test_views.py`](https://github.com/bounswe/bounswe2026group4/blob/main/backend/apps/users/tests/test_views.py) |
| Geo helpers (haversine, bounding box) | [`common/tests/test_geo.py`](https://github.com/bounswe/bounswe2026group4/blob/main/backend/common/tests/test_geo.py) |

### 2.2 End-to-end (E2E) tests for final user workflows

The web app gained a full **Playwright** E2E layer covering the most critical guest and registered-user journeys:

| Scenario | File |
|---|---|
| Register, log in, log out | [`frontend/e2e/auth.spec.js`](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/e2e/auth.spec.js) |
| Browse and filter the map (bbox + filter panel) | [`frontend/e2e/map-filters.spec.js`](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/e2e/map-filters.spec.js) |
| Proximity + tag filtering on timeline | [`frontend/e2e/proximity-tags.spec.js`](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/e2e/proximity-tags.spec.js) |
| Submit a story (with location pin + image) | [`frontend/e2e/story-submission.spec.js`](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/e2e/story-submission.spec.js) |
| BC / negative-year date rendering across views | [`frontend/e2e/bc-dates.spec.js`](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/e2e/bc-dates.spec.js) |
| Mocks & fixtures used by all specs | [`frontend/e2e/utils/mocks.js`](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/e2e/utils/mocks.js) |
| Playwright config (browsers, baseURL, retries) | [`frontend/playwright.config.js`](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/playwright.config.js) |

### 2.3 UI/UX tests for mobile and web interfaces

**Web (Vitest + React Testing Library)** — new component, page, and hook tests added in this milestone include:

- Admin panel — [`AdminRoute`](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/src/components/__tests__/AdminRoute.test.jsx), [`AdminReportsPage`](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/src/pages/__tests__/AdminReportsPage.test.jsx), [`AdminStoriesPage`](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/src/pages/__tests__/AdminStoriesPage.test.jsx), [`AdminTagsPage`](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/src/pages/__tests__/AdminTagsPage.test.jsx), [`AdminUsersPage`](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/src/pages/__tests__/AdminUsersPage.test.jsx)
- Profile — [`BadgeGrid`](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/src/components/Profile/__tests__/BadgeGrid.test.jsx), [`DeleteAccountDialog`](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/src/components/Profile/__tests__/DeleteAccountDialog.test.jsx), [`PublishedStoriesTab`](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/src/components/Profile/__tests__/PublishedStoriesTab.test.jsx)
- Search & filters — [`FilterPanel`](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/src/components/SearchFilter/__tests__/FilterPanel.test.jsx), [`ActiveFilters`](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/src/components/SearchFilter/__tests__/ActiveFilters.test.jsx)
- Map — [`MapView`](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/src/components/MapView/__tests__/MapView.test.jsx), [`StoryPopup`](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/src/components/MapView/__tests__/StoryPopup.test.jsx)
- Reporting — [`ReportModal`](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/src/components/Report/__tests__/ReportModal.test.jsx)
- Date utilities — [`edtf.test.js`](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/src/utils/__tests__/edtf.test.js), [`year.test.js`](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/src/utils/__tests__/year.test.js)
- Services — [`adminService`](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/src/services/__tests__/adminService.test.js), [`reportService`](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/src/services/__tests__/reportService.test.js), [`timelineService`](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/src/services/__tests__/timelineService.test.js), [`deviceLocationService`](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/src/services/__tests__/deviceLocationService.test.js)

**Mobile (Jest + React Native Testing Library)** — new screen and navigator tests include:

- Auth — [`ForgotPasswordScreen`](https://github.com/bounswe/bounswe2026group4/blob/main/mobile/src/features/auth/presentation/screens/__tests__/ForgotPasswordScreen.test.tsx), [`ResetPasswordScreen`](https://github.com/bounswe/bounswe2026group4/blob/main/mobile/src/features/auth/presentation/screens/__tests__/ResetPasswordScreen.test.tsx), [`AuthFormCard`](https://github.com/bounswe/bounswe2026group4/blob/main/mobile/src/features/auth/presentation/components/__tests__/AuthFormCard.test.tsx)
- Moderation — [`ModerationScreen`](https://github.com/bounswe/bounswe2026group4/blob/main/mobile/src/features/moderation/presentation/screens/__tests__/ModerationScreen.test.tsx), [`adminService`](https://github.com/bounswe/bounswe2026group4/blob/main/mobile/src/features/moderation/application/services/__tests__/adminService.test.ts)
- Profile — [`ProfileScreen`](https://github.com/bounswe/bounswe2026group4/blob/main/mobile/src/features/profile/presentation/screens/__tests__/ProfileScreen.test.tsx), [`userService`](https://github.com/bounswe/bounswe2026group4/blob/main/mobile/src/features/profile/application/services/__tests__/userService.test.ts)
- Reports — [`reportService`](https://github.com/bounswe/bounswe2026group4/blob/main/mobile/src/features/reports/application/services/__tests__/reportService.test.ts)
- Map & timeline — [`MapScreen`](https://github.com/bounswe/bounswe2026group4/blob/main/mobile/src/features/map/presentation/screens/__tests__/MapScreen.test.tsx), [`TimelineScreen`](https://github.com/bounswe/bounswe2026group4/blob/main/mobile/src/features/timeline/presentation/screens/__tests__/TimelineScreen.test.tsx), [`timelineRemoteSource`](https://github.com/bounswe/bounswe2026group4/blob/main/mobile/src/features/timeline/data/sources/__tests__/timelineRemoteSource.test.ts)
- Navigation flows (deep linking, auth gating, tab persistence) — [`RootNavigator`](https://github.com/bounswe/bounswe2026group4/blob/main/mobile/src/app/navigation/__tests__/RootNavigator.test.tsx), [`linking`](https://github.com/bounswe/bounswe2026group4/blob/main/mobile/src/app/navigation/__tests__/linking.test.ts)

---

## 3. Impact Analysis

### 3.1 Coverage

The new tests close coverage on every critical Final-Milestone feature:

- **Tags, advanced search and timeline filtering** — `?tags=`, `?latitude=&longitude=&radius_km=`, year-range, and combined-filter paths all exercised end-to-end on both `/stories/feed/` and `/stories/timeline/`, in unit tests, integration tests and Playwright specs.
- **Email-dependent auth** — registration with verification code, password-reset link, and Resend SMTP backend each have explicit happy-path and error-path tests; startup misconfiguration is caught by `test_startup_warnings.py`.
- **Gamification** — points awards/deductions and badge unlocks are covered at model, service and serializer layers.
- **Moderation** — admin endpoints for reviewing reports, removing content and banning users have integration tests; the corresponding admin UI is covered on both web and mobile.
- **Mobile parity** — every screen the user actually interacts with (Feed, Map, Timeline, Story, Profile, Submission, Moderation, Auth screens) has a Testing Library suite.

### 3.2 Bug Detection

The following are real bugs caught (or locked in after fix) by the new tests in this milestone:

1. **[#602 — `/stories/timeline/` rejected `tags` and `proximity` filters](https://github.com/bounswe/bounswe2026group4/issues/602)** *(Backend, P1)*
   The `TimelineQuerySerializer` was missing `tags`, `latitude`, `longitude` and `radius_km` fields, so any filtered timeline request silently fell back to the feed serializer (`StoryFeedSerializer`) — which lacks `photo_url`. Cards rendered without images whenever a tag or proximity filter was active. The fix is locked in by [`TestStoryTimelineViewTagFilter`](https://github.com/bounswe/bounswe2026group4/blob/main/backend/apps/stories/tests/test_views.py) and [`TestStoryTimelineViewGeoFilter`](https://github.com/bounswe/bounswe2026group4/blob/main/backend/apps/stories/tests/test_views.py), plus the Playwright spec [`proximity-tags.spec.js`](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/e2e/proximity-tags.spec.js) at the integration level.

2. **[#617 — Timeline 500s on BC year boundaries for exact-date stories](https://github.com/bounswe/bounswe2026group4/issues/617)** *(Backend, P2)*
   `date_value__year__gte` translates to MySQL's `YEAR()` function, which does not accept negative year comparisons — so any timeline request with `year_from < 0` or `year_to < 0` returned a 500 on `TIME_DATE` stories. The negative-year branches of [`test_temporal.py`](https://github.com/bounswe/bounswe2026group4/blob/main/backend/apps/stories/tests/test_temporal.py) (`test_negative_exact_year`, `test_negative_approximate_year`, `test_negative_decade`) plus the Playwright [`bc-dates.spec.js`](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/e2e/bc-dates.spec.js) prevent regression.

3. **[#553 — Saving a feed item incorrectly activated the like heart](https://github.com/bounswe/bounswe2026group4/issues/553)** *(Mobile, P2)*
   A shared state update in the mobile `FeedCard` was toggling the like heart whenever the bookmark button was tapped. The regression test [`FeedCard.test.tsx`](https://github.com/bounswe/bounswe2026group4/blob/main/mobile/src/features/feed/presentation/components/__tests__/FeedCard.test.tsx) — *"renders the filled like indicator only when the story is liked"* — independently asserts the two icon states, so re-introducing the coupling now fails CI.

### 3.3 Readiness

Three independent signals make us confident in shipping `v1.0.0`:

1. **Breadth** — 3,246 tests cover every layer (HTTP contract, service, model, component, screen, navigation, user flow). No subsystem ships without tests.
2. **Depth on the riskiest paths** — the features that broke late in the milestone (timeline filters, BC dates, save/like coupling, email config) are all backed by *regression tests written from the failing bug*, not just happy-path coverage.
3. **Gating** — the [CI workflow](https://github.com/bounswe/bounswe2026group4/blob/main/.github/workflows/ci.yml) runs the backend pytest suite, the frontend lint + Vitest run + production build, and gates every merge into `main`. The dedicated Generate Test Reports workflow runs after each merge and publishes a fresh, verbose report straight to this wiki — so the status above is never more than one commit out of date.

Combined, this gives us a reproducible, observable green pipeline on the final-milestone commit. The release is ready.
