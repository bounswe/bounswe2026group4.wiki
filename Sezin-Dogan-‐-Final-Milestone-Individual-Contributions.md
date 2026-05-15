## Sezin Dogan (Frontend)

### 1. Responsibilities:

I served as a **Frontend Developer** during the Final Milestone, responsible for delivering user-facing features, UX improvements, and bug fixes across the web application. My work spanned the full frontend stack: authentication and onboarding flows, profile management, the tag system, advanced search and filtering (year, location, tags, sort, proximity), story submission enhancements (audio/video, EDTF temporal resolution, anonymization), bookmarks, reporting, the admin moderation panel, map and timeline UX improvements, and production build pipeline configuration.

Beyond feature implementation, I actively contributed to quality assurance by conducting manual testing across all major user flows and by creating detailed issue reports — covering UX friction points, missing backend fields, and edge-case bugs — to help the team maintain a high product standard before the final release. I also participated in code review, approving and requesting changes on a broad set of frontend PRs across authentication, notifications, gamification, map, and timeline work.

### 2. Main Contributions:

During this milestone I drove the frontend from MVP-level functionality to a complete, release-ready web application. My contributions spanned feature delivery, UX polish, accessibility, and production readiness.

- **Authentication and onboarding flow:** I improved the post-registration experience by implementing automatic login immediately after sign-up and adding a dedicated profile-completion page that collects name, photo, location, birth date, bio, and privacy preferences — removing friction from the onboarding funnel and aligning the web flow with the expected product behavior.

- **Profile management:** I built the inline profile edit page, giving users full control over their personal information, profile photo (with upload/delete and MIME/size validation), per-field privacy toggles, and username visibility. I restructured account management UX by moving Delete Profile and Reset Password to the profile page (consistent with the mobile experience), fixing a critical bug where a wrong-password error during account deletion produced a misleading success toast, and adding the correct error handling throughout.

- **Full tag system:** I implemented the complete tag feature end-to-end: a searchable, inline tag selector in the story submission form (max 3 tags, auto-slug creation, no duplicates), colored tag chips on story cards and detail pages with deterministic per-name coloring, and a dedicated `/tags/:slug` browse page with paginated story listings. I also added tag-based multi-select filtering across feed, map, and timeline views, wired through URL params for state persistence.

- **Advanced search and filter system:** I significantly expanded the search and filter capabilities. Improvements included: persisting filter state (year range, location, tags, sort order, proximity) in URL params so state survives navigation between feed, map, and timeline; fixing year-range UX (empty start state, spinner anchoring, auto-correction); adding clear visual result counts in both feed and map views; integrating Nominatim geocoding into the location filter so typing a place name resolves to a bounding box instead of a plain text string; adding a "Most Popular" sort option; and implementing proximity/radius filtering using the browser's Geolocation API with predefined distances matching mobile parity.

- **Audio/video media support:** I extended the story submission form to accept up to 3 videos and 3 audio files per story (in addition to images), and the story detail page to render native HTML5 video and audio players with graceful fallback text. Format/size hints are displayed per file type.

- **Bookmark feature:** I implemented the full bookmark system: save/unsave from story cards and the detail page, a Saved Stories tab on the user's own profile with paginated listing and immediate UI removal on un-bookmark, and auth-gated redirect to login for unauthenticated users.

- **Reporting feature:** I added a report button on stories and comments that opens a modal where users select a reason (spam, false content, harassment, privacy, explicit media, other). The implementation surfaces specific backend error envelopes for duplicate and self-report cases rather than a generic failure message.

- **EDTF temporal resolution:** I added a "Specific Date" option to the story submission time-type dropdown, backed by `toEDTF`/`toISO8601` utility helpers mirroring the backend's `temporal.py`, and updated structured-data output to derive ISO 8601 temporal coverage from the EDTF representation for Google Rich Results compatibility.

- **Profile anonymization:** I implemented the frontend username-privacy flow: a toggle in the edit profile form that saves `is_username_public` and immediately refreshes the auth context, an anonymous-default contributor visibility toggle in story submission, and Anonymous fallbacks throughout story cards and comment sections.

- **Published stories on public profile:** I replaced the placeholder on profile pages with a fully functional `PublishedStoriesTab` that fetches from the `GET /users/<id>/stories/` endpoint, renders stories via the shared `StoryCard` component, and supports pagination and error states.

