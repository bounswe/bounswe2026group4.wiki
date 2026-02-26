
<img width="696" height="1033" alt="image" src="https://github.com/user-attachments/assets/65f02066-1c11-4b3d-afca-abe1aefc23fb" />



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
 