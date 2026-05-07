# Final Demo Plan

## 1. Overview

**Project Name:**
Local History Story Map

**Team Name / Group Number:**
Group 4

**Final Demo Date:**
14.05.2026

**Planned Demo Duration:**
9 minutes

**Demo Objective:**
The objective of this final demo is to present the completed project through a realistic cross-platform user journey. Instead of showing isolated features, the demo follows one memory as it moves through the system: a user contributes a personal story from mobile, another user discovers it through web map and timeline exploration, and the original contributor receives social feedback on mobile.

The demo focuses on the project's core vision: preserving local memories and making them discoverable through places. The selected story is about the Istanbul Airport area, which was once remembered by the contributor as a village-like childhood place, later became part of a growing urban landscape, and is now known as Istanbul Airport. This transformation makes the location suitable for demonstrating place-based memory, time-based exploration, media-rich storytelling, notifications, gamification, and saved stories.

The final demo will highlight:

- mobile story creation with location, time, image, video, and tags,
- the `Storyteller` badge and badge notification flow,
- web map discovery around Istanbul Airport,
- timeline filtering by location and time,
- liking a story and triggering a notification,
- mobile feed filtering by tag and time,
- saving a story and viewing it later from the profile.

## 2. Demo Readiness and Setup

### 2.1 Deployment Status

* **Web Application URL HTTPS:**
  [deployed secure public URL]

* **Mobile Application Demo Method:**
  [physical device / emulator / screen recording backup]

* **Backend/API Status:**
  [deployed and connected to both web and mobile]

* **Database Status:**
  [pre-populated with realistic demo data]

### 2.2 Presentation Setup

Before the demo starts:

* the contributor account for Aylin Hanim will already exist,
* Aylin Hanim will already have exactly 2 published stories and should not already have the `Storyteller` badge,
* the explorer account will already exist and be authenticated on web,
* Aylin Hanim will already be authenticated on mobile,
* the mobile app will be open near the story submission flow,
* the web app will be open on the deployed HTTPS URL,
* Istanbul Airport map/location search will be ready,
* story image and video files will already be available on the mobile device,
* tags such as `childhood`, `village-life`, and `transformation` will be available or creatable,
* backup stories around the same location will already be published,
* backup notifications, screenshots, and a short screen recording will be prepared.

### 2.3 Code-Informed Readiness Notes

These notes come from the current implementation and should be verified before the final rehearsal:

* The `Storyteller` badge is awarded when a user reaches 3 published stories. Aylin Hanim must start the demo with exactly 2 published stories so the new mobile submission becomes her 3rd story.
* Publishing a story awards story-published points and checks badge eligibility. The badge notification text is expected to be similar to: `You earned the "Storyteller" badge!`
* A badge notification does not point to a story. On mobile, tapping a notification without a story id can route the user to the profile screen.
* A like notification does point to the liked story. When the web explorer likes Aylin Hanim's story, Aylin Hanim should receive a `new_like` notification.
* Web timeline supports time filters and can preserve location bounding-box filters through query parameters.
* The current web map popup uses `Read more`. If a `See Timeline` action exists on the final branch, use it. If not, use the Timeline navigation with the Istanbul Airport location/filter already applied as the fallback.
* The mobile profile currently shows points, story count, and saved stories. If badge display is not visible on profile by demo day, use the badge notification as the proof of the earned badge and show profile points/story count as supporting state.

### 2.4 Demo Principles

To keep the demo focused:

* we will not spend time on login/register,
* we will keep both users already authenticated,
* we will present the product from the user's perspective,
* we will avoid backend implementation details unless they explain an observed result,
* we will use realistic story titles, media, dates, and tags,
* we will show both mobile and web platforms,
* we will keep transitions short and rehearsed,
* we will use backup data if any live action is slow or unreliable.

## 3. Demo Narrative Summary

The demo follows Aylin Hanim, an 80-year-old user who is curious about social media and already uses Local History Story Map. She grew up near the area that is now Istanbul Airport, when she remembers it as a village-like place. She wants to preserve that memory before it disappears under the modern identity of the airport.

