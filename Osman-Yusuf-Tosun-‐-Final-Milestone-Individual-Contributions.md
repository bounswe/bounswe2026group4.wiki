# Osman Yusuf Tosun — Final Milestone Mobile Contributions

## Overview

Osman Yusuf Tosun served as a core **Mobile Developer** and documentation contributor throughout the term. He authored **27 merged pull requests**, created or managed **49 GitHub issues**, reviewed **27 teammate pull requests**, and made **87 wiki commits**. His work shaped the mobile application from early foundations such as login, feed, story submission, story interaction, and APK delivery to final milestone features including timeline discovery, mixed media support, tag filtering, reporting, map-to-timeline navigation, password reset, and mobile map/profile/filter stabilization.

The detailed pull request list below focuses on the most substantial feature, infrastructure, and cross-cutting mobile PRs. Smaller bug-fix PRs are summarized as stabilization work rather than listed individually.

---

## Key Responsibilities

As a mobile developer, Osman was responsible for major mobile app flows and cross-cutting reliability work: authentication screens, refresh-token behavior, post-registration profile completion, forgot/reset password, feed and story detail interactions, story submission, mixed media upload/playback, tag-based filtering, reporting stories and comments, GeoJSON map integration, Android APK release workflow, WebView map fallback, mobile timeline browsing, map-pin-to-timeline proximity filtering, profile follow flows, and mobile UI/UX bug fixes.

He also contributed heavily to project documentation, meeting notes, requirements analysis, QA documentation, and wiki organization.

---

## Main Contributions

### Feature Implementation

- **Mobile app foundations** — contributed to the initial repository/mobile structure, mobile UI shell, shared mobile components, and release-oriented project setup.
- **Authentication and onboarding** — implemented the mobile login screen, fixed refresh-token handling, restored auto-login after registration, built post-registration profile completion, and added forgot/reset password flows.
- **Story discovery and interaction** — built the mobile feed, story submission flow, like/comment support, tag display/filtering, and reporting flow for stories and comments.
- **Mixed media support** — added mobile image/audio/video attachment support for story submission and playback in story detail, including client-side validation and Expo media integrations.
- **Map and timeline** — moved the mobile map to the backend GeoJSON contract, added the timeline discovery screen, and implemented the `View Timeline` action from map pins/clusters using proximity filters.
- **Search and filtering** — implemented tag-aware filtering/search behavior, active proximity-location display, map/timeline filter context preservation, and fixes for stale or duplicate filter summaries.
- **Profile and social flows** — implemented follow/unfollow flows, follower/following lists, profile count handling, and fixes for own-profile birth date and follow-count edge cases.
- **Release infrastructure** — added the Android APK build workflow, artifact/release attachment support, and mobile WebView map fallback for release builds.
- **Final stabilization** — fixed mobile feed spacing, submission-form validation scrolling, map pull-to-refresh gesture conflicts, selected timeline pin state, stale proximity filters, and duplicate active-filter summaries.

---

## Pull Requests Created

### Authentication & Onboarding

