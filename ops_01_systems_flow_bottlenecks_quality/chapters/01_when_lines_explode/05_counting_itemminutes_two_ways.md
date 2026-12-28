## Counting Item-Minutes Two Ways

### Advance Organizer

A pharmacy pickup counter has a short line at 5:00. By 5:30 the line is out the door, and someone asks, "How long will a new arrival be in here?" You could follow individual people with a stopwatch. This unit shows how to answer from **counts alone**, and how to tell when that answer is wrong.

**Goal.** Derive a relationship between three measurements by counting the same thing in two ways, use it to predict an unmeasured time, and judge when not to trust it.

**What you already have (Three Gauges of Flow, plus rearranging equations):**

| Gauge | Meaning | Example unit |
| --- | --- | --- |
| Work-in-progress (WIP) | items inside right now | people |
| Throughput | items finished per unit time | people per minute |
| Flow time | how long one item spends from entry to exit | minutes |

**One new word to pre-load.** An **item-minute** is one item being inside for one minute. Three people waiting for two minutes make 6 item-minutes. Adding these up is called an **item-time tally**.

**When the procedure applies.** You have a clear boundary (a door, a desk, an inbox), you can count what is inside and what leaves, and things are reasonably steady. You will test that last condition below.

> [!question] Entry Prediction  
> You walk into the pharmacy. There are 12 people inside, waiting or being served. In the last 10 minutes, 20 people left, and the line has looked about the same length throughout. You know nothing about when people arrived or how long each takes at the counter.
>
> Can you estimate how long a typical visit lasts? Commit to a number, or to "impossible", before opening.

> [!check]- Answer & Why  
> **About 6 minutes.** People leave at $20 \div 10 = 2$ per minute. With 12 inside and a steady line, clearing "12 people's worth" at 2 per minute takes $12 \div 2 = 6$ minutes.
>
> "Impossible" is a tempting answer because it feels as if you need each person's story. The tally below shows why you don't.

### Conceptual Why + Worked Example

#### Step 1: Record who was inside, minute by minute

Watch a quiet counter for 10 minutes. It is **empty when you start and empty when you stop**. Six customers come and go. Each ■ is one item-minute. The column headed 0 means the minute from 0 to 1.

| Customer | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | **Row total** |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| A | ■ | ■ | ■ |  |  |  |  |  |  |  | **3** |
| B |  | ■ | ■ | ■ | ■ |  |  |  |  |  | **4** |
| C |  |  | ■ | ■ | ■ | ■ | ■ |  |  |  | **5** |
| D |  |  |  |  |  | ■ | ■ | ■ |  |  | **3** |
| E |  |  |  |  |  |  | ■ | ■ | ■ |  | **3** |
| F |  |  |  |  |  |  |  | ■ | ■ | ■ | **3** |
| **Column total** | 1 | 2 | 3 | 2 | 2 | 2 | 3 | 3 | 2 | 1 | **21** |

#### Step 2: Read the same marks in two directions

**Across a row** you get one customer's flow time. Adding the rows gives 21 item-minutes, so the average flow time is $21 \div 6 = 3.5$ minutes.

**Down a column** you get the WIP during one minute. Adding the columns gives 21 item-minutes, so the average WIP is $21 \div 10 = 2.1$ people.

The two totals *must* match, because they count the same squares. This is the whole reason the method works.

The column totals also make a picture of change over time, like the graphs you drew earlier. Each block below is one item-minute.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 490 220" width="100%" role="img" aria-label="People inside during each minute, stacked as 21 item-minute blocks, with an average height of 2.1 (svg_diagram)">  
<title>Item-minute blocks over time (svg_diagram)</title>  
<g fill="currentColor" fill-opacity="0.15" stroke="currentColor">  
<rect x="40" y="140" width="36" height="40" />  
<rect x="76" y="140" width="36" height="40" /><rect x="76" y="100" width="36" height="40" />  
<rect x="112" y="140" width="36" height="40" /><rect x="112" y="100" width="36" height="40" /><rect x="112" y="60" width="36" height="40" />  
<rect x="148" y="140" width="36" height="40" /><rect x="148" y="100" width="36" height="40" />  
<rect x="184" y="140" width="36" height="40" /><rect x="184" y="100" width="36" height="40" />  
<rect x="220" y="140" width="36" height="40" /><rect x="220" y="100" width="36" height="40" />  
<rect x="256" y="140" width="36" height="40" /><rect x="256" y="100" width="36" height="40" /><rect x="256" y="60" width="36" height="40" />  
<rect x="292" y="140" width="36" height="40" /><rect x="292" y="100" width="36" height="40" /><rect x="292" y="60" width="36" height="40" />  
<rect x="328" y="140" width="36" height="40" /><rect x="328" y="100" width="36" height="40" />  
<rect x="364" y="140" width="36" height="40" />  
</g>  
<line x1="40" y1="96" x2="400" y2="96" stroke="currentColor" stroke-width="2" stroke-dasharray="6 4" />  
<g fill="currentColor" font-size="12" font-family="sans-serif">  
<text x="405" y="100">average 2.1</text>  
<text x="22" y="184">0</text><text x="22" y="144">1</text><text x="22" y="104">2</text><text x="22" y="64">3</text>  
<text x="37" y="196">0</text><text x="217" y="196">5</text><text x="393" y="196">10</text>  
<text x="190" y="214">minutes</text>  
<text x="10" y="42">people inside</text>  
</g>  
</svg>

