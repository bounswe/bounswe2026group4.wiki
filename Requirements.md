# Requirements

This page presents the initial draft of the functional and non-functional requirements of the project.

---

## Glossary

- **User:** A person who uses the platform (e.g., visitor, registered user).
- **Admin:** A privileged user who can manage platform-wide settings and moderate content/users.
- **System:** The software platform, including frontend, backend, database, and integrations.
- **Authentication:** The process of verifying a user’s identity (e.g., login).
- **Authorization:** The process of granting permissions based on roles (e.g., admin vs user).
- **Personal Data:** Any information that can identify a user (e.g., name, email, location, IP).
- **Session:** A temporary authenticated state that keeps the user logged in.
- **Core Functionality:** The main purpose features of the platform (to be refined as scope becomes clearer).

---

## 1. Functional Requirements

### 1.1. User-Facing Functional Requirements

### 1.1.1 Unregistered Users  

1.1.1.1 Unregistered users shall be able to view stories on the map interface.  
1.1.1.2 Unregistered users shall be able to view stories in feed format.  
1.1.1.3 Unregistered users shall be able to open and read full story details.  
1.1.1.4 Unregistered users shall be able to view story metadata (location, time period, contributor name if public).  
1.1.1.5 Unregistered users shall be able to search stories.  
1.1.1.6 Unregistered users shall be able to filter stories.  
1.1.1.7 Unregistered users shall be able to register an account using an email address and password.  
1.1.1.8 The platform shall require a unique and valid email address during registration.  
1.1.1.9 The platform shall require a user name during registration.   
1.1.1.10 The platform shall require password confirmation during registration. 

### 1.1.2 Registered Users    

### 1.1.3 Moderators  

1.1.3.1 Moderators shall be able to review reported stories.  
1.1.3.2 Moderators shall be able to hide or remove stories that violate platform rules.  
1.1.3.3 Moderators shall be able to hide or remove inappropriate comments.  
1.1.3.4 Moderators shall be able to temporarily restrict users who violate policies.  
1.1.3.5 Moderators shall be able to view reports submitted by users.  
1.1.3.6 Moderators shall be able to issue warnings to users.  



- **Optional Profile Fields**

The system shall allow users to optionally provide and update:
* Location 
* Birth year 
* Bio
* Profile photo
The system shall allow authenticated users to log in and log out securely.

- **Public Profile Display**

The system shall display the following on a user’s public profile page:
* Display name
* Bio (if provided)
* Contribution count (number of approved stories)
* Location (if provided)
* Age group derived from birth year (if provided)

## 1.2 Story & Interface Requirements

---

### 1.2.1 Map Interface  

1.2.1.1 The platform shall display stories on an interactive map.  
1.2.1.2 Each story shall be represented by a location marker.  
1.2.1.3 Clicking on a marker shall display a short story preview.  
1.2.1.4 The map shall support zooming and panning.  
1.2.1.5 The map shall update dynamically according to active search and filter criteria.  

---

### 1.2.2 Feed Interface  

1.2.2.1 The platform shall provide a feed view displaying stories in card format.  
1.2.2.2 Each story card in the feed shall include:
- Title  
- Location  
- Year or time period  
- Short preview text  
- Media indicators (icons for photo, audio, video if available)  

1.2.2.3 The feed shall update dynamically based on search queries.  
1.2.2.4 The feed shall update dynamically when filters are applied or removed.  
1.2.2.5 The feed shall preserve applied filters and search criteria when a user returns from a story page.  
1.2.2.6 The feed shall allow sorting by:
- Most recent  
- Most popular (based on number of likes)  

1.2.2.7 The feed shall support continuous scrolling or pagination.  
1.2.2.8 The system shall show story details in the story view and play the video inline.

---

### 1.2.3 Story Page  

1.2.3.1 Selecting a story from the feed or map shall open a dedicated story page.  
1.2.3.2 The story page shall display the full written narrative.  
1.2.3.3 The story page shall display story metadata including:
- Location  
- Year or approximate time period  
- Contributor name (if public)  
- Submission date  

1.2.3.4 The story page shall display embedded multimedia content (images, audio, video) if available.  
1.2.3.5 Multimedia content shall be viewable or playable directly on the story page.  
1.2.3.6 The story page shall allow registered users to:
- Like the story  
- Comment on the story  
- Save/bookmark the story  

1.2.3.7 If an unregistered user attempts a restricted action (like, comment, save), the system shall prompt the user to register or log in.  

---

### 1.2.4 Search and Filtering  

1.2.4.1 The platform shall allow searching stories by keyword.  

---

## 2. Non-Functional Requirements

### 2.1. Performance & Scalability

- **NFR-PS-1:** The system shall respond to user actions within an acceptable time under normal load.
- **NFR-PS-2:** The system shall be maintainable and scalable to support increasing numbers of users and content.

### 2.2. Usability & Accessibility

- **NFR-UA-1:** The system shall provide a user-friendly interface.
- **NFR-UA-2:** The system shall be accessible through modern web browsers.

### 2.3. Reliability & Availability

- **NFR-RA-1:** The system shall be available and function reliably during expected usage periods.
- **NFR-RA-2:** The system shall handle failures gracefully (e.g., meaningful error messages, safe retries where applicable).

### 2.4. Security & Privacy

- **NFR-SP-1:** The system shall ensure data security and user privacy.
- **NFR-SP-2:** The system shall protect sensitive data in storage and transit using appropriate security measures.

### 2.5. Compliance & Regulations

- **NFR-CR-1:** The system shall comply with applicable data protection and privacy regulations relevant to the project context.
- **NFR-CR-2:** The system shall support necessary policies and controls required by institutional or platform rules (if applicable).

---

This document represents the initial draft and may be updated as the project evolves.
