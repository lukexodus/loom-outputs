## Chapter 2 Synthesis: How Messages Travel

**The chapter in one line:** find where a message started and how it was passed on, then claim only as much effect as the evidence shows.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    PLAN["Start: planned or uncoordinated"] --> SEED["Seeds: where the message begins"]
    INC["Incentives: who gains from spread"] --> SEED
    SEED --> HUB["Hub: one very well-connected sender"]
    SEED --> PASS["Person-to-person passing"]
    RULE["Format, app features, friction"] --> NP["n = invitations per person<br/>p = share who accept"]
    NP --> R["R = n x p"]
    R --> PASS
    PASS -->|"R above 1 over rounds"| CHAIN["Chain grows"]
    PASS -->|"R below 1"| FADE["New rounds shrink"]
    HUB --> BURST["Broadcast burst"]
    CHAIN -->|"reaches a hub"| HUB
    BURST --> REACH["Wider reach: chance of exposure"]
    CHAIN --> REACH
    REACH --> NEWS["News coverage and topic attention"]
    NEWS --> REACH
    REACH -. "not guaranteed" .-> BELIEF["Factual belief"]
    BELIEF -. "not guaranteed" .-> ATT["Attitude"]
    ATT -. "not guaranteed" .-> ACT["Behavior"]
    PROMPT["Prompts and social pressure"] --> ACT
    COMP["Matched comparison group"] --> TEST["Effect at each rung"]
    BELIEF --> TEST
    ATT --> TEST
    ACT --> TEST
