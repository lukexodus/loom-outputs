## Gain or Loss Compared With What?

### Advance Organizer

In *Two Labels, One Package*, you saw that two wordings of the same facts can draw different judgments, and you used an **outcome equivalence check** to confirm that the facts really matched.

This unit explains one way wording can do that. Words such as "discount" and "extra fee" suggest a **starting point**. Once a starting point is in place, the same price can read as good news, bad news, or nothing special.

The problem you will be able to solve is this: **given a price or result, predict whether someone will read it as a gain, a loss, or neither.**

> [!question] Entry Prediction  
> Two booths sell the same concert ticket. At both booths, you pay $50 in cash or $52 by card.
>
> - **Booth A's sign:** "Ticket $52. Pay cash and get $2 off."
> - **Booth B's sign:** "Ticket $50. Card payments add a $2 fee."
>
> At which booth is a card payer more likely to grumble? Commit to an answer and a reason before opening.

> [!check]- Answer & Why  
> **Booth B is the better prediction.** Its sign presents $50 as the normal price, so paying $52 by card reads as $2 *worse than normal*.
>
> At Booth A, $52 is presented as normal, so the card payer is simply paying the ticket price. The amount paid is $52 at both booths. What differs is the number it is compared with.

---

### Intuition to Formalism (Concreteness Fading)

#### Start concrete: one landing, two journeys

Picture two people standing on the same stair landing. One has just climbed up to it. The other has just walked down to it.

<!-- tapestry-visual:start id=ch01.it02.v1 -->
![Two people stand on the same stair landing. One climbed up from the floor below and looks pleased. The other walked down from the floor above and looks disappointed.](Attachments/ch01_it02_v1.jpg)
*Same height, different starting floors: one arrival is a rise, the other a drop.*
<!-- tapestry-visual:end id=ch01.it02.v1 -->

**How the picture maps onto the booths:**

| On the stairs | At the ticket booth |
| --- | --- |
| Height | How well off the buyer is (higher means paying less) |
| Starting floor | The price treated as normal |
| Climbing up or walking down | Reading the result as better or worse than normal |

**Where the picture breaks:** a starting floor is a physical fact, and each person really did travel. A buyer at Booth A never actually paid $52 and then got money back. The starting point exists in the buyer's mind, a sign can suggest it, and it can change without anyone moving.

#### Make it representational

Here is the outcome equivalence check for the two booths.

|  | Booth A | Booth B |
| --- | --- | --- |
| Cash payer hands over | $50 | $50 |
| Card payer hands over | $52 | $52 |
| Price presented as normal | $52 | $50 |
| Cash payer reads it as | $2 gain | no change |
| Card payer reads it as | no change | $2 loss |

The first two rows match. The last three do not.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 300" role="img" style="max-width:100%;height:auto" font-family="sans-serif" font-size="15">  
<title>Moving the reference point changes a gain into a loss (svg_diagram)</title>  
<g fill="currentColor" text-anchor="middle">  
<text x="160" y="28" font-weight="bold">Booth A: $52 is normal</text>  
<text x="480" y="28" font-weight="bold">Booth B: $50 is normal</text>  
<text x="200" y="82">cash: pay $50</text>  
<text x="90" y="244">card: pay $52</text>  
<text x="420" y="82">cash: pay $50</text>  
<text x="525" y="244">card: pay $52</text>  
<text x="320" y="286">Higher = better for the buyer. Dashed line = reference point.</text>  
</g>  
<g stroke="currentColor" stroke-width="2" stroke-dasharray="7 5">  
<line x1="30" y1="220" x2="290" y2="220" />  
<line x1="350" y1="100" x2="610" y2="100" />  
</g>  
<line x1="320" y1="45" x2="320" y2="260" stroke="currentColor" stroke-opacity="0.3" />  
<g fill="currentColor">  
<circle cx="200" cy="100" r="7" />  
<circle cx="90" cy="220" r="7" />  
<circle cx="420" cy="100" r="7" />  
<circle cx="525" cy="220" r="7" />  
</g>  
<line x1="200" y1="219" x2="200" y2="118" stroke="`#2e9d5b`" stroke-width="4" />  
<polygon points="200,108 192,123 208,123" fill="`#2e9d5b`" />  
<text x="212" y="168" fill="`#2e9d5b`" font-weight="bold">gain $2</text>  
<line x1="525" y1="101" x2="525" y2="202" stroke="`#d9534f`" stroke-width="4" />  
<polygon points="525,212 517,197 533,197" fill="`#d9534f`" />  
<text x="537" y="168" fill="`#d9534f`" font-weight="bold">loss $2</text>  
</svg>

The dots sit at the same heights on both sides. Only the dashed line moves.

#### Now the abstract rule

A **reference point** is the level a person treats as "normal", the zero from which better and worse are measured.

**Gain-loss coding** is mentally sorting a result into *gain*, *loss*, or *no change* by comparing it with that reference point. "Coding" here just means "labeling in your head."

For a buyer, where paying less is better:

$$
\text{change} = \text{reference price} - \text{price paid}
$$

