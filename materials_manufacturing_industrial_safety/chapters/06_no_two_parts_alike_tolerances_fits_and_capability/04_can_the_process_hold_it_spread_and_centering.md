## Can the Process Hold It? Spread and Centering

### Advance Organizer

You already know that no two parts come out identical, so a drawing gives **tolerance limits**: the smallest and largest sizes allowed. This unit asks whether a particular machine can stay inside those limits, part after part.

Three refreshers:

- **Variation and tolerance:** sizes scatter around the nominal (target) size, and a part is acceptable only if it falls between the lower and upper limits.
- **Stack-up:** random errors partly cancel along a chain of parts, but a one-sided shift adds up every time.
- **Reading a curve:** the area under a shape, found by counting squares, can stand for a total amount. Here it will stand for a number of parts.

The running case is a **pivot pin** that turns inside a **bushing** (a sleeve with a hole in it). This is a clearance fit. The pin must measure $20.00 \pm 0.05$ mm, so from $19.95$ to $20.05$ mm. An oversize pin loses its gap and can seize. An undersize pin is sloppy and knocks on every load cycle, which can help start fatigue damage.

> [!question] Entry Prediction  
> Lathe P makes pins that **average exactly 20.00 mm**, ranging from 19.91 to 20.09 mm. Lathe Q makes pins that average 20.03 mm, ranging from 20.01 to 20.05 mm. Which lathe makes more bad pins, and why?

> [!check]- Answer & Why  
> **Lathe P.** Its average is perfect, but its pins reach 0.04 mm past both limits. Lathe Q's average is off target, yet every pin lies inside 19.95 to 20.05 mm. A bushing receives one actual pin, never the average pin.

### Concrete-to-Abstract Model

#### Start with darts

Picture three players. The ring on each board is the tolerance: inside is good, outside is bad.

<!-- tapestry-visual:start id=ch06.it04.v1 -->
![Three dartboards: a tight cluster shifted across the ring edge, a wide scatter centered on the bullseye, and a tight cluster on the bullseye.](Attachments/ch06_it04_v1.jpg)
*Two different faults: the cluster is in the wrong place, or the cluster is too big.*
<!-- tapestry-visual:end id=ch06.it04.v1 -->

The **tight, off-center** player only needs to change aim. The **wide, centered** player is already aiming correctly and needs a steadier hand. The **tight, centered** player is fine.

The analogy has limits. A dart can miss in any direction, but a pin diameter can only be too big or too small, and those two misses can have different consequences. A player also corrects aim between throws, while a machine keeps its setting until someone changes it.

#### From darts to measured parts

A **histogram** is a bar chart of measured parts. Cut the size axis into equal slices, count the parts falling in each slice, and draw one bar per slice. Taller bar means more parts of that size. Because all slices have equal width, **area stands for number of parts**, so the area beyond a limit is your share of bad parts.

