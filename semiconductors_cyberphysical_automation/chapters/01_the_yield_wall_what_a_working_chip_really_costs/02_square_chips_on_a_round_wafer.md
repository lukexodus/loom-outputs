## Square chips on a round wafer

### Advance Organizer

**Goal.** Estimate how many whole chips fit on a round wafer, and predict what happens to that count when the chip gets bigger.

**What you already have**

- **Millimetres and nanometres:** 1 mm = 1,000,000 nm. Dies and wafers are measured in mm.
- **A wafer of chips:** a wafer is a round slice on which many identical chips, called dies, are made. Some can be dead because of killer defects.

**When to use this procedure.** Use it when you know the wafer's diameter and the die's area, and someone claims a number of chips per wafer.

Two new terms:

- **Gross dies per wafer:** the number of *complete* dies that fit on the wafer, counted before anyone tests whether they work.
- **Edge loss:** wafer area that cannot become a complete die because the round rim cuts through the squares there.

> [!question] Entry Prediction  
> A wafer 300 mm across holds about 640 square dies of 100 mm² each. You double the die area to 200 mm². Will you get exactly 320, more than 320, or fewer than 320? Commit to an answer and a reason.

> [!check]- Answer & Why  
> **Fewer than 320.** The estimate built below gives 306. Bigger squares fit the curved rim worse, so a larger share of the wafer is lost at the edge. Halving 640 assumes that share stays the same.

### Conceptual Why + Worked Example

#### Start by counting

Take a toy wafer 60 mm across and dies that are 10 mm × 10 mm. A circle's area is π × radius², where π is about 3.1416.

$$
\frac{\pi \times 30^2}{10 \times 10} \approx 28.3
$$

So area division suggests 28 dies. Now place the squares and count only the whole ones.

<svg xmlns="http://www.w3.org/2000/svg" width="100%" viewBox="0 0 580 370" role="img" aria-label="Toy wafer with 21 whole dies and partial dies around the rim (svg_diagram)">  
<title>Whole and partial dies on a toy wafer (svg_diagram)</title>  
<g fill="`#4c9f70`" fill-opacity="0.45" stroke="currentColor" stroke-width="1.5">  
<rect x="125" y="60" width="50" height="50" /><rect x="175" y="60" width="50" height="50" /><rect x="225" y="60" width="50" height="50" />  
<rect x="75" y="110" width="50" height="50" /><rect x="125" y="110" width="50" height="50" /><rect x="175" y="110" width="50" height="50" /><rect x="225" y="110" width="50" height="50" /><rect x="275" y="110" width="50" height="50" />  
<rect x="75" y="160" width="50" height="50" /><rect x="125" y="160" width="50" height="50" /><rect x="175" y="160" width="50" height="50" /><rect x="225" y="160" width="50" height="50" /><rect x="275" y="160" width="50" height="50" />  
<rect x="75" y="210" width="50" height="50" /><rect x="125" y="210" width="50" height="50" /><rect x="175" y="210" width="50" height="50" /><rect x="225" y="210" width="50" height="50" /><rect x="275" y="210" width="50" height="50" />  
<rect x="125" y="260" width="50" height="50" /><rect x="175" y="260" width="50" height="50" /><rect x="225" y="260" width="50" height="50" />  
</g>  
<g clip-path="url(#waferclip)" stroke="currentColor" stroke-width="1" stroke-dasharray="4 4" opacity="0.7">  
<path d="M75 0V370 M125 0V370 M175 0V370 M225 0V370 M275 0V370 M325 0V370 M0 60H400 M0 110H400 M0 160H400 M0 210H400 M0 260H400 M0 310H400" fill="none" />  
</g>  
<circle cx="200" cy="185" r="150" fill="none" stroke="currentColor" stroke-width="2.5" />  
<g fill="currentColor" font-family="sans-serif" font-size="14">  
<rect x="385" y="105" width="18" height="18" fill="`#4c9f70`" fill-opacity="0.45" stroke="currentColor" />  
<text x="412" y="119">21 whole dies</text>  
<rect x="385" y="145" width="18" height="18" fill="none" stroke="currentColor" stroke-dasharray="4 3" />  
<text x="412" y="159">Partial dies: edge loss</text>  
<text x="385" y="205">Wafer: 60 mm across</text>  
<text x="385" y="227">Die: 10 mm × 10 mm</text>  
</g>  
</svg>

