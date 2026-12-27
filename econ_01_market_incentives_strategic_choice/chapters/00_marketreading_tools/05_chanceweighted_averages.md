## Chance-Weighted Averages

### Advance Organizer

**Where you are:** Chapter 0, Market-Reading Tools. You are collecting tools for reading markets before using them on larger cases.

**Refresher:** Basic arithmetic means adding, multiplying and dividing, and it is all the calculation most of this unit needs.

**The problem this solves:** Many market choices involve a value you don't know yet.

| Situation | What is unknown |
| --- | --- |
| Bidding on a sealed storage locker at auction | What is inside |
| Accepting orders on a delivery app | What the next order will pay |
| Setting a price next to a rival shop | Whether the rival will cut its price |

This unit shows how to summarize such an uncertainty in **one number**, and what that number does *not* tell you.

---

> [!question] Entry Prediction  
> An auction house sells sealed lockers. Its records suggest that out of every 100 lockers:
>
> - 70 hold junk worth $10
> - 25 hold appliances worth $100
> - 5 hold a rare guitar worth $800
>
> Commit to two answers before reading on:
>
> 1. If you open **one** locker, what value are you most likely to find?
> 2. Across **many** lockers, what is the average value per locker: about $10, $72, $100 or $303?

> [!check]- Answer & Why
>
> 1. **$10.** Junk turns up more often than the other two contents combined.
> 2. **$72.** Each value has to count as often as it occurs.
>
> If you chose $303, you averaged the three values: (10 + 100 + 800) ÷ 3. That treats the guitar as being as common as junk. If you chose $10, you gave the most common result and left out the money in the rarer lockers.

---

### Concrete-to-Abstract Model

#### Step 1: What a "chance" means

A **chance** is the share of times something happens when the same kind of try is repeated very many times. This is called its **long-run frequency**.

"The chance of a guitar is 0.05" means that over a very large number of lockers, about 5 in every 100 hold one. It does *not* promise exactly 5 in your next 100.

Here is an invented run to show the pattern:

| Lockers opened | Guitars found | Share with a guitar |
| --- | --- | --- |
| 20 | 0 | 0.000 |
| 100 | 8 | 0.080 |
| 10,000 | 512 | 0.051 |

Small batches can stray far from 0.05. Very large batches tend to land close to it.

#### Step 2: Imagine 100 typical lockers

To find the average, picture a batch of 100 that matches the chances exactly. This is a thinking device, not a prediction about a real batch.

| Contents | Lockers out of 100 | Value each | Total value |
| --- | --- | --- | --- |
| Junk | 70 | $10 | $700 |
| Appliances | 25 | $100 | $2,500 |
| Guitar | 5 | $800 | $4,000 |
| **All** | **100** |  | **$7,200** |

Average per locker: $7,200 ÷ 100 = **$72**.

Notice that the rare guitar supplies more than half of the total.

#### Step 3: See it as a balance point

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 270" width="100%" role="img" aria-label="A beam showing values from 0 to 800 dollars, with weights of 70 at 10, 25 at 100 and 5 at 800, balancing at 72">  
<title>Locker average as a balance point (svg_diagram)</title>  
<text x="360" y="22" text-anchor="middle" font-size="16" fill="currentColor">Locker average as a balance point (svg_diagram)</text>  
<line x1="30" y1="190" x2="700" y2="190" stroke="currentColor" stroke-width="3" />  
<rect x="39" y="50" width="18" height="140" fill="`#4c78a8`" />  
<rect x="111" y="140" width="18" height="50" fill="`#f58518`" />  
<rect x="671" y="180" width="18" height="10" fill="`#54a24b`" />  
<text x="64" y="64" font-size="14" fill="currentColor">70 lockers worth 10 each</text>  
<text x="136" y="152" font-size="14" fill="currentColor">25 lockers worth 100 each</text>  
<text x="694" y="168" text-anchor="end" font-size="14" fill="currentColor">5 lockers worth 800 each</text>  
<polygon points="97.6,192 83,218 112,218" fill="`#e45756`" />  
<text x="83" y="238" font-size="14" fill="currentColor">balance point: 72</text>  
<text x="40" y="208" text-anchor="middle" font-size="12" fill="currentColor">0</text>  
<text x="360" y="208" text-anchor="middle" font-size="12" fill="currentColor">400</text>  
<text x="680" y="208" text-anchor="middle" font-size="12" fill="currentColor">800</text>  
<text x="360" y="262" text-anchor="middle" font-size="12" fill="currentColor">Position on the beam = value of contents in dollars</text>  
</svg>

