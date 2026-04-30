# Mobile Generated Unit Test Reports

_Auto-generated: 2026-04-30 10:24 UTC — [CI run](https://github.com/bounswe/bounswe2026group4/actions/runs/25160235780)_

**[📄 View full HTML report](https://htmlpreview.github.io/?https://raw.githubusercontent.com/wiki/bounswe/bounswe2026group4/Mobile-Generated-Unit-Test-Reports.html)**

---

**✅ All passed** &nbsp;·&nbsp; 173 passed &nbsp;·&nbsp; 0 failed &nbsp;·&nbsp; 0 skipped &nbsp;·&nbsp; 173 total &nbsp;·&nbsp; 25.06 s

<details>
<summary>Full test list</summary>

| Suite | Test | Status | Duration |
|-------|------|--------|----------|
| `ProfileScreen` | ProfileScreen renders a loading state while profile data is being fetched | ✅ passed | 2.71 s |
| `ProfileScreen` | ProfileScreen opens the edit profile form with photo actions and privacy toggles | ✅ passed | 1.75 s |
| `ProfileScreen` | ProfileScreen shows the saved full name on the profile header when available | ✅ passed | 59 ms |
| `ProfileScreen` | ProfileScreen shows the saved birth date on the signed-in user profile | ✅ passed | 59 ms |
| `ProfileScreen` | ProfileScreen falls back to the public birth year on the signed-in user profile when the full date is unavailable | ✅ passed | 55 ms |
| `ProfileScreen` | ProfileScreen shows a photo preview after selecting a valid image and can remove it before saving | ✅ passed | 109 ms |
| `ProfileScreen` | ProfileScreen validates selected photo type and size before save | ✅ passed | 195 ms |
| `ProfileScreen` | ProfileScreen validates bio length and birth date range before saving | ✅ passed | 98 ms |
| `ProfileScreen` | ProfileScreen saves profile changes, uploads the photo, and updates auth user state | ✅ passed | 229 ms |
| `ProfileScreen` | ProfileScreen renders public profile fields returned by the API and falls back to anonymous user when username is hidden | ✅ passed | 111 ms |
| `ProfileScreen` | ProfileScreen does not render a follow button on the user own profile | ✅ passed | 58 ms |
| `ProfileScreen` | ProfileScreen renders authenticated not-following state and optimistically follows | ✅ passed | 64 ms |
| `ProfileScreen` | ProfileScreen keeps the following state after leaving and returning when the profile response omits it | ✅ passed | 116 ms |
| `ProfileScreen` | ProfileScreen infers following state from followers when the profile response omits it | ✅ passed | 57 ms |
| `ProfileScreen` | ProfileScreen renders authenticated following state and rolls back when unfollow fails | ✅ passed | 109 ms |
| `ProfileScreen` | ProfileScreen renders unauthenticated follow state as a login prompt | ✅ passed | 54 ms |
| `ProfileScreen` | ProfileScreen opens followers list and navigates from a list entry | ✅ passed | 163 ms |
| `ProfileScreen` | ProfileScreen does not navigate when a follower row is dragged like a scroll gesture | ✅ passed | 113 ms |
| `ProfileScreen` | ProfileScreen shows the signed-in follower with the local username and You label when public username is hidden | ✅ passed | 63 ms |
| `ProfileScreen` | ProfileScreen shows the bio privacy pending note in the edit form | ✅ passed | 69 ms |
| `ProfileScreen` | ProfileScreen shows an error state when profile loading fails | ✅ passed | 54 ms |
| `ProfileScreen` | ProfileScreen renders delete account action and requires password before deletion | ✅ passed | 68 ms |
| `ProfileScreen` | ProfileScreen can dismiss the delete account modal without triggering deletion | ✅ passed | 70 ms |
| `RootNavigator` | RootNavigator auth flow shows a message instead of redirecting unauthenticated users for protected screens | ✅ passed | 798 ms |
| `RootNavigator` | RootNavigator auth flow opens the main pager on the feed tab by default | ✅ passed | 54 ms |
| `RootNavigator` | RootNavigator auth flow shows only the StoryMap brand in the main header | ✅ passed | 55 ms |
| `RootNavigator` | RootNavigator auth flow allows access to protected screens after login and returns to a public route on logout | ✅ passed | 307 ms |
| `RootNavigator` | RootNavigator auth flow opens profile completion after registration and persists the session | ✅ passed | 140 ms |
| `RootNavigator` | RootNavigator auth flow returns to the feed after profile completion is submitted | ✅ passed | 213 ms |
| `RootNavigator` | RootNavigator auth flow falls back to manual sign-in when auto-login after registration fails | ✅ passed | 201 ms |
| `RootNavigator` | RootNavigator auth flow persists search and filter state between feed and map views | ✅ passed | 134 ms |
| `RootNavigator` | RootNavigator auth flow opens a protected screen after login and returns with the back button | ✅ passed | 145 ms |
| `RootNavigator` | RootNavigator auth flow returns from story detail to the previous route when back is pressed | ✅ passed | 180 ms |
| `RootNavigator` | RootNavigator auth flow opens a public profile from the contributor name on story detail | ✅ passed | 334 ms |
| `RootNavigator` | RootNavigator auth flow opens the signed-in user profile when the contributor is the current user | ✅ passed | 225 ms |
| `StoryScreen` | StoryScreen renders loading state while fetching the story | ✅ passed | 7 ms |
| `StoryScreen` | StoryScreen renders the full narrative, metadata, media, and comments | ✅ passed | 58 ms |
| `StoryScreen` | StoryScreen opens the contributor profile when the contributor name is pressed | ✅ passed | 54 ms |
| `StoryScreen` | StoryScreen shows the contributor profile photo when public profile metadata includes one | ✅ passed | 53 ms |
| `StoryScreen` | StoryScreen keeps the profile action for anonymous contributors | ✅ passed | 54 ms |
| `StoryScreen` | StoryScreen shows deleted user when the story belongs to a deleted account | ✅ passed | 53 ms |
| `StoryScreen` | StoryScreen shows deleted account for anonymized comments from deleted users | ✅ passed | 53 ms |
| `StoryScreen` | StoryScreen marks the signed-in user on their own story even if their username is private | ✅ passed | 53 ms |
| `StoryScreen` | StoryScreen uses the contributor public profile to hide private usernames | ✅ passed | 54 ms |
| `StoryScreen` | StoryScreen shows an image fallback message when the media fails to load | ✅ passed | 62 ms |
| `StoryScreen` | StoryScreen toggles likes for authenticated users | ✅ passed | 75 ms |
| `StoryScreen` | StoryScreen prompts unauthenticated users to log in before liking | ✅ passed | 62 ms |
| `StoryScreen` | StoryScreen reverts optimistic likes when the API request fails | ✅ passed | 112 ms |
| `StoryScreen` | StoryScreen renders comments in most recent first order | ✅ passed | 54 ms |
| `StoryScreen` | StoryScreen submits a new comment and shows it at the top | ✅ passed | 121 ms |
| `StoryScreen` | StoryScreen shows delete controls only for the user’s own comments and deletes after confirmation | ✅ passed | 72 ms |
| `StoryScreen` | StoryScreen marks the signed-in user on their own comments even when private | ✅ passed | 55 ms |
| `StoryScreen` | StoryScreen shows the delete story action only to the owner or an admin | ✅ passed | 174 ms |
| `StoryScreen` | StoryScreen confirms and deletes the story for authorized users | ✅ passed | 99 ms |
| `StoryScreen` | StoryScreen shows a meaningful error when story deletion fails | ✅ passed | 63 ms |
| `StoryScreen` | StoryScreen collapses long narratives and expands them on request | ✅ passed | 68 ms |
| `StoryScreen` | StoryScreen prompts unauthenticated users when they try to comment | ✅ passed | 61 ms |
| `StoryScreen` | StoryScreen renders the 404 state when the story does not exist | ✅ passed | 52 ms |
| `userService` | userService fetches the authenticated profile from /users/me/ | ✅ passed | 1 ms |
| `userService` | userService fetches a public profile from /users/:id | ✅ passed | 1 ms |
| `userService` | userService preserves an unknown follow state when the public profile omits it | ✅ passed | 0 ms |
| `userService` | userService follows and unfollows users with the expected endpoints | ✅ passed | 1 ms |
| `userService` | userService loads followers and following lists with pagination | ✅ passed | 3 ms |
| `userService` | userService updates the authenticated profile via PATCH /users/me/ | ✅ passed | 1 ms |
| `userService` | userService supports profile completion updates without sending username fields | ✅ passed | 1 ms |
| `userService` | userService uploads a profile photo via POST /users/me/photo/ | ✅ passed | 1 ms |
| `userService` | userService removes a profile photo via DELETE /users/me/photo/ | ✅ passed | 0 ms |
| `userService` | userService deletes the authenticated account via DELETE /users/me/ | ✅ passed | 0 ms |
| `MapScreen` | MapScreen renders the map and fetched markers | ✅ passed | 101 ms |
| `MapScreen` | MapScreen shows the selected marker preview and navigates to story detail | ✅ passed | 59 ms |
| `MapScreen` | MapScreen shows nearby stories when a clustered marker is pressed | ✅ passed | 67 ms |
| `MapScreen` | MapScreen requests scrolling to the preview when a marker is pressed | ✅ passed | 71 ms |
| `MapScreen` | MapScreen refetches markers when filters change | ✅ passed | 80 ms |
| `MapScreen` | MapScreen shows a floating status badge after a search returns results | ✅ passed | 118 ms |
| `MapScreen` | MapScreen fits the map to all matched stories after a search | ✅ passed | 82 ms |
| `MapScreen` | MapScreen shows a no-results badge for a location search | ✅ passed | 80 ms |
| `MapScreen` | MapScreen applies the default year filters when submitted unchanged | ✅ passed | 87 ms |
| `MapScreen` | MapScreen hides the badge when the active search is cleared | ✅ passed | 132 ms |
| `MapScreen` | MapScreen updates the badge when the visible map area changes | ✅ passed | 70 ms |
| `MapScreen` | MapScreen refetches all markers when a chip filter is removed | ✅ passed | 90 ms |
| `MapScreen` | MapScreen refetches all markers when clear all filters is pressed | ✅ passed | 89 ms |
| `MapScreen` | MapScreen keeps the map visible and shows an error overlay when loading fails | ✅ passed | 60 ms |
| `AuthContext` | AuthProvider restores a persisted session on app launch | ✅ passed | 64 ms |
| `AuthContext` | AuthProvider handles login and logout with persistent storage | ✅ passed | 108 ms |
| `AuthContext` | AuthProvider clears auth state even when the logout request fails | ✅ passed | 108 ms |
| `AuthContext` | AuthProvider refreshes the session and retries the request after an expired access token | ✅ passed | 110 ms |
| `AuthContext` | AuthProvider clears auth state when token refresh fails | ✅ passed | 108 ms |
| `AuthContext` | AuthProvider updates the stored auth user when profile data changes | ✅ passed | 109 ms |
| `AuthContext` | AuthProvider registers without creating a persisted session | ✅ passed | 60 ms |
| `AuthContext` | AuthProvider attaches the bearer token to outgoing API requests | ✅ passed | 108 ms |
| `AuthContext` | AuthProvider clears auth state when the API returns 401 | ✅ passed | 108 ms |
| `AuthContext` | AuthProvider resets loading when login fails | ✅ passed | 57 ms |
| `FeedScreen` | FeedScreen shows loading skeletons while fetching | ✅ passed | 60 ms |
| `FeedScreen` | FeedScreen renders story cards after a successful fetch | ✅ passed | 55 ms |
| `FeedScreen` | FeedScreen hides top feed controls when search controls are disabled | ✅ passed | 53 ms |
| `FeedScreen` | FeedScreen shows an empty state when no stories are returned | ✅ passed | 56 ms |
| `FeedScreen` | FeedScreen shows a filtered empty state when search is active and no stories match | ✅ passed | 53 ms |
| `FeedScreen` | FeedScreen loads the next page when the list reaches the end | ✅ passed | 72 ms |
| `FeedScreen` | FeedScreen uses Most Recent as the default sort request | ✅ passed | 54 ms |
| `FeedScreen` | FeedScreen updates search query filters after debounce | ✅ passed | 73 ms |
| `FeedScreen` | FeedScreen applies search when the search button is pressed | ✅ passed | 77 ms |
| `FeedScreen` | FeedScreen updates advanced filters in feed requests | ✅ passed | 109 ms |
| `FeedScreen` | FeedScreen applies the default year filters when submitted unchanged | ✅ passed | 80 ms |
| `FeedScreen` | FeedScreen closes the filter panel when tapping outside of it | ✅ passed | 61 ms |
| `FeedScreen` | FeedScreen resets only filter fields and preserves the search query | ✅ passed | 154 ms |
| `FeedScreen` | FeedScreen syncs draft filters from incoming initial filters | ✅ passed | 104 ms |
| `FeedScreen` | FeedScreen opens story details when a card is pressed | ✅ passed | 54 ms |
| `SubmissionScreen` | SubmissionScreen shows inline validation errors when required fields are missing | ✅ passed | 49 ms |
| `SubmissionScreen` | SubmissionScreen marks blank required inputs with red outer borders | ✅ passed | 23 ms |
| `SubmissionScreen` | SubmissionScreen scrolls to the topmost missing required field on failed submit | ✅ passed | 37 ms |
| `SubmissionScreen` | SubmissionScreen scrolls to the year field when only year is missing | ✅ passed | 65 ms |
| `SubmissionScreen` | SubmissionScreen submits the story payload and returns the user to the feed on success | ✅ passed | 82 ms |
| `SubmissionScreen` | SubmissionScreen shows an inline image validation error for oversized uploads | ✅ passed | 63 ms |
| `FilterPanel` | FilterPanel forwards location and valid year filter updates | ✅ passed | 24 ms |
| `FilterPanel` | FilterPanel shows the expected default year values when initialized | ✅ passed | 5 ms |
| `FilterPanel` | FilterPanel accepts only positive four-digit-or-shorter numeric years | ✅ passed | 6 ms |
| `FilterPanel` | FilterPanel clamps manual year entries to the supported bounds on blur | ✅ passed | 5 ms |
| `FilterPanel` | FilterPanel disables increment once the maximum year is reached | ✅ passed | 9 ms |
| `FilterPanel` | FilterPanel increments and decrements year values with the step buttons | ✅ passed | 6 ms |
| `FilterPanel` | FilterPanel allows entering an end year even before the start year and shows the range warning | ✅ passed | 15 ms |
| `FilterPanel` | FilterPanel resets the filter form | ✅ passed | 5 ms |
| `ProfileCompletionScreen` | ProfileCompletionScreen validates required fields before allowing submission | ✅ passed | 50 ms |
| `ProfileCompletionScreen` | ProfileCompletionScreen moves through optional steps one by one with continue | ✅ passed | 28 ms |
| `ProfileCompletionScreen` | ProfileCompletionScreen submits with only required fields when optional steps are left blank | ✅ passed | 47 ms |
| `ProfileCompletionScreen` | ProfileCompletionScreen uploads a selected photo after saving the profile payload | ✅ passed | 146 ms |
| `StoryRepository` | StoryRepositoryImpl fetches a story detail record and merges mapped comments | ✅ passed | 2 ms |
| `StoryRepository` | StoryRepositoryImpl returns null when the story is not found | ✅ passed | 0 ms |
| `StoryRepository` | StoryRepositoryImpl deletes a story through the remote source | ✅ passed | 1 ms |
| `StoryRepository` | StoryRepositoryImpl maps a GeoJSON FeatureCollection into mobile story pins | ✅ passed | 0 ms |
| `StoryRepository` | StoryRepositoryImpl returns an empty list when the GeoJSON FeatureCollection is empty | ✅ passed | 1 ms |
| `storiesRemoteSource` | storiesRemoteSource attaches preview text to GeoJSON features when the map endpoint omits it | ✅ passed | 4 ms |
| `storiesRemoteSource` | storiesRemoteSource normalizes the legacy map response shape without an extra enrichment request | ✅ passed | 0 ms |
| `storyMappers` | story mappers maps the backend story detail payload into the mobile story entity | ✅ passed | 1 ms |
| `storyMappers` | story mappers keeps anonymous fallback when a contributor exists but their public name is hidden | ✅ passed | 0 ms |
| `storyMappers` | story mappers maps backend comments into the mobile comment shape | ✅ passed | 0 ms |
| `storyMappers` | story mappers maps a GeoJSON feature into the mobile story map pin shape | ✅ passed | 1 ms |
| `AuthFormCard` | AuthFormCard toggles password visibility on sign in | ✅ passed | 44 ms |
| `AuthFormCard` | AuthFormCard toggles confirm password visibility on registration | ✅ passed | 9 ms |
| `storyService` | storyService delegates getStories to the repository with filters | ✅ passed | 1 ms |
| `storyService` | storyService delegates getMapPins to the repository with filters | ✅ passed | 1 ms |
| `storyService` | storyService delegates deleteStory to the repository | ✅ passed | 0 ms |
| `storyService` | storyService delegates getFeed to the feed service | ✅ passed | 1 ms |
| `MapRepository` | MapRepositoryImpl returns one marker per story pin without clustering | ✅ passed | 1 ms |
| `FeedCard` | FeedCard renders the story fields and media indicator | ✅ passed | 13 ms |
| `FeedCard` | FeedCard navigates when the card is pressed | ✅ passed | 3 ms |
| `FeedCard` | FeedCard hides the media indicator when the story has no media | ✅ passed | 3 ms |
| `Toast` | Toast shows a success toast | ✅ passed | 19 ms |
| `Toast` | Toast dismisses a toast | ✅ passed | 6 ms |
| `useDebounce` | useDebounce returns the latest value only after the delay elapses | ✅ passed | 13 ms |
| `feedRemoteSource` | feedRemoteSource uses the search endpoint when a text query is provided | ✅ passed | 3 ms |
| `feedRemoteSource` | feedRemoteSource uses the feed endpoint when no text query is provided | ✅ passed | 0 ms |
| `EmptyState` | EmptyState renders default content | ✅ passed | 11 ms |
| `EmptyState` | EmptyState renders custom content | ✅ passed | 2 ms |
| `EmptyState` | EmptyState triggers action callback | ✅ passed | 2 ms |
| `linking` | linking defines the profile and story route patterns | ✅ passed | 0 ms |
| `linking` | linking builds and parses profile and story paths | ✅ passed | 1 ms |
| `ErrorState` | ErrorState renders default content | ✅ passed | 11 ms |
| `ErrorState` | ErrorState renders custom content | ✅ passed | 2 ms |
| `ErrorState` | ErrorState triggers retry callback | ✅ passed | 3 ms |
| `FilterChips` | FilterChips removes a single active filter chip | ✅ passed | 11 ms |
| `FilterChips` | FilterChips clears all active filters | ✅ passed | 2 ms |
| `NotFoundPage` | NotFoundPage renders default content | ✅ passed | 16 ms |
| `NotFoundPage` | NotFoundPage renders custom content | ✅ passed | 2 ms |
| `NotFoundPage` | NotFoundPage triggers go back callback | ✅ passed | 3 ms |
| `SearchInput` | SearchInput renders the current query and forwards text changes | ✅ passed | 16 ms |
| `SearchInput` | SearchInput runs the explicit search action from the button | ✅ passed | 3 ms |
| `feedService` | feedService delegates getFeed to the repository | ✅ passed | 1 ms |
| `LoadingSkeleton` | LoadingSkeleton renders Skeleton without crashing | ✅ passed | 18 ms |
| `LoadingSkeleton` | LoadingSkeleton renders SkeletonCard without crashing | ✅ passed | 4 ms |
| `LoadingSkeleton` | LoadingSkeleton renders SkeletonPage without crashing | ✅ passed | 14 ms |
| `client` | apiClient returns a helpful error when the transport fails before receiving a response | ✅ passed | 7 ms |
| `Loader` | Loader renders the default loading message | ✅ passed | 11 ms |
| `Loader` | Loader renders a custom message | ✅ passed | 4 ms |

</details>

