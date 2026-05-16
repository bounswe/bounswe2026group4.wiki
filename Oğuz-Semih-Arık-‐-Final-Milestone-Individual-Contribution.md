# Oğuz Semih Arık — Final Milestone Individual Contributions

## Overview

Oğuz Semih Arık served as a **Mobile Developer** on the StoryMap project, after initially contributing to the backend story foundations. Across the term, he authored **20 merged pull requests**, created **30 GitHub issues**, managed or was assigned to **26 issues**, reviewed **27 teammate pull requests**, made **94 repository commits** under his Git aliases, and made **74 wiki commits**. His work helped move the project from the early story backend and mobile architecture foundations to final milestone mobile features such as saved stories, popular sorting, EDTF-compatible story submission, normalized metadata consumption, profile gamification, public profile story lists, map auto-zoom, bottom-tab routing stability, map-preview scrolling, and toast UX polish.

The detailed pull request list below focuses on the most substantial implementation, testing, and stabilization PRs. Smaller or cross-team PRs are grouped under foundation, review, and documentation work where appropriate.

---

## Key Responsibilities

As a mobile developer, Oğuz was responsible for core authenticated mobile flows and story discovery/detail experiences: mobile auth state management, protected routing, shared app layout, story detail, search and filtering, back navigation, story deletion, story metadata display, saved stories, bookmark/popular sorting behavior, EDTF date submission, profile points and badges, public profile published-story lists, map auto-zoom, navigation stability, toast/snackbar UX, and several final mobile regression fixes.

He also contributed to backend foundations before joining the mobile team, including the Story model and Story CRUD endpoints, and contributed actively to wiki documentation, meeting notes, QA artifacts, milestone reports, observer notes, and final milestone reporting.

---

## Main Contributions

### Feature Implementation

- **Backend and story foundations** — reviewed and contributed to the initial Django backend structure, reusable permission layer, Story model, and Story CRUD endpoints with tests before moving into mobile development.
- **Mobile app foundation** — helped establish the mobile app shell, shared navigation layout, auth-aware routing, protected screens, and back navigation behavior.
- **Authentication state management** — implemented centralized mobile auth state, secure session persistence, login/logout behavior, protected-route behavior, API interceptor integration, and related tests.
- **Story detail and story lifecycle** — implemented the mobile story detail page, improved story metadata layout, added long-story read-more behavior, supported story deletion, and kept story detail behavior aligned with evolving backend contracts.
- **Search, feed, and filtering** — implemented mobile search/filter state, separated feed/map filtering behavior, fixed filter reset/year input bugs, added popular feed sorting, and integrated bookmark state with feed cards and story detail.
- **Saved stories and bookmarks** — implemented mobile bookmark support, saved-story count display, saved stories section on own profile, optimistic unbookmark behavior, and synchronization between profile, story detail, and feed.
- **EDTF and standards-aligned metadata** — added EDTF-compatible exact-date submission on mobile and adopted normalized story/profile metadata fields such as canonical temporal coverage, contributor visibility, tags, and media metadata.
- **Profile and gamification** — added profile points and earned badge display for own and public profiles, badge detail modal behavior, criteria-aware badge descriptions, and empty/loading badge states.
- **Public profile story lists** — integrated the paginated published-stories endpoint into mobile profiles, with loading, empty, error, pagination, privacy, and anonymous-story visibility handling.
- **Map and navigation stabilization** — implemented mobile map auto-zoom behavior, restored map preview scrolling, stabilized bottom tab routing between Map/Timeline/Feed, and fixed selected map/timeline routing edge cases.
- **Mobile UI/UX polish** — improved story detail compactness, toast/snackbar placement, single-toast behavior, header home navigation, map preview metadata icons, and final release usability issues.

---

## Pull Requests Created

### Backend & Early Foundations

