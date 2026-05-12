# Edit Profile Acceptance Test

## Test Case Name

Edit Profile

## Description

This acceptance test verifies that a signed-in mobile user can open the profile editing form, update profile information, manage profile photo visibility, save valid changes, cancel unsaved changes, and receive clear validation feedback for invalid inputs.

## Prerequisites

- The mobile application is installed or running through Expo.
- The backend API is reachable from the mobile device or emulator.
- The tester has a registered user account and can sign in successfully.
- The signed-in user has access to the Profile tab.
- The signed-in user has an existing profile with known current values for username, name, location, birth date, bio, and profile photo state.
- The tester has at least one JPG or PNG image file smaller than 2 MB available on the device.
- The tester has at least one unsupported image file, such as GIF, or one JPG/PNG image larger than 2 MB available if photo validation is being executed.

## Scenario Table

| Instruction | Expectation | Result (tester fills) | Note (tester fills) |
|---|---|---|---|
| 1. Open the signed-in user's profile.<br>a. Sign in with a valid user account.<br>b. Open the Profile tab from the bottom navigation.<br>c. Wait until the profile screen finishes loading. | The profile screen displays the signed-in user's profile information, including the current username, email, story count, points, and any available profile details such as full name, location, birth date, bio, or profile photo. The "Edit Profile" button is visible. |Pass  |  |
| 2. Open the edit profile form.<br>a. Tap the "Edit Profile" button.<br>b. Review the fields shown in the edit profile form. | The edit profile form opens on the same profile screen. The form shows editable fields for profile photo, username, first name, last name, location, birth date, and bio. Public/private switches are visible for profile photo, username, full name, location, birth date, and bio. The form shows "Save Changes" and the edit header button changes to "Cancel". |Pass  |  |
| 3. Confirm existing values are pre-filled.<br>a. Without changing any field, review the "Save Changes" button.<br>b. Compare each editable field with the known profile values from the prerequisites. | Existing profile values are pre-filled correctly. The "Save Changes" button remains disabled while no profile field, photo state, or visibility setting has changed. | Pass |  |
| 4. Edit valid profile details.<br>a. Change the username to a new valid value.<br>b. Change the first name and last name.<br>c. Change the location.<br>d. Enter a bio that is 280 characters or fewer.<br>e. Open the birth date picker.<br>f. Choose a valid date between January 1, 1900 and today.<br>g. Confirm the selected date by tapping "Use Date". | Each entered value remains visible in its field. The selected birth date is displayed in a readable date format. The bio character counter updates to match the current bio length. The "Save Changes" button becomes enabled because the form now contains unsaved changes. |Pass  |  |
| 5. Change public visibility settings.<br>a. Toggle "Show username on your public profile".<br>b. Toggle "Show your full name publicly".<br>c. Toggle "Show location publicly".<br>d. Toggle "Show birth date publicly".<br>e. Toggle "Show profile photo publicly". | Each switch changes between "Public" and "Private" when tapped. The changed visibility choices remain selected while the tester continues editing the form. | Pass |  |
| 6. Select a valid profile photo.<br>a. Tap "Choose Photo".<br>b. Grant photo library permission if the operating system asks for it.<br>c. Select a valid JPG or PNG image smaller than 2 MB. | The selected image appears as the profile photo preview in the edit form. No photo validation error is shown. If the profile has a photo preview, the "Remove Photo" action is available. | Pass |  |
| 7. Save the edited profile.<br>a. Tap "Save Changes".<br>b. Wait until the save operation finishes. | The app saves the changed profile fields and visibility settings. If a valid photo was selected, the app uploads the photo as part of the save flow. A success message saying "Profile updated successfully." is shown. The edit form closes and the profile screen displays the updated username, full name, location, birth date, bio, and photo according to the saved values. |Pass  |  |
| 8. Confirm saved changes persist.<br>a. Reopen the Profile tab or refresh the app session.<br>b. Return to the Profile tab for the same signed-in user. | The saved profile changes persist after leaving and returning to the profile screen. The displayed values match the values saved in the previous scenario. | Pass |  |
| 9. Cancel unsaved profile edits.<br>a. Tap "Edit Profile".<br>b. Change at least one text field, such as location or bio.<br>c. Tap "Cancel" in the edit header before saving. | The edit form closes without saving the new draft value. The profile screen returns to its previous saved values. The discarded draft value is not displayed on the profile screen. | Pass |  |
| 10. Validate the bio length limit.<br>a. Tap "Edit Profile".<br>b. Enter a bio longer than 280 characters.<br>c. Tap "Save Changes". | The app blocks the save operation. A validation message says "Bio must be 280 characters or fewer." The edit form remains open and the invalid bio stays visible so the tester can correct it. No profile update is saved. |Pass  |  |
| 11. Validate the minimum birth date.<br>a. Tap "Edit Profile".<br>b. Open the birth date picker.<br>c. Try to save a birth date earlier than January 1, 1900, if the picker allows it, or use existing test data that contains an earlier date.<br>d. Tap "Save Changes". | The app blocks the save operation. A validation message says "Birth date must be after 1900." The edit form remains open and no profile update is saved. | Pass |  |
| 12. Validate future birth dates.<br>a. Tap "Edit Profile".<br>b. Open the birth date picker.<br>c. Try to save a future birth date, if the picker allows it.<br>d. Tap "Save Changes". | The app blocks the save operation. A validation message says "Birth date cannot be in the future." The edit form remains open and no profile update is saved. |Pass  |  |
| 13. Validate unsupported profile photo file types.<br>a. Tap "Edit Profile".<br>b. Tap "Choose Photo".<br>c. Select an unsupported image type, such as GIF. | The app rejects the selected file. A validation message says "Profile photo must be a JPG or PNG image." No selected photo preview is applied for the invalid file. |Pass  |  |
| 14. Validate oversized profile photo files.<br>a. Tap "Edit Profile".<br>b. Tap "Choose Photo".<br>c. Select a JPG or PNG image larger than 2 MB. | The app rejects the selected file. A validation message says "Photo must be 2 MB or smaller." No selected photo preview is applied for the invalid file. | Pass |  |
| 15. Remove the profile photo.<br>a. Tap "Edit Profile" on a profile that currently has a photo or selected photo preview.<br>b. Tap "Remove Photo".<br>c. Tap "Save Changes". | The photo preview is removed from the edit form before saving. After saving, the profile screen no longer displays the previous profile photo and falls back to the default profile initial display. | Pass |  |
| 16. Verify save failure handling.<br>a. Disable the device network connection or make the backend unavailable.<br>b. Tap "Edit Profile".<br>c. Change a valid field.<br>d. Tap "Save Changes". | The app does not close the edit form as if the save succeeded. An error message is displayed to inform the tester that the profile could not be saved. The previous saved profile values remain unchanged after the failed save. | Pass |  |
