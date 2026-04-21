# Frontend Generated Unit Test Reports

_Auto-generated: 2026-04-21 20:32 UTC — [CI run](https://github.com/bounswe/bounswe2026group4/actions/runs/24744864481)_

**[📄 View full HTML report](https://htmlpreview.github.io/?https://raw.githubusercontent.com/wiki/bounswe/bounswe2026group4/Frontend-Generated-Unit-Test-Reports.html)**

---

**✅ All passed** &nbsp;·&nbsp; 436 passed &nbsp;·&nbsp; 0 failed &nbsp;·&nbsp; 0 skipped &nbsp;·&nbsp; 436 total &nbsp;·&nbsp; 36.91 s

<details>
<summary>Full test list</summary>

| Suite | Test | Status | Duration |
|-------|------|--------|----------|
| `AuthContext` | AuthContext starts unauthenticated with no user | ✅ passed | 41 ms |
| `AuthContext` | AuthContext restores user from localStorage on mount | ✅ passed | 9 ms |
| `AuthContext` | AuthContext login updates user and authentication state | ✅ passed | 257 ms |
| `AuthContext` | AuthContext logout clears auth state and tokens | ✅ passed | 89 ms |
| `AuthContext` | AuthContext login stores user in localStorage | ✅ passed | 50 ms |
| `AuthContext` | AuthContext logout removes user from localStorage | ✅ passed | 70 ms |
| `AuthContext` | AuthContext login failure keeps isAuthenticated false and user null | ✅ passed | 38 ms |
| `AuthContext` | AuthContext clears user when auth:logout event is dispatched | ✅ passed | 34 ms |
| `ProtectedRoute` | ProtectedRoute renders children when authenticated | ✅ passed | 46 ms |
| `ProtectedRoute` | ProtectedRoute redirects to /login when unauthenticated | ✅ passed | 16 ms |
| `ProtectedRoute` | ProtectedRoute redirects to /login with from state preserving the original path | ✅ passed | 8 ms |
| `useAuth` | useAuth throws when used outside AuthProvider | ✅ passed | 14 ms |
| `useAuth` | useAuth returns context value when used inside provider | ✅ passed | 3 ms |
| `useFilterState` | useFilterState returns default values when URL has no params | ✅ passed | 23 ms |
| `useFilterState` | useFilterState parses URL params correctly | ✅ passed | 2 ms |
| `useFilterState` | useFilterState setFilters updates URL params | ✅ passed | 4 ms |
| `useFilterState` | useFilterState setFilters resets page to 1 when non-page params change | ✅ passed | 3 ms |
| `useFilterState` | useFilterState setFilters does NOT reset page when only page changes | ✅ passed | 3 ms |
| `useFilterState` | useFilterState removeFilter removes a single param and resets page | ✅ passed | 5 ms |
| `useFilterState` | useFilterState clearAll removes all params | ✅ passed | 3 ms |
| `useFilterState` | useFilterState setFilters removes param when value is empty string | ✅ passed | 5 ms |
| `useFilterState` | useFilterState hasActiveFilters is true when any filter param is set | ✅ passed | 2 ms |
| `FeedPage` | FeedPage shows loading skeletons while fetching | ✅ passed | 68 ms |
| `FeedPage` | FeedPage renders story cards after successful fetch | ✅ passed | 67 ms |
| `FeedPage` | FeedPage shows empty state when results are empty | ✅ passed | 29 ms |
| `FeedPage` | FeedPage shows 'no results' empty state when filters are active and results are empty | ✅ passed | 40 ms |
| `FeedPage` | FeedPage shows error state when API throws | ✅ passed | 156 ms |
| `FeedPage` | FeedPage retry button calls service again after error | ✅ passed | 151 ms |
| `FeedPage` | FeedPage shows pagination controls when stories are present | ✅ passed | 104 ms |
| `FeedPage` | FeedPage previous button is disabled on page 1 | ✅ passed | 106 ms |
| `FeedPage` | FeedPage next button is disabled when next is null | ✅ passed | 77 ms |
| `FeedPage` | FeedPage next button is enabled when next is not null | ✅ passed | 71 ms |
| `FeedPage` | FeedPage clicking next button fetches page 2 | ✅ passed | 124 ms |
| `FeedPage` | FeedPage clicking previous button fetches previous page | ✅ passed | 229 ms |
| `FeedPage` | FeedPage displays current page and total pages | ✅ passed | 39 ms |
| `FeedPage` | FeedPage shows 'Most Recent' sort button | ✅ passed | 26 ms |
| `FeedPage` | FeedPage renders the page heading | ✅ passed | 31 ms |
| `FeedPage` | FeedPage each story card is a link to /stories/:id | ✅ passed | 42 ms |
| `FeedPage` | FeedPage renders the search bar | ✅ passed | 34 ms |
| `FeedPage` | FeedPage calls getStories with q param from URL | ✅ passed | 19 ms |
| `FeedPage` | FeedPage calls getStories with year filter params from URL | ✅ passed | 18 ms |
| `FeedPage` | FeedPage shows result count when filters are active and stories exist | ✅ passed | 31 ms |
| `LoginPage` | LoginPage renders login form correctly | ✅ passed | 258 ms |
| `LoginPage` | LoginPage shows validation error for empty email | ✅ passed | 87 ms |
| `LoginPage` | LoginPage shows validation error for empty password | ✅ passed | 199 ms |
| `LoginPage` | LoginPage does not submit when email format is invalid | ✅ passed | 218 ms |
| `LoginPage` | LoginPage submits form with valid credentials via auth context | ✅ passed | 229 ms |
| `LoginPage` | LoginPage shows loading state during submission | ✅ passed | 213 ms |
| `LoginPage` | LoginPage shows API error message on login failure | ✅ passed | 206 ms |
| `LoginPage` | LoginPage toggles password visibility | ✅ passed | 37 ms |
| `LoginPage` | LoginPage navigates to home on successful login | ✅ passed | 207 ms |
| `LoginPage` | LoginPage displays API error with role='alert' for accessibility | ✅ passed | 199 ms |
| `LoginPage` | LoginPage navigates to redirect path from location state after login | ✅ passed | 202 ms |
| `LoginPage` | LoginPage has link to registration page | ✅ passed | 26 ms |
| `LoginPage` | LoginPage shows contextual message when redirected from submit-story | ✅ passed | 8 ms |
| `LoginPage` | LoginPage navigates to /submit-story after login when redirected from submit-story | ✅ passed | 231 ms |
| `LoginPage` | LoginPage shows success toast on successful login | ✅ passed | 223 ms |
| `LoginPage` | LoginPage shows error.response.data.detail when message is absent | ✅ passed | 250 ms |
| `LoginPage` | LoginPage shows hardcoded fallback when no response data is available | ✅ passed | 241 ms |
| `LoginPage` | LoginPage redirects away from login page when already authenticated | ✅ passed | 3 ms |
| `MapPage` | MapPage renders the map container | ✅ passed | 91 ms |
| `MapPage` | MapPage shows loading state while fetching | ✅ passed | 20 ms |
| `MapPage` | MapPage renders markers after successful fetch | ✅ passed | 22 ms |
| `MapPage` | MapPage shows error alert when API fails | ✅ passed | 122 ms |
| `MapPage` | MapPage retry button refetches after error | ✅ passed | 139 ms |
| `MapPage` | MapPage shows no markers when API returns an empty FeatureCollection | ✅ passed | 6 ms |
| `MapPage` | MapPage search status indicator shows story count when filters are active and results exist | ✅ passed | 21 ms |
| `MapPage` | MapPage search status indicator shows singular 'story' when exactly one result exists | ✅ passed | 25 ms |
| `MapPage` | MapPage search status indicator shows empty message when filters are active but no results exist | ✅ passed | 25 ms |
| `MapPage` | MapPage search status indicator shows cap notice when totalCount exceeds 100 with q filter | ✅ passed | 53 ms |
| `MapPage` | MapPage search status indicator does not show indicator while loading | ✅ passed | 12 ms |
| `MapPage` | MapPage search status indicator does not show indicator when no filters are active | ✅ passed | 12 ms |
| `NotFoundPage` | NotFoundPage renders the 404 heading | ✅ passed | 203 ms |
| `NotFoundPage` | NotFoundPage renders a friendly message | ✅ passed | 36 ms |
| `NotFoundPage` | NotFoundPage renders a description paragraph | ✅ passed | 10 ms |
| `NotFoundPage` | NotFoundPage renders a link back to home | ✅ passed | 23 ms |
| `NotFoundPage` | NotFoundPage navigates to home when the link is clicked | ✅ passed | 53 ms |
| `ProfileCompletionPage` | ProfileCompletionPage renders all form fields | ✅ passed | 395 ms |
| `ProfileCompletionPage` | ProfileCompletionPage renders all privacy toggles | ✅ passed | 64 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows the page title and description | ✅ passed | 20 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows errors when required fields are empty on submit | ✅ passed | 116 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows error when name is empty | ✅ passed | 266 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows error when surname is empty | ✅ passed | 231 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows error when location exceeds 255 characters | ✅ passed | 1.85 s |
| `ProfileCompletionPage` | ProfileCompletionPage accepts a valid birth date | ✅ passed | 192 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows error when a non-image file is uploaded | ✅ passed | 27 ms |
| `ProfileCompletionPage` | ProfileCompletionPage accepts a valid image file upload | ✅ passed | 41 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows photo preview after valid image upload | ✅ passed | 30 ms |
| `ProfileCompletionPage` | ProfileCompletionPage remove photo button is not shown before a photo is selected | ✅ passed | 20 ms |
| `ProfileCompletionPage` | ProfileCompletionPage remove photo button appears after a photo is selected | ✅ passed | 45 ms |
| `ProfileCompletionPage` | ProfileCompletionPage clicking remove photo clears the preview, filename, and remove button | ✅ passed | 90 ms |
| `ProfileCompletionPage` | ProfileCompletionPage submits without a photo after removing the selected file | ✅ passed | 235 ms |
| `ProfileCompletionPage` | ProfileCompletionPage calls updateCurrentUser with required fields only | ✅ passed | 162 ms |
| `ProfileCompletionPage` | ProfileCompletionPage navigates to home after successful submission with no 'from' state | ✅ passed | 177 ms |
| `ProfileCompletionPage` | ProfileCompletionPage navigates to original destination after successful submission when 'from' state exists | ✅ passed | 181 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows success toast on profile completion | ✅ passed | 186 ms |
| `ProfileCompletionPage` | ProfileCompletionPage includes optional fields when provided | ✅ passed | 365 ms |
| `ProfileCompletionPage` | ProfileCompletionPage includes profile photo in payload when a valid image is uploaded | ✅ passed | 173 ms |
| `ProfileCompletionPage` | ProfileCompletionPage sends is_name_public in profile payload | ✅ passed | 200 ms |
| `ProfileCompletionPage` | ProfileCompletionPage sends is_username_public in userFields payload | ✅ passed | 181 ms |
| `ProfileCompletionPage` | ProfileCompletionPage sends is_location_public in profile payload when toggled off | ✅ passed | 213 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows generic API error on failure | ✅ passed | 147 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows backend field errors for profile fields | ✅ passed | 165 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows loading state and disables button during submission | ✅ passed | 136 ms |
| `ProfileCompletionPage` | ProfileCompletionPage clears name error when user starts typing | ✅ passed | 77 ms |
| `ProfileCompletionPage` | ProfileCompletionPage clears surname error when user starts typing | ✅ passed | 87 ms |
| `ProfileCompletionPage` | ProfileCompletionPage skip link points to home when no 'from' state | ✅ passed | 29 ms |
| `ProfileCompletionPage` | ProfileCompletionPage skip link points to original destination when 'from' state exists | ✅ passed | 16 ms |
| `ProfilePage` | ProfilePage shows loading skeleton while fetching | ✅ passed | 61 ms |
| `ProfilePage` | ProfilePage displays user info after successful fetch | ✅ passed | 83 ms |
| `ProfilePage` | ProfilePage shows story listing coming soon message | ✅ passed | 30 ms |
| `ProfilePage` | ProfilePage shows error state on API failure | ✅ passed | 172 ms |
| `ProfilePage` | ProfilePage retry button re-fetches data after error | ✅ passed | 100 ms |
| `ProfilePage` | ProfilePage displays story count matching published_story_count | ✅ passed | 23 ms |
| `ProfilePage` | ProfilePage displays singular 'story' when published_story_count is 1 | ✅ passed | 18 ms |
| `ProfilePage` | ProfilePage hides bio when not present | ✅ passed | 22 ms |
| `ProfilePage` | ProfilePage hides total_points when zero | ✅ passed | 26 ms |
| `RegisterPage` | RegisterPage renders registration form with all required fields | ✅ passed | 433 ms |
| `RegisterPage` | RegisterPage shows error when username is empty | ✅ passed | 791 ms |
| `RegisterPage` | RegisterPage shows error when email is empty | ✅ passed | 395 ms |
| `RegisterPage` | RegisterPage shows error for invalid email format | ✅ passed | 384 ms |
| `RegisterPage` | RegisterPage shows error when password is empty | ✅ passed | 327 ms |
| `RegisterPage` | RegisterPage shows error when password is too short | ✅ passed | 343 ms |
| `RegisterPage` | RegisterPage shows error when password lacks uppercase letter | ✅ passed | 357 ms |
| `RegisterPage` | RegisterPage shows error when password lacks lowercase letter | ✅ passed | 496 ms |
| `RegisterPage` | RegisterPage shows error when password lacks a number | ✅ passed | 436 ms |
| `RegisterPage` | RegisterPage shows error when confirm password is empty | ✅ passed | 336 ms |
| `RegisterPage` | RegisterPage shows error when passwords do not match | ✅ passed | 410 ms |
| `RegisterPage` | RegisterPage calls register with correct arguments on valid submission | ✅ passed | 327 ms |
| `RegisterPage` | RegisterPage calls login with email and password after successful registration | ✅ passed | 397 ms |
| `RegisterPage` | RegisterPage navigates to /complete-profile after successful registration and auto-login | ✅ passed | 408 ms |
| `RegisterPage` | RegisterPage passes the original destination in state when navigating to /complete-profile | ✅ passed | 399 ms |
| `RegisterPage` | RegisterPage preserves URL search params in state when navigating to /complete-profile | ✅ passed | 464 ms |
| `RegisterPage` | RegisterPage shows welcome toast on successful registration and auto-login | ✅ passed | 412 ms |
| `RegisterPage` | RegisterPage navigates to /login with from state when auto-login fails | ✅ passed | 466 ms |
| `RegisterPage` | RegisterPage shows a sign-in guidance toast when auto-login fails | ✅ passed | 438 ms |
| `RegisterPage` | RegisterPage shows loading state and disables button during submission | ✅ passed | 402 ms |
| `RegisterPage` | RegisterPage shows generic API error on failure | ✅ passed | 412 ms |
| `RegisterPage` | RegisterPage shows API error with role='alert' for accessibility | ✅ passed | 321 ms |
| `RegisterPage` | RegisterPage displays backend field error for duplicate email | ✅ passed | 371 ms |
| `RegisterPage` | RegisterPage displays backend field error for duplicate username | ✅ passed | 352 ms |
| `RegisterPage` | RegisterPage clears field error when user starts typing in that field | ✅ passed | 78 ms |
| `RegisterPage` | RegisterPage toggles password visibility | ✅ passed | 39 ms |
| `RegisterPage` | RegisterPage toggles confirm password visibility | ✅ passed | 33 ms |
| `RegisterPage` | RegisterPage has a link to the login page | ✅ passed | 16 ms |
| `StoryDetailPage` | StoryDetailPage shows loading skeleton while fetching | ✅ passed | 62 ms |
| `StoryDetailPage` | StoryDetailPage renders story title after successful fetch | ✅ passed | 251 ms |
| `StoryDetailPage` | StoryDetailPage renders location name | ✅ passed | 24 ms |
| `StoryDetailPage` | StoryDetailPage renders formatted time period | ✅ passed | 45 ms |
| `StoryDetailPage` | StoryDetailPage renders submitted date with 'Date added' label | ✅ passed | 28 ms |
| `StoryDetailPage` | StoryDetailPage renders each narrative paragraph separately | ✅ passed | 20 ms |
| `StoryDetailPage` | StoryDetailPage shows not-found state on 404 response | ✅ passed | 18 ms |
| `StoryDetailPage` | StoryDetailPage shows error state on non-404 API failure | ✅ passed | 54 ms |
| `StoryDetailPage` | StoryDetailPage shows API error detail message when provided | ✅ passed | 21 ms |
| `StoryDetailPage` | StoryDetailPage retry button re-fetches the story after error | ✅ passed | 135 ms |
| `StoryDetailPage` | StoryDetailPage stories link is present in loaded state | ✅ passed | 69 ms |
| `StoryDetailPage` | StoryDetailPage stories link is present in not-found state | ✅ passed | 25 ms |
| `StoryDetailPage` | StoryDetailPage stories link is present in error state | ✅ passed | 44 ms |
| `StoryDetailPage` | StoryDetailPage renders contributor name as a link to their profile | ✅ passed | 55 ms |
| `StoryDetailPage` | StoryDetailPage omits contributor name when absent | ✅ passed | 44 ms |
| `StoryDetailPage` | StoryDetailPage renders images from media_items when present | ✅ passed | 78 ms |
| `StoryDetailPage` | StoryDetailPage does not render image section when media_items are absent | ✅ passed | 27 ms |
| `StoryDetailPage` | StoryDetailPage only renders image media_type items, not audio or video | ✅ passed | 30 ms |
| `StoryDetailPage` | StoryDetailPage renders map when coordinates are present | ✅ passed | 31 ms |
| `StoryDetailPage` | StoryDetailPage does not render map when coordinates are absent | ✅ passed | 34 ms |
| `StoryDetailPage` | StoryDetailPage omits location when location_name is absent | ✅ passed | 43 ms |
| `StoryDetailPage` | StoryDetailPage omits date when submitted_at is absent | ✅ passed | 40 ms |
| `StoryDetailPage` | StoryDetailPage calls getStoryById with the correct id from the URL | ✅ passed | 10 ms |
| `StoryDetailPage` | StoryDetailPage renders decade time period correctly | ✅ passed | 18 ms |
| `StoryDetailPage` | StoryDetailPage renders LikeButton with story like data | ✅ passed | 17 ms |
| `StoryDetailPage` | StoryDetailPage renders comment count from CommentSection next to like button | ✅ passed | 31 ms |
| `StoryDetailPage` | StoryDetailPage renders CommentSection with story id | ✅ passed | 21 ms |
| `StoryDetailPage` | StoryDetailPage renders year range time period correctly | ✅ passed | 18 ms |
| `StoryDetailPage` | StoryDetailPage back button navigates to map when navigated from map view | ✅ passed | 55 ms |
| `StoryDetailPage` | StoryDetailPage back button navigates to feed when no from state | ✅ passed | 60 ms |
| `StoryDetailPage` | StoryDetailPage delete story does not show delete button when user is not authenticated | ✅ passed | 23 ms |
| `StoryDetailPage` | StoryDetailPage delete story does not show delete button when user is not the owner or admin | ✅ passed | 46 ms |
| `StoryDetailPage` | StoryDetailPage delete story shows delete button when user is the story owner | ✅ passed | 47 ms |
| `StoryDetailPage` | StoryDetailPage delete story shows delete button when user is admin | ✅ passed | 36 ms |
| `StoryDetailPage` | StoryDetailPage delete story does not delete when confirmation is cancelled | ✅ passed | 141 ms |
| `StoryDetailPage` | StoryDetailPage delete story deletes story and navigates to feed on success | ✅ passed | 128 ms |
| `StoryDetailPage` | StoryDetailPage delete story shows error toast on delete failure | ✅ passed | 107 ms |
| `SubmitStoryPage` | SubmitStoryPage renders all form fields | ✅ passed | 286 ms |
| `SubmitStoryPage` | SubmitStoryPage shows validation errors when submitting empty form | ✅ passed | 94 ms |
| `SubmitStoryPage` | SubmitStoryPage shows year input for exact_year time type | ✅ passed | 17 ms |
| `SubmitStoryPage` | SubmitStoryPage shows year range inputs when year_range is selected | ✅ passed | 59 ms |
| `SubmitStoryPage` | SubmitStoryPage validates year range - start must be before end | ✅ passed | 601 ms |
| `SubmitStoryPage` | SubmitStoryPage validates year range - both years required | ✅ passed | 85 ms |
| `SubmitStoryPage` | SubmitStoryPage rejects image files that are not JPG/PNG | ✅ passed | 19 ms |
| `SubmitStoryPage` | SubmitStoryPage rejects images larger than 2MB | ✅ passed | 15 ms |
| `SubmitStoryPage` | SubmitStoryPage shows image preview for valid image | ✅ passed | 49 ms |
| `SubmitStoryPage` | SubmitStoryPage submits form successfully and navigates | ✅ passed | 390 ms |
| `SubmitStoryPage` | SubmitStoryPage shows API error message on submission failure | ✅ passed | 387 ms |
| `SubmitStoryPage` | SubmitStoryPage renders tag checkboxes | ✅ passed | 16 ms |
| `SubmitStoryPage` | SubmitStoryPage uploads image after story creation when image is selected | ✅ passed | 374 ms |
| `SubmitStoryPage` | SubmitStoryPage navigates and shows error toast when image upload fails after story creation | ✅ passed | 348 ms |
| `SubmitStoryPage` | SubmitStoryPage does not call uploadStoryImage when no image is selected | ✅ passed | 312 ms |
| `SubmitStoryPage` | SubmitStoryPage limits tag selection to 3 | ✅ passed | 116 ms |
| `api` | api service attaches Authorization header when access token exists | ✅ passed | 5 ms |
| `api` | api service does not attach Authorization header when no token exists | ✅ passed | 0 ms |
| `api` | api service clears tokens and navigates to /login on 401 when no refresh token | ✅ passed | 6 ms |
| `api` | api service does not crash when navigationRef.navigate is null on 401 | ✅ passed | 1 ms |
| `api` | api service refreshes token and retries original request on 401 | ✅ passed | 1 ms |
| `api` | api service clears tokens and redirects when refresh fails | ✅ passed | 1 ms |
| `api` | api service does not attempt refresh for auth endpoints | ✅ passed | 2 ms |
| `api` | api service does not retry infinitely if retried request also returns 401 | ✅ passed | 2 ms |
| `api` | api service only makes one refresh request for concurrent 401s | ✅ passed | 2 ms |
| `authService` | authService login calls API and stores tokens via tokenStore | ✅ passed | 4 ms |
| `authService` | authService login does not store tokens on failure | ✅ passed | 2 ms |
| `authService` | authService register calls register endpoint and returns data | ✅ passed | 0 ms |
| `authService` | authService logout calls API with refresh token and clears tokenStore | ✅ passed | 0 ms |
| `authService` | authService logout always resolves even if API call fails | ✅ passed | 2 ms |
| `authService` | authService logout clears tokenStore even when API fails | ✅ passed | 0 ms |
| `storyService` | storyService getStories returns paginated response from API | ✅ passed | 6 ms |
| `storyService` | storyService getStories calls GET /stories/feed/ with default params when no q is provided | ✅ passed | 3 ms |
| `storyService` | storyService getStories passes custom page param to feed API | ✅ passed | 0 ms |
| `storyService` | storyService getStories passes custom pageSize to feed API | ✅ passed | 1 ms |
| `storyService` | storyService getStories passes yearFrom and yearTo filter params to feed API | ✅ passed | 1 ms |
| `storyService` | storyService getStories passes location filter param to feed API | ✅ passed | 0 ms |
| `storyService` | storyService getStories calls GET /stories/search/ with q param when q is provided | ✅ passed | 2 ms |
| `storyService` | storyService getStories trims whitespace from q before calling search API | ✅ passed | 0 ms |
| `storyService` | storyService getStories passes year and location filters to search API when q and filters are combined | ✅ passed | 1 ms |
| `storyService` | storyService getStories uses feed API when q is empty string | ✅ passed | 2 ms |
| `storyService` | storyService getStories throws on API error | ✅ passed | 5 ms |
| `storyService` | storyService getMapStories calls GET /stories/map/ with no params by default | ✅ passed | 0 ms |
| `storyService` | storyService getMapStories returns the GeoJSON FeatureCollection from the map endpoint with totalCount | ✅ passed | 0 ms |
| `storyService` | storyService getMapStories passes yearFrom, yearTo and location filter params to map API | ✅ passed | 0 ms |
| `storyService` | storyService getMapStories calls search API when q is provided and adapts results into a FeatureCollection | ✅ passed | 4 ms |
| `storyService` | storyService getMapStories passes year and location filters to search API when q and filters are combined | ✅ passed | 0 ms |
| `storyService` | storyService getMapStories throws on API error | ✅ passed | 0 ms |
| `storyService` | storyService deleteStory calls api.delete with correct URL | ✅ passed | 0 ms |
| `storyService` | storyService deleteStory throws on API error | ✅ passed | 0 ms |
| `tokenStore` | tokenStore stores and retrieves access token | ✅ passed | 3 ms |
| `tokenStore` | tokenStore stores and retrieves refresh token | ✅ passed | 0 ms |
| `tokenStore` | tokenStore clear() resets both tokens to null | ✅ passed | 0 ms |
| `tokenStore` | tokenStore clear() dispatches auth:logout event on window | ✅ passed | 1 ms |
| `tokenStore` | tokenStore setAccessToken persists to localStorage | ✅ passed | 0 ms |
| `tokenStore` | tokenStore setRefreshToken persists to localStorage | ✅ passed | 0 ms |
| `tokenStore` | tokenStore clear() removes tokens and user from localStorage | ✅ passed | 0 ms |
| `tokenStore` | tokenStore reads tokens from localStorage on module load | ✅ passed | 0 ms |
| `AppLayout` | AppLayout renders navbar with public links | ✅ passed | 93 ms |
| `AppLayout` | AppLayout shows Login and Register buttons when unauthenticated | ✅ passed | 20 ms |
| `AppLayout` | AppLayout shows Submit Story link for unauthenticated users | ✅ passed | 13 ms |
| `AppLayout` | AppLayout shows username linking to profile, Logout, and Submit Story when authenticated | ✅ passed | 239 ms |
| `AppLayout` | AppLayout highlights active route | ✅ passed | 17 ms |
| `AppLayout` | AppLayout calls logout and navigates to / on logout click | ✅ passed | 82 ms |
| `AppLayout` | AppLayout renders page content via Outlet | ✅ passed | 10 ms |
| `AppLayout` | AppLayout Map link carries current search params when on the Feed page | ✅ passed | 57 ms |
| `AppLayout` | AppLayout Feed link carries current search params when on the Map page | ✅ passed | 51 ms |
| `AppLayout` | AppLayout Map and Feed links use bare paths when on a non-filter page | ✅ passed | 51 ms |
| `AppLayout` | AppLayout Map and Feed links use bare paths when there are no active filters | ✅ passed | 45 ms |
| `AppLayout` | AppLayout Map link is still highlighted when filters are active on /map | ✅ passed | 13 ms |
| `AppLayout` | AppLayout Feed link is still highlighted when filters are active on / | ✅ passed | 10 ms |
| `AppLayout` | AppLayout renders mobile hamburger button | ✅ passed | 9 ms |
| `AppLayout` | AppLayout mobile drawer Login button navigates to /login | ✅ passed | 183 ms |
| `AppLayout` | AppLayout mobile drawer Register button navigates to /register | ✅ passed | 133 ms |
| `CommentSection` | CommentSection loading and error states shows loading indicator while fetching | ✅ passed | 49 ms |
| `CommentSection` | CommentSection loading and error states shows error message when fetch fails | ✅ passed | 149 ms |
| `CommentSection` | CommentSection comment list rendering shows empty state when no comments | ✅ passed | 13 ms |
| `CommentSection` | CommentSection comment list rendering renders a list of comments with author and text | ✅ passed | 38 ms |
| `CommentSection` | CommentSection comment list rendering displays comments in reverse chronological order (most recent first) | ✅ passed | 38 ms |
| `CommentSection` | CommentSection comment list rendering shows the comment count in the heading | ✅ passed | 54 ms |
| `CommentSection` | CommentSection comment list rendering renders 'Anonymous' for comments without an author username | ✅ passed | 15 ms |
| `CommentSection` | CommentSection unauthenticated user shows a login prompt instead of the comment form | ✅ passed | 32 ms |
| `CommentSection` | CommentSection unauthenticated user login prompt links to /login | ✅ passed | 24 ms |
| `CommentSection` | CommentSection authenticated user shows the comment input form | ✅ passed | 49 ms |
| `CommentSection` | CommentSection authenticated user submits a new comment and shows it at the top | ✅ passed | 162 ms |
| `CommentSection` | CommentSection authenticated user disables submit button and shows loading state during submission | ✅ passed | 97 ms |
| `CommentSection` | CommentSection authenticated user clears the input after successful submission | ✅ passed | 84 ms |
| `CommentSection` | CommentSection authenticated user shows an error message when comment submission fails | ✅ passed | 80 ms |
| `CommentSection` | CommentSection authenticated user disables submit when text is empty | ✅ passed | 16 ms |
| `CommentSection` | CommentSection authenticated user shows delete button only on own comments | ✅ passed | 24 ms |
| `CommentSection` | CommentSection authenticated user clicking delete shows inline confirmation with Delete and Cancel buttons | ✅ passed | 66 ms |
| `CommentSection` | CommentSection authenticated user hides the trash icon while inline confirmation is open | ✅ passed | 47 ms |
| `CommentSection` | CommentSection authenticated user deletes own comment after inline confirmation | ✅ passed | 74 ms |
| `CommentSection` | CommentSection authenticated user cancelling inline confirmation keeps the comment and restores the trash icon | ✅ passed | 88 ms |
| `CommentSection` | CommentSection authenticated user shows an error message when delete fails | ✅ passed | 75 ms |
| `CommentSection` | CommentSection onUserCommentedChange callback calls onUserCommentedChange(false) when the current user has no comments | ✅ passed | 5 ms |
| `CommentSection` | CommentSection onUserCommentedChange callback calls onUserCommentedChange(true) when the current user has a comment | ✅ passed | 54 ms |
| `CommentSection` | CommentSection onUserCommentedChange callback calls onUserCommentedChange(false) when user is unauthenticated | ✅ passed | 4 ms |
| `CommentSection` | CommentSection onUserCommentedChange callback calls onUserCommentedChange(true) after the user posts a new comment | ✅ passed | 86 ms |
| `LikeButton` | LikeButton unauthenticated user displays the like count | ✅ passed | 46 ms |
| `LikeButton` | LikeButton unauthenticated user shows a login prompt instead of a toggle button | ✅ passed | 189 ms |
| `LikeButton` | LikeButton unauthenticated user login prompt links to /login | ✅ passed | 23 ms |
| `LikeButton` | LikeButton authenticated user renders a like button with the current count | ✅ passed | 34 ms |
| `LikeButton` | LikeButton authenticated user shows 'Unlike story' label when already liked | ✅ passed | 22 ms |
| `LikeButton` | LikeButton authenticated user optimistically increments count and calls likeStory on click | ✅ passed | 52 ms |
| `LikeButton` | LikeButton authenticated user optimistically decrements count and calls unlikeStory when unliking | ✅ passed | 26 ms |
| `LikeButton` | LikeButton authenticated user reverts like on API error | ✅ passed | 44 ms |
| `LikeButton` | LikeButton authenticated user reverts unlike on API error | ✅ passed | 41 ms |
| `MapPicker` | MapPicker renders the map container | ✅ passed | 33 ms |
| `MapPicker` | MapPicker does not show marker when value is null | ✅ passed | 4 ms |
| `MapPicker` | MapPicker shows marker when value is provided | ✅ passed | 5 ms |
| `MapPicker` | MapPicker displays coordinates when value is provided | ✅ passed | 9 ms |
| `MapPicker` | MapPicker shows instruction text when no location selected | ✅ passed | 4 ms |
| `MapPicker` | MapPicker calls onChange when map is clicked | ✅ passed | 5 ms |
| `MapView` | MapView renders the map container | ✅ passed | 43 ms |
| `MapView` | MapView renders a marker for each feature in the FeatureCollection | ✅ passed | 16 ms |
| `MapView` | MapView passes the FeatureCollection as-is to the GeoJSON layer | ✅ passed | 5 ms |
| `MapView` | MapView does not render a GeoJSON layer when the FeatureCollection is empty | ✅ passed | 4 ms |
| `MapView` | MapView handles a missing featureCollection prop without crashing | ✅ passed | 3 ms |
| `MapView` | MapView shows loading overlay when loading is true | ✅ passed | 119 ms |
| `MapView` | MapView hides loading overlay when loading is false | ✅ passed | 3 ms |
| `MapView` | MapView exposes the feature title in the marker element | ✅ passed | 4 ms |
| `MapView` | onEachFeature binds a popup whose HTML contains title, location, time period, and a Read more link | ✅ passed | 0 ms |
| `MapView` | onEachFeature omits the location line when location_name is missing | ✅ passed | 0 ms |
| `MapView` | StoryLinkInterceptor intercepts clicks on /stories/ anchors inside the map and navigates via react-router | ✅ passed | 91 ms |
| `StoryPopup` | StoryPopup renders title, location, and time period | ✅ passed | 30 ms |
| `StoryPopup` | StoryPopup handles missing location_name | ✅ passed | 4 ms |
| `StoryPopup` | StoryPopup 'Read more' links to the correct story URL | ✅ passed | 3 ms |
| `ActiveFilters` | ActiveFilters renders nothing when no filters are active | ✅ passed | 12 ms |
| `ActiveFilters` | ActiveFilters shows a chip for the search query | ✅ passed | 30 ms |
| `ActiveFilters` | ActiveFilters shows a combined year range chip when both yearFrom and yearTo are set | ✅ passed | 4 ms |
| `ActiveFilters` | ActiveFilters shows 'From N' chip when only yearFrom is set | ✅ passed | 4 ms |
| `ActiveFilters` | ActiveFilters shows 'To N' chip when only yearTo is set | ✅ passed | 3 ms |
| `ActiveFilters` | ActiveFilters shows a location chip | ✅ passed | 4 ms |
| `ActiveFilters` | ActiveFilters shows multiple chips simultaneously | ✅ passed | 8 ms |
| `ActiveFilters` | ActiveFilters shows a Clear all button when any filter is active | ✅ passed | 179 ms |
| `ActiveFilters` | ActiveFilters calls onRemove('q') when search chip X is clicked | ✅ passed | 55 ms |
| `ActiveFilters` | ActiveFilters calls onRemove('year_range') when combined year chip X is clicked | ✅ passed | 38 ms |
| `ActiveFilters` | ActiveFilters calls onRemove('year_from') when From chip X is clicked | ✅ passed | 26 ms |
| `ActiveFilters` | ActiveFilters calls onRemove('location') when location chip X is clicked | ✅ passed | 43 ms |
| `ActiveFilters` | ActiveFilters calls onClearAll when Clear all button is clicked | ✅ passed | 38 ms |
| `FilterPanel` | FilterPanel renders a Filters toggle button | ✅ passed | 256 ms |
| `FilterPanel` | FilterPanel shows active filter count badge when activeCount > 0 | ✅ passed | 26 ms |
| `FilterPanel` | FilterPanel panel is initially hidden | ✅ passed | 5 ms |
| `FilterPanel` | FilterPanel opens the panel when toggle button is clicked | ✅ passed | 108 ms |
| `FilterPanel` | FilterPanel closes the panel after clicking Apply | ✅ passed | 90 ms |
| `FilterPanel` | FilterPanel calls onApply with entered values when Apply is clicked | ✅ passed | 341 ms |
| `FilterPanel` | FilterPanel shows validation error when yearFrom > yearTo | ✅ passed | 263 ms |
| `FilterPanel` | FilterPanel resets form and calls onApply with empty values when Reset filters is clicked | ✅ passed | 58 ms |
| `FilterPanel` | FilterPanel initialises form fields from props on mount | ✅ passed | 29 ms |
| `FilterPanel` | FilterPanel year fields are empty on first open (placeholder visible) | ✅ passed | 25 ms |
| `FilterPanel` | FilterPanel both inputs have min=1000 and max=2030 | ✅ passed | 25 ms |
| `FilterPanel` | FilterPanel ArrowUp on empty From year sets it to 1980 | ✅ passed | 78 ms |
| `FilterPanel` | FilterPanel ArrowUp on empty To year sets it to 2026 | ✅ passed | 61 ms |
| `FilterPanel` | FilterPanel shows validation error when year is below 1000 | ✅ passed | 101 ms |
| `FilterPanel` | FilterPanel clamps typed year above 2030 to 2030 on From year field | ✅ passed | 52 ms |
| `FilterPanel` | FilterPanel clamps typed year above 2030 to 2030 on To year field | ✅ passed | 53 ms |
| `FilterPanel` | FilterPanel does not clamp years within valid range | ✅ passed | 66 ms |
| `SearchBar` | SearchBar renders a search input | ✅ passed | 170 ms |
| `SearchBar` | SearchBar shows the defaultValue in the input | ✅ passed | 26 ms |
| `SearchBar` | SearchBar shows a clear button only when input has a value | ✅ passed | 124 ms |
| `SearchBar` | SearchBar calls onSearch with empty string when clear button is clicked | ✅ passed | 32 ms |
| `SearchBar` | SearchBar syncs input value when defaultValue prop changes | ✅ passed | 56 ms |
| `SearchBar` | SearchBar debounce behaviour (fake timers) does not call onSearch immediately after input changes | ✅ passed | 16 ms |
| `SearchBar` | SearchBar debounce behaviour (fake timers) calls onSearch after the 300 ms debounce window | ✅ passed | 17 ms |
| `SearchBar` | SearchBar debounce behaviour (fake timers) does not call onSearch on initial mount | ✅ passed | 7 ms |
| `SearchBar` | SearchBar debounce behaviour (fake timers) calls onSearch with the latest value after the user pauses typing | ✅ passed | 16 ms |
| `SearchFilter` | SearchFilter renders search bar and filters button | ✅ passed | 261 ms |
| `SearchFilter` | SearchFilter does not show active filters section when no filters are set | ✅ passed | 13 ms |
| `SearchFilter` | SearchFilter pre-populates search input from URL param q | ✅ passed | 33 ms |
| `SearchFilter` | SearchFilter pre-shows active filter chips from URL params | ✅ passed | 19 ms |
| `SearchFilter` | SearchFilter pre-shows search chip from URL param q | ✅ passed | 9 ms |
| `SearchFilter` | SearchFilter removing a chip removes it from the active filters | ✅ passed | 120 ms |
| `SearchFilter` | SearchFilter Clear all removes all active filters | ✅ passed | 71 ms |
| `SearchFilter` | SearchFilter shows year range chip after applying year filters via panel | ✅ passed | 254 ms |
| `SearchFilter` | SearchFilter shows location chip after applying location filter via panel | ✅ passed | 146 ms |
| `SearchFilter` | SearchFilter shows filter count badge on the Filters button when filters are active | ✅ passed | 24 ms |
| `SearchFilter` | SearchFilter removing the year range chip removes it and clears search input value updates | ✅ passed | 50 ms |
| `StoryCard` | truncateAtWord returns the original text when within the limit | ✅ passed | 2 ms |
| `StoryCard` | truncateAtWord truncates at a word boundary and appends ellipsis | ✅ passed | 0 ms |
| `StoryCard` | truncateAtWord does not cut mid-word when a space exists before the limit | ✅ passed | 0 ms |
| `StoryCard` | truncateAtWord hard-cuts a single long word with no spaces | ✅ passed | 0 ms |
| `StoryCard` | formatTimePeriod formats exact_year | ✅ passed | 0 ms |
| `StoryCard` | formatTimePeriod formats approximate_year with c. prefix | ✅ passed | 0 ms |
| `StoryCard` | formatTimePeriod formats decade | ✅ passed | 0 ms |
| `StoryCard` | formatTimePeriod formats year_range | ✅ passed | 0 ms |
| `StoryCard` | formatTimePeriod returns empty string for unknown time_type | ✅ passed | 0 ms |
| `StoryCard` | StoryCard renders the story title | ✅ passed | 69 ms |
| `StoryCard` | StoryCard renders the location name | ✅ passed | 11 ms |
| `StoryCard` | StoryCard renders the formatted time period | ✅ passed | 10 ms |
| `StoryCard` | StoryCard renders preview_text with a trailing ellipsis | ✅ passed | 8 ms |
| `StoryCard` | StoryCard renders nothing for preview when preview_text is absent | ✅ passed | 8 ms |
| `StoryCard` | StoryCard renders the contributor name | ✅ passed | 15 ms |
| `StoryCard` | StoryCard does not render contributor name when absent | ✅ passed | 7 ms |
| `StoryCard` | StoryCard card link points to /stories/:id | ✅ passed | 137 ms |
| `StoryCard` | StoryCard renders year_range time period | ✅ passed | 6 ms |
| `StoryCard` | StoryCard renders approximate_year time period | ✅ passed | 15 ms |
| `StoryCard` | StoryCard renders decade time period | ✅ passed | 12 ms |
| `StoryCard` | StoryCard renders heart as not liked by default | ✅ passed | 20 ms |
| `StoryCard` | StoryCard renders heart as liked when user_has_liked is true | ✅ passed | 8 ms |
| `StoryDetailMap` | StoryDetailMap renders the map container | ✅ passed | 32 ms |
| `StoryDetailMap` | StoryDetailMap centers the map on the provided coordinates | ✅ passed | 5 ms |
| `StoryDetailMap` | StoryDetailMap renders a marker at the provided coordinates | ✅ passed | 3 ms |
| `StoryDetailMap` | StoryDetailMap uses zoom level 14 | ✅ passed | 4 ms |
| `StructuredData` | StructuredData renders a <script type='application/ld+json'> tag | ✅ passed | 47 ms |
| `StructuredData` | StructuredData returns null when neither story nor user is provided | ✅ passed | 2 ms |
| `StructuredData` | StructuredData escapes </script> sequences in user-supplied content | ✅ passed | 6 ms |
| `StructuredData` | StructuredData story mapping includes author.name when contributor_name is present | ✅ passed | 5 ms |
| `StructuredData` | StructuredData story mapping omits author entirely when contributor_name is null (anonymous story) | ✅ passed | 3 ms |
| `StructuredData` | StructuredData story mapping does not emit image/audio/video keys when there are no media items | ✅ passed | 7 ms |
| `StructuredData` | StructuredData story mapping does not emit keywords when tags are absent or empty | ✅ passed | 7 ms |
| `StructuredData` | StructuredData story mapping emits keywords when tags are provided | ✅ passed | 3 ms |
| `StructuredData` | StructuredData story mapping splits mixed media items into image/audio/video arrays | ✅ passed | 12 ms |
| `StructuredData` | StructuredData story mapping temporal coverage derivation exact_year yields the year as a string | ✅ passed | 4 ms |
| `StructuredData` | StructuredData story mapping temporal coverage derivation approximate_year yields the year as a string | ✅ passed | 5 ms |
| `StructuredData` | StructuredData story mapping temporal coverage derivation decade yields start/end of the decade | ✅ passed | 2 ms |
| `StructuredData` | StructuredData story mapping temporal coverage derivation year_range yields start/end | ✅ passed | 1 ms |
| `StructuredData` | StructuredData story mapping temporal coverage derivation prefers temporal_coverage_iso8601 from the API over derivation | ✅ passed | 1 ms |
| `StructuredData` | StructuredData user mapping emits Person with name and the canonical @id | ✅ passed | 1 ms |
| `StructuredData` | StructuredData user mapping omits name when username is null (privacy) | ✅ passed | 2 ms |
| `EmptyState` | EmptyState renders with default props | ✅ passed | 52 ms |
| `EmptyState` | EmptyState displays a custom title | ✅ passed | 7 ms |
| `EmptyState` | EmptyState displays a custom message | ✅ passed | 5 ms |
| `EmptyState` | EmptyState does not render CTA button when actionLabel/onAction are not provided | ✅ passed | 15 ms |
| `EmptyState` | EmptyState renders CTA button when actionLabel and onAction are provided | ✅ passed | 165 ms |
| `EmptyState` | EmptyState calls onAction when CTA button is clicked | ✅ passed | 66 ms |
| `EmptyState` | EmptyState accepts a custom icon component | ✅ passed | 4 ms |
| `EmptyState` | EmptyState does not render CTA if only actionLabel is given without onAction | ✅ passed | 3 ms |
| `ErrorState` | ErrorState renders with default props | ✅ passed | 210 ms |
| `ErrorState` | ErrorState displays a custom title | ✅ passed | 7 ms |
| `ErrorState` | ErrorState displays a custom message | ✅ passed | 5 ms |
| `ErrorState` | ErrorState does not render retry button when onRetry is not provided | ✅ passed | 6 ms |
| `ErrorState` | ErrorState renders retry button when onRetry is provided | ✅ passed | 28 ms |
| `ErrorState` | ErrorState calls onRetry when retry button is clicked | ✅ passed | 59 ms |
| `ErrorState` | ErrorState displays a custom retry label | ✅ passed | 20 ms |
| `ErrorState` | ErrorState has role=alert for accessibility | ✅ passed | 14 ms |
| `LoadingSkeleton` | Skeleton renders without crashing | ✅ passed | 43 ms |
| `LoadingSkeleton` | Skeleton has animate-pulse class | ✅ passed | 3 ms |
| `LoadingSkeleton` | Skeleton merges custom className | ✅ passed | 3 ms |
| `LoadingSkeleton` | SkeletonCard renders multiple skeleton blocks | ✅ passed | 5 ms |
| `LoadingSkeleton` | SkeletonPage renders without crashing | ✅ passed | 5 ms |
| `LoadingSpinner` | LoadingSpinner renders with default props | ✅ passed | 172 ms |
| `LoadingSpinner` | LoadingSpinner displays a custom message | ✅ passed | 6 ms |
| `LoadingSpinner` | LoadingSpinner renders screen-reader text when no message is provided | ✅ passed | 3 ms |
| `LoadingSpinner` | LoadingSpinner applies fullPage class when fullPage prop is true | ✅ passed | 3 ms |
| `LoadingSpinner` | LoadingSpinner does not apply fullPage class by default | ✅ passed | 2 ms |
| `LoadingSpinner` | LoadingSpinner merges custom className | ✅ passed | 2 ms |
| `Toaster` | Toaster renders nothing when there are no toasts | ✅ passed | 38 ms |
| `Toaster` | Toaster shows a success toast | ✅ passed | 244 ms |
| `Toaster` | Toaster shows an error toast | ✅ passed | 54 ms |
| `Toaster` | Toaster shows an info toast | ✅ passed | 40 ms |
| `Toaster` | Toaster dismisses a toast when the dismiss button is clicked | ✅ passed | 83 ms |
| `Toaster` | Toaster auto-dismisses after the specified duration | ✅ passed | 12 ms |
| `Toaster` | useToast throws when used outside ToastProvider | ✅ passed | 5 ms |

</details>

