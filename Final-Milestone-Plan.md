# Final Milestone Plan — Local History Story Map
**Deadline:** 14-05-2026 | **Planning Date:** March 26, 2026 | **Duration:** 5 weeks

---

## Table of Contents

- [Milestone Overview](#milestone-overview)
- [Milestone Goals and Success Criteria](#milestone-goals-and-success-criteria)
- [Scope: Deferred Features Now In Scope](#scope-deferred-features-now-in-scope)
- [Sprint Plan](#sprint-plan)
  - [Week 1 — Auth Completion & Profile Enhancements](#week-1--auth-completion--profile-enhancements)
  - [Week 2 — Media, Tags & Enhanced Search](#week-2--media-tags--enhanced-search)
  - [Week 3 — Timeline, Bookmarks & Feed Enhancements](#week-3--timeline-bookmarks--feed-enhancements)
  - [Week 4 — Reporting, Moderation & Notifications](#week-4--reporting-moderation--notifications)
  - [Week 5 — Gamification, Testing & Release](#week-5--gamification-testing--release)
- [Feature Requirements Mapping](#feature-requirements-mapping)
- [Testing Strategy](#testing-strategy)
- [Risk Register](#risk-register)
- [Definition of Done](#definition-of-done)

---

## Milestone Overview

| Milestone | Name | Target | Gate Condition |
|---|---|---|---|
| FM1 | Auth & Profile Complete | End of Week 1 | Email verification, password reset, and full profile management work end-to-end |
| FM2 | Media, Tags & Search Complete | End of Week 2 | Audio/video uploads, tag system, and enhanced search/filtering are functional |
| FM3 | Timeline, Bookmarks & Feed Complete | End of Week 3 | Timeline view, bookmarks, and popular sorting work end-to-end |
| FM4 | Reporting, Moderation & Notifications Complete | End of Week 4 | Reporting workflow, admin panel, and notification system are functional |
| FM5 | Full Release Ready | End of Week 5 | Gamification live, all tests passing in CI, documentation updated |

> **Buffer:** Reserve the final 2 days of Week 5 for deployment fixes and final polish. No new features in this window.

---

## Milestone Goals and Success Criteria

- [ ] A new user receives and must validate a 6-digit email verification code during registration
- [ ] A user can reset their forgotten password via an emailed link
- [ ] A user can upload a profile photo and set optional fields (location, birth date, bio) with per-field visibility control
- [ ] A user can delete their account; their stories are anonymized unless explicitly deleted
- [ ] A story can include audio and video uploads in addition to images
- [ ] Tags can be created, attached to stories, filtered on, and browsed by tag page
- [ ] The timeline feature allows exploring stories by time period, optionally scoped by location
- [ ] The feed can be sorted by most popular (total likes) in addition to most recent
- [ ] A user can save and unsave stories; saved stories appear in their profile
- [ ] Search covers narrative text and tags in addition to title and location name
- [ ] A user can report a story or comment with a selected reason
- [ ] Admins can review reports, remove content, ban users, and manage tags
- [ ] Users receive in-app notifications for relevant events and can configure preferences
- [ ] The points system awards and deducts points correctly based on contributions and engagement
- [ ] Badges are awarded for registration, story milestones, and point thresholds
- [ ] A user can filter stories based on their current geographic location using a selectable distance radius (e.g., 1 km, 2 km, 5 km), and only stories within the selected radius are displayed
- [ ] All new features are covered by automated tests and pass in CI
- [ ] README and API reference are updated to reflect all new endpoints

---

## Scope: Deferred Features Now In Scope

| Deferred Feature | Requirement Ref | Week |
|---|---|---|
| Email verification (6-digit code on registration) | 1.2.1.2 | Week 1 |
| Password reset via email link | 1.2.1.9 | Week 1 |
| Profile photo upload | 1.2.2.1, 1.2.2.4 | Week 1 |
| Profile optional fields (location, birth date, bio) | 1.2.2.1 | Week 1 |
| Profile privacy settings (field-level visibility) | 1.2.2.2 | Week 1 |
| Contributor name visibility preference | 1.2.2.3 | Week 1 |
| Account deletion with anonymization | 1.1.2.11 | Week 1 |
| Audio and video uploads | 1.4.2.1, 1.4.2.2 | Week 2 |
| Tags (creation, attachment, filtering, tag pages) | 1.3.6, 1.3.5.2, 1.3.5.3 | Week 2 |
| Search by narrative text and tags | 1.3.5.1 | Week 2 |
| Current-location radius filtering | 1.3.5.7 | Week 2 |
| Timeline feature | 1.3.4 | Week 3 |
| Feed sorting by most popular | 1.3.2.4 | Week 3 |
| Saved stories / bookmarks | 1.1.2.6, 1.2.2.5 | Week 3 |
| Reporting workflow (user-side) | 1.5.1 | Week 4 |
| Admin moderation panel | 1.1.3.1–1.1.3.8 | Week 4 |
| Notifications (events, panel, preferences) | 1.6.1, 1.6.2, 1.6.3 | Week 4 |
| Points system | 1.7.1 | Week 5 |
| Badges and achievements | 1.7.2 | Week 5 |
---

## Sprint Plan

### Week 1 — Auth Completion & Profile Enhancements

**Goal:** Registration and login are fully compliant with all requirements. Users can manage a complete profile with optional fields and per-field privacy controls.

#### Backend
- [ ] **Email verification** — on `POST /auth/register`, generate and send a 6-digit code; add `POST /auth/verify-email` to validate the code before activating the account; expire codes after 15 minutes
- [ ] **Password reset** — `POST /auth/forgot-password` sends a reset link; `POST /auth/reset-password` validates the token and updates the password; invalidate token after single use
- [ ] **Email service integration** — configure transactional email provider (e.g., Resend or SendGrid); templates for verification code and password reset
- [ ] **Profile update endpoint** — `PATCH /users/:id` accepts all optional fields and visibility flags; restricted to the authenticated owner
- [ ] **Profile photo upload** — `POST /users/:id/photo`; validate type (jpg/jpeg/png) and size (≤ 2 MB); store in existing object storage; persist URL on user record
- [ ] **Account deletion** — `DELETE /users/:id`; anonymize stories unless story deletion is also requested; require explicit confirmation

#### Frontend
- [ ] **Email verification screen** — prompt for 6-digit code after registration; handle wrong/expired code errors; provide resend option
- [ ] **Forgot password flow** — email entry form → confirmation screen; password reset form at link destination
- [ ] **Profile edit page** — form for all optional fields; per-field visibility toggle next to each field; profile photo upload with preview
- [ ] **Contributor visibility toggle** — checkbox in story submission form: "Show my name on this story"
- [ ] **Account deletion flow** — settings page option; confirmation modal explaining anonymization; requires password re-entry

---

### Week 2 — Media, Tags & Enhanced Search

**Goal:** Stories support all media types. The tag system is fully functional. Search covers narrative text and tags.

#### Backend
- [ ] **Audio and video upload** — extend `POST /media/upload` to accept audio (mp3, wav, ogg) and video (mp4, webm); store in existing object storage; return playable URL
- [ ] **Media validation** — validate MIME type server-side for all media categories; return descriptive errors on failure
- [ ] **Tag endpoints** — `GET /tags` lists all tags; `POST /tags` creates a new tag if the slug does not exist; assignment handled on story create/update
- [ ] **Tag page endpoint** — `GET /tags/:slug/stories` returns a paginated feed of stories with that tag
- [ ] **Search enhancements** — extend `GET /stories/search?q=` to match narrative text and tags in addition to title and location name
- [ ] **Filter enhancements** — extend feed and map endpoints to accept a `tag` filter parameter; combining tag, time, and location filters must work correctly
- [ ] **Current-location radius filtering** — extend feed and map endpoints to accept current-location-based filtering parameters (e.g., latitude, longitude, radius_km); return only stories located within the selected radius

#### Frontend
- [ ] **Story submission — media** — add audio and video upload fields alongside the existing image field
- [ ] **Story page — media playback** — render audio player and video player inline using HTML5 elements
- [ ] **Tag input** — autocomplete from existing tags; allow creating a new tag inline; enforce 3-tag maximum and slug format with inline validation
- [ ] **Tag chips** — render tags as clickable chips on story page and feed cards
- [ ] **Tag page** — clicking a tag opens a feed filtered to that tag
- [ ] **Filter panel** — add tag filter to the existing filter panel (already built in MVP); individual filter removal and "Clear all" supported
- [ ] **Current-location distance filter** — add a location-based filter option that requests user permission, detects the current location, and allows selecting a distance radius (e.g., 1 km, 2 km, 5 km)
- [ ] **Location permission handling** — show a clear error or fallback message if location permission is denied or unavailable

---

### Week 3 — Timeline, Bookmarks & Feed Enhancements

**Goal:** The timeline feature is live. Bookmarks work end-to-end. The feed supports popular sorting.

#### Backend
- [ ] **Timeline endpoint** — `GET /stories/timeline` accepts `year`, `year_range`, or `decade`; optionally scoped by `location`; returns stories sorted chronologically
- [ ] **Bookmarks** — `POST /stories/:id/bookmark` and `DELETE /stories/:id/bookmark`; restricted to authenticated users; idempotent
- [ ] **Saved stories endpoint** — `GET /users/:id/bookmarks` returns the user's saved stories in reverse chronological order

#### Frontend
- [ ] **Timeline view** — new route; time period selector (year, range, decade); stories in chronological order; clicking a story opens its page
- [ ] **Timeline location scope** — allow scoping the timeline to a selected location; reflects active location filter
- [ ] **Feed sort control** — toggle between "Most Recent" and "Most Popular" in the feed header
- [ ] **Bookmark button** — on story page and feed cards; filled/unfilled state; optimistic update on click
- [ ] **Saved stories tab** — "Saved" section on the profile page listing bookmarked stories

---

### Week 4 — Reporting, Moderation & Notifications

**Goal:** Users can report content. Admins have a functional moderation panel. In-app notifications are live with configurable preferences.

#### Backend
- [ ] **Reports schema** — create `reports` table: `reporter_id`, `target_type`, `target_id`, `reason`, `status`, `resolution`, `created_at`
- [ ] **Report endpoint** — `POST /reports`; authenticated users only; reason required from: spam, false/misleading content, harassment, privacy violation, explicit media, other
- [ ] **Admin endpoints** — all restricted to admin role:
  - `GET /admin/reports` — list reports, filterable by status
  - `PATCH /admin/reports/:id` — resolve with outcome (no_action / content_removed / user_banned)
  - `DELETE /admin/stories/:id` — remove story, store moderation reason
  - `DELETE /admin/comments/:id` — remove comment
  - `PATCH /admin/users/:id/ban` — disable account login
  - `DELETE /admin/tags/:id` — remove tag and dissociate from all stories
- [ ] **Notifications schema** — create `notifications` table: `user_id`, `event_type`, `target_type`, `target_id`, `is_read`, `created_at`
- [ ] **Notification triggers** — emit on: new comment on own story, new like on own story, moderation action on own content, story removed, report resolved, new badge earned
- [ ] **Notification endpoints** — `GET /notifications`; `PATCH /notifications/:id/read`; `DELETE /notifications` clears all
- [ ] **Notification preferences** — per-type enable/disable flags and a global "stop all" toggle on user settings

#### Frontend
- [ ] **Report button** — on story page and individual comments; opens a reason-selection modal
- [ ] **Admin panel** — protected route (admin only); sections: Reports, Stories, Comments, Users, Tags
- [ ] **Notification panel** — bell icon in navbar; unread count badge; reverse chronological list; clicking navigates to relevant content
- [ ] **Mark as read** — individual and "mark all as read" actions in the panel
- [ ] **Notification preferences** — settings page section with per-type toggles and global off switch

---

### Week 5 — Gamification, Testing & Release

**Goal:** Points and badges are live. All tests pass in CI. Production deployment is updated and verified. Documentation is complete.

#### Backend
- [ ] **Points** — add `points` field to `users`; create `points_log` table for auditability; award 50 on publish, 2 per like, 4 per comment, 3 per save; deduct on rescission or removal; floor at 0
- [ ] **Badges** — create `badges` and `user_badges` tables; award registration badge on activation; story-count badges at 1, 3, 5, 10, 50; points-threshold badges at 50, 100, 200, 500, 1000; trigger badge notification on award
- [ ] **Points and badges endpoints** — `GET /users/:id/points`; `GET /users/:id/badges`

#### Frontend
- [ ] **Points display** — total points on the public profile page
- [ ] **Badges display** — earned badge icons on the public profile page with tooltip (name, condition)

#### Testing
- [ ] **Unit tests** — verification code expiry; reset token lifecycle; tag slug validation; media MIME validation; bookmark idempotency; points award/deduction/floor; badge trigger conditions; notification preference filtering
- [ ] **Integration tests** — register → verify → login; forgot password → reset; upload audio → playable on story page; tag story → tag page returns it; bookmark → appears in saved; report → admin resolves; like → points awarded → unlike → deducted; publish → badge awarded
- [ ] **Manual smoke test** — all new flows on production; re-verify the three MVP core flows for regressions

#### Release
- [ ] Email provider credentials added to production environment
- [ ] All new migrations applied to production database
- [ ] Admin account provisioned in production
- [ ] All flows verified on production URL
- [ ] README and API reference updated for all new endpoints
- [ ] Deferred features section in documentation replaced with "all requirements implemented"

---

## Feature Requirements Mapping

| Req ID | Description | Week |
|---|---|---|
| 1.1.2.6 | Save / bookmark stories | Week 3 |
| 1.1.2.8 | Report stories and comments | Week 4 |
| 1.1.2.11 | Account deletion with anonymization | Week 1 |
| 1.1.3.1–1.1.3.8 | Admin moderation panel | Week 4 |
| 1.2.1.2 | Email verification (6-digit code) | Week 1 |
| 1.2.1.9 | Password reset via email | Week 1 |
| 1.2.2.1 | Optional profile fields | Week 1 |
| 1.2.2.2 | Per-field profile privacy | Week 1 |
| 1.2.2.3 | Contributor visibility preference | Week 1 |
| 1.2.2.4 | Profile photo upload | Week 1 |
| 1.2.2.5 | Saved stories in profile | Week 3 |
| 1.3.2.4 | Feed sort by most popular | Week 3 |
| 1.3.4 | Timeline feature | Week 3 |
| 1.3.5.1 | Search by narrative text and tags | Week 2 |
| 1.3.5.3 | Filter by tags | Week 2 |
| 1.3.6 | Tags | Week 2 |
| 1.4.2.1–1.4.2.2 | Audio and video uploads | Week 2 |
| 1.3.5.7 | Current-location radius-based filtering | Week 2 |
| 1.5.1 | Reporting workflow | Week 4 |
| 1.6.1–1.6.3 | Notifications | Week 4 |
| 1.7.1 | Points system | Week 5 |
| 1.7.2 | Badges and achievements | Week 5 |

---

## Testing Strategy

### Unit Tests
- Verification code TTL expiry and single-use invalidation
- Password reset token lifecycle
- Profile field visibility enforcement
- Tag slug format validation and per-story duplicate prevention
- Audio/video MIME type and size validation
- Bookmark idempotency
- Points award, deduction, and floor-at-zero logic
- Badge trigger conditions
- Notification preference filtering
- Current-location radius filter parameter validation
- Radius-based story distance filtering logic

### Integration Tests
- Register → verify email → account active → login succeeds
- Forgot password → reset link → new password set → old token rejected
- Upload audio → appears playable on story page
- Tag a story → `GET /tags/:slug/stories` returns it
- Bookmark story → appears in `GET /users/:id/bookmarks`
- Report story → admin sees it → admin resolves → status updated
- Like story → points awarded → unlike → points deducted
- Publish story → story-count badge awarded
- Apply current-location radius filter → only stories within the selected radius are returned on map and feed
- Deny location permission → current-location filter cannot be applied and a meaningful message is shown

### Manual Smoke Test
Walk through all new flows on the deployed production URL. Re-verify the three MVP core flows to confirm no regressions.

---

## Risk Register

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Email provider setup delays Week 1 | Medium | High | Spike on Day 1 of Week 1; use Resend (minimal setup) |
| Audio/video playback compatibility across browsers | Medium | Medium | Use standard HTML5 elements; test on Chrome, Firefox, Edge during Week 2 |
| Timeline UI complexity underestimated | Medium | High | Start timeline frontend on Week 3 Day 1; simple chronological list is an acceptable fallback |
| Points edge cases (concurrent actions, deductions below zero) | Medium | Medium | Unit test edge cases before implementing; enforce floor of 0 |
| Regressions in MVP flows after schema migrations | Medium | High | Run MVP integration tests in CI after every migration; verify on production immediately after deploy |

---

## Definition of Done

A feature is **done** when:
1. The endpoint is implemented and returns correct responses for both happy and error paths
2. The frontend consumes the endpoint and renders correctly
3. Role-based access is enforced where applicable
4. At least one automated test covers the happy path
5. The feature works on the production URL

The **Final Milestone** is done when:
1. Every deferred requirement from MVP is implemented and verified on production
2. All three MVP core flows pass without regression
3. The full test suite passes in CI
4. README and API reference are updated and committed