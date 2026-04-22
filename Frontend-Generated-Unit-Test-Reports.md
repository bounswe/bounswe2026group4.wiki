# Frontend Generated Unit Test Reports

_Auto-generated: 2026-04-22 18:55 UTC — [CI run](https://github.com/bounswe/bounswe2026group4/actions/runs/24796656889)_

**[📄 View full HTML report](https://htmlpreview.github.io/?https://raw.githubusercontent.com/wiki/bounswe/bounswe2026group4/Frontend-Generated-Unit-Test-Reports.html)**

---

**✅ All passed** &nbsp;·&nbsp; 436 passed &nbsp;·&nbsp; 0 failed &nbsp;·&nbsp; 0 skipped &nbsp;·&nbsp; 436 total &nbsp;·&nbsp; 39.42 s

<details>
<summary>Full test list</summary>

| Suite | Test | Status | Duration |
|-------|------|--------|----------|
| `ProtectedRoute` | ProtectedRoute renders children when authenticated | ✅ passed | 34 ms |
| `ProtectedRoute` | ProtectedRoute redirects to /login when unauthenticated | ✅ passed | 9 ms |
| `ProtectedRoute` | ProtectedRoute redirects to /login with from state preserving the original path | ✅ passed | 6 ms |
| `AuthContext` | AuthContext starts unauthenticated with no user | ✅ passed | 35 ms |
| `AuthContext` | AuthContext restores user from localStorage on mount | ✅ passed | 5 ms |
| `AuthContext` | AuthContext login updates user and authentication state | ✅ passed | 231 ms |
| `AuthContext` | AuthContext logout clears auth state and tokens | ✅ passed | 102 ms |
| `AuthContext` | AuthContext login stores user in localStorage | ✅ passed | 51 ms |
| `AuthContext` | AuthContext logout removes user from localStorage | ✅ passed | 63 ms |
| `AuthContext` | AuthContext login failure keeps isAuthenticated false and user null | ✅ passed | 28 ms |
| `AuthContext` | AuthContext clears user when auth:logout event is dispatched | ✅ passed | 41 ms |
| `useAuth` | useAuth throws when used outside AuthProvider | ✅ passed | 14 ms |
| `useAuth` | useAuth returns context value when used inside provider | ✅ passed | 3 ms |
| `useFilterState` | useFilterState returns default values when URL has no params | ✅ passed | 28 ms |
| `useFilterState` | useFilterState parses URL params correctly | ✅ passed | 3 ms |
| `useFilterState` | useFilterState setFilters updates URL params | ✅ passed | 6 ms |
| `useFilterState` | useFilterState setFilters resets page to 1 when non-page params change | ✅ passed | 4 ms |
| `useFilterState` | useFilterState setFilters does NOT reset page when only page changes | ✅ passed | 3 ms |
| `useFilterState` | useFilterState removeFilter removes a single param and resets page | ✅ passed | 3 ms |
| `useFilterState` | useFilterState clearAll removes all params | ✅ passed | 3 ms |
| `useFilterState` | useFilterState setFilters removes param when value is empty string | ✅ passed | 5 ms |
| `useFilterState` | useFilterState hasActiveFilters is true when any filter param is set | ✅ passed | 2 ms |
| `FeedPage` | FeedPage shows loading skeletons while fetching | ✅ passed | 77 ms |
| `FeedPage` | FeedPage renders story cards after successful fetch | ✅ passed | 55 ms |
| `FeedPage` | FeedPage shows empty state when results are empty | ✅ passed | 31 ms |
| `FeedPage` | FeedPage shows 'no results' empty state when filters are active and results are empty | ✅ passed | 59 ms |
| `FeedPage` | FeedPage shows error state when API throws | ✅ passed | 184 ms |
| `FeedPage` | FeedPage retry button calls service again after error | ✅ passed | 159 ms |
| `FeedPage` | FeedPage shows pagination controls when stories are present | ✅ passed | 100 ms |
| `FeedPage` | FeedPage previous button is disabled on page 1 | ✅ passed | 114 ms |
| `FeedPage` | FeedPage next button is disabled when next is null | ✅ passed | 64 ms |
| `FeedPage` | FeedPage next button is enabled when next is not null | ✅ passed | 81 ms |
| `FeedPage` | FeedPage clicking next button fetches page 2 | ✅ passed | 95 ms |
| `FeedPage` | FeedPage clicking previous button fetches previous page | ✅ passed | 228 ms |
| `FeedPage` | FeedPage displays current page and total pages | ✅ passed | 36 ms |
| `FeedPage` | FeedPage shows 'Most Recent' sort button | ✅ passed | 28 ms |
| `FeedPage` | FeedPage renders the page heading | ✅ passed | 28 ms |
| `FeedPage` | FeedPage each story card is a link to /stories/:id | ✅ passed | 46 ms |
| `FeedPage` | FeedPage renders the search bar | ✅ passed | 37 ms |
| `FeedPage` | FeedPage calls getStories with q param from URL | ✅ passed | 20 ms |
| `FeedPage` | FeedPage calls getStories with year filter params from URL | ✅ passed | 24 ms |
| `FeedPage` | FeedPage shows result count when filters are active and stories exist | ✅ passed | 38 ms |
| `LoginPage` | LoginPage renders login form correctly | ✅ passed | 259 ms |
| `LoginPage` | LoginPage shows validation error for empty email | ✅ passed | 95 ms |
| `LoginPage` | LoginPage shows validation error for empty password | ✅ passed | 193 ms |
| `LoginPage` | LoginPage does not submit when email format is invalid | ✅ passed | 223 ms |
| `LoginPage` | LoginPage submits form with valid credentials via auth context | ✅ passed | 247 ms |
| `LoginPage` | LoginPage shows loading state during submission | ✅ passed | 218 ms |
| `LoginPage` | LoginPage shows API error message on login failure | ✅ passed | 206 ms |
| `LoginPage` | LoginPage toggles password visibility | ✅ passed | 39 ms |
| `LoginPage` | LoginPage navigates to home on successful login | ✅ passed | 195 ms |
| `LoginPage` | LoginPage displays API error with role='alert' for accessibility | ✅ passed | 218 ms |
| `LoginPage` | LoginPage navigates to redirect path from location state after login | ✅ passed | 212 ms |
| `LoginPage` | LoginPage has link to registration page | ✅ passed | 25 ms |
| `LoginPage` | LoginPage shows contextual message when redirected from submit-story | ✅ passed | 9 ms |
| `LoginPage` | LoginPage navigates to /submit-story after login when redirected from submit-story | ✅ passed | 214 ms |
| `LoginPage` | LoginPage shows success toast on successful login | ✅ passed | 222 ms |
| `LoginPage` | LoginPage shows error.response.data.detail when message is absent | ✅ passed | 217 ms |
| `LoginPage` | LoginPage shows hardcoded fallback when no response data is available | ✅ passed | 258 ms |
| `LoginPage` | LoginPage redirects away from login page when already authenticated | ✅ passed | 5 ms |
| `MapPage` | MapPage renders the map container | ✅ passed | 70 ms |
| `MapPage` | MapPage shows loading state while fetching | ✅ passed | 12 ms |
| `MapPage` | MapPage renders markers after successful fetch | ✅ passed | 27 ms |
| `MapPage` | MapPage shows error alert when API fails | ✅ passed | 157 ms |
| `MapPage` | MapPage retry button refetches after error | ✅ passed | 127 ms |
| `MapPage` | MapPage shows no markers when API returns an empty FeatureCollection | ✅ passed | 9 ms |
| `MapPage` | MapPage search status indicator shows story count when filters are active and results exist | ✅ passed | 23 ms |
| `MapPage` | MapPage search status indicator shows singular 'story' when exactly one result exists | ✅ passed | 20 ms |
| `MapPage` | MapPage search status indicator shows empty message when filters are active but no results exist | ✅ passed | 18 ms |
| `MapPage` | MapPage search status indicator shows cap notice when totalCount exceeds 100 with q filter | ✅ passed | 51 ms |
| `MapPage` | MapPage search status indicator does not show indicator while loading | ✅ passed | 10 ms |
| `MapPage` | MapPage search status indicator does not show indicator when no filters are active | ✅ passed | 11 ms |
| `NotFoundPage` | NotFoundPage renders the 404 heading | ✅ passed | 212 ms |
| `NotFoundPage` | NotFoundPage renders a friendly message | ✅ passed | 56 ms |
| `NotFoundPage` | NotFoundPage renders a description paragraph | ✅ passed | 13 ms |
| `NotFoundPage` | NotFoundPage renders a link back to home | ✅ passed | 27 ms |
| `NotFoundPage` | NotFoundPage navigates to home when the link is clicked | ✅ passed | 50 ms |
| `ProfileCompletionPage` | ProfileCompletionPage renders all form fields | ✅ passed | 376 ms |
| `ProfileCompletionPage` | ProfileCompletionPage renders all privacy toggles | ✅ passed | 44 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows the page title and description | ✅ passed | 28 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows errors when required fields are empty on submit | ✅ passed | 104 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows error when name is empty | ✅ passed | 249 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows error when surname is empty | ✅ passed | 208 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows error when location exceeds 255 characters | ✅ passed | 2.07 s |
| `ProfileCompletionPage` | ProfileCompletionPage accepts a valid birth date | ✅ passed | 246 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows error when a non-image file is uploaded | ✅ passed | 34 ms |
| `ProfileCompletionPage` | ProfileCompletionPage accepts a valid image file upload | ✅ passed | 47 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows photo preview after valid image upload | ✅ passed | 52 ms |
| `ProfileCompletionPage` | ProfileCompletionPage remove photo button is not shown before a photo is selected | ✅ passed | 64 ms |
| `ProfileCompletionPage` | ProfileCompletionPage remove photo button appears after a photo is selected | ✅ passed | 74 ms |
| `ProfileCompletionPage` | ProfileCompletionPage clicking remove photo clears the preview, filename, and remove button | ✅ passed | 120 ms |
| `ProfileCompletionPage` | ProfileCompletionPage submits without a photo after removing the selected file | ✅ passed | 318 ms |
| `ProfileCompletionPage` | ProfileCompletionPage calls updateCurrentUser with required fields only | ✅ passed | 204 ms |
| `ProfileCompletionPage` | ProfileCompletionPage navigates to home after successful submission with no 'from' state | ✅ passed | 249 ms |
| `ProfileCompletionPage` | ProfileCompletionPage navigates to original destination after successful submission when 'from' state exists | ✅ passed | 193 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows success toast on profile completion | ✅ passed | 202 ms |
| `ProfileCompletionPage` | ProfileCompletionPage includes optional fields when provided | ✅ passed | 425 ms |
| `ProfileCompletionPage` | ProfileCompletionPage includes profile photo in payload when a valid image is uploaded | ✅ passed | 183 ms |
| `ProfileCompletionPage` | ProfileCompletionPage sends is_name_public in profile payload | ✅ passed | 248 ms |
| `ProfileCompletionPage` | ProfileCompletionPage sends is_username_public in userFields payload | ✅ passed | 221 ms |
| `ProfileCompletionPage` | ProfileCompletionPage sends is_location_public in profile payload when toggled off | ✅ passed | 267 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows generic API error on failure | ✅ passed | 159 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows backend field errors for profile fields | ✅ passed | 177 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows loading state and disables button during submission | ✅ passed | 163 ms |
| `ProfileCompletionPage` | ProfileCompletionPage clears name error when user starts typing | ✅ passed | 81 ms |
| `ProfileCompletionPage` | ProfileCompletionPage clears surname error when user starts typing | ✅ passed | 78 ms |
| `ProfileCompletionPage` | ProfileCompletionPage skip link points to home when no 'from' state | ✅ passed | 23 ms |
| `ProfileCompletionPage` | ProfileCompletionPage skip link points to original destination when 'from' state exists | ✅ passed | 18 ms |
| `ProfilePage` | ProfilePage shows loading skeleton while fetching | ✅ passed | 61 ms |
| `ProfilePage` | ProfilePage displays user info after successful fetch | ✅ passed | 90 ms |
| `ProfilePage` | ProfilePage shows story listing coming soon message | ✅ passed | 33 ms |
| `ProfilePage` | ProfilePage shows error state on API failure | ✅ passed | 164 ms |
| `ProfilePage` | ProfilePage retry button re-fetches data after error | ✅ passed | 95 ms |
| `ProfilePage` | ProfilePage displays story count matching published_story_count | ✅ passed | 13 ms |
| `ProfilePage` | ProfilePage displays singular 'story' when published_story_count is 1 | ✅ passed | 14 ms |
| `ProfilePage` | ProfilePage hides bio when not present | ✅ passed | 18 ms |
| `ProfilePage` | ProfilePage hides total_points when zero | ✅ passed | 21 ms |
| `RegisterPage` | RegisterPage renders registration form with all required fields | ✅ passed | 341 ms |
| `RegisterPage` | RegisterPage shows error when username is empty | ✅ passed | 718 ms |
| `RegisterPage` | RegisterPage shows error when email is empty | ✅ passed | 456 ms |
| `RegisterPage` | RegisterPage shows error for invalid email format | ✅ passed | 425 ms |
| `RegisterPage` | RegisterPage shows error when password is empty | ✅ passed | 410 ms |
| `RegisterPage` | RegisterPage shows error when password is too short | ✅ passed | 400 ms |
| `RegisterPage` | RegisterPage shows error when password lacks uppercase letter | ✅ passed | 511 ms |
| `RegisterPage` | RegisterPage shows error when password lacks lowercase letter | ✅ passed | 622 ms |
| `RegisterPage` | RegisterPage shows error when password lacks a number | ✅ passed | 560 ms |
| `RegisterPage` | RegisterPage shows error when confirm password is empty | ✅ passed | 478 ms |
| `RegisterPage` | RegisterPage shows error when passwords do not match | ✅ passed | 491 ms |
| `RegisterPage` | RegisterPage calls register with correct arguments on valid submission | ✅ passed | 469 ms |
| `RegisterPage` | RegisterPage calls login with email and password after successful registration | ✅ passed | 527 ms |
| `RegisterPage` | RegisterPage navigates to /complete-profile after successful registration and auto-login | ✅ passed | 422 ms |
| `RegisterPage` | RegisterPage passes the original destination in state when navigating to /complete-profile | ✅ passed | 423 ms |
| `RegisterPage` | RegisterPage preserves URL search params in state when navigating to /complete-profile | ✅ passed | 450 ms |
| `RegisterPage` | RegisterPage shows welcome toast on successful registration and auto-login | ✅ passed | 404 ms |
| `RegisterPage` | RegisterPage navigates to /login with from state when auto-login fails | ✅ passed | 481 ms |
| `RegisterPage` | RegisterPage shows a sign-in guidance toast when auto-login fails | ✅ passed | 375 ms |
| `RegisterPage` | RegisterPage shows loading state and disables button during submission | ✅ passed | 393 ms |
| `RegisterPage` | RegisterPage shows generic API error on failure | ✅ passed | 402 ms |
| `RegisterPage` | RegisterPage shows API error with role='alert' for accessibility | ✅ passed | 325 ms |
| `RegisterPage` | RegisterPage displays backend field error for duplicate email | ✅ passed | 359 ms |
| `RegisterPage` | RegisterPage displays backend field error for duplicate username | ✅ passed | 365 ms |
| `RegisterPage` | RegisterPage clears field error when user starts typing in that field | ✅ passed | 78 ms |
| `RegisterPage` | RegisterPage toggles password visibility | ✅ passed | 48 ms |
| `RegisterPage` | RegisterPage toggles confirm password visibility | ✅ passed | 58 ms |
| `RegisterPage` | RegisterPage has a link to the login page | ✅ passed | 28 ms |
| `StoryDetailPage` | StoryDetailPage shows loading skeleton while fetching | ✅ passed | 63 ms |
| `StoryDetailPage` | StoryDetailPage renders story title after successful fetch | ✅ passed | 229 ms |
| `StoryDetailPage` | StoryDetailPage renders location name | ✅ passed | 22 ms |
| `StoryDetailPage` | StoryDetailPage renders formatted time period | ✅ passed | 25 ms |
| `StoryDetailPage` | StoryDetailPage renders submitted date with 'Date added' label | ✅ passed | 19 ms |
| `StoryDetailPage` | StoryDetailPage renders each narrative paragraph separately | ✅ passed | 16 ms |
| `StoryDetailPage` | StoryDetailPage shows not-found state on 404 response | ✅ passed | 11 ms |
| `StoryDetailPage` | StoryDetailPage shows error state on non-404 API failure | ✅ passed | 35 ms |
| `StoryDetailPage` | StoryDetailPage shows API error detail message when provided | ✅ passed | 17 ms |
| `StoryDetailPage` | StoryDetailPage retry button re-fetches the story after error | ✅ passed | 122 ms |
| `StoryDetailPage` | StoryDetailPage stories link is present in loaded state | ✅ passed | 83 ms |
| `StoryDetailPage` | StoryDetailPage stories link is present in not-found state | ✅ passed | 33 ms |
| `StoryDetailPage` | StoryDetailPage stories link is present in error state | ✅ passed | 32 ms |
| `StoryDetailPage` | StoryDetailPage renders contributor name as a link to their profile | ✅ passed | 41 ms |
| `StoryDetailPage` | StoryDetailPage omits contributor name when absent | ✅ passed | 37 ms |
| `StoryDetailPage` | StoryDetailPage renders images from media_items when present | ✅ passed | 45 ms |
| `StoryDetailPage` | StoryDetailPage does not render image section when media_items are absent | ✅ passed | 42 ms |
| `StoryDetailPage` | StoryDetailPage only renders image media_type items, not audio or video | ✅ passed | 51 ms |
| `StoryDetailPage` | StoryDetailPage renders map when coordinates are present | ✅ passed | 23 ms |
| `StoryDetailPage` | StoryDetailPage does not render map when coordinates are absent | ✅ passed | 42 ms |
| `StoryDetailPage` | StoryDetailPage omits location when location_name is absent | ✅ passed | 30 ms |
| `StoryDetailPage` | StoryDetailPage omits date when submitted_at is absent | ✅ passed | 31 ms |
| `StoryDetailPage` | StoryDetailPage calls getStoryById with the correct id from the URL | ✅ passed | 15 ms |
| `StoryDetailPage` | StoryDetailPage renders decade time period correctly | ✅ passed | 22 ms |
| `StoryDetailPage` | StoryDetailPage renders LikeButton with story like data | ✅ passed | 18 ms |
| `StoryDetailPage` | StoryDetailPage renders comment count from CommentSection next to like button | ✅ passed | 29 ms |
| `StoryDetailPage` | StoryDetailPage renders CommentSection with story id | ✅ passed | 17 ms |
| `StoryDetailPage` | StoryDetailPage renders year range time period correctly | ✅ passed | 16 ms |
| `StoryDetailPage` | StoryDetailPage back button navigates to map when navigated from map view | ✅ passed | 49 ms |
| `StoryDetailPage` | StoryDetailPage back button navigates to feed when no from state | ✅ passed | 66 ms |
| `StoryDetailPage` | StoryDetailPage delete story does not show delete button when user is not authenticated | ✅ passed | 42 ms |
| `StoryDetailPage` | StoryDetailPage delete story does not show delete button when user is not the owner or admin | ✅ passed | 38 ms |
| `StoryDetailPage` | StoryDetailPage delete story shows delete button when user is the story owner | ✅ passed | 46 ms |
| `StoryDetailPage` | StoryDetailPage delete story shows delete button when user is admin | ✅ passed | 38 ms |
| `StoryDetailPage` | StoryDetailPage delete story does not delete when confirmation is cancelled | ✅ passed | 132 ms |
| `StoryDetailPage` | StoryDetailPage delete story deletes story and navigates to feed on success | ✅ passed | 138 ms |
| `StoryDetailPage` | StoryDetailPage delete story shows error toast on delete failure | ✅ passed | 156 ms |
| `SubmitStoryPage` | SubmitStoryPage renders all form fields | ✅ passed | 276 ms |
| `SubmitStoryPage` | SubmitStoryPage shows validation errors when submitting empty form | ✅ passed | 113 ms |
| `SubmitStoryPage` | SubmitStoryPage shows year input for exact_year time type | ✅ passed | 19 ms |
| `SubmitStoryPage` | SubmitStoryPage shows year range inputs when year_range is selected | ✅ passed | 61 ms |
| `SubmitStoryPage` | SubmitStoryPage validates year range - start must be before end | ✅ passed | 601 ms |
| `SubmitStoryPage` | SubmitStoryPage validates year range - both years required | ✅ passed | 85 ms |
| `SubmitStoryPage` | SubmitStoryPage rejects image files that are not JPG/PNG | ✅ passed | 20 ms |
| `SubmitStoryPage` | SubmitStoryPage rejects images larger than 2MB | ✅ passed | 20 ms |
| `SubmitStoryPage` | SubmitStoryPage shows image preview for valid image | ✅ passed | 45 ms |
| `SubmitStoryPage` | SubmitStoryPage submits form successfully and navigates | ✅ passed | 389 ms |
| `SubmitStoryPage` | SubmitStoryPage shows API error message on submission failure | ✅ passed | 409 ms |
| `SubmitStoryPage` | SubmitStoryPage renders tag checkboxes | ✅ passed | 20 ms |
| `SubmitStoryPage` | SubmitStoryPage uploads image after story creation when image is selected | ✅ passed | 373 ms |
| `SubmitStoryPage` | SubmitStoryPage navigates and shows error toast when image upload fails after story creation | ✅ passed | 359 ms |
| `SubmitStoryPage` | SubmitStoryPage does not call uploadStoryImage when no image is selected | ✅ passed | 324 ms |
| `SubmitStoryPage` | SubmitStoryPage limits tag selection to 3 | ✅ passed | 115 ms |
| `api` | api service attaches Authorization header when access token exists | ✅ passed | 7 ms |
| `api` | api service does not attach Authorization header when no token exists | ✅ passed | 1 ms |
| `api` | api service clears tokens and navigates to /login on 401 when no refresh token | ✅ passed | 9 ms |
| `api` | api service does not crash when navigationRef.navigate is null on 401 | ✅ passed | 2 ms |
| `api` | api service refreshes token and retries original request on 401 | ✅ passed | 2 ms |
| `api` | api service clears tokens and redirects when refresh fails | ✅ passed | 3 ms |
| `api` | api service does not attempt refresh for auth endpoints | ✅ passed | 2 ms |
| `api` | api service does not retry infinitely if retried request also returns 401 | ✅ passed | 2 ms |
| `api` | api service only makes one refresh request for concurrent 401s | ✅ passed | 2 ms |
| `authService` | authService login calls API and stores tokens via tokenStore | ✅ passed | 6 ms |
| `authService` | authService login does not store tokens on failure | ✅ passed | 2 ms |
| `authService` | authService register calls register endpoint and returns data | ✅ passed | 0 ms |
| `authService` | authService logout calls API with refresh token and clears tokenStore | ✅ passed | 1 ms |
| `authService` | authService logout always resolves even if API call fails | ✅ passed | 1 ms |
| `authService` | authService logout clears tokenStore even when API fails | ✅ passed | 0 ms |
| `storyService` | storyService getStories returns paginated response from API | ✅ passed | 3 ms |
| `storyService` | storyService getStories calls GET /stories/feed/ with default params when no q is provided | ✅ passed | 1 ms |
| `storyService` | storyService getStories passes custom page param to feed API | ✅ passed | 0 ms |
| `storyService` | storyService getStories passes custom pageSize to feed API | ✅ passed | 0 ms |
| `storyService` | storyService getStories passes yearFrom and yearTo filter params to feed API | ✅ passed | 0 ms |
| `storyService` | storyService getStories passes location filter param to feed API | ✅ passed | 0 ms |
| `storyService` | storyService getStories calls GET /stories/search/ with q param when q is provided | ✅ passed | 1 ms |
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
| `tokenStore` | tokenStore stores and retrieves access token | ✅ passed | 2 ms |
| `tokenStore` | tokenStore stores and retrieves refresh token | ✅ passed | 0 ms |
| `tokenStore` | tokenStore clear() resets both tokens to null | ✅ passed | 0 ms |
| `tokenStore` | tokenStore clear() dispatches auth:logout event on window | ✅ passed | 1 ms |
| `tokenStore` | tokenStore setAccessToken persists to localStorage | ✅ passed | 0 ms |
| `tokenStore` | tokenStore setRefreshToken persists to localStorage | ✅ passed | 0 ms |
| `tokenStore` | tokenStore clear() removes tokens and user from localStorage | ✅ passed | 0 ms |
| `tokenStore` | tokenStore reads tokens from localStorage on module load | ✅ passed | 0 ms |
| `MapPicker` | MapPicker renders the map container | ✅ passed | 31 ms |
| `MapPicker` | MapPicker does not show marker when value is null | ✅ passed | 5 ms |
| `MapPicker` | MapPicker shows marker when value is provided | ✅ passed | 5 ms |
| `MapPicker` | MapPicker displays coordinates when value is provided | ✅ passed | 9 ms |
| `MapPicker` | MapPicker shows instruction text when no location selected | ✅ passed | 5 ms |
| `MapPicker` | MapPicker calls onChange when map is clicked | ✅ passed | 5 ms |
| `AppLayout` | AppLayout renders navbar with public links | ✅ passed | 85 ms |
| `AppLayout` | AppLayout shows Login and Register buttons when unauthenticated | ✅ passed | 15 ms |
| `AppLayout` | AppLayout shows Submit Story link for unauthenticated users | ✅ passed | 8 ms |
| `AppLayout` | AppLayout shows username linking to profile, Logout, and Submit Story when authenticated | ✅ passed | 291 ms |
| `AppLayout` | AppLayout highlights active route | ✅ passed | 17 ms |
| `AppLayout` | AppLayout calls logout and navigates to / on logout click | ✅ passed | 76 ms |
| `AppLayout` | AppLayout renders page content via Outlet | ✅ passed | 9 ms |
| `AppLayout` | AppLayout Map link carries current search params when on the Feed page | ✅ passed | 71 ms |
| `AppLayout` | AppLayout Feed link carries current search params when on the Map page | ✅ passed | 47 ms |
| `AppLayout` | AppLayout Map and Feed links use bare paths when on a non-filter page | ✅ passed | 51 ms |
| `AppLayout` | AppLayout Map and Feed links use bare paths when there are no active filters | ✅ passed | 40 ms |
| `AppLayout` | AppLayout Map link is still highlighted when filters are active on /map | ✅ passed | 13 ms |
| `AppLayout` | AppLayout Feed link is still highlighted when filters are active on / | ✅ passed | 9 ms |
| `AppLayout` | AppLayout renders mobile hamburger button | ✅ passed | 10 ms |
| `AppLayout` | AppLayout mobile drawer Login button navigates to /login | ✅ passed | 198 ms |
| `AppLayout` | AppLayout mobile drawer Register button navigates to /register | ✅ passed | 165 ms |
| `CommentSection` | CommentSection loading and error states shows loading indicator while fetching | ✅ passed | 52 ms |
| `CommentSection` | CommentSection loading and error states shows error message when fetch fails | ✅ passed | 181 ms |
| `CommentSection` | CommentSection comment list rendering shows empty state when no comments | ✅ passed | 13 ms |
| `CommentSection` | CommentSection comment list rendering renders a list of comments with author and text | ✅ passed | 42 ms |
| `CommentSection` | CommentSection comment list rendering displays comments in reverse chronological order (most recent first) | ✅ passed | 55 ms |
| `CommentSection` | CommentSection comment list rendering shows the comment count in the heading | ✅ passed | 58 ms |
| `CommentSection` | CommentSection comment list rendering renders 'Anonymous' for comments without an author username | ✅ passed | 11 ms |
| `CommentSection` | CommentSection unauthenticated user shows a login prompt instead of the comment form | ✅ passed | 27 ms |
| `CommentSection` | CommentSection unauthenticated user login prompt links to /login | ✅ passed | 21 ms |
| `CommentSection` | CommentSection authenticated user shows the comment input form | ✅ passed | 53 ms |
| `CommentSection` | CommentSection authenticated user submits a new comment and shows it at the top | ✅ passed | 197 ms |
| `CommentSection` | CommentSection authenticated user disables submit button and shows loading state during submission | ✅ passed | 120 ms |
| `CommentSection` | CommentSection authenticated user clears the input after successful submission | ✅ passed | 136 ms |
| `CommentSection` | CommentSection authenticated user shows an error message when comment submission fails | ✅ passed | 102 ms |
| `CommentSection` | CommentSection authenticated user disables submit when text is empty | ✅ passed | 21 ms |
| `CommentSection` | CommentSection authenticated user shows delete button only on own comments | ✅ passed | 28 ms |
| `CommentSection` | CommentSection authenticated user clicking delete shows inline confirmation with Delete and Cancel buttons | ✅ passed | 86 ms |
| `CommentSection` | CommentSection authenticated user hides the trash icon while inline confirmation is open | ✅ passed | 67 ms |
| `CommentSection` | CommentSection authenticated user deletes own comment after inline confirmation | ✅ passed | 92 ms |
| `CommentSection` | CommentSection authenticated user cancelling inline confirmation keeps the comment and restores the trash icon | ✅ passed | 112 ms |
| `CommentSection` | CommentSection authenticated user shows an error message when delete fails | ✅ passed | 107 ms |
| `CommentSection` | CommentSection onUserCommentedChange callback calls onUserCommentedChange(false) when the current user has no comments | ✅ passed | 11 ms |
| `CommentSection` | CommentSection onUserCommentedChange callback calls onUserCommentedChange(true) when the current user has a comment | ✅ passed | 59 ms |
| `CommentSection` | CommentSection onUserCommentedChange callback calls onUserCommentedChange(false) when user is unauthenticated | ✅ passed | 7 ms |
| `CommentSection` | CommentSection onUserCommentedChange callback calls onUserCommentedChange(true) after the user posts a new comment | ✅ passed | 103 ms |
| `LikeButton` | LikeButton unauthenticated user displays the like count | ✅ passed | 49 ms |
| `LikeButton` | LikeButton unauthenticated user shows a login prompt instead of a toggle button | ✅ passed | 162 ms |
| `LikeButton` | LikeButton unauthenticated user login prompt links to /login | ✅ passed | 32 ms |
| `LikeButton` | LikeButton authenticated user renders a like button with the current count | ✅ passed | 61 ms |
| `LikeButton` | LikeButton authenticated user shows 'Unlike story' label when already liked | ✅ passed | 15 ms |
| `LikeButton` | LikeButton authenticated user optimistically increments count and calls likeStory on click | ✅ passed | 66 ms |
| `LikeButton` | LikeButton authenticated user optimistically decrements count and calls unlikeStory when unliking | ✅ passed | 37 ms |
| `LikeButton` | LikeButton authenticated user reverts like on API error | ✅ passed | 67 ms |
| `LikeButton` | LikeButton authenticated user reverts unlike on API error | ✅ passed | 47 ms |
| `MapView` | MapView renders the map container | ✅ passed | 34 ms |
| `MapView` | MapView renders a marker for each feature in the FeatureCollection | ✅ passed | 23 ms |
| `MapView` | MapView passes the FeatureCollection as-is to the GeoJSON layer | ✅ passed | 8 ms |
| `MapView` | MapView does not render a GeoJSON layer when the FeatureCollection is empty | ✅ passed | 3 ms |
| `MapView` | MapView handles a missing featureCollection prop without crashing | ✅ passed | 2 ms |
| `MapView` | MapView shows loading overlay when loading is true | ✅ passed | 143 ms |
| `MapView` | MapView hides loading overlay when loading is false | ✅ passed | 4 ms |
| `MapView` | MapView exposes the feature title in the marker element | ✅ passed | 6 ms |
| `MapView` | onEachFeature binds a popup whose HTML contains title, location, time period, and a Read more link | ✅ passed | 1 ms |
| `MapView` | onEachFeature omits the location line when location_name is missing | ✅ passed | 0 ms |
| `MapView` | StoryLinkInterceptor intercepts clicks on /stories/ anchors inside the map and navigates via react-router | ✅ passed | 84 ms |
| `StoryPopup` | StoryPopup renders title, location, and time period | ✅ passed | 31 ms |
| `StoryPopup` | StoryPopup handles missing location_name | ✅ passed | 5 ms |
| `StoryPopup` | StoryPopup 'Read more' links to the correct story URL | ✅ passed | 5 ms |
| `ActiveFilters` | ActiveFilters renders nothing when no filters are active | ✅ passed | 38 ms |
| `ActiveFilters` | ActiveFilters shows a chip for the search query | ✅ passed | 42 ms |
| `ActiveFilters` | ActiveFilters shows a combined year range chip when both yearFrom and yearTo are set | ✅ passed | 8 ms |
| `ActiveFilters` | ActiveFilters shows 'From N' chip when only yearFrom is set | ✅ passed | 11 ms |
| `ActiveFilters` | ActiveFilters shows 'To N' chip when only yearTo is set | ✅ passed | 6 ms |
| `ActiveFilters` | ActiveFilters shows a location chip | ✅ passed | 5 ms |
| `ActiveFilters` | ActiveFilters shows multiple chips simultaneously | ✅ passed | 14 ms |
| `ActiveFilters` | ActiveFilters shows a Clear all button when any filter is active | ✅ passed | 168 ms |
| `ActiveFilters` | ActiveFilters calls onRemove('q') when search chip X is clicked | ✅ passed | 61 ms |
| `ActiveFilters` | ActiveFilters calls onRemove('year_range') when combined year chip X is clicked | ✅ passed | 46 ms |
| `ActiveFilters` | ActiveFilters calls onRemove('year_from') when From chip X is clicked | ✅ passed | 49 ms |
| `ActiveFilters` | ActiveFilters calls onRemove('location') when location chip X is clicked | ✅ passed | 45 ms |
| `ActiveFilters` | ActiveFilters calls onClearAll when Clear all button is clicked | ✅ passed | 29 ms |
| `FilterPanel` | FilterPanel renders a Filters toggle button | ✅ passed | 206 ms |
| `FilterPanel` | FilterPanel shows active filter count badge when activeCount > 0 | ✅ passed | 25 ms |
| `FilterPanel` | FilterPanel panel is initially hidden | ✅ passed | 6 ms |
| `FilterPanel` | FilterPanel opens the panel when toggle button is clicked | ✅ passed | 90 ms |
| `FilterPanel` | FilterPanel closes the panel after clicking Apply | ✅ passed | 122 ms |
| `FilterPanel` | FilterPanel calls onApply with entered values when Apply is clicked | ✅ passed | 360 ms |
| `FilterPanel` | FilterPanel shows validation error when yearFrom > yearTo | ✅ passed | 235 ms |
| `FilterPanel` | FilterPanel resets form and calls onApply with empty values when Reset filters is clicked | ✅ passed | 50 ms |
| `FilterPanel` | FilterPanel initialises form fields from props on mount | ✅ passed | 32 ms |
| `FilterPanel` | FilterPanel year fields are empty on first open (placeholder visible) | ✅ passed | 24 ms |
| `FilterPanel` | FilterPanel both inputs have min=1000 and max=2030 | ✅ passed | 27 ms |
| `FilterPanel` | FilterPanel ArrowUp on empty From year sets it to 1980 | ✅ passed | 55 ms |
| `FilterPanel` | FilterPanel ArrowUp on empty To year sets it to 2026 | ✅ passed | 68 ms |
| `FilterPanel` | FilterPanel shows validation error when year is below 1000 | ✅ passed | 121 ms |
| `FilterPanel` | FilterPanel clamps typed year above 2030 to 2030 on From year field | ✅ passed | 70 ms |
| `FilterPanel` | FilterPanel clamps typed year above 2030 to 2030 on To year field | ✅ passed | 64 ms |
| `FilterPanel` | FilterPanel does not clamp years within valid range | ✅ passed | 68 ms |
| `SearchBar` | SearchBar renders a search input | ✅ passed | 205 ms |
| `SearchBar` | SearchBar shows the defaultValue in the input | ✅ passed | 31 ms |
| `SearchBar` | SearchBar shows a clear button only when input has a value | ✅ passed | 102 ms |
| `SearchBar` | SearchBar calls onSearch with empty string when clear button is clicked | ✅ passed | 45 ms |
| `SearchBar` | SearchBar syncs input value when defaultValue prop changes | ✅ passed | 49 ms |
| `SearchBar` | SearchBar debounce behaviour (fake timers) does not call onSearch immediately after input changes | ✅ passed | 19 ms |
| `SearchBar` | SearchBar debounce behaviour (fake timers) calls onSearch after the 300 ms debounce window | ✅ passed | 16 ms |
| `SearchBar` | SearchBar debounce behaviour (fake timers) does not call onSearch on initial mount | ✅ passed | 5 ms |
| `SearchBar` | SearchBar debounce behaviour (fake timers) calls onSearch with the latest value after the user pauses typing | ✅ passed | 15 ms |
| `SearchFilter` | SearchFilter renders search bar and filters button | ✅ passed | 265 ms |
| `SearchFilter` | SearchFilter does not show active filters section when no filters are set | ✅ passed | 13 ms |
| `SearchFilter` | SearchFilter pre-populates search input from URL param q | ✅ passed | 33 ms |
| `SearchFilter` | SearchFilter pre-shows active filter chips from URL params | ✅ passed | 16 ms |
| `SearchFilter` | SearchFilter pre-shows search chip from URL param q | ✅ passed | 12 ms |
| `SearchFilter` | SearchFilter removing a chip removes it from the active filters | ✅ passed | 107 ms |
| `SearchFilter` | SearchFilter Clear all removes all active filters | ✅ passed | 70 ms |
| `SearchFilter` | SearchFilter shows year range chip after applying year filters via panel | ✅ passed | 246 ms |
| `SearchFilter` | SearchFilter shows location chip after applying location filter via panel | ✅ passed | 196 ms |
| `SearchFilter` | SearchFilter shows filter count badge on the Filters button when filters are active | ✅ passed | 28 ms |
| `SearchFilter` | SearchFilter removing the year range chip removes it and clears search input value updates | ✅ passed | 48 ms |
| `StoryCard` | truncateAtWord returns the original text when within the limit | ✅ passed | 2 ms |
| `StoryCard` | truncateAtWord truncates at a word boundary and appends ellipsis | ✅ passed | 0 ms |
| `StoryCard` | truncateAtWord does not cut mid-word when a space exists before the limit | ✅ passed | 0 ms |
| `StoryCard` | truncateAtWord hard-cuts a single long word with no spaces | ✅ passed | 0 ms |
| `StoryCard` | formatTimePeriod formats exact_year | ✅ passed | 0 ms |
| `StoryCard` | formatTimePeriod formats approximate_year with c. prefix | ✅ passed | 0 ms |
| `StoryCard` | formatTimePeriod formats decade | ✅ passed | 0 ms |
| `StoryCard` | formatTimePeriod formats year_range | ✅ passed | 3 ms |
| `StoryCard` | formatTimePeriod returns empty string for unknown time_type | ✅ passed | 0 ms |
| `StoryCard` | StoryCard renders the story title | ✅ passed | 106 ms |
| `StoryCard` | StoryCard renders the location name | ✅ passed | 11 ms |
| `StoryCard` | StoryCard renders the formatted time period | ✅ passed | 11 ms |
| `StoryCard` | StoryCard renders preview_text with a trailing ellipsis | ✅ passed | 14 ms |
| `StoryCard` | StoryCard renders nothing for preview when preview_text is absent | ✅ passed | 12 ms |
| `StoryCard` | StoryCard renders the contributor name | ✅ passed | 16 ms |
| `StoryCard` | StoryCard does not render contributor name when absent | ✅ passed | 7 ms |
| `StoryCard` | StoryCard card link points to /stories/:id | ✅ passed | 170 ms |
| `StoryCard` | StoryCard renders year_range time period | ✅ passed | 17 ms |
| `StoryCard` | StoryCard renders approximate_year time period | ✅ passed | 12 ms |
| `StoryCard` | StoryCard renders decade time period | ✅ passed | 8 ms |
| `StoryCard` | StoryCard renders heart as not liked by default | ✅ passed | 10 ms |
| `StoryCard` | StoryCard renders heart as liked when user_has_liked is true | ✅ passed | 7 ms |
| `StoryDetailMap` | StoryDetailMap renders the map container | ✅ passed | 38 ms |
| `StoryDetailMap` | StoryDetailMap centers the map on the provided coordinates | ✅ passed | 5 ms |
| `StoryDetailMap` | StoryDetailMap renders a marker at the provided coordinates | ✅ passed | 3 ms |
| `StoryDetailMap` | StoryDetailMap uses zoom level 14 | ✅ passed | 3 ms |
| `StructuredData` | StructuredData renders a <script type='application/ld+json'> tag | ✅ passed | 38 ms |
| `StructuredData` | StructuredData returns null when neither story nor user is provided | ✅ passed | 1 ms |
| `StructuredData` | StructuredData escapes </script> sequences in user-supplied content | ✅ passed | 6 ms |
| `StructuredData` | StructuredData story mapping includes author.name when contributor_name is present | ✅ passed | 5 ms |
| `StructuredData` | StructuredData story mapping omits author entirely when contributor_name is null (anonymous story) | ✅ passed | 4 ms |
| `StructuredData` | StructuredData story mapping does not emit image/audio/video keys when there are no media items | ✅ passed | 4 ms |
| `StructuredData` | StructuredData story mapping does not emit keywords when tags are absent or empty | ✅ passed | 9 ms |
| `StructuredData` | StructuredData story mapping emits keywords when tags are provided | ✅ passed | 4 ms |
| `StructuredData` | StructuredData story mapping splits mixed media items into image/audio/video arrays | ✅ passed | 7 ms |
| `StructuredData` | StructuredData story mapping temporal coverage derivation exact_year yields the year as a string | ✅ passed | 4 ms |
| `StructuredData` | StructuredData story mapping temporal coverage derivation approximate_year yields the year as a string | ✅ passed | 5 ms |
| `StructuredData` | StructuredData story mapping temporal coverage derivation decade yields start/end of the decade | ✅ passed | 6 ms |
| `StructuredData` | StructuredData story mapping temporal coverage derivation year_range yields start/end | ✅ passed | 2 ms |
| `StructuredData` | StructuredData story mapping temporal coverage derivation prefers temporal_coverage_iso8601 from the API over derivation | ✅ passed | 2 ms |
| `StructuredData` | StructuredData user mapping emits Person with name and the canonical @id | ✅ passed | 2 ms |
| `StructuredData` | StructuredData user mapping omits name when username is null (privacy) | ✅ passed | 2 ms |
| `EmptyState` | EmptyState renders with default props | ✅ passed | 60 ms |
| `EmptyState` | EmptyState displays a custom title | ✅ passed | 6 ms |
| `EmptyState` | EmptyState displays a custom message | ✅ passed | 5 ms |
| `EmptyState` | EmptyState does not render CTA button when actionLabel/onAction are not provided | ✅ passed | 7 ms |
| `EmptyState` | EmptyState renders CTA button when actionLabel and onAction are provided | ✅ passed | 151 ms |
| `EmptyState` | EmptyState calls onAction when CTA button is clicked | ✅ passed | 59 ms |
| `EmptyState` | EmptyState accepts a custom icon component | ✅ passed | 4 ms |
| `EmptyState` | EmptyState does not render CTA if only actionLabel is given without onAction | ✅ passed | 3 ms |
| `ErrorState` | ErrorState renders with default props | ✅ passed | 199 ms |
| `ErrorState` | ErrorState displays a custom title | ✅ passed | 15 ms |
| `ErrorState` | ErrorState displays a custom message | ✅ passed | 5 ms |
| `ErrorState` | ErrorState does not render retry button when onRetry is not provided | ✅ passed | 5 ms |
| `ErrorState` | ErrorState renders retry button when onRetry is provided | ✅ passed | 27 ms |
| `ErrorState` | ErrorState calls onRetry when retry button is clicked | ✅ passed | 66 ms |
| `ErrorState` | ErrorState displays a custom retry label | ✅ passed | 14 ms |
| `ErrorState` | ErrorState has role=alert for accessibility | ✅ passed | 11 ms |
| `LoadingSkeleton` | Skeleton renders without crashing | ✅ passed | 33 ms |
| `LoadingSkeleton` | Skeleton has animate-pulse class | ✅ passed | 2 ms |
| `LoadingSkeleton` | Skeleton merges custom className | ✅ passed | 3 ms |
| `LoadingSkeleton` | SkeletonCard renders multiple skeleton blocks | ✅ passed | 5 ms |
| `LoadingSkeleton` | SkeletonPage renders without crashing | ✅ passed | 20 ms |
| `LoadingSpinner` | LoadingSpinner renders with default props | ✅ passed | 178 ms |
| `LoadingSpinner` | LoadingSpinner displays a custom message | ✅ passed | 9 ms |
| `LoadingSpinner` | LoadingSpinner renders screen-reader text when no message is provided | ✅ passed | 5 ms |
| `LoadingSpinner` | LoadingSpinner applies fullPage class when fullPage prop is true | ✅ passed | 5 ms |
| `LoadingSpinner` | LoadingSpinner does not apply fullPage class by default | ✅ passed | 4 ms |
| `LoadingSpinner` | LoadingSpinner merges custom className | ✅ passed | 3 ms |
| `Toaster` | Toaster renders nothing when there are no toasts | ✅ passed | 42 ms |
| `Toaster` | Toaster shows a success toast | ✅ passed | 253 ms |
| `Toaster` | Toaster shows an error toast | ✅ passed | 57 ms |
| `Toaster` | Toaster shows an info toast | ✅ passed | 60 ms |
| `Toaster` | Toaster dismisses a toast when the dismiss button is clicked | ✅ passed | 80 ms |
| `Toaster` | Toaster auto-dismisses after the specified duration | ✅ passed | 13 ms |
| `Toaster` | useToast throws when used outside ToastProvider | ✅ passed | 8 ms |

</details>

