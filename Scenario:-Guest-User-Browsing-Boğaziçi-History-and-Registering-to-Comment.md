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
- 1.1.1.8 The platform shall require a unique and valid email address during registration.
- 1.1.1.9 The platform shall require a user name during registration.
- 1.1.1.10 The platform shall require password confirmation during registration.
- 1.1.1.11 Unregistered users shall have read-only access and shall not be able to perform restricted actions such as like, comment, save, submit stories.
- 1.1.2.6 Registered users shall be able to comment on stories.
- 1.3.1.1 The platform shall display stories on an interactive map.
- 1.3.1.2 Each location with story shall be represented by a location marker.
- 1.3.1.3 Clicking on a marker shall display a short story preview.
- 1.3.1.4 The map shall support zooming and panning.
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



![WhatsApp Image 2026-02-19 at 14 26 54](https://github.com/user-attachments/assets/e42ca3aa-bdec-4d7c-83fd-81eb5cff5778)
![WhatsApp Image 2026-02-19 at 14 27 07](https://github.com/user-attachments/assets/a9152f19-a864-49e0-aeee-161e19cb8303)
![WhatsApp Image 2026-02-19 at 14 27 35](https://github.com/user-attachments/assets/2798056a-7185-4549-809f-e31dfdcb9f97)
![WhatsApp Image 2026-02-19 at 14 33 24](https://github.com/user-attachments/assets/72f0ddc0-9c60-4cc1-8e55-69174b0903f8)