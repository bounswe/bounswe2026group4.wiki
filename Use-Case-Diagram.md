
<img width="975" height="2115" alt="image" src="https://github.com/user-attachments/assets/3ac8631b-13db-47d0-a9b0-c0194bfc4af4" />




Not
<details>
<summary> code </summary>

```code

@startuml
left to right direction
skinparam packageStyle rectangle

actor "Unregistered User\n(Guest)" as Guest
actor "Registered User" as RegUser
actor "Admin" as Admin

rectangle "Local History Story Map" {

  ' --- Guest Use Cases ---
  usecase "View Stories\non Map" as UC1
  usecase "View Stories\nin Feed" as UC2
  usecase "Search Stories" as UC3
  usecase "Filter Stories" as UC4
  usecase "Open & Read\nFull Story" as UC5
  usecase "View Story\nMetadata" as UC6
  usecase "View/Play\nMultimedia Content" as UC7
  usecase "Register /\nCreate Account" as UC8

  ' --- Registered User Use Cases ---
  usecase "Login / Logout" as UC9
  usecase "Submit Story" as UC10
  usecase "Edit Own Story" as UC11
  usecase "Like Story" as UC12
  usecase "Comment on Story" as UC13
  usecase "Save Story" as UC14
  usecase "Report Story\nor Comment" as UC15
  usecase "Manage Profile\n& Privacy Settings" as UC16
  usecase "Delete Account" as UC17

  ' --- Admin Use Cases ---
  usecase "Review Reports" as UC18
  usecase "Remove Story /\nComment" as UC19
  usecase "Ban User" as UC20
  usecase "Manage Moderation\nRules" as UC21

  ' --- Include / Extend ---
  UC5 ..> UC6 : <<include>>
  UC5 ..> UC7 : <<include>>
  UC2 ..> UC3 : <<extend>>
  UC2 ..> UC4 : <<extend>>
  UC1 ..> UC3 : <<extend>>
  UC1 ..> UC4 : <<extend>>
  UC10 ..> UC9 : <<include>>
  UC15 ..> UC9 : <<include>>
}

' --- Guest associations ---
Guest --> UC1
Guest --> UC2
Guest --> UC3
Guest --> UC4
Guest --> UC5
Guest --> UC8

' --- Registered User inherits Guest ---
RegUser --|> Guest
RegUser --> UC9
RegUser --> UC10
RegUser --> UC11
RegUser --> UC12
RegUser --> UC13
RegUser --> UC14
RegUser --> UC15
RegUser --> UC16
RegUser --> UC17

' --- Admin associations ---
Admin --> UC18
Admin --> UC19
Admin --> UC20
Admin --> UC21

@enduml

```

</details>
 





yenisi:

<details>
<summary> new code </summary>


@startuml
skinparam backgroundColor white
skinparam actorStyle awesome
skinparam usecaseBackgroundColor white
skinparam usecaseBorderColor black
skinparam arrowColor black
skinparam actorBorderColor black
skinparam rectangleBorderColor black
skinparam defaultFontSize 11

left to right direction

actor "Guest User\n(Unregistered)" as Guest
actor "Registered User" as RegUser
actor "Admin" as Admin

rectangle "Local History Story Map Platform" {

    ' ===== Map & Browsing =====
    usecase "View Interactive\nMap" as UC_ViewMap
    usecase "Search Location\non Map" as UC_Search
    usecase "Zoom to\nNeighborhood" as UC_Zoom
    usecase "Click Pin\non Map" as UC_ClickPin
    usecase "View Story\nPreview" as UC_Preview

    usecase "Select Location" as UC_SelectLoc

    ' ===== Story Feed =====
    usecase "View Story\nFeed" as UC_Feed
    usecase "Scroll/Paginate\nFeed" as UC_Scroll
    usecase "Search Story by\nStoryteller Name" as UC_SearchStoryteller

    ' ===== Story Viewing =====
    usecase "Open & Read\nFull Story" as UC_OpenStory
    usecase "Read Full Story\nNarrative" as UC_Narrative
    usecase "View Story\nMetadata" as UC_Metadata
    usecase "View/Play\nMultimedia Content" as UC_Multimedia
    usecase "Notice Other Story\nat Same Location" as UC_Notice

    ' ===== Account =====
    usecase "Register Account" as UC_Register
    usecase "Enter Email &\nCredentials" as UC_Credentials
    usecase "Verify Email\n(6-digit code)" as UC_VerifyEmail
    usecase "Validate Password\nCriteria" as UC_ValidatePass
    usecase "Validate Unique\nEmail" as UC_ValidateEmail
    usecase "Validate Unique\nUsername" as UC_ValidateUser
    usecase "Log In" as UC_Login

    ' ===== Story Creation =====
    usecase "Mark Location\non Map" as UC_MarkLoc
    usecase "Add New Story" as UC_AddStory
    usecase "Open Story\nForm" as UC_OpenForm
    usecase "Submit Story" as UC_Submit
    usecase "Provide Title" as UC_Title
    usecase "Select Time\nRange" as UC_Time
    usecase "Write Description\n(200+ chars)" as UC_Desc
    usecase "Upload Photos\n(JPEG)" as UC_Photos
    usecase "Upload Video\n(MP4)" as UC_Video
    usecase "Validate Required\nFields" as UC_Validate
    usecase "Verify File\nSizes" as UC_FileSize
    usecase "Display Upload\nProgress" as UC_Progress
    usecase "Add Other\nMetadata" as UC_OtherMeta
    usecase "Save Story" as UC_SaveStory
    usecase "Publish Story" as UC_Publish
    usecase "Show Story Pin\non Map" as UC_ShowPin

    ' ===== Social Interaction =====
    usecase "Comment on\nStory" as UC_Comment
    usecase "Display Comment\nTimestamp" as UC_Timestamp
    usecase "Like Story" as UC_Like
    usecase "Bookmark Story" as UC_Bookmark
    usecase "Report Story\nor Comment" as UC_Report

    ' ===== Admin / Moderation =====
    usecase "Review Reported\nStories" as UC_ReviewStories
    usecase "Remove Story" as UC_RemoveStory
    usecase "Remove Inappropriate\nComments" as UC_RemoveComment
    usecase "Ban User" as UC_BanUser
    usecase "Review & Remove\nInappropriate Tags" as UC_ReviewTags
    usecase "View Reports &\nComplaints" as UC_ViewReports
    usecase "Mark Report\nResolution" as UC_MarkResolution
    usecase "Manage Moderation\nRules & Policies" as UC_ManagePolicies

}

