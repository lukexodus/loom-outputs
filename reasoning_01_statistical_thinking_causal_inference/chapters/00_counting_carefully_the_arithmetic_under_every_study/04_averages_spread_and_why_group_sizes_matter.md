## Averages, Spread, and Why Group Sizes Matter

### Advance Organizer

**Where you are:** Chapter 0, *Counting Carefully*. You can already turn counts into shares. This unit asks what happens when you **combine** groups.

**Refreshers:**

- **Shares and rates (ch00.it01):** always ask "out of how many?" A share is the count that did something divided by the group it came from.
- **Rearranging an equation:** to find one unknown, do the same operation to both sides until the unknown stands alone.

**Problem solved:** Reports often squeeze many people into one number. That number can hide how different the people were, or how unequal the groups were.

> [!question] Entry Prediction  
> A school newsletter reports:
>
> - Morning section: 18 of 20 students passed (90%).
> - Evening section: 48 of 80 students passed (60%).
> - Headline: **"Our overall pass rate is 75%."**
>
> Before calculating, is the true overall rate exactly 75%, closer to 90%, or closer to 60%? Why?

> [!check]- Answer & Why  
> It is **closer to 60%**. In total, $18 + 48 = 66$ students passed out of $20 + 80 = 100$, which is **66%**.
>
> *Why:* 80 of the 100 students were in the evening section, so its results make up most of the overall figure. The headline treated 20 students as if they counted as much as 80.

### Concrete-to-Abstract Model

#### 1. The average: an equal split

Five customers at Help Desk A wait 9, 10, 10, 10 and 11 minutes.

The **average** (also called the **mean**) is the total divided by the number of values:

$$
\text{average} = \frac{9+10+10+10+11}{5} = \frac{50}{5} = 10 \text{ minutes}
$$

Think of it as pooling all the waiting time and dealing it out equally.

#### 2. Spread: how far values sit from the average

Help Desk B's five customers wait 2, 3, 3, 4 and 38 minutes. The total is also 50, so the average is also 10.

**Spread** describes how scattered the values are around the average. Two simple ways to see it are the lowest and highest values, and the average distance from the average. Distance ignores direction, so 8 below and 8 above both count as 8.

|  | Desk A | Desk B |
| --- | --- | --- |
| Waits (minutes) | 9, 10, 10, 10, 11 | 2, 3, 3, 4, 38 |
| Average | 10 | 10 |
| Lowest to highest | 9 to 11 | 2 to 38 |
| Distances from 10 | 1, 0, 0, 0, 1 | 8, 7, 7, 6, 28 |
| Average distance | $2 \div 5 = 0.4$ | $56 \div 5 = 11.2$ |

The average is a **balance point**. At Desk B, the distances below it ($8+7+7+6 = 28$) exactly balance the one distance above it (28).

Notice that **nobody at Desk B waited 10 minutes**. One very long wait pulled the average above what four of the five people experienced.

#### 3. A pass rate is also an average

Return to the morning section. Write 1 for each pass and 0 for each fail. You get eighteen 1s and two 0s:

$$
\text{average} = \frac{18}{20} = 0.90 = 90\%
$$

So a share is an average of yes-or-no results. No individual student "passed 90%". Each one passed or did not.

This also shows how to combine groups: **go back to the totals**.

| Section | Passed | Students | Pass rate |
| --- | --- | --- | --- |
| Morning | 18 | 20 | 90% |
| Evening | 48 | 80 | 60% |
| **Combined** | **66** | **100** | **66%** |

Add the passes and add the students. **Do not add or average the percentages.**

```mermaid
flowchart TD
    A["Morning: 18 passed out of 20"] --> P["Add the passes: 66"]
    B["Evening: 48 passed out of 80"] --> P
    A --> N["Add the students: 100"]
    B --> N
    P --> R["Divide: 66 / 100 = 66%"]
    N --> R
    S["Shortcut: midpoint of 90% and 60% = 75%"] -. "ignores group sizes" .-> X["Wrong overall rate here"]
```

#### 4. The balance beam: a weighted average

