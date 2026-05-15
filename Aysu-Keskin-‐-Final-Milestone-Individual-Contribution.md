## Aysu Keskin (Backend / DevOps)

### 1. Responsibilities

I served as a **Backend Developer** during the Final Milestone, while also contributing to **DevOps, production readiness, QA documentation, deployment support, and demo data preparation**. My backend responsibilities covered story discovery, user/profile features, comment privacy, tags, notifications, gamification, moderation, API documentation, account deletion, and token-related cleanup behavior.

I also supported final-release readiness by handling production seeding and live data maintenance. I ran server-side Docker/Django commands on the deployed environment to seed and refresh demo data, fix duplicated or inconsistent seeded records, and verify that the live dataset supported the planned demo flow without resetting the entire production database.

In addition, I contributed to planning and QA work by preparing/revising final milestone documentation, documenting MVP feedback, contributing to the realistic test/demo data strategy, preparing the Story Creation manual test case, executing and documenting the Story Deletion manual test, and preparing the final demo script.

### 2. Main Contributions

During this milestone, I delivered backend, DevOps, documentation, QA, and production-readiness work that expanded the system from MVP-level functionality into a more complete final-release platform. My contributions focused on improving discovery features, profile/privacy behavior, tag-based organization, notifications, gamification, moderation, API documentation, demo data, manual testing, and final-release planning.

My main contributions include:

- **Story discovery, filtering, and timeline improvements:** I improved the discovery experience by fixing search-filter compatibility, refactoring the map endpoint into RFC 7946-compliant GeoJSON, adding current-location radius filtering, supporting exact-date story time representation, adding timeline response fixes such as including `location_name`, and fixing BC / negative-year timeline filtering behavior.

- **Tag-based discovery and tags subsystem:** I implemented tag listing, idempotent tag creation, tag filtering, and admin deletion. I also added story-tag assignment during story create/update, enforced the max-3-tag constraint, handled duplicate and nonexistent tag validation, synchronized `story_count` through signals, added tag filtering to discovery endpoints, supported multiple-tag filtering with AND logic, and included tags in feed/search responses efficiently. I also contributed to the broader tag-based discovery planning, including the related tag-page/story-discovery scope.

- **Profile, privacy, and account-management features:** I added first name, last name, and name visibility fields to user profiles; implemented profile photo upload/deletion with MIME and size validation; added account deletion with soft/hard delete behavior and refresh-token blacklisting; improved hard-delete cleanup for comments and story media files; and implemented public user story listing for profile pages.

- **Comment privacy and frontend-facing interaction fixes:** I improved comment-related API behavior by hiding usernames when the comment author’s username is private and by adding `is_own_comment` so the frontend can reliably determine comment ownership even when usernames are hidden or anonymized.

- **Notification system:** I implemented notification triggers and notification management endpoints, including notification listing, read/unread updates, deletion, clear-all behavior, self-notification prevention, private-username handling, and notification preferences with global mute and per-type settings.

- **Gamification:** I implemented the core points-and-badges system, including point transactions, badge eligibility logic, seeded badge definitions, registration badges, and integrations with story publishing/removal, likes, comments, bookmarks, and registration. I also added read-only endpoints for points, badges, point history, and the badge catalog.

- **Moderation and admin functionality:** I implemented admin report listing and report resolution endpoints, added admin user banning, and added admin tag deletion. I also reviewed and supported related moderation work such as report submission and admin content removal endpoints.

- **Demo-readiness and realistic seed data:** I implemented the `seed_data` management command to generate realistic demo data covering users, profiles, follows, tags, stories, story-tag relations, comments, likes, saves, points, badges, and media. I also extended the dataset with personal/emotional stories for a more community-like demo experience and fixed duplicate seeded comments.

- **Production seeding and data maintenance:** I supported final demo preparation by running server-side commands on the deployed environment to seed the database, refresh selected records, fix duplicated or inconsistent seeded data, verify seeded users/stories/comments/interactions, and maintain a usable production demo dataset without resetting the entire database.