On mobile, Aylin Hanim creates a new story about the old village memories of the Istanbul Airport area. She selects the location, enters a title and place name, sets the time period to her childhood years, writes her memory, adds an image and a video, tags the story with `childhood`, and submits it. Because this is her 3rd published story, she receives the `Storyteller` badge notification. She taps the notification and goes to her profile to see the badge/profile state.

Then the demo switches to the web application. Another user is exploring Istanbul Airport on the map. They notice a pin near the airport, open the story preview, and move to the timeline view for that place. On the timeline, they try location and time filters to understand how the same area changed from village memory to modern airport. They find Aylin Hanim's story and like it.

Finally, the demo returns to mobile. Aylin Hanim receives a notification that her story was liked. This makes the memory feel socially meaningful, not just archived. She opens the feed to discover more stories from the same area, filters by tag and time, finds another story she likes, saves it, and then opens her profile to confirm that the saved story appears under Saved Stories.

## 4. Demo Structure

| Segment | Time | Presenter | Platform | Purpose |
| --- | ---: | --- | --- | --- |
| Opening and Context | 0:00-0:30 | [Name] | - | Introduce the final demo as a cross-platform user journey around Istanbul Airport memories |
| Mobile Contribution Flow | 0:30-2:20 | [Name] | Mobile | Show Aylin Hanim creating a media-rich, location-based childhood story |
| Badge Notification and Profile | 2:20-3:00 | [Name] | Mobile | Show `Storyteller` badge notification and profile state |
| Web Map Discovery | 3:00-4:10 | [Name] | Web | Show another user discovering Istanbul Airport stories through the map |
| Web Timeline and Like | 4:10-5:40 | [Name] | Web | Show location/time filtering and liking Aylin Hanim's story |
| Mobile Notification, Feed, Save | 5:40-7:20 | [Name] | Mobile | Show like notification, feed filtering, saving another story, and saved story visibility |
| Wrap-up | 7:20-8:00 | [Name] | - | Summarize contribution, discovery, interaction, and final product value |

## 5. User Scenarios

### 5.1 Scenario 1 - Aylin Hanim Contributes a Childhood Memory

**User:**
Aylin Hanim

**Platform:**
Mobile

**Goal:**
To publish a story about the old village-like state of the Istanbul Airport area.

#### Background

Aylin Hanim is around 80 years old. She is interested in social media and has already used Local History Story Map before. She has published 2 stories in the past. In this demo, she remembers the area now known as Istanbul Airport from her childhood, when it felt like a village. She wants to preserve this memory with text, image, video, and the `childhood` tag.

#### Starting State

Before the demo starts:

* Aylin Hanim is already authenticated on mobile,
* she has exactly 2 published stories,
* she has not yet earned the `Storyteller` badge,
* the mobile app is ready for story submission,
* the story image and video are already available on the device,
* the backend is connected to the live deployed environment.

#### Flow

1. Aylin Hanim opens the story submission flow.
2. She selects the Istanbul Airport area on the map.
3. She enters the story title, for example: `Before the Runways: My Childhood Village`.
4. She enters the place name, for example: `Istanbul Airport area, old village memory`.
5. She selects a childhood time period, for example a year range such as `1958-1966`.
6. She writes a short narrative about remembering the area as a village before urban growth and airport construction.
7. She adds an image.
8. She adds a short video.
9. She selects or creates the `childhood` tag.
10. She optionally keeps contributor visibility enabled so the story is linked to her profile.
11. She submits the story.
12. The story becomes visible in the live system.
13. She receives a `Storyteller` badge notification because this is her 3rd published story.
14. She taps the badge notification and goes to her profile.
15. She sees the badge/profile state that confirms the milestone.

#### What This Demonstrates

* mobile story creation,
* location selection,
* historical time metadata,
* tag selection,
* image upload,
* video upload,
* contributor visibility,
* publishing flow,
* gamification through story-count badges,
* notification-driven navigation to profile.