Picture each group as a block sitting at its pass rate. A block's size stands for its number of students. The overall rate is where the beam balances.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 230" role="img" aria-label="Balance beam with 80 students at 60 percent and 20 students at 90 percent, balancing at 66 percent" style="max-width:100%;height:auto;font-family:sans-serif;font-size:13px">  
 <title>Balance-beam picture of a weighted average (svg_diagram)</title>  
 <line x1="60" y1="120" x2="560" y2="120" stroke="currentColor" stroke-width="4" />  
 <rect x="60" y="48" width="80" height="70" fill="currentColor" fill-opacity="0.2" stroke="currentColor" />  
 <rect x="500" y="83" width="40" height="35" fill="currentColor" fill-opacity="0.2" stroke="currentColor" />  
 <text x="100" y="38" text-anchor="middle" fill="currentColor">80 students</text>  
 <text x="520" y="73" text-anchor="middle" fill="currentColor">20 students</text>  
 <text x="100" y="140" text-anchor="middle" fill="currentColor">60%</text>  
 <text x="520" y="140" text-anchor="middle" fill="currentColor">90%</text>  
 <polygon points="184,123 168,150 200,150" fill="currentColor" />  
 <text x="184" y="168" text-anchor="middle" fill="currentColor">66%: balances</text>  
 <line x1="310" y1="105" x2="310" y2="150" stroke="currentColor" stroke-dasharray="5 4" />  
 <text x="340" y="168" text-anchor="middle" fill="currentColor">75%: midpoint, tips left</text>  
 <line x1="100" y1="192" x2="184" y2="192" stroke="currentColor" />  
 <line x1="184" y1="192" x2="520" y2="192" stroke="currentColor" />  
 <line x1="100" y1="185" x2="100" y2="199" stroke="currentColor" />  
 <line x1="184" y1="185" x2="184" y2="199" stroke="currentColor" />  
 <line x1="520" y1="185" x2="520" y2="199" stroke="currentColor" />  
 <text x="142" y="214" text-anchor="middle" fill="currentColor">6 points</text>  
 <text x="352" y="214" text-anchor="middle" fill="currentColor">24 points</text>  
</svg>

The beam balances because **size × distance** matches on both sides: $80 \times 6 = 480$ and $20 \times 24 = 480$.

A **weighted average** lets each group count in proportion to its size. The group's share of all people is called its **weight**:

$$
\text{combined rate} = \frac{\text{successes}_1 + \text{successes}_2}{\text{people}_1 + \text{people}_2}
$$

$$
= (\text{weight}_1 \times \text{rate}_1) + (\text{weight}_2 \times \text{rate}_2)
$$

For the school, $(0.20 \times 90\%) + (0.80 \times 60\%) = 18\% + 48\% = 66\%$.

Here "success" only means the thing being counted. It could be a pass, a complaint or an illness.

**The invariants (things that always hold when each person is in exactly one group):**

1. The combined rate lies between the lowest and highest group rates.
2. With two groups, it leans toward the larger one.
3. It equals the midpoint only if the two groups are the same size or have the same rate.

### Worked → Faded Practice + Misconception Repair

#### Worked example: a flip in an A/B report

An **A/B report** shows results for two versions of something, here two checkout pages.

| Visitors on | Page A: bought / visitors | Page B: bought / visitors |
| --- | --- | --- |
| Laptop | 60 / 100 = **60%** | 450 / 900 = **50%** |
| Phone | 180 / 900 = **20%** | 10 / 100 = **10%** |
| **All** | 240 / 1,000 = **24%** | 460 / 1,000 = **46%** |

**Step 1: Read within each device.** A is ahead on laptops (60% vs 50%) and on phones (20% vs 10%).  
*Why:* each of these lines looks at visitors using the same kind of device.

**Step 2: Combine using totals.** A has $240 / 1{,}000 = 24\%$. B has $460 / 1{,}000 = 46\%$.  
*Why:* each overall rate needs its own total buyers and total visitors.

**Step 3: Check the weights.** A's visitors were 90% phone users. B's visitors were 90% laptop users.  
*Why:* this tells you which end of the beam each overall rate is pulled toward.

**Step 4: Explain the flip.** Laptop visitors bought at higher rates on both pages. B's overall rate is mostly laptop results, while A's is mostly phone results.

**Verdict:** "B converts better, 46% to 24%" is correct arithmetic but a poor way to judge the pages, because their visitor mixes differ sharply. This kind of flip is known as **Simpson's paradox**. These counts alone also do not settle whether switching pages would change what people buy.

#### Faded example: your turn

> [!question] Faded Step  
> A driving school reports first-try passes:
>
| Class | Passed | Students | Rate |
| --- | --- | --- | --- |
| Weekday | 24 | 30 | 80% |
| Weekend | 66 | 120 | 55% |
>
> 1. Which rate will the overall figure lean toward, and why?
> 2. Calculate the overall rate from totals.
> 3. Check it using weights.
> 4. **Run it backwards:** next term there are again 150 students, with the same class rates, and the overall rate is 70%. How many were in the weekday class?

