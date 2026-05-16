# Final Milestone Report of CMPE 354 Spring 2026
 
**Group Number:** 4
 
## 1. Meeting Notes
 
- [Meeting Notes](https://github.com/bounswe/bounswe2026group4/wiki/Meetings)
---
 
## 2. Project Documentation
 
- [SRS](https://github.com/bounswe/bounswe2026group4/wiki/Requirements)
- **Final Design:** 
   - [Use Case Diagram](https://github.com/bounswe/bounswe2026group4/wiki/Use-Case-Diagram)
   - [Class Diagram](https://github.com/bounswe/bounswe2026group4/wiki/Class-Diagram)
   - [Sequence Diagrams](https://github.com/bounswe/bounswe2026group4/wiki/Sequence-Diagrams)
- [Deployed Web App](https://storymap.page)
- **Mobile Release:** [Link to GitHub Release with .apk]
---
 
## 3. Project Review
 
### Executive Summary
 
1. Project Status Summary:
2. Deliverable Status:
3. Final Release Notes:
4. Process Improvements:
5. Final Milestone Demo Reflections:
6. What Could Have Been Done Differently:
---
 
## 4. Progress Based on Teamwork
 
### 4.1 Team Contribution Summary
 
| Team Member | Contributions (Summary) | Major PRs/Issues |
|-------------|------------------------|------------------|
| [Name] | [Summary] | [Link #1 (closed)], [Link #2 (closed)] |
| [Name] | [Summary] | [Link #1 (closed)], [Link #2 (closed)] |
 
### 4.2 Status of Requirements
 
#### Completed:

**1.1 User Roles:**
- 1.1.1 Unregistered Users (Guests): 1.1.1.1–1.1.1.8 (view map/feed/story/metadata, search locations, filter stories, register, read-only restrictions).
- 1.1.2 Registered Users: 1.1.2.1–1.1.2.11 (login/logout, create/edit stories, like/comment/save/remove interactions, report, profile management, account deletion with story anonymization).
- 1.1.3 Admins: 1.1.3.1–1.1.3.7 (review reports, remove stories and comments, ban users, manage tags, mark report resolutions).

**1.2 Authentication and Profile Management:**
- 1.2.1 Login/Registration: 1.2.1.1–1.2.1.7, 1.2.1.9–1.2.1.10 (unique email and username, password criteria, email verification, login, logout, password reset, error messaging).
- 1.2.2 User Profile Management: 1.2.2.1–1.2.2.5 (profile photo, location, birth date, bio, per-field privacy, username visibility on stories, saved stories).
- 1.2.3 Public Profile Display: 1.2.3.1–1.2.3.2 (public profile page with privacy-filtered fields, contributor identity display on stories).

**1.3 Story Display Features:**
- 1.3.1 Map View: 1.3.1.1-1.3.1.8 (location selection, place name requirement, story pins, preview on click, zoom/pan, open story from map, filter-aware updates).
- 1.3.2 Feed View: 1.3.2.1–1.3.2.2, 1.3.2.4–1.3.2.5 (story cards with all required fields, sort by recent/popular, pagination).
- 1.3.3 Story Page: 1.3.3.1–1.3.3.6 (dedicated story page, full narrative, metadata, embedded multimedia, playable media, report option).
- 1.3.4 Timeline Feature: 1.3.4.1–1.3.4.4 (timeline view, filter by year/range/period, location context, navigate to story page).
- 1.3.5 Search and Filtering: 1.3.5.2–1.3.5.11 (filter by time/location/tags, radius filter with geolocation permission and denial handling, combine filters, consistent updates across views, clear/reset filters).
- 1.3.6 Tags: 1.3.6.1–1.3.6.5 (predefined and user-created tags, max 3 per story, no duplicates, lowercase-dash format, clickable tag filter).

**1.4 Story Submission and Content Management:**
- 1.4.1 Story Submission: 1.4.1.1–1.4.1.4 (required fields enforced, flexible time resolution, tags, stories from non-profile locations).
- 1.4.2 Media Upload and Management: 1.4.2.1–1.4.2.4 (image/audio/video uploads, multiple media types per story, file type and size validation, media linked to story record).
- 1.4.3 Story Lifecycle and Visibility: 1.4.3.1-1.4.3.3 (moderation reason preserved on removal).

**1.5 Reporting and Moderation:**
- 1.5.1 Reporting: 1.5.1.1–1.5.1.3 (reason required on report, full reason categories, reports stored for admin review).

**1.6 Notifications:**
- 1.6.1 Notification Events: 1.6.1.1–1.6.1.6 (notify on new comment, like, moderation action, story removal, report resolved, badge earned).
- 1.6.2 Notification Delivery: 1.6.2.1–1.6.2.3 (notification panel, unread indicator, per-type preferences and global mute).
- 1.6.3 Notification Management: 1.6.3.1–1.6.3.2 (notifications stored per user, displayed in reverse chronological order).

**1.7 Reward and Gamification System:**
- 1.7.1 Points System: 1.7.1.1–1.7.1.4 (50 pts for publishing, 2/4/3 pts per like/comment/save, deductions on rescission or removal, cumulative total maintained).
- 1.7.2 Badges and Achievements: 1.7.2.1–1.7.2.3 (badge for registration, badges at 1/3/5/10/50 stories, badges at 50/100/200/500/1000 pts).

**2.1 Performance:** 2.1.1–2.1.3 (2s response time for common actions, 2s for search/filter, 100 concurrent users) — indexes and async patterns in place; requires load testing.

**2.2 Usability:** 2.2.1–2.2.3 (consistent interface across views, form validation messages, confirmation before irreversible actions) — shared component library and validation implemented; requires UX review.

**2.3 Reliability:** 2.3.1–2.3.3 (no data loss on submission, meaningful error messages, story–media consistency) — transactional patterns and error handling in place; requires failure-scenario testing.

**2.4 Security & Privacy:** 2.4.1–2.4.6 (HTTPS, password hashing, role-based authorization, minimal data collection, privacy preferences enforced, geolocation requires permission).

**2.5 Compatibility:** 2.5.1–2.5.2 (Chrome/Firefox/Edge support, responsive desktop and mobile layouts) — responsive CSS implemented; requires cross-browser and device testing.


#### In Progress

**1.1.3.8** Admin platform-wide moderation rules: Admin tools for banning, removing content, and managing tags are complete, but a dedicated interface for configuring platform-wide policies is not implemented.

**1.3.2.3** Feed filter preservation on back-navigation: Back-navigation returns to the originating path via `locationState.from`; active parameters don't persist.

**1.3.2.6** Default feed to user's profile location: Location-based filtering exists in the backend; but the default feed simply displays all stories.

**1.3.5.1** Search by narrative text and tags: Title and location name search are confirmed. Narrative text search is not in the current service (a FULLTEXT index over title + narrative + location_name exists in the DB but is unused). Tag search is available only as a filter parameter, not via the text query field.


#### Not Started

**1.2.1.8** Change password while logged in: Only email-based password reset (1.2.1.9) is implemented. A "change password" flow requiring the current password has not been implemented.


### 4.3 API Endpoints
 
**API Documentation**
 
- [Link to your live API documentation]
**Sample Usage Scenarios**
 
**Scenario 1: [Name of Scenario]**
 
- **Endpoint:** `[METHOD] /api/path`
- **Scenario Description:** [Description]
- **The Request:**
```bash
curl -X POST "https://api.example.com/path" \
  -H "Authorization: Bearer token" \
  -H "Content-Type: application/json" \
  -d '{
    "field": "value"
  }'
```
 
- **The Response:**
```json
{
  "field": "value"
}
```
 
**Scenario 2: [Name of Scenario]**
 
- **Endpoint:** `[METHOD] /api/path`
- **Scenario Description:** [Description]
- **The Request:**
```bash
curl -X POST "https://api.example.com/path" \
  -H "Authorization: Bearer token" \
  -H "Content-Type: application/json" \
  -d '{
    "field": "value"
  }'
```
 
- **The Response:**
```json
{
  "field": "value"
}
```
 
**Scenario 3: [Name of Scenario]**
 
- **Endpoint:** `[METHOD] /api/path`
- **Scenario Description:** [Description]
- **The Request:**
```bash
curl -X POST "https://api.example.com/path" \
  -H "Authorization: Bearer token" \
  -H "Content-Type: application/json" \
  -d '{
    "field": "value"
  }'
```
 
- **The Response:**
```json
{
  "field": "value"
}
```
 
### 4.4 User Interface / User Experience
 
**Artifacts**
 
- **Link to Frontend Code:** [Link]
- **Screenshots:**
  - [Link] & [Description]
  - [Link] & [Description]
### 4.5 Utilized Standards
 
**Compliance Summary**
 
-
**Deep Dive**
 
**Standard:**
 
- Evidence:
- Reasoning:
### 4.6 Testing & Quality Assurance

> Full analysis: [Testing & Quality Assurance — Final Deliverable](https://github.com/bounswe/bounswe2026group4/wiki/Testing-&-Quality-Assurance-%E2%80%90-Final-Deliverable)

**Test Execution Reports**

| Layer | HTML Report | JUnit XML |
|-------|-------------|-----------|
| 🐍 Backend API (1,689 passed / 0 failed) | [📄 HTML](https://htmlpreview.github.io/?https://raw.githubusercontent.com/wiki/bounswe/bounswe2026group4/Backend-Generated-Unit-Test-Reports.html) · [Wiki](https://github.com/bounswe/bounswe2026group4/wiki/Backend-Generated-Unit-Test-Reports) | [backend-junit.xml](https://github.com/bounswe/bounswe2026group4/blob/main/reports/backend-junit.xml) |
| ⚛️ Web Application (1,141 passed / 0 failed) | [📄 HTML](https://htmlpreview.github.io/?https://raw.githubusercontent.com/wiki/bounswe/bounswe2026group4/Frontend-Generated-Unit-Test-Reports.html) · [Wiki](https://github.com/bounswe/bounswe2026group4/wiki/Frontend-Generated-Unit-Test-Reports) | [frontend-junit.xml](https://github.com/bounswe/bounswe2026group4/blob/main/reports/frontend-junit.xml) |
| 📱 Mobile Application (416 passed / 0 failed) | [📄 HTML](https://htmlpreview.github.io/?https://raw.githubusercontent.com/wiki/bounswe/bounswe2026group4/Mobile-Generated-Unit-Test-Reports.html) · [Wiki](https://github.com/bounswe/bounswe2026group4/wiki/Mobile-Generated-Unit-Test-Reports) | [mobile-junit.xml](https://github.com/bounswe/bounswe2026group4/blob/main/reports/mobile-junit.xml) |

**New Test Evidence**

- **Integration Tests:** [Backend test suites](https://github.com/bounswe/bounswe2026group4/tree/main/backend/apps) — timeline filters, tags, reports, notifications, gamification, geocoding, email flows
- **End-to-end (E2E) Tests:** [Playwright specs](https://github.com/bounswe/bounswe2026group4/tree/main/frontend/e2e) — auth, map, timeline, story submission, BC date rendering
- **UI/UX Tests:** [Frontend](https://github.com/bounswe/bounswe2026group4/tree/main/frontend/src) · [Mobile](https://github.com/bounswe/bounswe2026group4/tree/main/mobile/src) — component, screen, and navigation tests

**Impact Analysis**

- **Coverage:** Tags/filtering, email auth, gamification, moderation, and mobile screen parity are all fully covered. See [detailed coverage section](https://github.com/bounswe/bounswe2026group4/wiki/Testing-&-Quality-Assurance-%E2%80%90-Final-Deliverable#31-coverage).
- **Bug Detection:**
  1. [#602 — Timeline rejected tag/proximity filters](https://github.com/bounswe/bounswe2026group4/issues/602) — `TimelineQuerySerializer` missing fields caused silent fallback and missing images.
  2. [#617 — 500 error on BC year boundary dates](https://github.com/bounswe/bounswe2026group4/issues/617) — MySQL `YEAR()` cannot handle negative years; caught and locked in by regression tests.
- **Readiness:** 3,246 tests across all layers, all green on CI. Every late-breaking bug has a regression test. Gating CI blocks every merge into `main`.

### 4.7 Demo Reflections & Notes
 
**Notes Taken During the Demo**
 
[link to wiki page containing notes]
 
**Reflections**
 
[link to wiki page containing reflections]
 
---
 
## 5. Individual Contributions
 
| # | Name | Subgroup | Contribution Link |
|---|------|----------|-------------------|
| 1 | Oguz Semih Arik | Mobile |  |
| 2 | Omer Faruk Celik | Frontend | [Individual Contribution Final](https://github.com/bounswe/bounswe2026group4/wiki/%C3%96mer-Faruk-%C3%87elik-%E2%80%90-Final-Milestone-Individual-Contributions) |
| 3 | Sezin Doğan | Frontend | [Individual Contribution Final](https://github.com/bounswe/bounswe2026group4/wiki/Sezin-Dogan-%E2%80%90-Final-Milestone-Individual-Contributions) |
| 4 | Ahmet Cagdas Girit | Backend |  |
| 5 | Mert Eren Kaplan | Mobile |  |
| 6 | Aysu Keskin | Backend, Dev-Ops | |
| 7 | Kemal Mahmutogullari | Dev-Ops, Backend |  |
| 8 | Osman Yusuf Tosun |  Mobile | |

---
 
## 6. Final Software Release & Setup
 
- **Release Tag:** `final-milestone`
- **Live Deployment:** [URL]
- **README Instructions:** [Link to README.md]
- **Docker Setup:** [Link to docker-compose.yml]
- **Mobile APK:** [Link to release asset]