```

**How to read it:** the top half explains how far a message can travel. The bottom half asks what it did to people. Reach does not answer that second question.

### Side-by-Side Discrimination Table

| Don't confuse | Use the first when… | Use the second when… | Failure if you mix them up |
| --- | --- | --- | --- |
| **Broadcast** vs **chain** | Many receive directly from one sender | Receivers become senders, round after round | You try to change many people's sharing when one hub is the weak point, or the reverse |
| **Seed** vs **hub** | You mean where the message was placed first | You mean a node that can put it before very many others | You assume every starting point is influential |
| **R** vs **running total** | You ask whether each new round is growing | You ask how many have joined so far | A shrinking campaign looks like a growing one |
| **Friction** vs **built-in nomination** | You mean the cost of passing it on | You mean a rule asking participants to invite others | You miss that nomination sets *n* and may also change *p* |
| **Views** vs **actions** | You count plays or impressions | You count people who did a named thing | "Millions watched" becomes "millions joined" |
| **Exposure, belief, attitude, behavior** | Exposure is noticing; belief is holding something true | Attitude is judging it; behavior is doing something | Evidence for one rung is used to claim another |
| **Planned** vs **deceptive** | A start was coordinated | People were misled, for example about who is behind it | Ordinary organizing gets labeled manipulation |
| **Observed** vs **caused** | Something happened after the message | It differs from what would have happened without it | Timing gets mistaken for effect |

### Interleaved Practice Set

All scenarios below are invented.

> [!question] Problem 1: "Still growing!"  
> In the Plant-a-Pot challenge, each participant films a planting and nominates 3 people. New participants by round are 100, 180, 270, 320, 290 and 200. Nominations don't overlap, and everyone after round 1 joined by nomination.
>
> The organizer says: "We're at 1,360 and still climbing. People now care more about green cities."
>
> What is wrong, and what would you expect next?

> [!check]- Answer & Why  
> **The total is rising, but the campaign is shrinking.** The ratios between rounds are 1.8, 1.5, about 1.19, 0.91 and 0.69. R fell below 1 in the last two rounds.
>
> In the latest round, 290 people sent 870 nominations and 200 were accepted, so *p* is about 23% and R = 3 × 0.23 ≈ 0.69. With 3 nominations, R stays above 1 only if more than one third accept.
>
> If R stayed at 0.69, the next round would be about 138. It could change, so treat this as a short-range estimate.
>
> **Attitude is not shown.** Posting a planting is behavior, possibly prompted by a friend's nomination. It does not show that views on green cities changed.

> [!question] Problem 2: The shop that "went viral"  
> A small soap maker's video has 500,000 views. Of these, 430,000 came directly from one large account's post. The longest handoff path is 14 deep, but only 30 people are on it. Most of the shop's sales follow that account's posts.
>
> The owner says: "14 handoffs! We're a word-of-mouth business."
>
> Classify the spread and name the business risk.

> [!check]- Answer & Why  
> **Mostly broadcast.** One sender accounts for 86% of views. The 14-step path is one thin thread and does not describe how most views happened. The overall shape has some chain passing, but the hub dominates.
>
> **Risk:** if that account stops posting about the shop, changes its terms, or loses reach through a feed change, sales could collapse.
>
> **Check next:** sales traced by source, and sales during periods without the hub's posts. Also note that 500,000 views are not 500,000 viewers or buyers.

> [!question] Problem 3: The one-tap button  
> A health office adds a one-tap share button to a clinic reminder. Each sharer reaches 20 new people. The share of recipients who pass it on rises from 4% to 7%.
>
> In a district that got the reminder, 6.5% of residents visited the clinic. In a matched district without it, 6.0% visited.
>
> (a) What happened to R? (b) What can you say about behavior?

> [!check]- Answer & Why  
> **(a)** R goes from 20 × 0.04 = 0.8 to 20 × 0.07 = 1.4. If the before-and-after difference is due to the button and conditions hold, chains that tended to shrink can now grow. A before-and-after change alone does not prove the button caused it.
>
> **(b)** The observed gap is **0.5 percentage points**. It is a possible effect of the reminder. With one district on each side, and no information on sample size or normal variation, it could be chance or another local difference.
>
> The gap also does not isolate the **button**, because it compares reminder with no reminder. And even a real rise in visits would not show that attitudes changed, since a reminder can simply prompt people who already meant to go.

> [!question] Problem 4: The petition jump  
> A video has 2 million views and its petition has 8,000 signatures. Views jumped on day 3, when a celebrity posted it and a TV segment also aired.
>
> A manager concludes: "The celebrity caused the jump, and our video persuaded 2 million people. Copy this and we'll succeed."
>
> Find three errors.

> [!check]- Answer & Why
>
> 1. **Timing does not isolate the hub.** The TV segment happened the same day. Hourly traffic and referral sources would show what came first and where viewers arrived from.
> 2. **Views are not persuaded people.** Signatures equal 0.4% of views, and views may include repeats. This ratio is not a precise share of people, and some signers may have agreed before watching.
> 3. **One success is not a base rate.** You need many similar campaigns, including the ones that went nowhere.

### Novel Transfer Challenge

> [!question] The pest warning  
> A farming cooperative wants farmers to check their fields for a new pest. It sends a 60-second voice note to 12 village leaders. A seed seller sponsors a regional radio segment that plays it to an estimated 3,000 listeners. Farmers also forward the note.
>
> - **Week 1:** each forwarder reaches 8 new farmers, and 25% of them forward it.
> - **Week 3:** after the messaging app limits forwarding, each forwarder reaches 5 new farmers, and 15% forward it.
> - **Survey of those who heard it:** 70% can name the pest.
> - **Field checks:** 40% of those who heard it checked, compared with 38% of similar farmers in a valley the campaign did not cover. Sample sizes are not reported.
>
> The coordinator writes: "Our message went viral organically and convinced farmers to act."
>
> 1. Draw up a distribution map: seeds, hubs, mechanics, incentives, agenda and top rung.
> 2. Calculate R for both weeks. Did the forwarding limit cause the change?
> 3. Rewrite the coordinator's sentence so the evidence supports it.

> [!check]- Answer & Why  
> **1. Distribution map**
>
> - **Seeds:** the 12 village leaders.
> - **Hubs:** the radio station. Some leaders *may* be hubs, but we don't know their reach.
> - **Mechanics:** a short voice note, forwarding, and a broadcast segment, giving a mixed shape.
> - **Incentives:** the seed seller may benefit from attention to the pest. That is worth disclosing and checking, but it does not show deception.
> - **Agenda:** radio may raise attention to the pest. How much is **unknown** without measuring attention against a comparison.
> - **Top rung:** field checking (behavior) was observed. An effect of the message on it has not been established.
>
> **2.** Week 1: R = 8 × 0.25 = **2**. Week 3: R = 5 × 0.15 = **0.75**. The limit plausibly added friction, but timing cannot prove it caused the whole drop. Farmers who had already heard the note, fading urgency or a change in the season could also matter. Compare similar groups with and without the limit, if such groups exist.
>
> **3.** A supported version:
>
> *"We deliberately seeded a warning through village leaders, and radio and forwarding carried it further. Forwarding grew at first (R = 2) and was shrinking by week 3 (R = 0.75). Most surveyed listeners could name the pest. Field checking was 2 points higher among listeners than in an uncovered valley, which is not enough to show that the message caused it."*
>
> The 70% figure has **no comparison**, since many farmers may already have known the name. To test this, survey belief and checking before and after in covered and matched uncovered groups, with adequate sample sizes.
