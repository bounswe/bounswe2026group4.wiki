# CMPE354 D6-D7 Milestone Deliverable - Group 4

**Project:** Local History Story Map (StoryMap)
**Group:** 4
**Repository:** [bounswe/bounswe2026group4](https://github.com/bounswe/bounswe2026group4)
**Live URL:** [https://storymap.page](https://storymap.page)
**Tech Stack:** React 19 (Vite) + Django 4.2 (DRF) + React Native (Expo 54) + MySQL 8.0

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
| Project Plan, Communication Plan, RAM | Completed | GitHub Projects board for task tracking, Discord for communication, responsibility assignment matrix documented |

### Software Deliverables

| Deliverable | Status | Details |
|-------------|--------|---------|
| Pre-release Software (0.1.0-alpha) | Completed | Deployed at [https://storymap.page](https://storymap.page) |
| User Authentication (Register/Login/Logout) | Completed | JWT-based authentication with token refresh on all platforms |
| Guest Access (Read-Only Browsing) | Completed | Implemented across web and mobile |
| Story CRUD | Completed | Create, read, update, delete with all metadata fields |
| Map View with Story Pins | Completed | Leaflet on web, react-native-maps on mobile |
| Feed View with Cards and Pagination | Completed | Sorting (recent/popular) and filtering support |
| Story Detail Page | Completed | Full narrative, metadata, multimedia, and interactions |
| Search and Filter | Completed | By title, location, and time period |
| Like/Comment System | Completed | With atomic counter updates via Django signals |
| Image Upload | Completed | For story media attachments |
| User Profile | Completed | Own and public profiles with privacy controls |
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

### UX Design with Focus on Domain-Specific Nature

Our UX design is driven by the domain-specific nature of historical storytelling tied to geographic locations. Every design decision reflects the core concept: **stories are inseparable from the places where they happened**.

#### Map as Primary Interface

The map is the central interface element, as mandated by customer feedback. On the web, a full-viewport Leaflet map (`calc(100vh - 3.5rem)`) with OpenStreetMap tiles serves as the primary discovery surface. Each story appears as a pin marker at its geographic coordinates. Clicking a pin opens a popup showing the story title, location name, time period, and a "Read more" link — giving users enough context to decide whether to explore further without leaving the map.

On mobile, the map is rendered via `react-native-maps` inside a rounded card (420px height, borderRadius 24). The mobile version adds **marker grouping/clustering** — when multiple stories exist at nearby coordinates, they are grouped with a count indicator. Tapping a cluster shows a scrollable preview list of stories within, while tapping a single marker shows a full preview card with a "Read full story" button.

A domain-specific design choice: the map defaults to Istanbul (`[41.0082, 28.9784]`) as the initial view, reflecting the project's origin in a Boğaziçi University course and the Hisarüstü neighborhood data used for initial population.

The search/filter overlay on web uses a frosted glass effect (`bg-background/95 backdrop-blur-sm`) positioned in the top-left corner, ensuring the map remains visible while filtering. On mobile, filters open as a full-screen modal overlay to maximize input space on smaller screens.

#### Domain-Specific Time Input

Historical memories are inherently imprecise — a user might remember "it was in the 1960s" or "around 1985" rather than an exact date. The platform addresses this with four time resolution types:

| Time Type | Input | Display Format | Example |
|-----------|-------|---------------|---------|
| Exact Year | Single year field | `"1453"` | The fall of Constantinople |
| Approximate Year | Single year field | `"c. 1453"` (with "circa" prefix) | "I think it was around 1453" |
| Decade | Single year field | `"1450s"` | "It was in the 1450s" |
| Year Range | Two fields (start/end) | `"1400–1500"` (en-dash) | A period spanning multiple years |

This formatting is consistent across all surfaces (map popups, feed cards, story detail, search results) via a shared `formatTimePeriod()` utility.

#### Story Submission Flow

The submission form is designed to capture all domain-critical metadata in a single page:

1. **Title & Narrative** — standard text inputs for the story content.
2. **Interactive Map Picker** — a 300px Leaflet map where users click to place a pin at the story's location. Guidance text reads "Click on the map to select a location" until a pin is placed, then shows the selected coordinates. This ensures every story is geographically anchored.
3. **Place Name** — a text field for the human-readable location name (e.g., "Hagia Sophia"), separate from coordinates.
4. **Time Period** — a dropdown selects the time type, then conditional year inputs appear. Year Range shows two side-by-side inputs with validation ensuring start < end.
5. **Tags** — 8 predefined domain-specific tags (Architecture, War, Culture, Trade, Religion, Daily Life, Art, Politics) shown as checkboxes. Maximum 3 tags enforced — additional checkboxes are disabled when the limit is reached. On mobile, tags are rendered as pill-shaped buttons with custom tag creation support.
6. **Image Upload** — file input accepting JPEG/PNG (max 2MB) with inline preview. On mobile, users can choose from gallery or capture with camera.
7. **Contributor Visibility** — a toggle allowing anonymous posting, respecting users who may share sensitive community stories.

The two-step submission (create story → upload image) ensures the story is saved even if the image upload fails, with a toast warning the user.

#### Feed View

The web feed uses a responsive grid layout (1 column on mobile, 2 at 640px, 3 at 1024px). Each story card shows:
- Title (capped to 2 lines with `line-clamp-2`) with a heart icon (filled red when liked)
- Contributor name with user icon
- Location with `MapPin` icon and time period with `Calendar` icon
- Preview text (capped to 3 lines)

The feed supports page-based pagination (12 stories per page) with URL-driven page state. Empty states show contextual messaging — "No stories yet" when the feed is truly empty vs. "No results found" when filters return nothing.

On mobile, the feed uses infinite scroll (`FlatList` with `onEndReached`) and pull-to-refresh. Cards include a media badge indicator ("IMG" pill) and time/date pills with rounded styling. The **map and feed are connected via a horizontal swipe pager** — users can swipe between map and feed views seamlessly.

#### Search and Filter System

Searching is designed around how users think about historical content — by place, time, and topic:

- **Search bar**: Debounced at 300ms, searches by title and location name. A clear button (X) appears when text is entered.
- **Filter panel** (collapsible on web, modal on mobile):
  - Year range: two number inputs with en-dash separator (min 1, max 2999)
  - Location: text input for neighborhood, district, or city
  - Active filter count shown as a badge on the filter button
- **Active filter chips**: Removable pills showing current filters — search text in quotes (`"hagia sophia"`), year range (`"1400–1500"`), location (`"Location: Istanbul"`). A "Clear all" button removes all filters.
- All filters are URL-driven on web (shareable filtered views) and context-driven on mobile (separate filter states for map and feed).

#### Story Detail Page

The detail page is an article-style layout (`max-w-3xl`, centered):
- Back navigation with state-aware routing (returns to map or feed depending on origin)
- Title (large, bold) with delete button for story owners/admins (confirmation dialog)
- Metadata row: location, time period, submission date — each with appropriate icons
- Images in responsive grid (full width for single image, 2-column for multiple)
- Narrative rendered with typographic prose styling (`prose prose-neutral`), preserving paragraph breaks
- **Embedded mini-map**: A small Leaflet map (200px height) showing the story's exact location — reinforcing the geographic anchor
- Like button with optimistic updates and comment section with newest-first ordering

On mobile, metadata is displayed as a 2×2 grid of labeled cards, and the mini-map sits in a rounded info-surface section with a floating location label overlay.

#### Profile and Privacy

User profiles display username, join date, story count, location, total points, and bio. Privacy is a first-class concern:
- Four independent privacy toggles: username, location, birth date, and photo visibility
- On mobile, these are pill-shaped "Public"/"Private" buttons with clear visual distinction (primary-bordered when public)
- Profile editing with dirty-state detection — the save button only appears when changes are detected

The profile avatar on mobile uses the first letter of the username in a colored circle (primary color on info-surface background).

#### Authentication UX

The login page adapts its messaging to context — when redirected from a protected route like `/submit-story`, it shows "Log in to submit a story" instead of a generic prompt. Post-login redirects users back to their intended destination.

The registration page includes a **real-time password strength indicator**: 4 rules (8+ characters, uppercase, lowercase, number) shown as a checklist with green checkmarks or red X icons. Rules only turn red after the first submission attempt to avoid premature error states.

On mobile, authentication uses a **single screen with toggle** between sign-in and register modes, wrapped in `KeyboardAvoidingView` for platform-appropriate keyboard behavior. Protected routes show an inline auth form with a contextual info banner above it — no separate redirect needed.

#### Responsive Navigation

- **Web desktop**: Sticky top header (56px) with horizontal nav links (Map, Feed, +Submit Story). Active link detection uses exact match for home and prefix match for sub-pages. Auth section shows username with profile link or Login/Register buttons.
- **Web mobile**: Hamburger menu opens a side drawer (Sheet component) with vertical navigation.
- **Mobile app**: Custom bottom tab bar with three items — Map (left), a raised floating action button for story submission (58×58 circle, elevated with shadow, centered), and Feed (right). The top bar shows MapPin icon with "StoryMap" branding and contextual back/profile buttons.

#### Design System

**Web**: Tailwind CSS with shadcn/ui components. CSS custom properties for theming (`bg-background`, `text-primary`, `text-destructive`, `bg-muted`). Consistent border radius (`rounded-xl` for cards, `rounded-md` for inputs, `rounded-full` for pills/badges).

**Mobile**: Custom design tokens — primary near-black (`#171717`), white background, muted gray (`#737373`), danger red (`#DC2626`), success green (`#16A34A`). Heavy use of pill shapes (`borderRadius: 999`) for interactive elements and generous card radii (`borderRadius: 14-24`). Typography uses `fontWeight: 800` for headings. Spacing scale: xs=4, sm=8, md=16, lg=24, xl=32.

### API Documentation

The backend exposes 20 documented endpoints:

| Category | Endpoints |
|----------|-----------|
| Authentication | `POST /auth/register/`, `POST /auth/login/`, `POST /auth/logout/`, `POST /auth/token/refresh/` |
| Users | `GET /users/me/`, `PUT /users/me/`, `GET /users/{id}/` |
| Stories | `GET /stories/`, `POST /stories/`, `GET /stories/feed/`, `GET /stories/map/`, `GET /stories/search/`, `GET /stories/{id}/`, `PUT /stories/{id}/`, `DELETE /stories/{id}/` |
| Comments | `GET /stories/{id}/comments/`, `POST /stories/{id}/comments/`, `DELETE /comments/{id}/` |
| Likes | `POST /stories/{id}/like/`, `DELETE /stories/{id}/like/` |
| Media | `POST /stories/{id}/images/` |

---

### D6.3 Requirements Covered During MVP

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

**Known Failing Test:** `StoryDetailPage.test.jsx` — expects English date format (`"June 15, 2025"`) but renders Turkish locale (`"15 Haziran 2025"`). This is a locale mismatch in the test environment, not a functional bug.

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

### Team Organization

- **Project Management:** GitHub Projects board used to track issues, PRs, and overall progress. Each task is represented as an issue with labels for type, area, priority, and effort.
- **Communication:** Discord server for asynchronous communication. Weekly in-person or online meetings for synchronization.
- **Code Reviews:** All pull requests require at least 1 approval before merge. This policy caught several bugs early (CORS, media 404s, navigation conflicts).
- **Branching Strategy:** Feature branches with naming conventions (`feat/`, `fix/`, `docs/`, `refactor/`, `chore/`).
- **CI/CD:** Automated testing on every PR via GitHub Actions. Automatic deployment to production on merge to main.

### Team Structure

| Subgroup | Members | Scope |
|----------|---------|-------|
| Frontend | Omer Faruk Celik, Sezin Dogan | React web application |
| Backend + DevOps | Aysu Keskin, Kemal Mahmutogullari, Ahmet Cagdas Girit | Django API, database, infrastructure |
| Mobile | Osman Yusuf Tosun, Mert Eren Kaplan, Oguz Semih Arik | React Native mobile app |

### Meeting History

- **Full-team meetings:** 9 meetings documented on the wiki
- **Sub-team meetings:** Backend (2), Frontend (3), Mobile (2)
- **Customer meetings:** 2 meetings for requirements validation
- **MVP planning meeting:** April 2, 2026
- **Demo rehearsals:** 3-4 rehearsals before the presentation on April 8, 2026

### Key Milestones

| Period | Activities |
|--------|------------|
| Feb 12-17 | Project setup, issue templates, wiki structure |
| Feb 18-25 | Customer meetings, requirements elicitation |
| Mar 2-15 | Design documents (UML, scenarios, mockups), stub application |
| Mar 18-22 | Project skeleton setup (Django, React, Expo), Docker, CI pipeline |
| Mar 22-28 | Core backend (auth, story model, database), frontend auth pages |
| Mar 28 - Apr 2 | Full feature implementation sprint (feed, map, search, profiles, interactions) |
| Apr 2-7 | Bug fixes, deployment, demo preparation, pre-release |
| Apr 8 | MVP demo presentation |

### Process Evaluation

**What worked well:**
- GitHub Projects provided good visibility into task distribution and progress across the team.
- The PR review process caught bugs early (CORS, media 404s, navigation conflicts), preventing them from reaching production.
- The sub-team structure enabled effective parallel development across frontend, backend, and mobile.
- Docker-based development environment ensured consistency across team members' machines.
- The CD pipeline reduced deployment friction -- merging to main automatically deploys to production.
- The mobile team's switch to React Native/Expo was a good decision for cross-platform development speed.

**Challenges:**
- The tight timeline required an intense development sprint in the final two weeks before the MVP demo.
- Coordinating API contracts between frontend/mobile and backend required close communication.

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

## 3. Aysu Keskin

- **Subgroup:** Backend
- **Responsibilities:** Backend development lead, API design, database modeling, backend architecture

### Main Contributions

- Set up the initial Django backend project structure.
- Designed and implemented the complete authentication system (register, login, logout, JWT with token refresh).
- Created the Story model with all metadata fields and flexible time resolution support.
- Implemented story CRUD endpoints, feed endpoint with sorting/filtering, search endpoint, and map endpoint.
- Built comment endpoints for story interactions.
- Configured CORS for frontend integration.
- Implemented user profile endpoints (`/users/me/`, public profiles).
- Added the token refresh mechanism for JWT renewal.
- Implemented story deletion endpoint.
- Fixed media retrieval issues for story images.
- Set up Docker environment for backend development.
- Created comprehensive API documentation.
- Designed models for tags, gamification, notifications, and reports (foundations for final milestone).

### Significant Issues

**Code-Related:**

| Issue | Description |
|-------|-------------|
| [#117](https://github.com/bounswe/bounswe2026group4/issues/117) | Implement authentication endpoints -- foundational security infrastructure |
| [#129](https://github.com/bounswe/bounswe2026group4/issues/129) | Story CRUD endpoints -- core data management for the platform |
| [#140](https://github.com/bounswe/bounswe2026group4/issues/140) | Implement story feed endpoint with sorting and filters -- essential browsing feature |

**Non-Code-Related:**

| Issue | Description |
|-------|-------------|
| [#260](https://github.com/bounswe/bounswe2026group4/issues/260) | Created comprehensive API documentation for all backend endpoints |
| [#187](https://github.com/bounswe/bounswe2026group4/issues/187) | Prepared and documented the Final Milestone plan |
| [#283](https://github.com/bounswe/bounswe2026group4/issues/283) | Created MVP demo plan |

### Pull Requests

| PR | Title | Changes |
|----|-------|---------|
| [#111](https://github.com/bounswe/bounswe2026group4/pull/111) | Set up initial Django backend project structure | +124 / -0 |
| [#126](https://github.com/bounswe/bounswe2026group4/pull/126) | Authentication endpoints for login/register/logout | +1,292 / -16 |
| [#127](https://github.com/bounswe/bounswe2026group4/pull/127) | Reusable permission classes and profile access control | +248 / -2 |
| [#132](https://github.com/bounswe/bounswe2026group4/pull/132) | Docker initial setup for backend | +261 / -31 |
| [#139](https://github.com/bounswe/bounswe2026group4/pull/139) | Story Model Implementation | +280 / -16 |
| [#148](https://github.com/bounswe/bounswe2026group4/pull/148) | Configure CORS for local development | +8 / -0 |
| [#222](https://github.com/bounswe/bounswe2026group4/pull/222) | Comment endpoints | +351 / -6 |
| [#236](https://github.com/bounswe/bounswe2026group4/pull/236) | Story feed endpoint | +565 / -29 |
| [#237](https://github.com/bounswe/bounswe2026group4/pull/237) | Story search endpoint | +172 / -7 |
| [#259](https://github.com/bounswe/bounswe2026group4/pull/259) | User me endpoints | +547 / -9 |
| [#261](https://github.com/bounswe/bounswe2026group4/pull/261) | Story Map endpoint | +197 / -4 |
| [#270](https://github.com/bounswe/bounswe2026group4/pull/270) | Add contributor_name to StorySerializer | +32 / -4 |
| [#271](https://github.com/bounswe/bounswe2026group4/pull/271) | Story media details fixes | +425 / -9 |
| [#321](https://github.com/bounswe/bounswe2026group4/pull/321) | Story delete endpoint | +75 / -5 |
| [#345](https://github.com/bounswe/bounswe2026group4/pull/345) | Token refresh endpoint | +38 / -0 |

**Reviews:**
Reviewed 14 PRs including: [#334](https://github.com/bounswe/bounswe2026group4/pull/334), [#304](https://github.com/bounswe/bounswe2026group4/pull/304), [#298](https://github.com/bounswe/bounswe2026group4/pull/298), [#288](https://github.com/bounswe/bounswe2026group4/pull/288), [#287](https://github.com/bounswe/bounswe2026group4/pull/287), [#286](https://github.com/bounswe/bounswe2026group4/pull/286), [#285](https://github.com/bounswe/bounswe2026group4/pull/285), [#276](https://github.com/bounswe/bounswe2026group4/pull/276), [#244](https://github.com/bounswe/bounswe2026group4/pull/244), [#243](https://github.com/bounswe/bounswe2026group4/pull/243), [#242](https://github.com/bounswe/bounswe2026group4/pull/242), [#149](https://github.com/bounswe/bounswe2026group4/pull/149), [#144](https://github.com/bounswe/bounswe2026group4/pull/144), [#24](https://github.com/bounswe/bounswe2026group4/pull/24). Frequently provided thorough reviews with change requests before approval.

### Tests

- Backend test files for users (models, serializers, services, views, permissions).
- Story tests (models, serializers, services, views).
- Interaction tests (models, serializers, services, views).
- Media tests (models, serializers, services, views).
- Common tests (exceptions, validators, permissions).
- Test files located in `backend/apps/*/tests/`.

### Additional Information

- Most prolific PR author (20 PRs) and reviewer (14 PRs reviewed) on the team.
- Designed the complete database schema including models for future features.
- Created the initial `.gitignore`, PR template, and CI pipeline configuration.
- Designed the logo assets for the project.
- Known for thorough code reviews -- frequently requested changes before approving PRs.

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
