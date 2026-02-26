@startuml
left to right direction

actor "Guest User" as Guest
actor "Registered User" as Registered

Registered --|> Guest

rectangle "Local History Story Map System" {

  (Sign Up) as UC1
  (Verify Email) as UC2
  (Log In) as UC3

  (Search Location) as UC4
  (Select Location) as UC5

  (Browse Stories) as UC6
  (Search Story by Storyteller Name) as UC7

  (Add New Story) as UC8
  (Upload Media) as UC9
  (Upload Text) as UC10
  (Associate Story with Location) as UC11
  (View stories) as UC12
  (Save story) as UC13
  (Add title) as UC14
  (Add other metadata) as UC15 
}

' Guest capabilities
Guest --> UC4
Guest --> UC6
Guest --> UC7
Guest --> UC1
UC4 --> UC5 : <<include>>
UC5 --> UC12 : <<include>>

' Registered user additional capabilities

Registered --> UC3
Registered --> UC8


UC1 --> UC2 : <<include>>
UC6 --> UC12 : <<include>>
UC8 --> UC9 : <<include>>
UC8 --> UC10 : <<include>>
UC8 --> UC11 : <<include>>
UC8 --> UC13 : <<include>>
UC8 --> UC14 : <<include>>
UC8 --> UC15 : <<include>>
@enduml