Here are 100 pins from each of three lathes. Dashed lines are the limits, and red bars are rejects.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 465" width="100%" role="img" aria-label="Three histograms of pin diameters (svg_diagram)" font-family="sans-serif" font-size="13" fill="currentColor">  
<title>Histograms for lathes A, B and C (svg_diagram)</title>  
<text x="10" y="22" font-weight="bold">A: tight, off-center</text>  
<rect x="370" y="90" width="56" height="50" fill="`#4a90d9`" />  
<rect x="428" y="40" width="56" height="100" fill="`#4a90d9`" />  
<rect x="488" y="90" width="56" height="50" fill="`#d9534f`" />  
<g text-anchor="middle"><text x="398" y="85">25</text><text x="456" y="35">50</text><text x="516" y="85">25</text></g>  
<line x1="80" y1="140" x2="602" y2="140" stroke="currentColor" />  
<text x="10" y="185" font-weight="bold">B: wide, centered</text>  
<g fill="`#d9534f`"><rect x="80" y="256" width="56" height="4" /><rect x="138" y="248" width="56" height="12" /><rect x="488" y="248" width="56" height="12" /><rect x="546" y="256" width="56" height="4" /></g>  
<g fill="`#4a90d9`"><rect x="196" y="236" width="56" height="24" /><rect x="254" y="224" width="56" height="36" /><rect x="312" y="212" width="56" height="48" /><rect x="370" y="224" width="56" height="36" /><rect x="428" y="236" width="56" height="24" /></g>  
<g text-anchor="middle"><text x="108" y="251">2</text><text x="166" y="243">6</text><text x="224" y="231">12</text><text x="282" y="219">18</text><text x="340" y="207">24</text><text x="398" y="219">18</text><text x="456" y="231">12</text><text x="516" y="243">6</text><text x="574" y="251">2</text></g>  
<line x1="80" y1="260" x2="602" y2="260" stroke="currentColor" />  
<text x="10" y="300" font-weight="bold">C: tight, centered</text>  
<g fill="`#4a90d9`"><rect x="254" y="370" width="56" height="50" /><rect x="312" y="320" width="56" height="100" /><rect x="370" y="370" width="56" height="50" /></g>  
<g text-anchor="middle"><text x="282" y="365">25</text><text x="340" y="315">50</text><text x="398" y="365">25</text></g>  
<line x1="80" y1="420" x2="602" y2="420" stroke="currentColor" />  
<line x1="196" y1="30" x2="196" y2="425" stroke="currentColor" stroke-width="2" stroke-dasharray="6 5" />  
<line x1="486" y1="30" x2="486" y2="425" stroke="currentColor" stroke-width="2" stroke-dasharray="6 5" />  
<g text-anchor="middle"><text x="80" y="440">19.91</text><text x="196" y="440">19.95</text><text x="341" y="440">20.00</text><text x="486" y="440">20.05</text><text x="602" y="440">20.09</text><text x="341" y="460">pin diameter (mm)</text></g>  
</svg>

#### Two measurements, two questions

The **process spread** is the width the machine actually uses, read from the smallest part to the largest (outer edge of the first bar to outer edge of the last). Read it from a large sample, because a handful of parts will usually miss the extremes. Factories normally estimate this width with a statistical formula, but reading it off the histogram is enough to learn the logic.

**Question 1: Is the machine narrow enough?** This ratio is called **capability**:

$$
C = \frac{\text{upper limit} - \text{lower limit}}{\text{process spread}}
$$

If $C < 1$, the histogram is wider than the allowed window, so no change of aim can fit it inside.

**Question 2: Is it placed well enough?** This is **centering**. Find the middle of the histogram, then measure the **room**: the distance from that middle to the *nearest* limit. The histogram extends half its spread on each side of the middle, so every measured part fits only if:

$$
\text{room to nearest limit} \geq \tfrac{1}{2} \times \text{spread}
$$

| Reading (mm) | Lathe A | Lathe B | Lathe C |
| --- | --- | --- | --- |
| Middle of histogram | 20.04 | 20.00 | 20.00 |
| Spread | 0.06 | 0.18 | 0.06 |
| Capability $C$ | 1.67 | 0.56 | 1.67 |
| Room to nearest limit | 0.01 | 0.05 | 0.05 |
| Half the spread | 0.03 | 0.09 | 0.03 |
| Rejects per 100 | 25 oversize | 8 oversize, 8 undersize | 0 |
| Diagnosis | Off-center | Too wide | Fits |

A and C have the same $C$ and the same histogram shape. Only the position differs. **Capability alone cannot tell you whether parts are good.**

#### The diagnosis, as a path

```mermaid
flowchart TD
    M["Measure many parts and draw the histogram"] --> W{"Tolerance width ÷ spread at least 1?"}
    W -- "Yes" --> R{"Room to nearest limit at least half the spread?"}
    W -- "No" --> T{"Histogram middle near tolerance middle?"}
    R -- "Yes" --> OK["Fits, while the process stays put"]
    R -- "No" --> OFF["Off-center: rejects on one side. Shift the middle"]
    T -- "Yes" --> WIDE["Too wide: rejects on both sides. Reduce variation"]
    T -- "No" --> BOTH["Both faults: lopsided rejects. Shift and reduce variation"]
```

