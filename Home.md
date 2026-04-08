
# 🗺️ StoryMap




Welcome to the official wiki of the **Local History Story Map** project.

An interactive platform for collecting, mapping, and sharing neighborhood histories and historical photographs - preserving disappearing community stories through technology.
<div align="center">
  <img src="https://github.com/user-attachments/assets/25a0df8a-3fe5-43a1-a7ca-45bc6fad5821" alt="Story Map Logo" width="600">
</div>

---
## 👥 Who Are We?

We are a group of Computer Engineering students at Boğaziçi University. We are developing a platform for sharing local histories for our course CmpE 354 - Software Engineering.

| Name | Email |
|------|-------|
| [Oğuz Semih Arık](https://github.com/bounswe/bounswe2026group4/wiki/Oguz-Semih-Arik) | oguz.arik@std.bogazici.edu.tr |
| [Ömer Faruk Çelik](https://github.com/bounswe/bounswe2026group4/wiki/Ömer-Faruk-Çelik) | omerfarukcelik0011@gmail.com |
| [Sezin Doğan](https://github.com/bounswe/bounswe2026group4/wiki/Sezin-Doğan) | sezin.dogan@std.bogazici.edu.tr |
| [Ahmet Çağdaş Girit](https://github.com/bounswe/bounswe2026group4/wiki/Ahmet-Çağdaş-Girit) | ahmetcagdasgirit@gmail.com |
| [Mert Eren Kaplan](https://github.com/bounswe/bounswe2026group4/wiki/Mert-Eren-Kaplan) | mertkaplan338@gmail.com |
| [Aysu Keskin](https://github.com/bounswe/bounswe2026group4/wiki/Aysu-Keskin) | aysukeskin00@gmail.com |
| [Kemal Mahmutoğulları](https://github.com/bounswe/bounswe2026group4/wiki/Kemal-Mahmutogullari) | kemal.mahmutogullari@gmail.com |
| [Osman Yusuf Tosun](https://github.com/bounswe/bounswe2026group4/wiki/OSMAN-YUSUF-TOSUN) | osyustos14@gmail.com |

---

## 📖  Project Description

StoryMap is a digital storytelling platform designed to preserve community memory.  
It enables users to collect, upload, map, and explore:

- 🎙️ Oral histories from local residents  
- 🖼️ Historical photographs  
- 📍 Location-based community stories  
- 🕰️ Timeline-based historical narratives  

The platform connects places with memories, ensuring that valuable neighborhood stories are not lost over time.

### Core Features (Planned)

- Interactive map-based story browsing  
- Timeline visualization of historical events  
- Media upload and management system  
- Tagging and metadata support  
- Search by location, date, or theme 

---

## 🧩 Team Structure & Roles

We organized our development responsibilities based on functional areas of the system. This structure helps us coordinate development efficiently and clearly distribute responsibilities.

### Backend Development
Responsible for server-side logic, data handling, API development, and database integration.

- **Aysu Keskin** _(primary responsibility)_
- **Ahmet Çağdaş Girit**
- **Kemal Mahmutoğulları** _(secondary responsibility)_

### Frontend Development - Mobile Team
Responsible for user interface, client-side interactions, visual components, and user experience.

- **Sezin Doğan** _(web)_
- **Ömer Faruk Çelik** _(web)_
- **Osman Yusuf Tosun** _(mobile)_
- **Mert Eren Kaplan** _(mobile)_
- **Oğuz Semih Arık** _(mobile)_

### DevOps
Responsible for deployment processes, development environment setup, and infrastructure support.

- **Kemal Mahmutoğulları** _(primary responsibility)_
- **Aysu Keskin** _(secondary responsibility)_

---

## 🚀 Planning

Here you can find everything we documented during the initial phases of our project: Requirement Elicitation and Design

- [Elicitation Questions](https://github.com/bounswe/bounswe2026group4/wiki/Elicitation-Questions-%E2%80%90-Local-History-Story-Map)
- [Requirements](https://github.com/bounswe/bounswe2026group4/wiki/Requirements)

### Team Conventions

- [Development Conventions](https://github.com/bounswe/bounswe2026group4/wiki/Development-Workflow-Documentation)
- [Test Plan](https://github.com/bounswe/bounswe2026group4/wiki/Test-Plan-&-Coverage)
- [Communication Plan](https://github.com/bounswe/bounswe2026group4/wiki/Communication-Plan)

### Customer Meetings
- [Customer Meeting with Kutay Eroğlu](https://github.com/bounswe/bounswe2026group4/wiki/Customer-Meeting-1)
- [Customer Meeting with Utkan Gezer](https://github.com/bounswe/bounswe2026group4/wiki/Customer-Meeting-2)

--- 
## Tech Stack

### Backend                                                                                                                                       
                                                                                                                                                
  - Language: Python 3.12                                                                                                                       
  - Framework: Django 4.2 + Django REST Framework 3.15                                                                                          
  - Database: MySQL 8.0                                                                                                                         
  - Testing: pytest, pytest-django, factory-boy                                                                                                 
                                                                                                                                                
  ### Frontend
                                                                                                                                                
  - Framework: React 19 (Vite 8)
  - Styling: Tailwind CSS 4 + shadcn/ui
  - Routing: React Router v7                                                                                                                    
  - Maps: Leaflet                                                                                                           
  - Testing: Vitest + React Testing Library                                                                                                     
  
  ### Mobile                                                                                                                                        
                  
  - Framework: React Native 0.81 via Expo 54
  - Language: TypeScript 5.9
  - Maps: react-native-maps                                                                                                                     
  - Testing: Jest + jest-expo + testing-library/react-native
  - Platforms: iOS, Android                                                                                                                     
                  
 ### Deployment & Infrastructure

  - Containers: Docker (multi-stage builds), Docker Compose (dev + prod configs)                                                                
  - Reverse Proxy / Static Serving: Nginx (Alpine)                                                                                                                         
  - CI/CD: GitHub Actions — runs pytest, ESLint + Vite build, Jest; auto-deploys to self-hosted server via SSH on successful CI

---

## Milestones

- [Project Plan](https://github.com/bounswe/bounswe2026group4/wiki/Milestones-Roadmap)

Here you can find our detailed implementation plans for our milestones:
- [Core Implementation Complete - Milestone Plan](https://github.com/bounswe/bounswe2026group4/wiki/Core-Implementation-Complete-Milestone)
- [MVP - Milestone Plan](https://github.com/bounswe/bounswe2026group4/wiki/MVP-Milestone-Planing)
- [MVP Demo Plan](https://github.com/bounswe/bounswe2026group4/wiki/MVP-Demo-Plan)
- [Final - Milestone Plan](https://github.com/bounswe/bounswe2026group4/wiki/Final-Milestone-Plan)

Here you can find the reviews and reports of our completed milestones:
- [Core Implementation Complete - Milestone Review](https://github.com/bounswe/bounswe2026group4/wiki/Milestone-Success-Report-%E2%80%90-Core-Implementation-Milestone)

--- 

### Scenarios

- [Scenario 1](https://github.com/bounswe/bounswe2026group4/wiki/Scenario:-Guest-User-Browsing-Boğaziçi-History-and-Registering-to-Comment)
- [Scenario 2](https://github.com/bounswe/bounswe2026group4/wiki/Scenario:-Preserving-the-Memory-of-Eski-%C3%87%C4%B1nar-Park%C4%B1-%E2%80%93-Ceyhan,-Adana)
- [Scenario 3](https://github.com/bounswe/bounswe2026group4/wiki/Scenario:-Guest-Student-Exploring-Earthquake-Stories)
- [Scenario 4](https://github.com/bounswe/bounswe2026group4/wiki/Scenario:-Cultural-Heritance-Preservation-From-Grandfather-to-Granddaughter)

### Use-Case Diagrams

- [Use Case Diagram](https://github.com/bounswe/bounswe2026group4/wiki/Use-Case-Diagram)
- [Use Case For Scenario 1](https://github.com/bounswe/bounswe2026group4/wiki/Use-Case-Diagram-for-Scenario-1)
- [Use Case For Scenario 2](https://github.com/bounswe/bounswe2026group4/wiki/Use-Case-Diagram-for-Scenario-2)
- [Use Case For Scenario 3](https://github.com/bounswe/bounswe2026group4/wiki/Use-Case-Diagram-for-Scenario-3)
- [Use Case For Scenario 4](https://github.com/bounswe/bounswe2026group4/wiki/Use-Case-Diagram-for-Scenario-4)

### Class Diagram

- [Class Diagram](https://github.com/bounswe/bounswe2026group4/wiki/Class-Diagram)

### Sequence Diagrams

- [Sequence Diagram](https://github.com/bounswe/bounswe2026group4/wiki/Sequence-Diagrams)

---

## 📅 Weekly Meetings

- [Weekly Meeting (16.02.2026)](Weekly-Meeting-1)
- [Weekly Meeting (23.02.2026)](Weekly-Meeting-2)
- [Weekly Meeting (02.03.2026)](Weekly-Meeting-3)
- [Weekly Meeting (10.03.2026)](Weekly-Meeting-4)
- [Weekly Meeting (15.03.2026)](Weekly-Meeting-5)
- [Weekly Meeting (17.03.2026)](Weekly-Meeting-6)
- [Weekly Meeting (25.03.2026)](Weekly-Meeting-7)
- [Weekly Meeting (30.03.2026)](Weekly-Meeting-8)
- [Weekly Meeting (02.04.2026)](https://github.com/bounswe/bounswe2026group4/wiki/MVP-Milestone-Planning-Meeting)
- [Weekly Meeting (07.04.2026)](https://github.com/bounswe/bounswe2026group4/wiki/Weekly-Meeting-9)

<details>
<summary>Backend Team Meetings</summary>

- [Backend Team Meeting 1 - 18.03.2026](https://github.com/bounswe/bounswe2026group4/wiki/Backend-Team-Meeting-1)
- [Backend Team Meeting 2 - 25.03.2026](https://github.com/bounswe/bounswe2026group4/wiki/Backend-Team-Meeting-2)

</details>

<details>
<summary>Mobile Team Meetings</summary>

- [Mobile Team Meeting 1 - 18.03.2026](https://github.com/bounswe/bounswe2026group4/wiki/Mobile-Team-Meeting-1)
- [Mobile Team Meeting 2 - 02.04.2026](https://github.com/bounswe/bounswe2026group4/wiki/Mobile-Team-Meeting-2)

</details>

<details>
<summary>Frontend Team Meetings</summary>

- [Frontend Team Meeting 1 - 18.03.2026](https://github.com/bounswe/bounswe2026group4/wiki/Frontend-Team-Meeting-1)
- [Frontend Team Meeting 2 - 25.03.2026](https://github.com/bounswe/bounswe2026group4/wiki/Frontend-Teem-Meeting-2)
- [Frontend Team Meeting 3 - 02.03.2026](https://github.com/bounswe/bounswe2026group4/wiki/Frontend-Team-Meeting-3)

</details>

---
## 💻 Lab Reports

- [Lab 1  Report (12.02.2026)](Lab-Report-1)
- [Lab 2  Report (19.02.2026)](Lab-Report-2)
- [Lab 3  Report (26.02.2026)](https://github.com/bounswe/bounswe2026group4/wiki/Lab-Report-3)
- [Lab 4  Report (05.03.2026)](https://github.com/bounswe/bounswe2026group4/wiki/Lab-Report-4)
- [Lab 5  Report (12.03.2026)](https://github.com/bounswe/bounswe2026group4/wiki/Lab-5-Report)
- [Lab 6  Report (26.03.2026)](https://github.com/bounswe/bounswe2026group4/wiki/Lab-Report-6)
- [Lab 7 Report (02.04.2026)](https://github.com/bounswe/bounswe2026group4/wiki/Lab-Report-7)


---

## Templates

Here we have some templates to make our contributions to the project easier
- [Personal Page Template](https://github.com/bounswe/bounswe2026group4/wiki/Personal-Page-Template)
- [Weekly Meeting Template](https://github.com/bounswe/bounswe2026group4/wiki/Meeting-Notes-Template)

---

## 🌍 Vision Statement

> "Every neighborhood has stories. We make sure they are not forgotten."

---

_Last updated: [04.04.2026]_
