
<img width="401" height="467" alt="image" src="https://github.com/user-attachments/assets/1b9b08ec-5187-49c2-abe3-f0a180738a14" />


title  Searching a story in feed
    actor User
    participant Feed
    participant Story
    database Database

    User->>Feed: Keywords
    Feed->>Story: search request
    Story->>Database: stories
    Database-->>Story: stories
    Story-->>Feed: story
    Feed-->>User: story