### 5.2 Scenario 2 - A Web User Discovers the Story Through Map and Timeline

**User:**
Explorer User

**Platform:**
Web

**Goal:**
To discover how the Istanbul Airport area changed over time through map and timeline browsing.

#### Background

The explorer user is looking at Istanbul Airport on the web application. They are interested in the place, but they do not know the personal stories attached to it. The demo shows that the map is not only a location browser, but also an entry point into memory and historical transformation.

#### Starting State

Before this scenario begins:

* the explorer user is authenticated on web,
* the web app is open on the deployed HTTPS URL,
* Aylin Hanim's story is published, or a backup copy is already available,
* the Istanbul Airport map area is loaded or searchable,
* timeline data contains several stories from different periods around the same location.

#### Flow

1. The explorer opens the web map.
2. The explorer searches for or navigates to Istanbul Airport.
3. The explorer sees a story pin near the airport.
4. The explorer opens the pin/story preview.
5. The explorer moves to the timeline for that location using the available `See Timeline` action or the Timeline navigation with the same location filter.
6. On the timeline, the explorer first views all time periods.
7. The explorer tries a range filter around Aylin Hanim's childhood years.
8. The explorer tries another time filter or clears the filter to show stories from different periods.
9. The explorer opens Aylin Hanim's story from the timeline or story result.
10. The explorer reads the story, views the media, and understands the location's transformation.
11. The explorer likes Aylin Hanim's story.

#### What This Demonstrates

* deployed web application,
* map-based story discovery,
* place-based exploration,
* timeline view,
* time filtering,
* story detail page,
* media-rich story consumption,
* story like interaction,
* cross-user notification trigger.

### 5.3 Scenario 3 - Aylin Hanim Reacts to Feedback and Saves Another Story

**User:**
Aylin Hanim

**Platform:**
Mobile

**Goal:**
To receive feedback, discover related stories, save a meaningful story, and confirm it from the profile.

#### Background

After the explorer likes her story on web, Aylin Hanim receives a mobile notification. This demonstrates that the platform is not only an archive, but also a social space where memories can be acknowledged by others. She then explores similar stories and saves one that feels personally meaningful.

#### Starting State

Before this part begins:

* the web explorer has liked Aylin Hanim's story,
* Aylin Hanim is still authenticated on mobile,
* notifications are enabled,
* feed data contains other Istanbul Airport area stories,
* at least one additional story has relevant tags and a compatible time period,
* Aylin Hanim has not already saved the selected story.

#### Flow

1. Aylin Hanim opens the mobile notifications screen.
2. She sees a like notification for her Istanbul Airport story.
3. She taps the notification and sees the liked story, or the presenter briefly shows the notification state.
4. She returns to the feed.
5. She opens filters.
6. She filters by Istanbul Airport or nearby location.
7. She filters by a relevant time range.
8. She selects the `childhood` tag or another related tag.
9. She browses the filtered feed and finds another story about the same area.
10. She opens or previews the story.
11. She saves/bookmarks the story.
12. She opens her profile.
13. She taps the Saved stat/tab.
14. The saved story appears under Saved Stories.

#### What This Demonstrates

* like notifications,
* mobile notification list,
* feed discovery,
* location filtering,
* time filtering,
* tag filtering,
* save/bookmark behavior,
* profile saved stories,
* continuity between interaction and profile state.

### 5.4 Final Milestone Feature Highlights

The final demo will highlight the following final milestone features through the main flow:

* **Gamification:** Aylin Hanim earns the `Storyteller` badge when her 3rd story is published.
* **Notifications:** Badge and like notifications appear in the mobile notification flow.
* **Timeline:** Web timeline allows the explorer to inspect stories by time around Istanbul Airport.
* **Filtering:** Web and mobile flows demonstrate location, time, and tag-based filtering.
* **Saved Stories:** Aylin Hanim saves a story and later sees it from her profile.
* **Media:** The submitted story includes both image and video media.

