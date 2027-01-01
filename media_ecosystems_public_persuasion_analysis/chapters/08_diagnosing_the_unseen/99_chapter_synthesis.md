## Chapter 8 Synthesis: Diagnosing the Unseen

You can see posts, view counts and headlines. You usually cannot see motives, causes or changed minds, so each of those needs its own evidence.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Incentives and seeding"] -.->|"may increase"| B["Reach"]
    P["Platform action or feed change"] -.->|"may alter"| B
    B -.->|"may lead to"| C["News pickup"]
    C -.->|"may raise"| D["Issue salience and framing"]
    P -.->|"may spark"| C
    B --> E["Exposure"]
    F["Prior views and identity"] --> G["Response to the message"]
    E --> G
    G -.-> H["Factual belief"]
    G -.-> I["Attitude"]
    G -.-> J["Behavior"]

    A --> L1["Lens 1: Distribution"]
    B --> L1
    D --> L2["Lens 2: Agenda"]
    H --> L3["Lens 3: Persuasion"]
    I --> L3
    J --> L3

    L1 --> R["Each row: claim, evidence, gap, confidence"]
    L2 --> R
    L3 --> R
    R --> V["Verdict: rival, scope, overturning evidence"]
    V -->|"new records"| R
```

Dotted arrows are links to **test**, not links to assume. Belief, attitude and behavior sit side by side because a change in one does not guarantee a change in another.

### Side-by-Side Discrimination Table

| Confusable pair | Use A when you have... | Use B when you have... | Failure if you mix them |
| --- | --- | --- | --- |
| **A: Views** / **B: People reached** | A count of plays or impressions | An estimate of distinct people | Repeat views inflate the audience |
| **A: Exposure** / **B: Persuasion** | Evidence that people saw it | A measured change, with a fair comparison | Reach gets reported as changed minds |
| **A: Factual belief** / **B: Attitude** | A measure of what people think is true | A measure of what they favor or dislike | A successful correction is oversold |
| **A: Incentive** / **B: Action** | A reason someone might act | Records showing they did act | A motive becomes an accusation |
| **A: Coordination** / **B: Sponsorship** | Patterns of accounts acting together | Records tying them to a funder or director | The wrong actor gets blamed |
| **A: News surge** / **B: Event surge** | More coverage of an issue | More of the thing itself, counted separately | Attention is mistaken for growth |
| **A: Timing** / **B: Cause** | One thing happened before another | A comparison that addresses rival explanations | Coincidence gets credit |
| **A: Unknown** / **B: No detected effect** | No suitable measurement | A study that measured and found no clear change | A gap or a limited null becomes "zero effect" |
| **A: Open source** / **B: Effective message** | Disclosure of who is behind it | Outcome evidence | Transparency is confused with influence |
| **A: Harm** / **B: Intent** | Evidence of a bad result | Evidence of what someone aimed to do | A side effect becomes a plot |
| **A: Calibration** / **B: Vague hedging** | A stated claim, confidence, limit and overturning test | Only "it's complicated" | Readers cannot tell what you concluded |

### Interleaved Practice Set

All scenarios below are invented.

> [!question] Problem 1: The water video  
> A video says a town's tap water is unsafe. A filter seller reposts it. The video reaches 500,000 views, local news stories about water jump, and filter sales rise the following week. A neighbor says, "The seller made up a scare and fooled the town."
>
> Split this into claims. What would you check for each?

> [!check]- Answer & Why
>
| Claim | What we have | What to check | Confidence now |
| --- | --- | --- | --- |
| The seller had a reason to spread it | It sells filters | Pricing or ads tied to the video | High for a possible motive |
| The seller made it up | A repost | Earliest upload, payment records | Unknown |
| The scare was false | Nothing about the water itself | Water tests | Unknown |
| The video drove the news surge | Both occurred | Dates, reporters' sources, new official events | Unknown |
| The town was fooled | Views and sales | Belief surveys, a comparison group, other reasons for buying | Unknown for "the town" |
>
> **Why:** A repost shows that the seller helped carry the video. It does not show who made it. Higher sales are a behavior signal, but a real water problem could also explain them.

> [!question] Problem 2: The labelled travel series  
> A foreign culture ministry openly funds a video series, and every episode says so. A one-time survey finds that 58% of viewers feel favorably toward the country, compared with 41% of non-viewers. Did the series persuade people?

> [!check]- Answer & Why  
> **Not established.** There is a 17 percentage point gap, but people who already liked the country may have been more likely to watch.
>
> - **Distribution:** The funder is disclosed. Who was reached still needs checking.
> - **Agenda:** No evidence here shows that any issue rose in news or public talk.
> - **Persuasion:** Attitude was measured, but the comparison does not isolate the series.
>
> **What would help:** Randomly invite some people to watch, then compare everyone invited with everyone not invited, before and after. A clear difference would support an effect in that audience and period.

> [!question] Problem 3: Two results, one headline  
> In a two-week experiment, a new feed ranking shows users fewer partisan posts. No clear change in partisan hostility is detected. Separately, a fact-check improves readers' accuracy on one claim, but their view of the related policy stays about the same. A headline says, "Feeds don't matter, and fact-checks fail." Correct it.

> [!check]- Answer & Why  
> **A calibrated headline:** "Feed change cut partisan exposure without a detected shift in hostility; fact-check improved accuracy."
>
> - The feed changed **exposure**. The hostility result is limited to this design, platform, audience and two-week window. Small or slower effects may remain possible, depending on the study's precision.
> - The fact-check worked on **factual belief**, at least when measured. It did not produce a clear change in **attitude**.
> - Neither result tests every feed design or every kind of correction.

> [!question] Problem 4: The identical posts  
> Two hundred accounts post the same sentence about a candidate within one hour. The posts collect 900,000 views. The rival party would benefit. Someone concludes, "The rival party ran bots that swung public opinion."
>
> How many links are in that sentence, and which has the most support?

> [!check]- Answer & Why  
> There are at least four links.
>
> 1. **The accounts coordinated.** Identical text in a short window is a meaningful clue. Confidence is moderate, though a shared petition or copy-and-share request is a rival explanation.
> 2. **The accounts were bots.** Unknown. Real people can post in unison.
> 3. **The rival party ran them.** Unknown. Benefit shows a possible incentive only.
> 4. **Opinion swung.** Unknown. There is no attitude measure or comparison, and 900,000 views is not 900,000 people.
>
> **Why:** Support for the first link does not pass down the chain to the others.

### Novel Transfer Challenge

> [!question] The egg rush  
> A grocery delivery app has a "Trending near you" shelf, built from recent orders. Here is the invented record:
>
> - **Monday:** A supplier reports a short delivery delay.
> - **Tuesday:** A neighborhood chat post says there will be "no eggs next week." Egg orders start climbing.
> - **Wednesday:** Eggs appear on the trending shelf.
> - **Thursday:** Local TV reports an "egg panic."
> - **That week:** Egg orders rise 30% in areas with the shelf and 25% in areas without it, each compared with the week before.
>
> The app launched the shelf first in dense neighborhoods, before this week. A commentator says, "The app's shelf caused the panic."
>
> Write a calibrated verdict. Include all three lenses, one rival explanation, the scope and the evidence that would change your mind.

> [!check]- Answer & Why
>
| Lens | Claim | Evidence | Gap | Confidence |
| --- | --- | --- | --- | --- |
| Distribution | The shelf did not start the rise | Orders climbed a day before eggs appeared on it | Exact order times and earlier chat activity | High, if the record is accurate |
| Distribution | The shelf added to the rise | Growth was 5 percentage points higher with it | Areas differ in density and perhaps other ways | Low |
| Agenda | TV did not start the rise, but may have extended it | Its report came after orders climbed | Orders before and after the broadcast | High on the start, unknown on extension |
| Persuasion | Many people came to believe eggs would run out | Orders rose | No belief measure | Unknown |
>
> **Verdict:** The shelf did not initiate the order rise. It may have amplified it, but the evidence for that is weak. Areas without the shelf also rose sharply, so the shelf was not necessary for a large increase there.
>
> **Rival explanations:** The supplier delay and the chat post could each have prompted orders. Dense neighborhoods might also react differently without any shelf.
>
> **Scope:** This covers one app, one product and one week.
>
> **What would change the verdict:** Randomly showing or hiding the shelf among similar users would test amplification. A clearly larger rise among those shown it would raise confidence. Tiny differences in a large, precise test would count against a meaningful effect. Records showing eggs on the shelf before orders climbed would overturn the "did not start it" claim.
>
> **Why this transfers:** Orders measure **behavior**, but they do not reveal belief. Someone might doubt the rumor and still buy eggs because they expect others to clear the shelves.

**Before you close the chapter:** for any new case, ask what was seen, what is only inferred and what record could tell them apart.
