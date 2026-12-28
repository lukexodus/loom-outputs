## Yield Through Many Steps

### Advance Organizer

**Goal.** By the end, you can work out how many items get through a whole process without needing a fix, and how much bottleneck capacity the fixes use up.

**What you need first:**

- **Long-run fraction:** "90% pass" means that over many items, about 90 of every 100 pass.
- **Defect escape (previous unit):** A defect that gets past the step where it was made tends to cost more the further it travels.
- **Protecting the bottleneck (Chapter 2):** An hour lost at the slowest-capacity step is an hour lost for the whole system.

**One warm-up skill: a share of a share.** Start with 100 cookies. Baking goes well for 90% of them, leaving 90 good ones. Icing goes well for 90% *of those 90*, leaving 81. The second percentage applies only to what is left, not to the original 100.

**When to use this procedure:** work passes through several steps in a row, and any step can produce something that must be redone or thrown away.

All scenarios and numbers in this unit are invented for practice.

> [!question] Entry Prediction  
> A process has 10 steps. At each step, 98% of items come out right on the first try. You follow 1,000 items. About how many get through all 10 steps without a single problem: 980, 900, or 820?

> [!check]- Answer & Why  
> **About 817, so 820 is closest.**
>
> Each step loses 2% of the items that are still problem-free when they reach it:
>
| After step | Still problem-free |
| --- | --- |
| 1 | 980 |
| 2 | 960.4 |
| 3 | 941.2 |
| 5 | 903.9 |
| 10 | 817.1 |
>
> The answer 980 describes **one** step, not ten. Small losses stack up because every step gets a new chance to spoil an item. (Decimals are fine here, since these are long-run averages.)

### Conceptual Why + Worked Example

#### Stage 1: Follow 1,000 mugs

A shop makes custom mugs in three steps: **print** the design, **heat-press** it onto the mug, then **pack** it.

| Step | Problem-free mugs arriving | Share done right first time | Problem-free mugs leaving |
| --- | --- | --- | --- |
| Print | 1,000 | 90% | 900 |
| Press | 900 | 80% | 720 |
| Pack | 720 | 95% | 684 |

Now we can name what you just did.

- **First-pass yield** is the share of items that a single step gets right on the first try, with no redo. For the press, it is 80%.
- **Compounded yield** is the share of items that get through *every* step right on the first try. Here it is 684 out of 1,000, or 68.4%.

The table is repeated multiplication:

$$
0.90 \times 0.80 \times 0.95 = 0.684
$$

**Why multiply instead of average?** The average of the three yields is about 88%. That answers "how good is a typical step?" It does not answer "how many mugs made it through all of them?"

> [!question] Checkpoint  
> A process has two steps, with first-pass yields of 50% and 90%. Out of 200 items, how many get through both with no redo? Explain why you do not take 90% of 200 at the second step.

> [!check]- Answer & Why  
> **90 items.** The first step leaves $200 \times 0.50 = 100$ problem-free. The second leaves $100 \times 0.90 = 90$.
>
> We are counting items with a clean record. The 100 items that already needed a fix cannot become "right first time" again, so the second percentage applies only to the other 100.

#### Stage 2: Where did the other 316 mugs go?

Suppose every failed mug is redone at the same step, and the redo always works. (A redo may use a fresh blank mug; we are tracking the order.) The shop then ships **1,000 good mugs out of 1,000**. The shipping count looks perfect.

Yet only 684 were right the first time. The other 316 went through at least one fix.

A **hidden rework loop** is this path where a failed item is redone and sent onward, so a count of good finished items never shows it.

```mermaid
flowchart LR
    A["1,000 orders"] --> P["Print<br/>90 per hour"]
    P --> H["Press<br/>60 per hour<br/>BOTTLENECK"]
    H --> K["Pack<br/>100 per hour"]
    K --> G["1,000 good mugs"]
    P -. "100 redos" .-> P
    H -. "200 redos" .-> H
    K -. "50 redos" .-> K
```

