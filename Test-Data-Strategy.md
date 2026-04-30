
## Purpose

This document explains how test data will be populated, accumulated, and validated so that feature, integration, and end-to-end tests exercise realistic product behavior instead of only artificial happy paths.

The priority is to make test data as automated, repeatable, and realistic as possible. Manual one-off data entry should be used only for exploratory testing or for validating a newly discovered edge case before it is converted into reusable automated test data.

## Core Principles

- Test data must be created automatically whenever possible through seed scripts, fixtures, factories, or API setup helpers.
- Test data must be deterministic. The same seed and the same test environment should produce the same users, stories, tags, media states, and relationships.
- Test data must reflect realistic usage patterns, not only minimal records that satisfy database constraints.
- Synthetic records should be domain-aware: titles, narratives, places, coordinates, time information, tags, contributor visibility, and media state should form plausible combinations.
- Existing real-world datasets may be used only as approved source material for public, non-personal facts such as place names, coordinates, broad regions, historical periods, or public landmark metadata.
- Raw production data and personal user data must not be used in test environments unless a separate anonymization and approval process exists.
- Every reusable data pack should document the user flow, risk, or requirement it supports.

## Data Scope

The test data should cover the main entities and relationships used by the application:

- Users: authenticated non-admin users, admin users, users with visible contributor names, and users posting anonymously.
- Stories: published, draft, removed, valid, invalid, searchable, map-visible, timeline-visible, and boundary-case stories.
- Locations: coordinates, place names, broader regions, and map picker scenarios.
- Time information: exact year, approximate year, decade, year range, exact date, missing values, invalid values, and boundary values.
- Tags: predefined tags, zero tags, one tag, three tags, duplicate tag attempts, and more-than-three tag attempts.
- Media: no image, valid JPG, valid PNG, invalid file type, oversized file, and image upload failure state.
- Interactions: liked stories, saved stories, popular stories, recent stories, and stories with no engagement.
- Failure paths: story creation API failure, image upload failure, validation failure, authorization failure, and network failure.

## Population Strategy

Test data will be accumulated in layers. Each layer has a different purpose and should be reusable across local development, CI, and manual QA environments.

### Layer 1: Minimal Fixtures

Minimal fixtures should create the smallest valid records needed by unit and serializer tests. These records should stay simple and fast:

- One valid authenticated user.
- One admin user.
- One valid published story.
- A few predefined tags.
- A valid media object only where media behavior is under test.

This layer supports fast feedback and isolates behavior without unnecessary data volume.

### Layer 2: Scenario Fixtures

Scenario fixtures should match named product workflows such as story submission, feed discovery, map browsing, search, moderation, and media upload.

For the story submission workflow, the scenario data should include:

- A valid place-bound story with title, narrative, coordinates, place name, region, exact year, and contributor visibility.
- A year range story with start and end years.
- A story with exactly three tags.
- A story with whitespace around text fields for trim behavior.
- A story with a valid image.
- Invalid inputs for required fields, time fields, tag limits, and image validation.
- Controlled failure setup for story creation and image upload.

These fixtures should be used by manual test cases and automated end-to-end tests so that both test types verify the same assumptions.

### Layer 3: Realistic Seed Packs

Seed packs should populate a richer dataset for exploratory testing, demos, feed behavior, search behavior, and performance-sensitive UI checks.

Recommended seed packs:

- `small`: 10 to 25 stories for local smoke testing.
- `medium`: 100 to 300 stories for feed, search, filtering, map, and timeline testing.
- `large`: 1,000 or more stories for pagination, ordering, and performance checks.

Each seed pack should use the same generation rules, with scale as the only major difference. This keeps behavior consistent across environments.

### Layer 4: Regression Data

Whenever a bug is found because of an unexpected data shape, that shape should become a named regression fixture or seed case.

Examples:

- A non-numeric year submitted by a client that allows text input.
- A year range where the start year is later than the end year.
- A valid story saved successfully while image upload fails.
- Coordinates that are valid but near map boundary behavior.
- A story whose text has leading and trailing whitespace.

Regression data should be small, explicit, and tied to the bug or test case it protects.

## Synthetic Data vs Existing Datasets

The default approach should be hybrid:

