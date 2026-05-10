# Acceptance Test: Register and Login
| | |
|----------|----------|
|**Author:**|AHMET ÇAĞDAŞ GİRİT|
|**Lab:**|Lab 9 — Acceptance Testing|
|**Related Issues:**|#456 (parent), #475 (this test)|
|**Feature under test:**|Login and Register|





## Prerequisites
- None 

## Actions

### Register
1- User enters "https://www.storymap.page"

2- User clicks the button named "register"

3- User enters username , e-mail and password.

4- User enters the pssword twice for confirmation.

5- User clicks the "create account" button.

6- User fills following fields :

    1- Name (text field)
    2- Surname (text field)
    3- Show name publicly (checkbox)
    4- Show username publicly (checkbox)
    5- Profile photo (upload file winget)
    6- Show profile photo publicly (checkbox)
    7- Location (text field)
    8- Show location publicly (checkbox)
    9- Birth date (date)
    10- Show birth date publicly (checkbox)
    11- Bio (text field)

7- User clicks "complete profile" button.

### Login
1- User enters "https://www.storymap.page"
2- User clicks the button named "login"
3- User fills following fields :

    1- E-mail (text field)
    2- Password (text field)

4- User clicks the button named "sign in"

## Possible errors

1- User uploads a picture at action "Register"/6/5 that isn't a jped or png. The website shows "Only JPEG and PNG images are allowed." at top.

2_ Users give incorrect username or password. The The website shows "invalid credentials" at top.

## Scenario Group 1 -  Register

| # | Instruction | Expectation | Result | Note |
|---|---|---|---|---|
| 1 |User enters "https://www.storymap.page"|The feed page of story map website shows up| Pass | |
| 2 |User clicks the button named "register"|A page asking username , e-mail and password is opened| Pass | |
| 3 |User enters username , e-mail and password.|Nothing| Pass | |
| 4 |User enters the pssword twice for confirmation.|Nothing| Pass | |
| 5 |User clicks the "create account" button.|A page asking for various info is opened| Pass | |
| 6 |User enters e-mail confirmation code|Nothing|Pass| | 
| 7 |User clicks "complete profile" button.|The user is re-directed to feed page while being logged in| Pass | User is first directed to profile completion page. They may fill it out or skip. Then they are successfully directed to feed, logged in. |


---

## Scenario Group B — Log In
| # | Instruction | Expectation | Result | Note |
|---|---|---|---|---|
| 1 |User enters "https://www.storymap.page"|The feed page of story map website shows up| Pass | |
| 2 | User clicks the button named "login"|A page asking for e-mail and passwoord is opened| Pass | |
| 3 |User enters e-mail and password. |Nothing| Pass | |
| 4 | User clicks the button named "sign in"|The user is re-directed to feed page while being logged in| Pass |
