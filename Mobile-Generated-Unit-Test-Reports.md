# Mobile Generated Unit Test Reports

_Auto-generated: 2026-05-12 15:16 UTC — [CI run](https://github.com/bounswe/bounswe2026group4/actions/runs/25743537248)_

**[📄 View full HTML report](https://htmlpreview.github.io/?https://raw.githubusercontent.com/wiki/bounswe/bounswe2026group4/Mobile-Generated-Unit-Test-Reports.html)**

---

**✅ All passed** &nbsp;·&nbsp; 416 passed &nbsp;·&nbsp; 0 failed &nbsp;·&nbsp; 0 skipped &nbsp;·&nbsp; 416 total &nbsp;·&nbsp; 57.93 s

<details>
<summary>Full test list</summary>

| Suite | Test | Status | Duration |
|-------|------|--------|----------|
| `RootNavigator` | RootNavigator auth flow shows a message instead of redirecting unauthenticated users for protected screens | ✅ passed | 5.13 s |
| `RootNavigator` | RootNavigator auth flow opens the main pager on the feed tab by default | ✅ passed | 79 ms |
| `RootNavigator` | RootNavigator auth flow opens the timeline tab on the first press even when stale pager momentum fires | ✅ passed | 166 ms |
| `RootNavigator` | RootNavigator auth flow keeps pull-to-refresh available away from the map and suppresses it during map gestures | ✅ passed | 290 ms |
| `RootNavigator` | RootNavigator auth flow shows only the StoryMap brand in the main header | ✅ passed | 74 ms |
| `RootNavigator` | RootNavigator auth flow uses the StoryMap brand as a home button to return to feed | ✅ passed | 121 ms |
| `RootNavigator` | RootNavigator auth flow allows access to protected screens after login and returns to a public route on logout | ✅ passed | 409 ms |
| `RootNavigator` | RootNavigator auth flow shows notification entry point for authenticated users and opens notifications | ✅ passed | 166 ms |
| `RootNavigator` | RootNavigator auth flow opens email verification after registration and does not persist a session yet | ✅ passed | 132 ms |
| `RootNavigator` | RootNavigator auth flow opens profile completion after email verification auto-login succeeds | ✅ passed | 225 ms |
| `RootNavigator` | RootNavigator auth flow returns to the feed after profile completion is submitted | ✅ passed | 361 ms |
| `RootNavigator` | RootNavigator auth flow falls back to login after email verification when auto-login fails | ✅ passed | 301 ms |
| `RootNavigator` | RootNavigator auth flow does not attempt auto-login before email verification | ✅ passed | 150 ms |
| `RootNavigator` | RootNavigator auth flow persists search and filter state between feed, timeline, and map views | ✅ passed | 864 ms |
| `RootNavigator` | RootNavigator auth flow clears the timeline-only image filter when navigating to feed or map | ✅ passed | 210 ms |
| `RootNavigator` | RootNavigator auth flow keeps the timeline tab active when filters are applied there | ✅ passed | 705 ms |
| `RootNavigator` | RootNavigator auth flow keeps the timeline tab active when a proximity filter is applied there | ✅ passed | 186 ms |
| `RootNavigator` | RootNavigator auth flow keeps the feed tab active when a proximity filter is applied there | ✅ passed | 175 ms |
| `RootNavigator` | RootNavigator auth flow keeps the timeline tab active when an existing filter is removed after a stale pager drag | ✅ passed | 733 ms |
| `RootNavigator` | RootNavigator auth flow opens a story from the timeline and returns to the timeline | ✅ passed | 249 ms |
| `RootNavigator` | RootNavigator auth flow opens a 500 m nearby timeline from a map pin and navigates to story detail | ✅ passed | 243 ms |
| `RootNavigator` | RootNavigator auth flow uses the current location when a map pin timeline 500 m proximity filter is applied | ✅ passed | 242 ms |
| `RootNavigator` | RootNavigator auth flow shows an empty state for a map pin nearby timeline with no stories | ✅ passed | 176 ms |
| `RootNavigator` | RootNavigator auth flow opens a protected screen after login and returns with the back button | ✅ passed | 172 ms |
| `RootNavigator` | RootNavigator auth flow returns from story detail to the previous route when back is pressed | ✅ passed | 202 ms |
| `RootNavigator` | RootNavigator auth flow keeps the selected feed sort after returning from story detail | ✅ passed | 199 ms |
| `RootNavigator` | RootNavigator auth flow opens a public profile from the contributor name on story detail | ✅ passed | 623 ms |
| `RootNavigator` | RootNavigator auth flow opens story detail from a public profile published story card | ✅ passed | 229 ms |
| `RootNavigator` | RootNavigator auth flow opens the signed-in user profile when the contributor is the current user | ✅ passed | 267 ms |
| `ProfileScreen` | ProfileScreen renders a loading state while profile data is being fetched | ✅ passed | 25 ms |
| `ProfileScreen` | ProfileScreen opens the edit profile form with photo actions and privacy toggles | ✅ passed | 97 ms |
| `ProfileScreen` | ProfileScreen shows the saved full name on the profile header when available | ✅ passed | 60 ms |
| `ProfileScreen` | ProfileScreen shows the saved birth date on the signed-in user profile | ✅ passed | 58 ms |
| `ProfileScreen` | ProfileScreen renders points and earned badges with a badge detail modal | ✅ passed | 73 ms |
| `ProfileScreen` | ProfileScreen shows points and the badge empty state on public profiles | ✅ passed | 63 ms |
| `ProfileScreen` | ProfileScreen shows a loading state while badges are being fetched | ✅ passed | 58 ms |
| `ProfileScreen` | ProfileScreen keeps profile points visible and shows a badge error when badge loading fails | ✅ passed | 58 ms |
| `ProfileScreen` | ProfileScreen renders saved stories on the signed-in user profile | ✅ passed | 78 ms |
| `ProfileScreen` | ProfileScreen scrolls to the saved stories section when the saved stat is pressed | ✅ passed | 75 ms |
| `ProfileScreen` | ProfileScreen opens a saved story from the profile saved list | ✅ passed | 118 ms |
| `ProfileScreen` | ProfileScreen renders published stories on the signed-in user profile and opens one | ✅ passed | 59 ms |
| `ProfileScreen` | ProfileScreen removes a saved story with an optimistic update and confirmation toast | ✅ passed | 170 ms |
| `ProfileScreen` | ProfileScreen restores a saved story when removing the bookmark fails | ✅ passed | 177 ms |
| `ProfileScreen` | ProfileScreen shows the saved stories empty state and browse action | ✅ passed | 116 ms |
| `ProfileScreen` | ProfileScreen loads more saved stories when more bookmark pages exist | ✅ passed | 171 ms |
| `ProfileScreen` | ProfileScreen falls back to the public birth year on the signed-in user profile when the full date is unavailable | ✅ passed | 57 ms |
| `ProfileScreen` | ProfileScreen shows a photo preview after selecting a valid image and can remove it before saving | ✅ passed | 112 ms |
| `ProfileScreen` | ProfileScreen validates selected photo type and size before save | ✅ passed | 201 ms |
| `ProfileScreen` | ProfileScreen validates bio length and birth date range before saving | ✅ passed | 96 ms |
| `ProfileScreen` | ProfileScreen saves profile changes, uploads the photo, and updates auth user state | ✅ passed | 256 ms |
| `ProfileScreen` | ProfileScreen renders public profile fields returned by the API and falls back to anonymous user when username is hidden | ✅ passed | 119 ms |
| `ProfileScreen` | ProfileScreen renders published stories on a public profile and opens a story | ✅ passed | 59 ms |
| `ProfileScreen` | ProfileScreen collapses long public profile story lists behind show more and show less controls | ✅ passed | 84 ms |
| `ProfileScreen` | ProfileScreen shows the public profile published stories empty state | ✅ passed | 57 ms |
| `ProfileScreen` | ProfileScreen loads more public profile stories when additional pages exist | ✅ passed | 114 ms |
| `ProfileScreen` | ProfileScreen shows a graceful public stories error without hiding profile details | ✅ passed | 58 ms |
| `ProfileScreen` | ProfileScreen ignores stale public story responses after switching profiles | ✅ passed | 113 ms |
| `ProfileScreen` | ProfileScreen does not render a follow button on the user own profile | ✅ passed | 56 ms |
| `ProfileScreen` | ProfileScreen renders authenticated not-following state and optimistically follows | ✅ passed | 62 ms |
| `ProfileScreen` | ProfileScreen shows a ban action to admins on public profiles and confirms before banning | ✅ passed | 117 ms |
| `ProfileScreen` | ProfileScreen keeps the following state after leaving and returning when the profile response omits it | ✅ passed | 127 ms |
| `ProfileScreen` | ProfileScreen infers following state from followers when the profile response omits it | ✅ passed | 57 ms |
| `ProfileScreen` | ProfileScreen renders authenticated following state and rolls back when unfollow fails | ✅ passed | 115 ms |
| `ProfileScreen` | ProfileScreen renders unauthenticated follow state as a login prompt | ✅ passed | 58 ms |
| `ProfileScreen` | ProfileScreen opens followers list and navigates from a list entry | ✅ passed | 127 ms |
| `ProfileScreen` | ProfileScreen does not navigate when a follower row is dragged like a scroll gesture | ✅ passed | 118 ms |
| `ProfileScreen` | ProfileScreen shows the signed-in follower with the local username and You label when public username is hidden | ✅ passed | 74 ms |
| `ProfileScreen` | ProfileScreen shows the bio privacy pending note in the edit form | ✅ passed | 73 ms |
| `ProfileScreen` | ProfileScreen shows an error state when profile loading fails | ✅ passed | 55 ms |
| `ProfileScreen` | ProfileScreen renders delete account action and requires password before deletion | ✅ passed | 78 ms |
| `ProfileScreen` | ProfileScreen sends a password reset link from the signed-in profile | ✅ passed | 67 ms |
| `ProfileScreen` | ProfileScreen can dismiss the delete account modal without triggering deletion | ✅ passed | 73 ms |
| `MapScreen` | MapScreen renders the map and fetched markers | ✅ passed | 101 ms |
| `MapScreen` | MapScreen does not repeat active filters above the map | ✅ passed | 18 ms |
| `MapScreen` | MapScreen clusters nearby pins while zoomed out and separates them after zooming in | ✅ passed | 77 ms |
| `MapScreen` | MapScreen keeps zooming a selected cluster when stories have different coordinates | ✅ passed | 99 ms |
| `MapScreen` | MapScreen splits a backend grouped marker into story pins as the user keeps zooming | ✅ passed | 92 ms |
| `MapScreen` | MapScreen shows the selected marker preview and navigates to story detail | ✅ passed | 74 ms |
| `MapScreen` | MapScreen offers a timeline action for a selected marker | ✅ passed | 68 ms |
| `MapScreen` | MapScreen highlights the active map pin distance filter until the filter is removed | ✅ passed | 69 ms |
| `MapScreen` | MapScreen shows separate pins for the timeline filter and current selected story | ✅ passed | 72 ms |
| `MapScreen` | MapScreen hides the selected marker preview when the same marker is pressed again | ✅ passed | 75 ms |
| `MapScreen` | MapScreen keeps manual map panning available after a marker is selected | ✅ passed | 79 ms |
| `MapScreen` | MapScreen keeps a selected red story pin fixed when zooming out into nearby stories | ✅ passed | 79 ms |
| `MapScreen` | MapScreen shows nearby stories when a clustered marker is pressed | ✅ passed | 76 ms |
| `MapScreen` | MapScreen does not offer a group timeline action for a selected grouped marker | ✅ passed | 74 ms |
| `MapScreen` | MapScreen offers story-specific timeline actions inside a clustered marker | ✅ passed | 74 ms |
| `MapScreen` | MapScreen shows a red story pin apart from cluster pins when zoomed out | ✅ passed | 59 ms |
| `MapScreen` | MapScreen keeps the red story pin out of grouping after zoom changes | ✅ passed | 78 ms |
| `MapScreen` | MapScreen falls back to the story title when highlighting a map-pin timeline filter | ✅ passed | 59 ms |
| `MapScreen` | MapScreen switches the red marker to the story selected from a clustered marker timeline action | ✅ passed | 73 ms |
| `MapScreen` | MapScreen does not highlight a client-side group timeline coordinate after group timelines are removed | ✅ passed | 59 ms |
| `MapScreen` | MapScreen requests scrolling to the preview when a marker is pressed | ✅ passed | 227 ms |
| `MapScreen` | MapScreen refetches markers when filters change | ✅ passed | 83 ms |
| `MapScreen` | MapScreen shows a floating status badge after a search returns results | ✅ passed | 119 ms |
| `MapScreen` | MapScreen fits the map to all matched stories after a search | ✅ passed | 92 ms |
| `MapScreen` | MapScreen zooms to selected location bounds when a location filter returns stories | ✅ passed | 705 ms |
| `MapScreen` | MapScreen zooms to selected location bounds when a location filter has no stories | ✅ passed | 714 ms |
| `MapScreen` | MapScreen re-zooms to the selected location when the same location filter is applied again | ✅ passed | 800 ms |
| `MapScreen` | MapScreen keeps a manually adjusted map view when markers refresh in the same context | ✅ passed | 67 ms |
| `MapScreen` | MapScreen ignores stale marker responses after a newer filter request completes | ✅ passed | 87 ms |
| `MapScreen` | MapScreen keeps unapplied location filters disabled when the place cannot be found | ✅ passed | 600 ms |
| `MapScreen` | MapScreen does not apply placeholder year filters when submitted unchanged | ✅ passed | 90 ms |
| `MapScreen` | MapScreen hides the badge when the active search is cleared | ✅ passed | 136 ms |
| `MapScreen` | MapScreen updates the badge when the visible map area changes | ✅ passed | 65 ms |
| `MapScreen` | MapScreen shows the user location marker when proximity filters are active | ✅ passed | 57 ms |
| `MapScreen` | MapScreen hides the user location marker when proximity filter is anywhere even if old coordinates remain | ✅ passed | 59 ms |
| `MapScreen` | MapScreen does not show the blue current-location marker for map-pin proximity filters | ✅ passed | 58 ms |
| `MapScreen` | MapScreen does not auto-zoom the map when a map-pin timeline filter is active | ✅ passed | 58 ms |
| `MapScreen` | MapScreen refetches all markers when a chip filter is removed | ✅ passed | 681 ms |
| `MapScreen` | MapScreen refetches all markers when clear all filters is pressed | ✅ passed | 675 ms |
| `MapScreen` | MapScreen keeps the map visible and shows an error overlay when loading fails | ✅ passed | 68 ms |
| `StoryScreen` | StoryScreen renders loading state while fetching the story | ✅ passed | 9 ms |
| `StoryScreen` | StoryScreen renders the full narrative, metadata, media, and comments | ✅ passed | 75 ms |
| `StoryScreen` | StoryScreen keeps the story detail map marker unlabeled | ✅ passed | 56 ms |
| `StoryScreen` | StoryScreen renders audio and video media on story detail | ✅ passed | 56 ms |
| `StoryScreen` | StoryScreen opens the contributor profile when the contributor name is pressed | ✅ passed | 56 ms |
| `StoryScreen` | StoryScreen opens a tag from story detail | ✅ passed | 54 ms |
| `StoryScreen` | StoryScreen shows the contributor profile photo when public profile metadata includes one | ✅ passed | 55 ms |
| `StoryScreen` | StoryScreen keeps the profile action for anonymous contributor fallbacks | ✅ passed | 55 ms |
| `StoryScreen` | StoryScreen shows deleted user when the story belongs to a deleted account | ✅ passed | 55 ms |
| `StoryScreen` | StoryScreen uses backend temporal coverage metadata when present | ✅ passed | 56 ms |
| `StoryScreen` | StoryScreen shows anonymous contributor label for anonymous stories without profile action | ✅ passed | 54 ms |
| `StoryScreen` | StoryScreen renders safely without optional media and tags | ✅ passed | 55 ms |
| `StoryScreen` | StoryScreen shows deleted account for anonymized comments from deleted users | ✅ passed | 55 ms |
| `StoryScreen` | StoryScreen marks the signed-in user on their own story even if their username is private | ✅ passed | 54 ms |
| `StoryScreen` | StoryScreen uses the contributor public profile to hide private usernames | ✅ passed | 59 ms |
| `StoryScreen` | StoryScreen shows an image fallback message when the media fails to load | ✅ passed | 68 ms |
| `StoryScreen` | StoryScreen toggles likes for authenticated users | ✅ passed | 88 ms |
| `StoryScreen` | StoryScreen prompts unauthenticated users to log in before liking | ✅ passed | 67 ms |
| `StoryScreen` | StoryScreen reverts optimistic likes when the API request fails | ✅ passed | 119 ms |
| `StoryScreen` | StoryScreen bookmarks stories for authenticated users with an optimistic update | ✅ passed | 81 ms |
| `StoryScreen` | StoryScreen removes bookmarks for authenticated users with an optimistic update | ✅ passed | 85 ms |
| `StoryScreen` | StoryScreen prompts unauthenticated users to log in before bookmarking | ✅ passed | 66 ms |
| `StoryScreen` | StoryScreen reverts optimistic bookmarks when the API request fails | ✅ passed | 122 ms |
| `StoryScreen` | StoryScreen renders comments in most recent first order | ✅ passed | 55 ms |
| `StoryScreen` | StoryScreen submits a new comment and shows it at the top | ✅ passed | 132 ms |
| `StoryScreen` | StoryScreen opens the story report sheet, requires a reason, submits, and shows a success toast | ✅ passed | 141 ms |
| `StoryScreen` | StoryScreen closes the report sheet without submitting | ✅ passed | 88 ms |
| `StoryScreen` | StoryScreen submits comment reports with optional details for the other reason | ✅ passed | 112 ms |
| `StoryScreen` | StoryScreen shows duplicate report errors inside the report sheet | ✅ passed | 139 ms |
| `StoryScreen` | StoryScreen shows delete controls only for the user’s own comments and deletes after confirmation | ✅ passed | 93 ms |
| `StoryScreen` | StoryScreen lets admins delete comments written by other users | ✅ passed | 83 ms |
| `StoryScreen` | StoryScreen scrolls to the comments section when a focused comment is provided | ✅ passed | 118 ms |
| `StoryScreen` | StoryScreen marks the signed-in user on their own comments even when private | ✅ passed | 54 ms |
| `StoryScreen` | StoryScreen shows the delete story action only to the owner or an admin | ✅ passed | 185 ms |
| `StoryScreen` | StoryScreen does not show the report story action to the story owner | ✅ passed | 54 ms |
| `StoryScreen` | StoryScreen confirms and deletes the story for authorized users | ✅ passed | 57 ms |
| `StoryScreen` | StoryScreen shows a meaningful error when story deletion fails | ✅ passed | 70 ms |
| `StoryScreen` | StoryScreen collapses long narratives and expands them on request | ✅ passed | 84 ms |
| `StoryScreen` | StoryScreen prompts unauthenticated users when they try to comment | ✅ passed | 66 ms |
| `StoryScreen` | StoryScreen prompts unauthenticated users when they try to report | ✅ passed | 70 ms |
| `StoryScreen` | StoryScreen renders the 404 state when the story does not exist | ✅ passed | 53 ms |
| `SubmissionScreen` | SubmissionScreen shows inline validation errors when required fields are missing | ✅ passed | 67 ms |
| `SubmissionScreen` | SubmissionScreen renders compact time type options without horizontal scrolling | ✅ passed | 32 ms |
| `SubmissionScreen` | SubmissionScreen marks blank required inputs with red outer borders | ✅ passed | 51 ms |
| `SubmissionScreen` | SubmissionScreen scrolls to the topmost missing required field on failed submit | ✅ passed | 55 ms |
| `SubmissionScreen` | SubmissionScreen scrolls to the year field when only year is missing | ✅ passed | 86 ms |
| `SubmissionScreen` | SubmissionScreen caps future year input values at 2026 | ✅ passed | 94 ms |
| `SubmissionScreen` | SubmissionScreen submits the story payload and returns the user to the feed on success | ✅ passed | 204 ms |
| `SubmissionScreen` | SubmissionScreen opens a searchable tag picker and selects suggested tags | ✅ passed | 84 ms |
| `SubmissionScreen` | SubmissionScreen offers to create a slugged tag from the tag picker search | ✅ passed | 52 ms |
| `SubmissionScreen` | SubmissionScreen scrolls the tag picker into view when the search input is focused | ✅ passed | 32 ms |
| `SubmissionScreen` | SubmissionScreen submits specific date stories with optional time and EDTF temporal coverage | ✅ passed | 64 ms |
| `SubmissionScreen` | SubmissionScreen validates specific date and optional time inputs | ✅ passed | 59 ms |
| `SubmissionScreen` | SubmissionScreen marks both year range inputs when start year is not earlier than end year | ✅ passed | 56 ms |
| `SubmissionScreen` | SubmissionScreen debounces story location search API calls by 300ms | ✅ passed | 18 ms |
| `SubmissionScreen` | SubmissionScreen updates submission coordinates and map marker when a location suggestion is selected | ✅ passed | 47 ms |
| `SubmissionScreen` | SubmissionScreen shows suggestions again when a selected location query is focused | ✅ passed | 48 ms |
| `SubmissionScreen` | SubmissionScreen shows a graceful no results state for location autocomplete | ✅ passed | 29 ms |
| `SubmissionScreen` | SubmissionScreen handles location search errors while leaving manual map picking usable | ✅ passed | 88 ms |
| `SubmissionScreen` | SubmissionScreen shows an inline image validation error for oversized uploads | ✅ passed | 74 ms |
| `SubmissionScreen` | SubmissionScreen accepts audio and video files with previews and submits them together | ✅ passed | 226 ms |
| `SubmissionScreen` | SubmissionScreen shows inline validation errors for invalid audio and oversized video files | ✅ passed | 128 ms |
| `SubmissionScreen` | SubmissionScreen lets the contributor visibility toggle submit anonymous stories | ✅ passed | 95 ms |
| `FeedScreen` | FeedScreen shows loading skeletons while fetching | ✅ passed | 68 ms |
| `FeedScreen` | FeedScreen renders story cards after a successful fetch | ✅ passed | 64 ms |
| `FeedScreen` | FeedScreen opens a tag from a feed card | ✅ passed | 55 ms |
| `FeedScreen` | FeedScreen keeps sort controls visible when search controls are disabled | ✅ passed | 55 ms |
| `FeedScreen` | FeedScreen shows an empty state when no stories are returned | ✅ passed | 53 ms |
| `FeedScreen` | FeedScreen shows a filtered empty state when search is active and no stories match | ✅ passed | 52 ms |
| `FeedScreen` | FeedScreen loads the next page when the list reaches the end | ✅ passed | 74 ms |
| `FeedScreen` | FeedScreen uses Most Recent as the default sort request | ✅ passed | 53 ms |
| `FeedScreen` | FeedScreen uses the provided initial sort for the first feed request | ✅ passed | 54 ms |
| `FeedScreen` | FeedScreen switches to Most Popular and persists the selected sort in state | ✅ passed | 82 ms |
| `FeedScreen` | FeedScreen applies story interaction updates to visible feed cards | ✅ passed | 66 ms |
| `FeedScreen` | FeedScreen bookmarks stories from the feed with an optimistic update | ✅ passed | 66 ms |
| `FeedScreen` | FeedScreen removes feed bookmarks with an optimistic update | ✅ passed | 69 ms |
| `FeedScreen` | FeedScreen reverts feed bookmark updates when the request fails | ✅ passed | 112 ms |
| `FeedScreen` | FeedScreen prompts guests before bookmarking from the feed | ✅ passed | 55 ms |
| `FeedScreen` | FeedScreen updates search query filters after debounce | ✅ passed | 85 ms |
| `FeedScreen` | FeedScreen applies search when the search button is pressed | ✅ passed | 98 ms |
| `FeedScreen` | FeedScreen updates advanced filters in feed requests | ✅ passed | 652 ms |
| `FeedScreen` | FeedScreen shows location suggestions and applies the selected place | ✅ passed | 682 ms |
| `FeedScreen` | FeedScreen does not apply placeholder year filters when submitted unchanged | ✅ passed | 96 ms |
| `FeedScreen` | FeedScreen applies proximity filters with current coordinates | ✅ passed | 170 ms |
| `FeedScreen` | FeedScreen shows loading feedback while current location is fetched | ✅ passed | 95 ms |
| `FeedScreen` | FeedScreen shows an error when location permission is denied | ✅ passed | 133 ms |
| `FeedScreen` | FeedScreen clears proximity filter state when the filter form is reset | ✅ passed | 187 ms |
| `FeedScreen` | FeedScreen closes the filter panel when tapping outside of it | ✅ passed | 76 ms |
| `FeedScreen` | FeedScreen resets only filter fields and preserves the search query | ✅ passed | 696 ms |
| `FeedScreen` | FeedScreen syncs draft filters from incoming initial filters | ✅ passed | 117 ms |
| `FeedScreen` | FeedScreen opens story details when a card is pressed | ✅ passed | 52 ms |
| `userService` | userService fetches the authenticated profile from /users/me/ | ✅ passed | 1 ms |
| `userService` | userService fetches a public profile from /users/:id | ✅ passed | 1 ms |
| `userService` | userService preserves an unknown follow state when the public profile omits it | ✅ passed | 0 ms |
| `userService` | userService follows and unfollows users with the expected endpoints | ✅ passed | 5 ms |
| `userService` | userService loads followers and following lists with pagination | ✅ passed | 4 ms |
| `userService` | userService loads saved stories from the profile bookmarks endpoint | ✅ passed | 0 ms |
| `userService` | userService loads public user stories from the published stories endpoint | ✅ passed | 1 ms |
| `userService` | userService loads a user point summary from the gamification endpoint | ✅ passed | 1 ms |
| `userService` | userService loads earned badges from the paginated user badges endpoint | ✅ passed | 0 ms |
| `userService` | userService updates the authenticated profile via PATCH /users/me/ | ✅ passed | 1 ms |
| `userService` | userService supports profile completion updates without sending username fields | ✅ passed | 1 ms |
| `userService` | userService uploads a profile photo via POST /users/me/photo/ | ✅ passed | 1 ms |
| `userService` | userService removes a profile photo via DELETE /users/me/photo/ | ✅ passed | 1 ms |
| `userService` | userService deletes the authenticated account via DELETE /users/me/ | ✅ passed | 0 ms |
| `TimelineScreen` | TimelineScreen shows loading skeletons while fetching timeline stories | ✅ passed | 66 ms |
| `TimelineScreen` | TimelineScreen renders timeline cards and opens story detail | ✅ passed | 56 ms |
| `TimelineScreen` | TimelineScreen uses the story time period in the left timeline badge and hides card year chips | ✅ passed | 54 ms |
| `TimelineScreen` | TimelineScreen preserves exact date and range labels in the left timeline badge | ✅ passed | 54 ms |
| `TimelineScreen` | TimelineScreen applies decade selection after Done is pressed | ✅ passed | 253 ms |
| `TimelineScreen` | TimelineScreen accepts short and negative historical decade years | ✅ passed | 218 ms |
| `TimelineScreen` | TimelineScreen keeps period inputs mounted while a typed filter is loading | ✅ passed | 112 ms |
| `TimelineScreen` | TimelineScreen keeps range typing local until both years are provided | ✅ passed | 117 ms |
| `TimelineScreen` | TimelineScreen clears the previous period mode when switching between controls | ✅ passed | 208 ms |
| `TimelineScreen` | TimelineScreen loads the next timeline page when the list reaches the end | ✅ passed | 63 ms |
| `TimelineScreen` | TimelineScreen does not render duplicate timeline stories when pages repeat an id | ✅ passed | 113 ms |
| `TimelineScreen` | TimelineScreen updates shared location filters in timeline requests | ✅ passed | 660 ms |
| `TimelineScreen` | TimelineScreen applies image availability filters from the timeline controls | ✅ passed | 149 ms |
| `TimelineScreen` | TimelineScreen shows empty and error states | ✅ passed | 112 ms |
| `timelineRemoteSource` | timelineRemoteSource calls the timeline endpoint with period, pagination, and bounding-box params | ✅ passed | 3 ms |
| `timelineRemoteSource` | timelineRemoteSource uses the timeline endpoint with the image availability param | ✅ passed | 0 ms |
| `timelineRemoteSource` | timelineRemoteSource resolves convenience period requests | ✅ passed | 1 ms |
| `timelineRemoteSource` | timelineRemoteSource falls back to search for query filters and returns client-side chronological pages | ✅ passed | 1 ms |
| `timelineRemoteSource` | timelineRemoteSource filters fallback results by the visible historical year badge | ✅ passed | 1 ms |
| `timelineRemoteSource` | timelineRemoteSource falls back to feed for tag filters and sends the first selected tag parameter | ✅ passed | 1 ms |
| `timelineRemoteSource` | timelineRemoteSource refines additional selected tags when fallback results include tag metadata | ✅ passed | 0 ms |
| `timelineRemoteSource` | timelineRemoteSource does not drop tag-filtered timeline results when fallback results omit tag fields | ✅ passed | 1 ms |
| `timelineRemoteSource` | timelineRemoteSource combines search, period, and tag filters in timeline fallback requests | ✅ passed | 0 ms |
| `timelineRemoteSource` | timelineRemoteSource falls back with proximity params and keeps nearby stories chronological | ✅ passed | 1 ms |
| `timelineRemoteSource` | timelineRemoteSource refines fallback results by image URL availability | ✅ passed | 1 ms |
| `timelineRemoteSource` | timelineRemoteSource checks story details when fallback rows omit image URL metadata | ✅ passed | 1 ms |
| `storiesRemoteSource` | storiesRemoteSource attaches preview text to GeoJSON features when the map endpoint omits it | ✅ passed | 4 ms |
| `storiesRemoteSource` | storiesRemoteSource normalizes the legacy map response shape without an extra enrichment request | ✅ passed | 1 ms |
| `storiesRemoteSource` | storiesRemoteSource passes geocoded location bounds to the map endpoint | ✅ passed | 1 ms |
| `storiesRemoteSource` | storiesRemoteSource passes proximity params to the map endpoint | ✅ passed | 0 ms |
| `storiesRemoteSource` | storiesRemoteSource passes the first selected tag to the map endpoint using the backend tag parameter | ✅ passed | 1 ms |
| `storiesRemoteSource` | storiesRemoteSource filters map features by their tag metadata when the map payload includes tags | ✅ passed | 0 ms |
| `storiesRemoteSource` | storiesRemoteSource uses feed tag metadata to filter map features when the map endpoint ignores tag filters | ✅ passed | 1 ms |
| `storiesRemoteSource` | storiesRemoteSource keeps text search results only when the query matches title or place | ✅ passed | 1 ms |
| `storiesRemoteSource` | storiesRemoteSource filters map features by geocoded bounds when the backend ignores bbox params | ✅ passed | 1 ms |
| `storiesRemoteSource` | storiesRemoteSource filters map features by radius when the backend ignores proximity params | ✅ passed | 0 ms |
| `AuthContext` | AuthProvider restores a persisted session on app launch | ✅ passed | 67 ms |
| `AuthContext` | AuthProvider handles login and logout with persistent storage | ✅ passed | 111 ms |
| `AuthContext` | AuthProvider clears auth state even when the logout request fails | ✅ passed | 113 ms |
| `AuthContext` | AuthProvider refreshes the session and retries the request after an expired access token | ✅ passed | 108 ms |
| `AuthContext` | AuthProvider clears auth state when token refresh fails | ✅ passed | 110 ms |
| `AuthContext` | AuthProvider updates the stored auth user when profile data changes | ✅ passed | 110 ms |
| `AuthContext` | AuthProvider registers without creating a persisted session | ✅ passed | 59 ms |
| `AuthContext` | AuthProvider attaches the bearer token to outgoing API requests | ✅ passed | 110 ms |
| `AuthContext` | AuthProvider clears auth state when the API returns 401 | ✅ passed | 110 ms |
| `AuthContext` | AuthProvider resets loading when login fails | ✅ passed | 57 ms |
| `feedRemoteSource` | feedRemoteSource uses the search endpoint when a text query is provided | ✅ passed | 3 ms |
| `feedRemoteSource` | feedRemoteSource sends popular sorting to the feed endpoint | ✅ passed | 1 ms |
| `feedRemoteSource` | feedRemoteSource uses the feed endpoint when no text query is provided | ✅ passed | 0 ms |
| `feedRemoteSource` | feedRemoteSource hydrates missing feed interaction metadata from story detail | ✅ passed | 1 ms |
| `feedRemoteSource` | feedRemoteSource does not hydrate interaction metadata when the feed already includes counts | ✅ passed | 1 ms |
| `feedRemoteSource` | feedRemoteSource sends bounding box params instead of text location when location was geocoded | ✅ passed | 0 ms |
| `feedRemoteSource` | feedRemoteSource sends proximity params when radius filtering is active | ✅ passed | 1 ms |
| `feedRemoteSource` | feedRemoteSource sends the first selected tag using the backend tag parameter | ✅ passed | 0 ms |
| `feedRemoteSource` | feedRemoteSource filters by the first selected tag when the backend ignores tag but returns tag fields | ✅ passed | 1 ms |
| `feedRemoteSource` | feedRemoteSource fetches all feed pages before local tag filtering when the backend ignores paginated tag requests | ✅ passed | 1 ms |
| `feedRemoteSource` | feedRemoteSource does not drop tag-filtered feed results when the backend omits tag fields | ✅ passed | 1 ms |
| `feedRemoteSource` | feedRemoteSource refines extra selected tags when feed results include tag fields | ✅ passed | 0 ms |
| `feedRemoteSource` | feedRemoteSource filters feed results by geocoded bounds when the backend ignores bbox params | ✅ passed | 1 ms |
| `feedRemoteSource` | feedRemoteSource filters feed results by radius when the backend ignores proximity params | ✅ passed | 0 ms |
| `FilterPanel` | FilterPanel forwards location and valid year filter updates | ✅ passed | 29 ms |
| `FilterPanel` | FilterPanel shows the default years as placeholders until selected | ✅ passed | 12 ms |
| `FilterPanel` | FilterPanel accepts signed five-digit-or-shorter numeric years for BC ranges | ✅ passed | 13 ms |
| `FilterPanel` | FilterPanel clamps manual year entries to the supported bounds on blur | ✅ passed | 12 ms |
| `FilterPanel` | FilterPanel toggles the with image filter | ✅ passed | 26 ms |
| `FilterPanel` | FilterPanel disables increment once the maximum year is reached | ✅ passed | 12 ms |
| `FilterPanel` | FilterPanel increments and decrements year values with the step buttons | ✅ passed | 13 ms |
| `FilterPanel` | FilterPanel activates placeholder years when step buttons are pressed from an empty value | ✅ passed | 12 ms |
| `FilterPanel` | FilterPanel allows entering a to year even before the from year and shows the range warning | ✅ passed | 36 ms |
| `FilterPanel` | FilterPanel resets the filter form | ✅ passed | 11 ms |
| `FilterPanel` | FilterPanel supports tag search, selection, and chip removal | ✅ passed | 50 ms |
| `storyMappers` | story mappers maps the backend story detail payload into the mobile story entity | ✅ passed | 1 ms |
| `storyMappers` | story mappers keeps anonymous fallback when a contributor exists but their public name is hidden | ✅ passed | 1 ms |
| `storyMappers` | story mappers maps image, audio, and video media items in display order | ✅ passed | 0 ms |
| `storyMappers` | story mappers maps exact date stories to a readable time period | ✅ passed | 0 ms |
| `storyMappers` | story mappers maps normalized anonymous stories with the anonymous contributor label | ✅ passed | 0 ms |
| `storyMappers` | story mappers treats contributor visibility off as anonymous profile-hidden story | ✅ passed | 0 ms |
| `storyMappers` | story mappers maps backend comments into the mobile comment shape | ✅ passed | 5 ms |
| `storyMappers` | story mappers maps a GeoJSON feature into the mobile story map pin shape | ✅ passed | 0 ms |
| `storyMappers` | story mappers maps normalized tags and temporal coverage for GeoJSON features | ✅ passed | 0 ms |
| `ModerationScreen` | ModerationScreen blocks non-admin users | ✅ passed | 10 ms |
| `ModerationScreen` | ModerationScreen lists reports, filters by status, and resolves a report | ✅ passed | 178 ms |
| `ModerationScreen` | ModerationScreen opens reported comments on their parent story when story metadata is available | ✅ passed | 73 ms |
| `ModerationScreen` | ModerationScreen requires a reason before removing a story | ✅ passed | 243 ms |
| `ModerationScreen` | ModerationScreen removes tags after confirmation | ✅ passed | 158 ms |
| `ProfileCompletionScreen` | ProfileCompletionScreen validates required fields before allowing submission | ✅ passed | 48 ms |
| `ProfileCompletionScreen` | ProfileCompletionScreen moves through optional steps one by one with continue | ✅ passed | 37 ms |
| `ProfileCompletionScreen` | ProfileCompletionScreen submits with only required fields when optional steps are left blank | ✅ passed | 48 ms |
| `ProfileCompletionScreen` | ProfileCompletionScreen uploads a selected photo after saving the profile payload | ✅ passed | 153 ms |
| `submissionsService` | submissionsService creates a story with contributor visibility and uploads image, audio, and video files | ✅ passed | 2 ms |
| `submissionsService` | submissionsService creates exact date stories with date, optional time, and EDTF temporal coverage fields | ✅ passed | 1 ms |
| `notificationService` | notificationService loads and maps notifications | ✅ passed | 4 ms |
| `notificationService` | notificationService marks one notification as read | ✅ passed | 1 ms |
| `notificationService` | notificationService marks all unread notifications as read | ✅ passed | 0 ms |
| `notificationService` | notificationService loads and updates notification preferences | ✅ passed | 1 ms |
| `StoryRepository` | StoryRepositoryImpl fetches a story detail record and merges mapped comments | ✅ passed | 6 ms |
| `StoryRepository` | StoryRepositoryImpl returns null when the story is not found | ✅ passed | 0 ms |
| `StoryRepository` | StoryRepositoryImpl deletes a story through the remote source | ✅ passed | 0 ms |
| `StoryRepository` | StoryRepositoryImpl maps a GeoJSON FeatureCollection into mobile story pins | ✅ passed | 0 ms |
| `StoryRepository` | StoryRepositoryImpl returns an empty list when the GeoJSON FeatureCollection is empty | ✅ passed | 0 ms |
| `ResetPasswordScreen` | ResetPasswordScreen renders password fields and rules | ✅ passed | 34 ms |
| `ResetPasswordScreen` | ResetPasswordScreen shows inline password validation errors | ✅ passed | 24 ms |
| `ResetPasswordScreen` | ResetPasswordScreen submits the token and matching new password | ✅ passed | 27 ms |
| `ResetPasswordScreen` | ResetPasswordScreen shows invalid token errors with a link to request a new reset link | ✅ passed | 69 ms |
| `ResetPasswordScreen` | ResetPasswordScreen does not submit when the token is missing | ✅ passed | 11 ms |
| `AuthFormCard` | AuthFormCard toggles password visibility on sign in | ✅ passed | 33 ms |
| `AuthFormCard` | AuthFormCard toggles confirm password visibility on registration | ✅ passed | 9 ms |
| `AuthFormCard` | AuthFormCard shows the forgot password action on sign in only | ✅ passed | 7 ms |
| `NotificationScreen` | NotificationScreen renders notifications newest first with unread count and event labels | ✅ passed | 62 ms |
| `NotificationScreen` | NotificationScreen marks an individual notification as read and navigates to related story | ✅ passed | 107 ms |
| `NotificationScreen` | NotificationScreen marks all notifications as read | ✅ passed | 112 ms |
| `NotificationScreen` | NotificationScreen shows an empty state when there are no notifications | ✅ passed | 53 ms |
| `NotificationPreferencesSection` | NotificationPreferencesSection renders all supported notification type toggles and saves changes | ✅ passed | 133 ms |
| `NotificationPreferencesSection` | NotificationPreferencesSection supports the global stop all notifications toggle | ✅ passed | 74 ms |
| `NotificationPreferencesSection` | NotificationPreferencesSection collapses preferences when closed | ✅ passed | 56 ms |
| `FeedCard` | FeedCard renders the story fields and media indicator | ✅ passed | 15 ms |
| `FeedCard` | FeedCard navigates when the card is pressed | ✅ passed | 10 ms |
| `FeedCard` | FeedCard opens a tag from the card without opening the story | ✅ passed | 6 ms |
| `FeedCard` | FeedCard hides the media indicator when the story has no media | ✅ passed | 4 ms |
| `FeedCard` | FeedCard renders the filled bookmark indicator for saved stories | ✅ passed | 6 ms |
| `FeedCard` | FeedCard renders the filled like indicator only when the story is liked | ✅ passed | 5 ms |
| `FeedCard` | FeedCard calls the bookmark handler from the card bookmark button | ✅ passed | 5 ms |
| `VerifyEmailScreen` | VerifyEmailScreen renders six digit inputs and the registered email | ✅ passed | 40 ms |
| `VerifyEmailScreen` | VerifyEmailScreen submits the completed verification code | ✅ passed | 34 ms |
| `VerifyEmailScreen` | VerifyEmailScreen shows an inline invalid-code error | ✅ passed | 87 ms |
| `VerifyEmailScreen` | VerifyEmailScreen shows a resend option for expired codes | ✅ passed | 93 ms |
| `VerifyEmailScreen` | VerifyEmailScreen handles rate limiting gracefully | ✅ passed | 85 ms |
| `timelineMappers` | timeline mappers maps exact and approximate years | ✅ passed | 1 ms |
| `timelineMappers` | timeline mappers maps decade, range, and exact date periods | ✅ passed | 1 ms |
| `timelineMappers` | timeline mappers maps location and photo fields from timeline and feed-like payloads | ✅ passed | 1 ms |
| `timelineMappers` | timeline mappers keeps photoUrl undefined when no image exists and rejects invalid records | ✅ passed | 10 ms |
| `timelineMappers` | timeline mappers maps paginated timeline responses | ✅ passed | 1 ms |
| `profileMappers` | profile mappers maps older public profile payloads | ✅ passed | 0 ms |
| `profileMappers` | profile mappers maps normalized public profile payloads without breaking privacy fields | ✅ passed | 1 ms |
| `profileMappers` | profile mappers maps normalized current profile payloads | ✅ passed | 0 ms |
| `profileMappers` | profile mappers merges normalized public summary fields into the current profile | ✅ passed | 1 ms |
| `profileMappers` | profile mappers keeps existing summary counts when public summary omits them | ✅ passed | 0 ms |
| `adminService` | adminService hydrates comment reports with their parent story id when the report payload omits it | ✅ passed | 5 ms |
| `adminService` | adminService bans a user through the moderation endpoint | ✅ passed | 0 ms |
| `MapRepository` | MapRepositoryImpl returns one marker per story pin without clustering | ✅ passed | 1 ms |
| `MapRepository` | MapRepositoryImpl groups pins with duplicate coordinates into a tappable cluster marker | ✅ passed | 0 ms |
| `authService` | authService email verification verifies an email through /auth/verify-email/ | ✅ passed | 1 ms |
| `authService` | authService email verification resends a verification code through /auth/resend-verification/ | ✅ passed | 1 ms |
| `authService` | authService email verification requests a password reset through /auth/password-reset/ | ✅ passed | 1 ms |
| `authService` | authService email verification resets a password through /auth/password-reset/confirm/ | ✅ passed | 0 ms |
| `geocodingService` | geocodingService geocodes a place name through the backend API into backend-ready bounds | ✅ passed | 1 ms |
| `geocodingService` | geocodingService returns null when the backend has no usable result so callers can fall back to text search | ✅ passed | 1 ms |
| `geocodingService` | geocodingService fetches location suggestions through the backend API and derives map centers from bbox | ✅ passed | 0 ms |
| `geocodingService` | geocodingService does not call the backend for short suggestion queries | ✅ passed | 1 ms |
| `geocodingService` | geocodingService rejects invalid backend bounding boxes | ✅ passed | 0 ms |
| `storyService` | storyService delegates getStories to the repository with filters | ✅ passed | 1 ms |
| `storyService` | storyService delegates getMapPins to the repository with filters | ✅ passed | 1 ms |
| `storyService` | storyService delegates deleteStory to the repository | ✅ passed | 0 ms |
| `storyService` | storyService delegates getFeed to the feed service | ✅ passed | 1 ms |
| `storyService` | storyService delegates getTimeline to the timeline service | ✅ passed | 0 ms |
| `Toast` | Toast shows a success toast | ✅ passed | 16 ms |
| `Toast` | Toast dismisses a toast | ✅ passed | 11 ms |
| `Toast` | Toast replaces the current toast instead of stacking several notifications | ✅ passed | 24 ms |
| `Toast` | Toast positions toasts above bottom app chrome | ✅ passed | 9 ms |
| `ForgotPasswordScreen` | ForgotPasswordScreen renders the email form | ✅ passed | 30 ms |
| `ForgotPasswordScreen` | ForgotPasswordScreen validates email before submitting | ✅ passed | 12 ms |
| `ForgotPasswordScreen` | ForgotPasswordScreen submits the email and shows the vague confirmation message | ✅ passed | 14 ms |
| `feedMappers` | feed mappers maps backend feed card interaction metadata | ✅ passed | 1 ms |
| `feedMappers` | feed mappers maps paginated feed responses | ✅ passed | 1 ms |
| `feedMappers` | feed mappers maps exact date feed card time periods without changing year-based formatting | ✅ passed | 0 ms |
| `feedMappers` | feed mappers maps legacy like count aliases from feed payloads | ✅ passed | 0 ms |
| `linking` | linking defines the profile and story route patterns | ✅ passed | 1 ms |
| `linking` | linking builds and parses profile and story paths | ✅ passed | 1 ms |
| `linking` | linking builds and parses password reset paths | ✅ passed | 6 ms |
| `reportService` | reportService posts a content report to the reports endpoint and maps the response | ✅ passed | 2 ms |
| `temporal` | submission temporal EDTF helpers formats supported year-based time types as EDTF strings | ✅ passed | 0 ms |
| `temporal` | submission temporal EDTF helpers formats specific dates and optional times as EDTF strings | ✅ passed | 0 ms |
| `temporal` | submission temporal EDTF helpers rejects invalid calendar dates and malformed times | ✅ passed | 1 ms |
| `SearchFiltersContext` | toSearchParams uses text location when geocoding did not return bounds | ✅ passed | 1 ms |
| `SearchFiltersContext` | toSearchParams keeps geocoded bounds with the location label for API normalization | ✅ passed | 1 ms |
| `SearchFiltersContext` | toSearchParams maps the with image filter to story search params | ✅ passed | 0 ms |
| `useDebounce` | useDebounce returns the latest value only after the delay elapses | ✅ passed | 13 ms |
| `EmptyState` | EmptyState renders default content | ✅ passed | 12 ms |
| `EmptyState` | EmptyState renders custom content | ✅ passed | 1 ms |
| `EmptyState` | EmptyState triggers action callback | ✅ passed | 4 ms |
| `ErrorState` | ErrorState renders default content | ✅ passed | 18 ms |
| `ErrorState` | ErrorState renders custom content | ✅ passed | 2 ms |
| `ErrorState` | ErrorState triggers retry callback | ✅ passed | 3 ms |
| `FilterChips` | FilterChips removes a single active filter chip | ✅ passed | 8 ms |
| `FilterChips` | FilterChips clears all active filters | ✅ passed | 2 ms |
| `NotFoundPage` | NotFoundPage renders default content | ✅ passed | 13 ms |
| `NotFoundPage` | NotFoundPage renders custom content | ✅ passed | 2 ms |
| `NotFoundPage` | NotFoundPage triggers go back callback | ✅ passed | 3 ms |
| `SearchInput` | SearchInput renders the current query and forwards text changes | ✅ passed | 22 ms |
| `SearchInput` | SearchInput runs the explicit search action from the button | ✅ passed | 4 ms |
| `interactionsRemoteSource` | interactionsRemoteSource bookmarks a story through the bookmark endpoint | ✅ passed | 1 ms |
| `interactionsRemoteSource` | interactionsRemoteSource removes a bookmark through the bookmark endpoint | ✅ passed | 1 ms |
| `feedService` | feedService delegates getFeed to the repository | ✅ passed | 1 ms |
| `LoadingSkeleton` | LoadingSkeleton renders Skeleton without crashing | ✅ passed | 21 ms |
| `LoadingSkeleton` | LoadingSkeleton renders SkeletonCard without crashing | ✅ passed | 6 ms |
| `LoadingSkeleton` | LoadingSkeleton renders SkeletonPage without crashing | ✅ passed | 17 ms |
| `client` | apiClient returns a helpful error when the transport fails before receiving a response | ✅ passed | 8 ms |
| `Loader` | Loader renders the default loading message | ✅ passed | 13 ms |
| `Loader` | Loader renders a custom message | ✅ passed | 6 ms |

</details>