- Generate synthetic records for users, story narratives, contributor visibility, interactions, invalid inputs, media states, and failure scenarios.
- Use approved existing public or curated datasets only for non-personal real-world reference values such as place names, coordinates, regions, landmark categories, and approximate historical periods.

This avoids the privacy and maintenance risks of production data while still making the test environment feel realistic.

Synthetic data should not be random filler text. It should be generated from templates and controlled distributions that produce plausible historical story submissions. For example, a generated story should not combine an Istanbul landmark with coordinates in another country, an impossible year range, and unrelated tags unless the test intentionally targets invalid data handling.

Existing datasets should be used carefully:

- Prefer public, stable, license-compatible sources.
- Store only the fields needed for testing.
- Record the source, license, import date, and transformation rules.
- Normalize imported names, coordinates, and categories into the application's schema.
- Keep imported reference data separate from generated user-like content.

Until a source policy is approved, the safe default is to use a manually curated list of real places and historical references created for testing, then generate synthetic stories around that curated list.

## Methodologies

The following methodologies should guide test data design.

### Requirements-Based Data Design

Every major requirement should have at least one data case that proves the expected behavior. For story submission, this means data for required fields, location selection, time type selection, tag limits, optional image upload, successful creation, and failure handling.

### Risk-Based Coverage

More data should be created for areas with higher failure risk:

- Required field validation.
- Time type consistency.
- Tag limit enforcement.
- Image validation and upload sequencing.
- Feed ordering and filtering.
- Map coordinate handling.
- User identity and contributor visibility.

### Equivalence Partitioning

Inputs should be grouped into meaningful valid and invalid classes. For example:

- Valid year: `1453`.
- Missing year: empty value for exact year.
- Invalid year: non-numeric text.
- Valid range: `1400` to `1500`.
- Invalid range: `1500` to `1400`.

The data set should include representative cases from each class instead of trying every possible value manually.

### Boundary Value Analysis

Data should explicitly cover limits:

- Zero selected tags.
- One selected tag.
- Three selected tags.
- Attempting a fourth tag.
- Valid image below 2 MB.
- Image above 2 MB.
- Minimum and maximum practical year values accepted by the application.
- Text at or near configured length limits.

### State Transition Testing

Data should support workflows where the state changes:

- Empty form to invalid submission.
- Invalid submission to corrected form.
- Valid form to saved story.
- Saved story to story detail view.
- Story creation success followed by image upload failure.
- Draft, published, and removed story visibility.

### Pairwise and Combinatorial Testing

For wider coverage, generated data should combine important dimensions without exploding the number of cases:

- Time type.
- Tag count.
- Contributor visibility.
- Media presence.
- Region.
- Engagement level.
- Story status.

Pairwise coverage is enough for broad exploratory datasets. Full combinations should be reserved for high-risk logic.

### Fault Injection

Some test data cannot be represented only by database rows. The test environment should support controlled fault injection:

- Force the next story creation request to fail.
- Force the next image upload request to fail.
- Simulate network timeout or backend validation error.

These failure states should be scripted or toggled through test tooling so testers can reproduce them reliably.

## Data Validation

Test data should be validated before it is used in manual QA, automated tests, or demos.

### Automated Validation

Automated checks should verify:

- Required fields are populated for valid records.
- Invalid records are used only in tests that intentionally expect validation errors.
- Coordinates are valid latitude and longitude values.
- Place names and coordinates refer to the same real-world area when realism is expected.
- Time fields match the selected `time_type`.
- Year ranges have `year_start` earlier than `year_end`.
- Stories do not exceed the maximum of three tags.
- Media fixtures match declared file type and size.
- Predefined tags exist before story-tag relationships are created.
- User references, story references, and media references are valid.
- Seed scripts are idempotent and can be run multiple times without duplicate data.

These checks should run in CI for any committed seed data or fixture generator changes.

### Realism Validation

Realism should be validated through both automated profiling and human review.

Automated profiling should compare the generated dataset against expected distributions:

- Story length distribution.
- Number of tags per story.
- Frequency of each tag.
- Ratio of stories with and without media.
- Ratio of anonymous and visible contributors.
- Distribution across time periods.
- Distribution across regions and coordinates.
- Engagement distribution for recent and popular feed sorting.

Human review should verify that selected sample stories feel like plausible user submissions:

- The title matches the narrative.
- The place name matches the coordinates and region.
- The time information is plausible for the story.
- Tags are relevant to the content.
- Text does not look like placeholder filler.
- Edge cases are clearly intentional and documented.

