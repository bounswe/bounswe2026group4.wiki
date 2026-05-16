# Final Milestone Report of CMPE 354 Spring 2026

**Group Number:** 4
 
## 1. Meeting Notes
 
- [Meeting Notes](https://github.com/bounswe/bounswe2026group4/wiki/Meetings)
---
 
## 2. Project Documentation
 
- [SRS](https://github.com/bounswe/bounswe2026group4/wiki/Requirements)
- **Final Design:** 
   - [Use Case Diagram](https://github.com/bounswe/bounswe2026group4/wiki/Use-Case-Diagram)
   - [Class Diagram](https://github.com/bounswe/bounswe2026group4/wiki/Class-Diagram)
   - [Sequence Diagrams](https://github.com/bounswe/bounswe2026group4/wiki/Sequence-Diagrams)
- [Deployed Web App](https://storymap.page)
- **Mobile Release:** [GitHub Release](https://github.com/bounswe/bounswe2026group4/releases/tag/final-milestone)
---
 
## 3. Project Review
 
### Executive Summary

## 3.1 Project Status

Local History Story Map has reached its final milestone as a deployable, full-stack platform for discovering, sharing, and interacting with location-based historical stories. The final product includes a Django REST Framework backend, a React/Vite web client, and an Expo React Native mobile client, all organized around the same core user journey: users can explore stories through a feed, interactive map, timeline, and search; authenticated users can submit stories with temporal and location metadata, add media, interact with stories through likes, comments, and bookmarks, follow other users, manage their profiles, and receive notifications. The platform also includes moderation/reporting flows, predefined and custom tagging, geocoding support, gamification through points and badges, email verification, password reset, and admin-facing moderation capabilities.

The project is in a release-ready state. The final code is merged into `main`, the `final-milestone` tag points to the final release commit, and the production deployment is configured through Docker Compose, nginx, MySQL, Gunicorn, and environment-based settings. Automated quality checks cover the backend test suite, frontend linting, frontend unit tests, frontend end-to-end tests, mobile type checking, and mobile tests. The repository also includes production documentation, local setup instructions, seed data support, API documentation through Swagger UI/ReDoc, and a GitHub Actions workflow for generating the Android APK. Overall, the team completed the core product scope and stabilized the project for final evaluation and demonstration.

## 3.2 Status of Deliverables

The final release deliverables are substantially complete and aligned with the final milestone requirements. The software release is available from the `final-milestone` tag on the main branch, and the repository contains the backend, frontend, mobile, infrastructure, CI, deployment, and documentation files needed to build and run the system. The live web application is configured around `https://storymap.page`, while the backend exposes machine-readable and browsable API documentation through the schema, Swagger UI, and ReDoc endpoints.

The finalized project documentation is being consolidated in the wiki as the single entry point for the final milestone. The final SRS and final design documentation should link to the updated requirements, UML class diagrams, use case diagrams, and sequence diagrams. The project review section summarizes the final status, deliverable readiness, release notes, process improvements, demo reflections, and lessons learned. The teamwork and contribution sections should trace each member's merged work to issues, pull requests, documentation, and implementation artifacts, while the requirements status section should mark the implemented, tested, documented, and deployed requirements as completed. API endpoint documentation and sample usage scenarios are supported by the final backend routes and OpenAPI documentation. The individual reports and meeting notes complete the remaining non-code deliverables and should be committed to the wiki/repository rather than linked only from external sources.

## 3.3 Final Release Notes

The final release is identified by the `final-milestone` Git tag on commit `244a8d8`, dated 12 May 2026. This release brings together the production web application, backend API, mobile client, deployment configuration, and automated test pipelines. It includes the final story lifecycle features, map/feed/timeline discovery flows, story search and filtering, media upload support, authentication and email verification, profile management, follow relationships, comments, likes, bookmarks, notifications, reporting/moderation, tags, gamification, geocoding, and API documentation.

Compared with earlier milestones, the final release focuses on product completion, integration, and stabilization. API documentation was expanded and corrected, production URL/schema behavior was aligned with nginx routing, environment configuration examples were clarified, frontend presentation issues were fixed, and the mobile APK workflow was documented for release artifact generation. Known operational requirements remain environment-dependent: production secrets, database credentials, email settings, domain-specific URLs, SSL certificates, and map/geocoding configuration must be provided through the deployment environment. With those values configured, the release can be deployed using the provided Docker Compose production setup and verified through the existing CI workflows and documented manual flows.

## 3.4 Process Improvements

During the final milestone, the team improved its workflow by focusing more strongly on integration, consistency, and cross-platform behavior. Instead of treating the web and mobile clients as separate experiences, we began comparing equivalent flows side by side, especially for timeline, filtering, profile, badge, and story preview features.

One important process improvement was identifying feature inconsistencies through focused subgroup meetings. For example, the mobile team reviewed the timeline and filter behavior in detail and decided that timeline-only controls such as `Choose a time window` should be moved into the shared Filters flow. This helped us make the mobile experience more consistent with the web filter page and reduced duplicated UI logic.

We also improved our issue discovery process by testing user journeys after navigation transitions. The distance/proximity filter issue on web, where the selected distance filter was not previewed after navigating to the timeline and returning, showed the importance of checking not only isolated features but also complete user flows.

Another improvement was better alignment between frontend, mobile, and backend capabilities. The mobile team identified that location search should use the backend geocoding API instead of direct Nominatim requests, since the backend already provides cached geocoding endpoints. Similarly, the `With image` filter was planned for the mobile filter flow because the backend timeline endpoint already supported the `has_image=true` query parameter.
Finally, the team became more deliberate about regression testing. The final discussions emphasized adding or updating tests for timeline filters, BC year ranges, distance filter previews, badge icons, profile UI, and backend-based mobile location search. This reflects a shift from only implementing visible features toward preserving behavior across future changes.

## 3.5 Final Milestone Demo Reflections

The final milestone demo showed that the core product idea was understandable and engaging. The instructor appeared attentive during the introduction, especially while the platform flow, following, saving, and tag filtering features were presented. The storytelling aspect of the project also created positive engagement, as seen during the story about the lounge cats at Boğaziçi University.

The mobile story submission flow was received well. The instructor paid particular attention to the gamification features and took notes when the badge system was explained. This indicated that the reward system helped make the platform feel more complete and motivating for users.

During the web demonstration, the timeline and map-based story viewing features initially received neutral observation, but interest increased when concrete stories were shown on the map. The sheep-related story was especially effective because it demonstrated how location-based storytelling can make historical and local narratives more vivid.

The search and filtering section appeared to be one of the most important parts of the demo. The instructor took extensive notes while filtering and search capabilities were shown, suggesting that discoverability and exploration were central strengths of the platform. Questions about time-based search, radius filtering, tag-based filtering, viewing stories by account, likes, notifications, and following users also showed that the demo successfully communicated the interactive nature of the system.

The user profile section was also received positively. The instructor appeared satisfied during this part of the presentation, which supported our view that profile pages, badges, saved stories, and follow relationships helped complete the social layer of the application.

Overall, the demo confirmed that the project had reached a coherent final state. The platform was not only a place to submit stories, but also a system for discovering, filtering, interacting with, and following local historical narratives across web and mobile.

## 3.6 What Could Have Been Done Differently

Although the final product reached a strong state, several areas could have been handled earlier or more systematically.

First, filter behavior across web and mobile could have been aligned sooner. Some mobile timeline controls, such as the standalone time-window section, were implemented separately from the shared filter flow. Moving time filters, image filters, location filters, tags, proximity, and year range controls into a consistent filter model earlier would have reduced later UI and logic adjustments.

Second, BC date and year range support could have been planned more deeply at the requirements and data-modeling stage. Since the project deals with historical stories, negative years and flexible time periods are important. Supporting BC dates across backend queries, web filters, and mobile inputs required careful coordination, and this could have been prioritized earlier.

Third, we could have tested navigation-based filter persistence more thoroughly. The web issue where the distance/proximity filter was not previewed after navigating to the timeline and returning showed that some bugs only appear in full user journeys, not in isolated page testing.

Fourth, backend service reuse could have been enforced more consistently. Mobile location search initially depended on direct Nominatim requests, even though backend geocoding and suggestion endpoints were already available. Routing mobile search through the backend earlier would have improved consistency, caching, and maintainability.

Fifth, visual consistency between platforms could have received more attention before the final milestone. Badge icons, profile layout, mobile story previews, and timeline labels all benefited from final polish, but these details could have been reviewed earlier using shared design references from the frontend.

Finally, regression tests could have been added earlier for cross-platform features such as timeline filtering, image filtering, proximity filtering, tag filtering, BC year ranges, profile badges, and geocoding. Adding these tests throughout implementation would have reduced the amount of final-stage manual verification needed before the demo.


---
 
## 4. Progress Based on Teamwork
 
## 4.1 Team Contribution Summary

| Team Member | Subgroup | Contributions (Summary) | Major PRs / Issues |
|---|---|---|---|
| Oğuz Semih Arık | Mobile | Auth state management, story detail, feed/search/filters, saved stories, EDTF date submission, profile points and badges display, toast UX improvements | [#257](https://github.com/bounswe/bounswe2026group4/pull/257), [#504](https://github.com/bounswe/bounswe2026group4/pull/504), [#505](https://github.com/bounswe/bounswe2026group4/pull/505), [#569](https://github.com/bounswe/bounswe2026group4/pull/569) |
| Ömer Faruk Çelik | Frontend | Frontend codebase bootstrap, auth layer (email verification, forgot/reset password, token refresh), interactive map (GeoJSON, clustering, bbox zoom, location search, nearby-timeline), timeline page, notification panel, gamification display, account deletion, BC date support, Playwright E2E test setup | [#538](https://github.com/bounswe/bounswe2026group4/pull/538), [#545](https://github.com/bounswe/bounswe2026group4/pull/545), [#573](https://github.com/bounswe/bounswe2026group4/pull/573), [#599](https://github.com/bounswe/bounswe2026group4/pull/599), [#635](https://github.com/bounswe/bounswe2026group4/pull/635) |
| Sezin Doğan | Frontend | Auto-login after registration, post-registration profile completion, inline profile editing, tag system (TagChip/TagInput/TagPage), audio/video upload, bookmark system, EDTF temporal resolution, profile anonymization, reporting feature, admin moderation panel, map pin UX, Docker production build | [#450](https://github.com/bounswe/bounswe2026group4/pull/450), [#469](https://github.com/bounswe/bounswe2026group4/pull/469), [#531](https://github.com/bounswe/bounswe2026group4/pull/531), [#600](https://github.com/bounswe/bounswe2026group4/pull/600), [#647](https://github.com/bounswe/bounswe2026group4/pull/647) |
| Ahmet Çağdaş Girit | Backend | Lat/lng coordinates in feed and map endpoints, sort-by-like-count for feed and search | [#340](https://github.com/bounswe/bounswe2026group4/pull/340), [#430](https://github.com/bounswe/bounswe2026group4/pull/430), [#497](https://github.com/bounswe/bounswe2026group4/pull/497) |
| Mert Eren Kaplan | Mobile | Mobile map, registration, profile edit and deletion, search/filter, admin moderation, email verification, proximity and tag filters, badges, timeline view updates, CI checks | [#292](https://github.com/bounswe/bounswe2026group4/pull/292), [#584](https://github.com/bounswe/bounswe2026group4/pull/584), [#621](https://github.com/bounswe/bounswe2026group4/pull/621), [#628](https://github.com/bounswe/bounswe2026group4/pull/628) |
| Aysu Keskin | Backend / DevOps | Gamification system (points and badges), notification triggers and endpoints, notification preferences, admin endpoints (ban user, delete tag, report review), tag assignment and filtering, current location radius filtering, story seeding and demo data, Swagger/OpenAPI documentation, public stories endpoint | [#454](https://github.com/bounswe/bounswe2026group4/pull/454), [#528](https://github.com/bounswe/bounswe2026group4/pull/528), [#535](https://github.com/bounswe/bounswe2026group4/pull/535), [#588](https://github.com/bounswe/bounswe2026group4/pull/588), [#640](https://github.com/bounswe/bounswe2026group4/pull/640) |
| Kemal Mahmutoğulları | Backend / DevOps | Production deployment (Docker, nginx, CD pipeline), transactional email service, password reset and email verification backend, timeline endpoint, Nominatim geocoding proxy, follow/unfollow endpoints, bookmark endpoints, EDTF temporal fields, security hardening (CSP, rate limiting, Argon2), automated test report generation, CI/CD configuration | [#304](https://github.com/bounswe/bounswe2026group4/pull/304), [#453](https://github.com/bounswe/bounswe2026group4/pull/453), [#521](https://github.com/bounswe/bounswe2026group4/pull/521), [#540](https://github.com/bounswe/bounswe2026group4/pull/540), [#434](https://github.com/bounswe/bounswe2026group4/pull/434) |
| Osman Yusuf Tosun | Mobile | Mobile timeline view, core tag system and tag filtering, mixed media story submission and playback, profile follow flows, reporting flow, forgot/reset password, map pin view-timeline action, proximity filters, auto-zoom | [#500](https://github.com/bounswe/bounswe2026group4/pull/500), [#509](https://github.com/bounswe/bounswe2026group4/pull/509), [#527](https://github.com/bounswe/bounswe2026group4/pull/527), [#530](https://github.com/bounswe/bounswe2026group4/pull/530) |

 
### 4.2 Status of Requirements
 
#### Completed:

**1.1 User Roles:**
- 1.1.1 Unregistered Users (Guests): 1.1.1.1–1.1.1.8 (view map/feed/story/metadata, search locations, filter stories, register, read-only restrictions).
- 1.1.2 Registered Users: 1.1.2.1–1.1.2.11 (login/logout, create/edit stories, like/comment/save/remove interactions, report, profile management, account deletion with story anonymization).
- 1.1.3 Admins: 1.1.3.1–1.1.3.7 (review reports, remove stories and comments, ban users, manage tags, mark report resolutions).

**1.2 Authentication and Profile Management:**
- 1.2.1 Login/Registration: 1.2.1.1–1.2.1.7, 1.2.1.9–1.2.1.10 (unique email and username, password criteria, email verification, login, logout, password reset, error messaging).
- 1.2.2 User Profile Management: 1.2.2.1–1.2.2.5 (profile photo, location, birth date, bio, per-field privacy, username visibility on stories, saved stories).
- 1.2.3 Public Profile Display: 1.2.3.1–1.2.3.2 (public profile page with privacy-filtered fields, contributor identity display on stories).

**1.3 Story Display Features:**
- 1.3.1 Map View: 1.3.1.1-1.3.1.8 (location selection, place name requirement, story pins, preview on click, zoom/pan, open story from map, filter-aware updates).
- 1.3.2 Feed View: 1.3.2.1–1.3.2.2, 1.3.2.4–1.3.2.5 (story cards with all required fields, sort by recent/popular, pagination).
- 1.3.3 Story Page: 1.3.3.1–1.3.3.6 (dedicated story page, full narrative, metadata, embedded multimedia, playable media, report option).
- 1.3.4 Timeline Feature: 1.3.4.1–1.3.4.4 (timeline view, filter by year/range/period, location context, navigate to story page).
- 1.3.5 Search and Filtering: 1.3.5.2–1.3.5.11 (filter by time/location/tags, radius filter with geolocation permission and denial handling, combine filters, consistent updates across views, clear/reset filters).
- 1.3.6 Tags: 1.3.6.1–1.3.6.5 (predefined and user-created tags, max 3 per story, no duplicates, lowercase-dash format, clickable tag filter).

**1.4 Story Submission and Content Management:**
- 1.4.1 Story Submission: 1.4.1.1–1.4.1.4 (required fields enforced, flexible time resolution, tags, stories from non-profile locations).
- 1.4.2 Media Upload and Management: 1.4.2.1–1.4.2.4 (image/audio/video uploads, multiple media types per story, file type and size validation, media linked to story record).
- 1.4.3 Story Lifecycle and Visibility: 1.4.3.1-1.4.3.3 (moderation reason preserved on removal).

**1.5 Reporting and Moderation:**
- 1.5.1 Reporting: 1.5.1.1–1.5.1.3 (reason required on report, full reason categories, reports stored for admin review).

**1.6 Notifications:**
- 1.6.1 Notification Events: 1.6.1.1–1.6.1.6 (notify on new comment, like, moderation action, story removal, report resolved, badge earned).
- 1.6.2 Notification Delivery: 1.6.2.1–1.6.2.3 (notification panel, unread indicator, per-type preferences and global mute).
- 1.6.3 Notification Management: 1.6.3.1–1.6.3.2 (notifications stored per user, displayed in reverse chronological order).

**1.7 Reward and Gamification System:**
- 1.7.1 Points System: 1.7.1.1–1.7.1.4 (50 pts for publishing, 2/4/3 pts per like/comment/save, deductions on rescission or removal, cumulative total maintained).
- 1.7.2 Badges and Achievements: 1.7.2.1–1.7.2.3 (badge for registration, badges at 1/3/5/10/50 stories, badges at 50/100/200/500/1000 pts).

**2.1 Performance:** 2.1.1–2.1.3 (2s response time for common actions, 2s for search/filter, 100 concurrent users) — indexes and async patterns in place; requires load testing.

**2.2 Usability:** 2.2.1–2.2.3 (consistent interface across views, form validation messages, confirmation before irreversible actions) — shared component library and validation implemented; requires UX review.

**2.3 Reliability:** 2.3.1–2.3.3 (no data loss on submission, meaningful error messages, story–media consistency) — transactional patterns and error handling in place; requires failure-scenario testing.

**2.4 Security & Privacy:** 2.4.1–2.4.6 (HTTPS, password hashing, role-based authorization, minimal data collection, privacy preferences enforced, geolocation requires permission).

**2.5 Compatibility:** 2.5.1–2.5.2 (Chrome/Firefox/Edge support, responsive desktop and mobile layouts) — responsive CSS implemented; requires cross-browser and device testing.


#### In Progress

**1.1.3.8** Admin platform-wide moderation rules: Admin tools for banning, removing content, and managing tags are complete, but a dedicated interface for configuring platform-wide policies is not implemented.

**1.3.2.3** Feed filter preservation on back-navigation: Back-navigation returns to the originating path via `locationState.from`; active parameters don't persist.

**1.3.2.6** Default feed to user's profile location: Location-based filtering exists in the backend; but the default feed simply displays all stories.

**1.3.5.1** Search by narrative text and tags: Title and location name search are confirmed. Narrative text search is not in the current service (a FULLTEXT index over title + narrative + location_name exists in the DB but is unused). Tag search is available only as a filter parameter, not via the text query field.


#### Not Started

**1.2.1.8** Change password while logged in: Only email-based password reset (1.2.1.9) is implemented. A "change password" flow requiring the current password has not been implemented.


### 4.3 API Endpoints
 
**API endpoints are documented with complex usage scenarios, and the Swagger API documentation can be accessed through the following link:**
[API Endpoints](https://github.com/bounswe/bounswe2026group4/wiki/API-Endpoints)
 
### 4.4 User Interface / User Experience
 
[User Interface/User Experience Report](https://github.com/bounswe/bounswe2026group4/wiki/UI-UX-Report)

### 4.5 Utilized Standards

**Summary**

- **JSON-LD 1.1** was used to provide machine-readable structured data on story detail and public profile pages.
- **Content Security Policy (CSP) Level 2/3** was applied through the production web server configuration to restrict allowed resource sources.
- **WAI-ARIA / WCAG-oriented accessibility practices** were applied in interactive frontend controls to improve keyboard accessibility and semantic navigation.
- **Additional interoperability standard:** **GeoJSON / RFC 7946** was used for standardized map data exchange between backend and frontend. Although GeoJSON is not a W3C standard, it was included because it is directly relevant to the project’s map-based story discovery feature.

**Deep Dive**

**Standard:** JSON-LD 1.1

- Evidence: [Issue #375](https://github.com/bounswe/bounswe2026group4/issues/375), [PR #386](https://github.com/bounswe/bounswe2026group4/pull/386)
- Reasoning: The frontend implements a reusable `StructuredData` component that emits `<script type="application/ld+json">` blocks on story detail and public profile pages. Story pages are represented with structured article data, while public profile pages are represented with person data. The implementation maps project fields such as title, narrative, author, location, tags, media, and interaction counts into machine-readable structured data, fulfilling JSON-LD’s purpose of embedding linked data in web pages.

**Standard:** Content Security Policy Level 2/3

- Evidence: [Issue #388](https://github.com/bounswe/bounswe2026group4/issues/388), [PR #434](https://github.com/bounswe/bounswe2026group4/pull/434)
- Reasoning: The production `nginx/nginx.conf` configuration adds a `Content-Security-Policy-Report-Only` header with directives such as `default-src`, `script-src`, `style-src`, `img-src`, `font-src`, `connect-src`, and `frame-ancestors`. This follows the CSP model by explicitly defining which resource sources are allowed, helping reduce risks such as script injection and clickjacking while keeping the policy observable in report-only mode.

**Standard:** WAI-ARIA / WCAG-oriented Accessibility Practices

- Evidence: [Issue #543](https://github.com/bounswe/bounswe2026group4/issues/543), [PR #591](https://github.com/bounswe/bounswe2026group4/pull/591)
- Reasoning: The frontend timeline filters implement accessible radio-group behavior with roving tabindex and keyboard navigation. Users can move through the controls with arrow keys, and `Home` / `End` keys jump to the first or last option. This aligns with WAI-ARIA authoring practices and WCAG’s intent that interactive controls should be operable through the keyboard and expose meaningful semantics to assistive technologies.

**Standard:** GeoJSON / RFC 7946 *(additional non-W3C interoperability standard)*

- Evidence: [Issue #379](https://github.com/bounswe/bounswe2026group4/issues/379), [PR #410](https://github.com/bounswe/bounswe2026group4/pull/410), [Issue #376](https://github.com/bounswe/bounswe2026group4/issues/376), [PR #413](https://github.com/bounswe/bounswe2026group4/pull/413)
- Reasoning: The backend map endpoint returns stories as a GeoJSON `FeatureCollection`, where each story is a `Feature` with `Point` geometry and coordinates in `[longitude, latitude]` order. The frontend consumes this standardized response in the map view instead of relying on a custom pin format. This improves interoperability between backend and frontend map components and makes the map data format compatible with established geospatial tooling.
### 4.6 Testing & Quality Assurance

> Full analysis: [Testing & Quality Assurance — Final Deliverable](https://github.com/bounswe/bounswe2026group4/wiki/Testing-&-Quality-Assurance-%E2%80%90-Final-Deliverable)

**Test Execution Reports**

| Layer | HTML Report | JUnit XML |
|-------|-------------|-----------|
| 🐍 Backend API (1,689 passed / 0 failed) | [📄 HTML](https://htmlpreview.github.io/?https://raw.githubusercontent.com/wiki/bounswe/bounswe2026group4/Backend-Generated-Unit-Test-Reports.html) · [Wiki](https://github.com/bounswe/bounswe2026group4/wiki/Backend-Generated-Unit-Test-Reports) | [backend-junit.xml](https://github.com/bounswe/bounswe2026group4/blob/main/reports/backend-junit.xml) |
| ⚛️ Web Application (1,141 passed / 0 failed) | [📄 HTML](https://htmlpreview.github.io/?https://raw.githubusercontent.com/wiki/bounswe/bounswe2026group4/Frontend-Generated-Unit-Test-Reports.html) · [Wiki](https://github.com/bounswe/bounswe2026group4/wiki/Frontend-Generated-Unit-Test-Reports) | [frontend-junit.xml](https://github.com/bounswe/bounswe2026group4/blob/main/reports/frontend-junit.xml) |
| 📱 Mobile Application (416 passed / 0 failed) | [📄 HTML](https://htmlpreview.github.io/?https://raw.githubusercontent.com/wiki/bounswe/bounswe2026group4/Mobile-Generated-Unit-Test-Reports.html) · [Wiki](https://github.com/bounswe/bounswe2026group4/wiki/Mobile-Generated-Unit-Test-Reports) | [mobile-junit.xml](https://github.com/bounswe/bounswe2026group4/blob/main/reports/mobile-junit.xml) |

**New Test Evidence**

- **Integration Tests:** [Backend test suites](https://github.com/bounswe/bounswe2026group4/tree/main/backend/apps) — timeline filters, tags, reports, notifications, gamification, geocoding, email flows
- **End-to-end (E2E) Tests:** [Playwright specs](https://github.com/bounswe/bounswe2026group4/tree/main/frontend/e2e) — auth, map, timeline, story submission, BC date rendering
- **UI/UX Tests:** [Frontend](https://github.com/bounswe/bounswe2026group4/tree/main/frontend/src) · [Mobile](https://github.com/bounswe/bounswe2026group4/tree/main/mobile/src) — component, screen, and navigation tests

**Impact Analysis**

- **Coverage:** Tags/filtering, email auth, gamification, moderation, and mobile screen parity are all fully covered. See [detailed coverage section](https://github.com/bounswe/bounswe2026group4/wiki/Testing-&-Quality-Assurance-%E2%80%90-Final-Deliverable#31-coverage).
- **Bug Detection:**
  1. [#602 — Timeline rejected tag/proximity filters](https://github.com/bounswe/bounswe2026group4/issues/602) — `TimelineQuerySerializer` missing fields caused silent fallback and missing images.
  2. [#617 — 500 error on BC year boundary dates](https://github.com/bounswe/bounswe2026group4/issues/617) — MySQL `YEAR()` cannot handle negative years; caught and locked in by regression tests.
- **Readiness:** 3,246 tests across all layers, all green on CI. Every late-breaking bug has a regression test. Gating CI blocks every merge into `main`.

### 4.7 Demo Reflections & Notes
 
**Notes Taken During the Demo**
 
[Final Demo Notes](https://github.com/bounswe/bounswe2026group4/wiki/Observer-notes-from-Final-presentation)
 
**Reflections**
 
[Final Demo Reflections](https://github.com/bounswe/bounswe2026group4/wiki/Final-Milestone-Demo-Reflections)
 
---
 
## 5. Individual Contributions
 
| # | Name | Subgroup | Contribution Link |
|---|------|----------|-------------------|
| 1 | Oguz Semih Arik | Mobile | [Individual Contribution Final](https://github.com/bounswe/bounswe2026group4/wiki/O%C4%9Fuz-Semih-Ar%C4%B1k-%E2%80%90-Final-Milestone-Individual-Contribution) |
| 2 | Omer Faruk Celik | Frontend | [Individual Contribution Final](https://github.com/bounswe/bounswe2026group4/wiki/%C3%96mer-Faruk-%C3%87elik-%E2%80%90-Final-Milestone-Individual-Contributions) |
| 3 | Sezin Doğan | Frontend | [Individual Contribution Final](https://github.com/bounswe/bounswe2026group4/wiki/Sezin-Dogan-%E2%80%90-Final-Milestone-Individual-Contributions) |
| 4 | Ahmet Cagdas Girit | Backend | [Individual Contribution Final](https://github.com/bounswe/bounswe2026group4/wiki/AHMET-%C3%87A%C4%9EDA%C5%9E-G%C4%B0R%C4%B0T-%E2%80%90-Final-Milestone-Individual-Contributions) |
| 5 | Mert Eren Kaplan | Mobile | [Individual Contribution Final](https://github.com/bounswe/bounswe2026group4/wiki/MERT-EREN-KAPLAN-%E2%80%90-Final-Milestone-Individual-Contributions) |
| 6 | Aysu Keskin | Backend, Dev-Ops | [Individual Contribution Final](https://github.com/bounswe/bounswe2026group4/wiki/Aysu-Keskin-%E2%80%90-Final-Milestone-Individual-Contribution) |
| 7 | Kemal Mahmutogullari | Dev-Ops, Backend | [Indiviudal Contributions Final](https://github.com/bounswe/bounswe2026group4/wiki/Kemal-Mahmuto%C4%9Fullar%C4%B1-%E2%80%90-Final-Milestone-Individual-Contributions) |
| 8 | Osman Yusuf Tosun |  Mobile | [Indiviudal Contributions Final](https://github.com/bounswe/bounswe2026group4/wiki/Osman-Yusuf-Tosun-%E2%80%90-Final-Milestone-Individual-Contributions)|

