# Frontend Generated Unit Test Reports

_Auto-generated: 2026-04-23 16:52 UTC — [CI run](https://github.com/bounswe/bounswe2026group4/actions/runs/24847544348)_

**[📄 View full HTML report](https://htmlpreview.github.io/?https://raw.githubusercontent.com/wiki/bounswe/bounswe2026group4/Frontend-Generated-Unit-Test-Reports.html)**

---

**✅ All passed** &nbsp;·&nbsp; 436 passed &nbsp;·&nbsp; 0 failed &nbsp;·&nbsp; 0 skipped &nbsp;·&nbsp; 436 total &nbsp;·&nbsp; 39.30 s

<details>
<summary>Full test list</summary>

| Suite | Test | Status | Duration |
|-------|------|--------|----------|
| `ProtectedRoute` | ProtectedRoute renders children when authenticated | ✅ passed | 42 ms |
| `ProtectedRoute` | ProtectedRoute redirects to /login when unauthenticated | ✅ passed | 9 ms |
| `ProtectedRoute` | ProtectedRoute redirects to /login with from state preserving the original path | ✅ passed | 6 ms |
| `AuthContext` | AuthContext starts unauthenticated with no user | ✅ passed | 41 ms |
| `AuthContext` | AuthContext restores user from localStorage on mount | ✅ passed | 6 ms |
| `AuthContext` | AuthContext login updates user and authentication state | ✅ passed | 214 ms |
| `AuthContext` | AuthContext logout clears auth state and tokens | ✅ passed | 73 ms |
| `AuthContext` | AuthContext login stores user in localStorage | ✅ passed | 41 ms |
| `AuthContext` | AuthContext logout removes user from localStorage | ✅ passed | 89 ms |
| `AuthContext` | AuthContext login failure keeps isAuthenticated false and user null | ✅ passed | 28 ms |
| `AuthContext` | AuthContext clears user when auth:logout event is dispatched | ✅ passed | 37 ms |
| `useAuth` | useAuth throws when used outside AuthProvider | ✅ passed | 14 ms |
| `useAuth` | useAuth returns context value when used inside provider | ✅ passed | 3 ms |
| `useFilterState` | useFilterState returns default values when URL has no params | ✅ passed | 28 ms |
| `useFilterState` | useFilterState parses URL params correctly | ✅ passed | 3 ms |
| `useFilterState` | useFilterState setFilters updates URL params | ✅ passed | 6 ms |
| `useFilterState` | useFilterState setFilters resets page to 1 when non-page params change | ✅ passed | 3 ms |
| `useFilterState` | useFilterState setFilters does NOT reset page when only page changes | ✅ passed | 3 ms |
| `useFilterState` | useFilterState removeFilter removes a single param and resets page | ✅ passed | 3 ms |
| `useFilterState` | useFilterState clearAll removes all params | ✅ passed | 3 ms |
| `useFilterState` | useFilterState setFilters removes param when value is empty string | ✅ passed | 2 ms |
| `useFilterState` | useFilterState hasActiveFilters is true when any filter param is set | ✅ passed | 2 ms |
| `FeedPage` | FeedPage shows loading skeletons while fetching | ✅ passed | 94 ms |
| `FeedPage` | FeedPage renders story cards after successful fetch | ✅ passed | 77 ms |
| `FeedPage` | FeedPage shows empty state when results are empty | ✅ passed | 20 ms |
| `FeedPage` | FeedPage shows 'no results' empty state when filters are active and results are empty | ✅ passed | 30 ms |
| `FeedPage` | FeedPage shows error state when API throws | ✅ passed | 145 ms |
| `FeedPage` | FeedPage retry button calls service again after error | ✅ passed | 144 ms |
| `FeedPage` | FeedPage shows pagination controls when stories are present | ✅ passed | 97 ms |
| `FeedPage` | FeedPage previous button is disabled on page 1 | ✅ passed | 113 ms |
| `FeedPage` | FeedPage next button is disabled when next is null | ✅ passed | 77 ms |
| `FeedPage` | FeedPage next button is enabled when next is not null | ✅ passed | 92 ms |
| `FeedPage` | FeedPage clicking next button fetches page 2 | ✅ passed | 95 ms |
| `FeedPage` | FeedPage clicking previous button fetches previous page | ✅ passed | 225 ms |
| `FeedPage` | FeedPage displays current page and total pages | ✅ passed | 36 ms |
| `FeedPage` | FeedPage shows 'Most Recent' sort button | ✅ passed | 32 ms |
| `FeedPage` | FeedPage renders the page heading | ✅ passed | 29 ms |
| `FeedPage` | FeedPage each story card is a link to /stories/:id | ✅ passed | 46 ms |
| `FeedPage` | FeedPage renders the search bar | ✅ passed | 38 ms |
| `FeedPage` | FeedPage calls getStories with q param from URL | ✅ passed | 21 ms |
| `FeedPage` | FeedPage calls getStories with year filter params from URL | ✅ passed | 23 ms |
| `FeedPage` | FeedPage shows result count when filters are active and stories exist | ✅ passed | 31 ms |
| `LoginPage` | LoginPage renders login form correctly | ✅ passed | 233 ms |
| `LoginPage` | LoginPage shows validation error for empty email | ✅ passed | 98 ms |
| `LoginPage` | LoginPage shows validation error for empty password | ✅ passed | 183 ms |
| `LoginPage` | LoginPage does not submit when email format is invalid | ✅ passed | 231 ms |
| `LoginPage` | LoginPage submits form with valid credentials via auth context | ✅ passed | 238 ms |
| `LoginPage` | LoginPage shows loading state during submission | ✅ passed | 234 ms |
| `LoginPage` | LoginPage shows API error message on login failure | ✅ passed | 202 ms |
| `LoginPage` | LoginPage toggles password visibility | ✅ passed | 40 ms |
| `LoginPage` | LoginPage navigates to home on successful login | ✅ passed | 198 ms |
| `LoginPage` | LoginPage displays API error with role='alert' for accessibility | ✅ passed | 231 ms |
| `LoginPage` | LoginPage navigates to redirect path from location state after login | ✅ passed | 191 ms |
| `LoginPage` | LoginPage has link to registration page | ✅ passed | 25 ms |
| `LoginPage` | LoginPage shows contextual message when redirected from submit-story | ✅ passed | 8 ms |
| `LoginPage` | LoginPage navigates to /submit-story after login when redirected from submit-story | ✅ passed | 222 ms |
| `LoginPage` | LoginPage shows success toast on successful login | ✅ passed | 210 ms |
| `LoginPage` | LoginPage shows error.response.data.detail when message is absent | ✅ passed | 236 ms |
| `LoginPage` | LoginPage shows hardcoded fallback when no response data is available | ✅ passed | 212 ms |
| `LoginPage` | LoginPage redirects away from login page when already authenticated | ✅ passed | 4 ms |
| `MapPage` | MapPage renders the map container | ✅ passed | 78 ms |
| `MapPage` | MapPage shows loading state while fetching | ✅ passed | 14 ms |
| `MapPage` | MapPage renders markers after successful fetch | ✅ passed | 34 ms |
| `MapPage` | MapPage shows error alert when API fails | ✅ passed | 161 ms |
| `MapPage` | MapPage retry button refetches after error | ✅ passed | 131 ms |
| `MapPage` | MapPage shows no markers when API returns an empty FeatureCollection | ✅ passed | 10 ms |
| `MapPage` | MapPage search status indicator shows story count when filters are active and results exist | ✅ passed | 24 ms |
| `MapPage` | MapPage search status indicator shows singular 'story' when exactly one result exists | ✅ passed | 23 ms |
| `MapPage` | MapPage search status indicator shows empty message when filters are active but no results exist | ✅ passed | 21 ms |
| `MapPage` | MapPage search status indicator shows cap notice when totalCount exceeds 100 with q filter | ✅ passed | 43 ms |
| `MapPage` | MapPage search status indicator does not show indicator while loading | ✅ passed | 14 ms |
| `MapPage` | MapPage search status indicator does not show indicator when no filters are active | ✅ passed | 13 ms |
| `NotFoundPage` | NotFoundPage renders the 404 heading | ✅ passed | 220 ms |
| `NotFoundPage` | NotFoundPage renders a friendly message | ✅ passed | 43 ms |
| `NotFoundPage` | NotFoundPage renders a description paragraph | ✅ passed | 9 ms |
| `NotFoundPage` | NotFoundPage renders a link back to home | ✅ passed | 25 ms |
| `NotFoundPage` | NotFoundPage navigates to home when the link is clicked | ✅ passed | 56 ms |
| `ProfileCompletionPage` | ProfileCompletionPage renders all form fields | ✅ passed | 331 ms |
| `ProfileCompletionPage` | ProfileCompletionPage renders all privacy toggles | ✅ passed | 52 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows the page title and description | ✅ passed | 31 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows errors when required fields are empty on submit | ✅ passed | 109 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows error when name is empty | ✅ passed | 247 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows error when surname is empty | ✅ passed | 188 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows error when location exceeds 255 characters | ✅ passed | 1.89 s |
| `ProfileCompletionPage` | ProfileCompletionPage accepts a valid birth date | ✅ passed | 175 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows error when a non-image file is uploaded | ✅ passed | 26 ms |
| `ProfileCompletionPage` | ProfileCompletionPage accepts a valid image file upload | ✅ passed | 48 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows photo preview after valid image upload | ✅ passed | 58 ms |
| `ProfileCompletionPage` | ProfileCompletionPage remove photo button is not shown before a photo is selected | ✅ passed | 32 ms |
| `ProfileCompletionPage` | ProfileCompletionPage remove photo button appears after a photo is selected | ✅ passed | 57 ms |
| `ProfileCompletionPage` | ProfileCompletionPage clicking remove photo clears the preview, filename, and remove button | ✅ passed | 137 ms |
| `ProfileCompletionPage` | ProfileCompletionPage submits without a photo after removing the selected file | ✅ passed | 350 ms |
| `ProfileCompletionPage` | ProfileCompletionPage calls updateCurrentUser with required fields only | ✅ passed | 200 ms |
| `ProfileCompletionPage` | ProfileCompletionPage navigates to home after successful submission with no 'from' state | ✅ passed | 226 ms |
| `ProfileCompletionPage` | ProfileCompletionPage navigates to original destination after successful submission when 'from' state exists | ✅ passed | 222 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows success toast on profile completion | ✅ passed | 212 ms |
| `ProfileCompletionPage` | ProfileCompletionPage includes optional fields when provided | ✅ passed | 441 ms |
| `ProfileCompletionPage` | ProfileCompletionPage includes profile photo in payload when a valid image is uploaded | ✅ passed | 207 ms |
| `ProfileCompletionPage` | ProfileCompletionPage sends is_name_public in profile payload | ✅ passed | 234 ms |
| `ProfileCompletionPage` | ProfileCompletionPage sends is_username_public in userFields payload | ✅ passed | 246 ms |
| `ProfileCompletionPage` | ProfileCompletionPage sends is_location_public in profile payload when toggled off | ✅ passed | 241 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows generic API error on failure | ✅ passed | 176 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows backend field errors for profile fields | ✅ passed | 222 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows loading state and disables button during submission | ✅ passed | 163 ms |
| `ProfileCompletionPage` | ProfileCompletionPage clears name error when user starts typing | ✅ passed | 105 ms |
| `ProfileCompletionPage` | ProfileCompletionPage clears surname error when user starts typing | ✅ passed | 100 ms |
| `ProfileCompletionPage` | ProfileCompletionPage skip link points to home when no 'from' state | ✅ passed | 37 ms |
| `ProfileCompletionPage` | ProfileCompletionPage skip link points to original destination when 'from' state exists | ✅ passed | 29 ms |
| `ProfilePage` | ProfilePage shows loading skeleton while fetching | ✅ passed | 54 ms |
| `ProfilePage` | ProfilePage displays user info after successful fetch | ✅ passed | 80 ms |
| `ProfilePage` | ProfilePage shows story listing coming soon message | ✅ passed | 24 ms |
| `ProfilePage` | ProfilePage shows error state on API failure | ✅ passed | 178 ms |
| `ProfilePage` | ProfilePage retry button re-fetches data after error | ✅ passed | 109 ms |
| `ProfilePage` | ProfilePage displays story count matching published_story_count | ✅ passed | 19 ms |
| `ProfilePage` | ProfilePage displays singular 'story' when published_story_count is 1 | ✅ passed | 20 ms |
| `ProfilePage` | ProfilePage hides bio when not present | ✅ passed | 23 ms |
| `ProfilePage` | ProfilePage hides total_points when zero | ✅ passed | 23 ms |
| `RegisterPage` | RegisterPage renders registration form with all required fields | ✅ passed | 331 ms |
| `RegisterPage` | RegisterPage shows error when username is empty | ✅ passed | 710 ms |
| `RegisterPage` | RegisterPage shows error when email is empty | ✅ passed | 416 ms |
| `RegisterPage` | RegisterPage shows error for invalid email format | ✅ passed | 394 ms |
| `RegisterPage` | RegisterPage shows error when password is empty | ✅ passed | 322 ms |
| `RegisterPage` | RegisterPage shows error when password is too short | ✅ passed | 361 ms |
| `RegisterPage` | RegisterPage shows error when password lacks uppercase letter | ✅ passed | 410 ms |
| `RegisterPage` | RegisterPage shows error when password lacks lowercase letter | ✅ passed | 547 ms |
| `RegisterPage` | RegisterPage shows error when password lacks a number | ✅ passed | 566 ms |
| `RegisterPage` | RegisterPage shows error when confirm password is empty | ✅ passed | 470 ms |
| `RegisterPage` | RegisterPage shows error when passwords do not match | ✅ passed | 500 ms |
| `RegisterPage` | RegisterPage calls register with correct arguments on valid submission | ✅ passed | 459 ms |
| `RegisterPage` | RegisterPage calls login with email and password after successful registration | ✅ passed | 519 ms |
| `RegisterPage` | RegisterPage navigates to /complete-profile after successful registration and auto-login | ✅ passed | 477 ms |
| `RegisterPage` | RegisterPage passes the original destination in state when navigating to /complete-profile | ✅ passed | 571 ms |
| `RegisterPage` | RegisterPage preserves URL search params in state when navigating to /complete-profile | ✅ passed | 541 ms |
| `RegisterPage` | RegisterPage shows welcome toast on successful registration and auto-login | ✅ passed | 452 ms |
| `RegisterPage` | RegisterPage navigates to /login with from state when auto-login fails | ✅ passed | 485 ms |
| `RegisterPage` | RegisterPage shows a sign-in guidance toast when auto-login fails | ✅ passed | 432 ms |
| `RegisterPage` | RegisterPage shows loading state and disables button during submission | ✅ passed | 400 ms |
| `RegisterPage` | RegisterPage shows generic API error on failure | ✅ passed | 381 ms |
| `RegisterPage` | RegisterPage shows API error with role='alert' for accessibility | ✅ passed | 328 ms |
| `RegisterPage` | RegisterPage displays backend field error for duplicate email | ✅ passed | 369 ms |
| `RegisterPage` | RegisterPage displays backend field error for duplicate username | ✅ passed | 388 ms |
| `RegisterPage` | RegisterPage clears field error when user starts typing in that field | ✅ passed | 78 ms |
| `RegisterPage` | RegisterPage toggles password visibility | ✅ passed | 46 ms |
| `RegisterPage` | RegisterPage toggles confirm password visibility | ✅ passed | 39 ms |
| `RegisterPage` | RegisterPage has a link to the login page | ✅ passed | 18 ms |
| `StoryDetailPage` | StoryDetailPage shows loading skeleton while fetching | ✅ passed | 71 ms |
| `StoryDetailPage` | StoryDetailPage renders story title after successful fetch | ✅ passed | 348 ms |
| `StoryDetailPage` | StoryDetailPage renders location name | ✅ passed | 35 ms |
| `StoryDetailPage` | StoryDetailPage renders formatted time period | ✅ passed | 25 ms |
| `StoryDetailPage` | StoryDetailPage renders submitted date with 'Date added' label | ✅ passed | 18 ms |
| `StoryDetailPage` | StoryDetailPage renders each narrative paragraph separately | ✅ passed | 16 ms |
| `StoryDetailPage` | StoryDetailPage shows not-found state on 404 response | ✅ passed | 13 ms |
| `StoryDetailPage` | StoryDetailPage shows error state on non-404 API failure | ✅ passed | 40 ms |
| `StoryDetailPage` | StoryDetailPage shows API error detail message when provided | ✅ passed | 29 ms |
| `StoryDetailPage` | StoryDetailPage retry button re-fetches the story after error | ✅ passed | 132 ms |
| `StoryDetailPage` | StoryDetailPage stories link is present in loaded state | ✅ passed | 58 ms |
| `StoryDetailPage` | StoryDetailPage stories link is present in not-found state | ✅ passed | 27 ms |
| `StoryDetailPage` | StoryDetailPage stories link is present in error state | ✅ passed | 45 ms |
| `StoryDetailPage` | StoryDetailPage renders contributor name as a link to their profile | ✅ passed | 39 ms |
| `StoryDetailPage` | StoryDetailPage omits contributor name when absent | ✅ passed | 28 ms |
| `StoryDetailPage` | StoryDetailPage renders images from media_items when present | ✅ passed | 35 ms |
| `StoryDetailPage` | StoryDetailPage does not render image section when media_items are absent | ✅ passed | 45 ms |
| `StoryDetailPage` | StoryDetailPage only renders image media_type items, not audio or video | ✅ passed | 39 ms |
| `StoryDetailPage` | StoryDetailPage renders map when coordinates are present | ✅ passed | 19 ms |
| `StoryDetailPage` | StoryDetailPage does not render map when coordinates are absent | ✅ passed | 35 ms |
| `StoryDetailPage` | StoryDetailPage omits location when location_name is absent | ✅ passed | 38 ms |
| `StoryDetailPage` | StoryDetailPage omits date when submitted_at is absent | ✅ passed | 33 ms |
| `StoryDetailPage` | StoryDetailPage calls getStoryById with the correct id from the URL | ✅ passed | 17 ms |
| `StoryDetailPage` | StoryDetailPage renders decade time period correctly | ✅ passed | 16 ms |
| `StoryDetailPage` | StoryDetailPage renders LikeButton with story like data | ✅ passed | 15 ms |
| `StoryDetailPage` | StoryDetailPage renders comment count from CommentSection next to like button | ✅ passed | 20 ms |
| `StoryDetailPage` | StoryDetailPage renders CommentSection with story id | ✅ passed | 14 ms |
| `StoryDetailPage` | StoryDetailPage renders year range time period correctly | ✅ passed | 25 ms |
| `StoryDetailPage` | StoryDetailPage back button navigates to map when navigated from map view | ✅ passed | 67 ms |
| `StoryDetailPage` | StoryDetailPage back button navigates to feed when no from state | ✅ passed | 58 ms |
| `StoryDetailPage` | StoryDetailPage delete story does not show delete button when user is not authenticated | ✅ passed | 30 ms |
| `StoryDetailPage` | StoryDetailPage delete story does not show delete button when user is not the owner or admin | ✅ passed | 29 ms |
| `StoryDetailPage` | StoryDetailPage delete story shows delete button when user is the story owner | ✅ passed | 39 ms |
| `StoryDetailPage` | StoryDetailPage delete story shows delete button when user is admin | ✅ passed | 39 ms |
| `StoryDetailPage` | StoryDetailPage delete story does not delete when confirmation is cancelled | ✅ passed | 148 ms |
| `StoryDetailPage` | StoryDetailPage delete story deletes story and navigates to feed on success | ✅ passed | 114 ms |
| `StoryDetailPage` | StoryDetailPage delete story shows error toast on delete failure | ✅ passed | 136 ms |
| `SubmitStoryPage` | SubmitStoryPage renders all form fields | ✅ passed | 337 ms |
| `SubmitStoryPage` | SubmitStoryPage shows validation errors when submitting empty form | ✅ passed | 122 ms |
| `SubmitStoryPage` | SubmitStoryPage shows year input for exact_year time type | ✅ passed | 17 ms |
| `SubmitStoryPage` | SubmitStoryPage shows year range inputs when year_range is selected | ✅ passed | 65 ms |
| `SubmitStoryPage` | SubmitStoryPage validates year range - start must be before end | ✅ passed | 616 ms |
| `SubmitStoryPage` | SubmitStoryPage validates year range - both years required | ✅ passed | 98 ms |
| `SubmitStoryPage` | SubmitStoryPage rejects image files that are not JPG/PNG | ✅ passed | 22 ms |
| `SubmitStoryPage` | SubmitStoryPage rejects images larger than 2MB | ✅ passed | 19 ms |
| `SubmitStoryPage` | SubmitStoryPage shows image preview for valid image | ✅ passed | 58 ms |
| `SubmitStoryPage` | SubmitStoryPage submits form successfully and navigates | ✅ passed | 384 ms |
| `SubmitStoryPage` | SubmitStoryPage shows API error message on submission failure | ✅ passed | 389 ms |
| `SubmitStoryPage` | SubmitStoryPage renders tag checkboxes | ✅ passed | 22 ms |
| `SubmitStoryPage` | SubmitStoryPage uploads image after story creation when image is selected | ✅ passed | 375 ms |
| `SubmitStoryPage` | SubmitStoryPage navigates and shows error toast when image upload fails after story creation | ✅ passed | 342 ms |
| `SubmitStoryPage` | SubmitStoryPage does not call uploadStoryImage when no image is selected | ✅ passed | 342 ms |
| `SubmitStoryPage` | SubmitStoryPage limits tag selection to 3 | ✅ passed | 114 ms |
| `api` | api service attaches Authorization header when access token exists | ✅ passed | 14 ms |
| `api` | api service does not attach Authorization header when no token exists | ✅ passed | 1 ms |
| `api` | api service clears tokens and navigates to /login on 401 when no refresh token | ✅ passed | 9 ms |
| `api` | api service does not crash when navigationRef.navigate is null on 401 | ✅ passed | 2 ms |
| `api` | api service refreshes token and retries original request on 401 | ✅ passed | 2 ms |
| `api` | api service clears tokens and redirects when refresh fails | ✅ passed | 5 ms |
| `api` | api service does not attempt refresh for auth endpoints | ✅ passed | 2 ms |
| `api` | api service does not retry infinitely if retried request also returns 401 | ✅ passed | 2 ms |
| `api` | api service only makes one refresh request for concurrent 401s | ✅ passed | 3 ms |
| `authService` | authService login calls API and stores tokens via tokenStore | ✅ passed | 8 ms |
| `authService` | authService login does not store tokens on failure | ✅ passed | 2 ms |
| `authService` | authService register calls register endpoint and returns data | ✅ passed | 0 ms |
| `authService` | authService logout calls API with refresh token and clears tokenStore | ✅ passed | 0 ms |
| `authService` | authService logout always resolves even if API call fails | ✅ passed | 1 ms |
| `authService` | authService logout clears tokenStore even when API fails | ✅ passed | 0 ms |
| `storyService` | storyService getStories returns paginated response from API | ✅ passed | 2 ms |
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
| `storyService` | storyService getMapStories calls GET /stories/map/ with no params by default | ✅ passed | 0 ms |
| `storyService` | storyService getMapStories returns the GeoJSON FeatureCollection from the map endpoint with totalCount | ✅ passed | 0 ms |
| `storyService` | storyService getMapStories passes yearFrom, yearTo and location filter params to map API | ✅ passed | 0 ms |
| `storyService` | storyService getMapStories calls search API when q is provided and adapts results into a FeatureCollection | ✅ passed | 1 ms |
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
| `AppLayout` | AppLayout renders navbar with public links | ✅ passed | 66 ms |
| `AppLayout` | AppLayout shows Login and Register buttons when unauthenticated | ✅ passed | 17 ms |
| `AppLayout` | AppLayout shows Submit Story link for unauthenticated users | ✅ passed | 9 ms |
| `AppLayout` | AppLayout shows username linking to profile, Logout, and Submit Story when authenticated | ✅ passed | 232 ms |
| `AppLayout` | AppLayout highlights active route | ✅ passed | 18 ms |
| `AppLayout` | AppLayout calls logout and navigates to / on logout click | ✅ passed | 75 ms |
| `AppLayout` | AppLayout renders page content via Outlet | ✅ passed | 11 ms |
| `AppLayout` | AppLayout Map link carries current search params when on the Feed page | ✅ passed | 51 ms |
| `AppLayout` | AppLayout Feed link carries current search params when on the Map page | ✅ passed | 42 ms |
| `AppLayout` | AppLayout Map and Feed links use bare paths when on a non-filter page | ✅ passed | 45 ms |
| `AppLayout` | AppLayout Map and Feed links use bare paths when there are no active filters | ✅ passed | 32 ms |
| `AppLayout` | AppLayout Map link is still highlighted when filters are active on /map | ✅ passed | 26 ms |
| `AppLayout` | AppLayout Feed link is still highlighted when filters are active on / | ✅ passed | 19 ms |
| `AppLayout` | AppLayout renders mobile hamburger button | ✅ passed | 19 ms |
| `AppLayout` | AppLayout mobile drawer Login button navigates to /login | ✅ passed | 199 ms |
| `AppLayout` | AppLayout mobile drawer Register button navigates to /register | ✅ passed | 149 ms |
| `CommentSection` | CommentSection loading and error states shows loading indicator while fetching | ✅ passed | 53 ms |
| `CommentSection` | CommentSection loading and error states shows error message when fetch fails | ✅ passed | 193 ms |
| `CommentSection` | CommentSection comment list rendering shows empty state when no comments | ✅ passed | 14 ms |
| `CommentSection` | CommentSection comment list rendering renders a list of comments with author and text | ✅ passed | 37 ms |
| `CommentSection` | CommentSection comment list rendering displays comments in reverse chronological order (most recent first) | ✅ passed | 63 ms |
| `CommentSection` | CommentSection comment list rendering shows the comment count in the heading | ✅ passed | 67 ms |
| `CommentSection` | CommentSection comment list rendering renders 'Anonymous' for comments without an author username | ✅ passed | 11 ms |
| `CommentSection` | CommentSection unauthenticated user shows a login prompt instead of the comment form | ✅ passed | 33 ms |
| `CommentSection` | CommentSection unauthenticated user login prompt links to /login | ✅ passed | 29 ms |
| `CommentSection` | CommentSection authenticated user shows the comment input form | ✅ passed | 67 ms |
| `CommentSection` | CommentSection authenticated user submits a new comment and shows it at the top | ✅ passed | 196 ms |
| `CommentSection` | CommentSection authenticated user disables submit button and shows loading state during submission | ✅ passed | 107 ms |
| `CommentSection` | CommentSection authenticated user clears the input after successful submission | ✅ passed | 104 ms |
| `CommentSection` | CommentSection authenticated user shows an error message when comment submission fails | ✅ passed | 91 ms |
| `CommentSection` | CommentSection authenticated user disables submit when text is empty | ✅ passed | 14 ms |
| `CommentSection` | CommentSection authenticated user shows delete button only on own comments | ✅ passed | 26 ms |
| `CommentSection` | CommentSection authenticated user clicking delete shows inline confirmation with Delete and Cancel buttons | ✅ passed | 84 ms |
| `CommentSection` | CommentSection authenticated user hides the trash icon while inline confirmation is open | ✅ passed | 69 ms |
| `CommentSection` | CommentSection authenticated user deletes own comment after inline confirmation | ✅ passed | 91 ms |
| `CommentSection` | CommentSection authenticated user cancelling inline confirmation keeps the comment and restores the trash icon | ✅ passed | 97 ms |
| `CommentSection` | CommentSection authenticated user shows an error message when delete fails | ✅ passed | 93 ms |
| `CommentSection` | CommentSection onUserCommentedChange callback calls onUserCommentedChange(false) when the current user has no comments | ✅ passed | 6 ms |
| `CommentSection` | CommentSection onUserCommentedChange callback calls onUserCommentedChange(true) when the current user has a comment | ✅ passed | 57 ms |
| `CommentSection` | CommentSection onUserCommentedChange callback calls onUserCommentedChange(false) when user is unauthenticated | ✅ passed | 8 ms |
| `CommentSection` | CommentSection onUserCommentedChange callback calls onUserCommentedChange(true) after the user posts a new comment | ✅ passed | 91 ms |
| `LikeButton` | LikeButton unauthenticated user displays the like count | ✅ passed | 56 ms |
| `LikeButton` | LikeButton unauthenticated user shows a login prompt instead of a toggle button | ✅ passed | 197 ms |
| `LikeButton` | LikeButton unauthenticated user login prompt links to /login | ✅ passed | 58 ms |
| `LikeButton` | LikeButton authenticated user renders a like button with the current count | ✅ passed | 35 ms |
| `LikeButton` | LikeButton authenticated user shows 'Unlike story' label when already liked | ✅ passed | 18 ms |
| `LikeButton` | LikeButton authenticated user optimistically increments count and calls likeStory on click | ✅ passed | 67 ms |
| `LikeButton` | LikeButton authenticated user optimistically decrements count and calls unlikeStory when unliking | ✅ passed | 26 ms |
| `LikeButton` | LikeButton authenticated user reverts like on API error | ✅ passed | 46 ms |
| `LikeButton` | LikeButton authenticated user reverts unlike on API error | ✅ passed | 45 ms |
| `MapPicker` | MapPicker renders the map container | ✅ passed | 31 ms |
| `MapPicker` | MapPicker does not show marker when value is null | ✅ passed | 5 ms |
| `MapPicker` | MapPicker shows marker when value is provided | ✅ passed | 5 ms |
| `MapPicker` | MapPicker displays coordinates when value is provided | ✅ passed | 8 ms |
| `MapPicker` | MapPicker shows instruction text when no location selected | ✅ passed | 4 ms |
| `MapPicker` | MapPicker calls onChange when map is clicked | ✅ passed | 5 ms |
| `MapView` | MapView renders the map container | ✅ passed | 36 ms |
| `MapView` | MapView renders a marker for each feature in the FeatureCollection | ✅ passed | 19 ms |
| `MapView` | MapView passes the FeatureCollection as-is to the GeoJSON layer | ✅ passed | 6 ms |
| `MapView` | MapView does not render a GeoJSON layer when the FeatureCollection is empty | ✅ passed | 4 ms |
| `MapView` | MapView handles a missing featureCollection prop without crashing | ✅ passed | 4 ms |
| `MapView` | MapView shows loading overlay when loading is true | ✅ passed | 151 ms |
| `MapView` | MapView hides loading overlay when loading is false | ✅ passed | 3 ms |
| `MapView` | MapView exposes the feature title in the marker element | ✅ passed | 6 ms |
| `MapView` | onEachFeature binds a popup whose HTML contains title, location, time period, and a Read more link | ✅ passed | 1 ms |
| `MapView` | onEachFeature omits the location line when location_name is missing | ✅ passed | 0 ms |
| `MapView` | StoryLinkInterceptor intercepts clicks on /stories/ anchors inside the map and navigates via react-router | ✅ passed | 93 ms |
| `StoryPopup` | StoryPopup renders title, location, and time period | ✅ passed | 33 ms |
| `StoryPopup` | StoryPopup handles missing location_name | ✅ passed | 5 ms |
| `StoryPopup` | StoryPopup 'Read more' links to the correct story URL | ✅ passed | 4 ms |
| `ActiveFilters` | ActiveFilters renders nothing when no filters are active | ✅ passed | 22 ms |
| `ActiveFilters` | ActiveFilters shows a chip for the search query | ✅ passed | 34 ms |
| `ActiveFilters` | ActiveFilters shows a combined year range chip when both yearFrom and yearTo are set | ✅ passed | 5 ms |
| `ActiveFilters` | ActiveFilters shows 'From N' chip when only yearFrom is set | ✅ passed | 8 ms |
| `ActiveFilters` | ActiveFilters shows 'To N' chip when only yearTo is set | ✅ passed | 3 ms |
| `ActiveFilters` | ActiveFilters shows a location chip | ✅ passed | 3 ms |
| `ActiveFilters` | ActiveFilters shows multiple chips simultaneously | ✅ passed | 8 ms |
| `ActiveFilters` | ActiveFilters shows a Clear all button when any filter is active | ✅ passed | 159 ms |
| `ActiveFilters` | ActiveFilters calls onRemove('q') when search chip X is clicked | ✅ passed | 70 ms |
| `ActiveFilters` | ActiveFilters calls onRemove('year_range') when combined year chip X is clicked | ✅ passed | 52 ms |
| `ActiveFilters` | ActiveFilters calls onRemove('year_from') when From chip X is clicked | ✅ passed | 31 ms |
| `ActiveFilters` | ActiveFilters calls onRemove('location') when location chip X is clicked | ✅ passed | 41 ms |
| `ActiveFilters` | ActiveFilters calls onClearAll when Clear all button is clicked | ✅ passed | 29 ms |
| `FilterPanel` | FilterPanel renders a Filters toggle button | ✅ passed | 256 ms |
| `FilterPanel` | FilterPanel shows active filter count badge when activeCount > 0 | ✅ passed | 22 ms |
| `FilterPanel` | FilterPanel panel is initially hidden | ✅ passed | 4 ms |
| `FilterPanel` | FilterPanel opens the panel when toggle button is clicked | ✅ passed | 125 ms |
| `FilterPanel` | FilterPanel closes the panel after clicking Apply | ✅ passed | 114 ms |
| `FilterPanel` | FilterPanel calls onApply with entered values when Apply is clicked | ✅ passed | 359 ms |
| `FilterPanel` | FilterPanel shows validation error when yearFrom > yearTo | ✅ passed | 239 ms |
| `FilterPanel` | FilterPanel resets form and calls onApply with empty values when Reset filters is clicked | ✅ passed | 60 ms |
| `FilterPanel` | FilterPanel initialises form fields from props on mount | ✅ passed | 29 ms |
| `FilterPanel` | FilterPanel year fields are empty on first open (placeholder visible) | ✅ passed | 28 ms |
| `FilterPanel` | FilterPanel both inputs have min=1000 and max=2030 | ✅ passed | 31 ms |
| `FilterPanel` | FilterPanel ArrowUp on empty From year sets it to 1980 | ✅ passed | 59 ms |
| `FilterPanel` | FilterPanel ArrowUp on empty To year sets it to 2026 | ✅ passed | 48 ms |
| `FilterPanel` | FilterPanel shows validation error when year is below 1000 | ✅ passed | 140 ms |
| `FilterPanel` | FilterPanel clamps typed year above 2030 to 2030 on From year field | ✅ passed | 73 ms |
| `FilterPanel` | FilterPanel clamps typed year above 2030 to 2030 on To year field | ✅ passed | 57 ms |
| `FilterPanel` | FilterPanel does not clamp years within valid range | ✅ passed | 62 ms |
| `SearchBar` | SearchBar renders a search input | ✅ passed | 234 ms |
| `SearchBar` | SearchBar shows the defaultValue in the input | ✅ passed | 27 ms |
| `SearchBar` | SearchBar shows a clear button only when input has a value | ✅ passed | 107 ms |
| `SearchBar` | SearchBar calls onSearch with empty string when clear button is clicked | ✅ passed | 37 ms |
| `SearchBar` | SearchBar syncs input value when defaultValue prop changes | ✅ passed | 62 ms |
| `SearchBar` | SearchBar debounce behaviour (fake timers) does not call onSearch immediately after input changes | ✅ passed | 18 ms |
| `SearchBar` | SearchBar debounce behaviour (fake timers) calls onSearch after the 300 ms debounce window | ✅ passed | 16 ms |
| `SearchBar` | SearchBar debounce behaviour (fake timers) does not call onSearch on initial mount | ✅ passed | 4 ms |
| `SearchBar` | SearchBar debounce behaviour (fake timers) calls onSearch with the latest value after the user pauses typing | ✅ passed | 15 ms |
| `SearchFilter` | SearchFilter renders search bar and filters button | ✅ passed | 292 ms |
| `SearchFilter` | SearchFilter does not show active filters section when no filters are set | ✅ passed | 11 ms |
| `SearchFilter` | SearchFilter pre-populates search input from URL param q | ✅ passed | 32 ms |
| `SearchFilter` | SearchFilter pre-shows active filter chips from URL params | ✅ passed | 25 ms |
| `SearchFilter` | SearchFilter pre-shows search chip from URL param q | ✅ passed | 13 ms |
| `SearchFilter` | SearchFilter removing a chip removes it from the active filters | ✅ passed | 111 ms |
| `SearchFilter` | SearchFilter Clear all removes all active filters | ✅ passed | 69 ms |
| `SearchFilter` | SearchFilter shows year range chip after applying year filters via panel | ✅ passed | 290 ms |
| `SearchFilter` | SearchFilter shows location chip after applying location filter via panel | ✅ passed | 141 ms |
| `SearchFilter` | SearchFilter shows filter count badge on the Filters button when filters are active | ✅ passed | 32 ms |
| `SearchFilter` | SearchFilter removing the year range chip removes it and clears search input value updates | ✅ passed | 56 ms |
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
| `StoryCard` | StoryCard renders the formatted time period | ✅ passed | 11 ms |
| `StoryCard` | StoryCard renders preview_text with a trailing ellipsis | ✅ passed | 10 ms |
| `StoryCard` | StoryCard renders nothing for preview when preview_text is absent | ✅ passed | 9 ms |
| `StoryCard` | StoryCard renders the contributor name | ✅ passed | 24 ms |
| `StoryCard` | StoryCard does not render contributor name when absent | ✅ passed | 7 ms |
| `StoryCard` | StoryCard card link points to /stories/:id | ✅ passed | 127 ms |
| `StoryCard` | StoryCard renders year_range time period | ✅ passed | 12 ms |
| `StoryCard` | StoryCard renders approximate_year time period | ✅ passed | 8 ms |
| `StoryCard` | StoryCard renders decade time period | ✅ passed | 7 ms |
| `StoryCard` | StoryCard renders heart as not liked by default | ✅ passed | 7 ms |
| `StoryCard` | StoryCard renders heart as liked when user_has_liked is true | ✅ passed | 7 ms |
| `StoryDetailMap` | StoryDetailMap renders the map container | ✅ passed | 42 ms |
| `StoryDetailMap` | StoryDetailMap centers the map on the provided coordinates | ✅ passed | 8 ms |
| `StoryDetailMap` | StoryDetailMap renders a marker at the provided coordinates | ✅ passed | 11 ms |
| `StoryDetailMap` | StoryDetailMap uses zoom level 14 | ✅ passed | 7 ms |
| `StructuredData` | StructuredData renders a <script type='application/ld+json'> tag | ✅ passed | 26 ms |
| `StructuredData` | StructuredData returns null when neither story nor user is provided | ✅ passed | 1 ms |
| `StructuredData` | StructuredData escapes </script> sequences in user-supplied content | ✅ passed | 4 ms |
| `StructuredData` | StructuredData story mapping includes author.name when contributor_name is present | ✅ passed | 8 ms |
| `StructuredData` | StructuredData story mapping omits author entirely when contributor_name is null (anonymous story) | ✅ passed | 6 ms |
| `StructuredData` | StructuredData story mapping does not emit image/audio/video keys when there are no media items | ✅ passed | 7 ms |
| `StructuredData` | StructuredData story mapping does not emit keywords when tags are absent or empty | ✅ passed | 6 ms |
| `StructuredData` | StructuredData story mapping emits keywords when tags are provided | ✅ passed | 8 ms |
| `StructuredData` | StructuredData story mapping splits mixed media items into image/audio/video arrays | ✅ passed | 12 ms |
| `StructuredData` | StructuredData story mapping temporal coverage derivation exact_year yields the year as a string | ✅ passed | 10 ms |
| `StructuredData` | StructuredData story mapping temporal coverage derivation approximate_year yields the year as a string | ✅ passed | 3 ms |
| `StructuredData` | StructuredData story mapping temporal coverage derivation decade yields start/end of the decade | ✅ passed | 3 ms |
| `StructuredData` | StructuredData story mapping temporal coverage derivation year_range yields start/end | ✅ passed | 1 ms |
| `StructuredData` | StructuredData story mapping temporal coverage derivation prefers temporal_coverage_iso8601 from the API over derivation | ✅ passed | 1 ms |
| `StructuredData` | StructuredData user mapping emits Person with name and the canonical @id | ✅ passed | 1 ms |
| `StructuredData` | StructuredData user mapping omits name when username is null (privacy) | ✅ passed | 2 ms |
| `EmptyState` | EmptyState renders with default props | ✅ passed | 62 ms |
| `EmptyState` | EmptyState displays a custom title | ✅ passed | 7 ms |
| `EmptyState` | EmptyState displays a custom message | ✅ passed | 5 ms |
| `EmptyState` | EmptyState does not render CTA button when actionLabel/onAction are not provided | ✅ passed | 15 ms |
| `EmptyState` | EmptyState renders CTA button when actionLabel and onAction are provided | ✅ passed | 172 ms |
| `EmptyState` | EmptyState calls onAction when CTA button is clicked | ✅ passed | 71 ms |
| `EmptyState` | EmptyState accepts a custom icon component | ✅ passed | 4 ms |
| `EmptyState` | EmptyState does not render CTA if only actionLabel is given without onAction | ✅ passed | 4 ms |
| `ErrorState` | ErrorState renders with default props | ✅ passed | 204 ms |
| `ErrorState` | ErrorState displays a custom title | ✅ passed | 7 ms |
| `ErrorState` | ErrorState displays a custom message | ✅ passed | 5 ms |
| `ErrorState` | ErrorState does not render retry button when onRetry is not provided | ✅ passed | 6 ms |
| `ErrorState` | ErrorState renders retry button when onRetry is provided | ✅ passed | 41 ms |
| `ErrorState` | ErrorState calls onRetry when retry button is clicked | ✅ passed | 69 ms |
| `ErrorState` | ErrorState displays a custom retry label | ✅ passed | 18 ms |
| `ErrorState` | ErrorState has role=alert for accessibility | ✅ passed | 12 ms |
| `LoadingSkeleton` | Skeleton renders without crashing | ✅ passed | 42 ms |
| `LoadingSkeleton` | Skeleton has animate-pulse class | ✅ passed | 2 ms |
| `LoadingSkeleton` | Skeleton merges custom className | ✅ passed | 3 ms |
| `LoadingSkeleton` | SkeletonCard renders multiple skeleton blocks | ✅ passed | 6 ms |
| `LoadingSkeleton` | SkeletonPage renders without crashing | ✅ passed | 11 ms |
| `LoadingSpinner` | LoadingSpinner renders with default props | ✅ passed | 199 ms |
| `LoadingSpinner` | LoadingSpinner displays a custom message | ✅ passed | 8 ms |
| `LoadingSpinner` | LoadingSpinner renders screen-reader text when no message is provided | ✅ passed | 4 ms |
| `LoadingSpinner` | LoadingSpinner applies fullPage class when fullPage prop is true | ✅ passed | 5 ms |
| `LoadingSpinner` | LoadingSpinner does not apply fullPage class by default | ✅ passed | 3 ms |
| `LoadingSpinner` | LoadingSpinner merges custom className | ✅ passed | 3 ms |
| `Toaster` | Toaster renders nothing when there are no toasts | ✅ passed | 38 ms |
| `Toaster` | Toaster shows a success toast | ✅ passed | 244 ms |
| `Toaster` | Toaster shows an error toast | ✅ passed | 53 ms |
| `Toaster` | Toaster shows an info toast | ✅ passed | 39 ms |
| `Toaster` | Toaster dismisses a toast when the dismiss button is clicked | ✅ passed | 85 ms |
| `Toaster` | Toaster auto-dismisses after the specified duration | ✅ passed | 10 ms |
| `Toaster` | useToast throws when used outside ToastProvider | ✅ passed | 8 ms |

</details>

