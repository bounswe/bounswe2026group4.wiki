# Mobile Generated Unit Test Reports

_Auto-generated: 2026-04-11 17:00 UTC — CI run_

**[📄 View full HTML report](https://htmlpreview.github.io/?https://raw.githubusercontent.com/wiki/bounswe/bounswe2026group4/Mobile-Generated-Unit-Test-Reports.html)**

---

**❌ 3 failed** &nbsp;·&nbsp; 108 passed &nbsp;·&nbsp; 3 failed &nbsp;·&nbsp; 0 skipped &nbsp;·&nbsp; 111 total &nbsp;·&nbsp; 867.53 s

<details>
<summary>Full test list</summary>

| Suite | Test | Status | Duration |
|-------|------|--------|----------|
| `StoryScreen` | StoryScreen renders loading state while fetching the story | ✅ passed | 22.80 s |
| `StoryScreen` | StoryScreen renders the full narrative, metadata, media, and comments | ❌ failed | 45.78 s |
| `StoryScreen` | StoryScreen opens the contributor profile when the contributor name is pressed | ✅ passed | 59 ms |
| `StoryScreen` | StoryScreen shows an image fallback message when the media fails to load | ✅ passed | 72 ms |
| `StoryScreen` | StoryScreen toggles likes for authenticated users | ✅ passed | 1.27 s |
| `StoryScreen` | StoryScreen prompts unauthenticated users to log in before liking | ✅ passed | 67 ms |
| `StoryScreen` | StoryScreen reverts optimistic likes when the API request fails | ✅ passed | 119 ms |
| `StoryScreen` | StoryScreen renders comments in most recent first order | ✅ passed | 58 ms |
| `StoryScreen` | StoryScreen submits a new comment and shows it at the top | ✅ passed | 133 ms |
| `StoryScreen` | StoryScreen shows delete controls only for the user’s own comments and deletes after confirmation | ✅ passed | 114 ms |
| `StoryScreen` | StoryScreen shows the delete story action only to the owner or an admin | ✅ passed | 200 ms |
| `StoryScreen` | StoryScreen confirms and deletes the story for authorized users | ✅ passed | 1.76 s |
| `StoryScreen` | StoryScreen shows a meaningful error when story deletion fails | ✅ passed | 63 ms |
| `StoryScreen` | StoryScreen prompts unauthenticated users when they try to comment | ✅ passed | 75 ms |
| `StoryScreen` | StoryScreen renders the 404 state when the story does not exist | ✅ passed | 54 ms |
| `RootNavigator` | RootNavigator auth flow shows a message instead of redirecting unauthenticated users for protected screens | ❌ failed | 46.33 s |
| `RootNavigator` | RootNavigator auth flow opens the main pager on the feed tab by default | ❌ failed | 1.15 s |
| `RootNavigator` | RootNavigator auth flow shows only the StoryMap brand in the main header | ✅ passed | 88 ms |
| `RootNavigator` | RootNavigator auth flow allows access to protected screens after login and returns to a public route on logout | ✅ passed | 1.39 s |
| `RootNavigator` | RootNavigator auth flow keeps feed and map search states independent | ✅ passed | 180 ms |
| `RootNavigator` | RootNavigator auth flow opens a protected screen after login and returns with the back button | ✅ passed | 261 ms |
| `RootNavigator` | RootNavigator auth flow returns from story detail to the previous route when back is pressed | ✅ passed | 213 ms |
| `RootNavigator` | RootNavigator auth flow opens a public profile from the contributor name on story detail | ✅ passed | 414 ms |
| `RootNavigator` | RootNavigator auth flow opens the signed-in user profile when the contributor is the current user | ✅ passed | 265 ms |
| `AuthContext` | AuthProvider restores a persisted session on app launch | ✅ passed | 1.52 s |
| `AuthContext` | AuthProvider handles login and logout with persistent storage | ✅ passed | 123 ms |
| `AuthContext` | AuthProvider refreshes the session and retries the request after an expired access token | ✅ passed | 120 ms |
| `AuthContext` | AuthProvider clears auth state when token refresh fails | ✅ passed | 121 ms |
| `AuthContext` | AuthProvider updates the stored auth user when profile data changes | ✅ passed | 117 ms |
| `AuthContext` | AuthProvider registers without creating a persisted session | ✅ passed | 67 ms |
| `AuthContext` | AuthProvider attaches the bearer token to outgoing API requests | ✅ passed | 110 ms |
| `AuthContext` | AuthProvider clears auth state when the API returns 401 | ✅ passed | 116 ms |
| `AuthContext` | AuthProvider resets loading when login fails | ✅ passed | 60 ms |
| `FeedScreen` | FeedScreen shows loading skeletons while fetching | ✅ passed | 4.63 s |
| `FeedScreen` | FeedScreen renders story cards after a successful fetch | ✅ passed | 408 ms |
| `FeedScreen` | FeedScreen shows an empty state when no stories are returned | ✅ passed | 56 ms |
| `FeedScreen` | FeedScreen shows a filtered empty state when search is active and no stories match | ✅ passed | 55 ms |
| `FeedScreen` | FeedScreen loads the next page when the list reaches the end | ✅ passed | 74 ms |
| `FeedScreen` | FeedScreen uses Most Recent as the default sort request | ✅ passed | 55 ms |
| `FeedScreen` | FeedScreen updates search query filters after debounce | ✅ passed | 94 ms |
| `FeedScreen` | FeedScreen applies search when the search button is pressed | ✅ passed | 94 ms |
| `FeedScreen` | FeedScreen updates advanced filters in feed requests | ✅ passed | 175 ms |
| `FeedScreen` | FeedScreen closes the filter panel when tapping outside of it | ✅ passed | 75 ms |
| `FeedScreen` | FeedScreen resets only filter fields and preserves the search query | ✅ passed | 197 ms |
| `FeedScreen` | FeedScreen syncs draft filters from incoming initial filters | ✅ passed | 105 ms |
| `FeedScreen` | FeedScreen opens story details when a card is pressed | ✅ passed | 56 ms |
| `MapScreen` | MapScreen renders the map and fetched markers | ✅ passed | 4.47 s |
| `MapScreen` | MapScreen shows the selected marker preview and navigates to story detail | ✅ passed | 65 ms |
| `MapScreen` | MapScreen shows nearby stories when a clustered marker is pressed | ✅ passed | 79 ms |
| `MapScreen` | MapScreen requests scrolling to the preview when a marker is pressed | ✅ passed | 73 ms |
| `MapScreen` | MapScreen refetches markers when filters change | ✅ passed | 92 ms |
| `MapScreen` | MapScreen refetches all markers when a chip filter is removed | ✅ passed | 137 ms |
| `MapScreen` | MapScreen refetches all markers when clear all filters is pressed | ✅ passed | 146 ms |
| `MapScreen` | MapScreen keeps the map visible and shows an error overlay when loading fails | ✅ passed | 68 ms |
| `userService` | userService fetches the authenticated profile from /users/me/ | ✅ passed | 3 ms |
| `userService` | userService fetches a public profile from /users/:id | ✅ passed | 1 ms |
| `userService` | userService updates the authenticated profile via PATCH /users/me/ | ✅ passed | 2 ms |
| `SubmissionScreen` | SubmissionScreen shows inline validation errors when required fields are missing | ✅ passed | 2.40 s |
| `SubmissionScreen` | SubmissionScreen submits the story payload and returns the user to the feed on success | ✅ passed | 125 ms |
| `SubmissionScreen` | SubmissionScreen shows an inline image validation error for oversized uploads | ✅ passed | 384 ms |
| `FilterPanel` | FilterPanel forwards location and valid year filter updates | ✅ passed | 2.80 s |
| `FilterPanel` | FilterPanel accepts only positive four-digit-or-shorter numeric years | ✅ passed | 11 ms |
| `FilterPanel` | FilterPanel allows entering an end year even before the start year and shows the range warning | ✅ passed | 14 ms |
| `FilterPanel` | FilterPanel resets the filter form | ✅ passed | 4 ms |
| `ProfileScreen` | ProfileScreen renders a loading state while profile data is being fetched | ✅ passed | 2.27 s |
| `ProfileScreen` | ProfileScreen renders self profile data with edit controls | ✅ passed | 1.66 s |
| `ProfileScreen` | ProfileScreen saves changes in self mode | ✅ passed | 147 ms |
| `ProfileScreen` | ProfileScreen renders a public profile in read-only mode | ✅ passed | 58 ms |
| `ProfileScreen` | ProfileScreen shows an error state when profile loading fails | ✅ passed | 59 ms |
| `StoryRepository` | StoryRepositoryImpl fetches a story detail record and merges mapped comments | ✅ passed | 5 ms |
| `StoryRepository` | StoryRepositoryImpl returns null when the story is not found | ✅ passed | 12 ms |
| `StoryRepository` | StoryRepositoryImpl deletes a story through the remote source | ✅ passed | 1 ms |
| `AuthFormCard` | AuthFormCard toggles password visibility on sign in | ✅ passed | 2.50 s |
| `AuthFormCard` | AuthFormCard toggles confirm password visibility on registration | ✅ passed | 15 ms |
| `storyService` | storyService delegates getStories to the repository with filters | ✅ passed | 2 ms |
| `storyService` | storyService delegates getMapPins to the repository with filters | ✅ passed | 1 ms |
| `storyService` | storyService delegates deleteStory to the repository | ✅ passed | 0 ms |
| `storyService` | storyService delegates getFeed to the feed service | ✅ passed | 0 ms |
| `storyMappers` | story mappers maps the backend story detail payload into the mobile story entity | ✅ passed | 2 ms |
| `storyMappers` | story mappers maps backend comments into the mobile comment shape | ✅ passed | 0 ms |
| `MapRepository` | MapRepositoryImpl returns one marker per story pin without clustering | ✅ passed | 2 ms |
| `FeedCard` | FeedCard renders the story fields and media indicator | ✅ passed | 2.29 s |
| `FeedCard` | FeedCard navigates when the card is pressed | ✅ passed | 20 ms |
| `FeedCard` | FeedCard hides the media indicator when the story has no media | ✅ passed | 5 ms |
| `Toast` | Toast shows a success toast | ✅ passed | 2.11 s |
| `Toast` | Toast dismisses a toast | ✅ passed | 14 ms |
| `useDebounce` | useDebounce returns the latest value only after the delay elapses | ✅ passed | 1.34 s |
| `feedRemoteSource` | feedRemoteSource uses the search endpoint when a text query is provided | ✅ passed | 316 ms |
| `feedRemoteSource` | feedRemoteSource uses the feed endpoint when no text query is provided | ✅ passed | 2 ms |
| `EmptyState` | EmptyState renders default content | ✅ passed | 1.99 s |
| `EmptyState` | EmptyState renders custom content | ✅ passed | 4 ms |
| `EmptyState` | EmptyState triggers action callback | ✅ passed | 92 ms |
| `linking` | linking defines the profile and story route patterns | ✅ passed | 1 ms |
| `linking` | linking builds and parses profile and story paths | ✅ passed | 1 ms |
| `ErrorState` | ErrorState renders default content | ✅ passed | 1.94 s |
| `ErrorState` | ErrorState renders custom content | ✅ passed | 4 ms |
| `ErrorState` | ErrorState triggers retry callback | ✅ passed | 121 ms |
| `FilterChips` | FilterChips removes a single active filter chip | ✅ passed | 2.05 s |
| `FilterChips` | FilterChips clears all active filters | ✅ passed | 9 ms |
| `NotFoundPage` | NotFoundPage renders default content | ✅ passed | 1.51 s |
| `NotFoundPage` | NotFoundPage renders custom content | ✅ passed | 5 ms |
| `NotFoundPage` | NotFoundPage triggers go back callback | ✅ passed | 89 ms |
| `SearchInput` | SearchInput renders the current query and forwards text changes | ✅ passed | 2.17 s |
| `SearchInput` | SearchInput runs the explicit search action from the button | ✅ passed | 189 ms |
| `feedService` | feedService delegates getFeed to the repository | ✅ passed | 2 ms |
| `LoadingSkeleton` | LoadingSkeleton renders Skeleton without crashing | ✅ passed | 2.65 s |
| `LoadingSkeleton` | LoadingSkeleton renders SkeletonCard without crashing | ✅ passed | 13 ms |
| `LoadingSkeleton` | LoadingSkeleton renders SkeletonPage without crashing | ✅ passed | 29 ms |
| `client` | apiClient returns a helpful error when the transport fails before receiving a response | ✅ passed | 29 ms |
| `Loader` | Loader renders the default loading message | ✅ passed | 1.47 s |
| `Loader` | Loader renders a custom message | ✅ passed | 2 ms |

</details>

