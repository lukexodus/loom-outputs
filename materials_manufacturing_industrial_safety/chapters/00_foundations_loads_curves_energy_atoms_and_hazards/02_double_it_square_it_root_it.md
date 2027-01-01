## Double It, Square It, Root It

### Advance Organizer

A storeroom has run out of 20 mm steel rod for a hanger. Someone fits a 10 mm rod and reasons, "Half as thick, so half as strong. We're only hanging a light load." The reasoning is wrong: the thinner rod holds only a **quarter** as much.

**Goal:** when one dimension or load changes, predict what happens to everything that depends on it.

**What you already have:**

- From the stiletto unit: load per area is force divided by the area carrying it. N/mm² is the same as MPa.
- On a calculator, $x^2$ means $x \times x$. The square root $\sqrt{x}$ is the number that gives $x$ when squared.

**New terms:**

- A **multiplier** $k$ is new value ÷ old value. Going from 10 mm to 20 mm gives $k = 2$.
- **Proportional scaling:** the output gets the *same* multiplier as the input ($k$).
- **Square-law scaling:** the output gets the multiplier *squared* ($k^2$).
- **Square-root scaling:** the output gets the *square root* of the multiplier ($\sqrt{k}$).

**When to use this:** you know one case, something changes by a known factor, and you want the new case without starting over.

> [!question] Entry Prediction  
> A round rod 10 mm across snaps when pulled with about 31,400 N. Both questions use the same material.
>
> 1. What pull snaps a 20 mm rod?
> 2. What diameter is needed to carry *twice* the 10 mm rod's pull?
>
> Write down both guesses before opening the answer.

> [!check]- Answer & Why
>
> 1. About **125,700 N**, four times as much. The pull is shared over the cut face of the rod, and doubling the diameter makes that face four times as large. The tempting answer, 62,800 N, doubles the wrong thing.
> 2. About **14.1 mm**, not 20 mm. You only need twice the *area*, and area grows with the square of diameter, so the diameter grows by $\sqrt{2} \approx 1.41$.

---

### Conceptual Why + Worked Example

#### Why the multiplier gets squared

The **cross-sectional area** is the area of the face you would see if you sawed straight across the rod. For a round rod of diameter $d$:

$$
A = \frac{\pi d^2}{4}
$$

Replace $d$ with $kd$, a rod $k$ times as thick:

$$
A_{\text{new}} = \frac{\pi (kd)^2}{4} = k^2 \times \frac{\pi d^2}{4} = k^2 A_{\text{old}}
$$

The $\pi/4$ is the same before and after, so it does not affect the multiplier. Only $k^2$ is left.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 380 190" width="100%" style="max-width:420px" role="img" aria-label="Doubling the diameter gives four times the area (svg_diagram)">  
<title>Doubling the diameter gives four times the area (svg_diagram)</title>  
<g fill="none" stroke="currentColor" stroke-width="1.5">  
<rect x="40" y="80" width="60" height="60" />  
<circle cx="70" cy="110" r="30" fill="currentColor" fill-opacity="0.2" />  
<rect x="200" y="20" width="120" height="120" />  
<circle cx="260" cy="80" r="60" fill="currentColor" fill-opacity="0.2" />  
<path d="M260 20 V140 M200 80 H320" stroke-dasharray="4 4" />  
</g>  
<g fill="currentColor" font-size="13" text-anchor="middle" font-family="sans-serif">  
<text x="70" y="160">width d</text>  
<text x="70" y="178">1 square tile</text>  
<text x="260" y="160">width 2d</text>  
<text x="260" y="178">4 square tiles</text>  
</g>  
</svg>

Each circle fills the same share (about 79%) of its surrounding square. The big square holds four of the small squares, so the big circle has four times the area of the small one.

#### The three patterns

| Input multiplier $k$ | Proportional: $k$ | Square law: $k^2$ | Square root: $\sqrt{k}$ |
| --- | --- | --- | --- |
| 0.5 | 0.5 | **0.25** | 0.71 |
| 2 | 2 | **4** | 1.41 |
| 3 | 3 | **9** | 1.73 |
| 4 | 4 | **16** | **2** |

