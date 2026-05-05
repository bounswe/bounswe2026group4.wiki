# Frontend Generated Unit Test Reports

_Auto-generated: 2026-05-05 15:45 UTC — [CI run](https://github.com/bounswe/bounswe2026group4/actions/runs/25386436339)_

**[📄 View full HTML report](https://htmlpreview.github.io/?https://raw.githubusercontent.com/wiki/bounswe/bounswe2026group4/Frontend-Generated-Unit-Test-Reports.html)**

---

**✅ All passed** &nbsp;·&nbsp; 662 passed &nbsp;·&nbsp; 0 failed &nbsp;·&nbsp; 0 skipped &nbsp;·&nbsp; 662 total &nbsp;·&nbsp; 59.16 s

<details>
<summary>Full test list</summary>

| Suite | Test | Status | Duration |
|-------|------|--------|----------|
| `ProtectedRoute` | ProtectedRoute renders children when authenticated | ✅ passed | 44 ms |
| `ProtectedRoute` | ProtectedRoute redirects to /login when unauthenticated | ✅ passed | 9 ms |
| `ProtectedRoute` | ProtectedRoute redirects to /login with from state preserving the original path | ✅ passed | 6 ms |
| `AuthContext` | AuthContext starts unauthenticated with no user | ✅ passed | 44 ms |
| `AuthContext` | AuthContext restores user from localStorage on mount | ✅ passed | 6 ms |
| `AuthContext` | AuthContext login updates user and authentication state | ✅ passed | 158 ms |
| `AuthContext` | AuthContext logout clears auth state and tokens | ✅ passed | 68 ms |
| `AuthContext` | AuthContext login stores user in localStorage | ✅ passed | 53 ms |
| `AuthContext` | AuthContext logout removes user from localStorage | ✅ passed | 81 ms |
| `AuthContext` | AuthContext login failure keeps isAuthenticated false and user null | ✅ passed | 22 ms |
| `AuthContext` | AuthContext clears user when auth:logout event is dispatched | ✅ passed | 36 ms |
| `useAuth` | useAuth throws when used outside AuthProvider | ✅ passed | 15 ms |
| `useAuth` | useAuth returns context value when used inside provider | ✅ passed | 3 ms |
| `useFilterState` | useFilterState returns default values when URL has no params | ✅ passed | 21 ms |
| `useFilterState` | useFilterState parses URL params correctly | ✅ passed | 3 ms |
| `useFilterState` | useFilterState setFilters updates URL params | ✅ passed | 11 ms |
| `useFilterState` | useFilterState setFilters resets page to 1 when non-page params change | ✅ passed | 4 ms |
| `useFilterState` | useFilterState setFilters does NOT reset page when only page changes | ✅ passed | 3 ms |
| `useFilterState` | useFilterState removeFilter removes a single param and resets page | ✅ passed | 8 ms |
| `useFilterState` | useFilterState clearAll removes all params | ✅ passed | 3 ms |
| `useFilterState` | useFilterState setFilters removes param when value is empty string | ✅ passed | 3 ms |
| `useFilterState` | useFilterState hasActiveFilters is true when any filter param is set | ✅ passed | 2 ms |
| `api` | api service attaches Authorization header when access token exists | ✅ passed | 15 ms |
| `api` | api service does not attach Authorization header when no token exists | ✅ passed | 1 ms |
| `api` | api service clears tokens and navigates to /login on 401 when no refresh token | ✅ passed | 9 ms |
| `api` | api service does not crash when navigationRef.navigate is null on 401 | ✅ passed | 2 ms |
| `api` | api service refreshes token and retries original request on 401 | ✅ passed | 2 ms |
| `api` | api service clears tokens and redirects when refresh fails | ✅ passed | 3 ms |
| `api` | api service does not attempt refresh for auth endpoints | ✅ passed | 2 ms |
| `api` | api service does not retry infinitely if retried request also returns 401 | ✅ passed | 2 ms |
| `api` | api service only makes one refresh request for concurrent 401s | ✅ passed | 1 ms |
| `authService` | authService login calls API and stores tokens via tokenStore | ✅ passed | 7 ms |
| `authService` | authService login does not store tokens on failure | ✅ passed | 2 ms |
| `authService` | authService register calls register endpoint and returns data | ✅ passed | 0 ms |
| `authService` | authService verifyEmail posts to /auth/verify-email/ with email and code | ✅ passed | 0 ms |
| `authService` | authService verifyEmail propagates network errors | ✅ passed | 0 ms |
| `authService` | authService verifyEmail propagates server errors with response | ✅ passed | 1 ms |
| `authService` | authService resendVerificationCode posts to /auth/resend-verification/ with email | ✅ passed | 0 ms |
| `authService` | authService resendVerificationCode propagates network errors | ✅ passed | 0 ms |
| `authService` | authService resendVerificationCode propagates server errors with response | ✅ passed | 0 ms |
| `authService` | authService logout calls API with refresh token and clears tokenStore | ✅ passed | 0 ms |
| `authService` | authService logout always resolves even if API call fails | ✅ passed | 0 ms |
| `authService` | authService logout clears tokenStore even when API fails | ✅ passed | 0 ms |
| `authService` | authService forgotPassword posts email to /auth/password-reset/ | ✅ passed | 0 ms |
| `authService` | authService resetPassword posts token and new_password fields to /auth/password-reset/confirm/ | ✅ passed | 0 ms |
| `followService` | followService followUser POSTs to /users/<id>/follow/ and returns response data | ✅ passed | 7 ms |
| `followService` | followService followUser propagates API errors | ✅ passed | 2 ms |
| `followService` | followService unfollowUser DELETEs /users/<id>/follow/ | ✅ passed | 0 ms |
| `followService` | followService unfollowUser propagates API errors | ✅ passed | 0 ms |
| `followService` | followService getFollowers GETs /users/<id>/followers/ with default pagination | ✅ passed | 1 ms |
| `followService` | followService getFollowers passes custom page and pageSize | ✅ passed | 0 ms |
| `followService` | followService getFollowers propagates API errors | ✅ passed | 0 ms |
| `followService` | followService getFollowing GETs /users/<id>/following/ with default pagination | ✅ passed | 0 ms |
| `followService` | followService getFollowing passes custom page and pageSize | ✅ passed | 0 ms |
| `followService` | followService getFollowing propagates API errors | ✅ passed | 0 ms |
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
| `userService` | userService getPublicProfile calls GET /users/<id>/ and returns data | ✅ passed | 4 ms |
| `userService` | userService getPublicProfile propagates API errors | ✅ passed | 2 ms |
| `userService` | userService getProfile (alias) is the same function as getPublicProfile | ✅ passed | 0 ms |
| `userService` | userService getOwnProfile calls GET /users/me/ and returns the unwrapped user object | ✅ passed | 0 ms |
| `userService` | userService updateProfile sends PATCH /users/me/ with only user fields when no profile fields given | ✅ passed | 1 ms |
| `userService` | userService updateProfile nests profile fields under 'profile' key | ✅ passed | 0 ms |
| `userService` | userService updateProfile omits 'profile' key when profileFields is empty | ✅ passed | 1 ms |
| `userService` | userService updateProfile returns response data | ✅ passed | 0 ms |
| `userService` | userService updateProfile propagates API errors | ✅ passed | 0 ms |
| `userService` | userService uploadProfilePhoto sends POST /users/me/photo/ as multipart with correct field name | ✅ passed | 2 ms |
| `userService` | userService uploadProfilePhoto propagates API errors | ✅ passed | 0 ms |
| `userService` | userService removeProfilePhoto sends DELETE /users/me/photo/ | ✅ passed | 0 ms |
| `userService` | userService removeProfilePhoto propagates API errors | ✅ passed | 0 ms |
| `FeedPage` | FeedPage shows loading skeletons while fetching | ✅ passed | 97 ms |
| `FeedPage` | FeedPage renders story cards after successful fetch | ✅ passed | 69 ms |
| `FeedPage` | FeedPage shows empty state when results are empty | ✅ passed | 32 ms |
| `FeedPage` | FeedPage shows 'no results' empty state when filters are active and results are empty | ✅ passed | 35 ms |
| `FeedPage` | FeedPage shows error state when API throws | ✅ passed | 180 ms |
| `FeedPage` | FeedPage retry button calls service again after error | ✅ passed | 146 ms |
| `FeedPage` | FeedPage shows pagination controls when stories are present | ✅ passed | 107 ms |
| `FeedPage` | FeedPage previous button is disabled on page 1 | ✅ passed | 107 ms |
| `FeedPage` | FeedPage next button is disabled when next is null | ✅ passed | 91 ms |
| `FeedPage` | FeedPage next button is enabled when next is not null | ✅ passed | 78 ms |
| `FeedPage` | FeedPage clicking next button fetches page 2 | ✅ passed | 132 ms |
| `FeedPage` | FeedPage clicking previous button fetches previous page | ✅ passed | 204 ms |
| `FeedPage` | FeedPage displays current page and total pages | ✅ passed | 41 ms |
| `FeedPage` | FeedPage shows both sort options with 'Most Recent' active by default | ✅ passed | 36 ms |
| `FeedPage` | FeedPage clicking 'Most Popular' fetches with sort_by=popular | ✅ passed | 88 ms |
| `FeedPage` | FeedPage shows 'Most Popular' as active when sort_by=popular is in URL | ✅ passed | 33 ms |
| `FeedPage` | FeedPage calls getStories with sort_by=popular from URL | ✅ passed | 17 ms |
| `FeedPage` | FeedPage clicking 'Most Recent' when on popular switches back and re-fetches | ✅ passed | 79 ms |
| `FeedPage` | FeedPage switching sort resets page to 1 | ✅ passed | 85 ms |
| `FeedPage` | FeedPage renders the page heading | ✅ passed | 21 ms |
| `FeedPage` | FeedPage each story card is a link to /stories/:id | ✅ passed | 52 ms |
| `FeedPage` | FeedPage renders the search bar | ✅ passed | 28 ms |
| `FeedPage` | FeedPage calls getStories with q param from URL | ✅ passed | 17 ms |
| `FeedPage` | FeedPage calls getStories with year filter params from URL | ✅ passed | 24 ms |
| `FeedPage` | FeedPage shows result count when filters are active and stories exist | ✅ passed | 37 ms |
| `ForgotPasswordPage` | ForgotPasswordPage renders form fields | ✅ passed | 284 ms |
| `ForgotPasswordPage` | ForgotPasswordPage shows error when email is empty | ✅ passed | 87 ms |
| `ForgotPasswordPage` | ForgotPasswordPage shows error for invalid email format | ✅ passed | 211 ms |
| `ForgotPasswordPage` | ForgotPasswordPage calls forgotPassword with email on valid submit | ✅ passed | 206 ms |
| `ForgotPasswordPage` | ForgotPasswordPage shows generic confirmation that does not reveal account existence | ✅ passed | 182 ms |
| `ForgotPasswordPage` | ForgotPasswordPage shows loading state during submission | ✅ passed | 177 ms |
| `ForgotPasswordPage` | ForgotPasswordPage shows API error from response | ✅ passed | 177 ms |
| `ForgotPasswordPage` | ForgotPasswordPage shows backend field error for email | ✅ passed | 152 ms |
| `LoginPage` | LoginPage renders login form correctly | ✅ passed | 258 ms |
| `LoginPage` | LoginPage shows validation error for empty email | ✅ passed | 101 ms |
| `LoginPage` | LoginPage shows validation error for empty password | ✅ passed | 238 ms |
| `LoginPage` | LoginPage does not submit when email format is invalid | ✅ passed | 262 ms |
| `LoginPage` | LoginPage submits form with valid credentials via auth context | ✅ passed | 256 ms |
| `LoginPage` | LoginPage shows loading state during submission | ✅ passed | 262 ms |
| `LoginPage` | LoginPage shows API error message on login failure | ✅ passed | 262 ms |
| `LoginPage` | LoginPage toggles password visibility | ✅ passed | 41 ms |
| `LoginPage` | LoginPage navigates to home on successful login | ✅ passed | 234 ms |
| `LoginPage` | LoginPage displays API error with role='alert' for accessibility | ✅ passed | 243 ms |
| `LoginPage` | LoginPage navigates to redirect path from location state after login | ✅ passed | 217 ms |
| `LoginPage` | LoginPage has link to registration page | ✅ passed | 35 ms |
| `LoginPage` | LoginPage has link to forgot password page | ✅ passed | 28 ms |
| `LoginPage` | LoginPage shows contextual message when redirected from submit-story | ✅ passed | 8 ms |
| `LoginPage` | LoginPage navigates to /submit-story after login when redirected from submit-story | ✅ passed | 223 ms |
| `LoginPage` | LoginPage shows success toast on successful login | ✅ passed | 215 ms |
| `LoginPage` | LoginPage shows error.response.data.detail when message is absent | ✅ passed | 218 ms |
| `LoginPage` | LoginPage shows hardcoded fallback when no response data is available | ✅ passed | 199 ms |
| `LoginPage` | LoginPage redirects away from login page when already authenticated | ✅ passed | 4 ms |
| `MapPage` | MapPage renders the map container | ✅ passed | 67 ms |
| `MapPage` | MapPage shows loading state while fetching | ✅ passed | 10 ms |
| `MapPage` | MapPage renders markers after successful fetch | ✅ passed | 23 ms |
| `MapPage` | MapPage shows error alert when API fails | ✅ passed | 121 ms |
| `MapPage` | MapPage retry button refetches after error | ✅ passed | 152 ms |
| `MapPage` | MapPage shows no markers when API returns an empty FeatureCollection | ✅ passed | 8 ms |
| `MapPage` | MapPage search status indicator shows story count when filters are active and results exist | ✅ passed | 27 ms |
| `MapPage` | MapPage search status indicator shows singular 'story' when exactly one result exists | ✅ passed | 23 ms |
| `MapPage` | MapPage search status indicator shows empty message when filters are active but no results exist | ✅ passed | 18 ms |
| `MapPage` | MapPage search status indicator shows cap notice when totalCount exceeds 100 with q filter | ✅ passed | 53 ms |
| `MapPage` | MapPage search status indicator does not show indicator while loading | ✅ passed | 11 ms |
| `MapPage` | MapPage search status indicator does not show indicator when no filters are active | ✅ passed | 11 ms |
| `NotFoundPage` | NotFoundPage renders the 404 heading | ✅ passed | 198 ms |
| `NotFoundPage` | NotFoundPage renders a friendly message | ✅ passed | 39 ms |
| `NotFoundPage` | NotFoundPage renders a description paragraph | ✅ passed | 11 ms |
| `NotFoundPage` | NotFoundPage renders a link back to home | ✅ passed | 49 ms |
| `NotFoundPage` | NotFoundPage navigates to home when the link is clicked | ✅ passed | 55 ms |
| `ProfileCompletionPage` | ProfileCompletionPage renders all form fields | ✅ passed | 314 ms |
| `ProfileCompletionPage` | ProfileCompletionPage renders all privacy toggles | ✅ passed | 56 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows the page title and description | ✅ passed | 30 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows errors when required fields are empty on submit | ✅ passed | 100 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows error when name is empty | ✅ passed | 223 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows error when surname is empty | ✅ passed | 245 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows error when location exceeds 255 characters | ✅ passed | 2.61 s |
| `ProfileCompletionPage` | ProfileCompletionPage accepts a valid birth date | ✅ passed | 267 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows error when a non-image file is uploaded | ✅ passed | 30 ms |
| `ProfileCompletionPage` | ProfileCompletionPage accepts a valid image file upload | ✅ passed | 62 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows photo preview after valid image upload | ✅ passed | 52 ms |
| `ProfileCompletionPage` | ProfileCompletionPage remove photo button is not shown before a photo is selected | ✅ passed | 39 ms |
| `ProfileCompletionPage` | ProfileCompletionPage remove photo button appears after a photo is selected | ✅ passed | 64 ms |
| `ProfileCompletionPage` | ProfileCompletionPage clicking remove photo clears the preview, filename, and remove button | ✅ passed | 175 ms |
| `ProfileCompletionPage` | ProfileCompletionPage submits without a photo after removing the selected file | ✅ passed | 337 ms |
| `ProfileCompletionPage` | ProfileCompletionPage calls updateCurrentUser with required fields only | ✅ passed | 274 ms |
| `ProfileCompletionPage` | ProfileCompletionPage navigates to home after successful submission with no 'from' state | ✅ passed | 242 ms |
| `ProfileCompletionPage` | ProfileCompletionPage navigates to original destination after successful submission when 'from' state exists | ✅ passed | 276 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows success toast on profile completion | ✅ passed | 225 ms |
| `ProfileCompletionPage` | ProfileCompletionPage includes optional fields when provided | ✅ passed | 417 ms |
| `ProfileCompletionPage` | ProfileCompletionPage includes profile photo in payload when a valid image is uploaded | ✅ passed | 194 ms |
| `ProfileCompletionPage` | ProfileCompletionPage sends is_name_public in profile payload | ✅ passed | 233 ms |
| `ProfileCompletionPage` | ProfileCompletionPage sends is_username_public in userFields payload | ✅ passed | 209 ms |
| `ProfileCompletionPage` | ProfileCompletionPage sends is_location_public in profile payload when toggled off | ✅ passed | 209 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows generic API error on failure | ✅ passed | 180 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows backend field errors for profile fields | ✅ passed | 159 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows loading state and disables button during submission | ✅ passed | 176 ms |
| `ProfileCompletionPage` | ProfileCompletionPage clears name error when user starts typing | ✅ passed | 82 ms |
| `ProfileCompletionPage` | ProfileCompletionPage clears surname error when user starts typing | ✅ passed | 83 ms |
| `ProfileCompletionPage` | ProfileCompletionPage skip link points to home when no 'from' state | ✅ passed | 22 ms |
| `ProfileCompletionPage` | ProfileCompletionPage skip link points to original destination when 'from' state exists | ✅ passed | 25 ms |
| `ProfilePage` | ProfilePage shows loading skeleton while fetching | ✅ passed | 66 ms |
| `ProfilePage` | ProfilePage displays user info after successful fetch | ✅ passed | 95 ms |
| `ProfilePage` | ProfilePage shows story listing coming soon message | ✅ passed | 26 ms |
| `ProfilePage` | ProfilePage shows error state on API failure | ✅ passed | 233 ms |
| `ProfilePage` | ProfilePage retry button re-fetches data after error | ✅ passed | 123 ms |
| `ProfilePage` | ProfilePage displays story count matching published_story_count | ✅ passed | 19 ms |
| `ProfilePage` | ProfilePage displays singular 'story' when published_story_count is 1 | ✅ passed | 34 ms |
| `ProfilePage` | ProfilePage hides bio when not present | ✅ passed | 26 ms |
| `ProfilePage` | ProfilePage hides total_points when zero | ✅ passed | 33 ms |
| `ProfilePage` | ProfilePage follow integration does NOT render the follow button on the user's own profile | ✅ passed | 46 ms |
| `ProfilePage` | ProfilePage follow integration renders the follow button on someone else's profile with initial state | ✅ passed | 21 ms |
| `ProfilePage` | ProfilePage follow integration displays follower and following counts from the profile payload | ✅ passed | 83 ms |
| `ProfilePage` | ProfilePage follow integration uses singular 'follower' when count is 1 | ✅ passed | 88 ms |
| `ProfilePage` | ProfilePage follow integration opens the followers sheet when the followers count is clicked | ✅ passed | 71 ms |
| `ProfilePage` | ProfilePage follow integration opens the following sheet when the following count is clicked | ✅ passed | 71 ms |
| `ProfilePage` | ProfilePage follow integration optimistically updates the follower count when follow toggles | ✅ passed | 68 ms |
| `ProfilePage` | ProfilePage follow integration defaults follower/following counts to zero when missing from payload | ✅ passed | 47 ms |
| `ProfilePage` | ProfilePage edit profile shows Edit Profile button on own profile | ✅ passed | 39 ms |
| `ProfilePage` | ProfilePage edit profile does NOT show Edit Profile button on another user's profile | ✅ passed | 36 ms |
| `ProfilePage` | ProfilePage edit profile renders EditProfileForm when Edit Profile is clicked | ✅ passed | 84 ms |
| `ProfilePage` | ProfilePage edit profile hides EditProfileForm, re-fetches public and own profile when onSave is called | ✅ passed | 99 ms |
| `ProfilePage` | ProfilePage edit profile hides EditProfileForm without re-fetching when onCancel is called | ✅ passed | 120 ms |
| `ProfilePage` | ProfilePage public profile fields renders profile photo when profile_photo is present | ✅ passed | 16 ms |
| `ProfilePage` | ProfilePage public profile fields renders first and last name when present | ✅ passed | 18 ms |
| `ProfilePage` | ProfilePage public profile fields renders full birth date when birth_date is present | ✅ passed | 22 ms |
| `ProfilePage` | ProfilePage public profile fields falls back to birth_year when only birth_year is present | ✅ passed | 13 ms |
| `ProfilePage` | ProfilePage public profile fields does not render birth info when both absent | ✅ passed | 15 ms |
| `ProfilePage` | ProfilePage own profile — birthday fallback when ownProfileData.birth_date is null falls back to profile.birth_year when own profile has no birth_date set but public | ✅ passed | 19 ms |
| `ProfilePage` | ProfilePage own profile — private field visibility shows private location on own profile | ✅ passed | 31 ms |
| `ProfilePage` | ProfilePage own profile — private field visibility shows Private badge next to private location | ✅ passed | 31 ms |
| `ProfilePage` | ProfilePage own profile — private field visibility shows private bio on own profile | ✅ passed | 40 ms |
| `ProfilePage` | ProfilePage own profile — private field visibility shows private birth date on own profile | ✅ passed | 29 ms |
| `ProfilePage` | ProfilePage own profile — private field visibility shows private name on own profile with Private badge | ✅ passed | 38 ms |
| `ProfilePage` | ProfilePage own profile — private field visibility does NOT show private fields on another user's profile | ✅ passed | 22 ms |
| `RegisterPage` | RegisterPage renders registration form with all required fields | ✅ passed | 291 ms |
| `RegisterPage` | RegisterPage shows error when username is empty | ✅ passed | 578 ms |
| `RegisterPage` | RegisterPage shows error when email is empty | ✅ passed | 401 ms |
| `RegisterPage` | RegisterPage shows error for invalid email format | ✅ passed | 503 ms |
| `RegisterPage` | RegisterPage shows error when password is empty | ✅ passed | 422 ms |
| `RegisterPage` | RegisterPage shows error when password is too short | ✅ passed | 428 ms |
| `RegisterPage` | RegisterPage shows error when password lacks uppercase letter | ✅ passed | 522 ms |
| `RegisterPage` | RegisterPage shows error when password lacks lowercase letter | ✅ passed | 508 ms |
| `RegisterPage` | RegisterPage shows error when password lacks a number | ✅ passed | 505 ms |
| `RegisterPage` | RegisterPage shows error when confirm password is empty | ✅ passed | 377 ms |
| `RegisterPage` | RegisterPage shows error when passwords do not match | ✅ passed | 484 ms |
| `RegisterPage` | RegisterPage calls register with correct arguments on valid submission | ✅ passed | 468 ms |
| `RegisterPage` | RegisterPage navigates to /verify-email after successful registration | ✅ passed | 495 ms |
| `RegisterPage` | RegisterPage passes the original destination in state when navigating to /verify-email | ✅ passed | 442 ms |
| `RegisterPage` | RegisterPage preserves URL search params in state when navigating to /verify-email | ✅ passed | 450 ms |
| `RegisterPage` | RegisterPage shows verification toast after successful registration | ✅ passed | 397 ms |
| `RegisterPage` | RegisterPage shows loading state and disables button during submission | ✅ passed | 422 ms |
| `RegisterPage` | RegisterPage shows generic API error on failure | ✅ passed | 357 ms |
| `RegisterPage` | RegisterPage shows API error with role='alert' for accessibility | ✅ passed | 424 ms |
| `RegisterPage` | RegisterPage displays backend field error for duplicate email | ✅ passed | 513 ms |
| `RegisterPage` | RegisterPage displays backend field error for duplicate username | ✅ passed | 358 ms |
| `RegisterPage` | RegisterPage clears field error when user starts typing in that field | ✅ passed | 78 ms |
| `RegisterPage` | RegisterPage toggles password visibility | ✅ passed | 57 ms |
| `RegisterPage` | RegisterPage toggles confirm password visibility | ✅ passed | 37 ms |
| `RegisterPage` | RegisterPage has a link to the login page | ✅ passed | 22 ms |
| `ResetPasswordPage` | ResetPasswordPage shows missing-token state when token path param is absent | ✅ passed | 256 ms |
| `ResetPasswordPage` | ResetPasswordPage renders form when token is present | ✅ passed | 91 ms |
| `ResetPasswordPage` | ResetPasswordPage shows error when password is empty | ✅ passed | 110 ms |
| `ResetPasswordPage` | ResetPasswordPage validates password strength rules | ✅ passed | 278 ms |
| `ResetPasswordPage` | ResetPasswordPage shows error when passwords do not match | ✅ passed | 341 ms |
| `ResetPasswordPage` | ResetPasswordPage calls resetPassword with token, password, confirmation on valid submit | ✅ passed | 249 ms |
| `ResetPasswordPage` | ResetPasswordPage navigates to /login and shows success toast on success | ✅ passed | 281 ms |
| `ResetPasswordPage` | ResetPasswordPage shows expired-token state with link to forgot-password on token error | ✅ passed | 220 ms |
| `ResetPasswordPage` | ResetPasswordPage shows backend new_password field error | ✅ passed | 215 ms |
| `ResetPasswordPage` | ResetPasswordPage shows loading state during submission | ✅ passed | 260 ms |
| `StoryDetailPage` | StoryDetailPage shows loading skeleton while fetching | ✅ passed | 68 ms |
| `StoryDetailPage` | StoryDetailPage renders story title after successful fetch | ✅ passed | 363 ms |
| `StoryDetailPage` | StoryDetailPage renders location name | ✅ passed | 26 ms |
| `StoryDetailPage` | StoryDetailPage renders formatted time period | ✅ passed | 23 ms |
| `StoryDetailPage` | StoryDetailPage renders submitted date with 'Date added' label | ✅ passed | 23 ms |
| `StoryDetailPage` | StoryDetailPage renders each narrative paragraph separately | ✅ passed | 25 ms |
| `StoryDetailPage` | StoryDetailPage shows not-found state on 404 response | ✅ passed | 25 ms |
| `StoryDetailPage` | StoryDetailPage shows error state on non-404 API failure | ✅ passed | 43 ms |
| `StoryDetailPage` | StoryDetailPage shows API error detail message when provided | ✅ passed | 23 ms |
| `StoryDetailPage` | StoryDetailPage retry button re-fetches the story after error | ✅ passed | 127 ms |
| `StoryDetailPage` | StoryDetailPage stories link is present in loaded state | ✅ passed | 84 ms |
| `StoryDetailPage` | StoryDetailPage stories link is present in not-found state | ✅ passed | 32 ms |
| `StoryDetailPage` | StoryDetailPage stories link is present in error state | ✅ passed | 39 ms |
| `StoryDetailPage` | StoryDetailPage renders contributor name as a link to their profile | ✅ passed | 36 ms |
| `StoryDetailPage` | StoryDetailPage omits contributor name when absent | ✅ passed | 39 ms |
| `StoryDetailPage` | StoryDetailPage renders images from media_items when present | ✅ passed | 47 ms |
| `StoryDetailPage` | StoryDetailPage does not render image section when media_items are absent | ✅ passed | 46 ms |
| `StoryDetailPage` | StoryDetailPage renders image, video, and audio sections when all media types present | ✅ passed | 61 ms |
| `StoryDetailPage` | StoryDetailPage renders video player for stories with video attachments | ✅ passed | 21 ms |
| `StoryDetailPage` | StoryDetailPage renders audio player for stories with audio attachments | ✅ passed | 28 ms |
| `StoryDetailPage` | StoryDetailPage renders multiple video items | ✅ passed | 28 ms |
| `StoryDetailPage` | StoryDetailPage renders multiple audio items | ✅ passed | 43 ms |
| `StoryDetailPage` | StoryDetailPage renders media sections in order: images then videos then audio | ✅ passed | 37 ms |
| `StoryDetailPage` | StoryDetailPage does not render video section when no video media items | ✅ passed | 45 ms |
| `StoryDetailPage` | StoryDetailPage does not render audio section when no audio media items | ✅ passed | 40 ms |
| `StoryDetailPage` | StoryDetailPage shows fallback when video fails to load | ✅ passed | 55 ms |
| `StoryDetailPage` | StoryDetailPage shows fallback when audio fails to load | ✅ passed | 46 ms |
| `StoryDetailPage` | StoryDetailPage shows fallback when image fails to load | ✅ passed | 73 ms |
| `StoryDetailPage` | StoryDetailPage renders map when coordinates are present | ✅ passed | 30 ms |
| `StoryDetailPage` | StoryDetailPage does not render map when coordinates are absent | ✅ passed | 37 ms |
| `StoryDetailPage` | StoryDetailPage omits location when location_name is absent | ✅ passed | 34 ms |
| `StoryDetailPage` | StoryDetailPage omits date when submitted_at is absent | ✅ passed | 26 ms |
| `StoryDetailPage` | StoryDetailPage calls getStoryById with the correct id from the URL | ✅ passed | 14 ms |
| `StoryDetailPage` | StoryDetailPage renders decade time period correctly | ✅ passed | 13 ms |
| `StoryDetailPage` | StoryDetailPage renders LikeButton with story like data | ✅ passed | 13 ms |
| `StoryDetailPage` | StoryDetailPage renders comment count from CommentSection next to like button | ✅ passed | 32 ms |
| `StoryDetailPage` | StoryDetailPage renders CommentSection with story id | ✅ passed | 23 ms |
| `StoryDetailPage` | StoryDetailPage renders year range time period correctly | ✅ passed | 18 ms |
| `StoryDetailPage` | StoryDetailPage back button navigates to map when navigated from map view | ✅ passed | 59 ms |
| `StoryDetailPage` | StoryDetailPage back button navigates to feed when no from state | ✅ passed | 65 ms |
| `StoryDetailPage` | StoryDetailPage delete story does not show delete button when user is not authenticated | ✅ passed | 49 ms |
| `StoryDetailPage` | StoryDetailPage delete story does not show delete button when user is not the owner or admin | ✅ passed | 36 ms |
| `StoryDetailPage` | StoryDetailPage delete story shows delete button when user is the story owner | ✅ passed | 47 ms |
| `StoryDetailPage` | StoryDetailPage delete story shows delete button when user is admin | ✅ passed | 55 ms |
| `StoryDetailPage` | StoryDetailPage delete story does not delete when confirmation is cancelled | ✅ passed | 168 ms |
| `StoryDetailPage` | StoryDetailPage delete story deletes story and navigates to feed on success | ✅ passed | 187 ms |
| `StoryDetailPage` | StoryDetailPage delete story shows error toast on delete failure | ✅ passed | 135 ms |
| `SubmitStoryPage` | SubmitStoryPage renders all form fields | ✅ passed | 293 ms |
| `SubmitStoryPage` | SubmitStoryPage shows validation errors when submitting empty form | ✅ passed | 142 ms |
| `SubmitStoryPage` | SubmitStoryPage shows year input for exact_year time type | ✅ passed | 32 ms |
| `SubmitStoryPage` | SubmitStoryPage shows year range inputs when year_range is selected | ✅ passed | 92 ms |
| `SubmitStoryPage` | SubmitStoryPage validates year range - start must be before end | ✅ passed | 1.04 s |
| `SubmitStoryPage` | SubmitStoryPage validates year range - both years required | ✅ passed | 150 ms |
| `SubmitStoryPage` | SubmitStoryPage rejects image files that are not JPG/PNG | ✅ passed | 22 ms |
| `SubmitStoryPage` | SubmitStoryPage rejects images larger than 2MB | ✅ passed | 31 ms |
| `SubmitStoryPage` | SubmitStoryPage shows image preview for valid image | ✅ passed | 42 ms |
| `SubmitStoryPage` | SubmitStoryPage shows previews for multiple valid images | ✅ passed | 79 ms |
| `SubmitStoryPage` | SubmitStoryPage caps image selection at 3 | ✅ passed | 46 ms |
| `SubmitStoryPage` | SubmitStoryPage shows error when trying to add more than 3 images | ✅ passed | 49 ms |
| `SubmitStoryPage` | SubmitStoryPage removes an image when the remove button is clicked | ✅ passed | 112 ms |
| `SubmitStoryPage` | SubmitStoryPage submits form successfully and navigates | ✅ passed | 500 ms |
| `SubmitStoryPage` | SubmitStoryPage shows API error message on submission failure | ✅ passed | 497 ms |
| `SubmitStoryPage` | SubmitStoryPage renders the Add tag button | ✅ passed | 33 ms |
| `SubmitStoryPage` | SubmitStoryPage uploads image after story creation when image is selected | ✅ passed | 470 ms |
| `SubmitStoryPage` | SubmitStoryPage navigates and shows error toast when image upload fails after story creation | ✅ passed | 606 ms |
| `SubmitStoryPage` | SubmitStoryPage does not call uploadStoryImage when no image is selected | ✅ passed | 506 ms |
| `SubmitStoryPage` | SubmitStoryPage renders video and audio file inputs | ✅ passed | 14 ms |
| `SubmitStoryPage` | SubmitStoryPage rejects video files that are not MP4 or WebM | ✅ passed | 28 ms |
| `SubmitStoryPage` | SubmitStoryPage rejects videos larger than 50MB | ✅ passed | 76 ms |
| `SubmitStoryPage` | SubmitStoryPage rejects audio files that are not MP3, WAV, or OGG | ✅ passed | 54 ms |
| `SubmitStoryPage` | SubmitStoryPage rejects audio files larger than 10MB | ✅ passed | 28 ms |
| `SubmitStoryPage` | SubmitStoryPage uploads video after story creation when video is selected | ✅ passed | 592 ms |
| `SubmitStoryPage` | SubmitStoryPage uploads audio after story creation when audio is selected | ✅ passed | 408 ms |
| `SubmitStoryPage` | SubmitStoryPage shows error toast when video upload fails after story creation | ✅ passed | 410 ms |
| `SubmitStoryPage` | SubmitStoryPage shows error toast when audio upload fails after story creation | ✅ passed | 399 ms |
| `SubmitStoryPage` | SubmitStoryPage shows generic error toast when multiple media uploads fail | ✅ passed | 439 ms |
| `SubmitStoryPage` | SubmitStoryPage does not call uploadStoryMedia when no video or audio is selected | ✅ passed | 401 ms |
| `SubmitStoryPage` | SubmitStoryPage shows selected video filename after a valid video is added | ✅ passed | 44 ms |
| `SubmitStoryPage` | SubmitStoryPage shows selected audio filename after a valid audio is added | ✅ passed | 33 ms |
| `SubmitStoryPage` | SubmitStoryPage allows adding multiple videos up to the limit | ✅ passed | 38 ms |
| `SubmitStoryPage` | SubmitStoryPage allows adding multiple audios up to the limit | ✅ passed | 41 ms |
| `SubmitStoryPage` | SubmitStoryPage caps video selection at 3 and disables input | ✅ passed | 29 ms |
| `SubmitStoryPage` | SubmitStoryPage shows error when trying to add more than 3 videos | ✅ passed | 43 ms |
| `SubmitStoryPage` | SubmitStoryPage caps audio selection at 3 and disables input | ✅ passed | 35 ms |
| `SubmitStoryPage` | SubmitStoryPage shows error when trying to add more than 3 audio files | ✅ passed | 59 ms |
| `SubmitStoryPage` | SubmitStoryPage removes a video when the remove button is clicked | ✅ passed | 89 ms |
| `SubmitStoryPage` | SubmitStoryPage removes an audio when the remove button is clicked | ✅ passed | 64 ms |
| `SubmitStoryPage` | SubmitStoryPage uploads all selected videos after story creation | ✅ passed | 455 ms |
| `SubmitStoryPage` | SubmitStoryPage uploads all selected audio files after story creation | ✅ passed | 415 ms |
| `TagPage` | TagPage renders the tag heading from slug | ✅ passed | 265 ms |
| `TagPage` | TagPage shows story cards when stories exist | ✅ passed | 32 ms |
| `TagPage` | TagPage shows empty state when no stories match the tag | ✅ passed | 19 ms |
| `TagPage` | TagPage shows story count | ✅ passed | 18 ms |
| `TagPage` | TagPage shows error state on fetch failure | ✅ passed | 18 ms |
| `TagPage` | TagPage disables previous button on first page | ✅ passed | 62 ms |
| `TagPage` | TagPage enables next button when more pages exist | ✅ passed | 61 ms |
| `TagPage` | TagPage fetches next page when Next is clicked | ✅ passed | 109 ms |
| `TagPage` | TagPage calls getTagStories with the correct slug | ✅ passed | 11 ms |
| `VerifyEmailPage` | VerifyEmailPage redirects to /register when no email is in route state | ✅ passed | 49 ms |
| `VerifyEmailPage` | VerifyEmailPage renders 6 digit boxes and the email | ✅ passed | 228 ms |
| `VerifyEmailPage` | VerifyEmailPage disables submit until all 6 digits are entered | ✅ passed | 113 ms |
| `VerifyEmailPage` | VerifyEmailPage auto-advances focus to the next box when typing a digit | ✅ passed | 18 ms |
| `VerifyEmailPage` | VerifyEmailPage submits with email and code | ✅ passed | 112 ms |
| `VerifyEmailPage` | VerifyEmailPage auto-logs in and navigates to /complete-profile when password is in state | ✅ passed | 106 ms |
| `VerifyEmailPage` | VerifyEmailPage forwards from-state to /complete-profile after auto-login | ✅ passed | 99 ms |
| `VerifyEmailPage` | VerifyEmailPage falls back to /login when auto-login fails | ✅ passed | 108 ms |
| `VerifyEmailPage` | VerifyEmailPage navigates to /login when password is missing from route state | ✅ passed | 87 ms |
| `VerifyEmailPage` | VerifyEmailPage shows inline error for invalid code | ✅ passed | 88 ms |
| `VerifyEmailPage` | VerifyEmailPage shows resend option when code is expired | ✅ passed | 106 ms |
| `VerifyEmailPage` | VerifyEmailPage handles 429 rate limiting on submit | ✅ passed | 66 ms |
| `VerifyEmailPage` | VerifyEmailPage shows loading state during submission | ✅ passed | 93 ms |
| `VerifyEmailPage` | VerifyEmailPage resend cooldown starts 60s cooldown after a successful resend | ✅ passed | 105 ms |
| `AppLayout` | AppLayout renders navbar with public links | ✅ passed | 89 ms |
| `AppLayout` | AppLayout shows Login and Register buttons when unauthenticated | ✅ passed | 21 ms |
| `AppLayout` | AppLayout shows Submit Story link for unauthenticated users | ✅ passed | 15 ms |
| `AppLayout` | AppLayout shows username linking to profile, Logout, and Submit Story when authenticated | ✅ passed | 280 ms |
| `AppLayout` | AppLayout highlights active route | ✅ passed | 18 ms |
| `AppLayout` | AppLayout calls logout and navigates to / on logout click | ✅ passed | 91 ms |
| `AppLayout` | AppLayout renders page content via Outlet | ✅ passed | 11 ms |
| `AppLayout` | AppLayout Map link carries current search params when on the Feed page | ✅ passed | 64 ms |
| `AppLayout` | AppLayout Feed link carries current search params when on the Map page | ✅ passed | 42 ms |
| `AppLayout` | AppLayout Map and Feed links use bare paths when on a non-filter page | ✅ passed | 60 ms |
| `AppLayout` | AppLayout Map and Feed links use bare paths when there are no active filters | ✅ passed | 33 ms |
| `AppLayout` | AppLayout Map link is still highlighted when filters are active on /map | ✅ passed | 14 ms |
| `AppLayout` | AppLayout Feed link is still highlighted when filters are active on / | ✅ passed | 10 ms |
| `AppLayout` | AppLayout renders mobile hamburger button | ✅ passed | 11 ms |
| `AppLayout` | AppLayout mobile drawer Login button navigates to /login | ✅ passed | 173 ms |
| `AppLayout` | AppLayout mobile drawer Register button navigates to /register | ✅ passed | 158 ms |
| `FollowButton` | FollowButton unauthenticated visitor renders a login link instead of a toggle button | ✅ passed | 273 ms |
| `FollowButton` | FollowButton unauthenticated visitor does not call follow APIs | ✅ passed | 55 ms |
| `FollowButton` | FollowButton authenticated user, not yet following renders 'Follow' label | ✅ passed | 26 ms |
| `FollowButton` | FollowButton authenticated user, not yet following optimistically switches to 'Following' on click and calls followUser | ✅ passed | 49 ms |
| `FollowButton` | FollowButton authenticated user, not yet following invokes onChange with the new following state | ✅ passed | 36 ms |
| `FollowButton` | FollowButton authenticated user, not yet following reverts to 'Follow' and calls onChange(false) when followUser rejects | ✅ passed | 44 ms |
| `FollowButton` | FollowButton authenticated user, already following renders 'Following' label | ✅ passed | 19 ms |
| `FollowButton` | FollowButton authenticated user, already following optimistically switches to 'Follow' on click and calls unfollowUser | ✅ passed | 42 ms |
| `FollowButton` | FollowButton authenticated user, already following reverts to 'Following' when unfollowUser rejects | ✅ passed | 65 ms |
| `FollowListSheet` | FollowListSheet loads followers on open and renders them | ✅ passed | 416 ms |
| `FollowListSheet` | FollowListSheet appends the second page when 'Load more' is clicked | ✅ passed | 151 ms |
| `FollowListSheet` | FollowListSheet shows an ErrorState with retry when the initial load fails | ✅ passed | 78 ms |
| `FollowListSheet` | FollowListSheet shows an EmptyState when there are no followers | ✅ passed | 58 ms |
| `FollowListSheet` | FollowListSheet closes the sheet when a user link is clicked | ✅ passed | 90 ms |
| `FollowListSheet` | FollowListSheet uses the following endpoint in following mode and renders its empty copy | ✅ passed | 47 ms |
| `FollowListSheet` | FollowListSheet treats malformed payloads as an empty list | ✅ passed | 55 ms |
| `MapPicker` | MapPicker renders the map container | ✅ passed | 33 ms |
| `MapPicker` | MapPicker does not show marker when value is null | ✅ passed | 5 ms |
| `MapPicker` | MapPicker shows marker when value is provided | ✅ passed | 5 ms |
| `MapPicker` | MapPicker displays coordinates when value is provided | ✅ passed | 9 ms |
| `MapPicker` | MapPicker shows instruction text when no location selected | ✅ passed | 4 ms |
| `MapPicker` | MapPicker calls onChange when map is clicked | ✅ passed | 3 ms |
| `BookmarkButton` | BookmarkButton unauthenticated user renders the bookmark button | ✅ passed | 227 ms |
| `BookmarkButton` | BookmarkButton unauthenticated user navigates to login on click | ✅ passed | 48 ms |
| `BookmarkButton` | BookmarkButton unauthenticated user does not call addBookmark when unauthenticated | ✅ passed | 33 ms |
| `BookmarkButton` | BookmarkButton authenticated user renders 'Save story' button when not bookmarked | ✅ passed | 19 ms |
| `BookmarkButton` | BookmarkButton authenticated user renders 'Remove bookmark' button when already bookmarked | ✅ passed | 20 ms |
| `BookmarkButton` | BookmarkButton authenticated user optimistically sets bookmarked and calls addBookmark | ✅ passed | 45 ms |
| `BookmarkButton` | BookmarkButton authenticated user optimistically unsets bookmarked and calls removeBookmark | ✅ passed | 51 ms |
| `BookmarkButton` | BookmarkButton authenticated user reverts to unbookmarked on addBookmark failure | ✅ passed | 33 ms |
| `BookmarkButton` | BookmarkButton authenticated user reverts to bookmarked on removeBookmark failure | ✅ passed | 32 ms |
| `BookmarkButton` | BookmarkButton authenticated user calls onToggle with new state after successful bookmark | ✅ passed | 21 ms |
| `BookmarkButton` | BookmarkButton authenticated user calls onToggle with false after successful unbookmark | ✅ passed | 22 ms |
| `BookmarkButton` | BookmarkButton authenticated user does not call onToggle on API failure | ✅ passed | 30 ms |
| `CommentSection` | CommentSection loading and error states shows loading indicator while fetching | ✅ passed | 45 ms |
| `CommentSection` | CommentSection loading and error states shows error message when fetch fails | ✅ passed | 174 ms |
| `CommentSection` | CommentSection comment list rendering shows empty state when no comments | ✅ passed | 17 ms |
| `CommentSection` | CommentSection comment list rendering renders a list of comments with author and text | ✅ passed | 42 ms |
| `CommentSection` | CommentSection comment list rendering displays comments in reverse chronological order (most recent first) | ✅ passed | 39 ms |
| `CommentSection` | CommentSection comment list rendering shows the comment count in the heading | ✅ passed | 57 ms |
| `CommentSection` | CommentSection comment list rendering renders 'Anonymous' for comments without an author username | ✅ passed | 12 ms |
| `CommentSection` | CommentSection unauthenticated user shows a login prompt instead of the comment form | ✅ passed | 46 ms |
| `CommentSection` | CommentSection unauthenticated user login prompt links to /login | ✅ passed | 25 ms |
| `CommentSection` | CommentSection authenticated user shows the comment input form | ✅ passed | 49 ms |
| `CommentSection` | CommentSection authenticated user submits a new comment and shows it at the top | ✅ passed | 183 ms |
| `CommentSection` | CommentSection authenticated user disables submit button and shows loading state during submission | ✅ passed | 111 ms |
| `CommentSection` | CommentSection authenticated user clears the input after successful submission | ✅ passed | 116 ms |
| `CommentSection` | CommentSection authenticated user shows an error message when comment submission fails | ✅ passed | 95 ms |
| `CommentSection` | CommentSection authenticated user disables submit when text is empty | ✅ passed | 17 ms |
| `CommentSection` | CommentSection authenticated user shows delete button only on own comments | ✅ passed | 29 ms |
| `CommentSection` | CommentSection authenticated user clicking delete shows inline confirmation with Delete and Cancel buttons | ✅ passed | 70 ms |
| `CommentSection` | CommentSection authenticated user hides the trash icon while inline confirmation is open | ✅ passed | 71 ms |
| `CommentSection` | CommentSection authenticated user deletes own comment after inline confirmation | ✅ passed | 74 ms |
| `CommentSection` | CommentSection authenticated user cancelling inline confirmation keeps the comment and restores the trash icon | ✅ passed | 120 ms |
| `CommentSection` | CommentSection authenticated user shows an error message when delete fails | ✅ passed | 92 ms |
| `CommentSection` | CommentSection onUserCommentedChange callback calls onUserCommentedChange(false) when the current user has no comments | ✅ passed | 8 ms |
| `CommentSection` | CommentSection onUserCommentedChange callback calls onUserCommentedChange(true) when the current user has a comment | ✅ passed | 56 ms |
| `CommentSection` | CommentSection onUserCommentedChange callback calls onUserCommentedChange(false) when user is unauthenticated | ✅ passed | 5 ms |
| `CommentSection` | CommentSection onUserCommentedChange callback calls onUserCommentedChange(true) after the user posts a new comment | ✅ passed | 105 ms |
| `LikeButton` | LikeButton unauthenticated user displays the like count | ✅ passed | 54 ms |
| `LikeButton` | LikeButton unauthenticated user shows a login prompt instead of a toggle button | ✅ passed | 172 ms |
| `LikeButton` | LikeButton unauthenticated user login prompt links to /login | ✅ passed | 27 ms |
| `LikeButton` | LikeButton authenticated user renders a like button with the current count | ✅ passed | 38 ms |
| `LikeButton` | LikeButton authenticated user shows 'Unlike story' label when already liked | ✅ passed | 17 ms |
| `LikeButton` | LikeButton authenticated user optimistically increments count and calls likeStory on click | ✅ passed | 57 ms |
| `LikeButton` | LikeButton authenticated user optimistically decrements count and calls unlikeStory when unliking | ✅ passed | 30 ms |
| `LikeButton` | LikeButton authenticated user reverts like on API error | ✅ passed | 42 ms |
| `LikeButton` | LikeButton authenticated user reverts unlike on API error | ✅ passed | 63 ms |
| `MapView` | MapView renders the map container | ✅ passed | 46 ms |
| `MapView` | MapView renders a marker for each feature in the FeatureCollection | ✅ passed | 22 ms |
| `MapView` | MapView passes the FeatureCollection as-is to the GeoJSON layer | ✅ passed | 6 ms |
| `MapView` | MapView does not render a GeoJSON layer when the FeatureCollection is empty | ✅ passed | 4 ms |
| `MapView` | MapView handles a missing featureCollection prop without crashing | ✅ passed | 3 ms |
| `MapView` | MapView shows loading overlay when loading is true | ✅ passed | 159 ms |
| `MapView` | MapView hides loading overlay when loading is false | ✅ passed | 4 ms |
| `MapView` | MapView exposes the feature title in the marker element | ✅ passed | 6 ms |
| `MapView` | onEachFeature binds a popup whose HTML contains title, location, time period, and a Read more link | ✅ passed | 1 ms |
| `MapView` | onEachFeature omits the location line when location_name is missing | ✅ passed | 0 ms |
| `MapView` | StoryLinkInterceptor intercepts clicks on /stories/ anchors inside the map and navigates via react-router | ✅ passed | 97 ms |
| `StoryPopup` | StoryPopup renders title, location, and time period | ✅ passed | 40 ms |
| `StoryPopup` | StoryPopup handles missing location_name | ✅ passed | 4 ms |
| `StoryPopup` | StoryPopup 'Read more' links to the correct story URL | ✅ passed | 3 ms |
| `EditProfileForm` | EditProfileForm field pre-population pre-populates username | ✅ passed | 96 ms |
| `EditProfileForm` | EditProfileForm field pre-population pre-populates first name and last name from own profile | ✅ passed | 19 ms |
| `EditProfileForm` | EditProfileForm field pre-population pre-populates location and bio | ✅ passed | 20 ms |
| `EditProfileForm` | EditProfileForm field pre-population pre-populates birth date | ✅ passed | 13 ms |
| `EditProfileForm` | EditProfileForm field pre-population reflects privacy flags from profile — birth date switch is off (Private) | ✅ passed | 219 ms |
| `EditProfileForm` | EditProfileForm field pre-population handles missing profile gracefully with empty defaults | ✅ passed | 14 ms |
| `EditProfileForm` | EditProfileForm visibility toggles location toggle is on (Public) when is_location_public is true | ✅ passed | 73 ms |
| `EditProfileForm` | EditProfileForm visibility toggles toggles location from Public to Private on click | ✅ passed | 131 ms |
| `EditProfileForm` | EditProfileForm visibility toggles toggles name visibility and sends updated value on save | ✅ passed | 122 ms |
| `EditProfileForm` | EditProfileForm photo upload shows error for unsupported file type | ✅ passed | 25 ms |
| `EditProfileForm` | EditProfileForm photo upload shows error when file exceeds 2 MB | ✅ passed | 26 ms |
| `EditProfileForm` | EditProfileForm photo upload shows preview image when a valid file is selected | ✅ passed | 25 ms |
| `EditProfileForm` | EditProfileForm photo upload clears preview when Remove photo is clicked | ✅ passed | 76 ms |
| `EditProfileForm` | EditProfileForm bio displays character counter | ✅ passed | 16 ms |
| `EditProfileForm` | EditProfileForm bio updates counter as user types | ✅ passed | 70 ms |
| `EditProfileForm` | EditProfileForm bio shows validation error on submit when bio exceeds 500 chars | ✅ passed | 70 ms |
| `EditProfileForm` | EditProfileForm birth date validation shows error when birth date is in the future | ✅ passed | 63 ms |
| `EditProfileForm` | EditProfileForm birth date validation shows error when birth date is before 1900 | ✅ passed | 66 ms |
| `EditProfileForm` | EditProfileForm cancel calls onCancel when Cancel button is clicked | ✅ passed | 55 ms |
| `EditProfileForm` | EditProfileForm username validation shows error and blocks save when username is empty | ✅ passed | 77 ms |
| `EditProfileForm` | EditProfileForm username validation clears username error when user starts typing | ✅ passed | 116 ms |
| `EditProfileForm` | EditProfileForm save flow sends all profile fields to updateProfile | ✅ passed | 61 ms |
| `EditProfileForm` | EditProfileForm save flow calls uploadProfilePhoto before updateProfile when new photo selected | ✅ passed | 83 ms |
| `EditProfileForm` | EditProfileForm save flow calls removeProfilePhoto before updateProfile when photo removed | ✅ passed | 100 ms |
| `EditProfileForm` | EditProfileForm save flow does not call uploadProfilePhoto or removeProfilePhoto when photo unchanged | ✅ passed | 53 ms |
| `EditProfileForm` | EditProfileForm save flow shows success toast and calls onSave after successful save | ✅ passed | 62 ms |
| `EditProfileForm` | EditProfileForm save flow shows error toast when updateProfile fails | ✅ passed | 51 ms |
| `EditProfileForm` | EditProfileForm save flow disables Cancel during save | ✅ passed | 73 ms |
| `SavedStoriesTab` | SavedStoriesTab shows loading spinner while fetching | ✅ passed | 48 ms |
| `SavedStoriesTab` | SavedStoriesTab shows empty state when no bookmarks | ✅ passed | 24 ms |
| `SavedStoriesTab` | SavedStoriesTab renders story cards for each bookmark | ✅ passed | 19 ms |
| `SavedStoriesTab` | SavedStoriesTab shows total count of saved stories | ✅ passed | 11 ms |
| `SavedStoriesTab` | SavedStoriesTab shows singular 'story' for count of 1 | ✅ passed | 10 ms |
| `SavedStoriesTab` | SavedStoriesTab shows error state on fetch failure | ✅ passed | 20 ms |
| `SavedStoriesTab` | SavedStoriesTab removes story from list when un-bookmarked and shows toast | ✅ passed | 203 ms |
| `SavedStoriesTab` | SavedStoriesTab shows 'Load more' button when there is a next page | ✅ passed | 51 ms |
| `SavedStoriesTab` | SavedStoriesTab does not show 'Load more' when no next page | ✅ passed | 4 ms |
| `SavedStoriesTab` | SavedStoriesTab loads more stories when 'Load more' is clicked | ✅ passed | 68 ms |
| `SavedStoriesTab` | SavedStoriesTab calls getBookmarks with the correct userId | ✅ passed | 7 ms |
| `ActiveFilters` | ActiveFilters renders nothing when no filters are active | ✅ passed | 18 ms |
| `ActiveFilters` | ActiveFilters shows a chip for the search query | ✅ passed | 40 ms |
| `ActiveFilters` | ActiveFilters shows a combined year range chip when both yearFrom and yearTo are set | ✅ passed | 5 ms |
| `ActiveFilters` | ActiveFilters shows 'From N' chip when only yearFrom is set | ✅ passed | 11 ms |
| `ActiveFilters` | ActiveFilters shows 'To N' chip when only yearTo is set | ✅ passed | 6 ms |
| `ActiveFilters` | ActiveFilters shows a location chip | ✅ passed | 4 ms |
| `ActiveFilters` | ActiveFilters shows multiple chips simultaneously | ✅ passed | 9 ms |
| `ActiveFilters` | ActiveFilters shows a Clear all button when any filter is active | ✅ passed | 171 ms |
| `ActiveFilters` | ActiveFilters calls onRemove('q') when search chip X is clicked | ✅ passed | 63 ms |
| `ActiveFilters` | ActiveFilters calls onRemove('year_range') when combined year chip X is clicked | ✅ passed | 51 ms |
| `ActiveFilters` | ActiveFilters calls onRemove('year_from') when From chip X is clicked | ✅ passed | 33 ms |
| `ActiveFilters` | ActiveFilters calls onRemove('location') when location chip X is clicked | ✅ passed | 52 ms |
| `ActiveFilters` | ActiveFilters calls onClearAll when Clear all button is clicked | ✅ passed | 29 ms |
| `FilterPanel` | FilterPanel renders a Filters toggle button | ✅ passed | 290 ms |
| `FilterPanel` | FilterPanel shows active filter count badge when activeCount > 0 | ✅ passed | 21 ms |
| `FilterPanel` | FilterPanel panel is initially hidden | ✅ passed | 4 ms |
| `FilterPanel` | FilterPanel opens the panel when toggle button is clicked | ✅ passed | 92 ms |
| `FilterPanel` | FilterPanel closes the panel after clicking Apply | ✅ passed | 105 ms |
| `FilterPanel` | FilterPanel calls onApply with entered values when Apply is clicked | ✅ passed | 345 ms |
| `FilterPanel` | FilterPanel shows validation error when yearFrom > yearTo | ✅ passed | 245 ms |
| `FilterPanel` | FilterPanel resets form and calls onApply with empty values when Reset filters is clicked | ✅ passed | 67 ms |
| `FilterPanel` | FilterPanel initialises form fields from props on mount | ✅ passed | 47 ms |
| `FilterPanel` | FilterPanel year fields are empty on first open (placeholder visible) | ✅ passed | 42 ms |
| `FilterPanel` | FilterPanel both inputs have min=1000 and max=2030 | ✅ passed | 29 ms |
| `FilterPanel` | FilterPanel ArrowUp on empty From year sets it to 1980 | ✅ passed | 71 ms |
| `FilterPanel` | FilterPanel ArrowUp on empty To year sets it to 2026 | ✅ passed | 64 ms |
| `FilterPanel` | FilterPanel shows validation error when year is below 1000 | ✅ passed | 143 ms |
| `FilterPanel` | FilterPanel clamps typed year above 2030 to 2030 on From year field | ✅ passed | 82 ms |
| `FilterPanel` | FilterPanel clamps typed year above 2030 to 2030 on To year field | ✅ passed | 73 ms |
| `FilterPanel` | FilterPanel does not clamp years within valid range | ✅ passed | 82 ms |
| `SearchBar` | SearchBar renders a search input | ✅ passed | 229 ms |
| `SearchBar` | SearchBar shows the defaultValue in the input | ✅ passed | 41 ms |
| `SearchBar` | SearchBar shows a clear button only when input has a value | ✅ passed | 103 ms |
| `SearchBar` | SearchBar calls onSearch with empty string when clear button is clicked | ✅ passed | 33 ms |
| `SearchBar` | SearchBar syncs input value when defaultValue prop changes | ✅ passed | 42 ms |
| `SearchBar` | SearchBar debounce behaviour (fake timers) does not call onSearch immediately after input changes | ✅ passed | 18 ms |
| `SearchBar` | SearchBar debounce behaviour (fake timers) calls onSearch after the 300 ms debounce window | ✅ passed | 13 ms |
| `SearchBar` | SearchBar debounce behaviour (fake timers) does not call onSearch on initial mount | ✅ passed | 4 ms |
| `SearchBar` | SearchBar debounce behaviour (fake timers) calls onSearch with the latest value after the user pauses typing | ✅ passed | 12 ms |
| `SearchFilter` | SearchFilter renders search bar and filters button | ✅ passed | 284 ms |
| `SearchFilter` | SearchFilter does not show active filters section when no filters are set | ✅ passed | 14 ms |
| `SearchFilter` | SearchFilter pre-populates search input from URL param q | ✅ passed | 40 ms |
| `SearchFilter` | SearchFilter pre-shows active filter chips from URL params | ✅ passed | 17 ms |
| `SearchFilter` | SearchFilter pre-shows search chip from URL param q | ✅ passed | 10 ms |
| `SearchFilter` | SearchFilter removing a chip removes it from the active filters | ✅ passed | 114 ms |
| `SearchFilter` | SearchFilter Clear all removes all active filters | ✅ passed | 76 ms |
| `SearchFilter` | SearchFilter shows year range chip after applying year filters via panel | ✅ passed | 261 ms |
| `SearchFilter` | SearchFilter shows location chip after applying location filter via panel | ✅ passed | 189 ms |
| `SearchFilter` | SearchFilter shows filter count badge on the Filters button when filters are active | ✅ passed | 24 ms |
| `SearchFilter` | SearchFilter removing the year range chip removes it and clears search input value updates | ✅ passed | 52 ms |
| `StoryCard` | truncateAtWord returns the original text when within the limit | ✅ passed | 4 ms |
| `StoryCard` | truncateAtWord truncates at a word boundary and appends ellipsis | ✅ passed | 0 ms |
| `StoryCard` | truncateAtWord does not cut mid-word when a space exists before the limit | ✅ passed | 2 ms |
| `StoryCard` | truncateAtWord hard-cuts a single long word with no spaces | ✅ passed | 0 ms |
| `StoryCard` | formatTimePeriod formats exact_year | ✅ passed | 0 ms |
| `StoryCard` | formatTimePeriod formats approximate_year with c. prefix | ✅ passed | 0 ms |
| `StoryCard` | formatTimePeriod formats decade | ✅ passed | 0 ms |
| `StoryCard` | formatTimePeriod formats year_range | ✅ passed | 0 ms |
| `StoryCard` | formatTimePeriod returns empty string for unknown time_type | ✅ passed | 1 ms |
| `StoryCard` | StoryCard renders the story title | ✅ passed | 107 ms |
| `StoryCard` | StoryCard renders the location name | ✅ passed | 14 ms |
| `StoryCard` | StoryCard renders the formatted time period | ✅ passed | 14 ms |
| `StoryCard` | StoryCard renders preview_text with a trailing ellipsis | ✅ passed | 19 ms |
| `StoryCard` | StoryCard renders nothing for preview when preview_text is absent | ✅ passed | 13 ms |
| `StoryCard` | StoryCard renders the contributor name | ✅ passed | 9 ms |
| `StoryCard` | StoryCard does not render contributor name when absent | ✅ passed | 9 ms |
| `StoryCard` | StoryCard card link points to /stories/:id | ✅ passed | 191 ms |
| `StoryCard` | StoryCard renders year_range time period | ✅ passed | 7 ms |
| `StoryCard` | StoryCard renders approximate_year time period | ✅ passed | 9 ms |
| `StoryCard` | StoryCard renders decade time period | ✅ passed | 9 ms |
| `StoryCard` | StoryCard renders heart as not liked by default | ✅ passed | 8 ms |
| `StoryCard` | StoryCard renders heart as liked when user_has_liked is true | ✅ passed | 7 ms |
| `StructuredData` | StructuredData renders a <script type='application/ld+json'> tag | ✅ passed | 31 ms |
| `StructuredData` | StructuredData returns null when neither story nor user is provided | ✅ passed | 1 ms |
| `StructuredData` | StructuredData escapes </script> sequences in user-supplied content | ✅ passed | 5 ms |
| `StructuredData` | StructuredData story mapping includes author.name when contributor_name is present | ✅ passed | 5 ms |
| `StructuredData` | StructuredData story mapping omits author entirely when contributor_name is null (anonymous story) | ✅ passed | 3 ms |
| `StructuredData` | StructuredData story mapping does not emit image/audio/video keys when there are no media items | ✅ passed | 3 ms |
| `StructuredData` | StructuredData story mapping does not emit keywords when tags are absent or empty | ✅ passed | 4 ms |
| `StructuredData` | StructuredData story mapping emits keywords when tags are provided | ✅ passed | 2 ms |
| `StructuredData` | StructuredData story mapping splits mixed media items into image/audio/video arrays | ✅ passed | 8 ms |
| `StructuredData` | StructuredData story mapping temporal coverage derivation exact_year yields the year as a string | ✅ passed | 3 ms |
| `StructuredData` | StructuredData story mapping temporal coverage derivation approximate_year yields the year as a string | ✅ passed | 3 ms |
| `StructuredData` | StructuredData story mapping temporal coverage derivation decade yields start/end of the decade | ✅ passed | 3 ms |
| `StructuredData` | StructuredData story mapping temporal coverage derivation year_range yields start/end | ✅ passed | 2 ms |
| `StructuredData` | StructuredData story mapping temporal coverage derivation prefers temporal_coverage_iso8601 from the API over derivation | ✅ passed | 3 ms |
| `StructuredData` | StructuredData user mapping emits Person with name and the canonical @id | ✅ passed | 2 ms |
| `StructuredData` | StructuredData user mapping omits name when username is null (privacy) | ✅ passed | 2 ms |
| `TagChip` | TagChip renders the tag name | ✅ passed | 56 ms |
| `TagChip` | TagChip renders as a link to /tags/:slug when no onRemove | ✅ passed | 179 ms |
| `TagChip` | TagChip renders a remove button when onRemove is provided | ✅ passed | 43 ms |
| `TagChip` | TagChip calls onRemove with the tag when X is clicked | ✅ passed | 57 ms |
| `TagInput` | toSlug lowercases text | ✅ passed | 2 ms |
| `TagInput` | toSlug replaces spaces with hyphens | ✅ passed | 0 ms |
| `TagInput` | toSlug removes non-alphanumeric characters | ✅ passed | 0 ms |
| `TagInput` | toSlug collapses multiple hyphens | ✅ passed | 0 ms |
| `TagInput` | toSlug strips leading/trailing hyphens | ✅ passed | 0 ms |
| `TagInput` | getTagColorClass returns a non-empty class string | ✅ passed | 0 ms |
| `TagInput` | getTagColorClass returns the same color for the same tag name | ✅ passed | 0 ms |
| `TagInput` | TagInput renders the Add tag button when fewer than 3 tags are selected | ✅ passed | 218 ms |
| `TagInput` | TagInput hides the Add tag button when 3 tags are selected | ✅ passed | 59 ms |
| `TagInput` | TagInput opens the panel and focuses the search input when Add tag is clicked | ✅ passed | 77 ms |
| `TagInput` | TagInput fetches all tags immediately when the panel opens | ✅ passed | 73 ms |
| `TagInput` | TagInput filters the list as the user types | ✅ passed | 426 ms |
| `TagInput` | TagInput calls onChange with the selected tag when an option is clicked | ✅ passed | 87 ms |
| `TagInput` | TagInput shows a Create option for text with no exact match | ✅ passed | 115 ms |
| `TagInput` | TagInput auto-formats to slug and calls createOrGetTag when Create is clicked | ✅ passed | 147 ms |
| `TagInput` | TagInput closes the panel after the 3rd tag is added | ✅ passed | 91 ms |
| `TagInput` | TagInput renders selected tags as chips with a remove button | ✅ passed | 48 ms |
| `TagInput` | TagInput calls onChange without the removed tag when X is clicked | ✅ passed | 29 ms |
| `TagInput` | TagInput excludes already-selected tags from the suggestion list | ✅ passed | 46 ms |
| `StoryDetailMap` | StoryDetailMap renders the map container | ✅ passed | 34 ms |
| `StoryDetailMap` | StoryDetailMap centers the map on the provided coordinates | ✅ passed | 5 ms |
| `StoryDetailMap` | StoryDetailMap renders a marker at the provided coordinates | ✅ passed | 4 ms |
| `StoryDetailMap` | StoryDetailMap uses zoom level 14 | ✅ passed | 4 ms |
| `EmptyState` | EmptyState renders with default props | ✅ passed | 66 ms |
| `EmptyState` | EmptyState displays a custom title | ✅ passed | 7 ms |
| `EmptyState` | EmptyState displays a custom message | ✅ passed | 4 ms |
| `EmptyState` | EmptyState does not render CTA button when actionLabel/onAction are not provided | ✅ passed | 11 ms |
| `EmptyState` | EmptyState renders CTA button when actionLabel and onAction are provided | ✅ passed | 197 ms |
| `EmptyState` | EmptyState calls onAction when CTA button is clicked | ✅ passed | 67 ms |
| `EmptyState` | EmptyState accepts a custom icon component | ✅ passed | 4 ms |
| `EmptyState` | EmptyState does not render CTA if only actionLabel is given without onAction | ✅ passed | 4 ms |
| `ErrorState` | ErrorState renders with default props | ✅ passed | 197 ms |
| `ErrorState` | ErrorState displays a custom title | ✅ passed | 5 ms |
| `ErrorState` | ErrorState displays a custom message | ✅ passed | 3 ms |
| `ErrorState` | ErrorState does not render retry button when onRetry is not provided | ✅ passed | 4 ms |
| `ErrorState` | ErrorState renders retry button when onRetry is provided | ✅ passed | 26 ms |
| `ErrorState` | ErrorState calls onRetry when retry button is clicked | ✅ passed | 55 ms |
| `ErrorState` | ErrorState displays a custom retry label | ✅ passed | 15 ms |
| `ErrorState` | ErrorState has role=alert for accessibility | ✅ passed | 26 ms |
| `LoadingSkeleton` | Skeleton renders without crashing | ✅ passed | 42 ms |
| `LoadingSkeleton` | Skeleton has animate-pulse class | ✅ passed | 3 ms |
| `LoadingSkeleton` | Skeleton merges custom className | ✅ passed | 3 ms |
| `LoadingSkeleton` | SkeletonCard renders multiple skeleton blocks | ✅ passed | 6 ms |
| `LoadingSkeleton` | SkeletonPage renders without crashing | ✅ passed | 8 ms |
| `LoadingSpinner` | LoadingSpinner renders with default props | ✅ passed | 206 ms |
| `LoadingSpinner` | LoadingSpinner displays a custom message | ✅ passed | 9 ms |
| `LoadingSpinner` | LoadingSpinner renders screen-reader text when no message is provided | ✅ passed | 8 ms |
| `LoadingSpinner` | LoadingSpinner applies fullPage class when fullPage prop is true | ✅ passed | 4 ms |
| `LoadingSpinner` | LoadingSpinner does not apply fullPage class by default | ✅ passed | 3 ms |
| `LoadingSpinner` | LoadingSpinner merges custom className | ✅ passed | 6 ms |
| `Toaster` | Toaster renders nothing when there are no toasts | ✅ passed | 51 ms |
| `Toaster` | Toaster shows a success toast | ✅ passed | 279 ms |
| `Toaster` | Toaster shows an error toast | ✅ passed | 52 ms |
| `Toaster` | Toaster shows an info toast | ✅ passed | 41 ms |
| `Toaster` | Toaster dismisses a toast when the dismiss button is clicked | ✅ passed | 94 ms |
| `Toaster` | Toaster auto-dismisses after the specified duration | ✅ passed | 28 ms |
| `Toaster` | useToast throws when used outside ToastProvider | ✅ passed | 8 ms |

</details>

