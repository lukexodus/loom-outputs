## Stack-Up: Small Errors Along a Chain

### Advance Organizer

**Goal.** Given several parts that fit together, find the largest and smallest gap they can produce, then judge whether it is safe to expect the extremes to be rare.

**Refresher.**

- *Variation and tolerance:* no two parts are identical, so a drawing gives a **nominal** (target) size and **tolerance limits**, such as $10.00 \pm 0.10$ mm, meaning 9.90 to 10.10 mm is accepted.
- *Fits and thermal growth:* a **clearance fit** leaves room, an **interference fit** overlaps, and heating changes sizes.

**When this applies.** Use it whenever one gap, overlap or total length depends on **two or more** parts in a line.

> [!question] Entry Prediction  
> Four blocks, each $10.00 \pm 0.10$ mm, must slide side by side into a slot that is exactly 40.20 mm long. Every block has passed inspection. **Must they fit?**

> [!check]- Answer & Why  
> **No.** Four blocks at the upper limit measure $4 \times 10.10 = 40.40$ mm, which is 0.20 mm too long.
>
> Inspection checked each block against its own limits. It never checked the **total**. "Every part is good" does not mean "the assembly is good".

### Conceptual Why + Worked Example

#### The dimension chain

A wheel sits in a U-shaped fork with a washer (a thin flat ring) on each side. The wheel needs a little end gap so that it can turn.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 310" width="100%" role="img" aria-label="Fork holding washer B, wheel C and washer D, leaving gap G inside width A">  
 <title>Dimension chain for the wheel gap (svg_diagram)</title>  
 <g stroke="currentColor" stroke-width="2" fill="currentColor" fill-opacity="0.12">  
 <path d="M60 55 H100 V220 H540 V55 H580 V245 H60 Z" />  
 <rect x="100" y="100" width="50" height="70" />  
 <rect x="150" y="70" width="300" height="130" />  
 <rect x="450" y="100" width="50" height="70" />  
 </g>  
 <g stroke="currentColor" stroke-width="1.5" fill="none">  
 <path d="M40 135 H600" stroke-dasharray="8 5" />  
 <path d="M100 35 H540 M100 27 V55 M540 27 V55" />  
 <path d="M100 265 H540 M100 250 V273 M150 250 V273 M450 250 V273 M500 250 V273 M540 250 V273" />  
 </g>  
 <g fill="currentColor" font-family="sans-serif" font-size="15" text-anchor="middle">  
 <text x="320" y="23">A: inside width of fork</text>  
 <text x="300" y="125">wheel</text>  
 <text x="125" y="292">B washer</text>  
 <text x="300" y="292">C wheel</text>  
 <text x="462" y="292">D washer</text>  
 <text x="535" y="292">G gap</text>  
 </g>  
</svg>

A **dimension chain** is the closed loop of sizes that decides one result, here the gap $G$. Start at one face of the gap, walk through every size that affects it, and return.

$$
G = A - B - C - D
$$

$A$ **adds** to the gap (a wider fork gives more room). $B$, $C$ and $D$ **subtract** from it (thicker parts give less room).

#### Worked example: will the wheel always turn freely?

**Requirement:** $G$ must be from 0.50 to 1.50 mm. Smaller risks rubbing; larger lets the wheel rattle.

| Link | Size (mm) | Effect on gap |
| --- | --- | --- |
| A, fork width | $30.00 \pm 0.15$ | adds |
| B, washer | $2.00 \pm 0.05$ | subtracts |
| C, wheel | $25.00 \pm 0.10$ | subtracts |
| D, washer | $2.00 \pm 0.05$ | subtracts |

**Step 1, nominal gap.** $30.00 - 2.00 - 25.00 - 2.00 = 1.00$ mm.  
*Why:* this is the target, before any variation.

**Step 2, smallest gap.** Use the **narrowest** fork with the **thickest** inner parts.

$$
G_{min} = 29.85 - (2.05 + 25.10 + 2.05) = 0.65
$$

*Why:* every link is pushed in the direction that closes the gap.

**Step 3, largest gap.** Use the widest fork with the thinnest parts.

$$
G_{max} = 30.15 - (1.95 + 24.90 + 1.95) = 1.35
$$

