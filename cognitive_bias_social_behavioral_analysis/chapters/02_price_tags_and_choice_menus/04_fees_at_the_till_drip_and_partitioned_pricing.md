## Fees at the Till: Drip and Partitioned Pricing

### Advance Organizer

**Where you are:** Chapter 2, *Price Tags and Choice Menus*. In the anchoring unit, a number seen first pulled later estimates toward it. Here the first number is part of the real price, but not all of it.

**What you already have:** You can count people as "so many out of every 100", check that two offers lead to the same outcome, and separate what people *did* from a proposed reason *why*.

**The problem this solves:** A seller can charge the same total in different ways. You need to predict which way will sell more, and say when that prediction could fail.

> [!question] Entry Prediction  
> Two groups shop for the same concert seat. Both pay $46 if they buy.
>
> - **Group A** sees "$46" from the first screen.
> - **Group B** sees "$40", then a $6 fee appears at checkout.
>
> Which group buys more often: A, B, or neither? Write down your choice and one reason before opening the answer.

> [!check]- Answer & Why  
> **B** is the better prediction. Group B decides which seat to pursue while looking at $40. By the time $46 appears, they have already picked a seat, and backing out means more searching. Some do quit at checkout, but in the large experiment described below, late fees still produced more purchases overall.
>
> If you said "neither, because the total is the same", you assumed every shopper works from the total. The evidence below tests that.

---

### Concrete-to-Abstract Model

#### Three ways to charge $46

| Version | What the shopper sees |
| --- | --- |
| **All-in** (one price with every required charge included) | $46 from the start |
| **Split, shown together** | $40 + $6 service fee, side by side |
| **Split, revealed late** | $40 while choosing, then + $6 at checkout |

The money leaving the shopper's pocket is identical. What differs is **what is in front of them while they decide**.

#### Experiment 1: the fee is visible, but is it added?

