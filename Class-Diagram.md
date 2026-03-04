![Mockup](https://github.com/user-attachments/assets/1ae18cf9-67ac-436f-b6cc-ef12d4dd2a4a)

Note: Diagram rendered using PlantUML via the PlantUML Integration plugin in IntelliJ IDEA.
<details>
<summary> code </summary>

```code

@startuml
skinparam style strictuml
skinparam classAttributeIconSize 0
skinparam class {
  BackgroundColor #FFF9E6
  BorderColor #CC8800
  ArrowColor #555555
  HeaderBackgroundColor #FFE599
}

title Local History Story Map - Class Diagram

' ─────────────────────────────────────────
' USER HIERARCHY
' ─────────────────────────────────────────

class User {
  -userId: String {id}
  -email: String
  -passwordHash: String
  -username: String
  -isUsernamePublic: Boolean
  -createdAt: Date
  -totalPoints: int
  +login(email: String, password: String): boolean
  +logout(): void
  +register(email: String, username: String, password: String): void
  +deleteAccount(): void
}

class UserProfile {
  -profilePhoto: String
  -location: String
  -birthDate: Date
  -bio: String
  -isLocationPublic: Boolean
  -isBirthDatePublic: Boolean
  -isPhotoPublic: Boolean
  +updateProfile(): void
  +getPublicProfile(): UserProfile
}

class Admin {
  -adminId: String {id}
  +reviewReport(reportId: String): void
  +removeContent(contentId: String, reason: String): void
  +banUser(userId: String): void
  +resolveReport(reportId: String, outcome: String): void
}

' ─────────────────────────────────────────
' STORY
' ─────────────────────────────────────────

class Story {
  -storyId: String {id}
  -title: String
  -narrativeText: String
  -submissionDate: Date
  -status: StoryStatus
  -likeCount: int
  -saveCount: int
  +publish(): void
  +remove(reason: String): void
  +edit(): void
  +getLikeCount(): int
}

enum StoryStatus {
  PUBLISHED
  REMOVED
}

class StoryLocation {
  -locationId: String {id}
  -latitude: float
  -longitude: float
  -placeName: String
  -region: String
  +getCoordinates(): String
}

class TimePeriod {
  -timePeriodId: String {id}
  -startYear: int
  -endYear: int
  -approximatePeriod: String
  +getDisplayLabel(): String
}

class Tag {
  -tagId: String {id}
  -name: String
  +validate(): boolean
}

' ─────────────────────────────────────────
' MEDIA
' ─────────────────────────────────────────

class MediaFile {
  -mediaId: String {id}
  -fileType: MediaType
  -fileSize: long
  -filePath: String
  -uploadedAt: Date
  +validate(): boolean
  +getMetadata(): String
}

enum MediaType {
  IMAGE
  AUDIO
  VIDEO
}

' ─────────────────────────────────────────
' INTERACTIONS
' ─────────────────────────────────────────

class Comment {
  -commentId: String {id}
  -text: String
  -createdAt: Date
  +create(): void
  +delete(): void
}

class Like {
  -likeId: String {id}
  -createdAt: Date
}

class SavedStory {
  -savedAt: Date
}

class Report {
  -reportId: String {id}
  -reason: ReportReason
  -description: String
  -createdAt: Date
  -status: ReportStatus
  -resolutionOutcome: String
  +submit(): void
  +resolve(outcome: String): void
}

enum ReportReason {
  SPAM
  FALSE_CONTENT
  HARASSMENT
  PRIVACY_VIOLATION
  EXPLICIT_MEDIA
  OTHER
}

enum ReportStatus {
  PENDING
  RESOLVED
}

' ─────────────────────────────────────────
' GAMIFICATION
' ─────────────────────────────────────────

class Badge {
  -badgeId: String {id}
  -name: String
  -description: String
  -awardedAt: Date
}

class Notification {
  -notificationId: String {id}
  -message: String
  -type: NotificationType
  -isRead: Boolean
  -createdAt: Date
  +markAsRead(): void
}

enum NotificationType {
  NEW_COMMENT
  NEW_LIKE
  MODERATION_ACTION
  STORY_REMOVED
  REPORT_RESOLVED
  BADGE_EARNED
}

' ─────────────────────────────────────────
' RELATIONSHIPS
' ─────────────────────────────────────────

' User ─ Profile (composition: profile deleted with user)
User *-- "1" UserProfile : has

' User submits stories (aggregation: stories anonymized, not deleted)
User "1" o-- "0..*" Story : submits

' Story structure
Story *-- "1" StoryLocation : located at
Story *-- "1" TimePeriod : covers
Story "1" *-- "0..6" Tag : tagged with
Story "1" *-- "0..*" MediaFile : contains

' Interactions
User "writes 1" -- "0..*" Comment
Story "1" *-- "0..*" Comment : has

User "1" -- "0..*" Like : gives
Story "1" -- "0..*" Like : receives

User "1" -- "0..*" SavedStory : creates
Story "1" -- "                        0..*" SavedStory : saved via

' Reporting
User "1" -- "0..*" Report : submits
Story "1" -- "0..*" Report : reported by
Comment "1" -- "0..*" Report : reported by

' Admin
Admin "1" -- "0..*" Report : reviews

' Gamification
User "1" -- "0..*" Badge : earns
User "1" -- "0..*" Notification : receives

' Enums
Story -- StoryStatus
MediaFile -- MediaType
Report -- ReportReason
Report -- ReportStatus
Notification -- NotificationType

@enduml


'''