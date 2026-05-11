# Delete Story Use Case

## Test Case Name

Delete Story Use Case

## Description

This feature test case verifies that an authorized user can delete an existing historical story from the story detail flow. It covers delete action visibility, owner/admin authorization, confirmation dialog behavior, cancellation, successful deletion, feed/detail visibility after deletion, and error handling.

This document is intended for manual feature testing. Each row in the scenario table contains exactly one tester action so the flow can be executed and recorded step by step.

## Prerequisites

- The backend API, database, and selected client application are running in the target test environment.
- The tester has access to a valid authenticated non-admin user account.
- The tester has access to an existing published story created by the authenticated user.
- The tester has access to another existing published story created by a different non-admin user.
- The tester can open the Feed route. On web, the Feed route is `https://www.storymap.page`. On mobile, the Feed route name is `Feed`.
- The tester can open a story detail screen from the Feed screen. On mobile, the route name is `Story`.
- The tester can identify the story title and confirm whether the story is still visible in the feed or detail page.
- Optional: The tester has access to an authenticated admin account to verify admin deletion permission.
- Network access between the client and backend API is available unless a step explicitly tests an API failure.


No | Instruction | Expectation | Result | Note
-- | -- | -- | -- | --
1 | Log in with a valid authenticated non-admin user account. | The user should be logged in successfully and should remain authenticated. | Pass |  
2 | Open the Feed route: https://www.storymap.page. | The Feed screen should be displayed for the authenticated user. | Pass |  
3 | Open a published story created by a different non-admin user. | The story detail screen should be displayed. The story title, metadata, narrative, and location information should be visible. | Pass |  
4 | Check whether a delete story action is visible on the story detail screen. | The delete story action should not be visible for a non-owner non-admin user. | Pass | Delete action was correctly hidden for a story created by another non-admin user.
5 | Return to the Feed screen. | The Feed screen should be displayed again. | Pass |  
6 | Open a published story created by the authenticated user. | The story detail screen should be displayed. The story title, metadata, narrative, and location information should be visible. | Pass |  
7 | Check whether a delete story action is visible on the story detail screen. | The delete story action should be visible for the story owner. | Pass |  
8 | Click or tap the delete story action. | A confirmation dialog should be displayed. The dialog should warn that the story will be permanently removed and should include cancel and delete actions. | Pass |  
9 | Choose the cancel action in the confirmation dialog. | The dialog should close. The story should not be deleted. The tester should remain on the story detail screen. | Pass |  
10 | Open the Feed route again. | The Feed screen should be displayed. The owner’s story should still be discoverable when it matches the feed ordering or filtering state. | Pass |  
11 | Open the same owner-created story again. | The story detail screen should be displayed successfully. | Pass |  
12 | Click or tap the delete story action again. | The confirmation dialog should be displayed again. | Pass |  
13 | Choose the delete action in the confirmation dialog. | The delete request should be sent. The delete action should not create duplicate delete requests while deletion is in progress. | Pass |  Delete was confirmed once; no duplicate deletion behavior was observed.
14 | Wait for the delete request to complete. | The story should be deleted successfully. The user should be navigated away from the deleted story or returned to the previous story list/feed flow. | Pass |  
15 | Open the Feed route again. | The Feed screen should be displayed. The deleted story should no longer be discoverable from the feed. | Pass |  
16 | Attempt to open the deleted story detail page directly if the client allows direct story navigation. | The deleted story detail should not be displayed. A not-found or unavailable state should be shown. | Pass | Direct navigation to https://www.storymap.page/stories/133 showed: “Story not found. This story does not exist or may have been removed.”
17 | Log out from the current user account. | The user should be logged out successfully. | Pass |  
18 | Log in with an authenticated admin account if admin testing is available. | The admin user should be logged in successfully. | Pass |  
19 | Open the Feed route. | The Feed screen should be displayed for the admin user. | Pass |  
20 | Open a published story created by another user. | The story detail screen should be displayed. | Pass |  
21 | Check whether a delete story action is visible on the story detail screen. | The delete story action should be visible for the admin user. | Pass |  
22 | Click or tap the delete story action. | A confirmation dialog should be displayed with cancel and delete actions. | Pass |  
23 | Choose the cancel action in the confirmation dialog. | The dialog should close. The story should not be deleted. | Pass |  
24 | Simulate a network or backend failure before confirming deletion if the test environment supports failure simulation. | The client should remain on the story detail screen. | Not Applicable | Failure simulation is not supported in the test environment.
25 | Click or tap the delete story action. | The confirmation dialog should be displayed. | Not Applicable | Failure simulation is not supported in the test environment.
26 | Choose the delete action in the confirmation dialog while the failure condition is active. | The story should not be deleted. A meaningful error message should be displayed to the user. | Not Applicable | Failure simulation is not supported in the test environment.
27 | Restore network or backend API access if it was disabled for the failure test. | Network access between the client and backend API should be available again. | Not Applicable | Failure simulation is not supported in the test environment, so network/backend access was not disabled.
28 | Refresh or reopen the same story detail screen. | The story should still be available because the failed delete attempt should not remove it. | Not Applicable | Failure simulation is not supported in the test environment.