- [#90](https://github.com/bounswe/bounswe2026group4/pull/90) — Personal stub app button using a public joke API
- [#149](https://github.com/bounswe/bounswe2026group4/pull/149) — Story CRUD endpoints and tests

### Mobile Foundation, Auth & Navigation

- [#256](https://github.com/bounswe/bounswe2026group4/pull/256) — Mobile story detail page
- [#257](https://github.com/bounswe/bounswe2026group4/pull/257) — Mobile auth state management
- [#282](https://github.com/bounswe/bounswe2026group4/pull/282) — Mobile app layout shell
- [#308](https://github.com/bounswe/bounswe2026group4/pull/308) — Mobile search and filters
- [#311](https://github.com/bounswe/bounswe2026group4/pull/311) — Mobile back navigation support
- [#329](https://github.com/bounswe/bounswe2026group4/pull/329) — Map/feed search and filter behavior fixes
- [#333](https://github.com/bounswe/bounswe2026group4/pull/333) — Mobile story delete flow

### Story Detail, Metadata, Feed & Saved Stories

- [#455](https://github.com/bounswe/bounswe2026group4/pull/455) — Improved story detail layout
- [#474](https://github.com/bounswe/bounswe2026group4/pull/474) — Normalized metadata fields on mobile
- [#499](https://github.com/bounswe/bounswe2026group4/pull/499) — Mobile popular sorting and bookmarks
- [#504](https://github.com/bounswe/bounswe2026group4/pull/504) — Mobile saved stories section
- [#505](https://github.com/bounswe/bounswe2026group4/pull/505) — EDTF-compatible mobile story submission

### Map, Profile, Gamification & Final Polish

- [#519](https://github.com/bounswe/bounswe2026group4/pull/519) — Mobile map auto-zoom
- [#565](https://github.com/bounswe/bounswe2026group4/pull/565) — Restore mobile map preview scrolling
- [#568](https://github.com/bounswe/bounswe2026group4/pull/568) — Stabilize mobile bottom tab routing
- [#569](https://github.com/bounswe/bounswe2026group4/pull/569) — Mobile profile points and badges
- [#570](https://github.com/bounswe/bounswe2026group4/pull/570) — Public profile published stories on mobile
- [#608](https://github.com/bounswe/bounswe2026group4/pull/608) — Mobile toast UX improvements

---

## Issue Management

Created **30 issues** and managed or was assigned to **26 issues**, including backend story foundations, mobile auth, story detail, search/filtering, story deletion, mobile metadata, EDTF submission, saved/profile story flows, map scrolling/navigation bugs, toast UX, and documentation tasks.

Notable issues include:

[#129](https://github.com/bounswe/bounswe2026group4/issues/129),
[#165](https://github.com/bounswe/bounswe2026group4/issues/165),
[#167](https://github.com/bounswe/bounswe2026group4/issues/167),
[#328](https://github.com/bounswe/bounswe2026group4/issues/328),
[#373](https://github.com/bounswe/bounswe2026group4/issues/373),
[#378](https://github.com/bounswe/bounswe2026group4/issues/378),
[#486](https://github.com/bounswe/bounswe2026group4/issues/486),
[#493](https://github.com/bounswe/bounswe2026group4/issues/493),
[#551](https://github.com/bounswe/bounswe2026group4/issues/551),
[#556](https://github.com/bounswe/bounswe2026group4/issues/556),
[#557](https://github.com/bounswe/bounswe2026group4/issues/557),
[#607](https://github.com/bounswe/bounswe2026group4/issues/607),
and [#653](https://github.com/bounswe/bounswe2026group4/issues/653).

These issues covered mobile authentication, protected navigation, story detail, story deletion, filter behavior, metadata normalization, EDTF temporal resolution, saved/profile story display, map preview scrolling, bottom-tab navigation stability, toast/snackbar UX, final demo notes, and QA documentation.

---

## Code Review Participation

Reviewed **27 pull requests** from teammates, covering backend structure and permissions, story model work, initial mobile skeleton, Expo setup, registration, feed, story submission, map pins, like/comment interaction, auto-login after registration, follow flows, geocoding, story submission autocomplete, mixed media, notifications, email verification, map pins, feed interaction fixes, timeline/image filters, badges, mobile filter page, story preview UI, and backend-geocoding API usage on mobile.

Reviewed PRs include:
[#111](https://github.com/bounswe/bounswe2026group4/pull/111),
[#127](https://github.com/bounswe/bounswe2026group4/pull/127),
[#139](https://github.com/bounswe/bounswe2026group4/pull/139),
[#240](https://github.com/bounswe/bounswe2026group4/pull/240),
[#241](https://github.com/bounswe/bounswe2026group4/pull/241),
[#252](https://github.com/bounswe/bounswe2026group4/pull/252),
[#292](https://github.com/bounswe/bounswe2026group4/pull/292),
[#293](https://github.com/bounswe/bounswe2026group4/pull/293),
[#302](https://github.com/bounswe/bounswe2026group4/pull/302),
[#306](https://github.com/bounswe/bounswe2026group4/pull/306),
[#312](https://github.com/bounswe/bounswe2026group4/pull/312),
[#374](https://github.com/bounswe/bounswe2026group4/pull/374),
[#473](https://github.com/bounswe/bounswe2026group4/pull/473),
[#495](https://github.com/bounswe/bounswe2026group4/pull/495),
[#496](https://github.com/bounswe/bounswe2026group4/pull/496),
[#500](https://github.com/bounswe/bounswe2026group4/pull/500),
[#503](https://github.com/bounswe/bounswe2026group4/pull/503),
[#559](https://github.com/bounswe/bounswe2026group4/pull/559),
[#562](https://github.com/bounswe/bounswe2026group4/pull/562),
[#563](https://github.com/bounswe/bounswe2026group4/pull/563),
[#564](https://github.com/bounswe/bounswe2026group4/pull/564),
[#590](https://github.com/bounswe/bounswe2026group4/pull/590),
[#621](https://github.com/bounswe/bounswe2026group4/pull/621),
[#625](https://github.com/bounswe/bounswe2026group4/pull/625),
[#628](https://github.com/bounswe/bounswe2026group4/pull/628),
[#630](https://github.com/bounswe/bounswe2026group4/pull/630),
and [#633](https://github.com/bounswe/bounswe2026group4/pull/633).

---

## Testing Efforts

### Automated Testing

Added and maintained backend and mobile test coverage for story APIs, authentication state, routing, story detail, feed/search/filter behavior, saved stories, EDTF submission, profile gamification, public profile stories, map behavior, and toast UX.

Tested areas include:

- Backend Story CRUD endpoint behavior and permission handling
- Mobile AuthContext behavior, login/logout, token persistence, route protection, and API interceptor behavior
- Story detail rendering, metadata display, long-content expansion/collapse, deletion flow, and navigation
- Mobile search input, filter panel behavior, filter chips, feed/map filter separation, debounce behavior, and filter reset logic
- Feed sorting, bookmark state, like/save synchronization, saved stories, optimistic unbookmarking, and profile saved-story counts
- EDTF date submission, temporal formatting, submission payloads, and feed/story-detail rendering fallbacks
- Profile points, badge loading/empty states, badge detail modal, and public profile story lists
- Map auto-zoom, location-search camera behavior, map-preview scrolling, and bottom-tab routing regression cases
- Toast replacement, bottom positioning, dismiss behavior, and header home navigation

Major PRs were verified with commands such as:

- `npm --prefix mobile run typecheck`
- `npm --prefix mobile test -- --runInBand`
- Targeted Jest runs for changed screens, services, mappers, repositories, and navigation tests
- Backend story endpoint tests in the Django test suite

### Manual Testing

Performed manual mobile testing through Expo/device workflows for:

- Login/logout and protected-route behavior
- Story detail navigation and deletion confirmation
- Feed sorting, bookmarks, saved stories, and story-detail synchronization
- EDTF story submission and exact-date UI behavior
- Profile points, earned badges, badge details, and public profile stories
- Map location search, auto-zoom, preview scrolling, and tab navigation
- Toast/snackbar behavior around the bottom navigation and mobile safe areas

---

## Wiki & Documentation Contributions

Made **74 wiki commits**, including personal wiki setup, customer meeting notes, scenario documentation, use-case and sequence diagrams, lab reports, weekly meeting notes, mobile team meeting notes, MVP milestone documentation, MVP individual contribution page, observer notes, story deletion acceptance test documentation, final demo notes, Lab 10 report, sidebar updates, and final milestone report updates.

Key documentation contributions include:

- Personal wiki page and early wiki organization
- Customer Meeting 1 notes cleanup
- Scenario and use-case documentation
- Sequence diagram for the Edit Own Story use case
- Weekly Meeting 7 notes and mobile team meeting notes
- Lab Reports 4, 6, 7, 8, 9, and 10 contributions
- MVP observer notes and MVP individual contribution documentation
- Story Deletion QA/test case documentation
- Final demo observer notes
- Final milestone report contribution table updates
- Sidebar and documentation navigation updates

---

## AI Tool Usage

**OpenAI Codex:** Primary AI coding assistant for repository exploration, implementation planning, debugging, test generation, PR preparation, and documentation drafting. I used Codex to inspect backend/frontend/mobile contracts, plan changes, draft implementation steps, generate and update focused tests, debug failing flows, and prepare wiki-style documentation. AI-generated suggestions were manually reviewed and adjusted to match the existing React Native architecture, backend API contracts, mobile UX patterns, and project requirements before committing.

### Representative Prompt Log

**1. Mobile Auth State Management** *(Feature Implementation)*

> "Implement mobile auth state management with AuthContext, persisted session restore, protected route behavior, logout, API interceptor integration, and tests. Keep the mobile architecture consistent with the existing folder structure."

**2. Mobile Search and Filters** *(Feature Implementation)*

> "Add mobile search and filter support shared between Feed and Map, but make sure each view can keep its own search/filter state where needed. Add mobile-friendly controls and tests for debounce, filter chips, reset behavior, and navigation."

**3. Story Detail Layout and Metadata** *(Feature Implementation / UI Polish)*

> "Improve the mobile story detail page so metadata is easier to scan, long narratives do not dominate the initial screen, and the delete action uses a clearer icon interaction. Preserve all existing story detail behavior and update tests."

**4. Mobile Saved Stories and Bookmarks** *(Feature Implementation)*

> "Implement saved stories on mobile using the bookmark API. Show saved count on the user's own profile, reuse feed cards, support optimistic removal, and keep bookmark state synchronized between profile, feed, and story detail."

**5. EDTF Story Submission** *(Feature Implementation)*

> "Enhance the mobile story submission time section with exact date and optional time support. Generate EDTF-compatible values, preserve existing year/decade/range behavior, and add tests for formatting, payload creation, and rendering fallbacks."

**6. Profile Points, Badges, and Published Stories** *(Feature Implementation)*

> "Add mobile profile gamification display and integrate the published-stories endpoint into public profiles. Handle loading, empty, error, pagination, privacy, and anonymous-story visibility states with tests."

**7. Final Mobile Stabilization** *(Bug Fixing / UX Polish)*

> "Fix mobile map preview scrolling, stabilize bottom tab routing, improve toast/snackbar placement around safe areas and bottom navigation, and add regression tests for the affected navigation and UI states."

---

## Additional Contributions

- Helped rebalance the team by moving from backend work to the mobile team when mobile workload increased.
- Participated in mobile team coordination around story detail, metadata, saved stories, profile stories, map behavior, and final polish.
- Helped align mobile implementation with backend contracts for story CRUD, bookmarks, EDTF temporal fields, normalized metadata, gamification, and public profile story endpoints.
- Contributed to final milestone readiness through wiki pages, lab reports, QA documentation, observer notes, and final report updates.
- Reviewed both backend and mobile PRs, giving cross-team feedback on core architecture, data contracts, and mobile feature integration.
