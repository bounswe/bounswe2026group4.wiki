This meeting was conducted to evaluate the success of our own Milestone: Core Implementation Complete and to plan the remaining tasks for the MVP milestone. The discussion details about the MVP Milestone planning can be found on the [Milestone Planning Meeting](https://github.com/bounswe/bounswe2026group4/wiki/MVP-Milestone-Planning-Meeting) wiki page.

---

## Details

📅 **Date:** 02 / 04 / 2026  
📍 **Location:** Google Meet  
🕒 **Duration:** 20:00 – 20:50  
📝 **Note Taker:** Osman Yusuf Tosun  

---

## 👥 Attendees

- [x] Oğuz Semih Arık  
- [x] Ömer Faruk Çelik  
- [x] Sezin Doğan  
- [x] Mert Eren Kaplan  
- [x] Aysu Keskin  
- [x] Kemal Mahmutoğulları  
- [x] Osman Yusuf Tosun  
- [x] Ahmet Çağdaş Giritli  

---

## Agenda

1. Milestone deliverables review  
2. Deployment and infrastructure status  
3. Task distribution for remaining work  
4. Documentation and submission process  

---

## Discussion Items

- Current status of deployment was discussed.  
- A GitHub Actions workflow for generating the mobile APK file is required for the milestone deliverable.  
- RAM (Responsibility Assignment Matrix) responsibilities were reviewed and assigned.  
- Communication plan, sidebar structure, and homepage updates were discussed and assigned.  
- Clarification was needed regarding how milestone review documents should be uploaded to Moodle (as a link vs full document).  
- API documentation progress and expectations were reviewed.  
- UX design direction with domain focus was discussed.  
- General milestone evaluation and completeness were reviewed.
- Current status of teams are discussed and the scenario of the presentation is finalized.  

## Milestone Success Status — Core Implementation Complete

### Frontend

The **Core Implementation Complete** milestone has been successfully achieved in terms of frontend. All planned tasks were completed on time and the frontend reached a stable, fully functional state aligned with the project goals.

This milestone establishes the foundation of the application; covering authentication, core pages, interactions, and overall structure.

#### Completed Features

* Foundation & Setup:

   - Project structure setup  
   - Initial Docker setup  
   - Auth context, protected routes, and token management  
   - App layout shell with responsive navigation  

* Shared Components & UI:

   - Shared UI components (loading, error, empty states, etc.) — ✅ Completed  
   - Reusable components (e.g., StoryCard, layout elements) — ✅ Completed  

* Authentication:

   - Login page (Ömer Faruk Çelik) — ✅ Completed  
   - Registration page (Sezin Doğan) — ✅ Completed  

* Core Pages & Functionality:

   - Feed view with story cards and pagination — ✅ Completed  
   - Story detail page with full content and metadata — ✅ Completed  
   - Interactive map view with story pins — ✅ Completed  
   - Story submission form with map-based location picker — ✅ Completed  
   - User profile page with submitted stories — ✅ Completed  

* Search & Filtering:

   - Search bar and filter panel (text-based search) — ✅ Completed  

#### In Progress / Under Review

- Like & Comment functionality — 🔄 PR open, currently under review  
- Story card bug fix — 🔄 PR open, currently under review  

#### Status Summary

- ✅ All core features implemented  
- ✅ All tasks completed within deadline  
- 🔄 Minor improvements and interaction features under review  

#### Next Steps Toward MVP

- Extend search functionality to support **coordinate-based searching** (dependent on backend completion)  
- Finalize and merge open PRs (like/comment + bug fixes)  
- Continue integration and refinement for MVP readiness  

---

## Action Items for MVP 

| # | Details | Assignee(s) | Deadline |
|----|---------|-------------|----------|
| 1 | Implement GitHub Actions workflow for APK generation | Mobile Team | 06.04.2026 |
| 2 | Finalize RAM document | Ömer Faruk Çelik | 06.04.2026 |
| 3 | Update communication plan, sidebar, and homepage | Sezin Doğan | 06.04.2026 |
| 4 | Prepare and complete API documentation | Aysu Keskin | 06.04.2026 |
| 5 | Clarify Moodle submission format with an email to assistants | Kemal Mahmutoğulları | 06.04.2026 |
| 6 | Conduct general milestone review and finalize deliverables | Ömer Faruk Çelik | 10.06.2026 |
| 7 | Writing testing part of milestone review for individual components | All Teams | 10.04.2026 |

---