> [!check]- Answer & Why
>
> 1. Toward **55%**, because the weekend class is four times as large.
> 2. $(24 + 66) / (30 + 120) = 90 / 150 = 60\%$.
> 3. $(0.20 \times 80\%) + (0.80 \times 55\%) = 16\% + 44\% = 60\%$. The weights are $30/150$ and $120/150$.
> 4. Let $w$ be the number of weekday students. 70% of 150 is 105 passes, so:
>
> $$
> 0.80w + 0.55(150 - w) = 105
> $$
>
> This gives $0.25w + 82.5 = 105$, then $0.25w = 22.5$, so $w = 90$.
>
> *Why it makes sense:* the overall rate is now closer to 80% than to 55%, so the weekday class must be the larger one (90 against 60). The class rates stayed the same. Only the mix changed.

#### Misconception repair

**"The overall rate is always the midpoint of the group rates."**

The school example gave 66%, not 75%. Now make both sections ten times bigger: $180/200$ and $480/800$. The overall rate is $660/1{,}000$, **still 66%**. More people in the same mix do not move it toward the midpoint. A big total does not repair a lopsided mix.

**"The average describes what happens to each typical individual."**

At Help Desk B, the average wait was 10 minutes, yet four people waited 4 minutes or less and one waited 38. An average describes the **group's total shared equally**. It may match no one. Ask for the spread before you picture a person.

### Exit Check (Production & Transfer)

> [!question] Part 1: Explain the mechanism  
> In your own words, why does a combined rate lean toward the larger group? Use the words "total" and "people".

> [!check]- Answer & Why  
> A strong answer: *The combined rate is total successes divided by total people. The larger group supplies more of the people in that total, so its rate applies to a bigger part of the whole.*
>
> *Why this matters:* if your answer only says "bigger groups matter more", add the link to the totals. That link is what lets you calculate the result.

> [!question] Part 2: Judge an unseen headline  
> A shop announces: **"Complaints down from 8.4 to 4.8 per 100 orders. Our service improved!"**
>
|  | Last year: complaints / orders | This year: complaints / orders |
| --- | --- | --- |
| Online | 80 / 800 | 24 / 200 |
| In store | 4 / 200 | 24 / 800 |
>
> 1. Check the overall figures.
> 2. What happened within each channel?
> 3. What would this year's overall rate be with last year's mix of 800 online and 200 in-store orders?
> 4. Does the headline's conclusion hold?

> [!check]- Answer & Why
>
> 1. Last year: $84/1{,}000 = 8.4$ per 100. This year: $48/1{,}000 = 4.8$ per 100. The arithmetic is correct.
> 2. **Both got worse.** Online rose from 10% to 12%. In store rose from 2% to 3%.
> 3. Online: 12% of 800 = 96. In store: 3% of 200 = 6. The total is $102/1{,}000 = 10.2$ per 100, which is **higher** than 8.4.
> 4. **No.** The overall rate fell because orders moved toward the store, where complaints were less common.
>
> *Why step 3 helps:* it holds the mix still, so the difference between 8.4 and 10.2 reflects only the changes in the channel rates. It does not tell you *why* those rates rose.

> [!question] Part 3: Look behind an average  
> You need a parcel within 4 days. Courier A's last five deliveries took 3, 3, 3, 3 and 3 days. Courier B's took 1, 1, 1, 2 and 10. Both advertise "3 days on average". Which record better fits your need?

> [!check]- Answer & Why  
> **Courier A.** Both averages are $15/5 = 3$ days, but all of A's deliveries arrived within 4 days, while one of B's five took 10.
>
> *Why:* your deadline depends on individual delivery times, so spread matters. Five deliveries are only a small record and do not guarantee what happens next.

### Retention Anchors

**Core primitives**

- **Average:** total ÷ number of values.
- **Spread:** how far values sit from the average.
- **Weighted average:** each group counts in proportion to its size.
- **Combined rate:** total successes ÷ total people.

**How changes carry through**

- Larger share of people in a group → stronger pull toward that group's rate.
- Change in the mix → the overall rate can move even when no group rate moves.
- Very unequal mixes → the overall comparison can point the opposite way from every group.
- One extreme value → it can pull the average away from most people.

**Boundary conditions**

- Add counts only when they measure the same thing in the same way, and count each person once.
- With only group percentages and no sizes or weights, you generally **cannot** find the overall rate. You only know it lies between the lowest and highest.
- A plain midpoint works for equal-sized groups.
- A correct overall rate can still be a misleading basis for comparison.

**Three questions for any headline:** Out of how many? What was the mix? How spread out were the values?
