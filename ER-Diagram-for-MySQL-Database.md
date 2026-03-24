# ER Diagram for MySQL Database

PlantUML IE (Information Engineering) ER diagram for the Local History Story Map MySQL database.
All 16 tables, fields, and relationships are derived directly from the Django models.

> Paste the script below into a [PlantUML renderer](https://www.plantuml.com/plantuml/uml/) to view the rendered diagram.

---

```plantuml
@startuml LocalHistoryStoryMap_ER

skinparam linetype ortho
skinparam defaultFontName Monospace
skinparam entity {
    BackgroundColor White
    BorderColor #444444
    FontColor Black
}

' ── Entities ──────────────────────────────────────────────────────────────────

entity "users" {
    * id : INT
    --
    * email : VARCHAR(254)
    * username : VARCHAR(150)
    * password : VARCHAR(128)
    * role : VARCHAR(20)
    * is_username_public : BOOLEAN
    * total_points : INT
    * is_active : BOOLEAN
    * is_email_verified : BOOLEAN
    * is_staff : BOOLEAN
    * date_joined : DATETIME
}

entity "user_profiles" {
    * id : INT
    --
    * user_id : INT <<FK>>
    profile_photo : VARCHAR(100)
    location : VARCHAR(255)
    birth_date : DATE
    bio : TEXT
    * is_location_public : BOOLEAN
    * is_birth_date_public : BOOLEAN
    * is_photo_public : BOOLEAN
}

entity "email_verification_codes" {
    * id : INT
    --
    * user_id : INT <<FK>>
    * code : VARCHAR(6)
    * created_at : DATETIME
    * expires_at : DATETIME
    * is_used : BOOLEAN
}

entity "stories" {
    * id : INT
    --
    author_id : INT <<FK, nullable>>
    * title : VARCHAR(255)
    * narrative_text : TEXT
    * status : VARCHAR(10)
    removal_reason : TEXT
    * latitude : DECIMAL(9,6)
    * longitude : DECIMAL(10,6)
    * place_name : VARCHAR(255)
    region : VARCHAR(255)
    * period_type : VARCHAR(6)
    * start_year : SMALLINT
    end_year : SMALLINT
    decade : SMALLINT
    * like_count : INT
    * save_count : INT
    * created_at : DATETIME
    * updated_at : DATETIME
}

entity "tags" {
    * id : INT
    --
    * name : VARCHAR(50)
    * is_predefined : BOOLEAN
    * story_count : INT UNSIGNED
}

entity "story_tags" {
    * id : INT
    --
    * story_id : INT <<FK>>
    * tag_id : INT <<FK>>
}

entity "media_items" {
    * id : INT
    --
    * story_id : INT <<FK>>
    * file : VARCHAR(100)
    * media_type : VARCHAR(5)
    * file_size : INT UNSIGNED
    * original_filename : VARCHAR(255)
    * order : SMALLINT UNSIGNED
    * uploaded_at : DATETIME
}

entity "comments" {
    * id : INT
    --
    * story_id : INT <<FK>>
    author_id : INT <<FK, nullable>>
    * text : TEXT
    * is_anonymized : BOOLEAN
    * created_at : DATETIME
    * updated_at : DATETIME
}

entity "likes" {
    * id : INT
    --
    * user_id : INT <<FK>>
    * story_id : INT <<FK>>
    * created_at : DATETIME
}

entity "saved_stories" {
    * id : INT
    --
    * user_id : INT <<FK>>
    * story_id : INT <<FK>>
    * saved_at : DATETIME
}

entity "reports" {
    * id : INT
    --
    reporter_id : INT <<FK, nullable>>
    story_id : INT <<FK, nullable>>
    comment_id : INT <<FK, nullable>>
    * reason : VARCHAR(20)
    description : TEXT
    * status : VARCHAR(10)
    resolution_outcome : TEXT
    * created_at : DATETIME
    resolved_at : DATETIME
}

entity "notifications" {
    * id : INT
    --
    * recipient_id : INT <<FK>>
    actor_id : INT <<FK, nullable>>
    * notification_type : VARCHAR(20)
    * message : TEXT
    story_id : INT <<FK, nullable>>
    comment_id : INT <<FK, nullable>>
    * is_read : BOOLEAN
    * created_at : DATETIME
}

entity "notification_preferences" {
    * id : INT
    --
    * user_id : INT <<FK>>
    * notification_type : VARCHAR(20)
    * is_enabled : BOOLEAN
}

entity "badges" {
    * id : INT
    --
    * name : VARCHAR(100)
    * description : TEXT
    * criteria_type : VARCHAR(20)
    * criteria_threshold : INT UNSIGNED
}

entity "user_badges" {
    * id : INT
    --
    * user_id : INT <<FK>>
    * badge_id : INT <<FK>>
    * awarded_at : DATETIME
}

entity "point_transactions" {
    * id : INT
    --
    * user_id : INT <<FK>>
    * amount : SMALLINT
    * event_type : VARCHAR(30)
    story_id : INT <<FK, nullable>>
    * created_at : DATETIME
}

' ── Relationships ──────────────────────────────────────────────────────────────
' Notation: || = exactly one, |o = zero or one, o{ = zero or many, |{ = one or many
' |o on the "one" side indicates a nullable FK (SET_NULL or optional association).

' users <-> user_profiles: strict 1:1, CASCADE
users ||--|| user_profiles

' users -> email_verification_codes: 1:N, CASCADE
users ||--o{ email_verification_codes

' users -> stories: author is SET_NULL on delete, so story.author_id can be NULL
users |o--o{ stories

' stories -> story_tags / tags -> story_tags: M:N through-table
stories ||--o{ story_tags
tags ||--o{ story_tags

' stories -> media_items: 1:N, CASCADE
stories ||--o{ media_items

' stories -> comments: 1:N, CASCADE
stories ||--o{ comments

' users -> comments: author is SET_NULL on delete (anonymization)
users |o--o{ comments

' users/stories -> likes: M:N junction table, both FKs CASCADE
users ||--o{ likes
stories ||--o{ likes

' users/stories -> saved_stories: M:N junction table, both FKs CASCADE
users ||--o{ saved_stories
stories ||--o{ saved_stories

' users -> reports: reporter is SET_NULL on delete
users |o--o{ reports

' stories -> reports: nullable FK (report may target a comment, not a story)
stories |o--o{ reports

' comments -> reports: nullable FK (report may target a story, not a comment)
comments |o--o{ reports

' users -> notifications (recipient): CASCADE — inbox disappears with user
users ||--o{ notifications : "receives"

' users -> notifications (actor): SET_NULL — notification survives actor deletion
users |o--o{ notifications : "triggers"

' stories -> notifications: SET_NULL — notification survives story deletion
stories |o--o{ notifications

' comments -> notifications: SET_NULL — notification survives comment deletion
comments |o--o{ notifications

' users -> notification_preferences: 1:N, CASCADE
users ||--o{ notification_preferences

' users/badges -> user_badges: M:N junction table, both FKs CASCADE
users ||--o{ user_badges
badges ||--o{ user_badges

' users -> point_transactions: 1:N, CASCADE
users ||--o{ point_transactions

' stories -> point_transactions: SET_NULL — history survives story deletion
stories |o--o{ point_transactions

@enduml
```

---

## Relationship Summary

| Table | FK Column | References | On Delete |
|---|---|---|---|
| `user_profiles` | `user_id` | `users` | CASCADE |
| `email_verification_codes` | `user_id` | `users` | CASCADE |
| `stories` | `author_id` | `users` | SET_NULL |
| `story_tags` | `story_id` | `stories` | CASCADE |
| `story_tags` | `tag_id` | `tags` | CASCADE |
| `media_items` | `story_id` | `stories` | CASCADE |
| `comments` | `story_id` | `stories` | CASCADE |
| `comments` | `author_id` | `users` | SET_NULL |
| `likes` | `user_id` | `users` | CASCADE |
| `likes` | `story_id` | `stories` | CASCADE |
| `saved_stories` | `user_id` | `users` | CASCADE |
| `saved_stories` | `story_id` | `stories` | CASCADE |
| `reports` | `reporter_id` | `users` | SET_NULL |
| `reports` | `story_id` | `stories` | CASCADE |
| `reports` | `comment_id` | `comments` | CASCADE |
| `notifications` | `recipient_id` | `users` | CASCADE |
| `notifications` | `actor_id` | `users` | SET_NULL |
| `notifications` | `story_id` | `stories` | SET_NULL |
| `notifications` | `comment_id` | `comments` | SET_NULL |
| `notification_preferences` | `user_id` | `users` | CASCADE |
| `user_badges` | `user_id` | `users` | CASCADE |
| `user_badges` | `badge_id` | `badges` | CASCADE |
| `point_transactions` | `user_id` | `users` | CASCADE |
| `point_transactions` | `story_id` | `stories` | SET_NULL |

## Design Notes

- **SET_NULL vs CASCADE**: `SET_NULL` is used where content should survive the deletion of a referenced entity (e.g. stories survive author deletion — anonymization per req. 1.1.2.11). `CASCADE` is used where the dependent record has no meaning without its parent (e.g. likes, saves, badges).
- **Nullable FKs on `reports`**: `story_id` and `comment_id` are both nullable because a report targets *either* a story or a comment, never both. Plain `UniqueConstraint` (not partial) is used because MySQL does not support partial unique indexes — MySQL allows multiple NULLs in a unique index, so there are no false collisions.
- **Denormalized counters**: `stories.like_count` and `stories.save_count` are kept in sync via Django `post_save`/`post_delete` signals using `F()` expressions for atomic DB-level updates.
- **Hybrid points**: `users.total_points` is a cached aggregate for O(1) reads; `point_transactions` is the immutable audit log. Both are updated together inside `transaction.atomic()`.
