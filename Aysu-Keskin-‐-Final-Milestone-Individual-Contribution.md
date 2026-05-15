## Aysu Keskin [Backend/DevOps]

## 1. Responsibilities:

I worked primarily as a **Backend Developer** in the final milestone phase, while also contributing to **DevOps, production readiness, deployment support, and demo data preparation**. My responsibilities focused on implementing and improving backend API functionality for story discovery, user profiles, interactions, tags, notifications, gamification, moderation, API documentation, and production-related fixes.

In addition to backend feature development, I helped prepare the system for the final demo by working on realistic demo data generation and production seeding. I ran and coordinated multiple server-side commands on the deployed environment to seed the database, refresh demo data, fix duplicated or inconsistent seeded records, and verify that the production dataset supported the planned demo flow. I was also involved in reviewing backend and DevOps-related pull requests, resolving integration issues between backend, frontend, and deployment needs, and ensuring that the deployed application was ready for final presentation.

## 2. Main Contributions:

During this milestone, I delivered multiple backend, DevOps, and production-readiness improvements that expanded the system from core MVP functionality into a more complete final-release platform.

My main contributions include implementing and improving:

* Story discovery endpoints such as feed, search, map, timeline-related response fixes, current-location radius filtering, tag filtering, and multiple-tag filtering.
* User/profile features such as self-profile management, profile photo upload/deletion, account deletion, profile privacy fixes, public user story listing, and profile identity visibility fields.
* Interaction and social features such as comments, comment privacy/ownership fixes, tag assignment, notifications, notification preferences, and story-tag synchronization.
* Gamification features including points, badges, point transactions, badge catalog, user badge listing, and related endpoints.
* Moderation/admin features such as report listing/resolution, user banning, and tag deletion.
* Demo-readiness and data generation work, including implementing realistic seed data, adding personal/emotional demo stories, fixing duplicate seed comments, and preparing a production-ready dataset for the final demo.
* Production seeding and data maintenance tasks, including running multiple server-side Docker/Django commands on the deployed environment to clear or refresh selected records, reseed demo content, verify that seeded users/stories/comments/interactions were correctly generated, and resolve data inconsistencies without resetting the entire production database.
* API documentation and production documentation fixes, including Swagger/OpenAPI setup, Swagger/ReDoc production fixes, environment documentation updates, and production configuration alignment.
* DevOps and deployment-support work, including helping verify production behavior, aligning environment example files with actual deployment needs, documenting production commands, and supporting final-release readiness across backend, Docker, nginx, and live API documentation flows.


### 3. Significant Issues (Top 3 per category):

#### Code-Related:

