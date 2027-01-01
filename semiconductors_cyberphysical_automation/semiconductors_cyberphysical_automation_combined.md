# Semiconductors & Cyber-Physical Automation

## Syllabus

### Toolkit: Scale, Chance, Electricity, Waves and Cost
- From millimeters to nanometers
- Percentages that compound
- Reading curves without calculus
- Chances that multiply, averages that steady
- Charge, voltage, current and resistance
- Charge buckets, energy, power and heat
- Waves that add and cancel
- One-time costs, per-unit costs and break-even

### The Yield Wall: What a Working Chip Really Costs
- A wafer full of dead chips
- Square chips on a round wafer
- Building the yield curve from tiny squares
- What a sellable chip costs
- The yield ramp, and where the simple curve breaks
- Unaided: stress-test a yield claim

### What Shrinking Buys: Switches, Power, Wires and Node Names
- A switch with no moving parts
- What one flip costs in time and energy
- The free lunch and why it ended
- Wires and memory don't keep up
- What '3 nm' actually names
- Unaided: audit a next-node claim

### Printing with Light: Where Lithography Binds
- Printing a chip layer by layer
- Why fine lines blur
- Three ways to print smaller
- Sharper has a price: focus and randomness
- The scanner as a factory bottleneck
- Unaided: judge a lithography roadmap

### Splitting the Chip: Chiplets and Advanced Packaging
- One big die or four small ones?
- Side by side or stacked
- The toll on every bit
- Heat and assembly losses
- When packaging sets supply and cost
- Unaided: choose a package for a product brief

### What a Factory Can Know: Sensing Limits
- The heater that chased static
- Smoothing costs time
- Blind spots between samples
- Measuring what you cannot watch: fab metrology
- When a sensor lies
- Unaided: audit a '99% accurate' inspector

### Closing the Loop: Control Failures and Digital Twins
- Measure, compare, act
- The scalding shower: delay breeds oscillation
- Noise, memory and hard limits
- When correcting makes things worse
- A model is a simplified stand-in
- A digital twin cannot invent missing physics
- Unaided: cross-examine a smart-control pitch

### Automation on the Floor: Bottlenecks, Flexibility and People
- The factory that took robots out
- Bottlenecks, queues and waiting
- Chains that break: uptime and effectiveness
- Volume, variety and changeovers
- People in the loop
- Unaided: audit a lights-out factory pitch

### Capital Bets: ROI, Fab Theses and Unaided Verdicts
- Payback and what it hides
- A dollar later is worth less
- Idle capital: the economics of a fab
- Find the assumption that flips the answer
- Unaided capstone: a fab investment thesis
- Final transfer: unlabeled pitches, your method

---

# Toolkit: Scale, Chance, Electricity, Waves and Cost

## From millimeters to nanometers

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

## Percentages that compound

## Percentages that compound

### Advance Organizer

**Goal:** find the true result of several percentage changes in a row, and spot claims that add percentages when they should multiply.

**You need:** basic arithmetic with decimals and a calculator. For example, 30% of 70 is $0.30 \times 70 = 21$.

**Use this when** changes happen one after another, and each acts on **what the previous change left behind**. Changes like this are said to **compound**. A roadmap promising repeated shrinks, a product passing through several factory stages, and an automation pitch stacking time savings can all work this way.

All numbers in this unit are invented for practice. They are not data from any company.

> [!question] Entry Prediction
>
> 1. A block of circuitry takes up 100 units of space. A redesign makes it 30% smaller. A second redesign makes it 30% smaller again. How much space does it take now?
> 2. A factory line's hourly output drops 50% after a rushed automation install. A later fix raises output by 50%. Is the line back to normal?

> [!check]- Answer & Why
>
> 1. **49 units, not 40.** The first cut removes 30 of 100, leaving 70. The second removes 30% of **70**, which is only 21.
> 2. **No. It is at 75% of normal.** The drop takes 100 to 50. The rise adds 50% of **50**, which is 25.
>
> In both cases, the second percentage is taken from a different starting amount than the first.

### Conceptual Why + Worked Example

#### Every percent change is a multiplier

A **ratio** compares two amounts by division. Here we divide the new amount by the old one. If space goes from 100 to 70, the ratio is $70 \div 100 = 0.70$. We call this multiplying number the **factor**.

**Percent change** says how far the factor is from 1:

$$
\text{percent change} = \frac{\text{new} - \text{old}}{\text{old}} \times 100\% = (\text{factor} - 1) \times 100\%
$$

| Claim | Factor | Meaning |
| --- | --- | --- |
| 30% smaller | 0.70 | 70% is left |
| 10% more | 1.10 | the original plus a tenth |
| 50% drop | 0.50 | half is left |
| 100% rise | 2.00 | doubled |

Why multiply? "30% smaller" means "keep 70% **of whatever is there now**". To do that twice, you apply 0.70 to the start, then apply 0.70 to that result:

$$
100 \times 0.70 \times 0.70 = 49
$$

#### See the second cut get smaller

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 215" width="100%" role="img" aria-label="Three bars of length 100, 70 and 49. The first cut removes 30 and the second removes 21.">  
<title>Two successive 30% shrinks (svg_diagram)</title>  
<text x="90" y="18" font-size="13" fill="currentColor">Two successive 30% shrinks (svg_diagram)</text>  
<text x="8" y="53" font-size="13" fill="currentColor">Start</text>  
<rect x="90" y="34" width="400" height="28" fill="`#2f6fb0`" />  
<text x="290" y="53" font-size="13" text-anchor="middle" fill="`#ffffff`">100</text>  
<text x="8" y="103" font-size="13" fill="currentColor">Shrink 1</text>  
<rect x="90" y="84" width="280" height="28" fill="`#2f6fb0`" />  
<text x="230" y="103" font-size="13" text-anchor="middle" fill="`#ffffff`">70 left</text>  
<rect x="370" y="84" width="120" height="28" fill="none" stroke="`#c0504d`" stroke-width="2" stroke-dasharray="5 4" />  
<text x="430" y="103" font-size="12" text-anchor="middle" fill="currentColor">cut 30</text>  
<text x="8" y="153" font-size="13" fill="currentColor">Shrink 2</text>  
<rect x="90" y="134" width="196" height="28" fill="`#2f6fb0`" />  
<text x="188" y="153" font-size="13" text-anchor="middle" fill="`#ffffff`">49 left</text>  
<rect x="286" y="134" width="84" height="28" fill="none" stroke="`#c0504d`" stroke-width="2" stroke-dasharray="5 4" />  
<text x="328" y="153" font-size="12" text-anchor="middle" fill="currentColor">cut 21</text>  
<text x="90" y="195" font-size="13" fill="currentColor">Each cut is 30% of what is left, not 30% of the start.</text>  
</svg>

#### Worked example 1: a batch through three stages

A factory starts 1,000 chips. **Yield** means the share of parts that come out of a stage still working.

| Stage | Yield |
| --- | --- |
| Printing the circuit shapes | 90% |
| Cutting the chips apart | 95% |
| Packaging (sealing each chip in a protective case with connectors) | 80% |

```mermaid
flowchart LR
    A["1,000 started"] -->|"printing × 0.90"| B["900 working"]
    B -->|"cutting × 0.95"| C["855 working"]
    C -->|"packaging × 0.80"| D["684 working"]
```

**Step 1: name the quantity.** We are tracking the number of working chips. *Why: every factor must act on this same quantity.*

**Step 2: turn each yield into a factor.** 0.90, 0.95 and 0.80. *Why: a yield is already the share kept.*

**Step 3: multiply in order.** $1000 \times 0.90 = 900$, then $900 \times 0.95 = 855$, then $855 \times 0.80 = 684$. *Why: a stage can only work on parts that reached it.*

**Step 4: report the net change.** The combined factor is $0.90 \times 0.95 \times 0.80 = 0.684$, so the change is $(0.684 - 1) \times 100\% = -31.6\%$.

**Step 5: compare with the shortcut.** Adding the losses gives $10 + 5 + 20 = 35\%$, or 650 survivors. That is wrong by 34 chips, because it charges every stage's loss against all 1,000.

The general pattern is:

$$
\text{final} = \text{start} \times f_1 \times f_2 \times f_3 \times \dots
$$

Here each $f$ is one stage's factor.

#### Worked example 2: the same factor again and again

A **chiplet** is a small chip that is combined with other small chips inside one package. Suppose attaching each chiplet leaves 98% of the packages working. How does a 4-chiplet design compare with an 8-chiplet design at this step of manufacturing?

Four attachments give:

$$
0.98 \times 0.98 \times 0.98 \times 0.98 = 0.98^4 \approx 0.922
$$

The small raised 4 is an **exponent**. It counts how many times the factor is used in the multiplication. You already use this with $10^3 = 10 \times 10 \times 10$. Note that $0.98^4$ does **not** mean $0.98 \times 4$. On a calculator, use the $x^y$ key.

| Attachments | Calculation | Packages still working | Shortcut: subtract 2% each time |
| --- | --- | --- | --- |
| 4 | $0.98^4$ | 92.2% | 92% |
| 8 | $0.98^8$ | 85.1% | 84% |
| 30 | $0.98^{30}$ | 54.5% | 40% |
| 60 | $0.98^{60}$ | 29.8% | −20% (impossible) |

The shortcut looks harmless for a few steps and fails badly for many.

**The trade-off:** going from 4 to 8 attachments lowers the surviving share from 92.2% to 85.1%. A chiplet design may offer other benefits, but they have to be worth this assembly loss.

#### Worked example 3: undoing a drop

An automated station replaces a manual one. Output falls from 200 to 100 units per hour because the machine jams on bent parts that workers used to straighten.

**What factor gets back to 200?** Call it $u$. We need $100 \times u = 200$, so $u = 2$. That is a **100% rise**.

In general, a change with factor $f$ is undone by the factor $1 \div f$, because $f \times (1 \div f) = 1$.

A promise to "recover 50%" would reach only 150. This arithmetic does not say whether automation or people are better. It says to compare **actual output**. Putting a person back to handle bent parts could beat adding more machinery, and only measurement of both setups can settle it.

### Faded Example

> [!question] Fill the blanks  
> Inspecting one circuit board takes 60 seconds. Upgrade A cuts the time by 25%. Upgrade B then cuts the **remaining** time by 20%. A new safety check then raises the time by 10%.
>
> 1. Factor for A: $1 - 0.25 = 0.75$
> 2. Factor for B: ______
> 3. Factor for the safety check: ______
> 4. Combined factor: ______
> 5. Final time: ______ seconds
> 6. Net percent change: ______
> 7. From the final time, what percent rise would bring it back to 60 seconds? ______

> [!check]- Answer & Why  
> 2. **0.80**, because 80% of the time remains.  
> 3. **1.10**, because the time grows, so the factor is above 1.  
> 4. $0.75 \times 0.80 \times 1.10 = \mathbf{0.66}$  
> 5. $60 \times 0.66 = \mathbf{39.6}$ seconds  
> 6. $(0.66 - 1) \times 100\% = \mathbf{-34\%}$. Adding $-25 - 20 + 10$ would wrongly give $-35\%$.  
> 7. $1 \div 0.66 \approx 1.515$, so a **51.5% rise**. It is larger than 34% because it is measured from the smaller number, 39.6.

### Boundary Conditions & Failure Modes

#### The change covers only part of the job

A job takes 100 minutes, of which 30 are printing. Cutting **printing** time by 50% saves 15 minutes. The job takes 85 minutes, so its factor is 0.85, not 0.50. Apply a factor only to the amount it actually describes.

#### A later percentage no longer holds

Upgrade B's "20% saving" may have been measured **without** Upgrade A. If both remove the same wasted motion, B will save less after A. Multiplication is only as good as the factors you feed it.

This also applies to a **digital twin**, a computer model meant to mimic a real machine or factory. Suppose the model assumes each of 10 stages keeps 99%, but the real stages keep 95%:

- Model: $0.99^{10} \approx 90.4\%$
- Real line: $0.95^{10} \approx 59.9\%$

The computer multiplies correctly and is still wrong by about 30 percentage points. The fix is to measure the stages and correct the model.

#### "50% faster" is not "50% less time"

"50% faster" means 1.5 times as much work per minute. Each job therefore takes $1 \div 1.5 \approx 0.667$ of the old time, which is about **33% less time**.

#### Percent is not percentage points

If yield goes from 80% to 90%, it rose by 10 **percentage points** (90 minus 80). As a percent change it rose by $(0.90 \div 0.80 - 1) \times 100\% = 12.5\%$. Ask which one a claim means.

#### Chip labels are not ruler measurements

It is tempting to read a move from "5 nm" to "3 nm" as every side shrinking by a factor of 0.6. Today's labels are names for manufacturing generations, **not measured side lengths**. You cannot calculate area from them. The label alone also does not tell you how much faster or cheaper a chip is. Ask for measured area, speed and cost.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem  
> A factory starts 2,000 modules. Each passes through 6 assembly stages, and each stage keeps 95% of what enters.
>
> a) How many modules are still working at the end, and what percent were lost?  
> b) Separately, a factory's daily output of good modules fell 20%. What percent rise restores it?

> [!check]- Answer & Why  
> a) $2000 \times 0.95^6 \approx 2000 \times 0.735 \approx \mathbf{1{,}470}$ modules. The loss is about **26.5%**. Adding six 5% losses would give 30% and 1,400 modules, but later stages take their 5% from fewer modules.
>
> b) The factor was 0.80, so the undoing factor is $1 \div 0.80 = 1.25$. Output must rise **25%**, because the rise is measured from the lower level.

> [!question] Transfer: judge a roadmap claim  
> A slide says: "Each of our next two generations shrinks the side length of a square memory block by 20%, so the block's area falls 40% overall." Is this right? Does the slide show the block will be cheaper?

> [!check]- Answer & Why  
> **The area claim is wrong.** Each generation multiplies the side length by 0.80. Area scales with the square of side length, so each generation multiplies area by $0.80^2 = 0.64$. Over two generations:
>
> $$
> 0.64^2 = 0.4096
> $$
>
> About 41% of the area remains, so it falls about **59%**. The slide added the two side shrinks and treated the total as an area change.
>
> **It does not show the block will be cheaper.** A smaller area says nothing by itself about the expense of making it or the share that will work. Those need their own evidence.

### Retention Anchors

**Decision triggers**

- "Then", "again", "per stage" or "per generation": check whether the factors should be multiplied.
- The same factor repeated $n$ times: write $f^n$.
- "Recover" or "get back to": use $1 \div f$.

**Invariants**

- A percentage always has a base. Ask "percent **of what**?"
- final = start × all the factors, when each factor applies to the result before it.
- A side factor of $f$ on a square gives an area factor of $f^2$.

**Common error traps**

| Trap | Correction |
| --- | --- |
| Two 30% shrinks leave 40% | They leave $0.7^2 = 49\%$ |
| A 50% rise undoes a 50% drop | It reaches 75%; you need a 100% rise |
| $0.98^8$ means $0.98 \times 8$ | It means eight copies of 0.98 multiplied |
| Correct arithmetic proves the claim | The factors must also match reality |

## Reading curves without calculus

## Reading curves without calculus

### Advance Organizer

**Goal.** Given a table or graph, say how fast something changes, and tell **steady adding** apart from **steady multiplying**.

**What you already have**

- **ch00.it01:** Metric prefixes let you move between scales, so 1 mm = 1,000 µm = 1,000,000 nm.
- **ch00.it02:** Repeated percentage changes multiply, so +10% twice is ×1.21, not +20%.

**When to use this.** Use it whenever a chip roadmap, factory dashboard or sales pitch shows you numbers changing and invites you to assume what happens next.

**Three ideas**

| Idea | Plain meaning |
| --- | --- |
| **Axes and trend** | The *across* line and *up* line of a graph, and the overall direction of the data (rising, falling, flat, bending) |
| **Slope** | Change per step: how much the *up* value moves for each one step *across* |
| **Logarithmic (log) axis** | An axis where equal distances mean equal *multiplications* instead of equal *additions* |

> [!question] Entry Prediction  
> A chip factory starts a new product. Its **yield** (the percentage of chips started that come out working) is recorded below. These numbers are illustrative.
>
| Month | 0 | 3 | 6 | 9 | 12 |
| --- | --- | --- | --- | --- | --- |
| Yield | 30% | 54% | 69% | 78% | 81% |
>
> Yield is highest at month 12. Is that also when the factory is improving fastest?

> [!check]- Answer & Why  
> **No.** Between months 9 and 12 yield gained only 3 points. Between months 0 and 3 it gained 24. "Highest" describes where you *are*. "Fastest" describes how much you *moved* in a step.

### Conceptual Why + Worked Example 1: the yield curve

**Step 1: Read the axes.** Across is time in months. Up is yield in percent. *Why:* a number means nothing until you know what it counts and per what.

**Step 2: State the trend.** Yield rises, and the rise gets gentler. *Why:* a rough picture first helps you catch arithmetic slips later.

**Step 3: Subtract neighbors, then divide by the step size.** *Why:* subtracting gives the movement, and dividing by the months taken makes stretches of different lengths comparable.

$$
\text{slope}=\frac{\text{later value}-\text{earlier value}}{\text{later time}-\text{earlier time}}
$$

A **percentage point** is the plain subtraction of two percentages. Going from 30% to 54% is +24 points, although as a ratio it is ×1.8 (an 80% increase).

| Months | Change | Slope (points per month) | Ratio (later ÷ earlier) |
| --- | --- | --- | --- |
| 0 → 3 | +24 | 8 | ×1.80 |
| 3 → 6 | +15 | 5 | ×1.28 |
| 6 → 9 | +9 | 3 | ×1.13 |
| 9 → 12 | +3 | 1 | ×1.04 |

**Step 4: Classify.** The changes are not equal, so this is not steady adding. The ratios are not equal, so it is not steady multiplying. It is **leveling off**.

**Step 5: Locate the fastest change.** Look for the steepest piece, not the tallest point.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 360" font-family="sans-serif" font-size="13" role="img" aria-label="Yield curve: steepest at the start, highest at the end (svg_diagram)">  
<title>Steepest is not highest (svg_diagram)</title>  
<rect width="640" height="360" fill="`#ffffff`" />  
<path d="M70 30V300H610" fill="none" stroke="#333" stroke-width="1.5" />  
<g stroke="#ddd"><path d="M70 235H610M70 170H610M70 105H610M70 40H610" /></g>  
<g fill="#333" text-anchor="end"><text x="62" y="304">0%</text><text x="62" y="239">25%</text><text x="62" y="174">50%</text><text x="62" y="109">75%</text><text x="62" y="44">100%</text></g>  
<g fill="#333" text-anchor="middle"><text x="70" y="318">0</text><text x="200" y="318">3</text><text x="330" y="318">6</text><text x="460" y="318">9</text><text x="590" y="318">12</text><text x="330" y="345">Months since production started (across)</text></g>  
<text x="80" y="24" fill="#333">Yield (up)</text>  
<polyline points="70,222 200,159.6 330,120.6 460,97.2 590,89.4" fill="none" stroke="`#1f5fbf`" stroke-width="3" />  
<g fill="`#1f5fbf`"><circle cx="70" cy="222" r="4" /><circle cx="200" cy="159.6" r="4" /><circle cx="330" cy="120.6" r="4" /><circle cx="460" cy="97.2" r="4" /><circle cx="590" cy="89.4" r="4" /></g>  
<path d="M70 222H200V159.6" fill="none" stroke="`#c0392b`" stroke-width="2" stroke-dasharray="5 4" />  
<path d="M460 97.2H590V89.4" fill="none" stroke="`#c0392b`" stroke-width="2" stroke-dasharray="5 4" />  
<g fill="`#c0392b`"><text x="80" y="242">STEEPEST: +24 points in 3 months</text><text x="590" y="70" text-anchor="end">HIGHEST, but only +3 points in 3 months</text></g>  
</svg>

**Misconception to drop:** *"A curve changes fastest where it is highest."* Height and steepness are separate readings. They sometimes coincide, as in the next example, but you have to check.

### Worked Example 2: the log axis

A **transistor** is a tiny on-off switch on a chip. Suppose one product line's transistor count goes like this (illustrative):

| Year | 0 | 2 | 4 | 6 | 8 | 10 |
| --- | --- | --- | --- | --- | --- | --- |
| Transistors (billions) | 1 | 2 | 4 | 8 | 16 | 32 |
| Change from previous |  | +1 | +2 | +4 | +8 | +16 |
| Ratio to previous |  | ×2 | ×2 | ×2 | ×2 | ×2 |

**Step 1: Subtract.** The changes grow (+1 up to +16), so this is not steady adding.

**Step 2: Divide.** Every ratio is ×2, so this is **steady multiplying**. After $n$ two-year steps the count is $1 \times 2^n$ billion.

**Step 3: Convert to one year with care.** Doubling every two years is *not* +50% per year. Two equal yearly multipliers must make ×2, and $1.41 \times 1.41 \approx 2$, so it is about +41% per year. This is compounding from ch00.it02.

**Step 4: Plot it two ways.**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 350" font-family="sans-serif" font-size="12" role="img" aria-label="Same doubling data on an ordinary axis and a logarithmic axis (svg_diagram)">  
<title>Same data, two vertical axes (svg_diagram)</title>  
<rect width="640" height="350" fill="`#ffffff`" />  
<g fill="#222" font-size="14" text-anchor="middle"><text x="170" y="20">Ordinary axis: equal gaps ADD 8</text><text x="490" y="20">Log axis: equal gaps MULTIPLY by 2</text></g>  
<g stroke="#ddd"><path d="M50 220H290M50 160H290M50 100H290M50 40H290" /><path d="M370 232H610M370 184H610M370 136H610M370 88H610M370 40H610" /></g>  
<path d="M50 40V280H290M370 40V280H610" fill="none" stroke="#333" stroke-width="1.5" />  
<g fill="#333" text-anchor="end"><text x="42" y="284">0</text><text x="42" y="224">8</text><text x="42" y="164">16</text><text x="42" y="104">24</text><text x="42" y="44">32</text><text x="362" y="284">1</text><text x="362" y="236">2</text><text x="362" y="188">4</text><text x="362" y="140">8</text><text x="362" y="92">16</text><text x="362" y="44">32</text></g>  
<g fill="#333" text-anchor="middle"><text x="50" y="298">0</text><text x="98" y="298">2</text><text x="146" y="298">4</text><text x="194" y="298">6</text><text x="242" y="298">8</text><text x="290" y="298">10</text><text x="370" y="298">0</text><text x="418" y="298">2</text><text x="466" y="298">4</text><text x="514" y="298">6</text><text x="562" y="298">8</text><text x="610" y="298">10</text><text x="170" y="320">Year</text><text x="490" y="320">Year</text><text x="320" y="342">Vertical values: transistors, in billions</text></g>  
<polyline points="50,272.5 98,265 146,250 194,220 242,160 290,40" fill="none" stroke="`#1f5fbf`" stroke-width="3" />  
<polyline points="370,280 418,232 466,184 514,136 562,88 610,40" fill="none" stroke="`#1f5fbf`" stroke-width="3" />  
<g fill="`#1f5fbf`"><circle cx="50" cy="272.5" r="4" /><circle cx="98" cy="265" r="4" /><circle cx="146" cy="250" r="4" /><circle cx="194" cy="220" r="4" /><circle cx="242" cy="160" r="4" /><circle cx="290" cy="40" r="4" /><circle cx="370" cy="280" r="4" /><circle cx="418" cy="232" r="4" /><circle cx="466" cy="184" r="4" /><circle cx="514" cy="136" r="4" /><circle cx="562" cy="88" r="4" /><circle cx="610" cy="40" r="4" /></g>  
</svg>

**Misconception to drop:** *"A straight line on a log axis means growth by equal amounts."* It means growth by equal **ratios**. Here the line is perfectly straight while the yearly additions keep getting bigger.

Log axes are often marked 1, 10, 100, 1,000, with each gap meaning ×10. Halfway between 10 and 100 is then about 32, not 55, because $10 \times 3.2 = 32$ and $32 \times 3.2 \approx 100$.

### The procedure in one picture

```mermaid
flowchart TD
  A["1. Read both axes: quantity and units"] --> B["2. Check the gaps: do they add or multiply?"]
  B --> C["3. State the trend"]
  C --> D["4. Over equal steps, subtract and divide neighbors"]
  D --> E{"What stays about the same?"}
  E -->|"Differences"| F["Steady adding: straight on an ordinary axis"]
  E -->|"Ratios"| G["Steady multiplying: straight on a log axis"]
  E -->|"Neither"| H["Say where it is steepest and how it bends"]
  F --> I["5. Stop at the edge of the measured data"]
  G --> I
  H --> I
```

If the steps across are unequal, divide each change by its step length before comparing slopes.

### Faded Example: how many chiplets?

A **chiplet** is one of several small pieces of chip joined inside a single outer case, called the **package**. A company tests building the same product from 1 to 6 chiplets. Smaller pieces mean less good material gets thrown out when one is faulty. More pieces mean more joining steps that can go wrong. **Final yield** is the percentage of finished packages that work (illustrative).

| Chiplets per package | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| Final yield | 50% | 64% | 72% | 75% | 73% | 68% |

> [!question] Complete the missing steps
>
> 1. **Axes (done):** across is the number of chiplets; up is final yield in percent.
> 2. **Slopes:** 1→2 is +14 points per added chiplet; 2→3 is +8. **You fill in** 3→4, 4→5 and 5→6.
> 3. **Trend:** ______
> 4. **Where is the rise steepest? Where is the curve highest?** ______
> 5. A pitch says: "The second chiplet gained 14 points, so six chiplets will reach $50 + 5 \times 14 = 120\%$." What two things are wrong?

> [!check]- Answer & Why  
> 2. **+3, −2, −5.** A negative slope means the value is falling.  
> 3. **Rises, flattens, then falls.** There is a hump.  
> 4. **Steepest rise: 1→2. Highest: 4 chiplets.** At the top, the slope is changing from positive to negative.  
> 5. First, the pitch assumes steady adding, but the gains shrink and then reverse. Second, yield cannot exceed 100%. The trade-off is visible in the curve: the benefit of smaller pieces is eventually outweighed by the cost in failed joins. These data favor 4 chiplets for yield; they say nothing about speed or price.

### Boundary Conditions & Failure Modes

#### 1. The across axis may not be a real measurement

Chip generations carry **node names** such as "7 nm" or "3 nm". Today these are product labels, not the measured size of any particular feature on the chip. Look at this illustrative roadmap:

| Node label | "7 nm" | "5 nm" | "3 nm" |
| --- | --- | --- | --- |
| Speed score | 100 | 115 | 129 |
| Price per chip | 100 | 115 | 140 |

The label number fell by 57%, while speed rose 29% and price went *up*. So a smaller label does not promise a chip that is proportionally faster, or cheaper at all. Compare measured speed and price, and treat the label as a name. A "slope per nanometer" here would be meaningless.

#### 2. Jitter can look like a trend

A factory heater should hold 200 °C. Its sensor reports once per second:

| Second | 0 | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- | --- |
| Reading (°C) | 200.0 | 200.4 | 199.7 | 200.5 | 199.8 | 200.3 |

The one-second slopes are +0.4, −0.7, +0.8, −0.7 and +0.5 °C per second. This wobble is called **sensor noise**. A controller that reacts hard to every slope keeps flipping the heater up and down, and can create real temperature swings while chasing false ones.

Over the whole stretch, the slope is only $(200.3 - 200.0) / 5 = 0.06$ °C per second. A longer step shrinks the effect of jitter on the slope. The catch is that a real, sudden change gets noticed later.

#### 3. A trend holds only where you measured it

A factory automates its assembly tasks in stages (illustrative):

| Share of tasks automated | 0% | 25% | 50% | 75% | 100% |
| --- | --- | --- | --- | --- | --- |
| Good units per hour | 40 | 55 | 64 | 62 | 45 |

Extending the first step's +15 predicts 100 units at full automation. The measured result is 45. In this example the last tasks handed to robots were fiddly ones, such as routing floppy cables, where people adjust more easily. Keeping people for those tasks (**human-in-the-loop** work) beats full automation here, though a different line could give a different curve.

A real case: in 2018, Tesla chief executive Elon Musk publicly called excessive automation at Tesla a mistake, during trouble raising Model 3 output. The table above is not Tesla data.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem A: unassisted  
> Cameras on an inspection line store this many images per day (illustrative):
>
| Month | 0 | 1 | 2 | 3 |
| --- | --- | --- | --- | --- |
| Images | 500 | 600 | 720 | 864 |
>
> Is this steady adding or steady multiplying? What shape would it have on an ordinary axis and on a log axis? If the pattern held, what would month 5 be?

> [!check]- Answer & Why  
> Differences are +100, +120, +144, which are not equal. Ratios are ×1.2 every month, so it is **steady multiplying** (+20% per month). It bends upward on an ordinary axis and is a straight line on a log axis. Month 5 is $864 \times 1.2 \times 1.2 \approx 1{,}244$. Adding 144 twice would give 1,152, which misses the compounding. The forecast depends on the pattern continuing, which the data cannot guarantee.

> [!question] Problem B: a falling line in a pitch  
> A slide shows weekly machine stoppage hours on a log axis marked 1, 2, 4, 8, 16, 32, 64 with equal gaps. The line falls straight through 64, 32, 16 and 8 for weeks 1 to 4. The presenter says, "We remove a steady number of hours each week, so we will soon hit zero." Judge the claim.

> [!check]- Answer & Why  
> The claim is **wrong**. The hours removed were 32, 16 and 8, which shrink each week. The straight line on a log axis shows a steady *ratio*: stoppage is multiplied by ½ each week. If that continued, the next values would be 4 and 2. Repeated halving gets small but does not reach zero.

> [!question] Problem C: transfer to a digital twin  
> A **digital twin** is a computer model of a real machine. A vendor's twin predicts a packaging machine's output. Speed is in items attempted per minute; output is good items per minute (illustrative).
>
| Speed setting | 10 | 20 | 30 | 40 | 50 |
| --- | --- | --- | --- | --- | --- |
| Twin predicts | 10 | 20 | 30 | 40 | 50 |
| Real machine | 10 | 20 | 29 | 33 | 31 |
>
> The vendor says, "Run the twin with finer detail and more often, and it will find the best speed." Compare the slopes and respond.

> [!check]- Answer & Why  
> Per step of 10 in speed, the twin gains +10, +10, +10, +10. The real machine gains +10, +9, +4, −2. The real curve levels off and falls, with the best *tested* setting at 40. The twin's shape suggests it assumes every attempted item comes out good. Running that same wrong rule more often, or in finer detail, repeats the error. Someone has to find the physical cause (for instance, slipping or vibration at high speed, both still to be checked), change the model, and test it against new measurements. A digital twin does not repair a bad underlying model by itself.

### Retention Anchors

**Decision triggers**

| When you see... | Do this |
| --- | --- |
| Any graph | Read both axes and units first |
| Evenly spaced marks like 1, 10, 100 | Treat it as a log axis: gaps multiply |
| "It keeps growing like this" | Subtract *and* divide neighbors, then ask how far the data really go |
| A jumpy signal | Compare slopes over longer stretches before reacting |
| A model's prediction | Set its curve beside real measurements |

**Invariants**

- Equal differences over equal steps mean steady adding.
- Equal ratios over equal steps mean steady multiplying.
- Slope tells you how fast; height tells you how much.

**Error traps**

- A straight line on a log axis is **not** growth by equal amounts.
- The highest point is **not** automatically the fastest-changing one.
- A label such as "3 nm" is **not** a measurement you can do slope arithmetic with.
- More chiplets, more automation or more computing is **not** automatically better. Read the curve.

## Chances that multiply, averages that steady

## Chances that multiply, averages that steady

### Advance Organizer

**Where this sits:** Chapter 0 (the toolkit), unit 4 of 57. Chips are made through hundreds of steps in a row, and automated factory lines chain station after station. To judge a claim about either one, you need to know what a long chain does to a high success rate.

**Refresher (ch00.it02, percentages that compound):** each percentage change applies to whatever amount is there *now*, so repeated changes multiply instead of simply adding.

**Problem solved:** a pitch says, "Every step is 99% reliable." By the end of this unit you can say how many finished products that promises, and how much a few measurements can be trusted.

> [!question] Entry Prediction  
> A product goes through **100 steps**. Each step succeeds 99 times out of 100. A failed item is thrown out. You start **1,000** items. About how many finish all 100 steps?
>
> A) 990 B) 900 C) 370 D) 0
>
> Commit to one and say why before opening the answer.

> [!check]- Answer & Why  
> **C, about 370** (more precisely, 366).
>
> - **A** applies the 99% only once, but it applies at every step.
> - **B** is a reasonable sense that "some loss builds up", but it badly underestimates 100 rounds of loss.
> - **D** subtracts 1% of the *starting* 1,000 a hundred times. Each step can only remove 1% of the items *still there*.

### Concrete-to-Abstract Model

#### Concept 1: a chance is a count out of many

"This step has a 99% **chance** of success" means that over many similar tries, about **990 out of 1,000** succeed. The same number can be written three ways: 99%, 99 out of 100, or 0.99.

It does not promise that every batch of 1,000 gives exactly 990. It is what you expect on average.

#### A grounded case: three stations in a row

Picture a line with three stations, each passing 99 of 100 items that reach it. These numbers are illustrative, not data from a real factory.

```mermaid
flowchart LR
    S["Start: 1,000"] --> A["After step 1: 990"]
    A --> B["After step 2: about 980"]
    B --> C["After step 3: about 970"]
    S -. "10 lost" .-> X["Thrown out"]
    A -. "about 10 lost" .-> X
    B -. "about 10 lost" .-> X
    C --> D["After step 100: about 366"]
```

Step 2 never sees the 10 items lost at step 1. It takes 99% of **990**, which is 980.1.

#### Concept 2: independent chances multiply

Two steps are **independent** when the result of one does not change the chance of the other. If every step must succeed and the steps are independent, multiply:

$$
\text{expected survivors} = \text{start} \times p_1 \times p_2 \times \dots \times p_n
$$

Here $p_1$ is the chance for step 1, written as a decimal. When all $n$ steps share the same chance $p$, the exponent counts the repeats:

$$
\text{expected survivors} = \text{start} \times p^n
$$

| Steps at 99% each | Expected survivors out of 1,000 |
| --- | --- |
| 1 | 990 |
| 10 | about 904 |
| 50 | about 605 |
| 100 | about 366 |
| 500 | about 7 |

**Invariant (the rule that stays true):** adding a must-succeed step with a chance below 100% always lowers the share that gets all the way through.

#### When multiplying misleads

Suppose two cameras check for bad parts, and each misses 10 of every 100 bad ones. If their misses are independent, both miss the same part about $0.10 \times 0.10 = 0.01$ of the time, or 1 in 100.

But if the same dust blinds both cameras, they may miss the *same* parts. Then as many as 10 in 100 slip past both. A shared cause breaks independence.

This is also a warning about computer models of a factory, often sold as "digital twins". A model that assumes 99% and independence will repeat those assumptions back as a forecast. If the real line has a shared fault, the forecast can be confidently wrong.

#### Concept 3: average and spread

The **average** is the total divided by how many values there are. The **spread** is how widely the values scatter. A simple measure of spread is the **range**: largest minus smallest.

**A sensor case:** an oven is truly holding at 200 °C, but its temperature sensor is "noisy", meaning its readings jitter from one moment to the next.

| Group | Five readings (°C) | Average | Range |
| --- | --- | --- | --- |
| 1 | 196, 205, 199, 203, 197 | 200.0 | 9 |
| 2 | 202, 195, 198, 204, 198 | 199.4 | 9 |
| 3 | 201, 206, 197, 199, 201 | 200.8 | 9 |

Single readings run from 195 to 206, a range of **11**. The three averages run from 199.4 to 200.8, a range of only **1.4**.

Now suppose a controller switches the heater off whenever it sees more than 202 °C. Acting on single readings, it would switch off at 205 although the oven is fine. Acting on five-reading averages, it would leave the heater alone.

Two limits apply:

- Collecting five readings takes time, so the controller reacts later to a real change.
- Averaging steadies random scatter. It does **not** fix a sensor that always reads 4 degrees too high.

Counts scatter too. For the 100-step line, five batches of 1,000 might finish with 351, 378, 362, 384 and 355 items. Their average is 366, and their range is 33.

> [!question] Quick check  
> A line's last four batches finished with 372, 358, 369 and 365 items. What are the average and range? Does the 358 batch alone show that the line got worse?

> [!check]- Answer & Why  
> The average is $(372 + 358 + 369 + 365) / 4 = 1464 / 4 = 366$. The range is $372 - 358 = 14$.
>
> No. Batches scatter around the expected count even when nothing has changed. One slightly low batch fits inside ordinary scatter. A run of batches far below the usual spread would be a reason to investigate.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: a package built from several chips

Some products put several small chips, often called **chiplets**, into one protective case, called a **package**.

**Case:** four chiplets are attached one at a time. Each attachment succeeds 99 times out of 100. A final sealing step succeeds 98 times out of 100. Assume all five steps are independent, and any failure scraps the package. How many of 1,000 packages come out good?

| Action | Result | Why |
| --- | --- | --- |
| List what must succeed | 4 attachments and 1 seal | Missing one link overstates the result |
| Attach chiplet 1 | $1000 \times 0.99 = 990$ | 99% of those started |
| Attach chiplet 2 | $990 \times 0.99 = 980.1$ | 99% of the survivors only |
| Attach chiplet 3 | $980.1 \times 0.99 \approx 970.3$ | Keep decimals until the end |
| Attach chiplet 4 | $970.3 \times 0.99 \approx 960.6$ | Same rule again |
| Seal | $960.6 \times 0.98 \approx 941.4$ | This step has its own chance |

**Result:** about **941 good** and 59 scrapped.

**Trade-off:** with 8 chiplets instead of 4, the same method gives $1000 \times 0.99^8 \times 0.98 \approx 904$. More pieces add more links. Using chiplets can bring benefits too, which this calculation does not measure.

**A shortcut and its limit:** adding the failure rates $(1+1+1+1+2 = 6\%)$ predicts 940, close to 941. For 100 steps at 1% each, adding predicts 100% failure, yet about 366 items survive. Use multiplication.

#### Faded practice: the robot line

A vendor says, "Each of our 20 robot stations is 99.5% reliable, so the line is 99.5% reliable." Assume independent stations and no repairs.

> [!question] Complete the steps
>
> 1. The chance for one station as a decimal is **0.995**.
> 2. For 10 stations, $0.995^{10} \approx 0.951$, or about 951 out of 1,000.
> 3. Your turn: how many out of 1,000 pass all 20 stations?
> 4. Your turn: how many would pass if every station were improved to 99.9%?

> [!check]- Answer & Why  
> 3. $1000 \times 0.995^{20} \approx 905$. The second group of 10 stations takes about 95.1% of the 951 survivors. The vendor quoted one station's chance as the whole line's.  
> 4. $1000 \times 0.999^{20} \approx 980$. A small gain at each station matters because it is collected 20 times.

#### Misconception repair 1: "99% steps make a 99% process"

**Why it tempts:** every number in sight is 99.

**Repair:** 99% describes **one** step. The process needs *all* the steps. Ask, "How many must-succeed steps are there?" before accepting any line-wide claim.

The same question applies to automation pitches. "Fully automated" does not tell you the chance at each station, or whether a person could catch and repair a fault. Compare the counts for each design instead of assuming that more automation wins. Likewise, a smaller nanometer label on a chip roadmap tells you nothing by itself about these step chances.

#### Misconception repair 2: "After several failures, a success is due"

**Why it tempts:** we expect the average to "balance out" soon.

**Repair:** if tries are independent, a step does not remember. After three failures, the next try at a 99% step is still 99%. Over many later tries, the early failures matter less to the average because they are mixed with more results, not because extra successes arrive to repay them.

A streak can also be **evidence**. At a true 1% failure chance, three particular independent tries all fail with chance $0.01^3$, which is 1 in 1,000,000. If you see that, check whether something changed, such as a bent tool. In that case the next success may be *less* likely than before.

### Exit Check (Production & Transfer)

> [!question] A warehouse automation pitch  
> A robot fills an order using **30 picks** in a row. Each pick succeeds 99 times out of 100, one failed pick spoils the order, and picks are assumed independent.
>
> 1. The seller says orders are "99% reliable". How many of 1,000 orders do you expect to be correct? Explain the cause of the gap.
> 2. The last four orders failed. A manager says, "A good one is due." Respond.
> 3. A shelf scale weighs an item that is truly 500 g. It reads 498, 507, 501, 494 and 500 g. The robot rejects anything below 495 g. Compare acting on the fourth reading with acting on the average, and name one thing averaging cannot fix.

> [!check]- Answer & Why
>
> 1. $1000 \times 0.99^{30} \approx 740$ correct orders, so about 260 are spoiled. Each pick takes its 1% from the orders that survived earlier picks, and that happens 30 times.
> 2. Nothing is owed. If orders are independent, the next one still has about a 74% chance of success. Also, four failures in a row has a chance of about $0.26^4 \approx 0.005$, or 5 in 1,000, for any particular set of four. That is unusual enough to check for a shared cause, though across many orders such a streak will sometimes happen by luck.
> 3. The fourth reading, 494 g, would reject a correct item. The average is $2500 / 5 = 500$ g, so the item passes. The range of 13 g shows how much single readings scatter. Averaging cannot fix a scale that always reads too low or too high by the same amount.

### Retention Anchors

**Core primitives**

- **Chance:** a count expected out of many tries. 99% is about 990 of 1,000.
- **Independent:** one outcome does not change the chance of another.
- **Average:** total divided by number of values.
- **Range:** largest minus smallest.

**Causal edges**

- More must-succeed steps → fewer items finish.
- A higher chance at every step → the gain multiplies along the chain.
- Averaging more readings with independent random noise → averages usually scatter less.
- A shared cause → failures can happen together → simple multiplication can mislead.

**Boundary conditions**

- Multiply this way only when the steps are independent, or when each chance is measured *given that earlier steps succeeded*.
- The $p^n$ form needs the same chance at every step.
- Repairs, retries and backups change the chain, so count them separately.
- Expected counts are not guarantees for one batch.
- Averaging reduces random scatter, not a consistent offset.

**One line to carry forward:** count how many things must go right, then multiply.

## Charge, voltage, current and resistance

## Charge, voltage, current and resistance

### Advance Organizer

A sensor in a factory tank is moved far from its control box, on a long cable. The tank has not changed, yet the reading is now 4% low. To explain that, you need four ideas: what moves in a wire, how fast it moves past a point, what pushes it, and what holds it back.

| Toolkit question | Quantity | Unit |
| --- | --- | --- |
| What is moving? | Charge, $Q$ | coulomb (C) |
| How much passes per second? | Current, $I$ | ampere (A) |
| How hard is each unit of charge pushed? | Voltage, $V$ | volt (V) |
| How much push does each amp need? | Resistance, $R$ | ohm (Ω) |

Chips, sensors and motor controls are all built from circuits that these quantities describe. This unit stays with the simplest case, a **single loop**: one unbranched path from a supply (such as a battery), through components, and back.

**Refresher (ch00.it02):** successive percentage changes multiply rather than add, and you can solve a one-unknown equation by doing the same operation to both sides.

> [!question] Entry Prediction  
> A 12 V battery drives a single loop containing one **resistor** (a part made to hold back charge flow), labelled 240 Ω. A meter just *before* the resistor shows that 50 thousandths of a coulomb pass each second.
>
> 1. What does a second meter just *after* the resistor show: less, the same, or zero?
> 2. If you swap in a 480 Ω resistor, what happens to the reading?
>
> Commit to both answers before opening.

> [!check]- Answer & Why
>
> 1. **The same.** A single loop has no other path and, in steady operation, no place where charge keeps piling up. What goes in each second comes out each second.
> 2. **It halves**, to 25 thousandths of a coulomb per second. The battery gives the same push, but each unit of flow now needs twice as much of it.

### Intuition to Formalism

#### Step 1: Concrete scene

**Charge** is a property of the tiny particles in matter. In a metal wire, some particles called **electrons** are free to move, and each carries the same small amount of charge. We count charge in **coulombs**. One coulomb is the charge of about $6.24 \times 10^{18}$ electrons.

Picture a closed loop of pipe already full of water, with a pump in one place and a narrow section in another.

<!-- tapestry-visual:start id=ch00.it05.v1 -->
![A closed water loop with a pump and a narrow section. Flow arrows are the same size everywhere, and pressure is higher before the narrow section than after it.](Attachments/ch00_it05_v1.jpg)
*One loop: the flow is the same all round, and the pressure differs across the narrow part.*
<!-- tapestry-visual:end id=ch00.it05.v1 -->

| Water loop | Electric loop |
| --- | --- |
| Amount of water | Charge |
| Litres passing a point each second | Current |
| Pressure difference between two points | Voltage |
| Narrow section | Resistance |

**Where the analogy breaks:** a cut pipe spills water, but a cut wire spills nothing, and the current stops everywhere in the loop. Water through a narrow section also need not follow the simple proportional rule you will see below.

#### Step 2: Representational

Here is the loop from your prediction, drawn with standard symbols.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 580 300" width="100%" role="img" aria-label="Single loop circuit (svg_diagram)">  
<title>Single loop: equal current at two meters, voltage measured across the resistor (svg_diagram)</title>  
<rect x="0" y="0" width="580" height="300" fill="`#ffffff`" />  
<g stroke="`#222222`" stroke-width="2" fill="none">  
<path d="M80 140 V60 H240 M280 60 H440 V110 M440 190 V240 H280 M240 240 H80 V160" />  
<line x1="58" y1="140" x2="102" y2="140" />  
<line x1="68" y1="160" x2="92" y2="160" stroke-width="6" />  
<rect x="425" y="110" width="30" height="80" />  
<circle cx="260" cy="60" r="20" />  
<circle cx="260" cy="240" r="20" />  
<path d="M440 90 H510 V130 M510 170 V210 H440" />  
<circle cx="510" cy="150" r="20" />  
</g>  
<g fill="`#222222`">  
<polygon points="170,60 156,53 156,67" />  
<polygon points="150,240 164,233 164,247" />  
<circle cx="440" cy="90" r="4" />  
<circle cx="440" cy="210" r="4" />  
</g>  
<g font-family="sans-serif" font-size="14" fill="`#222222`" text-anchor="middle">  
<text x="260" y="65">A</text>  
<text x="260" y="245">A</text>  
<text x="510" y="155">V</text>  
<text x="30" y="155">12 V</text>  
<text x="112" y="134">+</text>  
<text x="112" y="175">−</text>  
<text x="390" y="155">240 Ω</text>  
<text x="260" y="28">50 mA</text>  
<text x="260" y="280">50 mA</text>  
<text x="510" y="234">12 V</text>  
<text x="165" y="42">current</text>  
</g>  
</svg>

- An **ammeter** (circle A) sits *in* the path and counts charge per second going through it.
- A **voltmeter** (circle V) touches *two points* and compares them.
- Arrows show **conventional current**, drawn from + round to −. Electrons, being negatively charged, actually drift the other way. The calculations work as long as you keep one convention.

Now change one thing at a time (mA means milliamps, thousandths of an amp):

| Supply voltage | Resistance | Current | What changed from row 1 |
| --- | --- | --- | --- |
| 6 V | 100 Ω | 60 mA | starting case |
| 12 V | 100 Ω | 120 mA | voltage ×2, current ×2 |
| 6 V | 200 Ω | 30 mA | resistance ×2, current ×½ |
| 12 V | 200 Ω | 60 mA | both ×2, current unchanged |

#### Step 3: Abstract rules

**Current** is charge passing a point per second:

$$
I = \frac{Q}{t} \qquad 1\ \text{A} = 1\ \text{C per second}
$$

**Voltage** is the push per unit of charge *between two points*, measured in volts. "Push" is a working picture, not a force you would measure in newtons. The next unit sharpens it.

**Resistance** is how many volts it takes across a component for each amp through it:

$$
R = \frac{V}{I} \qquad \text{so} \qquad V = I \times R \qquad \text{and} \qquad I = \frac{V}{R}
$$

For metal wires and ordinary resistors at a steady temperature, $R$ stays about the same when you change $V$. That behaviour is called **Ohm's law**.

#### Worked Example 1: find the current, then the charge

A 12 V supply, one 240 Ω resistor. How much charge passes in one minute?

1. **Choose the form with the unknown alone.** We want current: $I = V/R$.
2. **Check that the voltage belongs to that resistance.** The resistor is the only resistance, so all 12 V is across it.
3. **Calculate.** $I = 12 / 240 = 0.05$ A $= 50$ mA.
4. **Turn a rate into an amount.** $Q = I \times t = 0.05 \times 60 = 3$ C.

#### Worked Example 2: choose a resistance

You want 20 mA from a 24 V supply.

1. **Convert units first**, so volts, amps and ohms match: 20 mA = 0.02 A.
2. **Rearrange:** divide both sides of $V = I \times R$ by $I$, giving $R = V/I$.
3. **Calculate:** $R = 24/0.02 = 1200$ Ω $= 1.2$ kΩ.
4. **Sanity check:** $0.02 \times 1200 = 24$ V.

#### Faded Example: your turn

> [!question] Complete the steps  
> A 5 V supply drives 2 mA through one resistor.
>
> 1. Convert the current to amps: ____
> 2. Find the resistance: ____
> 3. The supply is changed to 3.3 V with the same resistor. Find the new current: ____

> [!check]- Answer & Why
>
> 1. 2 mA = 0.002 A. Skipping this gives an answer 1000 times off.
> 2. $R = 5/0.002 = 2500$ Ω.
> 3. $I = 3.3/2500 = 0.00132$ A = 1.32 mA. The resistance belongs to the component, so it carries over. The current does not, because it depends on the voltage applied.

### First-Principles Mechanism & Misconceptions

#### Why the loop behaves this way

The supply keeps a voltage between its two ends. That makes free charges all round the loop drift, almost as soon as the loop closes. They do not have to travel from the battery to the resistor first, because the wire is already full of them.

The current settles at the value where the voltage needed across all the parts equals the voltage supplied. When resistances come one after another in a single loop, the same current passes through each, their voltages add, and so their resistances add:

$$
V_{\text{supply}} = I R_1 + I R_2 = I\,(R_1 + R_2)
$$

```mermaid
flowchart LR
  V["Supply voltage"] -->|"raise it: current rises"| I["Loop current<br/>same at every point"]
  R["Total loop resistance"] -->|"raise it: current falls"| I
  I --> D["Voltage across each part<br/>= current × that part's resistance"]
```

#### Misconception 1: "Current gets used up in a component"

> [!question] Predict  
> Suppose 0.5 C entered a resistor each second and only 0.3 C left. What would be true inside it after 10 seconds?

> [!check]- Answer & Why  
> **Refute:** 2 extra coulombs would be stuck inside (0.2 C each second for 10 s), and the pile would keep growing. In a steady loop that does not happen, and ammeters on both sides read the same.
>
> **Repair:** what differs between the two sides of a resistor is the *voltage level*, not the *charge per second*. A battery does run down, but not because current disappears. The next unit identifies what is being spent.

#### Misconception 2: "Voltage flows along the wire"

> [!question] Predict  
> (a) A 12 V battery sits on a shelf, connected to nothing. (b) In the circuit above, a voltmeter touches two points a short distance apart on one thick wire. What are the voltage and current in each case?

> [!check]- Answer & Why  
> **(a)** 12 V between its ends, 0 A. Voltage exists with nothing flowing.
>
> **(b)** Almost 0 V, while the full 50 mA passes. A short thick wire has very little resistance, so $I \times R$ is tiny.
>
> **Repair:** current goes **through** a point. Voltage is **across** two points. If voltage were a substance flowing along the wire, the meter in (b) would read about 12 V.

#### Boundary conditions

- **Not every component has a fixed $R$.** In diodes and LEDs (one-way parts, some of which light up), current is not proportional to voltage. Do not apply one resistance value at all voltages.
- **Real supplies and wires are not ideal.** $I = V/R$ suggests enormous current as $R$ approaches zero. In reality the battery and wires limit it, but it can still be dangerous. Never connect a battery's ends directly together.
- **Wire shape matters.** For the same material, resistance grows with length and shrinks as the cross-section area grows. Halve both the width and height of a wire at the same length: area becomes ¼, so resistance becomes at least 4 times larger. In extremely narrow chip wires it rises even more than that. This is one reason making everything smaller does not automatically make a chip better.

### Contrasting Cases

Now return to the tank sensor. Its long cable adds 10 Ω of wire resistance in total. Compare two ways of sending the reading.

|  | Voltage signal (fails) | Current signal (holds) |
| --- | --- | --- |
| What the sensor holds fixed | 5.00 V at its own end | 20 mA in the loop |
| Receiver resistance | 240 Ω | 250 Ω |
| Effect of 10 Ω wire | Total is 250 Ω, so $I = 5/250 = 20$ mA | Sensor still drives 20 mA |
| Voltage at receiver | $0.02 \times 240 = 4.80$ V | $0.02 \times 250 = 5.00$ V |
| Result | Reads 4% low | Reads correctly |

In the voltage case, the wire takes 0.2 V of the 5 V for itself. This example exaggerates the effect: a well-designed voltage input has very high resistance, draws very little current and so loses very little in the wire.

The current method is widely used in industry as the **4–20 mA loop**. With a 250 Ω receiver, 4 mA appears as 1 V and 20 mA as 5 V.

**The non-example.** The current-signal sensor is *not* a fixed-voltage supply. Its electronics adjust their output to hold the chosen current, so adding wire resistance does not lower $I$. $V = IR$ still holds for the wire and the receiver. What changed is *which quantity the source controls*. This works only while the supply has enough voltage to drive that current.

| Situation | Held fixed | Add resistance, and... |
| --- | --- | --- |
| Battery and resistor | Voltage (ideally) | current falls |
| Current-loop sensor | Current (within limits) | total voltage needed rises |

### Exit Check

Answer without looking back.

> [!question] 1. Mechanism recall  
> Explain why two ammeters on opposite sides of a resistor in a single loop agree, and what a voltmeter across that resistor tells you.

> [!check]- Answer & Why  
> There is one path and charge does not keep accumulating, so the same charge per second passes every point. The voltmeter reads the difference in push per unit of charge between the resistor's two ends, equal to $I \times R$. A good answer keeps "through" for current and "across" for voltage.

> [!question] 2. Discrimination  
> Which statements are correct?
>
> - A. "12 volts are flowing through the wire."
> - B. "There is 12 V between the battery's ends, even with the switch open."
> - C. "The current is smaller after the second resistor than before the first."
> - D. "Doubling the resistance with a fixed-voltage supply halves the current."

> [!check]- Answer & Why  
> **B and D** are correct. A treats voltage as a moving substance. C treats current as consumed. B works because voltage needs no flow. D follows from $I = V/R$, given a constant $R$ for each setting and an ideal supply.

> [!question] 3. Novel transfer  
> A factory conveyor uses a 24 V supply to drive a **relay coil** (an electrically operated switch), with resistance 480 Ω. A corroded connector in the same loop adds 120 Ω. Suppose the relay needs at least 45 mA to switch reliably.
>
> A technician says: "The connector uses up some current, so less goes back to the supply than came out."
>
> (a) Correct the technician. (b) Find the current. (c) Find the largest connector resistance that still allows 45 mA.

> [!check]- Answer & Why  
> **(a)** The current is the same leaving and returning. The connector reduces the current *everywhere in the loop* by raising total resistance.
>
> **(b)** $I = 24/(480 + 120) = 24/600 = 0.04$ A = 40 mA, below the 45 mA needed. Without corrosion it would be $24/480 = 50$ mA. The connector takes $0.04 \times 120 = 4.8$ V, leaving 19.2 V for the coil.
>
> **(c)** Largest total: $24/0.045 \approx 533$ Ω. Subtract the coil: about **53 Ω**. This is why a fault in a cheap connector can stop an expensive machine.

> [!question] 4. Spiral link: percentages that compound (ch00.it02)  
> A supply's voltage falls by 10% and the loop's resistance rises by 20%. By what percentage does the current change?

> [!check]- Answer & Why  
> New current = old × $0.90/1.20$ = old × 0.75, a **25% fall**. Adding the percentages to get 30% is wrong: the changes act as multiplying and dividing factors.

### Retention Anchors

**Primitives**

- Charge $Q$: what moves (C)
- Current $I = Q/t$: charge per second **through** a point (A)
- Voltage $V$: push per unit of charge **across** two points (V)
- Resistance $R = V/I$: volts needed per amp (Ω)

**Causal edges (single loop)**

- Fixed voltage: more resistance → less current
- Fixed resistance: more voltage → proportionally more current
- Source that holds current fixed: more resistance → more voltage needed
- Resistances one after another add

**Refuted**

- ~~Current is used up~~: it is the same all round a single loop.
- ~~Voltage flows~~: it is a difference between two points, and can exist with no current.

## Charge buckets, energy, power and heat

## Charge buckets, energy, power and heat

### Advance Organizer

**Where this sits:** Chip and factory claims often come down to "how much energy does each action take, and how fast does that become heat?" This unit gives you the tools to check.

**Refresher:** Charge (measured in coulombs, C) flows as current (coulombs per second, called amperes, A), voltage (V) is the push per coulomb, and resistance (ohms, Ω) links them by $V = I \times R$.

**Problem solved:** Every time a signal inside a chip changes, something tiny gets filled with charge or emptied. You will work out what that costs.

> [!question] Entry Prediction  
> A supply held at a fixed voltage fills an empty charge store through a wire until it is full. Compared with the energy that ends up stored, how much energy did the supply spend?
>
> (a) The same (b) Twice as much (c) It depends on the wire's resistance
>
> Commit to an answer and a reason before opening.

> [!check]- Answer & Why  
> **(b), twice as much.** The supply pushes every coulomb at full voltage, but the store's voltage starts at zero and only climbs gradually. On average, each coulomb keeps half its energy, and the other half becomes heat along the way. A lower resistance fills the store faster but does not change that half.

### Concrete-to-Abstract Model

#### A case: the camera flash

A small battery cannot power a blinding camera flash directly. Instead, the flash unit spends a few seconds filling a **capacitor**, then empties it in about a thousandth of a second.

A capacitor is two metal surfaces separated by an insulator (a material that blocks current). Charge is moved off one surface and onto the other, and a voltage builds between them.

**Capacitance** ($C$) says how much charge it takes to raise that voltage by one volt:

$$
C = \frac{Q}{V}
$$

Here $Q$ is the charge moved. The unit is the farad (F): one coulomb per volt. For the same voltage, a bigger $C$ holds more charge.

#### A picture to think with

Imagine a huge tank whose water surface stays at one height, feeding an empty bucket through a pipe.

<!-- tapestry-visual:start id=ch00.it06.v1 -->
![A large tank feeds a half-filled bucket through a narrow pipe, with an arrow showing the height difference between the two water surfaces.](Attachments/ch00_it06_v1.jpg)
*Water starts at full supply height and ends at the bucket's current level.*
<!-- tapestry-visual:end id=ch00.it06.v1 -->

Water height plays the role of voltage, the amount of water is charge, and the bucket's floor area is capacitance. The first water poured in sits near the bottom, and the last sits near the top, so the **average** stored height is half the final height.

**Where the picture breaks:** a capacitor does not collect extra charge overall. One surface gains exactly what the other loses, and $Q$ means the amount moved across.

#### Concrete numbers: four parcels of charge

**Energy** is the ability to make something happen (heat, light, motion), measured in **joules** (J). One volt means one joule for each coulomb, so energy = charge × voltage.

A supply fixed at 8 V fills a capacitor with 4 C, in four parcels of 1 C each. The capacitor's voltage climbs steadily from 0 V to 8 V.

| Parcel | Average capacitor voltage as it arrives | Stored | Supply spends | Lost as heat |
| --- | --- | --- | --- | --- |
| 1st | 1 V | 1 J | 8 J | 7 J |
| 2nd | 3 V | 3 J | 8 J | 5 J |
| 3rd | 5 V | 5 J | 8 J | 3 J |
| 4th | 7 V | 7 J | 8 J | 1 J |
| **Total** | **4 V** | **16 J** | **32 J** | **16 J** |

The average voltage is 4 V, exactly half of 8 V.

#### The same thing as a shape

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 360" width="100%" role="img">  
<title>(svg_diagram) Voltage against charge: stored energy and heat are two equal triangles</title>  
<text x="245" y="24" text-anchor="middle" font-size="14" fill="currentColor">(svg_diagram) Supply spends the whole rectangle: QV</text>  
<polygon points="70,300 420,300 420,60" fill="`#3b82f6`" fill-opacity="0.3" />  
<polygon points="70,300 70,60 420,60" fill="`#f97316`" fill-opacity="0.3" />  
<rect x="70" y="60" width="350" height="240" fill="none" stroke="`#888888`" stroke-width="1.5" />  
<line x1="70" y1="300" x2="420" y2="60" stroke="`#888888`" stroke-width="3" />  
<line x1="70" y1="180" x2="420" y2="180" stroke="`#888888`" stroke-dasharray="6 5" />  
<text x="175" y="120" text-anchor="middle" font-size="15" fill="currentColor">Heat: ½ QV</text>  
<text x="320" y="250" text-anchor="middle" font-size="15" fill="currentColor">Stored: ½ QV</text>  
<text x="62" y="65" text-anchor="end" font-size="13" fill="currentColor">V</text>  
<text x="62" y="185" text-anchor="end" font-size="13" fill="currentColor">V/2</text>  
<text x="62" y="305" text-anchor="end" font-size="13" fill="currentColor">0</text>  
<text x="420" y="320" text-anchor="middle" font-size="13" fill="currentColor">Q</text>  
<text x="245" y="345" text-anchor="middle" font-size="13" fill="currentColor">Charge moved</text>  
<text x="20" y="180" text-anchor="middle" font-size="13" fill="currentColor" transform="rotate(-90 20 180)">Capacitor voltage</text>  
</svg>

The sloped line is the capacitor's voltage as it fills. The area under it is what gets stored. The area above it, up to the supply voltage, is what gets lost.

Since $Q = C \times V$:

$$
E_{\text{stored}} = Q \times \frac{V}{2} = \tfrac{1}{2}CV^2
$$

$$
E_{\text{supply}} = Q \times V = CV^2
$$

**Invariant:** filling an empty capacitor from a fixed-voltage supply through a resistance stores half of what the supply spends. When the capacitor is later emptied through a resistance, the stored half becomes heat too.

```mermaid
flowchart LR
    S["Supply spends C × V²"] --> P{"Filling path<br/>with resistance"}
    P -->|"half"| H1["Heat while filling"]
    P -->|"half"| K["Stored in capacitor"]
    K -->|"emptied through resistance"| H2["Heat while emptying"]
```

#### Energy versus power

**Power** is how fast energy is transferred. Its unit is the **watt** (W), one joule per second:

$$
P = \frac{E}{t}
$$

The flash capacitor has $C = 100$ µF (0.0001 F) and is filled to 300 V, so it stores $\tfrac{1}{2} \times 0.0001 \times 300^2 = 4.5$ J.

| Device | Power | Time | Energy |
| --- | --- | --- | --- |
| Camera flash | 4,500 W | 0.001 s | 4.5 J |
| Electric shower heater | 3,500 W | 600 s | 2,100,000 J |

The flash has the higher power, yet uses hundreds of thousands of times less energy.

(Flash units fill their capacitors through a special voltage-converting circuit, not straight from a fixed supply, so the half-lost rule does not describe their charging.)

#### Resistive heating

**Resistive heating** is energy turning into heat as current pushes through resistance. Multiplying voltage (joules per coulomb) by current (coulombs per second) gives joules per second, so $P = V \times I$.

For a resistance, $V$ is the voltage across it, $V = I \times R$, which gives:

$$
P = I^2 R
$$

A power connection of 0.001 Ω carrying 100 A makes $100^2 \times 0.001 = 10$ W of heat. At 200 A it makes 40 W. Doubling the current makes **four times** the heat, the same squaring pattern you saw with area and side length.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: one wire on a chip

**Given (illustrative values):** a wire and the inputs it feeds have $C = 2$ pF (a picofarad, pF, is $10^{-12}$ F). The supply is 0.8 V. The wire is filled and emptied 1 billion ($10^9$) times each second.

**Step 1: energy stored per fill.** This is what the capacitor holds.

$$
\tfrac{1}{2} \times 2\times10^{-12} \times 0.8^2 = 0.64\times10^{-12}\text{ J}
$$

**Step 2: energy the supply spends per fill-and-empty cycle.** Use the full $CV^2$, because the supply pays for both halves. Emptying draws nothing extra from the supply.

$$
2\times10^{-12} \times 0.64 = 1.28\times10^{-12}\text{ J}
$$

**Step 3: turn energy per event into watts.** Multiply joules per cycle by cycles per second.

$$
1.28\times10^{-12} \times 10^9 = 1.28\times10^{-3}\text{ W} = 1.28\text{ mW}
$$

**Step 4: scale up.** 10,000 such wires, all switching at that rate, make 12.8 W of heat.

The general rule, with $f$ as the number of fill-and-empty cycles per second:

$$
P = C V^2 f
$$

#### Faded example: connecting two pieces of a processor

A **chiplet** is a small chip that sits with others inside one protective casing (a **package**), where they work together as one larger chip. A design team compares two ways to connect two pieces, using simplified, illustrative values:

| Connection | $C$ per wire | Voltage | Cycles per second | Wires |
| --- | --- | --- | --- | --- |
| A: separate packages on a circuit board | 5 pF | 1 V | 2 billion | 1,000 |
| B: chiplets in one package | 0.5 pF | 1 V | 2 billion | 1,000 |

Connection A is done for you: each cycle costs $CV^2 = 5$ pJ (picojoules). One wire uses $5\times10^{-12} \times 2\times10^9 = 0.01$ W, so 1,000 wires use **10 W**.

> [!question] Your turn  
> Find the total power for connection B. Then say what causes the difference, and name one thing this calculation does **not** tell you about choosing chiplets.

> [!check]- Answer & Why  
> Each cycle costs $0.5$ pJ. One wire uses $0.5\times10^{-12} \times 2\times10^9 = 0.001$ W, so 1,000 wires use **1 W**.
>
> **Why:** the shorter connection has one tenth the capacitance, so each cycle moves one tenth the charge at the same voltage.
>
> **Not covered:** how hard the package is to assemble, whether its connections are reliable, how to get heat out of chips packed closely together, or the energy used by the sending and receiving circuits. A lower wire energy is one side of the trade-off, not the whole decision.

#### Misconception repair

**"Energy and power are the same thing."** Energy is a total amount, and power is a rate. The flash beats the shower heater on power and loses enormously on energy. A battery's size limits how much energy you have, while cooling must keep up with power.

**"Charging a capacitor costs only what ends up stored."** The supply pushes all the charge at full voltage, so it spends $CV^2$. Only $\tfrac{1}{2}CV^2$ is stored. A better wire will not rescue the other half in this setup: less resistance means a larger current for a shorter time, with the same total heat.

**Boundary:** this half is not a law for every possible charging method. Raising the supply voltage gradually or in several steps, or using a suitable converting circuit, can waste less.

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> A colleague says, "We will use a much lower-resistance wire, so almost all the supply's energy will end up in the capacitor." The supply is fixed-voltage and starts connected to an empty capacitor. Explain what is wrong.

> [!check]- Answer & Why  
> The supply spends $Q \times V$ because every coulomb leaves at full voltage. The capacitor's voltage climbs steadily with charge, so the average coulomb is stored at $V/2$, giving $\tfrac{1}{2}QV$. The difference must go somewhere, and in this circuit model it becomes heat in the filling path.
>
> **Why resistance does not matter to the total:** it sets how quickly the filling happens, not the starting voltage, ending voltage or amount of charge. Those three fix the energy split.

> [!question] Test a roadmap claim  
> A pitch says: "Our chip generation goes from '3 nm' to '2 nm', so chip power drops by a third." The data sheet shows capacitance per switch down 15%, supply voltage unchanged, and switching cycles per second up 30%. The number of circuits switching stays the same. What happens to energy per cycle and to power?

> [!check]- Answer & Why  
> Energy per cycle, $CV^2$, becomes $0.85$ times the old value: **down 15%**.
>
> Power, $CV^2 f$, becomes $0.85 \times 1.30 = 1.105$ times the old value: **up about 11%**.
>
> **Why the pitch fails:** it treats the nanometer label as if power scaled with it. Today's "nm" generation names are not direct measurements of one feature on the chip, and power depends on capacitance, voltage, how often circuits switch and how many do. Each action got cheaper, but actions happen enough faster that total heat rises. This calculation covers switching power only, not current that leaks while circuits sit idle.

### Retention Anchors

**Core primitives**

- Capacitance: $C = Q/V$, the charge moved per volt.
- Energy is a total (joules). Power is a rate (watts, or joules per second).
- Resistive heating: $P = V \times I = I^2R$.

**Causal edges**

- Voltage rises steadily as charge arrives → average is $V/2$ → stored energy is $\tfrac{1}{2}CV^2$.
- Supply pushes all charge at $V$ → spends $CV^2$ → the other half heats the path.
- Energy per cycle × cycles per second → power ($CV^2f$ per switching wire).

**Boundary conditions**

- The half-and-half split assumes a fixed-voltage supply, an empty capacitor, a resistive path, constant capacitance and enough time to fill.
- $CV^2f$ assumes a full fill and empty in every cycle. Circuits that switch less often use less.
- A generation label such as "2 nm" does not by itself tell you $C$, $V$, $f$ or power.

## Waves that add and cancel

## Waves that add and cancel

### Advance Organizer

You are building a toolkit for judging chip and factory proposals. This unit adds waves, which matter in two places you will meet later:

- **Printing chips.** Light carries a pattern from a stencil onto the chip, and light is a wave, so it spreads and overlaps.
- **Measuring position.** Some precision machines track movement by watching two light waves add and cancel.

Two refreshers:

- **From millimeters to nanometers:** $1\ \text{µm} = 1000\ \text{nm}$, and $1\ \text{nm} = 10^{-9}\ \text{m}$.
- **Reading curves without calculus:** read the axes first, then the trend, then the slope (how much the curve changes per step).

The one skill to take away: **predict whether two waves reinforce or cancel from how much farther one traveled, counted in wave-lengths.**

> [!question] Entry Prediction  
> **A.** Two fingers tap a pan of water at exactly the same moments, making ripples whose crests (high points) are 4 cm apart. A spot P is 20 cm from one finger and 26 cm from the other. Compared with using one finger, does the water at P move more, less, or about the same?
>
> **B.** You shine a laser pointer through a slit and keep narrowing the slit. Does the bright patch on a far wall keep getting narrower?
>
> Commit to both answers before reading on.

> [!check]- Answer & Why  
> **A. Much less, nearly still.** One ripple travels 6 cm farther, which is one and a half crest spacings. Its crest arrives just as the other ripple's trough (low point) arrives.
>
> **B. Only at first.** Once the slit is narrow enough, the patch gets *wider* as you narrow further. Both results are explained below.

---

### Intuition to Formalism

#### Step 1: The concrete scene

Watch a cork floating on water. One ripple pushes it up, then down, then up. With two ripples arriving, the cork gets both pushes at once:

| Ripple 1 pushes | Ripple 2 pushes | Cork does |
| --- | --- | --- |
| up 1 mm | up 1 mm | rises 2 mm |
| up 1 mm | down 1 mm | stays put |
| down 1 mm | down 1 mm | drops 2 mm |

The rule is plain addition, with up counted as positive and down as negative. To use it at every moment, we need a way to describe the up-and-down shape.

#### Step 2: Sine, a ratio from a triangle

Picture a straight ramp. It is 10 m long *measured along the slope* and rises 5 m. It meets the ground at an angle of 30 degrees (30°), where a square corner is 90°.

The **sine** of an angle in a right triangle (one with a square corner) is:

$$
\sin(\text{angle}) = \frac{\text{side facing the angle}}{\text{longest side}}
$$

For the ramp, $\sin 30^\circ = 5/10 = 0.5$. A ramp twice as long at the same angle rises twice as high, so the ratio stays 0.5. Sine depends on the angle, not on the size of the triangle.

To go past 90°, picture a dot going around a wheel. Its sine is **its height above the center divided by the wheel's radius**. Below the center, the height counts as negative.

| Angle | 0° | 30° | 90° | 150° | 180° | 270° | 360° |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Sine | 0 | 0.5 | 1 | 0.5 | 0 | −1 | 0 |

The values rise, fall, go negative and return, then repeat. That is the shape of a smooth wave. On your calculator, set degree mode (often shown as DEG) and check that $\sin 30$ gives 0.5.

#### Step 3: Wavelength and phase

<svg viewBox="0 0 500 220" width="100%" role="img" aria-label="A smooth wave showing two full cycles, with one wavelength marked from crest to crest and phase angles marked below">  
 <title>Wavelength and phase (svg_diagram)</title>  
 <line x1="50" y1="100" x2="460" y2="100" stroke="currentColor" stroke-width="1" stroke-dasharray="4 4" />  
 <path d="M50 100 C86.4 20 113.6 20 150 100 C186.4 180 213.6 180 250 100 C286.4 20 313.6 20 350 100 C386.4 180 413.6 180 450 100" fill="none" stroke="currentColor" stroke-width="2.5" />  
 <line x1="100" y1="25" x2="300" y2="25" stroke="`#d9480f`" stroke-width="2" />  
 <line x1="100" y1="18" x2="100" y2="40" stroke="`#d9480f`" stroke-width="2" />  
 <line x1="300" y1="18" x2="300" y2="40" stroke="`#d9480f`" stroke-width="2" />  
 <text x="200" y="18" text-anchor="middle" font-size="13" fill="currentColor">one wavelength λ</text>  
 <text x="100" y="55" text-anchor="middle" font-size="12" fill="currentColor">crest</text>  
 <text x="200" y="154" text-anchor="middle" font-size="12" fill="currentColor">trough</text>  
 <g font-size="12" fill="currentColor" text-anchor="middle">  
 <text x="50" y="192">0°</text><text x="100" y="192">90°</text><text x="150" y="192">180°</text><text x="200" y="192">270°</text><text x="250" y="192">360°</text>  
 </g>  
 <text x="250" y="212" text-anchor="middle" font-size="12" fill="currentColor">distance along the wave → (phase of first cycle shown)</text>  
</svg>

- **Wavelength**, written λ (the Greek letter lambda), is the distance after which the shape repeats, for example crest to next crest.
- **Phase** is *where in its cycle* a wave is, written as an angle. 0° is the start going up, 90° is a crest, 270° is a trough.

One wavelength of travel equals 360° of phase. So half a wavelength is 180°, and it turns a crest into a trough.

#### Step 4: Add two waves

Take two waves of equal **peak height** 1 (the most each rises above the middle). Wave B lags behind wave A. Add them moment by moment:

| Phase of A | 0° | 45° | 90° | 135° | 180° | Biggest size of sum |
| --- | --- | --- | --- | --- | --- | --- |
| A alone | 0 | 0.71 | 1 | 0.71 | 0 | 1 |
| A + B, in step | 0 | 1.41 | 2 | 1.41 | 0 | **2** |
| A + B, B lags ¼ wavelength | −1 | 0 | 1 | 1.41 | 1 | **1.41** |
| A + B, B lags ½ wavelength | 0 | 0 | 0 | 0 | 0 | **0** |

The second half of the cycle repeats these sizes with the signs flipped.

#### Step 5: The invariant rule

Let Δ (the Greek letter delta, here "difference") be the extra distance one wave traveled. Count it in wavelengths:

$$
N = \frac{\Delta}{\lambda}
$$

- $N = 0, 1, 2, 3, \dots$: **constructive interference**. Crests meet crests and the waves reinforce.
- $N = 0.5, 1.5, 2.5, \dots$: **destructive interference**. Crests meet troughs and the waves cancel.
- Anything between gives a partial result.

"Interference" is the name for this adding of overlapping waves. It does not mean something is jamming something else.

The rule as written needs three things:

1. Both waves have the **same wavelength**.
2. They **start in step** (same phase at the source) and stay that way.
3. For *complete* cancellation, they arrive with **equal peak height**. In the pan, ripples shrink as they travel, so P is nearly still rather than perfectly still.

```mermaid
flowchart TD
    A["Two waves, same wavelength, steady timing"] --> B["Find extra distance Δ"]
    B --> C["Compute N = Δ ÷ λ"]
    C --> D["Add any head start at the source, in cycles"]
    D --> E{"Leftover fraction of a cycle?"}
    E -->|"0"| F["Crest meets crest: reinforce"]
    E -->|"0.5"| G["Crest meets trough: cancel"]
    E -->|"Other"| H["Partial result"]
```

---

### Where the sine earns its place: two openings

Send one laser wave onto a barrier with two narrow openings a distance $d$ apart. Each opening acts as a new source, and the two start in step. Look at a direction tilted by angle θ (theta) from straight ahead, toward a screen very far away compared with $d$. The two paths are then almost parallel.

<svg viewBox="0 0 470 265" width="100%" role="img" aria-label="Two openings separated by d send parallel paths at angle theta; a right triangle shows the lower path is longer by d times sine theta">  
 <title>Extra distance from two openings (svg_diagram)</title>  
 <line x1="120" y1="20" x2="120" y2="70" stroke="currentColor" stroke-width="6" />  
 <line x1="120" y1="90" x2="120" y2="210" stroke="currentColor" stroke-width="6" />  
 <line x1="120" y1="230" x2="120" y2="260" stroke="currentColor" stroke-width="6" />  
 <line x1="120" y1="80" x2="250" y2="5" stroke="currentColor" stroke-width="2" />  
 <line x1="120" y1="220" x2="310" y2="110" stroke="currentColor" stroke-width="2" />  
 <line x1="120" y1="80" x2="180.6" y2="185" stroke="currentColor" stroke-width="1.5" stroke-dasharray="5 4" />  
 <line x1="120" y1="220" x2="180.6" y2="185" stroke="`#d9480f`" stroke-width="5" />  
 <polyline points="171.9,190 166.9,181.3 175.6,176.3" fill="none" stroke="currentColor" stroke-width="1.2" />  
 <line x1="120" y1="220" x2="230" y2="220" stroke="currentColor" stroke-width="1" stroke-dasharray="3 3" />  
 <path d="M120 115 A35 35 0 0 0 137.5 110.3" fill="none" stroke="currentColor" />  
 <path d="M155 220 A35 35 0 0 0 150.3 202.5" fill="none" stroke="currentColor" />  
 <g font-size="14" fill="currentColor">  
 <text x="126" y="133">θ</text>  
 <text x="162" y="214">θ</text>  
 <text x="96" y="155">d</text>  
 <text x="60" y="84">top</text>  
 <text x="42" y="224">bottom</text>  
 <text x="240" y="205">thick side = extra distance</text>  
 <text x="240" y="224">Δ = d × sin θ</text>  
 <text x="300" y="100">to far screen</text>  
 </g>  
</svg>

Drop a line from the top opening that meets the bottom path at a square corner. In that small triangle, $d$ is the longest side and the extra distance faces angle θ. From the sine definition:

$$
\sin\theta = \frac{\Delta}{d} \quad\Rightarrow\quad \Delta = d \sin\theta
$$

#### Worked example

**Given:** $\lambda = 500$ nm and $d = 2000$ nm. Is the direction $\theta = 30^\circ$ bright or dark?

1. **Find the extra distance**, because only the *difference* in travel changes the relative phase. $\Delta = 2000 \times \sin 30^\circ = 1000$ nm.
2. **Count it in wavelengths**, because 1000 nm means nothing until compared with the repeat length. $N = 1000/500 = 2$.
3. **Read the leftover.** A whole number means crest meets crest, so this direction is **bright**.

For a direction with $\sin\theta = 0.125$ (about 7°), $\Delta = 250$ nm and $N = 0.5$, so it is **dark**. Sweeping across the screen therefore gives alternating bright and dark stripes.

#### Faded example

> [!question] Your turn  
> $\lambda = 600$ nm, $d = 3000$ nm, $\theta = 30^\circ$.
>
> 1. $\Delta = 3000 \times \sin 30^\circ =$ ____
> 2. $N =$ ____
> 3. Bright or dark, and why?

> [!check]- Answer & Why  
> $\Delta = 1500$ nm and $N = 2.5$. The leftover half cycle puts a crest on a trough, so the direction is **dark**. The 2 whole cycles make no difference because the wave shape repeats after each one.

---

### First-Principles Mechanism & Misconceptions

#### Why waves can cancel

A wave is a disturbance that goes above *and below* an undisturbed level. Where two overlap, the disturbances add, signs included. In water that is height. In sound it is air pressure above and below normal. In light it is an electric push that alternates in direction.

#### Misconception 1: "Adding two waves always makes a bigger wave"

> [!question] Predict  
> Two equal waves in step at the source arrive with $N = 0.4$. Is the combined wave bigger or smaller than **one** wave alone?

> [!check]- Answer & Why  
> **Smaller**, about 0.6 of one wave. $N = 0.4$ is close to the cancelling value 0.5, so the two mostly push in opposite directions.

**Refute it with the curve.**

<svg viewBox="0 0 500 230" width="100%" role="img" aria-label="Combined peak height against extra distance in wavelengths: 2 at whole numbers, 0 at half numbers, with a reference line at one wave alone">  
 <title>Combined peak height versus N (svg_diagram)</title>  
 <line x1="60" y1="180" x2="470" y2="180" stroke="currentColor" />  
 <line x1="60" y1="30" x2="60" y2="180" stroke="currentColor" />  
 <line x1="60" y1="110" x2="460" y2="110" stroke="currentColor" stroke-dasharray="4 4" />  
 <polyline points="60,40 85,50.6 110,81 135,126.4 160,180 185,126.4 210,81 235,50.6 260,40 285,50.6 310,81 335,126.4 360,180 385,126.4 410,81 435,50.6 460,40" fill="none" stroke="`#d9480f`" stroke-width="2.5" />  
 <g font-size="12" fill="currentColor" text-anchor="middle">  
 <text x="60" y="196">0</text><text x="160" y="196">0.5</text><text x="260" y="196">1</text><text x="360" y="196">1.5</text><text x="460" y="196">2</text>  
 <text x="48" y="184">0</text><text x="48" y="114">1</text><text x="48" y="44">2</text>  
 <text x="260" y="218">N = extra distance ÷ wavelength</text>  
 </g>  
 <text x="66" y="22" font-size="12" fill="currentColor">combined peak height (dashed line = one wave alone)</text>  
</svg>

The curve drops below the dashed line for part of every cycle. At $N = 1/3$ the sum is exactly as big as one wave, and between $1/3$ and $2/3$ it is smaller.

**Repair:** waves do not pile up like sand. They add like positive and negative numbers.

**Where does the energy go?** For a given kind of wave, the power it delivers grows with the *square* of peak height. A bright stripe from two equal openings is therefore 4 times as bright as one opening alone at that spot, and a dark stripe gets 0. Averaged over the stripes it is 2 times, so the light is redistributed, not destroyed.

#### Misconception 2: "Light casts a sharp shadow through a gap of any size"

> [!question] Predict  
> A red laser ($\lambda = 650$ nm) passes through a gap 1300 nm wide. Does the light continue as a 1300 nm-wide beam?

> [!check]- Answer & Why  
> **No.** It fans out widely. Its main bright fan reaches about 30° to each side of straight ahead.

**Why it spreads.** A useful and well-tested model treats every point across the gap as a tiny source, all in step. Now split a gap of width $w$ into a top half and a bottom half:

1. Pair the top point of the top half with the top point of the bottom half. They are $w/2$ apart.
2. In direction θ, their extra distance is $(w/2)\sin\theta$.
3. If that equals $\lambda/2$, the pair cancels.
4. Every other matching pair is also $w/2$ apart, so **all** pairs cancel together.

This gives the first dark direction on each side of the bright center:

$$
\frac{w}{2}\sin\theta = \frac{\lambda}{2} \quad\Rightarrow\quad \sin\theta = \frac{\lambda}{w}
$$

Note that the two *edges* of the gap differ by a whole wavelength here, yet the result is dark. The whole-number rule is for **two** sources. A wide gap is many sources, so you must pair them up.

To get θ from its sine, use the calculator's $\sin^{-1}$ key, which runs sine backwards.

| Gap width $w$ (red light, 650 nm) | $\lambda/w$ | First dark direction θ |
| --- | --- | --- |
| 65,000 nm (65 µm) | 0.01 | about 0.6° |
| 6500 nm | 0.1 | about 6° |
| 1300 nm | 0.5 | 30° |
| 650 nm | 1 | 90° (spreads over the whole far side) |

Even the 65 µm gap spreads: on a wall 1 m away, the central patch is about 2 cm wide, roughly 300 times the gap.

**Repair:** compare the gap with the wavelength. A gap far wider than λ gives a *nearly* sharp beam over short distances. A gap near λ in size spreads the wave strongly. This is why you can hear someone around a doorway but not see them: many speech sounds have wavelengths comparable to the doorway, while the doorway is over a million light wavelengths wide.

The result $\sin\theta = \lambda/w$ assumes a single wavelength, a straight-on wave and a screen far away compared with $w$. For gaps narrower than λ, there is no dark direction, and this simple picture says little about how much light gets through.

#### A caution about "nanometer" chip names

Chip printing uses ultraviolet light (wavelengths shorter than visible light), such as 193 nm, and extreme ultraviolet at 13.5 nm. Spreading is one reason shorter wavelengths help draw finer patterns.

But a product generation called "3 nm" is a **name**, not a ruler measurement of one part of the chip. Do not put it into $\lambda/w$, and do not treat a smaller label as proof of a proportionally faster or cheaper chip.

---

### Contrasting Cases

| Case | What sets the phase difference | Result | Lesson |
| --- | --- | --- | --- |
| Two-finger ripples | Unequal path lengths | Fixed still lines and lively lines | Position decides reinforce or cancel |
| Noise-cancelling headphones | Electronics make an opposite wave, equivalent to half a cycle shift | Steady hum gets much quieter | A shift can be built in at the source |
| Laser position sensor | A moving mirror changes one path | Brightness cycles as the machine moves | Tiny movements become countable |
| **Non-example:** two desk lamps | Timing jumps randomly, far faster than the eye follows | Brightness adds, with no stripes | Overlap alone does not give a steady pattern |

#### Case study: the factory sensor that was precisely wrong

A laser beam is split in two. One part bounces off a fixed mirror and the other off a mirror on a moving machine table, then they are recombined. Moving the table by $x$ changes the **round trip** by $2x$. So one full bright → dark → bright cycle means $2x = \lambda$, or $x = \lambda/2$.

With a 633 nm laser, each cycle is about 316 nm of movement.

The controlling software multiplies the number of cycles by the wavelength it *assumes*. But the wavelength in air depends on the air. Warming by 1 °C stretches it by about one part in a million. Over 300 mm of travel, that is about 300 nm of error, nearly one full cycle.

A detailed computer copy of the machine (often sold as a "digital twin") that keeps the old wavelength will report the wrong position very consistently. The repair is physical knowledge: measure the air's temperature and pressure and correct λ, or control the air.

---

### Exit Check (Unassisted Production)

Answer from memory before opening each answer.

> [!question] 1. Mechanism recall  
> Explain to a friend how light plus light can give darkness. Name the three things needed for complete, steady cancellation using the path-difference rule.

> [!check]- Answer & Why  
> A wave swings both ways around an undisturbed level, and overlapping swings add with their signs. Equal and opposite swings sum to zero at every moment.
>
> You need the same wavelength, a steady timing relationship (in step at the source for the rule as written) and equal peak heights. The extra distance must be 0.5, 1.5, 2.5, … wavelengths.

> [!question] 2. Discrimination  
> $\lambda = 500$ nm and all waves have equal peak height. Classify each:  
> (a) in step, $\Delta = 1500$ nm  
> (b) in step, $\Delta = 1750$ nm  
> (c) in step, $\Delta = 2125$ nm  
> (d) sources **half a cycle out of step**, $\Delta = 1000$ nm

> [!check]- Answer & Why
>
> - (a) $N = 3$: reinforce, since whole cycles keep crest on crest.
> - (b) $N = 3.5$: cancel, since the leftover half cycle puts crest on trough.
> - (c) $N = 4.25$: partial, 1.41 times one wave, like the quarter-wavelength row.
> - (d) $N = 2$ plus a 0.5 head start: cancel. Path difference is only part of the phase difference.

> [!question] 3. Transfer: the printing pitch  
> A presenter says: "We use 193 nm light, so a 386 nm opening in our stencil casts an exact 386 nm copy on a surface far behind it, with no lenses needed." Evaluate this.

> [!check]- Answer & Why  
> It is false. $\sin\theta = 193/386 = 0.5$, so the first dark direction is at 30° on each side. The light fans out, and the patch grows wider with distance. A short wavelength reduces spreading only *relative to the opening size*, and here the opening is just two wavelengths wide. Real printing tools need carefully designed optics to form an image.

> [!question] 4. Transfer: the position sensor  
> The 633 nm sensor counts 1000 full brightness cycles. How far did the mirror move? What would you check before trusting the last few hundred nanometers?

> [!check]- Answer & Why  
> $1000 \times 316.5\ \text{nm} = 316{,}500\ \text{nm}$, about 0.317 mm. Dividing λ by 2 accounts for the beam traveling there **and** back.
>
> Check that the assumed wavelength matches the actual air temperature and pressure, and that vibration of the "fixed" mirror is not being counted as table movement. The sensor only knows the *difference* between the two paths.

> [!question] 5. Spiral link: reading a curve  
> A light detector reads brightness, not peak height. For two equal waves (one wave alone = 1):
>
| $N$ | 0 | 0.125 | 0.25 | 0.375 | 0.5 |
| --- | --- | --- | --- | --- | --- |
| Brightness | 4 | 3.41 | 2 | 0.59 | 0 |
>
> Where does a tiny change in $N$ show up most clearly, and where is it hardest to see?

> [!check]- Answer & Why  
> It is clearest around $N = 0.25$, where the slope is steepest: each 0.125 step changes brightness by about 1.41. It is hardest near 0 and 0.5, where the curve flattens and a step changes it by only about 0.59 (and even less for smaller steps right at the peak or bottom).
>
> So a sensor working halfway between bright and dark responds best to small movements. Near a flat part, the same electrical noise can hide a larger movement.

---

### Retention Anchors

**Primitives**

- **Sine:** side facing the angle ÷ longest side (extended past 90° with the wheel).
- **Wavelength λ:** distance after which the wave repeats.
- **Phase:** position within the cycle, where 360° is one wavelength.
- **Constructive / destructive:** overlapping waves reinforce or cancel.

**Causal edges**

- Extra distance ÷ λ → phase difference → reinforce, cancel or partial.
- Two openings: $\Delta = d\sin\theta$ → stripes.
- One gap: first dark at $\sin\theta = \lambda/w$ → narrower gap, wider spread.
- Mirror moves $\lambda/2$ → one brightness cycle.
- Wrong assumed λ → wrong reported position.

**Refuted**

- "Two waves always make a bigger wave." Heights add with signs.
- "Gaps always cast sharp shadows." Compare gap width with wavelength.

## One-time costs, per-unit costs and break-even

## One-time costs, per-unit costs and break-even

### Advance Organizer

A factory is offered a robot that drives screws into circuit boards. Each board costs far less to do by robot than by hand. Should the factory buy it? You can't tell until you know **how many boards** it will make.

**Goal:** split costs into two kinds, derive the volume at which two options cost the same, and predict which is cheaper below and above it.

**Refresher (ch00.it03):** on a graph, a straight line starts at its value at zero and climbs by its slope at each step, and you can rearrange an equation to find where two lines meet.

**Use this procedure when** you are choosing between two ways of making or doing the same thing, and one costs more up front but less each time.

Three terms carry the unit:

| Term | Plain meaning | Example |
| --- | --- | --- |
| **One-time (fixed) cost**, $F$ | Paid once, however many you make | Buying the robot |
| **Per-unit (variable) cost**, $v$ | Paid again for every item | Electricity used on each board |
| **Break-even volume**, $n^*$ | The number of items at which two options cost the same in total | The tipping point |

**Volume** means the total number of items that the one-time cost will serve.

> [!question] Entry Prediction  
> By hand: $2,000 one-time, then $1.50 per board.  
> By robot: $62,000 one-time, then $0.30 per board.
>
> The robot is five times cheaper per board. For an order of **10,000 boards**, which is cheaper in total? Guess before calculating.

> [!check]- Answer & Why  
> **By hand**, by a wide margin.
>
> - Hand: $2{,}000 + 1.50 \times 10{,}000 =$ $17,000
> - Robot: $62{,}000 + 0.30 \times 10{,}000 =$ $65,000
>
> The robot saves $1.20 per board, which is only $12,000 over this order. That doesn't recover its extra $60,000 one-time cost.

### Conceptual Why + Worked Example

#### Why it works

The expensive-up-front option starts **behind**. Every item it makes wins back a little of that gap. Break-even is the moment the gap is fully repaid.

#### Step 1: Sort every cost

Ask of each cost: **"If I make one more board, does this bill grow?"** No means one-time. Yes means per-unit.

| Cost | By hand | By robot |
| --- | --- | --- |
| Equipment (bench and tools, or robot arm) | $500 one-time | $45,000 one-time |
| Custom holder that keeps the board in place | none | $5,000 one-time |
| Training or programming | $1,500 one-time | $12,000 one-time |
| Labor, or supervision and upkeep | $1.48 per board | $0.25 per board |
| Tool wear and electricity | $0.02 per board | $0.05 per board |
| **Totals** | $F =$ $2,000, $v =$ $1.50 | $F =$ $62,000, $v =$ $0.30 |

The screws are left out because both options use the same ones, so they add equally to both sides and cannot change the winner. We treat upkeep as a steady amount per board to keep the model simple.

#### Step 2: Write each total

$$
\text{Total} = F + v \times n
$$

- Hand: $2{,}000 + 1.50n$
- Robot: $62{,}000 + 0.30n$

*Why:* $F$ is where the line starts, and $v$ is its slope.

#### Step 3: Set them equal and solve

$$
2{,}000 + 1.50n = 62{,}000 + 0.30n
$$

$$
1.20n = 60{,}000 \quad\Rightarrow\quad n^* = 50{,}000 \text{ boards}
$$

*Why set them equal:* break-even is defined as the volume where neither option is ahead. In general:

$$
n^* = \frac{F_{\text{robot}} - F_{\text{hand}}}{v_{\text{hand}} - v_{\text{robot}}} = \frac{\text{extra one-time cost}}{\text{saving per unit}}
$$

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 405" width="100%" role="img" aria-label="Total cost against number of boards. The hand line starts low and climbs steeply. The robot line starts high and climbs gently. They cross at 50,000 boards and 77,000 dollars.">  
<title>Total cost against volume (svg_diagram)</title>  
<g font-family="sans-serif" font-size="12" fill="currentColor">  
<text x="340" y="18" text-anchor="middle" font-size="14">Total cost against volume (svg_diagram)</text>  
<path d="M80 30 V350 H600" fill="none" stroke="currentColor" stroke-width="1.5" />  
<path d="M75 270 H80 M75 190 H80 M75 110 H80 M75 30 H80 M210 350 V355 M340 350 V355 M470 350 V355 M600 350 V355" stroke="currentColor" />  
<g text-anchor="end"><text x="72" y="354">0</text><text x="72" y="274">40</text><text x="72" y="194">80</text><text x="72" y="114">120</text><text x="72" y="34">160</text></g>  
<g text-anchor="middle"><text x="80" y="370">0</text><text x="210" y="370">25,000</text><text x="340" y="370">50,000</text><text x="470" y="370">75,000</text><text x="600" y="370">100,000</text><text x="340" y="394">Boards made (n)</text><text x="210" y="338">Below 50,000: hand wins</text><text x="470" y="338">Above 50,000: robot wins</text></g>  
<text transform="translate(24 190) rotate(-90)" text-anchor="middle">Total cost (thousand USD)</text>  
<line x1="80" y1="346" x2="600" y2="46" stroke="`#2f80d0`" stroke-width="3" />  
<line x1="80" y1="226" x2="600" y2="166" stroke="`#d9701f`" stroke-width="3" stroke-dasharray="9 5" />  
<line x1="340" y1="196" x2="340" y2="350" stroke="currentColor" stroke-dasharray="3 4" />  
<circle cx="340" cy="196" r="5" fill="currentColor" />  
<text x="475" y="72" text-anchor="end">Hand (solid)</text>  
<text x="598" y="153" text-anchor="end">Robot (dashed)</text>  
<text x="352" y="220">Break-even: 50,000</text>  
</g>  
</svg>

#### Step 4: Test both sides and watch the all-in cost

The **all-in cost per board** is the total divided by the number of boards. It spreads the one-time cost across everything made.

| Boards | Hand, all-in per board | Robot, all-in per board | Cheaper |
| --- | --- | --- | --- |
| 1,000 | $3.50 | $62.30 | Hand |
| 10,000 | $1.70 | $6.50 | Hand |
| 50,000 | $1.54 | $1.54 | Tie |
| 100,000 | $1.52 | $0.92 | Robot |
| 1,000,000 | about $1.50 | about $0.36 | Robot |

This table breaks two tempting beliefs:

- **"Each unit costs the same at any volume."** False. The per-unit cost $v$ stays fixed in this model, but the all-in cost $F/n + v$ falls as volume grows. The robot's goes from $62.30 to about $0.36.
- **"The lowest per-unit cost is always cheapest."** False. The robot has the lower $v$ at every volume, yet loses below 50,000 boards.

#### The whole procedure (structural diagram)

```mermaid
flowchart TD
    A["List every cost for both options"] --> B["Sort into one-time F and per-unit v"]
    B --> C{"Does one option have higher F but lower v?"}
    C -->|No| D["No trade-off: one option is never worse, or they are identical"]
    C -->|Yes| E["Break-even = extra F / saving per unit"]
    E --> F{"Where is the expected volume?"}
    F -->|Below break-even| G["Choose the lower one-time cost"]
    F -->|Above break-even| H["Choose the lower per-unit cost"]
    F -->|Close to it| I["Cost barely decides: examine risk and flexibility"]
```

### Faded Example

A company needs a chip for a new gadget. These numbers are invented for practice.

- **Ready-made programmable chip:** $200,000 one-time (design work), $40 per unit.
- **Custom chip, designed from scratch:** $5,000,000 one-time, $8 per unit.

> [!question] Fill the gaps
>
> 1. Totals: ready-made $= 200{,}000 + 40n$; custom $=$ **____**
> 2. Extra one-time cost of custom $=$ **____**; saving per unit $=$ **____**
> 3. $n^* =$ **____**
> 4. At 40,000 units, choose **____**. At 500,000 units, choose **____**. Show both totals.

> [!check]- Answer & Why
>
> 1. $5{,}000{,}000 + 8n$. The design bill is paid once, and $8 repeats with each chip.
> 2. $4,800,000 and $32. These are the gap to repay and the amount each unit repays.
> 3. $4{,}800{,}000 / 32 = 150{,}000$ units. Check: both totals equal $6,200,000.
> 4. At 40,000, **ready-made**: $1.8 million against $5.32 million. At 500,000, **custom**: $9 million against $20.2 million. The winner flips because the lines cross between these volumes.

### Boundary Conditions & Failure Modes

The formula assumes two straight lines: one-time costs paid once, and per-unit costs that never change. Check these cases before trusting it.

#### No useful crossing

If one option has both a lower $F$ and a lower $v$, it wins at every volume, and the formula gives a negative number. If the two values of $v$ are equal, the lines are parallel, so just pick the lower $F$.

#### Capacity steps

Suppose one robot can handle only 80,000 boards, and a second arm and holder add $50,000. At 90,000 boards:

- Hand: $2{,}000 + 135{,}000 =$ $137,000
- Robot: $112{,}000 + 27{,}000 =$ $139,000

Hand wins **again**, even though 90,000 is above the first break-even. The robot line has a jump in it. It regains the lead at about 91,700 boards.

#### Redesigns and lost flexibility

If the board's design changes once, the robot needs a new holder and new programming ($17,000), while people need retraining ($1,500). Break-even moves from 50,000 to about **62,900** boards:

$$
\frac{79{,}000 - 3{,}500}{1.20} \approx 62{,}900
$$

So full automation does not always beat keeping people in the process. In April 2018, while Tesla was struggling to raise Model 3 output, chief executive Elon Musk publicly called the company's excessive automation a mistake. A break-even sum takes for granted that the automated line works as planned and can cope with change. Test both assumptions.

#### A smaller chip label is not automatically cheaper

A chip-making process is often named with a nanometer (nm) label. On recent processes this is mainly a generation name, not a measurement of one particular feature, and speed and cost do not improve in proportion to it.

Invented example: an older process costs $2 million one-time and $5 per chip. A newer, smaller-label one costs $20 million and $4. Break-even is **18 million chips**. At 1 million chips, the older process costs $7 million and the newer one $24 million.

#### Other traps

- **Changing per-unit cost:** bulk discounts, faster workers or rejected items bend or shift the lines.
- **Uncertain volume:** calculate at both the low and high forecasts. If the winner changes, the forecast is driving the decision.
- **Money already spent:** if a one-time cost is paid and cannot be recovered, leave it out of a new comparison.
- **Timing:** this simple model ignores interest and the advantage of paying later.

### Exit Check (Unassisted Problem & Transfer)

Try both without looking back.

> [!question] 1. Unassisted problem  
> Testing boards by hand costs $3,000 one-time and $2.00 per board. An automated tester costs $93,000 one-time and $0.50 per board. You expect 45,000 boards.
>
> Derive the break-even volume, say which option wins below and above it, and choose one.

> [!check]- Answer & Why
>
> $$
> 3{,}000 + 2.00n = 93{,}000 + 0.50n \;\Rightarrow\; 1.50n = 90{,}000 \;\Rightarrow\; n^* = 60{,}000
> $$
>
> Below 60,000, hand testing wins. Above it, the automated tester wins. At 45,000, **test by hand**: $93,000 against $115,500, a saving of $22,500. There are not enough boards to repay the tester's extra one-time cost.

> [!question] 2. Transfer  
> A product can use **chiplets** (several small chips joined inside one protective case) or one large custom chip. In this invented case:
>
> - Chiplets: $4 million one-time, $30 per unit
> - Large chip: $12 million one-time, $20 per unit
>
> A pitch says: "The large chip is one-third cheaper per unit, so choose it." Expected sales are 300,000. Do you agree? What if the forecast ranges from 300,000 to 1,200,000?

> [!check]- Answer & Why  
> **Disagree at 300,000.** Break-even is $8{,}000{,}000 / 10 = 800{,}000$ units. At 300,000, chiplets cost $13 million and the large chip $18 million.
>
> The per-unit claim is true but incomplete, because it leaves out the extra $8 million paid up front.
>
> **Across the wider range, the answer is not settled.** At 1,200,000, chiplets cost $40 million and the large chip $36 million. The range crosses break-even, so you need to know how likely high sales are, and how much it would hurt to guess wrong.
>
> These numbers do not show that chiplets are generally cheaper up front or dearer per unit. Each real case needs its own costs.

### Retention Anchors

**Decision triggers**

- "Cheaper per unit!" → Ask: **what is the one-time cost, and how many units?**
- "Automate it!" → Ask: **how often will the product change, and what is the capacity limit?**

**Invariants of the simple model**

- Total $= F + vn$
- All-in cost per unit $= F/n + v$
- Break-even $=$ extra one-time cost $\div$ saving per unit
- Below break-even, low $F$ wins. Above it, low $v$ wins. This applies when there is a real trade-off between the two.

**Error traps**

- Comparing only $v$
- Treating the all-in cost at one volume as true at every volume
- Forgetting that redesigns and extra machines add new one-time costs
- Using yearly volume when the equipment serves several years

**Next:** *A wafer full of dead chips* looks at what a **working** chip really costs, when some of what you pay to make cannot be sold.

## Chapter 0 Synthesis: Toolkit: Scale, Chance, Electricity, Waves and Cost

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Length units: mm, µm, nm"] --> B["Shrink both sides to fit n per old side: n × n as many squares"]
    C["Repeated factors multiply: f × f × f"] --> B
    C --> D["Chain of must-succeed steps: p to the power n"]

    E["Charge, voltage, current, resistance"] --> F["Capacitance: C = Q / V"]
    E --> G["Heating in a resistance: I² × R"]
    F --> H["Switching power per wire: C × V² × f"]
    B -->|"more parts on the same area"| I["Total heat to remove"]
    H --> I
    G --> I

    J["Waves add and cancel"] --> K["Narrower gap: light spreads more"]
    J --> L["Counting brightness cycles measures movement"]
    L --> M["Readings carry random scatter and consistent offset"]
    N["Averaging"] -->|"reduces scatter only"| M

    D --> O["Fraction of items that work"]
    P["All-in cost per unit: F / n + v"] --> Q["Preview: cost per working unit"]
    O --> Q

    R["Graphs: axes, slope, linear or log"] -.->|"check the trend"| I
    R -.->|"check the trend"| O
    R -.->|"check the trend"| Q
```

The thread running through the chapter is to **find what is being counted, find what multiplies, then check which assumption makes the multiplication valid.**

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when... | Use the second when... | What goes wrong if you mix them |
| --- | --- | --- | --- |
| Count grows by $n$ vs by $n \times n$ | Only one direction shrinks | Both directions shrink | You badly under-count or over-count what fits |
| Adding percentages vs multiplying factors | The percentages share the same starting base and add separate amounts | Each change acts on the previous result | Two 30% cuts appear to leave 40% instead of 49% |
| Linear axis vs log axis | Equal gaps mean equal **differences** | Equal gaps mean equal **ratios** | Repeated multiplying gets read as steady adding |
| Independent failures vs shared cause | One failure does not change the other chances | One problem can affect several steps or items | $p^n$ can give a misleading answer |
| Random scatter vs consistent offset | Readings jump above and below a centre | Readings lean the same way | You average many readings and stay wrong |
| Voltage vs current | You mean push **across** two points | You mean charge per second **through** a point | You may think current is used up or voltage flows |
| Fixed voltage vs fixed current | The source holds volts steady: more $R$ means **less** heating | The source holds amps steady: more $R$ means **more** heating | You predict the heat changing in the wrong direction |
| Energy vs power | You want the total spent (J) | You want the rate of spending (W) | A small cost per switch hides a large heat load |
| Per-unit cost vs all-in cost per unit | You need $v$, the extra cost of one more | You need $F/n + v$ at a stated volume | A costly machine looks cheap at any volume |

### Interleaved Practice Set

> [!question] 1. Smaller parts, cooler chip?  
> A square region 1 mm on each side is tiled with square switching blocks 100 nm on a side. A new design uses blocks 70 nm on a side and fills the same region. These are made-up measured lengths, not generation labels.
>
> a) How many old blocks fit?  
> b) By about what factor does the block count rise?  
> c) Each new block has 0.7 times the old capacitance, with the same voltage and switching rate. All blocks switch every cycle. What happens to total switching power?  
> d) What if voltage also falls to 0.8 times its old value?

> [!check]- Answer & Why  
> a) 1 mm = 1,000,000 nm, so 10,000 blocks fit per row. The total is $10{,}000 \times 10{,}000 = 100{,}000{,}000$.
>
> b) Both directions shrink, so the count rises by $1 / 0.7^2 \approx 2.04$.
>
> c) Total power factor $= 2.04 \times 0.7 \approx 1.43$. Each block uses less, but the region uses about **43% more**.
>
> d) Voltage is squared: $1.43 \times 0.8^2 \approx 0.91$. Total power is now about **9% lower**.
>
> **Why:** "Each part is more efficient" and "the chip runs cooler" are different claims. You need the number of parts too.

> [!question] 2. The very repeatable wrong position  
> A moving mirror gives one brightness cycle for every half wavelength it travels. The light's actual wavelength is 633 nm, but the software assumes 640 nm. The sensor counts 2,000 cycles.
>
> a) What distance is reported, and what is the true distance?  
> b) An engineer suggests averaging 100 repeated moves. Will this fix it?  
> c) If you plot error against true distance, what shape do you expect?

> [!check]- Answer & Why  
> a) Reported: $2{,}000 \times 320 = 640{,}000$ nm, or 640 µm. True: $2{,}000 \times 316.5 = 633{,}000$ nm, or 633 µm. The error is **7 µm**.
>
> b) No. Averaging can reduce random scatter, but every reading shares the same wrong wavelength. Correct the setting or check it against a trusted reference.
>
> c) A straight line starting at zero on linear axes. Each cycle adds the same 3.5 nm of error, so longer moves collect more of it.

> [!question] 3. Is the upgrade worth buying?  
> A product must pass 5 independent steps, each succeeding 98% of the time. An upgrade costing USD 60,000 once would make each step 99%. Every failed item loses USD 40. There are no repairs, other costs are unchanged, and you expect to start 20,000 items.

> [!check]- Answer & Why
>
> - Before: $0.98^5 \approx 0.9039$ work.
> - After: $0.99^5 \approx 0.9510$ work.
> - Extra working fraction: about 0.0471.
> - Expected saving per started item: $0.0471 \times 40 \approx$ USD 1.88.
> - Break-even: $60{,}000 / 1.88 \approx 31{,}900$ started items.
>
> At 20,000 items, the saving is only about USD 37,700, so the upgrade **does not pay back** in this model. It could if the equipment served later production too. If one shared cause drives the failures, recheck the chain calculation.

> [!question] 4. The warming connection  
> A source holds current at 2 A through a connection. Its measured resistance over four months is 0.05, 0.10, 0.20 and 0.40 Ω.
>
> a) What pattern is this, and what would it look like with a log resistance axis?  
> b) What is the heating power in the first and fourth months?  
> c) If the source instead held **voltage** fixed, would rising resistance increase the heating?

> [!check]- Answer & Why  
> a) Each month the value doubles. With evenly spaced months and a log resistance axis, it is a straight line. This does not promise that the doubling will continue.
>
> b) $P = I^2R$. First month: $4 \times 0.05 = 0.2$ W. Fourth month: $4 \times 0.40 = 1.6$ W, which is 8 times as much.
>
> c) No. Since $I = V/R$, power is $V \times I = V^2/R$. With fixed voltage, higher resistance lowers the current and the total heating in this single resistance.

### Novel Transfer Challenge

> [!question] The robot stacking pitch  
> A supplier offers a robot that builds stacks of thin chips. Each stack needs **8 bonds**, and one bad bond makes the whole stack unusable.
>
|  | Current method | Robot |
| --- | --- | --- |
| Success per bond | 98% | 99.5% |
| Material per started stack | USD 50 | USD 50 |
| Running cost per started stack | USD 6 | USD 2 |
| Extra one-time cost | none | USD 900,000 |
>
> The supplier says, "It saves USD 4 per stack, and its light-based height sensor is exact because it averages 1,000 readings."
>
> Assume independent bonds, no repairs and no resale value. **Cost per working stack = total spending ÷ number of working stacks.**
>
> a) What fraction of stacks works under each method?  
> b) Compare cost per working stack at 50,000 and at 200,000 started stacks.  
> c) What is wrong with the sensor claim?  
> d) What could make the 99.5% calculation misleading?

> [!check]- Answer & Why  
> **a) Working fraction**  
> Current: $0.98^8 \approx 0.851$. Robot: $0.995^8 \approx 0.961$.
>
> **b) Cost per working stack**
>
| Started stacks | Current method | Robot |
| --- | --- | --- |
| 50,000 | $56 / 0.851 \approx 65.8$ | $(18 + 52) / 0.961 \approx 72.9$ |
| 200,000 | $56 / 0.851 \approx 65.8$ | $(4.5 + 52) / 0.961 \approx 58.8$ |
>
> All values are in USD. The robot loses at the lower volume and wins at the higher one. Break-even is about **80,000 started stacks**.
>
> Dividing USD 900,000 by the USD 4 running saving gives 225,000. That misses the value of producing more working stacks from the same number of starts.
>
> **c) Sensor claim**  
> Averaging can reduce random scatter. It cannot remove a consistent offset, such as a wrong assumed wavelength or a badly set zero point. Ask for a comparison against a trusted reference height.
>
> **d) Independence and evidence**  
> A wrong height setting, a contaminated batch or a drifting machine could damage several bonds together. Then $0.995^8$ may not describe the real stacks. Ask for measured **whole-stack** success over a long, realistic production run.
>
> **Decision:** do not accept the pitch on the USD 4 saving or the averaging claim. First establish the expected volume, the measured working fraction and the sensor's accuracy. Also check that the robot has enough capacity and how often product changes would add new one-time costs.


# The Yield Wall: What a Working Chip Really Costs

## A wafer full of dead chips

## A wafer full of dead chips

A factory finishes a thin, round slice of silicon covered in hundreds of identical little rectangles. Each one is tested electrically, and some fail. The factory has already paid to process every one of them, dead or alive.

### Advance Organizer

This chapter asks why a *working* chip costs what it does. This unit covers the first cause: some chips come off the production line dead, and **big ones suffer more than small ones**.

Two words come first:

- A **wafer** is the round slice of silicon on which chips are made, often 300 mm across.
- A **die** is one of the identical rectangles built on the wafer. It is later cut out and sealed in a protective case (a *package*) to become the chip you can hold.

You also need two earlier ideas:

- **Small units:** $1 \text{ mm} = 1{,}000 \text{ µm} = 1{,}000{,}000 \text{ nm}$.
- **Chance:** independent chances multiply, and averages over many tries grow steady.

To keep counting easy, we use a **60 mm × 60 mm square patch** from a wafer. The effect of the wafer's round shape comes in the next unit.

> [!question] Entry Prediction  
> A patch has 6 tiny flaws scattered on it, and each one ruins whatever die it lands on. You can cut the patch into **36 small dies** (10 mm × 10 mm) or **9 large dies** (20 mm × 20 mm). The flaws stay where they are.
>
> Which cut loses the bigger **share** of its dies: small, large, or neither? Commit to an answer and a reason.

> [!check]- Answer & Why  
> **The large dies lose the bigger share.** There are still only 6 flaws, so the *number* of dead dies cannot exceed 6 in either cut. But 6 dead out of 36 is a small slice, while even 4 or 5 dead out of 9 is about half.
>
> If you answered "neither", you were treating the flaws as if they removed a fixed percentage. They hit *places*, and each place belongs to a die of some size.

### Intuition to Formalism

#### Concrete: one speck

Two neighbouring metal wires on a die can be only 30 nm apart. A 50 nm metal particle lands across the gap and connects them. Current now flows where it should not (a *short circuit*), and the die fails its test.

Scale that 10 mm die up to a 100 m football pitch, and the particle becomes a grain about 0.5 mm wide. One grain in the wrong spot takes out the whole pitch.

A **defect** is an unwanted flaw, such as a stray particle or a broken line. A **killer defect** is one that makes its die fail. Not every defect is a killer: it depends on how big it is and where it lands. A speck that touches nothing important may do no harm.

#### Representational: the same scatter, two cuts

Here are six killer defects, A to F, placed by their distance in mm from the left and top edges of the patch.

| Flaw | From left, from top | Small die (column, row) | Large die (column, row) |
| --- | --- | --- | --- |
| A | 5, 15 | 1, 2 | 1, 1 |
| B | 15, 5 | 2, 1 | 1, 1 |
| C | 45, 5 | 5, 1 | 3, 1 |
| D | 35, 35 | 4, 4 | 2, 2 |
| E | 5, 55 | 1, 6 | 1, 3 |
| F | 55, 45 | 6, 5 | 3, 3 |

In the picture below, compare the **Small dies** and **Large dies** panels. Both carry the **Same six flaws**, and each shaded square is a **Dead die**.

<!-- tapestry-visual:start id=ch01.it01.v1 -->
![Two equal square patches with six dots in identical positions. In the 6 by 6 grid, six of 36 cells are shaded. In the 3 by 3 grid, five of nine cells are shaded, forming an X shape.](Attachments/ch01_it01_v1.jpg)
*Identical flaws, different cuts: 6 of 36 small dies are dead, against 5 of 9 large dies.*
<!-- tapestry-visual:end id=ch01.it01.v1 -->

#### Worked Example 1: count the dead

**Step 1. Mark each die that holds at least one flaw.** One killer defect is enough to fail a die.

Small-die cut:

| Row / Column | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| **1** | · | ✕ B | · | · | ✕ C | · |
| **2** | ✕ A | · | · | · | · | · |
| **3** | · | · | · | · | · | · |
| **4** | · | · | · | ✕ D | · | · |
| **5** | · | · | · | · | · | ✕ F |
| **6** | ✕ E | · | · | · | · | · |

Large-die cut:

| Row / Column | 1 | 2 | 3 |
| --- | --- | --- | --- |
| **1** | ✕ A, B | works | ✕ C |
| **2** | works | ✕ D | works |
| **3** | ✕ E | works | ✕ F |

**Step 2. Count each dead die once.** A and B share a large die. A die that is already dead cannot die again, so the large cut has 5 dead dies, not 6.

**Step 3. Divide by the number of dies in that cut.** Shares let us compare cuts with different die counts.

$$
\text{small: } \frac{6}{36} \approx 17\% \qquad \text{large: } \frac{5}{9} \approx 56\%
$$

**Step 4. Check the silicon that survives.** Small cut: $30 \times 100 = 3{,}000 \text{ mm}^2$ of working dies. Large cut: $4 \times 400 = 1{,}600 \text{ mm}^2$. Same patch and same flaws, yet the large cut keeps only about half as much working silicon.

#### Faded Example 1: go bigger still

> [!question] Finish the count  
> Cut the same patch into **4 dies**, each 30 mm × 30 mm.
>
> Done for you: A (5, 15) and B (15, 5) are both in the top-left die.
>
> Your turn: place C, D, E and F, then find the share of dead dies.

> [!check]- Answer & Why  
> C (45, 5) is top-right. D (35, 35) is bottom-right. E (5, 55) is bottom-left. F (55, 45) is bottom-right.
>
> All four dies are hit, so **100% are dead**. Each die now covers a quarter of the patch, which leaves the six flaws very few clean places to miss into.

#### Abstract: the rule

> **A die is dead if at least one killer defect lands anywhere on it. With the same scattered killer defects, a larger die is a bigger target, so larger-die products tend to lose a bigger share.**

Remember that area grows with the **square** of the side. Doubling a die's side from 10 mm to 20 mm makes the target **four** times as large.

### First-Principles Mechanism & Misconceptions

#### Why size matters

```mermaid
flowchart TD
    A["Larger die area"] --> B["Higher chance a flaw lands on this die"]
    B --> C{"Does the flaw break a circuit?"}
    C -- "No" --> D["Die still works"]
    C -- "Yes: killer defect" --> E["Die fails its electrical test"]
    E --> F["Whole die is discarded"]
```

Suppose each flaw lands independently, with every spot on the patch equally likely. The chance that one flaw hits a particular die is that die's share of the patch area. For the die to work, **every** flaw must miss it.

#### Worked Example 2: chance of survival

| Step | 10 mm die | 20 mm die | Why |
| --- | --- | --- | --- |
| One flaw hits it | $100/3600 = 1/36$ | $400/3600 = 1/9$ | Share of the area |
| One flaw misses it | $35/36$ | $8/9$ | Hit or miss, nothing else |
| All six miss | $(35/36)^6 \approx 0.84$ | $(8/9)^6 \approx 0.49$ | Independent chances multiply |
| Average share dead | about **16%** | about **51%** | 1 minus survival |

Our single patch gave 17% and 56%. One patch wobbles around the average, and the average over many patches grows steady.

Notice that four times the area gives about 3.2 times the loss here, not exactly four. A large die can catch two flaws and still only die once.

> [!question] Faded step  
> Do the same for a **30 mm** die. Its chance of being hit by one flaw is $900/3600 = 1/4$. What share is dead on average with six flaws?

> [!check]- Answer & Why  
> It misses one flaw with chance $3/4$. It misses all six with chance $(3/4)^6 \approx 0.18$. So about **82%** are dead on average.
>
> Our patch showed 100%. With only 4 dies per patch, one result can sit far from the average.

#### Where the rule applies

- **No killer defects:** both cuts lose nothing, so size makes no difference.
- **A flood of killer defects:** nearly every die dies in either cut, so the gap shrinks.
- **One large die made of exactly four small positions:** it dies if *any* of the four is hit. On the same patch, its cut can therefore never lose a smaller share than the small cut.
- **The model's limit:** we assumed flaws land evenly and independently. Real flaws do not always behave so neatly, so treat the calculated percentages as estimates.

#### Misconception 1: "Same factory, same share lost"

> [!question] Predict  
> A manager says: "We lose about 16% of our 10 mm chips. The line will be just as clean for our 20 mm chip, so we will lose about 16% of those too." What is wrong?

> [!check]- Answer & Why  
> **Refute:** The same average of six flaws per patch gives about 16% dead for 10 mm dies but about 51% for 20 mm dies.
>
> **Repair:** Cleanliness tells you how many flaws to expect on a given area. The share of dies lost depends on cleanliness **and** die size. A loss figure quoted without a die size cannot be carried over to a new product.

#### Misconception 2: "Just fix the bad spot"

> [!question] Predict  
> A die has one 50 nm particle shorting two wires. The rest of the die is perfect. What does the factory normally do?

> [!check]- Answer & Why  
> **It discards the die.**
>
> **Refute:** The flaw must first be found among an enormous number of tiny parts. Chips are built in many layers, so later layers may bury it. Fixing it would take extremely fine work, separately for every damaged die. Special lab tools can rewire a spot to help engineers study a design, but that is slow and is not a normal production fix.
>
> **Repair:** Treat a killer defect as the loss of the **whole die**, not just the damaged spot. Later units cover design choices that let some hit chips still be used, but these do not repair the flaw.

### Contrasting Cases

All dies below come from the same 60 mm patch.

| Case | Die | Chance one flaw hits it | What it shows |
| --- | --- | --- | --- |
| Small square | 10 × 10 mm = 100 mm² | 1/36 | The baseline |
| Large square | 20 × 20 mm = 400 mm² | 1/9 | Twice the side, four times the target |
| Long strip | 5 × 20 mm = 100 mm² | 1/36 | Same area as the small square, so the same target for point-like flaws |
| **Non-example:** an oven runs far too hot and ruins the whole wafer | Any size | Not a scattered flaw | Every die fails, so die size changes nothing |

The deciding quantity is **area**, and the rule is about **local, scattered** flaws.

### Exit Check (Unassisted Production)

Answer each one before opening it.

> [!question] 1. Mechanism recall  
> Explain, from the flaw to the discarded die, why a large-die product loses a bigger share of its chips.

> [!check]- Answer & Why  
> A larger die covers more area, so it has a higher chance of catching at least one killer defect. One is enough to fail the whole die, and it is normally not repaired. So a larger share of large dies is thrown away.
>
> A complete answer links **area → chance of a hit → whole die lost**.

> [!question] 2. Discrimination  
> Rank these dies by expected share lost on the same line: X is 6 × 24 mm, Y is 14 × 14 mm, Z is 12 × 12 mm.

> [!check]- Answer & Why  
> Areas are X = 144 mm², Y = 196 mm², Z = 144 mm². So **Y loses the most, and X and Z tie**.
>
> X has the longest side, but a flaw hit depends on the area covered in our model.

> [!question] 3. Novel transfer: a roadmap claim  
> "Our next processor grows from a 15 mm die to a 30 mm die. It uses the same factory, so losses will not change." A 60 mm patch there carries 4 killer defects on average. Test the claim.

> [!check]- Answer & Why  
> The claim is false.
>
> - 15 mm die: hit chance $225/3600 = 1/16$. Survival is $(15/16)^4 \approx 0.77$, so about **23%** are dead.
> - 30 mm die: hit chance $900/3600 = 1/4$. Survival is $(3/4)^4 \approx 0.32$, so about **68%** are dead.
>
> Doubling the side quadrupled the target, although the factory stayed the same.

> [!question] 4. Novel transfer: split the large die  
> Return to flaws A to F. A team proposes building each large product from **any four good 10 mm dies**, tested first and then joined in one package, in place of one 20 mm die. Assume the joined dies do the same job and joining never fails. How many products does each plan give, and what would you check before believing it in real life?

> [!check]- Answer & Why
>
> - One large die per product: **4** products.
> - Four small dies per product: there are 30 good small dies, and $30 / 4 = 7.5$, so **7** complete products with 2 dies left over.
>
> A flaw now wastes 100 mm² instead of 400 mm², and good small dies can be gathered from anywhere on the patch.
>
> Check the assumptions. Joining costs money and can fail, the connections take up die area, and four joined dies may not perform as well as one. Fewer dead dies alone does not prove the plan is cheaper.

> [!question] 5. Spiral link: chances and averages  
> The calculation gave 51% dead for 20 mm dies, but our patch showed 56%. Is the calculation wrong? What would you expect over 100 patches, each with six randomly placed flaws?

> [!check]- Answer & Why  
> It is not wrong. A patch with 9 dies can only show steps of about 11%, so it cannot show exactly 51%. Over 100 such patches, lucky and unlucky scatters should largely balance, and the average share dead should be **close to 51%**, though not necessarily exact.

### Retention Anchors

**Primitives**

- **Wafer:** the round silicon slice on which chips are made.
- **Die:** one rectangle on the wafer that becomes a chip, or part of one.
- **Killer defect:** a flaw that makes its die fail.

**Causal edges**

- Larger area → higher chance of at least one hit → larger expected share of dead dies.
- Side doubles → area, and so the target, becomes four times as large.
- One killer defect → the whole die is normally lost.

**Refuted**

- ✗ "The same line loses the same share at any die size." Die size changes the share.
- ✗ "A damaged spot can usually be repaired." The die is normally discarded.

## Square chips on a round wafer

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

## Building the yield curve from tiny squares

## Building the yield curve from tiny squares

### Advance Organizer

**Where you are.** You know that a wafer is cut into many dies (individual chips), that a killer defect (a flaw that stops a die from working) ruins the die it lands on, and that larger dies are bigger targets.

**The open problem.** *How much* worse off is a bigger die? If you double its area, do you lose twice as many chips? By the end of this unit you can calculate the answer for a die size you have never seen.

**Two refreshers:**

- **Percentages compound.** Keeping 90% and then 90% of what is left gives $0.9 \times 0.9 = 0.81$.
- **Independent chances multiply.** If two things don't affect each other, the chance that both happen is one chance times the other.

> [!question] Entry Prediction  
> A factory makes a chip with a 1 cm² die, and 80% of the dies work. It then makes a 4 cm² die on the same line, with defects just as frequent. About what percentage will work?
>
> **A.** 20% (lose 20 points for each cm²)  
> **B.** 41%  
> **C.** 80% (same factory, same success rate)
>
> Commit to one, and say why, before opening the answer.

> [!check]- Answer & Why  
> **B, about 41%.** Picture the large die as four 1 cm² patches. The die works only if all four are free of killer defects. Each patch is clean with chance 0.8, and if the patches don't affect each other:
>
> $$
> 0.8 \times 0.8 \times 0.8 \times 0.8 = 0.41
> $$
>
> **A** subtracts the same number of points each time, but each new patch can only ruin dies that are *still alive*. **C** ignores that the larger die gives defects four times as much room to hit.

### Concrete-to-Abstract Model

#### Concrete: 100 dies and 100 defects

Take 100 dies, each 2 cm². On this line there is, on average, 0.5 killer defect on every square centimetre.

- **Defect density, $D$,** is the average number of killer defects per unit of area. Here $D = 0.5$ per cm².
- **Die yield, $Y$,** is the fraction of dies that work.

The 100 dies cover 200 cm², so they collect about $200 \times 0.5 = 100$ killer defects. That is an average of **one per die**.

Does every die therefore die? No. Defects don't take turns. Some dies get two or three, which leaves others with none. The dies with none are your working chips.

In general, the average number of killer defects per die is $A \times D$, where $A$ is die area. Here it is $2 \times 0.5 = 1$.

#### Representational: cut one die into tiny squares

Cut a die into $n$ equal squares. It works only if **every** square is clean.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 235" width="100%" role="img" font-family="sans-serif" font-size="13" fill="currentColor">  
<title>One die cut into 1, 4 and 100 squares (svg_diagram)</title>  
<text x="95" y="24" text-anchor="middle">1 square</text>  
<text x="330" y="24" text-anchor="middle">4 squares</text>  
<text x="565" y="24" text-anchor="middle">100 squares</text>  
<rect x="20" y="40" width="150" height="150" fill="`#d9534f`" fill-opacity="0.3" />  
<rect x="330" y="40" width="75" height="75" fill="`#d9534f`" fill-opacity="0.3" />  
<rect x="580" y="85" width="15" height="15" fill="`#d9534f`" fill-opacity="0.5" />  
<g fill="none" stroke="currentColor" stroke-width="1.5">  
<rect x="20" y="40" width="150" height="150" />  
<rect x="255" y="40" width="150" height="150" />  
<rect x="490" y="40" width="150" height="150" />  
<path d="M330 40V190M255 115H405" />  
<path stroke-width="0.6" d="M505 40V190M520 40V190M535 40V190M550 40V190M565 40V190M580 40V190M595 40V190M610 40V190M625 40V190M490 55H640M490 70H640M490 85H640M490 100H640M490 115H640M490 130H640M490 145H640M490 160H640M490 175H640" />  
</g>  
<circle cx="117" cy="92" r="4" fill="`#d9534f`" />  
<circle cx="352" cy="92" r="4" fill="`#d9534f`" />  
<circle cx="587" cy="92" r="4" fill="`#d9534f`" />  
<text x="95" y="212" text-anchor="middle">average 1 per square</text>  
<text x="330" y="212" text-anchor="middle">average 0.25 per square</text>  
<text x="565" y="212" text-anchor="middle">average 0.01 per square</text>  
</svg>

*(svg_diagram) The same die with one sample defect (red dot). The die is dead in all three views. Finer squares only pin down more precisely where the damage is.*

Why make the squares tiny? Because an *average count* and a *chance* are different things. A 2 cm² die averages one defect, but that does not make it 100% certain to be hit.

In a very small square, two defects almost never land together. So if a square averages 0.001 defect, about 1 such square in 1,000 is hit, and its chance of being hit is very nearly 0.001.

That gives a recipe:

1. Each square averages $\dfrac{A \times D}{n}$ defects.
2. So each square is clean with chance about $1 - \dfrac{A \times D}{n}$.
3. Assume each square's fate is independent of the others. Multiply all $n$ chances:

$$
Y \approx \left(1 - \frac{A \times D}{n}\right)^{n}
$$

For our die, $A \times D = 1$:

| Squares $n$ | Calculation | Estimated yield |
| --- | --- | --- |
| 1 | $(1-1)^1$ | 0% (average wrongly read as certainty) |
| 2 | $0.5^2$ | 25.0% |
| 4 | $0.75^4$ | 31.6% |
| 10 | $0.9^{10}$ | 34.9% |
| 100 | $0.99^{100}$ | 36.6% |
| 1,000 | $0.999^{1000}$ | 36.8% |

The answers settle down. About **37 of the 100 dies** in our concrete case should work.

#### Abstract: the number $e$

The value the table approaches is $1/e \approx 0.368$. Here $e \approx 2.718$ is a fixed number that shows up when you compound a very large number of very small changes. It is a constant, like $\pi$.

The same thing happens for any average. With $A \times D = 2$, a thousand squares give $0.998^{1000} \approx 0.135$, and $e^{-2} \approx 0.135$. So:

$$
\boxed{Y = e^{-A \times D}}
$$

The minus sign means "one divided by": $e^{-2} = 1/e^{2}$. On a scientific calculator, work out $A \times D$, make it negative, and press the $e^x$ key.

```mermaid
flowchart TD
    D["Defect density D<br/>killer defects per cm²"] --> M["A × D<br/>average killer defects per die"]
    A["Die area A in cm²"] --> M
    M --> S["Cut the die into n tiny squares<br/>each clean with chance 1 − AD/n"]
    S --> P["Die works only if all are clean<br/>multiply n chances"]
    P --> Y["Let n grow very large<br/>Y = e^(−A×D)"]
```

#### Reading the curve

Keep $D = 0.5$ per cm² and change only the area:

| Die area | Yield | Points lost in this step | Multiplier from previous row |
| --- | --- | --- | --- |
| 0 cm² | 100% |  |  |
| 1 cm² | 60.7% | 39.3 | × 0.607 |
| 2 cm² | 36.8% | 23.9 | × 0.607 |
| 3 cm² | 22.3% | 14.5 | × 0.607 |
| 4 cm² | 13.5% | 8.8 | × 0.607 |

**The invariant (what stays the same):** at a fixed $D$, each added square centimetre *multiplies* yield by the same factor. The points lost shrink, so the curve is steep at first and then flattens. On a logarithmic yield axis, where equal multiplications are equal steps, it becomes a straight line.

### Worked -> Faded Practice + Misconception Repair

#### Worked example

**Problem.** Inspectors find 1,000 killer defects across 5,000 cm² of wafer. A new die measures 15 mm × 20 mm, and 200 whole dies fit on each wafer. How many should work?

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Find $D$ | $1000 \div 5000 = 0.2$ per cm² | Counting over a large area gives a steadier average than one small spot. |
| 2. Find $A$ in cm² | $1.5 \text{ cm} \times 2.0 \text{ cm} = 3 \text{ cm}^2$ | The area unit must match the unit in $D$. |
| 3. Average defects per die | $A \times D = 3 \times 0.2 = 0.6$ | This single number sets the yield. |
| 4. Yield | $e^{-0.6} \approx 0.549$ | This is the chance that every tiny square is clean. |
| 5. Working dies | $200 \times 0.549 \approx 110$ | Yield is a fraction of the whole dies on the wafer. |

The 110 is a long-run average. One wafer might give 101 and another 118, while the average over many wafers steadies near 110.

#### Your turn (faded)

> [!question] Fill in the blanks  
> A different line has $D = 0.1$ per cm². Its die is 25 mm × 32 mm, and 64 whole dies fit on a wafer.
>
> 1. Area: $2.5 \text{ cm} \times 3.2 \text{ cm} = 8 \text{ cm}^2$
> 2. Average killer defects per die: ______
> 3. Yield: ______
> 4. Average working dies per wafer: ______

> [!check]- Answer & Why  
> 2. $8 \times 0.1 = 0.8$. Area and density together give the average hits per die.  
> 3. $e^{-0.8} \approx 0.449$, or 44.9%. The average of 0.8 is **not** an 80% chance of failure, because some dies absorb more than one defect. The failure chance is about 55%.  
> 4. $64 \times 0.449 \approx 29$ dies.
>
> If you got 20%, you calculated $1 - 0.8$. That treats the whole die as a single square, the mistake in the first row of the $n$ table.

#### Misconception repair

**"Yield falls in a straight line as die area grows." False.**

Test it on the curve table. Going from 1 to 2 cm² loses 23.9 points. Extend that straight line to 4 cm²:

$$
36.8 - 2 \times 23.9 = -11\%
$$

A negative yield is impossible. The formula gives 13.5%, because every extra slice of area removes a *fraction of the survivors*, not a fixed number of the original dies.

**"A factory has one yield, the same for every chip it makes." False.**

Use one line with $D = 0.5$ per cm² for two products:

| Product | Die area | Yield |
| --- | --- | --- |
| Small chip | 0.5 cm² | $e^{-0.25} \approx 78\%$ |
| Large chip | 6 cm² | $e^{-3} \approx 5\%$ |

$D$ describes the manufacturing line. $Y$ depends on the line **and** the die. A yield figure quoted without a die area tells you very little.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> At a fixed defect density, why does doubling die area *square* the yield fraction instead of halving it? Answer in two or three sentences without quoting the formula.

> [!check]- Answer & Why  
> A die of double size is like two original-sized halves, and **both** must be clean. If each half is clean with chance $Y$, and the halves are independent, both are clean with chance $Y \times Y = Y^2$. For example, 60% becomes 36%, not 30%.
>
> A complete answer includes the "both halves must survive" condition and the multiplication of independent chances.

> [!question] 2. Judge a new claim  
> A startup says: "Our 7 mm × 7 mm chip yields 90%. Our next chip is 21 mm × 21 mm, made on the same line, so expect yield close to 90%."
>
> Estimate the new yield and name what is wrong with the reasoning. State one assumption your estimate relies on.

> [!check]- Answer & Why  
> Each side is 3 times longer, so the area is $3^2 = 9$ times larger. Think of nine copies of the small die, all of which must be clean:
>
> $$
> 0.9^9 \approx 0.39
> $$
>
> Expect about **39%**, far below 90%. The claim treats yield as a property of the factory alone, when it also depends on die area.
>
> **Assumptions you could name:** defect density stays the same for the new chip, it is the same everywhere on the wafer, defects land independently, and any one killer defect ruins the whole die.
>
> You did not need to know $D$. The old yield already carried that information.

### Retention Anchors

**Core primitives**

| Idea | Meaning |
| --- | --- |
| $D$ | Average killer defects per unit area |
| $A \times D$ | Average killer defects per die |
| $Y$ | Fraction of dies that work |
| $e \approx 2.718$ | The constant that emerges from compounding many tiny changes |
| $Y = e^{-A \times D}$ | The chance that a die has no killer defect |

**Causal edges**

- Larger $A$ or larger $D$ → more average hits per die → lower $Y$.
- Every tiny square must be clean → chances multiply → yield follows an exponential curve.
- Area multiplied by $k$ at the same $D$ → new yield is $(\text{old yield})^k$.

**Boundary conditions**

- One killer defect is taken to ruin the whole die.
- Defects are assumed to land independently, with the same $D$ across the dies compared.
- The formula covers losses from these killer defects only.
- It predicts an average over many dies, not the exact count on one wafer.
- $A$ and $D$ must use matching area units (100 mm² = 1 cm²).

**Next:** you will use this yield fraction to work out what each sellable chip costs.

## What a sellable chip costs

## What a sellable chip costs

### Advance Organizer

**Goal.** Start from the price of one wafer (the thin round slice that chips are made on) and finish with the cost of one chip you can actually sell. Then predict how extra or switch-off circuits change that cost.

**You need three ideas from earlier units:**

- **Break-even:** a one-time cost is recovered once the number of units times the gain on each unit equals that cost.
- **Gross dies:** the number of whole square dies (individual chips) that fit on a round wafer, after losing the partial ones at the edge.
- **Die yield:** the fraction of dies with no killer defect, modelled as $Y = e^{-AD}$, where $A$ is die area and $D$ is defect density (killer defects per unit area).

**Use this procedure when** someone quotes a chip cost, a yield improvement or a design with spare or switch-off parts, and you want to check the arithmetic yourself.

All prices, areas and defect densities below are made-up teaching numbers.

> [!question] Entry Prediction  
> A wafer costs $10,000 and holds 300 dies. Each die has about a 37% chance of being free of killer defects.
>
> 1. What does one working chip cost?
> 2. A designer wants to add a spare part, making every die 10% bigger, so fewer fit on the wafer. Will the cost per working chip go up or down?

> [!check]- Answer & Why
>
> 1. About **$91**, not $33. Only about 110 of the 300 dies are flawless, and those 110 must pay for the whole wafer: $\$10{,}000 / 110 \approx \$91$.
> 2. **It depends on the defect density.** In the worked example below, the spare brings the cost down from about $91 to $56. In a much cleaner factory, the same idea can raise the cost. The spare always takes area, but it only pays off when there is a defect for it to cover.

### Conceptual Why + Worked Example

#### The bill follows the wafer

The factory charges for the whole wafer, whether its dies work or not. So the money is shared only among the dies you can sell:

$$
\text{cost per good die} = \frac{\text{wafer price}}{\text{gross dies} \times \text{die yield}}
$$

This is the **cost per good die**. The bottom of the fraction is simply the number of good dies you expect, on average, from one wafer.

#### The chip in this example

Our die has an area of 2.0 cm². It contains:

- **8 identical cores**, 0.2 cm² each. A core is one copy of a processing circuit that can do its job on its own.
- **One shared region**, 0.4 cm². It holds the circuits that exist only once and that every core depends on.

The other numbers are: wafer price $10,000, gross dies 300, and $D = 0.5$ killer defects per cm².

**Step 1: Find the dies printed.** There are 300.  
*Why:* this is the most you could ever sell from one wafer. Dividing gives $\$10{,}000 / 300 \approx \$33$, but that is the cost per **printed** die. It would be the chip cost only if every die worked.

**Step 2: Find the flawless fraction.** $Y = e^{-2.0 \times 0.5} = e^{-1} \approx 0.368$.  
*Why:* a flawless die needs its entire 2.0 cm² to escape killer defects.

**Step 3: Find the cost per flawless die.** $300 \times 0.368 \approx 110$ dies, so $\$10{,}000 / 110 \approx \$91$.  
*Why:* the 190 other dies still used up wafer that you paid for.

#### Not every defective die is dead

Where the defect lands matters. A defect in one core may leave the other seven cores working. A defect in the shared region disables the whole die.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 235" role="img" aria-label="Three copies of the same die. No defect: sell as 8-core. Defect in one core: sell as 7-core. Defect in shared region: scrap." style="max-width:100%;height:auto;font-family:sans-serif">  
 <rect x="0" y="0" width="600" height="235" fill="`#ffffff`" />  
 <text x="300" y="22" text-anchor="middle" font-size="15" fill="`#111111`">One die layout, three outcomes (svg_diagram)</text>  
 <g stroke="`#222222`" stroke-width="2" fill="`#dbeafe`">  
 <rect x="20" y="40" width="160" height="32" fill="`#fde68a`" />  
 <rect x="220" y="40" width="160" height="32" fill="`#fde68a`" />  
 <rect x="420" y="40" width="160" height="32" fill="`#fde68a`" />  
 <rect x="20" y="72" width="40" height="64" /><rect x="60" y="72" width="40" height="64" /><rect x="100" y="72" width="40" height="64" /><rect x="140" y="72" width="40" height="64" />  
 <rect x="20" y="136" width="40" height="64" /><rect x="60" y="136" width="40" height="64" /><rect x="100" y="136" width="40" height="64" /><rect x="140" y="136" width="40" height="64" />  
 <rect x="220" y="72" width="40" height="64" /><rect x="260" y="72" width="40" height="64" /><rect x="300" y="72" width="40" height="64" fill="`#9ca3af`" /><rect x="340" y="72" width="40" height="64" />  
 <rect x="220" y="136" width="40" height="64" /><rect x="260" y="136" width="40" height="64" /><rect x="300" y="136" width="40" height="64" /><rect x="340" y="136" width="40" height="64" />  
 <rect x="420" y="72" width="40" height="64" /><rect x="460" y="72" width="40" height="64" /><rect x="500" y="72" width="40" height="64" /><rect x="540" y="72" width="40" height="64" />  
 <rect x="420" y="136" width="40" height="64" /><rect x="460" y="136" width="40" height="64" /><rect x="500" y="136" width="40" height="64" /><rect x="540" y="136" width="40" height="64" />  
 </g>  
 <g stroke="`#b91c1c`" stroke-width="4">  
 <path d="M310 94 L330 114 M330 94 L310 114" />  
 <path d="M490 46 L510 66 M510 46 L490 66" />  
 </g>  
 <g font-size="14" text-anchor="middle" fill="`#111111`">  
 <text x="100" y="61">shared region</text>  
 <text x="100" y="222">No defect: 8-core</text>  
 <text x="300" y="222">Core hit: 7-core</text>  
 <text x="500" y="222">Shared hit: scrap</text>  
 </g>  
</svg>

#### Binning: sell the partly working die

**Binning**, in this unit, means testing each die, sorting it by what still works, and selling partly working dies as a lesser product. Here, a die with one bad core has that core switched off and is sold as a 7-core chip.

```mermaid
flowchart TD
    T["Test each die"] --> S{"Shared region works?"}
    S -- "No" --> X["Scrap"]
    S -- "Yes" --> N{"How many bad cores?"}
    N -- "None" --> F["Sell as 8-core"]
    N -- "Exactly one" --> B["Switch it off and sell as 7-core"]
    N -- "Two or more" --> X
```

**Step 4: Find the chance that each region is clean.**

- One core: $p = e^{-0.2 \times 0.5} = e^{-0.1} \approx 0.905$
- Shared region: $s = e^{-0.4 \times 0.5} = e^{-0.2} \approx 0.819$

*Why:* each region is its own small target, and we treat defects in different regions as independent.

**Step 5: Find the chance of exactly one bad core.**

Suppose core number 1 is the bad one. That needs core 1 to be bad $(1-p)$ **and** the other seven to be clean $(p^7)$. Any of the 8 cores could be the bad one, and these 8 cases cannot happen together, so we add them:

$$
8 \times (1-p) \times p^7 = 8 \times 0.095 \times 0.497 \approx 0.378
$$

The shared region must also be clean: $0.378 \times 0.819 \approx 0.310$.

*Why:* independent requirements multiply, while separate ways of reaching the same result add.

**Step 6: Count the wafer.**

| Outcome | Dies out of 300 (average) |
| --- | --- |
| Sold as 8-core | $300 \times 0.368 \approx 110$ |
| Sold as 7-core | $300 \times 0.310 \approx 93$ |
| Scrap | about 97 |

The average cost per **sellable** die is now $\$10{,}000 / (110 + 93) \approx \$49$.

Look at the 190 dies that had a defect: about 93 of them, nearly half, are still sold.

**Step 7: Check the income, because the two products sell at different prices.** Say an 8-core sells for $120 and a 7-core for $90.

- Without binning: $110 \times \$120 = \$13{,}200$ per wafer.
- With binning: $\$13{,}200 + 93 \times \$90 = \$21{,}570$ per wafer.

*Why:* $49 is an average across both products. The income shows what the salvaged dies are worth, provided someone buys them.

#### Redundancy: build a spare

Now suppose customers will only buy a full 8-core chip. **Redundancy** means building spare circuits so that a working one can take the place of a broken one. We build **9 cores and need any 8**.

The die grows to 2.2 cm², so only 275 fit on the wafer. For simplicity, assume the wiring that swaps in the spare takes no extra area.

**Step 8: A die is sellable with zero or one bad core out of 9.**

$$
\underbrace{p^9}_{\text{none bad}} + \underbrace{9 \times (1-p) \times p^8}_{\text{one bad}} = 0.407 + 0.385 = 0.792
$$

Including the shared region: $0.792 \times 0.819 \approx 0.648$.

**Step 9: Find the cost.** $275 \times 0.648 \approx 178$ good dies, so $\$10{,}000 / 178 \approx \$56$.

*Why it wins here:* you lose 25 printed dies but gain about 68 sellable 8-core chips (178 instead of 110).

A real case: the PlayStation 3 processor was built with eight small helper cores but used only seven, so a die with one faulty helper could still ship. Memory chips commonly include spare rows of storage for the same reason.

|  | Binning | Redundancy |
| --- | --- | --- |
| What happens to a die with one bad core | Sold as a lesser product | Sold as the full product |
| Extra die area | None, if the cores were already there | Yes, for the spare |
| What you give up | Selling price | Some dies per wafer |

#### Back to break-even

Suppose designing the spare-core version costs an extra $2,000,000, paid once. It saves about $\$90.60 - \$56.10 = \$34.50$ per chip, so:

$$
\text{break-even volume} = \frac{\$2{,}000{,}000}{\$34.50} \approx 58{,}000 \text{ chips}
$$

If you expect to sell only 10,000 chips, the cheaper die does not repay the design work.

### Faded Example

> [!question] Fill the missing steps  
> A die has **4 identical cores** (0.5 cm² each) and a **shared region** (0.6 cm²). The wafer costs $8,000, there are 230 gross dies, and $D = 0.4$ per cm². A die with one bad core can be sold as a 3-core product.
>
> **Given:** total area is 2.6 cm². One core is clean with chance $p = e^{-0.2} \approx 0.819$. The shared region is clean with chance $s = e^{-0.24} \approx 0.787$. You may use $e^{-1.04} \approx 0.353$ and $p^3 \approx 0.549$.
>
> - **A.** Cost per printed die = ______
> - **B.** Number of flawless dies, and cost per flawless die = ______
> - **C.** Chance of a sellable 3-core die = ______
> - **D.** Average cost per sellable die with binning = ______

> [!check]- Answer & Why
>
> - **A.** $\$8{,}000 / 230 \approx \$35$. This ignores yield, so it is not the chip cost.
> - **B.** $230 \times 0.353 \approx 81$ dies, so $\$8{,}000 / 81 \approx \$99$. The whole 2.6 cm² must be clean.
> - **C.** $4 \times (1 - 0.819) \times 0.549 \times 0.787 \approx 0.313$. The 4 counts which core is bad, $p^3$ keeps the other three clean, and $s$ keeps the shared region clean. That gives about 72 dies.
> - **D.** $\$8{,}000 / (81 + 72) \approx \$52$. Both kinds of sellable die share the wafer bill.

### Boundary Conditions & Failure Modes

- **The shared region sets a ceiling.** Sparing or switching off cores cannot rescue a die whose shared region is broken. Sellable yield can never exceed $s$.
- **One spare covers one bad core.** A die with two bad cores is still lost in the designs above.
- **A clean factory makes spares less useful.** When $D$ is very low, there is little to rescue, but you still pay for the spare's area on every die.
- **Binning needs buyers.** A 7-core die that nobody wants earns nothing. If demand for the 7-core product exceeds the supply of damaged dies, a maker may switch off a core on a good die, which lowers its selling price without lowering its cost.
- **The design must support it.** Testing has to find the bad core, and the chip needs a way to disconnect or replace it.
- **This is not the finished-product cost.** Testing, cutting out the dies and packaging them (enclosing each in a protective case with connections) add more.
- **The estimate is only as good as the yield curve.** The next unit examines where the simple curve breaks.

### Exit Check (Unassisted Problem & Transfer)

> [!question] 1. Should you add the spare?  
> A product needs **6 working cores**. The wafer costs $12,000. The shared region is 0.3 cm² and each core is 0.2 cm².
>
| Design | Die area | Gross dies |
| --- | --- | --- |
| A: 6 cores | 1.5 cm² | 415 |
| B: 7 cores, any 6 needed | 1.7 cm² | 365 |
>
> **(a)** Find the cost per good die for each design when $D = 0.5$ per cm².  
> **(b)** Repeat for a cleaner factory with $D = 0.05$ per cm². Does your choice change?
>
> Values you may use:
>
|  | Whole die A | Shared region | One core | 6 cores all clean | 7 cores all clean |
| --- | --- | --- | --- | --- | --- |
| $D = 0.5$ | 0.472 | 0.861 | 0.905 | 0.549 | 0.497 |
| $D = 0.05$ | 0.928 | 0.985 | 0.990 | 0.942 | 0.932 |

> [!check]- Answer & Why  
> **(a) $D = 0.5$**
>
> - A: $415 \times 0.472 \approx 196$ good dies, so about **$61**.
> - B: $(0.497 + 7 \times 0.095 \times 0.549) \times 0.861 \approx 0.742$. Then $365 \times 0.742 \approx 271$ good dies, so about **$44**.
>
> **(b) $D = 0.05$**
>
> - A: $415 \times 0.928 \approx 385$ good dies, so about **$31**.
> - B: $(0.932 + 7 \times 0.010 \times 0.942) \times 0.985 \approx 0.983$. Then $365 \times 0.983 \approx 359$ good dies, so about **$33**.
>
> **The choice flips.** At high defect density, the spare rescues enough dies to repay its area. In the cleaner factory, A already yields about 93%, so there is little left to rescue and losing 50 printed dies costs more. A saving from redundancy holds only for a stated defect density.

> [!question] 2. Transfer: check the pitch  
> A company makes a chip for factory cameras. The die is 2.0 cm². Of this, 1.2 cm² is circuitry that exists only once, and 0.8 cm² is repeated blocks. $D = 0.5$ per cm². The pitch says: "Our switch-off blocks will lift sellable yield from 37% to 90%."
>
> Is this possible? Use $e^{-0.6} \approx 0.549$.

> [!check]- Answer & Why  
> **No, not with these numbers.** The single-copy circuitry is clean with chance $e^{-1.2 \times 0.5} = e^{-0.6} \approx 0.549$. Even if **every** defect in the repeated blocks could be tolerated, at most about 55% of dies could be sold.
>
> The 37% starting figure is consistent with $e^{-1}$, but the 90% target is above the ceiling. To reach it, the company would need something else to change, such as a lower defect density, less single-copy area, or spares for some of that circuitry.

### Retention Anchors

**Decision triggers**

- You hear "cost per chip": ask whether it means per printed die, per flawless die or per sellable die.
- You hear "spare" or "redundant": count the extra area and the lost gross dies, then count the rescued dies.
- You hear "switch off" or "cut-down version": ask what the lesser product sells for and who buys it.

**Invariants**

- Cost per sellable die = wafer price ÷ sellable dies per wafer.
- Sellable yield cannot exceed the chance that the unprotected region is clean.
- A one-time design cost is repaid only with enough volume.

**Error traps**

| Trap | Correction |
| --- | --- |
| Wafer price ÷ all printed dies | Divide by the dies you can sell |
| "Any defect means scrap" | Location matters, and spares or binning can save the die |
| "A spare always lowers cost" | It can raise cost when defects are rare |
| Treating the binned average as the value of each chip | Work out income separately for each product |

## The yield ramp, and where the simple curve breaks

## The yield ramp, and where the simple curve breaks

### Advance Organizer

So far you have built one chain:

**defect density → die yield → cost per good die**

Three quick refreshers:

- **Reading curves:** the slope is the change per step, and on a logarithmic axis, equal *ratios* take up equal distances.
- **The yield curve:** a die works only if every tiny square in it escapes a killer defect, which gives $Y = e^{-AD}$ ($A$ = die area in cm², $D$ = killer defects per cm²).
- **Sellable cost:** cost per good die = wafer cost ÷ (gross dies × $Y$).

That chain is a snapshot. This unit adds two things:

1. **Time.** $D$ changes as a factory learns a new process (its recipe for making chips).
2. **Limits.** Sometimes $e^{-AD}$ gives the wrong answer even when your arithmetic is right.

You need both to judge a claim such as "this new process is too expensive" or "yields will be excellent next year."

> [!question] Entry Prediction  
> A new process starts with $D = 1.0$ per cm². Every three months, $D$ is multiplied by 0.6, so after a year it is about 0.13. Your die is 2 cm².
>
> Over that year, is the fall in cost per good die (a) spread about evenly, (b) mostly in the first six months, or (c) mostly in the last six months? Commit to one before reading on.

> [!check]- Answer & Why  
> **(b).** In the worked example below, cost falls from about $296 to $82 in the first six months, then only to about $52 in the next six. Roughly 88% of the year's saving arrives in the first half.
>
> $D$ shrinks by the same *ratio* each quarter, but cost does not. When yield is very low, a modest improvement multiplies the number of good dies, so the cost per die collapses.

### Intuition to Formalism

#### Concrete: one factory, one year

In the first month, a factory's new process produces mostly dead dies. Engineers test them, open up the failures, and find causes: particles from one machine, a cleaning step that leaves residue, a setting that drifts. They fix what they find, run more wafers, and look again.

```mermaid
flowchart LR
    A["Run wafers"] --> B["Test dies"]
    B --> C["Trace failures to causes"]
    C --> D["Fix the biggest causes"]
    D --> A
    D --> E["Defect density D falls"]
    E --> F["Yield rises, cost per good die falls"]
```

Each trip around the loop takes weeks or more, because wafers must pass through many steps before they can be fully tested.

#### Representational: the worked example

All numbers here are **illustrative, not data from a real factory**: a $12,000 wafer, 300 gross dies, and a die area of 2 cm².

**Step 1: find $D$.** Multiply by 0.6 each quarter. *Why:* this is a simple sketch of "each round removes a share of what is left."

**Step 2: find yield.** Compute $e^{-2D}$. *Why:* a die of area 2 cm² expects $2D$ killer defects on average.

**Step 3: find cost.** Divide $12,000 by $300 \times Y$. *Why:* the good dies must pay for the whole wafer, including the dead ones.

| Month | $D$ (per cm²) | Yield | Good dies | Cost per good die | Saving in that quarter |
| --- | --- | --- | --- | --- | --- |
| 0 | 1.00 | 14% | 41 | $296 | — |
| 3 | 0.60 | 30% | 90 | $133 | $163 |
| 6 | 0.36 | 49% | 146 | $82 | $51 |
| 9 | 0.22 | 65% | 195 | $62 | $20 |
| 12 | 0.13 | 77% | 232 | $52 | $10 |

#### Abstract: the rule

A **yield learning curve** is the path of yield (or of $D$) over time as causes of failure are found and removed. It typically improves quickly at first and then flattens.

**Why it flattens:** the most common causes show up in many dead dies, so they are found first. The remaining ones are rarer and need more wafers to spot. Learning therefore depends on how many fix-and-check loops you complete, and the calendar is only a stand-in for that.

#### When can you ship in quantity?

**Time to volume production** is the time from the first trial wafers until the factory can make the chip in large numbers at a yield, and so a cost, that the business can accept. That threshold is a business choice, not a constant of physics.

> [!question] Faded Example  
> Now use a **1 cm²** die, with 600 gross dies on the same $12,000 wafer.
>
> At month 0: $Y = e^{-1} \approx 0.37$, giving about 221 good dies and a cost of about $54.
>
> 1. At month 6 ($D = 0.36$, and $e^{-0.36} \approx 0.70$), what is the cost per good die?
> 2. Which die gains more from six months of learning, the 1 cm² or the 2 cm²?
> 3. If "volume" requires 60% yield, which die gets there first?

> [!check]- Answer & Why
>
> 1. Good dies $= 600 \times 0.70 = 420$, so cost $= 12{,}000 / 420 \approx$ **$29**.
> 2. **The 2 cm² die.** Its cost falls about 3.6 times ($296 to $82), while the small die's falls about 1.9 times ($54 to $29). Larger dies are bigger targets, so they suffer more from a high $D$ and recover more as it falls.
> 3. **The small die.** It passes 60% between months 3 and 6 (55%, then 70%). The large die passes between months 6 and 9 (49%, then 65%). The same factory on the same learning curve gives different times to volume for different chips.

### First-Principles Mechanism & Misconceptions

#### Misconception 1: "The launch yield is the permanent yield"

**Predict:** A rival says, "Their 2 cm² chip yields 14%, so each one costs $296. They can never sell it profitably." Do you agree?

**Refute:** In the table, the same die on the same wafer price reaches $82 six months later. Nothing about the die's design changed. $D$ did.

**Repair:** A yield figure needs a date attached. Ask: *measured when, on what die size, and how fast has it been moving?* The opposite error is also possible, because improvement is not automatic. It takes wafers, engineering effort and causes that can actually be fixed.

#### Misconception 2: "The formula is an exact law of nature"

**Predict:** Two patches of wafer each have 16 dies and 12 killer defects. Must they yield the same?

(svg_diagram) **Same 12 defects, different yield**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 340" role="img">  
<title>Scattered versus clustered defects (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="340" fill="`#ffffff`" />  
<g font-family="sans-serif" font-size="16" fill="`#111111`" text-anchor="middle">  
<text x="160" y="32">Scattered defects</text>  
<text x="480" y="32">Clustered defects</text>  
<text x="160" y="320">8 of 16 dies good (50%)</text>  
<text x="480" y="320">13 of 16 dies good (81%)</text>  
</g>  
<g fill="`#dcf1dc`">  
<rect x="40" y="50" width="240" height="240" />  
<rect x="360" y="50" width="240" height="240" />  
</g>  
<g fill="`#f7d4d4`">  
<rect x="40" y="50" width="60" height="60" />  
<rect x="160" y="50" width="60" height="60" />  
<rect x="100" y="110" width="60" height="60" />  
<rect x="220" y="110" width="60" height="60" />  
<rect x="40" y="170" width="60" height="60" />  
<rect x="160" y="170" width="60" height="60" />  
<rect x="100" y="230" width="60" height="60" />  
<rect x="220" y="230" width="60" height="60" />  
<rect x="480" y="50" width="120" height="60" />  
<rect x="540" y="110" width="60" height="60" />  
</g>  
<g stroke="`#555555`" stroke-width="1.5" fill="none">  
<path d="M40 50H280M40 110H280M40 170H280M40 230H280M40 290H280M40 50V290M100 50V290M160 50V290M220 50V290M280 50V290" />  
<path d="M360 50H600M360 110H600M360 170H600M360 230H600M360 290H600M360 50V290M420 50V290M480 50V290M540 50V290M600 50V290" />  
</g>  
<g fill="`#a30015`">  
<circle cx="58" cy="70" r="5" /><circle cx="82" cy="92" r="5" /><circle cx="195" cy="72" r="5" /><circle cx="122" cy="148" r="5" />  
<circle cx="238" cy="128" r="5" /><circle cx="262" cy="152" r="5" /><circle cx="75" cy="195" r="5" /><circle cx="178" cy="210" r="5" />  
<circle cx="204" cy="188" r="5" /><circle cx="118" cy="250" r="5" /><circle cx="142" cy="272" r="5" /><circle cx="252" cy="258" r="5" />  
<circle cx="505" cy="78" r="5" /><circle cx="520" cy="64" r="5" /><circle cx="527" cy="88" r="5" /><circle cx="496" cy="96" r="5" /><circle cx="530" cy="102" r="5" />  
<circle cx="550" cy="70" r="5" /><circle cx="564" cy="90" r="5" /><circle cx="578" cy="64" r="5" /><circle cx="552" cy="100" r="5" />  
<circle cx="552" cy="124" r="5" /><circle cx="568" cy="140" r="5" /><circle cx="550" cy="154" r="5" />  
</g>  
</svg>

**Refute:** Both patches average $12/16 = 0.75$ defects per die, so the formula predicts $e^{-0.75} \approx 47\%$ for both. The scattered patch comes close. The clustered patch does far better, because a die can only die once: extra defects piled on a dead die do no extra harm.

**Repair:** $e^{-AD}$ is a **model** that assumes killer defects are random and independent, meaning one defect's location tells you nothing about the next. Two common things break that assumption.

#### Break 1: clustered defects

**Clustered defects** bunch together, for example along a scratch or in one troubled region near the wafer's edge. At the same average $D$, real yield is usually *higher* than $e^{-AD}$ predicts, and the difference matters most for large dies. Clusters are still failures worth fixing.

#### Break 2: design-related defects

**Design-related defects** come from a particular shape in the chip's layout (the drawing of its circuits) that the process cannot reliably make. They strike the same vulnerable spot from die to die, however clean the factory is.

Suppose such a weak spot independently kills 1 die in 5. A die must survive both hazards, and independent chances multiply:

$$
Y = 0.8 \times e^{-AD}
$$

At month 12 in our example, yield becomes $0.8 \times 77\% \approx 62\%$ instead of 77%, and cost rises from $52 to about $65. Even with $D = 0$, yield would stop at 80% until the layout or the process step is changed.

### Contrasting Cases

A **wafer map** is a picture of the wafer marking which dies failed. It helps separate these cases.

|  | Random defects | Clustered defects | Design-related defects |
| --- | --- | --- | --- |
| What you see | Failures sprinkled with no pattern | Failures bunched in patches or lines | The same spot inside many dies fails |
| Versus $e^{-AD}$ | Fits reasonably | Real yield usually higher | Real yield lower if only random defects were counted |
| What fixes it | Cleaner machines and steps | Find the local cause | Change the layout or the process step |

**Non-example:** a company starts selling dies with one faulty section as a cheaper model. Its sellable count rises, but this is *binning*, not yield learning. No cause of failure was removed, and $D$ did not change.

### Exit Check

Answer from memory before opening each box.

> [!question] 1. Mechanism recall  
> Why does a yield learning curve usually improve fast early and slowly later? Why does cost per good die show this so sharply?

> [!check]- Answer & Why  
> The most frequent causes are the easiest to notice and are fixed first. Rarer causes take more wafers and more loops to find.
>
> Cost equals wafer cost divided by good dies. When good dies are few, adding some multiplies the count and cuts cost steeply. When most dies already work, the same effort adds little in proportion.

> [!question] 2. Discrimination  
> Name the likely defect type in each case.
>
> - A: Failed dies lie in a curved streak across several wafers.
> - B: The same small block fails in many dies, and cleaning the factory has not helped.
> - C: Isolated failures appear in different places on every wafer.

> [!check]- Answer & Why
>
> - **A: clustered.** The failures are tied to each other in space. A repeated streak suggests a local cause, such as contact from a handling machine.
> - **B: design-related.** The failure follows the layout, and cleaning mainly removes random particles.
> - **C: random.** There is no visible link between locations, which is the situation the simple formula assumes.
>
> These are first diagnoses. Opening up failed dies is what confirms the cause.

> [!question] 3. Transfer: judge the pitch  
> "Our $D$ fell from 1.0 to 0.36 in six months. At that rate, our 2 cm² chip will yield 97% at month 24." What would you challenge?

> [!check]- Answer & Why  
> The arithmetic works: $1.0 \times 0.6^8 \approx 0.017$, and $e^{-0.034} \approx 0.97$. The assumptions are the weak part.
>
> - It extends the fast early rate for two years, although learning curves usually flatten.
> - It counts only random defects. A design-related weak spot could cap yield well below 97%.
> - It assumes enough wafers and engineering effort to keep completing loops.
>
> Ask for measured yield over more months, the die size used to estimate $D$, and wafer maps showing whether failures repeat in one place.

> [!question] 4. Spiral link: curves and cost  
> (a) If $D$ is multiplied by 0.6 each quarter and plotted on a logarithmic vertical axis against time, what shape appears?  
> (b) A $12,000 wafer has 300 gross dies and a **measured** yield of 40%. What is the cost per good die? Do you need the yield formula?

> [!check]- Answer & Why  
> (a) **A straight, downward-sloping line.** A constant ratio per step is a constant distance per step on a log axis. A flattening line would warn you that learning is slowing.
>
> (b) $12{,}000 / (300 \times 0.40) =$ **$100**. No formula is needed. A measured yield already includes random, clustered and design-related failures. The formula is for *predicting* yield, for instance for a die you have not built yet.

### Retention Anchors

**Primitives**

- **Yield learning curve:** yield or $D$ over time as failure causes are removed.
- **Time to volume production:** how long until large-scale output is acceptably affordable.
- **Clustered defects:** bunched failures.
- **Design-related defects:** failures tied to particular shapes in the layout.

**Causal edges**

- Find and fix causes → $D$ falls → yield rises → cost per good die falls.
- Larger die → lower early yield → usually later volume.
- Clustering → damage piles onto fewer dies → yield usually beats $e^{-AD}$.
- Design weak spot → yield ceiling that cleaning cannot lift.

**Refuted**

- "Launch yield is permanent." A yield is true as of a date.
- "$e^{-AD}$ is an exact law." It is a model of random, independent defects.

## Unaided: stress-test a yield claim

## Unaided: stress-test a yield claim

### Advance Organizer

**Where this sits.** Chapter 1 asks what a working chip really costs. You can already go from defects to yield to cost. This unit runs that chain backwards on someone else's claim: you are handed one percentage and must find out what it hides.

**Two refreshers:**

- **Sellable-chip cost:** the price of a wafer (the round slice that chips are made on) is shared among only the chips you can sell, so fewer good dies (individual chips cut from the wafer) means a higher cost for each.
- **Yield ramp:** defect density $D$ (killer defects per cm²) usually falls as a fab (chip factory) finds and fixes their causes, and the simple yield curve misses defects that bunch together or come from the design itself.

**Problem solved.** A company says, "Our yield is 90%." You will work out which facts are missing and how far the cost could move.

> [!question] Entry Prediction  
> Fab A reports 90% yield. Fab B reports 70% yield. Which fab has the cleaner process (lower $D$)?
>
> Commit to **A**, **B** or **cannot tell**, and write one sentence saying why.

> [!check]- Answer & Why  
> **Cannot tell** from these numbers.
>
> Suppose A measured a small 50 mm² die and B a large 400 mm² die. Then A has $D \approx 0.21$ per cm² and B has $D \approx 0.09$ per cm². B is more than twice as clean. If B built A's small die, the simple curve gives about 96% yield.
>
> **Why:** a larger die is a bigger target. Yield mixes together how dirty the factory is and how large the die is.

### Concrete-to-Abstract Model

#### Concrete: one factory, two die sizes

A fab gets 90% yield on a 50 mm² die. You want it to build your 400 mm² die, which has the area of 8 of those small ones.

Think back to building the yield curve from tiny squares. Your die works only if **all 8 patches** escape a killer defect. If defects land independently, the chances multiply:

$$
0.9^8 \approx 0.43
$$

The factory is the same, but the yield drops from 90% to about 43%.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 270" width="100%" role="img" aria-label="A 50 square millimetre die with 90 percent yield beside a 400 square millimetre die made of eight such patches with about 43 percent yield">  
 <title>One factory, two die sizes (svg_diagram)</title>  
 <g fill="currentColor" font-family="sans-serif" font-size="14" text-anchor="middle">  
 <text x="260" y="20" font-size="15">One factory, two die sizes (svg_diagram)</text>  
 <rect x="80" y="80" width="40" height="80" fill="none" stroke="currentColor" stroke-width="2" />  
 <text x="100" y="125">0.9</text>  
 <text x="100" y="185">50 mm²</text>  
 <text x="100" y="205">yield 90%</text>  
 <text x="200" y="110">8 times</text>  
 <text x="200" y="130">the area →</text>  
 <rect x="290" y="40" width="160" height="160" fill="none" stroke="currentColor" stroke-width="2" />  
 <path d="M330 40V200 M370 40V200 M410 40V200 M290 120H450" fill="none" stroke="currentColor" stroke-width="1" />  
 <text x="310" y="85">0.9</text><text x="350" y="85">0.9</text><text x="390" y="85">0.9</text><text x="430" y="85">0.9</text>  
 <text x="310" y="165">0.9</text><text x="350" y="165">0.9</text><text x="390" y="165">0.9</text><text x="430" y="165">0.9</text>  
 <text x="370" y="225">400 mm² = 8 patches</text>  
 <text x="370" y="247">0.9⁸ ≈ 43% yield</text>  
 </g>  
</svg>

#### Representational: the rule behind the picture

To move a yield from the measured die to your die, use the area ratio as the exponent:

$$
Y_{\text{yours}} = Y_{\text{measured}}^{\,A_{\text{yours}}/A_{\text{measured}}}
$$

A ratio below 1 works too. Use your calculator's $x^y$ key.

To get the factory's defect density itself:

$$
D = \frac{-\ln Y}{A}
$$

Here $A$ is die area in cm² (100 mm² = 1 cm²), and $Y$ is yield as a decimal. The `ln` key answers "$e$ raised to what power gives this number?"

#### Abstract: claim anatomy

**Claim anatomy** means splitting a claim into three parts:

| Part | Question it answers | For a yield claim |
| --- | --- | --- |
| **Metric** | What exactly is counted, out of what? | Which dies count as "good": flawless only, repaired using spare circuits, or also partly working dies sold cheaper (binning)? |
| **Baseline** | Compared with what? | Last quarter? A rival? A target? Was it the same die? |
| **Conditions** | When was it true? | Die size, date, which wafers (all, or the best ones), which design |

A **missing-assumption audit** means finding the blanks in those three parts, filling each with a plausible value that you label as your assumption, and recomputing to see whether the conclusion survives.

```mermaid
flowchart TD
    C["Claim: our yield is 90%"] --> M["Metric: what counts as good?"]
    C --> B["Baseline: compared with what?"]
    C --> K["Conditions: die size, date, wafers"]
    M --> F["Mark every blank"]
    B --> F
    K --> F
    F --> A["Assume plausible values and label them"]
    A --> R["Recompute yield, then cost per good die"]
    R --> O["Report a range and the most useful question"]
```

**Invariant (the thing that stays true):** a yield percentage describes a particular die, made in a particular factory, at a particular time, under a particular meaning of "good." Change any of these and the number can change.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: "Our yield is 90%"

A fictional company, Harbor Fab, makes this claim. You plan a 400 mm² chip. For illustration, a 300 mm wafer costs $10,000 and holds about 143 whole dies of your size after edge loss.

$$
\text{wafer cost per good die} = \frac{\text{wafer price}}{\text{gross dies} \times \text{yield}}
$$

This covers only the wafer's share. Testing, packaging and one-time costs come on top.

**Step 1: Find the blanks.** *Why:* you cannot choose assumptions until you know what is unstated.  
The metric is "yield," with "good" undefined. There is no baseline. Die size, date and wafers are all missing.

**Step 2: Set a reference case.** *Why:* you need a fixed point for comparison.  
Assume your die size, flawless dies only, measured today. Then $143 \times 0.90 = 128.7$ good dies, or about **$78** each.

**Step 3: Change one blank at a time.** *Why:* this shows which blank matters most.

| Assumption changed | Yield of fully working 400 mm² dies | Cost each |
| --- | --- | --- |
| None (reference) | 90% | $78 |
| Die size: measured on 600 mm² | $0.9^{400/600} \approx 93\%$ | $75 |
| Die size: measured on 50 mm² | $0.9^{8} \approx 43\%$ | $162 |
| Definition: 90% includes cut-down dies; only 70% are flawless | 70% | $100 |
| Date: 90% is a future target; $D$ today is twice as high | $0.9^{2} = 81\%$ | $86 |

**Step 4: Check the model's limits.** *Why:* the conversion assumes random, independent defects. If defects cluster, the two die-size estimates both move back toward 90%. If some failures come from Harbor's own chip design, they may not carry over to yours.

**Step 5: Report.** *Why:* a range with a next question is something a buyer can act on.  
"Under these assumptions, the wafer cost per fully working die runs from about $75 to $162. First ask what die area the 90% was measured on." Blanks can also stack, so $162 is not a guaranteed worst case.

#### Faded practice: your turn

> [!question] Finish the audit  
> A supplier says, "Our yield is 81%." You want a 200 mm² die. A wafer costs $10,000 and holds 306 whole dies of this size.
>
> Assume "good" means flawless and the figure is current. The die size is unknown.
>
> - **Case A (done):** measured on 100 mm². Your die is 2 patches, so $Y = 0.81^2 \approx 65.6\%$.
> - **Case B (yours):** measured on 400 mm². Find $Y$.
> - **Then:** find the cost per good die in both cases.

> [!check]- Answer & Why  
> **Case B:** your die is half the measured area, so $Y = 0.81^{0.5} = 90\%$. Check: two of your dies make one 400 mm² area, and $0.9 \times 0.9 = 0.81$.
>
> **Case A cost:** $10{,}000 / (306 \times 0.656) \approx$ **$50**.
>
> **Case B cost:** $10{,}000 / (306 \times 0.90) \approx$ **$36**.
>
> **Why they differ:** an 81% result on a large die shows a cleaner factory than 81% on a small one. Case A costs about 37% more than case B, even though the quoted percentage is identical.

#### Misconception repair: "A single yield percentage is meaningful on its own"

It feels meaningful because 90 sounds like a good exam score. But an exam score means little if you do not know how hard the exam was.

Consider: "We improved yield from 70% to 90%." Now add the conditions:

|  | Die area | Yield | $D$ per cm² |
| --- | --- | --- | --- |
| Last year | 200 mm² | 70% | 0.18 |
| This year | 50 mm² | 90% | 0.21 |

Yield rose by 20 percentage points while the factory got **dirtier**. This year's process, building last year's die, would give $0.9^4 \approx 66\%$, which is below 70%.

The smaller die may well be cheaper to make. That still does not show the factory improved, and a cheaper, smaller chip may not do the same job.

**Repair rule:** before reacting to a yield number, ask for **die size, date and definition**. Before reacting to an *improvement*, ask whether all three stayed the same.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In two or three sentences, explain to a friend why "90% yield" alone cannot tell you how clean a factory is.

> [!check]- Answer & Why  
> A good answer contains this chain: a die fails if a killer defect lands on a vulnerable part of it. A bigger die offers more area to hit, so the same $D$ gives a lower yield. The same 90% can therefore come from a small die in a dirtier factory or a large die in a cleaner one.
>
> **Why it matters:** "bigger dies yield less" states the pattern. Linking area, the chance of a hit and the unknown $D$ explains it.

> [!question] 2. Apply it to an investor slide  
> "Yield rose from 60% to 80%, so our chip cost fell 25%."
>
> A footnote and follow-up give you these facts:
>
> - Both years use a 400 mm² die, 143 whole dies per wafer and a $10,000 wafer.
> - Last year's 60% were all flawless dies, sold at $200 each.
> - This year's 80% is 55% flawless dies at $200, plus 25\% cut-down dies at $100.
>
> Does the claim hold? Calculate what you need, then name one thing still missing.

> [!check]- Answer & Why
>
| Measure per wafer | Last year | This year | Change |
| --- | --- | --- | --- |
| Cost per sellable die, any grade | $117 | $87 | 25% lower |
| Wafer price ÷ flawless dies | $117 | $127 | 9% higher |
| Sales revenue | $17,160 | $19,305 | 12.5% higher |
>
> **Verdict:** the 25% figure is correct only if a cut-down die counts the same as a flawless one. It sells for half as much. The share of flawless dies actually **fell** from 60% to 55%.
>
> The business may still be better off, since each wafer brings in more money, provided all those dies find buyers. The middle row charges the whole wafer to flawless dies and ignores income from cut-down ones, so read it as a measure of flawless output, not of profit.
>
> **Still missing (any one):** the measurement dates, whether all wafers or only the best were counted, whether the design changed, or whether testing and packaging costs changed.

### Retention Anchors

**Core primitives**

- **Claim anatomy:** metric, baseline, conditions.
- **Missing-assumption audit:** mark blanks, assume values openly, recompute, report a range.
- **Three first questions:** die size? date? definition of "good"?

**Causal edges**

- Larger die → more area to hit → lower yield at the same $D$.
- Later in the ramp → usually lower $D$ → higher yield.
- Looser definition of "good" → higher percentage, without any more flawless dies.
- Lower yield → wafer price shared by fewer dies → higher cost per good die.

**Boundary conditions**

- The area-exponent rule is an estimate for random, independent defects.
- Clustered defects and design-related failures can break it.
- Cost per good die is not the full cost of a sellable chip, and it is not profit.

## Chapter 1 Synthesis: The Yield Wall: What a Working Chip Really Costs

The chapter in one line: **you pay for the whole wafer, but you earn only from the dies you can sell.**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Die area A"] --> G["Gross dies per wafer"]
    W["Round wafer and edge loss"] --> G
    A --> H["Average killer defects per die: A x D"]
    D["Defect density D"] --> H
    R["Ramp: causes found and fixed"] -->|lowers| D
    H --> Y["Simple yield estimate: e to the power of -AD"]
    C["Clustered defects"] -->|usually raises yield above estimate| AY["Actual flawless yield"]
    Y --> AY
    S["Design weak spot"] -->|caps| AY
    AY --> SY["Sellable yield"]
    F["Spares and binning"] -->|rescue dies| SY
    F -->|spares add area| A
    G --> N["Sellable dies per wafer"]
    SY --> N
    P["Wafer price"] --> K["Cost per sellable die"]
    N --> K
    Q["Claim audit: die size, date, meaning of good"] -.tests.-> SY
```

Larger area hurts twice: fewer dies fit on the wafer, **and** a smaller fraction of them work.

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | What goes wrong if you mix them |
| --- | --- | --- | --- |
| **Gross dies** vs **sellable dies** | Asking how many rectangles fit | Working out cost per chip | Cost looks far too low |
| **Flawless yield** vs **sellable yield** | Judging how often dies escape killer defects | Counting everything you can sell, including rescued dies | A looser definition looks like a cleaner factory |
| **Defect density $D$** vs **yield $Y$** | Comparing how clean two processes are | Predicting the working share for one die size | A small-die line looks better only because its die is small |
| **Spare** vs **binning** | An extra block can replace a failed one | A die with a disabled part can sell as a lesser product | You count extra area that isn't there, or income with no buyer |
| **Random** vs **clustered defects** | Hits land independently: use $e^{-AD}$ as the estimate | Hits bunch together: check measured data | The simple curve usually predicts too low a yield |
| **Random defects** vs **design weak spot** | Cleaning the line should help | Failures follow particular layout shapes | You spend on cleaning while yield stays capped |
| **Launch yield** vs **mature yield** | Planning early volume and cost | Planning after causes have been removed | A dated number gets treated as permanent |

### Interleaved Practice Set

> [!question] 1. "Four times the silicon, four times the cost"  
> A 300 mm wafer costs $10,000 and $D = 0.2$ killer defects per cm². A colleague says a 400 mm² die will cost four times as much per good die as a 100 mm² die. Test the claim. Assume no spares or binning, use
>
> $$
> \text{Gross dies} \approx \frac{\pi (d/2)^2}{A} - \frac{\pi d}{\sqrt{2A}}
> $$
>
> and round gross dies down.

> [!check]- Answer & Why
>
|  | 100 mm² | 400 mm² |
| --- | --- | --- |
| Gross dies | 640 | 143 |
| Yield $e^{-AD}$ | $e^{-0.2} \approx 81.9\%$ | $e^{-0.8} \approx 44.9\%$ |
| Good dies (average) | about 524 | about 64 |
| Cost per good die | about $19.08 | about $155.63 |
>
> The ratio is about **8.2 times**, not 4. Gross dies fall by about 4.5 times because of edge loss, and yield falls by another factor of about 1.8. The two effects multiply.

> [!question] 2. Which line is cleaner?  
> Line A reports 90% yield on a 100 mm² die. Line B reports 75% on a 400 mm² die. A manager picks Line A as the cleaner one. Do you agree? State what you must assume.

> [!check]- Answer & Why  
> **No. On these figures, Line B is cleaner.** Rearrange $Y = e^{-AD}$ to get $D = -\ln Y / A$.
>
> - Line A: $D = -\ln(0.90)/1 \approx 0.105$ per cm²
> - Line B: $D = -\ln(0.75)/4 \approx 0.072$ per cm²
>
> At 100 mm², Line B would be expected to yield $0.75^{1/4} \approx 93\%$.
>
> **Assumptions:** both figures count flawless dies, both are from comparable dates, and defects are random and independent. If either figure includes binned dies, the comparison is not valid.

> [!question] 3. Is the spare worth it?  
> A wafer costs $9,000. A spare block makes the die larger, so fewer dies fit.
>
| Design | Gross dies | Sellable yield at launch | Sellable yield when mature |
| --- | --- | --- | --- |
| No spare | 200 | 50% | 90% |
| With spare | 180 | 70% | 92% |
>
> Which design gives the lower cost per sellable die at each stage?

> [!check]- Answer & Why
>
| Design | Launch | Mature |
| --- | --- | --- |
| No spare | $9,000 ÷ 100 = **$90.00** | $9,000 ÷ 180 = **$50.00** |
| With spare | $9,000 ÷ 126 = **$71.43** | $9,000 ÷ 165.6 = **$54.35** |
>
> The spare **wins at launch and loses when mature**. Early on, there are many dies to rescue. Later, there are few, but every wafer still gives up 20 die positions to the extra area. Switching designs may bring its own one-time cost, so decide using the expected volume at each stage.

> [!question] 4. Two surprises on the factory floor  
> **(a)** A line yields 82% on 100 mm² dies. On the same line, 400 mm² dies yield 55%. What did the simple model predict, and what might explain the gap?
>
> **(b)** On another product, engineers halve the particle defect density, yet yield barely moves. Failures keep appearing at the same layout shape. What should they do?

> [!check]- Answer & Why  
> **(a)** The prediction is $0.82^4 \approx 45\%$. The measured 55% is higher. **Clustering** is a likely explanation: several defects pile onto the same die, so fewer dies are hit overall. Check the defect locations before concluding this, and confirm that "good" means the same thing for both products.
>
> **(b)** This points to a **design-related failure**. Change the layout shape, or the process step that struggles to print or build it. More cleaning lowers random defects but does not remove this cause.

### Novel Transfer Challenge

> [!question] The television panel line  
> A factory cuts display panels from rectangular glass sheets measuring 1.5 m × 1.8 m. Each sheet costs $900 to process. The sheet can be cut, with no waste, into either:
>
> - **2 large panels** of 1.35 m² each, or
> - **6 small panels** of 0.45 m² each.
>
> Killer defects (a break that ruins the whole panel) average 0.4 per m², landing randomly and independently.
>
> 1. Find the cost per good panel for each size.
> 2. A redundant wiring design would rescue 60% of otherwise dead panels. It raises the sheet cost to $1,000 and does not change how many panels fit. For which size does it matter?
> 3. A supplier claims "95% yield on large panels." What do you ask?

> [!check]- Answer & Why  
> **1. Without redundancy**
>
|  | Large | Small |
| --- | --- | --- |
| Yield | $e^{-0.54} \approx 58.3\%$ | $e^{-0.18} \approx 83.5\%$ |
| Good panels per sheet | about 1.17 | about 5.01 |
| Cost per good panel | about $772 | about $180 |
>
> The large panel has 3 times the area but costs about **4.3 times** as much per good panel. You don't need the round-wafer edge term here, because these rectangles fill the sheet exactly.
>
> **2. With redundancy**
>
> Sellable yield = clean share + 60% of the dead share.
>
|  | Large | Small |
| --- | --- | --- |
| Sellable yield | about 83.3% | about 93.4% |
| Cost per sellable panel | about $600 | about $178 |
>
> It saves about $172 per large panel but only about $1 per small panel. Redundancy pays when there is enough failure to rescue. The small-panel gain is so slim that a slightly lower rescue rate would erase it.
>
> **3. Questions for the supplier**
>
> - **What size?** Is "large" the same 1.35 m²?
> - **What date?** Is this launch, mature or a forecast?
> - **What counts as good?** Does it include repaired or lower-grade panels?
>
> At $D = 0.4$, even the redundant design reaches only about 83%. A flawless yield of 95% would need $D \approx 0.038$ per m², roughly a tenth of yours. That is possible on a different line, but it needs evidence.
>
> **What carries over:** area, defect density, rescue methods and the definition of "good" still drive cost. The wafer's shape formula does not carry over.


# What Shrinking Buys: Switches, Power, Wires and Node Names

## A switch with no moving parts

## A switch with no moving parts

### Advance Organizer

Chapter 1 asked how many dies on a wafer work. Chapter 2 asks what you gain by making the parts on a die smaller. Before you can judge that, you need to know what the main part is and what it does.

That part is the **transistor**, a switch operated by a voltage instead of a finger. A processor contains billions of them.

| Layer of the story | Question it answers |
| --- | --- |
| Material | Why silicon? |
| Switch | How can a voltage open or close a path? |
| Decision | How do switches answer yes/no questions? |
| Chip | Why can one defect matter? |

**Refresher, charge and circuits:** voltage is the push on each unit of charge, current is the charge passing per second, and resistance links them through $V = I \times R$.

**Refresher, dead chips:** a killer defect is a flaw that stops a die from working, so a wafer usually carries some dies you cannot sell.

> [!question] Entry Prediction  
> A slab of silicon has two specially treated regions with a gap between them. A battery is connected across the two regions, and no current flows. A metal plate sits just above the gap, separated from the silicon by a thin layer of insulator (a material that does not let charge through). You put a positive voltage on the plate. What happens?
>
> - **A.** Nothing, because the insulator blocks any effect of the plate.
> - **B.** Current flows because charge passes from the plate into the gap.
> - **C.** Current flows although no charge crosses from the plate into the silicon.

> [!check]- Answer & Why  
> **C.** The insulator stops charge from crossing, but it does not stop the plate from pulling on charges on the other side. A balloon rubbed on your hair can pull on scraps of paper without touching them. The plate pulls electrons up into the gap, and those electrons form a path. The rest of this unit builds that picture.

### Intuition to Formalism (Concreteness Fading)

#### Start with a factory press

A press should come down only when the operator holds **both** buttons, one per hand, so that neither hand is under it. Wire the two buttons one after the other in a single path (**in series**) and the current needs both to be closed.

A doorbell with a front button and a back button works differently. Each button gets its own path (**in parallel**), so **either** one rings the bell.

A chip makes decisions the same way. The difference is that its switches are pressed by voltages that come from other switches. To see how, start with the material.

#### A material whose conduction you can set

A silicon atom has four outer electrons, and each one is tied up in a bond with a neighbour. In very pure silicon at room temperature, heat frees only about one electron for every $5 \times 10^{12}$ atoms. It barely conducts.

**Doping** means adding a tiny, controlled amount of another element.

| Added element | Outer electrons | What it creates | Name |
| --- | --- | --- | --- |
| Phosphorus | 5 | One spare electron that is free to move | **n-type** (negative carriers) |
| Boron | 3 | One missing bond electron, called a **hole** | **p-type** (positive carriers) |

A hole moves when a neighbouring electron hops into it, leaving a new gap behind. It behaves like a moving positive charge. Doped silicon is still electrically neutral overall, because each added atom brings matching positive charge in its core.

A **semiconductor** is a material like this: its number of movable charges can be set over an enormous range, both by doping and by a nearby voltage.

**Worked example: how much does a trace of phosphorus do?** Silicon has about $5 \times 10^{22}$ atoms per cm³. Add one phosphorus atom per million silicon atoms.

1. Phosphorus atoms: $5 \times 10^{22} \div 10^6 = 5 \times 10^{16}$ per cm³.
2. Each gives about one free electron, so there are $5 \times 10^{16}$ free electrons per cm³.
3. Pure silicon has about $10^{10}$ per cm³.
4. The ratio is $5 \times 10^{16} \div 10^{10} = 5 \times 10^{6}$.

A one-in-a-million change in ingredients gives **five million times** more free electrons.

#### The transistor: source, gate, drain

Build two n-type regions into a piece of p-type silicon:

- The **source** is the n-type region that supplies electrons.
- The **drain** is the n-type region that collects them.
- The **gate** is a conducting plate above the gap between them, separated by an insulator only a few nanometres thick.

<!-- tapestry-visual:start id=ch02.it01.v1 -->
![Two transistor cross-sections. With the gate low, p-type silicon separates source from drain. With the gate high, a thin channel of electrons under the insulator connects them.](Attachments/ch02_it01_v1.jpg)
*The gate pulls electrons into a channel from across the insulator.*
<!-- tapestry-visual:end id=ch02.it01.v1 -->

|  | Gate at 0 V (**off**) | Gate high (**on**) |
| --- | --- | --- |
| Just under the thin insulator | Practically no free electrons | A thin layer of electrons, the **channel** |
| Source to drain | No path | Continuous path |
| Current when drain has a voltage | None (ideal model) | Flows |

In the off state, the borders between n-type and p-type silicon act as barriers that current does not cross at these voltages. Take that as a given rule here.

The channel appears once the gate voltage (compared with the source) passes a level called the **threshold voltage**, for example 0.4 V.

#### From switches to decisions

Now name the signals. A voltage near 1 V is **high**, written 1. A voltage near 0 V is **low**, written 0. **Ground** is the 0 V reference point. A 1 on a gate turns that transistor on.

Each circuit below has a 1 V supply, a resistor, an output point, and transistors leading to ground.

```mermaid
flowchart TB
    subgraph SER["Series: both needed"]
        S1["Supply 1 V"] --- R1["Resistor"]
        R1 --- O1["Output"]
        O1 --- A1["Transistor, gate = A"]
        A1 --- B1["Transistor, gate = B"]
        B1 --- G1["Ground 0 V"]
    end
    subgraph PAR["Parallel: either is enough"]
        S2["Supply 1 V"] --- R2["Resistor"]
        R2 --- O2["Output"]
        O2 --- A2["Transistor, gate = A"]
        O2 --- B2["Transistor, gate = B"]
        A2 --- G2["Ground 0 V"]
        B2 --- G2
    end
```

**Worked example: the series circuit.** Use a 10 kΩ resistor, and treat an on transistor as a plain wire and an off transistor as a break.

*Case A = 1, B = 0:*

1. A is on and B is off. **Why it matters:** a series path is broken by any one break.
2. No current flows through the resistor. **Why:** there is no route to ground.
3. The voltage lost across the resistor is $0 \times 10{,}000 = 0$ V. **Why:** $V = I \times R$.
4. The output stays at the supply's 1 V, so it reads **1**.

*Case A = 1, B = 1:*

1. Both are on, so the path to ground is complete.
2. The output is wired to ground, so it reads **0**.
3. The resistor now has the full 1 V across it: $I = 1 \div 10{,}000 = 0.0001$ A, or 100 µA. **Why the resistor is there:** it lets the output fall to 0 V without connecting the supply straight to ground.

| A | B | Path to ground? | Output |
| --- | --- | --- | --- |
| 0 | 0 | No | 1 |
| 0 | 1 | No | 1 |
| 1 | 0 | No | 1 |
| 1 | 1 | Yes | 0 |

The output is 0 only when A **and** B are 1. Engineers call this **NAND**, short for "not AND".

> [!question] Faded example: the parallel circuit  
> Take A = 0, B = 1.
>
> 1. Transistor states: A is off, B is on. *(given)*
> 2. Is there a path to ground? Why? **(you)**
> 3. What does the output read? **(you)**
> 4. Which of the four input cases gives an output of 1? **(you)**

> [!check]- Answer & Why  
> 2. **Yes.** In parallel, each transistor is its own route, so one break cannot block the other route.  
> 3. **0**, because the output is connected to ground through B.  
> 4. **Only A = 0, B = 0.** You need every route broken for the output to stay high. This is **NOR**, "not OR".

#### Flipping the answer

One transistor with the resistor gives **NOT**: input 1 pulls the output to 0, and input 0 leaves it at 1. Feed the NAND output into the gate of a NOT circuit and you get **AND**, which is what the press needs.

The press is a teaching model. A real safety control needs more, such as a way to detect a switch that has failed.

#### The abstract rule

- A transistor is a path whose open or closed state is set by the voltage on its gate.
- Series paths conduct only if **all** transistors are on.
- Parallel paths conduct if **any** transistor is on.
- In these resistor circuits, a conducting path gives output 0, so the result comes out inverted.
- One circuit's output voltage can drive the next circuit's gate. This is why simple decisions can be stacked into arithmetic and memory.

Real processors replace the resistor with more transistors of the opposite kind, which turn on when their gate is low. The series and parallel reasoning carries over.

### First-Principles Mechanism & Misconceptions

#### Why the gate works

The gate, the insulator and the silicon beneath form a **capacitor**: two charge-holding sides with a gap that charge does not cross.

1. The driving circuit puts positive charge on the gate.
2. That charge acts across the insulator. It pushes holes away from the surface and attracts electrons.
3. Electrons move in from the n-type source and drain, which have plenty.
4. Above the threshold, there are enough of them to join source to drain.
5. A drain voltage then pushes electrons along the channel, from source to drain.

A thinner insulator puts the two sides closer, which raises the capacitance. The same gate voltage then gathers more channel charge.

#### Misconception 1: "A semiconductor is just a poor conductor"

> [!question] Predict  
> A toaster's heating wire is made of nichrome, a metal alloy that conducts much worse than copper. If you put an insulated gate on a thin film of it, could you switch it off and on?

> [!check]- Answer & Why  
> **Refute:** No. Nichrome resists because its free electrons are badly obstructed, not because it has few of them. A gate adds or removes only a tiny fraction of that crowd.
>
> Compare copper, a film 10 nm thick. It holds about $8.5 \times 10^{16}$ free electrons under each cm² of surface. A strong gate can shift about $10^{13}$, which is roughly **0.01%**. In lightly doped p-type silicon, that same amount of charge creates a channel where there were practically no free electrons.
>
> **Repair:** what defines a useful semiconductor is **control** over the number of carriers, not mediocre conduction.

#### Misconception 2: "Current from the gate flows into the channel to turn it on"

> [!question] Predict  
> Charge the gate of an on transistor, then cut the gate's wire. Assume a perfect insulator. Does the channel stay or vanish?

> [!check]- Answer & Why  
> **It stays.** The charge is trapped on the gate and keeps attracting electrons.
>
> **Refute:** if the channel depended on a flow from the gate, cutting the wire would end it.
>
> **Repair:** a brief current in the gate wire charges the gate, then stops. None of it passes through the insulator in this model. The channel's electrons come from the source and drain. The gate **controls** the current without **supplying** it.

#### Where the simple model stops

- An off transistor is treated here as carrying no current, and an on one as a perfect wire. Real devices are neither. An on transistor has some resistance, so a "0" output sits slightly above 0 V.
- Flips are treated as instant and free. The next unit puts a time and an energy on each one.
- A transistor can be broken. A killer defect might leave one **stuck on** or **stuck off**. In the series circuit, if A is stuck on, B alone controls the output. In the press, one hand could then be enough.

### Contrasting Cases

| Case | What a nearby control voltage does | Verdict |
| --- | --- | --- |
| n-type source and drain in p-type silicon | High gate creates an electron channel | Switch, on when gate is high |
| p-type source and drain in n-type silicon | Low gate (compared with source) creates a hole channel | Switch, on when gate is low |
| Copper strip | Changes carrier number very slightly | **Not** a switch: good conductor |
| Nichrome wire | Changes carrier number very slightly | **Not** a switch: poor conductor, still not a semiconductor |
| Glass between two contacts | Finds no practical supply of carriers to form a path | **Not** a switch: stays off |
| Wall light switch | Nothing, since a finger moves it | A switch, but another circuit's voltage cannot operate it |

The top two rows share the property that matters: a voltage changes the path from blocked to conducting.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> A gate goes from 0 V to 1 V. Explain, in order, how current comes to flow from drain to source. State where the channel electrons come from.

> [!check]- Answer & Why  
> The gate charges up, acts across the insulator, pushes holes away and attracts electrons. Electrons arrive **from the source and drain** and form a channel once the threshold is passed. A drain voltage then drives electrons from source to drain, which is conventional current from drain to source. A complete answer never has charge crossing the insulator.

> [!question] 2. Discrimination  
> Materials X and Y carry the same small current at the same voltage. Adding one part per million of a chosen impurity raises X's current about a million times and barely changes Y's. Which behaves like a semiconductor?

> [!check]- Answer & Why  
> **X.** Both started as poor conductors, so that fact cannot separate them. X's carrier number can be changed enormously, which is the property a switch needs.

> [!question] 3. Novel transfer  
> In a warning-lamp circuit, transistors A and B are in series. Transistor C is in parallel with that pair. All sit between the output and ground, with a resistor to the supply.
>
> (a) When is the output 0?  
> (b) What is the output for A = 1, B = 0, C = 0?  
> (c) A defect leaves A stuck on. Which input case now gives a wrong output?

> [!check]- Answer & Why  
> (a) When **(A and B) are both 1, or C is 1**. Either route to ground is enough.  
> (b) **1**. The A–B route is broken at B, and the C route is broken at C.  
> (c) **A = 0, B = 1, C = 0.** It should give 1 but gives 0, because the stuck A lets B complete the path alone. When C = 1 the output is already 0, and when B = 0 the pair is still broken.

> [!question] 4. Audit a claim  
> A pitch says: "Our new material carries 10 times more current than silicon when on, so it makes a better transistor." Name what is missing.

> [!check]- Answer & Why  
> The most basic gap is the **off state**: can a gate actually stop the current? A material that always conducts well is a wire, not a switch. Also ask for the gate and drain voltages used, the silicon device it was compared with (size included), and whether it can be made in huge numbers with a workable defect density. "10 times" means little without a baseline and conditions.

> [!question] 5. Spiral link: charge, voltage, current  
> (a) A circuit has a 1.0 V supply and a 20 kΩ resistor. What current flows when the path to ground is complete?  
> (b) A gate has a capacitance of $1 \times 10^{-16}$ F, an illustrative size. How many electrons' worth of charge does it hold at 1.0 V? One electron carries $1.6 \times 10^{-19}$ C.

> [!check]- Answer & Why  
> (a) $I = V \div R = 1.0 \div 20{,}000 = 5 \times 10^{-5}$ A, or **50 µA**.  
> (b) Charge = capacitance × voltage $= 1 \times 10^{-16}$ C. Dividing by $1.6 \times 10^{-19}$ gives **625 electrons**. On a positive gate, this means about 625 electrons have been drawn *off* the plate. A very small amount of charge can do the controlling.

### Retention Anchors

**Primitives**

- **Semiconductor:** a material whose number of movable charges can be set over a huge range.
- **Doping:** trace additions that give free electrons (n-type) or holes (p-type).
- **Transistor:** source and drain joined or separated according to the gate voltage.
- **Threshold voltage:** the gate level at which the channel forms.
- **Logic from switches:** series means all, parallel means any.

**Causal edges**

- Gate voltage → charge on gate → pull across insulator → channel → current can flow.
- Series or parallel wiring → which inputs complete a path → output 0 or 1.
- One output → next gate → larger decisions.
- Killer defect → stuck transistor → possible wrong answer.

**Refuted**

- ✗ "A semiconductor is just a poor conductor." ✓ Its conduction can be controlled.
- ✗ "Gate current feeds the channel." ✓ The gate acts across an insulator, and the source and drain supply the electrons.

## What one flip costs in time and energy

## What one flip costs in time and energy

### Advance Organizer

**Where you are:** Chapter 2 of 9. You have met the transistor as a switch with no moving parts. This unit attaches a **time** and an **energy** to each use of that switch.

**Two refreshers:**

- **Charge, energy, power, heat:** a capacitor is a bucket for charge, energy is measured in joules, power is joules per second, and current pushed through a resistance makes heat.
- **The switch:** a voltage on the gate controls whether current can pass between source and drain, and switches wired together make logic.

**Problem solved:** when a pitch says "faster" or "lower power", you can ask which physical quantity changed and what it cost elsewhere.

> [!question] Entry Prediction  
> A block of logic has its supply lowered from 1.0 V to 0.8 V, a 20% cut. Commit to an answer for each:
>
> 1. Does each switch change its output sooner, later, or in the same time?
> 2. Does the energy per change fall by less than 20%, exactly 20%, or more?
> 3. If all changes stop but the supply stays connected, is the power zero?

> [!check]- Answer & Why
>
> 1. **Later**, for typical chip switches. Less charge has to move, but the current that moves it drops by an even larger fraction.
> 2. **More than 20%.** Voltage counts twice in the energy, so it falls by 36%.
> 3. **No.** A switch that is "off" still lets a little current through.

### Concrete-to-Abstract Model

#### A grounded case

Picture a camera controller in a sealed box above a bottling line (an illustrative case). The box runs warmer when the chip processes more images per second. It also stays slightly warm when the line stops and the chip is doing no work. So there are two kinds of spending: one for **doing things**, one for **being powered**.

#### Inside one stage

Call one **stage** a pair of switches that drives one output. The upper switch connects the output to the supply, and the lower switch connects it to **ground** (the 0 V reference). Normally one is on and the other off.

The output feeds the gates of later switches through a thin metal strip. Together they act as one bucket for charge, called the **load capacitance** $C$. A **flip** is the output changing from empty to full, or from full to empty.

```mermaid
flowchart TD
    S["Supply at voltage V"] -->|"filling: supply gives C × V²"| U["Upper switch, on while filling<br/>half the energy becomes heat here"]
    U -->|"charge Q = C × V arrives at current I"| N["Output: load capacitance C<br/>stores half the energy"]
    N -->|"emptying: the same charge leaves"| L["Lower switch, on while emptying<br/>stored half becomes heat here"]
    L --> G["Ground, 0 V"]
    S -.->|"small leak through the switch pair, even with no flips"| G
```

#### Time for one flip

The bucket needs charge $Q = C \times V$. Current is charge per second, so the time is charge divided by current:

$$
t \approx \frac{C \times V}{I}
$$

This is the **switching delay**. A bigger bucket or a higher fill level takes longer, and a stronger current takes less time.

#### Energy for one flip

The supply pushes all the charge $Q$ out at the full voltage $V$, so it spends $Q \times V = CV^2$. The bucket's voltage rises from 0 to $V$, averaging $V/2$, so the bucket ends up holding only $\tfrac{1}{2}CV^2$.

The other $\tfrac{1}{2}CV^2$ became heat in the upper switch. When the bucket empties, the stored half becomes heat in the lower switch.

$$
E_{\text{fill and empty}} = CV^2
$$

Current $I$ does not appear. A stronger current finishes sooner but produces the same heat per flip.

#### From one flip to power

A **clock** is a steady beat that paces the chip. Its frequency $f$ is in **hertz** (Hz), meaning beats per second. Not every output changes on every beat, so let $\alpha$ (the **activity factor**) be the fraction of beats on which a stage does one fill, later followed by one empty.

**Switching power** is energy per fill-and-empty times how often it happens:

$$
P_{\text{sw}} = \alpha \times C \times V^2 \times f
$$

**Leakage power** comes from the small current $I_{\text{leak}}$ that gets past an off switch:

$$
P_{\text{leak}} = V \times I_{\text{leak}}
$$

Clock frequency does not appear in leakage power.

#### The link between delay and clock

Stages often work in a chain, each waiting for the one before. The whole chain must finish within one beat:

$$
\text{stages in chain} \times t \le \frac{1}{f}
$$

### Worked → Faded Practice + Misconception Repair

#### Worked example: a block at 1.0 V

All values are made-up round numbers. Small-unit prefixes: **femto** (f) is $10^{-15}$, **pico** (p) is $10^{-12}$, and **nano** (n) is $10^{-9}$.

| Quantity | Value |
| --- | --- |
| Load per stage, $C$ | 2 fF |
| Supply, $V$ | 1.0 V |
| Current while flipping, $I$ | 50 µA |
| Leak current per stage, $I_{\text{leak}}$ | 20 nA |
| Longest chain | 20 stages |
| Stages in block | 10 million |
| Activity factor, $\alpha$ | 0.1 |
| Clock, $f$ | 1.0 GHz ($10^9$ beats per second) |

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Charge | $2\text{ fF} \times 1.0\text{ V} = 2\text{ fC}$ | Find how much must move (C here is coulombs, the unit of charge) |
| 2. Delay | $2\text{ fC} \div 50\text{ µA} = 40\text{ ps}$ | Charge ÷ rate gives time |
| 3. Chain | $20 \times 40 = 800\text{ ps}$ | A 1 GHz beat lasts 1000 ps, so it fits. The limit is 1.25 GHz |
| 4. Energy | $2\text{ fF} \times (1.0)^2 = 2\text{ fJ}$ | Heat from one fill and empty |
| 5. Switching | $0.1 \times 2\text{ fJ} \times 10^9 = 0.2\text{ µW}$ per stage, **2.0 W** for the block | Count how often the energy is spent |
| 6. Leakage | $1.0 \times 20\text{ nA} = 20\text{ nW}$ per stage, **0.2 W** for the block | Every powered stage leaks |
| 7. Total | **2.2 W** | The two costs add |

#### Same block at 0.8 V

At this voltage, suppose measurement gives $I = 32$ µA and $I_{\text{leak}} = 15$ nA.

The current falls because a gate must reach a certain level before its switch turns on well, and the current depends on how strongly the gate is driven beyond that level. Lowering the supply weakens that drive. Here a 20% voltage cut costs 36% of the current.

| Result | 1.0 V | 0.8 V |
| --- | --- | --- |
| Delay per stage | 40 ps | $2 \times 0.8 \div 32\text{ µA} \to$ 50 ps |
| Fastest clock for 20 stages | 1.25 GHz | 1.0 GHz |
| Switching power at 1.0 GHz | 2.0 W | $2.0 \times 0.8^2 = 1.28$ W |
| Leakage power | 0.2 W | $0.8 \times 15\text{ nA} \times 10^7 = 0.12$ W |
| Total at 1.0 GHz | 2.2 W | 1.40 W |

Power fell by about 36%, and the spare speed disappeared. The block still meets 1 GHz, but with no margin.

#### Faded example: push the clock to 1.5 GHz

> [!question] Complete steps 2 to 4  
> At 1.2 V, suppose $I = 72$ µA and $I_{\text{leak}} = 27$ nA. Everything else matches the first table.
>
> 1. *(Done)* A 1.5 GHz beat lasts about 667 ps. At 1.0 V the chain needs 800 ps, so the voltage must rise.
> 2. Find the delay per stage at 1.2 V. Does the chain fit?
> 3. Find the switching power and leakage power.
> 4. Compare total power with 2.2 W. Is it 1.5 times as much?

> [!check]- Answer & Why  
> 2. $t = 2\text{ fF} \times 1.2\text{ V} \div 72\text{ µA} \approx 33.3$ ps. The chain takes about 667 ps, so it just fits, with no margin.  
> 3. Switching: $2.0 \times (1.2)^2 \times 1.5 = 4.32$ W. Leakage: $1.2 \times 27\text{ nA} \times 10^7 = 0.324$ W.  
> 4. The total is about 4.64 W, roughly **2.1 times** as much for 1.5 times the clock. The faster beat raises how often you pay, and the higher voltage needed to reach that beat raises the price of each payment.

#### Misconception repair

**"A switched-off transistor draws no power."** An off switch is a very poor path, but it is still a path. Stop the clock in the 1.0 V block and switching power drops to zero, while 0.2 W of leakage remains. Disconnecting the block's supply removes that leakage, although whatever the block was holding is usually lost unless saved first.

**"Lowering voltage saves power with no effect on speed."** The energy formula alone hides the cost. The delay formula contains both $V$ and $I$, and $I$ depends on $V$. In the example, the delay rose from 40 ps to 50 ps. A clock running at 1.2 GHz would have worked at 1.0 V and failed at 0.8 V.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Two stages have the same $C$ and $V$, but one supplies twice the current. Explain what happens to the time and the heat for one fill.

> [!check]- Answer & Why  
> The time halves because the same charge $CV$ moves at twice the rate. The heat stays at $\tfrac{1}{2}CV^2$ because it is the gap between what the supply gives ($CV^2$) and what the bucket keeps ($\tfrac{1}{2}CV^2$). Neither amount depends on how fast the charge moved.

> [!question] 2. Audit a new pitch  
> A vendor says: "Halve the clock on our motor-vibration monitor and you halve its energy use."
>
> The monitor uses the block above. Each second it has a job of 100 million beats, then stops its clock. The supply stays connected. It currently runs at 1.0 V and 1 GHz.
>
> 1. Compare energy per second at 1 GHz and 0.5 GHz, both at 1.0 V.
> 2. What happens at 0.5 GHz if the supply is also lowered to 0.8 V?
> 3. What further change would reduce leakage energy?

> [!check]- Answer & Why  
> At 1.0 V the whole block spends 2 nJ of switching energy per beat (2.0 W ÷ $10^9$ beats per second).
>
> 1. At **both** clock speeds, switching energy is $10^8 \times 2\text{ nJ} = 0.2$ J and leakage is $0.2\text{ W} \times 1\text{ s} = 0.2$ J, for **0.4 J**. The claim is false here. The slower clock halves switching *power*, but the job runs twice as long, and leakage lasts the full second either way.
> 2. Each stage now takes 50 ps, so the chain takes 1000 ps and fits easily in the 2000 ps beat. Switching energy is $0.2 \times 0.64 = 0.128$ J and leakage is 0.12 J, for **0.248 J**, a 38% saving. The slower clock helps because it *permits* a lower voltage.
> 3. Disconnect the supply after the job. At 0.8 V the job lasts 0.2 s, so leakage becomes $0.12 \times 0.2 = 0.024$ J and the total becomes 0.152 J. This assumes disconnecting and restarting cost nothing, which a real proposal would have to show.

### Retention Anchors

**Core primitives**

| Idea | Relation | Plain meaning |
| --- | --- | --- |
| Switching delay | $t \approx CV/I$ | Time to move the charge |
| Switching power | $P_{\text{sw}} = \alpha CV^2 f$ | Cost of doing things |
| Leakage power | $P_{\text{leak}} = V I_{\text{leak}}$ | Cost of being powered |

**Causal edges**

- Lower $V$ → much less switching energy, but less current → longer delay → lower maximum clock.
- Faster clock at the same $V$ → proportionally more switching power, if the chain still fits the beat.
- Faster clock that needs more $V$ → power rises faster than the clock.
- Longer powered time → more leakage energy.

**Boundary conditions**

- $CV/I$ is an estimate, since the current changes during a flip. It is most useful for comparing cases.
- $CV^2$ assumes the output swings fully between 0 and $V$. It omits a smaller loss while both switches are briefly partly on.
- Leakage current rises noticeably as a chip gets hotter.
- The model treats the load as a single capacitor and the connection to it as ideal.
- A nanometre figure in a roadmap does not by itself tell you $C$, $V$, $I$ or $I_{\text{leak}}$. Do not assume speed or power improves in proportion to it. Ask for the values and the test conditions.

**Next:** *The free lunch and why it ended* uses these quantities to examine what shrinking the switch buys.

## The free lunch and why it ended

## The free lunch and why it ended

For decades, shrinking a chip's switches gave **more switches and faster switches with no extra heat per square centimeter**. That was the free lunch. This unit shows why it was free and which ingredient ran out.

### Advance Organizer

You have seen how die size and defects set the cost of a good die, and what one switch flip costs in time and energy. Now you put *millions of flipping switches side by side* and ask whether the chip can stay cool.

Three refreshers:

- **Millimeters to nanometers:** 1 nm is a billionth of a meter, and shrinking a square's side to 0.7× shrinks its area to 0.7 × 0.7 ≈ 0.49×.
- **Percentages that compound:** repeated changes multiply, so doubling three times gives 8×, not 6×.
- **Cost of one flip:** delay is about $C \times V \div I$, and energy is about $C \times V^2$.

Here $C$ is capacitance (how much charge must be moved per volt), $V$ is voltage and $I$ is the current the switch can drive. Some books put ½ in the energy formula. It cancels in the ratios used here.

> [!question] Entry Prediction  
> A chip is redesigned so every length in each switch is 0.7× as long, and the voltage is also 0.7×. Twice as many switches now fit in each square centimeter, and each flips about 1.43× as often. Does the heat from each square centimeter **(a)** nearly triple, **(b)** double, **(c)** stay about the same, or **(d)** halve? Commit before reading on.

> [!check]- Answer & Why  
> **(c), about the same.** "Twice as many" and "1.43× as often" push heat up by about 2.9×. But each flip now costs only about 0.34× as much energy. $2.04 \times 1.43 \times 0.34 \approx 1.0$. If you picked (a), you probably counted the extra activity and missed the cheaper flips.

### Intuition to Formalism

#### Concrete: one square centimeter, before and after

These are round teaching numbers, not a real product.

| One square centimeter | Before | After one shrink |
| --- | --- | --- |
| Switch side length | 100 nm | 70 nm |
| Number of switches | 100 million | about 204 million |
| Average power per switch | 0.1 µW | about 0.049 µW |
| **Total heat** | **10 W** | **about 10 W** |

A µW is a millionth of a watt. The crowd of switches doubled, but each one draws half the power.

#### Representational: the ratio table (worked example)

Every entry is "new ÷ old". The recipe shrinks all lengths **and the voltage** by the same factor, 0.7. It is called **Dennard scaling**, after Robert Dennard, whose team at IBM described it in 1974.

| Step | Quantity | Ratio | Why |
| --- | --- | --- | --- |
| 1 | Length | 0.7 | The design choice |
| 2 | Area per switch | 0.49 | $0.7 \times 0.7$ |
| 3 | Switches per cm² | 2.04 | $1 \div 0.49$ |
| 4 | Voltage $V$ | 0.7 | Distances are 0.7×, so the voltage *per nanometer* stays the same and thin layers are not overstressed |
| 5 | Capacitance $C$ | 0.7 | Facing area falls to 0.49×, which lowers $C$. The gap also falls to 0.7×, which raises it. $0.49 \div 0.7 = 0.7$ |
| 6 | Current $I$ | 0.7 | A shorter path and thinner insulator help, the lower voltage hurts, and the net is 0.7 (taken from transistor physics) |
| 7 | Delay $CV/I$ | 0.7 | $0.7 \times 0.7 \div 0.7$ |
| 8 | Flips per second $f$ (clock) | 1.43 | $1 \div 0.7$ |
| 9 | Energy per flip $CV^2$ | 0.34 | $0.7 \times 0.7^2$ |
| 10 | Power per switch | 0.49 | $0.34 \times 1.43$ (energy × rate) |
| 11 | **Power per cm²** | **1.00** | $0.49 \times 2.04$ |

The **clock** is the chip's shared beat. A faster clock means more steps, and more flips, each second.

Row 11 is **power density**: watts per square centimeter. It matters because a cooler has to pull heat out *through the chip's surface*.

#### Abstract: the invariant rule

Let $s$ be the length ratio, $v$ the voltage ratio and $f$ the clock ratio. Multiply capacitance, voltage squared, clock and switch count:

$$
\text{power density ratio} = s \times v^2 \times f \times \frac{1}{s^2} = \frac{v^2 f}{s}
$$

If the clock takes the full speed-up, $f = 1/s$, and this becomes:

$$
\text{power density ratio} = \left(\frac{v}{s}\right)^2
$$

**Heat per area stays flat when voltage shrinks as much as length does.** This assumes the same fraction of switches flips each cycle, and it counts switching power only.

> [!question] Faded step: freeze the voltage  
> Lengths still shrink to 0.7×, but voltage stays put ($v = 1$). Assume the current is unchanged, so delay is still 0.7× and the clock can rise 1.43×. Fill in: energy per flip = ?, power per switch = ?, power per cm² = ?

> [!check]- Answer & Why  
> Energy per flip $= 0.7 \times 1^2 = 0.7$. Power per switch $= 0.7 \times 1.43 = 1.0$. Power per cm² $= 1.0 \times 2.04 \approx 2.04$.
>
> Each switch now draws **as much power as its bigger ancestor**, and you have packed in twice as many. Heat per area doubles with one shrink.

### First-Principles Mechanism & Misconceptions

#### Why the voltage could not keep falling

A transistor starts conducting when its gate voltage passes a turn-on level, called the **threshold voltage**. Its speed depends on how far the supply voltage sits *above* that level. So if you lower the supply and want to keep the speed, you must lower the threshold too.

The catch is that "off" is not perfectly off. Some current still seeps through, which is the leakage you met earlier. At room temperature, **each 0.1 V cut in threshold multiplies this seepage by roughly 10** (a round figure).

| Threshold voltage | Leakage, relative |
| --- | --- |
| 0.4 V | 1 |
| 0.3 V | 10 |
| 0.2 V | 100 |
| 0.1 V | 1,000 |

Think of a door with a weaker and weaker spring: it opens more easily, but it also stops staying shut.

This creates the **voltage floor set by leakage**. Below a certain threshold, the power wasted by "off" switches is too large to accept. The threshold stops falling, so the supply voltage largely stops falling with it. Around the mid-2000s, supply voltage stalled near 1 V. It has since crept down only to roughly 0.7–0.8 V in advanced logic.

**Boundary conditions**

- The floor is a trade-off, not one exact number. A battery sensor that can run slowly may choose a different voltage from a fast server.
- The steepness of the leakage ladder depends on temperature. Ordinary transistors at room temperature cannot do much better than 0.06 V per 10×.
- Later transistor shapes, with the gate wrapped further around the current path, control leakage better. They bought some voltage reduction but did not restore the old recipe.
- Leakage adds heat **on top of** the ratios in the tables above.

#### From voltage floor to power wall

```mermaid
flowchart TD
    A["Shrink the switches"] --> B["To stay cool, voltage should shrink too"]
    B --> C["Keeping speed then needs a lower threshold"]
    C --> D["Lower threshold: leakage multiplies"]
    D --> E["Voltage nearly stops falling"]
    A --> F["More switches per cm²"]
    E --> G["Flip energy falls less than before"]
    F --> H["Faster clock would raise heat per cm²"]
    G --> H
    H --> I["Cooling limit: the power wall"]
    I --> J["Hold the clock down, or keep parts idle"]
```

The **power wall** is the point where performance is limited by how much heat you can remove, rather than by how fast a switch can flip.

For scale, a kitchen hot plate putting 1,000 W into 200 cm² gives 5 W/cm². A large processor can average tens of watts per cm², with small hot spots far higher. Ordinary cooling runs out somewhere around the order of 100 W/cm².

#### Misconception 1: "Every shrink still keeps power density in check"

> [!question] Predict  
> A roadmap says: "Our next shrink is 0.7×, so heat per area stays flat, as it always has." What one number would you ask for?

> [!check]- Answer & Why  
> Ask for the **voltage ratio** (and then the clock ratio).
>
> **Refute:** heat stayed flat because of $v = s$, not because things got small. With $v = 1$ and the clock pushed, the ratio is 2.04.
>
> **Repair:** "A shrink keeps heat per area flat *only if* voltage, clock and switching activity together allow it."

#### Misconception 2: "Clock speeds leveled off because designers stopped trying"

> [!question] Predict  
> If switches can still be made to flip faster, why would a company decline to sell the faster clock?

> [!check]- Answer & Why  
> **Refute:** designers were pushing hard. Desktop clocks went from about 100 MHz in 1994 to 3.8 GHz in 2004, helped by both shrinking and design changes. In 2004 Intel dropped its announced 4 GHz Pentium 4. Since then, peak clocks have only crept to around 6 GHz. Enthusiasts using liquid nitrogen have passed 8 GHz, which shows that switches can go faster when heat is removed by extreme means.
>
> **Repair:** the limit is **heat that can be removed affordably**. Effort shifted toward several **cores** (complete processors on one chip) and toward doing more work per clock beat.

#### Misconception 3: "A smaller nanometer figure means proportionally faster and cheaper"

> [!question] Predict  
> A slide says "0.7× size, therefore 30% cheaper and 43% faster." Which part follows?

> [!check]- Answer & Why  
> **Neither follows from size alone.**
>
> **Refute:** the 43% speed-up assumed that delay falls and the chip can afford the heat. Cost depends on what a good die costs, which needs wafer cost, die area and yield.
>
> **Repair:** treat a size figure as a starting clue. Ask for voltage, clock, power, die area and yield.

### Contrasting Cases

| Case | Length $s$ | Voltage $v$ | Clock $f$ | Heat per cm² | Verdict |
| --- | --- | --- | --- | --- | --- |
| A. Dennard shrink | 0.7 | 0.7 | 1.43 | 1.00 | Free lunch |
| B. Voltage stuck, clock pushed | 0.7 | 1.0 | 1.43 | 2.04 | Runs into the wall |
| C. Voltage stuck, clock held | 0.7 | 1.0 | 1.00 | 1.43 | Still hotter |
| Non-example: same chip, clock turned down | 1.0 | 1.0 | 0.7 | 0.70 | Cooler, but nothing shrank |

Case C surprises many people: **holding the clock still is not enough**, if every new switch is kept busy.

To hold heat flat with $v = 1$, you need $f = s = 0.7$. Two shrunken copies of an old core fit in about the old area. At 0.7× clock each, they can do about $2 \times 0.7 = 1.4$ times the work, **but only if the job splits cleanly in two**. A job that cannot be split runs at 0.7× speed.

Across several shrinks, the differences compound:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 270" width="100%" role="img" font-family="sans-serif" font-size="11" fill="currentColor">  
<title>Heat per area across three shrinks (svg_diagram)</title>  
<text x="10" y="14" font-weight="bold">Heat per cm², start = 1 (svg_diagram)</text>  
<rect x="10" y="24" width="10" height="10" fill="`#4a90d9`" /><text x="25" y="33">A: Dennard</text>  
<rect x="110" y="24" width="10" height="10" fill="`#e0a030`" /><text x="125" y="33">C: clock held</text>  
<rect x="220" y="24" width="10" height="10" fill="`#d9534f`" /><text x="235" y="33">B: clock pushed</text>  
<line x1="30" y1="230" x2="470" y2="230" stroke="currentColor" />  
<rect x="50" y="210" width="24" height="20" fill="`#4a90d9`" /><rect x="76" y="210" width="24" height="20" fill="`#e0a030`" /><rect x="102" y="210" width="24" height="20" fill="`#d9534f`" />  
<rect x="160" y="210" width="24" height="20" fill="`#4a90d9`" /><rect x="186" y="201.4" width="24" height="28.6" fill="`#e0a030`" /><rect x="212" y="189.2" width="24" height="40.8" fill="`#d9534f`" />  
<rect x="270" y="210" width="24" height="20" fill="`#4a90d9`" /><rect x="296" y="189.2" width="24" height="40.8" fill="`#e0a030`" /><rect x="322" y="146.8" width="24" height="83.2" fill="`#d9534f`" />  
<rect x="380" y="210" width="24" height="20" fill="`#4a90d9`" /><rect x="406" y="171.6" width="24" height="58.4" fill="`#e0a030`" /><rect x="432" y="60" width="24" height="170" fill="`#d9534f`" />  
<g text-anchor="middle">  
<text x="62" y="206">1</text><text x="88" y="206">1</text><text x="114" y="206">1</text>  
<text x="172" y="206">1</text><text x="198" y="197">1.4</text><text x="224" y="185">2.0</text>  
<text x="282" y="206">1</text><text x="308" y="185">2.0</text><text x="334" y="142">4.2</text>  
<text x="392" y="206">1</text><text x="418" y="167">2.9</text><text x="444" y="56">8.5</text>  
<text x="88" y="247">start</text><text x="198" y="247">1 shrink</text><text x="308" y="247">2 shrinks</text><text x="418" y="247">3 shrinks</text>  
</g>  
</svg>

> [!question] Faded example: partial voltage scaling  
> A shrink has $s = 0.7$ and $v = 0.9$. (1) With the clock pushed 1.43×, what is the heat ratio? (2) What clock ratio would hold heat flat?

> [!check]- Answer & Why  
> (1) $(v/s)^2 = (0.9/0.7)^2 \approx 1.65$. Some voltage reduction helps, but not enough.
>
> (2) Set $v^2 f / s = 1$, so $f = s / v^2 = 0.7 / 0.81 \approx 0.86$. The clock would have to **fall** about 14%.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why supply voltage stopped shrinking. Then say how much leakage grows if the threshold falls from 0.3 V to 0.1 V.

> [!check]- Answer & Why  
> Keeping speed at a lower supply needs a lower threshold. A lower threshold makes "off" switches leak exponentially more, so the threshold and therefore the supply nearly stall. A 0.2 V drop is two steps of 10×, giving **100×**. The growth multiplies; it does not add.

> [!question] 2. Discrimination  
> Which statement is consistent with Dennard scaling, which has a gap, and which is not a shrink?
>
> - (a) "Lengths 0.7×, voltage 0.7×, clock 1.43×, same cooler."
> - (b) "Lengths 0.7×, voltage unchanged, clock 1.43×, same cooler."
> - (c) "Lengths unchanged, voltage 0.9×, clock unchanged."

> [!check]- Answer & Why  
> (a) is consistent: $v = s$, so the ratio is 1.
>
> (b) has a gap: the ratio is 2.04 if the same fraction of switches stays busy. The claim needs more cooling, less activity or a lower clock.
>
> (c) is not a shrink. It is a voltage reduction, with heat at $0.9^2 = 0.81$. It may be worthwhile, provided the switches remain fast enough at the lower voltage.

> [!question] 3. Novel transfer: the factory cabinet  
> A camera computer inspects parts inside a sealed factory cabinet. Its 1 cm² chip draws 10 W of switching power, and the cabinet can safely remove 12 W. A vendor offers a new chip of the same die area with $s = 0.7$, $v = 0.9$, about twice the switches, all as busy as before, and a 1.43× clock. Do you accept? What is the largest clock ratio that fits, and what has the estimate left out?

> [!check]- Answer & Why  
> **Do not accept as pitched.** Heat would be about $10 \times 1.65 = 16.5$ W, above 12 W.
>
> The allowed ratio is 1.2. From $v^2 f / s = 1.2$: $f = 1.2 \times 0.7 / 0.81 \approx 1.04$. Only about a 4% clock rise fits.
>
> Leakage was left out, so the real margin is probably smaller. Also ask how hot the factory floor gets, and what fraction of switches the inspection job really keeps busy. A less busy chip could make the pitch workable, but the vendor has to show it.

> [!question] 4. Spiral link: one switch, three situations  
> A switch side goes from 40 nm to 28 nm. The old values are $C = 1.0$ fF (femtofarad, $10^{-15}$ farad), $V = 1.0$ V and $I = 50$ µA. Find delay and energy for: the old switch; a Dennard shrink (all of $C$, $V$, $I$ at 0.7×); and a stuck-voltage shrink ($C$ at 0.7×, $V$ and $I$ unchanged). What is the area ratio?

> [!check]- Answer & Why
>
| Case | Delay $CV/I$ | Energy $CV^2$ |
| --- | --- | --- |
| Old | 20 ps | 1.0 fJ |
| Dennard | 14 ps | about 0.34 fJ |
| Voltage stuck | 14 ps | 0.70 fJ |
>
> A ps is a trillionth of a second, and an fJ is $10^{-15}$ joule. The area ratio is $28^2 / 40^2 = 0.49$.
>
> In this simplified model, both shrinks are equally fast. The stuck-voltage switch pays about **twice the energy per flip**, and that difference is the lost free lunch.

### Retention Anchors

**Primitives**

- **Dennard scaling:** lengths and voltage shrink together, so power per area stays flat.
- **Voltage floor:** lowering the threshold multiplies leakage, so voltage cannot keep falling freely.
- **Power wall:** removable heat per area limits performance.
- **Ratio rule:** heat per area $= v^2 f / s$.

**Causal edges**

- Lower threshold → much more leakage → voltage nearly stalls.
- Voltage stalls + more switches + faster clock → hotter chip.
- Heat limit → restrained clocks, more cores, or parts left idle.

**Refuted**

- "Every shrink keeps heat in check." Check the voltage, clock and activity.
- "Designers stopped trying for speed." They hit a heat limit and changed direction.
- "Smaller number means proportionally faster and cheaper." Size alone establishes neither.

**Next:** even where switches improve, wires and memory do not keep pace.

## Wires and memory don't keep up

## Wires and memory don't keep up

### Advance Organizer

You have seen that shrinking a transistor can make it switch faster, and that leakage and heat limit how far that goes. This unit adds two more limits:

1. The **wires** that connect transistors do not speed up when they get thinner.
2. Different kinds of **circuit** do not shrink by the same amount.

Together they explain why a roadmap can truthfully promise much better transistors while the finished chip improves far less.

**Three refreshers**

- **Charge, voltage, current, resistance:** current is charge moving per second, and $V = I \times R$.
- **Charge buckets:** a capacitance $C$ is like a bucket that holds charge $Q = C \times V$.
- **One flip:** switching takes about $C \times V \div I$ seconds, the charge to move divided by the rate of moving it.

> [!question] Entry Prediction  
> A new manufacturing generation makes every wire 0.7 times as wide and 0.7 times as tall. Transistors now switch in 0.7 times the old time. One signal wire must still cross 5 mm of chip.
>
> Does that wire's delay (a) fall to about 0.7 times, (b) stay about the same, or (c) roughly double? Write down a choice and one reason.

> [!check]- Answer & Why  
> **(c), roughly double.** The thinner wire has about half the cross-section, so about twice the resistance. It is still 5 mm long, and the charge needed to fill it is about the same. The same charge through twice the resistance takes about twice as long. If you chose (a), you applied the transistor's improvement to something that is not a transistor.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: filling a tank through a pipe

Picture two identical tanks filled from the same water supply, one through a wide pipe and one through a narrow pipe. The narrow one takes longer. The tank is no bigger; the water just arrives more slowly.

<!-- tapestry-visual:start id=ch02.it04.v1 -->
![Two equal tanks at the same moment: the one fed by a wide pipe is nearly full, the one fed by a narrow pipe is partly full.](Attachments/ch02_it04_v1.jpg)
*Same tank, narrower path, longer fill time.*
<!-- tapestry-visual:end id=ch02.it04.v1 -->

In this analogy the pipe is the wire, the water pressure is voltage, the water flow is current, the tank is the capacitance to be charged, and the fill time is the delay.

The analogy breaks in two places. A wire's "tank" is spread along the pipe itself, so a longer wire means more resistance **and** more to fill. Also, do not borrow numbers from plumbing: a wire's resistance goes exactly as one over its cross-section area, while water flow follows a different rule.

#### Representational: look at the wire end-on

The **cross-section** is the face you would see if you sliced across the wire: width times height.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 540 215" width="100%" role="img" aria-label="Wire cross-section before and after shrinking (svg_diagram)">  
<title>Wire cross-section before and after shrinking (svg_diagram)</title>  
<text x="270" y="20" text-anchor="middle" font-size="14" fill="currentColor">Wire seen end-on (svg_diagram)</text>  
<text x="130" y="50" text-anchor="middle" font-size="13" fill="currentColor">Old</text>  
<rect x="100" y="60" width="60" height="120" fill="`#c87533`" stroke="currentColor" />  
<text x="130" y="200" text-anchor="middle" font-size="13" fill="currentColor">width 100 nm</text>  
<text x="92" y="124" text-anchor="end" font-size="13" fill="currentColor">height 200 nm</text>  
<line x1="195" y1="150" x2="330" y2="150" stroke="currentColor" stroke-width="2" />  
<polygon points="330,144 342,150 330,156" fill="currentColor" />  
<text x="268" y="120" text-anchor="middle" font-size="13" fill="currentColor">area × 0.49</text>  
<text x="268" y="140" text-anchor="middle" font-size="13" fill="currentColor">resistance × 2.04</text>  
<text x="391" y="86" text-anchor="middle" font-size="13" fill="currentColor">New</text>  
<rect x="370" y="96" width="42" height="84" fill="`#c87533`" stroke="currentColor" />  
<text x="391" y="200" text-anchor="middle" font-size="13" fill="currentColor">width 70 nm</text>  
<text x="420" y="142" text-anchor="start" font-size="13" fill="currentColor">height 140 nm</text>  
</svg>

#### Abstract: the two rules

**Wire resistance** rises with length $L$ and falls with cross-section (width $w$ times height $h$):

$$
R = \rho \times \frac{L}{w \times h}
$$

Here $\rho$ ("rho") is the **resistivity**, a number saying how strongly the material itself resists. Copper's is low.

**Wire delay** (engineers say **RC delay**) is roughly the wire's resistance times its capacitance:

$$
t_{\text{wire}} \approx R \times C
$$

This is the one-flip rule again. The charge to deliver is $C \times V$, and the current is about $V \div R$. Dividing one by the other cancels $V$ and leaves $R \times C$. (Because both are spread along the wire, the true value is about half this. We compare ratios, so the half cancels.)

#### Worked Example 1: shrink a 1 mm wire

These are round teaching numbers. Use $\rho = 1.7 \times 10^{-8}\ \Omega\cdot\text{m}$ for copper, and a capacitance of 200 fF per mm (1 fF, a femtofarad, is $10^{-15}$ F).

| Step | Old wire | New wire | Why this step |
| --- | --- | --- | --- |
| Cross-section | 100 nm × 200 nm $= 2 \times 10^{-14}$ m² | 70 nm × 140 nm $= 9.8 \times 10^{-15}$ m² | Both sides shrink, so area falls by $0.7^2 = 0.49$ |
| Resistance | 850 Ω | about 1,735 Ω | Same length through half the area |
| Capacitance | 200 fF | 200 fF | Explained below |
| Delay $R \times C$ | 170 ps | about 347 ps | 1 ps (picosecond) $= 10^{-12}$ s |

The wire is about **2.04 times slower**, although nothing about it got longer.

**Why does capacitance stay put?** A wire stores charge against its neighbours. More facing area stores more; a wider gap stores less. After the shrink, each millimetre of side wall is 0.7 times as tall, but the gap to the neighbour is also 0.7 times as wide. The two effects cancel.

#### Worked Example 2: a whole signal path

A chip steps forward on a steady beat called the **clock**. Each tick must be long enough for the slowest chain of switches and wires, the slowest **path**, to finish.

Suppose that path takes 100 ps today, and the shrink is 0.7 in wire width, height and spacing.

| Part of the path | Old | Factor | New | Why |
| --- | --- | --- | --- | --- |
| Transistors switching | 70 ps | 0.7 | 49 ps | The transistors got faster |
| Short wires between neighbours | 20 ps | 1.0 | 20 ps | Length also shrinks: $R$ is $0.7 \div 0.49 = 1.43$ times, $C$ is 0.7 times |
| One long wire across the chip | 10 ps | 2.04 | 20.4 ps | Length stays: $R$ is 2.04 times, $C$ is unchanged |
| **Total** | **100 ps** |  | **89.4 ps** | Delays along a path add |

Transistors alone would allow $1 \div 0.7 = 1.43$ times the clock rate. The path allows only $100 \div 89.4 = 1.12$ times. A 43% gain has become a 12% gain.

> [!question] Faded Example: you finish it  
> Width, height and spacing all shrink to 0.5 times. A short wire (its length also halves) and a long wire (its length stays) each take 40 ps today.
>
> For each, find the resistance factor, the capacitance factor and the new delay. Start from: cross-section area becomes $0.5 \times 0.5 = 0.25$ times.

> [!check]- Answer & Why  
> **Short wire:** $R$ is $0.5 \div 0.25 = 2$ times. $C$ is 0.5 times, because there is half as much wire. Delay is $2 \times 0.5 = 1$, so it stays at **40 ps**.
>
> **Long wire:** $R$ is $1 \div 0.25 = 4$ times. $C$ is unchanged. Delay is **160 ps**.
>
> Even the wire that shrank in every direction gained no speed. Its shorter length only paid back the penalty of being thinner.

### First-Principles Mechanism & Misconceptions

#### Why the wire loses

```mermaid
flowchart TD
    S["Shrink to a new generation"] --> T["Transistors switch faster"]
    S --> W["Wire cross-section gets smaller"]
    W --> R["Resistance per mm rises"]
    S --> C["Capacitance per mm stays about the same"]
    R --> D["Delay per mm of wire rises"]
    C --> D
    T --> P["Path delay = switching time + wire time"]
    D --> P
    P --> G["Chip gain is smaller than transistor gain"]
```

**Length counts twice.** Doubling a wire's length doubles $R$ and doubles $C$, so delay becomes four times as large.

**Boundary conditions**

- **Boosters help long wires.** Designers cut a long wire into pieces and put a small signal-boosting circuit between them. If 1 mm takes 100 ps, an unbroken 4 mm wire takes $100 \times 4^2 = 1{,}600$ ps. Four 1 mm pieces with three boosters of 20 ps each take 460 ps. The price is more transistors, which use space, switching power and leakage power.
- **Not every wire is thinned.** Chips have several layers of wiring, and some upper layers are kept fat for long trips. Fat wires take more room.
- **Real thin copper is worse than our estimate.** In very narrow wires, electrons hit the walls more often, so $\rho$ itself rises. A protective lining also takes up part of the cross-section.

#### Why some circuits barely shrink

A chip mixes at least three kinds of circuit.

| Kind | What it does | How well it shrinks | Main reason |
| --- | --- | --- | --- |
| **Logic** | Computes with switches | Best | It mostly needs switches that turn fully on or off |
| **On-chip memory** (SRAM) | Holds data close to the logic, usually six transistors per stored bit | Slowly in recent generations | Already packed very tightly; tinier transistors vary more from one to the next, so bits become unreliable |
| **Analog** | Handles smoothly varying signals: radio, sensor inputs, links off the chip | Poorly | Precision needs area, because a larger part averages out random variation |

A real case: in figures TSMC presented in late 2022, the smallest memory cell in one new generation measured 0.021 µm², the same as in the generation before, although its logic did shrink. This is one company and one step, so "memory never shrinks again" would be too strong a conclusion.

#### Misconception 1: "Everything shrinks by the same factor"

> [!question] Predict  
> A 100 mm² die has 50 mm² of logic, 30 mm² of memory and 20 mm² of analog. A pitch says the new generation makes circuits take 0.6 times the area, so the die will be 60 mm². Using illustrative factors of 0.6 for logic, 0.85 for memory and 0.95 for analog, what is the new area?

> [!check]- Answer & Why  
> **Refute:** $50 \times 0.6 + 30 \times 0.85 + 20 \times 0.95 = 30 + 25.5 + 19 = 74.5$ mm², not 60.
>
> **Repair:** shrink each kind of circuit separately, then add. The pitch applied the logic figure to the whole die. The die is about 24% larger than promised, so a wafer holds roughly 19% fewer of them (ignoring edge loss), and each is a bigger target for killer defects. Memory and analog also rise from 50% of the die to about 60%, so the next logic-only improvement matters even less.

#### Misconception 2: "A faster transistor means a proportionally faster chip"

> [!question] Predict  
> A vendor says, "Our transistors switch in half the time, so our chip runs at twice the clock rate." A path is 50% switching time and 50% wire time, and wire time does not change. What is the real speed-up?

> [!check]- Answer & Why  
> **Refute:** take 100 ps. It becomes $25 + 50 = 75$ ps, which is $100 \div 75 = 1.33$ times the rate, not 2.
>
> **Repair:** only the switching share gets the transistor's improvement. Even with instant transistors, this path would still take 50 ps, so it could never exceed 2 times. Heat may cap the clock lower still.

### Contrasting Cases

All cases use the same shrink of 0.7 in width, height and spacing where the wire is thinned.

| Case | Length | Cross-section | Delay factor | Lesson |
| --- | --- | --- | --- | --- |
| A: wire between neighbouring gates | 0.7 times | Thinned | about 1.0 | Shorter and thinner cancel |
| B: wire across the whole chip | Same | Thinned | about 2.0 | The full penalty |
| C: long wire on a fat upper layer | Same | Not thinned | about 1.0 | Avoids the penalty, but saves no room |
| D: path that is almost all switching | Negligible wire | Not relevant | about 0.7 | Gets nearly the transistor gain |
| **Non-example:** chip lowers its clock because it is too hot | Any | Any | Not a wire-delay effect | This is the power wall, a separate limit |

When a chip disappoints, ask which limit is acting: wire delay, or heat. They call for different fixes.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why halving a wire's width and height, at the same length, makes it about four times slower.

> [!check]- Answer & Why  
> Area falls to a quarter, so resistance becomes four times as large. Capacitance per millimetre stays about the same if the gaps shrink too, since facing area and gap fall together. Delay goes as $R \times C$, so it becomes about four times as large. A full answer covers **both** $R$ and $C$.

> [!question] 2. Discrimination  
> Rank these by delay factor. **P:** length, width and height all halved. **Q:** width and height halved, length unchanged. **R:** length doubled, width and height unchanged. Assume gaps scale with width and height.

> [!check]- Answer & Why  
> **Q = R = 4 times, P = 1 time.**
>
> P: $R$ is 2 times and $C$ is 0.5 times. Q: $R$ is 4 times and $C$ is 1 time. R: $R$ is 2 times and $C$ is 2 times. Q and R reach the same result by different routes, and none of the three gets faster.

> [!question] 3. Novel transfer: audit a roadmap claim  
> "Our new transistors switch twice as fast and logic takes half the area, so our chip will be twice as fast and half the size."
>
> The die is 40 mm² logic, 40 mm² memory and 20 mm² analog, with area factors of 0.5, 0.85 and 1.0. The slowest path is 60 ps of switching plus 40 ps on one long wire. The wire's width, height and gaps shrink to 0.7 times, and its length shrinks in step with the side of the die.
>
> Find the new area and path time. Then name one assumption the claim leaves out.

> [!check]- Answer & Why  
> **Area:** $20 + 34 + 20 = 74$ mm², so 26% smaller, not 50%.
>
> **Wire length:** side length goes as the square root of area, $\sqrt{0.74} = 0.86$.
>
> **Wire delay:** $R$ is $0.86 \div 0.49 = 1.76$ times and $C$ is 0.86 times, giving about 1.51 times, or 60.4 ps.
>
> **Path:** $30 + 60.4 = 90.4$ ps, about **1.11 times faster**, not 2.
>
> **Missing assumptions** (any one): that the chip can stay within its heat limit; that this path is still the slowest one; whether boosters or fatter wires will be used, and what area and power they cost.
>
> The analog block did not shrink at all. That is one reason a designer might consider making it as a separate die on an older generation, a choice that brings its own costs of joining the dies.

> [!question] 4. Spiral link: back to $V = I \times R$  
> A wire has 500 Ω of resistance and 100 fF of capacitance, driven with 1 V. Estimate the current and the time to deliver the charge. What changes if resistance doubles?

> [!check]- Answer & Why  
> $I = V \div R = 2$ mA. $Q = C \times V = 100$ fC. Time is about $Q \div I = 50$ ps, which equals $R \times C$.
>
> At 1,000 Ω the current halves to 1 mA while the charge stays the same, so the time doubles to 100 ps. (Current really tapers as the wire fills; this is an estimate for comparing cases.)

### Retention Anchors

**Primitives**

- $R = \rho L \div (w \times h)$: longer means more resistance, fatter means less.
- $t_{\text{wire}} \approx R \times C$.
- Path delay = switching time + wire time.
- New die area = each circuit type's area times its own shrink factor, then added.

**Causal edges**

- Thinner wire → higher $R$, with about the same $C$ per mm → more delay per mm.
- Same length → slower wire. Length shrunk in step → about the same delay.
- Double the length → about four times the delay, unless boosters break it up.
- Memory and analog shrink less than logic → the whole die shrinks less than logic does.

**Refuted**

- "Everything shrinks by the same factor." Logic, memory and analog each have their own.
- "A faster transistor means a proportionally faster chip." Only the switching share of a path speeds up with the transistor.

**Next:** with transistors, wires and circuit types all improving by different amounts, what can a single label such as "3 nm" tell you?

## What '3 nm' actually names

## What '3 nm' actually names

### Advance Organizer

You already know what shrinking is supposed to buy, and where it stopped delivering:

| Earlier idea | What it showed |
| --- | --- |
| Millimetres to nanometres | 1 mm is 1,000,000 nm. |
| The free lunch and why it ended | Leakage stopped voltage from falling much, so shrinking stopped giving easy speed within a fixed power budget. |
| Wires and memory don't keep up | Thinner wires resist more, and on-chip memory and analog circuits shrink less than logic. |

This unit adds one habit. **When you see a node name, ask for measurements.** A *node name* is the label a chipmaker gives a manufacturing generation, such as "5 nm" or "3 nm".

> [!question] Entry Prediction  
> Suppose "5 nm" and "3 nm" were real widths, and everything on a chip shrank in that proportion. What would a 100 mm² die shrink to?

> [!check]- Answer & Why  
> Each side scales by 3 ÷ 5 = 0.6. Area scales with the square, so 0.6 × 0.6 = 0.36, giving **36 mm²**.
>
> The arithmetic is right, but the starting assumption is wrong. Real chips shrink far less than this, as you will calculate below.

### Chunked Structure & Dual Coding

#### Chunk 1: A node name is a product label

A US "2×4" piece of lumber does not measure 2 by 4 inches. The finished board is about 1.5 by 3.5 inches. The name identifies a product, and a tape measure tells you its size.

<!-- tapestry-visual:start id=ch02.it05.v1 -->
![A board sold as 2 by 4 measures 1.5 by 3.5 inches. Beside it, a chip sold as 3 nm has repeating gate spacing of about 48 nm and wire spacing of about 24 nm.](Attachments/ch02_it05_v1.jpg)
*The name picks out a product. The ruler tells you the size.*
<!-- tapestry-visual:end id=ch02.it05.v1 -->

**What carries over:** the number in the name is not what the ruler reads.

**Where the comparison breaks:**

- A 2×4 has a published standard size. Chipmakers have no shared definition of what numbers make a 3 nm node. [wikiwand](https://wikiwand.com/en/3_nanometer)
- The board is somewhat *smaller* than its name. The chip's repeating spacings are many times *larger* than its name.

In commercial use, "3 nm" mainly serves as a marketing term for a newer, improved generation. It does not mean the transistors are 3 nm across. [Wikipedia](https://www.wikipedia.org/wiki/3nm)

#### Chunk 2: Two spacings you can ask for

**Pitch** is the distance from one feature to the next identical one, measured centre to centre. It covers one width plus one gap.

- **Gate pitch:** from one transistor gate to the next, with room for an electrical contact between them.
- **Metal pitch:** from one metal wire to the next, usually quoted for the most tightly packed wiring layer.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 320" role="img" style="max-width:100%;height:auto">   
<title>Gate pitch and metal pitch (svg_diagram)</title>   
<g fill="currentColor" font-family="sans-serif" font-size="14">   
<rect x="100" y="60" width="24" height="190" opacity="0.6" />   
<rect x="196" y="60" width="24" height="190" opacity="0.6" />   
<rect x="292" y="60" width="24" height="190" opacity="0.6" />   
<rect x="388" y="60" width="24" height="190" opacity="0.6" />   
<rect x="70" y="82" width="370" height="16" opacity="0.2" />   
<rect x="70" y="130" width="370" height="16" opacity="0.2" />   
<rect x="70" y="178" width="370" height="16" opacity="0.2" />   
<rect x="70" y="226" width="370" height="16" opacity="0.2" />   
<path d="M112 46H208M112 40V58M208 40V58" stroke="currentColor" stroke-width="2" fill="none" />   
<text x="160" y="30" text-anchor="middle">gate pitch 48 nm</text>   
<path d="M456 90H456V138M448 90H464M448 138H464" stroke="currentColor" stroke-width="2" fill="none" />   
<text x="470" y="110">metal pitch</text>   
<text x="470" y="128">24 nm</text>   
<rect x="208" y="138" width="96" height="48" fill="none" stroke="currentColor" stroke-width="2" stroke-dasharray="6 4" />   
<text x="256" y="167" text-anchor="middle">48 × 24</text>   
<rect x="112" y="262" width="6" height="16" />   
<text x="126" y="275">this sliver is 3 nm wide at the same scale</text>   
<text x="70" y="305">Upright bars: gates. Flat strips: metal wires.</text>   
</g>   
</svg>

This is a simplified top view. The values are for the "3 nm" entry in the International Roadmap for Devices and Systems (IRDS), an industry planning forecast rather than a measurement of one product. At 48 nm per step, about 20,000 gate pitches fit across 1 mm.

#### Worked Example 1: Check the label against the spacings

The IRDS figures are 51 nm gate pitch and 30 nm metal pitch for "5 nm", and 48 nm and 24 nm for "3 nm". [Wikipedia](https://www.wikipedia.org/wiki/2_nm)

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. What the names suggest | (3 ÷ 5)² = 0.36 of the area | States the naive expectation so you can test it. |
| 2. Change in each spacing | 48 ÷ 51 = 0.94; 24 ÷ 30 = 0.80 | The two directions shrink by different amounts. |
| 3. Change in the pitch rectangle | (48 × 24) ÷ (51 × 30) = 1152 ÷ 1530 = 0.75 | Both directions together set the area. |
| 4. Turn area into packing | 1 ÷ 0.75 = about 1.33× | Less area per item means more items per mm². |

The names suggest about 2.8 times the packing (1 ÷ 0.36). The spacings suggest about 1.33 times.

The pitch rectangle is only a **first check**. Changes in how each circuit is laid out can also save area, so you still need the measured density.

#### Chunk 3: Density depends on the kind of circuit

**Transistor density** is the number of transistors divided by the area they occupy, often given in millions per mm². One chip contains several kinds of circuit, and each packs differently.

TSMC, a large Taiwanese chip manufacturer, compared its "3 nm" version called N3E with its "5 nm" generation, N5. These are the company's own figures:

- Logic was about 1.6 times as dense, and analog circuits about 1.1 times. [fuse.wikichip.org](https://fuse.wikichip.org/?p=7048)
- SRAM (the common form of on-chip memory) had a cell of 0.021 µm², the same size as on N5. A *cell* is the small circuit that stores one bit. [anandtech](https://www.anandtech.com/show/18833)

#### Worked Example 2: How much does a whole die shrink?

Take a 100 mm² die on the old node: 50 mm² logic, 30 mm² SRAM and 20 mm² analog. This mix is an assumption chosen for the example.

| Circuit | Old area | Density factor | New area = old ÷ factor |
| --- | --- | --- | --- |
| Logic | 50 mm² | 1.6 | 31.3 mm² |
| SRAM | 30 mm² | 1.0 | 30.0 mm² |
| Analog | 20 mm² | 1.1 | 18.2 mm² |
| **Whole die** | **100 mm²** | **100 ÷ 79.5 = 1.26** | **79.5 mm²** |

**Why add areas?** Each block shrinks separately, and the die is the sum of the blocks. Simply averaging the factors by these old-area shares gives 1.32, which overstates the gain.

#### Worked Example 3: Smaller die, so cheaper?

Use cost per good die = wafer price ÷ (gross dies × die yield). The wafer prices below are **made up**. Both nodes are given the same defect density, D = 0.1 per cm².

| Step | Old node | New node | Why |
| --- | --- | --- | --- |
| Die area | 100 mm² | 79.5 mm² | From Example 2 |
| Gross dies per wafer (given) | 640 | 815 | Smaller dies fit more often |
| Die yield, e^(−area × D) | 0.905 | 0.924 | Smaller targets catch fewer defects |
| Good dies | 579 | 753 | Gross dies × yield |
| Wafer price | $10,000 | $16,000 | New process assumed pricier |
| **Cost per good die** | **$17.27** | **$21.25** | Price ÷ good dies |

The die is smaller and yields better, yet costs about **23% more**. A young process usually has a higher D as well, which would widen the gap until yield learning brings it down.

#### Faded Example: Your turn

> [!question] Fill in the missing steps  
> A memory-heavy die of 100 mm² has 20 mm² logic, 70 mm² SRAM and 10 mm² analog. Use the factors 1.6, 1.0 and 1.1.
>
> 1. New logic area = 20 ÷ 1.6 = 12.5 mm²
> 2. New SRAM area = ______
> 3. New analog area = ______
> 4. New die area and whole-die density factor = ______
>
> Then return to Worked Example 3. What new wafer price would make the two cost per good die figures equal?

> [!check]- Answer & Why  
> SRAM: 70 ÷ 1.0 = **70 mm²**. Analog: 10 ÷ 1.1 = **9.1 mm²**. Total: 12.5 + 70 + 9.1 = **91.6 mm²**, a factor of only **1.09**. Most of the die is the part that did not shrink.
>
> Break-even price: price ÷ 753 = $17.27, so price = $17.27 × 753 ≈ **$13,000**. That is 1.3 times the old wafer price. Above it, this example's new die costs more. This price applies to the 79.5 mm² die from Example 3, not the memory-heavy die, which would need a lower price to break even.

### Discriminative Contrast

| Confusable pair | First | Second |
| --- | --- | --- |
| Node name vs measured spacing | "3 nm": a generation label | 48 nm gate pitch: a distance |
| Pitch vs width | Pitch: width **plus** gap | Width: the feature alone |
| Logic density vs whole-die density | 1.6× for logic blocks | 1.26× for the mixed die above |
| Denser vs faster | Density: how tightly circuits pack | Speed: how quickly signals switch and travel |
| Smaller vs cheaper | Smaller: less area per die | Cheaper: lower cost per good die |

**"A smaller number means proportionally faster."** A label gives you none of the quantities in switching delay (C × V ÷ I), and nothing about wire RC delay. A newer node may well be faster, but going from "5" to "3" does not tell you by how much.

**Comparing two companies.** Real products need not match the roadmap: TSMC's first "3 nm" process was reported at 45 nm gate pitch, not the IRDS 48 nm. Compare measurements for the same kind of circuit, not names. [Wikipedia](https://www.wikipedia.org/wiki/3nm)

Four questions to put to any node claim:

1. **Which spacings?** Gate pitch and metal pitch.
2. **What density?** Measured or claimed, and by whom.
3. **Which circuit?** Logic, SRAM, analog, or a stated mix.
4. **Compared with what?** A named earlier process.

### Exit Check (Retrieval & Discrimination)

> [!question] 1. Correct the sentence  
> "Our 3 nm chip has transistors 3 nm wide, so they are tiny." Rewrite it accurately and name two spacings you would request.

> [!check]- Answer & Why  
> "Our chip is made on a generation the manufacturer calls 3 nm." Ask for **gate pitch** and **metal pitch**. The name is a product label, while pitches are distances you can compare.

> [!question] 2. Which is denser?  
> Company A sells a "4 nm" process. Company B sells a "3 nm" process. Which packs logic more tightly?

> [!check]- Answer & Why  
> **You cannot tell from the names.** Each company chooses its own labels. You need logic density for both, counted the same way, with pitches as a supporting check. B might be denser, but the labels do not establish it.

> [!question] 3. Audit the roadmap claim  
> "Logic density rises 1.6×, so our die will be 37.5% smaller." The old die is 40% logic, 40% SRAM and 20% analog by area. Using factors of 1.6, 1.0 and 1.1, what is the shrink?

> [!check]- Answer & Why  
> Per 100 mm²: 40 ÷ 1.6 + 40 ÷ 1.0 + 20 ÷ 1.1 = 25 + 40 + 18.2 = **83.2 mm²**. The die is about **17% smaller**, not 37.5%. The claim applied a logic-only figure to the whole die.

> [!question] 4. Spot the missing information  
> An investment pitch says, "The die shrinks 25%, so each chip will cost 25% less." What must you know before accepting it?

> [!check]- Answer & Why  
> You need the **old and new wafer prices**, **gross dies** for both sizes and **die yield** for both, which depends on each process's defect density. Area affects dies per wafer and yield, but it does not set the wafer price.

### Retention Anchors

- **Node name = label, not ruler.**
- **Pitch = width + gap.**
- **Density needs a circuit type.** Logic, SRAM and analog differ.
- **Die shrink = add the new block areas.**
- **Smaller ≠ cheaper** until you check wafer price and yield.
- **Ask:** which spacings, what density, which circuit, compared with what?

## Unaided: audit a next-node claim

## Unaided: audit a next-node claim

### Advance Organizer

This unit closes a line of ideas about switches, power, wires and node names. You will use them to judge a sentence that appears on many chip roadmaps: **"Our next node is faster, lower power and cheaper."**

You already have three things to build on:

- **Break-even:** a one-time cost is repaid once the gain per unit, times units sold, covers it.
- **Sellable chip cost:** the cost of a good die, plus packaging and testing.
- **Node names:** "3 nm" is a product label, not a measured length on the chip.

This unit adds three tools:

| New tool | Plain meaning |
| --- | --- |
| **Same-power versus same-speed comparison** | Two separate ways of spending a new node's improvement: run faster, or use less power |
| **Cost per transistor** | Cost of a good die divided by the number of transistors on it |
| **One-time design and mask cost** | Money spent before the first chip is sold: engineering the design, plus its **mask set** (custom master patterns the factory needs for that design; how they work comes in Chapter 3) |

> [!question] Entry Prediction  
> A slide says: "Move our chip to the next node: **18% faster**, **30% lower power**, and **cheaper**." The company expects to sell 5 million chips.
>
> 1. Can one chip be 18% faster **and** use 30% less power at the same time?
> 2. Will the move save money at 5 million chips?
>
> Commit to yes or no, with one reason for each.

> [!check]- Answer & Why
>
> 1. **Usually no.** Figures like these normally describe two different settings of the chip. Faster comes from holding the voltage up. Lower power comes from turning it down, which gives up the speed.
> 2. **The slide cannot tell you.** A die can be cheaper to manufacture while the project still loses money, because the one-time cost is spread over too few chips. You need the die cost on both nodes, the extra one-time cost and the sales volume.

---

### Concrete-to-Abstract Model

#### Case 1: one new transistor, two settings

Take an illustrative chip. Its **clock** is the steady tick that paces its work, and its speed is the number of ticks per second. Call the old chip's speed 1.00 and its power 1.00.

The new node's transistors and connections have 15% less capacitance (0.85 of the old value), so there is less charge to move on each switch. Two relations you know decide what happens:

- Speed is one over the switching delay, so it follows $I \div (C \times V)$.
- Switching power follows $C \times V^2 \times \text{speed}$.

The designer chooses the supply voltage $V$:

| Setting (old = 1.00) | $C$ | $V$ | Current $I$ | Speed | Power |
| --- | --- | --- | --- | --- | --- |
| Old chip | 1.00 | 1.00 | 1.00 | 1.00 | 1.00 |
| New, voltage kept | 0.85 | 1.00 | 1.00 | **1.18** | 1.00 |
| New, voltage lowered | 0.85 | 0.91 | 0.77 | 1.00 | **0.70** |

Why does a 9% voltage cut remove 23% of the current? A transistor's drive current depends on how far the voltage sits *above* its switch-on point. That margin is smaller than the whole voltage, so trimming the supply takes a bigger bite out of it.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 620 360" role="img" aria-label="Power against speed. The new chip's settings lie on a curve from same speed with 0.70 power to 1.18 speed with same power. The point with both gains lies off the curve.">  
<title>Speed and power settings of one new chip (svg_diagram)</title>  
<text x="310" y="18" text-anchor="middle" font-size="14" fill="currentColor">One new chip, many settings (svg_diagram)</text>  
<line x1="70" y1="300" x2="600" y2="300" stroke="currentColor" stroke-width="1.5" />  
<line x1="70" y1="300" x2="70" y2="35" stroke="currentColor" stroke-width="1.5" />  
<line x1="70" y1="92" x2="496" y2="92" stroke="currentColor" stroke-dasharray="3 5" opacity="0.4" />  
<line x1="163" y1="248" x2="496" y2="248" stroke="currentColor" stroke-dasharray="3 5" opacity="0.4" />  
<line x1="163" y1="300" x2="163" y2="92" stroke="currentColor" stroke-dasharray="3 5" opacity="0.4" />  
<line x1="496" y1="300" x2="496" y2="92" stroke="currentColor" stroke-dasharray="3 5" opacity="0.4" />  
<path d="M163,248 Q345,190 496,92" fill="none" stroke="`#2f7ed8`" stroke-width="3" />  
<circle cx="163" cy="92" r="6" fill="currentColor" />  
<circle cx="163" cy="248" r="6" fill="`#2f7ed8`" />  
<circle cx="496" cy="92" r="6" fill="`#2f7ed8`" />  
<circle cx="320" cy="188" r="5" fill="`#2f7ed8`" />  
<path d="M489,241 L503,255 M503,241 L489,255" stroke="`#d9534f`" stroke-width="3" />  
<text x="172" y="82" font-size="13" fill="currentColor">Old chip</text>  
<text x="496" y="70" text-anchor="middle" font-size="13" fill="currentColor">Same power, 18% faster</text>  
<text x="172" y="270" font-size="13" fill="currentColor">Same speed, 30% less power</text>  
<text x="332" y="204" font-size="13" fill="currentColor">Mix: part of each</text>  
<text x="496" y="278" text-anchor="middle" font-size="13" fill="`#d9534f`">Both in full: off the curve</text>  
<text x="63" y="96" text-anchor="end" font-size="12" fill="currentColor">1.00</text>  
<text x="63" y="252" text-anchor="end" font-size="12" fill="currentColor">0.70</text>  
<text x="163" y="316" text-anchor="middle" font-size="12" fill="currentColor">1.00</text>  
<text x="496" y="316" text-anchor="middle" font-size="12" fill="currentColor">1.18</text>  
<text x="330" y="345" text-anchor="middle" font-size="13" fill="currentColor">Speed</text>  
<text x="22" y="170" text-anchor="middle" font-size="13" fill="currentColor" transform="rotate(-90 22 170)">Power</text>  
</svg>

The blue curve is what you can actually buy. A middle setting gives roughly 8% faster **and** 18% less power. You can have some of both, but not the full amount of both.

Real announcements follow this pattern. TSMC, a large contract chipmaker, states that its A14 process offers up to a 15% speed improvement at the same power, or up to a 30% power reduction at the same speed compared with its N2 process. The important word is **or**. [cld.tsmc.com](https://www.cld.tsmc.com/english/dedicatedFoundry/technology/platform_HPC_tech_advancedTech)

#### Case 2: the money side

The new node usually changes several costs at once: each wafer costs more, different circuit types shrink by different amounts, and the design and mask bill rises. So "cheaper" has to be calculated, using this path.

```mermaid
flowchart TD
    A["Claim: faster, lower power, cheaper"] --> B["Split speed and power<br/>Same-power OR same-speed?"]
    B --> C["New die area<br/>Shrink each circuit type separately"]
    C --> D["Cost per good die<br/>Wafer price, gross dies, yield"]
    D --> E["Gain per chip =<br/>die cost saved + extra selling price"]
    E --> F{"Is gain per chip above zero?"}
    F -->|No| G["No sales volume repays it"]
    F -->|Yes| H["Break-even volume =<br/>extra one-time cost / gain per chip"]
    H --> I{"Are realistic sales above it?"}
    I -->|No| J["Project loses money"]
    I -->|Yes| K["Project repays the move"]
```

**The rule that always holds:**

$$
\text{break-even volume} = \frac{\text{extra one-time cost}}{\text{gain per chip}}
$$

It applies only when the gain per chip is positive.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: a logic-heavy chip

A company is designing a **new** product and can build it on either node. All figures are illustrative. Packaging and test costs are assumed equal on both, so they cancel.

| Input | Old node | New node |
| --- | --- | --- |
| Die area | 100 mm² | to be found |
| Wafer price (300 mm wafer) | $10,000 | $14,000 |
| Defect density $D$ | 0.1 per cm² | 0.1 per cm² |
| Design and mask cost | $60 million | $210 million |

On the old die, 80% of the area is logic, 15% is on-chip memory and 5% is analog. On the new node their areas multiply by 0.55, 0.90 and 1.00.

**Step 1: new die area.** Shrink each part separately, *because one headline density number does not apply to every circuit type.*

$$
100 \times (0.80 \times 0.55 + 0.15 \times 0.90 + 0.05 \times 1.00) = 62.5 \text{ mm}^2
$$

**Step 2: gross dies.** Use the area of the wafer divided by die area $A$, minus edge loss, *because partial dies at the rim are unusable.* With radius $r = 150$ mm and diameter $d = 300$ mm:

$$
\text{gross} \approx \frac{\pi r^2}{A} - \frac{\pi d}{\sqrt{2A}}
$$

This gives 640 dies on the old node and 1,046 on the new.

**Step 3: yield**, $e^{-D \times A}$ with $A$ in cm², *because a smaller die is a smaller target.*

- Old: $e^{-0.1 \times 1.00} = 0.905$, so 579 good dies.
- New: $e^{-0.1 \times 0.625} = 0.939$, so 982 good dies.

**Step 4: cost per good die.**

- Old: $\$10{,}000 \div 579 = \$17.27$
- New: $\$14{,}000 \div 982 = \$14.26$

**Step 5: cost per transistor.** The design has the same transistor count on both, *so the ratio of die costs is the ratio of costs per transistor*: $14.26 \div 17.27 = 0.83$. That is 17% cheaper, even though the die is 37.5% smaller, because the wafer costs 40% more.

**Step 6: break-even volume.**

$$
\frac{\$210\text{M} - \$60\text{M}}{\$17.27 - \$14.26} \approx 50 \text{ million chips}
$$

**Step 7: check against volume** by adding each chip's share of the one-time cost.

| Chips sold | Old: die + share | New: die + share | Cheaper choice |
| --- | --- | --- | --- |
| 5 million | $17.27 + $12.00 = $29.27 | $14.26 + $42.00 = $56.26 | Old, by far |
| 50 million | $17.27 + $1.20 = $18.47 | $14.26 + $4.20 = $18.46 | About equal |
| 100 million | $17.27 + $0.60 = $17.87 | $14.26 + $2.10 = $16.36 | New |

#### Stress test: the yield curve is not there yet

Suppose the new node launches with $D = 0.3$ while the old, mature node stays at 0.1.

- New yield falls to $e^{-0.1875} = 0.829$, giving 867 good dies.
- Die cost rises to $16.15.
- The saving shrinks from $3.01 to $1.12.
- Break-even jumps from 50 million to about **134 million** chips.

The one-time cost did not change. A thinner saving per chip needs far more chips to repay it, so always ask which defect density a "cheaper" claim assumes.

#### Faded example: your turn

Use the same nodes, prices and mature $D = 0.1$. This chip is 40% logic, 35% memory and 25% analog on its 100 mm² old die.

**Step 1 (done):** new area $= 40 \times 0.55 + 35 \times 0.90 + 25 \times 1.00 = 78.5$ mm².

**Step 2 (done):** gross dies = 825.

> [!question] Complete steps 3 to 6  
> 3. Find the yield and the number of good dies.  
> 4. Find the new cost per good die and compare cost per transistor with the old node's $17.27 die.  
> 5. Find the break-even volume, if one exists.  
> 6. The lower-power setting lets the company charge $2.00 more per chip. Now find the break-even volume.

> [!check]- Answer & Why  
> 3. $e^{-0.0785} = 0.9245$, and $825 \times 0.9245$ gives **762 good dies**.  
> 4. $\$14{,}000 \div 762 = \$18.37$. Cost per transistor is $18.37 \div 17.27 = 1.06$, so **6% more expensive**. The die shrank only 21.5%, which is not enough to offset a 40% dearer wafer.  
> 5. **None exists.** The gain per chip is $-\$1.10$, so each extra sale adds to the loss. The formula would give a negative volume, which means "never".  
> 6. Gain per chip is $\$2.00 - \$1.10 = \$0.90$. Break-even is $\$150\text{M} \div 0.90 \approx$ **167 million chips**. The move can now pay off, but only because customers pay for the power saving.

#### Misconception repair

**"I get the full speed gain and the full power gain."** The full speed figure needs the voltage kept up. The full power figure needs it turned down. One transistor cannot be at both settings at the same moment. Ask: *"At what voltage and speed was each number measured?"*

**"A newer node is cheaper per chip at any volume."** It fails in two ways. At low volume, the one-time cost swamps the die saving (5 million chips in the table). For some chips, the die itself costs more, so no volume helps (the faded example).

**"A smaller nanometer number means proportionally faster and cheaper."** If "3 nm to 2 nm" described real lengths, density would rise by about $(3/2)^2 = 2.25$ times. For N2 against the earlier 3 nm-class process N3E, TSMC's published figures are a 10% to 15% performance improvement, a 25% to 30% power reduction, and a 15% increase in transistor density, again with speed and power as alternative ways of using the node. Read the published figures, not the name. [tomshardware](https://www.tomshardware.com/tech-industry/tsmcs-2nm-n2-process-node-enters-production-this-year-a16-and-n2p-arriving-next-year)

---

### Exit Check (Production & Transfer)

Work both without looking back.

> [!question] 1. Explain the cause  
> A colleague says: "Lower the voltage to get the 30% power saving, and keep the clock at the 18% faster setting." Explain, link by link, why this fails.

> [!check]- Answer & Why  
> Lower voltage leaves a smaller margin above the transistor's switch-on point. The drive current therefore falls, by more in proportion than the voltage. Charging the same capacitance with that current takes longer, so the switching delay grows. The clock cannot tick faster than the switches can finish, so the 18% speed gain is lost.
>
> The power saving and the speed gain both draw on the same capacitance improvement, and the voltage setting decides where it goes.

> [!question] 2. Audit an unseen pitch  
> A security-camera maker hears: **"The next node gives 20% faster, 35% lower power, 1.8 times denser logic, and cheaper chips."**
>
> - The old die is 90 mm²: half logic, half memory and analog. Assume only the logic shrinks.
> - Old node: $9,800 per wafer, 653 good dies.
> - New node: $12,100 per wafer, 867 good dies (for the new die size, at mature yield).
> - Moving costs an extra $40 million in design and masks.
> - Forecast sales are 5 million chips, at an unchanged selling price.
>
> Give a verdict on each part of the claim, find the break-even volume and name one missing assumption.

> [!check]- Answer & Why  
> **Speed and power:** treat them as "20% faster **or** 35% less power" unless the vendor shows both measured at one setting.
>
> **Density:** the new area is $45 \div 1.8 + 45 = 70$ mm². The chip shrinks by $90 \div 70 = 1.29$ times, not 1.8, because only half of it benefits.
>
> **Die cost:** old is $9{,}800 \div 653 = \$15.01$. New is $12{,}100 \div 867 = \$13.96$. The saving is $1.05 per chip, and cost per transistor is about 7% lower.
>
> **Break-even:** $\$40\text{M} \div \$1.05 \approx$ **38 million chips**.
>
> **At 5 million chips:** the savings total about $5.3 million against $40 million spent, a shortfall of about **$35 million**. "Cheaper to manufacture each die" is true, but "cheaper for this company" is false.
>
> **Missing assumptions (any one):** the defect density at launch (mature yield is optimistic); the voltage, circuit and baseline behind the speed and power figures; whether lower power would let the maker charge more.

---

### Retention Anchors

**Core primitives**

- **Same power or same speed:** two settings of one improvement.
- **Cost per transistor:** cost per good die divided by transistor count.
- **Extra one-time cost:** what must be repaid by gain per chip.

**Causal edges**

- Lower voltage → less power, but less current → longer delay.
- Dearer wafer, or weak shrink of memory and analog → saving shrinks or turns negative.
- Higher defect density → fewer good dies → higher break-even volume.
- Smaller gain per chip → more chips needed to repay the move.

**Boundary conditions**

- The speed-power table is a simplified model. It ignores leakage power and wire delay, either of which can change the real gains.
- If the old design already exists and is paid for, the *whole* new design and mask bill is extra. In the worked example, break-even would rise from about 50 million to about 70 million chips.
- A move can be justified by higher selling price even when dies cost more, if the gain per chip stays positive and sales are large enough.

**One-line audit:** *Which setting, which die, which yield, how many chips?*

## Chapter 2 Synthesis: What Shrinking Buys: Switches, Power, Wires and Node Names

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    G["Gate voltage forms a channel"] --> L["Switches in series or parallel make logic"]
    G --> F["One flip moves charge"]
    F --> D["Switching delay: about CV / I"]
    F --> P["Switching power: aCV²f"]
    G --> K["Leakage power: V x leak current"]

    S["Shrink the technology"] --> VF["Voltage floor: low threshold means more leakage"]
    VF --> H["Heat per area can rise"]
    P --> H
    K --> H
    H --> W["Power wall: limit clocks, add cores, idle parts"]

    S --> R["Thinner wires have more resistance"]
    R --> T["Path delay = switching time + wire time"]
    D --> T

    S --> A["Logic, memory and analog shrink differently"]
    A --> N["Node name is a label, not a ruler"]
    A --> C["New die area = sum of shrunk blocks"]
    C --> M["Cost per transistor: wafer price, area, yield"]
    M --> B["Break-even volume"]
    T --> B
    W --> B
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure mode if mixed up |
| --- | --- | --- | --- |
| **Series** vs **parallel** switches | *All* conditions must hold | *Any* one condition is enough | An interlock that should block operation gets bypassed |
| **Switching delay** ($CV/I$) vs **switching power** ($\alpha CV^2 f$) | Asking how fast a flip can happen | Asking what the flips cost per second | Lowering $V$ to save power and forgetting the slower clock |
| **Switching power** vs **leakage power** | Cost grows with activity | Cost is paid whenever powered | A mostly idle device gets optimized for the wrong cost |
| **Transistor delay** vs **wire delay** | The path is short and switch-dominated | The path has long or thin wires | Promising that a faster switch speeds the whole chip by as much |
| **Same power** vs **same speed** | You want more performance within a power budget | You want the same performance for less power | Claiming both headline gains at once |
| **Node name** vs **pitch and density** | Identifying a product generation | Comparing physical spacing or packing | Treating "3 nm" as a measured length |
| **Block shrink** vs **die shrink** | Describing one circuit type | Describing the whole chip | Applying the logic figure to memory and analog |
| **Cost per die** vs **cost per transistor** | Pricing one chip | Comparing value across designs | Calling a smaller chip cheaper without checking wafer price and yield |

### Interleaved Practice Set

> [!question] Problem 1: The faster switch that lost  
> A signal path takes 100 ps: 60 ps of switching and 40 ps of wire. In a new process, switching time falls to 0.7 of its old value. Wire width and height also become 0.7 of their old values.
>
> Find the new path delay if (a) the wire length also shrinks to 0.7, and (b) the wire must stay the same length. Assume the same material and the same capacitance per millimetre.

> [!check]- Answer & Why  
> Switching time becomes $60 \times 0.7 = 42$ ps.
>
> **(a)** Resistance changes by $0.7 / (0.7 \times 0.7) \approx 1.43$, and capacitance by $0.7$. Their product is 1, so wire delay stays 40 ps. **Total: 82 ps**, so the clock limit rises about 1.22 times, not 1.43 times.
>
> **(b)** Resistance changes by $1 / 0.49 \approx 2.04$, with the same capacitance. Wire delay is about 82 ps. **Total: about 124 ps**, which is *slower* than the old path.
>
> **Why:** only the switching share gets the transistor's improvement. A long wire may need boosters or a different layout.

> [!question] Problem 2: Which chip for a sleepy sensor?  
> Both chips run at the same clock, meet timing and stay powered all the time.
>
| Chip | Supply | Switching power while working | Leakage current |
| --- | --- | --- | --- |
| P | 1.0 V | 100 mW | 5 mA |
| Q (lower threshold) | 0.8 V | ? | 20 mA |
>
> The switched capacitance and activity while working are the same. Which chip uses less average power if it works 1% of the time? If it works all the time?

> [!check]- Answer & Why  
> Q's switching power is $100 \times 0.8^2 = 64$ mW. Leakage is $1.0 \times 5 = 5$ mW for P and $0.8 \times 20 = 16$ mW for Q.
>
| Working share | P | Q |
| --- | --- | --- |
| 1% | $1 + 5 = 6$ mW | $0.64 + 16 = 16.64$ mW |
| 100% | $105$ mW | $80$ mW |
>
> **P wins when mostly idle. Q wins when always working.** They tie where $100d + 5 = 64d + 16$, at a working share $d$ of about 31%.
>
> **Why:** lowering voltage cuts switching energy, but the lower threshold used to keep speed costs leakage all the time.

> [!question] Problem 3: "Our logic is half the size!"  
> A 100 mm² die has 50 mm² of logic, 30 mm² of memory (SRAM) and 20 mm² of analog. In the new node their area factors are 0.5, 0.8 and 1.0. The wafer costs 1.5 times as much. Yield is 85% both before and after.
>
> Does each chip become cheaper? Ignore wafer-edge losses.

> [!check]- Answer & Why  
> New area $= 50(0.5) + 30(0.8) + 20(1.0) = 25 + 24 + 20 = 69$ mm².
>
> Cost per good die changes by about $1.5 \times 0.69 = 1.035$, since yield is unchanged. The chip is about **3.5% dearer**. It has the same transistors, so cost per transistor rises by the same share.
>
> **Why:** the logic claim describes half of this die. The whole die shrinks only 31%, which does not cover a 50% dearer wafer. A move would need another gain, such as lower power or a higher selling price.

> [!question] Problem 4: Heat under a smaller label  
> A roadmap moves from "5 nm" to "3 nm". Measured lengths actually scale to $s = 0.7$, voltage to $v = 0.9$ and clock to $f = 1.4$. The same chip area is filled with switches, with the same activity.
>
> What happens to switching heat per area? What clock factor would keep it flat?

> [!check]- Answer & Why  
> $v^2 f / s = 0.81 \times 1.4 / 0.7 = 1.62$, so heat per area rises **62%**.
>
> To keep it flat: $f = s / v^2 = 0.7 / 0.81 \approx 0.86$. The clock would have to *fall* about 14%, unless activity drops or some parts stay idle.
>
> **Why:** voltage did not fall in step with length. Also, $s$ must come from real measurements. You cannot take it from $3/5$, because node names are labels. This rule also leaves out leakage.

### Novel Transfer Challenge

> [!question] The irrigation-pump controller  
> A company will build 40,000 pump controllers, which sit in sealed outdoor cabinets.
>
> **Rule:** the pump runs if (the tank is low **OR** someone presses manual) **AND** the source has water.
>
> A vendor proposes a "smaller node" chip:
>
|  | Current chip | New chip |
| --- | --- | --- |
| Switching power while working | 40 mW | 20 mW |
| Leakage power at room temperature | 10 mW | 20 mW |
>
> The controller works 5% of the time and is always powered. In the hot cabinet, assume leakage triples for both chips. Moving costs an extra $600,000 once and saves $0.50 per chip.
>
> 1. How should the three inputs be wired in a simple switch model?
> 2. If the "source has water" switch is stuck on, which single test exposes it?
> 3. Should the company move?

> [!check]- Answer & Why  
> **1. Wiring:** put *tank low* and *manual* in parallel, then put that pair in series with *source has water*.
>
> **2. Test:** set water = 0 and request the pump (tank low or manual = 1). The correct output is 0. With the stuck switch it is 1, so the pump could run dry. A test with water present would never reveal this fault.
>
> **3. Power in the hot cabinet:**
>
> - Current: $0.05 \times 40 + 30 = 32$ mW
> - New: $0.05 \times 20 + 60 = 61$ mW
>
> **Money:** break-even is $600{,}000 / 0.50 = 1.2$ million chips. At 40,000 chips the saving is only $20,000, leaving $580,000 unrecovered.
>
> **Verdict: do not move.** The new chip draws nearly twice the average power in service, and the volume is far too small. The halved switching power applies only 5% of the time.
>
> **Would change the answer:** measured hot leakage well below this assumption, a much higher working share, or another benefit that customers will pay for. Check timing at the hot temperature too.


# Printing with Light: Where Lithography Binds

## Printing a chip layer by layer

## Printing a chip layer by layer

### Advance Organizer

Two ideas carry over. From *A wafer full of dead chips*: a wafer is a round silicon slice holding many chips (dies), and a killer defect makes a die fail. From *A switch with no moving parts*: a transistor is a switch with a gate, a source and a drain, and wiring many of them together gives logic.

This unit answers the manufacturing question: **how do billions of those switches and their wires get onto silicon?** The answer is **lithography**, which means printing patterns with light. It is repeated once per layer, and the layers must land on top of each other accurately.

| Already known | This unit | Next |
| --- | --- | --- |
| What a die and a transistor are | How patterns get onto a wafer, and how layers miss each other | Why very fine lines blur |

> [!question] Entry Prediction  
> A wafer holds about 600 dies of 1 cm² each. Random-defect math predicts about 90% of them should work. Testing finds only **55%**. The dead dies bunch toward one side of the wafer. Inspection finds no unusual dust, and every printed shape has the correct size and form. (Numbers are illustrative.)
>
> Commit to one cause before reading on:  
> **A.** The dust count was higher than measured.  
> **B.** Correctly shaped patterns landed in the wrong place.  
> **C.** The dies were too large.

> [!check]- Answer & Why  
> **B** is the best explanation. The model $e^{-AD}$, with area $A = 1$ cm² and defect density $D = 0.1$ per cm², gives $e^{-0.1} \approx 0.90$, or about 543 good dies. You got about 330.
>
> That model assumes defects strike **at random**. A one-sided cluster with clean inspection points to something systematic. A perfect shape in the wrong place connects to the wrong thing. Die size (C) is already included in the 90% prediction.

### Intuition to Formalism

#### Concrete: stencil, light, and a coating that remembers

Picture spray-painting a sign through a stencil. You do not trace each letter: the whole shape transfers at once. Chip printing uses the same idea with three parts:

- **Mask:** a plate carrying the pattern for **one layer**, with clear and blocking areas.
- **Optics:** lenses that project the mask's image onto the wafer, **shrunk**, commonly to one quarter of its width.
- **Resist:** a light-sensitive coating on the wafer. In the common type used here, the lit parts become washable.

The analogy breaks in two places. Paint *adds* material where the stencil is open, but light adds nothing: it only changes the resist. A stencil is also the same size as the sign, while a mask pattern is larger than its printed image.

The patch printed in one go is called a **field**, and it may hold several dies. The wafer then moves over and the next field is printed. (Modern machines sweep a narrow band of light across each field. You can treat that as one exposure per field.)

<!-- tapestry-visual:start id=ch03.it01.v1 -->
![Light passes from a source through a patterned mask and a lens onto one rectangular field of a coated wafer, producing a smaller copy of the pattern, with an arrow showing the step to the neighbouring field.](Attachments/ch03_it01_v1.webp)
*One exposure prints one layer's pattern onto one field; the wafer then steps to the next field.*
<!-- tapestry-visual:end id=ch03.it01.v1 -->

In the picture, follow the path from **Light source** through **Patterned mask** and **Shrinking optics** to **One printed field**.

**Shrink arithmetic.** Take an illustrative field of 20 mm × 30 mm with 4× reduction. The mask pattern is then 80 mm × 120 mm. Each side is 4 times longer, so the area is $4^2 = 16$ times larger. A 40 nm shape on the wafer is 160 nm on the mask, which makes the mask easier to make accurately.

#### Representational: one full cycle

Light only marks the resist. Other steps must turn that mark into real material.

```mermaid
flowchart TD
  A["1. Deposit: add a thin film"] --> B["2. Coat with resist"]
  B --> C["3. Align to marks from an earlier layer"]
  C --> D["4. Expose through the mask, field by field"]
  D --> E["5. Develop: wash away the lit resist"]
  E --> F["6. Etch or dope only the uncovered spots"]
  F --> G["7. Strip the remaining resist"]
  G -->|"next layer, next mask"| A
```

Three terms in the diagram:

- **Deposit** means adding a thin film of material, such as an insulator or a metal.
- **Etch** means removing material, here only where resist no longer protects it.
- **Alignment marks** are small reference shapes that the machine's sensors read to find where earlier layers are.

**Worked example: making one vertical connection.** A **contact** is a small metal plug joining a shape below to a wire above.

| Step | What you do | Why it is needed |
| --- | --- | --- |
| 1 | Deposit insulator over the lower metal pad | Keeps upper and lower levels apart |
| 2 | Coat with resist | The insulator itself does not respond to light |
| 3 | Align to the lower layer | The hole must sit over the pad |
| 4 | Expose using the "holes" mask | Marks every hole in the field together |
| 5 | Develop | Opens windows in the resist |
| 6 | Etch through the windows | Cuts holes down to the pads |
| 7 | Strip resist | It was only a temporary guard |
| 8 | Deposit metal, then polish flat | Fills the holes and leaves a level surface for the next cycle |

#### Abstract: the invariant rule

> **A chip is a stack of patterns. Each pattern is printed over a whole field at once, then transferred into real material. The stack works only if each pattern lands close enough to the ones it must connect with.**

The position error between a new layer and the layer below is called **overlay** error. Smaller error is better.

### First-Principles Mechanism & Misconceptions

#### Why a shift kills a chip

A contact of width $C$ should sit in the middle of a pad of width $W$. The next pad is a gap $G$ away. Shift the contact sideways by $s$.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 440 270" role="img" aria-label="Aligned versus shifted contact (svg_diagram)" fill="currentColor" font-size="13">  
<title>Aligned versus shifted contact (svg_diagram)</title>  
<text x="20" y="18">Aligned: contact touches pad A only (svg_diagram)</text>  
<rect x="60" y="30" width="80" height="50" fill-opacity="0.6" />  
<rect x="20" y="80" width="160" height="30" fill-opacity="0.2" stroke="currentColor" />  
<rect x="244" y="80" width="160" height="30" fill-opacity="0.2" stroke="currentColor" />  
<text x="75" y="100">Pad A</text>  
<text x="300" y="100">Pad B</text>  
<text x="20" y="148">Shifted 28 nm: contact bridges A and B</text>  
<rect x="172" y="160" width="80" height="50" fill-opacity="0.6" />  
<rect x="20" y="210" width="160" height="30" fill-opacity="0.2" stroke="currentColor" />  
<rect x="244" y="210" width="160" height="30" fill-opacity="0.2" stroke="currentColor" />  
<text x="75" y="230">Pad A</text>  
<text x="300" y="230">Pad B</text>  
<text x="20" y="262">W = 40 nm, C = 20 nm, G = 16 nm (side view)</text>  
</svg>

The **margin** is how far the contact can move and still sit fully on its pad:

$$
m = \frac{W - C}{2}
$$

With $W = 40$, $C = 20$ and $G = 16$ nm, the margin is $m = 10$ nm.

| Shift $s$ | What happens | Electrical result |
| --- | --- | --- |
| 0 to 10 nm | Fully on pad A | Works as designed |
| Over 10, under 26 nm | Partly on pad A | Smaller touching area, more resistance, slower signal |
| 26 to under 30 nm | Touches A **and** B | **Short**: two separate signals are joined |
| 30 nm or more | Misses A entirely, lands on B | **Open** to A (no connection) and wired to the wrong place |

The short begins at $s = m + G$. Pad A is lost completely at $s = (W + C)/2$.

This is an idealized picture with sharp edges and exact widths. Real shapes vary in size, and a very thin leftover gap can leak or break down, so real limits are tighter.

A partial contact matters even when the die still works. More resistance means more wire (RC) delay, so that die might be sold in a slower bin.

> [!question] Faded Example: finish the analysis  
> $W = 50$ nm, $C = 30$ nm, $G = 20$ nm, and the shift is $s = 24$ nm.
>
> 1. Margin: $m = $ ?
> 2. Shift at which a short begins: ?
> 3. Width still overlapping the intended pad: ?
> 4. Verdict on the die?

> [!check]- Answer & Why
>
> 1. $m = (50 - 30)/2 = 10$ nm. The shift of 24 nm exceeds it, so contact is only partial.
> 2. $m + G = 30$ nm. At 24 nm there is no touch, but only 6 nm of gap remains.
> 3. $(50 + 30)/2 - 24 = 16$ nm, out of the contact's 30 nm.
> 4. Connected but degraded: about 53% of the intended touching width, so higher resistance. The thin 6 nm gap is also a reliability risk. "It conducts" is not the same as "it meets spec".

#### Shared error versus scatter

The machine measures alignment marks and then corrects the position. Suppose the margin is 10 nm and five marks read these offsets:

|  | Readings (nm) | Average | Left after removing the average |
| --- | --- | --- | --- |
| Wafer P | 14, 12, 15, 13, 11 | 13 | 1, −1, 2, 0, −2 |
| Wafer Q | 18, −4, 12, −10, 9 | 5 | 13, −9, 7, −15, 4 |

One sideways move fixes wafer P completely. On wafer Q, two spots still exceed the margin, because one move cannot remove scatter. More elaborate corrections can handle regular patterns such as rotation or stretch, but not random differences or sensor noise. A correction is only as good as the measurement behind it.

#### Misconception 1

> [!question] Predict  
> "A machine draws the transistors one at a time." A die has 10 billion transistors. Suppose a tool could draw 1 million per second. How long would **one layer** of a 600-die wafer take?

> [!check]- Answer & Why  
> **Refute:** $10^{10} / 10^6 = 10^4$ seconds per die. For 600 dies that is $6 \times 10^6$ seconds, about **69 days** for one layer. Chips need dozens of layers.
>
> **Repair:** projection through a mask forms all the shapes in a field **together**. Tools that draw shapes one by one with a fine beam do exist, and they are used to make masks and for research. They are not how volume chips are normally printed.

#### Misconception 2

> [!question] Predict  
> "A whole chip is printed in a single exposure." If so, how many masks would a chip need? What would that imply about stacking a gate, contacts and several levels of wiring?

> [!check]- Answer & Why  
> **Refute:** one exposure marks one layer of resist with one flat pattern. It cannot create a gate, then insulator, then contacts, then wires at different heights. Each needs material added or removed in between.
>
> **Repair:** **one exposure = one field, one pattern**. An advanced chip uses several dozen masks and repeats the cycle many times. Several dies may share one exposure, but they receive only one layer from it.

This also affects roadmap claims. Each mask adds one-time cost, and each cycle adds cost and another chance of failure. So a smaller node name alone does not show that a chip is cheaper per transistor or faster.

### Contrasting Cases

| Case | Shapes correct? | Position correct? | Typical pattern of damage | Verdict |
| --- | --- | --- | --- | --- |
| **A.** Whole layer shifted 28 nm (pad geometry above) | Yes | No | Many dies, same kind of short | Overlay failure |
| **B.** Layer slightly stretched, error growing from wafer centre to edge | Yes | Only near centre | Dead or slow dies toward the edge | Overlay failure |
| **C.** Layer shifted 6 nm, margin 10 nm | Yes | Close enough | None from this cause | Acceptable overlay error |
| **Non-example:** dust particle bridges two wires | No | Yes | Scattered individual dies | Killer defect, not overlay |

The diagnostic question is: **is something the wrong shape, or a right shape in the wrong place?** A spatial pattern is a clue, not proof, because defects can also cluster. Measuring the offsets settles it.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, list the steps of one patterning cycle. What job does the resist do, and why is it removed?

> [!check]- Answer & Why  
> Deposit, coat, align, expose, develop, etch or dope, strip.
>
> The resist turns a pattern of light into a physical guard: it uncovers some spots and protects the rest. It is removed because it is a temporary tool, not part of the circuit.

> [!question] 2. Discrimination  
> Classify each report: (i) Dead dies are scattered, and images show particles across wires. (ii) Contacts across one side of the wafer sit off-centre by similar amounts. (iii) Every contact is 4 nm off, margin is 10 nm, and dies fail anyway.

> [!check]- Answer & Why  
> (i) Killer defects: something extra is present.  
> (ii) Overlay error: right shapes, wrong place, with a systematic pattern.  
> (iii) Under the stated margin, this shift does not explain the failures. Look for another cause, such as wrong shape sizes or defects. Seeing *some* offset does not prove it is the culprit.

> [!question] 3. Novel transfer  
> Silicon expands by about 2.6 parts per million for each 1 °C of warming. A wafer warms by 0.1 °C between printing two layers. How far does a point 150 mm from the centre move? Is this a problem with a 10 nm margin?

> [!check]- Answer & Why
>
> $$
> 150 \text{ mm} = 1.5 \times 10^8 \text{ nm}
> $$
>
>
>
> $$
> 1.5 \times 10^8 \times 2.6 \times 10^{-6} \times 0.1 = 39 \text{ nm}
> $$
>
> Uncorrected, yes: 39 nm is nearly four times the margin. The error is zero at the centre and grows toward the edge. A machine can measure marks and correct for uniform stretch, so what matters is the error **left over**. Uneven heating is harder to remove. This is why fabs control temperature tightly.

> [!question] 4. Spiral link: back to the wafer of dead chips  
> A pitch says: "Our defect density is very low, so our yield will be high." What assumption is missing?

> [!check]- Answer & Why  
> It assumes random defects are the main thing killing dies. Low $D$ says nothing about layers lining up. A systematic overlay error can kill or slow many dies together, so $e^{-AD}$ would overpredict good dies. Ask for measured overlay error against the allowed margin, across the **whole wafer**, and for actual tested yield with its conditions.

### Retention Anchors

**Primitives**

- **Mask:** one layer's pattern.
- **Optics:** project a shrunken image onto one field.
- **Resist:** records light and then guards the material beneath.
- **Cycle:** deposit → coat → align → expose → develop → etch or dope → strip.
- **Overlay error:** how far a layer lands from where it belongs relative to another.

**Causal edges**

- Shift beyond margin → smaller contact → more resistance → slower die.
- Larger shift → short, open or wrong connection → dead die.
- Temperature change → wafer changes size → position error grows with distance from centre.
- Shared offset → can be corrected. Scatter and sensor noise → remain.

**Refuted**

- ✗ Transistors are drawn one by one. ✓ A field's shapes are projected together.
- ✗ A chip is printed in one flash. ✓ It is built from dozens of patterned layers.
- ✗ Good shapes guarantee good chips. ✓ They must also be in the right place.

Next comes the other limit on printing: why very fine lines blur.

## Why fine lines blur

## Why fine lines blur

### Advance Organizer

**Where you are:** Chapter 3, *Printing with Light: Where Lithography Binds*. Lithography is the step that prints a chip's patterns with light.

**What you already have:**

- **Waves (ch00.it07):** two waves arriving in step add up, and two arriving half a wavelength apart cancel.
- **Printing (ch03.it01):** light passes through a patterned mask, a lens focuses that pattern onto light-sensitive resist on the wafer, and pattern, etch and deposit cycles build the chip layer by layer.

**The problem solved here:** why a printer cannot shrink its pattern as far as you like, and how to check a claim that says it can.

Throughout, **pitch** ($p$) means the distance from one stripe to the same point on the next. All sizes are as printed on the wafer. Real printers usually shrink the mask pattern on the way down (commonly 4×), and measuring everything at wafer size gives the same result.

> [!question] Entry Prediction  
> A printer uses light of wavelength 248 nm, hitting the mask straight on. Stripes with a 600 nm pitch print clearly. You change to a mask with a 250 nm pitch and keep the same lens. What reaches the resist?
>
> - **A.** The same clear stripes, only smaller
> - **B.** Slightly blurrier stripes
> - **C.** Even light with no stripes
>
> Commit to an answer and a reason before opening the block below.

> [!check]- Answer & Why  
> **C**, for a typical lens with the strength used below. The striped mask splits the light into separate beams. At 600 nm pitch, the side beams leave at about 24° and enter the lens. At 250 nm pitch, they leave at about 83° and miss it. The one beam left carries no stripe information. The rest of the unit shows why, and how tilting the light changes the answer.

### Concrete-to-Abstract Model

#### Step 1: A striped mask splits light into beams

Picture a mask with many equal, evenly spaced slits. Light passing through does not leave as a simple shadow. It leaves in a few distinct directions. This spreading and splitting is called **diffraction from a repeating pattern**, and each direction is a **diffracted beam**.

The reason is ch00.it07. Each slit sends light out over many angles. At most angles, light from the many slits arrives out of step and cancels. At a few angles, neighbouring slits differ by a whole number of wavelengths, so their light adds.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 460 250" width="100%" fill="none" stroke="currentColor" stroke-width="2" role="img">  
<title>Why neighbouring slits add only at certain angles (svg_diagram)</title>  
<line x1="30" y1="80" x2="92" y2="80" stroke-width="6" />  
<line x1="108" y1="80" x2="212" y2="80" stroke-width="6" />  
<line x1="228" y1="80" x2="320" y2="80" stroke-width="6" />  
<line x1="100" y1="20" x2="100" y2="68" />  
<path d="M94 58 L100 70 L106 58" />  
<line x1="220" y1="20" x2="220" y2="68" />  
<path d="M214 58 L220 70 L226 58" />  
<line x1="100" y1="80" x2="186" y2="203" />  
<line x1="220" y1="80" x2="306" y2="203" />  
<line x1="220" y1="80" x2="139.5" y2="136.4" stroke-dasharray="5 4" />  
<line x1="100" y1="80" x2="139.5" y2="136.4" stroke-width="6" />  
<line x1="100" y1="80" x2="100" y2="190" stroke-dasharray="2 4" />  
<path d="M100 120 A40 40 0 0 0 123 113" />  
<g fill="currentColor" stroke="none" font-family="sans-serif" font-size="13">  
<text x="232" y="30">light arrives straight on</text>  
<text x="152" y="70">pitch p</text>  
<text x="106" y="138">θ</text>  
<text x="8" y="220">thick segment = extra path = p × sin θ</text>  
<text x="328" y="85">mask</text>  
</g>  
</svg>

The thick segment is how much farther the left ray travels. The light adds when that extra distance is 0, 1, 2 … wavelengths ($\lambda$):

$$
p \sin\theta = m\lambda \qquad m = 0, \pm1, \pm2, \dots
$$

- $m = 0$ is the **straight beam**, which carries on undeflected.
- $m = \pm 1$ are the first **side beams**, at $\sin\theta_1 = \lambda / p$.

**A smaller pitch gives a larger $\sin\theta_1$, so the side beams fan out wider.**

#### Step 2: Put numbers on it (248 nm light)

| Pitch $p$ | $\lambda / p$ | First side beam angle |
| --- | --- | --- |
| 1000 nm | 0.25 | about 14° |
| 600 nm | 0.41 | about 24° |
| 300 nm | 0.83 | about 56° |
| 200 nm | 1.24 | none exists (a sine cannot exceed 1) |

#### Step 3: The lens catches only a cone

A lens has a finite width, so it can collect light only up to some angle from straight ahead. Its **numerical aperture (NA)** is the sine of that widest angle:

$$
\text{NA} = \sin\theta_{\text{max}}
$$

In this unit there is air between lens and wafer, so NA is below 1. A lens with NA 0.6 catches beams up to about 37°. In the table, the 14° and 24° side beams get in, and the 56° beam misses.

#### Step 4: Stripes need at least two beams

One beam alone lights the wafer **evenly**. When two beams cross, their relative timing changes from place to place across the wafer: in step here (bright), half a wavelength apart there (dark). That rebuilds stripes with the mask's pitch.

So if only the straight beam gets through, the pattern's information never reaches the wafer.

<!-- tapestry-visual:start id=ch03.it02.v1 -->
![Left: a coarse striped mask sends three beams into a lens, producing stripes on the wafer. Right: a fine striped mask sends side beams outside the lens, and the wafer receives even grey light.](Attachments/ch03_it02_v1.jpg)
*Same lens, two masks: the fine pattern's side beams miss, leaving only the straight beam and no stripes.*
<!-- tapestry-visual:end id=ch03.it02.v1 -->

```mermaid
flowchart TD
    A["Smaller pitch p"] --> B["Larger λ ÷ p: side beams fan wider"]
    B --> C{"At least two beams inside the lens cone?"}
    C -- Yes --> D["Beams cross at the wafer: stripes appear"]
    C -- No --> E["One beam only: even light, no stripes"]
```

#### Step 5: The invariant, or resolution limit

**Light straight on.** The lens must catch the straight beam and the side beams, so $\lambda/p \le \text{NA}$:

$$
p_{\min} = \frac{\lambda}{\text{NA}}
$$

**Light tilted.** Tilting the incoming light swings the whole set of beams sideways. Now the straight beam can enter at one edge of the lens and one side beam at the other edge. The other side beam is lost, but two are enough. The full width of the cone is now usable:

$$
p_{\min} = \frac{\lambda}{2\,\text{NA}}
$$

Engineers quote the **half-pitch** ($p/2$), which is the line width when lines and gaps are equal. The **resolution limit** $R$, the smallest printable half-pitch, is written:

$$
R = k_1 \frac{\lambda}{\text{NA}}
$$

Here $k_1$ records how cleverly, and how close to the edge, you are printing:

| $k_1$ | Meaning for dense repeating lines, one exposure (one pass of light through the mask) |
| --- | --- |
| 0.5 or more | Straight-on light can work |
| 0.25 to 0.5 | Needs help such as tilted light; harder as it nears 0.25 |
| Below 0.25 | No stripes: two beams cannot both fit |

#### Step 6: What moves the limit

| Change | Effect on $R$ | What you pay |
| --- | --- | --- |
| Shorter wavelength $\lambda$ | All beam angles narrow; $R$ shrinks in proportion | New light source, lens materials and resist |
| Wider NA | Bigger catching cone; $R$ shrinks as $1/\text{NA}$ | A larger, harder-to-make lens |
| Lower $k_1$ | $R$ shrinks | Fainter stripes and less room for error, which threatens yield. A tilt tuned for one pattern may not suit another |

### Worked → Faded Practice + Misconception Repair

#### Worked example

**Claim:** "Our 248 nm printer with a 0.80 NA lens prints dense lines at 100 nm half-pitch in one exposure."

1. **Convert to pitch:** $2 \times 100 = 200$ nm. *Why:* beam angles depend on the repeat distance.
2. **Test straight-on light:** $248 / 0.80 = 310$ nm. Since 200 is below 310, straight-on light fails. *Why:* the side beams miss.
3. **Test tilted light:** $248 / (2 \times 0.80) = 155$ nm. Since 200 is above 155, two beams can fit.
4. **Find $k_1$:** $k_1 = R \times \text{NA} / \lambda = 100 \times 0.80 / 248 \approx 0.32$.
5. **Judge:** optics allows it, but only with help, and fairly near the floor. *Why this is not yet a yes:* the claim gives no evidence about yield. Ask what was measured, on which pattern, compared with what baseline, and under what conditions.

#### Faded step

> [!question] Finish the audit  
> **Claim:** "Our 365 nm printer with a 0.60 NA lens prints dense lines at 140 nm half-pitch in one exposure."
>
> - Step 1 (done): pitch $= 280$ nm.
> - Step 2 (done): straight-on limit $= 365/0.60 \approx 608$ nm, so straight-on light fails.
> - **Step 3 (yours):** test tilted light.
> - **Step 4 (yours):** find $k_1$ and give a verdict.
> - **Step 5 (yours):** keeping NA at 0.60, would switching to 248 nm light rescue the claim?

> [!check]- Answer & Why
>
> - **Step 3:** $365 / (2 \times 0.60) \approx 304$ nm. The claimed 280 nm is below it, so even tilted light cannot fit two beams into the lens.
> - **Step 4:** $k_1 = 140 \times 0.60 / 365 \approx 0.23$, below 0.25. The claim fails as stated. The smallest half-pitch at the floor is about 152 nm.
> - **Step 5:** $k_1 = 140 \times 0.60 / 248 \approx 0.34$. Optics now allows it with help, because the shorter wavelength narrows the beam angles. Yield still needs evidence.

#### Misconception repair

**"A good enough lens can print any size."** A lens cannot collect a beam that passes outside its edge. The beam's angle is set at the mask by $\lambda$ and $p$, before the light reaches the lens. A flawless lens in air still has NA below 1, so at 248 nm it can never reach even $0.25 \times 248 = 62$ nm half-pitch. Better lens quality sharpens what gets through, but cannot recover what was missed.

**"Nothing smaller than the light's wavelength can be printed."** Take 248 nm light, NA 0.80 and $k_1 = 0.35$. The half-pitch is $0.35 \times 248 / 0.80 \approx 109$ nm, less than half the wavelength. Even the full 217 nm pitch is below 248 nm. A single isolated line can also be made narrower than this half-pitch, for example by trimming it during etching. The limit above is about how **closely lines repeat**.

**"A smaller nanometre label means a proportionally faster, cheaper chip."** A node name is a product label, so a "5 nm" chip does not have lines repeating at anything like that spacing. Speed still depends on switching and wire delay, and cost per transistor on yield, wafer cost and design and mask cost. Audit the printed pitch and measured results, not the label.

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> In four sentences or fewer, explain to a colleague why very fine stripes disappear altogether instead of printing as tiny, faint copies. Then say what a shorter wavelength changes.

> [!check]- Answer & Why  
> A repeating mask splits light into beams, and finer pitch sends the side beams to wider angles. The lens catches only a limited cone. Stripes are created by at least two beams crossing, so when only one gets in, the wafer is lit evenly. A shorter wavelength narrows every side beam's angle, letting a finer pitch fit through the same lens.
>
> A good answer contains the whole chain: **pitch → angle → lens cone → number of beams → image**. "The light is too big to fit through the slits" misses it.

> [!question] Apply it to new claims
>
> 1. A startup says its flawless NA 0.90 lens will print dense memory lines at 90 nm half-pitch with 365 nm light in one exposure. Do you fund it on this claim?
> 2. A factory prints at 365 nm, NA 0.60, $k_1 = 0.35$. It can move to **either** 248 nm light **or** an NA 0.80 lens. Assuming $k_1$ stays the same, which prints finer?
> 3. A press release says: "We printed one 90 nm line with 365 nm light, so the resolution limit is broken." What do you ask?

> [!check]- Answer & Why
>
> 1. **No.** $k_1 = 90 \times 0.90 / 365 \approx 0.22$, below the floor. The best this setup could approach is about 101 nm. Flawlessness does not widen the cone.
> 2. **248 nm light.** Today: $0.35 \times 365 / 0.60 \approx 213$ nm. New light: $0.35 \times 248 / 0.60 \approx 145$ nm. New lens: $0.35 \times 365 / 0.80 \approx 160$ nm. The assumption that $k_1$ stays fixed needs checking, since a new wavelength brings a new resist and new problems.
> 3. **Ask for the pitch of a dense repeating pattern.** One narrow line does not show that lines can be packed closely. Also ask how the line was made (etch trimming?), the baseline, and the yield.

### Retention Anchors

**Core primitives**

- **Diffraction:** a repeating pattern splits light into beams, with $\sin\theta_1 = \lambda/p$ for straight-on light.
- **NA:** the sine of the widest angle the lens can catch.
- **Resolution limit:** smallest half-pitch $R = k_1 \lambda / \text{NA}$.

**Causal edges**

- Smaller pitch → wider beams → fewer caught.
- Fewer than two beams → no stripes.
- Shorter $\lambda$ → narrower beam angles → finer pitch.
- Wider NA → larger cone → finer pitch.
- Tilted light → two beams can use the full lens width → $k_1$ can approach 0.25.

**Boundary conditions**

- The 0.25 floor applies to **dense repeating patterns in one exposure**, not to the width of an isolated line.
- The sharp cut-off describes light arriving from exactly one direction. Real printers light the mask from a range of directions, so stripes fade more gradually near the limit.
- Passing the optics test means "not ruled out", not "ready to manufacture at good yield".

## Three ways to print smaller

## Three ways to print smaller

### Advance Organizer

In **Why fine lines blur**, you saw that a fine repeating pattern spreads light into wide angles (diffraction), and if the lens cannot catch enough of that spread, the lines smear together. The limit is:

$$
R = k_1 \times \frac{\lambda}{NA}
$$

- $R$ is the smallest **half-pitch**: half the repeat distance of "line plus gap."
- $\lambda$ is the light's wavelength.
- $NA$ (numerical aperture) measures how wide a cone of light the optics gather.
- $k_1$ scores how cleverly the process is run. For one exposure of evenly repeating lines, it cannot go below 0.25.

That gives three routes: **raise NA**, **shorten λ**, or **stop asking one exposure to do the whole job**.

> [!question] Entry Prediction  
> A factory's tool uses 193 nm light with air between lens and wafer, $NA = 0.93$ and $k_1 = 0.28$. You need a 20 nm half-pitch.
>
> 1. What can the tool print?
> 2. If you print the layer in two passes instead, will it cost about the same as one?

> [!check]- Answer & Why
>
> 1. $0.28 \times 193 / 0.93 \approx 58$ nm, nearly three times too coarse. Even a perfect $k_1 = 0.25$ gives only about 52 nm, so process skill alone cannot close the gap.
> 2. No. A second pass repeats costly steps, needs alignment to the first, and gives defects another chance to appear. The numbers are worked below.

### Chunked Structure & Dual Coding

```mermaid
flowchart TD
    F["Need finer lines than one tool can print"]
    F --> A["Raise NA<br/>water under the lens"]
    F --> B["Shorten wavelength<br/>extreme ultraviolet"]
    F --> C["Split the layer<br/>multiple patterning"]
    A --> AP["Price: water handling,<br/>new defect sources"]
    B --> BP["Price: vacuum, mirrors,<br/>very costly tool"]
    C --> CP["Price: more steps and masks,<br/>alignment risk"]
```

#### Route 1: Put water under the lens

**Water-immersion deep ultraviolet** keeps the 193 nm light (invisible "deep ultraviolet") and fills the thin space between the last lens and the wafer with very pure water.

Why it works: $NA = n \times \sin\theta$. Here $\theta$ is the half-angle of the light cone, and $n$ (**refractive index**) says how strongly a material slows and bends light.

| Between lens and wafer | $n \times \sin\theta$ | $NA$ | $R$ at $k_1 = 0.28$ |
| --- | --- | --- | --- |
| Air | $1.00 \times 0.93$ | 0.93 | 58 nm |
| Water | $1.44 \times 0.94$ | 1.35 | 40 nm |

Production tools of this kind reach NA 1.35, with resolution down to about 38 nm. [asml](https://asml.com/en/products/duv-lithography-systems/twinscan-nxt2000i)

**Price:** water must flow under a fast-moving lens without leaving droplets or bubbles. Either can spoil the pattern, which raises defect density $D$.

#### Route 2: Use much shorter light

**Extreme ultraviolet (EUV)** uses 13.5 nm light. Glass, water and even air absorb it, so:

- the light path is in **vacuum** (the air is pumped out);
- lenses are replaced by **mirrors** built from many thin layers;
- the mask reflects light instead of letting it through.

A standard EUV tool has $NA = 0.33$ and prints about 13 nm in a single exposure. [tomshardware](https://www.tomshardware.com/tech-industry/semiconductors/asml-lithograpy-roadmap-examined-from-duv-to-hyper-na?type=News)

The wavelength is 14 times shorter, but NA is also about 4 times smaller. At equal $k_1$, compare $\lambda / NA$:

$$
\frac{193/1.35}{13.5/0.33} = \frac{143}{40.9} \approx 3.5
$$

So the gain over water immersion is about **3.5 times**, not 14.

**Price:** each mirror reflects only about 70% of the light. Over an illustrative 10 mirrors, $0.7^{10} \approx 0.03$, so about 3% arrives. That calls for a very powerful light source and a complex machine, at roughly $180 million per tool. [tomshardware](https://www.tomshardware.com/tech-industry/semiconductors/asml-lithograpy-roadmap-examined-from-duv-to-hyper-na?type=News)

A newer version, **High-NA EUV**, pulls the NA lever too. It raises NA to 0.55 for about 8 nm resolution, at roughly $380 million. [electronics-insider](https://electronics-insider.com/blog/asml-high-na-euv-maskless-lithography-2026)

#### Route 3: Print one layer in pieces

**Multiple patterning** builds one dense layer from two or more easier patterning rounds. The light and lens stay the same.

The simplest form prints every other line, **etches** it (cuts it permanently into the material underneath), then prints and etches the lines in between.

**Figure: two masks make one fine pattern (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 225" width="100%" role="img" aria-label="Two interleaved exposures halve the pitch; a shifted second exposure makes uneven gaps">  
<title>Pitch splitting and overlay error (svg_diagram)</title>  
<g font-size="13" fill="currentColor">  
<text x="4" y="30">A alone</text><text x="4" y="75">B alone</text><text x="4" y="120">A + B aligned</text><text x="4" y="165">B shifted 3 nm</text>  
<text x="203" y="205" text-anchor="middle">23 nm</text><text x="283" y="205" text-anchor="middle">17 nm</text>  
</g>  
<g fill="`#3b7dd8`">  
<rect x="140" y="12" width="40" height="28" /><rect x="300" y="12" width="40" height="28" /><rect x="460" y="12" width="40" height="28" />  
<rect x="140" y="102" width="40" height="28" /><rect x="300" y="102" width="40" height="28" /><rect x="460" y="102" width="40" height="28" />  
<rect x="140" y="147" width="40" height="28" /><rect x="300" y="147" width="40" height="28" /><rect x="460" y="147" width="40" height="28" />  
</g>  
<g fill="`#e0862b`">  
<rect x="220" y="57" width="40" height="28" /><rect x="380" y="57" width="40" height="28" /><rect x="540" y="57" width="40" height="28" />  
<rect x="220" y="102" width="40" height="28" /><rect x="380" y="102" width="40" height="28" /><rect x="540" y="102" width="40" height="28" />  
<rect x="226" y="147" width="40" height="28" /><rect x="386" y="147" width="40" height="28" /><rect x="546" y="147" width="40" height="28" />  
</g>  
<g stroke="currentColor" stroke-width="1.5">  
<line x1="180" y1="186" x2="226" y2="186" /><line x1="266" y1="186" x2="300" y2="186" />  
</g>  
</svg>

Each exposure repeats every 80 nm, but together they repeat every 40 nm (a 20 nm half-pitch). The bottom row shows the catch: an **overlay** error of 3 nm turns equal 20 nm gaps into 23 nm and 17 nm.

In formula terms, each exposure still obeys $R = k_1 \lambda / NA$. The **finished layer** ideally has half-pitch $R/2$ with two rounds, or $R/4$ with four.

#### Worked example: what the second pass costs

All figures here are made up to show the logic. A wafer holds 500 dies, and 10 layers are very fine. Compare printing them once with a tool that can manage it, or twice.

| Step | One pass | Two passes | Why |
| --- | --- | --- | --- |
| Patterning, 10 layers | $700 | $1,500 | Extra exposure, etch and cleaning |
| All other wafer cost | $8,000 | $8,000 | Held equal |
| Wafer cost | $8,700 | $9,500 | Add the two |
| Yield from these layers | $0.99^{10} = 0.904$ | $0.99^{20} = 0.818$ | Each round is another chance of a killer defect |
| Good dies | 452 | 409 | $500 \times$ yield |
| Cost per good die | $19.25 | $23.23 | Wafer cost ÷ good dies |

The two-pass die costs about **21% more**, and the patterning bill itself more than doubles. Two passes also need two masks per layer, which raises the one-time cost.

This assumes each round independently spares a die 99% of the time and ignores other yield losses. Real defects cluster, so treat it as a model.

#### Faded example: your turn

> [!question] Fill in the steps  
> A layer needs a **10 nm** half-pitch. Water immersion gives $R = 40$ nm per exposure. Standard EUV gives $0.32 \times 13.5 / 0.33 \approx 13$ nm.
>
> 1. How many immersion patterning rounds are ideally needed?
> 2. How many standard EUV rounds?
> 3. Would one High-NA exposure ($NA = 0.55$, $k_1 = 0.32$) be enough?
> 4. Name the price of each option.

> [!check]- Answer & Why
>
> 1. $40 / 10 = 4$ rounds. Each split shares the job but leaves the optics unchanged.
> 2. Two rounds, since $13 / 2 = 6.5$ nm meets the target. One round at 13 nm does not.
> 3. Yes: $0.32 \times 13.5 / 0.55 \approx 7.9$ nm.
> 4. Immersion pays in many steps, masks and alignment risk. Standard EUV pays for a costly tool **and** a second round. High-NA pays for a far costlier tool to get back to one round. Resolution alone does not pick the cheapest.

### Discriminative Contrast

**EUV did not remove process tricks.** It moved the point where they are needed. TSMC, a major contract chipmaker, chose to extend its standard EUV tools with multiple patterning for its 2 nm and A16 generations. Intel, by contrast, has put High-NA into high-volume production on selected layers of its 18A generation. [semiconductor.sbnmediastudio.com](https://semiconductor.sbnmediastudio.com/articles/imec-asml-exe5200-high-na-euv-sub2nm)[insidedeeptech](https://www.insidedeeptech.com/euv-lithography-asml-machines-full-guide/)

**EUV did not replace immersion.** Even on a TSMC "3 nm" chip, only a handful of critical layers use EUV, and most patterning still uses immersion. [tomshardware](https://www.tomshardware.com/tech-industry/semiconductors/asml-lithograpy-roadmap-examined-from-duv-to-hyper-na?type=News)

| Confusable pair | First | Second |
| --- | --- | --- |
| Two masks vs. **spacer** method | Second exposure must be aligned to the first | Coat the sides of printed ridges, then remove the ridges. The two thin side strips double the line count without a second alignment, but add deposit and etch steps, often plus a trimming mask |
| Multiple patterning vs. multiple layers | **One** layer made in several rounds | Different layers stacked to build the circuit |
| Water's $NA$ gain vs. shorter wavelength | Count water once, inside $NA = n\sin\theta$ | Keep $\lambda = 193$ nm in the formula |
| Finer printing vs. better chip | Smaller $R$ | Speed and cost also depend on wires, leakage, yield and price. A "3 nm" label is a product name, not a half-pitch |

### Exit Check (Retrieval & Discrimination)

> [!question] 1. Roadmap claim  
> "We bought standard EUV tools, so our 9 nm half-pitch layer needs only one pass." Judge it, using $R \approx 13$ nm.

> [!check]- Answer & Why  
> It fails. One exposure reaches about 13 nm, which is coarser than 9 nm. Two rounds could ideally reach 6.5 nm, so the plan must include the extra steps, masks and alignment. Another route is High-NA at about 8 nm, with its higher tool price.

> [!question] 2. Investment pitch  
> "We already own immersion tools, so double patterning costs about the same as single patterning." Name what is missing.

> [!check]- Answer & Why  
> Owning the tool removes a new purchase, not the cost of using it again. The layer still needs more exposure or deposit and etch work. It may need another mask, must control alignment or spacer thickness, and can lose yield. Compare **cost per good die**, not tools owned.

> [!question] 3. Calculate and qualify  
> Six layers each survive a patterning round with chance 0.995. Compare the yield from one round per layer with four rounds per layer. What assumption would you question before choosing?

> [!check]- Answer & Why  
> One round: $0.995^{6} \approx 0.970$. Four rounds: $0.995^{24} \approx 0.887$. Every round compounds. Question whether both routes really have the same 0.995: different tools and steps can have different defect rates. Yield also does not settle cost, because tool and mask prices differ.

> [!question] 4. Find the error  
> "Water shrinks 193 nm light to 134 nm and raises NA to 1.35, so $R = 0.28 \times 134 / 1.35$."

> [!check]- Answer & Why  
> Water's benefit is counted twice. $NA = 1.35$ already includes $n = 1.44$. Use $0.28 \times 193 / 1.35 \approx 40$ nm.

### Retention Anchors

- **Water:** raises $NA$. Price: wet-process complexity and defect risk.
- **EUV:** shortens $\lambda$. Price: vacuum, mirrors, strong source, costly tool.
- **Multiple patterning:** splits the layer. Price: steps, masks or films, alignment or thickness control, yield.
- **High-NA:** EUV plus a larger $NA$, at a higher tool price.
- **14 times shorter light ≠ 14 times finer print**, because NA changed too.
- **Two rounds ≠ one round's cost.** Judge by cost per good die.

## Sharper has a price: focus and randomness

## Sharper has a price: focus and randomness

### Advance Organizer

A chip team moves one layer to a much finer pattern. The mask has been checked and is flawless, yet yield falls from about 90% to under 40%. Some failures sit where the wafer surface is slightly uneven. Others are a single missing hole, in a **different place on each die**.

Finer printing caused both. This unit explains how, so you can question any roadmap that promises sharper features for free.

**What you are building on**

- **Chances and averages:** independent chances multiply, and averages over many events are steadier than averages over few.
- **Waves:** waves add where their peaks line up and cancel where peaks meet troughs.
- **Yield curve:** if a die has area $A$ and killer defects occur at density $D$, yield is about $e^{-DA}$.
- **Printing smaller:** water immersion (larger numerical aperture, NA), extreme ultraviolet or EUV (shorter wavelength) and multiple patterning each shrink what can be printed.

**Three new ideas:** depth of focus, randomness from counting photons, and the trade between exposure dose and speed.

> [!question] Entry Prediction  
> A fab halves the width of the lines it prints by doubling NA. Nothing else about the process changes. Commit to an answer for each:
>
> 1. Must the wafer surface height now be controlled more tightly, less tightly, or the same? By roughly what factor?
> 2. Will two dies printed from the same mask with the same settings come out identical?

> [!check]- Answer & Why
>
> 1. **More tightly, by about 4 times** in the simple model below. The light converges more steeply, and the finer lines also tolerate less blur.
> 2. **No.** Light arrives in separate packets, and the number landing on any tiny spot varies by chance. The smaller the spot, the larger that variation is compared with the average.

---

### Intuition to Formalism (Concreteness Fading)

#### Part A: Why sharp focus is shallow

**Concrete.** Focus sunlight to a dot with a magnifying glass. Move the paper slightly nearer or farther and the dot smears into a disc. A wide lens held close, which makes a steep cone of light, smears much faster than a narrow one.

In a chip printer the "paper" is the resist, the light-sensitive film on the wafer. A larger NA means light arrives in a wider cone. The half-angle of that cone is $\theta$, and in air or vacuum $\text{NA} = \sin\theta$.

**Representational.** Both surfaces below are the same distance $z$ away from perfect focus.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 250" width="100%" role="img" aria-label="Two light cones with the same focus error; the wider cone produces a much larger blur">  
<title>Narrow and wide light cones at the same focus error (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="1.5" fill="none">  
<path d="M115.2 30 L150 160 L160.7 200 M184.8 30 L150 160 L139.3 200" />  
<path d="M341 30 L450 160 L483.6 200 M559 30 L450 160 L416.4 200" />  
<path d="M60 160 H240 M330 160 H570" stroke-dasharray="6 5" />  
<path d="M60 200 H240 M330 200 H570" stroke-width="1" />  
<path d="M150 30 V200 M450 30 V200" stroke-dasharray="2 4" stroke-width="1" />  
<path d="M220 160 V200 M540 160 V200" />  
</g>  
<path d="M139.3 200 H160.7 M416.4 200 H483.6" stroke="currentColor" stroke-width="7" />  
<g fill="currentColor" font-size="13" text-anchor="middle">  
<text x="150" y="18">Small NA: narrow cone</text>  
<text x="450" y="18">Large NA: wide cone</text>  
<text x="160" y="80">θ</text>  
<text x="472" y="100">θ</text>  
<text x="232" y="185">z</text>  
<text x="552" y="185">z</text>  
<text x="150" y="220">small blur</text>  
<text x="450" y="220">large blur</text>  
<text x="300" y="243">dashed = focus plane, solid = actual surface</text>  
</g>  
</svg>

**Abstract.** The small triangle below the focus point has the same shape as the big cone above it. Triangles with the same shape (**similar triangles**) have the same side ratios. That ratio, sideways distance divided by height, is called the **tangent** of the angle, $\tan\theta$. So the blur radius $r$ is:

$$
r = z \times \tan\theta
$$

If the largest blur you can accept is $b$, the largest focus error you can accept is:

$$
z_{max} = \frac{b}{\tan\theta}
$$

A larger NA hurts **twice**:

1. The cone is steeper, so $\tan\theta$ is larger and blur grows faster.
2. The lines are finer, so the acceptable blur $b$ is smaller. It shrinks in step with wavelength ÷ NA.

For gentle cones, $\tan\theta \approx \sin\theta = \text{NA}$. Combining the two effects gives the **depth of focus (DOF)**, the range of surface heights that still prints acceptably:

$$
\text{DOF} \approx k_2 \frac{\lambda}{\text{NA}^2}
$$

Here $\lambda$ is the wavelength and $k_2$ is a constant that depends on the process and on how much blur you accept. Ray drawings give the trend, not an exact value. A wave calculation, asking when the centre and edge light drift too far out of step to add well, gives the same $\lambda/\text{NA}^2$ form.

#### Worked example: EUV at NA 0.33 versus NA 0.55

Wavelength stays at 13.5 nm.

| Step | Calculation | Why |
| --- | --- | --- |
| 1. Line width change | $0.33/0.55 = 0.60$ | Width scales with $1/\text{NA}$, so acceptable blur does too |
| 2. Cone angles | $\sin\theta = 0.33$ and $0.55$, so $\tan\theta \approx 0.35$ and $0.66$ | Steeper cone, faster blur |
| 3. Window change, triangles | $0.60 \times (0.35/0.66) \approx 0.32$ | Both penalties multiply |
| 4. Window change, shortcut | $(0.33/0.55)^2 = 0.36$ | Quick estimate, close to step 3 |

Lines get 1.67 times finer, while the focus window shrinks to roughly **one third**.

With an illustrative $k_2 = 1$, the window goes from about 124 nm to 45 nm. Suppose surface heights across a wafer span 60 nm, from unevenness and earlier layers. The old window covers that span. The new one cannot, so some spots print blurred.

> [!question] Faded example: your turn  
> At 193 nm in air, NA rises from 0.60 to 0.90. Use the shortcut with $k_2 = 1$.
>
> 1. How much finer can the lines be?
> 2. Old DOF $= 193 / \underline{\quad} = \underline{\quad}$ nm
> 3. New DOF $= 193 / \underline{\quad} = \underline{\quad}$ nm

> [!check]- Answer & Why
>
> 1. $0.90/0.60 = 1.5$ times finer.
> 2. $193/0.36 \approx 536$ nm.
> 3. $193/0.81 \approx 238$ nm.
>
> The window falls to 44% of its old size, because NA enters **squared**. These cones are steep, so treat the shortcut as a rough estimate.

#### Part B: Why identical settings give different results

**Concrete.** Light delivers energy in separate packets called **photons**. Picture light rain on paving tiles. After a short shower, large tiles all look about equally wet. Among tiny tiles, some catch several drops and others almost none, although the rain fell evenly on average.

<!-- tapestry-visual:start id=ch03.it04.v1 -->
![Left panel: large tiles with similar numbers of raindrops. Right panel: tiny tiles with very uneven numbers, some with none.](Attachments/ch03_it04_v1.jpg)
*Same average, different reliability: small targets collect few drops and vary more.*
<!-- tapestry-visual:end id=ch03.it04.v1 -->

In this analogy, drops are photons, tiles are small patches of resist, and the length of the shower is the amount of light given. The analogy breaks in one way: resist is not a passive tile. Each absorbed photon sets off chemical reactions that have randomness of their own.

The amount of light given is the **dose**: energy per area, usually in millijoules (thousandths of a joule) per square centimetre, mJ/cm².

**Representational.** For independently arriving photons, a standard counting result says that if the average count is $N$, the typical spread around it is about $\sqrt{N}$. The square root $\sqrt{N}$ is the number that gives $N$ when multiplied by itself.

| Average count $N$ | Typical spread $\sqrt{N}$ | Spread as a share of average |
| --- | --- | --- |
| 25 | 5 | 20% |
| 100 | 10 | 10% |
| 400 | 20 | 5% |
| 10,000 | 100 | 1% |

**Abstract.**

$$
\text{relative spread} \approx \frac{1}{\sqrt{N}}
$$

More photons give a steadier result. Cutting the relative spread in half takes **four times** as many.

#### Worked example: from photon count to yield

At EUV, a dose of 30 mJ/cm² delivers about 20 photons to each square nanometre. Assume, for illustration, that the resist absorbs 20% of them, and that a patch fails if it gets less than 70% of its average.

| Step | 10 nm square patch | 5 nm square patch |
| --- | --- | --- |
| Photons arriving | $100 \times 20 = 2000$ | $25 \times 20 = 500$ |
| Photons absorbed ($N$) | 400 | 100 |
| Typical spread | 20 | 10 |
| Shortfall needed to fail | $400 - 280 = 120$ | $100 - 70 = 30$ |
| Shortfall in spreads | 6 | 3 |
| Approximate chance of failure | 1 in a billion | 1 in 700 |

The last row comes from standard statistics tables: a count rarely lands many spreads below its average. Halving the patch width cuts the photons to a quarter and makes failure about a **million times** more likely.

Such random failures are called **stochastic defects** ("stochastic" means governed by chance). Examples are a hole that never opens, a line that breaks, or two lines that join.

A die holds enormous numbers of these spots. Let $M$ be the number of spots and $p$ the failure chance of each. Every spot must survive, and independent chances multiply, so for tiny $p$:

$$
Y_{random} = (1-p)^M \approx e^{-pM}
$$

This is your yield curve, with $pM$ playing the part of $DA$. For $M$ = 100 million:

- $p$ = 1 in a billion gives $pM = 0.1$, so yield from this cause is about **90%**.
- $p$ = 1 in 100 million gives $pM = 1$, so yield is about **37%**.

A change in an extremely rare event can wreck a die, because the die takes that risk 100 million times. These are the figures behind the opening story.

#### Part C: Buying steadiness with time

You can collect more photons by giving a higher dose. In practice this means using a resist designed to need more light. Simply overexposing the same resist would change the size of the printed features.

The cost is time:

$$
\text{light-on time} = \frac{\text{dose} \times \text{area}}{\text{light power reaching the wafer}}
$$

**Worked example.** A 300 mm wafer has an area of about 707 cm². Assume 2 watts (2 joules each second) of light reach it.

| Dose | Energy per wafer | Light-on time |
| --- | --- | --- |
| 30 mJ/cm² | 21.2 J | 10.6 s |
| 60 mJ/cm² | 42.4 J | 21.2 s |
| 120 mJ/cm² | 84.8 J | 42.4 s |

To give a 5 nm patch the same 400 absorbed photons that the 10 nm patch had, dose must rise from 30 to 120 mJ/cm². At the same power, light-on time becomes **four times longer**. These times exclude moving and measuring the wafer.

> [!question] Faded example: your turn  
> Raise the dose for the 5 nm patch from 30 to only 60 mJ/cm². Find the absorbed count, the spread, the number of spreads to the 70% failure line, and the light-on time.

> [!check]- Answer & Why
>
> - Absorbed count: $100 \times 2 = 200$.
> - Spread: $\sqrt{200} \approx 14$.
> - Failure line: $200 \times 0.3 = 60$ photons below average, so $60/14 \approx 4.2$ spreads.
> - Light-on time: 21.2 s, double the original.
>
> Statistics tables put the failure chance near 1 in 90,000. That is much better than 1 in 700 and still far worse than 1 in a billion. Doubling the dose narrows the relative spread only by a factor of $\sqrt{2}$.

---

### First-Principles Mechanism & Misconceptions

```mermaid
flowchart TD
    A["Want finer features"] --> B["Raise NA"]
    A --> C["Shorten wavelength"]
    B --> D["Wider light cone"]
    D -->|"window falls with NA squared"| E["Shallower depth of focus"]
    C -->|"window falls with wavelength"| E
    A --> F["Smaller patches of resist"]
    C --> G["More energy in each photon"]
    F --> H["Fewer photons per patch at a given dose"]
    G --> H
    H --> I["Larger relative spread in counts"]
    I --> J["More stochastic defects"]
    E --> K["Uneven spots print blurred"]
    J --> L["Lower die yield"]
    K --> L
    J -.->|"remedy: more dose"| M["Longer light-on time"]
```

**Why shorter wavelength worsens the count.** A photon's energy rises as wavelength falls. A 13.5 nm photon carries about 14 times the energy of a 193 nm photon. The same dose therefore contains about **14 times fewer** photons.

**Where the simple rules stop**

- The focus shortcut assumes a gentle cone. In water immersion, the same NA means a narrower cone inside the water, which buys back some focus depth.
- The $\sqrt{N}$ rule covers only photon counting. Uneven resist molecules and random chemistry also cause failures, so more dose cannot remove all of them.
- The two prices can interact. A shallow focus window favours thinner resist, and a thinner film generally absorbs fewer photons.

#### Misconception 1: "Better resolution has no downside"

> [!question] Predict  
> Two options each make lines 2 times finer: double NA, or halve the wavelength. Do they cost the same focus depth?

> [!check]- Answer & Why  
> **Refute:** Neither is free, and they are not equal. With $\text{DOF} \propto \lambda/\text{NA}^2$ (where $\propto$ means "scales with"), doubling NA leaves **one quarter** of the window. Halving $\lambda$ leaves **one half**.
>
> **Repair:** Ask of any resolution gain, "Which knob was turned, and what happens to focus depth and photon count?" Halving $\lambda$ also doubles each photon's energy, so a given dose holds half as many.

#### Misconception 2: "The same mask prints identically every time"

> [!question] Predict  
> Two dies get the same mask, tool, resist and dose. One has a missing hole. Must something have been set wrong?

> [!check]- Answer & Why  
> **Refute:** No. The settings fix the **average** number of photons per patch, not the actual number. One patch can receive an unusually low count by chance.
>
> **Repair:** A mask defines the intended pattern. Each exposure is a fresh random draw around it, so reliability is stated as a failure chance per feature.

---

### Contrasting Cases

| Case | What you see | Cause | Does more dose help? |
| --- | --- | --- | --- |
| **Focus failure** | Blur where the surface is too high or low | Focus error exceeds the window | No. It adds photons without flattening the surface |
| **Photon-count failure** | Isolated missing holes or joined lines, differing from die to die | Too few photons in small patches | Yes, partly, at the cost of time |
| **Non-example: mask flaw** | The same fault at the same position in every copy of the mask pattern | A repeatable error in the pattern itself | No. Repair or replace the mask |

**A claim to resist: "A smaller node label means a faster, cheaper chip."** The label is a product name, not a measurement of speed or cost. Even a real gain in printed detail can require more dose, more light-on time and tighter focus control, and may lower yield. Cheaper or faster has to be shown separately, with a stated baseline.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without notes, sketch a light cone and explain why raising NA shrinks depth of focus **twice over**.

> [!check]- Answer & Why  
> A focus error $z$ makes a blur of radius $z \tan\theta$, by similar triangles. Raising NA widens the cone, so blur grows faster with $z$. It also makes the features finer, so less blur is acceptable. Together these give roughly $\lambda/\text{NA}^2$.

> [!question] 2. Discrimination  
> Holes are missing at different positions on each die. A higher-dose resist cuts the rate sharply but does not eliminate the fault. Is this a mask flaw, a focus problem or photon-count randomness?

> [!check]- Answer & Why  
> Mainly **photon-count randomness**. Changing positions argue against a mask flaw, and strong improvement with dose points to counting. The remaining failures could come from resist chemistry, particles or other causes, so further tests are needed.

> [!question] 3. Novel transfer  
> A pitch says: "Our new tool doubles NA at the same wavelength. Lines are half as wide, and with the same dose and light power, yield and exposure speed are unchanged." What is wrong or missing?

> [!check]- Answer & Why
>
> - Exposure light-on time can indeed stay the same at equal dose, power and area.
> - A patch half as wide has a quarter of the area, so it gets a quarter of the photons. Its relative spread **doubles**, and unchanged yield is not credible without evidence.
> - Depth of focus falls to about a quarter. Ask how flatness and resist thickness will be handled.
> - Restoring the photon count would take about 4 times the dose, and so 4 times the light-on time at the same power.
> - Ask for measured failure rates per feature, the dose at which they were measured and the feature size.

> [!question] 4. Spiral link  
> A die has 500 million critical spots, each failing randomly with a chance of 2 in a billion. Other defects give $DA = 0.2$. Assuming the causes are independent, what is the die yield?

> [!check]- Answer & Why  
> $pM = (2 \times 10^{-9}) \times (5 \times 10^{8}) = 1$.
>
> Independent survival chances multiply, so the exponents add:
>
> $$
> Y = e^{-0.2} \times e^{-1} = e^{-1.2} \approx 30\%
> $$
>
> Without the random printing failures, yield would be about 82%.

---

### Retention Anchors

**Primitives**

- **Depth of focus:** the range of surface heights that still prints acceptably.
- **Dose:** light energy delivered per area.
- **Stochastic defect:** a failure caused by chance variation at tiny scales.

**Causal edges**

- Higher NA → wider cone and finer lines → focus window falls roughly as $1/\text{NA}^2$.
- Smaller patch or fewer photons → relative spread rises as $1/\sqrt{N}$ → more random failures.
- Rare failure per spot × huge number of spots → real yield loss, $e^{-pM}$.
- Higher dose → fewer photon-count failures, but longer light-on time at the same power.

**Refuted**

- ~~Better resolution is free.~~ It can cost focus depth, photons per feature and time.
- ~~The same mask prints identically.~~ Each exposure varies by chance around the intended pattern.

## The scanner as a factory bottleneck

## The scanner as a factory bottleneck

Picture a bakery with one special oven, where every cake must go into that oven 12 separate times. To know how many cakes leave the shop each month, count **oven visits**.

A chip factory (a "fab") works like this. The oven is the **scanner**, the machine that shines a mask's pattern onto a wafer's light-sensitive resist. A wafer comes back to the scanners again and again as its layers are built.

### Advance Organizer

**Goal:** work out how many wafers per month a set of scanners can support, and predict the drop when passes, dose or downtime rise.

**Use this when** someone states a monthly output, a tool count or a gain from new equipment.

**Quick refreshers**

- **Percentages compound:** keeping 80% and then 90% of that leaves 72%, so the total loss is 28%, not 30%.
- **Three ways to print smaller:** use a shorter wavelength, a larger numerical aperture or a lower $k_1$, and very fine layers may also be split across several exposures (multiple patterning).
- **Sharper has a price:** focus gets shallower as numerical aperture rises, and too little light dose causes more random printing defects.

**Three new terms**

| Term | Plain meaning |
| --- | --- |
| **Wafer passes per hour** | How many times per hour a scanner can take a wafer and expose one pattern on it |
| **Uptime** | The share of hours in which the machine is able to run |
| **Bottleneck step** | The step in the line that can process the fewest wafers per month |

> [!question] Entry Prediction  
> A sales pitch says: "Each scanner does 200 wafers an hour. You will have 4. Each wafer needs 12 passes. A month has 720 hours, so you can make 48,000 wafers a month."
>
> 1. Will the real figure be higher or lower? Name two reasons.
> 2. If you also buy more etching machines, will monthly output rise?

> [!check]- Answer & Why
>
> 1. **Lower.** The "200" was measured at a particular light dose, and your process may need more light, which takes longer. The pitch also assumes every machine can run all 720 hours. In the example below, the real figure is 28,800.
> 2. **Only if etching was the slowest step.** Otherwise the new machines spend more time waiting.

### Conceptual Why + Worked Example

**Fab Alpha** (all fab numbers in this unit are invented for practice):

- 4 identical scanners
- Brochure: 200 passes per hour at a dose of 30 mJ/cm² (millijoules of light energy on each square centimetre)
- Your process needs a dose of 45 mJ/cm²
- Uptime: 80%
- 12 scanner passes per wafer
- One month = 30 days × 24 hours = 720 hours

A real brochure figure also comes with conditions. **[Verified]** ASML's NXE:3800E, an extreme ultraviolet scanner, is specified at 220 or more wafers per hour at 30 mJ/cm², measured with 96 full fields per wafer. A *field* is one exposed rectangle, and the scanner covers a wafer with a grid of them. Change the dose or the number of fields and the rate can change. [asml](https://asml.com/en/products/euv-lithography-systems/twinscan-nxe-3800e)[euvlitho](https://euvlitho.com/2023/P62.pdf)

#### Step 1: Find the rate at *your* dose

Turn the rate into seconds per pass: $3600 \div 200 = 18$ seconds.

Those seconds have two parts:

- **Handling** (loading, moving, lining up): 6 s here. More dose does not change it.
- **Exposing:** 12 s here. With the same lamp brightness, 1.5 times the dose takes 1.5 times as long.

So exposing becomes $12 \times 45/30 = 18$ s, one pass takes $6 + 18 = 24$ s, and the rate is $3600 \div 24 = 150$ passes per hour.

**Figure 1: Where the seconds in one pass go** (svg_diagram)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 700 170" width="100%" role="img">  
<title>Time per pass at two doses (svg_diagram)</title>  
<g font-family="sans-serif" font-size="14">  
<text x="140" y="45" text-anchor="end" fill="currentColor">Dose 30 (brochure)</text>  
<rect x="150" y="25" width="108" height="32" fill="`#a9b0ba`" />  
<rect x="258" y="25" width="216" height="32" fill="`#f0b443`" />  
<text x="204" y="46" text-anchor="middle" fill="#111">handle 6 s</text>  
<text x="366" y="46" text-anchor="middle" fill="#111">expose 12 s</text>  
<text x="484" y="46" fill="currentColor">18 s → 200 per hour</text>  
<text x="140" y="105" text-anchor="end" fill="currentColor">Dose 45 (yours)</text>  
<rect x="150" y="85" width="108" height="32" fill="`#a9b0ba`" />  
<rect x="258" y="85" width="324" height="32" fill="`#f0b443`" />  
<text x="204" y="106" text-anchor="middle" fill="#111">handle 6 s</text>  
<text x="420" y="106" text-anchor="middle" fill="#111">expose 18 s</text>  
<text x="590" y="106" fill="currentColor">24 s → 150/h</text>  
<line x1="258" y1="15" x2="258" y2="130" stroke="currentColor" stroke-dasharray="4 4" />  
<text x="258" y="150" text-anchor="middle" fill="currentColor">only the part right of this line stretches with dose</text>  
</g>  
</svg>

**Why not just compute 200 ÷ 1.5 = 133?** That stretches the handling time too, which is too pessimistic. Using 200 is too optimistic. **[Inference]** This two-part split is a simplified model, and a vendor may not publish the split, so ask for the rate at your dose.

#### Step 2: Remove the hours the tool cannot run

$$
150 \times 720 \times 0.80 = 86{,}400 \text{ passes per tool per month}
$$

**Why multiply:** a machine that is down exposes nothing, so only 80% of the hours produce passes.

#### Step 3: Add up the scanners

$$
4 \times 86{,}400 = 345{,}600 \text{ passes per month}
$$

#### Step 4: Turn passes into wafers

$$
345{,}600 \div 12 = 28{,}800 \text{ wafers per month}
$$

**Why divide:** each finished wafer uses up 12 of those passes.

The pitch said 48,000. You get 60% of that, because $0.75 \text{ (dose)} \times 0.80 \text{ (uptime)} = 0.60$.

The general rule:

$$
\text{wafers per month} = \frac{\text{tools} \times \text{passes per hour at your dose} \times 720 \times \text{uptime}}{\text{passes per wafer}}
$$

#### Step 5: Predict what a change will do

Start from 28,800 and change one thing at a time.

| Change | New wafers per month | Drop | Why |
| --- | --- | --- | --- |
| Passes 12 → 15 | 23,040 | 20% | 25% more passes means multiplying output by 12/15 |
| Dose 45 → 60 | 23,040 | 20% | A pass now takes 6 + 24 = 30 s, so 120 per hour |
| Uptime 80% → 72% | 25,920 | 10% | 8 percentage points less, out of 80 |

With all three at once, $28{,}800 \times 0.8 \times 0.8 \times 0.9 \approx 16{,}589$. That is a drop of about 42%, not the 50% you get by adding 20 + 20 + 10.

This is why a smaller nanometre label does not promise faster or cheaper production. If the new process needs more passes or more dose, the same scanners deliver fewer wafers.

#### Step 6: Connect it to chip cost

Say each scanner costs $3 million a month to own and run, so four cost $12 million. Each wafer gives 500 good dies.

|  | Pitch (48,000) | Real (28,800) |
| --- | --- | --- |
| Scanner cost per wafer | $250 | about $417 |
| Scanner cost per good die | $0.50 | about $0.83 |

This is only the scanners' share of cost per good die.

#### Step 7: Check the rest of the line

Each figure below is the number of wafers that step could process in a month, counting all of each wafer's visits.

**Figure 2: The shortest bar sets the line's output** (svg_diagram)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 700 215" width="100%" role="img">  
<title>Monthly capacity of each step; scanners are the bottleneck (svg_diagram)</title>  
<g font-family="sans-serif" font-size="14" fill="currentColor">  
<text x="120" y="35" text-anchor="end">Deposit</text>  
<rect x="130" y="18" width="400" height="26" fill="`#a9b0ba`" />  
<text x="540" y="36">40,000</text>  
<text x="120" y="75" text-anchor="end">Scanners (4)</text>  
<rect x="130" y="58" width="288" height="26" fill="`#f0b443`" />  
<rect x="418" y="58" width="72" height="26" fill="none" stroke="`#f0b443`" stroke-width="2" stroke-dasharray="5 3" />  
<text x="500" y="76">28,800 (36,000 with a 5th)</text>  
<text x="120" y="115" text-anchor="end">Etch</text>  
<rect x="130" y="98" width="350" height="26" fill="`#a9b0ba`" />  
<text x="490" y="116">35,000</text>  
<text x="120" y="155" text-anchor="end">Inspect</text>  
<rect x="130" y="138" width="330" height="26" fill="`#a9b0ba`" />  
<text x="470" y="156">33,000</text>  
<line x1="418" y1="10" x2="418" y2="180" stroke="currentColor" stroke-width="2" stroke-dasharray="4 4" />  
<text x="418" y="200" text-anchor="middle">line output today: 28,800</text>  
</g>  
</svg>

- **Add an etching machine:** output stays at 28,800.
- **Add a fifth scanner:** scanners can now handle 36,000, but the line makes only **33,000**. Inspection has become the bottleneck step.
- So the fifth scanner adds 4,200 wafers, not the 7,200 it could support alone.

#### A car-factory reversal

**[Verified]** In April 2018, Tesla's chief executive called excessive automation in Model 3 production a mistake. He said a complex network of conveyor belts was not working, so it was removed. He had also earlier named battery module production as what was limiting Model 3 output. [tesla elon musk robot human model 3 +3](https://www.fortune.com/2018/04/13/tesla-elon-musk-robot-human-model-3/)

**[Inference]** The lesson is not that robots are bad. Automation raises output only if it works reliably *and* helps the step that is holding the line back.

### Faded Example

> [!question] Fill in the missing steps: Fab Beta
>
> - 6 scanners; brochure 150 passes per hour at 40 mJ/cm²
> - Handling takes 8 s per pass; your process needs 70 mJ/cm²
> - Uptime 75%; 18 passes per wafer
> - Other steps, in wafers per month: deposit 25,000; etch 22,000; inspect 19,000
>
> **Step 1 (done for you):** brochure time is $3600 \div 150 = 24$ s, so exposing at dose 40 takes $24 - 8 = 16$ s.
>
> **Step 2:** rate at dose 70 = ______
>
> **Step 3:** passes per month for all six = ______
>
> **Step 4:** wafers per month from the scanners = ______
>
> **Step 5:** bottleneck step = ______
>
> **Step 6:** line output with a seventh scanner = ______

> [!check]- Answer & Why  
> **Step 2:** exposing is $16 \times 70/40 = 28$ s. Add 8 s of handling to get 36 s, which is **100 passes per hour**.
>
> **Step 3:** $100 \times 720 \times 0.75 = 54{,}000$ per tool, so **324,000** for six.
>
> **Step 4:** $324{,}000 \div 18 =$ **18,000 wafers**. The brochure rate with full uptime would have claimed 36,000, twice as much.
>
> **Step 5:** **the scanners**, since 18,000 is the lowest figure.
>
> **Step 6:** seven scanners support 21,000, but inspection stops at 19,000, so the line makes **19,000**. The extra scanner adds only 1,000.

### Boundary Conditions & Failure Modes

#### When the simple calculation misleads

- **Uptime is not busy time.** A working scanner may be waiting for wafers or running test wafers. Treat your result as an upper limit.
- **Conditions differ.** A different field layout changes the rate. A brighter light source can shorten exposing time at the same dose.
- **There is more than one scanner type.** Extreme ultraviolet and deep ultraviolet passes use different machines. Count passes and capacity separately for each type, then take the lower result.
- **A monthly average hides bad weeks.** If several machines fail together, a line with no spare capacity may not catch up.

#### When the conclusion misleads

- **Wafers are not good chips.** Lowering dose speeds the scanner but can cause more random printing defects. Compare **good dies per month**.
- **More automation is not automatically better.** A new robot that often stops the bottleneck step lowers its uptime. People who can handle unusual cases may keep more wafers moving.
- **A detailed computer model cannot rescue bad inputs.** A "digital twin" (a computer copy of the factory) fed 200 passes per hour and 100% uptime will predict 48,000 with great precision, and still be wrong. Check its rates and uptime against measurements from the real machines.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: Fab Gamma  
> Five scanners. The brochure says 240 passes per hour at 30 mJ/cm². Handling takes 5 s per pass. Your process needs 60 mJ/cm². Uptime is 80% and each wafer needs 16 passes.
>
> **a.** How many wafers per month can the scanners support?
>
> **b.** A newer process needs 20 passes, and uptime falls to 72%. Find the new output and the percentage drop.

> [!check]- Answer & Why  
> **a.** The brochure time is 15 s: 5 s handling and 10 s exposing. Doubling the dose makes exposing 20 s, for 25 s in total, or **144 passes per hour**.
>
> $5 \times 144 \times 720 \times 0.80 \div 16 =$ **25,920 wafers per month**.
>
> **b.** $5 \times 144 \times 720 \times 0.72 \div 20 \approx$ **18,662 wafers per month**.
>
> The passes change keeps $16/20 = 0.8$ of output, and the uptime change keeps $72/80 = 0.9$. Together they keep 0.72, a **28% drop**.

> [!question] Problem 2: Judge a pitch  
> Return to Fab Gamma as in part **a**. A consultant says: "Cut the dose from 60 to 45 and you will get 25% more chips."
>
> Testing shows good dies per wafer would fall from 500 to 380. The next-slowest step can process 30,000 wafers per month. Do you accept the pitch?

> [!check]- Answer & Why  
> **Reject it.**
>
> - **Scanner rate:** exposing falls to 15 s, so a pass takes 20 s, or 180 per hour. That really is 25% more passes.
> - **Scanner capacity:** $25{,}920 \times 1.25 = 32{,}400$ wafers.
> - **Line output:** the other step stops at **30,000**, which now makes it the bottleneck.
> - **Good dies before:** $25{,}920 \times 500 = 12.96$ million.
> - **Good dies after:** $30{,}000 \times 380 = 11.40$ million.
>
> Output of good dies **falls about 12%**. The pitch turned a true scanner figure into a false chip figure by skipping the rest of the line and the lost dies.

### Retention Anchors

**Decision triggers**

- "X wafers per hour": ask at what dose, with how many fields, and at what uptime.
- "We are adding machines": ask whether they are for the bottleneck step.
- "New, smaller node": ask how many passes and how much dose it needs.

**Invariants**

- Wafers per month = passes available ÷ passes per wafer.
- Line output is set by the lowest step capacity.
- Dose stretches exposing time, not handling time.

**Error traps**

- Treating brochure speed as real output.
- Scaling the whole pass time with dose.
- Adding percentage drops instead of multiplying what remains.
- Counting wafers and forgetting good dies.

## Unaided: judge a lithography roadmap

## Unaided: judge a lithography roadmap

### Advance Organizer

**Where you are.** This unit closes Chapter 3, *Printing with Light*. You will take a claim you have never seen, such as "we will print X by year Y", and decide how believable it is.

**What you bring:**

- **Auditing a next-node claim:** find the metric, baseline, conditions and missing assumptions.
- **Focus and randomness:** sharper printing leaves less focus tolerance, and too little light lets chance ruin features.
- **Scanner as bottleneck:** passes per hour and uptime cap what a factory can produce.

**The problem this solves.** A microscope picture of a tiny, perfect shape is persuasive. A factory, however, must print billions of such shapes on every chip, line them up, do it quickly, and sell the result at a profit. Each of these can fail on its own.

> [!question] Entry Prediction  
> A team shows a sharp microscope picture of 100 tiny holes, all correctly open. Their real chip needs 10 billion such holes per die, and one closed hole kills the die. What does the picture tell you about die yield?
>
> - **A.** Yield will be high, because no failures were seen.
> - **B.** Yield will be about 99%, because 100 out of 100 worked.
> - **C.** Almost nothing.
>
> Commit to one, with a reason, before opening the answer.

> [!check]- Answer & Why  
> **C.** Compare two very different processes.
>
> - **Bad process:** each hole fails 1 time in 1,000. The chance that 100 holes all work is $0.999^{100} \approx 0.90$, so the picture usually looks perfect. A full die averages $10^{10} \times 10^{-3} = 10$ million failures.
> - **Good process:** each hole fails 1 time in $10^{12}$. A die averages $0.01$ failures, so about 99% of dies work.
>
> Both processes produce the same clean picture. A sample of 100 cannot measure the rare failures that matter across 10 billion holes. B confuses the share of good *holes* with the share of good *dies*.

### Concrete-to-Abstract Model

#### From one picture to a yield curve

Take the 10-billion-hole die. Let $N$ be the number of holes and $p$ the chance that one hole fails. The average number of failures per die is $N \times p$. Using the exponential yield curve, the share of dies that survive printing failures is about:

$$
\text{yield} \approx e^{-Np}
$$

| Chance one hole fails | Average failures per die | Dies that survive |
| --- | --- | --- |
| 1 in $10^{12}$ | 0.01 | about 99% |
| 1 in $10^{11}$ | 0.1 | about 90% |
| 1 in $10^{10}$ | 1 | about 37% |
| 1 in $10^{9}$ | 10 | about 0.005% |

A thousandfold change that no small picture can detect separates a business from a pile of scrap. This simple curve assumes failures strike independently. As you saw with the yield ramp, clustered or design-related failures break that assumption, so treat it as a first estimate.

#### Five limits, one that bites first

The **binding constraint** is the limit that bites first: the one that currently stops the plan, so that improving anything else does not rescue it.

To find it, give each limit a **load**, a simple ratio arranged so that **above 1 means fail**.

| Limit | Plain question | Load |
| --- | --- | --- |
| Resolution | Can the shape be printed? | smallest printable size ÷ required size |
| Alignment (overlay) | Do layers land on each other? | actual error ÷ allowed error |
| Randomness | Are chance failures rare enough? | failures per die ÷ allowed failures |
| Output | Can enough wafers get through? | scanners needed ÷ scanners available |
| Cost | Can the die be sold at a profit? | cost per good die ÷ target cost |

For resolution, the size is usually the **half-pitch**. Pitch is the distance from one line to the next, and half of it is roughly one line width:

$$
\text{smallest half-pitch} = k_1 \times \frac{\text{wavelength}}{NA}
$$

Here $k_1$ measures how hard the process is pushed. For a single exposure it cannot go below 0.25, and factories need some margin above that floor.

#### Fixing one limit moves the problem

```mermaid
flowchart TD
    R["Resolution fails"] -->|"fix: split into more passes"| M["Multiple patterning"]
    R -->|"fix: higher-NA scanner"| N["Finer printing"]
    X["Randomness fails"] -->|"fix: raise exposure dose"| D["Each pass is slower"]
    M --> A["Alignment: more passes to line up"]
    M --> O["Output: more scanner time per wafer"]
    D --> O
    N --> F["Depth of focus shrinks"]
    N --> C["Cost per good die may rise"]
    O --> C
```

So the binding constraint is **not permanent**. After every proposed fix, check all five again.

#### The evidence ladder

The **evidence ladder** ranks proof by how close it is to the real promise.

| Rung | What happens | What it can show | What it leaves open |
| --- | --- | --- | --- |
| 1. Lab demo | A few features or small test areas, often under hand-picked conditions | The shape can be printed at all | Rare failures, alignment over many wafers, speed, cost |
| 2. Trial production (often called *risk production*) | Whole chips on factory tools, with yield measured | Defect density, alignment, failure rates, early yield trend | Sustained output, long-run uptime, final cost |
| 3. Volume production | Customer chips shipped in quantity, week after week | The combination works at scale, **for what is actually shipping** | Other layers or products, and profit unless disclosed |

**The invariant:** a claim is only as strong as its weakest necessary limit, and each limit is only as proven as the highest rung where it was *measured*.

### Worked → Faded Practice + Misconception Repair

#### Worked example (invented numbers)

> **Claim:** "Harbor Fab will print 24 nm pitch wiring in volume by 2029, with a single exposure on a 0.33-NA EUV scanner, at 40,000 wafers per month."
>
> **Evidence shown:** a lab picture of the 24 nm pitch.

**Step 1. Translate the claim into a size.** A 24 nm pitch means a 12 nm half-pitch. *Why:* a node name is a product label, so you need a measurable length.

**Step 2. Resolution.** Assume a factory-ready $k_1$ of 0.33.

$$
0.33 \times \frac{13.5}{0.33} = 13.5 \text{ nm}, \qquad \text{load} = \frac{13.5}{12} = 1.13 \quad \textbf{fail}
$$

*Why a lab can still show it:* 12 nm needs $k_1 = 12 \times 0.33 / 13.5 \approx 0.29$. That is above the 0.25 floor, so a carefully tuned demo is possible. It is still below the factory setting assumed here.

**Step 3. Apply the obvious fix.** Split the two finest of 10 EUV layers into two passes each. Each wafer now needs 12 passes, not 10. *Why continue:* a fix is part of the plan only if the other limits survive it.

**Step 4. Alignment.** Assume 3 nm of error is allowed and factory tools achieve 2.5 nm, including between the split passes. Load = $2.5/3 = 0.83$. It passes, but this still needs measuring.

**Step 5. Randomness.** The company *assumes* 0.05 printing failures per die. The target is at most 0.1. Load = 0.5. It passes **on paper only**.

**Step 6. Output.** Assume 120 passes per hour, 85% uptime, 720 hours per month and 6 scanners budgeted.

- One scanner delivers $120 \times 720 \times 0.85 = 73{,}440$ passes per month.
- The plan needs $40{,}000 \times 12 = 480{,}000$ passes.
- Scanners needed: $480{,}000 / 73{,}440 = 6.54$, so 7 must be bought.
- Load = $6.54/6 = 1.09$. **Fail.** Without the split it would have been 0.91.

**Step 7. Cost.** Suppose the revised wafer costs $19,500 and yields 450 good dies. That is $43.33 per die against a $45 target. Load = 0.96, a thin pass.

**Step 8. Rank and judge.**

| Rank | Limit | Finding | Evidence that would change the verdict |
| --- | --- | --- | --- |
| 1 | Resolution (plan as stated) | Fails at 1.13 | Trial production showing single exposure holding yield at this pitch |
| 2 | Output (after the split) | Fails at 1.09 | A funded seventh scanner, or measured higher speed or uptime |
| 3 | Cost | 0.96, little room | Trial yield and a full wafer cost including the seventh scanner |
| 4 | Alignment | 0.83, assumed | Measured error over many wafers |
| 5 | Randomness | 0.5, unproven | Failure counts from billions of inspected features |

**Verdict:** not credible as stated. A revised plan might work, but it has only rung 1 evidence. Loads show *how far* a limit is exceeded, not how hard the fix is. Buying a scanner can cure an output shortfall if the cost still works. It cannot cure every resolution or randomness failure.

#### Faded practice: you finish it

> [!question] Your turn  
> **Claim:** "With a 0.55-NA scanner we will print 20 nm pitch in volume."
>
> **Resolution (done for you):** $0.33 \times 13.5 / 0.55 = 8.1$ nm against a 10 nm half-pitch. Load = 0.81, pass.
>
> **Given:**
>
> - 8 billion features per die, each failing with chance $5 \times 10^{-11}$. The target is at most 0.1 failures per die.
> - A higher dose cuts the chance to $1 \times 10^{-11}$ but slows the scanner from 150 to 110 passes per hour.
> - 30,000 wafers per month, 4 passes each on this scanner type, 2 scanners, 720 hours, 80% uptime.
>
> **Find:** (a) the binding constraint at the original dose, (b) both loads after raising the dose, (c) the output load if uptime is really 70%.

> [!check]- Answer & Why  
> **(a)** $8 \times 10^{9} \times 5 \times 10^{-11} = 0.4$ failures, so the load is $0.4/0.1 = 4$. Only about $e^{-0.4} \approx 67\%$ of dies survive. **Randomness binds**, even though resolution passes. Printing a size on average does not mean printing every copy of it.
>
> **(b)** Failures become $0.08$, so the randomness load is **0.8**. Passes needed are $30{,}000 \times 4 = 120{,}000$. One scanner gives $110 \times 720 \times 0.8 = 63{,}360$. Output load is $120{,}000 / (2 \times 63{,}360) =$ **0.95**. The pressure has moved from randomness to output.
>
> **(c)** One scanner gives $110 \times 720 \times 0.7 = 55{,}440$, so the load is **1.08**, a fail. Measured uptime over months is therefore evidence that can change the verdict.

#### Misconception repair

**"A small feature shown in a lab means mass production is near."**

A demo tests rung 1 and mostly one limit, resolution. It says little about rare failures, alignment, speed or cost. EUV is the long example: early lab printing dates to the 1980s, while volume chip production arrived around 2019. That history does not mean every demo takes decades. It means the demo alone gives you **no date**.

**"Buying the newest scanner guarantees the node."**

A higher-NA scanner relaxes the resolution limit. It does not by itself deliver alignment, rare enough failures, output, cost or a working recipe for the other manufacturing steps.

Real roadmaps show that scanner and node are separate questions (as of December 31, 2026):

- Intel's 18A node first reached high-volume manufacturing in late 2025. Intel later reported volume use of High-NA EUV for only a subset of one processor family (Core Ultra Series 3). This is rung 3 evidence with a **narrow scope**. [Inference] High-NA was not what first got 18A into volume. [sec](https://www.sec.gov/Archives/edgar/data/50863/000005086326000060/intc014890-arsa.pdf)[sec](https://www.sec.gov/Archives/edgar/data/0000050863/000005086326000155/q226earningsrelease.htm)
- In April 2026, TSMC's roadmap through 2029 relied on EUV tools rather than High-NA machines. It has since said it intends to use High-NA in volume production starting in 2030. That is a stated plan, not yet rung 3 evidence. [datacenterdynamics](https://www.datacenterdynamics.com/en/news/tsmc-and-samsung-commit-to-adopting-asmls-high-na-euv-lithography-tools-by-2030/)[pr.tsmc.com](https://pr.tsmc.com/english/news/3338)

**A related trap:** a smaller nanometer label does not mean proportionally faster or cheaper chips. "2 nm" is not a measured length, different circuit types shrink unevenly, and extra passes or lower yield can raise cost per transistor.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In three or four sentences, explain why raising the exposure dose can rescue a plan's yield and still sink the plan.

> [!check]- Answer & Why  
> More light means more photons per feature, so chance variation matters less and fewer features fail. A higher dose takes more exposure time, so each scanner completes fewer passes per hour. The factory then needs more scanners or ships fewer wafers, which can raise cost per good die. The fix moved the binding constraint from randomness toward output and cost.
>
> A complete answer links **dose → failures** and **dose → time → output → cost**. "Higher dose is better" covers only the first chain.

> [!question] 2. Judge an unseen investment pitch  
> "Skip EUV. Our 193 nm water-immersion scanners (NA 1.35) with four passes per critical layer will ship 36 nm pitch chips in volume next year."
>
> **Given:**
>
> - Single-exposure $k_1$ of 0.30. Assume, ideally, that four passes divide the smallest half-pitch by 4.
> - Trial production shows 3.6 nm of stacked alignment error, with 3 nm allowed.
> - 20,000 wafers per month, 6 critical layers, 250 passes per hour, 90% uptime, 720 hours, 3 scanners.
> - Nothing on failure rates or cost.
>
> Rank the limits, give a verdict, and name the evidence that would change it.

> [!check]- Answer & Why  
> **Resolution:** one exposure gives $0.30 \times 193 / 1.35 \approx 42.9$ nm. Four passes give about $10.7$ nm against 18 nm needed. Load = **0.60**, pass.
>
> **Alignment:** $3.6/3 =$ **1.2**, fail.
>
> **Output:** passes needed are $20{,}000 \times 6 \times 4 = 480{,}000$. One scanner gives $250 \times 720 \times 0.9 = 162{,}000$. Load $= 480{,}000/(3 \times 162{,}000) =$ **0.99**, with almost no room.
>
> **Randomness and cost:** **unknown**, which is not the same as passing.
>
> **Ranking:** alignment binds, then output. Cost is a serious open risk, because these layers take 24 passes instead of 6, each set with its own processing. Randomness also needs data.
>
> **Verdict:** not yet credible for next year. The pitch solves resolution and shifts the burden elsewhere.
>
> **What would change it:** alignment error at or below 3 nm across many wafers at full speed, measured uptime of at least 90% (or a fourth scanner), measured failure rates and yield, and a cost per good die below the target price. Even then, shipping customer chips in quantity is the rung 3 proof.

### Retention Anchors

**Core primitives**

- **Binding constraint:** the limit that currently stops the plan.
- **Five checks:** resolution, alignment, randomness, output, cost.
- **Evidence ladder:** lab demo → trial production → volume production.

**Your unaided routine**

1. Translate the label into a measurable size, volume and date.
2. Mark each limit **pass, fail or unknown**.
3. Apply the proposed fix, then recheck all five.
4. Name the evidence rung behind each number.
5. State what measurement would change your verdict.

**Causal edges**

- More patterning passes → finer features, more scanner time, more alignment burden.
- Higher dose → fewer random failures, lower output.
- Higher NA → finer features, less depth of focus, costly new equipment.

**Boundary conditions**

- $e^{-Np}$ assumes independent failures, and spare circuits can let a die survive some of them.
- Loads are only as good as their inputs.
- Volume production proves only the scope that is shipping.
- A failed check means "not as planned", not "impossible forever".

## Chapter 3 Synthesis: Printing with Light: Where Lithography Binds

The chapter comes down to one question: **can you print the right shape, in the right place, often enough, fast enough and cheaply enough?** A fix for one of these often makes another worse.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Chip built from many patterned layers"] --> B["Right shape?"]
    A --> C["Right place?"]

    B --> D["Diffraction and lens NA set finest half-pitch"]
    D --> E["Water immersion: raise NA"]
    D --> F["EUV: shorten wavelength"]
    D --> G["High-NA EUV: short wavelength and larger NA"]
    D --> H["Multiple patterning: split the layer"]

    C --> I["Overlay error"]
    I --> J["Shared offset: correctable"]
    I --> K["Scatter and noise: remain"]

    E --> L["Higher NA narrows focus window"]
    G --> L
    F --> M["Fewer photons per spot at a given dose"]
    M --> N["Random defects"]
    N --> O["Raise dose"]

    H --> P["More passes per wafer"]
    H --> I
    O --> Q["Longer exposing time"]
    P --> R["Scanner capacity and bottleneck"]
    Q --> R

    N --> S["Good dies"]
    K --> S
    L --> S
    R --> S
    S --> T["Cost per good die"]
    T --> U["Roadmap verdict: pass, fail or unknown"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Think A when... | Think B when... | Failure if confused |
| --- | --- | --- | --- |
| **A: Resolution** vs **B: Overlay** | Lines in one layer blur together | Sharp shapes land in the wrong spot relative to another layer | Buying finer optics to fix a placement problem |
| **A: Shared offset** vs **B: Scatter** | The error has a repeatable, measurable pattern | The error varies unpredictably | Expecting correction to remove noise |
| **A: Shorter λ (EUV)** vs **B: Wider NA (water, High-NA)** | You change the light, and with it mirrors, vacuum and source | You widen the cone the optics catch | Assuming 14 times shorter light gives 14 times finer print |
| **A: Single finer exposure** vs **B: Multiple patterning** | The new tool is ready and affordable | Existing tools have spare passes and alignment margin | Counting two rounds as one round's cost |
| **A: Resolution** vs **B: Depth of focus** | Asking how fine the pattern can be | Asking how much surface height variation is tolerated | Treating higher NA as free |
| **A: Random defect** vs **B: Overlay failure** | Failures appear by chance at tiny spots | Failures follow a placement error | Raising dose to fix misalignment |
| **A: Higher dose** vs **B: Lower dose** | Random failures limit good dies | Scanner output limits the line | Judging by yield alone or speed alone |
| **A: Brochure speed** vs **B: Real output** | Comparing ideal tool capability | Planning wafers using dose, fields and uptime | Promising capacity that never appears |
| **A: "Not ruled out"** vs **B: "Ready"** | The optics equation or a lab demo passes | All checks pass at volume | Funding a physics result as a factory |

### Interleaved Practice Set

> [!question] 1. The tighter layer  
> A layer must move to dense lines at a **60 nm pitch**. The fab has water-immersion scanners (λ = 193 nm, NA = 1.35). The line currently uses 6 immersion passes per wafer, has 240,000 passes per month and must ship 38,000 wafers per month. Other steps can handle 50,000.
>
> An engineer proposes splitting this layer from one pass into two. Does the plan work?

> [!check]- Answer & Why  
> **Not as planned: the split passes the optics test but fails output.**
>
> - One exposure needs a 30 nm half-pitch. The floor is $0.25 \times 193 / 1.35 \approx 35.7$ nm, so one pass **fails**.
> - Two interleaved patterns each have a 120 nm pitch. Each has $k_1 = 60 \times 1.35 / 193 \approx 0.42$, which is not ruled out.
> - Before: $240{,}000 / 6 = 40{,}000$ wafers per month.
> - After: $240{,}000 / 7 \approx 34{,}300$, below the 38,000 target.
>
> Alignment between the two patterns, randomness and cost are still **unknown**. More passes or an EUV step could be options, but each needs all five checks again.

> [!question] 2. The dose argument  
> On a scanner, each wafer takes 12 s of handling and 18 s of exposing. A 50% higher dose is proposed, at the same light power.
>
> Each die has $2 \times 10^9$ vulnerable spots. Measured failure chance per spot is $10^{-10}$ now and $10^{-11}$ at the higher dose. There are 500 die sites per wafer. Ignore other losses and assume independent failures.
>
> Which recipe gives more good dies per hour? Is that enough to choose it?

> [!check]- Answer & Why
>
|  | Current dose | Higher dose |
| --- | --- | --- |
| Time per wafer | 30 s | 12 + 27 = 39 s |
| Wafers per hour | 120 | about 92.3 |
| Yield, $e^{-pM}$ | $e^{-0.2} \approx 0.819$ | $e^{-0.02} \approx 0.980$ |
| Good dies per wafer | about 409 | about 490 |
| Good dies per hour | **about 49,100** | **about 45,200** |
>
> The current dose gives more good dies per scanner hour. That alone does not settle it, because it also consumes more wafers, each carrying material and processing cost.
>
> - If the scanner is the bottleneck, the current dose may win.
> - If the scanner has spare time, the higher dose is attractive.
> - In both cases, compare **cost per good die** and check whether the delivery target is met.

> [!question] 3. The spreading error  
> Overlay between two layers is 0 nm at the wafer centre, 4 nm outward at 75 mm and 8 nm outward at 150 mm. There is also about 1 nm of random scatter. A manager says, "We need High-NA."
>
> What do you suspect, and what would you check? (Silicon expands about $2.6 \times 10^{-6}$ per kelvin.)

> [!check]- Answer & Why  
> **Suspect a scale error, possibly from wafer temperature. High-NA does not address it.**
>
> The shift grows in proportion to distance from the centre. At 150 mm ($1.5 \times 10^8$ nm), one kelvin causes about 390 nm of movement. An 8 nm shift therefore needs only about **0.02 K**.
>
> Check whether the shift follows the temperature difference between the two exposures. Other scale errors can look the same, so the pattern alone does not prove the cause.
>
> A measured scale error can be corrected. The random scatter remains. If temperature differs from wafer to wafer, one fixed correction will not be enough.

> [!question] 4. The sharper machine  
> A layer needs a **9 nm half-pitch** with EUV (λ = 13.5 nm). The current tool has NA 0.33 and a focus window of 100 nm. The proposed tool has NA 0.55. Surface height varies by 50 nm.
>
> Does moving to High-NA solve the problem? Use the simple $1/\text{NA}^2$ focus scaling.

> [!check]- Answer & Why  
> **It fixes resolution but creates a focus problem.**
>
> - At NA 0.33: $k_1 = 9 \times 0.33 / 13.5 \approx 0.22$. This is below 0.25, so one exposure fails.
> - At NA 0.55: $k_1 \approx 0.37$, so it is not ruled out.
> - Focus window: $100 \times (0.33/0.55)^2 = 36$ nm. This is less than the 50 nm height variation, so it **fails**.
>
> You could flatten the surface to within the window, or split the layer on the 0.33 tool. Splitting gives $k_1 \approx 0.44$ per exposure, but adds passes and alignment burden. Recheck all five limits for either choice, treating focus as part of whether the pattern really prints.

### Novel Transfer Challenge

> [!question] The stamping pitch  
> A supplier offers a tool that **presses a patterned template into soft resist** and hardens it, with no projection lens. The pitch says: "No diffraction limit, so our roadmap is safe."
>
> You need:
>
> - 14 nm half-pitch lines
> - overlay of 3 nm or better
> - 10,000 wafers per month, one stamping pass each
>
> The supplier shows:
>
> - 14 nm half-pitch on a small laboratory patch
> - 5 nm overlay in trial runs
> - a rated 25 wafers per hour, with 80% uptime expected, over a 720-hour month
> - no data on template defects, template life or cost
>
> Judge the roadmap. Why might your usual random-defect calculation mislead you here?

> [!check]- Answer & Why  
> **Verdict: not as planned.**
>
| Check | Verdict | Evidence and gap |
| --- | --- | --- |
| Resolution | **Unknown at volume** | Demonstrated only on a lab patch |
| Alignment | **Fail** | 5 nm in trials against a 3 nm requirement |
| Randomness and defects | **Unknown** | No data |
| Output | **Unknown, adequate on paper** | $25 \times 0.8 \times 720 = 14{,}400$ passes, above 10,000 |
| Cost | **Unknown** | No template life, replacement or tool cost |
>
> Removing the lens removes the projection limit $k_1\lambda/\text{NA}$, not every limit. The template must still be made accurately, placed accurately and kept clean.
>
> **The defect trap:** $e^{-pM}$ assumes independent failures. A damaged template can stamp the **same flaw** into every field until someone detects it. If one flaw kills one of four dies in each field, you could lose 25% of dies repeatedly. You need to know how often templates are inspected and how much product is exposed between inspections.
>
> **What would change the verdict:** trial or volume data showing 3 nm overlay or better, full-wafer printing at 14 nm, measured random and repeating defect rates, sustained output including template cleaning and changes, and a competitive cost per good die. A lab-patch success is a reason to keep testing, not to commit the production plan.


# Splitting the Chip: Chiplets and Advanced Packaging

## One big die or four small ones?

## One big die or four small ones?

*Chapter 4 of 9, Splitting the Chip · Unit 27 of 57*

### Advance Organizer

**Where you are.** You know that larger dies are bigger targets for killer defects (*A wafer full of dead chips*), and you built the yield curve by treating a die as many tiny squares that must all survive (*Building the yield curve from tiny squares*). This unit asks what happens when you cut the design apart.

**Two refreshers.**

- **What a sellable chip costs:** the money spent on a wafer is carried by the good dies only, so low yield makes each good die expensive.
- **Printing a chip layer by layer:** a machine projects the pattern on a mask onto one rectangle of the wafer, moves, and repeats.

**The problem this solves.** A roadmap says, "We moved to small chiplets, so yield and cost are solved." You will be able to check that claim with a few lines of arithmetic.

**Two words first.** A **die** is one rectangle of circuitry cut from a wafer. A **package** is the protective case that holds the silicon and connects it to the circuit board.

> [!question] Entry Prediction  
> A design needs 600 mm² of silicon. As one die, about 55% come out working. Cut into four 150 mm² dies, about 86% of the small dies work.
>
> A factory takes four small dies straight from the wafer, **without testing them**, and joins them into one product. A product works only if all four work. About what fraction of products work?
>
> (a) 86% (b) 55% (c) somewhere in between
>
> Write down your choice and one reason.

> [!check]- Answer & Why  
> **(b), about 55%.** All four must work, and independent chances multiply: $0.86 \times 0.86 \times 0.86 \times 0.86 \approx 0.55$. Cutting the design apart did not remove any defects or make any circuitry safer. If you chose (a), you used the chance for *one* small die as the chance for *four*.

### Concrete-to-Abstract Model

#### One defect, two designs

Picture the same killer defect landing on the same spot in two designs.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 300" width="100%" role="img" aria-label="One defect scraps a whole large die, but only one quarter of a four-piece design">  
<title>One defect, two designs (svg_diagram)</title>  
<text x="160" y="28" text-anchor="middle" font-size="16" fill="currentColor">One big die (svg_diagram)</text>  
<rect x="60" y="45" width="200" height="200" fill="`#d9534f`" fill-opacity="0.35" stroke="currentColor" stroke-width="2" />  
<path d="M95 80 L115 100 M115 80 L95 100" stroke="currentColor" stroke-width="4" />  
<text x="160" y="275" text-anchor="middle" font-size="15" fill="currentColor">600 mm² scrapped</text>  
<text x="480" y="28" text-anchor="middle" font-size="16" fill="currentColor">Four small dies</text>  
<rect x="380" y="45" width="96" height="96" fill="`#d9534f`" fill-opacity="0.35" stroke="currentColor" stroke-width="2" />  
<rect x="484" y="45" width="96" height="96" fill="`#5cb85c`" fill-opacity="0.35" stroke="currentColor" stroke-width="2" />  
<rect x="380" y="149" width="96" height="96" fill="`#5cb85c`" fill-opacity="0.35" stroke="currentColor" stroke-width="2" />  
<rect x="484" y="149" width="96" height="96" fill="`#5cb85c`" fill-opacity="0.35" stroke="currentColor" stroke-width="2" />  
<path d="M415 80 L435 100 M435 80 L415 100" stroke="currentColor" stroke-width="4" />  
<text x="480" y="275" text-anchor="middle" font-size="15" fill="currentColor">150 mm² scrapped</text>  
</svg>

- A **single-die design** puts all the circuitry on one die.
- A **chiplet design** divides the circuitry among several smaller dies, called **chiplets**, and joins them inside one package.

In the picture, the chiplet design loses less silicon to the same defect. But you only get that benefit if you **find the bad quarter before joining**.

#### Why cutting alone changes nothing

Go back to the tiny squares. The big die survives only if every tiny square survives. Four untested quarters contain the same squares, grouped into four sets, and every square must still survive.

With die area $A$ and defect density $D$, die yield is $Y = e^{-AD}$. For four quarters that must all work:

$$
\left(e^{-AD/4}\right)^4 = e^{-AD}
$$

That is exactly the yield of the big die.

#### What changes the result: test first

Tiny metal needles can touch contact points on each die and run electrical checks before anything is joined. A die that passes is called a **known good die**. Testing removes no defects. It lets you **throw away one bad piece instead of the three good pieces attached to it**.

```mermaid
flowchart LR
    A["Wafer of small dies"] --> B{"Test each die"}
    B -->|Fails| C["Discard that die only"]
    B -->|Passes| D["Stock of known good dies"]
    D --> E["Join any four"]
    E --> F["One product"]
```

"Known good" means "passed the tests we ran." A test can miss a fault, so it is not a guarantee.

#### The price of cutting: link circuits

Circuits that were neighbors on one die now sit on separate pieces. Each chiplet needs **link circuits** near its edge to send signals to the others and receive them. These take up extra silicon, which the single die did not need.

#### The invariant

To compare designs, ask: **how much silicon must be made for each working product?**

| Design | Silicon made per working product |
| --- | --- |
| Single die | die area ÷ die yield |
| Chiplets, **tested** first | (number × chiplet area) ÷ yield of **one** chiplet |
| Chiplets, **untested** | (number × chiplet area) ÷ (yield of one chiplet)$^{\text{number}}$ |

Chiplet area **includes** the link circuits. This count treats silicon cost as proportional to area and ignores edge loss. It also assumes testing and joining are free, and that joining never fails.

#### A ceiling: some dies are too big to print

The printing machine can project only a limited rectangle in one exposure. The largest die that fits in that rectangle is set by the **reticle limit** ("reticle" is another word for the mask).

| Printing tool | Largest rectangle on the wafer | Area |
| --- | --- | --- |
| Standard deep and extreme ultraviolet | 26 mm × 33 mm | 858 mm² |
| Higher-NA extreme ultraviolet (NA 0.55) | 26 mm × 16.5 mm | 429 mm² |

**Both side lengths must fit, not just the area.** A design bigger than the limit cannot be printed the ordinary way as one die, whatever its yield would be. There are specialized exceptions that add wiring between neighboring printed rectangles and use spare circuits to survive defects, such as the wafer-sized processors made by Cerebras.

### Worked → Faded Practice + Misconception Repair

#### Worked example

**Given:** 600 mm² of circuitry and $D = 0.1$ defects per cm². The alternative is four chiplets, each needing 10% extra area for links (an illustrative figure).

**Step 1. Check that it can be printed.** 600 mm² could be 24 mm × 25 mm, which fits in 26 × 33. *Why first:* if the single die cannot be printed, it is not a real option.

**Step 2. Find the single-die yield.** 600 mm² = 6 cm², so $Y = e^{-6 \times 0.1} = e^{-0.6} \approx 0.549$. *Why convert:* $A$ and $D$ must use the same area unit.

**Step 3. Find the single-die silicon.** $600 \div 0.549 \approx 1093$ mm². *Why divide:* the good dies must carry the silicon spent on the bad ones.

**Step 4. Size one chiplet.** $150 \times 1.10 = 165$ mm² = 1.65 cm². *Why add first:* link circuits can be hit by defects too.

**Step 5. Find the chiplet yield.** $e^{-0.165} \approx 0.848$.

**Step 6. Find the silicon with testing.** $(4 \times 165) \div 0.848 \approx 778$ mm². *Why no fourth power:* bad chiplets were removed before joining. Yield tells you how many to **make**.

**Step 7. Compare, including the untested case.** Untested silicon is $660 \div 0.848^4 \approx 1277$ mm².

| Design | Silicon per working product |
| --- | --- |
| Single die | 1093 mm² |
| Four chiplets, tested | **778 mm²** (about 29% less) |
| Four chiplets, untested | 1277 mm² (about 17% more) |

**Conclusion:** the saving comes from splitting **and** testing. Splitting without testing pays for link silicon and gets nothing back.

#### Your turn (faded)

> [!question] Finish the comparison  
> A 400 mm² design, with $D = 0.2$ per cm², could be split into **two** chiplets with 10% extra area each.
>
> Already done for you:
>
> - Single die: yield $e^{-0.8} \approx 0.449$, so silicon is about 890 mm².
> - Each chiplet: $200 \times 1.10 = 220$ mm².
>
> You finish, using $e^{-0.44} \approx 0.644$:
>
> 1. What is $A \times D$ for one chiplet?
> 2. How much silicon per working product, **with** testing?
> 3. How much **without** testing?

> [!check]- Answer & Why
>
> 1. $2.2 \text{ cm}^2 \times 0.2 = 0.44$.
> 2. $440 \div 0.644 \approx 683$ mm², about 23% less than 890. You divide by the yield of **one** chiplet because each failed piece is discarded alone.
> 3. $440 \div 0.644^2 \approx 1061$ mm², worse than the single die. Both untested pieces must happen to be good, and you have also paid for the links.

#### Misconception 1: "Four 80%-good chiplets make an 80%-good product"

Untested, the product chance is $0.8^4 \approx 0.41$. Fewer than half work.

With testing, the 80% means something different: on average you must **make** 5 chiplets to get 4 that pass. It describes how much silicon you consume. It is not the chance that the finished product works, which also depends on what the test misses and on the joining step.

#### Misconception 2: "Splitting a chip always lowers its cost"

Take a small 80 mm² die with $D = 0.1$. It already yields about 92%, so it needs about **87 mm²** of silicon per good die. Cut it into four 20 mm² pieces, each needing 4 mm² of links. The 24 mm² pieces yield about 98%, but you need about **98 mm²** per product. That is **13% more**, even with testing.

The same pattern appears across sizes (four tested chiplets, 10% link silicon, $D = 0.1$):

| Circuitry | Single die | Four chiplets | Less silicon |
| --- | --- | --- | --- |
| 100 mm² | 111 mm² | 113 mm² | Single die, narrowly |
| 200 mm² | 244 mm² | 232 mm² | Chiplets, narrowly |
| 400 mm² | 597 mm² | 491 mm² | Chiplets |
| 800 mm² | 1780 mm² | 1097 mm² | Chiplets, by a lot |

**Splitting pays when the silicon saved from defects exceeds what you add.** The additions include link silicon, testing each die, joining, and the one-time design work for the split. A large die and a high defect density favor splitting.

The saving can also be smaller than this simple curve suggests:

- **Spare circuits and binning** may let you sell a large die that has a defect.
- **Clustered defects** pile several hits onto one area, so large dies often yield better than $e^{-AD}$ predicts.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A colleague says, "Small dies yield better than big ones, so cutting our chip into four automatically means more working products per wafer." In three or four sentences, say what is right, what is missing, and why.

> [!check]- Answer & Why  
> A strong answer has these links:
>
> - **Right:** each small die is a smaller target, so it is more likely to be good.
> - **Missing:** a product needs all four. Without testing, multiplying the four chances gives back the big-die yield, and link silicon makes it worse.
> - **Cause of the gain:** testing before joining means a defect scraps one small piece rather than the whole design.
> - **Condition:** the silicon saved must exceed the added links and other costs.

> [!question] 2. Audit an unseen pitch  
> "Our processor needs 1,000 mm² of circuitry. We will use two 500 mm² chiplets. Each yields about 61%, so our product yields 61%. The single-die version would yield only 37%."
>
> Use $D = 0.1$ per cm², 10% extra area for links, and $e^{-0.55} \approx 0.577$.
>
> 1. What is wrong with the single-die comparison?
> 2. What must be true for the chiplet yield claim to be useful?
> 3. How much silicon is needed per working product?
> 4. Can the chiplets be printed on a standard tool? On the higher-NA tool?

> [!check]- Answer & Why
>
> 1. **The baseline cannot be built the ordinary way.** 1,000 mm² exceeds 858 mm², so 37% describes a die that could not be printed in one exposure. The real reason to split here is first of all the size limit.
> 2. **The chiplets must be tested first.** Untested, both must be good: $0.577^2 \approx 33\%$. Even then, 61% is not the finished product's yield. The pitch also left out link silicon, which lowers each chiplet's yield to about 58%.
> 3. Each chiplet is 550 mm². With testing, $1100 \div 0.577 \approx 1906$ mm².
> 4. **Standard:** yes, for a suitable shape such as 22 mm × 25 mm. **Higher-NA:** no, because 550 mm² exceeds 429 mm². Three chiplets of about 367 mm² each (for example 23 mm × 16 mm) could fit, assuming the same 10% link overhead still holds.

> [!question] 3. Quick check on shape  
> A die is planned at 35 mm × 20 mm. Its area, 700 mm², is below 858 mm². Can a standard tool print it in one exposure?

> [!check]- Answer & Why  
> **No.** The 35 mm side is longer than the 33 mm limit, and turning the die does not help. The printable region is a rectangle, so each side must fit, not just the total area.

### Retention Anchors

**Core primitives**

- **Single die versus chiplets:** one large piece, or several smaller pieces joined in one package.
- **Known good die:** a die that passed testing before being joined.
- **Reticle limit:** the largest rectangle printable in one exposure, commonly 26 mm × 33 mm.

**Causal chain**

- Smaller die → smaller defect target → higher yield **per die**.
- Test before joining → a bad die is discarded alone → less silicon per working product.
- Split the design → add link circuits → some of the saving is used up.

**Boundary conditions**

- No testing means no yield gain from splitting.
- A small or already high-yield die may cost more when split.
- A design that exceeds the reticle limit in area or in either side needs splitting or a specialized technique.

**One question to ask of any chiplet claim:** "Tested when, how much extra silicon for links, and compared with what die that could actually be built?"

## Side by side or stacked

## Side by side or stacked

[Inference] **This label covers the whole unit:** parts of it are my own reasoning or simplification. Those parts are tagged, and the worked-example numbers are chosen assumptions rather than data about a real product.

### Advance Organizer

**You need these first:**

- **From last unit:** small dies yield better than one big die and can be tested before assembly (known good die), but the separate pieces must then be connected.
- **Wire delay:** a longer wire has more resistance and more capacitance, so its signal arrives later.
- **Power density:** watts divided by the area they come from.
- **Area scaling:** if the spacing in a square grid shrinks 3 times, 9 times as many points fit.

**The new question:** once you have split the chip, where do the pieces go?

Start with a picture. Houses can stand along a street, or floors can be stacked in a tower. The tower gives short trips between floors, but the middle floors are harder to air out. [Inference] The analogy breaks in one important way: a chip's heat leaves mostly through one side, where the cooler (the metal block, often with a fan) is attached, not through windows all round.

Three terms before you predict:

- **Package:** the assembly that holds the die or dies and connects them to the circuit board.
- **Bump:** a tiny dot of solder that joins a die to whatever is under it.
- **Pitch:** the distance from the centre of one connection to the centre of the next.

> [!question] Entry Prediction  
> Two square dies must exchange signals. You can put them side by side, or one on top of the other. Predict which gives (a) more places to connect, (b) shorter wires, and (c) easier cooling.

> [!check]- Answer & Why  
> [Inference] For typical designs: (a) stacked, because whole faces overlap instead of only neighbouring edges; (b) stacked, because the trip is down through a thin layer instead of across; (c) side by side, because each die has its own patch of surface facing the cooler. No arrangement wins all three.

### Chunked Structure & Dual Coding

#### Three arrangements

**1. Package substrate.** This is a small, fine circuit board under the dies. Its wires connect die to die, and also spread the dies' tiny contacts out to larger ones that the main board can accept. In a common version, bumps between die and substrate are spaced 150–200 µm apart. [arxiv](https://arxiv.org/pdf/2211.13989)

**2. Silicon interposer (called "2.5D").** This is a thin slab of silicon placed *between* the dies and the substrate. Because it is patterned with chip-making tools, its wires can be much finer. The small bumps used on it, called microbumps, are spaced about 30–60 µm apart, and neighbouring dies can sit less than 50 µm from each other. [arxiv](https://arxiv.org/pdf/2211.13989)[imec-int](https://www.imec-int.com/en/articles/chiplets-piecing-together-next-generation-chips-part-i)

**3. 3D stacking.** One die sits on another. Signals travel through vertical connections, including metal posts that pass right through a die, called **through-silicon vias**. The faces can be joined by microbumps, or by bonding copper pads directly to copper pads (**hybrid bonding**), which targets pitches of 10 µm and below. [semiengineering](https://semiengineering.com/bumps-vs-hybrid-bonding-for-advanced-packaging)

**These combine.** Stacked memory is a tower of memory dies on a base die, linked by through-silicon vias. That tower is 3D. It is then often set *beside* a processor, with a silicon interposer under both. That placement is 2.5D. [spectrum.ieee.org](https://spectrum.ieee.org/stacking-chips-sideways)[image-ppubs.uspto.gov](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/11990461)

<!-- tapestry-visual:start id=ch04.it02.v1 -->
![Three cross-sections. Two dies side by side on a substrate with widely spaced bumps. A processor beside a memory tower on a silicon interposer with finer bumps. Two dies stacked vertically, where heat from the lower die must pass through the upper die to reach the cooler.](Attachments/ch04_it02_v1.jpg)
*Schematic, not to scale: substrate only, interposer with stacked memory, and die-on-die stacking. Follow each heat arrow to the cooler.*
<!-- tapestry-visual:end id=ch04.it02.v1 -->

> [!question] Checkpoint 1  
> Does a silicon interposer replace the package substrate?

> [!check]- Answer & Why  
> No. The order from bottom to top is substrate, interposer, dies. The interposer supplies very fine die-to-die wiring, and the substrate still spreads connections out to the circuit board.

#### Worked example: two dies, three arrangements

**Assumptions:** two dies, each 10 mm × 10 mm and each using 50 W. Pitches are 150 µm (substrate), 50 µm (interposer) and 10 µm (hybrid-bonded stack).

**Step 1: connections per mm².** One mm is 1000 µm, so a square grid holds $(1000 \div \text{pitch})^2$ points.

- Substrate: $(1000 \div 150)^2 \approx 44$
- Interposer: $(1000 \div 50)^2 = 400$
- Stack: $(1000 \div 10)^2 = 10{,}000$

*Why square it?* A finer pitch packs more points along both length and width.

**Step 2: how much area can link the two dies?** Side by side, assume only a strip 1 mm deep along the facing edge is used: $10 \times 1 = 10$ mm². Stacked, the whole $10 \times 10 = 100$ mm² face is available.

*Why the difference?* Side-by-side links are limited by how many wires fit along the side of the chip. [spectrum.ieee.org](https://spectrum.ieee.org/hbm-on-gpu-imec-iedm)

**Step 3: multiply.**

| Arrangement | Calculation | Connections, at most |
| --- | --- | --- |
| Substrate | 10 × 44 | about 440 |
| Interposer | 10 × 400 | 4,000 |
| Stack | 100 × 10,000 | 1,000,000 |

These are ceilings, because real designs also use many contacts to deliver power.

**Step 4: wire length.** [Inference] The substrate route is usually longest, the interposer route shorter, and the vertical route shortest (tens of µm through a thinned die, compared with a sideways trip that can be millimetres). Shorter wires mean less wire delay.

**Step 5: watts per footprint.** *Footprint* means the area the arrangement covers, seen from above.

- Side by side: $100\text{ W} \div 200\text{ mm}^2 = 0.5$ W/mm²
- Stacked: $100\text{ W} \div 100\text{ mm}^2 = 1.0$ W/mm²

*Why does this matter?* The cooler is on top. In typical packages, about 95 percent of the heat leaves that way. Stacking doubles the watts under each mm², and the lower die's heat must also get through the upper die. [spectrum.ieee.org](https://spectrum.ieee.org/hbm-on-gpu-imec-iedm)

**Step 6: extra cost.** A plain substrate is the simplest of the three. An interposer adds a piece of silicon, and chip fabrication costs more than circuit-board manufacturing. [Inference] Stacking adds thinning, vertical connections and precise bonding. Which of interposer or stacking costs more depends on the design, so do not assume an order. [image-ppubs.uspto.gov](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/11488944)

#### The pattern

[Inference] These are tendencies for comparable designs, not guarantees:

|  | Substrate | Interposer (2.5D) | 3D stack |
| --- | --- | --- | --- |
| Connection density | Lowest | Higher | Can be highest |
| Die-to-die wire | Longest | Shorter | Shortest |
| Extra packaging cost | Lowest | Higher | Higher |
| Heat escape | Easiest | Easy to moderate | Hardest |

#### Your turn (faded example)

A processor die uses 30 W and a memory die uses 2 W. Each is 8 mm × 8 mm. Use a 50 µm pitch for both arrangements, and a 1 mm deep edge strip for side by side.

> [!question] Step A  
> Find the maximum number of connections, side by side and stacked.

> [!check]- Answer & Why  
> Side by side: $8 \times 1 \times 400 = 3{,}200$. Stacked: $8 \times 8 \times 400 = 25{,}600$. That is 8 times as many, purely from using the face instead of an edge strip, since the pitch did not change.

> [!question] Step B  
> Find the watts per mm² of footprint for each.

> [!check]- Answer & Why  
> Side by side: $32 \div 128 = 0.25$ W/mm². Stacked: $32 \div 64 = 0.5$ W/mm². The same power now leaves through half the area.

> [!question] Step C  
> If you stack them, which die goes next to the cooler, and why?

> [!check]- Answer & Why  
> [Inference] The 30 W processor, so most of the heat does not have to pass through another die. The catch is that the processor's power and signals may now have to come up through the memory die, which takes extra design work.

### Discriminative Contrast

**Refute: "Packaging is only a protective case."** The package does protect, but in the examples above it also set how many connections were possible, how long the wires were and how hard cooling would be. Those are performance limits.

**Refute: "3D stacking always beats side by side."** Two cases show why not:

- AMD first stacked extra on-chip memory *on top of* the processor cores. It blocked heat on its way to the cooler, forcing lower voltage and clock speeds (clock speed is how many working steps a chip takes per second). In the next design, AMD moved that memory underneath, improving heat transfer from the cores. [techspot](https://www.techspot.com/review/3114-amd-ryzen-9-9950x3d2/)[idc](https://www.idc.com/resource-center/blog/amd-ryzen-7-9800x3d-processor-review/)
- In a computer *simulation* by the research centre imec, simply stacking memory on an AI-style processor drove its temperature sharply up compared with the usual side-by-side layout. Recovering took several design changes, including slowing down the processor. [spectrum.ieee.org](https://spectrum.ieee.org/hbm-on-gpu-imec-iedm)

```mermaid
flowchart TD
    S[Stack one die on another] --> A[Whole faces can connect]
    S --> B[Vertical wires are short]
    S --> C[More watts per footprint]
    S --> D[One die blocks the other from the cooler]
    A --> G[Gain: more connections]
    B --> H[Gain: less wire delay]
    C --> T[Higher temperature]
    D --> T
    T --> L[May force a slower clock]
```

| Easy to confuse | The test that separates them |
| --- | --- |
| Substrate vs interposer | Is it the board-like base, or a silicon layer added on top of that base? |
| 2.5D vs 3D | Are the dies beside each other on a shared layer, or on top of each other? |
| Stacked memory vs stacked processor system | Is only the memory a tower beside the processor, or is something sitting on the processor itself? |

### Exit Check (Retrieval & Discrimination)

> [!question] 1. Sketch it  
> From memory, draw side views of all three arrangements, including stacked memory. Mark the cooler and where the connections are finest.

> [!check]- Answer & Why  
> Bottom to top: (i) substrate, dies side by side, cooler; (ii) substrate, interposer, then processor beside a memory tower, cooler; (iii) substrate, die, die, cooler. [Inference] The finest connections are typically between directly bonded faces in (iii). The memory tower in (ii) is itself 3D, so one product can use both ideas.

> [!question] 2. Pitch  
> Pitch improves from 40 µm to 10 µm over the same area. How many times as many connections fit?

> [!check]- Answer & Why  
> $(40 \div 10)^2 = 16$ times. Answering 4 counts only one direction of the grid.

> [!question] 3. Judge the pitch  
> "We stacked our two 150 W processor dies instead of placing them side by side, so the product is strictly better." What is missing?

> [!check]- Answer & Why  
> "Better" has no metric or conditions. If the dies are the same size and keep the same power, watts per footprint double. Ask for temperature and *sustained* clock speed under load, with the cooler specified, against the side-by-side baseline. Also ask for cost and for the evidence level: simulation, lab demo, trial production or volume production.

> [!question] 4. Transfer  
> "Our die uses a smaller node label than our rival's, so how we package it hardly matters." Respond.

> [!check]- Answer & Why  
> A node label is a product name, not a measure of speed or cost, and it says nothing about how dies are connected or cooled. Two products with similar dies can differ in connection count, wire length and heat escape because of packaging.

### Retention Anchors

- **Substrate:** the fine board underneath.
- **Interposer:** silicon between dies and substrate, for finer wiring.
- **2.5D is beside. 3D is on top.**
- **Density goes with pitch squared:** half the pitch, four times the connections.
- **Stacking trades space for heat:** shorter links, but more watts under each mm².
- **Before saying "3D is better," ask:** which die is hot, and where is the cooler?

## The toll on every bit

## The toll on every bit

### Advance Organizer

**Where you are.** You have seen why a big die can be split into **chiplets** (smaller dies that work together as one chip), placed side by side or stacked. This unit asks what it costs for those pieces to talk to each other and to memory.

**What you need from earlier.**

- **Charge and energy:** a wire holds charge like a small bucket (capacitance). Filling it takes energy, which ends up as heat, and power is energy used per second.
- **Wires and memory lag:** transistors improved faster than the wires and memory that supply them with data.
- **Side by side or stacked:** chiplets can share a package substrate (the base board inside the package), sit on a silicon interposer (a slice of silicon carrying fine wiring), or be stacked with vertical connections.

**Words used here.** A **bit** is a single 0 or 1. A **byte** is 8 bits. A **link** is any path that carries bits from one place to another. **Memory** is where data waits until the processor needs it.

**The problem solved.** A pitch says "our processor is three times faster." You will be able to tell whether that speed can actually be used.

> [!question] Entry Prediction  
> A chip performs 1 trillion additions per second. Its memory delivers 100 billion bytes per second. It must add up a list occupying 8 billion bytes, where each number takes 8 bytes.
>
> You double the chip's speed. Does the job take **(A)** about half as long, **(B)** somewhat less time, or **(C)** about the same time? Commit to a reason.

> [!check]- Answer & Why  
> **(C), about the same.** The additions need only 1 millisecond, but delivering the list needs 80 milliseconds. The processor was already waiting for data, so a faster processor just waits more. The worked example below shows the steps.

### Concrete-to-Abstract Model

#### Start with one wire

Take a thin on-chip wire with a capacitance of about 0.2 picofarads per millimetre, driven at 0.8 volts. (**Pico** means $10^{-12}$. A **farad** is the unit of capacitance.)

The energy drawn from the supply to charge it once is capacitance × voltage²:

| Wire length | Capacitance | Energy per charge |
| --- | --- | --- |
| 1 mm | 0.2 pF | about 0.13 pJ |
| 10 mm | 2 pF | about 1.3 pJ |

A **pJ** (picojoule) is $10^{-12}$ joules. Ten times the length means ten times the capacitance, so ten times the energy. A real bit stream does not recharge the wire on every bit, so the average is lower, but it still grows with length.

This gives the first new idea, **energy per bit moved**: the energy spent to carry one bit from its source to its destination.

#### Then leave the die

Longer and bulkier paths generally cost more per bit. These are **rounded teaching values**; real figures depend on the design.

| Path | Rough distance | Energy per bit |
| --- | --- | --- |
| Short wire on one die | about 1 mm | 0.1 pJ |
| Up or down a die stack | under 0.1 mm | 0.1 pJ |
| Chiplet to chiplet, through interposer | a few mm | 0.5 pJ |
| Chiplet to chiplet, through substrate | several mm or more | 1.5 pJ |
| Reading memory stacked beside the processor | a few mm | 4 pJ |
| Reading memory chips on the circuit board | several cm | 20 pJ |

The last two rows include the energy to read the memory itself, not only the wires.

<!-- tapestry-visual:start id=ch04.it03.v1 -->
![Side view showing a processor with a stacked die and a neighbouring chiplet on an interposer and substrate, plus a distant memory chip on the circuit board, with data paths of increasing length.](Attachments/ch04_it03_v1.jpg)
*Three trips for a bit: up a stack, across an interposer, or out across the board (not to scale).*
<!-- tapestry-visual:end id=ch04.it03.v1 -->

In the picture, compare the path to the **stacked die** with the path to the **far memory chip**. Shortening that trip is a major reason for advanced packaging.

#### The first invariant: link power

Energy per bit tells you the toll for one crossing. Multiply by the number of crossings per second to get power:

$$
P_{\text{link}} = E_{\text{bit}} \times R
$$

Here $R$ is bits per second. A handy shortcut: **pJ per bit × terabits per second = watts**, because $10^{-12} \times 10^{12} = 1$. (**Tera** means $10^{12}$.)

#### Two different kinds of "fast"

- **Latency** is the wait between asking for data and receiving the first of it.
- **Bandwidth** is how much data arrives per second once it is flowing.

Think of a shower. Latency is how long you wait for hot water to arrive. Bandwidth is how many litres per minute then come out. The analogy breaks in one way: a chip can have many requests waiting at once, while you usually wait for one stream.

For a single request:

$$
\text{time} \approx \text{latency} + \frac{\text{bytes requested}}{\text{bandwidth}}
$$

Take a latency of 100 nanoseconds (billionths of a second) and a bandwidth of 50 billion bytes per second.

| Request | Waiting | Flowing | Total | What doubling bandwidth does |
| --- | --- | --- | --- | --- |
| 64 bytes | 100 ns | 1.3 ns | about 101 ns | almost nothing |
| 1 billion bytes | 100 ns | 20 ms | about 20 ms | nearly halves it |

Now suppose a program makes a million 64-byte requests, and each answer says where to look next. The requests cannot overlap, so the total is about 101 ms. The same 64 million bytes, streamed as one block, would take about 1.3 ms.

#### The second invariant: what limits the job

```mermaid
flowchart LR
  M["Memory holds the data"] -->|"bandwidth limits bytes per second"| L["Link: each bit pays an energy toll"]
  L --> P["Processor limits operations per second"]
  P --> Q{"Which takes longer: moving or computing?"}
  Q -->|"moving"| W["Memory-limited: processor waits"]
  Q -->|"computing"| C["Compute-limited: faster processor helps"]
```

When moving and computing happen at the same time (our simplifying assumption), run time is roughly the **larger** of:

$$
t_{\text{compute}} = \frac{\text{operations}}{\text{operations per second}} \qquad t_{\text{data}} = \frac{\text{bytes moved}}{\text{bandwidth}}
$$

The **memory wall** is the situation where processors can compute much faster than memory can feed them, so data delivery becomes the binding constraint. It bites hardest when a job does little work on each byte.

### Worked → Faded Practice + Misconception Repair

#### Worked example: two jobs, one chip

The chip does $10^{12}$ operations per second, and memory delivers 100 billion bytes per second.

- **Job A (adding a list):** 8 billion bytes, 1 billion additions.
- **Job B (heavy math):** 0.8 billion bytes, 800 billion operations.

| Step | Job A | Job B | Why this step |
| --- | --- | --- | --- |
| 1. Compute time | 1 ms | 800 ms | How long if data were always ready |
| 2. Data time | 80 ms | 8 ms | How long to deliver the bytes |
| 3. Take the larger | **80 ms** | **800 ms** | The slower activity sets the pace |
| 4. Double processor speed | 80 ms | **400 ms** | Helps only the compute-limited job |
| 5. Instead, double bandwidth | **40 ms** | 800 ms | Helps only the memory-limited job |

For Job A, the chip performs 1 billion additions in 80 ms. That is 12.5 billion per second, or just **1.25%** of what it can do.

**Now price the movement.** Suppose a system streams 500 billion bytes per second from memory.

1. Convert to bits: $500 \times 10^9 \times 8 = 4$ terabits per second. Energy figures here are per *bit*.
2. Memory on the circuit board: $20 \times 4 = 80$ W.
3. Stacked memory beside the processor: $4 \times 4 = 16$ W.

At the same data rate, the shorter path saves 64 W.

#### Faded practice: the price of splitting a die

A design is split into two chiplets that exchange 2 trillion bytes per second. The power allowed for this link is 20 W.

> [!question] Your turn
>
> 1. Convert the traffic to terabits per second.
> 2. Find the link power through the substrate (1.5 pJ per bit) and through the interposer (0.5 pJ per bit).
> 3. Which fits the allowance?
> 4. Rearrange $P = E_{\text{bit}} \times R$ to find the most traffic the substrate link can carry within 20 W.

> [!check]- Answer & Why
>
> 1. $2 \times 8 = 16$ terabits per second.
> 2. Substrate: $1.5 \times 16 = 24$ W. Interposer: $0.5 \times 16 = 8$ W.
> 3. Only the interposer fits.
> 4. $R = P / E_{\text{bit}} = 20 / 1.5 \approx 13.3$ terabits per second, about 1.67 trillion bytes per second.
>
> **Why it matters:** on one die, over about 1 mm at 0.1 pJ per bit, this traffic would cost only 1.6 W. Splitting the die can improve yield, but traffic that now crosses between chiplets pays a higher toll. The interposer lowers that toll, at the price of another piece of silicon to manufacture.

#### Misconception repair

**"Once the chips are connected, distance no longer matters."** A connection only makes transfer *possible*. A longer wire has more capacitance, so each bit generally costs more energy. Long wires also add delay. Two layouts with the same wiring diagram can therefore differ sharply in power.

**"A faster processor speeds up any task."** Job A shows otherwise. A faster processor shortens only the compute time. A newer node name on the processor does not change this either: a node name is a product label, not a promise about how fast data arrives.

**A related trap: "Moving memory closer removes all the waiting."** Stacked memory mainly raises bandwidth and lowers energy per bit. Much of memory latency arises inside the memory itself, so a chain of dependent requests may improve very little.

### Exit Check (Production & Transfer)

> [!question] Transfer: the factory inspection pitch  
> A vendor says: "Our new processor computes 3× faster, so your visual inspection station will run 3× faster."
>
> Each product image is 200 million bytes and needs 2 operations per byte. The current chip does 2 trillion operations per second. Memory on the circuit board delivers 20 billion bytes per second at 20 pJ per bit. Assume moving and computing overlap.
>
> 1. Test the claim and explain the cause of your result.
> 2. An alternative keeps the old processor but uses stacked memory: 200 billion bytes per second at 4 pJ per bit. Find the time per image, the link power while data is flowing, and the link energy per image.
> 3. What should the vendor have stated?

> [!check]- Answer & Why  
> **1. The claim fails for this workload.**
>
> - Operations per image: $200 \times 10^6 \times 2 = 4 \times 10^8$.
> - Compute time: 0.2 ms now, about 0.067 ms with the new chip.
> - Data time: $200 \times 10^6 / (20 \times 10^9) = 10$ ms.
>
> Both processors take about 10 ms per image. Data delivery is the binding constraint, so the speedup is about 1×, not 3×.
>
> **2. Stacked memory:**
>
> - Data time is 1 ms, still longer than 0.2 ms of computing, so the station processes images about **10× faster**.
> - Power while flowing: 1.6 terabits per second × 4 pJ = **6.4 W**, compared with $0.16 \times 20 = 3.2$ W before.
> - Energy per image: 1.6 billion bits × 4 pJ = **6.4 mJ** (thousandths of a joule), compared with 32 mJ before.
>
> Power rises while data is flowing because ten times as many bits move each second. Energy per image falls fivefold because each bit is cheaper. Energy and power answer different questions.
>
> **3. The missing conditions:** which workload, how many operations per byte, what memory bandwidth, and what baseline. "3× compute" is a claim about the processor, not about your station. The station may also have other bottlenecks, such as the camera or the product handling, which these numbers do not cover.

### Retention Anchors

**Core primitives**

- **Latency:** wait until the first data arrives.
- **Bandwidth:** data delivered per second.
- **Energy per bit moved:** the toll for each bit's trip.
- **Memory wall:** computing outpaces the delivery of data.

**Causal edges**

- Longer wire → more capacitance → more energy per bit.
- Energy per bit × bits per second → link power.
- Few operations per byte → processor waits → extra processor speed is wasted.
- Shorter, denser connections → cheaper bits and more room for bandwidth.

**Boundary conditions**

- "Run time ≈ the larger of the two times" assumes moving and computing overlap. If they happen one after the other, add them.
- Small requests that depend on each other are limited by latency, even with huge bandwidth.
- Compute-heavy jobs on little data do benefit from a faster processor.
- The energy table holds rounded teaching values. For a real claim, ask for the measured figure and what it includes.

**One-line test for any chip claim:** *How many bytes must move, how far, and is that slower than the math?*

## Heat and assembly losses

## Heat and assembly losses

### Advance Organizer

**Where you are.** You have seen that chiplets (several smaller dies working as one product) can sit side by side or be stacked. Both layouts promise better products, and both have a physical bill to pay.

**What you already have:**

- Power in watts (W) is energy used per second, and in a chip it ends up as heat.
- Voltage, current and resistance are linked by $V = I \times R$.
- When independent things must *all* succeed, you multiply their chances.

**The problem this unit solves.** A roadmap says, "We will stack more dies and add more chiplets." You will be able to ask two questions with numbers: *How hot does it get?* and *How many assembled parts actually work?*

> [!question] Entry Prediction  
> Commit to both answers before reading on.
>
> 1. Two identical 50 W dies sit side by side under one cooler. You stack them under the same cooler instead. Does the hottest die get **cooler**, **stay the same**, or get **hotter**?
> 2. A product needs 12 chiplets attached, and each attachment succeeds 99% of the time. Is the share of working assemblies closest to **99%**, **89%** or **50%**?

> [!check]- Answer & Why
>
> 1. **Hotter.** The total power is unchanged, but all of it must now leave through the area of one die instead of two. The lower die also has an extra layer between it and the cooler.
> 2. **About 89%.** All 12 attachments must succeed, so you multiply 0.99 by itself 12 times: $0.99^{12} \approx 0.886$.

---

### Concrete-to-Abstract Model

#### Concrete case: one die under a cooler

A die uses 50 W. On top of it sit a soft paste that fills air gaps, a metal lid, and a **heat sink** (a finned metal block that passes heat to the air). The air is at 40 °C.

After a few minutes the die settles at 62.5 °C, which is 22.5 °C above the air. At 100 W on the same cooler, this simple model gives a rise of 45 °C. Twice the heat flow needs twice the temperature difference to push it out.

That gives a single number for the cooling path:

$$
R_{\text{th}} = \frac{\text{temperature rise}}{\text{power}} = \frac{22.5\ \text{°C}}{50\ \text{W}} = 0.45\ \text{°C/W}
$$

This is **thermal resistance**: how many degrees of temperature difference it takes to push each watt of heat through something. Lower is better.

It behaves like the electrical resistance you already know:

| Electricity | Heat |
| --- | --- |
| Voltage difference (V) | Temperature difference (°C) |
| Current (A) | Heat flow (W) |
| Resistance (Ω) | Thermal resistance (°C/W) |
| $V = I \times R$ | $\Delta T = P \times R_{\text{th}}$ |

Here $\Delta T$ just means "temperature difference." As with a wire, a longer path (a thicker layer) raises resistance, and a wider path (more area) lowers it.

#### Representation: the heat path through a stack

A **heat path** is the chain of layers heat crosses to reach the air. Resistances one after another add up.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 300" role="img" aria-label="Heat paths for two dies side by side and stacked" style="max-width:100%;height:auto;font-family:sans-serif;font-size:13px">  
<title>Side by side versus stacked heat paths (svg_diagram)</title>  
<g fill="none" stroke="currentColor" stroke-width="1.5">  
<rect x="30" y="50" width="280" height="40" />  
<rect x="50" y="100" width="100" height="30" />  
<rect x="190" y="100" width="100" height="30" />  
<rect x="50" y="140" width="100" height="40" />  
<rect x="190" y="140" width="100" height="40" />  
<rect x="30" y="190" width="280" height="20" />  
<rect x="370" y="50" width="280" height="40" />  
<rect x="460" y="100" width="100" height="30" />  
<rect x="460" y="140" width="100" height="40" />  
<rect x="460" y="183" width="100" height="14" />  
<rect x="460" y="200" width="100" height="40" />  
<rect x="370" y="250" width="280" height="20" />  
</g>  
<g stroke="`#e8710a`" stroke-width="3" fill="none">  
<path d="M64 160 V68 M58 77 L64 68 L70 77" />  
<path d="M204 160 V68 M198 77 L204 68 L210 77" />  
<path d="M474 220 V68 M468 77 L474 68 L480 77" />  
</g>  
<g fill="currentColor" text-anchor="middle">  
<text x="170" y="25" font-weight="bold">Side by side</text>  
<text x="510" y="25" font-weight="bold">Stacked</text>  
<text x="170" y="74">shared heat sink: 0.25</text>  
<text x="108" y="120">lid: 0.20</text>  
<text x="248" y="120">lid: 0.20</text>  
<text x="108" y="165">die 50 W</text>  
<text x="248" y="165">die 50 W</text>  
<text x="170" y="205">substrate (base)</text>  
<text x="545" y="74">same sink: 0.25</text>  
<text x="518" y="120">lid: 0.20</text>  
<text x="518" y="165">top 50 W</text>  
<text x="610" y="195">bond: 0.10</text>  
<text x="518" y="225">bottom 50 W</text>  
<text x="510" y="265">substrate (base)</text>  
<text x="340" y="292">All resistances in °C/W. "Lid" includes the paste. Orange arrows show heat flow.</text>  
</g>  
</svg>

#### Abstract rule

$$
T_{\text{die}} = T_{\text{air}} + \sum (\text{heat crossing each layer} \times R_{\text{th of that layer}})
$$

The symbol $\sum$ means "add these up for every layer between the die and the air." **Each layer is charged for all the heat that crosses it**, including heat from other dies.

We assume all heat leaves upward. In real packages some leaks down into the circuit board, which lowers temperatures. Pulling the other way, hotter chips leak more current and so make more heat. Treat the results as first estimates.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: side by side versus stacked

Use the values in the diagram, with 40 °C air.

**Side by side**

1. **Shared sink:** it carries both dies' heat. $100 \times 0.25 = 25$ °C.
2. **Each die's own lid area:** it carries only that die's heat. $50 \times 0.20 = 10$ °C.
3. **Die temperature:** $40 + 25 + 10 = 75$ °C.

**Stacked**

1. **Shared sink:** the total heat is the same, so the rise is still 25 °C.
2. **Lid area:** there is now only *one* die-sized exit, carrying 100 W. $100 \times 0.20 = 20$ °C. The top die is at $40 + 25 + 20 = 85$ °C.
3. **Bond layer between the dies:** only the bottom die's heat crosses it. $50 \times 0.10 = 5$ °C.
4. **Bottom die:** $85 + 5 = 90$ °C.

The hottest point went from 75 °C to 90 °C with the same total power and the same cooler.

> **Misconception repair: "Stacking adds performance with no thermal penalty."**  
> Stacking does bring real gains: shorter connections, more bandwidth and less energy per bit moved. Those savings can trim some power. They do not remove the heat of the two dies, which now shares one exit. If the limit is 95 °C, each stacked die here can use at most **55 W**, while each side-by-side die could use about **79 W**.

> [!question] Faded Practice 1: which die goes on top?  
> Stack an 80 W logic (computing) die and a 10 W memory die, using the same cooler and air.
>
> - Sink rise: $90 \times 0.25 = 22.5$ °C
> - Lid rise: $90 \times 0.20 = 18$ °C
> - Top die: $40 + 22.5 + 18 = 80.5$ °C
>
> **You finish:** find the bottom die's temperature (a) with logic on top and (b) with memory on top. Which order is better?

> [!check]- Answer & Why  
> (a) Only the memory's 10 W crosses the bond: $80.5 + 10 \times 0.10 = 81.5$ °C.
>
> (b) The logic's 80 W crosses the bond: $80.5 + 80 \times 0.10 = 88.5$ °C.
>
> **Put the hungry die next to the cooler**, so that less heat crosses the bond. Still check each die against its own limit, since memory may tolerate less heat than logic. A real example is AMD's Ryzen 7 9800X3D (2024), which moved the added memory die underneath the processor die so the processor sits closer to the cooler.

#### From tiny squares to assembly joins

You built die yield by cutting a die into tiny squares: the die works only if *every* square escapes a killer defect, so the chances multiply.

A package follows the same logic. It works only if *every* attachment (**join**) succeeds. This is **assembly yield compounding**. Start 1,000 four-chiplet packages with 99% success per join:

| After joining | Still good (rounded) |
| --- | --- |
| chiplet 1 | 990 |
| chiplet 2 | 980 |
| chiplet 3 | 970 |
| chiplet 4 | 961 |

For $n$ joins that each succeed with chance $j$, and fail independently:

$$
Y_{\text{assembly}} = j^{\,n}
$$

Testing dies first helps, but no test is perfect. If a die that passed is truly good with chance $q$, then $Y_{\text{package}} = (q \times j)^n$. In this model, one failure scraps the whole package, including its good dies.

#### Worked example: how far should you split?

Take 600 mm² (6 cm²) of circuitry and a defect density of $D = 0.1$ per cm². Let $j = 0.97$. Assume perfect testing ($q = 1$), and ignore wafer edge loss and the extra area needed for links between chiplets.

For 4 chiplets:

1. **Die yield:** each die is 1.5 cm², so $e^{-1.5 \times 0.1} = 0.861$. Failed dies are discarded before assembly.
2. **Assembly yield:** $0.97^4 = 0.885$.
3. **Share of manufactured silicon that ends up in working packages:** $0.861 \times 0.885 = 0.762$.

The same three steps for other splits:

| Chiplets | Die yield | Assembly yield | Silicon in working packages |
| --- | --- | --- | --- |
| 1 | 0.549 | 0.970 | 53% |
| 2 | 0.741 | 0.941 | 70% |
| 4 | 0.861 | 0.885 | **76%** |
| 8 | 0.928 | 0.784 | 73% |
| 16 | 0.963 | 0.614 | 59% |

```mermaid
flowchart LR
    A["Split into more chiplets"] --> B["Each die is smaller"]
    B --> C["Die yield rises: less silicon rejected at test"]
    A --> D["More joins needed"]
    D --> E["Assembly yield falls: more whole packages scrapped"]
    C --> F["Share of silicon in working packages"]
    E --> F
```

> **Misconception repair: "Adding more chiplets can only improve yield."**  
> It improves *die* yield while adding chances to fail at *assembly*. Early splits gain a lot because a large die wastes so much silicon. Later splits gain little at the die level but keep paying for every join. Here the best listed choice is 4. A different $D$ or $j$ moves that answer.

> [!question] Faded Practice 2: eight chiplets with imperfect testing  
> Let $q = 0.99$ and $j = 0.98$ with 8 chiplets.
>
> - Success per chiplet position: $0.99 \times 0.98 = 0.9702$
>
> **You finish:** (a) find the package yield. (b) Find it again if better equipment raises $j$ to 0.99.

> [!check]- Answer & Why  
> (a) $0.9702^8 \approx 0.785$, or about 78.5%.
>
> (b) $(0.99 \times 0.99)^8 = 0.9801^8 \approx 0.851$, or about 85.1%.
>
> A one-point gain per join became more than six points per package, because the improvement applies at all 8 positions.

---

### Exit Check (Production & Transfer)

> [!question] Audit this pitch  
> "Our old product has one 30 W die. Our new one stacks **three** such dies, each the same size as before, under the **same cooler**. You get triple the computing, and yield improves because we use chiplets."
>
> Given: air 35 °C; sink 0.30 °C/W; lid 0.40 °C/W; each bond between neighboring dies 0.20 °C/W; die limit 95 °C; $q = 0.99$; $j = 0.98$ per die attached. All heat leaves upward.
>
> 1. In one or two sentences, explain *why* the bottom die is the hottest.
> 2. Find the old die's temperature and the new bottom die's temperature.
> 3. Compare old and new package yield.
> 4. What is the largest equal power per die that keeps the stack within its limit?

> [!check]- Answer & Why  
> **1. Cause.** The bottom die's heat crosses every layer above it, and each of those layers also carries other dies' heat. Its temperature includes all those rises added together.
>
> **2. Temperatures.**
>
> - Old: $35 + 30 \times 0.30 + 30 \times 0.40 = 56$ °C.
> - New top die: $35 + 90 \times 0.30 + 90 \times 0.40 = 98$ °C.
> - Middle die: the upper bond carries 60 W, so $98 + 60 \times 0.20 = 110$ °C.
> - Bottom die: the lower bond carries 30 W, so $110 + 30 \times 0.20 = 116$ °C.
>
> Even the top die exceeds the limit.
>
> **3. Yield.** Old: $0.99 \times 0.98 = 0.970$. New: $0.9702^3 \approx 0.913$. Yield **falls** from about 97% to 91%. The dies did not get smaller than the old one, so there is no die-yield gain. There are simply three chances to fail instead of one.
>
> **4. Power limit.** With $P$ watts per die, the bottom temperature is:
>
> $$
> 35 + 3P(0.30 + 0.40) + 2P(0.20) + P(0.20) = 35 + 2.7P
> $$
>
> Setting this to 95 gives $P \approx 22$ W, down from 30 W.
>
> **Verdict.** "Triple the computing" is unsupported. It assumes each die can run as before, and at that power the stack overheats. The claim needs a stated power per die, a better cooler or lower-resistance bonds, and a named baseline for "yield improves."

---

### Retention Anchors

**Core primitives**

- **Thermal resistance:** $\Delta T = P \times R_{\text{th}}$, measured in °C/W.
- **Heat path:** add the temperature rise of every layer between the die and the air, using the heat that actually crosses each layer.
- **Assembly yield compounding:** $Y_{\text{package}} = (q \times j)^n$.

**Causal edges**

- Stacking → one shared exit area and extra layers → hotter dies at the same power.
- Hungry die nearer the cooler → less heat through the bonds → lower peak temperature.
- More chiplets → higher die yield **and** more joins → a trade-off, not a free gain.

**Boundary conditions**

- $R_{\text{th}}$ here gives the settled temperature, not how fast the chip warms up.
- The one-direction heat path ignores heat spreading sideways or leaving through the board.
- Multiplying join chances assumes independent failures. A warped base or a faulty bonding machine can make failures arrive together.
- "Silicon in working packages" measures waste only. It does not by itself say which design is the better business choice.

## When packaging sets supply and cost

## When packaging sets supply and cost

### Advance Organizer

In this chapter you split one chip into several pieces (**chiplets**) and joined them in a package. This unit asks two business questions about that package:

1. **What does one working part cost?**
2. **How many working parts can ship?**

Four earlier ideas do most of the work:

- **What a sellable chip costs:** wafer cost is shared among only the good dies, and one-time design and mask cost is shared among the units sold.
- **The scanner as a factory bottleneck:** a production line can go no faster than its slowest required step.
- **The toll on every bit:** moving data between separate pieces costs energy, and longer or less dense links cost more.
- **Heat and assembly losses:** every joining step can fail, and one failure can scrap a package full of good dies.

The examples use an **AI accelerator**, a chip package built to do the heavy arithmetic of artificial intelligence. All prices, quantities and yields in the examples are invented round numbers for practice.

> [!question] Entry Prediction  
> Each accelerator needs 1 processor die and 4 memory stacks. In one quarter a company can get:
>
> - good processor dies: 300,000
> - memory stacks: 800,000
> - assembly slots (packages the joining line can build): 125,000
>
> 80% of assembled packages work. The company buys 50% more processor wafers. **How many more working accelerators does it ship?** Write down a number before opening the answer.

> [!check]- Answer & Why  
> **None.** The assembly line can still build only 125,000 packages, and 80% of those is 100,000 working parts. The extra dies wait in storage. If you predicted 50% more, you treated the processor as the only input that matters.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Open up one accelerator

The **memory stacks** are several memory dies piled vertically. They sit beside the processor die on a **silicon interposer**, a slice of silicon carrying very fine wires. The interposer sits on a **package substrate**, the sturdier board that connects the package to the outside world.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 270" width="100%" role="img">  
<title>Package cross-section with cost lines (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="270" fill="`#ffffff`" />  
<rect x="60" y="180" width="520" height="34" fill="`#c8e6c9`" stroke="`#222222`" />  
<rect x="100" y="150" width="440" height="30" fill="`#cfd8dc`" stroke="`#222222`" />  
<rect x="240" y="95" width="160" height="55" fill="`#bbdefb`" stroke="`#222222`" />  
<g fill="`#ffe0b2`" stroke="`#222222`">  
<rect x="125" y="98" width="90" height="13" /><rect x="125" y="111" width="90" height="13" /><rect x="125" y="124" width="90" height="13" /><rect x="125" y="137" width="90" height="13" />  
<rect x="425" y="98" width="90" height="13" /><rect x="425" y="111" width="90" height="13" /><rect x="425" y="124" width="90" height="13" /><rect x="425" y="137" width="90" height="13" />  
</g>  
<g font-family="sans-serif" font-size="14" fill="`#111111`" text-anchor="middle">  
<text x="320" y="120">Processor die</text>  
<text x="320" y="138">USD 500</text>  
<text x="170" y="62">Memory stack</text>  
<text x="170" y="80">USD 200 each</text>  
<text x="470" y="62">4 stacks in all</text>  
<text x="470" y="80">(2 shown)</text>  
<text x="320" y="170">Interposer: USD 100</text>  
<text x="320" y="202">Package substrate: USD 60</text>  
<text x="320" y="242">Assembly (joining): USD 80</text>  
<text x="320" y="262">Final test of finished package: USD 60</text>  
</g>  
<g stroke="`#222222`">  
<line x1="170" y1="84" x2="170" y2="98" />  
<line x1="470" y1="84" x2="470" y2="98" />  
</g>  
</svg>

#### Worked Example 1: cost of one working part

The processor wafer costs $15,000. It holds 60 dies, and half are good. Assume failed packages are thrown away whole.

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Good dies per wafer | $60 \times 0.5 = 30$ | Bad dies are never assembled |
| 2. Cost per good die | $15{,}000 \div 30 = \$500$ | Good dies carry the whole wafer bill |
| 3. Memory | $4 \times 200 = \$800$ | Every part uses four stacks |
| 4. All inputs for one attempt | $500+800+100+60+80+60 = \$1{,}600$ | Each attempt consumes all of these |
| 5. Cost per **working** part | $1{,}600 \div 0.8 = \$2{,}000$ | 10 attempts cost $16,000 but give only 8 parts |

This is the **total cost of a packaged part**. The memory costs more than the processor die, and assembly failures add $400 to every part you can sell.

If design and masks cost $300 million and you sell 1 million parts, add another $300, for $2,300 in all.

> [!question] Faded Example 1  
> A smaller accelerator uses a $12,000 wafer with 80 dies at 50\% yield, so each good die costs $300. It needs 2 memory stacks at $150 each, a $70 interposer, a $50 substrate, $50 of assembly and $30 of test. 80% of packages work.
>
> 1. What do the inputs for one attempt total?
> 2. What does one working part cost, before design and mask cost?
> 3. What does it cost if package yield rises to 90%?

> [!check]- Answer & Why
>
> 1. $300 + 300 + 70 + 50 + 50 + 30 = \$800$
> 2. $800 \div 0.8 = \$1{,}000$
> 3. $800 \div 0.9 \approx \$889$
>
> No input became cheaper in step 3. Fewer good dies and memory stacks were thrown away, so each working part carries less waste.

#### Step 2: Count what can ship

Cost asks what one part **uses up**. Supply asks which input **runs out first**. To compare inputs, convert each into the number of packages it could support.

```mermaid
flowchart LR
    W["Good processor dies<br/>300,000 packages' worth"] --> A["Assembly line<br/>125,000 slots<br/>(runs out first)"]
    M["Memory stacks<br/>800,000 / 4 = 200,000"] --> A
    I["Interposers<br/>240,000"] --> A
    S["Substrates<br/>250,000"] --> A
    A --> T["Final test<br/>can check 220,000"]
    T --> O["Working parts<br/>125,000 x 0.8 = 100,000"]
```

#### Worked Example 2: shipments in one quarter

1. **Convert to packages.** Divide each supply by the amount one package needs. Only memory changes: $800{,}000 \div 4 = 200{,}000$.
2. **Take the smallest.** The list is 300,000; 200,000; 240,000; 250,000; 125,000; 220,000. The smallest is 125,000, because no package can be finished while any required input or step is missing.
3. **Apply package yield.** $125{,}000 \times 0.8 = 100{,}000$ working parts.

This is **supply capped by the scarcest input**. The scarcest input is the **binding constraint**.

> [!question] Faded Example 2  
> The company doubles its assembly slots to 250,000. Everything else stays the same.
>
> 1. Which input now runs out first?
> 2. How many working parts ship?

> [!check]- Answer & Why
>
> 1. **Memory**, at 200,000 packages.
> 2. $200{,}000 \times 0.8 = 160{,}000$.
>
> Doubling assembly raised shipments by 60%, not 100%. Relieving one limit exposes the next one, so always recheck the whole list after an expansion.

#### Step 3: One chiplet, several products

**Chiplet reuse** means designing a die once and using it in several products. Suppose a company sells small, medium and large processors.

| Plan | One-time cost |
| --- | --- |
| Three separate single-die designs, $200 million each | $600 million |
| One chiplet design ($250 million), used 1, 2 or 4 times, plus three package designs ($20 million each) | $310 million |

Reuse saves $290 million up front. Now suppose the chiplet versions cost $20 more per part to make, averaged over the products sold.

$$
\text{Break-even volume} = \frac{290{,}000{,}000}{20} = 14{,}500{,}000 \text{ parts}
$$

- At 2 million parts, the extra making cost is $40 million, so reuse is still $250 million ahead.
- At 20 million parts, the extra making cost is $400 million, so separate designs are $110 million cheaper.

#### Step 4: The general rules

Cost of one working package, where $Y_{\text{pkg}}$ is the fraction of assembled packages that work:

$$
C_{\text{part}} = \frac{C_{\text{dies}} + C_{\text{memory}} + C_{\text{interposer}} + C_{\text{substrate}} + C_{\text{assembly}} + C_{\text{test}}}{Y_{\text{pkg}}}
$$

Then add design cost:

$$
C_{\text{sold}} = C_{\text{part}} + \frac{\text{one-time cost}}{\text{parts sold}}
$$

Supply, where $S$ is how much of an input you have, $n$ is how much one package needs, and $\min$ means "take the smallest":

$$
\text{Working parts} = Y_{\text{pkg}} \times \min\left(\frac{S_1}{n_1}, \frac{S_2}{n_2}, \dots\right)
$$

**In words: costs add up, but supply takes the smallest.**

### First-Principles Mechanism & Misconceptions

#### Why the two rules differ

Every finished package consumes **all** its inputs, so their costs add. A failed package loses them all, so you divide by package yield.

Inputs usually **cannot substitute** for one another. A spare processor die cannot do the job of a missing memory stack, so surplus in one place does not fill a shortage in another.

The simple rules need adjusting in these cases:

- **Stored stock** can let shipments exceed this quarter's production until the stock is gone.
- **Low demand** can be the real limit. Then more supply of anything sells nothing extra.
- **A second supplier or a partly working design** can loosen a limit, for example by selling a version with fewer memory stacks.
- **Shared lines** force a choice between products, because an assembly slot used for one is unavailable to another.

#### The 2023–24 accelerator shortage

The leading accelerators used **high-bandwidth memory** (stacked memory placed beside the processor) and TSMC's **CoWoS** packaging (chip-on-wafer-on-substrate, an interposer-based method).

In September 2023, TSMC's chairman said the problem was a shortage of CoWoS packaging capacity rather than of AI chips, with the company able to support about 80% of customer demand. The analyst firm SemiAnalysis also reported that Nvidia had no trouble getting additional wafer supply. [www.anandtech.com](https://at-web1.www.anandtech.com/show/20045/tsmc-short-supply-of-compute-gpus-to-persist-for-15-years)[newsletter.semianalysis.com](https://newsletter.semianalysis.com/p/ai-capacity-constraints-cowos-and)

Memory was tight too. By May 2024, the memory maker SK Hynix had sold out its high-bandwidth memory for 2024 and almost all of 2025. [Fortune](https://fortune.com/asia/2024/05/02/sk-hynix-ceo-sold-out-chips-2025-ai-boom/)

[Inference] Which input was tightest probably varied between buyers and over time. These statements do not give a complete count of every input.

Sources: [AnandTech on TSMC](https://at-web1.www.anandtech.com/show/20045/tsmc-short-supply-of-compute-gpus-to-persist-for-15-years), [SemiAnalysis](https://newsletter.semianalysis.com/p/ai-capacity-constraints-cowos-and), [Fortune on SK Hynix](https://fortune.com/asia/2024/05/02/sk-hynix-ceo-sold-out-chips-2025-ai-boom/)

#### Misconception 1: "Only leading-edge wafer fabs limit chip supply"

> [!question] Predict  
> A government pays for a new fab making the most advanced processor wafers. Accelerator assembly and memory output stay unchanged, and one of them is already the tightest limit. What happens to accelerator shipments?

> [!check]- Answer & Why  
> **Refute:** they do not rise. The new fab adds an input that was not scarce.
>
> **Repair:** wafer fabs *can* be the binding constraint, but you have to check. List every required input and step, convert each to packages, and take the smallest.

#### Misconception 2: "Chiplets are cheaper by definition"

> [!question] Predict  
> A 100 mm² chip is split into two chiplets of 55 mm² each. The extra 5 mm² on each holds the link between them. Do smaller dies make the product cheaper?

> [!check]- Answer & Why  
> **Refute:** not here. With 0.1 defects per cm², the single die already yields about 90%, so there is little waste to recover.
>
> - Single die: about $27.6 of silicon.
> - Two chiplets: about $28.2 of silicon, because of the added link area.
>
> Then the two-die package costs more to assemble and test, and fails more often.
>
> **Repair:** chiplets pay off only when their gains (better die yield, reuse, or exceeding the maximum printable die size) outweigh link area, packaging cost, assembly loss and link energy.

### Contrasting Cases

#### Large chip versus small chip

Both cases use a $16,000 wafer, 0.1 defects per cm², and the yield curve $Y = e^{-D \times A}$, where $D$ is defect density and $A$ is die area. Die prices include testing each die before assembly.

|  | Large, single | Large, split | Small, single | Small, split |
| --- | --- | --- | --- | --- |
| Die area | 800 mm² | 2 × 440 mm² | 100 mm² | 2 × 55 mm² |
| Dies per wafer | 64 | 128 | 640 | 1,200 |
| Die yield | 44.9% | 64.4% | 90.5% | 94.6% |
| Silicon per package | $557 | $388 | $27.6 | $28.2 |
| Packaging and final test | $80 | $150 | $8 | $20 |
| Package yield | 98% | 95% | 99% | 97% |
| **Cost per working part** | **$650** | **$566** | **$36** | **$50** |

The method is the same in all four columns. The large chip gains because splitting recovers a lot of wasted silicon. The small chip loses because there was little to recover.

#### Reuse versus a look-alike

| Situation | Is it reuse? | What follows |
| --- | --- | --- |
| One compute chiplet appears in three products | Yes | One design bill is spread over all three products' sales |
| One product is split into two different chiplets used nowhere else | **No** (non-example) | You pay to design two dies and gain no sharing across products |

The second case may still be worthwhile for yield or size reasons, but reuse cannot be its justification.

### Exit Check (Unassisted Production)

Work these without looking back.

> [!question] 1. Mechanism recall  
> Why do input costs add while input supplies do not? And why does 80% package yield raise cost per working part by 25% rather than 20%?

> [!check]- Answer & Why  
> Each package consumes every input, so you pay for all of them. Output stops when any one required input runs out, so the smallest supply sets the limit.
>
> For yield, $1 \div 0.8 = 1.25$. The bill for 10 attempts is shared among 8 working parts, not 10.

> [!question] 2. Discrimination  
> Use Worked Examples 1 and 2 ($2,000 per part; 100,000 shipped). Compare:
>
> - **A:** the processor die falls from $500 to $400.
> - **B:** package yield rises from 80% to 90%.
>
> What does each do to cost and to shipments?

> [!check]- Answer & Why
>
| Change | Cost per working part | Shipments |
| --- | --- | --- |
| A | $1{,}500 \div 0.8 = \$1{,}875$ | 100,000 (unchanged) |
| B | $1{,}600 \div 0.9 \approx \$1{,}778$ | $125{,}000 \times 0.9 = 112{,}500$ |
>
> A cheaper die does not create an assembly slot. Higher package yield gets more working parts from the same scarce slots, so it improves both.

> [!question] 3. Novel transfer  
> A pitch says: "We have reserved 500,000 good chiplets per quarter, and each product uses 2, so we will ship 250,000 products."
>
> Each product also needs 6 memory stacks, and 720,000 stacks are available. Assembly can build 200,000 packages. Package yield is 90%. Inputs per attempt are: chiplets $100 each, memory $100 per stack, interposer $90, substrate $40, assembly $50, test $20.
>
> Find the cost per working part and the realistic shipments. Should new money go to wafers, assembly or memory?

> [!check]- Answer & Why  
> **Cost:** $200 + 600 + 90 + 40 + 50 + 20 = \$1{,}000$ per attempt, so $1{,}000 \div 0.9 \approx \$1{,}111$ per working part, before design cost.
>
> **Supply:** chiplets support 250,000 packages, memory 120,000, assembly 200,000. Memory binds, so shipments are $120{,}000 \times 0.9 = 108{,}000$.
>
> **Investment:** memory first. With enough of it (at least 1.2 million stacks), assembly becomes the limit at 180,000 working parts. Reaching 250,000 shipments would need more assembly capacity, memory *and* chiplets, because failed packages consume inputs too.
>
> The pitch counted only one input and ignored package yield.

> [!question] 4. Spiral link  
> A second scanner lets a processor wafer factory produce 40% more wafers, yet the company ships no more accelerators. Explain using the scanner bottleneck idea. Then say where "cost per good die" enters this unit's cost sum.

> [!check]- Answer & Why  
> The scanner may have been the slowest step **inside the wafer factory**, but the accelerator supply chain also includes memory and assembly. The same bottleneck rule applies to the larger chain, and its slowest part lies elsewhere.
>
> Cost per good die supplies the $C_{\text{dies}}$ term. It is only one term in the packaged cost, and it is then affected by package yield too.

### Retention Anchors

**Primitives**

- **Total cost of a packaged part:** add everything one attempt uses, divide by package yield, then add the share of one-time cost.
- **Chiplet reuse:** one die design serves several products and shares its design bill.
- **Scarcest input:** convert every supply to packages, take the smallest, then apply package yield.

**Causal edges**

- Package fails → all its parts are lost → cost per working part rises.
- Binding constraint expands → shipments rise → the next constraint appears.
- Smaller dies → less defect waste, but more link area and assembly work.
- Reuse → lower one-time cost, which must be weighed against any extra cost per part.

**Refuted**

- "Only leading-edge wafer fabs limit supply." Memory, packaging, substrates, test or demand can limit it.
- "Chiplets are cheaper by definition." They are cheaper only when the gains exceed the added costs.

**Next:** you will choose a package for a product on your own, using both the cost sum and the supply list.

## Unaided: choose a package for a product brief

## Unaided: choose a package for a product brief

**[Unverified] This label covers the whole unit.** All products, prices, yields, heat values and supply limits below are invented for practice. The arithmetic follows from those inputs, with rounding, but the results do not describe any real chip or supplier.

### Advance Organizer

**Goal.** Given a new product brief, you will choose a package, defend it with numbers, and say what change would reverse your choice.

**When to use this.** Use it when someone asks how a chip should be built, or claims that one way of building it is best.

The three options:

| Option | What it is |
| --- | --- |
| **Single die** | One piece of silicon in one package |
| **2.5D** | Smaller dies (chiplets) side by side on an **interposer**, a thin slab carrying very fine wires |
| **3D** | Dies stacked on top of each other with vertical connections |

What you need first, because each step below uses one of these:

| Earlier idea | One-line refresher |
| --- | --- |
| Die yield | The fraction of dies that work: $Y = e^{-D \times A}$, where $D$ is defects per cm² and $A$ is die area in cm² |
| Known good die | Test chiplets before assembly, so bad ones are not built into good packages |
| Reticle limit | The largest area that can be printed as one die, about 858 mm² on standard lithography tools |
| Thermal resistance | Temperature rise = power × resistance |
| Break-even (ch00.it08) | A higher one-time cost pays off only if the per-unit saving adds up to more than it |
| One big die or small ones (ch04.it01) | Small dies yield better, but joining them costs money, power and assembly losses |
| When packaging sets supply and cost (ch04.it05) | The scarcest input caps output, and losses at assembly raise the cost of every good part |

> [!question] Entry Prediction  
> A team says: "3D has the shortest links and uses the least energy per bit, so it is the best package."
>
> Their chip uses 150 W for computing plus 0.5 W for the 3D links. The stack's thermal resistance is 0.50 °C per watt. The temperature may rise by at most 60 °C. Is 3D the best choice?

> [!check]- Answer & Why  
> **No. It is not even allowed.** The rise is $150.5 \times 0.50 \approx 75$ °C, above the 60 °C limit.
>
> A strength in one measure (link energy) cannot make up for breaking a hard limit (temperature). In a stack, some heat has to pass through other silicon to get out, which is why this stack has a high thermal resistance.

### Conceptual Why + Worked Example

#### Start with a sofa

You rent a vehicle to move a sofa. First you cross off every vehicle the sofa will not fit in. Only then do you compare prices. A cheap small car is not a bargain, because it cannot do the job.

A **design brief as a set of constraints** means reading the brief as two lists:

- **Musts:** pass or fail limits, such as size, temperature and supply.
- **Score:** what you compare among the survivors, here the total cost per good packaged part.

The analogy has one limit. A sofa stays the same size in every vehicle, but a chip's power changes with the package, because each package spends different energy on its links. So you must check every option with its own numbers.

#### What a flip point is

A bus costs you per ride, while a monthly pass costs a fixed amount. At some number of rides, the cheaper choice switches.

A **flip point** is the value of one input at which your choice reverses, with the other inputs held fixed. A decision stated with its flip point tells the reader when to stop trusting it.

#### The procedure

```mermaid
flowchart TD
    A["Read the brief"] --> B["1. Sort into musts and score"]
    B --> C{"2. Does this option pass every must?"}
    C -- "No" --> X["Drop it and record the failed limit"]
    C -- "Yes" --> D["3. Cost per good packaged part"]
    D --> E["4. Add one-time cost divided by volume"]
    E --> F["Pick the lowest"]
    F --> G["5. Change one input until the winner changes"]
    G --> H["6. State choice, numbers and flip points"]
```

#### Brief A: a video-processing chip

The design needs 600 mm² of silicon as one die. Split in two, it needs two chiplets of 315 mm² each, the extra area being link circuits. The halves exchange 10 Tbit/s (10 trillion bits each second).

**Musts:** printable dies, temperature rise of 60 °C or less, and enough supply for 400,000 good parts.  
**Score:** total cost per good part.

| Input | Single die | 2.5D | 3D |
| --- | --- | --- | --- |
| Computing power | 150 W | 150 W | 150 W |
| Energy per bit on the new link | none | 0.5 pJ | 0.05 pJ |
| Thermal resistance (°C per W) | 0.30 | 0.30 | 0.50 |
| Package and assembly | $40 | $140 | $180 |
| Assembly yield | 99% | 95% | 90% |
| One-time cost (design, masks) | $20M | $29M | $35M |

One pJ (picojoule) is $10^{-12}$ joules. Other inputs: a wafer costs $12,000, $D = 0.2$ per cm², and testing costs $12 per part for either the one big die or the two chiplets together. The interposer supplier promises 500,000 units.

#### Step 2: check the musts

**Why first:** there is no point pricing something you cannot ship.

Link power is bits per second × energy per bit. For 2.5D that is $10 \times 10^{12} \times 0.5 \times 10^{-12} = 5$ W. For 3D it is 0.5 W.

| Check | Single die | 2.5D | 3D |
| --- | --- | --- | --- |
| Largest die ≤ 858 mm² | 600, pass | 315, pass | 315, pass |
| Temperature rise ≤ 60 °C | $150 \times 0.30 = 45$, pass | $155 \times 0.30 = 46.5$, pass | $150.5 \times 0.50 = 75$, **fail** |
| Supply | pass (assumed) | needs $400{,}000 / 0.95 = 421{,}053$ interposers, pass | not needed, already failed |

#### Step 3: cost per good packaged part

**Why divide by yield:** you pay for everything you start, but you sell only what works.

| Quantity | Single die (600 mm²) | One chiplet (315 mm²) |
| --- | --- | --- |
| Die yield | $e^{-0.2 \times 6} = 0.30$ | $e^{-0.2 \times 3.15} = 0.53$ |
| Gross dies per wafer (given) | 90 | 186 |
| Good dies per wafer | about 27 | about 99 |
| Cost per good die | $443 | $121 |

Then add testing and packaging, and divide by assembly yield, because a failed assembly throws away the good dies inside it.

- Single die: $(443 + 12 + 40) / 0.99 = 500$, so **$500**.
- 2.5D: $(242 + 12 + 140) / 0.95 = 415$, so **$415**.

#### Step 4: add the one-time cost

**Why:** a lower per-unit cost can hide a higher entry fee.

- Single die: $500 + 20{,}000{,}000 / 400{,}000 = 550$, so **$550**.
- 2.5D: $415 + 29{,}000{,}000 / 400{,}000 = 487.5$, so **about $488**.

**Choose 2.5D.** It saves about $62 per part, roughly $25M over the program.

#### Step 5: find the flip points

**Why:** the inputs are forecasts, so you need to know how far each can move.

**Volume.** 2.5D costs $9M more up front and saves $85 per part.

$$
V^* = \frac{9{,}000{,}000}{500 - 415} \approx 106{,}000 \text{ parts}
$$

Below this volume, choose the single die.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 350" role="img" style="max-width:100%;height:auto">  
<title>Flip point in volume for Brief A (svg_diagram)</title>  
<text x="300" y="18" text-anchor="middle" font-size="14" fill="currentColor">Brief A: total program cost against volume (svg_diagram)</text>  
<line x1="80" y1="300" x2="570" y2="300" stroke="currentColor" />  
<line x1="80" y1="300" x2="80" y2="35" stroke="currentColor" />  
<g font-size="11" fill="currentColor">  
<text x="80" y="316" text-anchor="middle">0</text>  
<text x="200" y="316" text-anchor="middle">100k</text>  
<text x="320" y="316" text-anchor="middle">200k</text>  
<text x="440" y="316" text-anchor="middle">300k</text>  
<text x="560" y="316" text-anchor="middle">400k</text>  
<text x="72" y="304" text-anchor="end">$0</text>  
<text x="72" y="192" text-anchor="end">$100M</text>  
<text x="72" y="79" text-anchor="end">$200M</text>  
<text x="320" y="338" text-anchor="middle">Good parts sold</text>  
</g>  
<line x1="80" y1="277.5" x2="560" y2="52.5" stroke="`#d9730d`" stroke-width="3" />  
<line x1="80" y1="267.4" x2="560" y2="80.6" stroke="`#2f80ed`" stroke-width="3" stroke-dasharray="8 5" />  
<line x1="207" y1="218" x2="207" y2="300" stroke="currentColor" stroke-dasharray="3 3" />  
<circle cx="207" cy="218" r="5" fill="currentColor" />  
<g font-size="12" fill="currentColor">  
<text x="390" y="105" text-anchor="end">Single die (solid)</text>  
<text x="480" y="145">2.5D (dashed)</text>  
<text x="215" y="240">Flip point: about 106k</text>  
</g>  
</svg>

**Defect density.** As a factory process matures, $D$ usually falls (the yield learning curve). Rather than solving the equation, try several values and repeat steps 3 and 4.

| $D$ (per cm²) | Single die, total per part | 2.5D, total per part | Winner |
| --- | --- | --- | --- |
| 0.20 | $550 | $488 | 2.5D |
| 0.17 | $476 | $465 | 2.5D |
| 0.16 | $454 | $457 | Single die, barely |
| 0.15 | $434 | $450 | Single die |
| 0.10 | $348 | $419 | Single die |

The flip is **near 0.16**. Better yield helps the big die more, because it had more to gain.

**Assembly yield.** Set the 2.5D total equal to $550 and solve for its yield $y$:

$$
\frac{394}{y} + 72.5 = 550 \quad\Rightarrow\quad y \approx 0.825
$$

Below about 83%, the single die wins.

**Power.** 2.5D passes only while $(P + 5) \times 0.30 \le 60$, so $P \le 195$ W. The single die passes up to 200 W. Between 195 and 200 W the choice flips to the single die, and above 200 W nothing passes.

#### Step 6: state the verdict

> "Choose 2.5D: about $488 per part against $550 for a single die, and 3D overheats. Switch to a single die if volume falls below about 106,000, $D$ falls to about 0.16, or assembly yield falls below about 83%. Recheck if computing power exceeds 195 W."

> [!question] Checkpoint  
> Suppose computing power in Brief A drops to 100 W. 3D now passes the temperature check. Does it become the choice?

> [!check]- Answer & Why  
> **No.** The rise is $100.5 \times 0.50 \approx 50$ °C, so 3D is now allowed. Its cost is $(242 + 12 + 180)/0.90 = 482$ dollars, plus $35\text{M}/400{,}000 = 87.5$, for about $570. That is still above 2.5D at $488. Passing the musts only lets an option compete.

### Faded Example

#### Brief B: a data-heavy accelerator

The design has 500 mm² of computing circuits and 500 mm² of fast memory circuits, which exchange 200 Tbit/s. Computing power is 80 W. The temperature rise limit is 50 °C. Volume is 200,000.

| Input | 2.5D | 3D |
| --- | --- | --- |
| Energy per bit | 0.5 pJ | 0.05 pJ |
| Thermal resistance (°C per W) | 0.30 | 0.50 |
| Dies and test per part | $300 | $300 |
| Package and assembly | $180 | $240 |
| Assembly yield | 96% | 90% |
| One-time cost | $30M | $40M |

A useful shortcut: 1 Tbit/s at 1 pJ per bit is exactly 1 W.

**Already done:** a single die would be 1,000 mm², which is above 858 mm², so it fails.

> [!question] Your turn: complete the missing steps
>
> 1. 2.5D temperature rise = ______. Pass or fail?
> 2. 3D temperature rise = ______. Pass or fail? Which package do you choose?
> 3. At what traffic level does 2.5D just pass?
> 4. If traffic is only 150 Tbit/s, which package wins, and at what total cost per part?

> [!check]- Answer & Why
>
> 1. Link power is $200 \times 0.5 = 100$ W. Rise is $(80 + 100) \times 0.30 = 54$ °C, so it **fails**.
> 2. Link power is $200 \times 0.05 = 10$ W. Rise is $(80 + 10) \times 0.50 = 45$ °C, so it **passes**. Choose **3D**, the only survivor. Its worse heat path is outweighed by the 90 W it saves on links.
> 3. $(80 + 0.5T) \times 0.30 = 50$ gives $T \approx 173$ Tbit/s. That is the flip point: below it, 2.5D is allowed and cost decides.
> 4. Both pass: 2.5D rises 46.5 °C and 3D about 44 °C.
>    - 2.5D: $480 / 0.96 = 500$, plus $30\text{M}/200{,}000 = 150$, for **$650**.
>    - 3D: $540 / 0.90 = 600$, plus $40\text{M}/200{,}000 = 200$, for **$800**.
>
>    **2.5D wins.** 3D's lower temperature earns nothing extra once both are within the limit.

In Brief A, 3D failed on heat. In Brief B, 3D was the only package that passed. **No package is best for every product.**

### Boundary Conditions & Failure Modes

| Where it breaks | Why | What to do |
| --- | --- | --- |
| Inputs move together | More traffic also raises power. A flip point assumes only one input changes | Recalculate with the linked inputs changed together |
| A close result | A $3 gap at $D = 0.16$ is small beside the doubt in any forecast | Call it a near tie and say which input needs better evidence |
| Defects cluster or come from the design | The simple yield formula assumes scattered, independent defects | Use measured yield for that product and process |
| Testing lets bad chiplets through | Assembly yield will be lower than assumed | Include the test escape losses |
| A must is missing | Schedule, board space or supply may rule out your winner | Audit the brief for unstated limits |
| Numbers come from a lab demo | A demo does not show volume-production yield or cost | Ask which rung of the evidence ladder each input comes from |
| "A smaller nm label will make it cheaper" | The node name is a product label. Wafer price, yield and the mix of circuit types all matter | Price the new process as its own option |

If **no** option passes, do not pick the least bad one and call it a solution. Report which must failed and what would have to change.

### Exit Check (Unassisted Problem & Transfer)

Work both without looking back.

> [!question] Problem: an industrial camera processor  
> It needs 100 mm² of silicon as one die, or two chiplets of 55 mm² each. Computing power is 8 W, the temperature rise limit is 40 °C, and volume is 500,000. A wafer costs $9,000. Testing costs $1 per good die.
>
| Input | Single die | 2.5D | 3D |
| --- | --- | --- | --- |
| Gross dies per wafer | 640 | 1,190 | 1,190 |
| Die yield | 0.82 | 0.90 | 0.90 |
| Link power | 0 W | 0.5 W | 0.1 W |
| Thermal resistance (°C per W) | 2.0 | 2.0 | 3.0 |
| Package and assembly | $6 | $30 | $40 |
| Assembly yield | 99% | 97% | 93% |
| One-time cost | $6M | $9M | $11M |
>
> a) Choose a package and justify it.  
> b) Is there a volume that reverses your choice against 2.5D?  
> c) Is there a 2.5D package price that reverses it?  
> d) How large would the single die's one-time cost have to be for 2.5D to win?

> [!check]- Answer & Why  
> **a) Single die.** All three pass on heat, with rises of 16, 17 and about 24 °C, and all dies are printable.
>
|  | Single die | 2.5D | 3D |
| --- | --- | --- | --- |
| Good-die cost, all dies | $17.15 | $16.81 | $16.81 |
| Per good packaged part | $24.39 | $50.32 | $63.23 |
| With one-time cost | **$36.39** | $68.32 | $85.23 |
>
> Splitting a small die saves only $0.34 of silicon, which is far less than the added packaging cost.
>
> **b) No.** The single die is cheaper both up front and per part, so the two cost lines never cross at a positive volume.
>
> **c) No.** A tie needs $(p + 18.81)/0.97 + 18 = 36.39$, which gives $p \approx -0.97$. Even a free 2.5D package would not quite win. "No flip point in this input" is a valid and useful answer.
>
> **d) About $22M.** $(68.32 - 24.39) \times 500{,}000 \approx 21.97$ million.

> [!question] Transfer: a roadmap pitch  
> A company says: "Chiplets are right for our whole roadmap." Assume every option passes its musts, and each product sells 200,000 units.
>
> - **Single die:** each product costs $20M once and $200 per good part.
> - **Chiplets:** one shared chiplet design costs $25M once. Each product then adds $2M once and costs $215 per good part.
>
> a) Which wins for one product? For three?  
> b) From how many products do chiplets win?  
> c) With three products, what volume per product reverses the choice?  
> d) Rewrite the pitch so that it is defensible.

> [!check]- Answer & Why  
> **a)** One product: single die costs $60M and chiplets $70M, so **single die** wins. Three products: single dies cost $180M and chiplets $160M, so **chiplets** win.
>
> **b)** $60n = 25 + 45n$ (in millions) gives $n \approx 1.67$. Chiplets win from **two products**, because reuse spreads the shared design cost.
>
> **c)** $60\text{M} + 600V = 31\text{M} + 645V$ gives $V \approx 644{,}000$. **Above** that volume, single dies win, because their lower per-part cost outweighs the extra design bills. In Brief A, high volume favored 2.5D. Here it favors single dies. Check which option is cheaper per part before saying what volume does.
>
> **d)** "Chiplets are cheaper for our roadmap if at least two products really can share the design and, for three products, each sells fewer than about 644,000 units." The claim of sharing still needs evidence.

### Retention Anchors

**Decision triggers**

- "Best package" → ask: best for which brief?
- A die area near or above 858 mm² → check printability first.
- Heavy traffic between dies → convert it into watts.
- "It pays off at volume" → compute the flip point.
- Several products share a die → spread the shared one-time cost.

**Things that stay true in this procedure**

- Musts come before the score.
- Each option is checked and priced with its own numbers.
- A verdict has a choice, the numbers behind it, and what would reverse it.

**Traps**

- Treating the newest package as the winner.
- Comparing die costs while leaving out testing, assembly losses or one-time costs.
- Assuming that more volume always favors chiplets.
- Forcing a flip point where none exists.

## Chapter 4 Synthesis: Splitting the Chip: Chiplets and Advanced Packaging

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Product brief: the musts"] --> B{"Can one die be printed and yield well?"}
    B -->|"Yes"| C["Single die stays a candidate"]
    B -->|"No, or costly"| D["Split into chiplets"]
    D --> E["Smaller dies, tested before joining: less wasted silicon"]
    D --> F["Extra link circuits and more joins"]
    D --> G{"How to arrange the dies?"}
    G -->|"2.5D: beside"| H["Interposer or substrate links"]
    G -->|"3D: on top"| I["Shortest, densest links"]
    H --> J["Bytes moved and distance set speed and link power"]
    I --> J
    I --> K["More watts through one area: hotter dies"]
    J --> K
    F --> L["Package yield = q times j, to the power n"]
    E --> M["Cost per working package"]
    L --> M
    M --> N["Add share of one-time cost; reuse lowers it"]
    L --> O["Shipments = scarcest input times package yield"]
    C --> P["Check musts first, then compare"]
    J --> P
    K --> P
    N --> P
    O --> P
    P --> Q["Verdict: choice, numbers, what would reverse it"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Think of A when | Think of B when | Common mistake |
| --- | --- | --- | --- |
| **A:** Single die / **B:** Chiplets | The die is small or already yields well | The die is too big to print, yields poorly, or can be reused | Assuming chiplets are always cheaper |
| **A:** 2.5D (beside) / **B:** 3D (on top) | Heat is high and ordinary interposer links are enough | Very dense, short links are needed and heat can escape | Calling 3D "better" without checking which die is hot |
| **A:** Substrate / **B:** Interposer | Coarser wiring is enough | Dies need finer wiring between them | Treating them as the same layer |
| **A:** Latency / **B:** Bandwidth | Small requests wait on each other | Large amounts of data stream through | Expecting more bandwidth to fix a waiting chain |
| **A:** Energy per bit / **B:** Link power | Comparing how costly two paths are | Finding the watts that must be cooled | Forgetting to multiply by bits per second |
| **A:** Die yield / **B:** Package yield | Asking how many dies come out good | Asking how many assembled products work | Counting die gains and ignoring join losses |
| **A:** Cost per unit / **B:** One-time cost | The cost repeats on every attempt | Design and setup are paid once | Comparing die prices only |
| **A:** Musts / **B:** Score | An option can be rejected outright | Ranking the options that survived | Letting a high score excuse a failed must |

### Interleaved Practice Set

The numbers below are made-up teaching values.

> [!question] 1. The hot link  
> A compute die uses 150 W. It exchanges 2 TB/s with memory. A substrate link costs 5 pJ per bit, and an interposer link costs 1 pJ per bit. Assume all link power heats the same path, with 0.25 °C/W to air at 40 °C. The limit is 95 °C.
>
> a) Which link keeps the die within its limit?  
> b) A job moves 6 TB and needs 2 s of computing, with the two overlapping. Would a processor twice as fast help?

> [!check]- Answer & Why  
> **a)** 2 TB/s is 16 × 10¹² bits per second.
>
| Link | Link power | Total power | Die temperature |
| --- | --- | --- | --- |
| Substrate | 80 W | 230 W | 40 + 230 × 0.25 = **97.5 °C**, fails |
| Interposer | 16 W | 166 W | 40 + 166 × 0.25 = **81.5 °C**, passes |
>
> **b)** No. Moving takes 6 ÷ 2 = 3 s, which is longer than the 2 s of math. A faster processor would still wait for data.
>
> **Why it matters:** the way dies are connected changes the heat, not only the speed.

> [!question] 2. Split or not?  
> Each die that passed testing is truly good with chance q = 0.99. Each join succeeds with chance j = 0.98.
>
> - **Single die:** 600 mm² (24 mm × 25 mm). One attempt costs USD 190, with one join.
> - **Four chiplets:** 165 mm² each. One attempt costs USD 150, with four joins. They need USD 8 million more in one-time cost.
>
> Which would you build for 100,000 units? For 1,000,000?

> [!check]- Answer & Why  
> **Check the musts:** the single die fits inside 26 mm × 33 mm, so it can be printed.
>
| Option | Package yield | Cost per working part, before one-time cost |
| --- | --- | --- |
| Single die | 0.99 × 0.98 = 0.970 | 190 ÷ 0.970 = USD 195.84 |
| Chiplets | 0.9702⁴ = 0.886 | 150 ÷ 0.886 = USD 169.30 |
>
> Chiplets save about USD 26.54 per unit. The flip point is 8,000,000 ÷ 26.54 ≈ **301,000 units**.
>
> - At 100,000 units, choose the **single die**.
> - At 1,000,000 units, choose **chiplets**.
>
> **What could reverse it:** worse joining raises the flip point. Reusing a chiplet in a second product spreads the one-time cost and can lower it.
>
> Note that the chiplets use 660 mm² in total, more than 600 mm², because of the link circuits. They can still be cheaper.

> [!question] 3. Where is the bottleneck?  
> Each package needs 4 chiplets, 2 memory stacks and 1 interposer. Monthly supply is 500,000 good chiplets, 180,000 memory stacks, 100,000 interposers and 110,000 assembly attempts. Package yield is 0.89.
>
> How many products ship? If memory supply rises to 240,000, how many **more** ship?

> [!check]- Answer & Why  
> Convert every supply to packages:
>
| Input | Packages it can support |
| --- | --- |
| Chiplets | 125,000 |
| Memory | **90,000** |
| Interposers | 100,000 |
| Assembly | 110,000 |
>
> Shipments are 90,000 × 0.89 = **80,100**.
>
> With more memory, it could support 120,000, but interposers now limit the total to 100,000. Shipments become 89,000, so only **8,900 more**.
>
> **Why it matters:** fixing one shortage reveals the next one.

> [!question] 4. The "four times faster" claim  
> A seller says: "We halved the connection pitch, so your chip runs four times faster." Your job moves 12 GB and computes for 3 s, with the two overlapping. Bandwidth today is 2 GB/s. What is the best speedup you can expect?

> [!check]- Answer & Why  
> Half the pitch gives four times the connections in the same area. Suppose this really gives four times the bandwidth, 8 GB/s.
>
> - **Before:** the larger of 6 s and 3 s is 6 s.
> - **After:** the larger of 1.5 s and 3 s is 3 s.
>
> The speedup is **2×**, not 4×. The limit has moved from data delivery to computing.
>
> You should also ask whether each connection keeps the same speed, whether memory can supply 8 GB/s, and whether the dies stay cool. If the job is a chain of small dependent requests, latency matters and the gain may be much smaller.

### Novel Transfer Challenge

> [!question] The sealed factory camera  
> A camera checks parts on a conveyor. It sits in a sealed box with no fan.
>
> **Musts**
>
> - Each frame is finished within 10 ms.
> - No die goes above 105 °C.
>
> **Facts**
>
> - Each frame moves 40 MB and needs 6 ms of computing. Moving and computing overlap.
> - The logic die uses 8 W and the memory uses 2 W, including link power.
> - Air in the box is 50 °C. The shared path from the package to the air is 5 °C/W.
> - In the stack, the bond between dies is 1 °C/W. The supplier can only put **logic on the bottom**, farther from the cooler.
> - Ignore other layers and heat leaving through the board.
>
| Option | Bandwidth | Cost per attempt | Joins |
| --- | --- | --- | --- |
| A: memory far away on the board | 3 GB/s | USD 45 | 2 |
| B: 2.5D, side by side | 8 GB/s | USD 60 | 2 |
| C: 3D, stacked | 20 GB/s | USD 75 | 2 |
>
> Use q = 0.99 and j = 0.98. Choose an option, give the numbers, and say what would reverse your choice. Assume one-time costs are equal.

> [!check]- Answer & Why  
> **Step 1: check the deadline.**
>
| Option | Time to move data | Frame time | Result |
| --- | --- | --- | --- |
| A | 13.3 ms | 13.3 ms | Fails |
| B | 5 ms | 6 ms | Passes |
| C | 2 ms | 6 ms | Passes |
>
> **Step 2: check the heat.** All 10 W crosses the shared path, so the temperature there is 50 + 10 × 5 = 100 °C.
>
> - **B:** the dies sit at about **100 °C** and pass.
> - **C:** the 8 W from the logic die also crosses the bond. The logic die reaches 100 + 8 × 1 = **108 °C** and fails.
>
> **Step 3: price the survivor.** B's package yield is (0.99 × 0.98)² = 0.941. Its cost is 60 ÷ 0.941 ≈ **USD 63.74** per working part.
>
> **Verdict:** choose **B**. It is the only option that meets both musts. C's extra bandwidth does not help, because computing already takes 6 ms.
>
> **What would reverse it**
>
> - **Bigger frames:** above 80 MB, B misses the 10 ms deadline. C could help only if its heat problem were solved.
> - **No overlap:** B would take 5 + 6 = 11 ms and fail. C would take 8 ms but would still be too hot.
> - **Logic on top in C:** the memory would reach 100 + 2 × 1 = 102 °C, so C would pass on heat. It would then be worth comparing if B could no longer meet the deadline.
>
> **Caution:** B has only 5 °C of margin. In a real design, you would check hotter days, dust on the box and the measured thermal resistance before approving it.


# What a Factory Can Know: Sensing Limits

## The heater that chased static

## The heater that chased static

### Advance Organizer

So far this course has asked what a factory can **make**: how small it can print, how many dies work, and how chips are packaged. Chapter 5 asks what a factory can **know**.

An automatic machine never touches the truth directly. It acts on **readings**, the numbers its sensors report. Consider a hot plate that bakes the light-sensitive resist on a wafer. The bake temperature affects the width of the printed features. If the plate runs a few degrees off, dies can fail and yield can fall, while the control screen still shows the requested temperature.

To see how, we will use something simpler: an oven, a thermometer and an automatic heater.

> [!question] Entry Prediction  
> An oven is being held perfectly steady. Two thermometers inside it report, once an hour:
>
> - **A:** 182, 177, 181, 179, 178, 183
> - **B:** 185.02, 184.98, 185.01, 184.99, 185.00, 185.00
>
> You must connect one to an automatic heater set to 180 °C. Which do you pick, and what real temperature do you expect? Commit to an answer before opening.

> [!check]- Answer & Why  
> Many people pick **B** because it is calm and shows two decimals.
>
> Now add one fact: a trusted thermometer, already checked against known temperatures, showed **180.0 °C** the whole time. A jumps around the truth. B sits very consistently 5 °C above it.
>
> A heater using B would make B read 180, so the real oven would be at **175 °C**. Calmness told you B repeats itself. It did not tell you B is right.

### Intuition to Formalism

#### Concrete: three thermometers, one steady oven

Add a third thermometer, C, to the same oven. The trusted thermometer reads 180.0 °C at every hour.

| Hour | A (°C) | B (°C) | C (°C) |
| --- | --- | --- | --- |
| 0 | 182 | 185.02 | 180.0 |
| 1 | 177 | 184.98 | 180.5 |
| 2 | 181 | 185.01 | 181.0 |
| 3 | 179 | 184.99 | 181.5 |
| 4 | 178 | 185.00 | 182.0 |
| 5 | 183 | 185.00 | 182.5 |
| **Average** | **180.00** | **185.00** | **181.25** |

The oven did not change, so every change or gap in these columns comes from the measuring.

- **A has noise:** random scatter from one reading to the next, high or low with no usable pattern.
- **B has bias:** a constant offset, the same direction and about the same size every time.
- **C has drift:** an offset that slowly wanders as time passes. Here it climbs 0.5 °C per hour.

B also has a little noise (the last decimal flickers). One sensor can have all three faults at once.

#### Representational: the dartboard picture

Think of each reading as a dart and the true temperature as the bullseye. Noise is **scattered but centered**. Bias is **tight but off-center**. Drift is a cluster that **slowly moves**.

<!-- tapestry-visual:start id=ch05.it01.v1 -->
![Three dartboards with thermometers. First: darts scattered evenly around the center. Second: a tight cluster away from the center. Third: a cluster that starts at the center and gradually moves away over time.](Attachments/ch05_it01_v1.webp)
*Noise scatters, bias shifts, drift moves the shift over time.*
<!-- tapestry-visual:end id=ch05.it01.v1 -->

**What maps:** bullseye to true temperature, one dart to one reading, distance from the bullseye to how wrong that reading is.

**Where the picture breaks:** a dart player can see the bullseye. A thermometer screen shows only the darts, never the bullseye. Also, darts can miss in any direction, while a temperature can only be too high or too low.

#### Abstract: the invariant rule

$$
\text{reading} = \text{truth} + \underbrace{b}_{\text{bias}} + \underbrace{d(t)}_{\text{drift}} + \underbrace{n}_{\text{noise}}
$$

- $b$ is the offset at the first check.
- $d(t)$ is how much the offset has changed $t$ hours later, so $d(0)=0$. For steady drift, $d(t) = r\,t$, where $r$ is the change per hour. Real drift can also speed up, slow down or reverse.
- $n$ is different at every reading and averages out near zero. Any part that does not average out belongs to $b$ or $d(t)$.

Suppose the heater keeps the reading hovering at the dial setting $S$, and we ignore noise for a moment. Then:

$$
\text{truth} = S - b - d(t)
$$

**The heater removes the gap between the reading and the dial. It cannot remove the gap between the reading and the truth.**

#### Worked example: diagnose thermometer D

The oven is steady, and the trusted thermometer reads 200.0 °C.

| Time | D's readings (°C) |
| --- | --- |
| Hour 0 | 203.5, 202.5, 203.0 |
| Hour 4 | 205.5, 204.5, 205.0 |

1. **Noise: look within one short batch.** Readings differ by up to 0.5 °C from their batch average. *Why this works:* over such a short time drift has barely moved, and bias does not move, so the jumping is noise.
2. **Bias: compare the first average with the trusted value.** $203.0 - 200.0 = +3.0$ °C. *Why average first:* it calms the noise so the offset shows more clearly. *Why a trusted value:* D alone cannot reveal its own offset.
3. **Drift: repeat the comparison later.** The gap is now $205.0 - 200.0 = +5.0$ °C. It changed by 2.0 °C in 4 hours, so $r = 0.5$ °C per hour. *Why compare gaps:* a change in the gap separates sensor drift from a real temperature change.
4. **Predict the heater.** With the dial at 200, the real oven starts at $200 - 3 = 197$ °C. By hour 4 it has slid to $200 - 3 - 2 = 195$ °C.

Three readings give only an estimate of each average, and two checks cannot prove the drift was steady in between.

> [!question] Faded example: you finish thermometer E  
> The trusted thermometer reads 150.0 °C.
>
> - Hour 0: 146.8, 147.2, 147.0
> - Hour 8: 148.4, 148.8, 148.6
>
> 1. Noise: about ± ___ °C
> 2. Bias at hour 0: ___ °C
> 3. Drift rate: ___ °C per hour
> 4. Real oven temperature at hours 0 and 8, with the dial at 150: ___ and ___

> [!check]- Answer & Why
>
> 1. About **±0.2 °C**, the scatter inside each batch.
> 2. $147.0 - 150.0 =$ **−3.0 °C**. E reads low.
> 3. The gap goes from −3.0 to −1.4, a change of +1.6 over 8 hours, so **+0.2 °C per hour**.
> 4. $150 - (-3) =$ **153 °C**, then $153 - 1.6 =$ **151.4 °C**.
>
> A sensor that reads low makes the heater run **hot**. Here drift happens to shrink the gap for now. That is luck, not repair: if it continues, E will pass the truth and read high.

### First-Principles Mechanism & Misconceptions

#### Why the three faults exist

A sensor turns temperature into an electrical signal, and electronics turn that signal into a number. Each step can go wrong.

- **Noise** can come from the random motion of charges in wires, electrical interference from nearby motors, or a shaky connection.
- **Bias** has a clear example in a resistance thermometer, whose metal tip has more resistance when hotter. A common type gains about 0.385 Ω per °C. Its connecting wires have resistance too. If the electronics cannot separate the two, 0.77 Ω of wire looks like $0.77 / 0.385 = 2$ °C of extra heat.
- **Drift** can come from heat slowly altering the sensor's material, or from a coating building up on it.

```mermaid
flowchart LR
    T["Real oven temperature"] --> S["Sensor"]
    N["Noise: changes every reading"] --> S
    B["Bias: fixed offset"] --> S
    D["Drift: offset that wanders"] --> S
    S --> R["Reading on screen"]
    R --> C["Rule: heat if below 180"]
    C --> H["Heater on or off"]
    H --> T
```

The rule sees only the reading. Whatever the sensor adds is passed on to the heater, and from the heater into the real oven.

#### How each fault misleads the heater

| Sensor | Screen shows | Heater does | Real oven |
| --- | --- | --- | --- |
| A (noise) | Jumps between 177 and 183 | Flips on and off, chasing static | Gets jostled, though roughly 180 on average |
| B (bias) | About 180, calm | Behaves normally | About 175 the whole time |
| C (drift) | About 180, calm | Gradually heats less | 180, then 177.5 at hour 5, then 175 at hour 10 if drift continues |

A's fault is visible, and needless switching can wear out the switch. B and C are harder to catch because their screens look healthy.

A computer copy of the oven (vendors may call it a *digital twin*) does not escape this. If it is built and updated only from B's readings, it will report 180 while the oven sits at 175.

#### Misconception 1: "More decimal places mean a more accurate sensor"

> [!question] Predict  
> Sensor X reports 185.0000 °C. Sensor Y reports 181 °C. The truth is 180 °C. What do the four decimals tell you about which is closer?

> [!check]- Refute and repair  
> **Nothing.** X is 5 °C off and Y is 1 °C off in this reading.
>
> **Repair:** decimal places show how **finely** a sensor reports. Closeness to truth is learned by **comparing with a trusted reference**. A ruler marked in tiny steps still misreads every length if its zero end has been cut off.
>
> You met a similar trap with node names: a precise-looking label is not a checked measurement.

#### Misconception 2: "Averaging enough readings removes every error"

> [!question] Predict  
> You average 10,000 readings from thermometer B instead of 6. Does the average approach 180 °C?

> [!check]- Refute and repair  
> **No. It stays near 185 °C.** Averaging the rule gives:
>
> $$
> \text{average reading} = \text{truth} + b + \text{average of } d(t) + \text{average of } n
> $$
>
> The noise part shrinks toward zero as high and low readings cancel. The bias is in every reading with the same sign, so it has nothing to cancel against.
>
> Drift survives too. C's six-reading average, 181.25 °C, matches neither its first reading (180.0) nor its latest (182.5). It blends old offsets with new ones.
>
> **Repair:** averaging calms **noise**. Bias needs a comparison with a reference. Drift needs that comparison **repeated**.

### Contrasting Cases

| Case | What you observe | Diagnosis | Deciding clue |
| --- | --- | --- | --- |
| Kitchen scale with nothing on it shows 3, 3, 3 g | Same offset each time | Bias | Truth is known to be 0 |
| Same empty scale shows −2, +1, 0, −1, +2 g | Scatter around 0 | Noise | No consistent direction |
| Clock set 5 minutes fast that keeps good time | Always 5 minutes ahead | Bias | Gap stays fixed |
| Clock that gains 1 minute every day | Gap grows daily | Drift | Gap changes slowly |
| **Non-example:** oven door opens, and both the sensor and the trusted thermometer drop 20 °C | Sudden change | **Not a sensor fault** | The truth itself changed |

The non-example matters. A changing reading is not automatically a bad reading. A slow upward trend in one sensor could be drift **or** a slowly warming oven, and you need independent knowledge of the truth to tell which.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why a heater using a biased sensor can show a perfect screen while the oven is wrong. Why does averaging not help?

> [!check]- Answer & Why  
> The heater acts until the **reading** matches the dial. If reading = truth + bias, the truth settles at dial − bias, and the screen looks right. Averaging does not help because the same offset is inside every reading, so it is also inside the average.

> [!question] 2. Discrimination  
> A trusted thermometer reads 100.0 °C. Name the main fault in each, and say what a heater set to 100 would do.
>
> - **P:** 96.1, 96.0, 95.9 today, and the same next week
> - **Q:** 103, 97, 101, 99
> - **R:** 100.0 Monday, 101.0 Tuesday, 102.0 Wednesday

> [!check]- Answer & Why
>
> - **P is bias (−4 °C).** The gap is stable. The heater would push the real temperature to about **104 °C**.
> - **Q is noise.** The average is 100, with scatter on both sides. The heater would switch in response to jumps that are not real.
> - **R is drift (+1 °C per day).** The gap grows. By Wednesday the heater would hold the real temperature at about **98 °C**.

> [!question] 3. Novel transfer  
> A vendor says: "Our sensor reports six decimals and averages thousands of readings, so your line can run fully automatically with no manual checks for a year."
>
> Their data sheet says drift is up to 0.2 °C per month. Your process tolerates at most 1 °C of offset. Assume bias is zero right after a check. Evaluate the claim.

> [!check]- Answer & Why
>
> - Six decimals describe reporting fineness, not closeness to truth.
> - Averaging addresses noise, not bias or drift.
> - At the worst-case rate, one year allows $0.2 \times 12 = 2.4$ °C of drift, well beyond 1 °C.
> - The longest safe gap between checks is $1 / 0.2 = 5$ months. A shorter interval, such as 4 months, leaves some margin.
>
> Reject the "no checks for a year" claim. The control can still run automatically, but someone or something must periodically compare it with a trusted reference. Also ask under what conditions the drift figure was measured.

> [!question] 4. Spiral link to averages that steady  
> Earlier you saw that averages of many chance results become steadier. For a sensor, steadier **around what**?

> [!check]- Answer & Why  
> Around the **center of what the sensor reports**, which is truth + bias when there is no drift. A steady average can be steadily wrong. With drift, that center itself moves while you are collecting readings.

### Retention Anchors

**Primitives**

- **Noise:** random scatter between readings.
- **Bias:** constant offset.
- **Drift:** offset that slowly wanders.

**Causal edges**

- Noise → heater reacts to jumps that are not real.
- Bias → reading looks right while the oven is wrong by a fixed amount.
- Drift → oven slides slowly away while the screen still looks right.
- Trusted reference → reveals bias. Repeated reference checks → reveal drift.

**Refuted**

- ✗ More decimals means closer to the truth.
- ✗ Enough averaging removes everything wrong.
- ✗ A calm screen, or a computer model fed by it, proves the oven is right.

**Next:** averaging can calm noise, but the next unit, *Smoothing costs time*, shows what you pay for it.

## Smoothing costs time

## Smoothing costs time

### Advance Organizer

**Where you are:** Chapter 5, *What a Factory Can Know: Sensing Limits*.

**Refresher:** In *The heater that chased static*, a heater reacted to jumpy readings as if the temperature had really changed, even though much of the jumping was **noise** (random scatter), which is different from **bias** (constant offset) and **drift** (slow wandering).

**Problem solved here:** You can calm noisy readings by averaging them. This unit works out how much calmer they get, and what you pay for it. You need both numbers to judge an automation pitch that promises to "filter out the noise."

> [!question] Entry Prediction  
> A thermometer on a wafer hotplate reads 1 °C too high or 1 °C too low at random. You display the average of the last 4 readings instead of the newest one.
>
> 1. Does the typical jitter become about 0.25 °C, 0.5 °C, or stay at 1 °C?
> 2. The plate then really jumps by 8 °C. Ignoring jitter, how much of the jump does the screen show 2 readings later?
>
> Commit to both answers before opening.

> [!check]- Answer & Why
>
> 1. **0.5 °C.** Random ups and downs only partly cancel. You will count every case below.
> 2. **4 °C.** Two of the four readings being averaged are new and two are old, so the screen shows half the jump.
>
> The same old readings that help calm the jitter also hold back the news.

### Concrete-to-Abstract Model

#### A thermometer that jitters

The plate is really at 110 °C. The readings arrive as:

$$
111,\ 109,\ 111,\ 111,\ 109
$$

A **filter** is a rule that turns raw readings into a cleaned-up number. A **moving-average filter** reports the average of the most recent $N$ readings. Each time a new reading arrives, the oldest one drops out.

With $N = 4$:

| Readings averaged | Calculation | Screen shows |
| --- | --- | --- |
| 1st to 4th | (111 + 109 + 111 + 111) ÷ 4 | 110.5 °C |
| 2nd to 5th | (109 + 111 + 111 + 109) ÷ 4 | 110.0 °C |

The raw readings swung by 2 °C. The screen moved by only 0.5 °C.

#### Count every outcome

How calm is "calm"? Treat each reading's noise as $+1$ or $-1$, with equal chance, and independent of the other readings (one result tells you nothing about the next). This is a simplified model that lets us list every case.

To measure the **typical size** of the leftover noise:

1. Square each possible result, so that plus and minus cannot cancel.
2. Average those squares over all equally likely cases.
3. Take the square root to get back to °C.

**One reading:** the noise is $+1$ or $-1$. The typical size is 1.

**Two readings:** the cases are `++`, `+−`, `−+`, `−−`, with averages $+1, 0, 0, -1$. The average square is $(1+0+0+1)/4 = 0.5$, so the typical size is $\sqrt{0.5} \approx 0.71$.

**Four readings:** there are 16 equally likely cases.

| Patterns | Ways | Average noise | Square | Ways × square |
| --- | --- | --- | --- | --- |
| `++++` | 1 | +1 | 1 | 1 |
| `+++−` `++−+` `+−++` `−+++` | 4 | +0.5 | 0.25 | 1 |
| `++−−` `+−+−` `+−−+` `−++−` `−+−+` `−−++` | 6 | 0 | 0 | 0 |
| `+−−−` `−+−−` `−−+−` `−−−+` | 4 | −0.5 | 0.25 | 1 |
| `−−−−` | 1 | −1 | 1 | 1 |

The last column adds to 4. The average square is $4/16 = 0.25$, so the typical size is $\sqrt{0.25} = 0.5$.

#### The pattern: a square root

| Readings averaged | Average square | Typical noise |
| --- | --- | --- |
| 1 | 1 | 1 |
| 2 | 1/2 | about 0.71 |
| 4 | 1/4 | 0.5 |

Why does this happen? Add two noise values, $a$ and $b$, and square the total:

$$
(a+b)^2 = a^2 + b^2 + 2ab
$$

The terms $a^2$ and $b^2$ are always 1. The mixed term $ab$ is $+1$ when the two agree and $-1$ when they disagree. Independent noise does each equally often, so $ab$ **averages to zero**.

The same happens with $N$ readings. Only the $N$ squared terms survive, so the sum has an average square of $N$. Averaging divides the sum by $N$, which divides its square by $N^2$. That leaves $N/N^2 = 1/N$.

This gives the **square-root rule**: if one reading has typical noise $s$, the average of $N$ readings has typical noise

$$
\frac{s}{\sqrt{N}}
$$

The rule needs noise that is independent from reading to reading, centred on zero, and of the same typical size throughout. It works for noise of other sizes and shapes too, not only $\pm 1$.

This is the "averages that steady" idea from *Chances that multiply, averages that steady*, now with a number on how fast they steady.

#### Now the real temperature moves

Suppose the plate jumps from 110 °C to 118 °C. This is idealized, since a real plate warms gradually. We also switch the noise off to isolate one effect.

After $k$ new readings (with $k$ no larger than $N$), the filter holds $k$ new values and $N-k$ old ones:

$$
\text{screen} = 110 + 8 \times \frac{k}{N}
$$

| New readings since the jump | 4-reading average | 16-reading average |
| --- | --- | --- |
| 1 | 112 °C | 110.5 °C |
| 2 | 114 °C | 111 °C |
| 4 | 118 °C | 112 °C |
| 8 | 118 °C | 114 °C |
| 16 | 118 °C | 118 °C |

**Filter lag** is how late the filtered value reports a real change. After a sudden jump, a moving average with an even $N$ gets halfway after $N/2$ readings and all the way after $N$.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 320" role="img" aria-label="After a sudden jump, the 4-reading average reaches halfway in 2 readings and the 16-reading average in 8 readings" style="max-width:100%;height:auto;font-family:sans-serif;font-size:13px">  
<title>Filter lag after a real jump (svg_diagram)</title>  
<text x="70" y="22" fill="currentColor" font-weight="bold">Filter lag after a real jump (svg_diagram)</text>  
<line x1="70" y1="40" x2="70" y2="265" stroke="currentColor" />  
<line x1="70" y1="265" x2="620" y2="265" stroke="currentColor" />  
<line x1="70" y1="150" x2="620" y2="150" stroke="currentColor" stroke-dasharray="2 5" opacity="0.5" />  
<text x="80" y="143" fill="currentColor">halfway</text>  
<text x="62" y="54" fill="currentColor" text-anchor="end">118 °C</text>  
<text x="62" y="154" fill="currentColor" text-anchor="end">114 °C</text>  
<text x="62" y="254" fill="currentColor" text-anchor="end">110 °C</text>  
<text x="170" y="282" fill="currentColor" text-anchor="middle">0</text>  
<text x="270" y="282" fill="currentColor" text-anchor="middle">4</text>  
<text x="370" y="282" fill="currentColor" text-anchor="middle">8</text>  
<text x="570" y="282" fill="currentColor" text-anchor="middle">16</text>  
<text x="345" y="305" fill="currentColor" text-anchor="middle">Readings after the jump</text>  
<polyline points="70,250 170,250 170,50 620,50" fill="none" stroke="currentColor" stroke-width="7" opacity="0.25" />  
<polyline points="70,250 170,250 270,50 620,50" fill="none" stroke="`#2f7de1`" stroke-width="2.5" />  
<polyline points="70,250 170,250 570,50 620,50" fill="none" stroke="`#d9730d`" stroke-width="2.5" stroke-dasharray="8 4" />  
<circle cx="220" cy="150" r="5" fill="`#2f7de1`" />  
<circle cx="370" cy="150" r="5" fill="`#d9730d`" />  
<text x="228" y="166" fill="currentColor">2 readings</text>  
<text x="378" y="166" fill="currentColor">8 readings</text>  
<line x1="430" y1="190" x2="460" y2="190" stroke="currentColor" stroke-width="7" opacity="0.25" />  
<text x="468" y="194" fill="currentColor">Real temperature</text>  
<line x1="430" y1="212" x2="460" y2="212" stroke="`#2f7de1`" stroke-width="2.5" />  
<text x="468" y="216" fill="currentColor">4-reading average</text>  
<line x1="430" y1="234" x2="460" y2="234" stroke="`#d9730d`" stroke-width="2.5" stroke-dasharray="8 4" />  
<text x="468" y="238" fill="currentColor">16-reading average</text>  
</svg>

**A steady climb** shows the lag too. If readings rise 1, 2, 3, 4, 5, their average is 3, which was the true value 2 readings ago. In general, the average sits at the middle of its window, $(N-1)/2$ readings in the past. So on a steady climb:

$$
\text{shortfall} = \frac{N-1}{2} \times \text{rise per reading}
$$

#### The invariant

```mermaid
flowchart LR
    R["Newest reading enters"] --> W["Window holds last N readings"]
    W --> D["Oldest reading leaves"]
    W --> A["Add them, divide by N"]
    A --> S["Smoothed value"]
    N["Make N larger"] --> Q["Less random noise: s ÷ √N"]
    N --> L["More delay: halfway at N ÷ 2"]
```

One setting, $N$, controls both effects. **Four times the window halves the noise but makes the delay after a jump four times as long.**

### Worked -> Faded Practice + Misconception Repair

#### Worked example: is there a window that works?

A hotplate sensor has typical noise of 1.2 °C. The brief asks for:

- typical noise on screen of at most 0.3 °C, and
- a sudden real change shown at least halfway within 5 readings.

**Step 1: Find the smallest window the noise limit allows.** A longer window always reduces independent noise, so this limit sets a minimum.

$$
\frac{1.2}{\sqrt{N}} \le 0.3 \;\Rightarrow\; \sqrt{N} \ge 4 \;\Rightarrow\; N \ge 16
$$

**Step 2: Find the largest window the delay limit allows.** A longer window always adds delay, so this limit sets a maximum.

$$
\frac{N}{2} \le 5 \;\Rightarrow\; N \le 10
$$

**Step 3: Compare.** No number is both at least 16 and at most 10. Changing $N$ cannot meet this brief, so something else has to change.

**Step 4: Find the flip point for the sensor.** Use the longest window the delay allows, $N = 10$, and ask how noisy the sensor may be:

$$
s \le 0.3 \times \sqrt{10} \approx 0.95\ \text{°C}
$$

A sensor with noise of about 0.94 °C or less would make the brief achievable. The other option is to renegotiate one of the two requirements.

#### Faded example: your turn

> [!question] Complete steps 2 to 4  
> A gas pressure gauge has typical independent noise of 6 units. You need at most 1.5 units on screen, and a sudden change shown halfway within 10 readings.
>
> - **Step 1 (done for you):** $6/\sqrt{N} \le 1.5$, so $N \ge 16$.
> - **Step 2:** What is the largest $N$ the delay limit allows?
> - **Step 3:** Which $N$ would you choose, and why?
> - **Step 4:** With that $N$, pressure climbs steadily by 0.5 units per reading. How far below the true value is the screen, ignoring noise, once the window is full of climbing readings?

> [!check]- Answer & Why
>
> - **Step 2:** $N/2 \le 10$, so $N \le 20$.
> - **Step 3:** $N = 16$. Any window from 16 to 20 passes, but 16 meets the noise limit with the least delay. Choose more only if you want spare noise margin.
> - **Step 4:** $(16-1)/2 \times 0.5 = 3.75$ units low. The average describes the middle of its window, which is 7.5 readings old. This shortfall is larger than the 1.5 units of noise you were working to achieve, so a brief that only limits delay after jumps has missed something.

#### Repair: "Four times the readings means a quarter of the noise"

It means **half**. Look at the 16 cases again. All four noise values still point up in 1 case out of 16, because independent chances multiply: $(1/2)^4 = 1/16$. Many other cases cancel only partly. To reach a quarter of the noise you need $4^2 = 16$ readings.

You met a similar price in *Sharper has a price: focus and randomness*. Exposing resist with four times as many photons halves the relative random variation in the photon count, but takes about four times the exposure time at the same light power.

#### Repair: "More filtering is always better"

Set $N = 100$ on the hotplate with $\pm 1$ °C noise. Typical noise falls to 0.1 °C. But 10 readings after the 8 °C jump, the screen shows only

$$
110 + 8 \times \frac{10}{100} = 110.8\ \text{°C}
$$

The plate is at 118 °C. The screen is 7.2 °C low, far worse than the 1 °C jitter you set out to remove. A smooth line can be badly out of date.

Averaging also has limits that a longer window does not solve:

- **Bias passes straight through.** A sensor that always reads 2 °C high still averages 2 °C high.
- **Drift largely passes through.** A slow wander is nearly the same across a short window, and a very long window only reports it late.
- **Shared noise cancels poorly.** If neighbouring readings get the same random push, the mixed terms no longer average to zero. If all four share one push, averaging four does nothing.

Software built on those readings, including a "digital twin" (a computer model of the machine), cannot reveal a constant offset from the offset readings alone. That takes a comparison with a trusted reference.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In your own words: why does averaging 4 readings halve the noise instead of quartering it, and why does the same average report a real jump late?

> [!check]- Answer & Why  
> **Noise:** independent ups and downs cancel only partly. When the sum of 4 noise values is squared, the mixed pairs average to zero, leaving an average square of 4. Dividing the sum by 4 divides that square by 16, giving $1/4$. The square root is $1/2$.
>
> **Lag:** the window still contains readings taken before the jump. Until they leave, they pull the average toward the old value.
>
> A complete answer names partial cancellation for the first and old readings in the window for the second.

> [!question] 2. Judge a pitch  
> A vendor says: "We average the last 400 readings from your etch chamber's temperature sensor. That cuts noise 400 times, so you catch faults instantly."
>
> The sensor has 2 °C typical independent noise and reads 1 °C high. It gives one reading each second. A fault raises the real temperature suddenly by 10 °C.
>
> Evaluate the claim. What does the screen show 30 seconds after the fault, ignoring noise? What window would you try if 0.5 °C of noise is acceptable?

> [!check]- Answer & Why
>
> - **Noise:** it falls by $\sqrt{400} = 20$ times, to 0.1 °C, not by 400 times.
> - **Bias:** the screen still reads 1 °C high.
> - **Delay:** halfway takes 200 readings, or 200 seconds. The full jump takes 400 seconds. "Instantly" is false.
> - **At 30 seconds:** the screen has risen by only $10 \times 30/400 = 0.75$ °C. Including bias, it reads 1.75 °C above the old true temperature, while the chamber is 10 °C above it. The screen is 8.25 °C low.
> - **Better setting:** $N = (2/0.5)^2 = 16$. It gets halfway in 8 seconds and all the way in 16. Correct the 1 °C bias separately, by checking against a trusted reference.
>
> Whether 8 seconds is fast enough depends on how quickly the fault damages wafers. The pitch does not say, so that is the missing assumption to ask about.

### Retention Anchors

**Core primitives**

- **Moving-average filter:** the average of the latest $N$ readings.
- **Square-root rule:** typical independent noise becomes $s/\sqrt{N}$.
- **Filter lag:** old readings make real changes show up late.

**Causal edges**

- Larger $N$ → more partial cancellation → less noise, with diminishing returns.
- Larger $N$ → older readings stay longer → more delay.
- After a sudden jump: halfway at $N/2$ readings (even $N$), complete at $N$.
- On a steady climb: the screen trails by $(N-1)/2$ readings.

**Boundary conditions**

- The square-root rule assumes independent noise, centred on zero, with a steady typical size, while the true value holds still.
- Averaging does not remove bias, and it is a poor cure for drift.
- Choose $N$ from both limits: enough to calm the noise, short enough to report changes in time. If no $N$ does both, change the sensor or the requirements.

## Blind spots between samples

## Blind spots between samples

### Advance Organizer

In old films, a wagon wheel sometimes seems to turn slowly backwards while the wagon rolls forwards. The camera only looks 24 times per second, and your brain joins the snapshots into the wrong motion. A factory computer reading a sensor can be fooled the same way.

**What you already have:**

- *Waves that add and cancel:* a wave's **phase** is where it is within its cycle, and waves a whole cycle apart are in the same position.
- *The heater that chased static:* readings carry noise, bias and drift, and a moving average reduces noise at the price of lag.

**What this unit solves:** even a sensor with no noise, bias or drift can mislead, because it looks only at certain moments and takes time to notice change.

Two terms first. **Frequency** is the number of cycles per second, measured in hertz (Hz). **Sampling rate** is the number of readings taken per second. A sampling rate of 10 per second means one reading every 0.1 s, and that gap is the **sample interval**.

> [!question] Entry Prediction  
> A vacuum pump beside a chip-making tool shakes at 9 Hz. A logger reads its position 10 times per second. What will the plot of readings show?
>
> (A) A fast 9 Hz shake, a bit jagged. (B) A smooth swing about once per second. (C) Random scatter.

> [!check]- Answer & Why  
> **(B).** Between two readings, the pump completes 0.9 of a cycle. That leaves it in the same position as if it had moved 0.1 of a cycle *backwards*. The logger cannot tell these apart, so it records a slow backward creep that completes one cycle per second.

---

### Concrete-to-Abstract Model

#### Step 1: Mark the sample points

The pump swings between +1 and −1 (in whatever distance unit the sensor reports). The first reading lands as it passes the middle, heading upward.

To find each reading, count the cycles completed ($9 \times t$), drop the whole cycles, and take the sine of what is left (one cycle = 360°).

| Time $t$ (s) | Cycles completed | Leftover fraction | Reading |
| --- | --- | --- | --- |
| 0.0 | 0.0 | 0.0 | 0.00 |
| 0.1 | 0.9 | 0.9 | −0.59 |
| 0.2 | 1.8 | 0.8 | −0.95 |
| 0.3 | 2.7 | 0.7 | −0.95 |
| 0.4 | 3.6 | 0.6 | −0.59 |
| 0.5 | 4.5 | 0.5 | 0.00 |

From 0.6 s to 1.0 s the same values return with positive signs, ending at zero.

#### Step 2: Join the dots

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 290" role="img">  
<title>A 9 Hz wave sampled 10 times per second looks like a 1 Hz wave (svg_diagram)</title>  
<line x1="60" y1="130" x2="660" y2="130" stroke="`#888888`" stroke-width="1" />  
<path d="M60 130 C74.2 23.3 79.1 23.3 93.3 130 S112.5 236.7 126.7 130 S145.8 23.3 160 130 S179.1 236.7 193.3 130 S212.5 23.3 226.7 130 S245.8 236.7 260 130 S279.1 23.3 293.3 130 S312.5 236.7 326.7 130 S345.8 23.3 360 130 S379.1 236.7 393.3 130 S412.5 23.3 426.7 130 S445.8 236.7 460 130 S479.1 23.3 493.3 130 S512.5 236.7 526.7 130 S545.8 23.3 560 130 S579.1 236.7 593.3 130 S612.5 23.3 626.7 130 S645.8 236.7 660 130" fill="none" stroke="`#888888`" stroke-width="1.5" />  
<path d="M60 130 C187.3 236.7 232.7 236.7 360 130 S532.7 23.3 660 130" fill="none" stroke="`#e8590c`" stroke-width="3" stroke-dasharray="8 6" />  
<g fill="`#1c7ed6`">  
<circle cx="60" cy="130" r="6" /><circle cx="120" cy="177" r="6" /><circle cx="180" cy="206" r="6" /><circle cx="240" cy="206" r="6" /><circle cx="300" cy="177" r="6" /><circle cx="360" cy="130" r="6" /><circle cx="420" cy="83" r="6" /><circle cx="480" cy="54" r="6" /><circle cx="540" cy="54" r="6" /><circle cx="600" cy="83" r="6" /><circle cx="660" cy="130" r="6" />  
</g>  
<g fill="`#888888`" font-size="14" font-family="sans-serif">  
<text x="60" y="255" text-anchor="middle">0 s</text>  
<text x="360" y="255" text-anchor="middle">0.5 s</text>  
<text x="660" y="255" text-anchor="middle">1.0 s</text>  
<text x="60" y="280">Grey: real 9 Hz shake</text>  
<text x="280" y="280" fill="`#1c7ed6`">Dots: readings</text>  
<text x="450" y="280" fill="`#e8590c`">Dashed: false 1 Hz wave</text>  
</g>  
</svg>

Every dot lies on **both** curves. The logger receives only the dots.

#### Step 3: The rule

This is **aliasing**: a fast pattern appearing as a false slower one because it was sampled too rarely. It happens because whole cycles between readings leave no trace.

For a steady wave of true frequency $f$, read at a steady sampling rate $f_s$:

$$
f_{\text{seen}} = |f - k f_s|
$$

Here $k$ is the whole number that makes the result smallest. In words, find the distance from the true frequency to the nearest multiple of the sampling rate. For the pump, $|9 - 1 \times 10| = 1$ Hz.

To see a wave's true frequency, you need $f_s$ **greater than** $2f$, which means more than two readings per cycle.

---

### Sensors also take time to notice

Put a cold kitchen thermometer into hot water. The number climbs for several seconds before settling, although the water was hot the whole time.

**Sensor response time** is how long the output takes to catch up after the real value changes. In this unit it means the time to cover 90% of a sudden jump.

Suppose the real temperature jumps from 20 °C to 80 °C and the response time is 8 s. For a typical smoothly settling sensor:

- After 8 s, 10% of the 60 °C gap remains, so it reads 74 °C.
- After 16 s, 10% of *that* remains, so it reads 79.4 °C.

Datasheets do not all use 90%. Some quote the time to cover about 63%, which gives a smaller and better-looking number. Check the metric before comparing two sensors.

A slow sensor also shrinks fast swings, because the real value reverses before the output catches up. A calm-looking trace is therefore no proof of a calm machine.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: how old is the news?

A bath of hot chemical etches wafers. Its temperature suddenly jumps. How long before the computer can act?

- Sensor response time: 8 s
- Sample interval: 2 s
- Moving average: 5 readings
- Computing and sending: 0.5 s

```mermaid
flowchart TD
    A["Real temperature jumps"] -->|"sensor response time"| B["Sensor output has covered 90%"]
    B -->|"wait for next sample: up to 1 interval"| C["First up-to-date sample"]
    C -->|"N - 1 more intervals"| D["All N samples in the average are up to date"]
    D -->|"computing and sending"| E["Earliest moment anything can act"]
```

| Stage | Why it costs time | Worst case |
| --- | --- | --- |
| Sensor | Output must catch up | 8 s |
| Next sample | The change may just miss a reading | 2 s |
| Filter | 4 more readings must replace old values | $4 \times 2 = 8$ s |
| Computer | Processing and sending | 0.5 s |
| **Total** |  | **18.5 s** |

This is a cautious worst case for seeing at least 90% of the jump. A partial change shows up earlier.

If the hotter bath removes an extra 0.2 nm of material each second, then $18.5 \times 0.2 = 3.7$ nm of extra material is gone before any response can begin.

**Which fix helps?** Sampling every 0.1 s gives $8 + 0.1 + 0.4 + 0.5 = 9.0$ s. Sampling 100 times faster still gives about 8.5 s. After the first improvement, the sensor is the binding constraint.

#### Faded step 1: reading age

> [!question] Complete the budget  
> A gas pressure sensor has response time 0.2 s, sample interval 0.5 s, a 4-reading average and 0.1 s of computing.
>
> Total = 0.2 + ____ + ____ + 0.1 = ____ s
>
> Which saves more time: a sensor with response time 0.02 s, or a sample interval of 0.05 s?

> [!check]- Answer & Why  
> Total $= 0.2 + 0.5 + (3 \times 0.5) + 0.1 = 2.3$ s.
>
> - **Faster sensor:** $0.02 + 0.5 + 1.5 + 0.1 = 2.12$ s, saving 0.18 s.
> - **Faster sampling:** $0.2 + 0.05 + 0.15 + 0.1 = 0.50$ s, saving 1.8 s.
>
> Faster sampling wins because the interval is paid four times here: once waiting and three more times filling the average. Find the largest term before buying hardware.

#### Faded step 2: the false pattern

> [!question] Predict the trace  
> A fan shakes at 23 Hz and is read 10 times per second. Nearest multiple of 10 = ____, so the logger shows ____ Hz.

> [!check]- Answer & Why  
> The nearest multiple is 20, so the logger shows $|23 - 20| = 3$ Hz. Between readings the fan completes 2.3 cycles. The 2 whole cycles leave no trace, and only the extra 0.3 is visible.

#### Repair: "One reading per cycle is enough"

Read a 10 Hz shake 10 times per second. Every reading lands at the **same phase**, so you get the same number every time. A violently shaking machine plots as a flat line.

Exactly two readings per cycle can also fail: if both land at the middle crossings, every reading is zero. More than two is the bare minimum for frequency. To see the shape and peak size well, engineers commonly use several times that.

Averaging afterwards does not rescue you. The false 1 Hz readings are identical to readings from a real 1 Hz motion. A useful test is to **change the sampling rate**. At 12 readings per second, the 9 Hz pump appears at 3 Hz, while a real 1 Hz motion would stay at 1 Hz.

#### Repair: "The sensor shows what is happening now"

The screen shows what the sensor had registered at its last reading, after any filtering and sending. That number then sits unchanged, growing older, until the next one arrives. Read every value as a report about the past.

---

### Exit Check (Production & Transfer)

> [!question] 1. The mystery wobble  
> A vendor's system reads motor vibration 100 times per second and reports "a slow 4 Hz wobble, found by our AI." The motor is known to vibrate at 196 Hz.
>
> Explain what is probably happening, why analysing the saved readings cannot settle it, and what test you would run.

> [!check]- Answer & Why  
> The nearest multiple of 100 to 196 is 200, so 196 Hz appears as 4 Hz. The motor completes 1.96 cycles between readings, which looks like a small 0.04-cycle step backwards.
>
> The saved readings match those of a 4 Hz motion with the matching phase, so software has no information to separate them.
>
> Change the rate to 90 per second. A 196 Hz shake would then appear at $|196 - 180| = 16$ Hz, while a real 4 Hz wobble would remain at 4 Hz. To capture 196 Hz properly, sample above 392 per second, preferably several times higher, with a sensor fast enough to follow it.

> [!question] 2. The instant-reaction pitch  
> "We read coolant temperature every 10 ms, so our automation reacts within 10 ms." The sensor's response time is 3 s, the system averages 20 readings, and computing takes 50 ms. Evaluate the claim and name the upgrade that matters.

> [!check]- Answer & Why  
> Worst case: $3 + 0.01 + (19 \times 0.01) + 0.05 = 3.25$ s, which is 325 times the claimed 10 ms. The claim treats the sample interval as the whole delay.
>
> The sensor dominates, so a faster-responding sensor is the upgrade that matters. At 0.5 s response time, the total falls to 0.75 s. Faster sampling or computing could remove at most 0.25 s from the original system.

---

### Retention Anchors

**Core primitives**

- **Sampling rate:** readings per second.
- **Aliasing:** a fast pattern disguised as a slow one.
- **Sensor response time:** how long the output takes to catch up with a change.

**Causal edges**

- Too few readings → whole cycles vanish between them → a false slow pattern or a flat line.
- Response time + sample wait + filter filling + computing → the age of information before action.
- Faster sampling shortens only the parts that depend on the sample interval.

**Boundary conditions**

- The aliasing formula assumes a steady wave and evenly spaced readings. A real signal can mix several frequencies, and each can alias separately.
- To stop a fast shake from disguising itself, either sample fast enough or smooth the electrical signal **before** it is sampled. Smoothing removes the fast detail rather than revealing it.
- A computer model of a machine (often sold as a "digital twin") fed with aliased readings inherits the false pattern. More automation acting on old readings is still acting on the past.

## Measuring what you cannot watch: fab metrology

## Measuring what you cannot watch: fab metrology

### Advance Organizer

A film-laying tool starts putting down layers that are too thin. No light flashes, and the wafers look normal. The tool keeps running, and every wafer it touches from that moment may lose dies.

You already have three pieces of this problem:

- **Printing a chip layer by layer:** a chip is built by repeating pattern, etch and deposit steps, so an early mistake gets buried under later layers.
- **Blind spots between samples:** whatever happens between two samples can be missed, or can appear as a false pattern.
- **The yield ramp:** yield climbs as problems are found and fixed, so slow finding means slow climbing.

This unit hangs on three questions to ask of any "we monitor everything" claim:

| Question | What it exposes |
| --- | --- |
| **What was actually looked at?** | how small the sample is |
| **When was the answer known?** | how many wafers ran in the meantime |
| **Measured, or inferred?** | whether anyone looked at all |

> [!question] Entry Prediction  
> A film tool processes 60 wafers per hour. Every 25th wafer is measured, and the result arrives 30 minutes after that wafer leaves the tool. A fault starts just after a measured wafer. **How many wafers can go bad before anyone can know?** Commit to a number.

> [!check]- Answer & Why  
> **55 wafers.** The next measured wafer is 25 wafers later. While its result is pending, the tool runs another $60 \times 0.5 = 30$ wafers. If you answered 25, you counted the gap between samples but not the wait for the answer.

### Chunked Structure & Dual Coding

#### 1. Measurement between process steps

**Metrology** means measurement. **Measurement between process steps** (also called *in-line* measurement) means checking a wafer after one step and before later steps cover the result.

| Question asked | What is checked | Why it matters |
| --- | --- | --- |
| Is the printed line the right width? | Line width | affects switching and leakage |
| Do the layers line up? | Overlay | misalignment can break connections |
| Is the film the right thickness? | Film thickness | affects resistance and capacitance |
| Is something there that should not be? | **Inspection** for particles, breaks, unwanted bridges | killer defects cut yield |

The first three rows measure *a size or position*. The last one searches for *flaws*.

#### 2. Sampled inspection

**Sampled inspection** means checking only some wafers, and often only some places on them, then treating those as stand-ins for the rest.

Wafers travel in groups of 25, called *lots*. Here is an illustrative sampling plan for 100 wafers (real plans vary by step):

| Filter | Kept |
| --- | --- |
| Lots checked | 1 of 4 |
| Wafers checked in that lot | 3 of 25 |
| Spots measured per checked wafer | 13 |

Only $\frac14 \times \frac{3}{25} = 3\%$ of wafers are measured. If a wafer holds 600 dies and each spot is on a different die, size measurements touch at most

$$
0.03 \times \frac{13}{600} = 0.00065 = 0.065\% \text{ of dies}
$$

Within each touched die, only a few of its billions of features are measured.

**So "fabs measure every feature on every chip as it is made" is false.** Inspection tools can scan much more of a wafer's surface than size measurements cover, but usually only on sampled wafers, and very small or buried flaws can slip through.

**Why not measure everything?** Measurement takes time. If a process step handles 120 wafers per hour and one measuring tool handles 30, checking every wafer takes 4 measuring tools for that one check. A chip goes through hundreds of processing steps. Skipping the extra tools lets wafers pile up, making measurement the bottleneck.

**The spatial blind spot:** recall that defects can cluster. A cluster that falls between the 13 spots leaves those readings looking normal.

#### 3. Counting the damage

The picture shows a small case: every 5th wafer is measured, and 4 more wafers run while the result is pending.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 190" role="img" aria-label="(svg_diagram) Timeline of 16 wafers showing 9 bad wafers before a sampled check stops the tool" width="100%">  
<title>(svg_diagram) Bad wafers before a sampled check is noticed</title>  
<rect width="720" height="190" fill="`#ffffff`" />  
<g stroke="`#666666`" stroke-width="1.5" fill="`#e8e8e8`">  
<circle cx="42" cy="90" r="17" /><circle cx="84" cy="90" r="17" /><circle cx="126" cy="90" r="17" /><circle cx="168" cy="90" r="17" />  
<circle cx="210" cy="90" r="17" stroke="`#000000`" stroke-width="3.5" />  
</g>  
<g stroke="`#a23b00`" stroke-width="1.5" fill="`#f4b183`">  
<circle cx="252" cy="90" r="17" /><circle cx="294" cy="90" r="17" /><circle cx="336" cy="90" r="17" /><circle cx="378" cy="90" r="17" />  
<circle cx="420" cy="90" r="17" stroke="`#000000`" stroke-width="3.5" />  
<circle cx="462" cy="90" r="17" /><circle cx="504" cy="90" r="17" /><circle cx="546" cy="90" r="17" /><circle cx="588" cy="90" r="17" />  
</g>  
<g stroke="`#999999`" stroke-width="1.5" stroke-dasharray="4 3" fill="`#ffffff`">  
<circle cx="630" cy="90" r="17" /><circle cx="672" cy="90" r="17" />  
</g>  
<g font-family="sans-serif" font-size="12" text-anchor="middle" fill="`#111111`">  
<text x="42" y="94">1</text><text x="84" y="94">2</text><text x="126" y="94">3</text><text x="168" y="94">4</text><text x="210" y="94">5</text><text x="252" y="94">6</text><text x="294" y="94">7</text><text x="336" y="94">8</text><text x="378" y="94">9</text><text x="420" y="94">10</text><text x="462" y="94">11</text><text x="504" y="94">12</text><text x="546" y="94">13</text><text x="588" y="94">14</text><text x="630" y="94">15</text><text x="672" y="94">16</text>  
<text x="210" y="64">measured</text><text x="420" y="64">measured</text>  
<text x="252" y="30">fault starts</text><text x="588" y="30">result in: tool stops</text>  
<text x="336" y="140">until next sample: N = 5</text>  
<text x="525" y="140">waiting for result: 4</text>  
<text x="420" y="177" font-size="14" font-weight="bold">9 bad wafers</text>  
</g>  
<g stroke="`#111111`" stroke-width="1.5" fill="none">  
<path d="M252 36 V71 M248 65 L252 72 L256 65" />  
<path d="M588 36 V71 M584 65 L588 72 L592 65" />  
<path d="M235 115 v8 h202 v-8" />  
<path d="M445 115 v8 h160 v-8" />  
<path d="M235 150 v8 h370 v-8" />  
</g>  
</svg>

*Orange = bad. Thick ring = measured. Dashed = not yet run.*

Now in symbols. Let $N$ be the sampling interval (one wafer in every $N$), $r$ the wafers processed per hour, and $t$ the hours from a sampled wafer leaving the tool to its result.

$$
\text{Worst case} = N + rt \qquad\qquad \text{Average} = \frac{N+1}{2} + rt
$$

The average is lower because a fault can start anywhere in the gap. The wait for the next sample is then anywhere from 1 to $N$ wafers.

**These formulas assume** that the fault starts suddenly and stays, hits every wafer, shows clearly on the first sampled wafer, and that the tool stops as soon as the result arrives. If noise hides a small change and you need $k$ samples to be sure, add $(k-1) \times N$ more wafers. This is filter lag again.

**Worked example (the entry question)**

| Step | Calculation | Why |
| --- | --- | --- |
| 1. Wafers run during the wait | $60 \times 0.5 = 30$ | the tool does not pause for the answer |
| 2. Worst case | $25 + 30 = 55$ | fault starts just after a sample |
| 3. Average | $13 + 30 = 43$ | fault start point varies |
| 4. Try $N = 13$ | $7 + 30 = 37$ | twice the measuring saves 6 wafers |
| 5. Or halve the delay instead | $13 + 15 = 28$ | a faster answer saves 15 wafers |

Here the delay is the bigger term, so attacking it pays more. That can flip when $N$ is large and results are quick.

> [!question] Faded example: you finish it  
> An etch tool runs 40 wafers per hour. $N = 10$, and results take 1.5 hours.
>
> 1. Wafers run during the wait = ___
> 2. Worst case = ___
> 3. Average = ___
> 4. Which saves more on average: measuring every 5th wafer, or cutting the delay to 1 hour?

> [!check]- Answer & Why
>
> 1. $40 \times 1.5 = 60$
> 2. $10 + 60 = 70$
> 3. $5.5 + 60 = 65.5$
> 4. Every 5th wafer gives $3 + 60 = 63$, saving 2.5. A 1-hour delay gives $5.5 + 40 = 45.5$, saving 20. **Cut the delay.** The waiting term was 60 of the 65.5 wafers.

**When the count breaks completely.** Many tools have two or more *chambers* (separate work areas doing the same job). Suppose wafers alternate A, B, A, B and you measure every 4th wafer. Wafers 4, 8, 12 are **all from chamber B**. A fault in chamber A is never sampled.

This is aliasing's cousin: a regular sampling rhythm locks onto a regular process rhythm. Measuring every 5th wafer alternates between chambers (5 is A, 10 is B), as does deliberately sampling each chamber.

#### 4. Inferred (virtual) measurement

While processing, a tool records its own signals, such as run time, pressure, temperature and electrical power. **Inferred measurement** (often called *virtual metrology*) turns those signals into an *estimate* of the wafer's result, using a rule learned from earlier wafers that were also really measured.

```mermaid
flowchart LR
    S["Process step"] --> W["Finished wafer"]
    S -. "tool signals, every wafer" .-> V["Inferred value: an estimate"]
    W -->|"few wafers"| M["Instrument measures wafer"]
    W -->|"most wafers"| U["Moves on unmeasured"]
    M -. "past readings teach the rule, new ones check it" .-> V
```

The attraction is real: an estimate for every wafer, almost immediately. Here is how it can fail.

The learned rule says film grows at 2.0 nm per second.

| Case | What happens in the chamber | Inferred | Actual |
| --- | --- | --- | --- |
| Normal | 50 s at 2.0 nm/s | 100 nm | 100 nm |
| Timer runs short, and is logged | 45 s at 2.0 nm/s | 90 nm ✅ | 90 nm |
| Growth slows, with no recorded signal changing | 50 s at 1.8 nm/s | **100 nm ❌** | 90 nm |

In the third case the estimate is calmly wrong on every wafer. Only a real measurement can reveal it.

**Distrust an inferred value when:**

1. **The cause would not show in the signals.**
2. **Conditions have changed** since the rule was learned: a replaced part, new material, a new product, or signal values never seen before.
3. **An input sensor may be biased, drifting or noisy.**
4. **No recent real measurement** from that chamber has agreed with it.

Passing all four makes the estimate more believable. It still remains an estimate.

### Discriminative Contrast

| Confusable pair | First | Second | Test to tell them apart |
| --- | --- | --- | --- |
| **Measured vs. inferred** | an instrument examines this wafer | a rule estimates it from tool signals | Did anything look at the wafer? |
| **In-line check vs. final electrical test** | some wafers, soon after a step | usually every die, often weeks or months later | Can it stop the tool early? |
| **Sample more often vs. answer sooner** | shrinks $N$ | shrinks $t$ | Which term is larger? |
| **100% estimated vs. 100% measured** | every wafer gets a number | every wafer gets looked at | Where did the number come from? |

Testing every die at the end tells you *which dies work*. It does not show every feature's size, and it may come far too late to save the wafers that followed.

### Exit Check (Retrieval & Discrimination)

> [!question] 1. Count the exposure  
> A tool runs 90 wafers per hour, every 20th wafer is measured, and results take 20 minutes. Give the worst and average number of bad wafers. State one assumption that could make the real number higher.

> [!check]- Answer & Why  
> Wait: $90 \times \frac{20}{60} = 30$ wafers. Worst: $20 + 30 = 50$. Average: $10.5 + 30 = 40.5$.  
> The number is higher if noise means several samples are needed, if the fault is in a chamber the sample rarely or never visits, if it sits between measured spots, or if the tool is not stopped promptly.

> [!question] 2. Find the blind spot  
> Three chambers take wafers in the order A, B, C, A, B, C. The fab measures every 6th wafer. Chamber B develops a fault. What happens, and would every 4th wafer be better?

> [!check]- Answer & Why  
> Every 6th wafer (6, 12, 18) is always from chamber C, so **B's fault is never seen** by this check. Every 4th wafer gives 4 (A), 8 (B), 12 (C), so all chambers are visited. B is then sampled once every 12 wafers. Measuring less often can be worse or better depending on *which* wafers get picked.

> [!question] 3. Judge the pitch  
> "Our virtual metrology covers 100% of wafers, so you can retire your thickness-measuring tools." What is wrong, and what would you propose?

> [!check]- Answer & Why  
> "Covers 100%" means every wafer gets an **estimate**, not a measurement. Without real measurements, nothing shows when the learned rule stops matching the chamber, and causes missing from the signals pass unnoticed. Propose keeping sampled measurement, possibly at a reduced rate once evidence supports it, with extra checks after maintenance or material changes. Ask for volume-production evidence: how large the errors were, on which tools, over how long, and through which changes.

> [!question] 4. Why not wait for final test?  
> A tool runs 60 wafers per hour. A persistent fault is first revealed by electrical test 6 weeks after it starts, with the tool running continuously. How many wafers are exposed?

> [!check]- Answer & Why  
> $6 \times 7 \times 24 = 1{,}008$ hours, and $1{,}008 \times 60 = 60{,}480$ wafers. Compare that with tens of wafers for the in-line examples above. Early measurement buys time to act, and faster learning on the yield ramp.

### Retention Anchors

- **Sampled means most wafers are never measured.** Spots on a wafer are a sample too.
- **Exposure = gap + wait:** worst case $N + rt$, under stated assumptions.
- **A regular sample can lock onto a regular fault.** Check which chamber each sample comes from.
- **Inferred ≠ measured.** A rule cannot report a change that leaves no trace in its inputs.
- **Three questions:** What was looked at? When was it known? Measured or inferred?

Next comes a harder problem: what happens **when a sensor lies**.

## When a sensor lies

## When a sensor lies

### Advance Organizer

This chapter asks what a factory can actually know about its own process. So far the problem has been **one** sensor:

- *The heater that chased static:* a controller that trusts a noisy reading moves the heater for no real reason.
- *Smoothing costs time:* averaging recent readings calms the noise, but the result lags behind reality.

Smoothing cannot fix a sensor that is consistently wrong. The obvious next move is to buy more sensors. This unit shows what that buys you, and the case where it buys nothing.

**The setting.** A chip factory (a "fab") bakes wafers coated with light-sensitive resist on a hot plate. The recipe calls for 110 °C. The temperature is read by **thermocouples**, which are pairs of different metal wires whose joint produces a small voltage that changes with temperature. A controller adds heat when the reading is low and cuts heat when it is high.

> [!question] Entry Prediction  
> The plate has two identical thermocouples, A and B. The controller holds their **average** at 110 °C. Sensor B slowly drifts until it reads 6 °C higher than the truth. Sensor A is still correct. Ignore noise.
>
> 1. What is the plate's true temperature?
> 2. From the two readings alone, can you tell which sensor is wrong?

> [!check]- Answer & Why
>
> 1. **107 °C.** If the true temperature is $T$, A reads $T$ and B reads $T+6$. Their average is $T+3$. The controller forces $T+3=110$, so $T=107$. Half of B's drift reaches the plate.
> 2. **No.** The screen shows A at 107 and B at 113. "A is right and B reads high" fits these numbers. "B is right and A reads low" fits them equally well.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The concrete scene

**Redundancy** means using more than one sensor to measure the *same* quantity, so that one failure does not decide the outcome.

With three sensors you can **vote**. For number readings, the usual vote is the **median**: sort the three and take the middle one. A single wild reading lands at one end and is ignored.

#### Step 2: The same plate under five conditions

In each row the controller holds its chosen number at 110 °C. A "drift" means reading 6 °C high.

| Setup | Readings when true temperature is $T$ | Controller uses | Plate settles at | What you can see |
| --- | --- | --- | --- | --- |
| One sensor, drifted | $T+6$ | $T+6$ | **104** | Nothing |
| Two, one drifted, averaged | $T$, $T+6$ | $T+3$ | **107** | A 6 °C gap, culprit unknown |
| Three, one drifted, median | $T$, $T$, $T+6$ | $T$ | **110** | One stands apart |
| Three, two drifted alike, median | $T$, $T+6$, $T+6$ | $T+6$ | **104** | The *good* one looks faulty |
| Three, all shifted together | $T+6$, $T+6$, $T+6$ | $T+6$ | **104** | Nothing: perfect agreement |

The last row is a **common-cause failure**: one underlying problem that makes several supposedly separate parts fail together.

Here is a realistic way it happens. A thermocouple's voltage reflects the *difference* in temperature between its hot tip and its far end. The readout box therefore measures the temperature of its own connection terminals and adds it to each result. If all three thermocouples plug into one box, and that box measures its terminals 6 °C too high, all three readings rise by about 6 °C at once.

```mermaid
flowchart LR
    P["Hot plate: true temperature"] --> A["Thermocouple A"]
    P --> B["Thermocouple B"]
    P --> C["Thermocouple C"]
    F["Own fault: one probe drifts"] -.-> C
    A --> R["Shared readout box"]
    B --> R
    C --> R
    S["Shared fault: box adds 6 °C too much"] -.-> R
    R --> V["Vote: take the median"]
    V --> H["Heater control"]
    H --> P
```

The vote can defend against the fault entering at C. It cannot defend against the fault entering at the box, because that fault sits on all three paths.

#### Step 3: The invariant rule

Write each sensor's reading $r$ as the truth plus three kinds of disturbance:

$$
r_A = T + s + d_A + n_A
$$

- $s$ is a **shared** shift that hits every sensor equally.
- $d_A$ is sensor A's **own** offset or drift.
- $n_A$ is A's own random noise.

Comparing two sensors means subtracting them:

$$
r_A - r_B = (d_A - d_B) + (n_A - n_B)
$$

Both $T$ and $s$ have cancelled. **Comparing sensors can reveal only how they differ. Anything they share is invisible to the comparison.**

### First-Principles Mechanism & Misconceptions

#### Trusting some sensors more than others

Sensors are rarely equally good. **Trust-weighted combining** gives a steadier sensor a bigger share of the final number. When the noise in each sensor is independent and neither has an offset, the best weight is one divided by the spread squared, $1/\sigma^2$ (here $\sigma$ is the spread of a sensor's noise).

**Worked example.** A has a spread of 1 °C and B has a spread of 2 °C. A reads 110.5 and B reads 108.0.

1. **Weights.** A gets $1/1^2 = 1$. B gets $1/2^2 = 0.25$. Twice the noise earns a quarter of the say.
2. **Shares.** Divide each weight by the total, 1.25, so the shares add to 1. A gets 0.8 and B gets 0.2.
3. **Combine.** $0.8 \times 110.5 + 0.2 \times 108.0 = 110.0$ °C.
4. **Check the noise.** Independent spreads combine through their squares: $\sqrt{(0.8 \times 1)^2 + (0.2 \times 2)^2} \approx 0.89$ °C.

| Method | Noise spread |
| --- | --- |
| A alone | 1.00 °C |
| Plain average of A and B | 1.12 °C |
| Trust-weighted | **0.89 °C** |

A plain average is *worse* than using A alone, because it gives the noisy sensor too much say. Weighting beats both.

> [!question] Faded step  
> A has a spread of 1 °C and B has a spread of 3 °C. Find both shares. Then suppose A drifts 5 °C high while the controller holds the weighted value at 200 °C. Where does the true temperature settle (ignore noise)?

> [!check]- Answer & Why  
> The weights are $1$ and $1/9$, so the shares are **0.9 and 0.1**. A's drift shifts the combined value by $0.9 \times 5 = 4.5$ °C, so the plate settles at **195.5 °C**. Each sensor's offset passes through in proportion to its share. The sensor you trust most can therefore do the most damage.

#### Misconception 1: "Combining sensors always recovers the truth"

**Predict.** In the worked example, the trusted sensor A drifts 6 °C high. Does trust weighting protect you better than a plain average?

**Refute.** No. The weighted value shifts by $0.8 \times 6 = 4.8$ °C and the plate settles at 105.2 °C. A plain average would have left it at 107 °C. The weights came from each sensor's *scatter*, and a drifting sensor can have very little scatter while being badly wrong.

**Repair.** Weighting reduces **noise**. It does not remove **offset**. Check whether the sensors agree *before* combining them. If they differ by more than their noise can explain, find out why instead of blending them. A line that stops and calls a technician may do better here than one that silently averages and keeps running.

Smoothing helps with that check. For A and B above, the gap between single readings has a spread of about 2.2 °C. Averaging 25 independent readings cuts it to about 0.45 °C, so a 6 °C gap stands out clearly. The price is lag.

#### Misconception 2: "Two identical sensors protect against every failure"

**Predict.** Each of two sensors has a 1-in-100 chance of going wrong on its own during a month. How likely is it that both are wrong?

**Refute.** If the failures are independent, the chances multiply: $0.01 \times 0.01 = 0.0001$, or 1 in 10,000. Now add a shared cause with a 1-in-200 chance that takes out both:

$$
0.005 + 0.995 \times 0.0001 \approx 0.0051
$$

That is about **51 in 10,000**, roughly 51 times worse. The shared cause supplies almost all of the risk.

**Repair.** Identical sensors tend to share weaknesses: the same design, supplier, mounting spot, wiring and readout. To reduce shared causes, **make the paths differ**. Use a separate readout, a different sensing principle, or an outside check such as measuring the printed lines on wafers after the bake.

You have met this pattern on a chip. A spare circuit placed right beside the original can be destroyed by the same cluster of defects. There is also a difference: chip testing can find which circuit failed, but a drifting sensor does not announce itself.

#### Where the rules stop working

- A **median of three** survives one bad sensor. It fails if two go wrong in the same direction.
- A median also smooths noise a little less well than a plain average of three healthy sensors.
- **$1/\sigma^2$ weighting** assumes that the noise is independent between sensors, the spreads are known and steady, and there are no offsets.
- **More identical sensors** can shrink independent noise and outvote independent faults. They do nothing to a shift that all of them share.

### Contrasting Cases

| Case | What goes wrong | What the setup does | Why |
| --- | --- | --- | --- |
| Two pressure gauges on one chamber | One drifts | Detects a mismatch, cannot name the culprit | One difference, two explanations |
| Three thermocouples, separate readouts | One drifts | Median stays near the truth | Two healthy sensors form a majority |
| Three identical light-based thermometers viewing through one window | Film slowly coats the window | All read low together, so the controller overheats the wafer | Shared optical path |
| **Non-example:** one sensor read 100 times | It reads 3 °C high | Noise shrinks, the 3 °C stays | Repeated readings are not redundancy |
| **Non-example:** sensors at plate center and edge | They differ by 4 °C | The gap may be real | They measure two different temperatures |

A real case outside the fab: in the 2009 loss of Air France Flight 447, the French investigation concluded that the airspeed probes were likely blocked by ice crystals, producing inconsistent readings. There were three probe systems, but all were exposed to the same icy air. This triggered the sequence of events. The accident also involved how the crew responded afterwards.

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Why can no amount of comparing sensors reveal a shift that all of them share?

> [!check]- Answer & Why  
> Comparing means taking differences. A shift added equally to every reading cancels when one reading is subtracted from another. Detecting it needs information from **outside** the shared path.

> [!question] 2. Discrimination  
> For each, say whether you can detect a problem and whether you can identify its source.  
> (a) Two sensors suddenly differ by 8 °C.  
> (b) One of three suddenly differs from the other two by 8 °C.  
> (c) Three sensors agree closely, but measurements of finished wafers have shifted.

> [!check]- Answer & Why  
> (a) **Detect yes, identify no.** Either sensor could be the bad one.  
> (b) **Detect yes, identify probably.** The lone sensor is the likely culprit. This assumes the other two did not fail together.  
> (c) **The sensors alone detect nothing.** The outside measurement raises the suspicion. A shared sensor fault is one candidate, but something else in the process could also have changed, so check both.

> [!question] 3. Novel transfer  
> A vendor says: "Three identical sensors in one module. Each fails 1 time in 100 per year, so our system is fooled only 1 time in a million." The system takes the median. Assume a 1-in-500 yearly chance of a module fault that shifts all three, and that failed sensors drift the same way. Audit the claim.

> [!check]- Answer & Why  
> There are two missing pieces.
>
> - **Wrong failure count.** A median is fooled when *two* fail, not only all three. There are three possible pairs, so the chance from independent faults is about $3 \times 0.01^2 = 0.0003$, or 300 in a million.
> - **Shared cause ignored.** The module fault adds $1/500 = 0.002$, or 2,000 in a million.
>
> The total is about **2,300 in a million**, some 2,300 times worse than claimed. Ask what the three sensors share, how a shared fault would be caught, and what evidence supports the failure rates.

> [!question] 4. Spiral link: chances that multiply, averages that steady  
> Four sensors each have independent noise with a spread of 2 °C. All four also read 3 °C high for the same reason. What does their average look like?

> [!check]- Answer & Why  
> The noise spread falls to $2/\sqrt{4} = 1$ °C, but the average stays centered **3 °C too high**. The square-root rule, like multiplying failure chances, relies on independence. The result is steadier and still wrong.

### Retention Anchors

**Primitives**

- **Redundancy and voting:** several sensors on one quantity; the median of three ignores one outlier.
- **Trust-weighted combining:** share the answer in proportion to $1/\sigma^2$.
- **Common-cause failure:** one problem hits several "separate" sensors together.

**Causal edges**

- One of two drifts → visible gap, unknown culprit → a plain average passes on half the drift.
- One of three drifts → it is outvoted by the median.
- Two of three drift alike → the healthy sensor is outvoted.
- Shared cause → all shift → agreement stays perfect → the controller moves the real process the wrong way.

**Refuted**

- ~~"Two identical sensors protect against every failure."~~ They cannot name which one drifted, and they can fail together.
- ~~"Combining sensors always recovers the truth."~~ It reduces independent noise; offsets still get through.

**One question to carry into any automation pitch:** *What do these sensors share?*

## Unaided: audit a '99% accurate' inspector

## Unaided: audit a '99% accurate' inspector

### Advance Organizer

A camera looks at each finished chip package and either passes it or **flags** it (raises an alarm that says "bad"). The seller says it is "99% accurate." By the end of this unit you can take a claim like that and work out, unaided:

- how many flagged parts are really bad,
- what each kind of mistake costs, and
- which setting or process is cheapest.

**What you already have**

- **Chances and averages:** independent chances multiply, and averaging many readings steadies random scatter.
- **The heater that chased static:** a sensor reading can move because of noise while the real thing stays put.
- **Fab measurement:** parts are measured between process steps, often only as a sample, and some values are inferred from other signals.

**When this procedure applies:** any yes-or-no alarm on something that is uncertain, such as a defect camera, a chip tester or a pump-failure warning.

All prices and rates below are invented teaching values.

> [!question] Entry Prediction  
> On your line, 1 part in 100 is bad.
>
> - **Inspector A** flags 99 of every 100 bad parts and passes 99 of every 100 good parts.
> - **Inspector B** is a rubber stamp that passes everything.
>
> 1. If A flags a part, what is the chance it is really bad?
> 2. What percentage of parts does B judge correctly?

> [!check]- Answer & Why
>
> 1. **50%**, not 99%. Good parts vastly outnumber bad ones, so 1% of the good pile is as large as 99% of the bad pile.
> 2. **99%**. B is right about every good part, and 99 in 100 parts are good. It catches nothing.
>
> A tempting step is to read "99% accurate" as "a flag is 99% trustworthy." Those are answers to two different questions.

### Conceptual Why + Worked Example

#### Two ways to be wrong

|  | Inspector flags it | Inspector passes it |
| --- | --- | --- |
| **Part is bad** | Caught | **Missed defect** |
| **Part is good** | **False alarm** | Correctly passed |

- A **false alarm** is a good part called bad. You may throw away (scrap) something you could have sold.
- A **missed defect** is a bad part called good. It travels on and can spoil something more expensive.
- The **base rate** is the share of parts that are bad *before* anyone inspects them. It describes your line, not the inspector.
- **Accuracy** usually means the share of all parts judged correctly. It adds the two kinds of mistake together and hides which one you are making.

#### Worked example: count 10,000 parts

**Claim:** "Our inspector is 99% accurate."

**Step 1. Pin down the metric.** Ask for two numbers separately. The seller answers that it catches 99% of bad parts and falsely flags 1% of good parts.  
*Why:* each number acts on a different pile. One combined percentage cannot be split back into the two.

**Step 2. Get the base rate from your own line.** Here it is 1%.  
*Why:* the seller's test batch may have had a very different mix of good and bad.

**Step 3. Split 10,000 parts.** 100 are bad and 9,900 are good.  
*Why:* whole counts show the size of each pile, which percentages hide.

**Step 4. Apply each rate to its own pile.**

```mermaid
flowchart TD
    A["10,000 parts"] --> B["100 bad<br/>(base rate 1%)"]
    A --> G["9,900 good"]
    B -->|"99% caught"| C["99 caught"]
    B -->|"1% missed"| M["1 missed defect"]
    G -->|"1% flagged"| F["99 false alarms"]
    G -->|"99% passed"| P["9,801 correctly passed"]
    C --> FL["198 flags in total"]
    F --> FL
```

**Step 5. Read the flagged pile.**

$$
\text{share of flags that are real}=\frac{99}{99+99}=50\%
$$

*Why:* when a flag goes off, you do not know which branch the part came from. You only know it is one of the 198.

**Step 6. Price both mistakes, then compare with a baseline.** A scrapped good part loses $40. A missed defect costs $500.

| Option | False alarms | Missed defects | Mistake cost per 10,000 parts |
| --- | --- | --- | --- |
| Inspector | $99 \times \$40 = \$3{,}960$ | $1 \times \$500 = \$500$ | **$4,460** |
| No inspection | $0 | $100 \times \$500 = \$50{,}000$ | **$50,000** |

*Why:* half the flags are wrong, yet the inspector still saves $45,540 before its own running cost. "Many false alarms" and "worth buying" can both be true. Scrapping a truly bad part adds nothing here, because that part was already lost.

#### Now change only the base rate

The inspector stays exactly the same. Counts are rounded.

| Base rate | Real defects caught | False alarms | Share of flags that are real |
| --- | --- | --- | --- |
| 10% | 990 | 90 | about 92% |
| 1% | 99 | 99 | 50% |
| 0.1% | about 10 | about 100 | **about 9%** |

As defects get rarer, the pile of real catches shrinks, but the good pile that produces false alarms stays huge. At 0.1%, about 10 flags in every 11 are false.

In symbols, with base rate $b$, catch rate $c$ and false-alarm rate $f$:

$$
\text{share of flags that are real}=\frac{b\,c}{b\,c+(1-b)\,f}
$$

A quick warning sign: **if the false-alarm rate is larger than the base rate, expect around half or more of the flags to be false** (for a high catch rate).

#### The alarm threshold

Inside many inspectors, each part gets a **suspicion score**. The **alarm threshold** is the cut-off: score above it and the part is flagged. Good and bad parts often have overlapping scores, so no cut-off separates them cleanly.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 300" role="img" aria-label="Overlapping suspicion scores of good and bad parts with a threshold line">  
<title>Alarm threshold on overlapping scores (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="300" fill="`#ffffff`" />  
<path d="M330,240 L330,218 C349,231 372,240 400,240 Z" fill="`#f2a33a`" />  
<path d="M270,240 C295,240 314,229 330,214 L330,240 Z" fill="`#d64545`" />  
<path d="M60,240 C130,240 140,60 200,60 C260,60 270,240 400,240" fill="none" stroke="`#2b6cb0`" stroke-width="3" />  
<path d="M270,240 C340,240 360,150 420,150 C480,150 500,240 570,240" fill="none" stroke="`#a83232`" stroke-width="3" />  
<line x1="40" y1="240" x2="600" y2="240" stroke="`#333333`" stroke-width="1.5" />  
<line x1="330" y1="40" x2="330" y2="240" stroke="`#111111`" stroke-width="2" stroke-dasharray="6 4" />  
<g font-family="sans-serif" font-size="14" fill="`#111111`">  
<text x="330" y="25" text-anchor="middle" font-weight="bold">Threshold (svg_diagram)</text>  
<text x="315" y="55" text-anchor="end">PASS ←</text>  
<text x="345" y="55">→ FLAG</text>  
<text x="200" y="48" text-anchor="middle" fill="`#2b6cb0`">Good parts</text>  
<text x="440" y="138" text-anchor="middle" fill="`#a83232`">Bad parts</text>  
<text x="600" y="258" text-anchor="end">Suspicion score →</text>  
<text x="210" y="285" text-anchor="middle">Missed defects</text>  
<text x="435" y="285" text-anchor="middle">False alarms</text>  
</g>  
<line x1="230" y1="270" x2="312" y2="234" stroke="`#333333`" />  
<line x1="415" y1="270" x2="350" y2="234" stroke="`#333333`" />  
</svg>

*Schematic only: on a real line with rare defects, the good pile is far taller than drawn.*

Slide the line **left** and you miss fewer defects but raise more false alarms. Slide it **right** and the reverse happens. Moving the line only changes which mistake you make.

| Setting (100 bad, 9,900 good) | Missed | False alarms | Accuracy | Cost ($500 per miss, $40 per false alarm) |
| --- | --- | --- | --- | --- |
| Low threshold | 0 | 500 | 95.0% | $20,000 |
| Middle threshold (worked example) | 1 | 99 | 99.0% | **$4,460** |
| High threshold | 10 | 20 | 99.7% | $5,800 |
| Flag nothing | 100 | 0 | 99.0% | $50,000 |

The most "accurate" setting is **not** the cheapest. The middle setting and "flag nothing" have identical accuracy and a more than tenfold cost difference.

The best setting depends on the price $M$ of a miss. Find a **flip point** by setting two costs equal. Middle versus high:

$$
3{,}960 + 1M = 800 + 10M \;\Rightarrow\; M \approx \$351
$$

Below about $351 per miss, the high threshold wins. Middle versus low flips at $M = \$16{,}040$, above which the low threshold wins.

### Faded Example

A tester checks chiplets before they are assembled into a package, to find **known good dies**.

- **Given:** base rate 5%, catch rate 96%, false-alarm rate 2%.
- **Prices:** a falsely scrapped chiplet costs $30. A bad chiplet that gets assembled costs $400.
- **Stricter setting on offer:** 5 missed defects and 760 false alarms per 10,000.
- **Done for you:** 10,000 chiplets split into 500 bad and 9,500 good.

> [!question] Fill the missing steps
>
> 1. Find the four counts: caught, missed, false alarms, correctly passed.
> 2. What share of flags are real?
> 3. Compare the cost of the current and stricter settings.
> 4. At what cost per miss does the stricter setting start to win?

> [!check]- Answer & Why
>
> 1. Caught $500 \times 0.96 = 480$. Missed $20$. False alarms $9{,}500 \times 0.02 = 190$. Correctly passed $9{,}310$. Each rate applies only to its own pile.
> 2. $480 / (480+190) = 480/670 \approx 72\%$. A higher base rate than in the worked example makes flags more believable.
> 3. Current: $190 \times 30 + 20 \times 400 = \$13{,}700$. Stricter: $760 \times 30 + 5 \times 400 = \$24{,}800$. Keep the current setting: saving 15 misses is not worth 570 extra good chiplets.
> 4. $5{,}700 + 20M = 22{,}800 + 5M$, so $M = \$1{,}140$. If one bad chiplet can ruin a package with costly memory stacks in it, a miss may well cost more than this, and the choice reverses.

### Boundary Conditions & Failure Modes

The count is only as good as its inputs. Check these before trusting it.

| What breaks | Why it matters | What to do |
| --- | --- | --- |
| Base rate changes | A new process has more defects than a mature one, so the share of real flags shifts | Recount as yield improves or a problem appears |
| Scores drift or gain a bias | A fixed threshold now cuts the piles in a different place | Recheck with parts whose true condition is known |
| Too few bad parts in the seller's test | "99% caught" from a handful of defects is shaky | Ask how many bad parts were tested, and which kinds |
| Some defect types are harder to see | One overall catch rate can hide a type that is usually missed | Ask for counts by defect type |
| Only a sample is inspected | Bad parts never looked at are also misses | Add them to the missed count |
| Costs differ between parts | A miss in a cheap product and in a large package are not equal | Price each case separately |

**Can you ever cut both mistakes?** Yes, with a better signal, but not for free. Averaging 4 readings with independent random noise halves the scatter, which narrows the humps. It also takes more time and may make inspection the bottleneck. Averaging does not remove bias.

**Adding a second inspector** helps one side and usually hurts the other. These figures assume two inspectors whose mistakes are fully independent, each with 1% misses and 1% false alarms.

| Rule | Missed (of 100 bad) | False alarms (of 9,900 good) |
| --- | --- | --- |
| One inspector | 1 | 99 |
| Flag if **either** flags | 0.01 | about 197 |
| Flag only if **both** flag | about 2 | about 1 |

If both share a camera or lighting, they can fail together (common-cause failure), and you cannot simply multiply their chances.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: the "remove the humans" pitch  
> A seller says: "98% accurate. Scrap every flag automatically and close the human review station." You learn that the machine catches 98% of bad parts and passes 98% of good parts. Your base rate is 0.5%.
>
> - A scrapped good part costs $60. A missed defect costs $500.
> - Human review costs $4 per flagged part.
> - The reviewer releases 90% of the good parts sent to them and scraps the other 10%.
> - The reviewer scraps 98% of the bad parts and wrongly releases 2%.
>
> Audit the pitch per 10,000 parts.

> [!check]- Answer & Why  
> **Counts:** 50 bad and 9,950 good. Caught 49, missed 1, false alarms 199, correctly passed 9,751.
>
> **Flags that are real:** $49/248 \approx 20\%$. About 4 in 5 flags are good parts.
>
> **Auto-scrap:** $199 \times 60 + 1 \times 500 = \$12{,}440$.
>
> **With review:**
>
> - review labor: $248 \times 4 = \$992$
> - good parts still scrapped: $19.9 \times 60 = \$1{,}194$
> - bad parts released by the reviewer: $0.98 \times 500 = \$490$
> - machine's own miss: $\$500$
> - total: **$3,176**
>
> **Verdict:** keep the review station. It saves about $9,264 per 10,000 parts, because most flags are false and checking one is far cheaper than scrapping a good part.
>
> Also note that "flag nothing" would be 99.5% accurate here, higher than the seller's 98%, while costing $25,000.
>
> **Conditions to check:** the reviewer must keep pace with the line, must see evidence the camera does not simply repeat, and must stay this reliable when most flags are false. [Inference] Attention may slip in that situation, so measure it. With different prices or a weaker reviewer, automatic scrapping could win.

> [!question] Problem 2 (transfer): the "free upgrade"  
> A warning system watches vacuum pumps in a fab. In 10,000 pump-days, 20 come just before a failure. Today it catches 95% of those and falsely warns on 3% of healthy days.
>
> A software update is advertised as "70% fewer false alarms, higher accuracy, no extra charge." After the update it catches 75% and falsely warns on 0.9% of healthy days.
>
> A false warning costs $100 for a technician's check. A missed failure costs $20,000. Install the update?

> [!check]- Answer & Why
>
|  | Today | Updated |
| --- | --- | --- |
| Caught / missed | 19 / 1 | 15 / 5 |
| False alarms | about 299 | about 90 |
| Share of warnings that are real | about 6% | about 14% |
| Accuracy | 97.0% | 99.05% |
| Cost | $29{,}900 + 20{,}000 = \$49{,}900$ | $9{,}000 + 100{,}000 = \$109{,}000$ |
>
> **Do not install it.** Every advertised statement is true, and the cost more than doubles. The update behaves like a raised threshold: fewer false alarms, paid for with more misses.
>
> **Flip point:** $29{,}900 + M = 9{,}000 + 5M$, so $M = \$5{,}225$. The update would pay only if a missed failure cost less than that.
>
> **Still worth asking:** do technicians ignore warnings when only 6 in 100 are real? If they do, today's true catch rate is lower than 95%, and the comparison must be redone.

### Retention Anchors

**Decision triggers**

- Hear "X% accurate": ask for the catch rate, the false-alarm rate and the base rate.
- Hear "fewer false alarms": ask what happened to missed defects.
- Hear "remove human review": price a reviewed flag against an automatically scrapped one.

**The audit in six moves**

1. Pin down the metric.
2. Find the base rate.
3. Split 10,000.
4. Apply each rate to its own pile.
5. Read the flagged pile.
6. Price both mistakes, compare options and find the flip point.

**Invariants**

- False alarms come from the good pile. Missed defects come from the bad pile.
- With the same signal, moving the threshold trades one mistake for the other.
- The rarer the defect, the less a single flag proves, all else equal.

**Error traps**

- "99% accurate, so a flagged part is 99% likely bad."
- "Highest accuracy means lowest cost."
- "Mostly false flags means a useless inspector."
- "Two inspectors means independent chances."

## Chapter 5 Synthesis: What a Factory Can Know: Sensing Limits

A factory never sees its process directly. It sees **some** items, through **imperfect** sensors, **a little late**, and then acts on what it saw.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    P["True state of the process"] --> L["What gets looked at:<br/>which wafers, which spots, how often"]
    L --> S["Sensor reading"]
    L -->|"too few looks"| G["Missed faults<br/>and aliasing"]
    E["Noise, bias, drift"] --> S
    R["Trusted reference"] -->|"reveals bias and drift"| E
    M["Several sensors:<br/>vote or weight"] -->|"limits independent errors"| S
    C["Common cause"] -->|"all agree, all wrong"| M
    S --> F["Averaging filter"]
    F -->|"less independent noise"| D["Decision:<br/>controller or inspector"]
    F -->|"adds lag"| A["Age of information"]
    T["Response time, sample wait,<br/>result wait, computing"] --> A
    A --> D
    G --> D
    I["Inferred values"] -->|"blind to unseen changes"| D
    B["Base rate, catch rate,<br/>false-alarm rate"] --> D
    D --> K["Price of each mistake"]
    D -->|"acts on"| P
```

### Side-by-Side Discrimination Table

| Confusable pair | Think of A when... | Think of B when... | Failure if you mix them up |
| --- | --- | --- | --- |
| **A:** Noise **B:** Bias | Readings scatter from one to the next | Readings sit a fixed amount from a trusted reference | You average a bias and get a steady, wrong number |
| **A:** Bias **B:** Drift | The offset stays the same between reference checks | The offset changes between checks | You correct once and assume it stays fixed |
| **A:** Averaging **B:** Reference check | You need to calm independent noise | You need to find an offset | A calm screen gets mistaken for a true one |
| **A:** Filter lag **B:** Aliasing | A real change shows up late | A fast pattern shows up as a false slow one | You shorten the filter when the sampling rate is the problem |
| **A:** Faster sampling **B:** Smoothing before sampling | You need to see the fast detail | You can give up the detail but must stop it disguising itself | You smooth after sampling, when the disguise is already in the data |
| **A:** Median of three **B:** Weighting by $1/\sigma^2$ | One sensor might go badly wrong | Sensors are healthy, with independent noise of known sizes | A weighted average lets an outlier in |
| **A:** Independent errors **B:** Common cause | Sensors fail separately | Sensors share power, mounting, clock, calibration or environment | Agreement gets treated as proof |
| **A:** Measured **B:** Inferred | Something responded to this actual item | A rule estimated it from other data | A new kind of fault leaves no trace in the rule's inputs |
| **A:** Catch rate **B:** False-alarm rate | Asking about the **bad** pile | Asking about the **good** pile | "Fewer false alarms" hides more missed defects |

**Watch the letter $N$:** in a moving average it counts readings averaged. In a sampling plan it means "measure every $N$th wafer".

### Interleaved Practice Set

> [!question] 1. The ramping oven  
> A temperature sensor has independent noise of typical size 2 °C. It is read 4 times per second. You need:
>
> - filtered noise of at most 0.5 °C, and
> - a trail of at most 1 second on a steady ramp.
>
> (a) Can any moving average do both?  
> (b) What if you read 10 times per second, and the noise stays independent?  
> (c) The sensor is later found to read 1.5 °C high. With your 10-per-second design, the oven ramps up at 2 °C per second and then holds. What does the screen show in each phase? Ignore sensor response time.

> [!check]- Answer & Why  
> **(a) No.** Noise requires $2/\sqrt{N} \le 0.5$, so $N \ge 16$. The trail is then at least $(16-1)/2 = 7.5$ readings, or about 1.9 seconds.
>
> **(b) Yes.** The same 7.5 readings now take 0.75 seconds.
>
> **(c) On the ramp, the screen looks almost exactly right.** The filter trails by $0.75 \times 2 = 1.5$ °C, which cancels the +1.5 °C bias (noise aside).
>
> **At the hold, the lag disappears but the bias stays.** A controller that brings the screen to target leaves the oven 1.5 °C **below** target.
>
> **Why it matters:** two errors can hide each other in one operating condition and reappear in another. Check against a trusted reference while conditions are steady.

> [!question] 2. Two sensors, one slow wave  
> A pump shakes a wafer stage 29 times per second. Two identical vibration sensors feed one logger, which reads both 30 times per second. Both show a smooth wave of 1 cycle per second. An engineer says, "They agree, so the slow wobble is real."
>
> What is wrong, and what single change would test it?

> [!check]- Answer & Why  
> **The wave is an alias:** $|29 - 30| = 1$ cycle per second.
>
> **The agreement proves nothing here.** Both sensors share one sampling rate, so both produce the same disguise. This is a common-cause failure.
>
> **Test:** change the sampling rate. At 40 readings per second the pattern jumps to $|29 - 40| = 11$ cycles per second. A real 1-per-second wobble would stay at 1.
>
> Changing the rate to 40 exposes the alias but does not fix it. To show the true 29, sample more than 58 times per second.

> [!question] 3. The every-tenth-wafer plan  
> A tool processes 30 wafers per hour, sending them alternately to chambers A and B (odd-numbered wafers to A). Every 10th wafer is measured, and results take 2 hours. A manager can afford one or both of these:
>
> - measure every 5th wafer;
> - cut the result wait to 30 minutes.
>
> Which would you choose first?

> [!check]- Answer & Why  
> **Today:** wafers 10, 20, 30 and so on all come from chamber B. A fault in chamber A is **never** seen by this plan, so its exposure has no limit. A fault in B has a worst case of $10 + 30 \times 2 = 70$ tool wafers, about half of them from B.
>
> **Every 5th wafer first.** Samples now alternate between chambers. Each chamber is checked every 10 tool wafers, so the worst case for either is $10 + 60 = 70$.
>
> **Then cut the wait.** With both changes the worst case is $10 + 30 \times 0.5 = 25$.
>
> **The trap:** $N + rt$ suggests that cutting the wait matters far more (25 against 65). But that formula assumes the samples can see the fault. Check coverage before speed.

> [!question] 4. The inspector with a backup  
> 1% of parts are defective. A camera inspector catches 90% of defects and falsely flags 5% of good parts. Scrapping a good part costs $40. A human review costs $5 per flag, and assume the reviewer is always right.
>
> (a) How likely is a flagged part to be bad?  
> (b) Should you review flags or scrap them automatically?  
> (c) The vendor offers a second AI model using the same camera and lamp "to catch the misses". What do you ask?

> [!check]- Answer & Why  
> **(a) About 15%.** Out of 10,000 parts, 100 are bad and 9,900 are good. The inspector flags 90 bad and 495 good, or 585 in total. $90/585 \approx 15\%$.
>
> **(b) Review them.** Reviewing 585 flags costs $2,925. Automatic scrapping destroys 495 good parts, costing $19,800. The flip point is a review cost of about $33.85 per flag. The 10 missed defects are the same under both options.
>
> **(c) Ask what the two models share.** A dim lamp, dirty lens or badly placed part can fool both. Ask for their **combined** catch and false-alarm rates on the same real parts, including poor imaging conditions. Do not multiply the two miss rates as if the models were independent.

### Novel Transfer Challenge

> [!question] The fish farm that "cannot miss"  
> A fish farm monitors dissolved oxygen, which fish need to breathe. After an aerator failure, oxygen can become dangerous within 20 minutes.
>
> The vendor's system works like this:
>
> - Three identical probes sit on one bracket in Tank 1, and the median is used.
> - A reading is taken every 30 minutes, and the last 4 are averaged.
> - Software estimates oxygen in Tanks 2 to 8 from Tank 1 and the weather.
> - The brochure says the alarm is "99% accurate". Dangerous events occur in about 1 of every 1,000 monitoring periods.
>
> Would you trust it to protect the fish? Find as many separate weaknesses as you can, and give a fix for each.

> [!check]- Answer & Why  
> **No.** There are four separate problems.
>
> **1. It is far too slow.** After a sudden drop, a 4-reading average moves halfway only after 2 new readings, which can take up to an hour. It takes up to 2 hours to show the full drop. An alarm set at the halfway point is still far beyond the 20-minute limit.  
> **Fix:** read much more often. At one reading per minute, halfway takes about 2 minutes, plus the probe's response time, which you must find out. Then confirm the noise is still acceptable.
>
> **2. The three probes can fail together.** Slime growing on all three, or a fault in their shared power or bracket, could shift them alike. The median would then agree on a wrong value.  
> **Fix:** separate the mountings and power, clean on a schedule, and compare repeatedly with a trusted handheld meter.
>
> **3. Seven tanks are never measured.** An aerator failing in Tank 7 need not change anything in Tank 1 or in the weather. The software cannot report what leaves no trace in its inputs.  
> **Fix:** put a probe in every tank, or at least monitor each aerator directly and state clearly which values are inferred.
>
> **4. "99% accurate" tells you almost nothing.** An alarm that **never** sounds would be 99.9% accurate here.  
> **Fix:** ask for the catch rate, the false-alarm rate and how quickly a real event is caught. Then price a lost tank against a wasted callout.
>
> **The chapter in one line:** ask what was looked at, how true the reading is, how old it is, what the sensors share and what each mistake costs.


# Closing the Loop: Control Failures and Digital Twins

## Measure, compare, act

## Measure, compare, act

### Advance Organizer

Chapter 5 was about getting a trustworthy reading. This chapter is about **doing something** with it.

A chip factory bakes the light-sensitive resist on a **hot plate**, a flat heated metal surface. If the bake temperature is wrong, printed lines can come out the wrong width, some dies fail, and yield drops. The problem is how to hold a temperature when the surroundings keep changing.

**Two quick refreshers:**

- *Reading curves:* a steep curve means fast change, and a curve that flattens out is settling.
- *The heater that chased static:* random scatter in a reading can make a heater react to changes that never happened, and averaging calms this but adds lag.

> [!question] Entry Prediction  
> A hot plate starts at room temperature, 20 °C. You want 100 °C. A rule sets the heater to **3 watts for every degree still missing**. The plate also leaks heat into the room.
>
> Where will the temperature come to rest: (a) exactly 100 °C, (b) above 100 °C, or (c) below 100 °C? Write down your choice and one reason.

> [!check]- Answer & Why  
> **(c), and for the plate in this unit it rests at 80 °C.** At 100 °C nothing is missing, so the rule gives 0 watts. But a hot plate with 0 watts cools down. It can only rest where some degrees are still missing, enough to call for the power that replaces the leak.

---

### Intuition to Formalism

#### Concrete: a fixed knob, then a watched knob

Our plate is invented for teaching, with easy numbers:

- To stay warm, it needs **1 watt for every degree above the room**. Holding 100 °C (80 degrees above) takes 80 W.
- Time moves in equal steps. In each step, every watt adds 0.1 °C, and the leak removes one tenth of the plate's rise above the room.

**Plan A: set the knob to 80 W and walk away.** If nothing changes, the plate creeps up to 100 °C. Now someone switches on a fan, and the plate leaks twice as fast. The same 80 W now holds only **60 °C**, and the knob never finds out.

This is an **open loop**: the action does not depend on the result.

**Plan B: keep reading the thermometer, and set the power from what you see.** This is a **closed loop**, also called **feedback**: the result is measured and fed back to choose the next action.

Three words make Plan B exact:

- **Target:** the value you want (100 °C).
- **Error:** target minus reading. A reading of 70 °C gives an error of 30 °C.
- **Controller:** whatever turns the error into an action, whether a person or a circuit.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 260" role="img" aria-label="(svg_diagram) Closed heating loop">  
<title>(svg_diagram) Closed heating loop: the measured result feeds back into the action</title>  
<rect x="0" y="0" width="720" height="260" fill="`#ffffff`" />  
<g fill="none" stroke="#222" stroke-width="1.6">  
<rect x="8" y="80" width="90" height="44" rx="6" />  
<circle cx="155" cy="102" r="22" />  
<rect x="230" y="80" width="110" height="44" rx="6" />  
<rect x="405" y="80" width="80" height="44" rx="6" />  
<rect x="545" y="80" width="100" height="44" rx="6" />  
<rect x="320" y="190" width="100" height="44" rx="6" />  
<path d="M98,102 L133,102" marker-end="url(#ah61)" />  
<path d="M177,102 L230,102" marker-end="url(#ah61)" />  
<path d="M340,102 L405,102" marker-end="url(#ah61)" />  
<path d="M485,102 L545,102" marker-end="url(#ah61)" />  
<path d="M645,102 L712,102" marker-end="url(#ah61)" />  
<path d="M678,102 L678,212 L420,212" marker-end="url(#ah61)" />  
<path d="M320,212 L155,212 L155,124" marker-end="url(#ah61)" />  
<path d="M595,32 L595,80" marker-end="url(#ah61)" stroke-dasharray="5 4" />  
</g>  
<g font-family="sans-serif" font-size="13" fill="#222" text-anchor="middle">  
<text x="53" y="99">Target</text><text x="53" y="116">100 °C</text>  
<text x="155" y="107">−</text>  
<text x="155" y="68">compare</text>  
<text x="203" y="94">error</text>  
<text x="285" y="99">Controller</text><text x="285" y="116">× K</text>  
<text x="372" y="94">power</text>  
<text x="445" y="107">Heater</text>  
<text x="515" y="94">heat</text>  
<text x="595" y="107">Hot plate</text>  
<text x="678" y="72">temperature</text>  
<text x="595" y="22">fan draft (outside upset)</text>  
<text x="370" y="217">Sensor</text>  
<text x="240" y="204">reading</text>  
</g>  
</svg>

#### Representational: run the loop as a table

Now choose a rule for the controller. **Proportional action** means the power is proportional to the error:

> power = **K** × error

**K** is the **gain**: how many watts the controller sends per degree of error. Each row of the table does four things:

1. Read the temperature and find the error.
2. Multiply by K to get the power.
3. Add the heating (0.1 × power).
4. Subtract the leak (0.1 × rise above 20 °C).

The plate in these tables has a heater large enough to supply every number shown, and each reading is true and current.

**Worked example 1: gain K = 1**

| Step | Reading (°C) | Error (°C) | Power (W) | Heating (+°C) | Leak (−°C) | New temp (°C) |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 20 | 80 | 80 | 8 | 0 | 28 |
| 2 | 28 | 72 | 72 | 7.2 | 0.8 | 34.4 |
| 3 | 34.4 | 65.6 | 65.6 | 6.56 | 1.44 | 39.52 |
| … | … | … | … | … | … | … |
| rest | 60 | 40 | 40 | 4 | 4 | 60 |

**Why it stops at 60:** as the plate warms, the error shrinks, so the power falls. Meanwhile the leak grows. At 60 °C the two are equal (4 in, 4 out), so nothing changes.

**Worked example 2: gain K = 3**

| Step | Reading (°C) | Error (°C) | Power (W) | Heating (+°C) | Leak (−°C) | New temp (°C) |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 20 | 80 | 240 | 24 | 0 | 44 |
| 2 | 44 | 56 | 168 | 16.8 | 2.4 | 58.4 |
| 3 | 58.4 | 41.6 | 124.8 | 12.48 | 3.84 | 67.04 |
| … | … | … | … | … | … | … |
| rest | 80 | 20 | 60 | 6 | 6 | 80 |

**Why it is faster and ends closer:** every degree of error now buys three times the power. The plate climbs harder early on, and a smaller leftover error is enough to cover the leak.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 290" role="img" aria-label="(svg_diagram) Temperature against step for gain 1 and gain 3">  
<title>(svg_diagram) Higher gain climbs faster and rests closer to target</title>  
<rect x="0" y="0" width="720" height="290" fill="`#ffffff`" />  
<g fill="none" stroke="#222" stroke-width="1.4">  
<path d="M70,30 L70,250 L600,250" />  
<path d="M70,50 L690,50" stroke-dasharray="8 5" />  
<path d="M70,100 L600,100" stroke="`#0b5fa5`" stroke-dasharray="2 4" />  
<path d="M70,150 L600,150" stroke="`#b34700`" stroke-dasharray="2 4" />  
</g>  
<polyline fill="none" stroke="`#b34700`" stroke-width="2.5" points="70,250 135,230 200,214 265,201 330,191 395,183 460,176 525,171 590,167" />  
<polyline fill="none" stroke="`#0b5fa5`" stroke-width="2.5" points="70,250 135,190 200,154 265,132 330,119 395,112 460,107 525,104 590,102" />  
<g stroke="#222" stroke-width="1.2">  
<path d="M625,50 L625,100" /><path d="M675,50 L675,150" />  
</g>  
<g font-family="sans-serif" font-size="13" fill="#222">  
<text x="80" y="42">target 100 °C</text>  
<text x="420" y="92" fill="`#0b5fa5`">K = 3 rests at 80</text>  
<text x="420" y="142" fill="`#b34700`">K = 1 rests at 60</text>  
<text x="630" y="80">gap 20</text>  
<text x="680" y="125">gap</text><text x="680" y="141">40</text>  
<text x="40" y="255">20</text><text x="40" y="155">60</text><text x="40" y="105">80</text><text x="36" y="55">100</text>  
<text x="70" y="268">0</text><text x="326" y="268">4</text><text x="586" y="268">8</text>  
<text x="300" y="285">step</text>  
<text x="8" y="20">°C</text>  
</g>  
</svg>

> [!question] Faded example: your turn with K = 7  
> Start at 20 °C.
>
> 1. Fill in steps 1 and 2.
> 2. Find the resting temperature. Try resting errors until heating equals leak.

> [!check]- Answer & Why  
> **Step 1:** error 80, power 560 W, heating 56, leak 0, new temperature **76 °C**.
>
> **Step 2:** error 24, power 168 W, heating 16.8, leak 5.6, new temperature **87.2 °C**.
>
> **Rest:** an error of 10 gives 70 W, so heating is 7. The temperature is then 90 °C, the rise is 70, and the leak is 7. They match, so it rests at **90 °C**.
>
> **Why:** more watts per degree means a smaller error can pay for the leak. It also means a much bigger power demand at the start (560 W against 80 W at K = 1).

#### Comparing the three gains

| Gain K (W per °C) | Rests at | Remaining gap | Distance to resting point left after each step | Steps to cover 95% of the trip |
| --- | --- | --- | --- | --- |
| 1 | 60 °C | 40 °C | × 0.8 | 14 |
| 3 | 80 °C | 20 °C | × 0.6 | 6 |
| 7 | 90 °C | 10 °C | × 0.2 | 2 |

#### Abstract: the rule underneath

With target $r$, reading $y$, power $u$ and gain $K$:

$$
e = r - y \qquad u = K \times e
$$

The plate is at rest when power in equals power leaking out. Let $L$ be the leak in watts per degree, and $D$ the target's height above room temperature. At rest the plate sits $D - e$ degrees above the room, so:

$$
K \times e = L \times (D - e) \quad\Rightarrow\quad e_{\text{rest}} = \frac{L \times D}{K + L}
$$

For our plate, $L = 1$ and $D = 80$, so the gap is $80 / (K + 1)$. A larger $K$ shrinks the gap, but no finite $K$ makes it zero.

---

### First-Principles Mechanism & Misconceptions

#### Why the gap remains

A proportional controller makes power **only out of error**. No error means no power. A plate that leaks needs power just to stay where it is, so it must keep some error. Textbooks call this leftover the **steady-state error**.

Picture filling a leaking bucket, where you pour faster the farther the water is below a painted line.

<!-- tapestry-visual:start id=ch06.it01.v1 -->
![A leaking bucket fed by a hose, with the water resting below a painted target line and equal streams entering and leaving.](Attachments/ch06_it01_v1.jpg)
*The level rests where pouring matches leaking, which is below the line.*
<!-- tapestry-visual:end id=ch06.it01.v1 -->

Water level stands for temperature, pour rate for heater power, the hole for heat loss, and the painted line for the target. The analogy breaks in the detail of the leak: a real bucket's outflow does not grow in direct proportion to water height, while our plate's leak does grow in proportion to its rise.

#### Misconception 1: "The controller knows the right setting in advance"

> [!question] Predict  
> The K = 3 loop is resting at 80 °C with 60 W. A fan doubles the leak. The controller is not told about the fan. What happens to the power?

> [!check]- Answer & Why  
> **Refute:** the controller needs no knowledge of the fan. The plate cools, the error grows, and the same multiplication produces more power. It comes to rest at **68 °C with 96 W** (error 32 °C).
>
> **Repair:** a proportional controller does not look up or work out the correct wattage. It reacts to the error in front of it. The final power is where the loop *ends up*, and it may still leave the plate short of target.

#### Misconception 2: "Turning up the gain always improves control"

> [!question] Predict  
> The sensor has come partly unstuck and now reads **20 °C low**. Which gain leaves the *real* plate closer to 100 °C: K = 3 or K = 7?

> [!check]- Answer & Why  
> **Refute:** K = 3 does. The controller only sees the reading, so it behaves as if the target were 120 °C.
>
> - At K = 3, the real temperature rests at **95 °C** (5 °C low).
> - At K = 7, it rests at **107.5 °C** (7.5 °C high).
>
> **Repair:** higher gain pulls the *reading* closer to the target. If the reading is biased, the real plate follows the bias. At K = 3, the usual gap happened to hide part of the sensor fault.

Sensor scatter is another cost. If a reading jitters by 1 °C, the power jitters by 1 W at K = 1 and by 7 W at K = 7, because the controller multiplies the scatter along with the real error.

#### Where this table stops applying

- The resting formula says where the plate sits **if it comes to rest**. It does not promise that every gain gets there smoothly.
- This unit tests gains only up to 7. Do not assume the same pattern continues for much larger ones.
- The table assumes a current reading and a heater that can deliver the requested power. A pitch that omits these conditions has not shown that its gain will work.

---

### Contrasting Cases

Ask two questions: **Is the result measured? Does that measurement change the action?** A loop is closed only if both answers are yes.

| Case | Measured? | Changes the action? | Verdict |
| --- | --- | --- | --- |
| Person adjusting a shower by feel | Yes | Yes | Closed loop, run by a human |
| Oven thermostat | Yes | Yes | Closed loop. Many simple ones switch fully on or off, so they are not proportional |
| Toaster with a timer | No | No | Open loop, although automatic |
| **Non-example:** fixed-power plate with a temperature logger | Yes | No | Open loop. Recording is not controlling |

"Automatic" and "closed loop" are separate properties. A person can close a loop, and a fully automatic machine can run open loop.

#### Is closed always better?

| Controller | Normal resting temp | With the fan | Change caused by fan |
| --- | --- | --- | --- |
| Open loop, fixed 80 W | 100 °C | 60 °C | 40 °C |
| Closed, K = 1 | 60 °C | 46.7 °C | 13.3 °C |
| Closed, K = 3 | 80 °C | 68 °C | 12 °C |
| Closed, K = 7 | 90 °C | 82.2 °C | 7.8 °C |

Feedback makes the result **move less** when conditions change. It does not guarantee the result is **closer to target**. The weak K = 1 loop is worse than the fixed knob both with and without the fan.

---

### Exit Check

Answer from memory before opening each one.

> [!question] 1. Mechanism recall  
> In two or three sentences, explain why a proportional-only heating loop rests below its target.

> [!check]- Answer & Why  
> The controller's power is gain × error, so zero error means zero power. A leaking plate needs power to hold its temperature. It therefore rests where the leftover error is just large enough to produce the power that replaces the leak.

> [!question] 2. Discrimination  
> Classify each as open or closed loop:
>
> - (a) An etching machine removes material for a fixed 60 seconds.
> - (b) A pump's speed is continually set from a chamber's pressure gauge.
> - (c) A wall screen shows chamber pressure while the pump runs at a fixed speed.

> [!check]- Answer & Why
>
> - (a) **Open:** the timer does not check how much material was removed.
> - (b) **Closed:** the measured pressure changes the pump's action.
> - (c) **Open:** there is a measurement, but it never reaches the pump. If a person watched the screen and adjusted the pump, that person would close the loop.

> [!question] 3. Novel transfer  
> A wafer-cleaning liquid bath should be at 60 °C in a 20 °C room. It needs 5 W per degree above the room. A vendor offers a proportional controller with K = 15 W per °C and says: "Raise the gain to 35 and you will hit 60 °C exactly, whatever sensor you use."
>
> Assume the bath settles at both gains. Find the resting temperature for each, then judge the claim.

> [!check]- Answer & Why  
> Here $L = 5$ and $D = 40$, so $L \times D = 200$.
>
> - K = 15: gap = 200 / 20 = **10 °C**, so it rests at 50 °C.
> - K = 35: gap = 200 / 40 = **5 °C**, so it rests at 55 °C.
>
> **The claim is false on both counts.** Raising the gain halves the gap but does not remove it. A biased sensor also shifts the real temperature, because the loop acts on the reading. You would ask for evidence that the bath settles at gain 35, that the heater can supply the starting demand (35 × 40 = 1,400 W), and how accurate the sensor is.

> [!question] 4. Spiral link: the heater that chased static  
> In the bath above, K = 35 and the sensor reading scatters by about 0.5 °C. How much does the power scatter? What would averaging 4 readings do, and what would it cost or fail to fix?

> [!check]- Answer & Why  
> The power scatters by about 35 × 0.5 = **17.5 W**. For independent random noise, averaging 4 readings cuts the scatter by $\sqrt{4} = 2$, to 0.25 °C, so the power scatter falls to about **8.75 W**.
>
> The cost is filter lag: the average responds late to real changes. It also does nothing for bias, because a constant offset survives averaging.

---

### Retention Anchors

**Primitives**

- **Error** = target − reading.
- **Open loop:** the action ignores the result. **Closed loop:** the measured result changes the action.
- **Proportional action:** action = gain × error.

**Causal edges**

- Higher gain → more action per degree → faster approach and smaller resting gap (within the range tested here).
- A leaking system + proportional-only action → a gap must remain to produce the holding power.
- Higher gain → sensor scatter is passed to the heater more strongly.
- Biased sensor → the loop steers the reading, so the real value is off.

**Refuted beliefs**

- ✗ "The controller knows the right setting." ✓ It reacts to the error it sees.
- ✗ "More gain is always better." ✓ It cannot correct a false reading, and it amplifies scatter.
- ✗ "Closed loop means on target." ✓ It means less sensitive to upsets, which is a different promise.

## The scalding shower: delay breeds oscillation

## The scalding shower: delay breeds oscillation

### Advance Organizer

**Where you are.** You can already describe a feedback loop. This unit asks what happens when the loop's information arrives **late**.

**Refreshers.**

- *Measure, compare, act:* a feedback loop reads a value, compares it with a target, and makes a correction.
- *Smoothing costs time:* averaging readings reduces noise, but the average trails behind what is happening now.
- *Blind spots between samples:* what happens between two readings can be missed or misread.

**Problem solved.** A controller with a sensible rule and an accurate sensor can still swing wildly. By the end, you will be able to work through such a loop by hand and say whether it **settles**, **keeps swinging** or **runs away**.

> [!question] Entry Prediction  
> Your shower is at 30 °C and you want 38 °C. Every 4 seconds you feel the water and turn the tap to correct **the whole error you feel**. A long pipe means each change takes 8 seconds to reach you. Your skin reads the temperature perfectly. What happens?
>
> A) You land on 38 °C and stay there.  
> B) You overshoot once, then settle.  
> C) You swing between too hot and too cold indefinitely.

> [!check]- Answer & Why  
> **C**, in this simplified shower. You keep correcting an error that you have *already* corrected, because the correction is still in the pipe. The same thing then happens in the cold direction. You will trace it beat by beat below.

---

### Concrete-to-Abstract Model

#### The grounded case

You feel cool water, so you turn the tap hotter. Nothing changes. You turn it further. Still cool. Then the first adjustment arrives, followed closely by the second, and you are scalded.

The stretch between **making a change** and **sensing its first effect** is called **dead time**, or loop delay. During dead time you learn nothing about what you just did.

This differs from a slow response. A slow oven starts warming right away but takes a while to finish. With dead time, **nothing at all** shows up until the wait is over.

<!-- tapestry-visual:start id=ch06.it02.v1 -->
![A bather under cool water turns the tap hotter while hot water from an earlier turn is still travelling through a long pipe toward the showerhead.](Attachments/ch06_it02_v1.jpg)
*The fix is already on its way, but the bather can only feel the past.*
<!-- tapestry-visual:end id=ch06.it02.v1 -->

**How the picture maps to control.** The bather's skin is the sensor. The tap hand is the controller. **Hot water in transit** is every move already made but not yet measured. The **long pipe** creates the dead time.

**Where the picture breaks.** A real pipe mixes water and absorbs heat, so the change arrives smeared out, not as a sharp front. Here we pretend it arrives as a clean block, which keeps the arithmetic easy.

#### The rules of the model

Time moves in **beats**: one feel and one tap move per beat (here, 4 seconds). We describe the tap by the temperature of the water it is *now sending into the pipe*.

Let $D$ be the number of beats between a move and feeling it. Here $D = 8 \div 4 = 2$.

Each beat:

1. **Feel** the water. It is what the tap sent $D$ beats ago.
2. **Find the error:** $38 - \text{felt temperature}$.
3. **Move the tap** from where it is now by $G \times \text{error}$.

$G$ is the **gain**, or how hard you react. With $G = 1$ you correct the whole error. With $G = 0.5$ you correct half of it. The numbers are illustrative.

#### The structure

```mermaid
flowchart LR
    T["Target 38 °C"] --> C["Compare: target minus felt"]
    C --> M["Move tap by gain × error"]
    M --> P["Pipe: wait D beats (dead time)"]
    P --> S["Skin feels old water"]
    S --> C
```

#### The invariant

Write $F_n$ for the temperature felt at beat $n$, $S_n$ for the tap setting chosen at beat $n$, and $T$ for the target:

$$
F_n = S_{n-D}
$$

$$
S_n = S_{n-1} + G\,(T - F_n)
$$

In words: **you act on an old result, and add the new move on top of moves you have not yet felt.**

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: $D = 2$, $G = 1$

The tap has been at 30 °C for a long time, so the pipe is full of 30 °C water.

| Beat | You feel | Error | Tap move | New setting | Why it matters |
| --- | --- | --- | --- | --- | --- |
| 1 | 30 | +8 | +8 | 38 | Correct move |
| 2 | 30 | +8 | +8 | **46** | Beat 1's fix has not arrived, so you fix it twice |
| 3 | **38** | 0 | 0 | 46 | Feels perfect, but 46 is in the pipe |
| 4 | **46** | −8 | −8 | 38 | Scalded |
| 5 | 46 | −8 | −8 | **30** | Same double correction, downward |
| 6 | 38 | 0 | 0 | 30 | Feels perfect again, but 30 is coming |
| 7 | 30 | +8 | +8 | 38 | Back where beat 1 started |

The felt temperature goes 30, 30, 38, 46, 46, 38, then repeats every 6 beats.

Going past the target is called **overshoot**. Swinging back and forth around the target repeatedly is **oscillation**.

Look at beat 3. Being on target *right now* does not mean the loop is finished, because what is in the pipe decides what happens next.

#### Same gain, different delay

Keep $G = 1$ and change only $D$:

| Beat | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $D=1$ | 30 | 38 | 38 | 38 | 38 | 38 | 38 | 38 | 38 | 38 | 38 |
| $D=2$ | 30 | 30 | 38 | 46 | 46 | 38 | 30 | 30 | 38 | 46 | 46 |
| $D=3$ | 30 | 30 | 30 | 38 | 46 | 54 | 54 | 46 | 30 | 14 | 6 |

Here $D=1$ means you feel each move by your very next check. The rule that is perfect there swings forever at $D=2$. At $D=3$ the swings **grow**. Growing swings are called **instability**.

#### Misconception 1: "Reacting harder makes up for a slow response"

Keep $D = 2$ and change only the gain:

| Gain | Felt temperature, beats 1 to 10 | Verdict |
| --- | --- | --- |
| 0.25 | 30, 30, 32, 34, 35.5, 36.5, 37.1, 37.5, 37.7, 37.8 | Settles, no overshoot |
| 0.5 | 30, 30, 34, 38, 40, 40, 39, 38, 37.5, 37.5 | Settles after shrinking swings |
| 1 | 30, 30, 38, 46, 46, 38, 30, 30, 38, 46 | Keeps swinging |
| 1.5 | 30, 30, 42, 54, 48, 24, 9, 30, 73.5, 85.5 | Runs away |

A harder reaction cannot shorten the pipe. Your first change still takes $D$ beats to arrive. What a higher gain does is **load more correction into the pipe** while you wait.

Gain is still useful. A very low gain is safe but sluggish. The point is that there is a **ceiling**, and longer dead time lowers it.

For this shower model only:

| Dead time $D$ | Gain that keeps swinging forever | Below it | Above it |
| --- | --- | --- | --- |
| 1 beat | 2 | Settles | Runs away |
| 2 beats | 1 | Settles | Runs away |
| 3 beats | about 0.62 | Settles | Runs away |

The exact numbers change with the system and the control rule. The general lesson carries over: added delay usually means you must react more gently.

**How to judge a trace by hand:** measure how far each peak is from the target, then compare peaks on the same side over at least two full swings.

- **Shrinking** peaks mean it settles.
- **Equal** peaks mean it keeps swinging.
- **Growing** peaks mean it runs away.

#### Faded step: your turn with $D = 3$, $G = 0.5$

> [!question] Complete beats 7 to 10, then give a verdict  
> The pipe starts full of 30 °C water. Remember that $F_n$ is the setting from **3** beats earlier.
>
| Beat | You feel | Error | Tap move | New setting |
| --- | --- | --- | --- | --- |
| 1 | 30 | +8 | +4 | 34 |
| 2 | 30 | +8 | +4 | 38 |
| 3 | 30 | +8 | +4 | 42 |
| 4 | 34 | +4 | +2 | 44 |
| 5 | 38 | 0 | 0 | 44 |
| 6 | 42 | −4 | −2 | 42 |
| 7 | ? | ? | ? | ? |
| 8 | ? | ? | ? | ? |
| 9 | ? | ? | ? | ? |
| 10 | ? | ? | ? | ? |
>
> Later in the run, the felt temperature bottoms out at 33.5 °C (beat 13) and next peaks at 41.25 °C (beat 18). The first hot peak was 44 °C. Does the loop settle?

> [!check]- Answer & Why
>
| Beat | You feel | Error | Tap move | New setting |
| --- | --- | --- | --- | --- |
| 7 | 44 | −6 | −3 | 39 |
| 8 | 44 | −6 | −3 | 36 |
| 9 | 42 | −4 | −2 | 34 |
| 10 | 39 | −1 | −0.5 | 33.5 |
>
> **It settles, slowly.** The distances from 38 °C are +6, then −4.5, then +3.25. The hot peaks shrink from 6 to 3.25. The gain of 0.5 is below the ceiling of about 0.62, but close enough that the swings die out gradually.

#### Misconception 2: "Oscillation always means a faulty sensor"

In every trace above, the sensor was **perfect**. Each reading was exactly the water touching your skin. It was true information about an old decision.

A bad sensor *can* cause swinging, so oscillation does not clear the sensor either. A useful test is to **stop adjusting**, which opens the loop:

| What happens with the tap held still | What it suggests |
| --- | --- |
| Temperature goes steady once the pipe flushes through | The loop was creating the swings |
| Swings continue | Look elsewhere, such as the water supply or the sensor |

> [!question] Blind-spot check  
> In the worked example ($D=2$, $G=1$), a data logger records the felt temperature only at beats 3, 9, 15 and so on. What does its chart show?

> [!check]- Answer & Why  
> A **flat line at exactly 38 °C**. The swing repeats every 6 beats and the logger samples every 6 beats, so it catches the same point each time. A chart that looks perfect can hide a loop that never settles. Check the sampling interval before trusting a calm trend.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In three or four sentences, explain to a colleague how an accurate sensor and a sensible correction rule can still produce growing swings.

> [!check]- Answer & Why  
> A good answer links these steps:
>
> 1. A move takes time to show up at the sensor.
> 2. During that wait, the controller still reads the old error and corrects it again.
> 3. The extra corrections arrive later and push the value past the target.
> 4. The same stacking happens in reverse, and if the gain is too high for the delay, each swing is bigger than the last.
>
> An answer that only says "the system is slow" is incomplete. The key is that **moves already made are invisible while new ones are added**.

> [!question] 2. Judge an automation pitch  
> A chemical cleaning bath in a chip factory has its concentration corrected by a pump. A change takes **60 s** to show at the sensor. An operator checks every **2 minutes**, corrects the whole error, and it works well. A vendor says: "Our automation makes that same full correction every **10 seconds**, so it is 12 times more responsive."
>
> Assume the bath behaves like the shower model. What do you predict, and what would you ask for?

> [!check]- Answer & Why  
> **Predict runaway swings.**
>
> - The operator checks every 120 s, so a 60 s effect is visible by the next check: $D = 1$. A gain of 1 is ideal there.
> - At 10 s checks, $D = 60 \div 10 = 6$ beats.
> - The ceiling is already about 0.62 at $D=3$, and longer delay lowers it further. A gain of 1 is far above it.
>
> **Ask for:** a much lower gain, or a wait long enough to see each correction before making the next, or a shorter dead time (for example, a sensor closer to where the chemical is added). Then ask for a trial trace showing that the swings shrink.
>
> The operator's patience was doing real work. Automating the action without respecting the delay removes it.

> [!question] 3. The "noisy sensor" fix  
> A heater loop behaves like our $D=2$, $G=1$ case and keeps swinging. An engineer blames a jittery sensor and makes the controller use the **average of the last two readings**. Start as before, with all earlier values at 30 and a target of 38. Work out the tap (heater) setting for beats 1 to 5. Do you expect the change to help?

> [!check]- Answer & Why
>
| Beat | New reading | Average used | Move | New setting |
| --- | --- | --- | --- | --- |
| 1 | 30 | 30 | +8 | 38 |
| 2 | 30 | 30 | +8 | 46 |
| 3 | 38 | 34 | +4 | 50 |
| 4 | 46 | 42 | −4 | 46 |
| 5 | 50 | 48 | −10 | 36 |
>
> **It makes things worse.** Continuing the trace, the reading peaks at 50, falls to 23, then climbs to 56.25. The hot-side distance from target grows from 12 to 18.25.
>
> Averaging adds **lateness** inside a loop that was already on the edge. If noise really is a problem and you need smoothing, expect to lower the gain too.

---

### Retention Anchors

**Core primitives**

- **Dead time:** the wait between a change and its first visible effect.
- **Overshoot:** going past the target.
- **Oscillation:** repeated swinging around the target.
- **Instability:** swings that grow instead of shrinking.

**Causal edges**

- Dead time → the controller acts on old information → corrections stack up → overshoot.
- Higher gain → more correction loaded during the wait → bigger swings.
- Longer dead time → lower gain ceiling.
- More smoothing inside the loop → more lateness → possible loss of stability.

**Boundary conditions**

- Delay alone does not doom a loop. A gentle enough gain still settles this model.
- The limits of 2, 1 and 0.62 belong to this shower model, not to every machine.
- "On target now" is not "settled". Ask what is still in the pipe.
- A flat sampled chart can hide a swing.

**One-line recall:** *When the pipe is long, turn gently and wait.*

## Noise, memory and hard limits

## Noise, memory and hard limits

### Advance Organizer

You have a feedback loop with **proportional action**, meaning the correction is the error multiplied by a gain. You also know that dead time can make that loop overshoot and oscillate.

This unit adds two terms that controllers often use and one physical limit they all face:

| New idea | Problem it addresses | What can go wrong |
| --- | --- | --- |
| Memory of past error | A leftover gap that never closes | A huge stored demand |
| Reaction to the rate of change | Braking before overshoot | Reacting to sensor noise |
| Hardware limits | Every heater and valve has a maximum | Calculation and reality separate |

This matters when judging a factory-automation pitch. "Our controller is more advanced" says nothing about how noisy the sensor is or how hard the equipment can push.

**The toy system used throughout.** A plate bakes wafers at a target of 100 °C.

- Heater power of 40% exactly replaces the heat the plate loses.
- Between one sensor reading and the next, the temperature changes by 0.2 °C for every 1% of power above or below 40%.
- The proportional gain is 4.5% power per °C of error.

This is deliberately simplified. A real plate loses more heat as it gets hotter.

> [!question] Entry Prediction  
> Commit to both answers before reading on.
>
> 1. The plate is truly steady at 100 °C, but the sensor jitters by up to 0.3 °C either way. You add a term that reacts to each change between readings. Does the valve feeding the heat get calmer, stay the same, or get jumpier?
> 2. A cold plate starts up using a controller that adds up past error. When it first reaches 100 °C, is the heater off, near 40%, or still at full power?

> [!check]- Answer & Why
>
> 1. **Jumpier.** The term cannot tell a real temperature change from a jitter. It reacts to both.
> 2. **Still at full power** in the example below. During the long warm-up, the controller stored a large total of past error, and that total does not vanish when the error reaches zero.

### Intuition to Formalism

#### Story 1: the gap that will not close

With proportional action alone, power is $4.5 \times \text{error}$. At zero error the heater gets zero power, but the plate needs 40% to stay hot. So it cannot rest at the target.

It rests where the error is large enough to produce 40%:

$$
4.5 \times e = 40 \quad\Rightarrow\quad e \approx 8.9\ ^\circ\text{C}
$$

The plate sits near 91.1 °C indefinitely.

**The fix: give the controller a memory.** At every reading, add the current error to a running total, and include that total in the power. This is **integral action**. Here each 1 °C of error adds 1% power to the memory per reading.

**Worked example.** Start at the resting point with an empty memory.

| Reading | Temp (°C) | Error | Memory (%) | Proportional part (%) | Total power (%) |
| --- | --- | --- | --- | --- | --- |
| 1 | 91.1 | 8.9 | 8.9 | 40.0 | 48.9 |
| 2 | 92.9 | 7.1 | 8.9 + 7.1 = 16.0 | 32.0 | 48.0 |
| 3 | 94.5 | 5.5 | 16.0 + 5.5 = 21.5 | 24.8 | 46.3 |
| 4 | 95.7 | 4.3 | 21.5 + 4.3 = 25.8 | 19.1 | 44.9 |
| Much later | 100.0 | 0 | 40 | 0 | **40** |

Why each step happens:

1. Total power is above 40%, so the plate warms.
2. Warming shrinks the error, so the proportional part shrinks.
3. The error is still positive, so the memory keeps growing.
4. At zero error the memory stops changing and holds the 40% by itself.

#### Story 2: the valve that chatters

Now suppose warm liquid heats the plate through a valve, and a 40% opening (held by the memory) keeps it at 100 °C.

As a brake against overshoot, you add **derivative action**: react to the *change per reading*. If the temperature is rising, close the valve a little early. Here the strength is 20% of opening per °C of change.

**Worked example.** The true temperature never leaves 100.0 °C. Only the readings jitter. The small changes in the memory are ignored to keep the arithmetic clear.

| Reading (°C) | Change since last | Proportional part (%) | Derivative part (%) | Valve command (%) |
| --- | --- | --- | --- | --- |
| 100.0 | (start) | 0 | 0 | 40 |
| 100.3 | +0.3 | −1.35 | −6 | 32.65 |
| 99.7 | −0.6 | +1.35 | +12 | 53.35 |
| 100.2 | +0.5 | −0.9 | −10 | 29.1 |
| 99.8 | −0.4 | +0.9 | +8 | 48.9 |

Without the derivative part, the command stays between 38.65% and 41.35%. With it, the command swings between 29.1% and 53.35%, about nine times as wide. That rapid, pointless opening and closing is **chatter**. It wears the valve and can disturb a temperature that was fine.

> [!question] Faded example: your turn  
> A gas valve controller has derivative strength 30% per unit of change. Successive pressure readings are 50.0, 50.2, 49.9 and 50.1, while the true pressure is constant. Find the three derivative parts, using the rule "rising reading means close the valve".

> [!check]- Answer & Why  
> The changes are +0.2, −0.3 and +0.2, so the derivative parts are **−6%, +9% and −6%**.
>
> *Why:* the valve is told to move by up to 15 percentage points between readings although the pressure did nothing. Subtracting two noisy readings removes the steady true value and leaves the difference between two doses of noise.

#### Story 3: the heater that cannot obey

The **actuator** is the part that physically acts: a heater, valve or motor. It has a floor and a ceiling. Our heater delivers 0% to 100%, whatever the controller calculates. Sitting at either limit is called **saturation**.

**Worked example.** Cold start at 20 °C with memory switched on from the beginning.

| Reading | Temp (°C) | Memory (%) | Power calculated (%) | Power delivered (%) |
| --- | --- | --- | --- | --- |
| 1 | 20 | 80 | 440 | 100 |
| 3 | 44 | 204 | 456 | 100 |
| 5 | 68 | 280 | 424 | 100 |
| 7 | 92 | 308 | 344 | 100 |
| 8 | **104** | 304 | 286 | **100** |
| 10 | 128 | 260 | 134 | 100 |
| 11 | **140** | 220 | 40 | 40 |

The memory reached 308% although holding the target needs only 40%. Past 100 °C the error turns negative and the memory starts to fall, but from so high that the heater stays at full power for several more readings. The plate peaks 40 °C too hot.

This stored excess is **windup**.

**The fix (called anti-windup):** skip any addition to the memory that would push the request further past a limit the actuator has already reached or would exceed.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 360" role="img" aria-label="Cold-start temperature with windup compared with frozen memory (svg_diagram)" font-family="sans-serif" font-size="12">  
<title>Cold start: windup versus frozen memory (svg_diagram)</title>  
<text x="60" y="20" fill="currentColor" font-size="14">Cold start: windup vs frozen memory (svg_diagram)</text>  
<line x1="60" y1="40" x2="60" y2="310" stroke="currentColor" />  
<line x1="60" y1="310" x2="610" y2="310" stroke="currentColor" />  
<line x1="60" y1="130" x2="610" y2="130" stroke="currentColor" stroke-dasharray="5 5" opacity="0.6" />  
<text x="68" y="123" fill="currentColor">target 100 °C</text>  
<text x="52" y="62" fill="currentColor" text-anchor="end">140</text>  
<text x="52" y="134" fill="currentColor" text-anchor="end">100</text>  
<text x="52" y="278" fill="currentColor" text-anchor="end">20</text>  
<polyline points="60,274 102,252.4 144,230.8 186,209.2 228,187.6 270,166 312,144.4 354,122.8 396,101.2 438,79.6 480,58 522,58 564,72.4 606,85.4" fill="none" stroke="`#d9534f`" stroke-width="3" />  
<polyline points="60,274 102,252.4 144,230.8 186,209.2 228,187.6 270,166 312,148 354,142.6 396,139.5 438,137.4 480,135.6 522,134.3 564,133.2 606,132.5" fill="none" stroke="`#3b82c4`" stroke-width="3" />  
<text x="501" y="47" fill="`#d9534f`" text-anchor="middle">windup: peak 140 °C</text>  
<text x="490" y="160" fill="`#3b82c4`" text-anchor="middle">frozen memory</text>  
<text x="130" y="82" fill="currentColor">past target, heater still 100%</text>  
<line x1="300" y1="87" x2="350" y2="119" stroke="currentColor" />  
<text x="60" y="328" fill="currentColor" text-anchor="middle">1</text>  
<text x="312" y="328" fill="currentColor" text-anchor="middle">7</text>  
<text x="606" y="328" fill="currentColor" text-anchor="middle">14</text>  
<text x="335" y="348" fill="currentColor" text-anchor="middle">reading number (temperature in °C)</text>  
</svg>

With the memory frozen during the pinned stretch, the same plate approaches 100 °C from below without crossing it.

> [!question] Faded example: your turn  
> A pump's memory starts at 30% and adds 2% per unit of error per reading. The pump is pinned at 100% for five readings with errors 20, 16, 12, 8 and 4.
>
> 1. What is the memory afterwards without protection?
> 2. What does the controller calculate when the error reaches zero and stays there?
> 3. How much total negative error, summed over readings, would return the memory to 30%?

> [!check]- Answer & Why
>
> 1. $30 + 2 \times (20+16+12+8+4) = 150\%$.
> 2. The proportional part is zero and the memory is unchanged, so it calculates **150%** and the pump still delivers 100%.
> 3. $(150 - 30) / 2 = 60$ units, exactly the positive total that built it up.
>
> *Why:* memory moves only when the error is nonzero. It can be paid down only by error of the opposite sign, which means overshooting.

#### The general rule

```mermaid
flowchart LR
    T["Target"] --> E["Error = target - reading"]
    E --> P["Proportional: error now"]
    E --> I["Integral: memory of error"]
    S["Sensor reading + noise"] --> E
    S --> D["Derivative: change per reading"]
    P --> SUM["Calculated output"]
    I --> SUM
    D --> SUM
    SUM --> L["Actuator limits"]
    L --> PL["Plate or chamber"]
    PL --> S
    L -. "at a limit: stop adding" .-> I
```

In symbols, with $r$ for the reading and $K_p, K_i, K_d$ for the three strengths:

$$
I_{\text{new}} = I_{\text{old}} + K_i e
$$

$$
u_{\text{calculated}} = K_p e + I_{\text{new}} - K_d\,(r_{\text{new}} - r_{\text{old}})
$$

$$
u_{\text{delivered}} = u_{\text{calculated}} \text{ held within } [u_{\text{min}},\, u_{\text{max}}]
$$

A controller using all three terms is commonly called **PID** (proportional, integral, derivative).

### First-Principles Mechanism & Misconceptions

#### Why each effect happens

**Memory removes the gap** because any lasting error keeps changing the memory, which keeps changing the power. A stable loop can only come to rest when the error is zero. This has conditions:

- The target must be physically reachable. If holding it needs 110% power, the gap remains and the memory grows.
- The loop drives the *reading* to the target. A sensor with a +2 °C bias leaves the true temperature 2 °C low.

**Derivative action amplifies noise** because a real change needs time to build up, while fresh noise arrives with every reading. Suppose the true temperature rises 0.5 °C per second, and noise is independent from reading to reading:

| Time between readings | Real change | Largest noise jump |
| --- | --- | --- |
| 1 s | 0.5 °C | 0.6 °C |
| 0.1 s | 0.05 °C | 0.6 °C (12 times the real change) |

A moving-average filter quiets this. With a 5-reading average, the largest change falls from 0.6 to $0.6/5 = 0.12$ °C. The price is that the average runs about 2 readings behind, so the brake arrives late.

**Windup happens** because the memory behaves as though its requests are being carried out. Raising a request from 100% to 456% changes nothing at the plate, but it changes what must be undone later.

#### Misconception 1: more terms always means better control

> [!question] Predict  
> A supplier upgrades a proportional controller to all three terms and changes nothing else. The sensor is noisy and the plate often starts cold. Is performance certain to improve?

> [!check]- Answer & Why  
> **Refute:** no. The derivative term widened our valve swing about ninefold, and the unprotected memory caused a 40 °C overshoot.
>
> **Repair:** each term buys something and charges something.
>
| Term | Buys | Charges |
| --- | --- | --- |
| Proportional | Immediate response | Can leave a gap; high gain with delay oscillates |
| Integral | Closes a lasting gap | Windup; stale history can add to oscillation |
| Derivative | Earlier braking | Amplifies noise; filtering adds lag |
>
> Keep a term only if its benefit exceeds its cost on *this* sensor, delay and actuator.

#### Misconception 2: the equipment delivers whatever is calculated

> [!question] Predict  
> The controller's screen shows a request of 456%. A colleague says, "Good, it is heating about 4.5 times as hard as full power." What is happening at the plate?

> [!check]- Answer & Why  
> **Refute:** the plate receives 100%. A request of 456% and a request of 101% heat it identically.
>
> **Repair:** record calculated and delivered output separately. A persistent difference means the loop has lost its ability to push harder, and any memory needs protection. Limits also work downward: a heater at 0% cannot actively cool. Valves and motors can have speed limits too, so a command may arrive later than calculated.

### Contrasting Cases

| Case | What you see | Cause | First thing to try |
| --- | --- | --- | --- |
| **A.** Flow valve twitches while the flow is steady | Fast, irregular moves that follow reading jumps | Derivative action on noise | Reduce or remove the derivative term, or filter and accept lag |
| **B.** Furnace warms for an hour at full power, then runs far past target | One large overshoot after a long saturation | Windup | Stop adding to memory at the limit |
| **Non-example 1.** Shower temperature swings hot and cold at a steady rhythm | The *true* temperature oscillates slowly | Dead time with strong reaction | Lower the gain or shorten the delay |
| **Non-example 2.** Proportional-only heater runs at 100% during warm-up, then eases off | Saturation, with no stored debt | No memory, so no windup | Nothing needed for windup; the leftover gap remains |

The last row separates two ideas that are easy to merge. **Saturation** is the hardware being at its limit. **Windup** is memory continuing to grow while it is there.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Why can a controller with memory hold 40% power at zero error, and why can that same property cause overshoot?

> [!check]- Answer & Why  
> The memory keeps the sum of past errors, and zero error adds nothing and removes nothing. That lets it hold the needed power. If the sum grew too large while the actuator was pinned, it also persists at zero error and can be reduced only by error on the other side of the target.

> [!question] 2. Discrimination  
> Which mechanism do you suspect in each?  
> (i) After a chamber door is left open for ten minutes and then shut, pressure dives well below its target.  
> (ii) A valve buzzes, and the buzzing stops when the derivative term is switched off.  
> (iii) Temperature settles 6 °C low under proportional-only control.

> [!check]- Answer & Why  
> (i) **Windup.** With the door open the target was unreachable, so the actuator sat at its limit while memory accumulated.  
> (ii) **Noise amplified by derivative action.** Removing the term removes the symptom.  
> (iii) **Proportional leftover gap.** A nonzero error is needed to produce the holding output.

> [!question] 3. Novel transfer  
> A pitch says: "Our upgrade adds integral and derivative action to your liquid-level control, guaranteeing tighter control." The tank's surface is choppy, and the supply valve is often fully open during heavy demand. What do you ask before believing it?

> [!check]- Answer & Why
>
> - **How large are reading-to-reading jumps compared with real level changes?** Choppiness can make derivative action chatter the valve.
> - **What happens to the memory while the valve is fully open?** Without protection, the tank may overfill once demand drops.
> - **What filtering is used, and how much delay does it add?**
> - **What was measured, against which baseline, under which demand conditions?** "Tighter" needs a metric, and a quiet test tank would expose neither failure.

> [!question] 4. Spiral link  
> In the chattering-valve example, someone proposes a 9-reading moving average. Find the largest derivative part, using a largest raw jump of 0.6 °C and strength 20. What is the lag, and why should that worry you?

> [!check]- Answer & Why  
> The largest averaged change is $0.6/9 \approx 0.067$ °C, so the derivative part is at most about **1.3%**, down from 12%. The lag is about $(9-1)/2 = 4$ readings.
>
> *Why worry:* the term was added to act early. As with the heater that chased static, smoothing calms the response, but smoothing costs time, and extra delay in a feedback loop can breed oscillation.

### Retention Anchors

**Primitives**

- **Integral action:** a running total of error. It can hold an output when the error is zero.
- **Derivative action:** a response to change per reading. It brakes early and is sensitive to noise.
- **Saturation:** the actuator is at its floor or ceiling.
- **Windup:** memory grows while extra requests cannot be delivered.

**Causal edges**

- Lasting error → memory keeps changing → gap closes, if the target is reachable.
- Noisy readings → large differences → derivative action → chatter.
- Filtering → less chatter → more lag → later braking.
- Saturation + unprotected memory → windup → delayed release → overshoot.

**Refuted**

- "More terms are always better." Each term adds its own failure mode.
- "The equipment does what the calculation says." Only within its physical limits.

## When correcting makes things worse

## When correcting makes things worse

### Advance Organizer

A chip factory (a "fab") repeats the same steps on wafer after wafer, and no two results come out exactly alike. The tempting response is to measure each result and correct the machine. This unit shows when that helps, when it does harm, and what to do instead.

You need two earlier ideas:

- **Fab metrology:** we measure wafers between process steps, often only a sample of them, using instruments ("gauges") that have their own errors.
- **The scalding shower:** when a correction takes effect or is observed late, acting hard on what you see can cause overshoot and oscillation.

The new problem is that correction can backfire **even with no delay at all**.

> [!question] Entry Prediction  
> A machine lays down a thin film with a target thickness of 100 nm. Its results scatter randomly around 100, with no trend and no shift. An engineer proposes: "After every wafer, move the setting by exactly the opposite of the last miss."
>
> Will the scatter (a) shrink, (b) stay the same, or (c) grow? Write down your reason.

> [!check]- Answer & Why  
> **(c) It grows.** The last miss was random, so it says nothing about the next one. Moving the setting does not cancel the next random miss. It adds a second source of error on top of it.

### Concrete-to-Abstract Model

#### A grounded case: eight wafers

The film machine has a random miss on each wafer. The numbers below are made up to keep the arithmetic easy. Both columns face **the same random misses**.

- **Leave it alone:** result = 100 + random miss.
- **Fully correct:** result = 100 + setting shift + random miss. After each wafer, subtract that wafer's miss from the setting shift.

| Wafer | Random miss (nm) | Left alone (nm) | Setting shift (nm) | Fully corrected (nm) |
| --- | --- | --- | --- | --- |
| 1 | +2 | 102 | 0 | 102 |
| 2 | +1 | 101 | −2 | 99 |
| 3 | −1 | 99 | −1 | 98 |
| 4 | +1 | 101 | +1 | 102 |
| 5 | −2 | 98 | −1 | 97 |
| 6 | −1 | 99 | +2 | 101 |
| 7 | −1 | 99 | +1 | 100 |
| 8 | +1 | 101 | +1 | 102 |

To compare spread, square each miss from 100, average the squares, then take the square root. Call the result the **typical miss**.

|  | Sum of squared misses | Average | Typical miss |
| --- | --- | --- | --- |
| Left alone | 14 | 14 ÷ 8 = 1.75 | about 1.32 nm |
| Fully corrected | 27 | 27 ÷ 8 = 3.375 | about 1.84 nm |

The "helpful" correction made the typical miss about 40% larger.

#### Why it happens

Look at wafer 5. Wafer 4 came out 1 nm thick, so the setting was lowered. Wafer 5's own random miss happened to be −2 nm. The two added up to a 3 nm miss.

With full correction, each result's miss equals **this wafer's random miss minus the previous one**. You are now exposed to two random draws instead of one. For independent draws, the average squared misses add, so over a long run the average doubles. The typical miss grows by a factor of $\sqrt{2} \approx 1.41$.

This is **tampering**: adjusting a process in response to random noise, which adds variation. The quality expert W. Edwards Deming used this word and demonstrated the effect by dropping marbles through a funnel onto a target.

Earlier you saw that averaging independent noise **steadies** a result. Tampering does the reverse: it stacks one noise draw onto another.

#### When there is a real change

Leaving things alone is not always right. Suppose a replaced part suddenly pushes every film 4 nm thick. That is a **shift**, and it will persist until something corrects it.

You can correct just a fraction of each miss. That fraction is the **gain**. With the random noise removed so you can see the recovery:

| Gain | Miss on successive wafers after the shift (nm) | Spread on pure noise (typical miss, compared with leaving alone) |
| --- | --- | --- |
| 0 (leave alone) | 4, 4, 4, 4 | ×1.00 |
| 0.2 | 4, 3.2, 2.56, 2.05 | ×1.05 |
| 0.5 | 4, 2, 1, 0.5 | ×1.15 |
| 1 (full) | 4, 0, 0, 0 | ×1.41 |

The last column is a standard result for independent noise with no delay: the average squared miss is multiplied by $2/(2-\text{gain})$.

A small gain chases noise less but recovers more slowly. It is the same bargain as with a moving average: smoothing costs time.

#### Two places to measure

So far you measured the **result** and reacted. That is feedback. If you can measure a cause **before** it affects the result, you can adjust in advance. That is **feedforward**.

```mermaid
flowchart LR
    IN["Incoming wafer"] --> PRE["Measure BEFORE the step"]
    PRE --> P["Process step"]
    P --> POST["Measure AFTER the step"]
    PRE -. "feedforward: set this wafer's recipe" .-> P
    POST -. "feedback: nudge a later recipe" .-> P
```

Think of hearing a toilet flush and turning the shower knob before the water turns hot. The mapping is: flush = incoming disturbance, knob = machine setting. The analogy breaks in one way: in a fab you must also know **how much** to turn, as a number.

**The invariant:** act only on information that says something about what will happen next.

### Worked → Faded Practice + Misconception Repair

#### Worked example: feedforward plus batch-to-batch adjustment

A polishing step grinds down a film until it is flat and thin enough. The target thickness left behind is 100 nm. A **recipe** is the list of machine settings; here the setting that matters is polishing time.

**Batch-to-batch recipe adjustment** (also called run-to-run control) means updating the recipe between batches of wafers, using measurements from earlier batches.

**Step 1: Feedforward.** The incoming film measures 164 nm, and the assumed removal rate is 2 nm per second.

$$
\text{time} = \frac{\text{incoming} - \text{target}}{\text{rate}} = \frac{164 - 100}{2} = 32 \text{ s}
$$

*Why:* incoming thickness varies and can be seen before polishing, so each batch gets its own time.

**Step 2: Check the result.** The batch averages 106.4 nm, which is 6.4 nm too thick.

*Why:* feedforward never looks at the output, so only this later measurement can reveal that its assumption was off.

**Step 3: Find the rate that actually occurred.**

$$
\frac{164 - 106.4}{32} = 1.8 \text{ nm/s}
$$

*Why:* the polishing pad has worn, so it removes material more slowly.

**Step 4: Update only halfway (gain 0.5).**

$$
\text{new rate} = 2 + 0.5 \times (1.8 - 2) = 1.9 \text{ nm/s}
$$

*Why:* one batch average still contains some noise. A half step follows a real change without swallowing all of that noise.

**Step 5: Feedforward again.** The next batch arrives at 157 nm, so time = 57 ÷ 1.9 = 30 s. At the true rate of 1.8, it ends at 157 − 54 = **103 nm**. The miss has fallen from 6.4 to 3 nm.

> [!question] Faded step 1: do the next update  
> The last batch came in at 157 nm, was polished for 30 s and ended at 103 nm. Using gain 0.5, update the rate (currently 1.9). The next batch arrives at 155.5 nm. What time do you set? If the true rate is still 1.8, where does it end?

> [!check]- Answer & Why  
> Observed rate = (157 − 103) ÷ 30 = 1.8 nm/s.  
> New rate = 1.9 + 0.5 × (1.8 − 1.9) = 1.85 nm/s.  
> Time = (155.5 − 100) ÷ 1.85 = 30 s.  
> Result = 155.5 − (1.8 × 30) = **101.5 nm**.
>
> *Why it works:* feedforward handles the incoming thickness, while feedback gradually learns the slow change in the machine. Each covers something the other misses.

> [!question] Faded step 2: half correction on pure noise  
> Return to the eight-wafer table and use gain 0.5. Wafer 1 misses by +2, so the setting shift for wafer 2 is −1. Wafer 2 therefore misses by 0. Find the misses for wafers 3, 4 and 5 (random misses: −1, +1, −2). Is wafer 5 better or worse than with no correction?

> [!check]- Answer & Why
>
| Wafer | Setting shift | Random miss | Total miss |
| --- | --- | --- | --- |
| 3 | −1 (unchanged, since wafer 2 missed by 0) | −1 | −2 |
| 4 | −1 − 0.5 × (−2) = 0 | +1 | +1 |
| 5 | 0 − 0.5 × (+1) = −0.5 | −2 | −2.5 |
>
> Wafer 5 is **worse** than the −2 it would have had alone. Half correction still tampers, only less than full correction. Over all eight wafers the average squared miss is about 2.39, between 1.75 (left alone) and 3.375 (full).

#### Misconception 1: "Correcting every deviation always reduces variation"

The eight-wafer run is a counterexample. Correction removes variation only when a miss **predicts** later misses, as with a shift or a slow drift.

This applies to a person turning a knob as much as to an automated controller. What matters is the rule being followed. Automating a bad rule just applies it more often.

To tell a shift from noise, look for a pattern. If misses are independent and equally likely to be high or low, the chance that six particular wafers in a row all land on one side is:

$$
2 \times \left(\tfrac{1}{2}\right)^6 = \tfrac{1}{32} \approx 3\%
$$

Such a run is a reasonable signal to investigate, though not proof. If you keep watching thousands of wafers, some false alarms will still occur.

#### Misconception 2: "The newest measurement should drive the action, however old or noisy"

**Old:** suppose each result arrives one wafer late, and the 4 nm shift occurs. The newest number you have does not yet reflect your latest adjustment.

| Gain | Miss on wafers 1 to 7 (nm, noise removed) |
| --- | --- |
| 1 | 4, 4, 0, −4, −4, 0, 4 |
| 0.5 | 4, 4, 2, 0, −1, −1, −0.5 |

Full correction keeps counting the same error twice and cycles without settling. Half correction overshoots slightly and then dies away.

**Noisy:** the gauge can be wrong even when the wafer is fine. Acting on that reading moves a good process away from target. Averaging several readings helps with errors that differ between readings. It cannot remove an error they all share.

#### Choosing what to do

```mermaid
flowchart TD
    A["A source of variation"] --> B{"Measurable before it acts, with known effect?"}
    B -- "Yes, and gauge error is smaller than the real variation" --> F["Feedforward"]
    B -- "No" --> C{"Does a miss persist into later results?"}
    C -- "No: looks like random scatter" --> L["Leave the setting alone"]
    C -- "Yes: shift or drift" --> D["Feedback with partial gain; lower it if data are late or noisy"]
```

Apply this to **each source separately**, because one machine can need all three answers. "Leave it alone" means do not move the setting. If the random scatter is too wide, you have to improve the machine or the process itself.

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> A machine produces exactly 100 nm every time, but its gauge has a random error of typically 1 nm. A controller fully corrects every reading. What happens to the **actual** films, and why?

> [!check]- Answer & Why  
> The actual films go from no variation to a typical miss of about 1 nm.
>
> The causal chain is: the gauge errs → the controller treats the error as real → it moves the setting by the opposite amount → the next film is made wrong by that amount.
>
> The controller has copied the gauge's noise into the product. A smaller gain would copy less of it. With a truly constant process, the right gain is zero.

> [!question] Judge an automation pitch  
> A vendor says: "Our system eliminates variation by correcting 100% of the latest measured error after every wafer." You learn that:
>
> - Results arrive after three more wafers have been processed.
> - Incoming thickness varies by typically 5 nm, and can be measured beforehand with a 1 nm gauge error.
> - The removal rate drifts slowly.
> - There is also random wafer-to-wafer scatter.
>
> What would you challenge, what would you propose, and what evidence would you ask for?

> [!check]- Answer & Why  
> **Challenge:** "Eliminates variation" is unsupported. Fully correcting random scatter is tampering. Full correction on data three wafers old invites overshoot and oscillation, because the same error gets corrected repeatedly before the effect of the first correction is seen.
>
> **Propose, source by source:**
>
> - **Incoming thickness:** use feedforward. The gauge error (1 nm) is much smaller than the real variation (5 nm). If the removal rate is right, this source's effect on the result falls from about 5 nm to about 1 nm.
> - **Rate drift:** use batch-to-batch feedback on an average of several results, with partial gain.
> - **Random scatter:** do not chase it.
>
> **Evidence to request:** a trial in volume production, comparing output spread with the controller on and off, under matching conditions and measured the same way. Ask for the baseline too: beating a badly tampering operator is a much weaker claim than beating a well-run process. A lab demo with instant measurements would not answer the delay problem.

### Retention Anchors

**Core primitives**

- **Tampering:** adjusting in response to random noise, which widens the spread.
- **Feedforward:** measure a cause before it acts and compensate in advance.
- **Batch-to-batch recipe adjustment:** use earlier batches' results to update the recipe for later ones.

**Causal edges**

- Full correction of independent noise → two noise draws per result → average squared miss doubles → typical miss grows about 1.41 times.
- Lower gain → less noise copied into the product → slower recovery from real shifts.
- Late data + high gain → repeated correction of the same error → oscillation.
- Noisy gauge + aggressive action → gauge noise becomes product variation.

**Boundary conditions**

- "Leave it alone" is right for random scatter, and wrong for a persistent shift or drift.
- Feedforward cannot catch what it does not measure, and it inherits errors in its pre-measurement and assumed effect.
- Before trusting any correction rule, ask: **does this measurement tell me something about what comes next?**

## A model is a simplified stand-in

## A model is a simplified stand-in

### Advance Organizer

A control loop **measures, compares and acts**. To act *ahead* of a problem, as feedforward does, or to choose hardware before building it, you also need to **predict**. Predictions come from models.

You have already used one: the yield curve. It worked until defects stopped landing independently and started clustering or following the design.

The problem this unit solves: a roadmap or factory pitch says, "Our model matches the data." What has that shown?

Three ideas answer it:

- **Physical model and its assumptions:** an equation based on cause and effect, plus the simplifications that make it usable.
- **Calibration:** choosing the model's adjustable numbers so it matches some measurements.
- **Validation on unseen conditions:** testing the tuned model, unchanged, on cases that were not used to tune it.

> [!question] Entry Prediction  
> An engineer tunes a chip temperature model using one measurement at 36 watts (W). It then predicts the temperature at 72 W *exactly*. At 128 W it predicts 96 °C, and the chip must stay below 100 °C.
>
> Would you approve running the chip at 128 W? Commit to yes or no, and name your reason.

> [!check]- Answer & Why  
> Not on this evidence. The exact match at 72 W shows the model works there. It does not show that whatever the model ignores will stay small at 128 W, where the chip is much hotter. Keep your answer in mind for the measurements below.

### Intuition to Formalism (Concreteness Fading)

#### The concrete case: a chip under a cooler

A chip sits under a metal cooler in 25 °C air. The **workload power** is the electrical power spent doing calculations. It turns into heat, and you set it by choosing how hard the chip works.

You know that temperature rise equals power times thermal resistance. So the model is:

$$
T_{chip} = T_{air} + P_{workload} \times R
$$

Here $R$ is the thermal resistance in °C per watt. The equation is short because it assumes things:

| Assumption | In plain words |
| --- | --- |
| Temperature has settled | We read it after it stops climbing |
| Workload is the only heat source | Nothing else adds meaningful power |
| $R$ stays fixed | The cooler removes heat the same way at every load |
| Air stays at 25 °C | The surroundings do not warm up |

#### Worked example: tune, then test

**Step 1: Calibrate.** At 36 W the chip settles at 45 °C. The only unknown is $R$, so rearrange:

$$
R = \frac{45 - 25}{36} = 0.556 \text{ °C/W}
$$

*Why:* the equation gives the shape of the relationship, and the measurement supplies the number for this particular setup.

**Step 2: Set the pass mark before testing.** Accept a miss of up to 3 °C. *Why:* if you choose the limit after seeing the result, you can always choose one that passes.

**Step 3: Freeze $R$ and predict a new case.** At 72 W:

$$
T = 25 + 72 \times 0.556 = 65 \text{ °C}
$$

**Step 4: Compare.** The measurement is 65 °C, so the model passes. *Why this counts:* the 72 W reading played no part in choosing $R$, so the model could have missed it.

> [!question] Faded Example: your turn  
> Keep $R = 20/36$. The chip is measured at **85 °C at 104 W** and **105 °C at 128 W**. For each load, find the prediction, the miss and the verdict (limit: 3 °C). What would have happened if you had trusted the 128 W prediction?

> [!check]- Answer & Why
>
| Workload | Model predicts | Measured | Miss | Verdict |
| --- | --- | --- | --- | --- |
| 104 W | 82.8 °C | 85 °C | 2.2 °C low | Pass |
| 128 W | 96.1 °C | 105 °C | 8.9 °C low | **Fail** |
>
> The model said 128 W was safely under 100 °C, but the chip exceeded the limit. The error is in the dangerous direction: the real chip is hotter than predicted. The 104 W miss is still a pass, although it hints that a gap is opening.

#### The picture

**Model line versus measurements (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 300" width="100%" role="img" aria-label="The straight model line passes through the measurements at 36 and 72 watts, falls slightly below at 104 watts and far below at 128 watts, where the measurement exceeds the 100 degree limit." font-family="sans-serif" font-size="12" fill="currentColor">  
<line x1="60" y1="260" x2="480" y2="260" stroke="currentColor" />  
<line x1="60" y1="260" x2="60" y2="25" stroke="currentColor" />  
<line x1="60" y1="57" x2="480" y2="57" stroke="`#e03131`" stroke-dasharray="6 4" />  
<text x="68" y="50">100 °C limit</text>  
<line x1="60" y1="260" x2="460" y2="49.5" stroke="`#1c7ed6`" stroke-width="2.5" />  
<line x1="425.7" y1="67.6" x2="425.7" y2="43.5" stroke="`#e8590c`" stroke-width="2" stroke-dasharray="3 3" />  
<circle cx="162.9" cy="205.9" r="6" fill="`#e8590c`" />  
<circle cx="265.7" cy="151.8" r="6" fill="`#e8590c`" />  
<circle cx="357.1" cy="97.6" r="6" fill="`#e8590c`" />  
<circle cx="425.7" cy="43.5" r="6" fill="`#e8590c`" />  
<text x="172" y="224">tuned here</text>  
<text x="190" y="145">checked: match</text>  
<text x="434" y="84">miss 8.9 °C</text>  
<text x="318" y="150">blue: model</text>  
<text x="318" y="167">dots: measured</text>  
<text x="154" y="276">36</text>  
<text x="259" y="276">72</text>  
<text x="348" y="276">104</text>  
<text x="416" y="276">128</text>  
<text x="34" y="210">45</text>  
<text x="34" y="156">65</text>  
<text x="34" y="102">85</text>  
<text x="28" y="48">105</text>  
<text x="210" y="295">Workload power (W)</text>  
<text x="14" y="18">Chip temperature (°C)</text>  
</svg>

#### The general rule

```mermaid
flowchart TD
    A["Write the model and list its assumptions"] --> B["Calibrate: tune numbers on some data"]
    B --> C["Freeze the numbers and set a pass mark"]
    C --> D["Validate: predict cases not used in tuning"]
    D --> E{"Miss within pass mark?"}
    E -->|Yes| F["Support for similar conditions only"]
    E -->|No| G["Question the assumptions"]
    G --> A
```

**The invariant:** a passed test supports a model *for conditions like the ones tested, to the accuracy tested*. An effect that was weak or hidden during the test has not really been tested.

### First-Principles Mechanism & Misconceptions

#### Why the straight line broke

Transistors leak current even when they are not switching, and **leakage grows as they get hotter**. That creates a self-reinforcing loop:

**more heat → higher temperature → more leakage → more heat**

The second assumption in the table, "workload is the only heat source," was false. In this illustrative chip, leakage doubles every 20 °C (real rates vary), and the cooler's true $R$ is 0.5 °C/W:

| Workload | Leakage | Total heat | Rise = total × 0.5 | Leakage ÷ workload |
| --- | --- | --- | --- | --- |
| 36 W | 4 W | 40 W | 20 °C | 1/9 |
| 72 W | 8 W | 80 W | 40 °C | 1/9 |
| 104 W | 16 W | 120 W | 60 °C | about 1/6.5 |
| 128 W | 32 W | 160 W | 80 °C | 1/4 |

Two lessons come out of this table.

1. **The tuned number absorbed the neglected effect.** The fitted 0.556 is not the cooler's real resistance. It is 0.5 inflated by one ninth to cover the leakage.
2. **The 72 W test could not expose this.** Leakage was the same fraction of workload as at 36 W, so the inflated $R$ covered it perfectly. At 128 W the fraction is much larger.

> [!question] Misconception 1: predict, then judge  
> A colleague says, "The model matched 36 W and 72 W perfectly, so it is proven correct." What is wrong with this?

> [!check]- Answer & Why  
> **Refute:** the model has a false assumption (no leakage) and a wrong value of $R$, yet it matched both points. One of those matches was guaranteed, because 36 W was used to choose $R$.
>
> **Repair:** say "it predicted 72 W within 3 °C." Then ask which assumption could fail at the load you care about, and test near that load.

> [!question] Misconception 2: predict, then judge  
> Your colleague now re-tunes $R$ using the 128 W reading: $R = 80/128 = 0.625$. "It matches at 128 W, so now it is validated." Predict the temperature at 72 W (measured: 65 °C).

> [!check]- Answer & Why  
> $25 + 72 \times 0.625 = 70$ °C, a 5 °C miss. The model now fails where it used to pass.
>
> **Refute:** the 128 W match was forced by tuning, so it tests nothing. Calibration *uses* data to set numbers. Validation *risks* the model on data it has not used.
>
> **Repair:** one fixed $R$ with no leakage term cannot fit both loads. Add leakage to the model, calibrate it, then validate on readings held back from tuning. More tuning cannot supply a cause that the equation leaves out.

#### Where to be careful

- **Simple can be good enough.** For decisions at 72 W and below, under similar conditions, the one-number model may do the job.
- **Sensors matter.** A noisy reading can cause a false pass or fail. Average repeated readings and set the pass mark with noise in mind.
- **Design choices get no live correction.** A feedback loop can trim a small prediction error while running. It cannot enlarge a cooler that was bought too small.

### Contrasting Cases

#### Case A: yield and the chiplet decision

A fab measures 80% yield on a 1 cm² die. Treating a 4 cm² die as four independent squares gives:

$$
0.8^4 = 0.41
$$

The 1 cm² result calibrated the model. A real batch of 4 cm² dies validates it. Suppose they yield 52% because defects cluster. The model was too pessimistic, so a pitch for splitting the large die into four chiplets would **overstate the yield gain**. The split might still pay off, but the case must be recalculated, including packaging and testing costs.

#### Case B: a stacked package

A top die draws 40 W and reads 45 °C with the die beneath it switched off. So $R = 0.5$ °C/W. With the lower die drawing 30 W, the model for the top die still says 45 °C.

If all the lower die's heat leaves through the top die, the real value is $25 + (40 + 30) \times 0.5 = 60$ °C. Testing the top die alone at more power levels would never reveal the missing neighbor.

#### Case C: the same faulty sensor twice

A sensor reads 3 °C low. You calibrate with it and validate with it. Both can look excellent while every true temperature is 3 °C higher than reported. The shared sensor is a common cause of error, so check against an independent one.

#### Non-example: not validation at all

"We adjusted the model after every run until all ten past runs matched." All ten runs shaped the numbers. This is calibration only.

| Situation | Unseen data tested? | What you may conclude |
| --- | --- | --- |
| Chip model at 72 W | Yes | Works near that case |
| Yield model on 4 cm² dies | Yes, and it failed | Revisit independence of defects |
| Stack model tested die-alone | Not with neighbor on | Nothing yet about the powered stack |
| Ten runs, all used to tune | No | It can reproduce those runs |

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain the difference between calibration and validation. Then explain how a wrong model can pass a validation test.

> [!check]- Answer & Why  
> Calibration chooses adjustable numbers using data. Validation freezes them and compares predictions with data not used in tuning. A wrong model can pass if the tuned number absorbs a neglected effect, and that effect behaves in much the same way in the test case as in the tuning case. The test then cannot tell the two apart.

> [!question] 2. Discrimination  
> Which claim reports a validation?
>
> - **A:** "Our etch model matches all 500 wafers we used to fit it."
> - **B:** "We fitted on January wafers, froze the model, and predicted March wafers on a new chip design within the agreed limit."
> - **C:** "Our model is built from real physics, so it needs no testing."

> [!check]- Answer & Why  
> **B.** The March wafers were not used in tuning and the conditions differed. A shows only fit, however many wafers there are. C confuses a sensible starting equation with a tested one, since physics-based models still rest on assumptions. Even B supports the model only for conditions like those tested.

> [!question] 3. Novel transfer: a wafer heating plate  
> Model: heater power = $k$ × (plate temperature − 25 °C).
>
> - At 125 °C the plate needs 100 W.
> - At 175 °C the model is checked: 153 W measured, pass mark ±5 W.
>
> The plate must now run at 625 °C with a 650 W heater. Very hot surfaces also **radiate** (glow away) heat, which grows much faster than the temperature gap. Find $k$ and the predicted power, then say what you expect a feedback controller to do.

> [!check]- Answer & Why  
> $k = 100/100 = 1$ W/°C. The check at 175 °C predicts 150 W, so the 3 W miss passes. At 625 °C the model predicts 600 W.
>
> Expect the real need to be **higher**, because radiation matters far more there and the model has no term for it. Whether it exceeds 650 W cannot be found from these data. If it does, the controller will drive the heater to its limit (saturation), the plate will stay below target, and accumulated error can cause windup. Test at high temperature before relying on the 50 W margin.

> [!question] 4. Novel transfer: a roadmap pitch  
> A company draws a line through its past chips: "Each step to a smaller nanometer name made chips 30% faster. So the next three steps are guaranteed." Give two objections and one test you would request.

> [!check]- Answer & Why  
> **Objections:** A node name is a product label, so it is not a physical size that determines speed. The past line is also a fit, and its conditions may have changed: voltage can no longer fall as it once did, power density limits operation, and wire delay does not improve like transistor delay. Smaller names do not guarantee proportionally faster or cheaper chips.
>
> **Test:** state the prediction first, then measure new-node circuits that include realistic wires and memory, at the same power as the old ones. Ask for cost per good die separately, since speed data says nothing about cost.

> [!question] 5. Spiral link: the yield curve as a model  
> A 0.5 cm² die yields 90%. Predict the yield of a 2 cm² die. The measured value is 55%. What should you conclude, and why is raising the defect density until the curve hits 55% not enough?

> [!check]- Answer & Why  
> Four independent 0.5 cm² pieces give $0.9^4 = 0.656$, about 66%. The measured 55% is well below that, assuming enough dies were tested to rule out chance scatter. Something may differ on the larger design, such as design-related defects, though the single number does not identify the cause.
>
> Raising the defect density is re-calibration. It forces a match at 2 cm² and may spoil the 0.5 cm² match. Investigate the assumption, revise the model, and validate on another die or batch.

### Retention Anchors

**Primitives**

- **Model** = cause-and-effect equation + assumptions.
- **Calibration** = use data to set the adjustable numbers.
- **Validation** = freeze the numbers, then test on unseen conditions against a pass mark set in advance.

**Causal edges**

- Neglected effect present during tuning → fitted number absorbs it → model can look right.
- That effect changes in size → the disguise stops working → predictions miss.
- Hotter chip → more leakage → more heat → hotter still.
- Data used for tuning → no longer an independent test.

**Refuted misconceptions**

- ~~"It fits past data, so it is proven."~~ A wrong model can fit.
- ~~"Calibrating and validating are the same."~~ One sets the numbers; the other tries to catch them failing.

**Question to carry into any pitch:** *What was tuned, what was tested without tuning, and how close were those tests to the conditions you are asking me to pay for?*

## A digital twin cannot invent missing physics

## A digital twin cannot invent missing physics

### Advance Organizer

**Where this fits.** This chapter is about closing the loop: measure a machine, compare the result with the target, and correct. This unit asks what happens when the corrections are applied to a *model* of the machine. Next, you will cross-examine a smart-control pitch without help.

**Two refreshers.**

- *When a sensor lies:* a reading can be noisy, biased or drifting, so it is evidence about the truth and can differ from it.
- *A model is a simplified stand-in:* it keeps some causes, leaves others out, and needs testing on conditions it was not tuned on.

**The problem this solves.** A vendor says, "Our system learns from live data, so it stays accurate." You need to know when that is true and when it hides a failure.

> [!question] Entry Prediction  
> A machine uses a steel arm to place small chips. An on-screen copy of the arm predicts where each chip will land. The copy knows the arm's drawing dimensions and holds one correction number, updated from camera measurements.
>
> For three months the arm has run at a steady 30 °C, and predictions have matched the camera within 2 µm. After a weekend shutdown it restarts at 20 °C. The first placements will be:
>
> - **A.** Still within 2 µm, because three months of data is a lot
> - **B.** Slightly worse, perhaps 3 µm
> - **C.** Far outside 2 µm
>
> Commit to one, with a reason.

> [!check]- Answer & Why  
> **C.** In the worked scenario below, the miss is about 60 µm. All three months of data came from a warm arm. The correction number absorbed the effect of warmth, but the copy has no idea that warmth caused it. When the warmth goes away, the correction stays.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one arm, one cause left out

A placement arm sets chiplets onto a package substrate. Each must land within **±10 µm** of its target. This allowed miss is called the **tolerance**.

The arm is 500 mm of steel at 20 °C. Steel gets slightly longer when warmed (*thermal expansion*). For this arm that is about 6 µm per °C. To keep things simple, assume the whole arm has one temperature and its length sets where the chip lands.

The factory builds a **digital twin**: a computer model of *this particular machine* that keeps being updated with live measurements from it. A model that is never updated from its machine is not a twin in this sense, although sales material sometimes uses the word loosely.

This twin contains the drawing length, 500 mm, and one stored correction. It contains **no temperature**.

In the picture below, compare the **real arm** with the **on-screen twin**. At the tuning temperature they coincide over the **target pad**. When the real arm warms, it lengthens and the twin does not. The **gap is magnified** so that you can see it.

<!-- tapestry-visual:start id=ch06.it06.v1 -->
![Two panels. Left, at 20 degrees, a real arm and its twin outline overlap with both tips on the target pad. Right, at 30 degrees, the real arm is longer and overshoots the pad while the twin outline still ends on it.](Attachments/ch06_it06_v1.jpg)
*The twin matches where it was tuned. Warmth lengthens the real arm only. The gap is greatly magnified.*
<!-- tapestry-visual:end id=ch06.it06.v1 -->

#### Representational: follow four moments

"+" means the chip lands too far out, and "−" means it lands short.

| Moment | Arm temperature | Real extra length | Twin's stored correction | Actual miss |
| --- | --- | --- | --- | --- |
| 1. Tuning | 20 °C | 0 µm | 0 µm | **0 µm** |
| 2. Warmed, before next camera check | 30 °C | +60 µm | 0 µm | **+60 µm** |
| 3. Warm, after many updates | 30 °C | +60 µm | −60 µm | **0 µm** |
| 4. Cold restart | 20 °C | 0 µm | −60 µm | **−60 µm** |

Moment 3 is the trap. The screen and the camera agree, so the twin *looks* repaired. It has only memorised "pull back 60 µm." At moment 4 that memory is wrong, and chiplets land six times outside tolerance. Each may spoil a package that also holds other known good dies.

```mermaid
flowchart LR
    G["Target position"] --> C["Command = target minus stored correction"]
    C --> R["Real arm"]
    H["Arm temperature"] --> R
    C --> M["Twin model with no temperature input"]
    R --> S["Camera measures landing"]
    M --> P["Twin predicts landing"]
    S --> D["Gap between measured and predicted"]
    P --> D
    D -->|"updates one number"| K["Stored correction"]
    K --> C
    K --> M
```

Temperature has an arrow into the real arm and **none into the twin**. The twin can notice the *result* of warmth only afterwards, through the camera.

#### Abstract: the invariant rule

Let $g = 6$ µm per °C, and let $T_{\text{tune}}$ be the temperature at which the correction was learned. Once the correction has settled:

$$
\text{miss} = g \times (T - T_{\text{tune}})
$$

At $T = T_{\text{tune}}$ the miss is zero, however much the model leaves out. That is why testing at familiar conditions cannot expose the problem.

Staying within 10 µm requires the temperature to stay within $10 \div 6 \approx 1.7$ °C of the tuning temperature.

> **Rule:** live data can adjust the numbers a model already has. It cannot, by adjusting them, add a cause the model does not have.

Two names for what went wrong:

- **Missing-mechanism error:** error from a real physical cause that the model has no place for. Here the cause is heat growth.
- **Extrapolation beyond the tested range:** using a model at conditions outside those where it was checked against reality. Here that is 20 °C for a correction learned at 30 °C.

### First-Principles Mechanism & Misconceptions

#### Why re-tuning hides the fault

One correction number can stand in for many causes: heat growth, a bent bracket, a shifted mounting. While conditions hold still, they all look identical, as "the chip lands 60 µm long." They differ only in how they respond when something changes. A shifted mounting stays put when the arm cools, while heat growth disappears.

Updates also **lag**, like a moving-average filter. Suppose each camera check removes half the remaining miss. After a sudden 60 µm change, the misses are 60, then 30, then 15, then 7.5 µm. Parts placed during the first three stages are out of tolerance.

If warming is slow compared with the camera checks, the updates keep up and the misses stay small. The twin can then run well for months, until a sudden restart exposes what it never represented.

#### The repair: represent the cause

Add a temperature sensor and a heat-growth term:

$$
\text{correction} = -\,g \times (T - 20)
$$

At 20 °C it gives 0 µm, and at 30 °C it gives −60 µm, *before* any chip misses. This is feedforward: act on a measured disturbance before it shows up as error. Live camera data can still tune $g$ and catch what remains.

The repair has limits. The arm may heat unevenly, and the temperature sensor can lie. The improved twin still needs testing on temperatures that were not used to tune it.

#### Misconception 1: "Enough live data will fix a bad model"

> [!question] Predict  
> The twin with no temperature collects a *full year* of data, all at 30 °C. How much better will it do at the cold restart?

> [!check]- Answer & Why  
> **No better.** It will still hold −60 µm and miss by 60 µm.
>
> **Refute:** more readings at 30 °C average away random noise, but none of them shows what happens at 20 °C.
>
> **Repair:** to learn how temperature matters, you need (1) temperature measured, (2) a model that can use it and (3) data in which it changes. A flexible data-fitting program can learn the relationship if it has all three. Its result still needs checking outside the temperatures it saw.

#### Misconception 2: "A lifelike 3D view means accurate predictions"

> [!question] Predict  
> The screen draws the 500 mm arm 1,000 pixels long, with realistic shine and shadows. Could you see the 60 µm error by eye if the real arm and twin were drawn at true scale?

> [!check]- Answer & Why  
> **No.** The scale is 2 pixels per mm, and 60 µm is 0.06 mm, so the gap is $0.06 \times 2 = 0.12$ pixels.
>
> **Refute:** the picture is drawn *from the model's numbers*. Better graphics display the same belief more attractively, right or wrong.
>
> **Repair:** ask for predictions recorded *before* the measurements were seen, at conditions not used for tuning, set beside what actually happened.

### Contrasting Cases

#### Case 1, fully worked: a new speed

A twin was tuned while the arm bent 4 µm each time it stopped, and its correction is 4 µm. Now each move must take half the time.

1. **Speed doubles**, because the same distance is covered in half the time.
2. **Speed must change 4 times as quickly**, because twice the speed is gained or lost in half the time.
3. **The stopping push is 4 times as large**, because push grows in proportion to how quickly a given mass changes speed.
4. **The bend is 4 times as large**, assuming the arm flexes like a simple spring: $4 \times 4 = 16$ µm.
5. **The miss is** $16 - 4 = 12$ µm, which exceeds the 10 µm tolerance.

The twin has no bending in it, so nothing warns you before the speed-up. A real arm may also vibrate, which this estimate ignores.

#### Case 2, your turn: a new load

> [!question] Faded Example  
> A different arm has 2 kg of total moving mass and bends 8 µm. Its twin stores an 8 µm correction. Bend is proportional to moving mass, and tolerance is ±10 µm.
>
> 1. A heavier tool raises the moving mass to 3 kg. What are the bend and the miss?
> 2. With that tool, each move must also take half the time. What are the bend and the miss now?

> [!check]- Answer & Why
>
> 1. Bend is $8 \times 3/2 = 12$ µm, so the miss is $12 - 8 = 4$ µm. **This passes.** Extrapolation means *unproven*, and it does not always mean failure.
> 2. Halving the time multiplies the push by 4, so bend is $12 \times 4 = 48$ µm and the miss is 40 µm. **This fails badly.** The effects of mass and speed multiply.

#### Case 3: a twin of a production line

A yield twin re-fits defect density $D$ every week using $Y = e^{-DA}$ and 1 cm² dies. Current yield is 64%. For a 4 cm² die it predicts $0.64^4 \approx 17\%$.

Trial wafers give 25%. Here the defects are clustered: several killers often pile onto the same die, leaving more large dies untouched than the simple curve expects. Weekly re-fitting at one die size never tests how yield changes with area. The error here is **pessimistic**, and could lead a company to reject a workable product.

#### Side by side, with a non-example

| Situation | What differs from the model? | Does re-tuning solve it? |
| --- | --- | --- |
| Arm warms | A cause is absent: heat growth | Only near the newly learned temperature |
| Arm speeds up | A cause is absent: bending | Only near the newly learned motion |
| Large die on yield twin | A cause is absent: clustering | Not from small-die data alone |
| **Non-example:** arm remounted 20 µm farther out | A number is wrong, and the correction has a place for it | **Yes**, and it stays right when temperature or speed changes (if those effects are otherwise handled) |

The diagnostic question is: **"If conditions change, will this learned correction still be right?"**

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Explain in two or three sentences how a twin can agree closely with live measurements and still be badly wrong tomorrow.

> [!check]- Answer & Why  
> Re-tuning folds the effect of an absent cause into an existing number. That number fits while conditions stay as they were. When speed, load, temperature or another condition changes, the real effect changes and the stored number does not follow it in advance.
>
> A full answer needs both halves: **why it fits now** and **why it stops fitting**.

> [!question] 2. Discrimination  
> Placements are checked by one camera. Classify each event, and say what re-tuning does.
>
> - **P.** The camera is bumped and now reads 15 µm too far right.
> - **Q.** A replacement gripper sits 15 µm farther out.
> - **R.** Higher speed produces a new 15 µm miss.

> [!check]- Answer & Why
>
> - **P is a lying sensor (bias).** Re-tuning shifts real chips 15 µm left until the camera reads zero. Agreement looks excellent while parts are wrong. You need an independent measurement.
> - **Q is a wrong number.** Re-tuning can fix it, because a constant correction matches a constant shift.
> - **R is a missing mechanism.** Re-tuning can cancel it at this speed, but another speed needs a different correction.
>
> The size of the miss is the same in all three, so size alone cannot identify the cause.

> [!question] 3. Novel transfer  
> A pitch says: "Our photo-realistic twin of an etch chamber matched measurements within 1% for six months on recipe A. You can therefore start recipe B, at twice the power, without trial wafers."
>
> Give your verdict and name the evidence you would require.

> [!check]- Answer & Why  
> **The claim is not supported.** Recipe B is outside the tested range. Twice the power may bring in heating or other effects that barely mattered on recipe A and may be absent from the model. The realistic graphics add no evidence.
>
> Require:
>
> - Whether the 1% compares predictions made *before* each measurement was used for re-tuning
> - Which physical causes and live inputs the model contains
> - Trial wafers on recipe B, with predictions written down first and compared with independent measurements
>
> The twin may still turn out to work. The six months do not show that it will.

> [!question] 4. Spiral link: where the yield curve breaks  
> A twin fitted on 1 cm² dies has a yield of 81%, and uses $Y = e^{-DA}$ to predict a new 4 cm² design. The new design has its own weak circuit pattern, which independently ruins 10% of dies that have no random killer defect. What does the twin predict, what really happens, and why will more small-die data not help?

> [!check]- Answer & Why  
> The twin predicts $0.81^4 \approx 43\%$. The real yield is $0.43 \times 0.90 \approx 39\%$.
>
> The small die does not contain the new weak pattern, so its data cannot reveal that failure. This time the error is **optimistic**. A simplified model can miss in either direction, and you find out by testing the new condition.

### Retention Anchors

**Primitives**

- **Digital twin:** a model of a particular physical system, updated by its live data.
- **Extrapolation:** use beyond the conditions that were tested.
- **Missing-mechanism error:** a real cause has no place in the model.

**Causal edges**

- Absent cause + steady conditions + re-tuning → the fault is hidden.
- Hidden fault + changed conditions → the stored correction can fail.
- Cause measured, represented and tested → it can be corrected *before* it produces a miss.
- Biased sensor + re-tuning → the twin agrees while the machine goes wrong.

**Refuted**

- ~~More live data fixes any model.~~ Data from one condition cannot show what happens at another.
- ~~A lifelike picture proves accuracy.~~ The picture displays what the model already believes.

**Carry this question into any pitch:** *"What did it predict correctly, before seeing the answer, under conditions like the ones you now propose?"*

## Unaided: cross-examine a smart-control pitch

## Unaided: cross-examine a smart-control pitch

### Advance Organizer

In the scalding shower, you turn the tap, the hot water takes a few seconds to arrive, you keep turning, and then you get burned. A factory controller can make the same mistake, even with clever software behind it.

**Goal:** given a new "self-optimizing twin" pitch, you can answer three questions without help. A **digital twin** here means a computer model of a machine that is updated with live data. A **self-optimizing** twin also changes the machine's settings (its **recipe**) on its own.

| Pass | New term | Plain meaning | Question to ask |
| --- | --- | --- | --- |
| 1 | **Loop delay budget** | Every wait between an error happening and its correction taking effect, added up | How late does the controller learn what it did? |
| 2 | **Validated operating range** | The conditions under which the system was actually tested and checked | Which production conditions were never tried? |
| 3 | **Safe fallback behavior** | A response decided in advance for when a sensor or model cannot be trusted | What does the machine do then? |

**Use this procedure** whenever a system measures something and then acts on the result: tool recipes, heaters, cooling, robot positioning.

**Quick refreshers**

- **Noise, memory and hard limits:** smoothing noisy readings adds delay, and a controller that accumulates error can keep pushing after its actuator (the part that acts, such as a valve) has hit its limit.
- **When correcting makes things worse:** reacting too hard, too late or to random scatter can enlarge the error.
- **Missing physics:** a twin adjusted to fit one set of conditions knows nothing about causes that were never built into it.

One more reminder: **gain** is the share of the measured error that each correction tries to remove. A gain of 0.8 aims to remove 80%.

> [!question] Entry Prediction  
> A tool lays a thin film on one wafer at a time. In a demo, a twin with gain 0.8 removed a 10 nm thickness error within three wafers. During the demo, the tool **waited** for each measurement before starting the next wafer.
>
> In production it will not wait. Two more wafers will start before each reading can change the recipe. Same software, same gain. Will the error (a) shrink as before, (b) shrink more slowly, or (c) swing and grow?

> [!check]- Answer & Why  
> **(c), it swings and grows.** While old readings still show "too thick", the controller keeps cutting, even though earlier cuts are already on their way. The total cut is too large, so the film ends up too thin, and the controller then over-corrects in the other direction. This is the shower again. The demo never tested it, because waiting for each reading removed the delay's effect.

### Conceptual Why + Worked Example

**The pitch:** "Our self-optimizing twin removed a 10 nm film error within three wafers. Switch it on in production."

#### Pass 1: Total the loop delay budget

**Why:** a correction can only use what has already been measured. Any wafer that starts before the new recipe loads is made "blind" to that reading, and a started wafer cannot be recalled.

In production, a new wafer starts every 4 minutes.

| Step after a wafer finishes | Demo | Production |
| --- | --- | --- |
| Waiting for the measuring gauge | 0 min | 5.5 min |
| Measuring | 1.5 min | 1.5 min |
| Twin computes | 0.4 min | 0.4 min |
| Recipe loads | 0.1 min | 0.1 min |
| **Total** | **2.0 min** | **7.5 min** |
| Does the tool wait? | Yes | No |
| **Blind wafers** | **0** | **2** |

For a tool that does not wait:

$$
\text{blind wafers}=\frac{\text{total delay}}{\text{time per wafer}},\ \text{rounded up} = \frac{7.5}{4}\approx 1.9 \rightarrow 2
$$

Notice that the twin's 0.4 minutes is a small part of the 7.5. A fast computer does not make a fast loop.

```mermaid
flowchart LR
    T["Tool finishes a wafer"] --> Q["Waits for the gauge<br/>5.5 min"]
    Q --> M["Gauge measures<br/>1.5 min"]
    M --> C["Twin computes correction<br/>0.4 min"]
    C --> L["New recipe loads<br/>0.1 min"]
    L --> T
    M -. "reading not believable" .-> F["Fallback: freeze proven recipe,<br/>hold wafers, raise alarm"]
    C -. "outside tested range" .-> F
```

#### Replay the corrections with the delay

**Why:** the delay total matters only through what it does to the error, so step through it. Assume for now that the twin predicts the effect of each recipe change exactly, and that there is no noise.

Each new error = previous error − 0.8 × **the error in the newest reading available**.

| Wafer | No blind wafers | Two blind wafers |
| --- | --- | --- |
| 1 | 10 | 10 |
| 2 | 10 − 0.8×10 = 2 | 10 (no reading yet) |
| 3 | 2 − 0.8×2 = 0.4 | 10 (no reading yet) |
| 4 | 0.08 | 10 − 0.8×10 = 2 (uses wafer 1) |
| 5 | about 0 | 2 − 0.8×10 = **−6** (uses wafer 2) |
| 6 | about 0 | −6 − 0.8×10 = **−14** (uses wafer 3) |
| 7 | about 0 | −14 − 0.8×2 = **−15.6** |
| 8 to 11 | about 0 | −10.8, 0.4, 12.9, **21.5** |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 340" width="100%" role="img">  
<title>Same gain, different delay (svg_diagram)</title>  
<text x="320" y="18" text-anchor="middle" font-size="14" fill="`#808080`">Same gain, different delay (svg_diagram)</text>  
<line x1="60" y1="35" x2="60" y2="280" stroke="`#808080`" />  
<line x1="60" y1="170" x2="610" y2="170" stroke="`#808080`" />  
<g font-size="11" fill="`#808080`" text-anchor="end">  
<text x="52" y="64">+20</text><text x="52" y="119">+10</text><text x="52" y="174">0</text><text x="52" y="229">−10</text><text x="52" y="284">−20</text>  
</g>  
<text x="16" y="170" font-size="11" fill="`#808080`" text-anchor="middle" transform="rotate(-90 16 170)">Thickness error (nm)</text>  
<g font-size="11" fill="`#808080`" text-anchor="middle">  
<text x="70" y="296">1</text><text x="118" y="296">2</text><text x="166" y="296">3</text><text x="214" y="296">4</text><text x="262" y="296">5</text><text x="310" y="296">6</text><text x="358" y="296">7</text><text x="406" y="296">8</text><text x="454" y="296">9</text><text x="502" y="296">10</text><text x="550" y="296">11</text><text x="598" y="296">12</text>  
<text x="334" y="311">Wafer number</text>  
</g>  
<polyline fill="none" stroke="`#2f81f7`" stroke-width="3" points="70,115 118,159 166,168 214,170 262,170 310,170 358,170 406,170 454,170 502,170 550,170 598,170" />  
<polyline fill="none" stroke="`#e5760a`" stroke-width="3" stroke-dasharray="8 5" points="70,115 118,115 166,115 214,159 262,203 310,247 358,256 406,229 454,168 502,99 550,52 598,53" />  
<line x1="90" y1="328" x2="120" y2="328" stroke="`#2f81f7`" stroke-width="3" />  
<text x="126" y="332" font-size="11" fill="`#808080`">Solid: no blind wafers (demo)</text>  
<line x1="350" y1="328" x2="380" y2="328" stroke="`#e5760a`" stroke-width="3" stroke-dasharray="8 5" />  
<text x="386" y="332" font-size="11" fill="`#808080`">Dashed: two blind wafers</text>  
</svg>

The demo was correct about what it showed. It showed nothing about the dashed line.

**Two repairs, with the reason each works:**

- **Lower the gain to 0.2.** The errors run 10, 10, 10, 8, 6, 4, 2.4, 1.2, 0.4, then dip only slightly below zero. Small steps mean that corrections still in progress cannot add up to a large overshoot.
- **Keep gain 0.8, but correct only every third wafer.** The errors run 10, 10, 10, 2, 2, 2, 0.4. Each correction is seen before the next is made.

The price of both is that wafers stay off target longer than the demo suggested.

#### Pass 2: Mark the validated operating range

**Why:** a test is evidence only about the conditions it contained. Delay is one of those conditions.

| Condition | Demo tested | Production needs | Covered? |
| --- | --- | --- | --- |
| Blind wafers | 0 | 2, more if the queue grows | No |
| Wafer type | Blank (no circuit pattern) | Several patterned products | No |
| Chamber condition | Freshly cleaned | Coating builds up between cleanings | No |
| Kind of error | One sudden 10 nm step | Steps, slow drift and noise | No |

"Not covered" does not mean "will fail". It means **nobody knows yet**.

#### Pass 3: State the safe fallback

**Why:** the controller drives the **reading** to target, not the real film. If the gauge develops a bias and reads 3 nm too thick, the twin thins the film until the screen shows zero error. The real film is then 3 nm too thin while everything looks perfect.

A fallback needs three parts:

| Fault | Trigger (how it is noticed) | Action | Condition to resume |
| --- | --- | --- | --- |
| Sensor wrong | A second, independent gauge checks every 25th wafer and disagrees by over 1.5 nm | Freeze the last verified recipe; hold wafers made since the last good check | Gauge recalibrated and agrees |
| Model wrong | Measured result misses the twin's prediction repeatedly, or total recipe change passes a set cap | Stop automatic corrections; raise an alarm; pause if the film is out of tolerance | Cause found, then twin retested |

Comparing the twin against the **same** gauge that feeds it would miss the bias. Both would share the error, which is a common-cause failure. The second gauge only checks now and then, so a fault can hide between checks. This is the blind spot between samples again.

**Verdict on the pitch:** the demo supports "stable with gain 0.8 on blank wafers, in a clean chamber, when the tool waits." It does not support switching on in production. Ask for a trial with the real queue, real products and an ageing chamber, a justified gain, and a tested fallback.

### Faded Example

**Pitch:** "Our twin keeps our polishing tool on target with gain 0.6." A polishing tool rubs a wafer's top film down to a set thickness, using a pad that slowly wears.

- The demo used a new pad, measured every wafer and waited for each result.
- Production starts a wafer every 3 minutes and does not wait.
- Only every 5th wafer is measured (5, 10, 15 and so on), and a correction is made only when a reading arrives.
- Delay: queue 9 min, measure 2 min, compute 0.3 min, load 0.2 min.

> [!question] Fill in the missing steps
>
> 1. Total delay = ____ min. Blind **wafers** after a measured wafer = ____.
> 2. Blind **corrections** (new corrections made before the last one is measured) = ____.
> 3. A sudden fault begins on wafer 6. How many wafers run with it before a corrected one starts? ____
> 4. Name two untested conditions: ____ and ____.
> 5. The gauge suddenly reports a thickness far outside anything ever seen. Trigger: given. Action: ____. Resume when: ____.

> [!check]- Answer & Why
>
> 1. 9 + 2 + 0.3 + 0.2 = **11.5 min**. 11.5 ÷ 3 ≈ 3.8, rounded up to **4 blind wafers**.
> 2. **Zero.** The next reading comes 5 wafers later, and the recipe has already changed by then. In the correction-by-correction replay, this behaves like the no-delay case, so gain 0.6 does not build up swings.
> 3. Wafers 6 to 14, so **9 wafers**. Wafers 6 to 9 go unmeasured, wafer 10 reveals the fault, and wafers 11 to 14 start before the new recipe loads. Wafer 15 is the first corrected one. A stable loop can still produce many bad wafers.
> 4. Any two of: worn pad, unmeasured wafers, queue delay, patterned products. A queue only 1 minute longer pushes the delay to 12.5 min, so wafer 15 would start on the old recipe.
> 5. **Action:** reject the reading, make no correction from it, hold the affected wafers and raise an alarm. Keep polishing only within a set wafer limit, if independent checks allow it. **Resume when:** the gauge passes a check on a sample of known thickness. Acting on an impossible reading would turn a sensor fault into a process fault.

The lesson to carry forward: **blind corrections decide whether the loop swings; blind and unmeasured wafers decide how much product is at risk.**

### Boundary Conditions & Failure Modes

**How far to trust the replay.** It assumes one setting, one reading, a fixed delay and an exact model. For that simple case only, these are the gain limits when correcting every wafer:

| Blind corrections | Errors eventually shrink only if gain is below about |
| --- | --- |
| 0 | 2 |
| 1 | 1 |
| 2 | 0.62 |
| 3 | 0.45 |

Being below the limit does not mean being well behaved. A gain close to it swings for a long time.

The procedure needs more than this table when:

- **The model is wrong.** If the tool responds 1.5 times as strongly as the twin expects, a gain of 0.8 acts like 1.2. That is stable with no delay and unstable with one blind correction. Adding live data does not supply a missing cause.
- **The delay varies.** Budget for a realistic bad day, not the average.
- **Readings are noisy.** High gain chases scatter. A moving-average filter helps, but its lag belongs in the delay budget.
- **The actuator hits a limit.** A controller that keeps accumulating error can wind up.
- **Conditions combine.** Testing a worn pad and a new product separately does not test them together.
- **"Off" or "freeze" is not safe.** Switching off cooling can cause damage, and a frozen recipe slowly goes wrong if the process drifts. State how long the fallback may run, and test the fallback itself.
- **Stable is not the same as accurate.** A biased gauge gives a calm loop at the wrong value.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A pitch says: "Our twin controls trench depth on our etching tool (it carves trenches into wafers). In testing it was stable at gain 0.5." The test waited for every result. Production corrects after every wafer, starts one every 5 minutes and does not wait. Delay: queue 12 min, measure 3 min, compute and load 1 min.
>
> 1. How many blind wafers, and what do you predict?
> 2. What was not validated?
> 3. The gauge freezes, always reporting "2 nm too deep". What happens after 10 corrections? Give a fallback.

> [!check]- Answer & Why
>
> 1. 16 min ÷ 5 = 3.2, rounded up to **4 blind wafers**. The limit is about 0.45 at three and is lower still at four, so gain 0.5 is **expected to swing and grow**. Lower the gain well below the limit and test it, or correct once every 5th wafer so each change is seen first.
> 2. The delay was not validated. Nothing stated shows that product variety, tool wear, drift or noise were tested either.
> 3. Each correction removes 0.5 × 2 = 1 nm of depth, so after 10 the trenches are **10 nm shallower**, while the screen still says "too deep". **Trigger:** identical readings repeating (real measurements scatter), or total recipe change passing a cap. **Action:** freeze the last verified recipe, hold suspect wafers, raise an alarm. **Resume:** after the gauge is checked against a known sample. The cap matters because it works even if you did not foresee the particular fault.

> [!question] Transfer: a new setting  
> "A year of winter data trained our self-optimizing twin to hold a chip-printing machine's lens at constant temperature by moving a cooling-water valve. It reads a sensor every 60 s and corrects with gain 0.9. Deploy it in June."
>
> After a reading: compute 5 s, valve moves 15 s, water reaches the lens 90 s, sensor responds 60 s.
>
> Cross-examine the pitch using all three passes.

> [!check]- Answer & Why  
> **Delay:** 5 + 15 + 90 + 60 = **170 s** before a reading can reflect the change. The readings at 60 s and 120 s are blind, and the one at 180 s is the first informed one. That is 2 blind corrections, and 0.9 is above the rough limit of 0.62. Temperature changes gradually, so this simple replay is only a screening test. It is enough to demand a proper delayed test before deployment.
>
> **Range:** winter data does not cover summer supply water. Also ask about a worn pump, a fully open valve and heavier machine use.
>
> **Fallback:** if the sensor falsely reads cold, the twin closes the valve and the lens overheats. **Trigger:** an implausible reading or disagreement with a second sensor. **Action:** move the valve to a fixed position proven safe under summer load, raise an alarm, and pause printing if temperature cannot be confirmed. **Resume:** after the sensor is verified. "Close the valve and stop controlling" would not be safe.

### Retention Anchors

**Decision triggers**

- "It worked in the demo" → ask: **did the machine wait for the measurement?**
- "Updates in seconds" → total **every** delay, not only computing time.
- "Trained on lots of data" → list the conditions that data did **not** contain.
- "Self-optimizing" → ask what happens when the sensor or the model is wrong.

**Invariants**

- More blind corrections leave less room for gain.
- A test says nothing certain about conditions it never contained.
- A controller fixes what the sensor reports, which may differ from reality.
- A fallback is a **trigger, an action and a condition to resume**.

**Error traps**

- Treating a successful demo as proof of stability in production.
- Confusing a stable loop with a correct one.
- Checking a twin only against the sensor that feeds it.
- Assuming "switch it off" is always safe.

## Chapter 6 Synthesis: Closing the Loop: Control Failures and Digital Twins

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    T["Target"] --> E["Error = target - reading"]
    S["Sensor reading"] --> E
    E --> C["Controller: proportional, integral, derivative"]
    C --> A["Actuator with floor and ceiling"]
    A --> P["Real machine"]
    P --> S

    B["Sensor bias"] -->|"loop steers a false value"| S
    N["Sensor noise"] -->|"amplified by gain and derivative"| C
    N -->|"full correction of scatter"| TM["Tampering: wider spread"]
    D["Dead time and filter lag"] -->|"old information"| O["Overshoot, oscillation, instability"]
    C -->|"high gain worsens"| O
    A -->|"saturation plus running memory"| W["Windup, then overshoot"]

    X["Measured upstream cause"] -->|"feedforward, acts early"| A

    P --> M["Model: equations plus assumptions"]
    M --> CAL["Calibrate: set the numbers"]
    CAL --> VAL["Validate: frozen numbers, unseen conditions"]
    VAL --> TW["Digital twin: model updated by live data"]
    S --> TW
    MM["Missing mechanism"] -->|"hidden by re-tuning"| TW
    TW -->|"informs, does not prove"| C

    O --> F["Fallback: trigger, action, resume condition"]
    W --> F
    B --> F
    MM --> F
```

### Side-by-Side Discrimination Table

| Confusable pair | Use or suspect A when | Use or suspect B when | Failure if confused |
| --- | --- | --- | --- |
| **Open loop** vs **closed loop** | The action follows a fixed plan and ignores the result | The measured result changes the action | A timed demo gets sold as self-correcting |
| **More gain** (A) vs **integral action** (B) | You want a faster response and the delay allows it | A steady gap must be removed and the target is reachable | Gain is raised to remove a gap, and the loop starts swinging |
| **Derivative action** (A) vs **filtering** (B) | The reading is clean and you need earlier braking | The reading is noisy and some extra lag is tolerable | Derivative causes chatter, or heavy filtering causes late braking |
| **Delay oscillation** (A) vs **windup overshoot** (B) | Corrections pile up before their effect is visible | The actuator sat at a limit while memory kept growing | Gain is cut when the memory needs protecting, or the reverse |
| **Random scatter** (A: leave it) vs **persistent shift or drift** (B: correct it) | Misses jump both ways and do not predict the next one | Misses keep the same side or move steadily | Tampering widens the spread, or a real fault is ignored |
| **Feedback** vs **feedforward** | The cause is unknown or unmeasured, so you react to the result | The cause is measurable before it acts and its effect is known | Feedback alone is late, and feedforward alone misses surprises |
| **Sensor noise** (A) vs **sensor bias** (B) | Readings scatter around a value | Readings are offset in one direction | Averaging is used to fix bias, which it cannot do |
| **Calibration** vs **validation** | You are setting the model's numbers | You are testing frozen numbers on unseen conditions | A good fit is presented as proof |
| **Stable** vs **correct** | Swings die out | The real value, checked independently, is on target | A calm chart hides a wrong product |

### Interleaved Practice Set

> [!question] Problem 1: The hotplate that "just needs more gain"  
> A wafer hotplate has a target of 100 °C and uses proportional-only control with gain 8 % power per °C. Holding the plate hot takes 40 % power (assume this stays the same over the few degrees involved). The sensor reads 2 °C **higher** than the true temperature, and its readings scatter by ±0.5 °C.
>
> 1. Where do the reading and the true temperature come to rest?
> 2. The vendor doubles the gain. What improves, what gets worse, and what stays the same?
> 3. Would adding integral action put the plate at 100 °C?

> [!check]- Answer & Why
>
> 1. Holding power = gain × error, so error = 40 / 8 = 5 °C. The **reading** rests at 95 °C and the **true** temperature at 93 °C.
> 2. At gain 16 the error is 40 / 16 = 2.5 °C, so the reading is 97.5 °C and the true value 95.5 °C.
>    - Better: the resting gap is halved.
>    - Worse: the scatter sent to the heater grows from ±4 % to ±8 % power. Any dead time now has a better chance of causing swings.
>    - Unchanged: the 2 °C bias.
> 3. No. Integral action drives the **reading** to 100 °C, which leaves the plate at 98 °C. It removes the control gap, not the measurement error. Fix the sensor by checking it against an independent reference.

> [!question] Problem 2: Two thickness logs  
> A film target is 100 nm. After every batch, an operator changes the recipe by the full size of the last miss. These logs show what each line produces **when left alone**:
>
> - Line A: 102, 98, 99, 102, 97, 101
> - Line B: 104, 103, 105, 104, 103, 105
>
> 1. What should the operator do on each line?
> 2. On Line B, suppose each result arrives only after two more batches have started, and the operator still corrects in full. Take the true shift as a steady +4 nm with no noise. What do batches 4, 5 and 6 produce?

> [!check]- Answer & Why
>
> 1. **Line A:** leave it alone and keep watching. The misses fall on both sides of target with no visible pattern. If they are independent noise, full correction makes the typical miss about 1.41 times larger.  
>    **Line B:** correct it. Every result is high, so the measurement does tell you about the next batch. A partial correction (for example half the miss, with prompt results) closes the shift while copying less noise into the product.
> 2. Batches 1, 2 and 3 all read 104, and each triggers a −4 nm correction, applied to batches 4, 5 and 6.
>    - Batch 4: 104 − 4 = **100 nm**
>    - Batch 5: 104 − 8 = **96 nm**
>    - Batch 6: 104 − 12 = **92 nm**
>
>    One error was corrected three times. Lower the gain, or account for corrections already in the pipe before adding another.

> [!question] Problem 3: The model that passed on the second try  
> A thermal model says temperature rise = k × power. At 20 W the measured rise is 10 °C, so k = 0.5. The agreed pass mark is ±1 °C. At 40 W the measured rise is 23 °C. The engineer changes k to 0.575, reports "model now matches 40 W, validated", and proposes running at 60 W.
>
> Find every problem with that claim.

> [!check]- Answer & Why
>
> - The original model predicted 20 °C at 40 W and missed by 3 °C. **It failed validation.**
> - Re-fitting k to the 40 W point turns that point into calibration data. It is no longer an independent test.
> - The new k = 0.575 gives 11.5 °C at 20 W, a 1.5 °C miss that also fails the pass mark. One straight line through zero cannot fit both points.
> - That pattern points to a missing mechanism. Leakage is a candidate: a hotter chip leaks more, which makes more heat.
> - 60 W is extrapolation. The model says 34.5 °C. If growing leakage is the cause, expect the real rise to be higher.
>
> Next step: represent the missing effect, freeze the numbers, then test at an unused condition with safe temperature limits in place.

> [!question] Problem 4: Two symptoms, one oven  
> An oven with integral action starts cold. The heater stays at 100 % for several minutes, then the temperature shoots well past target. Later, engineers add heavy averaging to quiet a noisy sensor and raise the gain to "make up for the sluggishness". The temperature now swings around target, with each swing larger than the last.
>
> Name the mechanism behind each symptom and give a fix for each.

> [!check]- Answer & Why  
> **Startup overshoot is windup.** The heater was saturated, but the running total of error kept growing. That stored memory held the heater on too long. Fix: stop or limit the integral while the actuator is at its limit.
>
> **Growing swings are instability from lag plus gain.** Averaging makes the information older, which lowers the gain ceiling, and the gain was raised at the same time. Fix: lower the gain first, then reduce the averaging or improve the sensor signal at its source.
>
> Protecting the integral does not cure the second fault, and lowering gain alone is not a reliable cure for the first.

### Novel Transfer Challenge

> [!question] The "self-optimizing" water chlorination twin  
> A vendor offers a controller for a town water plant. A pump doses chlorine at the inlet of a holding tank, and the only sensor sits at the outlet. At night-time flow, water takes 40 minutes to pass through. At morning peak it takes 15 minutes.
>
> The pitch: "Our digital twin updates every 5 seconds and re-tunes itself nightly. In a two-week demo on night-time flow, it matched the sensor within 1 %."
>
> Cross-examine the pitch. Say what can go wrong, what evidence you would demand, and what fallback you would require.

> [!check]- Answer & Why  
> **Delay**
>
> - A 5-second update does not remove a 15 to 40 minute wait for the water. High gain would stack corrections and swing the chlorine level.
> - Dead time changes with flow. A gain tuned at one flow may behave badly at another, and the longest delay sets the tightest limit.
>
> **Untested conditions**
>
> - The demo had night flow only. It says nothing certain about morning peak, rapid flow changes, dirtier incoming water after heavy rain, or temperature changes.
> - Chlorine consumed by contamination is a missing mechanism if the model has no place for it. Nightly re-tuning can hide it until conditions change.
>
> **Agreement with its own sensor**
>
> - Matching within 1 % after re-tuning on that sensor is not validation.
> - A fouled or biased sensor would make the twin agree while the water is wrong. A reading that is too low causes overdosing, and one that is too high causes underdosing.
>
> **Control design**
>
> - Flow can be measured before its effect reaches the outlet, so use it as feedforward to pace the dose. Feedback then trims what remains.
> - Pump limits mean any integral term needs windup protection.
>
> **Evidence to demand**
>
> - Freeze the model, then predict outlet chlorine during morning peak and rain events before seeing the results.
> - Set the pass mark in advance and compare against independent hand samples, not only the online sensor.
>
> **Fallback**
>
> - **Trigger:** sensor and hand sample disagree beyond the agreed limit, the signal is lost, chlorine leaves its safe band, or the pump stays at a limit.
> - **Action:** alert an operator and switch to a verified flow-paced dose with manual sampling. Switching dosing off would leave water untreated.
> - **Resume:** the cause is found, the sensor is cleaned and checked, and readings agree with hand samples over an agreed period.


# Automation on the Floor: Bottlenecks, Flexibility and People

## The factory that took robots out

## The factory that took robots out

### Advance Organizer

**Where this fits.** You have followed chips from wafer to package and watched machines sense and correct. This chapter moves to the factory floor and asks which jobs a machine should be doing at all.

**Two refreshers:**

- **Break-even (ch00.it08):** an option with a high one-time cost but a low per-unit cost wins only after enough units.
- **Measure, compare, act (ch06.it01):** a controller measures something, compares it with a target and acts to close the gap.

**The problem this solves.** A factory pitch says, "Our robot does this job, so we can remove the person." You need to predict whether the robot will cope with the thousandth awkward part, and what each failure will cost.

**Words you need first:**

- A **station** is one spot on a production line where one job gets done.
- **Rigid automation** is a machine that repeats a planned motion and assumes each part arrives the way the plan expects.
- A **battery pack** is the large box of battery cells in an electric car.
- A **fiberglass mat** is a soft, fluffy sheet of very thin glass threads.

> [!question] Entry Prediction  
> A factory wants robots for three jobs:
>
> - **A:** tighten a bolt that always sits in the same hole of a steel frame.
> - **B:** lift a soft fiberglass mat from a pile and lay it flat on a battery pack.
> - **C:** fit whichever of 30 optional trim pieces this customer ordered.
>
> Which jobs will give a rigid robot trouble? Would a stronger, more precise arm fix them? Write your answer before opening.

> [!check]- Answer & Why  
> **B and C** are the likely trouble. In B, the part's *shape* changes every time it is picked up. In C, *which part* and *which motion* change from car to car.
>
> A stronger or more precise arm helps with neither. Precision means returning to the same point accurately, and the difficulty here is that the right point keeps moving. A is easy because nothing that matters changes.

### Intuition to Formalism

#### Concrete: the fluff robot

In April 2018, during a troubled ramp-up of the Model 3 car, Tesla's chief executive Elon Musk publicly said that too much automation had been a mistake, and that the mistake was his. [Fortune](https://www.fortune.com/2018/04/13/tesla-elon-musk-robot-human-model-3/)

His clearest example came in May. A robot used a camera system to find and pick up fiberglass, place it on the battery packs and bond it there. It often failed to pick the material up, or set it down in a random place. Musk's view was that human hands are far better at this than machines. [elon musk says a fluff bot showed him the folly of teslas quest for a fully automated car factory +2](https://qz.com/1268647/elon-musk-says-a-fluff-bot-showed-him-the-folly-of-teslas-quest-for-a-fully-automated-car-factory)

The story has a twist. Tesla tested the car with and without the mat, found no difference in cabin noise, and dropped both the part and the robot. [incidentdatabase](https://incidentdatabase.ai/reports/428)

The picture below is an illustration of this kind of failure, not a reconstruction of Tesla's station. On the left, find the slumped edge and the missed grip. On the right, watch what the person's hands do about the same problem.

<!-- tapestry-visual:start id=ch07.it01.v1 -->
![Left, a stopped robot gripper closes on empty space beside a slumped insulation mat, next to a dashed outline of its expected position. Right, a worker smooths a similar mat flat onto a battery pack with both hands.](Attachments/ch07_it01_v1.webp)
*The robot acts on where the mat should be. The person acts on where it is.*
<!-- tapestry-visual:end id=ch07.it01.v1 -->

#### Representational: three ideas with names

**Task variability** is how much the job changes from one unit to the next in ways that change the motion needed.

**Exception handling** is everything that happens when a unit falls outside what the normal routine can deal with: noticing it, deciding what to do, fixing it and restarting.

**Automation reversal** is taking an automated job back out, by handing it to people, simplifying it or deleting it.

```mermaid
flowchart TD
    A[Next part arrives] --> B{Within what the routine expects?}
    B -- Yes --> C[Fixed motion succeeds]
    B -- No --> D{Does the machine notice?}
    D -- Yes --> E[Station stops and calls for help]
    E --> F[Person clears, fixes, restarts]
    D -- No --> G[Bad unit moves on]
    G --> H[Later rework or scrap]
```

Follow the "No" branch. Variability creates exceptions, and each exception costs something. The quiet branch, where nothing notices, can cost the most.

#### Abstract: put exceptions into break-even

| Symbol | Meaning |
| --- | --- |
| $N$ | number of units made |
| $F_r, F_p$ | one-time cost for the robot option and the person option |
| $v_r$ | robot's running cost per unit when all goes well |
| $c_p$ | person's cost per unit, including their own mistakes |
| $e$ | exception rate: fraction of units where the robot needs rescue |
| $R$ | cost of one rescue |

If 3 units in 100 need rescue, $e = 0.03$. Averaged over all units, rescues add $e \times R$ to each one.

$$
\text{Robot total} = F_r + N(v_r + eR)
$$

$$
\text{Person total} = F_p + N c_p
$$

Setting the totals equal gives the break-even volume:

$$
N^* = \frac{F_r - F_p}{c_p - v_r - eR}
$$

**The invariant rule:** when the robot costs more up front, it can win only if $v_r + eR < c_p$. If rescues push its per-unit cost up to the person's or above, **no volume will ever save it**.

The exception rate where the answer changes (the flip point) is:

$$
e^* = \frac{c_p - v_r}{R}
$$

#### Worked example: the mat station

All figures here are invented for teaching. They are not Tesla's.

The robot costs $400,000 to install and $0.50 per pack to run. A person's bench and tools cost $10,000, and the person costs $2.50 per pack. One rescue costs $40 in technician time and waiting.

**Case 1: 1 rescue in 100 packs.**

1. **Price the exceptions first,** because they are part of every unit's real cost: $0.01 \times 40 = 0.40$.
2. **Find the robot's true per-unit cost:** $0.50 + 0.40 = 0.90$.
3. **Find what it saves per pack,** since only this saving can repay the extra installation cost: $2.50 - 0.90 = 1.60$.
4. **Divide the extra one-time cost by the saving:** $390{,}000 / 1.60 = 243{,}750$ packs.

The robot wins beyond 243,750 packs.

**Case 2: 8 rescues in 100 packs.**

1. Exception cost: $0.08 \times 40 = 3.20$.
2. Robot per-unit cost: $0.50 + 3.20 = 3.70$.
3. Saving: $2.50 - 3.70 = -1.20$.

The robot **loses on every pack**, on top of costing more to install. More volume makes things worse. The flip point is $(2.50 - 0.50)/40 = 0.05$, or 5 rescues in 100.

#### Your turn: a faded example

> [!question] Finish the calculation  
> A robot presses a soft rubber seal into a frame. It costs $200,000 to install and $0.20 per unit to run. The person option costs $8,000 to set up and $1.20 per unit. A rescue costs $25, and 2 units in 100 need one.
>
> Given: exception cost per unit is $0.02 \times 25 = 0.50$, so the robot's per-unit cost is $0.70$.
>
> **You produce:** the saving per unit, the break-even volume and the flip-point exception rate.

> [!check]- Answer & Why
>
> - **Saving:** $1.20 - 0.70 = 0.50$ per unit.
> - **Break-even:** $(200{,}000 - 8{,}000)/0.50 = 384{,}000$ units.
> - **Flip point:** $(1.20 - 0.20)/25 = 0.04$, or 4 in 100.
>
> The robot currently has only 2 rescues per 100 of spare room. A softer batch of rubber that doubled the exception rate would erase the whole saving.

### First-Principles Mechanism & Misconceptions

#### Why variability defeats a fixed motion

A rigid robot's routine contains decisions made **in advance**: grip here, move there, press this hard. Each decision rests on an assumption about the part. A steel bracket keeps its shape, so the assumptions stay true. A soft mat folds differently every time it is lifted, so the list of possible shapes has no practical end. The Tesla robot's grip could not adapt the way human fingers can. [livescience](https://www.livescience.com/62492-elon-musk-flufferbot-fails.html)

A person decides **at the moment of contact**. They see the fold, feel the slip and shift their grip, without anyone having listed that fold beforehand. That is why the extra cost of one more odd shape is often only a second or two of attention.

There are four ways to attack a variability problem:

| Move | What it does | Mat example |
| --- | --- | --- |
| Remove the variation | Make each unit arrive the same way | Stiffen the mat with a backing |
| Cope with it | Better sensing, gripping and rules | Camera and gripper that handle folds |
| Give it to a person | Buy adaptability per unit | Worker lays the mat |
| Delete the task | No part, no variation | Drop the unneeded mat |

Ask about deletion **first**. Automating or staffing a useless job still wastes money.

**Where the person stops being cheap:** when volume is huge and exceptions are rare, when the job needs precision beyond human hands, when it is dangerous, or when the person's presence damages the product.

#### Misconception 1: full automation always wins

> [!question] Predict  
> A manager says, "The robot's running cost is one fifth of a worker's. At high enough volume it must win." Using the mat station numbers ($0.50 against $2.50), is this right?

> [!check]- Answer & Why  
> **Refute:** no. The manager compared running costs on a good day. At 8 rescues per 100, the real robot cost is $3.70, so each added pack loses $1.20.
>
> **Repair:** compare $v_r + eR$ with $c_p$, then ask about volume. Volume multiplies a saving, and it multiplies a loss just as faithfully.

#### Misconception 2: robots only fail because they are not advanced enough

> [!question] Predict  
> "Wait for a better robot and the mat problem is solved." What does this miss?

> [!check]- Answer & Why  
> **Refute:** a better robot might lower $e$, but it may also raise $F_r$. In Tesla's case, even a perfect robot would have been perfectly installing a part that did nothing. The failure also lay in the choice of what to automate and how the part was designed.
>
> **Repair:** a robot's success depends on the **robot, the part, the task and the economics together**. You can change any of the four.

A related trap: a digital twin (a model updated with live data) does not rescue a poor physical model. If the model leaves out how a soft mat folds, live data cannot supply that missing mechanism, and the simulated robot may succeed where the real one fails.

**A limit on the lesson.** One reversal does not show that automation is bad. Tesla's delays also had other causes, including battery module production, which Musk had named as the limit on output. [Engadget](https://www.engadget.com/2018/04/14/tesla-model-3-too-many-robots/)

### Contrasting Cases

**Case 1: soft part (Tesla's mat).** The variation is in the part's shape.

**Case 2: many options (Mercedes, 2016).** At its Sindelfingen plant, Mercedes moved some work on its top-end cars back toward people. Its production head said robots could not cope with the amount of customisation and the many versions being built. Options included carbon-fibre trim, heated and cooled cup holders and several kinds of tyre valve caps. Robots did not disappear from the plant. [mercedes sees fewer robots in its future +2](https://www.technologyreview.com/s/600913/mercedes-sees-fewer-robots-in-its-future/)

**Non-example: moving wafers in a modern chip factory.** Large wafers travel in standard sealed boxes, carried by overhead vehicles to machines with matching docks. The handling is heavily automated because the variation has been **designed out**: one box shape, one docking point. People also shed particles, which can cause killer defects.

|  | Tesla mat | Mercedes options | Wafer boxes |
| --- | --- | --- | --- |
| What varies? | Shape of one part | Which part is needed | Very little at the handover |
| Exceptions | Frequent | Many possible kinds | Designed to be rare |
| Is a person cheap here? | Yes, hands adapt | Yes, people can follow the order | No, people add contamination |
| Lesson | Soft things resist fixed grips | Rigid parts can still vary as a set | Standardise, then automate |

The wafers may carry very different chip designs, yet the **box** is the same. Variability matters only when it changes what the machine must do.

### Exit Check (Unassisted Production)

Answer each one in writing before opening it.

> [!question] 1. Mechanism recall  
> From memory, write the robot's per-unit cost including exceptions. Then explain in two sentences why a robot might never break even.

> [!check]- Answer & Why  
> Per-unit cost is $v_r + eR$. Break-even needs a saving on each unit to repay the extra one-time cost. If $v_r + eR \ge c_p$, there is no saving, so no number of units repays it.

> [!question] 2. Discrimination  
> Which problem is mainly task variability?
>
> - **(a)** A scale reading jitters while identical rigid blocks sit on it.
> - **(b)** Bags of loose cables arrive tangled differently each time.
> - **(c)** A robot's position reading is always 2 mm to the left.
>
> Name what the other two are.

> [!check]- Answer & Why  
> **(b)** is task variability, because the motion needed changes with each tangle.
>
> **(a)** is noise: random scatter in a measurement, which filtering can reduce. **(c)** is bias: a constant offset, which calibration can correct. In (a) and (c), the job itself stays the same.

> [!question] 3. Novel transfer: judge the pitch  
> A vendor offers a robot that plugs a floppy ribbon cable into a circuit board. Installation is $120,000, running cost is $0.10 per unit and a rescue costs $8. The person option is $5,000 to set up and $0.60 per unit. You will build 500,000 units.
>
> The vendor's lab demo, using hand-flattened cables, needed 1 rescue in 100. A trial on the factory floor needed 9 in 100.
>
> Write your verdict with numbers, then name one change that could reverse it.

> [!check]- Answer & Why
>
| Exception rate | Robot per unit | Robot total | Person total |
| --- | --- | --- | --- |
| 1 in 100 (demo) | $0.18 | $210,000 | $305,000 |
| 9 in 100 (trial) | $0.82 | $530,000 | $305,000 |
>
> **Verdict:** reject as offered. The trial is stronger evidence than the demo, and someone flattening the cables by hand had removed much of the variability.
>
> **Flip point:** $(0.60 - 0.10)/8 = 0.0625$, about 6 in 100. At exactly this rate the per-unit costs tie, so the robot must be **well below** it to repay installation. At 500,000 units, the per-unit saving must exceed $115{,}000/500{,}000 = 0.23$, which requires $e$ below about 3.4 in 100.
>
> **Possible changes:** deliver cables held flat in a tray, redesign the connector to be rigid, or remove the cable altogether. Include the cost of the change and test it on the floor.

> [!question] 4. Spiral link: the heater that chased static  
> In that unit (ch05.it01), the concern was a controller reacting to noise. An engineer now proposes averaging 20 camera images so the mat robot stops failing. Will it work?

> [!check]- Answer & Why  
> Only if random image noise is the cause. Averaging can give a steadier estimate of where the mat is, much as filtering steadies a temperature reading, at the price of some delay.
>
> It cannot make the mat flat. If the routine grips a fixed point, a better picture changes nothing. Even if the robot uses the picture to steer, it still needs a grip that works for that shape. **Noise is variation in the reading. Task variability is variation in the thing being handled.**

### Retention Anchors

**Primitives**

- **Task variability:** differences between units that change the motion needed.
- **Exception handling:** noticing, fixing and restarting when the routine cannot cope.
- **Automation reversal:** returning a job to people, simplifying it or deleting it.

**Causal edges**

- More variability that the machine cannot cope with → higher $e$.
- Higher $e$ or higher $R$ → higher robot cost per unit.
- $v_r + eR \ge c_p$ → the costlier robot never breaks even.
- Standardised parts and handovers → fewer exceptions → a stronger case for rigid automation.

**Refuted misconceptions**

- "Full automation always beats a person": not when rescues eat the saving.
- "Only weak robots fail": the part, the task and the economics matter too.
- "A better simulation will fix it": not if the model omits the physics that causes the failure.

**One line to keep:** first ask whether the job is needed, then what changes from unit to unit, then who pays when it goes wrong.

## Bottlenecks, queues and waiting

## Bottlenecks, queues and waiting

### Advance Organizer

**Where this sits.** This chapter is about automation on the factory floor. This unit asks what a faster machine does to the whole line.

**What you already have:**

- **Percentages that compound:** successive changes multiply, so two 20% gains give $1.2 \times 1.2 = 1.44$, or 44%.
- **The scanner as a factory bottleneck:** the machine that prints chip patterns can limit a whole chip factory (a "fab"), depending on its wafer passes per hour and its uptime.
- **The factory that took robots out:** automation can be reversed when it cannot cope with variable tasks and exceptions.

**The problem this solves.** A pitch says, "Our robot makes this step twice as fast." You need to know whether the factory will ship more, and whether each item will get through sooner. Those are two separate questions.

> [!question] Entry Prediction  
> A chip packaging line has three steps in a row. The most each can handle is:
>
> **Prepare: 100 units/hour → Bond: 60 units/hour → Test: 80 units/hour**
>
> A vendor doubles the speed of Prepare. The planner then feeds in enough new units to keep the faster machine busy.
>
> 1. Does finished output per hour rise, fall or stay the same?
> 2. Does the time each unit spends in the line rise, fall or stay the same?

> [!check]- Answer & Why  
> **Output stays at 60 per hour. Time in the line rises, and keeps rising.**
>
> Every finished unit must pass through Bond, which handles only 60 per hour. Keeping the new Prepare machine busy means feeding 200 per hour, so $200 - 60 = 140$ units pile up every hour. A newly arriving unit has an ever longer line ahead of it.

### Concrete-to-Abstract Model

#### Count a queue

Picture a queue where one item enters every 2 minutes and each item stays 10 minutes. Items leave in the order they arrived.

Follow item number 10:

| Minute | What happens | Items that entered behind item 10 |
| --- | --- | --- |
| 20 | Item 10 enters | 0 |
| 22 | Item 11 enters | 1 |
| 24 | Item 12 enters | 2 |
| 26 | Item 13 enters | 3 |
| 28 | Item 14 enters | 4 |
| 30 | Item 10 leaves as item 15 enters | 5 |

When item 10 leaves, everything that was ahead of it has already gone. Everything still inside arrived **after** it: items 11 to 15.

So the number inside equals the number that arrived during one item's stay:

$$
\text{items inside} = \text{arrivals per minute} \times \text{minutes each stays} = \tfrac{1}{2} \times 10 = 5
$$

#### Name the three quantities

- **Line throughput** ($R$): the rate at which finished units leave the line, such as 60 per hour.
- **Work in progress** ($I$, often "WIP"): the number of units started but not finished, whether being worked on or waiting. The letter $I$ stands for inventory.
- **Time inside** ($T$): how long a unit takes from entry to exit. Fabs call this *cycle time*.

The count you just did is **Little's law**:

$$
I = R \times T \qquad\text{so}\qquad T = \frac{I}{R}
$$

The units check out: units = (units per hour) × hours.

It applies to **long-run averages** when the line is **steady**, meaning units leave about as fast as they enter. The first-in, first-out order made the counting easy, but the law for averages does not require it.

#### What sets the throughput

```mermaid
flowchart LR
    S["Release<br/>planner chooses the rate"] --> Q1
    subgraph LINE["Everything inside this box is work in progress"]
        direction LR
        Q1(["Queue"]) --> A["Prepare<br/>top rate 100/h"]
        A --> Q2(["Queue<br/>grows if more than 60/h arrive"])
        Q2 --> B["Bond<br/>top rate 60/h<br/>BOTTLENECK"]
        B --> Q3(["Queue"])
        Q3 --> C["Test<br/>top rate 80/h"]
    end
    C --> D["Finished units<br/>line throughput"]
```

The **top rate** of a step is the most it can process per hour. The bottleneck is the step with the lowest top rate.

**The invariant (the rule that holds throughout):** line throughput is the **smallest** of the release rate and all the step top rates. Here it can never exceed 60 per hour, however fast Prepare and Test become.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: three upgrades to the same line

The numbers are illustrative. Assume nothing is scrapped and work arrives smoothly.

**Starting point.** The planner releases 60 units per hour, and 300 units are inside.

1. **Find throughput.** The smallest of 60 (release), 100, 60 and 80 is **60 per hour**.
2. **Find time inside.** $T = 300 / 60 =$ **5 hours**. Most of this is waiting.

**Case A: Prepare rises to 150/h, release stays at 60/h.**

1. **Check the bottleneck.** Bond is still 60, so throughput is still 60.
2. **Check the queues.** No extra units enter, so about 300 remain inside.
3. **Result.** Time stays about 5 hours. The work at Prepare itself finishes slightly sooner, but the waiting elsewhere dominates.

**Case B: Prepare rises to 150/h, and release rises to 150/h to keep it busy.**

1. **Find throughput.** Bond still limits it to 60.
2. **Find the pile-up.** $150 - 60 = 90$ extra units accumulate each hour.
3. **After 10 hours.** WIP is $300 + 90 \times 10 = 1200$.
4. **Time for a unit entering now.** It must wait for those ahead to leave at 60 per hour: about $1200 / 60 =$ **20 hours**.

The line is no longer steady, so step 4 is a direct count of the queue ahead, not a long-run average from Little's law.

**Case C: Bond rises from 60/h to 90/h. The planner releases faster but holds WIP at 300.**

1. **Find the new bottleneck.** The top rates are 100, 90 and 80, so Test now limits the line.
2. **Find throughput.** Release at 80 per hour, giving **80 per hour** of output.
3. **Find time inside.** $T = 300 / 80 =$ **3.75 hours**.
4. **Compare.** Bond improved 50%, but output rose only 33%. Time fell 25%. With WIP fixed, rate and time must offset: $\tfrac{4}{3} \times \tfrac{3}{4} = 1$.

#### Your turn

> [!question] Faded practice  
> A line runs **Dice** (cut wafers into chips) → **Attach** → **Inspect**, with top rates of 40, 30 and 50 units per hour. Release is 30 per hour, and 120 units are inside.
>
> Attach is upgraded to 60 per hour. The planner raises release as far as is useful and holds WIP at 120.
>
> - Step 1 (done for you): old time inside $= 120 / 30 = 4$ hours.
> - Step 2: Which step is the new bottleneck?
> - Step 3: What is the new throughput, and the percent gain?
> - Step 4: What is the new time inside?
> - Step 5: What if the same money had doubled Inspect's speed instead?

> [!check]- Answer & Why
>
> - **Step 2:** Dice, because 40 is now the smallest top rate.
> - **Step 3:** 40 per hour, a gain of $10/30 = 33\%$. Attach doubled, but its gain is capped where the next limit begins.
> - **Step 4:** $120 / 40 = 3$ hours, since the same WIP now drains faster.
> - **Step 5:** Throughput stays 30 per hour because Attach still limits the line. With release and WIP unchanged, time stays about 4 hours.

#### Repair two tempting beliefs

**"Speeding up any station speeds up the line."** It does not. In Case A, a 50% faster Prepare added no output. A faster bottleneck helps only until another limit takes over (Case C). Speeding up another step may still be worthwhile for cost or quality, but that is a different claim.

**"Keeping every machine busy maximizes output."** It does not. In the starting line, Prepare needs to work at only 60 of its 100 units per hour. Running it flat out adds 40 waiting units every hour and no finished ones.

Even matching release exactly to the bottleneck is risky on a real floor. Task times vary, and queues can grow very long as the release rate approaches the bottleneck's top rate. Planners may accept slightly less output in exchange for much less waiting.

#### Back to the scanner

In a fab, a wafer returns to the scanners many times, once for each printing pass. Suppose:

- there are 10 scanners, each making 200 wafer passes per hour while running;
- uptime is 90%;
- each wafer needs 60 passes.

If the scanners are the bottleneck, the fab's top output is:

$$
R = \frac{10 \times 200 \times 0.90}{60} = 30 \text{ wafers per hour} = 720 \text{ per day}
$$

With 43,200 wafers inside, $T = 43{,}200 / 720 = 60$ days.

Draw the boundary around the **whole fab**, and all the loops stay inside it. Little's law needs only the total inside, the exit rate and the average time.

The scanners also show why bottleneck time matters. If they are already running flat out, an extra lost hour cannot be made up, so 30 wafers of output are lost. A step with spare speed can often catch up.

### Exit Check (Production & Transfer)

> [!question] Part 1: Explain the cause  
> Without quoting the formula first, explain to a colleague why the number of items in a steady queue equals the exit rate times the time each item stays.

> [!check]- Answer & Why  
> Tag one item as it enters, and assume first in, first out. When it leaves, all the items that were ahead of it are gone. Those still inside are exactly the ones that arrived during its stay. Their number is the arrival rate times the stay. In a steady line, the arrival rate equals the exit rate.
>
> A good explanation includes both **why only later arrivals remain** and **why the line must be steady**.

> [!question] Part 2: Judge a new pitch  
> A company assembles AI chip packages. Each needs a set of processor chips, memory and a packaging slot. Monthly limits are:
>
> - processor chip sets: 50,000
> - memory sets: 45,000
> - packaging: 30,000
>
> It now orders and ships 30,000 packages per month, with 45,000 packages in progress.
>
> - **Pitch X:** "Double the processor chip supply and shipments will soar."
> - **Pitch Y:** "Raise packaging to 50,000 per month."
>
> Evaluate both. For Pitch Y, assume demand is ample and WIP stays at 45,000. Give the output and time inside before and after.

> [!check]- Answer & Why  
> **Now:** packaging is the bottleneck, and $T = 45{,}000 / 30{,}000 = 1.5$ months.
>
> **Pitch X:** shipments stay at 30,000 because processor chips are not the scarce input. Ordering the extra chips would only build up stock.
>
> **Pitch Y:** memory becomes the limit, so output rises to 45,000, not 50,000. That is a 50% gain from a 67% increase in packaging's top rate. Time inside becomes $45{,}000 / 45{,}000 = 1$ month.
>
> **What to check before believing it:** whether memory supply can really reach 45,000, whether customers will buy that many, and whether the new packaging line yields as many good units as the old one.

### Retention Anchors

**Core ideas**

- **Line throughput:** finished units per unit of time.
- **Work in progress:** units started but not finished.
- **Little's law:** $I = R \times T$.

**Cause and effect**

- Faster bottleneck, with enough supply and demand → more output, up to the next limit.
- Faster non-bottleneck → no extra output.
- Releasing faster than the bottleneck can handle → growing WIP and longer waits.
- Same throughput with less WIP → shorter time inside.

**Boundary conditions**

- Use long-run averages from a steady line.
- Measure $I$, $R$ and $T$ for the same boundary and the same kind of unit.
- If units are scrapped partway, entry and exit rates differ, so account for the scrapped units separately.
- Little's law links the three quantities. By itself, it does not tell you which one a change will move. Find the bottleneck and the release rule first.

## Chains that break: uptime and effectiveness

## Chains that break: uptime and effectiveness

### Advance Organizer

A chip-packaging line has a row of automated machines. Each machine's report says it runs 90% to 99% of the time. At the end of the shift, the line has shipped only about 73% of what the plan promised. Nobody lied. The losses **stacked**.

**Goal:** Given the figures for each machine, you will be able to:

1. predict how often the whole line runs,
2. work out how much of its time produced good parts, and
3. estimate what a waiting spot or a hand-operated backup would win back.

**Refreshers**

- **Chances that multiply (ch00.it04):** if independent events must *all* happen, multiply their chances.
- **Bottlenecks and queues (ch07.it02):** the slowest step caps the line's pace, and work waits in front of it.

**When this applies:** work passes through several **stations** (places where one step is done) in a fixed order, and each station sometimes stops.

> [!question] Entry Prediction  
> Ten stations stand in a row. Each is up (able to work) 99% of the time. They stop independently, and there is nowhere to store parts between them. How often is the **line** running: about 99%, about 95%, or about 90%?

> [!check]- Answer & Why  
> **About 90%.** With no storage, the line runs only when station 1 **and** station 2 **and** all the others are up:
>
> $$
> 0.99^{10} \approx 0.904
> $$
>
> The tempting answer, 99%, describes one station. Each extra station adds another way for the whole line to stop.

### Conceptual Why + Worked Example

#### Idea 1: Uptime of stations in series

**In series** means one after another, so every part must visit every station. With no storage between them, one stopped station stops them all. The stations before it have nowhere to put parts, and the stations after it receive none.

$$
\text{line uptime} = u_1 \times u_2 \times \dots \times u_n
$$

Here $u$ is each station's **uptime**, written as a fraction of planned time.

You have seen this shape before. In the tiny-squares yield model (ch01.it03), a die worked only if **every** square escaped a killer defect. In stacked packaging (ch04.it04), a part survived only if **every** assembly step succeeded.

There is one important difference. A failed assembly step can scrap a part for good. A stopped station loses **time**, and some of that time can be protected.

#### Idea 2: Overall equipment effectiveness

A machine can lose output in three ways: it stops, it runs slowly, or it makes bad parts. **Overall equipment effectiveness (OEE)** captures all three.

| Factor | Question it answers | Calculation |
| --- | --- | --- |
| Uptime | Was it running? | running time ÷ planned time |
| Speed | When running, was it fast? | actual output ÷ output at ideal speed |
| Quality | Were the parts good? | good parts ÷ all parts made |

$$
\text{OEE} = \text{uptime} \times \text{speed} \times \text{quality}
$$

**One machine first.** A die-attach machine glues each die onto its base. It is planned for 600 minutes and its ideal speed is 10 parts per minute. It stops for 60 minutes, makes 4,860 parts, and 243 of them are bad.

| Step | Calculation | Why |
| --- | --- | --- |
| Uptime | $540 / 600 = 0.90$ | Only 540 minutes were running time |
| Speed | $4860 / 5400 = 0.90$ | 540 minutes at ideal speed would give 5,400 |
| Quality | $4617 / 4860 = 0.95$ | Only 4,617 parts were good |
| OEE | $0.90 \times 0.90 \times 0.95 = 0.7695$ | About 77% |

Check it directly: the ideal shift makes $10 \times 600 = 6000$ parts, and $4617 / 6000 = 0.7695$. The multiplication works because each factor takes its share of what the previous one left.

**Where one shift's 600 minutes went (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 175" role="img" aria-label="A 600 minute bar split into 461.7 minutes of good output, 24.3 minutes on bad units, 54 minutes lost to slow running and 60 minutes stopped">  
<title>Lost-time breakdown (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="175" rx="8" fill="`#ffffff`" />  
<rect x="20" y="60" width="461.7" height="50" fill="`#9fd3a8`" />  
<rect x="481.7" y="60" width="24.3" height="50" fill="`#e88a8a`" />  
<rect x="506" y="60" width="54" height="50" fill="`#f3cf7a`" />  
<rect x="560" y="60" width="60" height="50" fill="`#b9bec6`" />  
<text x="250" y="90" text-anchor="middle" font-size="14" fill="`#1d1d1d`">Good output: 461.7 min</text>  
<line x1="494" y1="42" x2="494" y2="60" stroke="`#444444`" />  
<text x="500" y="35" text-anchor="end" font-size="12" fill="`#1d1d1d`">Bad units: 24.3 min</text>  
<line x1="590" y1="42" x2="590" y2="60" stroke="`#444444`" />  
<text x="620" y="35" text-anchor="end" font-size="12" fill="`#1d1d1d`">Stopped: 60 min</text>  
<line x1="533" y1="110" x2="533" y2="126" stroke="`#444444`" />  
<text x="533" y="140" text-anchor="middle" font-size="12" fill="`#1d1d1d`">Slow running: 54 min</text>  
<text x="320" y="164" text-anchor="middle" font-size="13" fill="`#1d1d1d`">Planned time: 600 min</text>  
</svg>

OEE is the green share of the bar: $461.7 / 600 \approx 77\%$.

#### Worked example, part A: the whole line

A packaging line has four stations, each with an ideal speed of 100 parts per hour. It is planned for 10 hours, so a perfect shift gives 1,000 parts.

| Station | Job | Uptime | Good fraction |
| --- | --- | --- | --- |
| Dice | cuts the wafer into dies | 0.95 | 1.00 |
| Attach | glues each die to its base | 0.90 | 0.98 |
| Bond | connects fine wires | 0.96 | 0.97 |
| Mold | seals the part in plastic | 0.99 | 1.00 |

While running, the line actually moves 95 parts per hour.

**Step 1. Multiply the uptimes,** because any one stop halts the line.

$$
0.95 \times 0.90 \times 0.96 \times 0.99 \approx 0.813
$$

**Step 2. Find the speed factor.** The line's pace is shared, so count it once: $95 / 100 = 0.95$.

**Step 3. Multiply the good fractions,** because a good part must pass every station: $0.98 \times 0.97 \approx 0.951$.

**Step 4. Combine,** carrying unrounded values in your calculator.

$$
0.8126 \times 0.95 \times 0.9506 \approx 0.734
$$

The line ships about **734 good parts**, not 1,000.

Mold could report 99% if its scorecard counted only its own breakdowns. That says almost nothing about what the **line** ships. A high score at one machine does not mean high line output.

#### Idea 3: Buffers between stations

A **buffer** is a waiting spot that holds partly finished parts between two stations.

- If the station **before** it stops, the station after keeps working from the stored parts, until the buffer is empty.
- If the station **after** it stops, the station before keeps filling it, until the buffer is full.

```mermaid
flowchart LR
    D["Dice 0.95"] --> A["Attach 0.90"]
    A --> Q[("Buffer")]
    Q --> B["Bond 0.96"]
    B --> M["Mold 0.99"]
    H["Hand backup, half speed"] -. "used when Attach stops" .-> Q
```

#### Worked example, part B: what can a buffer recover?

**Step 5. Split the line at the buffer** and multiply within each side.

- Before: $0.95 \times 0.90 = 0.855$
- After: $0.96 \times 0.99 \approx 0.950$

**Step 6. Take the weaker side.** A very large buffer, never empty or full when needed, lets each side ride through the other's stops. The line still cannot beat its weaker side.

$$
1000 \times 0.855 \times 0.95 \times 0.9506 \approx 772
$$

A real, limited buffer lands **between 734 and 772**. With buffers like this between *every* pair of stations, the ceiling is set by the worst single station, 0.90, giving about **813**.

**How long does it cover?** A buffer holding 24 parts feeds a 95-per-hour line for $24/95$ hours, about 15 minutes. By Little's law, keeping those 24 parts waiting also adds about 15 minutes to each part's trip through the line.

#### Worked example, part C: what can a hand backup recover?

A **manual bypass** is a slower, hand-operated way to do a stopped station's job. Suppose a technician can do Attach at half speed, starting at once, with the same quality.

**Step 7. Credit the station with the work the backup does.** Attach is down 10% of the time, and the backup recovers half of that.

$$
0.90 + 0.10 \times 0.5 = 0.95
$$

**Step 8. Multiply again,** this time without the buffer.

$$
0.95 \times 0.95 \times 0.96 \times 0.99 \approx 0.858
$$

$$
1000 \times 0.858 \times 0.95 \times 0.9506 \approx 775
$$

The backup adds about **41 parts**. A similar half-speed backup at Mold would add only about 4, because Mold is rarely down.

So removing every manual option is not automatically an improvement. A less automated line with a working backup can ship more than a fully automated line without one.

### Faded Example

> [!question] Fill in the missing steps  
> Five stations in a row have uptimes of **0.98, 0.95, 0.90, 0.95, 0.98**. A perfect shift gives 1,000 parts. The line's speed factor is 0.90 and its overall good fraction is 0.96.
>
> 1. *(Given)* Speed × quality $= 0.90 \times 0.96 = 0.864$
> 2. Line uptime with no buffers = ______
> 3. Good parts shipped = ______
> 4. Best place for **one** buffer = ______, with a ceiling of ______ parts
> 5. Good parts with no buffer, but a backup at the 0.90 station running at 40% speed = ______

> [!check]- Answer & Why  
> **2.** $0.98 \times 0.95 \times 0.90 \times 0.95 \times 0.98 \approx 0.780$. Any one stop halts the line.
>
> **3.** $1000 \times 0.780 \times 0.864 \approx 674$.
>
> **4.** Put it **directly before or directly after the 0.90 station**. Either way, one side is $0.98 \times 0.95 \times 0.90 \approx 0.838$ and the other is $0.931$. The weaker side, 0.838, gives a ceiling of about **724**. A buffer after station 1 would leave a weaker side of only about 0.796.
>
> **5.** The station becomes $0.90 + 0.10 \times 0.40 = 0.94$. Line uptime is then about 0.815, giving about **704** parts.

### Boundary Conditions & Failure Modes

#### When multiplying uptimes misleads

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| All stations share one power or air supply | Their stops are not independent | Count the shared supply **once**, then multiply the separate station faults |
| Machines cannot break while standing idle | The product is a little too low (ten at 99% give about 90.8%, not 90.4%) | Treat the product as a close, slightly cautious estimate |
| Buffers exist | The product is too low | It becomes the floor; the weakest segment sets the ceiling |

A **digital twin** (a model updated with live data) does not rescue a wrong assumption. If the model leaves out the shared air supply, fresh data may retune its numbers, but the missing mechanism stays missing.

#### When buffers and backups disappoint

- **Long stops:** a 15-minute buffer cannot hide a two-hour repair.
- **No spare speed:** after a buffer drains, refilling it is slow unless the station feeding it can outpace the one drawing from it.
- **Hidden defects:** more parts wait between a faulty step and the check that catches it, so more bad parts may pile up first.
- **Slow or poorer backup:** start-up delay and extra rejects reduce the gain, so include both.

#### When OEE misleads

Running a non-bottleneck station flat out can raise its own OEE while only growing the queue ahead of the bottleneck. OEE also depends on what counts as "planned time" and "ideal speed". Before comparing two OEE claims, check that both use the same baseline.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A station is planned for 480 minutes and stops for 80. Its ideal speed is 5 parts per minute. It makes 1,800 parts, of which 1,710 are good.
>
> a) Find its uptime, speed factor, quality and OEE.
>
> b) It sits in a line with two other stations, with uptimes of 0.90 and 0.96, and no buffers. All three have the same ideal speed, stops are independent, the line runs at 90% speed, and only the first station makes bad parts. How many good parts ship?
>
> c) At most, how many more could large buffers recover?

> [!check]- Answer & Why  
> **a)** Uptime $= 400/480 \approx 0.833$. Speed $= 1800/2000 = 0.90$. Quality $= 1710/1800 = 0.95$. OEE $= 1710/2400 = 0.7125$, or about **71%**.
>
> **b)** Line uptime $= 0.833 \times 0.90 \times 0.96 = 0.72$. Good parts $= 2400 \times 0.72 \times 0.90 \times 0.95 \approx$ **1,477**.
>
> **c)** The worst station sets the ceiling: $2400 \times 0.833 \times 0.90 \times 0.95 = 1710$. Buffers recover at most about **233** parts. They cannot repair the slow running or the bad parts.

> [!question] Transfer: judge an automation pitch  
> "Our fully automated cell has 20 robot steps in a row, each with 99.5% uptime, so the cell is 99.5% reliable. We removed the manual stations and buffers to cut work in progress. Our digital twin confirms the figure."
>
> All 20 robots also depend on one vacuum pump that is up 98% of the time, separately from the robots' own faults. What is wrong, what uptime do you predict, and what would you ask for?

> [!check]- Answer & Why  
> **The error:** 99.5% describes one robot, not twenty in series.
>
> $$
> 0.995^{20} \approx 0.905
> $$
>
> Including the shared pump **once**:
>
> $$
> 0.905 \times 0.98 \approx 0.887
> $$
>
> That is about **89% line uptime**, before any speed or quality losses.
>
> **The trade-off:** removing buffers does cut work in progress and time through the line. It also removes protection against stops.
>
> **A possible fix:** one very large buffer after step 10 would raise the ceiling on the robot part from about 0.905 to $0.995^{10} \approx 0.951$. It cannot protect against a pump failure that stops both halves.
>
> **The twin:** agreement with its own assumptions is not evidence. Ask for measured line uptime, speed and quality in volume production, a record of simultaneous stops, and the plan for when a step or the pump fails.

### Retention Anchors

**Decision triggers**

- "Each machine is X% reliable": ask **how many are in series**, then multiply.
- "Our machine scores high on OEE": ask what the **line** ships and where the bottleneck is.
- "We removed buffers or manual backups": ask what happens during a stop.

**Invariants**

- OEE = uptime × speed × quality = good output ÷ ideal output in planned time.
- With independent stops and no buffers, line uptime is the product of station uptimes.
- Buffers can raise output toward the weakest segment's limit, never beyond it.
- A bypass raises a station's effective uptime by (downtime fraction × bypass speed fraction).

**Error traps**

- Quoting one station's uptime as the line's uptime.
- Averaging uptimes instead of multiplying them.
- Multiplying a shared failure once for every station it stops.
- Assuming a buffer is free: it adds work in progress and waiting time.

## Volume, variety and changeovers

## Volume, variety and changeovers

### Advance Organizer

**Where you are.** This is Chapter 7, on automation on the floor. You have found bottlenecks. Now you decide **what kind of equipment** should do a task.

**Two refreshers.**

- **Break-even (ch00.it08):** an option with a higher one-time cost and a lower per-unit cost wins only above a certain volume.
- **Bottlenecks (ch07.it02):** the slowest busy step limits the whole line, and work queues in front of it.

**Problem solved.** A vendor says, "Our machine handles each chip for a fraction of the cost." You will be able to ask: at what **volume**, across how many **designs**, and with how much time lost in **switching**?

> [!question] Entry Prediction  
> A factory must put metal lids (heat spreaders) onto 1.5 million packaged chips. It can use people at benches, a reprogrammable robot, or a machine built for one chip design.
>
> The order changes from **one** design to **four**, with the same total number of chips. Which switching point moves more: people versus robot, or robot versus special-built machine? Write down your reason.

> [!check]- Answer & Why  
> **Robot versus special-built machine** moves far more. The special-built machine needs expensive new parts for every design. It recovers that cost only through a small saving on each chip, so it needs many more chips to pay for each extra design. People and robots need much cheaper preparation per design, so the gap between them changes less.

### Concrete-to-Abstract Model

#### A real reversal, then a small case

In 2018, while Tesla was struggling to raise Model 3 output, Elon Musk wrote publicly that excessive automation there had been a mistake, and that "humans are underrated." This was one car plant during one ramp-up. It does not show that automation is bad. It shows that equipment can be a poor **fit** for a task that is still changing.

Now take the lid-attaching job. All numbers here are invented for teaching.

===TAPESTRY_VISUAL placeholder===

<!-- tapestry-visual:start id=ch07.it04.v1 -->
![Side-by-side view of a manual bench, a robot cell and a special-built machine, with increasingly large parts highlighted as needing replacement for a new design.](Attachments/ch07_it04_v1.webp)
*The more the equipment is shaped around one design, the more must be rebuilt for the next.*
<!-- tapestry-visual:end id=ch07.it04.v1 -->

#### Three new ideas

- **Manual, flexible and dedicated automation fit.** *Manual* means people with simple tools. *Flexible* means equipment that switches designs through a new program and small swapped parts. *Dedicated* means equipment built around one design. **Fit** means matching the option to the job.
- **Changeover time** is the time from the last good unit of one design to the first good unit of the next. It includes swapping parts, loading settings, adjusting and making trial pieces.
- **Product mix** is which designs you make, how many of each, and how often you switch between them.

| Option | One-time equipment cost | One-time cost per design | Per-unit cost | Time per unit | Changeover time |
| --- | --- | --- | --- | --- | --- |
| Manual | $20,000 | $5,000 | $2.00 | 40 s per worker | 5 min |
| Flexible robot | $300,000 | $25,000 | $0.50 | 10 s | 20 min |
| Dedicated machine | $400,000 | $225,000 | $0.20 | 2 s | 8 h |

The "per design" cost pays for **tooling** (holders, grippers and shaped parts made for that design), programs and work instructions.

#### From table to equation

Pick a **planning window**, such as the period the equipment will be used. Let $V$ be the total good units needed in that window, across all designs, and $N$ the number of designs.

$$
\text{Total cost} = F + N \times T + c \times V
$$

Here $F$ is the one-time equipment cost, $T$ the one-time cost per design and $c$ the per-unit cost.

A **crossover volume** is a break-even between two options. Let A have the lower one-time costs and B the lower per-unit cost. Setting their totals equal gives:

$$
V^* = \frac{(F_B - F_A) + N(T_B - T_A)}{c_A - c_B}
$$

For our three options:

| Designs $N$ | Manual to flexible, $V_1$ | Flexible to dedicated, $V_2$ |
| --- | --- | --- |
| 1 | 200,000 | 1,000,000 |
| 4 | 240,000 | 3,000,000 |

Below $V_1$, manual is cheapest. Between $V_1$ and $V_2$, flexible is cheapest. Above $V_2$, dedicated is cheapest.

#### See the crossover move

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 390" role="img" aria-label="(svg_diagram) Total cost against volume for one design and four designs" style="max-width:100%;height:auto">   
<title>(svg_diagram) Total cost against volume for one design and four designs</title>   
<g stroke="currentColor" stroke-width="1.5" fill="none">   
<path d="M70 30 V330 H650" />   
<path d="M230 330 v5 M390 330 v5 M550 330 v5 M65 210 h5 M65 90 h5" />   
</g>   
<g fill="none" stroke-width="2.5">   
<path d="M70 327 L268 30" stroke="`#d97706`" />   
<path d="M70 291 L630 81" stroke="`#3b82f6`" />   
<path d="M70 255 L630 171" stroke="`#16a34a`" />   
<path d="M70 282 L630 72" stroke="`#3b82f6`" stroke-dasharray="7 5" />   
<path d="M70 174 L630 90" stroke="`#16a34a`" stroke-dasharray="7 5" />   
</g>   
<g stroke="currentColor" stroke-width="1" stroke-dasharray="2 4" fill="none">   
<path d="M230 231 V330 M550 102 V330" />   
</g>   
<g fill="currentColor">   
<circle cx="230" cy="231" r="4.5" />   
<circle cx="550" cy="102" r="4.5" />   
</g>   
<path d="M238 310 H540 M531 305 L540 310 L531 315" stroke="currentColor" stroke-width="1.5" fill="none" />   
<g fill="currentColor" font-family="sans-serif" font-size="13">   
<text x="390" y="303" text-anchor="middle">V₂ moves: 1M → 3M units</text>   
<text x="70" y="347" text-anchor="middle">0</text>   
<text x="230" y="347" text-anchor="middle">1M</text>   
<text x="390" y="347" text-anchor="middle">2M</text>   
<text x="550" y="347" text-anchor="middle">3M</text>   
<text x="60" y="214" text-anchor="end">1M</text>   
<text x="60" y="94" text-anchor="end">2M</text>   
<text x="360" y="376" text-anchor="middle">Total units V in the planning window</text>   
<text x="22" y="180" text-anchor="middle" transform="rotate(-90 22 180)">Total cost (dollars)</text>   
<text x="330" y="42">Manual (1 design)</text>   
<text x="330" y="61">Flexible</text>   
<text x="330" y="80">Dedicated</text>   
<text x="330" y="99">Solid: 1 design. Dashed: 4</text>   
</g>   
<g stroke-width="3">   
<path d="M298 38 H322" stroke="`#d97706`" />   
<path d="M298 57 H322" stroke="`#3b82f6`" />   
<path d="M298 76 H322" stroke="`#16a34a`" />   
</g>   
</svg>

#### Cheapest is not enough: check the rate

Changeovers eat station time. A **batch** is the number of units made between changeovers. With run time $t$, changeover time $C$ and batch size $B$:

$$
\text{average time per unit} = t + \frac{C}{B}
$$

Notice that $N$ and the number of changeovers are different. $N$ drives **tooling money**. Switching back and forth among those designs drives **lost time**.

If this station is the bottleneck, lost time is lost line output. Bigger batches spread a changeover over more units, but they also build up work in progress and make other designs wait.

**Invariant:** choose the option with the lowest total cost **for your volume and mix**, among those that can do the task to the required quality and rate.

#### Count sellable chips, not attempts (link to ch01.it04)

A damaged unit loses the value already built into it. Add the expected loss to $c$:

$$
\text{added cost per unit} \approx \text{chance of damage} \times \text{value at risk}
$$

Suppose a multi-chiplet package is worth $400 at this step. The robot damages 2 in 10,000, and the dedicated machine 10 in 10,000.

- Robot: $0.50 + 0.08 = 0.58$ dollars per unit.
- Dedicated: $0.20 + 0.40 = 0.60$ dollars per unit.

The dedicated machine now costs more one-time **and** more per unit. No volume makes it win on cost.

### Worked -> Faded Practice + Misconception Repair

#### Worked example

**Task.** Attach lids to 1,500,000 packages. The station has 6,000 working hours, and customers force batches of 600. Ignore damage and breakdowns for now.

**Step 1: Find the required pace.** Why first? An option that cannot deliver is not a real option.

$$
\frac{6{,}000 \times 3{,}600\text{ s}}{1{,}500{,}000} = 14.4\text{ s per unit}
$$

**Step 2: Cost each option.** Why both mixes? To see whether the answer depends on the number of designs.

| Option | 1 design | 4 designs |
| --- | --- | --- |
| Manual | $3,025,000 | $3,040,000 |
| Flexible | $1,075,000 | **$1,150,000** |
| Dedicated | **$925,000** | $1,600,000 |

With one design, dedicated saves $150,000. With four, flexible saves $450,000.

**Step 3: Check pace with changeovers.** Why? The advertised speed leaves them out.

- Flexible: $10 + 1{,}200/600 = 12$ s. It passes.
- Dedicated: $2 + 28{,}800/600 = 50$ s. It fails.
- Manual: $40 + 300/600 = 40.5$ s per worker. It needs 3 workers side by side.

For one design run continuously, the batch-of-600 rule would not apply, and dedicated would easily meet the pace.

**Step 4: Conclude with conditions.** For four designs in batches of 600, choose flexible. The machine that is fastest while running is the slowest here once switching is counted.

#### Faded practice

> [!question] Your turn  
> Keep 1,500,000 units and the 14.4 s requirement. There are now **2 designs**, run in batches of **2,000**.
>
> 1. Compute $V_2$.
> 2. Compute the total cost of flexible and dedicated.
> 3. Check the average time per unit for both.
> 4. Choose, and say how secure the choice is.

> [!check]- Answer & Why
>
> 1. $V_2 = (100{,}000 + 2 \times 200{,}000)/0.30 \approx 1{,}666{,}667$ units. Your volume is below it, so flexible should be cheaper.
> 2. Flexible: $350{,}000 + 750{,}000 = \$1{,}100{,}000$. Dedicated: $850{,}000 + 300{,}000 = \$1{,}150{,}000$.
> 3. Flexible: $10 + 1{,}200/2{,}000 = 10.6$ s, which passes. Dedicated: $2 + 28{,}800/2{,}000 = 16.4$ s, which fails.
> 4. **Flexible.** The cost lead is only $50,000, so a somewhat higher volume could reverse the cost result. Dedicated would still need larger batches or shorter changeovers to meet the pace.

#### Misconception repair

**"Automation pays off equally at any volume and variety."**

It does not. At 100,000 units of one design, the totals are $225,000 manual, $375,000 flexible and $645,000 dedicated. At 1,500,000 units, dedicated wins with one design and flexible wins with four. Each of the three can be the right answer.

Full automation therefore does not automatically beat a person's flexibility. The reverse is not automatic either. Some tasks need precision or cleanliness that hands cannot provide, and then manual work is not a candidate at any volume.

**"A worker is just a slow robot."**

If that were true, only speed and per-unit cost would differ. But the options also differ in how they take on **change**. Given a new design or a bent lid, a trained person can often notice the problem and adjust with brief instructions. A robot handles the variation and exceptions that its sensors and program were built to handle. People also vary from unit to unit and here cost the most per unit, so this flexibility has a price.

**Two related traps.**

- **A new node name** does not mean a chip is proportionally cheaper or faster. If moving to it changes the package size or layout, this station may also need new tooling.
- **A digital twin** that leaves out changeovers will report 2 s per unit for the dedicated machine, not 50 s. That is a missing-mechanism error. Live data can reveal the gap, but tuning the run time to hide it will not make the model valid for another batch size. The model needs the changeover mechanism.

### Exit Check (Production & Transfer)

> [!question] Evaluate this pitch  
> A vendor says: "Our dedicated chiplet-placing line cuts cost per package from $0.90 to $0.30. It is clearly the better buy."
>
> You learn the following:
>
|  | Flexible | Dedicated |
| --- | --- | --- |
| One-time equipment | $500,000 | $800,000 |
| One-time per design | $40,000 | $340,000 |
| Run time | 12 s | 3 s |
| Changeover | 30 min | 6 h |
>
> The window needs 3,000,000 packages, in batches of 1,000, at an average of no more than 15 s per unit. The pitch assumes one design, but the chip roadmap shows **six**.
>
> 1. Which is cheaper with one design, and with six?
> 2. At how many designs does the cost choice flip?
> 3. Which option meets the pace?
> 4. Explain causally why design changes hurt the dedicated case, and name what the pitch left out.

> [!check]- Answer & Why  
> **1.** With one design, flexible costs $3,240,000 and dedicated $2,040,000, so dedicated is $1,200,000 cheaper. With six, flexible costs $3,440,000 and dedicated $3,740,000, so flexible is $300,000 cheaper.
>
> **2.** Set $V_2 = 3{,}000{,}000$:
>
> $$
> 3{,}000{,}000 = \frac{300{,}000 + 300{,}000N}{0.60}
> $$
>
> This gives $N = 5$. The two cost the same at five designs.
>
> **3.** Flexible: $12 + 1{,}800/1{,}000 = 13.8$ s, which passes. Dedicated: $3 + 21{,}600/1{,}000 = 24.6$ s, which fails. It would need batches of at least 1,800.
>
> **4.** Each new design adds $300,000 more tooling cost to dedicated than to flexible. The $0.60 saving per package must recover it, so each design raises the crossover by 500,000 units. Separately, long changeovers consume station time.
>
> The pitch left out the number of designs, one-time costs, volume, batch size, changeover time and damage rates. A useful follow-up is whether chiplet products can share one package outline and holder, which could lower the tooling cost per design.

### Retention Anchors

**Core primitives**

- **Manual:** lowest one-time cost here, highest per-unit cost.
- **Flexible:** pays more once so that switching designs stays fairly cheap and quick.
- **Dedicated:** pays heavily for design-specific equipment to get a low per-unit cost.
- **Changeover time:** last good unit of one design to first good unit of the next.
- **Product mix:** which designs, how much of each, and how often you switch.

**Causal edges**

- More designs → more tooling cost → higher crossover volume when the low-per-unit option also has the higher cost per design.
- More changeovers → less production time → a cheaper option may miss the required pace.
- Bigger batches → less changeover time per unit → more work in progress and waiting.
- More damage on valuable packages → higher real per-unit cost → the winner can change.

**Boundary conditions**

- The formula assumes a fixed $F$, the same $T$ for each design and a constant $c$.
- A crossover exists as described only if the higher one-time option also has a lower per-unit cost.
- A middle option has a winning range only if $V_1 < V_2$.
- Capacity, quality and precision can rule out the cheapest option.
- A roadmap's number of designs is a forecast, so test the choice against more than one value.

**Next Steps:** ch07.it05, People in the loop.

<!-- Repairs: visual kind set to "comparison"; stray backticks removed from SVG stroke colors; Exit Check table moved inside its callout. -->

## People in the loop

## People in the loop

### Advance Organizer

You have seen robots struggle with variable work, and stations in a chain lose output when any one stops. This unit asks what the **people** around an automated line can really do when it goes wrong.

- **Refresher, the factory that took robots out:** automation can be reversed when tasks vary and exceptions pile up faster than machines can handle them.
- **Refresher, chains that break:** stations in series multiply their uptimes, and overall equipment effectiveness is uptime × speed × quality.

You will add three ideas:

1. **Human-in-the-loop roles:** the specific job a person holds in or above an automated control loop.
2. **Out-of-the-loop decay:** attention and skill fade when a person stops doing the work.
3. **Graceful fallback:** dropping to a safe, slower, practised way of working when automation fails.

> [!question] Entry Prediction  
> An oven melts tiny solder balls to join chiplets to a package substrate. A controller holds the temperature using one sensor. The sensor slowly drifts, and a supervisor watches the controller's screen for the whole 8-hour shift. Will the supervisor catch the drift?
>
> A. Yes, if they keep paying attention  
> B. Yes, if they are experienced  
> C. Not from that screen

> [!check]- Answer & Why  
> **C.** The controller adds or removes heat until the *sensor reading* matches the target. If the sensor is wrong, the screen still shows the target. Attention and experience cannot reveal a clue that never reaches the screen.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the screen that stays calm

The target is 245 °C, and packages are damaged above 255 °C. The sensor starts reading **low**, by 2 °C more each hour (exaggerated to keep the arithmetic easy). The oven processes 100 packages per hour.

| Hour | Screen shows | True temperature | Gap to a separate thermometer |
| --- | --- | --- | --- |
| 0 | 245 °C | 245 °C | 0 °C |
| 1 | 245 °C | 247 °C | 2 °C |
| 3 | 245 °C | 251 °C | 6 °C |
| 5 | 245 °C | 255 °C | 10 °C |
| 8 | 245 °C | 261 °C | 16 °C |

Watching only the screen, the supervisor sees a perfect line while hours 5 to 8 put about 300 packages above the limit.

Now add a separate thermometer, not wired to the controller, with a rule: *check hourly, and act if the gap is more than 4 °C.* The gap is 2 °C at hour 1, 4 °C at hour 2 and 6 °C at hour 3. The supervisor acts at hour 3, at 251 °C, before any package passes the limit. This assumes the second thermometer is accurate and has little noise.

<!-- tapestry-visual:start id=ch07.it05.v1 -->
![An oven with two independent temperature signal paths, one feeding the controller screen and one feeding a separate display, both visible to a supervisor.](Attachments/ch07_it05_v1.jpg)
*Two signal paths: only the separate one can expose a drifting control sensor.*
<!-- tapestry-visual:end id=ch07.it05.v1 -->

#### Representational: the four links of a catch

A person catches a fault only if it gets through every link.

```mermaid
flowchart LR
    F["Fault happens"] --> V{"Visible?"}
    V -- yes --> N{"Noticed?"}
    N -- yes --> R{"Recognised as wrong?"}
    R -- yes --> A{"Acted on in time?"}
    A -- yes --> C["Caught"]
    V -- no --> M["Missed"]
    N -- no --> M
    R -- no --> M
    A -- no --> M
```

#### The roles a person can hold

"There is a human in the loop" says very little until you name the job.

| Role | What the machine does | What the person does | Typical weak spot |
| --- | --- | --- | --- |
| **Operator** | Assists | Makes each move or decision | Slow, and tires with repetition |
| **Approver** | Proposes an action | Says yes or no before it happens | Clicks "yes" by habit |
| **Monitor** (often called "on the loop") | Acts by itself | Watches and may step in | Attention fades |
| **Exception handler** | Acts, then calls for help on odd cases | Solves what the machine could not | Arrives without knowing what led up to it |

#### Abstract: the rule

Write each link as a fraction: $V$ is the share of faults that leave a visible clue, $N$ the share of *those* that get noticed, $R$ the share of *those* recognised as wrong, and $A$ the share of *those* acted on in time.

$$
\text{share caught} = V \times N \times R \times A
$$

The last link also has a clock:

$$
t_{\text{notice}} + t_{\text{understand}} + t_{\text{act}} < t_{\text{harm}}
$$

Here $t_{\text{harm}}$ is the time from the fault starting until damage is done. **If any link is near zero, the supervisor is near useless, however good the other links are.** The oven screen had $V = 0$.

#### Worked example: two ways to supervise an etch tool

The numbers are illustrative estimates, not measurements.

| Link | Design A: stare at a screen all shift | Design B: alarm, short watch turns, monthly practice | Why B differs |
| --- | --- | --- | --- |
| Visible | 0.9 | 0.9 | Same sensors in both |
| Noticed | 0.5 | 0.9 | An alarm calls the person instead of waiting to be seen |
| Recognised | 0.6 | 0.9 | Practice keeps fault patterns fresh |
| In time | 0.8 | 0.9 | Less time is lost working out what is happening |

**Step 1.** Design A: $0.9 \times 0.5 = 0.45$, then $\times 0.6 = 0.27$, then $\times 0.8 \approx 0.22$.

**Step 2.** Design B: $0.9 \times 0.9 \times 0.9 \times 0.9 \approx 0.66$.

**Step 3.** Interpret. Both designs "have a human supervisor", yet one catches about 22 faults in 100 and the other about 66. Even B misses a third, although every link looks good on its own.

#### Faded example: your turn

> [!question] Which link would you fix?  
> A monitor has $V = 0.8$, $N = 0.5$, $R = 0.9$, $A = 0.5$. Find the share caught. Then decide: does fixing only $N$ (to 0.9) or only $A$ (to 0.9) help more?

> [!check]- Answer & Why  
> $0.8 \times 0.5 \times 0.9 \times 0.5 = 0.18$.
>
> Either single fix gives $0.324$, so they tie, because each multiplies the result by $0.9 / 0.5 = 1.8$. Fixing both gives $0.8 \times 0.9 \times 0.9 \times 0.9 \approx 0.58$. In a multiplied chain, what matters is the *ratio* by which a link improves.

### First-Principles Mechanism & Misconceptions

#### Why people drop out of the loop

| What fades | Why it happens | Link it hurts | What helps |
| --- | --- | --- | --- |
| Attention | Watching for rare events gives the mind little to do | Noticed | Alarms, rotation, active checks |
| Expectation of trouble | Rare targets are missed more often than common ones | Noticed, recognised | Safe, planted test faults |
| Healthy doubt | A long good run leads to less checking (**complacency**) | Visible, noticed | Scheduled independent checks |
| Picture of the present | The person has not followed what the machine changed | Recognised, in time | Clear display of mode and recent changes |
| Hands-on and reasoning skill | Unused skills weaken | Recognised, in time | Regular manual practice and drills |

Sustained-watching experiments going back to Norman Mackworth's clock test in the 1940s found that detection of rare signals drops, much of it within the first half hour.

Lisanne Bainbridge's 1983 paper *Ironies of Automation* described the trap: the machine takes the routine work and leaves the person the hardest cases, while removing the practice needed to handle them.

Skills do not all fade equally. A 2014 study of airline pilots by Casner and colleagues found that hand-control skills held up fairly well, while thinking skills, such as keeping track of position and diagnosing instrument failures, slipped more. [Inference] In a fab, expect diagnosis to need practice at least as much as button-pressing does.

#### Misconception 1: "Add a supervisor and errors get caught"

> [!question] Predict  
> A vendor adds a **digital twin** (a computer model updated with live data) beside the oven. The twin takes its temperature from the same drifting sensor. The supervisor now watches both. Does the catch chance rise?

> [!check]- Answer & Why  
> **Refute:** No. The twin receives the same wrong reading, so it agrees with the screen. This is a common-cause failure: two views fail together. Agreement can even reduce doubt.
>
> A twin whose physical model leaves out an important effect has a second problem. Live data does not add the missing mechanism.
>
> **Repair:** A supervisor adds protection only when all four links work. Give them a clue that does not depend on the thing being checked, a signal that reaches them, the skill to read it and time to act.

#### Misconception 2: "Automate the task and you no longer need skilled people"

> [!question] Predict  
> A line automates its wafer handling, and the manual handlers move elsewhere. What skilled work remains on the day the system stops?

> [!check]- Answer & Why  
> **Refute:** Someone must notice the stop, find the cause, locate every wafer, decide which are still usable, move urgent work by hand and restart safely.
>
> **Repair:** Automation *moves* skill from routine action to exceptions, diagnosis, repair and fallback. These jobs happen less often and are often harder, so they need deliberate practice.

#### Boundaries: when a person is the wrong safeguard

- **Harm arrives faster than a person can respond.** Use an automatic stop, then bring people in.
- **The fault is invisible to human senses and current displays.** Add an independent measurement first.
- **The step cannot be done by hand,** such as work inside a sealed vacuum machine. The fallback is a safe stop and repair.

Full automation is not always better than human flexibility, and the reverse is also false. Machines can check a reading every second without boredom. People can often handle a case nobody planned for, provided they are still prepared.

#### Graceful fallback to manual work

A fallback is **graceful** when the system loses speed without losing safety or control.

```mermaid
stateDiagram-v2
    Automatic --> SafeHold: trigger fires
    SafeHold --> Manual: named lead takes over
    SafeHold --> Stopped: no safe manual method
    Manual --> Verify: fault repaired
    Stopped --> Verify: fault repaired
    Verify --> Automatic: records match reality
    Verify --> SafeHold: mismatch found
```

A usable plan answers six questions: What **triggers** it? What is the **safe hold**? **Who** takes over? What can they **see**? What do they **do**, and in what order? Who allows the **return**? It also has to be **practised**.

#### Worked example: the wafer carrier system fails

An automatic system makes 40 moves per hour with carriers (closed boxes of wafers). Fifteen of those feed the bottleneck tool. One trained person can make 10 manual moves per hour, and two are available. The outage lasts 3 hours.

**Step 1: find the manual rate.** $2 \times 10 = 20$ moves per hour. The fallback runs at half speed.

**Step 2: protect the bottleneck.** Make its 15 moves first, because output lost there limits the whole line. This leaves 5 moves per hour for everything else.

**Step 3: find the backlog.** $(40 - 20) \times 3 = 60$ waiting moves.

**Step 4: plan recovery.** Suppose the repaired system can make 50 moves per hour while 40 new ones keep arriving. It clears 10 extra per hour, so $60 / 10 = 6$ hours. A 3-hour fault causes disruption for about 9 hours in total.

**Step 5: assign the jobs.**

| Who | Does what | Why this person |
| --- | --- | --- |
| Shift lead | Declares manual mode, sets priorities, approves restart | One clear decision-maker prevents conflicting moves |
| Two trained movers | Move carriers in priority order and record each move | The system's location records go stale without this |
| Equipment technician | Diagnoses and repairs | Keeps repair from competing with moving |
| Process engineer | Checks wafers that exceeded a waiting-time limit between steps | Some process results degrade while wafers wait |

### Contrasting Cases

| Case | Set-up | Prediction | Deciding feature |
| --- | --- | --- | --- |
| **A: likely catch** | Independent thermometer, gap alarm, trained person, hours before harm | Good chance of catching | All four links are supported |
| **B: rubber stamp** | Approver sees 200 proposed changes per hour, nearly all correct | Likely to approve a bad one | 18 seconds each, and habit says "yes" |
| **C: matching screens** | Digital twin and dashboard share one sensor | Misses sensor drift | No independent clue |
| **Non-example of fallback** | A red stop button and an unread binder | Can stop, but cannot keep working in a controlled way | No named people, no practised method, no return check |

A stop button can be a sensible **safe hold**. It is only the first part of a fallback.

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> Name the four links of a catch. Explain how a long run without faults can weaken two of them.

> [!check]- Answer & Why  
> Visible, noticed, recognised, acted on in time. A long quiet run weakens **noticed**, because attention fades and nobody expects trouble. It weakens **recognised** and **in time**, because fault patterns and manual skills go unpractised.

> [!question] 2. Discrimination  
> Which is safer against a slowly drifting sensor?  
> (i) Three experienced people watching the controller screen.  
> (ii) One trained person comparing it hourly with a separate, checked instrument.

> [!check]- Answer & Why  
> **(ii).** Three people reading one wrong number still share $V = 0$ for this drift. More watchers can help with noticing, but cannot create a missing clue. The hourly check is safe only if the drift is slow compared with the checking gap.

> [!question] 3. Novel transfer  
> Software adjusts exposure dose on 12 lithography tools. One night engineer monitors all of them. Each tool raises 5 false alarms per hour. After a real alarm, the engineer needs 10 minutes to reach the tool and understand it, and each tool exposes one wafer per minute. The pitch says, "A human oversees everything." Predict the outcome and say who does what on a fault.

> [!check]- Answer & Why  
> **Prediction: late or missed catches.** There are $12 \times 5 = 60$ false alarms per hour, one per minute on average, which buries the real one. Even after noticing it, 10 minutes means about 10 more wafers exposed on the faulty tool.
>
> **One sound assignment:**
>
> - **Software:** automatically hold the affected tool when an independent measurement disagrees.
> - **Night engineer:** confirm the alarm, keep the tool held and check which wafers ran since the last good measurement.
> - **Process engineer on call:** decide what happens to suspect wafers and approve a restart.
> - **Equipment technician:** repair the cause.
> - **Before launch:** cut false alarms, set how often wafers are independently measured, and drill the handover.
>
> Manual dose adjustment should not be the default fallback unless it has been shown safe. A held tool may be the better choice.

> [!question] 4. Spiral link: the "99% accurate" inspector  
> An automatic inspector checks 1,000 wafers, of which 10 are bad. It catches 99% of bad wafers and wrongly flags 2% of good ones. A person reviews every flag. What share of flags are false, and which link is at risk?

> [!check]- Answer & Why  
> True flags: $10 \times 0.99 = 9.9$. False flags: $990 \times 0.02 = 19.8$. False share: $19.8 / (9.9 + 19.8) \approx 0.67$.
>
> About two of every three flags are false. The reviewer may learn to dismiss them, which weakens **recognised**. Also, the 0.1 bad wafer per 1,000 that is missed on average never reaches this reviewer at all, because it raises no flag.

> [!question] 5. Spiral link: cross-examine the smart-control pitch  
> "Our self-tuning controller has a digital twin, and your operator can take over at any time." Write three questions that test the last claim.

> [!check]- Answer & Why  
> Strong questions target separate weak points:
>
> 1. **What can the operator see that does not come from the controller's own sensors and model?** This tests visibility.
> 2. **How long does a takeover take, compared with the time until harm, including loop delay?** This tests whether action can arrive in time.
> 3. **When did an operator last run this manually, under conditions like a real fault?** This tests skill and the fallback itself.
>
> Also worth asking: what happens outside the validated operating range? "Can take over" describes permission. It does not show ability.

### Retention Anchors

**Primitives**

- **Role:** operator, approver, monitor or exception handler
- **Catch chain:** visible → noticed → recognised → acted on in time
- **Graceful fallback:** trigger, safe hold, named people, independent view, ordered actions, checked return, practice

**Causal edges**

- Rare faults and passive watching → weaker noticing
- Less practice → slower, weaker diagnosis
- Shared sensor or model → views fail together
- Manual rate below arrival rate → backlog grows
- Small recovery margin → long recovery after a short outage

**Refuted misconceptions**

- "A supervisor guarantees a catch." A person is a chain of links, and any one can break.
- "Automation removes the need for skill." It changes which skills are needed and makes them harder to keep.
- "A digital twin is a second opinion." Not if it shares the same bad input or faulty model.

## Unaided: audit a lights-out factory pitch

## Unaided: audit a lights-out factory pitch

### Advance Organizer

A **lights-out** pitch proposes a factory with no workers on the floor, so the lights could be off.

**Goal:** given a pitch you have not seen, sort its tasks into **automate**, **assist** (a machine helps, a person decides) or **keep manual**. Then name the slowest step and the failure costs the pitch left out.

**What you need already:**

- **Volume, variety and changeovers (ch07.it04):** high volume of one stable product favours dedicated machines, while frequent product switches favour flexible machines or people.
- **People in the loop (ch07.it05):** people who only watch a machine lose attention and skill, yet may be called in for the hardest moments.

**Use this procedure** when someone proposes replacing people with machines. It reuses your habit from *cross-examine a smart-control pitch* (ch06.it07): find what the claim silently assumes.

### A reversal to keep in mind

This connects to *The factory that took robots out* (ch07.it01). In 2018, Tesla's CEO Elon Musk admitted the company had relied too heavily on robots to build the Model 3, and it scrapped a complex conveyor system ([Fortune](https://www.fortune.com/2018/04/13/tesla-elon-musk-robot-human-model-3/)). One robot placed fibreglass padding on battery packs. It frequently failed to pick up the material and stopped the line, and Musk said the part turned out to be unnecessary ([BGR](https://bgr.com/?p=5627900)). [Fortune](https://www.fortune.com/2018/04/13/tesla-elon-musk-robot-human-model-3/)[bgr](https://bgr.com/?p=5627900)

[Inference] This is a company's own account plus press reporting, not a controlled comparison. It shows that over-automation can hurt, not that people always beat robots.

> [!question] Entry Prediction  
> A plant builds thermostat circuit boards in four stations, one after another. Each rate is the good boards per hour that station can handle today.
>
| Station | Task | Today | Rate |
| --- | --- | --- | --- |
| A | Place chips on the board | Machine | 500 |
| B | Check solder joints | Camera plus person | 450 |
| C | Plug a floppy ribbon cable into the screen | People | 400 |
| D | Power up and test | Machine | 360 |
>
> The pitch says: "A 500-per-hour robot replaces the cable team. Zero operators. Output up 50%." What happens to output?

> [!check]- Answer & Why  
> Output cannot rise 50%, and it will probably **fall**. Station D is the **bottleneck** (the slowest step), so the line makes at most 360 per hour however fast C becomes. A robot that struggles with floppy parts can also drop below 360 and become the new bottleneck.
>
> The naive mistake is to compare the robot's top speed with the people it replaces, instead of asking what limits the whole line.

### Conceptual Why + Worked Example

#### Three tools

**1. Task-by-task automation fit.** Judge each task separately, never "the factory". One line can contain a task ideal for a machine next to one that defeats it.

**2. Failure-cost inventory.** For each proposed machine, list what can go wrong, how often, how it is noticed, who recovers it and what each event loses. A pitch usually describes the machine while it is running. This list describes it when it is not.

**3. Hybrid work cell design.** A **work cell** is a group of neighbouring stations run as one unit. In a hybrid cell, machines and people each have named tasks, named handoffs, a **buffer** (a small stock of parts waiting between stations) and a **fallback** (what happens when a machine stops).

Here is the thermostat line kept as a hybrid cell. Follow a board from the placement station to the tester, and notice where the person judges and where the parts wait.

<!-- tapestry-visual:start id=ch07.it06.v1 -->
![Top view of a line where a machine places chips, a camera flags boards for a person, people plug in cables, boards wait in a small rack, then an automated tester checks them.](Attachments/ch07_it06_v1.jpg)
*A hybrid cell: each task has its own owner, and a buffer absorbs short stops.*
<!-- tapestry-visual:end id=ch07.it06.v1 -->

#### The sorting path

The questions below are a teaching rule of thumb, not an industry standard.

```mermaid
flowchart TD
    T["Take one task"] --> N{"Does it need to exist?"}
    N -- "No" --> X["Remove it"]
    N -- "Yes" --> H{"Can a person do it safely and precisely enough?"}
    H -- "No" --> M["Automate, with a safe stop and a person to diagnose"]
    H -- "Yes" --> V{"How well can a machine sense and handle it?"}
    V -- "Poorly" --> K["Keep manual"]
    V -- "Routine cases only" --> S["Assist: machine does routine part, person decides the rest"]
    V -- "Reliably" --> W{"Still worth it after failure costs?"}
    W -- "No" --> K
    W -- "Yes" --> A["Automate"]
```

"Reliably" means across the **validated operating range**: the conditions under which the machine has actually been tested.

#### Step 1: sort each task

| Station | What the task is like | Sort | Why |
| --- | --- | --- | --- |
| A: place chips | Identical parts, fixed positions | Automate | Little variation |
| B: check joints | Most joints clear, some ambiguous | Assist | Camera screens, person judges doubtful ones |
| C: plug cable | Cable bends differently each time | Keep manual | Hard to grip and align |
| D: test | Same electrical test every time | Automate | Clear pass or fail rule |

#### Step 2: find the bottleneck

Do this before pricing anything, because speeding up a non-bottleneck adds no output. Today the line rate is the smallest of 500, 450, 400 and 360, which is **360 at station D**.

#### Step 3: take inventory of the cable robot's failures

The numbers are invented for practice. The robot's top speed is 500 per hour. It runs 14 minutes on average between jams, and a nearby person clears a jam in 6 minutes. With nobody on the floor, getting someone there adds 9 minutes.

**Uptime** is the share of time the machine is running:

$$
\text{uptime}=\frac{\text{run time}}{\text{run time}+\text{stop time}}
$$

- Person nearby: $14/(14+6)=0.70$, so $500\times0.70=350$ per hour.
- Lights out: $14/(14+15)\approx0.48$, so $500\times14/29\approx241$ per hour.

The key step is that **removing the person changes the uptime itself**. A robot figure measured with engineers standing beside it does not carry over to an empty floor.

This is generous to the pitch: it assumes full speed, perfect quality and no new stops at other stations. Buffers cannot rescue it either. They cover short stops, but if station C *averages* less than station D needs, any buffer eventually empties.

#### Step 4: extend the inventory to the other losses

| Failure | How big | What the pitch must answer |
| --- | --- | --- |
| Cable jam | 24 per 8-hour shift with a person nearby | Who clears it, and how fast? |
| Camera with no person: good boards flagged | See below | Scrap them, or pass doubtful ones? |
| Placement machine or tester stops | Not given | Ask for stop frequency and length |
| Robot out for a whole day | Not given | Can anyone still plug cables by hand? |

For the camera, suppose 1% of boards are bad, it catches all of those, and it wrongly flags 5% of good ones. At 360 boards per hour:

$$
\text{real flags}=360\times0.01=3.6 \qquad \text{false flags}=360\times0.99\times0.05\approx17.8
$$

Most flagged boards are good, because good boards vastly outnumber bad ones (the **base rate**). Without a person, about 18 good boards an hour are discarded, or the camera is loosened and risks passing bad ones.

The last row matters too. Lisanne Bainbridge's 1983 paper *Ironies of Automation* argued that automating most of the work leaves operators responsible for what cannot be automated, while they no longer practise the needed skills ([Automatica 19(6)](https://doi.org/10.1016/0005-1098(83)90046-8)). [wikipedia](https://wikipedia.com/wiki/Lisanne_Bainbridge)

#### Step 5: design the cell and answer the pitch

| Option | Rate at C | Line rate | Change from today |
| --- | --- | --- | --- |
| Today | 400 | 360 | none |
| Cable robot, person nearby | 350 | 350 | about 3% lower |
| The pitch, lights out | 241 | 241 | about 33% lower |
| Keep cable team, add second tester (D = 720) | 400 | 400 | about 11% higher |

The best output here comes from adding machinery **at the bottleneck**, keeping people where parts vary, and keeping a person on the camera's doubtful cases. The goal is good output at acceptable cost and risk, **not the highest share of automated tasks**.

A model reply: *"Testing limits this line, so a faster cable station adds nothing. Unattended, your robot becomes the bottleneck at about 241 per hour. Show us jam rates, recovery times and what happens to flagged boards."*

### Faded Example

A chip test-and-pack plant ships **trays** (flat holders of chips). The pitch: "A robot arm packs every order. Lights out."

- Testers handle 280 trays per hour, and manual packing handles 300.
- The robot's top speed is 400. It runs 27 minutes between stops. A stop lasts 3 minutes with a person nearby and 13 minutes without.
- The robot has a one-time cost of $480,000 and claims to save $0.12 per tray.
- With a person nearby, clearing and repacking costs average $0.04 per tray.
- The plant expects to pack 5,000,000 trays before the tray design changes.

> [!question] Fill Step 1: sort these three tasks  
> (a) Carry identical trays along a fixed route. (b) Decide what to do with a tray that arrived cracked in an unfamiliar way. (c) Pack mixed orders with frequently changing contents.

> [!check]- Answer & Why  
> (a) **Automate:** same object, same path.  
> (b) **Keep manual:** rare and varied, so there is little to program or test against.  
> (c) **Assist** is a sensible start: a screen and scanner tell the packer what goes in and catch mistakes, while hands absorb the variety. Full automation needs evidence about changeover time and stops across the real product mix.

> [!question] Fill Steps 2 and 3: rates and bottleneck  
> Find the robot's rate with and without a person. What is the line rate in each case?

> [!check]- Answer & Why  
> With a person: $27/30=0.90$, so $400\times0.90=360$. The line stays at **280**, limited by the testers.  
> Lights out: $27/40=0.675$, so $400\times0.675=270$. The line falls to **270**.
>
> A robot with a higher top speed than the testers still becomes the bottleneck once recovery is slow.

> [!question] Fill Step 4: break-even with failure costs  
> Keep a person nearby. Find the break-even volume as claimed, then with failure costs included. Does the choice flip?

> [!check]- Answer & Why  
> As claimed: $480{,}000/0.12=4{,}000{,}000$ trays.  
> With failures: the saving is $0.12-0.04=0.08$, so $480{,}000/0.08=6{,}000{,}000$ trays.
>
> At 5,000,000 expected trays, the choice **flips**: the claim says the robot pays for itself, but the failure costs say it does not. A design that stays in use for longer, or fewer failures, could flip it back.

### Boundary Conditions & Failure Modes

| Where the simple procedure breaks | What to do instead |
| --- | --- |
| People cannot do the task: placement is too fine, chemicals are hazardous, or people would shed particles that cause killer defects | Automate. The fallback is a **safe stop**, not hand work |
| No buffers between stations | Do not just take the slowest rate. Uptimes of stations in series multiply: two at 0.90 give about 0.81, if they stop independently |
| Stop data come from a lab demo or short trial | Treat volume-production uptime as unknown |
| New product, so failure frequencies are unknown | Write "unknown" in the inventory, never zero, and find the flip point |
| Volume, variety or machine ability changes | Sort again. "Keep manual" is not permanent |
| Pitch says a **digital twin** (a live-updated computer model) removes the need for people | Ask where it was validated. Live data cannot add a failure cause the model leaves out |

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A lamp-electronics line has three stations in series with ample buffers.
>
| Station | Today | Today's rate per hour | Proposed robot |
| --- | --- | --- | --- |
| Screw on a metal cooling plate (identical parts) | People | 200 | Top speed 300; runs 57 min between stops; 3 min to clear |
| Solder two loose wires (positions vary) | People | 260 | Top speed 320; runs 12 min between stops; 4 min to clear |
| Light-up check | Machine | 500 | No change |
>
> With nobody on the floor, each stop lasts 8 minutes longer. The pitch automates both manual stations, runs lights out and claims 250 per hour.
>
> Sort the tasks, test the claim, propose a cell and list two omitted costs.

> [!check]- Answer & Why  
> **Sort:** screwing: automate. Wire soldering: keep manual, or assist with a holder that positions the board. Light check: stays automated.
>
> **Pitch:** screwing gets $300\times57/68\approx251$. Soldering gets $320\times12/24=160$. The line makes **160**, which is 20% below today and far below 250.
>
> **Hybrid cell:** the screw robot with a person nearby gets $300\times57/60=285$. Manual soldering stays at 260. The line makes **260**, 30% above today, beating the pitch's own claim with less automation. Screwing was the bottleneck, so automating it helps. Soldering is the next bottleneck.
>
> Keeping the soldering robot, even attended, gives $320\times12/16=240$, which is less than 260.
>
> **Omitted costs (any two):** jam recovery labour, parts damaged in jams, slower recovery when unattended, loss of hand-soldering skill, no fallback if a robot is down for long.

> [!question] Transfer: a new setting  
> A packaging firm pitches: "Our lights-out line joins five small chips (**chiplets**) into each 3 nm product. A digital twin predicts every fault, so no engineers are needed on site."
>
> Each attach step normally succeeds 98% of the time, independently. Suppose an unnoticed drift lowers this to 93% on a new, larger base plate. What do you sort where, what is lost per 1,000 packages, and what is wrong with the reasoning?

> [!check]- Answer & Why  
> **Sort:** moving parts and attaching chiplets: automate, because hands cannot place them finely or consistently enough. Routine image checks: assist. Diagnosing an unfamiliar defect pattern and deciding to restart: keep with an engineer, helped by the data.
>
> **Loss:** $0.98^5\approx0.904$ and $0.93^5\approx0.696$, so about 904 good packages become 696. That is about 208 more failed packages, and each may waste chiplets that had already tested good.
>
> **Reasoning:** a new, larger plate may bend differently when heated. If the twin was never validated on it, or omits that bending, it can report normal operation while failures pile up. The inventory needs inspection delay, who responds and how the line stops safely. "3 nm" is a product label and says nothing about how reliably the parts can be joined.

### Retention Anchors

**Decision triggers**

| When you hear | Do this |
| --- | --- |
| "No workers needed" | Split the line into tasks |
| "Our robot is faster" | Find the line's bottleneck first |
| "99% uptime" | Ask who was nearby when it was measured |
| "AI or a twin handles exceptions" | Ask which exceptions were tested |

**Invariants**

- With ample buffers, the slowest average station sets the line rate.
- Longer recovery lowers uptime, even if the machine is unchanged.
- Every automated task needs a named fallback: hand work or a safe stop.

**Common error traps**

- Treating a higher automation percentage as the goal.
- Comparing a robot's top speed with people's real rate.
- Forgetting that skills fade before the day they are needed.
- Swinging to the opposite error: some tasks really must be automated.

**The whole procedure:** split, sort, find the bottleneck, inventory the failures, design the cell, answer the claim.

## Chapter 7 Synthesis: Automation on the Floor: Bottlenecks, Flexibility and People

The chapter comes down to one question: **does this change help the whole line ship more good units, at an acceptable cost, even on a bad day?**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    NEED["Is the job needed at all?"] --> TASK["Split the line into tasks"]
    TASK --> VAR["Task variability<br/>unit-to-unit differences"]
    TASK --> MIX["Product mix<br/>designs, volumes, switches"]

    VAR --> EXC["Exception rate e"]
    EXC --> COST["Cost per good unit"]
    MIX --> CHOICE["Manual, flexible or dedicated"]
    CHOICE --> COST
    MIX --> CO["Changeover time"]
    CO --> CAP["Station capacity"]
    CO --> BATCH["Pressure for bigger batches"]
    BATCH --> WIP["Work in progress"]

    UP["Station uptimes"] --> LINE["Line output"]
    CAP --> BN["Bottleneck"]
    BN --> LINE
    BUF["Buffers and bypasses"] --> LINE
    BUF -->|buffers add| WIP
    WIP -->|"Little's law: T = I / R"| TIME["Time inside"]
    LINE -->|sets R| TIME

    EXC --> PEOPLE["People handle exceptions"]
    PEOPLE --> CATCH["Visible, noticed,<br/>recognised, acted on"]
    RARE["Rare faults, little practice"] -->|weakens| CATCH
    CATCH --> REC["Recovery time"]
    REC --> UP
    REC --> COST
    LINE --> VERDICT["Automate, simplify,<br/>keep manual or delete"]
    COST --> VERDICT
    TIME --> VERDICT
```

Follow the loop near the bottom. Automation changes what people practise, practice affects recovery time, and recovery time affects uptime.

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when... | Use the second when... | Failure if you mix them up |
| --- | --- | --- | --- |
| **Task variability** vs **product variety** | Units differ in ways that change the motion, even within one design | You make several designs and must switch between them | You buy quick changeover but still cannot handle a bent or tangled part |
| **Station uptime** vs **line uptime** | Judging one machine | Judging a series of machines (multiply if stops are independent and there are no buffers) | You promise far more output than the line can ship |
| **Multiply uptimes** vs **take the slowest average station** | There are no buffers | Buffers are ample enough to absorb stops | You underestimate or overestimate line output |
| **Bottleneck** vs **non-bottleneck** improvement | You want more output and there is demand and supply for it | You have another goal, such as safety or quality | You pay for speed that ships nothing extra |
| **Buffer** vs **bypass** | You want to stop one station's halt from spreading | You want the stopped station's work to continue another way | A buffer empties or fills during a long stop, or a bypass has nobody able to run it |
| **Throughput** vs **time inside** | Asking how many finish per hour | Asking how long each unit stays | A bigger batch looks like pure gain while waiting gets longer |
| $R$ in **Little's law** vs $R$ in **exception cost** | $R$ is units per unit of time | $R$ is the cost of one rescue | You put a cost into a flow equation, or a rate into a cost |
| **Safe hold** vs **manual fallback** | Continuing would be unsafe or would make bad units | People can safely do the work at a known rate | "We'll do it by hand" turns out to be impossible |
| **Another screen** vs **independent view** | You only need to display the same data more clearly | You need to catch a wrong sensor or model | Both views agree and both are wrong |

### Interleaved Practice Set

Try each one before opening the answer.

> [!question] 1. The faster robot  
> Three stations run in series with no buffers. Their stops are independent and all units are good.
>
| Station | Speed when running | Uptime |
| --- | --- | --- |
| A | 40 units/h | 95% |
| B | 30 units/h | 80% |
| C | 50 units/h | 90% |
>
> You can fund one change:
>
> - **Option 1:** raise C's speed to 80 units/h.
> - **Option 2:** add a manual bypass at B that runs at half B's speed whenever B is down.
>
> Which gives more output? What must be true for your answer to hold on the floor?

> [!check]- Answer & Why  
> **Today:** line uptime is $0.95 \times 0.80 \times 0.90 = 0.684$. B is the slowest, so output is $30 \times 0.684 = 20.5$ units/h.
>
> **Option 1:** still 20.5 units/h. C was never setting the pace, and its uptime has not changed.
>
> **Option 2:** B's effective uptime becomes $0.80 + 0.20 \times 0.5 = 0.90$. Output is $30 \times (0.95 \times 0.90 \times 0.90) = 23.1$ units/h, about 12.5% more.
>
> **What must be true:** someone is available, can notice the stop, knows the manual method and can start it promptly. Any delay in starting reduces the gain.

> [!question] 2. The bigger batch  
> A cell takes 4 minutes per unit and 1 hour per changeover. It has plenty of orders.
>
> - With batches of 30, average work in progress is 40 units.
> - With batches of 60, average work in progress is 72 units.
>
> Find the throughput and average time inside for each. Would your advice change if demand were only 9 units/h?

> [!check]- Answer & Why
>
| Batch | Time per batch | Throughput | Time inside, $T = I/R$ |
| --- | --- | --- | --- |
| 30 | 2 h running + 1 h changeover | 10 units/h | $40/10 = 4$ h |
| 60 | 4 h running + 1 h changeover | 12 units/h | $72/12 = 6$ h |
>
> Bigger batches give 20% more output, but each unit stays 50% longer. The choice depends on which matters more.
>
> **At 9 units/h of demand:** batches of 30 already have enough capacity. Bigger batches cannot create more orders, so they are likely to add only stock and waiting. Keep the smaller batch.
>
> Do not reuse 72 units in that case. Work in progress would need to be measured again.

> [!question] 3. The robot that almost pays  
> A robot costs 20¢ per unit to run. Each rescue costs 800¢, and 5% of units need one. A person costs 50¢ per unit and needs no one-time investment.
>
> Standardised trays would cut the rescue rate to 2%. The robot and trays together cost USD 42,000.
>
> 1. Does the robot ever break even without the trays?
> 2. With the trays, what volume does it need?
> 3. What new people risk does the improvement bring?

> [!check]- Answer & Why
>
> 1. **No.** $v_r + eR = 20 + 0.05 \times 800 = 60$¢, which is above 50¢. More volume cannot fix a loss on every unit.
> 2. **300,000 units.** The new running cost is $20 + 0.02 \times 800 = 36$¢, saving 14¢ per unit. USD 42,000 ÷ USD 0.14 = 300,000.
> 3. **Rarer faults can weaken noticing and practice.** At a 2% rescue rate, the running-cost saving disappears if a rescue reaches $(50 - 20)/0.02 = 1{,}500$¢. Plan practice and measure real recovery cost.

> [!question] 4. Thirty minutes down  
> Boxes reach a robot palletiser at 60 per hour. It stops for 30 minutes. A trained person can palletise 40 per hour, starting immediately. After restart, the robot can run at 66 per hour.
>
> 1. How long does it take to clear the backlog?
> 2. What if nobody can do the job by hand?
> 3. A digital twin reads the same gripper sensor as the robot. Can it confirm that a box is really held?

> [!check]- Answer & Why
>
> 1. The backlog grows by $(60 - 40) \times 0.5 = 10$ boxes. After restart, only $66 - 60 = 6$ boxes/h are spare capacity. Recovery takes $10/6 = 1.67$ h, or **100 minutes**.
> 2. The backlog is 30 boxes, so recovery takes $30/6 =$ **5 hours**. This assumes boxes keep arriving and there is room to hold them.
> 3. **Not independently.** If the sensor is wrong, the twin can repeat the error. Use a separate check, such as a camera or a person looking directly where it is safe to do so.

### Novel Transfer Challenge

> [!question] The hotel laundry pitch  
> A laundry washes, dries and folds hotel sheets. Ample trolleys buffer the stations.
>
| Station | Speed when running | Uptime |
| --- | --- | --- |
| Washing | 500 sheets/h | 98% |
| Drying | 400 sheets/h | 95% |
| Hand folding | 450 sheets/h | treat as 100% |
| Proposed folding robot | 600 sheets/h | 90% |
>
> A vendor says: "Our robot folds 33% faster, so you will ship more and need no folders."
>
> - 80% of sheets are flat and 20% are fitted.
> - The robot costs 2¢ per sheet to run, and each rescue costs 150¢.
> - It needs a rescue for 0.5% of flat sheets and 10% of fitted sheets.
> - Hand folding costs 6¢ per sheet.
>
> Answer these:
>
> 1. Will the line ship more?
> 2. Which sheets should the robot fold?
> 3. You keep one folder who can fold 150 sheets/h and you send only flat sheets to the robot. What happens during a 1-hour robot stop, and how long is recovery?

> [!check]- Answer & Why  
> **1. No.** With ample buffers, the slowest average station sets the rate. Drying averages $400 \times 0.95 = 380$ sheets/h. Both hand folding (450) and the robot ($600 \times 0.90 = 540$) are already faster.
>
> **2. Flat sheets only.**
>
| Sheet type | Robot running cost | Hand cost | Better choice |
| --- | --- | --- | --- |
| Flat | $2 + 0.005 \times 150 = 2.75$¢ | 6¢ | Robot |
| Fitted | $2 + 0.10 \times 150 = 17$¢ | 6¢ | Hand |
>
> Giving the robot everything averages 5.6¢, which looks slightly cheaper than 6¢. Splitting the work averages **3.4¢**. The single average hides a task that loses money.
>
> These figures exclude the robot's purchase cost. You still need to check that the volume repays it.
>
> **3. A backlog builds quickly.** Flat sheets arrive at $0.8 \times 380 = 304$/h and fitted sheets at 76/h. After doing the fitted sheets, the folder has $150 - 76 = 74$/h spare. The flat-sheet backlog grows by $304 - 74 = 230$ in one hour.
>
> After restart, the robot has about $540 - 304 = 236$/h spare, so recovery takes about **an hour**.
>
> **Verdict:** reject "ship more" and "no folders". Consider a split cell, provided the savings repay the investment, there is room for the backlog, and the folder has a practised restart and fallback routine. If the real goal is more output, look at drying first.


# Capital Bets: ROI, Fab Theses and Unaided Verdicts

## Payback and what it hides

## Payback and what it hides

### Advance Organizer

A vendor says, "This robot pays for itself in two years." By the end of this unit you can rebuild that number from the full list of gains and costs, and say what it leaves out.

**Prerequisites in one line each:**

- **Break-even:** a one-time cost is recovered bit by bit from the amount each unit saves or earns.
- **Uptime and effectiveness:** when one station in a chain stops, the chain can stop, and lost time becomes lost good output.
- **Volume, variety and changeovers:** a machine built for one product can lose its value when the product changes.

**Three new terms:**

| Term | Plain meaning |
| --- | --- |
| **Up-front cost** vs. **running cost** | Money paid once to get started, vs. money paid again every year of operation |
| **Yearly net cash flow** | Money gained in a year minus money spent or lost in that year, *compared with not doing the project* |
| **Payback period** | Time until the yearly net amounts add up to the up-front cost |

**Use this procedure** when someone proposes spending money now to gain money later: a robot, an inspection camera, new software. All figures here are invented for teaching and are before tax.

> [!question] Entry Prediction  
> A robot that loads trays of chips into testing machines costs $400,000. It replaces work that costs $200,000 a year in wages. The vendor says payback is $400{,}000 \div 200{,}000 = 2$ years.
>
> Do you expect the real payback to be shorter, the same or longer? Name two things the vendor's sum leaves out.

> [!check]- Answer & Why  
> **Most likely longer.** The price tag is rarely the whole up-front cost. The robot must be *integrated* (connected to the testers and factory software), staff must be trained, and production may stop during installation. Every year it also needs maintenance and support, and it will sometimes break down.
>
> Some omissions can work in the project's favour, such as fewer dropped trays. That is why you list both sides instead of just adding a safety margin.

### Conceptual Why + Worked Example

#### Why the steps work

Think of the up-front cost as a hole you dig on day one. Each year you shovel back only what is *left over*: gains minus running costs. Payback is the moment the hole is level again.

This is break-even with time in place of units. There, you divided a one-time cost by the saving per unit. Here, you divide it by the net saving per year.

```mermaid
flowchart TD
G["Yearly gains<br/>wages no longer paid, less scrap"] -->|add| N["Yearly net cash flow"]
R["Yearly running costs<br/>maintenance, fees, support, downtime"] -->|subtract| N
U["Up-front cost<br/>machine, integration, training, install stop"] -->|amount to recover| P["Payback period"]
N -->|rate of recovery| P
P -.->|does not show| X["Later years, total gain,<br/>timing inside the period, risk"]
```

#### The robot loader, fully priced

**Step 0: Fix the baseline.** The alternative is to keep loading by hand. Count only what *changes* compared with that.

**Step 1: Add the up-front costs.**

| Item | Amount | Why it counts |
| --- | --- | --- |
| Robot | $400,000 | The quoted price |
| Integration | $120,000 | It does nothing useful until connected |
| Training | $20,000 | Staff must learn to run and recover it |
| Earnings lost while the line stops for installation | $60,000 | Money the project causes you to lose |
| **Total** | **$600,000** |  |

**Step 2: Add the yearly gains.**

| Item | Amount | Why it counts |
| --- | --- | --- |
| Wages no longer paid | $200,000 | This money really stops leaving |
| Fewer dropped trays (less scrap, meaning ruined product) | $30,000 | A gain the vendor's sum missed |
| **Total** | **$230,000** |  |

**Step 3: Add the yearly running costs.**

| Item | Amount | Why it counts |
| --- | --- | --- |
| Maintenance and spare parts | $35,000 | Moving parts wear out |
| Software fee | $10,000 | Charged every year |
| Technician time | $25,000 | New work the robot creates |
| Downtime: 40 extra hours × $1,000 per hour | $40,000 | Stops beyond what hand loading caused, where output is never made up |
| **Total** | **$110,000** |  |

**Step 4: Find the yearly net cash flow.** Subtract, because running costs eat into the gains before anything goes back in the hole.

$$
230{,}000 - 110{,}000 = 120{,}000 \text{ per year}
$$

**Step 5: Divide.** This shortcut works because every year is assumed to be the same.

$$
\text{payback} = \frac{\text{up-front cost}}{\text{yearly net cash flow}} = \frac{600{,}000}{120{,}000} = 5 \text{ years}
$$

The vendor said 2 years. The full count says 5. **Labor saved is one line in the ledger, not the whole return.**

#### When the years are not equal

New equipment often starts badly while people learn its faults. Suppose year 1 nets only $60,000, and later years net $120,000. Now keep a running total instead of dividing once.

| End of year | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Net that year (thousands) | −600 | +60 | +120 | +120 | +120 | +120 | +120 |
| Running total (thousands) | −600 | −540 | −420 | −300 | −180 | −60 | +60 |

The total crosses zero during year 6. It needs 60 of that year's 120, which is half a year, so payback is **5.5 years**. This assumes money arrives evenly through the year.

#### What payback hides

Now compare the robot (**A**, using the steady 5-year case) with a smaller option (**B**): a powered lifting aid, with a person still doing the loading.

| Option | Up-front | Yearly net | Payback |
| --- | --- | --- | --- |
| A: robot | $600,000 | $120,000 | 5 years |
| B: person plus lifting aid | $150,000 | $50,000 | 3 years |

B pays back sooner. Assume both are useful only as long as the current tray design stays in use, and follow the running totals.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 340" width="100%" role="img" font-family="sans-serif" font-size="13">  
<title>Running cash totals for options A and B (svg_diagram)</title>  
<text x="60" y="20" fill="currentColor" font-weight="bold">Running total, thousands (svg_diagram)</text>  
<line x1="60" y1="40" x2="60" y2="295" stroke="currentColor" stroke-width="1" />  
<line x1="60" y1="170" x2="580" y2="170" stroke="currentColor" stroke-width="1" stroke-opacity="0.6" />  
<text x="52" y="54" fill="currentColor" text-anchor="end">+600</text>  
<text x="52" y="174" fill="currentColor" text-anchor="end">0</text>  
<text x="52" y="294" fill="currentColor" text-anchor="end">−600</text>  
<line x1="60" y1="290" x2="580" y2="50" stroke="`#3b7ddd`" stroke-width="3" />  
<line x1="60" y1="200" x2="580" y2="100" stroke="`#e07b24`" stroke-width="3" stroke-dasharray="8 5" />  
<circle cx="216" cy="170" r="5" fill="`#e07b24`" />  
<circle cx="320" cy="170" r="5" fill="`#3b7ddd`" />  
<circle cx="394" cy="136" r="5" fill="currentColor" />  
<text x="212" y="158" fill="currentColor" text-anchor="end">B pays back: year 3</text>  
<text x="328" y="190" fill="currentColor">A pays back: year 5</text>  
<text x="384" y="120" fill="currentColor" text-anchor="end">equal totals: year 6.4</text>  
<text x="500" y="45" fill="currentColor" text-anchor="end">A (solid): robot</text>  
<text x="478" y="140" fill="currentColor">B (dashed): aid</text>  
<text x="60" y="310" fill="currentColor" text-anchor="middle">0</text>  
<text x="164" y="310" fill="currentColor" text-anchor="middle">2</text>  
<text x="268" y="310" fill="currentColor" text-anchor="middle">4</text>  
<text x="372" y="310" fill="currentColor" text-anchor="middle">6</text>  
<text x="476" y="310" fill="currentColor" text-anchor="middle">8</text>  
<text x="580" y="310" fill="currentColor" text-anchor="middle">10</text>  
<text x="320" y="332" fill="currentColor" text-anchor="middle">years of operation</text>  
</svg>

The **flip point** is where the two totals match. Working in thousands, with $L$ as years of use:

$$
120L - 600 = 50L - 150 \quad\Rightarrow\quad 70L = 450 \quad\Rightarrow\quad L \approx 6.4
$$

If the tray design lasts 10 years, A ends at +$600,000 and B at +$350,000. If it lasts 5 years, A ends at $0 and B at +$100,000. **The shortest payback is not automatically the best investment**, and neither is full automation.

Payback does not show:

- **What happens after the payback date**, including how long the gains continue.
- **How large the total gain is.**
- **When money arrives inside the period.** A dollar in year 1 and a dollar in year 4 count the same.
- **How uncertain the estimates are**, or whether you can change course later.

### Faded Example

A factory considers cameras that photograph chips and flag flaws, replacing inspection by eye. A *false alarm* is a good chip flagged as bad, which someone must re-check.

> [!question] Complete steps 2 to 6  
> **Step 1 (done): up-front cost.** Cameras $300,000 + integration $90,000 + training $15,000 + installation stop $45,000 = **$450,000**.
>
> **Step 2: yearly gains.** Inspector wages no longer paid: $150,000. Fewer bad chips reaching costly assembly: $60,000. Total = ______
>
> **Step 3: yearly running costs.** Maintenance $30,000, software $12,000, re-checking false alarms $18,000, 30 extra downtime hours at $1,000 each. Total = ______
>
> **Step 4:** yearly net cash flow = ______
>
> **Step 5:** payback = ______
>
> **Step 6:** The chips will be redesigned after 4 years, making this system useless. What is the total result, and why does payback alone not show it?

> [!check]- Answer & Why  
> **Step 2:** $210,000. Catching flaws early is a real gain, separate from wages.
>
> **Step 3:** $30 + 12 + 18 + 30 = 90$ thousand, so $90,000. False alarms and downtime are costs even if no vendor invoice names them.
>
> **Step 4:** $210{,}000 - 90{,}000 = 120{,}000$ per year.
>
> **Step 5:** $450{,}000 \div 120{,}000 = 3.75$ years.
>
> **Step 6:** $4 \times 120{,}000 - 450{,}000 = +30{,}000$. It does pay back, but with only a quarter of a year to spare. "3.75 years" says nothing about when the gains end. A modest shortfall in the yearly net would turn this into a loss.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Yearly net is zero or negative | The hole never fills; dividing gives a meaningless answer | State "never pays back" |
| Years differ (slow start, major repair) | One division hides the pattern | Keep a running total |
| Useful life is shorter than payback | The money is not recovered | Check life before quoting payback |
| Workers move to other tasks and stay on the payroll | "Labor saved" may save no money | Count it only if it avoids a real cost or adds real earnings |
| Stopped output can be caught up later | Charging all lost sales overstates downtime cost | Count the actual catch-up cost, such as overtime |
| Gains come from an untested simulation | A precise-looking payback rests on a guess | Ask for checks against real conditions the model was not tuned on |

The last row matters for a **digital twin**, a computer model of equipment that is updated with live data. Live data does not supply a cause of failure that the model leaves out. Its promised savings remain claims until tested.

A payback can also turn negative *after* its date if the equipment later needs a large repair or costs money to remove. Keep the running total going to the end of the equipment's life.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: The lights-out pitch  
> A vendor proposes a *lights-out* (no staff on the floor) chip-packaging line: "$2,000,000 of equipment replaces $1,000,000 of yearly wages. Payback in 2 years."
>
> You find these additional facts:
>
> - Integration: $500,000. Training plus installation stop: $300,000.
> - Less handling damage: gains $100,000 a year.
> - Maintenance $200,000, software $50,000 and remote engineers $150,000 a year.
> - 200 extra downtime hours a year at $1,500 each.
> - Year 1 net is only half that of a normal year.
> - The product is expected to be replaced after 6 years, and the line cannot be reused.
>
> Find the payback period and say what follows.

> [!check]- Answer & Why  
> **Up-front:** $2{,}000{,}000 + 500{,}000 + 300{,}000 = 2{,}800{,}000$.
>
> **Gains:** $1{,}000{,}000 + 100{,}000 = 1{,}100{,}000$.
>
> **Running:** $200{,}000 + 50{,}000 + 150{,}000 + (200 \times 1{,}500) = 700{,}000$.
>
> **Net:** $400,000 in a normal year and $200,000 in year 1.
>
> **Payback:** after year 1, $2,600,000 remains. That takes $2{,}600{,}000 \div 400{,}000 = 6.5$ more years, for **7.5 years** in total.
>
> **What follows:** at year 6 the running total is $-2{,}800{,}000 + 200{,}000 + 5 \times 400{,}000 = -600{,}000$. On these estimates the line never recovers its cost within its useful life. "Replaces $1,000,000 of wages" was true as an input and badly incomplete as a return.

> [!question] Problem 2: Transfer to a software purchase  
> A plant can buy one of two things to reduce pump failures.
>
> - **Spare-pump kit:** $30,000 up-front, nets $15,000 a year, useful for 3 years.
> - **Digital twin:** $240,000 up-front, $40,000 yearly running cost, useful for 10 years. The seller says it will avoid 100 downtime hours a year, at $1,000 each. This has not been tested at this plant.
>
> (a) Compare payback and lifetime totals using the seller's claim. (b) What happens if only 40 hours are avoided? (c) How many hours must it avoid to pay back within 6 years? (d) What would you want to know before preferring the twin?

> [!check]- Answer & Why  
> **(a)** Kit: $30 \div 15 = 2$ years, total $3 \times 15 - 30 = +15$ thousand. Twin: net $100 - 40 = 60$ thousand a year, payback $240 \div 60 = 4$ years, total $10 \times 60 - 240 = +360$ thousand. The kit pays back sooner, but the twin gains far more *if the claim holds*. The kit's total covers 3 years and the twin's covers 10. Even buying the kit again every 3 years would not close the gap: each purchase adds only $15,000.
>
> **(b)** Net $40 - 40 = 0$. It never pays back.
>
> **(c)** It needs a net of at least $240 \div 6 = 40$ thousand a year. Gains must then be $40 + 40 = 80$ thousand, so **at least 80 hours**.
>
> **(d)** Evidence that the twin predicts failures at this plant: which failure causes its model includes, and how it performed on real data it was not tuned on. The decision depends heavily on the hours avoided, and payback cannot tell you whether that number is believable.

### Retention Anchors

**Decision triggers**

- You hear "pays for itself in N years": ask *"Which costs, which gains, compared with what?"*
- You see only price divided by wages: rebuild both sides of the ledger.
- You are comparing paybacks: also compare useful lives and running totals.

**Invariants**

- Up-front cost is recovered only by what remains after yearly running costs.
- Equal years: divide. Unequal years: keep a running total.
- No positive net means no payback.

**Common error traps**

- Treating wages saved as the return.
- Forgetting integration, installation stops, maintenance or downtime.
- Counting the same loss twice, for example charging an installation stop both up-front and as yearly downtime.
- Choosing the shortest payback without looking beyond it.
- Trusting a precise result built from untested inputs.

**One sentence to keep:** Payback tells you *how soon the money comes back on your estimates*, not how much you gain afterward or how likely those estimates are.

## A dollar later is worth less

## A dollar later is worth less

### Advance Organizer

**Goal.** Decide whether a project that costs money now and returns it later is worth doing, when the timing of the returns matters.

**What you already have:**

- **Percentages that compound:** repeated percent changes multiply, so three years of 10% growth is $\times 1.1 \times 1.1 \times 1.1$, not $+30\%$.
- **Payback and what it hides:** payback tells you when the up-front cost is recovered, but it ignores later cash and does not charge for waiting.

**When to use this procedure.** Use it when cash goes out and comes in at different times, as with a new fab tool, a chiplet redesign or an automation cell.

> [!question] Entry Prediction  
> A new chip needs $100 million today. Its cash depends on how fast **yield** (the fraction of dies that work) climbs. Figures are in $ million.
>
| Year | 1 | 2 | 3 | 4 | Total |
| --- | --- | --- | --- | --- | --- |
| Fast yield ramp | 30 | 40 | 40 | 40 | 150 |
| Slow yield ramp | 10 | 30 | 50 | 60 | 150 |
>
> Both return 150 on a cost of 100. Are they equally good? Could either one be a losing choice?

> [!check]- Answer & Why  
> They are not equal. The slow ramp delivers more of its cash late, and late cash is worth less today. If your money could instead earn 16% a year elsewhere, the slow ramp loses against that alternative while the fast ramp still beats it. Subtracting 100 from 150 cannot show this, because the subtraction never looks at *when* the 150 arrives.

### Conceptual Why + Worked Example

#### Run compounding backwards

Suppose you can earn 10% a year elsewhere. Then 100 today becomes 110 in one year and 121 in two. Read that in reverse: a promise of 121 in two years is worth 100 today, because 100 today is all you would need to produce it.

```mermaid
flowchart LR
    T0["Today: 100"] -->|"grow: × 1.10"| T1["Year 1: 110"]
    T1 -->|"grow: × 1.10"| T2["Year 2: 121"]
    T2 -.->|"discount: ÷ 1.10"| T1
    T1 -.->|"discount: ÷ 1.10"| T0
```

Going forward, you multiply once per year. Going backward, you **divide** once per year:

$$
\text{future} = \text{today} \times (1+r)^n \quad\Longrightarrow\quad \text{today} = \frac{\text{future}}{(1+r)^n}
$$

Here $n$ is the number of years you wait. Three terms name the pieces:

- **Discounting** is converting a future amount into its value today. That value is called its *present value*.
- The **discount rate** $r$ is the yearly return you give up by putting money here instead of in the best other use with similar risk. It is written as a decimal, so 10% is 0.10.
- **Net present value (NPV)** is the present value of everything the project brings in, minus the present value of everything it costs.

Do not subtract 10% to go backward. Taking 10% off 110 gives 99, not 100. You must divide by 1.10.

#### The procedure

1. **List the cash by year.** Today is year 0. Count only cash that changes because of the project.
2. **Choose the discount rate.** Riskier projects call for a higher rate.
3. **Divide** each year's cash by $(1+r)^n$.
4. **Add** the present values and subtract the cost paid today.
5. **Read the sign.** Positive means the project beats the alternative that earns $r$. Negative means the alternative is better. Zero is a tie.

For a cost $C_0$ today and cash $F_1, F_2, \dots$ in later years:

$$
\text{NPV} = -C_0 + \frac{F_1}{1+r} + \frac{F_2}{(1+r)^2} + \frac{F_3}{(1+r)^3} + \dots
$$

#### Worked example: two yield ramps

**The physical story.** Cash follows the number of good dies you can sell. In the fast ramp, the main yield losses are found and fixed early. In the slow ramp, a design-related defect (one caused by the layout, so it repeats) needs a mask change, and good dies stay scarce for longer. We hold the four-year totals equal so that **only the timing differs**. A real slow ramp often loses total sales too.

**Step 1, cash by year:** use the table in the prediction, with $-100$ at year 0.

**Step 2, rate:** try 10%, then a riskier 16%.

**Step 3, divide.** At 16%, each year's divisor is the previous one times 1.16.

| Year | Divisor at 16% | Fast cash → value today | Slow cash → value today |
| --- | --- | --- | --- |
| 1 | 1.16 | 30 → 25.86 | 10 → 8.62 |
| 2 | 1.3456 | 40 → 29.73 | 30 → 22.29 |
| 3 | 1.5609 | 40 → 25.63 | 50 → 32.03 |
| 4 | 1.8106 | 40 → 22.09 | 60 → 33.14 |

**Step 4, add and subtract the cost.** Totals are calculated before rounding.

- Fast: $103.31 - 100 = +3.3$
- Slow: $96.09 - 100 = -3.9$

**Slow ramp at 16%: each year shrinks, and later years shrink more (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 280" role="img" aria-label="Slow ramp face value versus present value by year (svg_diagram)" font-family="sans-serif" font-size="13">  
<title>Slow ramp at 16 percent: cash received versus value today (svg_diagram)</title>  
<rect x="0" y="0" width="520" height="280" fill="`#ffffff`" />  
<rect x="60" y="8" width="12" height="12" fill="`#b8c2cc`" /><text x="78" y="19" fill="`#222222`">Cash received</text>  
<rect x="210" y="8" width="12" height="12" fill="`#1f6fb2`" /><text x="228" y="19" fill="`#222222`">Value today</text>  
<line x1="40" y1="220" x2="480" y2="220" stroke="`#222222`" />  
<rect x="60" y="190" width="36" height="30" fill="`#b8c2cc`" /><rect x="98" y="194.1" width="36" height="25.9" fill="`#1f6fb2`" />  
<rect x="170" y="130" width="36" height="90" fill="`#b8c2cc`" /><rect x="208" y="153.1" width="36" height="66.9" fill="`#1f6fb2`" />  
<rect x="280" y="70" width="36" height="150" fill="`#b8c2cc`" /><rect x="318" y="123.9" width="36" height="96.1" fill="`#1f6fb2`" />  
<rect x="390" y="40" width="36" height="180" fill="`#b8c2cc`" /><rect x="428" y="120.6" width="36" height="99.4" fill="`#1f6fb2`" />  
<g fill="`#222222`" text-anchor="middle">  
<text x="78" y="184">10</text><text x="116" y="188">8.6</text>  
<text x="188" y="124">30</text><text x="226" y="147">22.3</text>  
<text x="298" y="64">50</text><text x="336" y="118">32.0</text>  
<text x="408" y="34">60</text><text x="446" y="115">33.1</text>  
<text x="97" y="238">Year 1</text><text x="207" y="238">Year 2</text><text x="317" y="238">Year 3</text><text x="427" y="238">Year 4</text>  
<text x="260" y="265">Received: 150. Value today: 96.1. Cost today: 100.</text>  
</g>  
</svg>

**Step 5, read the sign.** At 16%, the fast ramp clears the bar narrowly and the slow ramp fails it.

#### Why "150 minus 100" misleads

It is tempting to say the slow ramp earns 50, so it pays. Test that against the alternative over four years at 16%:

- **Put the 100 into the alternative:** $100 \times 1.8106 = 181.06$.
- **Do the slow project, reinvesting each year's cash at 16%:** $15.61 + 40.37 + 58.00 + 60.00 = 173.98$.

The project leaves you 7.09 behind in year 4. Discounted back, $7.09 / 1.8106 = 3.9$, which is exactly the NPV shortfall.

"Total savings minus price" is NPV with the discount rate set to **zero**. It assumes waiting costs nothing.

| Discount rate | Fast ramp NPV | Slow ramp NPV |
| --- | --- | --- |
| 0% | +50.0 | +50.0 |
| 10% | +17.7 | +12.4 |
| 16% | +3.3 | −3.9 |

The **flip point**, the rate where NPV crosses zero, lies between 14% and 15% for the slow ramp and between 17% and 18% for the fast one. Payback would not warn you: the slow ramp still "pays back" in about 3.2 years.

### Faded Example

A factory compares two automation pitches at a 20% discount rate. Figures are in $ thousand.

- **Full automation** costs 100 today. It starts slowly because unusual parts keep stopping the line, then returns 12, 36, 52, 62.
- **Hybrid cell** (machines do the routine work, people handle exceptions) costs 50 today and returns 30, 36, 18, 14.

> [!question] Fill the missing steps
>
| Year | Divisor | Full: value today | Hybrid: value today |
| --- | --- | --- | --- |
| 1 | 1.2 | 10.00 | 25.00 |
| 2 | 1.44 | 25.00 | ___ |
| 3 | ___ | ___ | ___ |
| 4 | ___ | ___ | ___ |
>
> 1. Complete the table.
> 2. Find both NPVs.
> 3. Compare your choice with what "total savings minus price" would choose.

> [!check]- Answer & Why
>
| Year | Divisor | Full | Hybrid |
| --- | --- | --- | --- |
| 1 | 1.2 | 10.00 | 25.00 |
| 2 | 1.44 | 25.00 | 25.00 |
| 3 | 1.728 | 30.09 | 10.42 |
| 4 | 2.0736 | 29.90 | 6.75 |
>
> - Full: $94.99 - 100 = -5.0$
> - Hybrid: $67.17 - 50 = +17.2$
>
> **Why the choice reverses.** Simple subtraction favors full automation ($162 - 100 = 62$ against $98 - 50 = 48$). But full automation asks for more money now and returns much of it late. At 20%, those late years count for less than half their face value by year 4.
>
> **Hybrid does not always win.** At 5%, full automation has the higher NPV (about 40.0 against 38.3). At 10%, hybrid leads (about 30.1 against 22.1). The ranking has its own flip point between 5% and 10%.

### Boundary Conditions & Failure Modes

| Where it breaks | What goes wrong | What to do |
| --- | --- | --- |
| Cash forecast is wrong | Exact arithmetic on a bad guess gives a precise, wrong NPV. | Ask where each year's cash comes from. |
| Yield follows a simple smooth curve on paper | Clustered or design-related defects can stall the real ramp. | Recalculate with the cash arriving later. |
| Forecast comes from a digital twin | A twin with a missing mechanism stays wrong however carefully you discount it. | Check that it was validated under these conditions. |
| Pitch rests on a smaller "nm" label | A node name is not a measure of speed, cost or cash. | Require measured performance, yield and cost. |
| Rate and time steps do not match | A yearly rate applied to monthly cash overcharges for waiting. | Use one time step throughout. |
| Project earns beyond the last year listed | NPV leaves that cash out. Later shutdown costs can also be missed. | State the time span and what lies outside it. |
| No single correct rate exists | A small rate change can flip the sign. | Report the flip-point rate alongside the NPV. |

A higher rate lowers NPV for the usual **pay now, receive later** pattern. When you *receive* now and *pay* later, the direction reverses, because a higher rate shrinks the future payment.

The method here also treats each year's cash as arriving at the end of that year. This is a simplifying convention, so say so when the margin is thin.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: chiplet redesign  
> Splitting a large die into chiplets costs $60 million today. It saves $22 million, $33 million and $44 million in years 1, 2 and 3. The discount rate is 20%.
>
> 1. What is the NPV?
> 2. Low assembly yield delays every saving by one year. What is the NPV now?

> [!check]- Answer & Why  
> All values below are in $ million.
>
> 1. $18.33 + 22.92 + 25.46 = 66.71$, so NPV $= +6.7$.
> 2. Each saving is divided by 1.2 one extra time, so the total present value is $66.71 / 1.2 = 55.59$. NPV $= -4.4$.
>
> **Why.** The savings still total 99 against a cost of 60. The delay alone turns the sign. Note that the cost paid today is not delayed, so it is not discounted.

> [!question] Transfer: two payment plans  
> A tool supplier offers two plans for the same machine:
>
> - **Plan A:** pay $100,000 today.
> - **Plan B:** pay $55,000 today and $55,000 in two years.
>
> Which is cheaper at a 10% discount rate? At 15%?

> [!check]- Answer & Why  
> Discount the later payment, then compare costs in today's money ($ thousand).
>
> - At 10%: B costs $55 + 55/1.21 = 100.45$. **A is slightly cheaper.**
> - At 15%: B costs $55 + 55/1.3225 = 96.59$. **B is cheaper.**
>
> **Why.** B always costs more on paper (110 against 100). Its advantage is that half the money stays with you for two more years. The higher your alternative return, the more that delay is worth. Here you are comparing costs, so the **lower** present value wins.

### Retention Anchors

**Decision triggers**

- "It saves X in total, and it only costs Y": ask *when* X arrives and what rate applies.
- "The ramp slipped": move the cash later and recalculate.
- "Full automation saves more": compare NPVs, including the slow start.

**Invariants**

- Forward in time, multiply by $(1+r)$. Backward, divide by it.
- With a positive rate, the same amount is worth less the later it arrives.
- Cash today is not discounted.
- A positive NPV means "better than the alternative at rate $r$", given that the forecast holds.

**Error traps**

- Subtracting the price from total future savings, which assumes a 0% rate.
- Using $1 - r$ or $r \times n$ instead of dividing by $(1+r)^n$.
- Treating a quick payback as proof of positive NPV.
- Trusting an NPV more than the forecast underneath it.

## Idle capital: the economics of a fab

## Idle capital: the economics of a fab

### Advance Organizer

A **fab** is a factory that builds chips on wafers, the thin round slices that are later cut into dies. This chapter is about large bets of money. This unit answers one question: **what does each wafer cost once the factory's huge bill is shared across the wafers it really makes?**

You will build on three ideas:

- **Yield ramp:** a new process starts with many defective dies and improves with learning, though not always along a smooth curve.
- **Scanner bottleneck:** the scanner, the machine that prints patterns with light, can limit how many wafers the whole factory finishes.
- **Payback:** it says how fast cash returns, but hides the timing of money and everything that happens after the payback date.

> [!question] Entry Prediction  
> A fab can run 500,000 wafers a year. It carries a $2.6 billion bill each year however many wafers it runs, plus $1,000 of materials for each wafer it does run. Orders fall to half of capacity. What happens to the cost of each wafer?
>
> (a) It stays the same. (b) It rises, but less than doubles. (c) It exactly doubles.

> [!check]- Answer & Why  
> **(b).** The cost goes from $6,200 to $11,400, about 1.84 times as much. The share of the yearly bill doubles, from $5,200 to $10,400, because half as many wafers carry it. The $1,000 of materials per wafer does not change, so the total rises by less than double.

### Concrete-to-Abstract Model

#### Start with a hired coach

A club hires a coach (a bus) for a $600 flat fee, and each rider also pays $2 for museum entry.

| Riders | Share of coach fee | Entry | Cost per rider |
| --- | --- | --- | --- |
| 30 | $20 | $2 | $22 |
| 5 | $120 | $2 | $122 |

The coach, the road and the driver are the same in both rows. Only the number of people sharing the fee changed.

<!-- tapestry-visual:start id=ch08.it03.v1 -->
![A full coach and a busy chip factory show small coin stacks per occupant; a nearly empty coach and an idle factory show tall coin stacks, with the same money bag beside all four.](Attachments/ch08_it03_v1.jpg)
*The bill stays the same; fewer riders or wafers means each one carries more of it.*
<!-- tapestry-visual:end id=ch08.it03.v1 -->

In the picture, the **coach fee** stands for the fab's yearly fixed bill, **riders** stand for wafers, **seats** stand for capacity, and **museum entry** stands for materials used by each wafer.

The analogy breaks in three places. A coach is rented, while a fab buys its machines and spreads that purchase over years. A rider either arrives or does not, while a wafer can arrive with many dead dies. A coach fee ends with the trip, while the fab's bill returns year after year.

#### Idea 1: Depreciation

A bakery buys a $10,000 oven and expects to use it for 5 years. Charging the whole $10,000 to the first year's bread would make that bread look very costly and later bread look free of oven cost. Instead, the bakery charges $2,000 to each year.

**Depreciation** is this spreading of a capital purchase over the years it is used. **Capital** means money spent on long-lasting things such as buildings and machines. In the simplest form, called **straight-line**, every year gets an equal share:

$$
\text{yearly depreciation}=\frac{\text{purchase price}-\text{leftover value at the end}}{\text{years of use}}
$$

For a fab with $10 billion of equipment and buildings, 5 years of use and no leftover value, the charge is $2 billion a year. (One shared life for everything is a simplification. All fab numbers in this unit are invented round figures.)

Depreciation is **not** a yearly payment. The cash left when the equipment was bought. The yearly charge is a bookkeeping way of asking each year's wafers to carry part of it.

#### Idea 2: Capacity utilization

**Capacity** is the most wafers the fab can run in a year when its tools run as planned. The slowest step sets it. Suppose 12 scanners can each do 1,000,000 layer printings a year, and each wafer needs 24. If all other steps have room to spare, capacity is

$$
\frac{12\times 1{,}000{,}000}{24}=500{,}000\text{ wafers a year}
$$

**Capacity utilization** is the fraction of that ability actually used:

$$
\text{utilization}=\frac{\text{wafers actually run}}{\text{capacity}}
$$

Running 250,000 wafers in this fab is 50% utilization.

#### Idea 3: Cost per wafer

**Cost per wafer** is each wafer's share of the yearly fixed bill, plus what that wafer uses up itself.

$$
\text{cost per wafer}=\frac{\text{depreciation}+\text{fixed running cost}}{\text{wafers actually run}}+\text{per-wafer cost}
$$

**Fixed running cost** covers things paid whether the line is busy or not, such as core staff, maintenance contracts and keeping the clean room running. Here it is $600 million a year, so the fixed bill is $2.0 + $0.6 = $2.6 billion. The per-wafer cost is $1,000.

| Utilization | Wafers run | Fixed share | Cost per wafer |
| --- | --- | --- | --- |
| 100% | 500,000 | $5,200 | $6,200 |
| 80% | 400,000 | $6,500 | $7,500 |
| 60% | 300,000 | $8,667 | $9,667 |
| 40% | 200,000 | $13,000 | $14,000 |

Each 20-point drop hurts more than the one before: $1,300, then about $2,170, then about $4,330.

```mermaid
flowchart TD
  C["Capital spent"] -->|"spread over years"| D["Depreciation per year"]
  D --> B["Yearly fixed bill"]
  F["Fixed running cost"] --> B
  B -->|"divided by"| W["Wafers actually run"]
  R["Ramp, demand, downtime"] -->|"limit"| W
  W --> T["Cost per wafer"]
  M["Per-wafer materials"] -->|"added"| T
  T -->|"divided by"| G["Good dies per wafer"]
  Y["Yield"] --> G
  G --> Z["Cost per good die"]
```

**The invariant (the rule that stays true):** the fixed bill does not shrink when the line slows. Fewer wafers means more bill on each one. Yield then decides how many sellable dies share each wafer's cost.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: a slow ramp

The plan for a new fab's year was 80% utilization and 80% die yield. What happened was 40% utilization and 50% yield. Each wafer holds 500 gross dies (dies before removing the bad ones). Assume the full yearly charge applies in this year.

| Step | Plan | Actual | Why this step |
| --- | --- | --- | --- |
| 1. Fixed bill | $2.6 billion | $2.6 billion | The bill does not wait for the ramp. |
| 2. Wafers run | 400,000 | 200,000 | Utilization times 500,000. |
| 3. Cost per wafer | $7,500 | $14,000 | Share the bill, then add $1,000. |
| 4. Good dies per wafer | 400 | 250 | Gross dies times yield. |
| 5. Cost per good die | $18.75 | $56.00 | Wafer cost divided by good dies. |

A good die costs about **three times** the plan. Two harms multiply: each wafer costs more, and each wafer yields fewer sellable dies.

The missing 200,000 wafers were supposed to carry $6,500 each, or $1.3 billion of the fixed bill. That is half the year's bill, now pushed onto the wafers that did run. Running faster next year does not give this year back.

#### Faded practice: weak demand

The fab is past its ramp, but customers order only 300,000 wafers, which is 60% utilization. Each wafer sells for $8,000. The fixed bill is still $2.6 billion and the per-wafer cost $1,000.

> [!question] Complete the last three steps
>
> 1. Given: the fixed bill is $2.6 billion.
> 2. Given: utilization is 60%.
> 3. What is the cost per wafer?
> 4. What is the year's profit or loss on the books?
> 5. How many wafers must be sold for the books to break even, and what utilization is that?

> [!check]- Answer & Why  
> **3.** $2.6 billion / 300,000 = $8,667, plus $1,000, gives **$9,667**.
>
> **4.** ($8,000 − $9,667) × 300,000 = **a loss of $500 million**. The price is below the cost per wafer.
>
> **5.** Each sale contributes $8,000 − $1,000 = $7,000 toward the fixed bill. $2.6 billion / $7,000 ≈ **371,429 wafers**, or about **74%** utilization.
>
> **Why keep running at a loss?** If the fixed bill continues even when the line stops, each wafer sold still pays $7,000 of it. Stopping would make the loss larger.
>
> **Cash is a different picture.** Sales bring in $2.4 billion, and cash running costs are $0.6 + $0.3 = $0.9 billion. Yearly net cash flow is **+$1.5 billion**, even though the books show a loss, because the $2 billion of depreciation is not paid out this year. But $10 billion / $1.5 billion is about 6.7 years of payback, longer than the 5-year equipment life assumed here.

#### Repair 1: "A fab's cost per wafer is fixed by its technology"

Keep the technology identical and watch the cost move:

| Same fab, same process | Cost per wafer |
| --- | --- |
| New equipment, 50% utilization | $11,400 |
| New equipment, 100% utilization | $6,200 |
| Equipment fully depreciated, 100% utilization | $2,200 |

The last row drops the $2 billion charge and assumes running costs stay the same (old tools may in fact cost more to maintain). Technology affects the size of the bill. Volume and equipment age also decide what each wafer carries.

#### Repair 2: "Announced capacity equals wafers that will be sold"

An announcement of "500,000 wafers a year" describes what the fab is meant to be **able** to do, often after a full build-out. Wafers sold can be held down by the smallest of several limits:

| What goes wrong | What it limits |
| --- | --- |
| Customers order less | Wafers worth running |
| Yield ramp is slow | Wafers started, and good dies on each |
| A noisy sensor raises false alarms and stops a scanner | Wafers the bottleneck can pass |
| Chiplet packaging (joining several small dies into one product) is full | Wafers that can become finished products |

For example, if packaging can absorb only 350,000 wafers' worth of dies, a fab with 500,000 of capacity and plenty of orders still sits at 70%.

#### Three pitches that can hide this cost

- **"The smaller nanometer label means cheaper chips."** A node name is a product label. If a newer wafer costs 1.5 times as much and holds 1.4 times as many transistors, each transistor costs about 7% **more**. The label alone does not establish higher speed either.
- **"Full automation always beats people in the loop."** Automation adds capital, so it adds depreciation. A line that stands idle, or cannot handle a new product, still carries that charge.
- **"Our digital twin removes ramp risk."** A twin (a live-updated computer model) may help find problems sooner. It cannot repair a missing physical cause in its model, and the yearly bill arrives whether its forecast is right or wrong.

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> A fab's equipment and material prices are exactly as planned, but its ramp is late. In two or three sentences, explain why its cost per good die is higher than planned.

> [!check]- Answer & Why  
> The yearly fixed bill is unchanged but shared across fewer wafers, so each wafer costs more. If yield is also below plan, that costlier wafer is divided among fewer good dies. A complete answer names both links: **wafers run** raises or lowers cost per wafer, and **yield** turns that into cost per good die.

> [!question] Apply it to a new case  
> A pitch says: "Our fully automated chiplet assembly line cuts cost per package." Both options can make 10 million packages a year, and equipment lasts 5 years with no leftover value.
>
|  | Flexible cell with people | Fully automated line |
| --- | --- | --- |
| Equipment price | $20 million | $100 million |
| Other fixed cost per year | $6 million | $2 million |
| Cost per package | $3 | $1 |
>
> Compare cost per package at 90% and at 30% utilization. Where do the two tie, and what does the pitch silently assume?

> [!check]- Answer & Why  
> **Yearly fixed bills:** flexible is $4 + $6 = $10 million. Automated is $20 + $2 = $22 million.
>
| Utilization | Packages | Flexible | Automated |
| --- | --- | --- | --- |
| 90% | 9 million | $4.11 | $3.44 |
| 30% | 3 million | $6.33 | $8.33 |
>
> **Tie:** with $q$ in millions of packages, $10+3q=22+q$, so $q=6$, which is **60% utilization**.
>
> **Silent assumption:** demand keeps the line above 60%. Automation lowers the cost per package but raises the fixed bill. It also assumes the product stays suited to the line. A new chiplet design that forces long changeovers or new equipment would weaken the case, and the table above does not count that cost.

### Retention Anchors

**Core primitives**

- **Depreciation:** capital spread over years of use. It is a charge on the books, not a new cash payment.
- **Capacity utilization:** wafers actually run divided by capacity.
- **Cost per wafer:** fixed bill divided by wafers run, plus per-wafer cost.

**Causal edges**

- Slow ramp, weak demand or downtime → fewer wafers → more fixed cost on each.
- Lower yield → fewer good dies per wafer → higher cost per good die.
- More automation capital → higher fixed bill → more volume needed to justify it.

**Boundary conditions**

- Straight-line depreciation ignores the discount rate, the cost of having money tied up.
- In a net present value calculation, count the capital when it is spent. Do not subtract depreciation as a second cash cost. (Tax effects are left out here.)
- When depreciation ends, the cost on the books falls even though the technology is unchanged.
- Treating 100% utilization as reachable is a simplification. Queues of unfinished wafers tend to grow sharply as a line approaches full load.

## Find the assumption that flips the answer

## Find the assumption that flips the answer

### Advance Organizer

**Goal.** Take a chip or factory money pitch, find which assumptions matter most, and find where its net present value (NPV) crosses zero. NPV is today's value of all future cash minus what you pay. Above zero, the plan beats your required return.

**Use this when** a plan's answer rests on numbers nobody has measured yet.

**Three refreshers**

- **A model is a simplified stand-in:** it keeps some mechanisms, drops others, and can be trusted only where the kept ones dominate.
- **A dollar later is worth less:** at a 10% discount rate, divide cash arriving in year $t$ by $1.10^t$.
- **Idle capital is expensive:** a fab (chip factory) has large costs that continue while its tools sit empty.

**Where plans break.** You have met each of these failures. Here they become inputs to a money model.

| What happens on the floor | Model input it can damage |
| --- | --- |
| The yield curve stalls because a design-related defect does not fade with practice | Die yield, ramp date (when volume selling starts) |
| A product built from chiplets (small dies sharing one package) runs short of one part | Sales volume |
| A controller chases random sensor noise and pushes wafers off target | Die yield |
| A highly automated line meets more product variety than it was built for | Uptime, running cost |

### The pitch

All numbers in this unit are invented for practice.

> "Spend $1,000 million today on a chip line. It sells for 5 years. NPV is positive and it pays back in under 4 years."

| Input | Base case (the pitch's own guess) |
| --- | --- |
| Line capacity if tools never stopped | 125,000 wafers per year |
| Uptime (share of time the tools work) | 80% |
| Utilization (share of working time loaded with wafers) | 80% |
| Gross dies per wafer | 500 |
| Die yield | 80% |
| Price per good die | $20 |
| Running cost per wafer processed | $2,000 |
| Fixed running cost | $200 million per year |
| Ramp | Selling from the start of year 1 |

The base case gives 80,000 wafers and 32 million good dies per year. Revenue is $640 million. Subtract $160 million of wafer cost and $200 million of fixed cost, leaving **$280 million** of yearly net cash.

The five yearly discount factors (0.909, 0.826, 0.751, 0.683, 0.621) add to 3.790, so:

$$
\text{NPV} = -1000 + 280 \times 3.790 = +61 \text{ million}
$$

> [!question] Entry Prediction  
> The team tests two small misses separately. Yield of 79% instead of 80% leaves NPV positive (+31 million). A price of $19.60 instead of $20 also leaves it positive (+13 million). The team concludes that small misses are safe.
>
> What is NPV if **both** happen? Predict the sign before calculating.

> [!check]- Answer & Why  
> **About −17 million.** Good dies fall to 31.6 million and revenue to $619 million. Yearly cash is $619 - 160 - 200 = 259$ million, and $-1000 + 259 \times 3.790 = -17$.
>
> Each miss used part of the same cushion. Passing two tests separately does not mean passing them together.

### Conceptual Why + Worked Example

A spreadsheet turns assumptions into an answer. More rows and more decimals do not make the assumptions truer. A 5,000-row model that assumes 80% yield is still wrong if the line delivers 70%.

So ask a different question from "what is the NPV?" Ask **"what would have to be true for the NPV to be below zero, and could that happen?"**

The procedure has five steps:

1. Build the smallest model that links each input to NPV.
2. Vary one input at a time and rank the effects.
3. Find each flip point (the input value where NPV equals zero).
4. Move linked inputs together.
5. Name the assumption that can sink the plan.

Step 1 is done above. Notice that no nanometer label appears in it. A node name is a product label, so it enters the money only through measured things such as dies per wafer, yield, wafer cost and price.

Suppose a "smaller" process gave 650 gross dies instead of 500, at 65% yield and $4,000 per wafer. Wafer running cost per good die would rise from $5.00 to about $9.47. A smaller label does not promise a proportionally faster or cheaper chip.

#### Step 2: one input at a time

**One-input-at-a-time sensitivity** means changing a single input to a believable low and high value, holding all others at base, and recalculating NPV. The distance between the two results is that input's **swing**.

*Why hold the others still?* Any change in NPV then has only one possible source.

| Input | Low → high tested | Why this range (assumed) | NPV, millions | Swing |
| --- | --- | --- | --- | --- |
| Utilization | 65% → 90% | Orders are only forecast | −280 → +289 | 569 |
| Price | $17 → $21 | Prices more likely to fall than rise | −303 → +183 | 485 |
| Die yield | 70% → 85% | Trial production shows 72% | −242 → +213 | 455 |
| Ramp | 1 year late → on time | No volume production yet | −375 → +61 | 436 |
| Uptime | 75% → 85% | Same tools run in volume elsewhere | −53 → +175 | 227 |

For the late ramp, year 1 has no sales or wafer cost, but the $200 million fixed cost is still paid. The market closes after year 5, so the lost year is not recovered.

**Ranked swing chart (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 240" width="100%" role="img">  
<title>Ranked swing chart (svg_diagram): net present value range for each input</title>  
<g font-family="sans-serif" font-size="12" fill="currentColor">  
<text x="300" y="20">Loses money</text>  
<text x="430" y="20">Makes money</text>  
<text x="8" y="54">Utilization 65–90%</text>  
<rect x="230.6" y="40" width="188" height="20" fill="`#c2553a`" />  
<rect x="418.6" y="40" width="194" height="20" fill="`#2f8f7a`" />  
<text x="8" y="86">Price 17–21</text>  
<rect x="215.1" y="72" width="203.5" height="20" fill="`#c2553a`" />  
<rect x="418.6" y="72" width="122.8" height="20" fill="`#2f8f7a`" />  
<text x="8" y="118">Die yield 70–85%</text>  
<rect x="256.1" y="104" width="162.5" height="20" fill="`#c2553a`" />  
<rect x="418.6" y="104" width="143" height="20" fill="`#2f8f7a`" />  
<text x="8" y="150">Ramp 0–1 year late</text>  
<rect x="166.8" y="136" width="251.8" height="20" fill="`#c2553a`" />  
<rect x="418.6" y="136" width="40.9" height="20" fill="`#2f8f7a`" />  
<text x="8" y="182">Uptime 75–85%</text>  
<rect x="383" y="168" width="35.6" height="20" fill="`#c2553a`" />  
<rect x="418.6" y="168" width="117.4" height="20" fill="`#2f8f7a`" />  
<line x1="418.6" y1="28" x2="418.6" y2="196" stroke="currentColor" stroke-width="2" />  
<line x1="459.5" y1="32" x2="459.5" y2="196" stroke="currentColor" stroke-width="1" stroke-dasharray="4 4" />  
<text x="217" y="210" text-anchor="middle">−300</text>  
<text x="418.6" y="210" text-anchor="middle">0</text>  
<text x="620" y="210" text-anchor="end">+300</text>  
<text x="150" y="230">NPV, millions (solid line: zero; dashed line: base case)</text>  
</g>  
</svg>

Every bar crosses zero. The ranking depends on the ranges you chose, so a narrow range can make a dangerous input look harmless.

#### Step 3: find the flip points

*Why?* A flip point needs no guess about the range. It shows how much room the plan has.

NPV is zero when yearly cash equals $1000 \div 3.790 = 263.9$ million. The pitch has only about $16 million per year of cushion. For yield:

$$
800 \times Y - 160 - 200 = 263.9 \quad\Rightarrow\quad Y = 0.780
$$

Here 800 is the revenue in millions at 100% yield.

| Input | Base | Flip point | Room before NPV is negative |
| --- | --- | --- | --- |
| Price | $20 | $19.50 | 2.5% lower |
| Die yield | 80% | 78.0% | 2 points |
| Utilization | 80% | 77.3% | 2.7 points |
| Uptime | 80% | 77.3% | 2.7 points |
| Ramp | On time | About 7 weeks late | About 7 weeks |

The ramp figure assumes year-1 sales and wafer cost are lost evenly with each week of delay.

#### Step 4: move linked inputs together

Real inputs often share a cause. Suppose yield learning is slow. The ramp slips, competitors ship first, and customers buy elsewhere.

```mermaid
flowchart LR
    S["Shared cause: slow yield learning"] --> R["Ramp slips"]
    S --> Y["Lower die yield"]
    R --> P["Lower price"]
    R --> U["Lower utilization"]
    A["Uptime"] --> W["Wafers per year"]
    U --> W
    W --> G["Good dies per year"]
    Y --> G
    G --> V["Revenue"]
    P --> V
    V --> C["Yearly net cash"]
    W --> K["Wafer running cost"]
    K --> C
    F["Fixed running cost"] --> C
    R --> C
    C --> N["Net present value"]
    B["Build cost"] --> N
```

A **linked-input scenario** is one consistent story in which a named cause moves several inputs at once.

| Input | Base | Slow-learning scenario | Causal reason |
| --- | --- | --- | --- |
| Ramp | On time | 1 year late | Process not ready |
| Yield, years 2–5 | 80% | 70% | Learning still behind |
| Price | $20 | $18 | Competitors arrived first |
| Utilization | 80% | 70% | Customers moved elsewhere |
| Uptime | 80% | 80% | No link argued, so unchanged |

In years 2 to 5, the line runs 70,000 wafers and makes 24.5 million good dies. Yearly cash is $441 - 140 - 200 = 101$ million. Year 1 is −200 million.

$$
\text{NPV} = -1000 - 200(0.909) + 101(3.790 - 0.909) = -891 \text{ million}
$$

That is far below any single bar. Recalculate the whole model rather than adding swings, because inputs multiply each other. Adding the four separate losses would give about −1,148 million, which is also wrong.

**Linking changes the odds too.** Give each of the four bad inputs a 1-in-5 chance. If they were independent, all four would occur with chance $0.2^4$, or 16 in 10,000. If one 1-in-5 cause drives all four, the chance is 2,000 in 10,000.

#### Step 5: name the assumption that can sink the plan

A **thesis-killing assumption** is one whose believable failure, along with whatever it drags with it, pushes NPV below zero. A thesis here means the argument for spending the money. Check two things: how little room there is, and how weak the support is.

Here it is: **"yield learning will reach 80% in time for volume selling in year 1."**

- The room is tiny: 2 yield points or about 7 weeks.
- The support is weak: trial production shows 72%. Under the simple exponential yield model, reaching 80% means cutting defect density by about one third at the same die size.
- The failure spreads into price and utilization.

Utilization has the widest bar, but much of its downside can follow from this same assumption. The widest bar alone does not identify the root risk.

### Faded Example

You chose a package for a product brief earlier. Now test whether a chiplet choice survives the money.

**Pitch:** spend $300 million on an assembly line. It sells for 4 years at a 10% discount rate (factors add to 3.169).

- It starts 1,000,000 packages per year, each carrying five chiplets on a silicon interposer (a slab of silicon carrying the wiring between them).
- Assembly yield is 90%, and the price is $400 per good package.
- Each package started costs $220. Fixed running cost is $40 million per year.

**Step 1 (done for you).** Good packages number 900,000. Yearly cash is $360 - 220 - 40 = 100$ million, so $\text{NPV} = -300 + 100 \times 3.169 = +17$ million.

> [!question] Step 2: your turn  
> At what assembly yield does NPV reach zero?

> [!check]- Answer & Why  
> Required yearly cash is $300 \div 3.169 = 94.7$ million. Then $400 \times Y - 220 - 40 = 94.7$, so $Y = 0.887$, or **88.7%**.
>
> The room is only 1.3 points. Assembly yield compounds: 90% is about $0.979^5$. If each attachment succeeds 97% of the time instead of 97.9%, package yield is $0.97^5 = 85.9\%$, well past the flip point.

> [!question] Step 3: your turn  
> The interposer supplier falls short. Starts drop to 850,000. A hastily added second supplier lowers assembly yield to 88%. Price is unchanged. Find NPV.

> [!check]- Answer & Why  
> Good packages are $850{,}000 \times 0.88 = 748{,}000$. Revenue is $299.2 million and package cost is $0.85 \times 220 = 187$ million.
>
> Yearly cash is $299.2 - 187 - 40 = 72.2$ million, so NPV is about **−71 million**.
>
> Both inputs move because one shortage causes both: fewer parts, then a substitute part that assembles less well.

> [!question] Step 4: your turn  
> State the thesis-killing assumption in one sentence, and say why.

> [!check]- Answer & Why  
> "The qualified interposer supplier will deliver enough for 1,000,000 starts."
>
> Supply is capped by the scarcest input. Starts of 850,000 alone give about −50 million, and the replacement supplier adds a yield loss. Good dies and a proven assembly step cannot make up for missing interposers. In a real case, you would check what firm supply commitment supports this number.

### Boundary Conditions & Failure Modes

| When the method misleads | Why | What to do |
| --- | --- | --- |
| A mechanism is missing from the model | Changing inputs cannot reveal an effect the model does not contain | Ask what physical or market effect could act that no input represents |
| Ranges are chosen to be comfortable | Swings shrink and the ranking changes | Give a reason for each end and report flip points |
| A limit switches on | If tools are the bottleneck, extra orders add no sales | Recheck the binding constraint in every scenario |
| Definitions overlap | Some reports already include uptime inside utilization | Read the definition so downtime is not counted twice |
| Every worst value is stacked together | A pile of bad numbers may not be a believable story | Move an input only when you can name the causal link |
| The cash model is too thin | This one omits taxes, resale value and later extra spending | Add them if they could move NPV across zero; depreciation matters here through its effect on tax |

**Digital twins.** A pitch may say, "Our digital twin removes ramp risk." A digital twin is a model updated by live data. If it lacks a heating effect that shifts the pattern, calibration can adjust other settings until old data fit. Its predictions may still fail under new conditions.

Keep the ramp and yield ranges wide until the twin has been validated on conditions it was not tuned on. Live data does not repair bad underlying physics by itself.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: factory automation  
> Compare two designs over 5 years at 10% (factors add to 3.790). Both options are measured against today's manual line. Money is in millions. Each hour of unplanned stoppage costs $6,000.
>
|  | Full automation | Hybrid (people handle exceptions) |
| --- | --- | --- |
| Up-front cost | 12 | 6 |
| Yearly labor saving | 5.0 | 2.8 |
| Yearly added upkeep | 1.0 | 0.5 |
| Added stoppage hours per year | 40 | 30 |
>
> If product variety widens, full automation gets upkeep of 1.6 and 200 stoppage hours. Hybrid gets upkeep of 0.6 and 60 hours.
>
> (a) Find both base NPVs. (b) Find the stoppage-hour flip point for full automation. (c) Find both NPVs under wider variety. (d) Name the thesis-killing assumption for full automation.

> [!check]- Answer & Why  
> **(a)** Full: cash is $5.0 - 1.0 - 0.24 = 3.76$, so NPV is **+2.25**. Hybrid: cash is $2.8 - 0.5 - 0.18 = 2.12$, so NPV is **+2.03**. Full automation leads slightly.
>
> **(b)** Required cash is $12 \div 3.790 = 3.166$. Stoppage cost can be $5.0 - 1.0 - 3.166 = 0.834$ million, or about **139 hours**, with upkeep held at base.
>
> **(c)** Full: cash is $5.0 - 1.6 - 1.2 = 2.2$, so NPV is **−3.66**. Hybrid: cash is $2.8 - 0.6 - 0.36 = 1.84$, so NPV is **+0.97**.
>
> **(d)** "Product variety will stay narrow." One cause raises both upkeep and stoppages. Full automation wins only under some conditions; people handling exceptions can be worth more than the extra labor saving. Keeping those people practiced also matters if they are to take over when the system fails.

> [!question] Transfer: a lithography bottleneck  
> A line runs 80,000 wafers per year, with 500 gross dies, 80% yield, a $20 die price and $2,000 running cost per wafer. Exposure is the bottleneck step.
>
> A pitch says: "Lower the exposure dose and get 20% more wafers. It costs nothing up front."
>
> What yield makes the change break even? Which two assumptions would you test?

> [!check]- Answer & Why  
> Today, cash before fixed cost is $80{,}000 \times (500 \times 0.80 \times 20 - 2{,}000) = 480$ million dollars.
>
> At 96,000 wafers, break-even requires $96{,}000 \times (10{,}000Y - 2{,}000) = 480{,}000{,}000$, so $Y = 0.70$.
>
> **Test 1: yield stays above 70%.** A lower dose means fewer photons, more random variation and possibly more stochastic defects. Speed and yield are linked, so varying throughput alone overstates the case.
>
> **Test 2: all 96,000 wafers can be finished and sold.** Another step may become the bottleneck, or orders may stop at 80,000. With no extra sales, any yield loss simply reduces cash.
>
> Either can kill the pitch. Which is more urgent depends on the support for each.

### Retention Anchors

**Decision triggers**

- When a pitch gives one NPV, ask where it crosses zero.
- When two inputs could share a cause, move them together.
- When an input has little room and weak support, examine it as a possible thesis-killer.

**Invariants**

- A swing is only as sensible as the range behind it.
- A flip point is calculated with stated values for every other input.
- A linked scenario needs a causal reason for each change.

**Common traps**

- Treating a detailed spreadsheet as an accurate forecast.
- Assuming that separate tests cover combined failures.
- Adding swings instead of rerunning the model.
- Letting a node name, automation level or digital twin stand in for measured performance.

The compact habit is **vary, rank, flip, link, name**. The next unit asks you to apply it to a fab investment thesis without help.

## Unaided capstone: a fab investment thesis

## Unaided capstone: a fab investment thesis

### Advance Organizer

A **fab** is a chip factory. An **investment thesis** is the argument that money spent now will return more later. You have already tested the pieces of such an argument one at a time. Here you connect them and reach a decision on your own.

| Earlier capstone | What you practised | Its place in a thesis |
| --- | --- | --- |
| Stress-test a yield claim (ch01.it06) | What share of chips will work? | Supply of good chips |
| Audit a next-node claim (ch02.it06) | Faster or cheaper than what, under what conditions? | The headline promise |
| Judge a lithography roadmap (ch03.it06) | Can the patterns be printed at the needed rate? | Wafers per month |
| Choose a package (ch04.it06) | Can the chips be assembled into the product? | Shippable units |

You will also use one habit from ch08.it04: find the assumption that flips the answer.

**The problem solved:** every claim in a pitch can sound reasonable while the pitch as a whole still loses money.

> [!question] Entry Prediction  
> A company called Northgate says its new fab can supply enough chips for 6.48 million good products a year. Its packaging supplier can support only 4.5 million. Northgate forecasts that customers will want 6 million, and it holds signed orders for 2 million.
>
> Commit before reading on: which of these four numbers can you count on selling each year? What would have to be true to sell more?

> [!check]- Answer & Why  
> Count on **2 million**, because only those have signatures. You could reach 4.5 million if the forecast orders arrive. Reaching 6 million also needs more packaging supply. Reaching 6.48 million needs more packaging *and* more orders than even the forecast shows.
>
> Sales cannot exceed what you can make, what you can package, or what someone will buy. The smallest of these sets the number.

### Concrete-to-Abstract Model

#### Four breakdowns (invented teaching cases)

**1. The big chip that mostly fails.** A **die** is one chip's rectangle on a silicon disc called a **wafer**. A **killer defect** is a flaw that ruins a die. With $D = 0.5$ killer defects per cm², the share of working dies is $Y = e^{-AD}$, where $A$ is die area.

- A 1 cm² die: $e^{-0.5} \approx 61\%$ work.
- A 4 cm² die: $e^{-2} \approx 14\%$ work.

**2. The chiplet rescue, and its bill.** Split the 4 cm² chip into four 1 cm² **chiplets** (small dies that act together). Test each one, then mount the good ones on an **interposer**, a silicon base plate that wires them together. Suppose each mounting succeeds 98% of the time, so all four succeed $0.98^4 \approx 92\%$ of the time.

| Design | Wafer area used per working product (ignoring edge loss) |
| --- | --- |
| One big die | $4 / 0.135 \approx 29.6$ cm² |
| Four chiplets | $4 / 0.607 / 0.922 \approx 7.2$ cm² |

The chiplets save silicon. The bill is extra testing, an interposer, energy to move data between dies, and dependence on a packaging supplier.

**3. The controller that chased noise.** A coating step is on target, but readings scatter randomly by 2 nm (a nanometer, nm, is a billionth of a meter) from wafer to wafer. A controller "corrects" the full error after every wafer. It is reacting to chance, so it adds yesterday's random error to today's. If each wafer's scatter is independent, the spread grows from 2 nm to about $\sqrt{2} \times 2 \approx 2.8$ nm. This is tampering.

**4. The robot line that was walked back.** Five robot stations in a row are each running 95% of the time. With no parts stored between them, and independent failures, any stop halts the line: $0.95^5 \approx 77\%$ uptime.

| Line | Speed while running | Uptime | Average output |
| --- | --- | --- | --- |
| All robot | 100 per hour | 77% | 77 per hour |
| People plus machines | 90 per hour | 92% | 83 per hour |

The factory removed some robots and brought people back to clear faults.

#### Connecting them: the thesis dependency chain

Each breakdown damages a different link. A **thesis dependency chain** is the ordered set of things that must be true for the money to come back, where each link feeds the next.

```mermaid
flowchart TD
  C["Roadmap claim: what improves, versus what?"] --> L["Lithography: wafers printed per month"]
  L --> Y["Yield: good dies per wafer"]
  K["Sensing and control"] --> Y
  L -. "more light dose: fewer random defects, slower printing" .-> Y
  Y --> P["Packaging: good products, capped by supplier"]
  A["Automation and people: uptime and running cost"] --> L
  A --> P
  P --> S["Units sold: smaller of supply and demand"]
  D["Demand: orders"] --> S
  S --> V["Value: discounted cash minus investment"]
```

**Lithography** means printing the chip's patterns onto wafers with light. The invariant (the rule that holds for every pitch) is:

$$
\text{units sold} = \min(\text{fab supply},\ \text{packaging supply},\ \text{demand})
$$

Improving a link that is not the smallest adds no sales.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: the Northgate thesis

> "Our '2 nm' fab is leading edge, so it is a safe bet. We will start 5,000 wafers a month at 80% yield, predicted by our digital twin. Each product uses four chiplets. We need $2,000 million."

A **digital twin** is a computer model of the factory, updated with live data.

| Input | Value | Evidence behind it |
| --- | --- | --- |
| Printing machine (scanner) | 1 machine, 150 wafer passes per hour, 90% uptime | Supplier demonstration |
| Passes per wafer | 15 | Design plan |
| Dies that fit on a wafer | 600, each 1 cm² | Geometry |
| Die yield | 80% | Model only, no wafers yet |
| Assembly yield per product | 90% | Trial production |
| Packaging supplier limit | 5.0 million assembly attempts a year | Written contract |
| Demand | 6.0 million forecast, 2.0 million signed | Sales team and contracts |
| Price per good product | $300 | Assumed to hold |
| Cost per assembly attempt | $50 | Trial production |
| Yearly running cost, wafers included | $500 million | Estimate |

Simplifying assumptions: $2,000 million is paid now, followed by six full years of sales, a 10\% discount rate, no tax and no resale value. Running cost stays at $500 million even if output falls.

**Step 1. Unpack the headline.** "2 nm" is a product label, not a measured size that guarantees speed or cost. "Safe" names no baseline and no conditions.  
*Why first:* a label cannot enter a calculation. Only quantities can.

**Step 2. Lithography.** A month has about 720 hours.

$$
\frac{150 \times 0.90 \times 720}{15} = 6{,}480 \text{ wafers per month}
$$

This covers the planned 5,000.  
*Why:* a yield promise is worth nothing for wafers that cannot be printed.

**Step 3. Yield.** $60{,}000 \text{ wafers a year} \times 600 \times 0.80 = 28.8$ million good dies, enough for **7.2 million** assembly attempts.  
*Why:* dividing by four chiplets turns dies into the thing customers buy.

**Step 4. Packaging.** The supplier allows only 5.0 million attempts. At 90% success, that gives **4.5 million** good products.  
*Why:* supply is capped by the scarcest input.

**Step 5. Demand.** The smaller of 4.5 million supply and 6.0 million forecast is 4.5 million. Signed orders cover only 2.0 million of it.

**Step 6. Value.** In $ millions, with units in millions:

$$
\text{yearly cash} = (4.5 \times 300) - (5.0 \times 50) - 500 = 600
$$

Six yearly payments discounted at 10% are worth 4.355 times one payment today. So **net present value (NPV)**, today's worth of the future cash minus the investment, is:

$$
600 \times 4.355 - 2000 \approx +613
$$

*Why not stop here:* this is only the value *if the claims are true*.

**Step 7. Find the flip point.** Each good product brings in $300 - 50/0.9 \approx 244.4$ dollars after assembly cost. NPV is zero when yearly cash is $2000/4.355 \approx 459$:

$$
244.4\,q - 500 = 459 \quad\Rightarrow\quad q \approx 3.92 \text{ million good products a year}
$$

Now change linked inputs together.

| Scenario | Units sold (millions) | NPV ($ millions) | What limits sales |
| --- | --- | --- | --- |
| As claimed | 4.50 | +613 | Packaging |
| Yield 50% instead of 80% | 4.05 | +134 | Yield |
| Yield 50%, plus scanner at 100 per hour and 80% uptime | 3.11 | −866 | Printing and yield |
| Demand only 3.0 million | 3.00 | −984 | Demand |
| Signed orders only | 2.00 | −2,048 | Demand |

The third row is linked for a reason. Extra light dose fights random printing defects but slows the scanner. Here it slows printing to 3,840 wafers a month while other defects still hold yield at 50%.

One more risk: if sales start a year late, NPV falls to about +68, even if you generously assume no running cost in the lost year.

**Step 8. Write the evidence request list.** An **evidence request list** names, for each weak link, the proof you need and the result that would change your decision. Evidence climbs a ladder: lab demo, then trial production, then volume production.

| Link | Ask for | Result that changes the decision |
| --- | --- | --- |
| Demand | Binding orders, and what happens if a customer cancels | Below 3.92 million a year |
| Printing and yield | Trial wafers at the production light dose: defect count and passes per hour, measured together | Together they support fewer than 3.92 million |
| Packaging | Supplier's delivery record and allocation terms | Below 4.36 million attempts ($3.92/0.9$) |
| Schedule | Dated ramp plan with yield milestones | Sales slip of a year or more |
| Control | Product spread with the controller on and off | Spread is no smaller with it on |
| Digital twin | Predictions checked against wafers it was not tuned on | Misses large enough to move yield past the flip point |

**Step 9. Rule.** An **invest, stage or decline verdict** is a decision with its conditions written down.

```mermaid
flowchart TD
  Q1{"Value positive using claims, corrected by any evidence?"} -- No --> X["DECLINE"]
  Q1 -- Yes --> Q2{"Still positive in the plausible weak cases?"}
  Q2 -- Yes --> I["INVEST, with stated conditions"]
  Q2 -- No --> Q3{"Can a smaller first payment test the weak links?"}
  Q3 -- Yes --> S["STAGE, with numbered gates"]
  Q3 -- No --> X
```

**Verdict: stage.** Release a first $300 million of the $2,000 million for a trial line. Release the rest only if all three gates pass:

1. Signed orders reach at least 4.0 million a year.
2. Measured yield and printing rate together support at least 4.0 million good products a year.
3. Packaging supply of at least 4.5 million attempts is confirmed.

The gates sit slightly above the flip point to leave some margin. A trial line cannot prove volume-production uptime, so passing lowers the risk without removing it. Staging also costs time, so plan the trial to overlap with work that must happen anyway.

#### Faded practice

> [!question] Your turn: is more packaging worth buying?  
> For an extra $300 million paid now, Northgate can raise packaging supply to 7.0 million attempts a year. Keep the forecast demand of 6.0 million.
>
> 1. *(Given)* At 80% yield, the fab supports 7.2 million attempts.
> 2. Find the units sold.
> 3. Find the NPV of the **extra** spending.
> 4. Repeat at 50% yield, with the scanner still at its claimed rate.
> 5. Rule: invest in the extra supply, stage it, or decline it?

> [!check]- Answer & Why  
> **At 80% yield:** $\min(7.2, 7.0) \times 0.9 = 6.3$ million good products, but demand is 6.0 million, so sales are 6.0 million. Demand now binds. Attempts needed are $6.0/0.9 \approx 6.67$ million.
>
> Yearly cash is $6.0 \times 300 - 6.67 \times 50 - 500 \approx 967$, a gain of 367. The extra NPV is $367 \times 4.355 - 300 \approx +1{,}297$.
>
> **At 50% yield:** the fab supports only 4.5 million attempts, below the existing 5.0 million limit. The new supply adds nothing, so the extra NPV is **−300**.
>
> **Verdict: stage.** Secure an option if the supplier offers an affordable one. Pay in full only once yield is well above about 56% (the point where the fab outgrows 5.0 million attempts) and orders exceed 4.5 million.
>
> **Why:** removing a limit pays only while that limit is the one binding.

#### Misconception repair

**"A leading-edge label makes a fab a safe bet."** Northgate keeps its "2 nm" label in every row of the scenario table, while NPV runs from +613 to −2,048. The label did not move; the links did.

**"A smaller nanometer number means proportionally faster and cheaper chips."** Reading "3 nm to 2 nm" as a true shrink would predict a chip $(2/3)^2 \approx 44\%$ of its old area. Suppose instead that logic packs 1.2 times denser, on-chip memory does not shrink, the chip's area was half each, and a wafer costs 1.3 times more:

$$
\text{new area} = \frac{0.5}{1.2} + \frac{0.5}{1.0} \approx 0.92, \qquad \text{new cost} \approx 1.3 \times 0.92 \approx 1.19
$$

At equal yield, the chip costs about **19% more**. These are invented numbers, chosen to show the mechanism. Speed also needs its own evidence, because wire delay and power limits do not follow the label.

**"Full automation always beats keeping people in the loop."** The robot line was faster while running but shipped less. Automation can win for stable, repetitive work with rare faults. Mixed products and unusual faults favour flexible machines with trained people. Compare them task by task.

**"A digital twin will fix a weak physical model."** Live data can retune the settings a model already has. It cannot supply a cause the model leaves out, such as residue slowly building up inside a machine. The twin may match yesterday and fail under new conditions. Require checks on unseen conditions, a stated operating range, and a safe fallback outside it.

### Exit Check (Production & Transfer)

Work both without looking back.

> [!question] 1. Audit a roadmap claim  
> "Our '1.4 nm' fab prints smaller features, so its chips will be cheaper. The yield model says 85%, so investors are safe."
>
> Explain how the yield figure could be accurate and the investment could still lose money. Then name three evidence requests, each with the result that would change your decision.

> [!check]- Answer & Why  
> **Causal explanation:** yield only sets how many printed dies work. Sales can still be capped by printing rate, packaging or orders. Even with adequate sales, price minus costs may not repay the investment after discounting.
>
> **Three strong requests (others can be valid):**
>
> - Cost per good packaged product against a named current product at the same speed or power. It changes the decision if the new one is not cheaper or cannot earn a higher price.
> - Yield and wafer rate measured together at production light dose. It changes the decision if good output falls below the break-even volume.
> - Binding orders and packaging supply. It changes the decision if the smaller of the two is below break-even volume.
>
> **Why it works:** each request follows the chain to value and names a number that could overturn the claim. "Show us more data" does neither.

> [!question] 2. Rule on an unseen automation pitch  
> A chip assembly plant proposes a $120 million line with no people on the floor. Customers have a signed five-year contract for 900,000 units a year across 30 product types. Each unit brings in $50 after per-unit costs. The line runs 8,000 scheduled hours a year, with 400 product changeovers.
>
|  | No-people line | People-plus-machines line |
| --- | --- | --- |
| Investment | $120 million | $60 million |
| Yearly fixed running cost | $12 million | $20 million |
| Speed while running | 200 per hour | 150 per hour |
| Hours lost per changeover | 4 | 1 |
| Uptime outside changeovers | 6 stations in series, 97% each (vendor demo) | 92% for the whole line (volume production elsewhere) |
>
> The vendor adds that a camera "self-corrects placement after every unit," and that a digital twin tuned on 5 product types guarantees the uptime.
>
> Plausible weak cases: 92% per station for the no-people line, and 85% for the whole people-plus-machines line. Five yearly payments at 10% are worth 3.791 times one payment. Rule on both options and state your conditions.

> [!check]- Answer & Why  
> **Capacity as claimed**
>
> - No people: $(8000 - 1600) \times 200 \times 0.97^6 \approx 1.07$ million.
> - People plus machines: $(8000 - 400) \times 150 \times 0.92 \approx 1.05$ million.
>
> Both exceed the 900,000 ordered, so extra capacity earns nothing.
>
> **NPV as claimed** ($ millions)
>
> - No people: $(45 - 12) \times 3.791 - 120 \approx +5$.
> - People plus machines: $(45 - 20) \times 3.791 - 60 \approx +35$.
>
> **Weak cases**
>
> - No people: $0.92^6 \approx 0.61$, so output is about 776,000. NPV is about **−18**.
> - People plus machines: output is 969,000, still above orders. NPV stays about **+35**.
>
> **Verdict:** **decline** the no-people line as pitched and **invest** in the people-plus-machines line. A trial of the no-people design could test its weak link, but even with every claim met it is worth less than the alternative, so staging it has little point here.
>
> **Conditions:** the contract is enforceable, and the other plant's uptime applies to this product mix. The chosen line needs about 717,000 units a year to break even. Trained staff, and time for them to practise fault recovery, are part of its cost.
>
> **Claims to reject as proof:** correcting after every unit may chase camera noise, so ask for placement spread with correction on and off. A twin tuned on 5 product types is extrapolating to the other 25 and guarantees nothing about them.

### Retention Anchors

**Core primitives**

- **Thesis dependency chain:** claim → printing → yield → packaging → sales (limited by demand) → value. Control and automation act on yield, uptime and cost.
- **Evidence request list:** link, proof wanted, and the number that would change the decision.
- **Verdict:** invest, stage or decline, always with conditions.

**Causal edges**

- The smallest of fab supply, packaging supply and demand sets sales.
- More light dose can reduce random defects but slows printing.
- Correcting pure noise increases spread.
- Stations in series with no buffers multiply their uptimes.
- Removing a limit pays only while it binds.

**Boundary conditions**

- A node label is a name, not a measurement of speed, cost or safety.
- Positive NPV on claimed numbers is where testing starts.
- A model is trustworthy only within the conditions where it has been checked.
- Stage only when the first payment can actually answer the open question.
- The figures here are invented and simplified. A real decision also needs tax, ramp timing, price changes and resale value.

## Final transfer: unlabeled pitches, your method

## Final transfer: unlabeled pitches, your method

### Advance Organizer

**Where you are.** This is the last unit. Earlier you audited a next-node claim, a lights-out factory (one run with no people on the floor) and a fab investment thesis. You knew which topic each was testing. A real pitch doesn't tell you.

**Quick refreshers:**

- **Inspector audit:** "99% accurate" means little until you know how common defects are, and how often the inspector raises false alarms or misses.
- **Smart-control audit:** a controller is limited by what it can sense and how late its correction arrives.
- **Lights-out audit:** the rare cases a machine can't handle often decide the economics.
- **Fab thesis capstone:** find the assumption that kills the thesis, then say invest, stage (fund in steps, each unlocked by evidence) or decline.

**The new problem:** deciding *which* of your tools to pick up first. All companies and numbers below are invented for practice.

> [!question] Entry Prediction  
> A vendor says: "Our brighter light source doubles your exposure tool's speed, so your fab's output doubles." The exposure tool (which prints the circuit pattern) handles 100 wafers per hour. Etching handles 120 and inspection 110. Every wafer passes through all three.
>
> Predict the new output, and name what limits it.

> [!check]- Answer & Why  
> **110 wafers per hour, a 10% gain.** The exposure tool can now do 200, but a line runs at the pace of its slowest step, which is now inspection. The optics claim could be completely true while the business claim is false. The limit that matters moved somewhere the pitch never mentioned.

---

### Concrete-to-Abstract Model

#### Four cases, four different weak points

**Case 1: the yield curve breaks a big chip.** Yield is the fraction of dies that work. With $D = 0.2$ killer defects per cm², the model $Y = e^{-AD}$ (with $A$ the die area) gives:

| Die area | 1 cm² | 3 cm² | 6 cm² | 8 cm² |
| --- | --- | --- | --- | --- |
| Yield | 82% | 55% | 30% | 20% |

**Case 2: splitting the chip moves the problem.** Cutting a 6 cm² design into four chiplets (small dies joined in one package) raises the yield of each die to about 72%. Now all four must be attached successfully, and you need a supplier with room to assemble them.

**Case 3: cleaning up a noisy sensor destabilizes a heater.** Engineers averaged many temperature readings to smooth out jitter. The average described the *past*, so corrections arrived late and the temperature began to swing.

**Case 4: the faster factory ships less.** A day has 16 working hours and three product changeovers (stops to switch products).

| Line | Speed while running | Hours lost per changeover | Daily output |
| --- | --- | --- | --- |
| Fully automated | 120 units/h | 2 h | 120 × 10 = **1,200** |
| Robots plus people | 90 units/h | 0.25 h | 90 × 15.25 = **about 1,373** |

One routine that always starts with yield would find nothing to calculate in Cases 3 and 4.

#### Concept 1: Claim triage

**Claim triage** means sorting a pitch to find which limits can touch the promise that earns the money, then examining the tightest one first. (The word comes from emergency rooms: treat what is most urgent, not who arrived first.)

```mermaid
flowchart TD
    A["1. Money claim: what must be true for this to pay?"] --> B["2. Tag only the limits that can touch that claim"]
    B --> C["3. Rough screen: how much headroom does each have?"]
    C --> D["4. Work through the tightest one in detail"]
    D --> E{"Does fixing it expose another limit?"}
    E -- "yes" --> C
    E -- "no" --> F["5. Verdict, confidence, what would change it"]
```

**Headroom** is what you have divided by what you need. Below 1, the claim is already broken. Above 1, there is spare room.

Use this table as an **index** to jump into, not a list to march through:

| If the pitch leans on... | Suspect limit | First tool |
| --- | --- | --- |
| "Smaller node," "denser" | Label versus real density and wafer price | Cost per good die |
| "Finer features," "faster printing" | Resolution, depth of focus, random defects, bottleneck | $k_1\lambda/NA$; dose; line rate |
| "Big chip," "chiplets," "stacked" | Yield, assembly, heat, memory traffic, supply | Yield curve; compounding; heat path |
| "Smart control," "AI inspection" | Noise, bias, delay, base rate | Delay budget; false alarms versus misses |
| "Digital twin" | Missing mechanism, untested conditions | Validation on unseen cases |
| "Lights-out," "labor savings" | Exceptions, changeovers, uptime | Line rate; net present value (NPV) |

In the second row, $\lambda$ is the light's wavelength, $NA$ (numerical aperture) measures how wide a cone of light the optics use, and $k_1$ is a process difficulty factor. NPV is today's value of future cash minus the up-front cost.

#### Concept 2: Verdict with stated confidence

A verdict has four parts:

> **[Invest / Stage / Decline]**, with **[high / medium / low]** confidence, because **[binding limit and number]**. I would change the call if **[flip point, shown by named evidence]**.

The **binding limit** is the one that bites first. The **flip point** is the input value that reverses your choice. For this unit, use these confidence levels (a working convention, not an industry standard):

| Confidence | When to use it |
| --- | --- |
| High | The call holds across the believable range of inputs, and they rest on solid production evidence or plain arithmetic |
| Medium | The call holds across that range, but the range rests on assumptions or early tests |
| Low | A believable value of an unchecked input would reverse the call |

Confidence describes **how firm your call is**, not how likely the company is to succeed. You can decline with high confidence.

**The invariant:** *The pitch's promise decides which limits matter; the tightest of those decides the call; the flip point says what could change it.*

---

### Worked → Faded Practice + Misconception Repair

#### Worked example

> **Pitch:** "We build a 3 nm-class processor. Splitting our 600 mm² die into four chiplets halves unit cost. We will ship 500,000 units next year."

**Supplied data:** wafer price $17,000; $D = 0.2$/cm². A single large die gives 90 candidate dies per wafer. Each chiplet is 165 mm² (including 10\% extra for chip-to-chip links) and gives 376 candidates. Packaging costs $50 for one die or $150 for four on an interposer (a silicon wiring layer under the chiplets). Each attachment succeeds 99% of the time. Committed supply: 1,000 wafers and 20,000 four-chiplet assemblies per month. Heat: 400 W through 0.12 °C/W, with a 60 °C rise allowed.

**Step 1: Name the money claim.** Sell 500,000 units at the lower cost. *Why:* this tells you which limits are relevant. "3 nm-class" is a product label and enters none of the calculations here.

**Step 2: Tag.** Die yield, assembly yield, wafer supply, packaging supply, heat. *Why:* each can block either "cheap" or "500,000." A 600 mm² die is printable in one exposure field (limit roughly 800 mm² on standard tools), so printability isn't the problem.

**Step 3: Screen.** Each month needs about 43,400 assemblies and 642 wafers (derived in Step 4).

| Limit | Have | Need | Headroom |
| --- | --- | --- | --- |
| Wafers per month | 1,000 | 642 | 1.56 |
| Assemblies per month | 20,000 | 43,400 | **0.46** |
| Temperature rise | 60 °C allowed | 48 °C | 1.25 |

*Why:* rough ratios show where to spend your effort. Packaging is the only one below 1.

**Step 4: Work the binding limit.** Assembly success compounds: $0.99^4 = 0.961$.

$$
\text{Assemblies needed} = \frac{500{,}000}{0.961} \approx 520{,}500 \text{ per year} \approx 43{,}400 \text{ per month}
$$

Committed capacity yields $240{,}000 \times 0.961 \approx 230{,}500$ good units, **under half the promise**. Extra wafers can't help, because output is capped by the scarcest input. For the wafer row: $520{,}500 \times 4$ chiplets $\div (376 \times 0.72) \approx 7{,}700$ wafers per year.

**Step 5: Check the other half of the claim, cost.**

| Per good unit | One large die | Four chiplets |
| --- | --- | --- |
| Yield per die | $e^{-1.2} = 30\%$ | $e^{-0.33} = 72\%$ |
| Silicon cost | $627 | 4 × $63 = $252 |
| Plus packaging | $677 | $402 |
| Divide by assembly success | ÷ 0.99 = **$684** | ÷ 0.961 = **$418** |

The saving is **39%, not 50%**. The chiplet advantage disappears only if each attachment succeeds less than about 87.5% of the time.

**Step 6: Verdict.** **Stage, medium confidence.** The shipping claim fails on the company's own supply figures. The chiplet cost advantage looks real but rests on unproven defect and attachment rates. **Invest** becomes reasonable with signed capacity of at least 43,400 assemblies per month, trial-production data supporting those rates, and a payback that survives the corrected cost.

#### Faded practice: you finish it

> [!question] Complete Steps 3 to 5  
> **Pitch:** "Our controller averages 16 readings, cutting sensor noise by four times. That holds a wafer-heating plate within ±0.5 °C of target and pays back through less scrap."
>
> **Data:** one reading scatters by about 2 °C. A reading arrives every 0.5 s. The heater already has 2 s of dead time (delay before a correction shows any effect). At the planned gain (strength of correction), tests were stable only up to 4 s of total delay. The sensor also reads a constant 1.5 °C off a trusted reference.
>
> **Step 1 (done):** the money claim is "plate stays within ±0.5 °C."  
> **Step 2 (done):** tags are sensing and control. By the square-root rule, scatter becomes $2/\sqrt{16} = 0.5$ °C.
>
> **Your turn:**  
> 3. Find the total loop delay. A moving average lags by $(N-1)/2$ reading intervals, where $N$ is the number of readings.  
> 4. Name the error averaging cannot remove.  
> 5. Give a four-part verdict.

> [!check]- Answer & Why  
> **3.** Added lag is $(16-1)/2 \times 0.5 = 3.75$ s, so total delay is **5.75 s**, beyond the 4 s tested as stable. Late corrections keep pushing after the plate has already moved, risking overshoot and growing swings.
>
> **4.** The **1.5 °C bias**. Averaging shrinks random scatter, but every reading shares the same offset. A controller that "holds target" on this sensor holds the plate about 1.5 °C away from it.
>
> **5.** **Decline the claim as designed, high confidence.** The bias alone is three times the allowed error. I would reconsider if the sensor is calibrated, total delay is brought inside 4 s with margin, and a trial shows the *true* plate temperature stays within ±0.5 °C.
>
> Shortening the average to 9 readings gives exactly 4 s of delay and about 0.67 °C of reading scatter. That leaves no delay margin and still doesn't prove the plate stays in the band. A quieter or faster sensor, or gentler gain, may be needed, and each must be tested.

#### Misconception repair

**"One checklist in one fixed order can judge every pitch."** Run "printing → yield → packaging → payback" on the heater. The first three find nothing, then payback uses the claimed scrap savings and looks attractive. Bias and delay are never examined. The *routine* of triage repeats; the technical checks and their order depend on the claim.

**"A smaller nanometer label means proportionally faster and cheaper."** Suppose a die is 50% logic, 30% memory and 20% analog. A new node packs them 1.6×, 1.2× and 1.0× as densely, at 1.5× the wafer price.

$$
\text{New area} = \frac{0.5}{1.6} + \frac{0.3}{1.2} + \frac{0.2}{1.0} \approx 0.76
$$

Cost per die is about $1.5 \times 0.76 = 1.14$ times the old cost: **14% more expensive**, before yield and wafer-edge effects. Speed doesn't follow the label either, since wire delay and power limits don't shrink in step.

**"Full automation always beats keeping people in the loop."** In Case 4, automation wins at two changeovers a day (1,440 versus 1,395 units) and loses at three. The flip point is about 2.2. Product mix decides it. People also need practice on the manual task, or their ability to step in fades.

**"A digital twin will fix a weak physical model."** A digital twin is a model updated with live data. Suppose it treats two stacked dies, each using 100 W, as one layer. The top die sits against the cooler (0.2 °C/W), and heat from the bottom die must also cross the joint between them (0.15 °C/W).

| Temperature rise | Calculation | Result |
| --- | --- | --- |
| Top die, where the sensor is | 200 × 0.2 | 40 °C |
| Bottom die, unmeasured | 40 + 100 × 0.15 | **55 °C** |

The twin can match its sensor perfectly and still miss the hottest spot by 15 °C. Live updates tune numbers inside a model; they don't reliably supply a missing mechanism.

---

### Exit Check (Production & Transfer)

Work each one on paper before opening the answer. No hints about which tools to use.

> [!question] Pitch A  
> "Our light-sensitive coating needs half the exposure dose, so our 2 nm-class fab's output doubles with no loss of quality."
>
> Today each wafer takes 36 s on the exposure tool: 24 s exposing and 12 s loading and moving. It is the slowest step; the next slowest handles 150 wafers per hour. Dies are 1 cm², with $D = 0.10$/cm². The only evidence is a lab demo. An engineer warns that using fewer photons could raise $D$ to 0.30.
>
> Give your triage, binding limit and four-part verdict.

> [!check]- Answer & Why  
> **Money claim:** twice as many *good* chips. **Relevant limits:** tool time, line bottleneck and random defects. The node label changes none of the arithmetic.
>
> **Speed:** exposure time halves, but loading doesn't: $12 + 12 = 24$ s, or **150 wafers per hour**. That is 1.5×, so "doubles" fails even with perfect quality.
>
> **Quality:** at $D = 0.30$, good output compares as follows:
>
> $$
> \frac{150 \times e^{-0.3}}{100 \times e^{-0.1}} \approx \frac{111}{90} \approx 1.23
> $$
>
> The gain vanishes near $D = 0.50$/cm².
>
> **Verdict:** **Stage, medium confidence.** Reject "doubles" with high confidence. A smaller gain may exist, but it rests on a lab demo. Move toward **Invest** if trial production shows $D$ near 0.10 and the full speed gain, and the coating's cost still allows payback. Move to **Decline** if $D$ approaches 0.50, or a smaller gain can't repay the cost.

> [!question] Pitch B  
> "Our lights-out assembly cell costs $4.0M and saves $1.6M a year in labor, for a 2.5-year payback. Its digital twin, tuned on today's product, guarantees quality."
>
> Upkeep and engineering support would cost $0.5M a year. A redesign, considered likely, would require $1.0M of retooling in year 4. A robots-plus-people cell costs $1.5M, nets $0.6M a year and needs no retooling.
>
> Compare over 5 years at a 10% discount rate. Five yearly $1 payments are worth $3.79 today; $1 paid in year 4 is worth $0.68 today. Give your verdict.

> [!check]- Answer & Why  
> **Money claim:** net savings large and durable enough to repay $4.0M. **Binding limit:** the economics, with a likely product change that also takes the twin outside its tested range.
>
> Net savings are $1.6 - 0.5 = 1.1$ million a year, so payback is about **3.6 years**, not 2.5.
>
| Option | NPV |
| --- | --- |
| Lights-out, no redesign | $1.1 \times 3.79 - 4.0 \approx +0.17$ million |
| Lights-out, with redesign | $0.17 - 0.68 \approx -0.51$ million |
| Robots plus people | $0.6 \times 3.79 - 1.5 \approx +0.77$ million |
>
> **Verdict:** **Decline lights-out and stage the mixed cell, medium confidence.** The mixed cell wins with or without the redesign, but the cost and savings figures are unverified. Lights-out would need net savings of about **$1.26M a year without a redesign, or $1.44M with one**, to match it.
>
> "Guarantees quality" is unsupported: ask for tests on products and fault conditions the twin was not tuned on. Fund the mixed cell's first step on measured exception rates and uptime.

> [!question] Explain your method  
> Why should your first detailed calculation differ between Pitch A and Pitch B? What goes wrong if you begin both with a payback calculation using the pitch's numbers?

> [!check]- Answer & Why  
> Each promise depends on a different causal chain. A depends on **dose → tool time → line rate → good chips**. B depends on **net savings → cash over time → NPV**, with redesign risk attached.
>
> So money *is* the right first calculation for B, where the inputs can be corrected directly. In A, a payback built on "double output" carries a physical error into every later number. You must find the achievable good output before pricing it.
>
> A strong answer explains the order from the claim itself, not from habit.

---

### Retention Anchors

**Core primitives**

- **Claim triage:** money claim → relevant limits → rough headroom → tightest limit → recheck.
- **Verdict with stated confidence:** call, confidence, binding reason, what would change it.

**Causal edges**

- Larger die → more chance of a killer defect → lower yield → higher cost per good die.
- Chiplets → better die yield, but more assembly steps and dependence on packaging supply.
- More averaging → less random noise, but more lag; bias stays.
- Speeding one step → line gains only until another step binds.
- More automation → possible labor savings, but changeovers, exceptions and retooling may outweigh them.
- Live data → better-tuned model, not proof that its physics is complete.

**Boundary conditions**

- $Y = e^{-AD}$ assumes a simple pattern of random defects. Clustered or design-related defects can make it wrong.
- Headroom screens are rough. Recheck after every fix, because the binding limit can move.
- A flip point holds only while your other assumptions hold. Test linked inputs together.
- A limit you cannot estimate is not a limit that passes. Ask for the evidence, and lower your confidence if it could reverse the call.

**Take this with you:** when the next pitch arrives, ask what has to be true for the money to appear, what would stop it first, and what evidence would change your mind.

## Chapter 8 Synthesis: Capital Bets: ROI, Fab Theses and Unaided Verdicts

*[Unverified] All companies and figures in the problems are invented for practice. [Inference] The links drawn between units are a synthesis of the completed anchors.*

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    P["Pitch: a money claim"] --> C["Dependency chain: printing, yield, packaging, sales"]
    A["Control and automation"] -->|"change yield, uptime, cost"| C
    DEM["Demand"] --> L["Tightest limit sets units sold"]
    C --> L
    L --> U["Utilization: wafers run vs capacity"]
    K["Capital spent up front"] --> DEP["Depreciation: a book charge"]
    DEP --> W["Cost per good die"]
    U --> W
    C -->|"yield"| W
    L --> CF["Yearly net cash flows"]
    W -.->|"informs margin; leave depreciation out of cash flow"| CF
    K -->|"cash when spent"| NPV["NPV at rate r"]
    CF --> PB["Payback: how soon"]
    CF --> NPV
    NPV --> S["Vary, rank, flip, link, name"]
    PB -->|"check beyond it"| S
    S --> V["Verdict: invest, stage or decline, with confidence and conditions"]
    V -.->|"new evidence"| P
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when | Use B when | Failure if you mix them up |
| --- | --- | --- | --- |
| **A:** Payback / **B:** NPV | You ask how soon the money returns | You ask whether it beats the alternative at rate $r$ | A fast payback hides a short life or a negative NPV |
| **A:** Depreciation / **B:** Capital spend | Working out book cost per wafer | Building cash flows for NPV | Charging the same machine twice |
| **A:** Utilization / **B:** Yield | Asking how many wafers share the fixed bill | Asking how many dies on a wafer are good | Fixing defects when the real problem is an empty line |
| **A:** Cost per wafer / **B:** Cost per good die | Comparing what it costs to run a line | Comparing what each sellable chip costs | A cheap wafer with poor yield looks like a bargain |
| **A:** Flip point / **B:** Linked scenario | Testing how far one input can move | Two or more inputs share a cause | Each risk passes alone, but together they sink the case |
| **A:** Random noise / **B:** Bias | Readings scatter around a value: averaging helps | Readings are shifted one way: recalibrate | Averaging a biased sensor and trusting the result |
| **A:** Binding limit / **B:** Non-binding limit | Improving it can raise sales | Improving it adds no sales now | Paying for capacity that sits idle |
| **A:** Stage / **B:** Decline | A first payment can answer the open question | The case fails and no affordable test could rescue it | "Staging" that only delays a bad bet |

### Interleaved Practice Set

> [!question] Problem 1: Two inspection stations  
> Both cost $300,000 today. Station A nets $150,000 a year after running costs for **2 years**, then is obsolete. Station B nets $100,000 a year for **5 years**. The rate is 10%. A manager picks A because it pays back first. Do you agree?

> [!check]- Answer & Why  
> **No. Choose B.**
>
> - Payback: A takes 2 years, B takes 3 years.
> - NPV of A: $-300 + 150/1.1 + 150/1.1^2 \approx -39.7$ thousand dollars.
> - NPV of B: $-300 + 100 \times 3.791 \approx +79.1$ thousand dollars.
>
> A returns the $300,000 and nothing more, so it earns none of the required 10%. B is slower to pay back but keeps earning afterward.

> [!question] Problem 2: The half-empty line  
> A line has a yearly fixed bill of $60 million (including depreciation), capacity of 40,000 wafers a year, per-wafer cost of $1,000 and 500 die sites per wafer. The plan assumed 80% utilization and 90% yield. Actual results are 50% and 80%.
>
> 1. Find planned and actual cost per good die.
> 2. You can restore only one: yield or utilization. Which lowers cost more?
> 3. A colleague subtracts depreciation from the NPV cash flows as well as the purchase price. What is wrong?

> [!check]- Answer & Why
>
| Case | Wafers run | Cost per wafer | Good dies | Cost per good die |
| --- | --- | --- | --- | --- |
| Plan | 32,000 | $2,875 | 450 | $6.39 |
| Actual | 20,000 | $4,000 | 400 | $10.00 |
| Restore yield only | 20,000 | $4,000 | 450 | $8.89 |
| Restore utilization only | 32,000 | $2,875 | 400 | $7.19 |
>
> **Restoring utilization helps more**, provided customers will actually buy the extra chips. Otherwise you are only building stock.
>
> The colleague counts the capital twice. In NPV, count it when it is spent. Depreciation is not a second cash payment (tax effects are left out).

> [!question] Problem 3: Two small risks  
> A project costs $10 million today and runs 5 years at 10\% (the five-year discount factors add to 3.791). It sells 200,000 units a year at a $20 margin each, with $1 million of yearly fixed running cost.
>
> 1. Find the base NPV and the unit volume where it crosses zero.
> 2. A rival may add capacity, cutting your volume to 190,000 **and** your margin to $19. Test each change alone, then both.

> [!check]- Answer & Why  
> **Base:** net cash is $3 million a year, so NPV $= 3 \times 3.791 - 10 \approx +1.37$ million dollars.
>
> **Flip point:** about **181,900 units**, only 9% below the base.
>
| Scenario | NPV (million dollars) |
| --- | --- |
| Volume 190,000 only | +0.61 |
| Margin $19 only | +0.61 |
| Both together | **-0.11** |
>
> Each test passes alone, but the linked case fails. The rival is the causal reason to move both together. Rerun the model for this: adding the two separate swings gives about -0.14, which is not the correct result.

> [!question] Problem 4: The uptime upgrade  
> Packaging has two stations in series with no buffer, each rated at 1,000 units a week. Their uptimes are 90% and 80%. Fab supply is 1,000 a week and demand is 800. A controller would raise the 80% to 95%. It costs $500,000, plus $40,000 a year to run. Margin is $50 a unit over 50 weeks. Find the payback.

> [!check]- Answer & Why
>
> - Packaging now: $1000 \times 0.90 \times 0.80 = 720$ a week.
> - Packaging after: $1000 \times 0.90 \times 0.95 = 855$ a week.
> - Sales are limited by demand, so they rise from 720 to **800**, not 855.
> - Net yearly gain: $80 \times 50 \times 50 - 40{,}000 = 160{,}000$ dollars.
> - Payback: $500{,}000 / 160{,}000 \approx$ **3.1 years**.
>
> Counting all 135 extra units of capacity would suggest about 1.7 years. After the upgrade, demand is the binding limit. You still need the equipment's useful life and a discount rate before saying yes.

### Novel Transfer Challenge

> [!question] The light-sensor pitch  
> A maker of optical sensor chips asks for **$6 million today** for automated machines that attach glass fibers to chips. Attachment capacity would rise from 10,000 to 30,000 units a month.
>
> - Wafer supply: 100 wafers a month, 400 die sites each, die area 0.5 cm², claimed defect density 0.4 per cm². Assume $Y = e^{-AD}$.
> - Demand: 15,000 a month signed, 30,000 forecast.
> - Margin $15 a unit. Extra running cost $300,000 a year.
> - Life 4 years at 12% (discount factors add to 3.037). Ignore ramp time, tax, resale value and losses during attachment.
> - Alternative: a small module for $2 million, plus $100,000 a year, adding 6,000 units a month of capacity.
>
> Give your verdict, confidence, binding reason and what would change it.

> [!check]- Answer & Why  
> **1. Find the tightest limit.** Yield is $e^{-0.2} \approx 0.82$, giving about 32,750 good dies a month. Fiber attachment (10,000) binds today.
>
> **2. Value the large purchase.**
>
| Demand case | Extra units a month | NPV (million dollars) |
| --- | --- | --- |
| Signed: 15,000 | 5,000 | **-4.18** |
| Forecast: 30,000 | 20,000 | **+4.02** |
>
> The case rests on unsigned demand. It crosses zero at about **22,600 units a month** of sales.
>
> **3. Test the yield claim.** If defect density is 1.2 rather than 0.4, good dies fall to about 21,950. Even with full forecast demand, NPV becomes about -0.38 million. The flip point is about 1.14 defects per cm².
>
> **4. Value the small module.** On signed demand alone, sales rise by 5,000 a month. Net cash is $800,000 a year and NPV is about **+0.43 million**.
>
> **Verdict: stage.** Buy the small module and decline the large purchase for now.
>
> - **Confidence:** moderate. The first step is positive on signed orders, but its margin of safety is small.
> - **Binding reason:** the large purchase needs demand that is not yet signed.
> - **Before stage two:** require signed orders comfortably above 22,600 a month and measured defect density from production wafers well under 1.1. Then rerun the NPV with the new price, timing and capacity, because these gate numbers come from the all-at-once case.
> - **What would change the call:** signed demand near the forecast, with verified yield, would support expansion. Losing part of the signed 15,000 could turn even the small module negative.
>
> The module can help test production performance, but it cannot create demand. That evidence has to come from customers.

