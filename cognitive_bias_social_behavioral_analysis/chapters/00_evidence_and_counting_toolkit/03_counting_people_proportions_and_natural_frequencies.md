## Counting People: Proportions and Natural Frequencies

### Advance Organizer

**Goal.** Turn any percentage claim into counts of people, draw the branching tree, and say which group each fraction is taken from.

**Prerequisite refresher.** You need only whole-number adding, subtracting, multiplying, and dividing.

**Use this when** an ad, a price sign, a group report, or a shared post gives a percentage, a rise, or a fall.

| Term | Plain meaning | Example |
| --- | --- | --- |
| **Percent (%)** | "Out of every 100" | 15% means 15 out of every 100 |
| **Proportion** | A part divided by the whole it belongs to | 150 buyers ÷ 1,000 shoppers = 15% |
| **Denominator** | The whole, written on the bottom of the fraction | The 1,000 shoppers |

> [!question] Entry Prediction  
> A drink company reports:
>
> - 40% of shoppers saw our ad.
> - 25% of the people who saw the ad bought the drink.
> - 15% of all shoppers bought the drink.
>
> **Of the people who bought the drink, what percentage saw the ad?** Commit to a number before opening the answer.

> [!check]- Answer & Why  
> **About 67%**, or 2 out of every 3 buyers. It is not 25%.
>
> The 25% describes **ad viewers**. The question asks about **buyers**, a different group with a different denominator. The worked example below shows each count.

### Conceptual Why + Worked Example

#### Why count people?

Compare two sentences:

- "25% of **ad viewers** bought."
- "67% of **buyers** saw the ad."

Both describe the same 100 people, who saw the ad **and** bought. The percentages differ because those 100 are divided by different groups.

A percentage written alone makes its group easy to lose. A **natural-frequency tree** keeps the group visible: start with a crowd of people, split it into groups, then split each group again, writing a whole-number count in every box.

Using 1,000 people is a convenience. It does not claim that exactly 1,000 people were studied, and it leaves every proportion unchanged.

#### The procedure

1. **Name the group** behind each percentage by asking "Percent *of whom*?"
2. **Start** with 1,000 people.
3. **Split once** into two groups that do not overlap and together include everyone.
4. **Split each branch** by the outcome.
5. **Check** that the end boxes add to 1,000.
6. **Read the question**, choose its denominator, then choose the part inside it.

#### Worked example: the drink ad

**Step 1: Name the groups.**

| Claim | Of whom? |
| --- | --- |
| 40% saw the ad | All shoppers |
| 25% bought | Ad viewers only |
| 15% bought | All shoppers |

**Steps 2 and 3: Split the crowd.** Saw the ad: $1000 \times 40 \div 100 = 400$. Did not see it: $1000 - 400 = 600$.

*Why first?* The 25% cannot be counted until we know how many viewers there are.

**Step 4: Split each branch.**

- Viewers who bought: $400 \times 25 \div 100 = 100$. The other 300 did not.
- All buyers: $1000 \times 15 \div 100 = 150$.
- Non-viewers who bought: $150 - 100 = 50$. The other 550 did not.

*Why subtract?* Every buyer either saw the ad or did not.

```mermaid
flowchart TD
    A["1,000 shoppers"] -->|"40% of 1,000"| B["400 saw the ad"]
    A -->|"the rest"| C["600 did not see it"]
    B -->|"25% of 400"| D["100 bought"]
    B -->|"the rest"| E["300 did not buy"]
    C -->|"150 minus 100"| F["50 bought"]
    C -->|"the rest"| G["550 did not buy"]
```

**Step 5: Check.** $100 + 300 + 50 + 550 = 1000$.