This placement gives **21** whole dies, not 28. The leftover slivers add up to real area, but you cannot glue them into a working chip.

**Dies per wafer is not wafer area divided by die area.** That division counts every sliver at the rim as if it were usable.

#### Turn the rim into a ring

You cannot draw hundreds of dies by hand, so we estimate the loss as a ring around the edge.

1. **How wide is the ring?** A square's farthest points from its centre are its corners, half a diagonal away. A die centred farther than that inside the rim cannot stick out. Trouble happens only near the edge.
2. **What is the diagonal?** For a square die of area $A$, each side is $\sqrt{A}$ (the square root: the number that multiplied by itself gives $A$). The right-triangle rule (Pythagoras) gives a diagonal of $\sqrt{2A}$.
3. **How many dies does the ring cost?** The distance around the wafer is $\pi d$, where $d$ is the diameter. Take a ring half a diagonal wide, and divide its area by the area of one die:

$$
\text{dies lost} \approx \frac{\pi d \times \sqrt{2A}/2}{A} = \frac{\pi d}{\sqrt{2A}}
$$

The half-diagonal width is a rule of thumb, not exact geometry: some dies near the rim survive and others do not. Subtracting the ring from the area count gives

$$
N \approx \underbrace{\frac{\pi (d/2)^2}{A}}_{\text{area term}} - \underbrace{\frac{\pi d}{\sqrt{2A}}}_{\text{ring term}}
$$

```mermaid
flowchart LR
    D["Wafer diameter d in mm"] --> T["Area term: wafer area ÷ A"]
    A["Die area A in mm²"] --> T
    D --> R["Ring term: π × d ÷ √(2A)"]
    A --> R
    T --> S["Area term minus ring term"]
    R --> S
    S --> N["Round down: gross dies"]
```

#### Worked example: 300 mm wafer

| Step | 100 mm² die | 200 mm² die | Why this step |
| --- | --- | --- | --- |
| Wafer area | π × 150² ≈ 70,686 mm² | same | Use the radius, which is half of 300 mm |
| Area term | 70,686 ÷ 100 = 706.9 | 70,686 ÷ 200 = 353.4 | The count if slivers were usable |
| Diagonal | √200 ≈ 14.14 mm | √400 = 20 mm | Sets the ring's width |
| Ring term | 942.5 ÷ 14.14 ≈ 66.6 | 942.5 ÷ 20 ≈ 47.1 | 942.5 mm is π × 300 |
| Subtract | 640.2 | 306.3 | Remove the edge loss |
| Gross dies | **640** | **306** | A fraction of a die is not a chip |

**Why doubling the area more than halves the count.** Doubling $A$ cuts the area term exactly in half. The ring term is only divided by $\sqrt{2} \approx 1.41$, because the die's *width* grew by 1.41, not by 2. The loss therefore shrinks more slowly than the area term.

In symbols, the new count is half the old count minus about $0.21 \times$ the old ring term. Here that is $320.1 - 0.21 \times 66.6 \approx 306$.

### Faded Example

A wafer is 200 mm across. A 50 mm² die gives an estimated 565 gross dies. The die grows to 100 mm².

- Wafer area: π × 100² ≈ 31,416 mm²
- Area term: 31,416 ÷ 100 ≈ 314.2

> [!question] Fill the missing steps
>
> 1. What is the ring term?
> 2. What is the gross die count?
> 3. Is it more or less than half of 565, and why?

