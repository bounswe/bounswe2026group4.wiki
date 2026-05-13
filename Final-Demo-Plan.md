# Final Demo Plan

## 1. Demo Overview

* **Project Name:** Local History Story Map
* **Team:** Group 4
* **Web Application URL HTTPS:**
  [storymap.page](https://www.storymap.page/)
* **Final Demo Date:** 14.05.2026
* **Planned Duration:** 8 minutes

In this final demo, we will present Local History Story Map through a single end-to-end user journey across mobile and web platforms.

The demo follows one memory connected to the Istanbul Airport area. Aylin Hanım, an elderly user, shares a childhood memory from the area that is now known as Istanbul Airport. Later, Ayça, a young student, discovers this story through the web map and timeline. After reading the story, Ayça likes it, follows Aylin Hanım, continues exploring stories on web through current radius filtering and the `student-life` tag filter, saves a story, and confirms it from her own profile.

The demo focuses on showing the product as a coherent platform rather than a list of isolated features.

The main features demonstrated are:

* mobile story creation,
* location and historical time metadata,
* image and video media,
* tags,
* badge earning,
* web map discovery,
* timeline filtering,
* likes,
* following contributors,
* current radius filtering on web,
* tag filtering on web,
* saved stories.

---

## User Backgrounds

### Aylin Hanım

Aylin Hanım is an elderly user who enjoys sharing memories from her past. She grew up near the area that is now known as Istanbul Airport, when the place still felt like a village with open fields, animals, and family life.

She has already used Local History Story Map before and has published two stories. In this demo, she wants to preserve another childhood memory connected to the Istanbul Airport area. Since this new story will be her third published story, her contribution will also trigger the `Storyteller` badge flow.

Aylin Hanım represents the contribution side of the platform. Through her flow, the demo shows mobile story creation, location selection, historical time metadata, media upload, tags, publishing, and gamification.

### Ayça

Ayça is a young student who is curious about the history of places around her. She uses Local History Story Map to discover stories connected to real locations and to understand how places have changed over time.

In this demo, she explores the Istanbul Airport area from the web platform. She discovers Aylin Hanım’s story through the map and timeline, reads the story, likes it, and follows Aylin Hanım because she finds her memories meaningful. After that, she continues exploring other stories on web by using current radius filtering and the `student-life` tag filter. She saves a story and then confirms that it appears under her Saved Stories.

Ayça represents the discovery and interaction side of the platform. Through her flow, the demo shows web map exploration, timeline filtering, story detail viewing, liking, following, feed filtering, saving, and profile-based saved story access.

---

## Data Population Strategy

The live environment will be prepared with realistic seed data before the demo. Instead of using only a few isolated demo records, the system will include stories from different regions of Turkey and in both Turkish and English. This makes the map, feed, timeline, tag filters, and profile pages look closer to a real community-based memory platform.

| Data Type                                | Prepared State                                                                                                                 | Purpose                                                                                                         |
| ---------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------- |
| Aylin Hanım profile                      | Aylin Hanım’s account will be created with a profile photo and realistic profile information.                                  | Makes the contributor profile look complete and realistic during the demo.                                      |
| Aylin Hanım’s existing stories           | Aylin Hanım will already have exactly 2 published stories before the demo starts.                                              | Ensures that the newly submitted story becomes her 3rd story and triggers the `Storyteller` badge.              |
| Ayça profile                             | Ayça’s account will be created with a profile photo and realistic profile information.                                         | Makes the explorer user realistic when she likes, follows, filters, saves, and views saved stories.             |
| Main Istanbul Airport story assets       | The title, narrative, location, time range, image, video, and tags for Aylin Hanım’s new story will be prepared beforehand.    | Allows the mobile story creation flow to be completed smoothly within the demo time.                            |
| Stories from different regions of Turkey | The system will include multiple Turkish and English stories from various locations across Turkey.                             | Makes map exploration and feed discovery more realistic and prevents the demo from looking empty or artificial. |
| Istanbul Airport area stories            | Several stories from different time periods around Istanbul Airport will already exist.                                        | Supports the timeline and transformation narrative around the airport area.                                     |
| Turkish and English story content        | Seed stories will include both Turkish and English narratives.                                                                 | Demonstrates multilingual content support and a more realistic user base.                                       |
| Tags                                     | Tags such as `childhood`, `village-life`, `transformation`, `student-life`, and location/theme-related tags will be available. | Supports story creation, feed filtering, and tag-based discovery.                                               |
| Student-life story                       | At least one story tagged with `student-life` will be available.                                                               | Allows Ayça to demonstrate tag filtering and saving a story.                                                    |
| Followable contributor state             | Aylin Hanım will not already be followed by Ayça before the demo.                                                              | Allows Ayça to demonstrate the follow action live.                                                              |
| Saveable story state                     | The selected `student-life` story will not already be saved by Ayça before the demo.                                           | Allows Ayça to demonstrate the save action live and then show it under Saved Stories.                           |
| Backup story                             | A pre-published backup copy of Aylin Hanım’s Istanbul Airport story will be available.                                         | Allows the demo to continue if live story creation or media upload fails.                                       |
| Backup screenshots / recordings          | Screenshots or short recordings of critical states will be prepared.                                                           | Provides fallback material if notifications, media upload, map loading, or filters are slow.                    |

---

## 2. Demo Setup

Before the demo starts:

* Aylin Hanım is already logged in on mobile.
* Ayça is already logged in on web.
* Both users have realistic profiles and profile photos.
* Aylin Hanım has exactly 2 published stories.
* Aylin Hanım has not earned the `Storyteller` badge yet.
* Ayça does not already follow Aylin Hanım.
* Ayça has not already saved the selected `student-life` story.
* The Istanbul Airport story image and video are ready on the mobile device.
* The web app is opened on the deployed HTTPS URL.
* The system contains Turkish and English stories from multiple regions of Turkey.
* Istanbul Airport area stories are available in different time periods.
* At least one `student-life` story is available for Ayça to filter and save.
* Backup screenshots or recordings are prepared in case a live action fails.

---

## 3. Main Demo Story

| Field           | Value                                                            |
| --------------- | ---------------------------------------------------------------- |
| Story Title     | `Before the Runways: My Childhood Village`                       |
| Contributor     | Aylin Hanım                                                      |
| Location        | Istanbul Airport area                                            |
| Coordinates     | Around `41.2753, 28.7519`                                        |
| Place Name      | Istanbul Airport area, old village memory                        |
| Time Type       | Year range                                                       |
| Time Value      | `1970-1980`                                                      |
| Tags            | `childhood`, `village`                                           |
| Media           | One image and one short video                                    |
| Expected Result | Published story, points update, `Storyteller` badge notification |

---

## 4. Detailed Demo Flow

| Time      | Speaker     | Platform | Live Action                                                    | Talking Points / Purpose                                                                                                                    |
| --------- | ----------- | -------- | -------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| 0:00-0:20 | Narrator    | -        | Start the presentation                                         | “Today we will demonstrate our final milestone through one end-to-end journey across mobile and web.”                                       |
| 0:20-0:30 | Narrator    | -        | Introduce the Istanbul Airport story context                   | “Our story focuses on a place that changed identity over time: from Aylin Hanım’s childhood village memory to today’s Istanbul Airport.”    |
| 0:30-0:50 | Aylin Hanım | Mobile   | Show Aylin Hanım already logged in                             | “Aylin Hanım is an existing user. She has shared local memories before and now wants to preserve another one.”                              |
| 0:50-1:15 | Aylin Hanım | Mobile   | Open story submission and select Istanbul Airport area         | Demonstrates location-based story creation.                                                                                                 |
| 1:15-1:45 | Aylin Hanım | Mobile   | Fill title, place name, and time range                         | Demonstrates that each story has both place and historical time metadata.                                                                   |
| 1:45-2:10 | Aylin Hanım | Mobile   | Add narrative, image, video, and tags                          | Demonstrates media-rich storytelling and tag-based discoverability.                                                                         |
| 2:10-2:20 | Aylin Hanım | Mobile   | Submit the story                                               | The story is published to the live system.                                                                                                  |
| 2:20-2:40 | Aylin Hanım | Mobile   | Show `Storyteller` badge notification                          | Since this is Aylin Hanım’s 3rd published story, she earns the badge.                                                                       |
| 2:40-3:00 | Aylin Hanım | Mobile   | Open profile from notification or manually show profile state  | Demonstrates gamification and contributor progress.                                                                                         |
| 3:00-3:20 | Ayça        | Web      | Switch to Ayça on web                                          | “Now we switch to the discovery side of the platform.”                                                                                      |
| 3:20-3:50 | Ayça        | Web      | Search or navigate to Istanbul Airport on the map              | Demonstrates map-based discovery through a real place.                                                                                      |
| 3:50-4:10 | Ayça        | Web      | Open story pin / story preview                                 | Shows that a modern location can contain older personal memories.                                                                           |
| 4:10-4:35 | Ayça        | Web      | Open timeline for the location                                 | Demonstrates time-based exploration of a place.                                                                                             |
| 4:35-5:05 | Ayça        | Web      | Apply or adjust time filters                                   | Shows how users can compare stories from different periods.                                                                                 |
| 5:05-5:25 | Ayça        | Web      | Open Aylin Hanım’s story                                       | Demonstrates story detail with text, media, tags, time, and location.                                                                       |
| 5:25-5:40 | Ayça        | Web      | Like the story                                                 | Demonstrates social interaction with a contributed memory.                                                                                  |
| 5:40-6:00 | Ayça        | Web      | Open Aylin Hanım’s profile                                     | Shows that readers can move from a story to the contributor’s profile.                                                                      |
| 6:00-6:15 | Ayça        | Web      | Follow Aylin Hanım                                             | Demonstrates following contributors whose memories the user finds meaningful.                                                               |
| 6:15-6:40 | Ayça        | Web      | Return to feed/explore page and apply current radius filtering | Demonstrates nearby story discovery based on current radius.                                                                                |
| 6:40-7:05 | Ayça        | Web      | Apply tag filtering with `student-life`                        | Demonstrates thematic discovery through tag-based filtering.                                                                                |
| 7:05-7:20 | Ayça        | Web      | Open or preview a `student-life` story and save it             | Demonstrates saving/bookmarking a story for later.                                                                                          |
| 7:20-7:35 | Ayça        | Web      | Open Ayça’s profile and show Saved Stories                     | Confirms that the saved story appears under Ayça’s own profile.                                                                             |
| 7:35-8:00 | Narrator    | -        | Wrap up                                                        | “This journey shows contribution, web discovery, timeline exploration, following, filtering, saving, and gamification around local memory.” |

---

## 5. Features Demonstrated

| Feature                  | Where It Is Demonstrated                                       |
| ------------------------ | -------------------------------------------------------------- |
| Mobile story creation    | Aylin Hanım creates the Istanbul Airport memory                |
| Location metadata        | Story is attached to the Istanbul Airport area                 |
| Historical time metadata | Story uses the `1970-1980` year range                          |
| Media upload             | Image and video are added to the story                         |
| Tags                     | Story is tagged with `childhood` and `village`                 |
| Gamification             | Aylin Hanım earns the `Storyteller` badge                      |
| Web map                  | Ayça discovers the story through the Istanbul Airport map area |
| Timeline                 | Ayça explores the location through time filters                |
| Like interaction         | Ayça likes Aylin Hanım’s story                                 |
| Follow interaction       | Ayça follows Aylin Hanım from her profile                      |
| Current radius filtering | Ayça filters nearby stories on web                             |
| Tag filtering            | Ayça filters stories using the `student-life` tag on web       |
| Saved stories            | Ayça saves a story and sees it in her own profile on web       |

---

## 6. Role Assignments

| Responsibility             | Team Member          | Description                                                   |
| -------------------------- | -------------------- | ------------------------------------------------------------- |
| Mobile Demo Driver         | Mert Eren Kaplan     | Performs Aylin Hanım’s mobile story creation and profile flow |
| Mobile Scenario Narrator   | Kemal Mahmutoğulları | Explains the mobile user journey                              |
| Web Demo Driver            | Ömer Faruk Çelik     | Performs Ayça’s map, timeline, and like flow                  |
| Web Scenario Narrator      | Sezin Doğan          | Explains the web discovery journey                            |
| Timekeeper / Main Narrator | Aysu Keskin          | Keeps the demo within 8 minutes and handles transitions       |
| Note Taker                 | Osman Yusuf Tosun    | Takes notes of evaluator reactions and feedback               |
| Observer                   | Ahmet Çağdaş Girit   | Observes evaluator reactions and feedback                     |
| Observer                   | Oğuz Semih           | Observes evaluator reactions and feedback                     |

---

## 7. Rehearsal Checklist

Before the final demo, we should verify that:

* the deployed web app is accessible through HTTPS,
* mobile and web use the same live backend,
* Aylin Hanım starts with exactly 2 published stories,
* publishing the new story triggers the `Storyteller` badge,
* badge notification appears correctly,
* Ayça can find the story on the web map,
* the timeline loads Istanbul Airport stories,
* time filters return expected results,
* Ayça can open Aylin Hanım’s story,
* Ayça can like the story,
* Ayça can open Aylin Hanım’s profile,
* Ayça can follow Aylin Hanım,
* current radius filtering works on web,
* `student-life` tag filtering works on web,
* Ayça can save a story,
* the saved story appears under Ayça’s Saved Stories,
* the full flow fits within 8 minutes.

---

## 8. Backup Plan

If a live action fails, we will continue with prepared backup material instead of interrupting the demo.

| Possible Issue                              | Backup                                                                                                                                            |
| ------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| Story creation fails                        | Use the pre-published backup copy of Aylin Hanım’s story                                                                                          |
| Image or video upload fails                 | Use the backup story with media already uploaded                                                                                                  |
| Badge does not appear                       | Use a backup account or prepared badge notification screenshot                                                                                    |
| Map is slow                                 | Use a prepared browser tab already centered on Istanbul Airport                                                                                   |
| Timeline returns no result                  | Use a prepared timeline tab with known filters                                                                                                    |
| Like action fails                           | Show the story detail page and continue with the follow flow                                                                                      |
| Follow action fails                         | Use an already-followed or followable backup profile state                                                                                        |
| Current radius filtering is slow            | Use a prepared web feed/explore state with nearby stories                                                                                         |
| `student-life` tag filter returns no result | Use a prepared story already tagged with `student-life`                                                                                           |
| Saving fails                                | Use an already-saved story and show it from Ayça’s profile                                                                                        |
| Timing becomes tight                        | Skip optional filter explanations and continue with the core flow: publish story → badge → map/timeline discovery → like → follow → filter → save |

---

## 9. Key Message

This demo presents Local History Story Map as a realistic memory-sharing platform populated with users, profiles, media, tags, and stories from different parts of Turkey. Aylin Hanım contributes a personal childhood memory from mobile, while Ayça discovers and interacts with that memory through the web platform.

After discovering Aylin Hanım’s story, Ayça continues the journey on web by liking the story, following Aylin Hanım, exploring nearby stories with current radius filtering, filtering stories by the `student-life` tag, saving a meaningful story, and confirming it from her own profile.

The prepared data makes the demo feel like a real community: users have profile photos, Aylin Hanım already has previous stories, and the platform includes both Turkish and English stories from different regions. This supports the main product vision: turning places into layered memory spaces where people can contribute, discover, follow, filter, and save meaningful local stories.