**Step 6: Read each fraction.** The picture places the same crowd in one bar.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 230" role="img" style="width:100%;height:auto;font-family:sans-serif">  
<title>Saw the ad and bought: one overlap, two denominators (svg_diagram)</title>  
<text x="140" y="30" text-anchor="middle" font-size="15" fill="currentColor">Saw the ad: 400</text>  
<path d="M20 50 V40 H260 V50" fill="none" stroke="currentColor" stroke-width="1.5" />  
<rect x="20" y="55" width="180" height="44" fill="`#4a90d9`" fill-opacity="0.25" stroke="currentColor" />  
<rect x="200" y="55" width="60" height="44" fill="`#e8943a`" fill-opacity="0.7" stroke="currentColor" />  
<rect x="260" y="55" width="30" height="44" fill="`#e8943a`" fill-opacity="0.25" stroke="currentColor" />  
<rect x="290" y="55" width="330" height="44" fill="none" stroke="currentColor" />  
<text x="110" y="82" text-anchor="middle" font-size="14" fill="currentColor">300</text>  
<text x="230" y="82" text-anchor="middle" font-size="14" fill="currentColor">100</text>  
<text x="275" y="82" text-anchor="middle" font-size="14" fill="currentColor">50</text>  
<text x="455" y="82" text-anchor="middle" font-size="14" fill="currentColor">550</text>  
<path d="M200 104 V114 H290 V104" fill="none" stroke="currentColor" stroke-width="1.5" />  
<text x="245" y="132" text-anchor="middle" font-size="15" fill="currentColor">Bought: 150</text>  
<text x="20" y="170" font-size="15" fill="currentColor">Of viewers, who bought? 100 ÷ 400 = 25%</text>  
<text x="20" y="194" font-size="15" fill="currentColor">Of buyers, who saw the ad? 100 ÷ 150 ≈ 67%</text>  
<text x="20" y="218" font-size="15" fill="currentColor">Same top number, different bottom number.</text>  
</svg>

**Refuted misconception:** "The share of buyers who saw the ad equals the share of viewers who bought." Here they are 67% and 25%.

**What about cause?** Among non-viewers, $50 \div 600 \approx 8\%$ bought, compared with 25% of viewers. Non-viewers give a comparison condition, but nothing says the ad was randomly assigned. A confound is possible: frequent store visitors might be more likely both to see the ad and to buy. "The ad worked" is a candidate mechanism, and this is a rival explanation.

#### Percentage points versus percent change

Two posts report a rise in the share of people passing on a rumor.

| Per 1,000 people | Post A | Post B |
| --- | --- | --- |
| Before | 10 (1%) | 200 (20%) |
| After | 30 (3%) | 300 (30%) |
| Extra sharers | **20** | **100** |
| Rise in percentage points | 2 | 10 |
| Percent change | **200%** | **50%** |

- **Percentage points** are the new percentage minus the old one: $3\% - 1\% = 2$ points.
- **Percent change** is the change measured against the **starting amount**:

$$
\text{percent change} = \frac{\text{new} - \text{old}}{\text{old}} \times 100
$$

For Post A, $(30 - 10) \div 10 \times 100 = 200\%$. Its denominator is the 10 original sharers, not the 1,000 people.

**Refuted misconception:** "A large percent increase means many more people." Post A has the larger percent change but adds only one fifth as many people as Post B.

### Faded Example

A message in a neighborhood chat says, "Tap water is unsafe. Everyone on our street is buying bottled." Records show:

- 20% of residents saw the message.
- 60% of those who saw it bought bottled water that week.
- 15% of those who did not see it bought bottled water.

> [!question] Fill the missing boxes  
> The first split is done. Complete (a) to (f).
>
> - Crowd: 1,000 residents
> - Saw the message: 200
> - Did not see it: 800
> - Saw and bought: (a) ___
> - Saw and did not buy: (b) ___
> - Did not see and bought: (c) ___
> - Did not see and did not buy: (d) ___
> - Share of **buyers** who saw the message: (e) ___ ÷ ___ = ___
> - Gap between viewers and non-viewers: (f) ___ percentage points, which is a ___% higher rate for viewers

> [!check]- Answer & Why
>
> - (a) $200 \times 60 \div 100 = 120$. The 60% applies only to the 200 viewers.
> - (b) $200 - 120 = 80$.
> - (c) $800 \times 15 \div 100 = 120$. The 15% applies only to the 800 non-viewers.
> - (d) $800 - 120 = 680$.
> - (e) $120 \div (120 + 120) = 50\%$. The denominator is **all 240 buyers**.
> - (f) $60 - 15 = 45$ points. Measured against 15%, $45 \div 15 \times 100 = 300\%$ higher.
>
> Check: $120 + 80 + 120 + 680 = 1000$.
>
> "Everyone is buying" does not fit the counts: 240 of 1,000 bought, which is 24%. Half of the buyers did not see the message. These records alone do not show that the message caused the gap.

```mermaid
flowchart TD
    Q["Which fraction is asked for?"] --> V["Of those who SAW, who bought?"]
    Q --> B["Of those who BOUGHT, who saw?"]
    V --> V1["Bottom number: all viewers"]
    B --> B1["Bottom number: all buyers, from both branches"]
```

### Boundary Conditions & Failure Modes