## 6. Detailed Demo Script

| Time | Speaker | Live Action | Talking Points |
| --- | --- | --- | --- |
| 0:00-0:20 | [Name] | Start with deployed app context | "Today we will demonstrate our final milestone through one end-to-end journey across mobile and web." |
| 0:20-0:30 | [Name] | Briefly introduce Istanbul Airport scenario | "Our story focuses on a place that changed identity over time: from Aylin Hanim's childhood village memory to today's Istanbul Airport." |
| 0:30-0:50 | [Name] | Mobile app is ready as Aylin Hanim | "Aylin Hanim is an existing user. She has already shared local memories before, and now she wants to preserve another one." |
| 0:50-1:15 | [Name] | Open story submission and select location | "She attaches the memory to the Istanbul Airport area because the platform treats location as the entry point for memory discovery." |
| 1:15-1:45 | [Name] | Fill title, place name, and time period | "The story is not only text. It also carries where and when the memory belongs." |
| 1:45-2:10 | [Name] | Add narrative, image, video, and `childhood` tag | "Media and tags make the memory easier to understand and easier to discover later." |
| 2:10-2:20 | [Name] | Submit story | "The story is now published to the live system." |
| 2:20-2:40 | [Name] | Show badge notification | "Because this is Aylin Hanim's 3rd published story, she earns the Storyteller badge." |
| 2:40-3:00 | [Name] | Tap notification and show profile state | "The badge/profile state reinforces contribution and encourages continued participation." |
| 3:00-3:20 | [Name] | Switch to web map | "Now we switch to another user discovering the same place from the exploration side." |
| 3:20-3:50 | [Name] | Search or navigate to Istanbul Airport on the web map | "The explorer starts from a real place rather than a random feed." |
| 3:50-4:10 | [Name] | Open map pin/story preview | "The pin shows that this modern airport also contains older memories." |
| 4:10-4:35 | [Name] | Open timeline for the location | "Timeline lets the user inspect the place through time, not only through geography." |
| 4:35-5:05 | [Name] | Try all/range/year/decade filters | "The user can narrow the view to Aylin Hanim's childhood years or compare different periods." |
| 5:05-5:25 | [Name] | Open Aylin Hanim's story | "The story detail connects the personal memory, media, time, and place." |
| 5:25-5:40 | [Name] | Like the story | "The explorer reacts to the memory, which triggers feedback to the contributor." |
| 5:40-6:00 | [Name] | Switch back to Aylin Hanim on mobile | "Aylin Hanim now sees that someone engaged with her memory." |
| 6:00-6:20 | [Name] | Show like notification | "This turns the platform from a static archive into a community memory space." |
| 6:20-6:50 | [Name] | Open feed and apply location/time/tag filters | "She now explores more stories connected to the same area and theme." |
| 6:50-7:10 | [Name] | Open or preview another related story and save it | "Saving lets users return to meaningful memories later." |
| 7:10-7:20 | [Name] | Open profile and show Saved Stories | "The saved story is now visible from her profile." |
| 7:20-8:00 | [Name] | End on profile, saved story, or map/timeline | "Overall, the final version connects contribution, discovery, interaction, gamification, and return visits around local memory." |

## 7. Demo Data Strategy

### 7.1 User Roles Prepared

* **Contributor User:** Aylin Hanim, creates the main Istanbul Airport childhood story.
* **Explorer User:** discovers and likes Aylin Hanim's story on web.
* **Related Story Author:** owns at least one additional story that Aylin Hanim can save from mobile feed.
* **Backup User:** optional, used if one account has an authentication or notification issue.

### 7.2 Pre-populated State

The live deployed environment will include:

