## From millimeters to nanometers

### Advance Organizer

**Where this sits.** This is the first tool in the course toolkit, a ruler for very small things. Chip claims are full of tiny lengths and of statements about how much fits in a space.

**What you need already.** Multiplying and dividing whole numbers and decimals. As a refresher, dividing a length by the size of one piece tells you how many pieces fit along it: 2 ÷ 0.5 = 4.

**Words used here.**

- A **chip** is a small slab of material carrying electrical parts. It is often about the size of a fingernail.
- A **feature** is one tiny shape built on a chip, such as a thin line or a small square.

**The problem you will solve.** A presentation says, "Our parts are half as wide, so we fit twice as many." You will be able to say what is wrong with that, and by how much.

> [!question] Entry Prediction  
> Commit to both answers before reading on.
>
> 1. A square tray holds square tiles in a neat grid. You swap in tiles that are half as wide **and** half as tall. How many of the new tiles cover the tray, compared with before: twice as many, or some other number?
> 2. A nanometer is smaller than a micrometer. Is it slightly smaller, 10 times smaller, or something else?

> [!check]- Answer & Why
>
> 1. **Four times as many.** Twice as many fit across each row, and there are also twice as many rows.
> 2. **1,000 times smaller.** Neighboring steps in this family of units (millimeter, micrometer, nanometer) are a factor of 1,000 apart.
>
> If you said "twice" or "slightly," keep that answer in mind. Those are the two traps this unit repairs.

### Concrete-to-Abstract Model

#### Start with something you can see

Look at the smallest gap on a metric ruler. That is **1 millimeter (mm)**.

Now picture a human hair lying in that gap. A hair is very roughly 0.08 mm wide, so about a dozen could lie side by side in it. Writing 0.08 mm is awkward, so we switch to a smaller unit and call the hair about 80 **micrometers (µm)** wide.

Chip features are far thinner than a hair, so we step down once more, to the **nanometer (nm)**.

#### Powers of ten: a shorthand for zeros

A **power of ten** is a compact way to write 1 with zeros.

- With a positive small raised number, it counts the zeros after the 1: $10^3 = 1{,}000$.
- With a negative one, it gives the decimal place where the 1 sits: $10^{-3} = 0.001$, with the 1 in the third place.

A **metric prefix** is a word part in front of "meter" that names one of these sizes.

| Unit | Meaning | In meters | Power of ten | Something to picture |
| --- | --- | --- | --- | --- |
| millimeter (mm) | one thousandth of a meter | 0.001 | $10^{-3}$ | smallest ruler gap |
| micrometer (µm) | one millionth of a meter | 0.000001 | $10^{-6}$ | a hair is about 80 of these |
| nanometer (nm) | one billionth of a meter | 0.000000001 | $10^{-9}$ | silicon atoms sit about 0.2 of these apart |

```mermaid
flowchart LR
    M["1 m"] -->|"× 1,000"| MM["1,000 mm"]
    MM -->|"× 1,000"| UM["1,000,000 µm"]
    UM -->|"× 1,000"| NM["1,000,000,000 nm"]
```

All four boxes are the **same length**. Only the unit used to count it changes.

#### Unit conversion: same length, new count

**Unit conversion** means rewriting a measurement in another unit without changing its size.

- Going to a **smaller** unit, you need more of them, so **multiply** by 1,000 for each step.
- Going to a **larger** unit, you need fewer, so **divide** by 1,000 for each step.

To convert 0.25 mm into micrometers, multiply by a fraction that equals 1, because its top and bottom are the same length:

$$
0.25\ \text{mm} \times \frac{1{,}000\ \mu\text{m}}{1\ \text{mm}} = 250\ \mu\text{m}
$$

The "mm" cancels and "µm" remains. If the wrong unit is left over, the fraction is upside down.

#### From lines to squares

A chip surface has width **and** height. The **area** of a square is the amount of flat surface it covers:

$$
\text{area} = \text{side} \times \text{side}
$$

A square 8 mm on each side covers $8 \times 8 = 64\ \text{mm}^2$. Read $\text{mm}^2$ as "square millimeters," meaning little squares that are 1 mm on each side.

Now cut each side of that 8 mm square into equal pieces and count the small squares.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 240" width="100%" role="img" aria-label="Three equal squares divided into 1, 4 and 16 smaller squares">  
 <title>Halving the side of a small square (svg_diagram)</title>  
 <g fill="currentColor" font-family="sans-serif" font-size="14" text-anchor="middle">  
 <text x="100" y="22">side 8 mm (svg_diagram)</text>  
 <text x="300" y="22">side 4 mm</text>  
 <text x="500" y="22">side 2 mm</text>  
 <text x="100" y="225">1 square</text>  
 <text x="300" y="225">2 × 2 = 4 squares</text>  
 <text x="500" y="225">4 × 4 = 16 squares</text>  
 </g>  
 <g fill="none" stroke="currentColor" stroke-width="2">  
 <rect x="20" y="40" width="160" height="160" />  
 <rect x="220" y="40" width="160" height="160" />  
 <path d="M300 40V200 M220 120H380" />  
 <rect x="420" y="40" width="160" height="160" />  
 <path d="M460 40V200 M500 40V200 M540 40V200 M420 80H580 M420 120H580 M420 160H580" />  
 </g>  
</svg>

**The invariant** (the rule that stays true): if each side of a small square is cut into $n$ equal pieces, then $n \times n$ of the new squares fit where one fit before.

| Side of small square | Pieces along one old side | Squares in the old space |
| --- | --- | --- |
| halved | 2 | 4 |
| one third | 3 | 9 |
| one tenth | 10 | 100 |

This also matters for units. Since 1 mm = 1,000 µm along **each** side:

