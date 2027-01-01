## The Follow List Remembers

### Advance Organizer

You are looking at one engine in this chapter: the **ranked feed**, which orders posts by predicted interest instead of newest first. The previous unit showed that feed experiments can return different answers. This unit examines one design difference: **did the researchers switch ranking on, or off?**

The practical problem is a common proposal during platform controversies: "Just turn the algorithm off." To judge it, you need to know what the algorithm has already left behind.

Two refreshers:

- **Loops and What They Leave Behind:** a reinforcing loop feeds itself, and what it builds up can remain after the loop is interrupted.
- **Three Feed Experiments, Three Answers:** experiments that change different things, for different lengths of time, answer different questions.

> [!question] Entry Prediction  
> Maya uses a chronological feed, which shows only accounts she follows. She switches to a ranked feed for seven weeks, then switches back. Will her feed look as it did before she started? Commit to **yes** or **no**, and give one reason.

> [!check]- Answer & Why  
> **Not necessarily.** If she followed new accounts while ranking was on, those follows are still there. The chronological feed now draws from a different list. A "yes" assumes the switch stores nothing, but your own taps can store something.

---

### Intuition to Formalism

#### Concrete: Maya's list

These numbers are invented to show the logic.

Maya follows 100 accounts, and 10 are political activists. With ranking on, the feed also shows accounts she does not follow. She likes some and follows 2 new activist accounts a week for 7 weeks. She unfollows nobody.

| Moment | Activist follows | All follows | Activist share of follows |
| --- | --- | --- | --- |
| Before | 10 | 100 | 10% |
| After 7 weeks ranked | 24 | 114 | about 21% |
| Switched back to chronological | 24 | 114 | **about 21%** |

If every account posts equally often, about 21% of her chronological feed now comes from activists. The switch changed the ordering rule. It did not edit her list.

#### Representational: a tub with a tap

Picture the follow list as a **bathtub**. The **shut tap** is ranking turned off. The **floating tokens** are followed accounts. The **drain** is unfollowing. Shutting the tap does not empty the tub, so the **level stays up**.

<!-- tapestry-visual:start id=ch07.it02.v1 -->
![A cutaway bathtub with a closed tap, still holding water and floating account tokens, with only a thin trickle leaving through the drain.](Attachments/ch07_it02_v1.webp)
*Closing the tap stops one inflow; the accounts already in the tub remain.*
<!-- tapestry-visual:end id=ch07.it02.v1 -->

**Where the analogy holds:** the tap is an inflow, the water level is a stock, and the drain is an outflow.

**Where it breaks:** ranking is not the only tap, since friends and news stories also lead you to follow accounts. Tokens are also not equal, because one account may post 50 times as often as another.

#### Abstract: the rule

A **follow list is a stock**: a quantity that builds up and stays until something removes it.

$$
\text{follows later} = \text{follows now} + \text{new follows} - \text{unfollows}
$$

The ranked-feed switch appears nowhere in the subtraction. Turning ranking off can slow new follows, but it unfollows no one.

This creates **persistent exposure**: you keep seeing content after the thing that introduced you to it has been switched off. It can produce an **asymmetric effect**: switching something on changes an outcome, while switching it off does not produce an equal change in reverse.

---

### First-Principles Mechanism & Misconceptions

#### The causal chain

```mermaid
flowchart LR
    R["Ranked feed ON"] -.->|"shows accounts not yet followed"| D["You discover an account"]
    D -->|"you tap Follow"| F[("Follow list: a stock")]
    F -->|"keeps supplying posts, ranking on or off"| S["What you see"]
    S -.->|"your reactions guide ranking"| R
    U["Unfollow"] -->|"removes from stock"| F
```

Dotted links depend on ranking. The link from **follow list** to **what you see** does not. Switching ranking off breaks the discovery loop but leaves the stored list supplying posts.

#### Worked example: a real experiment on X