#### Scrap or rework?

A reject is either **scrapped** (thrown away) or **reworked** (processed again until it passes). For machined sizes, the deciding fact is that you can remove more metal but cannot easily put it back.

| Feature | Too big | Too small |
| --- | --- | --- |
| Outside size (pin, shaft) | Usually rework: cut more | Usually scrap |
| Inside size (hole) | Usually scrap | Usually rework: enlarge |

So lathe A produces about 25 reworked pins per 100. Lathe B produces about 8 reworked and 8 scrapped.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: a bored hole

A hole must be from $30.00$ to $30.08$ mm. Measurements of 200 holes:

| Diameter slice (mm) | 29.96–29.98 | 29.98–30.00 | 30.00–30.02 | 30.02–30.04 | 30.04–30.06 | 30.06–30.08 |
| --- | --- | --- | --- | --- | --- | --- |
| Holes | 10 | 30 | 60 | 60 | 30 | 10 |

**Step 1: Spread.** $30.08 - 29.96 = 0.12$ mm. *Why first:* both questions depend on it.

**Step 2: Capability.** $C = 0.08 / 0.12 = 0.67$. *Why:* this is below 1, so the process is too wide wherever it is aimed.

**Step 3: Centering.** The histogram's middle is $30.02$ mm, but the tolerance middle is $30.04$ mm. It sits $0.02$ mm low. *Why check it even though $C$ already failed:* a second fault changes which rejects you get.

**Step 4: Rejects.** The first two bars lie below $30.00$: $10 + 30 = 40$ holes, or $40/200 = 20\%$. None are above $30.08$.

**Step 5: Consequence.** Undersize holes can be enlarged, so this is **20% rework**. In a batch of 5,000 with the same behavior, expect about 1,000 holes to need it.

**Step 6: Judge the fix.** Shifting every hole up by $0.02$ mm leaves 10 undersize and 10 oversize per 200. Rejects halve to 10%, but 5% are now scrap. If rework costs $1 and a scrapped part costs $6, the reject bill per 200 holes *rises* from $40 to $70. *Why:* a too-wide process must miss somewhere, and where it misses matters. The lasting fix is to reduce the variation.

#### Faded example: your turn

A **shaft** must be from $50.00$ to $50.12$ mm. Measurements of 100 shafts:

| Diameter slice (mm) | 50.06–50.08 | 50.08–50.10 | 50.10–50.12 | 50.12–50.14 |
| --- | --- | --- | --- | --- |
| Shafts | 10 | 35 | 40 | 15 |

> [!question] Complete steps 2 to 5
>
> 1. Spread: $50.14 - 50.06 = 0.08$ mm.
> 2. Capability: ______
> 3. Room to nearest limit compared with half the spread: ______
> 4. Share rejected, and scrap or rework: ______
> 5. Smallest shift that brings every measured shaft inside, and a better shift: ______

> [!check]- Answer & Why  
> 2. $C = 0.12 / 0.08 = 1.5$. The process is narrow enough.  
> 3. The middle is $50.10$ mm, so the room to the upper limit is $0.02$ mm. Half the spread is $0.04$ mm. Room is too small, so the process is off-center.  
> 4. $15\%$ are oversize. They are shafts, so they can usually be **reworked**.  
> 5. Shifting down $0.02$ mm just brings the largest shaft to the limit, leaving no margin. Shifting down $0.04$ mm puts the middle at $50.06$, leaving $0.02$ mm of margin at each end.
>
> **Why:** the width already fits, so moving the histogram is enough.

#### Misconception repair: "The average is on target, so we meet the spec"