* [[Issue #387](https://github.com/bounswe/bounswe2026group4/issues/387)](https://github.com/bounswe/bounswe2026group4/issues/387): Added current-location radius filtering support to story discovery endpoints. This enabled feed, map, and search results to be filtered by latitude, longitude, and radius using validated geographic parameters.
* [[Issue #515](https://github.com/bounswe/bounswe2026group4/issues/515)](https://github.com/bounswe/bounswe2026group4/issues/515): Implemented the core points and badges gamification system, including point transactions, badge eligibility logic, and integration with story/interactions/authentication flows.
* [[Issue #641](https://github.com/bounswe/bounswe2026group4/issues/641)](https://github.com/bounswe/bounswe2026group4/issues/641): Added Swagger/OpenAPI documentation infrastructure for the final API documentation, including schema generation, Swagger UI, ReDoc, JWT documentation, and endpoint annotations.

#### Non-Code-Related:

* [[Issue #581](https://github.com/bounswe/bounswe2026group4/issues/581)](https://github.com/bounswe/bounswe2026group4/issues/581): Prepared realistic demo/test data strategy through the `seed_data` command, covering users, profiles, stories, tags, comments, likes, saves, points, badges, and media.
* [[Issue #601](https://github.com/bounswe/bounswe2026group4/issues/601)](https://github.com/bounswe/bounswe2026group4/issues/601): Extended seed data with more personal and emotional story content to make the final demo environment feel more realistic and community-oriented.
* [[Issue #648](https://github.com/bounswe/bounswe2026group4/issues/648)](https://github.com/bounswe/bounswe2026group4/issues/648): Updated `.env.example`, `.env.prod.example`, and README documentation to keep setup/deployment configuration aligned with the current project state.

### 4. Pull Requests:

#### Backend feature and bug-fix PRs I created:

* [[PR #222](https://github.com/bounswe/bounswe2026group4/pull/222)](https://github.com/bounswe/bounswe2026group4/pull/222): Implemented comment creation and deletion endpoints for stories.
* [[PR #236](https://github.com/bounswe/bounswe2026group4/pull/236)](https://github.com/bounswe/bounswe2026group4/pull/236): Implemented the story feed endpoint with pagination, filtering, service logic, serializers, and tests. Also resolved merge conflicts caused by overlapping story-module changes.
* [[PR #237](https://github.com/bounswe/bounswe2026group4/pull/237)](https://github.com/bounswe/bounswe2026group4/pull/237): Implemented the story search endpoint with required query validation, case-insensitive search, pagination, and tests.
* [[PR #259](https://github.com/bounswe/bounswe2026group4/pull/259)](https://github.com/bounswe/bounswe2026group4/pull/259): Added authenticated `GET /users/me/` and `PATCH /users/me/` self-profile management endpoints.
* [[PR #261](https://github.com/bounswe/bounswe2026group4/pull/261)](https://github.com/bounswe/bounswe2026group4/pull/261): Added the initial story map endpoint with lightweight map response structure and tests.
* [[PR #270](https://github.com/bounswe/bounswe2026group4/pull/270)](https://github.com/bounswe/bounswe2026group4/pull/270): Added `contributor_name` to story serialization and optimized related user fetching.
* [[PR #271](https://github.com/bounswe/bounswe2026group4/pull/271)](https://github.com/bounswe/bounswe2026group4/pull/271): Fixed story detail media response by adding nested media items and authenticated user interaction flags.
* [[PR #321](https://github.com/bounswe/bounswe2026group4/pull/321)](https://github.com/bounswe/bounswe2026group4/pull/321): Added story deletion support through `DELETE /stories/<pk>/`.
* [[PR #345](https://github.com/bounswe/bounswe2026group4/pull/345)](https://github.com/bounswe/bounswe2026group4/pull/345): Added JWT token refresh endpoint and refresh-token tests.
* [[PR #364](https://github.com/bounswe/bounswe2026group4/pull/364)](https://github.com/bounswe/bounswe2026group4/pull/364): Fixed search endpoint so search and feed-style filters can be used together.
* [[PR #396](https://github.com/bounswe/bounswe2026group4/pull/396)](https://github.com/bounswe/bounswe2026group4/pull/396): Fixed comment privacy by hiding `author_username` when the author’s username is private.
* [[PR #398](https://github.com/bounswe/bounswe2026group4/pull/398)](https://github.com/bounswe/bounswe2026group4/pull/398): Added first name, last name, and name visibility support to user profiles.
* [[PR #409](https://github.com/bounswe/bounswe2026group4/pull/409)](https://github.com/bounswe/bounswe2026group4/pull/409): Implemented profile photo upload and deletion endpoints with MIME/type/size validation.
* [[PR #410](https://github.com/bounswe/bounswe2026group4/pull/410)](https://github.com/bounswe/bounswe2026group4/pull/410): Refactored the map endpoint into RFC 7946-compliant GeoJSON.
* [[PR #419](https://github.com/bounswe/bounswe2026group4/pull/419)](https://github.com/bounswe/bounswe2026group4/pull/419): Added account deletion support with password confirmation, hard delete, soft delete, and refresh-token blacklisting.
* [[PR #428](https://github.com/bounswe/bounswe2026group4/pull/428)](https://github.com/bounswe/bounswe2026group4/pull/428): Fixed hard account deletion cleanup for comments and story media files.
* [[PR #431](https://github.com/bounswe/bounswe2026group4/pull/431)](https://github.com/bounswe/bounswe2026group4/pull/431): Implemented tag listing, creation, filtering, and admin deletion endpoints.
* [[PR #439](https://github.com/bounswe/bounswe2026group4/pull/439)](https://github.com/bounswe/bounswe2026group4/pull/439): Added story-tag assignment support on story create/update and synchronized `story_count`.
* [[PR #440](https://github.com/bounswe/bounswe2026group4/pull/440)](https://github.com/bounswe/bounswe2026group4/pull/440): Added tag filtering to feed, map, and search endpoints.
* [[PR #448](https://github.com/bounswe/bounswe2026group4/pull/448)](https://github.com/bounswe/bounswe2026group4/pull/448): Reverted an accidentally merged bookmark endpoint branch to restore the intended `main` state.
* [[PR #452](https://github.com/bounswe/bounswe2026group4/pull/452)](https://github.com/bounswe/bounswe2026group4/pull/452): Added current-location radius filtering using bounding-box prefiltering and haversine distance checks.
* [[PR #454](https://github.com/bounswe/bounswe2026group4/pull/454)](https://github.com/bounswe/bounswe2026group4/pull/454): Implemented notification triggers and notification management endpoints.
* [[PR #466](https://github.com/bounswe/bounswe2026group4/pull/466)](https://github.com/bounswe/bounswe2026group4/pull/466): Added exact date and optional time support for story time representation.
* [[PR #472](https://github.com/bounswe/bounswe2026group4/pull/472)](https://github.com/bounswe/bounswe2026group4/pull/472): Implemented notification preferences with global mute and per-type settings.
* [[PR #510](https://github.com/bounswe/bounswe2026group4/pull/510)](https://github.com/bounswe/bounswe2026group4/pull/510): Added multiple tag filtering with AND logic across feed, map, and search endpoints.
* [[PR #512](https://github.com/bounswe/bounswe2026group4/pull/512)](https://github.com/bounswe/bounswe2026group4/pull/512): Fixed story feed/search responses to include tags and avoid extra tag queries.
* [[PR #528](https://github.com/bounswe/bounswe2026group4/pull/528)](https://github.com/bounswe/bounswe2026group4/pull/528): Implemented the core points and badges gamification system.
* [[PR #529](https://github.com/bounswe/bounswe2026group4/pull/529)](https://github.com/bounswe/bounswe2026group4/pull/529): Added read-only gamification endpoints for points, badges, point history, and badge catalog.
* [[PR #535](https://github.com/bounswe/bounswe2026group4/pull/535)](https://github.com/bounswe/bounswe2026group4/pull/535): Implemented admin report listing and report resolution endpoints.
* [[PR #537](https://github.com/bounswe/bounswe2026group4/pull/537)](https://github.com/bounswe/bounswe2026group4/pull/537): Added admin user ban and admin tag deletion endpoints.
* [[PR #542](https://github.com/bounswe/bounswe2026group4/pull/542)](https://github.com/bounswe/bounswe2026group4/pull/542): Added public paginated endpoint for listing a user’s published stories.
* [[PR #546](https://github.com/bounswe/bounswe2026group4/pull/546)](https://github.com/bounswe/bounswe2026group4/pull/546): Added `is_own_comment` to comment responses so frontend can identify comment ownership even when usernames are hidden.
* [[PR #588](https://github.com/bounswe/bounswe2026group4/pull/588)](https://github.com/bounswe/bounswe2026group4/pull/588): Added realistic demo seed data command and updated development CORS ports.
* [[PR #604](https://github.com/bounswe/bounswe2026group4/pull/604)](https://github.com/bounswe/bounswe2026group4/pull/604): Added `location_name` to story timeline responses.
* [[PR #609](https://github.com/bounswe/bounswe2026group4/pull/609)](https://github.com/bounswe/bounswe2026group4/pull/609): Added personal and emotional seed stories for the final demo.
* [[PR #615](https://github.com/bounswe/bounswe2026group4/pull/615)](https://github.com/bounswe/bounswe2026group4/pull/615): Fixed duplicate seeded comments by sampling story-specific comments more cleanly.
* [[PR #619](https://github.com/bounswe/bounswe2026group4/pull/619)](https://github.com/bounswe/bounswe2026group4/pull/619): Fixed timeline filtering behavior for BC/negative year boundaries.
* [[PR #640](https://github.com/bounswe/bounswe2026group4/pull/640)](https://github.com/bounswe/bounswe2026group4/pull/640): Added Swagger UI, ReDoc, OpenAPI schema generation, and enriched API documentation.
* [[PR #643](https://github.com/bounswe/bounswe2026group4/pull/643)](https://github.com/bounswe/bounswe2026group4/pull/643): Fixed Swagger/ReDoc production URL prefix mismatch behind nginx.
* [[PR #646](https://github.com/bounswe/bounswe2026group4/pull/646)](https://github.com/bounswe/bounswe2026group4/pull/646): Forced JSON schema rendering for Swagger/ReDoc to fix deployed documentation rendering.
* [[PR #649](https://github.com/bounswe/bounswe2026group4/pull/649)](https://github.com/bounswe/bounswe2026group4/pull/649): Updated environment example files and README documentation for local and production email/frontend configuration.

#### Pull requests I reviewed or contributed to through review:

* [[PR #647](https://github.com/bounswe/bounswe2026group4/pull/647)](https://github.com/bounswe/bounswe2026group4/pull/647): Reviewed Docker/Vite site URL build argument and related production/frontend documentation updates.
* [[PR #606](https://github.com/bounswe/bounswe2026group4/pull/606)](https://github.com/bounswe/bounswe2026group4/pull/606): Reviewed timeline tag/proximity filtering changes.
* [[PR #549](https://github.com/bounswe/bounswe2026group4/pull/549)](https://github.com/bounswe/bounswe2026group4/pull/549): Reviewed production geocoding/email reliability fixes.
* [[PR #540](https://github.com/bounswe/bounswe2026group4/pull/540)](https://github.com/bounswe/bounswe2026group4/pull/540): Reviewed Django-based Nominatim geocoding proxy implementation.
* [[PR #524](https://github.com/bounswe/bounswe2026group4/pull/524)](https://github.com/bounswe/bounswe2026group4/pull/524): Reviewed report submission endpoint.
* [[PR #521](https://github.com/bounswe/bounswe2026group4/pull/521)](https://github.com/bounswe/bounswe2026group4/pull/521): Reviewed transactional email, password reset, and email verification flow.
* [[PR #453](https://github.com/bounswe/bounswe2026group4/pull/453)](https://github.com/bounswe/bounswe2026group4/pull/453): Reviewed story timeline endpoint implementation and helped ensure endpoint behavior matched the expected timeline-specific structure.
* [[PR #434](https://github.com/bounswe/bounswe2026group4/pull/434)](https://github.com/bounswe/bounswe2026group4/pull/434): Reviewed security-related work including CSP, rate limiting, and Argon2 password hashing.

### 5. AI Transparency & Documentation:

#### Tool summary:

1. TBD

#### Prompts:

TBD

### 6. Individual Testing Efforts:

I added and maintained automated tests across serializer, service, view/API, model, signal, utility, and integration-level flows. My testing work mainly focused on ensuring that each backend change was covered not only by happy-path tests, but also by permission, validation, privacy, and edge-case tests.

Representative testing efforts include:

1. [[Comment endpoint tests, PR #222](https://github.com/bounswe/bounswe2026group4/pull/222)](https://github.com/bounswe/bounswe2026group4/pull/222): Added tests for comment creation, deletion, invalid content, authentication, ownership, and missing resources.
2. [[Feed/search/map endpoint tests, PR #236](https://github.com/bounswe/bounswe2026group4/pull/236)](https://github.com/bounswe/bounswe2026group4/pull/236), [[PR #237](https://github.com/bounswe/bounswe2026group4/pull/237)](https://github.com/bounswe/bounswe2026group4/pull/237), [[PR #261](https://github.com/bounswe/bounswe2026group4/pull/261)](https://github.com/bounswe/bounswe2026group4/pull/261): Added serializer, service, and view tests for filtering, pagination, public access, published-only visibility, and invalid query parameters.
3. [[Profile and account tests, PR #259](https://github.com/bounswe/bounswe2026group4/pull/259)](https://github.com/bounswe/bounswe2026group4/pull/259), [[PR #409](https://github.com/bounswe/bounswe2026group4/pull/409)](https://github.com/bounswe/bounswe2026group4/pull/409), [[PR #419](https://github.com/bounswe/bounswe2026group4/pull/419)](https://github.com/bounswe/bounswe2026group4/pull/419): Added tests for self-profile retrieval/update, protected field updates, profile photo validation, upload/delete behavior, account deletion, soft/hard delete, and token blacklisting.
4. [[Tag and story-tag tests, PR #431](https://github.com/bounswe/bounswe2026group4/pull/431)](https://github.com/bounswe/bounswe2026group4/pull/431), [[PR #439](https://github.com/bounswe/bounswe2026group4/pull/439)](https://github.com/bounswe/bounswe2026group4/pull/439), [[PR #440](https://github.com/bounswe/bounswe2026group4/pull/440)](https://github.com/bounswe/bounswe2026group4/pull/440), [[PR #510](https://github.com/bounswe/bounswe2026group4/pull/510)](https://github.com/bounswe/bounswe2026group4/pull/510): Added tests for tag normalization, idempotent creation, admin-only deletion, story tag assignment, max-3-tag validation, duplicate tag rejection, `story_count` synchronization, and AND-based multiple tag filtering.
5. [[Notification tests, PR #454](https://github.com/bounswe/bounswe2026group4/pull/454)](https://github.com/bounswe/bounswe2026group4/pull/454), [[PR #472](https://github.com/bounswe/bounswe2026group4/pull/472)](https://github.com/bounswe/bounswe2026group4/pull/472): Added tests for notification services, signals, API endpoints, ownership checks, private username handling, duplicate prevention, notification preferences, and global mute behavior.
6. [[Gamification tests, PR #528](https://github.com/bounswe/bounswe2026group4/pull/528)](https://github.com/bounswe/bounswe2026group4/pull/528), [[PR #529](https://github.com/bounswe/bounswe2026group4/pull/529)](https://github.com/bounswe/bounswe2026group4/pull/529): Added tests for point awarding/deduction, point transaction logging, badge eligibility, registration badges, story/interaction integration, point history privacy, and badge catalog endpoints.
7. [[Moderation tests, PR #535](https://github.com/bounswe/bounswe2026group4/pull/535)](https://github.com/bounswe/bounswe2026group4/pull/535), [[PR #537](https://github.com/bounswe/bounswe2026group4/pull/537)](https://github.com/bounswe/bounswe2026group4/pull/537): Added tests for admin-only report listing/resolution, user banning, tag deletion, permission failures, invalid filters, missing resources, and cleanup behavior.
8. [[Geo/radius filtering tests, PR #452](https://github.com/bounswe/bounswe2026group4/pull/452)](https://github.com/bounswe/bounswe2026group4/pull/452): Added serializer, service, view, and direct utility tests for latitude/longitude/radius validation, bounding-box filtering, haversine distance checks, and combined filters.
9. [[Swagger/API documentation verification, PR #640](https://github.com/bounswe/bounswe2026group4/pull/640)](https://github.com/bounswe/bounswe2026group4/pull/640), [[PR #643](https://github.com/bounswe/bounswe2026group4/pull/643)](https://github.com/bounswe/bounswe2026group4/pull/643), [[PR #646](https://github.com/bounswe/bounswe2026group4/pull/646)](https://github.com/bounswe/bounswe2026group4/pull/646): Verified Swagger UI, ReDoc, schema generation, JWT documentation, documented query parameters, and production schema loading behavior.
10. [[Seed data validation, PR #588](https://github.com/bounswe/bounswe2026group4/pull/588)](https://github.com/bounswe/bounswe2026group4/pull/588), [[PR #609](https://github.com/bounswe/bounswe2026group4/pull/609)](https://github.com/bounswe/bounswe2026group4/pull/609), [[PR #615](https://github.com/bounswe/bounswe2026group4/pull/615)](https://github.com/bounswe/bounswe2026group4/pull/615): Tested and verified that `seed_data`, `seed_data --clear`, and `seed_data --clear --no-images` produce usable demo data and avoid duplicate personal-story comments.

### 7. Additional Information:

In addition to feature implementation, I contributed to integration and final-release readiness by aligning backend responses with frontend needs, fixing production-only API documentation problems, preparing realistic demo data, and improving the consistency of backend API contracts. Several of my changes were driven by frontend integration feedback, such as adding missing fields to story feed/timeline/comment responses, adding multiple tag filters, supporting location radius filtering, and exposing profile/story metadata in a frontend-friendly way.

I also handled production-oriented fixes near the final release, especially around Swagger/ReDoc routing behind nginx, environment documentation, and seed data refresh instructions for the demo server.