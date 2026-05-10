# Weekly Meeting 13

---

## Details

📅 **Date:** 10 / 05 / 2026  
📍 **Location:** Zoom 
🕒 **Duration:** 13:00 – 13:45  
📝 **Note Taker:** Osman Yusuf Tosun  

---

## 👥 Attendees

- [x] OĞUZ SEMİH ARIK
- [x] ÖMER FARUK ÇELİK
- [x] SEZİN DOĞAN
- [x] MERT EREN KAPLAN
- [x] AYSU KESKİN
- [ ] KEMAL MAHMUTOĞULLARI
- [x] OSMAN YUSUF TOSUN
- [x] AHMET ÇAĞDAŞ GİRİTLİ

---

## Agenda

1. Review mobile timeline filter behavior and remove timeline-only time-window controls
2. Move image filtering and timeline year controls into the shared mobile filter flow
3. Improve mobile timeline year labels, including decade-style display and BC year range support
4. Align mobile filter behavior with the web filter page
5. Improve mobile story preview UI with date and location icons
6. Fix web distance filter preview after navigating to timeline and back
7. Improve mobile badge icons and refresh the mobile profile UI
8. Route mobile location search through the backend geocoding API

---

## Discussion Items

- The team discussed that the mobile timeline currently has a separate `Choose a time window` section. This time-window UI should be removed from the timeline screen and moved into Filters.
- The `With image` filter should also be part of Filters. The backend timeline endpoint already supports `has_image=true`, so the mobile UI should expose and pass this value.
- In mobile timeline view, duplicate year information should be reduced. The year chip inside the card should not be visible when the timeline rail already communicates the time.
- The left-side timeline year label should be improved. In the noted case, a value displayed as `205` should appear as `200s` when the expected representation is a decade or period label.
- Year range filtering should be adjustable for BC dates. Current input behavior is mostly positive-year oriented, so mobile, web, and backend query handling should be reviewed together.
- The mobile filter page/modal should be made consistent with the web filter page, including year range, location, tags, proximity/distance, and image filters.
- Mobile story preview UI should be improved with date and location icons so users can scan metadata more easily.
- On web, after clicking `View Timeline` and then going back, the selected distance filter should still be previewed in the active filters area.
- Badge icons in mobile profile should be improved to match the frontend badge style more closely. The frontend uses criteria-based icons such as award, book, star, and trophy.
- The mobile profile UI should be updated for a cleaner and more readable layout.
- Mobile location search should use the backend geocoding API instead of making direct requests to Nominatim. The backend already provides cached geocoding endpoints.

---

## Action Items

| # | Details | Assignee(s) | Deadline |
|----|---------|-------------|----------|
| 1 | Remove the standalone mobile timeline `Choose a time window` section and move timeline time filters into the shared Filters UI | TBD | TBD |
| 2 | Add a `With image` filter to the mobile filter flow and pass `has_image=true` to the timeline endpoint when selected | TBD | TBD |
| 3 | Hide duplicate year information inside mobile timeline cards and improve the left timeline label so decade-style values such as `205` display as `200s` where appropriate | TBD | TBD |
| 4 | Update year range filtering to support BC dates across mobile, web, and backend query handling | TBD | TBD |
| 5 | Make the mobile filter page/modal consistent with the web filter page, including year range, location, tags, proximity/distance, and image filters | TBD | TBD |
| 6 | Improve mobile story previews with date and location icons | TBD | TBD |
| 7 | Fix web behavior so the distance/proximity filter remains previewed after navigating to timeline and returning back | TBD | TBD |
| 8 | Improve mobile badge icons to match the frontend criteria-based badge style | TBD | TBD |
| 9 | Refresh the mobile profile UI for better readability and layout consistency | TBD | TBD |
| 10 | Replace direct mobile Nominatim calls with backend `/geocode/` and `/geocode/suggestions/` API calls | TBD | TBD |
| 11 | Add or update regression tests for timeline filters, BC year ranges, distance filter preview, badge icons, profile UI, and backend-based mobile location search | Everyone | After implementation |

---