For things where more is better, such as earnings or points:

$$
\text{change} = \text{result} - \text{reference level}
$$

In both cases, a positive change is a **gain**, a negative change is a **loss**, and zero is **no change**.

---

### First-Principles Mechanism & Misconceptions

#### Why a starting point matters

"$52" alone does not tell you whether you did well. To judge it, you need something to compare it with.

Perception offers a helpful parallel. The same lukewarm water feels warm to a cold hand and cool to a hot hand. Daniel Kahneman and Amos Tversky, in influential work published in 1979, proposed that people likewise evaluate outcomes largely as **changes** from a reference point.

A reference point can come from several places:

- what a sign calls the regular price
- what you paid last time
- what you expected to pay
- a goal you set
- what a friend paid for the same thing

```mermaid
flowchart LR
    A["Sign says which price is normal"] --> D["Reference point"]
    B["Past price or expectation"] --> D
    D --> E["Compare with price paid"]
    C["Price actually paid"] --> E
    E --> F["Gain: likely pleased"]
    E --> G["No change: little reaction"]
    E --> H["Loss: likely annoyed"]
```

The sign is only **one input**. A regular customer who has always paid $50 may treat $52 as a loss even under Booth A's wording.

#### Misconception: "People judge final amounts, not changes"

> [!question] Predict  
> Mia and Leo each have exactly $900 in savings today. Last week Mia had $700 and Leo had $1,100. If only final amounts mattered, how should their feelings compare? What do you expect instead?

> [!check]- Answer & Why  
> If only final amounts mattered, they should feel **the same**, since $900 equals $900. You probably expect Mia to be pleased and Leo upset.
>
> Using last week as the reference point, Mia is coded at $900 - 700 = +200$ and Leo at $900 - 1{,}100 = -200$.

**Refute:** "Only the final amount counts" cannot explain why identical final amounts can be judged differently. This savings story is a thought experiment that shows the logic. It is not measured evidence.

**Repair:** People respond to **changes from a reference point**. Final amounts still matter too: $900 may or may not cover the rent, whichever direction you came from.

#### Does knowing the name protect you?

> [!question] Predict  
> You now know the term "reference point." You reach Booth B with only a card. Will the $2 fee automatically stop feeling like a loss?

> [!check]- Answer & Why  
> **Do not count on it.** Naming a mental habit does not remove the sign or your sense of what is normal. What you *can* do is write down what you will actually pay ($52) and decide whether the ticket is worth that amount to you. That gives your decision a check, even if the fee still feels annoying.

#### Boundaries: what this rule does not tell you

- **Direction is not size.** Coding predicts gain or loss. It does not say how many people will change what they buy.
- **The sign may not take hold.** A buyer who knows that every other booth charges $50 may reject "$52" as normal.
- **Feelings are not actions.** A grumbling customer may still buy.
- **Settings differ.** A result from one survey or shop need not hold for other products, price gaps, or groups of customers. Test it again where you want to use it.

---

### Worked Example: A Four-Step Diagnosis

**Campaign:** A streaming service charged $10 a month last year. It now charges $12 and advertises: "Members enjoy a $3 saving off our $15 standard rate!"