- [#255](https://github.com/bounswe/bounswe2026group4/pull/255) — Mobile login page
- [#348](https://github.com/bounswe/bounswe2026group4/pull/348) — Refresh-token fix to prevent unintended mobile logout
- [#436](https://github.com/bounswe/bounswe2026group4/pull/436) — Post-registration profile completion flow
- [#578](https://github.com/bounswe/bounswe2026group4/pull/578) — Forgot-password and reset-password flows

### Story, Feed, Tags & Interaction

- [#293](https://github.com/bounswe/bounswe2026group4/pull/293) — Mobile story submission flow
- [#306](https://github.com/bounswe/bounswe2026group4/pull/306) — Mobile feed view
- [#312](https://github.com/bounswe/bounswe2026group4/pull/312) — Like and comment features
- [#500](https://github.com/bounswe/bounswe2026group4/pull/500) — Mixed media story submission and playback
- [#509](https://github.com/bounswe/bounswe2026group4/pull/509) — Core tag system and tag filtering
- [#580](https://github.com/bounswe/bounswe2026group4/pull/580) — Reporting flow for stories and comments

### Map, Timeline & Filtering

- [#331](https://github.com/bounswe/bounswe2026group4/pull/331) — Android APK workflow and WebView-based map fallback
- [#435](https://github.com/bounswe/bounswe2026group4/pull/435) — Consume GeoJSON FeatureCollection in mobile map
- [#527](https://github.com/bounswe/bounswe2026group4/pull/527) — Mobile timeline view
- [#530](https://github.com/bounswe/bounswe2026group4/pull/530) — Map pin `View Timeline` action
- [#595](https://github.com/bounswe/bounswe2026group4/pull/595) — Stabilize map-pin proximity filters

### Profile & Social

- [#473](https://github.com/bounswe/bounswe2026group4/pull/473) — Mobile profile follow/unfollow flows

---

## Issue Management

Created or managed **49 issues**, including mobile feature planning, bug triage, and documentation work. Notable issues include:

[#120](https://github.com/bounswe/bounswe2026group4/issues/120),
[#164](https://github.com/bounswe/bounswe2026group4/issues/164),
[#169](https://github.com/bounswe/bounswe2026group4/issues/169),
[#175](https://github.com/bounswe/bounswe2026group4/issues/175),
[#330](https://github.com/bounswe/bounswe2026group4/issues/330),
[#347](https://github.com/bounswe/bounswe2026group4/issues/347),
[#377](https://github.com/bounswe/bounswe2026group4/issues/377),
[#390](https://github.com/bounswe/bounswe2026group4/issues/390),
[#491](https://github.com/bounswe/bounswe2026group4/issues/491),
[#508](https://github.com/bounswe/bounswe2026group4/issues/508),
[#592](https://github.com/bounswe/bounswe2026group4/issues/592),
[#594](https://github.com/bounswe/bounswe2026group4/issues/594),
and [#597](https://github.com/bounswe/bounswe2026group4/issues/597).

These issues covered mobile login, feed, story submission, like/comment interaction, APK delivery, token refresh, GeoJSON map support, profile follow flows, auto-zoom/location search, tag filtering, and final stabilization bugs around timeline/map filter state.

---

## Code Review Participation

Reviewed **27 pull requests** from teammates, covering mobile auth, map, profile, saved stories, search/filtering, EDTF submission, moderation, public profiles, bookmarks, and CI fixes.

Reviewed PRs include:
[#257](https://github.com/bounswe/bounswe2026group4/pull/257),
[#295](https://github.com/bounswe/bounswe2026group4/pull/295),
[#308](https://github.com/bounswe/bounswe2026group4/pull/308),
[#311](https://github.com/bounswe/bounswe2026group4/pull/311),
[#315](https://github.com/bounswe/bounswe2026group4/pull/315),
[#319](https://github.com/bounswe/bounswe2026group4/pull/319),
[#327](https://github.com/bounswe/bounswe2026group4/pull/327),
[#333](https://github.com/bounswe/bounswe2026group4/pull/333),
[#337](https://github.com/bounswe/bounswe2026group4/pull/337),
[#383](https://github.com/bounswe/bounswe2026group4/pull/383),
[#417](https://github.com/bounswe/bounswe2026group4/pull/417),
[#418](https://github.com/bounswe/bounswe2026group4/pull/418),
[#426](https://github.com/bounswe/bounswe2026group4/pull/426),
[#427](https://github.com/bounswe/bounswe2026group4/pull/427),
[#447](https://github.com/bounswe/bounswe2026group4/pull/447),
[#455](https://github.com/bounswe/bounswe2026group4/pull/455),
[#474](https://github.com/bounswe/bounswe2026group4/pull/474),
[#498](https://github.com/bounswe/bounswe2026group4/pull/498),
[#499](https://github.com/bounswe/bounswe2026group4/pull/499),
[#502](https://github.com/bounswe/bounswe2026group4/pull/502),
[#504](https://github.com/bounswe/bounswe2026group4/pull/504),
[#505](https://github.com/bounswe/bounswe2026group4/pull/505),
[#519](https://github.com/bounswe/bounswe2026group4/pull/519),
[#570](https://github.com/bounswe/bounswe2026group4/pull/570),
[#584](https://github.com/bounswe/bounswe2026group4/pull/584),
and [#586](https://github.com/bounswe/bounswe2026group4/pull/586).

---

## Testing Efforts

### Automated Testing

Added and maintained Jest / React Native Testing Library coverage for mobile timeline, map, profile, story submission, story detail, reports, tags, authentication, and navigation flows.

Tested areas include:

- Auth service behavior, login, token refresh, forgot/reset password, and profile-triggered password reset
- Feed rendering, pagination/infinite scroll, story card rendering, and navigation to story detail
- Story submission validation, media upload validation, image/audio/video handling, and invalid-field scrolling
- Story detail interactions including likes, comments, comment deletion, and mixed media playback
- Tag filtering, tag chip rendering, tag-aware feed/search behavior, and shared filter state
- Timeline mapper/source behavior, period filters, timeline cards, navigation, loading/empty/error states, and infinite scrolling
- Map GeoJSON mapping, selected map pin state, proximity filtering, and map-to-timeline navigation
- Profile follow/unfollow flows, follower/following lists, follow-state persistence, and own-profile display edge cases
- Reporting service and report modal behavior for stories and comments

Major PRs were verified with commands such as:

- `npm --prefix mobile run typecheck`
- `npm --prefix mobile test -- --runInBand`
- Targeted Jest runs for changed screens, services, mappers, and navigation tests

### Manual Testing

Performed manual mobile testing through Expo/device workflows for:

- Login/logout and session persistence
- Story submission and story detail navigation
- Image/audio/video picking and playback
- Tag filtering and search behavior
- Timeline browsing and timeline filter behavior
- Map gestures, map pins, and map-to-timeline flow
- Reporting behavior for authenticated users, guests, and own-content restrictions
- Profile follow/unfollow behavior and follower/following modal usability
- APK build and deployment configuration against the deployed backend API

---

## Wiki & Documentation Contributions

Made **87 wiki commits**, including early wiki setup, sidebar maintenance, personal page/template creation, requirements updates, scenario documentation, use-case and sequence diagrams, weekly meeting notes, mobile team meeting notes, lab reports, milestone pages, the MVP individual contribution page, requirements coverage assessment, and the edit-profile acceptance test document.

Key documentation contributions include:

- Wiki home and sidebar setup
- Personal page and reusable personal-page template
- Weekly meeting template and meeting note structure
- Lab Reports 1–10 updates
- Requirements updates and requirements coverage assessment
- Scenario documentation for unregistered users and feed behavior
- Use-case and sequence diagrams
- Mobile team meeting notes
- MVP milestone and individual contribution documentation
- Edit Profile acceptance test documentation
- Final milestone planning and mobile task documentation

---

## AI Tool Usage

**OpenAI Codex:** Primary AI coding assistant throughout the mobile development process. I used Codex for repository exploration, issue analysis, implementation planning, feature scaffolding, debugging, test generation, PR preparation, and documentation drafting. All AI-generated code and text were manually reviewed against the backend API contracts, existing frontend behavior, mobile app architecture, project requirements, and acceptance criteria before committing.

### Representative Prompt Log

A sample of prompts from Codex sessions, illustrating the range of tasks it was used for:

**1. Mobile Timeline Implementation — 2026-05-02** *(Feature Implementation)*

> "I want you to do issue 190. First check the wiki for the relevant information about timeline to get an idea about UI and features. Then implement the feature with a consistent UI and high user experience. Use similar features from already existing mobile applications as reference points. Only change the mobile. Necessary backend code should already exist. Use your time to get a concrete plan that does not disturb consistency of the whole app."

**2. Mobile Timeline Execution Plan — 2026-05-02** *(Feature Implementation / Planning)*

> "Please implement this plan: build the mobile Timeline as the third main discovery surface beside Map and Feed, based on issue #190 and the wiki Timeline, Search and Filtering, and Usability requirements. Replace the existing Timeline placeholders with real domain, mapper, service, repository, UI, and tests. Use the existing backend `GET /stories/timeline/` endpoint; no backend or frontend changes."

**3. Mixed Media Story Submission — 2026-05-01** *(Feature Implementation)*

> "Do issue 197 for mobile, keep a consistent UI and good UX. Also when visibility is picked as off, it is different from when the username is private. If visibility is off, users should not be able to go to that user's profile. Story detail should be able to show audio or video as well."

**4. Mixed Media UX Refinement — 2026-05-01** *(UX Iteration / Bug Fix)*

> "The audio and video player is very small; it should be more visible during submission and story detail. If you need it, use a free external API. I need the UX to be similar to modern apps. Video seems fine now, but I cannot go to any point I want on audio. It should be movable like video."

**5. Mobile Tag System and Filtering — 2026-04-30** *(Feature Implementation)*

> "I need you to do issue 205. UI should be consistent with the current app and also consider UX. At the end, explain to me how you did the search for narrative. Do not change the backend; look at backend issues if it is possible right now. Continue the tag system by looking at the `feat/frontend-tag-system` branch to see how they implemented it."

**6. Mobile Feed View — 2026-04-02** *(Feature Implementation)*

> "I need to implement the feed view. First scan through backend and frontend to understand how the feed view should look, since the mobile UI should be similar to frontend. Then complete this issue. Do not change backend or frontend code. The feed should support story cards, pagination or infinite scroll, sorting, loading state, empty state, API service, responsive layout, and unit tests."

**7. Mobile Story Submission — 2026-04-02** *(Feature Implementation)*

> "Now I need to implement story creation. The feature is implemented in the frontend first, so look through the frontend and backend code to understand the feature since it needs to be the same flow and similar visuals. Build the story creation screen for mobile with protected access, form fields, map-based location picker, time information, tags, image upload, client-side validation, and API submission."

**8. Like and Comment Features — 2026-04-03** *(Feature Implementation)*

> "Now I need to add the like and comment features to mobile. First check backend, frontend, and mobile code to understand the whole repo. The mobile part should work the same as frontend. Only change files in the mobile folder and complete the issue: like/unlike stories, view/post/delete comments, unauthenticated behavior, mobile-friendly layout, and unit tests."

**9. Forgot / Reset Password — 2026-05-08** *(Feature Implementation)*

> "Do issue 191. It works fine, but there should be a way to reset from profile as well. Create a PR using the template."

**10. Reporting Flow — 2026-05-08** *(Feature Implementation / UX Validation)*

> "Now do issue 214. Should there be an explanation part for the report? You should not be able to report your own comments or stories, right? Create a PR using the template."

**11. Map-to-Timeline UX Debugging — 2026-05-04** *(Bug Fix / UX Stabilization)*

> "When I click `View Timeline` on a story preview on the map, its pin should turn red until a new `View Timeline` is picked or the filter is removed. Also clicking `View Timeline` is bugging and does not move to the timeline page. Sometimes when I try to move up in the map it reloads; if I drag on the map it should not reload."

**12. APK Build and Deployment Support — 2026-04-05** *(Release Infrastructure)*

> "This `EXPO_PUBLIC_API_BASE_URL=https://164.90.177.21.sslip.io/api` allows mobile to connect to the deployed backend. What should be done to create the APK needed for the MVP? I want to test the APK before merging this to main. Can you check the action and help set up the Android SDK step by step, then rerun the build?"

---

## Additional Contributions

- Coordinated mobile feature planning through GitHub issues and mobile meeting notes.
- Helped align mobile behavior with backend contracts such as GeoJSON map data, timeline endpoints, report APIs, tag IDs, password reset endpoints, and deployed API configuration.
- Contributed to final milestone readiness through wiki pages, lab reports, QA artifacts, meeting documentation, and requirements coverage tracking.
- Maintained mobile stability through focused regression fixes near the final release period.
- Participated actively in mobile team coordination, especially around timeline filters, map behavior, profile improvements, media support, and final mobile polish.