There are 350 redos but only 316 affected mugs, because some mugs needed a fix at more than one step.

#### Stage 3: What the loop costs

The capacities in the diagram count **attempts** per hour. A redo is an extra attempt.

| Step | Attempts for 1,000 good mugs | Attempts per good mug | Good mugs per hour |
| --- | --- | --- | --- |
| Print | 1,100 | 1.10 | $90 \div 1.10 = 81.8$ |
| Press | 1,200 | 1.20 | $60 \div 1.20 = 50$ |
| Pack | 1,050 | 1.05 | $100 \div 1.05 = 95.2$ |

**Step by step, with reasons:**

1. **Count attempts at each step**, because redos take time even though they add no extra mug.
2. **Divide capacity by attempts per good mug**, to turn "attempts per hour" into "good mugs per hour."
3. **Take the smallest result**, because the bottleneck sets the system's pace. The system makes 50 good mugs per hour.

Without press redos, the press could finish 60 per hour. Rework removes 10 mugs per hour, or **80 mugs in an 8-hour day**.

The press can be busy 100% of the time while one sixth of its attempts are redos. "Busy" does not mean "producing extra good output."

**Which fix raises output?**

- Making printing perfect leaves output at **50 per hour**, since the press is still the limit. It can still save ink and labor.
- Raising press yield from 80% to 90% gives $60 \div 1.10 = 54.5$ per hour.

### Faded Example

An office processes applications in three steps. Every failure is redone at the same step, and the redo works.

| Step | Capacity (attempts per hour) | First-pass yield | Problem-free, from 1,000 | Attempts per good item | Good items per hour |
| --- | --- | --- | --- | --- | --- |
| Enter data | 40 | 90% | 900 | 1.10 | 36.4 |
| Review | 30 | 75% | ? | ? | ? |
| Mail | 50 | 96% | ? | ? | ? |

> [!question] Fill the gaps  
> Complete the table. Then state the compounded yield, the system's good output per hour, and the output lost to rework at the bottleneck.

> [!check]- Answer & Why
>
| Step | Problem-free | Attempts per good item | Good items per hour |
| --- | --- | --- | --- |
| Review | $900 \times 0.75 = 675$ | 1.25 | $30 \div 1.25 = 24$ |
| Mail | $675 \times 0.96 = 648$ | 1.04 | $50 \div 1.04 = 48.1$ |
>
> - **Compounded yield: 64.8%**, the share with no redo anywhere.
> - **System output: 24 per hour**, set by review, the smallest of the three rates.
> - **Lost: 6 per hour**, since review could finish 30 with no redos.
>
> Compounded yield describes the whole path. Output depends on capacity *and* redo load at each step, so you need both calculations.

### Boundary Conditions & Failure Modes

**1. A redo can fail too.** Suppose each press attempt, including a redo, works 80% of the time. For 1,000 mugs you get 200 redos, then 40 repeat redos, then 8, and so on. The total approaches 1,250 attempts:

$$
\text{attempts per good item} = \frac{1}{\text{yield}} = \frac{1}{0.80} = 1.25
$$

The press now finishes $60 \div 1.25 = 48$ good mugs per hour.

**2. Failures may pile up on the same items.** Take 100 items and two steps that each fail 10. If the *same* 10 fail both times, 90 are problem-free, not 81. Multiplying is right only if each step's percentage holds for the items that are still problem-free when they arrive.

**3. Late discovery can load the bottleneck.** Suppose the 100 print flaws are noticed only *after* pressing. Those mugs must be reprinted **and pressed again**. If the extra pressing works, press attempts rise from 1,200 to 1,300, and output falls to $60 \div 1.3 = 46.2$ per hour. Checking prints before the press protects its time.

**4. Scrap is not rework.** If failed mugs are thrown away, you must start more. Finishing 1,000 good mugs takes about $1{,}000 \div 0.684 = 1{,}462$ starts. The press must make $1{,}000 \div (0.80 \times 0.95) \approx 1{,}316$ attempts, including mugs later spoiled in packing.

