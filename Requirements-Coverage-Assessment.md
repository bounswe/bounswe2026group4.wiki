# Requirements Coverage Assessment

Last updated: April 30, 2026

## Current GitHub Issue Snapshot

As of April 30, 2026, the repository has 321 listed issues in the checked range: 259 closed and 62 open.

The Final Release milestone has 113 issues: 58 closed and 55 open. This means the final milestone is active but still carries a significant amount of implementation, QA, and documentation work.

Important closed final-release items include profile editing and photo support (#223, #224, #196, #198, #202), follow/unfollow backend and mobile support (#399, #400, #385, #390), account deletion and anonymization backend/mobile support (#401, #425, #194), bookmarks backend support (#218, #219, #234), media backend support (#225, #226), tag backend support (#209, #212, #216, #432), notifications backend support (#220, #221), radius filtering backend support (#387), popular feed backend support (#429), and security hardening (#388).

Important open final-release items include email verification and password reset (#193, #201, #179, #180, #189, #191, #204), timeline (#183, #190, #227), reporting and moderation (#210, #211, #214, #215, #228, #229, #230, #231), gamification display and endpoints (#178, #186, #188, #192), notification UI (#184, #195), geographic search and filtering polish (#272, #273, #274, #322, #360, #370, #389, #391, #458), exact date/time support (#381, #459), tag/feed integration bug (#470), and profile anonymization gaps (#394, #462).

## Status Legend

| Status | Meaning |
|---|---|
| Completed | Implemented and represented by closed issues and/or local modules/tests. |
| Partially implemented | Some layers are done, but at least one client, backend, integration, or QA path remains open. |
| Planned for final delivery | Explicitly planned in the final milestone and tracked by open issues. |
| At risk | Planned, but broad, late, blocked, or covered by several open issues. |
| Out of scope for final delivery | Not currently planned for the final delivery. |

## Coverage Summary

| Requirement area | Current status | Final delivery expectation | Evidence and remaining plan | Priority |
|---|---|---|---|---|
| 1.1.1 Guest users | Completed / partially implemented | Covered | Guest map, feed, story detail, search, and filtering are part of the MVP implementation. Remaining guest-facing risks come from final search/filter additions such as radius filtering and tag/feed consistency (#470, #272, #389, #391). | High |
| 1.1.2 Registered users | Partially implemented | Covered | Login/logout, story submission, likes, comments, profile management, following, and account deletion are represented in closed issues and modules. Save/bookmark has backend support but frontend/mobile delivery remains open (#208, #213, #217). Reporting remains open (#210, #214, #228). | High |
| 1.1.3 Admins | Planned for final delivery / at risk | Covered if Week 5 scope lands | Admin report review, content removal, user ban, tag removal, and report resolution are all in the final plan. Backend and client issues are still open (#229, #230, #231, #211, #215). This is one of the highest-risk remaining areas. | Critical |
| 1.2.1 Login and registration | Partially implemented | Covered | Basic registration/login/logout exists from MVP. Email verification and forgot/reset password remain open (#193, #201, #204, #179, #180, #189, #191). Password change after login is not clearly tracked and should be verified or split into a small follow-up issue. | Critical |
| 1.2.2 User profile management | Mostly completed | Covered | Profile update, profile photo, optional fields, and visibility controls are represented by closed backend/frontend/mobile issues (#223, #224, #196, #198, #202, #397). Remaining risks are profile anonymization and private username handling across clients (#394, #462). Saved stories in profile depends on open client work (#208, #217). | High |
| 1.2.3 Public profile display | Partially implemented | Covered | Profile display exists, and points/badges backend modules exist. Full final coverage needs public display of points/badges (#186, #188, #192) and private contributor/name behavior fixes (#394, #462). | High |
| 1.3.1 Map view | Partially implemented | Covered | Core map pins, previews, zoom/pan, and story opening are part of MVP. Remaining final work includes location search/autocomplete, auto-zoom, GeoJSON/standards consumption, and current-location filtering polish (#272, #273, #274, #322, #360, #370, #389, #391, #458). | High |
| 1.3.2 Feed view | Partially implemented | Covered | Feed cards, pagination/scrolling, and recent feed exist. Popular sort backend is closed (#429), but frontend/mobile controls are open (#207, #213). Filter preservation and tags in feed need validation; backend tag response bug is open (#470). | High |
| 1.3.3 Story page | Partially implemented | Covered | Story detail, metadata, likes, and comments exist. Backend audio/video support is closed (#225, #226), but frontend/mobile playback/submission pieces remain open (#197, #200). Reporting option remains open (#210, #214, #228). | High |
| 1.3.4 Timeline | Planned for final delivery / at risk | Covered if Week 3 scope lands late | Timeline is explicitly planned, but backend, frontend, and mobile issues remain open (#227, #183, #190). Because it spans backend and two clients, it should be prioritized before broader polish. | Critical |
| 1.3.5 Search and filtering | Partially implemented / at risk | Covered | Base search/filter exists and combine-search bug was closed (#359). Tag filtering is partly closed (#216, #464) but a feed tag response bug remains (#470). Current-location radius filtering has backend support (#387), but frontend/mobile/geocoding/location UX issues remain open (#272, #273, #274, #322, #360, #370, #389, #391, #458). | Critical |
| 1.3.6 Tags | Partially implemented | Covered | Backend tag listing, creation, tag page, story assignment, and filtering have closed issues (#209, #212, #216, #432). Frontend tag browsing/filtering is partly open (#199, #203, #205), and feed responses still need tag inclusion (#470). | High |
| 1.4.1 Story submission | Partially implemented | Covered | MVP story submission exists. Final work includes exact date/time and EDTF support (#381, #459), tag UX/client integration (#197, #199, #203, #205), and location search/autocomplete (#360, #370). | High |
| 1.4.2 Media upload and management | Partially implemented | Covered | Backend supports audio/video upload and server-side validation (#225, #226). Client-side audio/video upload and story playback remain open (#197, #200). | High |
| 1.4.3 Story lifecycle and visibility | Partially implemented | Covered | Account deletion/anonymization and hard-delete cleanup are represented (#401, #425). Full moderation lifecycle needs admin removal endpoints, moderation reason storage/display, and owner-visible status verification (#230, #211, #215). | High |
| 1.5 Reporting and moderation | Planned for final delivery / at risk | Covered if Week 5 scope lands | Reporting and admin moderation are planned for Week 5, but the main backend and client issues remain open (#228, #229, #230, #231, #210, #211, #214, #215). This should be treated as critical path. | Critical |
| 1.6 Notifications | Partially implemented | Covered | Backend notification models, triggers, endpoints, and preferences are represented by closed issues (#220, #221) and local `backend/apps/notifications`. Client notification panels remain open (#184, #195), and later triggers for badges/reports/moderation must be verified once those features land. | High |
| 1.7 Gamification | Partially implemented | Covered | Local backend gamification module and tests exist, but points field/endpoints and public display remain open (#178, #188, #186, #192). Badge notification integration should be verified with notification UI. | High |
| 2.1 Performance | Partially implemented / needs validation | Covered through final QA | No dedicated performance evidence was found in the issue snapshot. Final plan should add smoke/performance checks for feed, map, story detail, like/comment, and search/filter under representative data. | Medium |
| 2.2 Usability | Partially implemented | Covered through final QA | Validation/error UX is present across existing forms and acceptance tests are being added (#456, #476, #477, #478, #480, #481). Remaining usability risk is concentrated in search/filter, map radius permissions, and irreversible actions. | High |
| 2.3 Reliability | Partially implemented / needs validation | Covered through final QA | Backend tests exist for many modules. Final QA should specifically verify failed saves/uploads, media consistency, and network/backend failure behavior in mobile and web acceptance tests. | High |
| 2.4 Security and privacy | Partially implemented | Covered | Password hashing, rate limiting, CSP, profile visibility, and anonymization have closed work (#388, #397, #401, #425). Remaining privacy risks are private username/comment handling (#394) and frontend anonymization support (#462). HTTPS must be verified on production deployment. | Critical |
| 2.5 Compatibility | Partially implemented / needs validation | Covered through final QA | Web and mobile clients exist. The final plan should explicitly smoke test Chrome, Firefox, Edge, responsive web layouts, and Expo/mobile flows after media, timeline, notification, and moderation features land. | Medium |

## Requirements Covered by Final Delivery

The final milestone plan still aims to cover all currently defined functional requirement areas: profile/privacy, account deletion, follows, media, tags, enhanced search/filtering, timeline, email verification, password reset, notifications, gamification, reporting, and admin moderation.

The current plan is realistic only if the team treats the following as critical path before polish:

1. Reporting and admin moderation: #228, #229, #230, #231, #210, #211, #214, #215
2. Email verification/password reset/email provider: #193, #201, #204, #179, #180, #189, #191
3. Timeline: #227, #183, #190
4. Search/filtering completion: #470, #272, #273, #274, #322, #360, #370, #389, #391, #458
5. Privacy/anonymization correctness: #394, #462
6. Client delivery for bookmarks, notifications, gamification, and media playback: #208, #213, #217, #184, #195, #186, #188, #192, #197, #200

## Missing or Partially Implemented Requirements

| Gap | Requirement refs | Current evidence | Plan |
|---|---|---|---|
| Admin moderation is not complete end-to-end | 1.1.3, 1.5, 1.4.3 | Week 5 scope and open issues #229, #230, #231, #211, #215 | Implement backend endpoints first, then protected admin UI, then run report-to-resolution integration test. |
| User reporting is not complete end-to-end | 1.1.2.8, 1.3.3.6, 1.5.1 | Open issues #228, #210, #214 | Ship report creation endpoint and reason modal before admin panel integration. |
| Email-dependent auth remains open | 1.2.1.2, 1.2.1.9 | Open issues #193, #201, #204, #179, #180, #189, #191 | Complete provider integration, backend flows, then web/mobile screens. Verify registration and reset flows manually. |
| Timeline is not complete | 1.3.4, 1.3.5.5, 1.3.5.11 | Open issues #227, #183, #190 | Prioritize backend endpoint and one client path first; add location-scope integration afterward. |
| Search/filtering has unresolved integration gaps | 1.1.1.5-1.1.1.6, 1.3.5 | Closed backend work exists, but #470 and geolocation/search issues remain open | Fix tag response bug, finish geocoding/location permission UX, then document acceptance tests for feed/map filtering. |
| Tags are not fully surfaced everywhere | 1.3.6, 1.4.1.3 | Backend mostly closed; client/tag page and feed response issues remain open (#199, #203, #205, #470) | Finish tag chips/tag page/filter UI, verify maximum 3 tags and duplicate prevention in clients. |
| Audio/video is backend-heavy but not fully client-complete | 1.3.3.4-1.3.3.5, 1.4.2 | Backend closed #225, #226; client open #197, #200 | Add upload controls and playback components, then smoke test file type/size validation. |
| Bookmarks/saved stories are not fully client-complete | 1.1.2.6-1.1.2.7, 1.2.2.5 | Backend closed #218, #219; frontend/mobile open #208, #213, #217 | Add web/mobile bookmark buttons and saved profile tab. |
| Notifications are backend-complete but UI-incomplete | 1.6 | Backend closed #220, #221; client open #184, #195 | Finish notification panels and preference screens; verify triggers after reporting/gamification land. |
| Gamification needs final API/display verification | 1.7, 1.2.3.1 | Local backend module exists; issues #178, #186, #188, #192 open | Finish points/badges endpoints and profile UI; verify award/deduct/badge thresholds. |
| Privacy/anonymization has known client bugs | 1.2.2.2, 1.2.2.3, 1.2.3.2, 2.4.5 | Open #394 and #462 | Treat as release-blocking privacy defects; verify comments, stories, profile pages, and deleted-user views. |
| Non-functional coverage needs explicit test evidence | 2.1-2.5 | Existing tests are module-level; final performance/browser/reliability evidence is not clearly documented | Add final smoke checklist and basic performance observations to release docs. |

## Prioritized Remainder Plan

### Priority 0: Release blockers

- Close privacy defects #394 and #462 before public release validation.
- Implement user reporting and admin moderation end-to-end (#228, #229, #230, #231, #210, #211, #214, #215).
- Complete email provider, email verification, and password reset flows (#193, #201, #204, #179, #180, #189, #191).
- Fix tag data consistency in feed responses (#470).

### Priority 1: Core final-milestone features

- Finish timeline backend and client views (#227, #183, #190).
- Finish current-location and geocoding-based filtering across web/mobile (#272, #273, #274, #322, #360, #370, #389, #391, #458).
- Finish notification panels and preference UI (#184, #195).
- Finish bookmarks/saved stories client work (#208, #213, #217).
- Finish audio/video client upload and playback (#197, #200).

### Priority 2: Completeness and polish

- Complete points/badges endpoints and public profile display (#178, #186, #188, #192).
- Complete exact date/time and EDTF story metadata support (#381, #459).
- Complete feature test case documents and final documentation (#456, #476, #477, #478, #480, #481, #483).
- Verify final milestone README/API updates after endpoints stabilize.

## Risk Assessment

| Risk | Impact | Mitigation |
|---|---|---|
| Too many Final Release issues remain open close to the May 14, 2026 deadline | High | Freeze non-critical polish after Priority 0 and Priority 1. Use small, independently testable PRs. |
| Admin/reporting work is scheduled late and spans backend plus clients | High | Start backend endpoints immediately and use simple admin UI first. |
| Email provider setup blocks auth verification and reset | High | Complete provider credentials and test email delivery before building final UI polish. |
| Search/filtering behavior differs across map, feed, and timeline | High | Create one shared acceptance checklist for filter combinations and run it on all three surfaces. |
| Privacy bugs ship into final release | High | Treat private usernames/anonymization as release blockers, not polish. |
| Non-functional requirements lack measurable evidence | Medium | Add final smoke/performance/browser notes to release documentation. |

## Documentation Follow-up

This assessment should be linked from the Final Milestone Plan wiki page after team review. Once the open issues above are closed, the same table should be updated from "Partially implemented" or "Planned" to "Completed" and the release documentation should include the final test evidence.