Picture each value as a position on a beam, and how often it occurs as the weight placed there. The beam balances at 72. A few lockers far to the right pull the balance point well above 10.

The picture captures only the average. A real beam settles at its balance point, but a single locker never "settles" at $72.

#### Step 4: Turn the count into a formula

Start with the 100-locker calculation and split the division across the three groups:

$$
\frac{70 \times 10 + 25 \times 100 + 5 \times 800}{100} = 0.70 \times 10 + 0.25 \times 100 + 0.05 \times 800 = 7 + 25 + 40 = 72
$$

The number 100 has disappeared into the chances. In general, with chances $p_1, p_2, p_3, \dots$ and matching values $v_1, v_2, v_3, \dots$:

$$
\text{chance-weighted average} = p_1 v_1 + p_2 v_2 + p_3 v_3 + \dots
$$

A **chance-weighted average** adds up every possible value after multiplying each by its chance. Textbooks often call it the **expected value**. The name can mislead, because you may never see that value on any try.

```mermaid
flowchart LR
    A["List every outcome<br/>no overlaps, no gaps"] --> B["Give each a chance<br/>chances add to 1"]
    B --> C["Multiply each chance<br/>by its value"]
    C --> D["Add the pieces"]
    D --> E["Average per try<br/>over many repeats"]
    E -.-> F["Not a forecast<br/>of one try"]
```

**Two quick sanity checks:** the chances must add to 1, and the answer must fall between the smallest and largest values.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: a delivery rider's next order

A rider's past records show that 60% of orders pay $4, 30\% pay $6 and 10% pay $15. What is the average pay per order?

| Step | Work | Why this step |
| --- | --- | --- |
| 1. List outcomes | $4, $6, $15 | Every order falls into exactly one group |
| 2. Write chances as decimals | 0.60, 0.30, 0.10 | They add to 1.00, so nothing is missing or counted twice |
| 3. Weight each value | 2.40, 1.80, 1.50 | Each pay level counts as often as it occurs |
| 4. Add | 2.40 + 1.80 + 1.50 = **$5.70** | The pieces together make the average for one order |
| 5. Interpret | 200 orders bring roughly $1,140 | The average is useful for totals over many tries |

No single order pays $5.70. This calculation also assumes future orders behave like the past records. If the app changes its pay rules, the old chances may no longer apply.

#### Your turn: finish the calculation

> [!question] Faded Practice  
> A reseller bids on sealed boxes of returned goods. A box resells for $20 with chance 0.5, for $60 with chance 0.4, and for $200 otherwise.
>
> - Chance of $200: $1 - 0.5 - 0.4 = \underline{\quad}$
> - Weighted pieces: $0.5 \times 20 = 10$, then $0.4 \times 60 = \underline{\quad}$, then $\underline{\quad} \times 200 = \underline{\quad}$
> - Average: $\underline{\quad}$
>
> Then say what this average means for someone buying 300 boxes.

> [!check]- Answer & Why
>
> - The missing chance is **0.1**, because the chances must add to 1.
> - The pieces are 10, **24** and **0.1 × 200 = 20**.
> - The average is **$54** per box.
>
> Over 300 boxes, resale money should be roughly 300 × 54 = **$16,200**. It is "roughly" because the actual mix of boxes will differ somewhat from the chances. No individual box resells for $54.

