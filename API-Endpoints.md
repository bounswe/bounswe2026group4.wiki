# API Documentation
https://storymap.page/api/docs/

# API Sample Usage Scenarios

Four end-to-end scenarios demonstrating non-trivial workflows of the **Local History Story Map** API. Three of the four (Timeline, Geocode + Map, Report + Moderation) exercise functionality introduced after the previous milestone.

**Why localhost?** Every cURL below was executed against a **local development server** (`http://localhost:8000`) so the recorded responses are the genuine output of those exact requests, without touching production data. To run the same scenarios elsewhere:
- **Against production:** replace `http://localhost:8000` with `https://storymap.page/api` in every cURL. The endpoints are identical; only IDs (story, report, tag, user) and timestamps will differ. Note that scenarios 3 and 4 write data — only run them against test/staging databases, never on production records you care about.
- **Against a local server on a different port:** replace `8000` with your port.
- **Media files:** image URLs in the responses (`photo_url`, `image.url`) are served from `/media/` directly, not under `/api/`. On production they are at `https://storymap.page/media/...`.

**Live Swagger UI:** `https://storymap.page/api/docs/` 

**Auth:** JWT access tokens are passed as `Authorization: Bearer <ACCESS_TOKEN>`. Obtain one via `POST /auth/login/`.

All four scenarios assume the database has been seeded with `python manage.py seed_data` (30+ historical stories across Istanbul, Ankara, İzmir, Bursa, Trabzon, Konya, Edirne, Mardin, Çanakkale; tags `osmanlı`, `bizans`, `cumhuriyet`, `selçuklu`, `mimari`, `war`, `religion`, `culture`, `history`, etc.). Seed users: `admin@historystorymap.com / Admin1234!` and `ahmet.yilmaz@example.com / Test1234!`.

---

## Scenario 1 — Filter the Story Timeline by Tag, Year Range, and Region

**Endpoint:** `GET /stories/timeline/`

**Scenario Description:** A researcher narrows the chronological feed to Ottoman-era (`osmanlı`-tagged) stories located inside the greater-Istanbul bounding box and dated between 1400 and 1700, ordered along a temporal axis.

**The Request:**
```bash
curl -X GET "http://localhost:8000/stories/timeline/?tags=osmanl%C4%B1&year_from=1400&year_to=1700&lat_min=40.9&lat_max=41.2&lng_min=28.8&lng_max=29.2&page=1&page_size=5"
```

**The Response (`200 OK`):**
```json
{
  "count": 7,
  "next": "http://localhost:8000/stories/timeline/?lat_max=41.2&lat_min=40.9&lng_max=29.2&lng_min=28.8&page=2&page_size=5&tags=osmanl%C4%B1&year_from=1400&year_to=1700",
  "previous": null,
  "results": [
    {
      "id": 95,
      "title": "Hagia Sophia: From Cathedral to Mosque",
      "time_type": "year_range",
      "year": null,
      "year_start": 537,
      "year_end": 1934,
      "date_value": null,
      "time_value": null,
      "temporal_coverage": "537/1934",
      "location_lat": "41.008600",
      "location_lng": "28.980200",
      "location_name": "Hagia Sophia",
      "photo_url": "http://localhost:8000/media/stories/2026/05/seed_95.jpg"
    },
    {
      "id": 105,
      "title": "Rumeli Fortress: Preparing the Conquest",
      "time_type": "exact_year",
      "year": 1452,
      "year_start": null,
      "year_end": null,
      "date_value": null,
      "time_value": null,
      "temporal_coverage": "1452",
      "location_lat": "41.084900",
      "location_lng": "29.054000",
      "location_name": "Rumeli Hisarı",
      "photo_url": "http://localhost:8000/media/stories/2026/05/seed_105.jpg"
    },
    {
      "id": 97,
      "title": "The Grand Bazaar: Heart of Ottoman Commerce",
      "time_type": "decade",
      "year": 1460,
      "year_start": null,
      "year_end": null,
      "date_value": null,
      "time_value": null,
      "temporal_coverage": "146X",
      "location_lat": "41.010700",
      "location_lng": "28.968000",
      "location_name": "Kapalıçarşı (Grand Bazaar)",
      "photo_url": null
    },
    {
      "id": 94,
      "title": "Topkapı Sarayı: Osmanlı İmparatorluğu'nun Kalbi",
      "time_type": "exact_year",
      "year": 1478,
      "year_start": null,
      "year_end": null,
      "date_value": null,
      "time_value": null,
      "temporal_coverage": "1478",
      "location_lat": "41.011500",
      "location_lng": "28.983600",
      "location_name": "Topkapı Sarayı",
      "photo_url": "http://localhost:8000/media/stories/2026/05/seed_94.jpg"
    },
    {
      "id": 99,
      "title": "The Blue Mosque: Sultan Ahmed's Legacy",
      "time_type": "exact_year",
      "year": 1616,
      "year_start": null,
      "year_end": null,
      "date_value": null,
      "time_value": null,
      "temporal_coverage": "1616",
      "location_lat": "41.005500",
      "location_lng": "28.976400",
      "location_name": "Sultan Ahmed Camii (Blue Mosque)",
      "photo_url": "http://localhost:8000/media/stories/2026/05/seed_99.jpg"
    }
  ]
}
```

