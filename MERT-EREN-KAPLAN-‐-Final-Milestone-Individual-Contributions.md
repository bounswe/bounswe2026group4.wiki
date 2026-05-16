# Mert Eren Kaplan — Final Milestone Mobile Contributions

## Overview

Mert Eren Kaplan served as a Mobile Developer on the StoryMap project and was one of the main contributors to the React Native / Expo mobile application. He worked on the mobile codebase from its initial skeleton to the final milestone polish, covering app setup, shared UI infrastructure, authentication flows, profile management, map and location features, filtering, notifications, timeline improvements, admin moderation, and mobile CI stability.

Across the project, he authored **36 pull requests**, created or managed **53 issues**, contributed **87 commits**, and reviewed **26 teammate pull requests**, with most of his work focused on making the mobile app feature-complete and usable on Expo.

---

## 1. Key Responsibilities

Mert was responsible for building and maintaining core parts of the mobile application: the initial mobile skeleton, Expo Go setup, shared UI state components, registration and email verification, profile viewing/editing/deletion, mobile map pins, location search, geolocation-based filtering, search and filter UX, notifications, admin moderation, badge display, timeline-related filters, story preview UI, and final bug fixes around map, save/like, profile privacy, and backend API integration.

---

## 2. Main Contributions

### Feature Implementation

- **Mobile app foundation** — created the initial React Native / Expo mobile skeleton, folder structure, navigation basis, environment setup, and Expo Go compatibility.
- **Shared mobile UI infrastructure** — implemented reusable loading, empty, error, toast, button, screen, and shared UI-state components.
- **Authentication and registration** — implemented the mobile registration page, email verification flow, password/profile bug fixes, and RootNavigator test stabilization.
- **Profile management** — implemented user profile screens, profile edit, private profile handling, account deletion flow, and related privacy fixes.
- **Map and location features** — implemented mobile map view, map pins, location search, autocomplete in story submission map, geolocation-based radius filtering, backend API based location search, zoom-level story pin behavior, and map preview improvements.
- **Search and filtering UX** — improved search result states, default filter values, filter bounds, persistence, filter page parity with web, image-availability filtering, and timeline filter/year-range controls.
- **Notifications and gamification** — added mobile notifications and improved badge display on mobile.
- **Admin and moderation** — implemented the mobile admin moderation screen.
- **Bug fixing and final polish** — fixed dropped map pins, save/like button behavior, pin story names, story preview UI, profile privacy, and mobile/backend API integration issues.

### Quality Assurance

Mert added and maintained mobile testing and CI-related work, including mobile CI checks and fixes for flaky navigation/auth tests. He also performed manual testing through Expo Go for registration, profile, map, filter, notification, moderation, and timeline-related user flows.

---


## 3.  Significant Issues

### Code-Related

