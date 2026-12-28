## Protecting the Bottleneck

### Advance Organizer

You can already find the **bottleneck**, the step whose capacity limits the whole system. You also know to get the most out of it before spending money to enlarge it.

Two earlier ideas matter here:

- **Squeeze Before You Spend:** first *exploit* the constraint (another word for the bottleneck), meaning waste none of the capacity it already has.
- **Same Average, Longer Line:** uneven timing causes waiting even when average rates look comfortable.

This unit gives you two cheap ways to exploit a bottleneck: keep it from running out of work, and keep it from working on bad items.

> [!question] Entry Prediction  
> A bakery has three steps: **Shaping** (15 trays/hour) → **Oven** (10 trays/hour) → **Boxing** (20 trays/hour). Customers would buy more than the oven can bake. The shift is 8 hours, no trays are waiting anywhere, and there is plenty of room to set down baked trays.
>
> Mid-morning, one of these happens:
>
> - **A:** the shaper stops for 30 minutes.
> - **B:** the boxer stops for 30 minutes.
>
> How many trays of the day's output does each stop cost? Commit to two numbers.

> [!check]- Answer & Why  
> **A costs 5 trays. B costs 0.**
>
> In A, the oven runs out of trays and sits empty for half an hour. It has no spare time later to make this up. In B, the oven keeps baking, trays pile up briefly, and the boxer's extra speed clears them.
>
> The stops are equally long. What differs is whose time was lost.

### Intuition to Formalism (Concreteness Fading)

#### Scene 1: The oven's lost half hour

The oven can bake $10 \times 8 = 80$ trays per shift. When the shaper stops and nothing is waiting, the oven is **starved**: able to work, but with nothing to work on.

Those 30 minutes are gone, because idle capacity cannot be saved for later. The day ends at 75 trays.

The boxer is different. A 30-minute stop leaves 5 trays waiting. Boxing can handle 20 per hour while only 10 arrive, so its spare 10 per hour clears the pile in 30 minutes.

> **Bottleneck time lost is system time lost.** An hour lost at the bottleneck is an hour of output lost by the whole system. A short stop at a step with spare capacity can usually be recovered.

#### Scene 2: Put a few trays in front of the oven

Now start the shift with 5 shaped trays waiting at the oven door. This small, deliberate stock is a **constraint buffer**.

```mermaid
flowchart LR
    S["Shaping<br/>15 trays/h"] --> B[("Constraint buffer<br/>target: 5 trays")]
    B --> O["Oven (bottleneck)<br/>10 trays/h"]
    O --> R[("Open rack space<br/>kept mostly empty")]
    R --> P["Boxing<br/>20 trays/h"]
```

Suppose the shaper now stops for 30 minutes:

| Time window | Shaping adds | Oven takes | Buffer at end | Oven working? |
| --- | --- | --- | --- | --- |
| Before the stop | — | — | 5 | Yes |
| 30 min, shaper away | 0 | 5 | 0 | Yes |
| Next 60 min, shaper at full speed | 15 | 10 | 5 | Yes |
| After that, shaper matches the oven | 10 per hour | 10 per hour | 5 | Yes |

The oven never notices the stop. The shaper's **spare capacity** (5 trays per hour) rebuilds the buffer in one hour, then shaping drops back to the oven's pace.

Idle capacity cannot be saved, but **work done ahead can**. The buffer is that work, parked where the bottleneck can reach it.

#### Scene 3: The bad tray

In the long run, 1 tray in 10 leaves shaping with the wrong filling and cannot be sold. It currently gets noticed at boxing.

| Where bad trays are caught | Oven slots used | Bad trays baked | Good trays per shift |
| --- | --- | --- | --- |
| At boxing, after the oven | 80 | 8 | 72 |
| Just before the oven | 80 | 0 | 80 |

To fill all 80 slots with good trays, shaping must make $x$ trays where $0.9x = 80$, so $x \approx 89$. That is about 11 per hour, well within its 15.

This is a **quality check before the constraint**: remove bad items before they use bottleneck time. Assume here that the check catches every bad tray and that the shaper does it, so the oven never waits for it.

#### The general rules

When demand is at least as large as bottleneck capacity $C_b$, and the bottleneck has no unused time later:

$$
\text{output lost} = C_b \times t_{\text{idle}}
$$

To cover a feeding step that stops for a time $t_{\text{stop}}$, the buffer needs:

$$
B = C_b \times t_{\text{stop}}
$$

To refill it, the feeding step (capacity $C_u$) must be faster than the bottleneck:

$$
t_{\text{refill}} = \frac{B}{C_u - C_b}
$$

The buffer is not free. By Little's Law, a full buffer adds this much waiting to each item:

$$
\text{added flow time} = \frac{B}{\text{throughput}}
$$

