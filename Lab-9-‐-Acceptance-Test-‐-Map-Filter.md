# Acceptance Test: Map Filter (Year Range & Location)

**Author:** Ömer Faruk Çelik
**Lab:** Lab 9 — Acceptance Testing
**Related Issues:** #456 (parent), #480 (this test)
**Feature under test:** Map page filter panel (`SearchFilter` + `FilterPanel`)

## Description

The Map page lets users browse stories pinned on a map of historical events.
Users can narrow the visible stories by:

- **Year range** — `From` and `To` (inclusive)
- **Location** — free-text neighbourhood / district / city
- **Free-text search** — keyword across story title/content

This acceptance test verifies that applying, combining, and clearing these
filters produces the correct set of map markers and the correct active-filter
indicators, from the perspective of an end user using the deployed web app.

## Prerequisites

- The web application is reachable at the deployment URL.
- The database is seeded with at least the following stories:
  - **S1** — year `1955`, location `Beyoğlu, Istanbul`
  - **S2** — year `1985`, location `Kadıköy, Istanbul`
  - **S3** — year `2005`, location `Ankara`
  - **S4** — year `1985`, location `Beyoğlu, Istanbul`
- The user is on the `/map` route (no authentication required to browse).
- Browser is a recent Chromium / Firefox build at desktop viewport (≥ 1280 × 720).
- The `Filters` button is visible on the Map page top-right overlay.

---

## Scenario 1 — Filter by year range only

| # | Instruction | Expectation | Result | Note |
|---|-------------|-------------|--------|------|
| 1 | Navigate to the `/map` route. | Map view loads with markers for S1, S2, S3, S4 visible. The `Filters` button is rendered with no active count badge. | Pass |  |
| 2 | Click the `Filters` button. | The filter panel opens below the button and shows `Year range` (From / To), `Location`, and `Reset filters` / `Apply` controls. | Pass | There is also 'Distance' and 'Tags' filtering options. |
| 3 | Type `1980` into the `From year` input. | The value `1980` appears in the `From year` input. No validation error is shown. | Pass |  |
| 4 | Type `1999` into the `To year` input. | The value `1999` appears in the `To year` input. No validation error is shown. | Pass |  |
| 5 | Click `Apply`. | The filter panel closes. Only markers for S2 (1985) and S4 (1985) remain visible. Markers for S1 (1955) and S3 (2005) are removed. | Pass |  |
| 6 | Inspect the `Filters` button. | The button shows an active count badge of `1`. | Pass  | The number is 2 as From Year and To Year are considered 2 filters. Acceptable. |
| 7 | Inspect the browser URL. | The URL query string contains `yearFrom=1980` and `yearTo=1999`. | Pass  |  |

---

## Scenario 2 — Combine year range with location

| # | Instruction | Expectation | Result | Note |
|---|-------------|-------------|--------|------|
| 1 | Navigate to the `/map` route with no filters applied. | Map view loads with markers for S1, S2, S3, S4 visible. | Pass |  |
| 2 | Click the `Filters` button. | Filter panel opens. | Pass |  |
| 3 | Enter `1980` in `From year` and `1999` in `To year`. | Both values appear in their inputs. | Pass |  |
| 4 | Enter `Beyoğlu` in the `Location` input. | The text `Beyoğlu` appears in the location input. | Pass |  |
| 5 | Click `Apply`. | The filter panel closes. Only the marker for S4 (1985, Beyoğlu) remains visible. S1, S2, S3 markers are removed. | Pass |  |
| 6 | Inspect the `Filters` button. | The button shows an active count badge of `2`. | Pass  | The number is 3 as From Year and To Year are considered 2 filters. Acceptable. |
| 7 | Inspect the browser URL. | The URL query string contains `yearFrom=1980`, `yearTo=1999`, and `location=Beyo%C4%9Flu` (URL-encoded). | Pass  | |

---

## Scenario 3 — Reject an invalid year range

| # | Instruction | Expectation | Result | Note |
|---|-------------|-------------|--------|------|
| 1 | Navigate to the `/map` route with no filters applied. | Map view loads with markers for S1, S2, S3, S4 visible. | Pass |  |
| 2 | Click the `Filters` button. | Filter panel opens. | Pass  |  |
| 3 | Enter `2000` in `From year` and `1990` in `To year`. | Both values appear in their inputs. | Pass  |  |
| 4 | Click `Apply`. | The filter panel **remains open**. An inline error message `"'From' year must not exceed 'To' year."` is displayed under the year inputs. | Pass  |  |
| 5 | Inspect the map. | All four markers (S1, S2, S3, S4) are still visible — the map state is unchanged. | Pass |  |
| 6 | Inspect the browser URL. | The URL query string does **not** contain `yearFrom` or `yearTo`. | Pass |  |

---

## Scenario 4 — Reset filters restores the full result set

| # | Instruction | Expectation | Result | Note |
|---|-------------|-------------|--------|------|
| 1 | Apply a year range filter of `1980` to `1999` (as in Scenario 1). | Map shows only S2 and S4. The `Filters` button shows badge `1`. | Pass |  |
| 2 | Click the `Filters` button to reopen the panel. | Filter panel opens, showing the previously applied values `1980` and `1999`. | Pass  |  |
| 3 | Click `Reset filters`. | The filter panel closes. Inputs are cleared. |  Pass|  |
| 4 | Inspect the map. | Markers for S1, S2, S3, S4 are all visible again. | Pass  |  |
| 5 | Inspect the `Filters` button. | The button shows **no** active count badge. | Pass |  |
| 6 | Inspect the browser URL. | The URL query string no longer contains `yearFrom`, `yearTo`, or `location`. | Pass |  |

---

## Scenario 5 — Filter that matches no stories

| # | Instruction | Expectation | Result | Note |
|---|-------------|-------------|--------|------|
| 1 | Navigate to the `/map` route with no filters applied. | Map view loads with markers for S1, S2, S3, S4 visible. | Pass |  |
| 2 | Click the `Filters` button. | Filter panel opens. | Pass |  |
| 3 | Enter `1700` in `From year` and `1750` in `To year`. | Both values appear in their inputs. | Pass |  |
| 4 | Click `Apply`. | The filter panel closes. No story markers are visible on the map. An empty-state message indicates that no stories match the current filters. | Pass  |  |
| 5 | Inspect the `Filters` button. | The button shows an active count badge of `1`. | Pass | The number is 2 as From Year and To Year are considered 2 filters. Acceptable. |
| 6 | Locate the active filter chips area and click the `Clear` / chip dismiss control. | All filters are cleared and markers for S1, S2, S3, S4 are visible again. | Pass |  |

---

## Acceptance Criteria (stakeholder view)

- A visitor can isolate stories by era within ≤ 3 clicks.
- Filters are reflected in the URL so a filtered view can be shared by link.
- Invalid input is rejected at the panel without polluting the map state.
- Active filters are visibly indicated and one-click clearable.

## Out of Scope

- Authentication, story creation, follow/unfollow flows.
- Mobile viewport behaviour (covered in a separate mobile acceptance test).
- Performance / load characteristics under > 1 000 markers.
