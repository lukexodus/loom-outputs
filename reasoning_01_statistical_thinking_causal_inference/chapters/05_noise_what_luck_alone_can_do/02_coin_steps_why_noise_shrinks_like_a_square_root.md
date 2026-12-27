## Coin Steps: Why Noise Shrinks Like a Square Root

### Advance Organizer

You are in the chapter on **noise**, meaning what luck alone can do. So far you have seen that dealing from the same deck again gives different results. This unit answers the next question: **how different?**

Three earlier ideas do the work:

- A **chance** is the long-run share of times something happens.
- **Squaring** a number builds a square of tiles from a side length.
- A **square root** recovers the side length from the tile count.

By the end, you will be able to look at a percentage in a report and estimate in your head how far luck could have pushed it.

> [!question] Entry Prediction  
> Commit to both answers, with a one-line reason for each.
>
> 1. You flip a fair coin and record the **gap** between the number of heads and tails. Going from 100 flips to 400 flips, does the usual size of the gap shrink, stay the same, double, or grow four times?
> 2. A random poll of 100 people can easily be off by about 10 percentage points through luck. How many people would cut that to about 5 points: 200, 400, or 1,000?

> [!check]- Answer & Why
>
> 1. **It doubles**, from about 10 to about 20. The gap grows with the square root of the number of flips, and $\sqrt{400}$ is twice $\sqrt{100}$.
> 2. **400.** Halving the luck in a percentage takes four times as many people. If you chose 200, you expected noise to shrink in step with sample size. The derivation below shows why it shrinks more slowly.

---

### Concrete-to-Abstract Model

#### A report to doubt

> **BUS LANE SUPPORT SURGES FROM 45% TO 55% IN ONE WEEK**  
> Each figure comes from a new random poll of 100 residents.

A **random poll** gives every person in the town the same chance of being picked. Suppose exactly half the town supports the lane, both weeks. Then each person picked works like a coin flip: heads for "support", tails for "oppose". How far from 50% can 100 such flips land?

#### The coin-step walk

Start at 0. Each head is one step up (+1), and each tail is one step down (−1). This is a **coin-step walk**, also called a random walk. Where you stand is always heads minus tails.

```mermaid
flowchart TD
    S["Start<br/>gap 0, squared 0"]
    S -->|tails| A["gap -1, squared 1"]
    S -->|heads| B["gap +1, squared 1"]
    A -->|tails| C["gap -2, squared 4"]
    A -->|heads| D["gap 0, squared 0<br/>(two routes arrive here)"]
    B -->|tails| D
    B -->|heads| E["gap +2, squared 4"]
```

The plain average of the gap is 0, because the plus and minus results cancel. That says nothing about how far from 0 you usually are. **Squaring** removes the minus sign, so we track the squared gap.

After two flips there are four equally likely routes, with squared gaps 4, 0, 0 and 4. Their average is **2**.

#### What one more flip does

Say the gap is currently 3, so the squared gap is 9 tiles. The next flip moves the gap to 4 or to 2.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 430 180" role="img" aria-label="A 3 by 3 square of tiles loses 5 tiles after tails or gains 7 tiles after heads (svg_diagram)" style="max-width:100%;height:auto;color:inherit">  
<title>One flip from a gap of 3 (svg_diagram)</title>  
<g fill="`#4a90d9`" fill-opacity="0.45" stroke="currentColor">  
<rect x="30" y="76" width="22" height="22" /><rect x="52" y="76" width="22" height="22" /><rect x="30" y="98" width="22" height="22" /><rect x="52" y="98" width="22" height="22" />  
<rect x="170" y="54" width="22" height="22" /><rect x="192" y="54" width="22" height="22" /><rect x="214" y="54" width="22" height="22" /><rect x="170" y="76" width="22" height="22" /><rect x="192" y="76" width="22" height="22" /><rect x="214" y="76" width="22" height="22" /><rect x="170" y="98" width="22" height="22" /><rect x="192" y="98" width="22" height="22" /><rect x="214" y="98" width="22" height="22" />  
<rect x="310" y="54" width="22" height="22" /><rect x="332" y="54" width="22" height="22" /><rect x="354" y="54" width="22" height="22" /><rect x="310" y="76" width="22" height="22" /><rect x="332" y="76" width="22" height="22" /><rect x="354" y="76" width="22" height="22" /><rect x="310" y="98" width="22" height="22" /><rect x="332" y="98" width="22" height="22" /><rect x="354" y="98" width="22" height="22" />  
</g>  
<g fill="`#e8913a`" fill-opacity="0.65" stroke="currentColor">  
<rect x="310" y="32" width="22" height="22" /><rect x="332" y="32" width="22" height="22" /><rect x="354" y="32" width="22" height="22" /><rect x="376" y="32" width="22" height="22" /><rect x="376" y="54" width="22" height="22" /><rect x="376" y="76" width="22" height="22" /><rect x="376" y="98" width="22" height="22" />  
</g>  
<g fill="none" stroke="currentColor" stroke-dasharray="3 3">  
<rect x="30" y="54" width="22" height="22" /><rect x="52" y="54" width="22" height="22" /><rect x="74" y="54" width="22" height="22" /><rect x="74" y="76" width="22" height="22" /><rect x="74" y="98" width="22" height="22" />  
</g>  
<g stroke="currentColor" fill="none">  
<path d="M160 87 H108 M116 82 L108 87 L116 92" />  
<path d="M248 87 H300 M292 82 L300 87 L292 92" />  
</g>  
<g fill="currentColor" font-size="12" text-anchor="middle" font-family="sans-serif">  
<text x="134" y="78">tails</text><text x="274" y="78">heads</text>  
<text x="63" y="140">gap 2: 4 tiles</text><text x="63" y="158">lose 5</text>  
<text x="203" y="140">gap 3: 9 tiles</text><text x="203" y="158">now</text>  
<text x="354" y="140">gap 4: 16 tiles</text><text x="354" y="158">gain 7</text>  
</g>  
</svg>

