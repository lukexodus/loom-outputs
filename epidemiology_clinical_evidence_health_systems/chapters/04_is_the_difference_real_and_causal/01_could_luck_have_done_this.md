## Could Luck Have Done This?

### Advance Organizer

This chapter asks whether a difference between two groups is real and whether the treatment caused it. This unit tests the first rival explanation: **luck**.

Two ideas you already have do the groundwork:

- **Luck alone:** chance by itself makes groups differ, and small groups swing more widely than large ones.
- **Head counts:** a "cuts your risk in half!" headline should be turned back into people, such as 10 in 20 falling to 5 in 20.

A pharmacy poster says: **"New lozenge cuts lingering cough in half!"** Behind it are these counts.

| Lozenge | Still coughing on day 3 | Not coughing | Total |
| --- | --- | --- | --- |
| New | 5 | 15 | 20 |
| Usual | 10 | 10 | 20 |
| **Both** | **15** | **25** | **40** |

The ratio is real arithmetic: 5 is half of 10. The absolute difference is 25 per 100 people. But could a lozenge that does **nothing extra** have produced this table?

> [!question] Entry Prediction  
> Suppose the new lozenge works no differently from the usual one. How often would luck alone leave the two groups **5 or more people apart**, in either direction?
>
> A. Less than 1 time in 100  
> B. About 1 time in 20  
> C. About 1 time in 5  
> D. About 1 time in 2
>
> Write down your choice and one reason.

> [!check]- Answer & Why  
> **C, about 1 time in 5.** "Half as many" sounds too large to be an accident. With only 20 people per group, though, a few coughers landing in one pile rather than the other changes the headline a great deal. The next section shows how to count this.

### Intuition to Formalism

#### Step 1: Imagine a world where the lozenge does nothing

Call this the **no-effect world**. Here, each person would have ended day 3 the same way whichever lozenge they had received. Research papers call this assumption the **null hypothesis**.

In that world, 15 people were going to be coughing and 25 were not. The words "New" and "Usual" are just stickers. Any gap between the groups comes from which people happened to get which sticker.

#### Step 2: Re-deal the outcomes

You can act this world out with cards.

1. Make 40 cards, one per person. Write "coughing" on 15 and "not coughing" on 25.
2. Shuffle them thoroughly.
3. Deal 20 into a pile labelled "New" and 20 into a pile labelled "Usual".
4. Count the coughing cards in each pile and write down the gap.
5. Gather all 40 cards and repeat many times.

This is a **label-shuffling simulation**. The outcomes stay fixed, and only the group labels change.

<!-- tapestry-visual:start id=ch04.it01.v1 -->
![Outcome cards are pooled, shuffled, and dealt into a New pile and a Usual pile, whose gap is then compared.](Attachments/ch04_it01_v1.webp)
*In the no-effect world, a person's outcome stays the same and only the group label moves.*
<!-- tapestry-visual:end id=ch04.it01.v1 -->

In the picture, each card carries one person's outcome from the **pooled outcomes** into the **New pile** or the **Usual pile**. The analogy has limits. Cards cannot infect one another, and their faces cannot change with the pile. Real people can do both, especially if the lozenge actually works.

```mermaid
flowchart TD
    A["Real study: gap of 5 people"] --> B["Pool all 40 outcomes:<br/>15 coughing, 25 not"]
    B --> C["Shuffle, then deal 20 and 20"]
    C --> D["Record the gap for this shuffle"]
    D --> E{"Done many times?"}
    E -- No --> C
    E -- Yes --> F["Count gaps of 5 or more"]
    F --> G["Divide by the number of shuffles"]
```

#### Step 3: Worked example

**One shuffle.** Say the New pile gets 7 coughing cards. The Usual pile must get the other 8. The gap is 1 person. Luck made a difference, but a small one.

**Many shuffles.** Below is what 1,000 shuffles give, using the long-run shares. A real run of 1,000 would differ a little. Each person in a group of 20 is 5 percentage points.

