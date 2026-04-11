# CMPE354 D6-D7 Milestone Deliverable - Group 4

**Project:** Local History Story Map (StoryMap)
**Group:** 4
**Repository:** [bounswe/bounswe2026group4](https://github.com/bounswe/bounswe2026group4)
**Live URL:** [https://storymap.page](https://storymap.page)
**Tech Stack:** React 19 (Vite) + Django 4.2 (DRF) + React Native (Expo 54) + MySQL 8.0

## Table of Contents

- [Team](#team)
- [D6. Milestone Review](#d6-milestone-review)
  - [D6.1 Project Status](#d61-project-status)
    - [Decisions Made During Development](#decisions-made-during-development)
    - [Customer Feedback Summary](#customer-feedback-summary)
    - [Requirements Elicitation Questions](#requirements-elicitation-questions)
  - [D6.2 Deliverables](#d62-deliverables)
    - [Documentation Deliverables](#documentation-deliverables)
    - [Software Deliverables](#software-deliverables)
    - [Planned for Final Milestone](#planned-for-final-milestone)
    - [Evaluation of Deliverable Status and Their Impact on the Project Plan](#evaluation-of-deliverable-status-and-their-impact-on-the-project-plan)
    - [UX Design with Focus on Domain-Specific Nature](#ux-design-with-focus-on-domain-specific-nature)
    - [API Documentation](#api-documentation)
  - [D6.2 Requirements](#d62-requirements)
    - [1. User Role and Core Interaction Requirements](#1-user-role-and-core-interaction-requirements)
    - [2. Authentication and Profile Requirements](#2-authentication-and-profile-requirements)
    - [3. Story Display and Discovery Requirements](#3-story-display-and-discovery-requirements)
    - [4. Story Submission and Media Requirements](#4-story-submission-and-media-requirements)
    - [5. Non-Functional Requirements](#5-non-functional-requirements)
    - [6. Explicitly Deferred Requirements](#6-explicitly-deferred-requirements)
  - [D6.4 Testing](#d64-testing)
    - [D6.4.1 Test Plan and Strategy](#d641-test-plan-and-strategy)
      - [Testing Philosophy](#testing-philosophy)
      - [What We Test Per Layer](#what-we-test-per-layer)
      - [CI Pipeline Integration](#ci-pipeline-integration)
      - [Test Configuration](#test-configuration)
    - [D6.4.2 Test Execution Reports](#d642-test-execution-reports)
      - [Results Summary](#results-summary)
      - [Backend Test Breakdown (569 tests across 29 files)](#backend-test-breakdown-569-tests-across-29-files)
      - [Frontend Test Breakdown (363 tests across 33 files)](#frontend-test-breakdown-363-tests-across-33-files)
      - [Mobile Test Breakdown (111 tests across 28 files)](#mobile-test-breakdown-111-tests-across-28-files)
    - [D6.4.3 Impact Analysis](#d643-impact-analysis)
      - [Coverage](#coverage)
      - [Bugs Detected Through Testing](#bugs-detected-through-testing)
  - [D6.5 Planning and Team Process](#d65-planning-and-team-process)
    - [Team Organization](#team-organization)
    - [Team Structure](#team-structure)
    - [Meeting History](#meeting-history)
    - [Key Milestones](#key-milestones)
    - [Process Evaluation](#process-evaluation)
- [D7. Individual Contributions](#d7-individual-contributions)
  - [1. Oguz Semih Arik](#1-oguz-semih-arik)
  - [2. Omer Faruk Celik](#2-omer-faruk-celik)
  - [3. Sezin Dogan](#3-sezin-dogan)
  - [4. Ahmet Cagdas Girit](#4-ahmet-cagdas-girit)
  - [5. Mert Eren Kaplan](#5-mert-eren-kaplan)
  - [6. Aysu Keskin](#6-aysu-keskin)
  - [7. Kemal Mahmutogullari](#7-kemal-mahmutogullari)
  - [8. Osman Yusuf Tosun](#8-osman-yusuf-tosun)
  - [D7 Summary](#d7-summary)


## Team

| Subgroup | Members |
|----------|---------|
| Frontend | Omer Faruk Celik ([omarreis01](https://github.com/omarreis01)), Sezin Dogan ([sezindogan](https://github.com/sezindogan)) |
| Backend + DevOps | Aysu Keskin ([AysuKeskin](https://github.com/AysuKeskin)), Kemal Mahmutogullari ([KmalM](https://github.com/KmalM)), Ahmet Cagdas Girit ([AHMET-CAGDAS-GIRIT](https://github.com/AHMET-CAGDAS-GIRIT)) |
| Mobile | Osman Yusuf Tosun ([OsmanYusufTosun](https://github.com/OsmanYusufTosun)), Mert Eren Kaplan ([MertErenKaplan](https://github.com/MertErenKaplan)), Oguz Semih Arik ([OguzSemih](https://github.com/OguzSemih)) |

Kemal Mahmutogullari is also responsible for DevOps and deployment.

---

# D6. Milestone Review

## D6.1 Project Status

StoryMap is a platform where users share historical stories tied to geographic locations. The application features a map-centric interface where stories are pinned to real-world coordinates, allowing users to explore narratives across time and space. The MVP was successfully demonstrated on April 8, 2026, with all core features functional and deployed at [https://storymap.page](https://storymap.page).

### Decisions Made During Development

1. **Map-centric interface** chosen as the core UX paradigm (per Customer Meeting 1, Feb 18). The map is the primary entry point for discovering stories.
2. **Global scope** for stories -- not limited to Turkey or any specific region. Users can share stories from anywhere in the world.
3. **Guest access** provides read-only browsing; registration is required for creating stories and interacting (like, comment, save).
4. **No strict pre-verification** of stories. The platform uses a reporting and moderation approach similar to Google Maps, allowing community-driven content quality control.
5. **Flexible time resolution** for stories: exact year, approximate year, decade, or year range -- accommodating the inherently imprecise nature of historical memory.
6. **Tech stack selection:** React (Vite) for web, Django REST Framework for backend, React Native (Expo) for mobile, MySQL for data storage.
7. **Database hosting** initially on Google Cloud, later migrated to a DigitalOcean VPS for cost efficiency and operational simplicity.
8. **Mobile framework switch:** The mobile team switched from native development to React Native (Expo) to accelerate cross-platform development.
9. **PR review policy:** All pull requests require at least 1 review approval before merge, enforced throughout the project lifecycle.

### Customer Feedback Summary

**Customer Meeting 1** (February 18, 2026) -- Customer: Kutay Eroglu

- The map is a MUST -- it is the core interface element of the platform.
- Global scope is important; users should be able to explore stories from locations they have never visited.
- Guest users should be able to see stories in read-only mode without registration.
- Users can post stories about places they do not currently live in (e.g., family stories, childhood memories).
- Filtering and searching are ABSOLUTE MUST features.
- Like/dislike, commenting, and saving stories should all be supported.
- Time representation should be flexible: "in my childhood," decades, year ranges are all valid.
- Notifications are not in scope for the MVP.
- Moderation should follow a reporting-based approach (similar to Google Maps).

**Customer Meeting 2** (February 25, 2026) -- Stakeholder: Utkan Gezer

- Story location refers to the place the memory is assigned to, not merely a map pinpoint.
- Story components include a marginal distinguishing factor (time), a social component, and the wish to share.
- Domain-specific input design is needed for time periods, tags, and metadata.

**MVP Presentation Feedback** (April 8, 2026)

- The evaluator liked the scenario and world-building approach.
- The evaluator was satisfied with the demo overall.
- Positive feedback on the use of childhood imagery in the demo scenario.
- The evaluator strongly emphasized wanting a **timeline feature** in the final milestone.
- Expected behavior: clicking a map pin should show ALL stories at that location, not just one.

### Requirements Elicitation Questions

The team conducted structured elicitation across the following categories:

- **Vision and Scope:** Primary goal of the platform (preservation, education, community building), target user demographics, geographic coverage scope.
- **User Profile Management:** User roles and permissions, guest access boundaries, profile information and privacy controls, reward/gamification systems, registration flow, age restrictions.
- **Post Browsing:** Default view on the main page, display formats (map vs. feed vs. timeline), search capabilities, filtering options, who can create posts, bookmark functionality, place profile pages.
- **Media Formats:** Supported media types (text, image, audio, video), interaction features (like, comment, share), story metadata requirements, notification preferences, transcription support, multi-location stories.
- **Ethics and Privacy:** Complaint handling procedures, user privacy controls, content verification approach, handling of contradicting stories about the same event or location.

---

## D6.2 Deliverables

### Documentation Deliverables

| Deliverable | Status | Details |
|-------------|--------|---------|
| Software Requirements Specification | Completed | Full SRS published on the project wiki with numbered requirements covering functional and non-functional aspects |
| Software Design (UML Diagrams) | Completed | Use case, class, and sequence diagrams published on the wiki |
| Scenarios and Mockups | Completed | 4 detailed scenarios with corresponding web and mobile mockups |
| API Documentation | Completed | Comprehensive API documentation prepared with endpoint descriptions, request/response structures, and example usages |
| UX Design | Completed | Domain-specific UX decisions documented through scenarios, mockups, and interface design artifacts for both web and mobile |
| Project Plan, Communication Plan, RAM | Completed | Project planning, regular weekly meetings, milestone tracking, and responsibility assignment documentation prepared throughout the semester |


### Software Deliverables

| Deliverable | Status | Details |
|-------------|--------|---------|
| Pre-release Software (0.1.0-alpha) | Completed | Deployed at [https://storymap.page](https://storymap.page) |
| User Authentication (Register/Login/Logout) | Completed | JWT-based authentication with token refresh on all platforms |
| Guest Access (Read-Only Browsing) | Completed | Implemented across web and mobile |
| Story CRUD | Completed | Create, read, update, delete with all metadata fields |
| Map View with Story Pins | Completed | Leaflet on web, react-native-maps on mobile |
| Feed View with Cards and Pagination | Completed | Sorting (recent) and filtering support |
| Story Detail Page | Completed | Full narrative, metadata, image attachment support, and interactions |
| Search and Filter | Completed | By title, location, and time period |
| Like/Comment System | Completed | With atomic counter updates via Django signals |
| Image Upload | Completed | For story media attachments |
| User Profile | In Progress | Basic profile functionality implemented; full privacy controls deferred |
| Story Deletion | Completed | With confirmation flow on web and mobile |
| Docker + Deployment | Completed | Docker Compose (dev + prod), Nginx reverse proxy, CD pipeline |
| CI/CD Pipeline | Completed | Backend tests, frontend lint+build, mobile typecheck+tests |
| Android APK Build | Completed | GitHub Action for automated APK generation |

### Planned for Final Milestone

| Deliverable | Status | Details |
|-------------|--------|---------|
| Email Verification | In Progress | Database model ready, email service integration pending |
| Tags System | In Progress | Models and validation done, API endpoints pending |
| Notifications | In Progress | Models done, API endpoints pending |
| Gamification (Points/Badges) | In Progress | Models and logic done, API endpoints pending |
| Reporting/Moderation | In Progress | Models done, API endpoints pending |
| Bookmarks/Saved Stories | In Progress | Backend model done, frontend and mobile pending |
| Password Reset | Not Started | Planned for final milestone |
| Timeline View | Not Started | Strongly requested by evaluator at MVP presentation |
| Audio/Video Upload | Not Started | Planned for final milestone |
| Admin Panel | Not Started | Planned for final milestone |
| Geolocation Radius Filter | Not Started | Planned for final milestone |

### Evaluation of Deliverable Status and Their Impact on the Project Plan

Overall, the milestone deliverables show that the project successfully completed the core documentation and MVP software outputs required for the current phase. Foundational deliverables such as the Software Requirements Specification, UML-based software design documents, scenarios and mockups, API documentation, and UX design artifacts were completed and published in a structured manner. On the software side, the team was able to deliver the main end-to-end MVP flow, including authentication, guest browsing, story creation and display, map and feed interfaces, story interactions, deployment, and CI/CD support. This indicates that the milestone goals were largely achieved and that the project progressed in alignment with its intended MVP scope.

At the same time, the deliverable status also highlights the boundaries of the MVP and the trade-offs made during planning and implementation. Some features originally defined in the broader requirements, such as notifications, reporting and moderation, bookmarks, gamification, timeline view, geolocation radius filtering, and richer media support, were intentionally left incomplete or postponed. In most of these areas, groundwork such as data models, validation rules, or partial backend support has already been prepared, which reduces the expected implementation risk for the final milestone.

From a project planning perspective, the completion of the core MVP deliverables had a positive effect on the overall plan because it allowed the team to establish a working, deployed, and testable system before moving on to more advanced features. This reduced uncertainty for the final milestone and created a stable baseline for integration work. However, the milestone also showed that some initially envisioned features required more time and coordination than expected, especially those involving cross-platform UI work, advanced interaction flows, and additional backend endpoints. As a result, the project plan evolved toward prioritizing core user-facing functionality first and deferring non-critical or higher-complexity features to the final milestone.

In conclusion, the current deliverable status reflects a successful MVP strategy: the project achieved its essential goals, delivered the main user journey in a deployable form, and created a solid technical and documentation foundation for the remaining milestone work. The incomplete deliverables do not indicate a planning failure; rather, they reflect conscious scope control decisions made to ensure that the most critical features were completed with adequate implementation, testing, documentation, and deployment quality.

### UX Design with Focus on Domain-Specific Nature
Link here

### API Documentation 

[API Documentation](https://github.com/bounswe/bounswe2026group4/wiki/API-Documentation)



---

## D6.2 Requirements

This milestone focused on implementing the requirements necessary to deliver the core MVP flow of the platform. Based on the MVP scope and feature requirements mapping, the covered requirements are grouped below by functional area. 

#### 1. User Role and Core Interaction Requirements

The following guest and registered user requirements were fully covered during MVP:

- **1.1.1.1** Unregistered users shall be able to view stories on the map interface.
- **1.1.1.2** Unregistered users shall be able to view stories in feed format.
- **1.1.1.3** Unregistered users shall be able to open and read full story details.
- **1.1.1.4** Unregistered users shall be able to view story metadata.
- **1.1.1.5** Unregistered users shall be able to search locations on the map interface.
- **1.1.1.6** Unregistered users shall be able to filter stories based on metadata.
- **1.1.1.7** Unregistered users shall be able to register/create an account.
- **1.1.1.8** Unregistered users shall have read-only access and shall not be able to perform restricted actions such as like, comment, save, submit, or report stories.

- **1.1.2.1** Registered users shall be able to log in by providing email and password and log out securely.
- **1.1.2.2** Registered users shall be able to create and submit stories.
- **1.1.2.3** Registered users shall be able to edit their own stories.
- **1.1.2.4** Registered users shall be able to like stories.
- **1.1.2.5** Registered users shall be able to comment on stories.
- **1.1.2.10** Registered users shall be able to do everything the unregistered users can do. 

The following user-related requirement was partially covered:

- **1.1.2.7** Registered users shall be able to remove their like, comment and bookmark.  
  MVP coverage includes removing likes and comments, but not bookmark removal, since saved stories/bookmarks were deferred.

- **1.1.2.9** Registered users shall be able to manage their profile information and visibility settings.  
  MVP coverage was limited to a minimal profile implementation centered on username, contribution count, submitted stories, and a limited subset of profile fields. 

#### 2. Authentication and Profile Requirements

The following authentication requirements were fully covered during MVP:

- **1.2.1.1** The system shall require a unique email address during registration.
- **1.2.1.3** The system shall require a unique user name during registration.
- **1.2.1.4** The system shall require a password that meets the specified criteria during registration.
- **1.2.1.5** The system shall require password confirmation during registration.
- **1.2.1.6** The system shall authenticate users via email and password during log-in.
- **1.2.1.7** The system shall allow users to log out of their account.
- **1.2.1.8** The system shall allow users to change their password after logging in.
- **1.2.1.10** The system shall provide meaningful error messages for failed login attempts without exposing personal data. 

The following profile-related requirement was partially covered:

- **1.2.2.1** The system shall allow users to optionally provide and update profile information.  
  Within MVP, this was covered only partially, limited to **bio** support rather than the full profile field set. 

#### 3. Story Display and Discovery Requirements

The following map, feed, and story page requirements were fully covered during MVP:

- **1.3.1.1** The platform shall allow users to select a specific geographic location on the map when creating a story.
- **1.3.1.2** The system shall require users to provide a place name in addition to selecting the geographic location.
- **1.3.1.3** The platform shall display stories on the map, each represented by a pin associated with a specific geographic coordinate.
- **1.3.1.5** Clicking on a pin shall display a short story preview including place name, time information, and story title.
- **1.3.1.6** The map shall support zooming and panning.
- **1.3.1.7** The map shall allow users to open the full story page by clicking on the preview.
- **1.3.1.8** The map shall update displayed stories based on active search queries and filters.

- **1.3.2.1** The platform shall provide a feed view displaying stories in card format.
- **1.3.2.2** Each story card in the feed shall include title, location, date or time period, short preview text, and media indicators.
- **1.3.2.3** The feed shall preserve applied filters and search criteria when a user clicks on a story and returns from the story page.
- **1.3.2.5** The feed shall support continuous scrolling or pagination.

- **1.3.3.1** Selecting a story from the feed or map shall open a dedicated story page.
- **1.3.3.2** The story page shall display the full written narrative.
- **1.3.3.3** The story page shall display story metadata including location, year or approximate time period, contributor name if visible, submission date, number of likes, and comments. 

The following discovery-related requirements were partially covered:

- **1.3.2.4** The feed shall allow sorting by most recent and most popular.  
  MVP supports sorting by **most recent** only; **most popular** was deferred.

- **1.3.5.1** The platform shall allow users to search stories by story title, story narrative text, tags, and location name.  
  MVP coverage includes search by **story title** and **location name** only. Search by narrative text and tags was deferred.

- **1.3.5.2** The system shall support filtering based on time information, location, and tag/topic/theme.  
  MVP supports filtering by **time information** and **location** only. Tag/topic/theme-based filtering was deferred.


- **1.3.5.5** The system shall update map, feed, and timeline results consistently based on active search and filter criteria.  
  MVP covers consistent updates for **map** and **feed**, but not for **timeline**, since the timeline feature was deferred. 

#### 4. Story Submission and Media Requirements

The following submission requirements were fully covered during MVP:

- **1.4.1.1** The system shall require a minimum set of fields for story submission to support authenticity and discoverability.
- **1.4.1.2** The system shall support flexible time resolution for stories.
- **1.4.1.4** The system shall allow users to submit stories associated with locations different from their profile location. 

The following media and lifecycle requirements were partially covered:

- **1.4.2.1** The system shall support story media uploads including images, audio recordings, and video.  
  MVP supports **image uploads only**. Audio and video were deferred.

- **1.4.2.3** The system shall validate media file type and file size during upload.  
  This requirement was covered for image uploads within MVP scope.

- **1.4.2.4** The system shall associate uploaded media with the story record and preserve media metadata needed for rendering.  
  This was covered only for the image-upload flow implemented in MVP.

- **1.4.3.1** The system shall maintain a story status, including at minimum Published and Removed.  
  This requirement was covered at the backend level only during MVP. 

#### 5. Non-Functional Requirements

The following non-functional requirements were fully covered during MVP:

- **2.2.2** All forms shall provide clear validation messages for incorrect or missing inputs.
- **2.4.1** All communication between client and server shall use HTTPS.
- **2.4.2** User passwords shall be stored securely using hashing mechanisms.
- **2.4.3** The system shall enforce role-based authorization for guest, registered user, and admin actions.
- **2.5.1** The platform shall function correctly on modern web browsers (Chrome, Firefox, Edge).
- **2.5.2** The platform shall support responsive layouts for desktop and mobile screen sizes. 

The following non-functional requirements were partially covered:

- **2.1.1** The system shall respond to common user actions within 2 seconds under normal usage conditions.
- **2.1.2** Search and filtering operations shall return results within 2 seconds for typical data sizes.
- **2.1.3** The system shall support at least 100 concurrent active users while maintaining the defined response time requirements.  
  Performance targets were addressed on a best-effort basis during MVP, but were not treated as fully validated completed requirements.

- **2.2.1** The platform shall provide a consistent interface across map, feed, timeline, and story pages.  
  MVP covers consistency across implemented views, but not across the timeline interface, since the timeline feature was deferred. 

#### 6. Explicitly Deferred Requirements

The following requirement groups were explicitly deferred from MVP scope:

- **1.1.2.6** Saved stories / bookmarks
- **1.1.2.8** Reporting stories and comments
- **1.1.2.11** Account deletion with anonymization
- **1.1.3.1–1.1.3.7** Admin moderation functionality
- **1.2.1.2** Email verification via 6-digit code
- **1.2.1.9** Password reset via email
- **1.2.2.2–1.2.3.2** Full profile privacy and public profile display features
- **1.3.4.1–1.3.4.4** Timeline feature
- **1.3.5.3**, **1.3.5.6–1.3.5.11** Advanced filtering, filter reset behavior, and current-location radius filtering
- **1.3.6.1–1.3.6.5** Tag creation, management, and tag-based browsing
- **1.4.2.2** Support for combining multiple media types in a single story beyond the MVP image-only flow
- **1.5.1.1–1.5.1.3** Reporting workflow
- **1.6.1.1–1.6.3.2** Notifications
- **1.7.1–1.7.2.3** Points, badges, and gamification features. 


---

## D6.4 Testing

The full test plan and coverage documentation is available on the wiki: [Test Plan & Coverage](https://github.com/bounswe/bounswe2026group4/wiki/Test-Plan-&-Coverage).

### D6.4.1 Test Plan and Strategy

#### Testing Philosophy

The project follows a **test pyramid** strategy: a broad base of unit tests for models, serializers, and utility functions; a middle layer of integration tests for API endpoints and component interactions; and targeted end-to-end validation through manual demo rehearsals. Every feature pull request must include corresponding tests.

**Core Principles:**
- **Isolation**: Each test is independent — no shared mutable state between test cases. Backend tests use Django's `TransactionTestCase` or `TestCase` with per-test database rollback. Frontend and mobile tests use fresh mock adapters per test.
- **Real database for backend**: Backend tests run against a real MySQL 8.0 instance (not SQLite or mocks) to catch database-specific issues (foreign key constraints, migration problems, charset handling).
- **Fast execution**: Frontend tests complete in ~5.5s, mobile tests in ~5.4s. Backend uses MD5 password hasher in test settings (instead of bcrypt) for faster auth-related tests.
- **User-centric queries**: Frontend and mobile tests use `@testing-library` with queries like `getByRole`, `getByText`, `getByPlaceholderText` rather than implementation-specific selectors, ensuring tests reflect real user interactions.
- **Mocked externals**: API calls are intercepted via `axios-mock-adapter` (frontend) and Jest mocks (mobile) to isolate UI behavior from network dependencies.

#### What We Test Per Layer

**Backend (Django REST Framework):**

| Layer | What is tested | Example |
|-------|---------------|---------|
| Models | Field validation, constraints, defaults, string representations, relationships | `test_story_requires_title`, `test_like_unique_constraint`, `test_user_total_points_default_zero` |
| Serializers | Input validation, field inclusion/exclusion, nested relationships, error messages | `test_register_password_mismatch`, `test_story_serializer_includes_contributor_name` |
| Services | Business logic, point calculations, badge awarding, counter updates | `test_create_story_service`, `test_like_increments_count` |
| Views | HTTP status codes, authentication, permissions, pagination, filtering, error responses | `test_unauthenticated_user_cannot_create_story`, `test_feed_pagination`, `test_search_by_location` |
| Permissions | Role-based access (guest vs registered vs admin), object-level permissions (owner-only edit/delete) | `test_owner_can_delete_story`, `test_non_owner_cannot_update` |
| Validators | Custom validation functions (year range, file size, tag format) | `test_year_range_start_before_end` |

**Frontend (React + Vitest):**

| Layer | What is tested | Example |
|-------|---------------|---------|
| Pages | Full page rendering, form submission flows, API integration, routing, loading/error states | `test_login_submits_credentials`, `test_feed_shows_stories`, `test_submit_story_with_image` |
| Components | Rendering with various props, user interactions (click, type, select), conditional UI | `test_like_button_toggles`, `test_comment_section_posts_comment`, `test_map_renders_markers` |
| UI Primitives | Rendering variants, accessibility, prop handling | `test_loading_skeleton_renders`, `test_error_state_shows_retry` |
| Services | API call construction, token management, interceptor behavior, error handling | `test_api_refreshes_expired_token`, `test_story_service_creates_story` |
| Hooks/Context | State management, side effects, context propagation | `test_auth_context_provides_user`, `test_filter_state_resets_page` |

**Mobile (React Native + Jest):**

| Layer | What is tested | Example |
|-------|---------------|---------|
| Screens | Screen rendering, data loading, user interactions, navigation triggers | `test_feed_screen_loads_stories`, `test_map_screen_renders_markers`, `test_story_screen_shows_comments` |
| Navigation | Role-based routing (guest/user/admin), back stack management, deep linking | `test_guest_sees_auth_screen`, `test_user_sees_feed`, `test_back_navigation` |
| Auth | Login/register flows, token persistence, session handling, auto-refresh | `test_login_stores_tokens`, `test_logout_clears_session` |
| Services/Data | API calls, data mapping, repository pattern, remote data sources | `test_feed_service_fetches_stories`, `test_story_mapper_transforms_api_response` |
| Shared Components | Reusable UI components, filter interactions, search behavior | `test_filter_panel_applies_filters`, `test_search_input_debounces` |

#### CI Pipeline Integration

Tests are enforced via GitHub Actions (`.github/workflows/ci.yml`) with three parallel jobs on every push to `main` and on pull requests:

| Job | Runner | Steps | Dependencies |
|-----|--------|-------|-------------|
| `backend-tests` | Ubuntu, Python 3.12 | `pytest -v` | MySQL 8.0 service container |
| `frontend-checks` | Ubuntu, Node 20 | `npm run lint`, `npm run build` | — |
| `mobile-checks` | Ubuntu, Node 20 | `npm run typecheck`, `npm test -- --runInBand` | — |

#### Test Configuration

| Platform | Config File | Key Settings |
|----------|------------|-------------|
| Backend | `backend/pytest.ini` | `DJANGO_SETTINGS_MODULE=config.settings.test`, pattern: `tests/test_*.py` |
| Backend | `config/settings/test.py` | `DEBUG=False`, MD5PasswordHasher, in-memory email backend |
| Frontend | `frontend/vite.config.js` (inline) | Environment: jsdom, globals: true, CSS: enabled, setup: `src/test/setup.js` |
| Mobile | `mobile/package.json` | Preset: jest-expo, setup: `jest.setup.ts` |

Shared backend test fixtures are defined in `backend/conftest.py`: `user`, `second_user`, `admin_user`, and `story` — providing consistent test data across all apps.

### D6.4.2 Test Execution Reports

#### Results Summary

| Platform | Test Files | Test Functions | Passed | Failed | Duration |
|----------|-----------|---------------|--------|--------|----------|
| Backend | 29 | 569 | 569* | 0 | ~15s (CI) |
| Frontend | 33 | 363 | 362 | 1 | 5.55s |
| Mobile | 28 | 111 | 111 | 0 | 5.43s |
| **Total** | **90** | **1,043** | **1,042** | **1** | — |

\* Backend tests pass in CI (MySQL 8.0 service container). Cannot run locally without Docker.

#### Backend Test Breakdown (569 tests across 29 files)

| App | Test Files | Test Count | What is Covered |
|-----|-----------|------------|-----------------|
| **users** | `test_models`, `test_permissions`, `test_serializers`, `test_services`, `test_views` | 161 | User creation, email validation, password hashing, JWT auth (register/login/logout), token refresh, profile CRUD, privacy controls, role-based permissions |
| **stories** | `test_models`, `test_serializers`, `test_services`, `test_views` | 171 | Story CRUD, field validation (time_type, coordinates, required fields), feed endpoint (sorting, filtering, pagination), map endpoint (bounding box), search endpoint, story deletion with cascade |
| **interactions** | `test_models`, `test_serializers`, `test_services`, `test_views` | 98 | Comment creation/deletion, like/unlike toggle, saved stories, unique constraints (no duplicate likes), Django signal-based counter sync (like_count, save_count), anonymous comment handling on user deletion |
| **media** | `test_models`, `test_serializers`, `test_services`, `test_views` | 37 | Image upload, file type validation (JPEG/PNG), file size tracking, media association with stories, display ordering |
| **common** | `test_exceptions`, `test_permissions`, `test_validators` | 28 | Custom exception classes, permission classes (IsOwnerOrReadOnly, IsAdminUser), year range validator, file size validator |
| **gamification** | `test_models`, `test_services`, `test_views` | 22 | Point transactions (award/deduct), badge criteria (stories_published, points_total), badge awarding, immutable audit log |
| **tags** | `test_models`, `test_views` | 22 | Tag creation, lowercase-dash format validation, story-tag M2M (max 3), denormalized story_count |
| **notifications** | `test_models`, `test_views` | 15 | Notification types (new_comment, new_like, etc.), read/unread status, per-type preferences |
| **reports** | `test_models`, `test_views` | 15 | Report creation, reason enum, status transitions, duplicate prevention (unique constraint per user+story) |

**Commands:**
```bash
# Run backend tests (requires Docker for MySQL)
docker compose run --rm web pytest -v

# Run with coverage
docker compose run --rm web pytest -v --cov=apps --cov-report=html
```

#### Frontend Test Breakdown (363 tests across 33 files)

| Category | Test Files | Count | What is Covered |
|----------|-----------|-------|-----------------|
| **Pages** | `FeedPage`(20), `LoginPage`(18), `RegisterPage`(23), `SubmitStoryPage`(16), `StoryDetailPage`(37), `ProfilePage`(9), `MapPage`(6), `NotFoundPage`(5) | 134 | Full page rendering, form validation (email, password strength, required fields), API integration (success/error flows), navigation/routing, loading/error/empty states, authenticated vs guest behavior |
| **Components** | `CommentSection`(25), `StoryCard`(22), `SearchFilter`(11), `FilterPanel`(10), `AppLayout`(10), `LikeButton`(9), `SearchBar`(9), `MapView`(9), `MapPicker`(6), `ActiveFilters`(13), `StoryDetailMap`(4), `StoryPopup`(3), `ProtectedRoute`(3) | 134 | Component rendering, user interactions (click/type/submit), conditional rendering, prop handling, accessibility, responsive behavior |
| **UI Primitives** | `EmptyState`(8), `ErrorState`(8), `Toaster`(7), `LoadingSpinner`(6), `LoadingSkeleton`(5) | 34 | Variant rendering, message customization, retry callbacks, accessibility |
| **Services** | `storyService`(19), `api`(9), `tokenStore`(8), `authService`(6) | 42 | API call construction, request/response handling, token storage/retrieval, interceptor-based token refresh, error propagation |
| **Context/Hooks** | `useFilterState`(9), `AuthContext`(8), `useAuth`(2) | 19 | Auth state management, filter state transitions, page reset on filter change, context propagation |

**Commands:**
```bash
# Run frontend tests
cd frontend && npm run test:run

# Run with UI (watch mode)
cd frontend && npm run test
```

#### Mobile Test Breakdown (111 tests across 28 files)

| Category | Test Files | Count | What is Covered |
|----------|-----------|-------|-----------------|
| **Screens** | `StoryScreen`(15), `FeedScreen`(13), `MapScreen`(8), `ProfileScreen`(5), `SubmissionScreen`(3) | 44 | Screen rendering, data loading from API, user interactions, navigation triggers, loading/error states |
| **Navigation** | `RootNavigator`(9), `linking`(2) | 11 | Role-based routing (guest → auth screen, user → feed/map, admin → moderation), back stack management, Android back button, deep link configuration |
| **Auth** | `AuthContext`(9), `AuthFormCard`(2) | 11 | Login/register flows, token persistence in secure storage, session restoration, auto-refresh on 401, logout cleanup |
| **Services/Data** | `storyService`(4), `userService`(3), `StoryRepository`(3), `storyMappers`(2), `feedRemoteSource`(2), `feedService`(1), `MapRepository`(1), `client`(1) | 17 | API calls, data transformation (API → domain models), repository pattern, error handling |
| **Shared UI** | `FilterPanel`(4), `EmptyState`(3), `ErrorState`(3), `LoadingSkeleton`(3), `NotFoundPage`(3), `FilterChips`(2), `SearchInput`(2), `Toast`(2), `Loader`(2) | 24 | Component rendering, filter application/removal, search debounce, state display variants |
| **Hooks** | `useDebounce`(1) | 1 | Timer-based debounce behavior |

**Commands:**
```bash
# Run mobile tests
cd mobile && npm test

# Run specific test file
cd mobile && npm test -- StoryScreen
```

### D6.4.3 Impact Analysis

#### Coverage

The test suite covers **1,043 test functions** across 90 test files and ~13,160 lines of test code, spanning all three platforms.

**Backend Coverage (569 tests):**
- All 8 Django apps have dedicated test files covering every architectural layer (models → serializers → services → views)
- All 20 active API endpoints are tested for success cases, validation errors, permission checks, and edge cases
- Database constraints (unique, foreign key, cascade delete) are explicitly verified
- Django signals for counter synchronization (like_count, save_count) are tested for consistency
- Custom permission classes tested for all role combinations (guest, registered, owner, admin)

**Frontend Coverage (363 tests):**
- All 8 pages have dedicated test suites covering rendering, form flows, and API integration
- All 13 interactive components tested for user interactions and conditional rendering
- All 5 UI primitives tested for variant rendering and accessibility
- All 4 API services tested for request construction and error handling
- Token refresh interceptor tested for automatic retry on 401 responses
- Filter state management tested for URL synchronization and page reset behavior

**Mobile Coverage (111 tests):**
- All 5 main screens tested for rendering and data loading
- Role-based navigation tested for all 3 user roles (guest, registered, admin)
- Auth flow tested end-to-end: login → token storage → session restore → refresh → logout
- Repository pattern tested at data, mapper, and service layers
- Shared UI components and filter system tested for consistent behavior across map and feed

#### Bugs Detected Through Testing

1. **Token refresh race condition** ([#344](https://github.com/bounswe/bounswe2026group4/pull/344), [#348](https://github.com/bounswe/bounswe2026group4/pull/348)) — Both frontend and mobile had issues where expired JWT access tokens caused automatic logouts instead of silently refreshing. The frontend interceptor was not correctly queuing concurrent requests during refresh, and mobile was not persisting the new access token after refresh. Detected through integration testing of the auth flow and user reports during demo rehearsal. **Fix:** Added Axios response interceptor that catches 401 errors, calls `/auth/token/refresh/`, retries the original request with the new token, and queues concurrent requests to avoid duplicate refresh calls.

2. **CORS misconfiguration** ([#148](https://github.com/bounswe/bounswe2026group4/pull/148)) — Frontend API calls were blocked by the browser with "No 'Access-Control-Allow-Origin' header" errors. The Django backend had no CORS configuration. Caught immediately during the first frontend-backend integration test. **Fix:** Added `django-cors-headers` middleware with `CORS_ALLOW_ALL_ORIGINS = True` for development.

3. **Media file 404s** ([#298](https://github.com/bounswe/bounswe2026group4/pull/298)) — Uploaded story images returned HTTP 404 in the development environment. Django's `MEDIA_URL` and `MEDIA_ROOT` were configured, but the URL patterns for serving media files in development were missing. Discovered through the story detail page tests expecting images to render. **Fix:** Added `static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)` to URL patterns when `DEBUG=True`.

4. **Map pin display limit** ([#346](https://github.com/bounswe/bounswe2026group4/pull/346)) — The map view was silently capping the number of visible story pins due to a low default limit in the API query. With only a few pins showing, the map appeared empty for locations with many stories. Discovered during user acceptance testing with populated data. **Fix:** Increased the maximum number of returned map markers to 100.

5. **Navigation conflicts** ([#247](https://github.com/bounswe/bounswe2026group4/pull/247), [#338](https://github.com/bounswe/bounswe2026group4/pull/338)) — The FeedPage component had its own navigation header that overlapped with the AppLayout navbar, causing duplicate controls and broken routing on small viewports. Caught through `AppLayout` component tests and manual mobile viewport testing. **Fix:** Removed the duplicate navigation from FeedPage and consolidated all navigation into AppLayout.

6. **Missing username in story endpoints** ([#270](https://github.com/bounswe/bounswe2026group4/pull/270)) — Story API responses did not include the contributor's username, forcing the frontend to make separate API calls for each story to show the author name. Discovered when frontend `StoryCard` tests expected a `contributor_name` field. **Fix:** Added `contributor_name` as a read-only field to `StorySerializer`.

7. **Mobile filter panel bugs** ([#329](https://github.com/bounswe/bounswe2026group4/pull/329)) — Multiple filter-related UX issues: year input accepted invalid values, filter state was shared between map and feed views (filtering on map also filtered the feed), and resetting filters didn't clear the search text. Discovered through `FilterPanel` and `SearchInput` tests. **Fix:** Separated filter state per scope (map vs feed), added year input validation, and connected reset to clear all state.

8. **Mobile map pin drops** ([#302](https://github.com/bounswe/bounswe2026group4/pull/302)) — Story pins on the mobile map were not rendering because the marker component was receiving coordinates as strings instead of numbers. Caught through `MapScreen` tests. **Fix:** Added numeric type coercion in the map data mapper.

#### Readiness

**Functional readiness:** All core MVP features are implemented, tested, and deployed. The test suite of 1,043 tests provides confidence that authentication, story CRUD, map/feed views, search/filter, interactions (like/comment), image upload, and user profiles work correctly across all three platforms.

**Test infrastructure readiness:** The CI pipeline automatically validates backend tests and mobile tests on every PR. Frontend lint and build checks run in CI; frontend tests run locally. All tests complete in under 15 seconds per platform, enabling fast iteration.

**Known gaps for final milestone:**
- Backend models for tags, gamification, notifications, reports, and moderation are implemented and tested at the model layer, but their API endpoints are not yet wired — reducing implementation risk for the next phase since the data layer is already validated.
- Timeline view (strongly requested by evaluator) and admin panel are not started and will need new test suites.
- Frontend test execution should be added to the CI pipeline to match backend and mobile coverage.
- The single failing frontend test (locale-dependent date formatting) should be fixed by using locale-independent assertions.

---

## D6.5 Planning and Team Process

### Description

The team of 8 members was organized into three sub-teams from the start of the semester and operated under a shared set of documented processes throughout the project.

The process was centered around:

- **GitHub issues and pull requests** as the main technical coordination mechanism — all tasks were tracked as issues, all changes went through PRs with at least 1 required approval before merge, and no direct pushes to `main` were permitted
- **Google Meets** for weekly Monday evening full-team meetings (9 held across the semester), covering progress updates, blockers, and planning for the upcoming period
- **Sub-team meetings** held as needed for detailed technical coordination within frontend, backend, and mobile groups (7 sub-team meetings documented)
- **Wiki-based documentation** for planning, meeting notes, customer feedback, scenarios, and milestone artifacts — kept current throughout the semester
- **Structured branching and commit conventions** (`feat/`, `fix/`, `refactor/`, `docs/` prefixes; `type: description` commit format) enforced across all sub-teams

Planning was organized in two phases. The MVP was planned in a [3-week sprint](https://github.com/bounswe/bounswe2026group4/wiki/MVP-Milestone-Planing) (March 15 – April 6) with explicit in-scope / out-of-scope decisions, a risk register, and a Definition of Done. An internal [Core Implementation Complete gate](https://github.com/bounswe/bounswe2026group4/wiki/Core-Implementation-Complete-Milestone) was set for April 2 to confirm all core features were working before the polish and deployment phase. The final milestone was planned in a [5-week sprint](https://github.com/bounswe/bounswe2026group4/wiki/Final-Milestone-Plan) with weekly gates (FM1–FM5) covering all remaining features. One process adjustments were made during the semester: Oğuz Semih Arık transferred from the backend team to the mobile team due to imbalanced workloads. Minor scope changes happened in the Milestone plans which were all documented in the related wiki pages.

### Evaluation

**Version Control**

Every change followed the same path: GitHub issue → named branch (`feat/`, `fix/`) → PR with at least 1 approval → merge, with direct pushes to `main` blocked. The review policy paid off in concrete terms — it caught a CORS misconfiguration, image 404s from missing media URL patterns, a duplicate navbar overlapping the app layout, and map pins rendering as strings instead of numbers on mobile, none of which reached production. Commit conventions (`type: description`) kept the history readable across three platforms.

**Project Management**

Running web, mobile, and backend in parallel required explicit planning. The MVP was structured as a 3-week sprint with an internal April 2 gate (Core Implementation Complete) to confirm all end-to-end flows worked before the deployment phase began. Deferred features were listed by name with documented rationale — not vaguely cut — so scope stayed stable in the final sprint. Nine full-team and seven sub-team meetings were held across the semester, all documented on the wiki. Ownership was tracked via the Responsibility Assignment Matrix.

**Collaboration**

The communication plan required that decisions made verbally be written back to GitHub — no undocumented decisions. The MVP demo was prepared as a structured operation: assigned presenter roles, a timed 8-minute script built around a single narrative scenario (Eski Çınar Parkı), pre-seeded live data, and a documented fallback plan for each failure mode. This specificity in demo preparation directly shaped the positive evaluator feedback.

**Design Tools**

UML artifacts (4 use-case diagrams, 1 class diagram, 8 per-member sequence diagrams) were authored in PlantUML and committed to the wiki, keeping them version-controlled alongside the code. The same scenarios written for requirements elicitation drove the mockups — and one of them (Eski Çınar Parkı) became the narrative spine of the MVP demo, giving the design artifacts continuity all the way through to presentation day.

**Development Stack**

- **Frontend:** React 19 (Vite) + Tailwind CSS + shadcn/ui + Leaflet
- **Mobile:** React Native (Expo 54) + react-native-maps
- **Backend:** Django 4.2 (DRF) + MySQL 8.0 + JWT
- **Deployment:** Docker Compose, Nginx, DigitalOcean VPS, HTTPS

**Testing**

1,043 automated tests across three platforms: 569 backend (pytest against a real MySQL instance via Docker — intentionally not mocked, to catch migration and constraint issues), 363 frontend (Vitest + Testing Library), 111 mobile (jest-expo). The suite caught a JWT refresh race condition independently on both frontend and mobile, and a missing `contributor_name` field in story serializers that would have forced redundant API calls on every feed render. All three core user flows were verified manually on the production URL before the demo.

**Reflection**

What worked well:

- The PR review policy and named scope boundary kept quality high and the final sprint focused — buffer days were spent on polish, not on firefighting integration failures.
- The CI/CD pipeline made deployment automatic on merge to main; Docker environment parity meant production behavior matched local development throughout.
- Sub-team ownership with documented API contracts let frontend, backend, and mobile progress in parallel without waiting on each other.

Areas for improvement:

- Most implementation compressed into the last two weeks of the sprint; workload should be distributed earlier, and team members should flag overloaded tasks sooner so others can step in before it compounds.
- API shape mismatches (e.g., missing `contributor_name`, token refresh race condition) surfaced only at integration or test time. A shared OpenAPI contract agreed before frontend and mobile begin consuming endpoints would catch these earlier.
- Frontend unit tests ran locally but were not enforced in CI during the MVP phase. This is a committed fix for the final milestone, not a deferred one.

### Links to Screenshots and Documents

- [Communication Plan](https://github.com/bounswe/bounswe2026group4/wiki/Communication-Plan)
- [Development Workflow Documentation](https://github.com/bounswe/bounswe2026group4/wiki/Development-Workflow-Documentation)
- [MVP Milestone Plan](https://github.com/bounswe/bounswe2026group4/wiki/MVP-Milestone-Planing)
- [Final Milestone Plan](https://github.com/bounswe/bounswe2026group4/wiki/Final-Milestone-Plan)
- [Responsibility Assignment Matrix](https://github.com/bounswe/bounswe2026group4/wiki/Responsibility-Assignment-Matrix)
- [MVP Demo Plan](https://github.com/bounswe/bounswe2026group4/wiki/MVP-Demo-Plan)
- [Test Plan & Coverage](https://github.com/bounswe/bounswe2026group4/wiki/Test-Plan-&-Coverage)
- [Core Implementation Complete Milestone](https://github.com/bounswe/bounswe2026group4/wiki/Core-Implementation-Complete-Milestone)
- [Weekly Meeting Notes (1–9)](https://github.com/bounswe/bounswe2026group4/wiki/Weekly-Meeting-1)
- [Sub-team Meeting Notes](https://github.com/bounswe/bounswe2026group4/wiki/Backend-Team-Meeting-1)

---

# D7. Individual Contributions

---

## 1. Omer Faruk Celik

- **Subgroup:** Frontend
- **Responsibilities:** Frontend development lead, UI/UX implementation, frontend architecture setup

### Main Contributions

- Set up the initial frontend project structure with React + Vite + shadcn/ui + Tailwind CSS.
- Implemented the authentication system: login page, auth context, protected routes, and session persistence across page refreshes.
- Built the interactive map view with Leaflet, story pins, and preview popups.
- Created the story submission form with an interactive map pin picker and image upload support.
- Implemented the user profile page displaying the user's submitted stories.
- Built the responsive app layout shell with navigation bar.
- Added the story deletion flow with confirmation dialog.
- Implemented the automatic token refresh interceptor to prevent session drops on token expiry.
- Created the detailed testing plan document for the project.

### Significant Issues

**Code-Related:**

| Issue | Description |
|-------|-------------|
| [#157](https://github.com/bounswe/bounswe2026group4/issues/157) | Story submission form with map pin picker and image upload -- core feature enabling users to create stories with geographic locations |
| [#156](https://github.com/bounswe/bounswe2026group4/issues/156) | Interactive map view with story pins and preview popups -- the primary interface for the platform |
| [#152](https://github.com/bounswe/bounswe2026group4/issues/152) | Auth context, protected routes, and logout -- security infrastructure for the frontend |

**Non-Code-Related:**

| Issue | Description |
|-------|-------------|
| [#170](https://github.com/bounswe/bounswe2026group4/issues/170) | Created detailed testing plan for the project |
| [#305](https://github.com/bounswe/bounswe2026group4/issues/305) | Finalized RAM (Responsibility Assignment Matrix) document |
| [#68](https://github.com/bounswe/bounswe2026group4/issues/68) | Created sequence diagram for viewing story on timeline |

### Pull Requests

| PR | Title | Changes |
|----|-------|---------|
| [#128](https://github.com/bounswe/bounswe2026group4/pull/128) | Create initial frontend folder structure with React + Vite + shadcn/ui | +3,664 / -0 |
| [#142](https://github.com/bounswe/bounswe2026group4/pull/142) | Implement login page | +1,721 / -34 |
| [#235](https://github.com/bounswe/bounswe2026group4/pull/235) | Auth context, protected routes, and logout | +808 / -49 |
| [#239](https://github.com/bounswe/bounswe2026group4/pull/239) | App layout shell with responsive navigation | +954 / -27 |
| [#248](https://github.com/bounswe/bounswe2026group4/pull/248) | User profile page with submitted stories | +277 / -3 |
| [#249](https://github.com/bounswe/bounswe2026group4/pull/249) | Interactive map view with story pins and preview popups | +432 / -3 |
| [#250](https://github.com/bounswe/bounswe2026group4/pull/250) | Story submission form with map pin picker and image upload | +824 / -18 |
| [#290](https://github.com/bounswe/bounswe2026group4/pull/290) | Persist auth session across page refresh | +93 / -4 |
| [#332](https://github.com/bounswe/bounswe2026group4/pull/332) | Story deletion flow on frontend | +1,912 / -143 |
| [#344](https://github.com/bounswe/bounswe2026group4/pull/344) | Automatic token refresh interceptor (fixed token expiry causing logouts) | +194 / -6 |

**Reviews:**
Reviewed 12 PRs including: [#346](https://github.com/bounswe/bounswe2026group4/pull/346), [#339](https://github.com/bounswe/bounswe2026group4/pull/339), [#314](https://github.com/bounswe/bounswe2026group4/pull/314), [#296](https://github.com/bounswe/bounswe2026group4/pull/296), [#291](https://github.com/bounswe/bounswe2026group4/pull/291), [#275](https://github.com/bounswe/bounswe2026group4/pull/275), [#262](https://github.com/bounswe/bounswe2026group4/pull/262), [#247](https://github.com/bounswe/bounswe2026group4/pull/247), [#238](https://github.com/bounswe/bounswe2026group4/pull/238), [#232](https://github.com/bounswe/bounswe2026group4/pull/232), [#146](https://github.com/bounswe/bounswe2026group4/pull/146)

### Tests

- Frontend test infrastructure setup.
- Tests for LoginPage, AuthContext, ProtectedRoute, and api service (token interceptor).
- Test files located in `frontend/src/__tests__/`.

### Additional Information

- Designed the frontend architecture with a services layer (authService, storyService, interactionService, userService) and reusable hooks (useAuth, useDebounce, useFilterState).
- Reviewed frontend PRs from Sezin and cross-reviewed mobile and backend PRs.

---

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

## Aysu Keskin (Backend / DevOps Support)

### 1. Responsibilities:
I took an active role in several core parts of the project, mainly focusing on backend development while also contributing to DevOps-related work. Alongside implementation, I was involved in technical decision-making, coordination between development and planning activities, and various design and documentation efforts throughout the project.

### 2. Main Contributions:
* Set up the initial Django backend architecture and project structure.
* Implemented the project’s core authentication and authorization backend.
* Developed major story discovery endpoints, including the feed, search, and map APIs.
* Added essential user/account and interaction flows such as /users/me/, comments, story deletion, and token refresh.
* Improved API responses for frontend integration by adding contributor, media, and interaction-related fields, and fixed related performance issues.
* Supported backend infrastructure and team workflow through Docker setup, .gitignore, and CORS configuration.
* Contributed significantly to the creation and refinement of the requirements document by helping shape its core structure and expanding it with many new and more detailed requirement items.
* Contributed to the identification and refinement of the elicitation questions, and took part in the preparation and execution of the customer and stakeholder meeting process.
* Played a major role in the project’s class diagram work, from early development to the preparation of the final consolidated version.
* Contributed to other system design tasks, including the preparation of the main use case diagram, scenario and mock-up development, and sequence diagram creation.
* Prepared and documented key planning artifacts throughout the project, including the MVP Milestone Plan, the Core Implementations Done milestone planning, and the Final Milestone Plan, helping define their scope, structure, and execution clearly.
* Defined and documented team conventions for branches, commits, and pull request workflows.
* Prepared API documentation to support development, integration, and project documentation needs.

### 3. Significant Issues (Top 3 per category):

#### Code-Related:
* [Issue #117](https://github.com/bounswe/bounswe2026group4/issues/117): Implement authentication endpoints for registration, login, and logout, forming the initial secure access flow of the backend.
* [Issue #140](https://github.com/bounswe/bounswe2026group4/issues/140): Implement the public story feed endpoint, which became one of the core discovery APIs of the platform.
* [Issue #267](https://github.com/bounswe/bounswe2026group4/issues/267): Implement comment endpoints for stories, adding one of the main interaction features of the platform.

#### Non-Code-Related / Coordination / Infrastructure-Supporting:
* [Issue #31](https://github.com/bounswe/bounswe2026group4/issues/31): Finalize the initial project requirements, helping define the main structure of the requirements document and refine the system’s functional and non-functional requirements in a more detailed and testable way.
* [Issue #100](https://github.com/bounswe/bounswe2026group4/issues/100): Prepare the MVP Milestone Planning & Documentation, defining the MVP scope, core user flows, weekly execution plan, and overall milestone expectations for the team.
* [Issue #187](https://github.com/bounswe/bounswe2026group4/issues/187): Prepare and document the Final Milestone plan page, structuring the final implementation phase with its goals, sprint breakdown, risks, testing strategy, and completion criteria.
* 

### 4. Pull Requests:
* [PR #345](https://github.com/bounswe/bounswe2026group4/pull/345): Added the JWT token refresh endpoint (POST /auth/token/refresh/) and completed the authentication flow with refresh-token support.
    * Added tests for valid refresh tokens, invalid refresh tokens, blacklisted token reuse, and token rotation behavior. - [`backend/apps/users/tests/test_views.py`](https://github.com/bounswe/bounswe2026group4/blob/main/backend/apps/users/tests/test_views.py)
* [PR #321](https://github.com/bounswe/bounswe2026group4/pull/321): Added backend delete support for stories by implementing DELETE /stories/<pk>/.
    * Added service- and API-level tests for successful deletion, permission handling, nonexistent stories, and correct 204 No Content behavior. - [`backend/apps/stories/tests`](https://github.com/bounswe/bounswe2026group4/tree/main/backend/apps/stories/tests)
* [PR #271](https://github.com/bounswe/bounswe2026group4/pull/271): Fixed story detail media serialization and added frontend-needed fields such as media_items, user_has_liked, and user_has_saved.
    * Added tests for media serialization, empty/non-empty media cases, ordering, absolute URL generation, and authenticated interaction-state behavior. - [`backend/apps/stories/tests`](https://github.com/bounswe/bounswe2026group4/tree/main/backend/apps/stories/tests)
* [PR #270](https://github.com/bounswe/bounswe2026group4/pull/270): Added contributor_name to StorySerializer so the frontend could directly access contributor display information.
    * Added serializer tests for visible contributor, hidden contributor, and anonymized user cases. - [`backend/apps/stories/tests`](https://github.com/bounswe/bounswe2026group4/tree/main/backend/apps/stories/tests)
* [PR #261](https://github.com/bounswe/bounswe2026group4/pull/261): Implemented the story map endpoint (GET /stories/map/) with a lightweight serializer for map-based discovery.
    * Added serializer and endpoint tests for pagination, filtering, published-story visibility, and invalid year-range handling. - [`backend/apps/stories/tests`](https://github.com/bounswe/bounswe2026group4/tree/main/backend/apps/stories/tests)
* [PR #259](https://github.com/bounswe/bounswe2026group4/pull/259): Implemented authenticated self-profile endpoints (GET /users/me/, PATCH /users/me/).
    * Added tests for successful profile retrieval/update, unauthenticated access, invalid payloads, and protected-field update attempts. - [`backend/apps/users/tests`](https://github.com/bounswe/bounswe2026group4/tree/main/backend/apps/users/tests)
* [PR #237](https://github.com/bounswe/bounswe2026group4/pull/237): Implemented the public story search endpoint (GET /stories/search/) with validation and pagination.
    * Added serializer, service, and view tests for required query validation, blank queries, case-insensitive matching, and published-story filtering. - [`backend/apps/stories/tests`](https://github.com/bounswe/bounswe2026group4/tree/main/backend/apps/stories/tests)
* [PR #236](https://github.com/bounswe/bounswe2026group4/pull/236): Implemented the public story feed endpoint (GET /stories/feed/) with pagination, sorting, and filters. - **Resolved merge conflicts** in overlapping story-module files while preserving the intended feed functionality.
    * Added serializer, service, and view tests for pagination, sorting, location/year filters, and visibility rules. - [`backend/apps/stories/tests`](https://github.com/bounswe/bounswe2026group4/tree/main/backend/apps/stories/tests)
* [PR #222](https://github.com/bounswe/bounswe2026group4/pull/222): Implemented story comment endpoints (POST /stories/:id/comments/, DELETE /comments/:id/).
    * Added tests for comment creation, deletion, validation, authorization, and invalid story/comment IDs. - [`backend/apps/interactions/tests`](https://github.com/bounswe/bounswe2026group4/tree/main/backend/apps/interactions/tests)
* [PR #148](https://github.com/bounswe/bounswe2026group4/pull/148): Configured django-cors-headers for local development and fixed frontend-to-backend CORS issues.
    * Verified that frontend requests from http://localhost:5173 could reach the backend successfully during local development. - No dedicated test file; manually verified in the development environment.
* [PR #139](https://github.com/bounswe/bounswe2026group4/pull/139): Implemented the initial Story model and activated the stories app as the foundation of story-related backend features.
    * Added model tests for valid creation, default values, nullable user relation, and choice-field behavior. - [`backend/apps/stories/tests/test_models.py`](https://github.com/bounswe/bounswe2026group4/blob/main/backend/apps/stories/tests/test_models.py)
* [PR #132](https://github.com/bounswe/bounswe2026group4/pull/132): Added the initial Dockerized backend setup, including Dockerfile, entrypoint, and supporting configuration.
    * No feature-level automated tests were needed; verified that the backend could run in the intended containerized setup. - No dedicated test file.
* [PR #127](https://github.com/bounswe/bounswe2026group4/pull/127): Added reusable permission classes and profile access control for role-based and ownership-based authorization.
    * Added tests for IsRegisteredUser, IsAdminUser, IsGuest, IsOwnerOrAdmin, and CanManageOwnProfile. - [`backend/common/tests/test_permissions.py`](https://github.com/bounswe/bounswe2026group4/blob/main/backend/common/tests/test_permissions.py), [`backend/apps/users/tests/test_permissions.py`](https://github.com/bounswe/bounswe2026group4/blob/main/backend/apps/users/tests/test_permissions.py)
* [PR #126](https://github.com/bounswe/bounswe2026group4/pull/126): Implemented the initial authentication flow with registration, login, and logout using JWT-based authentication.
    * Added tests for model, serializer, service, and endpoint behavior covering valid/invalid registration and login flows, token handling, and logout behavior. - [`backend/apps/users/tests/test_models.py`](https://github.com/bounswe/bounswe2026group4/blob/main/backend/apps/users/tests/test_models.py), [`backend/apps/users/tests/test_serializers.py`](https://github.com/bounswe/bounswe2026group4/blob/main/backend/apps/users/tests/test_serializers.py), [`backend/apps/users/tests/test_services.py`](https://github.com/bounswe/bounswe2026group4/blob/main/backend/apps/users/tests/test_services.py), [`backend/apps/users/tests/test_views.py`](https://github.com/bounswe/bounswe2026group4/blob/main/backend/apps/users/tests/test_views.py)
* [PR #125](https://github.com/bounswe/bounswe2026group4/pull/125): Added the initial .gitignore file to improve repository hygiene and prevent unnecessary files from being tracked.
    * Verified ignored file patterns and repository cleanliness. - No dedicated test file.
* [PR #111](https://github.com/bounswe/bounswe2026group4/pull/111): Set up the initial Django backend project structure with separated settings and domain-based apps.
    * Verified that the intended backend structure, placeholder files, and settings organization were created correctly. - No dedicated test file.
* [PR #105](https://github.com/bounswe/bounswe2026group4/pull/105): Restored missing button paths in handler.js after a merge-related regression. - Resolved a conflict/regression caused by merge handling in the stub-app branch.
    * Verified that the affected buttons routed correctly again after the fix. - No dedicated test file.
* [PR #88](https://github.com/bounswe/bounswe2026group4/pull/88): Implemented my individual stub-app task by adding a currency-rates page backed by a public API.
    * Verified correct button navigation and successful rendering of API-fetched exchange rate data. - No dedicated test file.


#### Reviewed / Merged
* [PR #334](https://github.com/bounswe/bounswe2026group4/pull/334): Reviewed and merged the README rewrite that improved deployment and platform setup documentation.
* [PR #304](https://github.com/bounswe/bounswe2026group4/pull/304): Reviewed and merged the CD workflow for automated production deployment.
* [PR #298](https://github.com/bounswe/bounswe2026group4/pull/298): Reviewed and merged the backend media display API fix that was important for frontend integration.
* [PR #288](https://github.com/bounswe/bounswe2026group4/pull/288): Reviewed and merged the production Docker Compose setup and environment template.
* [PR #287](https://github.com/bounswe/bounswe2026group4/pull/287): Reviewed and merged the nginx reverse proxy configuration for production deployment.
* [PR #286](https://github.com/bounswe/bounswe2026group4/pull/286): Reviewed and merged the production backend Dockerfile and entrypoint setup for deployment readiness.
* [PR #285](https://github.com/bounswe/bounswe2026group4/pull/285): Reviewed and merged the production Django settings work, including environment-based host/origin configuration, WhiteNoise integration, SSL/proxy handling, and secure production settings.
* [PR #276](https://github.com/bounswe/bounswe2026group4/pull/276): Reviewed and merged the story comments listing endpoint (GET /stories/{id}/comments/).
* [PR #243](https://github.com/bounswe/bounswe2026group4/pull/243): Reviewed and merged the image upload endpoint for story media.
* [PR #242](https://github.com/bounswe/bounswe2026group4/pull/242): Reviewed and merged the story like/unlike endpoint implementation.
* [PR #149](https://github.com/bounswe/bounswe2026group4/pull/149): Reviewed and **finalized the implementation** by contributing the last commit that completed the Story CRUD work with visibility fixes, service-layer additions, and missing tests.
* [PR #144](https://github.com/bounswe/bounswe2026group4/pull/144): Reviewed and merged the initial MySQL database setup and the full backend schema/model work. - **Resolved merge conflicts**, especially around the Story model, while preserving the useful parts of overlapping implementations.
* [PR #134](https://github.com/bounswe/bounswe2026group4/pull/134): Reviewed and approved the CI pipeline work that added backend and frontend checks to improve repository reliability.
* [PR #27](https://github.com/bounswe/bounswe2026group4/pull/27): Reviewed and merged the YAML issue-template bug fix.
* [PR #24](https://github.com/bounswe/bounswe2026group4/pull/24): Reviewed and merged the issue template improvements, including the addition of the quick_issue template.

### 5. Additional Information
* I contributed significantly to the **MVP demo planning** process by thinking through and documenting the demo flow in detail, preparing the story used during the presentation, and adding mock stories to the application to make the demo smoother and more effective.
* I contributed to the project’s visual identity by helping choose the project name and designing logo assets for the wiki, mobile app, and web app.

---

## 4. Kemal Mahmutogullari

- **Subgroup:** Backend + DevOps
- **Responsibilities:** Backend development, DevOps/infrastructure, deployment, CI/CD pipeline, database setup

### Main Contributions

- Set up the complete CI/CD pipeline (GitHub Actions for automated tests + auto-deploy on merge).
- Provisioned and configured the production VPS on DigitalOcean.
- Created the production Docker setup (`docker-compose.prod.yml`, Nginx reverse proxy, production Dockerfile).
- Configured Nginx with SSL (HTTPS via Let's Encrypt).
- Implemented the CD pipeline for automatic deployment on merge to main.
- Set up the initial MySQL database.
- Implemented like/unlike endpoints for stories.
- Implemented the image upload endpoint for story media.
- Implemented the public user profile endpoint.
- Added `GET /stories/{id}/comments/` endpoint.
- Wrote comprehensive README with deployment guide.
- Simplified and created GitHub issue templates early in the project.

### Significant Issues

**Code-Related:**

| Issue | Description |
|-------|-------------|
| [#281](https://github.com/bounswe/bounswe2026group4/issues/281) | Provision VPS and deploy MVP stack -- made the application publicly accessible |
| [#303](https://github.com/bounswe/bounswe2026group4/issues/303) | Add CD pipeline to auto-deploy main to production -- automated deployment workflow |
| [#171](https://github.com/bounswe/bounswe2026group4/issues/171) | Implement like endpoints for stories -- key interaction feature |

**Non-Code-Related:**

| Issue | Description |
|-------|-------------|
| [#2](https://github.com/bounswe/bounswe2026group4/issues/2) | Created initial issue templates for the repository |
| [#103](https://github.com/bounswe/bounswe2026group4/issues/103) | Added Pull Request template |
| [#42](https://github.com/bounswe/bounswe2026group4/issues/42) | Arranged meeting with stakeholder Utkan Gezer |

### Pull Requests

| PR | Title | Changes |
|----|-------|---------|
| [#18](https://github.com/bounswe/bounswe2026group4/pull/18) | Added issue templates | +259 / -0 |
| [#24](https://github.com/bounswe/bounswe2026group4/pull/24) | Simplified issue templates and added quick_issue | +121 / -144 |
| [#27](https://github.com/bounswe/bounswe2026group4/pull/27) | YAML template bug fix | +31 / -11 |
| [#134](https://github.com/bounswe/bounswe2026group4/pull/134) | CI pipeline for backend tests and frontend checks | +113 / -0 |
| [#144](https://github.com/bounswe/bounswe2026group4/pull/144) | Initial MySQL database setup | +2,313 / -50 |
| [#242](https://github.com/bounswe/bounswe2026group4/pull/242) | Like/unlike endpoints for stories | +285 / -14 |
| [#243](https://github.com/bounswe/bounswe2026group4/pull/243) | Image upload endpoint for story media | +503 / -6 |
| [#244](https://github.com/bounswe/bounswe2026group4/pull/244) | Public user profile endpoint | +405 / -6 |
| [#276](https://github.com/bounswe/bounswe2026group4/pull/276) | GET /stories/{id}/comments/ endpoint | +177 / -7 |
| [#285](https://github.com/bounswe/bounswe2026group4/pull/285) | Production Django settings | +40 / -1 |
| [#286](https://github.com/bounswe/bounswe2026group4/pull/286) | Production backend Dockerfile and entrypoint | +56 / -0 |
| [#287](https://github.com/bounswe/bounswe2026group4/pull/287) | Nginx reverse proxy for production | +86 / -0 |
| [#288](https://github.com/bounswe/bounswe2026group4/pull/288) | Production docker-compose and environment template | +85 / -0 |
| [#304](https://github.com/bounswe/bounswe2026group4/pull/304) | CD workflow to auto-deploy main to production | +38 / -0 |
| [#334](https://github.com/bounswe/bounswe2026group4/pull/334) | README with deployment guide | +212 / -37 |

**Reviews:**
Reviewed 14 PRs including: [#345](https://github.com/bounswe/bounswe2026group4/pull/345), [#321](https://github.com/bounswe/bounswe2026group4/pull/321), [#271](https://github.com/bounswe/bounswe2026group4/pull/271), [#270](https://github.com/bounswe/bounswe2026group4/pull/270), [#261](https://github.com/bounswe/bounswe2026group4/pull/261), [#259](https://github.com/bounswe/bounswe2026group4/pull/259), [#237](https://github.com/bounswe/bounswe2026group4/pull/237), [#236](https://github.com/bounswe/bounswe2026group4/pull/236), [#222](https://github.com/bounswe/bounswe2026group4/pull/222), [#149](https://github.com/bounswe/bounswe2026group4/pull/149), [#148](https://github.com/bounswe/bounswe2026group4/pull/148), [#132](https://github.com/bounswe/bounswe2026group4/pull/132), [#126](https://github.com/bounswe/bounswe2026group4/pull/126), [#125](https://github.com/bounswe/bounswe2026group4/pull/125). Primarily reviewed Aysu's backend PRs.

### Tests

- Backend tests for like endpoints, image upload, and user profile.
- Gamification tests (models, services).
- Tags tests (models).
- Test files located in `backend/apps/*/tests/`.

### Additional Information

- Single-handedly set up the entire production infrastructure (VPS, Docker, Nginx, SSL, CD pipeline).
- Database administrator -- set up and maintained MySQL throughout the project.
- Most experienced with DevOps tooling in the team.
- Early contributor to project organization (issue templates from week 1).
- Close collaboration with Aysu on backend development (reviewed all her PRs).

---

## 5. Ahmet Cagdas Girit

- **Subgroup:** Backend
- **Responsibilities:** Backend development support, bug fixes, documentation

### Main Contributions

- Fixed the media display API bug that caused uploaded images to return 404 errors.
- Implemented password hashing for user security.
- Working on bounding-box geographic filtering for search and map endpoints.
- Documented MVP presentation observer notes capturing evaluator feedback.
- Created sequence diagrams and use case diagrams.

### Significant Issues

**Code-Related:**

| Issue | Description |
|-------|-------------|
| [#294](https://github.com/bounswe/bounswe2026group4/issues/294) | Media files not served in development -- fixed critical bug where uploaded images returned 404 |
| [#115](https://github.com/bounswe/bounswe2026group4/issues/115) | Add password hashing -- essential security feature |
| [#274](https://github.com/bounswe/bounswe2026group4/issues/274) | Bounding-box filtering on search and filter endpoints (in progress) |

**Non-Code-Related:**

| Issue | Description |
|-------|-------------|
| [#350](https://github.com/bounswe/bounswe2026group4/issues/350) | Documented observer notes from MVP presentation (with Oğuz) |
| [#106](https://github.com/bounswe/bounswe2026group4/issues/106) | Created Meeting 6 agenda |
| [#63](https://github.com/bounswe/bounswe2026group4/issues/63) | Created sequence diagram for scenario 4 |

### Pull Requests

| PR | Title | Changes |
|----|-------|---------|
| [#298](https://github.com/bounswe/bounswe2026group4/pull/298) | Bug fix for media display API (fixed critical image serving issue) | +4 / -0 |
| [#340](https://github.com/bounswe/bounswe2026group4/pull/340) | Added lat/lng filtering for stories/feed and stories/map (open) | +108 / -6 |
| [#89](https://github.com/bounswe/bounswe2026group4/pull/89) | Stub app button | +32 / -2 |

**Reviews:**
No PR reviews submitted during this milestone.

### Tests

- Contributed to backend test files for media serving and story endpoint validation in `backend/apps/media/tests/` and `backend/apps/stories/tests/`.

### Additional Information

- Documented the MVP presentation observer notes which captured critical evaluator feedback, including the request for a timeline feature and the expected behavior of map pins showing all stories at a location.
- Created UML diagrams (use case diagram for Scenario 4, sequence diagram).
- Focused on fixing critical bugs that unblocked other team members.

---

## 6. Osman Yusuf Tosun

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

---

## 7. Mert Eren Kaplan

- **Subgroup:** Mobile
- **Responsibilities:** Mobile development, mobile infrastructure setup, mobile CI

### Main Contributions

- Set up the mobile app skeleton with Expo and React Native.
- Configured Expo Go for the development workflow.
- Built shared mobile UI state components (loading, error, empty states).
- Implemented the mobile registration page.
- Created the interactive map view for mobile with story pins.
- Built the user profile page for mobile.
- Added mobile CI checks (typecheck + tests) to GitHub Actions.
- Fixed various mobile bugs (password visibility, self-profile navigation, map pins).
- Added back navigation support across mobile flows.

### Significant Issues

**Code-Related:**

| Issue | Description |
|-------|-------------|
| [#251](https://github.com/bounswe/bounswe2026group4/issues/251) | Make Mobile App Runnable with Expo Go -- enabled fast development iteration |
| [#177](https://github.com/bounswe/bounswe2026group4/issues/177) | Search bar and time/location filter panel -- essential filtering on mobile |
| [#318](https://github.com/bounswe/bounswe2026group4/issues/318) | Add Mobile CI Checks -- quality assurance for mobile code |

**Non-Code-Related:**

| Issue | Description |
|-------|-------------|
| [#81](https://github.com/bounswe/bounswe2026group4/issues/81) | Lab 5 Report wiki page |
| [#121](https://github.com/bounswe/bounswe2026group4/issues/121) | Mobile Team Alignment Meeting 1 |
| [#66](https://github.com/bounswe/bounswe2026group4/issues/66) | Created sequence diagram for login/logout use case |

### Pull Requests

| PR | Title | Changes |
|----|-------|---------|
| [#240](https://github.com/bounswe/bounswe2026group4/pull/240) | Creating initial mobile skeleton | +1,082 / -0 |
| [#252](https://github.com/bounswe/bounswe2026group4/pull/252) | Mobile Expo Go setup | +8,477 / -9 |
| [#254](https://github.com/bounswe/bounswe2026group4/pull/254) | Build Shared Mobile UI State Components | +3,936 / -92 |
| [#292](https://github.com/bounswe/bounswe2026group4/pull/292) | Registration page for mobile | +670 / -44 |
| [#295](https://github.com/bounswe/bounswe2026group4/pull/295) | Map for mobile | +1,124 / -107 |
| [#302](https://github.com/bounswe/bounswe2026group4/pull/302) | Fix mobile story map pins | +64 / -12 |
| [#315](https://github.com/bounswe/bounswe2026group4/pull/315) | Profile for mobile | +1,447 / -35 |
| [#319](https://github.com/bounswe/bounswe2026group4/pull/319) | Mobile CI checks | +65 / -8 |
| [#327](https://github.com/bounswe/bounswe2026group4/pull/327) | Profile and password bug fix | +311 / -66 |
| [#337](https://github.com/bounswe/bounswe2026group4/pull/337) | Map view fix | +93 / -4 |

**Reviews:**
Reviewed 6 PRs including: [#348](https://github.com/bounswe/bounswe2026group4/pull/348), [#331](https://github.com/bounswe/bounswe2026group4/pull/331), [#329](https://github.com/bounswe/bounswe2026group4/pull/329), [#325](https://github.com/bounswe/bounswe2026group4/pull/325), [#282](https://github.com/bounswe/bounswe2026group4/pull/282), [#256](https://github.com/bounswe/bounswe2026group4/pull/256)

### Tests

- Mobile tests for MapScreen, FilterPanel, FilterChips, SearchInput.
- Toast, LoadingSkeleton, ErrorState, EmptyState component tests.
- useDebounce hook tests.
- Test files located in `mobile/src/__tests__/`.

### Additional Information

- Largest single PR in the project ([#252](https://github.com/bounswe/bounswe2026group4/pull/252): +8,477 lines for Expo Go setup).
- Set up the mobile development infrastructure from scratch.
- Added CI pipeline for mobile quality checks.
- Fixed critical map-related bugs that affected story pin display.

---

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

## D7 Summary

| Member | Subgroup | PRs Authored | PRs Reviewed | Issues (Code) | Issues (Non-Code) |
|--------|----------|-------------|-------------|---------------|-------------------|
| Ömer Faruk Çelik | Frontend | 11 | 12 | 18 | 17 |
| Sezin Doğan | Frontend | 13 | 8 | 27 | 21 |
| Aysu Keskin | Backend | 20 | 14 | 30 | 22 |
| Kemal Mahmutoğulları | Backend + DevOps | 17 | 14 | 23 | 22 |
| Ahmet Çağdaş Girit | Backend | 5 | 0 | 3 | 9 |
| Osman Yusuf Tosun | Mobile | 9 | 10 | 15 | 12 |
| Mert Eren Kaplan | Mobile | 13 | 6 | 17 | 12 |
| Oğuz Semih Arık | Mobile | 11 | 11 | 9 | 12 |