$$
1\ \text{mm}^2 = 1{,}000\ \mu\text{m} \times 1{,}000\ \mu\text{m} = 1{,}000{,}000\ \mu\text{m}^2
$$

A length converts by 1,000, but the matching area converts by 1,000,000.

### Worked → Faded Practice + Misconception Repair

#### Worked example

A square block on a chip is 2 mm on each side. It is filled edge to edge with square features 40 µm on a side. How many fit? What if the feature side shrinks to 20 µm?

| Step | Work | Why this step |
| --- | --- | --- |
| 1. Match units | 2 mm = 2,000 µm | You can't divide millimeters by micrometers directly and get a count. |
| 2. Count along one side | 2,000 ÷ 40 = 50 | This gives one row. |
| 3. Count the whole square | 50 × 50 = 2,500 | There are 50 rows of 50. |
| 4. Shrink to 20 µm | 2,000 ÷ 20 = 100 | Each row now holds twice as many. |
| 5. Count again | 100 × 100 = 10,000 | There are also twice as many rows. |
| 6. Check | 10,000 = 4 × 2,500 | Halving both sides gives four times the count. |

This is an idealized grid, with no gaps and every part shrinking equally.

#### Your turn (faded)

> [!question] Fill in the missing steps  
> A square block is 0.3 mm on each side, filled with square features 150 nm on a side.
>
> 1. Match units: 0.3 mm = 300 µm = 300,000 nm.
> 2. Count along one side: ______
> 3. Count the whole square: ______
> 4. The feature side shrinks to 50 nm. New total: ______
> 5. How many times more is that, and why?

> [!check]- Answer & Why  
> 2. 300,000 ÷ 150 = **2,000** per row.  
> 3. 2,000 × 2,000 = **4,000,000**.  
> 4. 300,000 ÷ 50 = 6,000 per row, so 6,000 × 6,000 = **36,000,000**.  
> 5. **Nine times.** The side became one third as long, so 3 times as many fit across and there are 3 times as many rows.
>
> If you got 12,000,000, you multiplied by 3 for the rows' length but not for the number of rows.

#### Misconception repair

**"Half the width means twice as many."**  
This is true for a **single row**. It is also true if you halve only the width and leave the height alone. When both sides halve, each old square holds two across and two down, which makes four. Before answering, ask: *did one direction shrink, or both?*

**"A nanometer is only slightly smaller than a micrometer."**  
It is 1,000 times smaller. Magnify everything until 1 nm looks as long as 1 mm, and 1 µm would then look 1 meter long.

**"A smaller nanometer label means proportionally more, faster and cheaper."**  
Chip makers name each new generation of manufacturing with labels such as "5 nm" or "3 nm." These are **generation names, not measurements of a particular part**. For example, an industry roadmap's projection for the "2 nm" generation put the spacing of key switch parts at about 45 nm and the tightest wire spacing at about 20 nm.

So a move from a "4 nm" label to a "2 nm" label does **not** show that four times as much fits. The area rule works on real side lengths, and the label isn't one. It also tells you nothing exact about speed or price. Ask instead: *what area does the same circuit occupy on the old and new versions, as measured?*

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A friend says, "I made the squares half as wide and half as tall, so surely I get double: one doubling for 'half'." Explain in your own words why the count is four times, and name one case where "double" would be right.

> [!check]- Answer & Why  
> There are two separate doublings. Halving the width puts twice as many squares in each row. Halving the height makes twice as many rows. The total is rows × squares per row, so it becomes 2 × 2 = 4 times as large.
>
> "Double" is right if only one direction is halved, or if you are filling a single row. A strong answer mentions **both directions**, not just the number 4.

> [!question] 2. Judge a new pitch  
> A camera-sensor vendor says: "Our light-collecting squares shrink from 3 µm to 1,000 nm on a side. Micrometers and nanometers are close, so this is a small step: about three times more squares on our 6 mm × 6 mm sensor. It's a '12 nm' product, so it packs four times as much as any '24 nm' one."
>
> Find the errors and give the correct counts.

> [!check]- Answer & Why  
> **Convert first.** 1,000 nm = 1 µm, and 6 mm = 6,000 µm.
>
|  | Squares per row | Total |
| --- | --- | --- |
| Old (3 µm) | 6,000 ÷ 3 = 2,000 | 2,000 × 2,000 = 4,000,000 |
| New (1 µm) | 6,000 ÷ 1 = 6,000 | 6,000 × 6,000 = 36,000,000 |
>
> - **Error 1:** It is **nine** times more squares, not three. The side shrank to one third in both directions.
> - **Error 2:** Micrometers and nanometers are not close. They differ by 1,000 times. Here the two sizes are only 3 times apart because the **numbers** (3 and 1,000) offset much of the gap between the units.
> - **Error 3:** "12 nm" and "24 nm" are generation labels unless the vendor shows they are measured side lengths. The claim of four times as much is unsupported.
>
> The counts also assume the squares tile the whole sensor with no gaps, which you would want the vendor to confirm.

### Retention Anchors

**Core primitives**

- 1 mm = 1,000 µm, and 1 µm = 1,000 nm, so 1 mm = 1,000,000 nm.
- mm is $10^{-3}$ m, µm is $10^{-6}$ m, nm is $10^{-9}$ m.
- Area of a square = side × side.

**Causal edges**

- Smaller unit → more of them are needed to describe the same length.
- Shorter sides → more per row **and** more rows.
- Each side cut into $n$ pieces → $n \times n$ times as many squares.

**Boundary conditions**

- If only one direction shrinks, the count grows by $n$, not $n \times n$.
- The rule assumes a neat grid with no gaps or unused edges.
- A chip generation label is not a side length, so don't put it into the area rule.

**One question to carry forward:** *"Is that number a measured length, and did it shrink in one direction or two?"*