' ===== Guest Associations =====
Guest --> UC_ViewMap
Guest --> UC_Search
Guest --> UC_Feed
Guest --> UC_OpenStory
Guest --> UC_SearchStoryteller
Guest --> UC_Register

' ===== Registered User Associations =====
RegUser --> UC_Login
RegUser --> UC_MarkLoc
RegUser --> UC_AddStory
RegUser --> UC_Comment
RegUser --> UC_Like
RegUser --> UC_Bookmark
RegUser --> UC_Report

' ===== Admin Associations =====
Admin --> UC_ReviewStories
Admin --> UC_RemoveStory
Admin --> UC_RemoveComment
Admin --> UC_BanUser
Admin --> UC_ReviewTags
Admin --> UC_ViewReports
Admin --> UC_ManagePolicies

' ===== Inheritance =====
Guest <|-- RegUser

' ===== Map & Browsing Relationships =====
UC_Search ..> UC_ViewMap : <<include>>
UC_Search ..> UC_Zoom : <<include>>
UC_Search ..> UC_SelectLoc : <<include>>
UC_SelectLoc ..> UC_OpenStory : <<include>>
UC_ViewMap <.. UC_ClickPin : <<extend>>
UC_ClickPin <.. UC_Preview : <<extend>>

' ===== Feed Relationships =====
UC_Feed ..> UC_Scroll : <<include>>
UC_Feed <.. UC_Preview : <<extend>>
UC_SearchStoryteller ..> UC_OpenStory : <<include>>

' ===== Story Viewing Relationships =====
UC_Preview <.. UC_OpenStory : <<extend>>
UC_OpenStory ..> UC_Narrative : <<include>>
UC_OpenStory ..> UC_Metadata : <<include>>
UC_OpenStory ..> UC_Multimedia : <<include>>
UC_OpenStory <.. UC_Notice : <<extend>>

' ===== Registration Relationships =====
UC_Register ..> UC_Credentials : <<include>>
UC_Register ..> UC_VerifyEmail : <<include>>
UC_Register ..> UC_ValidatePass : <<include>>
UC_Register ..> UC_ValidateEmail : <<include>>
UC_Register ..> UC_ValidateUser : <<include>>

' ===== Preconditions =====
UC_AddStory ..> UC_Login : <<include>>
UC_Comment ..> UC_Login : <<include>>

' ===== Story Creation Relationships =====
UC_AddStory ..> UC_OpenForm : <<include>>
UC_AddStory ..> UC_Submit : <<include>>
UC_AddStory ..> UC_MarkLoc : <<include>>
UC_Submit ..> UC_Title : <<include>>
UC_Submit ..> UC_Time : <<include>>
UC_Submit ..> UC_Desc : <<include>>
UC_Submit ..> UC_Photos : <<include>>
UC_Submit ..> UC_Video : <<include>>
UC_Submit ..> UC_OtherMeta : <<include>>
UC_Submit ..> UC_Validate : <<include>>
UC_Submit ..> UC_FileSize : <<include>>
UC_Submit ..> UC_Progress : <<include>>
UC_Submit ..> UC_SaveStory : <<include>>
UC_Submit ..> UC_Publish : <<include>>
UC_Publish ..> UC_ShowPin : <<include>>

' ===== Comment Relationships =====
UC_Comment ..> UC_Timestamp : <<include>>

' ===== Moderation Relationships =====
UC_ReviewStories ..> UC_ViewReports : <<include>>
UC_ReviewStories <.. UC_RemoveStory : <<extend>>
UC_ReviewStories <.. UC_BanUser : <<extend>>
UC_ReviewStories ..> UC_MarkResolution : <<include>>

@enduml
</details>