Heads gains 7 tiles and tails loses 5. Each happens half the time, so the average change is $(7 - 5) / 2 = 1$ tile. The same thing happens from other starting points:

| Gap now | Squared now | After heads | After tails | Average after | Change |
| --- | --- | --- | --- | --- | --- |
| 0 | 0 | 1 | 1 | 1 | **+1** |
| 3 | 9 | 16 | 4 | 10 | **+1** |
| 10 | 100 | 121 | 81 | 101 | **+1** |

**Why it always works:** for a gap of size $d$, moving outward adds two strips of $d$ tiles plus 1 corner tile. Moving inward removes two strips of $d$ tiles, but the two strips share a corner, so you remove one tile fewer than $2d$.

$$
\text{average change} = \frac{(2d + 1) - (2d - 1)}{2} = \frac{2}{2} = 1
$$

The strips cancel, and exactly 1 is left.

#### The rule that stays fixed

The walk starts at 0, and every flip adds 1 **on average** to the squared gap, wherever the walk happens to be. So after $n$ flips:

$$
\text{average squared gap} = n
$$

Take the square root to get back from tiles to steps. We call the result the **typical wiggle** of the gap:

$$
\text{typical wiggle} = \sqrt{n}
$$

This is a typical size, not a promise about one run. It is also slightly different from the plain average distance (for 4 flips, the typical wiggle is 2 and the plain average distance is 1.5).

#### From the gap to a percentage

With 400 flips, the typical gap is 20. A gap of 20 means 210 heads and 190 tails, which is 52.5% heads. That is **2.5 points** from 50%.

A gap of 20 puts heads only 10 above half. In general, the share of heads moves by half the gap, divided by $n$:

$$
\text{typical wiggle of the share} = \frac{\sqrt{n}}{2n} = \frac{1}{2\sqrt{n}}
$$

One typical wiggle is not a generous allowance, since luck often goes further. A standard result, which we use here without deriving it, is that for reasonably large samples about 95 results in 100 land within **two** typical wiggles. Two of them give the **rough luck margin**:

$$
\text{rough luck margin} \approx \frac{1}{\sqrt{n}}
$$

| People or flips ($n$) | Typical gap | Typical wiggle of share | Rough luck margin |
| --- | --- | --- | --- |
| 100 | 10 | 5 points | 10 points |
| 400 | 20 | 2.5 points | **5 points** |
| 1,600 | 40 | 1.25 points | 2.5 points |
| 10,000 | 100 | 0.5 points | 1 point |

**Back to the bus lane.** With 100 people, the margin is about 10 points. Results of 45% and 55% are each only one typical wiggle from 50%. Support may have risen, but these two polls do not show it.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example

**Report:** "A random poll of 400 voters, all of whom answered, finds 53% support. A majority backs the measure."

| Step | Work | Why this step |
| --- | --- | --- |
| 1. Check the draw | Random, and everyone answered | The coin model needs luck to decide who gets in. |
| 2. Take the root | $\sqrt{400} = 20$ | Luck scales with the square root of $n$. |
| 3. Find the margin | $1/20 = 0.05$, or 5 points | This covers about two typical wiggles. |
| 4. Build the range | 53 − 5 to 53 + 5, so 48% to 58% | These are roughly the true values that fit the result. |
| 5. Judge the claim | 50% is inside the range | A true split of half or slightly less could produce 53%. |

