## Sezin Dogan (Frontend)

### 1. Responsibilities:
I focused primarily on frontend development, building the core content browsing and discovery features of the platform. My work spanned the full lifecycle of user-facing features: from the initial registration experience and shared UI components to the feed, story detail, and the search and filter system that the customer emphasized as critical. I also contributed to wiki organization, various design and documentation efforts throughout the project.

### 2. Main Contributions:
* Set up the initial Docker environment for frontend development.
* Implemented the registration page with comprehensive form validation and unit tests.
* Built the feed view with story cards and pagination support.
* Created the story detail page with full narrative display and metadata rendering.
* Implemented the search bar and filter panel with time and location filters.
* Built shared UI components: loading skeletons, error states, empty states, and toaster notifications.
* Fixed navigation issues including duplicate controls and small view responsiveness problems.
* Added story interactions like/comment integration on the detail page.
* Managed wiki organization (both sidebar and home page) throughout the semester to ensure easy navigation.
* Prepared the communication plan documentation.
* Prepared the Milestones Roadmap Document to serve as an overview of our milestone scopes.
* Organised various meeting agendas and tool notes in multiple meetings.
* Acted as the speaker during the stakeholder meetings and clearly communicated our elicitation questions to the stakeholders, ensuring high quality feedback.

### 3. Significant Issues (Top 3 per category):

