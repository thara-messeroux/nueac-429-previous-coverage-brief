
# A/B Test brief — `previous-coverage-label-in-rule`

- **slug**: `previous-coverage-label-in-rule`
- **name**: Previous Coverage, text line against label in the rule
- **owner**: Thara Messeroux
- **ticket**: [NUEAC-429](https://nueac.atlassian.net/browse/NUEAC-429)
- **branch**: two branches, neither created yet. First the block's new look, then the test.
- **type**: A/B Test
- **status**: designed
- **confluence**: not published yet

## The question, and the decision it informs

**Question.** Will more readers click through to the related story if Previous Coverage shows a photo and headline instead of a line of text?

**Decision.** After eight full weeks, we'll decide which look to keep:

| Clicks to the related story | What we'll do |
| --- | --- |
| Up 38% or more | Make the new look the standard |
| Down 38% or more | Keep today's text line |
| Neither | Keep today's text line. The test ends without a verdict |

Based on our expected traffic over eight weeks, 38% is the smallest change we can reliably measure. The result must also reach 95% confidence.

We'll compare results on phones and desktop, separately and together. If they move in opposite directions, the newsroom will review both before we ship.

**What it will not answer.** We won't know what drove the change: the photo, the bigger headline or the label. A rise below 38% may be real but too small to prove.

## Hypothesis

Today the block is one line of grey text at 16px. Only 0.43% of readers who reach it click.

We believe adding a photo and making the headline larger will encourage more readers to open the related story.

We expect a click rate at least 38% higher than today's, measured at 95% confidence after eight full weeks.

The block isn't moving, so we don't expect the number of readers who reach it to change.

Click rate: Target report, activity 352518, Control, 23 October to 17 December 2026.

## Population and enrollment

- **pages**: newsposts, using the placement below
- **enrollment**: by placement. A story qualifies when the block prints its test marker.
- **why this enrollment**: stories with the block can qualify automatically, old and new.
- **auto_enroll**: not applicable
- **backfill**: not applicable (by placement). No need to add older stories manually.
- **editor opt-out**: editors can exclude a story by turning off **Run Target activities here** on the block.
- **which stories take part**: stories with the text line where the related story has a photo. I checked the newest 400 stories. Of these, 381 carry the block, all 381 as a text line, and at least 373 link to a story with a photo. I couldn't open the other 8 linked pages.
- **photo condition**: **not available** as a framework setting. The server will check for a photo when the story loads. If there's no photo, the block won't print a test marker and the story stays out.

## Placement and aspects

- **placement**: `previous-coverage` — already registered
- **companion**: none
- **aspects**: Presentation
- **why these aspects**: only the look changes. Both Experiences link to the same story from the same place.
- **location (mbox)**: `previous-coverage--presentation`, generated from the placement and aspect. This tells Target where to apply its decision.
- **pages**: newsposts
- **deadline**: the standard A/B Test wait of 1,200 ms. The block stays hidden while Target decides. If it takes longer, readers see today's look and aren't counted in the test.

## Collisions

I checked whether other activities could affect this test. "none" means the check is complete. "none found" means I haven't found a conflict yet, but confirmation is still needed.

| Check | How | Result | Checked |
| --- | --- | --- | --- |
| Slug / name | Checked the repo's `SLUG` constants on `trunk` and the 35 open PRs. No matching name. PR 1062 was our first attempt and closed without merging | none | 2026-12-18 |
| Aspect at `previous-coverage` | Of the four registered activities, only `previous-coverage-recommendations` uses this placement. It holds Content, not Presentation. No open PR adds a Presentation activity here | none | 2026-12-18 |
| Location `previous-coverage--presentation` | No registered activity generates this location. I'll check Target's own activity list during the build | none found | 2026-12-18 |
| Nested placement | Not a new case. The placement is already registered | none | 2026-12-18 |
| Page, outside the framework | I'll check Target's live activities for this page before launch | none found | 2026-12-18 |

**Other aspects of this placement:** `previous-coverage-recommendations`, A/B Test activity 352518, holds Content. It chooses the related story. Our test changes how that story looks.

That test reaches its eight-week stop on 2026-12-18. We'll launch after it ends, so the tests don't overlap. If a Content activity runs here later, the photo must match whichever story it picks. We'll build and test that in the test's PR.

## Measurement

- **measurement**: `Measurement::ScrollIntoView`
- **why**: the block starts at the same point in both Experiences. We can fairly compare readers who reach it. The current test on this block, activity 352518, counts readers the same way. Our baseline comes from that test.

## Experiences

- **shape**: experience-id. The page uses Target's ID to choose which look to display.

| # | Target experience name | What the reader sees | Offer |
| --- | --- | --- | --- |
| 0 | Experience A - Text line | Today's look, our control | none |
| 1 | Experience B - Label in the rule | A photo on the left, headline on the right. "Related" sits in the top line. The whole block is one link | none |

Target IDs for each look: `experience.id` 0, 1.

**The variable.** We're changing how the block looks, not where it sits or which story it links to. The design: https://thara-messeroux.github.io/nueac-429-related-block/

## Goals

- **metric**: `Metric::Click`. We count a click on the block's link, once per reader.
- **Primary**: the percentage of readers who reached the block and clicked through to the related story. This is the deciding metric.
- **Read with it**: clicks as a percentage of everyone who opened those stories. **not available** in Target, which only counts readers who reached the block. I'll check whether Parse.ly has this data before launch.
- **Secondary**: Time on Site; Page Views per visit
- **Guardrails**: each week, we'll check for an even split between Experiences (50/50, chi-square p > 0.01). An editor will check that both looks display correctly and each photo matches its story.
- **Reporting audiences**: phones and desktop, separately and together. The layouts differ, so results may differ too.

**Why the readers who reached it decide.** Say 1,000 readers open a story and 300 reach the block. The other 700 never see either look. In NEWS-413, the blocks moved, so we needed to count everyone. Here the block stays put. The 300 readers who see it can tell us which look works better.

## Sizing

**In short:** we'll launch when it's built and run for eight full weeks. No early stops or changes to the target. We need the full period to collect enough data for a reliable result.

| Input | Value | Source |
| --- | --- | --- |
| Baseline, clicks among readers who reached the block | 0.43% | Target report, activity 352518, Control, 29,731 readers, 23 October to 17 December 2026; I pulled it on 2026-12-17 |
| Entrants per day, both Experiences | ~1,084 | The same report: 59,626 readers reached the block in 55 days. It covers new stories only, so it's a floor |
| Visitors per Experience | 30,352 | 1,084 a day for 56 days, split in two |
| Clicks expected per Experience | about 131 | 30,352 readers at 0.43% |
| Relative MDE, pre-registered | 38% | two-proportion formula, α 0.05 two-sided, power 0.80, using the figures above. I ran it and got 37.7% |
| Calendar | eight full weeks, no early stop | decision: the target is based on eight weeks of readers |

Why is the target so high? Only about 4 readers in 1,000 click today. That's four or five clicks a day. A small rise would add less than one click a day. Our daily numbers already vary more than that.

**Not detectable at this traffic:** a change in clicks below 38%. Smaller changes may leave us without a clear answer. We're setting this limit before launch.

## Traffic allocation

We'll split readers 50 / 50 between the two Experiences. Returning readers see the same look.

## Threats to validity

1. **The wait affects every story with the block.** The block stays hidden briefly while Target decides. Most readers are still above it, so few will notice.
2. **Switch-offs before 2026-09-11: not applicable.** This test has no backfill. Editors can still exclude a story on the block.
3. **Clicks are rare.** We expect about 131 per Experience, so we can reliably measure only a large rise.
4. **The new look is taller.** On desktop it's 183px against 72px. The text below sits lower in Experience B. We'll check on real stories that nothing jumps when the block appears.
5. **Three things change at once.** The photo, the headline size and the label. We won't know which one mattered.
6. **The reader count is a floor.** The count covers new stories only. Older stories will add readers, making smaller changes easier to prove. The photo rule leaves out about 2% of stories, which doesn't move the 38% target. We won't lower the target after launch.
7. **Phones and desktop may disagree.** We'll look at each separately.
8. **Headlines are never cut.** A long headline wraps. The photo grows with it, up to a square and no further. On the narrowest phones, a 93-character headline runs five lines.

## Review log

| Date | Raised by | Point | Answer | Changed |
| --- | --- | --- | --- | --- |
| 2026-12-17 | Xris | Use `on-surface` for "Related", a `title` type style, and `outline` for the lines | Done. The label is `title-md` in `on-surface`. Both lines use `outline`. I measured all three on the live design page | the design |
| 2026-12-17 | Zach | Build the block's new look in its own PR, as a variation of the Previous Coverage block | Agreed. We'll open two PRs: the block first, then the test | branch, Experiences |
| 2026-12-18 | Alex | The photo must change when a Content activity swaps the story | We'll build it in the test's PR and check it on a real story. Raised on PR 1062 | Collisions |
| 2026-12-18 | Marin | Two tests on one block could affect each other's results | We'll launch after activity 352518 ends. Raised on PR 1062 | Collisions |
| 2026-12-18 | Thara | Should the target use the measured floor of 1,084 readers a day? | I'd keep 38%, since it's the only count pulled this week. Open until reviewers agree | |
| 2026-12-18 | Thara | Can we also report clicks against everyone who opened the story? | I'd check whether Parse.ly has this data and report it alongside. Open until reviewers agree | |
| 2026-12-18 | Thara | What if the test ends without a verdict? | I'd keep today's text line. Open until reviewers agree | |

**Approved as solid by:** not yet approved.

## Target

I haven't created or changed anything in Adobe Target yet.

- **path taken**: not started
- **location (mbox)**: `previous-coverage--presentation`
- **audience**: "activities.previous-coverage-label-in-rule is present", still to create
- **activity**: we'll create and save it without activating it
- **offers**: none. The page uses the experience-id to set the look.
- **priority**: we'll set this during the build
- **checklist**: not started
- **collisions re-checked**: we'll confirm during the Target build

## Verification

Not started.

## Results

See `RESULTS.md` when the A/B Test ends.
