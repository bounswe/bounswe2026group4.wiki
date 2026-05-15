# Kemal Mahmutoğulları (Backend + DevOps)

> **Scope:** Final-Milestone contributions only (work merged into `main` since *Core Implementation Complete*, 2026-04-02). MVP contributions are in the separate [MVP Individual Contributions wiki](https://github.com/bounswe/bounswe2026group4/wiki/Kemal-Mahmutoğulları-Individual-Contributions-MVP) and are not repeated here.

## 1. Responsibilities

Backend co-lead and DevOps owner. Concretely:

- **Backend feature development** — implementing the Django/DRF endpoints, services, serializers, migrations and tests for the features assigned to me each sprint.
- **DevOps & CI/CD** — maintaining `ci.yml`, `deploy.yml`, the auto-publishing test-reports pipeline, the production stack (Docker Compose + Nginx + SSL) and the deployed VPS.
- **Backend code review** — reviewing all of Aysu Keskin's backend PRs before merge.
- **Documentation upkeep** — keeping `README.md` and the deployment guide current as new services (email, geocoding, etc.) come online.

## 2. Main Contributions

### Backend features

- **Email-dependent auth** — built the transactional email service (SMTP/Resend, Mailpit dev catcher), the 6-digit email verification flow, the password-reset link flow, the resend-verification endpoint and post-reset JWT blacklisting. ([#465](https://github.com/bounswe/bounswe2026group4/pull/465), [#521](https://github.com/bounswe/bounswe2026group4/pull/521), [#523](https://github.com/bounswe/bounswe2026group4/pull/523), [#533](https://github.com/bounswe/bounswe2026group4/pull/533), [#567](https://github.com/bounswe/bounswe2026group4/pull/567))
- **Nominatim geocoding proxy** — new Django app that proxies forward / reverse-geocoding, with per-IP rate limiting, response caching, request normalisation, error logging and a placeholder-email startup warning. ([#540](https://github.com/bounswe/bounswe2026group4/pull/540), [#549](https://github.com/bounswe/bounswe2026group4/pull/549))
- **Story timeline endpoint** — `GET /stories/timeline/` with EDTF/ISO-8601 temporal coverage, bbox, photo URLs, midpoint sorting, then later extended with tag and proximity filters (final-milestone bug-fix). ([#453](https://github.com/bounswe/bounswe2026group4/pull/453), [#463](https://github.com/bounswe/bounswe2026group4/pull/463), [#606](https://github.com/bounswe/bounswe2026group4/pull/606))
- **Follow / unfollow** — model, endpoints, event emission and follower/following list endpoints plus public-profile counts. ([#420](https://github.com/bounswe/bounswe2026group4/pull/420), [#421](https://github.com/bounswe/bounswe2026group4/pull/421))
- **Bookmarks** — `POST/DELETE /stories/:id/bookmark/` and `GET /users/:id/bookmarks/`. ([#445](https://github.com/bounswe/bounswe2026group4/pull/445), [#446](https://github.com/bounswe/bounswe2026group4/pull/446), [#449](https://github.com/bounswe/bounswe2026group4/pull/449))
- **Reports & moderation** — `POST /reports/` submission endpoint and admin content-removal endpoints for stories and comments. ([#524](https://github.com/bounswe/bounswe2026group4/pull/524), [#525](https://github.com/bounswe/bounswe2026group4/pull/525))
- **Audio + video uploads** — extended the media upload endpoint to accept audio and video, with file-type / size validation and integration tests. ([#402](https://github.com/bounswe/bounswe2026group4/pull/402))
- **Security standards** — CSP headers, API rate limiting and Argon2 password hashing. ([#434](https://github.com/bounswe/bounswe2026group4/pull/434))

### DevOps & infrastructure

- **Test-report automation** — added the `Generate Test Reports` workflow, the report generator (`generate_test_report.py`), wiki publishing and the HTML reporter. ([#355](https://github.com/bounswe/bounswe2026group4/pull/355), [#357](https://github.com/bounswe/bounswe2026group4/pull/357), [#358](https://github.com/bounswe/bounswe2026group4/pull/358))
- **PR-field auto-sync** — workflow that mirrors a linked issue's labels / assignees / project fields onto the PR on open/edit. ([#404](https://github.com/bounswe/bounswe2026group4/pull/404), [#411](https://github.com/bounswe/bounswe2026group4/pull/411), [#423](https://github.com/bounswe/bounswe2026group4/pull/423))

### Documentation

- **README rewrite** — full deployment guide for both web and mobile, environment variable matrix, default credentials. ([#334](https://github.com/bounswe/bounswe2026group4/pull/334))

## 3. Significant Issues (Top 3 per category)

### 3a. Code-Related

| Issue | Title | Why it mattered |
|---|---|---|
| [#534](https://github.com/bounswe/bounswe2026group4/issues/534) | Proxy Nominatim geocoding requests through Django | Unblocked frontend geocoding/search and avoided Nominatim banning the deployed app; one of the largest backend changesets of the milestone. |
| [#227](https://github.com/bounswe/bounswe2026group4/issues/227) | Implement `GET /stories/timeline/` | New product surface; introduced EDTF / ISO 8601 temporal coverage handling that several other features (BC dates, tag/proximity filters) later built on. |
| [#228](https://github.com/bounswe/bounswe2026group4/issues/228) | Report submission endpoint | Core requirement for the moderation workflow; integration point for both web and mobile reporting UIs. |

### 3b. Non-Code-Related

| Issue | Title | What I delivered |
|---|---|---|
| [#335](https://github.com/bounswe/bounswe2026group4/issues/335) | Update README with full deployment guide | A reproducible web + mobile deployment story so a new contributor (or grader) can stand up the stack without prior context. |
| [#483](https://github.com/bounswe/bounswe2026group4/issues/483) | Define data strategy for realistic test data | Documented the test-data generation strategy that the seed-data management commands later implemented. |
| [#481](https://github.com/bounswe/bounswe2026group4/issues/481) | Prepare feature test case — Filtering in Feed | Authored the QA test case for the feed filtering acceptance test. |

## 4. Pull Requests (merged into `main`)

| PR | Title | Δ |
|---|---|---|
| [#606](https://github.com/bounswe/bounswe2026group4/pull/606) | fix: add tags and proximity filters to /stories/timeline/ | +166 / −42 |
| [#567](https://github.com/bounswe/bounswe2026group4/pull/567) | fix: warn on localhost FRONTEND_URL; extend email warnings to Resend backend | +169 / −7 |
| [#549](https://github.com/bounswe/bounswe2026group4/pull/549) | fix: Nominatim geocoding proxy 503 — rate lock, error logging, placeholder email | +554 / −94 |
| [#540](https://github.com/bounswe/bounswe2026group4/pull/540) | feat: proxy Nominatim geocoding through Django | +855 / −22 |
| [#533](https://github.com/bounswe/bounswe2026group4/pull/533) | fix: unify password validation across registration and reset | +62 / −3 |
| [#525](https://github.com/bounswe/bounswe2026group4/pull/525) | feat: add admin content removal endpoints for stories and comments | +226 / −0 |
| [#524](https://github.com/bounswe/bounswe2026group4/pull/524) | feat: add POST /reports/ report submission endpoint | +794 / −68 |
| [#523](https://github.com/bounswe/bounswe2026group4/pull/523) | fix: use display-name format for DEFAULT_FROM_EMAIL | +4 / −4 |
| [#521](https://github.com/bounswe/bounswe2026group4/pull/521) | feat: transactional email service, password reset, and email verification flow | +436 / −42 |
| [#465](https://github.com/bounswe/bounswe2026group4/pull/465) | feat: integrate transactional email service for auth emails | +852 / −217 |
| [#463](https://github.com/bounswe/bounswe2026group4/pull/463) | feat: add EDTF and ISO 8601 temporal coverage fields to story detail | +205 / −3 |
| [#453](https://github.com/bounswe/bounswe2026group4/pull/453) | feat: implement GET /stories/timeline/ endpoint | +747 / −8 |
| [#451](https://github.com/bounswe/bounswe2026group4/pull/451) | test: add view-level spoofed-extension tests and fix MIME serializer state | +34 / −2 |
| [#449](https://github.com/bounswe/bounswe2026group4/pull/449) | feat: add POST/DELETE /stories/:id/bookmark/ endpoints (re-merge) | +297 / −7 |
| [#446](https://github.com/bounswe/bounswe2026group4/pull/446) | feat: add GET /users/:id/bookmarks/ saved stories endpoint | +231 / −25 |
| [#445](https://github.com/bounswe/bounswe2026group4/pull/445) | feat: add POST/DELETE /stories/:id/bookmark/ endpoints | +292 / −7 |
| [#434](https://github.com/bounswe/bounswe2026group4/pull/434) | feat: implement CSP header, API rate limiting, and Argon2 password hashing | +55 / −0 |
| [#423](https://github.com/bounswe/bounswe2026group4/pull/423) | fix: convert sync-pr-fields to on-demand workflow_dispatch | +19 / −7 |
| [#421](https://github.com/bounswe/bounswe2026group4/pull/421) | feat: follower/following list endpoints and public profile counts | +338 / −4 |
| [#420](https://github.com/bounswe/bounswe2026group4/pull/420) | feat: implement follow/unfollow endpoints | +332 / −5 |
| [#411](https://github.com/bounswe/bounswe2026group4/pull/411) | fix: use Date! scalar type for project date field mutation | +1 / −1 |
| [#404](https://github.com/bounswe/bounswe2026group4/pull/404) | feat: auto-sync PR fields from linked issue on open/edit | +200 / −0 |
| [#402](https://github.com/bounswe/bounswe2026group4/pull/402) | feat: extend media upload endpoint to support audio and video | +396 / −7 |
| [#358](https://github.com/bounswe/bounswe2026group4/pull/358) | fix: add HTML report generation to test report script | +375 / −101 |
| [#357](https://github.com/bounswe/bounswe2026group4/pull/357) | feat: add automated test report generation and wiki publishing | +354 / −0 |
| [#355](https://github.com/bounswe/bounswe2026group4/pull/355) | feat: add frontend test step to CI workflow | +4 / −0 |
| [#334](https://github.com/bounswe/bounswe2026group4/pull/334) | docs: rewrite README with deployment guide and platform setup | +212 / −37 |

### Reviews

Reviewed and approved every backend PR opened by Aysu Keskin (`AysuKeskin`) before merge — 30+ PRs in this milestone covering tags, tag filtering, notifications, gamification, exact-date support, admin endpoints, seed data, Swagger docs, etc. A non-exhaustive list: [#646](https://github.com/bounswe/bounswe2026group4/pull/646), [#643](https://github.com/bounswe/bounswe2026group4/pull/643), [#640](https://github.com/bounswe/bounswe2026group4/pull/640), [#619](https://github.com/bounswe/bounswe2026group4/pull/619), [#615](https://github.com/bounswe/bounswe2026group4/pull/615), [#609](https://github.com/bounswe/bounswe2026group4/pull/609), [#604](https://github.com/bounswe/bounswe2026group4/pull/604), [#588](https://github.com/bounswe/bounswe2026group4/pull/588), [#546](https://github.com/bounswe/bounswe2026group4/pull/546), [#542](https://github.com/bounswe/bounswe2026group4/pull/542), [#537](https://github.com/bounswe/bounswe2026group4/pull/537), [#535](https://github.com/bounswe/bounswe2026group4/pull/535), [#529](https://github.com/bounswe/bounswe2026group4/pull/529), [#528](https://github.com/bounswe/bounswe2026group4/pull/528), [#512](https://github.com/bounswe/bounswe2026group4/pull/512), [#510](https://github.com/bounswe/bounswe2026group4/pull/510), [#472](https://github.com/bounswe/bounswe2026group4/pull/472), [#466](https://github.com/bounswe/bounswe2026group4/pull/466), [#454](https://github.com/bounswe/bounswe2026group4/pull/454), [#452](https://github.com/bounswe/bounswe2026group4/pull/452), [#440](https://github.com/bounswe/bounswe2026group4/pull/440), [#439](https://github.com/bounswe/bounswe2026group4/pull/439), [#431](https://github.com/bounswe/bounswe2026group4/pull/431), [#428](https://github.com/bounswe/bounswe2026group4/pull/428), [#419](https://github.com/bounswe/bounswe2026group4/pull/419), [#410](https://github.com/bounswe/bounswe2026group4/pull/410), [#409](https://github.com/bounswe/bounswe2026group4/pull/409), [#398](https://github.com/bounswe/bounswe2026group4/pull/398), [#396](https://github.com/bounswe/bounswe2026group4/pull/396).

## 5. Conflict Resolution

- **Bookmarks revert / re-merge** — [#445](https://github.com/bounswe/bounswe2026group4/pull/445) was merged then reverted in [#448](https://github.com/bounswe/bounswe2026group4/pull/448) because it broke a tag filter; I re-merged a fixed version as [#449](https://github.com/bounswe/bounswe2026group4/pull/449) the same day after rebasing on `main` and updating the affected serializer tests.
- **Migration renumbering** — when the password-reset token migration collided with a parallel migration on `main`, I rebased and renumbered to `0007` rather than discarding work (commit `a963625`, part of [#521](https://github.com/bounswe/bounswe2026group4/pull/521)). All downstream migrations replayed cleanly.
- **CRLF / line-ending churn** — WSL2 was occasionally producing CRLF endings in `entrypoint.sh`, breaking the Docker entry script. Resolved by adding `.gitattributes` to pin LF for shell scripts and reverting an in-Dockerfile `sed` workaround (commits `94c9a69`, `0816212`, `0876904`).

## 6. AI Transparency & Documentation

| Tool | Functional role |
|---|---|
| **Claude Code (CLI)** | Primary implementation assistant — pair-programming on backend features (geocoding proxy, email service, timeline endpoint), debugging failing tests, drafting commit messages and final-milestone deliverable wiki pages. Tied into the local Docker + pytest workflow. |
| **NotebookLM** | Reading and cross-referencing the requirements wiki, customer-meeting notes and W3C standards documents while scoping issues. |
| **GitHub Copilot (occasional)** | In-editor autocomplete for short Django boilerplate (URL patterns, serializer skeletons). |

**Comprehensive prompt log:** maintaining a verbatim log of *every* prompt used across the term is not feasible after the fact (Claude Code transcripts are local to the session and not all sessions persisted to disk). A best-effort log of the major sessions used during the Final Milestone can be assembled on request from the local Claude Code project memory at `~/.claude/projects/.../memory/`.

## 7. Individual Testing Efforts

50+ new tests authored in this milestone, all `pytest` / Django, all included in the 1,689 tests passing in the [Backend Generated Unit Test Reports](https://github.com/bounswe/bounswe2026group4/wiki/Backend-Generated-Unit-Test-Reports). Direct file links:

- Timeline endpoint & temporal coverage — [`apps/stories/tests/test_views.py`](https://github.com/bounswe/bounswe2026group4/blob/main/backend/apps/stories/tests/test_views.py) (TestStoryTimelineView, TestStoryTimelineViewTagFilter, TestStoryTimelineViewGeoFilter), [`test_temporal.py`](https://github.com/bounswe/bounswe2026group4/blob/main/backend/apps/stories/tests/test_temporal.py), [`test_serializers.py`](https://github.com/bounswe/bounswe2026group4/blob/main/backend/apps/stories/tests/test_serializers.py)
- Geocoding (Nominatim proxy) — [`apps/geocoding/tests/test_services.py`](https://github.com/bounswe/bounswe2026group4/blob/main/backend/apps/geocoding/tests/test_services.py), [`test_views.py`](https://github.com/bounswe/bounswe2026group4/blob/main/backend/apps/geocoding/tests/test_views.py)
- Reports endpoint — [`apps/reports/tests/test_services.py`](https://github.com/bounswe/bounswe2026group4/blob/main/backend/apps/reports/tests/test_services.py), [`test_serializers.py`](https://github.com/bounswe/bounswe2026group4/blob/main/backend/apps/reports/tests/test_serializers.py), [`test_views.py`](https://github.com/bounswe/bounswe2026group4/blob/main/backend/apps/reports/tests/test_views.py)
- Email service + Resend backend + startup warnings — [`common/tests/test_email_backend.py`](https://github.com/bounswe/bounswe2026group4/blob/main/backend/common/tests/test_email_backend.py), [`apps/users/tests/test_startup_warnings.py`](https://github.com/bounswe/bounswe2026group4/blob/main/backend/apps/users/tests/test_startup_warnings.py), [`apps/users/tests/test_views.py`](https://github.com/bounswe/bounswe2026group4/blob/main/backend/apps/users/tests/test_views.py) (email verification + password reset + resend-verification)
- Admin moderation endpoints — [`apps/stories/tests/test_views.py`](https://github.com/bounswe/bounswe2026group4/blob/main/backend/apps/stories/tests/test_views.py) (admin removal classes), [`apps/interactions/tests/test_views.py`](https://github.com/bounswe/bounswe2026group4/blob/main/backend/apps/interactions/tests/test_views.py) (admin comment deletion)
- Password validation consistency (covering bug [#532](https://github.com/bounswe/bounswe2026group4/issues/532)) — [`apps/users/tests/test_services.py`](https://github.com/bounswe/bounswe2026group4/blob/main/backend/apps/users/tests/test_services.py), [`apps/users/tests/test_serializers.py`](https://github.com/bounswe/bounswe2026group4/blob/main/backend/apps/users/tests/test_serializers.py)

Tests for the test-reports infrastructure itself: I also re-ran the full suite locally and refreshed the [Generated Unit Test Reports wiki](https://github.com/bounswe/bounswe2026group4/wiki/Generated-Unit-Test-Reports) — see the [Testing & Quality Assurance — Final Deliverable](https://github.com/bounswe/bounswe2026group4/wiki/Testing-&-Quality-Assurance-‐-Final-Deliverable) page for the verbose reports, new-test inventory and impact analysis.

## 8. Additional Information

- **Production stack ownership** — continued operating the DigitalOcean VPS, the production Docker stack and the Nginx + Let's Encrypt SSL setup through the Final Milestone; new services (Resend transactional email, Nominatim geocoding proxy, Mailpit dev catcher) were each wired into `docker-compose.yml`, `docker-compose.prod.yml` and `.env.example`.
- **Author of the Testing & Quality Assurance — Final Deliverable wiki page** and the workflow fix (`fix: add NOMINATIM_CONTACT_EMAIL to test-reports backend env`) that finally let the auto-generated *Backend* test report stop saying "pending".
