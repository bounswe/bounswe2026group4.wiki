# Prepare feature test case - Filtering in Feed

Related issue: [#481](https://github.com/bounswe/bounswe2026group4/issues/481) · Parent task: [#456](https://github.com/bounswe/bounswe2026group4/issues/456)

Requirements covered: 1.1.1.2, 1.1.1.6, 1.3.2.4, 1.3.5.2, 1.3.5.3, 1.3.5.7

---

## Test Case Name

Filtering in Feed

---

## Description

Verifies that the story feed (`GET /stories/feed/`) correctly applies filters and sort options.  
Covers: tag filter, location filter, year range filter, sort order, geographic radius filter, combined filters, and validation error cases.  
Both authenticated and unauthenticated access is tested (requirement 1.1.1.6 permits filtering for all users).

---

## Prerequisites

1. The backend server is running and accessible (local or staging).
2. A REST client is available (e.g. Postman, curl, HTTPie, or the browser address bar for GET requests).
3. The database contains the following **published** stories (can be created via the admin panel or fixtures):

| Story | Tags | `location_name` | `location_lat` / `location_lng` | Time type | Year range |
|---|---|---|---|---|---|
| S1 | `ottoman-era` | İstanbul, Fatih | 41.0082 / 28.9784 | `year_range` | 1800–1900 |
| S2 | `ottoman-era` | İstanbul, Beyoğlu | 41.0370 / 28.9850 | `year_range` | 1850–1920 |
| S3 | `byzantine` | İstanbul, Sultanahmet | 41.0054 / 28.9768 | `year_range` | 500–1200 |
| S4 | `ottoman-era` | Ankara, Ulus | 39.9334 / 32.8597 | `year_range` | 1700–1800 |
| S5 | *(none)* | Bursa, Osmangazi | 40.1826 / 29.0665 | `year_range` | 1300–1400 |

4. S1 has the highest `like_count` (≥ 10), S2 second highest (≥ 5); all others have 0 likes.
5. No authentication token is required for read-only filter scenarios; for authenticated scenarios, a valid registered-user token is available.
6. The base URL used below is `http://localhost:8000` — replace with the actual host as needed.

---

## Scenario Table

| # | Instruction | Expectation | Result | Note |
|---|---|---|---|---|
| 1 | Send `GET /stories/feed/` with no query parameters. | Response is HTTP 200. The `results` array contains all 5 published stories (S1–S5). The default order is by `submitted_at` descending (most recently submitted first). No `tag`, `location`, or time fields are filtered out. | | |
| 2 | Send `GET /stories/feed/?tag=ottoman-era`. | Response is HTTP 200. `results` contains exactly the stories tagged `ottoman-era` (S1, S2, S4). No story without that tag (S3, S5) appears. The match is case-insensitive (`Ottoman-Era` should produce the same result). | | |
| 3 | Send `GET /stories/feed/?tag=nonexistent-tag`. | Response is HTTP 200. `results` is an empty list (`[]`). No error is returned. | | |
| 4 | Send `GET /stories/feed/?location=istanbul`. | Response is HTTP 200. `results` contains only stories whose `location_name` contains "istanbul" (case-insensitive): S1, S2, S3. S4 (Ankara) and S5 (Bursa) are absent. | | |
| 5 | Send `GET /stories/feed/?year_from=1800&year_to=1900`. | Response is HTTP 200. `results` contains stories whose historical time interval overlaps [1800, 1900]: S1 (1800–1900) and S2 (1850–1920) qualify; S4 (1700–1800) qualifies by overlap at 1800; S3 (500–1200) and S5 (1300–1400) do not overlap and are absent. | | |
| 6 | Send `GET /stories/feed/?sort_by=popular`. | Response is HTTP 200. `results` are ordered by `like_count` descending: S1 appears first, S2 second; the remaining stories (all with 0 likes) follow in any order. | | |
| 7 | Send `GET /stories/feed/?sort_by=recent` (explicit default). | Response is HTTP 200. `results` are ordered by `submitted_at` descending — identical behaviour to scenario 1. | | |
| 8 | Send `GET /stories/feed/?latitude=41.0082&longitude=28.9784&radius_km=5`. | Response is HTTP 200. `results` contains only stories within 5 km of (41.0082, 28.9784): S1, S2, S3 qualify (all in central İstanbul). S4 (Ankara) and S5 (Bursa) are absent. | | |
| 9 | Send `GET /stories/feed/?tag=ottoman-era&location=istanbul`. | Response is HTTP 200. `results` is the intersection: stories that are both tagged `ottoman-era` **and** have "istanbul" in `location_name`. Only S1 and S2 qualify. S4 (ottoman-era but not İstanbul) is absent. | | |
| 10 | Send `GET /stories/feed/?tag=ottoman-era&latitude=41.0082&longitude=28.9784&radius_km=5`. | Response is HTTP 200. `results` is the intersection: `ottoman-era` stories within 5 km of the given point. Only S1 and S2 qualify (S4 is in Ankara, outside radius). | | |
| 11 | Send `GET /stories/feed/?year_from=1900&year_to=1800` (inverted range). | Response is HTTP 400. The response body contains a validation error on the `year_to` field, e.g. `{"year_to": ["year_to must be greater than or equal to year_from."]}`. No stories are returned. | | |
| 12 | Send `GET /stories/feed/?latitude=41.0082` (missing `longitude` and `radius_km`). | Response is HTTP 400. The response body contains validation errors indicating that `longitude` and `radius_km` are required when performing radius filtering (e.g. `{"longitude": ["Required when performing radius filtering."], "radius_km": ["Required when performing radius filtering."]}`). | | |
| 13 | Send `GET /stories/feed/?radius_km=600` (radius exceeds maximum of 500 km). | Response is HTTP 400. The response body contains a validation error on `radius_km` indicating the value is out of the allowed range. | | |
| 14 | Repeat scenario 2 (`?tag=ottoman-era`) **without** an `Authorization` header (unauthenticated request). | Response is HTTP 200 with the correct filtered results. Filtering does not require authentication (requirement 1.1.1.6). | | |
