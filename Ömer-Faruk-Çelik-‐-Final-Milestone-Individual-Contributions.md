# Ömer Faruk Çelik — Final Milestone Frontend Contributions

## Overview

Ömer Faruk Çelik served as a Frontend Developer and was the **primary architect of the frontend codebase** from day one. He bootstrapped the entire React + Vite + shadcn/ui project, established the routing and authentication infrastructure, and delivered the two most complex UI subsystems — the **interactive map** and the **timeline view** — in addition to a large number of supporting features across the final milestone.

---

## Key Responsibilities

As the lead frontend developer, Ömer Faruk was responsible for the initial project scaffolding and architectural decisions, the auth layer (login, registration email verification, forgot/reset password, token refresh, session persistence), the interactive Leaflet map (pins, clustering, geocoding, bbox zoom, proximity filter, nearby-timeline pivot), the timeline page (core view, time-window filter, mobile filter parity, keyboard navigation), gamification display (points, badges), notifications (panel, bell badge, preferences), account management (deletion with confirmation), BC/negative-year date support across the full stack of UI, end-to-end testing infrastructure (Playwright), and cross-cutting bug fixes and layout regression repairs.

---

## Main Contributions

### Feature Implementation

- **Frontend scaffolding** — bootstrapped the React + Vite + shadcn/ui project, configured path aliases, ESLint, and Prettier; established the folder structure adopted by the entire team
- **Auth layer** — auth context + protected routes, session persistence across refreshes, automatic JWT token-refresh interceptor, login page, email verification (6-digit code), forgot-password / reset-password flow
- **Interactive map view** — Leaflet integration with GeoJSON consumption, story-pin popups, auto-zoom to bbox, Nominatim geocoding, location autocomplete on story submission, pin clustering, proximity-filter radius UI, and a "View Timeline" shortcut in each popup that navigates to a snake-timeline scoped to the pin's coordinates
- **Timeline page** — full time-window filter (year-range slider + location scope), mobile-parity filter panel matching the feed/map UX, radiogroup keyboard navigation, bidirectional URL persistence of filters; also fixed a redundant Back button regression after a UX refactor
- **Notifications** — bell icon with unread-count badge, slide-in notification panel, preferences page for enabling/disabling notification categories
- **Gamification display** — points total and earned-badges section on the user profile, wired to the backend gamification endpoints
- **Story submission enhancements** — map pin picker with location search autocomplete; BC/negative-year date support across the submit form, year-range filter, and story display (renders `-300` as `300 BC`)
- **User profile** — profile page with submitted stories list, follow/unfollow button with optimistic UI updates
- **Account deletion** — confirmation dialog with anonymization notice and proper error handling
- **Schema.org JSON-LD** — structured data on story-detail and public-profile pages for SEO/search-engine discoverability

### Quality Assurance

Wrote Vitest unit/integration suites for every feature PR and introduced Playwright as the E2E testing framework (5 spec files covering auth, story submission, map filters, proximity/tag filters, and BC-date flows). Also performed consistent manual end-to-end testing and filed detailed issue reports covering layout regressions, missing states, and edge cases.

---

## Pull Requests Created

