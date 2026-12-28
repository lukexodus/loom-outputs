## Typical, Spread and How Often

### Advance Organizer

**Where you are:** this is the last warm-up unit on counting things that move.

**What you bring:** basic arithmetic and **rates** (a quantity per unit of time, such as 12 orders per hour). From *Pictures of Change Over Time*, you can also read a graph with time along the bottom.

**The problem this solves:** work records are long lists of numbers that differ from day to day. To judge them you need three answers:

1. What is **typical**?
2. How **far apart** are the values?
3. **How often** does something bad happen?

> [!question] Entry Prediction  
> Two couriers each deliver one lunch order per day. Both **average** 30 minutes (total minutes divided by number of deliveries). Both promise "within 40 minutes."
>
> 1. Will they break the promise equally often, or can't you tell?
> 2. If 1 in 10 deliveries is late over a long period, how many of the next 10 will be late?
>
> Commit to both answers before opening.

> [!check]- Answer & Why
>
> 1. **You can't tell.** The average fixes the total for a given number of deliveries, but not how that total is split between them.
> 2. **Unknown in advance.** One is the most likely single count, but 0, 2 or more can easily happen. "1 in 10" describes what happens across very many tries.

---

### Concrete-to-Abstract Model

#### The concrete case: one week, two couriers

These are made-up records, in minutes.

| Courier | Mon | Tue | Wed | Thu | Fri | Sat | Sun | Total |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| A | 30 | 31 | 29 | 30 | 32 | 28 | 30 | 210 |
| B | 35 | 18 | 50 | 30 | 15 | 42 | 20 | 210 |

Both averages are $210 \div 7 = 30$ minutes.

#### The picture

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 340" width="100%" role="img" aria-label="Line graph of two couriers over seven days (svg_diagram)">  
 <title>Same average, different spread (svg_diagram)</title>  
 <g font-family="sans-serif" font-size="13" fill="currentColor">  
 <text x="60" y="16">Minutes per delivery (svg_diagram)</text>  
 <line x1="60" y1="270" x2="620" y2="270" stroke="currentColor" />  
 <line x1="60" y1="30" x2="60" y2="270" stroke="currentColor" />  
 <text x="36" y="274">0</text><text x="30" y="234">10</text><text x="30" y="194">20</text><text x="30" y="154">30</text><text x="30" y="114">40</text><text x="30" y="74">50</text><text x="30" y="34">60</text>  
 <text x="68" y="290">Mon</text><text x="153" y="290">Tue</text><text x="238" y="290">Wed</text><text x="323" y="290">Thu</text><text x="410" y="290">Fri</text><text x="493" y="290">Sat</text><text x="578" y="290">Sun</text>  
 <line x1="60" y1="110" x2="620" y2="110" stroke="`#c0392b`" stroke-width="2" stroke-dasharray="8 4" />  
 <text x="520" y="102">Promise: 40</text>  
 <line x1="60" y1="150" x2="620" y2="150" stroke="currentColor" stroke-dasharray="3 4" />  
 <text x="530" y="170">Average: 30</text>  
 <polyline points="80,150 165,146 250,154 335,150 420,142 505,158 590,150" fill="none" stroke="`#1f77b4`" stroke-width="3" />  
 <polyline points="80,130 165,198 250,70 335,150 420,210 505,102 590,190" fill="none" stroke="`#d55e00`" stroke-width="3" />  
 <g fill="`#1f77b4`"><circle cx="80" cy="150" r="5" /><circle cx="165" cy="146" r="5" /><circle cx="250" cy="154" r="5" /><circle cx="335" cy="150" r="5" /><circle cx="420" cy="142" r="5" /><circle cx="505" cy="158" r="5" /><circle cx="590" cy="150" r="5" /></g>  
 <g fill="`#d55e00`"><rect x="75" y="125" width="10" height="10" /><rect x="160" y="193" width="10" height="10" /><rect x="245" y="65" width="10" height="10" /><rect x="330" y="145" width="10" height="10" /><rect x="415" y="205" width="10" height="10" /><rect x="500" y="97" width="10" height="10" /><rect x="585" y="185" width="10" height="10" /></g>  
 <circle cx="180" cy="318" r="5" fill="`#1f77b4`" /><text x="192" y="323">Courier A</text>  
 <rect x="345" y="313" width="10" height="10" fill="`#d55e00`" /><text x="362" y="323">Courier B</text>  
 </g>  
</svg>

The average is one flat line. A stays close to it. B swings far above and below, and crosses the promise line twice.

#### Naming what you see

- **Average:** add all the values, then divide by how many there are. It is the equal share each day would get if the total were split evenly.
- **Median:** sort the values and take the middle one. With an even number of values, average the two middle ones.
- **Spread:** how far apart the values are. The simplest measure is the **range**, the largest value minus the smallest.

