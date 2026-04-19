# Mobile Generated Unit Test Reports

_Auto-generated: 2026-04-19 13:55 UTC — [CI run](https://github.com/bounswe/bounswe2026group4/actions/runs/24630699967)_

**[📄 View full HTML report](https://htmlpreview.github.io/?https://raw.githubusercontent.com/wiki/bounswe/bounswe2026group4/Mobile-Generated-Unit-Test-Reports.html)**

---

**✅ All passed** &nbsp;·&nbsp; 124 passed &nbsp;·&nbsp; 0 failed &nbsp;·&nbsp; 0 skipped &nbsp;·&nbsp; 124 total &nbsp;·&nbsp; 20.31 s

<details>
<summary>Full test list</summary>

| Suite | Test | Status | Duration |
|-------|------|--------|----------|
| `RootNavigator` | RootNavigator auth flow shows a message instead of redirecting unauthenticated users for protected screens | ✅ passed | 4.69 s |
| `RootNavigator` | RootNavigator auth flow opens the main pager on the feed tab by default | ✅ passed | 56 ms |
| `RootNavigator` | RootNavigator auth flow shows only the StoryMap brand in the main header | ✅ passed | 57 ms |
| `RootNavigator` | RootNavigator auth flow allows access to protected screens after login and returns to a public route on logout | ✅ passed | 321 ms |
| `RootNavigator` | RootNavigator auth flow automatically signs in after registration and persists the session | ✅ passed | 162 ms |
| `RootNavigator` | RootNavigator auth flow falls back to manual sign-in when auto-login after registration fails | ✅ passed | 203 ms |
| `RootNavigator` | RootNavigator auth flow keeps feed and map search states independent | ✅ passed | 130 ms |
| `RootNavigator` | RootNavigator auth flow opens a protected screen after login and returns with the back button | ✅ passed | 160 ms |
| `RootNavigator` | RootNavigator auth flow returns from story detail to the previous route when back is pressed | ✅ passed | 183 ms |
| `RootNavigator` | RootNavigator auth flow opens a public profile from the contributor name on story detail | ✅ passed | 333 ms |
| `RootNavigator` | RootNavigator auth flow opens the signed-in user profile when the contributor is the current user | ✅ passed | 230 ms |
| `StoryScreen` | StoryScreen renders loading state while fetching the story | ✅ passed | 15 ms |
| `StoryScreen` | StoryScreen renders the full narrative, metadata, media, and comments | ✅ passed | 59 ms |
| `StoryScreen` | StoryScreen opens the contributor profile when the contributor name is pressed | ✅ passed | 52 ms |
| `StoryScreen` | StoryScreen keeps the profile action for anonymous contributors | ✅ passed | 54 ms |
| `StoryScreen` | StoryScreen marks the signed-in user on their own story even if their username is private | ✅ passed | 55 ms |
| `StoryScreen` | StoryScreen uses the contributor public profile to hide private usernames | ✅ passed | 55 ms |
| `StoryScreen` | StoryScreen shows an image fallback message when the media fails to load | ✅ passed | 57 ms |
| `StoryScreen` | StoryScreen toggles likes for authenticated users | ✅ passed | 65 ms |
| `StoryScreen` | StoryScreen prompts unauthenticated users to log in before liking | ✅ passed | 57 ms |
| `StoryScreen` | StoryScreen reverts optimistic likes when the API request fails | ✅ passed | 111 ms |
| `StoryScreen` | StoryScreen renders comments in most recent first order | ✅ passed | 53 ms |
| `StoryScreen` | StoryScreen submits a new comment and shows it at the top | ✅ passed | 113 ms |
| `StoryScreen` | StoryScreen shows delete controls only for the user’s own comments and deletes after confirmation | ✅ passed | 71 ms |
| `StoryScreen` | StoryScreen marks the signed-in user on their own comments even when private | ✅ passed | 53 ms |
| `StoryScreen` | StoryScreen shows the delete story action only to the owner or an admin | ✅ passed | 164 ms |
| `StoryScreen` | StoryScreen confirms and deletes the story for authorized users | ✅ passed | 98 ms |
| `StoryScreen` | StoryScreen shows a meaningful error when story deletion fails | ✅ passed | 58 ms |
| `StoryScreen` | StoryScreen prompts unauthenticated users when they try to comment | ✅ passed | 57 ms |
| `StoryScreen` | StoryScreen renders the 404 state when the story does not exist | ✅ passed | 51 ms |
| `MapScreen` | MapScreen renders the map and fetched markers | ✅ passed | 94 ms |
| `MapScreen` | MapScreen shows the selected marker preview and navigates to story detail | ✅ passed | 59 ms |
| `MapScreen` | MapScreen shows nearby stories when a clustered marker is pressed | ✅ passed | 71 ms |
| `MapScreen` | MapScreen requests scrolling to the preview when a marker is pressed | ✅ passed | 69 ms |
| `MapScreen` | MapScreen refetches markers when filters change | ✅ passed | 76 ms |
| `MapScreen` | MapScreen shows a floating status badge after a search returns results | ✅ passed | 117 ms |
| `MapScreen` | MapScreen fits the map to all matched stories after a search | ✅ passed | 74 ms |
| `MapScreen` | MapScreen shows a no-results badge for a location search | ✅ passed | 83 ms |
| `MapScreen` | MapScreen hides the badge when the active search is cleared | ✅ passed | 136 ms |
| `MapScreen` | MapScreen updates the badge when the visible map area changes | ✅ passed | 66 ms |
| `MapScreen` | MapScreen refetches all markers when a chip filter is removed | ✅ passed | 97 ms |
| `MapScreen` | MapScreen refetches all markers when clear all filters is pressed | ✅ passed | 99 ms |
| `MapScreen` | MapScreen keeps the map visible and shows an error overlay when loading fails | ✅ passed | 59 ms |
| `AuthContext` | AuthProvider restores a persisted session on app launch | ✅ passed | 64 ms |
| `AuthContext` | AuthProvider handles login and logout with persistent storage | ✅ passed | 109 ms |
| `AuthContext` | AuthProvider refreshes the session and retries the request after an expired access token | ✅ passed | 108 ms |
| `AuthContext` | AuthProvider clears auth state when token refresh fails | ✅ passed | 107 ms |
| `AuthContext` | AuthProvider updates the stored auth user when profile data changes | ✅ passed | 108 ms |
| `AuthContext` | AuthProvider registers without creating a persisted session | ✅ passed | 57 ms |
| `AuthContext` | AuthProvider attaches the bearer token to outgoing API requests | ✅ passed | 108 ms |
| `AuthContext` | AuthProvider clears auth state when the API returns 401 | ✅ passed | 110 ms |
| `AuthContext` | AuthProvider resets loading when login fails | ✅ passed | 57 ms |
| `FeedScreen` | FeedScreen shows loading skeletons while fetching | ✅ passed | 59 ms |
| `FeedScreen` | FeedScreen renders story cards after a successful fetch | ✅ passed | 57 ms |
| `FeedScreen` | FeedScreen shows an empty state when no stories are returned | ✅ passed | 52 ms |
| `FeedScreen` | FeedScreen shows a filtered empty state when search is active and no stories match | ✅ passed | 52 ms |
| `FeedScreen` | FeedScreen loads the next page when the list reaches the end | ✅ passed | 69 ms |
| `FeedScreen` | FeedScreen uses Most Recent as the default sort request | ✅ passed | 51 ms |
| `FeedScreen` | FeedScreen updates search query filters after debounce | ✅ passed | 68 ms |
| `FeedScreen` | FeedScreen applies search when the search button is pressed | ✅ passed | 85 ms |
| `FeedScreen` | FeedScreen updates advanced filters in feed requests | ✅ passed | 141 ms |
| `FeedScreen` | FeedScreen closes the filter panel when tapping outside of it | ✅ passed | 59 ms |
| `FeedScreen` | FeedScreen resets only filter fields and preserves the search query | ✅ passed | 150 ms |
| `FeedScreen` | FeedScreen syncs draft filters from incoming initial filters | ✅ passed | 72 ms |
| `FeedScreen` | FeedScreen opens story details when a card is pressed | ✅ passed | 52 ms |
| `userService` | userService fetches the authenticated profile from /users/me/ | ✅ passed | 1 ms |
| `userService` | userService fetches a public profile from /users/:id | ✅ passed | 0 ms |
| `userService` | userService updates the authenticated profile via PATCH /users/me/ | ✅ passed | 1 ms |
| `SubmissionScreen` | SubmissionScreen shows inline validation errors when required fields are missing | ✅ passed | 42 ms |
| `SubmissionScreen` | SubmissionScreen submits the story payload and returns the user to the feed on success | ✅ passed | 81 ms |
| `SubmissionScreen` | SubmissionScreen shows an inline image validation error for oversized uploads | ✅ passed | 63 ms |
| `ProfileScreen` | ProfileScreen renders a loading state while profile data is being fetched | ✅ passed | 23 ms |
| `ProfileScreen` | ProfileScreen renders self profile data with edit controls | ✅ passed | 68 ms |
| `ProfileScreen` | ProfileScreen saves changes in self mode | ✅ passed | 122 ms |
| `ProfileScreen` | ProfileScreen renders a public profile in read-only mode | ✅ passed | 56 ms |
| `ProfileScreen` | ProfileScreen shows anonymous user when the public profile username is hidden | ✅ passed | 55 ms |
| `ProfileScreen` | ProfileScreen shows an error state when profile loading fails | ✅ passed | 55 ms |
| `FilterPanel` | FilterPanel forwards location and valid year filter updates | ✅ passed | 16 ms |
| `FilterPanel` | FilterPanel accepts only positive four-digit-or-shorter numeric years | ✅ passed | 4 ms |
| `FilterPanel` | FilterPanel allows entering an end year even before the start year and shows the range warning | ✅ passed | 10 ms |
| `FilterPanel` | FilterPanel resets the filter form | ✅ passed | 3 ms |
| `StoryRepository` | StoryRepositoryImpl fetches a story detail record and merges mapped comments | ✅ passed | 1 ms |
| `StoryRepository` | StoryRepositoryImpl returns null when the story is not found | ✅ passed | 0 ms |
| `StoryRepository` | StoryRepositoryImpl deletes a story through the remote source | ✅ passed | 0 ms |
| `StoryRepository` | StoryRepositoryImpl falls back to the story feed when the map endpoint returns no pins | ✅ passed | 1 ms |
| `AuthFormCard` | AuthFormCard toggles password visibility on sign in | ✅ passed | 27 ms |
| `AuthFormCard` | AuthFormCard toggles confirm password visibility on registration | ✅ passed | 8 ms |
| `storyService` | storyService delegates getStories to the repository with filters | ✅ passed | 1 ms |
| `storyService` | storyService delegates getMapPins to the repository with filters | ✅ passed | 1 ms |
| `storyService` | storyService delegates deleteStory to the repository | ✅ passed | 0 ms |
| `storyService` | storyService delegates getFeed to the feed service | ✅ passed | 1 ms |
| `storyMappers` | story mappers maps the backend story detail payload into the mobile story entity | ✅ passed | 1 ms |
| `storyMappers` | story mappers maps backend comments into the mobile comment shape | ✅ passed | 0 ms |
| `MapRepository` | MapRepositoryImpl returns one marker per story pin without clustering | ✅ passed | 1 ms |
| `FeedCard` | FeedCard renders the story fields and media indicator | ✅ passed | 18 ms |
| `FeedCard` | FeedCard navigates when the card is pressed | ✅ passed | 3 ms |
| `FeedCard` | FeedCard hides the media indicator when the story has no media | ✅ passed | 2 ms |
| `Toast` | Toast shows a success toast | ✅ passed | 15 ms |
| `Toast` | Toast dismisses a toast | ✅ passed | 5 ms |
| `useDebounce` | useDebounce returns the latest value only after the delay elapses | ✅ passed | 18 ms |
| `feedRemoteSource` | feedRemoteSource uses the search endpoint when a text query is provided | ✅ passed | 3 ms |
| `feedRemoteSource` | feedRemoteSource uses the feed endpoint when no text query is provided | ✅ passed | 0 ms |
| `EmptyState` | EmptyState renders default content | ✅ passed | 17 ms |
| `EmptyState` | EmptyState renders custom content | ✅ passed | 2 ms |
| `EmptyState` | EmptyState triggers action callback | ✅ passed | 3 ms |
| `linking` | linking defines the profile and story route patterns | ✅ passed | 1 ms |
| `linking` | linking builds and parses profile and story paths | ✅ passed | 1 ms |
| `ErrorState` | ErrorState renders default content | ✅ passed | 18 ms |
| `ErrorState` | ErrorState renders custom content | ✅ passed | 1 ms |
| `ErrorState` | ErrorState triggers retry callback | ✅ passed | 3 ms |
| `FilterChips` | FilterChips removes a single active filter chip | ✅ passed | 12 ms |
| `FilterChips` | FilterChips clears all active filters | ✅ passed | 2 ms |
| `NotFoundPage` | NotFoundPage renders default content | ✅ passed | 11 ms |
| `NotFoundPage` | NotFoundPage renders custom content | ✅ passed | 5 ms |
| `NotFoundPage` | NotFoundPage triggers go back callback | ✅ passed | 3 ms |
| `SearchInput` | SearchInput renders the current query and forwards text changes | ✅ passed | 16 ms |
| `SearchInput` | SearchInput runs the explicit search action from the button | ✅ passed | 3 ms |
| `feedService` | feedService delegates getFeed to the repository | ✅ passed | 1 ms |
| `LoadingSkeleton` | LoadingSkeleton renders Skeleton without crashing | ✅ passed | 25 ms |
| `LoadingSkeleton` | LoadingSkeleton renders SkeletonCard without crashing | ✅ passed | 4 ms |
| `LoadingSkeleton` | LoadingSkeleton renders SkeletonPage without crashing | ✅ passed | 15 ms |
| `client` | apiClient returns a helpful error when the transport fails before receiving a response | ✅ passed | 8 ms |
| `Loader` | Loader renders the default loading message | ✅ passed | 17 ms |
| `Loader` | Loader renders a custom message | ✅ passed | 3 ms |

</details>

