## Milestones Roadmap

---

# Milestone 1 — MVP (Core Platform)  
**Deadline:** 7 April  

The goal of this milestone is to build a **working core platform** where users can browse stories, create accounts, and submit stories. Interaction and moderation features will be implemented later.

## User Management

- User registration with email, username, and password  
- Email verification during registration  
- Login and logout functionality  
- Password reset and password change  
- Basic user profile page  
- Profile information editing (bio, location, profile photo, birth year)  
- Privacy settings for profile fields  

## Story Creation & Display

- Story submission functionality  
- Required fields:
  - Title
  - Narrative text
  - Location selection on map
  - Place name
  - Time information  
- Story editing for the story owner  

## Story Discovery

### Map View

- Map interface with zoom and pan  
- Display stories as pins on the map  
- Story preview when clicking a pin  
- Opening full story page from preview  

### Feed View

- Feed displaying stories in card format  
- Each card shows:
  - Title
  - Location
  - Time information
  - Short preview text  
- Sorting by most recent  

### Timeline View

- Timeline interface for browsing stories by time  
- Support for year, year range, or decade  
- Opening stories from timeline 

## Tags

- Selecting tags when creating stories  
- Maximum 3 tags per story  
- Basic tag validation  

## Basic Search & Filtering

- Search by title, tags, or location name  
- Filtering by:
  - Tag
  - Time information
  - Location  

## Infrastructure

- Initial database schema  
- Backend API for users and stories  
- Basic frontend layout for map, feed, and story pages  
- Secure password hashing and authentication  

---

# Milestone 2 — Final Release (Interaction, Moderation & Advanced Features)  
**Deadline:** 14 May  

This milestone focuses on **user interaction, moderation tools, notifications, and additional exploration features**.

## Story Interaction

- Like stories  
- Comment on stories  
- Save/bookmark stories  
- Remove like, comment, or bookmark  

## Reporting & Moderation

- Reporting stories and comments  
- Report reason selection  
- Admin review interface  
- Admin actions:
  - Remove stories
  - Remove comments
  - Ban users
  - Remove inappropriate tags  
- Report resolution tracking   

## Notifications

- Notifications for:
  - New likes
  - New comments
  - Moderation actions
  - Report resolution  
- Notification panel and unread indicators  

## Media Support

- Audio and video uploads for stories  
- Media playback on story pages  

## Gamification

- Points system for story contributions and engagement  
- Badge system for:
  - Registration
  - Story contributions
  - Points milestones  

## System Improvements

- Advanced search (including narrative text)  
- Combined filtering across map, feed, and timeline  
- Performance improvements  
- UI consistency and responsiveness improvements