In a 1998 study, Morwitz and colleagues showed people split prices and later asked them to recall the total cost. Judging by the answers, about 23% ignored the fee, about 55% used a rough shortcut, and only about 22% worked out a total close to the true one. [business.columbia.edu](https://business.columbia.edu/sites/default/files-efs/pubfiles/26031/Morwitz%20Greenleaf%20Shalev%20Johnson%20JCP%2015%2000002%20R1%20April%2019%202015%20.pdf)

| Out of every 100 shoppers shown a split price | What they appeared to do |
| --- | --- |
| About 23 | Remembered only the base price |
| About 55 | Landed somewhere using a shortcut |
| About 22 | Came within 5% of the real total |

Split prices in this research also raised what people were willing to bid in auctions. [business.columbia.edu](https://business.columbia.edu/sites/default/files-efs/pubfiles/26031/Morwitz%20Greenleaf%20Shalev%20Johnson%20JCP%2015%2000002%20R1%20April%2019%202015%20.pdf)

#### Experiment 2: a supermarket shelf

In some places, sales tax is left off the shelf tag and added at the register. Researchers (Chetty, Looney and Kroft) added a second figure to some real supermarket tags, showing the price with tax included. Demand for those products fell by about 8% on average. The tax had not changed. It had only become easier to see. [business.columbia.edu](https://business.columbia.edu/sites/default/files-efs/pubfiles/26031/Morwitz%20Greenleaf%20Shalev%20Johnson%20JCP%2015%2000002%20R1%20April%2019%202015%20.pdf)

#### Experiment 3: the fee arrives late

The ticket resale site StubHub ran a **field experiment**, meaning a test on real customers spending real money. Half of US users were randomly assigned to see only the list price until checkout, and the other half saw all-inclusive prices. [haas.berkeley.edu](https://newsroom.haas.berkeley.edu/research/buyer-beware-massive-experiment-shows-why-ticket-sellers-hit-you-with-hidden-fees-drip-pricing/)

- The late-fee group spent about 21% more and was 14% more likely to complete a purchase. That 14% is a relative change, not 14 percentage points. [haas.berkeley.edu](https://newsroom.haas.berkeley.edu/research/buyer-beware-massive-experiment-shows-why-ticket-sellers-hit-you-with-hidden-fees-drip-pricing/)
- Among buyers, the late-fee group bought tickets about 5% more expensive. [haas.berkeley.edu](https://newsroom.haas.berkeley.edu/research/buyer-beware-massive-experiment-shows-why-ticket-sellers-hit-you-with-hidden-fees-drip-pricing/)

So late fees changed both **whether** people bought and **what** they bought.

#### Now the names

- **Price salience:** how strongly a price, or one part of it, stands out at the moment of choosing.
- **Partitioned price:** a total split into a base price plus one or more required charges. The parts may appear together.
- **Drip pricing:** required charges revealed in stages, after the shopper has started buying. (Some writers also count optional extras. This unit focuses on required ones.)

Picture the buyer moving along a ticket counter. The **headline price** is large where the seat gets picked. The **fee tags** come into view only near the **till**, the place where you pay.

<!-- tapestry-visual:start id=ch02.it04.v1 -->
![A buyer at a ticket counter chooses a seat beside a large 40 dollar tag, while small fee tags totaling 6 dollars sit out of sight near the till, giving a real total of 46 dollars.](Attachments/ch02_it04_v1.jpg)
*The seat is picked at $40; the other $6 shows up where payment happens.*
<!-- tapestry-visual:end id=ch02.it04.v1 -->

#### The structure underneath

```mermaid
flowchart TD
    S["Same real total: $46"] --> A["All-in: $46 first"]
    S --> P["Partitioned: $40 + $6 together"]
    S --> D["Drip: $40 first, $6 later"]
    A --> A2["Full total is in view while choosing"]
    P --> P2["Fee may be ignored or under-added"]
    D --> D2["Choice is made on $40"]
    D2 --> D3["Fee appears; restarting takes effort"]
    P2 --> R["Choice rests on a cost below $46"]
    D3 --> R
    R --> O["Predicted: more purchases or pricier picks than all-in"]
```

$$
\text{real total} = \text{headline price} + \text{all required fees}
$$

**The invariant** (the part that stays true across settings): first find the real total, then find the number the shopper is actually using when they choose. A gap between them is where the effect can arise.

#### Why might it happen? Candidate mechanisms

The experiments show that the price format **caused** a change in behavior. The reasons are less settled, and more than one may act at once.

1. **Anchoring.** The shopper starts from the base price and adjusts upward too little for the fee. [business.columbia.edu](https://business.columbia.edu/sites/default/files-efs/pubfiles/26031/Morwitz%20Greenleaf%20Shalev%20Johnson%20JCP%2015%2000002%20R1%20April%2019%202015%20.pdf)
2. **Plain neglect.** The fee stands out so little that it never enters the sum.
3. **Effort and inertia.** At checkout, the true total is visible, but starting the search again is work.

Notice that mechanism 3 can operate even in a shopper who adds perfectly.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: the upgrade that looks cheaper

A ticket site adds a 15% fee. Ana can choose an upper seat (base $40) or a lower seat (base $60). She has $65. Compare an all-in screen with a drip screen.

**Step 1: Total both versions.**

| Seat | All-in screen | Drip screen, early | Fee at checkout | Real total |
| --- | --- | --- | --- | --- |
| Upper | $46 | $40 | $6 | $46 |
| Lower | $69 | $60 | $9 | $69 |

*Why:* This is the outcome equivalence check. If the real totals differed, the price itself could explain any difference in behavior.

**Step 2: Note when each part appears.** All-in shows everything at once. Drip shows the fee after Ana has picked a seat.

*Why:* A fee can only shape a choice if the shopper has it when choosing.

**Step 3: Find the numbers Ana compares.**

- All-in: $46 against $69. The upgrade costs $23, and the lower seat is over her $65.
- Drip: $40 against $60. The upgrade looks like $20, and the lower seat appears affordable.

*Why:* The drip screen shrinks both the price and the gap between seats.

**Step 4: Predict.** Across many shoppers like Ana, expect the drip screen to produce more purchases and more lower-seat picks. This is a claim about proportions, not a promise about Ana. She may well quit at $69.

**Step 5: Name a test.** Randomly assign shoppers to the two screens and compare how many buy and which seat they buy. If the two groups behaved the same, the prediction would fail for this setting.

#### Your turn: the two-night stay

Assume two identical rooms in a market with no all-in pricing rule.

- **Hotel P** shows $80 per night. On the last screen it adds a required $15 resort fee per night and a one-time $20 cleaning fee.
- **Hotel Q** shows "$200 for two nights, everything included".

> [!question] Faded Step  
> Step 1 is started for you: for two nights, Hotel P's early screen suggests $160.
>
> 1. What is Hotel P's real total?
> 2. Which hotel *looks* cheaper at the moment of choosing, and which *is* cheaper?
> 3. What do you predict, compared with what version of Hotel P?
> 4. Give one mechanism and one rival to it.

> [!check]- Answer & Why
>
> 1. $160 + (2 × $15) + $20 = **$210**.
> 2. P looks cheaper ($160 against $200) but costs **$10 more**.
> 3. More shoppers should choose P than if P showed "$210 for two nights" from the start. The right comparison is P against itself, so that only the presentation changes. Comparing P with Q alone would leave other differences between the hotels as possible confounds.
> 4. One mechanism is anchoring on $80 with too little upward adjustment. A rival is that shoppers do see $210 at the end but stay because searching again takes effort. To separate them, you could ask shoppers for the total at the moment they buy. Accurate totals would count against a mistaken-sum explanation.

#### Misconception repair

**"Shoppers always add up every fee before deciding."** In Experiment 1, only about 22 in 100 appeared to reach a close total. In Experiment 3, late-fee shoppers did not even have the full figure when they first chose. Some shoppers do add carefully. The mistake is the word *always*.

**"Once you know the trick, it stops working on you."** Experienced StubHub users spent less than newcomers in the late-fee group, so experience seemed to matter. Yet those with ten or more visits still spent 15% more than comparable users who saw full prices. That study measured experience, not whether people could name "drip pricing", but it gives no reason to treat familiarity as protection. A safer habit is to act: get to the final total for each option **before** comparing. [haas.berkeley.edu](https://newsroom.haas.berkeley.edu/research/buyer-beware-massive-experiment-shows-why-ticket-sellers-hit-you-with-hidden-fees-drip-pricing/)

**"Real money is at stake, so people will do the math."** Experiments 2 and 3 involved real purchases, and the effects still appeared. A reward for being accurate does not guarantee the effort needed to be accurate. It can still help: larger fees tend to get more notice.

**"Splitting a price always raises sales."** It does not. Research reviews describe large surcharges weakening or even reversing the effect. Buyers also look more carefully at surcharges from low-reputation sellers. A result from one ticket site or lab task does not transfer at the same size to every market. [business.columbia.edu](https://business.columbia.edu/sites/default/files-efs/pubfiles/26031/Morwitz%20Greenleaf%20Shalev%20Johnson%20JCP%2015%2000002%20R1%20April%2019%202015%20.pdf)

**A note for reading real campaigns:** laws can remove the late reveal. In the United States, since May 12, 2025, sellers of live-event tickets and short-term lodging have had to show the total price upfront. The StubHub experiment dates from before that rule. Check what a shopper actually sees in the market you are diagnosing. [ftc](https://ftc.gov/business-guidance/resources/rule-unfair-or-deceptive-fees-frequently-asked-questions?guide=booking)

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In three or four sentences, explain to a friend why the same total can produce more purchases when the fee arrives late. Include how you would test it.

> [!check]- Answer & Why  
> A strong answer links these points:
>
> - At the time of choosing, the base price stands out and the fee is absent, so the offer looks cheaper than it is.
> - When the fee appears, some shoppers leave, but others continue, whether because they misjudge the total or because restarting takes effort.
> - The test is to randomly assign shoppers to all-in or late-fee screens with identical real totals, then compare purchase rates and choices.
>
> "People are bad at math" is not enough. It does not explain why **timing** matters.

> [!question] 2. New case: dinner delivery  
> App X shows a meal at $9. At checkout it adds $3 delivery and $2 service. App Y shows "$13, everything included". The food and delivery are identical.
>
> Diagnose the campaign. Which app is dearer, what will shoppers likely do, and what would you need to check?

> [!check]- Answer & Why
>
> - **Totals:** X costs $9 + $3 + $2 = **$14**, so it is $1 dearer than Y.
> - **Format:** X uses drip pricing. The $9 is salient at the time of choosing.
> - **Prediction [Inference]:** More people will start an order on X, and X will likely keep more of them than it would by showing $14 upfront. Some may add pricier dishes, since the early total looks low.
> - **Mechanisms:** anchoring or neglect of fees, plus effort and inertia after building a basket.
> - **Check:** Whether users already expect these fees, how easy it is to switch apps, and whether a random-assignment comparison shows the difference. Regular users may adjust partly, so do not assume the StubHub percentages apply.

> [!question] 3. Find the boundary  
> A seller with no reviews lists a phone case as "$5 + $25 shipping", with both figures side by side. Would you confidently predict it outsells an identical "$30 delivered" listing?

> [!check]- Answer & Why  
> **No.** This is partitioned pricing, not drip pricing, because both parts appear together. The fee is five times the base price, so it is hard to miss, and the unknown seller gives buyers reason to look closely. They may also judge the fee unfair. The effect could shrink, vanish or reverse. You would need a comparison to know which.

---

### Retention Anchors

**Core primitives**

- **Price salience:** which price stands out when the choice is made.
- **Partitioned price:** base price + required charges.
- **Drip pricing:** required charges revealed in stages.

**Diagnosis routine**

1. Total every version.
2. Mark when each part appears and how easy it is to see.
3. Identify the number in use at the moment of choosing.
4. Predict the direction, then name a mechanism, a rival and a test.

**Causal edges**

- Fee less visible → felt cost can fall below real cost → more purchases.
- Fee revealed late → choice made on the base price → pricier picks become more likely.
- Choice already made → restarting takes effort → some continue despite the higher total.

**Boundary conditions**

- Effects vary with fee size, how hard the fee is to calculate, trust in the seller and shoppers' expectations.
- Knowing the name of the tactic is not the same as working out the total.
- The same total does not guarantee the same behavior, and a split price does not guarantee a higher sale.