| Situation | Why the procedure breaks or misleads | Response |
| --- | --- | --- |
| "Complaints rose 80%!" | No starting amount is given | Ask "80% more than how many, out of how many?" |
| Only "25% of viewers bought" is given | The non-viewer branch is missing | The share of buyers who saw the ad cannot be found |
| Percentages come from different crowds or weeks | The branches do not belong to one tree | Keep them separate |
| A very small rate, such as 0.03% | 1,000 people gives 0.3 of a person | Use 10,000 people, giving 3 |
| "30% off, then 20% off" | The second discount uses the reduced price | Price 1,000 becomes 700, then 560: **44% off**, not 50% |

#### What a correct tree cannot tell you

- **Cause.** A tree organizes counts. Judging cause still requires a comparison condition, attention to how people got into each group, and rival explanations.
- **Effect of a reward.** Do not assume that paying people raises effort. In a field experiment by Gneezy and Rustichini (2000), students offered a small cut for collecting charity donations collected less on average than students offered no payment. That result also does not show that every reward lowers effort.
- **Protection from the label.** Knowing that denominators get swapped is not a check. Write the two counts for the fraction you are reading.
- **Reach of research findings.** Gigerenzer and Hoffrage (1995) found that count formats helped people solve certain written percentage problems. Many people still make errors. [Inference] The benefit for someone glancing at an ad or scrolling a feed may differ from the benefit in a written task.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: the gym billboard  
> 25% of residents saw a gym's billboard. 8% of those who saw it joined. 4% of those who did not see it joined. The gym announces, "Our billboard doubles sign-ups!"
>
> 1. Draw the tree for 1,000 residents.
> 2. What share of new members saw the billboard? Name the denominator.
> 3. Give the gap in percentage points and as a percent change.
> 4. Is "our billboard doubles sign-ups" established?

> [!check]- Answer & Why  
> **1.** 1,000 splits into 250 who saw and 750 who did not.
>
> - Saw: 20 joined, 230 did not.
> - Did not see: 30 joined, 720 did not.
>
> Check: $20 + 230 + 30 + 720 = 1000$.
>
> **2.** $20 \div 50 = 40\%$. The denominator is all 50 new members. This differs from the 8% of viewers who joined.
>
> **3.** $8 - 4 = 4$ points. $(8 - 4) \div 4 \times 100 = 100\%$ higher, so the viewer rate is double. That is 40 more joiners per 1,000 people in a group.
>
> **4.** No. The rate is twice as high among viewers, but there is no random assignment. A billboard near the gym would be seen mostly by nearby residents, who may join more often because the trip is short. Distance would then be a confound.

> [!question] Transfer: the "your friends shared this" label  
> A site randomly assigns users to see a scary story with or without the label "Your friends shared this." Per 1,000 users, 5 share it without the label and 25 share it with the label. A headline says, "Sharing exploded 400%, and 72% of sharers were under 25, so most young users pass it on."
>
> In the label group, 300 of the 1,000 users are under 25.
>
> 1. Check the 400% and restate it in points and people.
> 2. Test "most young users pass it on."
> 3. What does random assignment add here?

> [!check]- Answer & Why  
> **1.** $(25 - 5) \div 5 \times 100 = 400\%$, so the figure is correct. The share rose from 0.5% to 2.5%, which is **2 percentage points**, or 20 extra sharers per 1,000.
>
> **2.** It is false. Sharers under 25: $25 \times 72 \div 100 = 18$. Young users who shared: $18 \div 300 = 6\%$. The headline took "72% of **sharers** are young" and read it as a statement about **young users**. For users 25 and over, the rate is $7 \div 700 = 1\%$.
>
> **3.** Users did not choose whether to see the label, so random assignment supports the label as the cause of the difference between the two groups in this setting. It does not show **why** the label mattered (trusting friends and wanting to fit in are rival candidate mechanisms), or that other stories, sites, or audiences would respond the same way. Age was not randomly assigned, so the age gap does not show that being young causes sharing.

### Retention Anchors

**Decision triggers**

| When you see | Do this |
| --- | --- |
| A % sign | Ask "of whom?" |
| "X% of A did B" turned into a claim about B | Build the tree and count all of B |
| "Up X%" or "down X%" | Find the starting amount, points, and extra or missing people |
| Two discounts or changes in a row | Recalculate after each one |
| "So it works" | Look for a comparison condition, random assignment, and confounds |

**Invariants**

- Every proportion has a denominator.
- The two branches from a box add back to that box.
- All end boxes add to the starting crowd.
- "Of A, the share that is B" and "of B, the share that is A" use the same overlap but can have different denominators.

**Common error traps**

- Reading a fraction backward.
- Treating a large percent change as a large number of people.
- Confusing percentage points with percent change.
- Inventing a missing branch.
- Treating correct arithmetic as proof of cause.

**One-line recall:** *Of whom? Count them. Split them. Then divide.*