#### Step 3: Turn the match into a law

Call the number of customers $N$ and the length of the watch $T$.

$$
\underbrace{T \times \text{average WIP}}_{\text{column count}} = \underbrace{N \times \text{average flow time}}_{\text{row count}}
$$

Divide both sides by $T$:

$$
\text{average WIP} = \frac{N}{T} \times \text{average flow time}
$$

$N \div T$ is customers finished per minute, which is throughput. So:

$$
\boxed{\text{WIP} = \text{throughput} \times \text{flow time}}
$$

This is **Little's Law**, with all three quantities taken as averages over the same window. Check it: $0.6 \times 3.5 = 2.1$. ✓

```mermaid
flowchart TD
    M["The same 21 marks"]
    M -->|"add across rows"| R["6 customers × 3.5 min each"]
    M -->|"add down columns"| C["10 min × 2.1 people inside"]
    R --> E["Equal totals"]
    C --> E
    E -->|"divide by the 10 minutes"| L["2.1 people = 0.6 per min × 3.5 min"]
```

#### Step 4: Does the arrival pattern matter?

> [!question] Predict  
> On another morning, customers A, B and C all arrive at minute 0 and leave at minutes 2, 4 and 6. D, E and F all arrive at minute 5 and leave at minutes 7, 8 and 10. Arrivals now come in clumps. Does WIP = throughput × flow time still hold?

> [!check]- Answer & Why  
> **Yes.** The row totals are 2, 4, 6, 2, 3, 5, which add to **22**. The average flow time is $22 \div 6$ minutes, throughput is $0.6$ per minute, and average WIP is $22 \div 10 = 2.2$. Then $0.6 \times 22/6 = 2.2$. ✓
>
> The derivation never asked *when* anyone arrived. Clumps and variable service times can change **what values** WIP and flow time take, but not **how the three are tied together**.

#### Step 5: Predict a wait from counts

Rearrange for the unknown:

$$
\text{flow time} = \frac{\text{WIP}}{\text{throughput}}
$$

For the pharmacy, $12 \text{ people} \div 2 \text{ people per minute} = 6$ minutes. The units confirm the arrangement, because "people" cancels and minutes remain. This is an **average**. Your own visit could be shorter or longer.

### Faded Example

A bakery pickup counter is watched for one hour.

- 14 customers were inside at the start and 15 at the end.
- Six head counts spread through the hour read 14, 17, 15, 16, 13 and 15.
- 90 customers left during the hour.

**Step 1 (done for you).** Estimate average WIP from the spot counts: $(14+17+15+16+13+15) \div 6 = 90 \div 6 = 15$ customers. Spot counts sample the columns, so this is an estimate.

> [!question] Complete steps 2 to 4  
> **Step 2:** Throughput = ______ per minute.  
> **Step 3:** Average flow time = ______ ÷ ______ = ______ minutes.  
> **Step 4:** Is the hour steady enough to trust this? Which two numbers do you compare?

> [!check]- Answer & Why  
> **Step 2:** $90 \div 60 = 1.5$ customers per minute. Converting the hour to minutes keeps the units consistent.
>
> **Step 3:** $15 \div 1.5 = 10$ minutes. You rearrange because flow time is the gauge you didn't measure.
>
> **Step 4:** Yes. Compare the **change in WIP** (15 − 14 = 1) with the **number that left** (90). Only about one unfinished or carried-over customer's worth of time can blur a tally of 90, although the head counts wobble in between.

### Boundary Conditions & Failure Modes

#### Failure 1: The queue is still ballooning

A tempting belief is that the law works over any short window. Test it. A counter starts empty, 3 people arrive per minute, and staff can serve only 2 per minute. WIP grows by 1 each minute.

| Window watched | Average WIP | Throughput | WIP ÷ throughput |
| --- | --- | --- | --- |
| 0 to 10 min | 5 | 2 per min | 2.5 min |
| 0 to 30 min | 15 | 2 per min | 7.5 min |
| 0 to 60 min | 30 | 2 per min | 15 min |

