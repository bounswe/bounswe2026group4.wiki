# ER Diagram for MySQL Database

 ER diagram for the Local History Story Map MySQL database.
All 16 tables, fields, and relationships are derived directly from the Django models.
![alt](https://www.plantuml.com/plantuml/png/tLPVJnmt47_VJp4w7WfLkDu3gU0AAEJOeoX0Aw3DuyciXpiBhxto-Y0qHCg7o2VC9wd7wrjyc8rqWfVMMLt4UERd-JFZdz_LbXaxBoMSw8B9tqLjjRc_e9zJLatoyoohRuIgc64bSBncSsd7MjapLYASQgNhYXKOwIZDiSOAjjv6GiFK3Gb_ZOMehB3ty3a3jzwpucPgz5pnaPRQmCUPiDZiQCFHDDArBR-ydBnefE-bCyw-HD2L4x0fTc2lZT_IlnHznwyM_SBUItGQaZlmR87PEvZR6VbUC2kqwi5QlZtU6X-6mq9KlNcDfku58QsVGN3OtVtpm_w-btr9r2ULqTT2OhTPM9kRqRQtz3hZvw6nP49ERj68w-3pfD3yDKw9ipBIogAoBXtZyNWxttwI3cehiTAPpALPjsU-WOlySdBsryd9ip5QDbqXsRx79sIpKWwyMPo4TiT1_R049NB19i9Y-R8JqxGVAuk65LJLkcd5moJtXIvBLFRbHwzS5YbkNjXdtVwaLMMto2TfextYeMd-JpL7ixW8AFT9zWrMsgoK_CO2EvDCAtQDDDHSIdObCT88PKzrdWtaJDlsVgWfba6-dLngAbPQASK62r699NT61nUZWyCyxgt2wbMYJZMIgDC6xGneKXcyHeEgUEsxyOYLT4hS9kEdRNB5-1HN9Op4w0Mzxh5-E62L5YwnrZ1LXnldvITtbZHEv4_m_TjNzy4vogRtPgAgIVWV_Ln49q8XrFw5KMXrYuhY6heDWEzVlxaFeDPIS92a27kBSG5OBsP2SZ3w3ZXAjCZXReOAAcOS2eXw8TxmQFq-06Vr30FKNflY6AcUcrjnY_LlCFxW79BpKa6D5gm6KdLG3cp431UAIUg6zUCSbBQ-71kDtmyF0FY95LRUWrO89D80_w3He0s9l9h-_2WhcRedDISYYo2XYY-_iZB_d78dR6wwKvOUIz6MG-vwx11aUA840-zTl-zi0cM0NqFeDHJNorfvm7vyDcJqGzhfLc8LSJyv4H5sghjWwiJ5nSPJ5rkz0424cy9wQQ8RysLg4-zwnn-PBl4kK5oRm41WSGexD7tUm38pHTlBsYWxjCD-g--yMg8jeB6v_FW7r5WnmoowPgxXskWIlCjlgBFrt6nII_2cQQS6KOLHWxrbdbeFCxS17jdEqEEuSTDmde_oux_p2o-DQSIZ6kJGZjtU8x7HMb_CtqQAUdb-V7IKd-U72MnIldZJoTS6WvsTmO3IrCRm640lgTbJyz5eC6ZClREHbsaLbsn3PPJ5JxQPWxIGtGP1C-taBcQceiTycXX6n9Wr_psxbzYbx9R4dQgaiKTiTO9JL9p--jzycMnYkjBMwXACcCvivlAp5_CPUC4fCYNK53hN0nasanSehzrPaDqG6ePgUKxOMU2vO1v6hD_l1zEMtOR4PFJaHVx6KzmDLZO-UPSk0pCCWxCVNGIxl_YjVTAABuGXw3jL9wEP83Qpj6-G1_zQGDBoy-NHhClV54ajWNI8g7YJxInxvtxdfVmN)

> Paste the script below into a [PlantUML renderer](https://www.plantuml.com/plantuml/uml/) to view the rendered diagram.

---

```plantuml
@startuml LocalHistoryStoryMap_ER

skinparam defaultFontName Monospace
skinparam nodesep 45
skinparam ranksep 65
skinparam entity {
    BackgroundColor White
    BorderColor #444444
    FontColor Black
}
skinparam package {
    BackgroundColor #F5F5F5
    BorderColor #999999
    FontStyle Bold
}

package "Authentication" #E8F4FD {
    entity "users" {
        * id <<PK>>
    }
    entity "user_profiles" {
        * id <<PK>>
        --
        * user_id <<FK>>
    }
    entity "email_verification_codes" {
        * id <<PK>>
        --
        * user_id <<FK>>
    }
}

package "Content" #FFF8E8 {
    entity "stories" {
        * id <<PK>>
        --
        author_id <<FK, SET_NULL>>
    }
    entity "tags" {
        * id <<PK>>
    }
    entity "story_tags" {
        * id <<PK>>
        --
        * story_id <<FK>>
        * tag_id <<FK>>
    }
    entity "media_items" {
        * id <<PK>>
        --
        * story_id <<FK>>
    }
}

package "Interactions" #E8FDE8 {
    entity "comments" {
        * id <<PK>>
        --
        * story_id <<FK>>
        author_id <<FK, SET_NULL>>
    }
    entity "likes" {
        * id <<PK>>
        --
        * user_id <<FK>>
        * story_id <<FK>>
    }
    entity "saved_stories" {
        * id <<PK>>
        --
        * user_id <<FK>>
        * story_id <<FK>>
    }
}

package "Moderation" #FDE8E8 {
    entity "reports" {
        * id <<PK>>
        --
        reporter_id <<FK, SET_NULL>>
        story_id <<FK, nullable>>
        comment_id <<FK, nullable>>
    }
}

package "Notifications" #F0E8FD {
    entity "notifications" {
        * id <<PK>>
        --
        * recipient_id <<FK, CASCADE>>
        actor_id <<FK, SET_NULL>>
        story_id <<FK, SET_NULL>>
        comment_id <<FK, SET_NULL>>
    }
    entity "notification_preferences" {
        * id <<PK>>
        --
        * user_id <<FK>>
    }
}

package "Gamification" #FDE8F8 {
    entity "badges" {
        * id <<PK>>
    }
    entity "user_badges" {
        * id <<PK>>
        --
        * user_id <<FK>>
        * badge_id <<FK>>
    }
    entity "point_transactions" {
        * id <<PK>>
        --
        * user_id <<FK>>
        story_id <<FK, SET_NULL>>
    }
}

' ── Relationships ──────────────────────────────────────────────────────────────
' Line style convention:
'   ——  solid line  = CASCADE  (child row deleted when parent is deleted)
'   ..  dashed line = SET_NULL (child row survives; FK column set to NULL)
'
' Cardinality (IE notation):
'   ||  exactly one    |o  zero or one
'   o{  zero or many   |{  one or many

' Authentication
users ||--|| user_profiles
users ||--o{ email_verification_codes

' Content
users    |o..o{ stories      : "author"
stories  ||--o{ story_tags
tags     ||--o{ story_tags
stories  ||--o{ media_items

' Interactions
stories  ||--o{ comments
users    |o..o{ comments     : "author"
users    ||--o{ likes
stories  ||--o{ likes
users    ||--o{ saved_stories
stories  ||--o{ saved_stories

' Moderation
users    |o..o{ reports      : "reporter"
stories  |o..o{ reports      : "story target"
comments |o..o{ reports      : "comment target"

' Notifications — TWO separate FKs from users, colour-coded:
'   green solid  = recipient_id (CASCADE)  — the user who RECEIVES the notification
'   red   dashed = actor_id     (SET_NULL) — the user who TRIGGERED the notification
users    ||--o{ notifications  #009900 : "recipient (CASCADE)"
users    |o..o{ notifications  #CC0000 : "actor (SET_NULL)"
stories  |o..o{ notifications  : "context story"
comments |o..o{ notifications  : "context comment"
users    ||--o{ notification_preferences

' Gamification
users    ||--o{ user_badges
badges   ||--o{ user_badges
users    ||--o{ point_transactions
stories  |o..o{ point_transactions : "context story"

' ── Legend ────────────────────────────────────────────────────────────────────
legend bottom right
  |= Line style    |= Meaning                          |
  | solid ——        | CASCADE: child deleted with parent |
  | dashed ...      | SET_NULL: FK nulled, row kept      |
  | <color:#009900>green solid</color>  | recipient_id: owns the notification   |
  | <color:#CC0000>red dashed</color>   | actor_id: triggered the notification  |
endlegend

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