| Gap in people | Gap in percentage points | Shuffles out of 1,000 |
| --- | --- | --- |
| 1 | 5 | 486 |
| 3 | 15 | 324 |
| **5 (the real study)** | **25** | **142** |
| **7** | **35** | **40** |
| **9** | **45** | **7** |
| **11 or more** | **55 or more** | **1** |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 340" role="img" aria-label="Bar chart of gaps made by luck alone, with gaps of 25 points or more highlighted" style="max-width:100%;height:auto;font-family:sans-serif">  
<title>Gaps made by luck alone in 1,000 shuffles (svg_diagram)</title>  
<text x="320" y="22" text-anchor="middle" font-size="16" fill="currentColor">Gaps made by luck alone, 1,000 shuffles (svg_diagram)</text>  
<line x1="50" y1="270" x2="600" y2="270" stroke="currentColor" stroke-width="1" />  
<rect x="70" y="50" width="60" height="220" fill="`#8a8f98`" />  
<rect x="160" y="123" width="60" height="147" fill="`#8a8f98`" />  
<rect x="250" y="206" width="60" height="64" fill="`#d97706`" />  
<rect x="340" y="252" width="60" height="18" fill="`#d97706`" />  
<rect x="430" y="267" width="60" height="3" fill="`#d97706`" />  
<rect x="520" y="269" width="60" height="1" fill="`#d97706`" />  
<g font-size="13" text-anchor="middle" fill="currentColor">  
<text x="100" y="43">486</text>  
<text x="190" y="116">324</text>  
<text x="280" y="199">142</text>  
<text x="370" y="245">40</text>  
<text x="460" y="260">7</text>  
<text x="550" y="262">1</text>  
<text x="100" y="290">5</text>  
<text x="190" y="290">15</text>  
<text x="280" y="290">25 (real)</text>  
<text x="370" y="290">35</text>  
<text x="460" y="290">45</text>  
<text x="550" y="290">55+</text>  
<text x="320" y="318">Gap between piles (percentage points, either direction)</text>  
<text x="415" y="150">Orange bars: 190 of 1,000 shuffles</text>  
</g>  
<path d="M250 175 L250 165 L580 165 L580 175" fill="none" stroke="`#d97706`" stroke-width="2" />  
</svg>

**Count the gaps at least as large as the real one:**

$$
142 + 40 + 7 + 1 = 190
$$

$$
p = \frac{190}{1000} = 0.19
$$

**Why each choice was made:**

- **"At least as large," not "exactly":** a gap of 35 or 45 points would be even more striking than 25, so it belongs in the count.
- **Either direction:** you would also have noticed if the new lozenge had done much *worse*.
- **Divide by all shuffles:** this turns a count into a long-run share.

#### Step 4: The general rule

The **p-value** is the share of no-effect shuffles that give a gap at least as large as the real one.

$$
p = \frac{\text{shuffles with a gap at least as large as the real gap}}{\text{all shuffles}}
$$

Read it as a **surprise meter**:

| p-value | What the no-effect world says about your gap |
| --- | --- |
| Large, such as 0.50 | "I make gaps like this all the time." |
| Middling, such as 0.19 | "I make these fairly often, about 1 time in 5." |
| Small, such as 0.001 | "I very rarely make this, about 1 time in 1,000." |

**Smaller p means more surprise** if there were no effect. It is not the size of the gap, so always report the gap beside it.

#### Faded example: your turn

A stall claims: **"Herbal tea cuts next-day fever by 75%!"** With tea, 1 of 8 people still had fever. Without it, 4 of 8 did.

| Gap between piles, in people | Shuffles out of 1,000 |
| --- | --- |
| 1 | 718 |
| 3 | 256 |
| 5 | 26 |

> [!question] Fill in the blanks
>
> 1. The card deck has ___ "fever" cards and ___ "no fever" cards.
> 2. The real gap is ___ people.
> 3. The rows that count are ___.
> 4. $p = $ ___
> 5. In one sentence, what does this p-value say?