For rods of one material, these link up as follows:

- **Snapping pull is proportional to area.** Twice the area, at the same load per area, carries twice the pull.
- **Area follows the square law of diameter.**
- **Required diameter follows the square root of the pull.** To double the diameter you need four times the pull.

#### The procedure

```mermaid
flowchart TD
    A["Name what changes and what you want"] --> B["Check that everything else stays fixed"]
    B --> C["Find k = new input / old input"]
    C --> D{"How does the output depend on the input?"}
    D -->|"Input times a fixed number"| E["Multiply old output by k"]
    D -->|"Input squared"| F["Multiply old output by k squared"]
    D -->|"Square root of input"| G["Multiply old output by root k"]
    E --> H["Sanity check size and direction"]
    F --> H
    G --> H
```

#### Worked example

Assume a material that snaps when the load per area reaches 400 MPa. This is a made-up round number, not a datasheet value.

**Part A: thicker rod.** Find the snapping pull for 10 mm and 20 mm rods.

1. **Area of the 10 mm rod:** $\pi \times 10^2 / 4 = 78.5 \text{ mm}^2$. *Why: the area is what shares the pull.*
2. **Snapping pull:** $400 \times 78.5 \approx 31{,}400$ N. *Why: force = load per area × area, rearranged from the stiletto unit.*
3. **Multiplier:** $k = 20/10 = 2$. *Why: diameter is the only thing changing.*
4. **Area multiplier:** $k^2 = 4$. *Why: area depends on diameter squared.*
5. **New snapping pull:** $4 \times 31{,}416 \approx 125{,}700$ N. *Why: pull is proportional to area, so it also gets the 4.*

**Part B: working backwards.** What diameter carries twice the 10 mm rod's snapping pull, at the point of snapping?

1. **Pull multiplier:** 2. *Why: this is now the input.*
2. **Area multiplier:** 2. *Why: same load per area, so area is proportional to pull.*
3. **Diameter multiplier:** $\sqrt{2} = 1.414$. *Why: we need $k^2 = 2$, so $k = \sqrt{2}$.*
4. **New diameter:** $10 \times 1.414 = 14.1$ mm.
5. **Check:** $\pi \times 14.14^2 / 4 = 157 \text{ mm}^2$, which is twice 78.5. ✓

A rod sized to its snapping point has nothing to spare. These figures show how sizes scale, not what is acceptable to hang from a rod.

---

### Faded Example

> [!question] Fill in the blanks  
> To save material, a 16 mm tie rod (a rod that holds things by being pulled) is replaced with a 12 mm one. It carries 30,000 N. Assume the material snaps at 250 MPa.
>
> 1. Diameter multiplier: $k = 12/16 =$ ______
> 2. Area multiplier: ______
> 3. Old load per area: $30{,}000 \div (\pi \times 16^2/4) =$ ______ MPa
> 4. New load per area: old value ______ (multiply or divide?) by the area multiplier = ______ MPa
> 5. Verdict: ______, because ______

> [!check]- Answer & Why
>
> 1. $k = 0.75$.
> 2. $k^2 = 0.5625$.
> 3. $30{,}000 \div 201 \approx 149$ MPa.
> 4. **Divide:** $149 / 0.5625 \approx 265$ MPa. The same force is shared over less area, so the load per area must go *up*.
> 5. **The rod snaps,** because 265 MPa is above 250 MPa.
>
> The diameter fell by 25%, but the area (and the material used) fell by about 44%, and the load per area rose by about 78%. A change that looks modest on a drawing is much larger at the cut face.

---

### Boundary Conditions & Failure Modes

#### 1. Only one direction changes

Square-law scaling applies when **both** directions across the face grow together. Take a flat bar 20 mm wide and 5 mm thick (100 mm²):

| Change | New area | Area multiplier |
| --- | --- | --- |
| Double width only | 40 × 5 = 200 mm² | 2 |
| Double width and thickness | 40 × 10 = 400 mm² | 4 |

Hollow tubes need the same care. A tube 20 mm outside and 16 mm inside has a 2 mm wall and about 113 mm² of material. Doubling the wall to 4 mm (12 mm inside) gives about 201 mm², a multiplier of 1.78. When in doubt, calculate both areas.

