## Requirements Review


## Acceptance Testing Strategy

### How we structure acceptance tests

Each acceptance test is documented as a standalone wiki page under the
**Acceptance Tests** section of the project wiki. Every test follows the
shared template adopted in issue #456:

- **Header** — test case name, author, related issues, feature under test
- **Description** — what the feature does and what the test verifies
- **Prerequisites** — environment, deployment URL, seeded data, user role
- **Scenario tables** — one table per scenario, with the columns
  `# | Instruction | Expectation | Result | Note`
  - *Instruction* — a specific, step-by-step user action
  - *Expectation* — the observable system behaviour
  - *Result* and *Note* are intentionally left blank for the tester
    to fill in during execution

This shape is uniform across web and mobile features. Each test references
the deployed application (not internal code paths) so it can be executed by
any team member or external stakeholder without reading the implementation.

### Strategy

Our acceptance testing strategy rests on five principles:

1. **User-perspective only.** Tests describe what an end user does and sees
   on the deployed app. No mocks, no internal API assertions, no test-only
   shortcuts.
2. **Per-feature, not per-component.** One acceptance test document covers
   one user-visible feature end-to-end (e.g. *Map Filter*, *Story
   Submission*, *Follow / Unfollow*), not isolated UI pieces.
3. **Manual execution, with automated regression where coverage exists.**
   Where the React frontend (Vitest) and Django backend (`pytest`) already
   have automated tests for a feature, those runs back up the manual
   acceptance scenarios and catch regressions on every PR. UX-heavy or
   visual flows stay manual.
4. **Milestone gates for the Final Release.** Before the Final Release
   tag, the full acceptance suite for in-scope features will be executed
   manually and the results recorded in the *Result* / *Note* columns.
   A feature is only considered "shippable" when all its in-scope
   acceptance scenarios pass.
5. **Cross-platform parity.** Features that exist on both web and mobile
   have separate acceptance tests per platform, even when they share the
   same backend, because the user interaction is genuinely different.

### Acceptance criteria — "the right thing"

We validate that we are building the right product, not just building
something correctly, by holding every test to four stakeholder-facing
criteria:

- **Traceability to requirements.** Every functional requirement in
  `Project-Requirements.md` (sections 1.1–1.7) maps to at least one
  acceptance test. A requirement with no acceptance test is treated as
  not delivered.
- **Realistic data.** Scenarios use historically plausible content
  (Istanbul-anchored locations, plausible decades, real-style story
  titles), so passing the test demonstrates the feature actually serves
  the *Local History Story Map* use case — not a synthetic happy path.
- **Demo-grade pass criterion.** A scenario passes only if the behaviour
  could be shown live to the instructor / TA without scripted environment
  resets or hidden setup. If the tester needs to reload, refresh state,
  or "know a trick", the scenario fails.
- **Negative path coverage.** Each feature has at least one scenario for
  invalid input, empty state, or permission boundary. Building the right
  thing means the system also fails gracefully where the user expects
  pushback (e.g. invalid year ranges, unauthenticated actions).