- **Admin moderation panel:** I built the full admin panel at `/admin` — gated by user role — with four sections: Reports (with status filter and resolve/ban/remove-content workflow), Stories (search and remove with reason), Users (lookup and ban with confirmation), and Tags (list and delete). All destructive actions require confirmation modals. I also wrote comprehensive tests covering all service wrappers, route guards, and page behaviors.

- **Map and timeline UX improvements:** I fixed exact-date stories rendering blank dates in map pin popups by mapping `date_value`/`time_value` through `featureToStory`, redesigned the popup to match the story card layout (icons, preview text), added `+`/`−` zoom controls, and improved timeline card layout by removing duplicate temporal chips and the search bar that broke chronological ordering. I added a back-to-map button on the timeline when navigating from a map pin, and fixed bidirectional filter persistence between the timeline and other views.

- **Production build pipeline (VITE_SITE_URL):** I wired `VITE_SITE_URL` through the Docker build chain (Dockerfile ARG/ENV, docker-compose build args, `.env.example` files) so that Schema.org JSON-LD structured data embeds the correct deployment domain instead of always falling back to the hardcoded constant. I also updated `frontend/README.md` with the correct env vars, full route table, folder structure, services table, and E2E testing commands.

- **UX improvements and bug fixes:** I filed and fixed numerous UX and layout issues throughout the milestone, including navigation bar alignment, profile action row overflow, feed sort toggle clipping, and other layout regressions discovered during manual testing.

- **Manual testing and issue reporting:** As a frontend team member I conducted manual testing across all major user flows throughout the milestone and opened a significant number of issues covering UX improvements, missing backend fields, incorrect API behavior, and edge-case bugs — ensuring the product met the highest standards before the final release.

### 3. Significant Issues (Top 3 per category):

