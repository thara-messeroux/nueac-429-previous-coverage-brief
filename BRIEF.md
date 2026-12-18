# A/B Test brief — `previous-coverage-label-in-rule`

- **slug**: `previous-coverage-label-in-rule`
- **name**: Previous Coverage, text line against label in the rule
- **owner**: Thara Messeroux
- **ticket**: [NUEAC-429](https://nueac.atlassian.net/browse/NUEAC-429)
- **branch**: two branches, neither created yet. One for the block's new look, then one for the test.
- **type**: A/B Test
- **status**: designed
- **confluence**: not published yet

## The question, and the decision it informs

**Question.** Will more readers click through to the related story if Previous Coverage shows a photo and a headline, not a line of text?

**Decision.** After eight full weeks, we'll use this rule to decide which look to keep:

| Clicks to the related story | What we'll do |
| --- | --- |
| Up 38% or more | Make the new look the standard |
| Down 38% or more | Keep today's text line |
| Neither | Keep today's text line. The test ends without a verdict |

The 38% comes from how many readers we expect over eight weeks. It's the smallest change we can reliably measure. A change only counts if we can show it at 95% confidence.

We'll look at phones and desktop separately and together. If they move in opposite directions, the newsroom will review both before we ship.

**What it will not answer.** We won't know which part of the new look did the work: the photo, the bigger headline or the label. A rise below 38% may be real but too small to prove.

## Hypothesis

Today the block is one line of grey text at 16px. Of the readers who reach it, 0.43% click.

We believe a photo and a larger headline will get more readers to click through to the related story.

We'll know this is true when the click rate is at least 38% higher than with today's look. We'll measure this at 95% confidence after eight full weeks.

The block stays in the same place in the story. So we don't expect the new look to change how many readers reach it.

Click rate: Target report, activity 352518, Control, 23 October to 17 December 2026.

## Population and enrollment

- **pages**: newsposts, using the placement below
- **enrollment**: by placement. Stories qualify when the block prints its test marker.
- **why this enrollment**: every story with the block can take part, old and new, without picking stories by hand.
- **auto_enroll**: not applicable
- **backfill**: not applicable (by placement). We don't need to add older stories manually.
- **editor opt-out**: editors can exclude a story by turning off **Run Target activities here** on the block.
- **which stories take part**: stories where the block is a text line and the related story has a photo. I checked the newest 400 stories: 381 carry the block, all 381 as a text line, and at least 373 link to a story with a photo. The other 8 link to pages I couldn't resolve.
- **photo condition**: **not available** as a framework setting. The server will check for a photo as the story renders. With no photo, the block prints no test marker and that story stays out.

## Placement and aspects

- **placement**: `previous-coverage` — already registered
- **companion**: none
- **aspects**: Presentation
- **why these aspects**: we're testing how the block looks. Both Experiences link to the same story from the same place.
- **location (mbox)**: `previous-coverage--presentation`, generated from the placement and aspect. An mbox is where Target delivers its decision.
- **pages**: newsposts
- **deadline**: the standard A/B Test wait of 1,200 ms. The block stays hidden while Target decides. If it takes longer, readers see today's look and aren't counted in the test.

## Collisions

I checked whether other activities could interfere with this test. "none" means the check is complete. "none found" means there's no conflict so far, but we still need to confirm.

| Check | How | Result | Checked |
| --- | --- | --- | --- |
| Slug / name | I checked the repo's `SLUG` constants on `trunk` and the 35 open PRs. No other name matches. PR 1062 was our first attempt and closed without merging | none | 2026-12-18 |
| Aspect at `previous-coverage` | Of the four registered activities, only `previous-coverage-recommendations` uses this placement. It holds Content, not Presentation. No open PR adds a Presentation activity here | none | 2026-12-18 |
| Location `previous-coverage--presentation` | No registered activity generates this location. I haven't read Target's own activity list for it yet. I'll check during the Target build | none found | 2026-12-18 |
| Nested placement | Not a new case. The placement is already registered | none | 2026-12-18 |
| Page, outside the framework | I can't see which parts of the page Target's other live activities change, so Zach will confirm | none found | 2026-12-18 |

**Other aspects of this placement:** `previous-coverage-recommendations`, A/B Test activity 352518, holds Content. It decides which story the block links to. We change how that story is shown.

That test reaches its eight-week stop on 2026-12-18. We'll launch after it ends, so two tests never share the block. If a Content activity runs here later, the photo will change with the story it picks. We'll build and test that in the test's PR.

## Measurement

- **measurement**: `Measurement::ScrollIntoView`
- **why**: the block starts at the same point in the story in both Experiences. So we count the readers who reached it, and both Experiences count the same kind of reader.

## Experiences

- **shape**: experience-id. The page uses the ID from Target to decide which look to show.

| # | Target experience name | What the reader sees | Offer |
| --- | --- | --- | --- |
| 0 | Experience A - Text line | Today's look. This is our control | none |
| 1 | Experience B - Label in the rule | A photo on the left and the headline on the right. "Related" sits in the top line. The whole block is one link | none |

We'll use these IDs to match each look in Target: `experience.id` 0, 1.

**The variable.** Only the look changes. The related story, the link and the block's position stay the same. The design: https://thara-messeroux.github.io/nueac-429-related-block/

## Goals

- **metric**: `Metric::Click`. We count a click on the block's link, once per reader.
- **Primary**: the percentage of readers who reached the block and clicked through to the related story. This decides, because the click is the outcome we want.
- **Read with it**: clicks as a percentage of everyone who opened those stories. **not available** in Target, because Target only counts readers who reached the block. I'll ask Zach whether Parse.ly can give it.
- **Secondary**: Time on Site; Page Views per visit
- **Guardrails**: each week, we'll check that readers are evenly split between Experiences (50/50, chi-square p > 0.01). An editor will also check that both looks render right and that each photo matches its story.
- **Reporting audiences**: phones and desktop, separately and together. The new look is laid out differently on each, so one could gain while the other doesn't.

**Why the readers who reached it decide.** Here's a made-up example. 1,000 readers open a story and 300 scroll to the block. The other 700 never see either look, so they can't tell us which one works. In the NEWS-413 test the blocks moved, so the total had to decide. Here nothing moves, so the fair comparison is among the 300.

## Sizing

**In short:** we'll launch as soon as it's built and run for eight full weeks. No early stops or changes to the target. The target was worked out for eight weeks of readers, so stopping sooner would give us a result we couldn't trust.

| Input | Value | Source |
| --- | --- | --- |
| Baseline, clicks among readers who reached the block | 0.43% | Target report, activity 352518, Control, 29,731 readers, 23 October to 17 December 2026; I pulled it on 2026-12-17 |
| Entrants per day, both Experiences | ~1,084 | The same report: 59,626 readers reached the block in 55 days. It covers new stories only, so it's a floor |
| Visitors per Experience | 30,352 | 1,084 a day for 56 days, split in two |
| Clicks expected per Experience | about 131 | 30,352 readers at 0.43% |
| Relative MDE, pre-registered | 38% | two-proportion formula, α 0.05 two-sided, power 0.80, using the figures above. I ran it and got 37.7% |
| Calendar | eight full weeks, no early stop | decision: the target is based on eight weeks of readers |

Why is the target so high? Only about 4 readers in 1,000 click today. That's four or five clicks a day. A small rise would add less than one click a day, and our daily numbers already vary more than that.

**Not detectable at this traffic:** a change in clicks below 38%. A smaller change may leave us without a clear answer. We're setting this limit before launch.

## Traffic allocation

We'll split readers 50 / 50 between the two Experiences. Returning readers see the same look.

## Threats to validity

1. **The wait affects every story with the block.** The block stays hidden briefly while Target decides. Most readers are still above it, so few will notice.
2. **Switch-offs before 2026-09-11: not applicable.** This test has no backfill. Editors can still exclude a story on the block.
3. **Clicks are rare.** We expect about 131 per Experience, so we can reliably measure only a large rise.
4. **The new look is taller.** On desktop it's 183px against 72px. The text below sits lower in Experience B. We'll check on real stories that nothing jumps when the block appears.
5. **Three things change at once.** The photo, the headline size and the label. We won't know which one mattered.
6. **The reader count is a floor.** It comes from new stories only. Older stories will add readers, which makes smaller changes easier to prove. We won't lower the target after launch.
7. **Phones and desktop may disagree.** We'll look at each separately.
8. **Long headlines are cut at four lines.** On the narrowest phones, a 93-character headline ends with "…".

## Review log

| Date | Raised by | Point | Answer | Changed |
| --- | --- | --- | --- | --- |
| 2026-12-17 | Xris | Use `on-surface` for "Related", a `title` type style, and `outline` for the lines | Done. The label is `title-md` in `on-surface` and both lines are `outline`. I measured all three on the live design page | the design |
| 2026-12-17 | Zach | Build the block's new look in its own PR, as a variation of the Previous Coverage block | Done. Two PRs: the block first, then the test | branch, Experiences |
| 2026-12-18 | Alex | The photo must change when a Content activity swaps the story | We'll build it in the test's PR and test it on a real story. Raised on PR 1062 | Collisions |
| 2026-12-18 | Marin | Two tests on one block could affect each other's results | We'll launch after activity 352518 ends. Raised on PR 1062 | Collisions |
| 2026-12-18 | Thara | Should the target use the measured floor of 1,084 readers a day? | I'd keep 38%, since it's the only count pulled this week. Open until reviewers agree | |
| 2026-12-18 | Thara | Can we also report clicks against everyone who opened the story? | I'd ask Zach whether Parse.ly has it and read it alongside. Open until reviewers agree | |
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