- **API documentation and production documentation infrastructure:** I added drf-spectacular Swagger UI, ReDoc, OpenAPI schema generation, JWT documentation, endpoint annotations, query parameter documentation, request/response schemas, error documentation, and multipart upload documentation. I also fixed Swagger/ReDoc production routing behind nginx and forced JSON schema rendering for deployed documentation pages.

- **Production and environment configuration:** I updated `.env.example`, `.env.prod.example`, and README documentation to better separate local and production email configuration, document `FRONTEND_URL`, explain Mailpit usage, avoid real/personal placeholder emails, and align environment examples with the deployed system.

- **Final milestone planning and documentation:** I contributed to final milestone planning by helping prepare and revise the final milestone plan, aligning remaining work with the project’s post-MVP needs, documenting goals, risks, testing strategy, sprint-level expectations, and completion criteria, and keeping the project planning structure consistent with the actual GitHub issue/milestone structure.

- **QA and manual testing documentation:** I contributed to the project’s structured QA documentation by preparing reusable manual test case formats and feature test cases. In particular, I prepared the Story Creation manual test case document with clear prerequisites, step-by-step instructions, expected results, and empty result/note fields for execution-time documentation.

- **Manual test execution and result documentation:** I executed and documented manual testing for the Story Deletion flow. This included checking owner/admin permission behavior, expected deletion responses, visibility of deleted stories in discovery flows, and whether the observed result matched the documented expected behavior.

- **Realistic test/demo data strategy:** I contributed to defining the project’s data strategy for realistic test data generation and validation. This included planning how users, stories, tags, comments, interactions, locations, time ranges, and edge cases should be represented so that the final demo and testing environment would reflect realistic usage rather than only idealized sample data.

- **Final demo preparation and scripting:** I contributed to final demo preparation by helping define the demo flow, scenario structure, realistic demo data needs, speaker/operator responsibilities, and step-by-step presentation script expectations for the final milestone demo.

- **Final milestone planning:** I prepared and documented the Final Milestone Plan page, including the milestone overview, goals, weekly sprint breakdown, deferred MVP features brought back into scope, requirement-to-feature mapping, testing strategy, risk register, and definition of done. I also helped revise the plan later based on the team’s post-MVP status and feedback, so that the GitHub issue structure, milestone scope, and project documentation stayed aligned.

### 3. Significant Issues (Top 3 per category)


#### Code-Related