#### Code-Related:
[Issue #199](https://github.com/bounswe/bounswe2026group4/issues/199): Implemented the complete frontend tag system, one of the most substantial features of the final milestone. This covered a searchable tag input component with inline panel, auto-slug creation, max-3 enforcement, and duplicate prevention in the story submission form; deterministically colored `TagChip` components rendered on story cards and detail pages; a dedicated `/tags/:slug` browse page with paginated story feeds; and multi-tag filtering with removable chips persisted in URL state across feed, map, and timeline views.

[Issue #211](https://github.com/bounswe/bounswe2026group4/issues/211): Implemented the full admin moderation panel, one of the most complex frontend features of the final milestone. The panel is gated by user role and provides four fully functional sections — Reports (status filtering, resolve/ban/remove-content workflow), Stories (search and remove with required reason), Users (ID lookup and ban with confirmation), and Tags (list and delete) — each with paginated lists, loading/empty/error states, and confirmation modals on every destructive action.

[Issue #273](https://github.com/bounswe/bounswe2026group4/issues/273): Integrated Nominatim geocoding into the frontend location filter so users can search by place name (e.g. "Istanbul") and receive stories within the resolved geographic bounding box, rather than relying on a plain text string match. The implementation covers debounced autocomplete suggestions, locked-bbox state, URL persistence of bbox params, fallback to text search when Nominatim returns no result, and proper clearance when the location chip is removed. Also created a backend issue to proxy Nominatim from Django to ensure compliance with their policies.

#### Non-Code-Related:
[Issue #623](https://github.com/bounswe/bounswe2026group4/issues/623): Executed 7 out of the 8 manual acceptance tests across all major web application flows for the final milestone QA pass, documenting results and identifying discrepancies between expected and observed behavior that were then resolved before the final demo.

[Issue #366](https://github.com/bounswe/bounswe2026group4/issues/366): Contributed to the project retrospective documentation, reflecting on what went well, what could be improved, and lessons learned across the frontend development process during the Final Milestone.

[Issue #477](https://github.com/bounswe/bounswe2026group4/issues/477): Prepared the manual test case document for the Post Engagement feature (liking and commenting), covering prerequisites, step-by-step test instructions, expected results, and fields for result and note documentation, to support the team's structured QA process for the final release.


### 4. Pull Requests:

#### Created

**Authentication and registration**

- [PR #363](https://github.com/bounswe/bounswe2026group4/pull/363): Implemented automatic login after successful registration. After `register()` completes, `login()` is called transparently using `AuthContext`; the user lands on their intended destination (preserved through the protected-route → login → register chain) with a welcome toast. Falls back gracefully to `/login` with the destination preserved if auto-login fails.

- [PR #407](https://github.com/bounswe/bounswe2026group4/pull/407): Added a post-registration profile completion page at `/complete-profile`. Collects first name, last name, optional photo, location, birth date, and bio, along with per-field privacy toggles for all five profile attributes. Implemented 31 tests covering render, validation, photo upload, privacy settings, success/error flows, and the skip link.

**Profile management**

- [PR #450](https://github.com/bounswe/bounswe2026group4/pull/450): Built the full inline profile edit page. Added `EditProfileForm` with per-field visibility toggles, `PhotoUpload` with JPEG/PNG + 2 MB validation, and `VisibilityToggle` accessible switch component. Expanded `userService` with `getOwnProfile`, `updateProfile`, `uploadProfilePhoto`, and `removeProfilePhoto`. Updated `ProfilePage` to fetch own-profile data, display lock badges for private fields, render profile photos, and handle edit/view mode transitions.

- [PR #536](https://github.com/bounswe/bounswe2026group4/pull/536): Implemented frontend profile anonymization. Added a username-visibility toggle in `EditProfileForm` that saves `is_username_public`, refreshes `AuthContext` immediately, and shows contextual helper text. Added a contributor-visibility toggle in story submission that defaults to hidden when the user's profile is private. Applied `Anonymous` fallback throughout story cards and comment sections.

- [PR #596](https://github.com/bounswe/bounswe2026group4/pull/596): Replaced the profile page's story placeholder with a fully functional `PublishedStoriesTab` fetching from `GET /users/<id>/stories/`, with paginated story card rendering, loading/empty/error/404 states, and correct userId forwarding.

- [PR #638](https://github.com/bounswe/bounswe2026group4/pull/638): Fixed a UI bug where entering an incorrect password during account deletion closed the modal and showed a misleading "Profile updated successfully" toast. Decoupled `DeleteAccountDialog` from `EditProfileForm` by mounting it at the `ProfilePage` level, corrected error handling for HTTP 400 wrong-password responses, and moved Delete Profile and Reset Password buttons to the profile page for consistency with mobile UX.

**Search, filter, and discovery**

- [PR #408](https://github.com/bounswe/bounswe2026group4/pull/408): Improved year-filter UX (empty default, spinner anchoring to 1980/2026, max/min caps with auto-correction) and persisted search/filter state in URL params when switching between Feed and Map via the navbar according to the MVP Milestone feedback.

- [PR #424](https://github.com/bounswe/bounswe2026group4/pull/424): Added a search result status indicator in the Map View showing story count, singular/plural phrasing, a "no results" message, and a cap notice when results exceed 100 according to the MVP Milestone Feedback.

- [PR #471](https://github.com/bounswe/bounswe2026group4/pull/471): Added a "Most Popular" sort option to the feed as a compact toggle button, persisted via `sort_by` URL param, resetting pagination on sort change.

- [PR #507](https://github.com/bounswe/bounswe2026group4/pull/507): Implemented multi-tag filter with autocomplete in the filter panel, removable colored tag chips in the active-filters strip, tag state stored as comma-separated URL param, and full integration with feed, map, and timeline views.

- [PR #531](https://github.com/bounswe/bounswe2026group4/pull/531): Integrated Nominatim geocoding into the location filter. Added `geocodingService`, `useLocationSuggestions` hook (debounced, 400 ms, min 3 chars), and an autocomplete dropdown in `FilterPanel`. On selection, bbox params (`lat_min`, `lat_max`, `lng_min`, `lng_max`) are locked in and forwarded to feed, map, and search endpoints; text fallback applies when no geocoding result is found.

- [PR #577](https://github.com/bounswe/bounswe2026group4/pull/577): Added a Distance / proximity filter with five options (Anywhere, 500 m, 1 km, 10 km, 100 km). Uses `navigator.geolocation`, supports retry-on-denial UX, persists all three params (latitude, longitude, radius_km) in URL state, adds a removable "Within X" chip, and auto-zooms the map to a circle around the user when active.

**Story features**

- [PR #469](https://github.com/bounswe/bounswe2026group4/pull/469): Implemented the full tag system: `TagChip` (link or removable variant, deterministic color from tag name), `TagInput` (scrollable panel, inline slug creation, max 3, dedup), `TagPage` (`/tags/:slug` with paginated story grid), story card and detail page tag rendering, and updated submission form to send `tag_ids`.

- [PR #511](https://github.com/bounswe/bounswe2026group4/pull/511): Extended story submission to accept up to 3 videos (MP4/WebM, 50 MB) and 3 audio files (MP3/WAV/OGG, 10 MB), and the story detail page to render native HTML5 `<video>` and `<audio>` players with graceful fallback text, format hints, and preview state.

- [PR #526](https://github.com/bounswe/bounswe2026group4/pull/526): Implemented the full bookmark system: `bookmarkService`, optimistic-toggle `BookmarkButton` with error revert, `SavedStoriesTab` on own profile with paginated listing and immediate-removal on un-bookmark, bookmark button on `StoryDetailPage`, bookmark overlay on every `StoryCard`, and auth-gated redirect to `/login`.

- [PR #560](https://github.com/bounswe/bounswe2026group4/pull/560): Added EDTF temporal resolution to story submission: a "Specific Date" option with date + optional time inputs, `src/utils/edtf.js` with `toEDTF`/`toISO8601` helpers mirroring the backend `temporal.py`, `StructuredData` using the EDTF→ISO 8601 helper for `temporalCoverage`, and `formatTimePeriod` handling for `exact_date` display, ensuring the standards are followed.

- [PR #571](https://github.com/bounswe/bounswe2026group4/pull/571): Added a reporting feature for stories and comments: `ReportModal` with reason radio group, optional description for "Other", loading/submitted/error states, `reportService`, flag buttons on `CommentSection` and `StoryDetailPage`, and a reusable Radix-backed Dialog primitive. Surfaces specific backend errors (duplicate report, self-report) from the error envelope.

**UX fixes and layout corrections**

- [PR #613](https://github.com/bounswe/bounswe2026group4/pull/613): Timeline UX improvements: rewrote `getTimelineViaFallback` to always use `/stories/timeline/` (ensuring `photo_url` is present), fixed bidirectional filter persistence (timeline ↔ feed/map), removed duplicate temporal chips and the chronology-breaking search bar and moved `FilterPanel` inline with the page heading.

- [PR #616](https://github.com/bounswe/bounswe2026group4/pull/616): Map pin popup UX improvements: fixed blank date rendering for `exact_date` stories by mapping `date_value`/`time_value` through `featureToStory`, redesigned popup with `MapPin`/`Calendar` icons and story preview text aligned with `StoryCard` layout, and added custom `+`/`−` zoom controls replacing Leaflet's default.

- [PR #634](https://github.com/bounswe/bounswe2026group4/pull/634): Fixed navigation bar alignment — replaced the container wrapper with `w-full` so `ml-auto` correctly pushes the notification/profile group to the right edge, symmetric with the logo.

**DevOps and production readiness**

- [PR #647](https://github.com/bounswe/bounswe2026group4/pull/647): Wired `VITE_SITE_URL` through the Docker build chain so Schema.org JSON-LD structured data embeds the correct deployment domain. Added `ARG`/`ENV` in `nginx/Dockerfile`, `build.args` in `docker-compose.prod.yml` with safe fallback, and updated `.env.prod.example`, root `README.md`, and `frontend/README.md` with full env var documentation, route table, folder structure, services table, and E2E test commands.

#### Reviewed

- [PR #386](https://github.com/bounswe/bounswe2026group4/pull/386): Reviewed Schema.org JSON-LD emission on story detail and profile pages; approved after confirming structured-data correctness and fallback behavior.
- [PR #413](https://github.com/bounswe/bounswe2026group4/pull/413): Reviewed GeoJSON map layer integration via `L.geoJSON`, coordinate ordering, and feature rendering.
- [PR #414](https://github.com/bounswe/bounswe2026group4/pull/414): Reviewed follow/unfollow UI on user profile, including idempotency and own-profile guard behavior.
- [PR #517](https://github.com/bounswe/bounswe2026group4/pull/517) / [PR #518](https://github.com/bounswe/bounswe2026group4/pull/518) / [PR #520](https://github.com/bounswe/bounswe2026group4/pull/520): Reviewed email verification screen and forgot/reset password flows; requested changes on #518 (error handling and token blacklisting behavior) before approving the revised version.
- [PR #538](https://github.com/bounswe/bounswe2026group4/pull/538): Reviewed the timeline view page with time-window filter.
- [PR #545](https://github.com/bounswe/bounswe2026group4/pull/545): Reviewed notification panel, bell badge count, and notification preferences page.
- [PR #572](https://github.com/bounswe/bounswe2026group4/pull/572): Reviewed points total and badges display on profile; requested changes before approving.
- [PR #573](https://github.com/bounswe/bounswe2026group4/pull/573): Reviewed map auto-zoom and pin clustering implementation.
- [PR #575](https://github.com/bounswe/bounswe2026group4/pull/575): Reviewed map bbox-fitting with priority-over-markers logic.
- [PR #579](https://github.com/bounswe/bounswe2026group4/pull/579): Reviewed location search and autocomplete on the story submission map.
- [PR #583](https://github.com/bounswe/bounswe2026group4/pull/583): Reviewed account deletion with confirmation dialog; requested changes before approving.
- [PR #591](https://github.com/bounswe/bounswe2026group4/pull/591): Reviewed timeline mobile-parity filters and radio group keyboard navigation.
- [PR #599](https://github.com/bounswe/bounswe2026group4/pull/599): Reviewed "View Timeline" from map pin popup → nearby-timeline snake view; requested changes before approving.
- [PR #611](https://github.com/bounswe/bounswe2026group4/pull/611): Reviewed BC date support across story submission, filter panel, and display components.
- [PR #635](https://github.com/bounswe/bounswe2026group4/pull/635): Reviewed Playwright E2E test setup and core user-flow coverage.
- [PR #636](https://github.com/bounswe/bounswe2026group4/pull/636): Reviewed removal of the redundant Back button from the Timeline page.
- [PR #649](https://github.com/bounswe/bounswe2026group4/pull/649): Reviewed `.env.example` and `.env.prod.example` documentation updates for email and frontend URL configuration.
- [PR #651](https://github.com/bounswe/bounswe2026group4/pull/651): Reviewed UI overflow and layout regression fixes in profile and feed.

### 5. AI Transparency & Documentation

#### Tool summary

1. **Claude (Anthropic):** Used as my primary coding assistant throughout the milestone for implementing my frontend features — components, hooks, services, and tests. I always reviewed the generated code against the backend API contract and the existing codebase patterns before committing. Claude was also used during PR reviews: I shared the code changes with Claude to get a thorough code-level analysis, while I focused on manually testing the feature in the browser to verify correctness from a user perspective.

2. **Gemini (Google):** Used primarily for drafting detailed GitHub issues. When I discovered a bug or UX problem during manual testing, I used Gemini to help me write well-structured, reproducible issue reports with clear acceptance criteria — covering backend gaps (missing fields in API responses, incorrect privacy behavior), UX friction points (filter state loss, wrong-password toast), and layout regressions. Gemini was also occasionally used for git-related questions (rebase, conflict resolution) when I needed a quick reference.


#### Prompts


### 6. Individual Testing Efforts

I contributed to testing through automated unit tests shipped with every PR and hands-on manual testing of the live product throughout the milestone.

#### Automated testing

Every feature PR included comprehensive Vitest test suites. Representative automated testing contributions:

1. **Authentication and registration tests** — [PR #363](https://github.com/bounswe/bounswe2026group4/pull/363), [PR #407](https://github.com/bounswe/bounswe2026group4/pull/407): covered auto-login after registration, destination-preservation through the redirect chain, all auto-login failure branches, and 31 profile-completion tests (render, validation, photo upload, privacy toggles, success/error flows).

2. **Profile management tests** — [PR #450](https://github.com/bounswe/bounswe2026group4/pull/450), [PR #536](https://github.com/bounswe/bounswe2026group4/pull/536), [PR #596](https://github.com/bounswe/bounswe2026group4/pull/596), [PR #638](https://github.com/bounswe/bounswe2026group4/pull/638): covered field population, bio character counters, photo/date validation, visibility toggle payloads, `updateUser` propagation, anonymous fallback rendering, own-profile versus other-profile gating, and wrong-password / 400-error edge cases for account deletion.

3. **Tag system tests** — [PR #469](https://github.com/bounswe/bounswe2026group4/pull/469), [PR #507](https://github.com/bounswe/bounswe2026group4/pull/507): covered `toSlug`/`getTagColorClass` utilities, panel open/close/filter/create/select/limit behaviors, chip removal, URL param parsing, multi-select remove, Clear All, and filter badge count.

4. **Search, filter, and geocoding tests** — [PR #408](https://github.com/bounswe/bounswe2026group4/pull/408), [PR #424](https://github.com/bounswe/bounswe2026group4/pull/424), [PR #471](https://github.com/bounswe/bounswe2026group4/pull/471), [PR #531](https://github.com/bounswe/bounswe2026group4/pull/531), [PR #577](https://github.com/bounswe/bounswe2026group4/pull/577): covered year spinner anchoring, filter persistence across navigation, count display (singular/plural, cap), sort toggle and URL-param initialization, geocoding service (empty/short query, missing bbox, bad coords, HTTP errors), debounce hooks, bbox URL params, denied/unavailable geolocation permission flows, retry-on-reclick, `Within X` chip formatting, and map auto-zoom to proximity circle.

5. **Story feature tests** — [PR #511](https://github.com/bounswe/bounswe2026group4/pull/511), [PR #526](https://github.com/bounswe/bounswe2026group4/pull/526), [PR #560](https://github.com/bounswe/bounswe2026group4/pull/560), [PR #571](https://github.com/bounswe/bounswe2026group4/pull/571): covered multi-file validation (type, size, per-type cap), video/audio player rendering and fallback, bookmark optimistic toggle and error revert, SavedStoriesTab pagination and un-bookmark removal, EDTF utility functions and all five EDTF form variants, exact-date form submission, `StructuredData` `temporalCoverage` derivation, and ReportModal (19 tests: reason selection, "other" textarea, submit args, duplicate/self-report errors, cancel-while-submitting, clearing error on reason change).

6. **Map and timeline UX tests** — [PR #613](https://github.com/bounswe/bounswe2026group4/pull/613), [PR #616](https://github.com/bounswe/bounswe2026group4/pull/616): covered timeline fallback endpoint, client-side filter assertions, back-to-map button presence/absence, bidirectional AppLayout filter persistence, all `time_type` variants in popup (including BC and `exact_date` blank-date regression fix), icon presence, preview text, zoom button render and click behavior.

7. **Admin panel tests** — [PR #600](https://github.com/bounswe/bounswe2026group4/pull/600): covered all 11 `adminService` wrappers, route guard behavior (unauthenticated redirect, non-admin block, admin pass-through), and all four admin page flows (Reports: filter/resolve/ban; Stories: search/reason-required/remove; Users: lookup/404/ban; Tags: load/search/remove). All 1070 tests passed at submission.

#### Manual testing

Throughout the milestone I manually tested all major user flows on the running application and filed issues for every bug, UX friction point, missing field, or unexpected behavior I discovered. This included:

1. **End-to-end user flows** — registration and auto-login, profile completion, profile edit (including photo upload, privacy toggles, username visibility), story submission (all time types, media, tags, contributor visibility), story detail, liking, commenting, bookmarking, reporting, and account deletion.

2. **Search and filter combinations** — year range, text search, location (both text and geocoded bbox), tag filter (single and multi), sort order, and proximity radius; verifying that state persisted correctly across Feed, Map, and Timeline views.

3. **Map view** — pin popup rendering for all time types, search result indicators, zoom controls, bbox fitting priority, and proximity-circle auto-zoom.

4. **Admin panel** — report listing and resolution, story removal, user lookup and ban, tag deletion, all confirmation modals, and pagination behavior.

5. **Issue reporting** — created a large number of UX improvement and backend bug issues based on manual testing observations, ensuring the team had actionable, well-documented tickets to address before the final demo.

### 7. Additional Information

In addition to feature implementation and testing, I contributed to cross-team integration quality by actively reviewing frontend pull requests and requesting changes where API contract mismatches, error handling gaps, or UX inconsistencies with the mobile implementation were found. Several of my own contributions were also driven by discoveries during manual testing — for example, the exact-date blank popup bug, navigation bar alignment regressions, the misleading delete-account toast, and the VITE_SITE_URL build-pipeline gap — which led directly to targeted bug-fix PRs. My focus throughout the milestone was on ensuring the product worked correctly end-to-end as a user would experience it, not just as tested in isolation.

I actively contributed to the UI design of the web application, giving feedback both on the PRs I reviewed and on mobile implementations. In some cases I requested major design changes (especially in the timeline feature) as the implementations were not compliant with the design we had in mind.

Towards the end of the milestone, I also contributed to the DevOps team. I updated .env.example and README files of the frontend, during which I noticed an environment variable was missing from our production environment and it was only working due to a hardcoded fallback. To ensure smooth testing for our TAs I updated the docker-compose and nginx Dockerfile to provide the correct instructions. After this I also reviewed a DevOps PR, ensuring our Final Release was ready for production. 