`count: 7` reflects the total number of stories matching the filter, but only the first 5 are returned in this page because `page_size=5`. The `next` URL points to page 2, which holds the remaining 2 stories.

EDTF formatting: `"537/1934"` = closed interval, `"146X"` = the decade 1460–1469 (Library of Congress EDTF spec).

---

## Scenario 2 — Geocode a Place, Then Discover Stories on the Map

**Endpoint:** `GET /geocode/suggestions/?q=...` → `GET /stories/map/?lat_min=...&lat_max=...&lng_min=...&lng_max=...`

**Scenario Description:** A visitor types a partial place name into the search bar, picks an autocomplete suggestion, then uses the returned bounding box to fetch every story inside that area as a GeoJSON FeatureCollection ready for a Leaflet/Mapbox layer.

**Step 2a — Autocomplete the place name**

**Request:**
```bash
curl -X GET "http://localhost:8000/geocode/suggestions/?q=galata+tower"
```

**Response (`200 OK`):**
```json
[
  {
    "id": "60661886",
    "title": "Galata Tower",
    "subtitle": "Büyük Hendek Caddesi, Kuledibi, Bereketzade Mahallesi, Beyoğlu, Istanbul, Marmara Region, 34420, Turkey",
    "bbox": {
      "lat_min": 41.0255568,
      "lat_max": 41.0257121,
      "lng_min": 28.9741101,
      "lng_max": 28.9743159
    }
  }
]
```

**Step 2b — Fetch stories inside the chosen bbox (GeoJSON RFC 7946)**

**Request:**
```bash
curl -X GET "http://localhost:8000/stories/map/?lat_min=41.0255568&lat_max=41.0257121&lng_min=28.9741101&lng_max=28.9743159"
```

**Response (`200 OK`):**
```json
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "id": 96,
      "geometry": {
        "type": "Point",
        "coordinates": [28.9743, 41.0257]
      },
      "properties": {
        "title": "Galata Kulesi ve Hezarfen Ahmed Çelebi'nin Efsanevi Uçuşu",
        "location_name": "Galata Kulesi",
        "time_type": "approximate_year",
        "year": 1630,
        "year_start": null,
        "year_end": null,
        "date_value": null,
        "time_value": null
      }
    }
  ]
}
```

Coordinates follow GeoJSON RFC 7946: `[longitude, latitude]` (not lat/lng).

---

## Scenario 3 — Report Inappropriate Content and Resolve It as Admin

**Endpoint:** `POST /reports/` → `PATCH /moderation/reports/{id}/resolve/`

**Scenario Description:** A registered user flags a published story for harassment; an admin reviews the report and marks it resolved with an outcome note, triggering the report-resolved notification signal that pings the reporter.

**Step 3a — User submits a report**

Login first as a regular user to obtain an access token:
```bash
curl -X POST "http://localhost:8000/auth/login/" \
  -H "Content-Type: application/json" \
  -d '{"email": "ahmet.yilmaz@example.com", "password": "Test1234!"}'
# → returns { "access": "<USER_ACCESS_TOKEN>", "refresh": "...", "user": {...} }
```

**Request:**
```bash
curl -X POST "http://localhost:8000/reports/" \
  -H "Authorization: Bearer <USER_ACCESS_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{
    "target_type": "story",
    "target_id": 96,
    "reason": "harassment",
    "description": "Narrative contains derogatory language toward a religious community."
  }'
```

**Response (`201 Created`):**
```json
{
  "id": 1,
  "target_type": "story",
  "target_id": 96,
  "reason": "harassment",
  "status": "pending",
  "created_at": "2026-05-11T19:21:51.410690Z"
}
```

**Step 3b — Admin resolves the report**

Login as admin:
```bash
curl -X POST "http://localhost:8000/auth/login/" \
  -H "Content-Type: application/json" \
  -d '{"email": "admin@historystorymap.com", "password": "Admin1234!"}'
# → returns { "access": "<ADMIN_ACCESS_TOKEN>", "refresh": "...", "user": {...} }
```

**Request:**
```bash
curl -X PATCH "http://localhost:8000/moderation/reports/1/resolve/" \
  -H "Authorization: Bearer <ADMIN_ACCESS_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{
    "resolution_note": "Reviewed; the flagged passage describes a historical event neutrally. No action taken."
  }'
```

