# Scenario 1: Guest User Browsing Boğaziçi History and Registering to Comment
---
## User Profile

**Name:** Ali Yilmaz    
**Age:** 18 years old    
**Role:** University student  
**Location:** Originally from Konya, just moved to Istanbul.   

**Background:**
Ali just enrolled in Bogazici University and he is interested in history. He wants to get to know his new home.

---
## Goals
- He wants to learn about the culture of his University and his new neighbourhood.
- He wants to read stories from old students of Bogazici University.
- He wants to see old pictures/videos of Bogazici. 

---

## Pre-Conditions
State the assumptions required before this scenario starts.

- The website is deployed and accessible via search engines.
- There are existing posts related to Boğaziçi University and Hisarüstü.
- Required system components are operational.

---

## Main Flow

1. User searches “Boğaziçi Hisarüstü History” on a search engine. 
2. The website appears in search results.
3. User clicks the link and lands on the homepage.
4. The homepage displays:
    - An interactive map
    - A map-based search bar
5. User types “Boğaziçi University” in the search bar.
6. The map zooms into the university location and displays a pin.
7. User clicks the pin.
8. The system redirects the user to the Boğaziçi University feed page.
9. User reads historical stories shared by other users.
10. User reads a story about the old library building and wants to ask a question. (1.1.1.1)
11. User clicks the comment section.
12. Since the user is not logged in, the system redirects to the Login/Register page.
13. User registers using:
    - Email
    - Full Name
    - Username
    - Password
    - Password Confirmation
14. User receives a verification code in their e-mail.
15. User types the code and registers successfully.
16. After registration, the system redirects the user back to the previous story page.
17. User posts a comment asking about the construction of a new library.

---

## Criteria
- 1.1.1.1 Unregistered users shall be able to view stories on the map interface.
- 1.1.1.3 Unregistered users shall be able to open and read full story details.
- 1.1.1.5 Unregistered users shall be able to search locations on the map interface.
- 1.1.1.7 Unregistered users shall be able to register an account using an email address and password.
- 1.1.1.8 Unregistered users shall have read-only access and shall not be able to perform restricted actions.
- 1.2.1.1 The system shall require a unique email address during registration.
- 1.2.1.2 The system shall validate the e-mail via a 6 digit validation code during registration.
- 1.2.1.3 The system shall require a unique user name during registration.
- 1.2.1.4 The system shall require a password that meets the following criteria during registration:
    * At least 8 characters.
    * At least 1 number, 1 capital letter and 1 small letter.
- 1.2.1.5 The system shall require password confirmation during registration.
- 1.1.2.5 Registered users shall be able to comment on stories.
- 1.3.1.1 The platform shall display stories on a map, each represented by a pin.
- 1.3.1.2 Clicking on a pin shall display a short story preview.
- 1.3.1.4 The map shall allow users to open the full story page by clicking on the preview.
- 1.3.1.5 The map shall update dynamically according to active search and filter criteria.
- 1.3.2.1 The platform shall provide a feed view displaying stories in card format.
- 1.3.2.2 Each story card in the feed shall include: Title, Location, Year or time period, Short preview text, Media indicators (icons for photo, audio, video if available).
- 1.3.2.5 The feed shall preserve applied filters and search criteria when a user returns from a story page.
- 1.3.2.7 The feed shall support continuous scrolling or pagination.
- 1.3.2.8 The system shall show story details in the story view and play the video inline.
- 1.3.3.1 Selecting a story from the feed or map shall open a dedicated story page.
- 1.3.3.2 The story page shall display the full written narrative.
- 1.3.3.3 The story page shall display story metadata including: Location, Year or approximate time period, Contributor name (if public), Submission date.
- 1.3.3.4 The story page shall display embedded multimedia content (images, audio, video) if available.
- 1.3.3.5 Multimedia content shall be viewable or playable directly on the story page.
- 1.3.3.6 The story page shall allow registered users to: Like the story, Comment on the story, Save/bookmark the story.
- 1.3.3.7 If an unregistered user attempts a restricted action (like, comment, save), the system shall prompt the user to register or log in.
- 1.3.5.1 The platform shall allow searching stories by keyword.
---



<img width="1500" height="773" alt="1" src="https://github.com/user-attachments/assets/7363da8c-ae2f-4e55-a387-9d28fcde4234" />
<img width="1497" height="746" alt="2" src="https://github.com/user-attachments/assets/1ccf9860-2bc1-49ee-ab22-ac576388b192" />
<img width="1466" height="775" alt="3" src="https://github.com/user-attachments/assets/b83f63e9-dddd-446b-b0c4-bf20011b0518" />
<img width="1482" height="785" alt="4" src="https://github.com/user-attachments/assets/7995c489-661b-4a75-99d4-02888ea60645" />
<img width="1482" height="785" alt="5-comment-kırmızı" src="https://github.com/user-attachments/assets/ce366cdf-c443-4a51-b74d-b3d57c1721ef" />
<img width="1474" height="782" alt="6" src="https://github.com/user-attachments/assets/a64cb59f-ac76-429c-a211-ecfa3024c3e9" />
<img width="1476" height="781" alt="7-register-daire" src="https://github.com/user-attachments/assets/29f5dbb4-ff6c-4a3a-9170-5abb24d4450c" />
<img width="1494" height="775" alt="8-email-verification-code" src="https://github.com/user-attachments/assets/09d18ef6-933c-4dfb-9edf-3e6baeb5a27c" />
<img width="1492" height="770" alt="9" src="https://github.com/user-attachments/assets/6cfcde16-b616-4448-9eda-e9e782b9659a" />
<img width="1485" height="775" alt="10" src="https://github.com/user-attachments/assets/39b596cb-9069-4a22-b258-f3a8ec04b66a" />
