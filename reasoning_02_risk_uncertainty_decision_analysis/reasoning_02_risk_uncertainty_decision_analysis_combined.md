# Reasoning 02 - Risk, Uncertainty & Decision Analysis

## Syllabus

### Numbers and Code You Will Reason With
- Out of How Many? Proportions and Percentages
- Multipliers, Compounding and Roots
- Mean, Weighted Mean and Median
- First Programs: Variables and Loops
- Making Chance Happen in Code
- Thousands of Runs: Lists, Functions and Histograms

### Decisions as Trees
- Choices, Chances and Consequences
- Drawing a Decision Tree
- Good Decision, Bad Outcome
- Known Chances, Contested Chances and Missing Branches

### Counting Futures: Probability, Expected Value and the First Ruin Bet
- Probability as a Share of Futures
- Multiplying Along Paths, Adding Across Them
- Expected Value from Repeated Plays
- Rolling Back the Tree
- Flip Points: How Wrong Can a Number Be?
- The Ruin Bet: Great Average, Shrinking Players

### Calibration: Testing Your Own Confidence
- Your First Calibration Test
- Calibration Tables
- Reference Classes and Base Rates
- Scoring Forecasts with the Brier Score
- Breaking Down and Combining Forecasts

### Bayesian Updating from Counts
- Among the Alarms, How Many Are Real?
- Deriving Bayes' Rule
- Odds and Likelihood Ratios
- Chains of Evidence and Echoes
- Learning a Failure Rate from a Short Record

### Ergodicity: One Life Is Not the Average
- Crowd Average Versus Lifetime Average
- Growth Along One Path
- Ruin and Repeated Exposure
- How Much to Stake
- Sharing Risk and Hidden Common Causes

### Fat Tails and Extreme Events
- Why Many Small Pushes Make a Bell
- Spread and Sigma Claims
- Fat Tails and Power Laws
- When the Average Will Not Settle
- What Fattens a Tail
- Reading Tail Summaries

### Formal Decision Rules
- Risk Attitude and Certainty Equivalents
- Utility and Expected Utility
- What Is Information Worth?
- Choosing Without Trustworthy Odds
- Irreversibility, Precaution and Staged Bets

### Auditing High-Stakes Memos Unaided
- Reconstructing the Real Decision
- Auditing Probabilities and Evidence
- Stress-Testing for Ruin and Tails
- Writing a Defensible Verdict
- Capstone: Unseen Memos, No Scaffolding

---

# Numbers and Code You Will Reason With

## Out of How Many? Proportions and Percentages

## Out of How Many? Proportions and Percentages

### Advance Organizer

**Where you are:** This is the first unit of Reasoning 02. Later you will judge forecasts, strategic bets and policy risk memos, and all of them lean on percentages.

**What you need:** Calculator arithmetic, including decimals. For example, $30 \div 40 = 0.75$.

**The problem this solves:** A memo can say "75%" and be completely accurate, yet leave you believing something false because you guessed the wrong group. By the end, you should be able to turn any percentage into a count of cases and say which group those cases come from.

> [!question] Entry Prediction  
> A memo on emergency generators says: "10% of Supplier A's units failed last year. 2% of Supplier B's units failed."
>
> Which supplier delivered **more failed units**: A, B, or can you not tell? Commit to an answer and a reason before opening the next box.

> [!check]- Answer & Why  
> **You cannot tell.** You do not know how many units each supplier delivered.
>
> Suppose A delivered 20 units and B delivered 1,000. Then A had 2 failures and B had 20.
>
> The percentages do tell you something else: a unit from A failed more often (100 out of every 1,000, against 20 out of every 1,000). "Which failed more often?" and "which produced more failures?" are different questions. Also, A's figure rests on only 2 failures, so treat it as rough.

### Concrete-to-Abstract Model

#### A grounded case: one group of homes, three percentages

A town has 1,000 homes. A flood hits 40 of them. The town's records show:

|  | Uninsured | Insured | Total |
| --- | --- | --- | --- |
| **Flooded** | 30 | 10 | 40 |
| **Not flooded** | 570 | 390 | 960 |
| **Total** | 600 | 400 | 1,000 |

Look only at the **30 homes that were both flooded and uninsured**. All three statements below are true:

- 3% of **all homes** were flooded and uninsured.
- 75% of **flooded homes** were uninsured.
- 5% of **uninsured homes** were flooded.

The 30 never changes. What changes is the group you compare it with.

**Same part, different wholes**

```mermaid
flowchart LR
    P["The part: 30 homes, flooded and uninsured"]
    P -->|"out of all 1,000 homes"| A["3% : 30 in every 1,000 homes"]
    P -->|"out of the 40 flooded homes"| B["75% : 750 in every 1,000 flooded homes"]
    P -->|"out of the 600 uninsured homes"| C["5% : 50 in every 1,000 uninsured homes"]
```

#### Naming the pieces

A **proportion** is a part compared with the whole group it belongs to:

$$
\text{proportion} = \frac{\text{part}}{\text{whole}}
$$

The **part** is the cases you are counting. The **whole** is every case in the group you are counting from, *including the part*.

#### One proportion, four forms

| Form | How to get it | 30 out of 40 |
| --- | --- | --- |
| **Fraction** | part over whole | $30/40$ |
| **Decimal** | part ÷ whole | $0.75$ |
| **Percent** ("per hundred") | decimal × 100 | $75\%$ |
| **Count out of 1,000** | decimal × 1,000 | 750 out of 1,000 |

To go backwards from a percent, divide by 100: $75\% = 75 \div 100 = 0.75$.

Watch small percentages. $0.5$ is $50\%$, but $0.5\%$ is $0.005$, which is only 5 out of 1,000.

#### Natural frequency

A **natural frequency** is a plain count of cases out of a stated group: "750 out of every 1,000 flooded homes were uninsured."

It is useful because the group is written into the sentence. The 1,000 is an **imagined** crowd of the same kind of case. The town did not have 1,000 flooded homes. It had 40.

> **The invariant:** Every percentage is a share **of** some group. Restate it as "___ out of every 1,000 ___", and fill in **both** blanks.

### Worked → Faded Practice + Misconception Repair

#### Worked example: a bridge safety memo

> "We inspected 5,000 bridges. 3% have a structural defect. Of the defective bridges, 40% are on evacuation routes."

**Question:** What share of all inspected bridges are both defective and on an evacuation route?

| Step | Action | Why |
| --- | --- | --- |
| 1. Name each group | 3% is of **all inspected bridges**. 40% is of **defective bridges**. | The two percentages have different wholes. |
| 2. Imagine a crowd | Picture 1,000 inspected bridges. | This gives one shared starting group. |
| 3. Apply the first percent | $0.03 \times 1{,}000 = 30$ defective | 3% belongs to all bridges. |
| 4. Apply the second percent | $0.40 \times 30 = 12$ on evacuation routes | 40% belongs to the 30, not to the 1,000. |
| 5. State the result | **12 out of every 1,000 inspected bridges** (1.2%) | The sentence names its group. |
| 6. Return to the real count | $0.012 \times 5{,}000 = 60$ bridges | The imagined crowd was only a tool. |

**Check by another route:** 3% of 5,000 is 150 defective bridges, and 40% of 150 is 60. The two routes agree.

**What the memo does not say:** the share of evacuation-route bridges that are defective. For that you need the total number of bridges on evacuation routes.

#### Faded step 1: checking a forecaster's confidence

A risk team logged 200 forecasts. 15% were labelled "90% sure". Of the forecasts with that label, 60% came true.

> [!question] Complete the steps  
> Steps 1 and 2 are done: "15%" is a share of **all forecasts**, "60%" is a share of **forecasts labelled 90% sure**, and you imagine 1,000 forecasts.
>
> 3. How many of the 1,000 carry the label?
> 4. How many of those came true?
> 5. State step 4 as a share of all forecasts.
> 6. In the real log of 200, how many carried the label and how many came true? How many would have come true if the label matched the record?

> [!check]- Answer & Why  
> 3. $0.15 \times 1{,}000 = 150$ forecasts carry the label.  
> 4. $0.60 \times 150 = 90$ came true. The 60% applies to the labelled group.  
> 5. 90 out of every 1,000 forecasts (9%) were labelled "90% sure" and came true.  
> 6. $0.15 \times 200 = 30$ were labelled, and $0.60 \times 30 = 18$ came true. A matching record would be about $0.90 \times 30 = 27$.
>
> **Why it matters:** "90% sure" reports how confident someone was. The log shows what happened: 600 out of every 1,000 such forecasts came true. Confidence does not automatically track accuracy, so compare it with a count.

#### Faded step 2: finding the hidden whole

> [!question] Work backwards  
> "Last year 24 of our substation alarms were real faults. That is 1.5% of all alarms."
>
> How many alarms were there in all? Restate the 1.5% as a count out of 1,000 and name the group.

> [!check]- Answer & Why  
> Start from $\text{proportion} = \text{part} \div \text{whole}$ and rearrange:
>
> $$
> \text{whole} = \frac{\text{part}}{\text{proportion}} = \frac{24}{0.015} = 1{,}600
> $$
>
> There were 1,600 alarms. **15 out of every 1,000 alarms** were real faults. You divide by the decimal $0.015$, not by $1.5$, because $1.5\%$ means 1.5 per hundred.

#### Misconception repair: "A percentage means something on its own"

**Why it is tempting:** "75%" sounds like a complete fact. It feels large whatever it describes.

**What breaks:**

- **The size is hidden.** 50% of 2 cases is 1 case. 50% of 2,000,000 cases is 1,000,000 cases.
- **The group can be swapped.** "75% of flooded homes were uninsured" does **not** mean "75% of uninsured homes flooded". The second figure is 5%.
- **A risk can lack a group.** "A 1% chance this deal destroys the company" could mean 10 out of every 1,000 **deals like this one**, or 10 out of every 1,000 **years of holding it**. These are very different dangers, and the memo has to say which.

**Repair: ask three questions of every percentage.**

1. What is being counted (the part)?
2. Out of which group (the whole)?
3. How many is that out of 1,000, and how many real cases were observed?

The third question matters because "3 out of 4" and "750 out of 1,000" are the same proportion, but four observed cases are much weaker evidence than a thousand.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A colleague says: "80% of serious road accidents involve experienced drivers, so experienced drivers are more dangerous than new ones."
>
> Explain why this does not follow. Invent a set of counts that shows the problem.

> [!check]- Answer & Why  
> The 80% is a share of **accidents**. The claim is about the share of **each kind of driver** who has an accident. The wholes are different.
>
> One possible set of counts: 1,000 drivers, of whom 900 are experienced and 100 are new. There are 50 serious accidents, 40 involving experienced drivers and 10 involving new ones.
>
> - $40 \div 50 = 80\%$ of accidents involve experienced drivers.
> - $40 \div 900$ is about **44 out of every 1,000 experienced drivers**.
> - $10 \div 100$ is **100 out of every 1,000 new drivers**.
>
> Here new drivers are more likely to have a serious accident. Experienced drivers account for most accidents because there are far more of them. With other group sizes the comparison could turn out differently, so the 80% alone cannot settle it.

> [!question] 2. Apply it to a supplier memo  
> A memo says: "Our 'safe' rating is failing. 40% of supplier failures were rated safe." You learn that there were 15 failures in all, and that the failed safe-rated suppliers are 2.5% of all safe-rated suppliers.
>
> How many suppliers were rated safe? Rewrite both percentages as counts out of 1,000 with their groups. Is the memo's conclusion established?

> [!check]- Answer & Why  
> Safe-rated failures: $0.40 \times 15 = 6$. Safe-rated suppliers: $6 \div 0.025 = 240$.
>
> - **400 out of every 1,000 failed suppliers** were rated safe.
> - **25 out of every 1,000 safe-rated suppliers** failed.
>
> The conclusion is **not established**. To judge the rating you need the share that failed among suppliers **not** rated safe. If that were far above 25 in 1,000, the rating would be separating suppliers usefully. If it were about 25 in 1,000 or lower, the rating would not be helping.

> [!question] 3. A very small risk  
> A report says: "Levee failure risk: 0.04%." Convert this to a decimal and a count. What problem appears with 1,000 cases, and what is missing from the sentence?

> [!check]- Answer & Why  
> $0.04\% = 0.04 \div 100 = 0.0004$. Out of 1,000 that is 0.4 of a case, which is awkward to picture. Use a bigger crowd: **4 out of every 10,000**.
>
> The group is missing. It could be 4 in 10,000 **years**, **floods** or **levee sections**. The number cannot be interpreted safely until the report says which.

### Retention Anchors

**Core primitives**

- **Proportion:** part ÷ whole, where the whole includes the part.
- **Conversions:** decimal × 100 gives percent; decimal × 1,000 gives the count out of 1,000; percent ÷ 100 gives the decimal.
- **Natural frequency:** a count of cases out of a named group.

**Causal edges**

- Change the whole → the same part gives a different percentage.
- Swap the part's description with the group's ("uninsured among flooded" and "flooded among uninsured") → you are answering a different question.
- Know the proportion and the part → you can recover the whole by dividing.

**Boundary conditions**

- If the count out of 1,000 is less than 1, use 10,000 or 100,000.
- Rounding is sometimes needed: $1/3$ is about 333 out of 1,000.
- Restating out of 1,000 does not create more evidence. Report the real number of cases too.
- If you cannot name the group, you do not yet understand the percentage.

## Multipliers, Compounding and Roots

## Multipliers, Compounding and Roots

### Advance Organizer

**Where this sits:** Chapter 0, *Numbers and Code You Will Reason With*, unit 2 of 47.

**Refresher:** A percentage is a part out of a whole, counted per 100 (30% = 0.30 = 30 out of every 100), so it says nothing until you know *out of what*.

**Problem this unit solves:** A forecast reads "down 30%, then up 40%, then up 10%." You need to know where the value ends, and what steady per-step change would have ended in the same place. Adding the percentages answers neither.

**Why it matters:** In any repeated bet or multi-year plan where each gain or loss applies to whatever is left, this arithmetic separates growth from slow collapse.

> [!question] Entry Prediction  
> A fund holds 100. It loses 50% in year 1 and gains 50% in year 2.
>
> 1. Is the final value above, below or equal to 100? Write down a number.
> 2. If the gain came first and the loss second, would the final value differ?
>
> Commit to both answers and one reason before opening the next block.

> [!check]- Answer & Why
>
> 1. **75, below 100.** The loss is 50% of 100, which removes 50. The gain is 50% of the *remaining 50*, which adds only 25.
> 2. **No difference.** Gain first: 100 → 150 → 75. The size of each change depends on what is there when it happens, but the end value comes out the same.
>
> If you predicted 100, you treated both percentages as being out of the same whole. They are not.

### Concrete-to-Abstract Model

#### Concrete: watch the whole change

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 270" role="img" style="max-width:100%;height:auto;font-family:sans-serif">  
<title>A 50% loss then a 50% gain ends at 75 (svg_diagram)</title>  
<line x1="30" y1="210" x2="490" y2="210" stroke="currentColor" stroke-width="1" />  
<line x1="30" y1="50" x2="490" y2="50" stroke="currentColor" stroke-width="1" stroke-dasharray="6 4" opacity="0.6" />  
<rect x="60" y="50" width="80" height="160" fill="currentColor" fill-opacity="0.35" stroke="currentColor" />  
<rect x="220" y="130" width="80" height="80" fill="currentColor" fill-opacity="0.35" stroke="currentColor" />  
<rect x="220" y="50" width="80" height="80" fill="none" stroke="currentColor" stroke-dasharray="3 3" />  
<rect x="380" y="130" width="80" height="80" fill="currentColor" fill-opacity="0.35" stroke="currentColor" />  
<rect x="380" y="90" width="80" height="40" fill="currentColor" fill-opacity="0.15" stroke="currentColor" />  
<rect x="380" y="50" width="80" height="40" fill="none" stroke="currentColor" stroke-dasharray="3 3" />  
<g fill="currentColor" font-size="13" text-anchor="middle">  
<text x="100" y="135">100</text>  
<text x="260" y="94">lost 50</text>  
<text x="260" y="175">50</text>  
<text x="420" y="74">short 25</text>  
<text x="420" y="115">gained 25</text>  
<text x="420" y="175">75</text>  
<text x="100" y="232">Start</text>  
<text x="260" y="232">After −50%</text>  
<text x="420" y="232">After +50%</text>  
<text x="180" y="28">50% of 100</text>  
<text x="340" y="28">50% of 50</text>  
<text x="260" y="258">(svg_diagram) Dashed line = starting value</text>  
</g>  
</svg>

The same "50%" removed 50 and restored only 25, because the whole it was taken from had halved.

#### Representational: turn each change into a multiplier

A **multiplier** (also called a **factor**) is the number you multiply the old value by to get the new value. A change of rate $r$, written as a decimal and negative for a loss, gives:

$$
\text{new} = \text{old} + r \times \text{old} = \text{old} \times (1 + r)
$$

The "1" keeps what you already had, and the "$r$" adds or removes the change.

| Percentage change | Multiplier $1+r$ | Reading |
| --- | --- | --- |
| +50% | 1.50 | keep all, add half |
| +8% | 1.08 | keep all, add 8 per 100 |
| 0% | 1.00 | unchanged |
| −8% | 0.92 | 92 per 100 remain |
| −50% | 0.50 | half remains |
| −100% | 0 | nothing remains |
| +100% | 2.00 | doubled |

To convert back, percentage change $= (\text{multiplier} - 1) \times 100\%$. A multiplier of 0.75 is a change of −25%.

#### Compounding: multiply the factors in sequence

**Compounding** is when each step's change applies to the result of the step before it. With factors $m_1, m_2, \dots, m_n$ over $n$ steps:

$$
\text{end} = \text{start} \times m_1 \times m_2 \times \dots \times m_n
$$

For the fund, $100 \times 0.50 \times 1.50 = 75$. The whole two-year run is one **total factor** of 0.75. Swapping the order changes nothing, because multiplication gives the same product in any order.

#### Powers: the same factor repeated

A **power** $m^n$ is $m$ multiplied by itself $n$ times. Growth of 10% for three steps is:

$$
1.10^3 = 1.10 \times 1.10 \times 1.10 = 1.331
$$

That is +33.1%, not +30%. The extra 3.1 points come from later steps applying 10% to earlier gains. On a calculator, use the `^` or $x^y$ key.

#### Roots: find the single per-step factor

Now reverse the question. **Which one factor, applied at every step, reaches the same end value?** Call it $g$, the **per-step factor**, and call the total factor $M$:

$$
g^n = M \quad\Longrightarrow\quad g = \sqrt[n]{M} = M^{1/n}
$$

A **root** undoes a power: the $n$-th root of $M$ is the number that, multiplied by itself $n$ times, gives $M$. On a calculator, type `M ^ (1 / n)` and keep the brackets.

For the fund, $g = 0.75^{1/2} \approx 0.8660$. A steady change of about **−13.4% per year** produces the same two-year result. Adding −50% and +50% suggested 0% per year.

```mermaid
flowchart LR
    subgraph Actual["Actual run"]
        A1["100"] -->|"× 0.50"| A2["50"]
        A2 -->|"× 1.50"| A3["75"]
    end
    subgraph Steady["Steady equivalent"]
        B1["100"] -->|"× 0.866"| B2["86.6"]
        B2 -->|"× 0.866"| B3["75"]
    end
```

**Invariant:** the two runs share a start, a number of steps and an end. Their middle values can differ greatly (50 against 86.6).

$$
\text{start} \times m_1 \times m_2 \times \dots \times m_n = \text{start} \times g^n
$$

### Worked -> Faded Practice + Misconception Repair

#### Worked example: a bet that can ruin you slowly

A seller offers a repeated bet on your whole **bankroll** (all the money you are playing with). A win raises it by 50% and a loss cuts it by 40%. The pitch is "wins are bigger than losses." You start with 1,000. Evaluate a record of 10 rounds containing 5 wins and 5 losses.

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Convert to factors | win 1.50, loss 0.60 | Factors can be multiplied; signed percentages cannot simply be added. |
| 2. Combine one win and one loss | $1.50 \times 0.60 = 0.90$ | Each such pair keeps 90 per 100, a 10% loss. |
| 3. Repeat for 5 pairs | $0.90^5 = 0.59049$ | Order does not affect the product, so wins and losses can be paired. |
| 4. Apply to the start | $1000 \times 0.59049 = 590.49$ | The total factor acts on the starting value. |
| 5. Find the per-round factor | $0.59049^{1/10} \approx 0.9487$ | There were 10 rounds, so take the 10th root, not the 5th. |
| 6. Convert back | $(0.9487 - 1) \times 100\% \approx -5.13\%$ | This states the result as a steady change per round. |

**Verdict:** this record loses about 41% of the money, although each win is a larger percentage than each loss. Stretch it to 50 wins and 50 losses and the total factor is $0.90^{50} \approx 0.0052$, leaving about 5 of the original 1,000.

This is a form of **ruin**: losing so much that realistic recovery is out of reach, even though no single round took everything.

#### Faded practice

> [!question] Complete the calculation  
> A revenue line starts at 200 (thousand). It changes by +20%, then −25%, then +10%.
>
> 1. Factors: $1.20$, ____, ____
> 2. Total factor: $1.20 \times$ ____ $\times$ ____ $=$ ____
> 3. End value: ____
> 4. Per-step factor and percentage change: ____
> 5. A colleague says, "+20 − 25 + 10 = +5, so we end at 210." What went wrong?

> [!check]- Answer & Why
>
> 1. $1.20$, $0.75$, $1.10$. A 25% fall keeps 75 per 100.
> 2. $1.20 \times 0.75 \times 1.10 = 0.99$. Each change acts on the previous result.
> 3. $200 \times 0.99 = 198$.
> 4. $0.99^{1/3} \approx 0.99666$, about **−0.33% per step**. Three steps require a cube root.
> 5. The three percentages are out of three different wholes: 200, then 240, then 180. Adding them treats all three as out of 200. Here the error even reverses the direction, reporting a gain where there was a loss.

#### Misconception repair: "a 50% gain cancels a 50% loss"

**Why it feels right:** +50 and −50 add to zero.

**Why it is false:** the loss is 50 out of every 100 of the *original*. The gain is 50 out of every 100 of the *smaller amount left*.

**Correct rule:** a gain cancels a loss only when the two factors multiply to 1. If a fraction $L$ is lost, solve for the repair factor $m$:

$$
(1 - L) \times m = 1 \quad\Longrightarrow\quad m = \frac{1}{1 - L}
$$

| Loss | Factor left | Gain needed to get back |
| --- | --- | --- |
| 10% | 0.90 | about 11.1% |
| 20% | 0.80 | 25% |
| 50% | 0.50 | 100% |
| 80% | 0.20 | 400% |
| 90% | 0.10 | 900% |
| 100% | 0 | **no gain works** |

The required gain grows much faster than the loss. At a factor of 0 the formula has no answer, and every later factor multiplies zero: $0 \times m = 0$.

### Exit Check (Production & Transfer)

> [!question] Explain, then apply  
> **A. Explain.** Without using the fund example, say why a 30% rise followed by a 30% fall does not return to the start. Name the whole that each percentage is taken from.
>
> **B. Audit a memo.** "Users will grow 80% in year 1 and shrink 40% in year 2. That is net +40%, or 20% a year." Find the correct total change and per-year change.
>
> **C. Change the bet.** In the worked example, you now stake only **half** your bankroll each round. The other half is set aside and does not change. For one win plus one loss, what happens to the whole bankroll?

> [!check]- Answer & Why  
> **A.** Start at any value, say 100 units. The 30% rise is taken from 100 and adds 30. The 30% fall is taken from 130 and removes 39, leaving 91. The fall acts on a larger whole than the rise did. In factors, $1.30 \times 0.70 = 0.91$.
>
> **B.** $1.80 \times 0.60 = 1.08$, so the total change is **+8%**, not +40%. The per-year factor is $\sqrt{1.08} \approx 1.0392$, about **+3.9% a year**, not 20%. The memo added percentages with different wholes and then split the sum evenly across the years.
>
> **C.** A win gains 50% on half the money, which is +25% of the whole: factor 1.25. A loss takes 40% of half, which is −20% of the whole: factor 0.80. Then $1.25 \times 0.80 = 1.00$, so the pair **breaks even** instead of losing 10%. The wins and losses on offer are the same, but the amount exposed changed the factors. Stake size is therefore part of the risk, not a detail.

### Retention Anchors

**Core primitives**

| Idea | Form |
| --- | --- |
| Multiplier | $m = 1 + r$ |
| Compounding | $\text{end} = \text{start} \times m_1 \times m_2 \times \dots \times m_n$ |
| Repeated factor (power) | $m^n$ |
| Per-step factor (root) | $g = (\text{end} / \text{start})^{1/n}$ |
| Factor that repairs a loss $L$ | $1 / (1 - L)$ |

**Causal edges**

- A loss shrinks the whole → the same percentage gain restores less than was lost.
- Each step acts on the last result → factors multiply, and percentages do not simply add.
- A larger loss leaves a smaller base → the gain needed to recover rises steeply.
- One factor of 0 → the product is 0, whatever comes before or after.

**Boundary conditions**

- Multiply factors when each change is a proportion of the current value. Fixed amounts (such as −20 units every year) are added or subtracted.
- Money added or withdrawn partway must be applied at the step where it happens. A single product of factors no longer covers the whole run.
- Order does not change the end value of a pure run of factors. It does change the values along the way, which matters if falling below some level forces you to stop.
- The per-step factor reproduces the end value, not the path taken to reach it.
- These rules assume the value cannot drop below zero, so no factor is negative.

## Mean, Weighted Mean and Median

## Mean, Weighted Mean and Median

### Advance Organizer

**Where you are:** Chapter 0, Unit 3. You are building the number skills needed to judge forecasts, bets and risk memos.

**What you need:** From *Out of How Many?*, a proportion is a part divided by its whole, so 3 projects out of 10 is $0.3$, or 30%.

**The problem this solves:** A memo often squeezes many values into one "average". You need to know what that number preserves, what it hides, and when it misleads.

> [!question] Entry Prediction  
> Ten people each put $100 into the same risky deal. A report says: "On average, each walked away with $190."
>
> Can it be true that **most of them lost money**? Write **yes** or **no**, one reason, and how sure you are, from 50% (pure guess) to 100% (certain).

> [!check]- Answer & Why  
> **Yes.** Suppose nine people walked away with $10 each and one with $1,810.
>
> The total is $9 \times 10 + 1810 = 1900$ dollars. Shared over ten people, that is $190 each.
>
> The group nearly doubled its money, yet nine of its ten members lost 90% of theirs. Unless they agreed beforehand to pool and split the money, nobody receives $190.
>
> **Check your sureness rating.** If you said "no" and felt very sure, remember that case. Feeling sure does not show that you are right. Checking the numbers does.

### Concrete-to-Abstract Model

#### Case: five late projects

A **data set** is a collection of recorded values. Here is how many days late five projects finished:

$$
2,\ 3,\ 4,\ 5,\ 6
$$

The **mean** is the total shared out equally:

$$
\text{mean} = \frac{\text{sum of all values}}{\text{number of values}} = \frac{20}{5} = 4
$$

The **median** is the middle value after sorting from smallest to largest. Here it is also 4. With an even number of values there are two middle values, and the median is halfway between them. For $2, 3, 5, 9$ it is $(3+5)/2 = 4$.

Now change one value, so that the 6-day project runs 86 days late:

| Data set | Total | Mean | Median |
| --- | --- | --- | --- |
| 2, 3, 4, 5, **6** | 20 | 4 | 4 |
| 2, 3, 4, 5, **86** | 100 | **20** | 4 |

The mean jumped because the extra 80 days entered the total, and each of the five equal shares received $80/5 = 16$ of them. The median stayed put because the changed project was already the largest, so the middle position still holds 4.

#### Deriving the weighted mean

Ten other projects finished this many days late:

$$
2, 2, 2, 2, 2, 2, 5, 5, 5, 53
$$

You could add all ten one by one. Because values repeat, you can instead add them group by group.

```mermaid
flowchart TD
    A["All 10 values written out"] --> B["Group equal values: six 2s, three 5s, one 53"]
    B --> C["Total for each group: 12, 15, 53"]
    C --> D["Grand total: 80"]
    D --> E["Divide by 10 values, not 3 groups: mean = 8"]
```

Written as one line:

$$
\text{mean} = \frac{(6 \times 2) + (3 \times 5) + (1 \times 53)}{10} = \frac{80}{10} = 8
$$

Split the division across the three groups:

$$
\text{mean} = (0.6 \times 2) + (0.3 \times 5) + (0.1 \times 53) = 1.2 + 1.5 + 5.3 = 8
$$

This is a **weighted mean**. Each distinct value is multiplied by its **weight**, the proportion of the data set that has that value, and the products are added. The weights here are $0.6$, $0.3$ and $0.1$, and they add to 1.

It is the same mean, written more compactly. The median of these ten values is 2, because the 5th and 6th sorted values are both 2.

#### The picture: a balance point

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 220" role="img" style="max-width:100%;height:auto" font-family="sans-serif" font-size="13">  
<title>Mean as balance point and median on a number line (svg_diagram)</title>  
<line x1="40" y1="150" x2="600" y2="150" stroke="currentColor" stroke-width="2" />  
<g stroke="currentColor"><line x1="40" y1="146" x2="40" y2="154" /><line x1="140" y1="146" x2="140" y2="154" /><line x1="240" y1="146" x2="240" y2="154" /><line x1="340" y1="146" x2="340" y2="154" /><line x1="440" y1="146" x2="440" y2="154" /><line x1="540" y1="146" x2="540" y2="154" /></g>  
<g fill="currentColor" text-anchor="middle"><text x="40" y="170">0</text><text x="140" y="170">10</text><text x="240" y="170">20</text><text x="340" y="170">30</text><text x="440" y="170">40</text><text x="540" y="170">50</text></g>  
<g fill="`#3b82f6`"><circle cx="60" cy="140" r="8" /><circle cx="60" cy="122" r="8" /><circle cx="60" cy="104" r="8" /><circle cx="60" cy="86" r="8" /><circle cx="60" cy="68" r="8" /><circle cx="60" cy="50" r="8" /><circle cx="90" cy="140" r="8" /><circle cx="90" cy="122" r="8" /><circle cx="90" cy="104" r="8" /><circle cx="570" cy="140" r="8" /></g>  
<polygon points="120,152 110,174 130,174" fill="`#f97316`" />  
<g fill="currentColor"><text x="60" y="30" text-anchor="middle">median = 2</text><text x="120" y="191" text-anchor="middle">mean = 8</text><text x="600" y="118" text-anchor="end">one project: 53 days</text><text x="160" y="75">9 of 10 projects sit below the mean</text><text x="340" y="212" text-anchor="middle">days late</text></g>  
</svg>

Picture each value as an equal weight on a light beam. The beam balances at the mean, because distances on the two sides cancel:

| Side of the mean (8) | Total distance from 8 |
| --- | --- |
| Below: six values at 2, three at 5 | $6 \times 6 + 3 \times 3 = 45$ |
| Above: one value at 53 | $1 \times 45 = 45$ |

One value far away can balance many values close by. The picture stops helping when you ask what one particular project experienced: a balance point need not be a place where any project sits.

#### The invariant: what stays true

- **Mean × number of values = total.** The mean keeps track of the total.
- **The median depends on order.** At least half the values are at or below it, and at least half are at or above it.
- **The drag rule.** Raise one value by some amount, and the mean rises by that amount divided by the number of values.

To predict the effect of one huge value $H$, let $m$ be the mean of all the *other* values and $n$ the count of all values, including the huge one:

$$
\text{mean} = m + \frac{H - m}{n}
$$

The mean is pulled far when the gap $H - m$ is large **relative to the number of values**.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: outage costs

A risk memo covers 20 past outages (periods when a service stopped working). Costs are in thousands of dollars.

| Cost | Number of outages | Weight | Group total |
| --- | --- | --- | --- |
| 1 | 12 | 0.60 | 12 |
| 4 | 5 | 0.25 | 20 |
| 9 | 2 | 0.10 | 18 |
| 250 | 1 | 0.05 | 250 |
| **All** | **20** | **1.00** | **300** |

1. **Count all the values:** $12+5+2+1 = 20$. *Why:* this is the "out of how many" for every weight.
2. **Find each group total** (cost × number). *Why:* twelve outages costing 1 contribute 12 to the total, not 1.
3. **Add the group totals:** 300. *Why:* the mean must account for every dollar.
4. **Divide by 20:** the mean is 15, or $15,000. *Why divide by 20 and not 4:* averaging the four cost levels gives $(1+4+9+250)/4 = 66$, which treats one rare outage as being as common as twelve small ones.
5. **Find the median by counting positions.** With 20 sorted values, use the 10th and 11th. Positions 1 to 12 all cost 1, so the median is 1, or $1,000.
6. **Interpret.** The mean is 15 times the median, and 19 of the 20 outages cost less than the mean.

#### Your turn: a strategy's track record

> [!question] Faded Practice  
> A team reports 20 past deals, in thousands of dollars. A negative number is a loss.
>
| Gain or loss | Number of deals | Group total |
| --- | --- | --- |
| +2 | 15 | +30 |
| +5 | 4 | +20 |
| −90 | 1 | −90 |
>
> The first two steps are done for you: there are 20 deals, and the group totals are filled in.
>
> Find (a) the mean, (b) the median, and (c) what a report giving only the median would hide.

> [!check]- Answer & Why  
> **(a)** The total is $30 + 20 - 90 = -40$. The mean is $-40/20 = -2$, a loss of $2,000 per deal. The weights give the same result: $0.75(2) + 0.20(5) + 0.05(-90) = -2$.
>
> **(b)** Sorted, the −90 takes position 1 and the +2 deals take positions 2 to 16. The 10th and 11th values are both +2, so the median is **+2**.
>
> **(c)** It would hide that the 20 deals **lost $40,000 in total**. Nineteen deals made money, but one loss was larger than all those gains combined. The median registers only that the loss sits below the middle, not how far below.

#### Misconception repair

**The claim: "The average describes the typical case." This is false as a general rule.**

The mean answers one question: *if the total were shared equally, how much would each get?* Real values need not be shared equally, so most cases can sit far from the mean, all on the same side of it.

| Data set | Mean | Median | What most cases did |
| --- | --- | --- | --- |
| Ten projects (days late) | 8 | 2 | 9 of 10 were below the mean |
| Twenty outages (thousands of dollars) | 15 | 1 | 19 of 20 were below the mean |
| Twenty deals (thousands of dollars) | −2 | +2 | 19 of 20 were **above** the mean |

**Do not swap one mistake for another.** "Always use the median" also fails, because the median can ignore the very loss that sinks you.

- To budget for **all** the cases, use the mean, since it rebuilds the total.
- To describe the **middle** case, use the median.
- To judge **danger**, also report the largest loss and how many cases suffered it.

### Exit Check (Production & Transfer)

> [!question] Check 1: Explain and predict  
> Team A has ten repair bills: nine of $10 and one of $1,000. Team B has 1,000 bills: 999 of $10 and one of $1,000.
>
> Predict which mean is dragged further from its median. Explain the cause before calculating.

> [!check]- Answer & Why  
> **Team A.** Both huge bills are $990 above the ordinary ones. The mean spreads that extra across all the bills, so each share is much bigger when there are only ten.
>
> - Team A: $10 + 990/10 = 109$ dollars
> - Team B: $10 + 990/1000 = 10.99$ dollars
>
> Both medians are $10. The huge bill occupies one position at the top, however large it is, so the middle does not move.

> [!question] Check 2: A policy memo  
> After a flood, 45 households each lost $1,000 and 5 households each lost $51,000.
>
> A memo says: "Average damage is $6,000, so the typical household lost about that much. A flat grant of $6,500 per household will cover the need."
>
> Is the average correct? What is the median? Does the recommendation follow?

> [!check]- Answer & Why  
> **The average is correct:** $0.9(1000) + 0.1(51000) = 6000$ dollars.
>
> **The median is $1,000.** The middle household lost one sixth of the "average".
>
> **The recommendation does not follow.** The grants cost $50 \times 6500 = 325{,}000$ dollars, which exceeds the total damage of $300,000. Even so:
>
> - 45 households receive $5,500 more than they lost.
> - 5 households remain $44,500 short each.
>
> Enough money **in total** does not mean enough money **for each household**. A better memo would report both groups and match grants to damage, provided damage can be assessed fairly and quickly.

### Retention Anchors

**Core ideas**

- **Mean:** the total divided by the number of values.
- **Weighted mean:** each value times its proportion of the data, then added.
- **Median:** the middle of the sorted values.

**Cause and effect**

- A huge value enlarges the total, which drags the mean.
- The extra is split across all values, so more values mean a weaker drag from the same gap.
- Making the largest value even larger leaves the median unchanged.

**Limits**

- A mean describes a shared total, not what any one person or case received.
- A median can hide a ruinous loss.
- Mean and median can agree and still describe no one. In $0, 0, 0, 100, 100, 100$, both are 50.
- **Question to ask of any "average":** *Which average, out of how many values, and how large is the most extreme one?*

## First Programs: Variables and Loops

## First Programs: Variables and Loops

### Advance Organizer

**Goal.** Starting from a blank file, you will write a short program that compounds a balance year after year, and you will work out every value it produces *before* you run it.

**What you bring.** In *Multipliers, Compounding and Roots*, a 10% gain became "multiply by 1.1", and three such years became three multiplications. Here you write the instruction once and have the computer repeat it.

**When this applies.** Use it when the same calculation happens again and again, and each round starts from the previous round's result: a debt, a fund, a population, a budget.

**Words you need first:**

| Term | Meaning |
| --- | --- |
| Program | A text file of instructions, normally carried out from top to bottom |
| Python 3 | The programming language used here. It must be installed (from python.org). |
| Terminal | A window where you type commands to the computer |
| Run | Tell the computer to carry out your file |

To run a program, save it as `grow.py` in your text editor, open a terminal in the same folder, and type `python3 grow.py` (on Windows, `py grow.py`).

> [!question] Entry Prediction  
> The symbol `*` means multiply. A reader who knows algebra says the third line below is impossible, because no number equals itself plus 100.
>
> 
>
```python
balance = 200
balance = 500
balance = balance + 100
print(balance)
```
>
> What appears on the screen? Write your answer down before opening the key.

> [!check]- Answer & Why  
> It shows `600`.
>
> The `=` sign in Python is an **instruction**: work out the right side, then store the result under the name on the left.
>
> - Line 1 stores 200 under `balance`.
> - Line 2 stores 500, which replaces the 200. The 200 is gone.
> - Line 3 reads the current 500, adds 100, and stores 600.
>
> Read as algebra, line 3 is nonsense. Read as "new balance comes from old balance", it is ordinary bookkeeping.

### Conceptual Why + Worked Example

#### Three ideas

**1. Variable assignment.** A *variable* is a name that holds a value. *Assignment* puts a value there with `=`. Read `balance = balance * 1.1` as "balance **becomes** the old balance times 1.1". The right side is always worked out first, using the old value.

**2. For loop.** A *for loop* repeats a block of lines a set number of times. `for year in range(1, 4):` runs its block with `year` set to 1, then 2, then 3. It stops **before** 4. The colon opens the block, and the lines indented by four spaces belong to it.

**3. Printed output.** `print(...)` shows values on the screen. Text in quotes appears as written. A name without quotes shows the value it currently holds. A program can calculate correctly and show you nothing if you never print.

#### Worked example

*A plan says a fund of 1,000 grows 10% a year. What is it after each of 3 years?*

Text after `#` is a note for people, which Python ignores.

```python
balance = 1000                 # set the start once, before repeating
for year in range(1, 4):       # year is 1, then 2, then 3
    balance = balance * 1.1    # 10% gain: overwrite old with new
    print(year, balance)       # indented: shows every year
print("final", balance)        # not indented: runs once, afterwards
```

**Trace it before running it.** *Tracing* means acting as the computer: go line by line and record what each name holds.

| Turn | `year` | `balance` before | Calculation | `balance` after | Screen shows |
| --- | --- | --- | --- | --- | --- |
| start | none yet | none yet | store 1000 | 1000 | nothing |
| 1 | 1 | 1000 | 1000 × 1.1 | 1100.0 | `1 1100.0` |
| 2 | 2 | 1100.0 | 1100 × 1.1 | 1210.0 | `2 1210.0` |
| 3 | 3 | 1210.0 | 1210 × 1.1 | 1331.0 | `3 1331.0` |
| after | 3 | 1331.0 | none | 1331.0 | `final 1331.0` |

The `.0` shows that Python is holding a number in decimal form.

```mermaid
flowchart TD
    S["Once, before the loop: balance holds 1000"]
    A["Turn 1: read 1000, multiply by 1.1, store 1100.0"]
    B["Turn 2: read 1100.0, multiply by 1.1, store 1210.0"]
    C["Turn 3: read 1210.0, multiply by 1.1, store 1331.0"]
    E["Once, after the loop: print final 1331.0"]
    S --> A --> B --> C --> E
```

**Why it works.** Each turn's stored result is the next turn's starting value. That carry-over *is* compounding.

**Independent check.** Three turns of × 1.1 should match $1000 \times 1.1^3 = 1331$. If your loop and the power disagree by more than a tiny rounding amount, look for a mistake.

> [!question] Quick check: does `=` create a lasting link?
>
> 
>
```python
start = 1000
balance = start
balance = balance * 2
print(start, balance)
```
>
> What is shown?

> [!check]- Answer & Why  
> `1000 2000`.
>
> Line 2 stores the value that `start` holds **at that moment**. It does not declare that the two names stay equal. Changing `balance` later leaves `start` alone.

### Faded Example

*A budget of 5,000 shrinks by 20% each year for 3 years.* Fill in the four blanks, then predict the three lines of output.

> [!question] Complete and trace
>
> 
>
```python
balance = ____                  # (1)
for year in range(1, ____):     # (2)
    balance = ____              # (3)
    print(____, balance)        # (4)
```

> [!check]- Answer & Why
>
> 
>
```python
balance = 5000
for year in range(1, 4):
    balance = balance * 0.8
    print(year, balance)
```
>
> Output:
>
> 
>
```
1 4000.0
2 3200.0
3 2560.0
```
>
> - **(1)** The start goes before the loop so it is set only once.
> - **(2)** You write 4 to get turns 1, 2 and 3, because the stop number is left out.
> - **(3)** Losing 20% leaves 80%, so the multiplier is 0.8. Writing `0.2` would keep only what should have been lost.
> - **(4)** `year` labels each line so you can match it to your trace.
>
> The yearly loss gets smaller (1000, 800, 640) because each 20% is taken from a smaller balance.

### Boundary Conditions & Failure Modes

A program does what you **wrote**, which may differ from what you meant. Each row starts from the worked example and changes one thing.

| Change | What happens | Why |
| --- | --- | --- |
| `balance = 1000` moved inside the loop | Shows 1100.0 on all three turns | The start is restored every turn, so nothing carries over |
| `balance * 1.1` without `balance =` | Shows 1000 every time | The product is worked out, then thrown away |
| `balance * 0.1` in place of `* 1.1` | 100.0, 10.0, 1.0 | 0.1 is the size of the gain, not the multiplier |
| `balance + 1.1` | About 1001.1, 1002.2, 1003.3 | This adds 1.1 units, not 10% |
| Yearly `print` not indented | Only the last year's values appear, once | The line is outside the loop |
| `range(3)` in place of `range(1, 4)` | Still three turns, labelled 0, 1, 2 | With one number, counting starts at 0 |

**Messages that stop the program:**

- A missing colon after `range(...)` gives a `SyntaxError`, meaning Python cannot read the line.
- A missing indent under `for` gives an `IndentationError`.
- Writing `Balance` where you meant `balance` on the right side gives a `NameError`. Capital letters make a different name.

**Tiny trailing digits.** Run the worked example for a fourth year and you will see `1464.1000000000001`. The computer stores most decimals very slightly inexactly. Treat this as 1464.1.

**Where this tool stops.** The loop above applies the same multiplier every turn, for a number of turns you chose in advance. It is only as sound as that assumption. A printed table of ten years of 10% growth is not evidence that any year will deliver 10%.

### Exit Check (Unassisted Problem & Transfer)

> [!question] 1. From a blank file  
> A reserve of 800 grows 25% a year for 4 years. Without looking above, write a program that shows the year and balance each year, then the final balance once. Trace all the values on paper **before** running it.

> [!check]- Answer & Why
>
> 
>
```python
balance = 800
for year in range(1, 5):
    balance = balance * 1.25
    print(year, balance)
print("final", balance)
```
>
> Output:
>
> 
>
```
1 1000.0
2 1250.0
3 1562.5
4 1953.125
final 1953.125
```
>
> The stop number is 5 so that year 4 is included. The check $800 \times 1.25^4 = 1953.125$ agrees.
>
> If your names differ, that is fine. What matters is that the start is set before the loop, the update is stored, and the last `print` is not indented.

> [!question] 2. Transfer: test a memo  
> A memo proposes a venture. Its good years gain 50% and its bad years lose 40%, and they alternate, good first. It argues: "The average yearly change is +5%, so 1,000 will grow steadily over 10 years."
>
> Write a loop with one turn for each **pair** of years, 5 turns in all. Trace the first two turns, run it, and judge the memo.

> [!check]- Answer & Why
>
> 
>
```python
balance = 1000
for pair in range(1, 6):
    balance = balance * 1.5    # good year
    balance = balance * 0.6    # bad year
    print(pair, balance)
```
>
> Output:
>
> 
>
```
1 900.0
2 810.0
3 729.0
4 656.1
5 590.49
```
>
> **Trace:** 1000 → 1500 → 900, then 900 → 1350 → 810.
>
> **Judgment:** the memo is wrong. The mean of +50% and −40% really is +5%. But one balance does not receive the average each year. It receives each multiplier in turn, and $1.5 \times 0.6 = 0.9$, so every pair **loses 10%**.
>
> Compounding the average would give $1000 \times 1.05^{10} \approx 1628.89$. The stated sequence gives 590.49.
>
> Putting the bad year first changes the values in between (600, then 900) but not the end of each pair, because multiplication gives the same result in either order.
>
> **Limit of this finding:** it holds for the alternating sequence the memo described. A different mix of good and bad years would need its own calculation.

### Retention Anchors

**Decision triggers**

- "Each period builds on the last" → set the start once, then update inside a loop.
- A memo quotes an **average yearly change** → compound the actual sequence of multipliers before believing the end value.

**Invariants**

- `=` means "work out the right side, then store it under the left name". The old value of that name is replaced.
- Indented lines repeat. Lines that are not indented, before or after the loop, run once.
- `range(1, n + 1)` gives turns 1 through $n$.
- With one fixed multiplier $m$, the final value should match $\text{start} \times m^n$, apart from tiny rounding.

**Common error traps**

- Reading `=` as a claim that two things are equal
- Setting the starting value inside the loop
- Calculating without storing the result
- Using 0.1 where you need 1.1
- Running first and tracing afterwards, which lets the screen do your predicting for you

## Making Chance Happen in Code

## Making Chance Happen in Code

### Advance Organizer

**Goal.** Write a program that flips a **weighted coin** (one built to favor a side), counts what happens, and estimates the chance of heads from those counts.

**You already have** (from *First Programs: Variables and Loops*) variables, which are named boxes holding values, and `for` loops, which repeat indented lines a set number of times. The examples use Python.

**Use this procedure when** something has two possible results, you can state a chance for one of them, and you want to see how repeated tries might turn out. Examples include a delivery being late or a backup generator failing to start.

**Three new ideas:** a random draw, an `if/else` branch, and a tally counter.

> [!question] Entry Prediction  
> A coin is built to land heads with chance 0.7, so over very many flips about 7 in every 10 are heads. You flip it exactly 10 times. Imagine 100 people each doing this.
>
> How many of the 100 do you think will get **exactly 7 heads**? Write down your number, and how sure you are of it, before opening the answer.

> [!check]- Answer & Why  
> Only **about 27 of the 100**. The other 73 or so get some other count, and about 15 of the 100 get 5 heads or fewer.
>
> The 0.7 is built into each flip. Nothing forces any group of 10 flips to contain 7 heads. (The figure of 27 comes from a calculation you have not met yet.)
>
> If you guessed much higher and felt sure, notice that feeling sure did not make the guess closer. Writing a guess down first lets you check it.

---

### Conceptual Why + Worked Example

#### Start with something you can picture

Put 10 tokens in a bag: 7 marked **H** and 3 marked **T**. Pull one out without looking, note it, **put it back**, and shake.

Each pull has 7 chances out of 10 of giving H. Putting the token back means the next pull starts from the same bag. A program needs the same two things: a fresh, unpredictable pull, and a rule that turns it into H or T.

#### Idea 1: the random draw

A **random draw** is a number the computer picks that you cannot usefully predict.

```python
import random            # load Python's built-in random-number tools
draw = random.random()   # a number from 0 up to, but not including, 1
```

The draws are spread evenly. A stretch covering 70% of the line from 0 to 1 catches about 70% of draws over very many tries. So to get heads with chance 0.7, call every draw **below 0.7** heads.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 190" role="img" aria-label="Number line from 0 to 1, split at 0.7 into heads and tails">  
<title>Splitting the draw line at the weight (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="190" fill="`#ffffff`" />  
<text x="320" y="24" text-anchor="middle" font-family="sans-serif" font-size="15" fill="`#111111`">Where does the draw land? (svg_diagram)</text>  
<rect x="40" y="70" width="392" height="44" fill="`#9ecae1`" stroke="`#111111`" />  
<rect x="432" y="70" width="168" height="44" fill="`#fdd0a2`" stroke="`#111111`" />  
<text x="236" y="58" text-anchor="middle" font-family="sans-serif" font-size="14" fill="`#111111`">HEADS: 70% of the line</text>  
<text x="516" y="58" text-anchor="middle" font-family="sans-serif" font-size="14" fill="`#111111`">TAILS: the rest</text>  
<circle cx="214" cy="92" r="6" fill="`#111111`" />  
<text x="214" y="135" text-anchor="middle" font-family="sans-serif" font-size="13" fill="`#111111`">draw 0.31 → H</text>  
<circle cx="516" cy="92" r="6" fill="`#111111`" />  
<text x="516" y="135" text-anchor="middle" font-family="sans-serif" font-size="13" fill="`#111111`">draw 0.85 → T</text>  
<line x1="432" y1="66" x2="432" y2="152" stroke="`#111111`" stroke-width="3" />  
<text x="432" y="170" text-anchor="middle" font-family="sans-serif" font-size="13" fill="`#111111`">weight = 0.7</text>  
<text x="40" y="135" text-anchor="middle" font-family="sans-serif" font-size="13" fill="`#111111`">0</text>  
<text x="600" y="135" text-anchor="middle" font-family="sans-serif" font-size="13" fill="`#111111`">1</text>  
</svg>

The **weight** is the cut point. Move it right and heads gets more of the line.

#### Idea 2: the `if/else` branch

An **`if/else` branch** makes the program run one set of lines or another, depending on a test.

```python
if draw < weight:      # "<" means "is less than"
    print("H")         # runs when the test is true
else:
    print("T")         # runs when the test is false
```

Exactly one of the two indented lines runs each time. The colons and indentation tell Python which lines belong to which side. A draw of exactly 0.7 is not *less than* 0.7, so it goes to tails.

#### Idea 3: the tally counter

A **tally counter** is a variable that starts at 0 and goes up by 1 each time something happens, like marks on a scorecard.

```python
heads = 0              # before any flips
heads = heads + 1      # take the old value, add 1, store it back
```

#### Worked example by hand

The weight is 0.7. These ten draws are made up to show the method.

| Flip | Draw | Below 0.7? | Result | Heads tally | Tails tally |
| --- | --- | --- | --- | --- | --- |
| 1 | 0.42 | yes | H | 1 | 0 |
| 2 | 0.91 | no | T | 1 | 1 |
| 3 | 0.08 | yes | H | 2 | 1 |
| 4 | 0.77 | no | T | 2 | 2 |
| 5 | 0.69 | yes | H | 3 | 2 |
| 6 | 0.70 | no | T | 3 | 3 |
| 7 | 0.15 | yes | H | 4 | 3 |
| 8 | 0.88 | no | T | 4 | 4 |
| 9 | 0.53 | yes | H | 5 | 4 |
| 10 | 0.99 | no | T | 5 | 5 |

An **estimate** is a figure worked out from evidence, which can be off. Here it is heads out of flips:

$$
\text{estimate} = \frac{\text{heads}}{\text{flips}} = \frac{5}{10} = 0.5
$$

The coin was built with 0.7, yet these ten flips give 0.5. The method was followed correctly. Ten flips are simply too few to pin the figure down.

#### The same steps as a loop

```mermaid
flowchart TD
    A["Set weight and flips<br/>Set heads = 0, tails = 0"] --> B{"Flips left?"}
    B -- yes --> C["Take a fresh random draw"]
    C --> D{"draw < weight?"}
    D -- yes --> E["heads = heads + 1"]
    D -- no --> F["tails = tails + 1"]
    E --> B
    F --> B
    B -- no --> G["Print counts and heads / flips"]
```

#### The complete simulator

A **simulator** is a program that imitates a process so you can watch how it behaves.

```python
import random                  # why: gives us random draws

weight = 0.7                   # why: the chance of heads we build in
flips = 1000                   # why: one place to change the run size
heads = 0                      # why: tallies start empty, BEFORE the loop
tails = 0

for i in range(flips):         # repeat once per flip (i just counts passes)
    draw = random.random()     # why inside: every flip needs a new draw
    if draw < weight:          # why "<": heads owns the line below the weight
        heads = heads + 1
    else:
        tails = tails + 1

estimate = heads / flips       # why after: use the finished tally
print("heads:", heads, "tails:", tails, "flips:", flips)
print("estimated chance of heads:", estimate)
```

Save it as `coin.py` and run `python coin.py` (on some computers, `python3 coin.py`). One possible output is:

```text
heads: 708 tails: 292 flips: 1000
estimated chance of heads: 0.708
```

Your numbers will differ, and will usually change from run to run. Check that `heads + tails` equals `flips`. If it does not, a flip was lost or counted twice.

#### How far off can a run be?

This connects to *Out of How Many?*: a proportion means little until you know the "out of". For this 0.7 coin:

| Flips in one run | Where most runs land (estimate) | How many runs in 100 land there |
| --- | --- | --- |
| 10 | 0.50 to 0.90 | about 92 |
| 100 | 0.61 to 0.79 | about 96 |
| 1,000 | 0.67 to 0.73 | about 95 |

More flips make big misses **rarer**, not impossible. Run your program with `flips` set to 10, several times over, then with 100000, and compare how much the estimate moves.

---

### Faded Example

A courier is assumed to be late with chance 0.2. Each pass of the loop is one delivery.

> [!question] Step 1: trace by hand  
> The draws are 0.05, 0.64, 0.20, 0.19, 0.93. With `weight = 0.2`, which deliveries are late, and what is the estimate?

> [!check]- Answer & Why  
> Late, on time, **on time**, late, on time. That is 2 late out of 5, an estimate of **0.4**.
>
> The third draw, 0.20, is not less than 0.20, so it counts as on time. The estimate is double the built-in 0.2, which can easily happen with only 5 tries.

> [!question] Step 2: fill the five blanks
>
> 
>
```python
import random

weight = 0.2
flips = 500
late = ____              # blank 1
on_time = 0

for i in range(flips):
    draw = random.random()
    if ____:             # blank 2
        late = ____      # blank 3
    else:
        on_time = on_time + 1

print("late:", late, "out of", ____)          # blank 4
print("estimated chance of late:", ____)      # blank 5
```

> [!check]- Answer & Why
>
> 1. `0`, because nothing has been counted yet.
> 2. `draw < weight`, so that "late" owns 20% of the line.
> 3. `late + 1`, which keeps the earlier count and adds one mark.
> 4. `flips`, so a reader knows "out of how many".
> 5. `late / flips`, the share of tries that were late.
>
> Writing `late / on_time` in blank 5 is a common slip. It compares late with on time, when you want late out of **all** deliveries.

---

### Boundary Conditions & Failure Modes

#### Bugs that still print a number

These programs can run without any error message and still be wrong.

| Mistake | What you see | Why |
| --- | --- | --- |
| `heads = 0` placed inside the loop | heads ends as 0 or 1 | The tally is wiped on every pass |
| Draw taken once, before the loop | heads is 0 or equal to `flips` | One draw is reused for every flip |
| `weight = 70` instead of `0.7` | every flip is heads | Every draw is below 70 |
| `>` instead of `<` | estimate near 0.3 | Heads now owns the wrong part of the line |
| `heads = 1` instead of `heads + 1` | heads never exceeds 1 | The old count is thrown away |

#### Limits of the method

- **A fixed weight.** This program uses the same weight on every flip, and no flip affects the next. After five heads in a row, the next draw still has chance 0.7 of heads. Tails is not "due". If one late delivery makes the next more likely, this program does not capture that.
- **The weight is your input.** Running more flips brings the estimate closer to the number you typed, in most runs. It cannot tell you whether 0.2 is right for a real courier.
- **Rare results can vanish.** With `weight = 0.02` and 10 flips, about 82 runs in 100 show **no heads at all**. A count of zero does not show that something cannot happen.

---

### Exit Check (Unassisted Problem & Transfer)

Close the worked example before you start.

> [!question] 1. Build it from a blank file  
> Write a simulator for a coin with chance of heads 0.35. Flip it 2,000 times. Print the heads count, the number of flips, and your estimate. About how many heads do you expect?

> [!check]- Answer & Why
>
> 
>
```python
import random

weight = 0.35
flips = 2000
heads = 0
tails = 0

for i in range(flips):
    draw = random.random()
    if draw < weight:
        heads = heads + 1
    else:
        tails = tails + 1

print("heads:", heads, "out of", flips)
print("estimate:", heads / flips)
```
>
> Expect **around 700** heads, since $0.35 \times 2000 = 700$. A count such as 683 or 721 is ordinary. A count near 1,300 suggests the test is backwards.
>
> Check four things: the tallies start before the loop, the draw is inside it, the test is `draw < weight`, and you divide by `flips`.

> [!question] 2. Transfer: judge a memo  
> A memo asks for approval to rely on a single backup generator. It says: "We simulated 10 start-ups with our program. Failures: 0. The chance of failure is therefore zero."
>
> The program has `weight = 0.02` as the chance of failure. What is wrong, what would you run instead, and what would still be unsettled?

> [!check]- Answer & Why  
> **What is wrong.** The program itself was told that failure has chance 0.02, so it is not zero. About 82 runs in 100 of this size show no failures, so "0 out of 10" is what you would usually see anyway.
>
> **What to run.** Use far more tries, such as `flips = 10000`. Expect somewhere around 200 failures. Report the count, the "out of", and the estimate together.
>
> **What stays unsettled.** Where did 0.02 come from? The simulation only replays that input. It gives no evidence about the real generator, or about whether one failure makes another more likely. For a high-stakes approval, ask for the real test records behind the number.

---

### Retention Anchors

**Reach for this when** you see a two-way result with a stated chance and want to watch what repeated tries can produce.

**The pattern:** set tallies to 0 → loop → fresh draw → `if draw < weight` / `else` → add 1 → divide by the number of tries.

**Always true**

- One flip adds exactly one mark, so `heads + tails == flips` (`==` means "is equal to").
- The estimate lies between 0 and 1.
- The weight is what you put in. The estimate is what one run gave back.

**Traps**

- "Ten flips of a 0.7 coin must give 7 heads." They often do not.
- "Zero in a short run means impossible." It does not.
- "More flips prove my weight is right." They only show how the program behaves with that weight.

**One-line recall:** *Draw, test, tally, divide, and say out of how many.*

Next, you will repeat whole runs thousands of times and see how widely their estimates spread.

## Thousands of Runs: Lists, Functions and Histograms

## Thousands of Runs: Lists, Functions and Histograms

### Advance Organizer

**Where you are.** This unit is in Chapter 0, the numbers-and-code toolkit. Later you will judge forecasts and risky bets, and this unit lets you test what a risky rule can produce instead of guessing.

**What you bring:**

- **Mean, weighted mean, median:** the mean is the total divided by the count (a weighted mean lets some values count more), and the median is the middle value once the values are sorted.
- **Chance in code:** `random.random()` draws a number from 0 up to (not including) 1, so `if random.random() < 0.5:` takes the first branch with a 50% chance.

**The problem.** A memo says, "We simulated the plan and it made money." A *simulation* is code that acts out a situation using random draws. One simulated try is one story. You need to see the whole collection of stories.

**Three new tools:** a **function**, a **list of results** and a **histogram**. The code is Python 3.

> [!question] Entry Prediction  
> You start with $100 and flip a fair coin 10 times. After each **heads**, your money is multiplied by 1.5 (up 50%). After each **tails**, it is multiplied by 0.6 (down 40%).
>
> The mean of +50% and −40% is +5%. Imagine 10,000 people each play once.
>
> 1. Will **most** of them finish above $100?
> 2. How sure are you, from 0 to 100?
>
> Write both down before opening the answer.

> [!check]- Answer & Why  
> **No.** In the run shown later, only 3,762 of 10,000 finish above $100, and the median player finishes with about $59.
>
> **Why:** gains and losses *multiply*. One heads and one tails give $1.5 \times 0.6 = 0.9$, a 10% loss, in either order. A player with 5 heads and 5 tails ends with $100 \times 0.9^5 \approx 59.05$ dollars.
>
> Compare your sureness with your result. Feeling sure and being right are separate things, and only a check tells you which you were.

### Concrete-to-Abstract Model

#### Concrete: four players, two flips

Shrink the game to 2 flips. The four flip orders come up about equally often, so picture one player for each.

| Player | Flips | Money | Finish |
| --- | --- | --- | --- |
| A | heads, heads | 100 → 150 → 225 | $225 |
| B | heads, tails | 100 → 150 → 90 | $90 |
| C | tails, heads | 100 → 60 → 90 | $90 |
| D | tails, tails | 100 → 60 → 36 | $36 |

The mean finish is $(225+90+90+36)/4 = 110.25$ dollars. The median is $90.

The mean says the group gained. Yet three of the four players lost. Player A's large win lifts the mean, but B, C and D do not receive any of it.

#### Representational: from one run to a picture

A **function** is a named block of instructions that you write once and use many times. Using it is called **calling** it.

```python
def play_once(rounds):              # name, and the input it needs
    money = 100                     # every run starts fresh
    for step in range(rounds):
        if random.random() < 0.5:
            money = money * 1.5     # heads
        else:
            money = money * 0.6     # tails
    return money                    # hand the result back
```

- `def` defines the function. Nothing runs until you call it, as in `play_once(10)`.
- `rounds` is a **parameter**: a variable that receives the value you put in the brackets.
- `return` hands a value back to whoever called, so it can be stored. `print` only shows a value on screen.

A **list** is one variable holding many values in order. `results = []` makes an empty list, and `results.append(x)` adds `x` to its end. A tally counter remembers only *how many*. A list of results remembers *every value*, so you can ask new questions later.

```mermaid
flowchart LR
    L["for loop: repeat 10,000 times"] --> F["play_once: one full run"]
    F -->|returns one number| R["list of results"]
    R --> M["middle: median and mean"]
    R --> E["extremes: lowest and highest"]
    R --> B["count results in each bin"]
    B --> H["histogram: spread and shape"]
```

#### The histogram

A **bin** is a range of values, such as "from 0 up to 100". A **histogram** draws one bar per bin, and the bar's height is the number of results that landed there. The overall pattern of which values turn up, and how often, is called the **distribution**.

Here are 10,000 runs of the 10-flip game:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 290" width="100%" role="img" aria-label="Histogram of 10,000 final money amounts" style="max-width:520px">  
 <title>Final money after 10 flips (svg_diagram)</title>  
 <text x="260" y="16" text-anchor="middle" font-size="13" fill="currentColor">10,000 runs: number of runs per bin (svg_diagram)</text>  
 <line x1="60" y1="240" x2="496" y2="240" stroke="currentColor" />  
 <rect x="64" y="50" width="84" height="190" fill="`#4a7fb5`" />  
 <rect x="150" y="178" width="84" height="62" fill="`#4a7fb5`" />  
 <rect x="322" y="204" width="84" height="36" fill="`#4a7fb5`" />  
 <rect x="408" y="223" width="84" height="17" fill="`#4a7fb5`" />  
 <text x="88" y="70" text-anchor="middle" font-size="12" fill="`#ffffff`">6238</text>  
 <text x="172" y="172" text-anchor="middle" font-size="12" fill="currentColor">2043</text>  
 <text x="278" y="234" text-anchor="middle" font-size="12" fill="currentColor">0</text>  
 <text x="364" y="198" text-anchor="middle" font-size="12" fill="currentColor">1177</text>  
 <text x="450" y="217" text-anchor="middle" font-size="12" fill="currentColor">542</text>  
 <line x1="114" y1="38" x2="114" y2="240" stroke="`#d9822b`" stroke-width="2" stroke-dasharray="5 4" />  
 <text x="114" y="33" text-anchor="middle" font-size="12" fill="currentColor">median 59</text>  
 <line x1="200" y1="78" x2="200" y2="240" stroke="`#c0453a`" stroke-width="2" stroke-dasharray="2 3" />  
 <text x="200" y="72" text-anchor="middle" font-size="12" fill="currentColor">mean 159</text>  
 <text x="106" y="258" text-anchor="middle" font-size="11" fill="currentColor">0 to 100</text>  
 <text x="192" y="258" text-anchor="middle" font-size="11" fill="currentColor">100 to 200</text>  
 <text x="278" y="258" text-anchor="middle" font-size="11" fill="currentColor">200 to 300</text>  
 <text x="364" y="258" text-anchor="middle" font-size="11" fill="currentColor">300 to 400</text>  
 <text x="450" y="258" text-anchor="middle" font-size="11" fill="currentColor">400 and up</text>  
 <text x="278" y="280" text-anchor="middle" font-size="12" fill="currentColor">Final money (dollars)</text>  
</svg>

Read it in three passes:

1. **Middle:** the median is in the tallest bar, below the $100 start.
2. **Spread:** most runs are under $200, but a sizeable group lands above $300.
3. **Extremes:** the last bin is open-ended and hides how far it reaches. Here the highest run is $5,766.50, so always print the lowest and highest too.

The bin from 200 to 300 is empty because 10 flips allow only 11 different finishing amounts, and none falls there.

#### Abstract: the invariant

> **One function call = one possible run. A list of many calls = the collection. The histogram shows the collection's shape.**

Do not expect a symmetric hill with the mean in the centre. This histogram is lopsided, with a long thin stretch of rare, very large values, called a **long tail**. Plot first, then describe the shape you see.

### Worked -> Faded Practice + Misconception Repair

#### Worked example

**Task:** find what a player of the 10-flip game should be prepared for.

```python
import random
import statistics                      # ready-made mean and median

def play_once(rounds):
    money = 100
    for step in range(rounds):
        if random.random() < 0.5:
            money = money * 1.5
        else:
            money = money * 0.6
    return money

def count_between(values, low, high):  # a tally for one bin
    count = 0
    for value in values:               # visit each item in the list
        if value >= low and value < high:
            count = count + 1
    return count

def show(results):
    print("lowest:", round(min(results), 2))
    print("median:", round(statistics.median(results), 2))
    print("mean:", round(statistics.mean(results), 2))
    print("highest:", round(max(results), 2))
    for low in [0, 100, 200, 300]:
        n = count_between(results, low, low + 100)
        print(low, "to", low + 100, ":", n, "#" * (n // 200))
    n = count_between(results, 400, 1000000)
    print("400 and up :", n, "#" * (n // 200))

random.seed(7)
for i in range(5):                     # five single runs first
    print(round(play_once(10), 2))

results = []                           # create the list BEFORE the loop
for run in range(10000):
    results.append(play_once(10))      # store every result

print("runs:", len(results))           # len = number of items
show(results)
```

**Why each step is there:**

1. `play_once` isolates one run, so each call starts again at $100.
2. `random.seed(7)` fixes the sequence of random draws, so your printout should match the one below. Remove it to get new draws each time.
3. The list is created once, before the loop, so it keeps growing.
4. `"#" * (n // 200)` prints one `#` for every full 200 runs (`//` divides and drops the remainder). This makes a sideways histogram.

**Output:**

```text
369.06
147.62
147.62
147.62
23.62
runs: 10000
lowest: 0.6
median: 59.05
mean: 159.41
highest: 5766.5
0 to 100 : 6238 ###############################
100 to 200 : 2043 ##########
200 to 300 : 0 
300 to 400 : 1177 #####
400 and up : 542 ##
```

**Conclusion:** a typical (median) player ends near $59, and about 62\% end below $100. The mean of $159 is real arithmetic about the group, but it does not describe what a typical player gets.

#### Misconception repair: "One run shows what will happen"

Look at the first five lines of output. **Four of the five** runs finished above $100. Stop there and you would call this a good game. Across 10,000 runs, most finish below $100.

- **One run** shows that a result *can* happen.
- **Many runs** show *how often* results like it happen under your rules.
- **Even many runs** do not tell you which result your one real try will give.

A second trap is reading "the mean is $159" as "I will get about $159". The mean adds up everyone's money and shares it equally on paper. In this game nobody shares: each player keeps only their own run.

#### Faded practice: a bet that can ruin you

Each round, there is a 1 in 10 chance you lose **everything**. Otherwise your money grows by 15%. You play 10 rounds. Fill the three blanks, then add this to the end of the same file.

```python
def risky_once(rounds):
    money = 100
    for step in range(rounds):
        if random.random() < 0.1:
            money = ______            # blank 1
        else:
            money = money * 1.15
    ______ money                      # blank 2

random.seed(7)
results = []
for run in range(10000):
    results.______(risky_once(10))    # blank 3
show(results)
```

> [!question] Fill and predict  
> What goes in the three blanks? Before running it, predict the median: above $100, or below?

> [!check]- Answer & Why  
> **Blanks:** `0`, `return`, `append`.
>
> - `0`: losing everything leaves nothing, and $0 \times 1.15 = 0$, so later growth cannot bring it back. This is **ruin**.
> - `return`: without it the function hands back no number, and the summary fails.
> - `append`: this stores each run in the list.
>
> **Results:** the median is **$0**. There are 6,525 runs in the lowest bin (all of them at $0) and 3,475 runs at $404.56. The mean is **$140.58**.
>
> **Why:** to keep any money you must avoid the loss 10 times running, $0.9^{10} \approx 0.35$, or about 35% of runs. Those survivors are rich enough to pull the mean above $100, while most players have nothing. The first five entries in the list are 0, 0, 0, 0 and 404.56.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In the coin game, why is the mean far above the median? Use the words "multiply" and "rare" in your answer.

> [!check]- Answer & Why  
> Each flip **multiplies** your money, so a run with many heads grows on top of its own earlier growth. **Rare** runs like this reach thousands of dollars. They raise the total, and therefore the mean, a great deal. The median depends on who is in the middle of the sorted list, so making the top results even larger would not move it. The middle player has 5 heads and 5 tails and ends at $59.05.

> [!question] 2. Apply it to a memo  
> A clinic memo says: "We simulated next month once and had vaccine left over. No extra order is needed."
>
> You run the same rules 10,000 times. Each result is doses left at month end (negative means a shortage). The median is 40, the mean is 32, the lowest is −210, and 900 runs are below zero.
>
> What do you tell the manager? What should you not claim?

> [!check]- Answer & Why  
> **Tell them:** one run cannot support "no extra order is needed". In 900 of 10,000 runs, which is 9%, the clinic runs short. The typical month has 40 doses spare, but the worst run was 210 doses short. The mean sitting below the median suggests that some large shortages are pulling it down, and the histogram would show whether there is a long tail on the low side.
>
> **Do not claim:** that next month will have 40 spare, that 210 is the largest shortage possible, or that the real clinic must behave like the code. The runs show what follows from the rules typed into the function, so ask where those rules came from. Whether 9% is acceptable depends on what a shortage would do to patients, which these numbers alone do not settle.

> [!question] 3. Find the bug  
> A colleague writes this and finds that `len(results)` is 1. Why?
>
> 
>
```python
for run in range(10000):
    results = []
    results.append(play_once(10))
```

> [!check]- Answer & Why  
> `results = []` is inside the loop, so every pass throws away the old list and starts an empty one. Only the final run survives, which puts you back to judging from one run. Move `results = []` above the `for` line.

### Retention Anchors

**Core primitives**

- **Function:** a named set of instructions. Here, one call gives one run and `return` hands back its result.
- **List of results:** every result kept, so you can summarise it in several ways.
- **Histogram:** bins along the bottom, counts as bar heights.

**Causal edges**

- More than one run → you can see which results are common and which are rare.
- Gains and losses that multiply → the mean can rise while the median falls.
- A loss to zero under multiplication → no later gain can recover it.

**Boundary conditions**

- The histogram describes your coded rules, which may not match the world.
- The lowest and highest are the extremes **seen in these runs**, not guaranteed limits. With few runs, rare results are easily missed.
- Bin choice changes how the picture looks, so report the median, lowest and highest beside it.

**Reading routine:** middle → spread → extremes → "What rules made these runs?"

## Chapter 0 Synthesis: Numbers and Code You Will Reason With

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Name the group<br/>part ÷ whole"] --> B["State chances<br/>out of 1,000"]
    A --> C["Weighted mean<br/>value × proportion, then add"]
    D["Change as a multiplier<br/>m = 1 + r"] --> E["Compounding<br/>factors multiply in sequence"]
    E --> F["Per-step factor<br/>nth root of end ÷ start"]
    E --> G["Variables and loops<br/>set once, update each turn"]
    B --> H["Chance in code<br/>draw, test against weight"]
    H --> I["One run<br/>one possible result"]
    G --> I
    I --> J["Function + list + loop<br/>thousands of runs"]
    J --> K["Histogram<br/>common and rare results"]
    C --> L["Mean, median, extremes<br/>each answers its own question"]
    K --> L
    E --> M["Gains and losses that multiply<br/>mean and median can split"]
    M --> L
    L --> N["Ask: what rules made these numbers,<br/>and out of how many?"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when | Use B when | Failure if you swap them |
| --- | --- | --- | --- |
| **A:** share of flooded who are uninsured **B:** share of uninsured who are flooded | You start from flooded households | You start from uninsured households | You answer a different question |
| **A:** adding changes **B:** multiplying factors | Each change is a fixed amount | Each change is a proportion of the current value | A 50% loss and a 50% gain look like they cancel |
| **A:** average of the yearly changes **B:** per-step factor | You are describing the listed changes themselves | You want the steady factor that reaches the same end value | You overstate growth when changes swing up and down |
| **A:** mean **B:** median | You care about the total shared across cases | You care about the middle case | A huge value inflates the "typical" result, or a ruinous loss stays hidden |
| **A:** plain mean of group values **B:** weighted mean | Groups are the same size | Groups are different sizes | A tiny group counts as much as a large one |
| **A:** `=` **B:** `==` | You are storing a value | You are testing whether two values are equal | The code fails or you misread what it does |
| **A:** weight **B:** estimate | You mean the chance you typed into the program | You mean the proportion one simulation produced | You treat a lucky run as the rule |
| **A:** one run **B:** many runs | You want to trace the mechanics | You want to see which results are common or rare | One story gets mistaken for the whole spread |

### Interleaved Practice Set

> [!question] Problem 1: The flood report  
> A town has 2,000 households. A flood hit 300 of them. In the whole town, 400 households are uninsured, and 120 of those were flooded. Each flooded household lost $50,000. The others lost nothing.
>
> 1. What percentage of flooded households were uninsured?
> 2. What percentage of uninsured households were flooded?
> 3. Out of 1,000 households, how many were both flooded and uninsured?
> 4. What are the mean and median loss per household?

> [!check]- Answer & Why
>
> 1. $120 / 300 = 40\%$. The group is flooded households.
> 2. $120 / 400 = 30\%$. The part is the same, but the group changed.
> 3. $120 / 2{,}000 = 0.06$, or **60 out of 1,000**.
> 4. The proportion flooded is $300 / 2{,}000 = 0.15$. The weighted mean is $0.15 \times 50{,}000 + 0.85 \times 0 = \$7{,}500$. The median is **$0**, because more than half the households lost nothing.
>
> No household lost $7,500. The mean describes the total shared out, while the median hides the $50,000 losses. Report both, along with the 300 out of 2,000.

> [!question] Problem 2: The memo and the loop  
> Predict the output before reading on.
>
> 
>
```python
value = 1000
for year in range(1, 5):
    if year == 2:
        m = 0.5
    else:
        m = 1.2
    value = value * m
print(value)
```
>
> A memo says, "The average yearly change was +2.5%, so we are ahead."
>
> 1. What prints?
> 2. Is the memo's average correct? Is its conclusion?
> 3. What gain is now needed to get back to 1,000?
> 4. What would print if `value = 1000` were the first line inside the loop?

> [!check]- Answer & Why
>
> 1. The values run 1,200 → 600 → 720 → 864, so it prints `864.0`.
> 2. The average is correct: $(20 - 50 + 20 + 20) / 4 = 2.5\%$. The conclusion is wrong, because the value fell. The per-step factor is $(864 / 1000)^{1/4} \approx 0.964$, about **−3.6% per year**.
> 3. $1000 / 864 \approx 1.157$, a gain of about **15.7%**.
> 4. `1200.0`. Each turn would reset the value, so only the last multiplier would survive.

> [!question] Problem 3: Heads you grow
>
> 
>
```python
import random

def one_run():
    wealth = 100
    for turn in range(1, 11):
        draw = random.random()
        if draw < 0.5:
            wealth = wealth * 1.5
        else:
            wealth = wealth * 0.6
    return wealth
```
>
> A colleague says, "The mean multiplier is $0.5 \times 1.5 + 0.5 \times 0.6 = 1.05$, so a typical run grows."
>
> 1. Test the claim using one win and one loss.
> 2. You call `one_run()` 10,000 times. Would you expect the mean or the median to be higher?
> 3. You try only 100 runs and never see 10 wins. Is 10 wins impossible?

> [!check]- Answer & Why
>
> 1. $1.5 \times 0.6 = 0.9$. One win and one loss shrinks wealth by 10%, so the claim fails.
> 2. The **mean** will be higher. A run with 5 wins and 5 losses ends at $100 \times 0.9^5 \approx 59$, which is also the median of the coded rules. The mean of those rules is $100 \times 1.05^{10} \approx 163$, pulled up by rare, very large results. A simulated mean will wobble around that figure.
> 3. No. Ten wins has a chance of 1 in 1,024, so 100 runs can easily miss it. The highest value you saw is not a guaranteed limit.

> [!question] Problem 4: "It never fails"
>
> 
>
```python
import random

failures = 0
for trial in range(1, 51):
    draw = random.random()
    if draw < 0.02:
        failures = failures + 1
print(failures / 50)
```
>
> The program prints `0.0`. An intern writes, "The failure rate is zero."
>
> 1. State the weight as a count out of 1,000.
> 2. What can the intern honestly report?
> 3. How would you find out how often a 50-trial run shows no failures?

> [!check]- Answer & Why
>
> 1. **20 out of 1,000.**
> 2. "0 failures out of 50 trials in one run." The weight in the code is still 0.02, so zero in a short run does not mean impossible.
> 3. Put the 50 trials in a function that returns `failures`. Call it thousands of times, keep the results in a list, and count the zeros. You should find roughly **364 out of 1,000 runs** with no failures, so the intern's result is quite ordinary.

### Novel Transfer Challenge

> [!question] The beekeeper's two sites  
> A beekeeper starts with 100 colonies (treat fractions of a colony as allowed). She plans for 10 years.
>
> - **Hill site:** colonies multiply by 1.15 every year.
> - **Valley site:** each year, with chance 0.8 they multiply by 1.4, and with chance 0.2 they multiply by 0.5.
>
> A brochure says, "The Valley averages +22% a year against the Hill's +15%. Choose the Valley."
>
> She also has a rule: if she ever drops **below 80 colonies**, she must close.
>
> 1. Check the +22%. Then compare the Hill with a Valley decade of 8 good years and 2 bad ones.
> 2. What gain would repair one bad year?
> 3. Out of 1,000 beekeepers choosing the Valley, at least how many would you expect to close? Why does the order of years matter?
> 4. Describe how you would simulate the proportion who ever have to close.

> [!check]- Answer & Why  
> **1. The average is right, but it does not settle the choice.**  
> The mean multiplier is $0.8 \times 1.4 + 0.2 \times 0.5 = 1.22$.
>
> - Hill: $100 \times 1.15^{10} \approx 405$
> - Valley, 8 good and 2 bad: $100 \times 1.4^8 \times 0.5^2 \approx 369$
>
> The 8-and-2 result is the median of the Valley rules, and it trails the Hill. The Valley's mean is far higher, $100 \times 1.22^{10} \approx 730$, because a few lucky decades are very large.
>
> **2.** $1 / (1 - 0.5) = 2$, so she needs a **100% gain**, not 50%.
>
> **3.** At least about **200 out of 1,000**, because a bad first year takes 100 down to 50 and closes the business. Other sequences add more closures. A bad year after several good ones may leave her above 80, while the same bad year at the start does not. Later good years cannot help a business that has closed.
>
> **4.** Track whether the floor was ever crossed, not just the final count:
>
> 
>
```python
import random

def ever_closes():
    colonies = 100
    closed = 0
    for year in range(1, 11):
        draw = random.random()
        if draw < 0.8:
            m = 1.4
        else:
            m = 0.5
        colonies = colonies * m
        if colonies < 80:
            closed = 1
    return closed

total = 0
for run in range(1, 10001):
    total = total + ever_closes()
print(total / 10000)
```
>
> **Decision reading:** the Hill never closes under these rules. The Valley offers a higher mean at the price of a real chance of ruin. Before choosing, ask where the 0.8, 1.4 and 0.5 came from, since the simulation only shows what those rules imply.

**Next Steps:** Redo any problem you missed from a blank page. For each number you report, say which group it is out of, which "average" it is, and what rules produced it.


# Decisions as Trees

## Choices, Chances and Consequences

## Choices, Chances and Consequences

### Advance Organizer

A memo about a big decision usually mixes three kinds of statement: what **we** might do, what **the world** might do, and what **someone ends up with**. Mix them up and you may credit a plan with something luck delivered, or treat a hope as if it were a plan.

This is the first step toward judging forecasts, bets and memos on your own. Here you learn to sort the statements. In the next unit you draw them as a picture. All you need for now is plain-English reading, noticing in each sentence who or what makes the thing happen.

> [!question] Entry Prediction  
> A storm is offshore. A town's emergency coordinator tells a low-lying district to stay home. The storm strikes, the water rises and families are trapped upstairs. A headline says: **"Coordinator's decision trapped families."**
>
> Is the headline a complete account? Write *yes* or *no*, give one reason, and note whether you are guessing, fairly sure or certain.

> [!check]- Answer & Why  
> **No.** Her instruction mattered, because families who had left would not have been trapped. The storm mattered too, because if it had passed by, the same instruction would have left them dry at home. The headline names one of two causes.
>
> If you said yes, you are in common company. The choice is the part with a person's name on it, so it is easy to see.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one night, one call

The coordinator has two options tonight: **order an evacuation** or **tell residents to stay**. The storm will either **strike** the district or **miss** it. Nothing she says will steer it.

For now, assume residents do what they are told.

Three terms cover the whole story:

- A **choice we control** is an action the decider can pick. *Order the evacuation.*
- A **chance event we do not control** is something the world settles, whatever the decider would prefer. *The storm strikes.*
- A **consequence** is what someone ends up with once the choice and the chance event have both happened. *Families are safe on cots in a school gym while their homes flood.*

#### Representational: four different nights

Two choices and two ways the storm can go give four combinations.

|  | **Storm strikes** | **Storm misses** |
| --- | --- | --- |
| **Order evacuation** | Families safe in the gym; empty homes flood | Families lose a night on cots; homes stay dry |
| **Say stay** | Families trapped upstairs in flooded homes | Families sleep at home, dry and undisturbed |

<!-- tapestry-visual:start id=ch01.it01.v1 -->
![A two-by-two grid. Evacuated and storm hits: family safe in a gym, house flooded. Evacuated and storm misses: family on gym cots, house dry. Stayed and storm hits: family upstairs in a flooded house with a rescue boat nearby. Stayed and storm misses: family resting at home on a dry night.](Attachments/ch01_it01_v1.jpg)
*Same family, four consequences. Rows are the choice; columns are the storm.*
<!-- tapestry-visual:end id=ch01.it01.v1 -->

Read **across** the "Say stay" row: the choice is fixed, yet the night changes completely. Read **down** the "Storm strikes" column: the storm is fixed, yet the night still changes completely.

#### Abstract: the rule

$$
(\text{choice},\ \text{chance event}) \rightarrow \text{consequence}
$$

```mermaid
flowchart LR
    C["Choice we control<br/>evacuate or stay"] --> R["Consequence<br/>what the family ends up with"]
    W["Chance event we do not control<br/>storm strikes or misses"] --> R
```

Two arrows run into the consequence. To sort any claim in a memo, ask:

1. Can the decider make this true **just by deciding**? Then it is a **choice**.
2. Does the **world** settle whether it is true? Then it is a **chance event**.
3. Is it **what someone is left with** after those are settled? Then it is a **consequence**.

Some sentences only give background that is already settled, such as "We opened our shop in 2019." Set those aside.

#### Worked example: a shop memo

> 1. We can lease a second shop on Mill Street for one year, or stay with one shop.
> 2. The city may close Mill Street for roadworks next spring.
> 3. If we lease and the street closes, we will be paying rent on a nearly empty shop.
> 4. We will attract 200 customers a day at the new shop.

| Claim | Sort | Why |
| --- | --- | --- |
| 1. Lease, or stay with one | **Choice** (two options) | The owners can make either one happen by deciding. Staying put is a choice too. |
| 2. Street may close | **Chance event** | The city settles it. The owners do not. |
| 3. Paying rent on a nearly empty shop | **Consequence** | It is where the owners end up after *leasing* and *closure* both happen. |
| 4. 200 customers a day | **Chance event** | It says "we will", but the owners cannot decide that customers arrive. |

Claim 4 is the trap. Confident wording does not move something into your control.

#### Your turn: a faded example

> [!question] Finish the sort  
> An events team writes:
>
> 1. We can book the park or the indoor hall. → **Choice** (the team picks)
> 2. It may rain on the day. → **Chance event** (the weather settles it)
> 3. In the park on a wet day, guests leave early. → ?
> 4. We will have a full house. → ?
> 5. We will print 500 programmes. → ?
>
> Sort 3, 4 and 5, with a reason for each.

> [!check]- Answer & Why
>
> - **3 is a consequence.** It is what happens to the event once "book the park" and "rain" have both occurred.
> - **4 is a chance event.** The team can invite people but cannot decide that they turn up.
> - **5 is a choice.** The team can carry it out by deciding to.
>
> Claims 4 and 5 both begin "We will". Grammar cannot sort them. The "just by deciding" test can.

### First-Principles Mechanism & Misconceptions

#### Why two ingredients are needed

The choice determines **which position you are in** when the world moves. The chance event determines **what the world does to that position**. Knowing only one leaves the ending open.

#### Misconception: "What happens next is the result of the choice alone"

**Predict.** The coordinator said stay, and families were trapped. Keep her instruction exactly the same and change only the storm, so that it misses. What happens?

**Refute.** The families sleep at home. The same choice now has a different consequence, so the choice alone cannot have settled it.

**Repair.** State both ingredients: *"She told them to stay, **and** the storm struck, so they were trapped."*

The opposite shortcut, "The storm did it," also fails. Under the same storm, evacuated families were not trapped.

#### Boundary conditions

- **Control depends on who is deciding.** The evacuation order is the coordinator's choice. For a resident, it is something handed to them. Name the decider before you sort.
- **Ordering is not the same as obeying.** She controls the order. She does not control whether every family leaves. Once we drop our earlier assumption, "everyone leaves" is a chance event.
- **Other people count as "the world".** A rival's price cut or a customer's refusal may be deliberate on their part, but it is still outside your control.
- **A choice can influence a chance event without deciding it.** Advertising may make customers more likely to come. The advertising is your choice; their arrival is still theirs.
- **Part of a consequence may hang on only one ingredient.** A struck house floods whether or not the family left. Where the family is when it floods depends on the choice as well.

### Contrasting Cases

|  | **Farm planting** | **All-savings coin bet** | **Non-example: a wish dressed as a plan** |
| --- | --- | --- | --- |
| Statement | Plant hardy seed or standard seed; the season may be dry | Stake all $20,000 on a coin: heads you hold $50,000, tails $0 | "Our strategy is to have strong sales" |
| Choice we control | Which seed to plant | Bet, or keep the money | **None stated** |
| Chance event | Dry or wet season | Heads or tails | Whether sales are strong |
| Consequence | The harvest the farm gets | $50,000, $0, or the $20,000 you kept | Not stated |

The farm and the bet look nothing alike but share one structure. In the bet, notice two things. One combination leaves you with nothing at all, which deserves attention however attractive the other one sounds. Also, if you keep your money, the coin can land either way and you still hold $20,000. A choice can take away a chance event's grip on you.

The third column fails because it names no action. To repair it, ask, "What will we actually **do**?" An answer such as "hire two salespeople" is a choice.

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> Why can't you work out a consequence from the choice alone? Describe a test that shows it.

> [!check]- Answer & Why  
> A consequence comes from a choice **together with** a chance event. To test this, hold the choice fixed and change what the world does. If what someone ends up with changes, the choice alone did not settle it. This works because the test changes only the part the decider never controlled.

> [!question] 2. Discrimination  
> A company memo says:
>
> - (a) "We could delay the launch to June."
> - (b) "We will capture a fifth of the market."
> - (c) "A rival may release first."
> - (d) "We would be left holding unsold stock."
> - (e) "We will cut our price by 10%."
>
> Sort each one.

> [!check]- Answer & Why
>
> - **(a) Choice.** The company can decide to delay.
> - **(b) Chance event.** Buyers and rivals settle market share, despite the "we will".
> - **(c) Chance event.** The rival's action is outside the company's control, even though the rival is choosing.
> - **(d) Consequence.** It describes where the company ends up. To complete it, the memo should say which choice and which chance event lead there.
> - **(e) Choice.** The company can set its own price.

> [!question] 3. Novel transfer  
> A clinic manager writes: "We can buy a backup generator for $8,000 or go without. The power may fail this summer. If it fails and nothing powers the fridge, our vaccines spoil." Assume a purchased generator always works.
>
> Name the choice and the chance event, and write all four consequences. Then respond to someone who says after a summer with no power cut: "Buying the generator saved the vaccines."

> [!check]- Answer & Why  
> **Choice:** buy, or go without. **Chance event:** the power fails, or it does not.
>
|  | **Power fails** | **Power holds** |
| --- | --- | --- |
| **Buy** | Vaccines kept; $8,000 spent | Vaccines kept; $8,000 spent |
| **Go without** | Vaccines spoil; $8,000 not spent | Vaccines kept; $8,000 not spent |
>
> With no power cut, the vaccines would have been kept either way, so the generator did not save them that summer. Reading down the "Power holds" column shows this. The claim gives the choice credit for what the world did.
>
> "A purchased generator always works" removes a second chance event. In a real memo, whether it starts would also be up to the world.

> [!question] 4. Link back to natural frequencies  
> A forecaster says: "Of 100 storms like this one, 30 strike the district." Is this about the choice, the chance event or the consequence? Does ordering an evacuation change the 30?

> [!check]- Answer & Why  
> It is about the **chance event**: how often the storm strikes, 30 out of 100, or 30%. Ordering an evacuation does not change it, because the order moves people and does not move the storm. It changes what those people end up with if the storm strikes, and also what they go through if it misses.

### Retention Anchors

**Primitives**

- **Choice we control:** an action the decider can make happen by deciding.
- **Chance event we do not control:** something the world, including other people, settles.
- **Consequence:** what someone ends up with.

**Causal edges**

- Choice → consequence ← chance event
- Fix the choice and vary the world to see what luck contributes.
- Fix the world and vary the choice to see what the decision contributes.

**Refuted misconceptions**

- ✗ "What happens next is the result of the choice alone." The world has a hand in it too.
- ✗ "It says *we will*, so we control it." Ask whether deciding is enough to make it true.

## Drawing a Decision Tree

## Drawing a Decision Tree

### Advance Organizer

**Goal:** Turn a plain paragraph into a picture that shows every way the story can go.

**Refresher from ch01.it01:** A *choice* is something you control, a *chance event* is something you do not control, and a *consequence* is what you end up with.

**When to use this:** Use it whenever a plan, bet or memo asks you to act before you know what will happen.

Start with a small case. You are leaving home. You can take an umbrella or leave it, and then it rains or it does not.

```mermaid
flowchart LR
  D["Umbrella?"]
  D -->|"Take it"| C1(("Rain?"))
  D -->|"Leave it"| C2(("Rain?"))
  C1 -->|"Yes"| L1(["Dry, carried umbrella"])
  C1 -->|"No"| L2(["Dry, carried it for nothing"])
  C2 -->|"Yes"| L3(["Wet"])
  C2 -->|"No"| L4(["Dry, hands free"])
```

This picture is a **decision tree**, read from left to right.

| Term | Meaning | How it is drawn here |
| --- | --- | --- |
| **Node** | A point where the story splits, starting with the leftmost one (the *root*) | A box or circle |
| **Decision node** | A split where *you* pick | Box |
| **Chance node** | A split where you do *not* pick | Circle |
| **Branch** | One line leaving a node | Labeled arrow |
| **Leaf** | An end point, holding a consequence | Rounded shape |
| **Path to a leaf** | All the branches from the root to one leaf, which make one complete story | "Leave it, then rain, then wet" |

The rule that takes the most care is this: **the branches leaving a chance node must cover every case exactly once.** A case that fits no branch is a *gap*. A case that fits two branches is an *overlap*.

> [!question] Entry Prediction  
> You can book a stall at Saturday's outdoor market, paying the fee up front, or stay home. A friend draws a chance node after "Book" with two branches: **"Sunny day"** and **"Heavy rain"**.
>
> 1. Describe one Saturday that fits neither branch.
> 2. Describe one Saturday that could fit both.
> 3. Before opening the answer, note how sure you are that you could repair the branches: very, somewhat or not.

> [!check]- Answer & Why  
> **Neither:** a cloudy, dry day. **Both:** a sunny morning followed by a downpour in the afternoon.
>
> **Repair:** split on one clear question, "Is there heavy rain at any time while the market is open?", with branches **Yes** and **No**. Every Saturday on which the market runs gets exactly one answer. If the organizer can cancel, ask first, "Does the market run?"
>
> **Why it matters:** two branches can sound like opposites without being opposites. If you felt very sure, still test your repair against awkward days. Feeling sure is not a test.

### Conceptual Why + Worked Example

#### The paragraph

> Before storm season, a clinic manager must decide whether to buy a backup generator. The town's power sometimes fails. Vaccines in the clinic's fridge stay safe for up to 4 hours without power and spoil after that. A generator usually works when needed, but not always.

This is a simplified teaching story. We read "4 hours" as 4 hours in a row.

#### Step 1: Sort the sentences

- **Do:** The choice is to buy or not buy. The chance events are how long the power cuts last and whether the generator works. The consequences are whether the vaccines survive and whether money was spent.
- **Why:** Each kind of item has its own place in the tree. Choices and chances become splits, and consequences go on leaves.

#### Step 2: Put the splits in time order

- **Do:** Buy first, then live through the season, then see whether the generator copes.
- **Why:** You must decide before knowing the weather. Drawing the weather first would suggest you can wait and see.

#### Step 3: Draw the decision node

- **Do:** Draw two branches, **Buy** and **Do not buy**.
- **Why:** "Do not buy" is a real option with its own consequences, so it gets a branch.

#### Step 4: Cut the chance branches cleanly

- **Tempting version:** "No cut", "short cut", "long cut".
- **Problem:** One season can have both a short cut and a long cut. That is an overlap.
- **Do:** Ask about the **longest** cut of the season: is it more than 4 hours?
- **Why:** A season has only one longest length. "No cuts at all" belongs under "4 hours or less, or none".

#### Step 5: Add the generator where it matters

- **Do:** After a long cut on the **Buy** side, split into "generator protects the fridge every time" and "at least once it does not". "Protects" means the fridge never goes more than 4 hours without power.
- **Why:** The second branch catches every reason for failure: no start, empty tank, a stall, or something nobody has thought of. The generator does not appear on the "Do not buy" side because there is none.

#### Step 6: Finish each path with a leaf

```mermaid
flowchart LR
  D["Buy a generator?"]
  D -->|"Buy"| C1(("Longest cut?"))
  D -->|"Do not buy"| C2(("Longest cut?"))
  C1 -->|"4 hours or less, or none"| L1(["Vaccines safe, money spent"])
  C1 -->|"More than 4 hours"| C3(("Fridge protected?"))
  C3 -->|"Every time"| L2(["Vaccines safe, money spent"])
  C3 -->|"At least once not"| L3(["Vaccines spoil, money spent"])
  C2 -->|"4 hours or less, or none"| L4(["Vaccines safe, nothing spent"])
  C2 -->|"More than 4 hours"| L5(["Vaccines spoil, nothing spent"])
```

There are **five leaves, so there are five paths**. Two leaves read the same ("safe, money spent"), but they are reached by different stories, so keep both.

#### Step 7: Attack your own branches

Invent awkward cases. Each must fit **exactly one** branch at every chance node it reaches.

| Awkward case | Where it goes | Branches that fit |
| --- | --- | --- |
| No cuts all season | 4 hours or less, or none | 1 |
| One cut of exactly 4 hours | 4 hours or less, or none | 1 |
| A 1-hour cut and a 10-hour cut | More than 4 hours | 1 |
| Generator runs out of fuel 6 hours before power returns | At least once not | 1 |

#### "The unlikely case is too small to draw"

This is a mistake. Suppose you leave off "At least once not" because generators usually work. The tree now says that buying a generator *guarantees* safe vaccines. Nobody claimed that, but your picture does.

A rare branch may lead to the worst leaf. Draw it, and write "rare" beside it if you have good reason to. **Rare and impossible are different things.**

### Faded Example

> A letter invites you to put **all your savings** into one cargo voyage. "If the ship is in port on the payout date with a full cargo, you receive double your money. If it is in port with at least half a cargo but not a full one, you receive your money back." The small print adds: "If the ship is lost, investors receive nothing."

```mermaid
flowchart LR
  D["Invest all savings?"]
  D -->|"Decline"| L0(["Savings unchanged"])
  D -->|"Invest"| C1(("In port on payout date?"))
  C1 -->|"Yes"| C2(("Cargo?"))
  C1 -->|"No"| C3(("Why not?"))
  C2 -->|"Full"| L1(["Money doubles"])
  C2 -->|"At least half, not full"| L2(["Money returned"])
  C2 -->|"BLANK A"| L3(["BLANK B"])
  C3 -->|"Ship is lost"| L4(["BLANK C"])
  C3 -->|"BLANK D"| L5(["BLANK E"])
```

> [!question] Fill blanks A to E  
> Use only what the letter says. If it does not give a consequence, say so.

> [!check]- Answer & Why
>
> - **A:** Less than half a cargo, including an empty ship. *Why:* the two named cargo branches leave this gap.
> - **B:** Not stated. *Why:* inventing "you lose half" would add a promise the letter never made.
> - **C:** All savings lost.
> - **D:** Any other reason, with the ship not lost (delayed, held by officials and so on). *Why:* "not in port" includes more than sinking.
> - **E:** Not stated.
>
> **What the tree reveals:** the letter leads with two comfortable results. Your tree has five paths after "Invest": one doubles your money, one returns it, one loses everything and two are unexplained.
>
> However well other investors do as a group, **you travel exactly one path**. If yours ends with all savings lost, you have nothing left to invest next time. That leaf has to be on the page.

### Boundary Conditions & Failure Modes

| What goes wrong | Example | Repair |
| --- | --- | --- |
| **Two things can happen together** | "Rain" and "Supplier is late" drawn as sister branches | Use two chance nodes, one after the other |
| **A measured amount has fuzzy edges** | "Under 5 days late" and "over 5 days late" omit exactly 5 | Write "5 days or fewer" and "more than 5 days" |
| **The catch-all hides big differences** | "Anything else" contains both a short delay and total loss | Split it, because the consequences differ |
| **The tree grows too large** | "Drizzle" and "cloudy" lead to identical later splits and consequences | Merge them into one wider branch, such as "no heavy rain" |
| **You get to choose again later** | After seeing early sales, you may order more stock | Add a second decision node *after* that chance result |

Merging is safe when the cases stay inside a branch. Deleting removes them from the tree.

An "anything else" branch closes a gap, but it does not tell you what that case would do. Label its leaf **"unknown"** when that is the truth. Also write your assumptions under the tree, such as "the fridge itself does not break". An assumption that could easily be false deserves its own branch.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: Draw the tree unaided  
> "A baker can accept or decline a large wedding cake order due Saturday. If she accepts, she buys $400 of ingredients today. The couple will pay on delivery, although customers sometimes pay late."
>
> Draw the full tree. Then test it with at least three awkward cases.

> [!check]- Answer & Why  
> One sound tree:
>
> - **Decline** → no order, $400 not spent
> - **Accept** → chance: *What happens by Saturday?*
>   - Couple cancels before delivery → $400 spent, refund or payment not stated
>   - Couple does not cancel, but cake is not delivered → $400 spent, rest not stated
>   - Cake is delivered → chance: *What has been paid within 3 months?*
>     - Full price, all by delivery day → paid on time
>     - Full price, completed after delivery day → paid late
>     - Some, but less than full price → partly unpaid
>     - Nothing → cake and ingredients gone, no payment
>
> **Why:** the paragraph mentions only paying on time or late, which leaves out cancellation, failed delivery and non-payment. The 3-month cut-off is an added assumption. Without some cut-off, "late" and "never" cannot be told apart.
>
> **Awkward cases:** payment in advance counts as "all by delivery day". Half on Saturday and half a week later counts as "completed after". A dropped cake with no cancellation counts as "not delivered".
>
> Your wording may differ. It passes if every case you can invent has exactly one path.

> [!question] Problem 2: Repair someone else's tree  
> A team is updating software on many office computers. A colleague's memo draws one chance node with three branches:
>
> 1. "Update installs cleanly"
> 2. "Update fails and is undone"
> 3. "Some users report slowness"
>
> Find one overlap and one gap, then redraw.

> [!check]- Answer & Why  
> **Overlap:** the update can install cleanly *and* users can report slowness.
>
> **Gap:** the update can fail and the attempt to undo it can fail too.
>
> **Redraw:**
>
> - Chance: *Does every computer install the update?*
>   - **Yes** → chance: *Any reports of slowness?* Yes / No
>   - **No** → chance: *Is every failed computer restored?*
>     - **Yes** → chance: *Any reports of slowness?* Yes / No
>     - **No** → chance: *Any reports of slowness?* Yes / No
>
> **Why:** installation, restoring and slowness are separate questions. Giving each its own node lets them happen together without overlap. This tree has six paths.
>
> "Many computers" also matters. "Installs" and "fails" can both be true on different machines, so the branches must say **every** computer or **not every** computer.

### Retention Anchors

**Decision triggers**

- A paragraph says "we could..." → look for a decision node.
- It says "might", "may" or "usually" → look for a chance node.
- It names only two or three possible results → ask, "What else could happen?"

**Invariants** (things that must always be true)

- Every case fits exactly one branch at each chance node.
- Every path ends in a leaf, even if the leaf says "not stated" or "unknown".
- Splits run in the order you would live through them.

**Error traps**

- **"It's unlikely, so leave it off."** Your tree then treats it as impossible.
- **"These sound like opposites."** Test a mixed case and an in-between case.
- **"I'm sure the list is complete."** Try to break it before trusting it.

## Good Decision, Bad Outcome

## Good Decision, Bad Outcome

### Advance Organizer

You can now name **choices, chances and consequences** and draw them as a tree. This unit uses that tree for a new job: **judging a call that has already been made**.

The problem it solves is common. After a storm, a product launch or a policy, people look at what happened and decide whether the person in charge chose well. That shortcut can punish careful people and reward lucky ones.

**Refresher (ch01.it02):** a decision tree has a decision node where someone chooses, chance nodes where events outside their control happen, and a consequence at the end of each path, with the branches at each node covering every case exactly once.

> [!question] Entry Prediction  
> A storm is coming. Two village captains, in two similar riverside villages, get the same warning: in past storms like this, the river flooded the streets 3 times out of 10.
>
> - **Captain A** moves families to the school gym. No flood comes. People complain about the wasted night.
> - **Captain B** tells families to stay home. No flood comes. People praise her calm judgment.
>
> Who made the better decision? Commit to an answer and one reason.

> [!check]- Answer & Why  
> **Captain A**, if we accept that keeping people out of floodwater is worth a rough night.
>
> Both had the same warning and both saw a dry night. The only difference is what they chose. B's families were exposed to a flood that happened to stay away. Her praise came from the chance event, which she did not control.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the wasted night

Captain A evacuated. At dawn the streets are dry, and a councillor says, "That was a bad decision. Nothing happened."

At the time she chose, she knew three things:

- A storm warning had been issued.
- The river was already rising.
- In 3 of 10 past storms like this, the streets flooded.

At midnight, after the families had moved, the rain upstream stopped. Nobody could have known that when she chose.

#### Representational: the tree she could have drawn

In this diagram, the rectangle marked "Decision" is her choice, circles are chance events, and rounded boxes are consequences.

```mermaid
flowchart LR
    I["KNOWN BEFORE CHOOSING<br/>Storm warning<br/>River rising<br/>Flooded in 3 of 10 similar storms"] -.-> D
    D["Decision:<br/>what to do tonight?"]
    D -->|Evacuate| C1(("Flood?"))
    D -->|Stay| C2(("Flood?"))
    C1 -->|"Yes: 3 of 10"| L1(["Families safe,<br/>rough night"])
    C1 -->|"No: 7 of 10"| L2(["Rough night,<br/>no flood"])
    C2 -->|"Yes: 3 of 10"| L3(["Families caught<br/>in floodwater"])
    C2 -->|"No: 7 of 10"| L4(["Normal night<br/>at home"])
```

The midnight change in the rain appears nowhere in the information box. It arrived too late to be part of the decision.

#### Worked example: judging her call in five steps

| Step | What you do | Result here | Why this step matters |
| --- | --- | --- | --- |
| 1 | **Cover the ending.** Set aside what happened. | Ignore the dry streets for now. | Once you know the ending, it pulls your judgment toward it. |
| 2 | **List what was available then.** | Warning, rising river, 3 of 10 record. | She could only choose using these. |
| 3 | **Draw the tree from that list.** | The tree above. | It shows the paths that did not happen next to the one that did. |
| 4 | **Judge the choice against the tree.** | Evacuating was sound. | Staying leaves families in floodwater in 3 of 10 such storms. Evacuating trades that for a rough night. |
| 5 | **Uncover the ending and rate it separately.** | A rough night that turned out unneeded. | The result still matters to the families. It just answers a different question. |

Step 4 contains a **value judgment**: that people caught in floodwater are far worse than a lost night's sleep. State it openly, so others can see it and challenge it.

#### Faded example: your turn

Carlo's laptop has started making clicking noises. A repair technician tells him that of 10 drives making this noise, about 4 fail within a month. His only copy of his thesis is on it. Copying it to another drive would take ten minutes. He skips it. A month later the laptop still works, and he says, "See? Good call."

Steps 1 and 2 are done: set aside the working laptop; he knew about the noise, the 4 in 10 record, the single copy and the ten-minute fix.

> [!question] Faded Step  
> Complete steps 3 to 5. Describe the tree, rate the decision, then rate the outcome.

> [!check]- Answer & Why  
> **Step 3:** One decision node (copy or skip). After each, a chance node (drive fails or survives). The four consequences are: ten minutes spent and thesis safe (copy, fails); ten minutes spent with no failure (copy, survives); thesis lost (skip, fails); nothing spent or lost (skip, survives).
>
> **Step 4:** **Bad decision.** To save ten minutes, he accepted losing his thesis in about 4 of 10 such cases.
>
> **Step 5:** **Good outcome.** He lost nothing.
>
> **Why:** the surviving drive was the chance event's doing. It adds nothing in favor of his choice.

#### Abstract: the rule

| Term | Plain meaning | Question it answers | Settled when? |
| --- | --- | --- | --- |
| **Information available at the time** | What the decider knew, or could reasonably have found out, before choosing | What could go into the tree? | At the moment of choosing |
| **Decision quality** | How well the choice fitted the tree built from that information | Was this a sensible call? | At the moment of choosing |
| **Outcome quality** | How good the consequence actually reached was | Did things turn out well? | After the chance events |

**The invariant:** judge the choice with the tree that could have been drawn then, whichever consequence actually happened.

---

### First-Principles Mechanism & Misconceptions

#### Why the ending cannot settle it

Between your choice and your result sits at least one chance node. That has two effects:

1. **One choice can lead to different results.** Evacuating can end in a night that saved people or a night that was not needed.
2. **Different choices can lead to results that look alike.** Evacuating and staying can both end with everyone unharmed.

So seeing one result does not tell you how good the choice behind it was. It also feels more informative than it is: the path that happened is vivid, while the others leave nothing to look at.

Experiments by Baron and Hershey (1988) found that people tended to rate the same decision, made on the same information, as worse when it was followed by a bad result.

#### Predict → Refute → Repair

> [!question] Predict  
> A patient has serious, lasting pain. A surgeon recommends an operation that, for patients like this one, goes well 99 times out of 100. The patient agrees and suffers the rare serious complication. Someone says, "The complication proves they should not have operated." Do you agree?

> [!check]- Answer & Why  
> **No.** The complication shows that the outcome was bad. It does not show that the decision was.
>
> **Refute:** picture 100 such patients, each with the same information and the same recommendation. If results decided quality, the identical call would be "good" for 99 and "bad" for 1. Nothing about the choosing differed.
>
> **Repair:** treat the bad result as a reason to **review the tree**, not as the verdict. Was the 99 in 100 figure right for this patient? Was there a test that should have been done? Was another treatment open?

#### Where the rule stops

- **"I didn't know" is not always a defense.** If a warning was one phone call away and the stakes justified the call, it counts as available.
- **Later knowledge does not count.** A fact that appeared after the choice cannot be added to the tree.
- **A bad result can expose a bad decision.** A review may find an ignored warning. The decision was then poor from the moment it was made; the result only prompted you to look.
- **Feeling sure is not evidence.** A confident decider with a thin tree has still decided poorly.
- **A sound call offers no promise.** It can suit nights like this one and still leave you worse off on this particular night.

A practical habit: **write down your information and reason before the result arrives.** Memory tends to drift toward the ending.

---

### Contrasting Cases

The two qualities vary separately, so there are four combinations.

|  | **Good outcome** | **Bad outcome** |
| --- | --- | --- |
| **Good decision** | A vendor hears rain is likely, covers her goods, and rain comes. Her stock stays dry. | A team tests an update and prepares a quick way to undo it. A rare fault still takes the site down for ten minutes. |
| **Bad decision** | A rider skips his helmet and arrives unhurt. | A team releases an untested update with no way to undo it. The site is down all weekend. |

Look at the bottom right. The bad result matches the bad decision, but it is not the **reason** the decision was bad. Skipping tests was already poor before anything broke.

#### Example and non-example of a review

| Proper review | Non-example |
| --- | --- |
| "The record showed flooding in 3 of 10 similar storms and the river was rising, so moving families was sound." | "The river never rose, so moving families was a mistake." |
| Uses information from before the choice. | Uses only the ending. |
| Would read the same whether or not it flooded. | Would flip if it had flooded. |

A quick test: **would your verdict on the choice survive a different ending?**

---

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> In your own words, why can't a single result tell you whether a decision was good?

> [!check]- Answer & Why  
> A chance event sits between the choice and the result. The same choice can produce good or bad results, and different choices can produce similar ones. The quality of the choice depends on what could be known when it was made, which the result does not change.

> [!question] 2. Discrimination  
> A shop ordered holiday stock. For each statement, say what it is judging, or what is wrong with it.
>
> a. "The order lost money."  
> b. "They never asked for the supplier's delivery record, which was one email away."  
> c. "They should have allowed for the port strike, which was announced, with no earlier warning, a week after they ordered."  
> d. "It sold out, so it was a smart order."

> [!check]- Answer & Why  
> a. **Outcome quality.** It reports where things ended up.  
> b. **Decision quality.** Useful information was reasonably available and was not gathered.  
> c. **Invalid.** It adds information that did not exist when they chose.  
> d. **Invalid.** It uses a good outcome as proof of a good decision. You would need to know what they knew when ordering.

> [!question] 3. Novel transfer: a policy risk memo  
> A health officer saw dengue cases rising. Records showed that in 6 of 10 past seasons with a similar rise, an outbreak followed. Ordering supplies after an outbreak began would take three weeks. She ordered ₱2 million of supplies early.
>
> An audit memo says: "No outbreak occurred and the supplies went unused. A mosquito-control drive, announced three weeks after the order, kept cases low. Her judgment was poor."
>
> Evaluate the memo. Describe the tree, give your verdict and name one finding that could change it.

> [!check]- Answer & Why  
> **The memo's errors:** "no outbreak" and "unused" describe the outcome. The control drive is later information, assuming she had no way to learn of it beforehand.
>
> **Tree:** order early or wait; then outbreak (6 of 10) or no outbreak (4 of 10). The consequences are: supplies ready (order, outbreak); money tied up in unused supplies (order, none); patients waiting on late supplies (wait, outbreak); money kept (wait, none).
>
> **Verdict:** ordering early looks **sound**, if delayed supplies would seriously harm patients and that harm outweighs the cost of unused stock. The memo's facts do not show poor judgment.
>
> **What could change it:** she could easily have learned of the planned drive; a smaller or returnable order was open and would have met the need; the rise in cases was a known counting error; or the unused supplies were bound to expire and she had not checked. Each concerns what was available when she chose.

> [!question] 4. Spiral link (ch01.it01)  
> Using **choice**, **chance event** and **consequence**: which do you judge for decision quality, and which for outcome quality? What does each depend on?

> [!check]- Answer & Why  
> **Decision quality** judges the **choice**, set against the possible chance events and consequences that could be foreseen.
>
> **Outcome quality** judges the **consequence actually reached**. It depends on both your choice and the chance event. You control only the first, so the consequence cannot be read as a pure score of your choosing.

---

### Retention Anchors

**Primitives**

- **Information available:** what was known or reasonably findable before choosing.
- **Decision quality:** the fit between the choice and the tree built from that information.
- **Outcome quality:** how good the reached consequence was.

**Causal edges**

- Information available → the tree that can be drawn → the basis for judging the choice.
- Choice + chance event → consequence → outcome quality.
- Bad outcome → reason to review → not proof of a bad decision.

**Refuted misconceptions**

- "It went badly, so the choice was bad." A sound choice can meet an unlucky chance event.
- "It went well, so the choice was good." A poor choice can be rescued by luck.
- "I didn't know, so I'm in the clear." Not if you could reasonably have found out.

**One line to keep:** cover the ending, draw the tree from what could be known then, judge the choice, and only then look at what happened.

## Known Chances, Contested Chances and Missing Branches

## Known Chances, Contested Chances and Missing Branches

### Advance Organizer

In **ch01.it02: Drawing a Decision Tree**, you drew choices we control (squares), chance events we do not control (circles) and consequences (leaves), with branches that cover every case exactly once.

A tree can be neatly drawn and still mislead you in two ways:

1. A number on a branch may look known when it is not.
2. A branch may be missing altogether.

This unit teaches you to check both before you use any number. A **memo** here means a short document that recommends a decision.

### Entry Prediction

> [!question] Commit before reading on  
> A food co-op (a shop owned by its members) may build a cold-storage building beside a river. Its memo says:
>
> 1. "Chance the compressor (the motor that keeps the room cold) fails in year one: **4%**."
> 2. "Chance the river floods the site in a given year: **4%**."
> 3. "Chance home delivery makes our pickup depot useless within 10 years: **4%**."
>
> Are these three chances equally well known? Rank them, and write down what you would ask to see.

> [!check]- Answer & Why  
> The printed numbers match, but what stands behind them may not. A good first question is "4% **of what**?" You want to know which past cases were counted, whether they resemble this case, and whether another sensible method would give a similar figure. The memo lines alone cannot tell you.

### Intuition to Formalism

#### Step 1: Concrete, the trail behind each number

You ask the memo's author where each figure came from.

- **Compressor:** the maker's service records show that 200 of 5,000 identical units, used in the same climate and for the same work, failed in their first year. $200 \div 5000 = 0.04$.
- **Flood:** the author copied an older study. In its 25 years of river-level readings, water reached the site level in 1 year. $1 \div 25 = 0.04$. Land upstream was cleared 8 years ago, after the study ended. In those 8 years, water reached that level in 2 years. $2 \div 8 = 0.25$.
- **Delivery:** the strategy lead said, "It feels unlikely. Call it 4%."

Now see what **one more bad case** would do to each figure:

| Chance | Trail behind "4%" | With one more bad case | Label |
| --- | --- | --- | --- |
| Compressor fails | 200 of 5,000 matching units | 201 of 5,000 = 4.02% | **Well-founded** |
| River floods | 1 of 25 years, before the land changed | 2 of 25 = 8% | **Contestable** |
| Delivery takes over | One person's impression | There is no count to add to | **Indefensible** |

The compressor figure barely moves. The flood figure doubles. The delivery figure was never tied to any cases.

The flood record can also be read in three ways:

| Which years you count | Flood years | Chance per year |
| --- | --- | --- |
| The old study | 1 of 25 | 4% |
| Old and recent together | 3 of 33 | about 9% |
| Since the land was cleared | 2 of 8 | 25% |

The highest reading is $25 \div 4 = 6.25$ times the lowest. This does not prove that the true figure is 25%. Eight years is a short record, and they may simply have been wet ones. It shows that a sensible person could defend quite different numbers.

#### Step 2: Representational, the memo's tree

```mermaid
flowchart LR
  D["Choice: where to put cold storage?"]
  D -->|"Build by river"| C1(("Compressor, year one"))
  D -->|"Rent in town"| R["Leaf: higher rent, small space"]
  C1 -->|"fails: 4%, well-founded"| L1["Leaf: stock spoils"]
  C1 -->|"runs"| C2(("River, a given year"))
  C2 -->|"floods: 4%, contestable"| L2["Leaf: building damaged"]
  C2 -->|"stays dry"| C3(("Home delivery, 10 years"))
  C3 -->|"takes over: 4%, indefensible"| L3["Leaf: depot sits empty"]
  C3 -->|"does not"| L4["Leaf: cheap storage in use"]
```

#### Step 3: Abstract, the rule

> **A chance is only as good as the trail behind it. A tree is only as good as the branches in it.**

Here are the three new ideas:

- **Risk with well-founded chances:** you do not know what will happen, but you have solid grounds for the number. The grounds may be many matching past cases, or a known physical setup, such as 1 winning ticket among 500 in a fairly mixed drum.
- **Deep uncertainty:** you have no defensible basis for picking one number over a very different one. You may not even know what all the branches are.
- **Model error:** a **model** is a simplified stand-in for the world, such as a set of past cases, a formula or a tree. Model error is a gap between the stand-in and the world that matters for your decision.

To label a chance node, ask three questions:

| Question | What to look for |
| --- | --- |
| **1. Count or setup?** | How many cases, out of how many? Or what physical arrangement fixes the chance? |
| **2. Same kind?** | Do those cases match this one, under conditions that still hold? |
| **3. Rival method?** | Would another sensible approach give about the same number? |

- **Well-founded:** all three hold up.
- **Contestable:** there is relevant evidence, but question 2 or 3 leaves room for noticeably different numbers.
- **Indefensible:** there is no relevant count, setup or tested explanation to support any particular number.

"Indefensible" describes the **number**. The event may still matter a great deal, and you may still have to decide.

### First-Principles Mechanism & Misconceptions

#### Why a printed number loses information

```mermaid
flowchart LR
  E["Evidence: cases counted"] --> M["Model: assumes those cases match ours"]
  M --> N["Number: 4%"]
  N --> P["Line in memo"]
  W["Conditions change"] -.->|"can break"| M
  M -.->|"also shapes"| B["Which branches get drawn"]
```

The memo keeps the final number and often drops the trail. A count of 5,000 matching units and a guess can both end up as "4%".

#### Misconception: "The memo prints a number, so the chance is known"

> [!question] Predict  
> A consultant revises the flood line to "4.00%, calculated using our proprietary model". Is the chance now better known?

> [!check]- Answer & Why  
> **Refute:** not on this information. Extra decimal places and a firm tone add no flood years to the record. The same old study may still sit underneath, and the land has still changed.
>
> **Repair:** ask for the trail. A model could improve the estimate, for instance if it accounts for the cleared land and has been checked against recent river levels. The name "model" alone does not show that.

#### Looking for missing branches

A record shows what happened in the cases counted. The deepest water in 33 years is **not** the deepest water the river can produce. "Floods" may hide both ankle-deep water and water up to the roof.

Walk along every path and ask:

1. **What else could happen** between the choice and the leaf?
2. **What could knock out the protection** we rely on? A flood might cut power and also stop the backup generator.
3. **Does one branch hide very different consequences?** Split shallow flooding from deep flooding.
4. **What could change** during the life of the decision? The memo gives a one-year flood figure, although the building will be used for many years.

For example, the building could stay dry while the road to it is under water. "Stays dry" hides that. A better river node has these branches:

- Water enters the building.
- The building stays dry, but the road is cut.
- The building stays dry, and the road stays open.

Each case now has exactly one place. A branch called "something else" can remind you that the list may be incomplete, but it is no substitute for naming the cases you can foresee.

#### Boundaries of the labels

- **A well-founded 4% can still happen to you.** A compressor failure does not by itself show that the number was wrong.
- **Labels can expire.** If the maker changes the compressor's design, the old 5,000 units may no longer match.
- **Deep uncertainty does not mean "very unlikely".** Deleting the delivery branch would treat the event as if it could not happen. Keep it, write "no defensible number" and note what evidence would help.

### Contrasting Cases

| Case | Trail | Label and reason |
| --- | --- | --- |
| A courier asks about a flat tyre on a van in a given week | 120 flats in 4,000 van-weeks, same vans and routes | **Well-founded:** many matching cases, $120 \div 4000 = 3\%$ |
| The same courier opens rural routes | Only the city-route count is available | **Contestable:** relevant vehicles, but different roads |
| A firm asks whether a not-yet-invented material will replace its product within 20 years | A director says "10%" | **Indefensible:** no matching cases or tested basis |
| **Non-example of model error:** one city van gets a flat | The city-route count still matches | A 3% event happened. This alone does not show a fault in the model |

The first two rows concern the same event. Their labels differ because the evidence fits one situation better than the other.

#### Faded Example

A ferry firm is deciding whether to buy a used boat. Its memo gives two chances.

**A: "A sailing day is cancelled for rough seas: 5%."** The port log shows 182 cancelled days out of 3,650, for this route and this type of boat.

- **Count:** $182 \div 3650$ is about 0.05.
- **Same kind:** same route and boat type. We are told of no change in conditions.
- **Rival method:** splitting the ten years into two halves gives similar figures.
- **Label:** well-founded, because all three checks hold up.

**B: "The engine needs a major repair this year: 5%."** The figure comes from the maker's records for new engines. This engine is 14 years old, and part of its service history is missing.

> [!question] Your turn: label B  
> Apply the three questions.

> [!check]- Answer & Why  
> **Contestable.** There is a count and it concerns this engine design, so the figure has some relevance. It fails the "same kind" check: a 14-year-old engine with gaps in its history differs from a new one. Records of similar used engines, plus an inspection, would give better grounds. If none of the new-engine evidence could reasonably carry over, you could argue for "indefensible", but you would need to say why.

> [!question] Your turn: repair the tree  
> The memo's only branches for the engine are "major repair" and "no major repair". What is hidden inside "major repair"?

> [!check]- Answer & Why  
> Split it by where and how the failure happens: found at the dock, or breakdown at sea with passengers aboard. "No major repair" stays as the third branch. A dockside fault may mean lost sailings, while a breakdown at sea can also endanger people. Treat any repair found at the dock as one branch and any that begins at sea as the other, so the cases do not overlap.

### Exit Check (Unassisted Production)

Answer without looking back.

> [!question] 1. Mechanism recall  
> Why can two identical printed chances deserve different labels? Name the three checks.

> [!check]- Answer & Why  
> A printed number hides how it was produced. Check for a **count or known setup**, whether the cases or setup are of the **same kind** under current conditions, and whether a **rival method** gives a similar figure. The label depends on that trail, not on the number's size or precision.

> [!question] 2. Discrimination  
> Label each chance.
>
> - **A:** Drawing your ticket from a fairly mixed drum of 1,000, where you hold one ticket.
> - **B:** "17.3% that a brand-new technology ends our industry within 25 years", with no source.
> - **C:** A new app's sign-up chance, taken from a similar app's launch in another country.

> [!check]- Answer & Why
>
> - **A: well-founded.** The physical setup fixes the chance at 1 in 1,000, even without past draws.
> - **B: indefensible.** The decimal looks precise, but nothing shown supports it over a very different number.
> - **C: contestable.** The other launch is relevant, but the country, users and competitors may differ.

> [!question] 3. Novel transfer  
> A school plans to move exams online for 2,000 students working from home. Its memo says: "Chance the exam system crashes: 1%. The seller ran 100 practice exams with 20 users each, and 1 crashed."
>
> Label the chance. Then propose at least two missing branches.

> [!check]- Answer & Why  
> The label is **not well-founded**. There is a count, but 20 users are not the same kind of case as 2,000 users at once. I would call 1% **indefensible for the full exam**, since no test came near that load. "Contestable" can be defended if you give evidence that the small tests still tell us something about the large case.
>
> Possible branches include: the system slows badly without crashing; some students lose home internet or power; logins fail at the start; exam questions leak. Good branches affect the consequence. When you add them to a tree, define them so that overlapping events are handled, for example "crashes", "stays up but is too slow to use" and "works normally".

> [!question] 4. Spiral link: trees and decision quality  
> A board rented in town instead of building by the river. No flood reached the site in the next three years. A member says, "Renting was clearly a bad decision."
>
> Does the outcome show that? Also check this proposed river node: "flood", "road cut", "dry".

> [!check]- Answer & Why  
> No. **Decision quality** depends on the reasoning and the information available at the time. **Outcome quality** is how things turned out. Three dry years do not by themselves show that renting was poor, nor that it was wise.
>
> The three branches also fail the coverage rule. A flood can cut the road, so "flood" and "road cut" overlap, and "dry" is unclear about the road. Use: water enters the building; building dry but road cut; building dry and road open.

### Retention Anchors

**Primitives**

- **Well-founded:** solid count or known setup that fits this case.
- **Contestable:** relevant evidence that supports more than one defensible number.
- **Indefensible:** no sound basis for a particular number.
- **Deep uncertainty:** the situation in which you cannot defend a number, and perhaps cannot list the branches.
- **Model error:** the stand-in differs from the world in a way that matters.

**Causal edges**

- Cases or setup → model → number → memo
- Conditions change → old cases may stop fitting → label must be checked again
- Missing branch → a possible consequence never enters the decision

**Refuted misconceptions**

- "It is printed, so it is known." Ask for the trail.
- "More decimals mean better knowledge." Precision is not evidence.
- "The worst on record is the worst possible." A record covers only the cases counted.
- "No defensible number means ignore it." Keep the branch and say what is unknown.

**The habit:** circle each chance node, ask "4% of what?", then ask "What else could happen?"

## Chapter 1 Synthesis: Decisions as Trees

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    I["Information known or reasonably findable"] --> T["Tree drawn before the ending is known"]
    T --> D["Decision node: a choice we control"]
    D --> C["Chance node: something we do not control"]
    Q["Ask: What else could happen?"] --> C
    C --> L["Leaf: a consequence, even if unknown"]
    C --> N["A number on a branch: 4% of what?"]
    N --> S["Label: well-founded, contestable or indefensible"]
    S --> J["Decision quality: does the choice fit the tree?"]
    T --> J
    L --> O["Outcome quality: how good was the result?"]
    O -.->|"a bad result prompts review, not proof"| J
    M["Model error or missing branch"] -.->|"distorts"| T
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when... | Use the second when... | Failure if mixed up |
| --- | --- | --- | --- |
| **Choice** vs **chance event** | Deciding is enough to make it happen | The world or other people settle it | "We will sell out" gets treated as a plan |
| **Decision quality** vs **outcome quality** | Judging the choice against what could be known then | Judging what someone ended up with | Luck gets praised or blamed as judgment |
| **Unlikely** vs **impossible** | It could happen, though rarely | The setup rules it out | A rare branch vanishes from the tree |
| **Opposites in speech** vs **complete branches** | Two words merely sound opposed, so test them | Every case fits exactly one branch | Mixed and in-between cases have no home |
| **Well-founded** vs **contestable** | A solid count or known setup fits this case | Relevant evidence supports more than one number | One figure hides a real disagreement |
| **Contestable** vs **indefensible** | There is evidence to argue from | There is no sound basis for a particular number | A guess looks like a measurement |
| **No number** vs **no branch** | You cannot defend how likely it is | The case cannot happen | Unknown quietly becomes zero |

### Interleaved Practice Set

> [!question] 1. The iced tea stall  
> A club writes: "We will sell iced tea at Saturday's fair. We will sell all 80 cups. It will be either sunny or rainy."  
> Which "we will" is a real choice? Repair the weather split, then sketch the tree.

> [!check]- Answer & Why  
> Offering iced tea is a **choice**. Selling all 80 cups is a **chance event**, because buyers settle it.
>
> "Sunny or rainy" leaves out a cloudy dry day, mixes up a day with both, and ignores a cancelled fair. One repair:
>
> 
>
```plaintext
[Choose: sell iced tea]
└── (Does the fair run Saturday?)
    ├── No  → leaf: no sales at the fair
    └── Yes → (Any rain during fair hours?)
        ├── Yes → (Cups sold: all 80 / fewer than 80)
        └── No  → (Cups sold: all 80 / fewer than 80)
```
>
> Each sales branch ends in a leaf. "Sell something else" or "do not sell" could be added as other choices if the club is still deciding.

> [!question] 2. Two applications  
> A submission page warns that it often fails in the last hour. Ben does not read the warning, submits two minutes before the deadline, and gets through. Carla reads it, submits two days early, and receives a confirmation. The organizer later loses her file. Who decided better?

> [!check]- Answer & Why  
> **Carla**, on the information given. Ben could reasonably have found the warning, so "I didn't know" does not clear him. His good outcome came despite a risk he could have reduced.
>
> Carla's bad outcome is a reason to review, for example whether to check that the file is listed. It does not show that submitting early was a mistake.

> [!question] 3. The "4%" supplier  
> A shop memo says: "Deliveries are late 4% of the time, so ignore lateness. Deliveries are either on time or late." The 4% came from 2 late arrivals in 50 deliveries. The supplier has since changed its route. What is wrong?

> [!check]- Answer & Why
>
> - **4% of what?** Of 50 deliveries on the old route. It may have been a reasonable estimate then. For the new route it is at best **contestable**, and only if there is a reason to think the old record still applies.
> - **Ignoring it** treats a possible event as impossible.
> - **What else?** A delivery might never arrive, arrive partly filled or arrive damaged. Timing and condition are separate questions, so give them separate chance nodes.

> [!question] 4. "Leaving early was useless"  
> Jo left early, hit a road closure and still arrived late. Jo concludes that leaving early made no difference. Test this two ways.

> [!check]- Answer & Why
>
> - **Fix the world, vary the choice:** with the same closure, how late would Jo have been after leaving later? Possibly much later, though we would need the facts.
> - **Fix the choice, vary the world:** with Jo leaving early and the road open, Jo might have been on time.
>
> The result came from the choice **and** the closure. One late arrival does not show the choice contributed nothing. Also ask whether the closure had been announced, since that changes how good the decision was.

### Novel Transfer Challenge

> [!question] The traveling beehives  
> Dev can move his two hives to an orchard for blossom season or leave them home. A helper writes:
>
> "At the orchard we will get more honey. The bees will either thrive or die. There is a 10% chance of pesticide spraying. Nothing else can go wrong."
>
> No source is given for the 10%. The orchard owner has a spray schedule, but nobody asks for it. Dev moves the hives and gets a large harvest. The helper says, "That proves we decided well."
>
> 1. Which claim treats a chance event as controlled?
> 2. Repair "thrive or die."
> 3. Label the 10%.
> 4. Draw the tree and judge the helper's conclusion.

> [!check]- Answer & Why
>
> 1. **"We will get more honey."** Dev controls where the hives go, not how much honey they make.
> 2. A complete split for the two colonies: **neither harmed / some harm, at least one survives / both lost**. This covers weakened bees and the loss of one hive.
> 3. **Indefensible as presented.** There is no trail and no "of what?". The schedule might give a much better basis.
> 4. The tree:
>
> 
>
```plaintext
[Choose a location]
├── Orchard ─┐
└── Home ────┴─ (under each: Is there spraying near the hives this season?)
                ├── Yes → (Harm to colonies) → (Honey amount) → leaf
                └── No  → (Harm to colonies) → (Honey amount) → leaf
```
>
> Home needs its own chance nodes, since staying put is not automatically safe. Harm also stays possible without spraying (disease or theft, for instance).
>
> The large harvest is a **good outcome**, but it does not prove a good decision. The schedule was reasonably findable and could have changed the tree. Moving might still have been a sound choice after checking it, but this process had not established that.


# Counting Futures: Probability, Expected Value and the First Ruin Bet

## Probability as a Share of Futures

## Probability as a Share of Futures

### Advance Organizer

A risk memo says, "There is a 70% chance the port strike ends before Friday." What exactly is being claimed, and what is it saying about the other possibility?

| You already have | This unit adds | What it lets you do |
| --- | --- | --- |
| "Out of how many?" | A share of possible **futures** | Read a chance as a count |
| Decision trees | Numbers on the chance branches | See how much room each branch gets |
| Known versus contested chances | Where a number comes from | Ask how far to trust it |

**Refreshers.** A proportion is a part out of a whole, such as 7 out of 10. In a decision tree, a square marks a choice we control, a circle marks a chance event we do not control, and each path ends at a leaf showing a consequence.

A **probability** is a number from 0 to 1 (equally, 0% to 100%) that says how likely something is. This unit gives that number a picture you can count.

> [!question] Entry Prediction  
> A forecaster says there is a 70% chance of rain tomorrow. Tomorrow stays dry. Which is it?
>
> - **A.** She was wrong.
> - **B.** She was right.
> - **C.** This one day cannot settle it.
>
> Commit to a letter and one reason before opening the answer.

> [!check]- Answer & Why  
> **C.** "70% chance of rain" also says there is a 30% chance of a dry day. A dry day is something her statement allowed for. It does not prove her number was good either, since someone who said 40% also allowed for a dry day.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Something you can repeat

A bag holds 10 tokens: 7 blue and 3 red. You make a random draw, record the colour, put the token back, shake the bag and draw again. This program imitates that:

```python
import random

tally = 0
for trial in range(1, 10001):
    if random.random() < 0.70:      # counts as "blue"
        tally = tally + 1
    if trial in (10, 100, 1000, 10000):
        print(trial, tally / trial)
```

An illustrative run (yours will differ):

| Draws so far | Blue draws | Share blue |
| --- | --- | --- |
| 10 | 5 | 0.50 |
| 100 | 74 | 0.74 |
| 1,000 | 689 | 0.689 |
| 10,000 | 7,018 | 0.7018 |

Short stretches can land well away from 0.70. As the run gets long, the share settles close to it. That settled share is the **long-run proportion**, the first meaning of probability. It applies when the same setup can be run again and again.

#### Step 2: Something that happens once

The port strike will either end before this Friday or it will not. You cannot rerun this week 10,000 times.

Here the 70% is a **degree of belief**: how strongly the information available now supports the event. To make it concrete, compare it with the bag. Saying "70% the strike ends" means you would be just as willing to bet on the strike ending as on drawing blue from a bag with 70 blue tokens out of 100.

So picture **100 imagined futures**, all consistent with what you know today. In 70 of them the strike has ended by Friday. These futures are a thinking tool, not 100 events that will occur.

#### Step 3: Draw it

Take the rain forecast: 70 of 100 imagined tomorrows are rainy.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 300" width="520" role="img" aria-label="Grid of 100 futures, 70 with rain and 30 without (svg_diagram)">  
<title>100 futures: 70 with rain, 30 without (svg_diagram)</title>  
<rect width="520" height="300" fill="`#ffffff`" />  
<text x="20" y="26" font-family="sans-serif" font-size="14" fill="`#111111`">100 imagined tomorrows (svg_diagram)</text>  
<rect x="20" y="40" width="240" height="168" fill="`#2b6cb0`" />  
<rect x="20" y="208" width="240" height="72" fill="`#f6ad55`" />  
<path d="M20 40H260M20 64H260M20 88H260M20 112H260M20 136H260M20 160H260M20 184H260M20 208H260M20 232H260M20 256H260M20 280H260M20 40V280M44 40V280M68 40V280M92 40V280M116 40V280M140 40V280M164 40V280M188 40V280M212 40V280M236 40V280M260 40V280" stroke="`#ffffff`" stroke-width="2" fill="none" />  
<text x="280" y="115" font-family="sans-serif" font-size="14" fill="`#111111`">Blue: 70 squares, rain</text>  
<text x="280" y="137" font-family="sans-serif" font-size="14" fill="`#111111`">70 out of 100 = 0.70</text>  
<text x="280" y="240" font-family="sans-serif" font-size="14" fill="`#111111`">Orange: the other 30, no rain</text>  
<text x="280" y="262" font-family="sans-serif" font-size="14" fill="`#111111`">30 out of 100 = 0.30</text>  
</svg>

Every square is coloured once. None is both colours and none is blank. Where a square sits in the grid means nothing; only the count matters.

The same numbers go on the chance branches of a tree. Suppose you are choosing where to hold a school fair:

```mermaid
flowchart LR
    D["Where to hold the fair?"]
    D -->|"outdoors"| C1(("Rain?"))
    D -->|"in the hall"| C2(("Rain?"))
    C1 -->|"rain: 70 of 100"| L1["Soaked stalls"]
    C1 -->|"no rain: 30 of 100"| L2["Big crowd in the sun"]
    C2 -->|"rain: 70 of 100"| L3["Dry but cramped"]
    C2 -->|"no rain: 30 of 100"| L4["Cramped on a fine day"]
```

Your choice changes the consequences. In this tree it does not change the chance of rain.

#### Step 4: The rule

Write $P(A)$ for "the probability of $A$", where $A$ is some event. In 100 futures, $A$ happens in $100 \times P(A)$ of them. Every remaining future is one where $A$ does not happen. This gives the **complement rule**:

$$
P(\text{not } A) = 1 - P(A)
$$

"Not $A$" is called the **complement** of $A$: everything else. For rain, $1 - 0.70 = 0.30$.

| Percent | Decimal | Fraction | Futures with $A$ | Futures with not $A$ |
| --- | --- | --- | --- | --- |
| 70% | 0.70 | 7/10 | 70 of 100 | 30 of 100 |
| 25% | 0.25 | 1/4 | 25 of 100 | 75 of 100 |
| 100% | 1 | 1/1 | 100 of 100 | none |

#### Worked example: a flood wall memo

The memo reads: "There is a 92% chance the flood wall holds."

| Step | Action | Why this step |
| --- | --- | --- |
| 1. Sharpen the event | "No river water gets past the wall between 1 June and 30 November this year" | Each future must be clearly yes or no |
| 2. Count futures with it | 92 of 100 imagined seasons | A share becomes something you can picture |
| 3. Count the rest | $100 - 92 = 8$ | Each season is in one group or the other |
| 4. Open up "the rest" | Water over the top, a breach, a gate left open, causes nobody has listed | "Not holding" covers every way of failing |
| 5. Name the kind of number | A degree of belief about one particular season | It rests on evidence and assumptions you can question |

**Plain reading:** "On current evidence, water gets past the wall in 8 of 100 seasons like the one ahead." The reassuring "92%" and the worrying "8 in 100" are the same claim.

> [!question] Faded Example 1  
> A memo says: "Probability 0.85 that the new payroll system is working for all staff by 1 March."  
> Steps 1 and 2 are done: the event is sharp, and it happens in 85 of 100 futures. Complete steps 3 and 4.

> [!check]- Answer & Why  
> **Step 3:** $100 - 85 = 15$ futures, so the probability is 0.15.
>
> **Step 4:** The 15 include every way of missing the target: a late launch, a launch that pays only some staff, a cancelled project. "It launches a week late" is only one part of the rest.

> [!question] Faded Example 2  
> A memo says: "There is a 0.4% chance this dam fails next year." Choose a suitable number of imagined futures, then count both groups.

> [!check]- Answer & Why  
> Use **1,000** futures: the dam fails in 4 and does not fail in 996.
>
> With 100 futures you would get 0.4 of a future, which is hard to picture and easy to round down to "never". The rule is unchanged: $1 - 0.004 = 0.996$. Only the size of the imagined crowd changes.

### First-Principles Mechanism & Misconceptions

#### Why the rule works

The two branches "$A$" and "not $A$" cover every case exactly once. So their counts must fill all 100 futures, with no overlap and no gap. Knowing one count fixes the other.

This applies to degrees of belief too. If you say 0.70 for rain and 0.50 for no rain, you have described 120 futures out of 100. Beliefs may differ between people, but each person's numbers must fit together.

#### Where care is needed

- **The complement is everything else.** For "the shipment arrives on time", the complement is not just "it arrives late". It may be lost, seized or never sent. Naming only "late" creates a missing branch.
- **The event needs a clear line.** "The project goes well" cannot be counted, because people will disagree about which futures belong.
- **The picture does not improve the evidence.** A grid of 100 squares looks equally crisp for a well-tested die and for a guess about a new technology. With well-founded chances the number can carry weight. Under deep uncertainty, or with model error, the true share may be very different, and you should say so.

#### Misconception: "70% was forecast, it didn't happen, so the forecast was wrong"

> [!question] Predict  
> An analyst writes: "70% chance the strike ends before Friday." The company plans on it. The strike continues. A manager says, "Your forecast was wrong." Do you agree? What would you need to check?

> [!check]- Answer & Why  
> **Not on this evidence alone.** The forecast placed the continuing strike in 30 of 100 futures. Work through the refutation and repair below.

**Refute.** Draw one token from a bag with 70 blue and 30 red, and get red. The bag did not have the wrong contents. You drew one of the 30. A red draw is less likely than a blue one, but far from impossible.

**Repair.** Replace "Did it happen?" with "Was 70 a reasonable share, given the information available at the time?" This keeps decision quality and outcome quality apart. You can challenge the number in two ways:

1. **Check the evidence used then.** If the union had already publicly refused all talks and the analyst missed it, 70% was poorly founded, whatever happened afterwards.
2. **Check many such calls.** Collect many occasions when this analyst said 70%. If those events happened in only about 40 of 100 cases, the numbers are misleading.

One exception: a claim of 100% or 0% leaves no futures for the other result. A single contrary case shows it was wrong.

**The opposite mistake** is reading 70% as "it will happen". That erases 30 futures. The manager should have asked, before Friday, "What do we do if the strike continues?"

### Contrasting Cases

| Statement | What kind of number? | What are the "100"? | What does the other 30 or so mean? |
| --- | --- | --- | --- |
| A fair die shows 1, 2, 3 or 4 with probability 2/3 | Long-run proportion | Many rolls, per hundred | About 33 in 100 rolls show 5 or 6 |
| 0.70 chance a rival launches a competing product this year | Degree of belief | Imagined versions of this year | 30 futures with no launch this year |
| **Non-example:** 70% of residents support a flood levy | Share of people who exist now | Residents, per hundred | 30 residents per hundred do not support it |
| **Non-example:** Sales are forecast to rise 70% | Percentage change (multiplier 1.7) | No count of 100 cases | There is no "30% left over" |

The third row is the tricky one. Counting the rest works for residents, but 70% support is **not** a 70% chance the levy passes. If the support figure is accurate, everyone votes accordingly and a simple majority is enough, passing could be close to certain. Always ask: 70 out of 100 *what*?

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> Explain to a colleague why $P(\text{not } A) = 1 - P(A)$. Use 100 futures.

> [!check]- Answer & Why  
> Each of the 100 futures either has $A$ or does not, never both and never neither. So after counting the futures with $A$, all the others belong to "not $A$". Dividing both counts by 100 gives shares that total 1. The key is that "not $A$" means everything else.

> [!question] 2. Discrimination  
> Which of these is impossible?
>
> - **X.** One analyst: 0.6 that a bill passes this session, 0.4 that it does not.
> - **Y.** One analyst: 0.6 that it passes, 0.3 that it does not.
> - **Z.** One analyst says 0.6 that it passes; another says 0.45.

> [!check]- Answer & Why  
> **Only Y.** It accounts for 90 of 100 futures and leaves 10 where the bill neither passes nor fails to pass, which cannot happen. X fits the complement rule. Z is a disagreement between two people's degrees of belief. They may have different information or judge it differently, and at least one may be poorly founded, but neither contradicts themselves.

> [!question] 3. Novel transfer  
> A hospital memo states: "The backup generator has a 99.2% chance of starting when the power fails." Restate it as counts, say what the complement contains, and judge this: "It failed to start last night, so the memo was false."

> [!check]- Answer & Why  
> In 1,000 imagined power cuts, it starts in **992** and does not start in **8**.
>
> The 8 include every way of not starting: no fuel, a flat battery, a faulty switch, unlisted causes.
>
> One failure does not prove the figure false, because the memo allowed for failure. It is a reason to check the evidence: was the generator tested, fuelled and maintained as the estimate assumed? The hospital should also have a plan for the 8, because the consequence is severe.

> [!question] 4. Spiral link: proportions and percentage change  
> An upgrade cuts the chance of a delay from 0.30 to 0.15. A summary says, "Delay risk is halved, so the chance of being on time has doubled." Is that right?

> [!check]- Answer & Why  
> **No.** The on-time chance is the complement: it moves from $1 - 0.30 = 0.70$ to $1 - 0.15 = 0.85$. As a multiplier that is $0.85 / 0.70 \approx 1.21$, about a 21% rise. Halving one share moves 15 futures across. It does not double the other group.

> [!question] 5. Spiral link: missing branches  
> A tree for a drug application shows "approved: 60 of 100" and "rejected: 25 of 100". What is wrong, and what should you ask?

> [!check]- Answer & Why  
> Only 85 futures are accounted for. $100 - 60 - 25 = 15$ are missing. Ask what happens in them, such as a delayed decision or a request for more data, or whether one of the two numbers is mistaken. Do not quietly fold the 15 into "rejected". Knowing the size of the gap does not tell you what is in it.

### Retention Anchors

**Primitives**

- **Long-run proportion:** the share a repeatable setup settles toward over many runs.
- **Degree of belief:** how strongly current evidence supports an event, pictured as a share of imagined futures.
- **Complement rule:** $P(\text{not } A) = 1 - P(A)$.

**Causal edges**

- Sharp event → every future is clearly yes or no → you can count.
- Every future is in exactly one group → one count fixes the other.
- Vague or narrowed complement → missing branches.
- Weak evidence → shaky number, however tidy the grid.

**Refuted**

- "70% and it didn't happen, so it was wrong." The other 30 futures were part of the claim.
- "70% means it will happen." Plan for the rest.
- "Any 70% is a chance." Ask: 70 out of 100 *what*?

**One-line habit:** When you hear "70%", say "70 futures where it does, 30 where it doesn't," then ask what is in the 30.

## Multiplying Along Paths, Adding Across Them

## Multiplying Along Paths, Adding Across Them

### Advance Organizer

**Where you are:** Chapter 2, *Counting Futures*. You can already draw a decision tree. This unit teaches you to put counts on its paths.

**Refreshers:**

- *Probability as a Share of Futures:* a 20% chance means that in 200 of 1,000 imagined cases, the thing happens.
- *Making Chance Happen in Code:* a random draw plus an if/else makes an event happen with a chosen chance.

**Problem solved:** high-stakes memos often say things like "both safeguards would have to fail, so the risk is tiny." You will learn to check that claim, which can be wrong by a large factor.

**Link back to decision trees:** a **chance node** is a point where something we do not control splits the future. A **leaf** is the end of one path. The branches at each node cover every case exactly once.

> [!question] Entry Prediction  
> A city water pumping station faces severe storms. The numbers are invented for teaching.
>
> - The station floods in 20% of storms.
> - Across all storms, its grid power fails 24% of the time.
> - When it floods, power fails 60% of the time. When it stays dry, power fails 15% of the time.
>
> Out of 1,000 storms, how many bring **both** a flood and a power failure? Is it $1{,}000 \times 0.20 \times 0.24$? Commit to a number and a reason.

> [!check]- Answer & Why  
> **120 storms**, not 48.
>
> Start with the 200 flooded storms. Power fails in 60% of *those*, which is 120. The 24% figure describes all storms mixed together, wet and dry. It is the wrong share to apply to flooded storms alone.

### Concrete-to-Abstract Model

#### Push 1,000 storms through the tree

First split the storms by flooding. Then split **each group separately** by power failure.

```mermaid
flowchart LR
    S["1,000 storms"] -->|"flood 20%"| F["200 flooded"]
    S -->|"dry 80%"| D["800 dry"]
    F -->|"fails 60%"| L1["120: flood, power fails"]
    F -->|"holds 40%"| L2["80: flood, power holds"]
    D -->|"fails 15%"| L3["120: dry, power fails"]
    D -->|"holds 85%"| L4["680: dry, power holds"]
```

#### Rule 1: multiply along a path

To reach the top leaf, a storm must pass two filters. The first keeps 20% of all storms. The second keeps 60% **of what survived the first**.

$$
1{,}000 \times 0.20 \times 0.60 = 120
$$

A share of a share is a multiplication. So the chance of that path is $0.20 \times 0.60 = 0.12$.

#### Rule 2: add across paths

"Power fails" happens on two leaves: the flooded one and the dry one. No storm can be on both, so you can add them without counting any storm twice.

$$
120 + 120 = 240 \text{ storms, or } 24\%
$$

#### The invariant

An **invariant** is something that must stay true every time. Here, every case lands on exactly one leaf:

$$
120 + 80 + 120 + 680 = 1{,}000
$$

If your leaves do not total your starting count (or their chances do not total 1), the tree has an error. A correct total does not prove the branch chances are right.

#### Independence versus dependence

Two events are **independent** if learning whether one happened leaves the chance of the other unchanged. They are **dependent** if it changes that chance.

The test is to compare the matching branches of the second split:

| Station | Chance power fails | Verdict |
| --- | --- | --- |
| Real station: flooded vs. dry | 60% vs. 15% | Dependent |
| Imagined station: flooded vs. dry | 24% vs. 24% | Independent |

In the picture below, width is the share of storms that flood or stay dry. Height is the share **within that column** that loses power. Each filled area is therefore width times height, which is Rule 1 drawn as a rectangle.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 310" role="img" font-family="sans-serif" font-size="13">  
 <title>Dependent and independent events as areas (svg_diagram)</title>  
 <rect x="0" y="0" width="640" height="310" fill="`#ffffff`" />  
 <text x="160" y="28" text-anchor="middle" fill="`#111111`" font-weight="bold">Dependent (svg_diagram)</text>  
 <text x="480" y="28" text-anchor="middle" fill="`#111111`" font-weight="bold">Independent (svg_diagram)</text>  
 <rect x="30" y="50" width="52" height="120" fill="`#f2a65a`" />  
 <rect x="82" y="50" width="208" height="30" fill="`#f2a65a`" />  
 <rect x="30" y="50" width="260" height="200" fill="none" stroke="`#111111`" />  
 <line x1="82" y1="50" x2="82" y2="250" stroke="`#111111`" />  
 <line x1="30" y1="170" x2="82" y2="170" stroke="`#111111`" />  
 <line x1="82" y1="80" x2="290" y2="80" stroke="`#111111`" />  
 <text x="56" y="115" text-anchor="middle" fill="`#111111`">120</text>  
 <text x="56" y="215" text-anchor="middle" fill="`#111111`">80</text>  
 <text x="186" y="70" text-anchor="middle" fill="`#111111`">120</text>  
 <text x="186" y="170" text-anchor="middle" fill="`#111111`">680</text>  
 <rect x="350" y="50" width="260" height="48" fill="`#f2a65a`" />  
 <rect x="350" y="50" width="260" height="200" fill="none" stroke="`#111111`" />  
 <line x1="402" y1="50" x2="402" y2="250" stroke="`#111111`" />  
 <line x1="350" y1="98" x2="610" y2="98" stroke="`#111111`" />  
 <text x="376" y="79" text-anchor="middle" fill="`#111111`">48</text>  
 <text x="376" y="180" text-anchor="middle" fill="`#111111`">152</text>  
 <text x="506" y="79" text-anchor="middle" fill="`#111111`">192</text>  
 <text x="506" y="180" text-anchor="middle" fill="`#111111`">608</text>  
 <text x="56" y="268" text-anchor="middle" fill="`#111111`">flood 200</text>  
 <text x="186" y="268" text-anchor="middle" fill="`#111111`">dry 800</text>  
 <text x="376" y="268" text-anchor="middle" fill="`#111111`">flood 200</text>  
 <text x="506" y="268" text-anchor="middle" fill="`#111111`">dry 800</text>  
 <rect x="250" y="286" width="14" height="14" fill="`#f2a65a`" stroke="`#111111`" />  
 <text x="272" y="298" fill="`#111111`">power fails</text>  
</svg>

Both pictures have 200 floods and 240 power failures. Only the **overlap** differs: 120 versus 48. Knowing the two overall figures is not enough to know how often they happen together.

#### The same tree in code

```python
import random

both = 0
failures = 0

for i in range(1000):
    flood = random.random() < 0.20
    if flood:
        fails = random.random() < 0.60
    else:
        fails = random.random() < 0.15

    if fails:
        failures = failures + 1
        if flood:
            both = both + 1

print(both, failures)
```

The dependence lives in the if/else: the second draw uses a different chance on each side. Expect results near 120 and 240, though rarely exactly those. The long-run proportions settle toward 12% and 24%.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: a software release

A team's releases include a database change 30% of the time. Releases with a change fail 20% of the time. Releases without one fail 5% of the time. How often does a release both include a change and fail?

| Step | Work | Why this step |
| --- | --- | --- |
| 1. Start with cases | 1,000 releases | Counts keep each share attached to its group |
| 2. First split | 300 change, 700 no change | The failure chance depends on this, so split on it first |
| 3. Multiply along | $300 \times 0.20 = 60$ and $700 \times 0.05 = 35$ | 20% applies only to the 300, and 5% only to the 700 |
| 4. Add across | $60 + 35 = 95$ fail, or 9.5% | A release is in only one of the two groups |
| 5. Test dependence | 20% vs. 5% | The chances differ, so the events are dependent |
| 6. Read off "both" | 60 of 1,000, or 6% | This is one path, already computed |

Multiplying the two overall chances gives $0.30 \times 0.095 = 2.85\%$. The real figure is 6%, more than twice as large.

#### Your turn

> [!question] Faded step: a late shipment  
> A typhoon disrupts 15% of delivery weeks. A shipment is late 40% of the time in typhoon weeks and 8% of the time otherwise.
>
> Out of 1,000 weeks:
>
> 1. Typhoon weeks = 150. Other weeks = 850.
> 2. Late in typhoon weeks = $150 \times 0.40 = 60$.
> 3. Late in other weeks = ____
> 4. Late overall = ____
> 5. Independent or dependent, and why?

> [!check]- Answer & Why  
> 3. $850 \times 0.08 = 68$. The 8% applies only to weeks without a typhoon.  
> 4. $60 + 68 = 128$, or 12.8%. These are two separate leaves, so they add.  
> 5. **Dependent**, because the chance of lateness is 40% with a typhoon and 8% without.
>
> Check the leaves: $60 + 90 + 68 + 782 = 1{,}000$.

#### Misconception repair

> **Tempting belief:** "The chance of two events both happening is always the product of their separate chances."

This holds **only when the events are independent**. The rule that works in both situations is:

$$
\text{chance of A and B} = \text{chance of A} \times \text{chance of B after A has happened}
$$

"After" here means "among the cases where A happened." It does not require A to come first in time.

Consider two pumps that each fail in 5% of storms. A memo multiplies $0.05 \times 0.05$ and reports 2.5 double failures per 1,000 storms. But the pumps share one room. When the first has failed, the second fails 80% of the time, perhaps because the room is underwater. The real figure is $0.05 \times 0.80 = 0.04$, or **40 per 1,000**. That is 16 times the memo's number.

A similar trap applies to adding. "Flood **or** power failure" is not $200 + 240 = 440$ storms, because the 120 storms with both would be counted twice. Add the separate leaves instead: $120 + 80 + 120 = 320$.

Dependence also does not prove that one event causes the other. A shared cause, such as one storm hitting two things, can link them.

### Exit Check (Production & Transfer)

> [!question] 1. Explain it  
> Without quoting the rules, explain to a colleague why we multiply along a path but add across leaves.

> [!check]- Answer & Why  
> Moving along a path **narrows** the group. Each branch keeps a share of the cases that reached it, and a share of a share is a product.
>
> Combining leaves **gathers** separate groups. No case sits on two leaves, so their counts can be added safely.

> [!question] 2. Audit a memo  
> A memo says: "Each of two levees fails in 10% of severe floods, so both fail in only 1%."
>
> An engineer adds these assumptions:
>
> - The river reaches an extreme level in 20% of severe floods.
> - At an extreme level, each levee fails 40% of the time.
> - Otherwise, each fails 2.5% of the time.
> - At any given river level, one levee failing does not change the other's chance.
>
> Use 10,000 floods. How often do both fail? Are the two failures independent across all severe floods?

> [!check]- Answer & Why
>
| River level | Floods | Levee A fails | Both fail |
| --- | --- | --- | --- |
| Extreme | 2,000 | 800 | $800 \times 0.40 = 320$ |
| Not extreme | 8,000 | 200 | $200 \times 0.025 = 5$ |
| **Total** | **10,000** | **1,000** | **325** |
>
> Both fail in **3.25%** of severe floods, over three times the memo's 1%. Each levee still fails 10% overall, so the memo's individual figures were correct.
>
> The failures are **dependent overall**. Among the 1,000 floods where A fails, B fails in 325, or 32.5%. Among the 9,000 where A holds, B fails in 675, or 7.5%.
>
> Why: A's failure is a clue that the river is probably extreme, which makes B's failure more likely. Two things can be independent at each river level and still be dependent when the levels are mixed.

### Retention Anchors

**Core primitives**

- **Along a path:** multiply, using each branch's chance *given how you got there*.
- **Across paths:** add the leaves that count as your event.
- **Independent:** the chance of B is the same whether or not A happened.

**Causal edges**

- Each split takes a share of a group, so chances multiply.
- Each case lands on one leaf, so separate leaf counts add.
- A shared cause can make two failures arrive together far more often than a simple product suggests.

**Boundary conditions**

- Multiply the two overall chances only when you have a reason to believe the events are independent.
- In recorded data, two shares rarely match exactly, so a tiny gap alone does not establish dependence.
- The tree's arithmetic cannot repair bad branch chances. Under deep uncertainty, treat them as stated degrees of belief and consider model error.

**Question to ask any risk memo:** "What could make both of these happen at once?"

## Expected Value from Repeated Plays

## Expected Value from Repeated Plays

### Advance Organizer

**Where you are.** Chapter 2, Unit 13 of 47. You can already draw a chance event as branches with a probability on each. This unit turns those branches into **one number per play**. The next unit, Rolling Back the Tree, puts that number to work inside larger trees.

**Refreshers**

- **Weighted mean:** an average in which each value counts in proportion to its weight.
- **Probability as a share of futures:** a probability of 0.10 means the event happens in 100 of every 1,000 imagined futures.
- **Rearranging an equation:** do the same operation to both sides until the unknown stands alone.

**Problem solved.** A bet can end in very different ways. You need a fair summary of what it pays per play, and a way to find how likely winning must be before that summary stops being negative.

> [!question] Entry Prediction  
> A ticket costs $20. With probability 0.10 it pays you $250. Otherwise it pays nothing.
>
> 1. You play **once**. What is the most likely change in your money?
> 2. You play **1,000 times**. What is the average change per play?
>
> Write down both numbers before opening the answer.

> [!check]- Answer & Why
>
> 1. **−$20.** Losing happens in 90% of futures.
> 2. **+$5.** The wins are rare, but each is large enough to outweigh all the small losses together.
>
> The two answers differ because they answer different questions. The first asks what happens on one path. The second spreads the total of many paths evenly across the plays.

### Concrete-to-Abstract Model

#### Step 1: Net payoff

The **net payoff** of a path is the change in your money from start to finish on that path: everything received minus everything paid, with its sign.

- Win: $250 - 20 = +230$
- Lose: $0 - 20 = -20$

The $250 is *not* the net payoff of winning, because you paid $20 to get there.

#### Step 2: Play it 1,000 times

Assume the wins and losses arrive in exactly their probability shares. Real runs wobble around these counts.

| Branch | Plays out of 1,000 | Net payoff each | Branch total |
| --- | --- | --- | --- |
| Win | 100 | +$230 | +$23,000 |
| Lose | 900 | −$20 | −$18,000 |
| **All** | **1,000** |  | **+$5,000** |

Divide the total by the number of plays: $5000 / 1000 = +5$.

#### Step 3: See it as a tree

```mermaid
flowchart LR
    C(("Play one ticket")) -->|"win 0.10 (100 of 1,000)"| W["Net payoff +230"]
    C -->|"lose 0.90 (900 of 1,000)"| L["Net payoff -20"]
```

The two branches cover every case exactly once, so their probabilities add to 1.

#### Step 4: Remove the 1,000

$$
\frac{100 \times 230 + 900 \times (-20)}{1000} = 0.10 \times 230 + 0.90 \times (-20) = 23 - 18 = 5
$$

The 1,000 cancels. You would get the same answer with 10 plays or a million, as long as the shares stay the same.

This number is the **expected value (EV)**: each net payoff multiplied by its probability, then added.

$$
EV = p_1 x_1 + p_2 x_2 + \dots + p_n x_n
$$

Here each $x$ is a net payoff and each $p$ is its probability. This is the **weighted mean** you already know, with probabilities as the weights.

#### Step 5: The balance picture

Put the 1,000 results on a number line. The expected value is the point where the line would balance.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 185" width="100%" role="img" aria-label="A beam balanced at plus 5, with 900 plays at minus 20 and 100 plays at plus 230">  
 <title>Balance view of the ticket bet (svg_diagram)</title>  
 <text x="320" y="18" text-anchor="middle" font-size="14" fill="currentColor">Balance view of the ticket bet (svg_diagram)</text>  
 <line x1="60" y1="121" x2="600" y2="121" stroke="currentColor" stroke-width="3" />  
 <rect x="38" y="48" width="44" height="72" fill="`#4a90d9`" />  
 <rect x="578" y="112" width="44" height="8" fill="`#e08a2e`" />  
 <polygon points="114,124 100,154 128,154" fill="`#888888`" />  
 <text x="60" y="40" text-anchor="middle" font-size="13" fill="currentColor">900 plays</text>  
 <text x="600" y="102" text-anchor="middle" font-size="13" fill="currentColor">100 plays</text>  
 <text x="60" y="141" text-anchor="middle" font-size="13" fill="currentColor">−20</text>  
 <text x="600" y="141" text-anchor="middle" font-size="13" fill="currentColor">+230</text>  
 <text x="98" y="112" text-anchor="middle" font-size="12" fill="currentColor">25</text>  
 <text x="357" y="112" text-anchor="middle" font-size="12" fill="currentColor">225</text>  
 <text x="114" y="172" text-anchor="middle" font-size="13" fill="currentColor">+5</text>  
 <text x="140" y="172" font-size="13" fill="currentColor">balance point: no play lands here</text>  
</svg>

The heavy pile sits 25 dollars from the balance point. The light pile sits 225 dollars away. They balance because $900 \times 25 = 100 \times 225 = 22{,}500$.

#### Step 6: Where does the average hit zero?

Keep the payoffs and treat the winning probability $p$ as unknown. The **break-even probability**, written $p^*$, is the value of $p$ that makes EV exactly 0.

Call the net gain on a win $G$, and the *size* of the net loss $L$ (a positive number).

$$
pG - (1-p)L = 0 \quad \text{(set EV to zero)}
$$

$$
pG - L + pL = 0 \quad \text{(multiply out the bracket)}
$$

$$
p(G + L) = L \quad \text{(move } L \text{ across and collect } p\text{)}
$$

$$
p^* = \frac{L}{G + L}
$$

For the ticket, $p^* = 20 / (230 + 20) = 0.08$. Check with 1,000 plays: $80 \times 230 = 18{,}400$ won and $920 \times 20 = 18{,}400$ lost.

**Invariant:** with these payoffs, a winning probability above 0.08 gives a positive average, and one below 0.08 gives a negative average.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: a proposal bid

A studio spends $2,000 writing a proposal. With probability 0.40 it wins, is paid $12,000, and spends a further $4,000 doing the work.

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Net payoff, win | $12000 - 4000 - 2000 = 6000$ | Subtract every cost paid on this path |
| 2. Net payoff, loss | $-2000$ | The proposal cost is paid even when the bid fails |
| 3. Total of 1,000 bids | $400 \times 6000 + 600 \times (-2000) = 1{,}200{,}000$ | Probabilities become counts you can picture |
| 4. Expected value | $1{,}200{,}000 / 1000 = 1200$ | Share the total equally across the bids |
| 5. Break-even | $2000 / (6000 + 2000) = 0.25$ | Find the winning chance at which the total is zero |
| 6. Consistency check | $0.40 > 0.25$ | A positive EV must go with a probability above break-even |

No single bid earns $1,200. Each one earns $6,000 or loses $2,000.

#### Faded step: a late crop

> [!question] Complete steps 2 to 5  
> A farmer spends $900 on a late crop. With probability 0.70 the weather holds and the harvest sells for $1,500. Otherwise nothing sells.
>
> 1. Net payoffs: good weather +$600, bad weather −$900.
> 2. Total over 1,000 seasons: ______
> 3. Expected value per season: ______
> 4. Break-even probability: ______
> 5. What does one bad season look like compared with the EV? ______

> [!check]- Answer & Why  
> 2. $700 \times 600 + 300 \times (-900) = 420{,}000 - 270{,}000 = 150{,}000$.  
> 3. $150{,}000 / 1000 = +150$.  
> 4. $900 / (600 + 900) = 0.60$. The possible loss is larger than the possible gain, so good weather must happen more than half the time for the average to reach zero.  
> 5. A bad season loses $900, while the EV is +$150. The EV already counts bad seasons at their share, but it does not shrink the loss in any season where one occurs.

#### Now produce it in code

> [!question] Write the simulation  
> Fill in the body so the function plays the bet `n` times and returns the average net payoff. Type it and run it yourself.
>
> 
>
```python
import random

def average_of_plays(p, win_net, lose_net, n):
    total = 0
    # your loop here: draw, branch, add to total
    # your return here

print(average_of_plays(0.70, 600, -900, 100000))
```

> [!check]- Answer & Why
>
> 
>
```python
import random

def average_of_plays(p, win_net, lose_net, n):
    total = 0
    for i in range(n):
        if random.random() < p:
            total = total + win_net
        else:
            total = total + lose_net
    return total / n

print(average_of_plays(0.70, 600, -900, 100000))
```
>
> `random.random()` gives a number from 0 up to, but not including, 1, so it falls below 0.70 in about 70% of draws. The division happens **after** the loop, because the average is the whole total shared across all plays.
>
> The printed value changes from run to run. Most runs should land within about $5 of 150.

#### Misconception repair: "Expected value is what I should expect to get"

**The claim:** "The ticket has an EV of +$5, so when I play I should expect to make about $5."

**Why it fails:**

- No play can produce +$5. The only results are +$230 and −$20.
- Sort the 1,000 results from lowest to highest. The two middle results are both −$20, so the **median** is −$20 while the **mean** is +$5.
- Nine players in ten who play once walk away poorer.

The reverse also happens. Suppose you collect $10 to cover someone's phone, and with probability 0.01 you must pay out $2,000.

| What you see | Value |
| --- | --- |
| Most likely single result (99%) | +$10 |
| Rare result (1%), after keeping the $10 | −$1,990 |
| Expected value: $0.99 \times 10 + 0.01 \times (-1990)$ | **−$10** |

Here a single play usually looks like a win, while the average is a loss.

**Replacement idea:** "expected value" is the name of a **probability-weighted average**. Over many independent plays with the same chances and payoffs, the average per play tends to get close to it. It does not forecast any one play.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In your own words, why can the expected value be a number that no single play ever produces? Use a count of 1,000 plays in your explanation.

> [!check]- Answer & Why  
> A good answer contains this chain: each play ends on **one** path and receives that path's net payoff. Across 1,000 plays, the paths occur in their probability shares. Adding all the payoffs and dividing by 1,000 spreads the total evenly. That even share is a calculated average, so it need not match any payoff on any path.
>
> If your answer says "it is the most likely result," look again at the ticket: the most likely result is −$20 and the EV is +$5.

> [!question] 2. Audit a memo  
> A memo says: *"Each extended warranty sells for $80. About 5\% of buyers claim, and a claim costs us $1,200. Since almost every warranty earns us $80, we should expect $80 each."*
>
> 1. Find the two net payoffs.
> 2. Compute the expected value per warranty.
> 3. Find the claim probability at which the company breaks even.
> 4. State what is wrong with the memo's reasoning.

> [!check]- Answer & Why
>
> 1. No claim: **+$80**. Claim: $80 - 1200 =$ **−$1,120**.
> 2. $0.95 \times 80 + 0.05 \times (-1120) = 76 - 56 =$ **+$20**. In 1,000 warranties: $76{,}000 - 56{,}000 = 20{,}000$.
> 3. Let $q$ be the claim probability: $(1-q) \times 80 - q \times 1120 = 0$, so $80 = 1200q$ and $q \approx$ **0.067**. Here the unknown sits on the *losing* branch, so the company needs $q$ to be **below** this value. Copying $L/(G+L)$ without checking which branch it describes gives 0.933, which is the required probability of *no claim*.
> 4. The memo reports the most common result as if it were the average. It leaves out the rare claim, which removes $60 of the $80 on average.
>
> The 5% is an input to the calculation. If it is a poor estimate, the $20 is wrong too, however careful the arithmetic.

### Retention Anchors

**Core primitives**

- **Net payoff:** everything received minus everything paid on one path, with its sign.
- **Expected value:** $EV = p_1x_1 + p_2x_2 + \dots + p_nx_n$.
- **Break-even probability:** the probability that makes EV zero. For a two-branch bet with winning probability $p$, it is $p^* = L/(G+L)$.

**Causal edges**

- Repeated plays → paths occur in roughly their probability shares → total divided by plays approaches EV.
- A rare but large payoff → it can pull the EV far from the most common result, even across zero.
- A larger loss relative to the gain → a higher winning probability is needed to break even.

**Boundary conditions**

- EV does not say what one play will do.
- The two-branch formula for $p^*$ does not apply directly to three or more branches.
- EV is only as trustworthy as the probabilities and payoffs put into it.
- A positive EV alone does not settle whether to play, because it does not show how bad a single result can be.

## Rolling Back the Tree

## Rolling Back the Tree

### Advance Organizer

**Goal.** By the end, you can take a decision tree with several stages, give every choice a value, strike out options that can be safely discarded, and state a complete plan.

**What you already have.**

- **Multiplying along paths, adding across them:** multiply the chances along one path to get that path's chance, then add the chances of separate paths that lead to the same result.
- **Expected value (EV):** multiply each net payoff by its chance and add the products, which gives the long-run average over many plays.

**Link back to Drawing a Decision Tree.** A **decision node** (drawn as a box) is a point where *you choose*. A **chance node** (drawn as a circle) is a point where *something you do not control happens*. A **leaf** is the end of a path and holds its net payoff.

**When this procedure applies.** Use it when you can list the choices, list the outcomes of each chance event, attach chances to those outcomes, and put a number on each leaf.

> [!question] Entry Prediction  
> Ana has a new drink. All amounts are in thousands of pesos.
>
> - **Open a stall now:** success (chance 0.4) earns +100, and failure loses 60.
> - **Run a weekend pop-up (temporary stall) first:** it costs 5. The result is good (chance 0.5) or bad (chance 0.5). She then chooses to open the stall or stop.
> - After a good pop-up, the stall succeeds with chance 0.7. After a bad one, the chance is 0.1.
>
> Opening now offers the biggest prize, +100. Does that make it the best first move? Commit to an answer and a reason.

> [!check]- Answer & Why  
> No. Opening now has an EV of +4. Running the pop-up first has an EV of +21, even though its biggest prize is only +95.
>
> The largest possible payoff is just one leaf. EV also counts how likely that leaf is, and what happens on all the other paths. The pop-up lets Ana stop after bad news and lose 5 instead of risking a loss of 65.

### Conceptual Why + Worked Example

#### Why work backwards?

The value of an early choice depends on what you will do later. You cannot value "run the pop-up" until you know whether you would open after a good result or a bad one.

So you start at the leaves and move toward the first choice (the **root**). This is the **fold-back procedure**, also called rolling back the tree:

1. **At a chance node,** take the probability-weighted average of its branches. You cannot pick the outcome, so every outcome counts according to its chance.
2. **At a decision node,** keep the branch with the highest value and strike out the rest. You *can* pick, so you never average your own choices.
3. **Carry the value back** one level and repeat until you reach the root.

This gives you the **expected value of each choice**: the value of everything that follows that choice, assuming you choose best at every later decision node.

#### The tree

A franchise company also offers Ana a kiosk deal. It sells the same drink, so it succeeds or fails on exactly the same event as her own stall. It pays +90 on success and loses 60 on failure.

```mermaid
flowchart LR
    R["DECISION 1: first move"]
    R -->|"Open stall now"| S(("Result"))
    R -->|"Kiosk deal"| K(("Result"))
    R -->|"Pop-up first"| P(("Pop-up"))
    R -->|"Do nothing"| N(["0"])
    S -->|"success 0.4"| S1(["+100"])
    S -->|"failure 0.6"| S2(["-60"])
    K -->|"success 0.4"| K1(["+90"])
    K -->|"failure 0.6"| K2(["-60"])
    P -->|"good 0.5"| G["DECISION 2a"]
    P -->|"bad 0.5"| B["DECISION 2b"]
    G -->|"Open"| GO(("Result"))
    G -->|"Stop"| GS(["-5"])
    GO -->|"success 0.7"| GO1(["+95"])
    GO -->|"failure 0.3"| GO2(["-65"])
    B -->|"Open"| BO(("Result"))
    B -->|"Stop"| BS(["-5"])
    BO -->|"success 0.1"| BO1(["+95"])
    BO -->|"failure 0.9"| BO2(["-65"])
```

#### Step 0: Check that every leaf is net

On the pop-up paths, the 5 is already subtracted: +100 becomes +95, −60 becomes −65, and stopping is −5.

*Why:* each leaf must hold the whole result of its path. Once the cost is in the leaves, **never subtract it again**.

#### Step 1: Strike dominated options

An option is **dominated** when another option does at least as well in every case and better in at least one.

| Case (same event for both) | Own stall | Kiosk |
| --- | --- | --- |
| Success | **+100** | +90 |
| Failure | −60 | −60 |

The own stall beats the kiosk on success and matches it on failure, so strike the kiosk.

*Why this is safe:* both options face the same cases with the same chances. No set of chances can give the kiosk a higher average. You did not even need to know that success has chance 0.4.

If two options match in *every* case, they are tied, and you can keep either one.

#### Step 2: Value the deepest chance nodes

Open after a **good** pop-up:

$$
0.7(95) + 0.3(-65) = 66.5 - 19.5 = 47
$$

Open after a **bad** pop-up:

$$
0.1(95) + 0.9(-65) = 9.5 - 58.5 = -49
$$

*Why these come first:* nothing further to the right of them needs deciding.

#### Step 3: Choose at the later decision nodes

| Situation | Open | Stop | Keep |
| --- | --- | --- | --- |
| Good pop-up | **+47** | −5 | Open, value +47 |
| Bad pop-up | −49 | **−5** | Stop, value −5 |

*Why no averaging:* Ana will see the pop-up result before she chooses, and she controls the choice.

#### Step 4: Fold back to the root

The pop-up result is a chance event, so average the two **kept** values:

$$
0.5(47) + 0.5(-5) = 23.5 - 2.5 = 21
$$

Opening now:

$$
0.4(100) + 0.6(-60) = 40 - 36 = 4
$$

| First move | Expected value | Largest possible payoff |
| --- | --- | --- |
| Open stall now | +4 | **+100** |
| Kiosk deal | struck (dominated) | +90 |
| **Pop-up first** | **+21** | +95 |
| Do nothing | 0 | 0 |

**The full plan:** run the pop-up, open if it goes well, and stop if it goes badly. A fold-back gives an instruction for every later situation, not only a first move.

#### Step 5: Check by following the paths

| Result under the plan | Path chance | Payoff | Chance × payoff |
| --- | --- | --- | --- |
| Good pop-up, success | 0.5 × 0.7 = 0.35 | +95 | +33.25 |
| Good pop-up, failure | 0.5 × 0.3 = 0.15 | −65 | −9.75 |
| Bad pop-up, stop | 0.50 | −5 | −2.50 |
| **Total** | 1.00 |  | **+21.00** |

**Link back to Good Decision, Bad Outcome.** The best plan still loses money with chance $0.15 + 0.50 = 0.65$. A loss would not show that the choice was poor. Also, Ana can never receive +21 in one try: she gets +95, −65, or −5. The EV is an average over many plays, not a forecast of her one result.

### Faded Example

A software team measures net payoff in engineer-days (days saved minus days spent).

- **Patch the old system:** a sure +20.
- **Rebuild now, in-house:** +90 if it succeeds, −30 if it fails. The success chance is 0.58.
- **Rebuild now, by contractor:** the same design and the same success or failure event, paying +80 or −30.
- **Test first,** at a cost of 4 days. The test passes (chance 0.6) or fails (chance 0.4). Then the team rebuilds in-house or patches. Rebuilding succeeds with chance 0.8 after a pass and 0.25 after a fail.

**Step A (done).** Net the leaves after testing: success $90 - 4 = 86$, failure $-30 - 4 = -34$, patch $20 - 4 = 16$.

**Step B (done).** Rebuild after a pass: $0.8(86) + 0.2(-34) = 62$. This beats patching (16), so rebuild.

> [!question] Fill the missing steps
>
> - **C.** Which option is dominated, and by what?
> - **D.** After a failed test, what is rebuilding worth, and what do you keep?
> - **E.** What is "test first" worth?
> - **F.** What is "rebuild now, in-house" worth?
> - **G.** State the full plan.

> [!check]- Answer & Why  
> **C.** The contractor rebuild is dominated by the in-house rebuild: 80 is worse than 90 on success, and −30 matches on failure.
>
> **D.** $0.25(86) + 0.75(-34) = 21.5 - 25.5 = -4$. Keep **patch** (+16), because at a decision node you take the higher value.
>
> **E.** $0.6(62) + 0.4(16) = 37.2 + 6.4 = 43.6$. The test result is chance, so you average the values you kept.
>
> **F.** $0.58(90) + 0.42(-30) = 52.2 - 12.6 = 39.6$.
>
> **G.** Test first (43.6 beats 39.6 and 20). Rebuild if it passes, and patch if it fails. The biggest leaf, +90, belongs to a choice that did not win.

### Boundary Conditions & Failure Modes

#### 1. Your choice changes the chances

Comparing case by case only works when the chances of the cases do not depend on which option you pick. Consider this table of how much you value each result:

| Option | Pass | Fail | Chance of passing |
| --- | --- | --- | --- |
| Study | 100 | 0 | 0.9 |
| Go out | 110 | 10 | 0.4 |

"Go out" looks better in both columns. But the values are $0.9(100) = 90$ for studying and $0.4(110) + 0.6(10) = 50$ for going out. Passing **depends** on the choice, so the dominance shortcut is invalid. Fold back using each option's own chances.

#### 2. A case is missing

"Beats it in every case" means every case *you listed*. Suppose a supplier collapse is possible, and the franchise company would cover the kiosk's losses. The kiosk would then do better in one case and would no longer be dominated. A rare, severe case left off the tree can change both dominance and EV.

#### 3. The later choice needs information you will not have

A decision node may use only what is known at that point. "Open the stall if it is going to succeed" is not a choice Ana can make. She can respond to the pop-up result, not to the future.

#### 4. One bad leaf may matter more than the average

EV does not show whether you could cope with the worst result. If losing 65 would leave Ana unable to pay rent, report that alongside the EV.

#### 5. The inputs are doubtful

Fold-back is exact arithmetic on your inputs. A chance of 0.7 may be only a degree of belief, and feeling sure about it does not make it accurate. Under deep uncertainty, where chances have no good basis, a value such as +21 can look far more precise than it is.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A game studio measures net payoff in millions of pesos.
>
> - **Launch now:** a hit (chance 0.3) earns +200, and a flop loses 50.
> - **Co-publishing deal:** the same hit or flop event, paying +150 or −50.
> - **Sell the idea:** a sure +28.
> - **Release a demo first,** at a cost of 10. It is popular (chance 0.4) or unpopular (chance 0.6). The studio then launches or cancels. A launch is a hit with chance 0.6 after a popular demo and 0.1 after an unpopular one. Cancelling earns nothing and loses nothing beyond the demo cost.
>
> Strike any dominated option, value every remaining choice, and state the full plan.

> [!check]- Answer & Why  
> **Dominance:** strike the co-publishing deal. Launching now does better on a hit and the same on a flop.
>
> **Net leaves after the demo:** hit +190, flop −60, cancel −10.
>
> **Popular demo:** launching is $0.6(190) + 0.4(-60) = 90$, which beats −10. Launch.
>
> **Unpopular demo:** launching is $0.1(190) + 0.9(-60) = -35$, which is worse than −10. Cancel.
>
> **Demo first:** $0.4(90) + 0.6(-10) = 30$.
>
> **Launch now:** $0.3(200) + 0.7(-50) = 25$.
>
> **Sell:** 28.
>
> **Plan:** release the demo, launch if it is popular, and cancel if it is not. Its EV of 30 beats 28 and 25. "Launch now" has the largest prize but ranks last of the three. The winning plan still ends in a loss with chance $0.4(0.4) + 0.6 = 0.76$, so that risk belongs in the recommendation.

> [!question] Transfer: audit a policy memo  
> A city office is protecting a market for one wet season. Net payoffs are in millions of pesos.
>
| Option | Dry (0.7) | Moderate flood (0.2) | Severe flood (0.1) |
| --- | --- | --- | --- |
| Do nothing | 0 | −20 | −100 |
| Sandbags | −2 | −14 | −92 |
| Pumps | −8 | −10 | −50 |
| Rented barriers | −9 | −14 | −60 |
| Flood wall | −25 | −25 | −30 |
>
> 1. The memo says: "Do nothing, since it has the best possible result." Evaluate this and find the best option in the table.
> 2. A new option, **clearing the drains,** pays −6, −26, and −106 in the three cases. It changes the chances to 0.85 dry, 0.12 moderate, and 0.03 severe. An analyst says, "Strike it, because doing nothing is better in every column." Is the analyst right?

> [!check]- Answer & Why  
> **1.** First, rented barriers are dominated by pumps, which do better in all three cases.
>
| Option | Expected value |
| --- | --- |
| Do nothing | −14.0 |
| Sandbags | −13.4 |
| **Pumps** | **−12.6** |
| Flood wall | −25.5 |
>
> The memo is wrong. Doing nothing has the best single result (0), but pumps have the higher EV. The memo looked at one column and ignored the losses and their chances. All values are negative, so "best" means the smallest expected loss.
>
> **2.** The analyst is wrong. Clearing the drains changes the flood chances, so comparing column by column is invalid. Using its own chances:
>
> $$
> 0.85(-6) + 0.12(-26) + 0.03(-106) = -5.10 - 3.12 - 3.18 = -11.4
> $$
>
> This beats pumps (−12.6), so it is now the best option by EV. The office should also check how well the new chances are supported, and report that a severe flood would still cost 106.

### Retention Anchors

**Decision triggers**

- A choice comes after a chance event: fold back from the leaves.
- Two options face the same cases: check for dominance first.
- An option changes the chances: skip the column comparison and calculate its EV with its own chances.

**Invariants (always true)**

- **Circles average, boxes choose.**
- Every leaf is a net payoff, so each cost is counted exactly once.
- Chances leaving one circle add to 1.
- A dominated option never has a higher EV than the option that dominates it, provided the choice does not change the chances.

**Common error traps**

| Trap | Correction |
| --- | --- |
| "Biggest prize means best option" | Weigh every leaf by its chance. |
| Averaging the branches of a box | Keep the best one. |
| Averaging options you would reject later | Carry back only the kept value. |
| Subtracting a cost twice | Put it in the leaves once. |
| "EV is what I will get" | It is a long-run average. One play gives one leaf. |
| "The calculation is exact, so the answer is reliable" | It is only as good as the cases, chances, and payoffs. |

## Flip Points: How Wrong Can a Number Be?

## Flip Points: How Wrong Can a Number Be?

### Advance Organizer

**Goal.** By the end, you can take a recommendation based on expected value and say how wrong each number would have to be before the recommendation changes.

**What you already have.** To fold back a tree, you work from the outcomes toward the first choice, taking the expected value at each chance node and the best option at each decision node. To rearrange an equation, you do the same thing to both sides until the unknown stands alone.

**When to use this.** Use it whenever a memo says "choose A, because its expected value is higher" and at least one number in the calculation is an estimate.

An **input** is any number you put into the tree: a chance, a payoff or a cost.

> [!question] Entry Prediction  
> A memo compares two options for a new food product.
>
> - **Launch it:** a 60% chance of strong sales (net +$10M) and a 40\% chance of weak sales (net −$8M). Expected value: **$2,800,000**.
> - **License the recipe** to another firm: **$2,000,000** for certain.
>
> Launching looks 40% better. About how far would the 60% have to fall before licensing wins: 30 percentage points, 15, or less than 5?

> [!check]- Answer & Why  
> **Less than 5.** The choice changes at about 55.6%, only 4.4 points below the estimate.
>
> The tempting reasoning is "the gap is large and the figure is exact, so the advice is solid." But the exactness of $2,800,000 comes from the arithmetic. It says nothing about how well anyone knows the 60%.

### Conceptual Why + Worked Example

#### Why one expected value is not enough

Compare the launch above (Memo A) with a second, safer product (Memo B). Both are set against the same $2M license offer.

|  | Strong sales | Weak sales | EV at 60% | Licensing wins if the chance is below |
| --- | --- | --- | --- | --- |
| Memo A | +$10M | −$8M | $2.8M | 55.6% |
| Memo B | +$4M | +$1M | $2.8M | 33.3% |

The two expected values are identical. Yet Memo A's advice survives an error of only 4.4 points, while Memo B's survives an error of almost 27 points. **The expected value tells you which option is ahead at your estimates. It does not tell you how easily that lead disappears.**

A **flip point** is the value of one input at which two options have equal expected value. On one side you prefer the first option, and on the other side you prefer the second. The break-even probability you already know is one example. A flip point can also be found for a payoff or a cost.

**One-input-at-a-time sensitivity** means finding the flip point for each input in turn, while all the other inputs stay at their best estimates. ("Sensitivity" means how strongly the answer reacts when an input changes.)

#### The procedure

1. **Fold back** with best estimates. Note the winner and the runner-up.
2. **Write a plausible range** for each input: the lowest and highest values the current evidence does not let you rule out. Do this *before* solving, so the answer you want cannot shape the range.
3. **Solve** for one flip point: replace that input with a letter, set the two expected values equal, and rearrange.
4. **Judge:** does the range reach past the flip point?
5. **Repeat** for every other input.

#### Worked example: launch or license

```mermaid
flowchart LR
    D{"Which option?"} -->|Launch| C(("Sales?"))
    D -->|License| L["+2M for certain"]
    C -->|"Strong: p = 0.60"| S["+10M"]
    C -->|"Weak: 1 - p = 0.40"| W["-8M"]
```

**Step 1: fold back.** Launch is $0.60 \times 10 + 0.40 \times (-8) = 2.8$ million. License is 2.0 million. Launch leads.

**Step 2: ranges.** Suppose the evidence is this:

- A trial run and two forecasters put the chance of strong sales anywhere from 0.45 to 0.70. This is a contested chance, not a known one like a die roll.
- The strong-sales payoff could be 9 to 11 million.
- The weak-sales payoff could be −9 to −7 million.
- The license fee is a signed offer of 2 million.

**Step 3: solve for the chance, $p$.** The weak-sales chance must be $1-p$, because the two branches cover every case exactly once.

$$
10p + (-8)(1-p) = 2
$$

$$
10p - 8 + 8p = 2
$$

$$
18p = 10 \quad\Rightarrow\quad p = \tfrac{5}{9} \approx 0.556
$$

In natural frequencies: launching beats licensing only if **more than 5 in 9** launches like this one would sell strongly.

**Step 4: judge.** The range runs down to 0.45, which is past 0.556. The choice can flip.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 370" role="img" aria-label="Expected value of launching rises with p and crosses the license value at p equals 0.556, inside the plausible range 0.45 to 0.70" font-family="sans-serif" font-size="13">  
<title>Launch versus license across values of p (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="370" fill="`#ffffff`" />  
<rect x="145.7" y="30" width="378.6" height="270" fill="`#fff0c2`" />  
<text x="335" y="46" text-anchor="middle" fill="`#6b5200`">Plausible range: 0.45 to 0.70</text>  
<line x1="70" y1="30" x2="70" y2="300" stroke="`#333333`" />  
<line x1="70" y1="300" x2="600" y2="300" stroke="`#333333`" />  
<line x1="70" y1="261.4" x2="600" y2="261.4" stroke="`#cccccc`" />  
<text x="62" y="265" text-anchor="end" fill="`#333333`">0</text>  
<text x="62" y="188" text-anchor="end" fill="`#333333`">2M</text>  
<text x="62" y="111" text-anchor="end" fill="`#333333`">4M</text>  
<text x="62" y="34" text-anchor="end" fill="`#333333`">6M</text>  
<line x1="70" y1="184.3" x2="600" y2="184.3" stroke="`#c0504d`" stroke-width="3" />  
<text x="596" y="202" text-anchor="end" fill="`#a03330`">License: always 2M</text>  
<line x1="70" y1="292.3" x2="600" y2="49.3" stroke="`#1f5fa8`" stroke-width="3" />  
<text x="590" y="44" text-anchor="end" fill="`#1f5fa8`">Launch: 18p − 8</text>  
<line x1="305.6" y1="184.3" x2="305.6" y2="300" stroke="`#333333`" stroke-dasharray="4 4" />  
<circle cx="305.6" cy="184.3" r="6" fill="`#111111`" />  
<text x="296" y="170" text-anchor="end" fill="`#111111`">Flip point</text>  
<circle cx="372.9" cy="153.4" r="6" fill="`#1f5fa8`" />  
<text x="384" y="160" fill="`#1f5fa8`">Best estimate</text>  
<text x="145.7" y="318" text-anchor="middle" fill="`#333333`">0.45</text>  
<text x="305.6" y="318" text-anchor="middle" fill="`#111111`">0.556</text>  
<text x="372.9" y="318" text-anchor="middle" fill="`#333333`">0.60</text>  
<text x="524.3" y="318" text-anchor="middle" fill="`#333333`">0.70</text>  
<text x="335" y="350" text-anchor="middle" fill="`#333333`">p = chance of strong sales</text>  
</svg>

*Figure (svg_diagram): to the left of the black dot, licensing is higher. The shaded range extends to that side.*

**Step 5: repeat.** Each row solves for one input with the others held at best estimates. For example, for the weak-sales payoff $w$: $0.6(10) + 0.4w = 2$, so $w = -10$.

| Input | Best estimate | Flip point | Plausible range | Reaches past it? |
| --- | --- | --- | --- | --- |
| Chance of strong sales | 0.60 | 0.556 | 0.45 to 0.70 | **Yes** |
| Strong-sales payoff | +$10M | +$8.67M | $9M to $11M | No |
| Weak-sales payoff | −$8M | −$10M | −$9M to −$7M | No |
| License fee | $2M | $2.8M | signed at $2M | No |

**Verdict to write in the memo:** "Launch leads at our best estimates, but licensing is better if the chance of strong sales is below 5 in 9. Our evidence allows values as low as 0.45. Learn more about that chance before committing."

A choice is **robust** to an input if it stays the same across that input's whole plausible range, and **fragile** if it does not. Fragile does *not* mean "choose the other option." It means the recommendation depends on something you have not pinned down.

#### Optional machine check

```python
def launch_value(p):
    return p * 10 + (1 - p) * (-8)

for p in [0.45, 0.50, 0.55, 0.56, 0.60, 0.70]:
    value = launch_value(p)
    if value > 2:
        best = "launch"
    else:
        best = "license"
    print(p, round(value, 2), best)
```

The printed choice changes between 0.55 and 0.56, as the algebra says it should.

### Faded Example

A warehouse manager can rent flood barriers for the season for $30,000. Assume they prevent all flood damage. Without them, there is an estimated 0.10 chance of a flood costing $500,000.

**Step 1 (done).** Renting is worth −30,000. Not renting is worth $0.10 \times (-500{,}000) = -50{,}000$. Renting leads.

**Step 2 (done).** Ranges: flood chance 0.05 to 0.15; damage $400,000 to $700,000; the rental price is a fixed quote.

> [!question] Your turn: Steps 3 to 5
>
> 1. Flood chance $p$: complete $\;-500{,}000 \times \underline{\quad} = \underline{\quad}$, then solve.
> 2. Flood damage $D$: write your own equation and solve.
> 3. For each, is the flip point inside the range? State the verdict in one sentence.

> [!check]- Answer & Why
>
> 1. $-500{,}000p = -30{,}000$, so $p = 0.06$. Below a 6% flood chance, the expected loss without barriers is smaller than the rent.
> 2. $0.10 \times (-D) = -30{,}000$, so $D = 300{,}000$.
> 3. The chance flip point (0.06) **is inside** 0.05 to 0.15. The damage flip point ($300,000) **is outside** $400,000 to $700,000.
>
> **Verdict:** renting is robust to the damage estimate but fragile to the flood chance, although only near the bottom of its range.
>
> **Why report "near the bottom":** it tells the reader that the advice changes only if the chance is between 0.05 and 0.06. That share of the range is *not* the probability that the advice is wrong, because nothing says every value in the range is equally likely.

### Boundary Conditions & Failure Modes

**1. Two inputs can be wrong together.** In the launch example, take a chance of 0.57 and a weak-sales loss of $9M. Neither one alone flips the choice. Together they give $0.57(10) + 0.43(-9) = 1.83$, which is below the $2M license. Passing every one-at-a-time test is therefore not proof of robustness. If two inputs could plausibly go bad for the same reason, move them together and fold back again.

**2. A third option can take over first.** Add a partner deal worth +$4.5M if sales are strong and −$0.5M if weak. Its expected value is $5p - 0.5$.

| Chance of strong sales | Best option |
| --- | --- |
| Above about 0.577 | Launch |
| Between 0.50 and 0.577 | Partner |
| Below 0.50 | License |

Launch now loses its lead at 0.577, not 0.556. Check every rival, not just the runner-up at your best estimate.

**3. Flip points only test numbers that are in the tree.** A missing branch, such as a product recall, has no input to vary. A wrong tree structure is model error, and this procedure will not reveal it.

**4. A narrow range can manufacture robustness.** Writing "0.59 to 0.61" without evidence makes any advice look safe. Give the source of each range. Under deep uncertainty, where you cannot defend any narrow range, say so. The flip point still sharpens the question from "What is the chance?" to "Is there good reason to think it exceeds 5 in 9?"

**5. It inherits the limits of expected value.** Expected value is the long-run average over repeated plays. A one-off launch pays +$10M or −$8M, never $2.8M. A flip point tests the inputs, but not whether that average is the right yardstick or whether you could afford the bad result.

**6. Sometimes there is no flip point.** If solving for a chance gives a value below 0 or above 1, no possible chance changes the choice between those two options.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A farm cooperative can plant its usual crop (treat it as $120,000 for certain) or a new crop. The new crop earns $200,000 in a good season and loses $40,000 in a bad one. The estimated chance of a good season is 0.70.
>
> Plausible ranges: chance 0.60 to 0.80; good-season payoff $180,000 to $220,000; bad-season payoff −$60,000 to −$20,000.
>
> Which option leads? Find three flip points. Which inputs need more investigation?

> [!check]- Answer & Why  
> **Expected value of the new crop:** $0.7(200{,}000) + 0.3(-40{,}000) = 128{,}000$. It leads by $8,000.
>
| Input | Equation | Flip point | Inside range? |
| --- | --- | --- | --- |
| Chance $p$ | $200{,}000p - 40{,}000(1-p) = 120{,}000$ | 0.667 | Yes |
| Good payoff $G$ | $0.7G - 12{,}000 = 120{,}000$ | about $188,600 | Yes |
| Bad payoff $B$ | $140{,}000 + 0.3B = 120{,}000$ | about −$66,700 | No |
>
> Investigate the **chance** and the **good-season payoff**. More study of the bad-season payoff, within its stated range, cannot by itself change the choice. That is the practical value of the method: it shows where better information could matter.

> [!question] Transfer: a policy memo  
> A memo says: "A vaccination drive costs an expected $3,500,000, against $4,000,000 for doing nothing. The drive is clearly better."
>
> The drive costs $2.5M and leaves a 0.05 chance of an outbreak. Doing nothing leaves a 0.20 chance. An outbreak costs $20M.
>
> Plausible ranges: drive cost $2.3M to $2.7M; outbreak cost $12M to $30M; outbreak chance with the drive 0.03 to 0.10; without it 0.18 to 0.30.
>
> Test "clearly better." Note that one input appears in **both** options.

> [!check]- Answer & Why  
> Work in millions, with costs as negative payoffs.
>
| Input | Equation | Flip point | Drive loses if | Inside range? |
| --- | --- | --- | --- | --- |
| Outbreak cost $K$ | $-2.5 - 0.05K = -0.20K$ | 16.7 | $K$ is lower | **Yes** |
| Chance with drive $q$ | $-2.5 - 20q = -4$ | 0.075 | $q$ is higher | **Yes** |
| Chance without drive $r$ | $-3.5 = -20r$ | 0.175 | $r$ is lower | No, but close |
| Drive cost $C$ | $-C - 1 = -4$ | 3.0 | $C$ is higher | No |
>
> **"Clearly" is not supported.** The drive leads at best estimates, but the lead depends on the outbreak cost and on how well the drive works.
>
> **Why $K$ goes on both sides:** changing the outbreak cost changes both options at once. Holding one side at $20M would mean using two different values for the same thing.
>
> **Still untested:** inputs moving together, and missing branches such as side effects or an outbreak of varying size.

### Retention Anchors

**Decision triggers**

- "The expected value of A is higher, so choose A" → ask, *"At what input values would B win?"*
- A very exact figure built from estimates → find the flip points before trusting the advice.
- A debate over a disputed number → first ask whether the dispute crosses a flip point.

**Invariants**

- A flip point is where two expected values are **equal**.
- When you vary a two-branch chance $p$, the other branch is always $1-p$.
- An input that appears in several places takes the same value in all of them.
- A flip point comes from the tree. A plausible range comes from the evidence. You need both to judge.

**Common error traps**

- Treating a large gap or many digits as proof of robustness.
- Choosing the range after seeing the flip point.
- Reading "fragile" as "wrong," or "robust" as "guaranteed to turn out well." A sound decision can still have a bad outcome.
- Declaring the whole decision safe after testing inputs only one at a time.

## The Ruin Bet: Great Average, Shrinking Players

## The Ruin Bet: Great Average, Shrinking Players

### Advance Organizer

**Where you are:** Chapter 2 of 9, Unit 16 of 47. You can fold back a decision tree and compute the expected value (EV) of a choice.

**What you already have:**

- **Expected value from repeated plays:** EV is the average result per play across a very large number of plays.
- **Thousands of runs:** a function can play one game, a loop can run it many times, and a list and histogram can show what happened.

**The problem this unit solves:** a bet can have a positive EV and still shrink the money of most people who keep taking it. A memo that reports only the average can hide this.

**Three new terms:**

- **All-in repeated bet:** you stake everything you have, every round. What survives one round is your stake in the next.
- **Ruin:** falling to a state where you can no longer continue. Here, the table requires at least 1 chip.
- **Mean player versus median player:** the *mean* shares all the chips equally among all players. The *median* player is the one in the middle when players are lined up from poorest to richest.

---

> [!question] Entry Prediction  
> You start with 100 chips. A fair coin is flipped. **Heads:** your stack grows 50%. **Tails:** it shrinks 40%. You go all-in for 20 rounds.
>
> Which is closest to what the **median** player holds at the end?  
> **(a)** 265 chips **(b)** 100 chips **(c)** 35 chips
>
> Write down your letter and one sentence of reasoning.

> [!check]- Answer & Why  
> **(c), about 35 chips.**
>
> - If you chose **(a)**, you found something real: 265 is about the *mean*. It does not describe the middle player.
> - If you chose **(b)**, you may have felt that ups and downs roughly cancel. They do not, and here the gain even looks bigger than the loss.
>
> Before reading why, run the hall yourself and watch the two numbers separate.

---

### Concrete-to-Abstract Model

#### Step 1: Build the gaming hall

Type this into a file and run it. Two bits of Python to know first: `return` leaves a function immediately, and `random.seed(1)` fixes the sequence of random draws so your run can be repeated.

```python
import random
from statistics import median   # sorts a list, gives the middle value

def play(rounds):
    chips = 100
    for r in range(rounds):
        if random.random() < 0.5:
            chips = chips * 1.5      # heads: +50%
        else:
            chips = chips * 0.6      # tails: -40%
        if chips < 1:                # below the table minimum
            return chips             # out for good
    return chips

def run_hall(players, rounds):
    results = []
    behind = 0
    ruined = 0
    for p in range(players):
        chips = play(rounds)
        results.append(chips)
        if chips < 100:
            behind = behind + 1
        if chips < 1:
            ruined = ruined + 1
    mean = sum(results) / players
    print(rounds, round(mean, 1), round(median(results), 1),
          round(100 * behind / players, 1), round(100 * ruined / players, 1))
    return results

random.seed(1)
for rounds in [2, 4, 10, 20]:
    final = run_hall(100000, rounds)
```

> [!question] Record before you explain  
> Copy your output into this table. Then write one sentence on what the mean does and one on what the median does.
>
| Rounds | Mean chips | Median chips | % behind start | % ruined |
| --- | --- | --- | --- | --- |
| 2 |  |  |  |  |
| 4 |  |  |  |  |
| 10 |  |  |  |  |
| 20 |  |  |  |  |

> [!check]- Answer & Why
>
| Rounds | Mean chips | Median chips | % behind start | % ruined |
| --- | --- | --- | --- | --- |
| 2 | 110.0 | 90.0 | 75.2 | 0.0 |
| 4 | 121.5 | 81.0 | 68.8 | 0.0 |
| 10 | 162.8 | 59.0 | 62.4 | 0.1 |
| 20 | 265.0 | 34.9 | 74.8 | 7.1 |
>
> **The mean climbs while the median falls.** The "% behind" column jumps around because heads come in whole numbers, which moves the break-even point unevenly. Over much longer games it heads toward 100%.

#### Step 2: Look at the whole hall

Add this to see how the 20-round results are spread:

```python
for low, high in [(0, 1), (1, 10), (10, 100), (100, 1000), (1000, 10**12)]:
    count = 0
    for chips in final:
        if low <= chips < high:
            count = count + 1
    print(low, high, round(100 * count / len(final), 1))
```

| Final chips | Share of players |
| --- | --- |
| Under 1 (ruined) | 7.1% |
| 1 to under 10 | 18.3% |
| 10 to under 100 | 49.5% |
| 100 to under 1,000 | 19.4% |
| 1,000 or more | 5.8% |

In this run, the richest 1% of players held about a third of all the chips. Picture the hall: everyone played the **same bet** under the **same rules**. The **typical player** has a few chips left, while a **rare big winner** sits behind towers that pull the average up.

<!-- tapestry-visual:start id=ch02.it06.v1 -->
![A hall of identical coin-bet tables where most players have only a few chips and one player sits behind very tall chip stacks.](Attachments/ch02_it06_v1.jpg)
*One bet, one set of rules: a rare winner lifts the average far above what the typical player holds. Stack heights are illustrative, not to scale.*
<!-- tapestry-visual:end id=ch02.it06.v1 -->

#### Step 3: Shrink the hall to two rounds

Now the theory. Two rounds are small enough to draw every path.

```mermaid
graph TD
  S["Start: 100"] -->|"Heads 1/2, x1.5"| H["150"]
  S -->|"Tails 1/2, x0.6"| T["60"]
  H -->|"Heads 1/2"| HH["225"]
  H -->|"Tails 1/2"| HT["90"]
  T -->|"Heads 1/2"| TH["90"]
  T -->|"Tails 1/2"| TT["36"]
```

- **Mean:** $(225 + 90 + 90 + 36) / 4 = 110.25$. It is up.
- **Median:** the sorted results are 36, **90, 90**, 225, so the median is 90. It is down.
- **Behind:** 3 of the 4 equally probable paths end below 100.

One large winning path outweighs three losing ones in the average. It cannot hand its chips to the other three.

#### Step 4: The invariant

An **invariant** is a pattern that stays true however long you play. There are two here, and they answer different questions.

**Across many players**, average the multipliers. Each round, the mean is multiplied by:

$$
0.5 \times 1.5 + 0.5 \times 0.6 = 1.05
$$

**Along one player's path**, multiply the multipliers. One head and one tail, in either order, give:

$$
1.5 \times 0.6 = 0.9
$$

So the mean grows 5% per round, while a player with equal heads and tails loses 10% every two rounds. That gap is what you recorded.

The technical name for this is **non-ergodicity** (say "non-er-go-DIS-ity"): the average across many players at one moment is not what one player experiences over time.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: audit the 20-round bet

**Claim to audit:** "Each round has an expected gain of 5%, so play all 20."

| Step | Work | Why this step |
| --- | --- | --- |
| 1. EV of one round | $1.05 - 1 = +5\%$ | Check the claim's arithmetic first. It is correct. |
| 2. Mean after 20 | $100 \times 1.05^{20} \approx 265$ | The average compounds by the average multiplier. |
| 3. Median path | 10 heads, 10 tails: $100 \times 0.9^{10} \approx 35$ | The middle player of a fair coin has half heads. |
| 4. Break-even | 11 heads gives less than 100; 12 gives more | This shows how lucky you must be just to get ahead. |
| 5. Share ahead | 12 or more heads in 20: about 25% | So about 75% finish behind. |
| 6. Ruin | about 7% fall below 1 chip | These players cannot wait for a comeback. |

**Verdict:** the EV is positive, but staking everything for 20 rounds usually loses, with a real chance of being knocked out.

#### Faded example: a juicier bet

> [!question] Your turn  
> Start with **200 chips**. A fair coin: heads **+80%**, tails **−50%**, all-in.
>
> 1. Average multiplier per round: ______
> 2. Multiplier for one head plus one tail: ______
> 3. Mean after 10 rounds: ______
> 4. Median after 10 rounds: ______
> 5. In one sentence, why do 3 and 4 disagree? ______

> [!check]- Answer & Why
>
> 1. $0.5 \times 1.8 + 0.5 \times 0.5 = 1.15$, a +15% EV per round.
> 2. $1.8 \times 0.5 = 0.9$.
> 3. $200 \times 1.15^{10} \approx 809$.
> 4. $200 \times 0.9^{5} \approx 118$ (5 heads and 5 tails, so five pairs).
> 5. Rare paths with many heads pull up the mean, while the middle path loses 10% per pair.
>
> **Why this matters:** the EV tripled from 5% to 15%, yet the typical player still shrinks. A more attractive average does not by itself repair the path.

#### Misconception repair: "Positive EV makes a bet safe to repeat"

**Why it tempts:** in the EV unit, repeating a bet made your average result settle near the EV. That was about an average *per play*, with results you could add up. Here each result **multiplies** what you have left.

**"If I play long enough, the average will reach me."** Longer play makes things worse. Your long-run proportion of heads tends toward one half, and about half heads means shrinking. To break even you need roughly 56% heads or more, which gets rarer as the game gets longer.

| Rounds | Mean chips (calculated) | Ruined (calculated) |
| --- | --- | --- |
| 20 | about 265 | about 7% |
| 50 | about 1,100 | about 37% |
| 100 | about 13,100 | about 70% |

The average looks spectacular while most players have been knocked out.

**Where the warning stops:** change the bet to a **fixed 10 chips** each round (heads wins 5, tails loses 4). Now results add. Over 20 rounds, the median path is $100 + 10 \times 5 - 10 \times 4 = 110$, a gain. The amount at stake is part of the decision. A positive EV alone never tells you the bet is safe, and a small starting stack can still run out.

**Simulation caution:** at 100 rounds, the players who carry the mean are so rare that a run may contain too few of them. Your printed mean can then fall far below the calculated one. Trust the exact calculation for the mean there.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A friend says: "The average goes up every round, so most players must be going up." In two or three sentences, explain the error using the words *mean*, *median* and *multiply*.

> [!check]- Answer & Why  
> A strong answer: "The **mean** can rise because a few players with many heads become enormously rich. The **median** player gets about half heads, and since each player's results **multiply**, each head-and-tail pair leaves 90% of the stack. So the average rises while the typical player falls."
>
> **Why:** your answer needs both halves, what lifts the mean (rare large paths) and what sinks the median (repeated multiplication). "Losses hurt more" alone does not explain why the mean still rises.

> [!question] 2. Transfer: the cooperative's memo  
> A memo says: "Put our **whole fund** into this venture each year for 10 years. A good year (70% chance) multiplies it by 1.6. A bad year (30% chance) multiplies it by 0.3. Expected return is +21% a year, so this is a clear yes." Years are independent, and the cooperative cannot operate if the fund drops below 20% of its starting size.
>
> - **(a)** Is +21% correct?
> - **(b)** What does the median path look like after 10 years?
> - **(c)** What is one quick route to ruin, and its chance?
> - **(d)** Test this alternative: invest **half** the fund each year and hold the other half as cash.

> [!check]- Answer & Why  
> **(a)** Yes: $0.7 \times 1.6 + 0.3 \times 0.3 = 1.21$. The mean after 10 years is about $1.21^{10} \approx 6.7$ times the start.
>
> **(b)** The median path has 7 good and 3 bad years: $1.6^7 \times 0.3^3 \approx 0.72$. The typical fund **loses about 28%**.
>
> **(c)** Two bad years at the start leave $0.3 \times 0.3 = 0.09$, below 0.20. The chance is also $0.3 \times 0.3 = 9\%$. This is only one route, so total ruin risk is at least that.
>
> **(d)** Good year: $0.5 + 0.5 \times 1.6 = 1.3$. Bad year: $0.5 + 0.5 \times 0.3 = 0.65$. The median path is $1.3^7 \times 0.65^3 \approx 1.72$, a **72% gain**. Two bad opening years leave about 0.42, so the cooperative survives them.
>
> **Why:** the mean falls (yearly multiplier 1.105, about 2.7 times after 10 years), but the typical result improves sharply and ruin becomes much harder, though not impossible. The venture is the same. **How much you stake**, a choice you control, changed the verdict.

---

### Retention Anchors

**Core primitives**

- **All-in repeated bet:** this round's result is next round's whole stake.
- **Ruin:** a state you cannot continue from, so later good luck cannot help you.
- **Mean player:** total wealth divided equally; rare huge winners can dominate it.
- **Median player:** the middle of the line, a better picture of the typical experience.

**Causal edges**

- Averaging the multipliers → what happens to the **mean**.
- Multiplying along a typical path → what tends to happen to the **median**.
- All-in staking + repeated large losses → shrinking stacks and growing ruin.

**Boundary conditions**

- A positive EV does not guarantee a typical gain or safety.
- Not every repeated bet shrinks the median; the multipliers and the amount staked decide.
- A smaller stake can protect the typical path, at the price of a lower mean.

**Memo question to carry forward:** *"Is this what happens on average across many, or what happens to the one of us who has to live through it repeatedly?"*

## Chapter 2 Synthesis: Counting Futures: Probability, Expected Value and the First Ruin Bet

The chapter is one chain: **count the futures, weigh them, choose, stress-test the choice, then ask whether you can survive living through it.**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Sharp event: every future is a clear yes or no"] --> B["Probability: share of futures"]
    B --> C["Complement: 1 minus P(A)"]
    B --> D["Tree: multiply along a path, add across leaves"]
    S["Shared cause"] -->|"changes later branch chances"| D
    D --> E["Expected value: chance times net payoff, summed"]
    E --> F["Roll back: circles average, boxes choose"]
    F --> G["Flip point: where two options tie"]
    R["Evidence: plausible range for each input"] --> H{"Does the range cross a flip point?"}
    G --> H
    H -->|"Yes"| I["Fragile: the advice could change"]
    H -->|"No"| J["Ranking is robust to that input"]
    D --> K["Repeated all-in bets: multiply results round after round"]
    K --> L["Mean and median can move apart, and ruin can end the game"]
    I --> M{"What happens to the one who must live through it?"}
    J --> M
    L --> M
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when... | Use the second when... | What goes wrong if you mix them up |
| --- | --- | --- | --- |
| **Long-run proportion** vs **degree of belief** | The setup repeats (coin, die, many similar cases) | The event is one-off and you are weighing evidence | A guess gets treated like a measured rate |
| **Multiply** vs **add** | Events happen one after another on the same path ("A *and then* B") | Separate leaves all count as your event ("this way *or* that way") | Adding along a path can even give more than 100% |
| **Independent** vs **shared cause** | Knowing A happened does not change the chance of B | A, or something behind A, changes the chance of B | Joint failures look much rarer than they are |
| **Expected value** vs **most likely result** | Comparing options by their weighted average | Asking what one play will probably give | You expect to receive the EV, or ignore a rare large loss |
| **Circle** vs **box** | Chance decides: average the branches | You decide: keep the best branch | You average in options you would never pick |
| **Dominance** vs **higher EV** | One option is at least as good in every case and better in some, with the same chances | Each option wins in some cases | You calculate when a glance would do, or claim dominance that is not there |
| **Break-even probability** vs **flip point** | One bet against getting zero | Any two options tying, on any input | You use $L/(G+L)$ on a tree it does not fit |
| **Robust** vs **good outcome** | Judging whether the advice survives plausible input errors | Reporting what actually happened | One bad result makes you discard a sound method |
| **Separate repeated plays** vs **all-in compounding** | Stake is fresh each time, so results **add** | This result is next round's stake, so results **multiply** | A positive EV hides a shrinking typical stack |
| **Mean player** vs **median player** | Asking about total wealth shared across many | Asking about the typical person's experience | A few huge winners make the game look good for everyone |

### Interleaved Practice Set

Before calculating, say which tool each part needs.

> [!question] Practice 1: The fair and the tent  
> You are running an outdoor fair. Rain has a 30% chance. The tent supplier is late 50% of the time when it rains and 10% of the time when it is dry. You lose ₱20,000 only if it rains **and** the tent is late. Insurance costs ₱2,000 and covers that whole loss.
>
> A memo says: "Rain is 30% and lateness is 22% overall, so both happen 6.6% of the time. Skip the insurance."
>
> 1. Is the memo right?
> 2. What is the chance that at least one of rain or lateness happens?
> 3. At what joint probability would your insurance choice flip?

> [!check]- Answer & Why
>
> 1. **No.** Multiply along the path using the chance of lateness *given rain*: $0.30 \times 0.50 = 0.15$. The 22% is correct overall ($0.15 + 0.70 \times 0.10 = 0.22$), but multiplying it by 30% assumes independence. Rain affects lateness.
>    - No insurance: expected result is $0.15 \times (-20{,}000) = -3{,}000$.
>    - Insurance: the result is $-2{,}000$ for certain.
>    - **Buy the insurance.**
> 2. Use the complement. Neither happens with chance $0.70 \times 0.90 = 0.63$, so at least one happens with chance **37%**.
> 3. $20{,}000p = 2{,}000$, so $p = 10\%$. The memo's 6.6% and the correct 15% sit on **opposite sides** of the flip point, so the error changes the decision.

> [!question] Practice 2: The doubling stall  
> You start with ₱1,000. Each round, a fair coin either multiplies your stake by 1.8 or by 0.5. You must have at least ₱500 to play another round.
>
> 1. Find the mean and median wealth after two rounds if you go all-in each time.
> 2. Repeat for staking half your money each round.
> 3. A friend says, "All-in has the higher average, so it is better for me." Respond.

> [!check]- Answer & Why  
> **All-in.** The four equally likely results are ₱3,240, ₱900, ₱900 and ₱250.
>
> - Mean: **₱1,322.50**. Median: **₱900**.
> - Three of the four paths end below the start. One path in four ends below the ₱500 needed to continue.
>
> **Half stake.** A win now multiplies wealth by 1.4 and a loss by 0.75. The results are ₱1,960, ₱1,050, ₱1,050 and ₱562.50.
>
> - Mean: about **₱1,155.63**. Median: **₱1,050**.
> - One path in four ends below the start, and none falls below ₱500.
>
> **Response:** The higher mean is real, but the single ₱3,240 path props it up. You live through one path, not the average of four. Half staking gives up some mean for a better median and more safety.

> [!question] Practice 3: Three delivery plans  
> A courier picks a plan before knowing the weather. Rain has a 30% forecast, and records suggest anything from 20% to 50% is plausible.
>
| Plan | Dry | Rain |
| --- | --- | --- |
| A | ₱3,000 | ₱1,000 |
| B | ₱2,500 | ₱800 |
| C | ₱5,000 | −₱2,000 |
>
> 1. Which plan can you drop without using any probability?
> 2. Which remaining plan has the higher EV, and how solid is that advice?
> 3. You choose C and it rains. A teammate says, "The forecast said 30%, so it was wrong." Is that right?

> [!check]- Answer & Why
>
> 1. **Drop B.** A pays more in both cases, so A dominates B.
> 2. At 30% rain, A is worth ₱2,400 and C is worth ₱2,900, so **C** has the higher EV. For the flip point, set $3{,}000 - 2{,}000p = 5{,}000 - 7{,}000p$, which gives $p = 40\%$. The plausible range of 20% to 50% crosses it, so the advice is **fragile**. Better rain evidence would be worth looking for. C is also the only plan that can lose money.
> 3. **No.** A 30% forecast includes 30 futures out of 100 with rain. One rainy day does not show the number was wrong. The fair criticism, if any, is that the choice depended heavily on an uncertain input, and that was knowable *before* the rain.

> [!question] Practice 4: Test before you expand?  
> A snack seller can expand now, do nothing, or first pay ₱1,000 for a trial and then decide. Expanding gains ₱15,000 if it succeeds and loses ₱5,000 if it fails.
>
> - The trial goes well 40% of the time. After a good trial, success has an 80% chance.
> - After a bad trial, success has a 20% chance.
> - Without a trial, success has a 44% chance.
>
> 1. Roll back the tree. Which option has the highest EV?
> 2. At what trial price would the answer change?
> 3. What does EV leave out here?

> [!check]- Answer & Why
>
> 1. Work from the leaves.
>    - Good trial: expanding is worth $0.8(15{,}000) + 0.2(-5{,}000) = 11{,}000$. The box keeps **expand**.
>    - Bad trial: expanding is worth $0.2(15{,}000) + 0.8(-5{,}000) = -1{,}000$. The box keeps **stop** (0).
>    - Trial: $0.4(11{,}000) + 0.6(0) - 1{,}000 = 3{,}400$.
>    - Expand now: $0.44(15{,}000) + 0.56(-5{,}000) = 3{,}800$.
>    - **Expand now** has the highest EV.
> 2. $4{,}400 - c = 3{,}800$, so $c = 600$. The trial has the higher EV only if it costs **less than ₱600**.
> 3. How bad and how likely the losses are. Expanding now loses ₱5,000 with a 56% chance. With the trial, the worst loss is ₱6,000, but its chance is only $0.4 \times 0.2 = 8\%$. There is also a 60% chance of losing just the ₱1,000 fee. A seller who cannot absorb a large loss might reasonably pay for the trial.

### Novel Transfer Challenge

> [!question] The seaweed cooperative  
> A cooperative has 100 seaweed lines. Each season's surviving stock is what gets planted next. A calm season has a 60% chance and a storm season 40%.
>
> - **Plan Open:** plant everything. Stock is multiplied by 2.0 in a calm season and 0.2 in a storm.
> - **Plan Shelter:** each season, keep half the stock in a tank (unchanged) and plant the other half.
>
> With fewer than 15 lines, the cooperative cannot restart.
>
> 1. Which plan has the higher expected multiplier for one season?
> 2. The storm chance could plausibly be 30% to 50%. Does that change the ranking by expected value?
> 3. Ignoring the 15-line floor, how much stock does each plan have after five seasons with three calm and two stormy?
> 4. Under Open, what is the chance of ruin within two seasons if seasons are independent? What if a storm is followed by another storm 60% of the time?
> 5. What would you recommend, and what would you write in the memo?

> [!check]- Answer & Why
>
> 1. **Open.** Its expected multiplier is $0.6(2.0) + 0.4(0.2) = 1.28$. Shelter multiplies by 1.5 (calm) or 0.6 (storm), for $0.6(1.5) + 0.4(0.6) = 1.14$.
> 2. **No.** Set $2 - 1.8p = 1.5 - 0.9p$, which gives $p \approx 55.6\%$. The flip point lies outside the plausible range, so Open's higher average is robust to this input.
> 3. This is the typical (median) path.
>    - Open: $100 \times 2^3 \times 0.2^2 = 32$ lines.
>    - Shelter: $100 \times 1.5^3 \times 0.6^2 \approx 122$ lines.
>
>    The typical Open cooperative **shrinks** even though the average one grows. With the floor in place it can be worse: if both storms come first, stock falls to 4 lines and the calm seasons never get used.
> 4. Two storms in a row leave 4 lines.
>    - Independent: $0.4 \times 0.4 = 16\%$.
>    - Linked storms: $0.4 \times 0.6 = 24\%$.
>
>    Shelter keeps 36 lines after two storms, so its two-season ruin chance is zero.
> 5. **A defensible recommendation is Shelter**, assuming the cooperative's priority is to stay in business. The memo might say:
>    - "Open has the higher average, and that ranking holds for storm chances of 30% to 50%."
>    - "That average does not describe our likely path. We are one cooperative, and ruin cannot be undone."
>    - "Check whether storm seasons cluster."
>    - "Shelter is safer, not risk-free: four storms in a row would still leave only about 13 lines."
>
> **The lesson that ties the chapter together:** a ranking can be robust to a wrong probability and still be a poor choice for someone who has to survive each round. Check both.


# Calibration: Testing Your Own Confidence

## Your First Calibration Test

## Your First Calibration Test

### Advance Organizer

**Where you are:** This is the start of Chapter 3. So far you have built decision trees, found break-even probabilities and flip points, and seen how an all-in bet can end in ruin. Each of those used probabilities as inputs. Now you test the inputs that come from your own head.

**What you bring:**

- A probability is a share of futures: "70%" means that in 70 of 100 possible futures, the thing happens.
- A list, a loop and a tally counter let a computer keep score across many cases.

**The problem this solves:** A memo says, "We are 90% confident the client will renew." The decision depends on that 90%. How would anyone find out whether this author's "90%" means what it says?

> [!question] Entry Prediction  
> Priya writes **95%** beside every forecast she makes. Marco writes **70%** beside every one of his. Each has made ten forecasts, and all ten results are now known.
>
> Who was right more often: Priya, Marco, or is it impossible to tell? Commit to an answer and a reason.

> [!check]- Answer & Why  
> **It is impossible to tell from what you were given.** The 95% and 70% were written before the results. They describe how sure each person was, and contain no information about what then happened. To know who was right more often, you have to count the results.

---

### Concrete-to-Abstract Model

#### Step 1: Turn a hunch into something that can be marked

Start with a sentence you might hear at work: *"The new supplier should come through soon."*

No one can ever show this to be wrong. A late, small or faulty delivery could still be argued to count. Compare it with this version:

| Part | What to write |
| --- | --- |
| **Claim** (something observable) | The new supplier delivers at least 500 units that pass inspection |
| **Deadline** | By 31 March 2027 |
| **Judge** (who or what settles it) | The warehouse receiving log |
| **Confidence level** | 80% |

The first three parts make it a **resolvable forecast**: after the deadline, a stranger could mark it true or false without asking what you meant.

The **confidence level** is the probability you give your own claim, written *before* the result is known. It is a degree of belief stated as a number. In this unit, always back the side you think is more probable, so confidence runs from 50% (a coin flip) to 100% (certain). If you think a shipment has only a 30% chance of arriving, write "It will **not** arrive: 70%."

#### Step 2: Open the record

Here is what happened to Priya and Marco.

<!-- tapestry-visual:start id=ch03.it01.v1 -->
![Two panels. Priya's confidence dial is near maximum, but her ten result tiles include four crosses. Marco's dial is set lower, and his seven ticks out of ten match it.](Attachments/ch03_it01_v1.jpg)
*Compare each dial with the wall beneath it. Exact counts are in the table below.*
<!-- tapestry-visual:end id=ch03.it01.v1 -->

The **hit rate** is the share of resolved forecasts that came true:

$$
\text{hit rate} = \frac{\text{hits}}{\text{resolved forecasts}}
$$

| Forecaster | Confidence on each | Hits promised out of 10 | Actual hits | Hit rate |
| --- | --- | --- | --- | --- |
| Priya | 95% | 9.5 | 6 | 60% |
| Marco | 70% | 7 | 7 | 70% |

"Hits promised" is an expected value. Count 1 for a hit and 0 for a miss. A forecast at 95% is then worth $0.95 \times 1 + 0.05 \times 0 = 0.95$ hits, and ten of them are worth 9.5.

Marco was right more often, and his number described his record. Priya sounded surer and was right less often.

#### Step 3: The structure

```mermaid
flowchart TD
    A["Vague hunch"] --> B["Add claim, deadline, judge"]
    B --> C["Write confidence before the result"]
    C --> D["Deadline passes"]
    D --> E["Judge marks hit or miss"]
    E --> F["Collect many resolved forecasts"]
    F --> G["Hit rate"]
    F --> H["Average stated confidence"]
    G --> I{"Compare"}
    H --> I
    I --> J["Adjust how you state the next forecast"]
    J --> C
```

**The invariant:** *confidence is written before; accuracy is counted after.* **Calibration** is how well the two match.

This extends "share of futures." You cannot replay one quarter 100 times to check one "80%". You can collect many different forecasts and see what share of them came true.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: scoring a team's log

All deadlines below have passed.

| # | Forecast (shortened) | Confidence | Result |
| --- | --- | --- | --- |
| 1 | Vendor contract signed by the 15th | 90% | Hit |
| 2 | At least 200 beta sign-ups by month end | 80% | Miss |
| 3 | App approved by the store by 1 March | 70% | Hit |
| 4 | Two engineers hired by 1 April | 60% | Miss |
| 5 | Under 50 support tickets in launch week | 90% | Hit |
| 6 | Customers will love the new design | 90% | "Seems so" |

1. **Remove what cannot be marked.** Forecast 6 has no observable claim, deadline or judge. *Why:* if you decide afterwards what "love" meant, you can tilt the mark in your own favour.
2. **Add up the confidence levels.** $0.9 + 0.8 + 0.7 + 0.6 + 0.9 = 3.9$ promised hits. The average confidence is $3.9 / 5 = 78\%$. *Why:* this is what the team claimed about itself.
3. **Count the hits.** There are 3, so the hit rate is $3/5 = 60\%$. *Why:* this is what happened.
4. **Compare.** The team claimed 78% and delivered 60%. In this log it was surer than its results supported. Five forecasts is a very short record, so treat this as a first clue, not a verdict.

Notice what step 4 does *not* say. It does not say forecast 2 was a bad forecast. An 80% claim leaves room for 20 futures in 100 where it fails. As with decision quality and outcome quality, one result cannot settle it.

The same scoring in code:

```python
def score(log):                      # log: list of (confidence, hit) pairs
    hits = 0
    promised = 0
    for confidence, hit in log:
        hits = hits + hit            # 1 means true, 0 means false
        promised = promised + confidence
    print("hit rate:", round(hits / len(log), 2))
    print("average confidence:", round(promised / len(log), 2))

score([(0.9, 1), (0.8, 0), (0.7, 1), (0.6, 0), (0.9, 1)])
# hit rate: 0.6
# average confidence: 0.78
```

#### Faded example: you finish it

> [!question] Complete steps 2 to 4
>
| Forecast | Confidence | Result |
| --- | --- | --- |
| A: Audit closed by 1 May | 80% | Hit |
| B: Server move done by 10 May | 80% | Hit |
| C: Permit granted by 1 June | 90% | Miss |
| D: Sales above last June's figure | 60% | Hit |
| E: Part arrives by 15 June | 100% | Miss |
| F: Training finished by 30 June | 70% | Hit |
| G: Morale will improve soon | 80% | Unclear |
>
> **Step 1 (done):** G is removed because it cannot be marked.  
> **Step 2:** Promised hits and average confidence?  
> **Step 3:** Hit rate?  
> **Step 4:** What can you conclude, and what is special about E?

> [!check]- Answer & Why  
> **Step 2:** $0.8+0.8+0.9+0.6+1.0+0.7 = 4.8$ promised hits, an average of $4.8/6 = 80\%$.
>
> **Step 3:** $4/6 \approx 67\%$.
>
> **Step 4:** The record fell short of the stated confidence, though six forecasts is only a first clue. E is special because 100% leaves **no** futures in which the part is late. A single miss shows that this "certain" was wrong. A miss at 80% or 90% does not show that on its own.

#### Now take your own test

These are facts that are already settled, so you get feedback at once. In a text file, write **True** or **False** for each, plus a confidence of 50, 60, 70, 80, 90 or 100%. Do not look anything up.

> [!question] Ten statements
>
> 1. The Pacific Ocean covers more area than all of Earth's land combined.
> 2. The summit of Mount Everest is more than 9,000 metres above sea level.
> 3. Sunlight reaches Earth in under 10 minutes.
> 4. Old window panes are thicker at the bottom because glass flows at room temperature.
> 5. Australia is wider, east to west, than the Moon is across.
> 6. Sound travels faster in water than in air.
> 7. The Great Wall of China is easily seen with the naked eye from the Moon.
> 8. The surface of Venus is hotter on average than the surface of Mercury.
> 9. Africa has more countries than Asia.
> 10. The deepest point of the Atlantic is deeper than the deepest point of the Pacific.

> [!check]- Answer & Why
>
| # | Answer | Why |
| --- | --- | --- |
| 1 | True | About 165 million km² of ocean against about 149 million km² of land |
| 2 | False | It is about 8,849 m |
| 3 | True | It takes about 8 minutes 20 seconds |
| 4 | False | Glass does not noticeably flow at room temperature; old manufacturing made uneven panes |
| 5 | True | About 4,000 km against about 3,470 km |
| 6 | True | Roughly four times faster |
| 7 | False | The wall is far too narrow to pick out at that distance |
| 8 | True | Venus's thick atmosphere traps heat |
| 9 | True | Africa has 54 UN member states; Asia has fewer than 50 |
| 10 | False | The Pacific reaches about 11 km, the Atlantic about 8.4 km |
>
> **Score it:** hit rate = your hits ÷ 10. Average confidence = the sum of your ten confidence levels ÷ 10.
>
> - Hit rate **below** average confidence: you claimed more sureness than you delivered.
> - Hit rate **above** it: you claimed less than you delivered.
> - The two **close**: your numbers described this set of answers well.
>
> This is a short general-knowledge test. It does not show how well you forecast at work.

#### Misconception repair

**"Higher confidence means higher accuracy."** It can, but nothing guarantees it, as Priya shows. In a 1965 study by Stuart Oskamp, psychologists and students answered questions about a real case as they were given more and more of its history. Their average confidence rose from about 33% to about 53%, while their accuracy stayed below 30%. More material made them surer without making them much more correct.

**"Feeling certain is evidence of being right."** The feeling exists before the result does, so it cannot contain the result. A detailed, tidy story can make you feel sure whether or not it is true. Your certainty may carry useful information, but you learn how much only by checking it against a record.

The repair is **not** to write low numbers on everything. A person who says 60% and is right 95% of the time has also described themselves badly.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A colleague says: "I don't need to write my forecasts down. I remember how sure I was, and I was sure about the ones that mattered." Explain why this cannot test their confidence.

> [!check]- Answer & Why  
> A test needs a number fixed **before** the result and a mark made by a rule fixed before the result. Memory supplies neither. After learning what happened, people tend to recall having expected it more than they did. Picking only "the ones that mattered" also lets them choose which forecasts count, so the hit rate can be made to look like almost anything.

> [!question] 2. Apply it to a memo  
> A memo reads: *"We are 90% confident the client will renew. Hire four people now."*
>
| Choice | Client renews | Client does not renew |
| --- | --- | --- |
| Hire now | +$300,000 | −$900,000 |
| Do not hire | $0 | $0 |
>
> The author has 20 earlier resolved forecasts, each stated at 90%. Of these, 13 came true.
>
> (a) Rewrite the claim so it is resolvable.  
> (b) Compare the author's confidence with the record.  
> (c) Find the break-even probability, and say what the record means for the decision.

> [!check]- Answer & Why  
> **(a)** One good version: "By 30 June 2027, the client signs a renewal of at least 12 months, as shown in the legal team's contract file." The deadline and terms are chosen for illustration; a real memo must state the ones the hiring decision depends on.
>
> **(b)** 90% on 20 forecasts promises 18 hits. There were 13, a hit rate of 65%.
>
> **(c)** Let $p$ be the chance of renewal. Break-even is where
>
> $$
> 300{,}000p - 900{,}000(1-p) = 0 \quad\Rightarrow\quad p = 0.75
> $$
>
> At $p = 0.90$, the expected value of hiring is +$180,000. At $p = 0.65$, it is −$120,000. The flip point lies between the stated confidence and the past hit rate, so **the decision depends on whether you can trust the 90%**.
>
> The record does not prove that this renewal has a 65% chance. It does give a solid reason not to hire on the author's "90%" alone. Sensible next steps are to seek firmer evidence from the client, or to hire in stages. If a $900,000 loss would ruin the firm, a positive expected value would not be enough even at 90%.

---

### Retention Anchors

**Core primitives**

- **Resolvable forecast:** observable claim + deadline + judge.
- **Confidence level:** your probability for the claim, written before the result.
- **Hit rate:** hits ÷ resolved forecasts.

**Causal edges**

- Vague wording → no agreed mark → no test of your confidence.
- Number written before the result → hindsight cannot rewrite it → an honest comparison.
- Stated confidence well above hit rate → decisions that lean on that number need a sensitivity check.

**Boundary conditions**

- One miss below 100% does not show that a confidence level was wrong.
- A short record is a clue, not a verdict.
- A record on one kind of question may not carry over to another.
- A well-matched record does not make an all-in bet safe. One miss can still mean ruin.

Keep your ten-statement sheet. The next unit, **Calibration Tables**, shows how to get more out of records like it.

## Calibration Tables

## Calibration Tables

### Advance Organizer

**Goal.** You will turn a log of past forecasts into a table that shows where stated confidence and results disagree. You will then decide whether each disagreement means something.

**What you already have (ch03.it01).** A *resolvable forecast* is a claim that will clearly turn out true or false. You attach a *confidence level* to it, and later compute your *hit rate*, the share that came true. A forecaster is **calibrated** at 80% if, over the long run, about 80% of their "80%" claims come true.

**Three new ideas**

| Term | Plain meaning |
| --- | --- |
| **Confidence bin** | A group of forecasts with the same or similar stated confidence |
| **Calibration gap** | A bin's hit rate minus its average stated confidence |
| **Small-sample noise** | The wobble in hit rate that luck produces when a bin holds few forecasts |

**When to use this.** Use it when someone has a record of resolved forecasts and you must decide how far to trust their next "90% sure".

> [!question] Entry Prediction  
> Ana said "80%" on 5 forecasts, and 2 came true.  
> Ben said "90%" on 40 forecasts, and 28 came true.
>
> Ana missed her target by 40 points and Ben by 20. Whose record is **stronger evidence** of overconfidence? Commit to an answer before opening.

> [!check]- Answer & Why  
> **Ben's.** A calibrated 80% forecaster gets 2 or fewer out of 5 about 5.8% of the time. A calibrated 90% forecaster gets 28 or fewer out of 40 only about 0.04% of the time.
>
> Ana's gap is bigger, but 5 forecasts leave a lot of room for luck. The size of a gap and the strength of the evidence are different things.

---

### Conceptual Why + Worked Example

#### Why a calibrated forecaster still misses

Feeling 90% sure does not make you right 90% of the time. Only a record can check that. But the record has to be read with care.

Picture a perfectly calibrated forecaster. Each "90%" claim is like drawing from a bag with 9 green marbles and 1 red, then putting the marble back. Green means the claim came true. Assume the draws are independent.

Make 10 such claims:

- **All 10 true:** multiply along the path, $0.9^{10} = 0.349$.
- **Exactly 9 true:** each such path has probability $0.9^9 \times 0.1$. The miss can fall in any of 10 places, so add 10 paths to get $0.387$.
- **8 or fewer true:** use the complement rule, $1 - 0.349 - 0.387 = 0.264$.

So about **26 of every 100 perfectly calibrated forecasters** would have two or more surprises in 10 claims. A couple of surprises does not prove miscalibration.

#### The same gap with more cases

Now hold the result fixed at "said 90%, got 80%" and add forecasts.

| Forecasts | Came true | Gap (points) | Chance a calibrated forecaster does this badly or worse |
| --- | --- | --- | --- |
| 10 | 8 | −10 | 26% |
| 40 | 32 | −10 | 4.2% |
| 100 | 80 | −10 | 0.2% |

*Points* means percentage points, the plain difference between two percents. The gap never changes, but luck becomes a weaker explanation as the bin fills up.

#### The procedure

```mermaid
flowchart TD
    A["Forecast log: confidence and result"] --> B["Sort into confidence bins"]
    B --> C["Per bin: count, hits, hit rate"]
    C --> D["Gap = hit rate minus average stated confidence"]
    D --> E{"Would a calibrated forecaster land this far out, on the same side, under 5% of the time?"}
    E -- "No" --> F["Not enough evidence"]
    E -- "Yes, gap below 0" --> G["Signal of overconfidence"]
    E -- "Yes, gap above 0" --> H["Signal of underconfidence"]
```

In symbols:

$$
\text{gap} = \text{hit rate} - \text{average stated confidence}
$$

The **5% cutoff** is a working convention, not a law of nature. Choose it before looking at the results.

#### Worked example: code the table

A team lead logged 75 forecasts. You met the tools for this in *Making Chance Happen in Code* and *Thousands of Runs*: random draws, tallies, lists and functions. Here they build thousands of pretend forecasters who are calibrated **by construction**, so you can see what luck alone does.

```python
import random

# Each entry is a pair: (stated confidence in %, did it come true?)
# [x] * 7 means "seven copies of x", and + joins lists.
log = ([(60, True)] * 7  + [(60, False)] * 3  +
       [(70, True)] * 13 + [(70, False)] * 7  +
       [(80, True)] * 2  + [(80, False)] * 3  +
       [(90, True)] * 28 + [(90, False)] * 12)

def chance_if_calibrated(confidences, hits, runs=10000):
    expected = sum(confidences) / 100      # hits expected on average
    extreme = 0
    for run in range(runs):
        sim_hits = 0
        for c in confidences:              # same claims, pure luck
            if random.random() < c / 100:
                sim_hits = sim_hits + 1
        # Count runs at least as far out as the real record, same side
        if hits < expected and sim_hits <= hits:
            extreme = extreme + 1
        if hits >= expected and sim_hits >= hits:
            extreme = extreme + 1
    return extreme / runs

random.seed(1)   # makes your runs repeatable
for low, high in [(50, 65), (65, 75), (75, 85), (85, 101)]:
    confs = []
    hits = 0
    for conf, came_true in log:            # fill this bin
        if low <= conf < high:
            confs.append(conf)
            if came_true:
                hits = hits + 1
    n = len(confs)                         # number of items in the list
    if n == 0:
        continue                           # skip an empty bin
    said = sum(confs) / n
    got = 100 * hits / n
    gap = got - said
    chance = chance_if_calibrated(confs, hits)
    if chance >= 0.05:
        verdict = "not enough evidence"
    elif gap < 0:                          # elif means "otherwise, if"
        verdict = "overconfident"
    else:
        verdict = "underconfident"
    print(low, n, hits, round(said), round(got), round(gap),
          round(100 * chance, 1), verdict)
```

**Why each step is there**

1. **Bin first.** "60%" and "90%" are different promises, so each needs its own check.
2. **Keep the count `n`.** A hit rate without a count hides how much luck could matter.
3. **Subtract to get the gap.** The sign gives the direction of the miss.
4. **Simulate the same claims.** The pretend forecaster faces the same count and confidence levels as the real one.
5. **Apply the cutoff.** A verdict needs a gap that luck rarely produces.

#### Reading the result

The chances below are exact values. Your simulation should land close to them.

| Bin | n | Hits | Said | Got | Gap | Chance from luck | Verdict |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 50–64 | 10 | 7 | 60% | 70% | +10 | about 38% | Not enough evidence |
| 65–74 | 20 | 13 | 70% | 65% | −5 | about 39% | Not enough evidence |
| 75–84 | 5 | 2 | 80% | 40% | **−40** | about 5.8% | Not enough evidence |
| 85–100 | 40 | 28 | 90% | 70% | −20 | about 0.04% | **Overconfident** |

The 75–84 bin has the largest gap and still does not pass. Here is what 5 calibrated "80%" claims produce:

```text
Hits of 5   Share
    0        0.0%
    1        0.6%  ▏
    2        5.1%  ██▌                   <- observed
    3       20.5%  ██████████
    4       41.0%  ████████████████████
    5       32.8%  ████████████████
```

Adding the bars for 2 or fewer gives about 5.8%. That is unusual, but not rare enough for our cutoff. The honest next step is to watch this bin and collect more forecasts.

---

### Faded Example

A supply planner has this record. Bins and counts are done for you.

| Bin | n | Hits | Hit rate | Gap | Chance from luck | Verdict |
| --- | --- | --- | --- | --- | --- | --- |
| Said 60% | 25 | 22 | ? | ? | 0.2% (simulated) | ? |
| Said 80% | 4 | 2 | ? | ? | ? | ? |
| Said 90% | 10 | 7 | ? | ? | 7.0% (simulated) | ? |

> [!question] Fill every blank  
> For the 80% bin, find the chance by hand. Work out the chance of 4 hits and of exactly 3 hits, then use the complement rule.

> [!check]- Answer & Why
>
| Bin | Hit rate | Gap | Chance | Verdict |
| --- | --- | --- | --- | --- |
| 60% | 88% | +28 | 0.2% | **Underconfident** |
| 80% | 50% | −30 | about 18% | Not enough evidence |
| 90% | 70% | −20 | 7.0% | Not enough evidence |
>
> **The 80% bin:** 4 hits is $0.8^4 = 0.4096$. Exactly 3 hits is $4 \times 0.8^3 \times 0.2 = 0.4096$. So 2 or fewer is $1 - 0.8192 = 0.1808$.
>
> **Why the verdicts differ:** the 60% bin beat its stated confidence by far more than luck usually allows, so this planner is more reliable there than they claim. The other two bins have negative gaps, but their counts are too small to rule out luck under our cutoff.

---

### Boundary Conditions & Failure Modes

#### "Not enough evidence" does not mean "calibrated"

Suppose someone says 90% but their long-run hit rate is really 80%. With 10 forecasts, our rule flags them only about **12%** of the time. A small table usually misses a real problem of this size.

#### When the procedure misleads

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| **Linked forecasts**, such as ten claims that all depend on one launch | They succeed or fail together, so luck swings more than the simulation shows | Count linked claims as much less than ten separate tests |
| **A stated 100% or 0%** | These claim no exceptions, so one miss does disprove the statement | Treat that single miss as decisive |
| **Mixed directions**, where some entries are below 50% | The sign of the gap no longer reads cleanly as over or under | Flip them: "30% it happens" becomes "70% it does not" |
| **Selective logging** | Dropping awkward misses inflates the hit rate | Write forecasts down before outcomes are known |
| **Pooling all bins** | A +10 and a −10 can cancel to zero | Read bins separately |
| **Many bins** | One may be flagged by luck alone | Treat a lone, borderline flag as a lead to follow up |
| **A new kind of question** | A record on delivery dates may say little about a market crash | Trust the table only for questions like those logged |

On many bins: if 5 independent bins each had a 5% chance of being wrongly flagged, the chance of at least one flag would be $1 - 0.95^5 \approx 23\%$.

#### Calibration does not make a bet safe

A calibration table says nothing about stakes. Take a truly 90% bet where you stake everything, a win doubles your money and a loss leaves zero. After 10 rounds, you still have money with probability $0.9^{10} \approx 35\%$. Ruin takes the other 65%.

The *mean* across many players keeps growing because a few survivors become very rich. The *median* player ends with nothing. What happens on average across players is not what happens to one player over time.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: Build the verdicts  
> A forecaster's log summarizes as follows.
>
| Said | n | Hits |
| --- | --- | --- |
| 60% | 40 | 25 |
| 80% | 50 | 31 |
| 95% | 6 | 5 |
>
> For each bin, find the gap, judge the role of luck (use your function, or paths where practical) and give a verdict. Then say which single bin you would act on.

> [!check]- Answer & Why
>
| Said | Hit rate | Gap | Chance from luck | Verdict |
| --- | --- | --- | --- | --- |
| 60% | 62.5% | +2.5 | about 44% | Not enough evidence |
| 80% | 62% | −18 | about 0.25% | **Overconfident** |
| 95% | 83% | −12 | $1 - 0.95^6 \approx 26\%$ | Not enough evidence |
>
> Act on the **80% bin**. It has a large gap and enough cases that luck is a poor explanation. A practical response is to stop treating this forecaster's "80%" as 80% in decisions, and to keep logging.
>
> The single miss in the 95% bin looks dramatic, but a calibrated forecaster has at least one miss in 6 such claims about a quarter of the time.

> [!question] Problem 2: The board memo  
> A memo reads: "Our finance chief's 90% calls came true 18 of 20 times. She is proven calibrated. We should therefore put the entire cash reserve on her next 90% call, and keep doing so. Each win doubles the money and a loss takes all of it."
>
> Evaluate both claims. You may use this: a forecaster whose long-run hit rate is really 80% gets 18 or more out of 20 about 21% of the time.

> [!check]- Answer & Why  
> **"Proven calibrated" is not supported.** The gap is zero, which is *consistent with* 90%. It is also consistent with 80%, since an 80% forecaster produces a record this good about 1 time in 5. Twenty cases cannot separate the two well.
>
> **The all-in plan does not follow, even if she is calibrated.** One round has a positive expected value: each $1 returns $0.9 \times 2 = 1.80$ on average. Repeating it all-in is different, because one loss ends everything.
>
| Real hit rate | Chance of surviving 10 rounds |
| --- | --- |
| 90% | $0.9^{10} \approx 35\%$ |
| 80% | $0.8^{10} \approx 11\%$ |
>
> A better memo would keep part of the reserve out of the bet, ask whether her past calls resemble this one and whether they were linked, and keep extending the log.

---

### Retention Anchors

**Decision triggers**

- Someone quotes a hit rate: ask **"out of how many?"**
- Someone cites one or two surprises: ask **"how often would luck do that to a calibrated forecaster?"**
- A record is used to justify a large stake: ask **"what happens to us on a miss?"**

**Invariants**

- Gap = hit rate − average stated confidence.
- Negative gap points toward overconfidence, positive toward underconfidence, when all confidences are 50% or higher.
- The sign gives direction. The count and the gap together determine how strong the evidence is.

**Error traps**

| Trap | Correction |
| --- | --- |
| "Two misses at 90%, so she's miscalibrated." | In 10 claims, two or more misses happen about 26% of the time by luck. |
| "No flag, so he's calibrated." | A small bin can hide a real problem. |
| "Biggest gap, so strongest evidence." | A tiny bin can show a huge gap by chance. |
| "Calibrated, so bet big." | Calibration does not protect against ruin. |

## Reference Classes and Base Rates

## Reference Classes and Base Rates

### Advance Organizer

In your first calibration test, you compared how sure you felt (**confidence level**) with how often you were right (**hit rate**). The difference was your **calibration gap**. This unit tackles the next question: *where should a forecast's number come from in the first place?*

The tool you need is proportion, which is a part divided by its whole. "5 out of what?" matters as much as the 5.

The method is to look at how often similar cases turned out, and only then look at what is special about yours.

> [!question] Entry Prediction  
> A team must move a company's billing system to new software. The lead has a detailed task list and says, "I'm 90% sure we finish within 6 months."
>
> 1. Write down **your** probability that they finish within 6 months.
> 2. Which **one** extra fact would help you most?
>    - (A) A more detailed task list
>    - (B) How enthusiastic the team is
>    - (C) How long earlier, similar migrations took

> [!check]- Answer & Why  
> **(C).** A more detailed list mostly describes the problems the team has already thought of. Earlier projects also ran into problems nobody listed, and their finishing times include the effects.
>
> Detail and enthusiasm can raise confidence without raising accuracy. Keep your number, because you will compare it with the worked example below.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete cases

Suppose you find records of 20 billing migrations at firms of similar size (illustrative data).

| Outcome | Months taken | Count out of 20 |
| --- | --- | --- |
| Done within 6 months | 5, 5, 6, 6, 6 | 5 |
| 7 to 9 months | 7, 8, 8, 9, 9 | 5 |
| 10 to 12 months | 10, 10, 11, 12 | 4 |
| More than 12 months | 13, 14, 15, 18 | 4 |
| Abandoned | never finished | 2 |

Three terms describe what you just did:

- A **reference class** is the set of past cases you treat as similar to yours. Here it is these 20 migrations.
- A **base rate** is the share of that class in which the event happened. Here, 5 of 20 finished within 6 months, which is 25%.
- The **outside view** starts from that share. Its opposite, the **inside view**, builds a forecast only from the details of your own case, such as the task list.

#### Step 2: Worked example

**1. Make the question checkable.** "Is the new system handling all billing 6 months from the start date?"  
*Why:* without an event and a deadline, you cannot count which past cases succeeded.

**2. Count the base rate.**

$$
\text{base rate}=\frac{\text{cases where it happened}}{\text{all cases in the class}}=\frac{5}{20}=0.25
$$

*Why:* the 2 abandoned projects stay in the 20. Removing them would count only projects that survived.

**3. Look for a real difference.** Your team works on this full time. In the records:

| Staffing | Done within 6 months |
| --- | --- |
| Full time | 4 of 10 (40%) |
| Part time | 1 of 10 (10%) |

*Why:* an adjustment needs two answers of "yes". Does your case really have this feature? Do past cases show that the feature goes with different results?

**4. Adjust, with caution.** Move from 25% toward 40%, and settle on about **30%**.  
*Why:* with only 10 full-time cases, one project changes the rate by 10 points. This is small-sample noise. Stopping partway is a judgment, so record the range (25% to 40%) along with your number.

#### Step 3: Use the number in a decision

Management can book the shutdown of the old system for month 6. That saves $90k if the new system is ready and costs $60k if it is not.

```mermaid
flowchart LR
    D["Choose"] -->|Book shutdown| C(("Ready in 6 months?"))
    D -->|Stay flexible| Z["0"]
    C -->|"Yes, chance p"| W["Gain 90k"]
    C -->|"No, chance 1 - p"| L["Lose 60k"]
```

The expected value of booking, in thousands of dollars, is

$$
90p-60(1-p)=150p-60
$$

The break-even probability is $p=0.40$. At your forecast of 0.30, booking is worth $-15$, or a loss of $15k on average. At the lead's 0.90, it looks like a gain of $75k. The starting number changes the choice.

#### Step 4: The general rule

```mermaid
flowchart TD
    A["Write the event and deadline"] --> B["List 2 or 3 candidate reference classes"]
    B --> C["Count cases and successes in each"]
    C --> D["Pick a starting base rate and keep the range"]
    D --> E{"Does a real difference have evidence behind it?"}
    E -->|Yes| F["Adjust toward the subgroup rate"]
    E -->|No| G["Stay at the base rate"]
    F --> H["Check whether the decision flips within the range"]
    G --> H
```

**Invariant rule:** outside view first, then case-specific adjustments, each backed by evidence.

### First-Principles Mechanism & Misconceptions

#### Why this works

A plan is a list of branches someone managed to imagine. A record of past cases also contains the effects of branches nobody imagined: a key person leaving, bad data, a supplier delay. You don't have to name each one for it to be counted.

This connects to missing branches in decision trees. A base rate is a partial defence against them, though it cannot include something that never happened in the class.

#### Misconception 1: "This case is unique, so past frequencies don't apply"

> [!question] Predict  
> A team writing a new school curriculum expects to finish in 1.5 to 2.5 years. One member knows of similar teams. How much could their record differ from this estimate?

> [!check]- Refute and Repair  
> Daniel Kahneman reports this case from his own experience in *Thinking, Fast and Slow*. The colleague recalled that about 40% of similar teams never finished, and that those which did took 7 to 10 years. Kahneman's project took about 8 years.
>
> **Refute:** every past project was unique in its details. They still shared causes of delay.
>
> **Repair:** treat "we are different" as a claim to test. Name the difference, then show evidence that it changes results. A class needs members with similar causes at work, not identical members.

#### Misconception 2: "The first reference class I find is the right one"

Your billing project belongs to several classes at once.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 400" role="img" aria-labelledby="rc-title" font-family="sans-serif" font-size="14">  
<title id="rc-title">Three rival reference classes for one project (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="400" fill="`#ffffff`" />  
<text x="320" y="22" text-anchor="middle" font-weight="bold" fill="`#111111`">Three rival classes, one project (svg_diagram)</text>  
<circle cx="250" cy="170" r="130" fill="`#4c78a8`" fill-opacity="0.18" stroke="`#4c78a8`" stroke-width="2" />  
<circle cx="390" cy="170" r="130" fill="`#f58518`" fill-opacity="0.18" stroke="`#f58518`" stroke-width="2" />  
<circle cx="320" cy="270" r="110" fill="`#54a24b`" fill-opacity="0.18" stroke="`#54a24b`" stroke-width="2" />  
<g text-anchor="middle" fill="`#111111`">  
<text x="185" y="110">Similar billing</text>  
<text x="185" y="129">migrations</text>  
<text x="185" y="148" font-weight="bold">5/20 = 25%</text>  
<text x="455" y="110">All our software</text>  
<text x="455" y="129">projects</text>  
<text x="455" y="148" font-weight="bold">33/60 = 55%</text>  
<text x="320" y="325">This team's jobs</text>  
<text x="320" y="345" font-weight="bold">6/8 = 75%</text>  
<circle cx="320" cy="195" r="6" fill="`#111111`" />  
<text x="320" y="218">Your project</text>  
</g>  
</svg>

The billing class counts "done within 6 months". The other two count "met its own deadline". Compare classes with four questions:

| Question | Why it matters |
| --- | --- |
| Do the cases share the causes that drive the result? | Fixing a small report is unlike replacing billing. |
| Is the same event counted the same way? | A generous deadline is easy to meet. |
| Are there enough cases? | In 6 of 8, one case moves the rate 12.5 points. |
| Are failures and abandoned cases included? | Leaving them out inflates the rate. |

The billing class is the best starting point here. It matches the task and the event, although it knows less about your company.

With a break-even of 40%, the three rates of 25%, 55% and 75% do not agree on the decision. Say so in your memo. When sound classes disagree, the chance is **contested**, not known.

#### Boundary conditions

**No close class.** Widen it to cases with similar causes, report a wider range, and prefer choices you can reverse. If no defensible class exists, you are facing deep uncertainty.

**A changed world.** Old cases mislead if the tools, rules or process that drove their results have changed.

**Extreme cases.** Do not assume results cluster evenly around a typical value. Suppose 19 projects each overran by $10k and one by $810k. The mean is $50k and the median is $10k. Neither tells you that 1 in 20 overran by more than $500k. Report that share and the worst case, and remember that the next worst case may be larger.

**Ruin.** A base rate describes a group of cases. If 1 in 20 ventures ends in ruin and you stake everything 20 times in a row, with independent rounds, your chance of surviving is $0.95^{20}\approx0.36$. A small one-time risk is not a small repeated risk.

### Contrasting Cases

| Case | Reasoning offered | Verdict |
| --- | --- | --- |
| **Hiring:** still employed in 2 years? | 9 of 15 past hires into this role stayed, so start at 60%. | ✅ Clear event, relevant class, known count |
| **Renovation:** kitchen done by 1 June? | 6 of this contractor's 24 similar kitchens met a comparable schedule, so start at 25%. | ✅ Same kind of job and same event |
| **Non-example: plan only** | "The week-by-week plan fits, so 95%." | ❌ Inside view with no comparison |
| **Non-example: memorable stories** | "I can name 3 famous failed launches, so launches usually fail." | ❌ No denominator: 3 out of how many? |
| **Non-example: class too narrow** | "The one oak kitchen we did in spring was on time, so 100%." | ❌ One case is mostly noise |

> [!question] Faded Example: finish the forecast  
> A delivery company asks: "Will our new-city launch break even within 12 months?"
>
> - **Given:** 3 of 12 earlier launches did.
> - **Given:** the new city is densely populated. Among earlier launches, 2 of 4 dense cities broke even, against 1 of 8 other cities.
> - **Given:** success gains $500k and failure loses $200k. Not launching is worth 0.
>
> Find (1) the base rate, (2) a justified adjusted forecast and range, (3) the break-even probability, and (4) your advice.

> [!check]- Answer & Why
>
> 1. **Base rate:** $3/12=25\%$.
> 2. **Adjustment:** density applies to this city and goes with better results (50% against 12.5%). Only 4 dense cases exist, so move partway, perhaps to 35%, within a range of 25% to 50%.
> 3. **Break-even:** $500p-200(1-p)=0$ gives $p=2/7\approx29\%$.
> 4. **Advice:** at 35% the expected value is +$45k, but at 25\% it is −$25k. The decision flips within the range. If one dense launch had failed instead, the dense rate would be 1 of 4, the same as the overall rate. Look for more cases or test on a smaller scale before committing.

### Exit Check (Unassisted Production)

Answer each from memory. Before opening an answer, write your confidence from 50% to 100%. Afterwards, compare your average confidence with your hit rate. Four questions are too few to judge your calibration, so save the results with later ones.

> [!question] 1. Mechanism recall  
> Why should the base rate come before the details of the case?

> [!check]- Answer & Why  
> Past results include the effects of problems a plan may never list. Starting there anchors the forecast to what happened. Details then move it only as far as evidence supports. Starting with details invites a tidy story that raises confidence more than accuracy.

> [!question] 2. Discrimination  
> Which gives a usable starting point for "Will we launch by the fixed date?"
>
> - (a) "Our lead has done this and feels 80% sure."
> - (b) "7 of 28 fixed-date launches at firms like ours met the date."
> - (c) "Several big launches in the news slipped."

> [!check]- Answer & Why  
> **(b)**, with a base rate of 25%. It has a defined class, the same event and a denominator. (a) is a degree of belief without a comparison class. It may matter if the lead has a checked record of accurate forecasts. (c) has no total, and news favours dramatic cases.

> [!question] 3. Novel transfer  
> A city memo says: "Our top engineering firm makes us 85% sure the flood barrier will be done in 3 years. Cancel next year's temporary flood defences."
>
> Records show these on-time rates:
>
> - flood barriers nationally: 2 of 8
> - city projects over $10m: 14 of 40
> - this firm's jobs, mostly small road repairs: 24 of 30
>
> Cancelling saves $2m if the barrier is ready. If it is not, the expected cost is $18m. What do you advise?

> [!check]- Answer & Why  
> **Keep the temporary defences.** The rates are 25%, 35% and 80%. The first two are better starting points because the firm's small road repairs involve different causes of delay. The first has only 8 cases, so report roughly 25% to 35%.
>
> Cancelling is worth $2p-18(1-p)=20p-18$ million, so it breaks even at $p=90\%$. Even the memo's 85% gives −$1m. The advice holds across every class. A severe flood may also cause harm that an average hides.

> [!question] 4. Spiral link  
> A vendor says, "We have completed 9 migrations successfully, so yours is safe." What do you ask, and which branch may be missing from the tree?

> [!check]- Answer & Why  
> Ask, **"9 out of how many attempts?"** Nine of 10 is 90%, while 9 of 30 is 30%. Also ask what counted as success. The missing branch may be "abandoned partway" or "finished but failed in use". Both belong in the denominator, and any that can happen to you belong in your decision tree.

### Retention Anchors

**Primitives**

- **Reference class:** the past cases you compare yours with.
- **Base rate:** cases where the event happened, divided by all cases in the class.
- **Outside view:** start from the base rate, then adjust for your case.

**Causal edges**

- Past results → include problems your plan may not list.
- Different class → different base rate → possibly a different decision.
- Smaller class → noisier rate → more caution in using it.
- Evidence of a real difference → adjustment away from the base rate.

**Refuted misconceptions**

- "My case is unique." Unique details can coexist with shared causes.
- "The first class will do." Compare rival classes and check whether the choice changes.
- "More detail and confidence mean more accuracy." Only checking forecasts against results shows accuracy.
- "The average describes the risk." Check extreme cases, ruin and repeated exposure separately.

## Scoring Forecasts with the Brier Score

## Scoring Forecasts with the Brier Score

### Advance Organizer

You are in Chapter 3, on testing your own confidence. Three tools carry over:

- A **calibration table** groups your forecasts by stated confidence and compares each group with its hit rate.
- A **base rate** is how often something happens in a reference class of similar cases.
- **Expected value from repeated plays** is the average result per play that you approach over many plays.

A calibration table leaves a gap. It can show that your numbers match reality, but it gives no single score, and it cannot tell an informative forecaster from one who repeats the same safe number. This unit closes that gap.

> [!question] Entry Prediction  
> You believe there is a 0.7 chance that a river will pass its alert level this week. Your penalty will be the **square** of the gap between your reported number and what happens (1 if it passes, 0 if it does not). Smaller is better.
>
> To get the smallest expected penalty, should you report 0.5, 0.7 or 1.0? Would your answer change if the penalty were the plain gap, not squared? Write down both answers.

> [!check]- Answer & Why  
> With the squared gap, report **0.7**. With the plain gap, report **1.0**, even though you do not believe the event is certain. The shape of the penalty decides whether exaggerating pays. The next section shows why.

### Concrete-to-Abstract Model

#### The concrete case

A disaster officer writes "0.7" in a memo. At the end of the week the river either passes the alert level or it does not, so the forecast is resolvable.

The **penalty** for one forecast is $(r - o)^2$, where $r$ is the reported probability and $o$ is the outcome: 1 for yes, 0 for no. If she reports 0.7 and the river passes, the penalty is $(0.7-1)^2 = 0.09$. If it does not pass, the penalty is $(0.7-0)^2 = 0.49$.

The **Brier score** is the mean of these penalties over many resolved forecasts. It runs from 0 (certain and always right) to 1 (certain and always wrong). Reporting 0.5 every time scores exactly 0.25. Brier's original 1950 version ranges from 0 to 2, so check which version a report uses. [wikipedia](https://www.wikipedia.com/wiki/Brier_score)

#### The structure

Before the week resolves, choosing what to report is a decision followed by a chance event.

```mermaid
flowchart LR
    D["Choose report r"] --> C(("River passes<br/>alert level?"))
    C -->|"yes: belief p = 0.7"| Y["penalty (r − 1)²"]
    C -->|"no: 1 − p = 0.3"| N["penalty r²"]
    Y -.->|"fold back"| E["Expected penalty"]
    N -.->|"fold back"| E
```

Here $p$ is what you believe and $r$ is what you say. They are separate numbers, and you control only $r$. Folding back the tree gives

$$
\text{expected penalty} = p(1-r)^2 + (1-p)r^2
$$

#### Tabulate it in code

```python
def expected_penalty(belief, report):
    penalty_if_yes = (report - 1) ** 2
    penalty_if_no = (report - 0) ** 2
    return belief * penalty_if_yes + (1 - belief) * penalty_if_no

belief = 0.7
results = []
for step in range(11):              # step goes 0, 1, ..., 10
    report = step / 10
    penalty = expected_penalty(belief, report)
    results.append((penalty, report))
    print(f"{report:.1f}  {penalty:.2f}")

best_penalty, best_report = min(results)  # pair with the smallest penalty
print("best report:", best_report)
```

The output should be as follows. The last column, for the plain gap $p(1-r) + (1-p)r$, is added for comparison.

| Report $r$ | Squared gap | Plain gap |
| --- | --- | --- |
| 0.0 | 0.70 | 0.70 |
| 0.1 | 0.57 | 0.66 |
| 0.2 | 0.46 | 0.62 |
| 0.3 | 0.37 | 0.58 |
| 0.4 | 0.30 | 0.54 |
| 0.5 | 0.25 | 0.50 |
| 0.6 | 0.22 | 0.46 |
| **0.7** | **0.21** | 0.42 |
| 0.8 | 0.22 | 0.38 |
| 0.9 | 0.25 | 0.34 |
| 1.0 | 0.30 | **0.30** |

The squared penalty bottoms out at your belief. The plain gap keeps falling as you exaggerate.

#### The invariant

The table checks one belief. Rearranging the equation covers every belief.

1. Expand the brackets: $p - 2pr + pr^2 + r^2 - pr^2$
2. Cancel the $pr^2$ terms: $r^2 - 2pr + p$
3. Add and subtract $p^2$: $(r^2 - 2pr + p^2) + p - p^2$
4. Group:

$$
\text{expected penalty} = (r-p)^2 + p(1-p)
$$

The first part, $(r-p)^2$, is the **cost of saying something other than what you believe**. A square is never negative, and it is zero only when $r = p$. The second part, $p(1-p)$, comes from the event being uncertain, and no report can remove it.

A **proper scoring rule** is one where telling the truth is a best strategy in expectation. It is *strictly* proper when the truth is the only best report. The Brier score is strictly proper for yes/no outcomes. The plain gap is not proper. [arxiv](https://arxiv.org/pdf/1806.07144v1)[arxiv](https://arxiv.org/pdf/2504.01781)

"Honest" means reporting what you actually believe. It does not mean your belief is correct. If events like this really happen in a long-run proportion $q$, the same algebra shows that a report of $q$ would score best, so better beliefs still earn better scores.

### Worked → Faded Practice + Misconception Repair

#### Worked example: what does exaggerating cost?

The officer believes 0.7 but writes 1.0 to sound decisive.

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Penalty if yes | $(1.0-1)^2 = 0$ | Score each branch separately. |
| 2. Penalty if no | $(1.0-0)^2 = 1$ | A confident miss gets the maximum penalty. |
| 3. Fold back | $0.7 \times 0 + 0.3 \times 1 = 0.30$ | Weight each branch by her belief. |
| 4. Compare with honesty | $0.30 - 0.21 = 0.09$ | This equals $(1.0-0.7)^2$, as the invariant says. |
| 5. Repeat 100 times | $30$ versus $21$ expected total | Expected value per play adds up over repeated forecasts. |

#### Faded step

> [!question] Your turn  
> You believe there is a 0.2 chance that a key supplier will miss a deadline. A colleague says, "It probably won't happen, so just write 0."
>
> 1. The penalty if the deadline is missed and you wrote 0.2 is $(0.2-1)^2 = 0.64$. Find the other branch and fold back.
> 2. Find the expected penalty for writing 0.
> 3. Check the difference against $(r-p)^2$.

> [!check]- Answer & Why
>
> 1. The other branch is $0.2^2 = 0.04$. Fold back: $0.2 \times 0.64 + 0.8 \times 0.04 = 0.16$.
> 2. $0.2 \times 1 + 0.8 \times 0 = 0.20$.
> 3. $0.20 - 0.16 = 0.04 = (0-0.2)^2$.
>
> **Why:** writing 0 wins slightly on the 80% branch (0 instead of 0.04) but loses far more on the 20% branch (1 instead of 0.64). Rounding "unlikely" down to "impossible" costs you on average.

#### Misconception repair: "Quoting the base rate is skilled, because it is calibrated"

Over 100 weeks, the river passed the alert level in 30, a base rate of 0.3. Compare three forecasters.

| Forecaster | What they said | What happened | Brier score |
| --- | --- | --- | --- |
| Base-rate quoter | 0.3 all 100 weeks | 30 of 100 | 0.21 |
| Discriminator | 0.6 on 40 weeks; 0.1 on 60 weeks | 24 of 40; 6 of 60 | 0.15 |
| Overconfident | 1.0 on the same 40; 0.0 on the same 60 | 24 of 40; 6 of 60 | 0.22 |

The first two are **both perfectly calibrated**: every stated number matches its hit rate. Yet the discriminator scores much better, because her numbers separate risky weeks from quiet ones. The quoter's numbers separate nothing.

**Skill beyond the base rate** is how much you improve on always quoting the base rate. The usual measure is the Brier skill score: [wikipedia](https://www.wikipedia.com/wiki/Brier_score)

$$
\text{skill} = 1 - \frac{\text{your Brier score}}{\text{base-rate Brier score}}
$$

A value of 1 is perfect, 0 is no better than the base rate, and below 0 is worse than the baseline. [wikipedia](https://www.wikipedia.com/wiki/Brier_score)

- Base-rate quoter: $1 - 0.21/0.21 = 0$
- Discriminator: $1 - 0.15/0.21 \approx 0.29$
- Overconfident: $1 - 0.22/0.21 \approx -0.05$

The third row also breaks the idea that **confidence tracks accuracy**. The overconfident forecaster tells risky weeks from quiet ones exactly as well as the discriminator does, but claims certainty. The result is worse than saying 0.3 every week.

Quoting the base rate is still a sensible starting point when you know nothing about the particular case. It is the outside view. It just earns no credit for case-specific judgment.

> [!question] Quick check  
> An event has a base rate of 0.02. A memo boasts of a Brier score of 0.0196. Is that impressive?

> [!check]- Answer & Why  
> No, not by itself. Always saying 0.02 gives an expected score of $0.02 \times 0.98 = 0.0196$. **Why:** rare events make low scores easy to get, so a raw Brier score means little without the base-rate score beside it.

### Exit Check (Production & Transfer)

> [!question] Explain and apply  
> A procurement memo praises Analyst A: "Every time she said 20%, delays happened 20% of the time." She said 0.2 for all 50 contracts, and 10 were delayed.
>
> Analyst B forecast the same 50 contracts:
>
> - 0.7 on 10 contracts, of which 7 were delayed
> - 0.1 on 30 contracts, of which 3 were delayed
> - 0.0 on 10 contracts, of which none were delayed
>
> 1. Find both Brier scores and B's skill over the base rate.
> 2. The memo proposes paying bonuses using the plain gap instead. What would an analyst who believes 0.2 be tempted to report, and why?
> 3. In two sentences, explain why squaring the gap removes that temptation.

> [!check]- Answer & Why  
> **1.** A: $(10 \times 0.64 + 40 \times 0.04)/50 = 8.0/50 = 0.16$.
>
> B's total penalty by group:
>
> - 0.7 group: $7 \times 0.09 + 3 \times 0.49 = 2.10$
> - 0.1 group: $3 \times 0.81 + 27 \times 0.01 = 2.70$
> - 0.0 group: $0$
>
> B's score is $4.80/50 = 0.096$, and her skill is $1 - 0.096/0.16 = 0.40$.
>
> **Why:** A is calibrated but has zero skill over the base rate. B is also calibrated and identifies which contracts carry more risk.
>
> **2.** Report **0**. The expected plain gap is $0.2(1-r) + 0.8r = 0.2 + 0.6r$, which is smallest at $r = 0$. Honesty costs 0.32 and reporting 0 costs 0.20. **Why:** every step toward 0 gains on the likelier branch at the same rate it loses on the other, so the likelier branch always wins.
>
> **3.** With squaring, the penalty grows faster the further you are from the outcome, so pushing toward an extreme eventually adds more risk on one branch than it saves on the other. The balance point is exactly your belief, because expected penalty equals $(r-p)^2 + p(1-p)$.

### Retention Anchors

**Core primitives**

- Penalty for one forecast: $(r-o)^2$. Brier score: the mean penalty. Lower is better.
- Proper scoring rule: honest reporting is a best strategy in expectation.
- Skill: improvement over the base-rate score.

**Causal edges**

- Squared penalty → expected penalty is $(r-p)^2 + p(1-p)$ → any misreport adds cost.
- Same base-rate number every time → can be calibrated → zero skill.
- Overconfidence → large penalties on misses → useful information can score worse than none.

**Boundary conditions**

- The honesty guarantee is about **expected** penalty. A lucky exaggeration can still win on one week.
- It assumes the score is what you care about. A reward for something else, such as sounding decisive or avoiding blame, can still pull reports away from belief.
- Compare forecasters on the **same questions**, with enough of them to limit small-sample noise.
- Fix the base rate before outcomes are known where you can. Turning a score into a skill score can lose propriety, so reward forecasters on the Brier score itself and use skill to interpret results. [stormrisk.github.io](https://stormrisk.github.io/2008/jolliffe.pdf)

**Sources** (the 1950 paper, G. W. Brier, "Verification of forecasts expressed in terms of probability," was not opened for this unit)

- [Waghmare and Ziegel, review of proper scoring rules](https://arxiv.org/pdf/2504.01781)
- [Gneiting and Raftery, strictly proper scoring rules (2004 technical report, later published in 2007)](https://apps.dtic.mil/sti/pdfs/ADA459827.pdf)
- [Brier score overview, Wikipedia](https://www.wikipedia.com/wiki/Brier_score)
- [Jolliffe, 2008 paper on Brier skill scores](https://stormrisk.github.io/2008/jolliffe.pdf)

## Breaking Down and Combining Forecasts

## Breaking Down and Combining Forecasts

### Advance Organizer

**Where you are:** This is Unit 21 of 47, in the calibration chapter. You can already check past forecasts. This unit helps you build a better one before the result is known.

**What you need first:**

- **Paths:** In a tree, you multiply the chances along one path, then add the separate paths that lead to the same result.
- **Base rate:** The share of similar past cases (the reference class) in which the event happened is your starting point, before case-specific adjustment.
- **Brier score:** It is (forecast − outcome)², where the outcome is 1 if the event happened and 0 if not, and lower is better.

**The problem this solves:** A *headline forecast* is one number or phrase for a big result, such as "we'll very likely open on time." It can hide many things that all have to go right.

**The progression:** split the forecast, then join the pieces correctly, then combine different people's answers. All names, projects and numbers here are invented for teaching.

> [!question] Entry Prediction  
> A café can open on 1 June only if five things all happen: permit, renovation, equipment delivery, hiring and inspection. You judge each step 80% likely, supposing the earlier steps have succeeded.
>
> What is the chance of opening on time: about **80%**, **60%**, **33%** or **10%**? Commit to one and write down why.

> [!check]- Answer & Why  
> **About 33%.** Each step removes 20% of the cases *still remaining*. The losses pile up, so the chance of getting through all five is much lower than the chance of getting through any one.

### Concrete-to-Abstract Model

#### Step 1: Count the cafés

Picture 3,125 café openings just like this one. That number is chosen only because it keeps every count whole.

```mermaid
flowchart TD
    A["3,125 planned openings"] -->|"80% pass"| B["2,500 have permit"]
    B -->|"80% pass"| C["2,000 also renovated"]
    C -->|"80% pass"| D["1,600 also equipped"]
    D -->|"80% pass"| E["1,280 also staffed"]
    E -->|"80% pass"| F["1,024 open on time"]
    A -->|"625 fail"| X["2,101 miss the date"]
    B -->|"500 fail"| X
    C -->|"400 fail"| X
    D -->|"320 fail"| X
    E -->|"256 fail"| X
```

Only one path reaches "open on time," and it passes every step:

$$
0.8 \times 0.8 \times 0.8 \times 0.8 \times 0.8 = 0.8^5 \approx 0.33
$$

The count agrees: $1{,}024 / 3{,}125 \approx 0.33$.

#### Step 2: Name what you did

**Decomposition into linked steps** means replacing one big question with smaller questions that follow from one another. "Will we open?" becomes "Will we get the permit?", then "With the permit, will renovation finish?", and so on.

A **chain of required conditions** is a set of steps where *every* step must happen. If one fails, the whole result fails. For such a chain:

$$
\text{chance of whole} = s_1 \times s_2 \times \cdots \times s_n
$$

Here $s_1$ is the chance of the first step. Each later $s$ is the chance of that step **supposing all earlier steps succeeded**, just like the number on a later branch of a tree.

**The rule that always holds:** the whole chain can never be more likely than its least likely step. Adding a required step can leave the chance unchanged (if the step is certain) or lower it. It can never raise it.

#### Step 3: Watch for steps that depend on each other

Suppose a permit is 80% likely and renovation, judged by itself, is also 80% likely.

| How the two steps are linked | Chance both happen |
| --- | --- |
| Independent: the permit tells you nothing about renovation | $0.8 \times 0.8 = 0.64$ |
| Fully tied: renovation succeeds whenever the permit does | $0.8 \times 1 = 0.80$ |

The multiplication rule works in both rows. What changes is the second number. So always ask: "Now that the earlier step has worked, what is the chance of this one?"

> [!question] Checkpoint 1  
> A plan has three required steps with chances 0.9, 0.5 and 0.9, each judged on its own branch. Without calculating, what is the highest the whole could be? Then calculate it.

> [!check]- Answer & Why  
> It cannot exceed **0.5**, because only half of the cases that reach the middle step get past it. The exact value is $0.9 \times 0.5 \times 0.9 = 0.405$. The other two steps lower it further, even though both are very likely.

#### Step 4: Combine separate forecasts

Now Ana and Ben each forecast "The café opens by 1 June." Each works alone and writes a number before seeing the other's. Ana says 0.30 and Ben says 0.70.

**Averaging independent forecasts** means taking the mean of numbers that were produced separately, for the same resolvable question:

$$
\text{combined} = \frac{0.30 + 0.70}{2} = 0.50
$$

Here "independent" means that neither forecaster copied or was steered by the other. Score both possible results:

| Result | Ana's Brier | Ben's Brier | Mean of their scores | Brier of the 0.50 average |
| --- | --- | --- | --- | --- |
| Opens (1) | 0.49 | 0.09 | 0.29 | **0.25** |
| Does not open (0) | 0.09 | 0.49 | 0.29 | **0.25** |

The averaged forecast scores better than the two forecasters do on average, whichever way it turns out. With Brier scoring, **an average forecast never scores worse than the mean of the individual scores**. If everyone gives the same number, there is no gain.

It does **not** promise to beat the best person. In each row, one forecaster did better than the average. Before the result, though, you may not know which one that will be.

> [!question] Checkpoint 2  
> Ben saw Ana's worksheet and copied her 0.30. What does averaging their numbers gain you?

> [!check]- Answer & Why  
> **Nothing.** The average is still 0.30. You have two names but only one piece of work. Any mistake in Ana's reasoning passes straight into the average. The same problem can arise when two people rely on the same faulty source: averaging cannot remove an error that both share.

### Worked → Faded Practice + Misconception Repair

#### Worked example: the app launch

A team says, "We are 75% confident our delivery app will launch by 1 March."

A marketing booking costs $40,000. It returns $70,000 if the launch is on time and nothing otherwise. Should the team book?

**1. Split the forecast.** A launch requires payment approval, then app store approval, then at least 20 restaurants signed up. *Why:* each can be checked separately.

**2. Judge each step on its branch,** using similar past cases where available. Payment approval is 0.9. Store approval, supposing payment is approved, is 0.8.

**3. Look for other routes.** The sales team has a 0.6 chance of signing 20 restaurants. If it falls short, a partner company has a 0.25 chance of closing the gap. *Why:* a backup route means that one failure does not end the plan.

```mermaid
flowchart LR
    S["Start"] -->|"0.9"| P["Payment approved"]
    S -->|"0.1"| N["Late"]
    P -->|"0.8"| A["App approved"]
    P -->|"0.2"| N
    A -->|"0.6 sales succeeds"| Y1["On time"]
    A -->|"0.4 sales falls short"| R["Try partner"]
    R -->|"0.25"| Y2["On time"]
    R -->|"0.75"| N
```

**4. Add the routes, then multiply the chain.**

$$
\text{restaurants} = 0.6 + (0.4 \times 0.25) = 0.7
$$

$$
\text{launch} = 0.9 \times 0.8 \times 0.7 = 0.504
$$

**5. Check against the outside view.** Say 9 of the team's 20 similar launches were on time, a base rate of 0.45. The chain's 0.50 is close to it. The headline's 0.75 is far above it and needs a specific reason.

**6. Make the decision.** The net payoff is +$30,000 if on time and −$40,000 if late. The break-even probability is $40{,}000 / 70{,}000 \approx 0.57$.

| Forecast used | Expected value of booking |
| --- | --- |
| Headline, 0.75 | **+$12,500** |
| Chain, 0.504 | **−$4,720** |

The decision flips. On the chain forecast, the team should not book yet, assuming it is choosing by expected value and that not booking pays $0.

#### Your turn: the bus lane

> [!question] Faded Step  
> A policy memo says a new bus lane is "very likely" to be running by December.
>
> - Council approves it: 0.9
> - Money is released, supposing approval: 0.8
> - A contractor is hired: the first round of bids succeeds with chance 0.7. If it fails, a second round succeeds in time with chance 0.5.
> - Construction finishes in time, supposing all of the above: 0.75
>
> The first two steps give $0.9 \times 0.8 = 0.72$.
>
> 1. Chance a contractor is hired = ______
> 2. Chance the lane is running by December = ______
> 3. Is "very likely" a fair description?

> [!check]- Answer & Why
>
> 1. $0.7 + (0.3 \times 0.5) = 0.85$. These are two separate routes to the same result, so you add them.
> 2. $0.72 \times 0.85 \times 0.75 = 0.459$, or about **46%**. All these stages are required, so you multiply.
> 3. **No.** On these inputs the lane is more likely to be late than on time. Every individual stage looks favorable, but the chain as a whole does not.

#### Misconception repair: "Likely steps make a likely plan"

This is false. Here every step is 90% likely on its branch:

| Required steps | Chance all succeed |
| --- | --- |
| 1 | 90% |
| 3 | about 73% |
| 5 | about 59% |
| 7 | about 48% |
| 10 | about 35% |

By seven steps, the plan is more likely to fail than succeed. **Confidence in each step is not confidence in the whole.** If a plan feels more convincing as its story gets more detailed, check how many of those details *must* come true.

Two cautions keep you from overcorrecting:

- **Do not invent extra doubt by slicing.** Splitting one step into ten does not change the world. The ten chances should multiply to a result you can defend for the original step. Giving each slice an automatic 90% would drag it down to about 35%.
- **Do not treat optional steps as required.** If there is a workaround, draw that route and add it.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Explain to a colleague why five required steps, each 80% likely, produce a plan that usually fails. Say why each later step must be judged supposing the earlier ones succeeded.

> [!check]- Answer & Why  
> Each step loses 20% of the cases that survived the earlier steps, leaving $0.8^5 \approx 33\%$. The other 67% failed somewhere along the way.
>
> A later step only matters in cases that reached it. Those cases may differ from cases in general. For example, an early success may show that the team is well organized, which would raise the chance of later successes.

> [!question] 2. Apply it to a new case  
> A memo says: "Our vaccination drive has four required stages, each 85% likely. We are therefore about 85% confident of hitting the August target." Treat the stages as independent.
>
> A second reviewer, working alone from records of similar drives, forecasts 0.42.
>
> a. What does the memo's own breakdown imply?  
> b. What is the average of that result and the reviewer's forecast?  
> c. Funding has a break-even probability of 0.60, and it loses money below that. What do you advise on expected value?  
> d. The target is later met. Compare the Brier score of your average with the mean of the two separate scores.  
> e. Suppose all four stages rely on the same truck fleet. Which assumption needs another look?

> [!check]- Answer & Why  
> **a.** $0.85^4 \approx 0.52$. The memo gave the chance of one stage as the chance of all four.
>
> **b.** $(0.52 + 0.42) / 2 = 0.47$.
>
> **c.** Do not fund on these estimates. Both forecasts, and their average, are below 0.60.
>
> **d.** The average scores $(0.47 - 1)^2 \approx 0.281$. The separate scores are about 0.230 and 0.336, with a mean of 0.283. The average beats that mean but not the 0.52 forecast. One result is also too little to show who forecasts better.
>
> **e.** Independence. A shared fleet can make the stages succeed or fail together. If success at one stage raises the chance of the next, multiplying four stand-alone 0.85s understates the whole. In the fully tied case it would be 0.85, which is above break-even. So the funding advice could change. Ask for each stage's chance supposing the earlier stages succeeded.

### Retention Anchors

**Core ideas**

- **Decompose:** turn one big question into linked, checkable ones.
- **Chain:** when every step is required, multiply the chances along the path.
- **Routes:** when there are separate ways to succeed, add their path chances.
- **Average:** combine forecasts that were made separately for the same question.

**Cause and effect**

- More uncertain required steps → a smaller chance that all succeed.
- A corrected chance → a different expected value → possibly a different decision.
- Separate forecasts that disagree → an average that scores better than their mean score.

**Limits**

- Later chances must reflect the success of earlier steps.
- A breakdown is only as good as its step estimates, and it can miss a step or a route.
- Compare the result with a base rate.
- Averaging does not remove shared mistakes or guarantee a win over the best forecaster.

**Next:** you will use counts to work out how many of a set of alarms are real.

## Chapter 3 Synthesis: Calibration: Testing Your Own Confidence

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    Q["Resolvable question: claim, deadline, judge"]
    RC["Reference class"] --> BR["Base rate: outside view"]
    Q --> RC
    Q --> DC["Decompose into chains and routes"]
    BR --> F["Probability written before the result"]
    DC --> F
    AV["Average of separate forecasts"] --> F
    F --> D["Decision"]
    RK["Stakes, ruin and repeated exposure"] --> D
    F --> O["Outcome resolves"]
    O --> CT["Calibration table: gap and count"]
    O --> BS["Brier score: mean penalty"]
    BR --> SK["Skill: improvement on base-rate score"]
    BS --> SK
    CT --> FB["Adjust how you forecast next time"]
    SK --> FB
    FB --> F
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first to ask | Use the second to ask | Failure mode |
| --- | --- | --- | --- |
| **Calibration table** vs **Brier score** | "Do my 70% claims come true about 70% of the time?" | "How large was my average penalty?" | Expecting one number to answer both questions |
| **Calibration** vs **skill** | "Do my numbers match frequencies?" | "Did I beat always saying the base rate?" | Praising a forecaster who repeats the base rate |
| **Gap sign** vs **strength of evidence** | "Which direction might I be off?" | "Could luck easily produce this, given the count?" | Treating a big gap in a tiny bin as proof |
| **Base rate** vs **decomposition** | "What happened in similar cases?" | "What must happen in this case?" | Trusting a detailed breakdown without an outside check |
| **Chain** vs **routes** | "Are all these steps required?" (multiply) | "Are these separate ways to succeed?" (add) | Adding required steps, or adding routes that overlap |
| **Chaining** vs **averaging** | "Are these parts of one path?" | "Are these separate answers to the same question?" | Multiplying two people's opinions together |
| **Expected penalty** vs **one result** | "Which report is best before I know the outcome?" | "What did this report score this time?" | Copying a lucky exaggeration |
| **Good forecast** vs **safe decision** | "Is the probability trustworthy?" | "Can I survive the bad outcome?" | Going all in because the record looks good |

### Interleaved Practice Set

> [!question] 1. The two dispatchers  
> Past records, checked beforehand, show that 20% of shipments arrive late. On the next 10 shipments, 2 are late.
>
> - **Ana** says "20% chance late" every time.
> - **Ben** says 70% for three shipments (2 of them turn out late) and 10% for the other seven (none are late).
>
> Ana's numbers match the overall late rate exactly. Is she the better forecaster? Compute both Brier scores and Ben's skill.

> [!check]- Answer & Why  
> **Ana:** two penalties of $0.64$ and eight of $0.04$ give $1.60/10 = 0.16$.
>
> **Ben:** two penalties of $0.09$, one of $0.49$ and seven of $0.01$ give $0.74/10 = 0.074$.
>
> **Ben's skill:** $1 - 0.074/0.16 \approx 0.54$.
>
> Ben did better on these shipments. Ana was calibrated here, but she could not tell risky shipments from safe ones, so her skill is zero. Ten shipments is still a short record, so treat Ben's lead as a clue.

> [!question] 2. "We're 90% sure"  
> A team is 90% sure its street fair will open on time. You learn:
>
> - It needs a permit (80%), then vendors given the permit (90%), then a stage given both (75%).
> - Of 25 similar past fairs, 10 opened on time.
> - On 20 earlier "90%" claims about event deadlines, the team was right 12 times.
>
> What would you tell them?

> [!check]- Answer & Why
>
> - **Chain:** $0.8 \times 0.9 \times 0.75 = 0.54$.
> - **Base rate:** $10/25 = 40\%$.
> - **Record:** the hit rate is 60%, so the gap is $60 - 90 = -30$ points. A calibrated forecaster would expect about 2 misses in 20. Getting 8 or more by luck has roughly a 0.04% chance, if the claims are independent.
>
> The 90% is not credible. Start at 40% and move toward 54% only as far as there is real evidence that this fair differs from the past ones. Also check whether the breakdown left out a required step, such as weather or funding.

> [!question] 3. Split opinions  
> Two analysts, working separately, give 90% and 50% for the same event. Your colleague says, "Averaging is pointless. One of them is better, and the average just waters that one down." Test this for both possible outcomes.

> [!check]- Answer & Why  
> The average is 70%.
>
| Outcome | Penalty at 0.9 | Penalty at 0.5 | Mean of the two | Penalty of average |
| --- | --- | --- | --- | --- |
| Happens | 0.01 | 0.25 | 0.13 | **0.09** |
| Does not happen | 0.81 | 0.25 | 0.53 | **0.49** |
>
> Your colleague is partly right: the average scores worse than whichever analyst turns out closer. But you don't know in advance who that will be, and the average beats their mean penalty either way. If you have a long, comparable record showing one is much better, giving that analyst more weight can be reasonable. Averaging cannot fix a mistake they share.

> [!question] 4. The bold reporter  
> You believe an event has a 60% chance. Your manager praises people who "sound certain," and you are also scored with the Brier score. Should you report 100%?

> [!check]- Answer & Why  
> Expected penalty if you report 60%: $0.6(0.16) + 0.4(0.36) = 0.24$.
>
> Expected penalty if you report 100%: $0.6(0) + 0.4(1) = 0.40$.
>
> For the score, report 60%. Saying 100% will look better 60% of the time, but its misses are costly. The manager's praise is a separate reward that can pull reports away from belief. It also damages the decision, because others may act as if failure were impossible.

### Novel Transfer Challenge

> [!question] The beekeeper's season  
> A beekeeper can move all 40 hives to a distant orchard for a pollination contract.
>
> - A warm spring has a 60% chance, and then the bloom fits the contract dates with a 90% chance. Otherwise the spring is cold, and the bloom fits with a 50% chance.
> - The hives must also arrive healthy: 90%, whatever the weather.
> - Separately, a pesticide spray could wipe out the moved hives: 5% per season.
> - With no spray, success earns €8,000 and failure loses €2,000.
> - With a spray, she loses €40,000, which would end her business.
>
> She says: "I got 9 of my last 10 '90%' honey forecasts right, and the average payoff is positive. Move everything."
>
> Find the chance of contract success without a spray and the expected value of moving all hives. Then judge her argument, including what happens if she does this for 10 seasons.

> [!check]- Answer & Why  
> **Routes, then chain**
>
> - Bloom fits: $0.6(0.9) + 0.4(0.5) = 0.74$.
> - Bloom fits and hives are healthy: $0.74 \times 0.9 = 0.666$.
>
> **Expected value**
>
> - With no spray: $0.666(8000) - 0.334(2000) = 4660$.
> - Overall: $0.95(4660) - 0.05(40000) = $ **€2,427**.
>
> **Her record**
>
> Nine of 10 raises no flag, but the sample is small. It concerns honey, so it may not carry over to bloom timing or spraying. Ask where the 5% comes from and which reference class supports it.
>
> **Ruin and repetition**
>
> A positive average does not protect her from a loss that ends the business. If the 5% risk is independent each season and she keeps moving all hives, the chance of at least one spray over 10 seasons is $1 - 0.95^{10} \approx 40\%$.
>
> **A better option to examine**
>
> Suppose moving 20 hives halves every gain and loss, and losing those 20 is survivable. The expected value is then about €1,214. She gives up about half the expected gain to avoid ruin from this hazard. The chance of a spray stays at 5%, but its consequence changes. She could also look for ways to lower that chance, such as a written spray-notice agreement with the orchard.


# Bayesian Updating from Counts

## Among the Alarms, How Many Are Real?

## Among the Alarms, How Many Are Real?

### Advance Organizer

**Where you are:** Chapter 4 of 9, *Bayesian Updating from Counts*. This unit shows how to revise a chance after a warning arrives, using only counting.

**What you bring:**

- **Multiplying along paths, adding across them:** multiply the shares along one route through a tree, then add the routes that end in the result you care about.
- **Reference classes and base rates:** the base rate is how common something is in a suitable comparison group, before you look at the details of one case.
- **Out of how many?** Every percentage is a share of *some particular group*. This unit turns on which group that is.

**The problem this solves:** A test comes back positive, a fraud screen flags a payment, or a risk memo reports a warning sign. An **alarm** here means any such signal. You need to know how often an alarm like this one turns out to be real.

> [!question] Entry Prediction  
> A bank screens transfers for fraud (numbers made up for illustration):
>
> - 2% of transfers are fraudulent.
> - The screen flags 90% of fraudulent transfers.
> - It also wrongly flags 5% of honest transfers.
>
> A transfer has just been flagged. Is the chance that it is fraud closest to **95%, 90%, 27% or 2%**? Commit to one, and say what drove your choice.

> [!check]- Answer & Why  
> **About 27%.** The 90% describes what happens to *fraudulent* transfers. You were asked about *flagged* transfers, which is a different group. Honest transfers are so numerous that even a small share of them produces more flags than the fraud does.
>
> If you chose 90% or 95%, you answered with a number about how the screen behaves. If you chose 2%, you ignored that the flag is informative: it raised the chance from 2% to about 27%.

### Concrete-to-Abstract Model

#### Concrete: a sieve

Picture a large heap of tawny pebbles hiding a few gold flakes. You shake it through a sieve that holds on to nearly every flake and lets most pebbles fall through. What stays in the sieve is still mostly pebbles, because there were so many pebbles to begin with.

<!-- tapestry-visual:start id=ch04.it01.v1 -->
![A sieve filters a large heap of pebbles containing a few gold flakes. It retains nearly all the flakes plus a larger number of pebbles, while one flake slips through with the fallen pebbles.](Attachments/ch04_it01_v1.jpg)
*The sieve keeps the gold, yet most of what it holds is pebbles.*
<!-- tapestry-visual:end id=ch04.it01.v1 -->

**How the picture maps:** the heap is all cases, gold flakes are real problems, pebbles are everything else, whatever stays in the sieve is the set of alarms, and the flake that slips through is a missed problem.

**Where it breaks:** in a real sieve you can look inside and pick out the gold. Real and false alarms arrive looking the same, so telling them apart takes a further check.

#### Representational: push 1,000 transfers through the tree

```mermaid
flowchart TD
    A["1,000 transfers"] -->|"2% fraud"| F["20 fraud"]
    A -->|"98% honest"| H["980 honest"]
    F -->|"90% flagged"| TP["18 real alarms"]
    F -->|"10% not flagged"| FN["2 missed"]
    H -->|"5% flagged"| FP["49 false alarms"]
    H -->|"95% not flagged"| TN["931 correctly passed"]
    TP --> ALL["67 alarms in total"]
    FP --> ALL
```

The same four end counts fit in a table:

|  | Flagged | Not flagged | Row total |
| --- | --- | --- | --- |
| **Fraud** | 18 | 2 | 20 |
| **Honest** | 49 | 931 | 980 |
| **Column total** | 67 | 933 | 1,000 |

- **Across the Fraud row:** of 20 frauds, 18 are flagged, which is $18/20 = 90\%$.
- **Down the Flagged column:** of 67 flags, 18 are fraud, which is $18/67 \approx 27\%$.

Both fractions have 18 on top. They differ only in the group on the bottom.

#### Abstract: naming the parts

A **conditional probability** is the chance of something *within the group where something else is true*. It is written $P(A \mid B)$ and read "the chance of A, given B". In counts:

$$
P(A \mid B) = \frac{\text{cases with both A and B}}{\text{all cases with B}}
$$

The part after the bar tells you which group goes on the bottom.

| Name | Written as | Plain meaning | Here |
| --- | --- | --- | --- |
| **Detection rate** | $P(\text{alarm} \mid \text{problem})$ | Share of real problems that get flagged | $18/20 = 90\%$ |
| **False-alarm rate** | $P(\text{alarm} \mid \text{no problem})$ | Share of non-problems that get flagged | $49/980 = 5\%$ |
| **The reversed question** | $P(\text{problem} \mid \text{alarm})$ | Share of alarms that are real | $18/67 \approx 27\%$ |

**Reversing the condition** means swapping the two sides of the bar. It changes the group you are counting within, so it generally changes the answer.

The invariant, which holds for any alarm:

$$
\text{share of alarms that are real} = \frac{\text{real alarms}}{\text{real alarms} + \text{false alarms}}
$$

#### Why the base rate matters so much

Keep the same screen (90% detection, 5% false alarms) and change only how common fraud is:

| Base rate | Real alarms per 1,000 | False alarms per 1,000 | Share of alarms that are real |
| --- | --- | --- | --- |
| 2% | 18 | 49 | 27% |
| 10% | 90 | 45 | 67% |
| 20% | 180 | 40 | 82% |
| 50% | 450 | 25 | 95% |

The screen never changed. The **mix of cases fed into it** did. A rare problem leaves few cases that can produce real alarms and many that can produce false ones.

### Worked → Faded Practice + Misconception Repair

#### Worked example: the supplier memo

A memo says: *"Our warning model flagged 80% of the suppliers that later failed. This supplier is flagged, so it is very probably going under. Switch now."*

You find that 5% of comparable suppliers fail within a year, and that the model also flags 10% of suppliers that survive.

| Step | Working | Why this step |
| --- | --- | --- |
| 1. State the question | $P(\text{fail} \mid \text{flag})$ | The memo gives $P(\text{flag} \mid \text{fail})$, which is the reverse. |
| 2. Split 1,000 by base rate | 50 fail, 950 survive | This fixes the size of each group before the model speaks. |
| 3. Apply each rate to its own group | $80\% \times 50 = 40$ real flags; $10\% \times 950 = 95$ false flags | Each rate is a share of one group only. |
| 4. Collect every flag | $40 + 95 = 135$ | You know a flag occurred, so flagged suppliers are now your whole group. |
| 5. Divide | $40/135 \approx 30\%$ | Real flags out of all flags. |

The memo's "very probably" is wrong: about 7 in 10 flagged suppliers survive.

**Now the decision.** Suppose switching costs $30,000, and a failure while you still depend on the supplier costs $200,000, which switching avoids entirely. The break-even probability is $30{,}000 / 200{,}000 = 15\%$.

- **Flagged supplier:** staying has an expected loss of $(40/135) \times 200{,}000 \approx 59{,}000$ dollars, more than the cost of switching. **Switch.**
- **Unflagged supplier:** 10 failures among 865 unflagged suppliers is about 1.2%, an expected loss of about $2,300. **Stay.**

The memo's action survives, but its stated reason does not. A 30% chance can justify acting without being anywhere near certain.

#### Faded example: the weld scanner

A scanner checks welds. 4% of welds are cracked. The scanner flags 95% of cracked welds and 10% of sound welds.

> [!question] Finish the tree  
> Steps 1 and 2 are done: you want $P(\text{cracked} \mid \text{flag})$, and 1,000 welds split into **40 cracked** and **960 sound**.
>
> 3. How many real flags and how many false flags?
> 4. How many flags in total?
> 5. What share of flagged welds are cracked?
> 6. A manager says, "The scanner is 95% right, so scrap whatever it flags." What is wrong with that reason?

> [!check]- Answer & Why  
> 3. Real flags: $95\% \times 40 = 38$. False flags: $10\% \times 960 = 96$. Each rate applies only to its own group.  
> 4. $38 + 96 = 134$. Every flag counts, whatever caused it.  
> 5. $38/134 \approx 28\%$.  
> 6. The 95% is a share of *cracked* welds. Among *flagged* welds, about 72 in 100 are sound. Scrapping might still be the better choice if a missed crack were disastrous and welds were cheap, but that needs a comparison of expected values, using 28% and not 95%.

#### Misconception repair: "the two directions are the same"

The tempting claim is $P(\text{alarm} \mid \text{problem}) = P(\text{problem} \mid \text{alarm})$.

An everyday case shows the flaw. Nearly every dog has four legs, but most four-legged animals are not dogs. $P(\text{four legs} \mid \text{dog})$ is high while $P(\text{dog} \mid \text{four legs})$ is low.

Three related traps come from the same slip:

- **"A 5% false-alarm rate means 5% of alarms are false."** It means 5% of *honest transfers* are flagged. Among the alarms, $49/67 \approx 73\%$ are false.
- **"The screen is accurate, so trust the flag."** It makes the right call on $(18 + 931)/1{,}000 \approx 95\%$ of transfers, yet a flag is right only 27% of the time. A "screen" that never flags anything would be right 98% of the time and catch nothing.
- **"I feel 90% sure, so I am probably right about 90% of the time."** If you say "90% sure it is fraud" at every flag and the figures above hold, your hit rate will be about 27%. That is a calibration gap of 63 percentage points.

The two directions are equal only when the **number of false alarms equals the number of misses**, because then both fractions have the same bottom. In the bank table those counts are 49 and 2.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A colleague says: "This detector catches 99% of problems and has only a 1% false-alarm rate, so a flag is 99% reliable." In your own words, explain how this can be badly wrong. Support it with counts where the problem affects 1 case in 1,000.

> [!check]- Answer & Why  
> The 99% is measured within problem cases. Reliability of a flag is measured within flagged cases, which also include false alarms from the much larger problem-free group.
>
> Take 100,000 cases: 100 have the problem and 99 are flagged. Of the 99,900 without it, 999 are flagged. A flag is real in $99/(99 + 999) \approx 9\%$ of cases.
>
> A complete explanation names both the **change of group** and the **rarity** that makes the false alarms outnumber the real ones.

> [!question] 2. Apply it somewhere new  
> An investment memo says: "70% of big-winner startups had a repeat founder, so a startup with a repeat founder is a strong bet." Suppose 2% of comparable startups become big winners, and 30% of the others also have repeat founders.
>
> (a) What share of repeat-founder startups become big winners?  
> (b) You would stake $100,000. A winner returns $3,000,000 in total and anything else returns nothing. Does the expected value favor the bet?

> [!check]- Answer & Why  
> **(a)** The "alarm" is *repeat founder*, and the 70% is $P(\text{repeat founder} \mid \text{winner})$. You need the reverse. Of 1,000 startups, 20 are winners and 14 of those have repeat founders. Of the other 980, 294 have repeat founders. So $14/(14 + 294) = 14/308 \approx 4.5\%$.
>
> **(b)** Expected value is $(14/308) \times 3{,}000{,}000 - 100{,}000 \approx 36{,}000$ dollars, so it is positive. The break-even probability is $100{,}000/3{,}000{,}000 \approx 3.3\%$.
>
> The repeat founder is informative, since it lifts the chance from 2% to about 4.5%. But about 21 in 22 such bets still lose the whole stake, so a positive expected value does not make it safe to stake money whose loss would ruin you.

### Retention Anchors

**Core primitives**

- **Conditional probability $P(A \mid B)$:** the share of B cases that also have A.
- **Detection rate:** flagged share of real problems.
- **False-alarm rate:** flagged share of non-problems.
- **Reversing the condition:** swapping which group goes on the bottom.

**Procedure:** take 1,000 cases (or more, if the problem is very rare), split by base rate, apply each rate to its own group, collect all alarms, then divide the real alarms by that total.

**Causal edges**

- Rarer problem → fewer real alarms and more possible false alarms → smaller share of alarms that are real.
- Lower false-alarm rate → fewer false alarms → larger share of alarms that are real.
- Revised chance → compare with the break-even probability → decision.

**Boundary conditions**

- The base rate must fit the cases actually being screened. Transfers already picked out as suspicious form a different reference class from all transfers.
- Detection and false-alarm rates are estimates too. Small samples can make them noisy.
- An alarm can raise a chance a lot and still leave it below 50%.
- A low chance can still justify action when the loss from missing the problem is large.

## Deriving Bayes' Rule

## Deriving Bayes' Rule

*All scenarios and numbers in this unit are invented for practice. You can check every result by counting.*

### Advance Organizer

**Where you are:** Chapter 4, Bayesian Updating from Counts. In *Among the Alarms, How Many Are Real?* you counted real alarms and false alarms. Here you turn that counting into a general rule.

**The problem it solves:** A risk memo often tells you how often a warning appears *when trouble is coming*. A decision needs the reverse: how often trouble is coming *when the warning appears*.

**What you need first:**

- **Alarm counting:** the share of alarms that are real is real alarms divided by all alarms, both real and false.
- **Rearranging an equation:** if you do the same thing to both sides, they stay equal.

**Notation we will use:**

| Symbol | Read it as | Meaning in counts |
| --- | --- | --- |
| $P(A)$ | probability of A | share of all cases where A is true |
| $P(A \text{ and } B)$ | probability of A and B | share of all cases where both are true |
| $P(A \mid B)$ | probability of A given B | among only the B cases, the share where A is true |

> [!question] Entry Prediction  
> Two plants use the same leak detector. It sounds on 99% of checks where there is a leak, and on 1% of checks where there is no leak.
>
> - At Plant A, a leak is present in 1 of every 10,000 checks.
> - At Plant B, a leak is present in 1 of every 10 checks.
>
> The detector sounds. Write down your estimate of the chance of a real leak at each plant before opening the answer.

> [!check]- Answer & Why  
> Imagine 1,000,000 checks at each plant.
>
|  | Real leaks that sound | False alarms | Share of alarms that are real |
| --- | --- | --- | --- |
| Plant A | 99 | 9,999 | 99 / 10,098 ≈ **0.98%** |
| Plant B | 99,000 | 9,000 | 99,000 / 108,000 ≈ **91.7%** |
>
> **Why:** The detector is the same, but the mix of cases it examines is different. At Plant A there are so many leak-free checks that even a small false-alarm rate produces far more false alarms than real ones.

### Concrete-to-Abstract Model

#### A case you can count

A memo says: "This supplier has a late-payment flag. Most suppliers that fail show this flag first."

Suppose you have 1,000 comparable suppliers (your **reference class**):

- 50 of them fail within a year, a base rate of 5%.
- Of those 50, 80% were flagged.
- Of the 950 that do not fail, 10% were also flagged.

|  | Flagged | Not flagged | Total |
| --- | --- | --- | --- |
| Fails | **40** | 10 | 50 |
| Does not fail | 95 | 855 | 950 |
| Total | 135 | 865 | 1,000 |

#### Two routes to the same 40 firms

We need to see both routes first, because Bayes' rule is the statement that they meet. You can split the suppliers by **what happens** and then by flag, or by **flag** and then by what happens.

```mermaid
flowchart TD
    A["All suppliers: 1,000"]
    A -->|"Route 1: outcome first"| B["Fail: 50"]
    A -->|"Route 2: evidence first"| C["Flagged: 135"]
    B -->|"80% are flagged"| D["Fail AND flagged: 40"]
    C -->|"40 of 135 fail"| D
```

- **Route 1:** $1000 \times 0.05 \times 0.80 = 40$
- **Route 2:** $1000 \times 0.135 \times \frac{40}{135} = 40$

Both routes count the **same firms**, so the two products must be equal.

#### From counts to the rule

Let $F$ mean "the supplier fails" and $E$ mean "the supplier is flagged."

**Step 1.** Set the two routes equal:

$$
1000 \times P(F) \times P(E \mid F) = 1000 \times P(E) \times P(F \mid E)
$$

**Step 2.** Divide both sides by 1,000. The size of the group does not matter, only the shares:

$$
P(F) \times P(E \mid F) = P(E) \times P(F \mid E)
$$

**Step 3.** We want $P(F \mid E)$, so divide both sides by $P(E)$. This works as long as $E$ can happen at all:

$$
P(F \mid E) = \frac{P(F) \times P(E \mid F)}{P(E)}
$$

That is **Bayes' rule**. For the suppliers:

$$
P(F \mid E) = \frac{0.05 \times 0.80}{0.135} \approx 0.296
$$

About **29.6%** of flagged suppliers fail, which matches $40/135$ from the table.

#### Naming the parts

Now replace "fails" with any claim $H$ that might be true (your **hypothesis**), and let $E$ be what you observed (your **evidence**).

| Name | Symbol | Plain meaning | Supplier case |
| --- | --- | --- | --- |
| **Prior** | $P(H)$ | probability of the claim before using this evidence | 5% |
| **Likelihood** | $P(E \mid H)$ | how often this evidence appears if the claim is true | 80% |
| **Posterior** | $P(H \mid E)$ | probability of the claim after using this evidence | 29.6% |

The bottom of the fraction, $P(E)$, is all the ways the evidence can show up. You get it by multiplying along each path and then adding across paths:

$$
P(E) = P(H)\,P(E \mid H) + P(\text{not }H)\,P(E \mid \text{not }H)
$$

Here $P(E \mid \text{not }H)$ is the false-alarm rate. It is the likelihood of the evidence if the claim is false. For the suppliers:

$$
P(E) = 0.05 \times 0.80 + 0.95 \times 0.10 = 0.040 + 0.095 = 0.135
$$

**The invariant (what always holds):** the posterior is the true-claim path to the evidence, as a share of all paths to that evidence.

> [!question] Checkpoint  
> Why is the 80% likelihood alone not enough to find the chance that a flagged supplier fails?

> [!check]- Answer & Why  
> The 80% only looks inside the group of failing firms. It says nothing about how large that group is, or how many healthy firms are also flagged. You need the prior and the false-alarm rate to know everyone who ends up in the flagged group.

### Worked → Faded Practice + Misconception Repair

#### Worked example: a strategic bet

A firm may launch a product. Among comparable launches, 20% were profitable. A pilot test met its target in 75% of launches that later proved profitable, and in 25% of those that did not. **This pilot met its target.**

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. State the claim and evidence | $H$: profitable. $E$: pilot met target | Fixes which direction you need |
| 2. Prior | $P(H) = 0.20$ | Start from the reference class |
| 3. True-claim path | $0.20 \times 0.75 = 0.15$ | Profitable **and** pilot passes |
| 4. False-claim path | $0.80 \times 0.25 = 0.20$ | Unprofitable **and** pilot passes |
| 5. All paths to $E$ | $0.15 + 0.20 = 0.35$ | Everyone who passes the pilot |
| 6. Posterior | $0.15 / 0.35 \approx 0.429$ | True-claim share of the passers |

**What it does to the decision:** suppose a launch gains $6M if profitable and loses $3M if not. The break-even probability is $1/3$.

- Before the pilot: $0.20 \times 6 - 0.80 \times 3 = -1.2$, an expected loss of $1.2M.
- After the pilot: using the unrounded posterior $3/7$, $\tfrac{3}{7} \times 6 - \tfrac{4}{7} \times 3 \approx +0.86$, an expected gain of about $0.86M.

The posterior crossed the flip point. Still, if losing $3M would ruin the firm, a positive expected value is not enough to justify the launch.

#### Your turn: faded example

> [!question] Complete steps 3 to 6  
> A drought occurs in 10% of comparable seasons. A certain ocean-temperature signal appeared before 70% of drought seasons and before 20% of non-drought seasons. **The signal has appeared.**
>
> 1. $H$: drought. $E$: signal appears.
> 2. Prior: $P(H) = 0.10$
> 3. True-claim path: ___
> 4. False-claim path: ___
> 5. $P(E)$: ___
> 6. Posterior: ___

> [!check]- Answer & Why  
> 3. $0.10 \times 0.70 = 0.07$  
> 4. $0.90 \times 0.20 = 0.18$. Use $0.90$ because these are the seasons **without** drought.  
> 5. $0.07 + 0.18 = 0.25$  
> 6. $0.07 / 0.25 = 0.28$
>
> **Why:** The signal raises the probability of drought from 10% to 28%. Drought is still less likely than not, because most appearances of the signal come from the much larger group of non-drought seasons.

#### Misconception repair: "Striking evidence makes the prior irrelevant"

The tempting thought is: "The detector is 99% accurate and it sounded, so forget the background rate."

Keep the detector from the leak example fixed and change **only the prior**:

| Prior | Posterior after the same alarm |
| --- | --- |
| 0.01% | about 0.98% |
| 1% | 50% |
| 10% | about 91.7% |
| 50% | 99% |

The evidence matters a great deal, since it raises every prior in this table. But **where you end up depends on where you started**.

This also separates confidence from accuracy. If you said "I am 99% sure" after every alarm at Plant A, you would be right less than 1% of the time. That is a very large **calibration gap**, however convincing each alarm felt.

**One limiting case:** if a piece of evidence *never* appears when the claim is false, the false-claim path is zero. Then the posterior is 100% for any prior above zero (provided the evidence can appear when the claim is true). "Very rare false alarms" is different from "no false alarms," as Plant A shows.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Without copying the formula from above, explain why $P(H) \times P(E \mid H)$ must equal $P(E) \times P(H \mid E)$. Then rearrange it to get the posterior.

> [!check]- Answer & Why  
> Both products give the share of all cases where the claim is true **and** the evidence appears. One first picks the cases where the claim is true, then those with the evidence. The other picks the evidence cases first, then those where the claim is true. The order of sorting cannot change which cases are in the overlap. Dividing by $P(E)$ gives:
>
> $$
> P(H \mid E) = \frac{P(H)\,P(E \mid H)}{P(E)}
> $$

> [!question] 2. Apply it to a new memo  
> A memo says: "Our monitor flags 95% of intrusions. It flagged this server, so there is a 95% chance of an intrusion."
>
> For comparable server-days, 2% have an intrusion. The monitor also flags 5% of server-days with no intrusion.
>
> - **a.** What is the posterior?
> - **b.** An investigation costs $2,000. An intrusion that is not investigated costs $100,000. Assume investigating always prevents that loss, and compare expected costs. Should you investigate?
> - **c.** With the same monitor, what prior would make the posterior exactly 50%?

> [!check]- Answer & Why  
> **a.** True-claim path: $0.02 \times 0.95 = 0.019$. False-claim path: $0.98 \times 0.05 = 0.049$. Posterior: $0.019 / 0.068 \approx 27.9\%$.
>
> The memo confused $P(E \mid H)$, which is 95%, with $P(H \mid E)$, which is about 28%.
>
> **b.** Yes. Not investigating has an expected loss of about $0.279 \times 100{,}000 \approx 27{,}900$ dollars, far above the $2,000 cost. The flag is probably false, yet acting on it is still the better decision. "Probably false" and "safe to ignore" are different judgments.
>
> **c.** A 50% posterior means the two paths are equal. Let $p$ be the prior:
>
> $$
> 0.95p = 0.05(1 - p)
> $$
>
>
>
> $$
> 0.95p = 0.05 - 0.05p
> $$
>
>
>
> $$
> p = 0.05
> $$
>
> A prior of **5%** is needed. Below that, false flags outnumber real ones.

**Ready to move on?** You should be able to rebuild the rule from the two counting routes and solve question 2 without looking back. If the bottom of the fraction was the sticking point, redraw the four-cell table and add up everyone who shows the evidence.

### Retention Anchors

**Core primitives**

- **Prior** $P(H)$: where you start before this evidence.
- **Likelihood** $P(E \mid H)$: how expected the evidence is if the claim is true.
- **Posterior** $P(H \mid E)$: where you end up after the evidence.

**Causal links**

- Same overlap counted two ways → the two products are equal → divide by $P(E)$ → Bayes' rule.
- With both likelihoods fixed (and above zero), a lower prior gives a lower posterior, for any prior between 0 and 1.
- More false alarms, with everything else fixed, → a larger $P(E)$ → a lower posterior.

**Boundary conditions**

- $P(E)$ must be above zero.
- A prior of exactly 0 or 1 stays there, whatever possible evidence arrives.
- The prior and the likelihoods should describe the same kind of case as the one you are judging.
- The arithmetic is exact, but the answer is only as good as its inputs. A poor reference class or deep uncertainty can make a precise-looking posterior misleading.

**Memo test:** when you read "X% of bad outcomes showed this warning," ask two things: *How common is the bad outcome?* and *How often does the warning appear without it?*

## Odds and Likelihood Ratios

## Odds and Likelihood Ratios

### Advance Organizer

**Goal:** update a belief with one multiplication, and judge whether a piece of evidence is strong or nearly worthless.

**Refresher:** Bayes' rule finds how likely a claim is after seeing evidence, by taking all the cases that show the evidence and asking what share of them make the claim true.

**Use this procedure when:**

- You have a yes-or-no claim , such as "this project will be late".
- You have a **prior** (your probability before the evidence).
- You know how often the evidence  appears when  is true **and** when  is false.

> [!question] Entry Prediction  
> A memo says: "This new pump will survive the rainy season. It passed the factory test, and 95% of pumps that survived had passed that test."
>
> Does passing the test raise the chance that this pump survives? Commit to yes, no, or cannot tell, and say why.

> [!check]- Answer & Why  
> **Cannot tell.** The memo gives the pass rate among survivors only. You also need the pass rate among pumps that **failed**.
>
> If 95% of failed pumps also passed, the test does not separate the two groups, and your belief should not move at all. If 99% of failed pumps passed, a pass should slightly *lower* your belief in survival. The evidence "fits" survival in all these cases. Fitting is not the same as supporting.

### Conceptual Why + Worked Example

#### Odds: for compared with against

A probability compares the cases **for** a claim with **all** cases. **Odds** compare the cases for it with the cases **against** it.

If 50 of 200 projects were late:

- Probability of late:
- Odds of late: , which simplifies to  ("1 late for every 3 on time")

To convert in each direction, where  is a probability:

For odds written as , the probability is . In this unit, odds always means odds **in favor** of the claim. Some betting markets quote odds against, so check which you are reading.

#### Likelihood ratio: how well the evidence separates

The **likelihood ratio** (LR) compares how often the evidence shows up in the two worlds:

The top is the detection rate. The bottom is the false-alarm rate.

#### Why one multiplication works

Suppose there are  cases where  is true and  where it is false. The evidence appears in a fraction  of the first group and a fraction  of the second.

After seeing the evidence, only  true cases and  false cases remain. Their odds are:

So:

This is the **odds-form update**. It is Bayes' rule with the shared total cancelled out, because both sides of the odds are divided by the same group of evidence cases.

#### Worked example: a missed milestone

A city office has records of 200 similar projects, of which 50 finished late. A current project has just missed its first milestone. In the records, 30 of the 50 late projects missed it, and so did 15 of the 150 on-time projects. Will this one be late?

```mermaid
flowchart TD
    A["200 past projects"] --> L["Late: 50"]
    A --> O["On time: 150"]
    L -->|"60%"| LM["Late and missed: 30"]
    L -->|"40%"| LN["Late but met: 20"]
    O -->|"10%"| OM["On time but missed: 15"]
    O -->|"90%"| ON["On time and met: 135"]
    LM --> R["Among those that missed: 30 to 15, or 2 to 1"]
    OM --> R
```

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Name the claim | = "late" | Every rate must refer to the same claim. |
| 2. Prior odds |  | This is the outside view, before looking at this project's details. |
| 3. Likelihood ratio |  | A miss is 6 times as common among late projects. |
| 4. Multiply | , so | The evidence rescales the balance of for and against. |
| 5. Convert back |  | Decisions using expected value need a probability. |

**Count check:** 45 projects missed the milestone, and 30 of them were late. . ✓

#### The same office, a different clue

Now consider a different clue **on its own**, starting again from : the contractor says, "We are confident we will finish on time."

Records show that contractors said this in 141 of 150 on-time projects (94%) and in 45 of 50 late projects (90%).

The statement sounds highly relevant and fits an on-time finish very well. It moves the chance of lateness only from 25% to about 24%. Late contractors sound almost as confident as punctual ones, so here **confidence tells you very little about accuracy**.

#### Reading the strength of evidence

These bands are a rough working guide, not a formal standard.

| LR above 1 (raises ) | LR below 1 (lowers ) | Strength |
| --- | --- | --- |
| 1 to 1.25 | 0.8 to 1 | Nearly worthless |
| 1.25 to 3 | 0.33 to 0.8 | Weak |
| 3 to 10 | 0.1 to 0.33 | Moderate |
| Over 10 | Under 0.1 | Strong |

An LR of exactly 1 changes nothing. An LR of 0.1 pushes against  as hard as an LR of 10 pushes for it.

**Strength is not the same as the final probability.** Here is the same  applied to different starting points:

| Prior probability | Prior odds | Posterior odds | Posterior probability |
| --- | --- | --- | --- |
| 1% |  |  | about 6% |
| 25% |  |  | about 67% |
| 50% |  |  | about 86% |
| 90% |  |  | about 98% |

### Faded Example

> [!question] Fill in the missing steps  
> A supplier may default (fail to deliver because it cannot pay its debts) this year. In similar cases, 5% default. A credit warning has appeared. It appears for 70% of suppliers that default and 14% of those that do not.
>
> A backup contract costs $30,000 and would prevent a $200,000 loss if the supplier defaults.
>
> 1. Claim:  = "supplier defaults"
> 2. Prior odds  ______
> 3. ______
> 4. Posterior odds  ______
> 5. Posterior probability  ______
> 6. Break-even probability for the backup  ______
> 7. Decision, and would it differ without the warning? ______

> [!check]- Answer & Why  
> 2. . Compare defaulters with non-defaulters, not with everyone.  
> 3. . The warning is 5 times as common among defaulters.  
> 4. , or .  
> 5. .  
> 6. . Above this, the expected loss avoided exceeds the cost.  
> 7. **Buy the backup**, since 21% is above 15%. Without the warning, 5% is below 15%, so you would not. The evidence changed the decision even though default is still unlikely.

### Boundary Conditions & Failure Modes

| Failure | What goes wrong | What to do |
| --- | --- | --- |
| Only one rate is known | "70% of defaulters had the warning" cannot give an LR. | Find the rate among non-defaulters. If you must guess, label it a guess. |
| Multiplying a probability by the LR | , which is impossible as a probability. | Convert to odds, multiply, then convert back. |
| Reading the LR as the answer | does not mean "6 to 1 that  is true". | Multiply by the prior odds first. |
| "Not " is too narrow | Comparing two explanations while a third is possible gives only the odds *between those two*. | For the probability of , "not " must cover every other case. |
| Rates come from the wrong reference class | The arithmetic is correct but describes different kinds of cases. | Check that past cases resemble this one. |
| Rates come from a few cases | Small-sample noise can swing the LR sharply. | Test a range of plausible rates. |
| Prior of exactly 0% or 100% | No finite LR can move it. | Reserve these for claims that are logically certain or impossible. |

**Sensitivity check.** In the milestone example, suppose the false-alarm rate might be anywhere from 10% to 40%. The LR then runs from 6 down to 1.5, and the posterior from about 67% down to 33%. If your decision flips inside that range, the false-alarm rate is what you need to investigate.

This unit handles **one** piece of evidence at a time. Do not yet multiply several ratios together: that needs extra conditions, which come next.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A policy memo says: "Our pilot program hit its target, and 90% of programs that succeeded city-wide had a successful pilot. City-wide success is therefore about 90% likely."
>
> Records show that 20% of piloted programs succeed city-wide. Among those that **failed** city-wide, 60% also had a successful pilot.
>
> Find the posterior probability, rate the strength of the evidence, and name the memo's error.

> [!check]- Answer & Why
>
> - Prior odds:
> - Posterior odds: , or
> - Posterior probability:
>
> The evidence is **weak**. The memo reversed the condition: it treated "pilot succeeded, given city-wide success" as "city-wide success, given pilot succeeded". It also ignored both the 20% base rate and the many failed programs with good pilots.

> [!question] Transfer: what would it take to act?  
> An emergency office will evacuate a district early only if the probability of severe flooding is above 40%. When a storm alert is issued, the base rate of severe flooding is 10%.
>
| Clue | Seen before severe floods | Seen before non-severe events |
| --- | --- | --- |
| A: river gauge above warning mark | 75% | 10% |
| B: heavy rain upstream | 95% | 76% |
>
> First find the smallest LR that would justify evacuating. Then judge each clue **separately**, as if it were the only one observed.

> [!check]- Answer & Why  
> **Required LR.** The threshold of 40% is odds of . The prior odds are .
>
> **Clue A:** . Posterior odds are , about 45%. **Evacuate.**
>
> **Clue B:** . Posterior odds are , about 12%. **Do not evacuate on this clue alone.**
>
> B appears before more severe floods than A does (95% against 75%), yet it is far weaker because it is also common when no severe flood follows. A clue's strength comes from the **gap between the two worlds**, measured as a ratio.
>
> This answers only the single-clue cases. It does not tell you what to do when both appear.

### Retention Anchors

**Decision triggers**

- "This is consistent with our theory" → ask, "How often would we see it if the theory were false?"
- "X% of successes had this trait" → ask for the percentage of failures that had it.
- A forecast moves sharply on new information → work out the LR and see whether it justifies the move.

**Invariants**

- Posterior odds = prior odds × LR.
- LR above 1 raises the claim, below 1 lowers it, and exactly 1 leaves it unchanged.
- Odds  means probability .

**Error traps**

- Evidence that fits a claim can be neutral, or even count against it.
- A high detection rate alone says nothing about strength.
- Strong evidence applied to a tiny prior can still leave a small probability.
- A small probability can still justify action when the loss at stake is large.

## Chains of Evidence and Echoes

## Chains of Evidence and Echoes

### Advance Organizer

**Where you are.** In this chapter you turn counts into updated beliefs. So far, you have updated a belief using **one** piece of evidence. Real memos pile up many reports, and this unit shows how to combine them without fooling yourself.

**Two quick refreshers:**

- **Odds and likelihood ratios (ch04.it03):** new odds = old odds × likelihood ratio (LR), where LR is how many times more likely the evidence is if the claim is true than if it is false.
- **Paths (ch02.it02):** multiply the chances along a path, and add the totals of separate paths that lead to the same result.

**Three new ideas:**

| Term | Plain meaning |
| --- | --- |
| **Sequential updating** | Updating on one report, then using that answer as the starting point for the next |
| **Independent evidence** | A new report that checks the claim in its own way, without leaning on the earlier report |
| **Double counting** | Taking credit twice for the same underlying observation |

All scenarios and numbers below are invented for teaching.

> [!question] Entry Prediction  
> Among suppliers in a certain position, 1 in 10 fail within a year. A report saying "this supplier is in trouble" appears for 80% of suppliers that do fail, and for 20% of those that do not.
>
> Your inbox holds **five** such reports about one supplier. Write down your estimate of the chance of failure:
>
> 1. if the five come from five separate investigations;
> 2. if one analyst investigated and four others repeated the analyst.

> [!check]- Answer & Why  
> The starting odds are 1 : 9, and each separate investigation has LR = 0.80 / 0.20 = 4.
>
> 1. **Five separate investigations:** $1:9$ times $4^5 = 1024$ gives $1024:9$, about **99.1%**.
> 2. **One analyst, four repeats:** $1:9$ times $4$ gives $4:9$, about **30.8%**.
>
> The inbox looks the same in both cases. What differs is how many times reality was actually checked.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: two inspectors and 1,000 bridges

Among bridges flagged for review, 1 in 10 has a serious crack.

- **Inspector A** looks at the surface. She flags 80% of cracked bridges and 20% of sound ones.
- **Inspector B** uses ultrasound and does not see A's notes. He flags 90% of cracked bridges and 15% of sound ones.

Both flag your bridge. Count it out with 1,000 bridges.

```mermaid
flowchart TD
  S["1,000 bridges"] --> C["100 cracked"]
  S --> N["900 sound"]
  C --> CA["A flags 80"]
  N --> NA["A flags 180"]
  CA --> CAB["B also flags 72"]
  NA --> NAB["B also flags 27"]
```

After A alone, 80 of the 260 flagged bridges are cracked: **30.8%**.

After both, 72 of the 99 flagged bridges are cracked: **72.7%**.

#### Representational: the answer becomes the next starting point

Your belief after A (the **posterior**) becomes your **prior** for B.

```mermaid
flowchart LR
  P0["Prior odds 1 : 9 (10%)"] -->|"A flags: x 4"| P1["Odds 4 : 9 (30.8%)"]
  P1 -->|"B flags: x 6"| P2["Odds 24 : 9 (72.7%)"]
```

B's likelihood ratio is $0.90 / 0.15 = 6$. The odds give $24/(24+9) = 72.7\%$, which matches the count.

#### A check you must not skip

Why was it fair to use B's usual rates **after** A had already flagged? Split B's results by what A said:

| True state | What A said | Bridges | B flags | B's flag rate |
| --- | --- | --- | --- | --- |
| Cracked | flag | 80 | 72 | 90% |
| Cracked | clear | 20 | 18 | 90% |
| Sound | flag | 180 | 27 | 15% |
| Sound | clear | 720 | 108 | 15% |

Once you fix whether the bridge is really cracked, A's answer makes **no difference** to B's flag rate. That is what **independent evidence** means here.

#### Abstract: the invariant rule

Write $R_1$ for the first report and $R_2$ for the second. Write $T$ for "the claim is true" and $F$ for "the claim is false".

$$
\text{posterior odds} = \text{prior odds} \times LR_1 \times LR_{2\mid 1}
$$

$$
LR_{2\mid 1} = \frac{P(R_2 \mid T,\ R_1)}{P(R_2 \mid F,\ R_1)}
$$

Read $LR_{2\mid 1}$ as "how much report 2 tells me **now that I already have** report 1".

- If the reports are independent once the truth is fixed, then $LR_{2\mid 1} = LR_2$.
- If report 2 simply copies report 1, then $LR_{2\mid 1} = 1$. Multiplying by 1 changes nothing.

---

### First-Principles Mechanism & Misconceptions

#### Why the ratios multiply

The chance of seeing both reports is a path: first $R_1$, then $R_2$ **given** $R_1$. You multiply along it, once for the "true" world and once for the "false" world. Dividing the two gives:

$$
\frac{P(R_1 \mid T)\times P(R_2 \mid T, R_1)}{P(R_1 \mid F)\times P(R_2 \mid F, R_1)} = LR_1 \times LR_{2\mid 1}
$$

So the rule is the path rule applied twice. The condition "given $R_1$" is where echoes get caught. If $R_2$ is certain to appear whenever $R_1$ appears, then both $P(R_2 \mid T, R_1)$ and $P(R_2 \mid F, R_1)$ equal 1, and their ratio is 1.

#### Misconception: "Five reports saying the same thing are five pieces of evidence"

> [!question] Predict  
> One analyst flags a supplier. Four websites then repeat the analyst, word for word, every time. Out of 1,000 suppliers, how many healthy ones does the fourth repeat rule out?

> [!check]- Answer & Why  
> **None.** See the count below. A repeat appears exactly when the original appears, so it cannot separate any failing supplier from any healthy one.

**Refute it by counting:**

| Stage | Failing suppliers left | Healthy suppliers left | Chance of failure |
| --- | --- | --- | --- |
| Start | 100 | 900 | 10% |
| Analyst flags | 80 | 180 | 30.8% |
| Repeat 1 | 80 | 180 | 30.8% |
| Repeat 4 | 80 | 180 | 30.8% |

**Repair:** evidence works by **filtering**. A report moves you only if it removes a larger share of one group than of the other. So count **origins**, not messages.

#### Misconception: "I feel surer, so I am more accurate"

Counting all five as separate makes you say 99.1%. Among suppliers with that inbox, only 30.8% fail. Your confidence rose by about 68 points and your hit rate did not move. That is a large **calibration gap**, created entirely by bookkeeping.

#### Boundary conditions

**1. Independent reports still tend to agree.** In the bridge example, B flags 22.5% of all bridges, but about 38% of bridges A flagged. That happens because both inspectors respond to the same real cracks. Agreement alone does **not** prove copying. The test is whether A's answer changes B's flag rate **after the truth is fixed**.

**2. Partial copying earns partial credit.** Suppose a second reporter copies the first with chance $c$, and otherwise checks alone (80% detection, 20% false alarm). Given that the first said "trouble":

$$
LR_{2\mid 1} = \frac{c + (1-c)\times 0.80}{c + (1-c)\times 0.20}
$$

| Chance of copying, $c$ | 0 | 0.5 | 0.9 | 1 |
| --- | --- | --- | --- | --- |
| LR of the second "trouble" | 4.00 | 1.50 | 1.07 | 1.00 |

Copying half the time cuts the LR from 4 to 1.5, well below the halfway figure of 2.5. So do not discount by guessing "half as much".

**3. Disagreement from a sometime-copier counts in full.** If the $c = 0.5$ reporter says "no trouble" after the first said "trouble", that cannot be a copy. It must be a real check, so it carries the full LR for a "no": $0.20 / 0.80 = 0.25$.

**4. Two people can share one source.** Two engineers who read the same faulty gauge did separate work, but the gauge's error reaches both. Trace back to the **observation**, not the author.

#### Worked Example: the supplier memo

**Situation.** A memo says: "Six reports indicate our supplier will fail. Switch now." Switching to a backup costs $40,000. If the supplier fails and you have not switched, you lose $100,000. Assume switching prevents that loss entirely. The base rate of failure is 10%.

**Step 1: Start from the reference class.** Prior odds are 1 : 9. *Why:* the outside view comes before the details of this case.

**Step 2: Trace every report to its origin.** *Why:* the number of messages tells you nothing until you know who actually observed something.

```mermaid
flowchart LR
  O1["Analyst's own study"] --> W["Trade website"]
  W --> NP["Newspaper"]
  NP --> CS["Consultant slide"]
  CS --> CM["Colleague's message"]
  O2["Your staff's warehouse visit"] --> V["Visit note: shelves half empty"]
```

There are six messages but only **two origins**.

**Step 3: Give one LR to each origin.** The analyst has LR 4. Half-empty shelves appear for 60% of failing suppliers and 20% of healthy ones, so LR = 3. Each pure repeat gets LR 1.

**Step 4: Check that the two origins are separate.** Your staff counted stock themselves, and among suppliers with the same true fate, the analyst's warning does not change what is on the shelves (our assumption). *Why this matters:* a visit **prompted** by a report is not a copy of it, as long as the finding comes from fresh observation.

**Step 5: Chain the updates.**

$$
1:9 \;\xrightarrow{\times 4}\; 4:9 \;\xrightarrow{\times 3}\; 12:9
$$

The chance of failure is $12/21 = 57.1\%$.

**Step 6: Decide.** The break-even probability is $40{,}000 / 100{,}000 = 40\%$. Since 57.1% is above it, **switch**. The expected loss from staying is about $57,100, compared with $40,000 to switch.

**What the echoes would have done.** Before the visit, the honest figure was 30.8%, below break-even, so the right choice was to stay. Counting all five analyst-derived messages gives 99.1% and says switch. Here double counting does more than inflate a number: it **flips the decision**.

#### Faded Example: the freezer alarm

A vaccine freezer may have failed overnight. The prior is 1 in 20. You have three reports:

- A temperature sensor alarm, which sounds in 90% of real failures and 10% of normal nights.
- A guard's note, "the alarm went off", based only on hearing that alarm. Assume he writes it whenever it sounds.
- A separate chemical indicator on the vials, which changes colour in 75% of real failures and 5% of normal nights.

> [!question] Fill the blanks  
> Prior odds = ___ : ___. Sensor LR = ___. Guard's LR given the alarm = ___. Indicator LR = ___. Posterior probability = ___.

> [!check]- Answer & Why
>
> - Prior odds are **1 : 19**, because 1 in 20 means 1 failure for every 19 normal nights.
> - Sensor LR = $0.90/0.10 =$ **9**.
> - Guard's LR = **1**. His note is certain once the alarm sounds, whether or not the freezer failed.
> - Indicator LR = $0.75/0.05 =$ **15**. It reacts to heat through its own chemistry.
> - Posterior odds = $1 \times 9 \times 15 : 19 = 135 : 19$, so the probability is $135/154 =$ **87.7%**.
>
> Treating the guard as a second alarm would give $1215:19$, about 98.5%.

---

### Contrasting Cases

| Case | What you see | What is underneath | How to update |
| --- | --- | --- | --- |
| **A.** Two auditors each sample different files | Two findings | Two separate observations | Multiply both LRs, after checking independence |
| **B.** Twelve outlets reprint one press release | Twelve headlines | One origin | Apply one LR |
| **C.** Two analysts build models from the same survey | Two different-looking reports | Shared data, partly separate judgement | First LR in full, a smaller $LR_{2\mid 1}$ for the second |
| **Non-example of echo:** two witnesses at different windows give matching accounts | Suspiciously similar stories | Both saw the same real event | Agreement is not copying; check whether they talked first |

**When you cannot tell**, compute it both ways: once with one origin, once with two independent origins. If both answers fall on the same side of break-even, act. If they straddle it, tracing the source is worth the effort before you decide.

---

### Exit Check (Unassisted Production)

Answer without looking back.

> [!question] 1. Mechanism recall  
> A colleague says, "I updated on report 1, so now I just multiply by report 2's usual likelihood ratio." What must you ask first, and why?

> [!check]- Answer & Why  
> Ask: **"Once I know whether the claim is true or false, does report 1 change the chance of getting report 2?"**
>
> The correct multiplier is $LR_{2\mid 1}$, which conditions on report 1. It equals the usual LR only when the answer is no. If report 2 leans on report 1, the usual LR claims credit for information you already used.

> [!question] 2. Discrimination  
> Which pairs deserve two **full** likelihood ratios?  
> (a) A lab test, and a doctor's letter quoting that lab test.  
> (b) A soil sample and an aerial photo, analyzed by teams that did not confer.  
> (c) Two forecasters who both rely entirely on one government dataset.  
> (d) Two customers who each tested the product and never spoke.

> [!check]- Answer & Why  
> **(b) and (d)**, assuming the methods share no hidden source of error.
>
> (a) is a pure repeat, so the letter has LR 1. (c) shares its underlying observation: the second forecaster may add some judgement, but cannot add a second look at the world.

> [!question] 3. Novel transfer: judge this risk memo  
> "**Four sources say the borrower will default, plus payment data. Sell the loan.**"
>
> - Base rate of default: 1 in 25.
> - An audit of the borrower's cash accounts raises a flag (LR 8).
> - A ratings newsletter cites the audit, a news article cites the newsletter, and a board member repeats the article.
> - A supplier's own records show late payments (LR 3), gathered separately.
>
> Selling now costs you $600,000. Holding a loan that defaults costs $1,000,000. You can absorb either loss.
>
> What is the probability of default, what should you do, and how much independent content would the newsletter need to change your choice?

> [!check]- Answer & Why  
> **Origins:** two (the audit and the supplier records).
>
> **Update:** $1:24 \;\times 8 \times 3 = 24:24$, so the probability is **50%**.
>
> **Decision:** break-even is $600{,}000/1{,}000{,}000 = 60\%$. Since 50% is below it, **hold**. The expected loss from holding is $500,000, less than the $600,000 cost of selling.
>
> **The memo's error:** treating all four as full evidence gives $1:24 \times 8^4 \times 3 = 512:1$, about 99.8%, and says sell.
>
> **Flip point:** 60% means odds of 1.5 : 1, and you are at 1 : 1. The newsletter would need $LR_{2\mid 1}$ above **1.5**. So ask whether its authors checked anything themselves.
>
> **Why "you can absorb either loss" matters:** if losing $1,000,000 would ruin you, comparing expected losses would not be enough.

> [!question] 4. Spiral link: paths and combined forecasts  
> (a) Using paths, find the chance that **both** bridge inspectors flag a randomly chosen bridge.  
> (b) Five forecasters say 30%, but four copied the first. A sixth, working separately, says 60%. What is wrong with a plain average of all six, and what would be better?

> [!check]- Answer & Why  
> **(a)** Cracked path: $0.10 \times 0.80 \times 0.90 = 0.072$. Sound path: $0.90 \times 0.20 \times 0.15 = 0.027$. Add the two paths: **0.099**, or 99 bridges in 1,000.
>
> **(b)** The plain average is $(5 \times 30 + 60)/6 = 35\%$, which gives one view five votes. Averaging **by origin** gives $(30 + 60)/2 = 45\%$. The same question, "where did this come from?", protects both averaging and updating.
>
> Note that you average several **probability forecasts** of one question, while you multiply likelihood ratios for separate **observations**.

---

### Retention Anchors

**Primitives**

- Today's posterior is the next report's prior.
- The second multiplier is $LR_{2\mid 1}$: what report 2 adds beyond report 1.
- A pure repeat has LR 1.

**Causal edges**

- Separate observation → filters the cases again → belief moves.
- Copied report → filters nothing new → belief should stay put.
- Counting copies → confidence rises, accuracy does not → decisions can flip.

**Refuted**

- ✗ "Five matching reports are five pieces of evidence." Count origins.
- ✗ "Agreement proves copying." Honest, separate checks of a real thing also agree.
- ✗ "Two different authors means independent." Trace to the observation.
- ✗ "Feeling surer means being more accurate."

**Memo habit:** *Who actually looked, and at what?*

## Learning a Failure Rate from a Short Record

## Learning a Failure Rate from a Short Record

### Advance Organizer

**Where you are.** You can already update a belief with Bayes' rule: multiply each prior (your weight before the evidence) by its likelihood (how probable the evidence is if that possibility were true), then divide by the total to get the posterior (your weight after the evidence). You can also use lists, functions and loops to do repetitive arithmetic.

**What is new.** So far you have mostly updated between a few named possibilities. Here the unknown is a **number**: how often does this thing fail?

**The problem it solves.** A memo says: *"The new backup generator started in 20 out of 20 tests. Failure risk: zero."* A hospital must decide whether to rent a second generator for a planned power shutdown. You need to know what 20 clean starts can and cannot tell you.

> [!question] Entry Prediction  
> Suppose the generator really fails on 10% of starts. How often would 20 test starts still show **no failures at all**?
>
> A. Almost never (under 1 time in 1,000)  
> B. About 1 time in 100  
> C. About 1 time in 8
>
> Commit to one before opening the answer.

> [!check]- Answer & Why  
> **C.** Each start succeeds with chance 0.9. Multiplying along the path of 20 successes gives $0.9^{20} \approx 0.12$, about 1 time in 8.
>
> A generator that fails one start in ten is poor backup equipment, yet it passes this test fairly often. A clean record therefore cannot rule it out.

### Concrete-to-Abstract Model

#### Start with counts

We do not know the failure rate, so we list some possible values. This list is a **grid of candidate rates**: each entry is one "what if the true rate were this?"

Take four candidates: 0%, 5%, 10% and 20%. Before testing, give them equal weight. Picture 4,000 possible generators, 1,000 of each kind, and test every one 20 times.

| Candidate failure rate | Generators | Chance of 20 clean starts | Generators with a clean record | Share of clean records |
| --- | --- | --- | --- | --- |
| 0% | 1,000 | $1.00^{20} = 1.000$ | 1,000 | 67.0% |
| 5% | 1,000 | $0.95^{20} \approx 0.358$ | 358 | 24.0% |
| 10% | 1,000 | $0.90^{20} \approx 0.122$ | 122 | 8.2% |
| 20% | 1,000 | $0.80^{20} \approx 0.012$ | 12 | 0.8% |
| **Total** | 4,000 |  | **1,492** | **100%** |

You saw a clean record, so your generator is one of those 1,492. The last column is the posterior.

The way that weight is shared across the candidates is the **posterior spread**. It answers more than "what is the single best guess?" It shows which other rates are still believable, and how believable. Here the best single candidate is 0%, yet about 33% of the weight sits on 5% or higher.

#### The same steps as a structure

```mermaid
flowchart TD
    A["Grid of candidate rates"] --> B["Prior weight on each rate"]
    A --> C["Likelihood of the record under each rate"]
    E["Record: n trials, k failures"] --> C
    B --> D["Multiply prior by likelihood"]
    C --> D
    D --> F["Divide each product by the total"]
    F --> G["Posterior spread"]
    G --> H["Weight at or above a safety limit"]
    G --> I["Chance the next trial fails"]
    I --> J["Compare with the decision's flip point"]
```

#### The invariant

For each candidate rate $r$, after $n$ trials with $k$ failures:

$$
\text{posterior}(r) = \frac{\text{prior}(r) \times r^{k} \times (1-r)^{n-k}}{\text{sum of that same product over every candidate}}
$$

The term $r^k (1-r)^{n-k}$ is just "multiply along the path": one factor of $r$ for each failure and one factor of $(1-r)$ for each success.

**Zero observed failures** is the special case $k = 0$. The likelihood shrinks to $(1-r)^n$. Small rates keep a high likelihood, large rates lose it quickly, and no rate below 100% drops to exactly zero.

This assumes every trial has the same failure chance and that, at a given rate, one trial's result does not affect another's. If all 20 tests were run on mild days with a warm engine, they may say little about a cold start during a storm.

### Worked → Faded Practice + Misconception Repair

#### Worked example: a finer grid in code

Four candidates leave big gaps. Use 101 candidates instead: 0%, 1%, 2%, and so on up to 100%.

```python
# Step 1: build the grid of candidate rates
rates = []
for i in range(101):
    rates.append(i / 100)

# Step 2: a function that performs one Bayesian update
def update(prior, trials, failures):
    products = []
    for i in range(len(rates)):
        r = rates[i]
        likelihood = r**failures * (1 - r)**(trials - failures)
        products.append(prior[i] * likelihood)
    total = sum(products)          # add up the whole list
    posterior = []
    for p in products:
        posterior.append(p / total)
    return posterior

# Step 3: add up the weight at or above a chosen limit
def weight_at_or_above(weights, limit):
    total = 0
    for i in range(len(rates)):
        if rates[i] >= limit:
            total = total + weights[i]
    return total

# Step 4: equal prior weight on every candidate, then the record
flat = [1 / len(rates)] * len(rates)    # 101 equal weights
post = update(flat, 20, 0)

# Step 5: chance the next start fails (a weighted mean of the rates)
next_fail = 0
for i in range(len(rates)):
    next_fail = next_fail + rates[i] * post[i]

print("Weight on 0%:         ", round(post[0], 3))
print("Weight on 5% or more: ", round(weight_at_or_above(post, 0.05), 3))
print("Weight on 10% or more:", round(weight_at_or_above(post, 0.10), 3))
print("Weight on 20% or more:", round(weight_at_or_above(post, 0.20), 3))
print("Next start fails:     ", round(next_fail, 3))
```

Output:

```text
Weight on 0%:          0.189
Weight on 5% or more:  0.342
Weight on 10% or more: 0.111
Weight on 20% or more: 0.009
Next start fails:      0.041
```

#### Why each step is there

1. **The grid** turns "unknown rate" into a list you can loop over.
2. **The update** scores each candidate by how well it predicts the record. Dividing by the total makes the weights add to 1.
3. **The threshold sum** adds separate candidates, which cannot both be true, to answer "how likely is it that the rate is too high?"
4. **The flat prior** is a stated starting assumption, not a fact about generators.
5. **The weighted mean** multiplies along each path (this rate, then a failure) and adds across paths.

#### See the spread

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 290" role="img" style="max-width:100%;height:auto" font-family="sans-serif" font-size="12">  
<title>Posterior spread after 20 clean starts (svg_diagram)</title>  
<text x="320" y="18" text-anchor="middle" fill="currentColor" font-size="14">Posterior spread after 20 clean starts (svg_diagram)</text>  
<g fill="`#4c78a8`">  
<rect x="55" y="50.6" width="21" height="189.4" /><rect x="82" y="85" width="21" height="155" /><rect x="109" y="113.5" width="21" height="126.5" /><rect x="136" y="137" width="21" height="103" /><rect x="163" y="156.3" width="21" height="83.7" />  
</g>  
<g fill="`#e4793b`">  
<rect x="190" y="172.1" width="21" height="67.9" /><rect x="217" y="185" width="21" height="55" /><rect x="244" y="195.6" width="21" height="44.4" /><rect x="271" y="204.2" width="21" height="35.8" /><rect x="298" y="211.3" width="21" height="28.7" /><rect x="325" y="217" width="21" height="23" /><rect x="352" y="221.6" width="21" height="18.4" /><rect x="379" y="225.3" width="21" height="14.7" /><rect x="406" y="228.3" width="21" height="11.7" /><rect x="433" y="230.7" width="21" height="9.3" /><rect x="460" y="232.7" width="21" height="7.3" /><rect x="487" y="234.2" width="21" height="5.8" /><rect x="514" y="235.4" width="21" height="4.6" /><rect x="541" y="236.4" width="21" height="3.6" /><rect x="568" y="237.2" width="21" height="2.8" /><rect x="595" y="237.8" width="21" height="2.2" />  
</g>  
<line x1="50" y1="240" x2="620" y2="240" stroke="currentColor" />  
<line x1="50" y1="230.1" x2="620" y2="230.1" stroke="currentColor" stroke-dasharray="5 4" />  
<text x="618" y="222" text-anchor="end" fill="currentColor">dashed: prior, about 1% each</text>  
<g fill="currentColor" text-anchor="middle">  
<text x="65.5" y="256">0%</text><text x="200.5" y="256">5%</text><text x="335.5" y="256">10%</text><text x="470.5" y="256">15%</text><text x="605.5" y="256">20%</text>  
<text x="335" y="278">candidate failure rate</text>  
</g>  
<text x="82" y="55" fill="currentColor">19% of weight on 0%</text>  
<text x="230" y="130" fill="currentColor">Orange, plus rates above 20%:</text>  
<text x="230" y="147" fill="currentColor">34% of the weight is on 5% or more</text>  
</svg>

The evidence moved weight toward low rates. It did **not** pile all of it onto zero.

#### From spread to decision

The figures here are invented for teaching. Renting a standby generator costs $20,000. If the main generator fails to start with no standby, the loss is $1,000,000. Assume the standby always works.

| Failure chance used | Expected value: no standby | Expected value: rent | Better choice |
| --- | --- | --- | --- |
| Memo: 0% | $0 | −$20,000 | No standby |
| Grid: 4.1% | about −$41,000 | −$20,000 | **Rent** |

The flip point is $20{,}000 / 1{,}000{,}000 = 2\%$. Reading "no failures" as "0%" reverses the decision.

**Does the prior drive this?** Change one input. Suppose a reference class of similar generators justified ruling out any rate above 10%, with equal weight on 0% through 10%. The chance of failure on the next start becomes about 3.1%. That is lower than 4.1% but still above 2%, so renting remains better.

#### Misconception repair

> [!warning] "No failures so far means the failure rate is essentially zero."  
> A clean record is what you expect from a perfect machine, but it is also a common result for an imperfect one. The evidence favors lower rates without singling out zero.

How much a clean record tells you depends on how long it is. These rows use the 101-rate grid and flat prior:

| Clean trials | Weight on exactly 0% | Weight on 5% or more | Chance next trial fails |
| --- | --- | --- | --- |
| 0 (prior only) | 1.0% | 95% | 50% |
| 5 | 5.8% | 74% | 14% |
| 20 | 19% | 34% | 4.1% |
| 100 | 64% | 0.6% | 0.6% |

More clean trials narrow the spread toward low rates. Even after 100, the chance of failure on the next trial is small but not zero.

**Link to calibration.** "It will not fail" is a 100% confidence claim. In a calibration table, claims in that bin must come true every time. Feeling sure after a run of successes does not make your hit rate match. Under this grid model, "the next start works" deserves about 96%.

**Link to base rates.** Your own 20 trials are one source of information. The record of comparable machines is another, and it belongs in the prior. Choose that reference class before looking for reasons your machine is special.

#### Faded practice 1: finish the code

> [!question] Fill the three blanks
>
> 
>
```python
def update(prior, trials, failures):
    products = []
    for i in range(len(rates)):
        r = rates[i]
        likelihood = ______________
        products.append(______________)
    total = sum(products)
    posterior = []
    for p in products:
        posterior.append(______________)
    return posterior
```
>
> Then predict: should `update(update(flat, 10, 0), 10, 0)` match `update(flat, 20, 0)`?

> [!check]- Answer & Why
>
> 1. `r**failures * (1 - r)**(trials - failures)` multiplies along the path of the record.
> 2. `prior[i] * likelihood` combines what you believed with what you saw.
> 3. `p / total` rescales the products so they add to 1.
>
> Yes, they match, apart from tiny computer rounding. In sequential updating, the first posterior becomes the next prior, and $(1-r)^{10} \times (1-r)^{10} = (1-r)^{20}$. This requires two **different** sets of 10 trials. Feeding the same 10 in twice would be double counting.

#### Faded practice 2: one failure appears

> [!question] Finish the table  
> The record is now 20 starts with **1 failure**. Use the four-candidate grid with equal priors. Use $0.9^{19} \approx 0.1351$ and $0.8^{19} \approx 0.0144$.
>
| Rate | Likelihood | Posterior |
| --- | --- | --- |
| 0% | $0 \times 1^{19} = 0$ | ? |
| 5% | $0.05 \times 0.95^{19} \approx 0.0189$ | ? |
| 10% | ? | ? |
| 20% | ? | ? |
>
> Then find the chance that the next start fails.

> [!check]- Answer & Why  
> Likelihoods for 10% and 20% are $0.10 \times 0.1351 \approx 0.0135$ and $0.20 \times 0.0144 \approx 0.0029$. The total is about $0.0353$. Equal priors cancel, so divide each likelihood by that total.
>
| Rate | Posterior |
| --- | --- |
| 0% | 0% |
| 5% | about 54% |
| 10% | about 38% |
| 20% | about 8% |
>
> Next-start failure chance: $0.54(0.05) + 0.38(0.10) + 0.08(0.20) \approx 0.081$, or about 8%.
>
> One failure removes 0% completely, because a machine that never fails cannot produce a failure. It also shifts weight toward the higher candidates.

#### Optional check by simulation

This draws many imaginary generators, keeps only those with clean records, and counts how many of them have a rate of 5% or more.

```python
import random
clean = 0
clean_but_risky = 0
for run in range(200000):
    r = random.choice(rates)       # pick one candidate, all equally likely
    failures = 0
    for start in range(20):
        if random.random() < r:
            failures = failures + 1
    if failures == 0:
        clean = clean + 1
        if r >= 0.05:
            clean_but_risky = clean_but_risky + 1
print(clean_but_risky / clean)
```

It should print a value close to 0.34, varying slightly between runs.

### Exit Check (Production & Transfer)

> [!question] Explain, then apply  
> **Explain.** In your own words, why does a clean record leave nonzero failure rates believable? Why does a longer clean record narrow the spread?
>
> **Apply.** A new supplier has delivered 10 shipments, none late. A policy memo says late delivery is "not a realistic risk."
>
> 1. Use candidate late rates of 0%, 10% and 30% with equal priors. Find the posterior and the chance the next shipment is late. You may use $0.9^{10} \approx 0.349$ and $0.7^{10} \approx 0.028$.
> 2. A backup order costs $5,000 and fully prevents a $100,000 loss from lateness. Should you buy it?
> 3. Name one thing in your grid that you would challenge before trusting that answer.

> [!check]- Answer & Why  
> **Explain.** A rate above zero still produces clean records some of the time, so seeing one cannot eliminate that rate. Each added success multiplies a candidate's likelihood by $(1-r)$. Higher rates have a smaller multiplier, so they lose weight faster.
>
> **1.** The likelihoods are 1, 0.349 and 0.028, for a total of 1.377. The posterior is about **72.6%, 25.3% and 2.1%**. The chance of a late shipment is $0.253(0.10) + 0.021(0.30) \approx 0.031$, or **3.1%**.
>
> **2.** The flip point is $5{,}000 / 100{,}000 = 5\%$. Since 3.1% is below it, this grid says **do not buy**. The expected loss without backup is about $3,100, compared with a $5,000 cost. A nonzero risk does not automatically justify paying for protection.
>
> **3.** Challenge the coarse grid: it puts one third of the prior on a supplier that is **never** late. With equal weights on every whole percent from 0% to 30%, the chance of lateness is about 7.4%. That is above 5%, so the choice flips to **buy**.
>
> A sound memo therefore states its grid and prior, justifies them from comparable suppliers, and reports that the decision is sensitive to them. You could also challenge whether the 10 shipments resemble future ones, for example if none occurred during a busy season.

### Retention Anchors

**Core primitives**

- **Grid of candidate rates:** a list of possible true failure rates, each given a prior weight.
- **Posterior spread:** how belief is shared across those rates after the evidence.
- **Zero observed failures:** a record with $k = 0$, whose likelihood under rate $r$ is $(1-r)^n$.

**Causal edges**

- Higher candidate rate → clean record less likely → more weight removed.
- More clean trials → weight shifts further toward low rates.
- One observed failure → the 0% candidate is eliminated.
- Different grid or prior → possibly a different posterior → possibly a different decision.

**Boundary conditions**

- The update assumes the trials share one failure rate and do not affect one another.
- Test conditions must resemble the conditions you care about.
- A rate left off the grid gets no weight, however much evidence arrives.
- The weight on exactly 0% depends strongly on how the grid is built. Report the weight above a meaningful limit and the chance the next trial fails.

**One sentence to keep:** "We have seen no failures" is a statement about the record; "it does not fail" is a much stronger statement that the record alone has not earned.

## Chapter 4 Synthesis: Bayesian Updating from Counts

One idea runs through this chapter: **keep the possibilities that could have produced what you saw, and weight each by how readily it would have produced it.** Counting alarms, using Bayes' rule, multiplying odds and reweighting failure rates are all versions of this.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    RC["Reference class<br/>Which cases are like this one?"] --> PR["Prior P(H)"]
    DR["Detection rate P(E|H)"] --> LR["Likelihood ratio<br/>P(E|H) / P(E|not H)"]
    FA["False-alarm rate P(E|not H)"] --> LR
    PR --> UP["Update<br/>posterior odds = prior odds x LR"]
    LR --> UP
    CT["Count tree or Bayes' rule<br/>real alarms / all alarms"] -. "same calculation" .-> UP
    UP --> PO["Posterior P(H|E)"]
    PO --> NEW{"Next report:<br/>new observation or echo?"}
    NEW -- "Adds something new" --> AGAIN["Posterior becomes the prior<br/>Apply what this report adds"]
    NEW -- "Pure copy, LR = 1" --> SAME["Belief stays put"]
    AGAIN --> UP
    GRID["Grid of failure rates<br/>each with a prior weight"] --> W["Reweight each rate by<br/>how likely it made the record"]
    REC["Short record<br/>of trials"] --> W
    W --> SPR["Posterior spread"]
    SPR --> NEXT["Chance the next trial fails"]
    PO --> DEC{"Above or below<br/>break-even?"}
    NEXT --> DEC
    COST["Cost of acting vs<br/>loss from missing"] --> DEC
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when you ask... | Use the second when you ask... | Failure mode |
| --- | --- | --- | --- |
| $P(E \mid H)$ vs $P(H \mid E)$ | "If the problem is real, how often do I see this sign?" | "I see the sign. How likely is the problem?" | Reading a 90% detection rate as a 90% chance of a problem |
| False-alarm rate vs share of alarms that are false | "Of the **non-problems**, how many get flagged?" | "Of the **flags**, how many are non-problems?" | Thinking a 5% false-alarm rate means only 5% of alarms are wrong |
| Detection rate vs likelihood ratio | "How often does the sign catch real cases?" | "How much more often does the sign appear when the claim is true than when it is false?" | Calling a sign strong when it is just as common without the problem |
| Probability vs odds | "What share of all cases?" | "How many cases for, per case against?" | Multiplying a probability by the LR. Convert first: odds $o$ means probability $o/(1+o)$ |
| New observation vs echo | Someone looked separately, so apply $LR_{2 \mid 1}$ | Someone repeated the first report, so the LR is 1 | Counting copies and growing confident for no reason |
| Two-claim update vs grid of rates | The question is yes or no: is there a problem? | The question is "how often does it fail?" | Treating "no failures yet" as "failure rate is 0%" |
| Posterior vs decision | "How likely is it?" | "Is it likely enough to act, given the costs?" | Ignoring a 10% risk because it is below 50% |

### Interleaved Practice Set

Before opening each answer, decide which tool fits: counts, odds, an echo check or a grid.

> [!question] Problem 1: Three red lights  
> 2% of shipments have a count error. A scanner flags 90% of shipments with errors and 6% of correct ones. A shipment is flagged. The flag then appears on a dashboard and in a supervisor's email, both fed by that one scan.
>
> A manual check costs $200 and would catch any error. A missed error costs $2,000. How likely is an error, and should you check?

> [!check]- Answer & Why  
> **Count 5,000 shipments.** 100 have errors and 90 of those are flagged. 4,900 are correct and 294 of those are flagged.
>
> $$
> P(\text{error} \mid \text{flag}) = \frac{90}{90 + 294} = \frac{90}{384} \approx 23\%
> $$
>
> **The echoes add nothing.** There was one scan, so there is one update. Counting it three times would multiply the prior odds by $15^3$ and give about 99%.
>
> **Check the shipment.** Break-even is $200 / 2{,}000 = 10\%$, and 23% is above it. The error is still unlikely, but checking is worth it.

> [!question] Problem 2: Ten clean runs, then a failure  
> A new process has one of three failure rates: 0%, 10% or 30%, equally likely at the start. It runs 10 times with no failures. Your rule is to launch only if the chance that the next run fails is below 5%.
>
> 1. Do you launch?
> 2. Before launch, an 11th run fails. What now?

> [!check]- Answer & Why  
> **1. Weight each rate by the chance of 10 clean runs.**
>
| Rate | Likelihood | Posterior |
| --- | --- | --- |
| 0% | 1 | 72.6% |
| 10% | $0.9^{10} \approx 0.349$ | 25.3% |
| 30% | $0.7^{10} \approx 0.028$ | 2.1% |
>
> Chance the next run fails: $0.253(0.10) + 0.021(0.30) \approx 3.1\%$. **Launch** under the rule. This is not proof of a 0% rate, and the 72.6% depends on how the grid was built.
>
> **2. Yesterday's posterior is now the prior.** Multiply each weight by the chance of a failure, then rescale. The 0% rate drops out, leaving about 80% on 10% and 20% on 30%. The next-run failure chance is about **14%**, so **do not launch**.

> [!question] Problem 3: The demo that "fits"  
> A colleague says, "70% of successful launches had a live demo, and ours has one. That supports success." You learn that 84% of failed launches also had a demo. Overall, 20% of launches succeed. What should you now believe?

> [!check]- Answer & Why
>
> $$
> LR = \frac{0.70}{0.84} = \frac{5}{6}
> $$
>
> Prior odds are $1:4$. Posterior odds are $\frac{1}{4} \times \frac{5}{6} = \frac{5}{24}$, so the probability is $5/29 \approx 17\%$.
>
> The demo **lowers** the chance from 20% to 17%. It is common among successes but even more common among failures. This does not show that demos cause failure.

> [!question] Problem 4: Which starting point?  
> A login monitor flags 95% of break-ins and 5% of normal logins. Among all logins, 1 in 1,000 is a break-in. Among logins from a new country, 1 in 20 is. A new-country login is flagged. One analyst says the chance of a break-in is about 2%, another says 50%. Who is right?

> [!check]- Answer & Why  
> The LR is $0.95 / 0.05 = 19$.
>
> - Using all logins: odds $\frac{1}{999} \times 19$, or about **1.9%**.
> - Using new-country logins: odds $\frac{1}{19} \times 19 = 1$, or **50%**.
>
> **50% is the better answer**, provided the 95% and 5% rates also hold for new-country logins.
>
> Check one thing: does the monitor flag logins *because* they come from a new country? If so, you would be using the same clue twice, once in the prior and again in the flag. You would then need the flag rates measured among new-country logins only.

### Novel Transfer Challenge

> [!question] The silent pond  
> A developer wants to drain a pond. Before any survey, you put the chance that a protected frog still lives there at 60%. If frogs are present, a night visit hears them 30% of the time. If they are absent, nothing is ever heard by mistake.
>
> Five visits on separate nights hear nothing. Assume these visits are independent, given whether frogs are present. Delaying the work costs $5,000 and avoids any harm. Draining a pond that still has frogs costs $50,000.
>
> 1. How likely is it that frogs are present? Should the developer drain?
> 2. How many silent nights in total would justify draining?
> 3. You then learn that all "five visits" were five volunteers on the **same cold night**, when frogs might all stay quiet. What changes?

> [!check]- Answer & Why  
> **1. Silence is evidence, with a likelihood under each claim.**
>
> - If frogs are present, five silent nights have probability $0.7^5 \approx 0.168$.
> - If frogs are absent, the probability is 1.
>
> So the LR is about 0.168. Prior odds are $60:40 = 1.5$, and posterior odds are $1.5 \times 0.168 \approx 0.252$. The chance frogs are present is about **20%**.
>
> Break-even is $5{,}000 / 50{,}000 = 10\%$. Since 20% is higher, **do not drain yet**, even though the frogs are probably gone.
>
> **2. Eight silent nights.** Seven leave the chance at about 11%. Eight bring it to about 8%, below break-even.
>
> **3. The five reports share one condition: the cold night.** Their silences are not separate pieces of evidence. If the cold made all five outcomes move together completely, they count as at most one visit. With an ordinary 30% detection rate, that would give odds of $1.5 \times 0.7 = 1.05$, or about **51%**.
>
> A cold night probably has a detection rate below 30%. That makes the silence weaker still and leaves the chance somewhere between 51% and the original 60%. Survey again on separate, suitable nights.
>
> **What you combined:** zero observed events, likelihood ratios, echoes and a break-even decision.

**Before writing any conclusion, ask:** Which group am I starting from? How often would I see this if I were wrong? Who actually looked? What would it cost to be wrong?


# Ergodicity: One Life Is Not the Average

## Crowd Average Versus Lifetime Average

## Crowd Average Versus Lifetime Average

### Advance Organizer

You can already compute an expected value. This unit asks a question that the number alone does not answer: **average over whom?**

| You have | This unit adds | Coming next |
| --- | --- | --- |
| Mean, median, expected value, the ruin bet | Two different directions of averaging, and when they agree | How money grows along one path |

**Refresher:** in *The Ruin Bet*, a bet had a great average while most of the individual players shrank.

The problem this solves: a memo says "this strategy returns 5% on average." That may be true across many separate people and still badly describe the one person or company that has to live through it repeatedly.

> [!question] Entry Prediction  
> Ana starts with $100. A fair coin is flipped. **Heads** raises her money by 50%. **Tails** cuts it by 40%. All her money rides on every flip.
>
> If 1,000 people each play **once**, their average ends at $105.
>
> Ana now plays **100 rounds** alone. Which result is most likely?
>
> - A. About $13,000
> - B. About $100
> - C. Under $1
>
> Write down your choice and your confidence (for example, 70%) before opening the answer.

> [!check]- Answer & Why  
> **C.** The chance of ending under $1 is about 54 in 100. The chance of ending with even $100 or more is only about 14 in 100.
>
> The figure in A is real: it is the average money across a huge crowd after 100 rounds ($100 \times 1.05^{100} \approx 13{,}150$). A small number of very lucky players hold enough to pull that average up.
>
> If you chose A or B with high confidence, record that gap. Feeling sure did not make the answer right.

### Intuition to Formalism (Concreteness Fading)

#### Two ways to collect many flips

You can gather many results from this game in two ways.

- **Many copies, one round:** line up many copies of Ana and let each flip once. Then **average across people**.
- **One person, many rounds:** let a single Ana flip again and again. Then **average along time**.

In the second case the **pile carries forward**: whatever one flip leaves is what the next flip acts on.

<!-- tapestry-visual:start id=ch05.it01.v1 -->
![On the left, a row of copies of one person flip coins simultaneously and end with taller or shorter coin piles, bracketed together. On the right, the same person alone flips repeatedly along a path, the coin pile changing at each step and generally shrinking.](Attachments/ch05_it01_v1.jpg)
*Across people at one moment, or along one person's life: two different averages.*
<!-- tapestry-visual:end id=ch05.it01.v1 -->

#### Worked example 1: the crowd

Take 1,000 copies of Ana, each with $100, each flipping once.

| Step | Calculation | Why this step |
| --- | --- | --- |
| Split the crowd | 500 heads, 500 tails | A fair coin gives about half of each in a large crowd |
| Heads group | $500 \times 150 = 75{,}000$ | Each winner's $100 was multiplied by 1.5 |
| Tails group | $500 \times 60 = 30{,}000$ | Each loser's $100 was multiplied by 0.6 |
| Average | $(75{,}000 + 30{,}000) / 1{,}000 = 105$ | Share the total equally over all people |

The average dollar change is **+$5** in that round. This matches the expected value.

#### Worked example 2: one life

Now follow one Ana for 10 rounds. A fair coin's long-run proportion of heads is one half, so we pick a path with 5 heads and 5 tails. We alternate them to keep the arithmetic easy to follow. Real flips would come in irregular streaks.

| Round | Flip | Money before | Money after |
| --- | --- | --- | --- |
| 1 | Heads | $100.00 | $150.00 |
| 2 | Tails | $150.00 | $90.00 |
| 3 | Heads | $90.00 | $135.00 |
| 4 | Tails | $135.00 | $81.00 |
| 5 | Heads | $81.00 | $121.50 |
| 6 | Tails | $121.50 | $72.90 |
| 7 | Heads | $72.90 | $109.35 |
| 8 | Tails | $109.35 | $65.61 |
| 9 | Heads | $65.61 | $98.42 |
| 10 | Tails | $98.42 | $59.05 |

Her average dollar change per round is the total change divided by the number of rounds:

$$
\frac{59.05 - 100}{10} \approx -4.10
$$

The crowd's average change was **+$5**. Ana's own average change is **−$4.10**. They do not even have the same sign.

On longer paths, Ana's figure creeps toward zero because she has little left to lose. It does not climb toward +$5.

#### Picture it: two rounds as a tree

```mermaid
flowchart LR
    S["Start $100"] -->|"Heads 0.5"| H["$150"]
    S -->|"Tails 0.5"| T["$60"]
    H -->|"Heads 0.5"| HH["$225"]
    H -->|"Tails 0.5"| HT["$90"]
    T -->|"Heads 0.5"| TH["$90"]
    T -->|"Tails 0.5"| TT["$36"]
```

Each of the four paths has chance $0.5 \times 0.5 = 0.25$.

- **Mean of the four endings:** $(225 + 90 + 90 + 36)/4 = 110.25$
- **Median:** $90
- **Paths ending below the start:** 3 out of 4

The one large ending, $225, lifts the mean above what most paths receive.

#### The abstract rule

An **ensemble** is a large group of copies facing the same situation. The **ensemble average** is taken across that group at the same point in the game:

$$
\text{ensemble average} = \frac{\text{sum of the quantity over all players}}{\text{number of players}}
$$

The **time average** is taken for one player, over a long run of rounds:

$$
\text{time average} = \frac{\text{sum of the quantity over all of one player's rounds}}{\text{number of rounds}}
$$

A quantity is **ergodic** when, in the long run, one player's time average matches the ensemble average. It is **non-ergodic** when they differ. In Ana's game, the dollar change per round is non-ergodic.

A useful screening question:

> **Does the result of one round change what is at stake in the next?**

If yes, do not assume the crowd average describes one life. This question is a warning light, not a proof either way.

#### Faded example: your turn

> [!question] Fill the blanks  
> Start with $100, all of it riding each round. Heads raises money 20%. Tails cuts it 20%. The coin is fair.
>
> 1. Crowd, one round: $(\_\_ + \_\_)/2 = \_\_$
> 2. One life, heads then tails: $100 \times __ \times __ = __$
> 3. One life, 10 rounds, alternating: money $= \_\_$
> 4. Does the crowd average describe this life?

> [!check]- Answer & Why
>
> 1. $(120 + 80)/2 = 100$. Across the crowd, the average change is zero.
> 2. $100 \times 1.2 \times 0.8 = 96$. The 20% loss is taken from $120, so it removes $24, more than the $20 gained.
> 3. Five such pairs: $100 \times 0.96^5 \approx 81.54$, an average change of about −$1.85 per round.
> 4. No. The crowd average stays flat while this life shrinks. A "fair on average" game can still wear down one repeated player.

### First-Principles Mechanism & Misconceptions

#### Why the two averages separate

In the crowd, the gain and the loss happen to **different people**, and each is measured on a fresh $100. A $50 gain and a $40 loss net to +$10 across two people.

In one life, they happen to the **same pile, one after the other**. After winning, Ana has $150, so the 40\% loss now takes $60. That is more than the $50 she won.

Money also does not move between the copies. Another player's $225 raises the crowd average but pays none of Ana's bills.

#### Misconception check

> [!question] Predict, then test  
> A colleague says: "The expected value is +5% per round. Expected value is a long-run average, so if I keep playing, my money will grow about 5% a round."
>
> Where exactly does this argument break?

> [!check]- Refute and Repair  
> **Refute:** Ana's path had heads half the time, exactly the long-run proportion, and her money still fell from $100 to $59.05.
>
> **Repair:** The expected value correctly describes the average over many separate players. When you learned it through repeated plays, what made one player's long run match it was that every play had the **same stakes**. Here the dollar stakes change with each result, so that link is gone.
>
> A safer sentence: "Across many separate players the average rises 5% a round. What happens to one player who keeps everything riding needs its own calculation."

#### Boundary conditions

- **Ergodic is about a quantity, not a whole game.** On Ana's path, the share of heads is one half, the same as across a crowd. Her percentage figures also average +5%, since $(5 \times 50 - 5 \times 40)/10 = 5$. Her money still fell. Ask which quantity the memo is averaging.
- **Ergodic does not mean good.** A repeated flat bet that loses on average can be ergodic. The crowd and the individual then agree that it loses.
- **Non-ergodic does not mean you lose.** It means the crowd average cannot be assumed to describe one life. Case C below still grows.
- **Short runs are noisy.** Even when a quantity is ergodic, 10 rounds can land far from the average. The match is a long-run statement.

### Contrasting Cases

- **A, all-in weak:** heads multiplies money by 1.5, tails by 0.6. Start $100.
- **B, flat stake (the non-example):** heads pays $50, tails costs $40, whatever you hold. Start $100,000, so 10 rounds cannot force you out.
- **C, all-in strong:** heads multiplies money by 2, tails by 0.8. Start $100.

Each "one life" below has 5 heads and 5 tails, alternating.

| After 10 rounds | A | B | C |
| --- | --- | --- | --- |
| Crowd average money | $162.89 | $100,050 | $2,892.55 |
| One life's money | $59.05 | $100,050 | $1,048.58 |
| Change per round, crowd average | +$6.29 | +$5.00 | +$279.26 |
| Change per round, one life | −$4.10 | +$5.00 | +$94.86 |
| Dollar change ergodic? | No | Yes | No |

**What separates them:** A and B have the same first-round expected gain of +$5 on a $100 bet. They differ in whether past results resize the next bet. C shows that a life can grow and still fall far short of the crowd average.

In B, the table illustrates the match with one balanced path. The general reason is that every round offers the same dollar bet, so over a long run the share of heads and tails settles the average change near +$5.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain how a crowd can average a gain while a single all-in player loses money.

> [!check]- Answer & Why  
> In the crowd, wins and losses fall on different people, each starting from the same amount, and a few large winners raise the average. In one life, each result acts on what the previous result left, so a loss after a win is taken from a bigger pile. The crowd's gains are never transferred to the individual.
>
> A complete answer mentions both **different people versus the same pile** and **results carrying forward**.

> [!question] 2. Discrimination  
> Ergodic or not, for the quantity named?
>
> - (a) A player with large savings pays the same $10 to roll a die each day, with fixed prizes. Quantity: dollar change per day.
> - (b) A founder puts the company's entire value into each new product launch, which multiplies that value up or down. Quantity: change in company value.
> - (c) A fair coin is flipped repeatedly. Quantity: share of heads.

> [!check]- Answer & Why
>
> - (a) **Ergodic.** Every day offers the same stakes, and large savings keep the player from being forced out over an ordinary run. An extremely long losing run would break that condition.
> - (b) **Non-ergodic.** Each launch acts on the value left by earlier launches. Averaging many founders who launch once does not describe one founder who keeps going.
> - (c) **Ergodic.** The long-run share for one coin matches the share across many coins flipped once.

> [!question] 3. Novel transfer: judge the memo  
> "Each year we commit the client's whole account. It gains 80% or loses 60%, with equal chance. The average return is +10% a year, so over ten years a client should expect about 2.6 times their money."
>
> Evaluate the claim using a starting account of $100.

> [!check]- Answer & Why  
> **The average is right, but the conclusion about a client is wrong.**
>
> - Crowd, one year: $(180 + 40)/2 = 110$, which is +10%.
> - Crowd, ten years: $100 \times 1.1^{10} \approx 259$, the "2.6 times".
> - One client, one gain then one loss: $100 \times 1.8 \times 0.4 = 72$.
> - One client, five such pairs: $100 \times 0.72^5 \approx 19.35$.
>
> Counting all 1,024 equally likely ten-year paths, about 83 in 100 end below $100. The memo averages across many clients and then promises the result to one. Ask it to report what typically happens to a single account over the full ten years, including the median ending.

> [!question] 4. Spiral link: mean and median  
> In Case C, the four two-round endings are $400, $160, $160 and $64. Find the mean and median. Which one is the ensemble average? Is the median the same thing as a time average?

> [!check]- Answer & Why  
> Mean: $784/4 = 196$. Median: $160.
>
> The **mean is the ensemble average**, because it adds across all players at the same point and divides by their number.
>
> The median is **not** a time average. It still describes a crowd at one moment, namely its middle member. A time average follows one player across many rounds. Here the median is a useful hint that the mean sits above what most players get.

### Retention Anchors

**Primitives**

- **Ensemble average:** across many players, at the same point.
- **Time average:** one player, across many rounds.
- **Ergodic:** the two match in the long run, for a stated quantity. **Non-ergodic:** they differ.

**Causal edges**

- Results resize the next stake → one life can separate from the crowd average.
- Same stakes every round, with no forced exit → one player's long-run dollar change matches the expected value.
- A few very large endings → the crowd mean can rise while most players fall.

**Refuted**

- ~~"The population average is what one person will get over time."~~ Check whether the two averages match before using one for the other.

**Memo question:** *Average over whom, of what quantity, and does this decision-maker live the crowd or one path?*

## Growth Along One Path

## Growth Along One Path

### Advance Organizer

**Where you are:** Chapter 5 (Ergodicity: One Life Is Not the Average), second unit.

**What you bring:**

- From ch05.it01: the average across a crowd at one moment can differ from what one player gets across a lifetime of rounds.
- From ch00.it02: repeated percentage changes are repeated multiplications, and a root undoes a repeated multiplication.

**The problem this unit solves:** A memo says, "This strategy returns 5% per round on average." You need one number that says whether **one player, repeating it,** typically grows or shrinks. By the end you can compute that number from a count of wins and losses.

**Default assumptions:** The coin is fair, everything you have is at stake each round, and you add or withdraw nothing. You will test what happens when the last assumption breaks.

> [!question] Entry Prediction  
> You start with $100. Each round a fair coin is flipped. A win multiplies your money by 1.5 (+50%). A loss multiplies it by 0.6 (−40%). You play 100 rounds. Roughly what does the **median** player hold at the end?
>
> A) About $13,000  
> B) About $600  
> C) About $100  
> D) Under $1
>
> Commit to a letter and a one-line reason.

> [!check]- Answer & Why  
> **D, about $0.52.**
>
> - **A** is close to the *mean* across all players. A few very lucky players pull it up.
> - **B** adds 5% of the starting $100 each round. Your money is multiplied, not topped up by a fixed amount.
> - **C** assumes a win and a loss cancel. They do not, because 1.5 × 0.6 = 0.9.
> - **D** follows from 50 wins and 50 losses, which is 50 pairs, each multiplying by 0.9.

---

### Concrete-to-Abstract Model

#### The grounded case: two rounds

Here is every path through two rounds of the bet. Each of the four paths has probability 1/4.

```mermaid
flowchart LR
    S["Start $100"] -->|"win x1.5"| W["$150"]
    S -->|"loss x0.6"| L["$60"]
    W -->|"win x1.5"| WW["$225"]
    W -->|"loss x0.6"| WL["$90"]
    L -->|"win x1.5"| LW["$90"]
    L -->|"loss x0.6"| LL["$36"]
```

Read the four endings two ways:

| Question | Calculation | Result |
| --- | --- | --- |
| What is the mean across all paths? | (225 + 90 + 90 + 36) / 4 | $110.25 |
| What is the median? | the middle of 36, 90, 90, 225 | $90 |

The mean is 100 × 1.05 × 1.05, so the "5% per round" claim is true **for the crowd**. Yet three of the four paths end below $100.

#### First observation: order does not matter

Compare the two middle paths:

- Win then loss: 100 × 1.5 × 0.6 = 90
- Loss then win: 100 × 0.6 × 1.5 = 90

Multiplication gives the same result in any order. This is the **irrelevance of win-loss order**: when every round multiplies your whole amount, only the **number** of wins and the **number** of losses decide where you end.

$$
\text{final} = \text{start} \times 1.5^{W} \times 0.6^{L}
$$

Here $W$ is the count of wins and $L$ is the count of losses.

#### Second observation: one number per round

The **per-round growth factor** is the single multiplier that, applied every round, lands exactly where your actual mix of wins and losses lands. (Textbooks call it the *geometric mean*.)

One win and one loss multiply to 0.9 over two rounds. So we need a number $g$ with $g \times g = 0.9$:

$$
g = \sqrt{0.9} \approx 0.949
$$

In a long run, the share of wins tends to settle near one half. The typical path therefore behaves like repeated win-loss pairs, losing about **5.1% per round**.

So the bet has two different numbers:

- **Ensemble average** factor (across many players, one round): (1.5 + 0.6) / 2 = **1.05**
- **Time average** factor (one player, across many rounds): **0.949**

They differ, so this process is **non-ergodic**: the crowd's figure does not describe one life.

#### Third observation: the swing causes the gap

Every bet below has the **same average factor, 1.05**. Only the size of the swing changes.

| Win / loss | Win factor × loss factor | Per-round factor | Gap below 1.05 | Typical path |
| --- | --- | --- | --- | --- |
| +5% / +5% | 1.1025 | 1.050 | 0.000 | grows |
| +25% / −15% | 1.0625 | 1.031 | 0.019 | grows |
| +50% / −40% | 0.90 | 0.949 | 0.101 | shrinks |
| +70% / −60% | 0.68 | 0.825 | 0.225 | shrinks |

**Volatility drag** is that gap: how far the per-round factor falls below the average factor because results swing. ("Volatility" means how widely results swing.)

#### The invariant

For two equally likely outcomes, write the factors as $m + s$ and $m - s$, where $m$ is the average factor and $s$ is the swing on each side. Then:

$$
(m+s)(m-s) = m^2 - s^2
$$

So the per-round factor is $\sqrt{m^2 - s^2}$. For our bet, $\sqrt{1.05^2 - 0.45^2} = \sqrt{0.9}$.

Any swing above zero subtracts something, and a bigger swing subtracts more.

**Why, causally:** a loss shrinks the amount that the next win works on. After a 40% loss you have 0.6 of your money. Getting back requires multiplying by 1 / 0.6 ≈ 1.667, a gain of 67%. A 50% gain is not enough.

---

### Worked → Faded Practice + Misconception Repair

#### The procedure

```mermaid
flowchart TD
    A["1. Turn percentages into factors"] --> B["2. Count wins and losses in a typical cycle"]
    B --> C["3. Multiply all factors in the cycle"]
    C --> D["4. Take the root: one per round in the cycle"]
    D --> E{"5. Compare with 1"}
    E -->|"above 1"| F["Typical path grows"]
    E -->|"below 1"| G["Typical path shrinks"]
    E -->|"equal to 1"| H["Typical path holds level"]
```

#### Worked example: unequal chances

**Bet:** with probability 2/3 you gain 20%, and with probability 1/3 you lose 30%. You start with $100 and play 30 rounds.

| Step | Work | Why this step |
| --- | --- | --- |
| 1. Factors | 1.2 and 0.7 | A percentage change is a multiplier. |
| 2. Cycle | 2 wins, 1 loss | In natural frequencies, 2 of every 3 rounds are wins. |
| 3. Multiply | 1.2 × 1.2 × 0.7 = 1.008 | This is what one typical cycle does to your money. |
| 4. Root | cube root of 1.008 ≈ 1.0027 | Three rounds made the cycle, so take the third root. |
| 5. Verdict | above 1, so it grows, barely | About +0.27% per round. |

On a calculator or in Python, the cube root is `1.008 ** (1/3)`.

**Check against the average:** (1.2 + 1.2 + 0.7) / 3 ≈ 1.033.

| After 30 rounds | Calculation | Amount |
| --- | --- | --- |
| Typical path (10 cycles) | 100 × 1.008¹⁰ | about $108 |
| Mean across players | 100 × 1.0333³⁰ | about $267 |

Volatility drag does not always turn growth into loss. Here it removes most of the growth and leaves a little.

#### Faded step 1: finish the calculation

**Bet:** equally likely +40% or −30%. You play 40 rounds from $100.

- Step 1: the factors are 1.4 and 0.7.
- Step 2: the cycle is 1 win and 1 loss.
- Steps 3 to 5: **yours.** Then give the typical amount after 40 rounds and the average factor.

> [!check]- Answer & Why
>
> - Step 3: 1.4 × 0.7 = 0.98
> - Step 4: √0.98 ≈ 0.990, because the cycle has two rounds
> - Step 5: below 1, so the typical path shrinks about 1% per round
> - After 40 rounds there are 20 cycles: 100 × 0.98²⁰ ≈ **$66.76**
> - The average factor is (1.4 + 0.7) / 2 = **1.05**
>
> The average says +5% per round, while the typical player has lost a third. If you used 0.98⁴⁰, you applied the two-round factor to every single round.

#### Faded step 2: produce the code

Write this yourself before opening the answer. Complete the function so that it returns the per-round growth factor.

```python
def per_round_factor(win_factor, loss_factor, wins, losses):
    # your lines here

print(per_round_factor(1.5, 0.6, 1, 1))   # expect about 0.949
```

Then write a `for` loop that starts at 100 and applies the factors `[1.5, 0.6, 0.6, 1.5]` one at a time. Predict the result before you run it.

> [!check]- Answer & Why
>
> 
>
```python
def per_round_factor(win_factor, loss_factor, wins, losses):
    total = win_factor ** wins * loss_factor ** losses
    return total ** (1 / (wins + losses))

print(per_round_factor(1.5, 0.6, 1, 1))

wealth = 100
for factor in [1.5, 0.6, 0.6, 1.5]:
    wealth = wealth * factor
print(wealth)
```
>
> - `**` handles both the repeated multiplication and the root.
> - The parentheses in `1 / (wins + losses)` matter. The root must cover **all** rounds in the cycle.
> - The loop gives 81 (perhaps with tiny rounding digits), which is 100 × 0.9 × 0.9. Shuffle the list and it stays 81.

#### Misconception repair

> [!warning] "A positive average return guarantees long-run growth"  
> **What is true in it:** the mean across many players really does grow. In the +50% / −40% bet, the mean after 100 rounds is about $13,000.
>
> **Where it breaks:** you are one player, and your rounds multiply one another. The same bet leaves the median player with about $0.52. Only about 14 players in 100 finish ahead at all.
>
> **Repair rule:** do not **add** the returns and divide. **Multiply** the factors over a typical cycle, take the root, and compare with 1.

#### Where the rule stops

Order stops being irrelevant if you withdraw a fixed amount. Take out $20 after each of two rounds:

| Order | Round 1, then withdraw | Round 2, then withdraw | End |
| --- | --- | --- | --- |
| Win, loss | 150 − 20 = 130 | 78 − 20 = 58 | $58 |
| Loss, win | 60 − 20 = 40 | 60 − 20 = 40 | $40 |

An early loss hurts more here, because the withdrawal then takes a larger share of what is left.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A colleague says: "Wins and losses are equally likely, and the win (+50%) is bigger than the loss (−40%). Play long enough and you must come out ahead." Explain the error in three sentences, using a starting amount of $100.

> [!check]- Answer & Why  
> A sound answer: "The loss applies to your whole amount, including what you just won, so $100 goes to $150 and then to $90. In the other order it goes to $60 and then to $90. Each typical win-loss pair therefore multiplies your money by 0.9, so repeating it shrinks you."
>
> **Why this works:** it names the mechanism (each change acts on a new base). Saying only "averages are misleading" names no cause.

> [!question] 2. New case: the memo  
> A trading cooperative puts **all** its capital into each season's purchase. The memo reads: "Three seasons in four we gain 30%. One season in four we lose 60%. The average return is positive, so reinvesting everything will grow the cooperative." Assume these chances are well founded.
>
> Calculate the average factor and the per-round factor. Give the typical result of $100 after 20 seasons, and write your verdict in one sentence.

> [!check]- Answer & Why
>
> - Average factor: (3 × 1.3 + 0.4) / 4 = **1.075**, or +7.5%
> - Typical cycle: 1.3³ × 0.4 = **0.8788**
> - Per-round factor: 0.8788^(1/4) ≈ **0.968**, about −3.2% per season
> - After 20 seasons (5 cycles): 100 × 0.8788⁵ ≈ **$52**
> - The mean across many such cooperatives: 100 × 1.075²⁰ ≈ $425
>
> **Verdict:** "The average is correct for a crowd of cooperatives, but one cooperative reinvesting everything should typically expect to shrink to about half in 20 seasons."
>
> **Why it is a trap:** winning three times in four feels safe. The count of wins does not decide the matter alone, because the size of the one loss outweighs the three gains once multiplied.

> [!question] 3. Predict without full calculation  
> Two players play the +50% / −40% bet for 10 rounds. Ana wins the first 5 and loses the last 5. Ben loses the first 5 and wins the last 5. Who ends with more, and would your answer hold if both withdrew $10 after every round?

> [!check]- Answer & Why  
> With no withdrawals they **tie**: both have 5 wins and 5 losses, so each ends with 100 × 0.9⁵ ≈ $59.
>
> With fixed withdrawals the tie is **not** guaranteed, and **Ana ends ahead**. Her early wins build a larger amount, so each early $10 takes a smaller share of it. Order is irrelevant only when every step is a multiplication.

---

### Retention Anchors

**Core primitives**

- **Per-round growth factor:** (product of all factors in a typical cycle) raised to 1 / (number of rounds).
- **Volatility drag:** average factor minus per-round factor, caused by the swing.
- **Irrelevance of order:** with pure multiplication, only the counts of wins and losses matter.

**Causal edges**

- Loss shrinks the base → the next gain works on less → recovery needs a larger percentage.
- Bigger swing at the same average → bigger drag → lower per-round factor.
- Per-round factor below 1 → the typical path shrinks, even when the mean across players grows.

**Anchor numbers**

- +50% / −40%: average **1.05**, one path **0.949**.

**Boundary conditions**

- Applies when each round multiplies your whole amount.
- Fixed withdrawals or top-ups make order matter.
- $\sqrt{m^2 - s^2}$ applies only to two equally likely outcomes. For other chances, use cycle counts.
- The typical path is not a promise. Some players still finish far ahead.

**Memo reflex:** when you read "average return", ask: *average across whom, and what happens to one player who repeats it?*

**Next:** ch05.it03, Ruin and Repeated Exposure.

## Ruin and Repeated Exposure

## Ruin and Repeated Exposure

### Advance Organizer

**Where you are.** This is Chapter 5, on why one life is not the average of many lives.

**What you bring.**

- **Crowd average versus lifetime average:** what happens across many players in one round can differ sharply from what happens to one player across many rounds.
- **Paths:** you multiply probabilities along a path and add across separate paths.

**The problem this solves.** A risk memo says, "The chance of disaster is only 1% per year." The system it describes will run for decades. You need to work out what that sentence means over the whole period being decided on.

Four terms you will use:

| Term | Plain meaning |
| --- | --- |
| **Exposure** | One occasion on which the bad event can happen, such as a year, a launch or a step |
| **Absorbing state** | A situation you can enter but can never leave |
| **Survival probability** | The chance you have *not yet* been caught after a given number of exposures |
| **Cumulative risk** | The chance the event has happened *at least once* over all those exposures |

### Entry Prediction

> [!question] Commit before reading on  
> A flood barrier protects a town's historic quarter. Each year there is a 1% chance that a flood gets over it and destroys the quarter for good. The barrier is meant to serve for 50 years.
>
> What is the chance the quarter is destroyed at some point in those 50 years: **about 1%, 10%, 40% or 50%**?
>
> Write your answer, one sentence on *why*, and your confidence level (0 to 100%).

> [!check]- Answer & Why  
> **About 40%** (more precisely, 39.5%).
>
> - **1%** answers a question about one year. The decision covers 50.
> - **10%** senses that risk builds up but guesses the amount.
> - **50%** adds 1% fifty times. Addition counts some futures that cannot occur, such as destroying a quarter that is already gone.
>
> If you were very confident and wrong, note that for your calibration record. Feeling sure did not make the answer right.

### Concrete-to-Abstract Model

#### Step 1: The concrete case

A walker must take 50 steps across a frozen lake. The surface looks the same everywhere, but some patches are thin. Suppose each step has a 1% chance of breaking through.

Any single step is very likely to be fine. But the crossing succeeds only if **every** step is fine. If the walker falls at step 12, steps 13 to 50 never happen.

<!-- tapestry-visual:start id=ch05.it03.v1 -->
![Cutaway of a frozen lake showing a walker, a trail of safe footprints, hidden thin patches ahead, another trail ending at a hole, and the far shore.](Attachments/ch05_it03_v1.jpg)
*Safe steps do not build up protection: one break ends the crossing.*
<!-- tapestry-visual:end id=ch05.it03.v1 -->

**How the picture maps to the idea:**

- Each **step** is one exposure.
- A **hidden thin patch** is the small chance attached to each exposure.
- The **hole** is the absorbing state.
- The **far shore** is the end of the period you care about.

**Where the analogy breaks:** a real walker can test the ice, learn its look and change route. Our simple model gives every step the same 1% chance, whatever happened before. Real catastrophes also differ in that some can be recovered from. The model applies in full only when there is no way back.

#### Step 2: Draw the paths

Shorten the lake to three steps. Each fork is a chance event.

```mermaid
flowchart LR
    S((Step 1)) -->|0.01| F1["Fell at step 1: 0.01"]
    S -->|0.99| A((Step 2))
    A -->|0.01| F2["Fell at step 2: 0.0099"]
    A -->|0.99| B((Step 3))
    B -->|0.01| F3["Fell at step 3: 0.009801"]
    B -->|0.99| C["Crossed: 0.970299"]
```

Notice the shape: **a "fell" leaf has no branches after it.** Only the surviving branch keeps splitting.

You can get the chance of falling in two ways:

- **Add the three fall paths:** $0.01 + 0.0099 + 0.009801 = 0.029701$
- **Use the complement rule:** $1 - 0.99^3 = 1 - 0.970299 = 0.029701$

The second way is far shorter. With 50 steps there are 50 fall paths but only **one** all-safe path. So find the all-safe path and subtract it from 1.

#### Step 3: See it as a share of futures

Now return to the flood barrier and imagine 10,000 possible futures for the town.

| Year | Quarter still standing at start | Destroyed this year (1% of those) | Still standing at end |
| --- | --- | --- | --- |
| 1 | 10,000 | 100 | 9,900 |
| 2 | 9,900 | 99 | 9,801 |
| 3 | 9,801 | about 98 | about 9,703 |
| … | … | … | … |
| 50 | about 6,111 | about 61 | about 6,050 |

After 50 years, about **3,950 of the 10,000 futures** have lost the quarter.

The yearly *number* of losses shrinks, from 100 to about 61. The risk has not fallen. It is still 1% of whatever remains, but fewer futures remain to lose.

#### Step 4: The general rule

A **state** is simply the situation you are in. Here there are two: standing or destroyed.

```mermaid
flowchart LR
    A((Still standing)) -->|"1 - p: survive"| A
    A -->|"p: catastrophe"| R((Destroyed: absorbing))
    R -->|"1: stays destroyed"| R
```

No arrow leads back. That makes "destroyed" an **absorbing state**.

Let $p$ be the chance of catastrophe in one exposure, *given that you have survived so far*. Let $n$ be the number of exposures. Surviving is a chain of required conditions: you must get through the first, and the second, and so on. With the same $p$ each time, the **survival probability** is

$$
S_n = (1-p)^n
$$

and the **cumulative risk** is

$$
R_n = 1 - (1-p)^n
$$

For the barrier: $R_{50} = 1 - 0.99^{50} = 1 - 0.605 = 0.395$.

If the risk changes from one exposure to the next, do not use a power. Multiply each survival factor separately: $(1-p_1)\times(1-p_2)\times\cdots\times(1-p_n)$. If exposures are dependent, each $p$ must be the conditional chance given survival up to that point.

#### What the curve looks like

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 360" width="100%" role="img" aria-label="(svg_diagram) Cumulative risk compared with simple adding">  
<title>(svg_diagram) Cumulative risk at 1% per year compared with simple adding</title>  
<g stroke="currentColor" stroke-width="1" opacity="0.25">  
<line x1="70" y1="170" x2="560" y2="170" />  
<line x1="70" y1="40" x2="560" y2="40" />  
<line x1="315" y1="40" x2="315" y2="300" />  
</g>  
<path d="M70 40 L70 300 L560 300" fill="none" stroke="currentColor" stroke-width="1.5" />  
<line x1="70" y1="300" x2="560" y2="40" stroke="`#d97706`" stroke-width="2.5" stroke-dasharray="8 6" />  
<polyline points="70,300 119,275.1 168,252.7 217,232.3 266,213.9 315,197.3 364,182.3 413,168.6 462,156.4 511,145.2 560,135.2" fill="none" stroke="`#3b82f6`" stroke-width="3" />  
<circle cx="315" cy="197.3" r="5" fill="`#3b82f6`" />  
<circle cx="315" cy="170" r="5" fill="`#d97706`" />  
<g fill="currentColor" font-size="13" font-family="sans-serif">  
<text x="62" y="304" text-anchor="end">0%</text>  
<text x="62" y="174" text-anchor="end">50%</text>  
<text x="62" y="44" text-anchor="end">100%</text>  
<text x="70" y="320" text-anchor="middle">0</text>  
<text x="315" y="320" text-anchor="middle">50</text>  
<text x="560" y="320" text-anchor="middle">100</text>  
<text x="315" y="345" text-anchor="middle">Years of exposure</text>  
<text x="326" y="216">True risk at 50 years: 39.5%</text>  
<text x="307" y="160" text-anchor="end">Adding: 50%</text>  
<text x="548" y="125" text-anchor="end">63.4% at 100 years</text>  
<text x="430" y="75" text-anchor="end">Simple adding (wrong)</text>  
</g>  
</svg>

The solid curve bends because each year's 1% applies only to futures still standing. The dashed line charges it to all of them, including those already lost.

#### Why one life is not the average

At year 50, about 60.5% of the 10,000 towns still have their quarter. That is a **crowd** figure. No single town has "60.5% of a quarter": each has all of it or none.

Follow one town with no end date, keeping the risk at 1% a year, and its survival probability gets as close to zero as you like. At 500 years it is under 1%. The process is **non-ergodic**: looking across many towns at one moment does not describe one town's path through time.

This also sharpens the ruin bet you met earlier. Wealth multiplies round by round, so a single factor of zero is absorbing:

$$
100 \times 1.5 \times 1.5 \times 0 \times 1.5 = 0
$$

Later gains multiply nothing. The order of the factors does not matter; one zero anywhere is enough.

### Worked → Faded Practice + Misconception Repair

#### Worked example

> *Memo: "A major spill would permanently close our storage site. The chance is only 2% per year, which is small. We plan to operate for 25 years."*

| Step | Work | Why this step |
| --- | --- | --- |
| 1. Name the absorbing state | Permanent closure | If the site could reopen, a spill would not end the sequence. |
| 2. Count exposures | 25 years | Match the count to the period being decided on. |
| 3. State the assumption | 2% every year, given no earlier closure | Ageing equipment or better safety would change the factors. |
| 4. Survival | $0.98^{25} \approx 0.603$ | Every year must be survived. |
| 5. Cumulative risk | $1 - 0.603 = 0.397$ | "At least once" is the complement of "never". |
| 6. Translate | About 397 of 1,000 such sites close | A natural frequency makes the size easy to see. |
| 7. Test one input | At 1% per year: 22%. At 4%: 64%. | The 2% is an estimate, so see how much it matters. |

**Verdict:** "small" described one year. The plan accepts roughly a **40% chance** of permanent closure.

The same calculation as a loop:

```python
survival = 1.0
for year in range(25):
    survival = survival * (1 - 0.02)
print(1 - survival)   # about 0.3965
```

#### Faded step 1: finish the calculation

> [!question] Your turn  
> An archive holds the only copy of a seed collection. Each year there is a 0.5% chance that a fire destroys it. The archive plans to keep it on this site for 80 years.
>
> - Absorbing state: the collection is destroyed.
> - Exposures: 80 years, with the same risk each year.
> - **You supply:** the survival probability, the cumulative risk and a natural-frequency sentence.

> [!check]- Answer & Why
>
> - Survival: $0.995^{80} \approx 0.670$
> - Cumulative risk: $1 - 0.670 = 0.330$
> - About **330 of 1,000** such archives would lose the collection.
>
> **Why:** 0.5% is 0.005 as a decimal, so each year's survival factor is 0.995. Using 0.95 would mean a 5% risk, ten times too large.

#### Faded step 2: the risk changes

> [!question] Choose the structure yourself  
> A bridge has a 1% yearly chance of collapse in its first 10 years, then 3% yearly in the next 10 as it ages. What is the chance it collapses within 20 years?

> [!check]- Answer & Why
>
> $$
> S_{20} = 0.99^{10} \times 0.97^{10} \approx 0.904 \times 0.737 \approx 0.667
> $$
>
> Cumulative risk is about **33%**.
>
> **Why:** survival factors multiply even when they differ. Adding the yearly risks gives 40%, which overstates it. Averaging the two rates and stopping at "2%" answers only a one-year question.

#### Misconception repair

**"A 1% annual risk is negligible over a system's lifetime."**  
False as a general claim. Over 50 years it is about 40%, and over 100 years about 63%. "Negligible" cannot be judged from the yearly number alone. You also need the number of exposures and what is lost.

| Risk per exposure | 10 exposures | 50 exposures | 100 exposures |
| --- | --- | --- | --- |
| 0.1% | 1.0% | 4.9% | 9.5% |
| 1% | 9.6% | 39.5% | 63.4% |
| 5% | 40.1% | 92.3% | 99.4% |

**"Then just multiply 1% by the number of years."**  
Adding is close only when the total is small: 5 years gives 5% against a true 4.9%. It drifts further off as exposures grow, and after 101 years it would claim more than 100%.

**"We have had 30 safe years, so the risk must be tiny."**  
With a 1% yearly risk, $0.99^{30} \approx 74\%$ of futures see nothing in 30 years. A clean record is therefore weak evidence that the risk is far below 1%.

**"We have had 30 safe years, so we are due."**  
Also wrong in this model. If years are independent, next year is still 1%. The risk over the *remaining* 20 years is $1 - 0.99^{20} \approx 18\%$, because the 30 years already survived are no longer uncertain.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Without using a formula, explain why a 1% yearly risk over 50 years comes to much more than 1% but less than 50%.

> [!check]- Answer & Why  
> It exceeds 1% because there are 50 separate occasions on which the loss can happen, and avoiding it requires getting through all of them.
>
> It stays below 50% because the loss can happen only once. Each later year's 1% applies only to the futures that are still standing.
>
> A complete answer has **both** causes: repetition pushes the risk up, and the shrinking group of survivors keeps it below the simple sum.

> [!question] 2. Judge a new memo  
> *"Our trading strategy has a positive expected value every quarter. A wipeout, which would close the fund, has only a 3% chance per quarter. Our five-year plan therefore carries low risk."*
>
> Find the cumulative risk, say what the expected value leaves out, and name one assumption you would check.

> [!check]- Answer & Why
>
> - Five years is **20 quarters**.
> - Survival: $0.97^{20} \approx 0.544$
> - Cumulative risk: about **45.6%**, or roughly 456 wiped-out funds in 1,000.
>
> **What is left out:** a positive one-quarter expected value averages across many possible results. One fund has to get through all 20 quarters, and a closed fund collects no later gains. The average can be attractive while nearly half of these futures end in ruin.
>
> **Assumption to check:** is 3% the chance in *every* quarter, given survival so far? Market conditions may make quarters dependent or make the rate change. Then the factors must be estimated one by one, and 45.6% may be too high or too low.
>
> **Why not 60%?** That comes from adding 3% twenty times.

> [!question] 3. Find the boundary  
> A shop has a 3% chance each quarter of a theft that costs one month's profit. The shop carries on afterwards. Is this an absorbing state? Does the 45.6% figure still mean anything over 20 quarters?

> [!check]- Answer & Why  
> **It is not absorbing**, because the shop recovers and keeps operating.
>
> If the quarters are independent with a constant 3%, then 45.6% is still the chance of **at least one** theft. It is not a chance of ruin, and theft can happen more than once.
>
> **Why it matters:** the arithmetic for "at least once" can be the same while the consequence is very different. Check whether the event ends the sequence. If repeated thefts could drain all the shop's cash, *that* point of closure would be the absorbing state.

### Retention Anchors

**Core primitives**

- **Absorbing state:** once entered, never left.
- **Survival probability:** $S_n = (1-p)^n$ when the conditional risk $p$ is the same each time.
- **Cumulative risk:** $R_n = 1 - S_n$.

**Causal chain**  
Repeated exposure → every one must be survived → survival factors multiply → survival shrinks → cumulative risk grows.

**Boundary conditions**

- A changing risk means multiplying different factors.
- Dependent exposures require the conditional risk given survival so far.
- A recoverable loss is not absorbing.
- If the exposures stop, the accumulation stops too, so the time period matters.

**One number to remember:** 1% a year for 50 years is about **40%**.

**Memo reflex:** when you read "only $p$ per year," ask: *How many years? Is there a way back?*

**Next:** if one zero can erase every earlier gain, the amount you put at risk each round matters. That is the subject of the next unit.

## How Much to Stake

## How Much to Stake

### Advance Organizer

**Goal.** By the end, you can write code that tries many stake sizes on a repeated bet, finds the one that grows wealth fastest, and shows where larger stakes make wealth shrink.

**Two refreshers.**

- *Growth Along One Path:* the **per-round growth factor** is the single multiplier that, applied every round, reproduces the typical path's result.
- *Lists, Functions and Histograms:* a function packages one calculation so that a loop can run it thousands of times and collect the results.

**Three new terms.**

| Term | Plain meaning |
| --- | --- |
| **Bet fraction**, $f$ | The share of your *current* wealth that you put at risk each round. $f = 0.25$ means a quarter. |
| **Growth-optimal (Kelly) fraction**, $f^*$ | The bet fraction with the largest per-round growth factor. It is named after J. L. Kelly Jr., who described it in 1956. |
| **Overbetting** | Staking more than $f^*$. |

**When this procedure applies.** You face the same kind of bet again and again, your stake scales with your wealth, and you have defensible numbers for the chances and payoffs.

---

> [!question] Entry Prediction  
> A fair coin is tossed 100 times. On heads you gain 50% of your stake. On tails you lose 40% of your stake. You start with 100, and you get exactly 50 heads and 50 tails.
>
> Which bet fraction ends with the most: 0.10, 0.25, 0.50 or 1.00? Can any of them end with less than 100?

> [!check]- Answer & Why  
> **0.25 ends highest**, at about 186. The results are 0.10 → 149, 0.25 → 186, 0.50 → 100 and 1.00 → 0.52.
>
> The bet is favorable on every toss, yet staking everything destroys more than 99% of the money. A loss shrinks the base that the next win has to work on, and this damage grows quickly as the stake gets larger.

---

### Conceptual Why + Worked Example

#### One round as a tree

```mermaid
flowchart LR
    D["Choose bet fraction f"] --> C(("Coin toss"))
    C -->|"Heads, 0.5"| W["Wealth x (1 + 0.5f)"]
    C -->|"Tails, 0.5"| L["Wealth x (1 - 0.4f)"]
```

The square box is your choice, the circle is chance, and each leaf is a multiplier on your wealth.

#### Why the average misleads

The expected gain in one round is

$$
0.5(0.5f) + 0.5(-0.4f) = 0.05f
$$

This rises steadily with $f$, so expected value alone says to stake everything. But expected value describes the **ensemble average**, meaning the average across many separate players. You live one path, with wins and losses compounding in sequence.

On that path, the long-run proportion of heads is near one half, and the order of wins and losses does not matter. So take one win and one loss together:

$$
(1 + 0.5f)(1 - 0.4f) = 1 + 0.1f - 0.2f^2
$$

- $+0.1f$ is the push from the favorable odds. Doubling the stake **doubles** it.
- $-0.2f^2$ is volatility drag, the loss caused by the swings themselves. Doubling the stake **quadruples** it.

For small stakes the push wins. For large stakes the drag wins. The per-round growth factor is the square root of that pair:

$$
g(f) = \sqrt{(1 + 0.5f)(1 - 0.4f)}
$$

#### The picture

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 330" width="100%" role="img" aria-label="Per-round growth factor against bet fraction (svg_diagram). The curve starts at 1.00, peaks at bet fraction 0.25, returns to 1.00 at 0.50, and falls to 0.949 at 1.00.">  
<title>Growth factor vs bet fraction (svg_diagram)</title>  
<text x="320" y="16" text-anchor="middle" font-size="14" fill="currentColor">Growth factor vs bet fraction (svg_diagram)</text>  
<path d="M70 30 V270 H600" fill="none" stroke="currentColor" />  
<line x1="70" y1="64.3" x2="600" y2="64.3" stroke="currentColor" stroke-dasharray="6 4" opacity="0.5" />  
<line x1="202.5" y1="42.9" x2="202.5" y2="270" stroke="currentColor" stroke-dasharray="3 3" opacity="0.5" />  
<line x1="335" y1="64.3" x2="335" y2="270" stroke="currentColor" stroke-dasharray="3 3" opacity="0.5" />  
<polyline fill="none" stroke="currentColor" stroke-width="2.5" points="70,64.3 96.5,56.6 123,50.6 149.5,46.3 176,43.8 202.5,42.9 229,43.8 255.5,46.3 282,50.6 308.5,56.6 335,64.3 388,84.9 441,112.6 467.5,129.2 494,147.6 547,190 600,240.2" />  
<circle cx="202.5" cy="42.9" r="4" fill="currentColor" />  
<circle cx="335" cy="64.3" r="4" fill="currentColor" />  
<circle cx="600" cy="240.2" r="4" fill="currentColor" />  
<g font-size="12" fill="currentColor">  
<text x="202.5" y="34" text-anchor="middle">fastest: 0.25</text>  
<text x="342" y="56">no growth: 0.50</text>  
<text x="594" y="236" text-anchor="end">all-in: 0.949</text>  
<text x="215" y="160">overbetting: above 0.25</text>  
<text x="345" y="220">shrinking: above 0.50</text>  
<text x="62" y="68" text-anchor="end">1.00</text>  
<text x="62" y="137" text-anchor="end">0.98</text>  
<text x="62" y="205" text-anchor="end">0.96</text>  
<text x="62" y="274" text-anchor="end">0.94</text>  
<text x="70" y="288" text-anchor="middle">0</text>  
<text x="202.5" y="288" text-anchor="middle">0.25</text>  
<text x="335" y="288" text-anchor="middle">0.50</text>  
<text x="467.5" y="288" text-anchor="middle">0.75</text>  
<text x="600" y="288" text-anchor="middle">1.00</text>  
<text x="335" y="310" text-anchor="middle">Bet fraction f</text>  
</g>  
</svg>

The vertical axis starts at 0.94 so that the shape is visible. A height of 1.00 means no growth.

#### The sweep in code

A **sweep** means trying every value on a grid, here 0.01, 0.02 and so on up to 1.00.

```python
def growth_factor(stake, p, up, down):
    win = 1 + up * stake        # wealth multiplier after a win
    loss = 1 - down * stake     # wealth multiplier after a loss
    return win ** p * loss ** (1 - p)   # weight each by how often it happens

best_stake = 0.0                # staking nothing is the starting candidate
best_g = 1.0                    # and it gives a factor of exactly 1
first_shrink = None             # None means "not found yet"

for i in range(1, 101):
    stake = i / 100
    g = growth_factor(stake, 0.5, 0.5, 0.4)
    if g > best_g:              # keep the best seen so far
        best_stake = stake
        best_g = g
    if g < 0.999999 and first_shrink is None:   # margin absorbs rounding error
        first_shrink = stake

print("Fastest growth at", best_stake, "factor", round(best_g, 5))
print("First shrinking stake", first_shrink)
```

Output:

```text
Fastest growth at 0.25 factor 1.00623
First shrinking stake 0.51
```

With probability $p = 0.5$, `win ** p * loss ** (1 - p)` is the square root of the pair from above. A stake of 0.50 gives no growth, so 0.51 is the first grid value that shrinks.

#### Check it by simulation

```python
import random

def one_life(stake):
    wealth = 100.0
    for r in range(100):
        if random.random() < 0.5:
            wealth = wealth * (1 + 0.5 * stake)
        else:
            wealth = wealth * (1 - 0.4 * stake)
    return wealth

for stake in [0.25, 0.50, 1.00]:
    results = []
    for run in range(10001):
        results.append(one_life(stake))
    results.sort()                      # order from poorest to richest
    print(stake, round(results[5000], 2))   # middle entry = median player
```

The medians should come out at 186.1, 100.0 and 0.52. Compare them with the **mean** wealth, calculated exactly as $100(1 + 0.05f)^{100}$:

| Bet fraction | Median player | Mean across players |
| --- | --- | --- |
| 0.10 | 149 | 165 |
| 0.25 | **186** | 346 |
| 0.40 | 149 | 724 |
| 0.50 | 100 | 1,181 |
| 0.75 | 15 | 3,970 |
| 1.00 | 0.52 | **13,150** |

The mean keeps rising because a few extremely lucky players become enormously rich and pull it up. The median player, who stands for the typical life, does best at 0.25. Stakes of 0.10 and 0.40 grow equally fast, but 0.40 swings four times as far each round.

#### A shortcut to check your sweep

For a bet with two outcomes, where `up` and `down` are the gain and loss per unit staked:

$$
f^* = \frac{p}{\text{down}} - \frac{1-p}{\text{up}}
$$

Here that is $0.5/0.4 - 0.5/0.5 = 0.25$, which matches the sweep. The derivation needs calculus, so treat the formula as a check.

---

### Faded Example

A coin lands in your favor with probability 0.6. You gain 100% of your stake on a win and lose 100% of it on a loss. Fill in the blanks.

> [!question] Complete the sweep
>
> 
>
```python
def growth_factor(stake):
    win = 1 + 1.0 * stake
    loss = ______                      # (a)
    return win ** ____ * loss ** ____  # (b)
```
>
> (c) With a calculator, find $g(0.2)$ and $g(0.4)$.
>
> (d) The expected value is positive. What does staking 0.4 every round do to the typical path?

> [!check]- Answer & Why  
> **(a)** `1 - 1.0 * stake`, because a loss removes the whole stake and leaves the rest of your wealth.
>
> **(b)** `0.6` and `0.4`. Each multiplier is weighted by how often it occurs on a long path.
>
> **(c)** $g(0.2) = 1.2^{0.6} \times 0.8^{0.4} \approx 1.0203$. $g(0.4) = 1.4^{0.6} \times 0.6^{0.4} \approx 0.9976$.
>
> **(d)** It **shrinks**. The factor is below 1 even though each round has an expected gain of 0.2 per unit staked. The sweep puts the fastest growth at 0.2 and the first shrinking grid value at 0.39. The shortcut agrees on the peak: $0.6 - 0.4 = 0.2$.
>
> In the first example, growth stopped at exactly twice $f^*$. Here it stops a little below twice $f^*$. Find the point by sweeping instead of assuming "double".

---

### Boundary Conditions & Failure Modes

#### The probability is wrong

In *Flip Points* you asked how wrong a number can be before the decision changes. Ask the same of $p$. In the first bet you stake 0.25, believing $p = 0.5$.

| True $p$ | Actual $f^*$ | Growth factor at 0.25 | Growth factor at 0.125 |
| --- | --- | --- | --- |
| 0.50 | 0.25 | 1.0062 | 1.0047 |
| 0.45 | 0.025 | 0.9951 | 0.9991 |

The flip point for a stake of 0.25 is about $p = 0.472$. An error of three percentage points turns growth into shrinkage.

This is why calibration matters. $p$ is often a degree of belief, and feeling confident does not show that the belief is accurate. If your hit rate runs below your stated confidence, your "optimal" stake is an overbet.

Staking half of $f^*$ gives up some growth and leaves more room for error. **[Inference]** When $p$ is a judgment call, a fraction of the Kelly stake is usually the more defensible choice.

#### Other limits

| Situation | What changes |
| --- | --- |
| Expected value is zero or negative | The best stake is 0. No bet size creates an edge. |
| One decision that will never repeat | A long-path growth factor is a weak guide. Look directly at each leaf and whether you can bear it. |
| Stake is a fixed amount | It does not scale with wealth, so losses can reach ruin, an absorbing state. |
| More than two outcomes | Multiply every outcome's factor raised to its probability, then sweep. The two-outcome shortcut no longer applies. |
| You need the money soon | Fastest long-run growth is not the same as safety. |

"Growth-optimal" does not promise a profit. In the first bet at 0.25, you need at least 48 heads in 100 tosses to finish ahead. About **31% of players** get fewer and end below 100.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> A repeated bet wins with probability 0.4. A win gains 200% of the stake, and a loss takes all of the stake.
>
> 1. Write the sweep. Report the fastest-growth fraction and the first shrinking fraction.
> 2. A colleague says, "Expected value is positive, so stake half every time." Starting from 100, what does the typical path hold after 50 rounds?

> [!check]- Answer & Why  
> **1.** Call `growth_factor(stake, 0.4, 2.0, 1.0)` inside the worked example's loop. The fastest growth is at **0.10** (factor about 1.0098). The first shrinking grid value is **0.21**. The shortcut gives $0.4 - 0.6/2 = 0.10$.
>
> **2.** A typical 50 rounds has 20 wins and 30 losses. At a stake of 0.5, a win multiplies wealth by 2 and a loss by 0.5:
>
> $$
> 100 \times 2^{20} \times 0.5^{30} = \frac{100}{1024} \approx 0.10
> $$
>
> The expected value is $+0.2$ per unit staked, so the mean across players rises to about 11,700. The typical player loses 99.9%. The colleague used the ensemble average to answer a question about one path.

> [!question] Transfer: a strategy memo  
> A memo says: "We will put 60% of our capital into each project, one after another. The team is 70% confident of success. Success returns a 60% gain on the money put in, and failure loses all of it. Expected value is positive, so this maximizes growth."
>
> Records show that of 100 past projects the team rated "70%", 65 succeeded. Evaluate the memo.

> [!check]- Answer & Why  
> **The 60% stake shrinks capital even if the team is right.** At $p = 0.7$, $f^* = 0.7 - 0.3/0.6 = 0.20$, and the growth factor at 0.6 is about 0.942 per project.
>
> **The record makes it worse.** At $p = 0.65$, $f^*$ falls to about **0.07**. The factor at 0.6 is about 0.886. Even a stake of 0.20 now shrinks (about 0.996).
>
> **Recommendation:** stake no more than about 0.07, and consider less. A rate from 100 cases still carries sample noise, and a somewhat lower true rate would remove the edge entirely: expected value reaches zero at $p = 0.625$.
>
> **Also check:** are these past projects a fair reference class for the new ones? Does one project's outcome change the chance of the next? The calculation assumes it does not.

---

### Retention Anchors

**Decision triggers**

- "Positive expected value, so bet big": ask how much, how often, and on whose path.
- "We are confident": ask for the hit rate at that confidence level.
- A repeated stake that scales with wealth: sweep the fraction.

**Invariants**

- Expected value answers *whether* there is an edge. The growth factor helps answer *how much* to stake.
- A growth factor above 1 grows the typical path, and below 1 shrinks it.
- Past $f^*$, a bigger stake means slower growth **and** bigger swings.

**Common error traps**

- Believing a bigger stake on a favorable bet always builds more long-run wealth.
- Reading the mean player's wealth as your own likely result.
- Treating "twice Kelly" as the exact shrinking point for every bet.
- Treating $f^*$ as precise when $p$ is a guess.

## Sharing Risk and Hidden Common Causes

## Sharing Risk and Hidden Common Causes

### Advance Organizer

You already have two tools from this chapter:

- **Ruin and repeated exposure:** if every round carries a chance of ruin, your chance of lasting many rounds is the one-round survival chance multiplied by itself, and ruin allows no comeback.
- **How much to stake:** risking a smaller fraction of what you have protects you from ruin, and staking too much can damage even a favorable bet.

But some stakes cannot be cut down. A fishing boat is a whole boat, and you cannot take 30% of it to sea. This unit adds another tool, **sharing the loss with others**, and then shows the condition under which that tool quietly stops working.

All numbers below are invented so that you can check every step.

> [!question] Entry Prediction  
> Ana and Ben each own a boat worth $10,000, and each has $6,000 in savings. In any season, each boat has a 0.10 chance of being lost, independently of the other. An owner who cannot pay for a loss is out of business for good.
>
> They agree to split all boat losses equally. Commit to two predictions:
>
> 1. Does Ana's **average** loss per season go down, go up, or stay the same?
> 2. Does her chance of **ruin** in one season go down, go up, or stay the same?

> [!check]- Answer & Why  
> Her average loss **stays the same** ($1,000). Her chance of ruin **falls from 10% to 1%**. Sharing does not make boats any safer. It changes how big a bill can land on one person, and how often.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one owner alone

Ana loses her boat with chance 0.10. The bill is $10,000 and she has $6,000, so a loss means ruin.

Assume that after every season she survives, her earnings bring savings back to $6,000. Her chance of surviving 10 seasons is

$$
0.9^{10} \approx 0.35
$$

So her chance of ruin within 10 seasons is about **65%**.

#### Worked example: Ana and Ben share

```mermaid
flowchart LR
    D["Choice: share losses?"]
    D -->|"Go alone"| A(("Ana's boat"))
    D -->|"Share with Ben"| P(("Both boats"))
    A -->|"lost 0.10"| A1["Ana pays 10,000: RUIN"]
    A -->|"safe 0.90"| A2["Ana pays 0: survives"]
    P -->|"none lost 0.81"| P0["Each pays 0: survive"]
    P -->|"one lost 0.18"| P1["Each pays 5,000: survive"]
    P -->|"both lost 0.01"| P2["Each owes 10,000: RUIN"]
```

**Step 1: list branches that cover every case once.** The cases are none lost, exactly one lost, and both lost.

**Step 2: multiply along each path, then add paths that give the same result.** This works as written because the two losses are independent.

| Boats lost | Calculation | Chance | Ana's share | Ana's fate |
| --- | --- | --- | --- | --- |
| 0 | $0.9 \times 0.9$ | 0.81 | $0 | survives |
| 1 | $(0.1 \times 0.9) + (0.9 \times 0.1)$ | 0.18 | $5,000 | survives |
| 2 | $0.1 \times 0.1$ | 0.01 | $10,000 | ruined |

**Step 3: check the average.** We need to know whether sharing made the bet cheaper or only reshaped it.

$$
0.18 \times 5000 + 0.01 \times 10000 = 900 + 100 = 1000
$$

Alone, it was $0.10 \times 10000 = 1000$. The average is identical.

**Step 4: check survival over a working life.** One-season ruin is now 0.01, so 10-season ruin is $1 - 0.99^{10} \approx 9.6\%$, down from 65%.

The price is that Ana now pays *something* more often (19% of seasons instead of 10%). She accepts more small bills to avoid most of the fatal ones.

#### Name the idea: pooling and insurance

**Pooling** means agreeing in advance to combine losses and divide them by a fixed rule.

**Insurance** is pooling run by a middleman. You pay a fixed fee, called a **premium**, and an **insurer** pays your loss if it happens. The insurer keeps a **reserve**, which is money set aside to cover bad seasons.

Suppose Ana's premium is $1,100. On average she pays $100 more than her $1,000 expected loss. In exchange, a lost boat no longer ruins her, provided that the premium stays affordable and the insurer actually pays.

#### Spreading your own stake: diversification

**Diversification across independent bets** means splitting the same total stake over several bets whose results do not affect or reveal one another. Owning one tenth of each of 10 boats has the same arithmetic as joining a 10-owner pool.

Your share of the loss is

$$
\text{share} = 10000 \times \frac{\text{boats lost}}{\text{members}}
$$

With $6,000 in savings, ruin requires **more than 60% of the boats** to be lost in one season.

| Members | Ruin in 1 season | Ruin within 10 seasons |
| --- | --- | --- |
| 1 | 10% | 65% |
| 2 | 1% | 9.6% |
| 5 | 0.046% | 0.46% |
| 10 | 0.0009% | 0.009% |

The **invariant rule**: equal sharing of identical boats leaves your average loss unchanged. It changes the chance of each size of bill. When losses are independent, a huge share needs many separate unlucky events at once, and multiplying many small chances gives a very small number.

The improvement is not perfectly smooth. Three members have a 2.8% one-season ruin chance, worse than two, because losing just 2 of 3 boats already crosses the 60% line.

#### The hidden link: a common cause

Now suppose all the boats use one harbor:

- A big storm hits in 10% of seasons. Each boat is then lost with chance 0.82.
- Otherwise the season is calm, and each boat is lost with chance 0.02.

Check one boat by itself:

$$
0.1 \times 0.82 + 0.9 \times 0.02 = 0.10
$$

**Each boat is exactly as risky as before.** What changed is that the losses now tend to arrive together.

A **common cause** is one event or condition that changes the chances for many bets at once.

```mermaid
flowchart TB
    subgraph S["Separate causes"]
        X1["Ana's own bad luck"] --> A1["Ana's boat lost"]
        X2["Ben's own bad luck"] --> B1["Ben's boat lost"]
    end
    subgraph C["Common cause"]
        W["Storm in the shared harbor"] --> A2["Ana's boat lost"]
        W --> B2["Ben's boat lost"]
    end
```

**Worked step: the chance that both are lost.** First split by storm or calm. *Within* each kind of season, the boats are independent, so multiply. Then add the two paths.

$$
0.1 \times 0.82^2 + 0.9 \times 0.02^2 = 0.06724 + 0.00036 = 0.0676
$$

The two-boat pool now fails in 6.76% of seasons instead of 1%.

The dependence is visible in a conditional probability. If you learn that Ana's boat was lost, the chance that Ben's was lost is $0.0676 / 0.10 = 0.676$, far above his usual 0.10.

> [!question] Faded step: finish the storm tree  
> For the two-boat storm case, find (a) the chance that exactly one boat is lost, (b) the chance that none is lost, and (c) Ana's average share.

> [!check]- Answer & Why  
> (a) In a storm, $2 \times 0.82 \times 0.18 = 0.2952$. In calm, $2 \times 0.02 \times 0.98 = 0.0392$. Weighted: $0.1 \times 0.2952 + 0.9 \times 0.0392 = 0.0648$.
>
> (b) $1 - 0.0648 - 0.0676 = 0.8676$.
>
> (c) $0.0648 \times 5000 + 0.0676 \times 10000 = 324 + 676 = 1000$.
>
> The average is still $1,000. The storm moved chance away from "one boat lost", which Ana survives, into "both lost", which she does not.

### First-Principles Mechanism & Misconceptions

#### Why a shared cause defeats a pool

A pool works because lucky members can pay for unlucky ones. A common cause tends to make members unlucky **in the same season**, when lucky payers are scarce.

This script computes the exact chances. It adds one boat at a time, splitting every path into "survives" and "lost".

```python
def ruin_chance(members, p_loss):
    chances = [1.0]   # chances[k] = chance that exactly k boats are lost
    for boat in range(members):
        updated = [0.0] * (len(chances) + 1)
        for k in range(len(chances)):
            updated[k] += chances[k] * (1 - p_loss)   # boat survives
            updated[k + 1] += chances[k] * p_loss     # boat is lost
        chances = updated

    ruin = 0.0
    for k in range(len(chances)):
        if k * 10000 / members > 6000:   # my share exceeds my savings
            ruin += chances[k]
    return ruin

for members in [1, 2, 5, 10, 100]:
    separate = ruin_chance(members, 0.10)
    storm = 0.1 * ruin_chance(members, 0.82) + 0.9 * ruin_chance(members, 0.02)
    print(members, separate, storm)
```

| Members | Separate causes, 1 season | Shared storm, 1 season | Shared storm, 10 seasons |
| --- | --- | --- | --- |
| 1 | 10% | 10% | 65% |
| 2 | 1% | 6.8% | 50% |
| 5 | 0.046% | 7.8% | 55% |
| 10 | 0.0009% | 9.1% | 62% |
| 100 | practically 0 | 10.0% | 65% |

The 10-season column assumes that each season's weather is a fresh, independent draw.

In this example, a 100-boat pool gives **no visible protection** against ruin. In a storm, the share of boats lost is almost certain to exceed 60%. A two-boat pool sometimes gets lucky, but a 100-boat pool has almost no chance of that much luck.

#### Misconception: "Spread across enough bets and ruin risk disappears"

> [!question] Predict  
> A lender splits her money equally among 100 boat loans in this harbor. A loan is repaid nothing if its boat is lost. She says, "With 100 separate loans, a season with most of them failing is practically impossible." Is she right?

> [!check]- Answer & Why  
> **Refute:** No. The loans are separate contracts, but their results are not independent. A storm, with chance 10%, wipes out about 82 of the 100 on average.
>
> **Repair:** Count shared causes, not contracts. Ask, "What single event could hit many of these at once, how likely is it, and could I survive it?" More loans in the same harbor do not reduce the chance of the storm.

#### A quiet record can mislead you

The chance of 10 seasons in a row with no storm is $0.9^{10} \approx 0.35$. So about one time in three, a 10-season record contains no storm at all.

Members looking at such a record might feel very confident that their pool is safe. That confidence would rest on zero observed examples of the event that matters. Feeling sure is not the same as being right.

#### Boundary conditions

- **The share must be affordable.** With only $500 in savings, Ana alone faces 10\% ruin. In a 10-boat independent pool, one lost boat costs her $1,000, so any loss ruins her: $1 - 0.9^{10} \approx 65\%$. Here pooling makes things much worse.
- **The total stake must be split, not multiplied.** Buying nine extra whole boats is taking on more risk, not sharing the old one.
- **Sharing does not repair a losing venture.** It leaves the average where it was, apart from fees, which lower it.
- **The promise must hold.** With 100 boats at a $1,100 premium, an insurer collects $110,000 a season. In a storm it expects to pay about $820,000. It can gain on average and still fail if its reserve cannot cover that season.

Useful repairs include a larger reserve, a smaller stake, or partners and insurers who are **not exposed to the same storm**.

### Contrasting Cases

| Arrangement | What links the results? | Verdict |
| --- | --- | --- |
| Fire cover on 50 homes in widely separated towns, where fires start on their own | Little that is obvious | Pooling is likely to help |
| Flood cover on 50 homes along one river | The same river flood | Common cause: large bills can arrive together |
| Ten forecasters who all rely on one weather report | An error in that report | Averaging them adds less protection than "ten" suggests |
| Ten shops that all depend on one supplier | The supplier failing | Many locations, one shared weak point |
| **Non-example:** $10,000 split into ten loans to the same borrower | It is the same borrower | One bet written as ten |

The first row is a judgment about causes, not a guarantee. A shared builder or a faulty appliance sold in every town could still link those homes.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain how a two-person pool can cut ruin sharply while leaving the average loss unchanged. What condition does this depend on?

> [!check]- Answer & Why  
> When only one boat is lost, the bill is split into a size each owner can survive. Fatal bills then require both losses. More frequent small payments balance the less frequent large one, so the average is unchanged. The large cut in ruin depends on losses rarely arriving together and on each share being affordable.

> [!question] 2. Discrimination  
> Each boat still has a 10% overall loss chance. Which pool gives more protection: two boats in different seas with separate weather, or 100 boats in one stormy harbor? Why?

> [!check]- Answer & Why  
> The **two separate boats**: 1% one-season ruin, against 10.0% for the large harbor pool. The number of members matters less than whether one event can hit them together.

> [!question] 3. Novel transfer: evaluate this memo  
> "Four farms will share losses equally. Each has a 0.2 chance per season of losing a $10,000 crop and has $6,000 in savings. Our ruin chance is only 2.7% per season."
>
> You then learn that a drought occurs in 20% of seasons. Each crop fails with chance 0.8 in a drought and 0.05 otherwise. Evaluate the claim.

> [!check]- Answer & Why  
> Each farm's overall risk is still $0.2 \times 0.8 + 0.8 \times 0.05 = 0.2$. Each lost crop costs each member $2,500, so ruin needs 3 or 4 losses.
>
> - Drought: $4 \times 0.8^3 \times 0.2 + 0.8^4 = 0.8192$
> - No drought: $4 \times 0.05^3 \times 0.95 + 0.05^4 \approx 0.00048$
> - Total: $0.2 \times 0.8192 + 0.8 \times 0.00048 \approx 0.164$
>
> Ruin is about **16.4%**, not 2.7%. The memo's figure is what you get by assuming independence. The pool still beats going alone (20%), but only modestly. Over 5 seasons, ruin is about 59% (pooled, with drought), against 67% alone.

> [!question] 4. Spiral link: crowd average and one lifetime  
> A friend says, "A $1,100 premium against a $1,000 expected loss loses money on average, so buying it is a mistake." Respond.

> [!check]- Answer & Why  
> The average is right, but it does not settle the decision. Across many owners who can all keep playing, insurance costs $100 each per season on average. One uninsured owner with $6,000 cannot average across those owners: one loss removes her from all later seasons. Paying $100 extra can be a sound choice to stay in the game, if the premium is affordable and the insurer can pay even when losses arrive together. An equal average loss does not mean an equal individual fate.

### Retention Anchors

**Primitives**

- **Pooling:** combine losses and divide them by a rule. Insurance does this through an insurer for a premium.
- **Diversification:** split the same stake across independent bets.
- **Common cause:** one event that changes the chances for many bets at once.

**Causal edges**

- Independent losses + affordable shares → fatal outcomes can become much rarer.
- Common cause → losses cluster → fewer unaffected members can pay.
- Ruin in one season → no later seasons to recover in.

**Refuted misconceptions**

- "Many bets means no ruin risk." A shared cause can leave ruin risk nearly as high as for one bet.
- "Same average means same risk." The average can stay at $1,000 while ruin chances differ greatly.
- "A long quiet record proves safety." The record may not contain the event that breaks the pool.

**One question to carry into any memo:** *What could make these go wrong together, and could we survive that?*

## Chapter 5 Synthesis: Ergodicity: One Life Is Not the Average

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["A risky choice, repeated"] --> B{"Do results change the next stake, or can you be forced out?"}
    B -->|"No: same stakes, no forced exit"| C["One player's long-run average can match expected value"]
    B -->|"Yes"| D["Crowd average and one path can separate"]
    D --> E["Results multiply your wealth"]
    E --> F["Swings create volatility drag"]
    F --> G["Judge one path by its per-round growth factor"]
    D --> H["Some outcomes are absorbing"]
    H --> I["Survival chances multiply, so cumulative risk grows"]
    G --> J["Choose how much to stake"]
    I --> J
    J --> K["Split or pool the risk"]
    K -->|"Losses independent and affordable"| L["Fatal outcomes become rarer"]
    M["Hidden common cause"] -->|"Losses cluster"| N["Protection weakens"]
    K --> N
    N --> I
```

**The chapter in one line:** first ask whether the crowd average describes one path. If it doesn't, check growth, survival, stake size and shared causes.

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when... | Use the second when... | Failure if you mix them up |
| --- | --- | --- | --- |
| **Ensemble average** vs **time average** | You care about the total across many players | You care about one player over many rounds | A rising crowd mean hides that most players fall |
| **Average factor** vs **per-round growth factor** | You want the mean result across players in a round | You want the typical compounding path of one player | "+5% on average" is read as growth while the path shrinks |
| **Recoverable loss** vs **absorbing state** | You can still play and climb back | No return is possible | A game-ending outcome is treated as one more bad round |
| **Risk per exposure** vs **cumulative risk** | You face the risk once | You face it again and again | "Only 1% a year" sounds safe over a whole career |
| **Expected value** vs **growth factor** | Asking *whether* there is an edge | Asking *how much* of your wealth to stake | A good bet is staked so heavily that the typical path shrinks |
| **Pooling** vs **diversification** | People combine losses and share them by a rule | You split your own stake across separate bets | You assume you're covered without asking who pays, or from what |
| **Independent losses** vs **common cause** | One loss tells you nothing about the others | One event raises the chance of many losses | Many bets behave almost like one big bet |

### Interleaved Practice Set

> [!question] Problem 1: Two games that look alike  
> You start with 100 dollars. Each round is a fair coin flip.
>
> - **Game A:** win 50 dollars or lose 40 dollars.
> - **Game B:** your whole wealth rises 50% or falls 40%.
>
> Both offer +5 dollars expected value on the first round. Would you expect to be about 500 dollars ahead after 100 rounds in either game?

> [!check]- Answer & Why  
> **Game B: no.** A typical path has 50 wins and 50 losses. Each win-loss pair multiplies wealth by 1.5 × 0.6 = 0.9. After 50 pairs, 100 × 0.9⁵⁰ leaves about **0.52 dollars**. The crowd mean is about 13,150 dollars, pulled up by a few huge winners.
>
> **Game A: only if you can keep playing.** With enough spare cash to cover any losing streak, a typical 50/50 record gives 2,500 − 2,000 = **+500 dollars**.
>
> With only 100 dollars, two opening losses leave you 20 dollars, which can't cover the next 40-dollar loss. That happens 25% of the time. A forced exit breaks the match between one path and the expected value.
>
> **Why:** check both whether stakes change with wealth *and* whether you can be forced out.

> [!question] Problem 2: "Only 2%"  
> A delivery company has 500 riders. Each has a 2% chance per year of an injury that ends their riding career. The manager says, "That's about 10 a year. It's stable and we can plan for it." A new rider expects to work for 30 years. Is the manager's view enough for her?

> [!check]- Answer & Why  
> **No.** The figure of 10 a year describes the crowd of riders. She lives one path and must get through every year.
>
> Assuming the risk stays at 2% each year she is still riding:
>
> - Survival: 0.98³⁰ ≈ 55%
> - Cumulative risk: about **45%**
>
> Halving the yearly risk to 1% gives 0.99³⁰ ≈ 74% survival, so about **26%** cumulative risk.
>
> **Why:** the company can be right about its yearly total while each rider faces a large career-long risk. The injury is absorbing *for riding*, even if she can later do other work.

> [!question] Problem 3: The farm pool  
> 100 farms share losses equally. A farm that fails loses 20,000 dollars, and each member can afford to pay at most 4,000 dollars a year.
>
> - In a normal year (96% chance), each farm independently has a 5% chance of failing.
> - In a drought year (4% chance), each farm has a 60% chance of failing.
>
> The organizer says, "Ten years without trouble. Our share is about 1,000 dollars. We're safe." Evaluate this.

> [!check]- Answer & Why  
> **The claim is unsafe.**
>
> - **Normal year:** about 5 farms fail, so the share is about 1,000 dollars.
> - **Drought year:** about 60 farms fail, so the share is about 12,000 dollars. That is three times what members can pay.
>
> **The quiet record:** the chance of 10 drought-free years is 0.96¹⁰ ≈ 66%. A clean decade is quite likely even with this danger present.
>
> **The long run:** over 25 years, the chance of at least one drought is 1 − 0.96²⁵ ≈ **64%**.
>
> **What would help:** an outside backstop or insurer not exposed to the same drought, or a large enough reserve. Adding more farms in the same drought area would not fix it.

> [!question] Problem 4: Five baskets  
> You have 1,000 dollars in five positions of 200 dollars each. Every round, each position either gains 80% or loses 50%, with equal chances. You rebalance into five equal parts after each round.
>
> You later learn that **one shared coin flip decides all five**. What are you really staking, and what happens to the typical path over 10 rounds? What if you stake only half your wealth?

> [!check]- Answer & Why  
> You have **one bet with 100% of your wealth**, not five separate bets.
>
| Choice | Average factor | Per-round factor | Typical wealth after 10 rounds |
| --- | --- | --- | --- |
| All staked, shared flip | 1.15 | √(1.8 × 0.5) ≈ 0.949 | about 590 dollars |
| Half staked, shared flip | 1.075 | √(1.4 × 0.75) ≈ 1.025 | about 1,276 dollars |
>
> If the five flips had truly been independent, the per-round factor with everything staked would be about **1.11**, or about 2,800 dollars after 10 rounds (found by weighting all possible win counts).
>
> **Why:** the number of positions matters less than whether they can lose together. When they share a cause, control the *total* amount exposed to it.

### Novel Transfer Challenge

> [!question] The beekeeper's plan  
> A beekeeper's money is all in hives in one valley. In a good season (50%) the value of the hives doubles. In a bad season (50%) it falls 60%. Separately, there is a 3% chance per year of a pesticide event that kills every hive in the valley, and she could not afford to restart.
>
> She says: "My average growth is 20% a season, and I've had no wipeout in 8 years. I'll keep everything in bees." She plans to work for 20 more years, with one season per year.
>
> Diagnose her reasoning and design a safer plan.

> [!check]- Answer & Why  
> **1. The average is not her path.** The average factor is 1.2, but the per-season factor is √(2 × 0.4) ≈ **0.894**. Her typical path shrinks even before any pesticide event.
>
> **2. The wipeout risk builds up.** Over 20 years it is 1 − 0.97²⁰ ≈ **46%**. Eight quiet years prove little, since 0.97⁸ ≈ 78% of such stretches would be quiet.
>
> **3. Fix the stake size.** Suppose she keeps half her wealth in bees and half in safe savings, rebalancing each season. The factors become 1.5 or 0.7, giving √1.05 ≈ **1.025** per season, before pesticide losses. A wipeout now takes half her wealth, not all of it.
>
> **4. Fix the common cause.** She can split the bee half between two distant valleys. *If* their pesticide events are independent, the chance of losing both in the same year is 0.03² = 0.09%. This assumes she can restock a lost valley before another event.
>
> **5. Know what each fix does not do.** Two valleys may still share good and bad seasons, so splitting hives alone would not remove the volatility drag. Savings reduce that drag. A shared disease, queen supplier or regional heatwave could also hit both valleys.
>
> **A sound memo answer:** "Keep no more than half in bees, separate the sites, and check what could damage both." Half is not proven to be the best stake. With these season odds alone, the growth-maximizing stake is about one third, and extra wipeout risk argues for caution.


# Fat Tails and Extreme Events

## Why Many Small Pushes Make a Bell

## Why Many Small Pushes Make a Bell

### Advance Organizer

**Where you are:** Chapter 6 asks how extreme results happen and how badly we can misjudge them. Before studying extremes, you need to know where the familiar "bell curve" comes from and when you have no right to assume it.

**What you bring:**

- From *Thousands of Runs*: a function can simulate one trial, a loop can repeat it, and a histogram (bars counting how often each result occurred) shows the shape.
- From *Multiplying Along Paths*: multiply chances along a path, then add the paths that reach the same result.

**Problem solved:** A risk memo says "losses are normally distributed, so a disaster is very unlikely." By the end, you can ask what would have to be true for that to hold.

> [!question] Entry Prediction  
> A ball falls through 12 rows of pegs, bouncing left or right with equal chance at each row. You drop 10,000 balls.
>
> 1. About how many balls land in the far-right bin, and how many in the middle bin?
> 2. Now use a board with only **1 row** and drop 10 million balls. Do the bins form a bell?
>
> Write both answers and your confidence in each (50% to 100%).

> [!check]- Answer & Why
>
> 1. About 2 in the far-right bin and about 2,256 in the middle. Only one path out of 4,096 goes right 12 times, while 924 paths end in the middle.
> 2. No. You get two bars of nearly equal height. More balls show that two-bar shape more clearly, but they cannot create new bins or a hump.
>
> Compare your confidence with whether you were right. Feeling sure is a degree of belief, and only checking against results shows whether it was earned.

### Concrete-to-Abstract Model

#### The case: one ball, many small pushes

A **peg board** (often called a Galton board) is a tilted board with rows of pins. A ball dropped at the top hits one peg per row and bounces left or right. It ends in one of the bins at the bottom.

No single bounce decides much. Where the ball ends up is the **total** of all its bounces.

<!-- tapestry-visual:start id=ch06.it01.v1 -->
![A peg board with a ball zigzagging down through rows of pegs into bins, where the balls pile high in the middle and very low at the two edges.](Attachments/ch06_it01_v1.jpg)
*Each peg gives a small push; the bin records the total of all the pushes.*
<!-- tapestry-visual:end id=ch06.it01.v1 -->

In the picture, follow one ball from the **drop point**. At each **peg** it goes **left or right**. The **bins** fill into a **crowded middle** with a **thin far edge** on each side.

#### The diagram: count the paths

Shrink the board to 4 rows. This is a tree made only of chance nodes, except that paths arriving at the same place are merged. Each box shows how many paths reach it.

```mermaid
flowchart TD
    S["Start: 1 path"]
    S -->|L| A0["1"]
    S -->|R| A1["1"]
    A0 -->|L| B0["1"]
    A0 -->|R| B1["2"]
    A1 -->|L| B1
    A1 -->|R| B2["1"]
    B0 -->|L| C0["1"]
    B0 -->|R| C1["3"]
    B1 -->|L| C1
    B1 -->|R| C2["3"]
    B2 -->|L| C2
    B2 -->|R| C3["1"]
    C0 -->|L| D0["Bin 0: 1 path"]
    C0 -->|R| D1["Bin 1: 4 paths"]
    C1 -->|L| D1
    C1 -->|R| D2["Bin 2: 6 paths"]
    C2 -->|L| D2
    C2 -->|R| D3["Bin 3: 4 paths"]
    C3 -->|L| D3
    C3 -->|R| D4["Bin 4: 1 path"]
```

The bin number is how many times the ball went right. Every full path has chance $0.5^4 = \frac{1}{16}$. Adding across paths gives:

| Bin | 0 | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- | --- |
| Chance | 6.25% | 25% | 37.5% | 25% | 6.25% |

The middle wins because **there are more ways to get there**. An edge needs every push to agree. The middle only needs the pushes to roughly cancel, and many different orders do that.

#### The simulation: watch it emerge

Three bits of Python are used below: `[0] * 5` makes a list of five zeros (our tally counters), `//` divides and drops the remainder, and `"#" * 3` prints `###`.

```python
import random

def drop_ball(rows):
    rights = 0
    for row in range(rows):
        if random.random() < 0.5:   # random draw: bounce right
            rights = rights + 1     # each push ADDS to the total
    return rights

def run_board(balls, rows):
    bins = [0] * (rows + 1)
    for ball in range(balls):
        landed = drop_ball(rows)
        bins[landed] = bins[landed] + 1
    return bins

bins = run_board(10000, 12)
for slot in range(13):
    print(slot, bins[slot], "#" * (bins[slot] // 50))
```

Your run will differ a little, but it should be close to these expected counts:

```text
 0     2
 1    29
 2   161  ###
 3   537  ##########
 4  1208  ########################
 5  1934  ######################################
 6  2256  #############################################
 7  1934  ######################################
 8  1208  ########################
 9   537  ##########
10   161  ###
11    29
12     2
```

#### The invariant: name what you saw

A **sum of many small independent effects** is a result built by adding lots of little pushes, where no push tells you anything about the others.

Such sums tend toward the **bell-shaped (normal) pattern**: one hump in the middle, roughly matching sides, and results that get rarer the farther out you go. "Normal" is a technical name here. It does not mean "usual" or "what we should expect of any data." Mathematicians have proved this tendency (the *central limit theorem*).

The **tail** of a distribution is its part far out from the middle, toward either end. A tail share is just a proportion. Here, 10 or more rights happens with chance $\frac{66+12+1}{4096} \approx 1.9\%$.

#### The four conditions, and what breaks without each

For a real quantity to earn a bell for this reason, check all four. Try each change in your code.

| Condition | Meaning | Break it like this | What you see |
| --- | --- | --- | --- |
| **Added** | Pushes are summed | Start with 100; each row multiplies by 1.5 or 0.6 | A lopsided pile with a long stretch to the right |
| **Many** | Each single result has many pushes | Set rows to 1 | Two bars |
| **Small** | No one push can decide the result | After 12 pegs, add 20 on a coin flip (use 33 bins) | Two separate humps |
| **Independent** | Pushes do not share a cause | One "wind" flip sends all 12 bounces the same way | Everything in bins 0 and 12 |

The first row links back to repeated bets. After 12 rounds, the mean (average) player has about $100 \times 1.05^{12} \approx 180$. The median (middle) player has $100 \times 0.9^6 \approx 53$, and about 61% of players end below 100. The average does not describe what a typical player lives through.

These conditions give you a **reason** to expect a bell. If one fails, you lose that reason and need other evidence for the shape.

### Worked → Faded Practice + Misconception Repair

#### Worked example: a courier's late penalty

A courier has 12 stops. Each stop has a 50% chance of a 5-minute hold-up. The firm pays $400 if total delay reaches 50 minutes (10 or more hold-ups). Penalty cover costs $20 per day and pays the whole penalty.

**Step 1. Ask what one result is made of.** Total delay is 12 hold-ups added together. *Why:* the shape comes from how a single day is built.

**Step 2. Check the conditions.** Added: yes. Many: 12 is modest but workable. Small: each is at most 5 of 60 minutes. Independent: assumed so far. *Why:* this last one is an assumption and needs challenging.

**Step 3. Read the tail under that assumption.**

$$
P(\text{penalty}) = \frac{79}{4096} \approx 1.9\%
$$

The expected penalty is $0.0193 \times 400 \approx \$7.71$. Cover at $20 looks like a poor buy.

**Step 4. Search for a common cause.** Records show that on 1 day in 10, a storm delays **all** stops. *Why:* one cause now moves all 12 pushes together. Put it first in the tree, then add the two paths:

$$
P(\text{penalty}) = (0.1 \times 1) + (0.9 \times 0.0193) \approx 11.7\%
$$

**Step 5. Decide again.** The expected penalty is about $47, so on expected value the $20 cover is now worth buying. About 85% of penalty days are storm days ($0.1 / 0.117$). Ordinary days form a neat bell, but most of the trouble comes from outside it.

#### Faded practice: your turn

A school bus passes 10 traffic lights. Each is red with a 50% chance, adding 1 minute. The operator pays $300 if 9 or more are red. On 1 day in 20, a controller fault turns **all ten** red. Penalty cover costs $12 per day and pays the whole penalty.

Steps 1 to 3 are done: delay is a sum, and without faults $P(\text{penalty}) = \frac{10 + 1}{1024} \approx 1.07\%$, an expected penalty of about $3.22.

> [!question] Complete Steps 4 and 5  
> Include the fault. Find the chance of a penalty and the expected penalty. Should the operator buy the cover on expected value? Which condition did the fault break?

> [!check]- Answer & Why
>
> $$
> P(\text{penalty}) = (0.05 \times 1) + (0.95 \times 0.0107) \approx 6.0\%
> $$
>
> The expected penalty is $0.060 \times 300 \approx \$18$. That exceeds $12, so buy the cover.
>
> The fault breaks **independence**: one cause sets all ten lights. You cannot keep the original calculation and treat the fault as just one more small push.

#### Misconception repair: "Measure it enough times and you get a bell"

This mixes up two different numbers in your code:

| Number | What it controls | Raising it does what? |
| --- | --- | --- |
| `rows` | Pushes that build **one** result | Can turn two bars into a bell, if the other conditions hold |
| `balls` | How many results you **record** | Shows the existing shape more clearly |

One die rolled 60,000 times gives six roughly equal bars, about 10,000 each. Household incomes have been recorded many millions of times and remain strongly lopsided. **Collecting data reveals a shape; it does not make that shape a bell.**

A related trap is that a good bell fit in the middle does not prove the tail is right. Most records sit in the middle, while a rare common cause may control the far end.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In your own words, why does a 12-row board fill the middle more than the edges? Why can't extra balls do the same job as extra rows?

> [!check]- Answer & Why  
> Many different left-right orders add up to a middle bin, but only one order reaches each far edge. So the middle collects more paths, and more chance.
>
> Rows change what can happen to **one** ball, adding pushes and ways of combining them. Balls only repeat the same experiment. With one row, every ball still has just two places to go.

> [!question] 2. Judge a new memo  
> "Daily electricity demand is the total use of 8,000 homes. We recorded 1,000 days, and the middle looks like a bell. We are 99% confident that overload is negligible: 0.1% per day."
>
> You learn that 1 day in 25 is a heatwave, when the overload chance is 30%. Assume 0.1% applies to other days. What is wrong with the memo, what is the daily risk, and what would you ask for?

> [!check]- Answer & Why  
> **What holds:** demand is added up from many homes, each small.
>
> **What fails:** independence. A heatwave pushes many homes to use more power at once. The 1,000 days do not remove this problem, and a good fit in the middle does not check the tail.
>
> **Daily risk:** $(0.96 \times 0.001) + (0.04 \times 0.30) \approx 1.3\%$, about 13 times the memo's figure.
>
> **Repeated exposure:** if days were independent, the chance of at least one overload in 100 days would be $1 - 0.987^{100} \approx 73\%$. Heatwave days tend to come in runs, so treat this as a rough figure.
>
> **Ask for:** heatwave and other days analysed separately, the number of high-demand days actually observed, what an overload damages and whether it can be undone, and the track record of the team's earlier "99% confident" claims. Stated confidence alone does not show accuracy.

### Retention Anchors

**Core ideas**

- **Sum of many small independent effects:** one result built from many little pushes.
- **Bell-shaped (normal) pattern:** crowded middle, thinning toward both sides.
- **Tail:** the part far from the middle.

**Causal links**

- More paths to the middle → more results in the middle.
- Edge results → nearly all pushes must agree.
- A common cause → pushes agree together → a tail can grow far beyond the independent-push estimate.

**Boundary conditions**

- Check **added, many, small, independent** before assuming a bell.
- More records reveal the shape; they do not turn it into a bell.
- A bell in the middle is not proof about the extremes.
- When pushes multiply, the average result can sit far above the typical one.

## Spread and Sigma Claims

## Spread and Sigma Claims

### Advance Organizer

**Where you are:** Chapter 6, *Fat Tails and Extreme Events*. The last unit explained why many small, separate pushes tend to add up to a bell-shaped pattern. This unit shows how that bell gets turned into dramatic statements such as "a five-sigma event" or "once in 10,000 years".

**Two refreshers:**

- **Bell pattern:** when an outcome is the sum of many small independent effects, its histogram tends to pile up in the middle and thin out on both sides.
- **Mean and median:** the mean is the total divided by the count, and the median is the middle value of the sorted list.

**The problem this solves:** a memo says ruin is "essentially impossible". You need to work out which part of that statement was *measured* and which part was *assumed*.

> [!question] Entry Prediction  
> A fund's memo says: "Our daily result has a typical spread of $2 million. Our reserve is $10 million. Losing it in one day is a five-sigma event, about once in 14,000 years."
>
> Suppose the true typical spread is $2.5 million, which is 25% larger. On the memo's own method, the ruin day now arrives:
>
> - **A.** about 25% more often
> - **B.** about twice as often
> - **C.** about 100 times more often
>
> Choose one, and write one sentence saying why.

> [!check]- Answer & Why  
> **C.** The figure falls from about once in 14,000 years to about once in 126 years, roughly 110 times more often.
>
> **Why:** far out on a bell, the chances shrink extremely steeply. Moving the danger line slightly closer, when measured in units of spread, changes the chance enormously. If you chose A, you assumed the chance changes in proportion to the spread. It does not.

### Concrete-to-Abstract Model

#### Step 1: A concrete list

Here are eight days of a fund's results, in millions of dollars (made-up teaching data):

$$
-3,\ -1,\ -1,\ -1,\ 0,\ 0,\ 2,\ 4
$$

The mean is $0/8 = 0$. The median is halfway between $-1$ and $0$, which is $-0.5$. Both describe the **centre**. Neither says how far results stray from it, and ruin depends on straying.

#### Step 2: Build the spread

A **deviation** is a value minus the mean: how far that day landed from the centre.

| Day | Result | Deviation | Deviation squared |
| --- | --- | --- | --- |
| 1 | −3 | −3 | 9 |
| 2 | −1 | −1 | 1 |
| 3 | −1 | −1 | 1 |
| 4 | −1 | −1 | 1 |
| 5 | 0 | 0 | 0 |
| 6 | 0 | 0 | 0 |
| 7 | 2 | 2 | 4 |
| 8 | 4 | 4 | 16 |
| **Total** | **0** | **0** | **32** |

- **Why not just average the deviations?** They always total zero, because the highs and lows cancel around the mean.
- **Why square them?** Squaring removes the minus signs. It also gives large misses extra weight.
- **Average the squares:** $32/8 = 4$.
- **Why take the square root?** The 4 is in "squared millions". The root brings it back to millions: $\sqrt{4} = 2$.

The result, $2 million, is the **standard deviation**, written $\sigma$ (the Greek letter *sigma*). It measures a typical distance from the mean:

$$
\sigma=\sqrt{\frac{(x_1-\text{mean})^2+\dots+(x_n-\text{mean})^2}{n}}
$$

Here $x_1 \dots x_n$ are the recorded values and $n$ is how many there are.

This unit divides by $n$. A spreadsheet's "sample" standard deviation divides by $n-1$, which gives about 2.14 here. The difference matters less with long records.

#### Step 3: Measure the danger in sigmas

A **k-sigma claim** says that some outcome lies $k$ standard deviations from the mean:

$$
k=\frac{|\text{danger line}-\text{mean}|}{\sigma}
$$

The vertical bars mean "ignore the minus sign". Losing the $10 million reserve is a result of $-10$, so $k = 10/2 = 5$. That is "five sigma".

So far this is only a **distance**. It becomes a **chance** only after you assume a shape.

#### Step 4: Add the bell

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 290" width="100%" role="img" aria-label="Bell curve marked in standard deviations, with the reserve line at minus five" font-family="sans-serif" font-size="12" fill="currentColor">  
<title>Bell curve with sigma marks (svg_diagram)</title>  
<text x="360" y="20" text-anchor="middle" font-size="14">Daily result on an assumed bell (svg_diagram)</text>  
<polygon points="307,230 307,121 333,71 360,50 387,71 413,121 413,230" opacity="0.15" />  
<polyline points="40,230 93,230 147,230 173,230 200,228 227,222 253,206 280,172 307,121 333,71 360,50 387,71 413,121 440,172 467,206 493,222 520,228 547,230 573,230 627,230 680,230" fill="none" stroke="currentColor" stroke-width="2" />  
<line x1="40" y1="230" x2="680" y2="230" stroke="currentColor" />  
<line x1="93" y1="130" x2="93" y2="236" stroke="currentColor" stroke-width="2" stroke-dasharray="5 4" />  
<text x="93" y="104" text-anchor="middle">Reserve gone</text>  
<text x="93" y="120" text-anchor="middle">1 in 3.5 million days</text>  
<line x1="200" y1="190" x2="200" y2="236" stroke="currentColor" stroke-dasharray="2 3" />  
<text x="195" y="182" text-anchor="middle">−3 SD or worse: 1 in 741</text>  
<text x="360" y="170" text-anchor="middle">68%</text>  
<text x="93" y="250" text-anchor="middle">−5 SD</text><text x="200" y="250" text-anchor="middle">−3 SD</text><text x="253" y="250" text-anchor="middle">−2</text><text x="307" y="250" text-anchor="middle">−1</text><text x="360" y="250" text-anchor="middle">mean</text><text x="413" y="250" text-anchor="middle">+1</text><text x="467" y="250" text-anchor="middle">+2</text><text x="520" y="250" text-anchor="middle">+3 SD</text><text x="627" y="250" text-anchor="middle">+5 SD</text>  
<text x="93" y="268" text-anchor="middle">−10M</text><text x="200" y="268" text-anchor="middle">−6M</text><text x="253" y="268" text-anchor="middle">−4M</text><text x="307" y="268" text-anchor="middle">−2M</text><text x="360" y="268" text-anchor="middle">0</text><text x="413" y="268" text-anchor="middle">+2M</text><text x="467" y="268" text-anchor="middle">+4M</text><text x="520" y="268" text-anchor="middle">+6M</text><text x="627" y="268" text-anchor="middle">+10M</text>  
</svg>

On a bell, about 68% of outcomes fall within 1 SD of the mean, 95% within 2, and 99.7% within 3. (SD is short for standard deviation.) These percentages belong to the **bell shape**. You can compute an SD for any list, but that does not make the list a bell.

Look at the picture beyond 3 SD: the curve cannot be told apart from the floor. This is the property of **vanishing bell tails**, and the numbers show how fast it happens.

| Loss of at least | Chance per day (one side) | Shrinks from the row above by | Average wait, at 250 trading days a year |
| --- | --- | --- | --- |
| 1 SD | 1 in 6.3 |  | about 6 trading days |
| 2 SD | 1 in 44 | 7 times | about 2 months |
| 3 SD | 1 in 741 | 17 times | about 3 years |
| 4 SD | 1 in 31,600 | 43 times | about 126 years |
| 5 SD | 1 in 3.5 million | 110 times | about 14,000 years |
| 6 SD | 1 in 1.0 billion | 290 times | about 4 million years |

Each extra sigma divides the chance by a **bigger** factor than the one before. A bell therefore treats very large misses as practically nonexistent.

#### The structure of a sigma claim

```mermaid
flowchart TD
    A["Recorded results"] --> B["Mean: the centre"]
    B --> C["Deviations from the mean"]
    C --> D["Square, average, square root"]
    D --> E["Standard deviation"]
    E --> F["k = distance to danger line / standard deviation"]
    F --> H["Chance per day"]
    G["ASSUMED: bell shape holds far beyond the data"] --> H
    H --> J["'Once in N years'"]
    I["ASSUMED: same spread and same kind of day in future"] --> J
```

**Invariant:** a "once in N years" sigma claim is a **measured spread** combined with an **assumed shape**. The data informs the first. The model supplies the second, especially far from the centre.

### Worked → Faded Practice + Misconception Repair

#### Worked example: auditing the five-sigma memo

**1. Extract the ingredients.** Mean 0, SD 2, ruin at −10.  
*Why:* every later number depends on these three.

**2. Recompute the claim.** $k=5$, so the bell gives 1 in 3.5 million days. Then $3{,}488{,}556/250 \approx 14{,}000$ years.  
*Why:* the arithmetic may be perfectly correct. Check it first so you can separate calculation errors from assumption errors.

**3. Ask what the records could show.** Suppose the fund has 10 years of data, or 2,500 days, with no ruin day. If the true chance were 1 in 2,500 per day, about 1,400 times the claimed chance, a clean record would still happen with probability

$$
(1-1/2500)^{2500}\approx 0.37
$$

*Why:* zero observed failures cannot tell "practically never" apart from "quite possible".

**4. Check calibration where data exists.** A 3 SD loss here means losing $6 million or more. The bell expects $2500/741 \approx 3.4$ such days. Suppose the records show 12. Under the bell claim, 12 or more would have a chance below 1 in 1,000.  
*Why:* if the model is badly off where you *can* check it, you have no grounds to trust it further out, where you cannot. Passing this check would still not certify the 5 SD figure.

**5. Vary one input.**

| SD used ($M) | k | Average wait for ruin day |
| --- | --- | --- |
| 2.00 | 5.0 | about 14,000 years |
| 2.14 (divide by $n-1$) | 4.7 | under 3,000 years |
| 2.50 | 4.0 | about 126 years |
| 3.33 | 3.0 | about 3 years |

*Why:* eight days give a noisy estimate of spread, and the conclusion is extremely sensitive to it.

**6. Add the missing branch.** Earlier you learned to ask whether a decision tree covers every case. The memo has one kind of day. Suppose 1 day in 100 is a "stressed" day with SD 5, still with mean 0 and bell-shaped. These are illustrative, contestable numbers.

```mermaid
flowchart LR
    S(("Which kind of day?")) -->|"calm: 0.99"| C(("Calm, SD 2M"))
    S -->|"stressed: 0.01"| T(("Stressed, SD 5M"))
    C -->|"lose 10M+: 0.000000287"| R1["Path: 0.000000284"]
    T -->|"lose 10M+: 0.02275"| R2["Path: 0.0002275"]
```

On a stressed day, −10 is only $10/5 = 2$ SD away. Multiply along each path, then add:

$$
0.000000284+0.0002275\approx 0.000228
$$

That is about 1 day in 4,390, or once in about **18 years**.

**7. Turn it into a decision.** Ruin is an absorbing state: once the reserve is gone, later good days do not help. So look at the chance of at least one ruin day over 10 years, treating days as independent:

| Model | $1-(1-p)^{2500}$ |
| --- | --- |
| Memo's single bell | about 0.07% |
| With 1% stressed days | about 43% |

Here $p$ is the daily chance of ruin. The mean daily result is zero in both models, but an average across days does not tell you whether this one fund survives its particular sequence. **Verdict:** do not accept "14,000 years" as a basis for keeping the reserve at $10 million. Either enlarge the reserve or reduce the size of the positions, and report ruin chances under more than one model.

#### Faded example: the oxygen buffer

A clinic's daily oxygen use over five days, in cylinders, was 44, 48, 50, 52, 56. It receives 62 each day, and leftovers are not carried over. A memo says: "Our buffer is so large that shortage is practically impossible."

> [!question] Complete the audit  
> The mean is 50. The deviations are −6, −2, 0, 2, 6.
>
> 1. Find the standard deviation, dividing by $n$.
> 2. How many sigmas above the mean is 62?
> 3. Using the bell table, how often would use exceed 62, over 365 days a year?
> 4. Name two things the answer assumes.

> [!check]- Answer & Why
>
> 1. Squares: 36, 4, 0, 4, 36, totalling 80. Then $80/5=16$ and $\sigma=4$.
> 2. $k=(62-50)/4=3$.
> 3. About 1 day in 741, so $741/365\approx 2$. A shortage is expected about **once every 2 years**. With independent days, the chance of at least one in a year is $1-(1-0.00135)^{365}\approx 39\%$.
> 4. Any two of: use follows a bell even beyond the recorded values; five days capture the true spread; the future resembles those days; days are independent (needed for the 39%).
>
> **Why it matters:** "three sigma" sounds safe for one day. The clinic faces that exposure every day, so small daily chances build up. The memo's "practically impossible" fails even on its own bell.

#### Misconception repair

**"Once in 10,000 years is an observed fact."** It is not. Nobody watched this fund, or this clinic, for 10,000 years. The figure is an **extrapolation**: a model fitted to the data you have, then extended to events you have mostly or entirely never seen.

| Tempting belief | Repair |
| --- | --- |
| "It was calculated precisely, so it is reliable." | Precision comes from the formula. Accuracy depends on whether the assumptions match the world. |
| "The bell fits ordinary days, so it fits extreme ones." | Ordinary days mostly test the middle. They say little about the far tail. |
| "Once in 10,000 years means not for a very long time." | Even if the model were right, it describes a small chance each period. The event could happen tomorrow. |
| "Five sigma happened, so we were extremely unlucky." | Possibly. A wrong spread, shape or missing branch is often a far more credible explanation, so re-examine the model. |

This is the earlier distinction between known and contested chances. A fair die gives well-founded chances. A bell stretched to five sigma over a changing world carries **model error**, and may hide deep uncertainty.

### Exit Check (Production & Transfer)

> [!question] The flood wall memo  
> A city has 30 years of records of each year's highest river level. The mean is 4.0 m and the SD is 0.5 m. The wall holds up to 6.0 m. The memo says: "Overtopping is a four-sigma event, less than once in 30,000 years. No further protection is needed."
>
> A hydrologist adds that in about 1 year in 50, an ice jam may occur, and in such a year the chance of passing 6.0 m is about 0.2.
>
> 1. Check the memo's $k$, and say which parts of its claim were measured and which were assumed.
> 2. Compute the yearly chance of overtopping with the ice-jam branch included.
> 3. Compare the two models over 50 years, treating years as independent.
> 4. Explain causally why a modest change in assumptions moved the answer so much. Then state your decision.

> [!check]- Answer & Why  
> **1.** $k=(6.0-4.0)/0.5=4$. The 30 annual peaks, their mean and their SD come from records. The bell shape far above those values, and the absence of other kinds of year, are assumptions. "1 in 31,600 years" is computed, not observed.
>
> **2.** Two paths lead to overtopping:
>
> $$
> 0.98\times 0.0000317 + 0.02\times 0.2 \approx 0.000031+0.004=0.00403
> $$
>
> That is about **1 year in 250**.
>
> **3.** The memo's model gives $1-(1-0.0000317)^{50}\approx 0.16\%$. The two-branch model gives $1-(1-0.00403)^{50}\approx 18\%$.
>
> **4. Why:** the bell's tail is nearly empty at 4 SD, so even a rare second route to flooding supplies almost all the risk. Here the ice-jam path is more than 100 times the size of the ordinary path.
>
> **Decision:** reject "no further protection is needed". The ice-jam numbers are uncertain, so investigate them and test a range of values. Compare the cost of raising the wall or adding other protection with the harm from a flood. An 18% chance over 50 years is a very different planning problem from 0.16%.
>
> A strong answer does **not** claim that 1 in 250 is now the true figure. It is another model's output, useful because it shows how fragile the first one was.

### Retention Anchors

**Core primitives**

- **Standard deviation:** deviations → square → average → square root.
- **k-sigma claim:** a distance from the mean, counted in standard deviations.
- **Vanishing bell tails:** each extra sigma cuts the chance by an even larger factor.

**Causal edges**

- Larger $\sigma$ → smaller $k$ for the same danger line → much higher tail chance.
- Small daily chance × many exposures → substantial cumulative risk.
- A rare missing branch → can supply nearly all of the extreme-event risk.

**Boundary conditions**

- An SD can be computed for any list. The 68–95–99.7 rule applies to bells.
- A sigma distance is not a probability until a shape is assumed.
- A few records can estimate a centre and a rough spread. They cannot confirm a 10,000-year event.

**Three questions for any sigma claim:** *How was the spread estimated? Why this shape, this far out? What branch is missing?*

## Fat Tails and Power Laws

## Fat Tails and Power Laws

### Advance Organizer

You have seen that a **sum of many small independent effects** tends to make a bell-shaped pattern, and that the bell's far edges (its **tails**) vanish fast. This unit covers quantities whose tails do **not** vanish fast. It answers a question that sits inside many risk memos: *"If something twice as big as our worst case arrived, how unlikely is that really?"*

Two quick refreshers:

- **Sigma claims:** a "4-sigma" case lies 4 **standard deviations** (the standard measure of spread around the mean) away from the mean.
- **Compounding:** halving six times divides by $2^6 = 64$.

> [!question] Entry Prediction  
> Answer both, and write down your confidence in each (from 50% to 99%).
>
> **A. Heights.** Adult heights in one group follow a bell, with mean 170 cm and standard deviation 7 cm (simplified numbers). Out of 1,000,000 adults, 22,750 are at least 184 cm (2 sigma above). How many are at least 198 cm (4 sigma above): about 11,000, about 1,000, or about 30?
>
> **B. Insurance claims.** Out of 1,024 large claims, all 1,024 are at least $1 million, 512 are at least $2 million, and 256 are at least $4 million. If the pattern holds, how many are at least $64 million?

> [!check]- Answer & Why  
> **A: about 30** (32 in the model). Going twice as far above the mean made the case roughly 700 times rarer, not 2 times.
>
> **B: 16.** Each doubling of size halves the count. From $4 million to $64 million is four doublings: $256 / 2^4 = 16$.
>
> Compare your confidence with your result. A feeling of certainty is not a track record. If you were sure and wrong, that is a calibration gap worth noticing.

---

### Intuition to Formalism

#### Step 1: Two crowds (concrete)

Picture a crowd of adults. The tallest person stands a little above everyone else. Now picture a second crowd where each figure's height stands for that person's **wealth**. Most figures are tiny, and one towers over all of them.

<!-- tapestry-visual:start id=ch06.it03.v1 -->
![Left: a crowd of adults of similar height, the tallest only slightly above the rest. Right: a crowd where height stands for wealth, with mostly tiny figures and one giant figure towering over everyone.](Attachments/ch06_it03_v1.jpg)
*Same number of people, very different relative scale. Illustrative, not to scale.*
<!-- tapestry-visual:end id=ch06.it03.v1 -->

In **Adult heights**, the **tallest barely stands out**. In **wealth drawn as height**, **one figure dwarfs all**.

The picture has limits. Height here stands for money, not body size. It is also far too gentle: a fortune a million times the middle one would need a figure about 1,700 km tall. And wealth can be negative (debt), while height cannot.

#### Step 2: Count the cases (representational)

A picture shows the contrast. Counting shows the rule. For each size, ask: **how many cases are at least this big?**

**Heights (bell model), out of 1,000,000 adults**

| Distance above mean | Height | People at least this tall | Times rarer than the row above |
| --- | --- | --- | --- |
| 1 sigma | 177 cm | 158,655 |  |
| 2 sigma | 184 cm | 22,750 | about 7 |
| 4 sigma | 198 cm | 32 | about 700 |
| 8 sigma | 226 cm | 0.0000000006 | about 50 billion |

Each row is **twice as far above the mean** as the one before. The penalty for doubling keeps growing, enormously.

**Claims (invented data with clean numbers), out of 1,024**

| Claim at least | $1M | $2M | $4M | $8M | $16M | $32M | $64M | $128M | $256M | $512M | $1,024M |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Number of claims | 1,024 | 512 | 256 | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |

Each column is **twice as large** as the one before. The penalty for doubling is always 2.

#### Step 3: The rule (abstract)

Let $N(\ge x)$ mean "the number of cases at least as big as $x$". The **power-law doubling rule** says that, above some starting size, every doubling divides the count by the same number $k$:

$$
N(\ge 2x) = \frac{N(\ge x)}{k} \qquad \text{so after } d \text{ doublings:} \qquad N(\ge 2^d x) = \frac{N(\ge x)}{k^d}
$$

It is called a **power law** because this is what you get when the count is proportional to $1/x^{a}$, a power of the size. In that case $k = 2^{a}$. The claims table has $a = 1$ and $k = 2$.

A **fat tail** is a tail where very large cases remain far more likely than a bell would allow. A power-law tail is the standard example.

#### Step 4: How much can one case hold?

**Dominance by the largest case** means a single case makes up a large part of the total. Measure it like this:

$$
\text{largest share} = \frac{\text{largest case}}{\text{total of all cases}}
$$

Compare it with an **equal share**, which is 1 divided by the number of cases.

**Worked Example 1: the largest claim's share**

1. **Split the counts into bands.** 1,024 claims are at least $1M and 512 are at least $2M, so 512 lie from $1M up to $2M. *Why:* each claim must be counted exactly once.
2. **Count each claim at the bottom of its band.** *Why:* the table does not give exact sizes. This is a simplification, so treat the result as approximate.
3. **Multiply and add.**

| Band ($M) | Claims | Band total ($M) |
| --- | --- | --- |
| 1 to under 2 | 512 | $512 \times 1 = 512$ |
| 2 to under 4 | 256 | $256 \times 2 = 512$ |
| 4 to under 8 | 128 | $128 \times 4 = 512$ |
| Each of the next seven bands, up to under 1,024 | 127 altogether | $7 \times 512 = 3{,}584$ |
| The top claim | 1 | 1,024 |
| **All** | **1,024** | **6,144** |

4. **Divide.** $1{,}024 / 6{,}144 \approx 17\%$. *Why:* this is the part of all money paid that one claim accounts for.

An equal share would be about 0.1%. One claim holds about **170 times** its equal share.

Now take 1,024 adults averaging 170 cm, with a tallest of about 193 cm. The total is 174,080 cm, and the tallest holds $193 / 174{,}080 \approx 0.11\%$. That is barely above an equal share.

---

### First-Principles Mechanism & Misconceptions

#### Why the bell's tail vanishes

To land far out in a bell, many small independent pushes must nearly all point the same way. Think of coins: 10 heads in 10 tosses has a chance of 1 in 1,024. Twenty heads in 20 tosses has a chance of about 1 in a million. Asking for twice as many pushes to agree *multiplies the rarity by itself*. So extreme cases become absurdly rare.

A fat-tailed quantity is not limited in this way. A very large case need not be many small pushes that happen to agree. One storm over a dense city can produce an enormous loss.

The key difference is a **conditional probability**: given that a case has already reached $x$, what is the chance it reaches $2x$?

| Model | Chance of doubling, having got this far |
| --- | --- |
| Bell, from 2 to 4 sigma above the mean | about 1 in 700 |
| Bell, from 4 to 8 sigma above the mean | about 1 in 50 billion |
| Claims power law, from $4M | 1 in 2 |
| Claims power law, from $512M | still 1 in 2 |

Under this power law, a claim that has already reached $512M has an even chance of reaching $1,024M. **Being huge already gives no protection against being twice as huge.**

#### What this does to a decision

An insurer holds a cash buffer. A single large claim at least as big as the buffer ruins the firm. Assume 20 independent large claims follow the pattern above, and that premiums cover everything below the buffer between claims.

```mermaid
flowchart LR
    D["Decision: size of buffer"] -->|16M| A(("Each large claim"))
    D -->|32M| B(("Each large claim"))
    A -->|"6.25%: at least 16M"| R1["Ruin, game over"]
    A -->|"93.75%: smaller"| S1["Survive, face next claim"]
    B -->|"3.125%: at least 32M"| R2["Ruin, game over"]
    B -->|"96.875%: smaller"| S2["Survive, face next claim"]
```

**Worked Example 2: does doubling the buffer make the firm safe?**

1. **Read the chance per claim.** For $16M it is $64/1{,}024 = 6.25\%$. *Why:* 64 of the 1,024 claims are that big.
2. **Require survival every time.** $0.9375^{20} \approx 28\%$. *Why:* ruin is absorbing, so one bad claim ends the game.
3. **Double the buffer.** For $32M: $0.96875^{20} \approx 53\%$.
4. **Double again.** For $64M: $(63/64)^{20} \approx 73\%$.

Even a buffer four times as large leaves about a 27% chance of ruin. Doubling the buffer only halves the risk *per claim*. A memo that assumes a bell would expect each doubling to make the risk nearly disappear.

#### Misconception: "A normal (bell) distribution fits extreme events well enough"

> [!question] Predict  
> An analyst fits a bell to the 1,024 claims, using their mean (about $6M) and standard deviation (about $39M). The data contain 4 claims of at least $256M. Roughly how many does the fitted bell expect: about 4, about 1, or far less than 1?

> [!check]- Answer & Why  
> **Far less than 1: about 0.00000005.** $256M is about 6.5 standard deviations above the mean, where a bell has almost nothing left.

**Refute.** The fitted bell fails in several places:

| Claim at least | In the data | Bell expects (of 1,024) |
| --- | --- | --- |
| $16M | 64 | about 400 |
| $128M | 8 | under 1 |
| $256M | 4 | about 0.00000005 |

It also puts about 44% of claims *below zero*, which is impossible.

A real case points the same way. On 19 October 1987 the S&P 500, a major US share index, fell about 20% in one day. With a typical daily spread of about 1%, that is roughly a 20-sigma fall. A bell gives it a chance of about $3 \times 10^{-89}$. When such a thing happens, the sensible conclusion is that the model is wrong, not that the world was astonishingly unlucky.

**Repair.** A mean and a standard deviation do not tell you the tail's shape. Run the **doubling test**: count cases at least $x$, $2x$, $4x$ and $8x$, then divide each count by the next.

- A roughly **steady** factor points to a power-law tail.
- A factor that **climbs steeply** points to a thin, bell-like tail.

#### Boundary conditions

- A power law usually holds only **above some starting size**. City populations, top wealth and earthquake energy are common approximate examples.
- Real quantities have ceilings. A ceiling far above your buffer does not protect you.
- Not every fat tail is an exact power law, so an unsteady factor does not prove a bell.
- The far tail holds very few observations (4, 2, 1). Small-sample noise is large, and extending the pattern beyond the data is an inference.
- Even heights stray from one simple bell at the far edge, because rare medical conditions and differences between populations add very tall people. Still, no one has been recorded at twice 170 cm.

---

### Contrasting Cases

|  | Adult heights | Claims, $k=2$ | Claims, $k=4$ | **Non-example:** fixed-prize raffle |
| --- | --- | --- | --- | --- |
| Setup | Bell model | Doubling halves count | Doubling quarters count | 999 tickets pay $0, one pays $1M |
| Twice as large is... | vastly rarer | 2 times rarer | 4 times rarer | impossible above $1M |
| Largest share (about 1,000 cases) | about 0.1% | about 17% | work it out below | 100% |
| Fat tail? | No | Yes | Yes, thins faster | **No:** hard ceiling |

The raffle shows that one case holding the whole total does **not** by itself prove a fat tail. Check what happens beyond the largest size.

> [!question] Faded Example: a faster-thinning tail  
> Now $k = 4$. Out of 1,024 claims, the numbers at least $1M, $2M, $4M, $8M, $16M and $32M are 1,024, 256, 64, 16, 4 and 1.
>
| Band ($M) | Claims | Band total ($M) |
| --- | --- | --- |
| 1 to under 2 | 768 | 768 |
| 2 to under 4 | 192 | 384 |
| 4 to under 8 | ? | ? |
| 8 to under 16 | ? | ? |
| 16 to under 32 | ? | ? |
| The top claim (32) | 1 | 32 |
>
> 1. Fill the gaps and find the largest claim's share.
> 2. Find the chance of surviving 20 large claims with a $16M buffer, then with $32M.

> [!check]- Answer & Why
>
> 1. The bands hold 48, 12 and 3 claims, with totals 192, 96 and 48. The overall total is 1,520, so the largest share is $32/1{,}520 \approx 2.1\%$. That is about 20 times an equal share, but far below 17%. Faster thinning means less dominance.
> 2. For $16M: $(1 - 4/1{,}024)^{20} \approx 92\%$. For $32M: $(1 - 1/1{,}024)^{20} \approx 98\%$. Each doubling now cuts the risk per claim to a quarter, so a bigger buffer buys much more safety. The value of $k$ matters for the decision.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back: why is "twice as large" so much rarer far out under a bell, but not under a power law?

> [!check]- Answer & Why  
> Under a bell, a far-out case needs many small independent pushes to agree, so the chance of doubling, having got this far, shrinks towards zero as you move out. Under a power law, that conditional chance stays fixed at $1/k$ at every size above the starting point.

> [!question] 2. Discrimination  
> Which tail is which? Estimate the next count for X.
>
| At least | 10 | 20 | 40 | 80 |
| --- | --- | --- | --- | --- |
| Dataset X | 8,000 | 1,000 | 125 | 16 |
| Dataset Y (distance above the mean) | 8,000 | 400 | 1 | 0 |

> [!check]- Answer & Why  
> **X is power-law-like:** the factor stays near 8. At least 160 would be about $16/8 = 2$. **Y is thin-tailed:** the factor jumps from 20 to 400. Judge by how the factor *changes*, not by how big it is. X's factor of 8 is large but steady.

> [!question] 3. Novel transfer: judge this memo  
> "In 8 years we had 16 outages costing at least $1M: 8 cost at least $2M, 4 at least $4M, and 2 at least $8M. The worst cost $11M. We hold a $16M reserve and are 99.9% confident no outage in the next 5 years will reach it."
>
> Evaluate the claim and suggest what to do.

> [!check]- Answer & Why  
> The counts halve with each doubling. If that continues, $1/16$ of large outages reach $16M. At 2 large outages a year, expect about 10 in 5 years. The chance that at least one reaches the reserve is $1 - (15/16)^{10} \approx 48\%$, not 0.1%.
>
> - **No such case yet** is weak evidence of safety with so few large outages.
> - **99.9% confidence** has no track record behind it.
> - **A bigger reserve helps slowly:** $32M still leaves about 27\%, and $64M about 15%.
>
> A sound recommendation is to also limit the exposure itself: buy insurance for the tail, or split systems so one failure cannot take everything down. State the assumptions: outages are independent, their rate is unchanged, and the pattern continues beyond the data (an inference).

> [!question] 4. Spiral link: sigma claims and updating  
> You start at odds of 99 to 1 that a quantity is bell-shaped rather than fat-tailed. Then a 6-sigma case appears. Its chance is about 1 in a billion under the bell and 1 in 1,000 under the fat-tail model. What are the new odds?

> [!check]- Answer & Why  
> The likelihood ratio favouring the fat tail is $(1/1{,}000) / (1/1{,}000{,}000{,}000) = 1{,}000{,}000$. Starting from 1 to 99 for the fat tail, the new odds are $1{,}000{,}000$ to 99, about **10,000 to 1**. One extreme case can overturn a strong prior, because the bell says it almost cannot happen. First check that the number is not a recording error.

> [!question] 5. Spiral link: mean and median  
> In Worked Example 1, the mean claim is $6M. Half the claims are below $2M. What happens to the mean if you remove the single largest claim, and what should a reader of "the average claim is $6M" understand?

> [!check]- Answer & Why  
> The mean drops to $5{,}120 / 1{,}023 \approx$ **$5M**. One claim in 1,024 supplied about $1M of the average. The median (the middle claim) is under $2M, so "average" does not mean "typical". In the height crowd, removing the tallest person changes the mean by only about 0.02 cm.

---

### Retention Anchors

**Primitives**

- **Fat tail:** very large cases stay far more likely than a bell allows.
- **Power-law doubling rule:** above a starting size, twice as large is always $k$ times rarer.
- **Dominance by the largest case:** one case holds a share of the total far above its equal share.

**Causal edges**

- Many small independent pushes → the cost of doubling explodes → the largest case barely stands out.
- Fixed chance of doubling → a doubled buffer only divides the risk per claim by $k$.
- Smaller $k$ (slower thinning) → more room for one case to dominate.

**Refuted misconceptions**

- "A bell fits extremes well enough." A good-looking mean and spread can miss the far tail by factors of millions.
- "Twice our worst case is practically impossible." That depends on the tail's shape.
- "One giant case proves a fat tail." A raffle with a fixed prize does not have one.

## When the Average Will Not Settle

## When the Average Will Not Settle

### Advance Organizer

This is Chapter 6, Unit 35 of 47. You will learn when an average taken from past records can be trusted as a guide to future cost.

You already have two tools:

- **Fat tails:** under a power-law rule, each doubling of size divides the chance of exceeding that size by the same factor, so very large cases stay possible.
- **Simulation:** a function inside a loop can make thousands of random draws and collect the results in a list.

In Expected Value from Repeated Plays, the average payoff moved toward the expected value as plays piled up. In Learning a Failure Rate from a Short Record, seeing zero failures still left several failure rates believable. This unit joins those ideas. **How long must a record be before its average means something, and is any length enough?**

> [!question] Entry Prediction  
> A town pays $1 million for flood repairs in an ordinary year. In each year there is a 1\% chance of a great flood that makes the bill $201 million. Years are independent.
>
> Imagine 1,000 such towns, each with 30 years of records. Will most of them report an average annual cost **near** the expected value, **below** it, or **above** it? Write down a number.

> [!check]- Answer & Why  
> The expected value is $0.99 \times 1 + 0.01 \times 201 = 3$, or $3 million.
>
> Most towns report **$1 million**, below it. The chance of 30 years with no great flood is $0.99^{30} \approx 0.74$, so about 740 of the 1,000 towns never see the event that supplies two of the three million.

### Concrete-to-Abstract Model

#### Concrete: the flood ledger

A **running average** is the average of everything seen so far, recalculated after each new draw. After $n$ draws $x_1, x_2, \dots, x_n$:

$$
\text{running average} = \frac{x_1 + x_2 + \dots + x_n}{n}
$$

```mermaid
flowchart LR
  Y(("One year")) -->|"0.99: cost 1"| O["Adds 0.99 to the expected value"]
  Y -->|"0.01: cost 201"| F["Adds 2.01 to the expected value"]
  R(("30-year record")) -->|"0.74: no great flood"| A["Average reads 1.00"]
  R -->|"0.22: one great flood"| B["Average reads 7.67"]
  R -->|"0.04: two or more"| C["Average reads 14.33 or higher"]
```

No 30-year record can report 3. It reads far too low or far too high.

The **law of large numbers** says: if draws are independent, come from the same unchanging rule, and that rule has a finite expected value (also called its mean), then the running average **converges** to it. "Converges" means it gets close and stays close as draws keep coming.

The law holds for the flood town. It does **not** say that 30 draws, or any particular number, is enough.

#### Why one draw can move everything

The running average can be updated one draw at a time:

$$
\text{new average} = \text{old average} + \frac{x - \text{old average}}{n}
$$

Here $x$ is the newest draw and $n$ counts it. The gap between the draw and the old average is shared across all $n$ draws.

A great flood arriving in year 30, after an average of 1, moves the average by $200/30 \approx 6.67$. The same flood in year 1,000 moves it by only $0.2$. **An average settles when gaps large enough to move it stop arriving.**

#### Representational: code three kinds of draw

`random.gauss(3, 1)` draws from a bell pattern with mean 3 and standard deviation 1. `random.paretovariate(a)` draws a size of at least 1 from a power-law rule in which doubling the size divides the chance of exceeding it by $2^a$. A **seed** fixes the random sequence, so a rerun repeats it.

```python
import random

def running_average(draw, checkpoints):
    total = 0.0
    results = []
    for n in range(1, max(checkpoints) + 1):
        total = total + draw()
        if n in checkpoints:
            results.append((n, round(total / n, 2)))
    return results

def bell():
    return random.gauss(3, 1)

def tail_factor_2_8():
    return random.paretovariate(1.5)   # true mean is 3

def tail_factor_2():
    return random.paretovariate(1.0)   # no finite mean

checkpoints = [10, 100, 1000, 10000, 100000, 1000000]
for draw in [bell, tail_factor_2_8, tail_factor_2]:
    for seed in [1, 2, 3, 4, 5]:
        random.seed(seed)
        print(draw.__name__, seed, running_average(draw, checkpoints))
```

Lowest to highest running average across the five seeds (run on Python 3.12):

| Draws | Bell | Factor 2.8 | Factor 2 |
| --- | --- | --- | --- |
| 10 | 2.58 to 3.36 | 1.59 to 3.32 | 2.12 to 6.89 |
| 100 | 2.75 to 3.06 | 2.63 to 3.94 | 5.95 to 15.58 |
| 1,000 | 2.97 to 3.05 | 2.68 to 2.87 | 6.81 to 8.44 |
| 10,000 | 2.99 to 3.01 | 2.88 to 3.15 | 9.63 to 28.04 |
| 100,000 | 3.00 | 2.87 to 3.57 | 10.28 to 165.58 |
| 1,000,000 | 3.00 | 2.97 to 3.05 | 14.42 to 32.92 |

Notice the factor 2.8 column at 1,000 draws. All five runs sit below 3 and close together. They **agree with each other and are all too low**.

#### See the jump

The chart follows seed 4. It was chosen because it contains an unusually large early draw, so treat it as a vivid case rather than a typical one.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 440" width="100%" role="img" font-family="sans-serif" font-size="12" fill="currentColor">  
<title>(svg_diagram) Running averages from seed 4: bell, power-law factor 2.8, power-law factor 2</title>  
<text x="60" y="18" font-weight="bold">(svg_diagram) Top: the mean exists and is 3</text>  
<path d="M60 40V190H580" fill="none" stroke="currentColor" />  
<text x="50" y="194" text-anchor="end">1</text>  
<text x="50" y="144" text-anchor="end">3</text>  
<text x="50" y="94" text-anchor="end">5</text>  
<text x="50" y="44" text-anchor="end">7</text>  
<path d="M60 140H580" stroke="currentColor" stroke-dasharray="2 4" opacity="0.6" />  
<polyline fill="none" stroke="`#3b82f6`" stroke-width="2" points="60,136 68,138 75,137 81,133 89,135 98,136 105,140 113,141 119,140 127,142 134,140 142,141 149,140 157,139 164,140 171,138 179,137 186,137 194,138 201,138 209,138 216,139 223,139 231,139 238,138 246,138 253,138 261,138 268,139 275,139 283,139 290,140 580,140" />  
<polyline fill="none" stroke="`#ea580c`" stroke-width="2" stroke-dasharray="7 3" points="60,167 68,169 75,171 81,166 89,162 98,164 105,161 113,164 119,159 127,159 134,161 142,144 149,147 157,145 164,146 171,137 179,135 186,134 194,136 201,140 209,142 216,140 223,139 231,138 238,139 246,141 253,140 261,140 268,143 275,144 283,145 290,142 298,143 305,144 313,146 320,146 327,146 335,144 342,144 350,139 357,140 365,141 372,141 379,140 387,140 394,47 402,61 409,74 417,84 424,93 431,101 439,106 446,111 454,115 461,120 469,124 476,126 483,128 491,130 498,132 506,133 513,134 521,136 528,137 535,137 543,138 550,138 558,138 565,138 573,138 580,139" />  
<text x="380" y="48" fill="`#3b82f6`">solid: bell</text><text x="380" y="64" fill="`#ea580c`">dashed: factor 2.8</text>  
<text x="60" y="230" font-weight="bold">Bottom: factor 2, no mean (scale: each step is 10 times more)</text>  
<path d="M60 245V390H580" fill="none" stroke="currentColor" />  
<text x="50" y="394" text-anchor="end">1</text>  
<text x="50" y="347" text-anchor="end">10</text>  
<text x="50" y="301" text-anchor="end">100</text>  
<text x="50" y="254" text-anchor="end">1000</text>  
<polyline fill="none" stroke="`#dc2626`" stroke-width="2" points="60,367 68,369 75,371 81,366 89,364 98,366 105,364 113,366 119,363 127,363 134,364 142,345 149,347 157,347 164,349 171,342 179,341 186,343 194,344 201,346 209,347 216,346 223,346 231,346 238,347 246,348 253,346 261,347 268,349 275,349 283,350 290,347 298,347 305,348 313,349 320,349 327,349 335,344 342,345 350,337 357,338 365,340 372,341 379,337 387,338 394,251 402,254 409,258 417,261 424,264 431,268 439,271 446,274 454,277 461,280 469,283 476,286 483,290 491,293 498,295 506,298 513,301 521,304 528,307 535,309 543,312 550,313 558,315 565,315 573,317 580,319" />  
<text x="60" y="408" text-anchor="middle">10</text>  
<text x="164" y="408" text-anchor="middle">100</text>  
<text x="268" y="408" text-anchor="middle">1,000</text>  
<text x="372" y="408" text-anchor="middle">10,000</text>  
<text x="476" y="408" text-anchor="middle">100,000</text>  
<text x="580" y="408" text-anchor="end">1,000,000</text>  
<text x="320" y="430" text-anchor="middle">number of draws (each step is 10 times more)</text>  
</svg>

At draw 14,384, the factor 2.8 average stood at 3.00 and looked finished. One draw of size 61,656 lifted it to 7.29. A draw that large this early happens in only about 1 run in 1,000.

Under the factor 2 rule, the same underlying random number produced a draw of about 15.3 million, and the average went from 12.96 to 1,077.

#### Abstract: the doubling ladder

Picture sizes as rungs: 1 to 2, 2 to 4, 4 to 8, and so on. Moving up a rung doubles the size and divides the chance by the doubling factor $d$. So each rung adds $2/d$ times as much to the mean as the rung below.

| Factor $d$ | Each higher rung adds | Running average |
| --- | --- | --- |
| More than 4 | Less than half as much | Behaves much like the bell case in the very long run |
| Above 2, up to 4 | Less, but at least half as much | **Slow convergence:** a mean exists, but rare draws keep it off target for a very long time |
| 2 or less | As much or more | **Failed convergence:** the rungs never add to a finite total, so there is no mean to reach |

**Invariant:** check whether a finite mean exists, then whether your record is long enough to have sampled the sizes that build it.

### Worked → Faded Practice + Misconception Repair

#### Worked example: audit a memo

> "Flood repairs averaged $1 million over 30 years. The record is long, so reject insurance costing $4 million a year."

The town has a $20 million reserve. Comparable river towns suggest a 1\% yearly chance of a $201 million year. A consultant argues this town's chance is 0.1%. Give the two claims even starting odds. These are illustrative figures.

**1. Separate the record from the rule.** The $1 million describes what happened. The decision depends on what can happen.

**2. Ask how strongly the calm record favors the consultant.** The likelihood of 30 calm years is $0.99^{30} = 0.740$ at 1%, and $0.999^{30} = 0.970$ at 0.1%. The likelihood ratio is $0.740 / 0.970 = 0.76$.

*Why:* both claims predict calm, so calm barely separates them. Odds of 1:1 become 0.76:1, leaving a probability of about 0.43 for the 1% claim.

**3. Compute expected cost.** It is $3 million at 1\% and $1.2 million at 0.1%. Weighted by belief:

$$
0.43 \times 3 + 0.57 \times 1.2 \approx 2.0
$$

*Why:* even after crediting the calm years, the estimate is double the memo's figure.

**4. Check survival.** A $201 million bill exceeds the reserve. The chance of at least one in the next 30 years is $0.43 \times 0.26 + 0.57 \times 0.03 \approx 0.13$.

*Why:* an expected value includes paths the town may be unable to live through. Ruin is an absorbing state.

**5. State the judgment.** Insurance costs more than the expected repair bill. Its case rests on removing a roughly 13% chance of an unpayable bill, assuming the insurer can pay. The memo's "$4 million versus $1 million" comparison misses both the true size of the estimate and the risk of ruin.

#### Faded practice: your turn

> [!question] Faded Step 1: the recall record  
> A firm pays $2 million in an ordinary month. With chance 0.005 a month, a recall makes the bill $802 million. Its 60-month record has no recall.
>
> The branches are 0.995 and 0.005, which cover every case. Now find:
>
> 1. The expected monthly cost.
> 2. The chance of a 60-month record with no recall.
> 3. The running average if month 60 had instead brought the first recall.

> [!check]- Answer & Why
>
> 1. $0.995 \times 2 + 0.005 \times 802 = 6.0$, or $6 million. The rare branch supplies about $4 million of it.
> 2. $0.995^{60} \approx 0.74$. A record reading one third of the true mean is the most likely record.
> 3. $2 + (802 - 2)/60 \approx 15.33$, or $15.33 million. One month turns a large underestimate into a large overestimate.

> [!question] Faded Step 2: complete the code  
> Fill in the blank so that `average` is always the running average.
>
> 
>
```python
def running_average(draw, n):
    average = 0.0
    for i in range(1, n + 1):
        x = draw()
        average = average + __________
    return average
```

> [!check]- Answer & Why  
> `(x - average) / i`
>
> The new draw's gap from the old average is shared across all `i` draws seen so far. Dividing by the final count `n` would give the wrong running value inside the loop.

#### Misconception repair

**Tempting claim:** "A long quiet track record reveals the true average risk."

It feels right because averages do settle for many familiar quantities, and the law of large numbers sounds like a promise. Repair it in four parts:

- **Length depends on rarity.** Thirty years is short for an event with a 1% yearly chance.
- **Bell intuition does not carry over.** In a bell pattern, common values and modest departures build the mean. In a fat tail, very rare sizes can supply much of it.
- **Confidence is not accuracy.** More calm years may make a forecaster surer. Yet about 740 of the 1,000 towns would report $1 million, agree with one another, and be wrong by a factor of three.
- **The average is not your experience.** The $3 million is an average across many possible town-years. A town's own 30 years can read 1.00 or 7.67, never 3. If one bill ruins it, later calm years cannot repair its path.

Slow convergence also shows up without a chosen seed. In a separate check of 10,000 runs of the factor 2.8 rule, about 72% of 30-draw averages fell below the true mean. At 1,000 draws, about 69% still did.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A colleague says, "The law of large numbers guarantees our 40-year average is close to the true mean." Give two separate reasons this does not follow.

> [!check]- Answer & Why  
> Any two of these:
>
> - The law describes what happens as draws keep accumulating. It does not promise that 40 is enough.
> - It requires a finite mean, which a factor of 2 or less does not provide.
> - It requires independent draws from an unchanging rule. If conditions have shifted, old years may describe a different rule.

> [!question] 2. Compute the jump  
> After 199 draws the running average is 5. The 200th draw is 1,005. What is the new average, and what does this show?

> [!check]- Answer & Why  
> $5 + (1005 - 5)/200 = 10$.
>
> One draw doubled an average built from 199 others. A long stable stretch does not limit the size of the next gap.

> [!question] 3. Transfer: a risk memo  
> "Our data-incident cost has averaged $0.3 million for eight stable years. Budget that per incident; no extra protection is needed." Data from many similar organizations suggest that each doubling of incident cost halves the chance of exceeding it.
>
> What is wrong, and what should a better memo do?

> [!check]- Answer & Why  
> A factor of 2 means the fitted rule has **no finite mean**. The stable $0.3 million summarizes past incidents but is not a dependable long-run budget figure.
>
> Real losses may have an upper limit, which would make a mean exist. That mean could depend heavily on sizes near the limit, which eight calm years may never have tested.
>
> A better memo would:
>
> - check whether the outside data fit this organization, updating the belief as evidence arrives
> - report typical cost and large-loss exposure separately
> - name any real limit on loss and how it is enforced
> - test whether the organization survives an incident many times larger than any seen
> - consider insurance or a contractual cap, comparing its cost with the ruin it prevents

### Retention Anchors

**Core primitives**

- **Running average:** total so far divided by draws so far.
- **Law of large numbers:** with independent draws, one unchanging rule and a finite mean, the running average converges to that mean.
- **Slow convergence:** the target exists, but practical record lengths can stay far from it.
- **Failed convergence:** there is no finite mean for the average to reach.

**Causal edges**

- A new draw moves the average by its gap from the old average divided by $n$.
- Rare large case missing from the record → average reads low.
- Rare large case appears early → average may read high for a long time.
- Calm record → only weak evidence between two claims that both predict calm.

**Boundary conditions**

- A stable-looking line is not proof of convergence.
- A finite mean does not guarantee that a short record finds it.
- A correct expected value does not show that one decision-maker can survive the path.

**Next:** what makes some tails fatter than others.

## What Fattens a Tail

## What Fattens a Tail

### Advance Organizer

You have seen two shapes of randomness. The **bell** (normal pattern) makes huge outcomes vanishingly rare. A **fat tail** leaves them rare but still likely enough to matter.

- **From Fat Tails and Power Laws:** in a fat-tailed quantity, the largest case can dominate the total, and running averages settle slowly or not at all.
- **From Sharing Risk and Hidden Common Causes:** spreading risk across many bets helps when they are independent, and helps much less when one cause hits them all.

This unit asks what *produces* the extra extremes. A bell is a good model when an outcome comes from pushes that are:

| Condition | Plain meaning |
| --- | --- |
| **Many** | Lots of separate pushes |
| **Small** | No single push matters much |
| **Independent** | One push tells you nothing about another |
| **Added** | The pushes are summed |

When you read a risk memo, your job is to find where this recipe breaks.

> [!question] Entry Prediction  
> A hospital has three backup generators. Each one fails to start on about 2 of every 100 outage nights.
>
> On what share of outage nights do **all three** fail?
>
> - (a) About 1 night in 125,000
> - (b) About 1 night in 100
> - (c) These numbers are not enough to tell
>
> Write down your choice **and** how confident you are (50% to 100%) before opening the answer.

> [!check]- Answer & Why  
> **(c).** Answer (a) comes from $0.02 \times 0.02 \times 0.02$. That multiplication is valid only if the failures are independent, and nothing above says they are. Answer (b) is possible, as the next section shows.
>
> If you chose (a) with high confidence, notice that the arithmetic felt solid while the assumption under it went unchecked. Feeling sure and being right are separate things.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: A shared cause

Now add one fact. All three generators sit in the same basement.

<!-- tapestry-visual:start id=ch06.it05.v1 -->
![Cutaway of a basement holding three generators, with one level of floodwater reaching all of them.](Attachments/ch06_it05_v1.jpg)
*Three machines, one basement: a single flood reaches every backup.*
<!-- tapestry-visual:end id=ch06.it05.v1 -->

Suppose the basement floods on 1 outage night in 100, and a flood stops all three. On dry nights, each generator fails on its own 1 time in 100.

```mermaid
flowchart TD
    A(("Outage night")) -->|"Flood 0.01"| B["All three fail: 1.00"]
    A -->|"Dry 0.99"| C(("Each fails on its own"))
    C -->|"0.000001"| D["All three fail"]
    C -->|"0.999999"| E["At least one runs"]
```

**Worked example**

1. **One generator's failure rate:** $0.01 + 0.99 \times 0.01 = 0.0199$, about 2%. *Why:* there are two separate paths to failure, flood or own fault, so we add across paths.
2. **All three, with the shared basement:** $0.01 \times 1 + 0.99 \times 0.01^3 \approx 0.0100$. *Why:* we multiply along each path, then add.
3. **All three, wrongly assuming independence:** $0.0199^3 \approx 0.0000079$. *Why it is wrong:* it treats three floods as three separate pieces of bad luck, when there is only one flood.

The true chance is about **1,270 times** the naive one.

#### Step 2: Look at the whole shape

Here are 1,000,000 outage nights under each model. Both give every generator the same 1.99% failure rate.

| Generators failed | Independent model | Shared basement |
| --- | --- | --- |
| 0 | 941,480 | 960,596 |
| 1 | 57,348 | 29,109 |
| 2 | 1,164 | 294 |
| **3** | **8** | **10,001** |

The shared basement produces *more* perfect nights and *fewer* partial failures. Everyday records look better, while total failure is far more common. The average number of failed generators is identical in both columns (0.0597 per night), so the average cannot reveal the difference.

This is **correlated failure**: parts failing together more often than their separate failure rates would suggest if they were independent. The thing they share (a room, a supplier, a power feed, an assumption) is a **shared dependency**.

> [!question] Faded Example  
> A factory has two suppliers. In 5% of months a port closure stops both. In other months, each fails on its own with probability 3%.
>
> 1. One supplier's monthly failure rate = $0.05 + 0.95 \times __$
> 2. Both fail, correct method = $0.05 + 0.95 \times __$
> 3. Both fail, naive independence = $(\_\_)^2$
> 4. Which number should the factory plan around, and why?

> [!check]- Answer & Why
>
> 1. $0.05 + 0.95 \times 0.03 = 0.0785$
> 2. $0.05 + 0.95 \times 0.03^2 \approx 0.0509$
> 3. $0.0785^2 \approx 0.0062$
> 4. About **5.1%**, roughly 8 times the naive 0.6%. The port closure is one event that reaches both suppliers. Having two suppliers protects well against each one's private troubles and not at all against the closure.

#### Step 3: Cascades and feedback

A **cascade** is a chain in which one failure raises the chance of the next. No outside flood is needed.

Five power lines share 80 units of load, 16 each. A line shuts off if it must carry more than its limit. Assume load always splits evenly among the survivors.

```mermaid
flowchart LR
    A["A line shuts off"] --> B["Survivors take its load"]
    B --> C{"Load above limit?"}
    C -->|"Yes"| A
    C -->|"No"| D["Cascade stops"]
```

**Worked example**

| Limit per line | Lines lost at first | Load on each survivor | Result |
| --- | --- | --- | --- |
| 19 | 1 | $80/4 = 20$ | Over the limit, so all collapse |
| 21 | 1 | $80/4 = 20$ | Holds |
| 21 | 2 | $80/3 \approx 26.7$ | Over the limit, so all collapse |

*Why this matters:* a small change in spare room (19 versus 21) separates a one-line nuisance from a total blackout. The size of the outcome is not proportional to the size of the trigger.

A cascade is one form of **feedback**, where the result of a process loops back and changes what happens next. **Self-reinforcing** feedback pushes further in the same direction: withdrawals from a bank frighten others into withdrawing. **Dampening** feedback pushes back: a long queue discourages new arrivals.

> [!question] Faded Example  
> Six pumps share 120 units of flow equally. Each shuts off above 25 units.
>
> 1. One pump fails. What does each survivor carry, and what happens?
> 2. A second pump fails. What does each survivor carry, and what happens?

> [!check]- Answer & Why
>
> 1. $120/5 = 24$. This is under 25, so the damage stays at one pump.
> 2. $120/4 = 30$. This is over 25, so the remaining pumps shut off too.
>
> The system can absorb one loss, and a second loss is effectively a loss of all six. Counting "six pumps" overstates the protection.

#### Step 4: Multiplicative growth

**Additive growth** changes a quantity by a fixed *amount* each step. **Multiplicative growth** changes it by a *factor*, so each step's size depends on the current size.

Start at 100 and flip a fair coin 10 times.

- **Additive:** heads adds 50, tails subtracts 40.
- **Multiplicative:** heads multiplies by 1.5, tails by 0.6.

The first flip looks the same in both: 150 or 90. After 10 flips:

| After 10 flips | Additive | Multiplicative |
| --- | --- | --- |
| Average across players | 150 | about 163 |
| Median player | 150 | about 59 |
| Luckiest path (1 in 1,024) | 600 | about 5,767 |
| Luckiest ÷ average | 4 | about 35 |

*Why:* a 50% gain on 100 adds 50, but a 50% gain on 1,000 adds 500. Later pushes stop being small. A few lucky runs grow enormous and pull the average up.

About **83%** of multiplicative players finish below the average. The average across many parallel players is not what one player should expect to get. That is the non-ergodic trap again, now visible as a stretched tail.

#### Step 5: The invariant rule

| What you spot | Bell condition broken | Question to ask |
| --- | --- | --- |
| Shared dependency | Independent | What one thing could hit many parts at once? |
| Cascade or self-reinforcing feedback | Independent, and often Small | Does one failure or action make the next more likely? |
| Multiplicative growth | Added, and eventually Small | Does each step scale with the current size? |

**Rule:** before trusting a bell, or multiplying separate failure chances together, check for all three.

### First-Principles Mechanism & Misconceptions

#### Why independence keeps tails thin

With many independent pushes, a huge total needs most of them to point the same way by coincidence. That is like hundreds of coins nearly all landing heads.

A link between the pushes removes the need for coincidence. One flood, one trip or one early lucky break can line up many of them.

For a shared cause $C$, the calculation is:

$$
P(\text{all fail}) = P(C)\,P(\text{all fail}\mid C) + P(\text{not } C)\,P(\text{all fail}\mid \text{not } C)
$$

If $C$ is very likely to take everything down, the first term sets a floor. Adding more generators to the same basement shrinks the second term and leaves the first untouched.

#### Misconception: "Rare alone means rare together"

> [!question] Predict  
> Pump A fails on 1 day in 100. So does pump B. What are the lowest and highest possible chances that both fail on the same day?

> [!check]- Answer & Why  
> **Refute:** the answer can be anywhere from **0** to **1 in 100**. It is 0 if they never fail on the same day, and 1 in 100 if they always fail together. The value 1 in 10,000 is only the special case of independence.
>
> **Repair:** separate failure rates give you a range. To find the joint chance, you need to know what the parts share and how one failure affects the other.

#### Why a clean record can mislead

In the basement model, the chance of seeing **no flood** in 100 outage nights is $0.99^{100} \approx 37\%$. A hospital could easily have a spotless record and still face the 1% total failure on every outage. Zero observed failures does not mean zero risk.

The exposure also builds up. If nights are independent of each other, the chance of at least one total failure in 20 outage nights is $1 - 0.99^{20} \approx 18\%$. The naive model says about 0.016%.

#### Boundary conditions

- **A link does not guarantee a power law.** The three mechanisms can make extremes much more common than a bell predicts. Whether the tail follows the power-law doubling rule needs separate evidence. For example, independent random multiplying by itself gives a long upper tail that is not necessarily a power law.
- **Not all feedback fattens.** Dampening feedback tends to pull outcomes back toward the middle.
- **Spare room can stop a cascade,** but only up to a point, as the 21-unit lines showed.
- **Weak links matter less than strong ones.** Few real parts are perfectly independent. Ask whether the link is strong and widespread enough to change the answer.

### Contrasting Cases

| Case | What links the pieces | Verdict |
| --- | --- | --- |
| **Fukushima, 2011:** a tsunami flooded most of the emergency diesel generators | One wave reached many backups | Shared dependency |
| **North American blackout, 2003:** line failures in Ohio spread until about 50 million people lost power | Lost lines pushed load onto others | Cascade |
| **A video app where viewers share clips, bringing more viewers who share** | Current audience sets the size of the next step | Multiplicative growth through self-reinforcement |
| **Non-example:** a shop's daily takings from thousands of unrelated, small purchases | Little links one purchase to another | A bell is a reasonable first model |

The non-example can change. A payday, a storm or a viral post would give thousands of customers a shared cause. The verdict belongs to the *structure in that situation*, not to the label "shop sales."

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Name the three tail fatteners. For each, say which part of "many, small, independent, added" it breaks, and why.

> [!check]- Answer & Why
>
> - **Correlated failure from a shared dependency** breaks *independent*: one cause moves many parts together.
> - **Cascade or self-reinforcing feedback** breaks *independent*: one event changes the odds of the next. A small trigger can also end up having a large effect.
> - **Multiplicative growth** breaks *added*: factors compound, so later changes can be large in absolute size.

> [!question] 2. Discrimination  
> Which of these has a structure that fattens a tail?
>
> - (a) The total weight of 20 unrelated passengers in a lift
> - (b) 40 bank branches that all receive the same software update overnight
> - (c) Drivers who hear about a traffic jam and take other roads
> - (d) A fund that reinvests everything, gaining or losing a percentage each year

> [!check]- Answer & Why
>
> - (a) **No.** The weights are many, fairly small, largely independent and added.
> - (b) **Yes.** One faulty update can break all 40 branches together.
> - (c) **No.** This is dampening feedback, which eases the jam.
> - (d) **Yes.** The results multiply, so the average can sit well above what a typical path achieves.

> [!question] 3. Novel transfer  
> A memo says: "We run 4 servers. Each is down on 1% of days, so all four are down on 1 day in 100 million. We are very confident."
>
> You learn that:
>
> - All four use one power feed, which fails on 0.5% of days and stops them all.
> - Each server can handle 100 units and normally carries 70. Load splits evenly, and an overloaded server shuts off.
> - The 1% covers each server's own faults only.
>
> What is wrong, how large is the error, and what would you change?

> [!check]- Answer & Why  
> **Shared dependency:** the power feed alone puts total failure at no less than 0.5%, or 1 day in 200. That is 500,000 times the memo's figure.
>
> **Cascade:** total load is $4 \times 70 = 280$. With 3 servers each carries about 93, which holds. With 2 each carries 140, so both shut off. **Any two own faults take down all four.**
>
> The chance of at least two own faults is $1 - 0.99^4 - 4(0.01)(0.99^3) \approx 0.00059$.
>
> **Combined:** $0.005 + 0.995 \times 0.00059 \approx 0.0056$ per day. If days are independent, the chance of at least one total outage in a year is $1 - (1 - 0.0056)^{365} \approx 87\%$.
>
> **Changes:** add a separate power feed, and add enough spare capacity to survive losing two servers (each would need to handle at least 140 units). More servers on the same feed would leave the 0.5% floor in place.
>
> The memo's confidence came from correct multiplication applied to the wrong structure. This is model error.

> [!question] 4. Spiral link  
> An insurer covers 5,000 houses in one coastal town against typhoon damage and says pooling makes total claims predictable. Separately, a manager trusts a forecast because five analysts agree, though all five used the same spreadsheet. What mistake do they share?

> [!check]- Answer & Why  
> Both **count items when they should count independent sources of luck or evidence.**
>
> One typhoon can damage thousands of houses together, so pooling them does little against that cause. Five analysts copying one spreadsheet are echoes: an error in it appears five times, and averaging does not remove it.
>
> Pooling still smooths unrelated losses such as individual kitchen fires. Extra analysts still help when they bring separate data or methods.

### Retention Anchors

**Primitives**

- **Bell recipe:** many, small, independent, added.
- **Correlated failure:** parts fail together more often than independence predicts.
- **Cascade:** one failure raises the chance of the next.
- **Feedback:** results loop back, either reinforcing or dampening.
- **Multiplicative growth:** each step scales with the current size.

**Causal edges**

- Shared dependency → failures arrive together → more total failures.
- Load shifts to survivors → limit exceeded → further failures.
- Repeated multiplication → a few enormous paths → average rises above typical.

**Refuted misconceptions**

- "Rare alone means rare together." Separate rates do not fix the joint chance.
- "A bell fits the extremes." Check the recipe first.
- "The average is what I will get." Under multiplicative growth, most players can finish below it.
- "I am confident and the arithmetic is right, so the answer is right." The assumptions need their own check.

## Reading Tail Summaries

## Reading Tail Summaries

### Advance Organizer

**Goal.** Take a one-line risk summary such as "1-in-100-year event" or "99% safe" and work out three things: how likely trouble is over the whole time you are exposed, where the "safe" range ends, and how bad things get past that point.

**What you bring:**

- **Fat tails:** in some processes, very large cases are rare but not negligible, and one of them can outweigh many ordinary ones.
- **Ruin and repeated exposure:** a small chance of an unrecoverable loss, faced again and again, adds up to a large chance.
- **Expected value from repeated plays:** expected value is the long-run average over many plays, so it need not describe any single play.

**When to use this.** Use it whenever a forecast, strategy or risk memo compresses the bad cases into one number. In the earlier unit on sigma claims, you asked what distribution shape a "5-sigma" statement assumed. Here you ask what a percentile or return period leaves out.

> [!question] Entry Prediction  
> A town's flood wall is built to the "100-year flood" level. That flood arrived last year. A family now takes a 30-year loan on a house behind the wall. Treat years as independent.
>
> 1. What is the chance of such a flood this year?
> 2. What is the chance of at least one during the 30 years?

> [!check]- Answer & Why
>
> 1. **1%.** "100-year" describes the chance in each year. Last year's flood does not use it up.
> 2. **About 26%**, from $1 - 0.99^{30}$. A tempting answer is "nearly zero, because we just had one". Another is $30 \times 1\% = 30\%$, which counts years with two or more floods more than once.

### Conceptual Why + Worked Example

#### Idea 1: Exceedance probability and return period

Picture a 100-sided die rolled once each year. A roll of 1 means the flood level is exceeded (the water goes over it).

- The **exceedance probability** $p$ is the chance, in one period, of going over a stated level. Here $p = 0.01$.
- The **return period** $T$ is the long-run average spacing between exceedances:

$$
T = \frac{1}{p}
$$

$T = 100$ years is an average gap, not a timetable. The die has no memory, so two exceedances can come in back-to-back years, and a gap can last far longer than a century.

To find the chance over $n$ periods, do not add up all the ways of getting one, two or more hits. Find the single path with **no** hits, then use the complement rule:

$$
P(\text{at least one in } n \text{ periods}) = 1 - (1-p)^n
$$

This requires the same $p$ each period and independent periods.

| Years exposed to a 100-year flood | 1 | 10 | 30 | 70 | 100 |
| --- | --- | --- | --- | --- | --- |
| Chance of at least one | 1% | 9.6% | 26.0% | 50.5% | 63.4% |

Even over a full century, the flood is not guaranteed.

#### Idea 2: Percentile loss

Run a simulation of 1,000 years and sort the yearly losses from smallest to largest. The **99th-percentile loss** is the level that 99% of those years stay at or below. Here that is the 990th loss in the sorted list. Finance memos may call this *value at risk*.

It marks where the worst 1% **begins**. It says nothing about how far that 1% reaches. So it is **not** the worst that can happen.

#### Idea 3: Average loss beyond the threshold

The **threshold** is the percentile loss you just found. The **average loss beyond the threshold** is the mean of only those losses that exceed it. Finance memos may call this *expected shortfall*. It answers: "When we do land in the other 1%, how bad is it on average?"

#### Worked example: two warehouses, one "99% safe" claim

A memo says that both Site A and Site B are "99% safe: yearly flood loss stays at or below $2 million." The firm will use one site for 20 years. It can absorb at most $10 million in one year, and a larger loss ends the business.

The bars below show the 10 worst years out of 1,000 for each site.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 400" role="img" aria-label="Ten worst years for Site A and Site B. Both start just above 2 million dollars. All Site A losses stay below the 10 million cash limit. Three Site B losses exceed it, the largest 60 million." font-family="sans-serif" font-size="12">  
<title>Same percentile, different tails (svg_diagram)</title>  
<rect width="640" height="400" fill="`#ffffff`" />  
<text x="20" y="22" font-size="15" font-weight="bold" fill="`#111111`">Same percentile, different tails (svg_diagram)</text>  
<text x="20" y="54" fill="`#111111`">Site A: 10 worst years, loss in millions</text>  
<g fill="`#4a6fa5`">  
<rect x="80" y="103.7" width="30" height="6.3" /><rect x="128" y="103.4" width="30" height="6.6" /><rect x="176" y="103.1" width="30" height="6.9" /><rect x="224" y="102.8" width="30" height="7.2" /><rect x="272" y="102.5" width="30" height="7.5" /><rect x="320" y="102.2" width="30" height="7.8" /><rect x="368" y="101.9" width="30" height="8.1" /><rect x="416" y="101.6" width="30" height="8.4" /><rect x="464" y="101" width="30" height="9" /><rect x="512" y="99.8" width="30" height="10.2" />  
</g>  
<line x1="70" y1="80" x2="552" y2="80" stroke="`#b03020`" stroke-width="1.5" stroke-dasharray="6 4" />  
<text x="558" y="84" fill="`#b03020`">limit 10</text>  
<line x1="70" y1="104" x2="552" y2="104" stroke="`#333333`" stroke-width="1" stroke-dasharray="2 3" />  
<text x="558" y="108" fill="`#333333`">99th: 2</text>  
<g text-anchor="middle" fill="`#111111`">  
<text x="95" y="126">2.1</text><text x="143" y="126">2.2</text><text x="191" y="126">2.3</text><text x="239" y="126">2.4</text><text x="287" y="126">2.5</text><text x="335" y="126">2.6</text><text x="383" y="126">2.7</text><text x="431" y="126">2.8</text><text x="479" y="126">3.0</text><text x="527" y="126">3.4</text>  
</g>  
<text x="20" y="170" fill="`#111111`">Site B: 10 worst years, loss in millions</text>  
<g fill="`#4a6fa5`">  
<rect x="80" y="363.4" width="30" height="6.6" /><rect x="128" y="362.5" width="30" height="7.5" /><rect x="176" y="361" width="30" height="9" /><rect x="224" y="359.5" width="30" height="10.5" /><rect x="272" y="358" width="30" height="12" /><rect x="320" y="355" width="30" height="15" /><rect x="368" y="349" width="30" height="21" />  
</g>  
<g fill="`#b03020`">  
<rect x="416" y="337.6" width="30" height="32.4" /><rect x="464" y="304" width="30" height="66" /><rect x="512" y="190" width="30" height="180" />  
</g>  
<line x1="70" y1="340" x2="552" y2="340" stroke="`#b03020`" stroke-width="1.5" stroke-dasharray="6 4" />  
<text x="558" y="344" fill="`#b03020`">limit 10</text>  
<line x1="70" y1="364" x2="552" y2="364" stroke="`#333333`" stroke-width="1" stroke-dasharray="2 3" />  
<text x="558" y="368" fill="`#333333`">99th: 2</text>  
<g text-anchor="middle" fill="`#111111`">  
<text x="95" y="386">2.2</text><text x="143" y="386">2.5</text><text x="191" y="386">3.0</text><text x="239" y="386">3.5</text><text x="287" y="386">4.0</text><text x="335" y="386">5.0</text><text x="383" y="386">7.0</text><text x="431" y="386">10.8</text><text x="479" y="386">22</text><text x="527" y="386">60</text>  
</g>  
</svg>

**Step 1: Translate the claim.** "99% safe at $2M" means $p = 1\%$ per year of exceeding $2M, so $T = 100$ years.  
*Why:* this states the period and the level, both of which "99% safe" can hide.

**Step 2: Convert to lifetime exposure.** $1 - 0.99^{20} = 18.2\%$.  
*Why:* the firm lives through 20 years, not one.

**Step 3: Open the other 1%.** Add each row of 10 losses and divide by 10.

|  | 99th-percentile loss | Average beyond it | Largest simulated |
| --- | --- | --- | --- |
| Site A | $2M | $26/10 =$ $2.6M | $3.4M |
| Site B | $2M | $120/10 =$ $12M | $60M |

*Why:* the two sites are identical on the memo's number and very different past it.

**Step 4: Compare with the ruin limit.** The decision tree keeps every year in exactly one branch.

```mermaid
flowchart LR
    D["Choose a site<br/>(losses in millions)"]
    D -->|Site A| A(("One year"))
    D -->|Site B| B(("One year"))
    A -->|990 in 1,000| A1["Loss 2 or less"]
    A -->|10 in 1,000| A2["Loss above 2, at most 3.4<br/>firm survives"]
    B -->|990 in 1,000| B1["Loss 2 or less"]
    B -->|10 in 1,000| T(("The other 1%"))
    T -->|7 of the 10| B2["Loss above 2, at most 10<br/>firm survives"]
    T -->|3 of the 10| B3["Loss above 10<br/>RUIN"]
```

For Site B, the yearly chance of ruin is $3/1000 = 0.3\%$, a return period of about 333 years. Over 20 years it is $1 - 0.997^{20} = 5.8\%$, about 1 in 17.  
*Why:* "1-in-333-year" sounds remote until you convert it to your own exposure.

For Site A, no simulated year reaches ruin. Zero observed cases does not prove it is impossible.

**Step 5: Bring in expected value, then check ergodicity.** Suppose the other 990 years look the same at both sites, and Site B's rent is $0.2M a year cheaper.

- The tail's share of expected yearly loss is $p \times$ (average beyond the threshold).
- For A this is $0.01 \times 2.6 =$ $0.026M. For B it is $0.01 \times 12 =$ $0.12M.
- B's extra expected loss is $0.094M, less than the $0.2M saved. **Expected value favors B.**

*Why that is not the end:* the expected value averages across many firm-years. One firm lives through its years in sequence, and ruin is an absorbing state (there is no coming back from it). Later rent savings cannot rescue a firm that has already failed. A sound recommendation reports both facts: B is better on average, and it carries a 5.8% chance of ending the firm that A did not show.

### Faded Example

A hospital memo says: "Backup power is 99.5% safe: in a given year, total outage stays at or below 4 hours." The building will be used for 25 years. Reserves cover 24 hours, and patients are endangered beyond that. In 2,000 simulated years, the worst 10 had these outage hours:

5, 6, 6, 7, 8, 9, 12, 15, 40, 72

> [!question] Fill the missing steps
>
> - **Step 1 (done):** The level is 4 hours, and the period is one year.
> - **Step 2:** $p =$ ____ and $T =$ ____
> - **Step 3:** Chance of exceeding 4 hours at least once in 25 years = ____
> - **Step 4:** Average outage beyond the threshold = ____
> - **Step 5:** Yearly chance of exceeding 24 hours = ____ ; over 25 years = ____
> - **Step 6:** Is it reassuring that the average in Step 4 is under 24 hours?

> [!check]- Answer & Why
>
> - **Step 2:** $p = 10/2000 = 0.5\%$, so $T = 1/0.005 = 200$ years.
> - **Step 3:** $1 - 0.995^{25} = 11.8\%$. The complement counts "at least once" without double counting.
> - **Step 4:** $180/10 = 18$ hours.
> - **Step 5:** Two values, 40 and 72, exceed 24. That gives $2/2000 = 0.1\%$ per year and $1 - 0.999^{25} = 2.5\%$ over the building's life.
> - **Step 6:** **No.** An average can sit below a danger line while some of the cases inside it cross that line. Report the chance of crossing the line as well as the tail average.

### Boundary Conditions & Failure Modes

#### The chance changes or the years are linked

If conditions shift so that $p$ rises from 1% to 2%, the 30-year chance rises from 26% to about 45%. If one bad period makes another more likely, the independence formula no longer applies. "100-year" is then a claim about a model, and the model may be out of date.

#### The tail rests on very few cases

Site B's $60M year is half of its tail total. Remove it and the average beyond the threshold drops from $12M to about $6.7M, while the 99th percentile stays at $2M.

Real records are often thinner still. A 30-year record has a 74% chance ($0.99^{30}$) of containing **no** 100-year event at all. With a fat tail, the running average may settle very slowly.

#### A bell shape is assumed

The shape decides how far past the threshold the tail reaches.

| Assumed shape | What lies beyond the 99th percentile |
| --- | --- |
| Bell-shaped | Measured in standard deviations above the mean: threshold about 2.33, tail average about 2.67 |
| Power law, doubling the size makes it 4 times rarer | Tail average is 2 times the threshold |
| Power law, doubling the size makes it only 2 times rarer | No stable average; the running average does not settle |

The power-law rows assume the doubling rule holds all the way out. A bell curve fitted to fat-tailed losses can badly understate the other 1%.

#### The stated confidence is wrong

A printed "99%" is a claim, not a measured hit rate. A model claiming a 1% yearly exceedance expects $20 \times 0.01 = 0.2$ exceedances in 20 years. Seeing 3 is a strong reason to doubt it. Seeing 0 is weak support, because many wrong models would also produce 0.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: a trading strategy  
> A manager writes: "We never lose more than $3M in a day. That is our 99th-percentile daily loss." In 1,000 simulated days, the worst 10 losses in millions were:
>
> 3.2, 3.5, 3.8, 4, 4.5, 5, 6, 8, 12, 30
>
> A one-day loss above $20M closes the fund. A year has 250 trading days; treat them as independent.
>
> Find the return period of a loss above $3M, the chance of at least one in a year, the average beyond the threshold, and the one-year chance of closure. Then correct the manager's sentence.

> [!check]- Answer & Why
>
> - **Return period:** $1/0.01 = 100$ trading **days**, not years.
> - **At least one in a year:** $1 - 0.99^{250} = 91.9\%$. You expect $250 \times 0.01 = 2.5$ such days.
> - **Average beyond $3M:** $80/10 =$ $8M.
> - **Closure:** only the $30M day exceeds $20M, so the daily chance is 0.1%. Over a year, $1 - 0.999^{250} = 22.1\%$.
> - **Corrected sentence:** "On about 1 day in 100 we expect to lose more than $3M, averaging $8M on those days, with roughly a 22% chance per year of a loss that closes the fund."
>
> The closure figure rests on **one** simulated day, so treat it as very rough. The warning is serious even though the precise number is not secure.

> [!question] Transfer: a county dam memo  
> "Each of our 40 dams has a 1-in-500-year chance of being overtopped. So the county should not expect any overtopping in the next 30 years."
>
> 1. Assuming the dams and years are independent, test the claim.
> 2. What changes if one large storm can hit many dams at once?
> 3. What tail information is missing?

> [!check]- Answer & Why
>
> 1. Each dam has $p = 0.002$. The chance that at least one of 40 is overtopped in a year is $1 - 0.998^{40} = 7.7\%$. Over 30 years it is $1 - 0.998^{1200} = 91\%$. The memo applied a single-dam figure to a county with 40 dams.
> 2. A shared storm is a common cause, so the 91% figure no longer holds. Years with any overtopping become less frequent than under independence, but several dams may fail together when one occurs. The expected number per year stays $40 \times 0.002 = 0.08$. The bunching matters if the county cannot cope with several at once.
> 3. The memo gives no losses. Ask how much damage an overtopping causes, how large the worst cases are when several dams are hit, and what level the county cannot recover from.

### Retention Anchors

| When you read | Do this |
| --- | --- |
| "1-in-$T$" | Name the period, set $p = 1/T$, then compute $1-(1-p)^n$ |
| "99% safe" | Ask: safe up to what level, per what period, and what happens in the other 1%? |
| A percentile loss | Ask for the average beyond it and the chance of crossing the ruin limit |
| A tail average | Ask how many cases it rests on and whether one dominates |
| Many sites, assets or days | Count all the exposures and ask what links them |

**Invariants:**

- A return period is an average spacing, never a schedule.
- A percentile loss is where the tail starts, not where it ends.
- A favorable expected value does not remove the risk of ruin along one path through time.

**Error traps:**

- "We just had one, so we are safe for a century."
- "99th percentile means worst case."
- "1-in-100 over 100 periods means certain." It is about 63% under independence.
- "The model says 99%, so it is right 99% of the time."

## Chapter 6 Synthesis: Fat Tails and Extreme Events

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    Q{"How do the causes combine?"}
    Q -->|"many, small, independent, added"| BELL["Bell shape in the middle<br/>Thin tails if the recipe holds"]
    Q -->|"shared cause"| CORR["Failures arrive together"]
    Q -->|"load shifts or results loop back"| CASC["Cascade or reinforcing feedback"]
    Q -->|"steps multiply"| MULT["A few enormous paths"]

    CORR -->|"can fatten"| FAT["Heavier tail than a bell predicts"]
    CASC -->|"can fatten"| FAT
    MULT -->|"can fatten"| FAT

    FAT --> DOM["Largest cases carry more of the total"]
    DOM --> SLOW["Running average settles slowly"]
    SLOW -->|"if the tail thins very slowly"| NONE["No finite mean to settle on"]

    BELL --> SIG["Sigma distance gives a probability<br/>only as good as the shape"]
    FAT --> SIG
    SIG --> READ["Read the summary:<br/>What lies beyond it?<br/>How many exposures, and what links them?<br/>Can you survive the path?"]
    SLOW --> READ
```

**The chapter in one line:** first ask how outcomes are produced, then decide how far to trust a spread, an average or a "1-in-T" claim.

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure mode |
| --- | --- | --- | --- |
| **Bell** vs **fat tail** | Many small independent effects add up | Very large cases stay much more likely than a bell allows | Judging the far tail from a good fit in the middle |
| **Standard deviation** vs **tail probability** | You are describing how spread out data are | You are asking how often a line is crossed (needs a shape) | Turning "6 sigma" into odds without checking the shape |
| **Slow** vs **failed convergence** | A finite mean exists but short records may miss it | There is no finite mean | Trusting a flat-looking running average |
| **Correlated failure** vs **cascade** | A shared dependency makes parts fail together | One failure *raises the chance* of the next | Adding a backup that shares the cause or takes on the load |
| **Average** vs **typical** | You want the mean across all outcomes | You want the middle outcome (the median) | Expecting the average under multiplicative growth |
| **Percentile loss** vs **tail average** | You want the point where the worst 1% (say) begins | You want the mean size of losses past that point | Calling the 99th percentile the worst case |
| **Return period** vs **schedule** | You are stating a long-run average spacing | You have a truly timed event, such as a planned shutdown | "It just happened, so we are safe" |

### Interleaved Practice Set

> [!question] Problem 1: Five warehouses  
> Each of 5 warehouses has a "1-in-50-year flood" level. You care about the next 10 years.  
> (a) If floods at the sites are independent, what is the chance that at least one site floods at least once?  
> (b) You learn all five sit on the same river. Take the extreme case where they always flood together. What happens to that chance, and to the chance of losing all five in one year?

> [!check]- Answer & Why  
> **(a)** Each year has $p = 1/50 = 0.02$. There are $5 \times 10 = 50$ site-years.
>
> $$
> 1 - 0.98^{50} \approx 64\%
> $$
>
> **(b)** With perfect linking there are only 10 separate chances, one per year:
>
> $$
> 1 - 0.98^{10} \approx 18\%
> $$
>
> The chance of losing **all five in a given year** jumps from $0.02^5$ (about 1 in 312 million) to $0.02$ (1 in 50).
>
> **Why:** linking does not change the long-run average number of site floods (1 per 10 years here). It bunches them. Trouble comes less often but much bigger.

> [!question] Problem 2: The six-sigma day  
> Using two calm years, an analyst estimates a daily standard deviation of 1%, with a mean near zero. A 6% loss would break the firm. She says, "That is 6 sigma, about 1 in a billion days under a bell."  
> In stormy periods the standard deviation is 2%. Under a bell, a one-sided 3-sigma event has a chance of about 0.00135 per day. What does this do to her claim over 250 stormy trading days? Assume days are independent.

> [!check]- Answer & Why  
> In a storm, the 6% line is only $6/2 = 3$ sigma away. The daily chance becomes about 1 in 740, more than a million times her figure.
>
> $$
> 1 - (1 - 0.00135)^{250} \approx 29\%
> $$
>
> **Why:** the spread was estimated from a record that was missing a branch. The 29% still assumes a bell within the storm, so the real tail could be heavier.
>
> Apply the three questions: how was the spread estimated, why this shape, and what branch is missing?

> [!question] Problem 3: Two claim books  
> In both books, 10% of claims exceed 1 million. Above that, each doubling in size is **4 times rarer** in Book A and **2 times rarer** in Book B.  
> (a) What share of claims in each book exceeds 8 million?  
> (b) In which book can you expect the running average to settle, if the rule holds without limit?

> [!check]- Answer & Why  
> **(a)** Going from 1 to 8 million is three doublings.
>
> - Book A: $10\% / 4^3 \approx 0.16\%$
> - Book B: $10\% / 2^3 = 1.25\%$
>
> **(b)** Only Book A.
>
> - In **B**, each new doubling band has half as many claims, each about twice as large. Every band adds about the same amount to the mean, so the total never stops growing. There is no finite mean.
> - In **A**, each band has a quarter as many claims at twice the size. Each band adds half as much as the one before, so the total levels off.
>
> **Boundary:** a real policy cap would give Book B a finite mean, but the average could still settle very slowly.

> [!question] Problem 4: The attractive bet  
> Each year your whole savings either rise 50% or fall 40%, with equal chance. A friend says, "The average is +5% a year, so most people will gain." Check this over two years, starting with 100.

> [!check]- Answer & Why
>
| Path | Ending value |
| --- | --- |
| Up, up | 225 |
| Up, down | 90 |
| Down, up | 90 |
| Down, down | 36 |
>
> The average is $441/4 = 110.25$, so the +5% per year is correct. But **3 of 4 paths lose money**, and the typical result is 90.
>
> **Why:** gains and losses multiply, and one large winning path lifts the average. A correct expected value does not tell you what one person on one path is likely to get.

### Novel Transfer Challenge

> [!question] The ticket sale  
> A ticketing site has 4 servers, each able to handle 100 requests per second. Load is shared equally among working servers. Typical load is 300. The vendor says:
>
> - "The 99th percentile load, measured by minute, is 340. Capacity is 400, so we are 99% safe."
> - "Each server has a 1% chance per day of failing. Two failing on the same day is 1 in 10,000."
>
> You also learn that users who time out automatically retry, and all four servers use one power unit.
>
> Find at least four weaknesses in the vendor's reassurance, then suggest fixes.

> [!check]- Answer & Why
>
> 1. **The percentile is where the tail starts.** 1% of minutes is about 14 minutes a day above 340. The claim says nothing about how high the load goes then, and ticket sales may produce sharp surges.
> 2. **Losing one server is already dangerous.** At a load of 340, three servers must each take about 113, above their limit of 100. Even the typical load of 300 puts them exactly at the limit.
> 3. **Cascade and feedback.** An overloaded server may fail and push its load to the other two. Timeouts then cause retries, which raise the load further. This loop is reinforcing.
> 4. **The "two failures" figure is wrong even with independence.** 1 in 10,000 is for one *named* pair. There are 6 possible pairs, so the chance that some two or more fail is about 6 in 10,000 per day. Over 5 years (1,825 days), that is about **66%**.
> 5. **Independence is doubtful.** One power unit can take down all four at once. Its failure rate is not given, and the server rates cannot tell you it.
>
> **Fixes:**
>
> - Add enough spare servers to carry surge load with at least one down.
> - Use separate power supplies.
> - Limit and delay retries.
> - Turn away or queue excess requests before servers overload (a dampening response).
> - Ask for the load beyond the 99th percentile, especially during major sales.
>
> **Synthesis:** total capacity (400) looked larger than the load (340), but safety depends on what happens *after* something breaks, and on what can break several things together.


# Formal Decision Rules

## Risk Attitude and Certainty Equivalents

## Risk Attitude and Certainty Equivalents

### Advance Organizer

You can already draw a decision tree, find each branch's **expected value** (EV: each result times its chance, added up) and pick the largest. This unit handles a problem that method leaves open: **two options can have the same EV while one of them could wipe you out.**

We need three earlier ideas first, because the new ones are built from them:

- **Rolling back the tree:** work from the leaves toward the root, replacing each chance node with one number and, at each decision node, keeping the best choice.
- **EV from repeated plays:** EV is the average per play that you approach over many independent plays of the same gamble.
- **Growth along one path:** when results multiply your money round after round, one player's typical growth per round comes from multiplying that player's factors together, not from averaging them.

All people, amounts and track records below are invented for practice.

### Entry Prediction

> [!question] Commit before reading on  
> You hold a ticket with a 50% chance of paying $100,000 and a 50% chance of paying nothing. You can play it once. Someone offers to buy it for cash.
>
> 1. What is the smallest amount you would accept? Write it down.
> 2. If your number is below $50,000, have you made a mistake?

> [!check]- Answer & Why
>
> 1. No single number is correct for everyone. The EV is $50,000, but your number also reflects what you have now and what a result of zero would mean for you.
> 2. Not necessarily. You get one branch, either $100,000 or nothing. You never receive "the $50,000 branch", because it does not exist.
>
> Keep your number. It has a name, introduced next.

### Intuition to Formalism

#### Concrete: finding Mara's switch point

Mara holds that ticket. We offer her larger and larger sure amounts and record what she picks.

| Sure cash offered | Mara picks |
| --- | --- |
| $10,000 | the ticket |
| $25,000 | the ticket |
| $35,000 | either one, she does not care which |
| $40,000 | the cash |

Her switch point is $35,000. That is her **certainty equivalent (CE)**: the sure amount you would swap a gamble for, such that you are equally content with either.

The ticket's EV is $50,000, so Mara will give up $15,000 of average value to remove the uncertainty. That gap is her **risk premium**:

$$
\text{risk premium} = \text{EV} - \text{CE} = 50{,}000 - 35{,}000 = 15{,}000
$$

#### Representational: the tree and the number line

Now someone offers Mara $40,000. Folding back by EV says keep the ticket (50,000 beats 40,000). Folding back with *her* CE says sell (40,000 beats 35,000).

```mermaid
flowchart LR
    D["Mara decides"] -->|"sell"| S["40,000 for certain"]
    D -->|"keep ticket"| C(("chance"))
    C -->|"0.5"| W["100,000"]
    C -->|"0.5"| L["0"]
    C -.->|"replace node by EV"| E["50,000"]
    C -.->|"replace node by Mara's CE"| M["35,000"]
```

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 180" width="100%" role="img">  
<title>Certainty equivalent and risk premium on a number line (svg_diagram)</title>  
<line x1="40" y1="90" x2="640" y2="90" stroke="currentColor" stroke-width="2" />  
<circle cx="40" cy="90" r="5" fill="currentColor" />  
<circle cx="640" cy="90" r="5" fill="currentColor" />  
<circle cx="250" cy="90" r="8" fill="`#d9822b`" />  
<line x1="340" y1="74" x2="340" y2="106" stroke="currentColor" stroke-width="3" />  
<path d="M250 66 L250 54 L340 54 L340 66" fill="none" stroke="`#d9822b`" stroke-width="2" />  
<text x="295" y="42" text-anchor="middle" font-size="14" fill="currentColor">risk premium 15,000</text>  
<text x="40" y="124" text-anchor="middle" font-size="14" fill="currentColor">worst 0</text>  
<text x="640" y="124" text-anchor="middle" font-size="14" fill="currentColor">best 100,000</text>  
<text x="250" y="124" text-anchor="middle" font-size="14" fill="currentColor">CE 35,000</text>  
<text x="360" y="124" text-anchor="middle" font-size="14" fill="currentColor">EV 50,000</text>  
<text x="190" y="160" text-anchor="middle" font-size="13" fill="currentColor">CE left of EV: averse</text>  
<text x="490" y="160" text-anchor="middle" font-size="13" fill="currentColor">CE right of EV: seeking</text>  
</svg>

*Number line (svg_diagram): the premium is the distance from the CE up to the EV.*

#### Abstract: the rule

Your **risk attitude** toward a gamble is read from the sign of the premium.

| Comparison | Premium | Attitude |
| --- | --- | --- |
| CE below EV | positive | **risk averse**: you pay, in average value, to avoid uncertainty |
| CE equal to EV | zero | **risk neutral**: EV is all you care about |
| CE above EV | negative | **risk seeking**: you pay to keep the uncertainty |

One limit always applies: the CE should lie between the worst and best results. Accepting a sure amount below the worst result would mean choosing a dominated option.

### First-Principles Mechanism & Misconceptions

#### Why the average can mislead one player

Ravi has $100,000. Each round, a fair coin multiplies whatever he has staked: heads turns each staked dollar into $1.50, tails into $0.60.

If he stakes everything:

- The average factor is $0.5 \times 1.5 + 0.5 \times 0.6 = 1.05$. The EV rises 5% per round.
- One player's typical factor is $\sqrt{1.5 \times 0.6} = \sqrt{0.90} \approx 0.949$. A typical path **shrinks** about 5% per round.

Both numbers are correct. They answer different questions: the first describes the average across many players, the second what tends to happen to one player over time. This gap is what **non-ergodic** means.

So if Ravi expects to keep playing with all he has, one defensible way to set his CE is **growth matching**: find the sure result that equals the gamble's typical per-round growth.

$$
\text{CE} = 100{,}000 \times \sqrt{1.5 \times 0.6} \approx 94{,}868
$$

The EV is $105,000, so the premium is about $10,132. The CE is *below the $100,000 he already has*, so he should decline, even though the bet's EV is positive.

Growth matching is one rule, not the only allowed one. Its argument applies directly when results compound over repeated rounds.

#### Worked example: the same coin, different stakes

Suppose Ravi stakes only $10,000 and keeps $90,000 aside.

1. **Find both endings**, because the rule works on total wealth. Heads: $90{,}000 + 15{,}000 = 105{,}000$. Tails: $90{,}000 + 6{,}000 = 96{,}000$.
2. **Find the EV:** $0.5 \times 105{,}000 + 0.5 \times 96{,}000 = 100{,}500$.
3. **Find the CE by growth matching:** $\sqrt{105{,}000 \times 96{,}000} \approx 100{,}399$.
4. **Find the premium:** $100{,}500 - 100{,}399 = 101$.
5. **Decide:** the CE beats the $100,000 he holds, so take the bet.

The same steps for other stakes give:

| Stake | EV of wealth | CE | Premium | Take it? |
| --- | --- | --- | --- | --- |
| 10% | 100,500 | 100,399 | 101 | yes |
| 25% | 101,250 | 100,623 | 627 | yes, highest CE here |
| 50% | 102,500 | 100,000 | 2,500 | no gain over not betting |
| 100% | 105,000 | 94,868 | 10,132 | no |

EV keeps rising with the stake. The CE rises, peaks at the growth-optimal (Kelly) fraction of 25%, then falls. **The odds never changed, only the size.**

> [!question] Faded example: you finish it  
> Lina has $200,000. A fair coin turns each staked dollar into $1.40 or $0.70. She stakes everything and expects to keep playing. The EV after one round is $210,000.  
> Find her growth-matched CE and risk premium, and decide. Then say what you would change to make a bet on this coin acceptable.

> [!check]- Answer & Why  
> CE $= 200{,}000 \times \sqrt{1.4 \times 0.7} \approx 197{,}990$. Premium $\approx 12{,}010$. Decline, because the CE is below the $200,000 she already has.
>
> Change the **stake**. At 10% ($20,000), the endings are $208,000 or $194,000, the CE is about $200,878, and the premium is about $122. Now she gains by betting. Shrinking the stake limits how much a loss cuts the base that later rounds multiply.

#### Misconception 1: "Refusing a positive-EV bet is always irrational"

> [!question] Predict  
> Ravi stakes everything for 10 rounds. Starting at $100,000, what are (a) the average wealth across all players and (b) the wealth of a player with 5 heads and 5 tails?

> [!check]- Answer & Why  
> (a) $100{,}000 \times 1.05^{10} \approx 162{,}889$.  
> (b) $100{,}000 \times 1.5^{5} \times 0.6^{5} = 100{,}000 \times 0.9^{5} = 59{,}049$. The order of wins and losses does not matter.

**Refute.** The average player gains about 63% while the median player loses about 41%. Of the 1,024 equally likely heads-tails sequences, 638 end below the starting amount. The high average comes from a minority of very lucky paths.

**Repair.** Accepting less than EV, or refusing a positive-EV bet, can be sound when:

- the stake is large compared with what you have,
- results compound and you must continue from wherever you land, or
- a loss can end the game, an **absorbing state** you cannot leave.

The reverse error also costs money. For small, independent bets that you can afford to repeat many times, the total tends to stay close to EV relative to the money you have. Demanding a large premium on each one gives up value for little protection.

**The ruin case.** A bet doubles everything with chance 0.9 and takes everything with chance 0.1. Its average factor is 1.8 per round. Over 10 rounds the average wealth multiplies about 357 times, yet the chance of still having anything is $0.9^{10} \approx 35\%$. Growth matching gives a CE of **zero**, because one zero in a chain of multiplications makes the whole product zero. This rule is deliberately strict about staking everything where total loss is possible.

#### Misconception 2: "If I feel 90% sure, the EV uses 90%"

A CE reflects your attitude. An EV depends on the chances you put in. If the chances are wrong, you can mistake optimism for boldness.

> [!question] Calibration exercise  
> Dev says he is 90% sure a deal pays $100,000. Otherwise it loses $50,000. A partner offers $60,000 for certain to take over the deal. In Dev's past calls marked "90% sure", 14 of 20 came true.  
> Compute the EV with 90% and with his hit rate. What changes?

> [!check]- Answer & Why  
> Stated: $0.9 \times 100{,}000 - 0.1 \times 50{,}000 = 85{,}000$.  
> Hit rate is $14/20 = 70\%$: $0.7 \times 100{,}000 - 0.3 \times 50{,}000 = 55{,}000$.
>
> At 90%, taking $60,000 looks like paying a $25,000 premium. At 70%, the sure offer is **above** EV, so even a risk-neutral person should take it.
>
> Confidence is a report of belief. Accuracy is measured from resolved outcomes. Twenty calls is a small sample, so treat 70% as a rough figure, not an exact one.

#### Misconception 3: "A bell curve will do for extreme losses"

> [!question] Predict  
> A flat cover costs $700 and pays $800,000 if a warehouse loss exceeds $800,000. A bell-shaped model puts that chance at 1 in 100 million. A fat-tailed model says the chance of exceeding $100,000 is 2.7%, and each doubling of the size divides the chance by 3.  
> What is the cover's EV payout under each model?

> [!check]- Answer & Why  
> Bell model: $800{,}000 \times 0.00000001 = 0.008$, under one cent.  
> Fat tail: the chances run 2.7%, 0.9%, 0.3%, 0.1% at 100, 200, 400 and 800 thousand. The EV payout is $800{,}000 \times 0.001 = 800$.
>
> Under the bell model, paying $700 looks like extreme risk aversion. Under the fat tail, the price is below EV, so even a risk-neutral buyer gains. The data and reasons for choosing a model matter before anyone's attitude does.

### Contrasting Cases

| Case | Gamble | EV | CE | Premium | Attitude |
| --- | --- | --- | --- | --- | --- |
| Shop owner facing a loss | 1% lose $200,000, else nothing | −2,000 | −3,000 | +1,000 | averse |
| Firm with 1,000 small independent bets, judging each | 50% win $100, else nothing | 50 | 50 | 0 | neutral |
| Raffle holder | 1 in 1,000 to win $4,000 | 4 | 6 | −2 | seeking |

The shop owner's CE of −3,000 means paying up to $3,000 to hand the risk away: $2,000 of expected loss plus a $1,000 premium. Keep the minus signs: $-2{,}000 - (-3{,}000) = 1{,}000$.

**Non-example.** A gamble's EV is $55,000 and you take a sure $60,000 instead. This does **not** show risk aversion, because the sure option is better even on EV. To reveal aversion, someone must accept a sure amount *below* EV.

**Boundary.** A CE belongs to a person in a situation. It can change with your wealth and with what else you hold. For that reason, do not assume the CEs of separate gambles simply add up.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, define CE and risk premium. Then explain why a sound decision maker might accept a CE below EV.

> [!check]- Answer & Why  
> CE is the sure amount you value equally with the gamble. Risk premium is EV minus CE. EV averages over all branches or many plays, but one player lives one path. With large, compounding stakes, losses shrink the base for later gains, and ruin stops play altogether. Giving up some average value can protect the path you are actually on.

> [!question] 2. Discrimination  
> A gamble pays $1,000 or nothing on a fair coin. Classify each person, if you can.  
> (a) Ana is indifferent between it and $420.  
> (b) Ben takes a sure $550 over it.  
> (c) Cy refuses to sell it for $520.

> [!check]- Answer & Why  
> The EV is $500.  
> (a) Risk averse: CE $420, premium $80.  
> (b) Cannot tell. His CE is at most $550, which could be below, equal to or above $500.  
> (c) Risk seeking: his CE is at least $520, which is above EV.

> [!question] 3. Novel transfer: the strategy memo  
> A memo says: "Our expansion succeeds with 80% confidence. EV is far above our safe contract, so refusing would be irrational." The firm has $1,000,000. The expansion ends at $1,600,000 or $100,000. The safe contract ends at $1,100,000 for certain. Of the author's past "80%" forecasts, 18 of 30 came true. The firm makes bets of this size repeatedly. Evaluate the memo.

> [!check]- Answer & Why  
> **At the stated 80%:** EV is $1,300,000. For growth matching, take 4 successes and 1 failure in 5 rounds: $(1.6^{4} \times 0.1)^{1/5} \approx 0.919$, so CE is about $919,000. That is below the safe $1,100,000, and even below today's cash.
>
> **At the 60% hit rate:** EV is $1,000,000, below the safe contract. A risk-neutral firm would refuse too.
>
> **Verdict:** "refusing is irrational" does not follow. The memo treats an average as the firm's likely path and treats confidence as accuracy. The 30-call record is limited, but the growth argument favors refusal even at 80%.

> [!question] 4. Spiral link  
> Option A is one ticket: 50% for $100,000. Option B is 1,000 independent tickets, each 50\% for $100. Both have EV $50,000. For which would you expect a risk-averse person's premium to be smaller, and why? What could undo your answer?

> [!check]- Answer & Why  
> Option B. The repeated plays happen together, so the total clusters near EV. Its standard deviation is about $1,581, against $50,000 for Option A. With much less spread, there is less uncertainty to pay to remove.
>
> A **common cause** could undo this. If one event decides all 1,000 tickets, they are no longer independent, and B behaves like A.

If question 1 or 3 was hard, redo the stake table: compute each CE yourself and explain why it rises and then falls. The next unit builds on that explanation.

### Retention Anchors

**Primitives**

- **Certainty equivalent:** the sure amount you would swap the gamble for.
- **Risk premium:** EV − CE.
- **Risk attitude:** positive premium is averse, zero is neutral, negative is seeking.
- **Growth matching:** one way to set a CE when results compound.

**Causal edges**

- Larger stake → deeper damage from a loss → larger premium under growth matching.
- Possible total loss on an all-in stake → growth-matched CE of zero.
- Many small independent bets → less relative spread → less reason for a large premium.
- Wrong chances → wrong EV → wrong reading of risk attitude.

**Refuted**

- "Refusing positive EV is always irrational." Size, repetition and ruin matter.
- "The average outcome is my outcome." Not in a non-ergodic bet.
- "My confidence is the probability." Compare it with your hit rate.
- "A bell curve covers the extremes." Fat tails can make it badly wrong.

## Utility and Expected Utility

## Utility and Expected Utility

### Advance Organizer

**Where you are:** Chapter 7, Formal Decision Rules. You can already ask what sure amount a gamble is worth to you. This unit shows one way to calculate that and to rank several gambles consistently.

**What you bring:**

- **Certainty equivalent:** the sure amount you would accept as equal to a gamble. The **risk premium** is the expected value minus that amount.
- **Multipliers and roots:** repeated gains and losses multiply, so for a 50/50 bet the typical per-round growth factor is $\sqrt{\text{win factor} \times \text{loss factor}}$.
- **How much to stake:** the growth-optimal (Kelly) fraction gives the fastest long-run growth, and betting far above it can shrink your wealth.

**The problem solved:** expected value treats every dollar as equally important. A person who could lose their rent money usually does not.

> [!question] Entry Prediction  
> Ana has 10,000 dollars in total. She picks one option. Each coin is fair.
>
> - **Keep:** end with 10,000 for sure.
> - **Steady venture:** end with 16,900 or 8,100.
> - **Bold venture:** end with 22,500 or 3,600.
>
> Suppose Ana gives each final amount a score equal to its square root, then picks the highest average score. What order will she put the options in? Will it match the order by average money?

> [!check]- Answer & Why  
> By average score the order is **Steady, Bold, Keep**. By average money it is **Bold, Steady, Keep**.
>
> Bold has the biggest money average. Its extra upside adds fewer score points than its deeper downside takes away.

### Concrete-to-Abstract Model

#### Step 1: The same money can matter differently

Score wealth by its square root and add 10,000 dollars at three starting points.

| Wealth before | Wealth after | Score before | Score after | Points gained |
| --- | --- | --- | --- | --- |
| 0 | 10,000 | 0 | 100 | 100 |
| 10,000 | 20,000 | 100 | 141 | 41 |
| 90,000 | 100,000 | 300 | 316 | 16 |

The money added is identical, but the points added keep falling. This is the **diminishing value of money**: an extra dollar adds less when you already have more.

#### Step 2: Name the score and average it

The **utility of an outcome** is a number saying how much that outcome is worth to a particular decision maker. Here Ana's utility is $U(x) = \sqrt{x}$, where $x$ is her **final total wealth**.

**Expected utility** is the average of the utilities, weighted by their probabilities. You score each leaf of the tree first, then fold back.

```mermaid
flowchart LR
  D["Ana chooses<br/>(has 10,000)"] -->|Keep| K["10,000<br/>utility 100"]
  D -->|Steady| S(("fair coin"))
  D -->|Bold| B(("fair coin"))
  S -->|"win 0.5"| S1["16,900<br/>utility 130"]
  S -->|"lose 0.5"| S2["8,100<br/>utility 90"]
  B -->|"win 0.5"| B1["22,500<br/>utility 150"]
  B -->|"lose 0.5"| B2["3,600<br/>utility 60"]
```

#### Step 3: See why the bend matters

The picture below shows the Bold venture. The blue curve is the utility of sure amounts. The orange straight line shows the averages you get by mixing the losing and winning outcomes.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 360" role="img" aria-label="Square-root utility curve for the Bold venture. Expected utility 105 sits below the curve. The certainty equivalent 11,025 is left of the expected value 13,050." style="max-width:100%;height:auto;font-family:sans-serif;font-size:12px">  
<title>Utility curve and the Bold venture (svg_diagram)</title>  
<text x="340" y="18" text-anchor="middle" fill="currentColor" font-size="13">Bold venture on a square-root curve (svg_diagram)</text>  
<path d="M70 30 V310 H620" fill="none" stroke="currentColor" stroke-width="1.5" />  
<polyline points="70,310 72.2,292.5 78.6,275 104.6,240 147.8,205 208.2,170 286,135 381,100 493.4,65 556,47.5 610,33.3" fill="none" stroke="`#3b82f6`" stroke-width="2.5" />  
<line x1="147.8" y1="205" x2="556" y2="47.5" stroke="`#d97706`" stroke-width="2" />  
<line x1="351.9" y1="126.25" x2="351.9" y2="310" stroke="currentColor" stroke-dasharray="4 4" opacity="0.6" />  
<line x1="308.1" y1="126.25" x2="308.1" y2="310" stroke="currentColor" stroke-dasharray="4 4" opacity="0.6" />  
<line x1="308.1" y1="126.25" x2="351.9" y2="126.25" stroke="`#dc2626`" stroke-width="3" />  
<circle cx="147.8" cy="205" r="4" fill="`#d97706`" />  
<circle cx="556" cy="47.5" r="4" fill="`#d97706`" />  
<circle cx="351.9" cy="126.25" r="5" fill="`#d97706`" />  
<circle cx="308.1" cy="126.25" r="5" fill="`#3b82f6`" />  
<text x="158" y="218" fill="currentColor">lose: 3,600 scores 60</text>  
<text x="550" y="38" text-anchor="end" fill="currentColor">win: 22,500 scores 150</text>  
<text x="362" y="142" fill="currentColor">expected utility 105</text>  
<text x="362" y="200" fill="currentColor">red gap: risk premium 2,025</text>  
<text x="90" y="80" fill="`#3b82f6`">blue: utility of sure amounts</text>  
<text x="90" y="98" fill="`#d97706`">orange: mixes of lose and win</text>  
<text x="304" y="326" text-anchor="end" fill="currentColor">CE 11,025</text>  
<text x="356" y="326" fill="currentColor">EV 13,050</text>  
<text x="70" y="326" text-anchor="middle" fill="currentColor">0</text>  
<text x="502" y="326" text-anchor="middle" fill="currentColor">20,000</text>  
<text x="62" y="226" text-anchor="end" fill="currentColor">50</text>  
<text x="62" y="139" text-anchor="end" fill="currentColor">100</text>  
<text x="62" y="51" text-anchor="end" fill="currentColor">150</text>  
<text x="345" y="348" text-anchor="middle" fill="currentColor">final wealth (dollars)</text>  
<text x="22" y="170" text-anchor="middle" transform="rotate(-90 22 170)" fill="currentColor">utility</text>  
</svg>

The curve bends over, so the straight line runs **below** it. The gamble's average score (105) is therefore less than the score of its average money ($\sqrt{13{,}050} \approx 114$). This bend produces risk aversion.

#### Step 4: The rule that stays the same

For any choice with outcomes $x_1, x_2, \dots$ and probabilities $p_1, p_2, \dots$:

$$
\text{Expected utility} = p_1 \times U(x_1) + p_2 \times U(x_2) + \dots
$$

Choose the option with the highest result. To translate a result back into money, find the sure amount with that same utility. That is the certainty equivalent. For a square-root score, you square the expected utility.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: one tree, three rankings

**1. Write final wealth at each leaf.** Why: utility here describes where Ana ends up, not the gain or loss alone.

**2. Score every leaf, then average.** Why: scoring after averaging would erase the effect of the bend.

- Keep: $\sqrt{10{,}000} = 100$
- Steady: $0.5 \times 130 + 0.5 \times 90 = 110$
- Bold: $0.5 \times 150 + 0.5 \times 60 = 105$

**3. Convert back to money.** Why: "110 points" is hard to interpret. Squaring gives certainty equivalents of 10,000, 12,100 and 11,025.

**4. Find the expected values.** Why: this shows what the money average alone would recommend.

- Keep: 10,000
- Steady: $0.5 \times 16{,}900 + 0.5 \times 8{,}100 = 12{,}500$
- Bold: $0.5 \times 22{,}500 + 0.5 \times 3{,}600 = 13{,}050$

**5. Find the growth factors.** Why: this asks what happens to one person who repeats the same proportional gamble, rolling all wealth forward each time.

- Keep: 1.00
- Steady: $\sqrt{1.69 \times 0.81} = 1.17$
- Bold: $\sqrt{2.25 \times 0.36} = 0.90$

| Ranking rule | First | Second | Third |
| --- | --- | --- | --- |
| Expected value | Bold | Steady | Keep |
| Expected utility (square root) | Steady | Bold | Keep |
| Growth factor | Steady | Keep | Bold |

Square-root utility puts Bold above Keep. Yet repeating Bold shrinks the typical path by 10% per round. **Expected utility is still an average across possible worlds. It does not by itself protect one path through time.**

After 10 rounds of Bold, the mean wealth is about 143,000 dollars, while the median is only about 3,500.

#### Revisit: how much to stake

A fair coin pays 2 dollars of profit per dollar staked on a win, and loses the stake otherwise. You stake a fraction of your wealth. Utility is the square root of the final wealth multiple.

| Fraction staked | Expected wealth multiple | Expected utility | Growth factor |
| --- | --- | --- | --- |
| 0 | 1.000 | 1.000 | 1.000 |
| 0.25 | 1.125 | 1.045 | **1.061** |
| 0.50 | 1.250 | **1.061** | 1.000 |
| 0.75 | 1.375 | 1.041 | 0.791 |
| 1.00 | **1.500** | 0.866 | 0.000 |

Read down each column separately. Expected value picks all-in. Square-root utility picks one half. Growth picks one quarter, the Kelly fraction. Here the square-root chooser stakes twice Kelly and gets no long-run growth.

#### Misconception repair: "Utility is just money under another name"

This is false, and three tests show it.

1. **Proportion:** doubling Ana's money from 10,000 to 20,000 raises utility only from 100 to about 141.
2. **Order of steps:** the utility of Bold's average money is about 114, but Bold's average utility is 105.
3. **Units:** utility points are not dollars. Multiplying every score by 10, or adding 50 to every score, leaves the ranking unchanged. Squaring the scores changes their shape, turning them back into money and restoring the expected-value ranking.

#### Where a stated utility table comes from

A utility curve need not be a square root. A decision maker can state one. Set the worst outcome to 0 and the best to 100. Then ask which chance of the best (otherwise the worst) feels equal to a sure middle amount.

A bakery owner says a sure 50 thousand dollars equals a 70% chance of 200 thousand, otherwise nothing. So her utility for 50 thousand is 70. Repeating this question gives her table:

| Final wealth (thousands of dollars) | 0 | 20 | 40 | 50 | 100 | 200 |
| --- | --- | --- | --- | --- | --- | --- |
| Utility | 0 | 40 | 62 | 70 | 90 | 100 |

> [!question] Faded Step: the bakery  
> She has 50 thousand and three options.
>
| Option | Final wealth | Expected value | Expected utility | Growth factor |
| --- | --- | --- | --- | --- |
| Stay | 50 for sure | 50 | 70 | 1.00 |
| Refit | 100 or 40, each 0.5 | 70 | 76 | 1.26 |
| Expand | 200 with 0.8, or 0 with 0.2 | ? | ? | ? |
>
> Fill in Expand. Give all three rankings and explain any disagreement.

> [!check]- Answer & Why
>
> - Expected value: $0.8 \times 200 + 0.2 \times 0 = 160$
> - Expected utility: $0.8 \times 100 + 0.2 \times 0 = 80$
> - Growth factor: **0**, because repeating it keeps exposing all her wealth to a zero multiplier.
>
> Expected value and expected utility both rank **Expand > Refit > Stay**. Growth ranks **Refit > Stay > Expand**.
>
> **Why:** the table gives losing everything a finite score of 0, so an 80% chance of 100 points can outweigh it. But zero wealth is an absorbing state: she cannot bet her way back. If she repeated Expand 10 times, her survival probability would be $0.8^{10} \approx 11\%$.
>
> Diminishing value of money therefore does **not** guarantee that ruin is rejected.

> [!question] Calibration Check: is 0.8 earned?  
> The owner is "80% sure" Expand will succeed. In a record of 20 similar forecasts she made with 80% confidence, 13 came true. Use 13 out of 20 as a test value. What happens to the expected-utility ranking?

> [!check]- Answer & Why  
> The hit rate is $13/20 = 0.65$, so Expand's expected utility is $0.65 \times 100 = 65$. The ranking becomes **Refit (76) > Stay (70) > Expand (65)**.
>
> **Why:** confidence is not accuracy. Expected utility uses whatever probability you give it and cannot detect a calibration gap. Twenty forecasts is a small sample, so 0.65 is a rough test value rather than a settled probability. It is enough to show that the ranking depends heavily on the 0.8.

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> Bold has a higher expected value than Steady but a lower expected utility. Explain why by comparing their winning branches and their losing branches.

> [!check]- Answer & Why
>
> - **Winning branch:** Bold ends 5,600 dollars higher than Steady, which adds 20 points (150 instead of 130).
> - **Losing branch:** Bold ends 4,500 dollars lower, which costs 30 points (60 instead of 90).
>
> With equal probabilities, Bold gains more money than it gives up but loses more utility than it gains. The cause is the diminishing value of money: dollars lost lower down the curve carry more points than dollars added higher up.

> [!question] Transfer: a policy memo  
> A health office must keep clinics open through one storm season. Its stated utility table is:
>
| Clinics open | 0 | 6 | 8 | 10 |
| --- | --- | --- | --- | --- |
| Utility | 0 | 70 | 90 | 100 |
>
> Plan A keeps 8 open for sure. Plan B keeps 10 open with probability 0.55 and 6 open with probability 0.45.
>
> The memo says: "Choose B. It averages more clinics, and utility is only the clinic count renamed." Evaluate this. Can you also rank the plans by growth rate?

> [!check]- Answer & Why  
> **Expected clinics:** A gives 8. B gives $0.55 \times 10 + 0.45 \times 6 = 8.2$. B ranks first.
>
> **Expected utility:** A gives 90. B gives $0.55 \times 100 + 0.45 \times 70 = 86.5$. A ranks first.
>
> The memo's claim is wrong. Under this table, going from 8 clinics down to 6 costs 20 points, while going from 8 up to 10 adds only 10. Utility records that difference, and a clinic count does not. B's certainty equivalent lies between 6 and 8 clinics.
>
> **Growth rate:** nothing here supports that ranking. The memo describes one season, not a quantity that is multiplied forward round after round. To use growth, you would need to know how one season's result compounds into the next.
>
> The verdict for A rests on the stated table and probabilities, so both deserve checking.

### Retention Anchors

**Core primitives**

- **Utility of an outcome:** what that outcome is worth to a particular decision maker, on a score scale.
- **Expected utility:** score each outcome, weight by probability, then add.
- **Diminishing value of money:** equal extra amounts add less utility as wealth rises.

**Causal edges**

- Diminishing value → losses weigh more than equal-sized gains → certainty equivalent below expected value.
- A different utility table → possibly a different ranking from the same money and probabilities.
- Score before averaging. Averaging money first removes the effect you are trying to measure.

**Three questions, three rankings**

| Rule | Question it answers |
| --- | --- |
| Expected value | Which has the highest average amount? |
| Expected utility | Which has the highest average worth to this decision maker? |
| Growth factor | Which grows one repeatedly exposed path fastest? |

**Boundary conditions**

- A high expected utility can still include ruin. Check zero branches and repeated exposure separately.
- Growth ranking applies when results compound.
- A utility table belongs to the person or organization that stated it.
- The calculation inherits your errors. A confident probability can be poorly calibrated, and assuming a bell-shaped pattern can understate extreme outcomes when the tail is fat.

## What Is Information Worth?

## What Is Information Worth?

### Advance Organizer

**Goal.** Work out the most you should pay for a study or test before you make a choice.

**Use this when** someone proposes to research, test, inspect, forecast or hire an expert before deciding.

**You need two earlier tools:**

- **Rolling back a tree:** work from the leaves toward the start. At a chance node, take the probability-weighted average. At a decision node, keep the best choice.
- **Bayes' rule:** after a result comes in, the updated chance of a state is the share of all cases with that result that are truly in that state.

**The running case** (money in thousands of dollars). A company can **launch** a product or **hold**.

- Launching has a 0.40 chance of success, with a net payoff of +500.
- It has a 0.60 chance of failure, with a net payoff of −200.
- Holding pays 0.

The expected value (EV) of launching is $0.40(500) + 0.60(-200) = 80$. Since 80 beats 0, the company would launch today.

> [!question] Entry Prediction  
> A customer survey costs $10k. In past records it came back "keen" for 60% of products that later succeeded, and for only 45% of those that failed. So it does tell you something.
>
> Is it worth more than $10k, less than $10k but above zero, or nothing? Commit to an answer and a reason.

> [!check]- Answer & Why  
> **It is worth nothing here.** Picture 100 such products.
>
| Truth | "Keen" | "Not keen" | Total |
| --- | --- | --- | --- |
| Succeeds | 24 | 16 | 40 |
| Fails | 27 | 33 | 60 |
| Total | 51 | 49 | 100 |
>
> After "keen", the chance of success is $24/51 \approx 0.47$. After "not keen", it is $16/49 \approx 0.33$.
>
> Launching pays when $500p - 200(1-p) > 0$, so when $p > 2/7 \approx 0.29$. Both updated chances are above that, so you launch either way. Your expected value stays at 80, and paying the fee lowers it to 70.
>
> The tempting reasoning is "it changes my beliefs, so it has value." A change in belief earns money only if it changes what you **do**.

### Conceptual Why + Worked Example

#### Why comparing two trees works

A study changes the **order of events**.

- **Without it:** you choose first, then learn what happens.
- **With it:** you see a result first, then choose.

So build both trees and roll both back. The difference between them is what seeing the result adds.

$$
\text{value of information} = \text{EV when you choose after the result} - \text{EV when you choose now}
$$

Three terms name the pieces:

- **Value of perfect information:** this difference when the result reveals the truth with no errors.
- **Value of imperfect information:** this difference when the result can be wrong.
- **Decision relevance:** information is decision-relevant if at least one of its possible results would change your choice.

#### Step 1: Find the value of choosing now

This is the launch tree above: **80**.

*Why:* this is what you get for free. A study earns credit only for what it adds beyond this.

#### Step 2: Find the ceiling with a perfect test

Imagine a test that is never wrong. It says "success" 40% of the time, and you launch for +500. It says "failure" 60% of the time, and you hold for 0.

$$
0.40(500) + 0.60(0) = 200
$$

$$
\text{value of perfect information} = 200 - 80 = 120
$$

*Why:* no real study of the same question, with the same timing and payoffs, can beat knowing the answer. If a study costs more than 120, you can reject it without further work.

#### Step 3: Update the chances for each result

Now take a real market study. Its track record shows:

- Detection rate: it says "positive" for 0.80 of products that succeed.
- False-alarm rate: it says "positive" for 0.30 of products that fail.

| Truth (per 100) | Positive | Negative | Total |
| --- | --- | --- | --- |
| Succeeds | 32 | 8 | 40 |
| Fails | 18 | 42 | 60 |
| Total | 50 | 50 | 100 |

The chance of success is $32/50 = 0.64$ after a positive and $8/50 = 0.16$ after a negative.

*Why:* at the moment of choosing, you know the result but not the truth. You need the chance of success **given what you saw**. As you found when asking how many alarms are real, a "positive" can be false: here 18 of 50 are.

*Check:* $0.50(0.64) + 0.50(0.16) = 0.40$. The updated chances, weighted by how often each result appears, must average back to the prior (your starting chance).

#### Step 4: Choose again after each result

- **Positive:** launch is $0.64(500) + 0.36(-200) = 248$. This beats 0, so **launch**.
- **Negative:** launch is $0.16(500) + 0.84(-200) = -88$. This loses to 0, so **hold**.

*Why:* each result puts you at a different decision node, and each node gets its own best choice.

#### Step 5: Average over the results and subtract

$$
0.50(248) + 0.50(0) = 124
$$

$$
\text{value of this study} = 124 - 80 = 44
$$

*Why:* you do not yet know which result you will get, so you weight each by its chance. Pay **at most $44k**. A $30k fee is worth paying (net 94, against 80). A $60k fee is not (net 64).

```mermaid
flowchart LR
    subgraph NOW["Without the study: worth 80"]
        D0["Choose now"] -->|launch| C0(("EV 80"))
        D0 -->|hold| H0(["0"])
        C0 -->|success 0.40| W0(["+500"])
        C0 -->|failure 0.60| F0(["-200"])
    end
    subgraph STUDY["With the study: worth 124"]
        C1(("Result<br/>EV 124")) -->|positive 0.50| D1["Choose: launch"]
        C1 -->|negative 0.50| D2["Choose: hold"]
        D1 -->|launch| C2(("EV 248"))
        D1 -->|hold| H1(["0"])
        C2 -->|success 0.64| W1(["+500"])
        C2 -->|failure 0.36| F1(["-200"])
        D2 -->|launch| C3(("EV -88"))
        D2 -->|hold| H2(["0"])
        C3 -->|success 0.16| W2(["+500"])
        C3 -->|failure 0.84| F2(["-200"])
    end
```

*Rectangles are decisions, circles are chance events, and rounded ends are payoffs.*

#### Where the value comes from

A positive result leaves you doing what you would have done anyway. All the value comes from the negative branch, where you switch from launch to hold and avoid an expected loss of 88:

$$
0.50 \times 88 = 44
$$

This connects to **flip points**, the value of a number at which your choice changes. Here the flip point is a success chance of 0.29. A study has value when some result can carry you across it.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 205" role="img" style="max-width:100%;height:auto">  
<title>Market study results straddle the flip point; weak survey results do not (svg_diagram)</title>  
<line x1="202.9" y1="28" x2="202.9" y2="175" stroke="currentColor" stroke-width="2" stroke-dasharray="6 4" />  
<text x="202.9" y="18" text-anchor="middle" font-size="13" fill="currentColor">flip point 0.29</text>  
<text x="130" y="40" text-anchor="middle" font-size="13" fill="currentColor">← hold</text>  
<text x="290" y="40" text-anchor="middle" font-size="13" fill="currentColor">launch →</text>  
<text x="60" y="66" font-size="13" font-weight="bold" fill="currentColor">Market study</text>  
<line x1="60" y1="80" x2="560" y2="80" stroke="currentColor" />  
<circle cx="140" cy="80" r="6" fill="currentColor" />  
<circle cx="260" cy="80" r="6" fill="none" stroke="currentColor" stroke-width="2" />  
<circle cx="380" cy="80" r="6" fill="currentColor" />  
<text x="140" y="101" text-anchor="middle" font-size="12" fill="currentColor">negative 0.16</text>  
<text x="260" y="101" text-anchor="middle" font-size="12" fill="currentColor">prior 0.40</text>  
<text x="380" y="101" text-anchor="middle" font-size="12" fill="currentColor">positive 0.64</text>  
<text x="60" y="131" font-size="13" font-weight="bold" fill="currentColor">Weak survey</text>  
<line x1="60" y1="145" x2="560" y2="145" stroke="currentColor" />  
<circle cx="223" cy="145" r="6" fill="currentColor" />  
<circle cx="260" cy="145" r="6" fill="none" stroke="currentColor" stroke-width="2" />  
<circle cx="295" cy="145" r="6" fill="currentColor" />  
<text x="210" y="166" font-size="12" fill="currentColor">not keen 0.33</text>  
<text x="300" y="132" text-anchor="middle" font-size="12" fill="currentColor">keen 0.47</text>  
<text x="60" y="195" text-anchor="middle" font-size="12" fill="currentColor">0</text>  
<text x="560" y="195" text-anchor="middle" font-size="12" fill="currentColor">1</text>  
<text x="310" y="195" text-anchor="middle" font-size="12" fill="currentColor">chance of success</text>  
</svg>

*Filled dots are updated chances; hollow dots are the prior. Only the market study reaches the other side of the line.*

### Faded Example

An organiser can rent a tent for $2,000, which fully protects an outdoor event. Without it, rain causes a $10,000 loss. The chance of rain is 0.30. A forecast says "rain" on 0.90 of rainy days and on 0.20 of dry days.

**Step 1 (done).** Choosing now: renting gives −2,000. Skipping the tent gives $0.30(-10{,}000) = -3{,}000$. Rent: **−2,000**.

**Step 2 (done).** With a perfect forecast you rent only when rain is coming: $0.30(-2{,}000) + 0.70(0) = -600$. The ceiling is $-600 - (-2{,}000) = 1{,}400$.

> [!question] Your Turn: Steps 3 to 5  
> 3. Per 100 days, how often does the forecast say "rain" and "dry"? What is the chance of rain after each?  
> 4. What do you do after each result?  
> 5. What is the most you should pay for the forecast?

> [!check]- Answer & Why  
> **Step 3.** Of 30 rainy days, 27 are forecast "rain" and 3 "dry". Of 70 dry days, 14 are forecast "rain" and 56 "dry".  
> So "rain" appears 41 times, with a rain chance of $27/41 \approx 0.66$. "Dry" appears 59 times, with a rain chance of $3/59 \approx 0.05$.
>
> **Step 4.** The flip point is where $10{,}000p = 2{,}000$, so $p = 0.20$.  
> After "rain", rent (−2,000). After "dry", skip the tent: $(3/59)(-10{,}000) \approx -508$.
>
> **Step 5.** $0.41(-2{,}000) + 0.59(-508) \approx -1{,}120$. The value is $-1{,}120 - (-2{,}000) = 880$. Pay at most **$880**.
>
> **Why:** both payoffs are costs, but the rule is unchanged: subtract "choose now" from "choose after". The value is positive because "dry" moves you below the flip point and you stop renting. It is below 1,400 because the forecast makes mistakes.

### Boundary Conditions & Failure Modes

"More information is always worth getting" is false. Information that costs nothing, causes no delay and is used correctly cannot lower your expected value, because you could ignore it. It can still add exactly zero, and real information often has costs.

#### Fees and delay

If waiting for a study lets a rival move first, the payoffs in the with-study tree must shrink. Compare that smaller tree, minus the fee, with choosing now.

#### Ruin changes the flip point

Expected value is an average across many imagined companies. One company lives through one sequence over time. If it has only $150k, a 200 loss ends it, and ruin is an absorbing state with no next round.

A cautious owner should then use expected utility, which often demands a higher success chance before launching. If the flip point rose to 0.35, the weak survey's "not keen" result (0.33) would cross it, and the survey would have value. To price it, subtract the fee from every with-survey payoff and compare expected utilities.

#### Confidence is not accuracy

A consultant who is "90% confident" in a method has not shown a 0.90 detection rate. Take both error rates from resolved past cases. If the market study's true rates were 0.60 and 0.45, its value would fall from 44 to **0**, since it would be the weak survey.

#### Extreme losses

One number for "failure" can hide a fat tail, where rare huge losses dominate the average. A bell-curve assumption or a short record can badly understate it.

Suppose the average failure loss is really 400. Launching now has EV $200 - 240 = -40$, so you would hold. After "keen", launching is worth about $+24$, so the weak survey now changes your choice. It is worth $0.51 \times 24 \approx 12$. **Value depends on the information and the decision together**, so test your payoff numbers.

#### Overlap and luck

A second study built on the same customers is not independent evidence. Counting it as fresh double counts.

Value is also an average computed *before* the result. After a positive market study, the launch still fails 36% of the time. A bad outcome alone does not show that buying the study or launching was a bad decision.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: Drill or hold  
> Drilling finds gas with chance 0.25, for a net +$800k. A dry hole nets −$200k. Holding pays 0. A seismic test reads positive on 0.80 of gas sites and on 0.20 of dry sites. It costs $90k and causes no delay. Judge by expected value. Do you buy it?

> [!check]- Answer & Why  
> **Choose now:** $0.25(800) + 0.75(-200) = 50$, so drill.
>
> **Ceiling:** $0.25(800) - 50 = 150$. The fee of 90 is below this, so keep going.
>
> **Update, per 100 sites:**
>
> - Positive: 20 gas and 15 dry, so the chance of gas is $20/35 \approx 0.57$. Drilling is worth about $+371$.
> - Negative: 5 gas and 60 dry, so the chance of gas is $5/65 \approx 0.08$. Drilling is worth about $-123$, so hold.
>
> **With the test:** $0.35(371) + 0.65(0) = 130$. Its value is $130 - 50 = 80$.
>
> **Do not buy**, because $80 < 90$. Drill without testing.
>
> **Why:** the test is decision-relevant and valuable, but not valuable enough. The ceiling of 150 can only rule studies *out*. Passing it does not justify a purchase.

> [!question] Transfer: Two versions of a memo  
> A memo asks for $40k to learn whether a rival will enter a town before your firm opens a branch there. The rival's chance of entering is 0.50. Opening nets +$300k if the rival stays out. Not opening pays 0.
>
> **Version A:** if the rival enters, opening still nets +$50k.  
> **Version B:** if the rival enters, opening nets −$100k. The report is right 90% of the time, whether the rival will enter or not.
>
> Approve the spending in each version?

> [!check]- Answer & Why  
> **Version A: reject.** Opening beats holding whether or not the rival enters, so holding is a dominated option. No report on this question, even a perfect one, can change the choice. Its value is 0.
>
> **Version B: reject, for a different reason.**
>
> - Opening now is worth $0.5(-100) + 0.5(300) = 100$.
> - The report says "enter" half the time. The rival chance is then 0.90, opening is worth −60, and you hold.
> - It says "stay out" half the time. The rival chance is then 0.10, and opening is worth 260.
> - With the report: $0.5(0) + 0.5(260) = 130$.
>
> The value is 30, below the 40 fee. A perfect report would be worth $150 - 100 = 50$, so a fee above 30 could be justified only by a more accurate report.
>
> **Why:** A fails on decision relevance. B passes that test but fails on price. These are two separate checks.

### Retention Anchors

**Decision trigger.** When you hear "let's study it first", ask: *Which result would make us act differently?*

**Procedure:**

1. Roll back the tree for choosing now.
2. Find the perfect-information ceiling.
3. Update the chances for each possible result.
4. Choose again after each result.
5. Average, subtract step 1, then compare with the fee.

**Invariants** (judging by expected value, before fees, with no delay):

- $0 \le$ value of imperfect information $\le$ value of perfect information.
- Updated chances, weighted by how often each result appears, average back to the prior.
- If every result leads to the same choice as before, the value is zero.

**Error traps:**

- Treating "it changes my belief" as "it has value".
- Paying up to the perfect-information ceiling for an imperfect study.
- Using the detection rate as the updated chance.
- Trusting stated confidence in place of a track record.
- Applying plain expected value when one branch ruins you.

## Choosing Without Trustworthy Odds

## Choosing Without Trustworthy Odds

### Advance Organizer

You can already roll back a decision tree: at each chance node you average the payoffs using their chances, then pick the best choice. That method needs chances you can defend.

- **Refresher (known, contested and missing):** Some chances are well founded, some are disputed or unknown (deep uncertainty), and some possible events never make it onto the tree at all.
- **Refresher (rolling back the tree):** Working from the leaves toward the root, you replace each chance node with its expected value and each decision node with its best option.

This unit covers what to do when you can list what might happen but cannot honestly say how likely each case is. ("Odds" in the title means chances in the everyday sense.) You will learn one layout for the problem and two rules that need no chances. You will also test a third rule that only appears to need none.

> [!question] Entry Prediction  
> A company must choose production capacity before a new market opens. Nobody has a defensible chance for how demand will turn out. Profits are in millions.
>
> - **A, big plant:** +90 if demand booms, +40 if steady, −50 if it collapses.
> - **B, modest plant:** +50 if booms, +35 if steady, −10 if collapses.
> - **C, rented line:** +20 if booms, +15 if steady, +5 if collapses.
>
> Write down (1) your choice, (2) whether three sensible rules would all agree with you, and (3) your confidence in answer (2), from 50% to 100%.

> [!check]- Answer & Why  
> They do not agree. The three rules below pick **C**, **B** and **A** respectively.
>
> If you were very confident that one choice was obviously right, notice that the feeling came before any check. Confidence does not by itself track accuracy. One question cannot measure your calibration, because the sample is far too small, but it is worth recording the gap if there was one.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The tree with nothing on its branches

```mermaid
flowchart LR
    D["Decision: capacity"] --> A(("A: big plant"))
    D --> B(("B: modest plant"))
    D --> C(("C: rented line"))
    A -->|"boom, chance ?"| A1["+90"]
    A -->|"steady, chance ?"| A2["+40"]
    A -->|"collapse, chance ?"| A3["-50"]
    B -->|"boom, chance ?"| B1["+50"]
    B -->|"steady, chance ?"| B2["+35"]
    B -->|"collapse, chance ?"| B3["-10"]
    C -->|"boom, chance ?"| C1["+20"]
    C -->|"steady, chance ?"| C2["+15"]
    C -->|"collapse, chance ?"| C3["+5"]
```

Fold-back stops at the circles, because there is nothing to weight the leaves with. **Each rule in this unit is a different way of getting past those circles.**

#### Step 2: The same facts as a table

All three choices face the same three demand outcomes, so the tree can be flattened.

A **state** is one way the uncontrolled events could turn out. A **payoff table** puts your choices in rows, the states in columns, and the payoff of each pairing in a cell.

| Choice \ State | Boom | Steady | Collapse |
| --- | --- | --- | --- |
| A: big plant | +90 | +40 | −50 |
| B: modest plant | +50 | +35 | −10 |
| C: rented line | +20 | +15 | +5 |

A sound table needs two things:

1. The states cover every case you know of, with no overlaps.
2. Your choice does not change which state happens.

No option here is dominated: each one beats each other one in at least one state.

#### Step 3, worked example: maximin

**Maximin** means "maximize the minimum": find each choice's worst payoff, then take the choice whose worst is highest.

| Choice | Worst payoff | Why this number |
| --- | --- | --- |
| A | −50 | Collapse hurts the big plant most |
| B | −10 | Smaller plant, smaller loss |
| C | **+5** | Still profitable in a collapse |

**Pick C.** The causal reason: you refuse to rely on any state being unlikely, so you judge each choice as if its worst state will occur. The price is that C's modest upside never enters the comparison.

#### Step 4, worked example: minimax regret

**Regret** is the best payoff available *in that state* minus the payoff your choice gets there. It measures how far behind you would be once you know what happened. **Minimax regret** means: find each choice's largest regret, then take the choice whose largest regret is smallest.

**First,** find the best cell in each column: boom 90, steady 40, collapse 5.

**Second,** subtract every cell from its column's best.

| Choice | Boom | Steady | Collapse | Largest regret |
| --- | --- | --- | --- | --- |
| A | 90−90 = 0 | 40−40 = 0 | 5−(−50) = 55 | 55 |
| B | 90−50 = 40 | 40−35 = 5 | 5−(−10) = 15 | **40** |
| C | 90−20 = 70 | 40−15 = 25 | 5−5 = 0 | 70 |

**Pick B.** The causal reason: you compare within a state because no choice can control which state arrives. B is never the best in any column, but it is never more than 40 behind.

#### Step 5: See both rules at once

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 260" role="img" style="max-width:100%;height:auto;font-family:sans-serif">  
<title>Payoffs and largest regrets for choices A, B and C (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="260" fill="`#ffffff`" />  
<text x="10" y="18" font-size="12" fill="#222">(svg_diagram) Circle = boom, square = steady, triangle = collapse. Dashed = largest regret.</text>  
<g stroke="#bbb" stroke-dasharray="2 4">  
<line x1="590" y1="35" x2="590" y2="215" />  
<line x1="415" y1="35" x2="415" y2="215" />  
<line x1="292.5" y1="35" x2="292.5" y2="215" />  
</g>  
<g stroke="#888">  
<line x1="100" y1="55" x2="590" y2="55" />  
<line x1="100" y1="115" x2="590" y2="115" />  
<line x1="100" y1="175" x2="590" y2="175" />  
<line x1="100" y1="220" x2="590" y2="220" />  
</g>  
<g font-size="14" fill="#222">  
<text x="20" y="60">A: big</text>  
<text x="20" y="120">B: modest</text>  
<text x="20" y="180">C: rented</text>  
</g>  
<g fill="`#1f5fa8`">  
<circle cx="590" cy="55" r="7" />  
<rect x="409" y="49" width="12" height="12" />  
<polygon points="100,48 93,61 107,61" />  
<circle cx="450" cy="115" r="7" />  
<rect x="391.5" y="109" width="12" height="12" />  
<polygon points="240,108 233,121 247,121" />  
<circle cx="345" cy="175" r="7" />  
<rect x="321.5" y="169" width="12" height="12" />  
<polygon points="292.5,168 285.5,181 299.5,181" />  
</g>  
<g stroke="`#b03a2e`" stroke-width="2.5" stroke-dasharray="6 4">  
<line x1="100" y1="73" x2="292.5" y2="73" />  
<line x1="450" y1="133" x2="590" y2="133" />  
<line x1="345" y1="193" x2="590" y2="193" />  
</g>  
<g font-size="12" fill="`#b03a2e`" text-anchor="middle">  
<text x="196" y="88">55</text>  
<text x="520" y="148">40</text>  
<text x="467" y="208">70</text>  
</g>  
<g font-size="12" fill="#222" text-anchor="middle">  
<text x="100" y="237">−50</text>  
<text x="275" y="237">0</text>  
<text x="450" y="237">+50</text>  
<text x="590" y="237">+90</text>  
<text x="345" y="253">Payoff (millions)</text>  
</g>  
</svg>

- **Maximin** asks which row's leftmost mark sits furthest right (C).
- **Minimax regret** asks which row's longest gap behind a column's best is shortest (B).

#### Step 6, worked example: the equal-odds average

A common third move is to say, "We don't know the chances, so give each state the same one." The expected value then becomes the plain mean of each row.

| Choice | Calculation | Mean |
| --- | --- | --- |
| A | (90 + 40 − 50) / 3 | **26.7** |
| B | (50 + 35 − 10) / 3 | 25.0 |
| C | (20 + 15 + 5) / 3 | 13.3 |

**Pick A.** This rule uses every cell, so large upsides can offset large losses. But it does **not** work without chances: it has just asserted that each state has chance one third.

#### Your turn (faded example)

> [!question] Finish the analysis  
> An organizer picks a venue. Payoffs are in thousands.
>
| Choice | Dry | Drizzle | Storm |
| --- | --- | --- | --- |
| Outdoor | 60 | 20 | −40 |
| Tent | 40 | 30 | −5 |
| Indoor | 15 | 15 | 10 |
>
> Done for you: the worst payoffs are −40, −5 and 10, so maximin picks Indoor. The column bests are 60, 30 and 10.
>
> Now find the minimax regret choice and the equal-odds choice.

> [!check]- Answer & Why
>
| Choice | Dry | Drizzle | Storm | Largest regret | Mean |
| --- | --- | --- | --- | --- | --- |
| Outdoor | 0 | 10 | 50 | 50 | 13.3 |
| Tent | 20 | 0 | 15 | **20** | **21.7** |
| Indoor | 45 | 15 | 0 | 45 | 13.3 |
>
> Both pick **Tent**. It is never far behind the best in any weather, and its total across the columns is highest. Maximin still picks Indoor, because it cares only about the storm column here: 10 beats −5.

### First-Principles Mechanism & Misconceptions

#### Why the rules disagree

They read different parts of the same table.

| Rule | What it reads | Protects against | Blind to |
| --- | --- | --- | --- |
| Maximin | One cell per row: the lowest | A bad outcome among listed states | Everything above the worst |
| Minimax regret | Gaps within each column | Falling far behind what was achievable | Whether the outcome itself is survivable |
| Equal-odds average | Every cell, with equal weight | One listed state dominating the judgement by itself | Spread, ruin and how states were listed |

No rule is correct for every case. Choosing a rule means choosing which failure you care most about preventing, so say that choice out loud.

#### Misconception 1: "Equal odds is neutral"

> [!question] Predict  
> Split "collapse" into "sudden collapse" and "slow collapse", with the same payoffs in both. No facts about the world have changed. Can the equal-odds choice change?

> [!check]- Answer & Why  
> Yes. The averages become A = 7.5, B = 16.25, C = 11.25, so the choice moves from A to **B**. Collapse now receives two shares of four instead of one of three.

**Refute.** Keep listing causes of collapse and watch the winner:

| Columns that are collapses | A | B | C | Winner |
| --- | --- | --- | --- | --- |
| 1 | 26.7 | 25.0 | 13.3 | A |
| 2 | 7.5 | 16.25 | 11.25 | B |
| 4 | −11.7 | 7.5 | 9.2 | C |

The same payoffs can produce all three winners. Maximin and minimax regret do not move, because a copied column adds no new worst case and no new gap.

**Repair.** Equal odds is a claim about the world, so test it like one. Let $p$ be the chance of collapse, with the rest split evenly between boom and steady:

$$
A = 65 - 115p, \qquad B = 42.5 - 52.5p
$$

A beats B only while $p < 0.36$. Equal odds set $p = 0.333$, just under that flip point. Calling it "about one in three" and feeling comfortable does not show that it is accurate.

#### The average is not your path

Suppose the firm has 40 million in reserve, and a bigger loss closes it. A's −50 is then an absorbing state: there is no next round.

Take the one-third chance literally. Assume independent rounds and winnings paid out to owners, so the reserve stays at 40. The chance of surviving five rounds with A is:

$$
(2/3)^5 \approx 0.13
$$

The average across many firms stays at +26.7 per firm per round, counting closed firms as contributing zero only *after* their losing round would lower later-round averages. What a single firm faces over time is different: about 87% of firms following this path are closed within five rounds. An average across possible worlds is not what one firm experiences in sequence. The process is non-ergodic.

#### Misconception 2: "Without probabilities, no reasoned choice is possible"

> [!question] Predict  
> With no chances at all, name one conclusion you could still defend from the A, B, C table.

> [!check]- Answer & Why  
> Examples: "Only C avoids a loss in every listed state." "B is never more than 40 behind." "A is the only choice whose listed loss exceeds a reserve of 40."

**Refute.** Each statement follows from the table by steps anyone can check.

**Repair.** Without chances you usually cannot say which choice has the highest expected value. You can still remove dominated options, apply a stated rule, identify ruinous cells, and ask what chance you would have to believe for the answer to flip.

#### Boundary conditions

**A missing state.** Suppose someone notices a fourth case, failure of the main supplier: A = −30, B = −20, C = −60 (the rented line is withdrawn). Maximin now picks **B**. C was safe only against the states you had listed.

Be especially careful with fat-tailed quantities such as large disaster losses. A "worst case" taken from a bell-shaped curve may sit far below what can actually happen.

**A changed menu (minimax regret).** A new proposal D, a giant plant, pays +130, 0 and −80 across the original three states.

| Choice | A | B | C | D |
| --- | --- | --- | --- | --- |
| Largest regret | **55** | 80 | 110 | 85 |

D is not chosen, yet its presence raises the boom column's best and moves the pick from B to A. With a reserve of 40, that new pick can close the firm. Maximin is not affected in this way.

### Contrasting Cases

#### Case 1: All three rules agree

Costs are written as negative payoffs.

| Choice | No outage | Long outage | Worst | Largest regret | Mean |
| --- | --- | --- | --- | --- | --- |
| Buy generator | −8 | −8 | **−8** | **8** | **−8** |
| Skip it | 0 | −30 | −30 | 22 | −15 |

All three say buy. This is **not** three independent pieces of evidence, since all three rest on the same table. If a well-founded outage chance of 5% appeared, the expected values would be −8 for buying and −1.5 for skipping.

#### Case 2: Maximin stands alone

| Choice | State 1 | State 2 | Worst | Largest regret | Mean |
| --- | --- | --- | --- | --- | --- |
| Sure thing | 5 | 5 | **5** | 495 | 5 |
| Venture | 4 | 500 | 4 | **1** | **252** |

Maximin gives up a possible 500 to protect a difference of 1. Guarding the floor is most persuasive when the floors differ in ways that matter, such as survival versus closure.

#### Non-example: the chances are known

A fair die: you lose 1 on a roll of 1 and win 10 otherwise, or you decline. Maximin says decline. Yet the expected value of playing is $(-1 + 5 \times 10)/6 \approx 8.2$. With well-founded chances and a loss you can easily absorb, use them. Applying an odds-free rule here throws away good information.

|  | Case 1 and Case 2 | Non-example |
| --- | --- | --- |
| Are the chances defensible? | No (as first posed) | Yes |
| Starting tool | Payoff table and a stated rule | Expected value, then check for ruin |

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Why can copying a column change the equal-odds choice but not the maximin or minimax regret choice?

> [!check]- Answer & Why  
> A mean gives each column a share of the weight, so a copied state counts twice. Maximin keeps only each row's lowest value, and a copy adds nothing lower. Minimax regret keeps only each row's largest gap, and a copy adds no larger gap and no new column best.

> [!question] 2. Discrimination
>
| Choice | State 1 | State 2 |
| --- | --- | --- |
| P | 30 | 30 |
| Q | 100 | 0 |
| R | 60 | 20 |
>
> Analyst 1 says, "Take P; we get at least 30 whatever happens." Analyst 2 says, "Take Q; we can never fall more than 30 behind the best." Name each rule and one thing it fails to protect against.

> [!check]- Answer & Why  
> **Analyst 1 uses maximin.** The worst values are 30, 0 and 20. It does not protect against missing a large gain: P can finish 70 behind Q.
>
> **Analyst 2 uses minimax regret.** The column bests are 100 and 30, giving largest regrets of 70 (P), 30 (Q) and 40 (R). It does not protect the absolute floor: Q can pay 0.

> [!question] 3. Novel transfer: a policy memo  
> "Nobody knows the chances, so to stay neutral we gave our four scenarios 25% each. The small vaccine stock has the lower expected cost."
>
| Stock (cost, millions) | Mild winter | Mild spring | Mild summer | Severe |
| --- | --- | --- | --- | --- |
| Small | 2 | 2 | 2 | 50 |
| Large | 14 | 14 | 14 | 16 |
>
> Evaluate the memo. Then apply maximin and minimax regret.

> [!check]- Answer & Why  
> **The average is correct but the neutrality claim is not.** Equal weights give 14.0 for small and 14.5 for large. Three of the four columns have identical costs and describe mild cases, so "mild" received 75% of the weight through listing alone. Merged into "mild" and "severe" at equal weight, the averages are 26 and 15, and the choice flips to large.
>
> With $p$ as the chance of a severe outbreak, the costs are $2 + 48p$ and $14 + 2p$. They cross at $p = 12/46 \approx 0.26$. The memo's 0.25 sits just below that.
>
> **Maximin** picks large: its worst cost is 16, against 50. **Minimax regret** also picks large: its largest regret is 12, against 34. Both conclusions cover only the listed scenarios.

> [!question] 4. Spiral link  
> A later study gives a well-founded 10% chance of a severe outbreak. (a) Roll back the two-state tree. (b) What could still be wrong even with this chance?

> [!check]- Answer & Why  
> **(a)** Small: $0.9(2) + 0.1(50) = 6.8$. Large: $0.9(14) + 0.1(16) = 14.2$. Small has the lower expected cost, so the odds-free answer no longer governs an expected-value comparison.
>
> **(b)** A branch may be missing, such as a far worse outbreak than "severe". Also, expected cost can hide an unaffordable outcome: if a cost of 50 would shut the health program down, a 10% chance of that matters far more than the 6.8 average suggests, especially over repeated seasons.

### Retention Anchors

**Primitives**

- **Payoff table:** choices in rows, states in columns, payoffs in cells.
- **Maximin:** best of the worst payoffs.
- **Regret:** column's best minus your payoff.
- **Minimax regret:** smallest of the largest regrets.

**Causal edges**

- No defensible chances → fold-back stalls → a rule must be chosen and stated.
- Different cells are read → different failures are guarded against → rules can disagree.
- Relisting states → equal weights shift → the equal-odds choice can flip.
- A new option → new column best → the minimax regret choice can change.
- A new state → new possible worst → the maximin choice can change.

**Refuted beliefs**

- "Equal odds is neutral." It is a specific probability claim that depends on the list.
- "No probabilities means no reasoning." Tables, rules and flip points still give checkable reasons.
- "The average is what I will get." Ruin can separate one firm's path from the average.
- "Feeling sure means being right." Confidence has to be checked against outcomes.

## Irreversibility, Precaution and Staged Bets

## Irreversibility, Precaution and Staged Bets

### Advance Organizer

So far in this chapter you have **chosen among** options using expected value, expected utility, the value of information, maximin and minimax regret. This unit adds another move: **redesign the option itself**.

The problem it solves is a bet that looks good on average but can finish you if it goes wrong.

| Refresher | One sentence |
| --- | --- |
| Ruin and repeated exposure | A loss that ends your ability to keep playing can't be averaged back, and over $n$ independent exposures with ruin chance $p$ each, you survive with probability $(1-p)^n$. |
| What fattens a tail | Correlated failure, cascades and multiplicative growth make huge outcomes far more common than a bell curve suggests. |
| Choosing without trustworthy odds | When you can't trust the probabilities, you can still compare choices by their worst case or their largest regret. |

> [!question] Entry Prediction  
> Mara owns a food shop and has $100,000 in business savings. She can spend all of it building a second branch. She judges a 0.6 chance that demand is strong (she gains $200,000) and a 0.4 chance it is weak (she loses the $100,000, and her business closes).
>
> Would you take this bet? If not, what would you change about it? Write down both answers.

> [!check]- Answer & Why  
> The expected value is $0.6 \times 200{,}000 - 0.4 \times 100{,}000 = 80{,}000$, which is positive. But 4 paths in 10 close her business, with no money left to try again.
>
> A good answer keeps the chance to open a branch and removes the path that finishes her. "Take it" ignores ruin. "Refuse it" throws away the whole opportunity. This unit builds the third answer.

### Intuition to Formalism (Concreteness Fading)

#### Two doors

Picture walking through a door that clicks shut and locks behind you. Now picture a door that swings both ways: you step through, look around, and can step back.

<!-- tapestry-visual:start id=ch07.it05.v1 -->
![Left: a walker is locked past a closed one-way door with its latch engaged. Right: a walker stands past a swinging two-way door and can walk back.](Attachments/ch07_it05_v1.jpg)
*A one-way door commits you before you see what is beyond it; a two-way door lets you look first and return.*
<!-- tapestry-visual:end id=ch07.it05.v1 -->

The **one-way door** is a commitment you can't take back. The **latch that locks behind** is what makes it so: money spent, a building demolished, the only copy of a file erased. The **two-way door** is a trial step, and the **way back** is what you keep if the news is bad.

The analogy breaks in three places. Real reversibility comes in degrees, since going back usually costs something. Real doors rarely show which kind they are until you check the contract or the physics. And a one-way door is not automatically a bad one.

An **irreversible harm** is a loss that can't be undone, or only at such cost or delay that for this decision it may as well be permanent. Every absorbing state is an irreversible harm. The reverse is not true: losing a historic building is permanent even though life in the town goes on.

#### Worked example: four plans for Mara

Mara can run a small trial stall first, called a **pilot**. It passes with probability 0.9 if demand is strong, and 0.2 if demand is weak. All payoffs below are totals, counted from today.

| Plan | What she does | Strong demand | Weak demand |
| --- | --- | --- | --- |
| **A: all-in** | Build now for $100,000 | +$200,000 | −$100,000 |
| **B: pilot, then build** | $10,000 pilot; if it passes, spend the other $90,000 building | +$180,000 (opens later) | −$100,000 if pilot passes |
| **C: pilot, then lease** | $10,000 pilot; if it passes, spend $40,000 fitting out a rented site she can leave | +$150,000 (rent eats margin) | −$50,000 if pilot passes |
| **D: don't open** | Keep the single shop | $0 | $0 |

In B and C, a failed pilot means she stops and is down $10,000. Plan C's contract has an **exit clause** (a written right to leave at a known cost), so $50,000 is the most she can lose.

**Step 1: find the path probabilities.** Multiply along each path, because the pilot result depends on demand.

| Path | Probability |
| --- | --- |
| Strong, pilot passes | $0.6 \times 0.9 = 0.54$ |
| Strong, pilot fails | $0.6 \times 0.1 = 0.06$ |
| Weak, pilot passes (false alarm of success) | $0.4 \times 0.2 = 0.08$ |
| Weak, pilot fails | $0.4 \times 0.8 = 0.32$ |

The four add to 1, so every case is covered exactly once.

**Step 2: check that the pilot can change her action.** Prior odds of strong demand are $0.6/0.4 = 1.5$. A pass has likelihood ratio $0.9/0.2 = 4.5$, giving posterior odds $6.75$, or a probability of about $0.87$. A fail drops the probability to $0.06/0.38 \approx 0.16$. At 0.87 she should go on, and at 0.16 she does better by stopping. A trial that could not change her action would be money spent for nothing.

**Step 3: fold back.**

$$
EV_B = 0.54(180{,}000) - 0.08(100{,}000) - 0.38(10{,}000) = 85{,}400
$$

$$
EV_C = 0.54(150{,}000) - 0.08(50{,}000) - 0.38(10{,}000) = 73{,}200
$$

**Step 4: read more than the average.**

| Plan | Expected value | Worst loss | Chance of ruin | Best gain |
| --- | --- | --- | --- | --- |
| A | $80,000 | $100,000 | 0.40 | $200,000 |
| B | $85,400 | $100,000 | 0.08 | $180,000 |
| C | $73,200 | $50,000 | **0** | $150,000 |
| D | $0 | $0 | 0 | $0 |

**Step 5: choose, and say why.** Assume Mara's original shop can survive a $50,000 loss. She picks C. B has the highest average, but one misleading pilot still finishes her. C gives up $12,200 of expected value compared with B, and in exchange no path in the tree closes the business.

```mermaid
flowchart LR
    S["Start plan C: pay $10,000 pilot"] --> P(("Pilot result"))
    P -->|"fail 0.38"| X["Stop: -$10,000"]
    P -->|"pass 0.62"| G["Gate: fit out leased site"]
    G --> W(("Demand"))
    W -->|"strong 0.87"| U["+$150,000"]
    W -->|"weak 0.13"| L["Leave by exit clause: -$50,000"]
```

#### The abstract rule

Plan C uses two tools.

- **Staged commitment:** split a large, hard-to-undo commitment into steps, with a **gate** after each one, meaning a planned point where you continue or stop based on what you learned.
- **Capped downside with open upside:** arrange the deal so your greatest possible loss (the *downside*) is fixed at a survivable level, while large gains (the *upside*) remain reachable.

The invariant, a rule that holds across cases, is:

1. No path may end in a harm you can't recover from.
2. Among designs that pass rule 1, keep as much upside as you can.
3. Take cheap, reversible steps to learn before expensive, irreversible ones.

In symbols, rule 1 requires $L_{max} < S$, where $L_{max}$ is the largest loss on any path and $S$ is the largest loss you can recover from. Notice that no probability appears in that line.

#### Your turn (faded example)

Ben has $20,000 in savings. He could switch his whole farm to a new crop: with probability 0.7 it suits his land (+$30,000), otherwise he loses all $20,000.

His staged design is a $2,000 trial plot, which passes with probability 0.9 if the crop suits the land and 0.2 if it doesn't. After a pass he converts **half** the farm: +$20,000 if it suits, −$10,000 total if not. After a fail he stops at −$2,000.

> [!question] Faded step 1  
> What are the expected value and chance of ruin for switching the whole farm?

> [!check]- Answer & Why  
> $0.7(30{,}000) - 0.3(20{,}000) = 15{,}000$. Ruin chance is 0.3, because the bad branch takes all his savings. The positive average does not remove that branch.

> [!question] Faded step 2  
> Give the probabilities of "suits and passes", "doesn't suit but passes" and "trial fails".

> [!check]- Answer & Why  
> $0.7 \times 0.9 = 0.63$, then $0.3 \times 0.2 = 0.06$, then $1 - 0.63 - 0.06 = 0.31$. Multiply along each path. "Fails" collects both ways of failing, since the payoff is the same.

> [!question] Faded step 3  
> Find the staged plan's expected value, worst loss and chance of ruin. What share of the all-in expected value does it keep?

> [!check]- Answer & Why  
> $0.63(20{,}000) - 0.06(10{,}000) - 0.31(2{,}000) = 11{,}380$. Worst loss is $10,000 and ruin chance is 0. It keeps $11{,}380 / 15{,}000 \approx 76\%$ of the average. The missing 24% is the price of making every path survivable.

### First-Principles Mechanism & Misconceptions

#### Why the design works

- **Little is exposed when you know least.** The first step risks $10,000, not $100,000.
- **Information arrives before the big step.** This is imperfect information with decision relevance: it can change what you do.
- **The cap comes from the structure, not the forecast.** A contract limits the loss whether or not your probability is right.

Suppose Mara's 0.6 was far too hopeful and the true figure is 0.2:

| Plan | EV at 0.6 | EV at 0.2 | Worst loss at either |
| --- | --- | --- | --- |
| A | $80,000 | −$40,000 | $100,000 |
| B | $85,400 | $9,800 | $100,000 |
| C | $73,200 | $12,400 | $50,000 |

The averages move a lot. The worst losses don't move at all. That matters most with fat tails, where the largest cases dominate and past data may not show them. A real cap means you don't need to estimate how bad the tail gets for **your own loss**.

#### Misconception: "Precaution always means doing nothing"

**Precaution** means acting before you are certain, to keep away a serious harm that you could not undo.

**Predict:** Maximin picks the option with the best worst case. Which of Mara's four plans does it pick?

**Refute:** It picks D, since a worst case of $0 beats −$50,000. Applied blindly, it rejects nearly any action that can lose something, and here it gives up $73,200 in expected value to avoid a loss she can survive.

Doing nothing can also *be* the irreversible path. If the only copy of a town's records sits on an ageing drive, waiting for proof that it will fail risks permanent loss. Precaution says copy it now.

**Repair:** Precaution means **removing unrecoverable paths**. That may call for acting, staging, capping or, sometimes, refusing. The 1992 Rio Declaration's Principle 15 takes a similar line for the environment: where serious or irreversible damage threatens, lack of full certainty should not postpone cost-effective prevention. Stronger versions, which demand proof of safety before anything proceeds, are disputed because blocking action can also cause harm.

#### Three related traps

| Predict | Refute | Repair |
| --- | --- | --- |
| "The average is $80,000, so that is what Mara can expect." | No single Mara receives $80,000. She gets +$200,000 or closure. If she staked everything this way five times in a row, the chance of surviving all five would be $0.6^5 \approx 0.08$. | The average across many people is not one person's path through time. |
| "A bell curve of past sales shows a disaster is practically impossible." | A road closure or a fire can cascade into months without income. Bell tails make such cases look far rarer than fat-tailed reality can. | Cap the loss instead of relying on the curve. |
| "I'm 95% sure, so a pilot is a waste." | Say 13 of her last 20 "95% sure" calls came true: a 65% hit rate. Twenty is a small sample, but confidence plainly isn't proof of accuracy. | Check the record, and keep the cap even when you feel sure. |

#### Where staging fails

- **The first step already does the damage.** Trying a toxic chemical "just once" in a real river is not a safe pilot.
- **The trial can't see the risk.** A three-month pilot says little about a once-in-50-years flood. Zero observed failures does not mean zero risk.
- **The stages are locked together.** If signing for step one binds you to step three, you have one commitment.
- **The cap leaks.** A personal guarantee on the lease, or an uninsured injury claim, could push Mara's loss past $50,000.
- **Delay is itself irreversible.** A failing drive or a closing deadline can make slow learning the riskier choice.

### Contrasting Cases

| Case | Hard-to-undo step | Can you stop or adapt after learning? | Verdict |
| --- | --- | --- | --- |
| **Records system switch:** run old and new side by side, move one office first | Switching off the old system | Yes, the old system still works until checks pass | Staged and capped |
| **Flood wall:** build now on foundations strong enough to be raised later | Laying the foundations | Partly: the wall stays, but its height can respond to new evidence | Acts now and keeps upside of learning open |
| **Non-example:** a non-cancellable contract paid in three yearly instalments | Signing | No, all the money is owed whatever you learn | Only the payments are split, not the commitment |

The test is not "Are there several steps?" It is "After bad news, can I still avoid the rest of the loss?"

The flood wall also shows that upside is not always money from a gain. Here it is the freedom to adjust cheaply later.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Why does plan C protect Mara even if both her demand estimate and her pilot's accuracy are wrong?

> [!check]- Answer & Why  
> Her $50,000 limit comes from how much she spends at each step and from the exit clause. Neither number is a probability. Wrong estimates change how *often* she lands on each path, and so change the expected value, but they don't make any path's loss larger. This holds only if the cap is real, with no guarantee or liability outside it.

> [!question] 2. Discrimination  
> Which of these is precaution by staging?  
> (a) Sign for 200 devices, delivered in four batches, with no cancellation.  
> (b) Buy 20 devices, test them in daily use, then decide on the other 180.  
> (c) Postpone any decision while the current devices, which hold unsaved field data, keep breaking.

> [!check]- Answer & Why  
> Only (b). Its gate comes before most of the money is committed, and the result can change the action. In (a) the deliveries are staged but the commitment isn't. In (c) waiting looks cautious, but data may be lost for good while you wait. Backing up the data is the urgent precaution.

> [!question] 3. Novel transfer  
> An office plans to scan 40 years of paper files and then shred all the originals to free a storage room. Redesign the plan.

> [!check]- Answer & Why  
> The irreversible step is shredding, so put learning in front of it. Scan one batch and check it against the paper for missing or unreadable pages. Keep at least two backups in places unlikely to fail together, and test that they can be restored. Hold originals for a set period before destroying them in batches, and keep any that must legally or historically survive as paper.
>
> Much of the upside (searchable files, freed space) remains, while one bad scan or one server failure no longer destroys the only record. The cost is time and temporary storage.

> [!question] 4. Spiral link: repeated exposure  
> Someone says, "The unstaged version has only a 5% yearly chance of ruin, which is small." What is the chance of surviving 20 years, assuming the years are independent?

> [!check]- Answer & Why  
> $0.95^{20} \approx 0.36$, so the chance of ruin over 20 years is about 64%. A risk that looks small once becomes likely with repetition, so a ruinous path needs to be capped, not just called unlikely.

> [!question] 5. Spiral link: hidden common cause  
> Ben suggests replacing his single trial plot with five new-crop fields in the same dry valley, saying five separate fields make him safe. What is wrong?

> [!check]- Answer & Why  
> One drought can hit all five together. That common cause makes the fields' failures dependent, which fattens the tail of his total loss. Five fields also commit more money than one trial plot. Counting fields is not the same as capping the loss.

### Retention Anchors

**Primitives**

- **Irreversible harm:** can't be undone on any timescale or cost that matters to the decision.
- **Staged commitment:** step, learn, gate, then commit more or stop.
- **Capped downside with open upside:** survivable worst loss, large gains still reachable.

**Causal edges**

- Small first step → less exposed while ignorant.
- Informative trial → better action at the gate.
- Structural cap → worst loss doesn't depend on the forecast.
- Extra safety → often some expected value or speed given up.

**Refuted**

- "Precaution means doing nothing." Inaction can itself cause permanent harm.
- "Several payments or deliveries mean it's staged." Only if you can still stop.
- "A good average makes the bet safe for me." You live one path.
- "The bell curve rules out disaster." Tails can be fat.
- "I feel sure, so no cap is needed." Confidence is not accuracy.

## Chapter 7 Synthesis: Formal Decision Rules

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Decision: choices, states, payoffs"] --> B{"Defensible probabilities?"}

    B -->|Yes| C["Expected value: average amount"]
    C --> D["Expected utility: score outcomes, then weight"]
    D --> E["Certainty equivalent and risk premium"]
    C --> F["Growth factor: repeated compounding path"]
    F --> E

    B -->|No| G["Payoff table"]
    G --> H["Maximin: guard the worst payoff"]
    G --> I["Minimax regret: guard the largest miss"]
    G --> J["Equal odds: an explicit probability claim"]

    E --> K{"Can a result change the action?"}
    H --> K
    I --> K
    J --> K
    K -->|Yes| L["Value the information, then compare with fee and delay"]
    K -->|No| M["Information adds nothing to this choice"]

    L --> N{"Ruin or irreversible harm possible?"}
    M --> N
    N -->|Yes| O["Cap the downside or stage with a real stop gate"]
    N -->|No| P["Commit using the stated rule"]
    O --> Q["Learn, then continue or stop"]
    Q --> B
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure mode |
| --- | --- | --- | --- |
| **Expected value** vs **expected utility** | The average amount is what matters and losses are easily absorbed | The worth of outcomes to this decision maker differs from their money amounts | Averaging money first, then looking up utility |
| **Expected utility** vs **growth factor** | You have a utility table for this decision maker | Results compound over repeated exposure | Treating either score as a guarantee against ruin |
| **Certainty equivalent** vs **expected value** | You want the sure swap for the gamble | You want the probability-weighted average | Reversing the premium: it is EV − CE |
| **Perfect** vs **imperfect information** | You need a ceiling on what any study is worth | You are pricing an actual study that can be wrong | Paying the ceiling price for a flawed study |
| **Detection rate** vs **updated chance** | Asking how often the test flags a condition that is there | Asking how likely the condition is, given a flag | Swapping the two |
| **Maximin** vs **minimax regret** | Protecting a minimum payoff matters most | Limiting how far you fall short of the best choice matters most | Expecting both to pick the same option |
| **Equal odds** vs **no odds** | You can defend treating the listed states as equally likely | You cannot, so you use a rule that needs no probabilities | Calling equal odds neutral |
| **Staged commitment** vs **installments** | You can stop after learning something | You owe the full amount however it is scheduled | Calling any split payment "staged" |

### Interleaved Practice Set

> [!question] Problem 1: The food cart  
> A vendor has ₱40,000. She can keep it, or put all of it into a season that leaves her with ₱70,000 or ₱20,000, each with probability 0.5.
>
> Her utility scores are: ₱20,000 → 30, ₱37,000 → 60, ₱40,000 → 65, ₱70,000 → 90.
>
> 1. What do expected value and expected utility each recommend?
> 2. Find her certainty equivalent and risk premium from the utility table.
> 3. If she could repeat this season many times, staking everything each time, what does the growth factor say?

> [!check]- Answer & Why
>
> 1. **EV** of the season is 0.5(70,000) + 0.5(20,000) = **₱45,000**, which beats ₱40,000. **EU** is 0.5(90) + 0.5(30) = **60**, which is below 65. Expected utility says keep the money.
> 2. A utility of 60 matches a sure ₱37,000, so **CE = ₱37,000**. The **risk premium** is 45,000 − 37,000 = **₱8,000**. She is risk averse here.
> 3. The factors are 1.75 and 0.5. The typical growth per season is √(1.75 × 0.5) = √0.875 ≈ **0.935**, a shrinking path. The growth-matched CE is about ₱37,417.
>
> The two CEs are close but come from different methods, so they need not agree. Refusing this positive-EV gamble is not automatically irrational.

> [!question] Problem 2: The product launch  
> A small firm can launch a product or not. A launch gains ₱100k with probability 0.6 and loses ₱80k with probability 0.4. Not launching gives ₱0.
>
> A market study says "good" 80% of the time when the product would succeed, and 30% of the time when it would fail. It costs ₱12k and causes no delay.
>
> 1. Judging by expected value, should the firm buy the study?
> 2. The firm has only ₱60k in reserve. What does your answer to part 1 miss?

> [!check]- Answer & Why  
> **Choose now:** EV(launch) = 0.6(100) − 0.4(80) = ₱28k, so launch.
>
> **Ceiling:** with perfect information the value is 0.6(100) + 0.4(0) = ₱60k, so perfect information is worth 60 − 28 = **₱32k**.
>
> **Update:**
>
> - P(good) = 0.6(0.8) + 0.4(0.3) = 0.60
> - P(success | good) = 0.48 / 0.60 = 0.80
> - P(success | bad) = 0.12 / 0.40 = 0.30
>
> **Choose again:**
>
> - After "good", EV(launch) = 0.8(100) − 0.2(80) = ₱64k, so launch.
> - After "bad", EV(launch) = 0.3(100) − 0.7(80) = −₱26k, so don't launch.
>
> **Value:** 0.6(64) + 0.4(0) = ₱38.4k. Subtract ₱28k to get **₱10.4k**. The fee is ₱12k, so don't buy it on expected value.
>
> **Part 2:** an ₱80k loss exceeds the ₱60k reserve. Plain expected value is not enough when one branch ruins you. Even after a "good" result, that branch still has a 20% chance. Look for a smaller pilot with a survivable loss and a real stop gate.

> [!question] Problem 3: Three crops  
> A farmer has no probabilities she trusts. Payoffs are in thousands of pesos.
>
| Choice | Dry | Normal | Wet |
| --- | --- | --- | --- |
| A: hardy | 50 | 60 | 45 |
| B: high-yield | 10 | 90 | 100 |
| C: mixed | 40 | 70 | 70 |
>
> 1. Apply maximin, minimax regret and equal odds.
> 2. An adviser splits "Dry" into "Dry" and "Very dry", with identical payoffs. Which answers change?

> [!check]- Answer & Why  
> **Maximin:** the worst payoffs are 45, 10 and 40, so choose **A**.
>
> **Minimax regret:** the column bests are 50, 90 and 100.
>
| Choice | Dry | Normal | Wet | Largest |
| --- | --- | --- | --- | --- |
| A | 0 | 30 | 55 | 55 |
| B | 40 | 0 | 0 | 40 |
| C | 10 | 20 | 30 | **30** |
>
> Choose **C**.
>
> **Equal odds:** A ≈ 51.7, B ≈ 66.7, C = 60, so choose **B**.
>
> **After the split:** equal odds gives A = 51.25, B = 52.5 and C = 55, so the choice flips to **C**. Maximin and minimax regret don't change, because a duplicated column adds no new worst payoff or larger regret.
>
> No weather changed, only the list. That is why equal odds is a real probability claim.

> [!question] Problem 4: The solar contract  
> A cooperative will sign a non-cancellable ₱900,000 solar contract, paid in three parts. A member calls this "staged". Another proposes a ₱20,000 sunlight study, but the members agree they will sign the same contract whatever it says.
>
> Assess both claims and suggest one better design.

> [!check]- Answer & Why
>
> - **Not staged:** the cooperative owes all three payments and cannot stop after learning something.
> - **Study worth ₱0 for this choice:** every result leads to the same action, so paying ₱20,000 only adds cost. It could matter if a result could change the size, supplier or decision to sign.
> - **Better design:** install one section first, set a measured output target in advance, and keep the right to cancel the rest. This reduces exposure while the cooperative is still uncertain. It may cost more per panel or slow the rollout.

### Novel Transfer Challenge

> [!question] The island predator  
> Rats are destroying an island's crops. The council can set traps, or release a non-native predator. If the predator turns on native birds, the damage is permanent. The scores below are net benefit.
>
| Choice | Predator targets rats | Predator targets birds |
| --- | --- | --- |
| Release | 100 | −200 |
| Trap | 30 | 30 |
>
> 1. With no trustworthy odds, what do maximin and minimax regret choose?
> 2. An ecologist estimates a 0.9 chance that the predator targets rats. What does expected value choose, and at what probability does the choice flip?
> 3. A penned trial costs 5. It raises a warning 80% of the time if the predator would target birds, and 10% of the time if it would not. It causes no costly delay. Using the 0.9 estimate, is it worth buying?
> 4. The trial raises no warning. Should the council release across the whole island at once?

> [!check]- Answer & Why  
> **1. No odds**
>
> - **Maximin:** the worst payoffs are −200 for release and 30 for trapping, so **trap**.
> - **Minimax regret:** release has regrets of 0 and 230. Trapping has regrets of 70 and 0. The smaller maximum is 70, so **trap**.
>
> **2. With p = 0.9**
>
> - EV(release) = 0.9(100) + 0.1(−200) = 70, which beats 30, so release.
> - The flip point solves 100p − 200(1 − p) = 30, giving p = 230/300 ≈ **0.77**.
>
> **3. The trial**
>
> - P(warning) = 0.1(0.8) + 0.9(0.1) = 0.17
> - P(birds | warning) = 0.08 / 0.17 ≈ 0.47. This is far from the 80% detection rate.
> - After a warning, EV(release) ≈ −41, so trap and get 30.
> - P(no warning) = 0.83, and P(birds | no warning) = 0.02 / 0.83 ≈ 0.024.
> - After no warning, EV(release) ≈ 92.8, so release.
> - Value with the trial = 0.17(30) + 0.83(92.8) ≈ 82.1.
> - The trial is worth 82.1 − 70 = **12.1**. After the fee of 5, the net gain is about **7.1**, so buy it on expected value.
>
> **4. After no warning**
>
> Not automatically. About a 2.4% chance of permanent harm remains, based on inputs that could be wrong. A pen may also miss behaviour that appears only in the wild.
>
> A safer design releases a small number of **sterilised** predators in a contained area, sets stop conditions in advance, and confirms they can be recovered. This helps only if containment and recovery actually work. It gives up some speed and benefit to limit the worst case. Trapping while you learn also avoids letting the rat damage continue unchecked.
>
> A score of −200 cannot by itself express that the loss is irreversible. State that constraint separately from the average.


# Auditing High-Stakes Memos Unaided

## Reconstructing the Real Decision

## Reconstructing the Real Decision

### Advance Organizer

**Goal.** Take a **memo** (a short written proposal asking someone to decide something) that you have never seen. Rebuild it into a tree in which every number has a stated origin, missing options are added, and everyone who could be hurt is named.

**Prerequisite refreshers**

- **ch01.it04, Known Chances, Contested Chances and Missing Branches:** some chances are well founded, some are disputed, and a tree can leave out things that might happen.
- **ch02.it04, Rolling Back the Tree:** work from the ends of the tree back to the start, averaging at chance points and choosing at decision points.
- **ch05.it01, Crowd Average Versus Lifetime Average:** the average across many people can differ greatly from what one person lives through.

**Spiral link (ch01.it02, Drawing a Decision Tree).** A square marks a choice you control, a circle marks a chance event you do not control, and each path ends in a consequence.

**When to use this procedure.** Use it before you judge any proposal where real money, safety or livelihoods are at stake. It comes first because later analysis can only examine what is in the tree.

> [!question] Entry Prediction  
> A bakery owner receives this memo:
>
> *"We should open a second shop. There is a 70% chance it succeeds and earns $200,000 over three years. If it fails, we lose $150,000. Expected value is +$95,000, so we should open."*
>
> The arithmetic is correct. Name at least two things that could still be badly wrong.

> [!check]- Answer & Why
>
> - **Options are missing.** The memo implies "open this shop, like this, now" or nothing. There may be smaller, later or shared versions.
> - **Numbers have no visible origin.** A firm "70%" could come from records of similar shops or from one person's hunch. Confident wording does not show which.
> - **The loser is not named.** Who pays the $150,000, and can they recover?
> - **The average is not anyone's result.** This owner gets +$200,000 or −$150,000. Neither path delivers +$95,000.

---

### Conceptual Why + Worked Example

#### The case

The memo above has an appendix:

- A consultant supplied the 70% and the $200,000, with no records attached.
- The $150,000 has no stated source.
- A bank statement shows the owner has $100,000 in savings.
- Any further loss becomes a loan **secured on** the current shop. This means the bank may take and sell that shop if the loan is not repaid.
- The current shop employs 8 people.

#### Step 1: Start a ledger of numbers and sources

A **ledger of numbers and sources** is a table listing every number in the decision and where it came from. Give each one a label:

| Label | Meaning |
| --- | --- |
| **Record** | Measured or documented |
| **Judgment** | A person's estimate (name the person) |
| **Calculated** | Worked out from other rows |
| **Assumption** | Added by you so the analysis can proceed |
| **No source** | Stated without any origin |

| Row | Number | Origin | Label |
| --- | --- | --- | --- |
| 1 | 0.70 chance of success | Consultant | Judgment |
| 2 | 0.30 chance of failure | 1 − row 1 | Calculated |
| 3 | +200,000 if success | Consultant | Judgment |
| 4 | −150,000 if failure | Not stated | No source |
| 5 | +95,000 expected value | Rows 1–4 | Calculated |
| 6 | 100,000 savings | Bank statement | Record |

**Why this works.** Row 5 looks precise, but it is built from two judgments and one unsourced figure. A calculated number is no more trustworthy than its inputs.

#### Step 2: Draw the memo's tree exactly as written

Do not improve it yet. A faithful drawing shows what the author included.

```mermaid
flowchart LR
  D["Choice: open a second shop?"] -->|Open| C(("Chance"))
  D -->|Do not open| Z(["Not discussed"])
  C -->|"Succeeds 0.70"| S(["+200,000"])
  C -->|"Fails 0.30"| F(["-150,000"])
```

Also ask whether the branches cover every case exactly once. "The shop barely breaks even" is absent. Record that as an open question, and do not invent a probability for it.

#### Step 3: Add the unstated alternatives, including doing nothing

**Unstated alternatives** are choices the decider could make that the memo never mentions.

**Misconception:** "The options a memo presents are the only options." A memo shows what its author chose to put in front of you. It does not show everything you are able to do.

Always add **doing nothing**, then ask four questions:

| Question | Bakery option |
| --- | --- |
| Keep things as they are? | Do nothing |
| Try something **smaller**? | Weekend market stall |
| Decide **later**, after learning something? | Run the stall first, then decide (staged commitment) |
| **Share** the stake? | Take a 50/50 partner |

For the partner option, assume that the partner takes exactly half of every gain and loss. That goes in the ledger:

| Row | Number | Origin | Label |
| --- | --- | --- | --- |
| 7 | 50/50 split | My proposal, no partner found yet | Assumption |
| 8 | +100,000 and −75,000 | Rows 3, 4, 7 | Calculated |
| 9 | 0 change for doing nothing | Current profit assumed to continue | Assumption |
| 10 | Stall trial payoffs | Nothing available | Left blank |

**Why row 9 matters.** "Do nothing" is zero only *compared with today, if today continues*. A rival opening nearby would break that assumption.

**Why row 10 stays blank.** An empty cell tells the decider what to find out. A made-up number hides that need.

#### Step 4: Name who bears the downside

**Who bears the downside** means which people lose something on each bad path, whether they agreed to that risk, and whether they can recover.

Under "open alone", failure costs 150,000 against savings of 100,000. The remaining 50,000 is borrowed against the current shop.

| Party | Open alone, if it fails | Partner, if it fails | Chose the risk? |
| --- | --- | --- | --- |
| Owner | All savings, plus 50,000 debt | 75,000 of savings | Yes |
| 8 current staff | Jobs at risk if the loan is not repaid | No loan needed | No |
| Lender | Possible unpaid loan | No loan needed | Yes, if it lends |
| Partner | Not involved | Loses 75,000 | Yes |

**Why this works.** A leaf saying "−150,000" hides the staff completely. It also hides that losing the current shop could end the owner's ability to try again, which is an absorbing state.

#### Step 5: Fold back the rebuilt tree

Open alone:

$$
0.70 \times 200{,}000 + 0.30 \times (-150{,}000) = 95{,}000
$$

With a partner (the owner's share):

$$
0.70 \times 100{,}000 + 0.30 \times (-75{,}000) = 47{,}500
$$

```mermaid
flowchart LR
  D["Owner's choice"]
  D -->|Open alone| A(("95,000"))
  D -->|"50/50 partner (assumed)"| B(("47,500"))
  D -->|Do nothing| N(["0 change (assumed)"])
  D -->|Stall trial first| T(["Not yet estimated"])
  A -->|"0.70"| A1(["+200,000"])
  A -->|"0.30"| A2(["-150,000: current shop at risk"])
  B -->|"0.70"| B1(["+100,000"])
  B -->|"0.30"| B2(["-75,000: within savings"])
```

**Reading the result.** Opening alone has the higher average. Picture 10 similar owners, with 7 succeeding and 3 failing. Their average gain is 95,000, but 3 of them have put their first shop in danger. One owner does not receive the group's average.

The rebuilt tree does not settle the choice. It exposes a trade-off the memo hid: a higher average against a failure that stays within savings. It also shows that the estimates behind both still need scrutiny.

---

### Faded Example

*"Switch all 10 hectares to a new chili variety. The seed supplier says there is an 80% chance of a good season, giving $30,000 extra profit, and a 20\% chance of a bad season, losing $40,000. Expected value is +$16,000. Switch everything."*

The household can absorb a loss of at most $25,000 before it must sell land. Six hired workers depend on the farm.

> [!question] Fill the blanks  
> **A. Ledger.** The 80% is labelled ______ and comes from ______, who gains if the answer is ______. The +16,000 is labelled ______.
>
> **B. Options.** Besides "switch all": (1) ______ and (2) switch 5 hectares. Assume gains and losses scale with area. This assumption gets the label ______.
>
> Half-switch expected value: 0.80 × ______ + 0.20 × ______ = ______
>
> **C. Exposure.** A bad season under "switch all" exceeds the household's limit by ______. Under "switch half" it is ______ the limit. A party who did not choose the risk: ______.

> [!check]- Answer & Why  
> **A.** *Judgment*, from the *seed supplier*, who gains if the answer is *yes*. That is a reason to record the origin clearly. It does not prove the number is wrong. The +16,000 is *Calculated*.
>
> **B.** (1) *Do nothing*, meaning keep the current crop. The label is *Assumption*.
>
> $$
> 0.80 \times 15{,}000 + 0.20 \times (-20{,}000) = 8{,}000
> $$
>
> **C.** It exceeds the limit by *$15,000*. Half is *within* it, with $5,000 to spare. The *hired workers* did not choose the risk. Household members who had no say would also count.
>
> **Why splitting is not diversification here.** Both halves face the same weather. A bad season is a common cause. Planting half shrinks the stake but does not create two independent bets.

---

### Boundary Conditions & Failure Modes

| Failure | What goes wrong | What to do |
| --- | --- | --- |
| Treating "do nothing" as automatically safe | The current situation may be getting worse | Give it its own chance branches if needed |
| Adding endless options | The tree becomes unreadable | Keep options that someone could carry out and that change size, timing or who loses |
| Filling blanks with guesses | A guess later looks like a fact | Label it Assumption, or leave it blank |
| Chances are deeply uncertain | No well-founded probability exists | Write "unknown" and list outcomes by choice and state |
| Two tidy branches | A middle case or rare huge loss may be missing | Record the possible missing branch |
| Harm does not convert to money | It silently counts as zero | Write it in words beside the leaf |

**Limit of this procedure.** A complete tree can still contain poor numbers. Reconstruction shows *what needs examining*. It does not establish that the estimates are accurate. Nor does a good or bad outcome later prove the decision was good or bad when it was made.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: Unassisted  
> *"Sign an exclusive contract with one large client. Our sales lead is certain: a 90% chance it renews, worth +$500,000, and a 10\% chance they cancel, costing −$800,000. Expected value +$370,000. Sign."*
>
> The company has $600,000 in cash, would close if losses exceeded it, and employs 25 people.
>
> Produce: (a) a ledger, (b) at least two added options, (c) a tree, (d) an exposure statement.

> [!check]- Answer & Why  
> **(a) Ledger**
>
| Number | Label |
| --- | --- |
| 0.90 renewal | Judgment (sales lead) |
| 0.10 cancellation | Calculated |
| +500,000 and −800,000 | No source |
| +370,000 | Calculated |
| 600,000 cash | Stated in case; ask for the record |
>
> "Certain" adds no evidence. How sure someone sounds does not show how often they are right.
>
> **(b) Options:** do nothing (keep current clients, if they are stable); a non-exclusive contract; an exclusive contract with a cancellation fee; a short trial contract.
>
> **(c) Tree:** one choice square leading to each option. "Sign as written" has a chance circle with 0.90 → +500,000 and 0.10 → −800,000:
>
> $$
> 0.90 \times 500{,}000 + 0.10 \times (-800{,}000) = 370{,}000
> $$
>
> Options without figures stay "not yet estimated". If you assume a fee version pays +450,000 or loses 500,000, label both figures Assumption. It then averages 355,000, and its stated loss is within the company's cash.
>
> **(d) Exposure:** cancellation exceeds cash by 200,000, so the company closes. The 25 employees bear job loss without necessarily having chosen it. Owners lose their investment, and suppliers may go unpaid.

> [!question] Problem 2: Transfer to a new setting  
> *"Move all 40 schools to online exams this year. There is a 95% chance it works, saving the district $2 million, and a 5\% chance it crashes on exam day, costing $1 million to rerun. Expected value +$1.85 million."*
>
> The contract for printing paper exams ends next year. Name two added options, explain why "do nothing" needs care, and find a loss that appears nowhere in the memo's numbers.

> [!check]- Answer & Why  
> **Added options:** pilot in 4 schools first; roll out in stages; go online with printed backup papers ready; renew the paper contract.
>
> **Doing nothing:** if no one acts, the printing contract simply ends. "Keep paper" requires an action, and "do nothing" may leave the district with no working exam method next year. These are two different branches.
>
> **Missing loss:** students may face delayed results, missed application deadlines and added stress. Teachers may lose time. The −$1 million counts only the district's rerun cost, and the students did not choose the risk.
>
> **Why this matters:** the arithmetic can be correct while the leaf describes only one party's consequences.

---

### Retention Anchors

**Decision triggers**

- "We should do X" → What else could we do, including nothing?
- A number appears → Who or what produced it?
- A loss appears → Who pays, did they choose it, and can they recover?

**Invariants**

- Every number gets a ledger row, including yours.
- Every tree considers doing nothing, with its consequences stated.
- A calculated result is only as strong as its inputs.
- A group average is not one decider's guaranteed result.

**Common error traps**

- Accepting the memo's list of options as complete.
- Reading confident wording as accuracy.
- Writing 0 for "do nothing" without stating what is assumed to continue.
- Counting only the decider's money and missing other people.

**Next:** ch08.it02, Auditing Probabilities and Evidence, examines the numbers your ledger has exposed.

## Auditing Probabilities and Evidence

## Auditing Probabilities and Evidence

### Advance Organizer

**Goal.** Take each probability in a memo (a short document arguing for a decision), grade it **supported**, **wrongly updated** or **unsupported**, and replace every weak one with a range you can defend.

**When to use it.** Use it after you know what is being decided and before you calculate any expected value. A correct calculation on a bad probability gives a bad answer that looks precise.

**What you bring with you:**

- **Reconstructing the Real Decision:** find the actual choices (including doing nothing), the chance events, the consequences and who bears the downside.
- **Reference Classes and Base Rates:** a reference class is a group of similar past cases, and its base rate is how often the event happened in that group.
- **Your First Calibration Test:** how sure someone feels and how often they are right are measured separately.
- **Chains of Evidence and Echoes:** evidence that traces to one origin counts once.
- **Breaking Down and Combining Forecasts:** a big probability can be split into linked steps and multiplied along the path.
- **Learning a Failure Rate from a Short Record:** zero observed failures does not mean a zero failure rate.

> [!question] Entry Prediction  
> A memo says: "Our chief engineer has 25 years of experience and is 99% sure the new pump will run a full year without failing."
>
> Which would most change how much you trust the 99%?
>
> 1. Learning she has 30 years of experience, not 25.
> 2. Hearing her repeat it firmly in person.
> 3. A list of her earlier "99% sure" calls and what happened.
>
> Predict, and say why, before opening.

> [!check]- Answer & Why  
> **Option 3.** Suppose the list shows 20 such calls, of which 15 came true. Her hit rate is $15/20 = 75\%$, a calibration gap of 24 points below what she states.
>
> Years of experience and a firm voice describe the *person*. Only scored past calls describe how often her "99%" turns out right. **Confidence is a claim about accuracy, not a measurement of it.**

### The Three Checks

| Check | Question you ask | Failure it catches |
| --- | --- | --- |
| **1. Base-rate and track-record check** | What counted cases, or what scored past calls, back this number? | Confidence or assertion standing in for data |
| **2. Source-independence check** | How many separate origins does the evidence have? | One fact echoed and counted several times |
| **3. Updating check** | If I redo the update from the starting number and the evidence, do I get the memo's figure? | Reversed conditions, ignored base rates, faulty arithmetic |

A **track record** here means past resolvable forecasts, each with a stated confidence and a known result. A job title is not a track record.

Check 2 comes before check 3 because you must know how many pieces of evidence you have before you combine them.

```mermaid
flowchart TD
    A["One probability in the memo"] --> B{"Check 1: what backs it?"}
    B -->|"Only assertion, or counts contradict it"| U["UNSUPPORTED"]
    B -->|"A matching count, no new evidence"| S["SUPPORTED"]
    B -->|"Built from new evidence"| C{"Check 2: each origin counted once?"}
    C -->|"No"| W["WRONGLY UPDATED"]
    C -->|"Yes"| D{"Check 3: does redoing the update match?"}
    D -->|"No"| W
    D -->|"Yes, from a backed start"| S
    D -->|"Yes, but the start is unbacked"| U
    U --> R["Replace with a defended range"]
    W --> R
```

A **defended range** is a low and a high value where **each end has a named reason**: a count, a calculation or an openly stated assumption. "Somewhere between 20% and 80%" with no reasons is a shrug.

### Conceptual Why + Worked Example

**The memo.** A regional food company is deciding whether to launch a frozen-meal line. "Success" means breaking even within two years. The memo makes four claims.

#### Claim A: "The chance the packaging machine breaks down in month one is 10%."

**Check 1.** The file shows that 5 of 50 earlier installations of this machine model broke down in the first month: $5/50 = 10\%$.

*Why this is enough:* the count measures the same event on the same kind of machine, and no new evidence is being added.

**Grade: supported.** Keep 10%. Fifty cases still leave some small-sample noise, so it is not exact to the last point.

#### Claim B: "Success is 85%. Our head of marketing is highly confident."

**Check 1, base rate.** Of 40 comparable regional launches, 12 broke even: **30%**.

**Check 1, track record.** She has made 10 earlier "highly confident" calls (80% or more) before any consumer testing. Only 4 succeeded: **40%**.

*Why both:* the base rate is the outside view of launches like this one. Her record shows what her confidence has been worth.

Ten calls is a small record, so her true hit rate may not be exactly 40%. It is still strong evidence against 85%. If you simulate 10 random draws that each succeed with probability 0.85, a result of 4 or fewer appears only about once in 700 runs.

**Grade: unsupported.** **Defended range: 30% to 40%**, from the base rate to her scored hit rate.

#### Claim C: "The consumer test flags 75% of successful products. Ours was flagged, so success is 75%."

First, a warning sign. The memo said 85% before the test and 75% after *good* news. Those two numbers do not fit together.

**Check 2.** The test is a new measurement, separate from her earlier opinion. It counts once.

**Check 3.** The memo reversed the condition. "Flagged, given success" is not "success, given flagged." We also need how often *failures* get flagged: 7 of the 28 failed launches, a false-alarm rate of 25%.

Start with counts:

| Past launches | Flagged by test | Not flagged | Total |
| --- | --- | --- | --- |
| Succeeded | 9 | 3 | 12 |
| Failed | 7 | 21 | 28 |
| **Total** | **16** | **24** | **40** |

Among the 16 flagged products, 9 succeeded: $9/16 = 56\%$.

The same thing in odds form:

$$
\text{prior odds} \times \text{likelihood ratio} = \frac{3}{7} \times \frac{0.75}{0.25} = \frac{9}{7} \quad\Rightarrow\quad \frac{9}{16} = 56\%
$$

Now repeat from the other end of Claim B's range. A 40% prior is odds of $2/3$. Multiplying by 3 gives odds of 2, which is 67%.

**Grade: wrongly updated.** **Defended range: 56% to 67%.** This assumes the test works on this product as it did on past ones.

#### Claim D: "A trade article, a consultant and a distributor all say the big retailer is keen. Stocking is 98% certain."

**Check 1.** Of 20 comparable products pitched to this retailer, 10 were stocked: a 50% starting point. A buyer sounding keen came before 8 of the 10 stocked products and 2 of the 10 rejected ones, a likelihood ratio of 4.

**Check 2.** Trace each report back to where it began.

```mermaid
flowchart TD
    O["One chat with one retail buyer"] --> T["Trade article"]
    O --> K["Consultant report"]
    O --> E["Distributor email"]
    T --> M["Memo counts three confirmations"]
    K --> M
    E --> M
```

**Check 3.** The memo multiplied by 4 three times: odds of $1 \times 4 \times 4 \times 4 = 64$, or about 98%. There is one origin, so multiply once: odds of 4, or **80%**.

**Grade: wrongly updated.** **Defended range: 67% to 80%.** The high end treats this as a normal "keen" signal. The low end assumes that, arriving second-hand, it is worth a likelihood ratio of only 2.

#### Why the grades matter

The launch gains $2.0 million if it succeeds and loses $1.5 million if it fails. The break-even probability is $1.5 / (2.0 + 1.5) \approx 43\%$.

| Probability used | Expected value |
| --- | --- |
| Memo's 85% | about +$1.48 million |
| Before the test, 30% to 40% | −$0.45 to −$0.10 million |
| After the test, 56% to 67% | about +$0.47 to +$0.83 million |

Without the test, the honest range sits below break-even. With it, the range sits above, but the expected gain is far smaller than the memo implies.

### Faded Example

A second memo proposes switching to a new parts supplier. Step 1 is done for you. Finish steps 2 and 3.

**Step 1 (worked).** The memo says: "The chance of a late delivery in any month is below 1%, since there were none in the 12-month trial."

- A short clean record cannot show this. A true monthly rate of 10% would still give 12 clean months with probability $0.9^{12} \approx 28\%$.
- Comparable suppliers were late in 36 of 450 supplier-months (8%).
- Comparable suppliers *that also had a clean first year* were late in 9 of 300 later months (3%).
- **Grade: unsupported. Range: 3% to 8%.** The low end gives the clean trial its due, and the high end is the wider outside view.

> [!question] Steps 2 and 3  
> **Step 2.** The memo says: "They passed our factory audit, so the chance they meet quality targets is 90%." In past records, 60 of 100 suppliers met targets. Of those 60, 54 had passed the audit. Of the other 40, 16 had passed it.
>
> - Total suppliers that passed: ____
> - Share of those that met targets: ____
> - Grade and why: ____
>
> **Step 3.** The memo adds: "Three sources confirm their reliability." They are: (i) a customer's own delivery logs, (ii) a second customer who forwarded the supplier's brochure, and (iii) a news item rewritten from the supplier's press release.
>
> - Number of distinct origins: ____
> - Which are independent of the supplier's own claims? ____

> [!check]- Answer & Why  
> **Step 2.** $54 + 16 = 70$ passed, and $54/70 \approx 77\%$ met targets. **Wrongly updated.** The 90% is the share of good suppliers that pass, which reverses the condition. Passing raises the probability from 60% to about 77%.
>
> A reasonable range is about **71% to 82%**, if you state the assumption that the starting rate could be anywhere from 52% to 67% and keep the likelihood ratio at $0.9/0.4 = 2.25$.
>
> **Step 3.** **Two origins:** the first customer's logs, and the supplier itself (behind both the brochure and the news item). Only the **logs** are independent of the supplier's claims. The news item looks like a separate voice, but rewriting a press release adds no new observation.

### Boundary Conditions & Failure Modes

**No reference class fits cleanly.** Try two reasonable ones and let their base rates set the range. If none exists, this is deep uncertainty: grade the number unsupported, give a wide range and say why it cannot be narrowed.

**The base rate is not the automatic answer.** Outside view comes first, then case-specific adjustment. Strong independent evidence should move you, as the consumer test did.

**Extreme events.** A memo may say "a loss this large is a 1-in-10,000-year event," based on a bell-shaped curve fitted to ten years of data. No count or track record reaches that far, so do not grade it supported. The figure rests on the assumed shape. If the quantity has a fat tail, very large cases can be far more common than the bell curve says.

**A supported probability does not make a bet safe.** Suppose a bet really does win 90% of the time, and you stake everything on it repeatedly. The chance of surviving 10 rounds is $0.9^{10} \approx 35\%$. An attractive average across many players is not what one player gets over time, because ruin is an absorbing state.

**Agreement through a shared cause.** Five experts trained on the same dataset may sound independent while sharing its errors. Averaging them cannot remove an error they all have.

**Supported is not the same as true.** A well-backed 10% event still happens about one time in ten. Judge the number by the information available at the time.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem: The Rail Axle Memo  
> A transit agency memo makes three claims. Grade each one and give a defended range.
>
> **A.** "The sensor alarm fired. It detects 95% of cracked axles, so this axle is 95% likely to be cracked." Records put the share of cracked axles between 1% and 3%, with 2% as the middle figure. The sensor also alarms on 8% of sound axles.
>
> **B.** "The director is 90% sure the repair will finish within four weeks." Of her 30 earlier "90% sure" calls, 18 came true. Of 50 comparable repair contracts, 22 finished within the planned time.
>
> **C.** "Two engineers both report a clean scan, so the chance the other axles are all sound is 95%." Both read the **same scan file**. Before the scan, records put this chance at 60% to 80%, and the memo used 70%. A clean scan is 3 times as likely if the axles are sound as if they are not.

> [!check]- Answer & Why  
> **A: Wrongly updated.** The memo reversed the condition. Per 10,000 axles at a 2% base rate, 200 are cracked and 190 of them alarm. Of 9,800 sound axles, 784 alarm. So $190/(190+784) \approx 20\%$. At 1% the result is about 11%, and at 3% about 27%. **Range: 11% to 27%.** A low probability can still justify inspection, because a missed crack is severe.
>
> **B: Unsupported.** Her "90%" has come true $18/30 = 60\%$ of the time, and comparable contracts give $22/50 = 44\%$. **Range: 44% to 60%.** Her confidence level is a label she attaches. The hit rate shows what the label has been worth.
>
> **C: Wrongly updated.** One scan was counted twice: $(7/3) \times 3 \times 3 = 21$, about 95%. Counted once, the odds are 7, about 88%. Using the 60% and 80% starting points gives **82% to 92%**. The second engineer may catch a misreading, but cannot add information the file does not contain.

> [!question] Transfer: A New Setting  
> A farming co-op memo says: "Our agronomist is certain. We have had no crop-disease outbreak in 15 seasons, so next season's risk is effectively zero. Cancel the insurance."
>
> Regions growing the same crop recorded 24 outbreaks in 600 region-seasons. The subset with a climate like the co-op's recorded 14 in 200. No scored forecasts from the agronomist exist.
>
> 1. Grade the probability and give a range.
> 2. What does your range imply over 20 seasons, assuming seasons are independent?
> 3. Does this alone settle whether to cancel?

> [!check]- Answer & Why  
> **1. Unsupported.** Certainty with no scored record is assertion. Fifteen clean seasons cannot show a zero rate: with a true rate of 5%, they would still happen with probability $0.95^{15} \approx 46\%$. **Range: 4% to 7%** per season ($24/600$ and $14/200$). Your own clean record may argue for the lower end, but it does not justify zero.
>
> **2.** The chance of at least one outbreak is $1 - 0.96^{20} \approx 56\%$ up to $1 - 0.93^{20} \approx 77\%$. A small risk each season becomes more likely than not over a long stretch. Outbreaks that cluster across years would break the independence assumption and change these figures.
>
> **3. No.** You still need the premium, the size of the loss, whether the co-op could survive it and who bears it. A good probability is one input to the decision.

### Retention Anchors

**Decision triggers**

| When the memo says... | Do this |
| --- | --- |
| "Highly confident," "certain," "years of experience" | Ask for the base rate and the scored past calls |
| "Multiple sources confirm" | Trace each one to its origin |
| "The test detects X%, so the chance is X%" | Build the count table, including false alarms |
| "It has never happened" | Ask how many chances it had, and check a reference class |

**Invariants**

- Stated confidence and hit rate are different quantities.
- Evidence from one origin updates a probability once.
- An update needs a starting probability and a likelihood ratio.
- Every end of a range needs a named reason.

**Common error traps**

- Treating seniority or a firm tone as a track record.
- Redoing the arithmetic correctly from a starting number nothing backs.
- Treating a short clean record as proof of zero risk.
- Choosing a range so wide, or so unexplained, that it cannot inform the choice.

## Stress-Testing for Ruin and Tails

## Stress-Testing for Ruin and Tails

### Advance Organizer

**Goal:** given a high-stakes memo, decide whether its plan survives three stresses:

1. **Repeated exposure:** the same risk is faced again and again.
2. **A common cause:** one event makes several bad things happen together.
3. **A fatter tail:** very large losses are more likely than the memo assumes. The "tail" is the far end of the range of possible outcomes.

**When to use it:** when some outcome could end the game (bankruptcy, closure, irreversible harm), or when the plan leans on "that would almost never happen."

**Quick refreshers**

| Earlier unit | What you need from it |
| --- | --- |
| Reconstructing the Real Decision (ch08.it01) | Restate the memo as choices, chances and consequences, including unstated choices. |
| Flip Points (ch02.it05) | A flip point is the value of an input at which the conclusion changes. |
| Sharing Risk and Hidden Common Causes (ch05.it05) | Spreading risk helps much less when one cause hits everything. |
| When the Average Will Not Settle (ch06.it04) | With very heavy tails, a running average can keep jumping instead of settling. |
| Reading Tail Summaries (ch06.it06) | "Exceeded 1% of the time" says nothing about *how far* beyond that the loss goes. |

> [!question] Entry Prediction  
> Once a year for 20 years you play a game. With 96% chance you collect a prize. With 4% chance you lose everything and are out for good. The most likely result of *every single year* is a win. What is your chance of still playing after 20 years: about 96%, 80% or 44%?

> [!check]- Answer & Why  
> About **44%**. You must survive every year, so the chances multiply: $0.96^{20} = 0.442$. The most likely outcome of one year says little about the whole run. As in Ruin and Repeated Exposure (ch05.it03), ruin is absorbing: later prizes cannot repair it.

### Conceptual Why + Worked Example

A memo usually describes one year, one project or one "expected" case. A **stress test** deliberately pushes on the plan to find where it breaks.

Picture an engineer who does not stop at the expected traffic, but loads a model bridge with heavier and heavier trucks.

<!-- tapestry-visual:start id=ch08.it03.v1 -->
![An engineer places a heavy toy truck on a model bridge while a partly hidden joint beneath the deck starts to crack. Smaller trucks that the bridge carried safely sit nearby.](Attachments/ch08_it03_v1.jpg)
*Carrying the expected load does not show where the structure breaks.*
<!-- tapestry-visual:end id=ch08.it03.v1 -->

The bridge is the plan, the **expected load** is the memo's likely scenario, the **heavier test load** is each stress, the **hidden weak joint** is something the plan quietly depends on, and the **first crack** is the point of ruin.

The analogy breaks in one important place. A physical test *discovers* how strong a joint really is. A paper stress test only shows what follows from the numbers you feed it, so those numbers need reasons.

#### The procedure

| Step | Action | Why it works |
| --- | --- | --- |
| 1. Ruin screen | Mark the **ruin line** (the loss you cannot recover from). Find every path that crosses it. | An average can hide a path that ends everything. |
| 2. Repeat | Compound the yearly ruin chance over the whole horizon. | Small chances accumulate. |
| 3. Common cause | Ask what single event could hit several "independent" parts. | Multiplying chances is only valid under independence. |
| 4. Tail-assumption check | Name what the memo assumes about very large losses, test it, then use a heavier tail. | Extreme cases carry much of the danger. |
| 5. Flip points under heavier tails | Find the input value at which the plan stops passing. | Your stress numbers are uncertain, so show how much they matter. |

Steps 1 and 2 together form the **ruin screen**. You also need a limit for how much ruin chance is tolerable. That limit is a value choice made before looking at results, ideally by those who bear the loss. It is not a mathematical fact.

#### The memo

> "Drop flood cover on our three riverside warehouses and save $800,000 a year. Each warehouse has a 4\% yearly chance of flooding, costing $4M. In the most likely year, nothing floods."

Added details: the horizon is 20 years, the cash reserve is $10M, savings are paid out to the owners each year, the reserve is restored before the next year, and the owners' limit is **at most a 2% chance of ruin over 20 years**.

**First, check what the memo gets right.**

- A year with no floods has chance $0.96^3 = 88.5\%$.
- Expected flood loss is $3 \times 0.04 \times 4 = 0.48$ million a year.
- Dropping cover therefore gains $320,000 a year *on average*, or $6.4M over 20 years if the firm keeps going.

*Rationale:* this is the strongest form of the case. Stress it only after you can state it fairly.

#### Steps 1 and 2: ruin screen

The ruin line is a one-year loss above $10M. Two floods cost $8M, so the firm survives. Three cost $12M, so it closes.

The memo treats the warehouses as independent, so the yearly ruin chance is $0.04^3 = 0.000064$. Over 20 years:

$$
1-(1-0.000064)^{20} \approx 0.13\%
$$

**Result: passes.** *Rationale:* repetition alone does not sink the plan, *if* independence holds.

#### Step 3: common cause

All three sit on one river. Test the harshest simple version: a regional storm, with a 4% yearly chance, floods all three together.

```mermaid
flowchart LR
  D["Decision: flood cover?"] -->|"Keep, pay $0.8M a year"| K["Flood loss covered if insurer pays"]
  D -->|"Drop, save $0.8M a year"| S(("Shared storm this year?"))
  S -->|"4%"| R["All 3 flood: $12M exceeds $10M reserve. RUIN"]
  S -->|"96%"| C["Firm continues"]
  C -.->|"next year, up to 20 years"| S
```

Each warehouse still floods 4% of the time, and expected loss is still $0.04 \times 12 = 0.48$ million. **The average has not moved.** But the 20-year ruin chance is now

$$
1-0.96^{20} = 55.8\%
$$

**Result: fails.** More than half of firms like this would close, so the *typical* firm is ruined even though the *average* calculation shows a gain. One firm lives through one sequence of years. It cannot collect the average of many firms. This is the non-ergodic trap.

**How much sharing is enough to fail?** The yearly ruin chance $p^*$ that just reaches the limit satisfies $1-(1-p^*)^{20} = 0.02$, so

$$
p^* = 1 - 0.98^{1/20} \approx 0.10\%
$$

That is about 1 year in 990. You do not need every flood to be shared. If roughly 1 flood in 40 comes from a storm that hits all three, the plan already fails.

#### Step 4: tail-assumption check

Suppose the author replies: "We will arrange guaranteed credit and raise the reserve to $24M, twice the worst case. We are 99\% confident no storm costs more than $12M."

Ask three questions.

**What is assumed?** A hard ceiling of $12M.

**Does the way losses arise support it?** A bell-shaped pattern suits a sum of many small, independent effects. A flood is one shared force, and losses can cascade: water cuts power, stock spoils, customers leave. That is grounds to test a fat tail.

**Has this confidence been earned?** Of the team's last 20 "99% confident" loss ceilings, 4 were exceeded. Their hit rate is 80%, not 99%. Confidence has not tracked accuracy.

Now use outside evidence. In a reference class of 20 shared floods at comparable firms, 5 cost more than the equivalent of $12M, which is 1 in 4. Apply a **power-law doubling rule**: each time the loss size doubles, divide the chance of exceeding it by a fixed number. Try two values, since you do not know which is right.

| A shared storm costs more than | Chance if ÷4 per doubling | Chance if ÷2 per doubling (heavier) |
| --- | --- | --- |
| $12M | 1/4 | 1/4 |
| $24M | 1/16 | 1/8 |
| $48M | 1/64 | 1/16 |
| $96M | 1/256 | 1/32 |
| $192M | 1/1,024 | 1/64 |

For contrast, a bell curve centred on $12M with a standard deviation of $2M would put $24M six standard deviations out, about 1 chance in a billion per storm. The ÷4 tail says 1 in 16. The choice of shape drives the answer.

With the $24M reserve:

| Tail | Yearly ruin chance | 20-year ruin chance | Against 2% limit |
| --- | --- | --- | --- |
| ÷4 | $0.04 \times \tfrac{1}{16} = 0.25\%$ | 4.9% | Fails |
| ÷2 | $0.04 \times \tfrac{1}{8} = 0.5\%$ | 9.5% | Fails |

#### Step 5: flip points under heavier tails

To pass, yearly ruin must stay below 0.10%. With storms at 4%, the share of storms exceeding the reserve must be below $0.10/4$, about **1 in 40**.

- Under ÷4, $24M fails and $48M passes, so the reserve flip point lies between them.
- Under ÷2, $96M fails and $192M passes. The flip point is at least twice as high as the ÷4 case could ever require.

Also, under an unlimited ÷2 tail the average loss never settles, so "$320,000 gain on average" loses its footing.

**Stress results:** repetition passes under independence; common cause fails; the enlarged reserve fails under both fatter tails. "Nothing floods in the most likely year" was true and did not protect the plan.

### Faded Example

> "Cancel the backup generators at our two server sites and save $450,000 a year. Each site has a 5\% yearly chance of a power failure costing $3M. The failures are independent."

Horizon 10 years; reserve $5M, restored yearly with savings paid out; limit **5% over 10 years**.

**Done for you**

- Expected loss is $2 \times 0.05 \times 3 = 0.30$ million, so the average gain is $150,000 a year.
- Only a double failure ($6M) crosses the ruin line.
- Under independence: $0.05^2 = 0.25\%$ a year and $1-0.9975^{10} = 2.5\%$ over 10 years. Passes.

> [!question] Fill the missing steps  
> **Common cause:** both sites use one power grid. A grid failure (3% a year) takes down both. Separately, each site has its own 2% yearly failure chance.
>
> - (a) What is each site's total yearly failure chance?
> - (b) What is the yearly chance both are down? (Treat a double failure as ruin.)
> - (c) What is the 10-year ruin chance, and does it pass?
>
> **Fatter tail:** the author raises the reserve to $12M. In a reference class, 1 in 5 grid failures costs more than $6M, and the chance halves with each doubling of size.
>
> - (d) Find the yearly and 10-year ruin chances.
>
> **Flip point:**
>
> - (e) Keeping that tail, what yearly grid-failure chance would push 10-year ruin to 5%?

> [!check]- Answer & Why
>
> - **(a)** $1-(0.97 \times 0.98) = 4.94\%$. A site stays up only if *both* causes miss it. This is close to the memo's 5%, so the memo could have the single-site figure right and still be badly wrong about the pair.
> - **(b)** $0.03 + 0.97 \times 0.02^2 = 3.04\%$. Add the grid path to the path with no grid failure but two separate ones.
> - **(c)** $1-(1-0.030388)^{10} \approx 26.6\%$. **Fails.** The shared cause made double failure about 12 times as likely.
> - **(d)** Exceeding $12M has chance $\tfrac15 \times \tfrac12 = \tfrac1{10}$ per grid failure. Yearly ruin is $0.03 \times 0.1 = 0.3\%$, and 10-year ruin is about 3.0\%. **Passes.** Two separate failures cost only $6M, which the new reserve covers.
> - **(e)** $p^* = 1-0.95^{1/10} \approx 0.51\%$ a year. Since ruin is one tenth of the grid-failure chance, the flip point is about **5.1%**, against an assumed 3%. A stress can show that a repaired plan survives, and by what margin.

### Boundary Conditions & Failure Modes

| Situation | How the procedure can mislead | What to do |
| --- | --- | --- |
| No path reaches ruin, even when losses repeat | Forcing a disaster story onto a small, recoverable bet | Say the ruin screen is clear; expected value may be a sound guide. |
| No defensible probability (deep uncertainty) | Invented figures look precise | Report flip points and say the chances are unknown. |
| An extreme tail with no mechanism or evidence | Any plan can be made to fail | Give a reason for the stress and try more than one tail. |
| A real, documented ceiling on loss | An unlimited power law overstates danger | Verify the ceiling, then stop the tail there. |
| Damage carries over between years | Restarting with a full reserve understates ruin | Track the reserve year by year, for example in a simulation loop. |
| The protection shares the cause | The insurer or backup fails in the same storm | Stress the protection too. |
| "It has never happened" | Zero observed failures is read as zero chance | Ask how many chances there were to observe one. |
| Only the proposal is screened | Keeping the old plan may also carry ruin | Screen every choice, including doing nothing. |

A failed stress rejects the plan *as specified*. A different choice, such as buying cover only for very large losses, might cap the downside. It needs its own screen.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> An events company runs two outdoor festivals on the same weekend on one coast.
>
> **Memo:** "Drop cancellation cover and save $150,000 a year. Each festival has an 8\% yearly chance of cancellation, costing $700,000, independently. We are 95% confident a fully cancelled weekend costs no more than $1.4M."
>
> **Facts:** horizon 5 years; reserve $1M, restored yearly with savings paid out; limit 5% over 5 years.
>
> - A tropical storm, 6% a year, cancels both. Each also has a separate 2% chance of cancellation for its own reasons.
> - Of the team's last 12 "95% confident" cost ceilings, 3 were exceeded.
> - In a reference class, 1 in 4 storm cancellations cost more than $1.4M. The chance halves with each doubling.
>
> Run all the stresses on the memo. Then test a revised $2.8M reserve and find its flip point for the storm chance.

> [!check]- Answer & Why  
> **The memo's case:** expected loss is $2 \times 0.08 \times 0.7 = 0.112$ million, an average gain of $38,000 a year. A year with no cancellation has chance $0.92^2 = 84.6\%$.
>
> **Repetition:** ruin needs both cancelled ($1.4M). $0.08^2 = 0.64\%$ a year gives 3.2% over 5 years. Passes, assuming independence.
>
> **Common cause:** both cancel with chance $0.06 + 0.94 \times 0.02^2 = 6.04\%$ a year, giving about 26.8% over 5 years. **Fails.**
>
> **Confidence check:** 9 of 12 ceilings held, a 75% hit rate against a claimed 95%. The sample is small, but 3 misses is far above the 0.6 expected. Do not treat $1.4M as a ceiling.
>
> **Revised reserve with a fat tail:** exceeding $2.8M has chance $\tfrac14 \times \tfrac12 = \tfrac18$ per storm. Yearly ruin is $0.06/8 = 0.75\%$, giving 3.7% over 5 years. **Passes.**
>
> **Flip point:** the yearly ruin limit is $1-0.95^{1/5} \approx 1.02\%$. The storm chance may rise to $1.02 \times 8 \approx 8.2\%$ before the plan fails. The margin over 6% is real but modest, and depends on the assumed tail.

> [!question] Transfer: no single blow can finish you  
> A charity's memo says: "Put the whole endowment in one venture each year. Half the time it multiplies our money by 1.8, half the time by 0.4. The average gain is 10% a year, and no single year can wipe us out."
>
> The charity must close permanently if its money falls below 20% of today's level. Look at 10 years. Does the plan pass? What changes if only a quarter of the money goes into the venture each year and the rest is held as cash?

> [!check]- Answer & Why  
> **The average is real:** $0.5 \times 1.8 + 0.5 \times 0.4 = 1.1$, and $1.1^{10} \approx 2.59$.
>
> **The typical path is not the average:** five good and five bad years give $1.8^5 \times 0.4^5 = 0.72^5 \approx 0.19$, below the 20% line. Paths with fewer good years end lower still, so at least half finish below it. **Fails.** The per-round growth factor is $\sqrt{0.72} \approx 0.85$.
>
> **Ruin can come early:** two bad years at the start leave $0.4^2 = 0.16$. That alone has a 25% chance, and closure is absorbing.
>
> **Quarter stake:** the yearly multipliers become 1.2 and 0.85. Since $1.2 \times 0.85 = 1.02$, the typical path grows to $1.02^5 \approx 1.10$. This removes the typical-path shrinkage, but a full ruin screen must still check bad runs, for instance by simulation.

### Retention Anchors

**Decision triggers**

| When the memo says | You ask |
| --- | --- |
| "In the most likely case..." | Which unlikely path ends the game? |
| "On average we gain..." | What happens to one player over the whole run? |
| "The chance of all failing is tiny" | What could make them fail together? |
| "Worst case" or "1-in-1,000" | Who set that, from what evidence, with what tail shape? |
| "We are 99% confident" | What was the hit rate of earlier 99% claims? |

**Invariants**

- Survival over $n$ independent, identical years is $(1-p)^n$.
- A common cause can leave the average unchanged while multiplying the ruin chance.
- A flip point depends on the tail shape you assumed, so state the two together.

**Error traps**

- Treating a fine most-likely scenario as a fine plan.
- Running each stress on the original plan and never re-testing the repair.
- Using a bell curve for losses driven by shared forces or cascades.
- Reading a stated confidence level as a measured accuracy.

## Writing a Defensible Verdict

## Writing a Defensible Verdict

### Advance Organizer

**Where you are.** You can now audit a memo's probabilities, stress-test it for ruin, and price new information. This unit turns those checks into **one page that someone else can act on**.

**What you bring:**

- **Auditing probabilities and evidence:** compare a claim with its base rate (how often it happens in similar cases), update on evidence, and do not count one source twice.
- **Stress-testing for ruin and tails:** check whether any path ends the game, and whether rare huge losses are more common than the memo assumes.
- **Utility and expected utility:** the same amount of money can matter more to one person than to another, especially when losing it hurts badly.
- **Value of information:** a test is worth buying only if its possible results could change what you do, by more than it costs.
- **Irreversibility and staged bets:** when a mistake cannot be undone, a small first step can beat a full commitment.

**The problem solved.** An analysis full of correct numbers can still leave the reader asking, "So what do I do, and when should I change my mind?"

### Entry Prediction

Rosa owns one bakery. A memo about opening a second one says:

> "70% chance we gain 200, otherwise we lose 200. The average is +80. We are confident. Sign the lease."

All amounts are in thousands, and all figures in this unit are invented for teaching. Rosa has 320 in cash and needs at least 60 to keep her first shop running.

> [!question] Predict before reading on  
> An audit lowers the success chance to 62.5%, so the average result is +50. You then learn that the lease has no limit on losses, and 1 in 10 failed second shops lose 300 instead of 200. The average falls only slightly, to about +46. **Should the verdict change? Why?**

> [!check]- Answer & Why  
> **Yes. As the lease stands, do not sign.** A loss of 300 leaves Rosa with 20, below the 60 she needs, so she loses the first shop too. That is an **absorbing state**: a position you cannot come back from.
>
> The average barely moved, from 50 to 46.25, because the bad case is rare. But an average describes many owners taken together. Rosa is one owner on one path, and one of her paths ends the business.

### Concrete-to-Abstract Model

#### Step 1: Ground the numbers

| Check | Calculation | Result |
| --- | --- | --- |
| Base rate: 40 of 100 similar second shops succeeded | prior odds 40:60 | 2:3 |
| A strong foot-traffic count appears in 75% of successes and 30% of failures | likelihood ratio 0.75 / 0.30 | 2.5 |
| Updated odds, then chance | (2/3) × 2.5 = 5/3, so 5/8 | **0.625** |
| Landlord says "lots of people walk by" | same source as the count | no extra update |
| Average result of signing, loss limited to 200 | 0.625 × 200 − 0.375 × 200 | **+50** |

The memo also said failure losses follow a bell-shaped pattern, with average 200 and standard deviation (typical spread) 20. A loss above 260 would then be a "3 standard deviations" event, about 1 failure in 740. The record shows 6 of the 60 failures losing about 300, which is **1 in 10**. The bell shape badly understates this tail.

So Rosa needs a **loss cap**: a written lease clause saying her total loss cannot exceed 200.

#### Step 2: See the structure

A weekend stall near the site costs 10. Assume it reads "good" for 80% of locations that would succeed and for 20% of those that would fail. Assume also that the cap is in place, and that waiting does not lose the site.

```mermaid
flowchart LR
  D{"Rosa chooses<br/>(loss capped)"}
  D -->|"Do nothing"| N["0"]
  D -->|"Sign now"| S(("Chance"))
  S -->|"0.625 succeeds"| S1["+200"]
  S -->|"0.375 fails"| S2["-200"]
  D -->|"Stall test, cost 10"| T(("Result"))
  T -->|"0.575 good"| G{"Then?"}
  T -->|"0.425 bad"| B{"Then?"}
  G -->|"Sign"| GC(("Chance"))
  G -->|"Stop"| GS["-10"]
  GC -->|"0.87 succeeds"| G1["+190"]
  GC -->|"0.13 fails"| G2["-210"]
  B -->|"Sign"| BS["average about -92"]
  B -->|"Stop"| B1["-10"]
```

Fold back from the right: signing now averages **+50**, while testing first averages **+75**. The test pays because a bad result changes what Rosa does.

#### Step 3: See where the verdict flips

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 285" role="img" aria-label="Success chance compared with flip points (svg_diagram)" font-family="sans-serif" font-size="13">  
 <title>Success chance compared with flip points (svg_diagram)</title>  
 <rect x="0" y="0" width="680" height="285" fill="`#ffffff`" />  
 <rect x="60" y="60" width="280" height="170" fill="`#fbe9e7`" />  
 <rect x="340" y="60" width="280" height="170" fill="`#e8f5e9`" />  
 <path d="M200,48 L200,40 L480,40 L480,48" fill="none" stroke="#222" stroke-width="2" />  
 <text x="340" y="28" text-anchor="middle" fill="#222">"Test first" is the best plan from 25% to 75%</text>  
 <text x="200" y="78" text-anchor="middle" fill="#222">signing today: average loss</text>  
 <text x="480" y="78" text-anchor="middle" fill="#222">signing today: average gain</text>  
 <line x1="340" y1="60" x2="340" y2="230" stroke="#222" stroke-width="2" stroke-dasharray="6 4" />  
 <text x="70" y="106" fill="#222">Today</text>  
 <line x1="284" y1="120" x2="467" y2="120" stroke="`#1565c0`" stroke-width="6" />  
 <circle cx="410" cy="120" r="7" fill="`#0d47a1`" />  
 <text x="410" y="104" text-anchor="middle" fill="#222">62.5%</text>  
 <text x="284" y="142" text-anchor="middle" fill="#222">40%</text>  
 <text x="467" y="142" text-anchor="middle" fill="#222">73%</text>  
 <line x1="405" y1="127" x2="232" y2="187" stroke="#555" stroke-width="1.5" marker-end="url(#ah)" />  
 <line x1="416" y1="126" x2="539" y2="186" stroke="#555" stroke-width="1.5" marker-end="url(#ah)" />  
 <text x="70" y="176" fill="#222">After test</text>  
 <circle cx="225" cy="190" r="7" fill="`#b71c1c`" />  
 <circle cx="547" cy="190" r="7" fill="`#1b5e20`" />  
 <text x="225" y="214" text-anchor="middle" fill="#222">bad: 29%</text>  
 <text x="547" y="214" text-anchor="middle" fill="#222">good: 87%</text>  
 <line x1="60" y1="230" x2="620" y2="230" stroke="#222" stroke-width="1.5" />  
 <g text-anchor="middle" fill="#222"><text x="60" y="248">0%</text><text x="200" y="248">25%</text><text x="340" y="248">50% flip</text><text x="480" y="248">75%</text><text x="620" y="248">100%</text><text x="340" y="273">Chance the second shop succeeds</text></g>  
</svg>

The blue bar is the plausible range: 40% if the foot count tells us nothing, about 73% if its likelihood ratio were 4 instead of 2.5. That range **crosses** the 50% flip point, so "sign or don't" is shaky today. It sits **inside** 25% to 75%, so "test first" is much sturdier.

#### Step 4: The invariant

Three new tools make up the verdict:

1. **Recommendation with stated flip points:** one action to take now, plus the input values at which a different action becomes better.
2. **Evidence that would change the verdict:** things someone can actually observe that would push an input past a flip point.
3. **Calibrated confidence statement:** a probability for a claim that can be checked by a date, with its plausible range and the track record behind it. "Calibrated" means that claims you label 60% come true about 60% of the time.

The pattern that stays the same:

> **Do X now. I believe Y at about p. Switch to Z if you observe E.**

### Worked → Faded Practice + Misconception Repair

#### Worked example: Rosa's one-page verdict

**1. Choice.** Get the loss cap of 200 in writing first. Then pay 10 for the stall test. Sign if the result is good; stay with one shop if it is bad. If the landlord refuses the cap, do not test and do not sign.

*Why this order:* without the cap, the answer is "no" whatever the stall shows, so the test would be worth nothing.

**2. Key assumptions and sources**

| Assumption | Source and strength |
| --- | --- |
| Base rate 40 in 100 | comparable second shops |
| Foot count likelihood ratio 2.5 | one study; a judgment call |
| Gain 200, capped loss 200 | Rosa's spreadsheet and the lease |
| Cash 320, minimum 60 | her accounts |
| Stall is right 80% of the time and adds new information | **weakest**: unproven, and may partly repeat the foot count |
| Rosa accepts average-based reasoning once ruin is ruled out | ask her; a very cautious owner may still refuse |

*Why:* the reader can attack a listed assumption. A hidden one goes unchallenged.

**3. Flip points** (change one input, hold the others)

| Input | Now | Verdict changes if | New action |
| --- | --- | --- | --- |
| Success chance | 62.5% | below 25% / above 75% | stop / sign without testing |
| Gain if it works | 200 | below 50 / above 400 | stop / sign without testing |
| Largest possible loss | 200 | above 250 | do not sign (ruin) |
| How often the stall is right | 80% | below about 68% | skip test, sign now with cap |
| Test fee plus cost of delay | 10 | above 35 | skip test, sign now with cap |

*Why 250:* after the test fee Rosa has 310, and she must keep 60. The 35 is the value of the test: 85 (average with its result, before the fee) minus 50 (signing now).

**4. Confidence.** "I put about a 6 in 10 chance (plausible range 4 to 7 in 10) on shop 2 making a profit by the end of year 3. I have no track record on lease decisions, so treat this as untested."

*Why:* it can be scored later with the **Brier score** (the squared gap between your probability and what happened, where 1 means it happened and 0 means it did not). Saying 0.625 scores 0.14 if the shop succeeds and 0.39 if it fails. Lower is better.

**5. What would change my mind.** A refused or reworded cap. A bad stall result. Rosa's cash falling below 270. A finding that the foot count was taken during a festival week.

*Why:* each item is observable. "Market conditions change" is not.

**6. Who bears the downside.** Rosa and the staff of shop 1. A consultant paid either way bears none of it.

Even a good verdict can end badly. After a good test, the shop still fails about 13 times in 100. That alone would not make the decision wrong: judge it by the information available when it was made.

#### Faded practice: Ben's delivery route

Ben can add a delivery route. It gains 90 if it works and loses 60 if it fails, with the loss capped at 60 by contract. The audited success chance is 0.55, so the average result is 0.55 × 90 − 0.45 × 60 = **+22.5**. He has 100 in cash and needs 25 to survive. A survey costs 8. It says "go" for 70% of routes that would succeed and 40% of routes that would fail.

> [!question] Finish the verdict
>
> 1. At what success chance does signing stop paying?
> 2. At what largest loss does ruin appear?
> 3. Is the survey worth 8?
> 4. Write the choice line with its flip points.

> [!check]- Answer & Why  
> **1.** Break-even chance = 60 / (90 + 60) = **0.40**.
>
> **2.** 100 − 25 = **75**. The average stays positive until the loss reaches 110, so the survival limit is reached first.
>
> **3.** "Go" leads to signing. After "stop", the chance is 0.165 / 0.435 = 0.38, below 0.40, so Ben would decline. Average with the survey, before its fee: 0.55 × 0.7 × 90 − 0.45 × 0.4 × 60 = 34.65 − 10.8 = 23.85. Its value is 23.85 − 22.5 = **1.35**, far below 8. **Do not buy it.** It rarely rules out enough bad routes to matter.
>
> **4.** "Sign now with the 60 cap. Do not sign if the success chance is below 0.40, the gain is below about 49, or the possible loss exceeds 75." Unlike Rosa, Ben should act without more testing.

#### Misconception repair

**"A good evaluation ends in an unconditional yes or no."** For Rosa, the same shop gets three different answers: stop (no cap), sign (cap and good test), or stop (cap and bad test). A bare "yes" hides which facts it depends on, so nobody knows when it has expired. A conditional verdict is not "it depends." It still names **one action now**, and the exact conditions for switching.

Three related traps:

| Tempting belief | Counterexample | Repair in your verdict |
| --- | --- | --- |
| The average outcome is what I will get | A repeated all-in bet multiplies money by 1.5 or 0.6, with equal chance. The average multiplier is 1.05, yet the typical per-round factor is √(1.5 × 0.6) ≈ 0.95, a shrinking path | Check ruin and the single path before quoting an average |
| A bell curve covers the extremes | Rosa's memo implied 1 in 740; the record showed 1 in 10 | State the largest loss that can be survived |
| Feeling sure means being right | A writer said "90% sure" 10 times and was right 6 times | Report the hit rate next to the confidence, and note that 10 cases is a small, noisy sample |

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Why does stating flip points make a verdict more useful than "Yes, the average is positive"? Include one limit of a flip point.

> [!check]- Answer & Why  
> A flip point links the action to the inputs it depends on. When new facts arrive, the reader can compare them with the threshold and know whether to switch, without redoing the whole analysis. It also shows which assumption deserves checking: one whose plausible range crosses the threshold.
>
> **Limit:** a flip point usually changes one input while holding the others fixed. Two inputs that each stay on the safe side can flip the choice together, especially if a common cause moves both.

> [!question] 2. Apply it to a new memo  
> A software firm's memo says: "We are 90% confident this large custom project will pay off. Accept." You find:
>
> - Of 100 similar projects, 30 paid off.
> - A successful paid trial is 3 times as likely for projects that pay off as for those that fail. This firm's trial succeeded.
> - As written: gain 400, loss 300. Offered alternative: gain 360, loss capped at 240.
> - Cash is 350; the firm needs 100 to survive.
> - The author's past "90%" claims came true 13 times in 20.
>
> Write a verdict with the choice, confidence, flip points for success chance and loss, and the most you would pay for more information about success.

> [!check]- Answer & Why  
> **Update:** prior odds 3:7, times 3, gives 9:7, so the chance is 9/16 ≈ **0.56**.
>
> **As written:** the average is +93.75, but failure leaves 50, below the 100 needed. **Reject it**, because a positive average does not repair ruin.
>
> **Capped version:** average = 0.5625 × 360 − 0.4375 × 240 = **+97.5**, and failure leaves 110. **Accept this version.**
>
> **Confidence:** "About 55 to 60% that it pays off, not 90%." The author's past 90% claims came true 65% of the time. This estimate rests on one base rate and one trial.
>
> **Flip points:** reject if the success chance is below 240 / 600 = **0.40** (for the trial, a likelihood ratio below about 1.56), or if the possible loss exceeds **250**.
>
> **Evidence that would change it:** the trial client turns out to be unlike real buyers, the cap has exceptions, or cash falls below 340 (the 240 loss plus the 100 minimum).
>
> **Information ceiling:** with perfect knowledge the average is 0.5625 × 360 = 202.5, so it is worth at most 202.5 − 97.5 = **105**. A real, imperfect test is worth no more than this. Because 0.40 lies between the base rate (0.30) and your estimate (0.56), checking the trial evidence comes first.

### Retention Anchors

**Core primitives**

- **Verdict page:** choice, assumptions, flip points, confidence, evidence that would change it, next information to buy, who bears the downside.
- **Sentence pattern:** *Do X now. I believe Y at about p. Switch to Z if you observe E.*

**Causal links**

- Flip point inside the plausible range → the choice is shaky → look for a cheap test or a staged step.
- A test result can change the action → the test can have value → buy it only if that value beats fee plus delay.
- A possible path to ruin → a positive average is not enough → cap the loss or decline.
- A dated, numerical claim → it can be scored → your future confidence can be corrected.

**Boundary conditions**

- Flip points are only as good as the tree: a missing option or outcome can overturn all of them.
- Under deep uncertainty (no well-founded probabilities), give ranges, compare worst cases and regrets, and favor steps you can reverse.
- A good outcome does not prove a good verdict, and a bad outcome does not prove a bad one.

## Capstone: Unseen Memos, No Scaffolding

## Capstone: Unseen Memos, No Scaffolding

### Advance Organizer

**Position.** This is the last unit. Each earlier tool arrived with a label saying which one to use. A real memo (a short written recommendation that asks someone to approve something) has no such label.

**Two skills are new:**

- **Transfer** is using a tool on a problem that looks unlike the one where you learned it. A forecast, a business bet and a public policy can share one underlying structure.
- **Unprompted method selection** is deciding which tools a memo needs when nobody names them, and which it does not need.

**Prerequisite refreshers**

- *Writing a Defensible Verdict:* state the recommendation, the numbers and their sources, the flip points (input values where the answer changes), and the evidence that would change your mind.
- *Choosing Without Trustworthy Odds:* when probabilities cannot be defended, compare choices by their worst case and by their worst regret (how far each falls short of the best choice in hindsight).

All memos and figures below are invented for practice.

> [!question] Entry Prediction  
> Each memo has a favorable calculation behind it. Before computing anything, name the **one check** most likely to overturn each.
>
> - **A (strategic bet):** "Reinvest the whole fund every year. The average return is +17.5% a year."
> - **B (forecast):** "I am 90% sure the supplier will deliver on time, so accepting the order pays on average."
> - **C (policy):** "A flood above our wall is a four-standard-deviation event. Do not raise the wall."

> [!check]- Answer & Why
>
> - **A:** Check the **time average**, meaning what one fund experiences as results multiply year after year. An average across many funds can rise while the typical single fund shrinks.
> - **B:** Check **calibration**, meaning whether this person's "90%" comes true about 90% of the time. A stated confidence is a claim that needs its own evidence.
> - **C:** Check the **tail assumption**. "Four standard deviations" means "very rare" only if floods follow a bell-shaped pattern.
>
> The calculations can be arithmetically correct in all three. The weak point is what each calculation assumes.

---

### Concrete-to-Abstract Model

#### A grounded case

> "We are sure the night-market stall will pay. On average it returns 30% a month. Put next month's rent into it."

This short memo already raises four separate questions.

| Phrase in the memo | Question it should trigger | Tool |
| --- | --- | --- |
| "We are sure" | How often has "sure" been right? | Track record, base rate |
| "On average" | Average across many stalls, or along one person's months? | Time average |
| "Rent" | Can one bad result end the game? | Ruin screen |
| "Put ... into it" | What else could be done, including nothing? | Decision tree |

No phrase says "use Bayes" or "check for ruin." You infer the tool from the **structure**: where the probabilities come from, how outcomes accumulate, and how bad the worst one can be.

#### The structure for any memo

```mermaid
flowchart TD
    A["Unseen memo"] --> B["List every option, including doing nothing"]
    B --> C{"Where does each probability come from?"}
    C -->|"Stated confidence"| D["Check track record and base rate"]
    C -->|"New evidence"| E["Update once per independent clue"]
    C -->|"No defensible source"| F["Payoff table: worst case and regret"]
    D --> G["Expected value of each option"]
    E --> G
    G --> H{"Do results compound, or can one end the game?"}
    F --> H
    H -->|"Yes"| I["Time average, ruin screen, stake size"]
    H -->|"No"| J{"Can one outcome dwarf the typical one?"}
    I --> J
    J -->|"Yes"| K["Rerun with a heavier tail"]
    J -->|"No"| L["Verdict, flip points, rival reading"]
    K --> L
```

#### The invariant

Whatever the memo's subject, a verdict is defensible only if it survives four tests:

1. **Honest inputs:** probabilities rest on records or evidence.
2. **The right average:** it matches how this decision-maker actually receives outcomes.
3. **An honest tail:** rare large outcomes have not been assumed away.
4. **A rival reading:** the strongest opposing conclusion from the same facts has been stated and answered.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: Memo A, the strategic bet

> "Commit our entire 100 M growth fund to the new cold-storage line, and recommit it every year. Success chance is 75%. Success grows the fund by 50%. Failure loses 80%. Expected value is positive. Approve."
>
> **Appendix:** 12 of 20 comparable launches succeeded. Our pilot succeeded. Pilots succeed for 80% of launches that later succeed and 40% of those that later fail. The pilot manager is enthusiastic.

Assume the same chance applies independently each year.

**Step 1. Classify and list options.** The same capital is recommitted, so results multiply. That calls for a time average. The options are: commit all, commit part, or keep the cash. *Why:* the memo offers only "approve," which hides two alternatives.

**Step 2. Audit the 75%.** The base rate is $12/20 = 0.60$, or odds of $1.5$ to $1$. The pilot's likelihood ratio (how much more often this evidence appears when the claim is true) is $0.80/0.40 = 2$.

$$
\text{posterior odds} = 1.5 \times 2 = 3 \quad\Rightarrow\quad p = \tfrac{3}{4} = 0.75
$$

*Why:* the 75% holds up. The manager's enthusiasm comes from the same pilot, so counting it again would be double counting.

**Step 3. Fold back the tree** (compute the average at the chance node).

$$
0.75 \times 150 + 0.25 \times 20 = 117.5 \text{ M}
$$

*Why:* expected value beats holding 100 M. A reader who stops here approves.

**Step 4. Follow one fund through time.** In a typical 8-year run at this success rate, there are 6 successes and 2 failures.

$$
1.5^6 \times 0.2^2 \approx 0.46
$$

The average across all possible funds is $1.175^8 \approx 3.63$. The typical fund loses more than half. *Why:* a few very lucky paths lift the average. Order does not matter, since multiplication gives the same result either way.

**Step 5. Size the stake.** Let part of the fund ride and keep the rest as cash. Over four typical years (3 successes, 1 failure), the yearly growth factor is the fourth root of (success factor)³ × (failure factor).

| Stake each year | Success factor | Failure factor | Average across funds | Typical single fund |
| --- | --- | --- | --- | --- |
| 0% | 1.00 | 1.00 | 1.000 | 1.000 |
| 25% | 1.125 | 0.80 | 1.044 | 1.033 |
| 44% | 1.22 | 0.648 | 1.077 | 1.042 (peak) |
| 100% | 1.50 | 0.20 | 1.175 | 0.906 |

**Average versus typical growth by stake (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 350" role="img" aria-label="(svg_diagram) Average growth rises in a straight line with stake size, while typical growth peaks near 44 percent and falls below break-even near 78 percent.">  
<title>(svg_diagram) Average versus typical yearly growth by stake</title>  
<line x1="70" y1="300" x2="590" y2="300" stroke="#888" stroke-width="1.5" />  
<line x1="70" y1="40" x2="70" y2="300" stroke="#888" stroke-width="1.5" />  
<line x1="70" y1="202.5" x2="590" y2="202.5" stroke="#888" stroke-width="1" stroke-dasharray="5 5" />  
<line x1="70" y1="202.5" x2="590" y2="60.3" stroke="`#2f7ed8`" stroke-width="3" />  
<polyline points="70,202.5 122,189.6 174,179.5 226,172.5 297.5,168.8 330,169.6 382,175 434,186.2 486,205 538,234 590,278.5" fill="none" stroke="`#d9534f`" stroke-width="3" />  
<circle cx="297.5" cy="168.8" r="5" fill="`#d9534f`" />  
<text x="297.5" y="152" fill="#888" font-size="13" text-anchor="middle">peak near 44%</text>  
<text x="575" y="52" fill="`#2f7ed8`" font-size="13" text-anchor="end">average across funds</text>  
<text x="515" y="275" fill="`#d9534f`" font-size="13" text-anchor="end">typical single fund</text>  
<text x="62" y="207" fill="#888" font-size="12" text-anchor="end">1.00</text>  
<text x="62" y="64" fill="#888" font-size="12" text-anchor="end">1.175</text>  
<text x="70" y="318" fill="#888" font-size="12" text-anchor="middle">0%</text>  
<text x="330" y="318" fill="#888" font-size="12" text-anchor="middle">50%</text>  
<text x="590" y="318" fill="#888" font-size="12" text-anchor="middle">100%</text>  
<text x="330" y="340" fill="#888" font-size="13" text-anchor="middle">share of fund staked each year</text>  
</svg>

Staking more always raises the blue line. The red line rises, peaks, then falls: this is overbetting.

**Step 6. Find the flip points.**

- Expected value turns negative below $p \approx 0.62$. The base rate alone (0.60) would fail, so the pilot carries the case.
- A full stake grows the typical fund only if $p$ is about 0.80 or higher.
- A 25% stake grows it only if $p$ is above about 0.65.

**Step 7. Verdict and rival reading.**

> **Verdict:** Reject the full recommitment. Stake at most 25% a year and re-estimate after each result. Stop if the estimate falls below 0.65.
>
> **Rival:** "The average is +17.5%. Holding back throws money away."
>
> **Answer:** That average is received by someone spread across many small, independent ventures. This is one fund reusing its own capital. If the memo showed genuine spreading across independent bets, the verdict would change.

The 25% sits below the 44% peak on purpose. It gives up little typical growth (1.033 against 1.042) and leaves room for an overestimated $p$.

*Not needed:* a heavy-tail rerun, because the memo caps the yearly loss at 80%. Whether that cap is real is still worth asking.

#### Faded practice 1: Memo B, the forecast

> "I am 90% sure the supplier delivers on time. Accept the order."
>
> **Appendix (thousands):** Accepting earns 40 if delivery is on time and loses 100 if late. A standby supplier can be reserved, giving +30 if on time and −20 if late. Of this forecaster's last 20 "90%" claims, 14 came true. Comparable contracts were on time in 12 of 24 cases.

Given: the options are decline (0), accept, or accept with standby. At the stated 90%, accept is worth $+26$ and standby $+25$.

> [!question] Complete the audit
>
> 1. What is the calibration gap?
> 2. Recompute both options using the forecaster's actual hit rate.
> 3. At what probability does plain accepting overtake standby?
> 4. Write the verdict and answer one rival reading.

> [!check]- Answer & Why
>
> 1. The hit rate is $14/20 = 70\%$, so the gap is $90 - 70 = 20$ points of overconfidence.
> 2. Accept: $0.7 \times 40 - 0.3 \times 100 = -2$. Standby: $0.7 \times 30 - 0.3 \times 20 = +15$.
> 3. Set $40p - 100(1-p) = 30p - 20(1-p)$. This gives $90p = 80$, so $p \approx 0.89$.
> 4. **Verdict:** accept **with** standby. It also stays positive at the 50% base rate $(+5)$, and beats declining whenever $p > 0.40$.
>
> **Rival:** "Twenty claims is a small sample. The true rate could still be near 90%."  
> **Answer:** It is a small, noisy sample. But plain accepting wins only above 89%, and at exactly 90% its advantage is just 1. The possible gain from skipping standby is small and the possible loss is large.
>
> **Why this works:** the forecaster's confidence is replaced by evidence about that confidence, then the choice is tested across the plausible range.

#### Faded practice 2: Memo C, the policy

> "Our wall stops floods up to 4 m. Annual peaks average 2.0 m with a standard deviation of 0.5 m, so exceeding 4 m is a four-standard-deviation event, about 1 year in 31,600. No flood has topped 4 m in 40 years. Do not spend 30 M raising the wall to 6 m."
>
> **Appendix:** A hydrologist's fit to comparable rivers gives a yearly chance of exceeding height $h$ metres of $0.04 \times (3/h)^3$. Overtopping causes 200 M of damage. The planning period is 50 years.

> [!question] Audit it unaided up to the verdict
>
> 1. What does the hydrologist's fit give for 4 m and for 6 m?
> 2. Does the 40-year record separate the two models?
> 3. Build the 50-year cost table for "keep" and "raise" under both models. Ignore that later money is worth less than money now.
> 4. Apply worst case and worst regret, find the flip point, and state the verdict.

> [!check]- Answer & Why  
> **1.** For 4 m: $0.04 \times (3/4)^3 \approx 1.69\%$ a year. For 6 m: $0.04 \times (1/2)^3 = 0.5\%$. The bell model gives about $0.003\%$ for 4 m. This is a **fat tail**: extremes stay far more likely than a bell curve predicts.
>
> **2.** No. Even under the heavier tail, 40 years with no overtopping has probability $(1 - 0.0169)^{40} \approx 0.51$. A clean record is roughly a coin flip.
>
> **3.** Expected 50-year cost in M, including construction:
>
| Choice | Bell model | Heavy tail |
| --- | --- | --- |
| Keep 4 m | 0.3 | 168.75 |
| Raise to 6 m | 30 | 80 |
>
> **4.** Worst cost: keep 168.75, raise 80. Worst regret: keep $168.75 - 80 = 88.75$, raise $30 - 0.3 = 29.7$. Both rules say **raise**.
>
> **Flip point:** raising repays 30 M if it lowers the yearly overtopping chance by at least $30/(200 \times 50) = 0.3$ points. The fit says about 1.19 points, roughly four times the threshold.
>
> **Verdict:** raise the wall. Under the heavy tail, the chance of at least one overtopping in 50 years falls from about 57% to 22%. It does not reach zero, so keep emergency plans.
>
> **Rival:** "The comparison rivers may not resemble ours."  
> **Answer:** That is the right challenge, and it would change the verdict if local evidence showed the drop in yearly risk is below 0.3 points. The bell fit to ordinary years cannot show this.

#### Misconception repair: "Expected value settles every high-stakes decision"

It is tempting because expected value gives one clean number, and for many small, repeated, independent, survivable bets it is an excellent guide. The three memos break it in three different ways.

| Memo | What the first calculation said | What it assumed | Why that failed |
| --- | --- | --- | --- |
| A | Commit everything | The fund receives the average | One compounding path is **non-ergodic**: its time average differs from the average across funds |
| B | Accept the order | 90% confidence means 90% accuracy | The record showed 70% |
| C | Keep the wall | Floods follow a bell curve | The verdict reverses under a heavier tail |

The repair is **not** to discard expected value. You used it in all three. Treat it as one station in the audit: check what goes into it, and whether that average is what the decision-maker will actually live through.

---

### Exit Check (Production & Transfer)

> [!question] Part 1: Causal explanation  
> In your own words, explain how a memo can contain a correct expected-value calculation and still recommend the wrong action. Give three distinct causes.

> [!check]- Answer & Why
>
> - **Wrong average:** results compound along one path, and large losses drag the typical outcome below the average across paths. Ruin, an absorbing state, ends later opportunities altogether.
> - **Wrong probability:** confidence, a neglected base rate or double-counted evidence distorts the input. The arithmetic faithfully passes the error on.
> - **Wrong shape:** a thin-tailed model assigns almost no chance to a large event that a fat-tailed one treats as realistic.
>
> Also valid: an omitted alternative, such as a standby supplier or a partial stake. The best option cannot be chosen if it was never listed.

> [!question] Part 2: Novel memo, no scaffolding  
> Write a full verdict with a rival reading.
>
> > "All 40 farms in our cooperative should plant all their land with a new seed, every season. The vendor, having seen our test plot, is 95% sure of a good season. A good season multiplies a farm's wealth by 1.4 and a bad one by 0.2. The average is strongly positive."
> >
> > **Appendix:** In regional trials, 35 of 50 new varieties did well. Our test plot did well. Test plots do well for 90% of good varieties and 45% of poor ones. Of the vendor's last 20 "95% sure" claims, 15 came true.

> [!check]- Answer & Why  
> **Classification:** a repeated, compounding stake with a doubtful stated confidence and a shared cause. Options are none, part or all of the land.
>
> **Probability:** the prior odds are $35:15 = 7/3$. The test plot's likelihood ratio is $0.90/0.45 = 2$. Posterior odds are $14/3$, so $p = 14/17 \approx 0.82$. Do not add the vendor's claim as a second clue: it follows from seeing the same plot. The vendor's 75% record is a useful stress value.
>
> **Expected value:** $(14 \times 1.4 + 3 \times 0.2)/17 \approx 1.19$. It favors planting.
>
> **Time average:** over 17 typical seasons (14 good, 3 bad), $1.4^{14} \times 0.2^3 \approx 0.89$. Planting everything shrinks the typical farm despite the +19% average.
>
> **Stake:** with one third of the land, the factors are about 1.133 and 0.733. The same 17 seasons multiply wealth by about 2.3. At the stress value of 0.75, $1.133^3 \times 0.733 \approx 1.07$ over four seasons, so it still grows.
>
> **Common cause:** all 40 farms use one seed, so they fail together. Their number provides no pooling.
>
> **Verdict:** plant about one third now, then update on the results. Reduce it if $p$ falls below about 0.71. Plant none below about 0.67, where expected value turns negative. Shrink further if quality is fixed across seasons (one bad variety would fail repeatedly) or if a loss could force a farm to close.
>
> **Rival:** "The vendor is 95% sure, and at 95% planting everything grows the typical farm strongly."  
> **Answer:** The second clause is true, which is why the input matters. The vendor's record supports about 75%, and at 75% a full planting shrinks the typical farm sharply: $1.4^3 \times 0.2 \approx 0.55$ over four seasons.
>
> **Evidence that would change the verdict:** more independent local plots, several seasons of results, or members' land split across varieties that do not fail together.

---

### Retention Anchors

**Core primitives**

- Options, including doing nothing and doing part.
- Probability source: record, base rate, evidence, or none defensible.
- Expected value: the average across possible paths.
- Time average: the typical growth along one compounding path.
- Tail shape: how quickly extreme outcomes become rare.
- Verdict: recommendation, flip points, changing evidence, rival answered.

**Causal edges**

- Results multiply → large losses drag down the typical path → a positive average can accompany shrinkage.
- Larger stake → higher average, but typical growth eventually peaks and falls.
- Unchecked confidence → wrong probability → wrong expected value.
- Thin-tail model → extreme risk understated → protection looks wasteful.
- Shared cause → failures arrive together → more participants do not mean diversification.

**Boundary conditions**

- Expected value is a strong guide when bets are small, numerous, independent and survivable, with trustworthy probabilities.
- A clean record does not show that a rare event is impossible.
- When probabilities cannot be defended, use payoff tables, staged commitment and limits on the downside.
- A growth-optimal stake is only as reliable as the probability behind it.

**One-line recall:** *Who gets this average, where did these odds come from, how bad can it get, and what would the strongest opponent say?*

## Chapter 8 Synthesis: Auditing High-Stakes Memos Unaided

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Memo recommends an action"] --> B["Rebuild the decision:<br/>all, part, nothing;<br/>who pays, who can recover"]
    B --> C["Ledger:<br/>where each number came from"]
    C --> D["Probability as a range:<br/>base rate plus evidence"]
    D --> E["Expected value<br/>and flip points"]
    B --> F["Ruin test:<br/>repetition, compounding,<br/>shared causes, tails"]
    D --> F
    E --> G{"What can break<br/>the choice?"}
    F --> G
    G -->|"Flip point inside range"| H["Cheap test<br/>or staged step"]
    H -->|"Result updates the odds"| D
    G -->|"Path to ruin"| I["Cap the loss<br/>or decline"]
    I -->|"Re-test the repair"| F
    G -->|"Neither"| J["Verdict: action, odds,<br/>flip points, downside bearer"]
    J --> K["Score the dated claim later"]
    K -->|"Corrects future confidence"| D
```

### Side-by-Side Discrimination Table

| A vs B | Use A when | Use B when | Failure if confused |
| --- | --- | --- | --- |
| **Expected value** vs **time average** | Bets are small, numerous, independent and survivable | One party's results compound across rounds | A positive average hides a shrinking typical path |
| **Stated confidence** vs **hit rate** | Recording what the forecaster claims | Deciding how much weight the claim earns | A firm tone becomes a probability |
| **Detection rate** vs **chance given a flag** | Asking how often bad cases get flagged | Asking how often flagged cases are bad | False alarms and the base rate vanish |
| **Independent failures** vs **shared cause** | Nothing important links the failures | One event can hit several at once | Multiplying small chances makes ruin look nearly impossible |
| **Thin tail** vs **fat tail** | Evidence shows extremes fade very quickly | Cascades or shared forces can produce huge outcomes | Protection looks wasteful until it is needed |
| **Probability range** vs **deep uncertainty methods** | Each end of the range has a reason | No probabilities can be defended | Invented precision drives the verdict |
| **Flip point** vs **best estimate** | Finding what would change the action | Stating what you currently believe | The memo never shows how fragile it is |
| **Decision quality** vs **outcome quality** | Judging what was knowable at the time | Recording what happened, for later scoring | Lucky bad choices get repeated |

### Interleaved Practice Set

> [!question] Problem 1: The flagged supplier  
> A memo says: "Our screen catches 90% of bad suppliers. It flagged this one, so it is 90% likely to be bad. Drop it."
>
> About 5% of suppliers are bad, and the screen flags 10% of good ones. Keeping a bad supplier loses 400,000. Dropping any supplier costs 100,000. An audit costs 20,000, causes no harmful delay, and (assume) is always right.
>
> What should be done?

> [!check]- Answer & Why  
> **Count 1,000 suppliers.** 50 are bad and 45 of them are flagged. 950 are good and 95 of them are flagged. So the chance of bad given a flag is 45 / 140, about **32%**, not 90%.
>
> **Compare expected losses.**
>
> - Keep: 0.321 × 400,000 ≈ 128,600
> - Drop: 100,000
> - Audit, then drop only if bad: 20,000 + 0.321 × 100,000 ≈ **52,100**
>
> **Verdict:** audit first.
>
> **Why:** without the audit, dropping beats keeping because 32% is above the flip point of 100,000 / 400,000 = 25%. The memo's action beats keeping, but its reasoning is wrong and it left out the best of these options.

> [!question] Problem 2: The treasury loop  
> "Each round, our venture gains 50% or loses 40%, with equal odds. The average is +5%, so we should reinvest the whole treasury every round." The treasury also funds payroll.
>
> Audit the claim. Compare staking all, half and a quarter.

> [!check]- Answer & Why
>
| Stake | Win / loss multiplier | Average per round | Typical growth per round |
| --- | --- | --- | --- |
| All | 1.50 / 0.60 | +5% | √0.90 − 1 ≈ **−5.1%** |
| Half | 1.25 / 0.80 | +2.5% | √1.00 − 1 = **0%** |
| Quarter | 1.125 / 0.90 | +1.25% | √1.0125 − 1 ≈ **+0.6%** |
>
> After five wins and five losses, the all-in treasury holds 0.9⁵ ≈ 59% of its start.
>
> **Verdict:** reject all-in. Of these three, a quarter has the best typical growth. Set a payroll reserve aside first, and ask where "equal odds" came from.
>
> **Why:** results multiply, so the average across many possible treasuries is not what one treasury typically experiences.

> [!question] Problem 3: Three sites, one update  
> "Each of our three sites fails in a given year with 2% probability. All three failing is 0.02³, which is negligible. Six clean years confirm it."
>
> You learn that a bad software update reaching all sites has about a 1% annual chance of taking all three down. The 2% per-site figure already includes this. What changes over 10 years?

> [!check]- Answer & Why  
> **The memo's model:** 0.02³ = 0.000008 per year, or about 0.008% over 10 years.
>
> **With the shared cause:** the annual chance of losing all three is about 1%, roughly 1,250 times higher. Over 10 years it is 1 − 0.99¹⁰ ≈ **9.6%**.
>
> **The clean record:** at 1% per year, six clean years happen about 0.99⁶ ≈ 94% of the time. They are expected even if the danger is real.
>
> **Repair:** stagger updates, keep a rollback path, and consider one site on a separate system. Then ask what the repaired sites still share.
>
> **Why:** the same 2% average per site can carry very different joint risk.

> [!question] Problem 4: The confident launch  
> A director is "90% confident" demand will be high. Of 20 earlier calls she made at 90%, 12 came true.
>
> A full launch gains 800 if demand is high and loses 500 if low. A half launch gains 400 or loses 250. Not launching changes nothing, assuming current business continues. The firm fails if it loses more than 450.
>
> Write the verdict.

> [!check]- Answer & Why  
> **Odds:** use about 60% as a starting estimate. A range of 40% to 80% is a judgment call, reflecting only 20 calls and doubt about how similar they were to this one.
>
| Option | Expected value at 60% | Worst case |
| --- | --- | --- |
| Full | +280 | −500, firm fails |
| Half | +140 | −250, firm survives |
| None | 0 | 0 |
>
> **Flip point:** both launches beat doing nothing on average above 500 / 1,300 ≈ 38%.
>
> **Verdict:** *Launch at half scale now. I believe demand will be high at about 0.6. Stop if early sales show low demand.* The team and owners bear up to 250 of loss.
>
> **What would change it:** evidence putting demand below 38% means do not launch. A loss cap that keeps a full launch survivable would reopen that option. Agree in advance what "low early sales" means, with a number and a date.
>
> **Why:** correcting the overconfidence does not reverse the sign of the expected value. The full launch fails on survival.

### Novel Transfer Challenge

> [!question] The fish pond cooperative  
> Forty households share one water source. Each now raises a fish strain that multiplies its working capital by 1.10 per season (treat this as reliable).
>
> A memo proposes that **everyone switch entirely** to a new strain:
>
> - A normal season multiplies capital by 1.50.
> - A disease season multiplies it by 0.20.
> - The hatchery is "95% confident" disease risk is only 10% per season, citing two clean seasons.
> - "The average multiplier is 1.37, and with 40 households the risk is spread."
>
> A household whose capital falls below half its current level cannot restock. You may assume a household can divide its capital between the strains.
>
> Audit the memo and write a verdict.

> [!check]- Answer & Why  
> **1. Real decision.** The options include switching nothing, a quarter, half or everything. Households bear the loss and may not recover.
>
> **2. Probability.** "95% confident" is not a track record. Even if the true risk were 20%, two clean seasons would occur 0.8² = 64% of the time. Treat 5% to 30% as an illustrative range until there are records from comparable ponds.
>
> **3. Spreading.** The households share water and would share a strain. Disease could reach all 40 together, so their number alone does not diversify it.
>
> **4. Ruin.** Under a full switch, one disease season leaves 0.20, so the household is out. At 10% per season, with independent seasons, the chance of at least one in five seasons is 1 − 0.9⁵ ≈ **41%**. The 1.37 average hides this.
>
> **5. Compare shares.**
>
| Share switched | Normal / disease | Average at 10% | Consecutive disease seasons survived |
| --- | --- | --- | --- |
| None | 1.10 / 1.10 | 1.10 | Not affected |
| Quarter | 1.20 / 0.875 | 1.17 | 5 |
| Half | 1.30 / 0.65 | 1.24 | 1 |
| All | 1.50 / 0.20 | 1.37 | 0 |
>
> The survival column starts from current capital with no good seasons in between.
>
> **6. Flip point.** For a quarter share, typical growth beats the old strain when disease risk is below about **28%**. This solves 0.72 × 1.2 and 0.28 × 0.875 as a weighted geometric mean of about 1.10. The top of the range, 30%, is just past it, so the case is not airtight.
>
> **Defensible verdict:** *Do not switch everything. Trial at most a quarter share in a few separated ponds. I believe seasonal disease risk is somewhere from 5% to 30%. Stop if disease appears, and expand only after records from more seasons and comparable farms support it.*
>
> **What would change it:** evidence of risk above about 28%, disease persisting between seasons, or spread into the old strain would argue for not switching. The last would break the assumed reliable 1.10.
>
> **Strongest rival:** "A small trial gives up income that poor households need now." That is a real cost. The answer is that a full switch risks their ability to earn in any later season.
>
> **Why:** this needs the whole chapter: options, the source of the odds, a shared cause, compounding with a ruin threshold, and a flip point.

