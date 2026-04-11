## 2. Sezin Dogan

- **Subgroup:** Frontend
- **Responsibilities:** Frontend feature development, UI components, search/filter system

### Main Contributions

- Implemented the registration page with comprehensive form validation and unit tests.
- Built the feed view with story cards and pagination support.
- Created the story detail page with full narrative display and metadata rendering.
- Implemented the search bar and filter panel with time and location filters -- a feature the customer identified as an absolute must.
- Built shared UI components: loading skeletons, error states, empty states, and toaster notifications.
- Set up the initial Docker environment for frontend development.
- Fixed navigation issues including duplicate controls and mobile responsiveness problems.
- Added story interaction refinements (like/comment integration on the detail page).
- Managed wiki organization and communication plan documentation.

### Significant Issues

**Code-Related:**

| Issue | Description |
|-------|-------------|
| [#161](https://github.com/bounswe/bounswe2026group4/issues/161) | Search bar and time/location filter panel -- critical filtering feature demanded by customer |
| [#158](https://github.com/bounswe/bounswe2026group4/issues/158) | Feed view with story cards and pagination -- main content browsing interface |
| [#159](https://github.com/bounswe/bounswe2026group4/issues/159) | Story detail page with full narrative and metadata |

**Non-Code-Related:**

| Issue | Description |
|-------|-------------|
| [#307](https://github.com/bounswe/bounswe2026group4/issues/307) | Created and finalized Communication Plan document |
| [#309](https://github.com/bounswe/bounswe2026group4/issues/309) | Organized wiki home page and sidebar |
| [#289](https://github.com/bounswe/bounswe2026group4/issues/289) | Distributed roles for the Milestone Demo |

### Pull Requests

| PR | Title | Changes |
|----|-------|---------|
| [#146](https://github.com/bounswe/bounswe2026group4/pull/146) | Registration page with form validation and unit tests | +749 / -21 |
| [#137](https://github.com/bounswe/bounswe2026group4/pull/137) | Initial frontend Docker setup | +38 / -0 |
| [#232](https://github.com/bounswe/bounswe2026group4/pull/232) | Frontend UI primitives (loading, error, empty states) | +819 / -56 |
| [#238](https://github.com/bounswe/bounswe2026group4/pull/238) | Frontend feed view with story cards | +823 / -15 |
| [#247](https://github.com/bounswe/bounswe2026group4/pull/247) | Fix frontend navigation duplicate and unresponsive | +72 / -144 |
| [#262](https://github.com/bounswe/bounswe2026group4/pull/262) | Frontend story detail page | +678 / -26 |
| [#275](https://github.com/bounswe/bounswe2026group4/pull/275) | Frontend search and filter | +1,315 / -52 |
| [#291](https://github.com/bounswe/bounswe2026group4/pull/291) | Frontend story card refinement | +55 / -40 |
| [#296](https://github.com/bounswe/bounswe2026group4/pull/296) | Frontend story detail refinement | +1,160 / -25 |
| [#314](https://github.com/bounswe/bounswe2026group4/pull/314) | Make submit story always visible for better UX | +49 / -8 |
| [#339](https://github.com/bounswe/bounswe2026group4/pull/339) | Fix navigation bar conflict on mobile view | +1 / -1 |
| [#346](https://github.com/bounswe/bounswe2026group4/pull/346) | Increase number of visible map pins | +4 / -3 |

**Reviews:**
Reviewed 8 PRs including: [#344](https://github.com/bounswe/bounswe2026group4/pull/344), [#332](https://github.com/bounswe/bounswe2026group4/pull/332), [#290](https://github.com/bounswe/bounswe2026group4/pull/290), [#250](https://github.com/bounswe/bounswe2026group4/pull/250), [#249](https://github.com/bounswe/bounswe2026group4/pull/249), [#248](https://github.com/bounswe/bounswe2026group4/pull/248), [#239](https://github.com/bounswe/bounswe2026group4/pull/239), [#142](https://github.com/bounswe/bounswe2026group4/pull/142)

### Tests

- RegisterPage tests (353 lines), FeedPage tests (295 lines), StoryDetailPage tests (564 lines).
- SearchFilter, FilterPanel, ActiveFilters, SearchBar component tests.
- StoryCard, CommentSection, LikeButton component tests.
- UI primitive tests: Toaster, ErrorState, EmptyState, LoadingSkeleton, LoadingSpinner.
- Test files located in `frontend/src/__tests__/`.

### Additional Information

- Wrote the most frontend test code among team members.
- Organized 3 meeting agendas and managed wiki documentation.
- Fixed critical UX bugs including story card character limits and map pin visibility limits.
- Coordinated with the backend team on API integration details.

---