> [!check]- Answer & Why
>
> 1. **5 fever, 11 no fever.** The deck pools both groups.
> 2. **3 people** (4 minus 1).
> 3. **Gaps of 3 and 5**, because both are at least as large as the real gap.
> 4. $p = (256 + 26)/1000 = 0.282$, or about **0.28**.
> 5. If the tea did nothing, luck alone would give a gap this large or larger about 28 times in 100.
>
> The headline is bigger than the lozenge's (75% against 50%), yet luck produces this result *more* often. The groups are tiny.

### First-Principles Mechanism & Misconceptions

#### Why shuffling works, and where it stops

If the treatment does nothing, a person's outcome does not depend on the label. So other ways of handing out the labels show what else chance could have produced. That argument has conditions.

| Condition or limit | Why it matters |
| --- | --- |
| Chance decided who landed in which group | If something else steered people into groups, the shuffle does not copy it. Later units deal with this. |
| One person's outcome does not spread to another | In a household outbreak, people share errors and fates. Shuffling them as separate cards can make luck look weaker than it is. |
| The comparison was chosen in advance | Check 20 outcomes of a useless treatment and you should expect about one to reach $p \le 0.05$. |
| Only luck is being tested | A small p-value does not tell you *what* made the difference. |

Published p-values often come from a formula instead of shuffling. They ask the same kind of question: how often would a no-effect world give a result at least this extreme?

You will also see **"statistically significant."** This usually means only that $p$ fell below a chosen line, often 0.05. The line is a habit of the field, not a law of nature.

#### Misconception 1: "p = 0.05 means a 5% chance the result is a fluke"

> [!question] Predict  
> Researchers test 1,000 treatment ideas. Suppose 100 really work and 900 do nothing. Studies detect 80 of the 100 working ones. Of the useless ones, 5% still reach $p \le 0.05$ by luck. Among all results that reach that line, what share are flukes?

> [!check]- Answer & Why  
> **About 36%, not 5%.**
>
|  | Reaches $p \le 0.05$ | Does not | Total |
| --- | --- | --- | --- |
| Really works | 80 | 20 | 100 |
| Does nothing | **45** | 855 | 900 |
| **Total** | **125** | 875 | 1,000 |
>
> $$
> \frac{45}{125} = 0.36
> $$

**Refute.** The 5% and the 36% use different denominators.

- **Down the truth row:** of 900 useless treatments, 45 reach the line. That is 5%, and it is what the threshold controls.
- **Across the results column:** of 125 results that reach the line, 45 are useless. That is 36%, and it is what people *think* they are reading.

You have met this switch before. A test's specificity is read down the truth, while its positive predictive value is read across the results.

**Repair.** A p-value *starts by assuming* there is no effect, so it cannot also tell you the chance of that assumption. The share of flukes depends on the base rate of good ideas. If only 10 of 1,000 ideas work and 8 are detected, about 50 flukes join them, so roughly 86% of "significant" results are flukes.

#### Misconception 2: "Not significant proves there is no effect"

> [!question] Predict  
> The lozenge study gave $p = 0.19$. Now imagine the same percentages with 200 per group: 50 of 200 against 100 of 200 still coughing. What happens to p?

> [!check]- Answer & Why  
> **It becomes tiny, well below 1 in 10,000.** The gap is still 25 percentage points, but large groups rarely drift that far apart by luck.

**Refute.** $p = 0.19$ says that a no-effect world *could easily* produce the gap. It does not say that only a no-effect world could. A lozenge that truly halves lingering cough could also produce 5 against 10. In fact, most studies with only 20 per group would fail to reach 0.05 for an effect of that size.

**Repair.** Read a large p-value as **"this study cannot rule out luck."** Do not read it as "the treatment does nothing."

A related point: if 10,000 shuffles never match your gap, report $p$ as less than about 1 in 10,000, not as zero.

### Contrasting Cases

|  | A: Lozenge | B: Reminder texts | C: Screening | Non-example: testimonials |
| --- | --- | --- | --- | --- |
| Group sizes | 20 and 20 | 200 and 200 | 1,000 and 1,000 | 50 users only |
| Counts | 5 vs 10 coughing | 30 vs 50 missed visits | 3 vs 6 deaths from the disease | 45 felt better |
| Headline | "Cuts cough 50%" | "Cuts no-shows 40%" | "Halves deaths" | "90% success" |
| Absolute gap | 25 per 100 | 10 per 100 | 3 per 1,000 | No comparison |
| p-value | About 0.19 | About 0.02 | About 0.5 | Shuffling cannot give one |
| Reading | Luck does this fairly often | Luck rarely does this | Luck does this about half the time | There are no labels to shuffle |

