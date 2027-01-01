# Materials, Manufacturing & Industrial Safety

## Syllabus

### Foundations: Loads, Curves, Energy, Atoms and Hazards
- Why a Stiletto Dents the Floor: Load Shared over Area
- Double It, Square It, Root It
- Reading a Curve Without Calculus
- Work and Stored Energy: What a Stretched Spring Holds
- Atoms on Springs: Bonds, Heat and States of Matter
- What Is Stored and What Lets It Out

### Bend or Snap: What a Material Limit Is
- Broken Below the Limit: A Split Tanker, a Jetliner and a Paperclip
- Pulling a Bar: Stress, Strain and Stiffness
- The Point of No Return: Yield, Strength and Ductility
- Strong Is Not Tough
- Why a Spoon Bends and a Mug Shatters
- Tuning a Metal: Alloying, Working and Heat Treatment
- Snapping Clips and Layered Fibers: Polymers and Composites

### Without Warning: Cracks and Brittle Fracture
- Reading the Break: Ductile Tear or Brittle Snap?
- Why Cracks Start at Corners and Holes
- The Critical Crack: Energy Bookkeeping and Fracture Toughness
- Cold Steel and Welded Hulls: The Wartime Ship Fractures

### Slow Killers: Fatigue, Creep and Corrosion
- The Comet's Hidden Clock: Fatigue
- Counting Cycles: Fatigue Life and Inspection Intervals
- Slow Flow Under Load: Creep
- Metal Going Back to Ore: Corrosion
- Stress Plus Environment: Corrosion Cracking and Hydrogen
- Failure Detective: Diagnose an Unseen Break

### Carve, Pour or Stack: Process–Volume Economics
- One Bracket, Three Routes
- Pay Once or Pay Every Time: Unit Cost
- The Crossover Volume: When a Mold Pays for Itself
- Why 3D Printing Does Not Scale Like Injection Molding
- The Costs the Quote Leaves Out

### What Making Leaves Behind: Defects, Grain and Joints
- Freezing Metal: Why Castings Hide Voids
- Squeezed or Cut: Forging, Machining and Surface History
- Weak Between Layers: Printed Parts Under Load
- Welds and Joints: The Zone Beside the Seam
- Finding Flaws Before They Find You

### No Two Parts Alike: Tolerances, Fits and Capability
- Why the Lid Will Not Close: Variation and Tolerance
- Shaft Meets Hole: Fits and Thermal Growth
- Stack-Up: Small Errors Along a Chain
- Can the Process Hold It? Spread and Centering
- The Price of Precision
- Process Verdicts: Screen, Cost, Then Stress-Test

### Holes in the Cheese: How Process Disasters Happen
- Bhopal: The Night the Safeguards Were Down
- Swiss Cheese: Active Errors and Latent Holes
- Piper Alpha: The Valve No One on Shift Knew Was Gone
- Flixborough: The Temporary Pipe
- Texas City: Good Injury Numbers, Deadly Process

### Judging Barriers: From Checklists to Real Protection
- Which Safeguard Is Stronger?
- Independent or Illusory? Shared Causes and Dormant Failures
- The Bow-Tie: Before and After Loss of Control
- Why Ticked Boxes Do Not Stop a Blast
- Challenger and the Cold Seal: Drifting into Danger
- Audit an Unseen Accident Report
- Capstone: One Case, Every Lens

---

# Foundations: Loads, Curves, Energy, Atoms and Hazards

## Why a Stiletto Dents the Floor: Load Shared over Area

## Why a Stiletto Dents the Floor: Load Shared over Area

### Advance Organizer

**Where you are:** this is the first foundation for judging why parts, floors and structures get damaged.

**What you need:** basic arithmetic and the ability to rearrange an equation such as $p = F/A$ to find $A$.

**Problem solved:** a small person in thin heels can leave dents that a much heavier person in flat shoes does not. By the end, you can put a number on that difference and use the same number for a machine foot, a post or a crane.

> [!question] Entry Prediction  
> A 60 kg person has all their weight on one narrow heel. An elephant of 4,000 kg stands evenly on four broad feet.
>
> Which pushes harder on each small patch of floor underneath: the heel or one elephant foot? Commit to an answer and a reason before opening.

> [!check]- Answer & Why  
> **The heel, by a wide margin.** Using round numbers, each square millimetre under the heel receives about 60 times the push that one under the elephant's foot does.
>
> The elephant pushes much harder *in total*, but its push is shared among far more square millimetres. The calculation is below.

### Concrete-to-Abstract Model

#### Step 1: The push (force)

A **force** is a push or a pull. It is measured in **newtons (N)**. One newton is roughly the push of a 100 g apple resting in your hand.

A **load** is a force that something has to carry. A **support** is whatever carries it: a heel, a floor, a table leg.

Bathroom scales read **mass** (the amount of stuff) in kilograms. On Earth, each kilogram presses down with about 9.81 N, which we round to 10 N. So a 60 kg person presses down with about 600 N.

#### Step 2: The patch that carries it (area)

Imagine slicing a post straight across, at right angles to the push, like cutting a slice of bread. The size of that cut face is the **cross-sectional area**. We measure it in square millimetres (mm²).

For a rectangle, area = width × depth. A heel tip 10 mm wide and 10 mm deep has an area of 100 mm².

Where a heel meets the floor, the face that matters to the floor is the **touching face**. For a straight heel with a flat tip, it is the same size as a slice through the tip.

#### Step 3: Share the push over the patch

**Load per area** is the number of newtons carried by each square millimetre:

$$
\text{load per area} = \frac{\text{force (N)}}{\text{area (mm}^2)}
$$

One N/mm² is called one **megapascal (MPa)**. They are two names for the same amount.

The picture shows the same 40 N push on two touching faces. Each small box is 1 mm².

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 260" width="100%" role="img" aria-label="Same 40 newton push shared over 4 and over 16 square millimetres (svg_diagram)">  
<title>Same push, different areas (svg_diagram)</title>  
<g fill="currentColor" font-family="sans-serif" font-size="13" text-anchor="middle">  
<text x="120" y="20">Narrow face: 4 mm²</text>  
<text x="390" y="20">Broad face: 16 mm²</text>  
<text x="156" y="62">40 N</text>  
<text x="426" y="62">40 N</text>  
<text x="120" y="248">10 N per box = 10 MPa</text>  
<text x="390" y="248">2.5 N per box = 2.5 MPa</text>  
</g>  
<g stroke="currentColor" stroke-width="3" fill="currentColor">  
<line x1="120" y1="35" x2="120" y2="80" /><polygon points="112,78 128,78 120,93" />  
<line x1="390" y1="35" x2="390" y2="80" /><polygon points="382,78 398,78 390,93" />  
</g>  
<g stroke="currentColor" stroke-width="1" fill="`#e8833a`" fill-opacity="0.65">  
<rect x="90" y="100" width="30" height="30" /><rect x="120" y="100" width="30" height="30" />  
<rect x="90" y="130" width="30" height="30" /><rect x="120" y="130" width="30" height="30" />  
</g>  
<g stroke="currentColor" stroke-width="1" fill="`#3a8fe8`" fill-opacity="0.35">  
<rect x="330" y="100" width="30" height="30" /><rect x="360" y="100" width="30" height="30" /><rect x="390" y="100" width="30" height="30" /><rect x="420" y="100" width="30" height="30" />  
<rect x="330" y="130" width="30" height="30" /><rect x="360" y="130" width="30" height="30" /><rect x="390" y="130" width="30" height="30" /><rect x="420" y="130" width="30" height="30" />  
<rect x="330" y="160" width="30" height="30" /><rect x="360" y="160" width="30" height="30" /><rect x="390" y="160" width="30" height="30" /><rect x="420" y="160" width="30" height="30" />  
<rect x="330" y="190" width="30" height="30" /><rect x="360" y="190" width="30" height="30" /><rect x="390" y="190" width="30" height="30" /><rect x="420" y="190" width="30" height="30" />  
</g>  
<g fill="currentColor" font-family="sans-serif" font-size="11" text-anchor="middle">  
<text x="105" y="119">10 N</text><text x="135" y="119">10 N</text><text x="105" y="149">10 N</text><text x="135" y="149">10 N</text>  
<text x="345" y="119">2.5 N</text><text x="375" y="119">2.5 N</text><text x="405" y="119">2.5 N</text><text x="435" y="119">2.5 N</text>  
<text x="345" y="149">2.5 N</text><text x="375" y="149">2.5 N</text><text x="405" y="149">2.5 N</text><text x="435" y="149">2.5 N</text>  
<text x="345" y="179">2.5 N</text><text x="375" y="179">2.5 N</text><text x="405" y="179">2.5 N</text><text x="435" y="179">2.5 N</text>  
<text x="345" y="209">2.5 N</text><text x="375" y="209">2.5 N</text><text x="405" y="209">2.5 N</text><text x="435" y="209">2.5 N</text>  
</g>  
</svg>

#### Back to the floor

These are round, illustrative sizes.

| Support | Force it carries | Touching area | Load per area |
| --- | --- | --- | --- |
| Narrow heel, 60 kg person | 600 N | 100 mm² | **6 MPa** |
| Flat shoe heel, same person | 600 N | 3,000 mm² | **0.2 MPa** |
| One elephant foot (a quarter of 4,000 kg) | 10,000 N | 100,000 mm² | **0.1 MPa** |

A **dent** is a hollow that stays after the load is removed. It forms when the load per area is more than the floor material can take. For example, a floor that could take 4 MPa (a made-up value) would dent under the narrow heel and not under the other two.

#### The pattern to keep

```mermaid
flowchart TD
    M["Mass resting on the support (kg)"] -->|"times about 10 N per kg"| F["Force (N)"]
    D["Width and depth of the loaded face (mm)"] -->|"multiply"| A["Area (mm²)"]
    F --> S["Force ÷ area = load per area (MPa)"]
    A --> S
    S --> C["Compare the two supports"]
    C --> W["Higher MPa means worked harder"]
```

**Worked harder** means that each square millimetre is carrying more newtons.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: which post is worked harder?

Post A is a square 20 mm × 20 mm and carries 2,000 N. Post B is a rectangle 50 mm × 40 mm and carries 6,000 N. Each load presses straight down and is spread evenly.

| Step | Post A | Post B | Why this step |
| --- | --- | --- | --- |
| 1. Force | 2,000 N | 6,000 N | This is the total push each post must carry. |
| 2. Area | 20 × 20 = 400 mm² | 50 × 40 = 2,000 mm² | The push is shared across the whole cut face, so we need its full size. |
| 3. Divide | 2,000 ÷ 400 = **5 MPa** | 6,000 ÷ 2,000 = **3 MPa** | This gives the share carried by each 1 mm². |
| 4. Compare | **Worked harder** | Worked less hard | Both are now measured on the same basis: one square millimetre. |

Post B carries three times the force, yet Post A is worked harder.

#### Faded practice

> [!question] Complete the missing steps  
> Post C is 30 mm × 30 mm and carries 4,500 N. Post D is 2.5 cm × 1.2 cm and carries 1,500 N.
>
> - Area of C = 30 × 30 = 900 mm²
> - Load per area of C = ______ MPa
> - Area of D in mm² = ______ (1 cm = 10 mm, so convert each side first)
> - Load per area of D = ______ MPa
> - Worked harder: ______

> [!check]- Answer & Why
>
> - **C:** 4,500 ÷ 900 = **5 MPa**.
> - **D's area:** 25 mm × 12 mm = **300 mm²**. Converting first matters because MPa means newtons per square *millimetre*.
> - **D:** 1,500 ÷ 300 = **5 MPa**.
> - **Neither is worked harder.** C carries a much bigger force, but it also has enough extra area that each square millimetre receives the same 5 N.

#### Misconception repair: "A bigger force always means harsher loading"

This is **false**, because force tells you the total push and leaves out how widely it is shared. The elephant foot carries 10,000 N at 0.1 MPa, while the narrow heel carries only 600 N at 6 MPa.

The idea does hold in one case: **if two supports have the same area**, the one with the bigger force has the higher load per area. When areas differ, calculate both.

A smaller area does not settle the question by itself either. A very small support carrying a tiny force can have a low MPa. You need both numbers.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A coworker says: "Storage rack X is heavier than rack Y, so X's feet are harder on the floor."
>
> Explain in two or three sentences why this does not follow, and name what you would measure.

> [!check]- Answer & Why  
> The floor under each foot responds to the newtons on each square millimetre, so total weight is only half of the information. Heavier rack X could have feet broad enough to give a lower MPa than rack Y.
>
> Find the **force on each foot** and the **touching area of each foot**, then divide. Do not assume the feet share the rack's weight equally if it is loaded more on one side.

> [!question] 2. Apply it to a crane  
> A mobile crane steadies itself on extending legs, each ending in a metal foot. One foot pushes down with 90,000 N. The foot is 300 mm × 200 mm. A rigid mat (a "pad") measuring 600 mm × 500 mm can be placed under it.
>
> For this exercise only, the ground can take 0.5 MPa. Assume the force spreads evenly over whichever face touches the ground.
>
> a) Find the MPa on the ground without the pad and with it.  
> b) What is the smallest touching area that stays within 0.5 MPa?  
> c) Which is worked harder: the ground under the pad, or a floor under the 600 N narrow heel?

> [!check]- Answer & Why  
> **a)** Without the pad: area = 300 × 200 = 60,000 mm², so 90,000 ÷ 60,000 = **1.5 MPa**, which is over the limit. With the pad: area = 600 × 500 = 300,000 mm², so 90,000 ÷ 300,000 = **0.3 MPa**, which is within it. The pad leaves the force unchanged and shares it over more ground.
>
> **b)** Start with $\text{limit} = \text{force} / \text{area}$ and rearrange: $\text{area} = 90{,}000 / 0.5 = 180{,}000 \text{ mm}^2$.
>
> **c)** The floor under the **heel**, at 6 MPa against 0.3 MPa. The crane foot's force is 150 times larger, but its pad area is 3,000 times larger.
>
> **Limit of this answer:** a pad that bends would push mostly near its middle, so its full area could not be counted. Real ground limits have to come from an assessment of the site.

### Retention Anchors

**Core primitives**

- **Force (N):** a push or a pull. A mass of 1 kg weighs about 10 N on Earth.
- **Cross-sectional area (mm²):** the size of the face cut across the direction of the push.
- **Load per area (MPa):** force ÷ area, where 1 MPa = 1 N/mm². Engineers often call this **stress**.

**Causal links**

- The same force on a smaller area puts more newtons on each square millimetre.
- A higher MPa means the support, or the surface under it, is worked harder.
- Damage depends on that MPa **and** on what the material can take.

**Boundary conditions**

- Force ÷ area gives an **average**. Tilted, bent or uneven contact can make some spots carry much more.
- Use the area that actually touches or carries the load, which can be smaller than the object's outline.
- The same MPa can be harmless to one material and damaging to another.

## Double It, Square It, Root It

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

## Reading a Curve Without Calculus

## Reading a Curve Without Calculus

### Advance Organizer

**Goal:** take a graph you have never seen and answer three questions with basic arithmetic.

| Question | Move | Typical place you meet it |
| --- | --- | --- |
| How fast is it changing? | **Slope** | A tank level in an accident report |
| How much has piled up in total? | **Area** under the line | A pumping record, a part pulled until it snaps |
| What value sits at this spot? | **Powers-of-ten axis** | Cost against number of parts, bends survived before cracking |

**Refresher (Double It, Square It, Root It):** when one quantity is multiplied by some factor, a linked quantity may be multiplied by that factor, by its square, or by its square root.

**When this applies:** whenever one quantity is drawn against another. The **horizontal axis** is the ruler along the bottom, and the **vertical axis** is the ruler up the side.

> [!question] Entry Prediction  
> Two parts are pulled until they break. "Stretch" means how much longer the part has become. A kilonewton (kN) is 1,000 newtons.
>
> - **Part G**, a glass-like rod: the force climbs in a straight line to 6 kN at 2 mm of stretch, then the rod snaps.
> - **Part M**, a metal strip: the force climbs to 4 kN at 2 mm, then to 5 kN at 4 mm, stays at 5 kN, and the strip breaks at 8 mm.
>
> 1. Which part has more area under its line?
> 2. An axis is marked 1, 10, 100, 1,000 at equal spacing. What value is exactly midway between 100 and 1,000?

> [!check]- Answer & Why
>
> 1. **Part M**, by a wide margin (33 against 6, worked out below), even though Part G reaches the higher force. The peak records one instant. The area takes in the whole journey.
> 2. **About 316**, not 550. On this axis each equal step *multiplies*, so half a step is a multiplier that, used twice, gives 10.

### Conceptual Why + Worked Example

Before any move, read both axis titles, their units, and how the tick marks are numbered. A shape means nothing until you know what it is drawn against.

#### Move 1: Slope is rise over run

$$
\text{slope}=\frac{\text{rise}}{\text{run}}=\frac{\text{change in the vertical quantity}}{\text{change in the horizontal quantity}}
$$

**Why it works:** dividing shares the total change equally over each unit along the bottom. That gives a **rate**: how much per one.

**Worked example.** A fuel tank overflows at a height of 12 m. The level is 4 m at 1:00 and 7 m at 3:00.

| Step | Calculation | Why |
| --- | --- | --- |
| Rise | $7-4=3$ m | Only the *change* tells you about speed |
| Run | $3-1=2$ h | The time that change took |
| Slope | $3/2=1.5$ m per hour | Level gained in each hour |
| Room left | $12-7=5$ m | Distance still to go |
| Time left | $5/1.5\approx 3.3$ h, so about 6:20 | Valid only if the rate stays the same |

A checklist line reading "3:00, level below 12 m ✓" is true, but it records one height. It cannot show that the tank will overflow in just over three hours, and ticking it stops no pump.

A slope can also expose a broken instrument. In the 2005 Buncefield fuel depot disaster in England, a tank's level gauge stuck, so its reading stayed flat while fuel was still being pumped in. A separate high-level cut-off switch also failed. The tank overflowed, leading to a major explosion and fire. Safeguards are like slices of Swiss cheese, each with holes, and here the holes lined up.

The shape of a line shows how the slope behaves, which links back to your scaling rules:

| Relationship | Line shape on ordinary axes | Slope as you move right |
| --- | --- | --- |
| Proportional | Straight, starting at zero | Stays the same |
| Square-law | Bends upward | Grows |
| Square-root | Rises, then levels off | Shrinks |

#### Move 2: Area is found by counting squares

**Why it works:** at a steady 300 litres per minute for 40 minutes, you pump $300\times40=12{,}000$ L. On a graph, that is height times width, which is the area of a rectangle. When the rate changes, grid squares cut the shape into small "rate × time" pieces that you can add.

**Worked example.** A pump speeds up, runs steadily, then slows to a stop.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 380 215" width="100%" style="max-width:480px" role="img" aria-label="Flow rate against time, shaded area under a ramp up, steady section and ramp down">  
<title>Counting squares under a pumping record (svg_diagram)</title>  
<polygon points="60,160 140,40 300,40 340,160" fill="`#4a90d9`" fill-opacity="0.3" stroke="`#4a90d9`" stroke-width="3" />  
<path d="M60 40V160 M100 40V160 M140 40V160 M180 40V160 M220 40V160 M260 40V160 M300 40V160 M340 40V160 M60 40H340 M60 80H340 M60 120H340 M60 160H340" stroke="currentColor" stroke-opacity="0.3" fill="none" />  
<g fill="currentColor" font-size="11" font-family="sans-serif">  
<text x="10" y="22">Flow rate (L per minute)</text>  
<text x="52" y="164" text-anchor="end">0</text><text x="52" y="124" text-anchor="end">100</text><text x="52" y="84" text-anchor="end">200</text><text x="52" y="44" text-anchor="end">300</text>  
<g text-anchor="middle"><text x="60" y="176">0</text><text x="100" y="176">10</text><text x="140" y="176">20</text><text x="180" y="176">30</text><text x="220" y="176">40</text><text x="260" y="176">50</text><text x="300" y="176">60</text><text x="340" y="176">70</text>  
<text x="200" y="200">Time (minutes)</text></g>  
</g>  
</svg>

1. **Value one square first**, because a count means nothing without it: $10\text{ min}\times100\text{ L/min}=1{,}000$ L.
2. **Count the pieces.** A sloped section here is a triangle, which is half of its surrounding rectangle.

| Section | Squares |
| --- | --- |
| Speeding up (2 wide, 3 tall, halved) | 3 |
| Steady (4 wide, 3 tall) | 12 |
| Slowing (1 wide, 3 tall, halved) | 1.5 |
| **Total** | **16.5** |

3. **Convert:** $16.5\times1{,}000=16{,}500$ L. If the tank had only 15,000 L of free space, 1,500 L spilled.

For wiggly lines, count a part-square as 1 if it is at least half filled and as 0 otherwise. The result is an estimate.

#### The peak is not the whole story

Now apply both moves to the two parts from your prediction.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 420 270" width="100%" style="max-width:520px" role="img" aria-label="Force against stretch: Part G peaks higher and breaks early, Part M peaks lower and covers a far larger area">  
<title>Higher peak, smaller area (svg_diagram)</title>  
<polygon points="50,220 130,100 210,70 370,70 370,220" fill="`#4a90d9`" fill-opacity="0.2" />  
<polygon points="50,220 130,40 130,220" fill="`#e07b39`" fill-opacity="0.45" />  
<path d="M50 40V220 M90 40V220 M130 40V220 M170 40V220 M210 40V220 M250 40V220 M290 40V220 M330 40V220 M370 40V220 M50 40H370 M50 70H370 M50 100H370 M50 130H370 M50 160H370 M50 190H370 M50 220H370" stroke="currentColor" stroke-opacity="0.25" fill="none" />  
<polyline points="50,220 130,40" fill="none" stroke="`#e07b39`" stroke-width="3" />  
<polyline points="50,220 130,100 210,70 370,70" fill="none" stroke="`#4a90d9`" stroke-width="3" stroke-dasharray="8 4" />  
<g fill="currentColor" font-size="12" font-family="sans-serif">  
<text x="10" y="22">Force (kN)</text>  
<text x="138" y="36">G snaps ×</text><text x="362" y="62" text-anchor="end">M breaks ×</text>  
<g text-anchor="end"><text x="42" y="224">0</text><text x="42" y="194">1</text><text x="42" y="164">2</text><text x="42" y="134">3</text><text x="42" y="104">4</text><text x="42" y="74">5</text><text x="42" y="44">6</text></g>  
<g text-anchor="middle"><text x="50" y="237">0</text><text x="90" y="237">1</text><text x="130" y="237">2</text><text x="170" y="237">3</text><text x="210" y="237">4</text><text x="250" y="237">5</text><text x="290" y="237">6</text><text x="330" y="237">7</text><text x="370" y="237">8</text><text x="210" y="260">Stretch (mm)</text></g>  
</g>  
</svg>

One square is $1\text{ mm}\times1\text{ kN}=1$ kN·mm.

| Reading | Part G (solid) | Part M (dashed) |
| --- | --- | --- |
| Highest force | 6 kN | 5 kN |
| First slope | $6/2=3$ kN per mm | $4/2=2$ kN per mm |
| Area | $\tfrac12\times2\times6=6$ | $4+9+20=33$ |

For Part M, the three pieces are a triangle $(\tfrac12\times2\times4=4)$, a sloped-top strip with average height 4.5 $(4.5\times2=9)$, and a rectangle $(4\times5=20)$.

Part G wins on peak and first slope. Part M has 5.5 times the area. So "stronger" (withstands more force) does **not** automatically mean "tougher" (loosely, harder to break apart). The next unit explains what this area measures.

#### Move 3: On a powers-of-ten axis, equal steps multiply

**Why use one:** part quantities may run from 1 to 10,000. On an ordinary axis 10,000 mm long, the values 1, 10 and 100 would all be crammed into the first 100 mm. A powers-of-ten axis gives each jump of ×10 the same space.

Halfway between two ticks means multiplying the lower one by $\sqrt{10}\approx3.16$, because $3.16\times3.16\approx10$. This is your square root at work.

| Fraction of the way to the next tick | Multiply the lower tick by about |
| --- | --- |
| 0.3 | 2 |
| 0.5 | 3.16 |
| 0.7 | 5 |
| 1 | 10 |

**Worked example.** Compare two ways of making a plastic clip, using illustrative prices:

- **3D printing** (building each part up layer by layer): $20 per part.
- **Injection moulding** (squirting melted plastic into a shaped metal mould): $10,000 once for the mould, then $1 per part.

The mould cost is shared among all $N$ parts, so the moulded cost per part is $10{,}000/N+1$.

| Parts made | 1 | 10 | 100 | 1,000 | 10,000 |
| --- | --- | --- | --- | --- | --- |
| Printed, per part ($) | 20 | 20 | 20 | 20 | 20 |
| Moulded, per part ($) | 10,001 | 1,001 | 101 | 11 | 2 |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 420 265" width="100%" style="max-width:520px" role="img" aria-label="Cost per part against number of parts on powers-of-ten axes: printing stays flat, moulding falls and crosses it near 530 parts">  
<title>Cost crossover on powers-of-ten axes (svg_diagram)</title>  
<path d="M60 40V220 M140 40V220 M220 40V220 M300 40V220 M380 40V220 M60 40H380 M60 85H380 M60 130H380 M60 175H380 M60 220H380" stroke="currentColor" stroke-opacity="0.25" fill="none" />  
<polyline points="60,161.5 380,161.5" fill="none" stroke="`#e07b39`" stroke-width="3" />  
<polyline points="60,40 140,85 220,130 260,152 300,173 340,192 380,207" fill="none" stroke="`#4a90d9`" stroke-width="3" stroke-dasharray="8 4" />  
<circle cx="278" cy="161.5" r="5" fill="currentColor" />  
<g fill="currentColor" font-size="12" font-family="sans-serif">  
<text x="10" y="22">Cost per part (dollars)</text>  
<text x="66" y="155">printed (solid)</text><text x="112" y="62">moulded (dashed)</text><text x="284" y="153">about 530</text>  
<g text-anchor="end"><text x="52" y="224">1</text><text x="52" y="179">10</text><text x="52" y="134">100</text><text x="52" y="89">1,000</text><text x="52" y="44">10,000</text></g>  
<g text-anchor="middle"><text x="60" y="237">1</text><text x="140" y="237">10</text><text x="220" y="237">100</text><text x="300" y="237">1,000</text><text x="380" y="237">10,000</text><text x="220" y="258">Number of parts</text></g>  
</g>  
</svg>

1. **Find where the lines cross**, since that is where the cheaper choice swaps. The dot is about 0.7 of the way from 100 to 1,000, so it reads about $100\times5=500$.
2. **Check by algebra**, since reading by eye is rough: $10{,}000/N+1=20$ gives $N=10{,}000/19\approx526$.
3. **Decide:** below about 530 parts, print. Above it, mould.

In this model, 3D printing does **not** get cheaper per part as moulding does. Each printed part needs its own machine time and material, and there is no large mould cost to spread.

### Faded Example

> [!question] Fill the blanks  
> **Part P:** force climbs in a straight line from zero to 4 kN at 1 mm, then in a straight line to 6 kN at 3 mm, stays at 6 kN, and P breaks at 5 mm.  
> **Part Q:** force climbs in a straight line from zero to 8 kN at 2 mm, then Q snaps.
>
> 1. First slope of P (done for you): $4/1=4$ kN per mm.
> 2. First slope of Q: ______
> 3. Area under P: $2+$ ______ $+$ ______ $=$ ______ kN·mm
> 4. Area under Q: ______ kN·mm
> 5. Which has the higher peak, and which the larger area?
> 6. In a separate test, a bracket is bent back and forth until it cracks. (Cracking from repeated loading is called **fatigue**.) Its dot sits halfway between 10,000 and 100,000 on a powers-of-ten axis. It survived about ______ bends.

> [!check]- Answer & Why  
> 2. $8/2=4$ kN per mm. P and Q start out equally steep, so their early behaviour cannot tell them apart.  
> 3. $2+10+12=24$. The middle piece has average height $(4+6)/2=5$ over a width of 2. The last piece is $6\times2$.  
> 4. $\tfrac12\times2\times8=8$. It is a triangle, so halve the rectangle.  
> 5. Q has the higher peak (8 against 6 kN). P has three times the area (24 against 8). Peak and area rank the parts in opposite orders.  
> 6. $10{,}000\times3.16\approx31{,}600$. The ordinary midpoint, 55,000, would overstate the bracket's life by about 74%.

### Boundary Conditions & Failure Modes

| Trap | Why the move breaks | What to do |
| --- | --- | --- |
| Judging slope by how steep it looks | Stretching either axis changes the look | Calculate from the axis numbers |
| Quoting one slope for a curve | The slope differs from place to place | Name the two points. Choose them close together for the rate near one spot |
| Extending a slope into the future | The rate may change | State that you assumed a steady rate |
| Trusting a flat line | It may be true, or the sensor may be stuck | Compare with an independent fact, such as whether the pump is on |
| Counting squares on a powers-of-ten axis | Equal-looking squares hold different amounts | Return to ordinary axes before using area |
| Taking area on any graph | Height × width may have no useful meaning, as with level × time here | Check what one square stands for |
| Area under cost per part | Total cost is cost per part × quantity at *one point*, not the area | Multiply the two readings |
| Looking for zero on a powers-of-ten axis | Going left gives 1, 0.1, 0.01 and never reaches zero | Do not place a zero on it |

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: reading an incident record  
> A tank overflows at 11 m. Its gauge reads 2.0 m at 1:00, 3.5 m at 2:00, and 5.0 m at 3:00, 4:00 and 5:00. The pump ran at the same rate throughout, and no fuel was meant to leave. The 5:00 checklist says "level below 11 m ✓".
>
> (a) Find the slope from 1:00 to 3:00, and from 3:00 to 5:00.  
> (b) What do you conclude, and when could the tank overflow?  
> (c) At another tank with 14,000 L of free space, a pump runs at 200 L per minute for 60 minutes, then slows in a straight line to zero over 30 minutes. Using squares of 10 minutes × 100 L per minute, does it overflow?

> [!check]- Answer & Why  
> (a) $(5-2)/2=1.5$ m per hour, then $0$.  
> (b) A flat level while fuel is entering and none should be leaving is a contradiction. Suspect a stuck gauge or an unplanned outflow, and stop the pump while finding out. If the gauge is stuck, the true level at 5:00 is $5+1.5\times2=8$ m, and overflow comes $3/1.5=2$ hours later, at 7:00. The tick only repeats the faulty reading.  
> (c) The steady part is $6\times2=12$ squares. The slowing part is $\tfrac12\times3\times2=3$ squares. The total is $15\times1{,}000=15{,}000$ L, so **1,000 L overflows**.

> [!question] Transfer: choosing a process  
> A metal bracket can be **machined** (cut from a solid block) for $24 each, or **cast** (poured as liquid metal into a mould) for $6,000 of mould cost plus $4 each. The planned quantity is a dot halfway between 100 and 1,000 on a powers-of-ten axis. A colleague reads it as 550 and predicts a large saving from casting.
>
> (a) What quantity is it really?  
> (b) Which process is cheaper there, and by how much per part?  
> (c) Where is the crossover?

> [!check]- Answer & Why  
> (a) $100\times3.16\approx316$ parts, because half a step multiplies by $\sqrt{10}$.  
> (b) Casting costs $6{,}000/316+4\approx23$ dollars, so it is only about $1 cheaper. At the misread 550 it would seem to cost about $14.90, a saving of about $9. The axis error inflates the case for casting.  
> (c) $6{,}000/N+4=24$ gives $N=300$. The plan sits just above the crossover, so a small drop in orders would reverse the choice.

### Retention Anchors

```mermaid
flowchart TD
    A["Read both axes: quantity, unit, tick pattern"] --> B{"What is being asked?"}
    B -->|"How fast?"| C["Slope: rise over run between two points"]
    B -->|"How much in total?"| D{"Ordinary axes, and does height times width mean something?"}
    D -->|"Yes"| E["Value one square, then count"]
    D -->|"No"| F["Do not use area"]
    B -->|"What value is here?"| G{"Do equal steps add or multiply?"}
    G -->|"Add"| H["Read by equal additions"]
    G -->|"Multiply by ten"| I["Halfway means lower tick times 3.16"]
```

**Decision triggers**

- "How quickly?" or "per hour" points to **slope**.
- "In total" or "altogether" points to **area**.
- Ticks reading 1, 10, 100 point to **multiplying steps**.

**Invariants**

- Slope units are vertical units *per* horizontal unit.
- Area units are vertical units *times* horizontal units.

**Error traps**

- The highest point is one fact. Also check the slope, the area and where the line ends.
- Equal spacing does not always mean equal additions.
- A ticked box records a reading. It does not test the trend or prove that the reading is true.

## Work and Stored Energy: What a Stretched Spring Holds

## Work and Stored Energy: What a Stretched Spring Holds

### Advance Organizer

A tow strap between two vehicles is pulled tight, then snaps. The metal hook on its end flies back hard enough to smash a windscreen. A moment earlier nothing seemed to be happening, so what was driving the hook?

So far you can say **how big** a force is, **how concentrated** it is (load per area, in MPa), and how to read a graph (slope as rise over run, area by counting squares). This unit adds **how much a loaded part is holding that can be let loose**.

That matters when you judge an accident: two parts can carry the same force and be very different hazards.

> [!question] Entry Prediction  
> A spring is pulled 20 cm longer than its relaxed length. A second, identical spring is pulled 40 cm longer. Both would return to their original length if released.
>
> 1. Compared with the first, the second holds how much energy: the same, 2 times, 4 times or 8 times?
> 2. If the second spring snaps, where does that energy go?
>
> Commit to both answers before reading on.

> [!check]- Answer & Why  
> **4 times.** Doubling the stretch doubles the distance you pull *and* doubles the force needed along the way.
>
> **It does not disappear.** It goes into moving the broken pieces, making noise, producing a little warmth and damaging whatever gets hit or bent.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The concrete scene

Hook a spring to a wall and pull. The first few centimetres are easy. The further you go, the more force you need just to hold it there.

Two words for what is happening:

- **Work** is what a force does when it moves something: force multiplied by the distance moved *in the direction of the force*. It is measured in **joules (J)**, where 1 J is 1 newton acting through 1 metre.
- **Energy** is the ability to do work, also measured in joules. The work you put into stretching a spring is held in it as **stored elastic energy**. "Elastic" means the part springs back when you let go.

For a steady force:

$$
W = F \times d
$$

A spring's force is *not* steady, so we cut the pull into small slices.

#### Step 2: The table and the graph

This spring needs an extra 200 N for every extra 0.1 m of stretch. Within each slice, use the average force, which is the halfway value because the force rises evenly.

| Slice of stretch (m) | Average force (N) | Work in this slice (J) | Total stored (J) |
| --- | --- | --- | --- |
| 0 to 0.1 | 100 | 10 | **10** |
| 0.1 to 0.2 | 300 | 30 | **40** |
| 0.2 to 0.3 | 500 | 50 | **90** |
| 0.3 to 0.4 | 700 | 70 | **160** |

Every slice is the same length, but each costs more than the one before.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 340" width="100%" style="max-width:520px" role="img" font-family="sans-serif" font-size="13">  
<title>Force–stretch line with stored-energy triangle (svg_diagram)</title>  
<rect x="0" y="0" width="480" height="340" fill="`#ffffff`" />  
<polygon points="70,280 250,280 250,160" fill="`#9ec5f8`" />  
<polygon points="250,280 430,280 430,40 250,160" fill="`#ffd59a`" />  
<g stroke="`#999999`" stroke-width="0.8" fill="none">  
<path d="M70 220H430 M70 160H430 M70 100H430 M70 40H430" />  
<path d="M160 40V280 M250 40V280 M340 40V280 M430 40V280" />  
</g>  
<path d="M70 40V280H430" stroke="`#222222`" stroke-width="2" fill="none" />  
<line x1="70" y1="280" x2="430" y2="40" stroke="`#1a4f9c`" stroke-width="3" />  
<g fill="`#222222`" text-anchor="middle">  
<text x="70" y="297">0</text>  
<text x="160" y="297">0.1</text>  
<text x="250" y="297">0.2</text>  
<text x="340" y="297">0.3</text>  
<text x="430" y="297">0.4</text>  
<text x="250" y="322">stretch (m)</text>  
<text x="205" y="250" font-weight="bold">40 J</text>  
<text x="205" y="268">first 0.2 m</text>  
<text x="385" y="220" font-weight="bold">+120 J</text>  
<text x="385" y="240">next 0.2 m</text>  
<text x="20" y="160" transform="rotate(-90 20 160)">force (N)</text>  
</g>  
<g fill="`#222222`" text-anchor="end">  
<text x="62" y="224">200</text>  
<text x="62" y="164">400</text>  
<text x="62" y="104">600</text>  
<text x="62" y="44">800</text>  
</g>  
<text x="70" y="24" fill="`#222222`">1 grid square = 200 N × 0.1 m = 20 J (svg_diagram)</text>  
</svg>

The **area under the force–stretch line is the work done**. Count squares: up to 0.2 m there are 2 squares (40 J), and up to 0.4 m there are 8 squares (160 J).

#### Step 3: The abstract rule

The shape under the line is a triangle, so its area is half of base times height. With stretch $x$ and final force $F$:

$$
E = \tfrac{1}{2} F x
$$

The line's slope is the number of newtons needed per metre of stretch. Call it $k$. Here $k = 200 / 0.1 = 2000$ N/m. Since $F = kx$:

$$
E = \tfrac{1}{2} k x^2
$$

The stretch is **squared**. Double $x$ and you get 4 times the energy. Triple it and you get 9 times.

#### Worked example

A gate-closing spring has $k = 500$ N/m. It is stretched 0.3 m with the gate shut and 0.6 m with the gate open. How much energy does it hold in each position?

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Check the model | Straight line, springs back | The triangle rule needs both |
| 2. Force at 0.3 m | $500 \times 0.3 = 150$ N | Gives the triangle's height |
| 3. Energy at 0.3 m | $\frac12 \times 150 \times 0.3 = 22.5$ J | Area of the triangle |
| 4. Force at 0.6 m | $500 \times 0.6 = 300$ N | Height has doubled |
| 5. Energy at 0.6 m | $\frac12 \times 300 \times 0.6 = 90$ J | Base and height both doubled |
| 6. Sense check | $90 / 22.5 = 4$ | Matches the square law |

Opening the gate adds $90 - 22.5 = 67.5$ J.

#### Faded example: your turn

> [!question] Fill the gaps  
> A spring has $k = 4000$ N/m and is stretched 0.05 m.
>
> 1. Force: $4000 \times 0.05 =$ ____ N
> 2. Energy: $\frac12 \times$ ____ $\times$ ____ $=$ ____ J
> 3. At three times the stretch, the energy is ____ times as large, so ____ J.
> 4. To hold *double* the step 2 energy, the stretch must be about ____ m.

> [!check]- Answer & Why
>
> 1. **200 N**.
> 2. $\frac12 \times 200 \times 0.05 =$ **5 J**. The half is there because the force started at zero and only reached 200 N at the end.
> 3. **9 times, 45 J**, because $3^2 = 9$.
> 4. $0.05 \times \sqrt{2} \approx$ **0.071 m**. Energy follows stretch squared, so stretch follows the square root of energy.

### First-Principles Mechanism & Misconceptions

#### Why energy is stored, and how it gets out

While you stretch the spring, your hand moves in the direction it pulls, so it does work. The spring is pulling back the whole time, ready to reverse that movement. Let it back slowly and it does work on your hand. Let it go all at once, or let it break, and you get a sudden **energy release**: stored energy leaving the part and turning into other things.

```mermaid
flowchart LR
    A["Pull does work<br/>force × distance"] --> B["Stored elastic energy<br/>in the stretched part"]
    B -->|"eased back slowly"| C["Work done on the hand,<br/>a little at a time"]
    B -->|"part snaps"| D["Sudden energy release"]
    D --> E["Moving pieces"]
    D --> F["Noise"]
    D --> G["Warmth"]
    D --> H["Bending and tearing damage"]
```

#### Misconception: "When it breaks, the stored energy is gone"

> [!question] Predict  
> A stretched spring holding 160 J snaps. An accident report says: "Once the spring failed, the load was lost and no energy remained to cause harm." Do you accept this?

> [!check]- Answer & Why  
> **No.** The report mixes up *force* and *energy*.

**Refute.** Think of a rubber band that breaks while stretched: it stings your fingers. A guitar string that snaps whips sideways. The pull through the part does drop away when it breaks, but the energy has to go somewhere.

**Repair.** Keep an account:

$$
\text{stored energy} = \text{motion} + \text{noise} + \text{warmth} + \text{damage}
$$

The split between these depends on the break, and you usually cannot know it in advance. For safety, ask what happens if **most of it goes into one flying piece**.

For scale, 160 J is the work needed to lift a 10 kg bag (weight about 100 N) by 1.6 m. If all of it went into a 1 kg piece (about 10 N) aimed straight up, and air resistance were ignored, the piece could rise about 16 m, since $10 \times 16 = 160$. That is an upper limit, not a forecast.

#### Where the rule stops working

| Situation | What changes | What to do |
| --- | --- | --- |
| Force–stretch line is curved (many rubber parts and straps) | The shape is not a triangle | Count squares under the curve |
| Part stays longer after release | Not all the work was stored; some went into permanently changing the part | Do not assume it all comes back |
| Spring is already stretched before you start | The shape added is not a triangle from zero | Subtract: final energy minus starting energy |
| Large force but no movement | No distance, so no work | Do not count force alone as energy |

### Contrasting Cases

Three springs or parts, each with a final force of 800 N:

| Case | Movement | Energy stored | Lesson |
| --- | --- | --- | --- |
| A: spring with $k = 2000$ N/m | 0.4 m | $\frac12 \times 800 \times 0.4 = 160$ J | Stretches far, holds more |
| B: spring with $k = 4000$ N/m | 0.2 m | $\frac12 \times 800 \times 0.2 = 80$ J | Same force, half the stretch, half the energy |
| Non-example: push on an ideal wall that does not move | 0 m | 0 J | A force without movement does no work |

A real wall gives very slightly, so it stores a very small amount. The comparison between A and B is the surprising one: **at the same force, the part that stretches more holds more energy**.

#### Containing a release

Some garage doors use long stretched springs with a **safety cable** threaded through the middle. The cable does not reduce the stored energy. It limits where the broken pieces can travel.

<!-- tapestry-visual:start id=ch00.it04.v1 -->
![Two snapped springs side by side: without a cable a piece flies off, with a cable threaded through the coils the pieces stay on it.](Attachments/ch00_it04_v1.webp)
*The cable does not remove the energy; it restricts where the broken pieces can go.*
<!-- tapestry-visual:end id=ch00.it04.v1 -->

The same reasoning applies to the tow strap: keep people out of the path a broken end could take.

### Exit Check (Unassisted Production)

Answer each one before opening it.

> [!question] 1. Mechanism recall  
> Without quoting the formula, explain why doubling a spring's stretch gives four times the stored energy.

> [!check]- Answer & Why  
> Twice the stretch means the force acts over **twice the distance**, and the force reached is **twice as large**, so the average force also doubles. Work is force times distance, giving $2 \times 2 = 4$. On the graph, the triangle's base and height have both doubled.

> [!question] 2. Discrimination  
> How much work is done in each case?
>
> - (a) Holding a 200 N crate still for a minute
> - (b) Lifting that crate steadily by 1 m
> - (c) Stretching a spring from relaxed by 1 m, ending at 200 N

> [!check]- Answer & Why
>
> - (a) **0 J on the crate.** It does not move. Your arms tire because your muscles use energy to hold on, but no work is done on the crate.
> - (b) $200 \times 1 =$ **200 J**, a steady force through a distance.
> - (c) $\frac12 \times 200 \times 1 =$ **100 J**. The force grew from zero, so its average was only 100 N.

> [!question] 3. Novel transfer  
> A tensioning spring on a conveyor belt ($k = 20\,000$ N/m) is normally stretched 0.10 m. A mechanic adjusts it to 0.25 m, and it later snaps. The report says: "The stored hazard rose 2.5 times. The break then used up the energy." Judge both claims and suggest one protection. Assume the force–stretch line stayed straight up to the break.

> [!check]- Answer & Why  
> **First claim: wrong.** Energy was $\frac12 \times 20\,000 \times 0.10^2 = 100$ J and became $\frac12 \times 20\,000 \times 0.25^2 = 625$ J. That is **6.25 times**, or $2.5^2$. The 2.5 describes the rise in stretch and force, not energy.
>
> **Second claim: misleading.** Breaking can take some of the energy, but the rest goes into moving pieces, noise and warmth. The report does not show that little was left to throw a fragment.
>
> **Protection:** a guard or a restraining cable that can hold the pieces, plus a clear limit on the adjustment so the stretch cannot creep upward.

> [!question] 4. Spiral link: reading a curve  
> A strap's force–stretch curve rises steeply at first, then levels off, ending at 400 N and 0.25 m. Each grid square is 100 N tall and 0.05 m wide, and you count 14 squares under the curve. How much work was done? Why would $\frac12 F x$ mislead you, and what does the changing slope tell you?

> [!check]- Answer & Why  
> Each square is $100 \times 0.05 = 5$ J, so the work is $14 \times 5 =$ **70 J**.
>
> $\frac12 \times 400 \times 0.25 = 50$ J is **too low**, because this curve bulges above the straight line joining its ends, leaving extra area underneath.
>
> The slope is the extra force per extra metre. It is large at first and smaller later, so each added bit of stretch raises the force by less. The 70 J is the work put in; how much comes back depends on whether the strap returns along the same path.

### Retention Anchors

**Primitives**

- **Work:** force × distance moved along the force, in joules.
- **Stored elastic energy:** work held in a stretched part that can spring back; the area under its force–stretch line.
- **Energy release:** stored energy leaving as motion, noise, warmth and damage.

**Causal edges**

- Pulling through a distance → work → stored energy.
- Straight line from zero → triangle → $E = \frac12 Fx = \frac12 kx^2$.
- Stretch × 2 → force × 2 → energy × 4.
- Same force, more stretch → more stored energy.
- Sudden break → energy released → check where pieces can go.

**Refuted**

- ✗ "The energy vanishes when the part breaks." ✓ It changes form and can do damage.
- ✗ "Energy is final force × stretch." ✓ For a straight line from zero, it is half that.
- ✗ "Twice the stretch, twice the danger." ✓ The stored energy is four times as large.

## Atoms on Springs: Bonds, Heat and States of Matter

## Atoms on Springs: Bonds, Heat and States of Matter

### Advance Organizer

On a hot day, a steel railway track can bend sideways into a kink even though no train has touched it. A liquid metal poured into a mould comes out slightly smaller than the mould. To explain both, you need a picture of what a material is made of.

**What you bring with you**

- A **force** is a push or pull, measured in newtons.
- From the last unit: a stretched spring holds energy because work (force × distance) was done to stretch it, and it can give that energy back.
- Powers of ten let us write very small numbers.

**The path, in order**

| Step | Idea | Why it comes here |
| --- | --- | --- |
| 1 | Atoms, electrons, ions | We need the pieces first |
| 2 | Bonds as springs | A spring needs two pieces to join |
| 3 | Temperature as motion | Motion needs something on springs |
| 4 | Melting and boiling | These happen when motion overcomes the springs |

Later units build on this picture to explain how materials carry loads, how they are shaped and how they go wrong.

> [!question] Entry Prediction  
> Write down your answers before reading on.
>
> 1. A flat steel washer (a ring with a hole) is heated evenly. Does the hole get bigger, smaller or stay the same?
> 2. In the cold washer, are the atoms moving at all?

> [!check]- Answer & Why
>
> 1. **The hole gets bigger.** Every distance in the washer grows by the same fraction, including the distance across the hole. The metal does not swell inward to fill it.
> 2. **Yes.** Atoms in a solid are always jiggling. Heating makes the jiggle bigger.
>
> If you guessed otherwise, that is useful. The rest of the unit shows why.

---

### Intuition to Formalism (Concreteness Fading)

#### Start with a real problem: the rail that bends by itself

Long rails are often welded end to end and clamped down. In hot sun, the steel tries to get longer, but the clamps and the neighbouring rail hold it. A squeezing force builds up along the rail. If that force gets large enough, the rail jumps sideways into a kink.

The question is **why warm steel tries to get longer**. We will answer it from the bottom up.

#### Step 1: Atoms, electrons and ions

First, one fact about **electric charge**, a property that comes in two kinds, positive (+) and negative (−). Opposite kinds attract, and like kinds repel. You see charge at work when a rubbed balloon sticks to a wall.

An **atom** is a tiny building block of matter. It has:

- a small, heavy centre called the **nucleus**, which is positive;
- light, negative **electrons** around it.

A complete atom has equal amounts of positive and negative charge, so overall it is neutral. An atom that has lost or gained electrons is no longer neutral and is called an **ion**.

**Worked example: how small is an atom?** Take an atom about 0.25 nanometres across, where 1 nanometre (nm) is one millionth of a millimetre.

$$
\frac{1 \text{ mm}}{0.25 \text{ nm}} = \frac{1{,}000{,}000 \text{ nm}}{0.25 \text{ nm}} = 4{,}000{,}000
$$

About four million atoms fit side by side across one millimetre.

> [!question] Checkpoint 1  
> A sodium atom loses one electron. A chlorine atom gains one. What charge does each now have, and what do they do to each other?

> [!check]- Answer & Why  
> Sodium becomes a **positive** ion, because it has lost some negative charge. Chlorine becomes a **negative** ion, because it has gained some. Opposite charges attract, so the two pull together. Table salt is built from huge numbers of these two ions.

#### Step 2: Bonds behave like springs

A **bond** is the electrical attraction that holds atoms or ions together.

- Pull two bonded atoms **apart**, and they pull back.
- Push them **too close**, and they push back.
- In between is a **rest spacing**, where the pull and push balance.

That is how a spring behaves. So picture a solid as a vast three-dimensional mesh of balls joined by springs.

| Material | What the "balls" are | What holds them |
| --- | --- | --- |
| Table salt | Positive and negative ions | Opposite charges attract |
| Iron, aluminium | Positive ions | A shared "sea" of loose electrons between them |
| Ice | **Molecules** (small, tightly bonded groups of atoms; water is 2 hydrogen + 1 oxygen) | Weak attractions *between* molecules |

**Link to the last unit.** Stretching a bond takes work, and the stretched bond stores that energy. For *small* stretches, doubling the stretch stores four times the energy, which is square-law scaling.

**Link to load per area.** Pull on a thick bar and there are more bonds side by side to share the force, so each one stretches less. In a 1 mm² cross-section, our example atom gives about $4{,}000{,}000^2 = 1.6 \times 10^{13}$ atoms side by side.

> [!question] Checkpoint 2  
> Two bars of the same metal carry the same pulling force. Bar B has twice the cross-sectional area of bar A. Compare the force on each bond.

> [!check]- Answer & Why  
> Each bond in **B carries about half** as much. Twice the area means about twice as many bonds sharing the same force. This is the atom-level reason that dividing load by area is a useful comparison.

#### Step 3: Temperature is atomic motion

The balls on the springs never sit still. They jiggle in random directions. **Temperature** measures the average energy of this random motion per atom or molecule. Hotter means more vigorous jiggling.

We use two scales:

- **Degrees Celsius (°C)** puts 0 where water freezes and 100 where it boils, at ordinary sea-level conditions.
- **Kelvin (K)** starts at **absolute zero**, the lowest possible temperature, where no more motion energy can be removed.

The steps are the same size, so:

$$
T_{\text{K}} = T_{°\text{C}} + 273
$$

(The more exact figure is 273.15.)

**Worked example: is 200 °C twice as hot as 100 °C?**

1. Jiggling energy is counted from absolute zero, so convert first. *Why: 0 °C is not "no motion".*
2. $100 + 273 = 373$ K and $200 + 273 = 473$ K.
3. $473 / 373 \approx 1.27$.

The jiggling energy rises by about **27%**, not 100%. This proportional rule is a good approximation for gases, and for solids at room temperature and above. It fails near absolute zero.

> [!question] Faded example  
> A metal is at 27 °C. To what Celsius temperature must you heat it to double the average jiggling energy?  
> Step 1: $27 + 273 = 300$ K. Now finish it.

> [!check]- Answer & Why  
> Double 300 K is 600 K, and $600 - 273 =$ **327 °C**. You double on the kelvin scale because it starts at zero motion energy to remove. Doubling 27 to get 54 °C would be wrong.

> [!question] Checkpoint 3  
> A gas goes from 300 K to 1200 K. Motion energy depends on speed squared. By what factor does the typical particle speed rise?

> [!check]- Answer & Why  
> Energy rises by a factor of 4, so speed rises by $\sqrt{4} =$ **2**. This is square-root scaling.

#### Step 4: Melting, solidifying and boiling

Keep heating and the jiggling becomes so violent that the bonds can no longer hold everything in place.

<!-- tapestry-visual:start id=ch00.it05.v1 -->
![Three boxes comparing balls in a spring-linked array, a crowded irregular liquid, and widely spaced gas particles.](Attachments/ch00_it05_v1.jpg)
*More energy lets particles first trade places, then separate.*
<!-- tapestry-visual:end id=ch00.it05.v1 -->

In the picture, each **ball** stands for an atom, ion or molecule, and each **spring** stands for an attraction. The analogy breaks in three ways: there are no physical coils, atoms are not hard balls, and real motion happens in three dimensions.

- **Solid:** each particle jiggles around its own fixed place.
- **Liquid:** particles still touch, but they keep changing neighbours, so the material flows.
- **Gas:** particles are far apart and move freely between collisions.

```mermaid
stateDiagram-v2
    direction LR
    Solid --> Liquid: melting, energy in
    Liquid --> Solid: solidifying, energy out
    Liquid --> Gas: boiling, energy in
    Gas --> Liquid: condensing, energy out
```

**Condensing** means a gas turning back into a liquid.

| Material | Melts at about |
| --- | --- |
| Ice | 0 °C |
| Lead | 327 °C |
| Aluminium | 660 °C |
| Table salt | 801 °C |
| Iron | 1538 °C |
| Tungsten | 3422 °C |

As a general guide, attractions that take more energy to overcome give higher melting temperatures.

#### The invariant rule

> **Add energy:** particles jiggle more, then break out of fixed places, then break away from each other. **Remove energy:** the sequence runs backwards.

---

### First-Principles Mechanism & Misconceptions

#### Why warm solids grow

A perfectly even spring would **not** explain growth. It stretches and squeezes equally, so a bigger jiggle would leave the average spacing unchanged.

Real bonds are **lopsided**. Squeezing atoms together gets difficult very quickly, while pulling them apart is comparatively easy. A bigger jiggle therefore reaches much farther outward than inward.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 350" role="img" aria-label="Lopsided bond energy valley showing that a hotter, wider swing has its middle at a larger spacing (svg_diagram)" style="max-width:100%;height:auto;font-family:sans-serif;font-size:13px">  
<title>Why hotter solids grow (svg_diagram)</title>  
<text x="320" y="24" text-anchor="middle" fill="currentColor" font-size="15">Why hotter solids grow (svg_diagram, not to scale)</text>  
<line x1="60" y1="316" x2="610" y2="316" stroke="currentColor" />  
<line x1="60" y1="316" x2="60" y2="60" stroke="currentColor" />  
<text x="335" y="342" text-anchor="middle" fill="currentColor">Spacing between atom centres (larger →)</text>  
<text x="40" y="190" text-anchor="middle" fill="currentColor" transform="rotate(-90 40 190)">Stored energy</text>  
<polyline points="109,84 122,155 135,206 148,242 161,266 174,280 187,288 200,290 213,288 226,283 239,277 252,268 265,259 291,239 330,210 382,177 460,141 525,122 590,109" fill="none" stroke="currentColor" stroke-width="2.5" />  
<line x1="200" y1="100" x2="200" y2="296" stroke="currentColor" stroke-dasharray="4 4" />  
<text x="200" y="309" text-anchor="middle" fill="currentColor">rest spacing</text>  
<line x1="168" y1="274" x2="243" y2="274" stroke="`#2b7bbb`" stroke-width="3" />  
<circle cx="205" cy="274" r="5" fill="`#2b7bbb`" />  
<text x="262" y="280" fill="`#2b7bbb`">cooler: small swing</text>  
<line x1="140" y1="220" x2="316" y2="220" stroke="`#d9534f`" stroke-width="3" />  
<circle cx="228" cy="220" r="5" fill="`#d9534f`" />  
<text x="330" y="232" fill="`#d9534f`">hotter: wide swing</text>  
<text x="118" y="78" fill="currentColor">steep side (squeeze)</text>  
<text x="430" y="112" fill="currentColor">gentle side (stretch)</text>  
<text x="330" y="80" fill="currentColor">Dots: middle of each swing</text>  
</svg>

Read the diagram from bottom to top. The hotter swing has its middle **farther right**, so the average spacing is larger. Billions of slightly longer spacings add up to a visibly longer object. This is called **thermal expansion**.

#### Putting a number on it

For modest temperature changes:

$$
\text{growth} = \alpha \times \text{original length} \times \text{temperature change}
$$

Here $\alpha$ ("alpha") is the fraction by which a material grows per degree. It is about $12 \times 10^{-6}$ per °C for steel and $23 \times 10^{-6}$ per °C for aluminium.

**Worked example: the rail.** A 100 m steel rail warms from 20 °C to 50 °C and is free to move.

1. Temperature change: $50 - 20 = 30$ °C. *Why: only the change causes growth.*
2. Length in millimetres: 100,000 mm. *Why: the answer will be small.*
3. Growth: $12 \times 10^{-6} \times 100{,}000 \times 30 = 36$ mm.

A clamped rail cannot take up those 36 mm, so it stores elastic energy instead. A kink releases some of it.

> [!question] Faded example  
> A 2 m aluminium bar warms by 50 °C. Set up the length in millimetres, then find the growth.

> [!check]- Answer & Why  
> $23 \times 10^{-6} \times 2000 \times 50 =$ **2.3 mm**. Growth is proportional to both the starting length and the temperature change.

#### Why temperature pauses during melting

Heat ice that is at 0 °C and, while ice and water are well mixed, the temperature stays at about 0 °C until the ice is gone. The added energy is going into loosening attractions, not into faster jiggling.

Energy is measured in **joules (J)**; 1 J is the work done by 1 newton over 1 metre.

**Worked example:** turn 10 g of ice at 0 °C into water at 50 °C.

| Stage | Calculation | Energy | Why |
| --- | --- | --- | --- |
| Melt | 10 g × 334 J per g | 3340 J | Loosen the fixed arrangement |
| Warm | 10 g × 4.2 J per g per °C × 50 °C | 2100 J | Speed up the jiggling |
| Total | 3340 + 2100 | **5440 J** | Two separate jobs |

Solidifying returns the melting energy to the surroundings. In **casting** (pouring liquid metal into a mould), the mould must carry that energy away before the part is fully solid.

> [!question] Faded example  
> Boiling water takes about 2260 J per gram. How much energy boils away 5 g of water already at 100 °C, and what is the temperature of the water still boiling?

> [!check]- Answer & Why  
> $5 \times 2260 =$ **11,300 J**, and the boiling water stays at about **100 °C**. The energy goes into separating molecules from one another.

#### Where the simple picture stops

- **Not everything melts cleanly.** Wood breaks down chemically first. Glass and many plastics soften gradually.
- **Water is unusual.** It takes up more room when it freezes. Most metals shrink when they solidify.
- **Boiling temperature depends on surroundings.** In the thinner air of a high mountain, water boils below 100 °C.
- **One bond is not a whole bar.** This picture alone does not tell you what force will break a real part.

#### Misconception: "Atoms in a solid sit perfectly still"

> [!question] Predict  
> A steel ruler has lain untouched on a desk all night. It looks motionless. What are its atoms doing?

> [!check]- Answer & Why  
> **Refute:** they are not still. Each one vibrates about its place more than a million million times every second. If there were no motion to increase, our explanation of heating, growth and melting would have no starting point.
>
> **Repair:** "solid" means each atom **keeps its place on average**, not that it is motionless. The ruler looks still because the movements are tiny (a few percent of the spacing at room temperature), extremely fast and in random directions, so they cancel out overall. Even at absolute zero a small leftover motion remains.

---

### Contrasting Cases

| Case | What the particles do | What happens to attractions | State change? |
| --- | --- | --- | --- |
| Steel rail warms by 30 °C | Jiggle more, sit slightly farther apart | Stay intact | No |
| Ice melts | Molecules begin to trade places | Between molecules: partly overcome | Yes, melting |
| Water boils | Molecules separate widely | Between molecules: overcome; **each molecule stays whole** | Yes, boiling |
| Liquid aluminium sets in a mould | Ions settle into fixed places | Lasting bonds re-form; energy leaves | Yes, solidifying |
| **Non-example:** salt disappears into water | Water pulls ions away and surrounds them | Ions separate because of the water | **No.** This is dissolving, not melting |

The non-example matters because salt "vanishing" at room temperature can look like melting. Pure salt melts only at about 801 °C.

---

### Exit Check (Unassisted Production)

Answer each without scrolling up.

> [!question] 1. Mechanism recall  
> Explain, from the atoms up, why a solid bar gets longer when heated. Include why an even spring would not be enough.

> [!check]- Answer & Why  
> Heating gives atoms more jiggling energy, so they swing more widely. Real bonds resist squeezing more sharply than stretching, so a wider swing reaches farther outward and the **average** spacing grows. An even spring would swing equally both ways and keep the same average. "Atoms get bigger" is not the explanation; the spacing between them grows.

> [!question] 2. Discrimination  
> Classify each and say what changes: (a) solder turns runny under a hot iron; (b) sugar disappears into tea; (c) steam forms in a kettle. In (c), does the water split into hydrogen and oxygen?

> [!check]- Answer & Why  
> (a) **Melting:** particles leave their fixed places. (b) **Dissolving:** the water surrounds and disperses the sugar molecules; the sugar has not melted. (c) **Boiling:** water molecules separate from each other. They **do not split**, because boiling overcomes the weak attractions between molecules, not the tight bonds inside them.

> [!question] 3. Transfer: a fit that will not go together  
> A steel gear has a hole 49.97 mm across. It must slide onto a shaft 50.00 mm across, with 0.02 mm of spare room while fitting. Starting at 20 °C, how hot must the gear be if the shaft stays cold?

> [!check]- Answer & Why  
> The hole must grow to 50.02 mm, a change of 0.05 mm.
>
> $$
> \text{temperature change} = \frac{0.05}{12 \times 10^{-6} \times 49.97} \approx 83 \text{ °C}
> $$
>
> The gear must reach about **103 °C**. The hole grows like the steel around it. On cooling it tries to return to 49.97 mm, so it grips the shaft. This is called a **shrink fit**.

> [!question] 4. Transfer: choosing a mould size  
> A workshop makes an aluminium casting mould exactly the size of the finished part wanted. What goes wrong, and why?

> [!check]- Answer & Why  
> The part comes out **too small**. Aluminium shrinks as it solidifies, and the solid shrinks further as it cools from near 660 °C to room temperature. The mould must be made oversize. Shrinkage during solidifying can also leave holes inside a part if no extra liquid can flow in to fill them.

> [!question] 5. Spiral link: energy  
> (a) A bond is stretched slightly, then twice as far, still slightly. Compare the stored energy. (b) Where does the energy put into melting go when the metal solidifies?

> [!check]- Answer & Why  
> (a) About **four times** as much, the same square-law behaviour as a stretched spring. It applies only to small stretches, since a real bond is lopsided and can break. (b) It is **released to the surroundings**, such as the mould and the air, as the particles settle back into fixed places.

---

### Retention Anchors

**Primitives**

- Atom: positive nucleus with negative electrons. Ion: an atom with a net charge.
- Bond: a lopsided "spring" with a rest spacing.
- Temperature: a measure of random particle motion. $T_{\text{K}} = T_{°\text{C}} + 273$.
- Solid: fixed places. Liquid: touching but swapping. Gas: far apart.

**Causal edges**

- Heating → wider jiggle → lopsided bonds → larger average spacing → longer object.
- Longer object that is held in place → force builds → stored energy.
- Enough energy → melting, then boiling. Energy removed → the reverse.
- During melting or boiling a pure substance under steady conditions, added energy changes the state, not the temperature.

**Refuted**

- ~~Atoms in a solid sit still.~~ They always jiggle around their places.
- ~~A hole shrinks when its plate is heated.~~ It grows with the plate.
- ~~200 °C is twice as hot as 100 °C.~~ Compare in kelvin.
- ~~Boiling water splits its molecules.~~ It separates them from each other.

**Your learning arc:** you started with a rail that bent with no train on it. You can now trace that event down to jiggling atoms and back up to a length in millimetres.

## What Is Stored and What Lets It Out

## What Is Stored and What Lets It Out

### Advance Organizer

**Where this sits.** This is the last kind of question in the foundations chapter: before asking whether a part or process will fail, ask what gets out if it does.

**What you bring**

- **Work and stored energy:** pushing or stretching something over a distance stores energy that can come back out quickly when the hold is removed.
- **Atoms on springs:** temperature is atomic motion, so hotter atoms move faster, leave liquids more readily and hit container walls harder.

**The problem this solves.** A tank can look quiet, closed and even empty while holding enough to kill. You will learn to name two things for any tank or process: the **stored harm** and the **release event** that would let it out.

> [!question] Entry Prediction  
> Two 200-liter steel drums each have an open filler hole. Drum A is almost full of gasoline. Drum B was poured out yesterday and has about two tablespoons (30 mL) left in the bottom.
>
> Which drum is more likely to hold an **explosive mixture inside it**? Commit to A or B, and write one reason.

> [!check]- Answer & Why  
> **Drum B.** A fire needs fuel vapor and air in suitable proportions. In drum A, the small space above the liquid is so crowded with vapor that there is too little air for flame to travel through it. In drum B, a little liquid can evaporate into a large volume of air and give a mixture that burns.
>
> Neither drum is safe near a flame. At drum A's opening, vapor meets outside air and can catch fire.

### Concrete-to-Abstract Model

#### Case 1: The "empty" drum (flammable vapor)

**Vapor** is the gas that comes off a liquid as its faster-moving atom groups escape the surface. Warmer liquid gives off more.

With gasoline, it is the vapor, mixed with air, that burns. Pouring out the liquid leaves wet walls, a puddle in the seam and a drum full of vapor and air. A welder touches the outside. The steel heats, or a spark finds the opening, and the mixture inside ignites. The gas expands violently and can blow the end off the drum.

<!-- tapestry-visual:start id=ch00.it06.v1 -->
![Cutaway steel drum with a shallow liquid layer, vapor and air filling the interior, and welding sparks near the open filler hole.](Attachments/ch00_it06_v1.jpg)
*The drum looks empty, but its whole inside volume can be fuel.*
<!-- tapestry-visual:end id=ch00.it06.v1 -->

This gives the **fire triangle**. A fire needs all three:

| Side | Meaning | In drum B |
| --- | --- | --- |
| Fuel | Something that burns | Gasoline vapor |
| Oxygen | Usually from air | Air that entered during pouring |
| Ignition source | Enough heat in one spot to start it | Spark, flame, hot steel, static spark |

Remove any one side and this fire cannot start.

The fuel and air must also be in the right proportion, called the **flammable range**. For gasoline vapor it is roughly 1.4% to 7.6% of the gas volume. Below that the mixture is too **lean** (too little fuel). Above it the mixture is too **rich** (too little air).

#### Case 2: The batch that heats itself (runaway reaction)

On 19 December 2007, at T2 Laboratories in Jacksonville, Florida, a **reactor** (a vessel where chemicals are combined to make a product) lost adequate cooling while making a fuel additive. The contents heated, the vessel burst, and the explosion killed four people and injured 32.

Some reactions release heat: atoms rearrange into new bonds, and the leftover energy appears as faster atomic motion. Faster motion makes the reaction go faster, which releases heat faster still. A **runaway reaction** is this loop outrunning the cooling.

Here is an invented batch with cooling water at 30 °C. Heat made doubles for every 10 °C rise (a common rough rule, not a law). Heat removed grows in a straight line with the gap between batch and water. Values are heat units per minute.

| Batch temperature (°C) | 50 | 60 | 70 | 80 | 90 |
| --- | --- | --- | --- | --- | --- |
| Heat made | 10 | 20 | 40 | 80 | 160 |
| Heat removed, $1 \times (T-30)$ | 20 | 30 | 40 | 50 | 60 |
| Net result | cools | cools | balance | heats, +30 | heats, +100 |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 360" role="img" style="max-width:100%;height:auto" font-family="sans-serif" font-size="13">  
<title>Heat made versus heat removed (svg_diagram)</title>  
<line x1="70" y1="300" x2="560" y2="300" stroke="currentColor" stroke-width="1.5" />  
<line x1="70" y1="300" x2="70" y2="30" stroke="currentColor" stroke-width="1.5" />  
<polyline points="70,296 110,294 150,292 190,289 230,284 270,277 310,268 350,254 390,235 430,208 470,170 510,116 550,40" fill="none" stroke="`#d9534f`" stroke-width="3" />  
<line x1="70" y1="300" x2="550" y2="202" stroke="`#3b82c4`" stroke-width="3" />  
<line x1="390" y1="235" x2="390" y2="300" stroke="currentColor" stroke-dasharray="4 4" />  
<circle cx="390" cy="235" r="6" fill="currentColor" />  
<text x="452" y="70" fill="`#d9534f`" text-anchor="end">Heat made</text>  
<text x="555" y="225" fill="`#3b82c4`" text-anchor="end">Heat removed</text>  
<text x="380" y="218" fill="currentColor" text-anchor="end">Point of no return</text>  
<text x="70" y="320" fill="currentColor" text-anchor="middle">30</text>  
<text x="230" y="320" fill="currentColor" text-anchor="middle">50</text>  
<text x="390" y="320" fill="currentColor" text-anchor="middle">70</text>  
<text x="550" y="320" fill="currentColor" text-anchor="middle">90</text>  
<text x="315" y="345" fill="currentColor" text-anchor="middle">Batch temperature (°C)</text>  
<text x="76" y="28" fill="currentColor">Heat per minute</text>  
</svg>

Below 70 °C the blue line is higher for most of this range, so a warm batch cools back down. Above 70 °C the red curve wins and every degree makes things worse. If cooling stops entirely, the blue line drops to zero and the batch runs away from wherever it is.

#### Case 3: The cloud over Bhopal (toxic exposure)

On the night of 2–3 December 1984, water got into a storage tank of methyl isocyanate, a highly toxic liquid, at a pesticide plant in Bhopal, India. How the water entered is still disputed. It reacted, releasing heat. Pressure rose, a **relief valve** (a valve that opens to let out excess pressure) lifted, and tens of tonnes of toxic gas drifted into neighborhoods where people were sleeping. Equipment meant to catch the gas was not working. Thousands died.

A **toxic** substance harms the body by what it does chemically. It needs no flame and no pressure once it reaches you. How much harm depends on:

- **Concentration:** how much is in the air, often in **ppm** (parts per million: 1 ppm is one part gas in a million parts air).
- **Duration:** how long you breathe it.

A rough first estimate of dose is concentration × time. So 200 ppm for 30 minutes and 600 ppm for 10 minutes both give $6000$ ppm·minutes. Real gases often break this rule: at high concentrations some can knock a person out in a few breaths.

#### Case 4: The push behind the lid (stored pressure)

Gas atoms move constantly and hit the walls. Those hits add up to **pressure**: force on each unit of area, in MPa (N/mm²). Squeeze more gas into the same space and the pressure rises. Heat it and the pressure rises too.

A 200-liter drum end is about 570 mm across, so its area is about $255{,}000$ mm². Give the inside just 0.1 MPa above the outside air:

$$
F = 0.1 \times 255{,}000 = 25{,}500 \text{ N}
$$

That is about the weight of 2.6 tonnes (1 tonne weighs about 10,000 N).

Why is squeezed **gas** so much worse than squeezed **water**? Think of two springs, each ending at a force of 10,000 N. Water behaves like a spring that barely moves. Gas behaves like one that moves a long way. Using the straight-line spring rule, energy $= \tfrac{1}{2} \times F \times x$, in joules (J, one newton pushed through one meter):

| Stand-in | Distance squeezed | Stored energy |
| --- | --- | --- |
| Water-like | 0.001 m | 5 J |
| Gas-like | 0.5 m | 2500 J |

The force on the wall is the same, but the gas-like case stores 500 times the energy. A real gas curve bends, but the lesson holds. This is why vessels are usually pressure-tested with water, not air.

#### The invariant

```mermaid
flowchart LR
    V["Stored: fuel vapor mixed with air"] -->|"ignition source"| F["Fire or explosion"]
    R["Stored: reactive chemicals"] -->|"heat made beats heat removed"| H["Runaway"]
    H -->|"heat and gas"| P["Stored: pressure"]
    P -->|"wall, joint or valve opens"| B["Jet, burst, flying parts"]
    B -->|"if contents are toxic"| E["Exposure: concentration and time"]
    T["Stored: toxic substance"] -->|"containment opens"| E
```

**Harm = something stored + an event that lets it out.** A full description names both. "The tank is dangerous" names neither. One tank can hold several stores, and one release can create the next.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: auditing drum B

**Job:** cut the top off drum B with a grinder to make a trough.

1. **Ask what is inside, including what you cannot see.** About 30 mL of gasoline, its vapor, and air. *Why:* "empty" describes the liquid level, not the gas space.
2. **Check the numbers.** As a rough figure, 1 mL of gasoline becomes about 150 mL of vapor. So $30 \times 150 = 4500$ mL, or 4.5 L. In 200 L that is $4.5 / 200 = 2.25\%$. *Why:* this is inside 1.4% to 7.6%, assuming it all evaporates and mixes evenly.
3. **Find the smallest troublesome amount.** The lower limit needs $0.014 \times 200 = 2.8$ L of vapor, from about $2800 / 150 \approx 19$ mL of liquid. *Why:* this shows how little "nearly empty" has to be.
4. **Name the stored harm.** Flammable vapor and air filling the drum.
5. **Name the release event.** Grinder sparks or hot metal igniting the mixture.
6. **Decide.** Do not cut it. A used fuel drum needs specialist cleaning, removal of vapor, and testing **inside** before any **hot work** (welding, cutting or grinding).

#### Faded practice 1: cooling on a hot day

> [!question] Fill the gaps  
> The same invented batch now has cooling water at **40 °C**, so heat removed is $1 \times (T - 40)$.
>
| T (°C) | 50 | 60 | 70 |
| --- | --- | --- | --- |
| Heat made | 10 | 20 | 40 |
| Heat removed | 10 | ___ | ___ |
>
> Where is the new point of no return? Name the stored harm and the release event.

> [!check]- Answer & Why  
> Heat removed is 20 at 60 °C and 30 at 70 °C. The batch balances at 50 °C and again at 60 °C. Above **60 °C**, heat made wins.
>
> **Why it matters:** the batch now sits at 50 °C with only 10 °C to spare. With cold water it sat near 33 °C and had about 37 °C to spare. Nothing in the recipe changed.
>
> **Stored harm:** chemical energy in the unreacted material, which can also build pressure. **Release event:** heat removal falling behind heat made.

#### Faded practice 2: the hatch

> [!question] Fill the gaps  
> A closed tank holds compressed air at 0.2 MPa above outside pressure. Its round hatch is 400 mm across. A worker plans to remove all the bolts.
>
> Area $= \pi \times (\_\_\_)^2$. Force $= 0.2 \times \text{area} = \_\_\_$ N. What is stored, and what releases it?

> [!check]- Answer & Why  
> Area $= \pi \times 200^2 \approx 125{,}700$ mm². Force $\approx 25{,}100$ N, about the weight of 2.5 tonnes.
>
> **Stored harm:** pressure energy in the gas. **Release event:** loosening the bolts until the remaining ones can no longer hold that force, which throws the hatch off.
>
> **Why:** the radius is 200 mm, not 400 mm. The pressure must be let out safely and confirmed as zero before any bolt is touched.

#### Misconception repair

**"An empty tank holds no hazard."** It is wrong. An "empty" tank can hold vapor, residue, toxic gas or pressure. On 9 November 2010, at a DuPont plant near Buffalo, New York, welding on top of a tank ignited flammable gas inside it, killing a welder and injuring a foreman. The gas had arrived through connected piping. A permit had been signed and the air **outside** the tank tested, but not the air inside. The paperwork was complete and the stored harm was still there.

**"Only the liquid matters for fire, not the vapor above it."** For a fuel like gasoline, the flame burns in the vapor mixed with air. The liquid is the supply. That is why a spark well above the liquid can ignite it, and why removing most of the liquid can leave the inside *more* explosive.

### Exit Check (Production & Transfer)

> [!question] A. Explain the cause  
> Take the batch with 30 °C cooling water. You build a cube-shaped reactor with every edge **twice** as long. Heat is removed only through the walls. Using surface area and volume, explain what happens to the point of no return.

> [!check]- Answer & Why  
> Contents, and so heat made, grow $2 \times 2 \times 2 = 8$ times. Wall area, and so heat removed, grows only $2 \times 2 = 4$ times. Compared with the contents, cooling is **halved**.
>
> Compare heat made with $\tfrac{1}{2}(T-30)$:
>
| T (°C) | 40 | 50 | 60 |
| --- | --- | --- | --- |
| Heat made | 5 | 10 | 20 |
| Effective heat removed | 5 | 10 | 15 |
>
> The point of no return drops from 70 °C to **50 °C**. **Why:** heat is made throughout the volume but escapes only through the surface. A recipe that behaves in a small vessel can run away in a large one.

> [!question] B. Transfer to a new case  
> A closed sludge tank at a wastewater plant was pumped out yesterday. A layer of sludge remains and keeps giving off **methane** (flammable) and **hydrogen sulfide** (toxic, and heavier than air). The gauge reads 0.05 MPa above outside pressure. The plan is to unbolt a 500 mm round hatch, then send a worker in with a grinder.
>
> Name every stored harm and its release event. Is a runaway reaction indicated?

> [!check]- Answer & Why
>
| Stored harm | Release event | Why |
| --- | --- | --- |
| Pressure | Unbolting the hatch | $\pi \times 250^2 \times 0.05 \approx 9800$ N, about the weight of 1 tonne |
| Flammable methane | Grinder spark once air has mixed in | Opening the hatch adds oxygen, so a rich mixture can pass into the flammable range |
| Toxic hydrogen sulfide | Gas escaping at the hatch, the worker entering, sludge being disturbed | It collects low down, and harm rises with concentration and time |
>
> **Runaway:** nothing described indicates one. There is no heat-releasing batch outpacing its cooling.
>
> **Why the order matters:** "pumped out" removed most of the liquid, not the hazards. The sludge keeps refilling the gas space, so airing it once is not enough. High hydrogen sulfide can also dull the sense of smell, so not smelling it proves nothing. The job should not proceed as planned.

### Retention Anchors

**Core primitives**

| Stored harm | What it needs to hurt | Typical release event |
| --- | --- | --- |
| Flammable vapor | Fuel, oxygen, ignition, mixture in range | Spark, flame, hot surface |
| Runaway reaction | Heat made faster than removed | Cooling loss, contamination, larger batch |
| Toxic substance | Contact with a body; concentration and time | Leak, venting, opening, entry |
| Stored pressure | A difference in pressure across a wall | Unbolting, cutting, rupture, overheating |

**Causal edges**

- Warmer liquid → more vapor.
- Higher temperature → faster reaction → more heat → higher temperature.
- Bigger vessel → less wall area per unit of contents → weaker cooling.
- More gas squeezed in, or hotter gas → more pressure → more force on the same lid.

**Boundary conditions**

- The fire triangle describes ordinary fires. Some chemicals supply their own oxygen or break down violently without air.
- Flammable ranges shift with temperature, pressure and oxygen level.
- Concentration × time is a rough estimate, not a safety guarantee.
- "Heat doubles every 10 °C" is only a rule of thumb.
- Removing one hazard can add another: filling a tank with nitrogen keeps oxygen out, but anyone who enters can suffocate.

**One-line recall:** *What is stored, and what lets it out?* Next comes the question of what limits the wall that does the holding.

## Chapter 0 Synthesis: Foundations: Loads, Curves, Energy, Atoms and Hazards

One question links the chapter: **what is pushing or stored, what is holding it, and what lets it go?**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    T["Heat added"] --> J["Atoms jiggle more"]
    J --> X{"Is the part or fluid free to expand?"}
    X -->|"Yes"| L["It gets bigger"]
    X -->|"No"| F["Force or pressure builds"]
    F --> S["Load per area in MPa = force ÷ area"]
    Z["Size change: diameter × k gives area × k²"] --> S
    S --> C{"More than the material can take?"}
    F --> E["Work done and energy stored"]
    G["Graphs: slope gives rate, area can give total"] --> E
    J --> H["More vapor, faster reaction, hotter gas"]
    H --> P["Stored hazard"]
    E --> P
    C -->|"Yes"| R["Release event"]
    P --> R
    R --> D["Motion, spray, fire, exposure or damage"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when | Use B when | Failure if swapped |
| --- | --- | --- | --- |
| **A:** Force (N) vs **B:** load per area (MPa) | You need the total push on a lid or bolt | You need to know how hard the material is worked | A small MPa on a large area is dismissed, although the total force is huge |
| **A:** Multiply by $k^2$ vs **B:** take a square root | You know the diameter change and want the area or pull | You know the pull needed and want the diameter | The part is badly oversized or undersized |
| **A:** Slope vs **B:** area under a line | You ask "how fast?" or "how stiff?" | You ask "how much in total?" | Stiffness gets reported as energy |
| **A:** $E = Fx$ vs **B:** $E = \frac12 Fx$ | The force stays constant | The force rises in a straight line from zero | A spring's energy is doubled on paper |
| **A:** Adding axis vs **B:** multiplying axis | Equal steps add the same amount | Equal steps multiply by the same factor | Halfway from 10 to 100 is read as 55 instead of about 32 |
| **A:** °C vs **B:** kelvin | You state a reading or a temperature change | You compare temperatures as ratios | 200 °C is called twice as hot as 100 °C |
| **A:** Free expansion vs **B:** restrained expansion | The ends can move | The ends or walls block movement | A gap is checked but the force is missed |
| **A:** Stored hazard vs **B:** release event | You ask what could hurt | You ask what would let it out | Sparks are controlled while the pressure is forgotten, or the reverse |

### Interleaved Practice Set

[Unverified] All scenario values are invented for practice and are not design data.

> [!question] Problem 1: The upgraded hanger rod  
> A round rod, 10 mm across, carries 6,000 N and stretches 0.8 mm, rising in a straight line from zero. The load must now be 13,500 N at the same MPa. Stock diameters are 12, 14 and 16 mm.
>
> 1. What is the present load per area?
> 2. Which stock size do you choose?
> 3. How much energy does the original rod hold at 6,000 N?

> [!check]- Answer & Why
>
> 1. Area $= \pi \times 5^2 = 78.5$ mm². Load per area $= 6{,}000 / 78.5 \approx 76$ MPa.
> 2. Pull multiplier $= 2.25$, so diameter multiplier $= \sqrt{2.25} = 1.5$. The minimum is 15 mm, so choose **16 mm**. Never round a required size down.
> 3. $E = \frac12 \times 6{,}000 \text{ N} \times 0.0008 \text{ m} = 2.4$ J. The force built up from zero, so the factor of one half applies.

> [!question] Problem 2: The strap test sheet  
> A strap's force and stretch readings lie on a straight line from zero to 400 N at 50 mm. The sheet has a ticked box marked "safe". A worker says, "Pulling it to 100 mm only doubles the hazard."
>
> 1. What is the slope?
> 2. What energy is stored at 50 mm?
> 3. What is wrong with the worker's claim?

> [!check]- Answer & Why
>
> 1. Slope $= 400 / 50 = 8$ N/mm.
> 2. Area of the triangle: $\frac12 \times 400 \times 0.05 = 10$ J.
> 3. **If** the line stayed straight, the force would be 800 N and the energy 40 J, which is **four times** as much. The readings stop at 50 mm, so behaviour at 100 mm is [Unverified]. The strap could bend away from the line or break. The ticked box proves none of this.
>
> Keep people out of the path the strap or hook would take if it let go.

> [!question] Problem 3: The drum in the sun  
> A sealed, rigid drum holding some flammable solvent warms from 27 °C to 57 °C. Its flat lid is 500 mm across, and the pressure inside is now 0.02 MPa above the pressure outside. A colleague says, "0.02 MPa is tiny. Just pop the clamp."
>
> 1. What net force pushes on the lid?
> 2. Is the drum more than twice as hot as before?
> 3. What is stored, and what could let it out?

> [!check]- Answer & Why
>
> 1. Area $= \pi \times 250^2 \approx 196{,}000$ mm². Force $= 0.02 \times 196{,}000 \approx 3{,}900$ N, about the weight of 390 kg.
> 2. No. In kelvin it went from 300 K to 330 K, which is 10% higher.
> 3. **Stored pressure** and **flammable vapor**. Releasing the clamp can throw the lid. Escaping vapor mixes with air and can ignite if it meets a spark, flame or hot surface.
>
> Do not open it. Keep people clear, keep ignition sources away, and follow the site procedure for cooling and venting.

> [!question] Problem 4: From flask to tank  
> A reaction runs steadily in a 1 L flask. A heat graph has ticks at 1, 10 and 100 W per litre, and the operating point sits halfway between 10 and 100. The flask's walls can remove up to 50 W per litre. The plan is a tank of the same shape with every length 10 times larger.
>
> 1. How much heat is made per litre?
> 2. Can the tank remove it, using the same coolant and temperatures?

> [!check]- Answer & Why
>
> 1. The axis multiplies, so the reading is $10 \times 3.16 \approx 32$ W per litre.
> 2. Wall area grows by $10^2 = 100$. Volume has three directions, so it grows by $10^3 = 1{,}000$. Wall area per litre falls to one tenth, so cooling is about **5 W per litre**.
>
> Heat is made far faster than it is removed (32 against 5). The temperature rises, the reaction speeds up, and it can run away. [Inference] This assumes each square metre of tank wall removes heat as well as the flask wall did.

### Novel Transfer Challenge

> [!question] The blocked-in pipe  
> A steel pipe section is completely full of liquid solvent, with no gas space, and shut between two closed valves. It was isolated on a cool morning at 25 °C. By afternoon it is at 45 °C and its gauge reads 4 MPa.
>
> A flat end plate is held by 8 bolts, each with a cross-section of 113 mm². The pressure acts on a circle 100 mm across. A mechanic plans to loosen two bolts "to let it hiss out".
>
> 1. Explain how sunshine produced the pressure.
> 2. Find the force on the plate and the average load per area that this force puts on the bolts.
> 3. Why is the plan dangerous, and what should happen instead?

> [!check]- Answer & Why  
> **1. Atoms to force.** Warming makes the particles move more, and the liquid needs more room. It expands more than the steel around it, and the closed valves give it nowhere to go. Restrained expansion becomes pressure. The change is only 298 K to 318 K, but restraint can turn a small change into a large force.
>
> **2. Force and load per area.**
>
> - Area under pressure $= \pi \times 50^2 \approx 7{,}850$ mm².
> - Force $= 4 \times 7{,}850 \approx 31{,}400$ N, about the weight of 3.1 tonnes.
> - Each bolt's share $= 31{,}400 / 8 \approx 3{,}900$ N.
> - Added load per area $= 3{,}900 / 113 \approx 35$ MPa.
>
> This is a simplified average. It leaves out the load from tightening the bolts, assumes equal sharing, and ignores the smaller area at the threads.
>
> **3. Why the plan fails.**
>
> - Loosening two bolts changes how the load is shared and can tilt the plate, so some bolts carry more than the average.
> - The seal can open suddenly and spray flammable, possibly toxic, liquid at the mechanic.
> - The spray and its vapor can meet an ignition source.
>
> **Instead:** stop the job and keep people clear. Follow the site's isolation and permit procedure, relieve the pressure through a proper drain or relief route, and confirm zero pressure before touching any bolt. For the longer term, a trapped liquid section may need a thermal relief device.
>
> **The chain:** heat → expansion → restraint → pressure × area → bolt load → release event.


# Bend or Snap: What a Material Limit Is

## Broken Below the Limit: A Split Tanker, a Jetliner and a Paperclip

## Broken Below the Limit: A Split Tanker, a Jetliner and a Paperclip

### Advance Organizer

This course is about judging failures you have never seen: a snapped part, a manufacturing choice, an accident report. The first job is to **sort** a breakage before trying to explain it.

In this unit you sort any breakage with two questions:

1. Was the part asked to carry more than it was meant to?
2. Did it give a warning before it broke?

You will not yet be able to explain *why* every part broke. Knowing exactly what is still unexplained is part of the skill. Here, "broke" means cracked through or came apart.

> [!question] Entry Prediction  
> A brand-new steel tanker is tied up at its dock in calm water. No storm, no collision. With a loud bang, it splits nearly in half.
>
> Which do you bet on? Write down your choice and one reason.
>
> - **A.** Something pushed on it harder than it was built to take.
> - **B.** The push was within what it was built for, and something else was wrong.
> - **C.** This cannot happen to a ship in calm water.

> [!check]- Answer & Why  
> **B.** This happened to the tanker *Schenectady* in 1943. Waves at sea would have asked far more of the hull than a quiet dock did.
>
> If you chose A, you used a very natural rule: "it broke, so it was overloaded." This unit shows where that rule fails.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Three concrete breakages

**The tanker.** On 16 January 1943, the *Schenectady* had just finished its trial runs and was back at its dock in Portland, Oregon. On a cold night, its deck and sides cracked open. Later investigation pointed to a combination of causes: flaws in the welding (joining steel by melting the edges together), a sharp corner in the structure, and a steel that cracked much more readily in the cold.

**The jetliner.** A high-flying passenger cabin is **pressurised**: air is pumped in, so it pushes outward on the metal skin. Designers of the de Havilland Comet aimed for a cabin that could survive about 2.5 times its normal pressure. On 10 January 1954, a Comet broke apart in flight near the island of Elba, killing all 35 people aboard. It had made about 1,290 pressurised flights. Investigators concluded that a crack had grown in the cabin skin with repeated pressurising until the cabin burst at ordinary pressure.

**The paperclip.** Open one out and bend the same spot back and forth until it parts. It survives the first bend, and then breaks after some number of repeats. (The broken ends are sharp, so bend it away from your eyes.)

> [!question] Predict before reading on  
> A paperclip survives one bend and breaks on a later, identical one. Is that a breakage under a load *smaller than the clip was meant for*?

> [!check]- Answer & Why  
> **No.** A paperclip is meant to flex gently around a few sheets and spring back. Forcing it fully back and forth asks far more than that.
>
> What it does show is something different: **a load that a part survives once can still break it when repeated.** "Didn't break the first time" and "within what it was built for" are two separate claims.

#### Step 2: Two terms, then a picture

**Design load:** the largest load a part is *meant* to carry in use. A load may be a force in newtons or a pressure.

The design load is normally *not* the breaking load. Designers aim for parts that can carry more than the design load, leaving a margin. (Some engineering rulebooks use "design load" with a margin already multiplied in, so check what a report means.)

**Failure below the design load:** the part breaks while carrying its design load or less.

The sketch below tracks two different things over time: what the part is being **asked** to carry, and what this particular part **can** carry that day.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 310" role="img" aria-label="Two schematic graphs of load over time. On the left, the actual load rises past the design load until it meets what the part can carry. On the right, repeated loads stay under the design load while what the part can carry falls until the two meet." style="max-width:100%;font-family:sans-serif">  
<rect width="640" height="310" fill="`#ffffff`" />  
<text x="320" y="20" font-size="14" text-anchor="middle" fill="`#111827`">Two routes to a break (svg_diagram)</text>  
<text x="165" y="45" font-size="13" text-anchor="middle" fill="`#111827`">Overload</text>  
<text x="485" y="45" font-size="13" text-anchor="middle" fill="`#111827`">Below the design load</text>  
<path d="M30 55 V230 H300 M350 55 V230 H620" stroke="`#6b7280`" stroke-width="1.5" fill="none" />  
<path d="M30 120 H300 M350 120 H620" stroke="`#b45309`" stroke-width="2" stroke-dasharray="7 5" fill="none" />  
<path d="M30 75 H240" stroke="`#111827`" stroke-width="3" fill="none" />  
<path d="M40 222 L240 75" stroke="`#1d4ed8`" stroke-width="3" fill="none" />  
<path d="M350 75 H400 C470 78 535 112 580 160" stroke="`#111827`" stroke-width="3" fill="none" />  
<path d="M360 222 L380 160 L400 222 L420 160 L440 222 L460 160 L480 222 L500 160 L520 222 L540 160 L560 222 L580 160" stroke="`#1d4ed8`" stroke-width="2.5" fill="none" />  
<text x="240" y="82" font-size="24" text-anchor="middle" fill="`#b91c1c`">✖</text>  
<text x="580" y="168" font-size="24" text-anchor="middle" fill="`#b91c1c`">✖</text>  
<text x="165" y="247" font-size="12" text-anchor="middle" fill="`#374151`">time →</text>  
<text x="485" y="247" font-size="12" text-anchor="middle" fill="`#374151`">time (repeats) →</text>  
<path d="M40 280 H75" stroke="`#111827`" stroke-width="3" />  
<text x="82" y="284" font-size="12" fill="`#111827`">can carry today</text>  
<path d="M235 280 H270" stroke="`#b45309`" stroke-width="2" stroke-dasharray="7 5" />  
<text x="277" y="284" font-size="12" fill="`#111827`">design load</text>  
<path d="M420 280 H455" stroke="`#1d4ed8`" stroke-width="3" />  
<text x="462" y="284" font-size="12" fill="`#111827`">actual load</text>  
</svg>

In the right-hand picture, the loads never get bigger. **The part gets weaker** until an ordinary load is enough. The black line could also start low (a flaw from the first day) or drop suddenly (a cold night).

#### Step 3: The abstract rule

Call the load right now $F_{\text{now}}$, what this part can carry today $F_{\text{today}}$, and the design load $F_{\text{design}}$.

A part breaks when

$$
F_{\text{now}} > F_{\text{today}}
$$

Breaking therefore tells you the load beat **today's part**. It does not tell you the load beat the **design**. If $F_{\text{now}} \le F_{\text{design}}$ and the part still broke, then

$$
F_{\text{today}} < F_{\text{now}} \le F_{\text{design}}
$$

So the part could not do what it was meant to do. That is the thing you must explain.

#### Step 4: The second sort, warning or no warning

- A **warning-giving** (announced) failure shows a sign that **changes as the break approaches** and appears **early enough to act**. Examples are growing sag, spreading fraying, or a lengthening crack.
- A **sudden** failure breaks with no such sign noticed in time.

The danger of a sudden break is that stored energy or pressure can be released before anyone can step back, unload the part or shut it down.

```mermaid
flowchart TD
    A["A part broke"] --> B{"Load at the break,<br/>compared with design load?"}
    B -->|"Above"| C["Overload"]
    B -->|"At or below"| D["Failure below design load"]
    B -->|"Not reported"| E["Load sort unknown"]
    C --> F{"Changing sign,<br/>early enough to act?"}
    D --> F
    E --> F
    F -->|"Yes"| G["Announced"]
    F -->|"No"| H["Sudden"]
    F -->|"Not reported"| I["Warning unknown"]
    G --> J["State what is still unexplained"]
    H --> J
    I --> J
```

---

### First-Principles Mechanism & Misconceptions

#### Why the two questions are separate

The **load question** is about a comparison of sizes: what was asked against what was meant. The **warning question** is about what happens over time: whether the approach to breaking shows. Knowing one answer does not give you the other, so all four combinations exist.

A design load is a promise with conditions attached. It assumes a part made as intended, used as intended, in the expected surroundings. A failure below it points you to check those conditions:

| What to check | Question to ask |
| --- | --- |
| The part as made | Was there a flaw from the start? |
| Surroundings | Was it unusually cold, hot or corrosive (eating away the material)? |
| History | Had it been loaded over and over, or damaged earlier? |
| The design itself | Did the designer's calculation or test miss something? |

These are **leads, not conclusions**. A report has to supply evidence before you pick one.

#### Boundary conditions

- **Find the load that was really on the part.** A weight hanging still pulls with about $9.8$ N per kilogram. A jerk or a drop can pull much harder than that.
- **Above the design load does not mean instant breaking.** The margin may hold it for a while, or for good.
- **A sign that never changes is not a warning.** A paperclip looks bent on the first repeat and on the tenth, so the bend does not tell you the end is near.
- **Hidden is different from absent.** The Comet's crew got no warning, so for them it was sudden. A crack that was growing might still be found by a close enough inspection.

#### Misconception: "If it broke, it must have been loaded past what it was built for"

> [!question] Predict → then check  
> A report says: "The cabin burst in flight. Therefore the pressure inside must have exceeded what the cabin was designed for." Is the "therefore" justified?

> [!check]- Answer & Why  
> **Predict:** The tempting answer is yes, because strong things should not break under gentle loads.
>
> **Refute:** The Comet cabins were meant to withstand far more than normal pressure, yet investigators found that a cabin had burst at normal pressure. The load did not rise. The cabin's ability to hold it had fallen.
>
> **Repair:** "It broke" proves only $F_{\text{now}} > F_{\text{today}}$. To claim overload, you need separate evidence that $F_{\text{now}} > F_{\text{design}}$.
>
> **Why it matters:** If you wrongly blame overload, the fix is "don't load it so much". The weakened part stays in service and can break again under an allowed load.

---

### Contrasting Cases

#### All four combinations

|  | **Announced** | **Sudden** |
| --- | --- | --- |
| **Overload** | A shelf stacked past its limit sags more each day, then collapses | A stick of chalk is stepped on and snaps |
| **Below design load** | A bag strap frays thread by thread, then parts under its usual books | The tanker; the jetliner |

**Non-example.** You use a broom handle to lever up a heavy rock, and it snaps. Your push may have felt ordinary, but the handle was meant for sweeping. The lever use asked far more of it, so this is **not** a failure below the design load.

#### What each opening puzzle leaves open

| Case | Load sort | Warning sort | Still unexplained |
| --- | --- | --- | --- |
| Tanker | Below design load | Sudden | Why could cold and a bad spot let a crack run across so much of a ship? |
| Jetliner | Below design load | Sudden to those aboard | How can a load survived once become deadly after many repeats? |
| Paperclip | Overload (beyond intended use) | Usually little clear warning | What changes inside the wire with each bend? |

#### Worked example: a lifting strap

> **Report:** A strap with a design load of 5,000 N parted while slowly lifting a 400 kg crate. A worker had noticed broken fibres a few days earlier, and more of them the next day.

1. **Put both loads in the same unit.** $400 \times 9.8 = 3{,}920$ N. *Why:* kilograms cannot be compared directly with a design load in newtons.
2. **Check for extra force.** The lift was slow, so the pull was close to the weight. *Why:* a jerk could have pushed the real load much higher.
3. **Compare.** $3{,}920 < 5{,}000$, so this is a **failure below the design load**. *Why:* the strap was meant to manage this lift.
4. **Look for a changing sign with time to act.** The broken fibres increased over days, so the failure was **announced**. *Why:* the warning existed even though it was not acted on.
5. **State the gap.** We do not know what damaged the fibres, or how much load the damaged strap could still carry.

#### Faded example: your turn

> [!question] A warehouse shelf  
> A shelf has a design load of 2,000 N. Workers put 30 boxes of 9 kg each on it. Over a week it sagged visibly more each day, then collapsed.
>
> 1. Total force = ______
> 2. Load sort = ______ because ______
> 3. Warning sort = ______ because ______
> 4. Still unexplained: ______

> [!check]- Answer & Why
>
> 1. $30 \times 9 = 270$ kg, and $270 \times 9.8 = 2{,}646$ N.
> 2. **Overload**, because $2{,}646 > 2{,}000$. The boxes rest still, so their weight is the load.
> 3. **Announced**, because the sag grew over days, leaving time to unload.
> 4. Why did it hold for a week before giving way? The margin explains why it need not break at once, but not what was slowly changing.

---

### Exit Check (Unassisted Production)

Answer each one from memory before opening it.

> [!question] 1. Mechanism recall  
> Explain how a part can break under a load smaller than its design load. Give two different ways this can come about.

> [!check]- Answer & Why  
> A part breaks when the load exceeds what **that part can carry at that time**. This can fall below the design load.
>
> Any two of these work: a flaw from manufacture, damage, repeated loading, unexpected surroundings such as cold or corrosion, or a mistake in the design itself.
>
> A full answer separates what the part was *meant* to carry from what it *could* carry.

> [!question] 2. Discrimination  
> Sort each report on both questions.
>
> - **a.** A tow rope with a design load of 8,000 N snapped during a pull measured at 12,000 N. People watching closely saw no change beforehand.
> - **b.** A balcony rail meant to take a 1,000 N lean gave way under a lean of about 300 N. It had been getting looser and creakier for a month.
> - **c.** A bicycle pedal arm snapped during a gentle flat-road ride. The rider had noticed nothing.
> - **d.** A bracket was found broken on Monday morning.

> [!check]- Answer & Why
>
> - **a. Overload, sudden.** The measured pull exceeds the design load, and no sign appeared.
> - **b. Below design load, announced.** The load was small, and the worsening looseness gave time to act.
> - **c. Below design load, sudden.** This assumes a gentle ride is within what a pedal arm is meant for, which is reasonable. "Noticed nothing" does not prove there was no crack to find.
> - **d. Neither can be sorted.** No load and no history are given. "Broken" alone is not evidence of overload.

> [!question] 3. Novel transfer  
> A compressed-air tank is designed for a gauge pressure of 10 units. It burst while the gauge read 7. No one saw anything unusual beforehand. The draft report says: "The operator must have overfilled it."
>
> Judge that conclusion. Sort the failure, and say what you would check.

> [!check]- Answer & Why  
> **The conclusion is not supported.** If the reading is right, this was a **sudden failure below the design load**.
>
> First check that the gauge was accurate, since a faulty gauge would undo the comparison. Then look for flaws, rust inside the tank, earlier damage, the number of times it had been filled and emptied, and possible design errors.
>
> What remains unexplained is why this tank could no longer hold a pressure below its design value. Blaming overfilling could leave similar weakened tanks in service.

> [!question] 4. Spiral link: load per area  
> A strap has 30 mm² of sound cross-section (the cut face you would see if you sliced across it). Its design load is 900 N. Wear reduces the sound area to 10 mm², and the strap is then loaded with 600 N.
>
> Find the load per area for (i) the sound strap at its design load and (ii) the worn strap at 600 N. What does this show?

> [!check]- Answer & Why  
> (i) $900 / 30 = 30$ N/mm² $= 30$ MPa.
>
> (ii) $600 / 10 = 60$ MPa.
>
> The worn strap carries **less total force** than the design load, but **twice the load per area** the sound strap was meant to see. This is one concrete way a part can be in danger below its design load. It uses the idea from "Why a Stiletto Dents the Floor": less area under the same force means more load on each square millimetre.

---

### Retention Anchors

**Primitives**

- **Design load:** the largest load a part is meant to carry in use.
- **Failure below the design load:** a break at or under that load.
- **Announced vs. sudden:** whether a changing sign appeared early enough to act.

**Causal edges**

- Load now exceeds what the part can carry today → it breaks.
- Flaws, damage, repeats or harsh surroundings → the part may carry less than intended.
- No usable warning → no chance to unload or get clear.

**Misconception refuted**

- ~~"It broke, so it was overloaded."~~ Breaking shows the load beat **that part on that day**. Overload needs its own evidence.

**The three-line habit:** compare the loads, look for a warning, then state what you still cannot explain.

**Next:** *Pulling a Bar* starts building the measurements that let you compare how parts of different sizes and materials respond to loads.

## Pulling a Bar: Stress, Strain and Stiffness

## Pulling a Bar: Stress, Strain and Stiffness

### Advance Organizer

**Where you are:** Chapter 1 asks what a material limit is. The last unit showed parts breaking when they seemed to be within their limits. Before you can judge any limit, you need numbers that describe the **material**, whatever the size of the part.

**What you already have:**

- **Load shared over area:** the same force on a smaller area gives a larger load on each mm².
- **Reading a curve:** the slope of a straight line is its rise divided by its run.
- **Broken below the limit:** a part can fail under a load below what it was designed to take.

**Problem solved here:** you test a short rod in a workshop and want to predict how far a long, thick one will stretch on site.

> [!question] Entry Prediction  
> Two rods have the same size and carry the same modest pull. One is ordinary steel. The other is a special steel that can take five times as much before it breaks. Both spring back when unloaded.
>
> Does the special steel stretch about one fifth as much, the same amount, or more? Commit to an answer and a reason.

> [!check]- Answer & Why  
> **About the same amount.** How much load a material survives and how much it stretches under a smaller load are separate properties. Both steels are mostly iron, so the pull is stretching much the same iron-to-iron atomic "springs". The rest of this unit turns that into numbers.

### Concrete-to-Abstract Model

#### A sagging canopy

Picture a canopy over a loading bay, held up by steel **tie rods** (rods that support something by being pulled). Nothing snaps, but the rods stretch, the outer edge drops, and rainwater runs toward the building instead of away. The design has failed even though nothing broke.

So how far does a rod stretch? Suppose you pull three rods of the same steel with the same 10,000 N:

| Rod | Original length | Cross-sectional area | Measured stretch |
| --- | --- | --- | --- |
| A | 1,000 mm | 100 mm² | 0.50 mm |
| B | 2,000 mm | 100 mm² | 1.00 mm |
| C | 1,000 mm | 200 mm² | 0.25 mm |

- **Twice the length, twice the stretch.** Every millimetre of rod stretches a little, and B has twice as many millimetres.
- **Twice the area, half the stretch.** C has twice as many atomic springs side by side to share the force.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 190" role="img" aria-label="A bar fixed at the left and pulled to the right, showing original length, stretch, force and cross-sectional area" style="max-width:100%;height:auto;color:inherit">  
<title>A bar in tension (svg_diagram)</title>  
<line x1="40" y1="30" x2="40" y2="120" stroke="currentColor" stroke-width="6" />  
<rect x="43" y="55" width="260" height="40" fill="none" stroke="currentColor" stroke-width="2" />  
<rect x="303" y="55" width="40" height="40" fill="none" stroke="currentColor" stroke-width="2" stroke-dasharray="5 4" />  
<line x1="180" y1="55" x2="180" y2="95" stroke="currentColor" stroke-width="5" />  
<text x="180" y="44" text-anchor="middle" font-size="13" fill="currentColor">cut face: area A</text>  
<line x1="345" y1="75" x2="420" y2="75" stroke="currentColor" stroke-width="3" />  
<polygon points="432,75 418,68 418,82" fill="currentColor" />  
<text x="440" y="80" font-size="15" fill="currentColor">F</text>  
<line x1="43" y1="125" x2="303" y2="125" stroke="currentColor" />  
<line x1="43" y1="118" x2="43" y2="132" stroke="currentColor" />  
<line x1="303" y1="118" x2="303" y2="132" stroke="currentColor" />  
<line x1="343" y1="118" x2="343" y2="132" stroke="currentColor" />  
<line x1="303" y1="125" x2="343" y2="125" stroke="currentColor" stroke-dasharray="4 3" />  
<text x="173" y="146" text-anchor="middle" font-size="13" fill="currentColor">original length L₀</text>  
<text x="323" y="146" text-anchor="middle" font-size="13" fill="currentColor">stretch ΔL</text>  
<text x="240" y="178" text-anchor="middle" font-size="12" fill="currentColor">Stretch is hugely exaggerated</text>  
</svg>

#### Removing the size of the rod

**Stress** is the force divided by the cross-sectional area that carries it. It is written $\sigma$ ("sigma"):

$$
\sigma = \frac{F}{A}
$$

It is the load-per-area arithmetic from the stiletto unit, now applied *inside* the bar, across an imaginary cut. The unit is MPa, which means N/mm².

**Strain** is the stretch divided by the original length. It is written $\varepsilon$ ("epsilon"), and $\Delta L$ means "change in length":

$$
\varepsilon = \frac{\Delta L}{L_0}
$$

Millimetres divided by millimetres cancel, so strain has no unit. A strain of 0.001 means each millimetre grew by 0.001 mm, or 0.1%.

Now redo the table:

| Rod | Stress $F/A$ | Strain $\Delta L/L_0$ | Stress ÷ strain |
| --- | --- | --- | --- |
| A | 100 MPa | 0.0005 | 200,000 MPa |
| B | 100 MPa | 0.0005 | 200,000 MPa |
| C | 50 MPa | 0.00025 | 200,000 MPa |

#### The invariant: stiffness

The last column does not change. It is the **elastic modulus**, written $E$, the measure of a material's **stiffness**. "Elastic" means the part springs back to its original length when unloaded.

$$
E = \frac{\sigma}{\varepsilon}
$$

On a graph of stress against strain, $E$ is the slope of the straight part that starts at zero.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 300" role="img" aria-label="Stress against strain: the steel line is much steeper than the aluminium line" style="max-width:100%;height:auto;color:inherit">  
<title>Stiffness is the slope (svg_diagram)</title>  
<line x1="70" y1="250" x2="400" y2="250" stroke="currentColor" />  
<line x1="70" y1="250" x2="70" y2="30" stroke="currentColor" />  
<line x1="70" y1="250" x2="370" y2="50" stroke="currentColor" stroke-width="3" />  
<line x1="70" y1="250" x2="370" y2="180" stroke="currentColor" stroke-width="3" stroke-dasharray="7 4" />  
<polyline points="220,150 370,150 370,50" fill="none" stroke="currentColor" stroke-dasharray="3 3" />  
<text x="295" y="166" text-anchor="middle" font-size="12" fill="currentColor">run 0.0005</text>  
<text x="378" y="104" font-size="12" fill="currentColor">rise 100 MPa</text>  
<text x="370" y="42" text-anchor="middle" font-size="13" fill="currentColor">steel</text>  
<text x="378" y="184" font-size="13" fill="currentColor">aluminium</text>  
<text x="62" y="54" text-anchor="end" font-size="12" fill="currentColor">200</text>  
<text x="62" y="254" text-anchor="end" font-size="12" fill="currentColor">0</text>  
<text x="370" y="266" text-anchor="middle" font-size="12" fill="currentColor">0.001</text>  
<text x="220" y="286" text-anchor="middle" font-size="13" fill="currentColor">strain (no unit)</text>  
<text x="76" y="24" font-size="13" fill="currentColor">stress (MPa)</text>  
</svg>

For steel, rise over run is $100 / 0.0005 = 200{,}000$ MPa. Because such numbers are large, they are usually given in **GPa** (gigapascals), where 1 GPa = 1,000 MPa.

| Material | Typical $E$ (rounded) |
| --- | --- |
| Steel | 200 GPa |
| Copper | 120 GPa |
| Aluminium | 70 GPa |
| Window glass | 70 GPa |
| Nylon fishing line | 3 GPa |

The chain for predicting a stretch is:

```mermaid
flowchart LR
    F["Force F"] --> S["Stress = F ÷ A"]
    A["Area A"] --> S
    S --> EPS["Strain = stress ÷ E"]
    MOD["Material stiffness E"] --> EPS
    EPS --> D["Stretch = strain × L₀"]
    L["Original length L₀"] --> D
```

**Boundary condition:** $E$ works only on the straight part of the graph. Push far enough and the line bends or the part breaks. The next unit deals with that edge.

### Worked → Faded Practice + Misconception Repair

#### Worked example: a steel tie rod

A round steel rod, 16 mm in diameter and 3 m long, carries 30 kN (kilonewtons; 1 kN = 1,000 N). Test data show its graph is straight up to at least 200 MPa. $E = 200$ GPa. How far does it stretch?

**Step 1: Match the units.** $F = 30{,}000$ N, $L_0 = 3{,}000$ mm, $E = 200{,}000$ MPa.  
*Why:* using N and mm throughout makes stress come out in MPa.

**Step 2: Find the area.**

$$
A = \pi \times 8^2 = 201.1 \text{ mm}^2
$$

*Why:* the circle formula uses the radius, which is half the 16 mm diameter.

**Step 3: Find the stress.**

$$
\sigma = \frac{30{,}000}{201.1} = 149.2 \text{ MPa}
$$

*Why:* this is what each mm² of the steel experiences. It is below 200 MPa, so $E$ may be used.

**Step 4: Find the strain.**

$$
\varepsilon = \frac{149.2}{200{,}000} = 0.000746
$$

*Why:* rearranging $E = \sigma/\varepsilon$ gives the fraction by which each millimetre grows.

**Step 5: Scale up to the whole length.**

$$
\Delta L = 0.000746 \times 3{,}000 = 2.24 \text{ mm}
$$

*Why:* all 3,000 mm stretch by that same fraction.

#### Faded practice: swap in aluminium

> [!question] Complete the missing steps  
> Use the same size of rod and the same 30 kN, but in aluminium ($E = 70$ GPa), with a graph that is straight to at least 200 MPa.
>
> 1. Area = 201.1 mm² (given).
> 2. Stress = ?
> 3. Strain = ?
> 4. Stretch = ?
> 5. What diameter would the aluminium rod need to stretch only as much as the steel one?

> [!check]- Answer & Why  
> 2. **149.2 MPa.** Stress depends only on force and area, so changing the material does not change it.  
> 3. $149.2 / 70{,}000 =$ **0.00213**. The less stiff material strains more at the same stress.  
> 4. $0.00213 \times 3{,}000 =$ **6.39 mm**, about 2.9 times the steel stretch, matching $200/70$.  
> 5. The area must be $200/70 = 2.86$ times larger. Area grows with diameter squared, so diameter grows with the square root: $16 \times \sqrt{2.86} =$ **27.0 mm**. A less stiff material can still make an equally stiff *part* if the part is thicker.

#### Misconception repair: "stiffer means stronger"

It does not. Here "stronger" means able to take more stress before breaking. The values below are rounded and typical, and real products vary. Glass in particular depends heavily on surface scratches.

| Material | Stiffness $E$ | Rough breaking stress |
| --- | --- | --- |
| Window glass | 70 GPa | 50 MPa |
| Nylon fishing line | 3 GPa | 700 MPa |
| Ordinary structural steel | 200 GPa | 400 MPa |
| Piano wire (steel) | 200 GPa | 2,000 MPa |

- **Glass against nylon:** glass is over 20 times stiffer, yet the fishing line takes far more stress before breaking.
- **Steel against steel:** the stiffness is the same, but the breaking stress differs about fivefold.

**Stiffness** answers "how much does it stretch under this stress?" **Strength** answers "how much stress can it take?" The slope of the straight part does not tell you the second answer.

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> Why can a test on a short, thin rod predict the stretch of a 20 m, thick rod of the same material? Use the words *stress*, *strain* and *stiffness*.

> [!check]- Answer & Why  
> Dividing force by area gives **stress**, which removes the effect of thickness. Dividing stretch by original length gives **strain**, which removes the effect of length. Their ratio is the **stiffness** $E$, which belongs to the material. For the 20 m rod, calculate its stress, divide by $E$ to get strain, then multiply by 20,000 mm. This holds only while the stress stays on the straight part of the graph.

> [!question] Judge a proposed fix  
> An ordinary steel hanger rod is 12 mm in diameter and 4 m long, and carries 15 kN. It must stretch no more than 2 mm. Assume both steels below have $E = 200$ GPa and straight graphs to at least 200 MPa.
>
> - **Fix 1:** same size, in a steel five times as strong.
> - **Fix 2:** ordinary steel, 14 mm in diameter.
>
> Which fix meets the requirement? What does your calculation *not* tell you?

> [!check]- Answer & Why  
> **Current rod and Fix 1:** $A = 113.1$ mm², $\sigma = 132.6$ MPa, $\varepsilon = 0.000663$, $\Delta L = 2.65$ mm. Fix 1 changes none of the inputs (force, area, length or $E$), so it **fails**. The extra strength buys no reduction in stretch.
>
> **Fix 2:** $A = 153.9$ mm², $\sigma = 97.4$ MPa, $\varepsilon = 0.000487$, $\Delta L = 1.95$ mm. It **passes**, though with little to spare.
>
> **What is not settled:** this checks stretch only. It does not show that the end fittings will hold, or how the rod behaves after damage or many repeated loadings. A stretch limit and a breaking limit need separate checks.

### Retention Anchors

**Core primitives**

- **Stress** $\sigma = F/A$: force per area inside the material, in MPa.
- **Strain** $\varepsilon = \Delta L/L_0$: fractional change in length, with no unit.
- **Elastic modulus** $E = \sigma/\varepsilon$: stiffness, the slope of the straight part.

**Causal edges**

- More force means more stress; more area means less.
- For a given stress, a higher $E$ means less strain.
- For a given strain, a longer part stretches more.
- Combined: $\Delta L = \dfrac{F L_0}{A E}$

**Boundary conditions**

- Use $E$ only where the stress-strain graph is straight.
- $E$ describes the **material**. How much a **part** stretches also depends on its area and length.
- Stiffer does not mean stronger.

## The Point of No Return: Yield, Strength and Ductility

## The Point of No Return: Yield, Strength and Ductility

### Advance Organizer

A steel tie rod (a bar that holds things together by being pulled) is overloaded once. Nothing snaps. The load comes off, and the rod is now 24 mm longer than the drawing says. Is it fine, damaged, or about to break?

**Refresher from "Pulling a Bar":** stress $\sigma$ is force ÷ cross-sectional area, strain $\varepsilon$ is stretch ÷ original length, and on the first straight part of the pull curve $\sigma = E\varepsilon$, where $E$ is the stiffness (elastic modulus).

That unit covered how much a bar gives. This one covers what happens when you keep pulling.

| Question about a part | Property | Status |
| --- | --- | --- |
| How much does it give under load? | Stiffness | Known |
| When does it stop returning fully? | **Yield strength** | New |
| What is the most it can carry in a pull? | **Tensile strength** | New |
| How much permanent stretch can it take before breaking? | **Ductility** | New |

### Entry Prediction

> [!question] Commit before reading on  
> A steel bar starts at 500 mm. It begins to stay stretched above 250 MPa, and the most it can take is 400 MPa. You pull it to 330 MPa, where it measures 525 mm, then release it. What is its length?
>
> - A. Exactly 500 mm
> - B. Exactly 525 mm
> - C. Between 500 mm and 525 mm
> - D. There is nothing to release, because it has broken

> [!check]- Answer & Why  
> **C.** It springs back a little (to about 524.2 mm) but keeps most of the stretch.
>
> - **A** assumes every stretch is reversible. That holds only below the yield point.
> - **B** forgets that the bar is still partly acting like a spring while loaded.
> - **D** confuses "started to deform permanently" with "broke". The bar is below its 400 MPa maximum.

### Intuition to Formalism (Concreteness Fading)

#### Start with a paperclip

Flex one arm of a paperclip slightly and let go: it returns. Bend it far and let go: it eases back a little but stays bent. It has not broken. So there are at least two different events, **staying deformed** and **coming apart**.

A pull-test machine measures this properly. It grips a bar, stretches it slowly, and records force and stretch. Dividing by the original area and original length gives the stress–strain curve.

#### The picture

The curve below is for **Steel S**, an illustrative structural steel with a simplified shape. The strain axis is deliberately not to scale, so the tiny first region is visible.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 420" width="100%" role="img" font-family="sans-serif" font-size="12">  
<title>Pull-test curve with yield, tensile strength, break and an unloading path (svg_diagram)</title>  
<text x="320" y="20" text-anchor="middle" font-size="14" fill="currentColor">Pull-test curve, Steel S (svg_diagram)</text>  
<line x1="70" y1="340" x2="610" y2="340" stroke="currentColor" />  
<line x1="70" y1="340" x2="70" y2="40" stroke="currentColor" />  
<text x="62" y="74" text-anchor="end" fill="currentColor">400</text>  
<text x="62" y="175" text-anchor="end" fill="currentColor">250</text>  
<text x="62" y="344" text-anchor="end" fill="currentColor">0</text>  
<line x1="70" y1="70" x2="440" y2="70" stroke="currentColor" stroke-opacity="0.25" stroke-dasharray="3 4" />  
<line x1="70" y1="171" x2="130" y2="171" stroke="currentColor" stroke-opacity="0.25" stroke-dasharray="3 4" />  
<line x1="130" y1="171" x2="130" y2="392" stroke="currentColor" stroke-opacity="0.35" stroke-dasharray="4 4" />  
<line x1="440" y1="70" x2="440" y2="392" stroke="currentColor" stroke-opacity="0.35" stroke-dasharray="4 4" />  
<line x1="570" y1="137" x2="570" y2="392" stroke="currentColor" stroke-opacity="0.35" stroke-dasharray="4 4" />  
<path d="M70,340 L130,171 L190,171 C250,105 340,70 440,70 C495,70 540,100 570,137" fill="none" stroke="`#3b82f6`" stroke-width="3" />  
<line x1="252" y1="120" x2="174" y2="340" stroke="`#f59e0b`" stroke-width="2.5" stroke-dasharray="7 5" />  
<circle cx="130" cy="171" r="5" fill="`#3b82f6`" />  
<circle cx="252" cy="120" r="5" fill="`#f59e0b`" />  
<circle cx="440" cy="70" r="5" fill="`#3b82f6`" />  
<path d="M563,130 L577,144 M577,130 L563,144" stroke="`#ef4444`" stroke-width="3" />  
<text x="137" y="191" fill="currentColor">Y: yield 250</text>  
<text x="263" y="137" fill="currentColor">P: release here</text>  
<text x="440" y="56" text-anchor="middle" fill="currentColor">U: tensile strength 400</text>  
<text x="578" y="122" text-anchor="middle" fill="currentColor">F: breaks</text>  
<text x="212" y="270" fill="currentColor">release path, parallel</text>  
<text x="212" y="285" fill="currentColor">to the first straight line</text>  
<text x="180" y="332" fill="currentColor">bar ends here</text>  
<text x="100" y="368" text-anchor="middle" fill="currentColor">springs</text>  
<text x="100" y="384" text-anchor="middle" fill="currentColor">back</text>  
<text x="285" y="376" text-anchor="middle" fill="currentColor">stays longer, thins evenly</text>  
<text x="505" y="376" text-anchor="middle" fill="currentColor">neck grows</text>  
<text x="340" y="412" text-anchor="middle" fill="currentColor">strain (not to scale)</text>  
<text transform="translate(20,235) rotate(-90)" text-anchor="middle" fill="currentColor">stress (MPa)</text>  
</svg>

| Point on Steel S | Strain while loaded | Stress (MPa) |
| --- | --- | --- |
| Y | 0.125% | 250 |
| End of the flat step | about 1.5% | 250 |
| P | 5% | 330 |
| Further along | 10% | 370 |
| U | 20% | 400 |
| F | 30% | 300 |

Use $E = 200{,}000$ MPa for Steel S.

#### Name the three ideas

- **Yield strength** ($\sigma_y$): the stress at which the material starts to keep some of its stretch. Below it, behavior is **elastic** (it springs back). Above it, some stretch is **permanent**.
- **Tensile strength:** the highest stress on the curve, calculated with the *original* area. Here the bar starts to **neck**: one short section thins much faster than the rest.
- **Ductility:** how much permanent stretch the material takes before it breaks. It is usually given as percent elongation:

$$
\text{elongation} = \frac{L_{\text{after break}} - L_0}{L_0}\times 100\%
$$

$L_0$ is the original length of the marked section being measured. The broken pieces are fitted back together to measure the final length.

Yield and tensile strength are **stresses**. Ductility is a **stretch**.

#### Worked example: one bar, four moments

A Steel S bar has $L_0 = 500$ mm and cross-sectional area $100\ \text{mm}^2$.

**1. Pull to 0.1% strain, then release.**

- 0.1% is below the yield strain of 0.125%, so we are on the straight line.
- $\sigma = 200{,}000 \times 0.001 = 200$ MPa. The force is $200 \times 100 = 20{,}000$ N.
- It stretched 0.5 mm and returns to **500 mm**, because it never passed yield.

**2. Pull to 5% strain (point P), then release.**

- Under load it is $500 \times 1.05 = 525$ mm, at 330 MPa (force 33 kN).
- On release it gives back only the spring part, $\sigma/E = 330/200{,}000 = 0.00165$.
- We subtract that from the total: $0.05 - 0.00165 = 0.04835$ is permanent.
- Permanent stretch is $0.04835 \times 500 \approx 24.2$ mm, so the length is **524.2 mm**.

**3. Find the largest force the bar can take.**

- We use the peak stress, not the yield stress: $400 \times 100 = 40{,}000$ N $= 40$ kN.
- Yielding began much earlier, at $250 \times 100 = 25$ kN.

**4. Pull until it breaks.**

- The fitted pieces measure 649 mm.
- Elongation is $(649 - 500)/500 = 29.8\%$. This is the ductility figure, about 30%.

#### Your turn (faded example)

> [!question] Fill in the steps  
> A second Steel S bar has $L_0 = 300$ mm and area $80\ \text{mm}^2$. It is pulled to 10% strain and released. Write down:
>
> 1. Which region of the curve it reached.
> 2. The force at that moment.
> 3. Its length under load.
> 4. Its length after release.

> [!check]- Answer & Why
>
> 1. **Past yield, before the peak.** 10% is above 0.125% and below 20%, so it stays longer and has not necked.
> 2. $370 \times 80 = 29{,}600$ N $= 29.6$ kN, because force = stress × area.
> 3. $300 \times 1.10 = 330$ mm.
> 4. Spring part: $370/200{,}000 = 0.00185$. Permanent strain: $0.10 - 0.00185 = 0.09815$. Length: $300 \times 1.09815 \approx$ **329.4 mm**.
>
> If you got exactly 330 mm, you skipped the spring-back. If you got 300 mm, you treated a yielded bar as elastic.

#### The general rule

Take the **largest** strain the bar has ever had in this pull.

```mermaid
flowchart TD
    A["Largest stretch the bar has had"] --> B{"Reached the break point F?"}
    B -->|Yes| C["Broken"]
    B -->|No| D{"Past the tensile peak U?"}
    D -->|Yes| E["Necked: longer, mostly at one spot"]
    D -->|No| G{"Past the yield point Y?"}
    G -->|Yes| H["Stays longer, thinner all along"]
    G -->|No| I["Springs back"]
```

For any unbroken bar released from stress $\sigma$ at strain $\varepsilon$:

$$
\varepsilon_{\text{permanent}} = \varepsilon - \frac{\sigma}{E}
$$

### First-Principles Mechanism & Misconceptions

#### Why it springs back, and why it stops doing so

Picture atomic bonds as tiny springs. With a small stretch, every bond lengthens slightly and every atom keeps the same neighbors. Release the load and the springs pull everything home.

Past yield, some atoms move far enough to **take up new neighbors**. Old bonds let go and new ones form. The new arrangement is just as settled as the old one, so nothing pulls the atoms back.

Meanwhile, the bonds are still stretched by the load you are applying. Releasing it lets those relax. That is why the release path has the same slope $E$ as the first line: **you recover the spring stretch and keep the rearrangement.**

#### Why a neck appears

A metal bar keeps almost the same volume as it stretches permanently, so longer means thinner. Two effects then compete:

- The metal needs **more stress** to keep stretching (the curve climbs; why it climbs comes later in the course).
- The bar has **less area** to carry the force.

Before the peak, the first effect wins. A spot that gets slightly thin holds out while the rest catches up, so thinning stays even. After the peak it loses, and further stretch piles into the thinnest spot.

The curve falls after U because we divide by the **original** area. The force is dropping, but the stress on the shrunken area inside the neck is still rising.

#### Misconception 1: "It yields when it breaks"

> [!question] Predict  
> A Steel S bar is loaded to 260 MPa, just over its yield strength. Does it snap?

> [!check]- Answer & Why  
> **No.** Yield (250 MPa) and tensile strength (400 MPa) are different stresses. At 260 MPa the bar has begun to keep some stretch, but it can still carry more.
>
> **Repair:** yield answers "will it keep its shape?" Tensile strength answers "will it survive the pull?" Designs that must keep their shape are limited by yield, with a margin below it.

#### Misconception 2: "Take the load off and it's as good as before"

> [!question] Predict  
> A bolt clamping a lid was pulled past yield. You loosen it. Is it the same bolt you installed?

> [!check]- Answer & Why  
> **No.** It is permanently longer and slightly thinner. The paperclip that stays bent shows the same thing.
>
> **Repair:** releasing a load removes only the spring stretch, $\sigma/E$. The rest stays. A part that was meant to stay elastic and did not should be taken out of service and the overload reported.

#### Where the rule has limits

- **No clear yield corner.** Many metals, including aluminum, bend gradually away from the straight line. Engineers draw a line parallel to the first one, starting at 0.2% strain. Where it crosses the curve is the **0.2% offset yield strength**, the stress that leaves 0.2% permanent stretch.
- **Hanging weights.** The testing machine controls stretch, so it can follow the curve down after U. A hanging weight keeps the same force. Once it reaches tensile strength, the neck cannot hold it and the bar runs on to break.
- **Test conditions.** These numbers come from one slow pull on a smooth bar at room temperature. Repeated loading, cold, or a cut in the part can change the outcome.
- **Elongation depends on measured length.** Stretch concentrates in the neck, so compare elongation values only when they use the same kind of test length.

### Contrasting Cases

All values are illustrative. Real values depend on the exact material, and glass varies especially widely.

| Item | $E$ (MPa) | Yield (MPa) | Tensile (MPa) | Elongation | What you see |
| --- | --- | --- | --- | --- | --- |
| Steel S | 200,000 | 250 | 400 | 30% | Long permanent stretch, then neck |
| Aluminum bar | 70,000 | 275 | 310 | 12% | Some permanent stretch, then break |
| Glass rod | 70,000 | none | 50 | about 0% | Straight line, then snap |

A material with very low ductility, like glass, is often called **brittle**.

> [!question] Which is "strongest"?  
> Hang a load that produces 260 MPa on each. Then, on fresh samples, try 350 MPa. What happens?

> [!check]- Answer & Why
>
| Item | 260 MPa | 350 MPa |
| --- | --- | --- |
| Steel S | Stays slightly longer | Stays much longer |
| Aluminum | Springs back | Breaks |
| Glass | Breaks | Breaks |
>
> Aluminum has the higher **yield** strength, so it keeps its shape at 260 MPa. Steel S has the higher **tensile** strength, so it survives 350 MPa. "Stronger" is incomplete until you say which strength. Steel is also far stiffer, which is a third, separate property.

**Non-example: a rubber band.** It stretches to several times its length and then returns. A large stretch is not the same as ductility, which here means stretch that **stays**.

**Fabrication case: pressing a metal sheet into shape.** The press must exceed yield, or the sheet returns flat. It must stay within what the material can stretch, or the sheet tears. The part also springs back by about $\sigma/E$. At the same stress, aluminum springs back nearly three times as much as steel, so the tooling has to bend it further past the target.

**Safety case.** A ductile part often gives warning: it sags, stops fitting, or looks necked before it separates. A low-ductility part gives little or none. The warning helps only if someone notices it and removes the load, and ductile metals can still fail suddenly under other conditions.

### Exit Check (Unassisted Production)

Write each answer before opening it.

> [!question] 1. Mechanism recall  
> From memory, sketch a pull curve and mark yield strength, tensile strength and break. Then explain why a yielded bar springs back only partly.

> [!check]- Answer & Why  
> Your sketch should show a straight rise, a yield point, a climb to a highest point, a fall, and an end. Tensile strength is the **highest** point, not the end.
>
> Under load there are two kinds of stretch: bonds that are lengthened, and atoms that have moved to new neighbors. Releasing the load relaxes the first. Nothing pulls the second back.

> [!question] 2. Discrimination
>
| Material | Yield (MPa) | Tensile (MPa) | Elongation |
| --- | --- | --- | --- |
| M | 500 | 550 | 8% |
| N | 250 | 600 | 40% |
>
> (a) Which keeps its shape at 400 MPa? (b) Which can take the higher pull before breaking? (c) Which allows more permanent stretch before breaking?

> [!check]- Answer & Why
>
> - **(a) M.** 400 is below its yield of 500, but above N's 250.
> - **(b) N.** Its tensile strength is 600.
> - **(c) N.** Its elongation is 40%.
>
> Neither is "better". A spring or precision part needs M's high yield. A part that must be formed deeply, or visibly deform before separating, favors N's ductility.

> [!question] 3. Novel transfer  
> A rod is 1,500 mm long with area $200\ \text{mm}^2$, $E = 200{,}000$ MPa, yield strength 350 MPa and tensile strength 500 MPa. An 80 kN load is hung on it once, stretching it to 3% strain, then removed. A colleague says, "It held, so put it back." Calculate the final length and give your judgment.

> [!check]- Answer & Why
>
> - Stress: $80{,}000 / 200 = 400$ MPa. This is above yield and below tensile strength.
> - Permanent strain: $0.03 - 400/200{,}000 = 0.028$.
> - Permanent stretch: $0.028 \times 1{,}500 = 42$ mm, so the length is **1,542 mm**.
>
> **Judgment: do not put it back.** It did not break, but it is 42 mm longer and thinner than designed. Whatever it connects may now sit in the wrong place. Take it out of service and find out why an 80 kN load reached it. Its yield load was only $350 \times 200 = 70$ kN.

> [!question] 4. Spiral link  
> In "Broken Below the Limit" you met a split tanker, a jetliner and a paperclip. Why does knowing a material's yield and tensile strength not guarantee that such failures cannot happen? Use the paperclip to make your point.

> [!check]- Answer & Why  
> Both strengths come from **one slow pull on a smooth test bar** under set conditions. Real structures can differ.
>
> Bend a paperclip once past yield and it stays in one piece. Bend it back and forth and it breaks, even though no single bend broke it. A one-pull curve does not describe repeated loading.
>
> The tanker and jetliner are warnings of the same kind: a structure can break below its intended limit when its real situation is not the one the limit was measured or calculated for.

### Retention Anchors

**Primitives**

- Yield strength: the stress where permanent stretch begins.
- Tensile strength: the peak stress on the original area, where necking begins.
- Ductility: permanent stretch available before breaking.

**Causal edges**

- Below yield → same atomic neighbors → springs back.
- Past yield → new neighbors → stays longer.
- Release → recover $\sigma/E$ → keep the rest.
- Past the peak → thinning outruns the rising resistance → neck → break.

**Refuted**

- "Yielding is breaking": they happen at different points.
- "Unloading restores the shape": not after yield.
- "A big stretch means ductile": only stretch that stays counts.
- "Stronger is one property": say yield or tensile, and keep stiffness separate.

## Strong Is Not Tough

## Strong Is Not Tough

### Advance Organizer

You can now read a stress–strain curve for stiffness (the initial slope), yield strength (where permanent change starts), tensile strength (the highest stress) and ductility (how far it stretches before breaking). This unit answers the next question: **which of these decides whether a part survives its job?**

The answer depends on how the job delivers its demand. A hanging load asks a part to resist a **force**. A falling weight asks it to soak up **energy**.

Two refreshers:

- **Work and stored energy:** work is force × distance, and the work used to stretch a spring elastically is stored and can be released.
- **Yield and after:** below yield a part springs back, and beyond yield it keeps a permanent change until it eventually breaks.

> [!question] Entry Prediction  
> Two steel bars are the same size. In a slow pull test:
>
> - **Bar H** reaches 1800 MPa but breaks after stretching only 2%.
> - **Bar S** reaches only 450 MPa but stretches 30% before breaking.
>
> (1) Which can carry the larger steady pull? (2) Which is more likely to stay in one piece when a heavy falling weight suddenly yanks it? Commit to both answers and one reason for each.

> [!check]- Answer & Why  
> (1) **Bar H**, because a steady pull is a force demand, and H can resist four times the peak stress.
>
> (2) **Bar S**, because a falling weight brings a fixed amount of energy. S keeps resisting over a distance 15 times longer, so it does much more work before breaking. The rest of the unit puts numbers on this.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one blow, two bars

Picture two same-size steel bars, each clamped at one end. One has been **hardened** (heat-treated to make it very strong), and the other is a softer steel. Each takes the same heavy hammer blow.

The hardened bar **snaps with no visible bend**. The softer bar **bends deeply but stays in one piece**. (This is a thought picture, not something to try: struck hardened steel can throw sharp fragments.)

<!-- tapestry-visual:start id=ch01.it04.v1 -->
![Two equal steel bars in vises. The hardened Bar H is broken into two straight pieces. The softer Bar S is sharply bent but unbroken.](Attachments/ch01_it04_v1.jpg)
*Same blow, different outcomes: the stronger bar snaps, while the weaker bar bends and holds together.*
<!-- tapestry-visual:end id=ch01.it04.v1 -->

A blow in bending is messier to calculate than a straight pull, so from here the bars are **pulled lengthwise**: once slowly by a load, and once suddenly by a falling weight. The curves below are rounded, simplified values chosen for easy counting.

#### Representational: height versus area

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 400" role="img" aria-label="(svg_diagram) Stress-strain curves of Bar H and Bar S" style="max-width:100%;font-family:sans-serif">  
<title>(svg_diagram) Strength is height, toughness is area</title>  
<rect x="0" y="0" width="640" height="400" fill="`#ffffff`" />  
<path d="M70 310H610 M70 280H610 M70 250H610 M70 220H610 M70 190H610 M70 160H610 M70 130H610 M70 100H610 M70 70H610 M70 40H610 M106 40V340 M142 40V340 M178 40V340 M214 40V340 M250 40V340 M286 40V340 M322 40V340 M358 40V340 M394 40V340 M430 40V340 M466 40V340 M502 40V340 M538 40V340 M574 40V340 M610 40V340" stroke="`#dddddd`" stroke-width="1" fill="none" />  
<polygon points="70,340 72.7,295 430,272.5 610,272.5 610,340" fill="`#1f77b4`" fill-opacity="0.25" />  
<polygon points="70,340 84.4,100 106,70 106,340" fill="`#d95f02`" fill-opacity="0.45" />  
<polyline points="70,340 72.7,295 430,272.5 610,272.5" fill="none" stroke="`#1f77b4`" stroke-width="3" />  
<polyline points="70,340 84.4,100 106,70" fill="none" stroke="`#d95f02`" stroke-width="3" />  
<path d="M70 40V340H610" stroke="`#222222`" stroke-width="2" fill="none" />  
<g font-size="13" fill="`#222222`">  
<text x="320" y="24" text-anchor="middle" font-weight="bold">(svg_diagram) Strength = height, toughness = area</text>  
<text x="62" y="344" text-anchor="end">0</text>  
<text x="62" y="284" text-anchor="end">400</text>  
<text x="62" y="224" text-anchor="end">800</text>  
<text x="62" y="164" text-anchor="end">1200</text>  
<text x="62" y="104" text-anchor="end">1600</text>  
<text x="62" y="44" text-anchor="end">2000</text>  
<text x="70" y="358" text-anchor="middle">0</text>  
<text x="250" y="358" text-anchor="middle">0.10</text>  
<text x="430" y="358" text-anchor="middle">0.20</text>  
<text x="610" y="358" text-anchor="middle">0.30</text>  
<text x="340" y="385" text-anchor="middle">Strain (stretch ÷ original length)</text>  
<text x="18" y="190" text-anchor="middle" transform="rotate(-90 18 190)">Stress (MPa)</text>  
<text x="118" y="66" fill="`#a84a00`">✕ Bar H breaks (0.02, 1800)</text>  
<text x="606" y="256" text-anchor="end" fill="`#155a8a`">Bar S breaks (0.30, 450) ✕</text>  
<text x="360" y="150">1 grid square = 4 MJ/m³</text>  
</g>  
</svg>

| Read from the curve | Bar H | Bar S |
| --- | --- | --- |
| Stiffness (initial slope) | 200,000 MPa | 200,000 MPa |
| Yield strength | 1600 MPa | 300 MPa |
| Tensile strength (**peak height**) | 1800 MPa | 450 MPa |
| Strain at breaking | 0.02 | 0.30 |
| Grid squares under the curve (**area**) | about 6.7 | about 30 |
| Area in energy units | about 27 MJ/m³ | about 120 MJ/m³ |

H is **4 times as strong**. S has about **4.5 times the area**.

#### Abstract: toughness

**Toughness** is the energy a material absorbs, per unit of its volume, before it breaks:

$$
\text{toughness} = \text{area under the stress–strain curve, up to breaking}
$$

Why is an area an energy? Work is force × distance. Divide that work by the bar's volume (cross-sectional area × length):

$$
\frac{\text{force} \times \text{stretch}}{\text{area} \times \text{length}} = \frac{\text{force}}{\text{area}} \times \frac{\text{stretch}}{\text{length}} = \text{stress} \times \text{strain}
$$

Stress changes as the bar stretches, so you add up thin slices of stress × strain, which gives the area.

On units, $1\ \text{MJ/m}^3$ (a million joules per cubic metre) equals $1\ \text{mJ/mm}^3$ (a thousandth of a joule per cubic millimetre). So for a bar that stretches evenly:

$$
\text{energy it can absorb} = \text{toughness} \times \text{volume}
$$

#### Worked example

Bars H and S each have a cross-section of 100 mm² and a length of 200 mm. Judge (a) a steady pull of 100 kN (1 kN = 1000 N), and (b) a 1000 N weight falling 1 m before it yanks the bar.

**(a) Steady pull: compare stress with height.**

1. Stress $= 100{,}000 / 100 = 1000$ MPa. *Why:* strength is a stress, so convert the force first.
2. H yields at 1600 MPa, so it **holds and will spring back**. S peaks at 450 MPa, so it **breaks**.

**(b) Sudden blow: compare energy with area.**

1. Energy delivered $= 1000 \text{ N} \times 1 \text{ m} = 1000$ J. *Why:* the weight's fall does work that the bar must now absorb.
2. Volume $= 100 \times 200 = 20{,}000$ mm³. *Why:* every bit of stretched material takes a share.
3. H can absorb $26.8 \times 20{,}000$ mJ $\approx 540$ J. This is less than 1000 J, so it **breaks**.
4. S can absorb $120 \times 20{,}000$ mJ $= 2400$ J. This is more than 1000 J, so it **stays in one piece**.

"In one piece" does not mean unharmed: S ends up permanently stretched by roughly 14% (about 28 mm).

*Simplifications:* all the energy goes into stretching the bar evenly, and the slow-test curve still applies. In reality, supports take some energy and loading speed can change the curve, so engineers also measure energy to break directly with swinging-hammer tests.

#### Faded example: your turn

> [!question] Fill in the steps  
> Bar T has a cross-section of 50 mm² and a length of 400 mm. Treat its curve as rising steeply to 700 MPa (yield), then flat until it breaks at strain 0.12. It must carry a steady 30 kN, and separately survive an 800 N weight falling 1.5 m.
>
> 1. Steady stress = ____, so it ____.
> 2. Blow energy = ____. Bar volume = ____.
> 3. Toughness ≈ height × width = ____, so capacity = ____.
> 4. After the blow, is it unchanged?

> [!check]- Answer & Why
>
> 1. $30{,}000/50 = 600$ MPa, below 700, so it **holds** elastically. A force demand is judged by height.
> 2. $800 \times 1.5 = 1200$ J. Volume $= 50 \times 400 = 20{,}000$ mm³.
> 3. $700 \times 0.12 = 84$ MJ/m³, so capacity is about $84 \times 20{,}000$ mJ $= 1680$ J. This exceeds 1200 J, so it **stays in one piece**.
> 4. **No.** Its elastic part is only the small starting triangle. The elastic strain is $700/200{,}000 = 0.0035$ (using steel's stiffness), and $\tfrac12 \times 700 \times 0.0035 \approx 1.2$ MJ/m³, about 25 J. The rest of the 1200 J goes into permanent stretch.

### First-Principles Mechanism & Misconceptions

#### Where the energy goes

- **Elastic part:** atomic bonds stretch like tiny springs. This energy is stored and given back on unloading.
- **Permanent part:** atoms shift to new neighbors and stay there. The work spent doing this mostly becomes heat, which is why a sharply bent paperclip feels warm.

In Bar S, almost all of the 120 MJ/m³ is the permanent part. Its large toughness comes from being able to keep deforming while still resisting.

#### The strength–toughness trade-off

Within one family of metal, treatments that raise strength **usually** reduce ductility. They make it harder for atoms to start shifting, which raises the yield point. That same shifting is what lets a bar stretch and soak up energy, so limiting it tends to bring breaking sooner.

Think of area as roughly height × width. Going from S to H multiplies height by 4 but divides width by 15, so area falls.

This is the **strength–toughness trade-off**. It is a strong tendency, not a law of nature: some treatments manage to improve both.

This also connects to warning. A bar that stretches a lot before breaking changes shape visibly, while one that snaps gives little notice. That is one reason lifting-chain standards commonly require a minimum stretch at break as well as a minimum breaking load.

#### Boundary condition: what does "survive" mean?

Hit each 20,000 mm³ bar with only **100 J**. H can store about 128 J elastically ($6.4 \times 20{,}000$ mJ), so it springs back unchanged. S can store only about 4.5 J elastically, so it stays permanently stretched.

If the part must **return to shape**, the strong bar wins this blow. If it must merely **not separate** under a large blow, the tough bar wins. State which failure you mean before choosing.

#### Misconception 1: "Stronger materials are always tougher"

> [!question] Predict  
> A supplier says: "Our new rod has twice the tensile strength, so it takes twice the impact." What one extra fact could overturn this?

> [!check]- Answer & Why  
> **Refute:** its strain at breaking. If strength doubles but the stretch falls to one tenth, the area is roughly $2 \times 0.1 = 0.2$ of the original.
>
> **Repair:** strength is the curve's height, and toughness is its area. A stronger material *can* also be tougher (structural steel beats window glass on both in a pull), but strength alone cannot tell you.

#### Hardness: a third property

**Hardness** is how strongly a surface resists being dented or scratched. A common test presses a hard tip into the surface with a set force and measures the mark: a smaller dent means a harder surface.

In many steels, hardness rises roughly in step with strength, so a quick dent test can estimate strength. But the test makes only a tiny dent and breaks nothing, so it does not measure the area under the curve.

#### Misconception 2: "A harder part is harder to break"

> [!question] Predict  
> A steel file is much harder than a mild-steel flat bar of similar size. Which would you trust as a pry bar?

> [!check]- Answer & Why  
> **Refute:** trust the mild-steel bar. A file is made hard so that its teeth cut other metal, but it stretches very little before breaking and can snap suddenly, throwing pieces. Likewise, window glass can scratch mild steel, yet it shatters under blows that only dent the steel.
>
> **Repair:** hard means "resists surface damage". Resisting breakage under a blow is a question about toughness. The mild bar may bend, which is a failure too, but one you can see happening.

### Contrasting Cases

Choose the property from the demand:

```mermaid
flowchart TD
    A["What does the job do to the part?"]
    A -->|"Steady force"| B["Stress = force ÷ area"]
    B --> C["Compare with curve HEIGHT"]
    A -->|"Sudden blow"| D["Energy delivered to the part"]
    D --> E{"Must it return to shape?"}
    E -->|"Yes"| F["Compare with ELASTIC area × volume"]
    E -->|"No, just stay whole"| G["Compare with TOTAL area × volume"]
    A -->|"Rubbing or scratching"| K["Compare surface HARDNESS"]
```

| Case | Main demand | What to check first | Why |
| --- | --- | --- | --- |
| Lifting sling fitting that may be jerked | Sudden energy, plus a steady load | Toughness **and** strength | It must hold the load and absorb a jolt, ideally stretching visibly if overloaded |
| Blade scraping gritty material | Surface wear | Hardness | The surface must resist being scratched away, though knocks still call for some toughness |
| Spring clip that gets knocked | Energy, must return to shape | Yield strength (elastic area) | Any permanent bend ruins it |
| **Non-example:** "Both steels are equally stiff, so equally tough" | None of these is decided by slope | The whole area | H and S share a slope, yet their areas differ about 4.5 times |

A real part often faces more than one demand, so passing one check does not pass the others.

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> Why can a weaker material absorb more energy than a stronger one?

> [!check]- Answer & Why  
> Absorbed energy per volume is the area under the curve, built from both stress (resistance) and strain (distance stretched). A material with lower stress that keeps resisting over a much larger strain can do more total work before breaking.

> [!question] 2. Discrimination  
> Treat each curve as rising almost at once to a flat level. P: 900 MPa, breaks at strain 0.04. Q: 500 MPa, breaks at 0.25. Bars are 60 mm² by 300 mm. Which carries a steady 40 kN? Which survives a 1500 J blow?

> [!check]- Answer & Why  
> **Steady:** $40{,}000/60 \approx 667$ MPa. P (900) holds, and Q (500) breaks.
>
> **Blow:** volume is 18,000 mm³. P: $900 \times 0.04 = 36$ MJ/m³, about 650 J, so it breaks. Q: $500 \times 0.25 = 125$ MJ/m³, about 2250 J, so it stays in one piece.
>
> The winner changes because one demand is judged by height and the other by area.

> [!question] 3. Novel transfer  
> A trailer's soft-steel locking pin keeps bending from road jolts. A worker replaces it with the shank of a hardened drill bit of the same diameter, saying, "Much harder, so it will never fail." Judge the change.

> [!check]- Answer & Why  
> Unsafe. The hardened pin will probably resist bending under smaller jolts, but hardness says nothing directly about energy absorbed before breaking. It likely stretches and bends far less before breaking, so a big jolt could snap it **with no warning** and release the trailer.
>
> The bending shows that the demand exceeds the old pin's elastic limit. The fix is a properly rated pin with enough yield strength **and** toughness for the load, not an improvised hard one.

> [!question] 4. Scaling  
> You double the length of Bar S, keeping its cross-section. What happens to (a) the steady load it can carry and (b) the blow energy it can absorb?

> [!check]- Answer & Why  
> (a) Unchanged, because stress = force ÷ cross-section, and length does not appear (ignoring the bar's own weight).
>
> (b) About doubled, because there is twice the volume to soak up energy. This assumes the whole length stretches evenly.

> [!question] 5. Spiral link  
> A paperclip survives one bend but breaks after many. Does a large area under its pull-test curve guarantee that a part will never break below the load you expect it to hold? Also, which part of that area behaves like the stretched spring from the work-and-energy unit?

> [!check]- Answer & Why  
> **No.** The curve records one steady pull, to breaking, on a fresh sound sample. It does not show what repeated loading does: each back-and-forth bend can add damage until a modest force finishes the job. The split tanker and the jetliner are further warnings that a material's test values alone do not settle how a finished structure behaves.
>
> The **elastic part** acts like the spring: its energy is stored and returned. The permanent part is spent, largely as heat.

### Retention Anchors

**Primitives**

- **Strength:** the height of the curve (a stress). Yield marks permanent change, and tensile strength marks the peak.
- **Toughness:** the area under the curve up to breaking (energy per volume).
- **Hardness:** resistance of a surface to denting or scratching.
- **Trade-off:** raising strength usually, but not always, costs ductility and often toughness.

**Causal edges**

- Steady force → stress → compare with height.
- Sudden blow → energy → compare with area × volume.
- Must spring back → only the elastic area counts.
- More stretch before breaking → usually more energy absorbed and more visible warning.

**Refuted**

- ~~Stronger is always tougher.~~ Height alone does not give area.
- ~~Harder is harder to break.~~ A dent test is not a breaking test.
- ~~Equally stiff means equally tough.~~ Slope is not area.

## Why a Spoon Bends and a Mug Shatters

## Why a Spoon Bends and a Mug Shatters

### Advance Organizer

Drop a steel spoon and it may dent or bend. Drop a ceramic mug and it may break into pieces. You can already **measure** that difference. This unit explains **what the atoms are doing** to cause it.

**Where this fits:** you can describe a material's limits (stress, strain, yield strength, ductility, toughness). Now you learn where two of those limits, yield strength and ductility, come from. The next unit, on tuning a metal, uses this to change them on purpose.

**Two refreshers:**

- **Atoms on springs:** atoms in a solid are held together by bonds that act like tiny springs, and they jiggle more as temperature rises.
- **Yield, strength and ductility:** below the yield strength a part springs back, above it some shape change stays, and ductility is how much permanent stretch it can take before breaking.

**The path, and why in this order:**

1. **Grains.** We need to know how atoms are arranged first, because movement happens along that arrangement.
2. **Slip.** This is how rows of atoms move.
3. **Blocking slip.** You can only block a movement once you understand it.
4. **Brittleness.** This is what happens when slip is not available.

> [!question] Entry Prediction  
> Why does a steel spoon bend while a ceramic mug cracks? Commit to one answer.
>
> - **A.** The bonds in steel are weaker than the bonds in the mug.
> - **B.** Atoms in steel can shift past each other a few at a time, and atoms in the mug cannot do so easily.
> - **C.** The mug material is simply weaker than steel in every way.

> [!check]- Answer & Why  
> **B.** Bond strength alone does not decide whether something bends or cracks, and "weaker in every way" does not explain the *kind* of failure. If you chose A, that is a very common idea. We test it directly below.

---

### Intuition to Formalism

#### Start with a rug

You want to slide a heavy rug a few centimetres. Dragging the whole rug at once is hard, because all of it resists together.

Instead, you make a small **ruck** (a raised fold) at one edge and push the ruck across. Only the part under the fold moves at any moment. When the ruck reaches the far edge, the whole rug has shifted.

<!-- tapestry-visual:start id=ch01.it05.v1 -->
![Top: a rug with a small fold moving right. Bottom: a grid of atoms with one extra half-row above a dashed line, the distortion moving right and lined up under the fold.](Attachments/ch01_it05_v1.jpg)
*A ruck crosses a rug; a mismatched half-row crosses a crystal. Each shifts the upper layer bit by bit.*
<!-- tapestry-visual:end id=ch01.it05.v1 -->

**How the analogy maps:**

| Rug | Crystal |
| --- | --- |
| Rug | Layer of atoms above |
| Floor | Layer of atoms below |
| Ruck | The **extra half-row** (the mismatch) |
| Pushing the ruck | Applying a sideways force |
| Rug ends up shifted | Upper layer ends up shifted |

**Where the analogy breaks:** a rug stays one continuous sheet and slides with friction. In a crystal, bonds actually **let go and re-form** as the mismatch passes. You also have to make the ruck yourself, while real metal crystals already contain these mismatches.

#### Concept 1: Crystal grains and boundaries

A **crystal** is a solid whose atoms sit in a repeating, orderly pattern, like eggs in a carton.

A piece of metal is usually not one big crystal. It is many small crystals packed together:

- Each small crystal is a **grain**.
- Inside one grain, the rows of atoms all line up the same way.
- The next grain has its rows turned a different way.
- The surface where two grains meet is a **grain boundary**.

Picture neighbouring fields ploughed in different directions. The furrows run straight within a field and stop at the fence.

> [!question] Checkpoint 1  
> You follow one straight row of atoms through a grain until you reach a grain boundary. What happens to the row?

> [!check]- Answer & Why  
> It does not carry straight on. The next grain's rows point a different way, so the path is interrupted. Remember this: something travelling along that row will have trouble at the boundary.

#### A puzzle: metals are far weaker than their bonds suggest

Imagine a flawless crystal. To slide its top half over its bottom half, you would have to pull apart all the bonds across that surface **together**.

**Worked example (soft pure copper, rounded textbook values):**

1. Stiffness (elastic modulus) is about $110{,}000$ MPa. This reflects how stiff the bond springs are. (MPa means newtons per square millimetre.)
2. A rough rule of thumb says a flawless crystal should resist up to about a tenth of its stiffness:

   $$
   \frac{110{,}000}{10} = 11{,}000 \text{ MPa}
   $$
3. Measured yield strength of soft copper is only about $70$ MPa.
4. Compare the two:

   $$
   \frac{11{,}000}{70} \approx 157
   $$

The real metal gives way at a stress more than 100 times lower than the flawless estimate. The estimate is rough, but no small correction closes a gap that large. **Real metals must have an easier way to move.**

#### Concept 2: Dislocation slip

The easier way is the ruck.

- A **dislocation** is a line of mismatch in a crystal. In a flat picture it is where an extra half-row of atoms ends.
- **Slip** is one layer of atoms shifting over another.
- The surface they shift along is the **slip plane**.
- A sideways push along that surface is called a **shear** force.

Follow five top atoms (A to E) moving over fixed bottom positions (1 to 6). This is a simplified one-line model.

| Moment | Over 1 | Over 2 | Over 3 | Over 4 | Over 5 | Over 6 |
| --- | --- | --- | --- | --- | --- | --- |
| Start | A | B | C | D | E |  |
| Step 1 |  | **A B** | C | D | E |  |
| Step 2 |  | A | **B C** | D | E |  |
| Step 3 |  | A | B | **C D** | E |  |
| Step 4 |  | A | B | C | **D E** |  |
| Finish |  | A | B | C | D | E |

Read down the bold cells:

- The **crowded spot** (the dislocation) travels right.
- Each atom moves only **one spacing**. No atom travels across the crystal.
- At the finish, the whole top row has shifted.
- Only the bonds near the crowded spot are rearranging at any moment, so a much smaller force is enough.

When you remove the force, the atoms do not jump back. They are comfortably bonded in their new places. **That leftover shift is the permanent bend.**

> [!question] Checkpoint 2  
> A row has 1,000 top atoms. The dislocation crosses the whole row. How far does the dislocation travel, and how far does each atom move?

> [!check]- Answer & Why  
> The dislocation travels about **1,000 atom spacings**. Each top atom ends up moved by only **1 spacing**. The thing that travels is the *mismatch*, just as the fold travels much farther than any thread of the rug moves. If this is unclear, go back to the table and track atom B alone.

---

#### Concept 3 builds on slip: blocking it

If bending happens because dislocations move, then anything that **stops them moving** should make bending harder.

A grain boundary is one such obstacle, because the path does not continue into the next grain. Other disturbances in the orderly rows can also get in the way, like a chair leg standing on your rug.

```mermaid
flowchart TD
    A["Obstacles in the crystal"] --> B["Dislocations are harder to move"]
    B --> C["More stress needed to start permanent bending"]
    C --> D["Yield strength goes UP"]
    B --> E["Usually less slip can build up before cracking"]
    E --> F["Ductility usually goes DOWN"]
```

**Worked example (made-up numbers, chosen to show the reasoning).** A flat metal strip is 10 mm wide and 2 mm thick, pulled with 2,000 N.

| Version of the same metal | Yield strength | Permanent stretch before breaking |
| --- | --- | --- |
| Few obstacles | 70 MPa | 40% |
| Many obstacles | 300 MPa | 10% |

1. **Area**, because stress is load per area: $10 \times 2 = 20 \text{ mm}^2$.
2. **Stress:** $2{,}000 / 20 = 100$ MPa.
3. **Few obstacles:** $100 > 70$, so dislocations move and the strip stays stretched.
4. **Many obstacles:** $100 < 300$, so it springs back.
5. **The cost:** if badly overloaded, the second version can stretch only a quarter as far before breaking ($10\% / 40\%$).

> [!question] Faded Example (you finish it)  
> A strip 8 mm wide and 1.5 mm thick is pulled with 1,800 N. Made-up materials:
>
> - **P:** yields at 90 MPa.
> - **Q:** yields at 250 MPa.
> - **R:** a ceramic that never yields and cracks at 200 MPa.
>
> What does each do? What changes if the load doubles?

> [!check]- Answer & Why  
> Area $= 8 \times 1.5 = 12 \text{ mm}^2$. Stress $= 1{,}800 / 12 = 150$ MPa.
>
> - **P** bends permanently ($150 > 90$).
> - **Q** springs back ($150 < 250$).
> - **R** springs back too ($150 < 200$).
>
> At double load the stress is 300 MPa. **P** and **Q** are both past yield (whether they break depends on their tensile strength, which is not given). **R** cracks.
>
> Why it matters: **brittle does not mean weak.** R was fine at a stress that permanently bent P.

#### Concept 4: Brittleness where slip cannot occur

A solid is **brittle** if it breaks with little or no permanent shape change. This happens when there is no easy way to slip.

**Table salt** shows why. A salt crystal is built from positive and negative **ions** (charged atoms) arranged like a checkerboard. Shift the top layer by one place:

```plaintext
Before the shift            After shifting one place
  +   −   +   −                     +   −   +   −
  −   +   −   +                 −   +   −   +
opposites face each other     like faces like: they repel
      (attract)                   (layers push apart)
```

In a metal, the atoms share a "sea" of loose electrons that holds them together whichever neighbour they sit beside. So a row can shift and bond again. In salt, many such shifts would put like charges together. The few directions that avoid this are not enough for a piece made of many differently turned grains to change shape.

Other solids block slip in other ways:

- **Ceramics** (hard solids such as fired clay or aluminium oxide) have ionic bonds, or bonds locked at fixed angles, or both. Their dislocations barely move at room temperature.
- **Glass** has no orderly rows at all, so there is no row for a dislocation to travel along.

With slip unavailable, a rising load can only stretch bonds further until some part and a **crack** forms.

> [!question] Checkpoint 3  
> Glass has no grains and no orderly rows. Should you expect it to bend permanently by dislocation slip at room temperature?

> [!check]- Answer & Why  
> No. A dislocation is a mismatch in an orderly pattern. With no pattern, there is no dislocation of this kind to move, so overload produces cracking.

#### The rule to keep

> **In a crystalline metal, permanent bending happens mainly by dislocations moving. Make them harder to move and yield strength rises, usually at the cost of ductility. Where a solid has no easy slip, overload cracks it instead.**

---

### First-Principles Mechanism & Misconceptions

**Why slip needs less force:** the work of rearranging bonds is spread out over time. A few bonds change, then the next few. A flawless crystal would need them all to change together.

**Limits of the rule:**

- "Usually" matters. The loss of ductility is a strong general tendency with exceptions, and different obstacles cost different amounts.
- Blocking dislocations changes **when permanent bending starts**. It barely changes **stiffness**, which comes from the bond springs.
- Brittle solids often crack well below what their bonds could theoretically hold. This unit explains why they do not bend, not exactly what load breaks them.

#### Misconception 1: "Metals bend because their bonds are weak"

> [!question] Predict  
> Melting temperature is a rough guide to how hard it is to shake bonds apart. Iron melts at 1,538 °C and table salt at 801 °C. If weak bonds caused bending, which should bend more easily at room temperature?

> [!check]- Answer & Why  
> The idea predicts that **salt** should bend and iron should crack. The opposite happens: iron bends and salt cracks.
>
> **Refute:** aluminium oxide melts at about 2,070 °C, above iron, and it cracks too. Sorting by bond strength does not sort "bends" from "cracks".
>
> **Repair:** ask instead, "Can a few atoms at a time move to new neighbours and stay bonded?" In iron, yes. In salt and aluminium oxide, not easily.

#### Misconception 2: "A stronger material is always tougher"

**Toughness** is the energy absorbed before breaking: the area under the stress–strain curve. Treating each curve roughly as a rectangle, with made-up values:

| Version | Typical stress × strain at break | Energy per volume |
| --- | --- | --- |
| Softer | $150 \times 0.40$ | $60 \text{ mJ/mm}^3$ |
| Stronger | $400 \times 0.08$ | $32 \text{ mJ/mm}^3$ |

The stronger version holds a higher stress but absorbs only about half the energy, because it stretches so much less. This is the **strength–toughness trade-off** you met earlier, and blocked dislocations are one cause of it.

---

### Contrasting Cases

| Case | What the atoms do | What you see | Slip involved? |
| --- | --- | --- | --- |
| Spoon bent out of shape | Dislocations move | Stays bent | Yes |
| Soft copper wire coiled by hand | Dislocations move easily | Takes the new shape | Yes |
| Salt crystal struck hard | Easy slip unavailable | Cracks | Very little |
| Window pane hit by a stone | No orderly rows | Cracks | No |
| **Non-example:** steel ruler flexed gently and released | Bonds stretch and relax | Springs back straight | No lasting slip |

The last row matters. **Bending is not always slip.** A steel ruler can curve visibly and still be entirely below yield. Only a shape change that *stays* points to dislocations having moved.

---

### Exit Check (Unassisted Production)

Answer each in your own words before opening it. You are ready to move on when you can explain *why*, not only *what*.

> [!question] 1. Mechanism recall  
> Explain, using the words *dislocation* and *slip plane*, why a soft metal yields far below the flawless-crystal estimate.

> [!check]- Answer & Why  
> A dislocation already in the crystal moves along the slip plane. Only the bonds near it rearrange at any moment, so the layers shift bit by bit instead of all together. That takes much less stress. An answer that says only "the bonds are weak" misses the mechanism; revisit the A-to-E table.

> [!question] 2. Discrimination  
> Part X curves under load and returns to straight. Part Y curves and stays curved. Part Z snaps with no lasting bend. What can you say about slip in each?

> [!check]- Answer & Why
>
> - **X:** no lasting slip. The load stayed below yield, so bonds only stretched.
> - **Y:** dislocations moved, leaving a permanent shift.
> - **Z:** little or no slip before breaking, so it behaved in a brittle way.
>
> X does not tell you whether the material *could* slip at a higher load.

> [!question] 3. Novel transfer  
> A workshop replaces a metal guard bracket with a much stronger version of the same metal, made with many more obstacles to dislocations. A trolley knocks it. The old bracket used to dent; the new one snaps. Explain, and say what the workshop failed to check.

> [!check]- Answer & Why  
> Blocking dislocations raised yield strength but reduced the amount of slip possible before breaking. The old bracket soaked up the knock by stretching permanently (denting). The new one had less ductility and, here, absorbed too little energy, so it snapped.
>
> The workshop checked **strength** but not **ductility or toughness**. For a part that must survive knocks, energy absorbed matters as much as the stress it can hold.

> [!question] 4. Spiral link: atoms on springs  
> Two versions of one metal differ only in how many obstacles they contain. Under a small load, well below both yield strengths, which stretches more? Why?

> [!check]- Answer & Why  
> **About the same.** Below yield, the stretch comes from the bond springs, and both have essentially the same springs. Obstacles matter when dislocations try to move. So "stronger" does not mean "stiffer".

---

### Retention Anchors

**Primitives**

- **Grain:** a small crystal with its rows lined up one way.
- **Grain boundary:** where differently turned grains meet; it obstructs slip.
- **Dislocation:** a travelling mismatch in the atomic rows.
- **Slip:** layers shifting, a few bonds at a time.
- **Brittle:** breaks with little or no permanent shape change.

**Causal links**

- Dislocations move easily → low yield strength, permanent bending.
- Dislocations blocked → higher yield strength, **usually** lower ductility.
- No easy slip → overload causes cracking.
- Bond springs → stiffness, which blocking barely changes.

**Refuted**

- ~~Metals bend because their bonds are weak.~~ They bend because atoms can change neighbours a few at a time.
- ~~Stronger always means tougher.~~ A stronger version can absorb less energy.
- ~~Brittle means weak.~~ A brittle solid can carry a high stress and still give no permanent bend as warning.

## Tuning a Metal: Alloying, Working and Heat Treatment

## Tuning a Metal: Alloying, Working and Heat Treatment

### Advance Organizer

**Where you are:** Chapter 1, *Bend or Snap*. You can now say what a material limit is. This unit shows how makers **move** those limits.

**Refreshers:**

- *Strong Is Not Tough:* strength is how much stress a material takes, while toughness is how much energy it absorbs before breaking.
- *Why a Spoon Bends and a Mug Shatters:* metals bend because **dislocations** (line-shaped flaws in the atom stacking) let layers of atoms slip a little at a time, and where slip cannot occur, things snap.

**Problem solved:** the same base metal can be soft enough to dent or brittle enough to shatter. You will predict which way a treatment pushes it.

**Labels used here:** [Unverified] marks representative numbers not checked against a datasheet. [Inference] marks a teaching simplification or a made-up illustration.

> [!question] Entry Prediction  
> A steel rod containing a moderate amount of carbon is heated red-hot and plunged into water. Nothing else is done. Compared with before, is it:  
> (a) harder to dent **and** harder to break,  
> (b) harder to dent but **easier to snap**, or  
> (c) softer?  
> Commit to one, and give a reason involving slip.

> [!check]- Answer & Why  
> **(b).** The sudden cooling leaves the atom stacking badly strained, so dislocations can barely move. That resists denting. But a metal that cannot slip also cannot stretch and absorb energy, so a blow can snap it. If you chose (a), you linked "strong" with "tough", which this unit pulls apart.

### Concrete-to-Abstract Model

#### Start with a cold chisel

A cold chisel is a steel bar struck with a hammer to cut other metal. It can go wrong in two opposite ways:

- **Too soft:** the cutting edge flattens and rolls over.
- **Too brittle:** the edge chips or the bar snaps without warning, and pieces can fly.

The maker needs an edge that resists yielding **and** a body that survives blows. Both chisels could start from the same steel. The difference is what was done to it.

#### The one idea behind all four treatments

**Yield strength** is the stress at which permanent bending starts. In a metal, that means dislocations are moving in large numbers. So:

> Put obstacles in the way of slip, and yield strength rises.

The cost: stretching before breaking also depends on slip. Blocking it **usually** lowers ductility, and often toughness.

**Figure 1 (svg_diagram): four kinds of obstacle**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 420" width="100%" role="img" font-family="sans-serif">  
<title>Four ways to obstruct dislocation slip (svg_diagram)</title>  
<rect x="0" y="0" width="720" height="420" fill="`#ffffff`" />  
<g fill="none" stroke="`#999999`"><rect x="10" y="10" width="345" height="195" /><rect x="365" y="10" width="345" height="195" /><rect x="10" y="215" width="345" height="195" /><rect x="365" y="215" width="345" height="195" /></g>  
<g fill="`#111111`" font-size="14" font-weight="bold"><text x="20" y="32">A. Alloying: odd-sized atoms</text><text x="375" y="32">B. Work hardening: a traffic jam</text><text x="20" y="237">C. Quench: carbon trapped</text><text x="375" y="237">D. Grain refinement: more walls</text></g>  
<g fill="`#9bb7d4`"><circle cx="40" cy="62" r="9" /><circle cx="75" cy="62" r="9" /><circle cx="110" cy="62" r="9" /><circle cx="145" cy="62" r="9" /><circle cx="180" cy="62" r="9" /><circle cx="215" cy="62" r="9" /><circle cx="250" cy="62" r="9" /><circle cx="285" cy="62" r="9" /><circle cx="320" cy="62" r="9" /><circle cx="40" cy="94" r="9" /><circle cx="75" cy="94" r="9" /><circle cx="110" cy="94" r="9" /><circle cx="145" cy="94" r="9" /><circle cx="215" cy="94" r="9" /><circle cx="250" cy="94" r="9" /><circle cx="285" cy="94" r="9" /><circle cx="320" cy="94" r="9" /><circle cx="40" cy="126" r="9" /><circle cx="75" cy="126" r="9" /><circle cx="110" cy="126" r="9" /><circle cx="145" cy="126" r="9" /><circle cx="180" cy="126" r="9" /><circle cx="215" cy="126" r="9" /><circle cx="285" cy="126" r="9" /><circle cx="320" cy="126" r="9" /><circle cx="40" cy="158" r="9" /><circle cx="75" cy="158" r="9" /><circle cx="110" cy="158" r="9" /><circle cx="145" cy="158" r="9" /><circle cx="180" cy="158" r="9" /><circle cx="215" cy="158" r="9" /><circle cx="250" cy="158" r="9" /><circle cx="285" cy="158" r="9" /><circle cx="320" cy="158" r="9" /></g>  
<g fill="`#e08a1e`"><circle cx="180" cy="94" r="14" /><circle cx="250" cy="126" r="14" /></g>  
<line x1="22" y1="110" x2="158" y2="110" stroke="`#c0392b`" stroke-width="3" stroke-dasharray="7 4" />  
<polygon points="168,110 156,104 156,116" fill="`#c0392b`" />  
<text x="20" y="192" font-size="12" fill="`#111111`">Slip (red arrow) snags on a big atom</text>  
<g stroke="`#111111`" stroke-width="2.5" fill="none"><path d="M-9 6H9M0 6V-8" transform="translate(405,80)" /><path d="M-9 6H9M0 6V-8" transform="translate(432,135)" /><path d="M-9 6H9M0 6V-8" transform="translate(545,70)" /><path d="M-9 6H9M0 6V-8" transform="translate(580,85) rotate(60)" /><path d="M-9 6H9M0 6V-8" transform="translate(615,68) rotate(-45)" /><path d="M-9 6H9M0 6V-8" transform="translate(655,82) rotate(20)" /><path d="M-9 6H9M0 6V-8" transform="translate(682,110) rotate(-70)" /><path d="M-9 6H9M0 6V-8" transform="translate(555,112) rotate(130)" /><path d="M-9 6H9M0 6V-8" transform="translate(600,115) rotate(-20)" /><path d="M-9 6H9M0 6V-8" transform="translate(643,120) rotate(80)" /><path d="M-9 6H9M0 6V-8" transform="translate(538,150) rotate(-35)" /><path d="M-9 6H9M0 6V-8" transform="translate(585,148) rotate(45)" /><path d="M-9 6H9M0 6V-8" transform="translate(628,155) rotate(180)" /><path d="M-9 6H9M0 6V-8" transform="translate(672,148) rotate(-110)" /></g>  
<line x1="462" y1="110" x2="505" y2="110" stroke="`#111111`" stroke-width="2" />  
<polygon points="515,110 503,104 503,116" fill="`#111111`" />  
<text x="470" y="100" font-size="12" fill="`#111111`">bend</text>  
<text x="390" y="192" font-size="12" fill="`#111111`">Few dislocations</text>  
<text x="555" y="192" font-size="12" fill="`#111111`">Many, tangled</text>  
<g fill="`#9bb7d4`"><circle cx="45" cy="262" r="9" /><circle cx="81" cy="266" r="9" /><circle cx="124" cy="259" r="9" /><circle cx="159" cy="263" r="9" /><circle cx="196" cy="261" r="9" /><circle cx="236" cy="267" r="9" /><circle cx="271" cy="258" r="9" /><circle cx="313" cy="263" r="9" /><circle cx="48" cy="297" r="9" /><circle cx="80" cy="292" r="9" /><circle cx="122" cy="299" r="9" /><circle cx="160" cy="294" r="9" /><circle cx="194" cy="298" r="9" /><circle cx="237" cy="291" r="9" /><circle cx="275" cy="299" r="9" /><circle cx="310" cy="294" r="9" /><circle cx="43" cy="326" r="9" /><circle cx="85" cy="330" r="9" /><circle cx="117" cy="325" r="9" /><circle cx="163" cy="329" r="9" /><circle cx="199" cy="332" r="9" /><circle cx="231" cy="326" r="9" /><circle cx="272" cy="329" r="9" /><circle cx="314" cy="325" r="9" /><circle cx="47" cy="363" r="9" /><circle cx="82" cy="358" r="9" /><circle cx="120" cy="364" r="9" /><circle cx="157" cy="359" r="9" /><circle cx="198" cy="362" r="9" /><circle cx="233" cy="359" r="9" /><circle cx="274" cy="364" r="9" /><circle cx="311" cy="360" r="9" /></g>  
<g fill="`#111111`"><circle cx="102" cy="279" r="5" /><circle cx="254" cy="279" r="5" /><circle cx="216" cy="312" r="5" /><circle cx="141" cy="345" r="5" /><circle cx="293" cy="345" r="5" /></g>  
<text x="20" y="398" font-size="12" fill="`#111111`">Black dots: carbon squeezed in, stack strained</text>  
<g fill="none" stroke="`#111111`" stroke-width="2"><rect x="390" y="250" width="130" height="125" /><polyline points="450,250 462,305 390,325" /><polyline points="462,305 520,340" /><rect x="560" y="250" width="130" height="125" /><polyline points="560,292 590,285 625,297 660,288 690,294" /><polyline points="560,334 594,340 628,330 662,338 690,332" /><polyline points="592,250 590,285 600,315 594,340 598,375" /><polyline points="628,250 625,297 636,318 628,330 630,375" /><polyline points="660,250 660,288 655,312 662,338 658,375" /></g>  
<g stroke="`#c0392b`" stroke-width="3"><line x1="392" y1="280" x2="446" y2="280" /><line x1="561" y1="270" x2="580" y2="270" /></g>  
<g fill="`#c0392b`"><polygon points="455,280 443,274 443,286" /><polygon points="590,270 578,264 578,276" /></g>  
<text x="398" y="395" font-size="12" fill="`#111111`">Big grains: long run</text>  
<text x="565" y="395" font-size="12" fill="`#111111`">Small grains: short run</text>  
</svg>

#### 1. Alloying: mix in other atoms

**Alloying** means deliberately adding other elements to a metal. The mixture is an *alloy*.

- **Concrete:** brass is copper with zinc, and it is stronger than pure copper. Steel is iron with a small amount of carbon.
- **Why:** an atom of a different size distorts the stacking around it, and dislocations snag there.
- **Effect:** strength rises. What happens to toughness depends on what you add and how much. In steel, more carbon generally means harder and stronger but less tough. Brass is an exception worth knowing, since it can stay very ductile.

#### 2. Work hardening: deform it cold

**Work hardening** means strengthening a metal by permanently deforming it without heating it (by bending, rolling, hammering or pulling it through a hole).

- **Concrete:** try to straighten a sharply bent paper clip. The kink resists, and the wire tends to bend beside it.
- **Why:** deforming creates many more dislocations. They tangle and block one another.
- **Effect:** yield strength and hardness rise, while ductility falls. The metal has used up part of its ability to stretch.

Reheating the metal enough for fresh grains to form clears the tangle, which makes it soft and ductile again.

#### 3. Quench and temper: two steps, mainly for steel

**Quenching** is heating steel red-hot (roughly 800–900 °C), then cooling it very fast in water or oil. **Tempering** is reheating it more gently (roughly 200–650 °C) and letting it cool.

```mermaid
flowchart LR
  A["Red heat: carbon spreads<br/>among the iron atoms"] --> B{"How fast is<br/>the cooling?"}
  B -->|Slow| C["Carbon has time to move out<br/>Softer, ductile steel"]
  B -->|Very fast: quench| D["Carbon trapped, stack strained<br/>Very hard, brittle"]
  D -->|Temper: gentle reheat| E["Some carbon forms tiny particles,<br/>strain relaxes<br/>Less hard, much tougher"]
```

- **Why the quench hardens:** at red heat, the iron stacking can hold carbon between its atoms. Fast cooling gives the carbon no time to get out, so the stack is left distorted and slip is jammed.
- **Why tempering helps:** warmer atoms move more, so trapped carbon can shift a short distance and the strain eases.
- **The dial:** a hotter temper generally gives **less strength and more toughness**.
- **Boundary:** this needs enough carbon (very roughly 0.3% or more) to harden strongly. Low-carbon steel responds only weakly.

#### 4. Grain refinement: make the grains smaller

**Grain refinement** means processing a metal so that it has many small grains instead of a few large ones. Makers do this by controlling heating, cooling and working, or by adding small amounts of elements that stop grains from growing.

- **Why strength rises:** a grain boundary is a wall to a dislocation, because the atom layers on the other side point a different way. Smaller grains mean more walls.
- **Why toughness can rise too:** a running crack must change direction at each new grain, which absorbs energy. Small grains also share the deformation more evenly, so stress is less likely to build up badly at one spot.

This is the unusual lever: it **can raise both**.

The strength gain follows square-root scaling. With grain size $d$:

$$
\sigma_y \approx \sigma_0 + \frac{k}{\sqrt{d}}
$$

Here $\sigma_y$ is yield strength, $\sigma_0$ is the part that does not come from boundaries, and $k$ is a constant for the material. Quartering the grain size doubles the boundary contribution, not quadruples it.

#### The invariant

**Figure 2 (svg_diagram): usual directions of change in steel** [Inference]

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 420" width="100%" role="img" font-family="sans-serif">  
<title>Usual effect of treatments on strength and toughness (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="420" fill="`#ffffff`" />  
<g stroke="`#111111`" stroke-width="2"><line x1="60" y1="370" x2="610" y2="370" /><line x1="60" y1="370" x2="60" y2="30" /></g>  
<polygon points="620,370 608,364 608,376" fill="`#111111`" />  
<polygon points="60,20 54,32 66,32" fill="`#111111`" />  
<text x="270" y="400" font-size="14" fill="`#111111`">Yield strength (higher →)</text>  
<text x="35" y="270" font-size="14" fill="`#111111`" transform="rotate(-90 35 270)">Toughness (higher →)</text>  
<text x="380" y="30" font-size="12" fill="`#555555`">Directions only, not to scale</text>  
<line x1="220" y1="180" x2="332" y2="96" stroke="`#1e8449`" stroke-width="5" />  
<polygon points="342,88 325,92 335,105" fill="`#1e8449`" />  
<text x="350" y="88" font-size="13" fill="`#1e8449`">Grain refinement: both up</text>  
<line x1="220" y1="180" x2="378" y2="222" stroke="`#b9770e`" stroke-width="3" />  
<polygon points="390,225 376,215 373,228" fill="`#b9770e`" />  
<text x="394" y="224" font-size="13" fill="`#b9770e`">Work hardening</text>  
<line x1="220" y1="180" x2="283" y2="280" stroke="`#7d3c98`" stroke-width="3" />  
<polygon points="290,291 289,274 277,281" fill="`#7d3c98`" />  
<text x="180" y="311" font-size="13" fill="`#7d3c98`">Alloying with more carbon</text>  
<line x1="220" y1="180" x2="548" y2="335" stroke="`#c0392b`" stroke-width="3" />  
<polygon points="560,341 548,329 542,342" fill="`#c0392b`" />  
<text x="538" y="360" font-size="13" fill="`#c0392b`" text-anchor="end">Quench only</text>  
<line x1="560" y1="335" x2="494" y2="204" stroke="`#1f618d`" stroke-width="3" stroke-dasharray="8 5" />  
<polygon points="489,194 488,211 501,205" fill="`#1f618d`" />  
<text x="500" y="192" font-size="13" fill="`#1f618d`">Then temper</text>  
<circle cx="220" cy="180" r="7" fill="`#111111`" />  
<text x="80" y="176" font-size="13" fill="`#111111`">Soft starting steel</text>  
</svg>

> **Harder slip means higher yield strength. Toughness needs stress *and* stretch, so blocking slip usually costs toughness. Refining grains is the notable exception. None of these treatments meaningfully changes stiffness.**

### Worked → Faded Practice + Misconception Repair

#### Worked example: which condition for the chisel?

One steel, three conditions. These are round numbers invented to show the pattern [Inference].

| Condition | Yield (MPa) | Tensile (MPa) | Strain at break |
| --- | --- | --- | --- |
| Soft (slow-cooled) | 400 | 650 | 0.25 |
| Quenched only | no clear yield | 1800 | 0.01 |
| Quenched, then tempered | 1400 | 1600 | 0.07 |

**Step 1: name the job's demands.** *Why:* "best" means nothing without a job. A chisel needs a high yield strength at the edge and enough toughness to take hammer blows.

**Step 2: estimate toughness as area under the stress–strain curve.** *Why:* toughness is energy absorbed, which strength alone does not show. Since $1\text{ MPa} = 1\text{ N/mm}^2$, stress × strain gives energy in N·mm per mm³ of metal.

- Soft: average stress × strain $= \frac{400+650}{2} \times 0.25 \approx 131$
- Quenched only: nearly a straight line, so a triangle: $\frac12 \times 1800 \times 0.01 = 9$
- Tempered: $\frac{1400+1600}{2} \times 0.07 = 105$

These are rough shapes standing in for real curves [Inference].

**Step 3: compare.** The quenched bar has the highest strength but only about 1/15 of the soft bar's toughness. Tempering gives up 200 MPa of tensile strength and multiplies toughness by nearly 12.

**Step 4: decide and state the price.** Choose **quenched and tempered**. It yields at 3.5 times the stress of the soft steel. The price is lower toughness (105 against 131) and much less stretch before breaking.

#### Faded step 1: copper, work hardened

> [!question] Your turn  
> [Unverified] Typical copper values:
>
> - Soft: yield 70 MPa, tensile 220 MPa, strain at break 0.45
> - Hard-rolled: yield 310 MPa, tensile 345 MPa, strain at break 0.12
>
> Estimate both toughness values. State what was gained and what was paid.

> [!check]- Answer & Why  
> Soft: $\frac{70+220}{2} \times 0.45 \approx 65$. Hard: $\frac{310+345}{2} \times 0.12 \approx 39$.
>
> Yield strength rose about 4.4 times, while toughness fell by about 40%. *Why:* the tangled dislocations raise the stress needed to slip, but the metal has already spent much of its stretch during rolling.

#### Faded step 2: finer grains

> [!question] Your turn  
> [Unverified] For a low-carbon steel, take $\sigma_y \approx 70 + \dfrac{23}{\sqrt{d}}$, with $d$ in mm and $\sigma_y$ in MPa.  
> At $d = 0.04$ mm: $\sqrt{0.04} = 0.2$, so $\sigma_y = 70 + 115 = 185$ MPa.  
> Now refine to $d = 0.01$ mm. Find $\sigma_y$, and predict the direction of toughness.

> [!check]- Answer & Why  
> $\sqrt{0.01} = 0.1$, so $\sigma_y = 70 + 230 = 300$ MPa.
>
> Toughness would be expected to **hold or improve**. *Why:* the added boundaries block dislocations and also force cracks to keep changing direction. The formula predicts only strength, so the toughness claim comes from the mechanism, not the arithmetic.

#### Misconception repair

**"Heat treatment makes steel better in every property at once."** It does not.

- **Quenching** raises hardness and strength while toughness collapses.
- **Tempering** buys toughness back **by giving up** some strength.
- **Stiffness stays put.** Steel's elastic modulus is about 200,000 MPa whether soft or hardened. Stiffness comes from the springiness of the atomic bonds, while these treatments mainly change what obstructs slip.
- **Some heat treatments soften** on purpose, to make shaping easier.

A well-chosen quench and temper *can* leave a steel better than its starting state in more than one property. That still is not every property, and the result depends on the steel, the part's size and the temperatures used. A thick part cools more slowly in the middle, and a harsh quench can crack it.

**Related trap: "stronger means tougher."** The quenched-only bar was the strongest and by far the least tough.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Work hardening and grain refinement both obstruct slip. Why does one usually cost toughness while the other can improve it?

> [!check]- Answer & Why  
> Work hardening fills the metal with tangled dislocations. That raises yield strength, but it uses up stretching ability, so there is less area under the curve.
>
> Grain refinement adds boundaries. These block dislocations, **and** they make cracks change direction while spreading deformation more evenly. The extra benefit against cracking is why both can rise.

> [!question] 2. Judge a new case  
> A supplier offers a steel lifting hook "quenched for maximum strength, with no further treatment". Its quoted strength is well above the stress from the design load. Would you accept it?

> [!check]- Answer & Why  
> **Reject it.** *Why:* an untempered quenched part is brittle. A jolt or a small flaw could make it fail below the expected load, suddenly and with no visible bending to warn anyone. Ask for tempering, with evidence of both strength **and** toughness. A high strength figure answers only half the question.

> [!question] 3. Judge another  
> A steel shelf beam sags too much under load but springs fully back when unloaded. Someone proposes quenching and tempering it. Will this fix the sag?

> [!check]- Answer & Why  
> **No.** *Why:* springing back means the beam is still elastic, so the sag is set by stiffness, load and shape. Heat treatment raises the stress at which **permanent** bending starts but leaves the elastic modulus about the same. Use a deeper or thicker section, shorten the span or reduce the load.

### Retention Anchors

**Core primitives**

| Treatment | What obstructs slip | Usual result |
| --- | --- | --- |
| Alloying | Other kinds of atoms | Stronger, with toughness depending on the addition |
| Work hardening | Tangled dislocations | Stronger, less ductile |
| Quench | Trapped carbon, strained stacking | Very hard, brittle |
| Temper (after quench) | Obstacles partly relaxed | Some strength traded for toughness |
| Grain refinement | More grain boundaries | Stronger, and can be tougher |

**Causal edges**

- Harder slip → higher yield strength and hardness.
- Less available stretch → usually lower toughness.
- Hotter temper → generally less strength, more toughness.
- Smaller grains → more walls for dislocations and more turns for cracks.

**Boundary conditions**

- Strong quench hardening applies to steels with enough carbon, not to metals in general.
- Heating a work-hardened or tempered part too much can undo its strength.
- "Smaller grains are better" is an ordinary-temperature rule. At very high temperatures, boundaries can become the weak points.
- To fix too much elastic bending, change shape, span, load or material family, not the heat treatment.

## Snapping Clips and Layered Fibers: Polymers and Composites

## Snapping Clips and Layered Fibers: Polymers and Composites

### Advance Organizer

You already know two things this unit builds on:

- **Atoms on springs:** bonds act like springs, and temperature is how hard the atoms are jiggling.
- **Strong is not tough:** strength is the stress (force per area) a material can carry, while toughness is the energy it absorbs before breaking.

Metals get much of their behavior from crystals and slipping dislocations. Plastics, rubbers and fiber-reinforced parts need two new questions:

1. **How warm is it** compared with the temperature at which this plastic loosens up?
2. **Which way is the load pulling** compared with the fibers inside?

> [!question] Entry Prediction  
> A clip made of polypropylene (a common plastic) flexes fine at 25 °C. You take an identical clip out of a freezer at −18 °C and bend it the same amount. What happens, and why?
>
> - **A.** It behaves the same, because it is the same material.
> - **B.** It survives more easily, because cold makes it stronger.
> - **C.** It can carry more stress than before, yet it snaps.
>
> Commit to one answer and a one-sentence reason.

> [!check]- Answer & Why  
> **C.** Cooling typically makes this plastic stiffer and *stronger*, but it can stretch far less before breaking. A clip has to bend a set distance, so its outer face *must* stretch a set amount. If the cold plastic cannot stretch that far, extra strength does not save it.
>
> **A** assumes properties are fixed labels. **B** confuses strong with tough.

---

### Concrete-to-Abstract Model

#### What is inside a plastic

A **polymer** is a material made of **polymer chains**: very long molecules in which a small unit repeats thousands of times. Plastics and rubbers are polymers.

Picture a bowl of long, tangled spaghetti. There are two kinds of "spring" in it:

- **Along each chain:** strong bonds, which are very stiff springs.
- **Between neighboring chains:** weak attractions, which are feeble springs.

Jiggling at ordinary temperatures rarely breaks the strong bonds, but it can overcome the weak attractions enough to let parts of chains move.

*Where the spaghetti picture breaks:* real chains are never still, and some polymers have permanent chemical links between chains, called **crosslinks**.

#### The loosening temperature

The **glass transition temperature**, $T_g$, is the temperature range around which short sections of chain gain or lose the freedom to move.

- **Below $T_g$:** sections are frozen in place. Pulling mostly stretches springs that cannot rearrange, so the material is stiff and "glassy".
- **Above $T_g$:** sections can rotate and shift, so chains can uncoil. The material gives much more.

$T_g$ is **not melting**. A plastic just above $T_g$ has not turned into a free-flowing liquid.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 320" width="100%" role="img" aria-label="Stiffness versus temperature and stress versus strain for polymers (svg_diagram)">  
<title>Polymer behavior around the glass transition (svg_diagram)</title>  
<g fill="currentColor" font-family="sans-serif" font-size="12">  
<text x="50" y="22" font-size="13" font-weight="bold">Stiffness vs. temperature</text>  
<text x="380" y="22" font-size="13" font-weight="bold">Same plastic, two temperatures</text>  
<text x="12" y="73">1000</text>  
<text x="18" y="123">100</text>  
<text x="24" y="173">10</text>  
<text x="30" y="223">1</text>  
<text x="12" y="46">MPa</text>  
<text x="128" y="262">Tg</text>  
<text x="200" y="262">temperature →</text>  
<text x="362" y="46">stress</text>  
<text x="550" y="262">strain →</text>  
<text x="405" y="70">cold (below Tg): snaps early</text>  
<text x="455" y="120">warm (above Tg): stretches far</text>  
<text x="450" y="200">bigger area = tougher</text>  
</g>  
<g stroke="currentColor" stroke-width="1.5" fill="none">  
<path d="M50 40 V240 H300" />  
<path d="M370 40 V240 H630" />  
<path d="M135 50 V240" stroke-dasharray="3 4" opacity="0.6" />  
</g>  
<g fill="none" stroke-width="3">  
<path d="M55 68 L115 72 C140 76 135 205 165 215 C195 220 210 222 235 238" stroke="`#2f80ed`" />  
<path d="M55 68 L115 72 C140 76 135 205 175 210 L290 210" stroke="`#e07a1f`" stroke-dasharray="8 4" />  
<path d="M55 68 L115 72 C135 76 140 108 175 112 L245 124 C265 130 268 190 272 238" stroke="`#27a060`" stroke-dasharray="2 4" />  
<path d="M370 240 L398 72" stroke="`#2f80ed`" />  
<path d="M370 240 C385 150 400 135 430 135 L610 145" stroke="`#e07a1f`" />  
</g>  
<path d="M370 240 C385 150 400 135 430 135 L610 145 L610 240 Z" fill="`#e07a1f`" opacity="0.15" />  
<g fill="currentColor" font-family="sans-serif" font-size="14" font-weight="bold">  
<text x="393" y="76">✕</text>  
<text x="605" y="150">✕</text>  
</g>  
<g stroke-width="3" fill="none">  
<path d="M50 292 H80" stroke="`#2f80ed`" />  
<path d="M230 292 H260" stroke="`#e07a1f`" stroke-dasharray="8 4" />  
<path d="M420 292 H450" stroke="`#27a060`" stroke-dasharray="2 4" />  
</g>  
<g fill="currentColor" font-family="sans-serif" font-size="12">  
<text x="86" y="296">tangles only</text>  
<text x="266" y="296">lightly crosslinked</text>  
<text x="456" y="296">partly crystalline</text>  
</g>  
</svg>

*Schematic shapes, not data.* The left graph uses a powers-of-ten axis, so the drop at $T_g$ for a tangled or lightly crosslinked polymer can be about a thousandfold.

#### What holds the shape above $T_g$?

```mermaid
flowchart TD
    A["Plastic or rubber at use temperature T"] --> B{"Is T below Tg?"}
    B -->|"Yes"| C["Glassy: stiff, usually little stretch, tends to snap"]
    B -->|"No"| D{"What holds the chains together?"}
    D -->|"Tangles only"| E["Softens a lot, flows when hotter"]
    D -->|"A few crosslinks"| F["Rubbery: stretches and springs back"]
    D -->|"Many crosslinks"| G["Softens somewhat, does not flow"]
    D -->|"Packed crystal regions"| H["Firm but bendy until crystals melt"]
```

"Packed crystal regions" are patches where chains line up neatly. Those patches hold firm above $T_g$, until they melt.

| Polymer | Approximate $T_g$ (varies by grade) | At 25 °C |
| --- | --- | --- |
| Natural rubber (lightly crosslinked) | −70 °C | Rubbery |
| Polyethylene, dense grade (partly crystalline) | −120 °C | Firm, bendy |
| Polypropylene, basic grade (partly crystalline) | −10 °C | Firm, bendy |
| PVC, rigid | 80 °C | Glassy, stiff |
| Polystyrene | 100 °C | Glassy, snaps easily |

**Invariant:** compare the use temperature with $T_g$ *first*, then ask what holds the chains together.

---

### Worked → Faded Practice + Misconception Repair

#### Worked Example 1: the freezer clip

The clip's outer face must stretch by a strain of 0.05 (5%) each time it is opened. The values below are **illustrative**, not data for a specific product.

| Temperature | Strength | Strain at break |
| --- | --- | --- |
| 25 °C | 30 MPa | 1.00 |
| −18 °C | 45 MPa | 0.04 |

**Step 1: Compare with $T_g$.** At 25 °C the clip is above −10 °C. At −18 °C it is below. *Why:* this tells you whether chain sections can move.

**Step 2: Check what the part demands.** It needs a strain of 0.05. *Why:* a clip is forced into a shape, so stretch is the thing to check.

**Step 3: Compare demand with limit.** Warm: $0.05 < 1.00$, so it survives. Cold: $0.05 > 0.04$, so it **snaps**.

**Step 4: Cross-check toughness** by estimating the area under each curve (a rectangle for warm, a triangle for cold):

$$
\text{warm} \approx 30 \times 1.00 = 30 \text{ N·mm per mm}^3
$$

$$
\text{cold} \approx \tfrac{1}{2} \times 45 \times 0.04 = 0.9 \text{ N·mm per mm}^3
$$

The cold clip is **1.5 times as strong** but has only about **1/33 of the toughness**.

**Step 5: Fix it.** Choose a material that can still stretch at −18 °C, such as a polyethylene or a cold-rated polypropylene grade, then test the actual clip cold.

> [!question] Faded Step  
> A natural rubber seal ($T_g \approx -70$ °C) is used on a lab freezer at −80 °C. Predict its behavior and say what a seal loses as a result.

> [!check]- Answer & Why  
> −80 °C is **below** $T_g$, so the rubber is **glassy**: stiff and prone to snap. A seal works by pressing back against its mating surface. Frozen chain sections cannot recover their shape quickly, so gaps can open and the seal can leak. Crosslinks do not help, because they matter for springing back only when the chain sections between them can move.

**A warning from 1986:** the space shuttle *Challenger* launched at about 2 °C, and a rubber O-ring seal in a rocket booster joint failed. That rubber was still above its $T_g$, but cold had made it slow to spring back. The joint design was also faulty. Rubber can lose performance *before* it turns glassy, so $T_g$ is not a safe operating limit.

#### Fibers: strength with a direction

A **fiber composite** is thin, strong fibers held in a polymer "glue" (called the **matrix**). The glue keeps the fibers in place and passes load between them.

Its strength depends on the direction of the pull. This is **anisotropy**, or direction-dependent strength. Wood behaves similarly: it splits much more easily along the grain than it breaks across it.

<!-- tapestry-visual:start id=ch01.it07.v1 -->
![Two fiber composite strips with horizontal fibers. The one pulled horizontally holds; the one pulled vertically splits parallel to the fibers without breaking them.](Attachments/ch01_it07_v1.webp)
*Same strip, two load directions: only one puts the fibers to work.*
<!-- tapestry-visual:end id=ch01.it07.v1 -->

**The rule:** ask whether the material must **break fibers** to come apart. If it can separate by breaking only glue, or the grip between glue and fiber, that is the weak direction.

#### Worked Example 2: a glass-fiber strip

All fibers run lengthwise. Cross-section: $10 \times 2 = 20$ mm². Fibers fill 50% of it. Assume fiber strength 2000 MPa and a measured across-fiber strength of 40 MPa. The design load is 5000 N.

**Along the fibers.** Count only the fibers, since they carry nearly all the load:

$$
0.50 \times 2000 = 1000 \text{ MPa}, \qquad 1000 \times 20 = 20{,}000 \text{ N}
$$

It holds, because 20,000 N exceeds 5000 N.

**Across the fibers.** No continuous fiber spans the pull, so use 40 MPa:

$$
40 \times 20 = 800 \text{ N}
$$

It **fails**, far below the design load. It is the same strip with **1/25 of the capacity**.

> [!question] Faded Step  
> A second strip has a 30 mm² cross-section with 60% fibers, using the same fiber and across-fiber strengths. Find both breaking forces. A 5000 N load acts at 90° to the fibers. What happens, and which way does the split run?

> [!check]- Answer & Why  
> **Along:** $0.60 \times 2000 = 1200$ MPa, and $1200 \times 30 = 36{,}000$ N.
>
> **Across:** $40 \times 30 = 1200$ N.
>
> The 5000 N load is across the fibers, so the strip **fails**. The split runs **parallel to the fibers**, perpendicular to the pull. Adding fibers raised the along-fiber capacity but did nothing to line any fibers up with this load.

#### Layering fibers

Real panels often stack thin layers with fibers at different angles.

| Layup | What it covers | What it costs or misses |
| --- | --- | --- |
| All layers at 0° | Very strong one way | Splits easily across |
| Half 0°, half 90° | Strong two ways | Roughly half the fibers serve each direction; weaker diagonally |
| 0°, 90° and ±45° | More even within the flat sheet | Less strength in any single direction |
| Any flat stack | In-plane loads | Layers can still peel apart through the thickness |

The glue is itself a polymer, so **both ideas combine**: heat a composite toward or past its glue's $T_g$ and the glue softens, weakening its grip on the fibers.

#### Misconception Repair

| Tempting belief | Why it fails | Replace it with |
| --- | --- | --- |
| "A plastic behaves the same at every temperature." | Chain sections move or freeze depending on temperature. | Compare use temperature with $T_g$. |
| "A fiber composite is equally strong in all directions." | Fibers help mainly along their own length. | Trace each load and ask whether fibers span it. |
| "Stronger means tougher." | The cold clip was stronger and far less tough. | Check stretch and energy, not strength alone. |

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In two or three sentences, explain why a plastic can get *stronger* when cooled and still be *easier* to snap by bending. Use the words *chain*, $T_g$ and *strain*.

> [!check]- Answer & Why  
> A strong answer: "Below $T_g$, sections of each polymer chain can no longer shift and uncoil. The plastic resists more stress but reaches its breaking point at a much smaller strain. Bending forces a certain strain, so the part snaps if that strain exceeds the cold limit."
>
> The key link is **frozen motion → less stretch**. Saying only "cold makes it brittle" names the result without the cause.

> [!question] 2. Transfer to a new part  
> A 3D-printed hook is built by stacking melted plastic lines, layer on layer. The plastic is PLA with $T_g \approx 60$ °C, mostly without crystal regions. Assume:
>
> - Strength along the printed lines is 50 MPa, and between layers 25 MPa.
> - The hook's cross-section is 40 mm², and it must hold 1200 N.
> - As printed, the load pulls the layers apart.
>
> (a) Does it hold at 25 °C? (b) What change would help? (c) Does that change make it safe on a car dashboard at 70 °C?

> [!check]- Answer & Why  
> **(a) No.** The stress is $1200 \div 40 = 30$ MPa, which exceeds the 25 MPa between layers. The bond between layers is the weak direction, much like the glue between fibers.
>
> **(b)** Print the hook in a different orientation so the pull runs **along the lines**: $30 < 50$ MPa. A curved hook pulls in more than one direction, so check every section.
>
> **(c) No.** 70 °C is above $T_g$, and with few crystal regions and no crosslinks, the plastic softens greatly. Orientation fixes the *direction* problem but not the *temperature* problem. Choose a material that stays firm well above 70 °C, and test it.

---

### Retention Anchors

**Core primitives**

- **Polymer chains:** very long repeating molecules, strong along the chain and weakly attracted to neighbors.
- **$T_g$:** the range where chain sections freeze or move.
- **Anisotropy:** strength depends on load direction.

**Causal edges**

- Cooling below $T_g$ → frozen chain sections → stiffer, less stretch, tends to snap.
- Warming above $T_g$ → chains can uncoil → behavior set by tangles, crosslinks or crystals.
- Load along fibers → fibers must break → high strength.
- Load across fibers → only glue or its grip must break → split along the fibers.

**Boundary conditions**

- "Below $T_g$ means brittle" is a tendency, not a law. Polycarbonate, used in safety glasses, stays tough far below its $T_g$ of about 150 °C.
- $T_g$ is a range. Fast hits can make a polymer act as if it were colder.
- Additives and absorbed water can shift $T_g$. Softening additives are why flexible PVC differs from rigid PVC.
- The fiber-only estimate applies to long, straight, well-bonded fibers pulled along their length. It does not cover short random fibers, angled loads or squashing loads.
- Real designs need supplier data and testing at the actual temperature and load direction.

## Chapter 1 Synthesis: Bend or Snap: What a Material Limit Is

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    T["Metal processing: alloying, working, quench, temper, grain size"] --> M["Obstacles to dislocation slip"]
    M --> Y["Yield strength, hardness, ductility"]
    PC["Polymer chains and temperature near Tg"] --> Y
    PC --> E
    FD["Fiber direction versus load direction"] --> CAP["What this part can carry today"]
    BD["Atomic bonds"] --> E["Elastic modulus E: stiffness"]

    L["Steady load and area"] --> S["Stress = F / A"]
    S --> EL["Strain = stress / E (straight part only)"]
    E --> EL
    EL --> DL["Stretch = strain x length"]

    Y --> CAP
    D["Flaws, damage, repeats, harsh surroundings"] --> CAP
    S --> C{"Stress compared with limits"}
    CAP --> C

    C -->|"below yield"| R["Springs back"]
    C -->|"past yield"| P["Permanent stretch: a possible warning"]
    C -->|"reaches the part's limit"| BR["Neck, crack or split"]
    P -->|"load keeps rising"| BR

    Y --> TO["Toughness: area under the curve"]
    H["Sudden blow: energy"] --> TO
    TO -->|"not enough energy capacity"| BR
```

### Side-by-Side Discrimination Table

| Confusable pair | Ask about the first when... | Ask about the second when... | What goes wrong if you mix them up |
| --- | --- | --- | --- |
| **Force** vs **stress** | You need the total load on a part | You compare parts or materials of different sizes | A thick part and a thin part get judged as if equally loaded |
| **Stiffness** ($E$) vs **strength** | The part deflects or stretches too much | The part stays bent or breaks | You heat treat a metal to fix sag, and it sags just as much |
| **Yield** vs **tensile strength** | The part must keep its shape | You want the peak of the curve before necking | A part survives but is permanently deformed |
| **Strength** vs **toughness** | A steady force is applied | A blow or drop delivers energy | A strong, low-stretch part snaps on impact |
| **Hardness** vs **toughness** | The surface must resist scratching or denting | The part must absorb energy without breaking | A hard surface is mistaken for a hard-to-break part |
| **Elastic** vs **permanent** stretch | The shape returns after unloading | Some stretch remains | A big springy stretch gets called ductility |
| **Work hardening** vs **quench and temper** | A metal is strengthened by deforming it | A suitable steel is strengthened by heating and cooling | Reheating undoes the strength, or an untempered part cracks |
| **Along** vs **across** fibers | The fibers themselves carry the load | The glue or its grip carries the load | The part splits far below its advertised strength |
| **Below design load** vs **overload** | The part failed at or under its rated load | You have evidence the load exceeded the rating | The real cause (flaw, cold, damage) is never found |

### Interleaved Practice Set

> [!question] Problem 1: The stretchy tie rod  
> A steel rod 2.0 m long, with a cross-section of 100 mm², carries a steady 20 kN. Its yield strength is 250 MPa and $E$ = 200 GPa. It may stretch no more than 1.0 mm.
>
> A colleague says, "Heat treat it to double the yield strength, and the stretch will halve."
>
> Does the rod stay permanently longer? Does it meet the stretch limit? Is your colleague right?

> [!check]- Answer & Why  
> **Stress:** $\sigma = 20{,}000 / 100 = 200$ MPa. This is below 250 MPa, so the rod springs back when unloaded.
>
> **Stretch:** $\Delta L = (200 / 200{,}000) \times 2000 \text{ mm} = 2.0$ mm. That is twice the limit.
>
> **The colleague is wrong.** Heat treatment can raise yield strength, but it barely changes $E$. At the same stress, the rod still stretches 2.0 mm.
>
> **A fix:** double the area to 200 mm². Stress falls to 100 MPa and stretch to 1.0 mm. A shorter rod, a smaller load or a stiffer material family could also help.

> [!question] Problem 2: Choosing a machine guard  
> A guard must stop a flying fragment. Treat each average stress below as a rough stand-in for the whole curve up to breaking.
>
| Metal | Average stress | Breaking strain | Surface |
| --- | --- | --- | --- |
| A | 800 MPa | 0.02 | Harder |
| B | 350 MPa | 0.25 | Softer |
>
> Which would you choose? What inside B lets it stretch? Name one job where A could be the better choice.

> [!check]- Answer & Why  
> **Energy per volume** is roughly average stress × breaking strain:
>
> - A: $800 \times 0.02 = 16$ MJ/m³
> - B: $350 \times 0.25 = 87.5$ MJ/m³
>
> **Choose B.** For equal volumes, it can absorb about 5.5 times as much energy. A is stronger and harder, but neither property alone measures toughness.
>
> **Why B stretches:** its dislocations can keep moving, so atoms change neighbors a few at a time.
>
> **Where A could win:** a part that sees steady or gentle loads and must resist denting or keep its shape at high stress, such as a wear surface. You would still check its brittleness.

> [!question] Problem 3: The freezer clip  
> A polypropylene clip ($T_g$ roughly −10 °C) survives the same firm push for months at 25 °C. In a −20 °C freezer, it snaps on the first push. The push is within the design load.
>
> A report says, "Cause: overload." Do you agree? Apply the three-line habit.

> [!check]- Answer & Why  
> **Compare the loads:** the push was within the design load, so the evidence does not show overload. The clip's ability to cope with that push appears to have dropped.
>
> **Look for a warning:** it snapped on the first push, apparently with no usable warning.
>
> **Likely mechanism:** below $T_g$, chain sections are largely frozen. The clip can stretch less and is more likely to snap.
>
> **Still unexplained:** whether there was a flaw or notch, whether aging or additives played a part, and how fast the push was.
>
> **Next step:** test candidate materials at −20 °C with realistic pushes. "Below $T_g$" is a tendency, so it cannot settle the question alone.

> [!question] Problem 4: One strip, two directions  
> A composite strip is 60% long, straight, well-bonded fiber by volume. The fibers have a strength of 3,000 MPa. Across the fibers, the strip splits at about 40 MPa.
>
> A 10 kN pull acts on a 200 mm² cross-section. What happens if the pull is along the fibers? Across them?

> [!check]- Answer & Why  
> **Stress:** $10{,}000 / 200 = 50$ MPa in both cases (same area assumed).
>
> **Along the fibers:** the fiber-only estimate is $0.60 \times 3000 = 1800$ MPa. The strip is well within this estimate.
>
> **Across the fibers:** 50 MPa exceeds 40 MPa, so expect it to split. The glue or its grip carries the load, and the strong fibers cannot help much.
>
> **Lesson:** "How strong is it?" needs a second question: "In which direction?"

### Novel Transfer Challenge

> [!question] The sacrificial link on a rockfall net  
> A net catches falling rocks. A replaceable metal link connects it to a concrete anchor. In one catch, the link must absorb **3,000 J**, and the force on the anchor must stay at or below **30 kN**.
>
| Steel | Tensile strength | Energy absorbed up to breaking | Behavior |
| --- | --- | --- | --- |
| Ductile | 400 MPa | 100 MJ/m³ | Large permanent stretch |
| Quenched, untempered | 1,600 MPa | 6 MJ/m³ | Almost no permanent stretch |
>
> Assume the link stretches evenly and takes all the energy. Use at most **half** of the ductile steel's energy capacity as a margin. For the quenched steel, allow it all of its capacity, to give it the best case.
>
> 1. What cross-section keeps each link's peak force at 30 kN?
> 2. How long must each link be?
> 3. Which would you choose, and what should an inspector do after a catch?
> 4. What do these numbers leave untested?

> [!check]- Answer & Why  
> **1. Area** = force / tensile strength
>
> - Ductile: $30{,}000 / 400 = 75$ mm²
> - Quenched: $30{,}000 / 1600 = 18.75$ mm²
>
> **2. Volume** = energy / usable energy per volume, then **length** = volume / area. Note that 1 MJ/m³ equals 0.001 J/mm³.
>
> - Ductile: $3000 / 0.050 = 60{,}000$ mm³, so the length is **800 mm**.
> - Quenched: $3000 / 0.006 = 500{,}000$ mm³, so the length is about **26.7 m**.
>
> **3. Choose the ductile steel.** It gives a far shorter link, keeps a margin and stretches visibly. The stronger steel is impractical here and could snap without warning.
>
> **After a catch:** measure the link and replace it if it has stretched. It has used up some of its ductility, so the next catch starts with less capacity, even though work hardening may have made it stronger. Higher strength could also send more force to the anchor.
>
> **4. Still untested:** fast loading, low temperature (which can make some steels brittle), corrosion, flaws, stress concentrations at the end fittings, repeated small hits and uneven stretching or necking. This is a learning estimate, not a safety design. A real link needs supplier data and full-scale testing.


# Without Warning: Cracks and Brittle Fracture

## Reading the Break: Ductile Tear or Brittle Snap?

## Reading the Break: Ductile Tear or Brittle Snap?

### Advance Organizer

**Where you are.** Chapter 2 is about parts that fail without warning. In Chapter 1 you met a split tanker, a jetliner and a paperclip that all broke below the limit. This unit gives you the first investigating tool: **reading the broken surface**.

**What you bring:**

- **Yield and ductility:** past its yield strength a metal stays deformed, and ductility is how far it can stretch before breaking.
- **Strong is not tough:** toughness is the energy absorbed before breaking, and a very strong material can absorb little.
- **Spoon and mug:** a spoon bends because its atoms can slip past each other a few at a time, while a mug snaps because they essentially cannot.

**The problem you will solve.** You are handed two pieces of a failed part. Did it stretch and tear, or snap? Where did the break begin?

> [!question] Entry Prediction  
> Two round rods of the same size are each pulled until they break. One is soft, low-strength steel. The other is grey cast iron, which stretches very little. Once both are in two pieces, what visible differences do you expect, if any? Write down one difference in **shape** and one in **surface**, with a reason.

> [!check]- Answer & Why  
> **Shape:** the soft steel thins into a waist before separating. The cast iron keeps almost its original diameter.
>
> **Surface:** the steel face is dull and torn-looking, often with a raised rim. The cast iron face is fairly flat and grainy.
>
> **Why:** the steel's atoms slip, so the metal flows before it parts, and that flow stays recorded in the pieces. The cast iron separates with very little flow, so there is little deformation to record. If you predicted "both are just broken", keep that guess in mind, because this unit tests it.

### Concrete-to-Abstract Model

#### Two breaks on the bench

A **signature** is the set of visible marks that identifies how something broke. Compare the two below. The shapes differ (round bar on the left, flat bar on the right) because each pattern shows most clearly on that shape.

<!-- tapestry-visual:start id=ch02.it01.v1 -->
![Side-by-side close-ups. A necked round bar with a cup-and-cone break, dull fibrous center and slanted rim, next to a flat bar with a flat glinting break and V-shaped ridges pointing to a starting spot on its left edge.](Attachments/ch02_it01_v1.jpg)
*Left: ductile cup-and-cone break. Right: brittle break with chevrons leading back to the origin.*
<!-- tapestry-visual:end id=ch02.it01.v1 -->

**Ductile fracture signature** (left):

- A **necked waist**: the part thinned locally before separating.
- A **dull fibrous center**: a rough, torn-looking middle.
- A **slanted rim**, also called a *shear lip*: an angled edge where the last ring of metal slid apart.
- On a round bar these often form a **cup-and-cone**: one half is hollowed, and the other has the matching raised shape.

**Brittle fracture signature** (right):

- Little or no thinning or bending.
- A **flat face**, roughly square to the direction of pull.
- A grainy texture, often with **glints** from tiny flat patches (*facets*).
- Often **ridges** that fan out from one spot, or stack up as V shapes called **chevrons**.

#### Why the two look different

```mermaid
flowchart TD
    L["Load pulls on the part"] --> Q{"Can atoms slip much<br/>before separating?"}
    Q -->|"Yes"| D1["Metal flows: stretches and necks"]
    D1 --> D2["Tiny holes open inside,<br/>grow and join up"]
    D2 --> D3["Ductile signature:<br/>shape change, dull fibrous face,<br/>slanted rim"]
    Q -->|"Little or none"| B1["Bonds snap with little flow"]
    B1 --> B2["Crack runs quickly<br/>through or between grains"]
    B2 --> B3["Brittle signature:<br/>no neck, flat grainy face,<br/>often ridges or chevrons"]
```

The dull look comes from all those torn hole walls, which scatter light in every direction. The glints come from flat facets, each acting like a tiny mirror.

The energy differs too. Stretching and tearing metal takes a lot of work, so a ductile break absorbs much energy and usually shows visible deformation first. A brittle break absorbs little and can arrive **without warning**.

#### Finding where it started

The **fracture origin** is the spot where the crack first formed. The crack spreads outward from there, so the marks it leaves work like arrows you read backwards.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 250" width="100%" role="img" aria-label="Chevron marks pointing back to the fracture origin (svg_diagram)">  
<title>Chevron marks pointing back to the fracture origin (svg_diagram)</title>  
<rect x="40" y="60" width="560" height="120" fill="none" stroke="currentColor" stroke-width="2" />  
<circle cx="47" cy="120" r="7" fill="currentColor" />  
<g fill="none" stroke="currentColor" stroke-width="3">  
<polyline points="170,70 110,120 170,170" />  
<polyline points="270,70 210,120 270,170" />  
<polyline points="370,70 310,120 370,170" />  
<polyline points="470,70 410,120 470,170" />  
<polyline points="560,70 500,120 560,170" />  
</g>  
<line x1="47" y1="112" x2="47" y2="38" stroke="currentColor" stroke-width="1" />  
<text x="56" y="38" font-size="16" fill="currentColor">Origin</text>  
<text x="240" y="38" font-size="16" fill="currentColor">V tips point back toward the origin</text>  
<line x1="180" y1="210" x2="440" y2="210" stroke="currentColor" stroke-width="2" />  
<polygon points="440,203 456,210 440,217" fill="currentColor" />  
<text x="250" y="238" font-size="16" fill="currentColor">Crack travelled this way</text>  
</svg>

*Flat bar's broken face, viewed head-on (svg_diagram). The crack ran left to right, and each V points left, back to where it began.*

**The invariant:** flow leaves a record in the **shape**, and the travelling crack leaves a record on the **face**. Read them in this order:

| Step | Ask | Ductile answer | Brittle answer |
| --- | --- | --- | --- |
| 1. Shape | Did it thin, stretch or bend near the break? | Clearly yes | Barely or not at all |
| 2. Face | What are the texture and angle? | Dull, fibrous, slanted rim | Flat, grainy, often glinting |
| 3. Trace | Where do ridges or V tips lead? | Often the torn center of a pulled bar | Back along ridges or V tips to one spot |

### Worked → Faded Practice + Misconception Repair

The cases below are invented for practice.

#### Worked example: a snapped hanger strap

**Report:** A flat steel strap, 40 mm wide and 10 mm thick, is found in two pieces. At the break it measures 39.8 mm by 9.95 mm. The face is flat and bright, with V-shaped ridges whose tips point toward the left edge.

**Step 1: check the shape.** Compare the cross-sectional areas.

$$
\text{before} = 40 \times 10 = 400 \text{ mm}^2,\qquad \text{after} = 39.8 \times 9.95 \approx 396 \text{ mm}^2
$$

$$
\text{shrinkage} = \frac{400-396}{400} = 1\%
$$

*Why first:* shape change is the most dependable clue, and you can measure it. A 1% change means almost no flow.

**Step 2: read the face.** It is flat and bright.  
*Why:* this agrees with step 1. Two independent clues are stronger than one.

**Step 3: trace the origin.** The V tips point left, so follow them to the left edge. The crack started there and ran rightward.  
*Why:* chevron tips point back against the direction of travel.

**Verdict:** brittle fracture, origin at the left edge. Examine that spot next for damage or a flaw.

**What you cannot yet say:** how large the load was, or why the crack formed. The face shows *how* the part broke, which is only part of the cause.

#### Faded step 1: a broken pin

> [!question] Your turn  
> A round pin was 20 mm in diameter. At the break it is 13 mm. One face is cup-shaped, with a dull fibrous middle and a slanted rim.
>
> Step 1 is set up for you: area depends on diameter squared, so the fraction of area remaining is $(13/20)^2$.
>
> Finish the shrinkage calculation, give the verdict, and say where the crack most likely began.

> [!check]- Answer & Why  
> $(13/20)^2 = 0.4225$, so the area shrank by about **58%**.
>
> **Verdict: ductile.** A large neck, a fibrous center and a slanted rim all agree.
>
> **Origin: most likely the center.** In a pulled round bar, the tiny holes usually join there first. The crack spreads outward, and the slanted rim breaks last. Notice that ductile breaks have origins too.

#### Faded step 2: a split plate

> [!question] Your turn  
> A plate's thickness is unchanged at the break, and the face is flat and grainy. On the **left** part of the face, the V tips point **right**. On the **right** part, they point **left**. Give the verdict, the origin and the crack's direction of travel.

> [!check]- Answer & Why  
> **Brittle.** The origin lies **between the two sets of chevrons**, where their tips aim. The crack ran **both ways outward** from there.
>
> **Why:** every V points back to the start. An origin does not have to be at an edge, so follow the marks instead of assuming.

#### Misconception repair: "Once it's in two pieces, all breaks look alike"

Separation is only the final event. The route there differs, and the pieces keep the evidence. A soft steel rod that necked will not regain its original outline when the halves are lined up. A broken mug's pieces match so closely that you can glue it back into shape.

In a real investigation, compare outlines by eye or in photographs. **Do not press or rub the faces together**, because that destroys the fine marks you need.

A related trap is **"a stronger part must have torn, not snapped."** A hardened steel file is very strong, yet it can snap with a flat bright face. A softer, weaker steel rod may stretch a great deal first. Strength tells you the stress a material can reach, while the signature reflects how much it deformed on the way to breaking.

#### Where the rules bend

- **Shine is the weakest clue.** Grey cast iron breaks brittly but looks fairly dull grey. Rust or rubbing after the break can also hide glints.
- **Breaks can be mixed.** A mostly flat face with thin slanted rims is mainly brittle with a little ductile tearing. Report both.
- **Twisting is different.** A ductile part broken by twisting can have a flat, swirled face, while a brittle one tends to break along a spiral. The rules above are for pulling and bending.
- **"Neither" is allowed.** Some faces carry patterns not covered here, and a paperclip worked back and forth is one to be cautious about. Do not force a verdict.

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> In two or three sentences, explain why a ductile break usually gives visible warning and a brittle break may not. Link atomic slip, shape change and energy.

> [!check]- Answer & Why  
> In a ductile material, atoms can slip, so the part stretches or bends noticeably before it separates. That flow absorbs a lot of energy and is visible to anyone watching. In a brittle break there is little slip, so little deformation or energy absorption comes before the crack runs.
>
> A strong answer connects all three links: **slip → shape change → energy absorbed**. Saying only "brittle materials are weak" misses the point, since they can be very strong.

> [!question] Judge a new report  
> A compressed-air tank bursts. The wall was 8 mm thick and measures 7.9 mm at the broken edges. The edges are flat and grainy, with very thin slanted rims. Chevrons on two separate fragments point toward the same drain fitting. A manager writes: "It is in pieces, so it was obviously over-pressurised. The steel was high-strength, so it cannot have been brittle."
>
> Give your verdict and the origin, then correct the manager.

> [!check]- Answer & Why  
> **Verdict:** mainly **brittle**. The wall thinned by only $0.1/8 = 1.25\%$, and the face is flat. The thin rims show a small amount of ductile tearing.
>
> **Origin:** at or near the **drain fitting**, where the marks from both fragments lead. That is the first place to examine.
>
> **Correction 1:** separation alone does not show over-pressure. A brittle crack can occur below the design load, so pressure records and an examination of the origin are needed. Over-pressure is still possible, but it is not yet established.
>
> **Correction 2:** high strength does not rule out brittleness. Strength and toughness are different properties, and the fracture evidence outweighs the assumption.
>
> **Why it matters:** if the team blames pressure and stops there, a flaw at the fitting could be missed in other tanks.

### Retention Anchors

**Core primitives**

- **Ductile signature:** deformation or neck, dull fibrous face, slanted rim (cup-and-cone on a pulled round bar).
- **Brittle signature:** little deformation, flat grainy face, often glints, ridges or chevrons.
- **Fracture origin:** the starting spot, found by following ridges and V tips backwards.

**Causal edges**

- Atoms slip → metal flows → shape changes and much energy is absorbed → ductile signature.
- Little slip → bonds separate with little flow → little energy is absorbed → brittle signature.
- Crack spreads from one place → marks on the face point back to it.

**Boundary conditions**

- Read **shape first, face second, marks third**.
- The face shows *how* it broke, not by itself the load or root cause.
- Shine can mislead, breaks can be mixed, and twisting follows different patterns.

**Next:** you can now find where a crack began. The next unit asks why that spot is so often a corner or a hole.

## Why Cracks Start at Corners and Holes

## Why Cracks Start at Corners and Holes

### Advance Organizer

You already know how a material behaves in a smooth bar pulled evenly. Real parts have bolt holes, grooves, steps and corners. This unit explains why those features are where cracks so often begin, and how a part can break while its calculated load per area still looks safe.

Three ideas you will reuse:

- **Scaling:** under a square root, you must multiply the input by 4 to double the result.
- **Stress:** force divided by cross-sectional area, in N/mm² (MPa).
- **Yield and ductility:** yield strength is where permanent stretching begins, and a ductile material can stretch a lot after that point before breaking.

> [!question] Entry Prediction  
> Two identical wide plates of a glass-like brittle material are pulled from top and bottom.
>
> - Plate A has a **round hole**, 8 mm wide and 8 mm tall.
> - Plate B has a **narrow oval slot**, 8 mm wide and only 2 mm tall.
>
> Both openings interrupt the same 8 mm of width, and the slot removes only a quarter as much material. Which plate breaks at the lower pull: A, B, or neither (a tie)? Write down your choice and your reason.

> [!check]- Answer & Why  
> **B breaks first.** In an idealized wide plate, the stress at the ends of the slot is about 9 times the average, compared with about 3 times at the sides of the round hole. The slot removes less material but forces a much tighter detour. The rest of this unit shows where those numbers come from.

### Intuition to Formalism

#### Concrete: the notch on a snack packet

A sealed snack packet can be hard to tear along a smooth edge. At the little V-shaped cut, it rips easily. The cut removes almost no material, so missing material cannot explain the difference. The **shape** of the edge does.

#### Representational: follow the force

Picture the pull as a set of evenly spaced lines running through the plate, each carrying an equal share of the force. A line cannot cross empty space, so it must go around any opening. The lines bunch together beside the opening. This bunching is **force-flow crowding**.

Lines close together mean more force through each square millimetre, which means higher stress.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 370" role="img" aria-label="Force flow around a round hole and a narrow slot (svg_diagram)" style="width:100%;max-width:640px">  
<title>Force flow around a round hole and a narrow slot (svg_diagram)</title>  
<g fill="none" stroke="currentColor" stroke-width="1.5" opacity="0.7">  
<path d="M40 50V310M280 50V310" />  
<path d="M75 50C75 120 85 140 85 180C85 220 75 240 75 310" />  
<path d="M105 50C105 120 101 135 101 180C101 225 105 240 105 310" />  
<path d="M135 50C135 110 111 135 111 180C111 225 135 250 135 310" />  
<path d="M150 50C150 120 117 130 117 180C117 230 150 240 150 310" />  
<path d="M170 50C170 120 203 130 203 180C203 230 170 240 170 310" />  
<path d="M185 50C185 110 209 135 209 180C209 225 185 250 185 310" />  
<path d="M215 50C215 120 219 135 219 180C219 225 215 240 215 310" />  
<path d="M245 50C245 120 235 140 235 180C235 220 245 240 245 310" />  
<path d="M360 50V310M600 50V310" />  
<path d="M395 50C395 130 405 150 405 180C405 210 395 230 395 310" />  
<path d="M425 50C425 135 424 150 424 180C424 210 425 225 425 310" />  
<path d="M455 50C455 140 434 155 434 180C434 205 455 220 455 310" />  
<path d="M470 50C470 150 437 150 437 180C437 210 470 210 470 310" />  
<path d="M490 50C490 150 523 150 523 180C523 210 490 210 490 310" />  
<path d="M505 50C505 140 526 155 526 180C526 205 505 220 505 310" />  
<path d="M535 50C535 135 536 150 536 180C536 210 535 225 535 310" />  
<path d="M565 50C565 130 555 150 555 180C555 210 565 230 565 310" />  
</g>  
<g fill="none" stroke="currentColor" stroke-width="2.5">  
<circle cx="160" cy="180" r="40" />  
<ellipse cx="480" cy="180" rx="40" ry="10" />  
<path d="M160 45V15M152 25L160 15L168 25M160 315V345M152 335L160 345L168 335" />  
<path d="M480 45V15M472 25L480 15L488 25M480 315V345M472 335L480 345L488 335" />  
</g>  
<g fill="`#d9372b`">  
<circle cx="120" cy="180" r="5" /><circle cx="200" cy="180" r="5" />  
<circle cx="440" cy="180" r="6" /><circle cx="520" cy="180" r="6" />  
</g>  
<g fill="currentColor" font-size="14" text-anchor="middle" font-family="sans-serif">  
<text x="160" y="364">Round hole: peak about 3×</text>  
<text x="480" y="364">Narrow slot: peak about 9×</text>  
</g>  
</svg>

*Red dots mark the peak stress. The lines are a sketch of the pattern, not an exact calculation, and the quoted peaks assume a very wide plate.*

A useful comparison is water flowing around a bridge pier, squeezing past its sides. The match is this: flow lines stand for force paths, and crowded lines stand for high stress. The comparison breaks in that **nothing actually travels** through a loaded plate, and water flow will not give you the correct stress numbers.

#### Abstract: peak divided by average

The **average stress** is the force divided by the area left across the opening. The **peak stress** is the highest local value, found at the edge of the opening. Their ratio is the **stress concentration factor**, $K_t$:

$$
K_t=\frac{\sigma_{peak}}{\sigma_{avg}} \qquad\text{so}\qquad \sigma_{peak}=K_t\times\sigma_{avg}
$$

Here $\sigma$ (sigma) is the symbol for stress. A smooth, uniform bar has $K_t = 1$.

The peak is very local. For a round hole in a very wide plate:

| Distance out from the hole's side edge | Local stress ÷ average |
| --- | --- |
| At the edge | 3.00 |
| Half a hole radius out | 1.52 |
| One radius out | 1.22 |
| Two radii out | 1.07 |

A crack therefore has a very specific address: the small region where the peak sits.

#### Notch sharpness

A **notch** is any groove, slot or cut that interrupts the force paths. Its **tip radius** $\rho$ (rho) is the radius of the circle that fits snugly into its sharpest end. A small radius means a sharp tip.

For an oval opening in a very wide plate, pulled across its long direction:

$$
K_t = 1 + 2\sqrt{\frac{a}{\rho}}
$$

Here $a$ is **half** the opening's length measured across the pull. The ratio $a/\rho$ describes **notch sharpness**: a deeper notch with a tighter tip is more severe.

Keep $a = 4$ mm and change only the tip radius:

| Tip radius $\rho$ | Shape (width × height) | $\sqrt{a/\rho}$ | $K_t$ |
| --- | --- | --- | --- |
| 0.25 mm | 8 × 2 mm slot | 4 | **9** |
| 1 mm | 8 × 4 mm oval | 2 | **5** |
| 4 mm | 8 × 8 mm circle | 1 | **3** |
| 16 mm | 8 × 16 mm tall oval | 0.5 | **2** |

**The rule to keep:** the more abruptly the force must turn, the higher the peak. A larger radius spreads the turn over a longer distance, so the lines crowd less.

For a notch cut into the edge of a part, use its depth as $a$. The formula then gives only a rough estimate.

### First-Principles Mechanism & Misconceptions

#### Why the edge takes the extra load

Think of the atomic bonds as a mesh of tiny springs.

1. In a solid plate, each column of springs carries its own share of the pull.
2. An opening cuts some columns, so their share must pass sideways into neighboring columns.
3. The springs can hand load sideways only by distorting, and the nearest neighbors are distorted most.
4. Those neighbors therefore stretch more than springs far away.
5. More stretch in an elastic (spring-back) material means more stress.

With a gentle, rounded boundary, the handover happens gradually over many springs. With a sharp tip, a few springs at the tip take much of it.

#### Worked Example: a holed plate

A brittle plate is 100 mm wide and 10 mm thick, with a central 20 mm round hole. It breaks locally at 200 MPa and is pulled with 80 kN (80,000 N). Does a crack start?

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Remaining area | $(100-20)\times10=800$ mm² | Force can only pass through material. |
| 2. Average stress | $80{,}000/800=100$ MPa | This is the baseline before crowding. |
| 3. Concentration factor | $K_t\approx2.5$ | Design-chart value for a hole one fifth of the width. It is below 3 because the plate is not very wide. |
| 4. Peak stress | $2.5\times100=250$ MPa | Crowding raises the stress at the hole's side edges. |
| 5. Compare | $250>200$ MPa | **A crack starts at the side of the hole.** |

With the pull running top to bottom, the crack starts at the 3 o'clock or 9 o'clock position and heads across the pull. The average of 100 MPa alone would have suggested a comfortable margin.

> [!question] Faded Example: same plate, ductile steel  
> The same holed plate is now made of steel with yield strength 250 MPa and tensile strength 400 MPa. The pull is 120 kN.
>
> 1. Find the average stress.
> 2. Find the calculated peak, using $K_t = 2.5$.
> 3. Does the plate break? Explain what happens at the hole edge.

> [!check]- Answer & Why
>
> 1. $120{,}000/800=150$ MPa.
> 2. $2.5\times150=375$ MPa.
> 3. **It should not break under this single slow pull.** The calculated peak exceeds yield, so the edge yields. Crystal planes slip, the edge stretches permanently, and neighboring material takes more of the load. The real stress there never climbs to the calculated 375 MPa, because that figure assumes purely spring-like behavior. It stays much nearer the yield level. The rest of the section, averaging 150 MPa, can carry the load.

#### Misconception: "A hole only weakens a part by the material it removes"

**Predict.** The brittle plate above has lost 20% of its cross-section to the hole. A solid plate would break at $200 \times 1000 = 200$ kN. By this idea, the holed plate should break at 80% of that, which is 160 kN.

**Refute.** A crack starts when the *peak* reaches 200 MPa. The average is then only $200/2.5 = 80$ MPa, so the force is $80 \times 800 = 64$ kN. In this idealized model the plate loses **68%** of its capacity from removing **20%** of its cross-section.

**Repair.** A hole does two things: it removes area, which raises the average, and it redirects force, which raises the peak above that average.

**Why the wrong idea survives:** in a ductile metal under one slow pull, local yielding spreads the load, so the breaking force can be close to what the remaining area predicts. Do not assume this forgiveness applies to brittle materials or to every kind of loading.

#### Misconception: "Use a stronger steel and the notch problem goes away"

A notch with $K_t = 9$ carries an average stress of 200 MPa, giving a calculated peak of 1800 MPa. Compare two illustrative steels:

| Steel | Strength figure | Behavior at the notch tip |
| --- | --- | --- |
| Ductile | yields at 350 MPa | Tip yields and becomes blunter, so load spreads. It can hold. |
| Very hard, barely yields | breaks at 1500 MPa | No meaningful relief. A crack starts. |

The steel with the much higher number fails first here. Higher strength often comes with less ductility and toughness. A stronger steel can still help if its limit stays safely above the peak and it keeps enough toughness, but strength alone does not tell you that.

#### Where this model stops

- It describes **pulling**. Squeezing and bending need their own analysis.
- $K_t$ assumes spring-like behavior, so after yielding it overstates the real peak.
- $K_t$ depends on **proportions**. Doubling both $a$ and $\rho$ leaves it unchanged.
- For an extremely sharp crack, the formula gives enormous values, yet some cracked parts still hold. Peak stress is not the whole story, and the next unit takes up that puzzle.

### Contrasting Cases

| Case | Average stress | Crowding | What to conclude |
| --- | --- | --- | --- |
| Slot lying **across** the pull | Raised slightly or more, depending on plate width | Severe | Likely starting point |
| Same slot lying **along** the pull | Barely changed | Mild | Force paths hardly need to turn |
| **Sharp** inside corner at a step | Set by the smaller section | Severe | Crack starts in the corner |
| Same step with a **fillet** (rounded inside corner) | Same | Much lower | Same section, lower peak |
| **Non-example:** a bar thinned evenly, with long gentle transitions | Raised | Almost none, $K_t \approx 1$ | Removing material is not the same as concentrating stress |

**A real case.** Some American-built Liberty cargo ships of the Second World War suffered severe hull cracking. Many cracks started at the square corners of the large deck openings. Other factors also mattered, but the corners help explain *where* cracks began. Rounding and reinforcing those corners was one of the fixes.

**Reading a broken part.** When you trace the markings on a fracture surface back to the origin, check what shape was there. A hole edge, tool groove or sharp corner at the origin is strong evidence, though a hidden flaw in the material can also be responsible.

```mermaid
flowchart TD
    A["Part is pulled"] --> B["Find holes, notches, steps and inside corners"]
    B --> C["Judge which forces the tightest turn across the pull"]
    C --> D["Estimate peak = Kt × average"]
    D --> E{"Does peak exceed yield or breaking limit?"}
    E -->|"No"| F["No crack expected there from this pull"]
    E -->|"Yes, material can yield"| G["Local yielding spreads load; check the remaining section"]
    E -->|"Yes, material cannot yield"| H["Crack starts at the peak"]
```

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism  
> In your own words, why is the stress at the side of a hole higher than the average? Why does rounding a corner help?

> [!check]- Answer & Why  
> The force cannot cross the empty space, so it passes into the neighboring material. The handover is concentrated close to the edge, which stretches and is stressed the most. A larger radius lets the force change direction over a longer distance, sharing the turn among more material. Note that "less area" explains only the higher average, not the local peak.

> [!question] 2. Discrimination  
> Rank these from lowest to highest $K_t$, all in very wide plates:
>
> - **P:** a round hole
> - **Q:** a smooth, uniform bar with no features
> - **R:** an 8 × 2 mm oval slot with its long side across the pull
> - **S:** the same slot turned so its long side runs along the pull

> [!check]- Answer & Why  
> **Q (1) < S (1.5) < P (3) < R (9).**  
> For S, the half-width across the pull is now $a = 1$ mm, and the tip radius is that of the flatter side, $\rho = 16$ mm. So $K_t = 1 + 2\sqrt{1/16} = 1.5$. R and S remove identical material, yet their peaks differ sixfold because orientation decides how far the force must detour.

> [!question] 3. Novel transfer: an incident report  
> A steel lifting bracket cracked from a sharp inside corner. The workshop remade it from a harder, higher-strength steel with the same drawing. It cracked again. The inspection record shows every listed dimension passed. The drawing gives no corner radius.
>
> What was misjudged, and what two changes would you make?

> [!check]- Answer & Why  
> **The shape was the unaddressed problem.** The corner still crowded the force, and the harder steel may have lost the ability to yield and relieve the peak.
>
> Two changes:
>
> 1. Specify a **minimum corner radius** (a generous fillet) on the drawing and have inspection measure it.
> 2. Select the steel for adequate strength **and** ductility and toughness, not the highest strength figure.
>
> The completed checklist did not protect anyone, because it never asked about the feature that controlled the failure. Also confirm the actual loads and examine the fracture surface, since a sharp corner is a strong suspect but the report alone does not prove it was the only cause.

> [!question] 4. Spiral link: square roots and stress  
> A slot has $a = 9$ mm and $\rho = 1$ mm, and the average stress is 40 MPa.
>
> 1. Find $K_t$ and the peak stress.
> 2. What tip radius would bring $K_t$ down to 4?

> [!check]- Answer & Why
>
> 1. $K_t = 1 + 2\sqrt{9} = 7$, so the peak is $7 \times 40 = 280$ MPa.
> 2. $4 = 1 + 2\sqrt{9/\rho}$ gives $\sqrt{9/\rho} = 1.5$. Squaring, $9/\rho = 2.25$, so $\rho = 4$ mm.
>
> The radius had to be multiplied by 4 to halve the root term from 3 to 1.5. $K_t$ itself does not halve, because of the "1 +" in front. These are elastic estimates for an oval-like slot in a very wide plate.

### Retention Anchors

**Primitives**

- **Force-flow crowding:** force detours around openings and bunches beside them.
- **Stress concentration factor:** $K_t$ = peak stress ÷ average stress.
- **Notch sharpness:** depth compared with tip radius, $a/\rho$.

**Causal links**

- Abrupt turn in the force path → crowding → high local stress.
- Larger tip radius → gentler turn → lower peak.
- Peak above yield in a ductile material → local yielding → load spreads.
- Peak above the limit with no yielding → a crack starts there.

**Refuted**

- ✗ "A hole costs only the material it removes." It also raises the local peak.
- ✗ "A stronger material is automatically safer at a notch." Losing ductility and toughness can outweigh the extra strength.
- ✗ "All dimensions passed, so the part was safe." A check cannot catch a requirement that was never written.

## The Critical Crack: Energy Bookkeeping and Fracture Toughness

## The Critical Crack: Energy Bookkeeping and Fracture Toughness

### Advance Organizer

**Position:** Chapter 2 of 9, *Without Warning: Cracks and Brittle Fracture*. Unit 16 of 51.

**You already have:**

- **Square and square root:** doubling a number multiplies its square by 4, and taking a square root undoes squaring.
- **Stored elastic energy:** work done stretching something elastically is held in it, like energy in a stretched spring, and can be released.
- **Strong is not tough:** strength is the stress a material can carry, while toughness is the energy it absorbs before breaking.
- **Cracks start at corners and holes:** force flow crowds around sharp features, raising the local stress far above the average.

**The problem this unit solves:** a part has a crack. Will it sit there, or will it run across the part and break it?

A crack is so sharp that a "peak ÷ average" stress factor becomes huge and stops being a useful guide. This unit uses a different tool: an energy budget.

> [!question] Entry Prediction  
> A plate is safe with cracks up to 8 mm deep when stretched at 100 MPa (100 newtons on each square millimetre). The load is doubled to 200 MPa. What is the largest safe crack now?
>
> **A)** 8 mm **B)** 4 mm **C)** 2 mm **D)** Cracks do not matter while the stress is below yield strength.
>
> Commit to one answer and a reason.

> [!check]- Answer & Why  
> **C, 2 mm.** The energy available to drive a crack depends on stress *squared*. Doubling the stress must be offset by a crack one quarter as deep.
>
> **B** assumes a straight trade between stress and crack size. **A** and **D** ignore that a crack can run while most of the part is well below yield.

### Concrete-to-Abstract Model

#### Grounded case: one pin, two balloons

|  | Slack balloon | Inflated balloon |
| --- | --- | --- |
| Pin and rubber | Same | Same |
| Stored elastic energy | Very little | A lot |
| Result of pricking | A small hole | A rip that runs across the balloon |

The pin only makes a starting flaw. The **stored energy** decides whether the flaw grows.

A glass cutter uses the same idea. A shallow scratch is made first, then a gentle bend snaps the sheet along it.

#### The structural picture

A stretched plate stores energy throughout. Next to a crack, the material can no longer pull across the gap, so it relaxes and gives up some of that energy. A deeper crack relaxes a region that is both **taller and wider**, so the region's area grows with the square of the depth.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 760 360" role="img" style="width:100%;height:auto;font-family:sans-serif;font-size:13px">  
<title>Crack energy budget (svg_diagram)</title>  
<desc>Left: a stretched plate with an edge crack of depth a and a relaxed triangular zone. Right: cost rises in a straight line, release rises as a curve, and cost minus release peaks at the critical crack depth.</desc>  
<rect x="60" y="70" width="240" height="220" fill="none" stroke="currentColor" stroke-width="2" />  
<path d="M60 100 L140 180 L60 260 Z" fill="`#f39c12`" opacity="0.35" />  
<path d="M60 173 L140 180 L60 187 Z" fill="currentColor" />  
<path d="M120 68 V35 M113 45 L120 35 L127 45 M240 68 V35 M233 45 L240 35 L247 45 M120 292 V325 M113 315 L120 325 L127 315 M240 292 V325 M233 315 L240 325 L247 315" fill="none" stroke="currentColor" stroke-width="2" />  
<text x="180" y="40" text-anchor="middle" fill="currentColor">stress σ</text>  
<path d="M60 205 H140 M60 199 V211 M140 199 V211" stroke="currentColor" fill="none" />  
<text x="100" y="222" text-anchor="middle" fill="currentColor">depth a</text>  
<text x="148" y="178" fill="currentColor">crack tip</text>  
<path d="M95 125 L150 110" stroke="currentColor" fill="none" />  
<text x="154" y="108" fill="currentColor">relaxed zone</text>  
<text x="154" y="124" fill="currentColor">(area grows as a²)</text>  
<text x="180" y="270" text-anchor="middle" fill="currentColor">rest stays loaded</text>  
<path d="M440 40 V300 M440 270 H720" stroke="currentColor" fill="none" stroke-width="1.5" />  
<text x="440" y="30" text-anchor="middle" fill="currentColor">energy</text>  
<text x="720" y="320" text-anchor="end" fill="currentColor">crack depth a</text>  
<path d="M440 270 L704 72" stroke="`#e74c3c`" stroke-width="3" fill="none" />  
<path d="M440 270 Q572 270 704 52.2" stroke="`#2e86de`" stroke-width="3" fill="none" />  
<path d="M440 270 Q572 171 704 289.8" stroke="`#8e44ad`" stroke-width="3" fill="none" stroke-dasharray="8 4" />  
<path d="M560 270 V180" stroke="currentColor" stroke-dasharray="3 3" fill="none" />  
<text x="560" y="287" text-anchor="middle" fill="currentColor">critical depth</text>  
<text x="525" y="180" text-anchor="end" fill="`#e74c3c`">cost (∝ a)</text>  
<text x="670" y="48" text-anchor="end" fill="`#2e86de`">release (∝ a²)</text>  
<text x="640" y="210" fill="`#8e44ad`">cost − release</text>  
</svg>

The dashed purple curve is the net energy bill. Before its peak, growing the crack needs extra energy from outside. **After its peak, growth pays for itself**, and the crack runs.

#### Step 1: Count the energy on offer

Under a straight-line (elastic) stress–strain graph, stored energy per unit volume is the triangle's area. With strain $\varepsilon = \sigma/E$, where $E$ is the elastic modulus:

$$
\text{energy per volume}=\tfrac12\,\sigma\,\varepsilon=\frac{\sigma^2}{2E}
$$

For a plate of thickness $t$, full elasticity analysis shows that a crack of depth $a$ releases about as much energy as fully relaxing an area $\pi a^2$:

$$
\text{Release}\approx\frac{\sigma^2}{2E}\times\pi a^2 t
$$

The triangle in the drawing is a simplified picture. Real relaxation fades out gradually. The part to remember is $\sigma^2 a^2$.

#### Step 2: Count the price

Let $R$ be the **energy needed to extend the crack**, per square metre of new crack (J/m²). It pays for breaking atomic bonds and for any dislocation slip (permanent deformation) near the tip.

$$
\text{Cost}=R\times a\,t
$$

| Crack depth | Cost, relative | Release at fixed stress, relative |
| --- | --- | --- |
| $a$ | 1 | 1 |
| $2a$ | 2 | 4 |
| $4a$ | 4 | 16 |

#### Step 3: Test the next small step

The existing crack is already there. The only question is whether the **next** small extension $\Delta a$ pays for itself.

- Extra cost: $R\,t\,\Delta a$
- Extra release: $\dfrac{\sigma^2\pi t}{2E}\left[(a+\Delta a)^2-a^2\right]\approx\dfrac{\sigma^2\pi a}{E}\,t\,\Delta a$

The term $(\Delta a)^2$ is dropped because a tiny number squared is far tinier. Set release at least equal to cost and cancel $t\,\Delta a$:

$$
\frac{\sigma^2\pi a}{E}\ge R
$$

The depth at which the two sides are equal is the **critical crack size**, $a_c$:

$$
a_c=\frac{ER}{\pi\sigma^2}\qquad\Longleftrightarrow\qquad \boxed{\sigma_f\sqrt{a}=\sqrt{\frac{ER}{\pi}}=\text{constant}}
$$

Here $\sigma_f$ is the failure stress for a crack of depth $a$. For one material and geometry, $E$ and $R$ are fixed, so **doubling the stress quarters the tolerable crack**.

#### Step 4: Package it as a material property

Engineers combine the loading on a crack into one number, $K$:

$$
K=Y\sigma\sqrt{\pi a}
$$

- $\sigma$: stress in the part, away from the crack.
- $a$: depth of an edge crack, or **half** the length of a crack buried inside. Use **metres**.
- $Y$: a shape correction. It is 1.0 for a small crack through the middle of a wide plate, and about 1.12 for a shallow edge crack.

The crack runs when $K$ reaches $K_{Ic}$, the **fracture toughness**: the material's resistance to a sharp crack running, in $\text{MPa}\sqrt{\text{m}}$. It connects directly to the energy budget: $K_{Ic}\approx\sqrt{ER}$.

| Material (room temperature, typical) | Yield strength (MPa) | $K_{Ic}$ ($\text{MPa}\sqrt{\text{m}}$) |
| --- | --- | --- |
| Window glass | No yielding | about 0.75 |
| Aluminium alloy 7075-T651 | 495 | 24 |
| Aluminium alloy 2024-T3 | 345 | 44 |
| Steel 4340, tempered at 260 °C | 1640 | 50 |
| Steel 4340, tempered at 425 °C | 1420 | 87 |

The labels after each alloy name identify its composition and heat treatment. Actual values vary with processing and with direction in the material.

This is **not** the same measurement as the toughness in the earlier unit:

| Toughness | Fracture toughness |
| --- | --- |
| Energy absorbed per volume before breaking | Resistance to an existing sharp crack running |
| Area under the stress–strain curve | $K$ value at which the crack runs |
| Describes material that starts uncracked | Describes material that is already cracked |

#### The judgment procedure

```mermaid
flowchart TD
    A["Gather stress, crack size a, shape factor Y, toughness"] --> B["Compute K = Y × stress × √(π × a)"]
    B --> C{"K at or above fracture toughness?"}
    C -- "Yes" --> D["Crack runs: sudden brittle fracture"]
    C -- "No" --> E{"Stress on the uncracked remainder at or above yield?"}
    E -- "Yes" --> F["Remaining section yields: overload failure"]
    E -- "No" --> G["Holds for this load and this crack size"]
```

### Worked -> Faded Practice + Misconception Repair

#### Worked example: a high-strength steel strap

**Given:** 4340 steel tempered at 260 °C, so $\sigma_y=1640$ MPa and $K_{Ic}=50\ \text{MPa}\sqrt{\text{m}}$. The working stress is 820 MPa, half of yield. Inspection finds a shallow edge crack 1.5 mm deep ($Y=1.12$). Assume the strap is thick and wide compared with the crack.

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Convert units | $a=0.0015$ m | $K_{Ic}$ contains metres. |
| 2. Find crack loading | $K=1.12\times820\times\sqrt{\pi\times0.0015}\approx63$ | This is what the load and crack demand. |
| 3. Compare | $63>50$ | Demand exceeds resistance, so the crack runs. |
| 4. Find the critical depth | $a_c=\dfrac1\pi\left(\dfrac{50}{1.12\times820}\right)^2\approx0.94$ mm | This shows how far past the limit the crack is. |
| 5. Find the failure stress | $\sigma_f=\dfrac{50}{1.12\sqrt{\pi\times0.0015}}\approx650$ MPa | The strap breaks before reaching its working stress. |

**Verdict:** remove the strap from service. It would fail at about **40% of its yield strength**.

**The square law on this strap:**

| Stress (MPa) | Critical depth $a_c$ (mm) |
| --- | --- |
| 205 | 15 |
| 410 | 3.8 |
| 820 | 0.94 |

Each doubling of stress divides $a_c$ by four.

#### Faded practice: choosing an aluminium alloy

> [!question] Complete steps 2 to 4  
> A panel carries 250 MPa and may develop a shallow edge crack ($Y=1.12$) 4 mm deep. Candidates are 7075-T651 (stronger) and 2024-T3 (weaker).
>
> **Step 1, done for you:** $Y\sigma=1.12\times250=280$ MPa.
>
> **Step 2:** find $a_c$ for 7075-T651.
>
> **Step 3:** find $a_c$ for 2024-T3.
>
> **Step 4:** state which panel survives the 4 mm crack, and why.

> [!check]- Answer & Why  
> **Step 2:** $a_c=\dfrac1\pi\left(\dfrac{24}{280}\right)^2=0.0023$ m, or **2.3 mm**.
>
> **Step 3:** $a_c=\dfrac1\pi\left(\dfrac{44}{280}\right)^2=0.0079$ m, or **7.9 mm**.
>
> **Step 4:** 7075-T651 fails, because 4 mm exceeds 2.3 mm. 2024-T3 holds, because 4 mm is below 7.9 mm.
>
> **Why:** toughness is squared in $a_c$. An alloy with about 1.8 times the toughness tolerates about 3.4 times the crack depth, despite its lower yield strength.

#### Misconception 1: "A tiny flaw is harmless whatever the stress"

**Repair:** "tiny" has meaning only when compared with $a_c$, and $a_c$ shrinks with stress squared.

For window glass, an edge scratch 0.1 mm deep gives a failure stress of about 38 MPa. A scratch 0.01 mm deep gives about 120 MPa. In the steel strap, raising the stress shrinks the limit from 15 mm to under 1 mm.

#### Misconception 2: "High yield strength guarantees crack tolerance"

**Repair:** yield strength and fracture toughness answer different questions.

- **Yield strength:** at what stress does the material start to deform permanently?
- **Fracture toughness:** at what crack loading does an existing crack run?

Compare the two 4340 steels at the same 820 MPa:

| Tempering temperature | Yield strength (MPa) | Critical depth (mm) |
| --- | --- | --- |
| 260 °C | 1640 | 0.94 |
| 425 °C | 1420 | 2.9 |

The steel with about 13% **less** yield strength tolerates about **three times** the crack depth. This is the strength–toughness trade-off, set here by quench-and-temper treatment. A stronger material is not automatically a tougher one.

High strength can also tempt a designer to raise the working stress, which shrinks $a_c$ further.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Without quoting the boxed formula, explain why doubling the stress cuts the critical crack size to one quarter.

> [!check]- Answer & Why  
> Stored energy per volume depends on stress squared, so doubling the stress makes four times as much energy available from each relaxed volume.
>
> The size of the region relaxed by the next crack step is proportional to crack depth. The price of that step stays the same. So the crack needs only one quarter of the depth for the step to pay for itself.

> [!question] 2. Judge a design change  
> A clamp arm is made from 4340 tempered at 425 °C and works at 700 MPa. A proposal switches to 4340 tempered at 260 °C, makes the arm thinner, and raises the stress to 810 MPa. The proposer says: "The margin against yield is unchanged, so safety is unchanged."
>
> The shop can reliably detect edge cracks only if they are at least 2 mm deep ($Y=1.12$). Accept or reject?

> [!check]- Answer & Why  
> **Reject.**
>
|  | Current | Proposed |
| --- | --- | --- |
| Yield ÷ working stress | about 2.0 | about 2.0 |
| Critical depth | about 4.0 mm | about 0.97 mm |
| Compared with the 2 mm detection limit | Detectable before critical | Can be critical yet missed |
>
> **Why:** the claim checks only yielding. Lower toughness and higher stress each shrink $a_c$, and both act as squares. The current arm holds with a 2 mm crack. The proposed arm does not.

> [!question] 3. Find the limit of the rule  
> A plate with a 9 mm crack fractures at 100 MPa. Its yield strength is 400 MPa. A colleague predicts that with a 0.09 mm crack it will fracture at 1000 MPa. Evaluate this, assuming the same geometry factor.

> [!check]- Answer & Why  
> The arithmetic follows the square-root rule: the crack is 100 times smaller, so the calculated fracture stress is 10 times larger.
>
> The physical prediction is **wrong**. The plate reaches its 400 MPa yield strength long before 1000 MPa. The energy budget assumed that the plate stays almost entirely elastic, and widespread yielding breaks that assumption. Check both crack fracture and yielding, and take whichever comes first.

### Retention Anchors

**Core primitives**

| Primitive | Meaning |
| --- | --- |
| Energy released | Stored elastic energy freed as a crack grows; scales as $\sigma^2a^2$ |
| Energy to extend | Price of new crack; scales as $a$ |
| Critical crack size $a_c$ | Depth at which the next step pays for itself |
| Fracture toughness $K_{Ic}$ | Crack loading at which a sharp crack runs |

**Causal edges**

- Higher stress → more stored energy → smaller $a_c$ (inverse square).
- Higher fracture toughness → larger $a_c$ (square).
- $Y\sigma\sqrt{\pi a}\ge K_{Ic}$ → the crack runs.
- Same material and geometry → $\sigma_f\sqrt a$ stays roughly constant.

**Boundary conditions**

- The material near the crack is mostly elastic, with only a small zone of yielding at the tip.
- Very small cracks or very tough materials may lead to yielding first.
- $K_{Ic}$ is the value for thick sections. Thin sheet often resists cracking more, so test data must match the part.
- $K_{Ic}\approx\sqrt{ER}$ omits a correction of about 10% or less for thick sections.
- $Y$ changes with crack shape and with crack size relative to part width.
- Real designs keep a safety margin below $a_c$, because stress, crack size and toughness are all uncertain.

## Cold Steel and Welded Hulls: The Wartime Ship Fractures

## Cold Steel and Welded Hulls: The Wartime Ship Fractures

### Advance Organizer

You know that a crack becomes dangerous when it reaches the **critical crack size**, and that **fracture toughness** sets that size. This unit adds a catch: **in many common steels, toughness is not a fixed number. It can collapse when the steel gets cold.**

In January 1943 the new tanker *SS Schenectady* cracked nearly in two while tied up at its dock in Portland, Oregon. The water was calm. The air was about −3 °C. The estimated stress in the deck was only about 70 MPa, while ship steel of that kind typically began to yield at about 235 MPa.

This was part of a wider pattern. American yards were building welded ships at great speed, including about 2,700 Liberty cargo ships, and roughly a thousand welded merchant ships logged fracture damage. A few broke completely apart.

The problem you will learn to solve: **is a steel that seems tough in a warm room safe in a cold, notched, welded structure, and what test would tell you?**

> [!question] Entry Prediction  
> A plate of ship steel bends and stretches nicely when tested at 20 °C. The same plate is built into a hull and cooled to −3 °C. Which do you expect?
>
> A. It becomes a little stronger and stays about as tough.  
> B. It becomes a little stronger but may lose most of its toughness.  
> C. It becomes weaker, so it breaks.
>
> Commit to one, and say why.

> [!check]- Answer & Why  
> **B.** Cooling *raises* the yield strength of this kind of steel, so "it got weak" is not the explanation. The higher resistance to yielding is part of the trouble: the metal has a harder time deforming, so at a sharp flaw it can split before it stretches. Stronger and more brittle can happen together.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete. Hit a notched bar and see what it soaks up

The **impact test**, usually called the **Charpy test**, uses a small square bar, 10 mm × 10 mm in cross-section, with a V-shaped notch cut in one face. A swinging hammer strikes the face opposite the notch.

The hammer starts at a known height. After breaking the bar, it swings up the other side. **The lower it rises, the more energy the bar absorbed.**

<!-- tapestry-visual:start id=ch02.it04.v1 -->
![A pendulum hammer falls from a high release position, breaks a notched bar on two supports, and swings up to a lower height on the other side.](Attachments/ch02_it04_v1.jpg)
*Energy absorbed by the bar equals the energy the hammer no longer has: less rise means a tougher bar.*
<!-- tapestry-visual:end id=ch02.it04.v1 -->

**Worked example.** A 20 kg hammer is released from 1.50 m.

| Bar temperature | Rise height | Height lost | Energy absorbed $= mg \times$ height lost |
| --- | --- | --- | --- |
| Warm | 0.50 m | 1.00 m | $20 \times 9.81 \times 1.00 \approx 196$ J |
| Cold | 1.40 m | 0.10 m | $20 \times 9.81 \times 0.10 \approx 20$ J |

*Why this works:* $mg$ is the hammer's weight, a force, and force × distance is work. The missing height is the work spent breaking the bar. These illustrative results show a bar absorbing about one tenth as much energy when cold.

#### Step 2: Representational. Test at many temperatures

Break a set of identical bars, each at a different temperature, and plot the energy. The numbers below are **illustrative**, not data from a particular ship.

| Temperature (°C) | −40 | −20 | 0 | +20 | +40 | +60 |
| --- | --- | --- | --- | --- | --- | --- |
| Steel A, energy (J) | 6 | 10 | 18 | 55 | 110 | 130 |
| Steel B, energy (J) | 35 | 90 | 160 | 190 | 195 | 195 |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 330" width="100%" role="img" font-family="sans-serif" font-size="13">  
<title>Charpy energy against temperature for steels A and B (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="1.5" fill="none"><path d="M70 20 V270 H560" /></g>  
<line x1="70" y1="237.6" x2="560" y2="237.6" stroke="#888" stroke-dasharray="6 4" />  
<text x="470" y="231" fill="currentColor">27 J level</text>  
<line x1="247.6" y1="30" x2="247.6" y2="270" stroke="#888" stroke-dasharray="2 4" />  
<text x="241" y="45" text-anchor="end" fill="currentColor">service: −3 °C</text>  
<polyline points="70,262.8 166,258 262,248.4 358,204 454,138 550,114" fill="none" stroke="`#d9534f`" stroke-width="3" />  
<polyline points="70,228 166,162 262,78 358,42 454,36 550,36" fill="none" stroke="`#3b82c4`" stroke-width="3" />  
<text x="470" y="105" fill="`#d9534f`">Steel A</text>  
<text x="470" y="58" fill="`#3b82c4`">Steel B</text>  
<g fill="currentColor" text-anchor="middle"><text x="70" y="290">−40</text><text x="166" y="290">−20</text><text x="262" y="290">0</text><text x="358" y="290">20</text><text x="454" y="290">40</text><text x="550" y="290">60</text><text x="315" y="315">Temperature (°C)</text></g>  
<g fill="currentColor" text-anchor="end"><text x="62" y="274">0</text><text x="62" y="154">100</text><text x="62" y="34">200</text></g>  
<text x="18" y="150" fill="currentColor" text-anchor="middle" transform="rotate(-90 18 150)">Energy absorbed (J)</text>  
</svg>

Steel A has a low "shelf" when cold, a high shelf when warm, and a climb between them. The temperature region where behaviour switches is the **ductile-to-brittle transition temperature**. ("Ductile" means it deforms before breaking; "brittle" means it snaps with little deformation.)

Because the switch is usually gradual, engineers pin it down with an agreed energy level. Here we use **27 J**, a level common in structural steel specifications.

**Worked example: where does Steel A cross 27 J?**

1. It absorbs 18 J at 0 °C and 55 J at 20 °C, so the crossing lies between them.
2. It needs $27 - 18 = 9$ J of the $55 - 18 = 37$ J rise.
3. Assuming a straight line between points: $0 + 20 \times \frac{9}{37} \approx 5$ °C.

*Why it matters:* service at −3 °C is **below** A's transition temperature of about 5 °C. A room-temperature result of 55 J says nothing reassuring about that hull.

> [!question] Faded Example  
> Using the table and graph: (1) Does Steel A pass 27 J at +20 °C? (2) Estimate its energy at −3 °C, assuming a straight line between −20 °C and 0 °C. (3) What can you say about Steel B's 27 J transition temperature?

> [!check]- Answer & Why
>
> 1. **Yes**, 55 J is above 27 J.
> 2. −3 °C is 17 of the 20 degrees from −20 to 0, so $10 + 8 \times \frac{17}{20} \approx 17$ J. **It fails at service temperature.**
> 3. B still absorbs 35 J at −40 °C, so its crossing is **below −40 °C**. The data do not say how far below, because nothing colder was tested.

#### Step 3: Abstract. The rule

> **A toughness value belongs to a temperature.** Judge a steel at the coldest temperature at which it can be stressed, not the temperature at which it was convenient to test.

### First-Principles Mechanism & Misconceptions

#### Why cold steel snaps: a race between two stresses

At the tip of a flaw, stress climbs until one of two things happens:

- **Slip:** dislocations (line-shaped defects in the atomic rows) move, the metal yields, and the flaw tip blunts.
- **Cleavage:** atomic bonds fail across a flat plane, splitting grain after grain.

Iron in ordinary structural steel has a **body-centred cubic** arrangement: an atom at each corner of a cube and one in the middle. In this arrangement, moving a dislocation takes help from the atoms' thermal jiggling. Cool the steel, the jiggling weakens, and the stress needed for slip **rises steeply**. The stress needed for cleavage **changes little**. Whichever is reached first wins.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 310" width="100%" role="img" font-family="sans-serif" font-size="13">  
<title>Yield stress and cleavage stress against temperature, schematic (svg_diagram)</title>  
<path d="M60 20 V260 H560" fill="none" stroke="currentColor" stroke-width="1.5" />  
<path d="M75 45 C150 130 260 190 545 215" fill="none" stroke="`#d9534f`" stroke-width="3" />  
<path d="M75 135 L545 122" fill="none" stroke="`#3b82c4`" stroke-width="3" />  
<line x1="163" y1="30" x2="163" y2="260" stroke="#888" stroke-dasharray="5 4" />  
<text x="105" y="50" fill="`#d9534f`">Stress needed to yield</text>  
<text x="360" y="112" fill="`#3b82c4`">Stress needed to cleave</text>  
<text x="112" y="245" fill="currentColor" text-anchor="middle">Brittle side</text>  
<text x="370" y="245" fill="currentColor" text-anchor="middle">Ductile side: yields first</text>  
<text x="163" y="278" fill="currentColor" text-anchor="middle">transition</text>  
<text x="300" y="300" fill="currentColor" text-anchor="middle">Colder ← Temperature → Warmer</text>  
<text x="25" y="140" fill="currentColor" text-anchor="middle" transform="rotate(-90 25 140)">Stress</text>  
</svg>

A **notch** makes this worse twice over. It concentrates stress, and the bulk metal around its root holds that small region so it cannot easily flow sideways. Slip is delayed, and the local stress can climb to the cleavage level. Thick plate and sudden loading push the same way.

#### What lower toughness does to the critical crack

For a crack running right through a wide plate, with total length $2a$:

$$
a_c = \frac{1}{\pi}\left(\frac{K_c}{\sigma}\right)^2
$$

Here $K_c$ is fracture toughness (in MPa√m), $\sigma$ is the pulling stress, and $a_c$ is the critical half-length (in m).

**Worked example** with illustrative values and $\sigma = 100$ MPa:

| Condition | $K_c$ | $a_c$ | Critical total length $2a_c$ |
| --- | --- | --- | --- |
| Warm | 100 | $\frac{1}{\pi}(1.0)^2 = 0.318$ m | about 64 cm |
| Cold | 40 | $\frac{1}{\pi}(0.4)^2 = 0.051$ m | about 10 cm |

Toughness fell by a factor of 2.5, so critical size fell by $2.5^2 = 6.25$. Welding can also leave **residual stress**: stress locked into the metal as hot weld material cools and tries to shrink while its surroundings hold it. If that and a sharp corner raise the local $\sigma$ to about 200 MPa, the cold estimate drops to about **2.5 cm**. (This is a rough estimate, since the formula assumes a uniform stress.)

> [!question] Faded Example  
> A plate has $K_c = 120$ MPa√m warm and 50 MPa√m cold, with $\sigma = 150$ MPa. Find the critical total crack length in each case.

> [!check]- Answer & Why  
> Warm: $a_c = \frac{1}{\pi}(0.8)^2 \approx 0.204$ m, so $2a_c \approx$ **41 cm**.  
> Cold: $a_c = \frac{1}{\pi}(0.333)^2 \approx 0.035$ m, so $2a_c \approx$ **7 cm**.  
> *Why:* toughness enters as a square. A 7 cm crack that was far from critical in warm weather is about critical in the cold.

#### Why welding changed the outcome

A **riveted** hull joins overlapping plates with metal pins. A **welded** hull melts the joint edges so they freeze into one continuous piece. This gives the key difference between **welded and riveted crack paths**: a crack reaching the edge of a riveted plate has no continuous metal to run into, while a welded joint offers a bridge to the next plate.

```mermaid
flowchart TD
    C["Steel is below its transition temperature"] --> I["Fast brittle crack starts"]
    N["Sharp flaw: square corner or weld defect"] --> I
    S["Pulling stress: loads plus locked-in weld stress"] --> I
    I --> J{"Crack reaches a plate joint"}
    J -->|"Welded: continuous metal"| R["Can run into the next plate and split the hull"]
    J -->|"Riveted: separate plates"| T["Tends to stop unless a new crack starts"]
```

Welding was not the sole cause. Sharp hatch corners, weld defects and steel with poor cold toughness all contributed. Remedies included rounding and reinforcing corners, better welding, riveted "crack stopper" straps and tougher steel. Ships today are still welded.

#### Misconception: "Tough in a warm lab means tough anywhere"

> [!question] Predict  
> A supplier's certificate shows that a steel plate passed its strength, stretch and 20 °C impact requirements. The plate will be welded into a frame used at −25 °C. Is every box ticked enough to approve it?

> [!check]- Answer & Why  
> **Refute:** No. Each box can be truthfully ticked while the plate is brittle at −25 °C. Steel A above passes at +20 °C with 55 J and has only about 9 J at −25 °C.
>
> **Repair:** Ask whether the test conditions cover the service conditions. A passed checklist only answers the questions written on it.

A related trap is **"stronger means tougher."** Cooling this steel raises its yield strength while lowering its toughness.

#### The test data that would settle it

| Ask for | Reason |
| --- | --- |
| Impact results at the temperature the specification requires for your coldest service | Toughness depends on temperature |
| Bars from the actual production batch of plate | Composition and grain size shift the transition |
| Bars from the weld metal and the metal right beside it | Welding heat can change toughness locally |
| Bars cut in the relevant direction | Rolled plate is anisotropic: toughness differs with direction |
| Allowance for plate thickness | A small bar is less restrained than a thick plate |
| A fracture toughness test if you must calculate crack size | Charpy joules cannot be put into the formula as $K_c$ |

**Boundary conditions.** Being below the transition does not guarantee fracture; a sufficient flaw and stress are still needed. Being above it does not make a part unbreakable; it can still tear from overload. A Charpy pass is a screening result, not proof that the whole structure is safe.

### Contrasting Cases

| Case | What happens in the cold | Deciding feature |
| --- | --- | --- |
| Welded structural steel hull with a sharp corner | High risk of a long, fast brittle crack | Steel has a transition; continuous path |
| Riveted assembly of the same steel | A crack can still start, but joints tend to limit its run | Same material, different crack path |
| Aluminium alloy or austenitic stainless steel tank (such as type 304) | No sharp ductile-to-brittle switch | Atoms are **face-centred cubic** (on cube corners and face centres), where slip depends much less on temperature |
| **Non-example:** a warm steel hook that stretches, thins and tears under excess load | Ductile overload failure | Visible deformation; cold brittleness is not the explanation |

The third row does not mean "any aluminium or stainless part is safe." Strength, flaws, welds and other failure causes still need checking. Some stainless steels are not austenitic and do show a transition.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Explain in two or three sentences why ordinary structural steel can yield when warm but cleave when cold.

> [!check]- Answer & Why  
> Cooling steeply raises the stress needed to move dislocations, while the stress needed to cleave changes little. Below the transition, the stress at a flaw can reach the cleavage level before enough slip occurs to blunt it. *A strong answer compares two stresses*; "cold makes things brittle" only restates the observation.

> [!question] 2. Discrimination  
> A welded bracket must work at −20 °C.
>
| Steel | Yield strength | Impact energy at 20 °C | At −20 °C |
| --- | --- | --- | --- |
| X | 420 MPa | 120 J | 9 J |
| Y | 300 MPa | 80 J | 60 J |
>
> Which is the better candidate, and what must you still check?

> [!check]- Answer & Why  
> **Y**, because it keeps useful energy absorption at service temperature. X wins on strength and warm toughness, but neither settles cold behaviour. Still check that 300 MPa gives enough strength for the design, and test the weld and the metal beside it.

> [!question] 3. Novel transfer  
> At a gas plant, a steel vessel that normally runs warm loses its flow of warm oil and chills to about −48 °C. Staff consider restarting the warm flow at once. The vessel's records show good toughness at room temperature. What is the danger, and what would you want in place?

> [!check]- Answer & Why  
> The steel may now be below its transition temperature, so a small flaw could be critical. Sudden rewarming expands some parts before others, adding stress while other parts are still cold. Keep people away, do not restart until engineers have assessed it, and follow a controlled depressurising and warming procedure. Better barriers include steel rated for the lowest credible temperature, a low-temperature alarm or automatic shutdown, and operator training on this hazard.
>
> This resembles the 1998 Longford gas plant disaster in Australia: warm oil was reintroduced to a badly chilled heat exchanger, it fractured, and the released gas ignited, killing two people.

> [!question] 4. Spiral link: below the limit, at a corner  
> *Schenectady* had an estimated deck stress of 70 MPa and a yield strength of about 235 MPa. What percentage of yield is that? Why could the ship still fail, and why would square openings matter?

> [!check]- Answer & Why  
> $70 \div 235 \approx$ **30%**. The average stress was well below yield, but corners crowd the force flow and raise the local stress, weld flaws act as notches, and locked-in stress adds to the load. In cold, low-toughness steel, a crack can then start and run without the whole deck ever yielding. Rounding a corner lowers the peak stress.

### Retention Anchors

**Primitives**

- **Ductile-to-brittle transition temperature:** the region where a material's behaviour switches as it cools.
- **Charpy test:** energy absorbed by a notched bar struck by a pendulum, at a stated temperature.
- **Welded vs. riveted crack path:** continuous metal can carry a crack onward; a plate edge tends to interrupt it.

**Causal edges**

- Colder structural steel → higher stress to slip → cleavage wins more easily.
- Lower $K_c$ → much smaller critical crack, since $a_c \propto K_c^2$ at fixed stress.
- Low toughness + flaw + pulling stress → possible brittle fracture.

**Refuted**

- "Tough when warm means tough in service."
- "Stronger means tougher."
- "Welding alone sank the ships."

**Carry forward:** ask *how cold, how sharp, how stressed, how connected, and tested how?* Next comes the Comet jetliner, where time becomes part of the failure.

## Chapter 2 Synthesis: Without Warning: Cracks and Brittle Fracture

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    GEO["Hole, corner or notch"] --> FLOW["Force-flow crowding"]
    TIP["Sharper tip: larger a/ρ"] --> FLOW
    FLOW --> PEAK["Local peak = Kt × average stress"]
    COLD["Colder structural steel"] --> SLIP["Slip gets harder, cleavage wins more easily"]
    PEAK --> YQ{"Can the metal yield enough there?"}
    SLIP --> YQ
    YQ -- "Yes" --> SPREAD["Local yielding spreads the load"]
    YQ -- "No" --> CRACK["Crack starts, or an existing flaw is loaded"]
    SPREAD -- "Load keeps rising" --> DUCT["Ductile tear: neck, dull fibrous face"]
    CRACK --> TEST{"Y·σ·√(πa) ≥ K_Ic ?"}
    STRESS["Higher tensile stress σ"] --> TEST
    SLIP --> TOUGH["Lower toughness"]
    TOUGH --> TEST
    TEST -- "No" --> HOLD["Crack does not run under these conditions"]
    TEST -- "Yes" --> RUN["Crack runs"]
    RUN -- "Little yielding" --> BRIT["Brittle face: flat, grainy, chevrons"]
    RUN --> PATH{"Metal continuous ahead?"}
    PATH -- "Welded" --> ON["Crack can carry onward"]
    PATH -- "Plate edge" --> STOP["Crack tends to be interrupted"]
    BRIT --> READ["Follow V tips back to the origin"]
    READ -. "Investigate geometry and flaws there" .-> GEO
```

**One-line chain:** geometry raises local stress, a flaw gives the crack a start, stress and toughness decide whether it runs, temperature can change the toughness, connectivity affects how far it goes, and the fracture face records where it began.

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when... | Use the second when... | Failure mode if mixed up |
| --- | --- | --- | --- |
| **Ductile** vs **brittle** signature | There is a neck or distortion and a dull, fibrous face | There is little deformation and a flat, grainy face, often with chevrons | Judging by shine alone; missing a mixed break |
| $K_t$ vs $K$ | Asking how much a hole or rounded notch raises local stress (no units) | Asking how hard a sharp crack is loaded, $K = Y\sigma\sqrt{\pi a}$ (MPa√m) | Treating a sharp crack as just another hole with a modest multiplier |
| $K$ vs $K_{Ic}$ | Describing the **demand** from this stress, crack and geometry | Describing the **resistance** of this material under stated conditions | Calling a material property a load, or the reverse |
| **Yield strength** vs **fracture toughness** | Checking whether the section deforms permanently | Checking whether a crack runs | Buying a stronger steel that tolerates a smaller crack |
| **Charpy energy** vs $K_{Ic}$ | Comparing or screening notched-bar behaviour at a stated temperature (J) | Calculating critical crack size (MPa√m) | Putting joules into the crack equation |
| **Crack start** vs **crack run** | Looking at corners, holes, weld flaws and local peaks | Looking at $a$, $\sigma$, toughness and the path ahead | Fixing where it goes while leaving where it begins, or the reverse |
| **Origin** vs **root cause** | Locating the starting spot on the face | Explaining why that spot was able to fail (design, material, load, temperature, process) | Closing an investigation at "it started at the corner" |

### Interleaved Practice Set

> [!question] 1 · The same crack on two days  
> A wide, thick steel plate carries a tensile stress of 200 MPa and has a 15 mm deep edge crack ($Y = 1.12$). Fracture tests give $K_{Ic} = 100$ MPa√m on a warm day and $40$ MPa√m on a cold one. Yield strength stays above 200 MPa throughout.  
> (a) Does the crack run on either day? (b) Find $a_c$ for each. (c) What would you expect the broken face to look like?

> [!check]- Answer & Why  
> **(a)** $K = 1.12 \times 200 \times \sqrt{\pi \times 0.015} \approx 48.6$ MPa√m. This is below 100, so it holds when warm. It is above 40, so it **runs when cold**.
>
> **(b)** $a_c = \frac{1}{\pi}\left(\frac{K_{Ic}}{Y\sigma}\right)^2$ gives about **63 mm warm** and **10 mm cold**. Toughness fell by a factor of 2.5, so $a_c$ fell by $2.5^2 = 6.25$.
>
> **(c)** Little deformation, a flat grainy face, and possibly chevrons pointing back to the edge crack.
>
> **Key idea:** neither the load nor the crack changed. The material's resistance did. An average stress below yield does not show that a cracked part is safe.

> [!question] 2 · The window corner  
> A cracked plate has a cut-out with a corner radius of 1 mm. Idealise the corner as a notch of depth $a = 16$ mm, with $K_t \approx 1 + 2\sqrt{a/\rho}$. Average stress is 60 MPa and yield strength is 250 MPa. Two fixes are proposed:  
> **A:** use a steel with 500 MPa yield strength but lower toughness.  
> **B:** keep the steel and enlarge the radius to 16 mm.  
> Which is better, and why?

> [!check]- Answer & Why
>
| Case | $K_t$ | Estimated peak | Compared with yield |
| --- | --- | --- | --- |
| Original | 9 | 540 MPa | Above 250 |
| Fix A | 9 | 540 MPa | Still above 500 |
| Fix B | 3 | 180 MPa | Below 250 |
>
> **Choose B.** It lowers the peak itself. A leaves the force-flow crowding unchanged, barely addresses the yield problem and gives up toughness, so any crack that forms has a smaller critical size.
>
> **Limits:** the formula is an idealisation, and 540 MPa is an elastic estimate. A ductile steel would yield locally before reaching it. B also needs checking that the larger radius fits the part and that no crack is already present.

> [!question] 3 · The overconfident report  
> A test panel with an 8 mm crack broke at 240 MPa with no visible neck. A service panel of the same steel, geometry, thickness and temperature will carry 120 MPa. A report states: "Stress is halved, so a crack up to 16 mm is the limit. Any flat fracture face like this one proves a 240 MPa overload."  
> Find both errors.

> [!check]- Answer & Why  
> **Error 1:** at fracture, $\sigma_f\sqrt{a}$ is roughly constant, so $a_c \propto 1/\sigma^2$. Halving stress allows **four times** the crack: $8 \times (240/120)^2 = 32$ mm.
>
> **Error 2:** a fracture face shows *how* a part broke. It does not by itself give the load. A low stress with a long crack or low toughness can also leave a flat face.
>
> **Limits:** 32 mm is the predicted critical size, not an allowable size; a real design stays well below it. The scaling also assumes $Y$ is unchanged, which may fail if the longer crack is large compared with the panel width.

> [!question] 4 · Reading backwards  
> After a cold night, a welded steel frame is found split across two joined members. The face is mostly flat and grainy. Chevron V tips point towards a small square-cornered access hole. The steel passed a tensile test at room temperature. Build the most plausible failure story, and name what is still unproven.

> [!check]- Answer & Why  
> **Plausible chain:** the square corner crowded the force flow → the local peak was high → a crack or existing flaw started there → cold lowered the steel's toughness → the crack became critical → the welded connection let it continue into the next member.
>
> **Still unproven:** the actual stress, whether a flaw existed beforehand, the steel's toughness at that temperature, and weld quality.
>
> **Evidence to get:** close examination of the origin, Charpy or fracture tests at service temperature, a stress analysis including the hole, and weld inspection records.
>
> **Trap:** the room-temperature tensile test measured neither cold behaviour nor resistance to a sharp crack. "Welding caused it" is also incomplete, because a continuous path explains spread more than initiation.

### Novel Transfer Challenge

> [!question] The lifting lug in the freezer warehouse  
> A frozen-fish warehouse welds a steel lifting lug to a long overhead beam. The lug has a sharp inside corner, and the store runs at −30 °C. It passed a proof load (a deliberate test load) at 25 °C.
>
| Data | Value |
| --- | --- |
| Local stress near the corner under the lifting load | 240 MPa |
| Possible undetected weld crack at that corner | 10 mm, $Y = 1.12$ |
| $K_{Ic}$ at 25 °C | 90 MPa√m |
| $K_{Ic}$ at −30 °C | 35 MPa√m |
| Yield strength | above 240 MPa at both temperatures |
>
> Treat the proof load as producing the same 240 MPa.
>
> 1. Why could the lug pass the proof test and still fracture in service?
> 2. A manager proposes a higher-strength steel. What must you ask?
> 3. Propose three independent safeguards.

> [!check]- Answer & Why  
> **1. Temperature changes the outcome.**  
> $K = 1.12 \times 240 \times \sqrt{\pi \times 0.010} \approx 47.6$ MPa√m.
>
| Condition | Demand vs resistance | Critical crack $a_c$ | Result |
| --- | --- | --- | --- |
| 25 °C | 47.6 < 90 | about 36 mm | Holds |
| −30 °C | 47.6 > 35 | about 5.4 mm | Crack runs |
>
> The warm proof test was not representative of cold service. This estimate applies the local peak across the whole crack. Stress usually falls away from a notch, so treat it as a rough, cautious screen.
>
> **2. Ask about toughness, not only strength:** Charpy and $K_{Ic}$ values at −30 °C or colder, for the plate, the weld metal and the heat-affected zone (the metal next to the weld that was altered by its heat). Higher strength does not reduce $K_t$ and does not guarantee a larger $a_c$.
>
> **3. Safeguards that act on different links:**
>
> - **Geometry:** use a generous inside radius to lower the peak.
> - **Material and process:** specify low-temperature toughness for steel and weld, with a qualified welding procedure.
> - **Flaw control:** inspect the weld with a method shown to reliably find cracks well below the critical size, with a safety margin.
>
> Also write the minimum service temperature into the design requirement. Dimension checks and a warm load test cannot catch a cold-toughness requirement that was never specified.
>
> **Transfer rule:** ask *how cold, how sharp, how stressed, how connected, and tested how?*


# Slow Killers: Fatigue, Creep and Corrosion

## The Comet's Hidden Clock: Fatigue

## The Comet's Hidden Clock: Fatigue

### Advance Organizer

So far you have met failures that happen **during one loading**: a part bends for good (passes yield), tears apart (passes tensile strength), or a crack of critical size runs through it.

This unit adds **time**. A part can pass every one-time strength check, work normally for weeks or years, and then break during an ordinary day. The missing ingredient is **repetition**.

| Question | Tool |
| --- | --- |
| Will one push bend it for good? | Yield strength |
| Where is the stress highest? | Stress concentration |
| How long a crack can it survive? | Fracture toughness, critical crack size |
| **How does a harmless-looking part acquire a crack that long?** | **Fatigue (this unit)** |

> [!question] Entry Prediction  
> An aircraft cabin is pumped up with air on every flight and let down on every landing. The stress in its metal skin, as calculated for ordinary areas, stays well below yield. After 1,000 flights the cabin has not changed shape at all.
>
> Is flight 1,001 just as safe as flight 1?  
> **A.** Yes. No permanent bending means no damage.  
> **B.** No, but the cabin will visibly sag before anything breaks.  
> **C.** No. Damage can build up with little outward sign and end abruptly.

> [!check]- Answer & Why  
> **C.** "No change of shape" tells you the bulk of the metal has not yielded. It says nothing about a tiny region at a sharp corner or hole, where a crack can start and lengthen a little on each flight. The part keeps its shape until the crack is long enough to run.

### Intuition to Formalism

#### Concrete: two ways of counting to failure

Bend a paperclip once and it stays bent. Bend it back and forth and it snaps, although no single bend broke it. Here each bend goes far past yield, so failure takes only a few repeats.

The de Havilland Comet, the first jet airliner in commercial service, showed the quiet version. Two Comets broke apart in flight in 1954. To fly high, the cabin was **pressurised** (pumped to a higher pressure than the thin air outside), so each flight stretched the skin once and relaxed it once.

Investigators then put a whole Comet cabin in a water tank and pumped it up and down, over and over. Water was used because it stores far less energy than compressed air if the shell bursts. The cabin cracked open after roughly 3,000 pressurisations, counting the flights it had already made. Cracking was traced to corners of openings cut in the skin, where stress was much higher than in the surrounding metal.

The hidden clock does not count years. It counts **cycles**. One **cycle** is one full rise and fall of load. A load that keeps rising and falling is **cyclic loading**, and the damage it causes is called **fatigue**.

#### Representational: a worked example

*The numbers below are invented for teaching and do not describe any real part.*

A flat aluminium-alloy arm on a packing machine is pulled and released 10 times a minute, 16 hours a day. It is 50 mm wide and 10 mm thick, with a 10 mm hole. Its yield strength is 340 MPa. The pull goes from 0 to 48 kN (1 kN = 1,000 N) and back.

**Step 1. Find the area that carries the load at the hole.** The hole removes material, so use what is left.

$$
(50-10)\times 10 = 400\ \text{mm}^2
$$

**Step 2. Find the average stress there.** Load per area gives the typical stress.

$$
48{,}000 / 400 = 120\ \text{MPa}
$$

**Step 3. Find the peak at the hole edge.** Force flow crowds around the hole. Take a stress concentration factor of 2.5.

$$
2.5 \times 120 = 300\ \text{MPa}
$$

**Step 4. Compare with yield.** 300 is below 340. A one-time strength check passes, even at the worst spot in this calculation.

**Step 5. Find the swing.** The **stress range** is the highest stress minus the lowest.

$$
\Delta\sigma = \sigma_{max}-\sigma_{min} = 300 - 0 = 300\ \text{MPa}
$$

Here $\sigma$ means stress and $\Delta$ means "change in". The yield check looks at the top of the wave. Fatigue depends heavily on the **size of the swing**.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 540 230" role="img" style="width:100%;max-width:540px" font-family="sans-serif" font-size="12" fill="currentColor">  
<title>Stress swinging below yield (svg_diagram)</title>  
<text x="50" y="16">Stress vs. time (svg_diagram)</text>  
<line x1="50" y1="25" x2="50" y2="190" stroke="currentColor" />  
<line x1="50" y1="190" x2="520" y2="190" stroke="currentColor" />  
<line x1="50" y1="50" x2="450" y2="50" stroke="`#d9534f`" stroke-width="2" stroke-dasharray="8 4" />  
<text x="455" y="54">yield 340</text>  
<path d="M50,190 C75,190 75,66 100,66 C125,66 125,190 150,190 C175,190 175,66 200,66 C225,66 225,190 250,190 C275,190 275,66 300,66 C325,66 325,190 350,190 C375,190 375,66 400,66 C425,66 425,190 450,190" fill="none" stroke="`#3b82f6`" stroke-width="2.5" />  
<path d="M50,190 C75,190 75,140 100,140 C125,140 125,190 150,190 C175,190 175,140 200,140 C225,140 225,190 250,190 C275,190 275,140 300,140 C325,140 325,190 350,190 C375,190 375,140 400,140 C425,140 425,190 450,190" fill="none" stroke="currentColor" stroke-dasharray="3 3" />  
<line x1="465" y1="66" x2="465" y2="190" stroke="`#3b82f6`" />  
<line x1="459" y1="66" x2="471" y2="66" stroke="`#3b82f6`" />  
<line x1="459" y1="190" x2="471" y2="190" stroke="`#3b82f6`" />  
<text x="475" y="125">range</text>  
<text x="475" y="141">300</text>  
<text x="42" y="194" text-anchor="end">0</text>  
<text x="250" y="209" text-anchor="middle">time (each hump is one cycle)</text>  
<text x="250" y="226" text-anchor="middle">solid: hole edge (MPa) · dotted: average (MPa)</text>  
</svg>

#### Representational: the clock running

Suppose a test on identical arms recorded this crack at the hole edge. Suppose also that, at this load, the critical crack size is 12 mm.

| Cycles so far | Crack length | Growth per cycle since previous row |
| --- | --- | --- |
| 0 | none | none |
| 40,000 | 0.5 mm (just found) | (starting stage) |
| 80,000 | 1.5 mm | 0.000025 mm |
| 100,000 | 3 mm | 0.000075 mm |
| 110,000 | 6 mm | 0.0003 mm |
| 115,000 | 12 mm, then **snap** | 0.0012 mm |

**Step 6. Read the slope.** Growth per cycle is rise over run. For example, $(12-6)/5{,}000 = 0.0012$ mm. The steps get bigger because a longer crack is more severe at its tip.

**Step 7. Convert cycles to calendar time.** The arm sees $10 \times 60 \times 16 = 9{,}600$ cycles a day, so $115{,}000 / 9{,}600 \approx 12$ days.

**Step 8. See why this is dangerous.** At 100,000 cycles, about 87% of the life is gone, yet the crack is only 3 mm, a quarter of its final length.

#### The three stages

| Stage | What happens | What you might notice |
| --- | --- | --- |
| **1. Crack initiation** (birth) | A tiny crack forms at a stress raiser: a hole, corner, deep scratch or internal flaw | Almost nothing |
| **2. Stepwise growth** | The crack advances a minute amount per cycle | A fine line, if someone looks in the right place |
| **3. Sudden final fracture** | The crack reaches critical size and the rest breaks within one cycle | The part is in two pieces |

#### Reading the broken face

A fatigue failure often records its own history. Picture a shaft with a **keyway**: a slot cut along it to hold a small bar (the key) that locks a gear or pulley in place. The slot's inner corner is a stress raiser.

<!-- tapestry-visual:start id=ch03.it01.v1 -->
![Broken end of a round shaft. Curved rings spread from a small origin at a corner of the keyway across a smooth area, ending at a rough patch on the opposite side.](Attachments/ch03_it01_v1.jpg)
*The rings point back to where the crack was born. The rough patch is what was still holding until the last cycle.*
<!-- tapestry-visual:end id=ch03.it01.v1 -->

Read it in this order:

1. **Beach marks** are curved bands, like lines left on sand. Follow them inward to their centre, the **origin**.
2. The bands mark where the crack front sat when loading changed, such as at a stop, restart or heavier spell. **One band is not one cycle.** A single band can span thousands.
3. The **rough final zone** broke all at once. A large one suggests the crack became critical while much of the shaft was still intact, pointing to a high load or a low-toughness material.

Not every fatigue face shows clear beach marks, so their absence does not rule fatigue out.

#### Abstract: the invariant rule

> **A swinging stress + a place that concentrates it + enough swings** can produce a crack. It lengthens cycle by cycle until its length $a$ reaches the critical size $a_c$:
>
> $$
> a \ge a_c \Rightarrow \text{sudden fracture}
> $$

### First-Principles Mechanism & Misconceptions

#### Why can damage occur below yield?

Yield strength is measured on a whole test piece. It tells you when **large numbers** of grains slip enough to leave a visible permanent stretch.

Locally, things are less even. A few unluckily tilted grains next to a scratch or hole can slip slightly while everything around them springs back. Slip in one direction is not perfectly undone on the return. Over many cycles, tiny steps and grooves build up at the surface, and one deepens into a crack.

Once the crack exists, its tip is an extremely sharp notch. The stress right at the tip exceeds yield in a very small zone, even while the rest of the part is elastic. In a typical metal, each cycle then goes like this:

- **Load rises:** the crack opens and slip stretches and blunts the tip.
- **Load falls:** the crack closes and the tip is squeezed sharp again, now slightly further in.

```mermaid
flowchart TD
    A["Load rises and falls"] --> B["Stress concentrates at a raiser"]
    B --> C["Small uneven slip in a few grains"]
    C --> D["Crack is born"]
    D --> E["One cycle: tip opens, advances, closes"]
    E --> F{"Critical size reached?"}
    F -- "No: longer crack, usually bigger step" --> E
    F -- "Yes" --> G["Sudden final fracture"]
```

The last step is the energy bookkeeping you already know: once growing the crack releases at least as much energy as it costs, no further repetition is needed.

#### Boundary conditions

- **Very small swings** may never start or grow a crack. How small depends on material, shape and surface.
- **An existing flaw** can shortcut most of the birth stage.
- **Pulling** is what mainly opens cracks. A swing that stays entirely in squeezing is usually far less harmful.
- **A perfectly steady load** is not fatigue. Other slow killers come later.
- **Cycles need not be obvious.** Vibration, rotation, pressure changes and repeated heating and cooling can all swing the stress.

#### Misconception: "Below yield, it can be repeated forever"

> [!question] Predict  
> A designer says: "The peak is 300 MPa and yield is 340 MPa. One cycle does no harm, so a million cycles do a million times nothing." What is wrong?

> [!check]- Answer & Why  
> **Refute:** "One cycle does no *visible* harm" is not the same as "no harm." The packing arm passed the yield check and still broke at 115,000 cycles. The Comet cabin test showed the same kind of failure in real structure.
>
> **Repair:** A yield check answers "will it bend for good now?" For fatigue, ask three other questions: **Does the stress swing? Where does it concentrate? How many swings will it see?**

### Faded Example

A shaft turns at 1,500 revolutions per minute while a belt pulls it steadily sideways. The pull is constant, but each point on the surface moves from the stretched side to the squeezed side once per turn. Ignoring the keyway, the surface stress swings from +90 MPa (pull) to −90 MPa (squeeze). The keyway factor is 2.0, yield is 300 MPa, and a shift lasts 8 hours.

> [!question] Fill the gaps
>
> 1. Stress range away from the keyway = ____ MPa
> 2. Peak pulling stress at the keyway = ____ MPa
> 3. Cycles in one shift = ____
> 4. Does the yield check settle whether the shaft is safe?

> [!check]- Answer & Why
>
> 1. $90-(-90)=180$ MPa. Subtracting a negative adds it, because the swing crosses zero.
> 2. $2.0 \times 90 = 180$ MPa. The raiser multiplies the local stress.
> 3. $1{,}500 \times 60 \times 8 = 720{,}000$. A "steady" belt pull produces a huge cycle count through rotation.
> 4. **No.** 180 MPa is below 300 MPa, so no general yielding is expected. Whether a crack starts is a separate question that depends on the swing, the raiser, the material, the surface and the cycle count.

### Contrasting Cases

| Case | Stress swings? | Slow crack growth? | Verdict |
| --- | --- | --- | --- |
| Comet cabin, pressurised each flight | Yes, once per flight | Yes | **Fatigue**, quiet and below general yield |
| Keyed shaft turning under side load | Yes, once per turn | Yes, if a crack starts | **Fatigue risk**, hidden in "steady" running |
| Paperclip bent back and forth | Yes, far past yield | Yes, very quickly | **Fatigue**, loud and short-lived |
| *Non-example:* tanker that split in cold water | Not needed for the final event | The split itself was not gradual | **Brittle fracture**: a fast crack in steel of low toughness |
| *Non-example:* sling overloaded once | No | No | **Single overload** |

The tanker and a fatigued part can both break "below the limit." The difference lies in **how the critical condition was reached**. Low toughness can make even a small flaw critical at once. Fatigue gradually makes a small crack into a long one. The two can also combine: a fatigue crack can grow until it triggers a brittle final break.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> From memory, name the three stages of fatigue failure and explain why passing a yield check does not stop them.

> [!check]- Answer & Why  
> **Initiation, stepwise growth, sudden final fracture.** Yield strength describes permanent deformation of the material as a whole. Fatigue works locally, through small uneven slip at a raiser and then through very high stress at the crack tip, while the rest of the part stays elastic.

> [!question] 2. Discrimination  
> Bolt P is stretched and thinned at the break, with a rough, dull, torn surface. Bolt Q has almost no stretching, curved bands spreading from the bottom of a thread, and a small rough patch. Which failed by fatigue? What happened to the other?

> [!check]- Answer & Why  
> **Q is fatigue:** the bands trace gradual growth from a raiser (the thread), and the rough patch is the final break. **P is a ductile overload:** stretching and thinning show it was pulled past yield and then tensile strength. Little stretching in Q does not mean the bolt material is brittle. Fatigue cracks can cross a ductile metal with very little visible deformation.

> [!question] 3. Novel transfer  
> A bracket on a vibrating pump cracks from a sharp inside corner after three months. One engineer proposes a much stronger steel with the same shape. Another proposes rounding the corner into a generous curve. Which change attacks the cause more directly, and what is the risk in the other?

> [!check]- Answer & Why  
> **Round the corner.** It lowers the stress concentration, so the local swing at the birthplace shrinks. Reducing the vibration would help too. **Stronger is not automatically tougher:** a stronger steel often has lower toughness, giving a smaller critical crack, and can be more sensitive to notches. It might delay initiation in some cases, but it leaves the sharp corner in place, so it needs test evidence before anyone relies on it.

> [!question] 4. Spiral link  
> Think back to the paperclip, the split tanker and the jetliner, and to the yield point. A report says: "Stress was below yield, so the part cannot have failed under normal service." Give two separate reasons this reasoning is unsound.

> [!check]- Answer & Why
>
> 1. **Fatigue** (the jetliner; the paperclip is its fast, past-yield form): repeated cycles can grow a crack even when general stress stays below yield.
> 2. **Brittle fracture** (the tanker): a crack or flaw in a low-toughness material, for example in the cold, can run at a stress below yield in a single loading.
>
> A yield check rules out general permanent deformation under that load. It does not rule out cracking.

### Retention Anchors

**Primitives**

- **Cycle:** one rise and fall of load.
- **Stress range:** highest stress minus lowest.
- **Fatigue:** crack birth and growth caused by cyclic loading.
- **Beach marks:** bands recording the crack front's history, not a count of cycles.

**Causal edges**

- Stress raiser → higher local swing → likelier and earlier crack birth
- Longer crack → more severe tip → usually faster growth
- Crack reaches critical size → sudden final fracture

**Refuted**

- ~~Below yield means repeatable forever.~~ Yield does not measure fatigue damage.
- ~~No bending means no damage.~~ A crack can grow while the part keeps its shape.
- ~~Stronger steel is the automatic fix.~~ Check the shape, the swing and the toughness.

**Next:** how many cycles does a part get, and how often should someone look for the crack?

## Counting Cycles: Fatigue Life and Inspection Intervals

## Counting Cycles: Fatigue Life and Inspection Intervals

### Advance Organizer

On 28 April 1988, a large piece of the upper cabin of Aloha Airlines Flight 243, a Boeing 737, tore away in flight. A flight attendant was swept out and killed. The aircraft had been pressurized and depressurized **89,680 times**. It had a maintenance program, but that program failed to find the fatigue damage along a riveted joint.

Two questions would have mattered, and they are the goal of this unit:

1. **How many load repeats can this part take before a crack breaks it?**
2. **If a crack may be growing, how often must someone look for it?**

**What you already have:**

- **Reading a curve:** you can go from a value on one axis, across to the line, and down to the other axis.
- **Critical crack size:** a crack that reaches this length runs suddenly, because the energy released can pay for further crack growth.
- **Fatigue:** repeated loading starts a crack, grows it step by step, and ends in sudden fracture.

**Use this procedure when** a load repeats: a shaft turning, a cabin pressurizing, a press stroking, a truck crossing a bridge.

> [!question] Entry Prediction  
> A steel rod and an aluminum rod are each pushed and pulled in a lab, each at its own stress level. Both are still unbroken after 1,000,000 repeats. Can you promise that either one will survive 100,000,000? Write down your answer and your reason.

> [!check]- Answer & Why  
> Not from that information alone. Many steels, tested smooth in dry air, reach a stress level below which more repeats no longer break them. Aluminum alloys generally do not: the stress they can survive keeps falling as the repeats add up. So the steel rod *might* be safe, if its stress is below that level and service matches the test. The aluminum rod has no such promise. "It has not broken yet" is not the same as "it cannot break."

### Conceptual Why + Worked Example

#### The S–N curve: a record of broken test pieces

A **cycle** is one full repeat of a load: up, down, and back. The **stress amplitude** $S$ is half of the total swing. If stress swings between $+170$ and $-170$ MPa (pull, then push), then $S = 170$ MPa.

To build an **S–N curve**, a lab cycles many **specimens** (small, standard test pieces) at different amplitudes and records $N$, the number of cycles each one survives. A specimen still unbroken when the test is stopped is called a **runout**.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 340" width="100%" role="img" aria-label="(svg_diagram) S-N curves: the steel curve flattens at 240 MPa while the aluminum curve keeps falling" fill="currentColor" font-family="sans-serif" font-size="12">  
<title>(svg_diagram) S–N curves for an illustrative steel and aluminum alloy</title>  
<g stroke="currentColor" stroke-opacity="0.2">  
<path d="M70 234H550M70 178H550M70 122H550M70 66H550M190 40V290M310 40V290M430 40V290M550 40V290" />  
</g>  
<path d="M70 40V290H550" fill="none" stroke="currentColor" stroke-width="1.5" />  
<polyline points="70,55 190,111 310,156 430,156 550,156" fill="none" stroke="`#3b82f6`" stroke-width="3" />  
<polyline points="70,122 190,167 310,195 430,217 550,231" fill="none" stroke="`#f97316`" stroke-width="3" stroke-dasharray="8 4" />  
<text x="62" y="294" text-anchor="end">0</text>  
<text x="62" y="238" text-anchor="end">100</text>  
<text x="62" y="182" text-anchor="end">200</text>  
<text x="62" y="126" text-anchor="end">300</text>  
<text x="62" y="70" text-anchor="end">400</text>  
<text x="70" y="308" text-anchor="middle">10⁴</text>  
<text x="190" y="308" text-anchor="middle">10⁵</text>  
<text x="310" y="308" text-anchor="middle">10⁶</text>  
<text x="430" y="308" text-anchor="middle">10⁷</text>  
<text x="550" y="308" text-anchor="middle">10⁸</text>  
<text x="310" y="330" text-anchor="middle">Cycles to failure, N (each gridline is ×10)</text>  
<text x="20" y="28">Stress amplitude S (MPa)</text>  
<text x="420" y="146">Steel: levels off at 240</text>  
<text x="400" y="254">Aluminum: keeps falling</text>  
</svg>

The same values as a table. They are **illustrative teaching numbers, not design data**.

| Cycles to failure $N$ | Steel $S$ (MPa) | Aluminum alloy $S$ (MPa) |
| --- | --- | --- |
| $10^4$ | 420 | 300 |
| $10^5$ | 320 | 220 |
| $10^6$ | 240 | 170 |
| $10^7$ | 240 | 130 |
| $10^8$ | 240 | 105 |

#### The endurance limit: a plateau some materials have

The flat part of the steel curve is its **endurance limit**: a stress amplitude below which specimens do not fail by fatigue, however long the test runs (in practice, tens of millions of cycles or so).

**"Every metal has a safe stress below which it never fatigues" is false.** Aluminum alloys, and many other non-steel metals, generally have no true plateau. For them you can only quote a strength *at a stated life*, such as "130 MPa at $10^7$ cycles."

Even the steel plateau is conditional. It is measured on smooth specimens in benign surroundings (dry air, room temperature) under steady, even cycling.

#### Why a damaged-or-not count is not enough

An S–N curve starts from a good specimen. A real part may already carry a flaw from manufacture or rough handling, so its remaining life can be far shorter. That gives two different tools:

| Approach | Assumption | Action |
| --- | --- | --- |
| **Safe life** | The part starts without a significant crack | Retire it before the S–N life is used up |
| **Damage tolerance** | A crack may already be there | Inspect often enough to catch it before it is critical |

A **damage-tolerant inspection interval** is the time between inspections, set shorter than the time a crack takes to grow from **detectable** (the smallest size your method reliably finds) to **critical**.

```mermaid
flowchart TD
    A["Local amplitude = stress concentration factor × average amplitude"] --> B{"Does the curve match material, surface and surroundings?"}
    B -- No --> C["Get matching test data first"]
    B -- Yes --> D{"Below a proven endurance limit?"}
    D -- Yes --> E["No finite life predicted for an unflawed part"]
    D -- No --> F["Read N, divide by scatter factor, convert to time"]
    E --> G{"Could a crack still be present?"}
    F --> G
    G -- "Yes, and it can be inspected" --> H["Interval = growth time from detectable to critical ÷ 2 or more"]
    G -- "Yes, but it cannot be inspected" --> I["Redesign, or prove and retire conservatively"]
    G -- "Ruled out with evidence" --> J["Safe life applies"]
```

#### Worked Example A: life of a bracket with a hole

An aluminum bracket carries an average stress amplitude of 85 MPa, swinging equally in pull and push. A hole gives a stress concentration factor of 2.0. It sees 500 cycles per day.

**Step 1: Find the stress where the crack will start.**

$$
S_{\text{local}} = 2.0 \times 85 = 170 \text{ MPa}
$$

*Why:* cracks start at the peak, not at the average. (Applying the full factor is a cautious simplification.)

**Step 2: Check that the curve fits, then read it.** Assume matching surface and dry air. At 170 MPa, the aluminum curve gives $N = 10^6$ cycles.

*Why:* using a steel curve, or a polished-specimen curve for a rough part, answers a question about a different object.

**Step 3: Allow for scatter.** Identical specimens can differ in life several-fold, and a curve drawn through the middle of the results means about half fail *earlier*. So divide the life by a **scatter factor**, here 4.

$$
N_{\text{safe}} = \frac{1{,}000{,}000}{4} = 250{,}000 \text{ cycles}
$$

**Step 4: Convert cycles to calendar time.**

$$
\frac{250{,}000}{500} = 500 \text{ days (about 16 months)}
$$

*Why:* fatigue counts cycles, but maintenance staff work from calendars. If usage doubles, the days halve.

**Compare steel:** 170 MPa is below the 240 MPa plateau, so the curve predicts no fatigue failure *under the test conditions*.

#### Worked Example B: setting the inspection interval

A different part is loaded 300 times per day. The inspection method reliably finds cracks of 2 mm. The critical size is 20 mm. Crack-growth testing gives:

| Crack grows | Cycles taken |
| --- | --- |
| 2 → 5 mm | 30,000 |
| 5 → 10 mm | 18,000 |
| 10 → 20 mm | 12,000 |

**Step 1: Add the growth time from detectable to critical.**

$$
N_{\text{grow}} = 30{,}000 + 18{,}000 + 12{,}000 = 60{,}000 \text{ cycles}
$$

*Why:* only this window is useful. Before it, the method cannot see the crack. After it, the part has broken.

**Step 2: Divide by the number of chances you want, at least 2.**

$$
I = \frac{60{,}000}{2} = 30{,}000 \text{ cycles}
$$

*Why:* wherever the schedule happens to fall, two inspections land inside the window. If the first misses the crack, there is another.

**Step 3: Convert.** $30{,}000 / 300 = 100$ days.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 320" width="100%" role="img" aria-label="(svg_diagram) Crack length rising ever faster from detectable to critical, with two inspections inside that window" fill="currentColor" font-family="sans-serif" font-size="12">  
<title>(svg_diagram) Two inspections inside the crack growth window</title>  
<path d="M70 25V260H565" fill="none" stroke="currentColor" stroke-width="1.5" />  
<path d="M70 40H550M70 238H550" stroke="currentColor" stroke-dasharray="3 4" opacity="0.6" />  
<path d="M70 238C160 232 250 220 310 205C370 190 420 175 454 150C500 115 530 80 550 40" fill="none" stroke="`#ef4444`" stroke-width="3" />  
<path d="M166 260V70M406 260V70" stroke="`#3b82f6`" stroke-width="2" stroke-dasharray="6 4" />  
<circle cx="166" cy="229" r="5" />  
<circle cx="406" cy="176" r="5" />  
<text x="80" y="34">Critical: 20 mm</text>  
<text x="200" y="253">Detectable: 2 mm</text>  
<text x="166" y="62" text-anchor="middle">Inspection 1</text>  
<text x="406" y="62" text-anchor="middle">Inspection 2</text>  
<text x="70" y="278" text-anchor="middle">0</text>  
<text x="310" y="278" text-anchor="middle">30,000</text>  
<text x="550" y="278" text-anchor="middle">60,000</text>  
<text x="310" y="302" text-anchor="middle">Cycles since crack became detectable</text>  
<text x="20" y="18">Crack length</text>  
</svg>

Notice the shape. The crack spends **half the window** getting from 2 to 5 mm, then speeds up. Halfway in length is nowhere near halfway in time.

### Faded Example

A steel shaft with a groove has an average stress amplitude of 160 MPa (equal pull and push) and a stress concentration factor of 2.0. It sees 50 cycles per day. Use a scatter factor of 4 and the steel curve.

Cracks of 3 mm are reliably detectable, and 15 mm is critical. Growth takes 14,000 cycles from 3 to 6 mm, 7,000 from 6 to 10 mm, and 3,000 from 10 to 15 mm.

> [!question] Fill the missing steps
>
> 1. Local amplitude: $2.0 \times 160 = 320$ MPa *(done for you)*
> 2. Life $N$ from the curve: ______
> 3. Safe life in days: ______
> 4. Stress concentration factor that puts the local stress 20% below the endurance limit: ______
> 5. With the original groove, inspection interval in days for two chances: ______
> 6. Interval if the method only reliably finds 6 mm cracks: ______

> [!check]- Answer & Why  
> 2. $N = 10^5$ cycles. 320 MPa is above the 240 MPa limit, so life is finite even though the material is steel.  
> 3. $100{,}000 / 4 = 25{,}000$ cycles, and $25{,}000 / 50 = 500$ days.  
> 4. Target stress is $0.8 \times 240 = 192$ MPa. Then $K \times 160 = 192$, so $K = 1.2$. A gentler groove can do what a change of material might not.  
> 5. Window $= 24{,}000$ cycles. Interval $= 12{,}000$ cycles $= 240$ days.  
> 6. Window $= 7{,}000 + 3{,}000 = 10{,}000$ cycles. Interval $= 5{,}000$ cycles $= 100$ days. A cruder method means **2.4 times as many inspections**, because it wastes the long, slow early growth.

### Boundary Conditions & Failure Modes

| What breaks the procedure | Why | What to do |
| --- | --- | --- |
| Rough surface, tool marks, sharp corners, weld flaws | Cracks start sooner than in a polished specimen | Use data for the real surface and joint |
| Salty, wet or chemically aggressive surroundings | The steel plateau can disappear | Do not rely on the dry-air limit |
| Occasional overloads or mixed amplitudes | Big cycles can start damage that smaller ones then extend | Count the whole load history |
| Steady pull added to the swing | A higher average stress usually shortens life | Use a curve for that average stress |
| Very high cycle counts, especially in high-strength steels | Failures can start at tiny internal flaws beyond the apparent plateau | Check test data out to the service life |
| Several small cracks in a row | They can link into one long crack | Do not analyze one crack in isolation |

#### "Use a stronger steel" can backfire

A stronger steel often has a higher S–N curve when smooth, but it is **not automatically tougher**. For the same crack shape, critical crack size scales with the **square** of fracture toughness and with the inverse square of stress.

So if the new steel has half the toughness at the same stress, its critical crack is **one quarter** as long. The window shrinks, and inspections must be checked again. If you also raise the working stress to "use the strength," the critical crack shrinks further.

#### A signed checklist is not a found crack

"Inspected ✓" helps only if the method can see the size assumed, at the hidden spot where cracks start, at a short enough interval. Two chances also do not guarantee detection: the same poor access or lighting can cause both misses.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: the packaging-machine arm  
> An aluminum arm has an average stress amplitude of 65 MPa (equal pull and push) and a stress concentration factor of 2.0. It runs 20,000 cycles per day. Use the aluminum curve and a scatter factor of 4.
>
> Cracks of 1.5 mm are reliably detectable. Growth to the critical 12 mm takes 800,000 cycles.
>
> a) What is the safe life in days?  
> b) What inspection interval gives two chances?  
> c) A supervisor says: "The crack takes 40 days to become critical, so inspect every 40 days." Judge this.

> [!check]- Answer & Why  
> a) Local amplitude is $2.0 \times 65 = 130$ MPa, so $N = 10^7$. Safe life is $2.5 \times 10^6$ cycles, or **125 days**.
>
> b) $800{,}000 / 2 = 400{,}000$ cycles, or **20 days**.
>
> c) The arithmetic $800{,}000 / 20{,}000 = 40$ days is right, but the decision is not. It gives at best one chance, with no room for a missed crack, a late inspection or faster production. The inspection could also happen when the crack is barely below detectable, leaving the next one at the moment of failure.

> [!question] Transfer: the ferry ramp pin  
> A steel hinge pin on a ferry loading ramp is splashed with seawater. Its local stress amplitude is calculated as 200 MPa. A contractor writes: "Below the 240 MPa endurance limit, so no fatigue inspection is needed. For extra safety, fit a higher-strength steel and raise the load." Name the gaps and say what you would require.

> [!check]- Answer & Why
>
> - **Wrong conditions:** the 240 MPa limit is for smooth specimens in dry air. Seawater can remove the plateau, so "never fails" is unsupported.
> - **Unchecked load history:** docking shocks or heavy vehicles may exceed the calculated 200 MPa.
> - **Strength is not toughness:** a stronger pin under a higher load may have a much smaller critical crack and a shorter growth window.
> - **Require:** fatigue and crack-growth data for this steel in seawater, a method that can inspect the pin where cracks start (removing it if necessary), a critical size based on the largest expected load, and an interval of at most half the growth time. If the pin cannot be inspected, redesign it or set a justified, conservative replacement life.

### Retention Anchors

**Decision triggers**

- "The load repeats" → count cycles, not just peak load.
- "There is a hole, groove or weld" → work at the local stress.
- "A crack could be there" → ask for detectable size, critical size and growth time.

**Invariants**

- Interval $\le$ (growth time from detectable to critical) $\div$ 2.
- Many steels level off in benign conditions. Aluminum alloys generally do not.
- A curve is valid only for conditions like those it was tested in.

**Error traps**

- Treating a runout as proof of infinite life.
- Quoting an "endurance limit" for every metal.
- Treating half the crack length as half the time.
- Setting the interval equal to the growth time.
- Assuming stronger means tougher.

## Slow Flow Under Load: Creep

## Slow Flow Under Load: Creep

### Advance Organizer

This chapter covers **slow killers**, which are failures that take time to appear. You have seen fatigue: a load that repeats can grow a crack until the part suddenly breaks. This unit asks what happens when the load **never changes**.

The answer is **creep**: slow, gradually accumulating stretch or sag in a material held under a steady load, even a load well below its yield strength.

Three refreshers:

- **Atoms on springs:** atoms are held together by springy bonds, and a higher temperature means they jiggle harder.
- **Yield strength:** the stress (load per area) at which a material starts to keep a noticeable permanent change in shape.
- **Polymers:** plastics are tangles of long chain molecules, and near the **glass transition temperature** (the point where a stiff, glassy plastic turns soft and rubbery) those chains move much more freely.

> [!question] Entry Prediction  
> A plastic hook holds a bag of constant weight. On day one it shows no visible bend. The room is warm, and nobody touches the bag. After six months, which is most likely?
>
> 1. The hook looks exactly the same, because it already proved it can carry the bag.
> 2. The hook has slowly opened.
> 3. The hook changes only if the bag is repeatedly taken off and put back.

> [!check]- Answer & Why  
> **Option 2** is the most likely. Plastic chains can keep sliding slowly past one another while the pull stays on. How far the hook opens depends on the plastic, the stress and the temperature. Option 3 describes fatigue, which needs a changing load. Creep needs only a steady load and time.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the sagging shelf

Load a plastic shelf with books and measure the sag at its middle. The books never change. These numbers are illustrative.

| Time under load | Sag at middle |
| --- | --- |
| Just loaded | 2.0 mm |
| 1 hour | 2.6 mm |
| 10 hours | 3.2 mm |
| 100 hours | 3.9 mm |
| 1,000 hours | 4.7 mm |
| 10,000 hours (about 14 months) | 5.6 mm |

The first 2.0 mm appears at once. This is mostly **elastic** (spring-like) bending. Everything after that is creep. A check made on the day of loading would see only the 2.0 mm.

#### Representational: the creep curve

Hold a test bar at a fixed load and temperature, then plot its strain (stretch divided by original length) against time. Metals that creep typically give this shape.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 340" role="img" style="max-width:100%;height:auto;color:`#6b7280`" font-family="sans-serif" font-size="13">  
<title>Creep curve: stretch against time at constant load (svg_diagram)</title>  
<path d="M70 20 L70 290 L610 290" fill="none" stroke="currentColor" stroke-width="1.5" />  
<path d="M200 290 L200 180 M420 290 L420 125" fill="none" stroke="currentColor" stroke-dasharray="3 4" />  
<path d="M74 290 L74 245 C100 205 140 195 200 180 L420 125 C470 112 510 90 535 45" fill="none" stroke="`#2563eb`" stroke-width="3" />  
<path d="M74 290 L74 230 C95 185 115 170 140 155 L210 110 C240 90 265 70 280 35" fill="none" stroke="`#dc2626`" stroke-width="2.5" stroke-dasharray="7 5" />  
<path d="M529 39 L541 51 M541 39 L529 51" stroke="`#2563eb`" stroke-width="3" />  
<path d="M274 29 L286 41 M286 29 L274 41" stroke="`#dc2626`" stroke-width="3" />  
<text x="546" y="50" fill="currentColor">breaks</text>  
<text x="294" y="34" fill="currentColor">hotter or more stress: breaks sooner</text>  
<text x="84" y="272" fill="currentColor">instant elastic stretch</text>  
<text x="137" y="308" text-anchor="middle" fill="currentColor">1: slowing</text>  
<text x="310" y="308" text-anchor="middle" fill="currentColor">2: steady</text>  
<text x="480" y="308" text-anchor="middle" fill="currentColor">3: speeding up</text>  
<text x="340" y="332" text-anchor="middle" fill="currentColor">time under constant load</text>  
<text x="28" y="160" text-anchor="middle" transform="rotate(-90 28 160)" fill="currentColor">strain (stretch)</text>  
</svg>

*Schematic creep curve (svg_diagram). The slope is the **creep rate**: how much strain is added per hour.*

- **Stage 1, slowing:** the material resists more as it deforms, much like work hardening.
- **Stage 2, steady:** hardening and heat-driven loosening roughly balance, so the rate stays nearly constant.
- **Stage 3, speeding up:** internal damage, such as tiny holes between grains, builds up until the part breaks. This final break is called **creep rupture**.

#### Abstract: the invariant rule

> **Under a held load, strain can keep growing with time. It grows faster with more stress, and much faster as the temperature approaches the material's own softening or melting landmark.**

### First-Principles Mechanism & Misconceptions

#### Why heat matters

At any temperature above absolute zero, atoms jiggle. Now and then one gets a big enough kick to jump into a neighboring empty spot. Heating makes these jumps far more frequent.

With no load, the jumps go in no preferred direction. With a steady pull, they are slightly biased, and the small changes add up.

```mermaid
flowchart TD
    T["Higher temperature"] --> J["Atoms or chain segments move more often"]
    S["Steady stress"] --> B["Movement gets a preferred direction"]
    J --> B
    B --> M["Metals: dislocations get past obstacles, grains slide"]
    B --> P["Plastics: chains uncoil and slip"]
    M --> C["Strain accumulates with time"]
    P --> C
    C --> R["Excessive sag, or eventual rupture"]
```

#### "Hot" depends on the material

For metals, compare the service temperature with the melting temperature, **both in kelvin** ($K = °C + 273$):

$$
\text{temperature ratio} = \frac{T_{\text{service}}}{T_{\text{melting}}}
$$

This is often called the **homologous temperature**. As a rough guide, creep becomes a serious design concern in metals above a ratio of about **0.4**. It is not an on/off switch: stress and required lifetime matter too.

**Worked Example: is it "hot" for this metal?**

1. An aluminum part runs at 150 °C. Aluminum melts near 660 °C.
2. Convert both, because a ratio only makes sense when zero means absolute zero: 423 K and 933 K.
3. Divide: $423 / 933 \approx 0.45$.
4. The ratio is above 0.4, so check this part for creep, even though 150 °C is far below melting.

| Part | Service / melting (K) | Ratio | Creep concern? |
| --- | --- | --- | --- |
| Lead pipe at 20 °C | 293 / 600 | 0.49 | Yes, at room temperature |
| Steel beam at 20 °C | 293 / 1773 | 0.17 | Negligible in ordinary design |
| Steel steam pipe at 550 °C | 823 / 1773 | 0.46 | Yes |
| Tungsten lamp filament at 2500 °C | 2773 / 3695 | 0.75 | Yes, it can sag |

**Plastics** use a different landmark. For a glassy plastic, look at the gap below its glass transition temperature: the smaller the gap, the faster the creep tends to be. Some plastics, such as polyethylene, have a glass transition far below room temperature. Small ordered (crystal) regions keep them solid, but the loose chains between those regions can still move, so they creep noticeably in an ordinary room.

#### Predicting when a limit is reached

**Worked Example.** A hot rod may stretch at most 1.0%. It reads 0.40% strain at 200 hours and 0.60% at 1,200 hours, and it is in stage 2.

1. Find the slope, because stage 2 has a nearly constant rate: $(0.60 - 0.40) / (1200 - 200) = 0.0002\%$ per hour.
2. Find the strain still available: $1.0 - 0.60 = 0.40\%$.
3. Divide by the rate: $0.40 / 0.0002 = 2000$ more hours.
4. Add the time already served: about **3,200 hours** in total.

This assumes stage 3 does not begin first. If it does, the limit arrives **sooner**, so treat 3,200 hours as optimistic and keep measuring.

> [!question] Faded Example  
> Same kind of rod, in stage 2: 0.30% at 500 hours and 0.55% at 1,500 hours. The limit is 1.30%. Estimate the total time to the limit, and state your assumption.

> [!check]- Answer & Why  
> Rate: $0.25 / 1000 = 0.00025\%$ per hour. Remaining strain: $1.30 - 0.55 = 0.75\%$. Extra time: $0.75 / 0.00025 = 3000$ hours. Total: **about 4,500 hours**, assuming temperature and load stay fixed and stage 3 has not started. A straight line cannot foresee the upturn.

#### Misconception: "It holds today, so it will hold indefinitely"

> [!question] Predict  
> Heavy ceiling panels in a road tunnel hang from bolts glued into holes with epoxy, a polymer glue. The anchors are checked with short pull tests. Does passing show that they will hold the ceiling for years?

> [!check]- Answer & Why  
> **No.** A short test shows strength over a short time. It says little about how the glue behaves under a pull that lasts for years.

**Refute.** In Boston in July 2006, about 26 tons of ceiling concrete and hardware fell in an Interstate 90 connector tunnel, killing a car passenger. The US National Transportation Safety Board found the probable cause was the use of an epoxy with **poor creep resistance**. The anchors slowly pulled out. Some had been seen to move as early as 1999, during construction, but creep was not recognized as the reason.

**Repair.** Replace "Can it carry this load?" with "Can it carry this load **at this temperature for this long**, without stretching too far or breaking?" An ordinary strength test has no long clock in it. Creep has to be measured with long-duration tests, and unexplained slow movement is a warning to investigate.

#### Boundary conditions and fixes

Creep is not significant in every loaded part. The 0.4 guide is for metals; materials such as concrete and wood can creep at room temperature for other reasons.

| Fix | Why it helps |
| --- | --- |
| Lower the temperature (shielding, cooling) | Fewer atom or chain movements |
| Lower the stress (more area, more supports) | Weaker directional bias |
| Choose a higher melting or glass transition temperature | Moves service further from the landmark |
| Metals: use larger grains or a single crystal | Fewer boundaries to slide along |
| Measure stretch at planned intervals | Catches movement before the limit |

The grain row reverses a room-temperature habit. Grain refinement strengthens cold metal, but in the creep range, extra boundaries can speed up sliding. This is why some jet-engine turbine blades are made as single crystals.

### Contrasting Cases

| Case | What you observe | Verdict |
| --- | --- | --- |
| Lead pipe between wall clips, unchanged for years | Slowly droops between the clips | **Creep:** room temperature is "hot" for lead |
| Plastic bracket (glass transition near 60 °C) in a parked car at 55 °C | Sags under a light, steady weight | **Creep:** very close to the softening range |
| Steel shelf bracket in a cool room, normal load | Deflects once, then stays put | **Non-example:** elastic deflection, negligible creep |
| Hook bends as soon as an oversized load is hung | Immediate permanent bend | **Non-example:** yielding, with no waiting needed |
| Rotating axle cracks after millions of turns | Crack grows step by step, then snaps | **Non-example:** fatigue, driven by cycling |

The lead pipe and the steel bracket are both "at room temperature." The difference is **where that temperature sits for each material**.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why the same steel under the same stress creeps at 550 °C but hardly at all at 20 °C.

> [!check]- Answer & Why  
> At 550 °C, atoms jump far more often. This lets dislocations get past obstacles and grains slide, and the steady stress biases these movements so strain adds up. At 20 °C the movements are too rare to matter in ordinary design. The bonds do not need to melt for this to happen.

> [!question] 2. Discrimination  
> Which is creep?
>
> - A: A bolt breaks after months of engine vibration.
> - B: A plastic pipe support in a warm plant room has sunk a little further at each monthly check, with the same pipe on it.
> - C: A beam bends under a truck and springs back when the truck leaves.

> [!check]- Answer & Why  
> **B.** The load is steady and the deformation grows with time. A points to fatigue because the load cycles, although a broken surface would need to be examined to confirm it. C is elastic: the shape returns and nothing accumulates.

> [!question] 3. Novel transfer  
> A heavy component on a circuit board is held only by its solder joints. The solder melts near 220 °C and the equipment runs at 60 °C. It passed a one-hour test. Judge the design and propose a fix.

> [!check]- Answer & Why  
> The ratio is $333 / 493 \approx 0.68$, well into the creep range. The joints can slowly deform and eventually part, and a one-hour test does not cover years of service. Let a clip or screws carry the weight and leave the solder to make the electrical connection. Cooling would help, but it does not remove the steady load.

> [!question] 4. Spiral link  
> Why might adding glass fibers reduce the sag of a plastic bracket, and what is the catch?

> [!check]- Answer & Why  
> Glass fibers are stiff and creep very little at these temperatures, so they carry part of the load and restrain the polymer chains' slow movement. The catch is **anisotropy**: the benefit is greatest along the fibers. A load across them relies more on the polymer, which can still creep.

### Retention Anchors

**Primitives**

- **Creep:** strain that accumulates over time under a held load, possibly below yield strength.
- **Temperature ratio:** service temperature ÷ melting temperature, in kelvin, with about 0.4 as a rough warning level for metals.
- **Plastic landmark:** how service temperature compares with the glass transition.

**Causal edges**

- More heat → more atom or chain movement → faster creep.
- More stress → stronger directional bias → faster creep.
- Slowing → steady → speeding up → rupture.

**Refuted misconception**

- "It survived today, so it will survive indefinitely." Strength now does not tell you life under load.

**Next Steps**

- For any loaded part, ask four things: how much stress, how hot for *this* material, for how long, and how much movement is allowed.
- Next unit: **Metal Going Back to Ore: Corrosion**, a slow killer in which the surroundings attack the material.

## Metal Going Back to Ore: Corrosion

## Metal Going Back to Ore: Corrosion

### Advance Organizer

This chapter covers **slow killers**: damage that builds while a structure appears to be doing its job. Fatigue grows a crack over many load cycles. Creep stretches a hot part over time. **Corrosion** removes the metal itself through chemical reaction with its surroundings.

Iron ore is largely iron combined with oxygen. Making steel costs a great deal of energy to pull them apart, and a wet steel surface slowly lets them recombine.

The engineering problem is that **a part that was safe on day one can become unsafe while its load never changes.**

This unit adds three ideas: the **corrosion cell**, the **galvanic couple** and **section loss raising stress**.

**Quick refreshers**

- **Atoms on springs:** metal atoms are held by bonds, and an atom that gives up electrons (tiny negative charges) becomes a positive **ion**.
- **Pulling a bar:** stress is force divided by cross-sectional area, $\sigma = F/A$, in N/mm² (MPa).
- **Spoon and mug:** metals usually bend before breaking because dislocations can slip, and sharp flaws make sudden fracture more likely.

> [!question] Entry Prediction  
> A round steel rod hangs a walkway near the sea. A bronze (mostly copper) fitting is clamped directly against it, and salt spray keeps the joint wet.
>
> 1. Which gets eaten: the steel or the bronze?
> 2. If the rod's diameter shrinks by 20% and the load stays the same, does the stress rise by less than 20%, exactly 20%, or more?
>
> Commit to both answers before reading on.

> [!check]- Answer & Why
>
> 1. **The steel.** It gives up electrons more readily than bronze, so it becomes the side that dissolves.
> 2. **Much more than 20%: about 56%.** A circle's area depends on diameter squared, so the remaining area is $0.8^2 = 0.64$ of the original. The stress becomes $1/0.64 = 1.5625$ times as large.

---

### Intuition to Formalism

#### Concrete: one drop of water on steel

Leave a drop of salty water on clean steel. After a while, a small pit appears near the middle and a ring of rust appears around it. Two different things are happening at two different places.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 330" width="100%" role="img" aria-label="(svg_diagram) Corrosion cell in a water drop on steel">  
 <title>(svg_diagram) Corrosion cell in a water drop on steel</title>  
 <rect x="0" y="0" width="640" height="330" fill="`#ffffff`" />  
 <rect x="40" y="200" width="560" height="90" fill="`#c4c8cc`" stroke="#555" />  
 <path d="M110,200 Q130,60 320,60 Q510,60 530,200 Z" fill="`#cfe8fb`" stroke="`#2b7bb9`" stroke-width="2" />  
 <path d="M290,200 Q320,250 350,200 Z" fill="`#cfe8fb`" stroke="#a33" stroke-width="2" />  
 <g stroke="#222" stroke-width="1.8" fill="none" marker-end="url(#ah)">  
 <line x1="308" y1="196" x2="260" y2="160" />  
 <line x1="332" y1="196" x2="380" y2="160" />  
 <line x1="160" y1="188" x2="218" y2="158" />  
 <line x1="480" y1="188" x2="422" y2="158" />  
 <line x1="70" y1="115" x2="135" y2="165" />  
 <line x1="570" y1="115" x2="505" y2="165" />  
 <line x1="292" y1="240" x2="190" y2="225" />  
 <line x1="348" y1="240" x2="450" y2="225" />  
 </g>  
 <ellipse cx="237" cy="147" rx="20" ry="9" fill="`#a0522d`" />  
 <ellipse cx="403" cy="147" rx="20" ry="9" fill="`#a0522d`" />  
 <g font-family="sans-serif" font-size="14" fill="#111" text-anchor="middle">  
 <text x="320" y="40">Water drop = electrolyte (carries ions)</text>  
 <text x="70" y="105">O₂ from air</text>  
 <text x="570" y="105">O₂ from air</text>  
 <text x="237" y="130">rust</text>  
 <text x="403" y="130">rust</text>  
 <text x="320" y="170">Fe²⁺</text>  
 <text x="185" y="160">OH⁻</text>  
 <text x="455" y="160">OH⁻</text>  
 <text x="235" y="256">e⁻</text>  
 <text x="405" y="256">e⁻</text>  
 <text x="145" y="220">Cathode</text>  
 <text x="495" y="220">Cathode</text>  
 <text x="320" y="270">Anode (pit): metal lost here</text>  
 <text x="320" y="315">Steel carries the electrons</text>  
 </g>  
</svg>

| Place | What happens | In symbols |
| --- | --- | --- |
| **Anode** (pit) | Iron atoms leave the solid as ions and give up electrons | $\text{Fe} \rightarrow \text{Fe}^{2+} + 2e^-$ |
| **Metal path** | Electrons travel through the steel | $e^-$ |
| **Cathode** (drop edge) | Oxygen dissolved in the water accepts those electrons | $\text{O}_2 + 2\text{H}_2\text{O} + 4e^- \rightarrow 4\,\text{OH}^-$ |
| **Electrolyte** (water) | Ions move through it, completing the loop | Salt helps it carry charge |

The iron ions and the OH⁻ (hydroxide) ions meet and, with more oxygen, form rust. The rust can therefore settle *beside* the pit instead of exactly where the metal was lost.

The edge of the drop gets oxygen easily and becomes the cathode. The oxygen-starved centre becomes the anode. **One piece of one metal can form a complete cell.**

#### Representational: break the loop

A **corrosion cell** needs an anode, a cathode, a metal path between them and an electrolyte. In this water-and-air case, the cathode also needs oxygen.

| Protection | What it interrupts | How it can fail |
| --- | --- | --- |
| Paint or coating | Water reaching the metal | A scratch or a missed spot |
| Drainage and drying | The electrolyte | A blocked drain, a water-trapping crevice |
| Plastic sleeve and washer | The metal-to-metal path | A missing or damaged insulator |
| Removing oxygen (sealed water loops) | The cathode reaction | Fresh aerated water keeps entering |

#### Representational: two metals, one winner

When two different metals touch in the same electrolyte, they form a **galvanic couple**. The one that gives up electrons more readily becomes the anode and corrodes faster. The other becomes the cathode and corrodes less.

The ranking is called the **galvanic series**. A simplified version for seawater:

| Eaten first → |  |  |  |  |  | ← Protected |
| --- | --- | --- | --- | --- | --- | --- |
| Magnesium | Zinc | Aluminium alloys | Carbon steel | Tin, lead | Copper, brass, bronze | Stainless (film intact), titanium, graphite |

*Order can shift in other environments.* A metal is described as more **noble** the further right it sits.

Two questions set the severity:

1. **How far apart are the metals?** A wider gap generally means a stronger push.
2. **How big is each wet surface?** A large cathode collects a lot of oxygen and so accepts many electrons. The anode must supply all of them. If the anode is tiny, that loss is concentrated into a small area and goes deep quickly.

```mermaid
flowchart TD
    Q1{"Is the joint wet?"} -->|No| S["Loop is open: attack effectively stops"]
    Q1 -->|Yes| Q2{"Two different metals in electrical contact?"}
    Q2 -->|No| ONE["A single metal can still corrode on its own"]
    Q2 -->|Yes| A["Less noble metal is the anode and is eaten"]
    A --> Q3{"Small anode beside large cathode?"}
    Q3 -->|Yes| F["Fast, deep, concentrated loss"]
    Q3 -->|No| M["Loss is more spread out"]
```

#### From lost metal to higher stress (worked example)

The steel hanger rod starts at 20 mm diameter and carries 30,000 N. Its yield strength is 250 MPa.

**Step 1. Find the original stress**, to know the starting margin.

$$
A_0 = \frac{\pi \times 20^2}{4} = 314\ \text{mm}^2 \qquad \sigma_0 = \frac{30{,}000}{314} = 95.5\ \text{MPa}
$$

**Step 2. Recalculate with the metal that is left**, because only remaining metal carries force. At 16 mm:

$$
A = \frac{\pi \times 16^2}{4} = 201\ \text{mm}^2 \qquad \sigma = \frac{30{,}000}{201} = 149\ \text{MPa}
$$

**Step 3. Find the diameter at which it yields.** Stress scales with $1/d^2$, so set the stress to 250 MPa and take a square root.

$$
d_y = 20 \times \sqrt{\frac{95.5}{250}} = 12.4\ \text{mm}
$$

**Step 4. Turn it into time.** Assume the surface recedes 0.25 mm per year all round. The diameter loses metal on both sides, so it shrinks 0.5 mm per year.

$$
t = \frac{20 - 12.4}{0.5} \approx 15\ \text{years}
$$

| Diameter | Area | Stress under 30,000 N | State |
| --- | --- | --- | --- |
| 20 mm | 314 mm² | 95 MPa | As designed |
| 16 mm | 201 mm² | 149 MPa | Margin shrinking |
| 12 mm | 113 mm² | 265 MPa | **Past yield** |

The margin is being spent for all 15 years. Fifteen years is **not** the safe service life: the design's required margin would be lost much earlier.

#### Faded example: your turn

> [!question] Complete steps 3 and 4  
> A flat steel strap is 50 mm wide and 8 mm thick. It carries 40,000 N, and its yield strength is 250 MPa. Each of its two wide faces loses 0.1 mm per year. Ignore loss at the edges.
>
> 1. Original area: $50 \times 8 = 400\ \text{mm}^2$.
> 2. Original stress: $40{,}000 / 400 = 100\ \text{MPa}$.
> 3. Thickness at which it yields: ?
> 4. Years to reach that thickness: ?

> [!check]- Answer & Why  
> 3. The area needed to stay at 250 MPa is $40{,}000 / 250 = 160\ \text{mm}^2$, so the thickness is $160 / 50 = 3.2\ \text{mm}$.  
> 4. The loss is $8 - 3.2 = 4.8\ \text{mm}$. Two faces lose $0.2$ mm per year in total, giving **24 years**.
>
> **Why no squaring here:** only the thickness changes, so area is proportional to thickness. In the round rod, the whole circle shrinks, so area follows diameter squared.

#### The abstract rule

> **In a wet couple, the less noble metal is consumed. Under an unchanged axial load, stress rises in inverse proportion to the area that remains:**
>
> $$
> \sigma_{\text{now}} = \sigma_0 \times \frac{A_0}{A_{\text{remaining}}}
> $$

Use the area at the **thinnest** section. An average over the whole part can hide the place that will fail.

---

### First-Principles Mechanism & Misconceptions

#### Why pits are worse than their size suggests

A pit removes a little area, but it also acts as a **notch**. Force flow crowds around it, raising the local stress. Under cyclic loading, that is a likely place for a fatigue crack to start. In corrosive water, you also cannot rely on the steel's endurance limit to keep it safe.

So the area formula is only the first check. It covers even thinning well, but it can badly understate the danger of sharp, local attack.

#### Misconception 1: "Rust is only cosmetic"

> [!question] Predict  
> Two steel plates are riveted together. Water seeps into the gap and they rust there. The outer faces look only stained. Can this matter structurally?

> [!check]- Answer & Why  
> **Refuted: yes, it can.** Metal is being lost from the hidden faces. Rust also takes up several times the volume of the steel it came from, so in a tight gap it can push parts apart and load bolts, rivets or pins in ways the designer did not intend.
>
> **Repair:** treat rust as evidence that metal has been lost. Ask how much sound metal remains, where it is thinnest, and what the trapped rust is pushing on.

**Two failures**

- **Mianus River Bridge, Connecticut, 1983.** Rust forces gradually displaced a hanger in a pin-and-hanger support, and a span section fell, killing three people. Investigators faulted the state's inspection and maintenance program.
- **Carlsbad, New Mexico, 2000.** A natural gas pipeline ruptured where *internal* corrosion had thinned its wall, and twelve people died. The operator's corrosion control had failed, and earlier federal inspections had not caught the weaknesses in it.

The lesson: **a completed inspection is not the same as a measured wall thickness.** A check protects people only if it can find the damage where it actually is and leads to action.

#### Misconception 2: "Stainless steel cannot corrode"

> [!question] Predict  
> A stainless bolt with a tight washer sits in warm seawater for a few years. What do you expect under the washer?

> [!check]- Answer & Why  
> **Refuted: it can pit and corrode there.** Stainless steel contains at least about 10.5% chromium, which forms an extremely thin oxide film that shields the metal. The film repairs itself when oxygen can reach it.
>
> Under the washer, oxygen runs short, so repair is poor. Chloride from salt attacks the film. The small damaged spot becomes an anode beside a large intact cathode.
>
> **Repair:** "stainless" means *protected by a film under suitable conditions*. Ask about salt, crevices, deposits and oxygen. Grades also differ in how well they resist.

---

### Contrasting Cases

| Case | Anode | Area situation | Outcome | Deciding feature |
| --- | --- | --- | --- | --- |
| Steel rivets in copper sheet, in seawater | Steel rivets | Tiny anode, huge cathode | Rivets are eaten quickly | Small part is less noble |
| Copper rivets in steel plate, in seawater | Steel plate | Large anode, tiny cathode | Much milder, spread out (worst near rivets) | Same metals, areas reversed |
| Scratched **zinc**-coated (galvanized) steel, wet air | Zinc | Zinc surrounds the scratch | Steel stays protected while enough zinc remains nearby | Zinc sacrifices itself |
| Scratched **tin**-coated steel, wet air | Steel in the scratch | Tiny anode, large cathode | Pit drives into the steel | Coating is more noble than what it covers |
| **Non-example:** copper touching steel in a dry indoor room | None active | No electrolyte | No meaningful galvanic attack | Loop is open |

The zinc case shows that a galvanic couple can be used deliberately. Blocks of zinc or similar metal bolted to ship hulls are **sacrificial anodes**: they are meant to be eaten and replaced.

The tin result depends on the environment. Inside a sealed food can, with very little oxygen, the behaviour can differ.

---

### Exit Check (Unassisted Production)

Answer each one before opening its explanation.

> [!question] 1. Mechanism recall  
> Name what a corrosion cell needs, say where metal is lost, and explain how a plastic washer between two metals helps.

> [!check]- Answer & Why  
> It needs an anode, a cathode, a metal path for electrons and an electrolyte for ions. In aerated water, oxygen at the cathode accepts the electrons. Metal is lost at the **anode**.
>
> The washer breaks the metal path between the two metals, stopping the galvanic couple. A bolt passing through may also need an insulating sleeve, or it can reconnect them. Each metal may still corrode slightly on its own.

> [!question] 2. Discrimination  
> Both joints sit in salt spray. **Joint P:** large aluminium sheet with small stainless screws. **Joint Q:** large stainless sheet with small aluminium rivets. Which is eaten in each, and which joint is more urgent?

> [!check]- Answer & Why  
> **Aluminium is eaten in both**, because it is less noble than film-protected stainless.
>
> **Q is more urgent.** Small aluminium rivets must supply electrons to a large cathode, so they can be consumed quickly, and they hold the joint together. P spreads the demand over a large sheet, though local damage around each screw still needs watching.

> [!question] 3. Judge a repair plan  
> A steel tank wall is bonded to a large copper fitting in brine. A crew proposes coating **only the steel**, since the steel is what rusts. What is wrong, and what would you do?

> [!check]- Answer & Why  
> Any scratch or pinhole in the coating becomes a **tiny anode beside a large bare cathode**. The loss concentrates there and can perforate the wall faster than before.
>
> Break the metal path with insulation where possible. Coat the **cathode** as well, not only the steel, to reduce the area collecting oxygen. Then inspect the insulation and coating, since both can fail.

> [!question] 4. Novel failure report  
> A steel support plate is fixed directly to a large stainless panel in a splash zone. At the contact, the plate has thinned from 10 mm to 4 mm over its full width. Its original stress there was 90 MPa, and yield strength is 250 MPa. The checklist reads: "Surface rust, cosmetic. Pass." Judge the report.

> [!check]- Answer & Why  
> Area is proportional to thickness, so stress is $90 \times 10/4 = 225\ \text{MPa}$. That is 90% of yield, and the yield-to-stress ratio has fallen from about 2.8 to 1.1. **The pass is unjustified.** The plate needs urgent engineering action, such as removing load or adding support, then replacement.
>
> **Cause:** wet steel coupled to a much larger, more noble surface. Any pits raise local stress further.
>
> **Barrier gaps:** no insulation between the metals, poor water control, and an inspection that judged appearance without measuring remaining thickness.

> [!question] 5. Spiral link: stress, strain and stiffness  
> The 2,000 mm hanger rod thins evenly along its whole length from 20 mm to 16 mm. The load stays 30,000 N and $E = 200{,}000$ MPa. How does its stretch change? Has the steel become less stiff?

> [!check]- Answer & Why  
> Stretch is strain times length, $\Delta L = (\sigma/E) \times L$.
>
> - Before: $(95.5/200{,}000) \times 2{,}000 = 0.95\ \text{mm}$
> - After: $(149/200{,}000) \times 2{,}000 = 1.49\ \text{mm}$
>
> **The steel is as stiff as before**, because $E$ belongs to the material. **The rod is less stiff**, because it has less area, so the same force stretches it about 56% more.

---

### Retention Anchors

**Primitives**

- **Corrosion cell:** anode, cathode, metal path, electrolyte.
- **Anode:** where metal is lost.
- **Galvanic couple:** two different metals in contact and in a shared electrolyte. The less noble one is eaten.
- **Section loss:** same force, less area, more stress.

**Causal edges**

- Water + connected anode and cathode → metal dissolves at the anode.
- Small anode + large cathode → concentrated, rapid loss.
- Even diameter loss → stress rises as $(d_0/d)^2$.
- Thickness loss at constant width → stress rises as $t_0/t$.
- Pit → stress concentration → likely start for a fatigue crack.

**Refuted misconceptions**

- ~~Rust is only cosmetic.~~ It signals lost metal, and trapped rust can force parts apart.
- ~~Stainless steel cannot corrode.~~ Its protective film can fail, especially with salt and crevices.
- ~~A passed checklist means a sound structure.~~ The check must be able to find and measure the damage.

**One-line test for any wet joint:** *Which metal is the anode, how small is it, and how much of it is left?*

## Stress Plus Environment: Corrosion Cracking and Hydrogen

## Stress Plus Environment: Corrosion Cracking and Hydrogen

### Advance Organizer

**Position.** You have met fatigue (cracks driven by repeated loading), creep (slow stretching at high temperature) and corrosion (metal returning to an ore-like state). This unit covers a fourth slow killer, in which a **steady pull** and a **particular chemical surrounding** grow a crack together.

**Refreshers**

- **Tuning a metal:** alloying, work hardening, and quench and temper raise strength by making dislocation slip harder, usually at some cost in ductility and toughness.
- **Critical crack:** a crack runs suddenly once it reaches a critical size set by the stress and the metal's fracture toughness.
- **Corrosion:** in a corrosion cell, metal dissolves at the anode, electrons travel to the cathode, and an electrolyte (a liquid that carries ions) completes the circuit.

**Problem solved.** A part can carry far less than its design load, show almost no rust, pass its strength test, and still snap. You will learn to judge when that can happen.

**Terms used below**

- **Tensile stress:** stress that pulls material apart.
- **Locked-in stress:** pull left inside a part after bending, forming or welding, even with no outside load.
- **Plating:** coating a part with a thin metal layer, such as zinc, often using electric current.
- **Acid pickling:** dipping steel in acid to strip off surface scale before coating.

> [!question] Entry Prediction  
> A class 8.8 steel bolt on a seaside pump base snapped. A technician replaces it with a much stronger class 12.9 bolt, zinc-plated using electric current, and tightens it harder. What is the most serious new risk?
>
> A. None, because the extra strength adds safety.  
> B. It will slowly stretch and visibly loosen.  
> C. It may tighten normally, then snap days or weeks later with little stretching.
>
> Write your choice and one causal reason.

> [!check]- Answer & Why  
> **C.** A tightened bolt is stretched like a spring, so it is under tensile stress all the time. A very strong steel is much more easily cracked by hydrogen, which plating and seaside corrosion can both supply. **A** treats strength as the only property that matters. **B** describes a warning-giving failure, while this kind of cracking usually gives little warning.

### Concrete-to-Abstract Model

#### Three failures

**Brass that split in storage.** Brass cartridge cases, shaped cold and therefore holding locked-in stress, cracked while sitting unused. Traces of ammonia in damp air were the other ingredient. Nothing was loading them from outside.

**A swimming pool ceiling.** In Uster, Switzerland, in 1985, stainless steel rods holding up a heavy ceiling cracked in the chloride-laden pool air. The ceiling fell and 12 people died. "Stainless" had not meant crack-proof.

**New bridge rods.** In 2013, on the new eastern span of the San Francisco–Oakland Bay Bridge, 32 large high-strength steel rods broke within about two weeks of being tightened. The investigation traced this to hydrogen: the rods were susceptible and had been exposed to water.

#### The shared pattern

The first two are **stress corrosion cracking (SCC)**: slow crack growth caused by tensile stress and a specific environment acting together. The third is **hydrogen embrittlement**: hydrogen atoms enter a metal and make it crack at stresses it would otherwise survive.

Like the fire triangle, this needs all its sides at once.

```mermaid
flowchart TD
    S["Tensile stress:<br/>applied, tightening or locked in"] --> Q{"All three present?"}
    M["Susceptible metal"] --> Q
    E["Particular environment"] --> Q
    Q -->|"Yes"| G["Crack can start and creep forward"]
    G --> F["Critical size reached:<br/>sudden fracture"]
    Q -->|"One side removed"| N["This kind of cracking is stopped"]
```

The word **particular** matters. Each metal has its own troublesome surroundings.

| Metal | Surrounding that can crack it |
| --- | --- |
| Brass | Ammonia |
| Common stainless steels | Chlorides, especially when warm or concentrated |
| Ordinary carbon steel | Hot, strong alkali such as caustic soda |
| Some high-strength aluminium alloys | Salt water |

#### How a little corrosion makes a deep crack

Many of these metals are protected by a thin surface film. At a crack tip, stretching can break that film. The small bare tip then acts as an **anode**, while the large covered surface acts as a **cathode**. Metal loss concentrates at the tip, keeping the crack sharp and driving it inward. A part can therefore crack through while losing very little weight.

#### How hydrogen does it

A hydrogen atom is tiny enough to move between the atoms of solid steel, even at room temperature. It can enter during acid pickling, during plating, from damp welding materials, or in service. In service, hydrogen ions in water can gain electrons at a cathode and become hydrogen atoms on the steel surface.

```mermaid
flowchart LR
    A["Hydrogen atoms<br/>enter the steel"] --> B["They drift toward<br/>highly stretched spots"]
    B --> C["Metal there separates<br/>more easily"]
    C --> D["Crack takes a step"]
    D -->|"New stretched tip"| B
    D --> E["Sudden final fracture"]
```

Drifting takes time, which explains the **delay** between tightening and breaking. The atom-level details of the weakening are still debated. The fracture usually looks brittle, often running along grain boundaries.

<!-- tapestry-visual:start id=ch03.it05.v1 -->
![Cutaway of a stretched bolt with an enlarged thread root showing hydrogen atoms collecting just ahead of a small crack.](Attachments/ch03_it05_v1.jpg)
*The thread root crowds the force, and hydrogen drifts to the highly stretched metal there.*
<!-- tapestry-visual:end id=ch03.it05.v1 -->

In the picture, the **thread root** is a notch that causes force-flow crowding. That gives the **tightening pull** a local peak, where **hydrogen gathers** and the **crack tip** advances.

#### The invariant: stronger can mean more susceptible

Within a family of steels, **susceptibility to hydrogen embrittlement generally rises with strength**. It becomes a serious concern above roughly 1000 MPa tensile strength. This is a guide, not a sharp safe line. Three effects can stack:

1. Harder slip means the metal cannot easily flow to blunt a crack tip.
2. A higher yield strength lets the tip carry a higher local stress, which favours hydrogen collecting there.
3. A stronger bolt is often tightened to a higher stress.

For bolt classes, the first number × 100 gives the nominal tensile strength in MPa. The second digit, as tenths, gives the fraction of that strength at which the bolt yields. So class 12.9 means 1200 MPa tensile and 0.9 × 1200 = 1080 MPa yield.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: the "upgraded" bolt

**Task.** Compare the crack size each bolt can tolerate when tightened to 70% of yield.

We reuse the critical crack relation with its shape factor simplified to 1:

$$
a=\frac{1}{\pi}\left(\frac{K}{\sigma}\right)^2
$$

Here $a$ is crack depth in metres, $\sigma$ is stress in MPa, and $K$ is the crack-driving level in $\text{MPa}\sqrt{\text{m}}$ that the metal can withstand. In a harmful environment, cracks can creep at a **lower** level of $K$ than the one needed for instant fracture in dry air.

The $K$ values below are **illustrative teaching values, not design data**.

| Bolt | Stress at 70% of yield | $K$ in dry air | $K$ to start creeping when wet |
| --- | --- | --- | --- |
| 8.8 | 0.7 × 640 = 448 MPa | 100 | 80 |
| 12.9 | 0.7 × 1080 = 756 MPa | 70 | 25 |

**Step 1: 8.8 when wet.** This finds the crack depth at which environmental growth can begin.

$$
a=\frac{1}{\pi}\left(\frac{80}{448}\right)^2\approx0.0102\text{ m}=10.2\text{ mm}
$$

**Step 2: 12.9 when wet.** Both changes hurt: $K$ falls and stress rises.

$$
a=\frac{1}{\pi}\left(\frac{25}{756}\right)^2\approx0.00035\text{ m}=0.35\text{ mm}
$$

**Step 3: interpret.** The stronger bolt's tolerable flaw is about 29 times smaller. A flaw of 0.35 mm could be a small nick or pit at a thread root and is easy to miss. This simple model ignores thread shape, so read it as a comparison rather than a prediction of bolt life.

#### Faded step

> [!question] Would gentler tightening rescue the 12.9 bolt?  
> Tighten the 12.9 bolt only to 448 MPa, the same stress as the 8.8. Keep $K=25$. Find the wet crack depth, compare it with 10.2 mm, and state your conclusion.

> [!check]- Answer & Why
>
> $$
> a=\frac{1}{\pi}\left(\frac{25}{448}\right)^2\approx0.00099\text{ m}\approx1.0\text{ mm}
> $$
>
> This is better than 0.35 mm but still about ten times smaller than 10.2 mm. Lowering stress helps because crack depth depends on the **square** of $1/\sigma$. It cannot cancel the much lower resistance of this steel in the wet environment.

#### Misconception repair

**Misconception:** "Upgrading to a higher-strength bolt is always safer."

**Repair:** Strength tells you the stress needed to yield or break a sound specimen. It does not tell you how well the metal tolerates a crack, or hydrogen. If the old bolt failed by cracking in a wet environment, a stronger one may **fail sooner**. This is "strong is not tough" again, with the environment making the gap wider.

**A passed test is not enough.** A plated bolt can meet its strength requirement in a quick pull test and still crack later, because hydrogen needs time to move.

**What actually helps**

| Side attacked | Possible measures |
| --- | --- |
| Metal | Choose a lower strength class that still carries the load, or a grade proven in that environment |
| Stress | Reduce tightening where the joint allows, smooth sharp corners, relieve locked-in stress |
| Environment | Keep water and the harmful chemical away with seals, drainage or suitable coatings |
| Hydrogen from manufacture | Avoid harsh pickling; bake plated high-strength parts promptly |

**Baking** means holding the part at roughly 200 °C for several hours soon after plating, so trapped hydrogen can escape or settle where it does less harm. It cannot protect against hydrogen that enters **later** in service.

A zinc coating also needs care. Where it is scratched, zinc and steel form a galvanic couple: the zinc dissolves and spares the steel from rusting, but the exposed steel is the cathode, where hydrogen can form. **No rust does not prove no risk.**

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In four or five linked statements, explain why a stronger replacement bolt can break sooner than the weaker original, even if the outside load is unchanged.

> [!check]- Answer & Why  
> A complete chain is:
>
> 1. Tightening keeps the bolt under tensile stress, often more for a stronger bolt.
> 2. The stronger steel is generally more susceptible to hydrogen, and less able to blunt a crack.
> 3. Hydrogen from manufacture or wet service drifts to stretched spots such as thread roots.
> 4. A small crack can then grow over time.
> 5. Once it reaches critical size, the bolt fractures suddenly.
>
> The unchanged outside load does not protect it, because tightening stress and local crowding act on the metal whatever the outside load is.

> [!question] 2. New case: the caustic tank  
> A welded carbon-steel tank will hold hot, strong caustic soda. The operating load is only 30% of the design load. Which proposal best attacks the cracking risk, and why?
>
> A. Use a much stronger steel with thinner walls.  
> B. After welding, reheat the welded regions in a controlled way to relax locked-in stress.  
> C. Do nothing extra, because 30% of design load leaves a large margin.

> [!check]- Answer & Why  
> **B.** Carbon steel, hot caustic and tensile stress complete the triangle. Welds can hold large locked-in stresses from uneven heating and cooling, and controlled reheating lowers them. It reduces the risk but does not remove it, so temperature, concentration and inspection still matter.
>
> **A** can raise working stress through thinner walls and may increase susceptibility. **C** counts only the operating load and misses the stress already inside the welds.

### Retention Anchors

**Core primitives**

- **SCC:** tensile stress + susceptible metal + particular environment → delayed cracking.
- **Hydrogen embrittlement:** hydrogen enters, gathers at stretched spots and helps a crack advance.
- **Strength trend:** stronger steels are generally more susceptible to hydrogen.

**Causal edges**

- Tightening or welding → tensile stress even without much outside load.
- Notch or thread root → local stress peak → likely crack origin.
- Cathode reaction, pickling or plating → possible hydrogen supply.
- Lower crack resistance + higher stress → much smaller tolerable crack.

**Boundary conditions**

- Environments are specific to the metal; a resistant metal in one liquid may crack in another.
- Without tensile stress, ordinary corrosion can still occur, but this cracking mechanism loses its driving pull.
- Baking addresses hydrogen already picked up, not a continuing supply in service.
- The strength trend does not rank unrelated materials.

**Next Steps:** In **Failure Detective: Diagnose an Unseen Break**, you will apply the slow killers from this chapter to a failed part you have not seen. Keep asking what was pulling, what surrounded the metal, how strong it was, and how long it took.

## Failure Detective: Diagnose an Unseen Break

## Failure Detective: Diagnose an Unseen Break

### Advance Organizer

**Goal.** You are handed a broken part you have never seen. You will rank the possible explanations, name the limit that was exceeded, and say what evidence you still need.

**When this applies.** Use it when something has cracked, snapped, burst or sagged and someone is about to write down a cause.

**What you already have:**

- **Reading the break:** a ductile tear stretches and necks (narrows) before parting, while a brittle snap is flat with little stretch.
- **Wartime ships:** cold can make some steels brittle, and a welded structure gives a crack a continuous path.
- **Fatigue:** repeated loads start a crack and grow it in steps until the remainder breaks suddenly.
- **Creep:** a material under steady load can slowly stretch when it is hot relative to its melting or glass transition temperature.
- **Environment:** corrosive surroundings or absorbed hydrogen can crack a metal under tension, even below its yield strength.

> [!question] Entry Prediction  
> A steel rod in a factory hoist has lifted a 24 kN bin (24,000 N) many thousands of times. Today it lifts a 30 kN bin and snaps. When new, it could have held about 157 kN.
>
> The supervisor writes: "Cause: overweight bin." Do you agree? Commit to an answer and one reason.

> [!check]- Answer & Why  
> **Disagree.** The heavy bin is less than one fifth of what a sound rod could hold. Something must have removed most of the rod's strength *before* today. The bin explains *when* it broke, not *why* it was able to break.

### Conceptual Why + Worked Example

#### Three ideas that run the method

**1. Evidence-to-mechanism matching.** A *mechanism* is the physical way a part failed, such as fatigue or creep. Each mechanism predicts certain clues. Compare what you see with what each one predicts. One clear contradiction counts for more than several vague matches.

**2. Root cause vs. final trigger.** The **final trigger** is the last event that pushed the part over. A **root cause** is a condition that, if removed, would have prevented the failure. Test it by asking: *"If I remove this, does the failure go away, or just move to another day?"*

**3. Discriminating evidence still needed.** This is a check whose result would come out *differently* for your two leading explanations. A check that both would pass teaches you nothing.

You have met this trap before. The Comet airliners broke up under ordinary cabin pressure after fatigue cracks had grown from cut-outs in the skin. The tanker *Schenectady* split while moored in calm water. In neither case would "what was the load just then?" have found the cause.

```mermaid
flowchart TD
    A["1. FACTS: material, temperature, surroundings, load history, last event"] --> B["2. FACE: find the origin and read the marks"]
    B --> C["3. FORCE: compare stress with the material's limits"]
    C --> D["4. FIT: rank the suspects, for and against"]
    D --> E["5. FAULT: name the limit, split root cause from trigger"]
    E --> F["6. FIND OUT: request evidence that separates the top two"]
    F -->|"new result"| D
```

#### The suspect line-up

The **origin** is the spot where the break started. **Chevrons** are V-shaped ridges whose points aim back to the origin. **Beach marks** are curved bands, like tide lines, that ring the origin of a growing crack.

<!-- tapestry-visual:start id=ch03.it06.v1 -->
![Five broken parts showing a necked tear, a flat face with chevrons, a face with beach marks and a final snap zone, a bulged split tube with fine cracks, and a pitted thinned bar.](Attachments/ch03_it06_v1.jpg)
*Different mechanisms leave different signatures. Real parts are messier than these schematics.*
<!-- tapestry-visual:end id=ch03.it06.v1 -->

| Suspect | What the part shows | History that fits | Limit exceeded | Separating evidence |
| --- | --- | --- | --- | --- |
| **Ductile overload** | Neck, stretch, dull torn face | One unusually large load | Tensile strength (yield, if only bent) | Load estimate; hardness test for wrong or soft material |
| **Brittle fracture** | Flat face, chevrons, little stretch | Cold, sharp notch or flaw, impact | Fracture toughness (crack reached critical size) | Charpy test at the failure temperature; flaw at origin |
| **Fatigue** | Beach marks, separate final snap zone | Many load cycles | Endurance limit or S–N life | Microscope search for fine repeating stripes; cycle count |
| **Creep** | Slow stretch or bulge, tiny holes and cracks between grains | Long time hot | Creep life at that stress and temperature | Temperature records; size compared with the drawing |
| **Corrosion: metal loss** | Rust, pits, thinning | Wet or chemical surroundings | Strength of the *remaining* section | Thickness measurements; analysis of deposits |
| **Corrosion: cracking or hydrogen** | Fine cracks or flat break, little metal lost | Steady tension plus a harmful environment or hydrogen source | Crack resistance lowered by the environment | Microscope crack path; chemical and processing history |

> [!question] Quick sort: name the leading suspect
>
> 1. A stainless steel hanger rod above an indoor pool breaks under its usual steady load. It has fine branching cracks and has lost hardly any metal.
> 2. A steel lifting eye is stretched and necked after a crane was used to yank a stuck object free.
> 3. A lead pipe at room temperature sags a little more every decade.
> 4. A steel bracket struck in a −30 °C freezer breaks flat into pieces.

> [!check]- Answer & Why
>
> 1. **Stress corrosion cracking.** Steady tension plus chlorides from pool water, with cracking rather than thinning.
> 2. **Ductile overload.** Necking and one abnormal pull.
> 3. **Creep.** Lead melts near 600 K, so room temperature (about 293 K) is already about half of its melting temperature.
> 4. **Brittle fracture.** Cold, impact and a flat break.
>
> These are first suspects, not verdicts. Each still needs confirming evidence.

#### Worked example: the hoist rod

**Step 1, Facts.** The rod's smallest diameter is 20 mm, at a sharp-cornered groove that multiplies stress by 3 (peak ÷ average). The steel has a yield strength of 350 MPa and a tensile strength of 500 MPa. For this repeated zero-to-load lifting pattern, its endurance limit is 200 MPa peak stress. The hoist is indoors, dry, at 25 °C, and has made about 500,000 lifts.

*Why:* collect these before hearing opinions, so the last event does not steer you.

**Step 2, Face.** Beach marks fan out from a point at the bottom of the groove and cover about 82% of the face. The other 18% is rough and torn.

*Why:* the beach marks show a crack that grew over time. The rough patch is what was left to carry the final load.

**Step 3, Force.** The area is $\pi \times 10^2 \approx 314\text{ mm}^2$.

| Question | Calculation | Meaning |
| --- | --- | --- |
| Force to break a sound rod? | $500 \times 314 \approx 157{,}000$ N | Far above 30 kN |
| Peak stress at the groove, heavy bin? | $3 \times 30{,}000/314 \approx 287$ MPa | Below yield |
| Peak stress at the groove, *usual* bin? | $3 \times 24{,}000/314 \approx 229$ MPa | **Above the 200 MPa endurance limit** |

*Why:* check the everyday load too. Here the damaging load was the ordinary one.

After cracking, only $0.18 \times 314 \approx 56.5\text{ mm}^2$ remained:

$$
\frac{30{,}000}{56.5} \approx 531\text{ MPa} > 500\text{ MPa}
$$

The usual bin would give only $24{,}000/56.5 \approx 425$ MPa. It would have broken the rod once the crack left about $24{,}000/500 = 48\text{ mm}^2$. This is an estimate, since it ignores the extra crowding at the crack tip, but the lesson holds: the heavy bin chose the day.

**Step 4, Fit.**

| Rank | Suspect | For | Against |
| --- | --- | --- | --- |
| 1 | Fatigue from the groove | Beach marks, many cycles, stress above endurance limit | Nothing so far |
| 2 | Fatigue helped by corrosion | Would also give beach marks | Dry indoors; origin not yet magnified |
| 3 | Ductile overload alone | Rough torn patch | Needs about 157 kN on a sound rod |
| 4 | Brittle fracture | Sudden ending | Warm, no chevrons, most of the face grew slowly |
| 5 | Creep | Long service | Steel at 25 °C is far too cool |

**Step 5, Fault.**

- **Limit exceeded first:** the endurance limit, at the groove, on every ordinary lift.
- **Limit exceeded last:** tensile strength, on the shrunken remaining area.
- **Trigger:** the 30 kN lift.
- **Root cause:** the sharp groove. A rounded corner with a factor of 1.5 would give $1.5 \times 76.4 \approx 115$ MPa on usual lifts, well below 200 MPa. A missed inspection, if one was due, would be a further contributing cause.

```mermaid
flowchart LR
    A["ROOT CAUSE: sharp groove"] --> B["Peak stress above endurance limit on every lift"]
    B --> C["Crack starts and grows"]
    C --> D["Remaining area shrinks"]
    D --> F["Sudden break"]
    E["TRIGGER: heavier bin"] --> F
```

**Step 6, Find out.** Magnify the origin: a corrosion pit or a material flaw there would change the fix. Compare the groove's corner with the design drawing to learn whether it was designed sharp or made wrong. Inspect the sister rods now, because they share the same history.

### Faded Example

**The "upgraded" bolt.** Maintenance replaces bolts that had served for years with much stronger ones "to be safe." The new bolts are coated with zinc in an electrically driven liquid bath (*electroplating*), a process that can push hydrogen atoms into steel. They are tightened to the same force as before. Overnight, with nothing touching it, one head drops off.

**Step 1, Facts (done).** Force 50 kN. Area at the break 84 mm². Old bolt tensile strength 800 MPa; new bolt 1220 MPa. Indoors at 20 °C.

**Step 2, Face (done).** Flat and grainy, almost no stretch, no beach marks.

> [!question] Complete steps 3 to 6  
> 3. **Force:** Find the stress and express it as a percentage of the new bolt's tensile strength.  
> 4. **Fit:** Name your top suspect. Give one fact against ductile overload and one against fatigue.  
> 5. **Fault:** What limit was exceeded? Separate the trigger from the root cause.  
> 6. **Find out:** Name two pieces of discriminating evidence.

> [!check]- Answer & Why  
> **3.** $50{,}000/84 \approx 595$ MPa, and $595/1220 \approx 49\%$. On paper, the bolt had plenty of margin.
>
> **4.** **Hydrogen embrittlement.** Against ductile overload: no neck or stretch, and stress at only about half of strength. Against fatigue: no repeated loading overnight and no beach marks.
>
> **5.** Hydrogen lowered the steel's crack resistance until it could no longer carry even the steady tightening stress. There is no dramatic trigger: sustained tension plus time finished it. The root cause is **hydrogen introduced into a very high-strength steel and not removed**. Choosing that strength and coating together created the hazard.
>
> **6.** A microscope check of whether the crack ran along grain boundaries, which supports hydrogen damage. Plating records showing whether the bolts were baked soon afterwards (hours at about 200 °C to drive hydrogen out). Also useful: a hardness test, and a long steady-load test on unused bolts from the same batch.
>
> **Why this matters:** stronger is not automatically tougher or safer. Here the "upgrade" made the steel *more* susceptible.

### Boundary Conditions & Failure Modes

| Where the method can mislead you | What to do |
| --- | --- |
| The broken faces rubbed together or rusted *after* the break | Do not mistake later damage for the cause. Look for protected areas of the face. |
| Two mechanisms worked together, such as a corrosion pit starting a fatigue crack | Report the sequence instead of forcing one label. |
| No beach marks are visible | This does not rule out fatigue. Very steady cycling may leave none you can see. |
| A truly huge load broke a sound part | Trigger and cause may nearly coincide. Still ask why such a load could be applied. |
| Several parts broke | Find which failed first. The others may have been overloaded as a result. |
| You know the physical mechanism | You are not finished if nobody has asked why the flaw or condition went unnoticed. |

**Protect the evidence.** Photograph the part first. Keep the broken faces dry and covered. Do not fit the halves back together or wire-brush them, because both can erase the marks you need. Make the area safe before anyone collects anything.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: the split steam tube  
> A low-alloy steel boiler tube (melting point about 1500 °C) has run for 11 years with its metal at 580 °C. It splits lengthwise during a restart in which pressure rose 4% above normal. Its diameter has grown from 50 mm to 52 mm. The split has thick, blunt edges, with many fine lengthwise cracks nearby.
>
> Calculate any useful ratios, rank your top two explanations, name the limit exceeded, separate trigger from root cause, and request the evidence you still need.

> [!check]- Answer & Why  
> **Ratios.** Strain around the tube is $2/50 = 4\%$. Temperature ratio in kelvin is $(580+273)/(1500+273) = 853/1773 \approx 0.48$, hot enough for creep.
>
> **Ranking.** (1) **Long-term creep:** years hot, permanent swelling, thick-edged split, many small cracks. (2) **Wall thinned by corrosion:** this would raise wall stress and must be checked. A brief severe overheating is less likely, since it typically leaves more swelling and thin, knife-like edges.
>
> **Limit.** The tube's creep life at its operating stress and temperature.
>
> **Trigger and root.** The 4% pressure rise is the trigger, since it raised wall stress only slightly. The root cause is long service at a stress and temperature that used up the creep life. Why it stayed in service that long, or whether it ran hotter than designed, needs investigating.
>
> **Evidence.** Microscope samples for holes and cracks between grains, wall thickness measurements, temperature logs, and the design life. Check neighbouring tubes.

> [!question] Transfer: rewrite this accident report  
> A welded steel tank split suddenly on a −5 °C morning while being filled to a level it had held hundreds of times. Wall stress was 110 MPa; yield strength is 250 MPa. Charpy tests on this grade put its ductile-to-brittle transition near +10 °C. The face is flat, with chevrons pointing to a short flaw in a weld. The draft report reads: "Cause: tank was being filled."
>
> Give a better diagnosis and name the one observation that would tell you whether the flaw had been *growing*.

> [!check]- Answer & Why  
> **Leading mechanism: brittle fracture.** The steel was below its transition temperature, the break is flat, and the chevrons lead to a flaw. At 110 MPa, well below yield, ductile overload is very unlikely.
>
> **Limit.** Fracture toughness: at that temperature and stress, the flaw had reached critical size. The load was ordinary. The cold had lowered the tank's tolerance for cracks.
>
> **Trigger and root.** Trigger: filling on a cold morning. Root causes: a weld flaw *and* a steel that is brittle at the temperatures it serves in.
>
> **Was it growing?** Magnify the region between the weld flaw and the start of the chevrons. **Beach marks there** would indicate fatigue growth from repeated filling and emptying. A change straight from weld flaw to chevrons would point away from that. Also confirm toughness with Charpy specimens cut from this tank at −5 °C, since a typical value for the grade may not match this plate.

### Retention Anchors

**Order of work:** Facts → Face → Force → Fit → Fault → Find out.

**Decision triggers**

- Beach marks: think **fatigue**, and check the *ordinary* load.
- Flat face with chevrons: think **brittle fracture**, then check temperature and the flaw.
- Bulge or slow stretch in a hot part: think **creep**.
- Cracks or thinning in a harsh environment: think **corrosion**.
- Delayed break in a very strong plated steel: think **hydrogen**.
- Neck plus one abnormal load: think **ductile overload**.

**Invariants**

- The load at the moment of breaking tells you about the trigger. It does not, by itself, tell you the root cause.
- A part has failed because stress exceeded what it could bear *at that time, in that condition*. Either side may have changed.
- A diagnosis stays provisional while a check could still separate your top two suspects.

**Error traps**

- "It broke while lifting, so lifting caused it."
- "It's a stronger material, so it must be safer."
- "No load above yield, so it cannot have failed."
- "One clue fits, so the case is closed."

## Chapter 3 Synthesis: Slow Killers: Fatigue, Creep and Corrosion

A part can pass its strength check on day one and still fail later, because damage builds up or the part's condition changes. For any part, ask four things: **what is pulling, what surrounds it, what is it made of, and for how long?**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    L1["Repeating load"] --> F["Fatigue: crack is born and grows"]
    R["Stress raiser: hole, groove, weld, thread, pit"] --> F

    L2["Held load"] --> C["Creep: strain builds with time"]
    H["High temperature for this material"] --> C

    W["Electrolyte plus connected anode and cathode"] --> K["Corrosion: metal lost at the anode"]
    K -->|"section loss"| S["Higher stress on what remains"]
    K -->|"pits"| R
    S --> F
    S --> C
    S --> O["Overload of the remaining metal"]

    T["Tensile stress: load, tightening or welding"] --> SCC["Stress corrosion cracking"]
    E["Susceptible metal in a particular environment"] --> SCC
    T --> HE["Hydrogen-assisted cracking"]
    HY["Hydrogen supply in a susceptible strong steel"] --> HE

    F --> CR["Crack reaches critical size"]
    SCC --> CR
    HE --> CR
    CR --> X["Sudden fracture"]
    C --> RU["Too much movement, or rupture"]

    I["Inspection interval: half the growth time or less"] -.->|"aims to catch the crack first"| CR

    X --> D["Diagnose: Facts, Face, Force, Fit, Fault, Find out"]
    RU --> D
    O --> D
```

### Side-by-Side Discrimination Table

| Failure mode | What it needs | What drives the clock | Typical clue | Tempting wrong move |
| --- | --- | --- | --- | --- |
| **Fatigue** | Cyclic stress | Number and size of cycles | Beach marks, small final fracture zone or larger | "Below yield, so safe forever" |
| **Creep** | Held stress, heat relative to melting point | Time at stress and temperature | Slow stretch, sag or bulge | "It held today, so it will keep holding" |
| **Corrosion (metal loss)** | Anode, cathode, metal path, electrolyte | Time wet, and area ratio in a galvanic couple | Thinning, pits, rust | "It's only cosmetic" |
| **Stress corrosion cracking** | Tensile stress, susceptible metal, particular environment | Time under stress in that environment | Fine, often branching cracks, little stretching | "It's corrosion-resistant, so it can't crack" |
| **Hydrogen embrittlement** | Hydrogen, tensile stress, susceptible (often very strong) steel | Time for hydrogen to gather and the crack to advance | Delayed break, such as a plated bolt after tightening | "Use an even stronger bolt" |
| **Ductile overload** (contrast) | One load too big for what remains | A single event | Necking, stretching | Stopping before asking why the load or strength changed |
| **Brittle fracture** (contrast) | A flaw, tensile stress, low toughness | A single fast event | Flat face, chevrons | Blaming load alone and ignoring temperature and flaw |

**Close pairs**

| If you are torn between | Ask this |
| --- | --- |
| Fatigue or one-off overload | Does the face show a crack that grew in stages before the final break? |
| Creep or ductile overload | Did the shape change gradually at temperature, or in one event? |
| SCC or hydrogen | Is a harmful environment attacking in service, or did hydrogen enter during plating, pickling or a cathode reaction? Both can apply. |
| Runout or endurance limit | Did one test merely stop unbroken, or does testing show the curve levels off for this metal and condition? |
| Detectable size or critical size | Can we *find* it now, or will it *break* the part now? |

### Interleaved Practice Set

> [!question] 1. The thinner hanger  
> A round steel hanger rod in a wet washdown area has corroded evenly from 20 mm to 18 mm in diameter. A pump makes its load rise and fall all day, with the same forces as when it was new. The inspection interval is 5 months, based on a crack growth time of 10 months worked out for the new rod.
>
> (a) By how much has the stress risen?  
> (b) Can you keep the 5-month interval?

> [!check]- Answer & Why  
> **(a)** Stress rises as $(d_0/d)^2 = (20/18)^2 \approx 1.23$, about **23% higher**.
>
> **(b) Not on this evidence.** The highest and lowest stresses both scale up, so the stress *range* is also about 23% higher. Expect faster crack growth and a smaller critical crack. Pits would raise local stress further. The 10-month figure no longer describes this rod.
>
> Get a new growth estimate for the corroded condition, inspect now, and repair or replace the rod if it no longer meets its design requirement. Also stop the cause of the corrosion.

> [!question] 2. "We're only halfway"  
> A welded bracket sees 500 load cycles a day. Inspectors can reliably find a 2 mm crack, and the critical size is 20 mm. Test data in dry air show 9,000 cycles to grow from 2 to 10 mm, then 1,000 cycles from 10 to 20 mm. The bracket actually works in warm salty mist.
>
> (a) Based on the dry data, what is the longest interval allowed by the half rule?  
> (b) A 10 mm crack is found. A supervisor says, "Half the length, so half the life is left." Respond.  
> (c) Can you use the answer to (a) in the plant?

> [!check]- Answer & Why  
> **(a)** Growth time is $9{,}000 + 1{,}000 = 10{,}000$ cycles. Half is 5,000 cycles, or **10 days at most**.
>
> **(b)** Wrong. Only 1,000 of the 10,000 cycles remain in this data, about **2 days**, and that may be optimistic. A longer crack usually grows faster. Take the bracket out of service for repair or replacement.
>
> **(c) No.** A curve is valid only for conditions like those tested. Salty mist can speed crack birth and growth, and welds carry local stress peaks. Get data for the real environment, and meanwhile inspect much more often than the dry-air figure suggests.

> [!question] 3. One fix for two problems  
> Problem A: a lead support sheet has slowly sagged over years at 25 °C. Lead melts at 327 °C.  
> Problem B: a very strong zinc-plated steel bolt snapped hours after tightening, with no added load.
>
> A manager says, "Both were too weak. Buy stronger materials." Evaluate this.

> [!check]- Answer & Why  
> **A is likely creep.** The temperature ratio is $298 / 600 \approx 0.50$, above the rough 0.4 warning level. Room temperature is "hot" for lead. Reduce the stress, add support, or choose a more creep-resistant material. Short-term strength alone does not settle this.
>
> **B suggests hydrogen embrittlement.** Plating can supply hydrogen, tightening supplies tensile stress, and the thread root concentrates it. A *stronger* steel would generally be **more** susceptible. Check the fracture face, then consider a suitable lower strength grade, a lower-hydrogen coating process and proper baking.
>
> The two problems have different causes, so one blanket fix is unsafe.

> [!question] 4. Which bolts go first?  
> In a seawater splash zone, design A uses small carbon steel bolts in a large stainless steel plate. Design B uses small stainless bolts in a large carbon steel plate. Waves load both joints repeatedly. The checklist asks only, "Are all bolts present?"
>
> (a) Which design is more urgent?  
> (b) If an affected 12 mm bolt section corrodes evenly to 9 mm, how much does its stress rise for the same force?  
> (c) What is wrong with the checklist?

> [!check]- Answer & Why  
> **(a) Design A.** The less noble steel is the anode. It is small and connected to a large cathode, so loss is concentrated and fast. In B the anode is large, which usually spreads the attack, though you should still check around the holes.
>
> **(b)** $(12/9)^2 \approx 1.78$, about **78% higher**. Pits can then start fatigue cracks under the wave loading.
>
> **(c)** A bolt can be present and badly wasted or cracked. The check must *find and measure* section loss and cracks, including in hidden areas. Fix the design too, for example with compatible metals or insulation that breaks the electrical path, while keeping water out.

### Novel Transfer Challenge

> [!question] The seafood cooker basket  
> A stainless steel basket is lowered into hot salty water and lifted out 60 times a day, every day. It hangs from four welded lugs. After 14 months, one lug breaks during a normal lift.
>
> - The broken face has curved bands spreading from a small pit beside the weld, and a rough final zone.
> - Fine branching cracks appear elsewhere near the weld.
> - The load was normal, and the lug shows no noticeable stretching.
> - Inspection can reliably find a 3 mm crack. For this duty and environment, growth from 3 mm to critical is estimated at 8 weeks.
>
> The proposals are: "It broke while lifting, so it was overload," "Use a much stronger steel," and "Inspect yearly."
>
> Give your diagnosis, respond to all three proposals, set an inspection limit, and say what you would do today.

> [!check]- Answer & Why  
> **Provisional diagnosis: fatigue starting at a corrosion pit beside the weld, with stress corrosion cracking as a likely second mechanism.**
>
> - The curved bands and ordinary load point to fatigue.
> - The pit and weld are stress raisers.
> - Branching cracks, salt, stainless steel and welding stress point toward SCC.
> - Creep is unlikely. Even at 100 °C, the ratio is only about $373 / 1700 \approx 0.22$.
>
> **Still to check:** have a laboratory examine the fracture face and a cross-section to separate fatigue from SCC, and confirm the alloy and weld quality.
>
> **The proposals**
>
> - *Overload:* the lift was the trigger, not necessarily the root cause. The lug had probably lost its capacity gradually.
> - *Much stronger steel:* this does not remove the pit, weld, salt or load cycles, and may reduce crack tolerance. Choose for environmental resistance and toughness, and improve the weld detail.
> - *Yearly inspection:* 52 weeks is far longer than the 8-week growth time, so a crack could start and break the lug between checks.
>
> **Interval:** no more than $8 \div 2 = 4$ weeks, which is $60 \times 28 = 1{,}680$ lifts. Shorten it if the evidence suggests faster growth.
>
> **Today:** stop using the basket. The other three lugs share the same history, and they may now have carried extra load. Inspect them before any further lift, and preserve the broken pieces without grinding or scrubbing the fracture face. Four weeks is a maximum for checking a sound, approved lug. It is not permission to run a known crack.


# Carve, Pour or Stack: Process–Volume Economics

## One Bracket, Three Routes

## One Bracket, Three Routes

### Advance Organizer

So far you have asked **why parts break**. This chapter asks **how to make them**, and what each way of making them uses up.

Here is the problem. An L-shaped aluminum **bracket** (a small angled piece that holds one thing to another) supported a vibrating motor, and after months of service it snapped. Its broken face showed curved step lines spreading from the sharp inside corner, then a rough final patch. That is the pattern of a crack that started at a notch, grew with each load cycle, and ended in sudden fracture.

The redesign has a **fillet**, which is a rounded inside corner, so the force flow crowds less there. Now someone has to make the new brackets. There are three basic routes: **cut** the shape out, **pour** it, or **build it up**.

> [!question] Entry Prediction  
> The drawing and the aluminum are the same for two orders. Order A is for 2 brackets. Order B is for 2,000.
>
> Will the same manufacturing method be the sensible choice for both? Commit to an answer and one reason.

> [!check]- Answer & Why  
> Often it will not. The shape is identical, but some things are used up **once per order** and others **again for every bracket**. Changing the quantity changes which of these matters most. If you answered "same method, because it is the same shape", keep that answer in mind. You will test it below.

### Intuition to Formalism (Concreteness Fading)

#### Stage 1: Follow the metal

A quick refresher: atoms behave as if joined by springs. Heating makes them shake harder, and at the melting point they shake enough to leave their fixed places, so the solid flows.

Each leg of our bracket is 60 mm long and 10 mm thick, and the bracket is 40 mm wide.

**Route 1: Machining (subtractive).** *Machining* means making a shape by cutting material away from a larger solid piece.

1. Clamp a solid aluminum block, 60 × 60 × 40 mm. *Why:* the block must contain the whole bracket, and it must not move while being cut.
2. Run a spinning cutter, harder than aluminum, through the unwanted region. *Why:* the harder tool forces the softer metal to deform and tear away as curled shavings called **chips**.
3. Stop when only the L remains, with its rounded corner.

What did it spend? The block holds $60 \times 60 \times 40 = 144{,}000$ mm³. The L has a side-face area of $(60 \times 10) + (50 \times 10) = 1{,}100$ mm², so its volume is $1{,}100 \times 40 = 44{,}000$ mm³. That leaves **100,000 mm³ of chips**, more than twice the bracket itself. Chips can be remelted, but you already bought that metal and spent time cutting it off.

**Route 2: Casting (formative).** *Casting* means making a shape by pouring liquid material into a hollow form, called a **mold**, and letting it solidify.

1. First make a steel mold in two halves with a bracket-shaped hollow. *Why:* a liquid has no shape of its own, and two halves can open to release the part.
2. Heat aluminum to about 700 °C and pour it in. *Why:* this is above its melting point, so it flows, while the steel mold (melting near 1,500 °C) stays solid.
3. Let it cool, open the mold, and cut off the **feed stub**, the metal that froze in the pouring channel.
4. Close the same mold and pour again.

What did it spend? **A mold**, made before the first bracket exists. After that, each bracket needs little more than its own metal and a few minutes. The stub can be remelted.

**Route 3: Additive manufacturing.** *Additive manufacturing* (often called 3D printing) means building a part by adding material layer by layer, following a computer model. For metal, one common method uses powder and a laser.

1. Spread a very thin layer of aluminum powder on a flat plate. *Why:* a thin layer can be melted all the way through.
2. A laser melts only the spots that belong to the bracket. *Why:* melted powder freezes onto the layer below, while untouched powder stays loose.
3. Lower the plate, spread more powder, and repeat. At 0.03 mm per layer, a 60 mm tall bracket takes **2,000 layers**.
4. Cut off the **supports**, thin temporary struts that held up overhanging areas.

What did it spend? **Machine hours, again for every bracket.** It needs no mold.

<!-- tapestry-visual:start id=ch04.it01.v1 -->
![Three panels of the same L-shaped bracket. It is cut from a solid block next to a pile of chips, removed from a two-part mold with a feed stub attached, and built in layers in a powder bed with support struts under its overhanging leg.](Attachments/ch04_it01_v1.jpg)
*One bracket, three routes: carve it from a block, pour it into a mold, or build it layer by layer.*
<!-- tapestry-visual:end id=ch04.it01.v1 -->

#### Stage 2: Draw the pattern

In the picture, look for what is left over or must exist first: the **waste chips** beside the **solid block**, the **split mold** and **feed stub**, and the **printed layers** and **supports**. The diagram below shows which steps repeat.

```mermaid
flowchart TB
    subgraph M["Machining: remove"]
        A1["Solid block"] --> A2["Cut metal away"]
        A2 --> A3["Bracket"]
        A2 --> A4["Chips, every bracket"]
    end
    subgraph C["Casting: fill"]
        B0["Make mold, once"] --> B2["Pour into mold"]
        B1["Melt metal"] --> B2
        B2 --> B3["Cool, open, cut off stub"]
        B3 --> B4["Bracket"]
        B3 -. "reuse the mold" .-> B2
    end
    subgraph P["Additive: build up"]
        P1["Spread powder layer"] --> P2["Laser melts the shape"]
        P2 -- "about 2,000 layers" --> P1
        P2 --> P3["Bracket"]
    end
```

#### Stage 3: Tally an order

The times below are **invented for illustration**. They are counted as "workshop hours", which pretends an hour costs the same on every machine. Smaller preparation jobs and material prices are left out.

| Route | Used once per order | Used for each bracket |
| --- | --- | --- |
| Machining | nothing counted | 0.5 h of cutting |
| Casting | 40 h to make the mold | 0.05 h (3 minutes) |
| Additive | nothing counted | 5 h of printing |

**Worked example, 2 brackets:**

- Machining: $2 \times 0.5 = 1$ h
- Casting: $40 + (2 \times 0.05) = 40.1$ h, because the whole mold must be made even for two parts
- Additive: $2 \times 5 = 10$ h

Machining uses the fewest hours.

> [!question] Faded example: now you finish Order B  
> For **2,000 brackets**, find the hours for each route. Then find the mass of chips from machining, using 1 cm³ = 1,000 mm³ and 2.7 g per cm³ of aluminum.

> [!check]- Answer & Why
>
> - Machining: $2{,}000 \times 0.5 = 1{,}000$ h
> - Casting: $40 + (2{,}000 \times 0.05) = 140$ h
> - Additive: $2{,}000 \times 5 = 10{,}000$ h, more than a year of nonstop printing on one printer
>
> Each bracket gives $100$ cm³ of chips, or $270$ g. For the order that is $540{,}000$ g, or **540 kg**.
>
> Casting now wins by a wide margin. The mold took the same 40 hours as before, but 2,000 brackets benefit from it, and each one after that takes only minutes.

#### The rule to keep

> Choose in two passes. **First:** which routes can make this shape in this material? **Second:** for this quantity, which of those uses up the least?

### First-Principles Mechanism & Misconceptions

#### Why each route spends what it spends

| Route | Physical cause | Consequence |
| --- | --- | --- |
| Machining | The block is solid everywhere, so every unwanted region must be cut free, using force over a distance (work) | Deeper hollows mean more chips and more cutting |
| Casting | Liquid takes the shape of its container | The container must be made first, but it shapes the whole part in one pour |
| Additive | The laser melts only a tiny spot at any instant | All the bracket's metal is melted bit by bit, every time |

#### Boundary conditions

- **Shape can rule a route out.** A cutter must be able to reach every surface it cuts. A cast part must be able to come out of its mold. Printed supports must be somewhere you can remove them.
- **Material can rule a route out.** A steel mold works for aluminum because of the large gap in melting temperatures. Metals that melt much hotter, such as steel, are often cast in sand molds instead.
- **Not every mold is reused.** A sand mold is broken to free the part, so a new one is pressed each time around a reusable model of the part. Some of the "mold spend" then repeats.
- **No route repairs a bad design.** The old bracket failed from a sharp corner under cyclic loading. All three new versions need the rounded corner.

#### Misconception: "The shape decides the best process, whatever the quantity"

**Predict.** A colleague says, "It's a simple L-shape. Simple shapes get machined. The order size doesn't matter."

**Refute.** Your tally used one shape throughout. At 2 brackets, machining took 1 h and casting 40.1 h. At 2,000, machining took 1,000 h and casting 140 h. The shape never changed, yet the better choice flipped.

**Repair.** Shape and material decide which routes are **possible**. Quantity helps decide which possible route is **sensible**.

A related trap is to assume that printing gets quick for big orders because it needs no mold. In our example the 2,000th bracket takes about as long as the first. Printing several together can share some powder-spreading time, but each bracket's metal still has to be melted spot by spot.

### Contrasting Cases

| Situation | Sensible first choice | Deciding reason |
| --- | --- | --- |
| One replacement bracket for an old pump, needed in solid aluminum | Machining | A single part does not justify making a mold, and the flat faces are easy to reach |
| 5,000 identical brackets for a shelving product | Casting | One mold serves thousands of pours |
| 3 brackets with winding cooling passages sealed inside | Additive | A cutter cannot reach the passages, while layers can be built around them (loose powder needs an exit hole) |
| **Non-example:** two flat plates welded into an L | None of the three as defined here | This is **joining**. Weld metal is added, but the bracket's shape was not built up layer by layer from a model |

These are starting judgments. Strength requirements, available equipment and prices can change them.

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> For each of the three routes, say how the shape is created and what is characteristically used up.

> [!check]- Answer & Why
>
> - **Machining** removes material from a solid. It uses cutting time and turns metal into chips, for every part.
> - **Casting** fills a mold with liquid that solidifies. It needs the mold first, then little for each part when the mold is reusable.
> - **Additive manufacturing** adds layers. It uses machine hours for every part, with some waste in supports.
>
> The difference that matters is *when* the spending happens: before the order starts, or again with each part.

> [!question] 2. Discrimination  
> Name the route for each.  
> (a) A spinning rod is shaved by a cutting tool into a stepped shaft.  
> (b) Liquid bronze is poured into a hollow form to make a bell.  
> (c) A nozzle lays melted plastic in stacked lines to form a clip.  
> (d) Six holes are drilled into a flat plate.

> [!check]- Answer & Why  
> (a) Machining, because material is removed.  
> (b) Casting, because a liquid takes the shape of a mold.  
> (c) Additive, because the part is built layer by layer. Laser and powder are only one way to do it.  
> (d) Machining. Drilling removes material as chips, even though the plate's outline is unchanged.

> [!question] 3. Novel transfer  
> A valve handle can be machined (1 h each) or cast (60 h to make the mold, then 0.1 h each). Which uses fewer hours for 10 handles, and for 500? What does this say about "choose by shape"?

> [!check]- Answer & Why  
> **10 handles:** machining takes $10$ h and casting takes $60 + 1 = 61$ h, so machine them.
>
> **500 handles:** machining takes $500$ h and casting takes $60 + 50 = 110$ h, so cast them.
>
> The handle's shape is the same in both orders, so shape alone cannot settle the choice. This tally covers hours only. Material and hourly prices could shift where the advantage changes.

> [!question] 4. Spiral link: atoms on springs  
> Using atomic motion, explain why casting lets aluminum fill a shaped hollow, and why the steel mold does not flow with it.

> [!check]- Answer & Why  
> Heating makes atoms shake harder. At about 700 °C, aluminum atoms move enough to leave their fixed places and slide past one another, so the metal flows into the hollow. The same temperature is far below steel's melting point, so steel's atoms stay in place and the mold keeps its shape. On cooling, the aluminum atoms settle into fixed positions again, forming crystal grains in the shape of the hollow.

### Retention Anchors

**Primitives**

- **Machining:** remove material from a solid; chips and cutting time.
- **Casting:** fill a mold and solidify; mold first, then quick repeats.
- **Additive manufacturing:** build in layers; machine hours each time.

**Causal edges**

- Liquid has no shape of its own → casting needs a mold.
- A reusable mold serves many parts → larger quantities favor casting.
- Printing melts each part bit by bit → a bigger order does not give you a shortcut like a reusable mold does.
- Shape and material limit the options → quantity helps choose among them.

**Refuted**

- "The shape picks the process, whatever the quantity."
- "No mold means printing stays quick for large orders."

**Next:** you will turn this tally of what gets used up into money per bracket.

## Pay Once or Pay Every Time: Unit Cost

## Pay Once or Pay Every Time: Unit Cost

### Advance Organizer

**Goal.** Given the bills for making a part, you will work out what **each part** costs at any quantity, and predict where that cost stops falling.

**What you need.**

- You can rearrange a single equation.
- From *One Bracket, Three Routes*: a bracket can be carved from a block (machining), shaped in a mold (casting) or built up layer by layer (additive).

**When to use this.** Use it whenever someone states a "cost per part". Your first question should be: *at what quantity?*

> [!question] Entry Prediction  
> A foundry (a metal-casting shop) spends $3,000 once to make a mold and get ready. After that, each bracket costs it $5. For an order of 1,000 brackets, the cost works out to $8 each.
>
> 1. What does each bracket cost if the order is only **10**?
> 2. If the order doubles from 1,000 to **2,000**, does the cost of each one halve?
>
> Commit to two numbers before opening the answer.

> [!check]- Answer & Why
>
> 1. **$305 each**, not $8. The $3,000 is still spent, but only 10 brackets share it: $300 each, plus $5.
> 2. **No.** It falls from $8 to **$6.50**. Only the $3 share of the one-time $3,000 halves, to $1.50. The $5 does not change.
>
> The tempting idea is that "casting costs $8 a bracket", as if each process had one price. The same foundry, mold and bracket give $305 or $6.50 depending on how many you order.

### Conceptual Why + Worked Example

#### Two kinds of bill

Every cost of making a part behaves in one of two ways.

- A **fixed cost** ($F$) is paid to get started, whether you then make 1 part or 10,000. It includes **tooling** (hardware made specially for this part, such as a mold), **setup** (getting a machine ready before the first good part) and **programming** (writing the instructions a computer-controlled machine follows).
- A **variable cost per part** ($v$) is paid again for every part, such as the metal that goes into it.

The sorting test is: **"If I make one more part, do I pay this again?"** If yes, it is variable. If no, it is fixed.

```mermaid
flowchart TD
    A["One cost item"] --> B{"Paid again for<br/>one more part?"}
    B -->|No| C["Fixed cost F"]
    B -->|Yes| D["Variable cost v per part"]
    C --> E["Total cost C = F + v × n"]
    D --> E
    E --> G["Divide by quantity n"]
    G --> H["Unit cost U = F ÷ n + v"]
```

#### Worked example: the cast bracket

These are illustrative figures, not market prices. The foundry lists: mold $2,400, setup $600, metal $3 per bracket, and melting, pouring and handling $2 per bracket.

**Step 1: Sort.** *Why first? A misplaced item gets multiplied, or divided, when it should not be.*

$$
F = 2400 + 600 = \$3{,}000 \qquad v = 3 + 2 = \$5 \text{ per part}
$$

**Step 2: Build the total for $n$ parts.** *Why? $F$ appears once, while $v$ repeats $n$ times.*

$$
C = F + vn = 3000 + 5n
$$

On a graph of total cost against quantity, this is a straight line. It starts at $3,000 and its slope (rise over run) is $5 per part.

**Step 3: Divide by the quantity.** *Why? All $n$ parts must carry the whole total between them.*

$$
U = \frac{C}{n} = \frac{F}{n} + v = \frac{3000}{n} + 5
$$

$U$ is the **unit cost**: the total cost per part made.

**Step 4: Try several quantities.** *Why? One value cannot show you the trend.*

| Quantity $n$ | Fixed share $3000/n$ | Variable $v$ | Unit cost $U$ |
| --- | --- | --- | --- |
| 1 | $3,000 | $5 | $3,005 |
| 10 | $300 | $5 | $305 |
| 100 | $30 | $5 | $35 |
| 1,000 | $3 | $5 | $8 |
| 10,000 | $0.30 | $5 | $5.30 |

#### Where it levels off

Each tenfold rise in quantity cuts the fixed share to one tenth. The variable cost stays put, so it forms a **floor** that $U$ approaches but never reaches.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 360" width="100%" role="img" aria-label="Unit cost falls steeply from 35 at 100 parts to 8 at 1,000 parts, then flattens to 5.30 at 10,000 parts, just above a floor of 5." font-family="sans-serif" font-size="13" fill="currentColor">  
<title>Unit cost levels off at the variable cost (svg_diagram)</title>  
<text x="300" y="20" text-anchor="middle" font-size="14">Unit cost levels off (svg_diagram)</text>  
<g stroke="currentColor" stroke-opacity="0.2"><line x1="80" y1="235" x2="560" y2="235" /><line x1="80" y1="170" x2="560" y2="170" /><line x1="80" y1="105" x2="560" y2="105" /><line x1="80" y1="40" x2="560" y2="40" /><line x1="320" y1="40" x2="320" y2="300" /><line x1="560" y1="40" x2="560" y2="300" /></g>  
<g stroke="currentColor"><line x1="80" y1="40" x2="80" y2="300" /><line x1="80" y1="300" x2="560" y2="300" /></g>  
<g text-anchor="end"><text x="72" y="304">0</text><text x="72" y="239">10</text><text x="72" y="174">20</text><text x="72" y="109">30</text><text x="72" y="44">40</text></g>  
<g text-anchor="middle"><text x="80" y="319">100</text><text x="320" y="319">1,000</text><text x="560" y="319">10,000</text><text x="320" y="345">Quantity (each gridline step is ×10)</text></g>  
<text x="25" y="170" text-anchor="middle" transform="rotate(-90 25 170)">Unit cost (USD)</text>  
<line x1="80" y1="267.5" x2="560" y2="267.5" stroke="currentColor" stroke-dasharray="6 4" />  
<text x="330" y="287">Floor = variable cost (5)</text>  
<polyline fill="none" stroke="currentColor" stroke-width="3" points="80,72.5 152.2,170 194.5,202.5 247.8,228.5 320,248 392.2,257.8 434.5,261 487.8,263.6 560,265.6" />  
<line x1="152.2" y1="170" x2="152.2" y2="267.5" stroke="currentColor" stroke-width="1.5" />  
<text x="158" y="248">fixed share</text>  
<circle cx="80" cy="72.5" r="4" /><text x="90" y="70">35</text>  
<circle cx="320" cy="248" r="4" /><text x="320" y="237" text-anchor="middle">8</text>  
<circle cx="560" cy="265.6" r="4" /><text x="560" y="255" text-anchor="middle">5.30</text>  
</svg>

The gap between the curve and the dashed floor is the fixed share, $F/n$.

**Step 5: Work backwards from a target.** *How many brackets bring the unit cost within 10% of the floor, which is $5.50?*

$$
5.50 = \frac{3000}{n} + 5 \;\Rightarrow\; n = \frac{3000}{5.50 - 5} = 6{,}000
$$

In general, $n = F/(U_\text{target} - v)$. A target at or below $v$ cannot be reached at any quantity.

### Faded Example

Now the same bracket is **machined**. A *fixture* is a custom clamp that holds this particular part while it is cut.

> [!question] Fill the blanks
>
| Cost item | Fixed or variable? |
| --- | --- |
| Programming, $300 | Fixed |
| Metal block, $6 per bracket | Variable |
| Fixture, $500 | ______ |
| Setup, $100 | ______ |
| Running the machine with its operator, $12 per bracket | ______ |
>
> 1. $F =$ ______ and $v =$ ______
> 2. $C =$ ______ $+$ ______ $\times n$
> 3. $U$ at 50 brackets $=$ ______
> 4. $U$ at 500 brackets $=$ ______
> 5. The floor is ______
> 6. To reach $20 per bracket, $n =$ ______

> [!check]- Answer & Why  
> The fixture and setup are **fixed** because one more bracket does not make you buy them again. Machine and operator running cost is **variable** because every bracket uses more of it.
>
> 1. $F = 300 + 500 + 100 = \$900$ and $v = 6 + 12 = \$18$
> 2. $C = 900 + 18n$
> 3. $U = 900/50 + 18 = \$36$
> 4. $U = 900/500 + 18 = \$19.80$
> 5. The floor is **$18**, the variable cost. Larger orders only shrink the $900 share.
> 6. $n = 900/(20 - 18) = 450$
>
> Ten times the quantity (50 to 500) did not cut the unit cost to a tenth. Only the fixed share fell tenfold, from $18 to $1.80.

### Boundary Conditions & Failure Modes

#### "3D printing gets cheap in bulk, like molding"

This is wrong for the usual reason: it ignores how large $F$ is compared with $v$. Compare a 3D-printed plastic clip with an **injection-molded** one (melted plastic pushed into a reusable metal mold). Again, the figures are illustrative.

| Route | $F$ | $v$ | $U$ at 100 | $U$ at 10,000 | Fall |
| --- | --- | --- | --- | --- | --- |
| 3D printed | $60 | $40 | $40.60 | $40.006 | about 1.5% |
| Injection molded | $20,000 | $0.50 | $200.50 | $2.50 | about 99% |

The printed clip has little fixed cost to spread, so it is already near its floor at 100 parts. Making far more of them barely helps. To lower that floor you must lower $v$ itself.

#### When $U = F/n + v$ needs repair

The simple formula assumes $F$ is paid once and $v$ stays constant. Check both.

| What happens | Effect on the cast bracket |
| --- | --- |
| **Tooling wears out.** The mold lasts 5,000 parts and you need 6,000. | A second mold is needed: $F = \$5{,}400$ and $U = \$5.90$, not $5.50. |
| **Work is split into batches.** 1,000 parts are made as 10 separate runs of 100. | Setup is paid 10 times: $F = 2400 + 10 \times 600 = \$8{,}400$ and $U = \$13.40$, not $8. |
| **The mold already exists.** You reorder 10 brackets. | Only setup is new: $U = 600/10 + 5 = \$65$, not $305. |
| **$v$ changes.** Metal is discounted in bulk, or some castings are rejected. | The floor moves down with a discount, or up when good parts must pay for rejects. |

The formula also says nothing about whether the part will **survive**. A low unit cost does not show that a bracket can withstand its design load or repeated loading. That is a separate check.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A pump cover is **sand cast**. A reusable *pattern* (a model of the part) is pressed into sand to form a mold, and each sand mold is destroyed to get the casting out.
>
> Costs: pattern $1,200; setup $300 (one run); metal $9 per cover; making each sand mold and pouring it $6.
>
> Find the unit cost at 25 and at 1,500 covers, the floor, and the quantity that gives $17.50 per cover. Assume the pattern does not wear out.

> [!check]- Answer & Why  
> $F = 1200 + 300 = \$1{,}500$ and $v = 9 + 6 = \$15$.
>
> - At 25: $U = 1500/25 + 15 = \$75$
> - At 1,500: $U = 1500/1500 + 15 = \$16$
> - Floor: **$15**
> - For $17.50: $n = 1500/(17.50 - 15) = 600$
>
> The trap is the word "mold". The **sand mold** is remade for every cover, so it is variable. The **pattern** is reused, so it is fixed. Sort by whether you pay again, not by the item's name.

> [!question] Transfer: uncover the hidden costs  
> A supplier quotes the same molded knob at **$12 each for 500** and **$9 each for 1,000**. A colleague says: "Doubling the order saved $3, so ordering 2,000 will bring it to $6."
>
> Assume the quotes follow a one-time charge plus a constant charge per knob. Find both charges, then judge the claim.

> [!check]- Answer & Why  
> Convert unit prices back to totals: $500 \times 12 = \$6{,}000$ and $1000 \times 9 = \$9{,}000$.
>
> The slope of the total is the per-part charge:
>
> $$
> v = \frac{9000 - 6000}{1000 - 500} = \$6
> $$
>
> Then $F = 6000 - 6 \times 500 = \$3{,}000$.
>
> At 2,000 knobs, $U = 3000/2000 + 6 = \$7.50$, so the claim is **wrong**. Each doubling halves only the fixed share: $6, then $3, then $1.50. The colleague's $6 is the floor, which no finite order reaches.
>
> These are the supplier's *prices*, which may include profit, so they need not equal its actual costs.

### Retention Anchors

**Decision triggers**

- You hear "it costs X per part": ask **at what quantity**.
- You see a list of bills: ask **"Do I pay this again for one more part?"**
- You are given totals or quotes at two quantities: find the slope for $v$, then subtract to find $F$.

**What stays true** (while $F$ is paid once and $v$ is constant)

- $C = F + vn$
- $U = F/n + v$
- At $n = 1$, $U = F + v$. At very large $n$, $U$ approaches $v$.
- When $F/n$ is much larger than $v$, more quantity helps a lot. When it is much smaller than $v$, more quantity barely helps.

**Error traps**

- Treating a process as having one price per part.
- Halving the whole unit cost when the quantity doubles.
- Forgetting that setup repeats with each batch and worn tooling must be replaced.
- Reading "cheapest" as "strong enough".

## The Crossover Volume: When a Mold Pays for Itself

## The Crossover Volume: When a Mold Pays for Itself

### Advance Organizer

**Goal.** Given two ways of making the same part, find the order size at which the cheaper choice switches, and say which way wins on each side.

A **route** is one way of making a part. Two examples are **machining** (cutting material away from a solid block) and **casting** (pouring liquid material into a shaped cavity and letting it solidify). The cavity is called a **mold**. Molds and other equipment built for one particular part are called **tooling**.

**What you already have**

- **Unit cost:** you pay a **fixed cost** once (tooling, setup, programming) and a **variable cost** for every part. Unit cost = fixed ÷ quantity + variable.
- **Reading a line:** its height at zero is the starting value, and its slope (rise over run) is how much it climbs per step to the right.

**When this procedure applies.** Use it when both routes make an acceptable part, and each has a known fixed cost and a steady cost per part. All prices in this unit are made-up teaching figures.

> [!question] Entry Prediction  
> A pump bracket can be made two ways.
>
| Route | Fixed cost | Cost per bracket |
| --- | --- | --- |
| Machining | $400 | $38 |
| Casting | $6,400 | $8 |
>
> Casting is $30 cheaper on every bracket. You need **50** brackets. Which route costs less in total, and by how much? Commit to a number before opening the answer.

> [!check]- Answer & Why  
> **Machining, by $4,500.**
>
> - Machining: $400 + 50 \times 38 = 2{,}300$ dollars.
> - Casting: $6{,}400 + 50 \times 8 = 6{,}800$ dollars.
>
> Casting does save $30 per bracket, which is $1,500 over 50 brackets. But you paid an extra $6,000 up front to get that saving. You have earned back only a quarter of it.
>
> **The trap:** "lower cost per part" does not mean "lower cost". It depends on how many parts there are.

### Conceptual Why + Worked Example

#### Why it works: a debt and its repayment

Choosing casting is like taking on a debt. You start $6,000 behind, because $6,400 − $400 = $6,000. This extra fixed cost is the **tooling premium**.

Every bracket you then make pays back $30, because $38 − $8 = $30. This is the **saving per part**.

| Brackets made | Paid back so far | Premium still unrecovered | Cheaper route |
| --- | --- | --- | --- |
| 0 | $0 | $6,000 | Machining |
| 50 | $1,500 | $4,500 | Machining |
| 100 | $3,000 | $3,000 | Machining |
| 200 | $6,000 | $0 | Tie |
| 500 | $15,000 | none ($9,000 ahead) | Casting |

The order size where the debt is exactly repaid is the **crossover quantity**, written $Q^{*}$.

#### The same thing as a picture

Plot total cost against quantity. Each route is a straight line. Its fixed cost sets where it starts, and its cost per part sets its slope.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 400" role="img" style="max-width:100%;height:auto;font-family:sans-serif">  
<title>Total cost of machining and casting against quantity (svg_diagram)</title>  
<desc>The machining line starts low and rises steeply. The casting line starts higher and rises gently. They cross at 200 parts and 8 thousand dollars.</desc>  
<g stroke="currentColor" stroke-width="1.5" fill="none">  
<path d="M70 30 V340 H610" />  
<path d="M65 190 H70 M65 40 H70 M202.5 340 V345 M335 340 V345 M467.5 340 V345 M600 340 V345" />  
</g>  
<g fill="currentColor" font-size="13">  
<text x="60" y="344" text-anchor="end">0</text>  
<text x="60" y="194" text-anchor="end">8</text>  
<text x="60" y="44" text-anchor="end">16</text>  
<text x="70" y="360" text-anchor="middle">0</text>  
<text x="202.5" y="360" text-anchor="middle">100</text>  
<text x="335" y="360" text-anchor="middle">200</text>  
<text x="467.5" y="360" text-anchor="middle">300</text>  
<text x="600" y="360" text-anchor="middle">400</text>  
<text x="335" y="385" text-anchor="middle">Quantity (parts)</text>  
<text x="20" y="190" text-anchor="middle" transform="rotate(-90 20 190)">Total cost (thousand dollars)</text>  
</g>  
<line x1="70" y1="332.5" x2="600" y2="47.5" stroke="`#d9730d`" stroke-width="3" />  
<line x1="70" y1="220" x2="600" y2="160" stroke="`#2f80ed`" stroke-width="3" stroke-dasharray="10 5" />  
<line x1="335" y1="190" x2="335" y2="340" stroke="currentColor" stroke-width="1" stroke-dasharray="3 4" />  
<circle cx="335" cy="190" r="6" fill="currentColor" />  
<g fill="currentColor" font-size="14">  
<text x="505" y="60" text-anchor="end">Machining (solid, steep)</text>  
<text x="600" y="145" text-anchor="end">Casting (dashed, shallow)</text>  
<text x="322" y="176" text-anchor="end">Crossover: 200 parts</text>  
<text x="200" y="318" text-anchor="middle">Machining wins</text>  
<text x="470" y="318" text-anchor="middle">Casting wins</text>  
</g>  
</svg>

The **lower** line is the cheaper route. Casting starts higher but climbs more slowly, so it eventually passes underneath.

#### The same thing as algebra

Call the two fixed costs $F_M$ (machining) and $F_C$ (casting), and the two costs per part $v_M$ and $v_C$. At the crossover the totals are equal:

$$
F_M + v_M Q^{*} = F_C + v_C Q^{*}
$$

Move the quantity terms to one side and the fixed costs to the other:

$$
(v_M - v_C)\,Q^{*} = F_C - F_M
$$

Divide by the saving per part:

$$
Q^{*} = \frac{F_C - F_M}{v_M - v_C} = \frac{\text{tooling premium}}{\text{saving per part}}
$$

#### Worked example: the pump bracket

| Step | Action | Why this step |
| --- | --- | --- |
| 1. Gate | Confirm both routes meet the strength and tolerance requirements (assumed here) | A part that fails in service is not a bargain at any quantity |
| 2. Identify | Casting has the higher fixed cost | This is the route that has to earn its way back |
| 3. Premium | $6{,}400 - 400 = 6{,}000$ dollars | Only the **extra** fixed cost needs recovering |
| 4. Saving | $38 - 8 = 30$ dollars per part | This is what each part repays |
| 5. Divide | $6{,}000 \div 30 = 200$ parts | How many repayments clear the debt |
| 6. Verdict | Below 200, machine. Above 200, cast. At 200, tie | The route with less tooling wins short runs |
| 7. Check | $400 + 200 \times 38 = 8{,}000$ and $6{,}400 + 200 \times 8 = 8{,}000$ | Equal totals confirm the answer |

### Faded Example

> [!question] Fill in steps 3 to 7  
> A plastic cable clip can be **3D printed** (built up layer by layer, with no mold) or formed in a mold. Both routes give an acceptable clip.
>
| Route | Fixed cost | Cost per clip |
| --- | --- | --- |
| 3D printing | $100 | $14 |
| Mold | $4,750 | $5 |
>
> 1. Gate: both routes pass. ✔
> 2. Higher fixed cost: the mold. ✔
> 3. Tooling premium = ______
> 4. Saving per part = ______
> 5. $Q^{*}$ = ______
> 6. Smallest **whole** number of clips at which the mold is strictly cheaper = ______
> 7. Check the totals at the whole numbers just below and just above $Q^{*}$.

> [!check]- Answer & Why  
> 3. $4{,}750 - 100 = 4{,}650$ dollars. Subtract the printing fixed cost, because you would pay that much anyway if you printed.  
> 4. $14 - 5 = 9$ dollars per clip.  
> 5. $4{,}650 \div 9 \approx 516.7$ clips.  
> 6. **517.** You cannot make 0.7 of a clip, and at 516 the premium is not yet fully repaid, so round **up**.  
> 7. The check:
>
| Clips | Printing total | Mold total | Cheaper |
| --- | --- | --- | --- |
| 516 | $7,324 | $7,330 | Printing, by $6 |
| 517 | $7,338 | $7,335 | Mold, by $3 |

### Boundary Conditions & Failure Modes

#### One route can win at every quantity

The formula assumes a trade: you pay **more** up front in order to pay **less** per part. Without that trade, there is nothing to repay.

Suppose route X has a fixed cost of $300 and costs $12 per part. Route Y has a fixed cost of $2,000 and costs $15 per part. Y is worse on both counts, so X wins at every quantity.

If you divide anyway, you get $1{,}700 \div (-3) \approx -567$ parts. A negative order size is a warning that the lines never cross for any real quantity.

```mermaid
flowchart TD
    A["Two acceptable routes"] --> B{"Is one no worse on both costs<br/>and better on at least one?"}
    B -- "Yes" --> C["That route wins at every quantity<br/>above zero. Stop."]
    B -- "No" --> D{"Do both cost pairs match exactly?"}
    D -- "Yes" --> E["Tie at every quantity"]
    D -- "No" --> F["Crossover = tooling premium / saving per part"]
    F --> G["Below: lower fixed cost wins<br/>Above: lower cost per part wins"]
```

#### The mold can wear out

The line for casting assumes one mold lasts for the whole order. Say the $6,000 premium on the bracket is all mold, and a mold survives only **150** brackets.

Each mold then repays at most $150 \times 30 = 4{,}500$ dollars, less than the $6,000 it costs. Buying a second mold only adds another debt. Casting **never** wins, even though the simple formula said 200.

**Check:** the number of parts one mold can make must exceed the mold's cost divided by the saving per part, or that mold never pays for itself. If molds must be replaced, compare the totals directly, adding each new mold as you buy it.

#### Other ways the answer breaks

- **A route fails the requirements.** If a part would crack under repeated loading or miss its tolerance, remove that route before doing any arithmetic.
- **The cost per part changes with volume.** A bulk material discount bends the line. Recalculate using the price that applies in each quantity range.
- **The expected order is close to $Q^{*}$.** The money at stake is small. The gap between totals is (saving per part) × (distance from $Q^{*}$). For the bracket, being 10 parts away is worth $300.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: the gear housing  
> Both routes meet the requirements, and one mold lasts for any order here.
>
| Route | Fixed cost | Cost per housing |
| --- | --- | --- |
| Machining | $900 | $72 |
| Casting | $15,900 | $22 |
>
> Find the crossover quantity and say who wins on each side. Then state how much the better route saves on an order of **450**.

> [!check]- Answer & Why
>
> - Premium: $15{,}900 - 900 = 15{,}000$ dollars.
> - Saving: $72 - 22 = 50$ dollars per housing.
> - Crossover: $15{,}000 \div 50 = 300$ housings.
> - Below 300, machine. Above 300, cast. At 300, the two tie.
> - At 450, casting saves $50 \times (450 - 300) = 7{,}500$ dollars. The first 300 parts repay the premium, so only the remaining 150 are profit.
>
> **Direct check:** machining costs $33,300 and casting costs $25,800.

> [!question] Problem 2 (transfer): four quotes  
> All four routes make an acceptable part, and the tooling lasts for any order here.
>
| Route | Fixed cost | Cost per part |
| --- | --- | --- |
| A: 3D print | $100 | $60 |
| B: Machine | $700 | $40 |
| C: Cast | $5,700 | $15 |
| D: Outside shop | $2,000 | $45 |
>
> Which route should you use at each order size? A colleague says, "C has the lowest cost per part, so it is the best long-term choice for our 80-part order." Respond with numbers.

> [!check]- Answer & Why  
> **Remove D first.** B has both a lower fixed cost ($700 against $2,000) and a lower cost per part ($40 against $45). D can never beat it.
>
> **Compare neighbors in order of rising fixed cost:**
>
> - A to B: $600 \div 20 = 30$ parts.
> - B to C: $5{,}000 \div 25 = 200$ parts.
>
| Order size | Cheapest route |
| --- | --- |
| Below 30 | A: 3D print |
| 30 to 200 | B: Machine |
| Above 200 | C: Cast |
>
> At exactly 30, A and B tie. At exactly 200, B and C tie.
>
> **Why not use the A-to-C crossover?** It is $5{,}600 \div 45 \approx 124$ parts. A and C do tie there, but B is cheaper than both, so that crossing does not change your decision. With three or more routes, only crossings between the **cheapest** lines matter.
>
> **The colleague's claim:** at 80 parts, B costs $3,900, A costs $4,900 and C costs $6,900. C is $3,000 more expensive than B. "Long-term" helps C only if the total number of parts made with that same mold will actually pass 200. If repeat orders are certain and will reuse the mold, count them in the quantity.

### Retention Anchors

**Decision triggers**

- "This route is cheaper per part" → ask **"How many parts, and what extra did we pay up front?"**
- A mold or other tooling is proposed → calculate **premium ÷ saving per part**.
- Several quotes → first discard any route that another beats on both costs.

**Invariants**

- At $Q^{*}$, the two **totals** are equal, and so are the two unit costs.
- Below $Q^{*}$, the lower fixed cost wins. Above it, the lower cost per part wins.

**Common error traps**

| Trap | Correction |
| --- | --- |
| Lowest cost per part means cheapest | Only for a large enough quantity, unless its fixed cost is also no higher |
| Dividing the whole fixed cost by the saving | Divide the **difference** in fixed costs |
| Reporting a negative crossover | The routes never cross, so name the one that always wins |
| Rounding $Q^{*}$ to the nearest whole number | Round **up** for the first quantity where tooling strictly wins (if $Q^{*}$ is already whole, add 1) |
| Forgetting tool wear | Check that the tool lasts long enough to repay itself |
| Comparing costs before requirements | Remove unacceptable parts first |

## Why 3D Printing Does Not Scale Like Injection Molding

## Why 3D Printing Does Not Scale Like Injection Molding

### Advance Organizer

**Where this fits.** In *One Bracket, Three Routes* you met machining (carve), casting (pour) and additive manufacturing (stack). In *The Crossover Volume* you compared two routes using a fixed cost and a variable cost per part. Those costs were handed to you. This unit shows **where the variable cost comes from**, and why it is tiny for a mold and stubbornly large for a printer.

**Two refreshers.**

- **Polymers:** plastics are long chain molecules, and a *thermoplastic* softens when heated and firms up again when cooled.
- **Crossover:** a mold pays for itself once the quantity exceeds the tooling premium ÷ saving per part.

**The problem it solves.** A 3D printer needs no mold, so it looks like the cheap choice. You need to know at what quantity that stops being true, and why. This unit compares cost only, between routes that both make a part strong enough for its job.

**Words you need first**

| Term | Plain meaning |
| --- | --- |
| Nozzle | The small heated tip of a printer that lays down a thin line of melted plastic |
| Mold | A hollow metal tool shaped like the outside of the part |
| Cavity | One part-shaped hollow inside a mold (a mold can have several) |
| Shot | The plastic pushed into the mold in one go |
| Cycle | One full round of a machine, after which it starts again |
| Machine rate | The charge for one hour of machine use, covering the machine, power and attention |

> [!question] Entry Prediction  
> An order for a small plastic cable clip grows from 100 to 10,000. Printing costs $20 to set up, then $1.60 per clip.
>
> 1. By about how much does the printed **cost per clip** fall: 99%, 50% or 11%?
> 2. If the shop runs 20 printers instead of 1, what happens to cost per clip?
>
> Commit to both answers before opening the block.

> [!check]- Answer & Why
>
> 1. **About 11%.** At 100 clips each costs $20/100 + 1.60 = \$1.80$. At 10,000 each costs $20/10{,}000 + 1.60 = \$1.602$. Only the setup share can shrink, and it was small to begin with.
> 2. **Essentially nothing.** The clips are finished sooner, but each still needs the same printer time, and that time is what you pay for.

### Intuition to Formalism

#### Concrete: two ways to make 1 clip, then many

**Printing.** One nozzle draws the clip as a thin line, layer on top of layer. To make a second clip, the nozzle must draw the whole shape again.

**Injection molding.** A machine clamps a steel mold shut, pushes melted plastic into it, waits for the plastic to cool until it holds its shape, then opens and drops the parts. With four cavities, all four clips fill and cool **at the same time**.

<!-- tapestry-visual:start id=ch04.it04.v1 -->
![Side-by-side comparison: a printer nozzle partway through a single cable clip, and an opened four-cavity mold dropping four identical clips onto a pile.](Attachments/ch04_it04_v1.jpg)
*One nozzle traces one clip; one mold opening releases four.*
<!-- tapestry-visual:end id=ch04.it04.v1 -->

In the picture, compare **One nozzle** on the left with **Four cavities** on the right. The nozzle can work on only one spot at a time. The mold works on four whole clips at once.

#### Representational: the two loops

```mermaid
flowchart TB
  subgraph M["Molding: one cycle of about 30 s gives 4 clips"]
    direction LR
    A[Clamp mold shut] --> B[Inject melted plastic]
    B --> C[Cool all 4 together, longest step]
    C --> D[Open and drop 4 clips]
    D --> A
  end
  subgraph P["Printing: about 30 min gives 1 clip"]
    direction LR
    E[Nozzle traces one thin layer] --> F{Clip finished?}
    F -- No --> E
    F -- Yes --> G[Remove 1 clip]
  end
```

**Per-part machine time** is the machine time that one part uses up. For a mold, cavities share the cycle:

$$
\text{per-part time} = \frac{\text{cycle time}}{\text{number of cavities}} = \frac{30\text{ s}}{4} = 7.5\text{ s}
$$

For the printer it is 30 minutes, or 1,800 s. That is **240 times longer**.

#### Worked Example: where does molding overtake printing?

All prices here are illustrative, chosen to show the method. Plastic is set at the same price for both routes so that the effect of time stands out.

|  | Printing | Molding (4 cavities) |
| --- | --- | --- |
| Fixed cost | $20 (setup) | $8,000 (mold and setup) |
| Material per clip | $0.10 | $0.10 |
| Machine rate | $3 per hour | $60 per hour |
| Per-part machine time | 0.5 h | 7.5 s |

**Step 1. Turn time into money**, because a part is charged for the machine time it occupies.

$$
\text{Print: } 0.5 \times 3 = \$1.50 \qquad \text{Mold: } \frac{7.5}{3600} \times 60 = \$0.125
$$

The molding machine costs 20 times more per hour, but each clip uses it 240 times more briefly. Its machine cost per clip is therefore $240/20 = 12$ times smaller.

**Step 2. Add material to get the variable cost**, because both are spent again on every clip.

$$
\text{Print: } 0.10 + 1.50 = \$1.60 \qquad \text{Mold: } 0.10 + 0.125 = \$0.225
$$

**Step 3. Find the tooling premium**, the extra fixed cost the mold must earn back.

$$
8{,}000 - 20 = \$7{,}980
$$

**Step 4. Find the saving per part**, which is how fast the mold earns it back.

$$
1.60 - 0.225 = \$1.375
$$

**Step 5. Divide.**

$$
\frac{7{,}980}{1.375} \approx 5{,}804 \text{ clips (rounded up)}
$$

Below this quantity, print. From 5,804 clips upward, mold.

#### What quantity does to each route

| Quantity | Printed, per clip | Molded, per clip |
| --- | --- | --- |
| 1 | $21.60 | $8,000.23 |
| 10 | $3.60 | $800.23 |
| 100 | $1.80 | $80.23 |
| 1,000 | $1.62 | $8.23 |
| 10,000 | $1.602 | $1.03 |
| 100,000 | $1.600 | $0.31 |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 390" width="100%" role="img" aria-label="(svg_diagram) Unit cost against quantity on powers-of-ten axes. The printing curve flattens near 1.60 dollars. The molding curve falls steeply and crosses it near 5,804 clips.">  
 <text x="330" y="16" text-anchor="middle" font-size="14" fill="currentColor">Unit cost vs. quantity (svg_diagram)</text>  
 <g stroke="currentColor" stroke-opacity="0.18" stroke-width="1">  
 <path d="M80 30H580M80 90H580M80 150H580M80 210H580M80 270H580M80 330H580" />  
 <path d="M180 30V330M280 30V330M380 30V330M480 30V330M580 30V330" />  
 </g>  
 <path d="M80 30V330H580" fill="none" stroke="currentColor" stroke-width="1.5" />  
 <g font-size="11" fill="currentColor" text-anchor="end">  
 <text x="73" y="34">10,000</text>  
 <text x="73" y="94">1,000</text>  
 <text x="73" y="154">100</text>  
 <text x="73" y="214">10</text>  
 <text x="73" y="274">1</text>  
 <text x="73" y="334">0.1</text>  
 </g>  
 <g font-size="11" fill="currentColor" text-anchor="middle">  
 <text x="80" y="348">1</text>  
 <text x="180" y="348">10</text>  
 <text x="280" y="348">100</text>  
 <text x="380" y="348">1,000</text>  
 <text x="480" y="348">10,000</text>  
 <text x="580" y="348">100,000</text>  
 <text x="330" y="372">Quantity (clips)</text>  
 <text x="18" y="180" transform="rotate(-90 18 180)">Unit cost (USD)</text>  
 </g>  
 <polyline points="80,190 130,216 180,237 230,249 280,255 380,257 480,258 580,258" fill="none" stroke="`#d9730d`" stroke-width="3" />  
 <polyline points="80,36 180,96 280,156 330,186 380,215 430,244 456,258 480,269 530,289 580,301" fill="none" stroke="`#2f80ed`" stroke-width="3" />  
 <path d="M456 258V330" stroke="currentColor" stroke-dasharray="4 4" />  
 <circle cx="456" cy="258" r="5" fill="currentColor" />  
 <text x="456" y="232" text-anchor="middle" font-size="12" fill="currentColor">Crossover 5,804</text>  
 <text x="140" y="240" font-size="12" fill="`#d9730d`">Printing: flattens early</text>  
 <text x="195" y="90" font-size="12" fill="`#2f80ed`">Molding: keeps falling</text>  
</svg>

On these powers-of-ten axes, the printing curve goes flat by about 100 clips. The molding curve is still falling at 100,000.

> [!question] Faded Example: a cable holder  
> Printing: $10 setup, $0.20 material, 15 minutes per part at $4 per hour.  
> Molding: $3,000 mold, $0.20 material, 24 s cycle, 2 cavities, $60 per hour.
>
> Step 1 (done for you): printed variable cost $= 0.20 + 0.25 \times 4 = \$1.20$.  
> Step 2: molded per-part time = ?  
> Step 3: molded variable cost = ?  
> Step 4: crossover quantity = ?

> [!check]- Answer & Why  
> **Step 2:** $24/2 = 12$ s, because the two cavities share one cycle.  
> **Step 3:** $0.20 + \frac{12}{3600}\times 60 = \$0.40$.  
> **Step 4:** $(3{,}000 - 10)/(1.20 - 0.40) = 2{,}990/0.80 = 3{,}737.5$, so molding is cheaper from **3,738 parts**. Round up because you cannot make half a part, and 3,737 is still just short.

#### Abstract: the invariant rule

With fixed cost $F$, quantity $Q$, material cost per part $M$, machine rate $r$ and per-part machine time $t$:

$$
\text{unit cost} = \frac{F}{Q} + M + r\,t
$$

- Quantity shrinks **only** $F/Q$.
- As $Q$ grows very large, unit cost approaches the **floor** $M + r\,t$.
- A mold accepts a large $F$ in order to buy a very small $t$.

### First-Principles Mechanism & Misconceptions

#### Why the time behaves so differently

In nozzle printing, the shape is created by the **path of one small point**. Twice as many clips means about twice as much path, so about twice as much time. Putting nine clips on the printer bed does not change this: one nozzle still has to trace all nine.

In molding, the shape is **stored in the steel**. You pay once to carve it, and every cycle copies it. All cavities cool side by side, so waiting time is shared.

#### Extra machines add capacity, not savings

**Capacity** is how much you can make in a given time. Take an order of 10,000 clips at 30 minutes each, which is 5,000 printer-hours.

| Printers | Calendar time, running nonstop | Printer-hours paid for | Machine cost per clip |
| --- | --- | --- | --- |
| 1 | about 208 days | 5,000 | $1.50 |
| 20 | about 10.4 days | 5,000 | $1.50 |

Twenty printers divide the **waiting**, not the **work**. The same 10,000 clips on the four-cavity mold take about 21 machine-hours.

#### Misconception 1: "3D printing scales like injection molding"

> [!question] Predict  
> A manager says: "Our clips cost $1.80 each at 100. If we buy 50 printers and order 100,000, economies of scale will get them under $0.50." Is this right?

> [!check]- Answer & Why  
> **Refute:** No. The floor is $0.10 + 1.50 = \$1.60$. At 100,000 clips the cost is about $1.60, however many printers share the job.
>
> **Repair:** "Making more" and "making each one more cheaply" are different things. Volume dilutes fixed cost, and printing has very little fixed cost to dilute. To lower the floor you must change $M$, $r$ or $t$, for example with a faster printer or cheaper material.

#### Misconception 2: "No tooling means cheapest at every volume"

> [!question] Predict  
> Printing avoids an $8,000 mold. At 50,000 clips, how much does that avoidance save or cost?

> [!check]- Answer & Why  
> **Refute:** Printing costs $20 + 1.60 \times 50{,}000 = \$80{,}020$. Molding costs $8{,}000 + 0.225 \times 50{,}000 = \$19{,}250$. Avoiding the mold **costs** $60,770.
>
> **Repair:** No tooling gives a low starting cost, not a low cost per part. It wins while the quantity is too small to earn back the mold.

#### Boundary conditions

- **Layer-at-once printers** (for example, resin printers that use light to harden a whole layer together) do share time among parts on the bed. Their per-part time falls as the bed fills, then stops falling once it is full.
- **Cavities are not free.** More cavities usually mean a dearer mold and may need a larger machine with a higher rate.
- **The rule assumes** a steady machine rate and one mold that lasts the whole order.
- **Real material prices differ.** Printer filament usually costs more per kilogram than molding pellets, which would widen the gap.

### Contrasting Cases

Add a cheaper **one-cavity** mold: $4,000, same 30 s cycle and $60 rate. Its per-part time is 30 s, so its variable cost is $0.10 + 0.50 = \$0.60$.

| Total order cost | Printing | 1-cavity mold | 4-cavity mold |
| --- | --- | --- | --- |
| **Case A:** 200 clips | **$340** | $4,120 | $8,045 |
| **Case B:** 5,000 clips | $8,020 | **$7,000** | $9,125 |
| **Case C:** 100,000 clips | $160,020 | $64,000 | **$30,500** |

Each route wins somewhere. A bigger tooling spend pays off only when enough parts follow it.

**Non-example of scaling:** a farm of 20 printers producing 5,000 clips. Output per day rises twentyfold, but the total stays about $8,020. A few extra setup charges would only raise it slightly. This is added capacity with no saving per part.

> [!question] Which mold?  
> With all three routes available, over what range of quantities is the one-cavity mold cheapest?

> [!check]- Answer & Why  
> **From 3,981 to 10,666 clips.**  
> Against printing: $(4{,}000 - 20)/(1.60 - 0.60) = 3{,}980$, where the two tie.  
> Against four cavities: $(8{,}000 - 4{,}000)/(0.60 - 0.225) \approx 10{,}667$.  
> So the earlier crossover of 5,804 answers only the two-way question. A new option can change the best choice.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without formulas, explain why printed unit cost barely falls with volume while molded unit cost falls sharply.

> [!check]- Answer & Why  
> Printing has a small fixed cost and a large cost that repeats on every part, because one nozzle must trace each part. There is little to dilute. Molding has a large fixed cost that spreads over more parts, leaving only material and a few seconds of machine time.

> [!question] 2. Discrimination  
> Which change lowers the **floor** $M + rt$?  
> (a) Buying 9 more printers  
> (b) Printing 4 clips per job on one single-nozzle printer  
> (c) Going from 4 to 8 cavities with the same cycle and machine rate  
> (d) Doubling the molded order

> [!check]- Answer & Why  
> **Only (c).** Per-part time halves from 7.5 s to 3.75 s.  
> (a) adds capacity only. (b) makes each job about four times longer, so time per clip is unchanged. (d) lowers $F/Q$, which brings unit cost closer to the floor without moving the floor.  
> In practice (c) also needs a dearer mold, so it raises $F$.

> [!question] 3. Novel transfer  
> A firm needs 3,000 appliance knobs.  
> Printing: $30 setup, $0.40 material, 1 hour per knob at $2 per hour.  
> Molding: $6,000 mold, $0.40 material, 40 s cycle, 2 cavities, $54 per hour.  
> Which route is cheaper? Would running 25 printers change your answer?

> [!check]- Answer & Why  
> Printed variable cost: $0.40 + 2.00 = \$2.40$.  
> Molded per-part time: $40/2 = 20$ s. Variable cost: $0.40 + \frac{20}{3600}\times 54 = \$0.70$.  
> Crossover: $(6{,}000 - 30)/(2.40 - 0.70) \approx 3{,}512$.  
> At 3,000, **print**: $7,230 against $8,100 for molding.  
> Running 25 printers cuts nonstop time from 125 days to 5 days, but the cost stays about the same. It changes how soon the knobs exist, not which route is cheaper. A likely repeat order would matter, because passing 3,512 total knobs on one mold changes the comparison.

> [!question] 4. Spiral link  
> (a) In *One Bracket, Three Routes*, is machining more like printing or molding in **how time is spent per part**?  
> (b) From *The Crossover Volume*: if the clip mold cost $16,000 instead of $8,000, what happens to the crossover?

> [!check]- Answer & Why  
> **(a)** More like printing: a cutting tool follows a path over each part, so machine time repeats for every part. A mold, including a casting mold, stores the shape and reuses it.  
> **(b)** $(16{,}000 - 20)/1.375 \approx 11{,}622$ clips. The saving per part is unchanged, so a premium about twice as large needs about twice as many parts to recover.

### Retention Anchors

**Primitives**

- Molding cycle: clamp → inject → cool → eject.
- Per-part time for a mold = cycle time ÷ cavities.
- Unit cost = $F/Q + M + rt$.

**Causal edges**

- One nozzle traces each part → machine time grows with quantity → high floor.
- Shape stored in mold → parts form in parallel → seconds per part → low floor.
- Larger quantity → smaller $F/Q$ → unit cost approaches the floor.
- More machines → more output per day → **same** machine-hours per part.

**Refuted misconceptions**

- ✗ "Printing scales like molding." → Printed cost levels off early.
- ✗ "No tooling is always cheapest." → It is cheapest only below the crossover.
- ✗ "A printer farm gives economies of scale." → By itself it gives capacity, not savings.

## The Costs the Quote Leaves Out

## The Costs the Quote Leaves Out

### Advance Organizer

**Where you are:** Chapter 4 is about choosing whether to carve, pour or stack a part.

- **Crossover volume:** a mold pays for itself once the quantity exceeds the tooling premium divided by the saving per part.
- **3D printing:** its machine time is paid again for every part, and adding printers adds capacity without making each part much cheaper.

**The problem solved here:** a supplier's quote prices *their process*. You are paying for *usable parts, of the right design, by a certain date*. This unit closes that gap with three ideas:

1. **Material utilization:** how much of what you buy ends up in the part.
2. **Secondary finishing operations:** the extra work needed before the part can be used.
3. **Lead time and design-change risk:** how long you wait, and what it costs if the design changes after you commit.

> [!question] Entry Prediction  
> You need 400 aluminium pump covers. A **casting** (metal poured into a mold) is quoted at $6,000 for the mold plus $5 per part. **Machining** (cutting each cover from a solid block) is quoted at $500 setup plus $22 per part.
>
> Which would you order? Name one cost, missing from these quotes, that could reverse your choice.

> [!check]- Answer & Why  
> On the quotes alone, casting wins:
>
> - Casting: $6000/400 + 5 = \$20.00$ per part
> - Machining: $500/400 + 22 = \$23.25$ per part
>
> After the missing costs are added below, **machining** wins. Wasted metal is *not* the reason, since it favors casting. Finishing work narrows casting's lead, and the risk of a design change reverses it.

---

### Concrete-to-Abstract Model

#### Concrete: two routes to the same cover

The finished cover weighs 0.5 kg.

- **Machining** starts with a 2.5 kg block. A cutting tool removes 2.0 kg as shavings, called *chips*.
- **Casting** uses 0.75 kg of metal. The rough part comes out with a stub where the metal flowed in, a face that is not flat enough to seal, and no threaded holes.

<!-- tapestry-visual:start id=ch04.it05.v1 -->
![Two routes to a pump cover. Machining turns a large block into the cover and leaves a large pile of chips. Casting starts near the final shape and leaves only a small amount of trimmed metal, but still needs holes and a flat face cut.](Attachments/ch04_it05_v1.jpg)
*Same finished cover, very different amounts of metal bought and thrown away.*
<!-- tapestry-visual:end id=ch04.it05.v1 -->

#### Representational: what feeds the true cost

```mermaid
flowchart TD
    Q["Quote: setup or tooling, plus price per part"] --> T["Full unit cost"]
    M["Metal or plastic bought, minus scrap resold"] --> T
    S["Finishing steps and their holders"] --> T
    R["Chance of design change x cost to change"] --> T
    T --> D{"Can this route deliver by the date?"}
    D -->|Yes| K["Compare and choose"]
    D -->|No| B["Price a stopgap for early parts, or drop the route"]
    B --> K
```

#### Abstract: the three ideas

**1. Material utilization.** Aerospace manufacturers call the ratio of bought to used material the **buy-to-fly ratio**: kilograms bought for each kilogram that actually flies.

$$
\text{buy-to-fly} = \frac{\text{mass bought}}{\text{finished mass}} \qquad \text{utilization} = \frac{\text{finished mass}}{\text{mass bought}}
$$

Machining the cover has a buy-to-fly of $2.5/0.5 = 5$ (20% utilization). Casting has $0.75/0.5 = 1.5$ (about 67%). Waste can often be resold as scrap, but for much less than you paid.

**2. Secondary finishing operations** are steps after the main shaping process: trimming stubs, drilling holes, cutting threads into them (*tapping*), flattening a sealing face, or shaving off ragged edges (*deburring*). Some need a **fixture**, a custom holder that clamps every part in the same position. A fixture is a fixed cost.

**3. Lead time** is the wait from order to first usable parts. **Design-change risk** is the money you stand to lose if the design changes after you have paid for something specific to it, such as a mold. To budget for it:

$$
\text{allowance} = \text{chance of change} \times \text{cost if it happens}
$$

This allowance is an average over many similar projects. On any one project you pay either nothing or the whole change cost.

#### The invariant

> Compare what it costs to get **N usable parts by the date**, not what it costs to run the process.

$$
\text{full unit cost} = \frac{\text{fixed costs} + \text{change allowance}}{N} + \text{process} + \text{net material} + \text{finishing}
$$

The last three terms are per part. Lead time is checked separately, because a cheap part that arrives too late may be no use at all.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: the pump cover, 400 units

All prices are illustrative. Aluminium costs $8/kg and chips or trimmings resell at $2/kg.

| Item | Casting | Machining |
| --- | --- | --- |
| Mold or setup | $6,000 | $500 |
| Process price per part | $5 | $22 |
| Metal bought per part | 0.75 kg | 2.5 kg |
| Finishing per part | $9 | $1 (deburr) |
| Finishing fixture | $900 | none |
| Cost of a design change | $6,000 (new mold) | $250 (new program) |
| Time to first parts | 8 weeks | 2 weeks |

The team judges the chance of a design change to be 40%.

**Step 1: find net material cost.** *Why:* you pay for everything bought and recover only the scrap value of what is removed.

- Casting: $0.75 \times 8 - 0.25 \times 2 = \$5.50$
- Machining: $2.5 \times 8 - 2.0 \times 2 = \$16.00$

**Step 2: add finishing.** *Why:* a cover that leaks or cannot be bolted on is not yet a part.

- Casting: $\$9 + 900/400 = \$11.25$ per part
- Machining: $1 per part, because holes and face are cut during the main machining

**Step 3: add the change allowance.** *Why:* a mold locks the design into hardware, while a machining program is cheap to edit.

- Casting: $0.4 \times 6000 = \$2{,}400$, or $6.00 per part
- Machining: $0.4 \times 250 = \$100$, or $0.25 per part

**Step 4: keep a running total.** *Why:* it shows which hidden cost actually changes the decision.

| Running unit cost | Casting | Machining | Leader |
| --- | --- | --- | --- |
| Quote only | $20.00 | $23.25 | Casting |
| + net material | $25.50 | $39.25 | Casting, by more |
| + finishing | $36.75 | $40.25 | Casting, barely |
| + change allowance | **$42.75** | **$40.50** | **Machining** |

Across 400 parts, machining saves $900 on average.

**Step 5: check the calendar.** If first parts are due in 5 weeks, casting alone cannot meet the date. Both checks point to machining.

**Step 6: test the guess.** *Why:* "40%" is a judgment, not a measurement. Without any change risk, casting is ahead by $3.50 per part, or $1,400. Each unit of probability adds $6000 - 250 = 5750$ dollars of extra risk to casting. So the two tie when:

$$
p = \frac{1400}{5750} \approx 24\%
$$

You do not need to know that the chance is exactly 40%. You need to judge whether it is above or below about 24%.

#### Your turn: the faded step

> [!question] Finish the comparison  
> You need 500 plastic enclosures, each weighing 80 g. Compare 3D printing with **injection molding** (melted plastic forced into a reusable mold). Each route buys 100 g per part, and the waste has no resale value.
>
| Item | 3D print | Injection mold |
| --- | --- | --- |
| Setup or mold | $100 | $6,500 |
| Process price per part | $11 | $1 |
| Material price | $60/kg | $3/kg |
| Finishing per part | $3 (remove supports, the temporary props printed under overhangs) | $0.20 (trim the feed stub) |
| Cost of a design change | $100 | $2,000 |
| Time to first parts | 1 week | 6 weeks |
>
> The chance of a change is 30%. The quotes alone give $11.20 for printing and $14.00 for molding.
>
> **(a)** Find both full unit costs and the quantity at which molding becomes cheaper.  
> **(b)** If 40 units are due in 2 weeks, what would you do?

> [!check]- Answer & Why  
> **(a)** Per-part costs:
>
> - Printing: $11 + (0.1 \times 60) + 3 = \$20.00$
> - Molding: $1 + (0.1 \times 3) + 0.20 = \$1.50$
>
> Fixed cost plus change allowance:
>
> - Printing: $100 + 30 = \$130$
> - Molding: $6500 + 600 = \$7{,}100$
>
> Full unit cost at 500:
>
> - Printing: $130/500 + 20 = \$20.26$
> - Molding: $7100/500 + 1.50 = \$15.70$
>
> Crossover: $(7100 - 130)/(20 - 1.50) \approx 376.8$, so molding is cheaper from **377 units**. The quotes alone put it at 640.
>
> **Why it flipped:** both routes waste the same *fraction* of material, but printing material costs far more per kilogram, and supports must be removed from every printed part. Printing more units does not dilute either cost.
>
> **(b)** Print the first 40, then mold the other 460. This is a **bridge**:
>
> $$
> 130 + 40(20) + 7100 + 460(1.50) = \$8{,}720
> $$
>
> That is $17.44 per part. It costs more than molding everything ($7,850), which misses the date, and less than printing everything ($10,130).

#### Misconception repair

> **"The quoted process price is the whole cost of the part."**

It is tempting because a quote is precise, written down and comparable between suppliers. But it covers only what that supplier agreed to do. Material may be billed separately, finishing may go to another shop, and the price of changing your mind may appear only when you do.

The correction is **not** "tooling is riskier, so avoid molds." In the pump cover, hidden costs moved the choice away from the mold. In the enclosure, they moved it toward the mold. Price every line, then see which way it falls.

---

### Exit Check (Production & Transfer)

> [!question] The hinge bracket  
> You need 1,000 aluminium brackets, each weighing 0.3 kg. **100 are due in week 4** for a field trial that ends in week 6. **The other 900 are due in week 20.**
>
> Aluminium is $8/kg and scrap resells at $2/kg.
>
| Item | Casting | Machining |
| --- | --- | --- |
| Fixed cost | $8,000 (mold and fixture) | $500 |
| Process price per part | $4 | $17 |
| Metal bought per part | 0.4 kg | 1.2 kg |
| Finishing per part | $6 | $1 |
| Cost of a design change | $3,000 | $200 |
| Time to first parts | 10 weeks | 2 weeks |
>
> There is a 60% chance the trial forces a change to the hole positions. The trial brackets would not need remaking.
>
> 1. Give both buy-to-fly ratios.
> 2. Propose the cheapest plan that meets both dates. You may use both processes.
> 3. Explain why *when* you order the mold changes its cost.

> [!check]- Answer & Why  
> **1.** Casting: $0.4/0.3 \approx 1.33$. Machining: $1.2/0.3 = 4$.
>
> **2.** Per-part costs:
>
> - Casting: $4 + (3.20 - 0.20) + 6 = \$13.00$
> - Machining: $17 + (9.60 - 1.80) + 1 = \$25.80$
>
| Plan | Total cost | Meets dates? |
| --- | --- | --- |
| Cast all, ordered now | $22,800 | No, misses week 4 |
| Machine all | $26,420 | Yes |
| Machine 100, order mold now, cast 900 | $24,580 | Yes |
| Machine 100, order mold in week 6, cast 900 | **$22,780** | Yes, parts start week 16 |
>
> Choose the last plan. For it: $500 + 100(25.80) + 8000 + 900(13) = \$22{,}780$.
>
> **3.** Ordering now means cutting the mold before the trial has answered the design question, so you carry $0.6 \times 3000 = \$1{,}800$ of expected rework. Ordering in week 6 means the mold is built to the tested design.
>
> Waiting has a price in time: spare time before week 20 falls from 10 weeks to 4. If mold makers often run more than 4 weeks late, paying the extra $1,800 to order early could be sensible.
>
> **The trap:** the quotes ($12.00 against $17.50) correctly hint that casting suits most of the run, but say nothing about the week-4 date or the trial.

---

### Retention Anchors

**Core primitives**

- **Buy-to-fly** = mass bought ÷ finished mass. Lower means less waste.
- **Net material cost** = money paid for stock − money recovered from scrap.
- **Finishing** = every step between "shaped" and "usable," including its fixtures.
- **Change allowance** = chance of change × cost of change.
- **Lead time** = can this route deliver when needed?

**Causal edges**

- More material removed → more stock bought → higher per-part cost that volume does not dilute.
- Design locked into tooling earlier → more that can still change → higher expected rework.
- Long lead time → possible stopgap process → a second set of fixed costs.
- Higher quantity → fixed costs and change allowance spread thinner.

**Boundary conditions**

- Scrap that is mixed or dirty may be worth little or nothing.
- A change allowance is an average. If you could not afford the bad outcome, weigh that case on its own.
- A guessed probability is safest when you also find the tie point.
- Hidden costs can favor either route, so never assume the direction.

## Chapter 4 Synthesis: Carve, Pour or Stack: Process–Volume Economics

**The chapter in one sentence:** first keep only the routes that can make an acceptable part on time, then find which one has the lowest **total** cost at **your** quantity.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    REQ["Requirements: shape, material, strength, delivery date"] -->|remove routes that fail| ROUTES["Acceptable routes"]

    ROUTES --> CARVE["Carve: machine from solid stock"]
    ROUTES --> POUR["Pour or mold: shape stored in tooling"]
    ROUTES --> STACK["Stack: build each part in layers"]

    CARVE -->|chips and cutting time| V["Per-part cost v"]
    CARVE -->|programming and fixtures| F["Fixed cost F"]
    POUR -->|mold paid up front| F
    POUR -->|short time per part, shared across cavities| V
    STACK -->|machine hours for every part| V

    HIDDEN["Buy-to-fly, scrap credit, finishing"] --> V
    EXTRA["Fixtures, tool replacement, change allowance"] --> F

    F --> TOTAL["Total cost C = F + v x n"]
    V --> TOTAL
    N["Quantity n"] --> TOTAL
    TOTAL --> UNIT["Unit cost U = F / n + v"]
    TOTAL -->|set two totals equal| CROSS["Crossover Q* = extra F / saving in v"]

    CROSS --> PICK["Choose the route"]
    LEAD["Lead time: can it arrive when needed?"] --> PICK
```

### Side-by-Side Discrimination Table

| Confusable pair (A vs B) | Think A when... | Think B when... | Failure mode if you mix them up |
| --- | --- | --- | --- |
| **Fixed cost** vs **per-part cost** | You do *not* pay it again for one more part | You *do* pay it again for one more part | Spreading a repeating cost over the quantity, so large orders look too cheap |
| **Total cost** vs **unit cost** | Comparing routes or finding a crossover | Asking what each part costs at a stated quantity | Quoting "per part" with no quantity attached |
| **Low fixed cost** route vs **low per-part cost** route | Quantity is below the crossover | Quantity is above the crossover | Buying a mold that never pays for itself, or printing thousands of identical parts |
| **Machining** vs **casting** | Few parts, or the design may still change | Many identical parts, enough to repay the mold | Ignoring chips on one side, or finishing on the other |
| **Molding** vs **additive** | Many copies of one shape | Few copies, or every part is different | Assuming printed parts get cheap at volume the way molded parts do |
| **More cavities** vs **more printers** | You want less press time per part | You want more printed parts per day | Treating extra capacity as a lower cost per part |
| **Buy-to-fly** vs **net material cost** | Judging how much stock is wasted | Counting the money: stock paid minus scrap recovered | Assuming scrap is refunded at the purchase price |
| **Change allowance** vs **actual change cost** | Comparing routes on average before you know | Asking whether you could survive the change happening | Treating an average as a worst case |
| **Cheapest** vs **acceptable** | Ranking routes that already pass | Deciding which routes may be ranked at all | Picking a low-cost part that is too weak or arrives too late |

### Interleaved Practice Set

Try each one on paper before opening the answer.

> [!question] Problem 1: Three routes, two order sizes  
> A bracket can be made three ways, and all three pass the strength test.
>
> - **Machining:** quoted at $500 total for 10 parts and $1,700 total for 50 parts.
> - **Casting:** $2,000 up front, then $6 per part.
> - **Printing:** $50 up front, then $40 per part.
>
> Which route is cheapest for 40 parts? For 200 parts? Over what quantity range does each route win?

> [!check]- Answer & Why  
> **Recover the machining costs from its quotes**
>
> - $v = (1700 - 500) / (50 - 10) = 30$ dollars per part
> - $F = 500 - 30 \times 10 = 200$ dollars
>
> **Totals**
>
| Route | 40 parts | 200 parts |
| --- | --- | --- |
| Printing | $1,650 | $8,050 |
| Machining | **$1,400** | $6,200 |
| Casting | $2,240 | **$3,200** |
>
> **Switch points**
>
> - Printing to machining: $(200 - 50) / (40 - 30) = 15$ parts
> - Machining to casting: $(2000 - 200) / (30 - 6) = 75$ parts
>
> So printing wins below 15, machining wins from 16 to 74, and casting wins from 76 up. At exactly 15 and 75, two routes tie.
>
> **Why:** no route beats another on *both* costs, so each one gets its own winning range.

> [!question] Problem 2: The printer farm proposal  
> You need 10,000 identical plastic clips.
>
> - **Molding:** $6,000 mold with 4 cavities, 40 s cycle, press rate $72 per hour, $0.50 material per clip.
> - **Printing:** no tooling, 2 machine-hours per clip, printer rate $3 per hour (this covers the cost of owning the printer), $1.00 material per clip.
>
> A colleague says, "Buy 20 printers. At that scale printing will beat the mold." Are they right? Where is the crossover?

> [!check]- Answer & Why  
> **Per-part costs**
>
> - Molding time per clip: $40 / 4 = 10$ s. The press costs $0.02 per second, so $v = 0.50 + 0.20 = 0.70$ dollars.
> - Printing: $v = 1.00 + 2 \times 3 = 7.00$ dollars.
>
> **Crossover:** $6000 / (7.00 - 0.70) \approx 952.4$, so molding strictly wins from **953 clips**.
>
> **At 10,000 clips**
>
> - Molding: $13,000, or $1.30 each
> - Printing: $70,000, or $7.00 each
>
> **The colleague is wrong.** Twenty printers split 20,000 machine-hours into 1,000 hours each (about 42 days nonstop). Each clip still uses 2 machine-hours. The farm adds **capacity**, but it does not lower $v$. The press needs only about 28 hours of running time.

> [!question] Problem 3: The quote is not the whole story  
> You need 200 aluminum brackets, each 0.5 kg finished. Stock or casting metal costs $8 per kg, and clean scrap sells for $1 per kg.
>
|  | Machining | Casting |
| --- | --- | --- |
| Buy-to-fly | 6 | 1.2 |
| Other cost per part, including finishing | $18.50 | $11.30 |
| Up-front cost | $400 | $3,600 mold + $600 finishing fixture |
| Cost of a design change | $200 | $2,000 |
>
> There is a 30% chance of one design change.
>
> **(a)** Which route has the lower expected total?  
> **(b)** You then learn that the mold takes 8 weeks, but 50 brackets are due in 2 weeks. Machining can meet every date. Does your choice change?

> [!check]- Answer & Why  
> **Per-part cost**
>
> - Machining buys 3 kg for $24 and recovers $2.50 from 2.5 kg of scrap. $v = 24 - 2.50 + 18.50 = 40$ dollars.
> - Casting buys 0.6 kg for $4.80 and recovers $0.10. $v = 4.80 - 0.10 + 11.30 = 16$ dollars.
>
> **(a) Expected totals at 200 parts**
>
> - Machining: $400 + 40 \times 200 + 0.3 \times 200 = 8{,}460$ dollars
> - Casting: $4{,}200 + 16 \times 200 + 0.3 \times 2{,}000 = 8{,}000$ dollars
>
> **Casting** is lower by $460. The tie point is a change probability of about **56%**.
>
> **(b) Yes, switch to all machining.** Casting now needs a stopgap:
>
> - Machine the first 50: $400 + 50 \times 40 = 2{,}400$ dollars
> - Cast the other 150: $4{,}200 + 150 \times 16 = 6{,}600$ dollars
>
> The combined $9,000 is already more than $8,400 for machining all 200, even before any change allowance. You would pay two sets of fixed costs, and only 150 parts would earn back the mold.

> [!question] Problem 4: "That mold is obviously worse"  
> Two molds make the same acceptable plastic cap, each at $2.00 per cap.
>
> - **Aluminum mold:** $3,000, lasts 5,000 caps.
> - **Steel mold:** $8,000, lasts 100,000 caps.
>
> Machining is also possible at $500 up front and $4.00 per cap. A teammate crosses out the steel mold: "Same cost per cap, higher price. It can never win." Check this at 4,000 caps and at 12,000 caps.

> [!check]- Answer & Why
>
| Route | 4,000 caps | 12,000 caps |
| --- | --- | --- |
| Machining | $16,500 | $48,500 |
| Aluminum mold | **$11,000** (1 mold) | $33,000 (3 molds) |
| Steel mold | $16,000 | **$32,000** (1 mold) |
>
> The teammate is right at 4,000 and **wrong at 12,000**.
>
> **Why:** discarding a beaten route is valid only when you compare the *real* fixed costs. At 12,000 caps the aluminum option costs $9,000 in tooling, not $3,000, because worn molds must be replaced.

### Novel Transfer Challenge

> [!question] The custom earpiece company  
> A company will sell 3,000 custom earpieces this year, each shaped to **one customer's ear**. It will also sell 3,000 **identical** charging cradles. All routes below give acceptable parts on time.
>
| Item | Printing | Molding |
| --- | --- | --- |
| Earpiece | $8 file preparation per design + $4 per piece | $60 mold per design + $1 per piece |
| Cradle | $9 per piece, no setup | $12,000 mold + $1 per piece |
>
> There is a 50% chance the cradle design changes before production. A change costs $4,000 in mold rework and nothing for printing.
>
> A manager says, "Both are 3,000 units, so use the same process for both." What do you recommend?

> [!check]- Answer & Why  
> **Earpieces: print them.**  
> The quantity that matters is the number of parts **sharing one mold**, which here is 1.
>
> - Printed: $8 + 4 = 12$ dollars each, or $36,000 in total
> - Molded: $60 + 1 = 61$ dollars each, or $183,000 in total
>
> A mold would need 18 copies of the same ear shape to strictly win, since $(60 - 8) / (4 - 1) \approx 17.3$.
>
> **Cradles: mold them.**
>
> - Crossover: $12{,}000 / (9 - 1) = 1{,}500$ parts, and you need 3,000
> - Printed: $27,000
> - Molded: $15,000, plus a change allowance of $0.5 \times 4{,}000 = 2{,}000$, for **$17,000**
>
> Even a *certain* change gives only $19,000, so the change risk cannot reverse this choice.
>
> **What to tell the manager:** equal annual volume does not mean equal economics. Ask **"How many parts share each fixed cost?"** The earpieces are 3,000 orders of one. The cradles are one order of 3,000.


# What Making Leaves Behind: Defects, Grain and Joints

## Freezing Metal: Why Castings Hide Voids

## Freezing Metal: Why Castings Hide Voids

### Advance Organizer

In *One Bracket, Three Routes* you chose how to make a part by comparing cost. This chapter asks what each route **leaves behind inside** the part, starting with casting: pouring liquid metal into a shaped cavity (the **mold**) and letting it freeze.

Consider this invented but realistic failure. A cast aluminum lever arm on a pump looks smooth and measures correctly. In service it carries a repeated load well below its design load. Months later it breaks through a thick block at one end.

On the broken face you find:

- a ragged, spongy-looking cavity buried in the thick block,
- stepwise crack-growth marks spreading outward from that cavity,
- a final region that snapped all at once.

You already know the last two signs: fatigue growth, then sudden fracture. This unit explains the first one.

**Words for this unit**

| Term | Plain meaning |
| --- | --- |
| **Section** | The local thickness of a part |
| **Boss** or **pad** | A locally thick block of metal, often there to hold a pin or shaft |
| **Void** | An empty space where metal should be |
| **Porosity** | Voids inside metal, often a cluster of small ones |
| **To feed** | To supply more liquid metal to a region while it freezes |

> [!question] Entry Prediction  
> A flat arm 10 mm thick ends in a pad 30 mm thick. Molten aluminum enters at the thin end and fills the mold completely. If a void forms, where is it most likely?  
> (a) In the thin arm (b) On the pad's outer skin (c) Deep in the pad (d) Nowhere, because the mold was full
>
> Commit to one answer and one reason.

> [!check]- Answer & Why  
> **(c), deep in the pad.** A full mold is full of *liquid*, and the metal needs less room once it is solid. The pad freezes last, after the thin arm has frozen and blocked the supply of extra liquid. Option (d) is the tempting one: "full when poured" is not the same as "full when frozen."

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Freezing metal takes up less room

In a liquid, atoms jostle in a loose arrangement. On freezing, most metals lock into crystals that pack the same atoms more closely. Same mass, smaller volume. This loss is **solidification shrinkage**. Water is the familiar opposite: it expands when it freezes.

| Metal | Approximate volume change on freezing |
| --- | --- |
| Aluminum | 6.6% shrinkage |
| Carbon steel | 2.5 to 3% shrinkage |
| Gray cast iron | From slight expansion to about 2.5% shrinkage |

These are handbook-style values reproduced from R. A. Flinn. Gray iron is unusual because carbon separates out as graphite, which takes up extra room. [scribd](https://www.scribd.com/doc/35730735/Cast-Defect)

#### Step 2: The outside freezes first

The mold pulls heat out through the surface, so a solid skin forms while the middle is still liquid. As the middle freezes, it needs more metal. If liquid can flow in from elsewhere, the shortfall is made up. If every route has frozen shut, a gap is left behind.

A region that stays liquid longer than its surroundings is a **hot spot**. Voids collect there: this is **porosity at hot spots**.

#### Step 3: Picture the two layouts

**Figure (svg_diagram): the same casting, without and with a riser** (schematic, not to scale)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 400" width="100%" role="img" aria-label="Without a riser the void forms in the thick pad. With a riser on the pad the void forms in the riser.">  
<title>Where the shrinkage void goes (svg_diagram)</title>  
<g font-family="sans-serif" font-size="14" fill="currentColor">  
<text x="20" y="22" font-weight="bold">A. Fed only from the thin end</text>  
<g fill="`#7f93a8`" fill-opacity="0.35" stroke="currentColor" stroke-width="1.5">  
<rect x="40" y="50" width="26" height="40" />  
<rect x="40" y="90" width="320" height="30" />  
<rect x="360" y="60" width="130" height="90" />  
</g>  
<path d="M405 100 L418 90 L428 98 L442 88 L449 103 L465 99 L452 112 L458 121 L437 115 L424 124 L421 110 Z" fill="`#d9534f`" stroke="currentColor" />  
<text x="80" y="142">thin arm freezes first, path closes</text>  
<text x="505" y="90">thick pad freezes last</text>  
<line x1="465" y1="108" x2="502" y2="118" stroke="currentColor" />  
<text x="505" y="123">void stays in part</text>  
<text x="20" y="190" font-weight="bold">B. Riser added on the pad</text>  
<g fill="`#7f93a8`" fill-opacity="0.35" stroke="currentColor" stroke-width="1.5">  
<rect x="368" y="200" width="114" height="80" />  
<rect x="392" y="280" width="66" height="12" />  
<rect x="360" y="292" width="130" height="90" />  
<rect x="40" y="322" width="320" height="30" />  
</g>  
<path d="M395 201 L455 201 L433 222 L425 245 L417 222 Z" fill="`#d9534f`" stroke="currentColor" />  
<line x1="425" y1="252" x2="425" y2="325" stroke="currentColor" stroke-width="2" />  
<path d="M418 318 L425 332 L432 318 Z" fill="currentColor" />  
<text x="505" y="222">void forms in riser</text>  
<text x="505" y="250">riser freezes last</text>  
<text x="505" y="342">pad stays fed</text>  
<text x="80" y="376">riser is cut off afterwards</text>  
</g>  
</svg>

A **riser** is an extra reservoir of liquid metal attached to the casting. It does not stop shrinkage. It moves the void into metal you will cut off and throw back into the melting pot.

#### Step 4: Put a number on "freezes last"

A lump stays molten longer when it holds a lot of heat (volume, $V$) and has little surface to lose it through (cooling area, $A$). The standard rule of thumb, **Chvorinov's rule**, is:

$$
t = B\left(\frac{V}{A}\right)^2
$$

Here $t$ is freezing time and $B$ is a constant set by the metal and mold. The ratio of volume to surface area is called the modulus. The exponent is usually taken as 2, though values from 1.5 to 2.0 are quoted. [journals.pan.pl](https://journals.pan.pl//Content/102021/PDF/afe-2017-0064.pdf)[scribd](https://www.scribd.com/doc/238775320/Prediction-of-Solidifiction)

For a wide plate of thickness $T$ cooled from both faces, $V/A \approx T/2$. This is square-law scaling: **double the thickness and freezing takes about four times as long**.

> **The invariant rule:** A shrinkage void forms where liquid remains after its supply path has frozen. For a sound part, freezing must advance **toward the feed**, and the feed must freeze last.

#### Worked example: sizing the problem and the fix

The arm is 10 mm thick. The pad is a 60 × 60 × 30 mm aluminum block.

**1. Find each modulus**, because this ranks the freezing order.

- Arm, treated as a wide plate: $10/2 = 5$ mm.
- Pad volume: $60 \times 60 \times 30 = 108{,}000$ mm³.
- Pad surface: $2(60 \times 60) + 4(60 \times 30) = 14{,}400$ mm².
- Pad modulus: $108{,}000 / 14{,}400 = 7.5$ mm.

**2. Compare times**, because the gap is what strands the pad. $(7.5/5)^2 = 2.25$. The pad needs more than twice as long as the arm.

**3. Estimate the shortfall**, because it shows whether this matters. $6.6\% \times 108 \text{ cm}^3 \approx 7.1$ cm³. That equals a cube about 1.9 cm on a side. Treat it as a rough upper figure for an unfed pad: some may appear as a surface dent, and the rest may spread as many small pores.

**4. Size a riser**, because it must freeze *after* the pad. For a cylinder with height equal to diameter $D$, $V/A = D/6$. So $D/6 > 7.5$ gives $D > 45$ mm. Choose $D = 60$ mm for margin: its modulus is 10 mm.

**5. Count the price.** This riser holds about 170 cm³, more than the 108 cm³ pad it protects. It lowers material utilization and adds a cutting operation.

This estimate is simplified. It counts every face as cooling, even where pieces join. The neck between riser and pad must also stay open long enough to pass liquid.

#### Faded example: your turn

> [!question] A bigger pad  
> The pad is now 80 × 80 × 40 mm on the same 10 mm arm.
>
> 1. What is its modulus?
> 2. How many times longer than the arm does it take to freeze?
> 3. What is the estimated shortfall?
> 4. Can you reuse the 60 mm riser?

> [!check]- Answer & Why
>
> 1. $V = 256{,}000$ mm³ and $A = 25{,}600$ mm², so $V/A = 10$ mm.
> 2. $(10/5)^2 = 4$ times.
> 3. $6.6\% \times 256 \approx 16.9$ cm³.
> 4. **No.** The 60 mm riser also has a modulus of 10 mm, so it freezes at about the same time as the pad, with no margin. It could stop feeding while the pad is still liquid. A 75 mm riser (modulus 12.5 mm) restores the order.
>
> The key idea: a riser is judged **relative to what it feeds**, not by looking big.

### First-Principles Mechanism & Misconceptions

#### Why a hidden void can start a fatigue crack

A pore does harm in three ways:

1. **Less metal carries the load.** Smaller cross-sectional area means higher average stress.
2. **Force crowds around it.** Even a smooth spherical cavity deep in a large body raises peak stress to about twice the average. Shrinkage cavities are usually ragged, because liquid runs out between tree-like crystals as they grow. Their sharp corners act as notches.
3. **Cyclic loading exploits that peak.** A crack starts early at the pore, then grows step by step. The part's S–N curve (stress level versus cycles survived) sits lower.

A study of one cast aluminum alloy found that large pores at or near the surface started the cracks in all its fatigue specimens, with life related to the size of the starting pore. [link.springer.com](https://link.springer.com/article/10.1007/s11661-003-0153-6)

Position matters too. In tests on a similar alloy, a surface shrinkage pore was more harmful than an earlier buried pore of the same size. That comparison rests on very few specimens, so take the direction, not an exact factor. This creates a trap: **machining can cut into a buried pore and bring it to the surface.** [arxiv](https://arxiv.org/pdf/1406.1204)

A stronger alloy is not automatically a cure. If its higher strength comes with lower fracture toughness, its critical crack size is smaller, so a crack from the same pore reaches sudden failure sooner.

#### The whole causal chain

```mermaid
flowchart TD
    A["Thick region: high volume per cooling area"] --> B["It freezes last"]
    C["Thinner metal on the supply path"] --> D["Path freezes shut first"]
    B --> E["Trapped liquid shrinks with no resupply"]
    D --> E
    E --> F["Void under a sound skin"]
    F --> G["Stress concentration"]
    G --> H["Cyclic load starts a crack"]
    H --> I["Stepwise growth, then sudden fracture"]
    J["Riser or thinner pad"] -. breaks the chain .-> E
```

#### Two ways to move the void

- **Change the feed.** Put a riser on the hot spot, or feed the metal in at the thick end.
- **Change the geometry.** Make sections more even, for example by hollowing the pad with a **core** (an insert in the mold that leaves a cavity). Or taper the part so thickness grows steadily toward the riser.

Watch the junctions. Where walls or stiffening ribs meet, they make a locally fat lump, even if every wall is thin.

#### Where the simple rule stops

- A long, even plate can still get porosity along its middle if the far end is too distant from the riser for liquid to get through.
- Some alloys freeze over a wide temperature range and turn mushy throughout. Risers work poorly for them because freezing cannot be steered in one direction, and fine scattered pores result. [wikipedia](https://www.wikipedia.com/wiki/Hot_top)
- Trapped gas also makes pores. A riser is a cure for shortage of metal, not for gas.

#### Misconception: "It looks sound outside, so it is sound inside"

> [!question] Predict, then test the claim  
> An inspector reports: smooth skin, no visible holes, correct dimensions. What has this established about the center of the thick pad?

> [!check]- Answer & Why  
> **Refute:** Almost nothing. The skin freezes first, while there is still plenty of liquid around, so it can look perfect on a part whose center is later starved. The visual check examines the region *least* likely to hold the buried void.
>
> **Repair:** Argue soundness from the inside. Find the hot spots, check that each has an open path to a feed that freezes later, and confirm by cutting open sample castings. A cut sample is evidence about the process, not proof that every later part is identical.

### Contrasting Cases

| Case | What freezes last? | Expected result | Why |
| --- | --- | --- | --- |
| Short, even 10 mm wall, fed at one end | The end near the feed | Low risk of a large void | No isolated thick lump |
| Thin arm with end pad, fed at thin end | The pad | Void in the pad | Supply path closes first |
| Same part, adequate riser on pad | The riser | Void in the riser | Feed outlasts the pad |
| Same part, pad hollowed to about 10 mm walls | No strong hot spot | Much lower risk, no large pad riser needed | Sections are evened out |
| **Non-example:** round, smooth bubbles in thin and thick areas alike | Not the controlling factor | Suggests trapped gas | Pattern does not follow freezing order |
| **Non-example:** gray iron with enough graphite expansion | The thick region | May need little or no feed | Expansion can offset shrinkage |

The last row is conditional. Shape and composition still matter, and some iron plate shapes cast without risers still develop shrinkage cavities. [jstage.jst.go.jp](https://www.jstage.jst.go.jp/article/matertrans/59/10/59_F-M2018833/_html/-char/en)

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why a mold that was completely filled can produce a casting with an internal void. Use three linked steps.

> [!check]- Answer & Why  
> (1) The metal needs less volume as a solid than as a liquid. (2) The surface and thin regions freeze first, cutting off the route for extra liquid. (3) The trapped liquid then freezes with too little metal to fill its space, leaving a void. If your answer lacked the **blocked supply path**, it is incomplete: shrinkage that is fed leaves no hole inside the part.

> [!question] 2. Discrimination  
> Casting P has a ragged cluster of cavities where three walls meet. Casting Q has round, smooth bubbles scattered through thin and thick regions. Which would you try to fix with a riser?

> [!check]- Answer & Why  
> **P.** Its location (a fat junction) and ragged shape point to shrinkage that was not fed. Q's shape and spread point to gas, so look at how gas enters or gets trapped. These signs are strong clues, not proof, and one casting can have both.

> [!question] 3. Novel transfer  
> A cast steel valve body has a thick rim, joined to a heavy central hub by a thin wall. There is a large riser on the hub, but voids appear in the rim. A colleague proposes doubling the riser's volume. Will it work?

> [!check]- Answer & Why  
> **Very unlikely.** The thin wall freezes before the rim does, so a larger reservoir on the hub still cannot reach it. A bigger riser adds supply, not a path. Put a separate riser on the rim, or reshape so that thickness increases steadily from rim to riser. Steel shrinks less than aluminum, but less is not zero.

> [!question] 4. Spiral link: notches and fatigue  
> A hole is machined through a cast boss to hold a pin. The part passes a single static proof load (one steady test load), then cracks from inside the hole after months of repeated loading. Give a plausible chain of causes and one piece of evidence that would test it.

> [!check]- Answer & Why  
> **Chain:** The boss was a hot spot and held porosity. Drilling exposed a ragged pore on the hole surface. The hole already crowds force, and the pore adds a sharper notch inside that crowded region. Each load cycle grew a crack until the remaining area failed suddenly.
>
> **Test:** Examine the fracture origin. Crack-growth marks that converge on a cavity with a rough, tree-like inner surface support this. Marks that start at a sharp machined edge, with no cavity, would point elsewhere.
>
> **Why the proof load missed it:** One load below the breaking point does not reproduce crack growth over many cycles. The *Comet* lesson applies: passing a strength test says little about fatigue life.

### Retention Anchors

**Primitives**

- **Solidification shrinkage:** most metals need less room as solids.
- **Hot spot porosity:** the last liquid, cut off from supply, leaves voids.
- **Riser:** a sacrificial reservoir that freezes after what it feeds.
- **Modulus:** $V/A$; a higher value means later freezing.

**Causal edges**

- Thicker section → later freezing (roughly with thickness squared for wide plates).
- Frozen supply path → unfed hot spot → porosity.
- Porosity → stress concentration → earlier fatigue crack.
- Better feed or evener geometry → void moves out or shrinks.

**Refuted**

- "A full mold gives a full casting."
- "A good-looking surface means a sound interior."
- "A bigger riser always fixes it."

**Sources** (web excerpts and abstracts, not full papers)

- [Volume-change table after Flinn](https://www.scribd.com/doc/35730735/Cast-Defect), a secondary reproduction
- [Yi et al., porosity and fatigue scatter in A356 aluminum](https://link.springer.com/article/10.1007/s11661-003-0153-6)
- [Fatigue behavior of A356-T6 aluminum](https://arxiv.org/pdf/1406.1204)
- [Modulus method for riser design](https://journals.pan.pl//Content/102021/PDF/afe-2017-0064.pdf)
- [Shrinkage cavities in heavy-section cast iron](https://www.jstage.jst.go.jp/article/matertrans/59/10/59_F-M2018833/_html/-char/en)

## Squeezed or Cut: Forging, Machining and Surface History

## Squeezed or Cut: Forging, Machining and Surface History

### Advance Organizer

You already know two things. Alloying, cold working and quench and temper **tune a metal**, usually trading some ductility or toughness for strength. And as with the Comet, **repeated loads** well below yield can start a crack that grows step by step until the part suddenly breaks.

This unit adds a third idea: **the part remembers how it was made.** Two parts can match in shape and alloy, yet one lasts far longer under repeated load. You will judge which one, using three clues:

1. **Grain flow:** which way the metal's internal streaks run.
2. **Surface finish:** what marks the tools left.
3. **Locked-in stress:** whether the surface is already being pulled or squeezed before any load arrives.

The next unit asks a similar "what did making leave behind?" question about printed parts.

> [!question] Entry Prediction  
> Two L-shaped brackets have the same shape, the same steel and the same hardness.
>
> - **A** is cut from a thick rolled plate. Coarse tool marks run across its inside corner.
> - **B** is hammered to shape while hot. Its inside corner is then finished and pressed smooth with a hard roller.
>
> Each is pulled open and released, again and again. Do they last about equally long, does A win, or does B win? Name your reason before opening the answer.

> [!check]- Answer & Why  
> **B is very likely to last much longer.** Its internal streaks bend around the corner, it has no sharp grooves for a crack to start in, and rolling leaves the corner surface squeezed. Shape and alloy set the *starting point*. The making history decides how easily a crack can begin at that corner.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: two ways to make a corner

Steel usually arrives as **bar stock** or **plate**: long, simple shapes already squeezed between heavy rollers. Metal also contains **inclusions**, tiny non-metallic specks trapped during metal making. Rolling stretches these specks, and the metal around them, into long streaks.

Those streaks are the **grain flow**. You can see them by slicing a part, polishing the slice and attacking it lightly with acid. They behave a little like the grain in wood.

**Forging** means shaping solid metal by squeezing or hammering it, usually hot, often between shaped steel blocks called **dies**. The metal flows, and its streaks flow with it. In hot forging, fresh crystal grains may form, but the strung-out specks stay stretched along the flow.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 320" width="100%" role="img">  
<title>(svg_diagram) Grain flow at an inside corner: cut from bar versus forged</title>  
<text x="155" y="22" text-anchor="middle" font-size="15" fill="currentColor">A: cut from rolled stock</text>  
<text x="485" y="22" text-anchor="middle" font-size="15" fill="currentColor">B: forged</text>  
<path d="M30,40 L100,40 L100,170 Q100,190 120,190 L280,190 L280,260 L30,260 Z" fill="none" stroke="currentColor" stroke-width="2.5" />  
<g stroke="currentColor" stroke-width="1" opacity="0.6" fill="none">  
<path d="M30,60 H100 M30,85 H100 M30,110 H100 M30,135 H100 M30,160 H100 M30,183 H103 M30,207 H280 M30,228 H280 M30,247 H280" />  
</g>  
<path d="M360,40 L430,40 L430,170 Q430,190 450,190 L610,190 L610,260 L360,260 Z" fill="none" stroke="currentColor" stroke-width="2.5" />  
<g stroke="currentColor" stroke-width="1" opacity="0.6" fill="none">  
<path d="M375,40 L375,232 Q375,245 388,245 L610,245" />  
<path d="M390,40 L390,215 Q390,230 405,230 L610,230" />  
<path d="M405,40 L405,195 Q405,215 425,215 L610,215" />  
<path d="M418,40 L418,180 Q418,202 445,202 L610,202" />  
</g>  
<circle cx="105" cy="185" r="22" fill="none" stroke="`#d9480f`" stroke-width="2" stroke-dasharray="4 3" />  
<circle cx="435" cy="185" r="22" fill="none" stroke="`#d9480f`" stroke-width="2" stroke-dasharray="4 3" />  
<text x="155" y="285" text-anchor="middle" font-size="13" fill="currentColor">streaks are cut and exit at the surface</text>  
<text x="485" y="285" text-anchor="middle" font-size="13" fill="currentColor">streaks turn with the corner</text>  
<text x="320" y="310" text-anchor="middle" font-size="12" fill="currentColor">(svg_diagram) Circled: the inside corner, where force flow crowds</text>  
</svg>

#### Representational: the three clues side by side

| Clue | Friendly to long life | Hostile to long life |
| --- | --- | --- |
| Grain flow | Runs along the pull, follows the surface | Runs across the pull, or is cut at a stressed corner |
| Surface finish | Smooth, or marks running along the pull | Deep grooves across the pull, rough crust |
| Locked-in surface stress | Squeeze (compression) | Pull (tension) |

**Surface finish** is the small-scale roughness and marking of the skin. Each groove is a tiny notch, so it crowds force at its bottom. A drawing may state roughness as **Ra**: the average height of the bumps and dips from their mid-line, in micrometres (thousandths of a millimetre). Smaller means smoother.

#### Abstract: the invariant rule

> **A fatigue crack starts most readily where the surface is pulled hard, has a notch to start in, and has weak paths lined up across the pull. Making history controls all three.**

```mermaid
flowchart TD
    P["Making process"] --> F["Grain flow direction"]
    P --> S["Surface finish"]
    P --> R["Locked-in stress"]
    F -->|"cut or across the pull"| E["Easier crack start and growth"]
    F -->|"follows the surface"| D["Harder crack start and growth"]
    S -->|"deep grooves across pull"| E
    S -->|"smooth"| D
    R -->|"tension adds to the pull"| E
    R -->|"compression offsets the pull"| D
    E --> L1["Shorter fatigue life"]
    D --> L2["Longer fatigue life"]
```

### First-Principles Mechanism & Misconceptions

#### Why grain direction matters

A stretched inclusion is bonded weakly to the metal around it. Pull **along** its length and the load sees only its small end. Pull **across** it and the load sees its long side, which acts more like a ready-made flat flaw.

So forging helps by putting streaks where they cross the likely crack path instead of lining it. This is the direction-dependent strength (anisotropy) you already know, now placed on purpose. The benefit shrinks in very clean steel, which has fewer specks.

#### Why finish matters, and more so for strong steel

The **endurance limit** of a polished steel test bar is the stress swing it survives practically indefinitely. A real surface keeps only a fraction of it. These rounded design multipliers follow standard machine-design handbook data for steel:

| Surface | Strength 400 MPa | Strength 1400 MPa | Typical condition |
| --- | --- | --- | --- |
| Ground | ≈ 0.90 | ≈ 0.85 | Fine, shallow scratches |
| Machined | ≈ 0.85 | ≈ 0.65 | Visible tool grooves |
| As-forged | ≈ 0.65 | ≈ 0.20 | Rough, scaly crust |

"As-forged" means left exactly as it came from the die. It carries **scale** (a flaky oxide crust), and the furnace may have robbed carbon from the outer skin, leaving it softer.

Stronger steel loses a bigger share because it has less ability to yield and blunt a sharp groove.

#### Worked Example 1: does stronger steel rescue a rough surface?

A part must be left as-forged. Compare 400 MPa and 1400 MPa steel.

**Step 1: estimate the polished endurance limit.** For steels up to about 1400 MPa, a common rule is half the tensile strength.  
*Why:* it gives each steel its best-case starting point.

$$
400 \times 0.5 = 200 \text{ MPa} \qquad 1400 \times 0.5 = 700 \text{ MPa}
$$

**Step 2: apply the surface multiplier.**  
*Why:* cracks start at the real skin, not at a laboratory polish.

$$
200 \times 0.65 = 130 \text{ MPa} \qquad 700 \times 0.20 = 140 \text{ MPa}
$$

**Step 3: compare.** The steel is 3.5 times stronger in a single pull, but only about 8% better in this estimate of fatigue. Had the strong steel been machined, it would reach $700 \times 0.65 = 455$ MPa.  
*Lesson:* here the surface matters far more than the upgrade alone. The stronger steel is also likely to be less tough, so it may tolerate a smaller crack before snapping.

#### Why locked-in stress exists

**Residual stress** is stress that stays inside a part with no outside load on it. It appears when one region is permanently stretched more than its neighbour. The two no longer fit each other naturally, but they are still joined, so they push and pull on each other.

**Shot peening** is the classic example. Small hard balls are blasted at the surface. Each dent tries to spread the skin sideways. The thick metal underneath did not stretch and holds the skin back, so the skin ends up **squeezed**.

<!-- tapestry-visual:start id=ch05.it02.v1 -->
![Cross-section of a plate struck by steel balls, with dimples on top, a thin squeezed surface layer and unchanged metal underneath.](Attachments/ch05_it02_v1.jpg)
*The skin wants to be longer than the core allows, so it stays squeezed.*
<!-- tapestry-visual:end id=ch05.it02.v1 -->

The forces must balance inside the part. A squeezed skin therefore means a mild pull somewhere deeper.

| Depth in a peened part | Locked-in stress |
| --- | --- |
| Skin, typically a few tenths of a millimetre | Strong squeeze |
| Deeper metal | Mild pull that balances it |

Rolling a fillet (a rounded inside corner) with a hard roller does a similar job. Harsh machining or overheated grinding can do the **opposite** and leave the skin in tension.

#### Worked Example 2: adding locked-in stress to load stress

Count pull as positive and squeeze as negative. At the surface:

$$
\sigma_{\text{surface}} = \sigma_{\text{load}} + \sigma_{\text{residual}}
$$

A fillet sees a load stress that cycles from 0 to +400 MPa.

| Part | Residual | Surface at no load | Surface at full load | Swing size |
| --- | --- | --- | --- | --- |
| Harsh ground | +200 | +200 | +600 | 400 |
| Peened | −500 | −500 | −100 | 400 |

**Why it matters:** the size of the swing is identical. Residual stress shifts the whole swing up or down. A crack needs pulling to open. The peened surface is never pulled, while the ground surface is pulled all the time and much harder.

#### Boundary conditions

- Residual squeeze can **fade** if a big overload yields the surface, or if high temperature lets the metal creep.
- It is **skin-deep**. Cutting the skin away, or a flaw or corrosion pit reaching below it, removes the protection.
- Forging is not automatically good. A poorly designed forging can fold its own skin inward, leaving a crack-like seam.

#### Misconception: "Same shape and alloy means same fatigue life"

> [!question] Predict  
> Two springs share shape, alloy and hardness. Both pass the same single-pull strength test. A buyer says they are interchangeable. What could still differ?

> [!check]- Answer & Why  
> **Refute:** a single pull in a ductile metal ends with widespread yielding, which largely evens out small grooves and locked-in stress. Fatigue happens at low stress, where those local features are *not* smoothed away and decide where and when a crack starts.
>
> **Repair:** "Same shape and alloy" fixes the design load path. Fatigue life also needs grain direction, surface finish and residual stress. Ask for the process history, or for fatigue test data on parts made that way.

#### Faded Example

Two identical axles bend once in each direction every turn, so the surface pull runs **along** the axle. The fillet load stress swings from −300 to +300 MPa.

| Clue | Axle M | Axle N |
| --- | --- | --- |
| Grain flow | Cut from bar, streaks exit at the fillet | Forged, streaks follow the fillet |
| Finish | Grooves around the axle | Smooth |
| Residual stress | +100 MPa | −350 MPa |

Step 1 (grain) is done for you: N is favoured. Its streaks are not cut at the stressed corner.

> [!question] Complete steps 2 and 3, then give a verdict  
> Which finish is favoured, and why? What is the highest surface stress in each axle?

> [!check]- Answer & Why  
> **Step 2:** N is favoured. M's grooves run around the axle, which is **across** the lengthwise pull, so each groove crowds force at its bottom.
>
> **Step 3:** M peaks at $300 + 100 = +400$ MPa. N peaks at $300 - 350 = -50$ MPa, so its surface is never pulled.
>
> **Verdict:** N lasts longer, with high confidence, because all three clues agree. If the clues disagreed, you should not invent a ranking. Ask for fatigue test results.

### Contrasting Cases

| Case | What you see | Judgment | What it teaches |
| --- | --- | --- | --- |
| **1.** Crankshaft forged with rolled fillets, versus one cut from bar with turned fillets | Flow follows the bends and the fillet is squeezed, versus flow cut and grooves present | Forged and rolled is favoured | The clues can stack up |
| **2.** High-strength bracket left as-forged, versus the same shape machined all over | Good flow but scaly skin, versus cut flow but cleaner skin | Forged is **not** automatically better. The crust may dominate | Judge the actual surface, not the process name |
| **3.** Peened spring, versus smooth but harshly ground spring | Dimpled and squeezed, versus smooth and pulled | Peened is favoured in typical practice | Smoothest does not always win |
| **Non-example:** a ductile tie bar loaded once, steadily | No repeated load | Check load per area against yield | These fatigue clues are usually minor here |

The non-example has limits. A brittle material, a very cold part or a corrosive setting can make surface notches and locked-in tension dangerous even without cycling.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Explain in your own words why peening leaves the skin squeezed, and why that delays a fatigue crack.

> [!check]- Answer & Why  
> Dents try to stretch the skin sideways. The unstretched metal below holds it back, so the skin is left in compression. An applied pull must first cancel that squeeze before the surface is pulled at all, so cracks start and grow less readily.

> [!question] 2. Discrimination  
> Two axles under repeated bending have the same Ra. One has fine grooves running **around** it. The other has fine scratches running **along** it. Which do you favour, and why does Ra not settle it?

> [!check]- Answer & Why  
> Favour the lengthwise scratches. Bending pulls along the axle, so circular grooves lie across the pull and act as notches. Lengthwise scratches lie along it and crowd force much less. Ra records average height, not direction. If the axle were mainly **twisted**, the pull would run at an angle and this ranking would need to be rethought.

> [!question] 3. Novel transfer: the bent strip  
> A steel strip is bent until its top face is stretched past yield, then released. In service it will be bent repeatedly. Should the service load bend it the same way or the opposite way?

> [!check]- Answer & Why  
> **The same way.** The top was permanently stretched, so it is now "too long" for its neighbours and is left squeezed after release. The bottom is left in tension. Bending the same way in service puts the pull on the squeezed top. Bending the opposite way puts the pull on the bottom, where locked-in tension adds to it.

> [!question] 4. Spiral link: strength and crack stages  
> An as-forged arm breaks in fatigue. The fracture origin is at a scaly patch. A supplier proposes a harder, stronger steel with no other change. Judge the proposal.

> [!check]- Answer & Why  
> It is weak. The origin points to the surface as the place the crack began. Stronger steel is more notch-sensitive, so much of the gain can vanish under the same crust, and toughness will likely fall. A smaller critical crack then means an earlier sudden fracture. Better: remove the scale, smooth that area and put it in compression, for example by peening. Then confirm with fatigue tests.

> [!question] 5. Spiral link: process economics  
> A run needs 400 arms. Machining costs $2,000 setup plus $30 each. Forging costs $20,000 for dies and setup plus $12 each, including finishing. Which is cheaper, and what must you check before choosing it?

> [!check]- Answer & Why  
> Machined: $2000/400 + 30 = \$35$ per part. Forged: $20000/400 + 12 = \$62$ per part. The crossover is $(20000-2000)/(30-12) = 1000$ parts, so machining is cheaper at 400. But cheaper is acceptable only if it meets the required fatigue life. Check the cut grain at stressed corners, the finish and the residual stress. A smoothed, roller-pressed fillet on the machined arm may be enough, after adding its cost and testing it.

### Retention Anchors

**Primitives**

- **Forging:** shaping solid metal by squeezing, so grain flow bends with the shape.
- **Grain flow:** stretched streaks. A pull across them is usually worse than a pull along them.
- **Surface finish:** depth *and direction* of marks.
- **Residual stress:** locked-in pull or squeeze that adds to load stress.

**Causal edges**

- Machining through flow → streak ends exposed → easier crack start where stressed.
- Grooves across the pull → force crowding → shorter life, especially in strong steel.
- Surface stretched by peening or rolling → held back by the core → compression → longer life.
- Surface left in tension → higher peak pull → shorter life.

**Refuted**

- ~~Same shape and alloy means same fatigue life.~~
- ~~Stronger steel fixes a rough surface.~~
- ~~Forged always beats machined.~~
- ~~Smoothest always wins.~~

## Weak Between Layers: Printed Parts Under Load

## Weak Between Layers: Printed Parts Under Load

### Advance Organizer

This chapter asks what each manufacturing process **leaves behind** inside a part. Casting can leave hidden voids, because metal shrinks as it freezes. **Additive manufacturing** (3D printing) builds a part one thin layer at a time, so what it can leave behind is **boundaries between layers**, and sometimes gaps along them.

The problem this solves: two printed parts with the same shape and material can carry very different loads, depending on which way each was standing in the printer.

**Refreshers**

- **Polymers and composites:** a layered or fibrous material can be strong along its fibers and weak between its layers.
- **Fatigue:** repeated loading can grow a crack from a small flaw, step by step, until the part suddenly breaks.
- **Printing economics:** printing needs little or no tooling, but its machine time per part does not fall much as quantity rises.
- **Castings:** a part can look sound outside and still hide voids inside.

**Three words for this unit**

- **Build direction:** the direction in which layers stack up, usually vertical (called **Z**).
- **Interface:** the boundary where one layer meets the next.
- **As-built:** the part as it comes out of the printer, before any further treatment.

> [!question] Entry Prediction  
> Two flat plastic strips have identical dimensions. A filament printer (it lays down thin lines of melted plastic) makes strip P **lying flat** and strip Q **standing on end**. You pull each one along its length until it breaks.
>
> Which breaks at the lower force, and where does the crack run? Commit to an answer and a reason.

> [!check]- Answer & Why  
> **Q, the upright strip, usually breaks first**, with the crack running along a layer interface. In Q, your pull tries to separate one layer from the next. In P, the pull runs along continuous lines of plastic, so breaking it means tearing many of those lines. The material is the same. The direction of the load relative to the layers is what differs.

---

### Intuition to Formalism

#### Concrete: the same bar, printed two ways

A bar with a cross-section of 10 mm × 4 mm must hold a pull of 1,200 N. The strengths below are **illustrative**; real values depend on the material, machine and settings.

| Pull direction | Illustrative tensile strength |
| --- | --- |
| Along the layers | 45 MPa |
| Across the layers | 25 MPa |

**Worked example**

1. **Find the area carrying the load:** $10 \times 4 = 40 \text{ mm}^2$.
2. **Find the stress:** $1200 \div 40 = 30 \text{ MPa}$. Orientation does not change this, because force and area are the same.
3. **Compare with the strength in the loaded direction.**
   - Printed flat, the pull runs along layers: $30 < 45$, so it holds.
   - Printed upright, the pull runs across layers: $30 > 25$, so it breaks.
4. **Find each breaking force:** flat is $45 \times 40 = 1800 \text{ N}$, and upright is $25 \times 40 = 1000 \text{ N}$.

The step that matters is step 3. A single "strength of the material" would have hidden the failure.

#### Representational: why a flat gap cares about direction

Now add one flat, unbonded patch lying between two layers. Both pictures below show **the same part with the same flaw**.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 330" width="100%" role="img" aria-label="The same flat flaw pulled across layers and along layers">  
<title>Flat flaw and load direction (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="330" fill="`#ffffff`" />  
<g font-family="sans-serif" font-size="14" fill="`#111111`" text-anchor="middle">  
<text x="160" y="24" font-weight="bold">A: pull across layers</text>  
<text x="480" y="24" font-weight="bold">B: pull along layers</text>  
<text x="160" y="308">Force paths crowd at flaw ends</text>  
<text x="480" y="308">Force paths pass the flaw edge-on</text>  
<text x="320" y="326" font-size="12">Grey lines: layer interfaces. Red: unbonded patch. Blue: force paths. (svg_diagram)</text>  
</g>  
<g fill="`#f2f2f2`" stroke="`#333333`" stroke-width="1.5">  
<rect x="70" y="70" width="180" height="180" />  
<rect x="390" y="70" width="180" height="180" />  
</g>  
<g stroke="`#aaaaaa`" stroke-width="1">  
<path d="M70,100H250 M70,130H250 M70,160H250 M70,190H250 M70,220H250" />  
<path d="M390,100H570 M390,130H570 M390,160H570 M390,190H570 M390,220H570" />  
</g>  
<g fill="none" stroke="`#1f5fbf`" stroke-width="2">  
<path d="M125,70 C125,120 107,135 107,160 C107,185 125,200 125,250" />  
<path d="M145,70 C145,125 111,130 111,160 C111,190 145,195 145,250" />  
<path d="M175,70 C175,125 209,130 209,160 C209,190 175,195 175,250" />  
<path d="M195,70 C195,120 213,135 213,160 C213,185 195,200 195,250" />  
<path d="M390,115H570 M390,145H570 M390,175H570 M390,205H570" />  
</g>  
<g fill="`#b3261e`">  
<ellipse cx="160" cy="160" rx="45" ry="4" />  
<ellipse cx="480" cy="160" rx="45" ry="4" />  
</g>  
<g stroke="`#111111`" stroke-width="3" marker-end="url(#ah)">  
<line x1="160" y1="68" x2="160" y2="40" />  
<line x1="160" y1="252" x2="160" y2="282" />  
<line x1="388" y1="160" x2="358" y2="160" />  
<line x1="572" y1="160" x2="602" y2="160" />  
</g>  
</svg>

In A, the force has to detour around the whole width of the patch, so stress piles up at its ends, much as it does at a sharp notch. In B, the patch is edge-on and barely gets in the way.

#### Abstract: the invariant rule

> **Find the most stretched spot. Ask which way it is being stretched. If that stretch pulls layers apart, orientation is working against you.**

- **Build-direction anisotropy** means that properties such as strength, ductility and fatigue life differ between the build direction and the in-layer directions.
- The usual weak case is **tension across the layers**.
- Squeezing straight across the layers pushes interfaces together, so it is usually much less of a problem.

> [!question] Faded Example  
> A printed peg sticks out horizontally from a wall, with a weight hung at its tip. Its root meets the wall plate at a sharp corner.
>
> 1. When the tip sags, the **top** face near the root is stretched. (Given.)
> 2. That stretch points along the ______ of the peg.
> 3. To keep the stretch from pulling layers apart, the peg should be printed ______.
> 4. One change to the root that would also help is ______.

> [!check]- Answer & Why  
> 2. **Length** of the peg.  
> 3. **Lying down**, so the layers run along its length. If it were printed standing on its end, the stretch at the root would cross the interfaces.  
> 4. **Rounding the corner**, which reduces force-flow crowding. The small grooves between layers can also act as notches when they run across the direction of stretch.

---

### First-Principles Mechanism & Misconceptions

#### Why the interface is different

Each new layer lands on material that has **already cooled** to some degree.

- **Plastic:** long polymer chains must move across the boundary and tangle with chains on the other side. They can move freely only while hot enough, roughly above the glass transition for many printing plastics. If the interface cools quickly, few chains cross.
- **Metal:** in **powder bed printing**, a laser melts a thin spread of metal powder, one layer at a time. The small molten spot must reach down far enough to remelt the top of the layer below, and overlap the line beside it.

#### Lack-of-fusion flaws

When that remelting falls short, it leaves **lack-of-fusion flaws**: flat, irregular gaps between layers or neighboring lines, often holding unmelted powder.

Typical causes are too little laser power, moving the laser too fast, layers that are too thick, and lines spaced too far apart. All of these leave some material unmelted. Too *much* energy is not safe either, since it can trap round pores.

| Feature | Lack-of-fusion flaw | Round gas pore |
| --- | --- | --- |
| Shape | Flat, with sharp edges | Roughly spherical |
| Stress concentration | Often severe | Usually milder for the same width |
| Direction matters? | Strongly | Much less |

Metals have a second source of direction dependence. Crystal grains often grow as **long columns** along the build direction, as each layer continues the crystals beneath it. So even a part with no gaps may behave differently in different directions.

Under **repeated loading**, a sharp flaw acts as a ready-made crack. Much of the time normally spent starting a crack is skipped, especially for flaws at or near the surface.

#### Misconception 1: "A printed metal part matches a machined one in every direction"

> [!question] Predict  
> A supplier shows that a test **coupon** (a small sample made just for testing), printed lying flat, matched the pull strength of bar stock. Your printed bracket will be loaded thousands of times along its build direction. Is the coupon enough evidence?

> [!check]- Answer & Why  
> **No.** It tested the wrong direction (along layers) and the wrong kind of loading (one steady pull, not many cycles). A certificate can be truthful and complete for the test performed while saying little about how your bracket will fail.

**Refute:** flat flaws and column-shaped grains give a printed part a "preferred direction". Fatigue life and ductility can differ markedly even when one-pull strength looks similar.

**Repair:** ask for evidence in the **direction, loading type and surface condition** that the real part will see. A well-printed and properly post-processed part *can* approach or match conventional material, but that has to be shown. Machined parts can have some direction dependence too, inherited from the grain flow of the starting bar or forging.

#### Misconception 2: "The strongest condition is the toughest"

Some as-built titanium alloy parts are very strong but **less ductile** than the same parts after high-temperature treatment. Treatment may give up some yield strength and gain ductility and fatigue life. A higher strength number alone does not tell you the part is safer.

---

### What Post-processing Can and Cannot Fix

**Post-processing** means treatments applied after printing.

- **Stress-relief heating:** moderate heat that lets most locked-in stress relax.
- **Heat treatment:** heating and cooling on a chosen schedule to change the grain structure and properties.
- **Hot isostatic pressing (HIP):** heating the part inside a vessel filled with high-pressure gas. For a common titanium alloy, this is roughly 900–950 °C and 100 MPa (about 1,000 times everyday air pressure), for a few hours. The metal stays solid.

**Why HIP works, and where it stops**

- **Sealed void:** gas presses on the outside of the part, with little or nothing pushing back from inside the void. The hot, softened metal gives way, the void collapses, and its faces can bond.
- **Flaw open to the surface:** the gas gets **inside** it. Pressure on both sides balances, so nothing pushes it shut.

There are two cautions. A flaw coated in oxide (a skin formed by reaction with oxygen) may close without bonding fully. A pore with trapped gas may shrink without disappearing.

```mermaid
flowchart TD
    A[Weakness in a printed metal part] --> B{What is it?}
    B -->|Locked-in stress| C[Stress-relief heating]
    B -->|Void sealed inside| D[HIP can close it]
    B -->|Column-shaped grains| E[Heat treatment or HIP can reduce the effect]
    B -->|Rough skin or surface-open flaw| F{Can a tool reach and cut deep enough?}
    F -->|Yes| G[Machine it away]
    F -->|No| H[It remains: change design, orientation or print settings]
```

**Order matters.** Machining *before* HIP can cut into a buried void and open it to the gas, so HIP can no longer close it. A common sequence is therefore stress relief, then HIP, then final machining.

Plastic filament parts are not usually HIPed. Gentle reheating can improve some of them, but it risks warping. Reorienting the part is often the more dependable fix.

---

### Contrasting Cases

|  | Case 1: plastic snap clip | Case 2: metal engine bracket | Non-example: printed spacer |
| --- | --- | --- | --- |
| Loading | Bent repeatedly | Cycled in tension | Squeezed straight across layers |
| Orientation risk | Standing print puts stretch across layers | Flat flaws face the pull if it runs along Z | Interfaces are pressed together |
| Main response | Print so layers run along the bending arm | Orient, control settings, HIP, machine surfaces | Orientation is less critical |
| Lesson | Geometry and orientation can matter more than material choice | Post-processing helps but has limits | Anisotropy exists but may not govern failure |

The spacer is not isotropic (the same in every direction). Its weak direction is simply not being pulled apart. If the load changed to tension or sideways sliding between layers, you would need to judge it again.

**Spiral link to layered composites:** both can be weak between layers. In a fiber composite, the stiff fibers usually do not cross from one layer to the next. In a print, the problem is how completely one deposit joined the next.

---

### Exit Check

Answer without looking back.

> [!question] 1. Mechanism recall  
> Why can HIP close a void buried inside a part, but not a crack-like gap that opens onto the surface?

> [!check]- Answer & Why  
> Closing needs a **pressure difference**. Around a sealed void, high-pressure gas acts from outside with little pushing back inside, so the hot metal collapses inward. An open gap fills with the same gas, so the pressures balance.

> [!question] 2. Discrimination  
> Flaw X is a small round pore. Flaw Y is a wider, flat gap containing loose powder, lying between layers. Name the likely type of Y. For which load direction is Y most dangerous?

> [!check]- Answer & Why  
> Y is a **lack-of-fusion flaw**, indicated by its flat shape, position and unmelted powder. It is most dangerous under **tension along the build direction**, perpendicular to the flat gap, because force must detour around its full width. Repeated loading makes it worse.

> [!question] 3. Novel transfer  
> A shop printed a metal lifting hook standing upright. Its checklist reads: "material certified; flat-printed coupon passed one-pull test; stress relieved." The hook will be loaded many times a day. Identify at least three gaps.

> [!check]- Answer & Why
>
> - **Direction:** the coupon was flat, while the hook was upright, and parts of its curve will be stretched across layers.
> - **Loading:** one pull does not show fatigue life.
> - **Internal flaws:** stress relief does not close lack-of-fusion gaps.
> - **Surface:** the as-built roughness remains and can start cracks.
>
> Every box may be ticked honestly while the barrier that matters, evidence about *this* part under *this* loading, is missing. Do not put it into lifting service on this evidence.

> [!question] 4. Spiral link: cost  
> Printing a part costs $40 each with no tooling. The HIP and machining it needs add $25 each. Another process costs $3,000 in tooling plus $20 per part, all finishing included. At what quantity does the other process become cheaper? What would you have concluded if you had ignored post-processing?

> [!check]- Answer & Why  
> With post-processing: $65q = 3000 + 20q$, so $q = 3000 \div 45 \approx 66.7$. The other process is cheaper from **67 parts**.
>
> Ignoring post-processing: $q = 3000 \div (40 - 20) = 150$. You would have overstated printing's economic range by more than double. These per-part steps do not spread out the way a one-time tooling cost does. The strongest print orientation may also need more machine time, which would raise printing's cost further.

---

### Retention Anchors

**Primitives**

- **Build-direction anisotropy:** properties depend on direction relative to the layers.
- **Lack-of-fusion flaw:** a flat unbonded gap left by incomplete melting.
- **Post-processing:** each treatment removes only certain weaknesses.

**Causal edges**

- Incomplete joining → flat flaws → severe stress concentration when pulled across them.
- Flat flaw + repeated loading → early crack growth → sudden fracture.
- Sealed void + heat + outside gas pressure → void closes.
- Surface-open flaw → gas enters → HIP cannot close it.
- Added per-part finishing → lower crossover quantity.

**Refuted**

- ~~A printed metal part matches a machined one in every direction.~~ Show it for the relevant direction and loading.
- ~~HIP fixes every printing defect.~~ It does not close surface-open flaws or smooth a rough skin.
- ~~Stronger means tougher.~~ Check ductility and energy absorbed too.
- ~~A passed checklist means a safe part.~~ Ask what the test actually represented.

## Welds and Joints: The Zone Beside the Seam

## Welds and Joints: The Zone Beside the Seam

### Advance Organizer

This chapter asks what each making process leaves inside a part. Casting can leave pores, forging leaves grain flow, and machining leaves a surface history. This unit covers what **joining** leaves behind, and answers one practical question: *in a joined structure, where should you look for trouble first?*

Four ideas you already have will do most of the work:

- **Tuning a metal:** alloying, working and heat treatment set a metal's strength and toughness, so reheating can change them again.
- **Cold steel and welded hulls:** a crack in a welded ship could run from plate to plate without meeting a break.
- **Stress plus environment:** tension combined with a corrosive liquid or with hydrogen can crack a susceptible metal.
- **Squeezed or cut:** a part's surface condition and history affect where cracks begin.

> [!question] Entry Prediction  
> Take two identical bars of high-strength, heat-treated aluminium. Cut one in half and weld it back together **with no flaws at all**. Now pull both bars. Where does the welded bar first stretch permanently?
>
> (a) In the weld itself (b) In the plate just beside the weld (c) Far from the weld, at the same load as the uncut bar
>
> Commit to an answer and a reason.

> [!check]- Answer & Why  
> Usually **(b)**, and at a much lower load than the uncut bar. The metal beside the weld never melted, but it got hot enough to undo part of the strengthening heat treatment. A flawless weld still changes its neighbourhood.

### Intuition to Formalism

#### A small weld on a large platform

In March 1980 the *Alexander L. Kielland*, a floating accommodation platform in the North Sea, capsized. Of the 212 people aboard, 123 died.

The investigation traced the start to a small weld holding a fitting for an underwater listening device onto one of the steel braces. The fitting was minor, but the brace it sat on was vital. Cracks were already present around that weld when the platform was built. Waves loaded the brace again and again, a crack grew by fatigue, and the brace broke. The neighbouring braces were then overloaded, a supporting column tore away, and the platform overturned.

The lesson: **a weld changes the member it is attached to, even when the attached item carries almost no load.**

#### What a fusion weld is

A **fusion weld** joins two pieces by melting their edges, usually with added **filler** metal, and letting the shared pool freeze into one solid. The original metal is called the **parent metal**.

The band of parent metal that did **not** melt, but got hot enough for its internal structure to change, is the **heat-affected zone (HAZ)**.

<!-- tapestry-visual:start id=ch05.it04.v1 -->
![Cross-section of two plates joined by a V-shaped weld. A heat-affected band lies on both sides of the weld metal, unchanged parent plate lies beyond, and a small crack starts at the weld toe.](Attachments/ch05_it04_v1.webp)
*One joint, three zones: melted, heated but not melted, and unchanged. The crack starts at the toe.*
<!-- tapestry-visual:end id=ch05.it04.v1 -->

In the picture, the **weld toe** is the line where the weld's surface meets the plate surface. Read the joint from the middle outward:

| Zone | What happened to it | What it can leave behind |
| --- | --- | --- |
| Weld metal | Melted and refroze, like a tiny casting | Pores, shrinkage flaws, unfused gaps |
| Heat-affected zone | Heated strongly, not melted | Softening, hardening or coarse grains |
| Parent plate | Too cool to change structure | Original properties |

**The invariant rule:** judge a welded joint zone by zone and property by property. One strength number for the plate does not describe the joint.

### First-Principles Mechanism & Misconceptions

#### What the heat did depends on the metal

| Parent metal | Change beside the weld | Why | Likely trouble |
| --- | --- | --- | --- |
| Work-hardened or heat-treated aluminium | Softer and weaker | Heat undoes the earlier strengthening | Yields beside the seam |
| Steel with more carbon or alloying | Hard and brittle | The cold plate drains heat fast, so the hot band is quenched and not tempered | Cracking, especially with hydrogen |
| Low-carbon (mild) steel | Coarser grains near the weld, often a modest change | Grains grow while very hot | Some loss of toughness, worse in the cold |

Notice the steel case. The hardened band can be **stronger** than the parent plate and yet much **less tough**. Strength and toughness are different properties.

Hydrogen makes it worse. Moisture or grease can break down in the welding heat and put hydrogen into the metal. Combined with a hard zone and tension, it can cause cracks that appear hours or days **after** the weld looked finished. Warming the plate beforehand (**preheat**) slows cooling and gives hydrogen time to escape. Keeping consumables dry limits how much gets in.

#### Why the toe is the usual starting point

Three things meet at the weld toe.

1. **Shape.** The surface turns sharply, so force flow crowds there.
2. **Small flaws.** The toe can hold tiny cracks, trapped residue or **undercut**, a narrow groove melted into the plate.
3. **Residual tension.** The weld metal shrinks as it freezes and cools, but the cold plate around it holds it back. The joint is left stretched, with locked-in tension that can approach the yield strength.

```mermaid
flowchart LR
    H[Welding heat] --> Z[Changed structure in HAZ]
    H --> S[Shrinkage held back by cold plate]
    S --> R[Locked-in tension]
    G[Toe shape and tiny flaws] --> P[High local stress]
    R --> P
    C[Repeated service load] --> K[Crack grows]
    P --> K
    Z --> K
```

**Illustrative numbers.** A drawing shows 80 MPa of repeated load in a steel plate. Suppose the toe's stress concentration factor is 2 and the locked-in tension there is 150 MPa. The load alone peaks at $2 \times 80 = 160$ MPa at the toe, so the spot swings between

$$
150 \text{ MPa and } 150 + 160 = 310 \text{ MPa}
$$

The simple "80 MPa" calculation badly understates what that spot experiences.

#### Refuting the tempting idea

> [!question] Predict  
> A supplier says: "Our filler metal is stronger than your plate, so the welded joint is as tough as the plate everywhere." What is wrong with this?

> [!check]- Answer & Why  
> **Refute:** filler strength describes only the weld metal. It says nothing about the HAZ, the toe shape, hidden flaws or locked-in tension. It also offers strength as if it were toughness.
>
> **Repair:** ask what each zone can do for yielding, sudden fracture and fatigue. For welded details, fatigue life is governed mainly by joint shape and flaws. Buying a stronger steel often adds little to it.

**Boundary conditions.** A weld is not always the weak link. A sound weld in mild steel under a steady load can match the plate, so a pull test may break away from the joint. Heat treatment after welding can relieve locked-in tension and, in some alloys, recover much of the lost properties. Smoothing the toe reduces crowding. Each of these has to be chosen and carried out for the particular joint.

#### The mechanical alternative: bolts and rivets

A **bolt** clamps parts with a threaded fastener. A **rivet** is a pin passed through both parts, with its tail then formed into a second head. Neither melts the parent metal, so there is no HAZ and no welding tension. A crack reaching the edge of one plate has to start afresh in the next.

The price is holes. They remove area and crowd the force flow. Overlapping parts add weight and can trap water, which invites corrosion. Unlike metals can form a galvanic couple. Bolts can loosen if their tightening force (**preload**) is lost, and very strong bolts can suffer hydrogen embrittlement.

#### Worked example: three ways to carry a pull

A flat aluminium bar is 50 mm wide and 10 mm thick. Representative design yield values are 250 MPa for the parent metal and 125 MPa for its HAZ. Compare the load at which each option starts to yield.

**Step 1. Uncut bar.** Find the area, because load is stress times area: $50 \times 10 = 500$ mm².

$$
500 \times 250 = 125{,}000 \text{ N} = 125 \text{ kN}
$$

**Step 2. Welded bar.** The weakest zone across the full width limits the joint, so use the HAZ value:

$$
500 \times 125 = 62.5 \text{ kN}
$$

**Step 3. Bolted splice with one 12 mm hole across the width.** The material is unchanged, but the hole removes $12 \times 10 = 120$ mm²:

$$
(500 - 120) \times 250 = 95 \text{ kN}
$$

**Judgment.** For first yield of the bar, the bolted splice does better here. This calculation does not check the bolts or cover plates, and it says nothing about fatigue, where the hole also matters.

> [!question] Faded example  
> Using 8 mm plate of the same alloy, you must carry 90 kN without yielding. What width is needed (1) for the welded joint and (2) for the bolted splice with one 12 mm hole? Ignore any safety margin.

> [!check]- Answer & Why  
> (1) Area $= 90{,}000 / 125 = 720$ mm², so width $= 720/8 = 90$ mm. The HAZ sets the allowable stress.
>
> (2) Net area $= 90{,}000 / 250 = 360$ mm², so net width is 45 mm. Add the hole back: $45 + 12 = 57$ mm. The hole costs area, but the metal keeps its parent strength.

### Contrasting Cases

| Case | What changed | Weak spot | Sensible response |
| --- | --- | --- | --- |
| Welded heat-treated aluminium frame | HAZ softened | Beside the seam | Thicker section there, move the joint to a low-stress place, or heat-treat again |
| Repair weld on a higher-carbon steel shaft, no preheat | HAZ hardened | Cracks beside or under the weld, possibly delayed | Preheat, control hydrogen, temper afterwards |
| Welded steel hull in cold water | Continuous metal path, toughness falls with cold | A flaw at a joint or corner | Tough steel and weld, smooth details, crack-stopping features |
| **Non-example:** bolted splice | No melting, so no HAZ | Bolt holes, bolts, contact surfaces | Check net area, preload and corrosion |

The non-example is not automatically safer. It has a **different** list of weak spots.

### Exit Check

Answer without looking back.

> [!question] 1. Mechanism recall  
> Name three reasons a fatigue crack often starts at a weld toe.

> [!check]- Answer & Why  
> The shape change crowds the force flow, small flaws such as undercut give a crack a head start, and locked-in tension keeps the spot highly stressed. Repeated loading then grows the crack from there.

> [!question] 2. Discrimination  
> Joint A fails by yielding in a soft band beside an aluminium weld. Joint B cracks two days after welding, in a hard band beside a steel weld, with no service load. What differs?

> [!check]- Answer & Why  
> Both are HAZ problems, but in opposite directions. A lost strength because heat undid its strengthening. B became hard and brittle through fast cooling, and the delay points to hydrogen acting with locked-in tension. Confirming B would need examination of the fracture surface and the welding records.

> [!question] 3. Novel transfer  
> A team plans to weld a small cable clip onto the tension side of a crane girder, reasoning that "the clip carries nothing." The crane lifts many times a day. Judge the plan and propose an alternative.

> [!check]- Answer & Why  
> Reject it as proposed. The risk comes from what welding does to the **girder**: a HAZ, a new toe and locked-in tension on a repeatedly loaded tension surface, as on the *Kielland*. Prefer a clamp-on clip that needs no weld or hole, or move the attachment to a low-stress location approved by the responsible engineer. A drilled hole would also crowd stress.

> [!question] 4. Spiral link: stress plus environment  
> A welded carbon-steel tank holding hot caustic solution cracks beside its seams, although the stress from filling it is modest. Why there, and what might help?

> [!check]- Answer & Why  
> Stress corrosion cracking needs a susceptible metal, a specific environment and tension. Welding leaves locked-in tension beside the seams, so the total tension can be high even when the filling stress is low. Stress-relieving heat treatment after welding reduces it. Lower temperature or a more resistant material are other options.

### Retention Anchors

**Primitives**

- Fusion weld: parts joined by melting and refreezing.
- HAZ: unmelted parent metal whose structure changed.
- Toe: where the weld surface meets the plate.

**Causal edges**

- Heat → softening, hardening or grain growth, depending on the metal.
- Held-back shrinkage → locked-in tension.
- Toe shape + flaws + tension + repeated load → fatigue crack.
- No melting → no HAZ, but holes and contact surfaces bring their own risks.

**Refuted**

- "A weld is as tough as the parent metal everywhere." Check each zone.
- "Stronger means tougher." A hardened HAZ can be both strong and brittle.

**Next:** how to find these flaws before they find you.

## Finding Flaws Before They Find You

## Finding Flaws Before They Find You

### Advance Organizer

**Where you are:** This unit closes Chapter 5, on what making leaves behind. You have seen how manufacturing can plant flaws. Now you ask whether anyone can find them in time.

**What you bring:**

- **The critical crack:** a crack grows out of control when it reaches a *critical size*, set by the stress and the material's fracture toughness.
- **Castings:** metal shrinks as it freezes, which can leave hidden pores.
- **Printed parts:** poorly melted spots can leave flat gaps between layers.
- **Welds:** the edge of the weld bead (the *toe*) and the heated metal beside it are common places for cracks to start.

**The problem solved:** Someone says, "We will inspect it." You will be able to judge whether that inspection can find the dangerous flaw, and say what it would miss.

> [!question] Entry Prediction  
> A technician coats a steel hook with a bright dye that soaks into cracks, wipes the surface clean, then applies a white powder that draws trapped dye back out. No marks appear. Which statement would you sign?
>
> A. The hook has no cracks.  
> B. The hook has no cracks large enough to matter.  
> C. No crack open to the surface was found, and large ones of that kind are unlikely where the test was done properly.

> [!check]- Answer & Why  
> **C.** The dye can only enter a crack that opens onto the surface, so the test says nothing about buried flaws. It also misses some very small or tightly closed cracks. **A** claims far more than the test can show. **B** might be true, but you cannot know until you compare the smallest findable crack with the critical crack for this hook.

---

### Concrete-to-Abstract Model

#### A disk that passed

In 1989 a DC-10 airliner (United Flight 232) lost the large spinning fan disk in its tail engine. A fatigue crack had grown from a flaw in the metal at the surface of the central hole. The flaw was a "hard alpha" spot, a small brittle patch in the titanium. [faa](https://www.faa.gov/lessons_learned/transport_airplane/accidents/N1819U)[library.unt.edu](https://webarchive.library.unt.edu/eot2008/20090118102717/http:/ntsb.gov/Recs/letters/1990/A90_88_91.pdf)

The disk had been checked with a glowing version of the dye test only 760 load cycles earlier (roughly, 760 flights). The crack was then already about 13 mm long, and a properly performed inspection should have found it. [faa](https://www.faa.gov/lessons_learned/transport_airplane/accidents/N1819U)

So a suitable method, applied to a findable crack, still did not catch it. An inspection is a physical measurement carried out by people following a procedure, and it can fail.

#### Three ideas

**1. Non-destructive testing (NDT)** means examining a part for flaws without cutting or breaking it.

**2. Detection limit** ($a_{det}$) is the smallest flaw that a particular inspection finds *reliably*. It is not a sharp line: the chance of finding a flaw rises as the flaw gets bigger. Engineers might quote the size found at least 9 times in 10. The value depends on the method, material, surface, location, procedure and inspector.

**3. Margin between detectable and critical flaw** is the room between $a_{det}$ and the critical size $a_c$. A quick measure is the ratio $a_c / a_{det}$. A ratio of 1 or less means the part can break before the crack is reliably findable.

#### What each method senses, and what it misses

| Method | How it works | Good at | Misses |
| --- | --- | --- | --- |
| **Visual** | Eye, magnifier or camera | Large cracks, dents, corrosion | Fine tight cracks; anything under the surface or paint |
| **Dye penetrant** | Liquid seeps into openings and is drawn back out | Surface-open cracks in non-porous parts | Buried flaws; cracks closed or plugged by dirt, oil or smeared metal |
| **Magnetic particle** | Part is magnetized; iron powder gathers where the field leaks | Surface and just-below-surface cracks in magnetic steels | Aluminium, titanium, many stainless steels; deep flaws; cracks running along the magnetic field |
| **Eddy current** | A changing magnetic field drives small swirling electric currents; flaws disturb them | Fine surface cracks in metals, including around holes | Deep flaws; non-conductors such as most plastics; cracks lying along the current flow |
| **Ultrasonic** | A very high-pitched sound pulse is sent in; echoes are timed | Buried flaws and their depth, thick parts | Flaws edge-on to the beam; flaws just under the entry surface; signals confused by rough surfaces or coarse grains |
| **Radiography** | X-rays pass through onto a detector; gaps let more through | Pores and voids, as in castings | Thin, tight, flat flaws lying across the beam |

#### Direction matters

A flat flaw is like a sheet of paper: large from the front, almost nothing from the edge. Sound and X-rays prefer opposite views of it.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 330" role="img" aria-label="A flat flaw seen by ultrasound and X-rays from above (svg_diagram)">  
<rect x="0" y="0" width="640" height="330" fill="`#ffffff`" />  
<text x="320" y="22" text-anchor="middle" font-family="sans-serif" font-size="15" fill="`#111111`">Beam direction versus flaw direction (svg_diagram)</text>  
<text x="160" y="48" text-anchor="middle" font-family="sans-serif" font-size="13" fill="`#111111`">Flaw lying flat</text>  
<text x="480" y="48" text-anchor="middle" font-family="sans-serif" font-size="13" fill="`#111111`">Flaw standing upright</text>  
<rect x="40" y="90" width="240" height="130" fill="`#e5e7eb`" stroke="`#374151`" />  
<rect x="360" y="90" width="240" height="130" fill="`#e5e7eb`" stroke="`#374151`" />  
<ellipse cx="135" cy="155" rx="48" ry="5" fill="`#111111`" />  
<ellipse cx="450" cy="155" rx="6" ry="40" fill="`#111111`" />  
<line x1="110" y1="66" x2="110" y2="147" stroke="`#1d4ed8`" stroke-width="3" />  
<polygon points="104,139 116,139 110,150" fill="`#1d4ed8`" />  
<line x1="126" y1="147" x2="126" y2="70" stroke="`#1d4ed8`" stroke-width="3" stroke-dasharray="6 4" />  
<polygon points="120,78 132,78 126,66" fill="`#1d4ed8`" />  
<line x1="160" y1="66" x2="160" y2="234" stroke="`#c2410c`" stroke-width="3" />  
<polygon points="154,226 166,226 160,238" fill="`#c2410c`" />  
<line x1="446" y1="66" x2="446" y2="112" stroke="`#1d4ed8`" stroke-width="3" />  
<polygon points="440,104 452,104 446,115" fill="`#1d4ed8`" />  
<line x1="454" y1="66" x2="454" y2="234" stroke="`#c2410c`" stroke-width="3" />  
<polygon points="448,226 460,226 454,238" fill="`#c2410c`" />  
<line x1="40" y1="242" x2="280" y2="242" stroke="`#374151`" stroke-width="5" />  
<line x1="360" y1="242" x2="600" y2="242" stroke="`#374151`" stroke-width="5" />  
<line x1="448" y1="242" x2="460" y2="242" stroke="`#111111`" stroke-width="9" />  
<text x="160" y="266" text-anchor="middle" font-family="sans-serif" font-size="12" fill="`#1d4ed8`">Sound: strong echo, seen</text>  
<text x="160" y="284" text-anchor="middle" font-family="sans-serif" font-size="12" fill="`#c2410c`">X-ray: hardly any shadow, missed</text>  
<text x="480" y="266" text-anchor="middle" font-family="sans-serif" font-size="12" fill="`#1d4ed8`">Sound: little echo, likely missed</text>  
<text x="480" y="284" text-anchor="middle" font-family="sans-serif" font-size="12" fill="`#c2410c`">X-ray: may show as a line</text>  
<text x="320" y="315" text-anchor="middle" font-family="sans-serif" font-size="11" fill="`#374151`">Solid blue: sound pulse. Dashed blue: echo. Orange: X-ray. Bottom bar: X-ray detector.</text>  
</svg>

#### The invariant

```mermaid
flowchart TD
    A["Name the flaw: type, place, direction"] --> B{"Can this method see it?"}
    B -- "No" --> C["Blind spot: change or add a method"]
    B -- "Yes" --> D["Assume a flaw of size a_det is present"]
    D --> E{"Is a_det well below a_c?"}
    E -- "No" --> F["Lower stress, raise toughness, or use a finer method"]
    E -- "Yes" --> G["Find N: cycles to grow from a_det to a_c"]
    G --> H{"Is inspection interval at most N / 2?"}
    H -- "No" --> I["Inspect more often, or use a finer method"]
    H -- "Yes" --> J["Plan is workable: record its blind spots"]
```

**Invariant:** *Never assume the flaw size is zero. Assume a flaw just at the detection limit is already there, then ask whether you get at least two chances to find it before it turns critical.*

"Well below" has no single universal ratio. The size ratio is a first check, and the growth time $N$ is the decisive one.

---

### Worked → Faded Practice + Misconception Repair

#### The tool from earlier

For a crack of size $a$ under stress $\sigma$, the crack-driving value is $K = \sigma\sqrt{\pi a}$. Fracture occurs when $K$ reaches the toughness $K_c$, so:

$$
a_c = \frac{1}{\pi}\left(\frac{K_c}{\sigma}\right)^2
$$

Here $a$ is the **depth** of a surface crack, or **half the width** of a buried one. We leave out the correction factor for crack shape and position. For a surface crack, including it usually makes $a_c$ somewhat smaller.

#### Worked example: a rotating axle

*All inspection and growth figures below are invented for practice.*

**Given:** Peak stress at the shoulder is $\sigma = 200$ MPa and $K_c = 50$ MPa√m. The axle is to be inspected every 80,000 cycles. The worry is a surface fatigue crack at the shoulder.

**Step 1: Find the critical depth**, because every inspection is judged against it.

$$
a_c = \frac{1}{\pi}\left(\frac{50}{200}\right)^2 = \frac{0.0625}{3.14} = 0.0199 \text{ m} \approx 20 \text{ mm}
$$

**Step 2: Check that each method can see the flaw.** The crack is at the surface of magnetic steel, so both visual and magnetic particle testing can in principle see it.

**Step 3: Compare sizes and growth time.** Test data give the cycles needed to reach 20 mm.

|  | Visual | Magnetic particle |
| --- | --- | --- |
| Reliable detection depth $a_{det}$ | 10 mm | 2 mm |
| Margin $a_c / a_{det}$ | about 2 | about 10 |
| Cycles $N$ from $a_{det}$ to $a_c$ | 60,000 | 400,000 |
| Longest interval, $N/2$ | 30,000 | 200,000 |
| 80,000-cycle plan | **Fails** | **Passes** |

**Why visual fails despite a ratio of 2:** a crack just under 10 mm could escape one inspection and break the axle 60,000 cycles later, before the next one. Cracks usually grow slowly while small and quickly when large, so a finer method buys much more time.

**Step 4: State the blind spots.** Magnetic particle testing can miss buried flaws and cracks running along the magnetic field, so magnetize in two directions. It also tends to show the crack's *length on the surface*, while the formula needs *depth*. The procedure must justify the link between them.

#### Faded step: the "upgrade"

> [!question] Your turn  
> A designer switches to a stronger steel and makes the axle thinner. Now $\sigma = 400$ MPa and $K_c = 30$ MPa√m. Magnetic particle testing still has $a_{det} = 2$ mm.
>
> 1. Compute $a_c$.
> 2. Compute the margin.
> 3. Would inspecting every 1,000 cycles rescue the plan? Name two changes that could help.

> [!check]- Answer & Why
>
> 1. $a_c = \frac{1}{\pi}\left(\frac{30}{400}\right)^2 = \frac{0.005625}{3.14} = 0.0018$ m $= 1.8$ mm.
> 2. $1.8 / 2 = 0.9$, which is below 1.
> 3. **No.** The axle reaches its critical crack before the crack is reliably findable, so inspecting more often does not create a dependable chance to catch it. Options include lowering the stress (a thicker section), choosing a tougher steel, or proving that a finer method reliably finds cracks far below 1.8 mm. A finer method would still need growth data to set the interval.
>
> **Why it collapsed:** doubling the stress divides $a_c$ by 4, and the lower toughness multiplies it by $(30/50)^2 = 0.36$. A **stronger** steel is not automatically a **tougher** one, and using its extra strength can push the critical crack out of sight.

#### Misconception repair: "It passed, so it has no flaws"

A pass means **no flaw was reported by this method, in the areas examined, under this procedure**. It leaves four possibilities open:

| What may remain | Why |
| --- | --- |
| Flaws smaller than $a_{det}$ | Below reliable reach |
| Flaws of the wrong type, place or direction | Blind spots |
| A findable flaw that was missed | "9 times in 10" still means 1 miss in 10 |
| Cracks that start or grow afterwards | A pass describes only the day of the test |

Two looks help. If two looks were fully independent, each with a 1-in-10 chance of missing, both would miss with chance $\frac{1}{10} \times \frac{1}{10} = \frac{1}{100}$. Real looks often share a weakness. A blind spot repeated twice is still a blind spot.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A part's material and inspection method stay the same, but its working stress rises. Explain why the inspection may no longer protect it, even though $a_{det}$ has not changed.

> [!check]- Answer & Why  
> Higher stress shrinks the critical size, with $a_c$ proportional to $1/\sigma^2$. The margin between $a_{det}$ and $a_c$ narrows. Cracks also tend to grow faster at higher stress ranges, so $N$ falls and the old interval may no longer give two looks. How good an inspection is depends on the part and load it is protecting.

> [!question] 2. New case: a printed titanium bracket  
> The bracket is built in horizontal layers. Repeated loading pulls **across** the layers ($\sigma = 300$ MPa, $K_c = 40$ MPa√m). The worry is buried, flat, poorly fused gaps between layers.
>
> - **Plan A:** dye penetrant, plus X-rays shot straight down through the layers.
> - **Plan B:** machine the top surface smooth, then use ultrasound from the top every 30,000 cycles. It reliably finds flat flaws 2 mm across. Growth from 2 mm across to critical takes 90,000 cycles.
>
> Judge both plans, and name what the better one still misses.

> [!check]- Answer & Why  
> **Critical size:** $a_c = \frac{1}{\pi}\left(\frac{40}{300}\right)^2 \approx 0.0057$ m $= 5.7$ mm. The flaw is buried, so this is a half-width, and the critical full width is about **11 mm**.
>
> **Plan A fails.** Dye cannot enter a buried gap. The X-rays cross the thin dimension of each flat gap, so there is almost no shadow. A clean result would say very little about the flaw you care about, however large it is.
>
> **Plan B is workable.** The sound meets the flaws face-on. The margin is $11 / 2 \approx 5.7$ (comparing full widths). The longest interval is $90{,}000 / 2 = 45{,}000$ cycles, and 30,000 is within it.
>
> **Still missed:** flaws just under the machined surface, upright cracks edge-on to the beam, flaws smaller than about 2 mm, and regions that the shape of the bracket keeps the sound from reaching. Surface cracks on unmachined faces need their own method, such as dye penetrant after suitable surface preparation. Magnetic particle testing is no use because titanium is not magnetic enough.

---

### Retention Anchors

**Core primitives**

- **NDT:** looking for flaws without destroying the part.
- **Detection limit $a_{det}$:** the smallest flaw *reliably* found by a specific inspection.
- **Margin:** the room between $a_{det}$ and $a_c$, checked as a size ratio and as growth cycles.

**Causal edges**

- Higher stress or lower toughness → smaller $a_c$ → less margin.
- Finer detection → earlier finding → more cycles available → longer allowable interval.
- Flaw direction and depth → which beam or field can see it.
- Margin of 1 or less → more frequent inspection does not give dependable protection.

**Boundary conditions**

- $a_{det}$ applies only to the flaw types, places, materials and surfaces for which it was proven.
- The $N/2$ rule needs believable crack-growth data for the real loading.
- $a_c = \frac{1}{\pi}(K_c/\sigma)^2$ is a simplified estimate that omits crack shape and locked-in stress from making the part.
- **A pass is evidence with limits, never proof of a flawless part.**

## Chapter 5 Synthesis: What Making Leaves Behind: Defects, Grain and Joints

The chapter's main idea is that **a part keeps a history of how it was made**. A drawing shows its shape and alloy, but may not show the voids, grain direction, surface marks, altered zones or locked-in stress that affect when it fails.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    subgraph MAKE["How the part was made"]
        C["Casting: thick or unfed region"]
        F["Forging and machining"]
        P["Metal 3D printing"]
        W["Fusion welding"]
    end

    C --> V["Shrinkage porosity"]
    P --> L["Lack-of-fusion flat gaps"]
    P --> R["Rough or grooved surface"]
    F --> R
    F --> G["Grain flow followed, crossed or exposed"]
    W --> T["Toe shape and weld flaws"]
    W --> Z["HAZ: changed structure"]
    W --> S["Locked-in tension"]

    V --> K["Stress raiser or easy crack path"]
    L --> K
    R --> K
    G --> K
    T --> K

    K --> CR["Crack starts and grows"]
    S --> CR
    LOAD["Load size, direction and repeats"] --> CR

    Z --> M["Local strength and toughness"]
    M --> AC["Critical crack size a_c"]
    LOAD --> AC
    S --> AC

    CR --> Q{"Reliably found well before a_c?"}
    AC --> Q
    NDT["NDT: a_det for this flaw, place and surface"] --> Q

    FIX["Better feeding, finishing, peening, HIP"] -. "each removes only some weaknesses" .-> K
```

### Side-by-Side Discrimination Table

| Confusable pair | A | B | Failure if you mix them up |
| --- | --- | --- | --- |
| **Shrinkage porosity** vs **lack-of-fusion flaw** | A: liquid supply was cut off during freezing. Fix the feed path or geometry. | B: material was incompletely melted and joined during printing. Fix the process settings or scan plan. | Applying a casting fix to a printing problem, or missing the direction in which a flat gap is most harmful |
| **Riser** vs **HIP** | Riser: *prevents* voids in the part by supplying liquid during freezing | HIP: *closes* sealed voids afterwards using heat and gas pressure | Expecting a riser to feed through a frozen path, or HIP to close a surface-open flaw |
| **Grain flow** vs **HAZ** | Grain flow: directional streaks from squeezing solid metal | HAZ: unmelted metal changed by welding heat | Assuming a good forging keeps its original properties after welding |
| **Compressive** vs **tensile** residual stress | Compression at the surface, as from peening or rolling, usually delays fatigue cracks | Tension, as often left beside welds, raises the peak pull | Counting only the applied load |
| **Strong** vs **tough** | Strength: resistance to yielding or breaking under stress | Toughness: resistance to fracture, including from a crack | Accepting a hard, brittle HAZ or printed part because its strength is high |
| **$a_{det}$** vs **$a_c$** | $a_{det}$: smallest flaw *reliably found* by a given inspection | $a_c$: estimated flaw size at which fracture occurs | Treating "nothing found" as "nothing there" |
| **Finer detection** vs **more frequent inspection** | Finer detection: catches cracks earlier and leaves more growth time | Shorter interval: gives more chances to catch a growing crack | Repeating a method that cannot reliably find the crack before it is critical |

### Interleaved Practice Set

> [!question] Problem 1: The handsome bracket  
> A cast aluminum bracket has a solid 60 mm cube-shaped boss joined to a wide 10 mm web. The only riser sits at the far end of the web. The castings look perfect, but fatigue cracks start in the boss. A colleague says, "Just double the riser."
>
> Will that work? What would you change, and how would you check the result?

> [!check]- Answer & Why  
> **Probably not.**
>
> - Rough modulus of the boss: $60/6 = 10$ mm. Rough modulus of the wide web: $10/2 = 5$ mm.
> - Freezing time rises roughly with modulus squared, so the boss could take about **four times** as long to freeze. This ignores heat flow between the two sections.
> - The web is likely to freeze first and cut the path from riser to boss. A bigger riser at the same place does not reopen that path.
>
> **Change:** feed the boss directly, core out or thin the boss if the design allows, or use a chill to control the freezing order.
>
> **Check:** use radiography, CT or a suitable ultrasonic method, and section some trial castings. A good surface says little about the interior. HIP may help with sealed pores, but the feeding problem should still be addressed.

> [!question] Problem 2: One small tab  
> A forged steel lever has good grain flow and a rolled fillet, and has served well for years. A technician welds a small sensor tab onto the fillet. "The tab carries no load, so nothing important changed."
>
> What is wrong with this reasoning?

> [!check]- Answer & Why  
> The tab may carry little load, but **the lever under it still does**.
>
> - Welding heat can relax or reverse the helpful compression from rolling.
> - It creates a HAZ that may be softer, or harder and more brittle, depending on the steel.
> - Shrinkage can leave tension behind.
> - The new weld toe crowds stress and may contain small flaws.
>
> The forging's earlier service record no longer describes this part. Ask for an engineering review before it returns to service. A better design might clamp the sensor or move it to a low-stress area, while checking that the clamp or new location brings no serious risk of its own.

> [!question] Problem 3: "It has been HIPed"  
> A printed titanium bracket was HIPed. Its skin is still rough, and the main repeated load pulls across the build layers. The supplier offers strength results from smooth, machined test bars pulled along the layers.
>
> Is this enough evidence?

> [!check]- Answer & Why  
> **No.** The evidence does not represent the part.
>
| Gap | Why it matters |
| --- | --- |
| Test direction | Flat gaps between layers are most harmful when pulled across |
| Surface | HIP does not smooth skin or close surface-open flaws |
| Loading | A one-time strength test does not show fatigue life |
| Property | Strength alone does not show ductility or toughness |
>
> Ask for fatigue results in the relevant direction, with the same process, heat treatment and surface condition. Also ask what the inspection can reliably find in this geometry. Machining may help, but it adds cost per part and may not reach every surface.

> [!question] Problem 4: The comfortable margin  
> At a welded toe, $K_c = 60$ MPa√m and the peak applied stress is 150 MPa. The locked-in tension may be as high as 150 MPa. The inspection reliably finds 4 mm cracks on this surface. A report says $a_c \approx 51$ mm, so the size margin is about 13.
>
> 1. Check that claim using a simple screening estimate that adds the two stresses.
> 2. A separate, trusted growth analysis gives 40,000 cycles from 4 mm to the critical size. At 200 cycles per day, what is the longest interval under the $N/2$ rule?

> [!check]- Answer & Why  
> **1. The report left out the locked-in stress.**
>
> Applied stress only:
>
> $$
> a_c = \frac{1}{\pi}\left(\frac{60}{150}\right)^2 = 0.051\ \text{m} \approx 51\ \text{mm}
> $$
>
> With 300 MPa total:
>
> $$
> a_c = \frac{1}{\pi}\left(\frac{60}{300}\right)^2 = 0.0127\ \text{m} \approx 12.7\ \text{mm}
> $$
>
> The size ratio is $12.7/4 \approx 3.2$, not 13. Doubling the stress cuts $a_c$ to one quarter. This remains a rough estimate, since it ignores crack shape and other details.
>
> **2.** $N/2 = 20{,}000$ cycles, and $20{,}000/200 = 100$ days. So inspect **at least every 100 days**, provided the growth data match the real loading and material zone.

### Novel Transfer Challenge

> [!question] The repaired lifting lug  
> A lifting lug has broken off a heat-treated cast aluminum pump housing. The workshop proposes to 3D print a new aluminum lug, HIP it and weld it on. The lug is used for overhead lifts only a few times a year, but the pump vibrates all day. The workshop says, "If dye penetrant testing passes, we can lift with it."
>
> Would you accept this? Work through the casting, the printed lug, the joint, the loading and the inspection.

> [!check]- Answer & Why  
> **Do not lift with it on that evidence.** A dropped pump can kill, so a qualified engineer needs to approve the repair or replacement.
>
> 1. **Find out why it broke.** Overload, porosity, a sharp corner and fatigue need different fixes. Examine the broken surfaces before they are ground away.
> 2. **Casting:** there may be porosity below the break, which can weaken the base and disturb the new weld.
> 3. **Printed lug:** check its properties in the direction of the lift. HIP does not close surface-open flaws or smooth the skin. Printed material may also behave differently when welded.
> 4. **Joint:** welding can soften heat-treated aluminum in the HAZ, leave tension and create a toe where cracks start. The weakest region may be *beside* a sound-looking weld.
> 5. **Loading:** few lifts does not mean few stress cycles. All-day vibration can grow a fatigue crack between lifts, which then matters during a lift.
> 6. **Inspection:** dye penetrant finds **surface-breaking** flaws only. It cannot show buried porosity or unfused regions, or prove strength. Add a suitable volume method, with a known $a_{det}$ for these materials and this shape.
>
> **Evidence to ask for:** an approved weld procedure for this exact material pair, tests on representative joints, inspection before and after welding, a proof load set by the engineer, and a follow-up inspection schedule. A proof load is also evidence with limits, especially for later fatigue.
>
> **Safer options to compare:** a replacement housing from the maker, or an approved lifting method that does not rely on the repaired lug, such as rated slings at lifting points the maker specifies.


# No Two Parts Alike: Tolerances, Fits and Capability

## Why the Lid Will Not Close: Variation and Tolerance

## Why the Lid Will Not Close: Variation and Tolerance

### Advance Organizer

You can now explain why parts break and compare ways of making them. This chapter asks a quieter question: **did the part come out the size it was meant to be?**

In **ch04.it01: One Bracket, Three Routes**, one bracket could be machined, cast or 3D printed, and unit cost (fixed ÷ quantity + variable) helped decide between them. That sum assumes every bracket made is usable. Whichever route you pick, the brackets will not be identical, so you need a way to say which ones are good enough.

This unit gives you three tools:

| Tool | Question it answers |
| --- | --- |
| **Manufacturing variation** | Why do parts from one process differ? |
| **Nominal size and tolerance limits** | How much difference is allowed? |
| **Measurement uncertainty** | Can my measuring tool actually tell? |

> [!question] Entry Prediction  
> A factory moulds plastic lids. The drawing says the part of the lid that pushes into the container is **80.00 mm** across. The machine has been set up correctly. You measure five lids, one after another, with a tool that reads to 0.01 mm. What do you expect?
>
> - **A.** All five read 80.00 mm.
> - **B.** The five readings differ slightly from one another.
> - **C.** All five read the same, but perhaps not 80.00 mm.

> [!check]- Answer & Why  
> **B.** A correct setting tells the machine what to *aim* for. Each moulding cycle repeats that aim a little differently: the plastic is not in exactly the same state, and it does not shrink by exactly the same amount as it solidifies. A tool reading to 0.01 mm is fine enough to show some of those differences.
>
> If you chose A or C, keep that picture in mind. The next section tests it.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a lid that will not close

A customer complains that a lid will not push into its container. You measure it and four others from the same run.

| Lid | Reading (mm) | What the customer noticed |
| --- | --- | --- |
| 1 | 80.06 | closes |
| 2 | 79.93 | closes |
| 3 | 80.11 | closes |
| 4 | 79.97 | closes |
| 5 | 80.27 | **will not close** |

None of the five reads exactly 80.00, yet four work. So "not exactly 80.00" cannot be what makes a lid bad. Somewhere between 80.11 and 80.27 is a line, and the drawing has to say where it is.

#### The words on the drawing

A **specification** (or "spec") is the written requirement a part must meet. For a size, it usually looks like this:

$$
80.00 \pm 0.20 \text{ mm}
$$

- **Nominal size** (80.00): the named target size, the reference the allowance is measured from.
- **Upper limit** (80.20): the largest size allowed.
- **Lower limit** (79.80): the smallest size allowed.
- **Tolerance**: the total allowed width, upper limit minus lower limit. Here it is $80.20 - 79.80 = 0.40$ mm, not 0.20 mm.

A part **conforms** (meets the spec) if its size lies between the limits, including the limits themselves.

The same idea can be written in several ways. Always turn it into two limits first.

| Written on the drawing | Lower limit | Upper limit |
| --- | --- | --- |
| $80.00 \pm 0.20$ | 79.80 | 80.20 |
| $20.00$ with $+0.10 / -0.05$ | 19.95 | 20.10 |
| $19.95$ to $20.10$ | 19.95 | 20.10 |
| $8.00$ minimum | 8.00 | none stated |

Lid 5, at 80.27 mm, is above the upper limit of 80.20 mm. That is the line it crossed.

#### A second problem: the measuring tool is not perfect

A sixth lid reads 80.18 mm. It looks like a pass. You then measure *that same lid* five times and get:

**80.19, 80.22, 80.18, 80.21, 80.20**

The lid did not change in any way that matters. The **measurement** did. You may have squeezed the soft plastic a little harder (elastic strain), tilted the tool slightly, or touched a different spot.

A **gauge** is any measuring tool. **Measurement uncertainty** is the doubt that remains about the true size after you have read the gauge. It is written as $\pm u$. For this lid gauge, take $u = 0.03$ mm, so a reading of 80.18 means the true size plausibly lies anywhere from 80.15 to 80.21 mm. That range crosses the upper limit.

> The values of $u$ in this unit are given for illustration. In real work, $u$ comes from calibrating the gauge and studying how it is used, and it is normally quoted at a stated level of confidence, often about 95%.

#### Representational: three zones, not two

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 730 195" width="100%" role="img">  
<title>Accept, cannot-decide and reject zones for the lid spec (svg_diagram)</title>  
<rect x="0" y="0" width="730" height="195" fill="`#ffffff`" />  
<rect x="40" y="40" width="70" height="90" fill="`#f4c7c3`" />  
<rect x="110" y="40" width="60" height="90" fill="`#fce8b2`" />  
<rect x="170" y="40" width="340" height="90" fill="`#ceead6`" />  
<rect x="510" y="40" width="60" height="90" fill="`#fce8b2`" />  
<rect x="570" y="40" width="120" height="90" fill="`#f4c7c3`" />  
<g font-family="sans-serif" font-size="13" fill="`#202124`" text-anchor="middle">  
<text x="75" y="30">reject</text>  
<text x="140" y="30">can't tell</text>  
<text x="340" y="30">accept</text>  
<text x="540" y="30">can't tell</text>  
<text x="630" y="30">reject</text>  
<text x="270" y="60">L2</text>  
<text x="400" y="60">L1</text>  
<text x="520" y="60">L6</text>  
<text x="310" y="114">L4</text>  
<text x="450" y="114">L3</text>  
<text x="610" y="114">L5</text>  
<text x="140" y="160">79.80</text>  
<text x="340" y="160">80.00</text>  
<text x="540" y="160">80.20</text>  
<text x="140" y="180">lower limit</text>  
<text x="340" y="180">nominal</text>  
<text x="540" y="180">upper limit</text>  
</g>  
<g stroke="`#202124`" stroke-width="2" fill="none">  
<line x1="40" y1="140" x2="690" y2="140" />  
<line x1="140" y1="40" x2="140" y2="145" />  
<line x1="540" y1="40" x2="540" y2="145" />  
<line x1="340" y1="40" x2="340" y2="145" stroke-dasharray="5 4" stroke-width="1" />  
<path d="M240 72H300M240 66V78M300 66V78M370 72H430M370 66V78M430 66V78M490 72H550M490 66V78M550 66V78" />  
<path d="M280 92H340M280 86V98M340 86V98M420 92H480M420 86V98M480 86V98M580 92H640M580 86V98M640 86V98" />  
</g>  
<g fill="`#202124`">  
<circle cx="270" cy="72" r="5" />  
<circle cx="400" cy="72" r="5" />  
<circle cx="520" cy="72" r="5" />  
<circle cx="310" cy="92" r="5" />  
<circle cx="450" cy="92" r="5" />  
<circle cx="610" cy="92" r="5" />  
</g>  
</svg>

Each dot is a reading (L1 means lid 1). Each bar shows $\pm 0.03$ mm around it. If a bar **crosses a limit**, the gauge cannot settle the question.

#### Abstract: the decision rule

Let $L$ be the lower limit, $H$ the upper limit, $R$ the reading and $u$ the uncertainty. The true size plausibly lies between $R-u$ and $R+u$.

| Verdict | Condition |
| --- | --- |
| **Conforms** | The whole range is within limits: $R-u \ge L$ and $R+u \le H$ |
| **Does not conform** | The whole range is outside: $R-u > H$ or $R+u < L$ |
| **Cannot decide** | Anything else: the range crosses a limit |

```mermaid
flowchart TD
    A["Turn the spec into limits L and H"] --> B["Measure: reading R, uncertainty u"]
    B --> C["Form the range R - u to R + u"]
    C --> D{"Whole range within the limits?"}
    D -- Yes --> E["Conforms"]
    D -- No --> F{"Whole range outside the limits?"}
    F -- Yes --> G["Does not conform"]
    F -- No --> H["Cannot decide: flag the part"]
    H --> I["Re-measure with a lower-uncertainty gauge, or apply the agreed rule"]
```

This is the cautious logic of formal decision rules such as those in the standard ISO 14253-1. A buyer and supplier may agree a different rule, so check what the contract says.

#### Worked example: judge the six lids

**Spec:** $80.00 \pm 0.20$ mm. **Gauge:** $u = 0.03$ mm.

**Step 1. Find the limits.** $L = 79.80$ and $H = 80.20$.  
*Why:* parts are judged against limits, not against the nominal size.

**Step 2. Find the readings that are safe to accept.** Move *inward* from each limit by $u$: from $79.83$ to $80.17$.  
*Why:* even if the gauge is off by the full 0.03 in the bad direction, the true size is still inside.

**Step 3. Find the readings that are safe to reject.** Move *outward* by $u$: below $79.77$ or above $80.23$.  
*Why:* even if the gauge is off by 0.03 in the part's favour, the true size is still outside.

**Step 4. Sort.**

| Lids | Readings | Verdict | Reason |
| --- | --- | --- | --- |
| 1, 2, 3, 4 | 80.06, 79.93, 80.11, 79.97 | Conform | all within 79.83 to 80.17 |
| 5 | 80.27 | Does not conform | above 80.23 |
| 6 | 80.18 | Cannot decide | between 80.17 and 80.23 |

#### Faded example: your turn

> [!question] Complete steps 2 to 4  
> A pin's length is specified as $35.00$ mm with $+0.25 / -0.10$. The gauge has $u = 0.04$ mm.
>
> **Step 1 (done for you).** $L = 35.00 - 0.10 = 34.90$ and $H = 35.00 + 0.25 = 35.25$.
>
> **Step 2.** Which readings are safe to accept?  
> **Step 3.** Which readings are safe to reject?  
> **Step 4.** Judge pin A (35.18), pin B (34.88) and pin C (35.30).

> [!check]- Answer & Why  
> **Step 2.** Move inward by 0.04: accept from **34.94 to 35.21**.
>
> **Step 3.** Move outward by 0.04: reject **below 34.86 or above 35.29**.
>
> **Step 4.**
>
> - **A (35.18): conforms.** It is well above the nominal 35.00, but its range, 35.14 to 35.22, is inside the limits. The allowance need not be equal on both sides.
> - **B (34.88): cannot decide.** The reading is *below* the lower limit, but its range, 34.84 to 34.92, crosses 34.90. Doubt works in both directions.
> - **C (35.30): does not conform.** Its whole range, 35.26 to 35.34, is above 35.25.

### First-Principles Mechanism & Misconceptions

#### Why parts differ

A process is a chain of physical events, and no event repeats perfectly. **Manufacturing variation** is the resulting difference in size (or other features) between parts that were meant to be the same.

| How the part is made | Some things that do not repeat exactly |
| --- | --- |
| Machining | The cutting tool wears; tool and part bend slightly under cutting force; each part is clamped a little differently |
| Casting | Solidification shrinkage differs from pour to pour and from thick to thin regions |
| Injection moulding | Shrinkage differs from cycle to cycle; the cavities in one mould are not perfect copies |
| Additive manufacturing | Melting and solidifying differ between layers and locations; locked-in stress can warp the part |

This table lists sources of variation. It does not rank the processes. A well-run process can make the differences small, but not zero.

#### Variation and uncertainty are different things

|  | Manufacturing variation | Measurement uncertainty |
| --- | --- | --- |
| What differs? | The parts themselves | What we know about one part |
| How you notice it | Measure several different parts | Measure one part several times |
| What reduces it | A more consistent process | A better gauge or measuring method |

Readings from different parts contain **both**. A better gauge will not make the parts more alike, and a better machine will not make your gauge more trustworthy.

#### Boundary condition: when the gauge is too coarse

The "accept" zone runs from $L+u$ to $H-u$, so its width is $(H - L) - 2u$. As $u$ grows, that zone shrinks. If $2u$ is larger than the tolerance, **no reading at all** can prove a part conforms.

For the lid, the tolerance is 0.40 mm. A gauge with $u = 0.03$ leaves an accept zone 0.34 mm wide. A gauge with $u = 0.25$ leaves none, because $2u = 0.50$ mm.

When a reading falls in a "cannot decide" zone, do **not** repeat the measurement until a favourable number appears and then keep that one. Use a lower-uncertainty method, or hold the part and apply the agreed rule.

#### Misconception 1: "A correctly set machine makes identical parts"

> [!question] Predict  
> A machinist adjusts a machine until the first pin reads exactly 20.00 mm, then changes no settings. Does this guarantee that pin 200 reads 20.00 mm?

> [!check]- Answer & Why  
> **No.**
>
> **Refute:** The setting fixed the *aim*. It did not stop the tool wearing, the pin and tool flexing, or each blank being clamped slightly differently. The five lids came from a correctly set machine and gave five different readings.
>
> **Repair:** A correct setting aims the process well. Only limits, plus measurement, tell you whether a given part is acceptable. One good first part is not proof about later parts.

#### Misconception 2: "A dimension written as 20.00 mm is exact"

> [!question] Predict  
> A drawing shows 20.00 mm with no $\pm$ beside it. Must the part be exactly 20.00000... mm?

> [!check]- Answer & Why  
> **No.**
>
> **Refute:** No process can be relied on to hit an exact size, and no gauge could prove it had, because every reading carries some uncertainty. An "exact" requirement could never be shown to be met. Extra zeros on the drawing, or extra digits on a gauge screen, do not remove this. A screen that steps in 0.01 mm may still be wrong by more than 0.01 mm.
>
> **Repair:** 20.00 is the nominal size. The limits are usually given by a general tolerance note in the drawing's **title block** (the information box, often in a corner). If you cannot find any limits, ask for them. Do not invent them.

### Contrasting Cases

The reading is **20.12 mm** and the nominal size is **20.00 mm** in all three cases. Only the spec or the gauge changes.

|  | Case A | Case B | Case C |
| --- | --- | --- | --- |
| Spec | $\pm 0.15$ | $\pm 0.05$ | $\pm 0.15$ |
| Limits | 19.85 to 20.15 | 19.95 to 20.05 | 19.85 to 20.15 |
| Gauge uncertainty | 0.02 (caliper, a sliding-jaw gauge) | 0.02 (same caliper) | 0.5 (steel ruler) |
| Possible range | 20.10 to 20.14 | 20.10 to 20.14 | 19.62 to 20.62 |
| Verdict | Conforms | Does not conform | Cannot decide |

A compared with B shows that **the number alone is not good or bad**: the limits decide. A compared with C shows that **the same number can be informative or nearly useless**: the gauge decides.

#### Non-example: "It passed inspection, so it will not break"

A cast bracket measures within limits on every dimension, then cracks in service. Inspection of the break shows the crack began at **porosity** (small trapped voids).

The size checks were not wrong. They answered a size question. A tolerance on a width says nothing about voids inside the metal, a sharp notch that was never specified, or whether the material was heat treated properly. Those need their own requirements and their own checks, such as non-destructive testing.

### Exit Check (Unassisted Production)

Answer each one before opening its explanation.

> [!question] 1. Mechanism recall  
> Explain (a) why parts from a correctly set process differ, and (b) why one part can give different readings. Which of the two does a better gauge reduce?

> [!check]- Answer & Why  
> **(a)** The physical events that make each part do not repeat exactly: tools wear and flex, parts are held differently, and material shrinks differently as it solidifies. This is manufacturing variation.
>
> **(b)** Measuring is also a physical act. The gauge has its own limits, and pressure, tilt and position change between readings. This is measurement uncertainty.
>
> A better gauge reduces **(b)**. It does not make the parts more alike, although it may show their differences more clearly.

> [!question] 2. Discrimination  
> A cover plate's thickness is specified as $6.00$ mm with $+0.20 / -0.10$. The gauge has $u = 0.02$ mm. Judge the readings 5.91, 6.17, 6.23 and 5.95 mm.

> [!check]- Answer & Why  
> The limits are $L = 5.90$ and $H = 6.20$.
>
| Reading | Range | Verdict |
| --- | --- | --- |
| 5.91 | 5.89 to 5.93 | Cannot decide: crosses 5.90 |
| 6.17 | 6.15 to 6.19 | Conforms |
| 6.23 | 6.21 to 6.25 | Does not conform |
| 5.95 | 5.93 to 5.97 | Conforms |
>
> The trap is 5.91. It is inside the limits as a bare number, but the gauge cannot show that the true thickness is.

> [!question] 3. Novel transfer: a thinning pressure tank  
> A tank holding compressed gas has been corroding. Its wall must be **at least 8.00 mm** thick. An inspector uses an ultrasonic gauge (a non-destructive method that measures thickness using sound) with $u = 0.30$ mm. One spot reads 8.15 mm, and the report says "PASS: 8.15 is greater than 8.00."
>
> Is the conclusion justified? What reading would be needed, and what else is wrong with relying on this report?

> [!check]- Answer & Why  
> **Not justified.** There is only a lower limit, $L = 8.00$. The true thickness plausibly lies from 7.85 to 8.45 mm, which crosses it. The correct verdict is **cannot decide**.
>
> To show conformance with this gauge, the reading must be at least $8.00 + 0.30 = 8.30$ mm. Alternatively, use a method with lower uncertainty. With lost section and stored pressure, an unproven wall should not be reported as a pass.
>
> Also, **one spot speaks for one spot**. Corrosion can be uneven, so a thinner area may exist elsewhere. The limit applies to the whole wall.

> [!question] 4. Spiral link: back to the bracket  
> You cast 500 brackets (ch04.it01). Tooling is $2,000 and variable cost is $6 per bracket. On the critical dimension, 470 conform, 20 do not, and 10 cannot be decided.
>
> What is the cost per bracket **proven good**? What is it if a better gauge later shows that all 10 undecided brackets conform? Assume the extra measuring costs nothing.

> [!check]- Answer & Why  
> Total spend is $2000 + 500 \times 6 = 5000$, so $5,000. Rejected and undecided parts have already been paid for.
>
> - With 470 proven good: $5000 \div 470 \approx$ **$10.64**.
> - With 480 proven good: $5000 \div 480 \approx$ **$10.42**.
>
> If all 500 had conformed, it would be $10.00. Variation raises the cost of each usable part through rejects, and a coarse gauge can add to it by leaving good parts unproven. In real work, the extra measuring would have its own cost.

### Retention Anchors

**Primitives**

- **Variation:** parts meant to be alike differ.
- **Nominal size:** the named target. **Limits:** the smallest and largest sizes allowed.
- **Tolerance:** upper limit minus lower limit.
- **Uncertainty ($\pm u$):** remaining doubt about one part's true size.

**Causal edges**

- Process events do not repeat exactly → parts vary → limits are needed.
- Measuring is imperfect → each reading stands for a range → a range that crosses a limit cannot be judged.
- Larger $u$ → smaller accept zone.

**Refuted misconceptions**

- "A correctly set machine makes identical parts." The setting aims; each part still differs.
- "20.00 mm is exact." It is a nominal size that needs limits.
- "A reading inside the limits is a pass." Only if the whole range $R \pm u$ is inside.
- "In tolerance means sound." Size checks do not find internal flaws.

**Habit to keep:** limits first, then the range $R \pm u$, then the verdict.

## Shaft Meets Hole: Fits and Thermal Growth

## Shaft Meets Hole: Fits and Thermal Growth

### Advance Organizer

**Where you are:** You can already judge whether **one** part is acceptable. Now you will judge what happens when **two** parts are put together.

**Two quick refreshers**

- **Atoms on springs:** Atoms in a solid are held by bonds that act like tiny springs, and a higher temperature means the atoms jiggle more.
- **Variation and tolerance:** No two parts are identical, so a drawing gives a target (**nominal**) size plus a smallest and largest allowed size (the **limits**).

**Words used here**

- A **shaft** is any round part that goes inside another.
- A **hole** (or **bore**) is the round opening that receives it.
- **Diameter** is the distance straight across a circle, through its centre.

**The problem this solves:** Will these two parts slide, spin or grip? Will that change when the machine gets hot or cold?

**Learning path**

1. We need limits first, because every size is a range.
2. Then we find the gap between two ranges.
3. Then we let temperature change the sizes, and so the gap.

All part sizes below are invented practice numbers.

> [!question] Entry Prediction  
> Commit to both answers before reading on.
>
> 1. A shaft and a hole are both specified as 19.98 to 20.02 mm, and both pass inspection. Will the shaft always slide into the hole?
> 2. A flat steel ring is heated evenly. Does its central hole get **bigger**, **smaller**, or stay the **same**?

> [!check]- Answer & Why
>
> 1. **No.** A 20.02 mm shaft can meet a 19.98 mm hole. The shaft is then 0.04 mm too big, although both parts are "good".
> 2. **Bigger.** Every distance in the ring grows by the same fraction, including the distance across the hole. It is tempting to think the metal swells inward, and the model below shows why it does not.

### Concrete-to-Abstract Model

#### Step 1: Start with two real joints

An axle turning in a sleeve needs a little room, or it cannot spin. A railway wheel on its axle must **not** turn on it, so the axle is made slightly larger than the hole and forced in.

Both joints are described by one number:

$$
\text{clearance} = \text{hole diameter} - \text{shaft diameter}
$$

| Sign of clearance | Physical meaning | Name |
| --- | --- | --- |
| Positive | There is a gap | **Clearance fit** |
| Negative | The shaft is bigger than the hole | **Interference fit** |

The size of a negative clearance is called the **interference**, or overlap. The two metals do not occupy the same space. The hole stretches a little and the shaft squeezes a little. Their atomic springs push back, and that push grips the joint.

This clearance is measured across the diameter. If the shaft sits in the centre, the gap on each side is half of it.

#### Step 2: Two ranges give two extremes

One pair of parts has one clearance. A production batch has many possible pairs, so check the two extremes:

$$
\text{tightest} = \text{smallest hole} - \text{largest shaft}
$$

$$
\text{loosest} = \text{largest hole} - \text{smallest shaft}
$$

For a hole of 25.000 to 25.021 mm and a shaft of 24.959 to 24.980 mm:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 215" role="img" aria-label="Tightest and loosest clearance on a diameter scale (svg_diagram)" style="max-width:100%;height:auto">  
<title>Tightest and loosest clearance on a diameter scale (svg_diagram)</title>  
<g font-family="sans-serif" font-size="14" fill="currentColor" text-anchor="middle">  
<text x="340" y="20">Diameter in mm, increasing to the right</text>  
<line x1="40" y1="90" x2="640" y2="90" stroke="currentColor" />  
<rect x="107.5" y="60" width="157.5" height="30" fill="`#3b82f6`" fill-opacity="0.45" stroke="`#3b82f6`" />  
<rect x="415" y="60" width="157.5" height="30" fill="`#f59e0b`" fill-opacity="0.45" stroke="`#f59e0b`" />  
<text x="186" y="50">SHAFT 24.959 to 24.980</text>  
<text x="494" y="50">HOLE 25.000 to 25.021</text>  
<g stroke="currentColor" stroke-dasharray="4 4" stroke-opacity="0.6">  
<line x1="265" y1="90" x2="265" y2="135" />  
<line x1="415" y1="90" x2="415" y2="135" />  
<line x1="107.5" y1="90" x2="107.5" y2="185" />  
<line x1="572.5" y1="90" x2="572.5" y2="185" />  
</g>  
<line x1="265" y1="135" x2="415" y2="135" stroke="currentColor" stroke-width="2" />  
<polygon points="265,135 275,130 275,140" />  
<polygon points="415,135 405,130 405,140" />  
<text x="340" y="126">tightest 0.020</text>  
<line x1="107.5" y1="185" x2="572.5" y2="185" stroke="currentColor" stroke-width="2" />  
<polygon points="107.5,185 117.5,180 117.5,190" />  
<polygon points="572.5,185 562.5,180 562.5,190" />  
<text x="340" y="176">loosest 0.062</text>  
</g>  
</svg>

The **tightest** case uses the two sizes closest together here. The **loosest** uses the two farthest apart. Both results are positive, so every acceptable pair has a gap.

If the tightest result is negative but the loosest is positive, some pairs overlap and others have a gap. This mixed case is called a **transition fit**.

> [!question] Checkpoint 1  
> Hole: 12.000 to 12.018 mm. Shaft: 12.001 to 12.012 mm. Find both extremes and name the fit.

> [!check]- Answer & Why  
> Tightest: $12.000 - 12.012 = -0.012$ mm. Loosest: $12.018 - 12.001 = +0.017$ mm. The signs differ, so it is a transition fit. Whether a joint grips depends on which shaft meets which hole.

#### Step 3: Why heat changes size

Think of one bond as a lopsided spring that is **harder to squash than to stretch**. When the atoms swing more strongly, they move farther outward than inward, so their **average spacing increases**. This growth with temperature is **thermal expansion**.

Every spacing grows by the same fraction. A heated ring therefore becomes a slightly enlarged copy of itself. The circle of atoms around the hole gets longer, so the hole gets wider.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 240" role="img" aria-label="A heated ring grows, including its hole (svg_diagram)" style="max-width:100%;height:auto">  
<title>A heated ring grows, including its hole (svg_diagram)</title>  
<g font-family="sans-serif" font-size="14" fill="currentColor">  
<circle cx="150" cy="120" r="57.5" fill="none" stroke="currentColor" stroke-opacity="0.25" stroke-width="45" />  
<circle cx="150" cy="120" r="96" fill="none" stroke="`#ef4444`" stroke-width="2" stroke-dasharray="6 4" />  
<circle cx="150" cy="120" r="42" fill="none" stroke="`#ef4444`" stroke-width="2" stroke-dasharray="6 4" />  
<line x1="218" y1="52" x2="280" y2="52" stroke="currentColor" />  
<text x="288" y="57">hot outer edge: larger</text>  
<line x1="192" y1="120" x2="280" y2="120" stroke="currentColor" />  
<text x="288" y="125">hot hole edge: also larger</text>  
<text x="288" y="180">grey = cold ring</text>  
<text x="288" y="202">dashed = hot (exaggerated)</text>  
</g>  
</svg>

The change in a diameter $D$ is:

$$
\Delta D = \alpha \times D \times \Delta T
$$

- $\Delta D$ means "change in diameter".
- $\Delta T$ means "change in temperature" in °C (negative when cooling).
- $\alpha$ (alpha) is the **expansion coefficient**: the fraction by which a length grows for each 1 °C of warming.

| Material | Rounded typical $\alpha$, per °C, near room temperature |
| --- | --- |
| Steel (plain carbon) | $12 \times 10^{-6}$ |
| Brass | $19 \times 10^{-6}$ |
| Aluminium | $23 \times 10^{-6}$ |

Here $10^{-6}$ means one millionth. Alloys differ, so a real design uses the value on the material's datasheet.

> [!question] Checkpoint 2  
> A brass ring with a 100 mm hole warms by 50 °C. How much wider is the hole?

> [!check]- Answer & Why  
> $\Delta D = 19 \times 10^{-6} \times 100 \times 50 = 0.095$ mm. The hole expands like a solid brass disc of the same diameter would.

#### The invariant: compare the two growths

The rule that always applies to freely expanding parts is:

$$
\text{new clearance} = \text{old clearance} + \Delta D_{\text{hole}} - \Delta D_{\text{shaft}}
$$

- If the hole grows **more** than the shaft, the joint **loosens**.
- If the shaft grows **more** than the hole, the joint **tightens**. A moving joint may **seize**, meaning it jams and can no longer turn or slide.

```mermaid
flowchart TD
    A["Write both pairs of limits"] --> B["Tightest = smallest hole − largest shaft"]
    B --> C["Loosest = largest hole − smallest shaft"]
    C --> D{"Tightest zero or more?"}
    D -- "Yes" --> E["Clearance fit"]
    D -- "No" --> F{"Loosest zero or less?"}
    F -- "Yes" --> G["Interference fit"]
    F -- "No" --> H["Transition fit"]
    E --> I["If temperature changes: add hole growth, subtract shaft growth"]
    G --> I
    H --> I
```

### Worked → Faded Practice + Misconception Repair

#### Worked example: an aluminium plunger that jams

A plunger (the shaft) slides in a steel bore. Limits are given at 20 °C. Both parts then warm to 100 °C.

- Bore: 50.000 to 50.025 mm
- Aluminium plunger: 49.950 to 49.975 mm

**1. Find the cold fit**, because heating changes a starting gap.

- Tightest: $50.000 - 49.975 = 0.025$ mm
- Loosest: $50.025 - 49.950 = 0.075$ mm

It is a clearance fit.

**2. Find each growth separately**, because the materials differ. Here $\Delta T = 80$ °C. Using 50 mm for both is accurate enough, since the small size differences barely affect growth.

- Bore: $12 \times 10^{-6} \times 50 \times 80 = 0.048$ mm
- Plunger: $23 \times 10^{-6} \times 50 \times 80 = 0.092$ mm

**3. Update the gap.** The change is $0.048 - 0.092 = -0.044$ mm.

- Tightest hot: $0.025 - 0.044 = -0.019$ mm
- Loosest hot: $0.075 - 0.044 = +0.031$ mm

**4. Judge.** Some accepted pairs now overlap and will jam, while others still slide. Inspection at 20 °C alone would not reveal this.

**5. Find where trouble starts.** The tightest pair reaches zero gap when the extra plunger growth equals 0.025 mm:

$$
\Delta T = \frac{0.025}{(23-12)\times 10^{-6}\times 50} \approx 45\ ^\circ\text{C}
$$

That is about **65 °C**. A real sliding joint can have trouble earlier, because a lubricating oil film also needs room.

#### Faded practice 1: finish the fit

> [!question] Your turn  
> Hole: 30.000 to 30.021 mm. Pin: 30.028 to 30.041 mm.  
> The first line is started: tightest = smallest hole − largest pin = 30.000 − ___.  
> Complete it, find the loosest case, and name the fit.

> [!check]- Answer & Why  
> Tightest: $30.000 - 30.041 = -0.041$ mm. Loosest: $30.021 - 30.028 = -0.007$ mm. Both are negative, so every pair overlaps: an **interference fit**, with 0.007 to 0.041 mm of interference. Even the loosest pair must be forced or temperature-assisted together.

#### Faded practice 2: heat a ring to fit it

> [!question] Your turn  
> A steel ring has a hole of 80.000 to 80.030 mm. A steel shaft measures 80.051 to 80.070 mm. The shaft stays at 20 °C.  
> To what temperature must the ring be heated so that **every** pair has at least 0.020 mm clearance during assembly?

> [!check]- Answer & Why  
> The hardest pair has $80.000 - 80.070 = -0.070$ mm. The hole must remove that overlap **and** add 0.020 mm, so it must grow 0.090 mm.
>
> $$
> \Delta T = \frac{0.090}{12\times10^{-6}\times 80} \approx 94\ ^\circ\text{C}
> $$
>
> Heat the ring to at least about **114 °C**. Design for the tightest pair, because if it goes on, all the others will. The ring must go on quickly: heat passing into the shaft makes the shaft grow too. On cooling, the ring shrinks and grips. This is often called a **shrink fit**, a way of assembling an interference fit.

#### Misconception repair: "A tolerance only concerns its own part"

Keep **one** shaft drawing, 19.980 to 20.000 mm, and change only its partner:

| Hole limits | Tightest | Loosest | What the same shaft does |
| --- | --- | --- | --- |
| 20.010 to 20.030 | +0.010 | +0.050 | Always has a gap |
| 19.960 to 19.975 | −0.040 | −0.005 | Always grips |
| 19.990 to 20.010 | −0.010 | +0.030 | Depends on the pair |

The shaft's tolerance alone cannot tell you how the joint behaves. **Fit belongs to the pair**, and temperature and material can change it after both parts have passed inspection.

### Exit Check (Production & Transfer)

> [!question] A. Explain the cause  
> A learner says, "Heating a ring pushes metal into the hole, so the hole shrinks." Correct this using atoms and bonds.

> [!check]- Answer & Why  
> Heating makes atoms swing more on their lopsided bond springs, so average spacing increases in every direction. That includes the spacing **around** the rim of the hole. A longer rim means a wider hole. The ring scales up as a whole.

> [!question] B. New situation  
> An aluminium pulley is held on a steel shaft by interference. At 20 °C:
>
> - Pulley hole: 39.970 to 39.986 mm
> - Shaft: 40.002 to 40.013 mm
>
> Both run at 90 °C. Does the pulley stay gripped? At what temperature does the weakest joint stop gripping? Ignore any effects of spinning.

> [!check]- Answer & Why  
> **Cold:** tightest $= 39.970 - 40.013 = -0.043$ mm. Loosest $= 39.986 - 40.002 = -0.016$ mm. It is an interference fit.
>
> **Growth over 70 °C:**
>
> - Hole: $23\times10^{-6}\times40\times70 = 0.064$ mm
> - Shaft: $12\times10^{-6}\times40\times70 = 0.034$ mm
>
> The clearance rises by about 0.031 mm.
>
> **Hot:** the extremes become about $-0.012$ mm and $+0.015$ mm. The tightest pair still grips, though less strongly. The loosest has a gap, so its pulley can slip.
>
> **Grip is lost** in the weakest joint when the growth difference reaches 0.016 mm:
>
> $$
> \Delta T = \frac{0.016}{11\times10^{-6}\times40} \approx 36\ ^\circ\text{C}
> $$
>
> That is about **56 °C**. The hole is in the faster-growing material, so heating loosens the joint. A design needs enough interference at its **hottest** temperature, without overstressing the parts when cold.

### Retention Anchors

**Core primitives**

- Clearance = hole − shaft.
- Tightest = smallest hole − largest shaft.
- Loosest = largest hole − smallest shaft.
- Growth $= \alpha D \Delta T$.

**Causal chain**

Hotter → stronger atomic swinging → wider average spacing → every dimension grows → the difference in growth changes the fit.

**Boundary conditions**

- **Same material, same temperature change:** the gap or overlap changes only by a tiny proportional amount, so the fit is essentially unchanged.
- **Same material, different temperatures:** the fit **can** change. A hot shaft in a cool housing tightens.
- **Parts that cannot expand freely:** blocked growth produces stress, so the free-growth rule alone is not enough.
- **Large interference:** it can permanently deform a ductile part or crack a brittle one.
- **Wide temperature ranges and plastics:** $\alpha$ can vary with temperature, and common plastics usually expand several times more than steel.

## Stack-Up: Small Errors Along a Chain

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

## Can the Process Hold It? Spread and Centering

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

## The Price of Precision

## The Price of Precision

### Advance Organizer

You can now ask whether a process can **hold** a limit, using capability and centering. This unit asks the question that comes first: **should the limit be that narrow at all?**

Four ideas you will lean on:

- **Costs the quote leaves out:** a price per part can omit finishing, inspection and rejects.
- **Casting:** metal shrinks as it freezes, which shifts dimensions and can leave hidden voids.
- **Forging and machining:** each route leaves its own surface and internal history.
- **Capability and centering:** compare the tolerance width with the process spread (the width nearly all parts fall across), then check the room to the nearest limit.

A **tolerance** is the permitted range of a dimension. A "tight" tolerance means a narrow range.

> [!question] Entry Prediction  
> A steel shaft cracked by fatigue at a step where its diameter changes, and the corner of the step is sharp. A manager proposes tightening the diameter tolerance from ±0.1 mm to ±0.01 mm "to improve quality".
>
> What happens to fatigue life and to cost? Commit to an answer before opening the next block.

> [!check]- Answer & Why  
> Expect **little or no gain in life, at a clearly higher cost**. The crack started because force flow crowds at a sharp notch. Holding the diameter ten times more closely leaves the corner just as sharp. A larger corner radius attacks the cause.

---

### Intuition to Formalism

#### Concrete: one shaft, different needs

A pump shaft carries a **bearing**: a ring-shaped part with balls inside that lets the shaft turn easily. Its inner ring is pushed onto a short length of shaft called the **bearing seat**, using an interference fit.

- If the seat is too small, the ring can spin on the shaft and wear it away.
- If the seat is too large, the hard ring is stretched too much and may crack.
- If the free end of the shaft is 0.3 mm long or short, perhaps nothing happens at all.

One part therefore has dimensions that deserve very different limits.

<!-- tapestry-visual:start id=ch06.it05.v1 -->
![Stepped shaft with a bearing on a highlighted seat, a rounded corner at the step and a loosely toleranced free end.](Attachments/ch06_it05_v1.jpg)
*Tight limits belong where function depends on them: the bearing seat, not the free end.*
<!-- tapestry-visual:end id=ch06.it05.v1 -->

#### Representational: what each route can hold

Some terms first:

- **Sand casting:** pouring metal into a mold of packed sand.
- **Investment casting:** casting in a fine shell mold built around a wax copy of the part.
- **As-cast** (or as-built, for printing): the surface is left as it came out, with no cutting.
- **Machining:** cutting metal away, for example by **turning**, where the part spins against a tool.
- **Grinding:** shaving very thin layers with a spinning abrasive wheel.
- **Lapping:** rubbing the surface against a plate with fine gritty paste.

| Route | Rough band it can hold | What sets the limit |
| --- | --- | --- |
| Sand casting, as-cast | ±0.5 to ±2 mm | Sand mold movement, shrinkage |
| Investment casting, as-cast | ±0.1 to ±0.3 mm | Shrinkage, pattern and shell variation |
| Metal 3D printing, as-built | ±0.1 to ±0.2 mm | Heating, cooling, warping from locked-in stress |
| Machining | ±0.02 to ±0.1 mm | Tool wear, bending under cutting force, heat |
| Grinding | ±0.005 to ±0.01 mm | Wheel wear, heat, measurement |
| Lapping | ±0.001 to ±0.002 mm | Measurement, temperature, operator time |

These are order-of-magnitude values for metal dimensions of a few tens of millimetres. They change with size, material and shop, so a real decision needs the shop's own measured spread. This is **achievable tolerance by process route**.

Routes are often chained. A casting is made with a little extra metal on one surface, that surface is machined, and perhaps one small band of it is then ground.

(svg_diagram) Cost rises steeply as the tolerance band narrows

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 370" role="img" aria-label="Schematic curve of relative cost rising steeply as tolerance tightens from plus or minus 1 millimetre to plus or minus 0.001 millimetre (svg_diagram)">  
 <title>Cost versus tolerance (svg_diagram)</title>  
 <rect x="0" y="0" width="660" height="370" fill="`#ffffff`" />  
 <line x1="70" y1="300" x2="620" y2="300" stroke="`#222222`" stroke-width="2" />  
 <line x1="70" y1="300" x2="70" y2="30" stroke="`#222222`" stroke-width="2" />  
 <polyline points="100,284 232,268 308,244 435,188 552,60" fill="none" stroke="`#1f5fbf`" stroke-width="3" />  
 <circle cx="100" cy="284" r="5" fill="`#1f5fbf`" />  
 <circle cx="232" cy="268" r="5" fill="`#1f5fbf`" />  
 <circle cx="308" cy="244" r="5" fill="`#1f5fbf`" />  
 <circle cx="435" cy="188" r="5" fill="`#1f5fbf`" />  
 <circle cx="552" cy="60" r="5" fill="`#1f5fbf`" />  
 <g font-family="sans-serif" font-size="13" fill="`#222222`" text-anchor="middle">  
 <text x="112" y="268">Sand casting</text>  
 <text x="205" y="247">Investment casting</text>  
 <text x="308" y="224">Machining</text>  
 <text x="408" y="170">Grinding</text>  
 <text x="513" y="55">Lapping</text>  
 <text x="100" y="320">±1</text>  
 <text x="260" y="320">±0.1</text>  
 <text x="420" y="320">±0.01</text>  
 <text x="580" y="320">±0.001</text>  
 <text x="345" y="345">Tolerance in mm (powers of ten; tighter to the right)</text>  
 <text x="345" y="364" fill="`#666666`">Schematic shape only, not price data</text>  
 </g>  
 <text x="30" y="165" font-family="sans-serif" font-size="13" fill="`#222222`" text-anchor="middle" transform="rotate(-90 30 165)">Relative cost per good part</text>  
</svg>

#### Abstract: the invariant rule

> **Function-driven tolerancing:** start from what the part must do, find the widest limits that still do it, and then choose a route whose spread fits inside those limits.

The direction matters: **function → limits → process**. Starting from "what is the best our grinder can do?" runs the logic backwards.

#### Worked example: a shaft in a sleeve

A shaft turns inside a sleeve, nominal size 40 mm. The sleeve's bore (its inside diameter) is already fixed at **40.020 to 40.050 mm**. The gap between them, the clearance, must be:

- at least **0.020 mm**, to leave room for oil, and
- at most **0.080 mm**, or the shaft wobbles.

**Step 1: find the largest shaft.** The gap is smallest when a large shaft meets the smallest bore. So the largest shaft is $40.020 - 0.020 = 40.000$ mm.

**Step 2: find the smallest shaft.** The gap is largest when a small shaft meets the largest bore. So the smallest shaft is $40.050 - 0.080 = 39.970$ mm.

The tolerance width is **0.030 mm**, and it came from the function.

**Step 3: test the routes.** Suppose the shop measures a spread of 0.12 mm for its turning and 0.012 mm for its grinding.

$$
\text{capability (turning)} = \frac{0.030}{0.12} = 0.25 \qquad \text{capability (grinding)} = \frac{0.030}{0.012} = 2.5
$$

Turning alone cannot hold it. Grinding can, provided it stays centred near 39.985 mm.

**Step 4: cost per good part.** A rejected part still cost money, so divide the spend per part by the fraction that is good. Assume rejects are scrapped.

| Route | Spend per part made | Good parts | Cost per good part |
| --- | --- | --- | --- |
| Turn, then check every part | $5 + $1 = $6.00 | 50 of 100 | $6.00 ÷ 0.50 = **$12.00** |
| Turn, grind, spot-check | $5 + $4 + $0.20 = $9.20 | about 100 of 100 | **$9.20** |

The route with more operations is cheaper here, because it stops throwing away half the parts.

**Step 5: resist over-tightening.** A drawing asking for ±0.002 mm (width 0.004) gives grinding a capability of $0.004 / 0.012 = 0.33$. You would now need lapping, say $12 more per part. The clearance already met its requirement, so the shaft works no better. On 5,000 shafts that is $60,000 for nothing the function can use.

#### Faded example: your turn

> [!question] Pin in a plate  
> A pin is pressed into a hole measuring **10.000 to 10.015 mm**. To stay put without splitting the plate, the interference (pin size minus hole size) must be **0.010 to 0.040 mm**. Grinding spread is 0.012 mm and machining spread is 0.05 mm.
>
> Find the pin limits, then choose a route.

> [!check]- Answer & Why
>
> - **Smallest pin:** it must still grip the largest hole, so $10.015 + 0.010 = 10.025$ mm.
> - **Largest pin:** it must not over-stretch around the smallest hole, so $10.000 + 0.040 = 10.040$ mm.
> - **Width:** 0.015 mm.
> - **Grinding:** $0.015 / 0.012 = 1.25$. It fits, with little room to drift. Aim at 10.0325 mm.
> - **Machining:** $0.015 / 0.05 = 0.3$. It does not fit.
>
> Each limit comes from the **worst pairing**: the pair most likely to come loose sets the minimum, and the pair most likely to overstress sets the maximum.

---

### First-Principles Mechanism & Misconceptions

#### Why does narrowing the band cost more?

**Cost escalation with tighter tolerance** has physical causes that pile up:

1. **Things bend.** Cutting force deflects the tool and part like springs, and they spring back afterwards. Smaller error needs lighter cuts and more passes, so more machine time.
2. **Things expand.** Steel grows about $12 \times 10^{-6}$ of its length per °C. A 40 mm shaft that is 20 °C too warm is oversize by $40 \times 12 \times 10^{-6} \times 20 \approx 0.010$ mm. That is more than twice the whole width of a ±0.002 limit.
3. **Tools wear.** The size drifts to one side, so tools must be adjusted or replaced more often.
4. **Measuring gets harder.** Measurement uncertainty must be small compared with the band. A common rule of thumb asks the gauge to resolve about a tenth of the width. Very narrow bands can need better instruments and temperature control.
5. **Rejects rise.** With the same spread, a narrower band means lower capability.
6. **New operations appear.** Past what one route can hold, you must add another, with its own setup, handling and lead time.

Cause 6 makes the real cost curve **step-like**. Tightening from ±0.5 to ±0.2 on a machined face may cost almost nothing. Tightening from ±0.05 to ±0.008 may force a move to grinding. The smooth line in the schematic hides those jumps.

#### Misconception: "Tighter tolerances always make a better product"

**Predict:** if every dimension on a drawing is made ten times tighter, the product must be at least somewhat better.

**Refute:**

- A dimension that affects nothing gains nothing, like the free end of the pump shaft.
- Tolerance controls **size**. It does not by itself give a rounder corner, a smoother surface, a tougher material or a part without voids.
- A **tight tolerance** is not the same as a **tight fit**. A very narrow band can be centred on the wrong size. A pin held precisely at too much interference will precisely overstress its plate.

**Repair:** a tolerance is good when it is **just narrow enough for the function**, correctly centred and actually held. For each limit, ask: *what goes wrong, physically, if a part lands just outside it?* If nobody can answer, the limit has not yet earned its cost. That is a reason to investigate, not to loosen it blindly, because an unrecorded reason (such as a dimension chain) may depend on it.

```mermaid
flowchart TD
    A["Pick one dimension"] --> B{"What fails if it is off?"}
    B -->|"Nothing known"| C["Check dimension chains and mating parts"]
    C -->|"Still nothing"| D["Use the route's ordinary band"]
    C -->|"Something depends on it"| E["Calculate limits from the worst pairing"]
    B -->|"Fit, seal, motion or assembly"| E
    E --> F{"Can the planned route hold them?"}
    F -->|"Yes, with centering"| G["Keep the route and verify"]
    F -->|"No"| H["Redesign to widen limits, or add a finishing step"]
    H --> I["Recount cost per good part"]
```

**Boundary condition:** some features truly need very narrow limits, such as fuel injector parts, precision bearings and measuring blocks. The rule is not "loose is better". It is "pay for precision where it does work".

---

### Contrasting Cases

| Case | Function at stake | Sensible choice | Why |
| --- | --- | --- | --- |
| Cast machine base, outer edge | None beyond fitting the floor space | Leave as-cast, ±1 mm or wider | Cutting it adds cost only |
| Same base, motor mounting face | Motor must sit in line with what it drives | Machine that face only | As-cast scatter is too large here |
| Printed metal valve body, sealing bore | Must seal without leaking | Print, then machine the bore (grind if needed) | As-built band is far too wide |
| **Non-example:** ±0.01 mm on every surface "for quality" | Not stated | Return to function | A limit chosen with no failure in mind is not function-driven |

Two connections are worth noticing.

**Printing does not remove per-part finishing.** If 1,000 printed valve bodies each need a machined bore, you pay for 1,000 bore operations. Printing also lacks the fast, repeated mold cycle that lets injection molding spread its tooling cost over huge quantities.

**Cutting a casting can reveal what freezing left behind.** Machining removes the outer skin and may open shrinkage pores in a thick section. A sealing face placed over a hot spot can pass its size check and still leak.

---

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> Name at least three physical or practical reasons why a narrower band costs more. Why can cost jump instead of rising smoothly?

> [!check]- Answer & Why  
> Any three of: bending under cutting force, thermal expansion, tool wear, harder measurement, more rejects, and added operations.
>
> Cost jumps because each route has a range it can hold. Once the limit passes that range, a whole new operation is needed, with its own setup, handling and time.

> [!question] 2. Discrimination  
> A cast gearbox cover has: (a) its outside width, (b) two holes for pins that locate the cover so the gears line up, and (c) oversize holes that bolts pass through freely. Which deserves the tightest limits, and why?

> [!check]- Answer & Why  
> **(b), the locating pin holes.** Their size and position decide whether the gears line up. The bolt holes are deliberately roomy, so small variation changes nothing. The outside width matters only if something must fit around it. "All holes are tight" is the trap: similar-looking features can do different jobs.

> [!question] 3. Novel transfer: a failure report  
> A hardened gear pressed onto a shaft split a few hours after assembly. The drawing requires 0.020 to 0.050 mm interference. Measurement shows 0.090 mm. The shaft had been turned, with a spread of about 0.10 mm, although grinding was specified. The inspection sheet has a tick beside "checked" and no recorded sizes.
>
> Judge the cause. Then judge two proposed fixes: "use a stronger steel" and "halve every tolerance on both parts". What evidence would you still want?

> [!check]- Answer & Why  
> **Leading explanation:** excess interference stretched the hard gear beyond what it could bear. Skipping grinding left a route that could not hold a 0.030 mm width (capability $0.030 / 0.10 = 0.3$). The deeper cause includes how an unfinished shaft got through: a tick records that someone acted, not that the size was within limits.
>
> **Stronger steel:** a poor first fix. Higher strength often comes with lower toughness, and the excess interference would remain.
>
> **Halve every tolerance:** adds cost across features unrelated to the split, and does nothing if the specified process is still skipped. Restore grinding and record measured seat sizes.
>
> **Still needed:** the fracture surface, to find the origin and confirm brittle fracture; a check for earlier cracks from hardening; the measured bore size; and the gear's hardness and material records.

> [!question] 4. Spiral link: crossover volume  
> A part can be machined from bar ($400 setup, $22 per part) or cast ($8,000 tooling, $6 per part). One face needs ±0.1 mm. Bar machining achieves this within its $22. The casting is sand cast and needs an extra $7 machining pass. Ignore any extra setup. How does the tolerance change the crossover quantity?

> [!check]- Answer & Why  
> **Without the tight face:**
>
> $$
> Q = \frac{8000 - 400}{22 - 6} = 475
> $$
>
> **With it:** the casting costs $6 + 7 = 13$ per part.
>
> $$
> Q = \frac{7600}{22 - 13} \approx 844.4
> $$
>
> Casting now wins from **845 parts**. The limit cut the saving per part from $16 to $9, so more parts are needed to repay the tooling. One tolerance note can reverse a process choice for an order of, say, 600 parts.

---

### Retention Anchors

**Primitives**

- **Cost escalation:** narrower band → slower work, better measurement, more rejects or extra operations.
- **Achievable tolerance by route:** cast or printed surfaces are wide, machined are narrower, ground and lapped are narrower still.
- **Function-driven tolerancing:** function → limits → process.

**Causal edges**

- Fit requirement + worst pairing → limits on size.
- Limits ÷ process spread → capability → rejects or an added operation.
- Added per-part finishing → different unit cost → possibly a different crossover quantity.

**Refuted misconceptions**

- "Tighter is always better." Precision with no job to do is only cost.
- "A tight tolerance means a tight fit." One is the width of the band, the other is the gap or overlap between parts.
- "A printed or cast part is finished when it comes out." Critical features may still need cutting, part by part.

## Process Verdicts: Screen, Cost, Then Stress-Test

## Process Verdicts: Screen, Cost, Then Stress-Test

### Advance Organizer

**Goal.** Given an unfamiliar part and a forecast of how many you need, you will reject the ways of making it that cannot work, price the rest, defend one choice, and state what would reverse it.

**What you bring:**

- **Diagnosing breaks:** match the evidence to a failure mechanism, and separate the root cause from the final trigger.
- **Finding flaws:** an inspection helps only if it can reliably see flaws well below the size that causes failure.
- **Price of precision:** tighter tolerances cost more, so each one should come from what the part has to do.

**Use this procedure** when choosing how to make a new part, or how to replace one that failed.

Two terms come first:

- A **route** is a process *plus* every finishing, heat-treatment and inspection step needed to deliver a usable part.
- A **must-meet** is a requirement that a route passes or fails. A low price cannot make up for a fail.

All prices and material values below are invented for practice. Look up real values for real parts.

> [!question] Entry Prediction  
> A pump lever cracked by fatigue (a crack that grew a little with each load cycle). You need 400 replacements. Four routes quote these unit costs:
>
> - A, sand-cast gray iron: $19
> - B, sand-cast ductile iron: $29
> - C, machined from steel bar: $36.50
> - D, 3D-printed steel: $91.25
>
> Which do you order? What would you need to know first?

> [!check]- Answer & Why  
> You cannot choose from price alone. Nothing here says whether any route survives the repeated load that broke the old lever. As the worked example shows, the $19 route fails that test. Its $10 saving on each of 400 parts would buy $4,000 worth of trouble: levers likely to break again.

### Conceptual Why + Worked Example

The order of the three steps matters.

1. **Screen.** Test every route against every must-meet (limits, geometry, tolerance). *Why first:* if you price first, a cheap number anchors you and tempts you to excuse a weak part.
2. **Cost-rank.** Price only the survivors at the forecast quantity. *Why second:* cost is a fair comparison only between parts that all do the job.
3. **Find flip conditions.** A **flip condition** is a specific change in an input that would change the winner. *Why last:* forecasts, loads and quotes are estimates, so you need to know how wrong they can be.

```mermaid
flowchart TD
    R["Write must-meets: limits, geometry, tolerance"] --> S{"Does the whole route pass every one?"}
    S -->|"No"| X["Reject this route"]
    S -->|"Yes"| C["Cost survivors at forecast quantity"]
    C --> K["Rank by unit cost"]
    K --> F["Find flip conditions"]
    F --> V["Verdict, reasons, and what reverses it"]
    S -->|"No route passes"| D["Redesign, or openly justify a changed requirement"]
    D --> R
```

#### Step 1: Write the must-meets, then screen

The lever carries a repeated nominal (average) stress of 50 MPa. A hole concentrates it by a factor of 2.5. The customer requires a 1.5 margin, so the needed fatigue strength is:

$$
50 \times 2.5 \times 1.5 = 187.5\text{ MPa}
$$

*Why multiply:* the crack starts where the stress peaks, not where it averages. Applying the full concentration factor to fatigue is a deliberately cautious simplification.

The other must-meets are:

- **Elongation** (percent stretch before breaking) of at least 5%, so an overload is more likely to bend the lever than snap it.
- **Shape:** the route can form the lever.
- **Bore:** 20.000 to 20.033 mm, with capability (tolerance width ÷ process spread) of at least 1.33.
- **Flaws:** the critical flaw size is at least twice the inspection's detection limit.

Every route reams the bore (a finishing cut that sizes a hole accurately), giving a centred spread of 0.020 mm. Capability is $0.033 / 0.020 = 1.65$.

| Must-meet | A: gray iron | B: ductile iron | C: machined bar | D: printed* |
| --- | --- | --- | --- | --- |
| Fatigue strength ≥ 187.5 MPa | 90 ✗ | 200 ✓ | 270 ✓ | 250 ✓ |
| Elongation ≥ 5% | 0.5% ✗ | 10% ✓ | 18% ✓ | 12% ✓ |
| Shape | ✓ | ✓ | ✓ | ✓ |
| Bore capability | 1.65 ✓ | 1.65 ✓ | 1.65 ✓ | 1.65 ✓ |
| Flaw size ÷ detection limit ≥ 2 | not checked | 4 ✓ | 5 ✓ | 3 ✓ |
| **Result** | **Reject** | Pass | Pass | Pass |

*D includes hot isostatic pressing (heat plus gas pressure to close internal pores) and machining of the highly stressed surfaces.

*Why use delivered-condition values:* surface roughness, pores and heat treatment change fatigue strength. A handbook value for a polished sample may not describe your part.

#### Step 2: Cost-rank the survivors

$$
\text{unit cost} = \frac{F}{q} + v
$$

Here $F$ is the fixed cost (tooling, setup, programming), $q$ is the quantity and $v$ is the variable cost per part. All finishing and inspection costs belong in these numbers.

| Survivor | $F$ | $v$ | Unit cost at $q = 400$ | Rank |
| --- | --- | --- | --- | --- |
| B | $6,000 | $14 | $15 + 14 =$ **$29** | 1 |
| C | $1,000 | $34 | $2.50 + 34 =$ **$36.50** | 2 |
| D | $500 | $90 | $1.25 + 90 =$ **$91.25** | 3 |

The provisional choice is **B**. It is not the cheapest quote; it is the cheapest route that passed.

<svg viewBox="0 0 640 390" xmlns="http://www.w3.org/2000/svg" role="img" style="max-width:100%;height:auto;font-family:sans-serif">  
<title>(svg_diagram) Unit cost against quantity: B and C cross at 250 parts</title>  
<text x="60" y="18" font-size="13" fill="currentColor">Unit cost vs. quantity (svg_diagram)</text>  
<line x1="60" y1="320" x2="520" y2="320" stroke="currentColor"/>  
<line x1="60" y1="30" x2="60" y2="320" stroke="currentColor"/>  
<g font-size="12" fill="currentColor">  
<text x="30" y="324">$0</text><text x=''24'' y=''179''>$50</text><text x="18" y="34">$100</text>  
<text x="50" y="338">100</text><text x="148" y="338">250</text><text x="247" y="338">400</text><text x="379" y="338">600</text><text x="508" y="338">800</text>  
<text x="250" y="358">Quantity (parts)</text>  
</g>  
<line x1="158.6" y1="100" x2="158.6" y2="320" stroke="currentColor" stroke-dasharray="3 4" opacity="0.6"/>  
<line x1="257.1" y1="100" x2="257.1" y2="320" stroke="currentColor" stroke-dasharray="8 4" opacity="0.6"/>  
<text x="100" y="94" font-size="12" fill="currentColor">crossover</text>  
<text x="264" y="112" font-size="12" fill="currentColor">forecast</text>  
<polyline fill="none" stroke="`#888888`" stroke-width="2" stroke-dasharray="6 4" points="60,177.9 92.9,216.6 125.7,235.9 158.6,247.5 191.4,255.2 257.1,264.9 322.9,270.7 388.6,274.6 520,279.4"/>  
<polyline fill="none" stroke="`#2563eb`" stroke-width="3" points="60,105.4 92.9,163.4 125.7,192.4 158.6,209.8 191.4,221.4 257.1,235.9 322.9,244.6 388.6,250.4 520,257.7"/>  
<polyline fill="none" stroke="`#d97706`" stroke-width="3" points="60,192.4 92.9,202.1 125.7,206.9 158.6,209.8 191.4,211.7 257.1,214.2 322.9,215.6 388.6,216.6 520,217.8"/>  
<polyline fill="none" stroke="`#7c3aed`" stroke-width="3" points="60,44.5 92.9,49.3 125.7,51.8 191.4,54.2 257.1,55.4 520,57.2"/>  
<circle cx="158.6" cy="209.8" r="5" fill="currentColor"/>  
<g font-size="13">  
<text x="528" y="61" fill="`#7c3aed`">D printed</text>  
<text x="528" y="221" fill="`#d97706`">C machined</text>  
<text x="528" y="260" fill="`#2563eb`">B ductile</text>  
<text x="528" y="286" fill="`#888888`">A rejected</text>  
</g>  
</svg>

#### Step 3: Find the flip conditions

To find where B and C tie, divide the extra tooling cost by the saving per part:

$$
q^* = \frac{6000 - 1000}{34 - 14} = 250
$$

Change one input at a time and keep the others fixed:

| Input | Now | B stops winning when… | Why C then wins |
| --- | --- | --- | --- |
| Total quantity | 400 | below 250 | too few parts to repay B's tooling |
| Nominal stress | 50 MPa | above 53.3 MPa | B **fails the screen**: $200 / (2.5 \times 1.5)$ |
| C's variable cost | $34 | below $26.50 | C becomes cheaper |
| B's fixed cost | $6,000 | above $9,000 | B becomes dearer |
| Deadline | open | B's tooling cannot be ready in time | B misses a new must-meet |

**Defended verdict:** Choose B. It passes every listed must-meet and costs least among survivors at 400 parts. Reconsider if quantity may fall below 250, or if stress may rise by even about 7%.

That second condition is the fragile one. Measure the real load before paying for tooling.

### Faded Example

> [!question] Complete the verdict  
> A freezer-door latch is slammed shut at −25 °C. You need 1,500.
>
> **Must-meets:** yield strength (stress at which permanent bending starts) ≥ 300 MPa; impact-test (Charpy) energy at −25 °C ≥ 20 J; pin-hole capability ≥ 1.33. All routes can form the shape, pass flaw inspection, and ream the hole to a capability of 1.67.
>
| Route | Yield | Impact at −25 °C | $F$ | $v$ |
| --- | --- | --- | --- | --- |
| P: cut from very hard wear plate | 1,100 MPa | 8 J | $600 | $12 |
| Q: investment casting (made in a ceramic mould), tempered | 450 MPa | 27 J | $9,000 | $11 |
| R: machined from tough steel bar | 380 MPa | 40 J | $1,500 | $19 |
>
> 1. P is rejected because ______.
> 2. Unit costs of the survivors: Q = ______, R = ______.
> 3. Winner: ______. The quantity crossover is ______.
> 4. One flip condition unrelated to cost: ______.

> [!check]- Answer & Why
>
> 1. P gives only 8 J against a required 20 J. It is by far the strongest, but **strong is not tough**: strength does not tell you how much energy it absorbs before breaking.
> 2. Q: $9000/1500 + 11 = \$17$. R: $1500/1500 + 19 = \$20$. (P would have been $12.40, the cheapest.)
> 3. Q wins. $q^* = (9000 - 1500)/(19 - 11) = 937.5$, so R is cheaper up to 937 parts and Q from 938.
> 4. If colder service or batch testing shows Q below 20 J at the real temperature, Q is rejected. R wins if it still passes at that temperature.

### Boundary Conditions & Failure Modes

**The list is incomplete.** Passing means "not rejected by these tests", not "proven safe". A completed checklist cannot test a requirement nobody wrote down, such as corrosion by cleaning chemicals.

**The values are for the wrong condition.** Screen welds with welded-joint values, printed parts in their build direction and surface state, and castings with realistic porosity.

**The cost line has steps.** A mould or pattern that wears out adds another fixed cost. Extra machines add capacity, but do not by themselves lower cost per part.

**Volume is assumed to rescue every process.** It does not. Printing has little tooling cost to spread, and each part still needs its machine time. At 10,000 levers, D costs $90.05 and B costs $14.60. Injection moulding, by contrast, spreads an expensive mould over many fast cycles.

**One route beats another on both $F$ and $v$.** There is no positive crossover; the route with both lower costs is cheaper at every quantity.

**The costs are nearly tied.** If the gap is smaller than the uncertainty in the quotes, call it a tie. Decide using a stated reason such as lead time or risk of design change.

**Nothing survives.** Redesign (for example, use a smoother transition to reduce stress concentration), or justify a changed requirement openly. Never relax one silently to rescue a favourite.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted: a fluid manifold  
> You need 30 metal manifolds (blocks that distribute fluid), each with **curved internal channels**. Required fatigue strength is 120 MPa. All routes meet the sealing-face tolerance and flaw-inspection requirements.
>
| Route | Fatigue strength | $F$ | $v$ |
| --- | --- | --- | --- |
| X: machined from a solid block | 260 MPa | $500 | $40 |
| Y: printed, pressed and face-machined | 180 MPa | $800 | $220 |
| Z: cast with a disposable core, then machined | 140 MPa | $12,000 | $60 |
>
> Give the verdict and two flip conditions.

> [!check]- Answer & Why  
> **Screen:** X is rejected on geometry. Cutting tools cannot make these curved channels inside one solid block. Its strength and low price do not matter.
>
> **Cost:** Y is $800/30 + 220 = \$246.67$. Z is $12000/30 + 60 = \$460$.
>
> **Verdict:** Y.
>
> **Flip 1, quantity:** $q^* = (12000 - 800)/(220 - 60) = 70$. They tie at 70, and Z wins above it.
>
> **Flip 2, limit:** if required fatigue strength rises above 140 MPa, Z fails, so Y stays the choice at any quantity. Above 180 MPa, Y fails too; X still cannot make the shape, so you must redesign or find another route.

> [!question] Transfer: the cheaper bracket that cracked  
> A team replaced a machined bracket with a welded one to save money. Nominal stress at the critical spot is 40 MPa, and the required margin is 1.5.
>
> - The team screened the weld using the **steel plate's** fatigue strength of 200 MPa.
> - The **welded joint's** fatigue strength is 55 MPa. This already includes the effect of the weld toe (where weld meets plate).
> - The machined design had a stress concentration factor of 2.0 and fatigue strength of 200 MPa.
> - The weld passed a visual check when new. Months later it broke. Curved ridge lines spread from the weld toe across most of the surface, ending in a rough patch.
>
> What happened, where did the procedure fail, and what flip condition should have been recorded?

> [!check]- Answer & Why  
> **Mechanism:** the ridge lines point to fatigue, with a crack starting at the toe and growing in steps. The rough patch is consistent with the final sudden fracture.
>
> **Screen error:** the joint needs $40 \times 1.5 = 60$ MPa but has 55 MPa, so it fails. Do not apply a toe concentration factor again, because the joint value includes it. The machined design needs $40 \times 2.0 \times 1.5 = 120$ MPa and has 200 MPa, so it passes.
>
> **Cause versus trigger:** the likely root cause is that a plate value was used to approve a welded joint. The trigger was the last load on the weakened section. A visual check at delivery could not show that the joint would survive repeated loading.
>
> **Still to confirm:** examine the origin for a starting flaw and measure the actual service stress.
>
> **Flip condition:** welding can pass this fatigue test only if the stress at the toe is no more than $55/1.5 \approx 36.7$ MPa, or if a changed and tested joint reaches at least 60 MPa at 40 MPa stress. Then screen the other must-meets and compare costs again.

### Retention Anchors

**Decision triggers**

- "Which process should we use?" → write the must-meets before reading prices.
- "It's cheaper if we switch" → screen the new route in its delivered condition.
- "The forecast is about $q$" → calculate the crossover and see how close it is.

**Invariants**

- A failed must-meet cannot be bought back with savings.
- Cost ranking applies only to survivors, at a stated quantity.
- A complete verdict has a choice, reasons and flip conditions.

**Error traps**

- Picking the lowest unit cost before screening.
- Treating the strongest material as the toughest.
- Expecting printing costs to fall with volume the way moulding costs do.
- Reading "passed our list" as "cannot fail".

## Chapter 6 Synthesis: No Two Parts Alike: Tolerances, Fits and Capability

The chapter in one line: **parts vary, so decide what the job needs, set limits, check that the process can hold them, and then count the cost.**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Process events never repeat exactly"] --> B["Parts vary: each process has a middle and a spread"]
    F["Job the assembly must do"] --> C["Allowed clearance, overlap or gap"]
    T["Temperature change and material"] -->|"growth changes the fit"| C
    C --> S["Check worst pairing or stack-up"]
    S --> L["Limits on each part (tolerance)"]
    B --> P["Capability and centering"]
    L --> P
    P --> R["Reject share: rework or scrap"]
    L --> M["Judge each reading as R ± u"]
    U["Measurement uncertainty u"] --> M
    M --> V1["Pass, fail or cannot judge"]
    L -->|"narrower band"| K["Slower work, better gauges, extra operations"]
    R --> Q["Cost at a stated quantity"]
    K --> Q
    N["Must-meet screen"] -->|"only survivors are priced"| Q
    Q --> D["Verdict: choice, reasons, flip conditions"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when you ask… | Use B when you ask… | What goes wrong if you mix them up |
| --- | --- | --- | --- |
| **A:** Tolerance **B:** Uncertainty $\pm u$ | "How much may the part vary?" | "How well do I know this part's size?" | You pass a part whose range crosses a limit. |
| **A:** Tolerance **B:** Clearance | "How wide is one part's allowed band?" | "What is the gap between two mating parts?" | You tighten a band when you needed to move a nominal size. |
| **A:** Tolerance width **B:** Process spread | "What does the design allow?" | "What does the process actually produce?" | You write limits the process cannot hold. |
| **A:** Capability **B:** Centering | "Can the spread fit inside the limits at all?" | "Is the spread placed so that it does fit?" | You re-aim a process that is too wide, or replace one that only needed re-aiming. |
| **A:** Worst-case stack **B:** Likelihood of that extreme | "Can a bad combination happen?" | "How often should I expect trouble?" | You read "rare" as "impossible". |
| **A:** Same temperature change **B:** Temperature difference | Both parts are the same material and warm equally: the fit barely changes. | One part runs hotter: the fit can change a lot. | You assume "both steel" always means "no problem". |
| **A:** Must-meet screen **B:** Cost ranking | "Is this route acceptable at all?" | "Which acceptable route is cheapest at quantity $q$?" | Savings are used to excuse a failed requirement. |
| **A:** In tolerance **B:** Sound | "Is the measured size within limits?" | "Is it free of cracks and tough enough?" | A correctly sized but cracked part goes into service. |

### Interleaved Practice Set

Try each one on paper before opening the answer.

> [!question] 1. The bearing that seizes after warm-up  
> A steel shaft runs in a steel housing bore.
>
> - Bore limits: 20.00 to 20.04 mm
> - Shaft limits: 19.95 to 19.98 mm
>
> One shaft reads 19.979 mm with $u = 0.003$ mm. In service, the shaft runs 100 °C hotter than the housing. Take $\alpha = 12 \times 10^{-6}$ per °C, and assume free expansion.
>
> (a) Can you pass this shaft?  
> (b) What is the tightest clearance cold, and then hot?

> [!check]- Answer & Why  
> **(a) It cannot be judged.** The range is 19.976 to 19.982 mm, which crosses the upper limit of 19.98 mm. Measure it with a better method, or follow the agreed rule for doubtful parts.
>
> **(b)** Cold: $20.00 - 19.98 = 0.02$ mm clearance.
>
> Shaft growth: $12 \times 10^{-6} \times 20 \times 100 = 0.024$ mm.
>
> Hot: $0.02 - 0.024 = -0.004$ mm. The tightest pairing now **overlaps**.
>
> **Why:** the two parts are the same material but not at the same temperature. Every shaft can be within limits and the design can still fail when hot.

> [!question] 2. Every part passed, but it will not go in  
> A slot holds two spacers and one plate. All sizes are in mm.
>
| Part | Size |
| --- | --- |
| Slot | 30.00 ± 0.10 |
| Spacer (×2) | 10.00 ± 0.05 |
| Plate | 9.80 ± 0.05 |
>
> The job works with any leftover gap from 0 to 0.60 mm.
>
> (a) Find the worst-case gap range.  
> (b) A colleague suggests tightening the slot to ±0.04. The slot process currently spreads over 0.12 mm. Is that a good fix?  
> (c) Find a cheaper fix.

> [!check]- Answer & Why  
> **(a)** Nominal gap: $30.00 - 10.00 - 10.00 - 9.80 = 0.20$ mm.
>
> All the tolerances add: $0.10 + 0.05 + 0.05 + 0.05 = 0.25$ mm either side. The gap runs from **−0.05 to 0.45 mm**, so some sets will not assemble.
>
> **(b)** On paper it works, giving 0.01 to 0.39 mm. In the workshop, capability is $0.08 \div 0.12 \approx 0.67$. The spread is wider than the band, so re-aiming cannot remove the rejects. You would need a better process or an added operation.
>
> **(c)** Change the plate's nominal size to **9.70 ± 0.05**. The gap becomes 0.05 to 0.55 mm, inside the allowed 0 to 0.60 mm, with no tighter tolerance anywhere.
>
> **Why:** the problem was where the gap was centred. The job had room for a larger gap, so precision was not the only answer. This assumes the thinner plate still does its own job.

> [!question] 3. A good process making bad pins  
> Pins must measure 9.95 to 10.05 mm. A lathe produces them from about 10.00 to 10.06 mm, centred on 10.03 mm. Tool wear slowly makes the pins **larger**.
>
> (a) Is the problem capability or centering?  
> (b) What happens to the rejected pins?  
> (c) Where would you aim the lathe?

> [!check]- Answer & Why  
> **(a) Centering.** Capability is $0.10 \div 0.06 \approx 1.67$, so the spread can fit. The room to the upper limit is only 0.02 mm, less than half the spread (0.03 mm).
>
> **(b)** They are outside sizes that are too big, so they can usually be **reworked** by removing more metal.
>
> **(c)** Aim **slightly below the middle**, for example at 9.99 mm. The pins then run from 9.96 to 10.02 mm, leaving more room for the upward drift. Keep checking, and reset before the upper edge reaches 10.05 mm.
>
> **Why:** a one-sided drift uses up margin on one side, so give that side more of it.

> [!question] 4. The cheap casting  
> A part has one bore that needs ±0.02 mm. Both routes below pass the strength and drop tests as delivered. The forecast is 900 parts.
>
| Route | Fixed cost | Cost per part | Bore as made |
| --- | --- | --- | --- |
| Cast | $6,000 | $2.00 | ±0.20 mm |
| Machine from bar | $500 | $9.00 | holds ±0.02 mm |
>
> Boring a casting to size costs $1.50 per part, with no extra fixed cost. Which route do you choose?

> [!check]- Answer & Why  
> **Screen first.** The casting as made fails the bore requirement. "Cast, then bore" passes, at $3.50 per part.
>
> **Cost at 900 parts:**
>
> - Cast and bore: $6000 + 3.50 \times 900 = \$9{,}150$
> - Machine: $500 + 9 \times 900 = \$8{,}600$
>
> **Verdict: machine from bar.**
>
> **Flip condition:** $500 + 9q = 6000 + 3.5q$ gives $q = 1000$. Above 1,000 parts, casting plus boring is cheaper. The forecast is only 100 short, so check how reliable it is.
>
> **Why:** leaving out the boring would price casting at $7,800 and pick the wrong route.

### Novel Transfer Challenge

> [!question] The drawer that jams only in the afternoon  
> A workshop fits moulded plastic drawers into steel cabinets. Both are made and checked at 25 °C.
>
> - Cabinet opening: 301.5 ± 0.3 mm
> - Drawer width: 300.0 ± 0.4 mm
>
> The cabinets are used in a shed that reaches 55 °C. Take $\alpha$ as $80 \times 10^{-6}$ per °C for this plastic and $12 \times 10^{-6}$ per °C for the steel. Assume free expansion.
>
> Customers report jamming. A sample of drawers measures from 300.0 to 300.8 mm, centred on 300.4 mm. The maker proposes buying a more expensive steel cabinet with a tighter opening tolerance.
>
> (a) Would drawers made within limits jam?  
> (b) What is causing the jamming?  
> (c) Judge the proposal and suggest a plan.

> [!check]- Answer & Why  
> **(a) No.** The tightest cold clearance is $301.2 - 300.4 = 0.8$ mm.
>
> - Drawer growth: $80 \times 10^{-6} \times 300 \times 30 = 0.72$ mm
> - Opening growth: $12 \times 10^{-6} \times 301.5 \times 30 \approx 0.11$ mm
> - Clearance lost: about 0.61 mm
>
> The tightest hot clearance is about **+0.19 mm**, so the design still has a gap.
>
> **(b) The drawers are off centre.** Their middle sits on the upper limit, so about half are too wide if the spread is roughly even. The widest drawer in the smallest opening has $301.2 - 300.8 = 0.4$ mm cold. Hot, this becomes about **−0.21 mm**, so it jams. Heat reveals the fault, and the oversize drawers make it harmful.
>
> **(c) The proposal targets the wrong part.** No evidence shows that the cabinets are out of limits. It also adds cost without moving the drawers back inside their limits.
>
> A better plan:
>
> 1. Measure some openings to confirm they are within limits.
> 2. Re-centre the drawer process on 300.0 mm.
> 3. Treat this as only a first step. Capability is $0.8 \div 0.8 = 1.0$, so there is **no margin** for drift or for larger batches. Reduce the spread too.
> 4. Sort the existing oversize drawers, and trim them if their design allows rework.
> 5. Test a tight pairing at 55 °C with a loaded drawer.
>
> **Flip conditions:** revisit the design if the shed gets hotter, the openings measure undersize, loading bends the drawer sides, or the spread cannot be reduced. In those cases, a smaller drawer nominal size may be the next option to check.


# Holes in the Cheese: How Process Disasters Happen

## Bhopal: The Night the Safeguards Were Down

## Bhopal: The Night the Safeguards Were Down

### Advance Organizer

So far you have studied how things break: overload, cracks, fatigue and corrosion. This chapter asks a wider question. **When something dangerous is held in a tank or pipe, what has to go wrong before people get hurt?**

*From What Is Stored and What Lets It Out:* a failure is stored energy or a harmful substance getting out because something lets it out.

This unit adds three ideas:

| New term | Plain meaning |
| --- | --- |
| **Hazard** | Something that can cause harm if it gets loose, such as stored energy or a toxic substance |
| **Barrier** (safeguard) | Something that, when it works, stops a release from starting, holds or destroys what escapes, or reduces the harm |
| **Several barriers failing together** | Harm gets through because every safeguard in its path was missing, switched off or too weak |

> [!question] Entry Prediction  
> A plant stores a toxic liquid. It has four pieces of safety equipment around the tank. One night, a cloud of the substance reaches the neighbouring homes.
>
> Which do you expect: (a) one piece of equipment failed, (b) one worker made a mistake, or (c) several things were already not working? Commit to one and say why.

> [!check]- Answer & Why  
> At Bhopal the answer was (c). If even one capable safeguard is enough to stop a release, then a release that reaches people means none of them did its job. A worker's mistake can *start* trouble, but it does not explain why nothing stopped it afterwards.

### Intuition to Formalism (Concreteness Fading)

#### The concrete scene

Shortly after midnight on 3 December 1984, at a Union Carbide India pesticide plant in Bhopal, a storage tank (Tank 610) held roughly 40 tonnes of **methyl isocyanate (MIC)**. MIC is a highly toxic liquid used to make pesticide. It boils at about 39 °C, and it reacts with water, giving off heat.

Water got into the tank. How it got in is still disputed: investigators in India pointed to water used in pipe cleaning, while Union Carbide argued it was deliberate sabotage.

What followed was a runaway reaction. Heat sped up the reaction, which released more heat. The liquid boiled and pressure climbed. A **relief valve** (a valve that opens at high pressure so the tank does not burst) opened and sent gas into a vent pipe. Tens of tonnes escaped.

The plant had equipment meant for trouble like this:

- **Refrigeration**, to keep the MIC cold. It had been shut off months earlier.
- A **scrubber**, a tower that washes gas with caustic soda solution to destroy it. It was on standby, not running as needed.
- A **flare**, a tall pipe with a flame to burn off gas. It was disconnected, because a corroded length of pipe had been removed and not replaced.
- A **water spray**, to knock gas out of the air. It was used, but it reached only about 15 m, while the gas left at about 33 m.

<!-- tapestry-visual:start id=ch07.it01.v1 -->
![Schematic of a toxic storage tank with refrigeration off, scrubber idle, flare pipe missing a section, and water spray falling well short of the gas leaving a tall stack and drifting toward homes.](Attachments/ch07_it01_v1.jpg)
*One hazard, four safeguards, none able to stop the release. Simplified schematic, not a survey drawing.*
<!-- tapestry-visual:end id=ch07.it01.v1 -->

In the picture, start at the **tank holding MIC** and trace outward. At each labelled safeguard, ask: *what should have happened here?*

The spray shows the problem in numbers:

$$
\text{shortfall} = 33\text{ m} - 15\text{ m} = 18\text{ m}
$$

The water reached less than half ($15/33 \approx 45\%$) of the release height. It was switched on and still could not touch the gas where it came out.

#### The same scene as a path

```mermaid
flowchart TD
    W["Water gets in<br/>(route disputed)"] --> T["Tank 610<br/>MIC heats and boils"]
    R["Refrigeration<br/>SHUT OFF"] -. "should slow the heating" .-> T
    T --> V["Relief valve opens<br/>gas enters vent pipe"]
    V --> O["Gas escapes<br/>about 33 m up"]
    S["Scrubber<br/>ON STANDBY"] -. "should destroy gas" .-> V
    F["Flare<br/>DISCONNECTED"] -. "should burn gas" .-> V
    D["Water spray<br/>TOO LOW"] -. "should knock gas down" .-> O
    O --> N["Neighbours breathe it"]
    A["Public warning<br/>BRIEF AND UNCLEAR"] -. "should cut exposure time" .-> N
```

The last box adds a safeguard that is easy to overlook. Warning the neighbours cannot stop any gas, but it can shorten how long people breathe it. Accounts report that the public siren sounded only briefly and that residents had little idea what to do.

MIC vapour is heavier than air, so on that cold night it settled into the streets. Authorities in Madhya Pradesh have confirmed 3,787 deaths linked to the release. Other estimates, counting later deaths, are 15,000 or more, and hundreds of thousands of people were exposed.

#### The abstract rule

> **Trace from the hazard outward. Harm reaches people when every barrier on the path fails to stop it or to limit it enough.**

A barrier counts only if the answer to all three questions is yes:

1. **Is it in service?** Switched on, connected and not broken.
2. **Is it able?** Big enough, strong enough, reaching far enough.
3. **Is it in time?** It acts before the harm is done.

### First-Principles Mechanism & Misconceptions

#### Why equipment has different jobs

| Safeguard | Job | State that night | What a working one could offer |
| --- | --- | --- | --- |
| Keeping water out | **Prevent** | Failed (how is disputed) | No water, no runaway from this cause |
| Refrigeration | **Prevent** or slow | Shut off | A slower reaction and more time to respond `[Inference: how much is debated]` |
| Scrubber | **Contain** (destroy before escape) | On standby, and sized for much smaller flows | Less gas released |
| Flare | **Contain** (burn before escape) | Disconnected | Less gas released |
| Water spray | **Reduce** | Too low | Some gas knocked down, *if it could reach* |
| Public warning | **Reduce** | Brief and unclear | Less time breathing the gas |

The logic is about position. Barriers nearer the start act on a small problem. Once the reaction has run away, later barriers face tonnes of fast-moving gas.

**Boundary condition:** "switched on" is not the same as "enough". The scrubber and flare were not designed for a release this large. Repairing them might have made the disaster smaller without stopping it. Say "prevented" only when the barrier could have handled the whole demand.

The relief valve is a useful puzzle. It **worked**: it protected the tank from bursting. But it did so by sending gas down the vent pipe, where the next safeguards were supposed to deal with it. A device can be a barrier against one kind of release and the route for another.

#### Misconception: "A disaster has one cause, usually the last person who touched something"

> [!question] Predict  
> Suppose the worker blamed for letting water in had stayed home that night, but every piece of equipment stayed as it was. Is the plant now safe?

> [!check]- Answer & Why  
> No. It might have avoided *that* night's starting event. The tank would still hold a large amount of MIC with refrigeration off, the flare disconnected, the scrubber on standby and a spray that cannot reach. Any other way of starting a runaway would meet the same open path.

**Refute:** Run the same test in reverse. Keep the water, but restore capable safeguards. The outcome changes: the release is stopped or made smaller. So the starting event cannot be the whole cause.

**Repair:** Ask two separate questions. *What started it?* and *why did nothing stop it?* The second usually leads to decisions about maintenance, cost, design and staffing that were made long before that night.

#### Misconception: "A completed safety checklist prevents catastrophe"

At Bhopal, the refrigeration unit, scrubber, flare and spray all physically existed. A checklist asking "is it installed?" could tick every one.

A tick does not cool a tank or burn gas. A checklist can help people find a dead safeguard, but only if it asks the three questions (in service, able, in time) **and** someone then fixes what it finds.

### Contrasting Cases

#### Worked example: an ammonia cold store (invented)

A pipe joint leaks ammonia, a toxic gas, at **10 kg per minute**. The design has:

- a gas detector that shuts a supply valve, but the detector has been removed for replacement;
- a fan that draws gas through a water scrubber rated for **2 kg per minute**, running;
- a site alarm and evacuation, working.

**Step 1: name the hazard.** Toxic ammonia under pressure. *Why first:* without knowing what can get loose, you cannot say what a safeguard is for.

**Step 2: walk outward and give each barrier a job.** The detector and valve limit how much leaks. The scrubber contains. The alarm reduces exposure. *Why:* the job tells you what "working" must mean.

**Step 3: apply the three questions.** The detector is not in service. The scrubber is in service but not able: it handles at most $2/10 = 20\%$, so about $10 - 2 = 8$ kg per minute gets past. The alarm works. *Why:* "running" alone would have hidden the 80% shortfall.

**Step 4: judge.** People on site may escape thanks to the alarm, but the release is largely unchecked. Restoring the detector and valve matters most, because it cuts the leak at its source.

#### Faded example: your turn

> [!question] Same ammonia plant, new night  
> The detector and valve now work and stop the leak after 3 minutes, at 10 kg per minute. The scrubber still takes up to 2 kg per minute. Assume it treats that much for all 3 minutes. How much ammonia gets past it, and which barrier made the biggest difference compared with a 30-minute leak?

> [!check]- Answer & Why  
> Leaked: $10 \times 3 = 30$ kg. Treated: $2 \times 3 = 6$ kg. Past the scrubber: **24 kg**.
>
> Over 30 minutes, $(10 - 2) \times 30 = 240$ kg would get past. The detector and valve cut this to a tenth, because they limit how long the source feeds the release. The scrubber still cannot keep up, so the alarm is still needed.

#### Side by side

|  | **Case A: Bhopal** | **Case B: one barrier holds** (invented) | **Non-example: paper only** |
| --- | --- | --- | --- |
| Situation | Runaway in a toxic tank | Same kind of runaway; refrigeration off | A signed sheet reads "scrubber: present" |
| Safeguards | None stops the release | A running, large enough scrubber destroys the gas | The sheet touches no gas |
| Result | Public catastrophe | No public harm, but a serious warning | No protection shown |
| Lesson | Several barriers failed together | One failed barrier need not mean disaster | A record *about* a barrier is not the barrier |

Case B should not be filed as "nothing happened". One safeguard was already gone, and only the next one stood between the reaction and the neighbours.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, define *hazard* and *barrier*. Then trace Bhopal from the tank outward, naming at least four safeguards and what was wrong with each.

> [!check]- Answer & Why  
> A hazard can cause harm if it gets loose. A barrier, when working, prevents the release, contains it or reduces the harm.
>
> Refrigeration was shut off; the scrubber was on standby and undersized for the flow; the flare was disconnected; the water spray could not reach the release height; the public warning was brief and unclear. The order matters because each one is a further chance to stop or shrink what the earlier ones let through.

> [!question] 2. Discrimination  
> A tank holds a flammable solvent. Which of these are barriers against a spill spreading and catching fire?  
> (a) a low wall around the tank that can hold its whole contents  
> (b) a framed safety policy in the office  
> (c) the same kind of wall, with its drain valve left open  
> (d) a rule that bans flames and sparks near the tank, followed and checked on site

> [!check]- Answer & Why  
> **(a)** is a barrier: it physically contains the liquid. **(d)** is one too: it works through people's actions, and it removes the ignition part of the fire triangle. **(b)** acts on nothing at the hazard. **(c)** looks like a barrier but fails "in service", since liquid runs out through the drain.

> [!question] 3. Novel transfer (invented accident report)  
> "A solvent tank overfilled. The high-level alarm had been silenced for weeks. The drain valve in the surrounding wall was open. The foam system for smothering fires had its pump away for repair. A spark from a nearby vehicle lit the vapour. **Cause: the operator failed to watch the level.**"
>
> Judge the stated cause. Identify the hazard, the failed barriers and their jobs. A manager proposes building the tank from a stronger steel. Would that help?

> [!check]- Answer & Why  
> **Hazard:** a large quantity of flammable liquid and its vapour.
>
> **Barriers:** level alarm (prevent overfill), surrounding wall (contain the spill), control of vehicles and other ignition sources (prevent fire), foam (reduce the fire). Each was silenced, open, absent or ineffective.
>
> **Stated cause:** the operator may have missed the level, but that explains only the start. It does not explain the open drain, the missing pump or the spark near vapour. Blaming the operator alone leaves those gaps for the next shift.
>
> **Stronger steel:** no. The tank did not break; it overflowed. Also, stronger is not automatically tougher, and higher strength can raise susceptibility to some cracking, such as hydrogen embrittlement. Match the fix to the gap.

> [!question] 4. Spiral link  
> At Bhopal, what was stored, and what let it out? Where does corrosion, from earlier in the course, appear in the story?

> [!check]- Answer & Why  
> **Stored:** a large amount of toxic liquid that could also release heat by reacting. **Let out by:** water starting a runaway reaction, which boiled the liquid, raised the pressure and opened the relief valve onto a path with no capable safeguard.
>
> **Corrosion** removed a barrier: the damaged flare pipe was taken out and not replaced. So a material failure need not release anything itself to matter. It can disable the thing that should have caught a release.

### Retention Anchors

**Primitives**

- **Hazard:** what can cause harm if it gets loose.
- **Barrier:** what can prevent, contain or reduce, when it works.
- **Barrier test:** in service? able? in time?

**Causal edges**

- Starting event + hazard → release begins.
- Each barrier that fails → the release travels further or stays larger.
- Every barrier on the path fails to stop or limit it → harm reaches people.

**Refuted**

- "One cause, the last person who touched it." → Ask what started it *and* why nothing stopped it.
- "It was on the checklist, so we were protected." → Present is not the same as working.
- "The equipment was on, so it was enough." → A 15 m spray cannot reach gas at 33 m.

**Next:** you will turn this walk outward into a single picture, and sort safeguard failures by when and how they arose.

## Swiss Cheese: Active Errors and Latent Holes

## Swiss Cheese: Active Errors and Latent Holes

**Refresher:** at Bhopal in December 1984, water got into a tank of methyl isocyanate (MIC, a highly toxic liquid), a runaway reaction followed, and safeguards that could have limited the gas release were switched off, out of service or too weak for the job.

### Advance Organizer

You can already explain how a *part* fails: a crack grows, a wall corrodes thin, a steel turns brittle. This chapter asks how a whole *plant* fails when it has several safeguards meant to stop exactly that.

The problem this unit solves is that accident reports are often tempted to stop at "operator error". You need a way to sort all the causes, including the quiet ones that were in place long before the bad day. Next comes Piper Alpha, where you will use this lens on an offshore oil and gas platform.

> [!question] Entry Prediction  
> A fire starts at a tank of solvent (a liquid used to dissolve things, here one that gives off flammable vapor). The report says: "Caused by the operator leaving a filling job unattended."
>
> You replace him with your most careful worker and change nothing else. **Is the plant now safe from this fire?** Commit to yes or no, with one reason.

> [!check]- Answer & Why  
> **No.** Leaving the job was only one of several things that had to be true at once. The others are still there, waiting for the next interruption, illness or honest mistake. If you answered yes because careful people do not walk away, keep that reason in mind as you read on.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one night at the solvent tank

At 2 a.m. an operator starts pumping solvent into a storage tank. He is the only person on shift, because last year the night crew was cut from two to one. A problem elsewhere calls him away. He has left filling jobs like this before, and the high-level alarm always called him back.

Tonight the alarm's float (the part that rises with the liquid and triggers the alarm) is stuck. It has been stuck for three weeks, and the repair keeps being put off.

The tank overflows. It sits inside a **bund**, a low wall built to hold spills, but months ago someone cut a hole through that wall for a pipe and never sealed it. Solvent runs out through the gap to a pump whose ordinary electric motor can spark. The site should have had a motor built so that it cannot ignite vapor, but the cheaper one was bought years ago.

Fuel, air and a spark complete the fire triangle.

#### Representational: slices with holes

Picture each safeguard as a slice of Swiss cheese standing between the hazard and the harm. A hole is any way that safeguard fails to do its job.

<!-- tapestry-visual:start id=ch07.it02.v1 -->
![Four separated slices of holed cheese between a tank and a worker. One arrow passes through aligned holes in all four slices, while another is stopped by a solid part of the third slice. Some holes are shown shifting and changing size.](Attachments/ch07_it02_v1.jpg)
*The hazard gets through only where every slice has a hole on the same path at the same moment.*
<!-- tapestry-visual:end id=ch07.it02.v1 -->

**How the picture maps:** the tank side is the **hazard**, each slice is a **barrier (safeguard)**, each hole is a weakness in it, and the arrow that gets all the way through is the accident. This picture is the **Swiss cheese model**, developed by the psychologist James Reason from around 1990.

**Where the analogy breaks:** you can see holes in cheese, but you usually cannot see them in a safeguard. The drawing is also a frozen instant, while real holes open, close and change size. And real safeguards do not always act in a neat left-to-right order.

#### Worked example: sorting the causes

Reason split the things that make holes into two kinds.

- An **active failure** is an unsafe act by someone in direct contact with the system, such as a slip, a forgotten step or a rule broken. Its effect is felt almost at once.
- A **latent condition** is a weakness built in, or allowed to develop, earlier. It can come from design, purchasing, staffing, building or repair decisions, and it lies quiet until circumstances expose it.

**Step 1. Name the hazard and the harm.** Flammable solvent; fire. *Why first:* you cannot identify a safeguard until you know what it guards against.

**Step 2. List the slices.** Operator watching, level alarm, bund, spark-proof motor. *Why:* every hole must belong to some safeguard.

**Step 3. For each hole, ask "was it already there before tonight's events began?"** *Why:* timing separates a waiting weakness from a front-line act.

| Slice | Hole | When it opened | Sort |
| --- | --- | --- | --- |
| Operator watching | Left the filling job | Tonight | Active failure |
| Level alarm | Float stuck, repair delayed | 3 weeks ago | Latent condition |
| Bund wall | Unsealed pipe hole | Months ago | Latent condition |
| Motor | Can ignite vapor | Years ago | Latent condition |

**Step 4. Check the alignment.** All four holes were open together at 2 a.m. *Why it matters:* any three of them, without the fourth, would not have produced this fire.

**Step 5. Close one hole in your head.** A working alarm brings him back. A sealed bund keeps the liquid away from the motor. A spark-proof motor gives no ignition. *Why:* this tests whether each item really lay on the path. In this story, each did.

#### The holes move in time

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 260" role="img" aria-label="Timeline of open holes. The motor, bund and alarm holes stay open for long periods. The operator is away only briefly, several times. Fire occurs at the first absence after all the other holes are open.">  
 <title>When each hole was open (svg_diagram)</title>  
 <rect x="0" y="0" width="640" height="260" fill="`#ffffff`" />  
 <g font-family="sans-serif" font-size="13" fill="`#1a1a1a`">  
 <text x="12" y="20" font-weight="bold">When each hole was open (svg_diagram)</text>  
 <text x="12" y="70">Motor can spark</text>  
 <text x="12" y="108">Bund wall gap</text>  
 <text x="12" y="146">Alarm stuck</text>  
 <text x="12" y="184">Operator away</text>  
 <rect x="160" y="57" width="370" height="18" fill="`#d99a1e`" />  
 <rect x="250" y="95" width="280" height="18" fill="`#d99a1e`" />  
 <rect x="440" y="133" width="90" height="18" fill="`#d99a1e`" />  
 <rect x="210" y="171" width="10" height="18" fill="`#2b6cb0`" />  
 <rect x="295" y="171" width="10" height="18" fill="`#2b6cb0`" />  
 <rect x="375" y="171" width="10" height="18" fill="`#2b6cb0`" />  
 <rect x="515" y="171" width="10" height="18" fill="`#2b6cb0`" />  
 <line x1="520" y1="45" x2="520" y2="200" stroke="`#b00020`" stroke-width="2" stroke-dasharray="6 4" />  
 <text x="520" y="40" text-anchor="middle" fill="`#b00020`">All open: fire</text>  
 <line x1="160" y1="212" x2="600" y2="212" stroke="`#1a1a1a`" stroke-width="1.5" />  
 <path d="M600 207 L612 212 L600 217 Z" />  
 <text x="380" y="230" text-anchor="middle">Time (not to scale)</text>  
 <text x="12" y="252">Orange: latent condition. Blue: active failure. Earlier absences met a working alarm.</text>  
 </g>  
</svg>

#### Abstract: the invariant rule

> **Harm gets through only when the hazard is present and, at the same moment, every safeguard on the path has a hole.**

To read any incident report, ask of each cause:

1. **Which safeguard** did it put a hole in?
2. **Was it waiting** before the event (latent), or was it a front-line act with near-immediate effect (active)?
3. **What else had to be open** at the same time for it to matter?

#### Faded example: your turn

> [!question] A compressed-air tank bursts  
> A compressor fills a steel tank. An automatic switch stops the compressor at the set pressure. A relief valve (a spring-loaded valve that lets air out if pressure gets too high) backs it up. On the day of the burst, a worker had wired the switch to keep running to get more pressure.
>
| Slice | Hole | Sort |
| --- | --- | --- |
| Tank wall | Water left undrained corroded it thin over years | Latent condition |
| Relief valve | Rusted shut | ? |
| Automatic switch | Wired to keep running that morning | ? |
>
> Fill the two blanks. Then decide: if the worker had never touched the switch, would the tank be safe?

> [!check]- Answer & Why
>
> - **Relief valve: latent condition.** It seized long before that day and gave no sign, because nothing had asked it to open.
> - **Switch: active failure.** It was a front-line act whose effect followed almost at once.
> - **Not safe for long.** Leaving the switch alone closes *this* route, but the wall keeps thinning. Less metal means more stress at the same pressure, so eventually normal working pressure can be enough to burst it. A latent condition that keeps growing may need no front-line error at all.

### First-Principles Mechanism & Misconceptions

#### Why there are always holes

Safeguards are made of materials and run by people. Metal fatigues and corrodes, floats stick, people get tired or interrupted, and budgets force choices. No slice is perfectly solid, which is why systems use several.

#### Why latent holes hide

Many safeguards are needed only when something else has already gone wrong. On a quiet night, a dead alarm and a working alarm are both silent. The weakness produces no harm, so nothing draws attention to it.

#### Why the front-line person gets blamed

The active failure is recent, visible and attached to a name. Latent conditions are old and spread across many decisions. As you saw with *root cause vs. final trigger*, the last event in the chain is the easiest to find, not necessarily the most important.

Latent conditions can also **set up** the active failure:

```mermaid
flowchart LR
    A["Latent: night crew cut to one"] --> B["One person must cover two problems"]
    B --> C["Active: leaves filling job"]
    D["Latent: alarm repair put off"] --> E["Alarm stays silent"]
    C --> F["Overflow goes unnoticed"]
    E --> F
```

#### Misconception 1: "Accidents are caused by careless operators"

> [!question] Predict, then refute  
> The operator is dismissed. The alarm is still stuck and one person still works nights. What happens at the next urgent interruption during a filling job?

> [!check]- Answer & Why  
> **Predict:** the replacement faces the same choice between two problems, with the same silent alarm.
>
> **Refute:** carelessness cannot explain the stuck float, the open bund or the sparking motor. The operator made none of those holes.
>
> **Repair:** the act still counts, since it was a real hole. But ask what made it likely and what allowed it to matter. An active failure need not be careless at all; it can be a reasonable choice by someone with too little information or help. Fixing latent conditions also protects against slips you have not thought of yet.

#### Misconception 2: "The holes are fixed and visible, so a checklist finds them"

> [!question] Predict, then refute  
> On Monday an inspector ticks "alarm fitted", "bund present" and "operator trained". Can this fire still happen on Tuesday?

> [!check]- Answer & Why  
> **Yes.** "Alarm fitted" does not show that it will sound, and the float could stick an hour after the visit. "Bund present" can be true of a wall with a hole in it.
>
> **Repair:** a tick records the answer to one question at one moment. It cannot report a hole that opens later, or one the question never asked about. A completed checklist is therefore not proof that the hazard cannot get through.

#### Boundary conditions

- The model helps you organise causes. It does not tell you where the holes are or how likely they are to line up.
- If only one safeguard stands in the way, one hole is enough.
- Sort by **delay**, not job title. A front-line welder's hidden bad weld becomes a latent condition, because it waits.
- Several causes usually share responsibility. Do not force the report to pick one.

### Contrasting Cases

| Case | Front-line act | Waiting weakness | Harm got through? | What it teaches |
| --- | --- | --- | --- | --- |
| Wrong valve opened; working alarm sounds; operator closes it | Yes | None on this path | No | An error caught by a sound slice causes no accident |
| Solvent tank fire | Yes | Alarm, bund, motor | Yes | Active and latent holes lined up |
| Shaft with a sharp machined corner and a missing cover snaps in normal running, and a piece strikes a worker | None identified | Stress concentration, no cover | Yes | An accident can occur with no front-line error |
| **Non-example:** "The solvent was flammable" | Not an act | Not a hole | Not applicable | This is the **hazard** that the slices guard against |

The shaft case is your fatigue story seen from one level up: the sharp corner was built in, the crack grew quietly, and the final fracture was sudden. A designer can plant a similar latent condition by choosing a very high-strength steel for a wet, corroding location. Higher strength can bring lower toughness and greater susceptibility to hydrogen embrittlement, so "stronger" may leave a larger hole.

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> Why can a latent condition exist for months without harm, then turn an ordinary slip into a disaster?

> [!check]- Answer & Why  
> Harm needs holes in every safeguard on the path at the same moment. While the other slices are sound, they stop the hazard, so the latent hole produces no signal. It does remove one layer of protection. When a slip then opens another, there may be nothing left in the way.

> [!question] 2. Discrimination  
> Label each as active failure, latent condition or neither:  
> (a) A designer specified a steel that turns brittle in winter for an outdoor bracket.  
> (b) A forklift driver strikes a gas pipe, which leaks at once.  
> (c) A welder left a lack-of-fusion flaw two years ago.  
> (d) The pipe carries flammable gas.

> [!check]- Answer & Why
>
> - **(a) Latent:** built into the design, waiting for cold weather and load.
> - **(b) Active:** a front-line act with immediate effect.
> - **(c) Latent:** a front-line worker made it, but it lay hidden. Delay decides.
> - **(d) Neither:** it is the hazard.

> [!question] 3. Novel transfer  
> A hoist hook breaks and a coil falls, injuring a colleague. The report blames the hoist operator for swinging the load.
>
> Facts: the load was within the hoist's rating. The hook had been replaced 18 months earlier with a harder, non-original one. The broken face shows beach marks (curved ridges left as a crack advances) over about half its area, with a rough zone over the rest. The monthly checklist asked only whether the hook was bent, and was ticked. Floor paint marking the keep-out area had worn away, and the colleague was standing inside that area.
>
> Name the failure mechanism, sort the causes, and judge the report.

> [!check]- Answer & Why  
> **Mechanism:** fatigue. Beach marks show stepwise crack growth over repeated lifts, and the rough zone is the sudden final fracture.
>
> **Latent conditions:** the growing crack, the replacement hook, a check that looked for bending but not cracking, and the worn floor marking.
>
> **Possible active failures:** the colleague standing under the load, and the swing, *if* it was harsher than normal handling.
>
> **Alignment:** a badly cracked hook was still in service, the check could not catch it, and a person was beneath it when it broke.
>
> **Judgment:** "the operator caused it" is not supported. The swing may have been the final trigger, but the crack was there before that lift.
>
> **Still needed:** the hook's hardness and composition against the original, examination at the fracture origin, and evidence about the swing. A harder steel is often less tough, but these facts do not yet show that the replacement caused the crack.

> [!question] 4. Spiral link: Bhopal  
> Sort these: (a) refrigeration for the MIC tank had been switched off; (b) the flare (a flame that burns off escaping gas) was out of service for pipe repair; (c) the water spray could not reach the height of the release. Why is "a worker let water in" an inadequate explanation?

> [!check]- Answer & Why  
> **All three are latent conditions**, because each existed before that night's release began.
>
> How water entered is disputed; a widely reported account is that it got in during pipe washing, while Union Carbide alleged sabotage. Either way, water entry explains how the reaction could start, not why the safeguards failed to limit what followed. The disaster depended on the trigger **and** the holes downstream of it.

### Retention Anchors

**Primitives**

- **Swiss cheese model:** safeguards are slices, weaknesses are holes, and harm gets through when the holes align.
- **Active failure:** a front-line unsafe act whose effect is felt almost at once.
- **Latent condition:** a weakness created earlier that waits to be exposed.

**Causal edges**

- Hazard + holes in every slice on the path → harm.
- Latent condition → fewer effective safeguards → an ordinary slip can get through.
- Latent condition → pressure on a person → active failure.

**Refuted**

- "The careless operator caused it": the operator's act is at most one part of the path, and it may not exist at all.
- "Holes are fixed and visible": they open, close, grow and often hide.
- "All boxes ticked means safe": a tick does not prove a slice is whole.

## Piper Alpha: The Valve No One on Shift Knew Was Gone

## Piper Alpha: The Valve No One on Shift Knew Was Gone

### Advance Organizer

**Where you are.** Chapter 7 asks how process disasters happen. This unit takes one disaster and traces a single piece of information: *what state was this equipment in?*

**What you bring.**

- A hazard is something stored (pressure, fuel, heat) plus something that lets it out.
- In the Swiss cheese model, each safeguard is a slice with holes, and an accident passes through when holes line up. An **active failure** is an action close to the moment of harm. A **latent condition** is a weakness already sitting in the system.

**Problem you will be able to solve.** Given a restart that went wrong, find where the equipment's status was lost between the maintenance workers and the operators, and name the steps that would have blocked the restart.

**Words you need first**

| Term | Plain meaning |
| --- | --- |
| Platform | A steel structure at sea that produces oil and gas, where crews also live |
| Condensate | A very light liquid fuel separated from gas; it readily forms flammable vapor if it escapes |
| Pumps A and B | Two pumps doing the same job: pushing condensate onward at high pressure |
| Relief valve | A valve that opens by itself to let pressure out before something bursts |
| Blank (blind flange) | A solid steel disc bolted over an open pipe end |
| Trip | A machine shutting itself down |

> [!question] Entry Prediction  
> A day crew removes the relief valve from pump A and bolts a blank over the opening. The job is not finished. That night pump B trips, and operators check the paperwork before starting pump A. What is the most likely way they miss the missing valve?
>
> A. Nobody wrote anything down about the valve.  
> B. They did not look at any paperwork.  
> C. They found a genuine document about pump A, but it described a different job.  
> D. The paperwork said the valve had been refitted.

> [!check]- Answer & Why  
> **C.** The valve work *was* written down, but separately from the planned overhaul of the same pump. The night crew found the overhaul document, which correctly said that job had not started. A true statement about one job was read as a statement about the whole pump.

### Concrete-to-Abstract Model

#### The case

Piper Alpha stood in the North Sea off Scotland. On 6 July 1988 it was destroyed by explosion and fire, and 167 people died. The public inquiry led by Lord Cullen reconstructed the start of the disaster. Much physical evidence was lost, so this is the **most probable** explanation rather than a directly observed one.

1. Pump A was shut down for a planned overhaul. The overhaul had not yet started.
2. The same day, contractors removed pump A's relief valve for testing and fitted a blank.
3. Around 18:00 the valve job was unfinished. Its paperwork was marked *suspended*.
4. At shift change, the missing valve was not passed on to the night operators.
5. Around 21:45 pump B tripped and would not restart. A long stoppage threatened production and power.
6. The night crew found the overhaul paperwork, but not the valve paperwork. They restarted pump A.
7. Condensate escaped at the blank, which was not leak-tight. The gas ignited at about 22:00.

The relief valve was mounted away from the pump, so someone standing at pump A would not naturally see that it was gone.

<!-- tapestry-visual:start id=ch07.it03.v1 -->
![Two pumps on a lower level. A pipe from pump A leads up to a spot where a relief valve has been replaced by a blank, hidden from a worker beside the pump.](Attachments/ch07_it03_v1.webp)
*Schematic, not to scale: the change to pump A's pipework was away from pump A itself.*
<!-- tapestry-visual:end id=ch07.it03.v1 -->

**Why a loose blank matters.** A blank is not a dust cover. It has to hold back the full pressure. Using illustrative figures (not Piper's measured ones), take 7 N/mm² acting on a 100 mm round opening:

$$
F = \text{pressure} \times \text{area} = 7 \times \pi \times 50^2 \approx 55{,}000\ \text{N}
$$

That is roughly the weight of 5.6 tonnes pushing on one disc. If the bolts are not properly tightened, the joint can open enough to leak.

#### Three safeguards that carry equipment status

**Permit to work.** A written, signed authorization for a specific job on specific equipment. It states the hazards, the precautions and who is doing the work. It has a status:

- **Open:** work is under way.
- **Suspended:** work has paused and the equipment may still be taken apart.
- **Closed:** work has ended and the equipment has been handed back in a stated condition.

**Energy isolation and lockout.** *Isolation* means physically cutting equipment off from everything that could power or pressurize it, then releasing what is still trapped. *Lockout* means fixing each isolation point in the safe position with a padlock, whose key stays with the person doing the job, plus a tag saying why. Then you **prove** it: for example, check the pressure reads zero and confirm the machine will not start.

**Shift handover.** The deliberate transfer of the plant's current state from the outgoing team to the incoming one: a written record and a face-to-face walk through every unfinished job.

#### The structure

```mermaid
flowchart TD
    A["Pump A stopped for overhaul<br/>Permit 1: work not started"]
    B["Relief valve removed, blank fitted<br/>Permit 2"]
    C["About 18:00<br/>Permit 2 suspended"]
    D["Shift handover<br/>Missing valve not passed on"]
    E["About 21:45<br/>Pump B trips"]
    F["Night crew finds Permit 1,<br/>not Permit 2"]
    G["Pump A restarted"]
    H["Leak at blank, ignition,<br/>explosion"]
    B --> C --> D
    D -. "status lost" .-> F
    A --> F
    E --> F
    F --> G --> H
```

**The invariant (the rule that holds beyond this case):**

> Equipment is fit to restart only when **every** job on it is closed, every removed part is restored and proven, and the person pressing start can know this.

#### The slices and their holes

| Safeguard | Hole | Type |
| --- | --- | --- |
| Permit system | Two jobs on one pump were not linked or seen together | Latent condition |
| Handback of the suspended job | The unfinished state did not reach the lead operator effectively | Latent condition for the night crew |
| Shift handover | The missing valve was not mentioned | Latent condition |
| Blank | Not leak-tight | Latent condition |
| Restart decision | Pump A was started | Active failure |

"Active" describes *timing*, not blame. On the information the night crew had, restarting pump A looked reasonable.

Further holes let one explosion become the loss of the platform. The diesel fire pumps had been set to manual start, a practice used while divers were in the water, so they did not start automatically. The walls between areas were built to resist fire, not blast. Other platforms also continued for a time to send fuel toward Piper through connecting pipelines.

### Worked → Faded Practice + Misconception Repair

#### Worked example: the status trace on Piper Alpha

| Step | Apply it | Why this step |
| --- | --- | --- |
| 1. What is stored, and what lets it out? | High-pressure condensate; a joint that is not leak-tight | Tells you what isolation must contain |
| 2. List **every** job on the equipment and its connected pipework | Overhaul; relief valve test | A status is incomplete if one job is missing |
| 3. Follow each job's status across each handoff | Overhaul status reached night shift. Valve status did not | Information is usually lost when it changes hands |
| 4. Mark the loss | Suspension of the valve permit, then shift handover | Locates the gap precisely |
| 5. Name a blocking step for each loss | See below | A finding should end in something that stops the restart |

For step 5, ask: **would this still work if the night crew knew nothing about the valve?**

| Blocking step | How it blocks the restart | Depends on someone remembering or searching? |
| --- | --- | --- |
| Lock out pump A's power and its inlet and outlet valves under the valve permit, locks staying on while suspended | The pump cannot be started or pressurized | Much less: the lock is physically in the way |
| File and display all permits by equipment | Looking up pump A shows both jobs | Yes, someone must look |
| Hand back a suspended permit face to face, stating "valve off, do not start" | The operator learns the state directly | Yes |
| Handover reviews every open and suspended permit | The night team receives the state | Yes |

[Inference] Any of these might have broken the chain. A lock is the hardest to pass by accident, but it works only if it is on the right points and nobody removes it without its owner. The paper and speech steps tell people *why* the lock is there.

#### Faded practice: your turn

An invented case. A day technician removes a pressure gauge from the outlet pipe of a refrigeration compressor, which holds ammonia, a toxic gas. She screws a cap on by hand. At 17:00 the job is unfinished, so she marks her permit suspended and leaves it in the maintenance office. An electrician's separate permit for the compressor motor is completed, closed and left in the control room. At 22:00 an operator reads the closed electrical permit and prepares to start the compressor.

Steps 1 and 2 are done: ammonia under pressure with a hand-tight cap; two jobs (gauge and motor).

> [!question] Complete steps 3 to 5  
> Where was the status lost? Name one step that physically blocks the start and one that passes on the information.

> [!check]- Answer & Why  
> **Step 3:** The motor job's status reached the operator. The gauge job's status stayed in the maintenance office.
>
> **Step 4:** It was lost when the permit was suspended without being handed to operations. A handover could not pass on what the outgoing operators may never have been told.
>
> **Step 5, physical:** Before the gauge comes off, close and lock the valves that separate that pipe from pressure, lock off the motor's power, release the trapped gas and prove zero pressure. The technician's locks stay on while the job is suspended.
>
> **Step 5, information:** Suspended permits go to the control room, are explained face to face and are listed at every handover.
>
> **Why:** "Motor job closed" is true and says nothing about the open pipe.

#### Misconception repair: "A signed permit means the equipment is safe"

A signature records that a person authorized, accepted, paused or closed a job under stated conditions. It does not tighten a bolt, hold a valve shut or observe the pipe.

At Piper Alpha, paperwork **existed**. The overhaul permit was about pump A and was accurate, yet it could not tell anyone about the valve. A suspended permit signals the opposite of "finished": the equipment may still be in a dangerous half-state.

| Instead of asking | Ask |
| --- | --- |
| Is there a signed permit? | Are there **other** permits on this equipment or its pipework? |
| Was the form completed? | What physical state is the equipment in **now**? |
| Did we follow the checklist? | What would stop a start if someone did not know? |

A completed checklist shows that boxes were ticked. Preventing the accident requires the physical state to match what people believe.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A classmate says: "Piper Alpha happened because a night operator started the wrong pump." Correct this in three or four sentences.

> [!check]- Answer & Why  
> A strong answer says: pump A was the intended pump, and starting it was the active failure. The crew did not know its relief valve had been removed, because the valve job was recorded separately, suspended and not passed on at handover. The blank in its place was not leak-tight. These latent conditions turned a reasonable-looking restart into a release of fuel.
>
> **Why it matters:** blaming only the operator leaves the same holes waiting for the next person.

> [!question] 2. Transfer to a new machine  
> A factory press has a heavy upper plate held up by pressurized oil. A day fitter disconnects the plate's holding valve for repair, leaves the plate raised and suspends his permit. An electrician's permit on the same press is closed. At shift change the outgoing supervisor says, "Electrical work is done." The night lead plans to switch on.
>
> (a) Where was status lost? (b) Is locking off the electricity enough to protect someone working on the press? (c) Name the steps that should have come before and after the handover.

> [!check]- Answer & Why  
> **(a)** At the suspended fitter's permit and at handover. "Electrical work is done" reported one job as if it described the whole press.
>
> **(b)** No. The raised plate can fall under its own weight, and oil may still be trapped under pressure. Both are stored energy that a power lock does not remove. Lower the plate or support it with a solid block that can carry it, release the oil pressure, then lock and prove.
>
> **(c)** *Before:* isolate every energy source and apply the fitter's own lock, which stays on during suspension. Hand the suspended permit to operations face to face. *At and after handover:* review all permits for the press, walk to it with the incoming lead, and do not switch on until the fitter's job is closed, parts are restored and proven, and he has removed his lock.

### Retention Anchors

**Core primitives**

- **Permit to work:** records a job, its precautions and its status.
- **Isolation and lockout:** cut off every energy source, release what is trapped, lock, tag, prove.
- **Shift handover:** transfers every unfinished state, in writing and face to face.

**Causal edges**

- Two jobs recorded apart → one can be mistaken for the whole picture.
- Suspended job not communicated → operators believe the equipment is intact.
- False belief + no physical lock → restart is possible.
- Restart + joint that is not tight → stored fuel escapes.

**Boundary conditions**

- A closed permit for one job says nothing about another.
- Locking off electricity does not remove pressure or raised weight.
- A lock helps only on the right isolation points.
- Status tracing explains how the release started. Explaining how large the disaster became requires examining the later slices too.

**One sentence to keep:** before starting anything, account for every job on it, not just the one whose paperwork you found.

## Flixborough: The Temporary Pipe

## Flixborough: The Temporary Pipe

### Advance Organizer

In the Swiss cheese unit, each safeguard was a slice and each weakness a hole. A **latent condition** is a hole that sits unnoticed, and an **active failure** is the act or event that exposes it. This unit is about one common way new holes get made: **someone changes something, and nobody treats it as a change.**

You also met stress corrosion cracking: tensile stress, a susceptible metal and a particular chemical environment together grow cracks. That mechanism starts this story.

> [!question] Entry Prediction  
> A reactor is taken out of a chemical plant. Skilled workers join the gap with a smaller pipe that has two bends in it. It is meant to be temporary. They test it with gas at 9 bar. The safety valve opens at 11 bar. The plant then runs for two months without trouble.
>
> Which of these shows the pipe is safe: (A) skilled workmanship, (B) the pressure test, (C) two months of running, (D) none of them? Commit to one, with a reason.

> [!check]- Answer & Why  
> **D.** Good workmanship builds what was drawn, but it cannot show the drawing was right. The test reached 9 bar, while the safety valve allowed up to 11 bar. Two months of running covers only the conditions that happened to occur. Nothing had shown what the pipe would do between 9 and 11 bar.

---

### Intuition to Formalism

#### Concrete: what happened

The Nypro plant at Flixborough, England, warmed **cyclohexane** (a flammable liquid, somewhat like petrol) with air in six large vessels in series, at 8.6 barg and 155 °C. These vessels are the **reactors**. [thechemicalengineer](https://www.thechemicalengineer.com/features/flixborough-50-years-on-lessons-for-managers-and-engineers-today/)

- **barg** means bar above normal air pressure. $1 \text{ bar} = 0.1 \text{ N/mm}^2$.
- At 155 °C, cyclohexane is far above its normal boiling point (about 81 °C). Any large hole lets it burst into flammable vapor.
- Neighboring reactors were joined by wide pipe connections containing **bellows**: accordion-like metal sections that flex as hot equipment expands.

In March 1974, a crack about 2 m long was found in Reactor 5. It was later traced to stress corrosion cracking from nitrate-treated cooling water sprayed onto the vessel to dilute a leak. [thechemicalengineer](https://www.thechemicalengineer.com/features/flixborough-50-years-on-lessons-for-managers-and-engineers-today/)

Reactor 5 was removed, and Reactors 4 and 6 were joined directly. The original connections were 28 inches (700 mm) across. The substitute pipe was 500 mm (20 inches). The two openings sat at different heights, so the pipe needed a **dog-leg** (a sideways step made with two angled bends). It rested on scaffolding. [thechemicalengineer](https://www.thechemicalengineer.com/features/flixborough-50-years-on-lessons-for-managers-and-engineers-today/)

The design was drawn in chalk on the workshop floor. The works mechanical engineer had left, and an electrical engineer was temporarily coordinating the engineering department. [thechemicalengineer](https://www.thechemicalengineer.com/features/flixborough-50-years-on-lessons-for-managers-and-engineers-today/)

On 1 June, at 4:53 pm, the bypass failed completely and the vapor exploded. Twenty-eight workers died. [icheme](https://www.icheme.org/media/11817/hazards-26-poster-12-application-of-detonation-diagnostics-to-the-flixborough-explosion.pdf)[thechemicalengineer](https://www.thechemicalengineer.com/features/flixborough-50-years-on-lessons-for-managers-and-engineers-today/)

#### Representational: why the shape mattered

**Bypass geometry (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 330" role="img" width="100%">  
<title>Bypass geometry (svg_diagram): offset pressure pushes on a dog-leg pipe between two bellows</title>  
<rect x="0" y="0" width="640" height="330" fill="`#ffffff`" />  
<rect x="20" y="40" width="110" height="180" rx="14" fill="`#dfe6ee`" stroke="#333" />  
<rect x="265" y="130" width="110" height="160" rx="14" fill="none" stroke="#888" stroke-dasharray="6 5" />  
<rect x="510" y="115" width="110" height="180" rx="14" fill="`#dfe6ee`" stroke="#333" />  
<line x1="220" y1="125" x2="220" y2="310" stroke="`#8a6d3b`" stroke-width="4" />  
<line x1="420" y1="215" x2="420" y2="310" stroke="`#8a6d3b`" stroke-width="4" />  
<line x1="150" y1="310" x2="500" y2="310" stroke="#333" stroke-width="2" />  
<path d="M180,110 L270,110 L370,200 L460,200" fill="none" stroke="`#9aa5b1`" stroke-width="30" stroke-linejoin="miter" />  
<polyline points="130,95 140,88 148,132 156,88 164,132 172,88 180,110" fill="none" stroke="#333" stroke-width="2.5" />  
<polyline points="460,200 468,178 476,222 484,178 492,222 500,178 510,185" fill="none" stroke="#333" stroke-width="2.5" />  
<line x1="165" y1="70" x2="260" y2="70" stroke="`#c0392b`" stroke-width="5" marker-end="url(#ah)" />  
<line x1="485" y1="250" x2="390" y2="250" stroke="`#c0392b`" stroke-width="5" marker-end="url(#ah)" />  
<g font-family="sans-serif" font-size="14" fill="#111">  
<text x="75" y="130" text-anchor="middle">Reactor 4</text>  
<text x="565" y="240" text-anchor="middle">Reactor 6</text>  
<text x="320" y="275" text-anchor="middle">5 (removed)</text>  
<text x="213" y="55" text-anchor="middle">pressure push</text>  
<text x="438" y="272" text-anchor="middle">pressure push</text>  
<text x="155" y="155" text-anchor="middle">bellows</text>  
<text x="490" y="165" text-anchor="middle">bellows</text>  
<text x="355" y="130">20-inch dog-leg</text>  
<text x="180" y="300" text-anchor="middle">scaffold</text>  
</g>  
</svg>

A bellows flexes easily, so it cannot hold back the push of the pressure inside. That push lands on the pipe, and the pipe and its supports must resist it.

In a straight pipe, the two end pushes would lie on one line and simply squeeze it. In a dog-leg they are **offset**, so together they try to **twist** the pipe. A compressed bellows can also **squirm**, which means buckling sideways like a spring pushed too hard.

#### Worked Example 1: how big is the push?

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Convert the pressure | $8.6 \text{ bar} = 0.86 \text{ N/mm}^2$ | This puts pressure in load per area. |
| 2. Find the bellows opening area | $\frac{\pi}{4} \times 700^2 \approx 385{,}000 \text{ mm}^2$ | The flexible opening sets the area being pushed on. |
| 3. Multiply | $0.86 \times 385{,}000 \approx 331{,}000 \text{ N}$ | Force = load per area × area. |
| 4. Picture it | $331{,}000 \div 9.81 \approx 34{,}000 \text{ kg}$ | It is the weight of about **34 tonnes**. |

This is an estimate using the nominal diameter. A published figure for the load from this offset is 38 tonnes. No such calculation was made before startup. [thechemicalengineer](https://www.thechemicalengineer.com/features/flixborough-50-years-on-lessons-for-managers-and-engineers-today/)

> [!question] Faded Example  
> Repeat steps 1 to 4 at the safety valve setting of 11 bar. Then find what percentage of 11 bar the 9 bar test reached.

> [!check]- Answer & Why  
> $1.1 \times 385{,}000 \approx 424{,}000$ N, about **43 tonnes**. The test reached $9 \div 11 \approx 82\%$ of that pressure. A test should go beyond the highest pressure the system allows, and this one stopped short of it.

#### The untested gap

**Pressure ladder in barg (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 150" role="img" width="100%">  
<title>Pressure ladder (svg_diagram): the predicted failure pressure lies between the test pressure and the relief valve setting</title>  
<rect x="0" y="0" width="640" height="150" fill="`#ffffff`" />  
<rect x="120" y="60" width="160" height="30" fill="`#f5b7b1`" />  
<line x1="30" y1="75" x2="615" y2="75" stroke="#333" stroke-width="2" />  
<g stroke="#111" stroke-width="3">  
<line x1="88" y1="62" x2="88" y2="88" /><line x1="120" y1="62" x2="120" y2="88" /><line x1="228" y1="62" x2="228" y2="88" /><line x1="280" y1="62" x2="280" y2="88" /><line x1="544" y1="62" x2="544" y2="88" />  
</g>  
<g font-family="sans-serif" font-size="13" fill="#111" text-anchor="middle">  
<text x="80" y="45">8.6 running</text>  
<text x="228" y="45">10.3 predicted squirm</text>  
<text x="544" y="45">14.3 required water test</text>  
<text x="115" y="110">9 gas test</text>  
<text x="290" y="110">11 relief valve opens</text>  
<text x="200" y="138">shaded: reachable, never tested</text>  
</g>  
</svg>

The **relief valve** is a valve that opens to release pressure at a set value. Later calculations showed the bellows were likely to squirm at 10.3–10.4 barg, below the relief setting of 11.0 barg. The change had created a weak point that the existing safeguard could not protect. [thechemicalengineer](https://www.thechemicalengineer.com/features/flixborough-50-years-on-lessons-for-managers-and-engineers-today/)

The required test was a water test at 14.3 barg. Water barely compresses, so it stores little energy if something breaks. Compressed gas stores a great deal and releases it violently. [thechemicalengineer](https://www.thechemicalengineer.com/features/flixborough-50-years-on-lessons-for-managers-and-engineers-today/)

#### Abstract: the invariant rule

> **Any change that is not like-for-like is a new design. Review it as one, before startup, however long it will stay.**

**Like-for-like** means the replacement matches the original in every way that matters: material, size, rating, how it was made, and how it is used.

Three terms turn the rule into practice:

1. **Management of change**: a written procedure that catches every change that is not like-for-like (to hardware, materials, settings, procedures or staffing) and requires approval before it takes effect.
2. **Temporary modification**: a change meant to be removed later. It gets the full review, **plus** a removal date and a named person responsible.
3. **Competent independent review**: a check by someone who knows the specific ways this change could fail, did not design it, and is not the one pushing to restart.

```mermaid
flowchart TD
    A[Proposed change or job] --> B{Like-for-like in every way that matters?}
    B -- Yes --> C[Normal maintenance controls]
    B -- No or unsure --> D[Management of change]
    D --> E[List every job the original did]
    E --> F[List new ways to fail]
    F --> G[Competent independent review]
    G -- Rejected --> H[Redesign or stay shut]
    G -- Approved --> I[Install, test, record, brief shifts]
    I --> J{Temporary?}
    J -- Yes --> K[Set removal date and owner]
    J -- No --> L[Start up]
    K --> L
```

#### Worked Example 2: screening the bypass

| Question | Answer | Reasoning |
| --- | --- | --- |
| Like-for-like? | No | Size, shape and support all differ. |
| What must the connection do? | Contain hot liquid, allow expansion, withstand pressure pushes | A replacement must do **all** of these, not just carry flow. |
| New ways to fail? | Twisting, bellows squirm, overload at the angled welded joints, scaffold giving way | The offset and the flexible ends create loads that need calculating. |
| Review and proof before startup? | Mechanical engineer, bellows maker's advice, water test, removal date | The risk is mechanical, so the competence must be mechanical. |

The managers who decided on the bypass included qualified chemical engineers. Seniority and a degree are not enough: competence has to match the failure in question. [thechemicalengineer](https://www.thechemicalengineer.com/features/flixborough-50-years-on-lessons-for-managers-and-engineers-today/)

---

### First-Principles Mechanism & Misconceptions

#### Why changes are dangerous

An original design holds many decisions, and most are invisible in the finished hardware. A straight pipe does not announce that its straightness keeps the pushes lined up. When you change one feature, you can silently remove a protection you never knew was there.

#### Misconception: "It's only temporary, so a quick check will do"

> [!question] Predict  
> A manager says, "It's only there until Reactor 5 is repaired. A sketch is enough." Which physical quantity in Worked Example 1 depends on how long you **intend** to leave the pipe in place?

> [!check]- Refute & Repair  
> **None.** The force depends on pressure and area. The twist depends on the offset. The pipe carries these loads from the first minute, whatever its label says.
>
> Temporary work is often **riskier**: it is rushed, uses whatever parts are on hand and skips the drawings. Here, fabrication took about 30 hours.  
> [thechemicalengineer](https://www.thechemicalengineer.com/features/flixborough-50-years-on-lessons-for-managers-and-engineers-today/)  
> **Boundary:** a short service life can reduce damage that builds up over time, such as fatigue or corrosion. It does nothing to reduce the strength needed for the highest pressure. Only a review can decide what may safely be relaxed.
>
> **Repair:** temporary means the same review **plus** an end date.

#### Misconception: "The paperwork was signed, so it was checked"

A **permit to work** controls how a job is done safely, for example whether the line is isolated and who may work on it. Every box can be correctly ticked while a badly designed pipe is installed. A checklist helps only if it forces the right question and sends it to someone able to answer it.

#### What is established and what is uncertain

The official inquiry concluded that the modification destroyed the integrity of an otherwise sound plant. The exact **final trigger** is still debated, partly because the bypass had survived for two months:

- The inquiry favored failure of the bypass assembly in a single step.
- The UK safety regulator's summary notes that a fire on a nearby 8 inch pipe may have caused it. [hse](https://hse.gov.uk/comah/sragtech/caseflixboroug74.htm)
- Another proposal is that water mixed with the hot cyclohexane and boiled suddenly. Later laboratory tests showed this could raise pressure by almost 4 bar, but that does not prove it happened. [thechemicalengineer](https://www.thechemicalengineer.com/features/flixborough-50-years-on-lessons-for-managers-and-engineers-today/)

Keep **root cause** and **final trigger** separate. Uncertainty about the trigger does not make an unreviewed, weak bypass acceptable.

#### The holes lined up

| Safeguard (slice) | Hole | Type |
| --- | --- | --- |
| Qualified engineering leadership | Mechanical engineer's post not properly filled | Latent |
| Understand a failure before restarting | Cause of the crack unknown; other reactors not inspected | Latent |
| Design check | Chalk sketch, no load calculations | Latent |
| Pressure test | Gas, below the relief setting | Latent |
| Relief valve | Set above the bypass's predicted squirm pressure | Latent |

---

### Contrasting Cases

Changes rarely announce themselves. They look like maintenance, purchasing or ordinary operating decisions.

| Case | Looks like | Change? | Review needed |
| --- | --- | --- | --- |
| **Non-example:** a gasket (seal) replaced with the same material, size, rating and specification | Maintenance | No, like-for-like | Normal job controls |
| Bolts "upgraded" to a much higher-strength steel on wet, corrosive equipment | An improvement | **Yes** | Materials and corrosion engineer |
| Reactor temperature setpoint (target value) raised to increase output | Operating decision | **Yes**, although no hardware moves | Process and mechanical engineers |
| Clamped hose used around a faulty valve "for the weekend" | A quick fix | **Yes**, temporary | Mechanical review, removal date |
| Stirrers switched off to save power (done at Flixborough in 1973) | Economy | **Yes** | Process engineer: how will mixing and temperature behave? |

The bolt case is a trap: **stronger is not automatically tougher or safer.** Higher-strength steels are generally more susceptible to hydrogen embrittlement, so the "upgrade" can crack where the weaker bolt survived.

> [!question] Faded Example  
> Operators want to run at 165 °C instead of 155 °C. Screening question 1: it is not like-for-like. Question 2: the original setting held the reaction rate and vapor pressure within what the equipment and relief valve were designed for. **You complete:** (3) what new ways could it fail, and (4) who reviews it, and what must be shown before startup?

> [!check]- Answer & Why  
> **(3)** A faster heat-releasing reaction could run away. Vapor pressure rises, leaving less margin below the relief setting. More vapor would escape from any leak. Seals and metals may behave worse at the higher temperature.
>
> **(4)** A process engineer for the chemistry and relief capacity, and a mechanical or materials engineer for the equipment limits, both independent of the output target. Before startup, show that the new worst case stays within design limits and that the relief system can handle it. Update alarms and procedures, and brief every shift.

---

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Explain why pressure inside a dog-leg pipe with a bellows at each end creates a problem that a straight pipe would not.

> [!check]- Answer & Why  
> The bellows cannot resist the pressure's push, so it loads the pipe. In a dog-leg, the two end pushes are not on the same line, so they try to twist it. This loads the angled joints and supports and can make the bellows squirm. In a straight pipe, the pushes line up and produce no twist, although squeezing a pipe between bellows still needs proper support and review.

> [!question] 2. Discrimination  
> Which need management of change? (a) A pump seal replaced with the same maker's identical part. (b) A same-shaped seal in a different rubber because stock ran out. (c) A high-level alarm moved to a higher setting. (d) The only corrosion specialist leaves, and an operations supervisor takes over the duties.

> [!check]- Answer & Why  
> **b, c and d.** In (b), the shape matches but chemical and temperature resistance may not. In (c), operators now get less time to react. In (d), a needed competence has disappeared even though no hardware changed. **(a)** is like-for-like.

> [!question] 3. Novel transfer  
> A cast metal valve body on a hot solvent line cracks. A spare is three weeks away. The team proposes a 3D-printed copy with the same shape and the same alloy name. "It's identical and temporary." Name the flaw in this argument and the review needed.

> [!check]- Answer & Why  
> The **manufacturing process changed**, so it is not like-for-like. A printed part can be weaker in one build direction, contain lack-of-fusion flaws (unbonded spots between layers), have a rougher surface and lock in stress.
>
> It needs a temporary modification through management of change. A competent independent materials or mechanical engineer should check material data for this build and post-processing, the chemical environment, and the worst pressure and temperature. Require suitable non-destructive testing and a pressure test, then set a removal date. Also find out why the cast body cracked, or the copy may meet the same fate.

> [!question] 4. Spiral link  
> Why was spraying cooling water on Reactor 5 a change in disguise? Name the three ingredients of the resulting crack mechanism. Was the missing review of this practice a latent condition or an active failure?

> [!check]- Answer & Why  
> It introduced a **new chemical environment** onto a vessel that had not been assessed for it, while looking like a sensible response to a leak. The ingredients were **tensile stress** (from internal pressure and possibly locked-in stress), a **susceptible metal** (the mild steel shell) and a **specific environment** (nitrates).
>
> The unreviewed practice was a **latent condition**: its harm built up quietly and showed itself later. The act of spraying can be described as active, but the hole that mattered was that nobody was required to ask what the water might do.

---

### Retention Anchors

**Primitives**

- **Like-for-like:** the same in every way that matters, not merely the same shape.
- **Management of change:** catch it, review it, approve it, then start.
- **Temporary modification:** full review plus an end date and an owner.
- **Competent independent review:** the right knowledge, from someone not pushing the change.

**Causal edges**

- Change → an original protection silently removed → new failure path.
- Offset pipe + flexible ends + pressure → twisting and bellows squirm.
- Test below the allowed pressure → an untested gap.
- New chemical environment + stress + susceptible metal → cracking.

**Refuted**

- "Temporary needs less review." The loads are the same from the first minute.
- "It has run fine, so it is safe." That covers only the conditions already seen.
- "A stronger part is an automatic upgrade." Toughness and cracking resistance may get worse.
- "Signed paperwork means checked." Only if someone competent answered the right question.

**Startup reflex:** *What changed? What did the original protect against? Who is qualified to check it? What proves it before we start?*

**Next:** Texas City.

## Texas City: Good Injury Numbers, Deadly Process

## Texas City: Good Injury Numbers, Deadly Process

### Advance Organizer

You have seen how several safeguards can fail together at Bhopal, and how hidden weaknesses and on-the-spot errors lined up on Piper Alpha. This unit asks what evidence would tell you that such weaknesses are building up.

Three ideas do the work:

- **Personal safety versus process safety:** two different kinds of danger.
- **Lagging injury metrics:** what injury statistics can and cannot tell you.
- **Facility siting:** where people are put relative to a hazard.

**Quick refresher.** In the Swiss cheese model, each safeguard (barrier) has holes. An **active failure** is an error or fault whose effect is immediate. A **latent condition** is a weakness that sits unnoticed or tolerated beforehand, such as the missing valve on Piper Alpha that the night shift did not know about.

> [!question] Entry Prediction  
> A refinery reports its lowest worker injury rate ever, about one third of the industry average. What does this tell you about its chance of a major explosion this year?
>
> A. Much lower than average  
> B. About one third of average  
> C. Very little, either way
>
> Commit to an answer and a one-sentence reason.

> [!check]- Answer & Why  
> **C.** The injury rate mostly counts events such as falls, cuts and strains. A major explosion depends on whether large amounts of hazardous material stay contained, and on the safeguards that keep them so. An injury count does not inspect those safeguards. Choosing A or B assumes that one kind of safety stands in for the other.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: 23 March 2005

At BP's refinery in Texas City, workers were restarting a unit that processes gasoline ingredients. Part of it was a **splitter tower**, a tall column that separates liquids by boiling point. This one was about 170 ft (52 m) tall.

1. Liquid fuel was pumped in for more than three hours while almost none was let out.
2. The level instrument could only measure the bottom 9 ft or so of the tower. It showed a modest, slowly falling level while the tower filled far above it. A separate high-level alarm failed to sound.
3. Liquid reached the overhead piping, pressure rose, and the **pressure relief valves** (valves that open to protect equipment from excess pressure) opened.
4. The discharge went to a **blowdown drum**, a catch tank with a pipe open to the sky. It was not connected to a **flare**, a system that burns released vapor safely.
5. The drum overfilled and flammable liquid erupted from the top of the stack. It formed a vapor cloud, which was most likely ignited by an idling diesel pickup.

Fifteen people died and about 180 were injured. All of the dead were in or near portable office trailers. These people were supporting maintenance work on a neighboring unit, had no part in the restart, and had not been warned that it was under way.

**Texas City layout (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 300" width="100%" role="img" aria-label="Schematic of the splitter tower, blowdown drum with open stack, vapor cloud, idling pickup and occupied trailer 121 feet from the drum">  
<rect x="0" y="0" width="640" height="300" fill="`#ffffff`" />  
<line x1="10" y1="240" x2="630" y2="240" stroke="`#333333`" stroke-width="2" />  
<ellipse cx="300" cy="208" rx="140" ry="32" fill="`#f4a261`" opacity="0.35" />  
<ellipse cx="235" cy="175" rx="60" ry="30" fill="`#f4a261`" opacity="0.35" />  
<rect x="45" y="45" width="32" height="195" fill="`#cbd5e1`" stroke="`#333333`" />  
<path d="M61 45 L61 32 L130 32 L130 205 L170 205" fill="none" stroke="`#333333`" stroke-width="4" />  
<rect x="170" y="185" width="70" height="55" fill="`#94a3b8`" stroke="`#333333`" />  
<rect x="198" y="70" width="14" height="115" fill="`#94a3b8`" stroke="`#333333`" />  
<path d="M205 70 Q215 35 245 75 M205 70 Q190 40 172 80" fill="none" stroke="`#d97706`" stroke-width="3" />  
<rect x="290" y="222" width="44" height="14" fill="`#475569`" />  
<circle cx="299" cy="238" r="5" fill="`#111111`" />  
<circle cx="325" cy="238" r="5" fill="`#111111`" />  
<rect x="400" y="202" width="130" height="38" fill="`#fecaca`" stroke="`#b91c1c`" stroke-width="2" />  
<g font-family="sans-serif" font-size="13" fill="`#111111`">  
<text x="12" y="20">Splitter tower (overfilled)</text>  
<text x="220" y="55">Open vent stack</text>  
<text x="140" y="256">Blowdown drum</text>  
<text x="290" y="160">Flammable vapor cloud</text>  
<text x="274" y="256">Idling pickup</text>  
<text x="412" y="194">Occupied trailer</text>  
</g>  
<path d="M205 272 L400 272 M205 264 L205 280 M400 264 L400 280" stroke="`#b91c1c`" stroke-width="2" fill="none" />  
<text x="302" y="292" font-family="sans-serif" font-size="13" fill="`#b91c1c`" text-anchor="middle">121 ft (37 m)</text>  
</svg>

*Schematic, not to scale. The trailer where most of the deaths occurred was about 121 ft from the drum.*

#### The twist

In 2004, the year before, this site had recorded its **lowest injury rate ever**, nearly one third of the average for oil refineries. The US Chemical Safety Board (CSB), which investigated, concluded that relying on this figure gave a false picture of how safely the hazardous process was being run.

#### Representational: two questions, two kinds of evidence

|  | **Personal safety** | **Process safety** |
| --- | --- | --- |
| Question | Are individuals getting hurt doing their tasks? | Are hazardous materials and energy staying contained? |
| Typical events | Slips, falls, cuts, lifting strains | Fires, explosions, toxic releases |
| How often | Relatively frequent | Rare |
| Who can be harmed | Usually one or a few people | Many, including bystanders |
| Useful evidence | Injury records, how tasks are done | Condition of instruments, alarms, relief and disposal systems; past releases; unrepaired faults |

```mermaid
flowchart TD
    A["Task hazards: trips, ladders, lifting"] --> B["Frequent small injuries"]
    B --> C["Injury rate"]
    D["Large stock of flammable or toxic material"] --> E{"Do the safeguards hold?"}
    E -->|Yes| F["No release"]
    E -->|No| G["Major release"]
    H["Facility siting: where people are placed"] --> I["Number of people in reach"]
    G --> J["Scale of harm"]
    I --> J
    C -. "does not test" .-> E
```

#### Abstract: the rules

> **Evidence rule.** Evidence speaks to the risk whose causes it actually observes. A low injury count is not evidence that hazardous material is well contained.

> **Siting rule.** For every place where people gather, ask what could release nearby, whether it could reach them, whether their shelter would protect them, and whether they need to be there at all.

---

### First-Principles Mechanism & Misconceptions

#### What an injury rate measures

A **recordable injury** is a work injury serious enough (more than simple first aid) that rules require it to be logged. A common US rate is:

$$
\text{injury rate} = \frac{\text{recordable cases} \times 200{,}000}{\text{hours worked}}
$$

The 200,000 hours represent 100 full-time workers for one year. This is a **lagging metric**: it counts harm after the harm has happened.

It has two blind spots for catastrophe:

- **It counts cases, not potential.** A large release that happens to injure nobody adds nothing to the rate, even though the next one could kill. A death and a cut needing stitches each count as one case.
- **Rare events leave long quiet stretches.** Suppose a plant had a 1 in 50 chance of a disaster each year (an invented figure). Then 49 years in 50 would, on average, pass without one. A quiet year looks almost the same whether the risk is acceptable or far too high.

#### Refuting the misconception

**Predict:** "Our injury rate is excellent, so our safety system works, so a disaster is unlikely."

**Refute:** Texas City had its best-ever rate shortly before 15 people died. Its catastrophe involved an instrument with too narrow a range, an alarm that did not sound, and a disposal system open to the air. Better handrails and fewer twisted ankles change none of these. Earlier chances to replace the open drum with a flare had not been taken.

**Repair:** Treat the injury rate as useful evidence about **task injuries**. For catastrophe, ask separately about the equipment and safeguards that hold the hazard.

**Boundary:** This does not make injury rates worthless or personal safety minor. A fall can kill. A low rate also does not show that process safety is *bad*. It simply does not settle the question.

#### Why siting changes the outcome

Harm needs a hazard to reach a person. The failures at the tower created the release. The location and weak construction of the trailers determined much of who was harmed by it. **Facility siting** is the deliberate decision about where buildings and people go relative to hazards.

Distance is only part of it. A light trailer can collapse or become flying debris. People also differ in need: someone running the unit may have to be nearby, in a structure designed for that hazard, while someone doing paperwork usually does not.

---

#### Worked Example: reading a report

*This plant is invented.* A solvent plant reports 3 recordable cases in 1,500,000 hours, against an industry average rate of 1.2. Its report also notes that a tank level alarm has been broken for four months, and that a contractor lunch cabin stands beside the tank.

**Step 1: compute the rate.**

$$
\frac{3 \times 200{,}000}{1{,}500{,}000} = 0.4
$$

This is one third of 1.2.  
*Why:* know what the headline number is before deciding what it covers.

**Step 2: state what it supports.** Recorded injuries are less frequent than average.  
*Why:* the rate observes injuries, so the claim stops there.

**Step 3: find the process evidence.** The level alarm has been broken for four months.  
*Why:* this is a hole in a barrier against overfilling, and a latent condition. The 0.4 does not offset it.

**Step 4: check siting.** The lunch cabin is beside the tank, and lunch does not require being there.  
*Why:* a release could reach people who have no need to be exposed.

**Judgment:** good injury record, a real gap in protection against a major release, and people poorly placed. Repair the alarm, control the filling hazard until it is repaired, and move the cabin.

#### Faded Example: your turn on steps 2 to 4

> [!question] Complete the judgment  
> *Invented case.* A gas-bottling site has a rate of 0.3 against an average of 1.0. A relief valve has twice released gas this year with no injuries. A portable office for sales staff stands next to the filling area.
>
> What does the rate support? What is the process evidence? What is the siting problem?

> [!check]- Answer & Why  
> **Rate:** recorded injuries are below average, and nothing more.
>
> **Process evidence:** two releases from the relief valve. The valve may have done its job, but something drove the pressure high enough to open it, or the valve itself is faulty. Either needs explaining. No injuries does not make these harmless, because the same release with an ignition source and people nearby could end differently.
>
> **Siting:** sales staff do not need to be beside the filling area, and a portable office may offer little protection. Relocate it.

---

### Contrasting Cases

| Case | Injury record | Major-release evidence | People placement | Judgment |
| --- | --- | --- | --- | --- |
| **Texas City** (flammable liquid) | Best ever in 2004 | Faulty level information, open disposal drum | Trailers close to the drum | Severe process and siting gaps despite the record |
| **Cold store** using ammonia, a toxic gas (invented) | No recordable injuries in two years | Corroded pipe reported, not yet repaired | Break room shares a wall with the compressor room | Same pattern with a toxic hazard: the clean record does not clear the pipe |
| **Parcel-sorting team** (invented non-example) | Many back strains | No large stock of hazardous material or stored energy identified | Staff work where the parcels are | A personal safety problem; the injury record points at a main risk |

The third row matters. A **high** injury rate does not by itself signal catastrophe risk, just as a low one does not rule it out. Start by asking what hazard the site holds.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why a plant can improve its injury rate while its risk of a major release grows.

> [!check]- Answer & Why  
> The rate counts injuries that have already happened, mostly from everyday tasks. Major-release risk depends on the condition of containment and safeguards. Fewer falls can lower the rate while a corroding pipe or a broken alarm goes unrepaired. The two have largely different causes, and major releases are rare enough that a weakened plant can go a long time without one.

> [!question] 2. Discrimination  
> Which items are direct evidence about major-release risk?
>
> (a) A drop in hand cuts  
> (b) A high-pressure alarm found disconnected  
> (c) A year without lost workdays  
> (d) A small flammable leak that injured nobody

> [!check]- Answer & Why  
> **(b) and (d).** A disconnected alarm is a missing safeguard, and a leak is a loss of containment. (a) and (c) report on injuries. (d) is the tempting one to dismiss: it never appears in an injury rate, yet it shows that hazardous material got out.

> [!question] 3. Novel transfer  
> *Invented case.* A grain terminal celebrates 1,000 days without a lost-time injury (an injury causing missed work). Dust has built up thickly around an enclosed conveyor, its overheating sensor has been bypassed, and a training room sits above the conveyor. Judge the claim "we are a safe site."

> [!check]- Answer & Why  
> The claim is not supported. The 1,000 days shows an absence of recorded lost-time injuries. Grain dust is a combustible fuel that can explode when dispersed in air and ignited. The buildup supplies fuel, an overheating conveyor could supply ignition, and the bypassed sensor removes a warning. The training room puts people, who need not be there, directly in reach. Clean up and control the dust, restore the sensor, keep the conveyor from running unprotected, and move the training room.

> [!question] 4. Spiral link: Bhopal  
> Apply both ideas from this unit to Bhopal. What would an injury count have missed, and where does siting apply?

> [!check]- Answer & Why  
> At Bhopal, protections against a release of methyl isocyanate, a highly toxic chemical, were shut off, out of service or inadequate on the night. A count of everyday injuries would not test whether refrigeration, the gas scrubber or the flare were ready. Siting applies beyond the fence: densely packed homes stood close to the plant, so a toxic cloud could reach a very large number of sleeping people.

---

### Retention Anchors

**Primitives**

- **Personal safety:** protecting people from the hazards of their tasks.
- **Process safety:** keeping hazardous material and energy contained.
- **Lagging injury metric:** a count of harm that has already happened.
- **Facility siting:** deciding where buildings and people go relative to hazards.

**Causal edges**

- Safeguard weaknesses, lined up → release
- Release + people within reach + weak shelter → greater harm
- Rare events → long quiet periods that can create false confidence

**Refuted misconception**

- ~~A low injury rate shows the plant is safe from catastrophe.~~ It shows fewer recorded injuries. Containment and safeguards need their own evidence.

**One-line test:** *What could get out, what is stopping it, and who is in its way?*

## Chapter 7 Synthesis: Holes in the Cheese: How Process Disasters Happen

**[Unverified] This label covers the whole sheet.** It is built from your unit anchors, and I have not rechecked the incident details against sources, so I cannot verify them here. The cross-unit links are my inferences, and all practice scenarios are invented.

### Cross-Unit Mental Model Map

**Your learning arc:** you needed *hazard* and *barrier* first, because the "holes" in Swiss cheese are weaknesses in barriers. Work status, design changes and injury counts then show different ways holes appear or stay hidden.

**Start with a concrete case.** A pipe joint is loosened for repair. The next shift is not told (a hole). Nothing physically stops a restart (another hole). Someone starts the pump (the starting event), and liquid escapes. If people are standing nearby, they can be hurt.

**Words to hold on to:**

- A **latent condition** is a weakness created earlier that waits to be exposed.
- An **active failure** is a front-line unsafe act whose effect is felt almost at once.

**[Inference] The general pattern:**

```mermaid
flowchart TD
    D["Earlier decisions: design, upkeep, staffing, siting"] --> L["Latent conditions: holes waiting"]
    C["Change without proper review (Flixborough)"] --> L
    W["Job status not passed on (Piper Alpha)"] --> L
    Q["Low injury count read as 'safe' (Texas City)"] --> F["False confidence: barriers go unchecked"]
    F --> L
    L -->|"can push a person toward"| A["Active failure (not always present)"]
    A --> S["Starting event"]
    L --> S
    H["Hazard: what can cause harm"] --> R["Release begins"]
    S --> R
    R --> B{"Does a barrier stop it? In service, able, in time?"}
    L -.->|"weakens"| B
    B -->|"Yes"| OK["Stopped or limited"]
    B -->|"No"| P{"People within reach or poorly sheltered?"}
    D -->|"siting sets"| P
    P -->|"Yes"| X["Harm to people"]
    P -->|"No"| Y["Damage, with less harm to people"]
```

### Side-by-Side Discrimination Table

**[Inference]**

| Confusable pair | Use A when you ask... | Use B when you ask... | How it goes wrong |
| --- | --- | --- | --- |
| **A:** Hazard **B:** Barrier | What could cause harm? | What prevents, contains or reduces it? | You list equipment but never name what could get out |
| **A:** Active failure **B:** Latent condition | What front-line act had an immediate effect? | What weakness was already there? | Blame stops at the last person |
| **A:** Barrier present **B:** Barrier working | Does it exist? | Is it in service, able and in time? | A tick on a list is taken as protection |
| **A:** Permit to work **B:** Isolation and lockout | What job is this, with what precautions and status? | Is the energy physically cut off, released, locked, tagged and proven? | Paper is treated as a physical stop, or one lock as covering every energy source |
| **A:** Like-for-like replacement **B:** Change needing review | Is it the same in every way that matters? | Does anything that matters differ? | "Same shape" or "stronger" is taken as "same" |
| **A:** Personal safety **B:** Process safety | Are people protected from the hazards of their tasks? | Are hazardous material and energy staying contained? | Few recorded injuries are read as proof of containment |
| **A:** How it started **B:** Why it got so big | What began the release? | Which later barriers failed, and who was in the way? | Fixing the trigger leaves the escalation path open |

### Interleaved Practice Set

Try each answer aloud before opening it.

> [!question] 1. The night restart  
> Pump B had two jobs: a motor repair and removal of a small drain valve. The motor permit is closed. The valve permit is suspended and filed elsewhere, and handover does not mention it. At night, pump A fails. The operator sees the closed motor permit, starts pump B, and solvent sprays out.
>
> Name the active failure and two latent conditions. What was needed before the start?

> [!check]- Answer & Why  
> **[Inference]**
>
> - **Active failure:** starting pump B. It had an immediate effect, although it may have looked reasonable from what the operator knew.
> - **Latent conditions:** permits for the same pump kept apart, and a handover that left out unfinished work. The lack of a physical lock preventing restart is a third.
> - **Before starting:** account for every job on the pump, confirm the drain valve is back and the joint is tight, and only then remove isolations through the site's procedure.
>
> A closed motor permit says nothing about the valve job.

> [!question] 2. "It's only for a week"  
> A rigid pipe on a hot, pressurised line is swapped for a flexible hose. The hose label shows a high enough pressure limit, and the shift lead signs. A water spray meant to absorb leaking vapour reaches 10 m high. The hose connection is 18 m up.
>
> Is the change acceptable? Does the spray count as protection here?

> [!check]- Answer & Why  
> **[Inference]**
>
> - **Do not start on this evidence.** A hose differs from a rigid pipe in ways that may matter: movement, support, heat resistance and chemical compatibility. A pressure limit answers only one question.
> - It needs review by someone with the right knowledge who is not pushing the change, plus an owner and an end date.
> - **The spray fails the "able?" test** for this leak point, because 10 m does not reach 18 m.

> [!question] 3. The proud poster  
> A site has gone 900 days without an injury serious enough to keep someone off work. Its checklist says "gas detection: installed." Four of its 12 detectors are switched off because of false alarms. A contractor office sits beside a tank of flammable liquid.
>
> What does the 900-day figure show? Identify one hole and one siting concern.

> [!check]- Answer & Why  
> **[Inference]**
>
> - The figure is a **lagging injury metric**: it counts harm that has already happened. It does not show that the tank's contents will stay contained.
> - **Hole:** the switched-off detectors fail "in service?". This is a latent condition. The other eight still need their coverage and function checked.
> - **Siting concern:** people in the office may be within reach of a fire or explosion. Check whether the office needs to be there and what protection it gives.

> [!question] 4. Which idea do you reach for?
>
> - **a.** A new seal has the same shape but is made of a different material.
> - **b.** A worker will reach into a mixer. Power is off, but a heavy blade is still raised.
> - **c.** A repair is half finished when the shift ends.
> - **d.** A small leak became a disaster, and someone says, "We found the loose bolt, so we're done."

> [!check]- Answer & Why  
> **[Inference]**
>
> - **a. Management of change** (catch, review, approve, then start). Matching shape does not establish like-for-like.
> - **b. Isolation and lockout.** Make the raised blade safe by lowering or blocking it, then lock, tag and prove. Switching off power does not remove gravity.
> - **c. Permit status and shift handover.** Record the unfinished state and explain it face to face.
> - **d. Later barriers.** The bolt may explain the start. Ask why the release was not stopped or limited, and why people were in its path.

### Novel Transfer Challenge

This setting is new. **Ammonia** is a toxic gas that some plants use for refrigeration.

> [!question] The frozen-food plant
>
> - The plant praises three years without a serious worker injury.
> - A section of ammonia pipe was recently replaced with the same size in a different metal. Purchasing approved it.
> - The leak siren was silenced after repeated false alarms.
> - A valve repair was suspended. The handover note says only "compressor work done," referring to a separate electrical job.
> - The night break room shares a wall with the compressor room.
> - At 2 a.m. an operator restarts the system. Ammonia leaks and reaches the break room.
>
> 1. What could get out, what should stop it, and who is in its way?
> 2. Which facts are possible holes? Where is the active failure?
> 3. A manager says the new pipe caused the leak. Do you agree?
> 4. What must happen before another restart?

> [!check]- Answer & Why  
> **[Inference]**
>
> 1. **Hazard:** ammonia. **Barriers:** sound pipe and valves, work controls that prevent an early restart, leak detection and warning, and separation or shelter. **In the way:** people in the break room, and anyone else the gas can reach.
> 2. **Possible holes:** an unreviewed material change, a silenced siren, incomplete handover and a break room close to the hazard. The injury record may encourage false confidence, but the facts do not show that it did. The **restart** is the front-line action with an immediate effect. That alone does not make the operator the whole cause.
> 3. **Not yet.** Purchasing approval does not show that a competent person reviewed the metal, so the change is a concern. The unfinished valve is another possible leak path. Inspection has to establish where the gas escaped.
> 4. Keep the system stopped and made safe by qualified people. Find the leak point. Account for every job, review the pipe change, restore a working alarm and deal with the cause of the false alarms. Reassess who needs to be next to the compressor room. Then show evidence that each fix works.

**Final checkpoint:** without looking, explain to someone why "the operator restarted it" and "nothing was in place to stop the restart" are different findings. Then apply that difference to an example of your own. If that is hard, go back to the Swiss cheese unit's active and latent distinction first.


# Judging Barriers: From Checklists to Real Protection

## Which Safeguard Is Stronger?

## Which Safeguard Is Stronger?

### Advance Organizer

You already know how to find **why** something failed. Parts crack by fatigue or snap in a brittle way, metals corrode, and plant accidents happen when holes in several barriers line up (the Swiss cheese model). This unit asks the next question: **of all the fixes people propose, which would you trust most?**

Two refreshers:

- **Flixborough (1974):** a temporary bypass pipe, installed without proper engineering review, failed and released a very large amount of hot flammable liquid.
- **Texas City (2005):** a refinery with improving personal-injury numbers still had serious weaknesses in how it controlled its process, and an explosion killed 15 people.

A list of fixes after accidents like these can be long. A long list is not necessarily a strong one.

### Entry Prediction

*This scenario is invented for teaching.* A pump moves flammable liquid. A small side pipe, welded to the main line, once fed a sampling tap that nobody has used for years. The pump vibrates, a fatigue crack grew from the edge of the weld (the weld toe), and liquid sprayed out. It did not catch fire this time.

<!-- tapestry-visual:start id=ch08.it01.v1 -->
![A pump with a cracked unused side pipe, surrounded by a low wall, a gas detector linked to an automatic valve, and an operator beside a hand valve.](Attachments/ch08_it01_v1.jpg)
*Each fix acts at a different place and needs different things to go right.*
<!-- tapestry-visual:end id=ch08.it01.v1 -->

> [!question] Commit before reading on  
> Rank these five fixes from strongest to weakest, and write one reason for your top and bottom choices.
>
> - **A.** Retrain operators to spot leaks and close the hand valve.
> - **B.** Issue flame-resistant clothing.
> - **C.** Fit a gas detector that automatically closes a valve.
> - **D.** Build a low wall around the pump to hold spilled liquid.
> - **E.** Remove the unused side pipe and seal the main line properly.

> [!check]- Answer & Why  
> A sound default ranking is **E, D, C, A, B**.
>
> E deletes the thing that cracked, so nothing has to happen on the day for it to work. B does nothing until there is already a fire, and then only helps a person who is wearing the clothing. The middle three differ in **how many things must go right at the moment of need**. The rest of the unit builds that test.

### Intuition to Formalism

#### Concrete: follow each fix through the bad moment

Picture the instant the liquid starts spraying, and ask what each fix needs.

| Fix | What must go right at that moment? |
| --- | --- |
| E. Remove side pipe | Nothing. That leak cannot start. |
| D. Low wall | The wall is intact and any drain through it is closed. |
| C. Detector and valve | The detector senses the leak, the signal arrives, power is available, and the valve moves. |
| A. Retraining | A person is nearby, notices, understands, decides correctly, reaches the valve, and closes it in time. |
| B. Clothing | The person wore it. It protects that person only, and the leak and fire carry on. |

The lists get longer and more dependent on people as you move down.

#### Representational: the ladder

The **hierarchy of controls** is a standard ranking of fixes, from most to least dependable. "Control" here means anything that keeps a hazard from hurting people.

| Rung (strongest first) | Plain meaning | Pump example |
| --- | --- | --- |
| 1. **Elimination** | Remove the danger or the source of the problem | Remove the unused side pipe |
| 2. **Substitution** | Swap in something less dangerous | Use a liquid that does not burn easily, if the process allows |
| 3. **Engineering controls** | Physical equipment that contains, separates or stops | Low wall; detector and valve |
| 4. **Administrative controls** | Rules, training, permits, checklists, signs | Retraining |
| 5. **Personal protective equipment (PPE)** | Items a person wears | Flame-resistant clothing |

#### Representational: designing the danger out

**Inherently safer design** means changing the process or product so there is less danger to control in the first place. It has four common moves.

| Move | Meaning | Example |
| --- | --- | --- |
| **Minimize** | Keep less of the dangerous thing | Store one day's supply, not one month's |
| **Substitute** | Use something less dangerous | Water-based cleaner instead of flammable solvent |
| **Moderate** | Handle it under milder conditions | Ship it diluted, or run at lower pressure |
| **Simplify** | Remove things that can fail or be done wrong | Delete an unused pipe connection |

Flixborough shows why *minimize* matters. Only a small fraction of the liquid reacted on each pass through the reactors, so a great deal had to keep circulating. The broken pipe had a huge supply behind it.

#### Representational: three kinds of barrier

When a danger remains, barriers are sorted by **how they work**:

- A **passive barrier** works just by being there. Nothing senses, switches or moves. Examples: a spill wall, fire-resistant coating, a thicker pipe.
- An **active barrier** must detect a condition and then do something. Examples: sprinklers, an automatic shut-off, a relief valve (a valve that pops open by itself when pressure gets too high).
- A **procedural barrier** needs a person to do the right thing. Examples: following a checklist, answering an alarm, isolating energy before maintenance.

PPE sits with the procedural group for this test: the clothing needs no moving parts, but it works only if someone chose it correctly and put it on.

#### Abstract: the invariant rule

```mermaid
flowchart TD
    A["Proposed fix"] --> B{"Does it remove or shrink the danger,<br/>or delete the way it gets out?"}
    B -- Yes --> C["1st choice:<br/>Inherently safer design"]
    B -- No --> D{"Must a person do something<br/>right for it to work?"}
    D -- Yes --> E["4th choice:<br/>Procedural or PPE"]
    D -- No --> F{"Must something sense,<br/>switch or move?"}
    F -- Yes --> G["3rd choice:<br/>Active"]
    F -- No --> H["2nd choice:<br/>Passive"]
```

> **Rule:** Prefer fixes that remove the hazard. Failing that, prefer fixes that need the fewest things, especially the fewest human actions, to go right at the moment of need.

### First-Principles Mechanism & Misconceptions

#### Why the ranking works

Every requirement is a **possible hole in the cheese slice**. A detector can be disconnected. A valve can stick. A person can be elsewhere, tired, rushed or given a misleading reading. A removed pipe has none of these ways to fail, because there is no pipe.

People are not careless by nature. A procedure asks them to be right **every time**, including at 3 a.m., during a shift handover, or in the confusion of a startup.

#### Misconception 1: "Training and PPE are as good as removing the hazard"

> [!question] Predict  
> A manager says: "Every operator is now trained and wears flame-resistant clothing. The side pipe can stay." What is still true about the pipe?

> [!check]- Answer & Why  
> **Everything that made it crack is still true.** The pump still vibrates, the weld toe still concentrates stress, and a new crack can still start and grow.
>
> **Refute:** training changes what a person knows, and clothing changes what reaches their skin. Neither changes the load cycles on the weld or the amount of liquid that can escape.
>
> **Repair:** remove the pipe. Keep training and clothing as backup for the dangers that remain, since the main line still carries flammable liquid.

#### Misconception 2: "The checklist is complete, so the plant is protected"

A line reading "side pipe inspected" is a procedural barrier. The tick records that someone reports having looked. It does not hold the liquid in. An inspection helps only if the method can detect the crack while it is still smaller than the critical size, the checks come often enough to catch it in that window, and someone acts on what they find.

#### Boundary conditions: where the ladder can mislead you

- **The fix must match the failure.** "Make the side pipe from stronger steel" sounds like a solid physical fix. But the fatigue life of an as-welded joint depends very little on the strength of the steel, and stronger steel is often *less* tough. Stronger does not mean tougher or longer-lasting here.
- **A high rung can be badly built.** A wall that is too low, cracked or left with an open drain is weak, even though it is passive.
- **A substitute can move the danger.** At Bhopal the leaked chemical was methyl isocyanate (MIC). Another route to the same pesticide avoids making MIC, but it still uses phosgene, which is also highly toxic.
- **A ranking is not a full plan.** The wall ranks above the automatic valve for dependability, yet only the valve stops the flow. Real designs often need both.
- **Timing changes cost.** Designing a danger out is usually easiest before anything is built. Changing a running plant may take new parts, long lead times and its own safety review (management of change).

### Contrasting Cases

The first hazard is a new pressure vessel that must be tested for leaks and strength. The second is a steel lifting bracket used outdoors in cold weather, where the steel may pass below its ductile-to-brittle transition temperature.

| Proposed fix | Type | Why |
| --- | --- | --- |
| Test the vessel with water instead of compressed air | **Inherently safer** (substitute) | Water barely compresses, so far less energy is stored if the vessel bursts. |
| Keep the air test and add a blast wall | **Passive**, and a **non-example** of inherently safer design | The wall may protect people well, but the stored energy is unchanged. |
| Make the bracket from a steel that stays tough below the coldest expected day | **Passive** (built into the part) | The protection is present on every lift, with no decision needed. The load is still there. |
| Rule: "Do not lift when it is colder than −10 °C" | **Procedural** | Someone must check the temperature, remember the rule and be willing to stop. |

The non-example matters: **adding safety equipment is not the same as reducing the danger.**

### Faded Example

A steel bolt holds a copper bracket in salty spray. The steel is the anode in a galvanic couple, so it corrodes. Its cross-section shrinks, and the stress on what remains rises.

Proposed fixes:

- **P.** Inspect every three months and replace thinned bolts.
- **Q.** Fit an insulating sleeve and washer between the bolt and bracket.
- **R.** Redesign with a suitably strong fastener whose metal closely matches the bracket.
- **S.** Install a timed pump that rinses the joint with fresh water.

**First step, worked for you:** R removes the strong mismatch between the two metals, which is what drives the fast attack. It changes the design so there is much less danger to control. R is the **inherently safer** choice.

> [!question] Finish the job  
> Classify Q, S and P as passive, active or procedural. Then rank all four fixes and name one thing you would still check about R.

> [!check]- Answer & Why
>
> - **Q is passive.** The sleeve breaks the metal-to-metal path just by being there. It can still be damaged or left out during reassembly.
> - **S is active.** A timer must switch on, the pump must run and water must be available. It also wets the joint, so salt-free water and good drainage matter.
> - **P is procedural.** A person must come on time, find the thinning and act.
>
> **Ranking: R, Q, S, P.** For R, check that the new fastener carries the design load and resists cracking in salty conditions. Removing one failure route must not introduce another.

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Why does a passive barrier usually rank above a procedural one? Explain without using the words "better" or "reliable."

> [!check]- Answer & Why  
> A passive barrier works by its presence, so few things have to happen at the moment of need. A procedural barrier needs a person to notice, decide and act correctly, and each of those steps can fail. Passive barriers can still fail through damage or poor design.

> [!question] 2. Discrimination  
> Sort each one: inherently safer, passive, active or procedural.
>
> - (i) A relief valve.
> - (ii) An electronic alarm that tells an operator to close a valve.
> - (iii) Fire-resistant coating on a steel column.
> - (iv) Cutting stored solvent from a month's supply to a day's.

> [!check]- Answer & Why
>
> - (i) **Active:** a part must move when pressure rises.
> - (ii) **Procedural:** the alarm is electronic, but protection happens only if a person acts.
> - (iii) **Passive:** it slows heating of the steel just by being there.
> - (iv) **Inherently safer** (minimize): there is less fuel to burn. Check that more frequent deliveries do not add a serious new hazard.

> [!question] 3. Spiral link: Bhopal  
> On the night of the release, refrigeration was off, the gas scrubber (a unit that washes toxic gas out with chemicals) was not working effectively, and the flare (a burner for released gas) was disconnected. Which kind of change would have limited the harm even with all three out of service? Why?

> [!check]- Answer & Why  
> **Minimizing the stored MIC**, ideally by making it only as it is used. Gas that is not there cannot be released, whatever state the equipment is in.
>
> The three safeguards needed to be connected, running and adequate for the size of the release. Restoring them matters, but it leaves the large stored quantity in place.

> [!question] 4. Novel transfer: design, process and safety  
> A bracket welded from three pieces keeps cracking by fatigue at the welds. An engineer proposes making it as **one piece**. You need 40,000.
>
| Process | Fixed cost | Cost per part |
| --- | --- | --- |
| Additive (3D printing) | $200 | $60 |
| Casting | $12,000 | $8 |
>
> A colleague says, "Print them all. At 40,000, the cost per printed part will collapse, as it does with molding."
>
> (a) What kind of safety improvement is the one-piece design? (b) Which process is cheaper? (c) What must still be checked?

> [!check]- Answer & Why  
> **(a)** It is **simplification**: the welds, with their toe flaws and locked-in stress, are gone. The load and vibration remain, so it does not eliminate every route to fatigue.
>
> **(b)** The crossover quantity is
>
> $$
> Q = \frac{12{,}000 - 200}{60 - 8} \approx 227
> $$
>
> At 40,000 parts, printing costs about $60.01 each and casting $8.30 each. The totals are about $2,400,200 and $332,000. The colleague is wrong because spreading the fixed cost cannot push unit cost below the $60 variable cost. More printers add capacity, not savings.
>
> **(c)** Casting can leave porosity, especially at thick hot spots. Check section thickness and feeding by risers, inspect with a non-destructive method that can find flaws smaller than the critical size, and test the new shape under cyclic loading.

> [!question] 5. Judge the report  
> An accident report recommends: "Remind staff to be careful, add a line to the daily checklist, and issue thicker gloves." The injury was a hand crushed while clearing a jam in a powered press. What is the gap, and what two stronger fixes would you propose?

> [!check]- Answer & Why  
> **The gap:** all three depend on a person, and none stops the press from moving while a hand is inside.
>
> **Stronger options:** redesign the feed so parts do not jam, or so clearing never requires reaching in (elimination). Add a fixed guard that blocks access (passive), or a guard door that cuts power and stops the motion before anyone can reach it (active). For jam clearing, also require energy isolation and lockout (procedural), as backup to the physical changes.

### Retention Anchors

**Primitives**

- **Hierarchy of controls:** elimination, substitution, engineering, administrative, PPE.
- **Inherently safer design:** minimize, substitute, moderate, simplify.
- **Passive** works by being there, **active** must sense and move, **procedural** needs a person.

**Causal edges**

- Less dangerous material present → less that can be released.
- More requirements at the moment of need → more ways for a fix to fail.
- Fix that does not address the failure mechanism → the failure can recur, whatever its rung.

**Refuted**

- "Training and PPE equal removing the hazard." They leave the hazard in place.
- "A completed checklist means protection." A tick contains nothing.
- "Stronger steel is a safer fix." Strength is not toughness or weld fatigue life.
- "Printing gets cheap at volume like molding." Its variable cost sets a floor.

**One question to carry forward:** *What has to go right, and who has to do it, for this fix to work?*

## Independent or Illusory? Shared Causes and Dormant Failures

## Independent or Illusory? Shared Causes and Dormant Failures

### Advance Organizer

You can already rank safeguards by strength: removing a hazard usually beats a passive barrier (one that needs no action to work), which beats an active one (something must move or switch), which beats a procedure (someone must act correctly). This unit asks a second question: **when you count two safeguards, do you really have two?**

In the Swiss cheese picture, each safeguard is a slice with holes, and an accident needs the holes to line up. It is tempting to assume each slice gets its holes separately. Two things break that assumption:

- **One cause punches holes in several slices at once.**
- **A hole opens silently** and stays open until the day the slice is needed.

> [!question] Entry Prediction  
> A steel vessel holds gas under pressure. If the pressure climbs too high, the shell can tear open. Two safeguards stand in the way: a high-pressure alarm (A) and an automatic shutoff (B). Each one fails 1 time in 10 when it is really needed.
>
> How often will **both** fail? Choose and give a reason: (a) 1 in 5, (b) 1 in 20, (c) 1 in 100, (d) cannot tell yet.

> [!check]- Answer & Why  
> **(d), cannot tell yet.** The answer is 1 in 100 only if A's failure has nothing to do with B's failure. If both read the same pressure sensor and that sensor is dead, they fail together. The two "1 in 10" figures alone do not say how often the failures coincide.

### Intuition to Formalism

A **demand** is a moment when a safeguard is really needed. Here, it is each time the pressure climbs too high.

#### Concrete: count 100 demands

**Worked example, with A and B fully separate.**

1. Imagine 100 demands. Counting cases is easier than juggling percentages.
2. A fails 1 time in 10, so it fails on **10** of them.
3. Look only at those 10. B has no connection to A, so it still fails at its usual 1 in 10. That gives **1** demand.
4. Both fail on **1 demand in 100**.

Step 3 carries the whole argument. It is allowed only because A failing tells you nothing about B.

#### Representational: the same count as boxes

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 310" width="100%" role="img" aria-label="(svg_diagram) Two grids of 100 demands comparing separate failures with shared failures">  
<title>(svg_diagram) 100 demands: separate failures versus a shared cause</title>  
<rect x="0" y="0" width="600" height="310" fill="`#ffffff`" />  
<rect x="40" y="230" width="200" height="20" fill="`#f4b266`" />  
<rect x="220" y="50" width="20" height="200" fill="`#8ec5f0`" />  
<rect x="220" y="230" width="20" height="20" fill="`#b3261e`" />  
<rect x="360" y="230" width="100" height="20" fill="`#f4b266`" />  
<rect x="460" y="230" width="100" height="20" fill="`#b3261e`" />  
<rect x="460" y="210" width="100" height="20" fill="`#8ec5f0`" />  
<path d="M40 50H240V250H40Z M40 70H240 M40 90H240 M40 110H240 M40 130H240 M40 150H240 M40 170H240 M40 190H240 M40 210H240 M40 230H240 M60 50V250 M80 50V250 M100 50V250 M120 50V250 M140 50V250 M160 50V250 M180 50V250 M200 50V250 M220 50V250" fill="none" stroke="`#555555`" stroke-width="1" />  
<path d="M360 50H560V250H360Z M360 70H560 M360 90H560 M360 110H560 M360 130H560 M360 150H560 M360 170H560 M360 190H560 M360 210H560 M360 230H560 M380 50V250 M400 50V250 M420 50V250 M440 50V250 M460 50V250 M480 50V250 M500 50V250 M520 50V250 M540 50V250" fill="none" stroke="`#555555`" stroke-width="1" />  
<g font-family="sans-serif" font-size="14" fill="`#111111`" text-anchor="middle">  
<text x="140" y="34">Separate causes</text>  
<text x="460" y="34">Half of failures shared</text>  
<text x="140" y="270">Both fail: 1 box</text>  
<text x="460" y="270">Both fail: about 5 boxes</text>  
<text x="300" y="298">Orange: only A fails. Blue: only B fails. Red: both fail.</text>  
</g>  
</svg>

In both grids, A fails on 10 boxes and B fails on 10 boxes. **Each device is exactly as reliable as before.** Only the overlap changed.

#### Abstract: the rule

**Barrier independence** means that knowing one safeguard has failed does not change the chance that another has failed. It must also not be disabled by whatever started the trouble. Only then may you multiply:

$$
P(\text{both fail}) = P_A \times P_B
$$

Here $P$ means the chance of failing on a demand, written as a fraction.

A **common-cause failure** is one cause that disables two or more safeguards together. If that cause has chance $c$, and $a$ and $b$ are the chances of each device's own separate fault when the shared cause is absent:

$$
P(\text{both fail}) = c + (1-c)\,a\,b
$$

The result can never be smaller than $c$. **The shared cause sets a floor.**

### First-Principles Mechanism & Misconceptions

#### Why the floor appears

Suppose half of each device's failures come from one shared cause. Now count 1000 demands.

| Out of 1000 demands | Fully separate | Half of failures shared |
| --- | --- | --- |
| A fails | 100 | 100 |
| B fails | 100 | 100 |
| Both fail from the shared cause | 0 | 50 |
| Both fail by coincidence | 10 | about 3 |
| **Both fail, total** | **10** | **about 53** |
| Add a third identical device: all fail | 1 | about 50 |

**Misconception: "Every added safeguard multiplies protection."**

- **Predict:** A third identical device should cut the failures tenfold.
- **Refute:** With the shared cause, it moves them only from about 53 to about 50. The third device is knocked out by the same thing as the first two.
- **Repair:** Attack the shared part. Use a different working principle, a separate connection, a separate power supply or different people. Better still, reduce the hazard itself, for example by holding less gas or running at lower pressure.

#### Where to hunt for shared causes

```mermaid
flowchart LR
  S["Same sensor or connection"] --> A["Safeguard A fails"]
  S --> B["Safeguard B fails"]
  P["Same power or air supply"] --> A
  P --> B
  H["Same people or maintenance job"] --> A
  H --> B
  L["Same fire, flood or blast area"] --> A
  L --> B
  OA["A's own faults"] --> A
  OB["B's own faults"] --> B
  A --> X["No protection left"]
  B --> X
```

Materials add a quieter version. Two identical bolts see the same load cycles, the same moisture and the same manufacturing batch, so they can weaken at similar times. When one breaks, the other carries its share, and its stress rises.

#### Dormant failures: the hole nobody can see

A running pump that breaks is noticed quickly. A **dormant** safeguard sits idle until a demand: a relief valve (a spring-loaded valve that opens on high pressure), a fire pump, a backup generator. It can be broken for months while looking normal.

A **proof test** deliberately makes the safeguard do its job, or safely imitates a demand, to find hidden faults so they can be repaired.

Suppose a shutoff valve develops a hidden fault at a rate $\lambda = 0.1$ per year. In plain words, of 100 such valves that work today, about 10 will be stuck a year from now. Just after a good test, the chance that yours is dead is near zero. It then climbs steadily until the next test.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 620 290" width="100%" role="img" aria-label="(svg_diagram) Sawtooth graph of the chance a safeguard is dead, for yearly and three-monthly proof tests">  
<title>(svg_diagram) Chance of a hidden fault rises between proof tests and resets at each test</title>  
<rect x="0" y="0" width="620" height="290" fill="`#ffffff`" />  
<path d="M60 40V220H570" fill="none" stroke="`#111111`" stroke-width="1.5" />  
<path d="M60 220L310 60V220L560 60V220" fill="none" stroke="`#b3261e`" stroke-width="2.5" />  
<path d="M60 220L122.5 180V220L185 180V220L247.5 180V220L310 180V220L372.5 180V220L435 180V220L497.5 180V220L560 180V220" fill="none" stroke="`#1565c0`" stroke-width="2" />  
<path d="M60 140H560" fill="none" stroke="`#b3261e`" stroke-dasharray="6 5" />  
<path d="M60 200H560" fill="none" stroke="`#1565c0`" stroke-dasharray="3 4" />  
<g font-family="sans-serif" font-size="13" fill="`#111111`">  
<text x="20" y="64">10%</text>  
<text x="28" y="144">5%</text>  
<text x="34" y="224">0</text>  
<text x="70" y="30">Chance the valve is dead</text>  
<text x="300" y="240">1 year</text>  
<text x="535" y="240">2 years</text>  
<text x="70" y="133" fill="`#b3261e`">Yearly test: average 5%</text>  
<text x="330" y="270" fill="`#1565c0`">Test every 3 months: average 1.25%</text>  
<text x="60" y="270" fill="`#b3261e`">Red: test yearly</text>  
</g>  
</svg>

Each tooth is a triangle. The average height of a straight climb from zero is half its peak. So, for a test interval $T$:

$$
P_{\text{average}} \approx \frac{\lambda T}{2}
$$

**Worked example.**

1. Yearly testing: the peak is $0.1 \times 1 = 10\%$, so the average is **5%**.
2. Testing every 3 months ($T = 0.25$ year): the peak is $2.5\%$, so the average is **1.25%**.
3. The valve itself is no better. Faults are simply **found sooner**.

**Boundary conditions.** The shortcut assumes faults strike at a steady random rate, $\lambda T$ is small (about 0.1 or less), and each test finds every fault and leaves the device as good as new.

- **Incomplete tests matter.** Pressing an alarm's test button may check the horn but not the sensor. Suppose the yearly test catches only 80% of faults, and the rest stay hidden until replacement at 10 years. The average is then roughly 4% from the tested part plus 10% from the untested part, about 14% instead of 5%.
- **Testing has its own risk.** The device may be unavailable during the test, or be left switched off afterwards. Plan temporary cover and confirm it is back in service. One person making the same mistake on both devices is a common cause.
- **Multiplying averages is slightly optimistic.** Two separate devices tested at the same moment are both most likely to be dead just before that test. The true average overlap is about a third higher than the product of their averages.

**Misconception: "It is fitted and ticked on the checklist, so it protects us."**

- **Predict:** A complete list of installed safeguards means the vessel is covered.
- **Refute:** A tick showing a valve is *present* cannot reveal that it is seized, or that its alarm and shutoff share one sensor.
- **Repair:** For each safeguard, ask two questions. When did it last actually do its job, and what was found? What does it share with the others?

#### Your turn: faded examples

> [!question] Faded Example 1: shared cause  
> Two gas detectors each fail on 50 of 1000 demands. A shared cause produces 20 of those failures. So each has 30 separate failures among the remaining 980 demands. About how many demands find both dead? Compare this with fully separate detectors.

> [!check]- Answer & Why  
> Shared: **20**. Coincidence: $30 \times 30 / 980 \approx 1$. Total: **about 21 in 1000**.  
> Fully separate: $0.05 \times 0.05 = 0.0025$, or **2.5 in 1000**. The shared cause makes the pair about 8 times worse and supplies almost all the remaining risk.

> [!question] Faded Example 2: proof test  
> A fire pump develops hidden faults at 0.2 per year. Find its average chance of being dead with yearly testing and with monthly testing.

> [!check]- Answer & Why  
> Yearly: $0.2 \times 1 / 2 = 10\%$. Monthly: $0.2 \times \tfrac{1}{12} / 2 \approx 0.83\%$. A shorter interval gives a fault less time to hide. This assumes a complete test. The yearly value is at the rough edge of the shortcut, since $\lambda T = 0.2$.

### Contrasting Cases

| Case | Looks like | Actually | Why |
| --- | --- | --- | --- |
| Alarm and automatic shutoff fed by one pressure sensor | Two safeguards | **One** at the sensor | A dead sensor blinds both |
| Fukushima Daiichi, 2011: many backup diesel generators | Plenty of spares | **Shared place** | The tsunami flooded most generators or their electrical equipment. An air-cooled one at Unit 6, on higher ground, survived |
| Buncefield, England, 2005: fuel tank level gauge plus separate high-level shutoff switch | Two safeguards | **One already stuck, one dormant** | The gauge stuck. The switch could not work because a padlock needed to hold its lever in position was missing. The tank overflowed and the vapor exploded |
| **Non-example** of a shared-sensor pair: electronic shutoff plus spring relief valve on its own connection | Two safeguards | **Close to two** | The relief valve needs no sensor signal or electricity. They could still share a cause, such as sticky material plugging both connections |

#### Rereading two disasters you know

**Bhopal, 1984.** Water entered a tank of methyl isocyanate, a highly toxic and reactive liquid, and a runaway reaction followed. The cooling system was shut down, the flare (which burns escaping gas) was out of service, the scrubber (which neutralizes gas) was not working adequately, and the water spray could not reach high enough. These were different devices, so a list would count several safeguards. [Inference] Cost pressure and weakened maintenance acted as a shared cause across several of them.

**Piper Alpha, 1988.** A relief valve had been removed for testing, leaving a temporary cover on the pipe. The night shift did not know and started the pump, fuel leaked, and it ignited. The explosion cut the main power, disabling the electric fire pumps. The backup diesel pumps had been set to manual start to protect divers, and fire prevented anyone from starting them. Two kinds of pump looked independent, but **one explosion defeated both routes to water**.

### Exit Check

Answer from memory before opening each box.

> [!question] 1. Mechanism recall  
> Why can you multiply two failure chances for independent safeguards, and why does a shared cause spoil the result?

> [!check]- Answer & Why  
> With independence, among the demands where A fails, B still fails only at its usual rate, so you take a fraction of a fraction. A shared cause means that A having failed raises the chance that B has failed too. The overlap can then never drop below the chance of the shared cause.

> [!question] 2. Discrimination  
> Which pair is closest to independent for stopping a tank overfilling?  
> (a) Two identical level sensors on one connecting pipe.  
> (b) An operator reads the level gauge, then a supervisor signs after reading the same gauge.  
> (c) An electronic level shutoff, plus a float switch of a different design with its own connection, power and shutoff valve.

> [!check]- Answer & Why  
> **(c).** It separates the working principle, connection, power and final valve. In (a), one blockage can fool both sensors. In (b), two people share one gauge, so a stuck reading fools both. (c) still needs checks for shared maintenance and location, and both switches need proof testing.

> [!question] 3. Novel transfer: structural failure  
> A walkway hangs from two high-strength steel rods, plated in the same batch and exposed to salty, wet air. Together they carry 40 kN (40,000 newtons), shared equally. Each has a cross-sectional area of 200 mm². A report says: "Each rod has a 1 in 1000 yearly chance of failure, so losing both is 1 in a million." Judge this claim.

> [!check]- Answer & Why  
> **The multiplication is not justified.**
>
> - The rods share a batch (a plating process can let in hydrogen and make high-strength steel brittle), a corrosive environment and the same load cycles.
> - One failure changes the other's risk. Stress starts at $20{,}000 / 200 = 100$ MPa. If one rod breaks, the survivor carries $40{,}000 / 200 = 200$ MPa, plus a brief jolt.
> - A cracked or broken rod that goes unnoticed leaves no real backup, so inspection matters.
>
> Check whether one rod can hold the jolt and ongoing load, including with cracks or corrosion. Inspect both, and reduce what they share. A stronger grade is not automatically safer, since it can be less tough and more prone to hydrogen damage.

> [!question] 4. Novel transfer: test interval  
> A gas detector develops hidden faults at 0.05 per year. You need an average chance of being dead of no more than 1%. What is the longest test interval? What could defeat your answer if there are two such detectors?

> [!check]- Answer & Why  
> Rearrange $P = \lambda T / 2$ to get $T = 2P/\lambda = 2 \times 0.01 / 0.05 = 0.4$ year, about **4.8 months**. Testing every 4 months meets it, if the test is complete.  
> A shared cause can defeat it, for example one technician setting both detectors against the wrong reference gas. Testing more often with the same wrong gas would repeat the error.

> [!question] 5. Spiral link: Piper Alpha  
> The relief valve was removed so that it could be checked. What does this teach about proof testing?

> [!check]- Answer & Why  
> Testing keeps dormant safeguards honest, but it can also **remove protection while the work is under way**. The missing valve must be made visible through the permit to work and shift handover, and the equipment must be locked so it cannot be started. Otherwise a task meant to restore a barrier leaves a hidden hole.

### Retention Anchors

**Primitives**

- **Independent:** one failure tells you nothing about the other, and the initiating trouble does not disable the safeguard.
- **Common cause:** one thing defeats several safeguards.
- **Dormant fault:** broken but unnoticed until a test or a demand.
- **Proof test:** make it do its job, completely, then restore it.

**Causal edges**

- Separate causes → failure chances multiply.
- Shared cause → a floor that identical copies cannot get below.
- Longer test interval → more time hidden → higher average chance of being dead, about $\lambda T/2$.
- Shared load, batch or environment → "spare" structural parts weaken together.

**Refuted**

- "More safeguards always multiply protection." Only independent ones do.
- "Fitted and ticked means working." A dormant fault can pass a visual check.

**Hunt before you multiply:** sensor, supply, people, maintenance, place and load.

## The Bow-Tie: Before and After Loss of Control

## The Bow-Tie: Before and After Loss of Control

### Advance Organizer

**Goal.** Given a system you have never seen, you will draw a one-page picture of how things go wrong, put each safeguard on the correct side, and spot where there is no safeguard at all.

**You need two earlier ideas.**

- **Swiss cheese (ch07.it02):** each barrier has holes, from active errors or latent conditions, and harm gets through when the holes line up.
- **Safeguard strength (ch08.it01):** removing or shrinking a hazard, or using a passive barrier, is generally more dependable than relying on someone following a procedure.

**When to use this.** Use it when a system holds something that can hurt people (pressure, toxic material, flammable material, a heavy load) and you need to ask what stands between it and them.

**Start with a concrete failure.** A depot pumps liquid propane through a steel pipe. The pump shakes the pipe thousands of times an hour. At the toe of one weld (the edge where weld metal meets the pipe), a fatigue crack starts and grows a little with each cycle. One afternoon it breaks through the wall, and propane sprays out.

That breakthrough splits time in two. Before it, the propane was contained. After it, you are dealing with propane that is loose.

> [!question] Entry Prediction  
> The depot lists five safeguards:  
> (a) a scheduled dye-penetrant test of welds (a coloured liquid seeps into surface cracks and reveals them)  
> (b) a gas detector with an alarm  
> (c) a valve that closes automatically when gas is detected  
> (d) pipe supports that damp the vibration  
> (e) a deluge (a heavy water spray) over the storage tank
>
> Which of these can stop the crack from ever becoming a leak?

> [!check]- Answer & Why  
> Only **(a)** and **(d)**. Supports reduce the cyclic load that drives the crack, and testing can find the crack so it is repaired before it breaks through.
>
> (b), (c) and (e) do their work only once propane is already out. A closing valve reduces *how much* escapes, but it does nothing to the crack. All three are valuable, but none of them prevents the leak.

---

### Conceptual Why + Worked Example

#### The top event

The **top event** is the moment you lose control of the hazard. At the depot, the hazard is pressurised propane and the top event is "propane escapes the pipework."

It is neither the cause nor the harm:

| Item | Depot example | Role |
| --- | --- | --- |
| **Threat** (something that can cause the top event) | Fatigue crack growing | Comes before |
| **Top event** | Propane escapes | Control is lost |
| **Consequence** (harm that can follow) | Fire burns workers | Comes after |

A **bow-tie diagram** puts the top event in the middle, threats fanning in from the left and consequences fanning out to the right.

- **Preventive barriers** sit on a path between a threat and the top event. They make the loss of control less likely.
- **Mitigating barriers** sit on a path between the top event and a consequence. They make the harm less likely or less severe.

Each path is its own row of Swiss cheese slices. The bow-tie shows which holes must line up, and on which side of the loss of control.

#### The procedure, and why each step is there

| Step | Do this | Why |
| --- | --- | --- |
| 1 | Name the hazard | You cannot lose control of something you have not named |
| 2 | Name the top event | It fixes the dividing line between left and right |
| 3 | List threats, one path each | Different causes need different barriers |
| 4 | List consequences, one path each | Stopping one harm may not stop another |
| 5 | Place each safeguard on a specific path | A safeguard that fits no path is not protecting this event |
| 6 | Hunt for empty, thin and shared paths | This is where the diagram pays off |

**The placement test:** *Assume the safeguard works perfectly. Is the top event stopped on that path?*

- **Yes:** it is preventive (left).
- **No, but the harm afterwards is reduced:** it is mitigating (right).
- **Neither:** it is not a barrier for this top event.

#### Worked example: the propane depot

**Steps 1 to 4.** The hazard is pressurised, flammable propane. The top event is "propane escapes the pipework."

- **Threats:** (T1) vibration fatigue at a weld; (T2) corrosion under a pipe clamp that traps water; (T3) a truck drives off with the hose still connected.
- **Consequences:** (C1) a fire burns workers; (C2) a fire heats the storage tank until it bursts; (C3) vapor drifts to houses beyond the fence.

**Step 5: place each safeguard.**

| Safeguard | Placement | Rationale |
| --- | --- | --- |
| Damped pipe supports | Preventive, T1 | Smaller stress cycles mean slower crack initiation and growth |
| Dye-penetrant weld test, with repair | Preventive, T2 excluded, **T1 only** | Finds surface cracks at the weld; it does not look under the clamp |
| Lifting clamps to check and repaint | Preventive, T2 | Catches section loss before the wall is breached |
| Gas detector **plus** automatic valve | Mitigating, C1, C2, C3 | Limits the amount released |
| Ignition control (no flames, spark-proof equipment) | Mitigating, C1, C2 | The propane is already out; this removes a side of the fire triangle |
| Flame-resistant clothing | Mitigating, C1 | Reduces burn injury if a fire occurs |
| Tank deluge | Mitigating, C2 | Keeps the tank cool while a fire burns |
| "Days without injury" board | **Not a barrier** | It records past injuries and stops nothing |

Three placements deserve a closer look.

- **Ignition control feels preventive** because it "prevents fire." But the top event here is the escape, not the fire, so it belongs on the right.
- **Detector and valve are one barrier.** Detecting, deciding and acting must all happen. A siren that nobody responds to limits nothing.
- **A test is only a barrier if it is timely.** Suppose a crack takes about 6 months to grow from detectable to through the wall. A yearly test can miss its whole life. A 3-month interval gives about two chances to catch it, if the crack is above the method's detection limit.

To see why mitigation matters, suppose the leak runs at 2 kg/s. Closing the valve in 30 s releases about $2 \times 30 = 60$ kg. Closing it by hand after 10 minutes releases about $2 \times 600 = 1200$ kg. Neither prevents the leak, but the first releases 20 times less.

#### The picture

```mermaid
flowchart LR
  T1["T1: vibration fatigue"] --> P1["Damped supports"] --> P2["Weld crack test + repair"] --> TE{{"TOP EVENT: propane escapes"}}
  T2["T2: corrosion under clamp"] --> P3["Clamp checks + repaint"] --> TE
  T3["T3: truck drives off"] -. "NO BARRIER" .-> TE
  TE --> M1["Detect + auto-close valve"]
  M1 --> M2["Ignition control"]
  M2 --> M3["Flame-resistant clothing"] --> C1["C1: workers burned"]
  M2 --> M4["Tank deluge"] --> C2["C2: tank bursts"]
  M1 --> C3["C3: vapor reaches houses"]
```

**Step 6: expose the gaps.**

- **Empty path:** T3 has nothing. Wheel chocks plus an interlock (a device that keeps the truck's brakes locked while the hose is attached) would fill it.
- **Thin path:** C3 relies on the detector and valve alone.
- **Shared barrier:** that same detector and valve sits on all three consequence paths. One dead sensor removes it from all of them, so it needs proof testing.

**A tempting "fix" for T1:** "Use a higher-strength steel pipe." Stronger does not mean tougher. Higher strength often brings lower toughness and greater susceptibility to hydrogen embrittlement. At a welded joint it may also gain little fatigue life, because the weld-toe shape, small flaws and residual stress dominate. Reducing vibration and improving the weld detail attack the actual mechanism.

#### Two real disasters on the same frame

|  | Bhopal, 1984 (ch07.it01) | Piper Alpha, 1988 (ch07.it03) |
| --- | --- | --- |
| **Top event** | Toxic methyl isocyanate vapor escapes | Flammable condensate (liquid hydrocarbon) escapes |
| **Left-side failure** | Water reached the tank (the route is disputed); cooling that would have slowed the reaction was off | A relief valve had been removed, and the night shift did not know when they started that pump |
| **Right-side failure** | Gas-neutralising scrubber ineffective, burn-off flare out of service, water spray could not reach high enough | Fire walls not built to resist blast; fire-water pumps set to manual start |

In both, barriers were weak or absent on **both** sides. A drawn barrier shows intended protection, not protection that exists today.

---

### Faded Example

An ice plant uses pressurised ammonia, which is toxic, as its refrigerant.

**Threats**

- T1: a forklift strikes a low pipe.
- T2: corrosion under wet insulation.
- T3: a fitter opens a joint on a line that is still pressurised.

**Consequences**

- C1: workers inhale ammonia.
- C2: neighbours inhale ammonia.

**Safeguards on the plant's list**

- S1: steel crash posts around the low pipe
- S2: ammonia detector wired to a siren, with a practised evacuation
- S3: scheduled insulation removal and wall-thickness measurement, with repair
- S4: windsock and an upwind assembly point
- S5: a "safety first" poster beside the compressor

> [!question] Fill the blanks
>
> 1. Top event: ______
> 2. For each of S1 to S5: preventive, mitigating, or not a barrier, and on which path?
> 3. Which threat or consequence has no barrier? Propose one for each.

> [!check]- Answer & Why  
> **1.** "Ammonia escapes the refrigeration system." A choice such as "workers are poisoned" is a consequence and comes too late.
>
> **2.**
>
> - S1: **preventive, T1.** If the post stops the forklift, the pipe is never breached.
> - S2: **mitigating, C1.** The ammonia is already out; leaving shortens exposure time.
> - S3: **preventive, T2.** It finds section loss before the wall fails.
> - S4: **mitigating, C1.** It helps people move away from the higher concentration.
> - S5: **not a barrier.** A poster cannot by itself stop a path or reduce the harm.
>
> **3.** **T3 is empty.** Add a permit to work with energy isolation and lockout, including confirming the line is depressurised. **C2 is empty**, because an on-site siren and assembly point protect workers only. Options include an automatic shutoff valve to limit the release, and an off-site alarm with a neighbour response plan. A smaller ammonia inventory would also shrink the hazard itself.

---

### Boundary Conditions & Failure Modes

**1. A badly chosen top event wrecks the sorting.**

| Choice for the depot | Problem |
| --- | --- |
| "A crack starts" | Too early: it is one threat developing, and the other threats no longer fit |
| "Tank explodes" | Too late: the leak and fire barriers all appear "preventive" |
| "Propane escapes" | Useful: several threats lead in and several consequences lead out |

**2. Placement depends on the top event.** A pressure relief valve deliberately vents gas when pressure gets too high. If the top event is "vessel bursts," the valve is preventive. If it is "flammable gas is released," the valve opening *is* a release. Always read placement relative to the centre.

**3. Counting barriers misleads.** Five procedures that all depend on one tired operator are not five independent layers. Judge strength and independence as well as number.

**4. Some improvements sit on no single path.** Storing less propane is inherently safer design: it shrinks the hazard and reduces what every consequence path can do.

**5. The diagram has limits.** It does not tell you how likely each path is, and it can hide threats that only matter in combination. A threat you failed to list looks exactly like a threat that does not exist.

**The two misconceptions**

- **"Every safeguard prevents the event."** Deluges, evacuation and protective clothing do not. A site with only these will keep leaking.
- **"No safeguard merely limits the harm."** Many do only that, and it is a real job. When prevention fails, they decide whether you have a small release or a catastrophe.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> A workshop has a compressed-air receiver (a steel pressure tank). Take the top event as "the receiver shell ruptures."
>
> **Threats:** internal corrosion from condensed water; a failed pressure switch leaving the compressor running; fatigue at a welded fitting from repeated filling and emptying.
>
> **Safeguards:** daily water draining; a pressure relief valve; a yearly ultrasonic **wall-thickness** check (sound echoes measure how much metal remains); a block wall between the receiver and the workbenches.
>
> Place each safeguard and name the gap.

> [!check]- Answer & Why
>
> - **Water draining:** preventive, corrosion. It removes the electrolyte the corrosion cell needs.
> - **Relief valve:** preventive, overpressure. It acts before the shell ruptures. It sits dormant, so it needs proof testing.
> - **Thickness check:** preventive, corrosion, provided it reaches the thin spots and leads to repair or removal from service.
> - **Block wall:** mitigating. The shell still ruptures, but fewer fragments and less blast may reach people. Its value depends on it being strong and tall enough, and it does not protect anyone on the tank side.
>
> **Gap: fatigue.** A thickness measurement is not a crack search, because a cracked wall can still read full thickness. Add a suitable non-destructive crack test at the weld, at an interval shorter than the time a detectable crack takes to become critical.

> [!question] Transfer: a new kind of hazard  
> A crane lifts 1000 kg steel bundles 3 m above a shop floor. A manager proposes three safeguards: (1) a higher-strength hook, (2) a rule that nobody walks under a load, enforced by a barrier chain, (3) hard hats.
>
> Choose a top event, place each proposal, and judge it.

> [!check]- Answer & Why  
> **Top event:** "the suspended load is no longer held."
>
> 1. **Stronger hook: possibly preventive, not automatically better.** It helps only if overload of the hook is a real threat. A harder, stronger hook may be less tough and could snap without warning from a notch or an impact. It also does nothing for a frayed sling. Specify load rating *and* toughness, and inspect for cracks and wear.
> 2. **Exclusion zone: mitigating.** This is the trap. It feels like prevention, but the load still falls. It prevents the *injury* by keeping people away. It is a potentially strong idea that still depends on people respecting the chain.
> 3. **Hard hats: negligible for this consequence.** The falling load carries about $1000 \times 9.8 \times 3 \approx 29{,}400$ J. A common helmet impact test (EN 397) is roughly 50 J, several hundred times less. Hats remain useful for small dropped objects, but that is a different path.
>
> **Still missing on the left:** sling inspection, a check of load weight against the rated capacity, and secure rigging.

---

### Retention Anchors

**Decision triggers**

- "What could hurt people here?" Name the hazard, then the moment control is lost.
- "If this safeguard works perfectly, does the top event still happen?" If yes, it is not preventive.

**Invariants**

- Threats and preventive barriers go on the left; mitigating barriers and consequences go on the right.
- Placement is always relative to the chosen top event.
- Every path needs its own answer. A barrier on one path protects nothing on another unless it truly acts there.

**Common error traps**

- Calling ignition control, alarms or exclusion zones "preventive" because they prevent *something*.
- Counting a poster or an injury record as a barrier.
- Assigning an inspection to a damage type it cannot detect.
- Treating a stronger material as a tougher or safer one.
- Treating a barrier on paper as a barrier in working order.

## Why Ticked Boxes Do Not Stop a Blast

## Why Ticked Boxes Do Not Stop a Blast

### Advance Organizer

You have built the parts of this picture already:

- **Texas City:** good injury numbers can sit on top of a deadly process.
- **Independence and dormant failures:** safeguards can share one weakness, or fail silently while waiting to be needed.
- **Bow-tie:** preventive barriers stand before the top event (the moment control is lost), and mitigating barriers stand after it.

This unit answers the next question: **how would you know, today, whether those barriers still work?**

You will use three ideas:

| New idea | Plain meaning |
| --- | --- |
| **Compliance vs. barrier health** | "Did we meet the listed requirement?" is different from "Would this safeguard work right now?" |
| **Leading indicators** | Measurements that can worsen *before* anyone is harmed |
| **Field verification of critical barriers** | Going to the equipment and checking that the most important safeguards actually perform |

An **audit** is a planned check that compares what a site does against a list of requirements.

> [!question] Entry Prediction  
> A chemical plant passes its audit with every item ticked. Which conclusion is justified?
>
> - **A.** Its safeguards will work if needed.
> - **B.** The listed requirements appeared to be met, judged by whatever evidence the auditor examined.
> - **C.** A major accident is now unlikely.
>
> Commit to one, and say what evidence would change your mind.

> [!check]- Answer & Why  
> **B.** An audit result can be no stronger than its questions and its evidence. If the auditor read signed forms, you have learned about the forms. A and C might be true, but the ticks alone do not show it. Evidence that safeguards performed when tested would move you toward A.

### Intuition to Formalism

#### Concrete: one plant, two views

A reactor makes a product through a reaction that releases heat. If it gets too hot, the reaction can run away. Three protections are listed:

1. A **warning lamp** tells the operator the temperature is high.
2. An **interlock** (an automatic cut-off) closes the feed valve if the temperature keeps rising.
3. A **relief valve** opens if the pressure gets too high.

The audit binder is perfect. The control panel is not. The warning lamp flickered at night, so someone taped over it. The interlock kept stopping production, so someone fitted a **jumper wire**: a short wire that connects two terminals so the control system receives a "healthy" signal whatever the sensor says. This is one form of **bypass**, meaning a safeguard has been deliberately switched out.

<!-- tapestry-visual:start id=ch08.it04.v1 -->
![On the left, an audit binder with every box ticked. On the right, a control panel with a taped-over warning lamp and a jumper wire joining two terminals to bypass an interlock.](Attachments/ch08_it04_v1.webp)
*Same plant, same day: the binder records requirements, while the panel shows whether protection can act.*
<!-- tapestry-visual:end id=ch08.it04.v1 -->

Look at **every box ticked** on the left. None of those ticks needs to be a lie:

| Binder item | Tick | What is true at the panel |
| --- | --- | --- |
| Warning lamp fitted? | ✔ Yes | Fitted, but **warning lamp taped** |
| Interlock installed? | ✔ Yes | Installed, but **interlock bypassed** by the **jumper wire** |
| Interlock test signed this year? | ✔ Yes | Signed; the jumper was fitted afterwards |
| Operators trained? | ✔ Yes | Trained to respond to a lamp they cannot see |

#### Representational: what each check can see

```mermaid
flowchart TD
  C["Change in the plant: jumper fitted, lamp taped, part seized"] --> S["Actual state of the barrier"]
  R["Signed forms and records"] --> A["Desk audit result"]
  S -->|"seen only by looking or testing"| F["Field verification result"]
  F --> L["Leading indicators"]
  S --> O["Outcome when the hazard calls on the barrier"]
```

The outcome depends on the **actual state** of the barrier. No arrow runs from that state to the desk audit. A jumper can be fitted without a single form changing.

#### Abstract: the rule

> **A tick is evidence only about the question that was asked, using the evidence that was examined, at the time it was examined.**

So ask of any tick which of these it answers:

| Level | Question | Typical evidence | What it leaves open |
| --- | --- | --- | --- |
| 1. Exists | Is it there? | Drawing, asset list, a glance | Whether it was ever tested |
| 2. Activity done | Was the task carried out? | Signature, work order | What the task found |
| 3. Works | Did it perform as required? | Observed test with a recorded result | Whether it has failed or been changed since |

**Compliance** means meeting a stated requirement. **Barrier health** means the barrier can do its job when called on. A requirement *can* demand level 3 evidence, and then compliance tells you much more. The trouble starts when level 1 or 2 evidence is read as if it were level 3.

### First-Principles Mechanism & Misconceptions

#### Why barriers decay unnoticed

A pump that runs all day announces its own failure: something stops. A **dormant** safeguard does nothing on a normal day, so a working one and a dead one look the same. Its failure stays hidden until a test or a real emergency.

If an interlock is proof-tested (deliberately checked to see that it acts) once a year, and a fault is equally likely to appear at any time, a fault sits hidden for about six months on average. A bypass fitted the day after a test can survive until the next one.

#### Why dead barriers matter: a quick calculation

These numbers are invented to show the logic. Suppose the binder's design assumes each of the three protections fails on 1 demand in 10, and they fail independently. All three fail together on:

$$
\frac{1}{10}\times\frac{1}{10}\times\frac{1}{10}=\frac{1}{1000}\text{ of demands}
$$

Now tape the lamp and jumper the interlock. Assume the operator has no other prompt, so both fail on every demand:

$$
1\times 1\times\frac{1}{10}=\frac{1}{10}\text{ of demands}
$$

The chance of getting through every layer is **100 times larger**, and the binder has not changed. If the layers also share a cause of failure, simple multiplication makes things look safer than they are.

#### Misconception: "Compliance checklists prevent catastrophic accidents"

**Predict.** A fuel tank has a level gauge and a separate high-level switch that should stop filling if the gauge lets the level rise too far. Both are fitted. Is overflow well guarded against?

**Refute.** At the Buncefield fuel depot in England in December 2005, a petrol tank overflowed, a vapour cloud formed and exploded, and more than 40 people were injured. The tank gauge had stuck. It had done so 14 times in the previous few months. The independent high-level switch was installed but could not work: a padlock needed to hold its test lever in the working position had not been fitted. A box asking "Is a high-level switch fitted?" could have been ticked truthfully.

**Repair.** A checklist does not physically stop fuel, cool a reactor or vent pressure. Barriers do. A checklist can *support* a barrier by prompting someone to check it, and its value depends on what that check actually examines.

#### What checklists do well

Do not swing to "checklists are useless." They are good at:

- stopping known steps being forgotten under time pressure or at shift handover;
- making a minimum standard the same across people and sites;
- catching visible gaps, such as a missing guard or a closed escape route;
- leaving a record of who checked what, and when.

**Boundary:** a checklist is weak against hidden faults, against hazards nobody listed, and against changes made after the check.

#### Early signals: leading indicators

A **lagging indicator** counts harm or loss of control after it happens, such as injuries, fires or leaks. A **leading indicator** tracks the condition of the protection while there is still time to act.

| Leading indicator | What decay it can reveal |
| --- | --- |
| Share of proof tests passed **as found** | Safeguards dead between tests |
| Number of active bypasses, and age of the oldest | "Temporary" disabling that has stayed |
| Critical inspections overdue | Flaws growing unexamined |
| Repeat faults on one instrument | A barrier that is becoming unreliable |
| Temporary modifications past their end date | Change escaping management of change |

**As found** means the result recorded *before* anyone cleans, adjusts or repairs the item. If a technician frees a stuck valve and then records "pass," the most useful warning has been erased.

Read indicators with care. A sudden rise in reported bypasses may mean more bypasses, or better reporting. Go and find out which.

#### Field verification of critical barriers

A **critical barrier** is one whose failure would leave little protection against a catastrophic outcome. There are too many items in a plant to test all of them deeply every week, so effort goes to these first.

1. **Pick** them from the bow-tie.
2. **State what "works" means** in measurable terms: "closes the feed valve within 10 seconds of the temperature reaching 120 °C."
3. **Test safely.** Simulate the high-temperature signal; do not overheat the reactor. Use a permit, provide cover while the barrier is being tested, and confirm it is restored afterwards.
4. **Record the result as found.**
5. **Look for bypasses and shared causes**, then assign each defect an owner and a date.

#### Worked example

**Situation.** A site has 30 critical safeguards. Its report says 29 of 30 scheduled tests were signed off on time.

**Step 1: Read what the number measures.**

$$
\frac{29}{30}\approx 97\%
$$

*Why:* this is the share of tasks signed off (level 2). It does not say how many safeguards worked.

**Step 2: Verify a sample in the field.** A team tests 10 of the 30. Seven pass as found, two fail to act, and one has a jumper fitted.

*Why:* only a physical check can reveal a seized part or a bypass.

**Step 3: Compute the health figure.**

$$
\frac{3}{10}=30\%\text{ of the sample could not do its job}
$$

*Why:* a bypassed safeguard counts as failed, however healthy its hardware is. Thirty percent of 30 suggests about 9 across the site, but a sample of 10 gives only a rough estimate.

**Step 4: Act on the gap.** Restore the three, providing interim protection until they work. Test the other 20 promptly. Ask what the three have in common.

*Why:* a shared maintenance method or nuisance-trip problem could disable others too.

**Step 5: Change what is reported.** Add the as-found pass rate and the active bypass count beside the completion rate.

*Why:* completion still matters, because an untested barrier is an unknown. It just cannot stand in for health.

#### Faded example: your turn

> [!question] Complete the check  
> A site's diesel fire pump is a mitigating barrier. The binder says: "Fire pump installed ✔. Weekly engine start signed ✔."
>
> 1. **Given:** these ticks show existence and an activity.
> 2. **You supply:** what does "works" mean for this pump?
> 3. **You supply:** what field test would show it?
> 4. **You supply:** one leading indicator.

> [!check]- Answer & Why  
> 2. It starts when required and delivers enough water at enough pressure, for as long as the fire plan requires. *Why:* the barrier's job is delivering water, and starting is only part of that.  
> 3. A flow test through a test line, measuring flow and pressure and comparing them with the requirement. Also check that the valves to the fire main are open afterwards. *Why:* a pump whose engine starts can still deliver too little because of a blocked inlet, a worn pump or a closed valve.  
> 4. Share of flow tests meeting the requirement as found. *Why:* it can fall while there have been no fires at all.

### Contrasting Cases

| Case | The tick | What the evidence shows | Verdict |
| --- | --- | --- | --- |
| **A. Drain valve before start-up** | "Drain closed ✔" after the operator walks to it and checks its position just before use | A visible state, seen at the time it matters | Checklist fits the job, provided the look is real and the valve position can be read |
| **B. Gas detector** | "Fitted, calibrated this year ✔" | Painters have since covered the sensor in plastic | Record was true; barrier is now dead |
| **C. Welded crane arm** | "Weld inspected ✔" by eye | Eye inspection reliably finds cracks of 10 mm; the critical crack size is 8 mm | Task done, but it cannot reliably catch the crack in time |
| **Non-example** | "400 days without a lost-time injury ✔" | Counts harm to workers that did not happen | Lagging personal-safety figure, **not** a leading indicator of barrier health |

Case C connects to *Finding Flaws Before They Find You*. Suppose an ultrasonic method (sound waves sent into the metal) reliably finds 2 mm cracks. That leaves room between detectable (2 mm) and critical (8 mm). If growth across that range takes 12 months, inspecting every 6 months or less gives two chances to find it. An "inspected" tick needs a capable **method** and a suitable **interval** behind it.

Cases A and B show that the difference is not paper versus no paper. It is whether the evidence still describes the barrier's ability to act when needed.

### Exit Check

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> Explain in two or three sentences how a plant can pass an audit while a critical safeguard is dead.

> [!check]- Answer & Why  
> The audit may examine existence and records, while protection depends on the equipment's present condition. A dormant safeguard shows no symptom on normal days, so a fault or bypass can appear without changing any form. Only a look or test capable of detecting that fault will reveal it.

> [!question] 2. Discrimination  
> Which of these tells you most directly about barrier health?
>
> - **A.** 100% of relief valve test work orders closed
> - **B.** 6 of 40 relief valves failed to open at their required pressure, as found
> - **C.** Zero releases last year

> [!check]- Answer & Why  
> **B.** It records whether the barrier could perform, and $6/40 = 15\%$ could not at the required pressure. A measures task completion. C is a lagging result: there may have been no release simply because no demand arose or another layer held.

> [!question] 3. Novel transfer  
> A wood-processing plant handles fine dust that can explode. It has a spark detector that triggers a water spray in the duct, and an explosion vent (a panel designed to burst and release pressure outdoors). Its audit is fully ticked: both "installed," monthly forms signed. A visit finds the detector switched to "isolate" after false alarms, and pallets stacked against the vent.
>
> Classify each barrier as preventive or mitigating (take the top event to be dust igniting inside the equipment). Then give a field check and a leading indicator for each.

> [!check]- Answer & Why  
> **Spark detector and spray:** preventive with respect to ignition, since they aim to put out a spark before it reaches the dust. Check by triggering the detector with its test source under controlled conditions and confirming water flows. Indicators: hours or number of isolations, and share of tests passed as found. Also fix the cause of the false alarms, or the switch is likely to be turned off again.
>
> **Explosion vent:** mitigating, since it limits damage after ignition. Check that the panel is the specified one, is free to open, and discharges into a clear, restricted area. You verify this by inspection, because bursting it would destroy it. Indicator: number of obstructed or damaged vents found per inspection round.
>
> Both "installed" ticks were true. Neither showed that the barrier could do its job that day.

> [!question] 4. Spiral link  
> A report says: "Weld inspections 100% complete. Best injury rate in ten years." Why might neither statement show that a catastrophic failure is unlikely?

> [!check]- Answer & Why  
> "Complete" does not say whether the method could find a flaw smaller than the critical size, whether the right locations were examined, whether the interval allowed for crack growth, or whether findings were fixed. The injury rate is lagging and mainly reflects personal safety. As at Texas City, it can look excellent while process barriers are failing.

### Retention Anchors

**Primitives**

- **Compliance:** a stated requirement was met.
- **Barrier health:** the safeguard can do its job when called on.
- **Leading indicator:** a measurement of protection that can worsen before harm occurs.
- **Field verification:** looking at or testing critical barriers and recording what is found.

**Causal edges**

- Dormant safeguard → no everyday symptom → fault stays hidden until tested or demanded.
- Bypass or decay → barrier state changes → paperwork may stay the same.
- Dead layers → more demands get through → catastrophe becomes more likely.
- As-found testing → visible weakness → chance to repair before a real demand.

**Refuted misconception**

- "Compliance checklists prevent catastrophic accidents." Working barriers prevent or limit them. Checklists help when their questions and evidence reach the barrier's real ability to act.

**One question to carry:** *What did someone actually see this safeguard do, and when?*

## Challenger and the Cold Seal: Drifting into Danger

## Challenger and the Cold Seal: Drifting into Danger

### Advance Organizer

In the previous unit, *Why Ticked Boxes Do Not Stop a Blast*, you saw that a completed checklist shows paperwork was done, not that a safeguard will work when needed.

This unit asks how capable, careful people come to accept a safeguard that is visibly **not** working. The answer matters whenever you read an accident report or decide whether a cracked, leaking or out-of-tolerance item may stay in service.

```mermaid
flowchart LR
    A["Material limits"] --> D["Judge the real protection"]
    B["Process and tolerance choices"] --> D
    C["Barriers and their health"] --> D
    D --> E["This unit: how the judging standard itself can slip"]
```

**The case.** On 28 January 1986 the space shuttle Challenger broke apart 73 seconds after launch, killing all seven people aboard. Its two solid rocket boosters (the tall side rockets) were each built from steel segments. Each joint between segments was sealed by two **O-rings**, which are thin rubber loops squeezed into a groove to stop gas escaping. One was the main seal and one the backup.

> [!question] Entry Prediction  
> A seal is designed to suffer **no** damage. On the second shuttle flight it comes back partly burnt away by hot gas. The flight succeeds. Damage recurs on several later flights, and they all succeed too. After 24 successful flights, what does this history best support?
>
> - **A.** The seal has proved it can tolerate some damage.
> - **B.** Each success has made the next flight a little safer.
> - **C.** The seal is not behaving as designed, and its remaining margin is unknown.

> [!check]- Answer & Why  
> **C.** A success shows that the damage did not reach the breaking point *on that day, under those conditions*. It does not show how close it came, or what happens under different conditions. **A** treats luck as a test result. **B** confuses growing familiarity with growing safety: the hardware did not change just because people became used to it.

### Intuition to Formalism

#### Concrete: a rubber ring that must move fast

When a booster ignites, pressure inside it rises sharply and the steel case bulges. The bulge **opens the gap** at each joint in well under a second. The squeezed O-ring must spring back quickly enough to follow the moving steel.

Rubber is a polymer, made of long chains. From *Snapping Clips and Layered Fibers*: a polymer's behaviour depends strongly on temperature, especially on how close it is to its **glass transition temperature**, where it turns stiff and glassy.

The O-ring rubber was not cold enough to turn glassy on launch day. It was cold enough to be **sluggish**: its chain segments rearranged slowly, so it recovered its shape slowly. In tests after the accident, the material sprang back about five times more readily at 24 °C than at −1 °C.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 250" role="img">  
<title>Cold seal schematic (svg_diagram)</title>  
<rect x="0" y="0" width="720" height="250" fill="`#ffffff`" />  
<g font-family="sans-serif" font-size="14" text-anchor="middle" fill="`#111111`">  
<text x="120" y="25" font-weight="bold">1. Before ignition</text>  
<text x="360" y="25" font-weight="bold">2. Warm seal, gap opens</text>  
<text x="600" y="25" font-weight="bold">3. Cold seal, gap opens</text>  
</g>  
<g fill="`#9aa5b1`" stroke="`#333333`">  
<rect x="30" y="60" width="180" height="40" />  
<rect x="30" y="130" width="180" height="40" />  
<rect x="270" y="60" width="180" height="40" />  
<rect x="270" y="150" width="180" height="40" />  
<rect x="510" y="60" width="180" height="40" />  
<rect x="510" y="150" width="180" height="40" />  
</g>  
<g fill="`#222222`">  
<ellipse cx="120" cy="115" rx="26" ry="15" />  
<ellipse cx="360" cy="125" rx="22" ry="25" />  
<ellipse cx="600" cy="135" rx="26" ry="15" />  
</g>  
<g stroke="`#d9480f`" stroke-width="5" fill="none">  
<path d="M275 125 L325 125" />  
<path d="M515 110 L675 110" />  
</g>  
<g fill="`#d9480f`">  
<polygon points="336,125 322,117 322,133" />  
<polygon points="688,110 673,102 673,118" />  
</g>  
<g font-family="sans-serif" font-size="13" text-anchor="middle" fill="`#111111`">  
<text x="120" y="85">steel</text>  
<text x="120" y="155">steel</text>  
<text x="120" y="212">O-ring squeezed tight</text>  
<text x="360" y="212">Ring springs back</text>  
<text x="360" y="230">Gas is stopped</text>  
<text x="600" y="212">Ring lags behind</text>  
<text x="600" y="230">Hot gas gets past</text>  
</g>  
</svg>

*Simplified, not to scale, showing one of the two rings. Orange marks hot gas.*

The backup ring sat in the **same cold joint with the same opening gap**. One condition could defeat both, which is a common-cause failure.

#### Representational: what the flight record showed

"Damage" here means either **erosion** (rubber burnt away) or **blow-by** (hot gas getting past a ring, leaving soot). The table covers the joints between booster segments on the 23 earlier flights for which the hardware was recovered and examined.

| Seal temperature at launch | Flights | Flights with damage |
| --- | --- | --- |
| Below about 18 °C (65 °F) | 4 | 4 |
| About 18 °C and above | 19 | 3 |

**Worked Example 1: reading the record**

1. **Cold group:** $4 \div 4 = 100\%$ had damage.
2. **Warmer group:** $3 \div 19 \approx 16\%$ had damage.
3. **Why compare rates?** The warmer group has three damaged flights and the cold group four. Those counts look similar until you divide by how many flights were in each group.
4. **Why keep the clean flights?** The 16 undamaged flights were all in the warmer group. Listing only damaged flights hides this. The eve-of-launch discussion did not lay out the full record.
5. **Check the range:** the coldest earlier seal was about 12 °C (53 °F). The estimate for launch morning was about −1 °C (31 °F), far outside anything flown.
6. **Conclusion:** the record pointed towards cold making damage more likely. Four cold flights cannot fix an exact failure temperature, and nothing showed that −1 °C was safe.

#### Representational: how the standard slid

On the evening before launch, engineers at Thiokol, the booster maker, advised against launching with seals colder than 12 °C. NASA managers challenged the advice. Thiokol's managers then reversed it. One of the engineers, Roger Boisjoly, later testified that they had been put in the position of having to prove the launch was unsafe.

```mermaid
flowchart TD
    A["Design expectation: no seal damage"] --> B["Damage appears"]
    B --> C["Flight succeeds anyway"]
    C --> D["Damage is explained as acceptable"]
    D --> E["'Normal' now includes damage"]
    E -->|"next flight"| B
    E --> F["New condition: severe cold"]
    F --> G["Team must prove danger, not safety"]
    G --> H["Launch proceeds and the seal fails"]
```

#### Abstract: three rules

| Term | Plain meaning | Test question |
| --- | --- | --- |
| **Normalization of deviance** (a term from sociologist Diane Vaughan) | A departure from the expected condition is survived repeatedly until people treat it as normal. | "Was this acceptable *before* we saw it happen and get away with it?" |
| **Reversed burden of proof** | "Show it is safe to proceed" turns into "prove it is unsafe, or we proceed." | "If nobody can settle the question, what happens by default?" |
| **Stop-work authority** | Anyone involved may halt a task they believe is unsafe, without punishment, until safety is properly shown. | "Can this person actually stop it, and who must show what before restarting?" |

The invariant: **when the evidence cannot settle a safety question, the default should be the safe state.**

### First-Principles Mechanism & Misconceptions

#### Why success is weak evidence

Suppose each flight truly had a 1 in 25 chance of disaster, the same every time and independent of the others. The chance of 24 successes in a row would be:

$$
\left(\frac{24}{25}\right)^{24} = 0.96^{24} \approx 0.38
$$

So a system that dangerous would still produce this clean-looking streak more than one time in three. These are illustrative numbers, not an estimate of the shuttle's risk.

#### Misconception: "It has not hurt anyone yet, so it is acceptable"

> [!question] Predict  
> A manager says: "One ring burnt only a third of the way through. So we have a safety factor of three." Do you agree?

> [!check]- Answer & Why  
> **Refute:** a safety factor compares what a part can withstand with what it is designed to experience, using a failure process that is understood. These rings were designed to experience **no** burning. A burn one third deep means an unplanned process is already under way, and nothing guarantees it stops at one third next time.
>
> **Repair:** treat unexpected damage as a finding that needs a mechanism (*why* is it happening?), a known worst case and a fix. Survival supplies none of these. The physicist Richard Feynman, a member of the presidential commission that investigated the accident, made this criticism.

#### Why the burden of proof decides the outcome

New conditions usually come with little data. Some warm flights had also shown blow-by, including one at about 24 °C, so the engineers could not *prove* that cold would cause failure.

| Who must prove their case? | Evidence is unclear | Result |
| --- | --- | --- |
| Those wanting to proceed must show safety | Safety not shown | Wait |
| Those objecting must show danger | Danger not proved | Launch |

The data are identical in both rows. Only the default differs.

#### Where stop-work authority fails

The Thiokol engineers had a voice, but their managers could overrule it. Stop-work authority is a **procedural barrier**: it works only if people use it and others honour it. Schedule pressure can weaken the person objecting, the reviewer and the decision-maker at once. A design that seals reliably in the cold ranks higher in the hierarchy of controls than relying on someone to win an argument at night.

#### Boundary: changing a limit is not always drift

Limits can be revised legitimately. The revision needs an understood mechanism, evidence covering the conditions of use, competent independent review and a written decision **before** the exposure. Drift lets past survival stand in for these.

#### The Swiss cheese view

| Slice | Hole |
| --- | --- |
| Joint design | Gap opened under pressure (latent condition) |
| Backup ring | Exposed to the same cold and movement (common cause) |
| Flight reviews | Repeated damage accepted |
| Launch decision | Burden of proof reversed |

The flight readiness review had been completed. A passed review did not make the seal work.

### Contrasting Cases

|  | **Columbia, 2003** | **Cracked press frame (hypothetical)** | **Non-example: porous casting (hypothetical)** |
| --- | --- | --- | --- |
| Departure | Foam broke off the fuel tank and struck shuttles on earlier flights. | A fatigue crack is found. | A pore exceeds the drawing limit. |
| Reasoning | Strikes became treated as a repair nuisance. | "It has run for months like that." | The flaw is measured and compared with the critical size, allowing for detection limits and growth. |
| Burden | Concerned engineers were pressed to show a danger to the flight. | The mechanic is asked to prove it will break. | Acceptance requires showing adequate margin. |
| Verdict | Both drift and reversed burden. Damaged wing; breakup on return. | Both. Fatigue cracks grow stepwise and can look quiet until sudden final fracture. | **Neither**, if independently reviewed, documented and limited to that part. |

#### The same shortcut in material and process choices

| Claim | Why it fails | Put the burden back |
| --- | --- | --- |
| "The stronger steel must be tougher." | Raising strength often lowers toughness and can raise susceptibility to hydrogen embrittlement. | "Show its fracture toughness and resistance in this environment." |
| "We printed 20 good parts, so printing scales like molding." | Printing lacks molding's steep fall in unit cost with quantity. | "Show the cost and process consistency at full quantity." |
| "Every box is ticked, so a disaster is prevented." | A tick can coexist with a barrier that will not work. | "Show field evidence that it works when demanded." |

For the printing claim, assume a mold costs $12,000 and each molded part $0.50, while each printed part costs $8 with negligible setup. The crossover is $12{,}000 \div (8 - 0.50) = 1{,}600$ parts. At 20,000 parts, molding costs $22,000 and printing $160,000. More printers add capacity, not savings.

#### Worked Example 2: a weeping flange

*A pipe joint carrying flammable solvent has dripped for six weeks. A supervisor says, "Keep running unless you can show it will fail."*

| Step | Judgment | Why |
| --- | --- | --- |
| 1. Name the expectation | The joint should not leak. | Deviance is measured against the intended condition, not last week's. |
| 2. Spot the drift | Six weeks of dripping has become routine. | Time survived has replaced an engineering reason. |
| 3. Spot the burden | Stopping requires proof of failure. | Uncertainty now favours continuing. |
| 4. Identify the limit | The leak could grow and vapor could ignite. | Today's drip does not bound tomorrow's leak. |
| 5. Act | Use stop-work authority, make the area safe, isolate by the approved method. | Halting must not create a new hazard. |
| 6. Set the restart test | Find the mechanism, repair, verify and have it competently reviewed. | Restart requires evidence of safety. |

> [!question] Faded Example  
> A high-level alarm on a storage tank has sounded falsely many times. Operators now silence it and carry on filling. The expectation is that the alarm means "check the level now." Complete the rest: **(a)** where is the drift, **(b)** what would a reversed burden sound like, and **(c)** what should happen before filling continues?

> [!check]- Answer & Why  
> **(a)** Silencing without checking has become normal because earlier alarms were false. **(b)** "Keep filling unless you can prove this one is real." **(c)** Stop the filling safely, confirm the level by an independent means, then repair and proof-test the alarm (deliberately check that it responds correctly). A false alarm is itself a fault: it trains people to ignore the true one.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why a run of successful operations does not show that a known deviation is safe.

> [!check]- Answer & Why  
> Each success shows only that failure did not occur under that occasion's conditions. It does not reveal the remaining margin, cover conditions never experienced or show that the damage process is bounded. A dangerous system can produce many successes in a row.

> [!question] 2. Discrimination  
> Classify each as drift, reversed burden, or sound practice.
>
> - **P.** "These parts are always 0.1 mm oversize. Just force them in."
> - **Q.** A new supplier's material is proposed. The team says, "Use it unless testing staff can show it is worse."
> - **R.** A tolerance is widened after assembly trials and worst-case stack-up show the function is protected, with independent approval.

> [!check]- Answer & Why  
> **P: drift.** A repeated departure is handled by a habit, with no evidence about the stress that forcing adds. **Q: reversed burden.** It is reversed even without any history of anomalies, because an unproved change proceeds by default. **R: sound practice.** The limit changed on evidence about function, through review, not because nothing had gone wrong yet.

> [!question] 3. Novel transfer  
> A welded steel lifting bracket outdoors has a small crack at the weld toe. It has carried loads for two summers. Tonight will be −25 °C, far colder than any earlier use. The steel's Charpy (impact) test results at that temperature are unknown. The site lead says, "It has never failed. Show me it will." Give your judgment and action.

> [!check]- Answer & Why  
> **Do not lift with it.** This has both drift (a crack treated as normal) and a reversed burden. The material limits are serious: repeated loading can grow the crack, the weld toe concentrates stress and may hold residual stress, and many structural steels become brittle below a transition temperature. Past warm-weather service does not cover this condition.
>
> Use stop-work authority, make any suspended load safe and tag the bracket out. Returning it to service needs the crack assessed by non-destructive testing, a proper repair or replacement, evidence of adequate toughness at the service temperature and competent review. You do not need to prove it *will* break.

> [!question] 4. Spiral link: polymers  
> Why could cold defeat the O-ring even without cracking or shattering it?

> [!check]- Answer & Why  
> Sealing depended on **how fast** the rubber recovered, not only on whether it stayed intact. Cold slowed the movement of its polymer chain segments, so it could not follow the opening gap quickly enough. A polymer can lose its function well above its glass transition temperature.

> [!question] 5. Spiral link: Flixborough  
> At Flixborough in 1974, a temporary bypass pipe ran for about two months before it failed, and the explosion killed 28 people. Why was that period of operation not evidence that the pipe was adequate?

> [!check]- Answer & Why  
> Surviving two months did not replace a design calculation, a suitable test or competent review of the modification. It showed only that the failing combination of conditions had not yet done its damage. A temporary change needs to be shown safe **before** use, through management of change.

### Retention Anchors

**Primitives**

- **Normalization of deviance:** survived departures become "normal."
- **Reversed burden of proof:** "prove danger" replaces "show safety."
- **Stop-work authority:** the power to halt, with evidence of safety required to restart.

**Causal edges**

- Anomaly + success + no understood mechanism → wider sense of "normal."
- Unclear evidence + burden on the objector → work proceeds.
- Cold → slower rubber recovery → seal cannot follow the gap.
- Shared condition → main and backup seals can both be defeated.

**Refuted shortcuts**

- "No harm yet" does not mean acceptable.
- "Stronger" does not mean tougher.
- Printing does not gain molding's economies of scale.
- A ticked checklist does not prove a working barrier.

**Carry this question:** *"What shows this is safe under the conditions it is about to face?"*

## Audit an Unseen Accident Report

## Audit an Unseen Accident Report

### Advance Organizer

**Goal.** You will take an accident or failure report you have never seen and judge three things unaided: what the material could not withstand, whether the manufacturing choice made sense, and which safeguards were missing or hollow. Then you will judge whether the proposed fixes would prevent a repeat.

**When to use this.** Use it after an event or near miss, when someone hands you a report and a list of actions. It is not a procedure for handling a live emergency.

**What you already have**

| Earlier unit | One-line refresher |
| --- | --- |
| Which Safeguard Is Stronger? | Removing or physically controlling a hazard usually beats relying on people to remember a rule. |
| Independent or Illusory? | Two safeguards that share a sensor, power supply or person can fail together, and an untested dormant one may already be dead. |
| The Bow-Tie | Preventive barriers act before the **top event** (the moment control is lost), and mitigating barriers limit harm after it. |
| Why Ticked Boxes Do Not Stop a Blast | A completed form shows that a form was completed, not that the safeguard works. |
| Challenger and the Cold Seal | A deviation that causes no harm many times starts to be treated as safe. |
| Failure Detective | Match the physical evidence to a mechanism, and separate the final trigger from the root cause. |
| Swiss Cheese | An active error at the sharp end passes through latent holes made earlier by design and management. |

> [!question] Entry Prediction  
> *All reports in this unit are invented for practice.*
>
> **Report A.** A lifting bracket broke and a 1.8 t die (a heavy steel forming tool) fell 1 m from a press setter. Maintenance had made the bracket 8 months earlier by welding two plates of higher-strength steel into an L shape with a sharp inside corner. The original had been machined from one piece, with a rounded inside corner. The bracket made about 150 lifts a day. The broken surface shows curved "beach marks" spreading from the edge of the weld.
>
> **Proposed actions:** (1) retrain the riggers (the people who attach loads), (2) add a pre-lift checklist, (3) use an even stronger steel.
>
> Suppose all three are carried out perfectly. What happens to the next welded bracket?

> [!check]- Answer & Why  
> It will most likely crack again on a similar timescale.
>
> The beach marks point to **fatigue**: a crack that grew a little with each lift. The riggers did not design or weld the bracket, and they are unlikely to see a hairline crack under paint. A stronger steel does little for the fatigue life of an as-welded joint, because the sharp weld edge and its small flaws control the life. None of the three actions touches the reason the bracket broke.

### Conceptual Why + Worked Example

#### Why a procedure is needed

A report usually tells the story in time order and stops at the last human action. If you stop there too, the fix becomes "that person should be more careful." The procedure below makes you look sideways, at every safeguard that *should* have interrupted the story, and backwards, at why each one could not.

It rests on three new ideas.

- **Barrier-gap reconstruction:** for each safeguard, rebuild the difference between what it was *meant* to do and what it *could actually do* on the day.
- **Immediate vs. systemic causes:** an **immediate cause** is a condition or action present at the event that directly produced it or its harm. A **systemic cause** is a standing rule, decision, design or resource shortage that created or tolerated that condition.
- **Testing recommendation strength:** question each proposed action before accepting it, instead of counting how many there are.

```mermaid
flowchart TD
    A["1. Name the hazard and top event"] --> B["2. Match evidence to mechanism"]
    B --> C["3. Reconstruct each barrier gap"]
    C --> D["4. Sort immediate and systemic causes"]
    D --> E["5. Screen material, process and tolerance choices"]
    E --> F["6. Test each recommendation"]
    F -->|"A cause or gap is left open"| G["Write a stronger action"]
    G --> F
```

#### Worked example: the rest of Report A

> - Each lift puts an average stress of 80 MPa on the critical section. The peak factor (peak ÷ average) is about 1.5 for the rounded original and about 3 for the welded corner.
> - The plant works 21 days a month.
> - The original had a 5-week lead time and no spare existed. Maintenance recorded the welded part as "like-for-like," so nobody reviewed it.
> - An annual visual inspection, 3 months after fitting, was ticked "lifting gear OK."
> - A floor line marks the drop zone, but the press control panel sits inside it.

**Step 1. Hazard and top event.** The hazard is a heavy load held in the air. The top event is loss of control of that load.  
*Why first:* it fixes the middle of the bow-tie, so every barrier can be placed before or after it.

**Step 2. Evidence to mechanism.** The peak stresses are:

$$
\text{original: } 1.5 \times 80 = 120 \text{ MPa} \qquad \text{welded: } 3 \times 80 = 240 \text{ MPa}
$$

The number of lifts is $150 \times 21 \times 8 = 25{,}200$. Suppose fatigue data for a weld of this quality at this stress give roughly 20,000 to 40,000 lifts to failure. The observed life fits. Beach marks starting at the weld edge also fit, and so does a small final break area, which indicates that the average load was modest when the bracket finally snapped.

*Why:* the last lift was the **trigger**. The doubled peak stress at a welded corner is the physical **root cause**. Still needed: examination of the weld for starting flaws, and confirmation of which steel was used.

**Step 3. Barrier-gap reconstruction.** Give each barrier one status: **absent**, **defeated** (present but bypassed), **failed** (tried and did not work), **incapable** (could never have stopped this), **worked**, or **unknown**.

| Barrier | Meant to | Actually | Status |
| --- | --- | --- | --- |
| Controlled drawing (preventive) | Make replacements match the design | Part was copied by shape, without the rounded corner | Absent in practice |
| Change review (preventive) | Have a competent second person check any design change | "Like-for-like" label skipped it | Absent |
| Periodic inspection (preventive) | Find damage before fracture | Visual check through paint, once a year, on a part that lasted 8 months | Incapable |
| Drop-zone line (mitigating) | Keep people from under the load | Control panel forces them inside it | Defeated |

```mermaid
flowchart LR
    T["Threat: weld fatigue crack"] --> P1["Drawing control: absent"]
    P1 --> P2["Change review: absent"]
    P2 --> P3["Visual inspection: incapable"]
    P3 --> E(("Load falls"))
    E --> M1["Drop-zone line: defeated"]
    M1 --> C["Die lands near setter"]
```

**Step 4. Immediate vs. systemic.** Use the **new-crew test**: replace everyone with different, equally competent people. If the condition would still be there, you are looking at something systemic.

| Immediate cause | Systemic cause behind it |
| --- | --- |
| Fatigue crack at the weld reached critical size | Maintenance could decide alone that a changed part was "like-for-like" |
| Weak replacement part was in service | No spare was held for a part with a 5-week lead time |
| Crack went unnoticed | Inspection was set by the calendar and paperwork, not by how cracks grow |
| Setter was near the falling load | The layout put the control panel inside the drop zone |

*Why:* immediate causes tell you what to make safe today. Systemic causes tell you what would otherwise happen again, perhaps on a different part.

**Step 5. Screen the process choice.** Four brackets were needed.

| Route | Cost for 4 |
| --- | --- |
| Machined: $400 setup + $90 each | $760 |
| Welded: $50 setup + $150 each | $650 |

The crossover is $(400-50) \div (150-90) \approx 5.8$, so welding really is cheaper below 6 parts. But cost ranking applies only to routes that first pass the must-meet limits. The welded corner failed the fatigue requirement, so its $110 saving is irrelevant.

**Step 6. Test each recommendation.** Ask five questions.

1. **Target:** which specific gap or cause does it close?
2. **Level:** does it remove the hazard, engineer it out, or only ask people to behave differently?
3. **Tired stranger:** does it still work with a new, rushed person on shift?
4. **Independence:** can it fail for the same reason as another barrier?
5. **Proof:** how would anyone know, six months later, that it still works?

| Proposed action | Test result | Verdict |
| --- | --- | --- |
| Retrain riggers | Targets no gap: they could not see or control the weld design | Reject |
| Pre-lift checklist | Relies on seeing a tiny crack, and adds another tick box | Reject as a fix |
| Stronger steel | Leaves the sharp welded corner, and may give *less* toughness | Reject |

**Stronger is not the same as tougher.** Strength is resistance to yielding or breaking under stress. Toughness is energy absorbed before breaking, and raising strength often lowers it.

Better actions:

- Remove all welded copies now and fit the rounded, one-piece design. Check every other site and press.
- Move the control panel out of the drop zone.
- Require a drawing and independent review for **any** change to a load-bearing part, including "like-for-like" ones.
- Stock spares for long-lead lifting parts.
- Set crack inspections by a suitable test (such as magnetic particle testing, which reveals surface cracks in steel) at intervals much shorter than the time a crack needs to become critical. Verify in the field that they happen.

### Faded Example

> **Report B.** At night, a solvent tank overflowed during filling. The vapor ignited at a forklift charging point. No one was hurt.
>
> - The operator planned to stop at 80% full. The level display stayed at 62%.
> - The display and the high-level alarm both took their signal from one float (a hollow ball riding on the liquid), which had stuck.
> - A monthly checklist item, "alarm panel OK," pressed a button that lit the alarm lamp. It never moved the float.
> - Day staff twice noted a "sticky gauge" in the logbook. No repair was ordered, and the shift handover sheet had no place for it.
> - The bund (a low wall that catches spills) had its drain valve left open to let rainwater out, as was usual.
>
> **Proposed actions:** discipline and retrain the night operator, add a second signature to the filling log, remind staff to close the drain.

**Step 1 (done).** Hazard: a flammable liquid. Top event: solvent escapes the tank.

**Step 2 (done).** A stuck float explains both the frozen display and the silent alarm. Still needed: inspection of the float to find why it stuck.

> [!question] Your turn: Steps 3, 4 and 6  
> **Step 3.** Complete the statuses.
>
| Barrier | Status |
| --- | --- |
| Operator watching the level display | Failed (it showed false information) |
| High-level alarm | ? |
| Monthly alarm test | ? |
| Bund | ? |
| Separation of ignition sources from spills | ? |
>
> **Step 4.** Name at least three systemic causes.
>
> **Step 6.** Judge the three proposed actions, then write better ones.

> [!check]- Answer & Why  
> **Step 3**
>
| Barrier | Status and reason |
| --- | --- |
| High-level alarm | Failed. It shared the float with the display, so one fault removed both (a **common-cause failure**). |
| Monthly alarm test | Incapable. It proved the lamp worked, not that rising liquid would raise an alarm. |
| Bund | Defeated. An open drain turns a container into a channel. |
| Ignition separation | Absent or inadequate. Spilled solvent and vapor could reach a charger. |
>
> **Step 4.** The design gave the display and alarm one shared sensor. The test regime checked paperwork and a lamp instead of the whole safeguard. Reported defects had no route to a repair. Handover did not carry faults forward. Routine practice left the drain open (normalization of deviance). The charger was sited within reach of a spill.
>
> **Step 6.** Discipline and retraining fail: the operator relied on the instrument provided. A second signature copies the same false reading onto the page twice. A drain reminder is weak support at best.
>
> **Better:** fit a separate high-level sensor that automatically closes the fill valve. Proof-test it by making the sensor detect a high level and confirming the valve shuts. Keep the drain normally locked closed, with a controlled rainwater procedure and field checks. Move the charger away. Treat a defective safety instrument as a stop-filling condition with a tracked repair.
>
> **Why this is stronger:** the shut-off acts without anyone noticing anything, and it does not share the failed float.

### Boundary Conditions & Failure Modes

| Where the procedure breaks | What it looks like | What to do |
| --- | --- | --- |
| The report is thin | You assume an unmentioned barrier worked, or failed | Mark it **unknown** and name the record, test or interview that would settle it |
| Hindsight takes over | "The warning was obvious" | Ask what the person could see *then*, among all the other signals |
| "Systemic" becomes vague | "Poor safety culture" | Name the rule, decision or condition, and the barrier it weakened |
| Training is rejected automatically | A real knowledge gap is ignored | Keep training as support when evidence shows the gap, alongside stronger controls |
| The strong fix takes months | The hazard stays open meanwhile | Stop the task or use interim controls with an owner and end date |
| The fix brings a new hazard | A substitute solvent burns less but is more toxic | Run the audit again on the fix |

Two traps deserve extra care.

**Good injury statistics.** A plant can go years without a lost-time injury while its alarms and relief devices decay. Slips and cuts measure **personal safety**. They say little about **process safety**, the control of fires, explosions and large releases.

**Compliance.** A site can pass every checklist in Report B and still overflow the tank. A checklist helps when each item tests the barrier's real function. It cannot by itself supply a barrier that was never designed.

### Exit Check (Unassisted Problem & Transfer)

#### Unassisted problem

> [!question] Report C: full audit  
> A fitting on a compressed-air line burst. Fragments cut a technician's arm.
>
> - Air pressure was 7 bar (0.7 MPa). The fitting closed off a 25 mm diameter opening.
> - It had been 3D printed from PLA, a plastic with a glass transition near 60 °C, as a "temporary" stand-in while a $14 metal fitting was out of stock. It cost $2 and had been in place for 4 months.
> - The compressor room reaches 50 °C. The break is flat, follows one printed layer and shows small unfused gaps.
> - A weekly check, "listen for leaks," was always ticked. A pressure relief valve set at 9 bar had passed its test.
>
> **Proposed actions:** retrain the technician, reprint in carbon-fiber-filled plastic, add "inspect fitting" to the weekly checklist.
>
> Audit it with all six steps. Include the force pushing on the end of the fitting (force = pressure × area).

> [!check]- Answer & Why  
> **Hazard and top event.** Stored pressure. The top event is sudden loss of containment.
>
> **Mechanism.** Area $= \pi \times 12.5^2 \approx 491 \text{ mm}^2$, so force $= 0.7 \times 491 \approx 340$ N, about the weight of 35 kg, applied continuously. The evidence fits layers separating: printed parts are often weaker between layers, unfused gaps act as flaws, and a plastic near its glass transition creeps more readily. Still needed: the measured temperature at the fitting, the print orientation and settings, and examination for slow crack growth.
>
> **Barrier gaps.**
>
> - A rule that only pressure-rated parts go on pressure lines: absent.
> - Review and expiry date for temporary changes: absent.
> - Leak listening: incapable of giving reliable warning of a sudden burst.
> - Relief valve: not challenged. It guards against excess pressure, not a weak part at normal pressure.
> - Shield or separation from fragments: absent, or unknown if the report is incomplete.
>
> **Immediate causes:** an unrated printed part under pressure in a hot room, with a person nearby.
>
> **Systemic causes:** no approved-parts rule, no spare stock or approved substitute, and no control over temporary fixes or over what printed parts may be used for.
>
> **Process choice.** The $12 saving does not count, because the printed part was never shown to meet the pressure and temperature limits.
>
> **Recommendations.** Reject all three as fixes. Retraining leaves the approval gap. Carbon-fiber filling may raise stiffness but does not guarantee strong layer bonds or toughness. A visual check may miss internal flaws.
>
> **Better:** isolate and release the pressure, replace the part with a rated metal fitting, and remove any other printed pressure parts. Stock spares. Require review for every non-standard part on a pressure system, and keep a register of temporary changes with owners and end dates. Audit the lines themselves, not only the register.

> [!question] Follow-on proposal  
> The manager says, "Printing is cheap, so print all 20,000 dust caps we need each year." The caps carry no pressure. Printing costs $4 and 2 machine-hours per cap. A mold costs $8,000, then $0.50 per molded cap. There are 10 printers, each running 20 hours a day. Is the proposal sound?

> [!check]- Answer & Why  
> No, on these figures.
>
> Crossover $= 8{,}000 \div (4 - 0.50) \approx 2{,}286$ caps. For 20,000 caps, printing costs $80,000 and molding costs $8{,}000 + 10{,}000 =$ $18,000. Printing also needs $40{,}000 \div 200 = 200$ days of all ten printers.
>
> **3D printing does not scale like injection molding.** Molding spreads one large tooling cost over many fast cycles. More printers add capacity but leave the cost per printed cap about the same. Printing could still suit prototypes, small batches or a design that keeps changing.

#### Transfer: a tolerance case

> [!question] Report D: near miss  
> A collar press-fitted on a shaft (held only by tight contact) slid loose. A pulley moved along the shaft and struck the fixed guard, and the machine was stopped. No one was hurt.
>
> - Drawing: hole 25.000 to 25.021 mm, shaft 25.022 to 25.035 mm.
> - Measured afterwards with a micrometer (a precise gauge): hole 25.015 mm, shaft 25.012 mm.
> - A new shaft supplier started last month. Incoming inspection used calipers accurate to about ±0.02 mm and ticked "dimensions OK."
>
> **Proposed action:** retrain the assembler.
>
> What failed, which barrier worked, and what would you do?

> [!check]- Answer & Why  
> **Fit.** The drawing guarantees interference (shaft larger than hole) of $25.022 - 25.021 = 0.001$ mm to $25.035 - 25.000 = 0.035$ mm. The failed pair had a **clearance** of $25.015 - 25.012 = 0.003$ mm, so there was no press to hold the collar. The shaft was below its limit.
>
> **Gaps.** Incoming inspection was **incapable**: the shaft's whole tolerance band is $0.013$ mm, smaller than the calipers' uncertainty. The guard **worked** as a mitigating barrier. Whether assembly should have revealed a loose fit is unknown until you learn how the collar was pressed on and what force was recorded.
>
> **Systemic causes.** The supplier change was accepted without proving the new process could hold the tolerance, and the measuring tool was not matched to the requirement.
>
> **Actions.** Retraining alone is inadequate. Quarantine the new shafts and trace those already fitted. Use a gauge with suitably small uncertainty. Require measured results from the supplier showing capability and centering. Consider a shoulder or clamp that physically stops the collar moving, after checking it adds no harmful stress concentration. Keep the guard.
>
> Tightening the drawing tolerance would not help much: the existing limit was not being met or checked, and a tighter one would usually cost more.

### Retention Anchors

**Decision triggers**

| When you read | Ask |
| --- | --- |
| "Operator error" | Which barriers should have caught or contained it? |
| "Retrain," "remind," "new form" | What physical or design gap stays open? |
| "Use a stronger material" | Stronger against which mechanism, and what happens to toughness? |
| "Checked" or "OK" | Could that check actually detect this fault? |
| "Temporary" or "like-for-like" | Who reviewed it, and when does it expire? |
| "Cheaper to make" | Did it pass the must-meet limits, and at what quantity is it cheaper? |

**Invariants**

- Mechanism before blame.
- A barrier counts only if it can do its job against *this* threat on *that* day.
- A systemic cause survives a change of crew.
- Must-meet limits come before cost.
- The number of actions says nothing about their strength.

**Common error traps**

- Stopping at the last person who touched the equipment.
- Counting two safeguards that share one sensor as two.
- Calling an unmentioned barrier "working."
- Accepting a list made only of retraining, discipline and paperwork.

The next unit, the capstone, asks you to apply every lens to a single case.

## Capstone: One Case, Every Lens

## Capstone: One Case, Every Lens

### Advance Organizer

**Goal.** You are handed an unfamiliar case: a broken part, a proposed way of making it, a tolerance (the allowed variation in a dimension), or an accident report. You give a verdict, say **how sure** you are, and say **what you still don't know**.

**What you bring:**

- **Failure Detective:** read the broken surface and match each piece of evidence to a mechanism.
- **Process Verdicts:** first reject the processes that cannot do the job, then cost the survivors, then stress-test the winner.
- **Accident Audit:** find the barriers (safeguards) that should have stopped the event, and ask why each one did not.

**When to use this procedure.** Use it when a problem refuses to stay in one subject, which is common. A crack is a materials fact. The sharp corner that started it is a manufacturing fact. The unreviewed drawing that allowed the corner is an organizational fact.

This unit adds two ideas:

- **Cross-domain causal chain:** one sequence of cause and effect whose links may come from different subjects, with each link backed by its own evidence.
- **Stated confidence and evidence gaps:** a label on each link saying how well it is supported, plus the specific test or record that would change the label.

---

> [!question] Entry Prediction  
> A steel hanger holding an ammonia pipe in a cold store (−25 °C) snapped, and ammonia (a toxic gas) leaked. The hanger was a recent replacement made from a much **stronger** steel, with a yield strength (the stress where permanent stretching starts) of 900 MPa. The highest average stress on it was only 140 MPa.
>
> A draft report says: *"Faulty material. Use an even stronger steel and add 'check hangers' to the monthly checklist."*
>
> Before reading on, name at least two things that could be wrong with this.

> [!check]- Answer & Why
>
> - **The average stress hides the peak.** A sharp corner crowds the force flow, so the local stress can be several times the average.
> - **Yield strength is the wrong limit for a vibrating part.** Repeated loading can grow a crack at stresses far below yield.
> - **Stronger is not tougher.** Toughness is resistance to breaking by absorbing energy, and many hard, strong steels have less of it, especially in the cold.
> - **A checklist line is not a working barrier.** It helps only if the person can actually detect the crack before the part breaks.

---

### Conceptual Why + Worked Example

#### Why five passes, then a weave

Each subject asks a question the others miss. If you stop at the first answer that sounds complete, you fix one link and leave the rest ready to act again.

| Pass | Question | Why it is separate |
| --- | --- | --- |
| 1. Event | What was actually observed? | Keeps guesses out of the starting facts |
| 2. Limit | Which material limit was crossed? | Strength, fatigue, toughness and creep are different limits |
| 3. Make | What did the process leave behind, and what does it cost at this quantity? | Flaws and economics both come from the route |
| 4. Fit | Can the process hold the dimensions that matter? | A good drawing can still yield bad parts |
| 5. Barriers | What should have stopped it? | Parts fail; safety systems decide the consequences |
| Weave | How do the links connect, and how sure am I? | Turns five findings into one verdict |

#### The case: the cold-store hanger

**Pass 1: Event.** A hanger strap 30 mm wide and 5 mm thick broke at an inside corner. The pipe sagged, a bolted joint opened, and ammonia escaped. The gas alarm did not sound. A worker smelled the gas and people evacuated.

The broken surface shows two regions:

<!-- tapestry-visual:start id=ch08.it07.v1 -->
![Broken face of a steel strap with curved bands radiating from one corner and a rough granular area over the remainder.](Attachments/ch08_it07_v1.jpg)
*The surface is a diary: a slow crack from one corner, then one fast break.*
<!-- tapestry-visual:end id=ch08.it07.v1 -->

The **crack origin** sits at the inside corner. The **stepwise growth bands** are the signature of fatigue (a crack creeping forward under repeated loading). Where **growth stops**, the remaining metal could no longer hold, giving the **sudden final fracture**.

**Pass 2: Limit.** The load is 12,000 N of steady weight, swinging ±9,000 N with compressor vibration. The cross-section is $30 \times 5 = 150 \text{ mm}^2$.

$$
\text{highest average stress} = \frac{21{,}000}{150} = 140 \text{ MPa} \qquad \text{average swing (half the range)} = \frac{9{,}000}{150} = 60 \text{ MPa}
$$

A naive check says $900 / 140 \approx 6.4$ times margin. Now include the corner. The stress concentration factor (peak ÷ average) is about 3.5 for this sharp corner and about 1.5 for the original rounded one.

| At the corner | Sharp (replacement) | Rounded (original) |
| --- | --- | --- |
| Peak stress | $3.5 \times 140 = 490$ MPa | $1.5 \times 140 = 210$ MPa |
| Peak swing | $3.5 \times 60 = 210$ MPa | $1.5 \times 60 = 90$ MPa |
| Endurance limit of that steel* | 180 MPa | 130 MPa |
| Swing below the limit? | **No: a crack can start** | Yes |

*The endurance limit is the stress swing below which test pieces of a steel survive essentially any number of cycles. The values given here already allow for this surface finish and steady load.

*Rationale:* the "weaker" original hanger was safer for this duty because its shape kept the swing under its limit.

#### Stronger was not tougher

Later tests on the broken steel at −25 °C give a fracture toughness (resistance to a crack running) of 35 MPa·√m. The original cold-rated steel gives 70.

The critical crack size (the length at which a crack runs on its own) scales with the **square** of toughness at the same stress:

$$
\left(\frac{35}{70}\right)^2 = \frac14
$$

If the original hanger could tolerate a 12 mm crack, the replacement tolerated only about **3 mm**.

The monthly visual check reliably finds cracks of **5 mm** or more. This is the margin question from *Finding Flaws Before They Find You*:

- Original steel: $12 - 5 = +7$ mm. There is a chance to catch the crack.
- Replacement: $3 - 5 = -2$ mm. The part can break before the crack is reliably visible.

*Rationale:* doing the inspection more carefully or more often cannot be relied on when the flaw that matters is smaller than the method's detection limit.

#### Pass 3: Make

Forty hangers are needed to replace every suspect one. **Screen first**, then cost.

| Route | Screen | Fixed cost | Per part | Unit cost at 40 |
| --- | --- | --- | --- | --- |
| Machine from certified cold-rated plate | Passes | $300 | $45 | $300/40 + 45 = \$52.50$ |
| Cast | Not yet: alloy and porosity (trapped holes) unproven | $2,400 | $15 | $2400/40 + 15 = \$75$ |
| Metal 3D print | Not yet: no cold fatigue data | $200 | $90 | $200/40 + 90 = \$95$ |

**Flip condition:** casting and machining cost the same at $(2400-300)/(45-15) = 70$ parts. Above 70, casting would be cheaper, **but only if it first passes the screen**.

#### Pass 4: Fit

The new drawing requires a corner radius of 4.0 to 6.0 mm. A trial batch measures from 3.8 to 5.0 mm, centred at 4.4 mm.

- Capability (tolerance width ÷ process spread) is $2.0 / 1.2 \approx 1.7$. The process is narrow enough.
- Centering fails. The centre is only 0.4 mm above the lower limit, but half the spread is 0.6 mm, so some corners are too sharp.

The fix is to **re-centre** at 5.0 mm, giving 4.4 to 5.6 mm. Buying a more precise machine is unnecessary. The broken hanger's drawing had **no radius requirement at all**, and its corner measured 0.5 mm.

#### Pass 5: Barriers

The hazard is ammonia under pressure. The top event (the moment control is lost) is its escape.

| Barrier | Side of top event | State | Systemic cause to probe |
| --- | --- | --- | --- |
| Change review before substituting material | Preventive | Missing | Swap treated as "like for like" |
| Drawing with radius specified | Preventive | Missing | No check of replacement drawings |
| Hanger inspection | Preventive | Present but ineffective | Checklist asked "hanger in place?" |
| Vibration control | Preventive | Missing | Vibration accepted as normal |
| Gas alarm | Mitigating | Failed | Dormant safeguard never proof-tested (deliberately triggered to see that it works) |
| Evacuation | Mitigating | Worked | Relied on someone smelling gas |

The checklist was 100% complete. That shows **compliance**, not **barrier health**.

This echoes *Flixborough: The Temporary Pipe*. In 1974 a temporary bypass pipe was installed without proper engineering design review, it failed, and the explosion killed 28 people. The shared pattern is a hurried change that nobody competent was asked to judge.

#### The weave: chain, confidence, gaps

```mermaid
flowchart TD
    A["Unreviewed steel swap<br/>ESTABLISHED"] --> B["Sharp 0.5 mm corner<br/>ESTABLISHED"]
    A --> C["Low toughness in cold<br/>ESTABLISHED by test"]
    V["Compressor vibration<br/>size of load PROBABLE"] --> D["Fatigue crack from corner<br/>ESTABLISHED"]
    B --> D
    D --> E["Fast fracture at short crack<br/>PROBABLE"]
    C --> E
    I["Visual check cannot catch it<br/>PROBABLE"] --> E
    E --> F["Pipe sags, joint leaks<br/>ESTABLISHED"]
    F --> G["Ammonia release"]
    H["Alarm dormant and dead<br/>ESTABLISHED"] --> J["Late warning to people"]
    G --> J
```

Use these labels consistently:

| Label | Meaning |
| --- | --- |
| **Established** | Direct evidence: a measurement, record or surface feature |
| **Probable** | Fits the evidence, but an alternative is not yet excluded |
| **Possible** | Plausible, with no direct evidence yet |
| **Unknown** | You cannot judge; say so |

**A conclusion can be no more certain than the weakest link it depends on.**

**Verdict.** *Established:* a fatigue crack started at a sharp corner on an unreviewed replacement hanger. *Probable:* low toughness let it break while the crack was still too short to be reliably seen.

**Gaps and what would close them:**

- Actual vibration load: measure strain on a neighbouring hanger while the compressor runs.
- Critical crack size: measure the length of the banded region on the broken face.
- Spread of the problem: check every other substituted hanger now.

**Actions, strongest first:** reduce the vibration at its source; restore cold-rated steel and a rounded corner; require review for any substitution; proof-test the alarm on a schedule.

Remove any one of the material, shape, inspection or review links and the story changes. **This failure does not belong to one discipline.** The wartime welded ships showed the same thing: cold-brittle steel, sharp hatch corners and continuous welded crack paths acted together.

---

### Faded Example

**The printed latch.** A maker of hot-wash cabinets 3D prints the door latch. The wash liquid is caustic (it burns skin) and runs at 70 °C. The printing polymer softens at about 60 °C (its glass transition temperature). Latches are printed so that their layers lie **across** the pulling force.

After three weeks one latch stretched and broke, the door opened, and an operator was sprayed. A magnet was found taped over the door switch that should stop the pump when the door opens.

Passes 1 and 2 are done for you:

- **Event:** latch deformed and broke; door opened with the pump running; operator sprayed.
- **Limit:** service temperature is above the softening point, so the latch can creep (slowly stretch under steady load). Layer joints across the load are a likely weak plane.

> [!question] Complete passes 3 to 5 and the weave  
> **3. Make.** The firm needs 3,000 latches. Printing: $100 fixed, $6.00 each. Injection molding in a heat-resistant polymer: $9,000 fixed, $0.40 each. A manager says, "Buy more printers and our unit cost will fall like molding's." Find the crossover, both unit costs at 3,000, and judge the claim.
>
> **4. Fit.** The latch should overlap its catch by 4.0 mm. Position tolerances that add up along the chain: door ±2.0, latch ±1.0, catch ±1.5 mm. Find the worst-case overlap.
>
> **5. Barriers.** Name the two barriers that failed and one thing to do for each.
>
> **Weave.** Which links are established, which are not, and what evidence would settle them?

> [!check]- Answer & Why  
> **3. Make.** Crossover: $(9000-100)/(6.00-0.40) \approx 1{,}589$, so molding is cheaper from about 1,590 parts. At 3,000, molding costs $9000/3000 + 0.40 = \$3.40$ and printing costs $100/3000 + 6.00 \approx \$6.03$.
>
> The claim is false. More printers add **capacity**, but each part still needs its own machine time and material. Molding gets cheaper with quantity because one large tooling cost is spread across many fast cycles. The molded material must still pass the screen for heat, chemicals and creep.
>
> **4. Fit.** The worst-case variation is $2.0 + 1.0 + 1.5 = 4.5$ mm. The overlap can be $4.0 - 4.5 = -0.5$ mm, meaning the hook misses the catch. Tighten or remove links in the chain, or redesign for more overlap or adjustment. A better polymer alone will not fix this.
>
> **5. Barriers.** The latch failed: change the material or design and verify it hot and under load. The door switch was defeated: find out **why** people taped it (nuisance stops? a misaligned door?), fix that, fit a switch that is harder to defeat, and proof-test it. A face shield would reduce injury but sits low in the hierarchy of controls (the ranking from removing a hazard down to relying on protective gear).
>
> **Weave.** *Established:* service temperature exceeds the softening point; the magnet was present at inspection. *Probable:* softening and creep caused the stretching. *Possible:* weak layer joints set the break location, and poor overlap added to the door opening. *Unknown:* when the magnet was fitted and how many other cabinets have one.
>
> To close the gaps, check whether the break follows a layer plane, measure the overlap on that cabinet, and inspect the other cabinets. Stop using suspect cabinets while you do.

---

### Boundary Conditions & Failure Modes

The five passes organize judgment but cannot supply missing facts. Watch for these breakdowns.

| Where it breaks | What to do |
| --- | --- |
| The broken surface is rubbed, rusted or lost | Downgrade the mechanism to *possible*; look for matching unbroken parts |
| Causes feed each other (corrosion pits start fatigue cracks) | Draw branches and loops; do not force one straight line |
| No material data for the real temperature or environment | Say *unknown* and name the test; do not borrow room-temperature values |
| Cost inputs are guesses | Give the crossover and say which quantity or price would flip the choice |
| Worst-case stack-up looks alarming | Check how likely it is; random errors partly cancel, but a one-sided drift does not |
| The story ends at "the worker did it" | Ask what latent conditions (weaknesses already in place) made that act likely or harmful |
| Knowing the ending makes warnings look obvious | Ask what people could actually see and know at the time |

Two traps deserve special care.

**Precise is not certain.** "Margin = −2 mm" looks exact, but it rests on a toughness value, a detection limit and an assumed load. Name those inputs.

**Uncertain is not safe.** You may be unsure *why* something broke and still be sure that similar parts must be supported or shut down now. The burden of proof is on showing it is safe to continue.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: the folding scooter hinge  
> Cast aluminium scooter hinges are breaking. Broken faces show curved bands spreading from a small cavity inside a thick lump of the casting, then a rough zone.
>
> - **Test claim:** "Survived 100,000 folds, so it will last indefinitely." The hinge is also loaded by every road bump.
> - **Quantity:** 5,000. Casting: $14,000 fixed, $4 each. Machining from solid: $500 fixed, $22 each.
> - **Pin fit:** pin 10.00 ± 0.02 mm; hole 10.05 ± 0.06 mm. Required clearance (gap on diameter) is 0.01 to 0.08 mm.
> - **Inspection:** X-ray on a few parts per batch reliably finds cavities of 1.0 mm or more. Analysis suggests 0.6 mm can start a crack here.
>
> Give your verdict on the material limit, process economics, tolerance and barriers. State your confidence and gaps.

> [!check]- Answer & Why  
> **Material limit.** Fatigue from a casting cavity: **established** by the bands and origin. The thick lump is a likely hot spot that freezes last and shrinks with nothing to feed it (**probable**).
>
> The test claim fails twice. Bumps add far more load cycles than folding, and they were not what was tested. Aluminium alloys also generally have **no true endurance limit**, so a design life in cycles must be stated.
>
> **Economics.** Crossover: $(14000-500)/(22-4) = 750$. At 5,000, casting costs $6.80 and machining $22.10. Casting is cheaper, but the current casting fails the screen. First even out the section or add a riser (a reservoir of molten metal that feeds shrinkage), then retest. Hot isostatic pressing (heat plus gas pressure to close internal holes) or forging are alternatives to evaluate and cost.
>
> **Tolerance.** Tightest: $9.99 - 10.02 = -0.03$ mm, so the pin interferes. Loosest: $10.11 - 9.98 = 0.13$ mm, so it is too slack. It fails at **both** ends. A finishing cut giving a hole of 10.03 to 10.06 mm yields 0.01 to 0.08 mm. Add that operation's cost to each route that needs it.
>
> **Barriers.** The X-ray margin is $0.6 - 1.0 = -0.4$ mm, and sampling leaves most parts unexamined. It cannot be the main safeguard. Prevent the cavity by design and process control, and use a finer test method where it is justified.
>
> **Gaps.** Real road-load measurements, cavity sizes across batches, fatigue test results for the revised casting, and the number of hinges in service.
>
> **Action now.** Warn riders and recall or withdraw the affected batches. A hinge failure can throw a rider, and waiting for complete data is not justified.

> [!question] Transfer: the pool ceiling  
> A heavy ceiling hangs over an indoor swimming pool from stainless steel rods, hidden above panels. The air is warm and carries chlorine compounds. The builder chose the **highest-strength** grade "for extra margin."
>
> After 12 years, a contractor finds one rod cracked. It has barely stretched, shows little rust, and has fine **branching** cracks. The annual checklist, "ceiling inspected from floor level," is fully signed.
>
> What is your verdict, how sure are you, and what happens today?

> [!check]- Answer & Why  
> **Mechanism.** Stress corrosion cracking (cracks driven by steady tension plus a particular corrosive environment) is **probable**: chlorides, sustained load, branched cracks, little stretching and little metal loss fit together. Hydrogen embrittlement (absorbed hydrogen making metal brittle) is **possible** and not yet excluded.
>
> **Material.** "Stronger gives more margin" is wrong here, because susceptibility to environmental cracking tends to rise with strength, and suitability depends on the alloy in *this* environment.
>
> **Barriers.** Inspection from the floor cannot see hidden rods, so the signed checklist shows nothing about their condition. The rods share material, age and air, so this is a **common-cause** threat: having many rods does not make them independent. One failure also shifts load onto its neighbours.
>
> **Today.** Close the pool area and support or remove the ceiling. You do not need a confirmed mechanism to act.
>
> **To close the gaps.** Examine the crack under a microscope, identify the alloy and deposits, inspect every rod up close, and check the load each carries.
>
> **Lasting fix.** Prefer a lighter or self-supporting design, choose a material proven for this atmosphere, control the humid chloride air, make rods accessible, and specify an inspection method and interval that can actually detect the cracking. If that cannot be shown, do not rely on inspection.

---

### Retention Anchors

**Sequence:** Event → Limit → Make → Fit → Barriers → Chain, confidence, gaps.

**Decision triggers**

| When you see | Ask |
| --- | --- |
| "It's well below yield" | What about peaks, repeated loads, cracks, heat, cold and environment? |
| "We used a stronger grade" | What happened to toughness and environmental cracking? |
| "We inspect it" | Is the critical flaw larger than the detectable one, with time to act? |
| "Printing will get cheaper at volume" | Which cost is actually being spread across parts? |
| "The drawing is within spec" | Can the process hold it, centred, through the whole dimension chain? |
| "All checks were completed" | Did anyone verify that the barrier would work? |

**Invariants**

- Screen before you cost.
- Shape, material and environment act together.
- A verdict is no surer than its weakest necessary link.
- Every gap should name the evidence that would close it.

**Error traps**

- Stopping at the first discipline that offers an explanation.
- Treating the final trigger as the root cause.
- Reading a full checklist or a low injury rate as proof against a major accident.
- Delaying protective action until the diagnosis is certain.

**The one-sentence verdict form:** *"I judge ___ (confidence: ___) because ___; I do not yet know ___; ___ would settle it; meanwhile, ___."*

## Chapter 8 Synthesis: Judging Barriers: From Checklists to Real Protection

This chapter asks one thing in many forms: **will this protection actually work, against this threat, on the day it is needed?**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    H["Hazard: something that can cause harm"]
    ISD["Shrink it: eliminate, substitute, minimize, moderate, simplify"]
    T["Threats: damage, error, change"]
    PB["Preventive barriers"]
    TE["Top event: control is lost"]
    MB["Mitigating barriers"]
    C["Consequences"]
    SC["Shared cause: sensor, supply, people, maintenance, place, load"]
    DF["Dormant fault: broken with no symptom"]
    PT["Proof test and field verification"]
    CL["Ticked checklist"]
    ND["Drift: survived departures become normal"]
    SW["Stop-work: safety must be shown"]
    V["Verdict: confidence, gaps, next evidence, interim action"]

    ISD -->|"reduces or removes"| H
    H --> T
    T --> PB
    PB -->|"fail or missing"| TE
    TE --> MB
    MB -->|"fail or missing"| C
    SC -.->|"can defeat several"| PB
    SC -.-> MB
    DF -.->|"hides in"| PB
    DF -.-> MB
    PT -->|"reveals"| DF
    CL -.->|"is not by itself"| PT
    ND -.->|"erodes"| PB
    ND -.-> MB
    SW -->|"interrupts"| ND
    C -.->|"investigate"| V
    TE -.->|"investigate"| V
```

**Read it as a story.** First try to shrink the hazard. For what remains, block the paths to loss of control and limit what follows. Then ask what could quietly disable those blocks.

### Side-by-Side Discrimination Table

| Confusable pair | First means | Second means | What goes wrong if you mix them up |
| --- | --- | --- | --- |
| **Elimination / substitution** vs **engineering control** | Remove or swap the hazard | Keep the hazard and guard against it | You assume a guard leaves nothing to go wrong |
| **Passive** vs **active** | Works by being there (a bund wall) | Must sense and move (an automatic shutoff valve) | You forget that the sensor, power and moving part can fail |
| **Active** vs **procedural** | A device responds | A person must notice, decide and act | You rely on someone having time and a clear signal |
| **Preventive** vs **mitigating** | Stops the chosen top event | Limits harm after it | You count an alarm or sprinkler as stopping the release |
| **Redundant** vs **independent** | There is more than one | One failing does not come with the other failing | You multiply failure chances that share a cause |
| **Visual check** vs **proof test** | Looks for visible problems | Makes the safeguard do its whole job | A stuck valve passes because it looks fine |
| **Compliance** vs **barrier health** | A stated requirement was met | The safeguard can act when called on | A full checklist is read as full protection |
| **Strength** vs **toughness** vs **fatigue life** | Resists yielding or breaking under load | Resists cracking suddenly (**fatigue life** is how long it survives repeated load) | A "stronger grade" cracks just as soon, or more suddenly |
| **Molding cost** vs **printing cost** | Tooling is spread over many parts | Each part carries a largely fixed cost | You expect printing to keep getting cheaper with volume |

### Interleaved Practice Set

> [!question] Problem 1: Two switches, one pipe  
> A tank has two identical high-level switches, either of which can stop the filling pump. Both sense the liquid through **one shared pipe**. Each switch is proof tested once a year and fails dormantly at about 0.1 per year. The shared pipe has an average chance of being blocked of 0.005. A weekly checklist says "switches present, no damage: OK."
>
> 1. Estimate each switch's average chance of being dead.
> 2. A manager multiplies the two and reports the result. What is wrong?
> 3. What does the weekly tick show?

> [!check]- Answer & Why
>
> 1. $\lambda T/2 = 0.1 \times 1 / 2 = 0.05$, or about 5%.
> 2. The product is $0.05 \times 0.05 = 0.0025$. But the blocked pipe alone defeats both switches with a chance of 0.005. The real figure cannot be below that **floor**, so it is at least twice the reported value. Give one switch a separate connection, ideally with a different sensing method.
> 3. It shows the switches were there and looked undamaged. It does not show that they sense a high level or stop the pump. A proof test must include the pipe, the switch, the wiring and the pump stop, followed by restoration.
>
> **Why it matters:** testing more often shortens the hidden time, but only for faults the test can actually find.

> [!question] Problem 2: Sorting the solvent shop  
> The top event is **"flammable solvent escapes its container."** Classify each item as preventive, mitigating, a change to the hazard, or not a barrier:  
> (a) a self-closing safety can, (b) grounding to control static sparks, (c) sprinklers, (d) switching to a water-based cleaner, (e) a safety poster.
>
> Then say which change you would investigate first.

> [!check]- Answer & Why
>
> - **(a) Preventive.** It helps keep the liquid contained.
> - **(b) Mitigating.** It may prevent a *fire*, but the escape has already happened.
> - **(c) Mitigating.** They limit fire damage.
> - **(d) Changes the hazard.** This is substitution.
> - **(e) Not a barrier.** A poster cannot itself stop or limit the event.
>
> Investigate **(d)** first, because it can remove the flammable material from the task. Confirm that the new cleaner does the job and check what new hazards it brings. Keep the existing safeguards until the change is verified.

> [!question] Problem 3: The "better" bracket  
> A welded lifting bracket cracked at the edge of a weld after many lifts. The proposed fix is a "temporary, like-for-like" printed bracket in a stronger steel. Printing costs $900 per part. Casting costs $60,000 for tooling plus $150 per part. The site needs 20 brackets.
>
> Which is cheaper, and should you choose on that basis?

> [!check]- Answer & Why  
> **Cost at 20 parts:** printing is $20 \times 900 = \$18{,}000$. Casting is $60{,}000 + 20 \times 150 = \$63{,}000$. The costs break even at $60{,}000 / 750 = 80$ parts.
>
> **Do not choose on cost yet.** Screen both options against the must-meet limits first.
>
> - The likely mechanism is fatigue at the weld, which still needs confirming. Higher strength alone may not improve it.
> - A new material and process is **not** like-for-like. It needs a change review.
> - A printed part may have rough surfaces or internal flaws that matter under repeated load.
> - "Temporary" needs an expiry date and a named reviewer.
>
> Meanwhile, take the cracked design out of lifting service and check the other brackets with a method able to find these cracks.

> [!question] Problem 4: "It always does that"  
> A cooling-water pump seal has leaked slightly for months with no damage. Tonight the plant will run it hotter than ever before. A technician objects. The supervisor replies, "Show me it will fail." After a later failure, the report says "operator error: retrain."
>
> What went wrong before and after the failure?

> [!check]- Answer & Why  
> **Before:** this is drift. A departure survived for months was treated as normal, and the burden of proof was reversed. The question should have been, "What shows the seal is safe at this temperature?" With no such evidence, work should stop or stay within conditions that have been shown to be safe.
>
> **After:** "retrain" leaves the seal, the temperature limit and the decision rule unchanged. A new crew could meet the same trap. Actions should address the seal mechanism, set a clear limit for running with a leak, require review for new operating conditions and protect stop-work authority.

### Novel Transfer Challenge

> [!question] The battery-swap depot  
> A depot charges e-trike battery packs on closely spaced open racks. One charging controller, on one power supply, both **cuts off charging** and **sounds the heat alarm**. Staff tick "alarm panel light on" each shift. Swollen packs are sometimes recharged because "they've been fine before."
>
> A rider drops a pack, returns it, and it is put on charge. Later it catches fire and spreads to its neighbors. The draft report says: "Rider mishandled pack. Remind riders. Add a checkbox."
>
> The proposed technical fix is to "switch to a safer battery chemistry."
>
> Judge the report and the fix. Name the top event, the barrier weaknesses, your actions and a one-sentence verdict.

> [!check]- Answer & Why  
> **Top event:** a pack goes into thermal runaway (uncontrolled self-heating). The drop is a plausible threat, not yet a proven cause.
>
> **Barrier weaknesses**
>
> - No stated inspection or quarantine stopped a dropped pack from being charged.
> - Charging cut-off and alarm share a controller and supply, so one fault could defeat both.
> - A panel light does not show that the sensor detects heat, the alarm sounds or charging stops.
> - Close, open racks let one pack's fire reach others.
> - Recharging swollen packs is normalization of deviance.
>
> **The chemistry change:** some chemistries, such as lithium iron phosphate, are generally less prone to thermal runaway and release less heat. This moderates the hazard but does **not** eliminate it. It also requires a change review, including compatible chargers and controls.
>
> **Actions, strongest first where practical**
>
> 1. Keep fewer charged packs in one place.
> 2. Evaluate a less hazardous chemistry.
> 3. Separate packs with tested fire-resistant compartments or spacing, with safe venting.
> 4. Make heat detection independent of charge control, and proof test both fully.
> 5. Quarantine dropped or swollen packs away from people and combustibles, and do not recharge them.
>
> Procedures and rider reporting still help, but they should not be the only protection.
>
> **Verdict:** *"I judge the report inadequate (confidence: high) because it leaves the shared failure and fire-spread paths open; I do not yet know what started the runaway; examining the pack remains, charging records and tested controller functions would help settle it; meanwhile, quarantine suspect packs, reduce and separate stored packs, and do not rely on unverified cut-off or alarm functions."*
>
> **Why this transfers:** you did not need to be a battery expert to ask what must go right, what is shared and what someone has actually seen work.

