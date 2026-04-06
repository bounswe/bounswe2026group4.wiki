This is the sequence diagram for commenting on a story and removing one's comment from a story.
Note that the sequence diagram for liking a story and removing. one's like from a story would be a simpler version of this.

<img width="733" height="820" alt="seq_diag" src="https://github.com/user-attachments/assets/31ef76ee-eca3-4daa-91e9-4cb0c59c1273" />

<details>
<summary>Code</summary>

```
@startuml
title Sequence Diagram — Comment on Story / Remove Own Comment
actor "u:User" as User
participant ":StoryUI" as StoryUI
participant "c:Comment" as Comment
participant "s:Story" as Story
participant "n:Notification" as Notification
database "db:Database" as Database

== Comment on Story ==

User -> StoryUI : write comment text\nclick "Post Comment"
StoryUI -> Comment : createComment(storyId, userId, text)
Comment -> Comment : validateComment(text)
Comment --> Comment : validationResult

alt "invalid comment"
    Comment --> StoryUI : showError("Invalid comment")
else "valid comment"
    Comment -> Story : verifyStoryExists(storyId)
    Story -> Database : queryStory(storyId)
    Database --> Story : storyResult
    alt "story not found"
        Story --> Comment : storyNotFound
        Comment --> StoryUI : showError("Story not found")
    else "story exists"
        Story --> Comment : storyValid
        Comment -> Database : insertComment(storyId, userId, text)
        Database --> Comment : commentId
        Comment -> Story : updateCommentCount(storyId)
        Story -> Database : incrementCommentCount(storyId)
        Database --> Story : OK
        Story --> Comment : OK
        Comment -> Notification : notifyStoryOwner(commentId)
        Notification --> Comment : OK
        Comment --> StoryUI : displayNewComment(commentId)
    end
end

== Remove Own Comment ==

User -> StoryUI : click "Delete Comment"
StoryUI -> Comment : deleteComment(commentId, userId)
Comment -> Database : getComment(commentId)
Database --> Comment : commentRecord

alt "user not owner"
    Comment --> StoryUI : showError("Not authorized")
else "user is owner"
    Comment -> Database : deleteComment(commentId)
    Database --> Comment : OK
    Comment -> Story : updateCommentCount(storyId)
    Story -> Database : decrementCommentCount(storyId)
    Database --> Story : OK
    Story --> Comment : OK
    Comment --> StoryUI : removeCommentFromUI(commentId)
end
@enduml
```
