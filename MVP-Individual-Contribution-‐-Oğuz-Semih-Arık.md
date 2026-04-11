## 8. Oguz Semih Arik

- **Subgroup:** Mobile
- **Responsibilities:** Mobile development, mobile story features, backend story endpoints

### Main Contributions

- Implemented Story CRUD endpoints on the backend (contributed to backend alongside mobile work).
- Built the mobile story detail page with full narrative and metadata display.
- Implemented mobile auth state management (AuthContext, secure token storage).
- Created the mobile app layout shell with navigation.
- Added mobile search and filter functionality.
- Implemented back navigation support across mobile flows.
- Added the mobile story delete flow.
- Fixed complex filter panel behavior issues (year input, search/filter state separation, reset logic).

### Significant Issues

**Code-Related:**

| Issue | Description |
|-------|-------------|
| [#167](https://github.com/bounswe/bounswe2026group4/issues/167) | Interactive map view with story pins and preview popups (mobile) |
| [#165](https://github.com/bounswe/bounswe2026group4/issues/165) | Auth context, protected routes, and logout (mobile) -- security infrastructure |
| [#328](https://github.com/bounswe/bounswe2026group4/issues/328) | Filter panel behavior fixes -- multiple UX improvements in one issue |

**Non-Code-Related:**

| Issue | Description |
|-------|-------------|
| [#350](https://github.com/bounswe/bounswe2026group4/issues/350) | Documented observer notes from MVP presentation (with Ahmet) |
| [#99](https://github.com/bounswe/bounswe2026group4/issues/99) | Decided and documented team structure for the project |
| [#145](https://github.com/bounswe/bounswe2026group4/issues/145) | Meeting 7 agenda |

### Pull Requests

| PR | Title | Changes |
|----|-------|---------|
| [#149](https://github.com/bounswe/bounswe2026group4/pull/149) | Story CRUD endpoints and tests (backend contribution) | +524 / -9 |
| [#256](https://github.com/bounswe/bounswe2026group4/pull/256) | Mobile story detail page | +757 / -19 |
| [#257](https://github.com/bounswe/bounswe2026group4/pull/257) | Mobile auth state management | +1,301 / -206 |
| [#282](https://github.com/bounswe/bounswe2026group4/pull/282) | Mobile app layout shell | +574 / -38 |
| [#308](https://github.com/bounswe/bounswe2026group4/pull/308) | Mobile search and filters | +1,254 / -492 |
| [#311](https://github.com/bounswe/bounswe2026group4/pull/311) | Mobile back navigation support | +264 / -31 |
| [#329](https://github.com/bounswe/bounswe2026group4/pull/329) | Fix map search and filter behavior issues | +443 / -109 |
| [#333](https://github.com/bounswe/bounswe2026group4/pull/333) | Mobile story delete flow | +220 / -3 |

**Reviews:**
Reviewed 11 PRs including: [#348](https://github.com/bounswe/bounswe2026group4/pull/348), [#312](https://github.com/bounswe/bounswe2026group4/pull/312), [#306](https://github.com/bounswe/bounswe2026group4/pull/306), [#302](https://github.com/bounswe/bounswe2026group4/pull/302), [#293](https://github.com/bounswe/bounswe2026group4/pull/293), [#292](https://github.com/bounswe/bounswe2026group4/pull/292), [#252](https://github.com/bounswe/bounswe2026group4/pull/252), [#241](https://github.com/bounswe/bounswe2026group4/pull/241), [#240](https://github.com/bounswe/bounswe2026group4/pull/240), [#139](https://github.com/bounswe/bounswe2026group4/pull/139), [#127](https://github.com/bounswe/bounswe2026group4/pull/127). Reviewed both mobile and backend PRs.

### Tests

- Backend Story CRUD tests (contributed to backend test suite).
- Mobile AuthContext tests (395 lines), AuthFormCard tests.
- StoryRepository, storyMappers, storyService tests.
- MapRepository tests.
- RootNavigator tests (467 lines).
- Test files located in `mobile/src/__tests__/` and `backend/apps/stories/tests/`.

### Additional Information

- Unique cross-team contributor: implemented backend Story CRUD endpoints in addition to mobile work.
- Most diverse PR reviewer (reviewed both mobile and backend PRs, 11 total).
- Documented team structure decisions.
- Standardized meeting notes format on the wiki.
- Authored the largest test files in the project: RootNavigator tests (467 lines) and AuthContext tests (395 lines).

---