| Courier | Sorted values | Median | Range |
| --- | --- | --- | --- |
| A | 28, 29, 30, **30**, 30, 31, 32 | 30 | $32 - 28 = 4$ |
| B | 15, 18, 20, **30**, 35, 42, 50 | 30 | $50 - 15 = 35$ |

The averages match and the medians match. Only the range shows the difference here.

#### How often: fractions over the long run

B was late on 2 of 7 days. The **fraction** late is the number of late tries divided by all tries: $\frac{2}{7}$. A **percentage** is that fraction expressed out of 100, here about 29%.

One week is a short record. The **long-run fraction** is the value the fraction settles near after very many tries, *provided conditions stay the same*. Here is a made-up record for a courier whose long-run fraction is 10%:

| Deliveries counted | Late | Percentage late |
| --- | --- | --- |
| 10 | 0 | 0% |
| 100 | 13 | 13% |
| 1,000 | 92 | 9.2% |
| 10,000 | 1,008 | 10.08% |

Short records can sit far from 10%. Long ones tend to sit close to it.

#### The abstract pattern

```mermaid
flowchart TD
    R["A record of many values"] --> T["What is typical?"]
    R --> S["How far apart?"]
    R --> H["How often past a limit?"]
    T --> A["Average: total ÷ count"]
    T --> M["Median: middle of sorted list"]
    S --> G["Range: largest − smallest"]
    H --> F["Fraction: hits ÷ tries"]
    F --> E["Long-run fraction × tries = expected count"]
```

**The invariant (what always holds):** knowing the average tells you nothing definite about the range, or about how often a limit is crossed.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked Example 1: summarise a record

Five laptop repairs took 4, 5, 5, 6 and 40 minutes each.

| Step | Work | Why |
| --- | --- | --- |
| 1. Total | $4+5+5+6+40 = 60$ | The average shares out the total. |
| 2. Average | $60 \div 5 = 12$ min | This is the time per repair if shared equally. |
| 3. Median | Middle of 4, 5, **5**, 6, 40 is 5 min | This shows the middle job, which one huge value barely moves. |
| 4. Range | $40 - 4 = 36$ min | This exposes the distance between best and worst. |
| 5. How often | Over 10 min: 1 of 5 = 20% | This counts the jobs that break a 10-minute limit. |

**Reading it:** a usual job takes about 5 minutes, but the average is 12 because of one long job. Use the average to estimate total time ($5 \times 12 = 60$). Using the median would give only 25 minutes and miss more than half the work.

> [!question] Faded Step 1  
> Six repairs took 9, 7, 45, 8, 11 and 10 minutes. The total is 90. Find the average, median, range, and percentage over 10 minutes.

> [!check]- Answer & Why
>
> - **Average:** $90 \div 6 = 15$ minutes.
> - **Median:** sorted, the list is 7, 8, **9, 10**, 11, 45. There are two middle values, so $(9+10) \div 2 = 9.5$ minutes.
> - **Range:** $45 - 7 = 38$ minutes.
> - **Over 10 minutes:** 2 of 6, about 33%.
>
> **Why they differ:** the 45 adds a lot to the total, raising the average. It counts as only one position in the sorted list, so the median stays near the other jobs. Sorting first matters: the middle of the unsorted list is meaningless.

#### Worked Example 2: build same average, different spread

**Goal:** make two sets of five values, each averaging 20.

1. **Find the required total.** Since average = total ÷ count, total = $20 \times 5 = 100$.
2. **Start with no spread:** 20, 20, 20, 20, 20.
3. **Move amounts between values.** Whatever you take from one, give to another. The total stays 100, so the average stays 20.

| Set | Values | Total | Average | Range |
| --- | --- | --- | --- | --- |
| Narrow | 19, 20, 20, 20, 21 | 100 | 20 | 2 |
| Wide | 5, 15, 20, 25, 35 | 100 | 20 | 30 |

> [!question] Faded Step 2  
> Build two sets of **four** values averaging 8. One needs a range of 2, the other a range of 12. For the wide set, start with 2, 6 and 10, then solve for the fourth value.

> [!check]- Answer & Why  
> The required total is $8 \times 4 = 32$.
>
> - **Wide:** $2 + 6 + 10 + x = 32$, so $x = 14$. The range is $14 - 2 = 12$.
> - **Narrow (one possibility):** 7, 8, 8, 9. The total is 32 and the range is 2.
>
> **Why it works:** fixing the average fixes only the total. You remain free to place the values close together or far apart.

#### Worked Example 3: read "3 in 100"

A printer spoils labels with a long-run fraction of 3 in 100, which is $0.03$ or 3%. How many spoiled labels should you plan for in 2,000?

$$
\text{expected count} = 0.03 \times 2000 = 60
$$

