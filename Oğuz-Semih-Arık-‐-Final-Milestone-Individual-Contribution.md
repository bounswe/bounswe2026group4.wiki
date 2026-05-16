## Oğuz Semih Arık (Mobile)

### 1. Responsibilities

I served as a **Mobile Developer** during the Final Milestone, after initially contributing to backend story foundations earlier in the project. My main responsibility during the final phase was to help make the React Native / Expo mobile application feature-complete, stable, and consistent with the backend and web application behavior.

On the mobile side, I was responsible for story detail improvements, mobile auth state and protected navigation foundations, search/filter behavior, saved stories, bookmarks, EDTF-compatible story submission, profile gamification display, public profile story lists, map/navigation stabilization, and final mobile UI/UX polish.

I also contributed to documentation, QA, meeting notes, observer notes, final milestone reporting, and manual test-case documentation. Across the term, I authored **20 merged pull requests**, created **30 GitHub issues**, managed or was assigned to **26 issues**, reviewed **27 teammate pull requests**, made **94 repository commits** under my Git aliases, and made **74 wiki commits**.

### 2. Main Contributions

During this milestone, I focused on completing and stabilizing mobile user flows around story discovery, story detail, saved stories, profile pages, timeline/map navigation, temporal metadata, and final release usability. My work also included earlier backend story contributions that helped establish the story data model and Story CRUD API before I joined the mobile team more heavily.

My main contributions include:

- **Mobile authentication and app navigation foundations:** I implemented centralized mobile authentication state management, session persistence, protected-route behavior, logout handling, API interceptor integration, the shared mobile app layout shell, and reusable back navigation. These foundations made later authenticated mobile features such as story submission, profile, saved stories, and story deletion easier to build consistently.

- **Story detail and story lifecycle on mobile:** I implemented the mobile story detail screen and later improved its layout with more compact metadata, reading-time display, long-story `Read more / Show less` behavior, and a clearer delete action. I also implemented the mobile story deletion flow with permission-aware visibility, confirmation behavior, API integration, success/error handling, and tests.

- **Mobile search, feed, filters, and bookmark behavior:** I added mobile search and filtering for Feed and Map, introduced shared UI elements such as search input, filter panel, filter chips, and clear behavior, then fixed important UX problems such as year input handling, search/filter state separation between Feed and Map, and reset logic. I also added popular feed sorting, bookmark support, and synchronization between feed cards, story detail, and profile saved-story views.

- **Saved stories section:** I implemented the mobile Saved Stories flow for authenticated users. This included saved-story count display on the profile stats row, a profile entry point visible only on the user's own profile, paginated saved-story loading, feed-card reuse, optimistic unbookmarking, rollback on failure, loading/empty/error states, and related tests.

- **EDTF-compatible story submission:** I enhanced the mobile story submission flow with exact date and optional time support. I added EDTF-compatible temporal value generation, preserved existing exact year / approximate year / decade / year range behavior, prevented invalid future year inputs, made the mobile time selector more compact, and added tests for temporal formatting, submission payloads, validation, and rendering fallbacks.

- **Standards-aligned mobile metadata consumption:** I updated mobile story and profile flows to consume normalized backend metadata fields such as `temporal_coverage_iso8601`, contributor visibility, anonymous story behavior, tag arrays, media metadata, and missing optional fields safely. This helped keep mobile behavior aligned with the backend and web structured-data contract even though mobile does not render JSON-LD directly.

- **Profile gamification display:** I implemented mobile profile points and earned badges for both own and public profiles. Profiles now show total points, load earned badges, render badge cards in a mobile-friendly horizontal section, and show badge detail modal information such as requirements and earned dates. I also handled loading, empty, and fallback badge states.

- **Public profile published stories:** I integrated the paginated `GET /users/<user_id>/stories/` endpoint into mobile profile screens. Public profiles and own profiles now display published stories using existing mobile feed cards, support collapsed long lists with show more / show less behavior, handle loading/empty/error states, respect anonymous/contributor-hidden story visibility, and preserve existing saved-stories and follow behavior.