- [Issue #112](https://github.com/bounswe/bounswe2026group4/issues/112): Implemented the initial mobile app skeleton. This was one of the most significant mobile contributions because it established the React Native / Expo foundation, folder structure, navigation basis, environment configuration, shared architecture, and feature-module layout that later mobile work depended on.

- [Issue #370](https://github.com/bounswe/bounswe2026group4/issues/370): Implemented location search and autocomplete in the story submission map. This issue improved the story creation flow by allowing users to search for a place, select a location more accurately, and connect map-based location input with story submission in a more usable mobile experience.

- [Issue #391](https://github.com/bounswe/bounswe2026group4/issues/391): Implemented geolocation-based radius filtering in the mobile filter panel. This issue added location-aware discovery to the mobile app by letting users filter stories around a selected/current location with radius options, improving the feed/map/search experience for proximity-based exploration.

### Non-Code-Related

- [Issue #478](https://github.com/bounswe/bounswe2026group4/issues/478): Prepared the manual feature test case document for the delete profile / delete account flow. This contribution documented expected behavior, edge cases, and validation steps for an important account-management feature, supporting QA and milestone evaluation.

- [Issue #548](https://github.com/bounswe/bounswe2026group4/issues/548): Uploaded Mobile Team Meeting 6 notes to the wiki. This issue contributed to project transparency and coordination by documenting mobile team decisions, progress, blockers, and follow-up responsibilities.

- [Issue #28](https://github.com/bounswe/bounswe2026group4/issues/28): Contributed to the establishment and documentation of GitHub usage conventions. This non-code contribution helped standardize how the team used issues, branches, pull requests, labels, and documentation workflows throughout the project.

---
## 4. Pull Requests Created

**Mobile Foundation & Shared UI**
- [#240](https://github.com/bounswe/bounswe2026group4/pull/240) — Initial mobile skeleton
- [#241](https://github.com/bounswe/bounswe2026group4/pull/241) — Mobile docs `.gitkeep`
- [#252](https://github.com/bounswe/bounswe2026group4/pull/252) — Expo Go setup
- [#254](https://github.com/bounswe/bounswe2026group4/pull/254) — Shared mobile UI state components
- [#299](https://github.com/bounswe/bounswe2026group4/pull/299) — Revert app layout shell
- [#319](https://github.com/bounswe/bounswe2026group4/pull/319) — Mobile CI checks

**Authentication & Profile**
- [#292](https://github.com/bounswe/bounswe2026group4/pull/292) — Registration page for mobile
- [#315](https://github.com/bounswe/bounswe2026group4/pull/315) — Profile for mobile
- [#327](https://github.com/bounswe/bounswe2026group4/pull/327) — Profile and password bug fixes
- [#383](https://github.com/bounswe/bounswe2026group4/pull/383) — Profile private settings
- [#426](https://github.com/bounswe/bounswe2026group4/pull/426) — Profile deletion mobile
- [#427](https://github.com/bounswe/bounswe2026group4/pull/427) — Profile edit page mobile
- [#447](https://github.com/bounswe/bounswe2026group4/pull/447) — RootNavigator auth test timeout fix
- [#559](https://github.com/bounswe/bounswe2026group4/pull/559) — Email verification mobile

**Map, Location & Filters**
- [#295](https://github.com/bounswe/bounswe2026group4/pull/295) — Map for mobile
- [#302](https://github.com/bounswe/bounswe2026group4/pull/302) — Mobile story map pins fix
- [#337](https://github.com/bounswe/bounswe2026group4/pull/337) — Map view fix
- [#417](https://github.com/bounswe/bounswe2026group4/pull/417) — Search result status
- [#418](https://github.com/bounswe/bounswe2026group4/pull/418) — Search and filter UX improvement
- [#495](https://github.com/bounswe/bounswe2026group4/pull/495) — Geographic location search
- [#496](https://github.com/bounswe/bounswe2026group4/pull/496) — Location search and autocomplete in story submission map
- [#498](https://github.com/bounswe/bounswe2026group4/pull/498) — Geolocation-based radius filtering
- [#502](https://github.com/bounswe/bounswe2026group4/pull/502) — Location filter fix
- [#562](https://github.com/bounswe/bounswe2026group4/pull/562) — Map pins mobile fix
- [#586](https://github.com/bounswe/bounswe2026group4/pull/586) — Story pins by zoom level
- [#590](https://github.com/bounswe/bounswe2026group4/pull/590) — Filter stories by image timeline
- [#625](https://github.com/bounswe/bounswe2026group4/pull/625) — Timeline view update
- [#628](https://github.com/bounswe/bounswe2026group4/pull/628) — Filter page mobile
- [#630](https://github.com/bounswe/bounswe2026group4/pull/630) — Mobile story preview UI
- [#633](https://github.com/bounswe/bounswe2026group4/pull/633) — Use backend API on mobile

**Notifications, Admin & Gamification**
- [#503](https://github.com/bounswe/bounswe2026group4/pull/503) — Notifications for mobile
- [#584](https://github.com/bounswe/bounswe2026group4/pull/584) — Admin moderation mobile
- [#621](https://github.com/bounswe/bounswe2026group4/pull/621) — Mobile badge improvements

**Interaction and UI Fixes**
- [#97](https://github.com/bounswe/bounswe2026group4/pull/97) — Initial personal button task
- [#563](https://github.com/bounswe/bounswe2026group4/pull/563) — Save and like button mobile fix
- [#564](https://github.com/bounswe/bounswe2026group4/pull/564) — Pin story name mobile fix

---

## 5. Code Review Participation

Mert reviewed **26 pull requests**, mostly around mobile story detail, layout shell, map/search behavior, refresh token handling, GeoJSON map integration, post-registration profile, feed/map layout, profile fixes, tag filtering, proximity/location features, timeline, reporting, badges, and toast UX.

Reviewed PRs include:
[#256](https://github.com/bounswe/bounswe2026group4/pull/256),
[#282](https://github.com/bounswe/bounswe2026group4/pull/282),
[#325](https://github.com/bounswe/bounswe2026group4/pull/325),
[#329](https://github.com/bounswe/bounswe2026group4/pull/329),
[#331](https://github.com/bounswe/bounswe2026group4/pull/331),
[#348](https://github.com/bounswe/bounswe2026group4/pull/348),
[#435](https://github.com/bounswe/bounswe2026group4/pull/435),
[#436](https://github.com/bounswe/bounswe2026group4/pull/436),
[#438](https://github.com/bounswe/bounswe2026group4/pull/438),
[#442](https://github.com/bounswe/bounswe2026group4/pull/442),
[#468](https://github.com/bounswe/bounswe2026group4/pull/468),
[#509](https://github.com/bounswe/bounswe2026group4/pull/509),
[#514](https://github.com/bounswe/bounswe2026group4/pull/514),
[#519](https://github.com/bounswe/bounswe2026group4/pull/519),
[#527](https://github.com/bounswe/bounswe2026group4/pull/527),
[#530](https://github.com/bounswe/bounswe2026group4/pull/530),
[#565](https://github.com/bounswe/bounswe2026group4/pull/565),
[#568](https://github.com/bounswe/bounswe2026group4/pull/568),
[#569](https://github.com/bounswe/bounswe2026group4/pull/569),
[#578](https://github.com/bounswe/bounswe2026group4/pull/578),
[#580](https://github.com/bounswe/bounswe2026group4/pull/580),
[#582](https://github.com/bounswe/bounswe2026group4/pull/582),
[#593](https://github.com/bounswe/bounswe2026group4/pull/593),
[#595](https://github.com/bounswe/bounswe2026group4/pull/595),
[#598](https://github.com/bounswe/bounswe2026group4/pull/598),
[#608](https://github.com/bounswe/bounswe2026group4/pull/608)

---

## 6. Testing Efforts

### Automated Testing

- Added mobile CI checks to keep the React Native codebase testable in the project pipeline.
- Stabilized the RootNavigator authentication-flow test by increasing the timeout for flaky CI behavior.
- Added/maintained tests around shared mobile UI states and navigation/auth-related behavior.

### Manual Testing

Manually tested key mobile flows on Expo Go, including:
- Registration and email verification
- Profile view, edit, private profile behavior, and account deletion
- Map pins, location search, autocomplete, and radius filtering
- Search/filter page behavior and timeline-related filters
- Notifications, badges, admin moderation, and final story preview UI

---

## 7. AI Tool Usage

AI coding assistants were used as support tools for planning, implementation guidance, test-case brainstorming, debugging, and documentation writing. AI-generated suggestions were reviewed manually and adjusted to match the project’s React Native architecture, backend API contracts, and mobile UX expectations before being committed.

### Representative Prompt Log

**1. Mobile App Skeleton**
> "Help me create the initial React Native / Expo mobile structure for StoryMap, including navigation folders, shared UI, app providers, and feature-based directories."

**2. Mobile Map and Location Search**
> "Implement mobile map pins and location search/autocomplete for story submission. Keep the code compatible with our backend API and React Native map flow."

**3. Search and Filter Improvements**
> "Improve the mobile search/filter UX with better default values, status indicators, persistence, and location/radius validation."

**4. Mobile CI and Test Stability**
> "Check why the RootNavigator auth-flow test is flaky in CI and suggest a stable fix without changing the intended navigation behavior."

**5. Final Documentation**
> "Prepare an individual contribution summary in the same style as the team wiki, grouping mobile feature work, PRs, reviews, tests, and AI usage."

---

## 8. Additional Contributions

- Created and maintained mobile feature and bug issues with clear scopes and acceptance criteria.
- Participated in mobile team alignment work and uploaded mobile team meeting notes.
- Contributed to lab and wiki documentation, including personal wiki pages, Lab 7/Lab 8/Lab 9 related work, and manual feature test documentation for the delete profile/account flow.
- Helped align mobile implementation with frontend and backend behavior, especially around map, filters, profile privacy, notifications, and backend API integration.