**Response (`200 OK`):**
```json
{
  "id": 1,
  "reporter": {
    "id": 32,
    "email": "ahmet.yilmaz@example.com",
    "username": "ahmet_yilmaz"
  },
  "target_type": "story",
  "target_id": 96,
  "reason": "harassment",
  "description": "Narrative contains derogatory language toward a religious community.",
  "status": "resolved",
  "created_at": "2026-05-11T19:21:51.410690Z",
  "resolved_at": "2026-05-11T19:22:11.332744Z",
  "resolution_outcome": "Reviewed; the flagged passage describes a historical event neutrally. No action taken.",
  "resolved_by": {
    "id": 1,
    "email": "admin@historystorymap.com",
    "username": "admin"
  }
}
```

---

## Scenario 4 — Create a Story with Tags, Then Attach an Image

**Endpoint:** `POST /stories/` → `POST /stories/{id}/images/`

**Scenario Description:** A contributor publishes a new exact-date story tied to Atatürk's arrival in Samsun (one of the founding moments of the Turkish Republic), attaches two existing predefined tags, then uploads a photograph via multipart upload — a two-step content-creation workflow.

**Prerequisite — discover tag IDs**

`tag_ids` must be the integer PKs of existing tags (a story accepts at most 3). List them first:
```bash
curl -X GET "http://localhost:8000/tags/?q=cumhuriyet"
# → [{ "id": 12, "name": "cumhuriyet", "is_predefined": true, "story_count": 8 }]
curl -X GET "http://localhost:8000/tags/?q=history"
# → [{ "id": 10, "name": "history",    "is_predefined": true, "story_count": 21 }]
```

**Step 4a — Create the story**

Because the narrative contains Turkish characters and apostrophes, the cleanest approach is to keep the JSON in a file and send it with `--data-binary`:

```bash
cat > /tmp/story.json <<'EOF'
{
  "title": "Atatürk'ün Samsun'a Çıkışı",
  "narrative": "19 Mayıs 1919 sabahı Bandırma Vapuru, Mustafa Kemal Paşa ve karargâhını Samsun limanına çıkardı. Bu çıkış, Türk Kurtuluş Savaşı'nın başlangıcı olarak kabul edilir. Mustafa Kemal, Samsun'dan Anadolu içlerine doğru ilerleyerek milli direnişin teşkilatlanmasını başlatmıştır.",
  "location_lat": 41.2867,
  "location_lng": 36.3300,
  "location_name": "Samsun Limanı",
  "region": "Samsun",
  "time_type": "exact_date",
  "date_value": "1919-05-19",
  "status": "published",
  "contributor_visible": true,
  "tag_ids": [12, 10]
}
EOF

curl -X POST "http://localhost:8000/stories/" \
  -H "Authorization: Bearer <ACCESS_TOKEN>" \
  -H "Content-Type: application/json; charset=utf-8" \
  --data-binary @/tmp/story.json
```

**Response (`201 Created`):**
```json
{
  "id": 147,
  "user": 32,
  "contributor_name": "ahmet_yilmaz",
  "title": "Atatürk'ün Samsun'a Çıkışı",
  "narrative": "19 Mayıs 1919 sabahı Bandırma Vapuru, Mustafa Kemal Paşa ve karargâhını Samsun limanına çıkardı. Bu çıkış, Türk Kurtuluş Savaşı'nın başlangıcı olarak kabul edilir. Mustafa Kemal, Samsun'dan Anadolu içlerine doğru ilerleyerek milli direnişin teşkilatlanmasını başlatmıştır.",
  "location_lat": "41.286700",
  "location_lng": "36.330000",
  "location_name": "Samsun Limanı",
  "region": "Samsun",
  "time_type": "exact_date",
  "year": null,
  "year_start": null,
  "year_end": null,
  "date_value": "1919-05-19",
  "time_value": null,
  "status": "published",
  "contributor_visible": true,
  "like_count": 0,
  "save_count": 0,
  "user_has_liked": false,
  "user_has_saved": false,
  "submitted_at": "2026-05-11T19:24:02.146225Z",
  "updated_at": "2026-05-11T19:24:02.146241Z",
  "tags": [
    { "id": 10, "name": "history",    "is_predefined": true, "story_count": 22 },
    { "id": 12, "name": "cumhuriyet", "is_predefined": true, "story_count": 9 }
  ]
}
```

**Step 4b — Upload an image for the new story**

**Request:**
```bash
curl -X POST "http://localhost:8000/stories/147/images/" \
  -H "Authorization: Bearer <ACCESS_TOKEN>" \
  -F "file=@./samsun_1919.jpg;type=image/jpeg"
```

**Response (`201 Created`):**
```json
{
  "message": "Image uploaded successfully.",
  "image": {
    "id": 40,
    "media_type": "image",
    "url": "http://localhost:8000/media/stories/2026/05/samsun_1919_uC2p1Iu.jpg",
    "file_size": 2529,
    "original_filename": "samsun_1919.jpg",
    "uploaded_at": "2026-05-11T19:24:10.959448Z"
  }
}
```

Max upload size: 2 MB. Accepted types: `image/jpeg`, `image/png`. Only the story author or an admin can upload to a given story (`IsOwnerOrAdmin`).
