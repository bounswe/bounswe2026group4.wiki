- **Subgroup:** Mobile
- **Responsibilities:** Mobile development, mobile app architecture, mobile deployment (APK)

### Main Contributions

- Created the initial mobile app folder structure.
- Implemented the mobile login page with authentication flow.
- Built the mobile feed view with story cards and pagination.
- Implemented the story submission form with map pin picker and image upload on mobile.
- Added like and comment components for story interaction.
- Created the Android APK release workflow (GitHub Action) for automated app distribution.
- Enhanced mobile UI and shell design.
- Implemented story deletion flow on mobile.
- Fixed the token refresh mechanism to prevent automatic logouts on mobile.
- Added WebView-based map fallback for compatibility across devices.

### Significant Issues

**Code-Related:**

| Issue | Description |
|-------|-------------|
| [#169](https://github.com/bounswe/bounswe2026group4/issues/169) | Story submission form with map pin picker and image upload -- core content creation on mobile |
| [#330](https://github.com/bounswe/bounswe2026group4/issues/330) | Android APK release workflow and WebView map fallback -- enabled app distribution |
| [#175](https://github.com/bounswe/bounswe2026group4/issues/175) | Like and comment components for story pages -- key interaction features |

**Non-Code-Related:**

| Issue | Description |
|-------|-------------|
| [#300](https://github.com/bounswe/bounswe2026group4/issues/300) | Milestone Review Meeting agenda |
| [#154](https://github.com/bounswe/bounswe2026group4/issues/154) | Lab 6 Report wiki page |
| [#121](https://github.com/bounswe/bounswe2026group4/issues/121) | Mobile Team Alignment Meeting 1 |

### Pull Requests

| PR | Title | Changes |
|----|-------|---------|
| [#109](https://github.com/bounswe/bounswe2026group4/pull/109) | Initial folder structure | +0 / -0 |
| [#255](https://github.com/bounswe/bounswe2026group4/pull/255) | Mobile login page | +610 / -42 |
| [#293](https://github.com/bounswe/bounswe2026group4/pull/293) | Mobile story submission | +1,098 / -68 |
| [#306](https://github.com/bounswe/bounswe2026group4/pull/306) | Mobile feed view | +1,649 / -112 |
| [#312](https://github.com/bounswe/bounswe2026group4/pull/312) | Like and comment feature | +693 / -31 |
| [#325](https://github.com/bounswe/bounswe2026group4/pull/325) | UI enhancement | +449 / -222 |
| [#331](https://github.com/bounswe/bounswe2026group4/pull/331) | Mobile APK and map API update | +629 / -153 |
| [#348](https://github.com/bounswe/bounswe2026group4/pull/348) | Fix mobile refresh token | +213 / -6 |

**Reviews:**
Reviewed 10 PRs including: [#337](https://github.com/bounswe/bounswe2026group4/pull/337), [#333](https://github.com/bounswe/bounswe2026group4/pull/333), [#327](https://github.com/bounswe/bounswe2026group4/pull/327), [#319](https://github.com/bounswe/bounswe2026group4/pull/319), [#315](https://github.com/bounswe/bounswe2026group4/pull/315), [#311](https://github.com/bounswe/bounswe2026group4/pull/311), [#308](https://github.com/bounswe/bounswe2026group4/pull/308), [#299](https://github.com/bounswe/bounswe2026group4/pull/299), [#295](https://github.com/bounswe/bounswe2026group4/pull/295), [#257](https://github.com/bounswe/bounswe2026group4/pull/257)

### Tests

- Mobile screen tests (FeedScreen, StoryScreen, SubmissionScreen, ProfileScreen).
- Navigation tests (RootNavigator).
- Service tests (userService, feedService).
- Test files located in `mobile/src/__tests__/`.

### Additional Information

- Responsible for the mobile app's APK build pipeline, enabling automated distribution.
- Created the initial mobile project structure.
- Active PR reviewer for the mobile team (10 reviews).
- Set up the wiki sidebar and meeting notes template early in the project.