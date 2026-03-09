This is the Use Case Diagram for [Scenario 4: Cultural Heritance Preservation From Grandfather to Granddaughter](https://github.com/bounswe/bounswe2026group4/wiki/Scenario:-Cultural-Heritance-Preservation-From-Grandfather-to-Granddaughter).  

It is prepared by sub-group 1, @sezindogan and @AHMET-CAGDAS-GIRIT.  

We assumed that the second reader that was only browsing was a guest user.   

<img width="1269" height="743" alt="use_case" src="https://github.com/user-attachments/assets/7f7663f9-b44e-49a1-80c3-62fe2f8886bf" />


<details>
<summary>Code</summary>

```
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
  (Associate Story with Location and Time) as UC11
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
UC4 <-- UC5 : <<extend>>
UC5 <-- UC12 : <<extend>>
UC7 <-- UC6 : <<extend>>

' Registered user additional capabilities

Registered --> UC3
Registered --> UC8


UC1 --> UC2 : <<include>>
UC6 <-- UC12 : <<extend>>
UC8 <-- UC9 : <<extend>>
UC8 --> UC10 : <<include>>
UC8 --> UC11 : <<include>>
UC8 --> UC13 : <<include>>
UC8 --> UC14 : <<include>>
UC8 <-- UC15 : <<extend>>
@enduml
```