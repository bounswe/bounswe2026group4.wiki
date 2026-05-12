## Test Case Name

Story Submission Use Case

## Description

This feature test case verifies that an authenticated user can submit a place-bound historical story from the feed flow. It covers required field validation, location selection, time information, tag limits, optional image validation, successful story creation, and error handling.

This document is intended for manual feature testing. Each row in the scenario table contains exactly one tester action so the flow can be executed and recorded step by step.

## Prerequisites

- The backend API, database, and selected client application are running in the target test environment.
- The tester is logged in with a valid authenticated non-admin user account.
- The authenticated user has permission to access the story submission feature.
- The tester can open the Feed route. On web, the Feed route is `https://www.storymap.page`. On mobile, the Feed route name is `Feed`.
- The tester can access the story submission feature from the Feed screen. On web, the direct route is `/submit-story`. On mobile, the route name is `Submission`.
- The tester has access to a valid JPG or PNG image smaller than 2 MB.
- The tester has access to an invalid image file type, such as PDF or TXT.
- The tester has access to a JPG or PNG image larger than 2 MB.
- The map/location picker can be used in the test environment.
- Network access between the client and backend API is available unless a step explicitly tests an API or upload failure.

## Scenario Table

| No | Instruction | Expectation | Result | Note |
| --- | --- | --- | --- | --- |
| 1 | Open the Feed route: `https://www.storymap.page`. | The Feed screen should be displayed for the authenticated user. The user should remain logged in. |Pass | |
| 2 | Open the story submission screen from the Feed screen. | The story submission form should be displayed. The form should include title, narrative/story text, location picker, place name, time type, year or year range input, tags, optional image upload, and submit action. |Pass |Also video and audio submission fields are added |
| 3 | Click or tap the submit action without entering any form data. | The story should not be submitted. Inline validation errors should be displayed for missing title, missing narrative/story text, missing location, missing place name, and missing year or year range fields. |Pass | |
| 4 | Enter `The City Walls` in the title field. | The title field should display `The City Walls`. The title validation error should be cleared if it was visible. |Pass | |
| 5 | Enter `A story about the old city walls.` in the narrative/story text field. | The narrative/story text field should display `A story about the old city walls.`. The narrative validation error should be cleared if it was visible. |Pass | |
| 6 | Enter `Old City` in the place name field. | The place name field should display `Old City`. The place name validation error should be cleared if it was visible. |Pass | |
| 7 | Select `Exact Year` as the time type. | The single year input should be visible. Year range inputs should not be visible for this time type. |Pass | |
| 8 | Enter `1453` in the year field. | The year field should display `1453`. The year validation error should be cleared if it was visible. |Pass | |
| 9 | Click or tap the submit action without selecting a map location. | The story should not be submitted. A location-specific validation error should be displayed. Previously entered title, narrative/story text, place name, time type, and year values should remain visible. |Pass | |
| 10 | Select a valid location on the map/location picker. | The selected map location should be accepted. The location validation error should be cleared if it was visible. |Pass | |
| 11 | Clear the year field. | The year field should become empty. Other entered form values should remain unchanged. |Pass | |
| 12 | Click or tap the submit action. | The story should not be submitted. A year-specific validation error should state that the year is required for the selected time type. |Pass | |
| 13 | Enter `fourteen fifty three` in the year field if the client permits non-numeric input. | If the client accepts text in the year field, the value should appear in the field. If the client prevents non-numeric input, the tester should leave Result empty until execution and record the behavior in Note. |Pass| Text may be written but it will not be accepted. |
| 14 | Click or tap the submit action. | If a non-numeric year was entered, the story should not be submitted and a validation error should state that the year must be a valid number. If the client prevented non-numeric input, the required-year validation should remain applicable. |Pass |After user tries to submit, they get a message saying 'please enter a number' on the year field. |
| 15 | Replace the year value with `1453`. | The year field should display `1453`. The year validation error should be cleared if it was visible. |Pass | |
| 16 | Select `Year Range` as the time type. | Start year and end year inputs should be displayed. The single year input should not be displayed. |Pass | |
| 17 | Click or tap the submit action without entering start year or end year. | The story should not be submitted. Validation errors should be displayed for both missing start year and missing end year. |Pass | |
| 18 | Enter `1500` in the start year field. | The start year field should display `1500`. The start year required validation error should be cleared if it was visible. |Pass | |
| 19 | Enter `1400` in the end year field. | The end year field should display `1400`. The end year required validation error should be cleared if it was visible. |Pass | |
| 20 | Click or tap the submit action. | The story should not be submitted. A validation error should explain that the start year must be earlier than the end year. |Pass | |
| 21 | Replace the start year value with `1400`. | The start year field should display `1400`. |Pass | |
| 22 | Replace the end year value with `1500`. | The end year field should display `1500`. The year range validation error should be cleared if it was visible. |Pass | |
| 23 | Select the `Architecture` tag. | The `Architecture` tag should appear selected. |Pass | |
| 24 | Select the `War` tag. | The `War` tag should appear selected. |Pass | |
| 25 | Select the `Culture` tag. | The `Culture` tag should appear selected. Exactly three tags should now be selected. |Pass | |
| 26 | Attempt to select the `Trade` tag. | The form should enforce the maximum of three tags. The fourth tag should either be disabled or rejected with a clear validation message. The first three selected tags should remain selected. |Pass | |
| 27 | Select an invalid file type (e.g. PDF) in the image upload control. | The invalid file should not be accepted. A validation error should state that only JPG and PNG images are allowed. No image preview should be displayed for the invalid file. | Pass| The file selector only allows valid formats |
| 28 | Select a JPG or PNG image larger than 2 MB in the image upload control. | The oversized image should not be accepted. A validation error should state that the image must be smaller than 2 MB. The oversized image should not be submitted with the story. |Pass | |
| 29 | Select a valid JPG or PNG image smaller than 2 MB in the image upload control. | The valid image should be accepted. An image preview or selected image indicator should be displayed. No image validation error should be visible. |Pass | |
| 30 | Click or tap the submit action. | The story should be created successfully with title, narrative/story text, selected coordinates, place name, `Year Range` time type, start year `1400`, end year `1500`, selected tags, and the selected image. A success message should be displayed. |Pass | |
| 31 | Open the Feed route again: `https://www.storymap.page`. | The Feed screen should be displayed. The submitted story should be discoverable from the feed when it matches the feed ordering or filtering state. |Pass | |
