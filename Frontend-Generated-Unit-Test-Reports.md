# Frontend Generated Unit Test Reports

_Auto-generated: 2026-04-18 19:40 UTC — [CI run](https://github.com/bounswe/bounswe2026group4/actions/runs/24612338052)_

**[📄 View full HTML report](https://htmlpreview.github.io/?https://raw.githubusercontent.com/wiki/bounswe/bounswe2026group4/Frontend-Generated-Unit-Test-Reports.html)**

---

**✅ All passed** &nbsp;·&nbsp; 384 passed &nbsp;·&nbsp; 0 failed &nbsp;·&nbsp; 0 skipped &nbsp;·&nbsp; 384 total &nbsp;·&nbsp; 34.72 s

<details>
<summary>Full test list</summary>

| Suite | Test | Status | Duration |
|-------|------|--------|----------|
| `ProtectedRoute` | ProtectedRoute renders children when authenticated | ✅ passed | 39 ms |
| `ProtectedRoute` | ProtectedRoute redirects to /login when unauthenticated | ✅ passed | 8 ms |
| `ProtectedRoute` | ProtectedRoute redirects to /login with from state preserving the original path | ✅ passed | 4 ms |
| `AuthContext` | AuthContext starts unauthenticated with no user | ✅ passed | 66 ms |
| `AuthContext` | AuthContext restores user from localStorage on mount | ✅ passed | 7 ms |
| `AuthContext` | AuthContext login updates user and authentication state | ✅ passed | 242 ms |
| `AuthContext` | AuthContext logout clears auth state and tokens | ✅ passed | 88 ms |
| `AuthContext` | AuthContext login stores user in localStorage | ✅ passed | 35 ms |
| `AuthContext` | AuthContext logout removes user from localStorage | ✅ passed | 71 ms |
| `AuthContext` | AuthContext login failure keeps isAuthenticated false and user null | ✅ passed | 22 ms |
| `AuthContext` | AuthContext clears user when auth:logout event is dispatched | ✅ passed | 40 ms |
| `useAuth` | useAuth throws when used outside AuthProvider | ✅ passed | 16 ms |
| `useAuth` | useAuth returns context value when used inside provider | ✅ passed | 3 ms |
| `useFilterState` | useFilterState returns default values when URL has no params | ✅ passed | 21 ms |
| `useFilterState` | useFilterState parses URL params correctly | ✅ passed | 2 ms |
| `useFilterState` | useFilterState setFilters updates URL params | ✅ passed | 6 ms |
| `useFilterState` | useFilterState setFilters resets page to 1 when non-page params change | ✅ passed | 4 ms |
| `useFilterState` | useFilterState setFilters does NOT reset page when only page changes | ✅ passed | 3 ms |
| `useFilterState` | useFilterState removeFilter removes a single param and resets page | ✅ passed | 3 ms |
| `useFilterState` | useFilterState clearAll removes all params | ✅ passed | 3 ms |
| `useFilterState` | useFilterState setFilters removes param when value is empty string | ✅ passed | 2 ms |
| `useFilterState` | useFilterState hasActiveFilters is true when any filter param is set | ✅ passed | 2 ms |
| `FeedPage` | FeedPage shows loading skeletons while fetching | ✅ passed | 108 ms |
| `FeedPage` | FeedPage renders story cards after successful fetch | ✅ passed | 76 ms |
| `FeedPage` | FeedPage shows empty state when results are empty | ✅ passed | 31 ms |
| `FeedPage` | FeedPage shows 'no results' empty state when filters are active and results are empty | ✅ passed | 43 ms |
| `FeedPage` | FeedPage shows error state when API throws | ✅ passed | 189 ms |
| `FeedPage` | FeedPage retry button calls service again after error | ✅ passed | 154 ms |
| `FeedPage` | FeedPage shows pagination controls when stories are present | ✅ passed | 98 ms |
| `FeedPage` | FeedPage previous button is disabled on page 1 | ✅ passed | 103 ms |
| `FeedPage` | FeedPage next button is disabled when next is null | ✅ passed | 71 ms |
| `FeedPage` | FeedPage next button is enabled when next is not null | ✅ passed | 63 ms |
| `FeedPage` | FeedPage clicking next button fetches page 2 | ✅ passed | 128 ms |
| `FeedPage` | FeedPage clicking previous button fetches previous page | ✅ passed | 213 ms |
| `FeedPage` | FeedPage displays current page and total pages | ✅ passed | 33 ms |
| `FeedPage` | FeedPage shows 'Most Recent' sort button | ✅ passed | 29 ms |
| `FeedPage` | FeedPage renders the page heading | ✅ passed | 27 ms |
| `FeedPage` | FeedPage each story card is a link to /stories/:id | ✅ passed | 51 ms |
| `FeedPage` | FeedPage renders the search bar | ✅ passed | 44 ms |
| `FeedPage` | FeedPage calls getStories with q param from URL | ✅ passed | 22 ms |
| `FeedPage` | FeedPage calls getStories with year filter params from URL | ✅ passed | 17 ms |
| `FeedPage` | FeedPage shows result count when filters are active and stories exist | ✅ passed | 32 ms |
| `LoginPage` | LoginPage renders login form correctly | ✅ passed | 333 ms |
| `LoginPage` | LoginPage shows validation error for empty email | ✅ passed | 114 ms |
| `LoginPage` | LoginPage shows validation error for empty password | ✅ passed | 301 ms |
| `LoginPage` | LoginPage does not submit when email format is invalid | ✅ passed | 274 ms |
| `LoginPage` | LoginPage submits form with valid credentials via auth context | ✅ passed | 280 ms |
| `LoginPage` | LoginPage shows loading state during submission | ✅ passed | 254 ms |
| `LoginPage` | LoginPage shows API error message on login failure | ✅ passed | 259 ms |
| `LoginPage` | LoginPage toggles password visibility | ✅ passed | 40 ms |
| `LoginPage` | LoginPage navigates to home on successful login | ✅ passed | 222 ms |
| `LoginPage` | LoginPage displays API error with role='alert' for accessibility | ✅ passed | 253 ms |
| `LoginPage` | LoginPage navigates to redirect path from location state after login | ✅ passed | 212 ms |
| `LoginPage` | LoginPage has link to registration page | ✅ passed | 25 ms |
| `LoginPage` | LoginPage shows contextual message when redirected from submit-story | ✅ passed | 7 ms |
| `LoginPage` | LoginPage navigates to /submit-story after login when redirected from submit-story | ✅ passed | 212 ms |
| `LoginPage` | LoginPage shows success toast on successful login | ✅ passed | 205 ms |
| `LoginPage` | LoginPage shows error.response.data.detail when message is absent | ✅ passed | 229 ms |
| `LoginPage` | LoginPage shows hardcoded fallback when no response data is available | ✅ passed | 249 ms |
| `LoginPage` | LoginPage redirects away from login page when already authenticated | ✅ passed | 4 ms |
| `MapPage` | MapPage renders the map container | ✅ passed | 87 ms |
| `MapPage` | MapPage shows loading state while fetching | ✅ passed | 18 ms |
| `MapPage` | MapPage renders markers after successful fetch | ✅ passed | 43 ms |
| `MapPage` | MapPage shows error alert when API fails | ✅ passed | 166 ms |
| `MapPage` | MapPage retry button refetches after error | ✅ passed | 156 ms |
| `MapPage` | MapPage shows no markers when API returns empty array | ✅ passed | 11 ms |
| `NotFoundPage` | NotFoundPage renders the 404 heading | ✅ passed | 250 ms |
| `NotFoundPage` | NotFoundPage renders a friendly message | ✅ passed | 42 ms |
| `NotFoundPage` | NotFoundPage renders a description paragraph | ✅ passed | 11 ms |
| `NotFoundPage` | NotFoundPage renders a link back to home | ✅ passed | 24 ms |
| `NotFoundPage` | NotFoundPage navigates to home when the link is clicked | ✅ passed | 42 ms |
| `ProfilePage` | ProfilePage shows loading skeleton while fetching | ✅ passed | 71 ms |
| `ProfilePage` | ProfilePage displays user info after successful fetch | ✅ passed | 87 ms |
| `ProfilePage` | ProfilePage shows story listing coming soon message | ✅ passed | 26 ms |
| `ProfilePage` | ProfilePage shows error state on API failure | ✅ passed | 240 ms |
| `ProfilePage` | ProfilePage retry button re-fetches data after error | ✅ passed | 104 ms |
| `ProfilePage` | ProfilePage displays story count matching published_story_count | ✅ passed | 16 ms |
| `ProfilePage` | ProfilePage displays singular 'story' when published_story_count is 1 | ✅ passed | 23 ms |
| `ProfilePage` | ProfilePage hides bio when not present | ✅ passed | 21 ms |
| `ProfilePage` | ProfilePage hides total_points when zero | ✅ passed | 20 ms |
| `RegisterPage` | RegisterPage renders registration form with all required fields | ✅ passed | 436 ms |
| `RegisterPage` | RegisterPage shows error when username is empty | ✅ passed | 790 ms |
| `RegisterPage` | RegisterPage shows error when email is empty | ✅ passed | 622 ms |
| `RegisterPage` | RegisterPage shows error for invalid email format | ✅ passed | 529 ms |
| `RegisterPage` | RegisterPage shows error when password is empty | ✅ passed | 426 ms |
| `RegisterPage` | RegisterPage shows error when password is too short | ✅ passed | 377 ms |
| `RegisterPage` | RegisterPage shows error when password lacks uppercase letter | ✅ passed | 453 ms |
| `RegisterPage` | RegisterPage shows error when password lacks lowercase letter | ✅ passed | 510 ms |
| `RegisterPage` | RegisterPage shows error when password lacks a number | ✅ passed | 504 ms |
| `RegisterPage` | RegisterPage shows error when confirm password is empty | ✅ passed | 478 ms |
| `RegisterPage` | RegisterPage shows error when passwords do not match | ✅ passed | 502 ms |
| `RegisterPage` | RegisterPage calls register with correct arguments on valid submission | ✅ passed | 459 ms |
| `RegisterPage` | RegisterPage calls login with email and password after successful registration | ✅ passed | 474 ms |
| `RegisterPage` | RegisterPage navigates to home after successful registration and auto-login | ✅ passed | 411 ms |
| `RegisterPage` | RegisterPage navigates to the original destination after auto-login when 'from' state exists | ✅ passed | 368 ms |
| `RegisterPage` | RegisterPage preserves URL search params (filters) when redirecting after auto-login | ✅ passed | 395 ms |
| `RegisterPage` | RegisterPage shows welcome toast on successful registration and auto-login | ✅ passed | 425 ms |
| `RegisterPage` | RegisterPage navigates to /login with from state when auto-login fails | ✅ passed | 472 ms |
| `RegisterPage` | RegisterPage shows a sign-in guidance toast when auto-login fails | ✅ passed | 422 ms |
| `RegisterPage` | RegisterPage shows loading state and disables button during submission | ✅ passed | 450 ms |
| `RegisterPage` | RegisterPage shows generic API error on failure | ✅ passed | 421 ms |
| `RegisterPage` | RegisterPage shows API error with role='alert' for accessibility | ✅ passed | 397 ms |
| `RegisterPage` | RegisterPage displays backend field error for duplicate email | ✅ passed | 561 ms |
| `RegisterPage` | RegisterPage displays backend field error for duplicate username | ✅ passed | 457 ms |
| `RegisterPage` | RegisterPage clears field error when user starts typing in that field | ✅ passed | 64 ms |
| `RegisterPage` | RegisterPage toggles password visibility | ✅ passed | 46 ms |
| `RegisterPage` | RegisterPage toggles confirm password visibility | ✅ passed | 59 ms |
| `RegisterPage` | RegisterPage has a link to the login page | ✅ passed | 22 ms |
| `StoryDetailPage` | StoryDetailPage shows loading skeleton while fetching | ✅ passed | 88 ms |
| `StoryDetailPage` | StoryDetailPage renders story title after successful fetch | ✅ passed | 311 ms |
| `StoryDetailPage` | StoryDetailPage renders location name | ✅ passed | 42 ms |
| `StoryDetailPage` | StoryDetailPage renders formatted time period | ✅ passed | 45 ms |
| `StoryDetailPage` | StoryDetailPage renders submitted date with 'Date added' label | ✅ passed | 22 ms |
| `StoryDetailPage` | StoryDetailPage renders each narrative paragraph separately | ✅ passed | 28 ms |
| `StoryDetailPage` | StoryDetailPage shows not-found state on 404 response | ✅ passed | 18 ms |
| `StoryDetailPage` | StoryDetailPage shows error state on non-404 API failure | ✅ passed | 73 ms |
| `StoryDetailPage` | StoryDetailPage shows API error detail message when provided | ✅ passed | 22 ms |
| `StoryDetailPage` | StoryDetailPage retry button re-fetches the story after error | ✅ passed | 190 ms |
| `StoryDetailPage` | StoryDetailPage stories link is present in loaded state | ✅ passed | 88 ms |
| `StoryDetailPage` | StoryDetailPage stories link is present in not-found state | ✅ passed | 40 ms |
| `StoryDetailPage` | StoryDetailPage stories link is present in error state | ✅ passed | 49 ms |
| `StoryDetailPage` | StoryDetailPage renders contributor name as a link to their profile | ✅ passed | 46 ms |
| `StoryDetailPage` | StoryDetailPage omits contributor name when absent | ✅ passed | 49 ms |
| `StoryDetailPage` | StoryDetailPage renders images from media_items when present | ✅ passed | 52 ms |
| `StoryDetailPage` | StoryDetailPage does not render image section when media_items are absent | ✅ passed | 40 ms |
| `StoryDetailPage` | StoryDetailPage only renders image media_type items, not audio or video | ✅ passed | 49 ms |
| `StoryDetailPage` | StoryDetailPage renders map when coordinates are present | ✅ passed | 18 ms |
| `StoryDetailPage` | StoryDetailPage does not render map when coordinates are absent | ✅ passed | 59 ms |
| `StoryDetailPage` | StoryDetailPage omits location when location_name is absent | ✅ passed | 44 ms |
| `StoryDetailPage` | StoryDetailPage omits date when submitted_at is absent | ✅ passed | 60 ms |
| `StoryDetailPage` | StoryDetailPage calls getStoryById with the correct id from the URL | ✅ passed | 12 ms |
| `StoryDetailPage` | StoryDetailPage renders decade time period correctly | ✅ passed | 20 ms |
| `StoryDetailPage` | StoryDetailPage renders LikeButton with story like data | ✅ passed | 20 ms |
| `StoryDetailPage` | StoryDetailPage renders comment count from CommentSection next to like button | ✅ passed | 49 ms |
| `StoryDetailPage` | StoryDetailPage renders CommentSection with story id | ✅ passed | 40 ms |
| `StoryDetailPage` | StoryDetailPage renders year range time period correctly | ✅ passed | 22 ms |
| `StoryDetailPage` | StoryDetailPage back button navigates to map when navigated from map view | ✅ passed | 62 ms |
| `StoryDetailPage` | StoryDetailPage back button navigates to feed when no from state | ✅ passed | 76 ms |
| `StoryDetailPage` | StoryDetailPage delete story does not show delete button when user is not authenticated | ✅ passed | 55 ms |
| `StoryDetailPage` | StoryDetailPage delete story does not show delete button when user is not the owner or admin | ✅ passed | 51 ms |
| `StoryDetailPage` | StoryDetailPage delete story shows delete button when user is the story owner | ✅ passed | 61 ms |
| `StoryDetailPage` | StoryDetailPage delete story shows delete button when user is admin | ✅ passed | 56 ms |
| `StoryDetailPage` | StoryDetailPage delete story does not delete when confirmation is cancelled | ✅ passed | 198 ms |
| `StoryDetailPage` | StoryDetailPage delete story deletes story and navigates to feed on success | ✅ passed | 159 ms |
| `StoryDetailPage` | StoryDetailPage delete story shows error toast on delete failure | ✅ passed | 174 ms |
| `SubmitStoryPage` | SubmitStoryPage renders all form fields | ✅ passed | 304 ms |
| `SubmitStoryPage` | SubmitStoryPage shows validation errors when submitting empty form | ✅ passed | 109 ms |
| `SubmitStoryPage` | SubmitStoryPage shows year input for exact_year time type | ✅ passed | 23 ms |
| `SubmitStoryPage` | SubmitStoryPage shows year range inputs when year_range is selected | ✅ passed | 75 ms |
| `SubmitStoryPage` | SubmitStoryPage validates year range - start must be before end | ✅ passed | 691 ms |
| `SubmitStoryPage` | SubmitStoryPage validates year range - both years required | ✅ passed | 97 ms |
| `SubmitStoryPage` | SubmitStoryPage rejects image files that are not JPG/PNG | ✅ passed | 21 ms |
| `SubmitStoryPage` | SubmitStoryPage rejects images larger than 2MB | ✅ passed | 21 ms |
| `SubmitStoryPage` | SubmitStoryPage shows image preview for valid image | ✅ passed | 51 ms |
| `SubmitStoryPage` | SubmitStoryPage submits form successfully and navigates | ✅ passed | 387 ms |
| `SubmitStoryPage` | SubmitStoryPage shows API error message on submission failure | ✅ passed | 401 ms |
| `SubmitStoryPage` | SubmitStoryPage renders tag checkboxes | ✅ passed | 16 ms |
| `SubmitStoryPage` | SubmitStoryPage uploads image after story creation when image is selected | ✅ passed | 413 ms |
| `SubmitStoryPage` | SubmitStoryPage navigates and shows error toast when image upload fails after story creation | ✅ passed | 395 ms |
| `SubmitStoryPage` | SubmitStoryPage does not call uploadStoryImage when no image is selected | ✅ passed | 324 ms |
| `SubmitStoryPage` | SubmitStoryPage limits tag selection to 3 | ✅ passed | 133 ms |
| `api` | api service attaches Authorization header when access token exists | ✅ passed | 6 ms |
| `api` | api service does not attach Authorization header when no token exists | ✅ passed | 1 ms |
| `api` | api service clears tokens and navigates to /login on 401 when no refresh token | ✅ passed | 10 ms |
| `api` | api service does not crash when navigationRef.navigate is null on 401 | ✅ passed | 2 ms |
| `api` | api service refreshes token and retries original request on 401 | ✅ passed | 2 ms |
| `api` | api service clears tokens and redirects when refresh fails | ✅ passed | 5 ms |
| `api` | api service does not attempt refresh for auth endpoints | ✅ passed | 2 ms |
| `api` | api service does not retry infinitely if retried request also returns 401 | ✅ passed | 5 ms |
| `api` | api service only makes one refresh request for concurrent 401s | ✅ passed | 2 ms |
| `authService` | authService login calls API and stores tokens via tokenStore | ✅ passed | 4 ms |
| `authService` | authService login does not store tokens on failure | ✅ passed | 1 ms |
| `authService` | authService register calls register endpoint and returns data | ✅ passed | 0 ms |
| `authService` | authService logout calls API with refresh token and clears tokenStore | ✅ passed | 0 ms |
| `authService` | authService logout always resolves even if API call fails | ✅ passed | 1 ms |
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
| `storyService` | storyService getStories throws on API error | ✅ passed | 1 ms |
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
| `AppLayout` | AppLayout renders navbar with public links | ✅ passed | 95 ms |
| `AppLayout` | AppLayout shows Login and Register buttons when unauthenticated | ✅ passed | 25 ms |
| `AppLayout` | AppLayout shows Submit Story link for unauthenticated users | ✅ passed | 16 ms |
| `AppLayout` | AppLayout shows username linking to profile, Logout, and Submit Story when authenticated | ✅ passed | 262 ms |
| `AppLayout` | AppLayout highlights active route | ✅ passed | 21 ms |
| `AppLayout` | AppLayout calls logout and navigates to / on logout click | ✅ passed | 92 ms |
| `AppLayout` | AppLayout renders page content via Outlet | ✅ passed | 13 ms |
| `AppLayout` | AppLayout renders mobile hamburger button | ✅ passed | 11 ms |
| `AppLayout` | AppLayout mobile drawer Login button navigates to /login | ✅ passed | 259 ms |
| `AppLayout` | AppLayout mobile drawer Register button navigates to /register | ✅ passed | 160 ms |
| `CommentSection` | CommentSection loading and error states shows loading indicator while fetching | ✅ passed | 63 ms |
| `CommentSection` | CommentSection loading and error states shows error message when fetch fails | ✅ passed | 223 ms |
| `CommentSection` | CommentSection comment list rendering shows empty state when no comments | ✅ passed | 15 ms |
| `CommentSection` | CommentSection comment list rendering renders a list of comments with author and text | ✅ passed | 56 ms |
| `CommentSection` | CommentSection comment list rendering displays comments in reverse chronological order (most recent first) | ✅ passed | 79 ms |
| `CommentSection` | CommentSection comment list rendering shows the comment count in the heading | ✅ passed | 91 ms |
| `CommentSection` | CommentSection comment list rendering renders 'Anonymous' for comments without an author username | ✅ passed | 14 ms |
| `CommentSection` | CommentSection unauthenticated user shows a login prompt instead of the comment form | ✅ passed | 37 ms |
| `CommentSection` | CommentSection unauthenticated user login prompt links to /login | ✅ passed | 42 ms |
| `CommentSection` | CommentSection authenticated user shows the comment input form | ✅ passed | 63 ms |
| `CommentSection` | CommentSection authenticated user submits a new comment and shows it at the top | ✅ passed | 324 ms |
| `CommentSection` | CommentSection authenticated user disables submit button and shows loading state during submission | ✅ passed | 189 ms |
| `CommentSection` | CommentSection authenticated user clears the input after successful submission | ✅ passed | 113 ms |
| `CommentSection` | CommentSection authenticated user shows an error message when comment submission fails | ✅ passed | 132 ms |
| `CommentSection` | CommentSection authenticated user disables submit when text is empty | ✅ passed | 26 ms |
| `CommentSection` | CommentSection authenticated user shows delete button only on own comments | ✅ passed | 45 ms |
| `CommentSection` | CommentSection authenticated user clicking delete shows inline confirmation with Delete and Cancel buttons | ✅ passed | 100 ms |
| `CommentSection` | CommentSection authenticated user hides the trash icon while inline confirmation is open | ✅ passed | 105 ms |
| `CommentSection` | CommentSection authenticated user deletes own comment after inline confirmation | ✅ passed | 123 ms |
| `CommentSection` | CommentSection authenticated user cancelling inline confirmation keeps the comment and restores the trash icon | ✅ passed | 146 ms |
| `CommentSection` | CommentSection authenticated user shows an error message when delete fails | ✅ passed | 132 ms |
| `CommentSection` | CommentSection onUserCommentedChange callback calls onUserCommentedChange(false) when the current user has no comments | ✅ passed | 9 ms |
| `CommentSection` | CommentSection onUserCommentedChange callback calls onUserCommentedChange(true) when the current user has a comment | ✅ passed | 56 ms |
| `CommentSection` | CommentSection onUserCommentedChange callback calls onUserCommentedChange(false) when user is unauthenticated | ✅ passed | 6 ms |
| `CommentSection` | CommentSection onUserCommentedChange callback calls onUserCommentedChange(true) after the user posts a new comment | ✅ passed | 109 ms |
| `LikeButton` | LikeButton unauthenticated user displays the like count | ✅ passed | 64 ms |
| `LikeButton` | LikeButton unauthenticated user shows a login prompt instead of a toggle button | ✅ passed | 178 ms |
| `LikeButton` | LikeButton unauthenticated user login prompt links to /login | ✅ passed | 23 ms |
| `LikeButton` | LikeButton authenticated user renders a like button with the current count | ✅ passed | 47 ms |
| `LikeButton` | LikeButton authenticated user shows 'Unlike story' label when already liked | ✅ passed | 31 ms |
| `LikeButton` | LikeButton authenticated user optimistically increments count and calls likeStory on click | ✅ passed | 74 ms |
| `LikeButton` | LikeButton authenticated user optimistically decrements count and calls unlikeStory when unliking | ✅ passed | 39 ms |
| `LikeButton` | LikeButton authenticated user reverts like on API error | ✅ passed | 48 ms |
| `LikeButton` | LikeButton authenticated user reverts unlike on API error | ✅ passed | 50 ms |
| `MapPicker` | MapPicker renders the map container | ✅ passed | 33 ms |
| `MapPicker` | MapPicker does not show marker when value is null | ✅ passed | 5 ms |
| `MapPicker` | MapPicker shows marker when value is provided | ✅ passed | 5 ms |
| `MapPicker` | MapPicker displays coordinates when value is provided | ✅ passed | 9 ms |
| `MapPicker` | MapPicker shows instruction text when no location selected | ✅ passed | 4 ms |
| `MapPicker` | MapPicker calls onChange when map is clicked | ✅ passed | 5 ms |
| `MapView` | MapView renders the map container | ✅ passed | 33 ms |
| `MapView` | MapView renders markers for each story | ✅ passed | 28 ms |
| `MapView` | MapView renders no markers when stories is empty | ✅ passed | 4 ms |
| `MapView` | MapView shows loading overlay when loading is true | ✅ passed | 132 ms |
| `MapView` | MapView hides loading overlay when loading is false | ✅ passed | 2 ms |
| `MapView` | MapView renders popup content with story title | ✅ passed | 6 ms |
| `MapView` | MapView renders popup with location name | ✅ passed | 9 ms |
| `MapView` | MapView renders popup with read more link | ✅ passed | 67 ms |
| `MapView` | MapView renders popup with time period | ✅ passed | 5 ms |
| `StoryPopup` | StoryPopup renders title, location, and time period | ✅ passed | 42 ms |
| `StoryPopup` | StoryPopup handles missing location_name | ✅ passed | 5 ms |
| `StoryPopup` | StoryPopup 'Read more' links to the correct story URL | ✅ passed | 5 ms |
| `ActiveFilters` | ActiveFilters renders nothing when no filters are active | ✅ passed | 33 ms |
| `ActiveFilters` | ActiveFilters shows a chip for the search query | ✅ passed | 44 ms |
| `ActiveFilters` | ActiveFilters shows a combined year range chip when both yearFrom and yearTo are set | ✅ passed | 9 ms |
| `ActiveFilters` | ActiveFilters shows 'From N' chip when only yearFrom is set | ✅ passed | 13 ms |
| `ActiveFilters` | ActiveFilters shows 'To N' chip when only yearTo is set | ✅ passed | 10 ms |
| `ActiveFilters` | ActiveFilters shows a location chip | ✅ passed | 8 ms |
| `ActiveFilters` | ActiveFilters shows multiple chips simultaneously | ✅ passed | 10 ms |
| `ActiveFilters` | ActiveFilters shows a Clear all button when any filter is active | ✅ passed | 196 ms |
| `ActiveFilters` | ActiveFilters calls onRemove('q') when search chip X is clicked | ✅ passed | 73 ms |
| `ActiveFilters` | ActiveFilters calls onRemove('year_range') when combined year chip X is clicked | ✅ passed | 41 ms |
| `ActiveFilters` | ActiveFilters calls onRemove('year_from') when From chip X is clicked | ✅ passed | 35 ms |
| `ActiveFilters` | ActiveFilters calls onRemove('location') when location chip X is clicked | ✅ passed | 37 ms |
| `ActiveFilters` | ActiveFilters calls onClearAll when Clear all button is clicked | ✅ passed | 53 ms |
| `FilterPanel` | FilterPanel renders a Filters toggle button | ✅ passed | 272 ms |
| `FilterPanel` | FilterPanel shows active filter count badge when activeCount > 0 | ✅ passed | 31 ms |
| `FilterPanel` | FilterPanel panel is initially hidden | ✅ passed | 6 ms |
| `FilterPanel` | FilterPanel opens the panel when toggle button is clicked | ✅ passed | 105 ms |
| `FilterPanel` | FilterPanel closes the panel after clicking Apply | ✅ passed | 130 ms |
| `FilterPanel` | FilterPanel calls onApply with entered values when Apply is clicked | ✅ passed | 329 ms |
| `FilterPanel` | FilterPanel shows validation error when year is zero or negative | ✅ passed | 173 ms |
| `FilterPanel` | FilterPanel shows validation error when yearFrom > yearTo | ✅ passed | 197 ms |
| `FilterPanel` | FilterPanel resets form and calls onApply with empty values when Reset filters is clicked | ✅ passed | 54 ms |
| `FilterPanel` | FilterPanel initialises form fields from props on mount | ✅ passed | 33 ms |
| `SearchBar` | SearchBar renders a search input | ✅ passed | 237 ms |
| `SearchBar` | SearchBar shows the defaultValue in the input | ✅ passed | 34 ms |
| `SearchBar` | SearchBar shows a clear button only when input has a value | ✅ passed | 109 ms |
| `SearchBar` | SearchBar calls onSearch with empty string when clear button is clicked | ✅ passed | 50 ms |
| `SearchBar` | SearchBar syncs input value when defaultValue prop changes | ✅ passed | 64 ms |
| `SearchBar` | SearchBar debounce behaviour (fake timers) does not call onSearch immediately after input changes | ✅ passed | 20 ms |
| `SearchBar` | SearchBar debounce behaviour (fake timers) calls onSearch after the 300 ms debounce window | ✅ passed | 17 ms |
| `SearchBar` | SearchBar debounce behaviour (fake timers) does not call onSearch on initial mount | ✅ passed | 5 ms |
| `SearchBar` | SearchBar debounce behaviour (fake timers) calls onSearch with the latest value after the user pauses typing | ✅ passed | 17 ms |
| `SearchFilter` | SearchFilter renders search bar and filters button | ✅ passed | 291 ms |
| `SearchFilter` | SearchFilter does not show active filters section when no filters are set | ✅ passed | 15 ms |
| `SearchFilter` | SearchFilter pre-populates search input from URL param q | ✅ passed | 44 ms |
| `SearchFilter` | SearchFilter pre-shows active filter chips from URL params | ✅ passed | 22 ms |
| `SearchFilter` | SearchFilter pre-shows search chip from URL param q | ✅ passed | 13 ms |
| `SearchFilter` | SearchFilter removing a chip removes it from the active filters | ✅ passed | 138 ms |
| `SearchFilter` | SearchFilter Clear all removes all active filters | ✅ passed | 79 ms |
| `SearchFilter` | SearchFilter shows year range chip after applying year filters via panel | ✅ passed | 266 ms |
| `SearchFilter` | SearchFilter shows location chip after applying location filter via panel | ✅ passed | 235 ms |
| `SearchFilter` | SearchFilter shows filter count badge on the Filters button when filters are active | ✅ passed | 27 ms |
| `SearchFilter` | SearchFilter removing the year range chip removes it and clears search input value updates | ✅ passed | 48 ms |
| `StoryCard` | truncateAtWord returns the original text when within the limit | ✅ passed | 2 ms |
| `StoryCard` | truncateAtWord truncates at a word boundary and appends ellipsis | ✅ passed | 0 ms |
| `StoryCard` | truncateAtWord does not cut mid-word when a space exists before the limit | ✅ passed | 0 ms |
| `StoryCard` | truncateAtWord hard-cuts a single long word with no spaces | ✅ passed | 0 ms |
| `StoryCard` | formatTimePeriod formats exact_year | ✅ passed | 0 ms |
| `StoryCard` | formatTimePeriod formats approximate_year with c. prefix | ✅ passed | 0 ms |
| `StoryCard` | formatTimePeriod formats decade | ✅ passed | 0 ms |
| `StoryCard` | formatTimePeriod formats year_range | ✅ passed | 0 ms |
| `StoryCard` | formatTimePeriod returns empty string for unknown time_type | ✅ passed | 0 ms |
| `StoryCard` | StoryCard renders the story title | ✅ passed | 68 ms |
| `StoryCard` | StoryCard renders the location name | ✅ passed | 11 ms |
| `StoryCard` | StoryCard renders the formatted time period | ✅ passed | 14 ms |
| `StoryCard` | StoryCard renders preview_text with a trailing ellipsis | ✅ passed | 13 ms |
| `StoryCard` | StoryCard renders nothing for preview when preview_text is absent | ✅ passed | 10 ms |
| `StoryCard` | StoryCard renders the contributor name | ✅ passed | 18 ms |
| `StoryCard` | StoryCard does not render contributor name when absent | ✅ passed | 8 ms |
| `StoryCard` | StoryCard card link points to /stories/:id | ✅ passed | 162 ms |
| `StoryCard` | StoryCard renders year_range time period | ✅ passed | 14 ms |
| `StoryCard` | StoryCard renders approximate_year time period | ✅ passed | 8 ms |
| `StoryCard` | StoryCard renders decade time period | ✅ passed | 8 ms |
| `StoryCard` | StoryCard renders heart as not liked by default | ✅ passed | 8 ms |
| `StoryCard` | StoryCard renders heart as liked when user_has_liked is true | ✅ passed | 8 ms |
| `StoryDetailMap` | StoryDetailMap renders the map container | ✅ passed | 34 ms |
| `StoryDetailMap` | StoryDetailMap centers the map on the provided coordinates | ✅ passed | 5 ms |
| `StoryDetailMap` | StoryDetailMap renders a marker at the provided coordinates | ✅ passed | 2 ms |
| `StoryDetailMap` | StoryDetailMap uses zoom level 14 | ✅ passed | 3 ms |
| `StructuredData` | StructuredData renders a <script type='application/ld+json'> tag | ✅ passed | 37 ms |
| `StructuredData` | StructuredData returns null when neither story nor user is provided | ✅ passed | 1 ms |
| `StructuredData` | StructuredData escapes </script> sequences in user-supplied content | ✅ passed | 4 ms |
| `StructuredData` | StructuredData story mapping includes author.name when contributor_name is present | ✅ passed | 5 ms |
| `StructuredData` | StructuredData story mapping omits author entirely when contributor_name is null (anonymous story) | ✅ passed | 3 ms |
| `StructuredData` | StructuredData story mapping does not emit image/audio/video keys when there are no media items | ✅ passed | 4 ms |
| `StructuredData` | StructuredData story mapping does not emit keywords when tags are absent or empty | ✅ passed | 8 ms |
| `StructuredData` | StructuredData story mapping emits keywords when tags are provided | ✅ passed | 3 ms |
| `StructuredData` | StructuredData story mapping splits mixed media items into image/audio/video arrays | ✅ passed | 3 ms |
| `StructuredData` | StructuredData story mapping temporal coverage derivation exact_year yields the year as a string | ✅ passed | 3 ms |
| `StructuredData` | StructuredData story mapping temporal coverage derivation approximate_year yields the year as a string | ✅ passed | 3 ms |
| `StructuredData` | StructuredData story mapping temporal coverage derivation decade yields start/end of the decade | ✅ passed | 3 ms |
| `StructuredData` | StructuredData story mapping temporal coverage derivation year_range yields start/end | ✅ passed | 2 ms |
| `StructuredData` | StructuredData story mapping temporal coverage derivation prefers temporal_coverage_iso8601 from the API over derivation | ✅ passed | 2 ms |
| `StructuredData` | StructuredData user mapping emits Person with name and the canonical @id | ✅ passed | 2 ms |
| `StructuredData` | StructuredData user mapping omits name when username is null (privacy) | ✅ passed | 2 ms |
| `EmptyState` | EmptyState renders with default props | ✅ passed | 62 ms |
| `EmptyState` | EmptyState displays a custom title | ✅ passed | 6 ms |
| `EmptyState` | EmptyState displays a custom message | ✅ passed | 4 ms |
| `EmptyState` | EmptyState does not render CTA button when actionLabel/onAction are not provided | ✅ passed | 10 ms |
| `EmptyState` | EmptyState renders CTA button when actionLabel and onAction are provided | ✅ passed | 171 ms |
| `EmptyState` | EmptyState calls onAction when CTA button is clicked | ✅ passed | 51 ms |
| `EmptyState` | EmptyState accepts a custom icon component | ✅ passed | 3 ms |
| `EmptyState` | EmptyState does not render CTA if only actionLabel is given without onAction | ✅ passed | 3 ms |
| `ErrorState` | ErrorState renders with default props | ✅ passed | 220 ms |
| `ErrorState` | ErrorState displays a custom title | ✅ passed | 5 ms |
| `ErrorState` | ErrorState displays a custom message | ✅ passed | 4 ms |
| `ErrorState` | ErrorState does not render retry button when onRetry is not provided | ✅ passed | 6 ms |
| `ErrorState` | ErrorState renders retry button when onRetry is provided | ✅ passed | 44 ms |
| `ErrorState` | ErrorState calls onRetry when retry button is clicked | ✅ passed | 50 ms |
| `ErrorState` | ErrorState displays a custom retry label | ✅ passed | 32 ms |
| `ErrorState` | ErrorState has role=alert for accessibility | ✅ passed | 34 ms |
| `LoadingSkeleton` | Skeleton renders without crashing | ✅ passed | 37 ms |
| `LoadingSkeleton` | Skeleton has animate-pulse class | ✅ passed | 3 ms |
| `LoadingSkeleton` | Skeleton merges custom className | ✅ passed | 3 ms |
| `LoadingSkeleton` | SkeletonCard renders multiple skeleton blocks | ✅ passed | 6 ms |
| `LoadingSkeleton` | SkeletonPage renders without crashing | ✅ passed | 12 ms |
| `LoadingSpinner` | LoadingSpinner renders with default props | ✅ passed | 201 ms |
| `LoadingSpinner` | LoadingSpinner displays a custom message | ✅ passed | 8 ms |
| `LoadingSpinner` | LoadingSpinner renders screen-reader text when no message is provided | ✅ passed | 7 ms |
| `LoadingSpinner` | LoadingSpinner applies fullPage class when fullPage prop is true | ✅ passed | 4 ms |
| `LoadingSpinner` | LoadingSpinner does not apply fullPage class by default | ✅ passed | 6 ms |
| `LoadingSpinner` | LoadingSpinner merges custom className | ✅ passed | 3 ms |
| `Toaster` | Toaster renders nothing when there are no toasts | ✅ passed | 44 ms |
| `Toaster` | Toaster shows a success toast | ✅ passed | 237 ms |
| `Toaster` | Toaster shows an error toast | ✅ passed | 76 ms |
| `Toaster` | Toaster shows an info toast | ✅ passed | 48 ms |
| `Toaster` | Toaster dismisses a toast when the dismiss button is clicked | ✅ passed | 90 ms |
| `Toaster` | Toaster auto-dismisses after the specified duration | ✅ passed | 23 ms |
| `Toaster` | useToast throws when used outside ToastProvider | ✅ passed | 10 ms |

</details>