#### 2. Two things change at once

Handle each separately, then combine them. If the pull doubles **and** the diameter doubles, load per area gets $2 \div 4 = 0.5$.

#### 3. A fixed amount is added on

Multipliers fail when part of the total does not change with the input. Compare two ways of making a plastic clip, using illustrative prices:

- **3D printing** builds each clip layer by layer, at $6 per clip.
- **Injection molding** forces plastic into a reusable shaped block called a mold. The mold costs $4,000 once, then each clip costs $0.50.

| Clips | Printing | Molding |
| --- | --- | --- |
| 100 | $600 | $4,050 |
| 200 | $1,200 | $4,100 |
| 2,000 | $12,000 | $5,000 |

Printing cost is proportional to the number of clips: double the clips, double the cost. Molding cost is **not** proportional: going from 100 to 200 clips adds only about 1%.

Setting $6N = 4000 + 0.5N$ gives $N \approx 727$, where $N$ is the number of clips. Printing is cheaper up to 727, and molding is cheaper from 728. Success with 10 printed parts therefore says little about the economics of 10,000.

#### 4. The material is not the same at every size

The rod method assumes both sizes snap at the same load per area. In real products, thick and thin pieces of nominally the same material can differ because they were processed differently. Use scaling for a first estimate, then check the supplier's figure for the actual size.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: size the replacement  
> A 12 mm round rod carries 9,000 N at an accepted load per area. A new job needs 27,000 N without exceeding that load per area. Rods come in 18, 20 and 22 mm. Which do you choose?

> [!check]- Answer & Why  
> **22 mm.**
>
> - The pull multiplier is 3, so the area multiplier must be at least 3.
> - The diameter multiplier is $\sqrt{3} \approx 1.73$, giving $12 \times 1.73 = 20.8$ mm.
> - Round **up**. A 20 mm rod gives only $(20/12)^2 = 2.78$ times the area, which is short of 3.
>
> A 36 mm rod (three times the diameter) would give nine times the area, far more than the job asks for.

> [!question] Transfer 1: judge an incident note  
> A pulled steel rod has rusted from 30 mm down to 27 mm all round. The note says: "Only 10% lost, so load per area is up only 10%." Do you accept it?

> [!check]- Answer & Why  
> **No.** $k = 0.9$, so the remaining area is $0.9^2 = 0.81$ of the original. At the same pull, load per area is $1 / 0.81 \approx 1.23$ times what it was, a rise of about **23%**. The note applied the diameter's percentage straight to a quantity that depends on diameter squared.

> [!question] Transfer 2: a new setting  
> For gentle swings, the time for a crane hook to swing over and back is proportional to the square root of the cable length. On 4 m of cable it takes about 4 s.
>
> 1. How long does it take on 16 m?
> 2. What length gives a 12 s swing?

> [!check]- Answer & Why
>
> 1. **About 8 s.** Length multiplier 4, so time multiplier $\sqrt{4} = 2$. Four times the cable does not mean four times the wait.
> 2. **About 36 m.** Here you work backwards: time multiplier 3, so length multiplier $3^2 = 9$, and $4 \times 9 = 36$ m.
>
> The method carries over because it depends only on the *form* of the relationship, not on rods.

---

### Retention Anchors

**Decision triggers**

- "Twice as thick" or "half the diameter": think **area × 4** or **area ÷ 4**.
- "How thick must it be for more load?": take the **square root** of the load multiplier.
- "It cost this much for 10, so for 10,000...": look for a one-off cost first.

**Invariants** (for round rods of one material, at the same load per area)

- Area multiplier = (diameter multiplier)²
- Pull multiplier = area multiplier
- Diameter multiplier = √(pull multiplier)

**Error traps**

- **"Double the size, double everything."** Area gets 4.
- **Percentages carried straight across.** A 10% wider rod has 21% more area ($1.1^2 = 1.21$).
- **Squaring when only one direction changed.** A bar that is only wider scales by $k$.
- **Rounding a required size down.** Choose the next size up.
