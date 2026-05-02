# Frontend Generated Unit Test Reports

_Auto-generated: 2026-05-02 17:42 UTC — [CI run](https://github.com/bounswe/bounswe2026group4/actions/runs/25257847540)_

**[📄 View full HTML report](https://htmlpreview.github.io/?https://raw.githubusercontent.com/wiki/bounswe/bounswe2026group4/Frontend-Generated-Unit-Test-Reports.html)**

---

**✅ All passed** &nbsp;·&nbsp; 564 passed &nbsp;·&nbsp; 0 failed &nbsp;·&nbsp; 0 skipped &nbsp;·&nbsp; 564 total &nbsp;·&nbsp; 35.79 s

<details>
<summary>Full test list</summary>

| Suite | Test | Status | Duration |
|-------|------|--------|----------|
| `AuthContext` | AuthContext starts unauthenticated with no user | ✅ passed | 52 ms |
| `AuthContext` | AuthContext restores user from localStorage on mount | ✅ passed | 8 ms |
| `AuthContext` | AuthContext login updates user and authentication state | ✅ passed | 171 ms |
| `AuthContext` | AuthContext logout clears auth state and tokens | ✅ passed | 75 ms |
| `AuthContext` | AuthContext login stores user in localStorage | ✅ passed | 35 ms |
| `AuthContext` | AuthContext logout removes user from localStorage | ✅ passed | 60 ms |
| `AuthContext` | AuthContext login failure keeps isAuthenticated false and user null | ✅ passed | 20 ms |
| `AuthContext` | AuthContext clears user when auth:logout event is dispatched | ✅ passed | 34 ms |
| `ProtectedRoute` | ProtectedRoute renders children when authenticated | ✅ passed | 42 ms |
| `ProtectedRoute` | ProtectedRoute redirects to /login when unauthenticated | ✅ passed | 8 ms |
| `ProtectedRoute` | ProtectedRoute redirects to /login with from state preserving the original path | ✅ passed | 5 ms |
| `useAuth` | useAuth throws when used outside AuthProvider | ✅ passed | 12 ms |
| `useAuth` | useAuth returns context value when used inside provider | ✅ passed | 2 ms |
| `useFilterState` | useFilterState returns default values when URL has no params | ✅ passed | 15 ms |
| `useFilterState` | useFilterState parses URL params correctly | ✅ passed | 2 ms |
| `useFilterState` | useFilterState setFilters updates URL params | ✅ passed | 4 ms |
| `useFilterState` | useFilterState setFilters resets page to 1 when non-page params change | ✅ passed | 2 ms |
| `useFilterState` | useFilterState setFilters does NOT reset page when only page changes | ✅ passed | 2 ms |
| `useFilterState` | useFilterState removeFilter removes a single param and resets page | ✅ passed | 2 ms |
| `useFilterState` | useFilterState clearAll removes all params | ✅ passed | 4 ms |
| `useFilterState` | useFilterState setFilters removes param when value is empty string | ✅ passed | 1 ms |
| `useFilterState` | useFilterState hasActiveFilters is true when any filter param is set | ✅ passed | 2 ms |
| `api` | api service attaches Authorization header when access token exists | ✅ passed | 6 ms |
| `api` | api service does not attach Authorization header when no token exists | ✅ passed | 1 ms |
| `api` | api service clears tokens and navigates to /login on 401 when no refresh token | ✅ passed | 6 ms |
| `api` | api service does not crash when navigationRef.navigate is null on 401 | ✅ passed | 1 ms |
| `api` | api service refreshes token and retries original request on 401 | ✅ passed | 1 ms |
| `api` | api service clears tokens and redirects when refresh fails | ✅ passed | 2 ms |
| `api` | api service does not attempt refresh for auth endpoints | ✅ passed | 1 ms |
| `api` | api service does not retry infinitely if retried request also returns 401 | ✅ passed | 2 ms |
| `api` | api service only makes one refresh request for concurrent 401s | ✅ passed | 2 ms |
| `authService` | authService login calls API and stores tokens via tokenStore | ✅ passed | 5 ms |
| `authService` | authService login does not store tokens on failure | ✅ passed | 1 ms |
| `authService` | authService register calls register endpoint and returns data | ✅ passed | 0 ms |
| `authService` | authService logout calls API with refresh token and clears tokenStore | ✅ passed | 0 ms |
| `authService` | authService logout always resolves even if API call fails | ✅ passed | 0 ms |
| `authService` | authService logout clears tokenStore even when API fails | ✅ passed | 0 ms |
| `followService` | followService followUser POSTs to /users/<id>/follow/ and returns response data | ✅ passed | 2 ms |
| `followService` | followService followUser propagates API errors | ✅ passed | 1 ms |
| `followService` | followService unfollowUser DELETEs /users/<id>/follow/ | ✅ passed | 0 ms |
| `followService` | followService unfollowUser propagates API errors | ✅ passed | 0 ms |
| `followService` | followService getFollowers GETs /users/<id>/followers/ with default pagination | ✅ passed | 0 ms |
| `followService` | followService getFollowers passes custom page and pageSize | ✅ passed | 0 ms |
| `followService` | followService getFollowers propagates API errors | ✅ passed | 0 ms |
| `followService` | followService getFollowing GETs /users/<id>/following/ with default pagination | ✅ passed | 0 ms |
| `followService` | followService getFollowing passes custom page and pageSize | ✅ passed | 0 ms |
| `followService` | followService getFollowing propagates API errors | ✅ passed | 0 ms |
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
| `tokenStore` | tokenStore stores and retrieves access token | ✅ passed | 2 ms |
| `tokenStore` | tokenStore stores and retrieves refresh token | ✅ passed | 0 ms |
| `tokenStore` | tokenStore clear() resets both tokens to null | ✅ passed | 0 ms |
| `tokenStore` | tokenStore clear() dispatches auth:logout event on window | ✅ passed | 0 ms |
| `tokenStore` | tokenStore setAccessToken persists to localStorage | ✅ passed | 0 ms |
| `tokenStore` | tokenStore setRefreshToken persists to localStorage | ✅ passed | 0 ms |
| `tokenStore` | tokenStore clear() removes tokens and user from localStorage | ✅ passed | 0 ms |
| `tokenStore` | tokenStore reads tokens from localStorage on module load | ✅ passed | 0 ms |
| `userService` | userService getPublicProfile calls GET /users/<id>/ and returns data | ✅ passed | 6 ms |
| `userService` | userService getPublicProfile propagates API errors | ✅ passed | 4 ms |
| `userService` | userService getProfile (alias) is the same function as getPublicProfile | ✅ passed | 0 ms |
| `userService` | userService getOwnProfile calls GET /users/me/ and returns the unwrapped user object | ✅ passed | 0 ms |
| `userService` | userService updateProfile sends PATCH /users/me/ with only user fields when no profile fields given | ✅ passed | 2 ms |
| `userService` | userService updateProfile nests profile fields under 'profile' key | ✅ passed | 0 ms |
| `userService` | userService updateProfile omits 'profile' key when profileFields is empty | ✅ passed | 0 ms |
| `userService` | userService updateProfile returns response data | ✅ passed | 0 ms |
| `userService` | userService updateProfile propagates API errors | ✅ passed | 0 ms |
| `userService` | userService uploadProfilePhoto sends POST /users/me/photo/ as multipart with correct field name | ✅ passed | 1 ms |
| `userService` | userService uploadProfilePhoto propagates API errors | ✅ passed | 0 ms |
| `userService` | userService removeProfilePhoto sends DELETE /users/me/photo/ | ✅ passed | 0 ms |
| `userService` | userService removeProfilePhoto propagates API errors | ✅ passed | 0 ms |
| `FeedPage` | FeedPage shows loading skeletons while fetching | ✅ passed | 70 ms |
| `FeedPage` | FeedPage renders story cards after successful fetch | ✅ passed | 49 ms |
| `FeedPage` | FeedPage shows empty state when results are empty | ✅ passed | 25 ms |
| `FeedPage` | FeedPage shows 'no results' empty state when filters are active and results are empty | ✅ passed | 24 ms |
| `FeedPage` | FeedPage shows error state when API throws | ✅ passed | 146 ms |
| `FeedPage` | FeedPage retry button calls service again after error | ✅ passed | 128 ms |
| `FeedPage` | FeedPage shows pagination controls when stories are present | ✅ passed | 66 ms |
| `FeedPage` | FeedPage previous button is disabled on page 1 | ✅ passed | 78 ms |
| `FeedPage` | FeedPage next button is disabled when next is null | ✅ passed | 49 ms |
| `FeedPage` | FeedPage next button is enabled when next is not null | ✅ passed | 52 ms |
| `FeedPage` | FeedPage clicking next button fetches page 2 | ✅ passed | 97 ms |
| `FeedPage` | FeedPage clicking previous button fetches previous page | ✅ passed | 161 ms |
| `FeedPage` | FeedPage displays current page and total pages | ✅ passed | 25 ms |
| `FeedPage` | FeedPage shows both sort options with 'Most Recent' active by default | ✅ passed | 24 ms |
| `FeedPage` | FeedPage clicking 'Most Popular' fetches with sort_by=popular | ✅ passed | 56 ms |
| `FeedPage` | FeedPage shows 'Most Popular' as active when sort_by=popular is in URL | ✅ passed | 20 ms |
| `FeedPage` | FeedPage calls getStories with sort_by=popular from URL | ✅ passed | 17 ms |
| `FeedPage` | FeedPage clicking 'Most Recent' when on popular switches back and re-fetches | ✅ passed | 50 ms |
| `FeedPage` | FeedPage switching sort resets page to 1 | ✅ passed | 56 ms |
| `FeedPage` | FeedPage renders the page heading | ✅ passed | 36 ms |
| `FeedPage` | FeedPage each story card is a link to /stories/:id | ✅ passed | 32 ms |
| `FeedPage` | FeedPage renders the search bar | ✅ passed | 21 ms |
| `FeedPage` | FeedPage calls getStories with q param from URL | ✅ passed | 24 ms |
| `FeedPage` | FeedPage calls getStories with year filter params from URL | ✅ passed | 15 ms |
| `FeedPage` | FeedPage shows result count when filters are active and stories exist | ✅ passed | 23 ms |
| `LoginPage` | LoginPage renders login form correctly | ✅ passed | 209 ms |
| `LoginPage` | LoginPage shows validation error for empty email | ✅ passed | 89 ms |
| `LoginPage` | LoginPage shows validation error for empty password | ✅ passed | 158 ms |
| `LoginPage` | LoginPage does not submit when email format is invalid | ✅ passed | 181 ms |
| `LoginPage` | LoginPage submits form with valid credentials via auth context | ✅ passed | 184 ms |
| `LoginPage` | LoginPage shows loading state during submission | ✅ passed | 194 ms |
| `LoginPage` | LoginPage shows API error message on login failure | ✅ passed | 173 ms |
| `LoginPage` | LoginPage toggles password visibility | ✅ passed | 32 ms |
| `LoginPage` | LoginPage navigates to home on successful login | ✅ passed | 160 ms |
| `LoginPage` | LoginPage displays API error with role='alert' for accessibility | ✅ passed | 199 ms |
| `LoginPage` | LoginPage navigates to redirect path from location state after login | ✅ passed | 171 ms |
| `LoginPage` | LoginPage has link to registration page | ✅ passed | 25 ms |
| `LoginPage` | LoginPage shows contextual message when redirected from submit-story | ✅ passed | 7 ms |
| `LoginPage` | LoginPage navigates to /submit-story after login when redirected from submit-story | ✅ passed | 167 ms |
| `LoginPage` | LoginPage shows success toast on successful login | ✅ passed | 186 ms |
| `LoginPage` | LoginPage shows error.response.data.detail when message is absent | ✅ passed | 201 ms |
| `LoginPage` | LoginPage shows hardcoded fallback when no response data is available | ✅ passed | 171 ms |
| `LoginPage` | LoginPage redirects away from login page when already authenticated | ✅ passed | 3 ms |
| `MapPage` | MapPage renders the map container | ✅ passed | 82 ms |
| `MapPage` | MapPage shows loading state while fetching | ✅ passed | 9 ms |
| `MapPage` | MapPage renders markers after successful fetch | ✅ passed | 25 ms |
| `MapPage` | MapPage shows error alert when API fails | ✅ passed | 119 ms |
| `MapPage` | MapPage retry button refetches after error | ✅ passed | 111 ms |
| `MapPage` | MapPage shows no markers when API returns an empty FeatureCollection | ✅ passed | 9 ms |
| `MapPage` | MapPage search status indicator shows story count when filters are active and results exist | ✅ passed | 23 ms |
| `MapPage` | MapPage search status indicator shows singular 'story' when exactly one result exists | ✅ passed | 16 ms |
| `MapPage` | MapPage search status indicator shows empty message when filters are active but no results exist | ✅ passed | 20 ms |
| `MapPage` | MapPage search status indicator shows cap notice when totalCount exceeds 100 with q filter | ✅ passed | 31 ms |
| `MapPage` | MapPage search status indicator does not show indicator while loading | ✅ passed | 14 ms |
| `MapPage` | MapPage search status indicator does not show indicator when no filters are active | ✅ passed | 14 ms |
| `NotFoundPage` | NotFoundPage renders the 404 heading | ✅ passed | 162 ms |
| `NotFoundPage` | NotFoundPage renders a friendly message | ✅ passed | 45 ms |
| `NotFoundPage` | NotFoundPage renders a description paragraph | ✅ passed | 11 ms |
| `NotFoundPage` | NotFoundPage renders a link back to home | ✅ passed | 18 ms |
| `NotFoundPage` | NotFoundPage navigates to home when the link is clicked | ✅ passed | 47 ms |
| `ProfileCompletionPage` | ProfileCompletionPage renders all form fields | ✅ passed | 258 ms |
| `ProfileCompletionPage` | ProfileCompletionPage renders all privacy toggles | ✅ passed | 36 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows the page title and description | ✅ passed | 25 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows errors when required fields are empty on submit | ✅ passed | 111 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows error when name is empty | ✅ passed | 216 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows error when surname is empty | ✅ passed | 142 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows error when location exceeds 255 characters | ✅ passed | 1.53 s |
| `ProfileCompletionPage` | ProfileCompletionPage accepts a valid birth date | ✅ passed | 185 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows error when a non-image file is uploaded | ✅ passed | 17 ms |
| `ProfileCompletionPage` | ProfileCompletionPage accepts a valid image file upload | ✅ passed | 26 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows photo preview after valid image upload | ✅ passed | 37 ms |
| `ProfileCompletionPage` | ProfileCompletionPage remove photo button is not shown before a photo is selected | ✅ passed | 38 ms |
| `ProfileCompletionPage` | ProfileCompletionPage remove photo button appears after a photo is selected | ✅ passed | 52 ms |
| `ProfileCompletionPage` | ProfileCompletionPage clicking remove photo clears the preview, filename, and remove button | ✅ passed | 79 ms |
| `ProfileCompletionPage` | ProfileCompletionPage submits without a photo after removing the selected file | ✅ passed | 219 ms |
| `ProfileCompletionPage` | ProfileCompletionPage calls updateCurrentUser with required fields only | ✅ passed | 131 ms |
| `ProfileCompletionPage` | ProfileCompletionPage navigates to home after successful submission with no 'from' state | ✅ passed | 152 ms |
| `ProfileCompletionPage` | ProfileCompletionPage navigates to original destination after successful submission when 'from' state exists | ✅ passed | 169 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows success toast on profile completion | ✅ passed | 179 ms |
| `ProfileCompletionPage` | ProfileCompletionPage includes optional fields when provided | ✅ passed | 314 ms |
| `ProfileCompletionPage` | ProfileCompletionPage includes profile photo in payload when a valid image is uploaded | ✅ passed | 141 ms |
| `ProfileCompletionPage` | ProfileCompletionPage sends is_name_public in profile payload | ✅ passed | 154 ms |
| `ProfileCompletionPage` | ProfileCompletionPage sends is_username_public in userFields payload | ✅ passed | 139 ms |
| `ProfileCompletionPage` | ProfileCompletionPage sends is_location_public in profile payload when toggled off | ✅ passed | 149 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows generic API error on failure | ✅ passed | 132 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows backend field errors for profile fields | ✅ passed | 129 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows loading state and disables button during submission | ✅ passed | 128 ms |
| `ProfileCompletionPage` | ProfileCompletionPage clears name error when user starts typing | ✅ passed | 66 ms |
| `ProfileCompletionPage` | ProfileCompletionPage clears surname error when user starts typing | ✅ passed | 59 ms |
| `ProfileCompletionPage` | ProfileCompletionPage skip link points to home when no 'from' state | ✅ passed | 22 ms |
| `ProfileCompletionPage` | ProfileCompletionPage skip link points to original destination when 'from' state exists | ✅ passed | 19 ms |
| `ProfilePage` | ProfilePage shows loading skeleton while fetching | ✅ passed | 44 ms |
| `ProfilePage` | ProfilePage displays user info after successful fetch | ✅ passed | 70 ms |
| `ProfilePage` | ProfilePage shows story listing coming soon message | ✅ passed | 17 ms |
| `ProfilePage` | ProfilePage shows error state on API failure | ✅ passed | 130 ms |
| `ProfilePage` | ProfilePage retry button re-fetches data after error | ✅ passed | 101 ms |
| `ProfilePage` | ProfilePage displays story count matching published_story_count | ✅ passed | 13 ms |
| `ProfilePage` | ProfilePage displays singular 'story' when published_story_count is 1 | ✅ passed | 28 ms |
| `ProfilePage` | ProfilePage hides bio when not present | ✅ passed | 18 ms |
| `ProfilePage` | ProfilePage hides total_points when zero | ✅ passed | 21 ms |
| `ProfilePage` | ProfilePage follow integration does NOT render the follow button on the user's own profile | ✅ passed | 16 ms |
| `ProfilePage` | ProfilePage follow integration renders the follow button on someone else's profile with initial state | ✅ passed | 15 ms |
| `ProfilePage` | ProfilePage follow integration displays follower and following counts from the profile payload | ✅ passed | 97 ms |
| `ProfilePage` | ProfilePage follow integration uses singular 'follower' when count is 1 | ✅ passed | 42 ms |
| `ProfilePage` | ProfilePage follow integration opens the followers sheet when the followers count is clicked | ✅ passed | 67 ms |
| `ProfilePage` | ProfilePage follow integration opens the following sheet when the following count is clicked | ✅ passed | 76 ms |
| `ProfilePage` | ProfilePage follow integration optimistically updates the follower count when follow toggles | ✅ passed | 94 ms |
| `ProfilePage` | ProfilePage follow integration defaults follower/following counts to zero when missing from payload | ✅ passed | 48 ms |
| `ProfilePage` | ProfilePage edit profile shows Edit Profile button on own profile | ✅ passed | 53 ms |
| `ProfilePage` | ProfilePage edit profile does NOT show Edit Profile button on another user's profile | ✅ passed | 35 ms |
| `ProfilePage` | ProfilePage edit profile renders EditProfileForm when Edit Profile is clicked | ✅ passed | 73 ms |
| `ProfilePage` | ProfilePage edit profile hides EditProfileForm, re-fetches public and own profile when onSave is called | ✅ passed | 103 ms |
| `ProfilePage` | ProfilePage edit profile hides EditProfileForm without re-fetching when onCancel is called | ✅ passed | 91 ms |
| `ProfilePage` | ProfilePage public profile fields renders profile photo when profile_photo is present | ✅ passed | 15 ms |
| `ProfilePage` | ProfilePage public profile fields renders first and last name when present | ✅ passed | 18 ms |
| `ProfilePage` | ProfilePage public profile fields renders full birth date when birth_date is present | ✅ passed | 18 ms |
| `ProfilePage` | ProfilePage public profile fields falls back to birth_year when only birth_year is present | ✅ passed | 11 ms |
| `ProfilePage` | ProfilePage public profile fields does not render birth info when both absent | ✅ passed | 12 ms |
| `ProfilePage` | ProfilePage own profile — birthday fallback when ownProfileData.birth_date is null falls back to profile.birth_year when own profile has no birth_date set but public | ✅ passed | 17 ms |
| `ProfilePage` | ProfilePage own profile — private field visibility shows private location on own profile | ✅ passed | 21 ms |
| `ProfilePage` | ProfilePage own profile — private field visibility shows Private badge next to private location | ✅ passed | 19 ms |
| `ProfilePage` | ProfilePage own profile — private field visibility shows private bio on own profile | ✅ passed | 26 ms |
| `ProfilePage` | ProfilePage own profile — private field visibility shows private birth date on own profile | ✅ passed | 19 ms |
| `ProfilePage` | ProfilePage own profile — private field visibility shows private name on own profile with Private badge | ✅ passed | 31 ms |
| `ProfilePage` | ProfilePage own profile — private field visibility does NOT show private fields on another user's profile | ✅ passed | 14 ms |
| `RegisterPage` | RegisterPage renders registration form with all required fields | ✅ passed | 257 ms |
| `RegisterPage` | RegisterPage shows error when username is empty | ✅ passed | 452 ms |
| `RegisterPage` | RegisterPage shows error when email is empty | ✅ passed | 293 ms |
| `RegisterPage` | RegisterPage shows error for invalid email format | ✅ passed | 304 ms |
| `RegisterPage` | RegisterPage shows error when password is empty | ✅ passed | 265 ms |
| `RegisterPage` | RegisterPage shows error when password is too short | ✅ passed | 254 ms |
| `RegisterPage` | RegisterPage shows error when password lacks uppercase letter | ✅ passed | 295 ms |
| `RegisterPage` | RegisterPage shows error when password lacks lowercase letter | ✅ passed | 366 ms |
| `RegisterPage` | RegisterPage shows error when password lacks a number | ✅ passed | 361 ms |
| `RegisterPage` | RegisterPage shows error when confirm password is empty | ✅ passed | 239 ms |
| `RegisterPage` | RegisterPage shows error when passwords do not match | ✅ passed | 380 ms |
| `RegisterPage` | RegisterPage calls register with correct arguments on valid submission | ✅ passed | 373 ms |
| `RegisterPage` | RegisterPage calls login with email and password after successful registration | ✅ passed | 359 ms |
| `RegisterPage` | RegisterPage navigates to /complete-profile after successful registration and auto-login | ✅ passed | 420 ms |
| `RegisterPage` | RegisterPage passes the original destination in state when navigating to /complete-profile | ✅ passed | 355 ms |
| `RegisterPage` | RegisterPage preserves URL search params in state when navigating to /complete-profile | ✅ passed | 342 ms |
| `RegisterPage` | RegisterPage shows welcome toast on successful registration and auto-login | ✅ passed | 372 ms |
| `RegisterPage` | RegisterPage navigates to /login with from state when auto-login fails | ✅ passed | 277 ms |
| `RegisterPage` | RegisterPage shows a sign-in guidance toast when auto-login fails | ✅ passed | 329 ms |
| `RegisterPage` | RegisterPage shows loading state and disables button during submission | ✅ passed | 350 ms |
| `RegisterPage` | RegisterPage shows generic API error on failure | ✅ passed | 299 ms |
| `RegisterPage` | RegisterPage shows API error with role='alert' for accessibility | ✅ passed | 285 ms |
| `RegisterPage` | RegisterPage displays backend field error for duplicate email | ✅ passed | 298 ms |
| `RegisterPage` | RegisterPage displays backend field error for duplicate username | ✅ passed | 251 ms |
| `RegisterPage` | RegisterPage clears field error when user starts typing in that field | ✅ passed | 50 ms |
| `RegisterPage` | RegisterPage toggles password visibility | ✅ passed | 34 ms |
| `RegisterPage` | RegisterPage toggles confirm password visibility | ✅ passed | 29 ms |
| `RegisterPage` | RegisterPage has a link to the login page | ✅ passed | 14 ms |
| `StoryDetailPage` | StoryDetailPage shows loading skeleton while fetching | ✅ passed | 45 ms |
| `StoryDetailPage` | StoryDetailPage renders story title after successful fetch | ✅ passed | 188 ms |
| `StoryDetailPage` | StoryDetailPage renders location name | ✅ passed | 27 ms |
| `StoryDetailPage` | StoryDetailPage renders formatted time period | ✅ passed | 20 ms |
| `StoryDetailPage` | StoryDetailPage renders submitted date with 'Date added' label | ✅ passed | 17 ms |
| `StoryDetailPage` | StoryDetailPage renders each narrative paragraph separately | ✅ passed | 24 ms |
| `StoryDetailPage` | StoryDetailPage shows not-found state on 404 response | ✅ passed | 10 ms |
| `StoryDetailPage` | StoryDetailPage shows error state on non-404 API failure | ✅ passed | 27 ms |
| `StoryDetailPage` | StoryDetailPage shows API error detail message when provided | ✅ passed | 11 ms |
| `StoryDetailPage` | StoryDetailPage retry button re-fetches the story after error | ✅ passed | 104 ms |
| `StoryDetailPage` | StoryDetailPage stories link is present in loaded state | ✅ passed | 54 ms |
| `StoryDetailPage` | StoryDetailPage stories link is present in not-found state | ✅ passed | 29 ms |
| `StoryDetailPage` | StoryDetailPage stories link is present in error state | ✅ passed | 40 ms |
| `StoryDetailPage` | StoryDetailPage renders contributor name as a link to their profile | ✅ passed | 33 ms |
| `StoryDetailPage` | StoryDetailPage omits contributor name when absent | ✅ passed | 23 ms |
| `StoryDetailPage` | StoryDetailPage renders images from media_items when present | ✅ passed | 42 ms |
| `StoryDetailPage` | StoryDetailPage does not render image section when media_items are absent | ✅ passed | 27 ms |
| `StoryDetailPage` | StoryDetailPage only renders image media_type items, not audio or video | ✅ passed | 46 ms |
| `StoryDetailPage` | StoryDetailPage renders map when coordinates are present | ✅ passed | 15 ms |
| `StoryDetailPage` | StoryDetailPage does not render map when coordinates are absent | ✅ passed | 23 ms |
| `StoryDetailPage` | StoryDetailPage omits location when location_name is absent | ✅ passed | 26 ms |
| `StoryDetailPage` | StoryDetailPage omits date when submitted_at is absent | ✅ passed | 26 ms |
| `StoryDetailPage` | StoryDetailPage calls getStoryById with the correct id from the URL | ✅ passed | 12 ms |
| `StoryDetailPage` | StoryDetailPage renders decade time period correctly | ✅ passed | 31 ms |
| `StoryDetailPage` | StoryDetailPage renders LikeButton with story like data | ✅ passed | 9 ms |
| `StoryDetailPage` | StoryDetailPage renders comment count from CommentSection next to like button | ✅ passed | 23 ms |
| `StoryDetailPage` | StoryDetailPage renders CommentSection with story id | ✅ passed | 19 ms |
| `StoryDetailPage` | StoryDetailPage renders year range time period correctly | ✅ passed | 21 ms |
| `StoryDetailPage` | StoryDetailPage back button navigates to map when navigated from map view | ✅ passed | 44 ms |
| `StoryDetailPage` | StoryDetailPage back button navigates to feed when no from state | ✅ passed | 54 ms |
| `StoryDetailPage` | StoryDetailPage delete story does not show delete button when user is not authenticated | ✅ passed | 32 ms |
| `StoryDetailPage` | StoryDetailPage delete story does not show delete button when user is not the owner or admin | ✅ passed | 25 ms |
| `StoryDetailPage` | StoryDetailPage delete story shows delete button when user is the story owner | ✅ passed | 38 ms |
| `StoryDetailPage` | StoryDetailPage delete story shows delete button when user is admin | ✅ passed | 32 ms |
| `StoryDetailPage` | StoryDetailPage delete story does not delete when confirmation is cancelled | ✅ passed | 123 ms |
| `StoryDetailPage` | StoryDetailPage delete story deletes story and navigates to feed on success | ✅ passed | 128 ms |
| `StoryDetailPage` | StoryDetailPage delete story shows error toast on delete failure | ✅ passed | 99 ms |
| `SubmitStoryPage` | SubmitStoryPage renders all form fields | ✅ passed | 232 ms |
| `SubmitStoryPage` | SubmitStoryPage shows validation errors when submitting empty form | ✅ passed | 97 ms |
| `SubmitStoryPage` | SubmitStoryPage shows year input for exact_year time type | ✅ passed | 12 ms |
| `SubmitStoryPage` | SubmitStoryPage shows year range inputs when year_range is selected | ✅ passed | 51 ms |
| `SubmitStoryPage` | SubmitStoryPage validates year range - start must be before end | ✅ passed | 440 ms |
| `SubmitStoryPage` | SubmitStoryPage validates year range - both years required | ✅ passed | 73 ms |
| `SubmitStoryPage` | SubmitStoryPage rejects image files that are not JPG/PNG | ✅ passed | 14 ms |
| `SubmitStoryPage` | SubmitStoryPage rejects images larger than 2MB | ✅ passed | 14 ms |
| `SubmitStoryPage` | SubmitStoryPage shows image preview for valid image | ✅ passed | 35 ms |
| `SubmitStoryPage` | SubmitStoryPage submits form successfully and navigates | ✅ passed | 293 ms |
| `SubmitStoryPage` | SubmitStoryPage shows API error message on submission failure | ✅ passed | 276 ms |
| `SubmitStoryPage` | SubmitStoryPage renders the Add tag button | ✅ passed | 20 ms |
| `SubmitStoryPage` | SubmitStoryPage uploads image after story creation when image is selected | ✅ passed | 278 ms |
| `SubmitStoryPage` | SubmitStoryPage navigates and shows error toast when image upload fails after story creation | ✅ passed | 280 ms |
| `SubmitStoryPage` | SubmitStoryPage does not call uploadStoryImage when no image is selected | ✅ passed | 267 ms |
| `TagPage` | TagPage renders the tag heading from slug | ✅ passed | 180 ms |
| `TagPage` | TagPage shows story cards when stories exist | ✅ passed | 29 ms |
| `TagPage` | TagPage shows empty state when no stories match the tag | ✅ passed | 20 ms |
| `TagPage` | TagPage shows story count | ✅ passed | 20 ms |
| `TagPage` | TagPage shows error state on fetch failure | ✅ passed | 15 ms |
| `TagPage` | TagPage disables previous button on first page | ✅ passed | 40 ms |
| `TagPage` | TagPage enables next button when more pages exist | ✅ passed | 42 ms |
| `TagPage` | TagPage fetches next page when Next is clicked | ✅ passed | 83 ms |
| `TagPage` | TagPage calls getTagStories with the correct slug | ✅ passed | 8 ms |
| `AppLayout` | AppLayout renders navbar with public links | ✅ passed | 81 ms |
| `AppLayout` | AppLayout shows Login and Register buttons when unauthenticated | ✅ passed | 19 ms |
| `AppLayout` | AppLayout shows Submit Story link for unauthenticated users | ✅ passed | 16 ms |
| `AppLayout` | AppLayout shows username linking to profile, Logout, and Submit Story when authenticated | ✅ passed | 241 ms |
| `AppLayout` | AppLayout highlights active route | ✅ passed | 15 ms |
| `AppLayout` | AppLayout calls logout and navigates to / on logout click | ✅ passed | 62 ms |
| `AppLayout` | AppLayout renders page content via Outlet | ✅ passed | 6 ms |
| `AppLayout` | AppLayout Map link carries current search params when on the Feed page | ✅ passed | 43 ms |
| `AppLayout` | AppLayout Feed link carries current search params when on the Map page | ✅ passed | 32 ms |
| `AppLayout` | AppLayout Map and Feed links use bare paths when on a non-filter page | ✅ passed | 54 ms |
| `AppLayout` | AppLayout Map and Feed links use bare paths when there are no active filters | ✅ passed | 26 ms |
| `AppLayout` | AppLayout Map link is still highlighted when filters are active on /map | ✅ passed | 8 ms |
| `AppLayout` | AppLayout Feed link is still highlighted when filters are active on / | ✅ passed | 6 ms |
| `AppLayout` | AppLayout renders mobile hamburger button | ✅ passed | 9 ms |
| `AppLayout` | AppLayout mobile drawer Login button navigates to /login | ✅ passed | 149 ms |
| `AppLayout` | AppLayout mobile drawer Register button navigates to /register | ✅ passed | 115 ms |
| `FollowButton` | FollowButton unauthenticated visitor renders a login link instead of a toggle button | ✅ passed | 199 ms |
| `FollowButton` | FollowButton unauthenticated visitor does not call follow APIs | ✅ passed | 42 ms |
| `FollowButton` | FollowButton authenticated user, not yet following renders 'Follow' label | ✅ passed | 28 ms |
| `FollowButton` | FollowButton authenticated user, not yet following optimistically switches to 'Following' on click and calls followUser | ✅ passed | 33 ms |
| `FollowButton` | FollowButton authenticated user, not yet following invokes onChange with the new following state | ✅ passed | 18 ms |
| `FollowButton` | FollowButton authenticated user, not yet following reverts to 'Follow' and calls onChange(false) when followUser rejects | ✅ passed | 31 ms |
| `FollowButton` | FollowButton authenticated user, already following renders 'Following' label | ✅ passed | 13 ms |
| `FollowButton` | FollowButton authenticated user, already following optimistically switches to 'Follow' on click and calls unfollowUser | ✅ passed | 32 ms |
| `FollowButton` | FollowButton authenticated user, already following reverts to 'Following' when unfollowUser rejects | ✅ passed | 50 ms |
| `FollowListSheet` | FollowListSheet loads followers on open and renders them | ✅ passed | 350 ms |
| `FollowListSheet` | FollowListSheet appends the second page when 'Load more' is clicked | ✅ passed | 140 ms |
| `FollowListSheet` | FollowListSheet shows an ErrorState with retry when the initial load fails | ✅ passed | 61 ms |
| `FollowListSheet` | FollowListSheet shows an EmptyState when there are no followers | ✅ passed | 48 ms |
| `FollowListSheet` | FollowListSheet closes the sheet when a user link is clicked | ✅ passed | 74 ms |
| `FollowListSheet` | FollowListSheet uses the following endpoint in following mode and renders its empty copy | ✅ passed | 35 ms |
| `FollowListSheet` | FollowListSheet treats malformed payloads as an empty list | ✅ passed | 29 ms |
| `CommentSection` | CommentSection loading and error states shows loading indicator while fetching | ✅ passed | 57 ms |
| `CommentSection` | CommentSection loading and error states shows error message when fetch fails | ✅ passed | 147 ms |
| `CommentSection` | CommentSection comment list rendering shows empty state when no comments | ✅ passed | 9 ms |
| `CommentSection` | CommentSection comment list rendering renders a list of comments with author and text | ✅ passed | 30 ms |
| `CommentSection` | CommentSection comment list rendering displays comments in reverse chronological order (most recent first) | ✅ passed | 38 ms |
| `CommentSection` | CommentSection comment list rendering shows the comment count in the heading | ✅ passed | 46 ms |
| `CommentSection` | CommentSection comment list rendering renders 'Anonymous' for comments without an author username | ✅ passed | 17 ms |
| `CommentSection` | CommentSection unauthenticated user shows a login prompt instead of the comment form | ✅ passed | 21 ms |
| `CommentSection` | CommentSection unauthenticated user login prompt links to /login | ✅ passed | 15 ms |
| `CommentSection` | CommentSection authenticated user shows the comment input form | ✅ passed | 37 ms |
| `CommentSection` | CommentSection authenticated user submits a new comment and shows it at the top | ✅ passed | 140 ms |
| `CommentSection` | CommentSection authenticated user disables submit button and shows loading state during submission | ✅ passed | 71 ms |
| `CommentSection` | CommentSection authenticated user clears the input after successful submission | ✅ passed | 80 ms |
| `CommentSection` | CommentSection authenticated user shows an error message when comment submission fails | ✅ passed | 76 ms |
| `CommentSection` | CommentSection authenticated user disables submit when text is empty | ✅ passed | 14 ms |
| `CommentSection` | CommentSection authenticated user shows delete button only on own comments | ✅ passed | 20 ms |
| `CommentSection` | CommentSection authenticated user clicking delete shows inline confirmation with Delete and Cancel buttons | ✅ passed | 63 ms |
| `CommentSection` | CommentSection authenticated user hides the trash icon while inline confirmation is open | ✅ passed | 47 ms |
| `CommentSection` | CommentSection authenticated user deletes own comment after inline confirmation | ✅ passed | 65 ms |
| `CommentSection` | CommentSection authenticated user cancelling inline confirmation keeps the comment and restores the trash icon | ✅ passed | 83 ms |
| `CommentSection` | CommentSection authenticated user shows an error message when delete fails | ✅ passed | 68 ms |
| `CommentSection` | CommentSection onUserCommentedChange callback calls onUserCommentedChange(false) when the current user has no comments | ✅ passed | 3 ms |
| `CommentSection` | CommentSection onUserCommentedChange callback calls onUserCommentedChange(true) when the current user has a comment | ✅ passed | 55 ms |
| `CommentSection` | CommentSection onUserCommentedChange callback calls onUserCommentedChange(false) when user is unauthenticated | ✅ passed | 4 ms |
| `CommentSection` | CommentSection onUserCommentedChange callback calls onUserCommentedChange(true) after the user posts a new comment | ✅ passed | 77 ms |
| `LikeButton` | LikeButton unauthenticated user displays the like count | ✅ passed | 51 ms |
| `LikeButton` | LikeButton unauthenticated user shows a login prompt instead of a toggle button | ✅ passed | 138 ms |
| `LikeButton` | LikeButton unauthenticated user login prompt links to /login | ✅ passed | 21 ms |
| `LikeButton` | LikeButton authenticated user renders a like button with the current count | ✅ passed | 45 ms |
| `LikeButton` | LikeButton authenticated user shows 'Unlike story' label when already liked | ✅ passed | 17 ms |
| `LikeButton` | LikeButton authenticated user optimistically increments count and calls likeStory on click | ✅ passed | 44 ms |
| `LikeButton` | LikeButton authenticated user optimistically decrements count and calls unlikeStory when unliking | ✅ passed | 26 ms |
| `LikeButton` | LikeButton authenticated user reverts like on API error | ✅ passed | 46 ms |
| `LikeButton` | LikeButton authenticated user reverts unlike on API error | ✅ passed | 35 ms |
| `MapView` | MapView renders the map container | ✅ passed | 34 ms |
| `MapView` | MapView renders a marker for each feature in the FeatureCollection | ✅ passed | 11 ms |
| `MapView` | MapView passes the FeatureCollection as-is to the GeoJSON layer | ✅ passed | 5 ms |
| `MapView` | MapView does not render a GeoJSON layer when the FeatureCollection is empty | ✅ passed | 2 ms |
| `MapView` | MapView handles a missing featureCollection prop without crashing | ✅ passed | 2 ms |
| `MapView` | MapView shows loading overlay when loading is true | ✅ passed | 108 ms |
| `MapView` | MapView hides loading overlay when loading is false | ✅ passed | 2 ms |
| `MapView` | MapView exposes the feature title in the marker element | ✅ passed | 4 ms |
| `MapView` | onEachFeature binds a popup whose HTML contains title, location, time period, and a Read more link | ✅ passed | 1 ms |
| `MapView` | onEachFeature omits the location line when location_name is missing | ✅ passed | 0 ms |
| `MapView` | StoryLinkInterceptor intercepts clicks on /stories/ anchors inside the map and navigates via react-router | ✅ passed | 78 ms |
| `StoryPopup` | StoryPopup renders title, location, and time period | ✅ passed | 27 ms |
| `StoryPopup` | StoryPopup handles missing location_name | ✅ passed | 3 ms |
| `StoryPopup` | StoryPopup 'Read more' links to the correct story URL | ✅ passed | 3 ms |
| `EditProfileForm` | EditProfileForm field pre-population pre-populates username | ✅ passed | 72 ms |
| `EditProfileForm` | EditProfileForm field pre-population pre-populates first name and last name from own profile | ✅ passed | 21 ms |
| `EditProfileForm` | EditProfileForm field pre-population pre-populates location and bio | ✅ passed | 13 ms |
| `EditProfileForm` | EditProfileForm field pre-population pre-populates birth date | ✅ passed | 7 ms |
| `EditProfileForm` | EditProfileForm field pre-population reflects privacy flags from profile — birth date switch is off (Private) | ✅ passed | 168 ms |
| `EditProfileForm` | EditProfileForm field pre-population handles missing profile gracefully with empty defaults | ✅ passed | 18 ms |
| `EditProfileForm` | EditProfileForm visibility toggles location toggle is on (Public) when is_location_public is true | ✅ passed | 47 ms |
| `EditProfileForm` | EditProfileForm visibility toggles toggles location from Public to Private on click | ✅ passed | 101 ms |
| `EditProfileForm` | EditProfileForm visibility toggles toggles name visibility and sends updated value on save | ✅ passed | 112 ms |
| `EditProfileForm` | EditProfileForm photo upload shows error for unsupported file type | ✅ passed | 21 ms |
| `EditProfileForm` | EditProfileForm photo upload shows error when file exceeds 2 MB | ✅ passed | 14 ms |
| `EditProfileForm` | EditProfileForm photo upload shows preview image when a valid file is selected | ✅ passed | 17 ms |
| `EditProfileForm` | EditProfileForm photo upload clears preview when Remove photo is clicked | ✅ passed | 55 ms |
| `EditProfileForm` | EditProfileForm bio displays character counter | ✅ passed | 7 ms |
| `EditProfileForm` | EditProfileForm bio updates counter as user types | ✅ passed | 55 ms |
| `EditProfileForm` | EditProfileForm bio shows validation error on submit when bio exceeds 500 chars | ✅ passed | 55 ms |
| `EditProfileForm` | EditProfileForm birth date validation shows error when birth date is in the future | ✅ passed | 57 ms |
| `EditProfileForm` | EditProfileForm birth date validation shows error when birth date is before 1900 | ✅ passed | 47 ms |
| `EditProfileForm` | EditProfileForm cancel calls onCancel when Cancel button is clicked | ✅ passed | 35 ms |
| `EditProfileForm` | EditProfileForm username validation shows error and blocks save when username is empty | ✅ passed | 44 ms |
| `EditProfileForm` | EditProfileForm username validation clears username error when user starts typing | ✅ passed | 87 ms |
| `EditProfileForm` | EditProfileForm save flow sends all profile fields to updateProfile | ✅ passed | 40 ms |
| `EditProfileForm` | EditProfileForm save flow calls uploadProfilePhoto before updateProfile when new photo selected | ✅ passed | 48 ms |
| `EditProfileForm` | EditProfileForm save flow calls removeProfilePhoto before updateProfile when photo removed | ✅ passed | 74 ms |
| `EditProfileForm` | EditProfileForm save flow does not call uploadProfilePhoto or removeProfilePhoto when photo unchanged | ✅ passed | 42 ms |
| `EditProfileForm` | EditProfileForm save flow shows success toast and calls onSave after successful save | ✅ passed | 35 ms |
| `EditProfileForm` | EditProfileForm save flow shows error toast when updateProfile fails | ✅ passed | 37 ms |
| `EditProfileForm` | EditProfileForm save flow disables Cancel during save | ✅ passed | 64 ms |
| `ActiveFilters` | ActiveFilters renders nothing when no filters are active | ✅ passed | 17 ms |
| `ActiveFilters` | ActiveFilters shows a chip for the search query | ✅ passed | 44 ms |
| `ActiveFilters` | ActiveFilters shows a combined year range chip when both yearFrom and yearTo are set | ✅ passed | 6 ms |
| `ActiveFilters` | ActiveFilters shows 'From N' chip when only yearFrom is set | ✅ passed | 7 ms |
| `ActiveFilters` | ActiveFilters shows 'To N' chip when only yearTo is set | ✅ passed | 4 ms |
| `ActiveFilters` | ActiveFilters shows a location chip | ✅ passed | 8 ms |
| `ActiveFilters` | ActiveFilters shows multiple chips simultaneously | ✅ passed | 7 ms |
| `ActiveFilters` | ActiveFilters shows a Clear all button when any filter is active | ✅ passed | 138 ms |
| `ActiveFilters` | ActiveFilters calls onRemove('q') when search chip X is clicked | ✅ passed | 57 ms |
| `ActiveFilters` | ActiveFilters calls onRemove('year_range') when combined year chip X is clicked | ✅ passed | 33 ms |
| `ActiveFilters` | ActiveFilters calls onRemove('year_from') when From chip X is clicked | ✅ passed | 28 ms |
| `ActiveFilters` | ActiveFilters calls onRemove('location') when location chip X is clicked | ✅ passed | 37 ms |
| `ActiveFilters` | ActiveFilters calls onClearAll when Clear all button is clicked | ✅ passed | 26 ms |
| `FilterPanel` | FilterPanel renders a Filters toggle button | ✅ passed | 186 ms |
| `FilterPanel` | FilterPanel shows active filter count badge when activeCount > 0 | ✅ passed | 47 ms |
| `FilterPanel` | FilterPanel panel is initially hidden | ✅ passed | 4 ms |
| `FilterPanel` | FilterPanel opens the panel when toggle button is clicked | ✅ passed | 64 ms |
| `FilterPanel` | FilterPanel closes the panel after clicking Apply | ✅ passed | 97 ms |
| `FilterPanel` | FilterPanel calls onApply with entered values when Apply is clicked | ✅ passed | 269 ms |
| `FilterPanel` | FilterPanel shows validation error when yearFrom > yearTo | ✅ passed | 183 ms |
| `FilterPanel` | FilterPanel resets form and calls onApply with empty values when Reset filters is clicked | ✅ passed | 46 ms |
| `FilterPanel` | FilterPanel initialises form fields from props on mount | ✅ passed | 27 ms |
| `FilterPanel` | FilterPanel year fields are empty on first open (placeholder visible) | ✅ passed | 22 ms |
| `FilterPanel` | FilterPanel both inputs have min=1000 and max=2030 | ✅ passed | 21 ms |
| `FilterPanel` | FilterPanel ArrowUp on empty From year sets it to 1980 | ✅ passed | 58 ms |
| `FilterPanel` | FilterPanel ArrowUp on empty To year sets it to 2026 | ✅ passed | 66 ms |
| `FilterPanel` | FilterPanel shows validation error when year is below 1000 | ✅ passed | 101 ms |
| `FilterPanel` | FilterPanel clamps typed year above 2030 to 2030 on From year field | ✅ passed | 63 ms |
| `FilterPanel` | FilterPanel clamps typed year above 2030 to 2030 on To year field | ✅ passed | 63 ms |
| `FilterPanel` | FilterPanel does not clamp years within valid range | ✅ passed | 66 ms |
| `SearchBar` | SearchBar renders a search input | ✅ passed | 169 ms |
| `SearchBar` | SearchBar shows the defaultValue in the input | ✅ passed | 20 ms |
| `SearchBar` | SearchBar shows a clear button only when input has a value | ✅ passed | 91 ms |
| `SearchBar` | SearchBar calls onSearch with empty string when clear button is clicked | ✅ passed | 35 ms |
| `SearchBar` | SearchBar syncs input value when defaultValue prop changes | ✅ passed | 42 ms |
| `SearchBar` | SearchBar debounce behaviour (fake timers) does not call onSearch immediately after input changes | ✅ passed | 36 ms |
| `SearchBar` | SearchBar debounce behaviour (fake timers) calls onSearch after the 300 ms debounce window | ✅ passed | 18 ms |
| `SearchBar` | SearchBar debounce behaviour (fake timers) does not call onSearch on initial mount | ✅ passed | 4 ms |
| `SearchBar` | SearchBar debounce behaviour (fake timers) calls onSearch with the latest value after the user pauses typing | ✅ passed | 13 ms |
| `SearchFilter` | SearchFilter renders search bar and filters button | ✅ passed | 224 ms |
| `SearchFilter` | SearchFilter does not show active filters section when no filters are set | ✅ passed | 13 ms |
| `SearchFilter` | SearchFilter pre-populates search input from URL param q | ✅ passed | 30 ms |
| `SearchFilter` | SearchFilter pre-shows active filter chips from URL params | ✅ passed | 10 ms |
| `SearchFilter` | SearchFilter pre-shows search chip from URL param q | ✅ passed | 9 ms |
| `SearchFilter` | SearchFilter removing a chip removes it from the active filters | ✅ passed | 109 ms |
| `SearchFilter` | SearchFilter Clear all removes all active filters | ✅ passed | 65 ms |
| `SearchFilter` | SearchFilter shows year range chip after applying year filters via panel | ✅ passed | 213 ms |
| `SearchFilter` | SearchFilter shows location chip after applying location filter via panel | ✅ passed | 118 ms |
| `SearchFilter` | SearchFilter shows filter count badge on the Filters button when filters are active | ✅ passed | 18 ms |
| `SearchFilter` | SearchFilter removing the year range chip removes it and clears search input value updates | ✅ passed | 39 ms |
| `MapPicker` | MapPicker renders the map container | ✅ passed | 27 ms |
| `MapPicker` | MapPicker does not show marker when value is null | ✅ passed | 5 ms |
| `MapPicker` | MapPicker shows marker when value is provided | ✅ passed | 5 ms |
| `MapPicker` | MapPicker displays coordinates when value is provided | ✅ passed | 8 ms |
| `MapPicker` | MapPicker shows instruction text when no location selected | ✅ passed | 4 ms |
| `MapPicker` | MapPicker calls onChange when map is clicked | ✅ passed | 4 ms |
| `StoryCard` | truncateAtWord returns the original text when within the limit | ✅ passed | 1 ms |
| `StoryCard` | truncateAtWord truncates at a word boundary and appends ellipsis | ✅ passed | 0 ms |
| `StoryCard` | truncateAtWord does not cut mid-word when a space exists before the limit | ✅ passed | 0 ms |
| `StoryCard` | truncateAtWord hard-cuts a single long word with no spaces | ✅ passed | 0 ms |
| `StoryCard` | formatTimePeriod formats exact_year | ✅ passed | 0 ms |
| `StoryCard` | formatTimePeriod formats approximate_year with c. prefix | ✅ passed | 0 ms |
| `StoryCard` | formatTimePeriod formats decade | ✅ passed | 0 ms |
| `StoryCard` | formatTimePeriod formats year_range | ✅ passed | 0 ms |
| `StoryCard` | formatTimePeriod returns empty string for unknown time_type | ✅ passed | 0 ms |
| `StoryCard` | StoryCard renders the story title | ✅ passed | 41 ms |
| `StoryCard` | StoryCard renders the location name | ✅ passed | 7 ms |
| `StoryCard` | StoryCard renders the formatted time period | ✅ passed | 9 ms |
| `StoryCard` | StoryCard renders preview_text with a trailing ellipsis | ✅ passed | 12 ms |
| `StoryCard` | StoryCard renders nothing for preview when preview_text is absent | ✅ passed | 7 ms |
| `StoryCard` | StoryCard renders the contributor name | ✅ passed | 11 ms |
| `StoryCard` | StoryCard does not render contributor name when absent | ✅ passed | 5 ms |
| `StoryCard` | StoryCard card link points to /stories/:id | ✅ passed | 129 ms |
| `StoryCard` | StoryCard renders year_range time period | ✅ passed | 15 ms |
| `StoryCard` | StoryCard renders approximate_year time period | ✅ passed | 7 ms |
| `StoryCard` | StoryCard renders decade time period | ✅ passed | 10 ms |
| `StoryCard` | StoryCard renders heart as not liked by default | ✅ passed | 5 ms |
| `StoryCard` | StoryCard renders heart as liked when user_has_liked is true | ✅ passed | 5 ms |
| `StructuredData` | StructuredData renders a <script type='application/ld+json'> tag | ✅ passed | 27 ms |
| `StructuredData` | StructuredData returns null when neither story nor user is provided | ✅ passed | 1 ms |
| `StructuredData` | StructuredData escapes </script> sequences in user-supplied content | ✅ passed | 3 ms |
| `StructuredData` | StructuredData story mapping includes author.name when contributor_name is present | ✅ passed | 3 ms |
| `StructuredData` | StructuredData story mapping omits author entirely when contributor_name is null (anonymous story) | ✅ passed | 2 ms |
| `StructuredData` | StructuredData story mapping does not emit image/audio/video keys when there are no media items | ✅ passed | 3 ms |
| `StructuredData` | StructuredData story mapping does not emit keywords when tags are absent or empty | ✅ passed | 6 ms |
| `StructuredData` | StructuredData story mapping emits keywords when tags are provided | ✅ passed | 2 ms |
| `StructuredData` | StructuredData story mapping splits mixed media items into image/audio/video arrays | ✅ passed | 2 ms |
| `StructuredData` | StructuredData story mapping temporal coverage derivation exact_year yields the year as a string | ✅ passed | 3 ms |
| `StructuredData` | StructuredData story mapping temporal coverage derivation approximate_year yields the year as a string | ✅ passed | 2 ms |
| `StructuredData` | StructuredData story mapping temporal coverage derivation decade yields start/end of the decade | ✅ passed | 2 ms |
| `StructuredData` | StructuredData story mapping temporal coverage derivation year_range yields start/end | ✅ passed | 1 ms |
| `StructuredData` | StructuredData story mapping temporal coverage derivation prefers temporal_coverage_iso8601 from the API over derivation | ✅ passed | 3 ms |
| `StructuredData` | StructuredData user mapping emits Person with name and the canonical @id | ✅ passed | 1 ms |
| `StructuredData` | StructuredData user mapping omits name when username is null (privacy) | ✅ passed | 1 ms |
| `TagChip` | TagChip renders the tag name | ✅ passed | 46 ms |
| `TagChip` | TagChip renders as a link to /tags/:slug when no onRemove | ✅ passed | 130 ms |
| `TagChip` | TagChip renders a remove button when onRemove is provided | ✅ passed | 29 ms |
| `TagChip` | TagChip calls onRemove with the tag when X is clicked | ✅ passed | 46 ms |
| `TagInput` | toSlug lowercases text | ✅ passed | 1 ms |
| `TagInput` | toSlug replaces spaces with hyphens | ✅ passed | 0 ms |
| `TagInput` | toSlug removes non-alphanumeric characters | ✅ passed | 0 ms |
| `TagInput` | toSlug collapses multiple hyphens | ✅ passed | 0 ms |
| `TagInput` | toSlug strips leading/trailing hyphens | ✅ passed | 0 ms |
| `TagInput` | getTagColorClass returns a non-empty class string | ✅ passed | 0 ms |
| `TagInput` | getTagColorClass returns the same color for the same tag name | ✅ passed | 0 ms |
| `TagInput` | TagInput renders the Add tag button when fewer than 3 tags are selected | ✅ passed | 164 ms |
| `TagInput` | TagInput hides the Add tag button when 3 tags are selected | ✅ passed | 58 ms |
| `TagInput` | TagInput opens the panel and focuses the search input when Add tag is clicked | ✅ passed | 67 ms |
| `TagInput` | TagInput fetches all tags immediately when the panel opens | ✅ passed | 63 ms |
| `TagInput` | TagInput filters the list as the user types | ✅ passed | 407 ms |
| `TagInput` | TagInput calls onChange with the selected tag when an option is clicked | ✅ passed | 57 ms |
| `TagInput` | TagInput shows a Create option for text with no exact match | ✅ passed | 87 ms |
| `TagInput` | TagInput auto-formats to slug and calls createOrGetTag when Create is clicked | ✅ passed | 103 ms |
| `TagInput` | TagInput closes the panel after the 3rd tag is added | ✅ passed | 70 ms |
| `TagInput` | TagInput renders selected tags as chips with a remove button | ✅ passed | 16 ms |
| `TagInput` | TagInput calls onChange without the removed tag when X is clicked | ✅ passed | 26 ms |
| `TagInput` | TagInput excludes already-selected tags from the suggestion list | ✅ passed | 34 ms |
| `StoryDetailMap` | StoryDetailMap renders the map container | ✅ passed | 34 ms |
| `StoryDetailMap` | StoryDetailMap centers the map on the provided coordinates | ✅ passed | 4 ms |
| `StoryDetailMap` | StoryDetailMap renders a marker at the provided coordinates | ✅ passed | 2 ms |
| `StoryDetailMap` | StoryDetailMap uses zoom level 14 | ✅ passed | 5 ms |
| `EmptyState` | EmptyState renders with default props | ✅ passed | 68 ms |
| `EmptyState` | EmptyState displays a custom title | ✅ passed | 6 ms |
| `EmptyState` | EmptyState displays a custom message | ✅ passed | 4 ms |
| `EmptyState` | EmptyState does not render CTA button when actionLabel/onAction are not provided | ✅ passed | 11 ms |
| `EmptyState` | EmptyState renders CTA button when actionLabel and onAction are provided | ✅ passed | 132 ms |
| `EmptyState` | EmptyState calls onAction when CTA button is clicked | ✅ passed | 49 ms |
| `EmptyState` | EmptyState accepts a custom icon component | ✅ passed | 3 ms |
| `EmptyState` | EmptyState does not render CTA if only actionLabel is given without onAction | ✅ passed | 2 ms |
| `ErrorState` | ErrorState renders with default props | ✅ passed | 144 ms |
| `ErrorState` | ErrorState displays a custom title | ✅ passed | 4 ms |
| `ErrorState` | ErrorState displays a custom message | ✅ passed | 2 ms |
| `ErrorState` | ErrorState does not render retry button when onRetry is not provided | ✅ passed | 3 ms |
| `ErrorState` | ErrorState renders retry button when onRetry is provided | ✅ passed | 24 ms |
| `ErrorState` | ErrorState calls onRetry when retry button is clicked | ✅ passed | 44 ms |
| `ErrorState` | ErrorState displays a custom retry label | ✅ passed | 16 ms |
| `ErrorState` | ErrorState has role=alert for accessibility | ✅ passed | 16 ms |
| `LoadingSkeleton` | Skeleton renders without crashing | ✅ passed | 36 ms |
| `LoadingSkeleton` | Skeleton has animate-pulse class | ✅ passed | 3 ms |
| `LoadingSkeleton` | Skeleton merges custom className | ✅ passed | 2 ms |
| `LoadingSkeleton` | SkeletonCard renders multiple skeleton blocks | ✅ passed | 4 ms |
| `LoadingSkeleton` | SkeletonPage renders without crashing | ✅ passed | 7 ms |
| `LoadingSpinner` | LoadingSpinner renders with default props | ✅ passed | 157 ms |
| `LoadingSpinner` | LoadingSpinner displays a custom message | ✅ passed | 5 ms |
| `LoadingSpinner` | LoadingSpinner renders screen-reader text when no message is provided | ✅ passed | 2 ms |
| `LoadingSpinner` | LoadingSpinner applies fullPage class when fullPage prop is true | ✅ passed | 2 ms |
| `LoadingSpinner` | LoadingSpinner does not apply fullPage class by default | ✅ passed | 1 ms |
| `LoadingSpinner` | LoadingSpinner merges custom className | ✅ passed | 1 ms |
| `Toaster` | Toaster renders nothing when there are no toasts | ✅ passed | 24 ms |
| `Toaster` | Toaster shows a success toast | ✅ passed | 193 ms |
| `Toaster` | Toaster shows an error toast | ✅ passed | 44 ms |
| `Toaster` | Toaster shows an info toast | ✅ passed | 33 ms |
| `Toaster` | Toaster dismisses a toast when the dismiss button is clicked | ✅ passed | 70 ms |
| `Toaster` | Toaster auto-dismisses after the specified duration | ✅ passed | 23 ms |
| `Toaster` | useToast throws when used outside ToastProvider | ✅ passed | 5 ms |

</details>

