# Frontend Generated Unit Test Reports

_Auto-generated: 2026-05-04 18:47 UTC — [CI run](https://github.com/bounswe/bounswe2026group4/actions/runs/25336808458)_

**[📄 View full HTML report](https://htmlpreview.github.io/?https://raw.githubusercontent.com/wiki/bounswe/bounswe2026group4/Frontend-Generated-Unit-Test-Reports.html)**

---

**✅ All passed** &nbsp;·&nbsp; 662 passed &nbsp;·&nbsp; 0 failed &nbsp;·&nbsp; 0 skipped &nbsp;·&nbsp; 662 total &nbsp;·&nbsp; 56.67 s

<details>
<summary>Full test list</summary>

| Suite | Test | Status | Duration |
|-------|------|--------|----------|
| `ProtectedRoute` | ProtectedRoute renders children when authenticated | ✅ passed | 47 ms |
| `ProtectedRoute` | ProtectedRoute redirects to /login when unauthenticated | ✅ passed | 9 ms |
| `ProtectedRoute` | ProtectedRoute redirects to /login with from state preserving the original path | ✅ passed | 6 ms |
| `AuthContext` | AuthContext starts unauthenticated with no user | ✅ passed | 48 ms |
| `AuthContext` | AuthContext restores user from localStorage on mount | ✅ passed | 7 ms |
| `AuthContext` | AuthContext login updates user and authentication state | ✅ passed | 261 ms |
| `AuthContext` | AuthContext logout clears auth state and tokens | ✅ passed | 97 ms |
| `AuthContext` | AuthContext login stores user in localStorage | ✅ passed | 51 ms |
| `AuthContext` | AuthContext logout removes user from localStorage | ✅ passed | 90 ms |
| `AuthContext` | AuthContext login failure keeps isAuthenticated false and user null | ✅ passed | 30 ms |
| `AuthContext` | AuthContext clears user when auth:logout event is dispatched | ✅ passed | 42 ms |
| `useAuth` | useAuth throws when used outside AuthProvider | ✅ passed | 15 ms |
| `useAuth` | useAuth returns context value when used inside provider | ✅ passed | 3 ms |
| `useFilterState` | useFilterState returns default values when URL has no params | ✅ passed | 21 ms |
| `useFilterState` | useFilterState parses URL params correctly | ✅ passed | 3 ms |
| `useFilterState` | useFilterState setFilters updates URL params | ✅ passed | 6 ms |
| `useFilterState` | useFilterState setFilters resets page to 1 when non-page params change | ✅ passed | 5 ms |
| `useFilterState` | useFilterState setFilters does NOT reset page when only page changes | ✅ passed | 3 ms |
| `useFilterState` | useFilterState removeFilter removes a single param and resets page | ✅ passed | 3 ms |
| `useFilterState` | useFilterState clearAll removes all params | ✅ passed | 7 ms |
| `useFilterState` | useFilterState setFilters removes param when value is empty string | ✅ passed | 2 ms |
| `useFilterState` | useFilterState hasActiveFilters is true when any filter param is set | ✅ passed | 2 ms |
| `api` | api service attaches Authorization header when access token exists | ✅ passed | 8 ms |
| `api` | api service does not attach Authorization header when no token exists | ✅ passed | 4 ms |
| `api` | api service clears tokens and navigates to /login on 401 when no refresh token | ✅ passed | 10 ms |
| `api` | api service does not crash when navigationRef.navigate is null on 401 | ✅ passed | 2 ms |
| `api` | api service refreshes token and retries original request on 401 | ✅ passed | 2 ms |
| `api` | api service clears tokens and redirects when refresh fails | ✅ passed | 3 ms |
| `api` | api service does not attempt refresh for auth endpoints | ✅ passed | 2 ms |
| `api` | api service does not retry infinitely if retried request also returns 401 | ✅ passed | 2 ms |
| `api` | api service only makes one refresh request for concurrent 401s | ✅ passed | 4 ms |
| `authService` | authService login calls API and stores tokens via tokenStore | ✅ passed | 6 ms |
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
| `followService` | followService followUser POSTs to /users/<id>/follow/ and returns response data | ✅ passed | 4 ms |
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
| `storyService` | storyService getStories throws on API error | ✅ passed | 2 ms |
| `storyService` | storyService getMapStories calls GET /stories/map/ with no params by default | ✅ passed | 0 ms |
| `storyService` | storyService getMapStories returns the GeoJSON FeatureCollection from the map endpoint with totalCount | ✅ passed | 0 ms |
| `storyService` | storyService getMapStories passes yearFrom, yearTo and location filter params to map API | ✅ passed | 0 ms |
| `storyService` | storyService getMapStories calls search API when q is provided and adapts results into a FeatureCollection | ✅ passed | 1 ms |
| `storyService` | storyService getMapStories passes year and location filters to search API when q and filters are combined | ✅ passed | 0 ms |
| `storyService` | storyService getMapStories throws on API error | ✅ passed | 0 ms |
| `storyService` | storyService deleteStory calls api.delete with correct URL | ✅ passed | 0 ms |
| `storyService` | storyService deleteStory throws on API error | ✅ passed | 0 ms |
| `tokenStore` | tokenStore stores and retrieves access token | ✅ passed | 6 ms |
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
| `userService` | userService updateProfile sends PATCH /users/me/ with only user fields when no profile fields given | ✅ passed | 0 ms |
| `userService` | userService updateProfile nests profile fields under 'profile' key | ✅ passed | 0 ms |
| `userService` | userService updateProfile omits 'profile' key when profileFields is empty | ✅ passed | 0 ms |
| `userService` | userService updateProfile returns response data | ✅ passed | 0 ms |
| `userService` | userService updateProfile propagates API errors | ✅ passed | 0 ms |
| `userService` | userService uploadProfilePhoto sends POST /users/me/photo/ as multipart with correct field name | ✅ passed | 1 ms |
| `userService` | userService uploadProfilePhoto propagates API errors | ✅ passed | 0 ms |
| `userService` | userService removeProfilePhoto sends DELETE /users/me/photo/ | ✅ passed | 0 ms |
| `userService` | userService removeProfilePhoto propagates API errors | ✅ passed | 0 ms |
| `FeedPage` | FeedPage shows loading skeletons while fetching | ✅ passed | 71 ms |
| `FeedPage` | FeedPage renders story cards after successful fetch | ✅ passed | 99 ms |
| `FeedPage` | FeedPage shows empty state when results are empty | ✅ passed | 39 ms |
| `FeedPage` | FeedPage shows 'no results' empty state when filters are active and results are empty | ✅ passed | 34 ms |
| `FeedPage` | FeedPage shows error state when API throws | ✅ passed | 167 ms |
| `FeedPage` | FeedPage retry button calls service again after error | ✅ passed | 160 ms |
| `FeedPage` | FeedPage shows pagination controls when stories are present | ✅ passed | 93 ms |
| `FeedPage` | FeedPage previous button is disabled on page 1 | ✅ passed | 99 ms |
| `FeedPage` | FeedPage next button is disabled when next is null | ✅ passed | 76 ms |
| `FeedPage` | FeedPage next button is enabled when next is not null | ✅ passed | 72 ms |
| `FeedPage` | FeedPage clicking next button fetches page 2 | ✅ passed | 140 ms |
| `FeedPage` | FeedPage clicking previous button fetches previous page | ✅ passed | 209 ms |
| `FeedPage` | FeedPage displays current page and total pages | ✅ passed | 32 ms |
| `FeedPage` | FeedPage shows both sort options with 'Most Recent' active by default | ✅ passed | 32 ms |
| `FeedPage` | FeedPage clicking 'Most Popular' fetches with sort_by=popular | ✅ passed | 85 ms |
| `FeedPage` | FeedPage shows 'Most Popular' as active when sort_by=popular is in URL | ✅ passed | 27 ms |
| `FeedPage` | FeedPage calls getStories with sort_by=popular from URL | ✅ passed | 15 ms |
| `FeedPage` | FeedPage clicking 'Most Recent' when on popular switches back and re-fetches | ✅ passed | 79 ms |
| `FeedPage` | FeedPage switching sort resets page to 1 | ✅ passed | 98 ms |
| `FeedPage` | FeedPage renders the page heading | ✅ passed | 23 ms |
| `FeedPage` | FeedPage each story card is a link to /stories/:id | ✅ passed | 38 ms |
| `FeedPage` | FeedPage renders the search bar | ✅ passed | 42 ms |
| `FeedPage` | FeedPage calls getStories with q param from URL | ✅ passed | 18 ms |
| `FeedPage` | FeedPage calls getStories with year filter params from URL | ✅ passed | 23 ms |
| `FeedPage` | FeedPage shows result count when filters are active and stories exist | ✅ passed | 37 ms |
| `ForgotPasswordPage` | ForgotPasswordPage renders form fields | ✅ passed | 264 ms |
| `ForgotPasswordPage` | ForgotPasswordPage shows error when email is empty | ✅ passed | 80 ms |
| `ForgotPasswordPage` | ForgotPasswordPage shows error for invalid email format | ✅ passed | 231 ms |
| `ForgotPasswordPage` | ForgotPasswordPage calls forgotPassword with email on valid submit | ✅ passed | 189 ms |
| `ForgotPasswordPage` | ForgotPasswordPage shows generic confirmation that does not reveal account existence | ✅ passed | 172 ms |
| `ForgotPasswordPage` | ForgotPasswordPage shows loading state during submission | ✅ passed | 176 ms |
| `ForgotPasswordPage` | ForgotPasswordPage shows API error from response | ✅ passed | 166 ms |
| `ForgotPasswordPage` | ForgotPasswordPage shows backend field error for email | ✅ passed | 162 ms |
| `LoginPage` | LoginPage renders login form correctly | ✅ passed | 299 ms |
| `LoginPage` | LoginPage shows validation error for empty email | ✅ passed | 88 ms |
| `LoginPage` | LoginPage shows validation error for empty password | ✅ passed | 230 ms |
| `LoginPage` | LoginPage does not submit when email format is invalid | ✅ passed | 235 ms |
| `LoginPage` | LoginPage submits form with valid credentials via auth context | ✅ passed | 258 ms |
| `LoginPage` | LoginPage shows loading state during submission | ✅ passed | 272 ms |
| `LoginPage` | LoginPage shows API error message on login failure | ✅ passed | 256 ms |
| `LoginPage` | LoginPage toggles password visibility | ✅ passed | 39 ms |
| `LoginPage` | LoginPage navigates to home on successful login | ✅ passed | 225 ms |
| `LoginPage` | LoginPage displays API error with role='alert' for accessibility | ✅ passed | 224 ms |
| `LoginPage` | LoginPage navigates to redirect path from location state after login | ✅ passed | 248 ms |
| `LoginPage` | LoginPage has link to registration page | ✅ passed | 48 ms |
| `LoginPage` | LoginPage has link to forgot password page | ✅ passed | 23 ms |
| `LoginPage` | LoginPage shows contextual message when redirected from submit-story | ✅ passed | 9 ms |
| `LoginPage` | LoginPage navigates to /submit-story after login when redirected from submit-story | ✅ passed | 227 ms |
| `LoginPage` | LoginPage shows success toast on successful login | ✅ passed | 223 ms |
| `LoginPage` | LoginPage shows error.response.data.detail when message is absent | ✅ passed | 209 ms |
| `LoginPage` | LoginPage shows hardcoded fallback when no response data is available | ✅ passed | 222 ms |
| `LoginPage` | LoginPage redirects away from login page when already authenticated | ✅ passed | 4 ms |
| `MapPage` | MapPage renders the map container | ✅ passed | 91 ms |
| `MapPage` | MapPage shows loading state while fetching | ✅ passed | 16 ms |
| `MapPage` | MapPage renders markers after successful fetch | ✅ passed | 34 ms |
| `MapPage` | MapPage shows error alert when API fails | ✅ passed | 160 ms |
| `MapPage` | MapPage retry button refetches after error | ✅ passed | 140 ms |
| `MapPage` | MapPage shows no markers when API returns an empty FeatureCollection | ✅ passed | 11 ms |
| `MapPage` | MapPage search status indicator shows story count when filters are active and results exist | ✅ passed | 29 ms |
| `MapPage` | MapPage search status indicator shows singular 'story' when exactly one result exists | ✅ passed | 17 ms |
| `MapPage` | MapPage search status indicator shows empty message when filters are active but no results exist | ✅ passed | 14 ms |
| `MapPage` | MapPage search status indicator shows cap notice when totalCount exceeds 100 with q filter | ✅ passed | 49 ms |
| `MapPage` | MapPage search status indicator does not show indicator while loading | ✅ passed | 16 ms |
| `MapPage` | MapPage search status indicator does not show indicator when no filters are active | ✅ passed | 20 ms |
| `NotFoundPage` | NotFoundPage renders the 404 heading | ✅ passed | 216 ms |
| `NotFoundPage` | NotFoundPage renders a friendly message | ✅ passed | 57 ms |
| `NotFoundPage` | NotFoundPage renders a description paragraph | ✅ passed | 13 ms |
| `NotFoundPage` | NotFoundPage renders a link back to home | ✅ passed | 22 ms |
| `NotFoundPage` | NotFoundPage navigates to home when the link is clicked | ✅ passed | 65 ms |
| `ProfileCompletionPage` | ProfileCompletionPage renders all form fields | ✅ passed | 357 ms |
| `ProfileCompletionPage` | ProfileCompletionPage renders all privacy toggles | ✅ passed | 58 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows the page title and description | ✅ passed | 22 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows errors when required fields are empty on submit | ✅ passed | 117 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows error when name is empty | ✅ passed | 217 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows error when surname is empty | ✅ passed | 179 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows error when location exceeds 255 characters | ✅ passed | 1.97 s |
| `ProfileCompletionPage` | ProfileCompletionPage accepts a valid birth date | ✅ passed | 173 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows error when a non-image file is uploaded | ✅ passed | 27 ms |
| `ProfileCompletionPage` | ProfileCompletionPage accepts a valid image file upload | ✅ passed | 30 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows photo preview after valid image upload | ✅ passed | 25 ms |
| `ProfileCompletionPage` | ProfileCompletionPage remove photo button is not shown before a photo is selected | ✅ passed | 27 ms |
| `ProfileCompletionPage` | ProfileCompletionPage remove photo button appears after a photo is selected | ✅ passed | 45 ms |
| `ProfileCompletionPage` | ProfileCompletionPage clicking remove photo clears the preview, filename, and remove button | ✅ passed | 89 ms |
| `ProfileCompletionPage` | ProfileCompletionPage submits without a photo after removing the selected file | ✅ passed | 290 ms |
| `ProfileCompletionPage` | ProfileCompletionPage calls updateCurrentUser with required fields only | ✅ passed | 213 ms |
| `ProfileCompletionPage` | ProfileCompletionPage navigates to home after successful submission with no 'from' state | ✅ passed | 252 ms |
| `ProfileCompletionPage` | ProfileCompletionPage navigates to original destination after successful submission when 'from' state exists | ✅ passed | 152 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows success toast on profile completion | ✅ passed | 176 ms |
| `ProfileCompletionPage` | ProfileCompletionPage includes optional fields when provided | ✅ passed | 426 ms |
| `ProfileCompletionPage` | ProfileCompletionPage includes profile photo in payload when a valid image is uploaded | ✅ passed | 179 ms |
| `ProfileCompletionPage` | ProfileCompletionPage sends is_name_public in profile payload | ✅ passed | 235 ms |
| `ProfileCompletionPage` | ProfileCompletionPage sends is_username_public in userFields payload | ✅ passed | 208 ms |
| `ProfileCompletionPage` | ProfileCompletionPage sends is_location_public in profile payload when toggled off | ✅ passed | 220 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows generic API error on failure | ✅ passed | 193 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows backend field errors for profile fields | ✅ passed | 159 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows loading state and disables button during submission | ✅ passed | 155 ms |
| `ProfileCompletionPage` | ProfileCompletionPage clears name error when user starts typing | ✅ passed | 69 ms |
| `ProfileCompletionPage` | ProfileCompletionPage clears surname error when user starts typing | ✅ passed | 69 ms |
| `ProfileCompletionPage` | ProfileCompletionPage skip link points to home when no 'from' state | ✅ passed | 21 ms |
| `ProfileCompletionPage` | ProfileCompletionPage skip link points to original destination when 'from' state exists | ✅ passed | 20 ms |
| `ProfilePage` | ProfilePage shows loading skeleton while fetching | ✅ passed | 63 ms |
| `ProfilePage` | ProfilePage displays user info after successful fetch | ✅ passed | 80 ms |
| `ProfilePage` | ProfilePage shows story listing coming soon message | ✅ passed | 22 ms |
| `ProfilePage` | ProfilePage shows error state on API failure | ✅ passed | 165 ms |
| `ProfilePage` | ProfilePage retry button re-fetches data after error | ✅ passed | 88 ms |
| `ProfilePage` | ProfilePage displays story count matching published_story_count | ✅ passed | 20 ms |
| `ProfilePage` | ProfilePage displays singular 'story' when published_story_count is 1 | ✅ passed | 24 ms |
| `ProfilePage` | ProfilePage hides bio when not present | ✅ passed | 23 ms |
| `ProfilePage` | ProfilePage hides total_points when zero | ✅ passed | 25 ms |
| `ProfilePage` | ProfilePage follow integration does NOT render the follow button on the user's own profile | ✅ passed | 27 ms |
| `ProfilePage` | ProfilePage follow integration renders the follow button on someone else's profile with initial state | ✅ passed | 16 ms |
| `ProfilePage` | ProfilePage follow integration displays follower and following counts from the profile payload | ✅ passed | 69 ms |
| `ProfilePage` | ProfilePage follow integration uses singular 'follower' when count is 1 | ✅ passed | 65 ms |
| `ProfilePage` | ProfilePage follow integration opens the followers sheet when the followers count is clicked | ✅ passed | 73 ms |
| `ProfilePage` | ProfilePage follow integration opens the following sheet when the following count is clicked | ✅ passed | 67 ms |
| `ProfilePage` | ProfilePage follow integration optimistically updates the follower count when follow toggles | ✅ passed | 68 ms |
| `ProfilePage` | ProfilePage follow integration defaults follower/following counts to zero when missing from payload | ✅ passed | 55 ms |
| `ProfilePage` | ProfilePage edit profile shows Edit Profile button on own profile | ✅ passed | 40 ms |
| `ProfilePage` | ProfilePage edit profile does NOT show Edit Profile button on another user's profile | ✅ passed | 32 ms |
| `ProfilePage` | ProfilePage edit profile renders EditProfileForm when Edit Profile is clicked | ✅ passed | 85 ms |
| `ProfilePage` | ProfilePage edit profile hides EditProfileForm, re-fetches public and own profile when onSave is called | ✅ passed | 113 ms |
| `ProfilePage` | ProfilePage edit profile hides EditProfileForm without re-fetching when onCancel is called | ✅ passed | 101 ms |
| `ProfilePage` | ProfilePage public profile fields renders profile photo when profile_photo is present | ✅ passed | 15 ms |
| `ProfilePage` | ProfilePage public profile fields renders first and last name when present | ✅ passed | 24 ms |
| `ProfilePage` | ProfilePage public profile fields renders full birth date when birth_date is present | ✅ passed | 19 ms |
| `ProfilePage` | ProfilePage public profile fields falls back to birth_year when only birth_year is present | ✅ passed | 17 ms |
| `ProfilePage` | ProfilePage public profile fields does not render birth info when both absent | ✅ passed | 16 ms |
| `ProfilePage` | ProfilePage own profile — birthday fallback when ownProfileData.birth_date is null falls back to profile.birth_year when own profile has no birth_date set but public | ✅ passed | 28 ms |
| `ProfilePage` | ProfilePage own profile — private field visibility shows private location on own profile | ✅ passed | 29 ms |
| `ProfilePage` | ProfilePage own profile — private field visibility shows Private badge next to private location | ✅ passed | 37 ms |
| `ProfilePage` | ProfilePage own profile — private field visibility shows private bio on own profile | ✅ passed | 38 ms |
| `ProfilePage` | ProfilePage own profile — private field visibility shows private birth date on own profile | ✅ passed | 40 ms |
| `ProfilePage` | ProfilePage own profile — private field visibility shows private name on own profile with Private badge | ✅ passed | 35 ms |
| `ProfilePage` | ProfilePage own profile — private field visibility does NOT show private fields on another user's profile | ✅ passed | 19 ms |
| `RegisterPage` | RegisterPage renders registration form with all required fields | ✅ passed | 349 ms |
| `RegisterPage` | RegisterPage shows error when username is empty | ✅ passed | 584 ms |
| `RegisterPage` | RegisterPage shows error when email is empty | ✅ passed | 393 ms |
| `RegisterPage` | RegisterPage shows error for invalid email format | ✅ passed | 448 ms |
| `RegisterPage` | RegisterPage shows error when password is empty | ✅ passed | 435 ms |
| `RegisterPage` | RegisterPage shows error when password is too short | ✅ passed | 383 ms |
| `RegisterPage` | RegisterPage shows error when password lacks uppercase letter | ✅ passed | 523 ms |
| `RegisterPage` | RegisterPage shows error when password lacks lowercase letter | ✅ passed | 442 ms |
| `RegisterPage` | RegisterPage shows error when password lacks a number | ✅ passed | 569 ms |
| `RegisterPage` | RegisterPage shows error when confirm password is empty | ✅ passed | 409 ms |
| `RegisterPage` | RegisterPage shows error when passwords do not match | ✅ passed | 553 ms |
| `RegisterPage` | RegisterPage calls register with correct arguments on valid submission | ✅ passed | 425 ms |
| `RegisterPage` | RegisterPage navigates to /verify-email after successful registration | ✅ passed | 486 ms |
| `RegisterPage` | RegisterPage passes the original destination in state when navigating to /verify-email | ✅ passed | 415 ms |
| `RegisterPage` | RegisterPage preserves URL search params in state when navigating to /verify-email | ✅ passed | 428 ms |
| `RegisterPage` | RegisterPage shows verification toast after successful registration | ✅ passed | 394 ms |
| `RegisterPage` | RegisterPage shows loading state and disables button during submission | ✅ passed | 443 ms |
| `RegisterPage` | RegisterPage shows generic API error on failure | ✅ passed | 413 ms |
| `RegisterPage` | RegisterPage shows API error with role='alert' for accessibility | ✅ passed | 421 ms |
| `RegisterPage` | RegisterPage displays backend field error for duplicate email | ✅ passed | 465 ms |
| `RegisterPage` | RegisterPage displays backend field error for duplicate username | ✅ passed | 406 ms |
| `RegisterPage` | RegisterPage clears field error when user starts typing in that field | ✅ passed | 97 ms |
| `RegisterPage` | RegisterPage toggles password visibility | ✅ passed | 32 ms |
| `RegisterPage` | RegisterPage toggles confirm password visibility | ✅ passed | 41 ms |
| `RegisterPage` | RegisterPage has a link to the login page | ✅ passed | 21 ms |
| `ResetPasswordPage` | ResetPasswordPage shows missing-token state when token path param is absent | ✅ passed | 254 ms |
| `ResetPasswordPage` | ResetPasswordPage renders form when token is present | ✅ passed | 94 ms |
| `ResetPasswordPage` | ResetPasswordPage shows error when password is empty | ✅ passed | 142 ms |
| `ResetPasswordPage` | ResetPasswordPage validates password strength rules | ✅ passed | 256 ms |
| `ResetPasswordPage` | ResetPasswordPage shows error when passwords do not match | ✅ passed | 368 ms |
| `ResetPasswordPage` | ResetPasswordPage calls resetPassword with token, password, confirmation on valid submit | ✅ passed | 247 ms |
| `ResetPasswordPage` | ResetPasswordPage navigates to /login and shows success toast on success | ✅ passed | 280 ms |
| `ResetPasswordPage` | ResetPasswordPage shows expired-token state with link to forgot-password on token error | ✅ passed | 249 ms |
| `ResetPasswordPage` | ResetPasswordPage shows backend new_password field error | ✅ passed | 281 ms |
| `ResetPasswordPage` | ResetPasswordPage shows loading state during submission | ✅ passed | 289 ms |
| `StoryDetailPage` | StoryDetailPage shows loading skeleton while fetching | ✅ passed | 85 ms |
| `StoryDetailPage` | StoryDetailPage renders story title after successful fetch | ✅ passed | 268 ms |
| `StoryDetailPage` | StoryDetailPage renders location name | ✅ passed | 31 ms |
| `StoryDetailPage` | StoryDetailPage renders formatted time period | ✅ passed | 24 ms |
| `StoryDetailPage` | StoryDetailPage renders submitted date with 'Date added' label | ✅ passed | 19 ms |
| `StoryDetailPage` | StoryDetailPage renders each narrative paragraph separately | ✅ passed | 33 ms |
| `StoryDetailPage` | StoryDetailPage shows not-found state on 404 response | ✅ passed | 15 ms |
| `StoryDetailPage` | StoryDetailPage shows error state on non-404 API failure | ✅ passed | 43 ms |
| `StoryDetailPage` | StoryDetailPage shows API error detail message when provided | ✅ passed | 17 ms |
| `StoryDetailPage` | StoryDetailPage retry button re-fetches the story after error | ✅ passed | 157 ms |
| `StoryDetailPage` | StoryDetailPage stories link is present in loaded state | ✅ passed | 84 ms |
| `StoryDetailPage` | StoryDetailPage stories link is present in not-found state | ✅ passed | 40 ms |
| `StoryDetailPage` | StoryDetailPage stories link is present in error state | ✅ passed | 53 ms |
| `StoryDetailPage` | StoryDetailPage renders contributor name as a link to their profile | ✅ passed | 40 ms |
| `StoryDetailPage` | StoryDetailPage omits contributor name when absent | ✅ passed | 29 ms |
| `StoryDetailPage` | StoryDetailPage renders images from media_items when present | ✅ passed | 52 ms |
| `StoryDetailPage` | StoryDetailPage does not render image section when media_items are absent | ✅ passed | 44 ms |
| `StoryDetailPage` | StoryDetailPage renders image, video, and audio sections when all media types present | ✅ passed | 56 ms |
| `StoryDetailPage` | StoryDetailPage renders video player for stories with video attachments | ✅ passed | 27 ms |
| `StoryDetailPage` | StoryDetailPage renders audio player for stories with audio attachments | ✅ passed | 31 ms |
| `StoryDetailPage` | StoryDetailPage renders multiple video items | ✅ passed | 38 ms |
| `StoryDetailPage` | StoryDetailPage renders multiple audio items | ✅ passed | 39 ms |
| `StoryDetailPage` | StoryDetailPage renders media sections in order: images then videos then audio | ✅ passed | 33 ms |
| `StoryDetailPage` | StoryDetailPage does not render video section when no video media items | ✅ passed | 25 ms |
| `StoryDetailPage` | StoryDetailPage does not render audio section when no audio media items | ✅ passed | 42 ms |
| `StoryDetailPage` | StoryDetailPage shows fallback when video fails to load | ✅ passed | 28 ms |
| `StoryDetailPage` | StoryDetailPage shows fallback when audio fails to load | ✅ passed | 30 ms |
| `StoryDetailPage` | StoryDetailPage shows fallback when image fails to load | ✅ passed | 66 ms |
| `StoryDetailPage` | StoryDetailPage renders map when coordinates are present | ✅ passed | 23 ms |
| `StoryDetailPage` | StoryDetailPage does not render map when coordinates are absent | ✅ passed | 27 ms |
| `StoryDetailPage` | StoryDetailPage omits location when location_name is absent | ✅ passed | 22 ms |
| `StoryDetailPage` | StoryDetailPage omits date when submitted_at is absent | ✅ passed | 34 ms |
| `StoryDetailPage` | StoryDetailPage calls getStoryById with the correct id from the URL | ✅ passed | 12 ms |
| `StoryDetailPage` | StoryDetailPage renders decade time period correctly | ✅ passed | 15 ms |
| `StoryDetailPage` | StoryDetailPage renders LikeButton with story like data | ✅ passed | 13 ms |
| `StoryDetailPage` | StoryDetailPage renders comment count from CommentSection next to like button | ✅ passed | 23 ms |
| `StoryDetailPage` | StoryDetailPage renders CommentSection with story id | ✅ passed | 16 ms |
| `StoryDetailPage` | StoryDetailPage renders year range time period correctly | ✅ passed | 17 ms |
| `StoryDetailPage` | StoryDetailPage back button navigates to map when navigated from map view | ✅ passed | 49 ms |
| `StoryDetailPage` | StoryDetailPage back button navigates to feed when no from state | ✅ passed | 48 ms |
| `StoryDetailPage` | StoryDetailPage delete story does not show delete button when user is not authenticated | ✅ passed | 37 ms |
| `StoryDetailPage` | StoryDetailPage delete story does not show delete button when user is not the owner or admin | ✅ passed | 33 ms |
| `StoryDetailPage` | StoryDetailPage delete story shows delete button when user is the story owner | ✅ passed | 40 ms |
| `StoryDetailPage` | StoryDetailPage delete story shows delete button when user is admin | ✅ passed | 43 ms |
| `StoryDetailPage` | StoryDetailPage delete story does not delete when confirmation is cancelled | ✅ passed | 141 ms |
| `StoryDetailPage` | StoryDetailPage delete story deletes story and navigates to feed on success | ✅ passed | 130 ms |
| `StoryDetailPage` | StoryDetailPage delete story shows error toast on delete failure | ✅ passed | 118 ms |
| `SubmitStoryPage` | SubmitStoryPage renders all form fields | ✅ passed | 288 ms |
| `SubmitStoryPage` | SubmitStoryPage shows validation errors when submitting empty form | ✅ passed | 136 ms |
| `SubmitStoryPage` | SubmitStoryPage shows year input for exact_year time type | ✅ passed | 23 ms |
| `SubmitStoryPage` | SubmitStoryPage shows year range inputs when year_range is selected | ✅ passed | 86 ms |
| `SubmitStoryPage` | SubmitStoryPage validates year range - start must be before end | ✅ passed | 717 ms |
| `SubmitStoryPage` | SubmitStoryPage validates year range - both years required | ✅ passed | 168 ms |
| `SubmitStoryPage` | SubmitStoryPage rejects image files that are not JPG/PNG | ✅ passed | 24 ms |
| `SubmitStoryPage` | SubmitStoryPage rejects images larger than 2MB | ✅ passed | 38 ms |
| `SubmitStoryPage` | SubmitStoryPage shows image preview for valid image | ✅ passed | 49 ms |
| `SubmitStoryPage` | SubmitStoryPage shows previews for multiple valid images | ✅ passed | 57 ms |
| `SubmitStoryPage` | SubmitStoryPage caps image selection at 3 | ✅ passed | 52 ms |
| `SubmitStoryPage` | SubmitStoryPage shows error when trying to add more than 3 images | ✅ passed | 52 ms |
| `SubmitStoryPage` | SubmitStoryPage removes an image when the remove button is clicked | ✅ passed | 108 ms |
| `SubmitStoryPage` | SubmitStoryPage submits form successfully and navigates | ✅ passed | 376 ms |
| `SubmitStoryPage` | SubmitStoryPage shows API error message on submission failure | ✅ passed | 374 ms |
| `SubmitStoryPage` | SubmitStoryPage renders the Add tag button | ✅ passed | 33 ms |
| `SubmitStoryPage` | SubmitStoryPage uploads image after story creation when image is selected | ✅ passed | 384 ms |
| `SubmitStoryPage` | SubmitStoryPage navigates and shows error toast when image upload fails after story creation | ✅ passed | 462 ms |
| `SubmitStoryPage` | SubmitStoryPage does not call uploadStoryImage when no image is selected | ✅ passed | 419 ms |
| `SubmitStoryPage` | SubmitStoryPage renders video and audio file inputs | ✅ passed | 11 ms |
| `SubmitStoryPage` | SubmitStoryPage rejects video files that are not MP4 or WebM | ✅ passed | 25 ms |
| `SubmitStoryPage` | SubmitStoryPage rejects videos larger than 50MB | ✅ passed | 28 ms |
| `SubmitStoryPage` | SubmitStoryPage rejects audio files that are not MP3, WAV, or OGG | ✅ passed | 29 ms |
| `SubmitStoryPage` | SubmitStoryPage rejects audio files larger than 10MB | ✅ passed | 41 ms |
| `SubmitStoryPage` | SubmitStoryPage uploads video after story creation when video is selected | ✅ passed | 429 ms |
| `SubmitStoryPage` | SubmitStoryPage uploads audio after story creation when audio is selected | ✅ passed | 410 ms |
| `SubmitStoryPage` | SubmitStoryPage shows error toast when video upload fails after story creation | ✅ passed | 410 ms |
| `SubmitStoryPage` | SubmitStoryPage shows error toast when audio upload fails after story creation | ✅ passed | 408 ms |
| `SubmitStoryPage` | SubmitStoryPage shows generic error toast when multiple media uploads fail | ✅ passed | 415 ms |
| `SubmitStoryPage` | SubmitStoryPage does not call uploadStoryMedia when no video or audio is selected | ✅ passed | 342 ms |
| `SubmitStoryPage` | SubmitStoryPage shows selected video filename after a valid video is added | ✅ passed | 37 ms |
| `SubmitStoryPage` | SubmitStoryPage shows selected audio filename after a valid audio is added | ✅ passed | 36 ms |
| `SubmitStoryPage` | SubmitStoryPage allows adding multiple videos up to the limit | ✅ passed | 88 ms |
| `SubmitStoryPage` | SubmitStoryPage allows adding multiple audios up to the limit | ✅ passed | 42 ms |
| `SubmitStoryPage` | SubmitStoryPage caps video selection at 3 and disables input | ✅ passed | 39 ms |
| `SubmitStoryPage` | SubmitStoryPage shows error when trying to add more than 3 videos | ✅ passed | 50 ms |
| `SubmitStoryPage` | SubmitStoryPage caps audio selection at 3 and disables input | ✅ passed | 28 ms |
| `SubmitStoryPage` | SubmitStoryPage shows error when trying to add more than 3 audio files | ✅ passed | 34 ms |
| `SubmitStoryPage` | SubmitStoryPage removes a video when the remove button is clicked | ✅ passed | 87 ms |
| `SubmitStoryPage` | SubmitStoryPage removes an audio when the remove button is clicked | ✅ passed | 94 ms |
| `SubmitStoryPage` | SubmitStoryPage uploads all selected videos after story creation | ✅ passed | 445 ms |
| `SubmitStoryPage` | SubmitStoryPage uploads all selected audio files after story creation | ✅ passed | 419 ms |
| `TagPage` | TagPage renders the tag heading from slug | ✅ passed | 220 ms |
| `TagPage` | TagPage shows story cards when stories exist | ✅ passed | 27 ms |
| `TagPage` | TagPage shows empty state when no stories match the tag | ✅ passed | 22 ms |
| `TagPage` | TagPage shows story count | ✅ passed | 21 ms |
| `TagPage` | TagPage shows error state on fetch failure | ✅ passed | 17 ms |
| `TagPage` | TagPage disables previous button on first page | ✅ passed | 47 ms |
| `TagPage` | TagPage enables next button when more pages exist | ✅ passed | 31 ms |
| `TagPage` | TagPage fetches next page when Next is clicked | ✅ passed | 93 ms |
| `TagPage` | TagPage calls getTagStories with the correct slug | ✅ passed | 23 ms |
| `VerifyEmailPage` | VerifyEmailPage redirects to /register when no email is in route state | ✅ passed | 39 ms |
| `VerifyEmailPage` | VerifyEmailPage renders 6 digit boxes and the email | ✅ passed | 205 ms |
| `VerifyEmailPage` | VerifyEmailPage disables submit until all 6 digits are entered | ✅ passed | 115 ms |
| `VerifyEmailPage` | VerifyEmailPage auto-advances focus to the next box when typing a digit | ✅ passed | 22 ms |
| `VerifyEmailPage` | VerifyEmailPage submits with email and code | ✅ passed | 131 ms |
| `VerifyEmailPage` | VerifyEmailPage auto-logs in and navigates to /complete-profile when password is in state | ✅ passed | 116 ms |
| `VerifyEmailPage` | VerifyEmailPage forwards from-state to /complete-profile after auto-login | ✅ passed | 100 ms |
| `VerifyEmailPage` | VerifyEmailPage falls back to /login when auto-login fails | ✅ passed | 100 ms |
| `VerifyEmailPage` | VerifyEmailPage navigates to /login when password is missing from route state | ✅ passed | 97 ms |
| `VerifyEmailPage` | VerifyEmailPage shows inline error for invalid code | ✅ passed | 87 ms |
| `VerifyEmailPage` | VerifyEmailPage shows resend option when code is expired | ✅ passed | 100 ms |
| `VerifyEmailPage` | VerifyEmailPage handles 429 rate limiting on submit | ✅ passed | 69 ms |
| `VerifyEmailPage` | VerifyEmailPage shows loading state during submission | ✅ passed | 82 ms |
| `VerifyEmailPage` | VerifyEmailPage resend cooldown starts 60s cooldown after a successful resend | ✅ passed | 101 ms |
| `FollowButton` | FollowButton unauthenticated visitor renders a login link instead of a toggle button | ✅ passed | 293 ms |
| `FollowButton` | FollowButton unauthenticated visitor does not call follow APIs | ✅ passed | 61 ms |
| `FollowButton` | FollowButton authenticated user, not yet following renders 'Follow' label | ✅ passed | 36 ms |
| `FollowButton` | FollowButton authenticated user, not yet following optimistically switches to 'Following' on click and calls followUser | ✅ passed | 53 ms |
| `FollowButton` | FollowButton authenticated user, not yet following invokes onChange with the new following state | ✅ passed | 23 ms |
| `FollowButton` | FollowButton authenticated user, not yet following reverts to 'Follow' and calls onChange(false) when followUser rejects | ✅ passed | 44 ms |
| `FollowButton` | FollowButton authenticated user, already following renders 'Following' label | ✅ passed | 18 ms |
| `FollowButton` | FollowButton authenticated user, already following optimistically switches to 'Follow' on click and calls unfollowUser | ✅ passed | 49 ms |
| `FollowButton` | FollowButton authenticated user, already following reverts to 'Following' when unfollowUser rejects | ✅ passed | 62 ms |
| `FollowListSheet` | FollowListSheet loads followers on open and renders them | ✅ passed | 421 ms |
| `FollowListSheet` | FollowListSheet appends the second page when 'Load more' is clicked | ✅ passed | 203 ms |
| `FollowListSheet` | FollowListSheet shows an ErrorState with retry when the initial load fails | ✅ passed | 76 ms |
| `FollowListSheet` | FollowListSheet shows an EmptyState when there are no followers | ✅ passed | 57 ms |
| `FollowListSheet` | FollowListSheet closes the sheet when a user link is clicked | ✅ passed | 82 ms |
| `FollowListSheet` | FollowListSheet uses the following endpoint in following mode and renders its empty copy | ✅ passed | 81 ms |
| `FollowListSheet` | FollowListSheet treats malformed payloads as an empty list | ✅ passed | 78 ms |
| `BookmarkButton` | BookmarkButton unauthenticated user renders the bookmark button | ✅ passed | 230 ms |
| `BookmarkButton` | BookmarkButton unauthenticated user navigates to login on click | ✅ passed | 47 ms |
| `BookmarkButton` | BookmarkButton unauthenticated user does not call addBookmark when unauthenticated | ✅ passed | 42 ms |
| `BookmarkButton` | BookmarkButton authenticated user renders 'Save story' button when not bookmarked | ✅ passed | 17 ms |
| `BookmarkButton` | BookmarkButton authenticated user renders 'Remove bookmark' button when already bookmarked | ✅ passed | 21 ms |
| `BookmarkButton` | BookmarkButton authenticated user optimistically sets bookmarked and calls addBookmark | ✅ passed | 57 ms |
| `BookmarkButton` | BookmarkButton authenticated user optimistically unsets bookmarked and calls removeBookmark | ✅ passed | 50 ms |
| `BookmarkButton` | BookmarkButton authenticated user reverts to unbookmarked on addBookmark failure | ✅ passed | 42 ms |
| `BookmarkButton` | BookmarkButton authenticated user reverts to bookmarked on removeBookmark failure | ✅ passed | 37 ms |
| `BookmarkButton` | BookmarkButton authenticated user calls onToggle with new state after successful bookmark | ✅ passed | 27 ms |
| `BookmarkButton` | BookmarkButton authenticated user calls onToggle with false after successful unbookmark | ✅ passed | 22 ms |
| `BookmarkButton` | BookmarkButton authenticated user does not call onToggle on API failure | ✅ passed | 38 ms |
| `CommentSection` | CommentSection loading and error states shows loading indicator while fetching | ✅ passed | 45 ms |
| `CommentSection` | CommentSection loading and error states shows error message when fetch fails | ✅ passed | 193 ms |
| `CommentSection` | CommentSection comment list rendering shows empty state when no comments | ✅ passed | 16 ms |
| `CommentSection` | CommentSection comment list rendering renders a list of comments with author and text | ✅ passed | 40 ms |
| `CommentSection` | CommentSection comment list rendering displays comments in reverse chronological order (most recent first) | ✅ passed | 44 ms |
| `CommentSection` | CommentSection comment list rendering shows the comment count in the heading | ✅ passed | 62 ms |
| `CommentSection` | CommentSection comment list rendering renders 'Anonymous' for comments without an author username | ✅ passed | 12 ms |
| `CommentSection` | CommentSection unauthenticated user shows a login prompt instead of the comment form | ✅ passed | 29 ms |
| `CommentSection` | CommentSection unauthenticated user login prompt links to /login | ✅ passed | 19 ms |
| `CommentSection` | CommentSection authenticated user shows the comment input form | ✅ passed | 51 ms |
| `CommentSection` | CommentSection authenticated user submits a new comment and shows it at the top | ✅ passed | 190 ms |
| `CommentSection` | CommentSection authenticated user disables submit button and shows loading state during submission | ✅ passed | 117 ms |
| `CommentSection` | CommentSection authenticated user clears the input after successful submission | ✅ passed | 113 ms |
| `CommentSection` | CommentSection authenticated user shows an error message when comment submission fails | ✅ passed | 116 ms |
| `CommentSection` | CommentSection authenticated user disables submit when text is empty | ✅ passed | 21 ms |
| `CommentSection` | CommentSection authenticated user shows delete button only on own comments | ✅ passed | 30 ms |
| `CommentSection` | CommentSection authenticated user clicking delete shows inline confirmation with Delete and Cancel buttons | ✅ passed | 110 ms |
| `CommentSection` | CommentSection authenticated user hides the trash icon while inline confirmation is open | ✅ passed | 66 ms |
| `CommentSection` | CommentSection authenticated user deletes own comment after inline confirmation | ✅ passed | 111 ms |
| `CommentSection` | CommentSection authenticated user cancelling inline confirmation keeps the comment and restores the trash icon | ✅ passed | 122 ms |
| `CommentSection` | CommentSection authenticated user shows an error message when delete fails | ✅ passed | 91 ms |
| `CommentSection` | CommentSection onUserCommentedChange callback calls onUserCommentedChange(false) when the current user has no comments | ✅ passed | 12 ms |
| `CommentSection` | CommentSection onUserCommentedChange callback calls onUserCommentedChange(true) when the current user has a comment | ✅ passed | 58 ms |
| `CommentSection` | CommentSection onUserCommentedChange callback calls onUserCommentedChange(false) when user is unauthenticated | ✅ passed | 3 ms |
| `CommentSection` | CommentSection onUserCommentedChange callback calls onUserCommentedChange(true) after the user posts a new comment | ✅ passed | 113 ms |
| `LikeButton` | LikeButton unauthenticated user displays the like count | ✅ passed | 56 ms |
| `LikeButton` | LikeButton unauthenticated user shows a login prompt instead of a toggle button | ✅ passed | 180 ms |
| `LikeButton` | LikeButton unauthenticated user login prompt links to /login | ✅ passed | 26 ms |
| `LikeButton` | LikeButton authenticated user renders a like button with the current count | ✅ passed | 39 ms |
| `LikeButton` | LikeButton authenticated user shows 'Unlike story' label when already liked | ✅ passed | 21 ms |
| `LikeButton` | LikeButton authenticated user optimistically increments count and calls likeStory on click | ✅ passed | 69 ms |
| `LikeButton` | LikeButton authenticated user optimistically decrements count and calls unlikeStory when unliking | ✅ passed | 44 ms |
| `LikeButton` | LikeButton authenticated user reverts like on API error | ✅ passed | 63 ms |
| `LikeButton` | LikeButton authenticated user reverts unlike on API error | ✅ passed | 40 ms |
| `MapPicker` | MapPicker renders the map container | ✅ passed | 29 ms |
| `MapPicker` | MapPicker does not show marker when value is null | ✅ passed | 4 ms |
| `MapPicker` | MapPicker shows marker when value is provided | ✅ passed | 5 ms |
| `MapPicker` | MapPicker displays coordinates when value is provided | ✅ passed | 9 ms |
| `MapPicker` | MapPicker shows instruction text when no location selected | ✅ passed | 5 ms |
| `MapPicker` | MapPicker calls onChange when map is clicked | ✅ passed | 5 ms |
| `MapView` | MapView renders the map container | ✅ passed | 27 ms |
| `MapView` | MapView renders a marker for each feature in the FeatureCollection | ✅ passed | 14 ms |
| `MapView` | MapView passes the FeatureCollection as-is to the GeoJSON layer | ✅ passed | 5 ms |
| `MapView` | MapView does not render a GeoJSON layer when the FeatureCollection is empty | ✅ passed | 3 ms |
| `MapView` | MapView handles a missing featureCollection prop without crashing | ✅ passed | 2 ms |
| `MapView` | MapView shows loading overlay when loading is true | ✅ passed | 133 ms |
| `MapView` | MapView hides loading overlay when loading is false | ✅ passed | 4 ms |
| `MapView` | MapView exposes the feature title in the marker element | ✅ passed | 6 ms |
| `MapView` | onEachFeature binds a popup whose HTML contains title, location, time period, and a Read more link | ✅ passed | 1 ms |
| `MapView` | onEachFeature omits the location line when location_name is missing | ✅ passed | 1 ms |
| `MapView` | StoryLinkInterceptor intercepts clicks on /stories/ anchors inside the map and navigates via react-router | ✅ passed | 110 ms |
| `StoryPopup` | StoryPopup renders title, location, and time period | ✅ passed | 46 ms |
| `StoryPopup` | StoryPopup handles missing location_name | ✅ passed | 5 ms |
| `StoryPopup` | StoryPopup 'Read more' links to the correct story URL | ✅ passed | 4 ms |
| `EditProfileForm` | EditProfileForm field pre-population pre-populates username | ✅ passed | 92 ms |
| `EditProfileForm` | EditProfileForm field pre-population pre-populates first name and last name from own profile | ✅ passed | 24 ms |
| `EditProfileForm` | EditProfileForm field pre-population pre-populates location and bio | ✅ passed | 21 ms |
| `EditProfileForm` | EditProfileForm field pre-population pre-populates birth date | ✅ passed | 15 ms |
| `EditProfileForm` | EditProfileForm field pre-population reflects privacy flags from profile — birth date switch is off (Private) | ✅ passed | 243 ms |
| `EditProfileForm` | EditProfileForm field pre-population handles missing profile gracefully with empty defaults | ✅ passed | 15 ms |
| `EditProfileForm` | EditProfileForm visibility toggles location toggle is on (Public) when is_location_public is true | ✅ passed | 54 ms |
| `EditProfileForm` | EditProfileForm visibility toggles toggles location from Public to Private on click | ✅ passed | 136 ms |
| `EditProfileForm` | EditProfileForm visibility toggles toggles name visibility and sends updated value on save | ✅ passed | 135 ms |
| `EditProfileForm` | EditProfileForm photo upload shows error for unsupported file type | ✅ passed | 37 ms |
| `EditProfileForm` | EditProfileForm photo upload shows error when file exceeds 2 MB | ✅ passed | 23 ms |
| `EditProfileForm` | EditProfileForm photo upload shows preview image when a valid file is selected | ✅ passed | 22 ms |
| `EditProfileForm` | EditProfileForm photo upload clears preview when Remove photo is clicked | ✅ passed | 61 ms |
| `EditProfileForm` | EditProfileForm bio displays character counter | ✅ passed | 12 ms |
| `EditProfileForm` | EditProfileForm bio updates counter as user types | ✅ passed | 73 ms |
| `EditProfileForm` | EditProfileForm bio shows validation error on submit when bio exceeds 500 chars | ✅ passed | 70 ms |
| `EditProfileForm` | EditProfileForm birth date validation shows error when birth date is in the future | ✅ passed | 71 ms |
| `EditProfileForm` | EditProfileForm birth date validation shows error when birth date is before 1900 | ✅ passed | 63 ms |
| `EditProfileForm` | EditProfileForm cancel calls onCancel when Cancel button is clicked | ✅ passed | 56 ms |
| `EditProfileForm` | EditProfileForm username validation shows error and blocks save when username is empty | ✅ passed | 73 ms |
| `EditProfileForm` | EditProfileForm username validation clears username error when user starts typing | ✅ passed | 110 ms |
| `EditProfileForm` | EditProfileForm save flow sends all profile fields to updateProfile | ✅ passed | 50 ms |
| `EditProfileForm` | EditProfileForm save flow calls uploadProfilePhoto before updateProfile when new photo selected | ✅ passed | 64 ms |
| `EditProfileForm` | EditProfileForm save flow calls removeProfilePhoto before updateProfile when photo removed | ✅ passed | 112 ms |
| `EditProfileForm` | EditProfileForm save flow does not call uploadProfilePhoto or removeProfilePhoto when photo unchanged | ✅ passed | 49 ms |
| `EditProfileForm` | EditProfileForm save flow shows success toast and calls onSave after successful save | ✅ passed | 45 ms |
| `EditProfileForm` | EditProfileForm save flow shows error toast when updateProfile fails | ✅ passed | 52 ms |
| `EditProfileForm` | EditProfileForm save flow disables Cancel during save | ✅ passed | 90 ms |
| `SavedStoriesTab` | SavedStoriesTab shows loading spinner while fetching | ✅ passed | 54 ms |
| `SavedStoriesTab` | SavedStoriesTab shows empty state when no bookmarks | ✅ passed | 24 ms |
| `SavedStoriesTab` | SavedStoriesTab renders story cards for each bookmark | ✅ passed | 14 ms |
| `SavedStoriesTab` | SavedStoriesTab shows total count of saved stories | ✅ passed | 7 ms |
| `SavedStoriesTab` | SavedStoriesTab shows singular 'story' for count of 1 | ✅ passed | 8 ms |
| `SavedStoriesTab` | SavedStoriesTab shows error state on fetch failure | ✅ passed | 20 ms |
| `SavedStoriesTab` | SavedStoriesTab removes story from list when un-bookmarked and shows toast | ✅ passed | 265 ms |
| `SavedStoriesTab` | SavedStoriesTab shows 'Load more' button when there is a next page | ✅ passed | 35 ms |
| `SavedStoriesTab` | SavedStoriesTab does not show 'Load more' when no next page | ✅ passed | 8 ms |
| `SavedStoriesTab` | SavedStoriesTab loads more stories when 'Load more' is clicked | ✅ passed | 63 ms |
| `SavedStoriesTab` | SavedStoriesTab calls getBookmarks with the correct userId | ✅ passed | 7 ms |
| `StoryCard` | truncateAtWord returns the original text when within the limit | ✅ passed | 2 ms |
| `StoryCard` | truncateAtWord truncates at a word boundary and appends ellipsis | ✅ passed | 0 ms |
| `StoryCard` | truncateAtWord does not cut mid-word when a space exists before the limit | ✅ passed | 0 ms |
| `StoryCard` | truncateAtWord hard-cuts a single long word with no spaces | ✅ passed | 0 ms |
| `StoryCard` | formatTimePeriod formats exact_year | ✅ passed | 0 ms |
| `StoryCard` | formatTimePeriod formats approximate_year with c. prefix | ✅ passed | 0 ms |
| `StoryCard` | formatTimePeriod formats decade | ✅ passed | 0 ms |
| `StoryCard` | formatTimePeriod formats year_range | ✅ passed | 0 ms |
| `StoryCard` | formatTimePeriod returns empty string for unknown time_type | ✅ passed | 0 ms |
| `StoryCard` | StoryCard renders the story title | ✅ passed | 76 ms |
| `StoryCard` | StoryCard renders the location name | ✅ passed | 12 ms |
| `StoryCard` | StoryCard renders the formatted time period | ✅ passed | 12 ms |
| `StoryCard` | StoryCard renders preview_text with a trailing ellipsis | ✅ passed | 16 ms |
| `StoryCard` | StoryCard renders nothing for preview when preview_text is absent | ✅ passed | 10 ms |
| `StoryCard` | StoryCard renders the contributor name | ✅ passed | 15 ms |
| `StoryCard` | StoryCard does not render contributor name when absent | ✅ passed | 5 ms |
| `StoryCard` | StoryCard card link points to /stories/:id | ✅ passed | 160 ms |
| `StoryCard` | StoryCard renders year_range time period | ✅ passed | 13 ms |
| `StoryCard` | StoryCard renders approximate_year time period | ✅ passed | 9 ms |
| `StoryCard` | StoryCard renders decade time period | ✅ passed | 8 ms |
| `StoryCard` | StoryCard renders heart as not liked by default | ✅ passed | 8 ms |
| `StoryCard` | StoryCard renders heart as liked when user_has_liked is true | ✅ passed | 7 ms |
| `ActiveFilters` | ActiveFilters renders nothing when no filters are active | ✅ passed | 19 ms |
| `ActiveFilters` | ActiveFilters shows a chip for the search query | ✅ passed | 36 ms |
| `ActiveFilters` | ActiveFilters shows a combined year range chip when both yearFrom and yearTo are set | ✅ passed | 6 ms |
| `ActiveFilters` | ActiveFilters shows 'From N' chip when only yearFrom is set | ✅ passed | 11 ms |
| `ActiveFilters` | ActiveFilters shows 'To N' chip when only yearTo is set | ✅ passed | 4 ms |
| `ActiveFilters` | ActiveFilters shows a location chip | ✅ passed | 4 ms |
| `ActiveFilters` | ActiveFilters shows multiple chips simultaneously | ✅ passed | 10 ms |
| `ActiveFilters` | ActiveFilters shows a Clear all button when any filter is active | ✅ passed | 193 ms |
| `ActiveFilters` | ActiveFilters calls onRemove('q') when search chip X is clicked | ✅ passed | 72 ms |
| `ActiveFilters` | ActiveFilters calls onRemove('year_range') when combined year chip X is clicked | ✅ passed | 58 ms |
| `ActiveFilters` | ActiveFilters calls onRemove('year_from') when From chip X is clicked | ✅ passed | 41 ms |
| `ActiveFilters` | ActiveFilters calls onRemove('location') when location chip X is clicked | ✅ passed | 41 ms |
| `ActiveFilters` | ActiveFilters calls onClearAll when Clear all button is clicked | ✅ passed | 21 ms |
| `FilterPanel` | FilterPanel renders a Filters toggle button | ✅ passed | 238 ms |
| `FilterPanel` | FilterPanel shows active filter count badge when activeCount > 0 | ✅ passed | 23 ms |
| `FilterPanel` | FilterPanel panel is initially hidden | ✅ passed | 21 ms |
| `FilterPanel` | FilterPanel opens the panel when toggle button is clicked | ✅ passed | 89 ms |
| `FilterPanel` | FilterPanel closes the panel after clicking Apply | ✅ passed | 95 ms |
| `FilterPanel` | FilterPanel calls onApply with entered values when Apply is clicked | ✅ passed | 323 ms |
| `FilterPanel` | FilterPanel shows validation error when yearFrom > yearTo | ✅ passed | 250 ms |
| `FilterPanel` | FilterPanel resets form and calls onApply with empty values when Reset filters is clicked | ✅ passed | 68 ms |
| `FilterPanel` | FilterPanel initialises form fields from props on mount | ✅ passed | 42 ms |
| `FilterPanel` | FilterPanel year fields are empty on first open (placeholder visible) | ✅ passed | 39 ms |
| `FilterPanel` | FilterPanel both inputs have min=1000 and max=2030 | ✅ passed | 32 ms |
| `FilterPanel` | FilterPanel ArrowUp on empty From year sets it to 1980 | ✅ passed | 83 ms |
| `FilterPanel` | FilterPanel ArrowUp on empty To year sets it to 2026 | ✅ passed | 57 ms |
| `FilterPanel` | FilterPanel shows validation error when year is below 1000 | ✅ passed | 139 ms |
| `FilterPanel` | FilterPanel clamps typed year above 2030 to 2030 on From year field | ✅ passed | 97 ms |
| `FilterPanel` | FilterPanel clamps typed year above 2030 to 2030 on To year field | ✅ passed | 66 ms |
| `FilterPanel` | FilterPanel does not clamp years within valid range | ✅ passed | 67 ms |
| `SearchBar` | SearchBar renders a search input | ✅ passed | 199 ms |
| `SearchBar` | SearchBar shows the defaultValue in the input | ✅ passed | 34 ms |
| `SearchBar` | SearchBar shows a clear button only when input has a value | ✅ passed | 100 ms |
| `SearchBar` | SearchBar calls onSearch with empty string when clear button is clicked | ✅ passed | 44 ms |
| `SearchBar` | SearchBar syncs input value when defaultValue prop changes | ✅ passed | 45 ms |
| `SearchBar` | SearchBar debounce behaviour (fake timers) does not call onSearch immediately after input changes | ✅ passed | 18 ms |
| `SearchBar` | SearchBar debounce behaviour (fake timers) calls onSearch after the 300 ms debounce window | ✅ passed | 13 ms |
| `SearchBar` | SearchBar debounce behaviour (fake timers) does not call onSearch on initial mount | ✅ passed | 5 ms |
| `SearchBar` | SearchBar debounce behaviour (fake timers) calls onSearch with the latest value after the user pauses typing | ✅ passed | 16 ms |
| `SearchFilter` | SearchFilter renders search bar and filters button | ✅ passed | 280 ms |
| `SearchFilter` | SearchFilter does not show active filters section when no filters are set | ✅ passed | 12 ms |
| `SearchFilter` | SearchFilter pre-populates search input from URL param q | ✅ passed | 29 ms |
| `SearchFilter` | SearchFilter pre-shows active filter chips from URL params | ✅ passed | 17 ms |
| `SearchFilter` | SearchFilter pre-shows search chip from URL param q | ✅ passed | 9 ms |
| `SearchFilter` | SearchFilter removing a chip removes it from the active filters | ✅ passed | 94 ms |
| `SearchFilter` | SearchFilter Clear all removes all active filters | ✅ passed | 76 ms |
| `SearchFilter` | SearchFilter shows year range chip after applying year filters via panel | ✅ passed | 266 ms |
| `SearchFilter` | SearchFilter shows location chip after applying location filter via panel | ✅ passed | 173 ms |
| `SearchFilter` | SearchFilter shows filter count badge on the Filters button when filters are active | ✅ passed | 28 ms |
| `SearchFilter` | SearchFilter removing the year range chip removes it and clears search input value updates | ✅ passed | 47 ms |
| `StoryDetailMap` | StoryDetailMap renders the map container | ✅ passed | 46 ms |
| `StoryDetailMap` | StoryDetailMap centers the map on the provided coordinates | ✅ passed | 8 ms |
| `StoryDetailMap` | StoryDetailMap renders a marker at the provided coordinates | ✅ passed | 4 ms |
| `StoryDetailMap` | StoryDetailMap uses zoom level 14 | ✅ passed | 3 ms |
| `StructuredData` | StructuredData renders a <script type='application/ld+json'> tag | ✅ passed | 34 ms |
| `StructuredData` | StructuredData returns null when neither story nor user is provided | ✅ passed | 2 ms |
| `StructuredData` | StructuredData escapes </script> sequences in user-supplied content | ✅ passed | 7 ms |
| `StructuredData` | StructuredData story mapping includes author.name when contributor_name is present | ✅ passed | 6 ms |
| `StructuredData` | StructuredData story mapping omits author entirely when contributor_name is null (anonymous story) | ✅ passed | 5 ms |
| `StructuredData` | StructuredData story mapping does not emit image/audio/video keys when there are no media items | ✅ passed | 6 ms |
| `StructuredData` | StructuredData story mapping does not emit keywords when tags are absent or empty | ✅ passed | 8 ms |
| `StructuredData` | StructuredData story mapping emits keywords when tags are provided | ✅ passed | 3 ms |
| `StructuredData` | StructuredData story mapping splits mixed media items into image/audio/video arrays | ✅ passed | 4 ms |
| `StructuredData` | StructuredData story mapping temporal coverage derivation exact_year yields the year as a string | ✅ passed | 4 ms |
| `StructuredData` | StructuredData story mapping temporal coverage derivation approximate_year yields the year as a string | ✅ passed | 4 ms |
| `StructuredData` | StructuredData story mapping temporal coverage derivation decade yields start/end of the decade | ✅ passed | 3 ms |
| `StructuredData` | StructuredData story mapping temporal coverage derivation year_range yields start/end | ✅ passed | 2 ms |
| `StructuredData` | StructuredData story mapping temporal coverage derivation prefers temporal_coverage_iso8601 from the API over derivation | ✅ passed | 2 ms |
| `StructuredData` | StructuredData user mapping emits Person with name and the canonical @id | ✅ passed | 3 ms |
| `StructuredData` | StructuredData user mapping omits name when username is null (privacy) | ✅ passed | 2 ms |
| `AppLayout` | AppLayout renders navbar with public links | ✅ passed | 97 ms |
| `AppLayout` | AppLayout shows Login and Register buttons when unauthenticated | ✅ passed | 24 ms |
| `AppLayout` | AppLayout shows Submit Story link for unauthenticated users | ✅ passed | 13 ms |
| `AppLayout` | AppLayout shows username linking to profile, Logout, and Submit Story when authenticated | ✅ passed | 237 ms |
| `AppLayout` | AppLayout highlights active route | ✅ passed | 13 ms |
| `AppLayout` | AppLayout calls logout and navigates to / on logout click | ✅ passed | 75 ms |
| `AppLayout` | AppLayout renders page content via Outlet | ✅ passed | 11 ms |
| `AppLayout` | AppLayout Map link carries current search params when on the Feed page | ✅ passed | 66 ms |
| `AppLayout` | AppLayout Feed link carries current search params when on the Map page | ✅ passed | 44 ms |
| `AppLayout` | AppLayout Map and Feed links use bare paths when on a non-filter page | ✅ passed | 49 ms |
| `AppLayout` | AppLayout Map and Feed links use bare paths when there are no active filters | ✅ passed | 28 ms |
| `AppLayout` | AppLayout Map link is still highlighted when filters are active on /map | ✅ passed | 15 ms |
| `AppLayout` | AppLayout Feed link is still highlighted when filters are active on / | ✅ passed | 11 ms |
| `AppLayout` | AppLayout renders mobile hamburger button | ✅ passed | 8 ms |
| `AppLayout` | AppLayout mobile drawer Login button navigates to /login | ✅ passed | 186 ms |
| `AppLayout` | AppLayout mobile drawer Register button navigates to /register | ✅ passed | 160 ms |
| `TagChip` | TagChip renders the tag name | ✅ passed | 47 ms |
| `TagChip` | TagChip renders as a link to /tags/:slug when no onRemove | ✅ passed | 161 ms |
| `TagChip` | TagChip renders a remove button when onRemove is provided | ✅ passed | 43 ms |
| `TagChip` | TagChip calls onRemove with the tag when X is clicked | ✅ passed | 56 ms |
| `TagInput` | toSlug lowercases text | ✅ passed | 2 ms |
| `TagInput` | toSlug replaces spaces with hyphens | ✅ passed | 0 ms |
| `TagInput` | toSlug removes non-alphanumeric characters | ✅ passed | 0 ms |
| `TagInput` | toSlug collapses multiple hyphens | ✅ passed | 0 ms |
| `TagInput` | toSlug strips leading/trailing hyphens | ✅ passed | 0 ms |
| `TagInput` | getTagColorClass returns a non-empty class string | ✅ passed | 0 ms |
| `TagInput` | getTagColorClass returns the same color for the same tag name | ✅ passed | 0 ms |
| `TagInput` | TagInput renders the Add tag button when fewer than 3 tags are selected | ✅ passed | 247 ms |
| `TagInput` | TagInput hides the Add tag button when 3 tags are selected | ✅ passed | 89 ms |
| `TagInput` | TagInput opens the panel and focuses the search input when Add tag is clicked | ✅ passed | 108 ms |
| `TagInput` | TagInput fetches all tags immediately when the panel opens | ✅ passed | 111 ms |
| `TagInput` | TagInput filters the list as the user types | ✅ passed | 422 ms |
| `TagInput` | TagInput calls onChange with the selected tag when an option is clicked | ✅ passed | 66 ms |
| `TagInput` | TagInput shows a Create option for text with no exact match | ✅ passed | 98 ms |
| `TagInput` | TagInput auto-formats to slug and calls createOrGetTag when Create is clicked | ✅ passed | 149 ms |
| `TagInput` | TagInput closes the panel after the 3rd tag is added | ✅ passed | 84 ms |
| `TagInput` | TagInput renders selected tags as chips with a remove button | ✅ passed | 18 ms |
| `TagInput` | TagInput calls onChange without the removed tag when X is clicked | ✅ passed | 32 ms |
| `TagInput` | TagInput excludes already-selected tags from the suggestion list | ✅ passed | 45 ms |
| `EmptyState` | EmptyState renders with default props | ✅ passed | 46 ms |
| `EmptyState` | EmptyState displays a custom title | ✅ passed | 5 ms |
| `EmptyState` | EmptyState displays a custom message | ✅ passed | 4 ms |
| `EmptyState` | EmptyState does not render CTA button when actionLabel/onAction are not provided | ✅ passed | 5 ms |
| `EmptyState` | EmptyState renders CTA button when actionLabel and onAction are provided | ✅ passed | 143 ms |
| `EmptyState` | EmptyState calls onAction when CTA button is clicked | ✅ passed | 63 ms |
| `EmptyState` | EmptyState accepts a custom icon component | ✅ passed | 8 ms |
| `EmptyState` | EmptyState does not render CTA if only actionLabel is given without onAction | ✅ passed | 5 ms |
| `ErrorState` | ErrorState renders with default props | ✅ passed | 243 ms |
| `ErrorState` | ErrorState displays a custom title | ✅ passed | 8 ms |
| `ErrorState` | ErrorState displays a custom message | ✅ passed | 6 ms |
| `ErrorState` | ErrorState does not render retry button when onRetry is not provided | ✅ passed | 6 ms |
| `ErrorState` | ErrorState renders retry button when onRetry is provided | ✅ passed | 35 ms |
| `ErrorState` | ErrorState calls onRetry when retry button is clicked | ✅ passed | 66 ms |
| `ErrorState` | ErrorState displays a custom retry label | ✅ passed | 18 ms |
| `ErrorState` | ErrorState has role=alert for accessibility | ✅ passed | 13 ms |
| `LoadingSkeleton` | Skeleton renders without crashing | ✅ passed | 44 ms |
| `LoadingSkeleton` | Skeleton has animate-pulse class | ✅ passed | 3 ms |
| `LoadingSkeleton` | Skeleton merges custom className | ✅ passed | 3 ms |
| `LoadingSkeleton` | SkeletonCard renders multiple skeleton blocks | ✅ passed | 5 ms |
| `LoadingSkeleton` | SkeletonPage renders without crashing | ✅ passed | 6 ms |
| `LoadingSpinner` | LoadingSpinner renders with default props | ✅ passed | 174 ms |
| `LoadingSpinner` | LoadingSpinner displays a custom message | ✅ passed | 8 ms |
| `LoadingSpinner` | LoadingSpinner renders screen-reader text when no message is provided | ✅ passed | 4 ms |
| `LoadingSpinner` | LoadingSpinner applies fullPage class when fullPage prop is true | ✅ passed | 3 ms |
| `LoadingSpinner` | LoadingSpinner does not apply fullPage class by default | ✅ passed | 3 ms |
| `LoadingSpinner` | LoadingSpinner merges custom className | ✅ passed | 2 ms |
| `Toaster` | Toaster renders nothing when there are no toasts | ✅ passed | 55 ms |
| `Toaster` | Toaster shows a success toast | ✅ passed | 234 ms |
| `Toaster` | Toaster shows an error toast | ✅ passed | 73 ms |
| `Toaster` | Toaster shows an info toast | ✅ passed | 43 ms |
| `Toaster` | Toaster dismisses a toast when the dismiss button is clicked | ✅ passed | 102 ms |
| `Toaster` | Toaster auto-dismisses after the specified duration | ✅ passed | 14 ms |
| `Toaster` | useToast throws when used outside ToastProvider | ✅ passed | 8 ms |

</details>