For the bakery: $B = 10 \times 0.5 = 5$ trays, refill takes $5 / 5 = 1$ hour, and each tray waits an extra $5 / 10$ hour, or 30 minutes.

#### Worked example: T-shirt printing

Artwork prep (30 shirts/h) → heat press (20/h) → folding (50/h). Orders are plentiful. Prep's longest ordinary stop is 15 minutes, and 5% of prepared shirts have a crooked stencil.

1. **Find the constraint.** The press, at 20/h, is the slowest and demand exceeds it. Protection is worth paying for only here.
2. **Size the buffer.** $20 \times 0.25 = 5$ shirts. This is what the press would use while prep is stopped.
3. **Check that it can refill.** $5 / (30 - 20) = 0.5$ h. A second stop inside that half hour might not be fully covered. Since 5% are rejected, good shirts really arrive at 28.5/h, so refill takes about 35 minutes.
4. **Price the delay.** $5 / 20$ h = 15 extra minutes per shirt. You are trading waiting time for protected output.
5. **Place the check.** Inspect stencils before shirts join the buffer. Over 8 hours the press has 160 slots, and 5% of them is 8 shirts saved. It also keeps bad shirts from posing as protection in the buffer.

> [!question] Faded Example: a records office  
> Folder prep (25 folders/h) → scanner (15/h) → filing (30/h). There is always a pile of records to digitize. Prep's longest ordinary stop is 20 minutes. Some folders are missing a required page, which is discovered at filing.
>
> Step 1 is done for you: the **scanner** is the constraint.
>
> Now find (2) the buffer size, (3) the refill time ignoring rejected folders, (4) the added wait, and (5) where the page check goes.

> [!check]- Answer & Why  
> 2. $15 \times \tfrac{1}{3} = 5$ folders, which is what the scanner consumes during one stop.  
> 3. $5 / (25 - 15) = 0.5$ h, because only prep's spare 10 per hour goes into rebuilding.  
> 4. $5 / 15$ h = 20 minutes per folder.  
> 5. Before the buffer and the scanner, done during prep. An incomplete folder that gets scanned uses scanner time that must be spent again after the page is found.

### First-Principles Mechanism & Misconceptions

**Why location matters.** A step with spare capacity can repay lost time out of that spare capacity. The bottleneck has none. So protection belongs where a loss cannot be repaid.

#### Misconception 1: "A buffer reduces risk equally wherever it sits"

> [!question] Predict  
> A manager puts 5 baked trays between the oven and boxing "for safety". Nothing waits before the oven. The shaper stops for 30 minutes. How many trays does the day lose?

> [!check]- Answer & Why  
> **Still 5.** The stored trays keep the boxer busy, but the boxer's time was never limiting output. The oven still has nothing to bake.

**Refute it** by comparing the same 5 trays in two places:

| 5 trays placed | Output saved in a 30-minute shaper stop | Added wait per tray |
| --- | --- | --- |
| Before the oven | 5 trays | 30 min |
| After the oven | 0 trays | 30 min |

**Repair:** a buffer protects the step it feeds from interruptions *upstream*. Put it in front of the constraint.

After the oven, what protects output is **empty space**. If boxing stops and the rack fills up, the oven is **blocked**: it has nowhere to put finished work, and its time is lost just as surely.

Bigger is not automatically safer either. Holding 20 trays before the oven adds 2 hours of waiting, and dough left that long can collapse.

Keeping the shaper busy at 15/h all day is the Busy Trap again. The extra trays pile up, while the oven still bakes only 10 per hour.

#### Misconception 2: "A bad item costs the same before and after the bottleneck"

> [!question] Predict  
> Materials cost ₱40 per tray and a good tray sells for ₱200. Compared with a perfect day, what does one bad tray cost if it is pulled out before the oven? What if it is baked?

> [!check]- Answer & Why  
> **Before: ₱40. After: ₱200.**
>
> Pulled early, you lose its ingredients, the shaper remakes it using spare time, and you still sell 80 trays. Baked, it takes one of 80 oven slots. You use ingredients for 80 trays but sell only 79, so you are down one full sale.

**Refute:** the tray is equally ruined in both cases, yet the loss is five times larger.

**Repair:** price a bad item by what cannot be replaced. After the bottleneck, every item carries bottleneck time, so handle it carefully too.

#### Where these rules stop

- **Demand is the limit.** If customers buy only 8 trays per hour, the oven has spare time and can usually recover a short stop or a rebake.
- **The oven itself breaks.** Trays waiting in front of it cannot help. Reduce the oven's own stops instead.
- **Stops come back to back.** The buffer may not have refilled. A buffer sized for ordinary stops will not cover every rare one.
- **The bottleneck moves.** After enlarging the oven, find the constraint again and move the buffer and check.
- **Bad trays keep appearing.** A check limits the damage but does not remove the cause. "The shaper was careless" is not a finished explanation. Ask what made the mistake easy, such as two similar fillings in unlabeled tubs.