* Aylin Hanim's account,
* exactly 2 published stories by Aylin Hanim before the demo starts,
* no pre-existing `Storyteller` badge for Aylin Hanim,
* the explorer account,
* Istanbul Airport area stories from multiple periods,
* one backup copy of Aylin Hanim's planned story,
* image and video files for the main story,
* tags such as `childhood`, `village-life`, `transformation`, and `airport`,
* one or more related stories that Aylin Hanim can save,
* clean notification state where new badge and like notifications will be easy to see.

### 7.3 Main Demo Story

| Field | Prepared Value |
| --- | --- |
| Story title | `Before the Runways: My Childhood Village` |
| Contributor | Aylin Hanim |
| Location | Istanbul Airport area |
| Approximate coordinates | `41.2753, 28.7519` |
| Place name | `Istanbul Airport area, old village memory` |
| Time type | Year range |
| Time value | `1958-1966` |
| Tags | `childhood`, optional `village-life` or `transformation` |
| Media | One image and one short video |
| Contributor visibility | Visible |
| Expected result | Published story, points update, `Storyteller` badge notification |

### 7.4 Related Stories Needed

| Story | Purpose |
| --- | --- |
| A pre-airport village memory from another user | Gives Aylin Hanim a related story to save |
| A story about urban growth around the area | Supports the transformation narrative |
| A story about airport construction or modern Istanbul Airport | Shows time contrast in the timeline |
| A backup copy of Aylin Hanim's main story | Allows the demo to continue if live creation fails |

### 7.5 Data Needed for Main Demo Flow

| Data Type | Purpose |
| --- | --- |
| Aylin Hanim account | Mobile contribution and notification recipient |
| Explorer account | Web discovery and like action |
| Aylin's 2 existing published stories | Makes the new story trigger `Storyteller` |
| Main story location | Connects the narrative to the map and timeline |
| Main image and video | Demonstrates media upload |
| Story text | Supports realistic emotional/contextual narrative |
| Tags | Demonstrates tagging and feed filtering |
| Related story to save | Demonstrates save/bookmark and profile saved stories |
| Backup published story | Continues the demo if live creation fails |
| Backup notification state | Continues the demo if notification refresh is delayed |

### 7.6 Why This Data Was Chosen

The data supports a single coherent journey rather than random feature testing. Istanbul Airport is used because the location naturally supports a before-and-after story: Aylin Hanim remembers a village-like childhood place, while the explorer sees a modern airport. This makes map discovery, timeline filtering, and personal memory preservation meaningful in the same scenario.

### 7.7 Edge Case / Backup Data

* a pre-published copy of the main story,
* a backup Aylin-like account already one story away from `Storyteller`,
* a backup explorer account,
* backup browser tab already opened on the map near Istanbul Airport,
* backup timeline tab already opened with Istanbul Airport filters,
* backup story detail tab already opened on Aylin Hanim's story,
* screenshots of badge notification, like notification, and saved stories,
* short screen recording of the mobile story creation flow,
* existing saved story state if live saving fails.

## 8. Role Assignments

| Responsibility | Team Member | Description |
| --- | --- | --- |
| Opening Presenter | [Name] | Introduces the demo goal and Istanbul Airport narrative |
| Mobile Demo Driver | [Name] | Performs Aylin Hanim's mobile actions |
| Mobile Narrator | [Name] | Explains contribution, badge, notification, feed, and save flows |
| Web Demo Driver | [Name] | Performs map, timeline, story detail, and like actions on web |
| Web Narrator | [Name] | Explains discovery through place and time |
| Data Owner | [Name] | Verifies users, stories, tags, media, and notifications before demo |
| Timekeeper | [Name] | Keeps the demo within 8 minutes |
| Note Taker | [Name] | Records evaluator feedback |
| Backup Technical Support | [Name] | Handles backup tabs, reloads, screen recordings, and screenshots |

## 9. Rehearsal Plan

The team will rehearse the full demo at least once before the final presentation, ideally using the same deployment, devices, accounts, and media files planned for the actual demo.

### Rehearsal Goals

