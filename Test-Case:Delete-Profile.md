

## Test Case Name

Delete Profile / Delete Account

## Description

This manual test case verifies the mobile app flow for permanently deleting a user account from the Profile screen. The test checks that the user can open the delete confirmation modal, cannot delete the account without a password, cannot delete the account with a wrong password, can cancel the process safely, and is signed out after a successful deletion.

## Prerequisites

- The mobile app is installed on a device or running through Expo.
- The backend API is reachable from the mobile app.
- A disposable registered test account exists.
- The tester knows the disposable account's email or username and password.
- The disposable account can log in successfully before this test starts.
- The tester is allowed to permanently delete this account.
- For optional backend verification, the account should have at least one story, comment, like, and profile photo before deletion.

## Scenario Table

| Instruction | Expectation | Result | Note |
| --- | --- | --- | --- |
| 1. Open the mobile app. | The mobile app opens without crashing and shows its initial screen. |  |  |
| 2. Log in with the disposable test account. | The login request is accepted and no login error is shown. |  |  |
| 3. Wait until login finishes. | The user is taken to the authenticated area of the app. |  |  |
| 4. Navigate to the Profile screen of the logged-in user. | The user's own profile information is visible. |  |  |
| 5. Check the available profile actions. | The screen shows a `Delete Account` action because the tester is viewing their own account. |  |  |
| 6. Tap `Delete Account`. | A delete confirmation modal opens. |  |  |
| 7. Review the delete confirmation modal. | The modal warns that the action cannot be undone and includes a password input, a `Delete My Account` button, and a `Cancel` button. |  |  |
| 8. Leave the password field empty. | The password field remains blank and no deletion request is sent yet. |  |  |
| 9. Tap `Delete My Account`. | The account is not deleted. The modal stays open and the app shows the message `Re-enter your password to continue.` |  |  |
| 10. Enter an incorrect password in the password field. | The incorrect password is accepted into the input field and no deletion request is sent yet. |  |  |
| 11. Tap `Delete My Account`. | The account is not deleted. The modal stays open and the app shows an error message for the failed deletion attempt, such as an incorrect password message. The user remains logged in. |  |  |
| 12. Clear the password field if needed. | The password field is empty and ready for a new value. |  |  |
| 13. Enter any text in the password field. | The entered text appears in the password field as hidden password characters. |  |  |
| 14. Tap `Cancel`. | The modal closes. No delete request is completed. The user stays on the Profile screen and remains logged in. |  |  |
| 15. Tap `Delete Account` again. | The delete confirmation modal opens again. |  |  |
| 16. Enter the correct password. | The correct password is accepted into the password field and no deletion request is sent yet. |  |  |
| 17. Tap `Delete My Account`. | The app starts the deletion request. The confirmation button changes to a loading state, such as `Deleting Account...`. The tester cannot submit the delete action repeatedly while the request is loading. |  |  |
| 18. Wait until the delete request finishes successfully. | The account is deleted. The app clears the user's local session, redirects the user out of the authenticated area, and shows the success message `Your account has been deleted.` |  |  |
| 19. Try to return to the Profile screen using normal app navigation. | The deleted user's Profile screen cannot be opened. The app shows the public or login flow instead of authenticated profile content. |  |  |
| 20. Open the login screen. | The login screen opens successfully. |  |  |
| 21. Try to log in again using the deleted account's old credentials. | Login fails. The app does not restore the deleted account session and shows an authentication error. |  |  |
| 22. If backend access is available, check the deleted account in the database, admin panel, or API. | The user account no longer exists for hard delete. |  |  |
| 23. Check whether the user's profile photo, stories, comments, and likes still reference the deleted user. | The deleted user's owned content and profile photo are removed according to backend hard-delete behavior. No remaining visible content should expose the deleted user as an active account. |  |  |
| 24. Create or use another disposable account that has no profile photo, no stories, and no comments. | The second disposable account is available for testing the delete flow without optional profile or story content. |  |  |
| 25. Repeat the successful delete flow with the correct password for the second disposable account. | Account deletion still succeeds. The app clears the session, redirects out of the authenticated area, and shows the success message. |  |  |