| Step | Reasoning | Why this step matters |
| --- | --- | --- |
| 1. State what is paid | $12 a month | Separates the fact from the wording |
| 2. Find possible reference points | $15 (the advertisement) or $10 (a member's history) | There may be more than one |
| 3. Code each | $15 - 12 = +3$, a gain. $10 - 12 = -2$, a loss | Shows how the reference point decides the sign |
| 4. Predict for each group | Long-time members are likely to use $10 and see a loss. Newcomers, with no history, are more open to using $15 | The same message can land differently |

**Rival explanation to keep in mind:** a member may complain because $12 strains the budget. That concerns the final amount, not the comparison.

#### Faded example: your turn

A cinema is choosing between two signs:

- **Sign 1:** "Tickets $12. Weekday discount: $3."
- **Sign 2:** "Tickets $9. Weekend surcharge: $3." (A *surcharge* is an extra fee added on top.)

Steps 1 and 2 are done for you. Under both signs, weekdays cost $9 and weekends cost $12. Sign 1 presents $12 as normal, and Sign 2 presents $9 as normal.

> [!question] Steps 3 and 4  
> Code the weekday and weekend buyer under each sign. Then say which sign creates a loss, and for whom.

> [!check]- Answer & Why
>
|  | Weekday buyer ($9) | Weekend buyer ($12) |
| --- | --- | --- |
| Sign 1, reference $12 | $12 - 9 = +3$, gain | $12 - 12 = 0$, no change |
| Sign 2, reference $9 | $9 - 9 = 0$, no change | $9 - 12 = -3$, loss |
>
> **Sign 2 creates a loss for weekend buyers.** Sign 1 creates a gain for weekday buyers and no loss for anyone, *provided buyers accept $12 as normal*.

#### How would you test it?

The following numbers are **invented** to show the reasoning. They are not real data.

Randomly assign 400 shoppers to see Booth A's sign or Booth B's sign, 200 each. Ask everyone to imagine paying by card and to say whether the $52 is unfair.

- Booth A: 30 of 200 say unfair, or 15%.
- Booth B: 90 of 200 say unfair, or 45%.

The gap is **30 percentage points**. Relative to 15%, it is a **200% increase**. Because assignment was random and the prices matched, the wording is a strong explanation for a gap this large. The study would show a difference in *judgment*, not in actual purchases.

---

### Contrasting Cases

| Case | What happens | Reference point | Coding |
| --- | --- | --- | --- |
| **Runner 1** finishes in 55 minutes | Goal was 50 minutes | 50 minutes | Loss: 5 minutes short |
| **Runner 2** finishes in 55 minutes | Goal was 60 minutes | 60 minutes | Gain: 5 minutes to spare |
| **Phone plan** costs $30 | Old customer paid $25, new customer expected $35 | $25 versus $35 | Loss versus gain |
| **Non-example:** card price is $52 at one booth and $60 at another | Buyers prefer $52 | Not needed to explain the choice | Different final prices are enough |

The runners show that this is not only about money. Goals can act as reference points, an idea studied by Chip Heath, Richard Larrick, and George Wu (1999).

#### Two pieces of real-world evidence, read carefully

**A price label.** The economist Richard Thaler reported in 1980 that the credit card industry preferred any cash-card price gap to be called a *cash discount*, not a *card surcharge*. This fits our rule, but an industry's preference is not a controlled experiment.

**A fairness survey.** Kahneman, Knetsch, and Thaler (1986) asked separate groups about a car dealer facing a shortage of a popular model. The *list price* is the official sticker price.

| Version | Dealer's change | Judged unfair |
| --- | --- | --- |
| 1 | From list price to $200 above list | 71% |
| 2 | From $200 below list to list price | 42% |

> [!question] Read the study  
> Both dealers raised the price by $200. Why might the judgments differ? Is this an outcome-equivalent pair?

> [!check]- Answer & Why  
> **A likely reason:** many respondents treated list price as the reference point. Version 1 moves buyers from no change into a loss. Version 2 removes a gain and returns them to "normal." This is an interpretation of the pattern.
>
> **It is not outcome-equivalent.** The increases match, but the final prices differ: list plus $200 versus list. Someone could object that version 1 is judged worse simply because it costs more. The survey alone does not separate those two explanations. The booth design does, because its final prices are identical.

---

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Explain in two or three sentences how two signs with identical prices can produce different reactions.

> [!check]- Answer & Why  
> Each sign suggests a different price as normal, which can become the buyer's reference point. The buyer codes the price paid as a gain, loss, or no change relative to it. The same payment can therefore be "normal" under one sign and a loss under the other. A strong answer says both that the prices match and that the comparison level moves.

> [!question] 2. Discrimination  
> Which case is best explained by a moved reference point?
>
> - (a) A yogurt is labeled "90% fat-free" or "10% fat."
> - (b) A gym shows "$40, rising to $45 for card users" or "$45, with $5 off for cash."
> - (c) Shoppers choose a $40 gym over an otherwise identical $70 gym.

> [!check]- Answer & Why  
> **(b).** The two price pairs match, and the signs change which price is normal.
>
> (a) is **attribute framing**: one feature is described from its good or bad side. (c) involves a real difference in final price.

> [!question] 3. Novel transfer  
> A worker receives a $700 bonus. Last year's bonus was $1,000. A coworker had warned her to expect only $500. Code the bonus under each reference point. What would you need to know to predict her reaction?

> [!check]- Answer & Why
>
> - Against last year: $700 - 1{,}000 = -300$, a **loss**.
> - Against the warning: $700 - 500 = +200$, a **gain**.
> - With nothing as the starting point: $700 - 0 = +700$, a **gain**.
>
> You need to know **which level she treats as normal**. Money arriving in her account can still be coded as a loss. Guessing from "$700" alone would skip the key step.

> [!question] 4. Spiral link  
> A friend says, "A cash discount and a card surcharge are just different deals." Using the check from *Two Labels, One Package*, how would you test that claim for a particular shop?

> [!check]- Answer & Why  
> Run an **outcome equivalence check**: find what a cash payer and a card payer actually pay under each wording, for the same item with the same conditions. If both amounts match, the deals are the same and only the presentation differs. If either amount differs, your friend is right for that shop, and you cannot credit a different reaction to wording alone.

---

### Retention Anchors

**Primitives**

- **Reference point:** the level treated as normal.
- **Gain-loss coding:** labeling a result as better than, worse than, or equal to that level.

**Causal edges**

- Sign, history, expectation, or goal → reference point
- Reference point + actual result → gain, no change, or loss
- Card price shown as normal → cash reads as a discount gained
- Cash price shown as normal → card reads as a surcharge lost

**Refuted or corrected ideas**

- "Only final amounts matter." Changes from a reference point matter too.
- "The sign fixes the reference point." It is one influence among several.
- "Knowing the term protects me." Check the actual amounts.
- "One study settles every setting." Check the product, people, and measure.

**The question to carry forward:** *Gain or loss compared with what?*