> [!check]- Answer & Why
>
> 1. $\pi \times 200 / \sqrt{200} \approx 628.3 / 14.14 \approx 44.4$. The ring uses the full **diameter** in $\pi d$, and $2A = 200$ goes under the square root.
> 2. $314.2 - 44.4 = 269.7$, so **269** dies.
> 3. **Less** than half, which is 282.5. The area term halved, but the ring term fell only from about 62.8 to 44.4.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Die is large compared with the wafer | The toy wafer's formula gives 14, but the drawing shows 21 | Draw the layout and count |
| Grid is shifted | Putting a corner, not a die, at the toy wafer's centre gives 16 instead of 21 | Treat the formula as an estimate, not a layout |
| Die is long and thin | The ring term assumes a square | Count an actual layout |
| Outer rim of the wafer is unusable | The full diameter overstates the count | Use the usable diameter |
| Thin strips are sawn away between dies | Each die takes up more room than its own area | Add the strip width to each side before finding $A$ |

The rim matters even when it looks small. Losing 3 mm all round turns 300 mm into 294 mm, and the 100 mm² count falls from 640 to about 613.

**A nanometre label does not give you a die count.** A name such as "5 nm" labels a generation of manufacturing and is not the measured size of the die. You still need the die's area in mm². A smaller label alone does not show that a wafer holds more of a particular product, or that the product is cheaper.

**Gross does not mean good.** This count says how many complete dies exist, not how many survive killer defects.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Estimate the gross dies on a 300 mm wafer for a square die 25 mm on each side. How far is your answer from plain area division?

> [!check]- Answer & Why  
> $A = 25^2 = 625$ mm².
>
> Area term: $70{,}686 / 625 \approx 113.1$.
>
> Ring term: $942.5 / \sqrt{1250} \approx 26.7$.
>
> Gross dies: $113.1 - 26.7 = 86.4$, so **86**.
>
> Area division gives 113, which is 27 too many. It overstates the estimate by about 31% (27 ÷ 86), because large squares waste a lot of rim.

A **chiplet** is a smaller die that is packaged together with other dies to work as one product.

> [!question] Transfer: check a pitch  
> "Our product is one 600 mm² die. Splitting it into two chiplets will give us more products from each 300 mm wafer."
>
> Test the claim twice, treating all dies as square:
>
> 1. Each chiplet is exactly 300 mm².
> 2. Each chiplet needs 330 mm², because of extra circuitry that lets the two halves communicate.
>
> What would you tell the person making the pitch?

> [!check]- Answer & Why
>
| Design | Estimated gross dies | Complete products |
| --- | --- | --- |
| One 600 mm² die | 117.8 − 27.2 → 90 | 90 |
| Two 300 mm² chiplets | 235.6 − 38.5 → 197 | 98 |
| Two 330 mm² chiplets | 214.2 − 36.7 → 177 | 88 |
>
> Each product needs **two** chiplets, so divide the die count by 2 and round down.
>
> The ideal split gains 8 products (about 9%) because smaller squares lose less at the rim. With 10% extra area per chiplet, that gain disappears and you end up 2 products behind.
>
> Tell them the claim depends on how much area the split adds. It also is not settled by gross counts alone: smaller dies are smaller targets for killer defects, so the number of *working* products could favour chiplets. Joining two dies brings its own packaging work and risk, which this calculation leaves out.

### Retention Anchors

**Decision triggers**

- Someone divides wafer area by die area: subtract the edge loss.
- Someone says twice the die area means half the chips: expect *fewer* than half.
- Someone quotes only a nanometre label: ask for the die area in mm².

**Invariants**

- Gross dies ≈ area term − ring term.
- Doubling die area halves the area term but divides the ring term by only about 1.41.

**Error traps**

- Putting the diameter where the radius belongs in the area term.
- Forgetting the 2 inside $\sqrt{2A}$.
- Counting two chiplets as two products.
- Reading "gross dies" as "working chips".