* confirm that the HTTPS web deployment is accessible,
* verify that mobile and web connect to the same live backend,
* confirm that Aylin Hanim starts with exactly 2 published stories,
* confirm that publishing the new story triggers `Storyteller`,
* verify that badge notification appears on mobile,
* verify that the profile badge/profile state can be shown,
* verify that the web map loads Istanbul Airport stories,
* verify that timeline filters work with the selected location and years,
* verify that liking the story on web creates a mobile notification for Aylin Hanim,
* verify that mobile feed filtering works by location, time, and tag,
* verify that saving a story updates profile Saved Stories,
* ensure transitions between mobile and web are smooth,
* confirm that the full demo fits within 8 minutes.

### Specific Points to Check

* story creation works on mobile,
* image upload works reliably,
* video upload works reliably,
* map location selection is accurate enough for Istanbul Airport,
* `childhood` tag can be selected or created,
* Storyteller badge notification appears only once,
* notification screen refreshes quickly enough,
* map pin appears on web,
* story preview opens correctly,
* timeline view loads with expected location/time results,
* story detail page shows media, tags, like button, and save/bookmark state,
* like count updates visibly,
* feed filters preserve selected tags and time range,
* profile Saved Stories count and list update after saving.

## 10. Backup Plan

### If the deployed web app is unavailable

Use a prepared screen recording or screenshots of the map, timeline, story detail, and like flow.

### If the mobile app fails

Use an emulator/device backup or a pre-recorded mobile walkthrough of story creation, notifications, feed filtering, save, and profile saved stories.

### If live story creation fails

Continue with the pre-published backup version of Aylin Hanim's Istanbul Airport story.

### If image or video upload fails

Use the backup story that already contains the uploaded media. If only video fails, continue with image and mention that video upload is normally part of the same media flow.

### If the `Storyteller` badge does not trigger

Check whether Aylin Hanim already had the badge or did not start with exactly 2 published stories. Use the backup account prepared with exactly 2 stories, or show the pre-created badge notification screenshot.

### If profile badge display is not available

Show the `Storyteller` badge notification and the profile story/points state. Explain briefly that the notification confirms the badge award, then continue the main flow.

### If the map is slow or does not center correctly

Switch to the backup web tab already positioned near Istanbul Airport.

### If `See Timeline` is not available on the web map popup

Use the Timeline navigation with Istanbul Airport filters already applied. The demo message remains the same: discovery moves from map location to time-based exploration.

### If timeline filtering returns no result

Widen the time range, clear the time filter, or use the backup timeline tab with known data.

### If the web like action fails

Show a pre-existing like state and continue with the backup like notification on mobile.

### If the like notification is delayed

Refresh the notification screen once. If it still does not appear, show the backup notification screenshot or a pre-created notification state.

### If feed filtering is slow

Use a prepared filtered feed state or clear one filter and continue with the related story that will be saved.

### If saving the story fails

Use an already-saved related story and show it from profile Saved Stories.

### If timing becomes too tight

Skip optional explanation and keep the core flow:

1. Aylin Hanim publishes a story.
2. She earns `Storyteller`.
3. Explorer discovers and likes the story.
4. Aylin receives the like notification.
5. Aylin saves another story and sees it on profile.

## 11. Key Message for Evaluators

The final demo should show that Local History Story Map is a coherent product, not a collection of separate features. Aylin Hanim's Istanbul Airport memory demonstrates the core value: users can preserve personal memories, attach them to real places and time periods, help others rediscover them through map and timeline exploration, and receive meaningful social feedback through notifications, badges, likes, and saved stories.

The strongest message is that the platform turns locations into living memory spaces. Istanbul Airport is not shown only as a modern place on a map; it becomes a layered memory space where childhood, village life, urban transformation, and today's airport can be explored together.

## 12. Lab 10 Report Summary

During Lab 10, we finalized the structure of the final demo, selected the Istanbul Airport transformation narrative, identified the mobile and web user scenarios, planned the required demo data, assigned presentation responsibilities, and listed rehearsal and backup actions for story creation, notifications, map discovery, timeline filtering, liking, and saved stories.
