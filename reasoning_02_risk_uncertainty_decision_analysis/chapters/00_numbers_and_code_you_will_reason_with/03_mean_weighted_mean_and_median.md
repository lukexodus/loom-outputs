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
