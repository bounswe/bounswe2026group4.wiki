This report enumerates every user interface in the Local History Story Map project across both the **web frontend** (React + Vite) and the **mobile** app (React Native / Expo). For each UI it lists a short description, the UX contribution, and direct links to the source code in this repository.Per the milestone guidelines, UIs that were newly created or significantly modified after MVP Milestone include a screenshot. 


---

## 1. Login

**Milestone:** MVP 

**Short description:** Email + password login screen with link to register / forgot-password flows.

**UX contribution:** Single-purpose entry point that minimizes cognitive load on returning users; inline validation surfaces wrong-password feedback (improved in `5309360`) before the user retries.

**Frontend code:**
- [frontend/src/pages/LoginPage.jsx](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/src/pages/LoginPage.jsx)

**Mobile code:**
- [mobile/src/features/auth/presentation/screens/AuthScreen.tsx](https://github.com/bounswe/bounswe2026group4/blob/main/mobile/src/features/auth/presentation/screens/AuthScreen.tsx)

---

## 2. Register

**Milestone:** MVP.

**Short description:** New-account form (email, password, username) with verification email follow-up.

**UX contribution:** Two-step pattern — create account, then verify via email — prevents bot signups and educates users on the upcoming verify step.

**Frontend code:**
- [frontend/src/pages/RegisterPage.jsx](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/src/pages/RegisterPage.jsx)

**Mobile code:**
- [mobile/src/features/auth/presentation/screens/AuthScreen.tsx](https://github.com/bounswe/bounswe2026group4/blob/main/mobile/src/features/auth/presentation/screens/AuthScreen.tsx)

---

## 3. Verify Email

**Milestone:** Final Release.

**Short description:** Confirms the email address linked to the account via a one-time token.

**UX contribution:** Auto-detects the token from the URL / deep link and posts to the backend with no manual user action beyond opening the link.

**Frontend code:**
- [frontend/src/pages/VerifyEmailPage.jsx](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/src/pages/VerifyEmailPage.jsx)

**Frontend screenshot:** 
<img width="1440" height="900" alt="verify-email" src="https://github.com/user-attachments/assets/51b8052b-c505-4221-a339-8e78737979b8" />

**Mobile code:**
- [mobile/src/features/auth/presentation/screens/VerifyEmailScreen.tsx](https://github.com/bounswe/bounswe2026group4/blob/main/mobile/src/features/auth/presentation/screens/VerifyEmailScreen.tsx)

**Mobile screenshot:**
<br>
<kbd>
<img width="300" height="600" alt="WhatsApp Image 2026-05-16 at 17 21 13" src="https://github.com/user-attachments/assets/96407cbb-693e-49d0-ab1f-853027b135cc">
</kbd>

---

## 4. Forgot Password

**Milestone:** Final Release.

**Short description:** Lets a logged-out user request a password-reset email.

**UX contribution:** Always succeeds visually (does not leak account existence) and explains the next step ("check your inbox") to set expectations.

**Frontend code:**
- [frontend/src/pages/ForgotPasswordPage.jsx](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/src/pages/ForgotPasswordPage.jsx)

**Frontend screenshot:** 
<img width="1440" height="900" alt="reset-password" src="https://github.com/user-attachments/assets/801e0678-fa9e-4fff-a1be-d42b3e1b85c4" />


**Mobile code:**
- [mobile/src/features/auth/presentation/screens/ForgotPasswordScreen.tsx](https://github.com/bounswe/bounswe2026group4/blob/main/mobile/src/features/auth/presentation/screens/ForgotPasswordScreen.tsx)

**Mobile screenshot:**
<br>
<kbd>
<img width="300" height="600" alt="WhatsApp Image 2026-05-16 at 17 21 13 (1)" src="https://github.com/user-attachments/assets/ef5862ad-769c-4a58-b812-c6ce159c8f30">
</kbd>


---

## 5. Profile Completion / Edit Profile

**Milestone:** Final Release.

**Short description:** Asks newly registered users (or any user editing their profile) to fill display name, bio, avatar, and preferences.

**UX contribution:** Progressive disclosure — required basics first, optional fields later — and reuses the same form for completion and edit to keep mental model consistent.

**Frontend code:**
- [frontend/src/pages/ProfileCompletionPage.jsx](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/src/pages/ProfileCompletionPage.jsx)
- [frontend/src/components/Profile](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/src/components/Profile)


**Frontend screenshot:** 
<img width="1440" height="900" alt="profile-complete" src="https://github.com/user-attachments/assets/3eb2c393-c9fb-4659-ae05-5cf604ba2719" />
<img width="1440" height="900" alt="edit_profile" src="https://github.com/user-attachments/assets/b4b900a9-f06d-4217-9d24-f98f476d3ada" />


**Mobile code:**
- [mobile/src/features/profile/presentation/screens/ProfileCompletionScreen.tsx](https://github.com/bounswe/bounswe2026group4/blob/main/mobile/src/features/profile/presentation/screens/ProfileCompletionScreen.tsx)

**Mobile screenshot:**
<table>
<tr>
<td><img src="https://github.com/user-attachments/assets/b397986f-9acf-4b86-95fb-f03462df3dbb" width="180"></td>
<td><img src="https://github.com/user-attachments/assets/a0c847b3-fc33-41b6-9c8b-2de626073579" width="180"></td>
<td><img src="https://github.com/user-attachments/assets/0c9ca59a-cbcb-4248-964d-3dc92cda6417" width="180"></td>
<td><img src="https://github.com/user-attachments/assets/353590fd-3db6-4813-a269-80b79b90f21b" width="180"></td>
<td><img src="https://github.com/user-attachments/assets/100a9aa5-8c2c-4db6-ad8b-a6e59548b11d" width="180"></td>
</tr>

<tr>
<td><img src="https://github.com/user-attachments/assets/4d0c2d1a-9825-404c-a88a-58b449dd7a0b" width="180"></td>
<td><img src="https://github.com/user-attachments/assets/4c251972-8d90-4d75-98e5-32f2531dee27" width="180"></td>
<td><img src="https://github.com/user-attachments/assets/6962adfa-b8f3-4b8c-bff3-5704822f54c4" width="180"></td>
<td><img src="https://github.com/user-attachments/assets/3a0bdcb3-bfcc-49fe-b4f3-b844d9af7eea" width="180"></td>
<td></td>
</tr>
</table>

---

## 6. Profile

**Milestone:** Final Release (significantly modified — edit profile, delete account, reset password added; badges, saved and published stories displayed).

**Short description:** User's profile page hosting published stories, bookmarked stories, earned badges, follow stats, and account actions (edit profile, change/reset password, delete account).

**UX contribution:** Single home for everything "mine" — content, saved items, achievements, social graph, and security actions — with the action row now overflow-safe on small viewports. Bookmarks ("read later") sit alongside published stories so users manage all their content in one place; badges surface gamification progress without a separate destination.

**Frontend code:**
- [frontend/src/pages/ProfilePage.jsx](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/src/pages/ProfilePage.jsx)
- [frontend/src/components/Profile](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/src/components/Profile)
- [frontend/src/components/Follow](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/src/components/Follow)

**Frontend screenshot:** 
<img width="1440" height="900" alt="profile_page" src="https://github.com/user-attachments/assets/03ac88c6-0705-436c-8e89-e4fc438658e5" />


**Mobile code:**
- [mobile/src/features/profile/presentation/screens/ProfileScreen.tsx](https://github.com/bounswe/bounswe2026group4/blob/main/mobile/src/features/profile/presentation/screens/ProfileScreen.tsx)
- [mobile/src/features/bookmarks/presentation/screens/BookmarkScreen.tsx](https://github.com/bounswe/bounswe2026group4/blob/main/mobile/src/features/bookmarks/presentation/screens/BookmarkScreen.tsx)
- [mobile/src/features/gamification/presentation/screens/GamificationScreen.tsx](https://github.com/bounswe/bounswe2026group4/blob/main/mobile/src/features/gamification/presentation/screens/GamificationScreen.tsx)

**Mobile screenshot:**
<br>
<kbd>
<img width="200" height="400" alt="image" src="https://github.com/user-attachments/assets/9dfbc2ed-aea7-4cf7-ae80-ab6b37788b75">
<img width="200" height="400" alt="image" src="https://github.com/user-attachments/assets/59eb22c6-ba4a-4664-a854-638c0b09a349">
<img width="200" height="400" alt="image" src="https://github.com/user-attachments/assets/01e66064-d9f5-47b3-a553-55296be0905d">
</kbd>

**Screenshot title:** Profile screen (mobile) — including bookmarks and badges sections

---

## 7. Map

**Milestone:** Final Release (significantly modified — auto zoom, pin clustering, story pin UX improvements, search result indicators).

**Short description:** Interactive world map showing pins for every story, with filter chips and clustering.

**UX contribution:** Spatial discovery: users explore history geographically; pin UI matches the Story Card so visual language is consistent across views; zoom controls and "return to map" link improve navigation between Map ↔ Timeline.

**Frontend code:**
- [frontend/src/pages/MapPage.jsx](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/src/pages/MapPage.jsx)
- [frontend/src/components/MapView](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/src/components/MapView)
- [frontend/src/components/MapPicker](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/src/components/MapPicker)

**Frontend screenshot:** 
<img width="1440" height="900" alt="map" src="https://github.com/user-attachments/assets/e0d6c63c-49b4-46dc-ae2f-0aa54cfe4b22" />

**Mobile code:**
- [mobile/src/features/map/presentation/screens/MapScreen.tsx](https://github.com/bounswe/bounswe2026group4/blob/main/mobile/src/features/map/presentation/screens/MapScreen.tsx)

**Mobile screenshot:**
<br>
<kbd>
<img width="300" height="600" alt="WhatsApp Image 2026-05-16 at 17 21 14 (10)" src="https://github.com/user-attachments/assets/10a4aa79-e4c4-4b28-a7ef-4f8efe3a22b3">
</kbd>


---

## 8. Feed

**Milestone:** Final Release (significantly modified — sort by most popular added, tags indicated on story cards).

**Short description:** Reverse-chronological list of recent stories with sort/filter controls and story cards.

**UX contribution:** Default landing for casual browsing; sort toggle now fully visible on narrow screens; mobile story preview shows a clean summary card without layout overflow.

**Frontend code:**
- [frontend/src/pages/FeedPage.jsx](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/src/pages/FeedPage.jsx)
- [frontend/src/components/StoryCard](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/src/components/StoryCard)

**Frontend screenshot:**
<img width="1440" height="900" alt="feed" src="https://github.com/user-attachments/assets/68e3a9fa-a749-4d76-8843-054245b209da" />

**Mobile code:**
- [mobile/src/features/feed/presentation/screens/FeedScreen.tsx](https://github.com/bounswe/bounswe2026group4/blob/main/mobile/src/features/feed/presentation/screens/FeedScreen.tsx)

**Mobile screenshot:**
<br>
<kbd>
<img width="300" height="600" alt="WhatsApp Image 2026-05-16 at 17 21 14 (11)" src="https://github.com/user-attachments/assets/cbdd8bd5-639b-40bd-be1b-efb0cd2d8cab">
</kbd>


---

## 9. Timeline

**Milestone:** Final Release .

**Short description:** Chronological view of stories filtered by period, location proximity, or tag, with BC-era support.

**UX contribution:** Adds a time axis to discovery (Map handles place, Timeline handles era); filters added on Timeline now persist into Map and Feed views; removed redundant search bar and Back button so the view stays focused on the period selector.

**Frontend code:**
- [frontend/src/pages/TimelinePage.jsx](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/src/pages/TimelinePage.jsx)
- [frontend/src/components/Timeline](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/src/components/Timeline)

**Frontend screenshot:** 
<img width="1440" height="900" alt="timeline" src="https://github.com/user-attachments/assets/249711ea-b659-462d-b8a2-a21e556ae596" />

**Mobile code:**
- [mobile/src/features/timeline/presentation/screens/TimelineScreen.tsx](https://github.com/bounswe/bounswe2026group4/blob/main/mobile/src/features/timeline/presentation/screens/TimelineScreen.tsx)
- [mobile/src/features/timeline/presentation/components/TimelinePeriodSelector.tsx](https://github.com/bounswe/bounswe2026group4/blob/main/mobile/src/features/timeline/presentation/components/TimelinePeriodSelector.tsx)
- [mobile/src/features/timeline/presentation/components/TimelineCard.tsx](https://github.com/bounswe/bounswe2026group4/blob/main/mobile/src/features/timeline/presentation/components/TimelineCard.tsx)

**Mobile screenshot:**
<br>
<kbd>
<img width="300" height="600" alt="WhatsApp Image 2026-05-16 at 17 21 14 (12)" src="https://github.com/user-attachments/assets/b9c812d1-5718-4b8c-b6a7-bda66ebca8c8">
</kbd>

---

## 10. Story Detail

**Milestone:** Final Release (significantly modified — BC date and exact-date support, multiple image-audio-video support, reporting and saving functionality).

**Short description:** Full view of a single story: text, photos, location mini-map, date, tags, plus inline interactions (like, comment, bookmark) and a "report" sheet for flagging content.

**UX contribution:** Combines content, conversation, and moderation tools on one screen so readers can react, save, or report without context-switching; embedded mini-map and exact-date label anchor the story in time and place; the report sheet uses predefined reasons so flagging is a two-tap action.

**Frontend code:**
- [frontend/src/pages/StoryDetailPage.jsx](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/src/pages/StoryDetailPage.jsx)
- [frontend/src/components/StoryDetailMap](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/src/components/StoryDetailMap)
- [frontend/src/components/Interactions](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/src/components/Interactions)
- [frontend/src/components/Report](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/src/components/Report)


**Frontend screenshot:** 
<img width="1440" height="900" alt="Screenshot 2026-05-16 at 16 17 15" src="https://github.com/user-attachments/assets/7bee6a75-46ff-42ba-8375-8a158f55909b" />
<img width="1440" height="900" alt="Screenshot 2026-05-16 at 16 17 22" src="https://github.com/user-attachments/assets/2593c4a5-5647-4a7b-af95-f2ceee708be7" />

**Mobile code:**
- [mobile/src/features/stories/presentation/screens/StoryScreen.tsx](https://github.com/bounswe/bounswe2026group4/blob/main/mobile/src/features/stories/presentation/screens/StoryScreen.tsx)
- [mobile/src/features/interactions/presentation/screens/InteractionScreen.tsx](https://github.com/bounswe/bounswe2026group4/blob/main/mobile/src/features/interactions/presentation/screens/InteractionScreen.tsx)
- [mobile/src/features/reports/presentation/screens/ReportScreen.tsx](https://github.com/bounswe/bounswe2026group4/blob/main/mobile/src/features/reports/presentation/screens/ReportScreen.tsx)
- [mobile/src/features/reports/presentation/components/ReportSheet.tsx](https://github.com/bounswe/bounswe2026group4/blob/main/mobile/src/features/reports/presentation/components/ReportSheet.tsx)

**Mobile screenshot:**
<br>
<kbd>
<img width="300" height="600" alt="WhatsApp Image 2026-05-16 at 17 21 14 (13)" src="https://github.com/user-attachments/assets/0e4f198d-2211-48ec-827d-278ddb918049">
<img width="300" height="600" alt="WhatsApp Image 2026-05-16 at 17 21 14 (14)" src="https://github.com/user-attachments/assets/a809bf24-5c4d-48e7-ad65-3b8a8b5aacde">
</kbd>

---

## 11. Story Submission

**Milestone:** Final Release (multimedia support, geocoded location search for pin selection, tag system).

**Short description:** Multi-step form for creating a story: title, body, location picker, date (incl. BC), tags, media.

**UX contribution:** Map picker reuses the same map component users browse with; BC date input is identical in shape to AD input so the field doesn't gain visual weight; mobile preview card mirrors what readers will see in the Feed.

**Frontend code:**
- [frontend/src/pages/SubmitStoryPage.jsx](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/src/pages/SubmitStoryPage.jsx)
- [frontend/src/components/MapPicker](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/src/components/MapPicker)

**Frontend screenshot:** 
<img width="1440" height="900" alt="Screenshot 2026-05-16 at 16 14 00" src="https://github.com/user-attachments/assets/0fe6a57a-ba21-4317-89b6-50dfec3d52a2" />

**Mobile code:**
- [mobile/src/features/submissions/presentation/screens/SubmissionScreen.tsx](https://github.com/bounswe/bounswe2026group4/blob/main/mobile/src/features/submissions/presentation/screens/SubmissionScreen.tsx)

**Mobile screenshot:**
<br>
<kbd>
<img width="200" height="400" alt="WhatsApp Image 2026-05-16 at 17 21 14 (15)" src="https://github.com/user-attachments/assets/d21d1ea6-1ede-489a-aa40-b15916db9dc4">
<img width="200" height="400" alt="WhatsApp Image 2026-05-16 at 17 21 14 (16)" src="https://github.com/user-attachments/assets/789d9395-b331-4345-9214-0d95fc8bef39">
<img width="200" height="400" alt="WhatsApp Image 2026-05-16 at 17 21 14 (17)" src="https://github.com/user-attachments/assets/a16557e8-94bd-4601-ad04-7b7c1ebdd1fc">
</kbd>


---

## 12. Search & Filter

**Milestone:** Final Release (tag, geocoded location, proximity filtering added).

**Short description:** Global search across stories, tags, and users; advanced filter panel with year range, location proximity, and tags.

**UX contribution:** One filter model shared across Map / Feed / Timeline so users learn it once; the mobile filter page now scrolls and submits reliably on small screens.

**Frontend code:**
- [frontend/src/components/SearchFilter](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/src/components/SearchFilter)

**Frontend screenshot:** Search and Filter tab visible on Map screenshot

**Mobile code:**
- [mobile/src/features/search/presentation/screens/SearchScreen.tsx](https://github.com/bounswe/bounswe2026group4/blob/main/mobile/src/features/search/presentation/screens/SearchScreen.tsx)

**Mobile screenshot:**
<br>
<kbd>
<img width="300" height="600" alt="image" src="https://github.com/user-attachments/assets/c0f77f45-87b2-40a0-91f4-39b9638c6feb">
</kbd>



---

## 13. Tag Page

**Milestone:** Final Release.

**Short description:** Lists every story tagged with a given keyword and exposes follow-tag actions.

**UX contribution:** Turns tags into first-class browsing entities, letting users subscribe to a topic the same way they follow a user.

**Frontend code:**
- [frontend/src/pages/TagPage.jsx](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/src/pages/TagPage.jsx)
- [frontend/src/components/Tags](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/src/components/Tags)

**Frontend screenshot:** 
<img width="1440" height="900" alt="tag-page" src="https://github.com/user-attachments/assets/b7ee6bc4-ec47-4285-8c8f-3ff96804e816" />

**Mobile code:**
- Tag browsing is surfaced through [mobile/src/features/search/presentation/screens/SearchScreen.tsx](https://github.com/bounswe/bounswe2026group4/blob/main/mobile/src/features/search/presentation/screens/SearchScreen.tsx) and [mobile/src/features/stories/presentation/screens/StoryScreen.tsx](https://github.com/bounswe/bounswe2026group4/blob/main/mobile/src/features/stories/presentation/screens/StoryScreen.tsx).

**Mobile screenshot:**
<br>
<kbd>
<img width="300" height="600" alt="WhatsApp Image 2026-05-16 at 17 21 14 (18)" src="https://github.com/user-attachments/assets/770e61fb-0c08-44fe-9f5c-a7d3c6f632ba">
</kbd>


---

## 14. Notifications & Preferences

**Milestone:** Final Release.

**Short description:** In-app notification center plus a preferences screen to opt in/out of email and push categories.

**UX contribution:** Centralized control over how loud the app gets; per-category toggles instead of an all-or-nothing switch.

**Frontend code:**
- [frontend/src/pages/NotificationPreferencesPage.jsx](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/src/pages/NotificationPreferencesPage.jsx)
- [frontend/src/components/Notifications](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/src/components/Notifications)

**Frontend screenshot:** 
<img width="1440" height="900" alt="notification_settings" src="https://github.com/user-attachments/assets/992ca842-4424-4ca7-ab5d-8a12ac784fc0" />

**Mobile code:**
- [mobile/src/features/notifications/presentation/screens/NotificationScreen.tsx](https://github.com/bounswe/bounswe2026group4/blob/main/mobile/src/features/notifications/presentation/screens/NotificationScreen.tsx)
- [mobile/src/features/notifications/presentation/components/NotificationPreferencesSection.tsx](https://github.com/bounswe/bounswe2026group4/blob/main/mobile/src/features/notifications/presentation/components/NotificationPreferencesSection.tsx)

**Mobile screenshot:**
<br>
<kbd>
<img width="300" height="600" alt="WhatsApp Image 2026-05-16 at 17 21 14 (22)" src="https://github.com/user-attachments/assets/3cc6062c-5154-4ac4-9110-8197faa8073a">
</kbd>


---

## 15. Admin Panel

**Milestone:** Final Release.

**Short description:** Moderator/admin area covering the reports queue, story management, tag hygiene (merge/rename/remove), and user management (role assignment, ban, reset). On mobile, these flows are unified under a single Moderation screen.

**UX contribution:** Centralizes every privileged action behind one route group with consistent layout and double-confirm on destructive operations; reuses the public story card so admins see exactly what users see, plus admin-only buttons; tag hygiene prevents fragmentation ("WWII" vs "ww2") from polluting search and filter.

**Frontend code:**
- [frontend/src/pages/admin/AdminReportsPage.jsx](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/src/pages/admin/AdminReportsPage.jsx)
- [frontend/src/pages/admin/AdminStoriesPage.jsx](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/src/pages/admin/AdminStoriesPage.jsx)
- [frontend/src/pages/admin/AdminTagsPage.jsx](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/src/pages/admin/AdminTagsPage.jsx)
- [frontend/src/pages/admin/AdminUsersPage.jsx](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/src/pages/admin/AdminUsersPage.jsx)
- [frontend/src/components/AdminPanel](https://github.com/bounswe/bounswe2026group4/blob/main/frontend/src/components/AdminPanel)

**Frontend screenshot:** 
<img width="1440" height="900" alt="admin" src="https://github.com/user-attachments/assets/62570943-1651-4738-bdab-fabee1164ce5" />
<img width="1440" height="900" alt="admin2" src="https://github.com/user-attachments/assets/ef355d98-bd41-42f1-9b25-329ba42905db" />

**Mobile code:**
- [mobile/src/features/moderation/presentation/screens/ModerationScreen.tsx](https://github.com/bounswe/bounswe2026group4/blob/main/mobile/src/features/moderation/presentation/screens/ModerationScreen.tsx)

**Mobile screenshot:**
<br>
<kbd>
<img width="300" height="600" alt="WhatsApp Image 2026-05-16 at 17 21 14 (20)" src="https://github.com/user-attachments/assets/a7f5fc3b-0448-4bd8-8c48-cee8552ee7bd">
<img width="300" height="600" alt="WhatsApp Image 2026-05-16 at 17 21 14 (21)" src="https://github.com/user-attachments/assets/2030f8d0-94ff-4ea3-92b2-81b69dcf4548">
</kbd>