**Expected count** means the number you would get on average if you repeated the whole 2,000-label run many times. Plan for about 60, while knowing that a particular run might give 52 or 67.

> [!question] Faded Step 3  
> Over a long period, 4 in every 200 parcels arrive damaged. What percentage is this? What is the expected count in 1,500 parcels? In 25 parcels?

> [!check]- Answer & Why
>
> - **Percentage:** $4 \div 200 = 0.02 = 2\%$.
> - **In 1,500:** $0.02 \times 1500 = 30$ parcels.
> - **In 25:** $0.02 \times 25 = 0.5$ parcels.
>
> **Why half a parcel makes sense:** no single batch contains half a damaged parcel. It means that across many batches of 25, the damaged count averages one per two batches.

#### Misconception repair: "If the average looks fine, every day is fine"

**This is false.** Courier B averages 30 minutes, comfortably under 40, yet was late twice in seven days. The 15-minute Friday lowers the average, but it does nothing for the customer who waited 50 minutes on Wednesday.

**Repair:** when there is a limit, check the range and count how often values cross it.

#### Misconception repair: "1 in 10 means exactly one in every ten"

**This is false.** Here are 50 deliveries from a made-up record, in groups of ten:

| Group | 1 | 2 | 3 | 4 | 5 | All 50 |
| --- | --- | --- | --- | --- | --- | --- |
| Late | 0 | 2 | 1 | 0 | 2 | 5 |

The overall fraction is exactly 1 in 10, but only one group had exactly one late delivery.

Suppose every delivery has the same 1-in-10 chance and none affects another. Probability arithmetic (not needed for this course) then says that out of 100 groups of ten, you should expect roughly:

- **35** with no late delivery
- **39** with exactly one
- **26** with two or more

Under the same assumption, nine on-time deliveries do **not** make the tenth "due" to be late. Its chance is still 1 in 10.

---

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> Explain to a coworker why two records can have the same average while only one of them keeps breaking a time limit.

> [!check]- Answer & Why  
> The average depends only on the total and the count. Very short and very long times can balance to the same total as a set of middling times. A limit is applied to **each value separately**, so the long times break it even though short ones offset them in the average.
>
> A complete answer links all three: same total, different spread, limit checked one value at a time.

> [!question] Transfer: choose a supplier  
> A café uses the same amount of flour daily. It reorders when **5 days** of stock remain. Recent delivery times in days:
>
> - Supplier X: 4, 4, 3, 5, 4
> - Supplier Y: 2, 2, 3, 3, 10
>
> Compare average, median and range. Which supplier would you choose, and why?

> [!check]- Answer & Why
>
| Supplier | Average | Median | Range | Longer than 5 days |
| --- | --- | --- | --- | --- |
| X | 4 | 4 | 2 | 0 of 5 |
| Y | 4 | 3 | 8 | 1 of 5 |
>
> **Choose X, on this evidence.** Y looks faster by median, but its 10-day delivery would leave the café without flour for about 5 days. Stock stops at zero, and earlier quick deliveries do not replace the missing flour during the gap.
>
> **Limits of the answer:** five deliveries are a short record. X has already taken 5 days once, leaving no margin, so a 6-day delivery would also cause a shortage.

> [!question] Transfer: has the machine got worse?  
> A machine has jammed in 2 of every 100 cycles over a long period. Today it jammed 9 times in 300 cycles. An operator says, "It should be exactly 6, so something has changed." Evaluate this.

> [!check]- Answer & Why  
> The expected count is $0.02 \times 300 = 6$, but that is not a promise of exactly 6 each day. A single day with 9 is not surprising enough to show a change.
>
> Keep recording. If the fraction stays near 3% over many more cycles, that is much stronger evidence. Also check whether conditions changed, such as a new material, since the old long-run fraction assumes they stayed the same.

---

### Retention Anchors

**Core primitives**

| Idea | How to get it | What it tells you |
| --- | --- | --- |
| Average | total ÷ count | Equal share per item; rebuilds the total |
| Median | middle of the sorted list | The middle case |
| Range | largest − smallest | Distance between the extremes |
| Percentage | (hits ÷ tries) × 100 | How often, out of 100 |
| Expected count | long-run fraction × tries | What to plan around |

**Causal edges**

- Moving amounts from one value to another keeps the average but can change the range.
- A wider spread *can* push individual values past a limit while the average stays within it.
- More tries, under unchanged conditions, tend to bring the observed fraction closer to the long-run fraction.

**Boundary conditions**

- The range uses only two values, so it says nothing about how the rest are arranged.
- A short record can badly misstate how often something happens.
- If conditions change, the old long-run fraction may no longer apply.

**Carry forward:** whenever someone says "on average it's fine," ask "how far apart are the values, and how often do we cross the limit?" Next comes **The Coffee Counter Collapse**.