### Contrasting Cases

|  | Example A: dental clinic | Example B: software team | Non-example: juice stall |
| --- | --- | --- | --- |
| What limits output | The dentist | The single code reviewer | Customers: 20 cups/h against a blender that can make 60 |
| Buffer | One patient ready and waiting | A few changes ready for review | 30 portions of cut fruit |
| Check | Forms and X-ray confirmed before the patient goes in | Automatic tests run before review | Fruit checked before blending |
| Does the buffer protect sales or output much? | Yes, the dentist is not left waiting | Yes, the reviewer is not left waiting | Little: a short blender wait can be recovered |
| Main effect of extra stock | Longer waits for patients | Older, staler changes | Delay and spoiled fruit |

The juice stall's check may still save fruit. It does not create sales, because blender time is not what limits them. A stall with sharp lunchtime rushes would need a fresh look, since the blender could become the limit for that period.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why an hour lost at the bottleneck differs from an hour lost elsewhere.

> [!check]- Answer & Why  
> The bottleneck has no spare capacity, so it cannot repay the hour, and the system's output drops by what it would have produced. Another step can often repay the hour from spare capacity, provided there is time to catch up and it does not starve or block the bottleneck meanwhile.

> [!question] 2. Discrimination  
> Cutting (12 chairs/h) → painting (8/h) → assembly (14/h). Demand is high. Which proposals can raise or protect output?
>
> - (a) Store 6 painted chairs before assembly.
> - (b) Store 4 cut chairs before painting.
> - (c) Inspect for cracked wood after painting.
> - (d) Inspect for cracked wood before painting.

> [!check]- Answer & Why  
> **(b) and (d).** Painting is the constraint. (b) keeps it fed when cutting stops. (d) keeps cracked chairs from using paint time. (a) protects assembly, which can catch up. (c) finds the crack after the scarce time has been spent.

> [!question] 3. Novel transfer  
> Sample preparation (40/h) → analyzer (30/h, one sample at a time) → reporting (60/h). Samples are plentiful and the day is 10 hours. Preparation's longest ordinary stop is 10 minutes. 6% of samples are mislabeled, must be rejected, and are currently caught at reporting.
>
> Design the protection and estimate the gain in usable results per day.

> [!check]- Answer & Why
>
> - **Constraint:** the analyzer.
> - **Buffer:** $30 \times \tfrac{1}{6} = 5$ checked samples before it, adding 10 minutes of waiting.
> - **Check:** verify labels before samples join the buffer, without using analyzer time.
> - **Gain:** 300 slots per day. Currently 6% are wasted, giving 282 usable results. With the early check, up to 300, a gain of **18**.
> - **Feasibility:** preparation needs $300 / 0.94 \approx 319$ samples per day, about 32/h, within its 40. Good samples arrive at up to 37.6/h, so refilling takes about 40 minutes.
>
> The estimate assumes a perfect check and samples that can safely wait 10 minutes.

> [!question] 4. Spiral link: item-minutes and the Busy Trap  
> In the bakery, a stack of 12 trays sits between the oven and boxing for a whole 8-hour shift, while 80 trays pass through. It was built so boxing "always has something to do". Find the tray-minutes of waiting, the average added wait per tray, and the added output.

> [!check]- Answer & Why
>
> - **Tray-minutes:** $12 \times 480 = 5760$.
> - **Added wait:** $5760 / 80 = 72$ minutes per tray.
> - **Cross-check with Little's Law:** $12 / 10$ per hour $= 1.2$ h, which is 72 minutes.
> - **Added output:** zero. Keeping boxing busy raises its local utilization, but the oven still sets the pace.

### Retention Anchors

**Primitives**

- **Bottleneck time lost is system time lost**, when demand is waiting and there is no later slack.
- **Constraint buffer:** a small stock just before the bottleneck, rebuilt using upstream spare capacity.
- **Early quality check:** reject bad items before they use bottleneck time.

**Cause → effect**

- Feeding step stops, no buffer → bottleneck starves → output is lost.
- Feeding step stops, enough buffer → bottleneck keeps working → output is protected.
- Downstream space fills → bottleneck is blocked → output is lost.
- Bad item reaches the bottleneck → scarce time is consumed → one good item is displaced.
- Stock sits where it protects nothing → flow time grows → output does not.

**Refuted**

- "A buffer helps equally anywhere." It helps according to what it protects.
- "A bad item costs the same anywhere." After the bottleneck it has used time you cannot replace.
- "Keeping everyone busy maximizes output." The bottleneck sets the output.