**5. Extra starts are not a cure.** Starting spare mugs can cover a shortfall in the count, but it adds no press minutes. A pile of spares can also make the loss easier to ignore.

**6. Yield does not tell you the cause.** An 80% press yield shows where redos happen and how often. It does not show that the operator is at fault. The cause could lie in materials, settings, instructions or something else, and it needs investigating.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A bicycle line has four steps. Failures are redone at the same step, and redos work.
>
| Step | Capacity (attempts per hour) | First-pass yield |
| --- | --- | --- |
| Frame | 25 | 95% |
| Wheels | 20 | 85% |
| Brakes | 30 | 90% |
| Final adjust | 24 | 100% |
>
> 1. Out of 1,000 bikes, how many need no redo?
> 2. What is the good output per hour?
> 3. You can make one change: raise brake yield to 99%, **or** raise wheel yield to 90%. Which raises output?

> [!check]- Answer & Why
>
> 1. $1{,}000 \times 0.95 \times 0.85 \times 0.90 \times 1.00 \approx 727$ bikes.
> 2. The rates are: frame $25 \div 1.05 = 23.8$, wheels $20 \div 1.15 = 17.4$, brakes $30 \div 1.10 = 27.3$, final $24$. **Output is 17.4 per hour**, limited by wheels.
> 3. **Improve the wheels.** Output rises to $20 \div 1.10 = 18.2$ per hour. Improving brakes leaves it at 17.4.
>
> The brake change gives the *higher* compounded yield (about 80%, against 77% for the wheel change) but no extra output. A better overall yield and a faster system are different goals, so check where the redo time lands.

> [!question] Transfer: the claims office  
> A manager reports that 99% of finished insurance claims pass the final audit, yet the pile of waiting claims keeps growing.
>
> - 36 claims arrive per day.
> - One assessor can do 40 assessments per day.
> - 25% of claims arrive at the assessor with an intake error. The assessor spends a full assessment finding it, sends the claim back, and later assesses it again. The second assessment succeeds.
> - Intake staff have spare time and could catch all these errors before the assessor sees them.
>
> Why is the pile growing, and how fast? What would you change? If 60 claims are already waiting when the change takes effect, how long will clearing them take?

> [!check]- Answer & Why  
> **The hidden loop overloads the assessor.** Each claim needs 1.25 assessments, so 36 claims need 45 assessments per day against a capacity of 40.
>
> The assessor can finish only $40 \div 1.25 = 32$ claims per day. The backlog grows by $36 - 32 = 4$ claims per day.
>
> **The 99% figure** describes claims after all the fixing. The first-pass yield at intake is only 75%.
>
> **Change:** check claims at intake, before assessment. Each claim then needs one assessment, leaving spare capacity of $40 - 36 = 4$ per day.
>
> **Clearing time:** $60 \div 4 = 15$ working days.
>
> Telling the assessor to stay busier would not help if the assessor is already fully loaded. Removing the repeat assessments frees real capacity.

### Retention Anchors

**Decision triggers**

- "Each step is above 90%, so we're fine" → multiply along the whole path.
- "Everything ships correct, but we're behind" → look for redo loops.
- "Which defect should we fix first for more output?" → find the redos using bottleneck time.

**Invariants** (under the conditions above)

- Compounded yield can never be higher than the lowest first-pass yield.
- A redo uses capacity without adding another finished item.
- Good output is set by the smallest "good items per hour" across the steps.

**Common error traps**

| Trap | Correction |
| --- | --- |
| Averaging step yields | Multiply them, checking that the percentages apply to problem-free arrivals. |
| "Ten steps at 98% give about 98%" | They give about 82%. |
| "It was fixed, so it cost nothing" | Count the extra attempts and where they happen. |
| Reading final quality as first-pass yield | Ask how many items needed no redo. |

**One sentence to keep:** follow 1,000 items to see who gets through clean, then count the extra attempts to see what the fixes cost.
