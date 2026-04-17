# Frontend Generated Unit Test Reports

_Auto-generated: 2026-04-17 20:16 UTC — [CI run](https://github.com/bounswe/bounswe2026group4/actions/runs/24584744557)_

**[📄 View full HTML report](https://htmlpreview.github.io/?https://raw.githubusercontent.com/wiki/bounswe/bounswe2026group4/Frontend-Generated-Unit-Test-Reports.html)**

---

**✅ All passed** &nbsp;·&nbsp; 368 passed &nbsp;·&nbsp; 0 failed &nbsp;·&nbsp; 0 skipped &nbsp;·&nbsp; 368 total &nbsp;·&nbsp; 32.88 s

<details>
<summary>Full test list</summary>

| Suite | Test | Status | Duration |
|-------|------|--------|----------|
| `ProtectedRoute` | ProtectedRoute renders children when authenticated | ✅ passed | 53 ms |
| `ProtectedRoute` | ProtectedRoute redirects to /login when unauthenticated | ✅ passed | 10 ms |
| `ProtectedRoute` | ProtectedRoute redirects to /login with from state preserving the original path | ✅ passed | 6 ms |
| `AuthContext` | AuthContext starts unauthenticated with no user | ✅ passed | 50 ms |
| `AuthContext` | AuthContext restores user from localStorage on mount | ✅ passed | 8 ms |
| `AuthContext` | AuthContext login updates user and authentication state | ✅ passed | 232 ms |
| `AuthContext` | AuthContext logout clears auth state and tokens | ✅ passed | 93 ms |
| `AuthContext` | AuthContext login stores user in localStorage | ✅ passed | 34 ms |
| `AuthContext` | AuthContext logout removes user from localStorage | ✅ passed | 68 ms |
| `AuthContext` | AuthContext login failure keeps isAuthenticated false and user null | ✅ passed | 43 ms |
| `AuthContext` | AuthContext clears user when auth:logout event is dispatched | ✅ passed | 44 ms |
| `useAuth` | useAuth throws when used outside AuthProvider | ✅ passed | 15 ms |
| `useAuth` | useAuth returns context value when used inside provider | ✅ passed | 3 ms |
| `useFilterState` | useFilterState returns default values when URL has no params | ✅ passed | 24 ms |
| `useFilterState` | useFilterState parses URL params correctly | ✅ passed | 3 ms |
| `useFilterState` | useFilterState setFilters updates URL params | ✅ passed | 6 ms |
| `useFilterState` | useFilterState setFilters resets page to 1 when non-page params change | ✅ passed | 4 ms |
| `useFilterState` | useFilterState setFilters does NOT reset page when only page changes | ✅ passed | 4 ms |
| `useFilterState` | useFilterState removeFilter removes a single param and resets page | ✅ passed | 3 ms |
| `useFilterState` | useFilterState clearAll removes all params | ✅ passed | 7 ms |
| `useFilterState` | useFilterState setFilters removes param when value is empty string | ✅ passed | 2 ms |
| `useFilterState` | useFilterState hasActiveFilters is true when any filter param is set | ✅ passed | 2 ms |
| `FeedPage` | FeedPage shows loading skeletons while fetching | ✅ passed | 93 ms |
| `FeedPage` | FeedPage renders story cards after successful fetch | ✅ passed | 73 ms |
| `FeedPage` | FeedPage shows empty state when results are empty | ✅ passed | 26 ms |
| `FeedPage` | FeedPage shows 'no results' empty state when filters are active and results are empty | ✅ passed | 49 ms |
| `FeedPage` | FeedPage shows error state when API throws | ✅ passed | 179 ms |
| `FeedPage` | FeedPage retry button calls service again after error | ✅ passed | 153 ms |
| `FeedPage` | FeedPage shows pagination controls when stories are present | ✅ passed | 86 ms |
| `FeedPage` | FeedPage previous button is disabled on page 1 | ✅ passed | 90 ms |
| `FeedPage` | FeedPage next button is disabled when next is null | ✅ passed | 77 ms |
| `FeedPage` | FeedPage next button is enabled when next is not null | ✅ passed | 68 ms |
| `FeedPage` | FeedPage clicking next button fetches page 2 | ✅ passed | 128 ms |
| `FeedPage` | FeedPage clicking previous button fetches previous page | ✅ passed | 213 ms |
| `FeedPage` | FeedPage displays current page and total pages | ✅ passed | 38 ms |
| `FeedPage` | FeedPage shows 'Most Recent' sort button | ✅ passed | 30 ms |
| `FeedPage` | FeedPage renders the page heading | ✅ passed | 24 ms |
| `FeedPage` | FeedPage each story card is a link to /stories/:id | ✅ passed | 52 ms |
| `FeedPage` | FeedPage renders the search bar | ✅ passed | 41 ms |
| `FeedPage` | FeedPage calls getStories with q param from URL | ✅ passed | 13 ms |
| `FeedPage` | FeedPage calls getStories with year filter params from URL | ✅ passed | 20 ms |
| `FeedPage` | FeedPage shows result count when filters are active and stories exist | ✅ passed | 25 ms |
| `LoginPage` | LoginPage renders login form correctly | ✅ passed | 316 ms |
| `LoginPage` | LoginPage shows validation error for empty email | ✅ passed | 114 ms |
| `LoginPage` | LoginPage shows validation error for empty password | ✅ passed | 228 ms |
| `LoginPage` | LoginPage does not submit when email format is invalid | ✅ passed | 250 ms |
| `LoginPage` | LoginPage submits form with valid credentials via auth context | ✅ passed | 269 ms |
| `LoginPage` | LoginPage shows loading state during submission | ✅ passed | 273 ms |
| `LoginPage` | LoginPage shows API error message on login failure | ✅ passed | 260 ms |
| `LoginPage` | LoginPage toggles password visibility | ✅ passed | 47 ms |
| `LoginPage` | LoginPage navigates to home on successful login | ✅ passed | 227 ms |
| `LoginPage` | LoginPage displays API error with role='alert' for accessibility | ✅ passed | 226 ms |
| `LoginPage` | LoginPage navigates to redirect path from location state after login | ✅ passed | 226 ms |
| `LoginPage` | LoginPage has link to registration page | ✅ passed | 25 ms |
| `LoginPage` | LoginPage shows contextual message when redirected from submit-story | ✅ passed | 8 ms |
| `LoginPage` | LoginPage navigates to /submit-story after login when redirected from submit-story | ✅ passed | 194 ms |
| `LoginPage` | LoginPage shows success toast on successful login | ✅ passed | 211 ms |
| `LoginPage` | LoginPage shows error.response.data.detail when message is absent | ✅ passed | 200 ms |
| `LoginPage` | LoginPage shows hardcoded fallback when no response data is available | ✅ passed | 204 ms |
| `LoginPage` | LoginPage redirects away from login page when already authenticated | ✅ passed | 3 ms |
| `MapPage` | MapPage renders the map container | ✅ passed | 85 ms |
| `MapPage` | MapPage shows loading state while fetching | ✅ passed | 17 ms |
| `MapPage` | MapPage renders markers after successful fetch | ✅ passed | 42 ms |
| `MapPage` | MapPage shows error alert when API fails | ✅ passed | 168 ms |
| `MapPage` | MapPage retry button refetches after error | ✅ passed | 152 ms |
| `MapPage` | MapPage shows no markers when API returns empty array | ✅ passed | 11 ms |
| `NotFoundPage` | NotFoundPage renders the 404 heading | ✅ passed | 249 ms |
| `NotFoundPage` | NotFoundPage renders a friendly message | ✅ passed | 62 ms |
| `NotFoundPage` | NotFoundPage renders a description paragraph | ✅ passed | 12 ms |
| `NotFoundPage` | NotFoundPage renders a link back to home | ✅ passed | 38 ms |
| `NotFoundPage` | NotFoundPage navigates to home when the link is clicked | ✅ passed | 60 ms |
| `ProfilePage` | ProfilePage shows loading skeleton while fetching | ✅ passed | 63 ms |
| `ProfilePage` | ProfilePage displays user info after successful fetch | ✅ passed | 63 ms |
| `ProfilePage` | ProfilePage shows story listing coming soon message | ✅ passed | 24 ms |
| `ProfilePage` | ProfilePage shows error state on API failure | ✅ passed | 177 ms |
| `ProfilePage` | ProfilePage retry button re-fetches data after error | ✅ passed | 100 ms |
| `ProfilePage` | ProfilePage displays story count matching published_story_count | ✅ passed | 14 ms |
| `ProfilePage` | ProfilePage displays singular 'story' when published_story_count is 1 | ✅ passed | 14 ms |
| `ProfilePage` | ProfilePage hides bio when not present | ✅ passed | 26 ms |
| `ProfilePage` | ProfilePage hides total_points when zero | ✅ passed | 25 ms |
| `RegisterPage` | RegisterPage renders registration form with all required fields | ✅ passed | 345 ms |
| `RegisterPage` | RegisterPage shows error when username is empty | ✅ passed | 793 ms |
| `RegisterPage` | RegisterPage shows error when email is empty | ✅ passed | 447 ms |
| `RegisterPage` | RegisterPage shows error for invalid email format | ✅ passed | 391 ms |
| `RegisterPage` | RegisterPage shows error when password is empty | ✅ passed | 340 ms |
| `RegisterPage` | RegisterPage shows error when password is too short | ✅ passed | 379 ms |
| `RegisterPage` | RegisterPage shows error when password lacks uppercase letter | ✅ passed | 512 ms |
| `RegisterPage` | RegisterPage shows error when password lacks lowercase letter | ✅ passed | 534 ms |
| `RegisterPage` | RegisterPage shows error when password lacks a number | ✅ passed | 475 ms |
| `RegisterPage` | RegisterPage shows error when confirm password is empty | ✅ passed | 360 ms |
| `RegisterPage` | RegisterPage shows error when passwords do not match | ✅ passed | 471 ms |
| `RegisterPage` | RegisterPage calls register with correct arguments on valid submission | ✅ passed | 492 ms |
| `RegisterPage` | RegisterPage calls login with email and password after successful registration | ✅ passed | 446 ms |
| `RegisterPage` | RegisterPage navigates to home after successful registration and auto-login | ✅ passed | 416 ms |
| `RegisterPage` | RegisterPage navigates to the original destination after auto-login when 'from' state exists | ✅ passed | 412 ms |
| `RegisterPage` | RegisterPage preserves URL search params (filters) when redirecting after auto-login | ✅ passed | 361 ms |
| `RegisterPage` | RegisterPage shows welcome toast on successful registration and auto-login | ✅ passed | 415 ms |
| `RegisterPage` | RegisterPage navigates to /login with from state when auto-login fails | ✅ passed | 355 ms |
| `RegisterPage` | RegisterPage shows a sign-in guidance toast when auto-login fails | ✅ passed | 462 ms |
| `RegisterPage` | RegisterPage shows loading state and disables button during submission | ✅ passed | 436 ms |
| `RegisterPage` | RegisterPage shows generic API error on failure | ✅ passed | 395 ms |
| `RegisterPage` | RegisterPage shows API error with role='alert' for accessibility | ✅ passed | 472 ms |
| `RegisterPage` | RegisterPage displays backend field error for duplicate email | ✅ passed | 382 ms |
| `RegisterPage` | RegisterPage displays backend field error for duplicate username | ✅ passed | 454 ms |
| `RegisterPage` | RegisterPage clears field error when user starts typing in that field | ✅ passed | 73 ms |
| `RegisterPage` | RegisterPage toggles password visibility | ✅ passed | 50 ms |
| `RegisterPage` | RegisterPage toggles confirm password visibility | ✅ passed | 51 ms |
| `RegisterPage` | RegisterPage has a link to the login page | ✅ passed | 26 ms |
| `StoryDetailPage` | StoryDetailPage shows loading skeleton while fetching | ✅ passed | 93 ms |
| `StoryDetailPage` | StoryDetailPage renders story title after successful fetch | ✅ passed | 311 ms |
| `StoryDetailPage` | StoryDetailPage renders location name | ✅ passed | 32 ms |
| `StoryDetailPage` | StoryDetailPage renders formatted time period | ✅ passed | 20 ms |
| `StoryDetailPage` | StoryDetailPage renders submitted date with 'Date added' label | ✅ passed | 20 ms |
| `StoryDetailPage` | StoryDetailPage renders each narrative paragraph separately | ✅ passed | 20 ms |
| `StoryDetailPage` | StoryDetailPage shows not-found state on 404 response | ✅ passed | 13 ms |
| `StoryDetailPage` | StoryDetailPage shows error state on non-404 API failure | ✅ passed | 46 ms |
| `StoryDetailPage` | StoryDetailPage shows API error detail message when provided | ✅ passed | 21 ms |
| `StoryDetailPage` | StoryDetailPage retry button re-fetches the story after error | ✅ passed | 171 ms |
| `StoryDetailPage` | StoryDetailPage stories link is present in loaded state | ✅ passed | 64 ms |
| `StoryDetailPage` | StoryDetailPage stories link is present in not-found state | ✅ passed | 35 ms |
| `StoryDetailPage` | StoryDetailPage stories link is present in error state | ✅ passed | 31 ms |
| `StoryDetailPage` | StoryDetailPage renders contributor name as a link to their profile | ✅ passed | 43 ms |
| `StoryDetailPage` | StoryDetailPage omits contributor name when absent | ✅ passed | 39 ms |
| `StoryDetailPage` | StoryDetailPage renders images from media_items when present | ✅ passed | 56 ms |
| `StoryDetailPage` | StoryDetailPage does not render image section when media_items are absent | ✅ passed | 41 ms |
| `StoryDetailPage` | StoryDetailPage only renders image media_type items, not audio or video | ✅ passed | 45 ms |
| `StoryDetailPage` | StoryDetailPage renders map when coordinates are present | ✅ passed | 27 ms |
| `StoryDetailPage` | StoryDetailPage does not render map when coordinates are absent | ✅ passed | 35 ms |
| `StoryDetailPage` | StoryDetailPage omits location when location_name is absent | ✅ passed | 22 ms |
| `StoryDetailPage` | StoryDetailPage omits date when submitted_at is absent | ✅ passed | 26 ms |
| `StoryDetailPage` | StoryDetailPage calls getStoryById with the correct id from the URL | ✅ passed | 9 ms |
| `StoryDetailPage` | StoryDetailPage renders decade time period correctly | ✅ passed | 25 ms |
| `StoryDetailPage` | StoryDetailPage renders LikeButton with story like data | ✅ passed | 16 ms |
| `StoryDetailPage` | StoryDetailPage renders comment count from CommentSection next to like button | ✅ passed | 22 ms |
| `StoryDetailPage` | StoryDetailPage renders CommentSection with story id | ✅ passed | 17 ms |
| `StoryDetailPage` | StoryDetailPage renders year range time period correctly | ✅ passed | 20 ms |
| `StoryDetailPage` | StoryDetailPage back button navigates to map when navigated from map view | ✅ passed | 61 ms |
| `StoryDetailPage` | StoryDetailPage back button navigates to feed when no from state | ✅ passed | 58 ms |
| `StoryDetailPage` | StoryDetailPage delete story does not show delete button when user is not authenticated | ✅ passed | 29 ms |
| `StoryDetailPage` | StoryDetailPage delete story does not show delete button when user is not the owner or admin | ✅ passed | 48 ms |
| `StoryDetailPage` | StoryDetailPage delete story shows delete button when user is the story owner | ✅ passed | 49 ms |
| `StoryDetailPage` | StoryDetailPage delete story shows delete button when user is admin | ✅ passed | 48 ms |
| `StoryDetailPage` | StoryDetailPage delete story does not delete when confirmation is cancelled | ✅ passed | 161 ms |
| `StoryDetailPage` | StoryDetailPage delete story deletes story and navigates to feed on success | ✅ passed | 144 ms |
| `StoryDetailPage` | StoryDetailPage delete story shows error toast on delete failure | ✅ passed | 130 ms |
| `SubmitStoryPage` | SubmitStoryPage renders all form fields | ✅ passed | 328 ms |
| `SubmitStoryPage` | SubmitStoryPage shows validation errors when submitting empty form | ✅ passed | 136 ms |
| `SubmitStoryPage` | SubmitStoryPage shows year input for exact_year time type | ✅ passed | 28 ms |
| `SubmitStoryPage` | SubmitStoryPage shows year range inputs when year_range is selected | ✅ passed | 75 ms |
| `SubmitStoryPage` | SubmitStoryPage validates year range - start must be before end | ✅ passed | 676 ms |
| `SubmitStoryPage` | SubmitStoryPage validates year range - both years required | ✅ passed | 91 ms |
| `SubmitStoryPage` | SubmitStoryPage rejects image files that are not JPG/PNG | ✅ passed | 22 ms |
| `SubmitStoryPage` | SubmitStoryPage rejects images larger than 2MB | ✅ passed | 21 ms |
| `SubmitStoryPage` | SubmitStoryPage shows image preview for valid image | ✅ passed | 48 ms |
| `SubmitStoryPage` | SubmitStoryPage submits form successfully and navigates | ✅ passed | 459 ms |
| `SubmitStoryPage` | SubmitStoryPage shows API error message on submission failure | ✅ passed | 409 ms |
| `SubmitStoryPage` | SubmitStoryPage renders tag checkboxes | ✅ passed | 22 ms |
| `SubmitStoryPage` | SubmitStoryPage uploads image after story creation when image is selected | ✅ passed | 380 ms |
| `SubmitStoryPage` | SubmitStoryPage navigates and shows error toast when image upload fails after story creation | ✅ passed | 335 ms |
| `SubmitStoryPage` | SubmitStoryPage does not call uploadStoryImage when no image is selected | ✅ passed | 349 ms |
| `SubmitStoryPage` | SubmitStoryPage limits tag selection to 3 | ✅ passed | 135 ms |
| `api` | api service attaches Authorization header when access token exists | ✅ passed | 5 ms |
| `api` | api service does not attach Authorization header when no token exists | ✅ passed | 0 ms |
| `api` | api service clears tokens and navigates to /login on 401 when no refresh token | ✅ passed | 8 ms |
| `api` | api service does not crash when navigationRef.navigate is null on 401 | ✅ passed | 2 ms |
| `api` | api service refreshes token and retries original request on 401 | ✅ passed | 2 ms |
| `api` | api service clears tokens and redirects when refresh fails | ✅ passed | 2 ms |
| `api` | api service does not attempt refresh for auth endpoints | ✅ passed | 2 ms |
| `api` | api service does not retry infinitely if retried request also returns 401 | ✅ passed | 2 ms |
| `api` | api service only makes one refresh request for concurrent 401s | ✅ passed | 2 ms |
| `authService` | authService login calls API and stores tokens via tokenStore | ✅ passed | 7 ms |
| `authService` | authService login does not store tokens on failure | ✅ passed | 2 ms |
| `authService` | authService register calls register endpoint and returns data | ✅ passed | 0 ms |
| `authService` | authService logout calls API with refresh token and clears tokenStore | ✅ passed | 0 ms |
| `authService` | authService logout always resolves even if API call fails | ✅ passed | 2 ms |
| `authService` | authService logout clears tokenStore even when API fails | ✅ passed | 0 ms |
| `storyService` | storyService getStories returns paginated response from API | ✅ passed | 3 ms |
| `storyService` | storyService getStories calls GET /stories/feed/ with default params when no q is provided | ✅ passed | 1 ms |
| `storyService` | storyService getStories passes custom page param to feed API | ✅ passed | 0 ms |
| `storyService` | storyService getStories passes custom pageSize to feed API | ✅ passed | 0 ms |
| `storyService` | storyService getStories passes yearFrom and yearTo filter params to feed API | ✅ passed | 0 ms |
| `storyService` | storyService getStories passes location filter param to feed API | ✅ passed | 0 ms |
| `storyService` | storyService getStories calls GET /stories/search/ with q param when q is provided | ✅ passed | 0 ms |
| `storyService` | storyService getStories trims whitespace from q before calling search API | ✅ passed | 0 ms |
| `storyService` | storyService getStories passes year and location filters to search API when q and filters are combined | ✅ passed | 0 ms |
| `storyService` | storyService getStories uses feed API when q is empty string | ✅ passed | 1 ms |
| `storyService` | storyService getStories throws on API error | ✅ passed | 2 ms |
| `storyService` | storyService getMapStories calls GET /stories/map/ with empty params by default | ✅ passed | 0 ms |
| `storyService` | storyService getMapStories returns the .results array from paginated response | ✅ passed | 0 ms |
| `storyService` | storyService getMapStories passes yearFrom, yearTo and location filter params to map API | ✅ passed | 0 ms |
| `storyService` | storyService getMapStories calls search API when q is provided and returns stories with coordinates | ✅ passed | 1 ms |
| `storyService` | storyService getMapStories passes year and location filters to search API when q and filters are combined | ✅ passed | 0 ms |
| `storyService` | storyService getMapStories throws on API error | ✅ passed | 0 ms |
| `storyService` | storyService deleteStory calls api.delete with correct URL | ✅ passed | 0 ms |
| `storyService` | storyService deleteStory throws on API error | ✅ passed | 0 ms |
| `tokenStore` | tokenStore stores and retrieves access token | ✅ passed | 4 ms |
| `tokenStore` | tokenStore stores and retrieves refresh token | ✅ passed | 0 ms |
| `tokenStore` | tokenStore clear() resets both tokens to null | ✅ passed | 0 ms |
| `tokenStore` | tokenStore clear() dispatches auth:logout event on window | ✅ passed | 1 ms |
| `tokenStore` | tokenStore setAccessToken persists to localStorage | ✅ passed | 0 ms |
| `tokenStore` | tokenStore setRefreshToken persists to localStorage | ✅ passed | 0 ms |
| `tokenStore` | tokenStore clear() removes tokens and user from localStorage | ✅ passed | 0 ms |
| `tokenStore` | tokenStore reads tokens from localStorage on module load | ✅ passed | 0 ms |
| `AppLayout` | AppLayout renders navbar with public links | ✅ passed | 100 ms |
| `AppLayout` | AppLayout shows Login and Register buttons when unauthenticated | ✅ passed | 23 ms |
| `AppLayout` | AppLayout shows Submit Story link for unauthenticated users | ✅ passed | 16 ms |
| `AppLayout` | AppLayout shows username linking to profile, Logout, and Submit Story when authenticated | ✅ passed | 307 ms |
| `AppLayout` | AppLayout highlights active route | ✅ passed | 18 ms |
| `AppLayout` | AppLayout calls logout and navigates to / on logout click | ✅ passed | 61 ms |
| `AppLayout` | AppLayout renders page content via Outlet | ✅ passed | 11 ms |
| `AppLayout` | AppLayout renders mobile hamburger button | ✅ passed | 12 ms |
| `AppLayout` | AppLayout mobile drawer Login button navigates to /login | ✅ passed | 260 ms |
| `AppLayout` | AppLayout mobile drawer Register button navigates to /register | ✅ passed | 184 ms |
| `MapPicker` | MapPicker renders the map container | ✅ passed | 36 ms |
| `MapPicker` | MapPicker does not show marker when value is null | ✅ passed | 5 ms |
| `MapPicker` | MapPicker shows marker when value is provided | ✅ passed | 5 ms |
| `MapPicker` | MapPicker displays coordinates when value is provided | ✅ passed | 10 ms |
| `MapPicker` | MapPicker shows instruction text when no location selected | ✅ passed | 5 ms |
| `MapPicker` | MapPicker calls onChange when map is clicked | ✅ passed | 6 ms |
| `MapView` | MapView renders the map container | ✅ passed | 36 ms |
| `MapView` | MapView renders markers for each story | ✅ passed | 17 ms |
| `MapView` | MapView renders no markers when stories is empty | ✅ passed | 2 ms |
| `MapView` | MapView shows loading overlay when loading is true | ✅ passed | 141 ms |
| `MapView` | MapView hides loading overlay when loading is false | ✅ passed | 3 ms |
| `MapView` | MapView renders popup content with story title | ✅ passed | 11 ms |
| `MapView` | MapView renders popup with location name | ✅ passed | 5 ms |
| `MapView` | MapView renders popup with read more link | ✅ passed | 79 ms |
| `MapView` | MapView renders popup with time period | ✅ passed | 6 ms |
| `StoryPopup` | StoryPopup renders title, location, and time period | ✅ passed | 42 ms |
| `StoryPopup` | StoryPopup handles missing location_name | ✅ passed | 5 ms |
| `StoryPopup` | StoryPopup 'Read more' links to the correct story URL | ✅ passed | 4 ms |
| `CommentSection` | CommentSection loading and error states shows loading indicator while fetching | ✅ passed | 64 ms |
| `CommentSection` | CommentSection loading and error states shows error message when fetch fails | ✅ passed | 249 ms |
| `CommentSection` | CommentSection comment list rendering shows empty state when no comments | ✅ passed | 15 ms |
| `CommentSection` | CommentSection comment list rendering renders a list of comments with author and text | ✅ passed | 65 ms |
| `CommentSection` | CommentSection comment list rendering displays comments in reverse chronological order (most recent first) | ✅ passed | 77 ms |
| `CommentSection` | CommentSection comment list rendering shows the comment count in the heading | ✅ passed | 85 ms |
| `CommentSection` | CommentSection comment list rendering renders 'Anonymous' for comments without an author username | ✅ passed | 15 ms |
| `CommentSection` | CommentSection unauthenticated user shows a login prompt instead of the comment form | ✅ passed | 28 ms |
| `CommentSection` | CommentSection unauthenticated user login prompt links to /login | ✅ passed | 28 ms |
| `CommentSection` | CommentSection authenticated user shows the comment input form | ✅ passed | 115 ms |
| `CommentSection` | CommentSection authenticated user submits a new comment and shows it at the top | ✅ passed | 265 ms |
| `CommentSection` | CommentSection authenticated user disables submit button and shows loading state during submission | ✅ passed | 140 ms |
| `CommentSection` | CommentSection authenticated user clears the input after successful submission | ✅ passed | 112 ms |
| `CommentSection` | CommentSection authenticated user shows an error message when comment submission fails | ✅ passed | 111 ms |
| `CommentSection` | CommentSection authenticated user disables submit when text is empty | ✅ passed | 22 ms |
| `CommentSection` | CommentSection authenticated user shows delete button only on own comments | ✅ passed | 29 ms |
| `CommentSection` | CommentSection authenticated user clicking delete shows inline confirmation with Delete and Cancel buttons | ✅ passed | 93 ms |
| `CommentSection` | CommentSection authenticated user hides the trash icon while inline confirmation is open | ✅ passed | 66 ms |
| `CommentSection` | CommentSection authenticated user deletes own comment after inline confirmation | ✅ passed | 101 ms |
| `CommentSection` | CommentSection authenticated user cancelling inline confirmation keeps the comment and restores the trash icon | ✅ passed | 94 ms |
| `CommentSection` | CommentSection authenticated user shows an error message when delete fails | ✅ passed | 98 ms |
| `CommentSection` | CommentSection onUserCommentedChange callback calls onUserCommentedChange(false) when the current user has no comments | ✅ passed | 5 ms |
| `CommentSection` | CommentSection onUserCommentedChange callback calls onUserCommentedChange(true) when the current user has a comment | ✅ passed | 57 ms |
| `CommentSection` | CommentSection onUserCommentedChange callback calls onUserCommentedChange(false) when user is unauthenticated | ✅ passed | 6 ms |
| `CommentSection` | CommentSection onUserCommentedChange callback calls onUserCommentedChange(true) after the user posts a new comment | ✅ passed | 150 ms |
| `LikeButton` | LikeButton unauthenticated user displays the like count | ✅ passed | 56 ms |
| `LikeButton` | LikeButton unauthenticated user shows a login prompt instead of a toggle button | ✅ passed | 194 ms |
| `LikeButton` | LikeButton unauthenticated user login prompt links to /login | ✅ passed | 26 ms |
| `LikeButton` | LikeButton authenticated user renders a like button with the current count | ✅ passed | 48 ms |
| `LikeButton` | LikeButton authenticated user shows 'Unlike story' label when already liked | ✅ passed | 23 ms |
| `LikeButton` | LikeButton authenticated user optimistically increments count and calls likeStory on click | ✅ passed | 59 ms |
| `LikeButton` | LikeButton authenticated user optimistically decrements count and calls unlikeStory when unliking | ✅ passed | 30 ms |
| `LikeButton` | LikeButton authenticated user reverts like on API error | ✅ passed | 48 ms |
| `LikeButton` | LikeButton authenticated user reverts unlike on API error | ✅ passed | 39 ms |
| `ActiveFilters` | ActiveFilters renders nothing when no filters are active | ✅ passed | 20 ms |
| `ActiveFilters` | ActiveFilters shows a chip for the search query | ✅ passed | 44 ms |
| `ActiveFilters` | ActiveFilters shows a combined year range chip when both yearFrom and yearTo are set | ✅ passed | 8 ms |
| `ActiveFilters` | ActiveFilters shows 'From N' chip when only yearFrom is set | ✅ passed | 10 ms |
| `ActiveFilters` | ActiveFilters shows 'To N' chip when only yearTo is set | ✅ passed | 5 ms |
| `ActiveFilters` | ActiveFilters shows a location chip | ✅ passed | 5 ms |
| `ActiveFilters` | ActiveFilters shows multiple chips simultaneously | ✅ passed | 12 ms |
| `ActiveFilters` | ActiveFilters shows a Clear all button when any filter is active | ✅ passed | 195 ms |
| `ActiveFilters` | ActiveFilters calls onRemove('q') when search chip X is clicked | ✅ passed | 74 ms |
| `ActiveFilters` | ActiveFilters calls onRemove('year_range') when combined year chip X is clicked | ✅ passed | 42 ms |
| `ActiveFilters` | ActiveFilters calls onRemove('year_from') when From chip X is clicked | ✅ passed | 29 ms |
| `ActiveFilters` | ActiveFilters calls onRemove('location') when location chip X is clicked | ✅ passed | 42 ms |
| `ActiveFilters` | ActiveFilters calls onClearAll when Clear all button is clicked | ✅ passed | 24 ms |
| `FilterPanel` | FilterPanel renders a Filters toggle button | ✅ passed | 266 ms |
| `FilterPanel` | FilterPanel shows active filter count badge when activeCount > 0 | ✅ passed | 40 ms |
| `FilterPanel` | FilterPanel panel is initially hidden | ✅ passed | 6 ms |
| `FilterPanel` | FilterPanel opens the panel when toggle button is clicked | ✅ passed | 106 ms |
| `FilterPanel` | FilterPanel closes the panel after clicking Apply | ✅ passed | 121 ms |
| `FilterPanel` | FilterPanel calls onApply with entered values when Apply is clicked | ✅ passed | 338 ms |
| `FilterPanel` | FilterPanel shows validation error when year is zero or negative | ✅ passed | 152 ms |
| `FilterPanel` | FilterPanel shows validation error when yearFrom > yearTo | ✅ passed | 194 ms |
| `FilterPanel` | FilterPanel resets form and calls onApply with empty values when Reset filters is clicked | ✅ passed | 49 ms |
| `FilterPanel` | FilterPanel initialises form fields from props on mount | ✅ passed | 55 ms |
| `SearchBar` | SearchBar renders a search input | ✅ passed | 211 ms |
| `SearchBar` | SearchBar shows the defaultValue in the input | ✅ passed | 37 ms |
| `SearchBar` | SearchBar shows a clear button only when input has a value | ✅ passed | 130 ms |
| `SearchBar` | SearchBar calls onSearch with empty string when clear button is clicked | ✅ passed | 46 ms |
| `SearchBar` | SearchBar syncs input value when defaultValue prop changes | ✅ passed | 53 ms |
| `SearchBar` | SearchBar debounce behaviour (fake timers) does not call onSearch immediately after input changes | ✅ passed | 27 ms |
| `SearchBar` | SearchBar debounce behaviour (fake timers) calls onSearch after the 300 ms debounce window | ✅ passed | 18 ms |
| `SearchBar` | SearchBar debounce behaviour (fake timers) does not call onSearch on initial mount | ✅ passed | 4 ms |
| `SearchBar` | SearchBar debounce behaviour (fake timers) calls onSearch with the latest value after the user pauses typing | ✅ passed | 18 ms |
| `SearchFilter` | SearchFilter renders search bar and filters button | ✅ passed | 257 ms |
| `SearchFilter` | SearchFilter does not show active filters section when no filters are set | ✅ passed | 13 ms |
| `SearchFilter` | SearchFilter pre-populates search input from URL param q | ✅ passed | 51 ms |
| `SearchFilter` | SearchFilter pre-shows active filter chips from URL params | ✅ passed | 17 ms |
| `SearchFilter` | SearchFilter pre-shows search chip from URL param q | ✅ passed | 11 ms |
| `SearchFilter` | SearchFilter removing a chip removes it from the active filters | ✅ passed | 120 ms |
| `SearchFilter` | SearchFilter Clear all removes all active filters | ✅ passed | 73 ms |
| `SearchFilter` | SearchFilter shows year range chip after applying year filters via panel | ✅ passed | 296 ms |
| `SearchFilter` | SearchFilter shows location chip after applying location filter via panel | ✅ passed | 154 ms |
| `SearchFilter` | SearchFilter shows filter count badge on the Filters button when filters are active | ✅ passed | 40 ms |
| `SearchFilter` | SearchFilter removing the year range chip removes it and clears search input value updates | ✅ passed | 59 ms |
| `StoryCard` | truncateAtWord returns the original text when within the limit | ✅ passed | 4 ms |
| `StoryCard` | truncateAtWord truncates at a word boundary and appends ellipsis | ✅ passed | 0 ms |
| `StoryCard` | truncateAtWord does not cut mid-word when a space exists before the limit | ✅ passed | 0 ms |
| `StoryCard` | truncateAtWord hard-cuts a single long word with no spaces | ✅ passed | 0 ms |
| `StoryCard` | formatTimePeriod formats exact_year | ✅ passed | 0 ms |
| `StoryCard` | formatTimePeriod formats approximate_year with c. prefix | ✅ passed | 1 ms |
| `StoryCard` | formatTimePeriod formats decade | ✅ passed | 0 ms |
| `StoryCard` | formatTimePeriod formats year_range | ✅ passed | 0 ms |
| `StoryCard` | formatTimePeriod returns empty string for unknown time_type | ✅ passed | 0 ms |
| `StoryCard` | StoryCard renders the story title | ✅ passed | 75 ms |
| `StoryCard` | StoryCard renders the location name | ✅ passed | 11 ms |
| `StoryCard` | StoryCard renders the formatted time period | ✅ passed | 7 ms |
| `StoryCard` | StoryCard renders preview_text with a trailing ellipsis | ✅ passed | 7 ms |
| `StoryCard` | StoryCard renders nothing for preview when preview_text is absent | ✅ passed | 8 ms |
| `StoryCard` | StoryCard renders the contributor name | ✅ passed | 15 ms |
| `StoryCard` | StoryCard does not render contributor name when absent | ✅ passed | 7 ms |
| `StoryCard` | StoryCard card link points to /stories/:id | ✅ passed | 172 ms |
| `StoryCard` | StoryCard renders year_range time period | ✅ passed | 14 ms |
| `StoryCard` | StoryCard renders approximate_year time period | ✅ passed | 13 ms |
| `StoryCard` | StoryCard renders decade time period | ✅ passed | 8 ms |
| `StoryCard` | StoryCard renders heart as not liked by default | ✅ passed | 8 ms |
| `StoryCard` | StoryCard renders heart as liked when user_has_liked is true | ✅ passed | 9 ms |
| `StoryDetailMap` | StoryDetailMap renders the map container | ✅ passed | 36 ms |
| `StoryDetailMap` | StoryDetailMap centers the map on the provided coordinates | ✅ passed | 5 ms |
| `StoryDetailMap` | StoryDetailMap renders a marker at the provided coordinates | ✅ passed | 3 ms |
| `StoryDetailMap` | StoryDetailMap uses zoom level 14 | ✅ passed | 3 ms |
| `EmptyState` | EmptyState renders with default props | ✅ passed | 51 ms |
| `EmptyState` | EmptyState displays a custom title | ✅ passed | 5 ms |
| `EmptyState` | EmptyState displays a custom message | ✅ passed | 3 ms |
| `EmptyState` | EmptyState does not render CTA button when actionLabel/onAction are not provided | ✅ passed | 5 ms |
| `EmptyState` | EmptyState renders CTA button when actionLabel and onAction are provided | ✅ passed | 166 ms |
| `EmptyState` | EmptyState calls onAction when CTA button is clicked | ✅ passed | 90 ms |
| `EmptyState` | EmptyState accepts a custom icon component | ✅ passed | 10 ms |
| `EmptyState` | EmptyState does not render CTA if only actionLabel is given without onAction | ✅ passed | 5 ms |
| `ErrorState` | ErrorState renders with default props | ✅ passed | 210 ms |
| `ErrorState` | ErrorState displays a custom title | ✅ passed | 6 ms |
| `ErrorState` | ErrorState displays a custom message | ✅ passed | 5 ms |
| `ErrorState` | ErrorState does not render retry button when onRetry is not provided | ✅ passed | 5 ms |
| `ErrorState` | ErrorState renders retry button when onRetry is provided | ✅ passed | 40 ms |
| `ErrorState` | ErrorState calls onRetry when retry button is clicked | ✅ passed | 55 ms |
| `ErrorState` | ErrorState displays a custom retry label | ✅ passed | 21 ms |
| `ErrorState` | ErrorState has role=alert for accessibility | ✅ passed | 29 ms |
| `LoadingSkeleton` | Skeleton renders without crashing | ✅ passed | 34 ms |
| `LoadingSkeleton` | Skeleton has animate-pulse class | ✅ passed | 3 ms |
| `LoadingSkeleton` | Skeleton merges custom className | ✅ passed | 3 ms |
| `LoadingSkeleton` | SkeletonCard renders multiple skeleton blocks | ✅ passed | 6 ms |
| `LoadingSkeleton` | SkeletonPage renders without crashing | ✅ passed | 17 ms |
| `LoadingSpinner` | LoadingSpinner renders with default props | ✅ passed | 226 ms |
| `LoadingSpinner` | LoadingSpinner displays a custom message | ✅ passed | 9 ms |
| `LoadingSpinner` | LoadingSpinner renders screen-reader text when no message is provided | ✅ passed | 5 ms |
| `LoadingSpinner` | LoadingSpinner applies fullPage class when fullPage prop is true | ✅ passed | 4 ms |
| `LoadingSpinner` | LoadingSpinner does not apply fullPage class by default | ✅ passed | 3 ms |
| `LoadingSpinner` | LoadingSpinner merges custom className | ✅ passed | 2 ms |
| `Toaster` | Toaster renders nothing when there are no toasts | ✅ passed | 42 ms |
| `Toaster` | Toaster shows a success toast | ✅ passed | 282 ms |
| `Toaster` | Toaster shows an error toast | ✅ passed | 56 ms |
| `Toaster` | Toaster shows an info toast | ✅ passed | 44 ms |
| `Toaster` | Toaster dismisses a toast when the dismiss button is clicked | ✅ passed | 92 ms |
| `Toaster` | Toaster auto-dismisses after the specified duration | ✅ passed | 13 ms |
| `Toaster` | useToast throws when used outside ToastProvider | ✅ passed | 8 ms |

</details>

