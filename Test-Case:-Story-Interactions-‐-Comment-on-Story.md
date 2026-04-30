# Test Case: Story Interactions — Like and Comment on Story

## Test Case Name
Story Interactions: Like and Comment on Story

## Description
This document defines manual feature test cases for the story interaction flows: liking a story and posting a comment on a story. These tests verify that authenticated users can interact with stories through likes and comments, that counts and states update correctly, and that appropriate restrictions are enforced for unauthenticated users.

## Prerequisites
- The application is running and accessible (mobile or web client + backend)
- At least one story exists and is publicly visible
- A registered user account is available for testing (e.g., `testuser@example.com`)
- A second registered account is available for testing interactions between users
- The tester is able to navigate to the story detail screen

---

## Scenario Table

### 1. Like a Story (Authenticated User)

| # | Instruction | Expectation | Result | Note |
|---|-------------|-------------|--------|------|
| 1 | Log in with a valid user account. Navigate to the home feed or story list. | The home feed is displayed with a list of stories. | | |
| 2 | Tap/click on any story to open its detail view. | The story detail screen opens, showing the story content, the like button, and the current like count. | | |
| 3 | Observe the like button state before interacting with it. | The like button is in an "unliked" state (e.g., outlined heart icon or neutral color) if the user has not previously liked this story. | | |
| 4 | Tap/click the like button. | The like button transitions immediately to a "liked" state (e.g., filled heart icon or accent color). The like count increments by 1. | | |
| 5 | Navigate away from the story and return to the same story detail screen. | The like button is still shown in the "liked" state. The like count reflects the previous increment (like persists after navigation). | | |

---

### 2. Unlike a Story (Authenticated User)

| # | Instruction | Expectation | Result | Note |
|---|-------------|-------------|--------|------|
| 1 | Log in with a valid user account. Navigate to a story that the user has already liked (repeat Scenario 1 steps 1–4 if needed). | The story detail screen is open with the like button in the "liked" state. | | |
| 2 | Tap/click the like button again. | The like button transitions back to the "unliked" state. The like count decrements by 1. | | |
| 3 | Navigate away from the story and return to the same story detail screen. | The like button is shown in the "unliked" state. The like count reflects the decrement (unlike persists after navigation). | | |
---

### 3. Attempt to Like Without Authentication

| # | Instruction | Expectation | Result | Note |
|---|-------------|-------------|--------|------|
| 1 | Ensure the user is logged out. Navigate to the app in a guest/unauthenticated state. | The home feed or story list is accessible in read-only mode (if supported). | | |
| 2 | Open a story detail screen. | The story detail is visible. The like button may be visible but should be non-interactive or show a prompt. | | |
| 3 | Tap/click the like button. | The app does not register a like. The user is either shown a message prompting them to log in (e.g., "Please log in to like stories") or is redirected to the login screen. The like count does not change. | | |

---

### 4. Post a Comment on a Story (Authenticated User)

| # | Instruction | Expectation | Result | Note |
|---|-------------|-------------|--------|------|
| 1 | Log in with a valid user account. Open any story detail screen. | The story detail screen is shown, including a comment section and a text input field for posting a comment. | | |
| 2 | Tap/click the comment input field. | The keyboard appears (mobile) or the cursor is placed in the text field. | | |
| 3 | Type a comment (e.g., "Great story, very informative!"). | The typed text appears in the comment input field. | | |
| 4 | Tap/click the "Submit" or "Post" button (or press Enter/Send). | The comment input field clears. The new comment appears in the comment list, attributed to the logged-in user, showing the correct username and a timestamp. | | |
| 5 | Scroll through the comment list to locate the newly posted comment. | The comment is present with the correct text, username, and a recent timestamp. | | |
| 6 | Navigate away from the story and return to the same story detail screen. | The previously posted comment is still visible in the comment list (comment persists after navigation). | | |

---

### 5. Post an Empty Comment

| # | Instruction | Expectation | Result | Note |
|---|-------------|-------------|--------|------|
| 1 | Log in with a valid user account. Open any story detail screen. | The story detail screen with the comment input is visible. | | |
| 2 | Tap/click the comment input field without typing any text. | The input field is focused but empty. | | |
| 3 | Tap/click the "Submit" or "Post" button. | The app does not submit an empty comment. The comment input field remains visible with no new comment added to the list. An inline error or the submit button remains disabled. | | |

---

### 6. Post a Comment — Character Limit Enforcement

| # | Instruction | Expectation | Result | Note |
|---|-------------|-------------|--------|------|
| 1 | Log in with a valid user account. Open any story detail screen. | The story detail screen with the comment input is visible. | | |
| 2 | Type a comment that exceeds the maximum allowed character length (if a limit exists). | The input field either prevents additional characters from being typed after the limit, or a character counter is displayed and turns red/warning when the limit is reached. | | |
| 3 | Attempt to submit the over-limit comment. | The app prevents submission and shows an appropriate validation message (e.g., "Comment cannot exceed X characters"). | | |

---

### 7. Attempt to Comment Without Authentication

| # | Instruction | Expectation | Result | Note |
|---|-------------|-------------|--------|------|
| 1 | Ensure the user is logged out. Navigate to a story detail screen (if accessible in guest mode). | The story detail screen is displayed. | | |
| 2 | Observe the comment section. | The comment list is visible (read-only). The comment input field is either hidden, disabled, or replaced with a prompt to log in. | | |
| 3 | Attempt to interact with the comment input or submit a comment. | The app does not allow comment submission. The user is shown a message prompting them to log in or is redirected to the login screen. | | |