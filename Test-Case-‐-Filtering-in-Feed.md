# Test Case : Filtering in Feed

Related issue: [#481](https://github.com/bounswe/bounswe2026group4/issues/481) · Parent task: [#456](https://github.com/bounswe/bounswe2026group4/issues/456)

Requirements covered: 1.1.1.2, 1.1.1.6, 1.3.2.4, 1.3.5.2, 1.3.5.3, 1.3.5.7

---

## Test Case Name

Filtering in Feed

---

## Description

Verifies that a user can filter and sort stories displayed in the feed by tag, location name, time period, sort order, and geographic radius. Also verifies that invalid filter combinations produce clear error feedback. Both guest (unauthenticated) and logged-in flows are covered.

---

## Prerequisites

1. The application is running and accessible in a browser.
2. The database contains the following **published** stories:

| Label | Title (example) | Tags | Location name | Approx. coordinates | Time period |
|---|---|---|---|---|---|
| S1 | "The Grand Bazaar" | ottoman-era | İstanbul, Fatih | 41.0082 N, 28.9784 E | 1800–1900 |
| S2 | "Pera in the 19th Century" | ottoman-era | İstanbul, Beyoğlu | 41.0370 N, 28.9850 E | 1850–1920 |
| S3 | "Hagia Sophia's Byzantine Era" | byzantine | İstanbul, Sultanahmet | 41.0054 N, 28.9768 E | 500–1200 |
| S4 | "Ankara Citadel Origins" | ottoman-era | Ankara, Ulus | 39.9334 N, 32.8597 E | 1700–1800 |
| S5 | "Bursa's First Capital Days" | *(none)* | Bursa, Osmangazi | 40.1826 N, 29.0665 E | 1300–1400 |

3. S1 has the most likes (≥ 10), S2 second (≥ 5); all others have 0 likes — so sort order by popularity is distinguishable.
4. For the radius filter scenario, the tester's device location (or mocked location) is set to **41.0082 N, 28.9784 E** (central İstanbul).
5. One registered user account exists with known credentials (e.g. `testuser` / `Test1234!`). Guest scenarios do **not** require login.

---

## Scenario Group A — Default Feed

| # | Instruction | Expectation | Result | Note |
|---|---|---|---|---|
| A1 | Open the application in the browser without logging in. Navigate to the Feed page. | The feed loads and displays story cards for all 5 published stories (S1–S5). Cards show title, location, time period, and a short preview. No login is required to see the feed. |Pass | |
| A2 | Scroll down through the feed without applying any filter. | Stories appear in order from most recently submitted to oldest. The page scrolls continuously or shows a "Load more" / pagination control when more than one page of results exists. |Pass |Pagination control is implemented. |

---

## Scenario Group B — Filter by Tag

| # | Instruction | Expectation | Result | Note |
|---|---|---|---|---|
| B1 | On the Feed page, locate the tag filter input (labelled "Tag" or similar). Type `ottoman-era` and confirm (press Enter or click Apply). | Only story cards tagged with **ottoman-era** are shown: S1, S2, and S4. S3 (byzantine) and S5 (no tag) disappear from the feed. |Pass | |
| B2 | Clear the tag field and type `OTTOMAN-ERA` (all caps), then confirm. | The same three cards (S1, S2, S4) are shown. Tag matching is case-insensitive. |Pass |Tag filtering is implemented as a dropdown menu. When OTTOMAN-ERA is typed. only matching result is the ottoman-era tag which user clicks.  |
| B3 | Type a tag that does not exist, e.g. `unknown-tag`, and confirm. | The feed shows an empty state message (e.g. "No stories found"). No error dialog or crash occurs. | Pass | User cannot filter by a non existent tag. Only selection from valid tags allowed. |
| B4 | Click the clear / reset button next to the tag filter. | All 5 story cards reappear. The filter is removed cleanly. | Pass | |

---

## Scenario Group C — Filter by Location Name

| # | Instruction | Expectation | Result | Note |
|---|---|---|---|---|
| C1 | In the location filter input, type `istanbul` and confirm. | Only cards whose location contains "İstanbul" appear: S1, S2, S3. S4 (Ankara) and S5 (Bursa) are hidden. |Pass | |
| C2 | Change the location filter text to `ankara` and confirm. | Only S4 (Ankara, Ulus) is shown. |Pass| |
| C3 | Clear the location filter. | All 5 cards return. |Pass | |

---

## Scenario Group D — Filter by Time Period

| # | Instruction | Expectation | Result | Note |
|---|---|---|---|---|
| D1 | Find the year range inputs (labelled "From year" and "To year" or similar). Enter `1800` in From and `1900` in To, then confirm. | Cards for S1 (1800–1900), S2 (1850–1920), and S4 (1700–1800) are shown — their time intervals overlap the 1800–1900 range. S3 (500–1200) and S5 (1300–1400) are hidden. |Pass | |
| D2 | Enter `500` in From and `1200` in To, then confirm. | Only S3 (500–1200) is shown. |Pass | |
| D3 | Enter `1900` in From and `1800` in To (inverted range), then confirm. | An inline validation message appears near the year inputs (e.g. "End year must be greater than or equal to start year"). No stories are fetched and the feed does not update. |Pass | |

---

## Scenario Group E — Sort Order

| # | Instruction | Expectation | Result | Note |
|---|---|---|---|---|
| E1 | Open the sort dropdown (labelled "Sort by" or similar) and select **Most Popular**. | Story cards reorder: S1 (most likes) appears first, S2 second, remaining stories follow. |Pass | |
| E2 | Switch the sort dropdown back to **Most Recent**. | Cards return to submission-date order (same as the default in Scenario A2). |Pass | |

---

## Scenario Group F — Geographic Radius Filter

| # | Instruction | Expectation | Result | Note |
|---|---|---|---|---|
| F1 | Find the "Near me" or radius filter option. When prompted, allow the browser to use your location (or confirm the mocked location 41.0082 N, 28.9784 E is active). Set the radius to **5 km** and confirm. | Only S1, S2, and S3 — all in central İstanbul within 5 km of the reference point — are shown. S4 (Ankara) and S5 (Bursa) disappear. |Pass | Options don't include 5 km. 500 m, 1 km, 10 km and 100 km. |
| F2 | Reduce the radius to **1 km** and confirm. | Only stories whose map pin is within 1 km of the reference point remain. S2 (Beyoğlu, ~3.5 km away) may drop off depending on exact coordinates. |Pass | |
| F3 | Click the button to remove the radius filter. | All 5 cards reappear and no radius restriction is active. |Pass | |

---

## Scenario Group G — Combined Filters

| # | Instruction | Expectation | Result | Note |
|---|---|---|---|---|
| G1 | Set tag filter to `ottoman-era` **and** location filter to `istanbul`, then confirm both. | Only S1 and S2 appear — they are the stories that are both tagged ottoman-era **and** located in İstanbul. S4 (ottoman-era but Ankara) is absent. | Pass | |
| G2 | Keep the `ottoman-era` tag filter active. Also enable the **5 km** radius filter (location: 41.0082 N, 28.9784 E). Confirm. | Only S1 and S2 qualify (ottoman-era and within 5 km of central İstanbul). S4 is excluded by the radius. |Pass| |
| G3 | Click "Reset all filters" (or clear each filter individually). | All 5 cards return and all filter inputs are empty. | Pass| |

---

## Scenario Group H — Guest Access

| # | Instruction | Expectation | Result | Note |
|---|---|---|---|---|
| H1 | Ensure you are **not logged in** (open an incognito window if needed). Navigate to the Feed page and apply the tag filter `ottoman-era`. | The filter works as normal. S1, S2, S4 are shown. No login prompt or "Unauthorised" error appears — filtering is available to guest users. |Pass | |