In 2023, researchers randomly assigned active US-based users to a ranked or a chronological feed for 7 weeks. Because users started on different settings, this tested both switching on and switching off. [iris.unibocconi.it](https://iris.unibocconi.it/retrieve/470323d5-263d-44d1-aed2-d9dfb0c3557a/s41586-026-10098-2.pdf)

**Step 1: Compare like with like.** People had chosen their starting feed themselves, so the two starting groups may differ (a confounder). Compare only *within* a row below.

People who followed at least one account classed as conservative, per 100:

| Starting feed | Kept that feed | Switched feed | Difference |
| --- | --- | --- | --- |
| Chronological | 8.0 | 11.7 (ranking **on**) | +3.7 points |
| Ranked | 9.8 | 10.0 (ranking **off**) | +0.2 points, not detectable |

The account data cover only participants who shared their X handles. [iris.unibocconi.it](https://iris.unibocconi.it/retrieve/470323d5-263d-44d1-aed2-d9dfb0c3557a/s41586-026-10098-2.pdf)

**Step 2: Check the outcome beyond follows.** Switching ranking on shifted policy priorities and views on some current events in a conservative direction. Switching it off had no comparable effect. [iris.unibocconi.it](https://iris.unibocconi.it/retrieve/470323d5-263d-44d1-aed2-d9dfb0c3557a/s41586-026-10098-2.pdf)

**Step 3: Check the stored trace.** The researchers looked at chronological feeds, including what ranked-group users would have seen there. Those exposed to ranking had more posts from conservative accounts in that chronological view. The change had moved into the list. [iris.unibocconi.it](https://iris.unibocconi.it/retrieve/470323d5-263d-44d1-aed2-d9dfb0c3557a/s41586-026-10098-2.pdf)

**Step 4: State the limits.**

- Neither direction significantly changed partisanship or affective polarization (dislike of the other side). This study does not show that ranking drives that hostility. [iris.unibocconi.it](https://iris.unibocconi.it/retrieve/470323d5-263d-44d1-aed2-d9dfb0c3557a/s41586-026-10098-2.pdf)
- The attitude shifts appeared mainly among Republicans and Independents, with Democrats largely unaffected. This fits a conditional effect shaped by predisposition, not a message injected into everyone alike. [iris.unibocconi.it](https://iris.unibocconi.it/retrieve/470323d5-263d-44d1-aed2-d9dfb0c3557a/s41586-026-10098-2.pdf)
- The results concern one platform in one period. Another ranking system could promote different accounts, or none that people choose to follow. [iris.unibocconi.it](https://iris.unibocconi.it/retrieve/470323d5-263d-44d1-aed2-d9dfb0c3557a/s41586-026-10098-2.pdf)
- The same people were **not** switched on and later off. The authors present lasting follows as helping explain the asymmetry, and note that unmeasured differences between starting groups may also contribute. [iris.unibocconi.it](https://iris.unibocconi.it/retrieve/470323d5-263d-44d1-aed2-d9dfb0c3557a/s41586-026-10098-2.pdf)

Source: [Gauthier, Hodler, Widmer and Zhuravskaya, *Nature* (2026)](https://www.nature.com/articles/s41586-026-10098-2).

#### Misconception: "Turning off the algorithm restores the earlier state"

> [!question] Predict  
> A large experiment turns ranking **off** for long-time users and detects no change in their political attitudes. Does this show that ranking never affected those attitudes?

> [!check]- Answer & Why  
> **No.** It tests what happens when ranking is removed *now*. These users may already have followed accounts because of it.

**Refute.** A study of Facebook and Instagram during the 2020 US election replaced ranked feeds with chronological ones. Political content changed substantially, yet polarization and political attitudes showed no detectable change. That is evidence about switching off, over that period. It does not measure what earlier ranking had already built. [iris.unibocconi.it](https://iris.unibocconi.it/retrieve/470323d5-263d-44d1-aed2-d9dfb0c3557a/s41586-026-10098-2.pdf)

**Repair.** Ask two separate questions:

1. What does removing ranking change from now on?
2. What did ranking leave behind that removal does not touch?

The opposite error is also wrong. Switching off is not "doing nothing": in the X study, it raised the share of posts from news outlets among users whose feeds were captured. A changed feed is not the same as a restored person or list. [iris.unibocconi.it](https://iris.unibocconi.it/retrieve/470323d5-263d-44d1-aed2-d9dfb0c3557a/s41586-026-10098-2.pdf)

#### Faded example

Invented numbers: Jonas follows 200 accounts, including 10 that promote one political cause. With ranking on, he adds 4 such accounts a week for 5 weeks. He unfollows nobody, then switches ranking off.

**Given:** cause accounts go from 10 to $10 + (4 \times 5) = 30$. All follows go from 200 to 220.

> [!question] Your step 1  
> What share of his follows are cause accounts before, and after the switch back?

> [!check]- Answer & Why  
> Before: $10/200 = 5\%$. After: $30/220 \approx 13.6\%$. Switching back changes neither 30 nor 220, because no follow was removed.

> [!question] Your step 2  
> What would have to happen to return the list to its starting mix by removing the new accounts?

> [!check]- Answer & Why  
> He would need to unfollow the **20 added accounts**, giving $10/200 = 5\%$. This uses the drain. It restores the list, but not necessarily his attitudes, which are a separate outcome.

---

### Contrasting Cases

All three cases are hypothetical.

| Case | What happens | What remains after it stops? |
| --- | --- | --- |
| **A. State broadcaster push** | Promoted clips lead 30,000 people to follow its presenters | A follow stock that can keep delivering posts |
| **B. Subscription drive** | A news outlet uses recommended videos to gain channel subscribers | A subscriber stock, through the same mechanism with a different objective |
| **Non-example: viral clip** | 5 million views, almost no follows, then recommendations end | Little stored exposure through follows |

The non-example may still matter: someone can remember a clip. Keep these apart:

- **Persistent exposure:** the content keeps *arriving*.
- **Attitude persistence:** a change stays *in the person's head*, even without new content.

For any campaign, views alone do not tell you what will last. Ask whether it built follows, whether the accounts still post, and how quickly people unfollow.

---

### Exit Check

Answer before opening each block.

> [!question] 1. Mechanism recall  
> In three steps or fewer, explain why switching ranking off may not undo what switching it on built.

> [!check]- Answer & Why  
> Ranking shows new accounts; the user follows some; those follows stay until removed and keep supplying posts. The essential link is the **stored list**. Saying "the algorithm has lasting effects" names the result without explaining it.

> [!question] 2. Discrimination  
> Which is persistent exposure?  
> (a) Ana saw a claim once and still believes it a month later.  
> (b) Ben turned ranking off but still gets posts from a creator he followed after a recommendation.  
> (c) A clip drew huge views for two days and then vanished.

> [!check]- Answer & Why  
> **(b).** The content is still arriving. In (a), the belief persists without repeated exposure. Case (c) shows reach, with no evidence of anything lasting.

> [!question] 3. Novel transfer  
> A state-funded outlet pays for promotion for six weeks. It gets 2,000,000 views and 40,000 new followers. The platform then stops the promotion and announces, "The campaign is over." Six months later, a quarter of those new followers have left.  
> Find the follows per thousand views and the followers remaining. Then say what you can and cannot conclude.

> [!check]- Answer & Why  
> Follows per thousand views: $40{,}000 / 2{,}000{,}000 \times 1{,}000 = 20$.  
> Remaining: $40{,}000 \times 3/4 = 30{,}000$.  
> The paid inflow ended, but 30,000 of the new follows remain. If the outlet keeps posting, it has a route to those people without paying for that promotion again. You **cannot** conclude that 30,000 people see every post or were persuaded. A follow is not the same as exposure, belief or behavior.

> [!question] 4. Spiral link  
> The loop is: ranking shows an account, you follow it, you engage with its posts, and ranking shows more like it. Which part does switching off interrupt, and what does the loop leave behind?

> [!check]- Answer & Why  
> It interrupts **ranking's use of your engagement to choose what comes next**. It leaves behind the follows. Their posts can still arrive and draw engagement, even though that engagement no longer steers a ranked feed.

---

### Retention Anchors

**Primitives**

- **Follow list as a stock:** follows accumulate until removed.
- **Persistent exposure:** content keeps arriving after its route of discovery is switched off.
- **Asymmetric effect:** switching on and switching off do not produce equal and opposite changes.

**Causal edges**

- Ranking → discovery → follow → continuing exposure.
- Ranking off → a different selection rule, but no automatic unfollowing.
- Continuing exposure may affect attitudes, but exposure alone does not prove persuasion.

**Refuted shortcuts**

- "Switching off restores the earlier state." Check what was stored.
- "No effect from switching off means ranking never mattered." That tests a different change.
- "This experiment shows that ranking causes all polarization." It found no significant change in affective polarization.

**One line to carry:** when someone closes the tap, look in the tub.
