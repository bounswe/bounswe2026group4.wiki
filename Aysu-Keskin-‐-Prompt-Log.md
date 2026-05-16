# Aysu Keskin — Representative AI Prompt Log

This page includes representative examples of the prompts I used during the Final Milestone. These are not an exhaustive transcript of every AI interaction. Instead, they reflect the kinds of questions I asked while brainstorming implementation ideas, checking edge cases, reviewing pull requests, improving documentation, and polishing report/demo materials.

I used AI tools such as Claude Code, Claude Web, and ChatGPT Web as support tools. The final implementation decisions, code changes, testing, pull request preparation, reviews, and project-specific corrections were still handled and verified by me.

---

## 1. Backend Implementation and Feature Planning

```text
I am working on a Django REST Framework backend feature for our Local History Story Map project. I want to keep the view thin and move business logic into the service layer. Can you help me think through where validation, permissions, service logic, and response serialization should belong?
````

```text
I am adding a new endpoint to an existing DRF app. Before implementing it, I want to brainstorm possible edge cases, permission issues, validation failures, and test scenarios that I might miss.
```

```text
I changed an API response field and I want to make sure it does not break frontend expectations. Can you help me compare whether this field belongs in the feed serializer, detail serializer, or timeline serializer?
```

---

## 2. Story Discovery, Map, Timeline, and Filtering

```text
Our story search endpoint should support text search together with feed-style filters such as year, location, and tags. Can you help me think through how these filters should interact and what edge cases I should test?
```

```text
I need to refactor a story map endpoint into a GeoJSON FeatureCollection. Can you help me check what the response shape should look like, especially coordinate ordering and where story metadata should be placed?
```

```text
I am adding current-location radius filtering with latitude, longitude, and radius_km. I want to brainstorm validation rules, possible invalid parameter combinations, and whether bounding-box prefiltering plus haversine distance makes sense.
```

```text
Our timeline endpoint handles different historical time types such as exact year, approximate year, decade, year range, and exact date. Can you help me reason about how sorting and filtering should work consistently across these time types?
```

---

## 3. Profile, Privacy, Comments, and Account Management

```text
Users can make their username private, but comments currently expose author_username. Can you help me reason about what the API should return for public users, private users, and anonymous comments?
```

```text
I am adding first name, last name, and name visibility fields to profiles. I want to make sure owners can see their own data while public profile responses still respect privacy settings.
```

```text
I am implementing profile photo upload and deletion. Can you help me think through file validation, MIME type checks, size limits, visibility behavior, and which tests are important?
```

```text
I need to implement account deletion. Can you help me think through the difference between soft delete and hard delete, what data should be cleaned up, and what security checks should be included?
```

```text
The frontend needs to know whether the current user owns a comment even when usernames are hidden. Can you help me reason about adding an is_own_comment field without leaking private identity information?
```

---

## 4. Tags and Story-Tag Integration

```text
I am implementing tag endpoints for listing, creating, filtering, and deleting tags. Can you help me brainstorm validation rules, idempotent creation behavior, and possible edge cases?
```

```text
Stories can have tags during create and update. I want to enforce a maximum of three tags and reject duplicates or nonexistent tags. Can you help me think through serializer validation and service-layer behavior?
```

```text
I need multiple tag filtering where a story must contain all selected tags. Can you help me reason about AND semantics, duplicate results, case-insensitive matching, and tests for feed, map, and search endpoints?
```

```text
I want story feed/search responses to include tag objects directly. Can you help me think through how to avoid N+1 queries and how to handle stories without tags?
```

---

## 5. Notifications and Gamification

```text
I am adding a notification system for actions such as comments, likes, follows, moderation updates, and badge awards. Can you help me brainstorm which events should trigger notifications and which ones should be suppressed?
```

```text
I need notification preferences with global mute and per-type settings. Can you help me think through how notification triggers should behave when a user disables some notification types?
```

```text
I am implementing a points and badges system. Can you help me brainstorm what actions should award or deduct points, how to avoid duplicate awards, and how to keep point history auditable?
```

```text
I want badge eligibility logic to be maintainable. Can you help me think through how to structure checks for registration, story publishing, likes, comments, and saves?
```

---

## 6. Moderation and Admin Features

```text
I am implementing admin report listing and report resolution. Can you help me brainstorm the important permission checks, status transitions, and edge cases?
```

```text
I need admin user banning behavior. Can you help me think through whether content should be preserved, how repeated ban requests should behave, and what tests would be important?
```

```text
I am adding admin tag deletion. Can you help me reason about story-tag cleanup, transaction safety, and avoiding inconsistent tag counts?
```

---

## 7. Seed Data, Demo Data, and Production Readiness

```text
I need realistic seed data for a local history story map app. Can you help me brainstorm story types, user profiles, tags, comments, likes, saves, and interactions that would make the demo feel realistic?
```

```text
For the final demo, I want the stories to feel personal and community-based rather than generic. Can you help me come up with natural memory stories about neighborhoods, childhood, family, school life, and changing city spaces?
```

```text
Our seed data command sometimes creates repetitive comments. Can you help me think through a safer way to assign story-specific comments and refresh only comments in production without resetting the whole database?
```

```text
After running production seed commands, what should I manually verify before the demo so that users, stories, tags, comments, likes, saves, points, and badges all look consistent?
```

---

## 8. API Documentation, Swagger/ReDoc, and DevOps

```text
I need to add Swagger UI, ReDoc, and OpenAPI schema generation to our DRF backend. Can you help me think through the configuration and what endpoint details should be documented?
```

```text
Our Swagger/ReDoc pages work locally but have routing issues in production behind nginx. Can you help me reason about whether the path prefix should be handled by Django or nginx?
```

```text
I need to document complex API scenarios for the final milestone. Can you help me brainstorm meaningful workflows that show new final-release features instead of only simple GET requests?
```

```text
I am updating environment example files and README documentation. Can you help me make the local and production email settings, FRONTEND_URL, Mailpit, and Resend configuration clearer and safer?
```

```text
The frontend uses Vite environment variables that are baked at build time. Can you help me reason about why VITE_SITE_URL should be passed as a Docker build argument rather than only as a runtime variable?
```

---

## 9. Code Review and Conflict Resolution

```text
I am reviewing a timeline endpoint PR. Can you help me check whether the API contract makes sense for a timeline feature, especially response shape, sorting, coordinate filtering, image handling, and tests?
```

```text
This PR seems to include commits from another branch. Can you help me phrase a short review comment asking the author to clean the branch before technical review?
```

```text
I am reviewing a file upload validation change. Can you help me reason about whether storing detected MIME type on serializer state is cleaner than mutating the uploaded file object?
```

```text
I am reviewing a password reset implementation. Can you help me think through security issues such as atomic password updates, invalidating old tokens, rate limiting, and blacklisting existing JWT refresh tokens?
```

```text
After password reset, should old JWT refresh tokens remain valid? Can you help me explain the security risk and write a clear PR review comment with a suggested fix?
```

---

## 10. Testing, QA, and Demo Preparation

```text
I am adding automated tests for a backend feature. Can you help me brainstorm serializer tests, service tests, API tests, permission tests, and regression tests?
```

```text
I need to prepare a manual test case for story creation. Can you help me structure the prerequisites, steps, expected results, actual results, and notes fields?
```

```text
I manually tested story deletion. Can you help me document the result clearly, including permission behavior, deletion response, and whether the story disappeared from discovery flows?
```

```text
Before the final demo, I want to verify backend-supported flows such as story discovery, map/timeline visibility, tag filtering, radius filtering, saving stories, profile story listing, and API documentation. Can you help me create a concise checklist?
```

---

## 11. Report and Documentation Writing

```text
I am writing my individual contribution report. Can you help me organize my backend, DevOps, QA, documentation, and demo-preparation contributions into clear sections?
```



```text
Can you shorten this section without removing important technical details? I want it to be concise but still specific enough to show my contribution.
```

```text
Can you turn these rough notes into a clean Markdown section with headings and bullet points, without adding unsupported claims?
```

---

## Summary

Overall, I used AI tools mainly for brainstorming, edge-case analysis, implementation planning, PR review support, testing ideas, documentation structure, and wording improvements. AI suggestions were not used directly without review; I adapted them to the actual project context and verified the final code, documentation, and report content myself.

# 