**Step 4, verdict.** 0.65 to 1.35 mm lies inside 0.50 to 1.50 mm. **Pass.**

This is **worst-case stack-up**: set every link to its most unhelpful limit. The shortcut is

$$
\text{gap variation} = \pm(0.15 + 0.05 + 0.10 + 0.05) = \pm 0.35
$$

Tolerances **always add**, even for links whose sizes subtract.

#### Add heat

Suppose the wheel is nylon, the fork and washers are steel, and everything warms by 60 °C. Using growth = coefficient × length × temperature rise, with typical values of $80 \times 10^{-6}$ per °C for nylon (it varies by grade) and $12 \times 10^{-6}$ for steel:

- The wheel grows about 0.12 mm, which closes the gap.
- The fork grows about 0.02 mm, which opens it.
- The washers grow about 0.003 mm in total.

The net effect is about $-0.10$ mm, so the hot worst-case minimum is $0.65 - 0.10 = 0.55$ mm. It still passes, but with little to spare. Heat pushes every assembly in a **known direction**, so add it with its sign.

#### Why are the extremes rare?

Go back to the four blocks. Model each block's size with a die: each face is one of six equally likely sizes.

| Die face | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| Block size (mm) | 9.90 | 9.94 | 9.98 | 10.02 | 10.06 | 10.10 |

Start with **two** dice. There are $6 \times 6 = 36$ equally likely combinations.

| Total | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Ways | 1 | 2 | 3 | 4 | 5 | 6 | 5 | 4 | 3 | 2 | 1 |

Only **one** way gives the largest total (6 and 6). **Six** ways give the middle total, because a high die can be paired with a low one. This is **random cancellation**.

With **four** dice there are $6^4 = 1296$ combinations:

- All four at the maximum (40.40 mm): 1 way, or **1 in 1296**.
- Any stack longer than the 40.20 mm slot (dice total 20 or more): $35 + 20 + 10 + 4 + 1 = 70$ ways, or **about 5.4%**.

So the *extreme* is very rare, but *failure* is not: about 1 assembly in 19 jams. Always ask how often the **requirement** is broken, not only how often the worst case occurs.

#### When errors stop cancelling

The dice assume two things:

- **Random and independent:** one block's size tells you nothing about the next.
- **No lean:** highs and lows are equally likely.

Now suppose a saw stop is set slightly long. Blocks come out only at 10.02, 10.06 or 10.10 mm, equally likely. **All are still in tolerance.** This is **one-sided drift**: the errors lean the same way.

There are $3^4 = 81$ combinations, and **50** of them exceed 40.20 mm.

| Same slot, same limits | Assemblies that jam |
| --- | --- |
| Random errors on both sides of nominal | 70/1296 ≈ **5%** |
| All blocks leaning long | 50/81 ≈ **62%** |

A wearing cutting tool can do this gradually: it removes less material, so outside sizes creep upward. These dice are teaching models. For real parts, you must measure to learn how the sizes actually fall.

```mermaid
flowchart TD
    A[Draw the dimension chain] --> B[Find worst-case min and max]
    B --> C{Both meet the requirement?}
    C -- Yes --> D[Pass for all in-limit parts]
    C -- No --> E{Is an occasional failure tolerable?}
    E -- No --> F[Change the design or limits]
    E -- Yes --> G{Measured errors independent, without drift?}
    G -- No or unknown --> F
    G -- Yes --> H[Estimate failure rate and plan to catch failures]
```

### Faded Example

A frame has a slot holding two plates and a washer. The gap must be **0.60 to 1.40 mm**.

| Link | Size (mm) |
| --- | --- |
| A, slot | $50.00 \pm 0.20$ |
| B, plate | $20.00 \pm 0.10$ |
| C, plate | $25.00 \pm 0.15$ |
| D, washer | $4.00 \pm 0.05$ |

> [!question] Complete the steps
>
> 1. Chain: $G = A - B - C - D$ (done)
> 2. Nominal gap: $50 - 20 - 25 - 4 = 1.00$ mm (done)
> 3. $G_{min} =$ ______
> 4. $G_{max} =$ ______
> 5. Verdict: ______
> 6. Change the slot tolerance only, so that the design passes: ______