#### Code-Related:
* [Issue #161](https://github.com/bounswe/bounswe2026group4/issues/161): Implement the search bar and time/location filter panel — a critical filtering feature the customer explicitly demanded, enabling users to discover stories by keyword, date range, and geographic location.
* [Issue #158](https://github.com/bounswe/bounswe2026group4/issues/158): Build the feed view with story cards and pagination — the main content browsing interface that all users land on, requiring performant rendering and correct pagination behavior.
* [Issue #159](https://github.com/bounswe/bounswe2026group4/issues/159): Create the story detail page with full narrative display and metadata — the page where users read full stories, see media, and interact through likes and comments.

#### Non-Code-Related:
* [Issue #41](https://github.com/bounswe/bounswe2026group4/issues/41): Integrated discussed changes into the Functional Requirements document — merging admin and moderator roles into a single role, eliminating redundant requirements, clarifying timeline feature specifications, streamlining complaint and reporting procedures, and ensuring consistency across all functional specifications based on decisions from the second weekly meeting. 
* [Issue #307](https://github.com/bounswe/bounswe2026group4/issues/307): Created and finalized the Communication Plan document, defining team communication channels, response time expectations, and meeting norms for the project.
* [Issue #309](https://github.com/bounswe/bounswe2026group4/issues/309): Organized the wiki home page and sidebar to make project documentation more navigable and consistent for the whole team.

### 4. Pull Requests:
* [PR #137](https://github.com/bounswe/bounswe2026group4/pull/137): Added the initial Dockerized frontend setup with the necessary configuration to run the frontend in a container during local development.
    * No feature-level automated tests needed; verified that the frontend ran correctly in the containerized setup. - No dedicated test file.
* [PR #146](https://github.com/bounswe/bounswe2026group4/pull/146): Implemented the registration page with client-side form validation covering required fields, password strength, and email format, integrated with `POST /auth/register/` via `authService.js`. Addressed review feedback on accessibility (`aria-invalid`, `autoComplete` attributes) and error message logic.
    * Added 22 unit tests covering valid/invalid inputs, validation error states, loading states, and successful form submission. - [`frontend/src/pages/__tests__/RegisterPage.test.jsx`](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/src/pages/__tests__/RegisterPage.test.jsx)
* [PR #232](https://github.com/bounswe/bounswe2026group4/pull/232): Implemented shared UI primitive components — `LoadingSpinner`, `Skeleton`/`SkeletonCard`/`SkeletonPage`, `ErrorState`, `EmptyState`, and a `Toaster`/`ToastProvider`/`useToast` notification system — used consistently across the application. Wired toast notifications into login and registration flows and added a `NotFoundPage` 404 catch-all route.
    * Added tests for `NotFoundPage`, `ErrorState`, `EmptyState`, `LoadingSpinner`, and `Toaster` rendering and behavior. - [`frontend/src/pages/__tests__/NotFoundPage.test.jsx`](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/src/pages/__tests__/NotFoundPage.test.jsx)
* [PR #238](https://github.com/bounswe/bounswe2026group4/pull/238): Implemented the feed view — the main home interface — displaying `StoryCard` components in a 3-column responsive grid with pagination controls, loading skeleton states, and error/empty state handling. Also fixed an `AuthProvider`/`BrowserRouter` ordering bug that caused a white-screen crash.
    * Added tests for `StoryCard` rendering and `storyCardUtils` formatting logic. - [`frontend/src/components/StoryCard.test.jsx`](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/src/components/StoryCard.test.jsx), [`frontend/src/utils/storyCardUtils.test.js`](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/src/utils/storyCardUtils.test.js)
* [PR #247](https://github.com/bounswe/bounswe2026group4/pull/247): Fixed duplicate navigation controls and an unresponsive layout on mobile by removing conflicting nav elements and applying responsive CSS.
    * Verified correct navigation rendering on desktop and mobile viewports. - No dedicated test file.
* [PR #262](https://github.com/bounswe/bounswe2026group4/pull/262): Implemented the story detail page at `/stories/:id`, displaying title, metadata (location, time period, contributor, date), a read-only Leaflet map centered on story coordinates, images, and narrative text. Added `getStoryById(id)` to `storyService.js` and addressed accessibility concerns including `aria-labelledby` and NaN validation for coordinate parsing.
    * Added 22 unit tests for `StoryDetailPage` (loading, loaded, not-found, error, retry, optional fields, time period formats, map/image rendering) and 4 tests for `StoryDetailMap`. - [`frontend/src/pages/tests/StoryDetailPage.test.jsx`](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/src/pages/tests/StoryDetailPage.test.jsx), [`frontend/src/components/StoryDetailMap/tests/StoryDetailMap.test.jsx`](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/src/components/StoryDetailMap/tests/StoryDetailMap.test.jsx)
* [PR #275](https://github.com/bounswe/bounswe2026group4/pull/275): Implemented the frontend search bar and filter panel — the customer's top-priority discovery feature — supporting keyword search, year range, and location filters across both Feed and Map views. Filter state is persisted in the URL for shareable links. Added `useFilterState` and `useDebounce` hooks, and extended `storyService.js` with `/stories/search/` support. Addressed review-flagged issues around backend alignment and year input validation.
    * Added tests for `SearchFilter`, `FilterPanel`, `ActiveFilters`, `SearchBar`, and `useFilterState` covering filter application, clearing, debounce behavior, and rendering states. - [`frontend/src/components/SearchFilter/SearchFilter.test.jsx`](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/src/components/SearchFilter/SearchFilter.test.jsx), [`frontend/src/components/SearchFilter/FilterPanel.test.jsx`](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/src/components/SearchFilter/FilterPanel.test.jsx), [`frontend/src/components/SearchFilter/ActiveFilters.test.jsx`](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/src/components/SearchFilter/ActiveFilters.test.jsx), [`frontend/src/components/SearchFilter/SearchBar.test.jsx`](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/src/components/SearchFilter/SearchBar.test.jsx), [`frontend/src/hooks/__tests__/useFilterState.test.jsx`](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/src/hooks/__tests__/useFilterState.test.jsx)
* [PR #291](https://github.com/bounswe/bounswe2026group4/pull/291): Refined the story card UI with improved visual layout and enforced character limits to prevent card overflow in the feed grid.
    * Verified correct rendering of updated story card styles and character-limit truncation. - No dedicated test file.
* [PR #296](https://github.com/bounswe/bounswe2026group4/pull/296): Refined the story detail page by integrating `LikeButton` (with optimistic updates and unauthenticated fallback) and `CommentSection` (paginated display, add/delete comment form), and decoupling image uploads into a separate `POST /stories/{id}/images/` call for graceful degradation.
    * Added 430+ lines of tests for `CommentSection` (loading, error, CRUD, pagination) and updated `LikeButton.test.jsx` and `StoryDetailPage.test.jsx` with `ToastProvider` wrappers. - [`frontend/src/components/tests/CommentSection.test.jsx`](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/src/components/tests/CommentSection.test.jsx), [`frontend/src/components/tests/LikeButton.test.jsx`](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/src/components/tests/LikeButton.test.jsx), [`frontend/src/pages/tests/StoryDetailPage.test.jsx`](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/src/pages/tests/StoryDetailPage.test.jsx)
* [PR #314](https://github.com/bounswe/bounswe2026group4/pull/314): Made the "Submit Story" button always visible in the navigation bar for better discoverability and UX flow regardless of authentication state.
    * Verified button visibility across authenticated and guest states. - No dedicated test file.
* [PR #339](https://github.com/bounswe/bounswe2026group4/pull/339): Fixed a navigation bar layout conflict on mobile view caused by overlapping element positioning.
    * Verified correct mobile layout rendering after the fix. - No dedicated test file.
* [PR #346](https://github.com/bounswe/bounswe2026group4/pull/346): Increased the number of visible map pins to allow more stories to be displayed on the map simultaneously — directly improving the demo experience.
    * Verified that additional pins rendered correctly on the map view. - No dedicated test file.

#### Reviewed
* [PR #344](https://github.com/bounswe/bounswe2026group4/pull/344): Reviewed the automatic token refresh interceptor — replacing the simple 401 logout handler with a mechanism that attempts `POST /auth/token/refresh/` before logging out, deduplicates concurrent refresh calls using a promise, and retries the original request with the new token while skipping refresh for auth endpoints to avoid circular calls.
* [PR #332](https://github.com/bounswe/bounswe2026group4/pull/332): Reviewed the story deletion flow on the frontend — adding the `deleteStory()` service function in `storyService.js`, an `AlertDialog` confirmation on the story detail page with authorization checks, loading states, toast feedback, and automatic redirect to feed. Tests covered authorization logic, deletion flows, and error handling in `storyService.test.js` and `StoryDetailPage.test.jsx`.
* [PR #290](https://github.com/bounswe/bounswe2026group4/pull/290): Reviewed the auth session persistence fix — persisting tokens and user state in `localStorage` via `tokenStore.js` and restoring user on `AuthContext` mount to prevent login loss on page refresh. Verified consolidation of logout cleanup into a single `tokenStore.clear()` call.
* [PR #250](https://github.com/bounswe/bounswe2026group4/pull/250): Reviewed the story submission form — including a `MapPicker` Leaflet component for coordinate selection, flexible time period inputs, client-side image validation (JPG/PNG, 2MB max), and multipart/form-data submission via `createStory()`. The PR included 16 unit tests.
* [PR #249](https://github.com/bounswe/bounswe2026group4/pull/249): Reviewed the interactive map view — displaying story pins on an OpenStreetMap Leaflet map via `MapView` and `StoryPopup` components, backed by a new `getMapStories()` service call. The PR included 23+ unit tests covering map functionality, popups, and error states.
* [PR #248](https://github.com/bounswe/bounswe2026group4/pull/248): Reviewed the user profile page — displaying account info (username, email, join date, story count) and a paginated grid of submitted stories backed by a new `userService.js`. The PR included 11 unit tests covering loading, success, error, retry, and pagination.
* [PR #239](https://github.com/bounswe/bounswe2026group4/pull/239): Reviewed the app layout shell — introducing a shared `AppLayout` with a persistent header, responsive hamburger menu using `shadcn/ui Sheet`, authentication-aware navigation links, and active route highlighting via `useLocation()`. The PR included 7 unit tests covering authentication states and navigation scenarios.
* [PR #142](https://github.com/bounswe/bounswe2026group4/pull/142): Reviewed the login page implementation — including `authService.js` integration with the Django backend (`POST /auth/login/`), JWT token storage, accessibility improvements (`role="alert"`), and 10 unit tests covering valid/invalid login flows and token handling.

### 5. Additional Information
* Organized 3 meeting agendas and maintained wiki documentation throughout the milestone, keeping team records accessible and up to date.
* Fixed critical UX issues that directly improved the demo experience: enforcing character limits on story cards prevented layout breakage, and increasing the map pin limit ensured more stories were visible during the live demo.
* Coordinated with the backend team on API integration details, bridging alignment between frontend expectations and backend responses throughout the implementation phase.
* Did extensive manual end to end testing on the web app, detected 5 bugs and opened issues for all of them, making sure the related team was informed. 
* Took active roles in all the meetings, ensuring no important points/topics were forgotten or overlooked.