There is no settled "typical wait". The answer depends on when you stop looking.

Look inside the first window. The column count is $10 \times 5 = 50$ item-minutes. Only **35** of those belong to the 20 people who finished, an average of 1.75 minutes each. The other **15** belong to 10 people still inside, whose rows are **cut off**. Dividing all 50 by the 20 finishers gives 2.5, which matches neither their experience nor the wait facing someone joining at minute 10 (about 5 minutes).

The squares still add up. What breaks is reading a row cut off at the edge of the window as a completed visit.

#### Why nearly-full systems stay untrustworthy for a long time

Suppose a rush leaves 30 people waiting, then arrivals settle at 1.9 per minute against a service capacity of 2. Spare capacity is only 0.1 per minute, so recovery takes $30 \div 0.1 = 300$ minutes. For five hours the line is still changing, and a short window taken then does not describe normal operation.

#### A trust check

| Check | Safe sign | Warning sign |
| --- | --- | --- |
| WIP at start vs end | change is small compared with number finished | WIP trending up or down |
| Window length | many times longer than a typical visit | about as long as one visit, or shorter |
| Boundary | all three gauges use the same entrance and exit | WIP includes the line, flow time only the counter |
| Leavers | people who give up are counted in both throughput and flow time, or neither | counted in one only |

As a working rule in this unit, treat a WIP change under about 10% of the number finished as small. This is a rule of thumb, not part of the law. Also remember that a steady all-day average can hide a painful lunch rush.

#### What this says about "just in case" piles

Keeping more items on hand raises WIP. If throughput does not rise with it, flow time **must** rise. Going from 20 to 40 applications in a tray, still finishing 2 per hour, stretches the average stay from 10 to 20 hours. Extra stock can protect against running out, but it is paid for in time, so it does not automatically reduce risk.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> A permit office is observed for 20 working days. It averages 84 applications inside, finishes 240 applications in total, and has 82 inside at the start and 85 at the end.
>
> 1. What is the average time an application spends in the office?
> 2. The manager wants a 4-day average at the same finishing rate. What average WIP does that require?
> 3. The next 20 days also finish 240, but WIP climbs evenly from 85 to 205. A colleague says, "Average WIP is 145, so applications now take about 12 days." Do you accept this?

> [!check]- Answer & Why
>
> 1. Throughput is $240 \div 20 = 12$ per day, so flow time is $84 \div 12 = 7$ days. The WIP change of 3 against 240 finished is about 1%, so the estimate is trustworthy.
> 2. $\text{WIP} = 12 \times 4 = 48$ applications. To get there, fewer must be let in than finished for a while, until the count falls. Changing the target on paper does nothing.
> 3. **No.** WIP changed by 120, half the number finished. The 145 and 12 give a ratio of about 12 days, but it mixes completed stays with cut-off ones. A new application behind 205 others, handled in arrival order at 12 per day, faces roughly 17 days, and the figure is still climbing.

> [!question] Transfer: The Milk "Safety" Pile  
> A shop steadily sells 200 cartons of milk a day and holds 600. Cartons are thrown out at 5 days old. To avoid ever running out, the owner decides to **permanently** hold 1,400 cartons, with sales unchanged. What must happen?

> [!check]- Answer & Why  
> **At first:** cartons stay $600 \div 200 = 3$ days on average, inside the 5-day limit.
>
> **The trap:** $1400 \div 200 = 7$ days. No carton can stay 7 days, so the assumption that every departure is a sale must be false. Cartons also leave through the bin.
>
> **Correct reasoning:** average stay is at most 5 days, so total outflow must be at least $1400 \div 5 = 280$ cartons a day. With 200 sold, **at least 80 a day are thrown out**, and the shop must restock at least 280 a day to hold the pile.
>
> The same three gauges apply to stock on a shelf. Throughput has to include **every** way out.

### Retention Anchors

**Decision triggers**

- "How long will this take?" plus a countable pile and a countable exit rate means: try $\text{WIP} \div \text{throughput}$.
- "Let's start more" or "let's stock more" means: ask whether throughput will rise. If not, time inside will.

**Invariants**

- Row totals and column totals count the same item-minutes.
- $\text{WIP} = \text{throughput} \times \text{flow time}$, using averages, one boundary, one window and matching units.
- No arrival pattern is needed.

**Error traps**

- Applying it while the queue is still growing or draining.
- Treating an average as a promise to one person.
- Mixing hours with minutes.
- Forgetting exits such as walk-outs, cancellations or spoilage.

**Rebuild it from memory:** draw three items as rows, shade their minutes, then add across and add down.
