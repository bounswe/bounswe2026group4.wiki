# Mobile Generated Unit Test Reports

_Auto-generated: 2026-04-30 22:38 UTC — [CI run](https://github.com/bounswe/bounswe2026group4/actions/runs/25192708365)_

**[📄 View full HTML report](https://htmlpreview.github.io/?https://raw.githubusercontent.com/wiki/bounswe/bounswe2026group4/Mobile-Generated-Unit-Test-Reports.html)**

---

**✅ All passed** &nbsp;·&nbsp; 206 passed &nbsp;·&nbsp; 0 failed &nbsp;·&nbsp; 0 skipped &nbsp;·&nbsp; 206 total &nbsp;·&nbsp; 30.21 s

<details>
<summary>Full test list</summary>

| Suite | Test | Status | Duration |
|-------|------|--------|----------|
| `RootNavigator` | RootNavigator auth flow shows a message instead of redirecting unauthenticated users for protected screens | ✅ passed | 4.88 s |
| `RootNavigator` | RootNavigator auth flow opens the main pager on the feed tab by default | ✅ passed | 157 ms |
| `RootNavigator` | RootNavigator auth flow shows only the StoryMap brand in the main header | ✅ passed | 58 ms |
| `RootNavigator` | RootNavigator auth flow allows access to protected screens after login and returns to a public route on logout | ✅ passed | 357 ms |
| `RootNavigator` | RootNavigator auth flow opens profile completion after registration and persists the session | ✅ passed | 155 ms |
| `RootNavigator` | RootNavigator auth flow returns to the feed after profile completion is submitted | ✅ passed | 233 ms |
| `RootNavigator` | RootNavigator auth flow falls back to manual sign-in when auto-login after registration fails | ✅ passed | 199 ms |
| `RootNavigator` | RootNavigator auth flow persists search and filter state between feed and map views | ✅ passed | 685 ms |
| `RootNavigator` | RootNavigator auth flow opens a protected screen after login and returns with the back button | ✅ passed | 170 ms |
| `RootNavigator` | RootNavigator auth flow returns from story detail to the previous route when back is pressed | ✅ passed | 193 ms |
| `RootNavigator` | RootNavigator auth flow opens a public profile from the contributor name on story detail | ✅ passed | 355 ms |
| `RootNavigator` | RootNavigator auth flow opens the signed-in user profile when the contributor is the current user | ✅ passed | 238 ms |
| `ProfileScreen` | ProfileScreen renders a loading state while profile data is being fetched | ✅ passed | 27 ms |
| `ProfileScreen` | ProfileScreen opens the edit profile form with photo actions and privacy toggles | ✅ passed | 88 ms |
| `ProfileScreen` | ProfileScreen shows the saved full name on the profile header when available | ✅ passed | 57 ms |
| `ProfileScreen` | ProfileScreen shows the saved birth date on the signed-in user profile | ✅ passed | 56 ms |
| `ProfileScreen` | ProfileScreen falls back to the public birth year on the signed-in user profile when the full date is unavailable | ✅ passed | 56 ms |
| `ProfileScreen` | ProfileScreen shows a photo preview after selecting a valid image and can remove it before saving | ✅ passed | 113 ms |
| `ProfileScreen` | ProfileScreen validates selected photo type and size before save | ✅ passed | 197 ms |
| `ProfileScreen` | ProfileScreen validates bio length and birth date range before saving | ✅ passed | 98 ms |
| `ProfileScreen` | ProfileScreen saves profile changes, uploads the photo, and updates auth user state | ✅ passed | 238 ms |
| `ProfileScreen` | ProfileScreen renders public profile fields returned by the API and falls back to anonymous user when username is hidden | ✅ passed | 111 ms |
| `ProfileScreen` | ProfileScreen does not render a follow button on the user own profile | ✅ passed | 56 ms |
| `ProfileScreen` | ProfileScreen renders authenticated not-following state and optimistically follows | ✅ passed | 65 ms |
| `ProfileScreen` | ProfileScreen keeps the following state after leaving and returning when the profile response omits it | ✅ passed | 120 ms |
| `ProfileScreen` | ProfileScreen infers following state from followers when the profile response omits it | ✅ passed | 54 ms |
| `ProfileScreen` | ProfileScreen renders authenticated following state and rolls back when unfollow fails | ✅ passed | 111 ms |
| `ProfileScreen` | ProfileScreen renders unauthenticated follow state as a login prompt | ✅ passed | 55 ms |
| `ProfileScreen` | ProfileScreen opens followers list and navigates from a list entry | ✅ passed | 123 ms |
| `ProfileScreen` | ProfileScreen does not navigate when a follower row is dragged like a scroll gesture | ✅ passed | 113 ms |
| `ProfileScreen` | ProfileScreen shows the signed-in follower with the local username and You label when public username is hidden | ✅ passed | 65 ms |
| `ProfileScreen` | ProfileScreen shows the bio privacy pending note in the edit form | ✅ passed | 68 ms |
| `ProfileScreen` | ProfileScreen shows an error state when profile loading fails | ✅ passed | 55 ms |
| `ProfileScreen` | ProfileScreen renders delete account action and requires password before deletion | ✅ passed | 69 ms |
| `ProfileScreen` | ProfileScreen can dismiss the delete account modal without triggering deletion | ✅ passed | 69 ms |
| `StoryScreen` | StoryScreen renders loading state while fetching the story | ✅ passed | 7 ms |
| `StoryScreen` | StoryScreen renders the full narrative, metadata, media, and comments | ✅ passed | 62 ms |
| `StoryScreen` | StoryScreen opens the contributor profile when the contributor name is pressed | ✅ passed | 57 ms |
| `StoryScreen` | StoryScreen shows the contributor profile photo when public profile metadata includes one | ✅ passed | 56 ms |
| `StoryScreen` | StoryScreen keeps the profile action for anonymous contributor fallbacks | ✅ passed | 54 ms |
| `StoryScreen` | StoryScreen shows deleted user when the story belongs to a deleted account | ✅ passed | 54 ms |
| `StoryScreen` | StoryScreen uses backend temporal coverage metadata when present | ✅ passed | 53 ms |
| `StoryScreen` | StoryScreen shows anonymous contributor label for anonymous stories without profile action | ✅ passed | 53 ms |
| `StoryScreen` | StoryScreen renders safely without optional media and tags | ✅ passed | 53 ms |
| `StoryScreen` | StoryScreen shows deleted account for anonymized comments from deleted users | ✅ passed | 53 ms |
| `StoryScreen` | StoryScreen marks the signed-in user on their own story even if their username is private | ✅ passed | 53 ms |
| `StoryScreen` | StoryScreen uses the contributor public profile to hide private usernames | ✅ passed | 54 ms |
| `StoryScreen` | StoryScreen shows an image fallback message when the media fails to load | ✅ passed | 62 ms |
| `StoryScreen` | StoryScreen toggles likes for authenticated users | ✅ passed | 89 ms |
| `StoryScreen` | StoryScreen prompts unauthenticated users to log in before liking | ✅ passed | 63 ms |
| `StoryScreen` | StoryScreen reverts optimistic likes when the API request fails | ✅ passed | 114 ms |
| `StoryScreen` | StoryScreen renders comments in most recent first order | ✅ passed | 53 ms |
| `StoryScreen` | StoryScreen submits a new comment and shows it at the top | ✅ passed | 125 ms |
| `StoryScreen` | StoryScreen shows delete controls only for the user’s own comments and deletes after confirmation | ✅ passed | 80 ms |
| `StoryScreen` | StoryScreen marks the signed-in user on their own comments even when private | ✅ passed | 53 ms |
| `StoryScreen` | StoryScreen shows the delete story action only to the owner or an admin | ✅ passed | 174 ms |
| `StoryScreen` | StoryScreen confirms and deletes the story for authorized users | ✅ passed | 102 ms |
| `StoryScreen` | StoryScreen shows a meaningful error when story deletion fails | ✅ passed | 62 ms |
| `StoryScreen` | StoryScreen collapses long narratives and expands them on request | ✅ passed | 75 ms |
| `StoryScreen` | StoryScreen prompts unauthenticated users when they try to comment | ✅ passed | 60 ms |
| `StoryScreen` | StoryScreen renders the 404 state when the story does not exist | ✅ passed | 53 ms |
| `FeedScreen` | FeedScreen shows loading skeletons while fetching | ✅ passed | 62 ms |
| `FeedScreen` | FeedScreen renders story cards after a successful fetch | ✅ passed | 57 ms |
| `FeedScreen` | FeedScreen hides top feed controls when search controls are disabled | ✅ passed | 53 ms |
| `FeedScreen` | FeedScreen shows an empty state when no stories are returned | ✅ passed | 52 ms |
| `FeedScreen` | FeedScreen shows a filtered empty state when search is active and no stories match | ✅ passed | 53 ms |
| `FeedScreen` | FeedScreen loads the next page when the list reaches the end | ✅ passed | 73 ms |
| `FeedScreen` | FeedScreen uses Most Recent as the default sort request | ✅ passed | 52 ms |
| `FeedScreen` | FeedScreen updates search query filters after debounce | ✅ passed | 76 ms |
| `FeedScreen` | FeedScreen applies search when the search button is pressed | ✅ passed | 82 ms |
| `FeedScreen` | FeedScreen updates advanced filters in feed requests | ✅ passed | 624 ms |
| `FeedScreen` | FeedScreen does not apply placeholder year filters when submitted unchanged | ✅ passed | 77 ms |
| `FeedScreen` | FeedScreen applies proximity filters with current coordinates | ✅ passed | 140 ms |
| `FeedScreen` | FeedScreen shows loading feedback while current location is fetched | ✅ passed | 69 ms |
| `FeedScreen` | FeedScreen shows an error when location permission is denied | ✅ passed | 119 ms |
| `FeedScreen` | FeedScreen clears proximity filter state when the filter form is reset | ✅ passed | 154 ms |
| `FeedScreen` | FeedScreen closes the filter panel when tapping outside of it | ✅ passed | 66 ms |
| `FeedScreen` | FeedScreen resets only filter fields and preserves the search query | ✅ passed | 656 ms |
| `FeedScreen` | FeedScreen syncs draft filters from incoming initial filters | ✅ passed | 90 ms |
| `FeedScreen` | FeedScreen opens story details when a card is pressed | ✅ passed | 54 ms |
| `userService` | userService fetches the authenticated profile from /users/me/ | ✅ passed | 1 ms |
| `userService` | userService fetches a public profile from /users/:id | ✅ passed | 0 ms |
| `userService` | userService preserves an unknown follow state when the public profile omits it | ✅ passed | 1 ms |
| `userService` | userService follows and unfollows users with the expected endpoints | ✅ passed | 1 ms |
| `userService` | userService loads followers and following lists with pagination | ✅ passed | 7 ms |
| `userService` | userService updates the authenticated profile via PATCH /users/me/ | ✅ passed | 1 ms |
| `userService` | userService supports profile completion updates without sending username fields | ✅ passed | 1 ms |
| `userService` | userService uploads a profile photo via POST /users/me/photo/ | ✅ passed | 1 ms |
| `userService` | userService removes a profile photo via DELETE /users/me/photo/ | ✅ passed | 0 ms |
| `userService` | userService deletes the authenticated account via DELETE /users/me/ | ✅ passed | 0 ms |
| `SubmissionScreen` | SubmissionScreen shows inline validation errors when required fields are missing | ✅ passed | 55 ms |
| `SubmissionScreen` | SubmissionScreen marks blank required inputs with red outer borders | ✅ passed | 29 ms |
| `SubmissionScreen` | SubmissionScreen scrolls to the topmost missing required field on failed submit | ✅ passed | 47 ms |
| `SubmissionScreen` | SubmissionScreen scrolls to the year field when only year is missing | ✅ passed | 74 ms |
| `SubmissionScreen` | SubmissionScreen submits the story payload and returns the user to the feed on success | ✅ passed | 88 ms |
| `SubmissionScreen` | SubmissionScreen debounces story location search API calls by 300ms | ✅ passed | 30 ms |
| `SubmissionScreen` | SubmissionScreen updates submission coordinates and map marker when a location suggestion is selected | ✅ passed | 83 ms |
| `SubmissionScreen` | SubmissionScreen shows suggestions again when a selected location query is focused | ✅ passed | 35 ms |
| `SubmissionScreen` | SubmissionScreen shows a graceful no results state for location autocomplete | ✅ passed | 20 ms |
| `SubmissionScreen` | SubmissionScreen handles location search errors while leaving manual map picking usable | ✅ passed | 81 ms |
| `SubmissionScreen` | SubmissionScreen shows an inline image validation error for oversized uploads | ✅ passed | 63 ms |
| `MapScreen` | MapScreen renders the map and fetched markers | ✅ passed | 107 ms |
| `MapScreen` | MapScreen shows the selected marker preview and navigates to story detail | ✅ passed | 67 ms |
| `MapScreen` | MapScreen shows nearby stories when a clustered marker is pressed | ✅ passed | 68 ms |
| `MapScreen` | MapScreen requests scrolling to the preview when a marker is pressed | ✅ passed | 73 ms |
| `MapScreen` | MapScreen refetches markers when filters change | ✅ passed | 79 ms |
| `MapScreen` | MapScreen shows a floating status badge after a search returns results | ✅ passed | 119 ms |
| `MapScreen` | MapScreen fits the map to all matched stories after a search | ✅ passed | 77 ms |
| `MapScreen` | MapScreen shows a no-results badge for a location search | ✅ passed | 650 ms |
| `MapScreen` | MapScreen does not apply placeholder year filters when submitted unchanged | ✅ passed | 82 ms |
| `MapScreen` | MapScreen hides the badge when the active search is cleared | ✅ passed | 133 ms |
| `MapScreen` | MapScreen updates the badge when the visible map area changes | ✅ passed | 66 ms |
| `MapScreen` | MapScreen refetches all markers when a chip filter is removed | ✅ passed | 659 ms |
| `MapScreen` | MapScreen refetches all markers when clear all filters is pressed | ✅ passed | 651 ms |
| `MapScreen` | MapScreen keeps the map visible and shows an error overlay when loading fails | ✅ passed | 62 ms |
| `AuthContext` | AuthProvider restores a persisted session on app launch | ✅ passed | 64 ms |
| `AuthContext` | AuthProvider handles login and logout with persistent storage | ✅ passed | 110 ms |
| `AuthContext` | AuthProvider clears auth state even when the logout request fails | ✅ passed | 109 ms |
| `AuthContext` | AuthProvider refreshes the session and retries the request after an expired access token | ✅ passed | 109 ms |
| `AuthContext` | AuthProvider clears auth state when token refresh fails | ✅ passed | 110 ms |
| `AuthContext` | AuthProvider updates the stored auth user when profile data changes | ✅ passed | 108 ms |
| `AuthContext` | AuthProvider registers without creating a persisted session | ✅ passed | 59 ms |
| `AuthContext` | AuthProvider attaches the bearer token to outgoing API requests | ✅ passed | 109 ms |
| `AuthContext` | AuthProvider clears auth state when the API returns 401 | ✅ passed | 108 ms |
| `AuthContext` | AuthProvider resets loading when login fails | ✅ passed | 58 ms |
| `FilterPanel` | FilterPanel forwards location and valid year filter updates | ✅ passed | 24 ms |
| `FilterPanel` | FilterPanel shows the default years as placeholders until selected | ✅ passed | 8 ms |
| `FilterPanel` | FilterPanel accepts only positive four-digit-or-shorter numeric years | ✅ passed | 12 ms |
| `FilterPanel` | FilterPanel clamps manual year entries to the supported bounds on blur | ✅ passed | 7 ms |
| `FilterPanel` | FilterPanel disables increment once the maximum year is reached | ✅ passed | 8 ms |
| `FilterPanel` | FilterPanel increments and decrements year values with the step buttons | ✅ passed | 8 ms |
| `FilterPanel` | FilterPanel activates placeholder years when step buttons are pressed from an empty value | ✅ passed | 8 ms |
| `FilterPanel` | FilterPanel allows entering an end year even before the start year and shows the range warning | ✅ passed | 19 ms |
| `FilterPanel` | FilterPanel resets the filter form | ✅ passed | 13 ms |
| `storiesRemoteSource` | storiesRemoteSource attaches preview text to GeoJSON features when the map endpoint omits it | ✅ passed | 4 ms |
| `storiesRemoteSource` | storiesRemoteSource normalizes the legacy map response shape without an extra enrichment request | ✅ passed | 0 ms |
| `storiesRemoteSource` | storiesRemoteSource passes geocoded location bounds to the map endpoint | ✅ passed | 0 ms |
| `storiesRemoteSource` | storiesRemoteSource passes proximity params to the map endpoint | ✅ passed | 1 ms |
| `storiesRemoteSource` | storiesRemoteSource filters map features by geocoded bounds when the backend ignores bbox params | ✅ passed | 4 ms |
| `storiesRemoteSource` | storiesRemoteSource filters map features by radius when the backend ignores proximity params | ✅ passed | 0 ms |
| `ProfileCompletionScreen` | ProfileCompletionScreen validates required fields before allowing submission | ✅ passed | 48 ms |
| `ProfileCompletionScreen` | ProfileCompletionScreen moves through optional steps one by one with continue | ✅ passed | 36 ms |
| `ProfileCompletionScreen` | ProfileCompletionScreen submits with only required fields when optional steps are left blank | ✅ passed | 48 ms |
| `ProfileCompletionScreen` | ProfileCompletionScreen uploads a selected photo after saving the profile payload | ✅ passed | 147 ms |
| `storyMappers` | story mappers maps the backend story detail payload into the mobile story entity | ✅ passed | 2 ms |
| `storyMappers` | story mappers keeps anonymous fallback when a contributor exists but their public name is hidden | ✅ passed | 1 ms |
| `storyMappers` | story mappers maps normalized anonymous stories with the anonymous contributor label | ✅ passed | 1 ms |
| `storyMappers` | story mappers maps backend comments into the mobile comment shape | ✅ passed | 0 ms |
| `storyMappers` | story mappers maps a GeoJSON feature into the mobile story map pin shape | ✅ passed | 0 ms |
| `storyMappers` | story mappers maps normalized tags and temporal coverage for GeoJSON features | ✅ passed | 0 ms |
| `feedRemoteSource` | feedRemoteSource uses the search endpoint when a text query is provided | ✅ passed | 7 ms |
| `feedRemoteSource` | feedRemoteSource uses the feed endpoint when no text query is provided | ✅ passed | 1 ms |
| `feedRemoteSource` | feedRemoteSource sends bounding box params instead of text location when location was geocoded | ✅ passed | 0 ms |
| `feedRemoteSource` | feedRemoteSource sends proximity params when radius filtering is active | ✅ passed | 0 ms |
| `feedRemoteSource` | feedRemoteSource filters feed results by geocoded bounds when the backend ignores bbox params | ✅ passed | 1 ms |
| `feedRemoteSource` | feedRemoteSource filters feed results by radius when the backend ignores proximity params | ✅ passed | 0 ms |
| `StoryRepository` | StoryRepositoryImpl fetches a story detail record and merges mapped comments | ✅ passed | 1 ms |
| `StoryRepository` | StoryRepositoryImpl returns null when the story is not found | ✅ passed | 0 ms |
| `StoryRepository` | StoryRepositoryImpl deletes a story through the remote source | ✅ passed | 1 ms |
| `StoryRepository` | StoryRepositoryImpl maps a GeoJSON FeatureCollection into mobile story pins | ✅ passed | 0 ms |
| `StoryRepository` | StoryRepositoryImpl returns an empty list when the GeoJSON FeatureCollection is empty | ✅ passed | 1 ms |
| `profileMappers` | profile mappers maps older public profile payloads | ✅ passed | 1 ms |
| `profileMappers` | profile mappers maps normalized public profile payloads without breaking privacy fields | ✅ passed | 1 ms |
| `profileMappers` | profile mappers maps normalized current profile payloads | ✅ passed | 0 ms |
| `profileMappers` | profile mappers merges normalized public summary fields into the current profile | ✅ passed | 0 ms |
| `profileMappers` | profile mappers keeps existing published story count when public summary omits it | ✅ passed | 1 ms |
| `AuthFormCard` | AuthFormCard toggles password visibility on sign in | ✅ passed | 30 ms |
| `AuthFormCard` | AuthFormCard toggles confirm password visibility on registration | ✅ passed | 22 ms |
| `storyService` | storyService delegates getStories to the repository with filters | ✅ passed | 1 ms |
| `storyService` | storyService delegates getMapPins to the repository with filters | ✅ passed | 0 ms |
| `storyService` | storyService delegates deleteStory to the repository | ✅ passed | 1 ms |
| `storyService` | storyService delegates getFeed to the feed service | ✅ passed | 0 ms |
| `geocodingService` | geocodingService geocodes a place name into backend-ready bounds | ✅ passed | 4 ms |
| `geocodingService` | geocodingService returns null when Nominatim has no usable result so callers can fall back to text search | ✅ passed | 0 ms |
| `geocodingService` | geocodingService rejects invalid bounding boxes | ✅ passed | 1 ms |
| `MapRepository` | MapRepositoryImpl returns one marker per story pin without clustering | ✅ passed | 1 ms |
| `FeedCard` | FeedCard renders the story fields and media indicator | ✅ passed | 19 ms |
| `FeedCard` | FeedCard navigates when the card is pressed | ✅ passed | 2 ms |
| `FeedCard` | FeedCard hides the media indicator when the story has no media | ✅ passed | 2 ms |
| `Toast` | Toast shows a success toast | ✅ passed | 16 ms |
| `Toast` | Toast dismisses a toast | ✅ passed | 9 ms |
| `useDebounce` | useDebounce returns the latest value only after the delay elapses | ✅ passed | 12 ms |
| `SearchFiltersContext` | toSearchParams uses text location when geocoding did not return bounds | ✅ passed | 1 ms |
| `SearchFiltersContext` | toSearchParams keeps geocoded bounds with the location label for API normalization | ✅ passed | 0 ms |
| `EmptyState` | EmptyState renders default content | ✅ passed | 11 ms |
| `EmptyState` | EmptyState renders custom content | ✅ passed | 2 ms |
| `EmptyState` | EmptyState triggers action callback | ✅ passed | 3 ms |
| `linking` | linking defines the profile and story route patterns | ✅ passed | 1 ms |
| `linking` | linking builds and parses profile and story paths | ✅ passed | 1 ms |
| `ErrorState` | ErrorState renders default content | ✅ passed | 12 ms |
| `ErrorState` | ErrorState renders custom content | ✅ passed | 1 ms |
| `ErrorState` | ErrorState triggers retry callback | ✅ passed | 3 ms |
| `FilterChips` | FilterChips removes a single active filter chip | ✅ passed | 17 ms |
| `FilterChips` | FilterChips clears all active filters | ✅ passed | 2 ms |
| `NotFoundPage` | NotFoundPage renders default content | ✅ passed | 12 ms |
| `NotFoundPage` | NotFoundPage renders custom content | ✅ passed | 1 ms |
| `NotFoundPage` | NotFoundPage triggers go back callback | ✅ passed | 2 ms |
| `SearchInput` | SearchInput renders the current query and forwards text changes | ✅ passed | 20 ms |
| `SearchInput` | SearchInput runs the explicit search action from the button | ✅ passed | 3 ms |
| `feedService` | feedService delegates getFeed to the repository | ✅ passed | 1 ms |
| `LoadingSkeleton` | LoadingSkeleton renders Skeleton without crashing | ✅ passed | 24 ms |
| `LoadingSkeleton` | LoadingSkeleton renders SkeletonCard without crashing | ✅ passed | 5 ms |
| `LoadingSkeleton` | LoadingSkeleton renders SkeletonPage without crashing | ✅ passed | 10 ms |
| `client` | apiClient returns a helpful error when the transport fails before receiving a response | ✅ passed | 8 ms |
| `Loader` | Loader renders the default loading message | ✅ passed | 17 ms |
| `Loader` | Loader renders a custom message | ✅ passed | 1 ms |

</details>