Lathe B averages exactly $20.00$ mm and still rejects 16 pins in 100. Averaging lets an oversize pin cancel an undersize pin on paper. In the machine they do not cancel: one can seize and the other can knock.

Push it to the extreme. If half the pins were $19.91$ mm and half were $20.09$ mm, the average would be a perfect $20.00$ mm and **every pin would be bad**. An inspection checklist with one box, "average within limits," would pass that batch.

The average says something about *where* the parts are. It says nothing about *how widely* they scatter.

#### When a good process stops being good

Lathe C has $0.05 - 0.03 = 0.02$ mm of margin. As a cutting tool wears, it removes slightly less metal, so pin diameters tend to creep upward. This is one-sided drift. Once the histogram has moved more than $0.02$ mm, oversize pins appear, even if the spread has not changed. A histogram describes the process when it was measured, so keep measuring.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In your own words: why can a perfectly centered process still make scrap, and why does adjusting its aim not help?

> [!check]- Answer & Why  
> Centering fixes only the position of the histogram's middle. If the spread is wider than the tolerance ($C < 1$), the ends stick out on both sides even from the best position. Moving the middle pulls one end in and pushes the other further out. Only reducing the variation narrows both ends.

> [!question] 2. New setting: bolt hardness  
> Heat-treated bolts must have a hardness from 36 to 42 on the Rockwell C scale (HRC, a number that rises as the steel gets harder). A report on 100 bolts says "average 39, dead center, PASS." The histogram is:
>
| HRC slice | 34–36 | 36–38 | 38–40 | 40–42 | 42–44 |
| --- | --- | --- | --- | --- | --- |
| Bolts | 7 | 23 | 40 | 23 | 7 |
>
> Do you accept the verdict? Diagnose the process and say what could go wrong in service.

> [!check]- Answer & Why  
> **Reject the verdict.** The spread is $44 - 34 = 10$ and the tolerance width is $6$, so $C = 0.6$. The process is centered but too wide, with 7% too soft and 7% too hard.
>
> Too-soft bolts have lower strength and may permanently stretch under load. Too-hard bolts tend to be less tough and more susceptible to hydrogen cracking, so they can break suddenly. Re-aiming the furnace would trade one kind of bad bolt for the other. The cause of the scatter (for example, uneven heating or cooling across a load) has to be found and reduced.

> [!question] 3. A supplier's claim  
> Pins must be from 8.00 to 8.10 mm. A supplier says, "Our capability is 2.5, so you will have no rejects." Their pins range from 8.09 to 8.13 mm, evenly balanced around 8.11. Judge the claim.

> [!check]- Answer & Why  
> The arithmetic is right ($0.10 / 0.04 = 2.5$), but the conclusion is wrong. The middle, $8.11$ mm, is already **past** the upper limit, so more than half the pins are oversize. Capability compares widths only and ignores position. The good news is that this is a pure centering fault: shifting down to about $8.05$ mm would bring every measured pin inside.

### Retention Anchors

**Core primitives**

- **Histogram:** counts of measured parts by size; area beyond a limit is the reject share.
- **Capability:** tolerance width ÷ process spread. It asks, "Can it fit at all?"
- **Centering:** room to the nearest limit, compared with half the spread. It asks, "Is it placed so that it does fit?"

**Causal edges**

- Spread wider than tolerance → rejects that no re-aiming can remove.
- Middle too close to a limit → rejects on that side → shift the middle.
- Machined outside size too big, or hole too small → usually rework. The opposite errors → usually scrap.
- One-sided drift → margin shrinks → a once-good process makes rejects.

**Boundary conditions**

- Predictions hold only while the spread and middle stay as measured.
- Zero rejects in 100 parts does not guarantee zero in 100,000. Keep some margin.
- A lopsided or two-humped histogram (perhaps two machines mixed) needs each limit checked directly against the bars.
- Measurement uncertainty means parts very close to a limit can be sorted wrongly.
- A correctly sized part can still be brittle or cracked. Capability here checks only the property you measured.
