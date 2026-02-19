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
1.1.1.9 The platform shall require password confirmation during registration.   

- **Registration Fields**

The system shall require the following fields during registration:

* Email address 
* Password
* Display name 

The system shall not require location or birth date during registration.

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

### 1.2. System Functional Requirements

- **SFR-1:** The system shall store and retrieve user data securely.
- **SFR-2:** The system shall provide basic administrative controls (e.g., user management, moderation actions).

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
