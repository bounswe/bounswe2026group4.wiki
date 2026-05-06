# Frontend Generated Unit Test Reports

_Auto-generated: 2026-05-06 17:37 UTC — [CI run](https://github.com/bounswe/bounswe2026group4/actions/runs/25451006049)_

**[📄 View full HTML report](https://htmlpreview.github.io/?https://raw.githubusercontent.com/wiki/bounswe/bounswe2026group4/Frontend-Generated-Unit-Test-Reports.html)**

---

**✅ All passed** &nbsp;·&nbsp; 735 passed &nbsp;·&nbsp; 0 failed &nbsp;·&nbsp; 0 skipped &nbsp;·&nbsp; 735 total &nbsp;·&nbsp; 65.34 s

<details>
<summary>Full test list</summary>

| Suite | Test | Status | Duration |
|-------|------|--------|----------|
| `ProtectedRoute` | ProtectedRoute renders children when authenticated | ✅ passed | 53 ms |
| `ProtectedRoute` | ProtectedRoute redirects to /login when unauthenticated | ✅ passed | 10 ms |
| `ProtectedRoute` | ProtectedRoute redirects to /login with from state preserving the original path | ✅ passed | 8 ms |
| `AuthContext` | AuthContext starts unauthenticated with no user | ✅ passed | 45 ms |
| `AuthContext` | AuthContext restores user from localStorage on mount | ✅ passed | 8 ms |
| `AuthContext` | AuthContext login updates user and authentication state | ✅ passed | 278 ms |
| `AuthContext` | AuthContext logout clears auth state and tokens | ✅ passed | 105 ms |
| `AuthContext` | AuthContext login stores user in localStorage | ✅ passed | 42 ms |
| `AuthContext` | AuthContext logout removes user from localStorage | ✅ passed | 76 ms |
| `AuthContext` | AuthContext login failure keeps isAuthenticated false and user null | ✅ passed | 38 ms |
| `AuthContext` | AuthContext clears user when auth:logout event is dispatched | ✅ passed | 26 ms |
| `useAuth` | useAuth throws when used outside AuthProvider | ✅ passed | 16 ms |
| `useAuth` | useAuth returns context value when used inside provider | ✅ passed | 3 ms |
| `useFilterState` | useFilterState returns default values when URL has no params | ✅ passed | 24 ms |
| `useFilterState` | useFilterState parses URL params correctly | ✅ passed | 3 ms |
| `useFilterState` | useFilterState parses tags from URL as an array | ✅ passed | 2 ms |
| `useFilterState` | useFilterState hasActiveFilters is true when only tags are set | ✅ passed | 5 ms |
| `useFilterState` | useFilterState setFilters with tags array joins them as comma-separated in URL | ✅ passed | 7 ms |
| `useFilterState` | useFilterState setFilters with empty tags array removes the param | ✅ passed | 3 ms |
| `useFilterState` | useFilterState removeTag removes a single tag and keeps others | ✅ passed | 10 ms |
| `useFilterState` | useFilterState removeTag deletes the tags param when the last tag is removed | ✅ passed | 3 ms |
| `useFilterState` | useFilterState setFilters updates URL params | ✅ passed | 4 ms |
| `useFilterState` | useFilterState setFilters resets page to 1 when non-page params change | ✅ passed | 8 ms |
| `useFilterState` | useFilterState setFilters does NOT reset page when only page changes | ✅ passed | 3 ms |
| `useFilterState` | useFilterState removeFilter removes a single param and resets page | ✅ passed | 5 ms |
| `useFilterState` | useFilterState clearAll removes all params including tags | ✅ passed | 5 ms |
| `useFilterState` | useFilterState setFilters removes param when value is empty string | ✅ passed | 5 ms |
| `useFilterState` | useFilterState hasActiveFilters is true when any filter param is set | ✅ passed | 5 ms |
| `FeedPage` | FeedPage shows loading skeletons while fetching | ✅ passed | 74 ms |
| `FeedPage` | FeedPage renders story cards after successful fetch | ✅ passed | 94 ms |
| `FeedPage` | FeedPage shows empty state when results are empty | ✅ passed | 29 ms |
| `FeedPage` | FeedPage shows 'no results' empty state when filters are active and results are empty | ✅ passed | 46 ms |
| `FeedPage` | FeedPage shows error state when API throws | ✅ passed | 208 ms |
| `FeedPage` | FeedPage retry button calls service again after error | ✅ passed | 178 ms |
| `FeedPage` | FeedPage shows pagination controls when stories are present | ✅ passed | 138 ms |
| `FeedPage` | FeedPage previous button is disabled on page 1 | ✅ passed | 125 ms |
| `FeedPage` | FeedPage next button is disabled when next is null | ✅ passed | 82 ms |
| `FeedPage` | FeedPage next button is enabled when next is not null | ✅ passed | 90 ms |
| `FeedPage` | FeedPage clicking next button fetches page 2 | ✅ passed | 130 ms |
| `FeedPage` | FeedPage clicking previous button fetches previous page | ✅ passed | 199 ms |
| `FeedPage` | FeedPage displays current page and total pages | ✅ passed | 27 ms |
| `FeedPage` | FeedPage shows both sort options with 'Most Recent' active by default | ✅ passed | 33 ms |
| `FeedPage` | FeedPage clicking 'Most Popular' fetches with sort_by=popular | ✅ passed | 83 ms |
| `FeedPage` | FeedPage shows 'Most Popular' as active when sort_by=popular is in URL | ✅ passed | 23 ms |
| `FeedPage` | FeedPage calls getStories with sort_by=popular from URL | ✅ passed | 20 ms |
| `FeedPage` | FeedPage clicking 'Most Recent' when on popular switches back and re-fetches | ✅ passed | 78 ms |
| `FeedPage` | FeedPage switching sort resets page to 1 | ✅ passed | 102 ms |
| `FeedPage` | FeedPage renders the page heading | ✅ passed | 25 ms |
| `FeedPage` | FeedPage each story card is a link to /stories/:id | ✅ passed | 38 ms |
| `FeedPage` | FeedPage renders the search bar | ✅ passed | 29 ms |
| `FeedPage` | FeedPage calls getStories with q param from URL | ✅ passed | 28 ms |
| `FeedPage` | FeedPage calls getStories with year filter params from URL | ✅ passed | 23 ms |
| `FeedPage` | FeedPage shows result count when filters are active and stories exist | ✅ passed | 28 ms |
| `ForgotPasswordPage` | ForgotPasswordPage renders form fields | ✅ passed | 329 ms |
| `ForgotPasswordPage` | ForgotPasswordPage shows error when email is empty | ✅ passed | 94 ms |
| `ForgotPasswordPage` | ForgotPasswordPage shows error for invalid email format | ✅ passed | 188 ms |
| `ForgotPasswordPage` | ForgotPasswordPage calls forgotPassword with email on valid submit | ✅ passed | 162 ms |
| `ForgotPasswordPage` | ForgotPasswordPage shows generic confirmation that does not reveal account existence | ✅ passed | 191 ms |
| `ForgotPasswordPage` | ForgotPasswordPage shows loading state during submission | ✅ passed | 171 ms |
| `ForgotPasswordPage` | ForgotPasswordPage shows API error from response | ✅ passed | 136 ms |
| `ForgotPasswordPage` | ForgotPasswordPage shows backend field error for email | ✅ passed | 144 ms |
| `LoginPage` | LoginPage renders login form correctly | ✅ passed | 280 ms |
| `LoginPage` | LoginPage shows validation error for empty email | ✅ passed | 125 ms |
| `LoginPage` | LoginPage shows validation error for empty password | ✅ passed | 244 ms |
| `LoginPage` | LoginPage does not submit when email format is invalid | ✅ passed | 290 ms |
| `LoginPage` | LoginPage submits form with valid credentials via auth context | ✅ passed | 276 ms |
| `LoginPage` | LoginPage shows loading state during submission | ✅ passed | 297 ms |
| `LoginPage` | LoginPage shows API error message on login failure | ✅ passed | 264 ms |
| `LoginPage` | LoginPage toggles password visibility | ✅ passed | 49 ms |
| `LoginPage` | LoginPage navigates to home on successful login | ✅ passed | 227 ms |
| `LoginPage` | LoginPage displays API error with role='alert' for accessibility | ✅ passed | 257 ms |
| `LoginPage` | LoginPage navigates to redirect path from location state after login | ✅ passed | 205 ms |
| `LoginPage` | LoginPage has link to registration page | ✅ passed | 29 ms |
| `LoginPage` | LoginPage has link to forgot password page | ✅ passed | 33 ms |
| `LoginPage` | LoginPage shows contextual message when redirected from submit-story | ✅ passed | 8 ms |
| `LoginPage` | LoginPage navigates to /submit-story after login when redirected from submit-story | ✅ passed | 233 ms |
| `LoginPage` | LoginPage shows success toast on successful login | ✅ passed | 191 ms |
| `LoginPage` | LoginPage shows error.response.data.detail when message is absent | ✅ passed | 228 ms |
| `LoginPage` | LoginPage shows hardcoded fallback when no response data is available | ✅ passed | 230 ms |
| `LoginPage` | LoginPage redirects away from login page when already authenticated | ✅ passed | 7 ms |
| `MapPage` | MapPage renders the map container | ✅ passed | 111 ms |
| `MapPage` | MapPage shows loading state while fetching | ✅ passed | 18 ms |
| `MapPage` | MapPage renders markers after successful fetch | ✅ passed | 40 ms |
| `MapPage` | MapPage shows error alert when API fails | ✅ passed | 144 ms |
| `MapPage` | MapPage retry button refetches after error | ✅ passed | 185 ms |
| `MapPage` | MapPage shows no markers when API returns an empty FeatureCollection | ✅ passed | 14 ms |
| `MapPage` | MapPage search status indicator shows story count when filters are active and results exist | ✅ passed | 31 ms |
| `MapPage` | MapPage search status indicator shows singular 'story' when exactly one result exists | ✅ passed | 26 ms |
| `MapPage` | MapPage search status indicator shows empty message when filters are active but no results exist | ✅ passed | 27 ms |
| `MapPage` | MapPage search status indicator shows cap notice when totalCount exceeds 100 with q filter | ✅ passed | 50 ms |
| `MapPage` | MapPage search status indicator does not show indicator while loading | ✅ passed | 11 ms |
| `MapPage` | MapPage search status indicator does not show indicator when no filters are active | ✅ passed | 16 ms |
| `NotFoundPage` | NotFoundPage renders the 404 heading | ✅ passed | 242 ms |
| `NotFoundPage` | NotFoundPage renders a friendly message | ✅ passed | 72 ms |
| `NotFoundPage` | NotFoundPage renders a description paragraph | ✅ passed | 17 ms |
| `NotFoundPage` | NotFoundPage renders a link back to home | ✅ passed | 26 ms |
| `NotFoundPage` | NotFoundPage navigates to home when the link is clicked | ✅ passed | 38 ms |
| `ProfileCompletionPage` | ProfileCompletionPage renders all form fields | ✅ passed | 380 ms |
| `ProfileCompletionPage` | ProfileCompletionPage renders all privacy toggles | ✅ passed | 64 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows the page title and description | ✅ passed | 30 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows errors when required fields are empty on submit | ✅ passed | 144 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows error when name is empty | ✅ passed | 327 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows error when surname is empty | ✅ passed | 271 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows error when location exceeds 255 characters | ✅ passed | 2.49 s |
| `ProfileCompletionPage` | ProfileCompletionPage accepts a valid birth date | ✅ passed | 258 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows error when a non-image file is uploaded | ✅ passed | 48 ms |
| `ProfileCompletionPage` | ProfileCompletionPage accepts a valid image file upload | ✅ passed | 35 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows photo preview after valid image upload | ✅ passed | 27 ms |
| `ProfileCompletionPage` | ProfileCompletionPage remove photo button is not shown before a photo is selected | ✅ passed | 37 ms |
| `ProfileCompletionPage` | ProfileCompletionPage remove photo button appears after a photo is selected | ✅ passed | 57 ms |
| `ProfileCompletionPage` | ProfileCompletionPage clicking remove photo clears the preview, filename, and remove button | ✅ passed | 96 ms |
| `ProfileCompletionPage` | ProfileCompletionPage submits without a photo after removing the selected file | ✅ passed | 290 ms |
| `ProfileCompletionPage` | ProfileCompletionPage calls updateCurrentUser with required fields only | ✅ passed | 154 ms |
| `ProfileCompletionPage` | ProfileCompletionPage navigates to home after successful submission with no 'from' state | ✅ passed | 199 ms |
| `ProfileCompletionPage` | ProfileCompletionPage navigates to original destination after successful submission when 'from' state exists | ✅ passed | 220 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows success toast on profile completion | ✅ passed | 189 ms |
| `ProfileCompletionPage` | ProfileCompletionPage includes optional fields when provided | ✅ passed | 418 ms |
| `ProfileCompletionPage` | ProfileCompletionPage includes profile photo in payload when a valid image is uploaded | ✅ passed | 192 ms |
| `ProfileCompletionPage` | ProfileCompletionPage sends is_name_public in profile payload | ✅ passed | 238 ms |
| `ProfileCompletionPage` | ProfileCompletionPage sends is_username_public in userFields payload | ✅ passed | 212 ms |
| `ProfileCompletionPage` | ProfileCompletionPage sends is_location_public in profile payload when toggled off | ✅ passed | 208 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows generic API error on failure | ✅ passed | 147 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows backend field errors for profile fields | ✅ passed | 181 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows loading state and disables button during submission | ✅ passed | 167 ms |
| `ProfileCompletionPage` | ProfileCompletionPage clears name error when user starts typing | ✅ passed | 74 ms |
| `ProfileCompletionPage` | ProfileCompletionPage clears surname error when user starts typing | ✅ passed | 87 ms |
| `ProfileCompletionPage` | ProfileCompletionPage skip link points to home when no 'from' state | ✅ passed | 27 ms |
| `ProfileCompletionPage` | ProfileCompletionPage skip link points to original destination when 'from' state exists | ✅ passed | 25 ms |
| `ProfilePage` | ProfilePage shows loading skeleton while fetching | ✅ passed | 70 ms |
| `ProfilePage` | ProfilePage displays user info after successful fetch | ✅ passed | 107 ms |
| `ProfilePage` | ProfilePage shows story listing coming soon message | ✅ passed | 27 ms |
| `ProfilePage` | ProfilePage shows error state on API failure | ✅ passed | 202 ms |
| `ProfilePage` | ProfilePage retry button re-fetches data after error | ✅ passed | 113 ms |
| `ProfilePage` | ProfilePage displays story count matching published_story_count | ✅ passed | 32 ms |
| `ProfilePage` | ProfilePage displays singular 'story' when published_story_count is 1 | ✅ passed | 30 ms |
| `ProfilePage` | ProfilePage hides bio when not present | ✅ passed | 37 ms |
| `ProfilePage` | ProfilePage hides total_points when zero | ✅ passed | 37 ms |
| `ProfilePage` | ProfilePage follow integration does NOT render the follow button on the user's own profile | ✅ passed | 49 ms |
| `ProfilePage` | ProfilePage follow integration renders the follow button on someone else's profile with initial state | ✅ passed | 23 ms |
| `ProfilePage` | ProfilePage follow integration displays follower and following counts from the profile payload | ✅ passed | 81 ms |
| `ProfilePage` | ProfilePage follow integration uses singular 'follower' when count is 1 | ✅ passed | 111 ms |
| `ProfilePage` | ProfilePage follow integration opens the followers sheet when the followers count is clicked | ✅ passed | 106 ms |
| `ProfilePage` | ProfilePage follow integration opens the following sheet when the following count is clicked | ✅ passed | 80 ms |
| `ProfilePage` | ProfilePage follow integration optimistically updates the follower count when follow toggles | ✅ passed | 75 ms |
| `ProfilePage` | ProfilePage follow integration defaults follower/following counts to zero when missing from payload | ✅ passed | 54 ms |
| `ProfilePage` | ProfilePage edit profile shows Edit Profile button on own profile | ✅ passed | 50 ms |
| `ProfilePage` | ProfilePage edit profile does NOT show Edit Profile button on another user's profile | ✅ passed | 55 ms |
| `ProfilePage` | ProfilePage edit profile renders EditProfileForm when Edit Profile is clicked | ✅ passed | 104 ms |
| `ProfilePage` | ProfilePage edit profile hides EditProfileForm, re-fetches public and own profile when onSave is called | ✅ passed | 135 ms |
| `ProfilePage` | ProfilePage edit profile hides EditProfileForm without re-fetching when onCancel is called | ✅ passed | 153 ms |
| `ProfilePage` | ProfilePage public profile fields renders profile photo when profile_photo is present | ✅ passed | 19 ms |
| `ProfilePage` | ProfilePage public profile fields renders first and last name when present | ✅ passed | 25 ms |
| `ProfilePage` | ProfilePage public profile fields renders full birth date when birth_date is present | ✅ passed | 26 ms |
| `ProfilePage` | ProfilePage public profile fields falls back to birth_year when only birth_year is present | ✅ passed | 20 ms |
| `ProfilePage` | ProfilePage public profile fields does not render birth info when both absent | ✅ passed | 19 ms |
| `ProfilePage` | ProfilePage own profile — birthday fallback when ownProfileData.birth_date is null falls back to profile.birth_year when own profile has no birth_date set but public | ✅ passed | 26 ms |
| `ProfilePage` | ProfilePage own profile — private field visibility shows private location on own profile | ✅ passed | 41 ms |
| `ProfilePage` | ProfilePage own profile — private field visibility shows Private badge next to private location | ✅ passed | 48 ms |
| `ProfilePage` | ProfilePage own profile — private field visibility shows private bio on own profile | ✅ passed | 29 ms |
| `ProfilePage` | ProfilePage own profile — private field visibility shows private birth date on own profile | ✅ passed | 28 ms |
| `ProfilePage` | ProfilePage own profile — private field visibility shows private name on own profile with Private badge | ✅ passed | 34 ms |
| `ProfilePage` | ProfilePage own profile — private field visibility does NOT show private fields on another user's profile | ✅ passed | 21 ms |
| `RegisterPage` | RegisterPage renders registration form with all required fields | ✅ passed | 393 ms |
| `RegisterPage` | RegisterPage shows error when username is empty | ✅ passed | 619 ms |
| `RegisterPage` | RegisterPage shows error when email is empty | ✅ passed | 366 ms |
| `RegisterPage` | RegisterPage shows error for invalid email format | ✅ passed | 526 ms |
| `RegisterPage` | RegisterPage shows error when password is empty | ✅ passed | 435 ms |
| `RegisterPage` | RegisterPage shows error when password is too short | ✅ passed | 426 ms |
| `RegisterPage` | RegisterPage shows error when password lacks uppercase letter | ✅ passed | 547 ms |
| `RegisterPage` | RegisterPage shows error when password lacks lowercase letter | ✅ passed | 488 ms |
| `RegisterPage` | RegisterPage shows error when password lacks a number | ✅ passed | 473 ms |
| `RegisterPage` | RegisterPage shows error when confirm password is empty | ✅ passed | 328 ms |
| `RegisterPage` | RegisterPage shows error when passwords do not match | ✅ passed | 421 ms |
| `RegisterPage` | RegisterPage calls register with correct arguments on valid submission | ✅ passed | 409 ms |
| `RegisterPage` | RegisterPage navigates to /verify-email after successful registration | ✅ passed | 474 ms |
| `RegisterPage` | RegisterPage passes the original destination in state when navigating to /verify-email | ✅ passed | 453 ms |
| `RegisterPage` | RegisterPage preserves URL search params in state when navigating to /verify-email | ✅ passed | 491 ms |
| `RegisterPage` | RegisterPage shows verification toast after successful registration | ✅ passed | 428 ms |
| `RegisterPage` | RegisterPage shows loading state and disables button during submission | ✅ passed | 493 ms |
| `RegisterPage` | RegisterPage shows generic API error on failure | ✅ passed | 506 ms |
| `RegisterPage` | RegisterPage shows API error with role='alert' for accessibility | ✅ passed | 462 ms |
| `RegisterPage` | RegisterPage displays backend field error for duplicate email | ✅ passed | 409 ms |
| `RegisterPage` | RegisterPage displays backend field error for duplicate username | ✅ passed | 432 ms |
| `RegisterPage` | RegisterPage clears field error when user starts typing in that field | ✅ passed | 81 ms |
| `RegisterPage` | RegisterPage toggles password visibility | ✅ passed | 63 ms |
| `RegisterPage` | RegisterPage toggles confirm password visibility | ✅ passed | 55 ms |
| `RegisterPage` | RegisterPage has a link to the login page | ✅ passed | 40 ms |
| `ResetPasswordPage` | ResetPasswordPage shows missing-token state when token path param is absent | ✅ passed | 306 ms |
| `ResetPasswordPage` | ResetPasswordPage renders form when token is present | ✅ passed | 136 ms |
| `ResetPasswordPage` | ResetPasswordPage shows error when password is empty | ✅ passed | 126 ms |
| `ResetPasswordPage` | ResetPasswordPage validates password strength rules | ✅ passed | 280 ms |
| `ResetPasswordPage` | ResetPasswordPage shows error when passwords do not match | ✅ passed | 334 ms |
| `ResetPasswordPage` | ResetPasswordPage calls resetPassword with token, password, confirmation on valid submit | ✅ passed | 320 ms |
| `ResetPasswordPage` | ResetPasswordPage navigates to /login and shows success toast on success | ✅ passed | 274 ms |
| `ResetPasswordPage` | ResetPasswordPage shows expired-token state with link to forgot-password on token error | ✅ passed | 285 ms |
| `ResetPasswordPage` | ResetPasswordPage shows backend new_password field error | ✅ passed | 253 ms |
| `ResetPasswordPage` | ResetPasswordPage shows loading state during submission | ✅ passed | 322 ms |
| `StoryDetailPage` | StoryDetailPage shows loading skeleton while fetching | ✅ passed | 82 ms |
| `StoryDetailPage` | StoryDetailPage renders story title after successful fetch | ✅ passed | 350 ms |
| `StoryDetailPage` | StoryDetailPage renders location name | ✅ passed | 42 ms |
| `StoryDetailPage` | StoryDetailPage renders formatted time period | ✅ passed | 47 ms |
| `StoryDetailPage` | StoryDetailPage renders submitted date with 'Date added' label | ✅ passed | 48 ms |
| `StoryDetailPage` | StoryDetailPage renders each narrative paragraph separately | ✅ passed | 42 ms |
| `StoryDetailPage` | StoryDetailPage shows not-found state on 404 response | ✅ passed | 21 ms |
| `StoryDetailPage` | StoryDetailPage shows error state on non-404 API failure | ✅ passed | 38 ms |
| `StoryDetailPage` | StoryDetailPage shows API error detail message when provided | ✅ passed | 31 ms |
| `StoryDetailPage` | StoryDetailPage retry button re-fetches the story after error | ✅ passed | 182 ms |
| `StoryDetailPage` | StoryDetailPage stories link is present in loaded state | ✅ passed | 68 ms |
| `StoryDetailPage` | StoryDetailPage stories link is present in not-found state | ✅ passed | 45 ms |
| `StoryDetailPage` | StoryDetailPage stories link is present in error state | ✅ passed | 32 ms |
| `StoryDetailPage` | StoryDetailPage renders contributor name as a link to their profile | ✅ passed | 80 ms |
| `StoryDetailPage` | StoryDetailPage omits contributor name when absent | ✅ passed | 73 ms |
| `StoryDetailPage` | StoryDetailPage renders images from media_items when present | ✅ passed | 44 ms |
| `StoryDetailPage` | StoryDetailPage does not render image section when media_items are absent | ✅ passed | 57 ms |
| `StoryDetailPage` | StoryDetailPage renders image, video, and audio sections when all media types present | ✅ passed | 71 ms |
| `StoryDetailPage` | StoryDetailPage renders video player for stories with video attachments | ✅ passed | 28 ms |
| `StoryDetailPage` | StoryDetailPage renders audio player for stories with audio attachments | ✅ passed | 41 ms |
| `StoryDetailPage` | StoryDetailPage renders multiple video items | ✅ passed | 53 ms |
| `StoryDetailPage` | StoryDetailPage renders multiple audio items | ✅ passed | 50 ms |
| `StoryDetailPage` | StoryDetailPage renders media sections in order: images then videos then audio | ✅ passed | 28 ms |
| `StoryDetailPage` | StoryDetailPage does not render video section when no video media items | ✅ passed | 34 ms |
| `StoryDetailPage` | StoryDetailPage does not render audio section when no audio media items | ✅ passed | 40 ms |
| `StoryDetailPage` | StoryDetailPage shows fallback when video fails to load | ✅ passed | 47 ms |
| `StoryDetailPage` | StoryDetailPage shows fallback when audio fails to load | ✅ passed | 61 ms |
| `StoryDetailPage` | StoryDetailPage shows fallback when image fails to load | ✅ passed | 70 ms |
| `StoryDetailPage` | StoryDetailPage renders map when coordinates are present | ✅ passed | 21 ms |
| `StoryDetailPage` | StoryDetailPage does not render map when coordinates are absent | ✅ passed | 36 ms |
| `StoryDetailPage` | StoryDetailPage omits location when location_name is absent | ✅ passed | 39 ms |
| `StoryDetailPage` | StoryDetailPage omits date when submitted_at is absent | ✅ passed | 37 ms |
| `StoryDetailPage` | StoryDetailPage calls getStoryById with the correct id from the URL | ✅ passed | 27 ms |
| `StoryDetailPage` | StoryDetailPage renders decade time period correctly | ✅ passed | 20 ms |
| `StoryDetailPage` | StoryDetailPage renders LikeButton with story like data | ✅ passed | 13 ms |
| `StoryDetailPage` | StoryDetailPage renders comment count from CommentSection next to like button | ✅ passed | 20 ms |
| `StoryDetailPage` | StoryDetailPage renders CommentSection with story id | ✅ passed | 15 ms |
| `StoryDetailPage` | StoryDetailPage renders year range time period correctly | ✅ passed | 23 ms |
| `StoryDetailPage` | StoryDetailPage back button navigates to map when navigated from map view | ✅ passed | 72 ms |
| `StoryDetailPage` | StoryDetailPage back button navigates to feed when no from state | ✅ passed | 83 ms |
| `StoryDetailPage` | StoryDetailPage delete story does not show delete button when user is not authenticated | ✅ passed | 31 ms |
| `StoryDetailPage` | StoryDetailPage delete story does not show delete button when user is not the owner or admin | ✅ passed | 33 ms |
| `StoryDetailPage` | StoryDetailPage delete story shows delete button when user is the story owner | ✅ passed | 50 ms |
| `StoryDetailPage` | StoryDetailPage delete story shows delete button when user is admin | ✅ passed | 39 ms |
| `StoryDetailPage` | StoryDetailPage delete story does not delete when confirmation is cancelled | ✅ passed | 173 ms |
| `StoryDetailPage` | StoryDetailPage delete story deletes story and navigates to feed on success | ✅ passed | 168 ms |
| `StoryDetailPage` | StoryDetailPage delete story shows error toast on delete failure | ✅ passed | 156 ms |
| `SubmitStoryPage` | SubmitStoryPage renders all form fields | ✅ passed | 427 ms |
| `SubmitStoryPage` | SubmitStoryPage shows validation errors when submitting empty form | ✅ passed | 160 ms |
| `SubmitStoryPage` | SubmitStoryPage shows year input for exact_year time type | ✅ passed | 29 ms |
| `SubmitStoryPage` | SubmitStoryPage shows year range inputs when year_range is selected | ✅ passed | 104 ms |
| `SubmitStoryPage` | SubmitStoryPage validates year range - start must be before end | ✅ passed | 1.07 s |
| `SubmitStoryPage` | SubmitStoryPage validates year range - both years required | ✅ passed | 147 ms |
| `SubmitStoryPage` | SubmitStoryPage rejects image files that are not JPG/PNG | ✅ passed | 28 ms |
| `SubmitStoryPage` | SubmitStoryPage rejects images larger than 2MB | ✅ passed | 34 ms |
| `SubmitStoryPage` | SubmitStoryPage shows image preview for valid image | ✅ passed | 62 ms |
| `SubmitStoryPage` | SubmitStoryPage shows previews for multiple valid images | ✅ passed | 65 ms |
| `SubmitStoryPage` | SubmitStoryPage caps image selection at 3 | ✅ passed | 64 ms |
| `SubmitStoryPage` | SubmitStoryPage shows error when trying to add more than 3 images | ✅ passed | 42 ms |
| `SubmitStoryPage` | SubmitStoryPage removes an image when the remove button is clicked | ✅ passed | 125 ms |
| `SubmitStoryPage` | SubmitStoryPage submits form successfully and navigates | ✅ passed | 504 ms |
| `SubmitStoryPage` | SubmitStoryPage shows API error message on submission failure | ✅ passed | 510 ms |
| `SubmitStoryPage` | SubmitStoryPage renders the Add tag button | ✅ passed | 40 ms |
| `SubmitStoryPage` | SubmitStoryPage uploads image after story creation when image is selected | ✅ passed | 548 ms |
| `SubmitStoryPage` | SubmitStoryPage navigates and shows error toast when image upload fails after story creation | ✅ passed | 483 ms |
| `SubmitStoryPage` | SubmitStoryPage does not call uploadStoryImage when no image is selected | ✅ passed | 428 ms |
| `SubmitStoryPage` | SubmitStoryPage renders video and audio file inputs | ✅ passed | 24 ms |
| `SubmitStoryPage` | SubmitStoryPage rejects video files that are not MP4 or WebM | ✅ passed | 21 ms |
| `SubmitStoryPage` | SubmitStoryPage rejects videos larger than 50MB | ✅ passed | 54 ms |
| `SubmitStoryPage` | SubmitStoryPage rejects audio files that are not MP3, WAV, or OGG | ✅ passed | 40 ms |
| `SubmitStoryPage` | SubmitStoryPage rejects audio files larger than 10MB | ✅ passed | 17 ms |
| `SubmitStoryPage` | SubmitStoryPage uploads video after story creation when video is selected | ✅ passed | 468 ms |
| `SubmitStoryPage` | SubmitStoryPage uploads audio after story creation when audio is selected | ✅ passed | 438 ms |
| `SubmitStoryPage` | SubmitStoryPage shows error toast when video upload fails after story creation | ✅ passed | 421 ms |
| `SubmitStoryPage` | SubmitStoryPage shows error toast when audio upload fails after story creation | ✅ passed | 423 ms |
| `SubmitStoryPage` | SubmitStoryPage shows generic error toast when multiple media uploads fail | ✅ passed | 417 ms |
| `SubmitStoryPage` | SubmitStoryPage does not call uploadStoryMedia when no video or audio is selected | ✅ passed | 440 ms |
| `SubmitStoryPage` | SubmitStoryPage shows selected video filename after a valid video is added | ✅ passed | 41 ms |
| `SubmitStoryPage` | SubmitStoryPage shows selected audio filename after a valid audio is added | ✅ passed | 33 ms |
| `SubmitStoryPage` | SubmitStoryPage allows adding multiple videos up to the limit | ✅ passed | 27 ms |
| `SubmitStoryPage` | SubmitStoryPage allows adding multiple audios up to the limit | ✅ passed | 38 ms |
| `SubmitStoryPage` | SubmitStoryPage caps video selection at 3 and disables input | ✅ passed | 26 ms |
| `SubmitStoryPage` | SubmitStoryPage shows error when trying to add more than 3 videos | ✅ passed | 30 ms |
| `SubmitStoryPage` | SubmitStoryPage caps audio selection at 3 and disables input | ✅ passed | 38 ms |
| `SubmitStoryPage` | SubmitStoryPage shows error when trying to add more than 3 audio files | ✅ passed | 45 ms |
| `SubmitStoryPage` | SubmitStoryPage removes a video when the remove button is clicked | ✅ passed | 99 ms |
| `SubmitStoryPage` | SubmitStoryPage removes an audio when the remove button is clicked | ✅ passed | 119 ms |
| `SubmitStoryPage` | SubmitStoryPage uploads all selected videos after story creation | ✅ passed | 424 ms |
| `SubmitStoryPage` | SubmitStoryPage uploads all selected audio files after story creation | ✅ passed | 514 ms |
| `SubmitStoryPage` | SubmitStoryPage contributor toggle defaults to OFF when user profile is private | ✅ passed | 24 ms |
| `SubmitStoryPage` | SubmitStoryPage contributor toggle defaults to ON when user is null | ✅ passed | 23 ms |
| `TagPage` | TagPage renders the tag heading from slug | ✅ passed | 265 ms |
| `TagPage` | TagPage shows story cards when stories exist | ✅ passed | 26 ms |
| `TagPage` | TagPage shows empty state when no stories match the tag | ✅ passed | 18 ms |
| `TagPage` | TagPage shows story count | ✅ passed | 19 ms |
| `TagPage` | TagPage shows error state on fetch failure | ✅ passed | 17 ms |
| `TagPage` | TagPage disables previous button on first page | ✅ passed | 61 ms |
| `TagPage` | TagPage enables next button when more pages exist | ✅ passed | 40 ms |
| `TagPage` | TagPage fetches next page when Next is clicked | ✅ passed | 89 ms |
| `TagPage` | TagPage calls getTagStories with the correct slug | ✅ passed | 12 ms |
| `TimelinePage` | TimelinePage renders the Timeline heading | ✅ passed | 255 ms |
| `TimelinePage` | TimelinePage renders the four filter pills as a radiogroup | ✅ passed | 69 ms |
| `TimelinePage` | TimelinePage fetches with no year params on first render (default All) | ✅ passed | 16 ms |
| `TimelinePage` | TimelinePage switches to Year + entering 1875 fetches with year_from=year_to=1875 | ✅ passed | 153 ms |
| `TimelinePage` | TimelinePage Decade with 1875 fetches with year_from=1870 and year_to=1879 | ✅ passed | 144 ms |
| `TimelinePage` | TimelinePage shows empty state when count is 0 | ✅ passed | 22 ms |
| `TimelinePage` | TimelinePage shows count of stories | ✅ passed | 38 ms |
| `TimelinePage` | TimelinePage Load more button appends next page results | ✅ passed | 56 ms |
| `TimelinePage` | TimelinePage does not fire requests for partial year input (less than 4 digits) | ✅ passed | 118 ms |
| `TimelinePage` | TimelinePage does not fire a request when range mode has only one side filled | ✅ passed | 108 ms |
| `TimelinePage` | TimelinePage fires a range request when both sides are filled with 4-digit years | ✅ passed | 163 ms |
| `TimelinePage` | TimelinePage passes bbox query string params through to the service | ✅ passed | 7 ms |
| `VerifyEmailPage` | VerifyEmailPage redirects to /register when no email is in route state | ✅ passed | 57 ms |
| `VerifyEmailPage` | VerifyEmailPage renders 6 digit boxes and the email | ✅ passed | 260 ms |
| `VerifyEmailPage` | VerifyEmailPage disables submit until all 6 digits are entered | ✅ passed | 127 ms |
| `VerifyEmailPage` | VerifyEmailPage auto-advances focus to the next box when typing a digit | ✅ passed | 20 ms |
| `VerifyEmailPage` | VerifyEmailPage submits with email and code | ✅ passed | 133 ms |
| `VerifyEmailPage` | VerifyEmailPage auto-logs in and navigates to /complete-profile when password is in state | ✅ passed | 111 ms |
| `VerifyEmailPage` | VerifyEmailPage forwards from-state to /complete-profile after auto-login | ✅ passed | 105 ms |
| `VerifyEmailPage` | VerifyEmailPage falls back to /login when auto-login fails | ✅ passed | 122 ms |
| `VerifyEmailPage` | VerifyEmailPage navigates to /login when password is missing from route state | ✅ passed | 85 ms |
| `VerifyEmailPage` | VerifyEmailPage shows inline error for invalid code | ✅ passed | 113 ms |
| `VerifyEmailPage` | VerifyEmailPage shows resend option when code is expired | ✅ passed | 110 ms |
| `VerifyEmailPage` | VerifyEmailPage handles 429 rate limiting on submit | ✅ passed | 74 ms |
| `VerifyEmailPage` | VerifyEmailPage shows loading state during submission | ✅ passed | 92 ms |
| `VerifyEmailPage` | VerifyEmailPage resend cooldown starts 60s cooldown after a successful resend | ✅ passed | 122 ms |
| `api` | api service attaches Authorization header when access token exists | ✅ passed | 9 ms |
| `api` | api service does not attach Authorization header when no token exists | ✅ passed | 1 ms |
| `api` | api service clears tokens and navigates to /login on 401 when no refresh token | ✅ passed | 10 ms |
| `api` | api service does not crash when navigationRef.navigate is null on 401 | ✅ passed | 2 ms |
| `api` | api service refreshes token and retries original request on 401 | ✅ passed | 2 ms |
| `api` | api service clears tokens and redirects when refresh fails | ✅ passed | 5 ms |
| `api` | api service does not attempt refresh for auth endpoints | ✅ passed | 2 ms |
| `api` | api service does not retry infinitely if retried request also returns 401 | ✅ passed | 3 ms |
| `api` | api service only makes one refresh request for concurrent 401s | ✅ passed | 2 ms |
| `authService` | authService login calls API and stores tokens via tokenStore | ✅ passed | 7 ms |
| `authService` | authService login does not store tokens on failure | ✅ passed | 2 ms |
| `authService` | authService register calls register endpoint and returns data | ✅ passed | 0 ms |
| `authService` | authService verifyEmail posts to /auth/verify-email/ with email and code | ✅ passed | 0 ms |
| `authService` | authService verifyEmail propagates network errors | ✅ passed | 0 ms |
| `authService` | authService verifyEmail propagates server errors with response | ✅ passed | 1 ms |
| `authService` | authService resendVerificationCode posts to /auth/resend-verification/ with email | ✅ passed | 0 ms |
| `authService` | authService resendVerificationCode propagates network errors | ✅ passed | 1 ms |
| `authService` | authService resendVerificationCode propagates server errors with response | ✅ passed | 0 ms |
| `authService` | authService logout calls API with refresh token and clears tokenStore | ✅ passed | 1 ms |
| `authService` | authService logout always resolves even if API call fails | ✅ passed | 2 ms |
| `authService` | authService logout clears tokenStore even when API fails | ✅ passed | 0 ms |
| `authService` | authService forgotPassword posts email to /auth/password-reset/ | ✅ passed | 0 ms |
| `authService` | authService resetPassword posts token and new_password fields to /auth/password-reset/confirm/ | ✅ passed | 0 ms |
| `followService` | followService followUser POSTs to /users/<id>/follow/ and returns response data | ✅ passed | 5 ms |
| `followService` | followService followUser propagates API errors | ✅ passed | 2 ms |
| `followService` | followService unfollowUser DELETEs /users/<id>/follow/ | ✅ passed | 0 ms |
| `followService` | followService unfollowUser propagates API errors | ✅ passed | 0 ms |
| `followService` | followService getFollowers GETs /users/<id>/followers/ with default pagination | ✅ passed | 1 ms |
| `followService` | followService getFollowers passes custom page and pageSize | ✅ passed | 0 ms |
| `followService` | followService getFollowers propagates API errors | ✅ passed | 0 ms |
| `followService` | followService getFollowing GETs /users/<id>/following/ with default pagination | ✅ passed | 0 ms |
| `followService` | followService getFollowing passes custom page and pageSize | ✅ passed | 0 ms |
| `followService` | followService getFollowing propagates API errors | ✅ passed | 0 ms |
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
| `storyService` | storyService getMapStories calls GET /stories/map/ with no params by default | ✅ passed | 0 ms |
| `storyService` | storyService getMapStories returns the GeoJSON FeatureCollection from the map endpoint with totalCount | ✅ passed | 0 ms |
| `storyService` | storyService getMapStories passes yearFrom, yearTo and location filter params to map API | ✅ passed | 0 ms |
| `storyService` | storyService getMapStories calls search API when q is provided and adapts results into a FeatureCollection | ✅ passed | 1 ms |
| `storyService` | storyService getMapStories passes year and location filters to search API when q and filters are combined | ✅ passed | 0 ms |
| `storyService` | storyService getMapStories throws on API error | ✅ passed | 0 ms |
| `storyService` | storyService deleteStory calls api.delete with correct URL | ✅ passed | 0 ms |
| `storyService` | storyService deleteStory throws on API error | ✅ passed | 0 ms |
| `timelineService` | timelineService calls GET /stories/timeline/ and returns response data | ✅ passed | 3 ms |
| `timelineService` | timelineService converts camelCase args to snake_case query params | ✅ passed | 0 ms |
| `timelineService` | timelineService omits undefined params | ✅ passed | 0 ms |
| `timelineService` | timelineService passes bbox params through | ✅ passed | 0 ms |
| `timelineService` | timelineService throws on API error | ✅ passed | 1 ms |
| `tokenStore` | tokenStore stores and retrieves access token | ✅ passed | 10 ms |
| `tokenStore` | tokenStore stores and retrieves refresh token | ✅ passed | 0 ms |
| `tokenStore` | tokenStore clear() resets both tokens to null | ✅ passed | 1 ms |
| `tokenStore` | tokenStore clear() dispatches auth:logout event on window | ✅ passed | 1 ms |
| `tokenStore` | tokenStore setAccessToken persists to localStorage | ✅ passed | 0 ms |
| `tokenStore` | tokenStore setRefreshToken persists to localStorage | ✅ passed | 0 ms |
| `tokenStore` | tokenStore clear() removes tokens and user from localStorage | ✅ passed | 0 ms |
| `tokenStore` | tokenStore reads tokens from localStorage on module load | ✅ passed | 0 ms |
| `userService` | userService getPublicProfile calls GET /users/<id>/ and returns data | ✅ passed | 7 ms |
| `userService` | userService getPublicProfile propagates API errors | ✅ passed | 2 ms |
| `userService` | userService getProfile (alias) is the same function as getPublicProfile | ✅ passed | 3 ms |
| `userService` | userService getOwnProfile calls GET /users/me/ and returns the unwrapped user object | ✅ passed | 0 ms |
| `userService` | userService updateProfile sends PATCH /users/me/ with only user fields when no profile fields given | ✅ passed | 0 ms |
| `userService` | userService updateProfile nests profile fields under 'profile' key | ✅ passed | 1 ms |
| `userService` | userService updateProfile omits 'profile' key when profileFields is empty | ✅ passed | 0 ms |
| `userService` | userService updateProfile returns response data | ✅ passed | 0 ms |
| `userService` | userService updateProfile propagates API errors | ✅ passed | 0 ms |
| `userService` | userService uploadProfilePhoto sends POST /users/me/photo/ as multipart with correct field name | ✅ passed | 5 ms |
| `userService` | userService uploadProfilePhoto propagates API errors | ✅ passed | 0 ms |
| `userService` | userService removeProfilePhoto sends DELETE /users/me/photo/ | ✅ passed | 0 ms |
| `userService` | userService removeProfilePhoto propagates API errors | ✅ passed | 0 ms |
| `AppLayout` | AppLayout renders navbar with public links | ✅ passed | 102 ms |
| `AppLayout` | AppLayout shows Login and Register buttons when unauthenticated | ✅ passed | 23 ms |
| `AppLayout` | AppLayout shows Submit Story link for unauthenticated users | ✅ passed | 16 ms |
| `AppLayout` | AppLayout shows username linking to profile, Logout, and Submit Story when authenticated | ✅ passed | 296 ms |
| `AppLayout` | AppLayout highlights active route | ✅ passed | 27 ms |
| `AppLayout` | AppLayout calls logout and navigates to / on logout click | ✅ passed | 85 ms |
| `AppLayout` | AppLayout renders page content via Outlet | ✅ passed | 12 ms |
| `AppLayout` | AppLayout Map link carries current search params when on the Feed page | ✅ passed | 67 ms |
| `AppLayout` | AppLayout Feed link carries current search params when on the Map page | ✅ passed | 56 ms |
| `AppLayout` | AppLayout Map and Feed links use bare paths when on a non-filter page | ✅ passed | 62 ms |
| `AppLayout` | AppLayout Map and Feed links use bare paths when there are no active filters | ✅ passed | 38 ms |
| `AppLayout` | AppLayout Map link is still highlighted when filters are active on /map | ✅ passed | 22 ms |
| `AppLayout` | AppLayout Feed link is still highlighted when filters are active on / | ✅ passed | 15 ms |
| `AppLayout` | AppLayout renders mobile hamburger button | ✅ passed | 15 ms |
| `AppLayout` | AppLayout mobile drawer Login button navigates to /login | ✅ passed | 204 ms |
| `AppLayout` | AppLayout mobile drawer Register button navigates to /register | ✅ passed | 185 ms |
| `FollowButton` | FollowButton unauthenticated visitor renders a login link instead of a toggle button | ✅ passed | 223 ms |
| `FollowButton` | FollowButton unauthenticated visitor does not call follow APIs | ✅ passed | 48 ms |
| `FollowButton` | FollowButton authenticated user, not yet following renders 'Follow' label | ✅ passed | 27 ms |
| `FollowButton` | FollowButton authenticated user, not yet following optimistically switches to 'Following' on click and calls followUser | ✅ passed | 57 ms |
| `FollowButton` | FollowButton authenticated user, not yet following invokes onChange with the new following state | ✅ passed | 29 ms |
| `FollowButton` | FollowButton authenticated user, not yet following reverts to 'Follow' and calls onChange(false) when followUser rejects | ✅ passed | 49 ms |
| `FollowButton` | FollowButton authenticated user, already following renders 'Following' label | ✅ passed | 15 ms |
| `FollowButton` | FollowButton authenticated user, already following optimistically switches to 'Follow' on click and calls unfollowUser | ✅ passed | 28 ms |
| `FollowButton` | FollowButton authenticated user, already following reverts to 'Following' when unfollowUser rejects | ✅ passed | 33 ms |
| `FollowListSheet` | FollowListSheet loads followers on open and renders them | ✅ passed | 426 ms |
| `FollowListSheet` | FollowListSheet appends the second page when 'Load more' is clicked | ✅ passed | 177 ms |
| `FollowListSheet` | FollowListSheet shows an ErrorState with retry when the initial load fails | ✅ passed | 92 ms |
| `FollowListSheet` | FollowListSheet shows an EmptyState when there are no followers | ✅ passed | 66 ms |
| `FollowListSheet` | FollowListSheet closes the sheet when a user link is clicked | ✅ passed | 98 ms |
| `FollowListSheet` | FollowListSheet uses the following endpoint in following mode and renders its empty copy | ✅ passed | 45 ms |
| `FollowListSheet` | FollowListSheet treats malformed payloads as an empty list | ✅ passed | 50 ms |
| `BookmarkButton` | BookmarkButton unauthenticated user renders the bookmark button | ✅ passed | 236 ms |
| `BookmarkButton` | BookmarkButton unauthenticated user navigates to login on click | ✅ passed | 57 ms |
| `BookmarkButton` | BookmarkButton unauthenticated user does not call addBookmark when unauthenticated | ✅ passed | 53 ms |
| `BookmarkButton` | BookmarkButton authenticated user renders 'Save story' button when not bookmarked | ✅ passed | 29 ms |
| `BookmarkButton` | BookmarkButton authenticated user renders 'Remove bookmark' button when already bookmarked | ✅ passed | 24 ms |
| `BookmarkButton` | BookmarkButton authenticated user optimistically sets bookmarked and calls addBookmark | ✅ passed | 47 ms |
| `BookmarkButton` | BookmarkButton authenticated user optimistically unsets bookmarked and calls removeBookmark | ✅ passed | 38 ms |
| `BookmarkButton` | BookmarkButton authenticated user reverts to unbookmarked on addBookmark failure | ✅ passed | 32 ms |
| `BookmarkButton` | BookmarkButton authenticated user reverts to bookmarked on removeBookmark failure | ✅ passed | 31 ms |
| `BookmarkButton` | BookmarkButton authenticated user calls onToggle with new state after successful bookmark | ✅ passed | 27 ms |
| `BookmarkButton` | BookmarkButton authenticated user calls onToggle with false after successful unbookmark | ✅ passed | 20 ms |
| `BookmarkButton` | BookmarkButton authenticated user does not call onToggle on API failure | ✅ passed | 27 ms |
| `CommentSection` | CommentSection loading and error states shows loading indicator while fetching | ✅ passed | 61 ms |
| `CommentSection` | CommentSection loading and error states shows error message when fetch fails | ✅ passed | 191 ms |
| `CommentSection` | CommentSection comment list rendering shows empty state when no comments | ✅ passed | 10 ms |
| `CommentSection` | CommentSection comment list rendering renders a list of comments with author and text | ✅ passed | 54 ms |
| `CommentSection` | CommentSection comment list rendering displays comments in reverse chronological order (most recent first) | ✅ passed | 55 ms |
| `CommentSection` | CommentSection comment list rendering shows the comment count in the heading | ✅ passed | 56 ms |
| `CommentSection` | CommentSection comment list rendering renders 'Anonymous' for comments without an author username | ✅ passed | 11 ms |
| `CommentSection` | CommentSection comment list rendering does not render a profile link for anonymous comments | ✅ passed | 11 ms |
| `CommentSection` | CommentSection unauthenticated user shows a login prompt instead of the comment form | ✅ passed | 30 ms |
| `CommentSection` | CommentSection unauthenticated user login prompt links to /login | ✅ passed | 32 ms |
| `CommentSection` | CommentSection authenticated user shows the comment input form | ✅ passed | 64 ms |
| `CommentSection` | CommentSection authenticated user submits a new comment and shows it at the top | ✅ passed | 226 ms |
| `CommentSection` | CommentSection authenticated user disables submit button and shows loading state during submission | ✅ passed | 112 ms |
| `CommentSection` | CommentSection authenticated user clears the input after successful submission | ✅ passed | 126 ms |
| `CommentSection` | CommentSection authenticated user shows an error message when comment submission fails | ✅ passed | 121 ms |
| `CommentSection` | CommentSection authenticated user disables submit when text is empty | ✅ passed | 29 ms |
| `CommentSection` | CommentSection authenticated user shows delete button only on own comments | ✅ passed | 27 ms |
| `CommentSection` | CommentSection authenticated user clicking delete shows inline confirmation with Delete and Cancel buttons | ✅ passed | 103 ms |
| `CommentSection` | CommentSection authenticated user hides the trash icon while inline confirmation is open | ✅ passed | 91 ms |
| `CommentSection` | CommentSection authenticated user deletes own comment after inline confirmation | ✅ passed | 93 ms |
| `CommentSection` | CommentSection authenticated user cancelling inline confirmation keeps the comment and restores the trash icon | ✅ passed | 128 ms |
| `CommentSection` | CommentSection authenticated user shows an error message when delete fails | ✅ passed | 129 ms |
| `CommentSection` | CommentSection onUserCommentedChange callback calls onUserCommentedChange(false) when the current user has no comments | ✅ passed | 6 ms |
| `CommentSection` | CommentSection onUserCommentedChange callback calls onUserCommentedChange(true) when the current user has a comment | ✅ passed | 57 ms |
| `CommentSection` | CommentSection onUserCommentedChange callback calls onUserCommentedChange(false) when user is unauthenticated | ✅ passed | 7 ms |
| `CommentSection` | CommentSection onUserCommentedChange callback calls onUserCommentedChange(true) after the user posts a new comment | ✅ passed | 134 ms |
| `LikeButton` | LikeButton unauthenticated user displays the like count | ✅ passed | 46 ms |
| `LikeButton` | LikeButton unauthenticated user shows a login prompt instead of a toggle button | ✅ passed | 184 ms |
| `LikeButton` | LikeButton unauthenticated user login prompt links to /login | ✅ passed | 39 ms |
| `LikeButton` | LikeButton authenticated user renders a like button with the current count | ✅ passed | 39 ms |
| `LikeButton` | LikeButton authenticated user shows 'Unlike story' label when already liked | ✅ passed | 25 ms |
| `LikeButton` | LikeButton authenticated user optimistically increments count and calls likeStory on click | ✅ passed | 58 ms |
| `LikeButton` | LikeButton authenticated user optimistically decrements count and calls unlikeStory when unliking | ✅ passed | 52 ms |
| `LikeButton` | LikeButton authenticated user reverts like on API error | ✅ passed | 49 ms |
| `LikeButton` | LikeButton authenticated user reverts unlike on API error | ✅ passed | 51 ms |
| `MapPicker` | MapPicker renders the map container | ✅ passed | 31 ms |
| `MapPicker` | MapPicker does not show marker when value is null | ✅ passed | 4 ms |
| `MapPicker` | MapPicker shows marker when value is provided | ✅ passed | 5 ms |
| `MapPicker` | MapPicker displays coordinates when value is provided | ✅ passed | 9 ms |
| `MapPicker` | MapPicker shows instruction text when no location selected | ✅ passed | 5 ms |
| `MapPicker` | MapPicker calls onChange when map is clicked | ✅ passed | 5 ms |
| `MapView` | MapView renders the map container | ✅ passed | 35 ms |
| `MapView` | MapView renders a marker for each feature in the FeatureCollection | ✅ passed | 19 ms |
| `MapView` | MapView passes the FeatureCollection as-is to the GeoJSON layer | ✅ passed | 5 ms |
| `MapView` | MapView does not render a GeoJSON layer when the FeatureCollection is empty | ✅ passed | 3 ms |
| `MapView` | MapView handles a missing featureCollection prop without crashing | ✅ passed | 3 ms |
| `MapView` | MapView shows loading overlay when loading is true | ✅ passed | 149 ms |
| `MapView` | MapView hides loading overlay when loading is false | ✅ passed | 4 ms |
| `MapView` | MapView exposes the feature title in the marker element | ✅ passed | 7 ms |
| `MapView` | onEachFeature binds a popup whose HTML contains title, location, time period, and a Read more link | ✅ passed | 1 ms |
| `MapView` | onEachFeature omits the location line when location_name is missing | ✅ passed | 1 ms |
| `MapView` | StoryLinkInterceptor intercepts clicks on /stories/ anchors inside the map and navigates via react-router | ✅ passed | 98 ms |
| `StoryPopup` | StoryPopup renders title, location, and time period | ✅ passed | 38 ms |
| `StoryPopup` | StoryPopup handles missing location_name | ✅ passed | 4 ms |
| `StoryPopup` | StoryPopup 'Read more' links to the correct story URL | ✅ passed | 4 ms |
| `EditProfileForm` | EditProfileForm field pre-population pre-populates username | ✅ passed | 109 ms |
| `EditProfileForm` | EditProfileForm field pre-population pre-populates first name and last name from own profile | ✅ passed | 30 ms |
| `EditProfileForm` | EditProfileForm field pre-population pre-populates location and bio | ✅ passed | 21 ms |
| `EditProfileForm` | EditProfileForm field pre-population pre-populates birth date | ✅ passed | 15 ms |
| `EditProfileForm` | EditProfileForm field pre-population reflects privacy flags from profile - birth date switch is off (Private) | ✅ passed | 281 ms |
| `EditProfileForm` | EditProfileForm field pre-population handles missing profile gracefully with empty defaults | ✅ passed | 19 ms |
| `EditProfileForm` | EditProfileForm visibility toggles location toggle is on (Public) when is_location_public is true | ✅ passed | 71 ms |
| `EditProfileForm` | EditProfileForm visibility toggles toggles location from Public to Private on click | ✅ passed | 162 ms |
| `EditProfileForm` | EditProfileForm visibility toggles toggles name visibility and sends updated value on save | ✅ passed | 126 ms |
| `EditProfileForm` | EditProfileForm photo upload shows error for unsupported file type | ✅ passed | 25 ms |
| `EditProfileForm` | EditProfileForm photo upload shows error when file exceeds 2 MB | ✅ passed | 21 ms |
| `EditProfileForm` | EditProfileForm photo upload shows preview image when a valid file is selected | ✅ passed | 25 ms |
| `EditProfileForm` | EditProfileForm photo upload clears preview when Remove photo is clicked | ✅ passed | 60 ms |
| `EditProfileForm` | EditProfileForm bio displays character counter | ✅ passed | 13 ms |
| `EditProfileForm` | EditProfileForm bio updates counter as user types | ✅ passed | 71 ms |
| `EditProfileForm` | EditProfileForm bio shows validation error on submit when bio exceeds 500 chars | ✅ passed | 62 ms |
| `EditProfileForm` | EditProfileForm birth date validation shows error when birth date is in the future | ✅ passed | 70 ms |
| `EditProfileForm` | EditProfileForm birth date validation shows error when birth date is before 1900 | ✅ passed | 84 ms |
| `EditProfileForm` | EditProfileForm cancel calls onCancel when Cancel button is clicked | ✅ passed | 51 ms |
| `EditProfileForm` | EditProfileForm private profile toggle renders the username visibility toggle switch | ✅ passed | 42 ms |
| `EditProfileForm` | EditProfileForm private profile toggle toggle shows Public when is_username_public is true | ✅ passed | 51 ms |
| `EditProfileForm` | EditProfileForm private profile toggle toggle shows Private when is_username_public is false | ✅ passed | 36 ms |
| `EditProfileForm` | EditProfileForm private profile toggle clicking the toggle flips it from Public to Private | ✅ passed | 62 ms |
| `EditProfileForm` | EditProfileForm private profile toggle clicking the toggle twice returns it to Public | ✅ passed | 80 ms |
| `EditProfileForm` | EditProfileForm private profile toggle sends is_username_public: false when private profile is enabled on save | ✅ passed | 101 ms |
| `EditProfileForm` | EditProfileForm private profile toggle sends is_username_public: true when private profile is disabled on save | ✅ passed | 100 ms |
| `EditProfileForm` | EditProfileForm private profile toggle shows helper text indicating identity is hidden when private | ✅ passed | 56 ms |
| `EditProfileForm` | EditProfileForm private profile toggle shows helper text indicating identity is visible when public | ✅ passed | 10 ms |
| `EditProfileForm` | EditProfileForm username validation shows error and blocks save when username is empty | ✅ passed | 58 ms |
| `EditProfileForm` | EditProfileForm username validation clears username error when user starts typing | ✅ passed | 92 ms |
| `EditProfileForm` | EditProfileForm save flow sends all profile fields to updateProfile | ✅ passed | 52 ms |
| `EditProfileForm` | EditProfileForm save flow calls uploadProfilePhoto before updateProfile when new photo selected | ✅ passed | 61 ms |
| `EditProfileForm` | EditProfileForm save flow calls removeProfilePhoto before updateProfile when photo removed | ✅ passed | 85 ms |
| `EditProfileForm` | EditProfileForm save flow does not call uploadProfilePhoto or removeProfilePhoto when photo unchanged | ✅ passed | 50 ms |
| `EditProfileForm` | EditProfileForm save flow shows success toast and calls onSave after successful save | ✅ passed | 46 ms |
| `EditProfileForm` | EditProfileForm save flow shows error toast when updateProfile fails | ✅ passed | 44 ms |
| `EditProfileForm` | EditProfileForm save flow calls updateUser with the updateProfile response data after successful save | ✅ passed | 49 ms |
| `EditProfileForm` | EditProfileForm save flow disables Cancel during save | ✅ passed | 53 ms |
| `SavedStoriesTab` | SavedStoriesTab shows loading spinner while fetching | ✅ passed | 49 ms |
| `SavedStoriesTab` | SavedStoriesTab shows empty state when no bookmarks | ✅ passed | 27 ms |
| `SavedStoriesTab` | SavedStoriesTab renders story cards for each bookmark | ✅ passed | 21 ms |
| `SavedStoriesTab` | SavedStoriesTab shows total count of saved stories | ✅ passed | 14 ms |
| `SavedStoriesTab` | SavedStoriesTab shows singular 'story' for count of 1 | ✅ passed | 10 ms |
| `SavedStoriesTab` | SavedStoriesTab shows error state on fetch failure | ✅ passed | 21 ms |
| `SavedStoriesTab` | SavedStoriesTab removes story from list when un-bookmarked and shows toast | ✅ passed | 248 ms |
| `SavedStoriesTab` | SavedStoriesTab shows 'Load more' button when there is a next page | ✅ passed | 54 ms |
| `SavedStoriesTab` | SavedStoriesTab does not show 'Load more' when no next page | ✅ passed | 7 ms |
| `SavedStoriesTab` | SavedStoriesTab loads more stories when 'Load more' is clicked | ✅ passed | 73 ms |
| `SavedStoriesTab` | SavedStoriesTab calls getBookmarks with the correct userId | ✅ passed | 7 ms |
| `ActiveFilters` | ActiveFilters renders nothing when no filters are active | ✅ passed | 26 ms |
| `ActiveFilters` | ActiveFilters shows a chip for the search query | ✅ passed | 49 ms |
| `ActiveFilters` | ActiveFilters shows a combined year range chip when both yearFrom and yearTo are set | ✅ passed | 10 ms |
| `ActiveFilters` | ActiveFilters shows 'From N' chip when only yearFrom is set | ✅ passed | 12 ms |
| `ActiveFilters` | ActiveFilters shows 'To N' chip when only yearTo is set | ✅ passed | 6 ms |
| `ActiveFilters` | ActiveFilters shows a location chip | ✅ passed | 5 ms |
| `ActiveFilters` | ActiveFilters shows multiple chips simultaneously | ✅ passed | 12 ms |
| `ActiveFilters` | ActiveFilters shows a Clear all button when any filter is active | ✅ passed | 178 ms |
| `ActiveFilters` | ActiveFilters calls onRemove('q') when search chip X is clicked | ✅ passed | 66 ms |
| `ActiveFilters` | ActiveFilters calls onRemove('year_range') when combined year chip X is clicked | ✅ passed | 56 ms |
| `ActiveFilters` | ActiveFilters calls onRemove('year_from') when From chip X is clicked | ✅ passed | 44 ms |
| `ActiveFilters` | ActiveFilters calls onRemove('location') when location chip X is clicked | ✅ passed | 65 ms |
| `ActiveFilters` | ActiveFilters calls onClearAll when Clear all button is clicked | ✅ passed | 32 ms |
| `ActiveFilters` | ActiveFilters renders nothing when tags is empty and no other filters | ✅ passed | 1 ms |
| `ActiveFilters` | ActiveFilters shows a chip for each selected tag | ✅ passed | 6 ms |
| `ActiveFilters` | ActiveFilters shows Clear all when only tags are active | ✅ passed | 18 ms |
| `ActiveFilters` | ActiveFilters calls onRemoveTag with tag name when tag chip X is clicked | ✅ passed | 42 ms |
| `ActiveFilters` | ActiveFilters shows both tag chips and regular filter chips simultaneously | ✅ passed | 9 ms |
| `FilterPanel` | FilterPanel renders a Filters toggle button | ✅ passed | 247 ms |
| `FilterPanel` | FilterPanel shows active filter count badge when activeCount > 0 | ✅ passed | 39 ms |
| `FilterPanel` | FilterPanel panel is initially hidden | ✅ passed | 6 ms |
| `FilterPanel` | FilterPanel opens the panel when toggle button is clicked | ✅ passed | 77 ms |
| `FilterPanel` | FilterPanel closes the panel after clicking Apply | ✅ passed | 94 ms |
| `FilterPanel` | FilterPanel calls onApply with entered values when Apply is clicked | ✅ passed | 317 ms |
| `FilterPanel` | FilterPanel shows validation error when yearFrom > yearTo | ✅ passed | 223 ms |
| `FilterPanel` | FilterPanel resets form and calls onApply with empty values when Reset filters is clicked | ✅ passed | 52 ms |
| `FilterPanel` | FilterPanel shows tag section when panel is open | ✅ passed | 62 ms |
| `FilterPanel` | FilterPanel calls onApply with selected tags when Apply is clicked | ✅ passed | 73 ms |
| `FilterPanel` | FilterPanel opens tag dropdown and shows suggestions | ✅ passed | 87 ms |
| `FilterPanel` | FilterPanel selecting a tag suggestion adds it to the local tags | ✅ passed | 128 ms |
| `FilterPanel` | FilterPanel initialises form fields from props on mount | ✅ passed | 27 ms |
| `FilterPanel` | FilterPanel year fields are empty on first open (placeholder visible) | ✅ passed | 26 ms |
| `FilterPanel` | FilterPanel both inputs have min=1000 and max=2030 | ✅ passed | 27 ms |
| `FilterPanel` | FilterPanel ArrowUp on empty From year sets it to 1980 | ✅ passed | 58 ms |
| `FilterPanel` | FilterPanel ArrowUp on empty To year sets it to 2026 | ✅ passed | 52 ms |
| `FilterPanel` | FilterPanel shows validation error when year is below 1000 | ✅ passed | 96 ms |
| `FilterPanel` | FilterPanel clamps typed year above 2030 to 2030 on From year field | ✅ passed | 74 ms |
| `FilterPanel` | FilterPanel clamps typed year above 2030 to 2030 on To year field | ✅ passed | 67 ms |
| `FilterPanel` | FilterPanel does not clamp years within valid range | ✅ passed | 71 ms |
| `SearchBar` | SearchBar renders a search input | ✅ passed | 250 ms |
| `SearchBar` | SearchBar shows the defaultValue in the input | ✅ passed | 27 ms |
| `SearchBar` | SearchBar shows a clear button only when input has a value | ✅ passed | 106 ms |
| `SearchBar` | SearchBar calls onSearch with empty string when clear button is clicked | ✅ passed | 32 ms |
| `SearchBar` | SearchBar syncs input value when defaultValue prop changes | ✅ passed | 49 ms |
| `SearchBar` | SearchBar debounce behaviour (fake timers) does not call onSearch immediately after input changes | ✅ passed | 30 ms |
| `SearchBar` | SearchBar debounce behaviour (fake timers) calls onSearch after the 300 ms debounce window | ✅ passed | 14 ms |
| `SearchBar` | SearchBar debounce behaviour (fake timers) does not call onSearch on initial mount | ✅ passed | 4 ms |
| `SearchBar` | SearchBar debounce behaviour (fake timers) calls onSearch with the latest value after the user pauses typing | ✅ passed | 17 ms |
| `SearchFilter` | SearchFilter renders search bar and filters button | ✅ passed | 282 ms |
| `SearchFilter` | SearchFilter does not show active filters section when no filters are set | ✅ passed | 14 ms |
| `SearchFilter` | SearchFilter pre-populates search input from URL param q | ✅ passed | 55 ms |
| `SearchFilter` | SearchFilter pre-shows active filter chips from URL params | ✅ passed | 19 ms |
| `SearchFilter` | SearchFilter pre-shows search chip from URL param q | ✅ passed | 9 ms |
| `SearchFilter` | SearchFilter removing a chip removes it from the active filters | ✅ passed | 125 ms |
| `SearchFilter` | SearchFilter Clear all removes all active filters | ✅ passed | 68 ms |
| `SearchFilter` | SearchFilter shows year range chip after applying year filters via panel | ✅ passed | 280 ms |
| `SearchFilter` | SearchFilter shows location chip after applying location filter via panel | ✅ passed | 206 ms |
| `SearchFilter` | SearchFilter shows filter count badge on the Filters button when filters are active | ✅ passed | 31 ms |
| `SearchFilter` | SearchFilter shows tag chip from URL tags param | ✅ passed | 9 ms |
| `SearchFilter` | SearchFilter shows multiple tag chips from URL tags param | ✅ passed | 10 ms |
| `SearchFilter` | SearchFilter includes tag count in filter badge | ✅ passed | 24 ms |
| `SearchFilter` | SearchFilter removing a tag chip removes it from active filters | ✅ passed | 41 ms |
| `SearchFilter` | SearchFilter Clear all also clears tag chips | ✅ passed | 40 ms |
| `SearchFilter` | SearchFilter removing the year range chip removes it and clears search input value updates | ✅ passed | 41 ms |
| `TagFilterInput` | TagFilterInput renders the Tags label and add button | ✅ passed | 272 ms |
| `TagFilterInput` | TagFilterInput shows selected tag chips | ✅ passed | 16 ms |
| `TagFilterInput` | TagFilterInput shows remove button for each selected chip | ✅ passed | 63 ms |
| `TagFilterInput` | TagFilterInput calls onChange when a chip's remove button is clicked | ✅ passed | 88 ms |
| `TagFilterInput` | TagFilterInput opens dropdown when Add tag button is clicked | ✅ passed | 57 ms |
| `TagFilterInput` | TagFilterInput shows suggestions from searchTags | ✅ passed | 66 ms |
| `TagFilterInput` | TagFilterInput excludes already-selected tags from suggestions | ✅ passed | 94 ms |
| `TagFilterInput` | TagFilterInput calls onChange with added tag when a suggestion is clicked | ✅ passed | 101 ms |
| `TagFilterInput` | TagFilterInput shows 'No tags found' when searchTags returns empty | ✅ passed | 68 ms |
| `TagFilterInput` | TagFilterInput Enter key selects the first suggestion | ✅ passed | 70 ms |
| `TagFilterInput` | TagFilterInput Escape key closes the dropdown | ✅ passed | 34 ms |
| `StoryCard` | truncateAtWord returns the original text when within the limit | ✅ passed | 2 ms |
| `StoryCard` | truncateAtWord truncates at a word boundary and appends ellipsis | ✅ passed | 0 ms |
| `StoryCard` | truncateAtWord does not cut mid-word when a space exists before the limit | ✅ passed | 0 ms |
| `StoryCard` | truncateAtWord hard-cuts a single long word with no spaces | ✅ passed | 0 ms |
| `StoryCard` | formatTimePeriod formats exact_year | ✅ passed | 0 ms |
| `StoryCard` | formatTimePeriod formats approximate_year with c. prefix | ✅ passed | 0 ms |
| `StoryCard` | formatTimePeriod formats decade | ✅ passed | 0 ms |
| `StoryCard` | formatTimePeriod formats year_range | ✅ passed | 0 ms |
| `StoryCard` | formatTimePeriod returns empty string for unknown time_type | ✅ passed | 0 ms |
| `StoryCard` | StoryCard renders the story title | ✅ passed | 88 ms |
| `StoryCard` | StoryCard renders the location name | ✅ passed | 12 ms |
| `StoryCard` | StoryCard renders the formatted time period | ✅ passed | 10 ms |
| `StoryCard` | StoryCard renders preview_text with a trailing ellipsis | ✅ passed | 10 ms |
| `StoryCard` | StoryCard renders nothing for preview when preview_text is absent | ✅ passed | 14 ms |
| `StoryCard` | StoryCard renders the contributor name | ✅ passed | 6 ms |
| `StoryCard` | StoryCard renders 'Anonymous' when contributor_name is null (private profile) | ✅ passed | 7 ms |
| `StoryCard` | StoryCard renders 'Anonymous' when contributor_name is absent | ✅ passed | 10 ms |
| `StoryCard` | StoryCard card link points to /stories/:id | ✅ passed | 188 ms |
| `StoryCard` | StoryCard renders year_range time period | ✅ passed | 11 ms |
| `StoryCard` | StoryCard renders approximate_year time period | ✅ passed | 18 ms |
| `StoryCard` | StoryCard renders decade time period | ✅ passed | 15 ms |
| `StoryCard` | StoryCard renders heart as not liked by default | ✅ passed | 9 ms |
| `StoryCard` | StoryCard renders heart as liked when user_has_liked is true | ✅ passed | 7 ms |
| `StoryDetailMap` | StoryDetailMap renders the map container | ✅ passed | 44 ms |
| `StoryDetailMap` | StoryDetailMap centers the map on the provided coordinates | ✅ passed | 5 ms |
| `StoryDetailMap` | StoryDetailMap renders a marker at the provided coordinates | ✅ passed | 4 ms |
| `StoryDetailMap` | StoryDetailMap uses zoom level 14 | ✅ passed | 4 ms |
| `StructuredData` | StructuredData renders a <script type='application/ld+json'> tag | ✅ passed | 46 ms |
| `StructuredData` | StructuredData returns null when neither story nor user is provided | ✅ passed | 2 ms |
| `StructuredData` | StructuredData escapes </script> sequences in user-supplied content | ✅ passed | 6 ms |
| `StructuredData` | StructuredData story mapping includes author.name when contributor_name is present | ✅ passed | 7 ms |
| `StructuredData` | StructuredData story mapping omits author entirely when contributor_name is null (anonymous story) | ✅ passed | 3 ms |
| `StructuredData` | StructuredData story mapping does not emit image/audio/video keys when there are no media items | ✅ passed | 4 ms |
| `StructuredData` | StructuredData story mapping does not emit keywords when tags are absent or empty | ✅ passed | 6 ms |
| `StructuredData` | StructuredData story mapping emits keywords when tags are provided | ✅ passed | 2 ms |
| `StructuredData` | StructuredData story mapping splits mixed media items into image/audio/video arrays | ✅ passed | 7 ms |
| `StructuredData` | StructuredData story mapping temporal coverage derivation exact_year yields the year as a string | ✅ passed | 3 ms |
| `StructuredData` | StructuredData story mapping temporal coverage derivation approximate_year yields the year as a string | ✅ passed | 4 ms |
| `StructuredData` | StructuredData story mapping temporal coverage derivation decade yields start/end of the decade | ✅ passed | 3 ms |
| `StructuredData` | StructuredData story mapping temporal coverage derivation year_range yields start/end | ✅ passed | 2 ms |
| `StructuredData` | StructuredData story mapping temporal coverage derivation prefers temporal_coverage_iso8601 from the API over derivation | ✅ passed | 2 ms |
| `StructuredData` | StructuredData user mapping emits Person with name and the canonical @id | ✅ passed | 5 ms |
| `StructuredData` | StructuredData user mapping omits name when username is null (privacy) | ✅ passed | 7 ms |
| `TagChip` | TagChip renders the tag name | ✅ passed | 59 ms |
| `TagChip` | TagChip renders as a link to /tags/:slug when no onRemove | ✅ passed | 174 ms |
| `TagChip` | TagChip renders a remove button when onRemove is provided | ✅ passed | 41 ms |
| `TagChip` | TagChip calls onRemove with the tag when X is clicked | ✅ passed | 65 ms |
| `TagInput` | toSlug lowercases text | ✅ passed | 3 ms |
| `TagInput` | toSlug replaces spaces with hyphens | ✅ passed | 0 ms |
| `TagInput` | toSlug removes non-alphanumeric characters | ✅ passed | 0 ms |
| `TagInput` | toSlug collapses multiple hyphens | ✅ passed | 0 ms |
| `TagInput` | toSlug strips leading/trailing hyphens | ✅ passed | 0 ms |
| `TagInput` | getTagColorClass returns a non-empty class string | ✅ passed | 0 ms |
| `TagInput` | getTagColorClass returns the same color for the same tag name | ✅ passed | 0 ms |
| `TagInput` | TagInput renders the Add tag button when fewer than 3 tags are selected | ✅ passed | 205 ms |
| `TagInput` | TagInput hides the Add tag button when 3 tags are selected | ✅ passed | 89 ms |
| `TagInput` | TagInput opens the panel and focuses the search input when Add tag is clicked | ✅ passed | 95 ms |
| `TagInput` | TagInput fetches all tags immediately when the panel opens | ✅ passed | 66 ms |
| `TagInput` | TagInput filters the list as the user types | ✅ passed | 452 ms |
| `TagInput` | TagInput calls onChange with the selected tag when an option is clicked | ✅ passed | 82 ms |
| `TagInput` | TagInput shows a Create option for text with no exact match | ✅ passed | 122 ms |
| `TagInput` | TagInput auto-formats to slug and calls createOrGetTag when Create is clicked | ✅ passed | 129 ms |
| `TagInput` | TagInput closes the panel after the 3rd tag is added | ✅ passed | 116 ms |
| `TagInput` | TagInput renders selected tags as chips with a remove button | ✅ passed | 33 ms |
| `TagInput` | TagInput calls onChange without the removed tag when X is clicked | ✅ passed | 35 ms |
| `TagInput` | TagInput excludes already-selected tags from the suggestion list | ✅ passed | 49 ms |
| `TimelineEntry` | TimelineEntry renders the story title | ✅ passed | 78 ms |
| `TimelineEntry` | TimelineEntry links the card to /stories/<id> | ✅ passed | 198 ms |
| `TimelineEntry` | TimelineEntry renders the year as the bullet label for exact_year | ✅ passed | 6 ms |
| `TimelineEntry` | TimelineEntry renders the decade as the bullet label for decade time_type | ✅ passed | 5 ms |
| `TimelineEntry` | TimelineEntry renders the photo when photo_url is provided | ✅ passed | 48 ms |
| `TimelineEntry` | TimelineEntry does not render any image when photo_url is null | ✅ passed | 12 ms |
| `TimelineEntry` | TimelineEntry shows mapped coordinates when lat/lng are present and no location_name | ✅ passed | 10 ms |
| `TimelineEntry` | TimelineEntry prefers location_name over raw coordinates when provided | ✅ passed | 6 ms |
| `TimelineView` | TimelineView renders one entry per story | ✅ passed | 96 ms |
| `TimelineView` | TimelineView passes story prop down so each story links to its detail page | ✅ passed | 205 ms |
| `TimelineView` | TimelineView renders nothing visible (no entries) when stories is empty | ✅ passed | 2 ms |
| `EmptyState` | EmptyState renders with default props | ✅ passed | 74 ms |
| `EmptyState` | EmptyState displays a custom title | ✅ passed | 7 ms |
| `EmptyState` | EmptyState displays a custom message | ✅ passed | 12 ms |
| `EmptyState` | EmptyState does not render CTA button when actionLabel/onAction are not provided | ✅ passed | 8 ms |
| `EmptyState` | EmptyState renders CTA button when actionLabel and onAction are provided | ✅ passed | 176 ms |
| `EmptyState` | EmptyState calls onAction when CTA button is clicked | ✅ passed | 52 ms |
| `EmptyState` | EmptyState accepts a custom icon component | ✅ passed | 4 ms |
| `EmptyState` | EmptyState does not render CTA if only actionLabel is given without onAction | ✅ passed | 3 ms |
| `ErrorState` | ErrorState renders with default props | ✅ passed | 224 ms |
| `ErrorState` | ErrorState displays a custom title | ✅ passed | 9 ms |
| `ErrorState` | ErrorState displays a custom message | ✅ passed | 7 ms |
| `ErrorState` | ErrorState does not render retry button when onRetry is not provided | ✅ passed | 8 ms |
| `ErrorState` | ErrorState renders retry button when onRetry is provided | ✅ passed | 35 ms |
| `ErrorState` | ErrorState calls onRetry when retry button is clicked | ✅ passed | 63 ms |
| `ErrorState` | ErrorState displays a custom retry label | ✅ passed | 26 ms |
| `ErrorState` | ErrorState has role=alert for accessibility | ✅ passed | 22 ms |
| `LoadingSkeleton` | Skeleton renders without crashing | ✅ passed | 45 ms |
| `LoadingSkeleton` | Skeleton has animate-pulse class | ✅ passed | 3 ms |
| `LoadingSkeleton` | Skeleton merges custom className | ✅ passed | 4 ms |
| `LoadingSkeleton` | SkeletonCard renders multiple skeleton blocks | ✅ passed | 7 ms |
| `LoadingSkeleton` | SkeletonPage renders without crashing | ✅ passed | 9 ms |
| `LoadingSpinner` | LoadingSpinner renders with default props | ✅ passed | 202 ms |
| `LoadingSpinner` | LoadingSpinner displays a custom message | ✅ passed | 6 ms |
| `LoadingSpinner` | LoadingSpinner renders screen-reader text when no message is provided | ✅ passed | 3 ms |
| `LoadingSpinner` | LoadingSpinner applies fullPage class when fullPage prop is true | ✅ passed | 3 ms |
| `LoadingSpinner` | LoadingSpinner does not apply fullPage class by default | ✅ passed | 2 ms |
| `LoadingSpinner` | LoadingSpinner merges custom className | ✅ passed | 2 ms |
| `Toaster` | Toaster renders nothing when there are no toasts | ✅ passed | 41 ms |
| `Toaster` | Toaster shows a success toast | ✅ passed | 259 ms |
| `Toaster` | Toaster shows an error toast | ✅ passed | 66 ms |
| `Toaster` | Toaster shows an info toast | ✅ passed | 83 ms |
| `Toaster` | Toaster dismisses a toast when the dismiss button is clicked | ✅ passed | 117 ms |
| `Toaster` | Toaster auto-dismisses after the specified duration | ✅ passed | 13 ms |
| `Toaster` | useToast throws when used outside ToastProvider | ✅ passed | 8 ms |

</details>