A worked example is the *Map Filter* acceptance test (see issue #480),
which exercises year-range filtering, combined filters, invalid input,
reset behaviour, and empty-result UX against realistic seeded stories.


## Data Strategy


## Example Acceptance Tests

- [Ömer Faruk Çelik - Test - Map Filter](https://github.com/bounswe/bounswe2026group4/wiki/Lab-9-Report-%E2%80%90-Acceptance-Testing-Strategy)
- [Sezin Doğan - Story Interactions: Like and Comment](https://github.com/bounswe/bounswe2026group4/wiki/Test-Case:-Story-Interactions-%E2%80%90-Comment-on-Story)


### Individual Contributions

#### Oğuz Semih Arık
* Contributed to the selection of project-specific standards (such as Schema.org or JSON-LD) by identifying relevant terms and structures to integrate into the system architecture. [#367](https://github.com/bounswe/bounswe2026group4/issues/367)

* Participated in the strategic planning of the final milestone, helping to refine the remaining work plan, open new issues, and break down complex tasks into manageable sub-tasks. [#369](https://github.com/bounswe/bounswe2026group4/issues/369)

* Engaged in the team’s project retrospective by analyzing progress since the beginning of the semester and evaluating the impact of specific managerial decisions on the development lifecycle. [#366](https://github.com/bounswe/bounswe2026group4/issues/366)


#### Ömer Faruk Çelik

* Designed and documented the feature Test for Map Filter [Test case for Map Filter](https://github.com/bounswe/bounswe2026group4/wiki/Lab-9-Report-%E2%80%90-Acceptance-Testing-Strategy) and the Github Issue : [#480](https://github.com/bounswe/bounswe2026group4/issues/480)

* Participated in the group discussion about reviewing of our requirements. [#482](https://github.com/bounswe/bounswe2026group4/issues/482)

* Participated in group discussions about defining out data strategy. [#483](https://github.com/bounswe/bounswe2026group4/issues/483)

* Participated in group discussions about our acceptance testing strategy. [#485](https://github.com/bounswe/bounswe2026group4/issues/485)

#### Sezin Doğan
* Designed and documented the feature [test case for story interactions:](https://github.com/bounswe/bounswe2026group4/wiki/Test-Case:-Story-Interactions-%E2%80%90-Comment-on-Story) liking and commenting on stories. [#477](https://github.com/bounswe/bounswe2026group4/issues/477)

* Participated in the group discussion about reviewing of our requirements. [#482](https://github.com/bounswe/bounswe2026group4/issues/482)

* Participated in group discussions about defining out data strategy. [#483](https://github.com/bounswe/bounswe2026group4/issues/483)

* Participated in group discussions about our acceptance testing strategy. [#485](https://github.com/bounswe/bounswe2026group4/issues/485)

#### Ahmet Çağdaş Girit
* Contributed to the selection of project-specific standards (such as Schema.org or JSON-LD) by identifying relevant terms and structures to integrate into the system architecture. [#367](https://github.com/bounswe/bounswe2026group4/issues/367)

* Participated in the strategic planning of the final milestone, helping to refine the remaining work plan, open new issues, and break down complex tasks into manageable sub-tasks. [#369](https://github.com/bounswe/bounswe2026group4/issues/369)

* Engaged in the team’s project retrospective by analyzing progress since the beginning of the semester and evaluating the impact of specific managerial decisions on the development lifecycle. [#366](https://github.com/bounswe/bounswe2026group4/issues/366)

#### Mert Eren Kaplan

* Designed and documented the feature [test case for deleting profile / deleting account](https://github.com/bounswe/bounswe2026group4/wiki/Test-Case:Delete-Profile) validating password confirmation, cancellation, successful deletion, session clearing, and post-deletion access behavior.

* Participated in the group discussion about reviewing our requirements. [#482](https://github.com/bounswe/bounswe2026group4/issues/482)

* Participated in group discussions about defining our data strategy. [#483](https://github.com/bounswe/bounswe2026group4/issues/483)

* Participated in group discussions about our acceptance testing strategy. [#485](https://github.com/bounswe/bounswe2026group4/issues/485)
#### Aysu Keskin

* Contributed to the selection of project-specific standards (such as Schema.org or JSON-LD) by identifying relevant terms and structures to integrate into the system architecture. [#367](https://github.com/bounswe/bounswe2026group4/issues/367)

* Participated in the strategic planning of the final milestone, helping to refine the remaining work plan, open new issues, and break down complex tasks into manageable sub-tasks. [#369](https://github.com/bounswe/bounswe2026group4/issues/369)

* Engaged in the team’s project retrospective by analyzing progress since the beginning of the semester and evaluating the impact of specific managerial decisions on the development lifecycle. [#366](https://github.com/bounswe/bounswe2026group4/issues/366)

* Revised the "Final Milestone Plan" wiki page and documented the revised the plan according to feedbacks received. [#366](https://github.com/bounswe/bounswe2026group4/issues/366)


#### Kemal Mahmutoğulları

* Designed and documented the feature [test case for story interactions:](https://github.com/bounswe/bounswe2026group4/wiki/Test-Case:-Story-Interactions-%E2%80%90-Comment-on-Story) liking and commenting on stories. [#477](https://github.com/bounswe/bounswe2026group4/issues/477)

* Participated in the group discussion about reviewing of our requirements. [#482](https://github.com/bounswe/bounswe2026group4/issues/482)

* Participated in group discussions about defining out data strategy. [#483](https://github.com/bounswe/bounswe2026group4/issues/483)

* Participated in group discussions about our acceptance testing strategy. [#485](https://github.com/bounswe/bounswe2026group4/issues/485)

#### Osman Yusuf Tosun

* Contributed to the selection of project-specific standards (such as Schema.org or JSON-LD) by identifying relevant terms and structures to integrate into the system architecture. [#367](https://github.com/bounswe/bounswe2026group4/issues/367)

* Participated in the strategic planning of the final milestone, helping to refine the remaining work plan, open new issues, and break down complex tasks into manageable sub-tasks. [#369](https://github.com/bounswe/bounswe2026group4/issues/369)

* Engaged in the team’s project retrospective by analyzing progress since the beginning of the semester and evaluating the impact of specific managerial decisions on the development lifecycle. [#366](https://github.com/bounswe/bounswe2026group4/issues/366)