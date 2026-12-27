## Small Gifts and Small Yeses

### Advance Organizer

In *Obvious Lines, Uncertain Lights*, what other people **said** moved an answer, either because it carried information or because disagreeing felt awkward. This unit looks at what happened **just before a request**:

- Someone gave you something.
- You already said yes to something smaller.

Both can change how often people agree to the next request. Agreeing to a request is called **compliance**.

The problem to solve: **when a campaign makes a move before its main request, will more people say yes than if it had simply asked?**

One refresher from *Fair Comparisons*: to learn what one thing does, compare groups that differ only in that thing.

> [!question] Entry Prediction  
> Researchers ask homeowners to put a large, ugly "Drive Carefully" sign on their front lawn.
>
> - **Group A** is simply asked.
> - **Group B** was visited about two weeks earlier by a different person, who asked them to display a 3-inch "Be a safe driver" sign.
>
> Out of every 100 people in each group, how many agree to the large sign? Write both numbers before opening the answer.

> [!check]- Answer & Why  
> About 17 in Group A (4 of 24) and 76 in Group B (19 of 25). Group B includes people whether or not they accepted the small sign.  
> [web.mit.edu](https://web.mit.edu/curhan/www/docs/Articles/15341_Readings/Influence_Compliance/Freedman_Fraser_Foot-in-the-door.pdf)  
> A tiny earlier request came before a large difference. Treat the exact size with caution: the groups were small, and whole street blocks, not individual people, were placed in each condition, so differences between neighborhoods could play a part. [web.mit.edu](https://web.mit.edu/curhan/www/docs/Articles/15341_Readings/Influence_Compliance/Freedman_Fraser_Foot-in-the-door.pdf)

### Intuition to Formalism (Concreteness Fading)

#### Scene 1: a postcard in the envelope

A charity in Zurich mailed donation letters. By random assignment, each address got no gift, a small gift (one postcard and envelope), or a large gift (four of each). The postcards showed children's paintings and were described as a gift that could be kept. [cesifo](https://www.cesifo.org/DocDL/cesifo1_wp1218.pdf)

| Letter | Donated / mailed | Per 1,000 letters |
| --- | --- | --- |
| No gift | 397 / 3,262 | about 122 |
| Small gift | 465 / 3,237 | about 144 |
| Large gift | 691 / 3,347 | about 206 |

These counts come from the study's working paper. The small gift added about 2 percentage points (roughly an 18% relative rise). The large one added about 8.5 points (roughly 70%). The paper states 17% and 75%, apparently from rounded rates [Inference]. [cesifo](https://www.cesifo.org/DocDL/cesifo1_wp1218.pdf)

#### Scene 2: a few questions about soap

A caller later asked households to let five or six men spend two hours going through their cupboards. Each condition had 36 people. [web.mit.edu](https://web.mit.edu/curhan/www/docs/Articles/15341_Readings/Influence_Compliance/Freedman_Fraser_Foot-in-the-door.pdf)

| What happened a few days earlier | Agreed to the big visit |
| --- | --- |
| No earlier call | 22% (8) |
| A call with no request | 28% (10) |
| Said yes to questions, but was never asked them | 33% (12) |
| Said yes and answered 8 soap questions | 53% (19) |

The results suggest that hearing the caller before does not explain the rise well, and that actually carrying out the small task may matter. One weakness: the no-request call was added after the other three conditions had finished, so timing is a possible confound. [web.mit.edu](https://web.mit.edu/curhan/www/docs/Articles/15341_Readings/Influence_Compliance/Freedman_Fraser_Foot-in-the-door.pdf)

#### The shared shape

```mermaid
flowchart TD
    P["One pool of people"] -->|random assignment| A["Direct ask only"]
    P -->|random assignment| B["Gift first"]
    P -->|random assignment| C["Small request first"]
    B --> B1["Feels a push to give something back"]
    C --> C1["Says yes and acts on it"]
    C1 --> C2["Feels a push to stay in line with that yes"]
    A --> A2["Main request: baseline yes rate"]
    B1 --> B2["Main request: compare with baseline"]
    C2 --> C3["Main request: compare with baseline"]
```

#### Now the names

- **Reciprocity:** the felt push to give something back after receiving a gift or favor.
- **Commitment and consistency:** a *commitment* is something you have already agreed to or done. *Consistency* is the push to act in line with it.
- **Foot-in-the-door:** a two-step method, with a small request first and a larger one later.

Foot-in-the-door is the **procedure**. Commitment and consistency is a **candidate mechanism** for why it can work.

#### The invariant rule

$$
\text{lift} = \text{yes rate with the first move} - \text{yes rate with a direct ask}
$$

Measure both rates across **everyone assigned to each group**, including people who refused the first step.

#### Worked example: the free sample

*Invented numbers.* A skincare shop randomly splits 1,000 customers. Half receive a free sample and then an offer. Half receive only the offer. Purchases are 45 of 500 and 30 of 500.

| Step | What to do | Why |
| --- | --- | --- |
| 1. Find the first move | A free sample | It comes before the main request |
| 2. Classify it | A gift, so reciprocity is a candidate | The customer received something and agreed to nothing |
| 3. Compare | 9% with sample, 6% direct | The direct ask shows what happens anyway |
| 4. Compute | +3 percentage points, a 50% relative rise | These are two different descriptions of one gap |
| 5. Name a rival | Trying the product showed customers it works | A sample carries information as well as a gift |
| 6. Test the rival | Add a group given a gift unrelated to skincare | A lift there could not come from trying the product |

The lift shows that sending the sample changed buying, within the limits of chance variation. It does **not** by itself show that reciprocity was the reason.

#### Faded example: the cup pledge

*Invented numbers.* An app randomly splits 2,000 users into two groups of 1,000.

- **Pledge group:** first asked to tap "I pledge to cut waste," then offered a reusable cup. 400 pledge, and 100 of them buy. Of the 600 who did not pledge, 20 buy.
- **Direct group:** offered the cup only. 100 buy.

The marketer reports: "25% of pledgers bought, against 10% with a direct ask."

> [!question] Complete the diagnosis
>
> 1. What is the first move, and what is the candidate mechanism?
> 2. What is wrong with the marketer's comparison?
> 3. What is the lift in percentage points and as a percent change?

> [!check]- Answer & Why
>
> 1. A small pledge before a purchase request: a foot-in-the-door attempt, with commitment and consistency as the candidate mechanism.
> 2. Pledgers chose themselves. They may already have cared more about waste, which is a confound. The direct group contains both keen and uninterested people.
> 3. The whole pledge group bought at (100 + 20) / 1,000 = **12%**, against **10%**. The lift is **2 percentage points**, or **20%** in relative terms. The reported 15-point gap mostly reflects *who* pledged.

### First-Principles Mechanism & Misconceptions

#### Why a gift can move a later choice

People learn a rule of exchange: take a favor, return a favor. Receiving without returning can feel like an open debt, and saying yes to the giver closes it [Inference].

A useful test separates "I owe *you*" from "I am in a good mood." In a lab study by Regan, a helper working for the researcher later sold raffle tickets. Participants bought 1.73 tickets on average when the helper had given them a Coke, 1.08 when the experimenter had given it, and 0.92 with no Coke. Who gave the favor mattered. [persuasion-and-influence.blogspot.com](https://persuasion-and-influence.blogspot.com/2015/01/cheers-to-that-reciprocity-effect-in.html)

#### Why a small yes can move a later choice

After you act, refusing a related request may feel like contradicting yourself. You might also start to see yourself as someone who helps with this kind of thing. Freedman and Fraser proposed ideas like these but said their data could not settle which was right. A later review argues that several processes act at once, some raising compliance and some lowering it. [web.mit.edu](https://web.mit.edu/curhan/www/docs/Articles/15341_Readings/Influence_Compliance/Freedman_Fraser_Foot-in-the-door.pdf)[slideshare](https://www.slideshare.net/slideshow/burger/2497673)

#### Misconception 1: "It is too small to matter"

> [!question] Predict  
> "One postcard or a 3-inch sign is trivial. It cannot affect a later decision." Do you agree? Which evidence would test this?

> [!check]- Refute & Repair  
> **Refute:** In randomly assigned letters, one postcard moved donations from about 122 to 144 per 1,000. In the sign study, a tiny request preceded a jump from 17% to 76%.
>
> The postcard might also have worked by drawing attention to the letter. The author raises this rival, and argues it cannot easily explain why the large gift did so much better than the small one.  
> [cesifo](https://www.cesifo.org/DocDL/cesifo1_wp1218.pdf)  
> **Repair:** Do not judge the first move by its price or effort. Ask whether it creates a felt debt or a yes that connects to the next request. Small does not mean powerless, and it does not mean guaranteed.

#### Where the effect weakens or reverses

The foot-in-the-door results below pool raw counts from many studies in Burger's 1999 review. Different rows use different sets of studies, so compare **within** a row. [slideshare](https://www.slideshare.net/slideshow/burger/2497673)

| Condition | With small request first | Direct ask |
| --- | --- | --- |
| Small request actually carried out | 41% | 28% |
| Agreed to it but did not carry it out | 39% | 34% |
| Same asker, immediately continuing the same task | 53% | 28% |
| Different asker, after a delay | 43% | 31% |
| First request was large and was refused | 24% | 38% |

Three more limits:

- **Asking again at once can backfire.** With the same asker, no pause, and a different second task, half of 24 studies found less compliance than a direct ask. [slideshare](https://www.slideshare.net/slideshow/burger/2497673)
- **Payment can weaken the small yes.** In six studies, compliance was 38% when the first step was paid, 50% when unpaid, and 43% with a direct ask. "I did it for the money" may replace "I support this" [Inference]. Adding a reward does not automatically add follow-through. [slideshare](https://www.slideshare.net/slideshow/burger/2497673)
- **Results vary by time and place.** A replication in Poland and Ukraine found an effect in Ukraine but not Poland in 2003, and no reliable effect in either in 2013. [sage.figshare.com](https://sage.figshare.com/collections/The_Foot-in-the-Door_Phenomenon_40_and_50_Years_Later_A_Direct_Replication_of_the_Original_Freedman_and_Fraser_Study_in_Poland_and_in_Ukraine/4653512)

The average effect across studies is relatively small, far below the dramatic sign result. Gifts have limits too. Falk cautions that an unrelated or unsuitable gift might do less or even harm, and repeated gifts might stop feeling like something to repay. His study did not test those cases. [slideshare](https://www.slideshare.net/slideshow/burger/2497673)[cesifo](https://www.cesifo.org/DocDL/cesifo1_wp1218.pdf)

#### Misconception 2: "I know the name, so it cannot work on me"

> [!question] Predict  
> You have just learned the word *reciprocity*. A shop assistant hands you a free drink and starts a sales pitch. Are you now protected?

> [!check]- Refute & Repair  
> **Refute:** The studies here give no evidence that knowing a label removes the pull. The drink is still in your hand, and the assistant is still the giver.
>
> **Repair:** Ask, "Would I say yes if this request had arrived with no gift and no earlier yes?" Then decide on the request itself. You may thank the giver and still say no. This check is a sensible habit, but its protective effect is untested here [Inference].

### Contrasting Cases

| Case | First move | Diagnosis | Prediction against a direct ask |
| --- | --- | --- | --- |
| A charity encloses address labels, then asks for money | Unconditional gift | Reciprocity candidate | More donors, possibly by a small margin |
| You sign a park petition; days later, you are asked to join a cleanup | Small related yes | Foot-in-the-door; consistency candidate | Somewhat more volunteers; may not appear |
| **Non-example:** "Buy a coffee, get a muffin free" | None before the choice | A price deal; the zero-price effect is a candidate | Reciprocity is a poor explanation because the muffin requires payment |
| **Non-example:** A pre-ticked donation box | None | Default effect | A higher rate is expected without any gift or earlier yes |
| **Non-example:** You finish a dull course because you paid | Money already spent | Sunk cost candidate | This concerns recovering a past cost, not answering a new small-then-large sequence |

Two questions sort most cases:

1. **What did the person receive or agree to before the main request?**
2. **Could something else produce the same behavior?**

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain how a gift and a small yes can each affect a later request. What comparison do you need?

> [!check]- Answer & Why  
> A gift can create a felt push to give back (reciprocity). A small yes is a commitment that can create a push to act in line with it (consistency). Compare with a randomly assigned group that gets only the main request, and count everyone assigned. Otherwise you cannot tell what would have happened anyway, or whether willing people selected themselves.

> [!question] 2. Discrimination  
> Classify each case:
>
> - **A:** A server leaves free mints with the bill, before the tip is chosen.
> - **B:** A site asks "Do you care about animals?" and, after you tap yes, asks for a monthly donation.
> - **C:** "Spend $50 and receive a free bag."

> [!check]- Answer & Why
>
> - **A:** Reciprocity candidate. The mints are a gift received before the choice.
> - **B:** Foot-in-the-door. A small yes precedes a larger request. Predict a modest lift at most, since tapping one button involves little action.
> - **C:** A conditional deal. You must spend to get the bag, so there is no earlier unpaid gift to repay.

> [!question] 3. Novel transfer  
> *Invented numbers.* A subscription company randomly assigns 4,000 members equally to a renewal letter with or without a free keychain. Renewals are 920 with it and 800 without. A keychain costs $1, and each renewal earns $20. Find the lift and the extra profit. Should the company expect the same result every year?

> [!check]- Answer & Why
>
> - **Rates:** 920 / 2,000 = 46%; 800 / 2,000 = 40%.
> - **Lift:** 6 percentage points, a 15% relative rise.
> - **Profit:** 120 extra renewals × $20 = $2,400. Keychains cost $2,000. Extra profit is $400, or $0.20 per letter on average.
> - **Mechanism:** Reciprocity is a candidate. Added attention to the letter is a rival.
> - **Next year:** Do not assume it repeats. An expected gift may feel less like a favor, and the thin profit disappears if the lift falls below 5 points ($1 cost / $20 per renewal). Test again with a direct-ask group.

> [!question] 4. Spiral link: *Free and 99*  
> A store can offer a snack sample free, offer it for 1 cent, or offer no sample. Later, everyone is invited to buy a full box. Which idea concerns **taking the sample**, and which concerns **buying the box**? How would you compare the groups?

> [!check]- Answer & Why  
> The **zero-price effect** predicts that noticeably more people take the free sample than the 1-cent one. **Reciprocity** predicts that receiving a free gift can raise later box purchases compared with no sample.
>
> Randomly assign all three offers and compare box purchases across **everyone** in each group. Comparing only sample takers would mix the offer's effect with who chose to take it. A free-sample lift could also reflect more people tasting the snack, so it would not prove reciprocity.

### Retention Anchors

**Primitives**

- **Reciprocity:** received something, feels a push to give back.
- **Commitment and consistency:** agreed or acted, feels a push to stay in line.
- **Foot-in-the-door:** small request, then larger request.

**Causal edges**

- Unconditional gift → possible felt debt → possibly more yeses to the giver.
- Small yes, especially acted on → possible self-consistency → possibly more yeses later.
- Immediate unrelated second ask, paid first step, or refused large first ask → the lift may vanish or reverse.

**Refuted shortcuts**

- "Tiny means irrelevant." Tiny first moves have preceded measurable changes.
- "A first step always works." Effects vary and are often small.
- "Naming it protects me." Judge the request as if it had arrived alone.

**The one habit:** find the earlier gift or yes, then ask, **"Compared with simply asking?"**

**Sources**

- [Falk, Charitable Giving as a Gift Exchange (working paper)](https://www.cesifo.org/DocDL/cesifo1_wp1218.pdf)
- [Freedman and Fraser (1966), Compliance Without Pressure](https://web.mit.edu/curhan/www/docs/Articles/15341_Readings/Influence_Compliance/Freedman_Fraser_Foot-in-the-door.pdf)
- [Burger (1999), foot-in-the-door review](https://www.slideshare.net/slideshow/burger/2497673) (only part of this hosted copy was read)
- [Replication abstract, Poland and Ukraine](https://sage.figshare.com/collections/The_Foot-in-the-Door_Phenomenon_40_and_50_Years_Later_A_Direct_Replication_of_the_Original_Freedman_and_Fraser_Study_in_Poland_and_in_Ukraine/4653512)
- [Secondary summary of Regan (1971)](https://persuasion-and-influence.blogspot.com/2015/01/cheers-to-that-reciprocity-effect-in.html)
