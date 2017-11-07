Focus follows a 2-week sprint cycle with 6-week milestone releases. Dot-releases with bugfixes are released every two weeks. Our upcoming train schedule is [here](https://wiki.mozilla.org/Mobile/Focus/Android/Train_Schedule).

## Issue naming and labels

### Labels
* `P1`: Open engineering issues for [current (2-week) sprint](https://github.com/mozilla-mobile/focus-android/issues?utf8=%E2%9C%93&q=is%3Aissue%20is%3Aopen%20label%3AP1%20NOT%20%5Bux%5D%20in%3Atitle%20)
* `P2`: Remaining open engineering issues for [rest of (6-week) milestone](https://github.com/mozilla-mobile/focus-android/issues?utf8=%E2%9C%93&q=is%3Aissue%20is%3Aopen%20label%3AP2%20NOT%20%5Bux%5D%20in%3Atitle%20)
* `Addressed`: Label for excluding items from triage. Should be used for [meta] items.

* `P1` + UX: Open UX issues for [current (2-week) sprint](https://github.com/mozilla-mobile/focus-android/issues?utf8=%E2%9C%93&q=is%3Aissue%20is%3Aopen%20label%3AP1%20ux%20in%3Atitle%20)
* `P2` + UX: Remaining open UX issues for [rest of (6-week) milestone](https://github.com/mozilla-mobile/focus-android/issues?utf8=%E2%9C%93&q=is%3Aissue%20is%3Aopen%20label%3AP2%20ux%20in%3Atitle%20)

### Issue Prefixes
* `[meta]`: larger issues that need to be broken down, into a `[breakdown]` issue and issues for its smaller parts. This should include a checklist of all the issues (including the `[breakdown]` issue).

    These do NOT get a P* label, but should be in a milestone.
* `[breakdown]`: issue to track the work of breaking down a larger bug

## [Triage](https://github.com/mozilla-mobile/focus-android/issues?utf8=%E2%9C%93&q=is%3Aissue%20is%3Aopen%20-label%3AP1%20-label%3AP2%20-label%3AP3%20-label%3AP4%20-label%3AP5%20) - Weekly
All bugs that do not have a `P1`, `P2`... label will be triaged every week, and assigned a Priority label (P1, P2, P3...)

## Sprint Planning/Backlog grooming - Alternating weeks

### Sprint planning
Deciding what goes into a sprint, promote P2 issues to P1. After every release, this meeting is for deciding what goes into the upcoming milestone - add issues to the milestone and set them as P2.

### Backlog grooming
Handling Triage overflow, or adding to the contributor bug lists, or looking at milestone lists.


## Roadmap Planning - monthly
Plan and prioritize features for upcoming milestones, and an update will be emailed out.

