# Frontend Generated Unit Test Reports

_Auto-generated: 2026-04-11 17:00 UTC — CI run_

**[📄 View full HTML report](https://htmlpreview.github.io/?https://raw.githubusercontent.com/wiki/bounswe/bounswe2026group4/Frontend-Generated-Unit-Test-Reports.html)**

---

**✅ All passed** &nbsp;·&nbsp; 293 passed &nbsp;·&nbsp; 0 failed &nbsp;·&nbsp; 0 skipped &nbsp;·&nbsp; 293 total &nbsp;·&nbsp; 35.60 s

<details>
<summary>Full test list</summary>

| Suite | Test | Status | Duration |
|-------|------|--------|----------|
| `useFilterState` | useFilterState returns default values when URL has no params | ✅ passed | 37 ms |
| `useFilterState` | useFilterState parses URL params correctly | ✅ passed | 16 ms |
| `useFilterState` | useFilterState setFilters updates URL params | ✅ passed | 17 ms |
| `useFilterState` | useFilterState setFilters resets page to 1 when non-page params change | ✅ passed | 7 ms |
| `useFilterState` | useFilterState setFilters does NOT reset page when only page changes | ✅ passed | 6 ms |
| `useFilterState` | useFilterState removeFilter removes a single param and resets page | ✅ passed | 5 ms |
| `useFilterState` | useFilterState clearAll removes all params | ✅ passed | 4 ms |
| `useFilterState` | useFilterState setFilters removes param when value is empty string | ✅ passed | 5 ms |
| `useFilterState` | useFilterState hasActiveFilters is true when any filter param is set | ✅ passed | 4 ms |
| `AuthContext` | AuthContext starts unauthenticated with no user | ✅ passed | 65 ms |
| `AuthContext` | AuthContext restores user from localStorage on mount | ✅ passed | 14 ms |
| `AuthContext` | AuthContext login updates user and authentication state | ✅ passed | 342 ms |
| `AuthContext` | AuthContext logout clears auth state and tokens | ✅ passed | 108 ms |
| `AuthContext` | AuthContext login stores user in localStorage | ✅ passed | 41 ms |
| `AuthContext` | AuthContext logout removes user from localStorage | ✅ passed | 70 ms |
| `AuthContext` | AuthContext login failure keeps isAuthenticated false and user null | ✅ passed | 29 ms |
| `AuthContext` | AuthContext clears user when auth:logout event is dispatched | ✅ passed | 43 ms |
| `ProtectedRoute` | ProtectedRoute renders children when authenticated | ✅ passed | 65 ms |
| `ProtectedRoute` | ProtectedRoute redirects to /login when unauthenticated | ✅ passed | 14 ms |
| `ProtectedRoute` | ProtectedRoute redirects to /login with from state preserving the original path | ✅ passed | 9 ms |
| `FeedPage` | FeedPage shows loading skeletons while fetching | ✅ passed | 128 ms |
| `FeedPage` | FeedPage renders story cards after successful fetch | ✅ passed | 105 ms |
| `FeedPage` | FeedPage shows empty state when results are empty | ✅ passed | 47 ms |
| `FeedPage` | FeedPage shows 'no results' empty state when filters are active and results are empty | ✅ passed | 56 ms |
| `FeedPage` | FeedPage shows error state when API throws | ✅ passed | 266 ms |
| `FeedPage` | FeedPage retry button calls service again after error | ✅ passed | 201 ms |
| `FeedPage` | FeedPage shows pagination controls when stories are present | ✅ passed | 99 ms |
| `FeedPage` | FeedPage previous button is disabled on page 1 | ✅ passed | 118 ms |
| `FeedPage` | FeedPage next button is disabled when next is null | ✅ passed | 103 ms |
| `FeedPage` | FeedPage next button is enabled when next is not null | ✅ passed | 90 ms |
| `FeedPage` | FeedPage clicking next button fetches page 2 | ✅ passed | 147 ms |
| `FeedPage` | FeedPage clicking previous button fetches previous page | ✅ passed | 235 ms |
| `FeedPage` | FeedPage displays current page and total pages | ✅ passed | 38 ms |
| `FeedPage` | FeedPage shows 'Most Recent' sort button | ✅ passed | 29 ms |
| `FeedPage` | FeedPage renders the page heading | ✅ passed | 24 ms |
| `FeedPage` | FeedPage each story card is a link to /stories/:id | ✅ passed | 52 ms |
| `FeedPage` | FeedPage renders the search bar | ✅ passed | 20 ms |
| `FeedPage` | FeedPage calls getStories with q param from URL | ✅ passed | 29 ms |
| `FeedPage` | FeedPage calls getStories with year filter params from URL | ✅ passed | 38 ms |
| `FeedPage` | FeedPage shows result count when filters are active and stories exist | ✅ passed | 56 ms |
| `LoginPage` | LoginPage renders login form correctly | ✅ passed | 464 ms |
| `LoginPage` | LoginPage shows validation error for empty email | ✅ passed | 139 ms |
| `LoginPage` | LoginPage shows validation error for empty password | ✅ passed | 343 ms |
| `LoginPage` | LoginPage does not submit when email format is invalid | ✅ passed | 275 ms |
| `LoginPage` | LoginPage submits form with valid credentials via auth context | ✅ passed | 350 ms |
| `LoginPage` | LoginPage shows loading state during submission | ✅ passed | 313 ms |
| `LoginPage` | LoginPage shows API error message on login failure | ✅ passed | 321 ms |
| `LoginPage` | LoginPage toggles password visibility | ✅ passed | 48 ms |
| `LoginPage` | LoginPage navigates to home on successful login | ✅ passed | 279 ms |
| `LoginPage` | LoginPage displays API error with role='alert' for accessibility | ✅ passed | 317 ms |
| `LoginPage` | LoginPage navigates to redirect path from location state after login | ✅ passed | 322 ms |
| `LoginPage` | LoginPage has link to registration page | ✅ passed | 44 ms |
| `LoginPage` | LoginPage shows contextual message when redirected from submit-story | ✅ passed | 16 ms |
| `LoginPage` | LoginPage navigates to /submit-story after login when redirected from submit-story | ✅ passed | 313 ms |
| `LoginPage` | LoginPage shows success toast on successful login | ✅ passed | 280 ms |
| `LoginPage` | LoginPage shows error.response.data.detail when message is absent | ✅ passed | 317 ms |
| `LoginPage` | LoginPage shows hardcoded fallback when no response data is available | ✅ passed | 288 ms |
| `LoginPage` | LoginPage redirects away from login page when already authenticated | ✅ passed | 10 ms |
| `MapPage` | MapPage renders the map container | ✅ passed | 132 ms |
| `MapPage` | MapPage shows loading state while fetching | ✅ passed | 27 ms |
| `MapPage` | MapPage renders markers after successful fetch | ✅ passed | 63 ms |
| `MapPage` | MapPage shows error alert when API fails | ✅ passed | 190 ms |
| `MapPage` | MapPage retry button refetches after error | ✅ passed | 183 ms |
| `MapPage` | MapPage shows no markers when API returns empty array | ✅ passed | 18 ms |
| `NotFoundPage` | NotFoundPage renders the 404 heading | ✅ passed | 228 ms |
| `NotFoundPage` | NotFoundPage renders a friendly message | ✅ passed | 33 ms |
| `NotFoundPage` | NotFoundPage renders a description paragraph | ✅ passed | 12 ms |
| `NotFoundPage` | NotFoundPage renders a link back to home | ✅ passed | 31 ms |
| `NotFoundPage` | NotFoundPage navigates to home when the link is clicked | ✅ passed | 60 ms |
| `RegisterPage` | RegisterPage renders registration form with all required fields | ✅ passed | 475 ms |
| `RegisterPage` | RegisterPage shows error when username is empty | ✅ passed | 734 ms |
| `RegisterPage` | RegisterPage shows error when email is empty | ✅ passed | 522 ms |
| `RegisterPage` | RegisterPage shows error for invalid email format | ✅ passed | 618 ms |
| `RegisterPage` | RegisterPage shows error when password is empty | ✅ passed | 516 ms |
| `RegisterPage` | RegisterPage shows error when password is too short | ✅ passed | 518 ms |
| `RegisterPage` | RegisterPage shows error when password lacks uppercase letter | ✅ passed | 569 ms |
| `RegisterPage` | RegisterPage shows error when password lacks lowercase letter | ✅ passed | 542 ms |
| `RegisterPage` | RegisterPage shows error when password lacks a number | ✅ passed | 578 ms |
| `RegisterPage` | RegisterPage shows error when confirm password is empty | ✅ passed | 478 ms |
| `RegisterPage` | RegisterPage shows error when passwords do not match | ✅ passed | 550 ms |
| `RegisterPage` | RegisterPage calls register with correct arguments on valid submission | ✅ passed | 582 ms |
| `RegisterPage` | RegisterPage navigates to /login on successful registration | ✅ passed | 621 ms |
| `RegisterPage` | RegisterPage shows success toast on successful registration | ✅ passed | 565 ms |
| `RegisterPage` | RegisterPage shows loading state and disables button during submission | ✅ passed | 595 ms |
| `RegisterPage` | RegisterPage shows generic API error on failure | ✅ passed | 558 ms |
| `RegisterPage` | RegisterPage shows API error with role='alert' for accessibility | ✅ passed | 542 ms |
| `RegisterPage` | RegisterPage displays backend field error for duplicate email | ✅ passed | 560 ms |
| `RegisterPage` | RegisterPage displays backend field error for duplicate username | ✅ passed | 580 ms |
| `RegisterPage` | RegisterPage clears field error when user starts typing in that field | ✅ passed | 110 ms |
| `RegisterPage` | RegisterPage toggles password visibility | ✅ passed | 67 ms |
| `RegisterPage` | RegisterPage toggles confirm password visibility | ✅ passed | 59 ms |
| `RegisterPage` | RegisterPage has a link to the login page | ✅ passed | 34 ms |
| `StoryDetailPage` | StoryDetailPage shows loading skeleton while fetching | ✅ passed | 119 ms |
| `StoryDetailPage` | StoryDetailPage renders story title after successful fetch | ✅ passed | 353 ms |
| `StoryDetailPage` | StoryDetailPage renders location name | ✅ passed | 46 ms |
| `StoryDetailPage` | StoryDetailPage renders formatted time period | ✅ passed | 35 ms |
| `StoryDetailPage` | StoryDetailPage renders submitted date with 'Date added' label | ✅ passed | 35 ms |
| `StoryDetailPage` | StoryDetailPage renders each narrative paragraph separately | ✅ passed | 35 ms |
| `StoryDetailPage` | StoryDetailPage shows not-found state on 404 response | ✅ passed | 25 ms |
| `StoryDetailPage` | StoryDetailPage shows error state on non-404 API failure | ✅ passed | 48 ms |
| `StoryDetailPage` | StoryDetailPage shows API error detail message when provided | ✅ passed | 20 ms |
| `StoryDetailPage` | StoryDetailPage retry button re-fetches the story after error | ✅ passed | 129 ms |
| `StoryDetailPage` | StoryDetailPage stories link is present in loaded state | ✅ passed | 52 ms |
| `StoryDetailPage` | StoryDetailPage stories link is present in not-found state | ✅ passed | 36 ms |
| `StoryDetailPage` | StoryDetailPage stories link is present in error state | ✅ passed | 35 ms |
| `StoryDetailPage` | StoryDetailPage renders contributor name as a link to their profile | ✅ passed | 60 ms |
| `StoryDetailPage` | StoryDetailPage omits contributor name when absent | ✅ passed | 40 ms |
| `StoryDetailPage` | StoryDetailPage renders images from media_items when present | ✅ passed | 42 ms |
| `StoryDetailPage` | StoryDetailPage does not render image section when media_items are absent | ✅ passed | 51 ms |
| `StoryDetailPage` | StoryDetailPage only renders image media_type items, not audio or video | ✅ passed | 29 ms |
| `StoryDetailPage` | StoryDetailPage renders map when coordinates are present | ✅ passed | 17 ms |
| `StoryDetailPage` | StoryDetailPage does not render map when coordinates are absent | ✅ passed | 26 ms |
| `StoryDetailPage` | StoryDetailPage omits location when location_name is absent | ✅ passed | 34 ms |
| `StoryDetailPage` | StoryDetailPage omits date when submitted_at is absent | ✅ passed | 42 ms |
| `StoryDetailPage` | StoryDetailPage calls getStoryById with the correct id from the URL | ✅ passed | 15 ms |
| `StoryDetailPage` | StoryDetailPage renders decade time period correctly | ✅ passed | 20 ms |
| `StoryDetailPage` | StoryDetailPage renders LikeButton with story like data | ✅ passed | 21 ms |
| `StoryDetailPage` | StoryDetailPage renders comment count from CommentSection next to like button | ✅ passed | 30 ms |
| `StoryDetailPage` | StoryDetailPage renders CommentSection with story id | ✅ passed | 22 ms |
| `StoryDetailPage` | StoryDetailPage renders year range time period correctly | ✅ passed | 23 ms |
| `StoryDetailPage` | StoryDetailPage back button navigates to map when navigated from map view | ✅ passed | 70 ms |
| `StoryDetailPage` | StoryDetailPage back button navigates to feed when no from state | ✅ passed | 63 ms |
| `StoryDetailPage` | StoryDetailPage delete story does not show delete button when user is not authenticated | ✅ passed | 38 ms |
| `StoryDetailPage` | StoryDetailPage delete story does not show delete button when user is not the owner or admin | ✅ passed | 42 ms |
| `StoryDetailPage` | StoryDetailPage delete story shows delete button when user is the story owner | ✅ passed | 60 ms |
| `StoryDetailPage` | StoryDetailPage delete story shows delete button when user is admin | ✅ passed | 53 ms |
| `StoryDetailPage` | StoryDetailPage delete story does not delete when confirmation is cancelled | ✅ passed | 223 ms |
| `StoryDetailPage` | StoryDetailPage delete story deletes story and navigates to feed on success | ✅ passed | 203 ms |
| `StoryDetailPage` | StoryDetailPage delete story shows error toast on delete failure | ✅ passed | 191 ms |
| `SubmitStoryPage` | SubmitStoryPage renders all form fields | ✅ passed | 431 ms |
| `SubmitStoryPage` | SubmitStoryPage shows validation errors when submitting empty form | ✅ passed | 125 ms |
| `SubmitStoryPage` | SubmitStoryPage shows year input for exact_year time type | ✅ passed | 20 ms |
| `SubmitStoryPage` | SubmitStoryPage shows year range inputs when year_range is selected | ✅ passed | 102 ms |
| `SubmitStoryPage` | SubmitStoryPage validates year range - start must be before end | ✅ passed | 758 ms |
| `SubmitStoryPage` | SubmitStoryPage validates year range - both years required | ✅ passed | 125 ms |
| `SubmitStoryPage` | SubmitStoryPage rejects image files that are not JPG/PNG | ✅ passed | 28 ms |
| `SubmitStoryPage` | SubmitStoryPage rejects images larger than 2MB | ✅ passed | 32 ms |
| `SubmitStoryPage` | SubmitStoryPage shows image preview for valid image | ✅ passed | 91 ms |
| `SubmitStoryPage` | SubmitStoryPage submits form successfully and navigates | ✅ passed | 556 ms |
| `SubmitStoryPage` | SubmitStoryPage shows API error message on submission failure | ✅ passed | 517 ms |
| `SubmitStoryPage` | SubmitStoryPage renders tag checkboxes | ✅ passed | 23 ms |
| `SubmitStoryPage` | SubmitStoryPage uploads image after story creation when image is selected | ✅ passed | 561 ms |
| `SubmitStoryPage` | SubmitStoryPage navigates and shows error toast when image upload fails after story creation | ✅ passed | 507 ms |
| `SubmitStoryPage` | SubmitStoryPage does not call uploadStoryImage when no image is selected | ✅ passed | 486 ms |
| `SubmitStoryPage` | SubmitStoryPage limits tag selection to 3 | ✅ passed | 207 ms |
| `authService` | authService login calls API and stores tokens via tokenStore | ✅ passed | 10 ms |
| `authService` | authService login does not store tokens on failure | ✅ passed | 3 ms |
| `authService` | authService register calls register endpoint and returns data | ✅ passed | 1 ms |
| `authService` | authService logout calls API with refresh token and clears tokenStore | ✅ passed | 1 ms |
| `authService` | authService logout always resolves even if API call fails | ✅ passed | 1 ms |
| `authService` | authService logout clears tokenStore even when API fails | ✅ passed | 0 ms |
| `storyService` | storyService getStories returns paginated response from API | ✅ passed | 4 ms |
| `storyService` | storyService getStories calls GET /stories/feed/ with default params when no q is provided | ✅ passed | 2 ms |
| `storyService` | storyService getStories passes custom page param to feed API | ✅ passed | 0 ms |
| `storyService` | storyService getStories passes custom pageSize to feed API | ✅ passed | 1 ms |
| `storyService` | storyService getStories passes yearFrom and yearTo filter params to feed API | ✅ passed | 2 ms |
| `storyService` | storyService getStories passes location filter param to feed API | ✅ passed | 2 ms |
| `storyService` | storyService getStories calls GET /stories/search/ with q param when q is provided | ✅ passed | 1 ms |
| `storyService` | storyService getStories trims whitespace from q before calling search API | ✅ passed | 1 ms |
| `storyService` | storyService getStories passes year and location filters to search API when q and filters are combined | ✅ passed | 2 ms |
| `storyService` | storyService getStories uses feed API when q is empty string | ✅ passed | 2 ms |
| `storyService` | storyService getStories throws on API error | ✅ passed | 3 ms |
| `storyService` | storyService getMapStories calls GET /stories/map/ with empty params by default | ✅ passed | 0 ms |
| `storyService` | storyService getMapStories returns the .results array from paginated response | ✅ passed | 0 ms |
| `storyService` | storyService getMapStories passes yearFrom, yearTo and location filter params to map API | ✅ passed | 0 ms |
| `storyService` | storyService getMapStories calls search API when q is provided and returns stories with coordinates | ✅ passed | 2 ms |
| `storyService` | storyService getMapStories passes year and location filters to search API when q and filters are combined | ✅ passed | 0 ms |
| `storyService` | storyService getMapStories throws on API error | ✅ passed | 0 ms |
| `storyService` | storyService deleteStory calls api.delete with correct URL | ✅ passed | 0 ms |
| `storyService` | storyService deleteStory throws on API error | ✅ passed | 0 ms |
| `CommentSection` | CommentSection loading and error states shows loading indicator while fetching | ✅ passed | 85 ms |
| `CommentSection` | CommentSection loading and error states shows error message when fetch fails | ✅ passed | 238 ms |
| `CommentSection` | CommentSection comment list rendering shows empty state when no comments | ✅ passed | 19 ms |
| `CommentSection` | CommentSection comment list rendering renders a list of comments with author and text | ✅ passed | 83 ms |
| `CommentSection` | CommentSection comment list rendering displays comments in reverse chronological order (most recent first) | ✅ passed | 55 ms |
| `CommentSection` | CommentSection comment list rendering shows the comment count in the heading | ✅ passed | 35 ms |
| `CommentSection` | CommentSection comment list rendering renders 'Anonymous' for comments without an author username | ✅ passed | 21 ms |
| `CommentSection` | CommentSection unauthenticated user shows a login prompt instead of the comment form | ✅ passed | 37 ms |
| `CommentSection` | CommentSection unauthenticated user login prompt links to /login | ✅ passed | 27 ms |
| `CommentSection` | CommentSection authenticated user shows the comment input form | ✅ passed | 74 ms |
| `CommentSection` | CommentSection authenticated user submits a new comment and shows it at the top | ✅ passed | 227 ms |
| `CommentSection` | CommentSection authenticated user disables submit button and shows loading state during submission | ✅ passed | 107 ms |
| `CommentSection` | CommentSection authenticated user clears the input after successful submission | ✅ passed | 107 ms |
| `CommentSection` | CommentSection authenticated user shows an error message when comment submission fails | ✅ passed | 124 ms |
| `CommentSection` | CommentSection authenticated user disables submit when text is empty | ✅ passed | 27 ms |
| `CommentSection` | CommentSection authenticated user shows delete button only on own comments | ✅ passed | 47 ms |
| `CommentSection` | CommentSection authenticated user clicking delete shows inline confirmation with Delete and Cancel buttons | ✅ passed | 92 ms |
| `CommentSection` | CommentSection authenticated user hides the trash icon while inline confirmation is open | ✅ passed | 104 ms |
| `CommentSection` | CommentSection authenticated user deletes own comment after inline confirmation | ✅ passed | 100 ms |
| `CommentSection` | CommentSection authenticated user cancelling inline confirmation keeps the comment and restores the trash icon | ✅ passed | 122 ms |
| `CommentSection` | CommentSection authenticated user shows an error message when delete fails | ✅ passed | 113 ms |
| `CommentSection` | CommentSection onUserCommentedChange callback calls onUserCommentedChange(false) when the current user has no comments | ✅ passed | 10 ms |
| `CommentSection` | CommentSection onUserCommentedChange callback calls onUserCommentedChange(true) when the current user has a comment | ✅ passed | 58 ms |
| `CommentSection` | CommentSection onUserCommentedChange callback calls onUserCommentedChange(false) when user is unauthenticated | ✅ passed | 8 ms |
| `CommentSection` | CommentSection onUserCommentedChange callback calls onUserCommentedChange(true) after the user posts a new comment | ✅ passed | 140 ms |
| `LikeButton` | LikeButton unauthenticated user displays the like count | ✅ passed | 84 ms |
| `LikeButton` | LikeButton unauthenticated user shows a login prompt instead of a toggle button | ✅ passed | 268 ms |
| `LikeButton` | LikeButton unauthenticated user login prompt links to /login | ✅ passed | 33 ms |
| `LikeButton` | LikeButton authenticated user renders a like button with the current count | ✅ passed | 47 ms |
| `LikeButton` | LikeButton authenticated user shows 'Unlike story' label when already liked | ✅ passed | 27 ms |
| `LikeButton` | LikeButton authenticated user optimistically increments count and calls likeStory on click | ✅ passed | 75 ms |
| `LikeButton` | LikeButton authenticated user optimistically decrements count and calls unlikeStory when unliking | ✅ passed | 44 ms |
| `LikeButton` | LikeButton authenticated user reverts like on API error | ✅ passed | 50 ms |
| `LikeButton` | LikeButton authenticated user reverts unlike on API error | ✅ passed | 51 ms |
| `AppLayout` | AppLayout renders navbar with public links | ✅ passed | 159 ms |
| `AppLayout` | AppLayout shows Login and Register buttons when unauthenticated | ✅ passed | 21 ms |
| `AppLayout` | AppLayout shows Submit Story link for unauthenticated users | ✅ passed | 16 ms |
| `AppLayout` | AppLayout shows username linking to profile, Logout, and Submit Story when authenticated | ✅ passed | 345 ms |
| `AppLayout` | AppLayout highlights active route | ✅ passed | 26 ms |
| `AppLayout` | AppLayout calls logout and navigates to / on logout click | ✅ passed | 103 ms |
| `AppLayout` | AppLayout renders page content via Outlet | ✅ passed | 17 ms |
| `AppLayout` | AppLayout renders mobile hamburger button | ✅ passed | 19 ms |
| `AppLayout` | AppLayout mobile drawer Login button navigates to /login | ✅ passed | 272 ms |
| `AppLayout` | AppLayout mobile drawer Register button navigates to /register | ✅ passed | 209 ms |
| `MapPicker` | MapPicker renders the map container | ✅ passed | 46 ms |
| `MapPicker` | MapPicker does not show marker when value is null | ✅ passed | 9 ms |
| `MapPicker` | MapPicker shows marker when value is provided | ✅ passed | 9 ms |
| `MapPicker` | MapPicker displays coordinates when value is provided | ✅ passed | 14 ms |
| `MapPicker` | MapPicker shows instruction text when no location selected | ✅ passed | 6 ms |
| `MapPicker` | MapPicker calls onChange when map is clicked | ✅ passed | 5 ms |
| `MapView` | MapView renders the map container | ✅ passed | 53 ms |
| `MapView` | MapView renders markers for each story | ✅ passed | 25 ms |
| `MapView` | MapView renders no markers when stories is empty | ✅ passed | 4 ms |
| `MapView` | MapView shows loading overlay when loading is true | ✅ passed | 175 ms |
| `MapView` | MapView hides loading overlay when loading is false | ✅ passed | 7 ms |
| `MapView` | MapView renders popup content with story title | ✅ passed | 9 ms |
| `MapView` | MapView renders popup with location name | ✅ passed | 6 ms |
| `MapView` | MapView renders popup with read more link | ✅ passed | 71 ms |
| `MapView` | MapView renders popup with time period | ✅ passed | 7 ms |
| `StoryPopup` | StoryPopup renders title, location, and time period | ✅ passed | 61 ms |
| `StoryPopup` | StoryPopup handles missing location_name | ✅ passed | 7 ms |
| `StoryPopup` | StoryPopup 'Read more' links to the correct story URL | ✅ passed | 6 ms |
| `StoryDetailMap` | StoryDetailMap renders the map container | ✅ passed | 54 ms |
| `StoryDetailMap` | StoryDetailMap centers the map on the provided coordinates | ✅ passed | 6 ms |
| `StoryDetailMap` | StoryDetailMap renders a marker at the provided coordinates | ✅ passed | 6 ms |
| `StoryDetailMap` | StoryDetailMap uses zoom level 14 | ✅ passed | 8 ms |
| `FilterPanel` | FilterPanel renders a Filters toggle button | ✅ passed | 367 ms |
| `FilterPanel` | FilterPanel shows active filter count badge when activeCount > 0 | ✅ passed | 24 ms |
| `FilterPanel` | FilterPanel panel is initially hidden | ✅ passed | 7 ms |
| `FilterPanel` | FilterPanel opens the panel when toggle button is clicked | ✅ passed | 90 ms |
| `FilterPanel` | FilterPanel closes the panel after clicking Apply | ✅ passed | 107 ms |
| `FilterPanel` | FilterPanel calls onApply with entered values when Apply is clicked | ✅ passed | 414 ms |
| `FilterPanel` | FilterPanel shows validation error when year is zero or negative | ✅ passed | 152 ms |
| `FilterPanel` | FilterPanel shows validation error when yearFrom > yearTo | ✅ passed | 213 ms |
| `FilterPanel` | FilterPanel resets form and calls onApply with empty values when Reset filters is clicked | ✅ passed | 66 ms |
| `FilterPanel` | FilterPanel initialises form fields from props on mount | ✅ passed | 36 ms |
| `SearchBar` | SearchBar renders a search input | ✅ passed | 331 ms |
| `SearchBar` | SearchBar shows the defaultValue in the input | ✅ passed | 33 ms |
| `SearchBar` | SearchBar shows a clear button only when input has a value | ✅ passed | 109 ms |
| `SearchBar` | SearchBar calls onSearch with empty string when clear button is clicked | ✅ passed | 48 ms |
| `SearchBar` | SearchBar syncs input value when defaultValue prop changes | ✅ passed | 40 ms |
| `SearchBar` | SearchBar debounce behaviour (fake timers) does not call onSearch immediately after input changes | ✅ passed | 39 ms |
| `SearchBar` | SearchBar debounce behaviour (fake timers) calls onSearch after the 300 ms debounce window | ✅ passed | 26 ms |
| `SearchBar` | SearchBar debounce behaviour (fake timers) does not call onSearch on initial mount | ✅ passed | 6 ms |
| `SearchBar` | SearchBar debounce behaviour (fake timers) calls onSearch with the latest value after the user pauses typing | ✅ passed | 35 ms |
| `SearchFilter` | SearchFilter renders search bar and filters button | ✅ passed | 372 ms |
| `SearchFilter` | SearchFilter does not show active filters section when no filters are set | ✅ passed | 21 ms |
| `SearchFilter` | SearchFilter pre-populates search input from URL param q | ✅ passed | 52 ms |
| `SearchFilter` | SearchFilter pre-shows active filter chips from URL params | ✅ passed | 25 ms |
| `SearchFilter` | SearchFilter pre-shows search chip from URL param q | ✅ passed | 18 ms |
| `SearchFilter` | SearchFilter removing a chip removes it from the active filters | ✅ passed | 141 ms |
| `SearchFilter` | SearchFilter Clear all removes all active filters | ✅ passed | 101 ms |
| `SearchFilter` | SearchFilter shows year range chip after applying year filters via panel | ✅ passed | 318 ms |
| `SearchFilter` | SearchFilter shows location chip after applying location filter via panel | ✅ passed | 189 ms |
| `SearchFilter` | SearchFilter shows filter count badge on the Filters button when filters are active | ✅ passed | 35 ms |
| `SearchFilter` | SearchFilter removing the year range chip removes it and clears search input value updates | ✅ passed | 52 ms |
| `EmptyState` | EmptyState renders with default props | ✅ passed | 96 ms |
| `EmptyState` | EmptyState displays a custom title | ✅ passed | 13 ms |
| `EmptyState` | EmptyState displays a custom message | ✅ passed | 11 ms |
| `EmptyState` | EmptyState does not render CTA button when actionLabel/onAction are not provided | ✅ passed | 14 ms |
| `EmptyState` | EmptyState renders CTA button when actionLabel and onAction are provided | ✅ passed | 232 ms |
| `EmptyState` | EmptyState calls onAction when CTA button is clicked | ✅ passed | 68 ms |
| `EmptyState` | EmptyState accepts a custom icon component | ✅ passed | 4 ms |
| `EmptyState` | EmptyState does not render CTA if only actionLabel is given without onAction | ✅ passed | 3 ms |
| `ErrorState` | ErrorState renders with default props | ✅ passed | 256 ms |
| `ErrorState` | ErrorState displays a custom title | ✅ passed | 10 ms |
| `ErrorState` | ErrorState displays a custom message | ✅ passed | 9 ms |
| `ErrorState` | ErrorState does not render retry button when onRetry is not provided | ✅ passed | 7 ms |
| `ErrorState` | ErrorState renders retry button when onRetry is provided | ✅ passed | 65 ms |
| `ErrorState` | ErrorState calls onRetry when retry button is clicked | ✅ passed | 56 ms |
| `ErrorState` | ErrorState displays a custom retry label | ✅ passed | 20 ms |
| `ErrorState` | ErrorState has role=alert for accessibility | ✅ passed | 13 ms |
| `LoadingSkeleton` | Skeleton renders without crashing | ✅ passed | 63 ms |
| `LoadingSkeleton` | Skeleton has animate-pulse class | ✅ passed | 5 ms |
| `LoadingSkeleton` | Skeleton merges custom className | ✅ passed | 6 ms |
| `LoadingSkeleton` | SkeletonCard renders multiple skeleton blocks | ✅ passed | 10 ms |
| `LoadingSkeleton` | SkeletonPage renders without crashing | ✅ passed | 14 ms |
| `LoadingSpinner` | LoadingSpinner renders with default props | ✅ passed | 271 ms |
| `LoadingSpinner` | LoadingSpinner displays a custom message | ✅ passed | 14 ms |
| `LoadingSpinner` | LoadingSpinner renders screen-reader text when no message is provided | ✅ passed | 6 ms |
| `LoadingSpinner` | LoadingSpinner applies fullPage class when fullPage prop is true | ✅ passed | 6 ms |
| `LoadingSpinner` | LoadingSpinner does not apply fullPage class by default | ✅ passed | 5 ms |
| `LoadingSpinner` | LoadingSpinner merges custom className | ✅ passed | 3 ms |

</details>