What to notice:

- **The boldest headline is not the most surprising result.** B claims less than A or C, but luck has a harder time producing it.
- **Large groups can still have few events.** C has 2,000 people but only 9 deaths. Picture each death card falling into one pile or the other like a coin flip. A 6 to 3 split, or one more lopsided, is ordinary.
- **C does not show that screening saves lives, or that it fails to.** These counts cannot separate a benefit from luck.
- **The non-example has one group.** A p-value of this kind needs a comparison.

### Exit Check

Answer from memory before opening each box.

> [!question] 1. Mechanism recall  
> Explain to a friend how to get a p-value by shuffling. Say what stays fixed, what changes, and what you count.

> [!check]- Answer & Why  
> Pool all the outcomes. Keep the outcomes and group sizes **fixed**. Shuffle **which group** each outcome belongs to, and record the gap. Repeat many times. The p-value is the share of shuffles with a gap at least as large as the real one.
>
> This works because, if the treatment does nothing, the group label has no power over the outcome.

> [!question] 2. Discrimination  
> A study reports $p = 0.03$. Which reading is correct?
>
> A. There is a 3% chance the treatment does nothing.  
> B. If the treatment did nothing, a gap at least this large would arise about 3 times in 100.  
> C. There is a 97% chance the treatment works.  
> D. The treatment group did 3 percentage points better.

> [!check]- Answer & Why  
> **B.** It starts in the no-effect world and asks how often that world makes such a gap. A and C read the number backwards, as a chance about the truth. D confuses the p-value with the absolute difference.

> [!question] 3. Novel transfer  
> A health insurer gave 60 members a card that removes the clinic fee, while another 60 kept paying. Visits for minor complaints were made by 18 card holders and 12 fee payers. Chance decided who got a card. In 1,000 shuffles, 290 gave a gap at least this large in either direction. A manager says, "p = 0.29, so free visits do not change behaviour. Roll out the card." Judge the claim.

> [!check]- Answer & Why  
> The gap is 30 per 100 against 20 per 100, a difference of **10 per 100**. A no-effect world makes a gap that large about 29 times in 100, so luck is a live explanation.
>
> The manager's conclusion does **not** follow. The study cannot rule out luck, and it also cannot rule out that free visits raise use. Before a rollout, that possibility matters for the budget, because price can change demand. A sensible reply is "unsettled; we need more members or more data."

> [!question] 4. Spiral link: small groups  
> Two studies both find 25% against 50% still coughing. Study X has 8 per group and Study Y has 80 per group. Without calculating, which has the smaller p-value, and why?

> [!check]- Answer & Why  
> **Study Y.** Small groups wobble more, so shuffling 16 cards often creates large percentage gaps. With 160 cards, the two piles usually end up much closer. The same 25-point gap is therefore far more surprising in Y.

### Retention Anchors

**Primitives**

- **No-effect world:** each person's outcome is the same whichever group they were in.
- **Label shuffling:** keep the outcomes, re-deal the group labels, record the gap, and repeat.
- **p-value:** how often luck alone gives a gap at least this large.

**Causal edges**

- Larger gap, with the same groups → smaller p.
- Larger groups, with the same percentages and a real gap → less wobble to explain it → smaller p.
- Small groups or few events → luck makes big ratios easily.
- Rarer true effects among tested ideas → more flukes among "significant" results.

**Refuted**

- ~~p = 0.05 means a 5% chance of a fluke.~~ It is about how often a no-effect world gives such a gap.
- ~~Not significant means no effect.~~ It means luck has not been ruled out.
- ~~A dramatic ratio cannot be luck.~~ Check the head counts and shuffle.

**The one question to carry:** *If this did nothing, how often would I see a gap this big anyway?*
