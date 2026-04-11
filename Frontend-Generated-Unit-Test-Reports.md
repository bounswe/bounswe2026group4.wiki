# Frontend Generated Unit Test Reports

_Auto-generated: 2026-04-11 18:39 UTC — [CI run](https://github.com/bounswe/bounswe2026group4/actions/runs/24288962239)_

**[📄 View full HTML report](https://htmlpreview.github.io/?https://raw.githubusercontent.com/wiki/bounswe/bounswe2026group4/Frontend-Generated-Unit-Test-Reports.html)**

---

**✅ All passed** &nbsp;·&nbsp; 363 passed &nbsp;·&nbsp; 0 failed &nbsp;·&nbsp; 0 skipped &nbsp;·&nbsp; 363 total &nbsp;·&nbsp; 30.68 s

<details>
<summary>Full test list</summary>

| Suite | Test | Status | Duration |
|-------|------|--------|----------|
| `ProtectedRoute` | ProtectedRoute renders children when authenticated | ✅ passed | 53 ms |
| `ProtectedRoute` | ProtectedRoute redirects to /login when unauthenticated | ✅ passed | 10 ms |
| `ProtectedRoute` | ProtectedRoute redirects to /login with from state preserving the original path | ✅ passed | 7 ms |
| `AuthContext` | AuthContext starts unauthenticated with no user | ✅ passed | 42 ms |
| `AuthContext` | AuthContext restores user from localStorage on mount | ✅ passed | 6 ms |
| `AuthContext` | AuthContext login updates user and authentication state | ✅ passed | 252 ms |
| `AuthContext` | AuthContext logout clears auth state and tokens | ✅ passed | 106 ms |
| `AuthContext` | AuthContext login stores user in localStorage | ✅ passed | 48 ms |
| `AuthContext` | AuthContext logout removes user from localStorage | ✅ passed | 71 ms |
| `AuthContext` | AuthContext login failure keeps isAuthenticated false and user null | ✅ passed | 24 ms |
| `AuthContext` | AuthContext clears user when auth:logout event is dispatched | ✅ passed | 37 ms |
| `useAuth` | useAuth throws when used outside AuthProvider | ✅ passed | 16 ms |
| `useAuth` | useAuth returns context value when used inside provider | ✅ passed | 3 ms |
| `useFilterState` | useFilterState returns default values when URL has no params | ✅ passed | 34 ms |
| `useFilterState` | useFilterState parses URL params correctly | ✅ passed | 4 ms |
| `useFilterState` | useFilterState setFilters updates URL params | ✅ passed | 7 ms |
| `useFilterState` | useFilterState setFilters resets page to 1 when non-page params change | ✅ passed | 4 ms |
| `useFilterState` | useFilterState setFilters does NOT reset page when only page changes | ✅ passed | 3 ms |
| `useFilterState` | useFilterState removeFilter removes a single param and resets page | ✅ passed | 5 ms |
| `useFilterState` | useFilterState clearAll removes all params | ✅ passed | 3 ms |
| `useFilterState` | useFilterState setFilters removes param when value is empty string | ✅ passed | 7 ms |
| `useFilterState` | useFilterState hasActiveFilters is true when any filter param is set | ✅ passed | 2 ms |
| `FeedPage` | FeedPage shows loading skeletons while fetching | ✅ passed | 79 ms |
| `FeedPage` | FeedPage renders story cards after successful fetch | ✅ passed | 60 ms |
| `FeedPage` | FeedPage shows empty state when results are empty | ✅ passed | 30 ms |
| `FeedPage` | FeedPage shows 'no results' empty state when filters are active and results are empty | ✅ passed | 39 ms |
| `FeedPage` | FeedPage shows error state when API throws | ✅ passed | 211 ms |
| `FeedPage` | FeedPage retry button calls service again after error | ✅ passed | 168 ms |
| `FeedPage` | FeedPage shows pagination controls when stories are present | ✅ passed | 94 ms |
| `FeedPage` | FeedPage previous button is disabled on page 1 | ✅ passed | 120 ms |
| `FeedPage` | FeedPage next button is disabled when next is null | ✅ passed | 89 ms |
| `FeedPage` | FeedPage next button is enabled when next is not null | ✅ passed | 77 ms |
| `FeedPage` | FeedPage clicking next button fetches page 2 | ✅ passed | 129 ms |
| `FeedPage` | FeedPage clicking previous button fetches previous page | ✅ passed | 209 ms |
| `FeedPage` | FeedPage displays current page and total pages | ✅ passed | 28 ms |
| `FeedPage` | FeedPage shows 'Most Recent' sort button | ✅ passed | 29 ms |
| `FeedPage` | FeedPage renders the page heading | ✅ passed | 49 ms |
| `FeedPage` | FeedPage each story card is a link to /stories/:id | ✅ passed | 45 ms |
| `FeedPage` | FeedPage renders the search bar | ✅ passed | 34 ms |
| `FeedPage` | FeedPage calls getStories with q param from URL | ✅ passed | 22 ms |
| `FeedPage` | FeedPage calls getStories with year filter params from URL | ✅ passed | 22 ms |
| `FeedPage` | FeedPage shows result count when filters are active and stories exist | ✅ passed | 35 ms |
| `LoginPage` | LoginPage renders login form correctly | ✅ passed | 284 ms |
| `LoginPage` | LoginPage shows validation error for empty email | ✅ passed | 105 ms |
| `LoginPage` | LoginPage shows validation error for empty password | ✅ passed | 229 ms |
| `LoginPage` | LoginPage does not submit when email format is invalid | ✅ passed | 241 ms |
| `LoginPage` | LoginPage submits form with valid credentials via auth context | ✅ passed | 281 ms |
| `LoginPage` | LoginPage shows loading state during submission | ✅ passed | 263 ms |
| `LoginPage` | LoginPage shows API error message on login failure | ✅ passed | 210 ms |
| `LoginPage` | LoginPage toggles password visibility | ✅ passed | 40 ms |
| `LoginPage` | LoginPage navigates to home on successful login | ✅ passed | 214 ms |
| `LoginPage` | LoginPage displays API error with role='alert' for accessibility | ✅ passed | 238 ms |
| `LoginPage` | LoginPage navigates to redirect path from location state after login | ✅ passed | 211 ms |
| `LoginPage` | LoginPage has link to registration page | ✅ passed | 29 ms |
| `LoginPage` | LoginPage shows contextual message when redirected from submit-story | ✅ passed | 9 ms |
| `LoginPage` | LoginPage navigates to /submit-story after login when redirected from submit-story | ✅ passed | 186 ms |
| `LoginPage` | LoginPage shows success toast on successful login | ✅ passed | 209 ms |
| `LoginPage` | LoginPage shows error.response.data.detail when message is absent | ✅ passed | 214 ms |
| `LoginPage` | LoginPage shows hardcoded fallback when no response data is available | ✅ passed | 212 ms |
| `LoginPage` | LoginPage redirects away from login page when already authenticated | ✅ passed | 2 ms |
| `MapPage` | MapPage renders the map container | ✅ passed | 78 ms |
| `MapPage` | MapPage shows loading state while fetching | ✅ passed | 19 ms |
| `MapPage` | MapPage renders markers after successful fetch | ✅ passed | 44 ms |
| `MapPage` | MapPage shows error alert when API fails | ✅ passed | 173 ms |
| `MapPage` | MapPage retry button refetches after error | ✅ passed | 161 ms |
| `MapPage` | MapPage shows no markers when API returns empty array | ✅ passed | 7 ms |
| `NotFoundPage` | NotFoundPage renders the 404 heading | ✅ passed | 246 ms |
| `NotFoundPage` | NotFoundPage renders a friendly message | ✅ passed | 58 ms |
| `NotFoundPage` | NotFoundPage renders a description paragraph | ✅ passed | 12 ms |
| `NotFoundPage` | NotFoundPage renders a link back to home | ✅ passed | 28 ms |
| `NotFoundPage` | NotFoundPage navigates to home when the link is clicked | ✅ passed | 50 ms |
| `ProfilePage` | ProfilePage shows loading skeleton while fetching | ✅ passed | 58 ms |
| `ProfilePage` | ProfilePage displays user info after successful fetch | ✅ passed | 88 ms |
| `ProfilePage` | ProfilePage shows story listing coming soon message | ✅ passed | 35 ms |
| `ProfilePage` | ProfilePage shows error state on API failure | ✅ passed | 182 ms |
| `ProfilePage` | ProfilePage retry button re-fetches data after error | ✅ passed | 99 ms |
| `ProfilePage` | ProfilePage displays story count matching published_story_count | ✅ passed | 23 ms |
| `ProfilePage` | ProfilePage displays singular 'story' when published_story_count is 1 | ✅ passed | 18 ms |
| `ProfilePage` | ProfilePage hides bio when not present | ✅ passed | 15 ms |
| `ProfilePage` | ProfilePage hides total_points when zero | ✅ passed | 20 ms |
| `RegisterPage` | RegisterPage renders registration form with all required fields | ✅ passed | 332 ms |
| `RegisterPage` | RegisterPage shows error when username is empty | ✅ passed | 729 ms |
| `RegisterPage` | RegisterPage shows error when email is empty | ✅ passed | 420 ms |
| `RegisterPage` | RegisterPage shows error for invalid email format | ✅ passed | 422 ms |
| `RegisterPage` | RegisterPage shows error when password is empty | ✅ passed | 420 ms |
| `RegisterPage` | RegisterPage shows error when password is too short | ✅ passed | 458 ms |
| `RegisterPage` | RegisterPage shows error when password lacks uppercase letter | ✅ passed | 550 ms |
| `RegisterPage` | RegisterPage shows error when password lacks lowercase letter | ✅ passed | 503 ms |
| `RegisterPage` | RegisterPage shows error when password lacks a number | ✅ passed | 506 ms |
| `RegisterPage` | RegisterPage shows error when confirm password is empty | ✅ passed | 409 ms |
| `RegisterPage` | RegisterPage shows error when passwords do not match | ✅ passed | 453 ms |
| `RegisterPage` | RegisterPage calls register with correct arguments on valid submission | ✅ passed | 410 ms |
| `RegisterPage` | RegisterPage navigates to /login on successful registration | ✅ passed | 419 ms |
| `RegisterPage` | RegisterPage shows success toast on successful registration | ✅ passed | 407 ms |
| `RegisterPage` | RegisterPage shows loading state and disables button during submission | ✅ passed | 390 ms |
| `RegisterPage` | RegisterPage shows generic API error on failure | ✅ passed | 369 ms |
| `RegisterPage` | RegisterPage shows API error with role='alert' for accessibility | ✅ passed | 478 ms |
| `RegisterPage` | RegisterPage displays backend field error for duplicate email | ✅ passed | 466 ms |
| `RegisterPage` | RegisterPage displays backend field error for duplicate username | ✅ passed | 476 ms |
| `RegisterPage` | RegisterPage clears field error when user starts typing in that field | ✅ passed | 107 ms |
| `RegisterPage` | RegisterPage toggles password visibility | ✅ passed | 50 ms |
| `RegisterPage` | RegisterPage toggles confirm password visibility | ✅ passed | 54 ms |
| `RegisterPage` | RegisterPage has a link to the login page | ✅ passed | 24 ms |
| `StoryDetailPage` | StoryDetailPage shows loading skeleton while fetching | ✅ passed | 86 ms |
| `StoryDetailPage` | StoryDetailPage renders story title after successful fetch | ✅ passed | 259 ms |
| `StoryDetailPage` | StoryDetailPage renders location name | ✅ passed | 22 ms |
| `StoryDetailPage` | StoryDetailPage renders formatted time period | ✅ passed | 17 ms |
| `StoryDetailPage` | StoryDetailPage renders submitted date with 'Date added' label | ✅ passed | 11 ms |
| `StoryDetailPage` | StoryDetailPage renders each narrative paragraph separately | ✅ passed | 19 ms |
| `StoryDetailPage` | StoryDetailPage shows not-found state on 404 response | ✅ passed | 14 ms |
| `StoryDetailPage` | StoryDetailPage shows error state on non-404 API failure | ✅ passed | 50 ms |
| `StoryDetailPage` | StoryDetailPage shows API error detail message when provided | ✅ passed | 20 ms |
| `StoryDetailPage` | StoryDetailPage retry button re-fetches the story after error | ✅ passed | 141 ms |
| `StoryDetailPage` | StoryDetailPage stories link is present in loaded state | ✅ passed | 70 ms |
| `StoryDetailPage` | StoryDetailPage stories link is present in not-found state | ✅ passed | 31 ms |
| `StoryDetailPage` | StoryDetailPage stories link is present in error state | ✅ passed | 36 ms |
| `StoryDetailPage` | StoryDetailPage renders contributor name as a link to their profile | ✅ passed | 34 ms |
| `StoryDetailPage` | StoryDetailPage omits contributor name when absent | ✅ passed | 29 ms |
| `StoryDetailPage` | StoryDetailPage renders images from media_items when present | ✅ passed | 35 ms |
| `StoryDetailPage` | StoryDetailPage does not render image section when media_items are absent | ✅ passed | 38 ms |
| `StoryDetailPage` | StoryDetailPage only renders image media_type items, not audio or video | ✅ passed | 40 ms |
| `StoryDetailPage` | StoryDetailPage renders map when coordinates are present | ✅ passed | 24 ms |
| `StoryDetailPage` | StoryDetailPage does not render map when coordinates are absent | ✅ passed | 28 ms |
| `StoryDetailPage` | StoryDetailPage omits location when location_name is absent | ✅ passed | 28 ms |
| `StoryDetailPage` | StoryDetailPage omits date when submitted_at is absent | ✅ passed | 40 ms |
| `StoryDetailPage` | StoryDetailPage calls getStoryById with the correct id from the URL | ✅ passed | 10 ms |
| `StoryDetailPage` | StoryDetailPage renders decade time period correctly | ✅ passed | 15 ms |
| `StoryDetailPage` | StoryDetailPage renders LikeButton with story like data | ✅ passed | 16 ms |
| `StoryDetailPage` | StoryDetailPage renders comment count from CommentSection next to like button | ✅ passed | 22 ms |
| `StoryDetailPage` | StoryDetailPage renders CommentSection with story id | ✅ passed | 15 ms |
| `StoryDetailPage` | StoryDetailPage renders year range time period correctly | ✅ passed | 19 ms |
| `StoryDetailPage` | StoryDetailPage back button navigates to map when navigated from map view | ✅ passed | 54 ms |
| `StoryDetailPage` | StoryDetailPage back button navigates to feed when no from state | ✅ passed | 51 ms |
| `StoryDetailPage` | StoryDetailPage delete story does not show delete button when user is not authenticated | ✅ passed | 44 ms |
| `StoryDetailPage` | StoryDetailPage delete story does not show delete button when user is not the owner or admin | ✅ passed | 24 ms |
| `StoryDetailPage` | StoryDetailPage delete story shows delete button when user is the story owner | ✅ passed | 50 ms |
| `StoryDetailPage` | StoryDetailPage delete story shows delete button when user is admin | ✅ passed | 55 ms |
| `StoryDetailPage` | StoryDetailPage delete story does not delete when confirmation is cancelled | ✅ passed | 138 ms |
| `StoryDetailPage` | StoryDetailPage delete story deletes story and navigates to feed on success | ✅ passed | 138 ms |
| `StoryDetailPage` | StoryDetailPage delete story shows error toast on delete failure | ✅ passed | 136 ms |
| `SubmitStoryPage` | SubmitStoryPage renders all form fields | ✅ passed | 325 ms |
| `SubmitStoryPage` | SubmitStoryPage shows validation errors when submitting empty form | ✅ passed | 118 ms |
| `SubmitStoryPage` | SubmitStoryPage shows year input for exact_year time type | ✅ passed | 22 ms |
| `SubmitStoryPage` | SubmitStoryPage shows year range inputs when year_range is selected | ✅ passed | 82 ms |
| `SubmitStoryPage` | SubmitStoryPage validates year range - start must be before end | ✅ passed | 624 ms |
| `SubmitStoryPage` | SubmitStoryPage validates year range - both years required | ✅ passed | 102 ms |
| `SubmitStoryPage` | SubmitStoryPage rejects image files that are not JPG/PNG | ✅ passed | 21 ms |
| `SubmitStoryPage` | SubmitStoryPage rejects images larger than 2MB | ✅ passed | 20 ms |
| `SubmitStoryPage` | SubmitStoryPage shows image preview for valid image | ✅ passed | 48 ms |
| `SubmitStoryPage` | SubmitStoryPage submits form successfully and navigates | ✅ passed | 400 ms |
| `SubmitStoryPage` | SubmitStoryPage shows API error message on submission failure | ✅ passed | 397 ms |
| `SubmitStoryPage` | SubmitStoryPage renders tag checkboxes | ✅ passed | 21 ms |
| `SubmitStoryPage` | SubmitStoryPage uploads image after story creation when image is selected | ✅ passed | 396 ms |
| `SubmitStoryPage` | SubmitStoryPage navigates and shows error toast when image upload fails after story creation | ✅ passed | 350 ms |
| `SubmitStoryPage` | SubmitStoryPage does not call uploadStoryImage when no image is selected | ✅ passed | 330 ms |
| `SubmitStoryPage` | SubmitStoryPage limits tag selection to 3 | ✅ passed | 126 ms |
| `api` | api service attaches Authorization header when access token exists | ✅ passed | 7 ms |
| `api` | api service does not attach Authorization header when no token exists | ✅ passed | 1 ms |
| `api` | api service clears tokens and navigates to /login on 401 when no refresh token | ✅ passed | 9 ms |
| `api` | api service does not crash when navigationRef.navigate is null on 401 | ✅ passed | 2 ms |
| `api` | api service refreshes token and retries original request on 401 | ✅ passed | 2 ms |
| `api` | api service clears tokens and redirects when refresh fails | ✅ passed | 2 ms |
| `api` | api service does not attempt refresh for auth endpoints | ✅ passed | 2 ms |
| `api` | api service does not retry infinitely if retried request also returns 401 | ✅ passed | 3 ms |
| `api` | api service only makes one refresh request for concurrent 401s | ✅ passed | 3 ms |
| `authService` | authService login calls API and stores tokens via tokenStore | ✅ passed | 7 ms |
| `authService` | authService login does not store tokens on failure | ✅ passed | 3 ms |
| `authService` | authService register calls register endpoint and returns data | ✅ passed | 1 ms |
| `authService` | authService logout calls API with refresh token and clears tokenStore | ✅ passed | 0 ms |
| `authService` | authService logout always resolves even if API call fails | ✅ passed | 1 ms |
| `authService` | authService logout clears tokenStore even when API fails | ✅ passed | 0 ms |
| `storyService` | storyService getStories returns paginated response from API | ✅ passed | 4 ms |
| `storyService` | storyService getStories calls GET /stories/feed/ with default params when no q is provided | ✅ passed | 2 ms |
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
| `tokenStore` | tokenStore stores and retrieves access token | ✅ passed | 7 ms |
| `tokenStore` | tokenStore stores and retrieves refresh token | ✅ passed | 1 ms |
| `tokenStore` | tokenStore clear() resets both tokens to null | ✅ passed | 0 ms |
| `tokenStore` | tokenStore clear() dispatches auth:logout event on window | ✅ passed | 1 ms |
| `tokenStore` | tokenStore setAccessToken persists to localStorage | ✅ passed | 0 ms |
| `tokenStore` | tokenStore setRefreshToken persists to localStorage | ✅ passed | 0 ms |
| `tokenStore` | tokenStore clear() removes tokens and user from localStorage | ✅ passed | 0 ms |
| `tokenStore` | tokenStore reads tokens from localStorage on module load | ✅ passed | 0 ms |
| `AppLayout` | AppLayout renders navbar with public links | ✅ passed | 78 ms |
| `AppLayout` | AppLayout shows Login and Register buttons when unauthenticated | ✅ passed | 23 ms |
| `AppLayout` | AppLayout shows Submit Story link for unauthenticated users | ✅ passed | 19 ms |
| `AppLayout` | AppLayout shows username linking to profile, Logout, and Submit Story when authenticated | ✅ passed | 296 ms |
| `AppLayout` | AppLayout highlights active route | ✅ passed | 16 ms |
| `AppLayout` | AppLayout calls logout and navigates to / on logout click | ✅ passed | 71 ms |
| `AppLayout` | AppLayout renders page content via Outlet | ✅ passed | 7 ms |
| `AppLayout` | AppLayout renders mobile hamburger button | ✅ passed | 9 ms |
| `AppLayout` | AppLayout mobile drawer Login button navigates to /login | ✅ passed | 211 ms |
| `AppLayout` | AppLayout mobile drawer Register button navigates to /register | ✅ passed | 196 ms |
| `MapPicker` | MapPicker renders the map container | ✅ passed | 35 ms |
| `MapPicker` | MapPicker does not show marker when value is null | ✅ passed | 4 ms |
| `MapPicker` | MapPicker shows marker when value is provided | ✅ passed | 7 ms |
| `MapPicker` | MapPicker displays coordinates when value is provided | ✅ passed | 18 ms |
| `MapPicker` | MapPicker shows instruction text when no location selected | ✅ passed | 10 ms |
| `MapPicker` | MapPicker calls onChange when map is clicked | ✅ passed | 5 ms |
| `MapView` | MapView renders the map container | ✅ passed | 32 ms |
| `MapView` | MapView renders markers for each story | ✅ passed | 17 ms |
| `MapView` | MapView renders no markers when stories is empty | ✅ passed | 3 ms |
| `MapView` | MapView shows loading overlay when loading is true | ✅ passed | 138 ms |
| `MapView` | MapView hides loading overlay when loading is false | ✅ passed | 4 ms |
| `MapView` | MapView renders popup content with story title | ✅ passed | 14 ms |
| `MapView` | MapView renders popup with location name | ✅ passed | 5 ms |
| `MapView` | MapView renders popup with read more link | ✅ passed | 81 ms |
| `MapView` | MapView renders popup with time period | ✅ passed | 6 ms |
| `StoryPopup` | StoryPopup renders title, location, and time period | ✅ passed | 46 ms |
| `StoryPopup` | StoryPopup handles missing location_name | ✅ passed | 5 ms |
| `StoryPopup` | StoryPopup 'Read more' links to the correct story URL | ✅ passed | 4 ms |
| `CommentSection` | CommentSection loading and error states shows loading indicator while fetching | ✅ passed | 60 ms |
| `CommentSection` | CommentSection loading and error states shows error message when fetch fails | ✅ passed | 189 ms |
| `CommentSection` | CommentSection comment list rendering shows empty state when no comments | ✅ passed | 15 ms |
| `CommentSection` | CommentSection comment list rendering renders a list of comments with author and text | ✅ passed | 51 ms |
| `CommentSection` | CommentSection comment list rendering displays comments in reverse chronological order (most recent first) | ✅ passed | 57 ms |
| `CommentSection` | CommentSection comment list rendering shows the comment count in the heading | ✅ passed | 58 ms |
| `CommentSection` | CommentSection comment list rendering renders 'Anonymous' for comments without an author username | ✅ passed | 12 ms |
| `CommentSection` | CommentSection unauthenticated user shows a login prompt instead of the comment form | ✅ passed | 33 ms |
| `CommentSection` | CommentSection unauthenticated user login prompt links to /login | ✅ passed | 22 ms |
| `CommentSection` | CommentSection authenticated user shows the comment input form | ✅ passed | 74 ms |
| `CommentSection` | CommentSection authenticated user submits a new comment and shows it at the top | ✅ passed | 266 ms |
| `CommentSection` | CommentSection authenticated user disables submit button and shows loading state during submission | ✅ passed | 147 ms |
| `CommentSection` | CommentSection authenticated user clears the input after successful submission | ✅ passed | 138 ms |
| `CommentSection` | CommentSection authenticated user shows an error message when comment submission fails | ✅ passed | 101 ms |
| `CommentSection` | CommentSection authenticated user disables submit when text is empty | ✅ passed | 27 ms |
| `CommentSection` | CommentSection authenticated user shows delete button only on own comments | ✅ passed | 41 ms |
| `CommentSection` | CommentSection authenticated user clicking delete shows inline confirmation with Delete and Cancel buttons | ✅ passed | 94 ms |
| `CommentSection` | CommentSection authenticated user hides the trash icon while inline confirmation is open | ✅ passed | 75 ms |
| `CommentSection` | CommentSection authenticated user deletes own comment after inline confirmation | ✅ passed | 98 ms |
| `CommentSection` | CommentSection authenticated user cancelling inline confirmation keeps the comment and restores the trash icon | ✅ passed | 94 ms |
| `CommentSection` | CommentSection authenticated user shows an error message when delete fails | ✅ passed | 97 ms |
| `CommentSection` | CommentSection onUserCommentedChange callback calls onUserCommentedChange(false) when the current user has no comments | ✅ passed | 6 ms |
| `CommentSection` | CommentSection onUserCommentedChange callback calls onUserCommentedChange(true) when the current user has a comment | ✅ passed | 59 ms |
| `CommentSection` | CommentSection onUserCommentedChange callback calls onUserCommentedChange(false) when user is unauthenticated | ✅ passed | 5 ms |
| `CommentSection` | CommentSection onUserCommentedChange callback calls onUserCommentedChange(true) after the user posts a new comment | ✅ passed | 97 ms |
| `LikeButton` | LikeButton unauthenticated user displays the like count | ✅ passed | 60 ms |
| `LikeButton` | LikeButton unauthenticated user shows a login prompt instead of a toggle button | ✅ passed | 200 ms |
| `LikeButton` | LikeButton unauthenticated user login prompt links to /login | ✅ passed | 25 ms |
| `LikeButton` | LikeButton authenticated user renders a like button with the current count | ✅ passed | 50 ms |
| `LikeButton` | LikeButton authenticated user shows 'Unlike story' label when already liked | ✅ passed | 22 ms |
| `LikeButton` | LikeButton authenticated user optimistically increments count and calls likeStory on click | ✅ passed | 72 ms |
| `LikeButton` | LikeButton authenticated user optimistically decrements count and calls unlikeStory when unliking | ✅ passed | 30 ms |
| `LikeButton` | LikeButton authenticated user reverts like on API error | ✅ passed | 52 ms |
| `LikeButton` | LikeButton authenticated user reverts unlike on API error | ✅ passed | 46 ms |
| `ActiveFilters` | ActiveFilters renders nothing when no filters are active | ✅ passed | 14 ms |
| `ActiveFilters` | ActiveFilters shows a chip for the search query | ✅ passed | 41 ms |
| `ActiveFilters` | ActiveFilters shows a combined year range chip when both yearFrom and yearTo are set | ✅ passed | 8 ms |
| `ActiveFilters` | ActiveFilters shows 'From N' chip when only yearFrom is set | ✅ passed | 13 ms |
| `ActiveFilters` | ActiveFilters shows 'To N' chip when only yearTo is set | ✅ passed | 6 ms |
| `ActiveFilters` | ActiveFilters shows a location chip | ✅ passed | 9 ms |
| `ActiveFilters` | ActiveFilters shows multiple chips simultaneously | ✅ passed | 20 ms |
| `ActiveFilters` | ActiveFilters shows a Clear all button when any filter is active | ✅ passed | 198 ms |
| `ActiveFilters` | ActiveFilters calls onRemove('q') when search chip X is clicked | ✅ passed | 71 ms |
| `ActiveFilters` | ActiveFilters calls onRemove('year_range') when combined year chip X is clicked | ✅ passed | 42 ms |
| `ActiveFilters` | ActiveFilters calls onRemove('year_from') when From chip X is clicked | ✅ passed | 46 ms |
| `ActiveFilters` | ActiveFilters calls onRemove('location') when location chip X is clicked | ✅ passed | 42 ms |
| `ActiveFilters` | ActiveFilters calls onClearAll when Clear all button is clicked | ✅ passed | 38 ms |
| `FilterPanel` | FilterPanel renders a Filters toggle button | ✅ passed | 246 ms |
| `FilterPanel` | FilterPanel shows active filter count badge when activeCount > 0 | ✅ passed | 30 ms |
| `FilterPanel` | FilterPanel panel is initially hidden | ✅ passed | 5 ms |
| `FilterPanel` | FilterPanel opens the panel when toggle button is clicked | ✅ passed | 86 ms |
| `FilterPanel` | FilterPanel closes the panel after clicking Apply | ✅ passed | 111 ms |
| `FilterPanel` | FilterPanel calls onApply with entered values when Apply is clicked | ✅ passed | 362 ms |
| `FilterPanel` | FilterPanel shows validation error when year is zero or negative | ✅ passed | 208 ms |
| `FilterPanel` | FilterPanel shows validation error when yearFrom > yearTo | ✅ passed | 164 ms |
| `FilterPanel` | FilterPanel resets form and calls onApply with empty values when Reset filters is clicked | ✅ passed | 36 ms |
| `FilterPanel` | FilterPanel initialises form fields from props on mount | ✅ passed | 30 ms |
| `SearchBar` | SearchBar renders a search input | ✅ passed | 233 ms |
| `SearchBar` | SearchBar shows the defaultValue in the input | ✅ passed | 30 ms |
| `SearchBar` | SearchBar shows a clear button only when input has a value | ✅ passed | 99 ms |
| `SearchBar` | SearchBar calls onSearch with empty string when clear button is clicked | ✅ passed | 41 ms |
| `SearchBar` | SearchBar syncs input value when defaultValue prop changes | ✅ passed | 59 ms |
| `SearchBar` | SearchBar debounce behaviour (fake timers) does not call onSearch immediately after input changes | ✅ passed | 18 ms |
| `SearchBar` | SearchBar debounce behaviour (fake timers) calls onSearch after the 300 ms debounce window | ✅ passed | 18 ms |
| `SearchBar` | SearchBar debounce behaviour (fake timers) does not call onSearch on initial mount | ✅ passed | 5 ms |
| `SearchBar` | SearchBar debounce behaviour (fake timers) calls onSearch with the latest value after the user pauses typing | ✅ passed | 18 ms |
| `SearchFilter` | SearchFilter renders search bar and filters button | ✅ passed | 307 ms |
| `SearchFilter` | SearchFilter does not show active filters section when no filters are set | ✅ passed | 28 ms |
| `SearchFilter` | SearchFilter pre-populates search input from URL param q | ✅ passed | 41 ms |
| `SearchFilter` | SearchFilter pre-shows active filter chips from URL params | ✅ passed | 20 ms |
| `SearchFilter` | SearchFilter pre-shows search chip from URL param q | ✅ passed | 12 ms |
| `SearchFilter` | SearchFilter removing a chip removes it from the active filters | ✅ passed | 128 ms |
| `SearchFilter` | SearchFilter Clear all removes all active filters | ✅ passed | 73 ms |
| `SearchFilter` | SearchFilter shows year range chip after applying year filters via panel | ✅ passed | 264 ms |
| `SearchFilter` | SearchFilter shows location chip after applying location filter via panel | ✅ passed | 192 ms |
| `SearchFilter` | SearchFilter shows filter count badge on the Filters button when filters are active | ✅ passed | 33 ms |
| `SearchFilter` | SearchFilter removing the year range chip removes it and clears search input value updates | ✅ passed | 70 ms |
| `StoryDetailMap` | StoryDetailMap renders the map container | ✅ passed | 50 ms |
| `StoryDetailMap` | StoryDetailMap centers the map on the provided coordinates | ✅ passed | 5 ms |
| `StoryDetailMap` | StoryDetailMap renders a marker at the provided coordinates | ✅ passed | 4 ms |
| `StoryDetailMap` | StoryDetailMap uses zoom level 14 | ✅ passed | 4 ms |
| `StoryCard` | truncateAtWord returns the original text when within the limit | ✅ passed | 1 ms |
| `StoryCard` | truncateAtWord truncates at a word boundary and appends ellipsis | ✅ passed | 0 ms |
| `StoryCard` | truncateAtWord does not cut mid-word when a space exists before the limit | ✅ passed | 0 ms |
| `StoryCard` | truncateAtWord hard-cuts a single long word with no spaces | ✅ passed | 0 ms |
| `StoryCard` | formatTimePeriod formats exact_year | ✅ passed | 0 ms |
| `StoryCard` | formatTimePeriod formats approximate_year with c. prefix | ✅ passed | 0 ms |
| `StoryCard` | formatTimePeriod formats decade | ✅ passed | 0 ms |
| `StoryCard` | formatTimePeriod formats year_range | ✅ passed | 0 ms |
| `StoryCard` | formatTimePeriod returns empty string for unknown time_type | ✅ passed | 0 ms |
| `StoryCard` | StoryCard renders the story title | ✅ passed | 74 ms |
| `StoryCard` | StoryCard renders the location name | ✅ passed | 18 ms |
| `StoryCard` | StoryCard renders the formatted time period | ✅ passed | 30 ms |
| `StoryCard` | StoryCard renders preview_text with a trailing ellipsis | ✅ passed | 15 ms |
| `StoryCard` | StoryCard renders nothing for preview when preview_text is absent | ✅ passed | 19 ms |
| `StoryCard` | StoryCard renders the contributor name | ✅ passed | 12 ms |
| `StoryCard` | StoryCard does not render contributor name when absent | ✅ passed | 6 ms |
| `StoryCard` | StoryCard card link points to /stories/:id | ✅ passed | 175 ms |
| `StoryCard` | StoryCard renders year_range time period | ✅ passed | 20 ms |
| `StoryCard` | StoryCard renders approximate_year time period | ✅ passed | 11 ms |
| `StoryCard` | StoryCard renders decade time period | ✅ passed | 9 ms |
| `StoryCard` | StoryCard renders heart as not liked by default | ✅ passed | 9 ms |
| `StoryCard` | StoryCard renders heart as liked when user_has_liked is true | ✅ passed | 8 ms |
| `EmptyState` | EmptyState renders with default props | ✅ passed | 75 ms |
| `EmptyState` | EmptyState displays a custom title | ✅ passed | 8 ms |
| `EmptyState` | EmptyState displays a custom message | ✅ passed | 5 ms |
| `EmptyState` | EmptyState does not render CTA button when actionLabel/onAction are not provided | ✅ passed | 31 ms |
| `EmptyState` | EmptyState renders CTA button when actionLabel and onAction are provided | ✅ passed | 178 ms |
| `EmptyState` | EmptyState calls onAction when CTA button is clicked | ✅ passed | 63 ms |
| `EmptyState` | EmptyState accepts a custom icon component | ✅ passed | 4 ms |
| `EmptyState` | EmptyState does not render CTA if only actionLabel is given without onAction | ✅ passed | 6 ms |
| `ErrorState` | ErrorState renders with default props | ✅ passed | 212 ms |
| `ErrorState` | ErrorState displays a custom title | ✅ passed | 9 ms |
| `ErrorState` | ErrorState displays a custom message | ✅ passed | 6 ms |
| `ErrorState` | ErrorState does not render retry button when onRetry is not provided | ✅ passed | 6 ms |
| `ErrorState` | ErrorState renders retry button when onRetry is provided | ✅ passed | 46 ms |
| `ErrorState` | ErrorState calls onRetry when retry button is clicked | ✅ passed | 56 ms |
| `ErrorState` | ErrorState displays a custom retry label | ✅ passed | 22 ms |
| `ErrorState` | ErrorState has role=alert for accessibility | ✅ passed | 26 ms |
| `LoadingSkeleton` | Skeleton renders without crashing | ✅ passed | 55 ms |
| `LoadingSkeleton` | Skeleton has animate-pulse class | ✅ passed | 3 ms |
| `LoadingSkeleton` | Skeleton merges custom className | ✅ passed | 3 ms |
| `LoadingSkeleton` | SkeletonCard renders multiple skeleton blocks | ✅ passed | 6 ms |
| `LoadingSkeleton` | SkeletonPage renders without crashing | ✅ passed | 9 ms |
| `LoadingSpinner` | LoadingSpinner renders with default props | ✅ passed | 181 ms |
| `LoadingSpinner` | LoadingSpinner displays a custom message | ✅ passed | 9 ms |
| `LoadingSpinner` | LoadingSpinner renders screen-reader text when no message is provided | ✅ passed | 4 ms |
| `LoadingSpinner` | LoadingSpinner applies fullPage class when fullPage prop is true | ✅ passed | 5 ms |
| `LoadingSpinner` | LoadingSpinner does not apply fullPage class by default | ✅ passed | 4 ms |
| `LoadingSpinner` | LoadingSpinner merges custom className | ✅ passed | 3 ms |
| `Toaster` | Toaster renders nothing when there are no toasts | ✅ passed | 43 ms |
| `Toaster` | Toaster shows a success toast | ✅ passed | 259 ms |
| `Toaster` | Toaster shows an error toast | ✅ passed | 80 ms |
| `Toaster` | Toaster shows an info toast | ✅ passed | 56 ms |
| `Toaster` | Toaster dismisses a toast when the dismiss button is clicked | ✅ passed | 103 ms |
| `Toaster` | Toaster auto-dismisses after the specified duration | ✅ passed | 17 ms |
| `Toaster` | useToast throws when used outside ToastProvider | ✅ passed | 8 ms |

</details>