**Authentication & Account Management (4 PRs)**
- [#518](https://github.com/bounswe/bounswe2026group4/pull/518) — Forgot-password and reset-password flow
- [#520](https://github.com/bounswe/bounswe2026group4/pull/520) — Email verification screen with 6-digit code
- [#583](https://github.com/bounswe/bounswe2026group4/pull/583) — Account deletion with confirmation dialog
- [#344](https://github.com/bounswe/bounswe2026group4/pull/344) — Automatic JWT token-refresh interceptor

**Map Features (6 PRs)**
- [#249](https://github.com/bounswe/bounswe2026group4/pull/249) — Interactive map view with story pins and preview popups
- [#413](https://github.com/bounswe/bounswe2026group4/pull/413) — Consume GeoJSON via `L.geoJSON` in the map view
- [#573](https://github.com/bounswe/bounswe2026group4/pull/573) — Map auto-zoom and pin clustering
- [#575](https://github.com/bounswe/bounswe2026group4/pull/575) — Fit map to geocoded bbox with priority over markers
- [#579](https://github.com/bounswe/bounswe2026group4/pull/579) — Location search and autocomplete on story submission map
- [#599](https://github.com/bounswe/bounswe2026group4/pull/599) — "View Timeline" in map pin popup → nearby-timeline snake view

**Timeline (3 PRs)**
- [#538](https://github.com/bounswe/bounswe2026group4/pull/538) — Timeline view page with time-window filter
- [#591](https://github.com/bounswe/bounswe2026group4/pull/591) — Timeline page mobile-parity filters and radiogroup keyboard nav
- [#636](https://github.com/bounswe/bounswe2026group4/pull/636) — Remove redundant Back button from Timeline

**User Profile & Social (3 PRs)**
- [#248](https://github.com/bounswe/bounswe2026group4/pull/248) — User profile page with submitted stories
- [#414](https://github.com/bounswe/bounswe2026group4/pull/414) — Follow/unfollow UI on user profile
- [#572](https://github.com/bounswe/bounswe2026group4/pull/572) — Points total and earned badges on profile

**Story Features (2 PRs)**
- [#250](https://github.com/bounswe/bounswe2026group4/pull/250) — Story submission form with map pin picker and image upload
- [#611](https://github.com/bounswe/bounswe2026group4/pull/611) — BC/negative-year dates across submit form, filter, and display

**Notifications (1 PR)**
- [#545](https://github.com/bounswe/bounswe2026group4/pull/545) — Notification panel, bell badge, and preferences page

**App Infrastructure (4 PRs)**
- [#128](https://github.com/bounswe/bounswe2026group4/pull/128) — Initial frontend folder structure with React + Vite + shadcn/ui
- [#235](https://github.com/bounswe/bounswe2026group4/pull/235) — Auth context, protected routes, and logout
- [#239](https://github.com/bounswe/bounswe2026group4/pull/239) — App layout shell with responsive navigation
- [#290](https://github.com/bounswe/bounswe2026group4/pull/290) — Persist auth session across page refresh

**Story Management (2 PRs)**
- [#332](https://github.com/bounswe/bounswe2026group4/pull/332) — Story deletion flow on frontend
- [#386](https://github.com/bounswe/bounswe2026group4/pull/386) — Schema.org JSON-LD on story-detail and profile pages

**Testing (1 PR)**
- [#635](https://github.com/bounswe/bounswe2026group4/pull/635) — Playwright E2E test setup and core user-flow coverage (5 spec files, CI integration)

**Bug Fixes / UX (2 PRs)**
- [#651](https://github.com/bounswe/bounswe2026group4/pull/651) — UI overflow and layout regression in profile action row and feed sort toggle
- [#142](https://github.com/bounswe/bounswe2026group4/pull/142) — Login page implementation

---

## Code Review Participation

Reviewed **29 pull requests** from teammates, covering the story-detail page, search and filter UX, profile editing, tag system, audio/video support, bookmark feature, geographic search, profile anonymization, EDTF temporal resolution, reporting, proximity filtering, admin panel, timeline UX, and map pin UX improvements.

Reviewed PRs include:
[#262](https://github.com/bounswe/bounswe2026group4/pull/262),
[#275](https://github.com/bounswe/bounswe2026group4/pull/275),
[#291](https://github.com/bounswe/bounswe2026group4/pull/291),
[#296](https://github.com/bounswe/bounswe2026group4/pull/296),
[#314](https://github.com/bounswe/bounswe2026group4/pull/314),
[#339](https://github.com/bounswe/bounswe2026group4/pull/339),
[#346](https://github.com/bounswe/bounswe2026group4/pull/346),
[#363](https://github.com/bounswe/bounswe2026group4/pull/363),
[#407](https://github.com/bounswe/bounswe2026group4/pull/407),
[#408](https://github.com/bounswe/bounswe2026group4/pull/408),
[#424](https://github.com/bounswe/bounswe2026group4/pull/424),
[#450](https://github.com/bounswe/bounswe2026group4/pull/450),
[#469](https://github.com/bounswe/bounswe2026group4/pull/469),
[#471](https://github.com/bounswe/bounswe2026group4/pull/471),
[#507](https://github.com/bounswe/bounswe2026group4/pull/507),
[#511](https://github.com/bounswe/bounswe2026group4/pull/511),
[#526](https://github.com/bounswe/bounswe2026group4/pull/526),
[#531](https://github.com/bounswe/bounswe2026group4/pull/531),
[#536](https://github.com/bounswe/bounswe2026group4/pull/536),
[#560](https://github.com/bounswe/bounswe2026group4/pull/560),
[#571](https://github.com/bounswe/bounswe2026group4/pull/571),
[#577](https://github.com/bounswe/bounswe2026group4/pull/577),
[#596](https://github.com/bounswe/bounswe2026group4/pull/596),
[#600](https://github.com/bounswe/bounswe2026group4/pull/600),
[#613](https://github.com/bounswe/bounswe2026group4/pull/613),
[#616](https://github.com/bounswe/bounswe2026group4/pull/616),
[#634](https://github.com/bounswe/bounswe2026group4/pull/634),
[#638](https://github.com/bounswe/bounswe2026group4/pull/638),
[#655](https://github.com/bounswe/bounswe2026group4/pull/655)

---

## Testing Efforts

### Automated Testing

**Vitest (unit / integration):** Vitest suites accompany every feature PR, covering:
- Auth flows — login, session persistence, token-refresh interceptor, email verification, forgot/reset password
- Map functionality — GeoJSON rendering, geocoding integration, clustering, bbox zoom, location autocomplete
- Timeline — filter logic, URL persistence, keyboard navigation
- Notification panel — unread count, preference toggles
- Gamification display — points parsing, badge rendering
- Story features — BC/negative-year formatting and round-trip through submit form and display
- Account deletion — confirmation dialog flow and error handling

**Playwright E2E** ([PR #635](https://github.com/bounswe/bounswe2026group4/pull/635)):
Introduced Playwright as the project's E2E testing framework, integrated into CI with a dedicated `frontend-e2e` job. Five spec files cover critical user journeys:
- `auth.spec.js` — registration, login (token persisted to `localStorage`), logout
- `story-submission.spec.js` — map pin pick, form fill, `POST /stories/` request
- `map-filters.spec.js` — year-range filter sends correct `year_from`/`year_to` query params
- `proximity-tags.spec.js` — tag filter and proximity radio produce correct query params
- `bc-dates.spec.js` — negative-year submission and `300 BC` display in map popup

All backend calls are mocked via `page.route`, making the suite self-contained with no live Django server required.

### Manual Testing

Performed consistent manual testing throughout the milestone including:
- End-to-end user flows (auth, story submission, map interactions, timeline navigation)
- BC date edge cases across submit, filter, and display surfaces
- Notification delivery and preference-toggle behavior
- Mobile viewport testing for timeline filter parity and overflow/clipping regressions
- Cross-browser verification for the map (Leaflet + clustering) and form interactions

---

## AI Tool Usage

**Claude (Anthropic):** Primary coding assistant throughout the project — used for component scaffolding, hooks, service layer, Vitest test generation, and Playwright spec authoring. All AI-generated output was reviewed against the backend API contracts, existing codebase patterns, and acceptance criteria before committing.

### Representative Prompt Log

A sample of prompts from Claude Code sessions, illustrating the range of tasks it was used for:

**1. GeoJSON Map Integration — 2026-04-19** *(Feature Implementation)*
> "Issue #376 is about consuming the backend's GeoJSON endpoint in the map view instead of fetching stories one by one and placing markers manually. The backend returns proper GeoJSON so we should switch to Leaflet's `L.geoJSON()` to handle rendering more cleanly and efficiently. Can you look at the issue, check how our map currently works, implement it the right way using `L.geoJSON`, add tests for the new behaviour, and open a PR to main using the PR template?"

**2. BC/Negative-Year Date Support — 2026-05-09** *(Feature Implementation)*
> "Issue #610 is about supporting BC/negative year dates across the frontend. When a story has a year like -300, our app currently doesn't handle it — it either breaks or shows the wrong value. We need to fix this in three places: the submit form (so users can actually enter BC years), the year-range filter, and the display layer (so -300 renders as '300 BC'). Can you look at the issue, implement it across all three surfaces, make sure the edge cases are covered in tests, and push to a new branch with prefix 'feat/frontend-'?"

**3. Playwright E2E Test Setup — 2026-05-10** *(Testing Infrastructure)*
> "Our course deliverables require integration and end-to-end test code, and I don't think Vitest with jsdom is enough — it can't really exercise Leaflet map clicks, React Router navigation, or real form submissions. I want to add Playwright for this. Can you set up Playwright in the frontend, write E2E specs for the most critical user flows (auth, story submission, map year filter, proximity/tag filter, BC dates), integrate it into CI, open a tracking issue, and create a PR? The suite should run self-contained without needing a live backend — mock the API calls with `page.route`."

**4. UI Overflow Layout Regression Fix — 2026-05-12** *(Bug Fix)*
> "Issue #650 reports that on tablet and mobile viewports the profile action buttons and the feed sort toggle are getting clipped — they overflow outside their containers instead of wrapping. Can you look at the issue, identify exactly which breakpoints cause the problem, and fix both spots properly with Tailwind so buttons wrap gracefully at all screen sizes from 320px to 1440px? Then open a PR, assign sezindogan as reviewer, and fill in all the PR template fields properly."

**5. Admin Panel Code Review — 2026-05-09** *(Code Review)*
> "Can you do a thorough review of PR #600 which is the admin moderation panel by sezindogan? I want a real deep review — check the component structure, how it fetches and handles data, loading and error states, whether a non-admin user could access any of these routes, and any UX issues. Label every finding as critical/high/medium/low/none so it's clear what is blocking and what is optional. Also comment on performance if you spot anything. Post the review as a GitHub comment on the PR."

---

## Additional Contributions

- Bootstrapped the entire frontend codebase and defined the architectural conventions (routing, auth context, folder layout, component library) that the whole frontend team built on
- Participated in all weekly team meetings, contributing to UI architecture and API contract alignment with the backend team
- Created and maintained GitHub issues for every self-assigned feature, with clear acceptance criteria that translated directly into test cases
- Authored acceptance-testing documentation ([Issue #480](https://github.com/bounswe/bounswe2026group4/issues/480), [Issue #485](https://github.com/bounswe/bounswe2026group4/issues/485)) for the Lab 9 QA deliverable
- Contributed to the project retrospective documentation ([Issue #366](https://github.com/bounswe/bounswe2026group4/issues/366)) and milestone review page setup ([Issue #351](https://github.com/bounswe/bounswe2026group4/issues/351), [Issue #352](https://github.com/bounswe/bounswe2026group4/issues/352))