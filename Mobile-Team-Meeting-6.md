
## Details

**Date:** 06 / 05 / 2026  
**Location:** Google Meet / WhatsApp Follow-up  
**Duration:** 22:00 – 22:30  
**Note Taker:** Mert Eren Kaplan  

---

## Attendees

- [x] Mert Eren Kaplan  
- [x] Osman Yusuf Tosun  
- [x] Oğuz Semih Arık  

---

## Agenda

1. Plan the mobile email verification flow after registration (#189)
2. Discuss forgot password and reset password flow requirements on mobile (#191)
3. Review points and earned badges display on mobile profile screens (#192)
4. Plan story/comment reporting flow with reason selection modal (#214)
5. Discuss admin moderation panel requirements for reports, stories, users, and tags (#215)
6. Define the profile story listing requirement and backend support needed for public profiles (#541)
7. Assign ownership for the selected issues and align implementation order
8. Identify regression areas around authentication, profile, reports, and moderation flows

---

## Discussion Items

- The team reviewed the remaining mobile-related issues for the final milestone and discussed how they should be prioritized.
- Issue ownership was distributed according to current workload and implementation focus.
- Mert took responsibility for issues #189 and #215.
- Osman took responsibility for issues #191 and #214.
- Oğuz took responsibility for issue #192.
- The team discussed the email verification flow after registration. It was agreed that the mobile app should include an intermediate verification screen where users enter a 6-digit code before accessing their account.
- The forgot password and reset password flow was reviewed. The team discussed adding a mobile-friendly recovery flow with email submission, reset token handling, password validation, and proper success/error feedback.
- The profile gamification issue was discussed. The team agreed that total points and earned badges should be visible on both own profile and public profile screens in a mobile-friendly layout.
- The reporting flow for stories and comments was reviewed. The team discussed using a modal or bottom sheet where users can select a report reason and optionally provide details for the “Other” reason.
- The admin moderation panel issue was discussed at a high level. The team identified reports, stories, users, and tags as the main admin sections that need to be accessible only to admin users.
- The team also discussed the need to show stories on public profile pages. Since the current public profile endpoint does not return a story list, a separate paginated backend endpoint was considered necessary.
- Oğuz was asked to create and handle the profile story display related issue (#541).
- The team emphasized that profile story rendering should respect published/draft/removed story states and should not expose inappropriate or unavailable content.
- The team agreed that mobile implementations should remain consistent with frontend behavior where applicable.
- Regression testing areas were identified, especially authentication, profile screens, story detail, reporting actions, and admin-only navigation.

---

## Action Items

| # | Details | Assignee(s) | Deadline |
|----|---------|-------------|----------|
| 1 | Implement email verification flow and related authentication behavior (#189) | Mert | 06.05.2026 |
| 2 | Implement admin moderation panel for reports, content, users, and tags (#215) | Mert | 06.05.2026 |
| 3 | Implement forgot password and reset password flow (#191) | Osman | 06.05.2026 |
| 4 | Implement report button for stories and comments with reason selection modal (#214) | Osman | 06.05.2026 |
| 5 | Implement points total and earned badges display on user profile (#192) | Oğuz | 06.05.2026 |
| 6 | Create and implement profile story listing support for public profiles (#541) | Oğuz | 06.05.2026 |
| 7 | Ensure profile story display respects published, draft, removed, inactive, and banned user states | Oğuz | During implementation |
| 8 | Keep mobile behavior consistent with frontend where applicable | Everyone | During implementation |
| 9 | Run regression tests for auth, profile, story detail, reporting, and admin moderation flows | Everyone | After implementation |

---