### Product Flow Validation

The final check is whether the data exercises real product flows:

- A tester can submit a story and then find it in the detail view.
- A tester can return to the feed and discover submitted stories when ordering or filters allow it.
- Search and filters return meaningful matches and meaningful empty states.
- Map views show stories at plausible locations.
- Timeline views have enough temporal variation to reveal sorting and filtering issues.
- Error states preserve or clear form values according to expected UX behavior.

## Maintenance Rules

- Keep test data generation code version-controlled.
- Give generated records stable prefixes or metadata so they can be identified and cleaned up.
- Avoid manually editing seeded records in shared environments.
- Reset shared test environments before formal test execution.
- Add new data cases when new bugs, requirements, or edge cases appear.
- Remove obsolete data cases when the corresponding feature is removed.
- Keep seed data small by default and use larger packs only when the test purpose requires volume.
- Document any non-obvious generated data rule next to the generator or fixture.

## Required Decisions

The following decisions should be made before the strategy is treated as final:

- Approved source policy: Should we use only manually curated reference data, or can we import from public datasets after license review?
- Geographic scope: Should the first realistic seed pack focus on Istanbul/Turkey, or should it include multiple countries from the start?
- Language scope: Should generated narratives be English-only, Turkish-only, or multilingual?
- Scale targets: What exact record counts should be used for `small`, `medium`, and `large` seed packs?
- Production-derived metrics: Can anonymized aggregate production metrics be used later to calibrate distributions, without importing production records?

Until these decisions are finalized, the recommended default is:

- Use automated synthetic data generation.
- Ground stories in a manually curated list of realistic places and historical references.
- Avoid raw production data.
- Keep generated data deterministic and easy to reset.
- Validate realism through automated profiling and tester review.

## Finalized Decisions

### Approved source policy

We will use a **hybrid approach**: a manually curated list of ~50 real Turkish historical places (drawn from OpenStreetMap and Wikidata, both under open licenses) will serve as the location and coordinate foundation. Synthetic story content — titles, narratives, contributor names, interactions, and media state — will be generated around that curated list. Raw production data must not be used. Any new external source must be reviewed for license compatibility before adoption.

### Geographic scope

The first realistic seed pack will focus on **Turkey**, with emphasis on cities that have strong historical significance: Istanbul, Ankara, Izmir, Bursa, and Edirne. This matches the application's primary use case, ensures realistic place-name and coordinate pairings, and gives the feed, map, and timeline views enough geographic spread to be meaningfully testable. Additional countries can be added in later seed pack iterations once the Turkey baseline is stable.

### Language scope

Generated story titles and narratives will be **primarily English**, with a dedicated subset of ~10–15 stories using Turkish titles and place names. The Turkish subset is required to exercise character encoding edge cases (İ, Ş, Ğ, Ü, Ö, Ç) that are known to surface backend and frontend rendering bugs. The English majority keeps the dataset readable during code review and QA without a language barrier.

### Scale targets

| Pack | Story count | Primary use |
|---|---|---|
| `small` | 25 | Local development, smoke testing, unit test setup |
| `medium` | 150 | Feed, search, filtering, map, timeline, and integration testing |
| `large` | 1 000 | Pagination, sort-order correctness, and performance checks |

All three packs use the same generation rules. The `medium` pack is the default for manual QA and demos.

The `medium` pack's 150 stories should be distributed across dimensions as follows to ensure non-trivial filter and sort results:

- **Time type**: ~45% `year_range`, ~25% `exact_year`, ~20% `decade`, ~10% `exact_date`
- **Tags**: ~20% no tags, ~40% one tag, ~30% two tags, ~10% three tags
- **Location**: spread across at least 5 distinct cities; no single city exceeds 40% of stories
- **Engagement**: ~10% high-liked (≥ 10 likes), ~30% mid-liked (1–9 likes), ~60% zero likes — so `sort_by=popular` produces a clearly distinguishable order

### Production-derived metrics

No large-scale production deployment exists at this stage. Distributions will be defined by the team based on requirements and realistic usage intuition (as captured in the targets above). If a production environment becomes available before final delivery, anonymized aggregate counts (story count per time type, tag frequency) may be used to recalibrate the distributions — but no individual records or personal data may be imported.
