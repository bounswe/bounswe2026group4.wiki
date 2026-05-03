# Frontend Generated Unit Test Reports

_Auto-generated: 2026-05-03 15:46 UTC — [CI run](https://github.com/bounswe/bounswe2026group4/actions/runs/25283501292)_

**[📄 View full HTML report](https://htmlpreview.github.io/?https://raw.githubusercontent.com/wiki/bounswe/bounswe2026group4/Frontend-Generated-Unit-Test-Reports.html)**

---

**✅ All passed** &nbsp;·&nbsp; 601 passed &nbsp;·&nbsp; 0 failed &nbsp;·&nbsp; 0 skipped &nbsp;·&nbsp; 601 total &nbsp;·&nbsp; 52.89 s

<details>
<summary>Full test list</summary>

| Suite | Test | Status | Duration |
|-------|------|--------|----------|
| `ProtectedRoute` | ProtectedRoute renders children when authenticated | ✅ passed | 33 ms |
| `ProtectedRoute` | ProtectedRoute redirects to /login when unauthenticated | ✅ passed | 6 ms |
| `ProtectedRoute` | ProtectedRoute redirects to /login with from state preserving the original path | ✅ passed | 6 ms |
| `AuthContext` | AuthContext starts unauthenticated with no user | ✅ passed | 42 ms |
| `AuthContext` | AuthContext restores user from localStorage on mount | ✅ passed | 4 ms |
| `AuthContext` | AuthContext login updates user and authentication state | ✅ passed | 211 ms |
| `AuthContext` | AuthContext logout clears auth state and tokens | ✅ passed | 77 ms |
| `AuthContext` | AuthContext login stores user in localStorage | ✅ passed | 42 ms |
| `AuthContext` | AuthContext logout removes user from localStorage | ✅ passed | 68 ms |
| `AuthContext` | AuthContext login failure keeps isAuthenticated false and user null | ✅ passed | 27 ms |
| `AuthContext` | AuthContext clears user when auth:logout event is dispatched | ✅ passed | 49 ms |
| `useAuth` | useAuth throws when used outside AuthProvider | ✅ passed | 15 ms |
| `useAuth` | useAuth returns context value when used inside provider | ✅ passed | 3 ms |
| `useFilterState` | useFilterState returns default values when URL has no params | ✅ passed | 24 ms |
| `useFilterState` | useFilterState parses URL params correctly | ✅ passed | 3 ms |
| `useFilterState` | useFilterState setFilters updates URL params | ✅ passed | 5 ms |
| `useFilterState` | useFilterState setFilters resets page to 1 when non-page params change | ✅ passed | 2 ms |
| `useFilterState` | useFilterState setFilters does NOT reset page when only page changes | ✅ passed | 2 ms |
| `useFilterState` | useFilterState removeFilter removes a single param and resets page | ✅ passed | 2 ms |
| `useFilterState` | useFilterState clearAll removes all params | ✅ passed | 2 ms |
| `useFilterState` | useFilterState setFilters removes param when value is empty string | ✅ passed | 4 ms |
| `useFilterState` | useFilterState hasActiveFilters is true when any filter param is set | ✅ passed | 1 ms |
| `FeedPage` | FeedPage shows loading skeletons while fetching | ✅ passed | 87 ms |
| `FeedPage` | FeedPage renders story cards after successful fetch | ✅ passed | 61 ms |
| `FeedPage` | FeedPage shows empty state when results are empty | ✅ passed | 25 ms |
| `FeedPage` | FeedPage shows 'no results' empty state when filters are active and results are empty | ✅ passed | 34 ms |
| `FeedPage` | FeedPage shows error state when API throws | ✅ passed | 206 ms |
| `FeedPage` | FeedPage retry button calls service again after error | ✅ passed | 158 ms |
| `FeedPage` | FeedPage shows pagination controls when stories are present | ✅ passed | 89 ms |
| `FeedPage` | FeedPage previous button is disabled on page 1 | ✅ passed | 103 ms |
| `FeedPage` | FeedPage next button is disabled when next is null | ✅ passed | 70 ms |
| `FeedPage` | FeedPage next button is enabled when next is not null | ✅ passed | 87 ms |
| `FeedPage` | FeedPage clicking next button fetches page 2 | ✅ passed | 107 ms |
| `FeedPage` | FeedPage clicking previous button fetches previous page | ✅ passed | 233 ms |
| `FeedPage` | FeedPage displays current page and total pages | ✅ passed | 27 ms |
| `FeedPage` | FeedPage shows both sort options with 'Most Recent' active by default | ✅ passed | 34 ms |
| `FeedPage` | FeedPage clicking 'Most Popular' fetches with sort_by=popular | ✅ passed | 94 ms |
| `FeedPage` | FeedPage shows 'Most Popular' as active when sort_by=popular is in URL | ✅ passed | 38 ms |
| `FeedPage` | FeedPage calls getStories with sort_by=popular from URL | ✅ passed | 21 ms |
| `FeedPage` | FeedPage clicking 'Most Recent' when on popular switches back and re-fetches | ✅ passed | 81 ms |
| `FeedPage` | FeedPage switching sort resets page to 1 | ✅ passed | 84 ms |
| `FeedPage` | FeedPage renders the page heading | ✅ passed | 23 ms |
| `FeedPage` | FeedPage each story card is a link to /stories/:id | ✅ passed | 48 ms |
| `FeedPage` | FeedPage renders the search bar | ✅ passed | 31 ms |
| `FeedPage` | FeedPage calls getStories with q param from URL | ✅ passed | 23 ms |
| `FeedPage` | FeedPage calls getStories with year filter params from URL | ✅ passed | 17 ms |
| `FeedPage` | FeedPage shows result count when filters are active and stories exist | ✅ passed | 40 ms |
| `LoginPage` | LoginPage renders login form correctly | ✅ passed | 301 ms |
| `LoginPage` | LoginPage shows validation error for empty email | ✅ passed | 103 ms |
| `LoginPage` | LoginPage shows validation error for empty password | ✅ passed | 192 ms |
| `LoginPage` | LoginPage does not submit when email format is invalid | ✅ passed | 244 ms |
| `LoginPage` | LoginPage submits form with valid credentials via auth context | ✅ passed | 224 ms |
| `LoginPage` | LoginPage shows loading state during submission | ✅ passed | 257 ms |
| `LoginPage` | LoginPage shows API error message on login failure | ✅ passed | 189 ms |
| `LoginPage` | LoginPage toggles password visibility | ✅ passed | 44 ms |
| `LoginPage` | LoginPage navigates to home on successful login | ✅ passed | 199 ms |
| `LoginPage` | LoginPage displays API error with role='alert' for accessibility | ✅ passed | 237 ms |
| `LoginPage` | LoginPage navigates to redirect path from location state after login | ✅ passed | 229 ms |
| `LoginPage` | LoginPage has link to registration page | ✅ passed | 27 ms |
| `LoginPage` | LoginPage shows contextual message when redirected from submit-story | ✅ passed | 8 ms |
| `LoginPage` | LoginPage navigates to /submit-story after login when redirected from submit-story | ✅ passed | 221 ms |
| `LoginPage` | LoginPage shows success toast on successful login | ✅ passed | 219 ms |
| `LoginPage` | LoginPage shows error.response.data.detail when message is absent | ✅ passed | 232 ms |
| `LoginPage` | LoginPage shows hardcoded fallback when no response data is available | ✅ passed | 250 ms |
| `LoginPage` | LoginPage redirects away from login page when already authenticated | ✅ passed | 2 ms |
| `MapPage` | MapPage renders the map container | ✅ passed | 64 ms |
| `MapPage` | MapPage shows loading state while fetching | ✅ passed | 11 ms |
| `MapPage` | MapPage renders markers after successful fetch | ✅ passed | 30 ms |
| `MapPage` | MapPage shows error alert when API fails | ✅ passed | 131 ms |
| `MapPage` | MapPage retry button refetches after error | ✅ passed | 143 ms |
| `MapPage` | MapPage shows no markers when API returns an empty FeatureCollection | ✅ passed | 8 ms |
| `MapPage` | MapPage search status indicator shows story count when filters are active and results exist | ✅ passed | 26 ms |
| `MapPage` | MapPage search status indicator shows singular 'story' when exactly one result exists | ✅ passed | 20 ms |
| `MapPage` | MapPage search status indicator shows empty message when filters are active but no results exist | ✅ passed | 27 ms |
| `MapPage` | MapPage search status indicator shows cap notice when totalCount exceeds 100 with q filter | ✅ passed | 43 ms |
| `MapPage` | MapPage search status indicator does not show indicator while loading | ✅ passed | 16 ms |
| `MapPage` | MapPage search status indicator does not show indicator when no filters are active | ✅ passed | 17 ms |
| `NotFoundPage` | NotFoundPage renders the 404 heading | ✅ passed | 246 ms |
| `NotFoundPage` | NotFoundPage renders a friendly message | ✅ passed | 44 ms |
| `NotFoundPage` | NotFoundPage renders a description paragraph | ✅ passed | 12 ms |
| `NotFoundPage` | NotFoundPage renders a link back to home | ✅ passed | 39 ms |
| `NotFoundPage` | NotFoundPage navigates to home when the link is clicked | ✅ passed | 56 ms |
| `ProfileCompletionPage` | ProfileCompletionPage renders all form fields | ✅ passed | 333 ms |
| `ProfileCompletionPage` | ProfileCompletionPage renders all privacy toggles | ✅ passed | 63 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows the page title and description | ✅ passed | 26 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows errors when required fields are empty on submit | ✅ passed | 108 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows error when name is empty | ✅ passed | 240 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows error when surname is empty | ✅ passed | 206 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows error when location exceeds 255 characters | ✅ passed | 2.20 s |
| `ProfileCompletionPage` | ProfileCompletionPage accepts a valid birth date | ✅ passed | 202 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows error when a non-image file is uploaded | ✅ passed | 21 ms |
| `ProfileCompletionPage` | ProfileCompletionPage accepts a valid image file upload | ✅ passed | 43 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows photo preview after valid image upload | ✅ passed | 31 ms |
| `ProfileCompletionPage` | ProfileCompletionPage remove photo button is not shown before a photo is selected | ✅ passed | 34 ms |
| `ProfileCompletionPage` | ProfileCompletionPage remove photo button appears after a photo is selected | ✅ passed | 76 ms |
| `ProfileCompletionPage` | ProfileCompletionPage clicking remove photo clears the preview, filename, and remove button | ✅ passed | 89 ms |
| `ProfileCompletionPage` | ProfileCompletionPage submits without a photo after removing the selected file | ✅ passed | 269 ms |
| `ProfileCompletionPage` | ProfileCompletionPage calls updateCurrentUser with required fields only | ✅ passed | 185 ms |
| `ProfileCompletionPage` | ProfileCompletionPage navigates to home after successful submission with no 'from' state | ✅ passed | 239 ms |
| `ProfileCompletionPage` | ProfileCompletionPage navigates to original destination after successful submission when 'from' state exists | ✅ passed | 177 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows success toast on profile completion | ✅ passed | 188 ms |
| `ProfileCompletionPage` | ProfileCompletionPage includes optional fields when provided | ✅ passed | 434 ms |
| `ProfileCompletionPage` | ProfileCompletionPage includes profile photo in payload when a valid image is uploaded | ✅ passed | 199 ms |
| `ProfileCompletionPage` | ProfileCompletionPage sends is_name_public in profile payload | ✅ passed | 213 ms |
| `ProfileCompletionPage` | ProfileCompletionPage sends is_username_public in userFields payload | ✅ passed | 210 ms |
| `ProfileCompletionPage` | ProfileCompletionPage sends is_location_public in profile payload when toggled off | ✅ passed | 240 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows generic API error on failure | ✅ passed | 156 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows backend field errors for profile fields | ✅ passed | 183 ms |
| `ProfileCompletionPage` | ProfileCompletionPage shows loading state and disables button during submission | ✅ passed | 185 ms |
| `ProfileCompletionPage` | ProfileCompletionPage clears name error when user starts typing | ✅ passed | 90 ms |
| `ProfileCompletionPage` | ProfileCompletionPage clears surname error when user starts typing | ✅ passed | 92 ms |
| `ProfileCompletionPage` | ProfileCompletionPage skip link points to home when no 'from' state | ✅ passed | 19 ms |
| `ProfileCompletionPage` | ProfileCompletionPage skip link points to original destination when 'from' state exists | ✅ passed | 16 ms |
| `ProfilePage` | ProfilePage shows loading skeleton while fetching | ✅ passed | 72 ms |
| `ProfilePage` | ProfilePage displays user info after successful fetch | ✅ passed | 96 ms |
| `ProfilePage` | ProfilePage shows story listing coming soon message | ✅ passed | 26 ms |
| `ProfilePage` | ProfilePage shows error state on API failure | ✅ passed | 160 ms |
| `ProfilePage` | ProfilePage retry button re-fetches data after error | ✅ passed | 103 ms |
| `ProfilePage` | ProfilePage displays story count matching published_story_count | ✅ passed | 25 ms |
| `ProfilePage` | ProfilePage displays singular 'story' when published_story_count is 1 | ✅ passed | 32 ms |
| `ProfilePage` | ProfilePage hides bio when not present | ✅ passed | 24 ms |
| `ProfilePage` | ProfilePage hides total_points when zero | ✅ passed | 28 ms |
| `ProfilePage` | ProfilePage follow integration does NOT render the follow button on the user's own profile | ✅ passed | 27 ms |
| `ProfilePage` | ProfilePage follow integration renders the follow button on someone else's profile with initial state | ✅ passed | 18 ms |
| `ProfilePage` | ProfilePage follow integration displays follower and following counts from the profile payload | ✅ passed | 80 ms |
| `ProfilePage` | ProfilePage follow integration uses singular 'follower' when count is 1 | ✅ passed | 68 ms |
| `ProfilePage` | ProfilePage follow integration opens the followers sheet when the followers count is clicked | ✅ passed | 69 ms |
| `ProfilePage` | ProfilePage follow integration opens the following sheet when the following count is clicked | ✅ passed | 69 ms |
| `ProfilePage` | ProfilePage follow integration optimistically updates the follower count when follow toggles | ✅ passed | 79 ms |
| `ProfilePage` | ProfilePage follow integration defaults follower/following counts to zero when missing from payload | ✅ passed | 50 ms |
| `ProfilePage` | ProfilePage edit profile shows Edit Profile button on own profile | ✅ passed | 46 ms |
| `ProfilePage` | ProfilePage edit profile does NOT show Edit Profile button on another user's profile | ✅ passed | 38 ms |
| `ProfilePage` | ProfilePage edit profile renders EditProfileForm when Edit Profile is clicked | ✅ passed | 95 ms |
| `ProfilePage` | ProfilePage edit profile hides EditProfileForm, re-fetches public and own profile when onSave is called | ✅ passed | 104 ms |
| `ProfilePage` | ProfilePage edit profile hides EditProfileForm without re-fetching when onCancel is called | ✅ passed | 102 ms |
| `ProfilePage` | ProfilePage public profile fields renders profile photo when profile_photo is present | ✅ passed | 12 ms |
| `ProfilePage` | ProfilePage public profile fields renders first and last name when present | ✅ passed | 31 ms |
| `ProfilePage` | ProfilePage public profile fields renders full birth date when birth_date is present | ✅ passed | 22 ms |
| `ProfilePage` | ProfilePage public profile fields falls back to birth_year when only birth_year is present | ✅ passed | 19 ms |
| `ProfilePage` | ProfilePage public profile fields does not render birth info when both absent | ✅ passed | 16 ms |
| `ProfilePage` | ProfilePage own profile — birthday fallback when ownProfileData.birth_date is null falls back to profile.birth_year when own profile has no birth_date set but public | ✅ passed | 20 ms |
| `ProfilePage` | ProfilePage own profile — private field visibility shows private location on own profile | ✅ passed | 30 ms |
| `ProfilePage` | ProfilePage own profile — private field visibility shows Private badge next to private location | ✅ passed | 39 ms |
| `ProfilePage` | ProfilePage own profile — private field visibility shows private bio on own profile | ✅ passed | 31 ms |
| `ProfilePage` | ProfilePage own profile — private field visibility shows private birth date on own profile | ✅ passed | 30 ms |
| `ProfilePage` | ProfilePage own profile — private field visibility shows private name on own profile with Private badge | ✅ passed | 46 ms |
| `ProfilePage` | ProfilePage own profile — private field visibility does NOT show private fields on another user's profile | ✅ passed | 27 ms |
| `RegisterPage` | RegisterPage renders registration form with all required fields | ✅ passed | 332 ms |
| `RegisterPage` | RegisterPage shows error when username is empty | ✅ passed | 622 ms |
| `RegisterPage` | RegisterPage shows error when email is empty | ✅ passed | 364 ms |
| `RegisterPage` | RegisterPage shows error for invalid email format | ✅ passed | 532 ms |
| `RegisterPage` | RegisterPage shows error when password is empty | ✅ passed | 397 ms |
| `RegisterPage` | RegisterPage shows error when password is too short | ✅ passed | 368 ms |
| `RegisterPage` | RegisterPage shows error when password lacks uppercase letter | ✅ passed | 538 ms |
| `RegisterPage` | RegisterPage shows error when password lacks lowercase letter | ✅ passed | 559 ms |
| `RegisterPage` | RegisterPage shows error when password lacks a number | ✅ passed | 483 ms |
| `RegisterPage` | RegisterPage shows error when confirm password is empty | ✅ passed | 362 ms |
| `RegisterPage` | RegisterPage shows error when passwords do not match | ✅ passed | 505 ms |
| `RegisterPage` | RegisterPage calls register with correct arguments on valid submission | ✅ passed | 597 ms |
| `RegisterPage` | RegisterPage calls login with email and password after successful registration | ✅ passed | 530 ms |
| `RegisterPage` | RegisterPage navigates to /complete-profile after successful registration and auto-login | ✅ passed | 513 ms |
| `RegisterPage` | RegisterPage passes the original destination in state when navigating to /complete-profile | ✅ passed | 506 ms |
| `RegisterPage` | RegisterPage preserves URL search params in state when navigating to /complete-profile | ✅ passed | 437 ms |
| `RegisterPage` | RegisterPage shows welcome toast on successful registration and auto-login | ✅ passed | 451 ms |
| `RegisterPage` | RegisterPage navigates to /login with from state when auto-login fails | ✅ passed | 397 ms |
| `RegisterPage` | RegisterPage shows a sign-in guidance toast when auto-login fails | ✅ passed | 386 ms |
| `RegisterPage` | RegisterPage shows loading state and disables button during submission | ✅ passed | 384 ms |
| `RegisterPage` | RegisterPage shows generic API error on failure | ✅ passed | 476 ms |
| `RegisterPage` | RegisterPage shows API error with role='alert' for accessibility | ✅ passed | 388 ms |
| `RegisterPage` | RegisterPage displays backend field error for duplicate email | ✅ passed | 400 ms |
| `RegisterPage` | RegisterPage displays backend field error for duplicate username | ✅ passed | 484 ms |
| `RegisterPage` | RegisterPage clears field error when user starts typing in that field | ✅ passed | 103 ms |
| `RegisterPage` | RegisterPage toggles password visibility | ✅ passed | 48 ms |
| `RegisterPage` | RegisterPage toggles confirm password visibility | ✅ passed | 60 ms |
| `RegisterPage` | RegisterPage has a link to the login page | ✅ passed | 25 ms |
| `StoryDetailPage` | StoryDetailPage shows loading skeleton while fetching | ✅ passed | 91 ms |
| `StoryDetailPage` | StoryDetailPage renders story title after successful fetch | ✅ passed | 266 ms |
| `StoryDetailPage` | StoryDetailPage renders location name | ✅ passed | 24 ms |
| `StoryDetailPage` | StoryDetailPage renders formatted time period | ✅ passed | 34 ms |
| `StoryDetailPage` | StoryDetailPage renders submitted date with 'Date added' label | ✅ passed | 29 ms |
| `StoryDetailPage` | StoryDetailPage renders each narrative paragraph separately | ✅ passed | 26 ms |
| `StoryDetailPage` | StoryDetailPage shows not-found state on 404 response | ✅ passed | 17 ms |
| `StoryDetailPage` | StoryDetailPage shows error state on non-404 API failure | ✅ passed | 48 ms |
| `StoryDetailPage` | StoryDetailPage shows API error detail message when provided | ✅ passed | 29 ms |
| `StoryDetailPage` | StoryDetailPage retry button re-fetches the story after error | ✅ passed | 129 ms |
| `StoryDetailPage` | StoryDetailPage stories link is present in loaded state | ✅ passed | 71 ms |
| `StoryDetailPage` | StoryDetailPage stories link is present in not-found state | ✅ passed | 35 ms |
| `StoryDetailPage` | StoryDetailPage stories link is present in error state | ✅ passed | 37 ms |
| `StoryDetailPage` | StoryDetailPage renders contributor name as a link to their profile | ✅ passed | 43 ms |
| `StoryDetailPage` | StoryDetailPage omits contributor name when absent | ✅ passed | 33 ms |
| `StoryDetailPage` | StoryDetailPage renders images from media_items when present | ✅ passed | 56 ms |
| `StoryDetailPage` | StoryDetailPage does not render image section when media_items are absent | ✅ passed | 45 ms |
| `StoryDetailPage` | StoryDetailPage renders image, video, and audio sections when all media types present | ✅ passed | 73 ms |
| `StoryDetailPage` | StoryDetailPage renders video player for stories with video attachments | ✅ passed | 28 ms |
| `StoryDetailPage` | StoryDetailPage renders audio player for stories with audio attachments | ✅ passed | 27 ms |
| `StoryDetailPage` | StoryDetailPage renders multiple video items | ✅ passed | 22 ms |
| `StoryDetailPage` | StoryDetailPage renders multiple audio items | ✅ passed | 24 ms |
| `StoryDetailPage` | StoryDetailPage renders media sections in order: images then videos then audio | ✅ passed | 44 ms |
| `StoryDetailPage` | StoryDetailPage does not render video section when no video media items | ✅ passed | 30 ms |
| `StoryDetailPage` | StoryDetailPage does not render audio section when no audio media items | ✅ passed | 43 ms |
| `StoryDetailPage` | StoryDetailPage shows fallback when video fails to load | ✅ passed | 44 ms |
| `StoryDetailPage` | StoryDetailPage shows fallback when audio fails to load | ✅ passed | 46 ms |
| `StoryDetailPage` | StoryDetailPage shows fallback when image fails to load | ✅ passed | 53 ms |
| `StoryDetailPage` | StoryDetailPage renders map when coordinates are present | ✅ passed | 16 ms |
| `StoryDetailPage` | StoryDetailPage does not render map when coordinates are absent | ✅ passed | 27 ms |
| `StoryDetailPage` | StoryDetailPage omits location when location_name is absent | ✅ passed | 30 ms |
| `StoryDetailPage` | StoryDetailPage omits date when submitted_at is absent | ✅ passed | 31 ms |
| `StoryDetailPage` | StoryDetailPage calls getStoryById with the correct id from the URL | ✅ passed | 15 ms |
| `StoryDetailPage` | StoryDetailPage renders decade time period correctly | ✅ passed | 16 ms |
| `StoryDetailPage` | StoryDetailPage renders LikeButton with story like data | ✅ passed | 11 ms |
| `StoryDetailPage` | StoryDetailPage renders comment count from CommentSection next to like button | ✅ passed | 13 ms |
| `StoryDetailPage` | StoryDetailPage renders CommentSection with story id | ✅ passed | 10 ms |
| `StoryDetailPage` | StoryDetailPage renders year range time period correctly | ✅ passed | 14 ms |
| `StoryDetailPage` | StoryDetailPage back button navigates to map when navigated from map view | ✅ passed | 52 ms |
| `StoryDetailPage` | StoryDetailPage back button navigates to feed when no from state | ✅ passed | 56 ms |
| `StoryDetailPage` | StoryDetailPage delete story does not show delete button when user is not authenticated | ✅ passed | 29 ms |
| `StoryDetailPage` | StoryDetailPage delete story does not show delete button when user is not the owner or admin | ✅ passed | 33 ms |
| `StoryDetailPage` | StoryDetailPage delete story shows delete button when user is the story owner | ✅ passed | 45 ms |
| `StoryDetailPage` | StoryDetailPage delete story shows delete button when user is admin | ✅ passed | 41 ms |
| `StoryDetailPage` | StoryDetailPage delete story does not delete when confirmation is cancelled | ✅ passed | 154 ms |
| `StoryDetailPage` | StoryDetailPage delete story deletes story and navigates to feed on success | ✅ passed | 132 ms |
| `StoryDetailPage` | StoryDetailPage delete story shows error toast on delete failure | ✅ passed | 128 ms |
| `SubmitStoryPage` | SubmitStoryPage renders all form fields | ✅ passed | 351 ms |
| `SubmitStoryPage` | SubmitStoryPage shows validation errors when submitting empty form | ✅ passed | 143 ms |
| `SubmitStoryPage` | SubmitStoryPage shows year input for exact_year time type | ✅ passed | 25 ms |
| `SubmitStoryPage` | SubmitStoryPage shows year range inputs when year_range is selected | ✅ passed | 96 ms |
| `SubmitStoryPage` | SubmitStoryPage validates year range - start must be before end | ✅ passed | 799 ms |
| `SubmitStoryPage` | SubmitStoryPage validates year range - both years required | ✅ passed | 127 ms |
| `SubmitStoryPage` | SubmitStoryPage rejects image files that are not JPG/PNG | ✅ passed | 25 ms |
| `SubmitStoryPage` | SubmitStoryPage rejects images larger than 2MB | ✅ passed | 26 ms |
| `SubmitStoryPage` | SubmitStoryPage shows image preview for valid image | ✅ passed | 49 ms |
| `SubmitStoryPage` | SubmitStoryPage shows previews for multiple valid images | ✅ passed | 55 ms |
| `SubmitStoryPage` | SubmitStoryPage caps image selection at 3 | ✅ passed | 51 ms |
| `SubmitStoryPage` | SubmitStoryPage shows error when trying to add more than 3 images | ✅ passed | 58 ms |
| `SubmitStoryPage` | SubmitStoryPage removes an image when the remove button is clicked | ✅ passed | 112 ms |
| `SubmitStoryPage` | SubmitStoryPage submits form successfully and navigates | ✅ passed | 386 ms |
| `SubmitStoryPage` | SubmitStoryPage shows API error message on submission failure | ✅ passed | 455 ms |
| `SubmitStoryPage` | SubmitStoryPage renders the Add tag button | ✅ passed | 30 ms |
| `SubmitStoryPage` | SubmitStoryPage uploads image after story creation when image is selected | ✅ passed | 459 ms |
| `SubmitStoryPage` | SubmitStoryPage navigates and shows error toast when image upload fails after story creation | ✅ passed | 487 ms |
| `SubmitStoryPage` | SubmitStoryPage does not call uploadStoryImage when no image is selected | ✅ passed | 391 ms |
| `SubmitStoryPage` | SubmitStoryPage renders video and audio file inputs | ✅ passed | 12 ms |
| `SubmitStoryPage` | SubmitStoryPage rejects video files that are not MP4 or WebM | ✅ passed | 29 ms |
| `SubmitStoryPage` | SubmitStoryPage rejects videos larger than 50MB | ✅ passed | 34 ms |
| `SubmitStoryPage` | SubmitStoryPage rejects audio files that are not MP3, WAV, or OGG | ✅ passed | 29 ms |
| `SubmitStoryPage` | SubmitStoryPage rejects audio files larger than 10MB | ✅ passed | 30 ms |
| `SubmitStoryPage` | SubmitStoryPage uploads video after story creation when video is selected | ✅ passed | 423 ms |
| `SubmitStoryPage` | SubmitStoryPage uploads audio after story creation when audio is selected | ✅ passed | 445 ms |
| `SubmitStoryPage` | SubmitStoryPage shows error toast when video upload fails after story creation | ✅ passed | 427 ms |
| `SubmitStoryPage` | SubmitStoryPage shows error toast when audio upload fails after story creation | ✅ passed | 471 ms |
| `SubmitStoryPage` | SubmitStoryPage shows generic error toast when multiple media uploads fail | ✅ passed | 427 ms |
| `SubmitStoryPage` | SubmitStoryPage does not call uploadStoryMedia when no video or audio is selected | ✅ passed | 388 ms |
| `SubmitStoryPage` | SubmitStoryPage shows selected video filename after a valid video is added | ✅ passed | 37 ms |
| `SubmitStoryPage` | SubmitStoryPage shows selected audio filename after a valid audio is added | ✅ passed | 45 ms |
| `SubmitStoryPage` | SubmitStoryPage allows adding multiple videos up to the limit | ✅ passed | 48 ms |
| `SubmitStoryPage` | SubmitStoryPage allows adding multiple audios up to the limit | ✅ passed | 61 ms |
| `SubmitStoryPage` | SubmitStoryPage caps video selection at 3 and disables input | ✅ passed | 38 ms |
| `SubmitStoryPage` | SubmitStoryPage shows error when trying to add more than 3 videos | ✅ passed | 46 ms |
| `SubmitStoryPage` | SubmitStoryPage caps audio selection at 3 and disables input | ✅ passed | 35 ms |
| `SubmitStoryPage` | SubmitStoryPage shows error when trying to add more than 3 audio files | ✅ passed | 35 ms |
| `SubmitStoryPage` | SubmitStoryPage removes a video when the remove button is clicked | ✅ passed | 112 ms |
| `SubmitStoryPage` | SubmitStoryPage removes an audio when the remove button is clicked | ✅ passed | 91 ms |
| `SubmitStoryPage` | SubmitStoryPage uploads all selected videos after story creation | ✅ passed | 392 ms |
| `SubmitStoryPage` | SubmitStoryPage uploads all selected audio files after story creation | ✅ passed | 459 ms |
| `TagPage` | TagPage renders the tag heading from slug | ✅ passed | 244 ms |
| `TagPage` | TagPage shows story cards when stories exist | ✅ passed | 59 ms |
| `TagPage` | TagPage shows empty state when no stories match the tag | ✅ passed | 21 ms |
| `TagPage` | TagPage shows story count | ✅ passed | 21 ms |
| `TagPage` | TagPage shows error state on fetch failure | ✅ passed | 19 ms |
| `TagPage` | TagPage disables previous button on first page | ✅ passed | 53 ms |
| `TagPage` | TagPage enables next button when more pages exist | ✅ passed | 54 ms |
| `TagPage` | TagPage fetches next page when Next is clicked | ✅ passed | 91 ms |
| `TagPage` | TagPage calls getTagStories with the correct slug | ✅ passed | 12 ms |
| `api` | api service attaches Authorization header when access token exists | ✅ passed | 12 ms |
| `api` | api service does not attach Authorization header when no token exists | ✅ passed | 1 ms |
| `api` | api service clears tokens and navigates to /login on 401 when no refresh token | ✅ passed | 11 ms |
| `api` | api service does not crash when navigationRef.navigate is null on 401 | ✅ passed | 2 ms |
| `api` | api service refreshes token and retries original request on 401 | ✅ passed | 2 ms |
| `api` | api service clears tokens and redirects when refresh fails | ✅ passed | 2 ms |
| `api` | api service does not attempt refresh for auth endpoints | ✅ passed | 2 ms |
| `api` | api service does not retry infinitely if retried request also returns 401 | ✅ passed | 1 ms |
| `api` | api service only makes one refresh request for concurrent 401s | ✅ passed | 3 ms |
| `authService` | authService login calls API and stores tokens via tokenStore | ✅ passed | 10 ms |
| `authService` | authService login does not store tokens on failure | ✅ passed | 4 ms |
| `authService` | authService register calls register endpoint and returns data | ✅ passed | 1 ms |
| `authService` | authService logout calls API with refresh token and clears tokenStore | ✅ passed | 3 ms |
| `authService` | authService logout always resolves even if API call fails | ✅ passed | 1 ms |
| `authService` | authService logout clears tokenStore even when API fails | ✅ passed | 0 ms |
| `followService` | followService followUser POSTs to /users/<id>/follow/ and returns response data | ✅ passed | 4 ms |
| `followService` | followService followUser propagates API errors | ✅ passed | 2 ms |
| `followService` | followService unfollowUser DELETEs /users/<id>/follow/ | ✅ passed | 0 ms |
| `followService` | followService unfollowUser propagates API errors | ✅ passed | 0 ms |
| `followService` | followService getFollowers GETs /users/<id>/followers/ with default pagination | ✅ passed | 1 ms |
| `followService` | followService getFollowers passes custom page and pageSize | ✅ passed | 1 ms |
| `followService` | followService getFollowers propagates API errors | ✅ passed | 0 ms |
| `followService` | followService getFollowing GETs /users/<id>/following/ with default pagination | ✅ passed | 0 ms |
| `followService` | followService getFollowing passes custom page and pageSize | ✅ passed | 0 ms |
| `followService` | followService getFollowing propagates API errors | ✅ passed | 0 ms |
| `storyService` | storyService getStories returns paginated response from API | ✅ passed | 3 ms |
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
| `tokenStore` | tokenStore stores and retrieves access token | ✅ passed | 2 ms |
| `tokenStore` | tokenStore stores and retrieves refresh token | ✅ passed | 0 ms |
| `tokenStore` | tokenStore clear() resets both tokens to null | ✅ passed | 0 ms |
| `tokenStore` | tokenStore clear() dispatches auth:logout event on window | ✅ passed | 1 ms |
| `tokenStore` | tokenStore setAccessToken persists to localStorage | ✅ passed | 0 ms |
| `tokenStore` | tokenStore setRefreshToken persists to localStorage | ✅ passed | 0 ms |
| `tokenStore` | tokenStore clear() removes tokens and user from localStorage | ✅ passed | 0 ms |
| `tokenStore` | tokenStore reads tokens from localStorage on module load | ✅ passed | 0 ms |
| `userService` | userService getPublicProfile calls GET /users/<id>/ and returns data | ✅ passed | 8 ms |
| `userService` | userService getPublicProfile propagates API errors | ✅ passed | 2 ms |
| `userService` | userService getProfile (alias) is the same function as getPublicProfile | ✅ passed | 0 ms |
| `userService` | userService getOwnProfile calls GET /users/me/ and returns the unwrapped user object | ✅ passed | 0 ms |
| `userService` | userService updateProfile sends PATCH /users/me/ with only user fields when no profile fields given | ✅ passed | 0 ms |
| `userService` | userService updateProfile nests profile fields under 'profile' key | ✅ passed | 1 ms |
| `userService` | userService updateProfile omits 'profile' key when profileFields is empty | ✅ passed | 0 ms |
| `userService` | userService updateProfile returns response data | ✅ passed | 0 ms |
| `userService` | userService updateProfile propagates API errors | ✅ passed | 1 ms |
| `userService` | userService uploadProfilePhoto sends POST /users/me/photo/ as multipart with correct field name | ✅ passed | 2 ms |
| `userService` | userService uploadProfilePhoto propagates API errors | ✅ passed | 0 ms |
| `userService` | userService removeProfilePhoto sends DELETE /users/me/photo/ | ✅ passed | 0 ms |
| `userService` | userService removeProfilePhoto propagates API errors | ✅ passed | 0 ms |
| `AppLayout` | AppLayout renders navbar with public links | ✅ passed | 94 ms |
| `AppLayout` | AppLayout shows Login and Register buttons when unauthenticated | ✅ passed | 15 ms |
| `AppLayout` | AppLayout shows Submit Story link for unauthenticated users | ✅ passed | 14 ms |
| `AppLayout` | AppLayout shows username linking to profile, Logout, and Submit Story when authenticated | ✅ passed | 285 ms |
| `AppLayout` | AppLayout highlights active route | ✅ passed | 20 ms |
| `AppLayout` | AppLayout calls logout and navigates to / on logout click | ✅ passed | 84 ms |
| `AppLayout` | AppLayout renders page content via Outlet | ✅ passed | 9 ms |
| `AppLayout` | AppLayout Map link carries current search params when on the Feed page | ✅ passed | 63 ms |
| `AppLayout` | AppLayout Feed link carries current search params when on the Map page | ✅ passed | 53 ms |
| `AppLayout` | AppLayout Map and Feed links use bare paths when on a non-filter page | ✅ passed | 68 ms |
| `AppLayout` | AppLayout Map and Feed links use bare paths when there are no active filters | ✅ passed | 31 ms |
| `AppLayout` | AppLayout Map link is still highlighted when filters are active on /map | ✅ passed | 20 ms |
| `AppLayout` | AppLayout Feed link is still highlighted when filters are active on / | ✅ passed | 12 ms |
| `AppLayout` | AppLayout renders mobile hamburger button | ✅ passed | 11 ms |
| `AppLayout` | AppLayout mobile drawer Login button navigates to /login | ✅ passed | 229 ms |
| `AppLayout` | AppLayout mobile drawer Register button navigates to /register | ✅ passed | 162 ms |
| `CommentSection` | CommentSection loading and error states shows loading indicator while fetching | ✅ passed | 68 ms |
| `CommentSection` | CommentSection loading and error states shows error message when fetch fails | ✅ passed | 179 ms |
| `CommentSection` | CommentSection comment list rendering shows empty state when no comments | ✅ passed | 19 ms |
| `CommentSection` | CommentSection comment list rendering renders a list of comments with author and text | ✅ passed | 41 ms |
| `CommentSection` | CommentSection comment list rendering displays comments in reverse chronological order (most recent first) | ✅ passed | 47 ms |
| `CommentSection` | CommentSection comment list rendering shows the comment count in the heading | ✅ passed | 69 ms |
| `CommentSection` | CommentSection comment list rendering renders 'Anonymous' for comments without an author username | ✅ passed | 10 ms |
| `CommentSection` | CommentSection unauthenticated user shows a login prompt instead of the comment form | ✅ passed | 27 ms |
| `CommentSection` | CommentSection unauthenticated user login prompt links to /login | ✅ passed | 29 ms |
| `CommentSection` | CommentSection authenticated user shows the comment input form | ✅ passed | 62 ms |
| `CommentSection` | CommentSection authenticated user submits a new comment and shows it at the top | ✅ passed | 166 ms |
| `CommentSection` | CommentSection authenticated user disables submit button and shows loading state during submission | ✅ passed | 116 ms |
| `CommentSection` | CommentSection authenticated user clears the input after successful submission | ✅ passed | 109 ms |
| `CommentSection` | CommentSection authenticated user shows an error message when comment submission fails | ✅ passed | 98 ms |
| `CommentSection` | CommentSection authenticated user disables submit when text is empty | ✅ passed | 23 ms |
| `CommentSection` | CommentSection authenticated user shows delete button only on own comments | ✅ passed | 29 ms |
| `CommentSection` | CommentSection authenticated user clicking delete shows inline confirmation with Delete and Cancel buttons | ✅ passed | 98 ms |
| `CommentSection` | CommentSection authenticated user hides the trash icon while inline confirmation is open | ✅ passed | 76 ms |
| `CommentSection` | CommentSection authenticated user deletes own comment after inline confirmation | ✅ passed | 97 ms |
| `CommentSection` | CommentSection authenticated user cancelling inline confirmation keeps the comment and restores the trash icon | ✅ passed | 110 ms |
| `CommentSection` | CommentSection authenticated user shows an error message when delete fails | ✅ passed | 96 ms |
| `CommentSection` | CommentSection onUserCommentedChange callback calls onUserCommentedChange(false) when the current user has no comments | ✅ passed | 4 ms |
| `CommentSection` | CommentSection onUserCommentedChange callback calls onUserCommentedChange(true) when the current user has a comment | ✅ passed | 54 ms |
| `CommentSection` | CommentSection onUserCommentedChange callback calls onUserCommentedChange(false) when user is unauthenticated | ✅ passed | 5 ms |
| `CommentSection` | CommentSection onUserCommentedChange callback calls onUserCommentedChange(true) after the user posts a new comment | ✅ passed | 81 ms |
| `LikeButton` | LikeButton unauthenticated user displays the like count | ✅ passed | 67 ms |
| `LikeButton` | LikeButton unauthenticated user shows a login prompt instead of a toggle button | ✅ passed | 205 ms |
| `LikeButton` | LikeButton unauthenticated user login prompt links to /login | ✅ passed | 25 ms |
| `LikeButton` | LikeButton authenticated user renders a like button with the current count | ✅ passed | 75 ms |
| `LikeButton` | LikeButton authenticated user shows 'Unlike story' label when already liked | ✅ passed | 24 ms |
| `LikeButton` | LikeButton authenticated user optimistically increments count and calls likeStory on click | ✅ passed | 48 ms |
| `LikeButton` | LikeButton authenticated user optimistically decrements count and calls unlikeStory when unliking | ✅ passed | 42 ms |
| `LikeButton` | LikeButton authenticated user reverts like on API error | ✅ passed | 43 ms |
| `LikeButton` | LikeButton authenticated user reverts unlike on API error | ✅ passed | 40 ms |
| `FollowButton` | FollowButton unauthenticated visitor renders a login link instead of a toggle button | ✅ passed | 249 ms |
| `FollowButton` | FollowButton unauthenticated visitor does not call follow APIs | ✅ passed | 41 ms |
| `FollowButton` | FollowButton authenticated user, not yet following renders 'Follow' label | ✅ passed | 27 ms |
| `FollowButton` | FollowButton authenticated user, not yet following optimistically switches to 'Following' on click and calls followUser | ✅ passed | 53 ms |
| `FollowButton` | FollowButton authenticated user, not yet following invokes onChange with the new following state | ✅ passed | 31 ms |
| `FollowButton` | FollowButton authenticated user, not yet following reverts to 'Follow' and calls onChange(false) when followUser rejects | ✅ passed | 50 ms |
| `FollowButton` | FollowButton authenticated user, already following renders 'Following' label | ✅ passed | 22 ms |
| `FollowButton` | FollowButton authenticated user, already following optimistically switches to 'Follow' on click and calls unfollowUser | ✅ passed | 30 ms |
| `FollowButton` | FollowButton authenticated user, already following reverts to 'Following' when unfollowUser rejects | ✅ passed | 70 ms |
| `FollowListSheet` | FollowListSheet loads followers on open and renders them | ✅ passed | 418 ms |
| `FollowListSheet` | FollowListSheet appends the second page when 'Load more' is clicked | ✅ passed | 182 ms |
| `FollowListSheet` | FollowListSheet shows an ErrorState with retry when the initial load fails | ✅ passed | 77 ms |
| `FollowListSheet` | FollowListSheet shows an EmptyState when there are no followers | ✅ passed | 82 ms |
| `FollowListSheet` | FollowListSheet closes the sheet when a user link is clicked | ✅ passed | 113 ms |
| `FollowListSheet` | FollowListSheet uses the following endpoint in following mode and renders its empty copy | ✅ passed | 53 ms |
| `FollowListSheet` | FollowListSheet treats malformed payloads as an empty list | ✅ passed | 36 ms |
| `MapPicker` | MapPicker renders the map container | ✅ passed | 55 ms |
| `MapPicker` | MapPicker does not show marker when value is null | ✅ passed | 5 ms |
| `MapPicker` | MapPicker shows marker when value is provided | ✅ passed | 5 ms |
| `MapPicker` | MapPicker displays coordinates when value is provided | ✅ passed | 9 ms |
| `MapPicker` | MapPicker shows instruction text when no location selected | ✅ passed | 5 ms |
| `MapPicker` | MapPicker calls onChange when map is clicked | ✅ passed | 5 ms |
| `MapView` | MapView renders the map container | ✅ passed | 37 ms |
| `MapView` | MapView renders a marker for each feature in the FeatureCollection | ✅ passed | 15 ms |
| `MapView` | MapView passes the FeatureCollection as-is to the GeoJSON layer | ✅ passed | 5 ms |
| `MapView` | MapView does not render a GeoJSON layer when the FeatureCollection is empty | ✅ passed | 3 ms |
| `MapView` | MapView handles a missing featureCollection prop without crashing | ✅ passed | 2 ms |
| `MapView` | MapView shows loading overlay when loading is true | ✅ passed | 117 ms |
| `MapView` | MapView hides loading overlay when loading is false | ✅ passed | 3 ms |
| `MapView` | MapView exposes the feature title in the marker element | ✅ passed | 6 ms |
| `MapView` | onEachFeature binds a popup whose HTML contains title, location, time period, and a Read more link | ✅ passed | 1 ms |
| `MapView` | onEachFeature omits the location line when location_name is missing | ✅ passed | 0 ms |
| `MapView` | StoryLinkInterceptor intercepts clicks on /stories/ anchors inside the map and navigates via react-router | ✅ passed | 105 ms |
| `StoryPopup` | StoryPopup renders title, location, and time period | ✅ passed | 34 ms |
| `StoryPopup` | StoryPopup handles missing location_name | ✅ passed | 4 ms |
| `StoryPopup` | StoryPopup 'Read more' links to the correct story URL | ✅ passed | 5 ms |
| `EditProfileForm` | EditProfileForm field pre-population pre-populates username | ✅ passed | 100 ms |
| `EditProfileForm` | EditProfileForm field pre-population pre-populates first name and last name from own profile | ✅ passed | 24 ms |
| `EditProfileForm` | EditProfileForm field pre-population pre-populates location and bio | ✅ passed | 20 ms |
| `EditProfileForm` | EditProfileForm field pre-population pre-populates birth date | ✅ passed | 17 ms |
| `EditProfileForm` | EditProfileForm field pre-population reflects privacy flags from profile — birth date switch is off (Private) | ✅ passed | 222 ms |
| `EditProfileForm` | EditProfileForm field pre-population handles missing profile gracefully with empty defaults | ✅ passed | 24 ms |
| `EditProfileForm` | EditProfileForm visibility toggles location toggle is on (Public) when is_location_public is true | ✅ passed | 56 ms |
| `EditProfileForm` | EditProfileForm visibility toggles toggles location from Public to Private on click | ✅ passed | 120 ms |
| `EditProfileForm` | EditProfileForm visibility toggles toggles name visibility and sends updated value on save | ✅ passed | 142 ms |
| `EditProfileForm` | EditProfileForm photo upload shows error for unsupported file type | ✅ passed | 27 ms |
| `EditProfileForm` | EditProfileForm photo upload shows error when file exceeds 2 MB | ✅ passed | 23 ms |
| `EditProfileForm` | EditProfileForm photo upload shows preview image when a valid file is selected | ✅ passed | 17 ms |
| `EditProfileForm` | EditProfileForm photo upload clears preview when Remove photo is clicked | ✅ passed | 57 ms |
| `EditProfileForm` | EditProfileForm bio displays character counter | ✅ passed | 11 ms |
| `EditProfileForm` | EditProfileForm bio updates counter as user types | ✅ passed | 65 ms |
| `EditProfileForm` | EditProfileForm bio shows validation error on submit when bio exceeds 500 chars | ✅ passed | 94 ms |
| `EditProfileForm` | EditProfileForm birth date validation shows error when birth date is in the future | ✅ passed | 59 ms |
| `EditProfileForm` | EditProfileForm birth date validation shows error when birth date is before 1900 | ✅ passed | 79 ms |
| `EditProfileForm` | EditProfileForm cancel calls onCancel when Cancel button is clicked | ✅ passed | 56 ms |
| `EditProfileForm` | EditProfileForm username validation shows error and blocks save when username is empty | ✅ passed | 74 ms |
| `EditProfileForm` | EditProfileForm username validation clears username error when user starts typing | ✅ passed | 95 ms |
| `EditProfileForm` | EditProfileForm save flow sends all profile fields to updateProfile | ✅ passed | 54 ms |
| `EditProfileForm` | EditProfileForm save flow calls uploadProfilePhoto before updateProfile when new photo selected | ✅ passed | 65 ms |
| `EditProfileForm` | EditProfileForm save flow calls removeProfilePhoto before updateProfile when photo removed | ✅ passed | 115 ms |
| `EditProfileForm` | EditProfileForm save flow does not call uploadProfilePhoto or removeProfilePhoto when photo unchanged | ✅ passed | 57 ms |
| `EditProfileForm` | EditProfileForm save flow shows success toast and calls onSave after successful save | ✅ passed | 49 ms |
| `EditProfileForm` | EditProfileForm save flow shows error toast when updateProfile fails | ✅ passed | 43 ms |
| `EditProfileForm` | EditProfileForm save flow disables Cancel during save | ✅ passed | 72 ms |
| `ActiveFilters` | ActiveFilters renders nothing when no filters are active | ✅ passed | 23 ms |
| `ActiveFilters` | ActiveFilters shows a chip for the search query | ✅ passed | 48 ms |
| `ActiveFilters` | ActiveFilters shows a combined year range chip when both yearFrom and yearTo are set | ✅ passed | 8 ms |
| `ActiveFilters` | ActiveFilters shows 'From N' chip when only yearFrom is set | ✅ passed | 15 ms |
| `ActiveFilters` | ActiveFilters shows 'To N' chip when only yearTo is set | ✅ passed | 12 ms |
| `ActiveFilters` | ActiveFilters shows a location chip | ✅ passed | 6 ms |
| `ActiveFilters` | ActiveFilters shows multiple chips simultaneously | ✅ passed | 10 ms |
| `ActiveFilters` | ActiveFilters shows a Clear all button when any filter is active | ✅ passed | 210 ms |
| `ActiveFilters` | ActiveFilters calls onRemove('q') when search chip X is clicked | ✅ passed | 62 ms |
| `ActiveFilters` | ActiveFilters calls onRemove('year_range') when combined year chip X is clicked | ✅ passed | 45 ms |
| `ActiveFilters` | ActiveFilters calls onRemove('year_from') when From chip X is clicked | ✅ passed | 37 ms |
| `ActiveFilters` | ActiveFilters calls onRemove('location') when location chip X is clicked | ✅ passed | 51 ms |
| `ActiveFilters` | ActiveFilters calls onClearAll when Clear all button is clicked | ✅ passed | 25 ms |
| `FilterPanel` | FilterPanel renders a Filters toggle button | ✅ passed | 232 ms |
| `FilterPanel` | FilterPanel shows active filter count badge when activeCount > 0 | ✅ passed | 39 ms |
| `FilterPanel` | FilterPanel panel is initially hidden | ✅ passed | 6 ms |
| `FilterPanel` | FilterPanel opens the panel when toggle button is clicked | ✅ passed | 122 ms |
| `FilterPanel` | FilterPanel closes the panel after clicking Apply | ✅ passed | 131 ms |
| `FilterPanel` | FilterPanel calls onApply with entered values when Apply is clicked | ✅ passed | 388 ms |
| `FilterPanel` | FilterPanel shows validation error when yearFrom > yearTo | ✅ passed | 223 ms |
| `FilterPanel` | FilterPanel resets form and calls onApply with empty values when Reset filters is clicked | ✅ passed | 59 ms |
| `FilterPanel` | FilterPanel initialises form fields from props on mount | ✅ passed | 35 ms |
| `FilterPanel` | FilterPanel year fields are empty on first open (placeholder visible) | ✅ passed | 36 ms |
| `FilterPanel` | FilterPanel both inputs have min=1000 and max=2030 | ✅ passed | 32 ms |
| `FilterPanel` | FilterPanel ArrowUp on empty From year sets it to 1980 | ✅ passed | 70 ms |
| `FilterPanel` | FilterPanel ArrowUp on empty To year sets it to 2026 | ✅ passed | 63 ms |
| `FilterPanel` | FilterPanel shows validation error when year is below 1000 | ✅ passed | 131 ms |
| `FilterPanel` | FilterPanel clamps typed year above 2030 to 2030 on From year field | ✅ passed | 107 ms |
| `FilterPanel` | FilterPanel clamps typed year above 2030 to 2030 on To year field | ✅ passed | 70 ms |
| `FilterPanel` | FilterPanel does not clamp years within valid range | ✅ passed | 78 ms |
| `SearchBar` | SearchBar renders a search input | ✅ passed | 233 ms |
| `SearchBar` | SearchBar shows the defaultValue in the input | ✅ passed | 26 ms |
| `SearchBar` | SearchBar shows a clear button only when input has a value | ✅ passed | 100 ms |
| `SearchBar` | SearchBar calls onSearch with empty string when clear button is clicked | ✅ passed | 43 ms |
| `SearchBar` | SearchBar syncs input value when defaultValue prop changes | ✅ passed | 64 ms |
| `SearchBar` | SearchBar debounce behaviour (fake timers) does not call onSearch immediately after input changes | ✅ passed | 19 ms |
| `SearchBar` | SearchBar debounce behaviour (fake timers) calls onSearch after the 300 ms debounce window | ✅ passed | 13 ms |
| `SearchBar` | SearchBar debounce behaviour (fake timers) does not call onSearch on initial mount | ✅ passed | 4 ms |
| `SearchBar` | SearchBar debounce behaviour (fake timers) calls onSearch with the latest value after the user pauses typing | ✅ passed | 14 ms |
| `SearchFilter` | SearchFilter renders search bar and filters button | ✅ passed | 265 ms |
| `SearchFilter` | SearchFilter does not show active filters section when no filters are set | ✅ passed | 17 ms |
| `SearchFilter` | SearchFilter pre-populates search input from URL param q | ✅ passed | 42 ms |
| `SearchFilter` | SearchFilter pre-shows active filter chips from URL params | ✅ passed | 17 ms |
| `SearchFilter` | SearchFilter pre-shows search chip from URL param q | ✅ passed | 8 ms |
| `SearchFilter` | SearchFilter removing a chip removes it from the active filters | ✅ passed | 114 ms |
| `SearchFilter` | SearchFilter Clear all removes all active filters | ✅ passed | 63 ms |
| `SearchFilter` | SearchFilter shows year range chip after applying year filters via panel | ✅ passed | 279 ms |
| `SearchFilter` | SearchFilter shows location chip after applying location filter via panel | ✅ passed | 157 ms |
| `SearchFilter` | SearchFilter shows filter count badge on the Filters button when filters are active | ✅ passed | 40 ms |
| `SearchFilter` | SearchFilter removing the year range chip removes it and clears search input value updates | ✅ passed | 68 ms |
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
| `StoryCard` | StoryCard renders the location name | ✅ passed | 14 ms |
| `StoryCard` | StoryCard renders the formatted time period | ✅ passed | 13 ms |
| `StoryCard` | StoryCard renders preview_text with a trailing ellipsis | ✅ passed | 13 ms |
| `StoryCard` | StoryCard renders nothing for preview when preview_text is absent | ✅ passed | 9 ms |
| `StoryCard` | StoryCard renders the contributor name | ✅ passed | 16 ms |
| `StoryCard` | StoryCard does not render contributor name when absent | ✅ passed | 9 ms |
| `StoryCard` | StoryCard card link points to /stories/:id | ✅ passed | 186 ms |
| `StoryCard` | StoryCard renders year_range time period | ✅ passed | 17 ms |
| `StoryCard` | StoryCard renders approximate_year time period | ✅ passed | 10 ms |
| `StoryCard` | StoryCard renders decade time period | ✅ passed | 8 ms |
| `StoryCard` | StoryCard renders heart as not liked by default | ✅ passed | 8 ms |
| `StoryCard` | StoryCard renders heart as liked when user_has_liked is true | ✅ passed | 8 ms |
| `StoryDetailMap` | StoryDetailMap renders the map container | ✅ passed | 45 ms |
| `StoryDetailMap` | StoryDetailMap centers the map on the provided coordinates | ✅ passed | 5 ms |
| `StoryDetailMap` | StoryDetailMap renders a marker at the provided coordinates | ✅ passed | 3 ms |
| `StoryDetailMap` | StoryDetailMap uses zoom level 14 | ✅ passed | 4 ms |
| `StructuredData` | StructuredData renders a <script type='application/ld+json'> tag | ✅ passed | 44 ms |
| `StructuredData` | StructuredData returns null when neither story nor user is provided | ✅ passed | 2 ms |
| `StructuredData` | StructuredData escapes </script> sequences in user-supplied content | ✅ passed | 6 ms |
| `StructuredData` | StructuredData story mapping includes author.name when contributor_name is present | ✅ passed | 9 ms |
| `StructuredData` | StructuredData story mapping omits author entirely when contributor_name is null (anonymous story) | ✅ passed | 4 ms |
| `StructuredData` | StructuredData story mapping does not emit image/audio/video keys when there are no media items | ✅ passed | 5 ms |
| `StructuredData` | StructuredData story mapping does not emit keywords when tags are absent or empty | ✅ passed | 11 ms |
| `StructuredData` | StructuredData story mapping emits keywords when tags are provided | ✅ passed | 4 ms |
| `StructuredData` | StructuredData story mapping splits mixed media items into image/audio/video arrays | ✅ passed | 11 ms |
| `StructuredData` | StructuredData story mapping temporal coverage derivation exact_year yields the year as a string | ✅ passed | 7 ms |
| `StructuredData` | StructuredData story mapping temporal coverage derivation approximate_year yields the year as a string | ✅ passed | 3 ms |
| `StructuredData` | StructuredData story mapping temporal coverage derivation decade yields start/end of the decade | ✅ passed | 3 ms |
| `StructuredData` | StructuredData story mapping temporal coverage derivation year_range yields start/end | ✅ passed | 2 ms |
| `StructuredData` | StructuredData story mapping temporal coverage derivation prefers temporal_coverage_iso8601 from the API over derivation | ✅ passed | 2 ms |
| `StructuredData` | StructuredData user mapping emits Person with name and the canonical @id | ✅ passed | 2 ms |
| `StructuredData` | StructuredData user mapping omits name when username is null (privacy) | ✅ passed | 2 ms |
| `TagChip` | TagChip renders the tag name | ✅ passed | 80 ms |
| `TagChip` | TagChip renders as a link to /tags/:slug when no onRemove | ✅ passed | 135 ms |
| `TagChip` | TagChip renders a remove button when onRemove is provided | ✅ passed | 48 ms |
| `TagChip` | TagChip calls onRemove with the tag when X is clicked | ✅ passed | 60 ms |
| `TagInput` | toSlug lowercases text | ✅ passed | 2 ms |
| `TagInput` | toSlug replaces spaces with hyphens | ✅ passed | 0 ms |
| `TagInput` | toSlug removes non-alphanumeric characters | ✅ passed | 0 ms |
| `TagInput` | toSlug collapses multiple hyphens | ✅ passed | 0 ms |
| `TagInput` | toSlug strips leading/trailing hyphens | ✅ passed | 0 ms |
| `TagInput` | getTagColorClass returns a non-empty class string | ✅ passed | 0 ms |
| `TagInput` | getTagColorClass returns the same color for the same tag name | ✅ passed | 0 ms |
| `TagInput` | TagInput renders the Add tag button when fewer than 3 tags are selected | ✅ passed | 188 ms |
| `TagInput` | TagInput hides the Add tag button when 3 tags are selected | ✅ passed | 86 ms |
| `TagInput` | TagInput opens the panel and focuses the search input when Add tag is clicked | ✅ passed | 108 ms |
| `TagInput` | TagInput fetches all tags immediately when the panel opens | ✅ passed | 71 ms |
| `TagInput` | TagInput filters the list as the user types | ✅ passed | 407 ms |
| `TagInput` | TagInput calls onChange with the selected tag when an option is clicked | ✅ passed | 73 ms |
| `TagInput` | TagInput shows a Create option for text with no exact match | ✅ passed | 103 ms |
| `TagInput` | TagInput auto-formats to slug and calls createOrGetTag when Create is clicked | ✅ passed | 126 ms |
| `TagInput` | TagInput closes the panel after the 3rd tag is added | ✅ passed | 89 ms |
| `TagInput` | TagInput renders selected tags as chips with a remove button | ✅ passed | 25 ms |
| `TagInput` | TagInput calls onChange without the removed tag when X is clicked | ✅ passed | 46 ms |
| `TagInput` | TagInput excludes already-selected tags from the suggestion list | ✅ passed | 54 ms |
| `EmptyState` | EmptyState renders with default props | ✅ passed | 82 ms |
| `EmptyState` | EmptyState displays a custom title | ✅ passed | 15 ms |
| `EmptyState` | EmptyState displays a custom message | ✅ passed | 14 ms |
| `EmptyState` | EmptyState does not render CTA button when actionLabel/onAction are not provided | ✅ passed | 8 ms |
| `EmptyState` | EmptyState renders CTA button when actionLabel and onAction are provided | ✅ passed | 188 ms |
| `EmptyState` | EmptyState calls onAction when CTA button is clicked | ✅ passed | 56 ms |
| `EmptyState` | EmptyState accepts a custom icon component | ✅ passed | 5 ms |
| `EmptyState` | EmptyState does not render CTA if only actionLabel is given without onAction | ✅ passed | 4 ms |
| `ErrorState` | ErrorState renders with default props | ✅ passed | 226 ms |
| `ErrorState` | ErrorState displays a custom title | ✅ passed | 6 ms |
| `ErrorState` | ErrorState displays a custom message | ✅ passed | 3 ms |
| `ErrorState` | ErrorState does not render retry button when onRetry is not provided | ✅ passed | 4 ms |
| `ErrorState` | ErrorState renders retry button when onRetry is provided | ✅ passed | 45 ms |
| `ErrorState` | ErrorState calls onRetry when retry button is clicked | ✅ passed | 61 ms |
| `ErrorState` | ErrorState displays a custom retry label | ✅ passed | 21 ms |
| `ErrorState` | ErrorState has role=alert for accessibility | ✅ passed | 18 ms |
| `LoadingSkeleton` | Skeleton renders without crashing | ✅ passed | 35 ms |
| `LoadingSkeleton` | Skeleton has animate-pulse class | ✅ passed | 3 ms |
| `LoadingSkeleton` | Skeleton merges custom className | ✅ passed | 3 ms |
| `LoadingSkeleton` | SkeletonCard renders multiple skeleton blocks | ✅ passed | 6 ms |
| `LoadingSkeleton` | SkeletonPage renders without crashing | ✅ passed | 23 ms |
| `LoadingSpinner` | LoadingSpinner renders with default props | ✅ passed | 223 ms |
| `LoadingSpinner` | LoadingSpinner displays a custom message | ✅ passed | 9 ms |
| `LoadingSpinner` | LoadingSpinner renders screen-reader text when no message is provided | ✅ passed | 5 ms |
| `LoadingSpinner` | LoadingSpinner applies fullPage class when fullPage prop is true | ✅ passed | 4 ms |
| `LoadingSpinner` | LoadingSpinner does not apply fullPage class by default | ✅ passed | 3 ms |
| `LoadingSpinner` | LoadingSpinner merges custom className | ✅ passed | 2 ms |
| `Toaster` | Toaster renders nothing when there are no toasts | ✅ passed | 42 ms |
| `Toaster` | Toaster shows a success toast | ✅ passed | 228 ms |
| `Toaster` | Toaster shows an error toast | ✅ passed | 78 ms |
| `Toaster` | Toaster shows an info toast | ✅ passed | 56 ms |
| `Toaster` | Toaster dismisses a toast when the dismiss button is clicked | ✅ passed | 95 ms |
| `Toaster` | Toaster auto-dismisses after the specified duration | ✅ passed | 16 ms |
| `Toaster` | useToast throws when used outside ToastProvider | ✅ passed | 9 ms |

</details>