- **Map and navigation stabilization:** I implemented mobile map auto-zoom behavior for search/filter contexts, restored vertical scrolling from the map story preview area, fixed map/timeline routing edge cases, and stabilized bottom tab navigation between Map, Timeline, and Feed so selected tabs and visible screens stay synchronized.

- **Mobile toast and final UI polish:** I improved the mobile toast/snackbar UX by moving notifications to a bottom safe-area-aware position, replacing stacked toasts with a single active toast, adding variant icons and accessible dismiss behavior, and making the StoryMap header title act as a home action. I also contributed to final mobile polish around story metadata, preview scrolling, feed controls, profile story lists, and navigation edge cases.

- **Documentation and QA support:** I prepared and updated wiki documentation including lab reports, mobile meeting notes, MVP/final observer notes, story deletion manual test documentation, final milestone report entries, and sidebar/navigation updates.

### 3. Significant Issues (Top 3 per category)

#### Code-Related

- [Issue #493](https://github.com/bounswe/bounswe2026group4/issues/493): Implemented EDTF-compatible temporal resolution support for mobile story submission. This was important because mobile needed to follow the same temporal data contract as the backend and frontend, including exact dates, optional times, approximate years, decades, and year ranges.

- [Issue #551](https://github.com/bounswe/bounswe2026group4/issues/551): Integrated the paginated published-stories endpoint into mobile public profiles. This made profile pages more complete by showing a user's published stories with feed-card UI, pagination, loading/empty/error states, and privacy-aware story visibility.

- [Issue #373](https://github.com/bounswe/bounswe2026group4/issues/373): Refactored the mobile Story Detail Page for better metadata layout and compact UX. This improved the readability and usability of one of the most important mobile screens by reorganizing metadata, adding long-content expansion behavior, and polishing destructive action placement.

#### Non-Code-Related

- [Issue #486](https://github.com/bounswe/bounswe2026group4/issues/486): Prepared the Story Deletion feature test case document. I created structured manual test documentation with prerequisites, step-by-step instructions, expected results, and empty result/note fields so the destructive story deletion flow could be tested consistently.

- [Issue #653](https://github.com/bounswe/bounswe2026group4/issues/653): Documented final demo observer notes on the wiki. I contributed to preserving evaluator reactions and feedback from the final presentation for later reflection and final milestone documentation.

- [Issue #479](https://github.com/bounswe/bounswe2026group4/issues/479): Contributed to the Lab 9 Report, especially the acceptance-testing related documentation and story deletion test case linkage. This helped align the team's QA documentation with the final milestone testing expectations.

### 6. Pull Requests

#### Feature and bug-fix PRs I created

##### Backend and early foundations

* [PR #90](https://github.com/bounswe/bounswe2026group4/pull/90): Implemented my personal stub-app button using a public joke API. This was an early practice contribution for branch workflow, API usage, and page integration.

* [PR #149](https://github.com/bounswe/bounswe2026group4/pull/149): Implemented Story CRUD endpoints and tests. I added create, list, retrieve, and partial update behavior for stories; authentication and owner/admin permission behavior; serializer validation; and backend tests for story creation, guest access, owner updates, non-owner restrictions, and admin updates.

##### Mobile foundation, auth, navigation, and story detail

* [PR #256](https://github.com/bounswe/bounswe2026group4/pull/256): Implemented the mobile story detail page. I added full narrative rendering, metadata display, optional media display, like/unlike UI behavior, comment preview, mini map/location preview, loading/error/not-found states, story service integration, and tests.

* [PR #257](https://github.com/bounswe/bounswe2026group4/pull/257): Implemented mobile auth state management. I added `AuthProvider`, `useAuth`, persisted auth session restore, login/logout integration, protected screen behavior, request/response interceptor support, and tests for auth provider behavior and route protection.

* [PR #282](https://github.com/bounswe/bounswe2026group4/pull/282): Added the shared mobile app layout shell. I introduced the reusable `AppLayout`, auth-aware navigation actions, always-visible Map/Feed navigation, authenticated-only Submit Story/Profile entries, active-route highlighting, safe-area integration, and layout tests.

* [PR #308](https://github.com/bounswe/bounswe2026group4/pull/308): Added mobile search and filters. I implemented search/filter UI for Feed and Map, filter chips, clear-all behavior, shared filter state, debounce behavior, and tests for search input, filter panel, filter chips, feed behavior, map integration, and root navigation state.

* [PR #311](https://github.com/bounswe/bounswe2026group4/pull/311): Added mobile back navigation support. I added reusable route history behavior, visible header back button support, Android hardware back handling, safe-area fixes, and navigation tests for protected routes and story-detail back navigation.

* [PR #329](https://github.com/bounswe/bounswe2026group4/pull/329): Fixed mobile map/feed search and filter behavior issues. I made the filter panel dismissible, fixed the `to year` input bug, separated Feed and Map search/filter state, and fixed reset-filter behavior so it does not clear search text.

* [PR #333](https://github.com/bounswe/bounswe2026group4/pull/333): Added the mobile story deletion flow. I added delete visibility for story owners/admins, confirmation behavior, delete API integration, success/error handling, navigation back to Feed after deletion, toast feedback, and tests.

##### Story detail, metadata, feed, saved stories, and EDTF

* [PR #455](https://github.com/bounswe/bounswe2026group4/pull/455): Improved the Story Detail layout. I reorganized story metadata, added reading time, introduced `Read more / Show less` for long narratives, updated deletion to an icon button, preserved existing story interactions, and updated tests.

* [PR #474](https://github.com/bounswe/bounswe2026group4/pull/474): Adopted normalized metadata fields on mobile. I added support for `temporal_coverage_iso8601`, contributor visibility / anonymous author cases, tag arrays, media metadata, normalized profile payloads, and missing optional field safety.

* [PR #499](https://github.com/bounswe/bounswe2026group4/pull/499): Added mobile popular sorting and bookmarks. I added `Most Recent` / `Most Popular` feed controls, `sort_by=popular`, bookmark UI on story detail, optimistic bookmark toggling, feed card bookmark state, and feed/detail state synchronization.

* [PR #504](https://github.com/bounswe/bounswe2026group4/pull/504): Implemented the mobile Saved Stories section. I added saved-story count display, profile entry point, saved-story fetching, feed-card reuse, optimistic unbookmarking, loading/empty/error/pagination states, and tests.

* [PR #505](https://github.com/bounswe/bounswe2026group4/pull/505): Implemented mobile EDTF submission support. I added the specific-date time option, day/month/year and optional time inputs, EDTF temporal value generation, exact-date rendering fallback, compact time selector UI, future-year validation, and tests.

##### Map, profile, gamification, and final polish

* [PR #519](https://github.com/bounswe/bounswe2026group4/pull/519): Implemented mobile map auto-zoom. I added camera adjustment based on visible stories and active search/filter context, smooth zoom transitions, location-search zoom behavior, and tests for edge cases.

* [PR #565](https://github.com/bounswe/bounswe2026group4/pull/565): Restored mobile map preview scrolling. I scoped map gesture suppression to the actual map area and allowed the story preview area to behave like normal scrollable content.

* [PR #568](https://github.com/bounswe/bounswe2026group4/pull/568): Stabilized mobile bottom tab routing. I fixed stale pager momentum overriding tab presses, making Map, Timeline, and Feed open correctly on the first tap with regression tests.

* [PR #569](https://github.com/bounswe/bounswe2026group4/pull/569): Displayed profile points and badges on mobile. I integrated gamification endpoints into profile screens, added earned badge display, badge details, readable badge requirement descriptions, loading/empty states, and tests.

* [PR #570](https://github.com/bounswe/bounswe2026group4/pull/570): Integrated public profile stories on mobile. I added published-story loading for public and own profiles, feed-card rendering, pagination, loading/empty/error states, collapsed long lists, story navigation, and privacy-aware visibility behavior.

* [PR #608](https://github.com/bounswe/bounswe2026group4/pull/608): Improved mobile toast UX. I moved app notifications to a bottom safe-area-aware snackbar position, replaced stacked toasts with a single active toast, added variant icons and dismiss behavior, made the header title navigate home, and added tests.

#### Pull requests I reviewed / merged / supported

I reviewed **27 teammate pull requests** across backend and mobile work. My review work focused on mobile consistency, API contract compatibility, authentication and navigation behavior, story data handling, map/search/filter behavior, profile flows, and final release stability.

Reviewed PRs include:

* [PR #111](https://github.com/bounswe/bounswe2026group4/pull/111): Reviewed initial Django backend project structure.
* [PR #127](https://github.com/bounswe/bounswe2026group4/pull/127): Reviewed reusable backend permission classes and profile access control.
* [PR #139](https://github.com/bounswe/bounswe2026group4/pull/139): Reviewed Story model implementation.
* [PR #240](https://github.com/bounswe/bounswe2026group4/pull/240): Reviewed initial mobile skeleton.
* [PR #241](https://github.com/bounswe/bounswe2026group4/pull/241): Reviewed mobile docs `.gitkeep` fix.
* [PR #252](https://github.com/bounswe/bounswe2026group4/pull/252): Reviewed Expo Go setup.
* [PR #292](https://github.com/bounswe/bounswe2026group4/pull/292): Reviewed mobile registration page.
* [PR #293](https://github.com/bounswe/bounswe2026group4/pull/293): Reviewed mobile story submission.
* [PR #302](https://github.com/bounswe/bounswe2026group4/pull/302): Reviewed mobile story map pins fix.
* [PR #306](https://github.com/bounswe/bounswe2026group4/pull/306): Reviewed mobile feed view.
* [PR #312](https://github.com/bounswe/bounswe2026group4/pull/312): Reviewed mobile like and comment features.
* [PR #374](https://github.com/bounswe/bounswe2026group4/pull/374): Reviewed auto-login after registration.
* [PR #473](https://github.com/bounswe/bounswe2026group4/pull/473): Reviewed mobile profile follow flows.
* [PR #495](https://github.com/bounswe/bounswe2026group4/pull/495): Reviewed geographic location search on mobile.
* [PR #496](https://github.com/bounswe/bounswe2026group4/pull/496): Reviewed location search and autocomplete in the story submission map.
* [PR #500](https://github.com/bounswe/bounswe2026group4/pull/500): Reviewed mixed media story submission and playback.
* [PR #503](https://github.com/bounswe/bounswe2026group4/pull/503): Reviewed mobile notifications.
* [PR #559](https://github.com/bounswe/bounswe2026group4/pull/559): Reviewed email verification mobile.
* [PR #562](https://github.com/bounswe/bounswe2026group4/pull/562): Reviewed mobile map pins fix.
* [PR #563](https://github.com/bounswe/bounswe2026group4/pull/563): Reviewed save/like button mobile fix.
* [PR #564](https://github.com/bounswe/bounswe2026group4/pull/564): Reviewed pin story name mobile fix.
* [PR #590](https://github.com/bounswe/bounswe2026group4/pull/590): Reviewed image filtering on the mobile timeline.
* [PR #621](https://github.com/bounswe/bounswe2026group4/pull/621): Reviewed mobile badge improvements.
* [PR #625](https://github.com/bounswe/bounswe2026group4/pull/625): Reviewed mobile timeline view updates.
* [PR #628](https://github.com/bounswe/bounswe2026group4/pull/628): Reviewed mobile filter page improvements.
* [PR #630](https://github.com/bounswe/bounswe2026group4/pull/630): Reviewed mobile story preview UI improvements.
* [PR #633](https://github.com/bounswe/bounswe2026group4/pull/633): Reviewed backend API usage for mobile location search.

### 7. Conflict Resolution

During the Final Milestone, most of my work was coordinated through short-lived feature branches and reviewed pull requests, so I did not have a major long-running merge conflict that blocked the team. The conflicts and integration problems I encountered were mostly caused by fast-moving mobile changes around navigation, profile screens, story detail, filters, and map behavior.

The main conflict-resolution effort was keeping my branches up to date with `main` and adapting my implementation to teammate changes instead of overwriting them. For example, while implementing saved stories, profile gamification, public profile stories, and map/navigation fixes, I had to align my changes with existing feed cards, profile follow flows, timeline/map navigation, backend response contracts, and teammate UI changes. I resolved these by rebasing or merging the latest main branch, reviewing the changed files manually, preserving existing behavior, and adding regression tests for the affected flows.

I also helped prevent larger conflicts by keeping PR scopes focused, separating feature work from stabilization work, reviewing related mobile PRs, and coordinating with the mobile team through meeting notes and GitHub issues.

### 8. AI Transparency & Documentation

#### Tool summary

1. **OpenAI Codex:** I used Codex as my primary AI coding assistant during the mobile implementation process. It helped me explore the repository, understand existing frontend/backend contracts, plan changes, draft implementation steps, debug failing tests, update mobile tests, and prepare documentation.

2. **ChatGPT Web:** I used ChatGPT Web for wording, documentation polishing, and organizing report-style text when writing wiki contributions, test-case documentation, and contribution summaries.

#### AI usage approach

AI tools were used as support tools rather than as replacements for implementation responsibility. I used them to accelerate repository exploration, think through edge cases, draft tests, improve written explanations, and check consistency with existing code patterns. Final code, tests, PR descriptions, and wiki text were reviewed and adjusted by me before being committed or published.

#### Prompt log appendix

1. **Mobile auth state management**
   > "Implement mobile auth state management with AuthContext, persisted session restore, protected route behavior, logout, API interceptor integration, and tests. Keep the mobile architecture consistent with the existing folder structure."

2. **Mobile search and filters**
   > "Add mobile search and filter support shared between Feed and Map, but make sure each view can keep its own search/filter state where needed. Add mobile-friendly controls and tests for debounce, filter chips, reset behavior, and navigation."

3. **Story detail layout and metadata**
   > "Improve the mobile story detail page so metadata is easier to scan, long narratives do not dominate the initial screen, and the delete action uses a clearer icon interaction. Preserve all existing story detail behavior and update tests."

4. **Mobile saved stories and bookmarks**
   > "Implement saved stories on mobile using the bookmark API. Show saved count on the user's own profile, reuse feed cards, support optimistic removal, and keep bookmark state synchronized between profile, feed, and story detail."

5. **EDTF story submission**
   > "Enhance the mobile story submission time section with exact date and optional time support. Generate EDTF-compatible values, preserve existing year/decade/range behavior, and add tests for formatting, payload creation, and rendering fallbacks."

6. **Profile points, badges, and published stories**
   > "Add mobile profile gamification display and integrate the published-stories endpoint into public profiles. Handle loading, empty, error, pagination, privacy, and anonymous-story visibility states with tests."

7. **Final mobile stabilization**
   > "Fix mobile map preview scrolling, stabilize bottom tab routing, improve toast/snackbar placement around safe areas and bottom navigation, and add regression tests for the affected navigation and UI states."

### 9. Individual Testing Efforts

I contributed to testing through both automated mobile/backend tests and manual verification of mobile flows. My testing work focused on authentication, protected navigation, story detail behavior, story deletion, search/filter behavior, saved stories, EDTF temporal payloads, profile gamification, public profile stories, map behavior, navigation regressions, and toast UX.

#### Automated testing efforts

1. **Backend story API tests** — [PR #149](https://github.com/bounswe/bounswe2026group4/pull/149): tested story creation, listing, retrieval, owner update, non-owner restrictions, admin update, and guest restrictions.

2. **Authentication and navigation tests** — [PR #257](https://github.com/bounswe/bounswe2026group4/pull/257), [PR #282](https://github.com/bounswe/bounswe2026group4/pull/282), [PR #311](https://github.com/bounswe/bounswe2026group4/pull/311): tested AuthProvider behavior, login/logout, session persistence, protected routes, app layout navigation, active route highlighting, back navigation, and Android hardware back behavior.

3. **Story detail and story deletion tests** — [PR #256](https://github.com/bounswe/bounswe2026group4/pull/256), [PR #333](https://github.com/bounswe/bounswe2026group4/pull/333), [PR #455](https://github.com/bounswe/bounswe2026group4/pull/455), [PR #474](https://github.com/bounswe/bounswe2026group4/pull/474): tested story detail loading/rendering, metadata behavior, delete visibility, delete confirmation, deletion success/failure, anonymous contributor cases, missing media, and no-tags cases.

4. **Search, filtering, feed, bookmark, and saved-story tests** — [PR #308](https://github.com/bounswe/bounswe2026group4/pull/308), [PR #329](https://github.com/bounswe/bounswe2026group4/pull/329), [PR #499](https://github.com/bounswe/bounswe2026group4/pull/499), [PR #504](https://github.com/bounswe/bounswe2026group4/pull/504): tested search input, filter panel behavior, filter chips, reset behavior, Feed/Map state separation, popular sorting, bookmark toggles, saved-story list loading, optimistic unbookmarking, and profile saved-story count behavior.

5. **EDTF and metadata tests** — [PR #505](https://github.com/bounswe/bounswe2026group4/pull/505): tested EDTF temporal formatting, exact date and optional time payloads, mobile submission validation, compact selector behavior, and rendering fallbacks.

6. **Profile, gamification, public profile stories, map, navigation, and toast tests** — [PR #519](https://github.com/bounswe/bounswe2026group4/pull/519), [PR #565](https://github.com/bounswe/bounswe2026group4/pull/565), [PR #568](https://github.com/bounswe/bounswe2026group4/pull/568), [PR #569](https://github.com/bounswe/bounswe2026group4/pull/569), [PR #570](https://github.com/bounswe/bounswe2026group4/pull/570), [PR #608](https://github.com/bounswe/bounswe2026group4/pull/608): tested map auto-zoom, map preview scrolling, bottom-tab routing, profile points, badges, badge detail modal behavior, public profile story loading, empty/error states, toast replacement, toast positioning, dismiss behavior, and header home navigation.

#### Manual testing and verification efforts

1. **Mobile auth and protected-route verification**  
   I manually tested login/logout behavior, protected-screen redirects, session persistence, and authenticated-only routes through Expo/device workflows.

2. **Story detail, story deletion, and saved-story verification**  
   I manually verified story detail navigation, story deletion confirmation behavior, feed return behavior after deletion, bookmark toggling, saved-story visibility on own profile, and optimistic unbookmarking behavior.

3. **EDTF submission and profile verification**  
   I manually checked exact-date submission UI behavior, temporal rendering, profile points, earned badges, badge details, and public profile published-story lists.

4. **Map, navigation, and final polish verification**  
   I manually tested map location search, auto-zoom behavior, map preview scrolling, tab navigation between Map/Timeline/Feed, and bottom toast/snackbar behavior around safe areas and bottom navigation.

### 10. Additional Information

I made **74 wiki commits** and contributed to documentation throughout the project. My wiki/documentation work included:

- Personal wiki page setup and early wiki organization.
- Customer Meeting 1 notes cleanup.
- Scenario and use-case documentation.
- Sequence diagram for the Edit Own Story use case.
- Weekly Meeting 7 notes and mobile team meeting notes.
- Lab Reports 4, 6, 7, 8, 9, and 10 contributions.
- MVP observer notes and MVP individual contribution documentation.
- Story Deletion QA/test case documentation.
- Final demo observer notes.
- Final milestone report contribution table updates.
- Sidebar and documentation navigation updates.

- I helped rebalance the team by moving from backend work to the mobile team when the mobile workload increased.

- I contributed to both backend foundations and mobile implementation, which helped me review and align mobile behavior with backend contracts.

- I participated in mobile team coordination around story detail, metadata, saved stories, profile stories, map behavior, navigation, and final polish.

- I reviewed both backend and mobile PRs, giving cross-team feedback on architecture, data contracts, and mobile feature integration.

- I contributed to final milestone readiness through implementation, review, wiki pages, lab reports, QA documentation, observer notes, and final report updates.
