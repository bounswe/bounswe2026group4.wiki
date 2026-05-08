# Frontend Generated Unit Test Reports

_Auto-generated: 2026-05-08 21:41 UTC — [CI run](https://github.com/bounswe/bounswe2026group4/actions/runs/25580816133)_

**[📄 View full HTML report](https://htmlpreview.github.io/?https://raw.githubusercontent.com/wiki/bounswe/bounswe2026group4/Frontend-Generated-Unit-Test-Reports.html)**

---

**✅ All passed** &nbsp;·&nbsp; 999 passed &nbsp;·&nbsp; 0 failed &nbsp;·&nbsp; 0 skipped &nbsp;·&nbsp; 999 total &nbsp;·&nbsp; 79.61 s

<details>
<summary>Full test list</summary>

| Suite | Test | Status | Duration |
|-------|------|--------|----------|
| `AuthContext` | AuthContext starts unauthenticated with no user | ✅ passed | 45 ms |
| `AuthContext` | AuthContext restores user from localStorage on mount | ✅ passed | 7 ms |
| `AuthContext` | AuthContext login updates user and authentication state | ✅ passed | 260 ms |
| `AuthContext` | AuthContext logout clears auth state and tokens | ✅ passed | 84 ms |
| `AuthContext` | AuthContext login stores user in localStorage | ✅ passed | 45 ms |
| `AuthContext` | AuthContext logout removes user from localStorage | ✅ passed | 83 ms |
| `AuthContext` | AuthContext login failure keeps isAuthenticated false and user null | ✅ passed | 30 ms |
| `AuthContext` | AuthContext clears user when auth:logout event is dispatched | ✅ passed | 35 ms |
| `ProtectedRoute` | ProtectedRoute renders children when authenticated | ✅ passed | 50 ms |
| `ProtectedRoute` | ProtectedRoute redirects to /login when unauthenticated | ✅ passed | 9 ms |
| `ProtectedRoute` | ProtectedRoute redirects to /login with from state preserving the original path | ✅ passed | 6 ms |
| `useAuth` | useAuth throws when used outside AuthProvider | ✅ passed | 19 ms |
| `useAuth` | useAuth returns context value when used inside provider | ✅ passed | 4 ms |
| `useFilterState` | useFilterState returns default values when URL has no params | ✅ passed | 23 ms |
| `useFilterState` | useFilterState parses URL params correctly | ✅ passed | 2 ms |
| `useFilterState` | useFilterState parses tags from URL as an array | ✅ passed | 2 ms |
| `useFilterState` | useFilterState hasActiveFilters is true when only tags are set | ✅ passed | 1 ms |
| `useFilterState` | useFilterState setFilters with tags array joins them as comma-separated in URL | ✅ passed | 4 ms |
| `useFilterState` | useFilterState setFilters with empty tags array removes the param | ✅ passed | 2 ms |
| `useFilterState` | useFilterState removeTag removes a single tag and keeps others | ✅ passed | 2 ms |
| `useFilterState` | useFilterState removeTag deletes the tags param when the last tag is removed | ✅ passed | 2 ms |
| `useFilterState` | useFilterState setFilters updates URL params | ✅ passed | 2 ms |
| `useFilterState` | useFilterState setFilters resets page to 1 when non-page params change | ✅ passed | 2 ms |
| `useFilterState` | useFilterState setFilters does NOT reset page when only page changes | ✅ passed | 2 ms |
| `useFilterState` | useFilterState removeFilter removes a single param and resets page | ✅ passed | 2 ms |
| `useFilterState` | useFilterState clearAll removes all params including tags | ✅ passed | 2 ms |
| `useFilterState` | useFilterState setFilters removes param when value is empty string | ✅ passed | 2 ms |
| `useFilterState` | useFilterState hasActiveFilters is true when any filter param is set | ✅ passed | 1 ms |
| `useFilterState` | useFilterState parses bbox query params as numbers | ✅ passed | 1 ms |
| `useFilterState` | useFilterState returns null for bbox params when absent from URL | ✅ passed | 1 ms |
| `useFilterState` | useFilterState parses proximity query params as numbers | ✅ passed | 1 ms |
| `useFilterState` | useFilterState returns null for proximity params when absent from URL | ✅ passed | 1 ms |
| `useFilterState` | useFilterState does not flag proximity as active when only some of latitude/longitude/radiusKm are present | ✅ passed | 1 ms |
| `useGeocoding` | useGeocoding starts with null bbox and isLoading false when query is empty | ✅ passed | 29 ms |
| `useGeocoding` | useGeocoding sets isLoading true immediately when a non-empty query is provided | ✅ passed | 8 ms |
| `useGeocoding` | useGeocoding geocodes after 600ms debounce and sets bbox | ✅ passed | 12 ms |
| `useGeocoding` | useGeocoding sets bbox to null and stops loading when Nominatim returns no result | ✅ passed | 8 ms |
| `useGeocoding` | useGeocoding sets bbox to null and stops loading on geocoding error (text fallback) | ✅ passed | 4 ms |
| `useGeocoding` | useGeocoding does not fire geocoding before the debounce window | ✅ passed | 3 ms |
| `useGeocoding` | useGeocoding resets bbox and isLoading when query is cleared | ✅ passed | 3 ms |
| `useGeocoding` | useGeocoding cancels the previous debounce timer when query changes rapidly | ✅ passed | 3 ms |
| `useLocationSuggestions` | useLocationSuggestions starts with empty suggestions, isLoading false, hasSearched false | ✅ passed | 19 ms |
| `useLocationSuggestions` | useLocationSuggestions does not fire for queries shorter than 3 characters | ✅ passed | 3 ms |
| `useLocationSuggestions` | useLocationSuggestions sets isLoading true immediately once query reaches 3 chars | ✅ passed | 3 ms |
| `useLocationSuggestions` | useLocationSuggestions fetches and returns suggestions after 300ms debounce, flips hasSearched true | ✅ passed | 5 ms |
| `useLocationSuggestions` | useLocationSuggestions returns empty array and stops loading when service returns nothing | ✅ passed | 4 ms |
| `useLocationSuggestions` | useLocationSuggestions returns empty array and stops loading on fetch error | ✅ passed | 3 ms |
| `useLocationSuggestions` | useLocationSuggestions cancels pending timer when query changes rapidly | ✅ passed | 3 ms |
| `useLocationSuggestions` | useLocationSuggestions clears suggestions and isLoading when query is cleared | ✅ passed | 3 ms |
| `useLocationSuggestions` | useLocationSuggestions cancel() empties the list and clears isLoading/hasSearched | ✅ passed | 5 ms |
| `useLocationSuggestions` | useLocationSuggestions cancel() aborts an in-flight debounce so the search never fires | ✅ passed | 3 ms |
| `useLocationSuggestions` | useLocationSuggestions cancel(query) suppresses the next search for that exact query (re-fetch guard for suggestion-select) | ✅ passed | 8 ms |
| `useLocationSuggestions` | useLocationSuggestions cancel(query) only suppresses the matching query — typing something else still searches | ✅ passed | 14 ms |
| `useNotifications` | useNotifications fetches notifications on mount when authenticated | ✅ passed | 93 ms |
| `useNotifications` | useNotifications does not fetch when unauthenticated | ✅ passed | 4 ms |
| `useNotifications` | useNotifications polls for new notifications on the configured interval | ✅ passed | 11 ms |
| `useNotifications` | useNotifications optimistically marks a single notification as read | ✅ passed | 56 ms |
| `useNotifications` | useNotifications rolls back the optimistic mark-read when the PATCH fails | ✅ passed | 55 ms |
| `useNotifications` | useNotifications marks all unread notifications as read | ✅ passed | 58 ms |
| `FeedPage` | FeedPage shows loading skeletons while fetching | ✅ passed | 97 ms |
| `FeedPage` | FeedPage renders story cards after successful fetch | ✅ passed | 98 ms |
| `FeedPage` | FeedPage shows empty state when results are empty | ✅ passed | 24 ms |
| `FeedPage` | FeedPage shows 'no results' empty state when filters are active and results are empty | ✅ passed | 38 ms |
| `FeedPage` | FeedPage shows error state when API throws | ✅ passed | 184 ms |
| `FeedPage` | FeedPage retry button calls service again after error | ✅ passed | 170 ms |
| `FeedPage` | FeedPage shows pagination controls when stories are present | ✅ passed | 120 ms |
| `FeedPage` | FeedPage previous button is disabled on page 1 | ✅ passed | 135 ms |
| `FeedPage` | FeedPage next button is disabled when next is null | ✅ passed | 109 ms |
| `FeedPage` | FeedPage next button is enabled when next is not null | ✅ passed | 73 ms |
| `FeedPage` | FeedPage clicking next button fetches page 2 | ✅ passed | 139 ms |
| `FeedPage` | FeedPage clicking previous button fetches previous page | ✅ passed | 246 ms |
| `FeedPage` | FeedPage displays current page and total pages | ✅ passed | 46 ms |
| `FeedPage` | FeedPage shows both sort options with 'Most Recent' active by default | ✅ passed | 48 ms |
| `FeedPage` | FeedPage clicking 'Most Popular' fetches with sort_by=popular | ✅ passed | 110 ms |
| `FeedPage` | FeedPage shows 'Most Popular' as active when sort_by=popular is in URL | ✅ passed | 30 ms |
| `FeedPage` | FeedPage calls getStories with sort_by=popular from URL | ✅ passed | 21 ms |
| `FeedPage` | FeedPage clicking 'Most Recent' when on popular switches back and re-fetches | ✅ passed | 97 ms |
| `FeedPage` | FeedPage switching sort resets page to 1 | ✅ passed | 97 ms |
| `FeedPage` | FeedPage renders the page heading | ✅ passed | 26 ms |
| `FeedPage` | FeedPage each story card is a link to /stories/:id | ✅ passed | 52 ms |
| `FeedPage` | FeedPage renders the search bar | ✅ passed | 30 ms |
| `FeedPage` | FeedPage calls getStories with q param from URL | ✅ passed | 18 ms |
| `FeedPage` | FeedPage calls getStories with year filter params from URL | ✅ passed | 24 ms |
| `FeedPage` | FeedPage shows result count when filters are active and stories exist | ✅ passed | 39 ms |
| `FeedPage` | FeedPage forwards latitude, longitude and radiusKm from the URL to getStories | ✅ passed | 15 ms |
| `ForgotPasswordPage` | ForgotPasswordPage renders form fields | ✅ passed | 289 ms |
| `ForgotPasswordPage` | ForgotPasswordPage shows error when email is empty | ✅ passed | 99 ms |
| `ForgotPasswordPage` | ForgotPasswordPage shows error for invalid email format | ✅ passed | 169 ms |
| `ForgotPasswordPage` | ForgotPasswordPage calls forgotPassword with email on valid submit | ✅ passed | 215 ms |
| `ForgotPasswordPage` | ForgotPasswordPage shows generic confirmation that does not reveal account existence | ✅ passed | 180 ms |
| `ForgotPasswordPage` | ForgotPasswordPage shows loading state during submission | ✅ passed | 165 ms |
| `ForgotPasswordPage` | ForgotPasswordPage shows API error from response | ✅ passed | 167 ms |
| `ForgotPasswordPage` | ForgotPasswordPage shows backend field error for email | ✅ passed | 174 ms |
| `LoginPage` | LoginPage renders login form correctly | ✅ passed | 332 ms |
| `LoginPage` | LoginPage shows validation error for empty email | ✅ passed | 124 ms |
| `LoginPage` | LoginPage shows validation error for empty password | ✅ passed | 280 ms |
| `LoginPage` | LoginPage does not submit when email format is invalid | ✅ passed | 273 ms |
| `LoginPage` | LoginPage submits form with valid credentials via auth context | ✅ passed | 306 ms |
| `LoginPage` | LoginPage shows loading state during submission | ✅ passed | 295 ms |
| `LoginPage` | LoginPage shows API error message on login failure | ✅ passed | 266 ms |
| `LoginPage` | LoginPage toggles password visibility | ✅ passed | 38 ms |
| `LoginPage` | LoginPage navigates to home on successful login | ✅ passed | 219 ms |
| `LoginPage` | LoginPage displays API error with role='alert' for accessibility | ✅ passed | 313 ms |
| `LoginPage` | LoginPage navigates to redirect path from location state after login | ✅ passed | 258 ms |
| `LoginPage` | LoginPage has link to registration page | ✅ passed | 37 ms |
| `LoginPage` | LoginPage has link to forgot password page | ✅ passed | 28 ms |
| `LoginPage` | LoginPage shows contextual message when redirected from submit-story | ✅ passed | 9 ms |
| `LoginPage` | LoginPage navigates to /submit-story after login when redirected from submit-story | ✅ passed | 228 ms |
| `LoginPage` | LoginPage shows success toast on successful login | ✅ passed | 219 ms |
| `LoginPage` | LoginPage shows error.response.data.detail when message is absent | ✅ passed | 245 ms |
| `LoginPage` | LoginPage shows hardcoded fallback when no response data is available | ✅ passed | 256 ms |
| `LoginPage` | LoginPage redirects away from login page when already authenticated | ✅ passed | 4 ms |
| `MapPage` | MapPage renders the map container | ✅ passed | 80 ms |
| `MapPage` | MapPage shows loading state while fetching | ✅ passed | 19 ms |
| `MapPage` | MapPage renders markers after successful fetch | ✅ passed | 67 ms |
| `MapPage` | MapPage shows error alert when API fails | ✅ passed | 130 ms |
| `MapPage` | MapPage retry button refetches after error | ✅ passed | 160 ms |
| `MapPage` | MapPage shows no markers when API returns an empty FeatureCollection | ✅ passed | 13 ms |
| `MapPage` | MapPage search status indicator shows story count when filters are active and results exist | ✅ passed | 66 ms |
| `MapPage` | MapPage search status indicator shows singular 'story' when exactly one result exists | ✅ passed | 27 ms |
| `MapPage` | MapPage search status indicator shows empty message when filters are active but no results exist | ✅ passed | 25 ms |
| `MapPage` | MapPage search status indicator shows cap notice when totalCount exceeds 100 with q filter | ✅ passed | 27 ms |
| `MapPage` | MapPage search status indicator does not show indicator while loading | ✅ passed | 17 ms |
| `MapPage` | MapPage search status indicator does not show indicator when no filters are active | ✅ passed | 15 ms |
| `MapPage` | MapPage proximity filter forwards latitude, longitude and radiusKm from the URL to getMapStories | ✅ passed | 22 ms |
| `MapPage` | MapPage proximity filter does not forward proximity when only a partial set is in the URL | ✅ passed | 12 ms |
| `NotFoundPage` | NotFoundPage renders the 404 heading | ✅ passed | 243 ms |
| `NotFoundPage` | NotFoundPage renders a friendly message | ✅ passed | 55 ms |
| `NotFoundPage` | NotFoundPage renders a description paragraph | ✅ passed | 10 ms |
| `NotFoundPage` | NotFoundPage renders a link back to home | ✅ passed | 22 ms |
| `NotFoundPage` | NotFoundPage navigates to home when the link is clicked | ✅ passed | 59 ms |
| `NotificationPreferencesPage` | NotificationPreferencesPage loads preferences on mount and renders all 8 type toggles plus master mute | ✅ passed | 402 ms |
| `NotificationPreferencesPage` | NotificationPreferencesPage calls updatePreferences when a per-type toggle is changed | ✅ passed | 118 ms |
| `NotificationPreferencesPage` | NotificationPreferencesPage toggling master mute disables per-type toggles and sends notifications_muted patch | ✅ passed | 83 ms |
| `NotificationPreferencesPage` | NotificationPreferencesPage rolls back optimistic state and shows a toast on save failure | ✅ passed | 89 ms |
| `NotificationPreferencesPage` | NotificationPreferencesPage shows error state when initial load fails | ✅ passed | 12 ms |
| `ProfileCompletionPage` | ProfileCompletionPage renders all form fields | ✅ passed | 368 ms |
| `ProfileCompletionPage` | ProfileCompletionPage renders all privacy toggles | ✅ passed | 42 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows the page title and description | ✅ passed | 20 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows errors when required fields are empty on submit | ✅ passed | 103 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows error when name is empty | ✅ passed | 188 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows error when surname is empty | ✅ passed | 164 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows error when location exceeds 255 characters | ✅ passed | 2.01 s |
| `ProfileCompletionPage` | ProfileCompletionPage accepts a valid birth date | ✅ passed | 204 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows error when a non-image file is uploaded | ✅ passed | 28 ms |
| `ProfileCompletionPage` | ProfileCompletionPage accepts a valid image file upload | ✅ passed | 47 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows photo preview after valid image upload | ✅ passed | 44 ms |
| `ProfileCompletionPage` | ProfileCompletionPage remove photo button is not shown before a photo is selected | ✅ passed | 39 ms |
| `ProfileCompletionPage` | ProfileCompletionPage remove photo button appears after a photo is selected | ✅ passed | 62 ms |
| `ProfileCompletionPage` | ProfileCompletionPage clicking remove photo clears the preview, filename, and remove button | ✅ passed | 107 ms |
| `ProfileCompletionPage` | ProfileCompletionPage submits without a photo after removing the selected file | ✅ passed | 276 ms |
| `ProfileCompletionPage` | ProfileCompletionPage calls updateCurrentUser with required fields only | ✅ passed | 238 ms |
| `ProfileCompletionPage` | ProfileCompletionPage navigates to home after successful submission with no 'from' state | ✅ passed | 217 ms |
| `ProfileCompletionPage` | ProfileCompletionPage navigates to original destination after successful submission when 'from' state exists | ✅ passed | 230 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows success toast on profile completion | ✅ passed | 176 ms |
| `ProfileCompletionPage` | ProfileCompletionPage includes optional fields when provided | ✅ passed | 386 ms |
| `ProfileCompletionPage` | ProfileCompletionPage includes profile photo in payload when a valid image is uploaded | ✅ passed | 229 ms |
| `ProfileCompletionPage` | ProfileCompletionPage sends is_name_public in profile payload | ✅ passed | 249 ms |
| `ProfileCompletionPage` | ProfileCompletionPage sends is_username_public in userFields payload | ✅ passed | 235 ms |
| `ProfileCompletionPage` | ProfileCompletionPage sends is_location_public in profile payload when toggled off | ✅ passed | 250 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows generic API error on failure | ✅ passed | 201 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows backend field errors for profile fields | ✅ passed | 202 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows loading state and disables button during submission | ✅ passed | 205 ms |
| `ProfileCompletionPage` | ProfileCompletionPage clears name error when user starts typing | ✅ passed | 121 ms |
| `ProfileCompletionPage` | ProfileCompletionPage clears surname error when user starts typing | ✅ passed | 105 ms |
| `ProfileCompletionPage` | ProfileCompletionPage skip link points to home when no 'from' state | ✅ passed | 27 ms |
| `ProfileCompletionPage` | ProfileCompletionPage skip link points to original destination when 'from' state exists | ✅ passed | 30 ms |
| `ProfilePage` | ProfilePage shows loading skeleton while fetching | ✅ passed | 73 ms |
| `ProfilePage` | ProfilePage displays user info after successful fetch | ✅ passed | 115 ms |
| `ProfilePage` | ProfilePage renders the published stories section with the correct userId | ✅ passed | 37 ms |
| `ProfilePage` | ProfilePage shows error state on API failure | ✅ passed | 228 ms |
| `ProfilePage` | ProfilePage retry button re-fetches data after error | ✅ passed | 174 ms |
| `ProfilePage` | ProfilePage displays story count matching published_story_count | ✅ passed | 34 ms |
| `ProfilePage` | ProfilePage displays singular 'story' when published_story_count is 1 | ✅ passed | 41 ms |
| `ProfilePage` | ProfilePage hides bio when not present | ✅ passed | 45 ms |
| `ProfilePage` | ProfilePage displays 0 points prominently when total_points is zero | ✅ passed | 33 ms |
| `ProfilePage` | ProfilePage formats large point totals with comma separators | ✅ passed | 30 ms |
| `ProfilePage` | ProfilePage renders the BadgeGrid for the profile user | ✅ passed | 38 ms |
| `ProfilePage` | ProfilePage shows a Badges section heading | ✅ passed | 100 ms |
| `ProfilePage` | ProfilePage follow integration does NOT render the follow button on the user's own profile | ✅ passed | 32 ms |
| `ProfilePage` | ProfilePage follow integration renders the follow button on someone else's profile with initial state | ✅ passed | 31 ms |
| `ProfilePage` | ProfilePage follow integration displays follower and following counts from the profile payload | ✅ passed | 109 ms |
| `ProfilePage` | ProfilePage follow integration uses singular 'follower' when count is 1 | ✅ passed | 78 ms |
| `ProfilePage` | ProfilePage follow integration opens the followers sheet when the followers count is clicked | ✅ passed | 104 ms |
| `ProfilePage` | ProfilePage follow integration opens the following sheet when the following count is clicked | ✅ passed | 101 ms |
| `ProfilePage` | ProfilePage follow integration optimistically updates the follower count when follow toggles | ✅ passed | 108 ms |
| `ProfilePage` | ProfilePage follow integration defaults follower/following counts to zero when missing from payload | ✅ passed | 69 ms |
| `ProfilePage` | ProfilePage edit profile shows Edit Profile button on own profile | ✅ passed | 62 ms |
| `ProfilePage` | ProfilePage edit profile does NOT show Edit Profile button on another user's profile | ✅ passed | 57 ms |
| `ProfilePage` | ProfilePage edit profile renders EditProfileForm when Edit Profile is clicked | ✅ passed | 96 ms |
| `ProfilePage` | ProfilePage edit profile hides EditProfileForm, re-fetches public and own profile when onSave is called | ✅ passed | 167 ms |
| `ProfilePage` | ProfilePage edit profile hides EditProfileForm without re-fetching when onCancel is called | ✅ passed | 147 ms |
| `ProfilePage` | ProfilePage public profile fields renders profile photo when profile_photo is present | ✅ passed | 22 ms |
| `ProfilePage` | ProfilePage public profile fields renders first and last name when present | ✅ passed | 31 ms |
| `ProfilePage` | ProfilePage public profile fields renders full birth date when birth_date is present | ✅ passed | 42 ms |
| `ProfilePage` | ProfilePage public profile fields falls back to birth_year when only birth_year is present | ✅ passed | 21 ms |
| `ProfilePage` | ProfilePage public profile fields does not render birth info when both absent | ✅ passed | 31 ms |
| `ProfilePage` | ProfilePage own profile — birthday fallback when ownProfileData.birth_date is null falls back to profile.birth_year when own profile has no birth_date set but public | ✅ passed | 44 ms |
| `ProfilePage` | ProfilePage own profile — private field visibility shows private location on own profile | ✅ passed | 47 ms |
| `ProfilePage` | ProfilePage own profile — private field visibility shows Private badge next to private location | ✅ passed | 67 ms |
| `ProfilePage` | ProfilePage own profile — private field visibility shows private bio on own profile | ✅ passed | 32 ms |
| `ProfilePage` | ProfilePage own profile — private field visibility shows private birth date on own profile | ✅ passed | 44 ms |
| `ProfilePage` | ProfilePage own profile — private field visibility shows private name on own profile with Private badge | ✅ passed | 59 ms |
| `ProfilePage` | ProfilePage own profile — private field visibility does NOT show private fields on another user's profile | ✅ passed | 25 ms |
| `RegisterPage` | RegisterPage renders registration form with all required fields | ✅ passed | 367 ms |
| `RegisterPage` | RegisterPage shows error when username is empty | ✅ passed | 617 ms |
| `RegisterPage` | RegisterPage shows error when email is empty | ✅ passed | 462 ms |
| `RegisterPage` | RegisterPage shows error for invalid email format | ✅ passed | 462 ms |
| `RegisterPage` | RegisterPage shows error when password is empty | ✅ passed | 417 ms |
| `RegisterPage` | RegisterPage shows error when password is too short | ✅ passed | 463 ms |
| `RegisterPage` | RegisterPage shows error when password lacks uppercase letter | ✅ passed | 527 ms |
| `RegisterPage` | RegisterPage shows error when password lacks lowercase letter | ✅ passed | 467 ms |
| `RegisterPage` | RegisterPage shows error when password lacks a number | ✅ passed | 470 ms |
| `RegisterPage` | RegisterPage shows error when confirm password is empty | ✅ passed | 369 ms |
| `RegisterPage` | RegisterPage shows error when passwords do not match | ✅ passed | 489 ms |
| `RegisterPage` | RegisterPage calls register with correct arguments on valid submission | ✅ passed | 467 ms |
| `RegisterPage` | RegisterPage navigates to /verify-email after successful registration | ✅ passed | 453 ms |
| `RegisterPage` | RegisterPage passes the original destination in state when navigating to /verify-email | ✅ passed | 475 ms |
| `RegisterPage` | RegisterPage preserves URL search params in state when navigating to /verify-email | ✅ passed | 454 ms |
| `RegisterPage` | RegisterPage shows verification toast after successful registration | ✅ passed | 553 ms |
| `RegisterPage` | RegisterPage shows loading state and disables button during submission | ✅ passed | 575 ms |
| `RegisterPage` | RegisterPage shows generic API error on failure | ✅ passed | 524 ms |
| `RegisterPage` | RegisterPage shows API error with role='alert' for accessibility | ✅ passed | 509 ms |
| `RegisterPage` | RegisterPage displays backend field error for duplicate email | ✅ passed | 484 ms |
| `RegisterPage` | RegisterPage displays backend field error for duplicate username | ✅ passed | 487 ms |
| `RegisterPage` | RegisterPage clears field error when user starts typing in that field | ✅ passed | 75 ms |
| `RegisterPage` | RegisterPage toggles password visibility | ✅ passed | 48 ms |
| `RegisterPage` | RegisterPage toggles confirm password visibility | ✅ passed | 59 ms |
| `RegisterPage` | RegisterPage has a link to the login page | ✅ passed | 25 ms |
| `ResetPasswordPage` | ResetPasswordPage shows missing-token state when token path param is absent | ✅ passed | 303 ms |
| `ResetPasswordPage` | ResetPasswordPage renders form when token is present | ✅ passed | 127 ms |
| `ResetPasswordPage` | ResetPasswordPage shows error when password is empty | ✅ passed | 139 ms |
| `ResetPasswordPage` | ResetPasswordPage validates password strength rules | ✅ passed | 270 ms |
| `ResetPasswordPage` | ResetPasswordPage shows error when passwords do not match | ✅ passed | 374 ms |
| `ResetPasswordPage` | ResetPasswordPage calls resetPassword with token, password, confirmation on valid submit | ✅ passed | 284 ms |
| `ResetPasswordPage` | ResetPasswordPage navigates to /login and shows success toast on success | ✅ passed | 326 ms |
| `ResetPasswordPage` | ResetPasswordPage shows expired-token state with link to forgot-password on token error | ✅ passed | 246 ms |
| `ResetPasswordPage` | ResetPasswordPage shows backend new_password field error | ✅ passed | 249 ms |
| `ResetPasswordPage` | ResetPasswordPage shows loading state during submission | ✅ passed | 273 ms |
| `StoryDetailPage` | StoryDetailPage shows loading skeleton while fetching | ✅ passed | 72 ms |
| `StoryDetailPage` | StoryDetailPage renders story title after successful fetch | ✅ passed | 304 ms |
| `StoryDetailPage` | StoryDetailPage renders location name | ✅ passed | 41 ms |
| `StoryDetailPage` | StoryDetailPage renders formatted time period | ✅ passed | 29 ms |
| `StoryDetailPage` | StoryDetailPage renders submitted date with 'Date added' label | ✅ passed | 32 ms |
| `StoryDetailPage` | StoryDetailPage renders each narrative paragraph separately | ✅ passed | 45 ms |
| `StoryDetailPage` | StoryDetailPage shows not-found state on 404 response | ✅ passed | 15 ms |
| `StoryDetailPage` | StoryDetailPage shows error state on non-404 API failure | ✅ passed | 38 ms |
| `StoryDetailPage` | StoryDetailPage shows API error detail message when provided | ✅ passed | 18 ms |
| `StoryDetailPage` | StoryDetailPage retry button re-fetches the story after error | ✅ passed | 149 ms |
| `StoryDetailPage` | StoryDetailPage stories link is present in loaded state | ✅ passed | 55 ms |
| `StoryDetailPage` | StoryDetailPage stories link is present in not-found state | ✅ passed | 32 ms |
| `StoryDetailPage` | StoryDetailPage stories link is present in error state | ✅ passed | 27 ms |
| `StoryDetailPage` | StoryDetailPage renders contributor name as a link to their profile | ✅ passed | 51 ms |
| `StoryDetailPage` | StoryDetailPage omits contributor name when absent | ✅ passed | 43 ms |
| `StoryDetailPage` | StoryDetailPage renders images from media_items when present | ✅ passed | 52 ms |
| `StoryDetailPage` | StoryDetailPage does not render image section when media_items are absent | ✅ passed | 39 ms |
| `StoryDetailPage` | StoryDetailPage renders image, video, and audio sections when all media types present | ✅ passed | 63 ms |
| `StoryDetailPage` | StoryDetailPage renders video player for stories with video attachments | ✅ passed | 23 ms |
| `StoryDetailPage` | StoryDetailPage renders audio player for stories with audio attachments | ✅ passed | 25 ms |
| `StoryDetailPage` | StoryDetailPage renders multiple video items | ✅ passed | 31 ms |
| `StoryDetailPage` | StoryDetailPage renders multiple audio items | ✅ passed | 32 ms |
| `StoryDetailPage` | StoryDetailPage renders media sections in order: images then videos then audio | ✅ passed | 25 ms |
| `StoryDetailPage` | StoryDetailPage does not render video section when no video media items | ✅ passed | 40 ms |
| `StoryDetailPage` | StoryDetailPage does not render audio section when no audio media items | ✅ passed | 56 ms |
| `StoryDetailPage` | StoryDetailPage shows fallback when video fails to load | ✅ passed | 43 ms |
| `StoryDetailPage` | StoryDetailPage shows fallback when audio fails to load | ✅ passed | 27 ms |
| `StoryDetailPage` | StoryDetailPage shows fallback when image fails to load | ✅ passed | 57 ms |
| `StoryDetailPage` | StoryDetailPage renders map when coordinates are present | ✅ passed | 29 ms |
| `StoryDetailPage` | StoryDetailPage does not render map when coordinates are absent | ✅ passed | 46 ms |
| `StoryDetailPage` | StoryDetailPage omits location when location_name is absent | ✅ passed | 23 ms |
| `StoryDetailPage` | StoryDetailPage omits date when submitted_at is absent | ✅ passed | 32 ms |
| `StoryDetailPage` | StoryDetailPage calls getStoryById with the correct id from the URL | ✅ passed | 14 ms |
| `StoryDetailPage` | StoryDetailPage renders decade time period correctly | ✅ passed | 19 ms |
| `StoryDetailPage` | StoryDetailPage renders LikeButton with story like data | ✅ passed | 18 ms |
| `StoryDetailPage` | StoryDetailPage renders comment count from CommentSection next to like button | ✅ passed | 27 ms |
| `StoryDetailPage` | StoryDetailPage renders CommentSection with story id | ✅ passed | 22 ms |
| `StoryDetailPage` | StoryDetailPage renders year range time period correctly | ✅ passed | 25 ms |
| `StoryDetailPage` | StoryDetailPage back button navigates to map when navigated from map view | ✅ passed | 61 ms |
| `StoryDetailPage` | StoryDetailPage back button navigates to feed when no from state | ✅ passed | 64 ms |
| `StoryDetailPage` | StoryDetailPage delete story does not show delete button when user is not authenticated | ✅ passed | 48 ms |
| `StoryDetailPage` | StoryDetailPage delete story does not show delete button when user is not the owner or admin | ✅ passed | 36 ms |
| `StoryDetailPage` | StoryDetailPage delete story shows delete button when user is the story owner | ✅ passed | 39 ms |
| `StoryDetailPage` | StoryDetailPage delete story shows delete button when user is admin | ✅ passed | 51 ms |
| `StoryDetailPage` | StoryDetailPage delete story does not delete when confirmation is cancelled | ✅ passed | 167 ms |
| `StoryDetailPage` | StoryDetailPage delete story deletes story and navigates to feed on success | ✅ passed | 153 ms |
| `StoryDetailPage` | StoryDetailPage delete story shows error toast on delete failure | ✅ passed | 150 ms |
| `StoryDetailPage` | StoryDetailPage report button renders the Flag button for unauthenticated visitors and navigates to /login on click | ✅ passed | 65 ms |
| `StoryDetailPage` | StoryDetailPage report button renders the Flag button for authenticated users | ✅ passed | 42 ms |
| `StoryDetailPage` | StoryDetailPage report button does not render the Flag button on the current user's own story | ✅ passed | 45 ms |
| `StoryDetailPage` | StoryDetailPage report button opens the report modal with the story id when Flag is clicked | ✅ passed | 60 ms |
| `SubmitStoryPage` | SubmitStoryPage renders all form fields | ✅ passed | 340 ms |
| `SubmitStoryPage` | SubmitStoryPage shows validation errors when submitting empty form | ✅ passed | 181 ms |
| `SubmitStoryPage` | SubmitStoryPage shows year input for exact_year time type | ✅ passed | 33 ms |
| `SubmitStoryPage` | SubmitStoryPage shows year range inputs when year_range is selected | ✅ passed | 120 ms |
| `SubmitStoryPage` | SubmitStoryPage validates year range - start must be before end | ✅ passed | 846 ms |
| `SubmitStoryPage` | SubmitStoryPage validates year range - both years required | ✅ passed | 117 ms |
| `SubmitStoryPage` | SubmitStoryPage rejects image files that are not JPG/PNG | ✅ passed | 17 ms |
| `SubmitStoryPage` | SubmitStoryPage rejects images larger than 2MB | ✅ passed | 27 ms |
| `SubmitStoryPage` | SubmitStoryPage shows image preview for valid image | ✅ passed | 53 ms |
| `SubmitStoryPage` | SubmitStoryPage shows previews for multiple valid images | ✅ passed | 62 ms |
| `SubmitStoryPage` | SubmitStoryPage caps image selection at 3 | ✅ passed | 55 ms |
| `SubmitStoryPage` | SubmitStoryPage shows error when trying to add more than 3 images | ✅ passed | 52 ms |
| `SubmitStoryPage` | SubmitStoryPage removes an image when the remove button is clicked | ✅ passed | 118 ms |
| `SubmitStoryPage` | SubmitStoryPage submits form successfully and navigates | ✅ passed | 410 ms |
| `SubmitStoryPage` | SubmitStoryPage shows API error message on submission failure | ✅ passed | 491 ms |
| `SubmitStoryPage` | SubmitStoryPage renders the Add tag button | ✅ passed | 59 ms |
| `SubmitStoryPage` | SubmitStoryPage uploads image after story creation when image is selected | ✅ passed | 661 ms |
| `SubmitStoryPage` | SubmitStoryPage navigates and shows error toast when image upload fails after story creation | ✅ passed | 682 ms |
| `SubmitStoryPage` | SubmitStoryPage does not call uploadStoryImage when no image is selected | ✅ passed | 512 ms |
| `SubmitStoryPage` | SubmitStoryPage renders video and audio file inputs | ✅ passed | 13 ms |
| `SubmitStoryPage` | SubmitStoryPage rejects video files that are not MP4 or WebM | ✅ passed | 17 ms |
| `SubmitStoryPage` | SubmitStoryPage rejects videos larger than 50MB | ✅ passed | 85 ms |
| `SubmitStoryPage` | SubmitStoryPage rejects audio files that are not MP3, WAV, or OGG | ✅ passed | 56 ms |
| `SubmitStoryPage` | SubmitStoryPage rejects audio files larger than 10MB | ✅ passed | 37 ms |
| `SubmitStoryPage` | SubmitStoryPage uploads video after story creation when video is selected | ✅ passed | 764 ms |
| `SubmitStoryPage` | SubmitStoryPage uploads audio after story creation when audio is selected | ✅ passed | 605 ms |
| `SubmitStoryPage` | SubmitStoryPage shows error toast when video upload fails after story creation | ✅ passed | 633 ms |
| `SubmitStoryPage` | SubmitStoryPage shows error toast when audio upload fails after story creation | ✅ passed | 550 ms |
| `SubmitStoryPage` | SubmitStoryPage shows generic error toast when multiple media uploads fail | ✅ passed | 451 ms |
| `SubmitStoryPage` | SubmitStoryPage does not call uploadStoryMedia when no video or audio is selected | ✅ passed | 450 ms |
| `SubmitStoryPage` | SubmitStoryPage shows selected video filename after a valid video is added | ✅ passed | 43 ms |
| `SubmitStoryPage` | SubmitStoryPage shows selected audio filename after a valid audio is added | ✅ passed | 45 ms |
| `SubmitStoryPage` | SubmitStoryPage allows adding multiple videos up to the limit | ✅ passed | 45 ms |
| `SubmitStoryPage` | SubmitStoryPage allows adding multiple audios up to the limit | ✅ passed | 50 ms |
| `SubmitStoryPage` | SubmitStoryPage caps video selection at 3 and disables input | ✅ passed | 40 ms |
| `SubmitStoryPage` | SubmitStoryPage shows error when trying to add more than 3 videos | ✅ passed | 48 ms |
| `SubmitStoryPage` | SubmitStoryPage caps audio selection at 3 and disables input | ✅ passed | 48 ms |
| `SubmitStoryPage` | SubmitStoryPage shows error when trying to add more than 3 audio files | ✅ passed | 36 ms |
| `SubmitStoryPage` | SubmitStoryPage removes a video when the remove button is clicked | ✅ passed | 79 ms |
| `SubmitStoryPage` | SubmitStoryPage removes an audio when the remove button is clicked | ✅ passed | 104 ms |
| `SubmitStoryPage` | SubmitStoryPage uploads all selected videos after story creation | ✅ passed | 552 ms |
| `SubmitStoryPage` | SubmitStoryPage uploads all selected audio files after story creation | ✅ passed | 469 ms |
| `SubmitStoryPage` | SubmitStoryPage contributor toggle defaults to OFF when user profile is private | ✅ passed | 26 ms |
| `SubmitStoryPage` | SubmitStoryPage contributor toggle defaults to ON when user is null | ✅ passed | 22 ms |
| `SubmitStoryPage` | SubmitStoryPage shows date and time inputs when Specific Date is selected | ✅ passed | 59 ms |
| `SubmitStoryPage` | SubmitStoryPage disables the time input until a date is chosen | ✅ passed | 54 ms |
| `SubmitStoryPage` | SubmitStoryPage requires a date when exact_date is selected | ✅ passed | 88 ms |
| `SubmitStoryPage` | SubmitStoryPage submits date_value (and optional time_value) for exact_date | ✅ passed | 415 ms |
| `TagPage` | TagPage renders the tag heading from slug | ✅ passed | 282 ms |
| `TagPage` | TagPage shows story cards when stories exist | ✅ passed | 37 ms |
| `TagPage` | TagPage shows empty state when no stories match the tag | ✅ passed | 22 ms |
| `TagPage` | TagPage shows story count | ✅ passed | 24 ms |
| `TagPage` | TagPage shows error state on fetch failure | ✅ passed | 38 ms |
| `TagPage` | TagPage disables previous button on first page | ✅ passed | 57 ms |
| `TagPage` | TagPage enables next button when more pages exist | ✅ passed | 53 ms |
| `TagPage` | TagPage fetches next page when Next is clicked | ✅ passed | 90 ms |
| `TagPage` | TagPage calls getTagStories with the correct slug | ✅ passed | 11 ms |
| `TimelinePage` | TimelinePage renders the Timeline heading | ✅ passed | 301 ms |
| `TimelinePage` | TimelinePage renders the four filter pills as a radiogroup | ✅ passed | 91 ms |
| `TimelinePage` | TimelinePage fetches with no year params on first render (default All) | ✅ passed | 17 ms |
| `TimelinePage` | TimelinePage switches to Year + entering 1875 fetches with year_from=year_to=1875 | ✅ passed | 179 ms |
| `TimelinePage` | TimelinePage Decade with 1875 fetches with year_from=1870 and year_to=1879 | ✅ passed | 158 ms |
| `TimelinePage` | TimelinePage shows empty state when count is 0 | ✅ passed | 20 ms |
| `TimelinePage` | TimelinePage shows count of stories | ✅ passed | 32 ms |
| `TimelinePage` | TimelinePage Load more button appends next page results | ✅ passed | 70 ms |
| `TimelinePage` | TimelinePage does not fire requests for partial year input (less than 4 digits) | ✅ passed | 106 ms |
| `TimelinePage` | TimelinePage does not fire a request when range mode has only one side filled | ✅ passed | 130 ms |
| `TimelinePage` | TimelinePage fires a range request when both sides are filled with 4-digit years | ✅ passed | 147 ms |
| `TimelinePage` | TimelinePage passes bbox query string params through to the service | ✅ passed | 13 ms |
| `VerifyEmailPage` | VerifyEmailPage redirects to /register when no email is in route state | ✅ passed | 58 ms |
| `VerifyEmailPage` | VerifyEmailPage renders 6 digit boxes and the email | ✅ passed | 285 ms |
| `VerifyEmailPage` | VerifyEmailPage disables submit until all 6 digits are entered | ✅ passed | 141 ms |
| `VerifyEmailPage` | VerifyEmailPage auto-advances focus to the next box when typing a digit | ✅ passed | 36 ms |
| `VerifyEmailPage` | VerifyEmailPage submits with email and code | ✅ passed | 158 ms |
| `VerifyEmailPage` | VerifyEmailPage auto-logs in and navigates to /complete-profile when password is in state | ✅ passed | 134 ms |
| `VerifyEmailPage` | VerifyEmailPage forwards from-state to /complete-profile after auto-login | ✅ passed | 133 ms |
| `VerifyEmailPage` | VerifyEmailPage falls back to /login when auto-login fails | ✅ passed | 142 ms |
| `VerifyEmailPage` | VerifyEmailPage navigates to /login when password is missing from route state | ✅ passed | 109 ms |
| `VerifyEmailPage` | VerifyEmailPage shows inline error for invalid code | ✅ passed | 104 ms |
| `VerifyEmailPage` | VerifyEmailPage shows resend option when code is expired | ✅ passed | 106 ms |
| `VerifyEmailPage` | VerifyEmailPage handles 429 rate limiting on submit | ✅ passed | 99 ms |
| `VerifyEmailPage` | VerifyEmailPage shows loading state during submission | ✅ passed | 90 ms |
| `VerifyEmailPage` | VerifyEmailPage resend cooldown starts 60s cooldown after a successful resend | ✅ passed | 103 ms |
| `api` | api service attaches Authorization header when access token exists | ✅ passed | 8 ms |
| `api` | api service does not attach Authorization header when no token exists | ✅ passed | 3 ms |
| `api` | api service clears tokens and navigates to /login on 401 when no refresh token | ✅ passed | 11 ms |
| `api` | api service does not crash when navigationRef.navigate is null on 401 | ✅ passed | 2 ms |
| `api` | api service refreshes token and retries original request on 401 | ✅ passed | 2 ms |
| `api` | api service clears tokens and redirects when refresh fails | ✅ passed | 3 ms |
| `api` | api service does not attempt refresh for auth endpoints | ✅ passed | 2 ms |
| `api` | api service does not retry infinitely if retried request also returns 401 | ✅ passed | 2 ms |
| `api` | api service only makes one refresh request for concurrent 401s | ✅ passed | 2 ms |
| `authService` | authService login calls API and stores tokens via tokenStore | ✅ passed | 7 ms |
| `authService` | authService login does not store tokens on failure | ✅ passed | 2 ms |
| `authService` | authService register calls register endpoint and returns data | ✅ passed | 0 ms |
| `authService` | authService verifyEmail posts to /auth/verify-email/ with email and code | ✅ passed | 0 ms |
| `authService` | authService verifyEmail propagates network errors | ✅ passed | 0 ms |
| `authService` | authService verifyEmail propagates server errors with response | ✅ passed | 1 ms |
| `authService` | authService resendVerificationCode posts to /auth/resend-verification/ with email | ✅ passed | 0 ms |
| `authService` | authService resendVerificationCode propagates network errors | ✅ passed | 0 ms |
| `authService` | authService resendVerificationCode propagates server errors with response | ✅ passed | 0 ms |
| `authService` | authService logout calls API with refresh token and clears tokenStore | ✅ passed | 1 ms |
| `authService` | authService logout always resolves even if API call fails | ✅ passed | 0 ms |
| `authService` | authService logout clears tokenStore even when API fails | ✅ passed | 0 ms |
| `authService` | authService forgotPassword posts email to /auth/password-reset/ | ✅ passed | 0 ms |
| `authService` | authService resetPassword posts token and new_password fields to /auth/password-reset/confirm/ | ✅ passed | 0 ms |
| `deviceLocationService` | getCurrentDeviceCoordinates returns coordinates with status 'granted' on success | ✅ passed | 4 ms |
| `deviceLocationService` | getCurrentDeviceCoordinates returns 'denied' when the browser surfaces PERMISSION_DENIED (code 1) | ✅ passed | 0 ms |
| `deviceLocationService` | getCurrentDeviceCoordinates returns 'unavailable' for non-permission errors (timeout, position unavailable) | ✅ passed | 0 ms |
| `deviceLocationService` | getCurrentDeviceCoordinates returns 'unavailable' when navigator.geolocation is missing | ✅ passed | 0 ms |
| `deviceLocationService` | getCurrentDeviceCoordinates forwards a custom timeout to getCurrentPosition options | ✅ passed | 4 ms |
| `followService` | followService followUser POSTs to /users/<id>/follow/ and returns response data | ✅ passed | 3 ms |
| `followService` | followService followUser propagates API errors | ✅ passed | 1 ms |
| `followService` | followService unfollowUser DELETEs /users/<id>/follow/ | ✅ passed | 0 ms |
| `followService` | followService unfollowUser propagates API errors | ✅ passed | 0 ms |
| `followService` | followService getFollowers GETs /users/<id>/followers/ with default pagination | ✅ passed | 0 ms |
| `followService` | followService getFollowers passes custom page and pageSize | ✅ passed | 0 ms |
| `followService` | followService getFollowers propagates API errors | ✅ passed | 0 ms |
| `followService` | followService getFollowing GETs /users/<id>/following/ with default pagination | ✅ passed | 0 ms |
| `followService` | followService getFollowing passes custom page and pageSize | ✅ passed | 0 ms |
| `followService` | followService getFollowing propagates API errors | ✅ passed | 0 ms |
| `geocodingService` | geocodeLocation returns null for empty query | ✅ passed | 3 ms |
| `geocodingService` | geocodeLocation calls the backend proxy with correct params | ✅ passed | 1 ms |
| `geocodingService` | geocodeLocation returns bounding box for a valid result | ✅ passed | 0 ms |
| `geocodingService` | geocodeLocation returns null when backend returns null | ✅ passed | 0 ms |
| `geocodingService` | geocodeLocation trims whitespace from query before sending | ✅ passed | 0 ms |
| `geocodingService` | geocodeLocation caches results and does not call the backend twice for the same query | ✅ passed | 0 ms |
| `geocodingService` | geocodeLocation throws when backend responds with an error | ✅ passed | 1 ms |
| `geocodingService` | searchLocationSuggestions returns empty array for queries shorter than 3 characters | ✅ passed | 0 ms |
| `geocodingService` | searchLocationSuggestions calls the backend proxy with correct params | ✅ passed | 0 ms |
| `geocodingService` | searchLocationSuggestions returns parsed suggestions with title, subtitle, and bbox | ✅ passed | 1 ms |
| `geocodingService` | searchLocationSuggestions filters out suggestions with no bbox (cannot be selected on the map) | ✅ passed | 0 ms |
| `geocodingService` | searchLocationSuggestions sets subtitle to undefined when backend returns null subtitle | ✅ passed | 0 ms |
| `geocodingService` | searchLocationSuggestions returns empty array when backend returns no results | ✅ passed | 0 ms |
| `geocodingService` | searchLocationSuggestions caches results and does not call the backend twice for the same query | ✅ passed | 0 ms |
| `geocodingService` | searchLocationSuggestions throws on backend error | ✅ passed | 0 ms |
| `notificationService` | notificationService getNotifications GETs /notifications/ and returns response data | ✅ passed | 5 ms |
| `notificationService` | notificationService getNotifications propagates API errors | ✅ passed | 2 ms |
| `notificationService` | notificationService markAsRead PATCHes /notifications/<id>/read/ with is_read true by default | ✅ passed | 1 ms |
| `notificationService` | notificationService markAsRead supports passing is_read explicitly | ✅ passed | 0 ms |
| `notificationService` | notificationService markAllAsRead fans out PATCH calls for each id | ✅ passed | 1 ms |
| `notificationService` | notificationService markAllAsRead does nothing when given an empty array | ✅ passed | 0 ms |
| `notificationService` | notificationService getPreferences GETs /notifications/preferences/ | ✅ passed | 0 ms |
| `notificationService` | notificationService updatePreferences PATCHes /notifications/preferences/ with the payload | ✅ passed | 0 ms |
| `reportService` | reportService reportContent POSTs to /reports/ with snake_case body and returns response data | ✅ passed | 3 ms |
| `reportService` | reportService reportContent defaults description to empty string when omitted | ✅ passed | 0 ms |
| `reportService` | reportService reportContent propagates API errors | ✅ passed | 1 ms |
| `storyService` | storyService getStories returns paginated response from API | ✅ passed | 3 ms |
| `storyService` | storyService getStories calls GET /stories/feed/ with default params when no q is provided | ✅ passed | 1 ms |
| `storyService` | storyService getStories passes custom page param to feed API | ✅ passed | 0 ms |
| `storyService` | storyService getStories passes custom pageSize to feed API | ✅ passed | 0 ms |
| `storyService` | storyService getStories passes yearFrom and yearTo filter params to feed API | ✅ passed | 0 ms |
| `storyService` | storyService getStories passes location filter param to feed API | ✅ passed | 0 ms |
| `storyService` | storyService getStories calls GET /stories/search/ with q param when q is provided | ✅ passed | 0 ms |
| `storyService` | storyService getStories trims whitespace from q before calling search API | ✅ passed | 0 ms |
| `storyService` | storyService getStories passes year and location filters to search API when q and filters are combined | ✅ passed | 0 ms |
| `storyService` | storyService getStories passes bbox params to search API instead of text location when bbox is provided | ✅ passed | 0 ms |
| `storyService` | storyService getStories falls back to text location param when no bbox is provided (feed) | ✅ passed | 0 ms |
| `storyService` | storyService getStories passes bbox params to feed API instead of text location when bbox is provided | ✅ passed | 0 ms |
| `storyService` | storyService getStories passes proximity params to feed API when latitude, longitude and radiusKm are all provided | ✅ passed | 0 ms |
| `storyService` | storyService getStories omits proximity params when only a partial set is provided | ✅ passed | 0 ms |
| `storyService` | storyService getStories passes proximity params alongside q to the search API | ✅ passed | 0 ms |
| `storyService` | storyService getStories uses feed API when q is empty string | ✅ passed | 1 ms |
| `storyService` | storyService getStories throws on API error | ✅ passed | 1 ms |
| `storyService` | storyService getMapStories calls GET /stories/map/ with no params by default | ✅ passed | 0 ms |
| `storyService` | storyService getMapStories returns the GeoJSON FeatureCollection from the map endpoint with totalCount | ✅ passed | 0 ms |
| `storyService` | storyService getMapStories passes yearFrom, yearTo and location filter params to map API | ✅ passed | 0 ms |
| `storyService` | storyService getMapStories calls search API when q is provided and adapts results into a FeatureCollection | ✅ passed | 1 ms |
| `storyService` | storyService getMapStories passes year and location filters to search API when q and filters are combined | ✅ passed | 0 ms |
| `storyService` | storyService getMapStories passes bbox params to map search API when bbox is provided | ✅ passed | 0 ms |
| `storyService` | storyService getMapStories passes bbox params to map endpoint when no q is provided | ✅ passed | 0 ms |
| `storyService` | storyService getMapStories falls back to text location on map endpoint when no bbox is provided | ✅ passed | 0 ms |
| `storyService` | storyService getMapStories passes proximity params to map API when latitude, longitude and radiusKm are all provided | ✅ passed | 0 ms |
| `storyService` | storyService getMapStories throws on API error | ✅ passed | 0 ms |
| `storyService` | storyService deleteStory calls api.delete with correct URL | ✅ passed | 0 ms |
| `storyService` | storyService deleteStory throws on API error | ✅ passed | 0 ms |
| `timelineService` | timelineService calls GET /stories/timeline/ and returns response data | ✅ passed | 5 ms |
| `timelineService` | timelineService converts camelCase args to snake_case query params | ✅ passed | 0 ms |
| `timelineService` | timelineService omits undefined params | ✅ passed | 0 ms |
| `timelineService` | timelineService passes bbox params through | ✅ passed | 0 ms |
| `timelineService` | timelineService throws on API error | ✅ passed | 2 ms |
| `tokenStore` | tokenStore stores and retrieves access token | ✅ passed | 11 ms |
| `tokenStore` | tokenStore stores and retrieves refresh token | ✅ passed | 0 ms |
| `tokenStore` | tokenStore clear() resets both tokens to null | ✅ passed | 1 ms |
| `tokenStore` | tokenStore clear() dispatches auth:logout event on window | ✅ passed | 1 ms |
| `tokenStore` | tokenStore setAccessToken persists to localStorage | ✅ passed | 2 ms |
| `tokenStore` | tokenStore setRefreshToken persists to localStorage | ✅ passed | 0 ms |
| `tokenStore` | tokenStore clear() removes tokens and user from localStorage | ✅ passed | 0 ms |
| `tokenStore` | tokenStore reads tokens from localStorage on module load | ✅ passed | 0 ms |
| `userService` | userService getPublicProfile calls GET /users/<id>/ and returns data | ✅ passed | 5 ms |
| `userService` | userService getPublicProfile propagates API errors | ✅ passed | 2 ms |
| `userService` | userService getProfile (alias) is the same function as getPublicProfile | ✅ passed | 0 ms |
| `userService` | userService getOwnProfile calls GET /users/me/ and returns the unwrapped user object | ✅ passed | 0 ms |
| `userService` | userService updateProfile sends PATCH /users/me/ with only user fields when no profile fields given | ✅ passed | 1 ms |
| `userService` | userService updateProfile nests profile fields under 'profile' key | ✅ passed | 0 ms |
| `userService` | userService updateProfile omits 'profile' key when profileFields is empty | ✅ passed | 0 ms |
| `userService` | userService updateProfile returns response data | ✅ passed | 0 ms |
| `userService` | userService updateProfile propagates API errors | ✅ passed | 0 ms |
| `userService` | userService uploadProfilePhoto sends POST /users/me/photo/ as multipart with correct field name | ✅ passed | 2 ms |
| `userService` | userService uploadProfilePhoto propagates API errors | ✅ passed | 0 ms |
| `userService` | userService removeProfilePhoto sends DELETE /users/me/photo/ | ✅ passed | 0 ms |
| `userService` | userService removeProfilePhoto propagates API errors | ✅ passed | 0 ms |
| `userService` | userService getUserBadges calls GET /users/<id>/badges/ with page_size=100 on the first page | ✅ passed | 1 ms |
| `userService` | userService getUserBadges walks the `next` link until exhausted and concatenates results | ✅ passed | 1 ms |
| `userService` | userService getUserBadges returns an empty array when no badges are awarded | ✅ passed | 0 ms |
| `userService` | userService getUserBadges propagates API errors | ✅ passed | 0 ms |
| `userService` | userService deleteAccount sends DELETE /users/me/ with password, hard_delete=true, and the refresh token | ✅ passed | 0 ms |
| `userService` | userService deleteAccount sends hard_delete=false when stories should be anonymised (hardDelete=false) | ✅ passed | 1 ms |
| `userService` | userService deleteAccount forwards an empty refresh token when none is stored | ✅ passed | 0 ms |
| `userService` | userService deleteAccount propagates API errors (e.g., wrong password 400) | ✅ passed | 0 ms |
| `edtf` | toEDTF formats exact_year as a plain year | ✅ passed | 2 ms |
| `edtf` | toEDTF formats approximate_year with the EDTF '~' suffix | ✅ passed | 0 ms |
| `edtf` | toEDTF formats decade as the EDTF 'X' form | ✅ passed | 0 ms |
| `edtf` | toEDTF formats year_range as start/end | ✅ passed | 0 ms |
| `edtf` | toEDTF formats exact_date without a time as YYYY-MM-DD | ✅ passed | 0 ms |
| `edtf` | toEDTF formats exact_date with a time as YYYY-MM-DDTHH:MM | ✅ passed | 0 ms |
| `edtf` | toEDTF returns undefined for missing required fields | ✅ passed | 0 ms |
| `edtf` | toISO8601 renders approximate_year as the bare year (lossy) | ✅ passed | 0 ms |
| `edtf` | toISO8601 renders a decade as a closed ISO 8601 interval | ✅ passed | 0 ms |
| `edtf` | toISO8601 renders year_range identically to EDTF | ✅ passed | 0 ms |
| `edtf` | toISO8601 renders exact_date and exact_year unchanged | ✅ passed | 0 ms |
| `notificationFormat` | getNotificationIcon returns the correct icon component for each known type | ✅ passed | 3 ms |
| `notificationFormat` | getNotificationIcon falls back to Bell for unknown types | ✅ passed | 0 ms |
| `notificationFormat` | getNotificationRoute routes to actor profile for new_follower | ✅ passed | 0 ms |
| `notificationFormat` | getNotificationRoute routes to story page when story_id present | ✅ passed | 0 ms |
| `notificationFormat` | getNotificationRoute routes to comment anchor when both story and comment present | ✅ passed | 0 ms |
| `notificationFormat` | getNotificationRoute routes to /profile for badge_earned without story context | ✅ passed | 0 ms |
| `notificationFormat` | getNotificationRoute returns null when no useful target exists | ✅ passed | 0 ms |
| `notificationFormat` | formatRelativeTime returns 'Just now' for recent timestamps | ✅ passed | 3 ms |
| `notificationFormat` | formatRelativeTime returns minutes for under-an-hour values | ✅ passed | 1 ms |
| `notificationFormat` | formatRelativeTime returns hours for under-a-day values | ✅ passed | 0 ms |
| `notificationFormat` | formatRelativeTime returns 'Yesterday' for one-day-old timestamps | ✅ passed | 0 ms |
| `notificationFormat` | formatRelativeTime returns days for 2–6 day old timestamps | ✅ passed | 0 ms |
| `notificationFormat` | formatRelativeTime returns a locale date for week-old or older timestamps | ✅ passed | 23 ms |
| `notificationFormat` | formatRelativeTime returns empty string for falsy or invalid input | ✅ passed | 0 ms |
| `notificationFormat` | NOTIFICATION_TYPES covers all 8 backend notification types | ✅ passed | 2 ms |
| `AppLayout` | AppLayout renders navbar with public links | ✅ passed | 104 ms |
| `AppLayout` | AppLayout shows Login and Register buttons when unauthenticated | ✅ passed | 22 ms |
| `AppLayout` | AppLayout shows Submit Story link for unauthenticated users | ✅ passed | 16 ms |
| `AppLayout` | AppLayout shows username linking to profile, Logout, and Submit Story when authenticated | ✅ passed | 300 ms |
| `AppLayout` | AppLayout highlights active route | ✅ passed | 20 ms |
| `AppLayout` | AppLayout calls logout and navigates to / on logout click | ✅ passed | 108 ms |
| `AppLayout` | AppLayout renders page content via Outlet | ✅ passed | 14 ms |
| `AppLayout` | AppLayout Map link carries current search params when on the Feed page | ✅ passed | 92 ms |
| `AppLayout` | AppLayout Feed link carries current search params when on the Map page | ✅ passed | 72 ms |
| `AppLayout` | AppLayout Map and Feed links use bare paths when on a non-filter page | ✅ passed | 60 ms |
| `AppLayout` | AppLayout Map and Feed links use bare paths when there are no active filters | ✅ passed | 43 ms |
| `AppLayout` | AppLayout Map link is still highlighted when filters are active on /map | ✅ passed | 16 ms |
| `AppLayout` | AppLayout Feed link is still highlighted when filters are active on / | ✅ passed | 12 ms |
| `AppLayout` | AppLayout renders mobile hamburger button | ✅ passed | 12 ms |
| `AppLayout` | AppLayout mobile drawer Login button navigates to /login | ✅ passed | 181 ms |
| `AppLayout` | AppLayout mobile drawer Register button navigates to /register | ✅ passed | 213 ms |
| `FollowButton` | FollowButton unauthenticated visitor renders a login link instead of a toggle button | ✅ passed | 237 ms |
| `FollowButton` | FollowButton unauthenticated visitor does not call follow APIs | ✅ passed | 46 ms |
| `FollowButton` | FollowButton authenticated user, not yet following renders 'Follow' label | ✅ passed | 23 ms |
| `FollowButton` | FollowButton authenticated user, not yet following optimistically switches to 'Following' on click and calls followUser | ✅ passed | 45 ms |
| `FollowButton` | FollowButton authenticated user, not yet following invokes onChange with the new following state | ✅ passed | 25 ms |
| `FollowButton` | FollowButton authenticated user, not yet following reverts to 'Follow' and calls onChange(false) when followUser rejects | ✅ passed | 34 ms |
| `FollowButton` | FollowButton authenticated user, already following renders 'Following' label | ✅ passed | 14 ms |
| `FollowButton` | FollowButton authenticated user, already following optimistically switches to 'Follow' on click and calls unfollowUser | ✅ passed | 27 ms |
| `FollowButton` | FollowButton authenticated user, already following reverts to 'Following' when unfollowUser rejects | ✅ passed | 43 ms |
| `FollowListSheet` | FollowListSheet loads followers on open and renders them | ✅ passed | 444 ms |
| `FollowListSheet` | FollowListSheet appends the second page when 'Load more' is clicked | ✅ passed | 196 ms |
| `FollowListSheet` | FollowListSheet shows an ErrorState with retry when the initial load fails | ✅ passed | 64 ms |
| `FollowListSheet` | FollowListSheet shows an EmptyState when there are no followers | ✅ passed | 63 ms |
| `FollowListSheet` | FollowListSheet closes the sheet when a user link is clicked | ✅ passed | 93 ms |
| `FollowListSheet` | FollowListSheet uses the following endpoint in following mode and renders its empty copy | ✅ passed | 55 ms |
| `FollowListSheet` | FollowListSheet treats malformed payloads as an empty list | ✅ passed | 53 ms |
| `BookmarkButton` | BookmarkButton unauthenticated user renders the bookmark button | ✅ passed | 227 ms |
| `BookmarkButton` | BookmarkButton unauthenticated user navigates to login on click | ✅ passed | 36 ms |
| `BookmarkButton` | BookmarkButton unauthenticated user does not call addBookmark when unauthenticated | ✅ passed | 35 ms |
| `BookmarkButton` | BookmarkButton authenticated user renders 'Save story' button when not bookmarked | ✅ passed | 18 ms |
| `BookmarkButton` | BookmarkButton authenticated user renders 'Remove bookmark' button when already bookmarked | ✅ passed | 18 ms |
| `BookmarkButton` | BookmarkButton authenticated user optimistically sets bookmarked and calls addBookmark | ✅ passed | 40 ms |
| `BookmarkButton` | BookmarkButton authenticated user optimistically unsets bookmarked and calls removeBookmark | ✅ passed | 45 ms |
| `BookmarkButton` | BookmarkButton authenticated user reverts to unbookmarked on addBookmark failure | ✅ passed | 46 ms |
| `BookmarkButton` | BookmarkButton authenticated user reverts to bookmarked on removeBookmark failure | ✅ passed | 52 ms |
| `BookmarkButton` | BookmarkButton authenticated user calls onToggle with new state after successful bookmark | ✅ passed | 29 ms |
| `BookmarkButton` | BookmarkButton authenticated user calls onToggle with false after successful unbookmark | ✅ passed | 19 ms |
| `BookmarkButton` | BookmarkButton authenticated user does not call onToggle on API failure | ✅ passed | 25 ms |
| `CommentSection` | CommentSection loading and error states shows loading indicator while fetching | ✅ passed | 56 ms |
| `CommentSection` | CommentSection loading and error states shows error message when fetch fails | ✅ passed | 185 ms |
| `CommentSection` | CommentSection comment list rendering shows empty state when no comments | ✅ passed | 16 ms |
| `CommentSection` | CommentSection comment list rendering renders a list of comments with author and text | ✅ passed | 62 ms |
| `CommentSection` | CommentSection comment list rendering displays comments in reverse chronological order (most recent first) | ✅ passed | 80 ms |
| `CommentSection` | CommentSection comment list rendering shows the comment count in the heading | ✅ passed | 65 ms |
| `CommentSection` | CommentSection comment list rendering renders 'Anonymous' for comments without an author username | ✅ passed | 16 ms |
| `CommentSection` | CommentSection comment list rendering does not render a profile link for anonymous comments | ✅ passed | 12 ms |
| `CommentSection` | CommentSection unauthenticated user shows a login prompt instead of the comment form | ✅ passed | 36 ms |
| `CommentSection` | CommentSection unauthenticated user login prompt links to /login | ✅ passed | 31 ms |
| `CommentSection` | CommentSection authenticated user shows the comment input form | ✅ passed | 41 ms |
| `CommentSection` | CommentSection authenticated user submits a new comment and shows it at the top | ✅ passed | 262 ms |
| `CommentSection` | CommentSection authenticated user disables submit button and shows loading state during submission | ✅ passed | 130 ms |
| `CommentSection` | CommentSection authenticated user clears the input after successful submission | ✅ passed | 145 ms |
| `CommentSection` | CommentSection authenticated user shows an error message when comment submission fails | ✅ passed | 129 ms |
| `CommentSection` | CommentSection authenticated user disables submit when text is empty | ✅ passed | 18 ms |
| `CommentSection` | CommentSection authenticated user shows delete button only on own comments | ✅ passed | 39 ms |
| `CommentSection` | CommentSection authenticated user clicking delete shows inline confirmation with Delete and Cancel buttons | ✅ passed | 111 ms |
| `CommentSection` | CommentSection authenticated user hides the trash icon while inline confirmation is open | ✅ passed | 90 ms |
| `CommentSection` | CommentSection authenticated user deletes own comment after inline confirmation | ✅ passed | 89 ms |
| `CommentSection` | CommentSection authenticated user cancelling inline confirmation keeps the comment and restores the trash icon | ✅ passed | 127 ms |
| `CommentSection` | CommentSection authenticated user shows an error message when delete fails | ✅ passed | 113 ms |
| `CommentSection` | CommentSection report button renders the Flag button for unauthenticated visitors and navigates to /login on click | ✅ passed | 44 ms |
| `CommentSection` | CommentSection report button renders a Flag button only on comments not owned by the current user | ✅ passed | 47 ms |
| `CommentSection` | CommentSection report button opens the report modal with the comment id when Flag is clicked | ✅ passed | 38 ms |
| `CommentSection` | CommentSection report button does not render the Flag button on the current user's own comment | ✅ passed | 38 ms |
| `CommentSection` | CommentSection onUserCommentedChange callback calls onUserCommentedChange(false) when the current user has no comments | ✅ passed | 6 ms |
| `CommentSection` | CommentSection onUserCommentedChange callback calls onUserCommentedChange(true) when the current user has a comment | ✅ passed | 55 ms |
| `CommentSection` | CommentSection onUserCommentedChange callback calls onUserCommentedChange(false) when user is unauthenticated | ✅ passed | 6 ms |
| `CommentSection` | CommentSection onUserCommentedChange callback calls onUserCommentedChange(true) after the user posts a new comment | ✅ passed | 102 ms |
| `LikeButton` | LikeButton unauthenticated user displays the like count | ✅ passed | 50 ms |
| `LikeButton` | LikeButton unauthenticated user shows a login prompt instead of a toggle button | ✅ passed | 219 ms |
| `LikeButton` | LikeButton unauthenticated user login prompt links to /login | ✅ passed | 28 ms |
| `LikeButton` | LikeButton authenticated user renders a like button with the current count | ✅ passed | 55 ms |
| `LikeButton` | LikeButton authenticated user shows 'Unlike story' label when already liked | ✅ passed | 21 ms |
| `LikeButton` | LikeButton authenticated user optimistically increments count and calls likeStory on click | ✅ passed | 41 ms |
| `LikeButton` | LikeButton authenticated user optimistically decrements count and calls unlikeStory when unliking | ✅ passed | 27 ms |
| `LikeButton` | LikeButton authenticated user reverts like on API error | ✅ passed | 59 ms |
| `LikeButton` | LikeButton authenticated user reverts unlike on API error | ✅ passed | 45 ms |
| `MapPicker` | MapPicker — base behaviour renders the map container | ✅ passed | 60 ms |
| `MapPicker` | MapPicker — base behaviour does not show marker when value is null | ✅ passed | 6 ms |
| `MapPicker` | MapPicker — base behaviour shows marker when value is provided | ✅ passed | 5 ms |
| `MapPicker` | MapPicker — base behaviour displays coordinates when value is provided | ✅ passed | 9 ms |
| `MapPicker` | MapPicker — base behaviour shows instruction text when no location selected | ✅ passed | 4 ms |
| `MapPicker` | MapPicker — base behaviour calls onChange when the map is clicked (manual pin drop) | ✅ passed | 6 ms |
| `MapPicker` | MapPicker — location search & autocomplete does not call the suggestions service for queries shorter than 3 chars | ✅ passed | 13 ms |
| `MapPicker` | MapPicker — location search & autocomplete debounces the suggestions request (no fetch within 300ms) | ✅ passed | 19 ms |
| `MapPicker` | MapPicker — location search & autocomplete renders suggestions after the debounce window | ✅ passed | 129 ms |
| `MapPicker` | MapPicker — location search & autocomplete on suggestion select: updates form coords with bbox centre and pans the map | ✅ passed | 22 ms |
| `MapPicker` | MapPicker — location search & autocomplete does not pan the map when the user manually drops a pin | ✅ passed | 5 ms |
| `MapPicker` | MapPicker — location search & autocomplete shows a 'No results found' message when the query is 3+ chars and the API returns nothing | ✅ passed | 12 ms |
| `MapPicker` | MapPicker — location search & autocomplete stays interactive when the suggestions API errors out | ✅ passed | 8 ms |
| `MapPicker` | MapPicker — location search & autocomplete dropdown stays closed after suggestion select even when the same title would re-search (Bug 1 regression) | ✅ passed | 8 ms |
| `MapPicker` | MapPicker — location search & autocomplete 'No results found' does not appear after a suggestion is selected (Bug 2 regression) | ✅ passed | 8 ms |
| `MapPicker` | MapPicker — location search & autocomplete filters out null-bbox suggestions defensively at the picker (won't crash if one slips through) | ✅ passed | 9 ms |
| `MapPicker` | MapPicker — location search & autocomplete input is wired to the listbox via aria-controls / id | ✅ passed | 41 ms |
| `bbox` | bboxCenter returns the midpoint of the bbox | ✅ passed | 2 ms |
| `bbox` | bboxCenter handles negative coordinates | ✅ passed | 0 ms |
| `bbox` | bboxCenter returns the same point when bbox has zero size | ✅ passed | 0 ms |
| `MapView` | MapView renders the map container | ✅ passed | 33 ms |
| `MapView` | MapView creates a leaflet marker for each feature in the FeatureCollection | ✅ passed | 6 ms |
| `MapView` | MapView creates markers using [lat, lng] order from feature [lng, lat] coordinates | ✅ passed | 5 ms |
| `MapView` | MapView does not create any markers when the FeatureCollection is empty | ✅ passed | 4 ms |
| `MapView` | MapView handles a missing featureCollection prop without crashing | ✅ passed | 4 ms |
| `MapView` | MapView shows loading overlay when loading is true | ✅ passed | 136 ms |
| `MapView` | MapView hides loading overlay when loading is false | ✅ passed | 3 ms |
| `MapView` | MapView auto-zoom (fit bounds) does not call fitBounds when there are zero features | ✅ passed | 3 ms |
| `MapView` | MapView auto-zoom (fit bounds) calls fitBounds with maxZoom 15 when there is exactly one feature | ✅ passed | 5 ms |
| `MapView` | MapView auto-zoom (fit bounds) calls fitBounds with bounds covering all features when there are multiple | ✅ passed | 6 ms |
| `MapView` | MapView auto-zoom (fit bounds) re-fits bounds when the feature set changes | ✅ passed | 9 ms |
| `MapView` | MapView auto-zoom (fit bounds) does not re-fit when re-rendered with the same feature ids | ✅ passed | 14 ms |
| `MapView` | MapView auto-zoom (fit bounds) re-fits again after the feature set empties and repopulates | ✅ passed | 5 ms |
| `MapView` | MapView auto-zoom with bbox (geocoded location filter) fits to the bbox when bbox is provided and there are zero markers | ✅ passed | 3 ms |
| `MapView` | MapView auto-zoom with bbox (geocoded location filter) prefers the bbox over marker bounds when both are present | ✅ passed | 2 ms |
| `MapView` | MapView auto-zoom with bbox (geocoded location filter) falls back to marker bounds when bbox is not provided | ✅ passed | 3 ms |
| `MapView` | MapView auto-zoom with bbox (geocoded location filter) does not call fitBounds when neither bbox nor markers are present | ✅ passed | 2 ms |
| `MapView` | MapView auto-zoom with bbox (geocoded location filter) does not re-fit when re-rendered with the same bbox and same marker set | ✅ passed | 2 ms |
| `MapView` | MapView auto-zoom with bbox (geocoded location filter) re-fits when bbox changes even if the marker set is identical | ✅ passed | 2 ms |
| `MapView` | MapView auto-zoom with bbox (geocoded location filter) ignores a partial bbox and uses marker bounds instead | ✅ passed | 2 ms |
| `MapView` | MapView auto-zoom with proximity (radius filter) fits to a circle around the user when proximity is set and there are zero markers | ✅ passed | 2 ms |
| `MapView` | MapView auto-zoom with proximity (radius filter) prefers the bbox over proximity when both are present | ✅ passed | 2 ms |
| `MapView` | MapView auto-zoom with proximity (radius filter) prefers proximity over marker bounds when bbox is absent | ✅ passed | 2 ms |
| `MapView` | MapView auto-zoom with proximity (radius filter) does not re-fit when re-rendered with the same proximity and same marker set | ✅ passed | 2 ms |
| `MapView` | MapView auto-zoom with proximity (radius filter) re-fits when the proximity radius changes | ✅ passed | 2 ms |
| `MapView` | MapView auto-zoom with proximity (radius filter) ignores a partial proximity (missing radiusKm) and falls back to marker bounds | ✅ passed | 2 ms |
| `MapView` | MapView auto-zoom with proximity (radius filter) does not call fitBounds when neither bbox, proximity, nor markers are present | ✅ passed | 2 ms |
| `MapView` | MapView pin clustering creates a marker cluster group when features are present | ✅ passed | 2 ms |
| `MapView` | MapView pin clustering adds the cluster group to the map | ✅ passed | 2 ms |
| `MapView` | MapView pin clustering clears and repopulates the cluster group when features change | ✅ passed | 3 ms |
| `MapView` | MapView pin clustering removes the cluster group from the map on unmount | ✅ passed | 2 ms |
| `MapView` | MapView pin clustering binds a popup whose lazy callback returns HTML containing the feature title | ✅ passed | 11 ms |
| `MapView` | featurePopupHtml returns HTML containing title, location, time period, and a Read more link | ✅ passed | 1 ms |
| `MapView` | featurePopupHtml omits the location line when location_name is missing | ✅ passed | 0 ms |
| `MapView` | StoryLinkInterceptor intercepts clicks on /stories/ anchors inside the map and navigates via react-router | ✅ passed | 129 ms |
| `StoryPopup` | StoryPopup renders title, location, and time period | ✅ passed | 43 ms |
| `StoryPopup` | StoryPopup handles missing location_name | ✅ passed | 6 ms |
| `StoryPopup` | StoryPopup 'Read more' links to the correct story URL | ✅ passed | 4 ms |
| `NotificationBell` | NotificationBell renders nothing when user is not authenticated | ✅ passed | 23 ms |
| `NotificationBell` | NotificationBell renders bell button when authenticated | ✅ passed | 238 ms |
| `NotificationBell` | NotificationBell does not show a badge when unread count is 0 | ✅ passed | 8 ms |
| `NotificationBell` | NotificationBell shows the unread count in a badge | ✅ passed | 41 ms |
| `NotificationBell` | NotificationBell shows '99+' when unread count exceeds 99 | ✅ passed | 9 ms |
| `NotificationBell` | NotificationBell opens the panel when clicked | ✅ passed | 105 ms |
| `NotificationBell` | NotificationBell closes the panel when clicking outside | ✅ passed | 108 ms |
| `NotificationBell` | NotificationBell closes the panel when Escape is pressed | ✅ passed | 53 ms |
| `NotificationItem` | NotificationItem labels itself as unread when is_read is false | ✅ passed | 262 ms |
| `NotificationItem` | NotificationItem labels itself without 'unread' prefix when read | ✅ passed | 25 ms |
| `NotificationItem` | NotificationItem calls onMarkRead and navigates to story on click for unread item | ✅ passed | 67 ms |
| `NotificationItem` | NotificationItem does not call onMarkRead when item is already read | ✅ passed | 33 ms |
| `NotificationPanel` | NotificationPanel renders empty state when there are no notifications | ✅ passed | 77 ms |
| `NotificationPanel` | NotificationPanel renders a list of notifications with messages | ✅ passed | 16 ms |
| `NotificationPanel` | NotificationPanel shows 'Mark all as read' button only when there is at least one unread | ✅ passed | 257 ms |
| `NotificationPanel` | NotificationPanel navigates to preferences when settings icon clicked | ✅ passed | 56 ms |
| `BadgeGrid` | BadgeGrid shows a loading state while fetching | ✅ passed | 78 ms |
| `BadgeGrid` | BadgeGrid shows the empty state message when no badges are returned | ✅ passed | 188 ms |
| `BadgeGrid` | BadgeGrid shows an error state when the request fails | ✅ passed | 13 ms |
| `BadgeGrid` | BadgeGrid renders a card with name visible for each badge | ✅ passed | 19 ms |
| `BadgeGrid` | BadgeGrid renders the description directly on each card (no hover required) | ✅ passed | 14 ms |
| `BadgeGrid` | BadgeGrid renders cards as a <ul>/<li> list (not buttons) with an accessible label | ✅ passed | 38 ms |
| `BadgeGrid` | BadgeGrid applies a distinct color halo per criteria_type | ✅ passed | 17 ms |
| `BadgeGrid` | BadgeGrid uses the BookOpen icon for stories_published badges | ✅ passed | 11 ms |
| `BadgeGrid` | BadgeGrid uses the Award icon for registration badges | ✅ passed | 11 ms |
| `BadgeGrid` | BadgeGrid uses the Star icon for points_total badges | ✅ passed | 21 ms |
| `BadgeGrid` | BadgeGrid falls back to Trophy icon for unknown criteria types | ✅ passed | 7 ms |
| `BadgeGrid` | BadgeGrid calls getUserBadges with the provided userId | ✅ passed | 5 ms |
| `DeleteAccountDialog` | DeleteAccountDialog renders the title, hard-delete notice, and password field when open | ✅ passed | 383 ms |
| `DeleteAccountDialog` | DeleteAccountDialog does not render dialog content when closed | ✅ passed | 3 ms |
| `DeleteAccountDialog` | DeleteAccountDialog disables the confirm button while password is empty | ✅ passed | 87 ms |
| `DeleteAccountDialog` | DeleteAccountDialog calls deleteAccount with hard_delete=true exactly once on confirm | ✅ passed | 86 ms |
| `DeleteAccountDialog` | DeleteAccountDialog on success: clears auth state, closes the dialog, shows a toast, and navigates home | ✅ passed | 119 ms |
| `DeleteAccountDialog` | DeleteAccountDialog surfaces a backend 'incorrect password' error inline and does not navigate | ✅ passed | 92 ms |
| `DeleteAccountDialog` | DeleteAccountDialog falls back to a generic message when the backend returns no useful error body | ✅ passed | 91 ms |
| `DeleteAccountDialog` | DeleteAccountDialog shows a loading label while the request is in flight | ✅ passed | 70 ms |
| `DeleteAccountDialog` | DeleteAccountDialog links the password input to the inline error via aria-describedby | ✅ passed | 111 ms |
| `DeleteAccountDialog` | DeleteAccountDialog with controlled `open` (production wiring) keeps the dialog mounted while the request is in flight | ✅ passed | 89 ms |
| `DeleteAccountDialog` | DeleteAccountDialog with controlled `open` (production wiring) keeps the dialog open and surfaces inline error on backend failure | ✅ passed | 86 ms |
| `DeleteAccountDialog` | DeleteAccountDialog with controlled `open` (production wiring) submits via Enter key in the password input | ✅ passed | 61 ms |
| `EditProfileForm` | EditProfileForm field pre-population pre-populates username | ✅ passed | 144 ms |
| `EditProfileForm` | EditProfileForm field pre-population pre-populates first name and last name from own profile | ✅ passed | 40 ms |
| `EditProfileForm` | EditProfileForm field pre-population pre-populates location and bio | ✅ passed | 28 ms |
| `EditProfileForm` | EditProfileForm field pre-population pre-populates birth date | ✅ passed | 18 ms |
| `EditProfileForm` | EditProfileForm field pre-population reflects privacy flags from profile - birth date switch is off (Private) | ✅ passed | 349 ms |
| `EditProfileForm` | EditProfileForm field pre-population handles missing profile gracefully with empty defaults | ✅ passed | 21 ms |
| `EditProfileForm` | EditProfileForm visibility toggles location toggle is on (Public) when is_location_public is true | ✅ passed | 117 ms |
| `EditProfileForm` | EditProfileForm visibility toggles toggles location from Public to Private on click | ✅ passed | 220 ms |
| `EditProfileForm` | EditProfileForm visibility toggles toggles name visibility and sends updated value on save | ✅ passed | 188 ms |
| `EditProfileForm` | EditProfileForm photo upload shows error for unsupported file type | ✅ passed | 46 ms |
| `EditProfileForm` | EditProfileForm photo upload shows error when file exceeds 2 MB | ✅ passed | 50 ms |
| `EditProfileForm` | EditProfileForm photo upload shows preview image when a valid file is selected | ✅ passed | 38 ms |
| `EditProfileForm` | EditProfileForm photo upload clears preview when Remove photo is clicked | ✅ passed | 77 ms |
| `EditProfileForm` | EditProfileForm bio displays character counter | ✅ passed | 17 ms |
| `EditProfileForm` | EditProfileForm bio updates counter as user types | ✅ passed | 84 ms |
| `EditProfileForm` | EditProfileForm bio shows validation error on submit when bio exceeds 500 chars | ✅ passed | 99 ms |
| `EditProfileForm` | EditProfileForm birth date validation shows error when birth date is in the future | ✅ passed | 110 ms |
| `EditProfileForm` | EditProfileForm birth date validation shows error when birth date is before 1900 | ✅ passed | 113 ms |
| `EditProfileForm` | EditProfileForm cancel calls onCancel when Cancel button is clicked | ✅ passed | 72 ms |
| `EditProfileForm` | EditProfileForm private profile toggle renders the username visibility toggle switch | ✅ passed | 89 ms |
| `EditProfileForm` | EditProfileForm private profile toggle toggle shows Public when is_username_public is true | ✅ passed | 64 ms |
| `EditProfileForm` | EditProfileForm private profile toggle toggle shows Private when is_username_public is false | ✅ passed | 86 ms |
| `EditProfileForm` | EditProfileForm private profile toggle clicking the toggle flips it from Public to Private | ✅ passed | 97 ms |
| `EditProfileForm` | EditProfileForm private profile toggle clicking the toggle twice returns it to Public | ✅ passed | 102 ms |
| `EditProfileForm` | EditProfileForm private profile toggle sends is_username_public: false when private profile is enabled on save | ✅ passed | 128 ms |
| `EditProfileForm` | EditProfileForm private profile toggle sends is_username_public: true when private profile is disabled on save | ✅ passed | 147 ms |
| `EditProfileForm` | EditProfileForm private profile toggle shows helper text indicating identity is hidden when private | ✅ passed | 67 ms |
| `EditProfileForm` | EditProfileForm private profile toggle shows helper text indicating identity is visible when public | ✅ passed | 17 ms |
| `EditProfileForm` | EditProfileForm username validation shows error and blocks save when username is empty | ✅ passed | 79 ms |
| `EditProfileForm` | EditProfileForm username validation clears username error when user starts typing | ✅ passed | 134 ms |
| `EditProfileForm` | EditProfileForm save flow sends all profile fields to updateProfile | ✅ passed | 59 ms |
| `EditProfileForm` | EditProfileForm save flow calls uploadProfilePhoto before updateProfile when new photo selected | ✅ passed | 76 ms |
| `EditProfileForm` | EditProfileForm save flow calls removeProfilePhoto before updateProfile when photo removed | ✅ passed | 128 ms |
| `EditProfileForm` | EditProfileForm save flow does not call uploadProfilePhoto or removeProfilePhoto when photo unchanged | ✅ passed | 60 ms |
| `EditProfileForm` | EditProfileForm save flow shows success toast and calls onSave after successful save | ✅ passed | 54 ms |
| `EditProfileForm` | EditProfileForm save flow shows error toast when updateProfile fails | ✅ passed | 45 ms |
| `EditProfileForm` | EditProfileForm save flow calls updateUser with the updateProfile response data after successful save | ✅ passed | 38 ms |
| `EditProfileForm` | EditProfileForm save flow disables Cancel during save | ✅ passed | 89 ms |
| `EditProfileForm` | EditProfileForm danger zone — delete account renders a de-emphasised 'Delete account' trigger in a Danger zone section | ✅ passed | 37 ms |
| `EditProfileForm` | EditProfileForm danger zone — delete account opens the DeleteAccountDialog when the trigger is clicked | ✅ passed | 59 ms |
| `PublishedStoriesTab` | PublishedStoriesTab shows loading spinner while fetching | ✅ passed | 58 ms |
| `PublishedStoriesTab` | PublishedStoriesTab shows empty state when user has no published stories | ✅ passed | 35 ms |
| `PublishedStoriesTab` | PublishedStoriesTab renders story cards for each published story | ✅ passed | 17 ms |
| `PublishedStoriesTab` | PublishedStoriesTab shows generic error state on fetch failure | ✅ passed | 25 ms |
| `PublishedStoriesTab` | PublishedStoriesTab shows 404-specific message when profile is unavailable | ✅ passed | 13 ms |
| `PublishedStoriesTab` | PublishedStoriesTab retries fetch when 'Try again' is clicked after an error | ✅ passed | 230 ms |
| `PublishedStoriesTab` | PublishedStoriesTab shows 'Load more' button when there is a next page | ✅ passed | 68 ms |
| `PublishedStoriesTab` | PublishedStoriesTab does not show 'Load more' when no next page | ✅ passed | 11 ms |
| `PublishedStoriesTab` | PublishedStoriesTab loads more stories when 'Load more' is clicked | ✅ passed | 54 ms |
| `PublishedStoriesTab` | PublishedStoriesTab calls getUserStories with the correct userId | ✅ passed | 11 ms |
| `PublishedStoriesTab` | PublishedStoriesTab passes story data (including user_has_liked and user_has_saved) to StoryCard | ✅ passed | 7 ms |
| `PublishedStoriesTab` | PublishedStoriesTab syncs user_has_saved in local state when onBookmarkChange is called | ✅ passed | 37 ms |
| `SavedStoriesTab` | SavedStoriesTab shows loading spinner while fetching | ✅ passed | 41 ms |
| `SavedStoriesTab` | SavedStoriesTab shows empty state when no bookmarks | ✅ passed | 24 ms |
| `SavedStoriesTab` | SavedStoriesTab renders story cards for each bookmark | ✅ passed | 26 ms |
| `SavedStoriesTab` | SavedStoriesTab shows total count of saved stories | ✅ passed | 14 ms |
| `SavedStoriesTab` | SavedStoriesTab shows singular 'story' for count of 1 | ✅ passed | 13 ms |
| `SavedStoriesTab` | SavedStoriesTab shows error state on fetch failure | ✅ passed | 26 ms |
| `SavedStoriesTab` | SavedStoriesTab removes story from list when un-bookmarked and shows toast | ✅ passed | 259 ms |
| `SavedStoriesTab` | SavedStoriesTab shows 'Load more' button when there is a next page | ✅ passed | 45 ms |
| `SavedStoriesTab` | SavedStoriesTab does not show 'Load more' when no next page | ✅ passed | 6 ms |
| `SavedStoriesTab` | SavedStoriesTab loads more stories when 'Load more' is clicked | ✅ passed | 73 ms |
| `SavedStoriesTab` | SavedStoriesTab calls getBookmarks with the correct userId | ✅ passed | 7 ms |
| `ReportModal` | ReportModal renders when open | ✅ passed | 305 ms |
| `ReportModal` | ReportModal does not render content when closed | ✅ passed | 5 ms |
| `ReportModal` | ReportModal renders all reason radio buttons | ✅ passed | 250 ms |
| `ReportModal` | ReportModal submit button is disabled when no reason selected | ✅ passed | 53 ms |
| `ReportModal` | ReportModal submit button is enabled after selecting a reason | ✅ passed | 157 ms |
| `ReportModal` | ReportModal shows description textarea only when Other is selected | ✅ passed | 127 ms |
| `ReportModal` | ReportModal hides description textarea when switching from Other to another reason | ✅ passed | 177 ms |
| `ReportModal` | ReportModal calls reportContent with correct args on submit | ✅ passed | 136 ms |
| `ReportModal` | ReportModal passes description when Other reason is selected | ✅ passed | 421 ms |
| `ReportModal` | ReportModal does not pass description when a non-Other reason is selected | ✅ passed | 197 ms |
| `ReportModal` | ReportModal shows success message after successful submission | ✅ passed | 157 ms |
| `ReportModal` | ReportModal shows loading state while submitting | ✅ passed | 211 ms |
| `ReportModal` | ReportModal shows duplicate report error | ✅ passed | 157 ms |
| `ReportModal` | ReportModal shows own content error | ✅ passed | 206 ms |
| `ReportModal` | ReportModal shows generic error on unexpected failure | ✅ passed | 170 ms |
| `ReportModal` | ReportModal clears error when selecting a different reason | ✅ passed | 253 ms |
| `ReportModal` | ReportModal calls onClose when Cancel is clicked | ✅ passed | 76 ms |
| `ReportModal` | ReportModal shows comment label when targetType is comment | ✅ passed | 34 ms |
| `ReportModal` | ReportModal Cancel is disabled while submitting | ✅ passed | 153 ms |
| `StoryCard` | truncateAtWord returns the original text when within the limit | ✅ passed | 2 ms |
| `StoryCard` | truncateAtWord truncates at a word boundary and appends ellipsis | ✅ passed | 0 ms |
| `StoryCard` | truncateAtWord does not cut mid-word when a space exists before the limit | ✅ passed | 0 ms |
| `StoryCard` | truncateAtWord hard-cuts a single long word with no spaces | ✅ passed | 0 ms |
| `StoryCard` | formatTimePeriod formats exact_year | ✅ passed | 0 ms |
| `StoryCard` | formatTimePeriod formats approximate_year with c. prefix | ✅ passed | 0 ms |
| `StoryCard` | formatTimePeriod formats decade | ✅ passed | 0 ms |
| `StoryCard` | formatTimePeriod formats year_range | ✅ passed | 0 ms |
| `StoryCard` | formatTimePeriod formats exact_date as a human-readable date | ✅ passed | 0 ms |
| `StoryCard` | formatTimePeriod formats exact_date with a time when provided | ✅ passed | 0 ms |
| `StoryCard` | formatTimePeriod returns empty string for unknown time_type | ✅ passed | 0 ms |
| `StoryCard` | StoryCard renders the story title | ✅ passed | 81 ms |
| `StoryCard` | StoryCard renders the location name | ✅ passed | 17 ms |
| `StoryCard` | StoryCard renders the formatted time period | ✅ passed | 13 ms |
| `StoryCard` | StoryCard renders preview_text with a trailing ellipsis | ✅ passed | 23 ms |
| `StoryCard` | StoryCard renders nothing for preview when preview_text is absent | ✅ passed | 32 ms |
| `StoryCard` | StoryCard renders the contributor name | ✅ passed | 18 ms |
| `StoryCard` | StoryCard renders an 'Anonymous' badge when contributor_name is null | ✅ passed | 19 ms |
| `StoryCard` | StoryCard renders an 'Anonymous' badge when contributor_name is absent | ✅ passed | 8 ms |
| `StoryCard` | StoryCard card link points to /stories/:id | ✅ passed | 188 ms |
| `StoryCard` | StoryCard renders year_range time period | ✅ passed | 15 ms |
| `StoryCard` | StoryCard renders approximate_year time period | ✅ passed | 10 ms |
| `StoryCard` | StoryCard renders decade time period | ✅ passed | 8 ms |
| `StoryCard` | StoryCard renders heart as not liked by default | ✅ passed | 9 ms |
| `StoryCard` | StoryCard renders heart as liked when user_has_liked is true | ✅ passed | 7 ms |
| `ActiveFilters` | ActiveFilters renders nothing when no filters are active | ✅ passed | 23 ms |
| `ActiveFilters` | ActiveFilters shows a chip for the search query | ✅ passed | 38 ms |
| `ActiveFilters` | ActiveFilters shows a combined year range chip when both yearFrom and yearTo are set | ✅ passed | 6 ms |
| `ActiveFilters` | ActiveFilters shows 'From N' chip when only yearFrom is set | ✅ passed | 11 ms |
| `ActiveFilters` | ActiveFilters shows 'To N' chip when only yearTo is set | ✅ passed | 5 ms |
| `ActiveFilters` | ActiveFilters shows a location chip | ✅ passed | 6 ms |
| `ActiveFilters` | ActiveFilters shows multiple chips simultaneously | ✅ passed | 10 ms |
| `ActiveFilters` | ActiveFilters shows a Clear all button when any filter is active | ✅ passed | 157 ms |
| `ActiveFilters` | ActiveFilters calls onRemove('q') when search chip X is clicked | ✅ passed | 76 ms |
| `ActiveFilters` | ActiveFilters calls onRemove('year_range') when combined year chip X is clicked | ✅ passed | 53 ms |
| `ActiveFilters` | ActiveFilters calls onRemove('year_from') when From chip X is clicked | ✅ passed | 48 ms |
| `ActiveFilters` | ActiveFilters calls onRemove('location') when location chip X is clicked | ✅ passed | 44 ms |
| `ActiveFilters` | ActiveFilters calls onClearAll when Clear all button is clicked | ✅ passed | 37 ms |
| `ActiveFilters` | ActiveFilters renders nothing when tags is empty and no other filters | ✅ passed | 2 ms |
| `ActiveFilters` | ActiveFilters shows a chip for each selected tag | ✅ passed | 7 ms |
| `ActiveFilters` | ActiveFilters shows Clear all when only tags are active | ✅ passed | 23 ms |
| `ActiveFilters` | ActiveFilters calls onRemoveTag with tag name when tag chip X is clicked | ✅ passed | 41 ms |
| `ActiveFilters` | ActiveFilters shows both tag chips and regular filter chips simultaneously | ✅ passed | 8 ms |
| `ActiveFilters` | ActiveFilters renders a 'Within X km' chip when radiusKm is a whole-km value | ✅ passed | 3 ms |
| `ActiveFilters` | ActiveFilters formats sub-kilometre radii in metres (500 m option) | ✅ passed | 3 ms |
| `ActiveFilters` | ActiveFilters does not render a proximity chip when radiusKm is null | ✅ passed | 1 ms |
| `ActiveFilters` | ActiveFilters does not render a proximity chip when radiusKm is set but hasProximity is false | ✅ passed | 1 ms |
| `ActiveFilters` | ActiveFilters emits the 'proximity' remove key when the radius chip is dismissed | ✅ passed | 23 ms |
| `FilterPanel` | FilterPanel renders a Filters toggle button | ✅ passed | 226 ms |
| `FilterPanel` | FilterPanel shows active filter count badge when activeCount > 0 | ✅ passed | 26 ms |
| `FilterPanel` | FilterPanel panel is initially hidden | ✅ passed | 12 ms |
| `FilterPanel` | FilterPanel opens the panel when toggle button is clicked | ✅ passed | 79 ms |
| `FilterPanel` | FilterPanel closes the panel after clicking Apply | ✅ passed | 107 ms |
| `FilterPanel` | FilterPanel calls onApply with entered values when Apply is clicked | ✅ passed | 371 ms |
| `FilterPanel` | FilterPanel shows validation error when yearFrom > yearTo | ✅ passed | 244 ms |
| `FilterPanel` | FilterPanel resets form and calls onApply with empty values when Reset filters is clicked | ✅ passed | 66 ms |
| `FilterPanel` | FilterPanel shows tag section when panel is open | ✅ passed | 52 ms |
| `FilterPanel` | FilterPanel calls onApply with selected tags when Apply is clicked | ✅ passed | 68 ms |
| `FilterPanel` | FilterPanel opens tag dropdown and shows suggestions | ✅ passed | 87 ms |
| `FilterPanel` | FilterPanel selecting a tag suggestion adds it to the local tags | ✅ passed | 151 ms |
| `FilterPanel` | FilterPanel initialises form fields from props on mount | ✅ passed | 40 ms |
| `FilterPanel` | FilterPanel preserves bbox props in onApply when user only changes year without re-typing location | ✅ passed | 139 ms |
| `FilterPanel` | FilterPanel year fields are empty on first open (placeholder visible) | ✅ passed | 37 ms |
| `FilterPanel` | FilterPanel both inputs have min=1000 and max=2030 | ✅ passed | 44 ms |
| `FilterPanel` | FilterPanel ArrowUp on empty From year sets it to 1980 | ✅ passed | 69 ms |
| `FilterPanel` | FilterPanel ArrowUp on empty To year sets it to 2026 | ✅ passed | 86 ms |
| `FilterPanel` | FilterPanel shows validation error when year is below 1000 | ✅ passed | 140 ms |
| `FilterPanel` | FilterPanel clamps typed year above 2030 to 2030 on From year field | ✅ passed | 108 ms |
| `FilterPanel` | FilterPanel clamps typed year above 2030 to 2030 on To year field | ✅ passed | 98 ms |
| `FilterPanel` | FilterPanel does not clamp years within valid range | ✅ passed | 91 ms |
| `FilterPanel` | FilterPanel Distance / proximity renders the predefined options (Anywhere, 500 m, 1 km, 10 km, 100 km) matching mobile | ✅ passed | 66 ms |
| `FilterPanel` | FilterPanel Distance / proximity emits a fractional radiusKm (0.5) when 500 m is selected | ✅ passed | 90 ms |
| `FilterPanel` | FilterPanel Distance / proximity requests geolocation, applies coordinates, and emits proximity on Apply when granted | ✅ passed | 121 ms |
| `FilterPanel` | FilterPanel Distance / proximity shows a 'Location disabled' error and does not apply proximity when permission is denied | ✅ passed | 107 ms |
| `FilterPanel` | FilterPanel Distance / proximity retries geolocation when the user picks another radius after a denial, instead of resetting to Anywhere | ✅ passed | 189 ms |
| `FilterPanel` | FilterPanel Distance / proximity shows an 'unavailable' error when geolocation fails for non-permission reasons | ✅ passed | 80 ms |
| `FilterPanel` | FilterPanel Distance / proximity clears proximity when Anywhere is selected after an active radius | ✅ passed | 123 ms |
| `FilterPanel` | FilterPanel Distance / proximity does not re-prompt for permission when toggling between radii after a successful resolve | ✅ passed | 85 ms |
| `FilterPanel` | FilterPanel Distance / proximity includes proximity in the activeCount the parent renders by emitting it on Apply | ✅ passed | 119 ms |
| `FilterPanel` | FilterPanel Distance / proximity Reset clears proximity even when one was previously active | ✅ passed | 55 ms |
| `SearchBar` | SearchBar renders a search input | ✅ passed | 205 ms |
| `SearchBar` | SearchBar shows the defaultValue in the input | ✅ passed | 28 ms |
| `SearchBar` | SearchBar shows a clear button only when input has a value | ✅ passed | 112 ms |
| `SearchBar` | SearchBar calls onSearch with empty string when clear button is clicked | ✅ passed | 37 ms |
| `SearchBar` | SearchBar syncs input value when defaultValue prop changes | ✅ passed | 39 ms |
| `SearchBar` | SearchBar debounce behaviour (fake timers) does not call onSearch immediately after input changes | ✅ passed | 26 ms |
| `SearchBar` | SearchBar debounce behaviour (fake timers) calls onSearch after the 300 ms debounce window | ✅ passed | 19 ms |
| `SearchBar` | SearchBar debounce behaviour (fake timers) does not call onSearch on initial mount | ✅ passed | 4 ms |
| `SearchBar` | SearchBar debounce behaviour (fake timers) calls onSearch with the latest value after the user pauses typing | ✅ passed | 19 ms |
| `SearchFilter` | SearchFilter renders search bar and filters button | ✅ passed | 288 ms |
| `SearchFilter` | SearchFilter does not show active filters section when no filters are set | ✅ passed | 13 ms |
| `SearchFilter` | SearchFilter pre-populates search input from URL param q | ✅ passed | 57 ms |
| `SearchFilter` | SearchFilter pre-shows active filter chips from URL params | ✅ passed | 20 ms |
| `SearchFilter` | SearchFilter pre-shows search chip from URL param q | ✅ passed | 11 ms |
| `SearchFilter` | SearchFilter removing a chip removes it from the active filters | ✅ passed | 122 ms |
| `SearchFilter` | SearchFilter Clear all removes all active filters | ✅ passed | 69 ms |
| `SearchFilter` | SearchFilter shows year range chip after applying year filters via panel | ✅ passed | 343 ms |
| `SearchFilter` | SearchFilter shows location chip after applying location filter via panel | ✅ passed | 248 ms |
| `SearchFilter` | SearchFilter shows filter count badge on the Filters button when filters are active | ✅ passed | 30 ms |
| `SearchFilter` | SearchFilter shows tag chip from URL tags param | ✅ passed | 17 ms |
| `SearchFilter` | SearchFilter shows multiple tag chips from URL tags param | ✅ passed | 14 ms |
| `SearchFilter` | SearchFilter includes tag count in filter badge | ✅ passed | 36 ms |
| `SearchFilter` | SearchFilter removing a tag chip removes it from active filters | ✅ passed | 57 ms |
| `SearchFilter` | SearchFilter Clear all also clears tag chips | ✅ passed | 54 ms |
| `SearchFilter` | SearchFilter removing the year range chip removes it and clears search input value updates | ✅ passed | 37 ms |
| `SearchFilter` | SearchFilter renders the proximity chip when latitude/longitude/radius_km are in the URL | ✅ passed | 9 ms |
| `SearchFilter` | SearchFilter counts proximity in the active-filter badge on the Filters button | ✅ passed | 24 ms |
| `SearchFilter` | SearchFilter removing the proximity chip clears latitude, longitude, and radius_km together | ✅ passed | 58 ms |
| `TagFilterInput` | TagFilterInput renders the Tags label and add button | ✅ passed | 252 ms |
| `TagFilterInput` | TagFilterInput shows selected tag chips | ✅ passed | 16 ms |
| `TagFilterInput` | TagFilterInput shows remove button for each selected chip | ✅ passed | 62 ms |
| `TagFilterInput` | TagFilterInput calls onChange when a chip's remove button is clicked | ✅ passed | 115 ms |
| `TagFilterInput` | TagFilterInput opens dropdown when Add tag button is clicked | ✅ passed | 100 ms |
| `TagFilterInput` | TagFilterInput shows suggestions from searchTags | ✅ passed | 74 ms |
| `TagFilterInput` | TagFilterInput excludes already-selected tags from suggestions | ✅ passed | 65 ms |
| `TagFilterInput` | TagFilterInput calls onChange with added tag when a suggestion is clicked | ✅ passed | 96 ms |
| `TagFilterInput` | TagFilterInput shows 'No tags found' when searchTags returns empty | ✅ passed | 32 ms |
| `TagFilterInput` | TagFilterInput Enter key selects the first suggestion | ✅ passed | 69 ms |
| `TagFilterInput` | TagFilterInput Escape key closes the dropdown | ✅ passed | 39 ms |
| `StoryDetailMap` | StoryDetailMap renders the map container | ✅ passed | 37 ms |
| `StoryDetailMap` | StoryDetailMap centers the map on the provided coordinates | ✅ passed | 5 ms |
| `StoryDetailMap` | StoryDetailMap renders a marker at the provided coordinates | ✅ passed | 4 ms |
| `StoryDetailMap` | StoryDetailMap uses zoom level 14 | ✅ passed | 4 ms |
| `StructuredData` | StructuredData renders a <script type='application/ld+json'> tag | ✅ passed | 45 ms |
| `StructuredData` | StructuredData returns null when neither story nor user is provided | ✅ passed | 2 ms |
| `StructuredData` | StructuredData escapes </script> sequences in user-supplied content | ✅ passed | 7 ms |
| `StructuredData` | StructuredData story mapping includes author.name when contributor_name is present | ✅ passed | 9 ms |
| `StructuredData` | StructuredData story mapping omits author entirely when contributor_name is null (anonymous story) | ✅ passed | 4 ms |
| `StructuredData` | StructuredData story mapping does not emit image/audio/video keys when there are no media items | ✅ passed | 4 ms |
| `StructuredData` | StructuredData story mapping does not emit keywords when tags are absent or empty | ✅ passed | 16 ms |
| `StructuredData` | StructuredData story mapping emits keywords when tags are provided | ✅ passed | 4 ms |
| `StructuredData` | StructuredData story mapping splits mixed media items into image/audio/video arrays | ✅ passed | 14 ms |
| `StructuredData` | StructuredData story mapping temporal coverage derivation exact_year yields the year as a string | ✅ passed | 6 ms |
| `StructuredData` | StructuredData story mapping temporal coverage derivation approximate_year yields the year as a string | ✅ passed | 3 ms |
| `StructuredData` | StructuredData story mapping temporal coverage derivation decade yields start/end of the decade | ✅ passed | 2 ms |
| `StructuredData` | StructuredData story mapping temporal coverage derivation year_range yields start/end | ✅ passed | 1 ms |
| `StructuredData` | StructuredData story mapping temporal coverage derivation exact_date yields the ISO date | ✅ passed | 2 ms |
| `StructuredData` | StructuredData story mapping temporal coverage derivation exact_date with a time yields ISO date+time | ✅ passed | 2 ms |
| `StructuredData` | StructuredData story mapping temporal coverage derivation approximate_year is rendered as a bare year (lossy ISO 8601 from EDTF) | ✅ passed | 2 ms |
| `StructuredData` | StructuredData story mapping temporal coverage derivation prefers temporal_coverage_iso from the backend over derivation | ✅ passed | 2 ms |
| `StructuredData` | StructuredData user mapping emits Person with name and the canonical @id | ✅ passed | 1 ms |
| `StructuredData` | StructuredData user mapping omits name when username is null (privacy) | ✅ passed | 1 ms |
| `TagChip` | TagChip renders the tag name | ✅ passed | 58 ms |
| `TagChip` | TagChip renders as a link to /tags/:slug when no onRemove | ✅ passed | 180 ms |
| `TagChip` | TagChip renders a remove button when onRemove is provided | ✅ passed | 42 ms |
| `TagChip` | TagChip calls onRemove with the tag when X is clicked | ✅ passed | 53 ms |
| `TagInput` | toSlug lowercases text | ✅ passed | 6 ms |
| `TagInput` | toSlug replaces spaces with hyphens | ✅ passed | 0 ms |
| `TagInput` | toSlug removes non-alphanumeric characters | ✅ passed | 0 ms |
| `TagInput` | toSlug collapses multiple hyphens | ✅ passed | 0 ms |
| `TagInput` | toSlug strips leading/trailing hyphens | ✅ passed | 0 ms |
| `TagInput` | getTagColorClass returns a non-empty class string | ✅ passed | 0 ms |
| `TagInput` | getTagColorClass returns the same color for the same tag name | ✅ passed | 0 ms |
| `TagInput` | TagInput renders the Add tag button when fewer than 3 tags are selected | ✅ passed | 215 ms |
| `TagInput` | TagInput hides the Add tag button when 3 tags are selected | ✅ passed | 71 ms |
| `TagInput` | TagInput opens the panel and focuses the search input when Add tag is clicked | ✅ passed | 112 ms |
| `TagInput` | TagInput fetches all tags immediately when the panel opens | ✅ passed | 75 ms |
| `TagInput` | TagInput filters the list as the user types | ✅ passed | 461 ms |
| `TagInput` | TagInput calls onChange with the selected tag when an option is clicked | ✅ passed | 94 ms |
| `TagInput` | TagInput shows a Create option for text with no exact match | ✅ passed | 91 ms |
| `TagInput` | TagInput auto-formats to slug and calls createOrGetTag when Create is clicked | ✅ passed | 145 ms |
| `TagInput` | TagInput closes the panel after the 3rd tag is added | ✅ passed | 96 ms |
| `TagInput` | TagInput renders selected tags as chips with a remove button | ✅ passed | 28 ms |
| `TagInput` | TagInput calls onChange without the removed tag when X is clicked | ✅ passed | 45 ms |
| `TagInput` | TagInput excludes already-selected tags from the suggestion list | ✅ passed | 46 ms |
| `TimelineEntry` | TimelineEntry renders the story title | ✅ passed | 80 ms |
| `TimelineEntry` | TimelineEntry links the card to /stories/<id> | ✅ passed | 176 ms |
| `TimelineEntry` | TimelineEntry renders the year as the bullet label for exact_year | ✅ passed | 4 ms |
| `TimelineEntry` | TimelineEntry renders the decade as the bullet label for decade time_type | ✅ passed | 3 ms |
| `TimelineEntry` | TimelineEntry renders the photo when photo_url is provided | ✅ passed | 40 ms |
| `TimelineEntry` | TimelineEntry does not render any image when photo_url is null | ✅ passed | 6 ms |
| `TimelineEntry` | TimelineEntry shows mapped coordinates when lat/lng are present and no location_name | ✅ passed | 12 ms |
| `TimelineEntry` | TimelineEntry prefers location_name over raw coordinates when provided | ✅ passed | 7 ms |
| `TimelineView` | TimelineView renders one entry per story | ✅ passed | 83 ms |
| `TimelineView` | TimelineView passes story prop down so each story links to its detail page | ✅ passed | 276 ms |
| `TimelineView` | TimelineView renders nothing visible (no entries) when stories is empty | ✅ passed | 5 ms |
| `EmptyState` | EmptyState renders with default props | ✅ passed | 70 ms |
| `EmptyState` | EmptyState displays a custom title | ✅ passed | 6 ms |
| `EmptyState` | EmptyState displays a custom message | ✅ passed | 3 ms |
| `EmptyState` | EmptyState does not render CTA button when actionLabel/onAction are not provided | ✅ passed | 10 ms |
| `EmptyState` | EmptyState renders CTA button when actionLabel and onAction are provided | ✅ passed | 147 ms |
| `EmptyState` | EmptyState calls onAction when CTA button is clicked | ✅ passed | 76 ms |
| `EmptyState` | EmptyState accepts a custom icon component | ✅ passed | 8 ms |
| `EmptyState` | EmptyState does not render CTA if only actionLabel is given without onAction | ✅ passed | 4 ms |
| `ErrorState` | ErrorState renders with default props | ✅ passed | 234 ms |
| `ErrorState` | ErrorState displays a custom title | ✅ passed | 8 ms |
| `ErrorState` | ErrorState displays a custom message | ✅ passed | 5 ms |
| `ErrorState` | ErrorState does not render retry button when onRetry is not provided | ✅ passed | 5 ms |
| `ErrorState` | ErrorState renders retry button when onRetry is provided | ✅ passed | 47 ms |
| `ErrorState` | ErrorState calls onRetry when retry button is clicked | ✅ passed | 57 ms |
| `ErrorState` | ErrorState displays a custom retry label | ✅ passed | 19 ms |
| `ErrorState` | ErrorState has role=alert for accessibility | ✅ passed | 12 ms |
| `LoadingSkeleton` | Skeleton renders without crashing | ✅ passed | 43 ms |
| `LoadingSkeleton` | Skeleton has animate-pulse class | ✅ passed | 2 ms |
| `LoadingSkeleton` | Skeleton merges custom className | ✅ passed | 2 ms |
| `LoadingSkeleton` | SkeletonCard renders multiple skeleton blocks | ✅ passed | 4 ms |
| `LoadingSkeleton` | SkeletonPage renders without crashing | ✅ passed | 11 ms |
| `LoadingSpinner` | LoadingSpinner renders with default props | ✅ passed | 223 ms |
| `LoadingSpinner` | LoadingSpinner displays a custom message | ✅ passed | 10 ms |
| `LoadingSpinner` | LoadingSpinner renders screen-reader text when no message is provided | ✅ passed | 5 ms |
| `LoadingSpinner` | LoadingSpinner applies fullPage class when fullPage prop is true | ✅ passed | 4 ms |
| `LoadingSpinner` | LoadingSpinner does not apply fullPage class by default | ✅ passed | 4 ms |
| `LoadingSpinner` | LoadingSpinner merges custom className | ✅ passed | 3 ms |
| `Toaster` | Toaster renders nothing when there are no toasts | ✅ passed | 47 ms |
| `Toaster` | Toaster shows a success toast | ✅ passed | 280 ms |
| `Toaster` | Toaster shows an error toast | ✅ passed | 59 ms |
| `Toaster` | Toaster shows an info toast | ✅ passed | 54 ms |
| `Toaster` | Toaster dismisses a toast when the dismiss button is clicked | ✅ passed | 94 ms |
| `Toaster` | Toaster auto-dismisses after the specified duration | ✅ passed | 10 ms |
| `Toaster` | useToast throws when used outside ToastProvider | ✅ passed | 7 ms |

</details>

