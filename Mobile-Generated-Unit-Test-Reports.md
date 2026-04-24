# Mobile Generated Unit Test Reports

_Auto-generated: 2026-04-24 20:12 UTC — [CI run](https://github.com/bounswe/bounswe2026group4/actions/runs/24909609789)_

**[📄 View full HTML report](https://htmlpreview.github.io/?https://raw.githubusercontent.com/wiki/bounswe/bounswe2026group4/Mobile-Generated-Unit-Test-Reports.html)**

---

**✅ All passed** &nbsp;·&nbsp; 157 passed &nbsp;·&nbsp; 0 failed &nbsp;·&nbsp; 0 skipped &nbsp;·&nbsp; 157 total &nbsp;·&nbsp; 23.45 s

<details>
<summary>Full test list</summary>

| Suite | Test | Status | Duration |
|-------|------|--------|----------|
| `RootNavigator` | RootNavigator auth flow shows a message instead of redirecting unauthenticated users for protected screens | ✅ passed | 4.75 s |
| `RootNavigator` | RootNavigator auth flow opens the main pager on the feed tab by default | ✅ passed | 67 ms |
| `RootNavigator` | RootNavigator auth flow shows only the StoryMap brand in the main header | ✅ passed | 111 ms |
| `RootNavigator` | RootNavigator auth flow allows access to protected screens after login and returns to a public route on logout | ✅ passed | 327 ms |
| `RootNavigator` | RootNavigator auth flow opens profile completion after registration and persists the session | ✅ passed | 140 ms |
| `RootNavigator` | RootNavigator auth flow returns to the feed after profile completion is submitted | ✅ passed | 223 ms |
| `RootNavigator` | RootNavigator auth flow falls back to manual sign-in when auto-login after registration fails | ✅ passed | 204 ms |
| `RootNavigator` | RootNavigator auth flow persists search and filter state between feed and map views | ✅ passed | 153 ms |
| `RootNavigator` | RootNavigator auth flow opens a protected screen after login and returns with the back button | ✅ passed | 144 ms |
| `RootNavigator` | RootNavigator auth flow returns from story detail to the previous route when back is pressed | ✅ passed | 175 ms |
| `RootNavigator` | RootNavigator auth flow opens a public profile from the contributor name on story detail | ✅ passed | 335 ms |
| `RootNavigator` | RootNavigator auth flow opens the signed-in user profile when the contributor is the current user | ✅ passed | 228 ms |
| `StoryScreen` | StoryScreen renders loading state while fetching the story | ✅ passed | 12 ms |
| `StoryScreen` | StoryScreen renders the full narrative, metadata, media, and comments | ✅ passed | 57 ms |
| `StoryScreen` | StoryScreen opens the contributor profile when the contributor name is pressed | ✅ passed | 54 ms |
| `StoryScreen` | StoryScreen keeps the profile action for anonymous contributors | ✅ passed | 54 ms |
| `StoryScreen` | StoryScreen shows deleted user when the story belongs to a deleted account | ✅ passed | 54 ms |
| `StoryScreen` | StoryScreen shows deleted account for anonymized comments from deleted users | ✅ passed | 54 ms |
| `StoryScreen` | StoryScreen marks the signed-in user on their own story even if their username is private | ✅ passed | 52 ms |
| `StoryScreen` | StoryScreen uses the contributor public profile to hide private usernames | ✅ passed | 54 ms |
| `StoryScreen` | StoryScreen shows an image fallback message when the media fails to load | ✅ passed | 56 ms |
| `StoryScreen` | StoryScreen toggles likes for authenticated users | ✅ passed | 64 ms |
| `StoryScreen` | StoryScreen prompts unauthenticated users to log in before liking | ✅ passed | 63 ms |
| `StoryScreen` | StoryScreen reverts optimistic likes when the API request fails | ✅ passed | 108 ms |
| `StoryScreen` | StoryScreen renders comments in most recent first order | ✅ passed | 55 ms |
| `StoryScreen` | StoryScreen submits a new comment and shows it at the top | ✅ passed | 116 ms |
| `StoryScreen` | StoryScreen shows delete controls only for the user’s own comments and deletes after confirmation | ✅ passed | 74 ms |
| `StoryScreen` | StoryScreen marks the signed-in user on their own comments even when private | ✅ passed | 53 ms |
| `StoryScreen` | StoryScreen shows the delete story action only to the owner or an admin | ✅ passed | 166 ms |
| `StoryScreen` | StoryScreen confirms and deletes the story for authorized users | ✅ passed | 100 ms |
| `StoryScreen` | StoryScreen shows a meaningful error when story deletion fails | ✅ passed | 58 ms |
| `StoryScreen` | StoryScreen prompts unauthenticated users when they try to comment | ✅ passed | 57 ms |
| `StoryScreen` | StoryScreen renders the 404 state when the story does not exist | ✅ passed | 51 ms |
| `ProfileScreen` | ProfileScreen renders a loading state while profile data is being fetched | ✅ passed | 24 ms |
| `ProfileScreen` | ProfileScreen opens the edit profile form with photo actions and privacy toggles | ✅ passed | 81 ms |
| `ProfileScreen` | ProfileScreen shows the saved full name on the profile header when available | ✅ passed | 55 ms |
| `ProfileScreen` | ProfileScreen shows a photo preview after selecting a valid image and can remove it before saving | ✅ passed | 102 ms |
| `ProfileScreen` | ProfileScreen validates selected photo type and size before save | ✅ passed | 195 ms |
| `ProfileScreen` | ProfileScreen validates bio length and birth date range before saving | ✅ passed | 94 ms |
| `ProfileScreen` | ProfileScreen saves profile changes, uploads the photo, and updates auth user state | ✅ passed | 232 ms |
| `ProfileScreen` | ProfileScreen renders public profile fields returned by the API and falls back to anonymous user when username is hidden | ✅ passed | 113 ms |
| `ProfileScreen` | ProfileScreen shows the bio privacy pending note in the edit form | ✅ passed | 66 ms |
| `ProfileScreen` | ProfileScreen shows an error state when profile loading fails | ✅ passed | 56 ms |
| `ProfileScreen` | ProfileScreen renders delete account action and requires password before deletion | ✅ passed | 72 ms |
| `ProfileScreen` | ProfileScreen can dismiss the delete account modal without triggering deletion | ✅ passed | 65 ms |
| `MapScreen` | MapScreen renders the map and fetched markers | ✅ passed | 104 ms |
| `MapScreen` | MapScreen shows the selected marker preview and navigates to story detail | ✅ passed | 60 ms |
| `MapScreen` | MapScreen shows nearby stories when a clustered marker is pressed | ✅ passed | 73 ms |
| `MapScreen` | MapScreen requests scrolling to the preview when a marker is pressed | ✅ passed | 72 ms |
| `MapScreen` | MapScreen refetches markers when filters change | ✅ passed | 81 ms |
| `MapScreen` | MapScreen shows a floating status badge after a search returns results | ✅ passed | 124 ms |
| `MapScreen` | MapScreen fits the map to all matched stories after a search | ✅ passed | 78 ms |
| `MapScreen` | MapScreen shows a no-results badge for a location search | ✅ passed | 87 ms |
| `MapScreen` | MapScreen applies the default year filters when submitted unchanged | ✅ passed | 81 ms |
| `MapScreen` | MapScreen hides the badge when the active search is cleared | ✅ passed | 136 ms |
| `MapScreen` | MapScreen updates the badge when the visible map area changes | ✅ passed | 67 ms |
| `MapScreen` | MapScreen refetches all markers when a chip filter is removed | ✅ passed | 101 ms |
| `MapScreen` | MapScreen refetches all markers when clear all filters is pressed | ✅ passed | 93 ms |
| `MapScreen` | MapScreen keeps the map visible and shows an error overlay when loading fails | ✅ passed | 60 ms |
| `AuthContext` | AuthProvider restores a persisted session on app launch | ✅ passed | 66 ms |
| `AuthContext` | AuthProvider handles login and logout with persistent storage | ✅ passed | 109 ms |
| `AuthContext` | AuthProvider clears auth state even when the logout request fails | ✅ passed | 107 ms |
| `AuthContext` | AuthProvider refreshes the session and retries the request after an expired access token | ✅ passed | 109 ms |
| `AuthContext` | AuthProvider clears auth state when token refresh fails | ✅ passed | 108 ms |
| `AuthContext` | AuthProvider updates the stored auth user when profile data changes | ✅ passed | 108 ms |
| `AuthContext` | AuthProvider registers without creating a persisted session | ✅ passed | 57 ms |
| `AuthContext` | AuthProvider attaches the bearer token to outgoing API requests | ✅ passed | 110 ms |
| `AuthContext` | AuthProvider clears auth state when the API returns 401 | ✅ passed | 108 ms |
| `AuthContext` | AuthProvider resets loading when login fails | ✅ passed | 57 ms |
| `userService` | userService fetches the authenticated profile from /users/me/ | ✅ passed | 1 ms |
| `userService` | userService fetches a public profile from /users/:id | ✅ passed | 0 ms |
| `userService` | userService updates the authenticated profile via PATCH /users/me/ | ✅ passed | 1 ms |
| `userService` | userService supports profile completion updates without sending username fields | ✅ passed | 1 ms |
| `userService` | userService uploads a profile photo via POST /users/me/photo/ | ✅ passed | 1 ms |
| `userService` | userService removes a profile photo via DELETE /users/me/photo/ | ✅ passed | 0 ms |
| `userService` | userService deletes the authenticated account via DELETE /users/me/ | ✅ passed | 1 ms |
| `FeedScreen` | FeedScreen shows loading skeletons while fetching | ✅ passed | 63 ms |
| `FeedScreen` | FeedScreen renders story cards after a successful fetch | ✅ passed | 59 ms |
| `FeedScreen` | FeedScreen hides top feed controls when search controls are disabled | ✅ passed | 53 ms |
| `FeedScreen` | FeedScreen shows an empty state when no stories are returned | ✅ passed | 53 ms |
| `FeedScreen` | FeedScreen shows a filtered empty state when search is active and no stories match | ✅ passed | 52 ms |
| `FeedScreen` | FeedScreen loads the next page when the list reaches the end | ✅ passed | 70 ms |
| `FeedScreen` | FeedScreen uses Most Recent as the default sort request | ✅ passed | 52 ms |
| `FeedScreen` | FeedScreen updates search query filters after debounce | ✅ passed | 73 ms |
| `FeedScreen` | FeedScreen applies search when the search button is pressed | ✅ passed | 87 ms |
| `FeedScreen` | FeedScreen updates advanced filters in feed requests | ✅ passed | 107 ms |
| `FeedScreen` | FeedScreen applies the default year filters when submitted unchanged | ✅ passed | 83 ms |
| `FeedScreen` | FeedScreen closes the filter panel when tapping outside of it | ✅ passed | 61 ms |
| `FeedScreen` | FeedScreen resets only filter fields and preserves the search query | ✅ passed | 141 ms |
| `FeedScreen` | FeedScreen syncs draft filters from incoming initial filters | ✅ passed | 83 ms |
| `FeedScreen` | FeedScreen opens story details when a card is pressed | ✅ passed | 53 ms |
| `SubmissionScreen` | SubmissionScreen shows inline validation errors when required fields are missing | ✅ passed | 52 ms |
| `SubmissionScreen` | SubmissionScreen marks blank required inputs with red outer borders | ✅ passed | 25 ms |
| `SubmissionScreen` | SubmissionScreen scrolls to the topmost missing required field on failed submit | ✅ passed | 40 ms |
| `SubmissionScreen` | SubmissionScreen scrolls to the year field when only year is missing | ✅ passed | 72 ms |
| `SubmissionScreen` | SubmissionScreen submits the story payload and returns the user to the feed on success | ✅ passed | 87 ms |
| `SubmissionScreen` | SubmissionScreen shows an inline image validation error for oversized uploads | ✅ passed | 63 ms |
| `FilterPanel` | FilterPanel forwards location and valid year filter updates | ✅ passed | 26 ms |
| `FilterPanel` | FilterPanel shows the expected default year values when initialized | ✅ passed | 5 ms |
| `FilterPanel` | FilterPanel accepts only positive four-digit-or-shorter numeric years | ✅ passed | 7 ms |
| `FilterPanel` | FilterPanel clamps manual year entries to the supported bounds on blur | ✅ passed | 5 ms |
| `FilterPanel` | FilterPanel disables increment once the maximum year is reached | ✅ passed | 9 ms |
| `FilterPanel` | FilterPanel increments and decrements year values with the step buttons | ✅ passed | 6 ms |
| `FilterPanel` | FilterPanel allows entering an end year even before the start year and shows the range warning | ✅ passed | 16 ms |
| `FilterPanel` | FilterPanel resets the filter form | ✅ passed | 6 ms |
| `ProfileCompletionScreen` | ProfileCompletionScreen validates required fields before allowing submission | ✅ passed | 49 ms |
| `ProfileCompletionScreen` | ProfileCompletionScreen moves through optional steps one by one with continue | ✅ passed | 30 ms |
| `ProfileCompletionScreen` | ProfileCompletionScreen submits with only required fields when optional steps are left blank | ✅ passed | 51 ms |
| `ProfileCompletionScreen` | ProfileCompletionScreen uploads a selected photo after saving the profile payload | ✅ passed | 150 ms |
| `StoryRepository` | StoryRepositoryImpl fetches a story detail record and merges mapped comments | ✅ passed | 2 ms |
| `StoryRepository` | StoryRepositoryImpl returns null when the story is not found | ✅ passed | 0 ms |
| `StoryRepository` | StoryRepositoryImpl deletes a story through the remote source | ✅ passed | 1 ms |
| `StoryRepository` | StoryRepositoryImpl maps a GeoJSON FeatureCollection into mobile story pins | ✅ passed | 0 ms |
| `StoryRepository` | StoryRepositoryImpl returns an empty list when the GeoJSON FeatureCollection is empty | ✅ passed | 0 ms |
| `storiesRemoteSource` | storiesRemoteSource attaches preview text to GeoJSON features when the map endpoint omits it | ✅ passed | 4 ms |
| `storiesRemoteSource` | storiesRemoteSource normalizes the legacy map response shape without an extra enrichment request | ✅ passed | 1 ms |
| `storyMappers` | story mappers maps the backend story detail payload into the mobile story entity | ✅ passed | 1 ms |
| `storyMappers` | story mappers keeps anonymous fallback when a contributor exists but their public name is hidden | ✅ passed | 1 ms |
| `storyMappers` | story mappers maps backend comments into the mobile comment shape | ✅ passed | 0 ms |
| `storyMappers` | story mappers maps a GeoJSON feature into the mobile story map pin shape | ✅ passed | 0 ms |
| `AuthFormCard` | AuthFormCard toggles password visibility on sign in | ✅ passed | 23 ms |
| `AuthFormCard` | AuthFormCard toggles confirm password visibility on registration | ✅ passed | 12 ms |
| `storyService` | storyService delegates getStories to the repository with filters | ✅ passed | 1 ms |
| `storyService` | storyService delegates getMapPins to the repository with filters | ✅ passed | 0 ms |
| `storyService` | storyService delegates deleteStory to the repository | ✅ passed | 0 ms |
| `storyService` | storyService delegates getFeed to the feed service | ✅ passed | 0 ms |
| `MapRepository` | MapRepositoryImpl returns one marker per story pin without clustering | ✅ passed | 1 ms |
| `FeedCard` | FeedCard renders the story fields and media indicator | ✅ passed | 15 ms |
| `FeedCard` | FeedCard navigates when the card is pressed | ✅ passed | 2 ms |
| `FeedCard` | FeedCard hides the media indicator when the story has no media | ✅ passed | 2 ms |
| `Toast` | Toast shows a success toast | ✅ passed | 21 ms |
| `Toast` | Toast dismisses a toast | ✅ passed | 6 ms |
| `useDebounce` | useDebounce returns the latest value only after the delay elapses | ✅ passed | 15 ms |
| `feedRemoteSource` | feedRemoteSource uses the search endpoint when a text query is provided | ✅ passed | 7 ms |
| `feedRemoteSource` | feedRemoteSource uses the feed endpoint when no text query is provided | ✅ passed | 0 ms |
| `EmptyState` | EmptyState renders default content | ✅ passed | 13 ms |
| `EmptyState` | EmptyState renders custom content | ✅ passed | 1 ms |
| `EmptyState` | EmptyState triggers action callback | ✅ passed | 3 ms |
| `linking` | linking defines the profile and story route patterns | ✅ passed | 0 ms |
| `linking` | linking builds and parses profile and story paths | ✅ passed | 1 ms |
| `ErrorState` | ErrorState renders default content | ✅ passed | 12 ms |
| `ErrorState` | ErrorState renders custom content | ✅ passed | 1 ms |
| `ErrorState` | ErrorState triggers retry callback | ✅ passed | 3 ms |
| `FilterChips` | FilterChips removes a single active filter chip | ✅ passed | 13 ms |
| `FilterChips` | FilterChips clears all active filters | ✅ passed | 2 ms |
| `NotFoundPage` | NotFoundPage renders default content | ✅ passed | 18 ms |
| `NotFoundPage` | NotFoundPage renders custom content | ✅ passed | 1 ms |
| `NotFoundPage` | NotFoundPage triggers go back callback | ✅ passed | 3 ms |
| `SearchInput` | SearchInput renders the current query and forwards text changes | ✅ passed | 19 ms |
| `SearchInput` | SearchInput runs the explicit search action from the button | ✅ passed | 6 ms |
| `feedService` | feedService delegates getFeed to the repository | ✅ passed | 1 ms |
| `LoadingSkeleton` | LoadingSkeleton renders Skeleton without crashing | ✅ passed | 24 ms |
| `LoadingSkeleton` | LoadingSkeleton renders SkeletonCard without crashing | ✅ passed | 4 ms |
| `LoadingSkeleton` | LoadingSkeleton renders SkeletonPage without crashing | ✅ passed | 11 ms |
| `client` | apiClient returns a helpful error when the transport fails before receiving a response | ✅ passed | 13 ms |
| `Loader` | Loader renders the default loading message | ✅ passed | 12 ms |
| `Loader` | Loader renders a custom message | ✅ passed | 2 ms |

</details>