> [!check]- Answer & Why  
> 3. $G_{min} = 49.80 - (20.10 + 25.15 + 4.05) = 0.50$ mm  
> 4. $G_{max} = 50.20 - (19.90 + 24.85 + 3.95) = 1.50$ mm  
> 5. **Fail** at both ends, by 0.10 mm.  
> 6. The allowed variation is $\pm 0.40$, but the chain has $\pm 0.50$. Tighten the slot from $\pm 0.20$ to $\pm 0.10$ mm.
>
> **Why:** the nominal gap sits midway between the requirements, so only the total variation needs to shrink. Had the nominal been off to one side, you could also have adjusted a nominal size.

### Boundary Conditions & Failure Modes

| Where reasoning breaks | Why | What to do |
| --- | --- | --- |
| Drift | Errors add up instead of cancelling | Measure actual sizes and watch for a lean |
| Shared cause (same batch, setup or temperature) | Parts are no longer independent | Treat their errors as moving together |
| Short chain | Few partners to cancel with: two dice hit an extreme total 2 times in 36 | Rely on worst case |
| High volume | Rare becomes regular: 1 in 1296 across 100,000 assemblies is about 77 | Count expected failures, not just the odds |
| Severe consequence | One failure may injure someone | Do not rely on rarity |
| Out-of-limit or borderline parts | Measurement uncertainty can let a bad part pass | Allow a margin at inspection |
| Heat or wear in service | The assembled size changes later | Add the effect with its sign |
| Tilted or bent parts | A straight-line sum of sizes misses the geometry | Analyse the shape, not only the lengths |

Worst-case stack-up promises a result **only if** the chain is complete and every part really is within its limits.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> A cover closes over a cavity holding two discs and a spring washer. The end gap must be **0.20 to 0.80 mm**.
>
> - Cavity: $18.00 \pm 0.10$ mm
> - Disc 1: $8.00 \pm 0.08$ mm
> - Disc 2: $6.00 \pm 0.06$ mm
> - Washer: $3.50 \pm 0.05$ mm
>
> (a) Does it pass at room temperature?  
> (b) In service, the discs grow by 0.04 mm in total and the cavity grows by 0.01 mm. Does it still pass?

> [!check]- Answer & Why  
> **(a) Yes.** The nominal gap is $18.00 - 17.50 = 0.50$. The variation is $\pm(0.10 + 0.08 + 0.06 + 0.05) = \pm 0.29$. The gap runs from **0.21 to 0.79 mm**.
>
> **(b) No.** The net change is $+0.01 - 0.04 = -0.03$ mm. The minimum becomes **0.18 mm**, below 0.20.
>
> **Why:** a design with only 0.01 mm to spare when cold has no room for a predictable change in service.

> [!question] Transfer: the assembly-floor report  
> Six spacers, each $5.00 \pm 0.05$ mm, stack in a space with a usable length of 30.18 mm. Jams have risen sharply this month. An engineer writes: "Every spacer passed inspection, and errors cancel, so the spacers cannot be the cause."
>
> Judge both claims, and state what evidence you would collect.

> [!check]- Answer & Why  
> **"They passed, so they cannot be the cause" is false.** Worst case is $6 \times 5.05 = 30.30$ mm, which exceeds 30.18.
>
> **"Errors cancel" is unproven.** Cancellation needs random, independent errors without drift. A sharp rise in jams makes drift a suspect, but does not prove it. If every spacer were 0.04 mm long, each would pass, yet every stack would be $30.24$ mm and jam.
>
> **Evidence:** measure actual spacer sizes from this month and last, and check for a lean. Also measure the receiving space, and check tool wear, setup, temperature and the measuring instrument. The cause could be the space rather than the spacers.

### Retention Anchors

**Decision triggers**

- "Several parts share one gap": draw the chain.
- "Every part passed, but it won't assemble": compute the stack-up.
- "It's very unlikely": ask about independence, drift, volume and consequence.

**Invariants**

- Nominal result = sizes that add − sizes that subtract.
- Worst-case variation = **sum of all tolerances**.
- Random independent errors make extreme totals rare, **not impossible**.

**Error traps**

- Subtracting a tolerance because its part subtracts from the gap.
- Assuming parts in tolerance guarantee an assembly that works.
- Assuming errors cancel when they share a cause or lean one way.
- Quoting the odds of the absolute worst case as the odds of failure.