- [Issue #515](https://github.com/bounswe/bounswe2026group4/issues/515): Implemented the core points-and-badges gamification system. This was one of my most significant backend contributions because it introduced persistent point tracking, immutable point transaction logging, badge definitions, user-badge relations, and business logic for awarding/deducting points through story, like, comment, save/bookmark, and registration-related actions.

- [Issue #220](https://github.com/bounswe/bounswe2026group4/issues/220): Implemented notification triggers and notification management endpoints. This issue added event-driven backend notification support for important user actions such as comments, likes, moderation outcomes, report resolution, followers, published stories, and badge awards, together with authenticated notification listing, read/unread update, and deletion endpoints.

- [Issue #387](https://github.com/bounswe/bounswe2026group4/issues/387): Added current-location radius filtering support to story discovery endpoints. Feed, map, and search now accept validated `latitude`, `longitude`, and `radius_km` parameters, using bounding-box prefiltering and haversine distance checks to support location-based discovery efficiently and consistently.


#### Non-Code-Related

- [Issue #639](https://github.com/bounswe/bounswe2026group4/issues/639): Prepared the final milestone API documentation deliverable — link to the live Swagger UI / OpenAPI documentation, full coverage of final-release endpoints, alignment with the Final SRS, and four sample usage scenarios demonstrating non-trivial API workflows with multi-line cURL requests and actual JSON responses.
- [Issue #653](https://github.com/bounswe/bounswe2026group4/issues/653): Authored the Final Demo Plan wiki page defining the single end-to-end user journey across mobile and web (Aylin Hanım contribution flow + Ayça discovery flow), the data population strategy, demo setup checklist, minute-by-minute flow, feature coverage matrix, role assignments, rehearsal checklist, and backup plan. Also assigned as Timekeeper / Main Narrator for the demo.
- [Issue #483](https://github.com/bounswe/bounswe2026group4/issues/483): Authored the Test Data Strategy wiki page documenting how the team would populate, generate, and validate test data — choice between synthetic and existing datasets, methodologies for generating realistic users/stories/interactions/tags/comments and location–time combinations, edge-case representation, data scale/variety, and validation of realism before relying on the dataset for feature testing, integration testing, and demo preparation.



## 4. Pull Requests

### Feature and bug-fix PRs I created

#### Discovery, search, map, timeline, and filtering

* [PR #364](https://github.com/bounswe/bounswe2026group4/pull/364): Fixed the story search endpoint so text search and feed-style filters can be used together in a single request. I extended search query validation, applied feed-like filters in the search service, handled invalid year ranges, and added serializer/service/view tests for combined search-filter behavior.

* [PR #410](https://github.com/bounswe/bounswe2026group4/pull/410): Refactored the story map endpoint into an RFC 7946-compliant GeoJSON response. I replaced the previous custom map serializer with a `FeatureCollection` structure, moved coordinates into `[longitude, latitude]` order, placed story metadata under `properties`, removed pagination from the map response, and updated tests for the new map contract.

* [PR #452](https://github.com/bounswe/bounswe2026group4/pull/452): Added current-location radius filtering to feed, map, and search endpoints. I introduced `latitude`, `longitude`, and `radius_km` parameters, validated them as an all-or-nothing group, capped the radius for safety, implemented bounding-box prefiltering plus haversine distance checks, and added utility, serializer, service, and view tests.

* [PR #466](https://github.com/bounswe/bounswe2026group4/pull/466): Added exact calendar date and optional time support to story time representation. I introduced the `exact_date` time type, added `date_value` and `time_value` fields, updated model/serializer validation, extended temporal formatting helpers, and added model, serializer, temporal helper, and API response tests.

* [PR #604](https://github.com/bounswe/bounswe2026group4/pull/604): Added `location_name` to story timeline responses so timeline cards can display human-readable place names instead of only latitude/longitude coordinates. I updated the timeline serializer and related tests while keeping feed-specific fields excluded from the timeline response.

* [PR #619](https://github.com/bounswe/bounswe2026group4/pull/619): Fixed timeline filtering behavior for BC / negative-year boundaries. I adjusted exact-date filtering so MySQL `YEAR()` extraction is only applied for non-negative boundaries, preventing invalid behavior for BC filters while preserving the existing timeline logic for exact year, approximate year, decade, and year range stories.

#### Profile, privacy, comments, and account management

* [PR #396](https://github.com/bounswe/bounswe2026group4/pull/396): Fixed comment privacy by hiding `author_username` when the comment author has a private username. I updated comment serialization so private users are returned as `null`, while public users and anonymized comments keep the expected behavior, and added serializer/view tests.

* [PR #398](https://github.com/bounswe/bounswe2026group4/pull/398): Added first name, last name, and name visibility support to user profiles. I extended the profile model and serializers, added `is_name_public`, ensured public profile responses respect the visibility setting, allowed owners to see their own name fields, and added migration plus model/serializer/view tests.

* [PR #409](https://github.com/bounswe/bounswe2026group4/pull/409): Implemented profile photo upload and deletion endpoints. I added dedicated `POST /users/me/photo/` and `DELETE /users/me/photo/` flows, centralized file handling in the service layer, enforced JPEG/PNG and 2 MB validation, returned absolute photo URLs, respected public-photo visibility, blocked photo update through `PATCH /users/me/`, and added serializer, service, and view tests.

* [PR #419](https://github.com/bounswe/bounswe2026group4/pull/419): Implemented account deletion support through `DELETE /users/me/`. I added password confirmation, default hard delete, optional soft delete, refresh-token blacklisting, profile photo cleanup, story handling, and serializer/service/view tests for deletion behavior.

* [PR #428](https://github.com/bounswe/bounswe2026group4/pull/428): Fixed hard account deletion cleanup. I updated the hard-delete flow so comments written by the deleted user on other users’ stories are removed and story media files are explicitly deleted from storage before story rows are deleted.

* [PR #542](https://github.com/bounswe/bounswe2026group4/pull/542): Added a public paginated endpoint for listing a user’s published stories: `GET /users/<user_id>/stories/`. I separated profile metadata from story listing, reused feed-compatible serialization and pagination, excluded draft/removed stories, returned 404 for inactive users, added authenticated interaction annotations, and covered the behavior with service/view tests.

* [PR #546](https://github.com/bounswe/bounswe2026group4/pull/546): Added `is_own_comment` to comment responses so frontend clients can identify comment ownership even when `author_username` is hidden due to privacy or anonymization. I passed request context into serializers and added tests for authenticated users, other users, unauthenticated requests, comment creation, and private-username regression cases.

#### Tags and story-tag integration

* [PR #431](https://github.com/bounswe/bounswe2026group4/pull/431): Implemented foundational tag endpoints for listing, idempotent creation, filtering, and admin deletion. I added tag normalization/validation, predefined tag support, service-layer logic, public `GET /tags/`, authenticated `POST /tags/`, admin-only `DELETE /tags/<pk>/`, and model/serializer/service/view tests.

* [PR #439](https://github.com/bounswe/bounswe2026group4/pull/439): Added story-tag assignment support on story create/update. I introduced `tag_ids`, added read-only `tags` in story responses, enforced max-3-tag and duplicate/nonexistent tag validation, synchronized story tags during create/update, and added `story_count` synchronization through signals with serializer, service, signal, and view tests.

* [PR #440](https://github.com/bounswe/bounswe2026group4/pull/440): Added tag filtering to feed, map, and search endpoints. I updated serializers, views, and services so stories can be filtered by tag together with existing year, location, and search parameters, and added service/view tests for combined filtering behavior.

* [PR #448](https://github.com/bounswe/bounswe2026group4/pull/448): Reverted an accidentally merged bookmark endpoint branch to restore the intended `main` state. This was a corrective integration PR to undo an unintended merge before bookmark functionality was reintroduced properly.

* [PR #510](https://github.com/bounswe/bounswe2026group4/pull/510): Added multiple tag filtering with AND logic across feed, map, and search. I replaced the single-tag style with repeated `tags` query parameters, ensured returned stories contain all selected tags, rejected empty tag lists, preserved case-insensitive matching, avoided duplicate stories, and added serializer/service/view tests.

* [PR #512](https://github.com/bounswe/bounswe2026group4/pull/512): Fixed story feed/search responses to include tag objects directly. I added `tags` to `StoryFeedSerializer`, reused `TagSerializer`, returned empty lists for untagged stories, and added `prefetch_related('tags')` to avoid N+1 tag queries.

#### Notifications, gamification, and moderation

* [PR #454](https://github.com/bounswe/bounswe2026group4/pull/454): Implemented the backend notification system. I added signal-based notification triggers, centralized notification service logic, notification serializers/views/routes, listing, read/unread update, single deletion, clear-all deletion, self-notification prevention, private-username handling, and comprehensive service/signal/API tests.

* [PR #472](https://github.com/bounswe/bounswe2026group4/pull/472): Implemented notification preferences. I added a global `notifications_muted` flag, per-type preference management, `GET /notifications/preferences/`, `PATCH /notifications/preferences/`, and trigger-side suppression so muted users do not receive notifications according to their settings.

* [PR #528](https://github.com/bounswe/bounswe2026group4/pull/528): Implemented the core points-and-badges gamification system. I added point transactions, badge eligibility logic, seeded initial badges, admin registration, and integrated point/badge updates into story publishing/removal, likes, comments, bookmarks, and registration flows. I also added model, service, story integration, interaction integration, and registration badge tests.

* [PR #529](https://github.com/bounswe/bounswe2026group4/pull/529): Added read-only gamification endpoints for user points, earned badges, point history, and the badge catalog. I kept public gamification data accessible while restricting detailed point history to the owner or admins.

* [PR #535](https://github.com/bounswe/bounswe2026group4/pull/535): Added admin-only report listing and report resolution endpoints. I implemented paginated report listing, status filtering, report resolution, `resolved_by`, `resolved_at`, resolution outcome handling, and permission/error tests.

* [PR #537](https://github.com/bounswe/bounswe2026group4/pull/537): Added admin user-ban and admin tag-deletion endpoints. I implemented idempotent user banning with content preservation, moderation tag deletion with explicit story-tag cleanup, transaction-safe deletion logic, and tests for permissions, 404 behavior, association cleanup, and idempotency.

#### Demo data, API documentation, production fixes, and final release readiness

* [PR #588](https://github.com/bounswe/bounswe2026group4/pull/588): Added the realistic `seed_data` management command for final demo and testing. The command creates users, profiles, follows, tags, stories, story-tag relations, media, comments, likes, saves, points, and badges in dependency order. I also added `--clear` and `--no-images` modes, wired seed interactions into gamification flows, documented production seeding commands, and updated local CORS ports.

* [PR #609](https://github.com/bounswe/bounswe2026group4/pull/609): Extended the seed dataset with personal, emotional, and recent stories for the final demo. I added Turkey-based memory stories, Istanbul Airport and Atatürk Airport stories, story-specific comments, bilingual/personal comment pools, and new tags such as `nostalgia`, `family`, `neighborhood`, and `youth`.

* [PR #615](https://github.com/bounswe/bounswe2026group4/pull/615): Fixed duplicate seeded comments by replacing repeated `random.choice()` with sampled story-specific comment assignment. I also documented safe production/demo refresh commands for deleting only comments and re-running `seed_data` without removing stories, users, images, likes, saves, points, or badges.

* [PR #640](https://github.com/bounswe/bounswe2026group4/pull/640): Added Swagger UI, ReDoc, OpenAPI schema generation, JWT documentation, and enriched endpoint annotations. I documented complex query parameters, authentication behavior, request/response schemas, error envelopes, and multipart upload endpoints for the final API documentation deliverable.

* [PR #643](https://github.com/bounswe/bounswe2026group4/pull/643): Fixed Swagger/ReDoc production URL-prefix mismatch behind nginx. I removed the extra Django-side `api/` prefix from schema/docs/redoc routes so production requests routed through nginx resolve correctly.

* [PR #646](https://github.com/bounswe/bounswe2026group4/pull/646): Forced JSON schema rendering for Swagger/ReDoc to fix deployed documentation pages. This addressed a production-only rendering issue by explicitly using JSON schema output and relative schema URLs compatible with nginx routing.

* [PR #649](https://github.com/bounswe/bounswe2026group4/pull/649): Updated `.env.example`, `.env.prod.example`, and README documentation for local/production email and frontend configuration. I separated local console/Mailpit behavior from production Resend settings, added `FRONTEND_URL` guidance, removed real email placeholders, and aligned setup documentation with the current deployment configuration.

### Pull requests I reviewed / merged / supported

I also reviewed, merged, or supported integration of the following pull requests. My review work focused on backend consistency, API contract correctness, service-layer design, tests, security/privacy behavior, deployment readiness, and frontend-backend compatibility.

* [PR #402](https://github.com/bounswe/bounswe2026group4/pull/402): Reviewed audio/video media upload support, including MIME detection, supported formats, size limits, serializer behavior, and endpoint tests.
* [PR #404](https://github.com/bounswe/bounswe2026group4/pull/404): Reviewed the GitHub Actions workflow for syncing PR labels, milestones, and project fields from linked issues.
* [PR #411](https://github.com/bounswe/bounswe2026group4/pull/411): Reviewed the GitHub Project date-field mutation fix in the PR-field sync workflow.
* [PR #420](https://github.com/bounswe/bounswe2026group4/pull/420): Reviewed follow/unfollow endpoint implementation, including idempotency, self-follow prevention, and inactive-user handling.
* [PR #421](https://github.com/bounswe/bounswe2026group4/pull/421): Reviewed follower/following list endpoints and public profile follower/following counts.
* [PR #423](https://github.com/bounswe/bounswe2026group4/pull/423): Reviewed conversion of the PR-field sync workflow to on-demand `workflow_dispatch`.
* [PR #434](https://github.com/bounswe/bounswe2026group4/pull/434): Reviewed security hardening work including CSP headers, API rate limiting, login throttling, and Argon2 password hashing.
* [PR #446](https://github.com/bounswe/bounswe2026group4/pull/446): Reviewed the saved-stories/bookmarks list endpoint and owner-only access behavior.
* [PR #449](https://github.com/bounswe/bounswe2026group4/pull/449): Reviewed bookmark add/remove endpoints after the accidental merge was reverted.
* [PR #451](https://github.com/bounswe/bounswe2026group4/pull/451): Reviewed MIME validation hardening and spoofed-extension integration tests.
* [PR #453](https://github.com/bounswe/bounswe2026group4/pull/453): Reviewed the story timeline endpoint and helped ensure the response stayed timeline-specific instead of feed-specific.
* [PR #463](https://github.com/bounswe/bounswe2026group4/pull/463): Reviewed EDTF and ISO 8601 temporal coverage support for story detail responses.
* [PR #465](https://github.com/bounswe/bounswe2026group4/pull/465): Reviewed transactional email service groundwork, password reset support, and JWT blacklist behavior after password reset.
* [PR #497](https://github.com/bounswe/bounswe2026group4/pull/497): Reviewed story search sorting by like count.
* [PR #521](https://github.com/bounswe/bounswe2026group4/pull/521): Reviewed transactional email, password reset, email verification, resend-verification, anti-enumeration behavior, and token blacklisting after password reset.
* [PR #523](https://github.com/bounswe/bounswe2026group4/pull/523): Reviewed the default sender display-name fix for transactional emails.
* [PR #524](https://github.com/bounswe/bounswe2026group4/pull/524): Reviewed the report submission endpoint, including target validation, duplicate-report prevention, self-report prevention, and MySQL transaction-safety behavior.
* [PR #525](https://github.com/bounswe/bounswe2026group4/pull/525): Reviewed admin content removal endpoints for stories and comments.
* [PR #533](https://github.com/bounswe/bounswe2026group4/pull/533): Reviewed password validation consistency between registration and password reset.
* [PR #540](https://github.com/bounswe/bounswe2026group4/pull/540): Reviewed the Django-based Nominatim geocoding proxy, including server-side rate limiting, caching, coordinate validation, and response behavior.
* [PR #549](https://github.com/bounswe/bounswe2026group4/pull/549): Reviewed production reliability fixes for geocoding and transactional email delivery, including Resend backend support and Mailpit local email handling.
* [PR #567](https://github.com/bounswe/bounswe2026group4/pull/567): Reviewed production warning logic for misconfigured `FRONTEND_URL` and Resend API settings.
* [PR #606](https://github.com/bounswe/bounswe2026group4/pull/606): Reviewed timeline tag and proximity filtering behavior and related frontend service changes.
* [PR #647](https://github.com/bounswe/bounswe2026group4/pull/647): Reviewed Docker/Vite `VITE_SITE_URL` build-argument handling and related production/frontend documentation updates.

---



### 5. AI Transparency & Documentation

#### Tool summary

1. **Claude Code (Anthropic):** I used Claude Code as my primary agentic coding assistant during backend development. It supported me in backend design discussions, service-layer architecture, serializer/service/view structuring, boilerplate generation, unit test drafting, debugging stack traces, and applying multi-file changes more efficiently. I also used it during pull request reviews as an additional review assistant to reduce the chance of missing important issues, especially around backend consistency, edge cases, permissions, privacy behavior, and test coverage.

3. **Claude Web:** I used Claude Web mainly for documentation-related work, such as drafting and refining project documentation, report sections, planning text, demo-related explanations, and clearer descriptions of implementation decisions.

4. **ChatGPT Web:** I used ChatGPT Web mainly for documentation polishing, wording improvements, report organization, QA/manual test documentation, demo planning text, and reviewing whether written sections were clear, complete, and aligned with the expected deliverable format.

#### AI usage approach

AI tools were used as support tools rather than as a replacement for my own implementation and review responsibility. I used them to speed up drafting, identify possible edge cases, improve wording, and double-check implementation or review concerns. Final decisions, code integration, testing, pull request preparation, and project-specific corrections were still reviewed and handled by me.

#### Prompts

A full log of the prompts used during the Final Milestone is maintained in the GitHub Wiki: [Aysu Keskin — Prompt Log](https://github.com/bounswe/bounswe2026group4/wiki/Aysu-Keskin-%E2%80%90-Prompt-Log).

### 6. Individual Testing Efforts

I contributed to testing through both automated backend test coverage and manual test-case preparation/execution. My testing work focused on validating API correctness, permission behavior, privacy rules, edge cases, frontend-backend compatibility, demo readiness, and production-facing flows.

#### Automated testing efforts

I added and maintained automated tests across serializer, service, view/API, model, signal, utility, and integration-level flows. The tests covered not only happy-path behavior but also validation failures, permission checks, privacy-sensitive responses, edge cases, and regression scenarios.

Representative automated testing efforts include:

1. **Search, map, timeline, and filtering tests** — [PR #364](https://github.com/bounswe/bounswe2026group4/pull/364), [PR #410](https://github.com/bounswe/bounswe2026group4/pull/410), [PR #452](https://github.com/bounswe/bounswe2026group4/pull/452), [PR #466](https://github.com/bounswe/bounswe2026group4/pull/466), [PR #604](https://github.com/bounswe/bounswe2026group4/pull/604), [PR #619](https://github.com/bounswe/bounswe2026group4/pull/619): tested search/filter combinations, GeoJSON map response shape, coordinate ordering, exact-date support, timeline response fields, BC/negative-year filtering behavior, and invalid query parameter handling.

2. **Profile, privacy, and account-management tests** — [PR #396](https://github.com/bounswe/bounswe2026group4/pull/396), [PR #398](https://github.com/bounswe/bounswe2026group4/pull/398), [PR #409](https://github.com/bounswe/bounswe2026group4/pull/409), [PR #419](https://github.com/bounswe/bounswe2026group4/pull/419), [PR #428](https://github.com/bounswe/bounswe2026group4/pull/428), [PR #542](https://github.com/bounswe/bounswe2026group4/pull/542), [PR #546](https://github.com/bounswe/bounswe2026group4/pull/546): tested private username/name/photo visibility, profile photo upload/delete validation, protected-field behavior, hard/soft account deletion, media/comment cleanup, public user story listing, and comment ownership flags.

3. **Tag and story-tag tests** — [PR #431](https://github.com/bounswe/bounswe2026group4/pull/431), [PR #439](https://github.com/bounswe/bounswe2026group4/pull/439), [PR #440](https://github.com/bounswe/bounswe2026group4/pull/440), [PR #510](https://github.com/bounswe/bounswe2026group4/pull/510), [PR #512](https://github.com/bounswe/bounswe2026group4/pull/512): tested tag normalization, idempotent creation, admin-only deletion, story-tag assignment, max-3-tag validation, duplicate/nonexistent tag rejection, `story_count` synchronization, tag serialization in feed responses, and AND-based multi-tag filtering.

4. **Notification tests** — [PR #454](https://github.com/bounswe/bounswe2026group4/pull/454), [PR #472](https://github.com/bounswe/bounswe2026group4/pull/472): tested notification service behavior, signal-based triggers, API endpoints, ownership checks, private-username handling, duplicate prevention, per-type notification preferences, and global mute behavior.

5. **Gamification tests** — [PR #528](https://github.com/bounswe/bounswe2026group4/pull/528), [PR #529](https://github.com/bounswe/bounswe2026group4/pull/529): tested point awarding/deduction, immutable point transaction logging, badge eligibility, registration badges, story/interaction integration, point history privacy, public badge catalog behavior, and inactive/nonexistent user responses.

6. **Moderation tests** — [PR #535](https://github.com/bounswe/bounswe2026group4/pull/535), [PR #537](https://github.com/bounswe/bounswe2026group4/pull/537): tested admin-only report listing/resolution, invalid report-status filters, permission failures, user banning, idempotent ban behavior, tag deletion, and story-tag cleanup behavior.

7. **Geo / radius filtering tests** — [PR #452](https://github.com/bounswe/bounswe2026group4/pull/452): tested latitude/longitude/radius validation, all-or-nothing geo parameter rules, bounding-box filtering, haversine distance checks, service-layer behavior, endpoint behavior, and combinations with existing story filters.

8. **Swagger / API documentation verification** — [PR #640](https://github.com/bounswe/bounswe2026group4/pull/640), [PR #643](https://github.com/bounswe/bounswe2026group4/pull/643), [PR #646](https://github.com/bounswe/bounswe2026group4/pull/646): verified Swagger UI, ReDoc, schema generation, JWT documentation, documented query parameters, multipart upload documentation, and production schema loading behavior behind nginx routing.

9. **Seed data validation** — [PR #588](https://github.com/bounswe/bounswe2026group4/pull/588), [PR #609](https://github.com/bounswe/bounswe2026group4/pull/609), [PR #615](https://github.com/bounswe/bounswe2026group4/pull/615): verified that `seed_data`, `seed_data --clear`, and `seed_data --clear --no-images` generated a usable demo dataset with users, profiles, follows, tags, stories, comments, likes, saves, points, and badges. I also checked that the personal/emotional story seed data produced realistic demo content and that duplicate personal-story comments were avoided after the fix.

#### Manual testing efforts

In addition to automated tests, I contributed to manual testing and documentation of test results for story-related user flows.

1. **Story creation manual test-case preparation**  
   I prepared manual test cases for the story creation flow. These test cases covered successful story creation as well as important input and validation scenarios such as required fields, historical time fields, location fields, tag assignment, media-related expectations, and frontend-backend response compatibility. The purpose was to make sure that the story submission flow could be tested consistently before the final demo.

2. **Story deletion manual test execution and documentation**  
   I executed the manual test case for story deletion and documented the observed results. This included checking that an authorized user could delete their own story, that the expected API response/status was returned, that the deleted story no longer appeared in story discovery flows, and that the behavior matched the expected owner/admin permission rules.

3. **Production/demo data validation**  
   I manually verified the seeded demo data on the deployed environment after running server-side seed commands. I checked that seeded users, stories, tags, comments, likes, saves, profile data, and gamification outputs appeared correctly and supported the planned demo scenario. I also helped refresh problematic seeded data, such as duplicated comments, without resetting the entire production database.

4. **Final demo flow verification**  
   I manually checked backend-supported flows used in the final demo, including story discovery, map/timeline-related story visibility, tag filtering, current-radius filtering, story saving/interaction states, profile story listing, and API documentation availability. These checks helped ensure that the backend behavior aligned with frontend expectations during the final release preparation.

### 7. Additional Information

In addition to feature implementation, I contributed to integration and final-release readiness by aligning backend responses with frontend needs, fixing production-only API documentation problems, preparing realistic demo data, and improving the consistency of backend API contracts. Several of my changes were driven by frontend integration feedback — for example, missing fields on story feed/timeline/comment responses, multiple-tag filtering, location-radius filtering, and exposing profile/story metadata in a frontend-friendly way.

I also handled production-oriented work near the final release that did not always surface as standalone feature PRs: server-side seeding and reseeding on the deployed environment, repairing duplicate or inconsistent seeded records in place, fixing Swagger/ReDoc routing behind nginx, updating environment example files, and documenting the seed-data refresh procedure for the demo server.