**Verdict:** the poll leans toward support but does not establish a majority.

#### Your turn

> [!question] Faded step  
> **Report:** "A random poll of 2,500 residents, all of whom answered, finds 46% support. Fewer than half back the plan."
>
> Step 1 is done: the draw is random and complete. Supply $\sqrt{n}$, the margin, the range and the verdict.

> [!check]- Answer & Why
>
> - $\sqrt{2{,}500} = 50$.
> - The margin is $1/50 = 0.02$, or 2 points.
> - The range is 44% to 48%.
> - **Verdict:** the whole range is below 50%, so luck of the draw is a poor explanation for the shortfall. The claim holds up.
>
> The sample is large enough that the margin (2 points) is smaller than the distance from 46% to 50% (4 points).

#### Misconception: "Doubling the sample halves the noise"

A newsroom raises its sample from 400 to 800, expecting the margin to fall from 5 points to 2.5.

| Sample | $\sqrt{n}$ | Rough margin |
| --- | --- | --- |
| 400 | 20 | 5 points |
| 800 | about 28 | about 3.5 points |
| 1,600 | 40 | 2.5 points |

Doubling cuts the margin by less than a third. A square with twice as many tiles has a side only about 1.4 times as long. To double the side, you need **four times** the tiles, so halving the margin takes four times the sample.

#### Where the rule stops

| Limit | What happens |
| --- | --- |
| **People are not randomly drawn** (self-selection, nonresponse) | The margin does not cover who is missing. A larger sample can settle very steadily on the wrong number. |
| **Answers are not independent** (whole households answer alike) | 400 answers can be worth fewer than 400 separate flips, so the real margin is wider. |
| **The share is near 0% or 100%** | The rule is too generous. At 10% with 400 people, the margin is nearer 3 points than 5. It works best for shares of about 30% to 70%. |
| **You are comparing two groups** | $1/\sqrt{n}$ is for one percentage. The gap between two percentages needs its own margin, not derived here. |
| **You treat the margin as a wall** | About 5 random polls in 100 miss by more than two typical wiggles. |

---

### Exit Check (Production & Transfer)

> [!question] Explain it  
> A classmate says: "Noise shrinks with more flips. So after 10,000 flips, heads and tails must be nearly tied, and if heads is ahead, tails is due."
>
> Correct this. Compare 100 flips with 10,000 flips, and explain what grows and what shrinks.

> [!check]- Answer & Why
>
> - The typical **gap in counts** grows from 10 to 100, because it follows $\sqrt{n}$.
> - The typical **wiggle in the share** shrinks from 5 points to 0.5 points, because the gap grows much more slowly than the number of flips it is divided by.
> - Tails is not "due". From any gap, the next flip is still equally likely to go up or down. The share settles because later flips **dilute** an early lead, not because they pay it back.

> [!question] Apply it  
> A software company reports two studies of a new screen layout.
>
> - **Study A:** 100 users picked at random from all accounts, all of whom answered. 57% prefer the new layout.
> - **Study B:** a pop-up shown only inside the new layout, answered by 10,000 users who chose to respond. 57% prefer it.
>
> The company says both show that most users prefer the new layout. Judge each study. Then find how many random users Study A would need for a margin of about 2.5 points.

> [!check]- Answer & Why
>
> - **Study A:** the margin is $1/\sqrt{100}$, or 10 points, giving 47% to 67%. Half or less is still inside, so a majority is not established.
> - **Study B:** the arithmetic gives a margin of 1 point, but it does not apply. Users who disliked the layout and switched back or left never see the pop-up, and the rest decide for themselves whether to answer. The large sample does nothing to bring the missing users back. The claim about all users is not supported.
> - **Sample needed:** set $1/\sqrt{n} = 0.025$. Then $\sqrt{n} = 40$ and $n = 1{,}600$.
>
> The order of judgment matters: first ask **who got in**, then ask **how far luck could move the number**.

---

### Retention Anchors

**Core primitives**

- Coin-step walk: +1 for heads, −1 for tails.
- Each flip adds 1, on average, to the squared gap.
- Typical wiggle of the gap: $\sqrt{n}$.
- Rough luck margin for a percentage: $1/\sqrt{n}$.

**Cause and effect**

- More flips → typical gap in **counts** grows, like $\sqrt{n}$.
- More flips → typical wiggle in the **share** shrinks, like $1/\sqrt{n}$.
- Four times the sample → half the margin.

**Boundary conditions**

- The margin describes the luck of a random, independent draw.
- It is roughest for tiny samples and for shares far from the middle.
- It says nothing about self-selection, nonresponse, or what caused a difference.

**One number to carry:** a random poll of 400 has a luck margin of about 5 points.
