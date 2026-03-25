---

## Details

📅 **Date:** 25 / 03 / 2026  
📍 **Location:** Google Meet  
🕒 **Duration:** 20:20 – 20:40  
📝 **Note Taker:** Aysu Keskin

---

## 👥 Attendees

- [x] AYSU KESKİN
- [x] KEMAL MAHMUTOĞULLARI
- [ ] AHMET ÇAĞDAŞ GİRİTLİ

---

## Agenda

1. Allocation of tasks for the completion of Week 2 Backend requirements in the Core Implementation Complete Milestone
2. Discussion of which services/tools can be used during deployment

---

## Discussion Items

- Backend task distribution for the current milestone was finalized.
- The work was split as follows:
  - **Aysu**
    - Feed endpoint — `GET /stories/feed` with pagination and sort-by-recent, filter by time and location
    - Search endpoint — `GET /stories/search?q=` (searches title + location name)
    - Comment endpoints — `POST /stories/:id/comments`, `DELETE /comments/:id`
  - **Kemal**
    - Like endpoints — `POST /stories/:id/like`, `DELETE /stories/:id/like`
    - Image upload — `POST /media/upload`; validate type (`jpg/jpeg/png`) and size (≤2MB); store file and return URL
    - Profile endpoint — `GET /users/:id` (username, contribution count, submitted stories)


- The team also discussed possible services and platforms that could be used during deployment and agreed that deployment-related considerations should be taken into account while shaping the backend structure and CI setup.


---

## Action Items

| # | Details | Assignee(s) | Deadline |
|---|---|---|---|
| 1 | Everyone creates their own issues for their assigned tasks and sets the deadline as 01.04.2026 | Everyone | 26.03.2026 |

---