#### Misconception repair: "The average is what I'll probably get"

This idea blends three different things. For one locker:

| Question | Answer |
| --- | --- |
| What is the **most likely** value? | $10 |
| What is the **chance-weighted average**? | $72 |
| What will **this one locker** hold? | $10, $100 or $800, unknown until opened |

The average is not the most likely value here, and it cannot occur at all.

The difference matters when money is on the line. Suppose a locker sells for $60. The average value, $72, is $12 above the price. Yet with chance 0.70 you find junk and end up $50 behind.

- **Buying one locker:** you will probably lose money, even though the average is above the price.
- **Buying 1,000 lockers:** you will very likely come out ahead overall, because the guitars have many chances to show up. This assumes you can afford them all and that each locker's contents are unrelated to the others'.

---

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> A friend says, "The average is $72, so my locker should hold about $72 worth of stuff." In two or three sentences, explain the error and say what $72 *does* describe.

> [!check]- Answer & Why  
> A strong answer includes these points:
>
> - One locker holds exactly one of $10, $100 or $800, so it cannot hold $72.
> - $72 blends all the possible values, each counted by how often it occurs.
> - It describes the value **per locker over very many lockers**, not the result of one.

> [!question] Apply it: a possible price war  
> You run a coffee kiosk next to one rival. You do not know whether the rival will cut its price tomorrow. You estimate these sales:
>
| Your price | If rival holds its price | If rival cuts its price |
| --- | --- | --- |
| $3.00 | 200 cups | 120 cups |
| $2.50 | 216 cups | 192 cups |
>
> The chance the rival cuts is 0.5.
>
> 1. Which of your prices gives the higher average revenue (price × cups)?
> 2. If you choose $2.50, what revenue can actually occur tomorrow?
> 3. At what chance of a rival cut would your two prices give the same average revenue?

> [!check]- Answer & Why  
> **1.** First turn each cell into revenue, because money is the value being averaged.
>
| Your price | Rival holds | Rival cuts | Average |
| --- | --- | --- | --- |
| $3.00 | $600 | $360 | 0.5 × 600 + 0.5 × 360 = **$480** |
| $2.50 | $540 | $480 | 0.5 × 540 + 0.5 × 480 = **$510** |
>
> $2.50 gives the higher average.
>
> **2.** Either **$540 or $480**. The $510 average will not occur on that day.
>
> **3.** Call the chance of a cut $p$, so the chance of holding is $1 - p$:
>
> $$
> 600(1-p) + 360p = 540(1-p) + 480p
> $$
>
>
>
> $$
> 600 - 240p = 540 - 60p \quad\Rightarrow\quad p = \tfrac{1}{3}
> $$
>
> Below one third, $3.00 has the higher average. Above it, $2.50 does. A rough estimate of the rival's behavior can therefore be enough, as long as you know which side of one third it falls on.
>
> **Limits:** This assumes the rival's chance of cutting stays the same whichever price you choose. If your cut makes theirs more likely, each price needs its own chance. Revenue is also money taken in, not money kept after expenses.

---

### Retention Anchors

**Core primitives**

- **Chance:** the share of times an outcome happens over very many repeats.
- **Chance-weighted average:** $p_1 v_1 + p_2 v_2 + \dots$, with the chances adding to 1.

**Causal edges**

- An outcome happens more often → its value gets more weight → the average moves toward that value.
- A rare but very large value → can pull the average far above the most likely result.
- More unrelated repeats with the same chances → the actual average per try tends to settle nearer the calculated one.

**Boundary conditions**

- The average does not forecast a single try.
- The answer is only as good as the chances and values you put in.
- Equal averages can hide very different spreads: a sure $72 and a sealed locker are not the same experience.
- If your own action changes the chances, recalculate with the new chances for that action.

**Memory hook:** *Weigh each value by how often it happens.*
