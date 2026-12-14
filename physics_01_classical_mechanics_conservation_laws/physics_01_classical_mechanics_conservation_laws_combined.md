# Physics 01 — Classical Mechanics & Conservation Laws

## Syllabus

### Pre-training: Units, Rates, Triangles, Arrows and Time Steps
- Quantities, Units, and the Dimension Check
- Algebra Moves: Squares, Scaling, and Two Linked Equations
- Rate of Change as Slope
- Accumulation as Signed Area
- Triangles: Similarity, Pythagoras, Sine and Cosine
- Vectors as Arrows: Components, Sums, and Changes
- Time-Stepping: Trace It, Then Write It

### Kinematics: Describing Motion
- Frames, Position, and Displacement
- Velocity and Acceleration as Rates of Change
- Constant Acceleration, Rebuilt from One Graph
- Free Fall
- Projectiles: Two Motions, One Clock
- Circular Motion: Accelerating at Constant Speed

### Newton's Laws and the Free-Body Diagram
- Force as Interaction and the Law of Inertia
- Second Law: Net Force Changes Velocity
- Third Law: Pairs Act on Different Bodies
- Free-Body Diagrams from First Principles
- Weight, Normal Force, and Scale Readings

### Force Models: Slopes, Friction, Ropes, Curves, Springs and Drag
- Inclines and Tilted Axes
- Static and Kinetic Friction
- Tension and Connected Bodies
- Circular-Motion Dynamics
- Ideal Springs and Hooke's Law
- Drag and Terminal Velocity

### Work and Energy Conservation
- Work: Force Along a Displacement
- Kinetic Energy and the Work-Energy Theorem
- Potential Energy: Gravity and Springs
- Conserving Mechanical Energy with Bar Charts
- Friction and the Full Energy Ledger
- Power and Efficiency
- Which Tool: Forces or Energy?

### Linear Momentum, Collisions and Centre of Mass
- Momentum and Impulse
- Momentum Conservation from the Third Law
- Collisions and Explosions in One Dimension
- Momentum in Two Dimensions
- Centre of Mass
- Chaining Momentum and Energy

### Rotation: Torque and Moment of Inertia
- Angular Kinematics and Radians
- Torque and the Lever Arm
- Static Equilibrium
- Moment of Inertia: Where the Mass Sits
- Rotational Dynamics and Massive Pulleys

### Rolling and Angular Momentum
- Spin Energy and Rolling
- Angular Momentum
- Conservation of Angular Momentum
- Three Ledgers: Energy, Momentum, Angular Momentum

### Oscillations and Cold-Scenario Synthesis
- Simple Harmonic Motion: The Restoring Pattern
- Oscillation as the Shadow of Circular Motion
- Deriving the Oscillation Period
- Energy in Oscillation
- Pendulums and the Small-Angle Boundary
- Cold-Scenario Synthesis

---

# Pre-training: Units, Rates, Triangles, Arrows and Time Steps

## Quantities, Units, and the Dimension Check

## Quantities, Units, and the Dimension Check

### Advance Organizer

**Position.** This is the first unit of Classical Mechanics. Later equations about motion, force, energy and momentum can all be screened with the tool built here.

**Prerequisite refresher.** You can multiply and divide signed numbers, fractions and decimals; here the same fraction rules also apply to unit symbols.

**Problem solved.** Given a number from a measurement or an equation from an uncertain memory, you will be able to:

1. State what the number measures.
2. Rewrite it in another unit without changing the physical amount.
3. Reject equations that cannot possibly be true.

> [!question] Entry Prediction  
> A walker moves at a **steady** speed of $4\ \mathrm{m/s}$, meaning 4 metres are covered in each second. The walk lasts $10\ \mathrm{s}$.
>
> Two proposed rules for the distance are $v \times t$ and $v \div t$, where $v$ is the speed and $t$ is the time.
>
> Write down the **unit** that each rule produces. Which one can be a distance?

> [!check]- Answer & Why
>
> - $v \times t$: $\dfrac{\mathrm{m}}{\mathrm{s}} \times \mathrm{s} = \mathrm{m}$. The second on the bottom and the second on top divide to 1. The result is a length.
> - $v \div t$: $\dfrac{\mathrm{m}}{\mathrm{s}} \div \mathrm{s} = \dfrac{\mathrm{m}}{\mathrm{s} \times \mathrm{s}}$. This is not a length.
>
> **Why it matters:** the units rejected $v \div t$ before any numbers were calculated.

---

### Concrete-to-Abstract Model

#### Concrete: measuring one table

Lay a 1-metre stick along a table. It fits end to end exactly 3 times. The table's length is

$$
3\ \mathrm{m} = 3 \times (1\ \mathrm{m})
$$

Now use a 1-centimetre block, where 100 cm make 1 m. It fits 300 times.

| Measuring piece | Number of copies | Written quantity |
| --- | --- | --- |
| 1 metre stick | 3 | $3\ \mathrm{m}$ |
| 1 centimetre block | 300 | $300\ \mathrm{cm}$ |

The table did not change. The number and the unit changed **together**.

> **Quantity = number × unit.** A **unit** is an agreed-upon amount used for comparison. The number says how many copies of it you have.

"The length is 3" is incomplete: 3 metres, 3 centimetres and 3 kilometres are very different lengths.

#### Base units and derived units

**SI** is the international system of units. It has seven base units; this stage of mechanics needs three.

| Kind of thing measured | SI base unit | Symbol |
| --- | --- | --- |
| Length | metre | $\mathrm{m}$ |
| Mass (amount of matter, in everyday terms) | kilogram | $\mathrm{kg}$ |
| Time | second | $\mathrm{s}$ |

The **kilogram**, not the gram, is the SI base unit of mass.

A **derived unit** is built by multiplying or dividing base units.

| Concrete meaning | Quantity | Derived unit |
| --- | --- | --- |
| Count 1 m × 1 m tiles covering a floor | Area | $\mathrm{m \times m = m^2}$ |
| Count 1 m × 1 m × 1 m boxes filling a space | Volume | $\mathrm{m^3}$ |
| Metres covered in each second | Speed | $\mathrm{m/s}$ |
| Kilograms in each cubic metre | Density | $\mathrm{kg/m^3}$ |

Some bundles get a short name. One **newton** (N) is shorthand for $1\ \mathrm{kg \cdot m/s^2}$. Its physical meaning comes later; for now, treat it only as a bundle of units. The dot means "multiplied by".

The **dimension** of a quantity is the *kind* of thing it measures, such as length, time, or length divided by time. Metres and kilometres are different units with the same dimension.

**Symbol warning:** an italic $m$ often stands for "the mass", while an upright $\mathrm{m}$ means "metre".

#### Representational: convert by multiplying by one

The prefix **kilo** means 1000, so $1\ \mathrm{km} = 1000\ \mathrm{m}$. The top and bottom of this fraction are the same length, so the fraction equals 1:

$$
\frac{1000\ \mathrm{m}}{1\ \mathrm{km}} = 1
$$

This is a **conversion factor**. Multiplying by it keeps the quantity the same and changes how it is written.

$$
2.5\ \mathrm{km} \times \frac{1000\ \mathrm{m}}{1\ \mathrm{km}} = 2500\ \mathrm{m}
$$

Place the unit you want to remove on the opposite side of the fraction bar. Then $\mathrm{km} \div \mathrm{km} = 1$.

If the factor is upside down:

$$
2.5\ \mathrm{km} \times \frac{1\ \mathrm{km}}{1000\ \mathrm{m}} = 0.0025\ \frac{\mathrm{km}^2}{\mathrm{m}}
$$

This is still equal to the original length, but it is not the form you wanted. The leftover units tell you to flip the factor.

**Adding and subtracting** require the same unit:

$$
3\ \mathrm{m} + 20\ \mathrm{cm} = 3\ \mathrm{m} + 0.2\ \mathrm{m} = 3.2\ \mathrm{m}
$$

No conversion can turn $3\ \mathrm{m} + 2\ \mathrm{s}$ into one quantity, because length and time have different dimensions.

#### Abstract: the dimension check

A **term** is a piece of an equation separated from other pieces by $+$, $-$ or $=$.

> **Invariant:** in a physically meaningful equation, every term that is added, subtracted or set equal must have the same dimension.

```mermaid
flowchart TD
    A["Write each symbol with its unit"] --> B["Convert to matching units (m, kg, s)"]
    B --> C["Multiply and divide the units within each term"]
    C --> D{"Do all added, subtracted and equated terms match?"}
    D -- "No" --> E["Equation is WRONG"]
    D -- "Yes" --> F["Equation is NOT RULED OUT"]
    F --> G["Test the numbers against the physical situation"]
```

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: a cyclist

A cyclist rides at a steady $18\ \mathrm{km/h}$ for $2$ minutes. How many metres are covered? Here h means hour and min means minute.

**Step 1: record the quantities.** $v = 18\ \mathrm{km/h}$ and $t = 2\ \mathrm{min}$.  
*Why:* the units disagree (hours against minutes), so multiplying $18 \times 2$ would not give metres.

**Step 2: convert the speed.**

$$
18\ \frac{\mathrm{km}}{\mathrm{h}} \times \frac{1000\ \mathrm{m}}{1\ \mathrm{km}} \times \frac{1\ \mathrm{h}}{3600\ \mathrm{s}} = 5\ \frac{\mathrm{m}}{\mathrm{s}}
$$

*Why:* each factor equals 1. The first removes km and the second removes h.

**Step 3: convert the time.**

$$
2\ \mathrm{min} \times \frac{60\ \mathrm{s}}{1\ \mathrm{min}} = 120\ \mathrm{s}
$$

*Why:* the speed now uses seconds, so the time must too.

**Step 4: build the model from its meaning.** Each second adds 5 m, and there are 120 seconds. So $d = v \times t$, where $d$ is distance.  
*Why:* repeated equal amounts are counted by multiplication. This reasoning supports the equation.

**Step 5: check, then calculate.**

$$
d = 5\ \frac{\mathrm{m}}{\mathrm{s}} \times 120\ \mathrm{s} = 600\ \mathrm{m}
$$

*Why:* the result is in metres, so the unit check passes.

**Boundary:** $d = v \times t$ as used here requires a **steady** speed. If the speed changes during the ride, one value of $v$ does not describe every second. The unit check cannot detect this problem.

#### Faded practice: you finish it

> [!question] Complete Steps 3 and 4  
> A walker moves at a steady $1.5\ \mathrm{m/s}$. How long does it take to cover $0.9\ \mathrm{km}$?
>
> **Step 1:** $0.9\ \mathrm{km} \times \dfrac{1000\ \mathrm{m}}{1\ \mathrm{km}} = 900\ \mathrm{m}$
>
> **Step 2:** start from $d = v \times t$. Divide both sides by $v$ to get $t = d \div v$.
>
> **Step 3:** carry the units through $d \div v$. What unit remains?
>
> **Step 4:** calculate $t$, then convert it to minutes.

> [!check]- Answer & Why  
> **Step 3:** $\mathrm{m} \div \dfrac{\mathrm{m}}{\mathrm{s}} = \mathrm{m} \times \dfrac{\mathrm{s}}{\mathrm{m}} = \mathrm{s}$
>
> Dividing by a fraction means multiplying by it turned upside down. A time comes out, as required.
>
> **Step 4:** $t = 900 \div 1.5 = 600\ \mathrm{s}$, and $600\ \mathrm{s} \times \dfrac{1\ \mathrm{min}}{60\ \mathrm{s}} = 10\ \mathrm{min}$.
>
> **Why convert first:** $0.9 \div 1.5 = 0.6$ has units of $\mathrm{km \cdot s/m}$. It is not 0.6 seconds.

#### Misconception 1: "Units are labels added at the end"

**Refutation:** units take part in the calculation. Use $v = 4\ \mathrm{m/s}$ and $t = 10\ \mathrm{s}$.

| Operation | Number | Unit | Can it be a distance? |
| --- | --- | --- | --- |
| $v \times t$ | 40 | $\mathrm{m}$ | Yes |
| $v \div t$ | 0.4 | $\mathrm{m/s^2}$ | No |

Writing "m" after 0.4 does not repair the second row. It hides the error. ($\mathrm{m/s^2}$ is short for metres divided by seconds, then divided by seconds again.)

#### Misconception 2: "Matching units prove an equation"

For the same walker, compare two claims:

| Claim | Unit of right side | Prediction | Counted second by second |
| --- | --- | --- | --- |
| $d = v t$ | $\mathrm{m}$ | 40 m | 40 m: agrees |
| $d = 2 v t$ | $\mathrm{m}$ | 80 m | 40 m: disagrees |

Writing symbols side by side, as in $vt$, means multiply. The **2** is a **pure number**: it has no unit. The unit check therefore cannot see it.

The same blindness applies to $\tfrac{1}{2}$. Cut a 3 m by 2 m rectangle from corner to corner into two equal triangles.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 250" width="100%" style="max-width:360px" role="img">  
 <title>(svg_diagram) A 3 m by 2 m rectangle split into two triangles of equal area</title>  
 <polygon points="60,180 300,180 300,20" fill="currentColor" fill-opacity="0.22" />  
 <rect x="60" y="20" width="240" height="160" fill="none" stroke="currentColor" stroke-width="2" />  
 <line x1="60" y1="180" x2="300" y2="20" stroke="currentColor" stroke-width="2" />  
 <text x="140" y="78" text-anchor="middle" fill="currentColor" font-size="16">3 m²</text>  
 <text x="220" y="136" text-anchor="middle" fill="currentColor" font-size="16">3 m²</text>  
 <text x="180" y="202" text-anchor="middle" fill="currentColor" font-size="15">3 m</text>  
 <text x="34" y="105" text-anchor="middle" fill="currentColor" font-size="15">2 m</text>  
 <text x="180" y="236" text-anchor="middle" fill="currentColor" font-size="13">(svg_diagram) Rectangle 6 m² = two triangles</text>  
</svg>

For one triangle, both "base × height" and "½ × base × height" give $\mathrm{m^2}$. Only the second gives the correct 3 m². The picture settles the factor; the units cannot.

---

### Exit Check (Production & Transfer)

Answer both without looking back.

> [!question] Exit 1: explain the cause  
> A classmate says: "Multiplying by $\dfrac{1000\ \mathrm{m}}{1\ \mathrm{km}}$ makes a length 1000 times bigger. Also, if my units match afterward, my equation is proven."
>
> Explain what is wrong with both claims.

> [!check]- Answer & Why  
> **Claim 1:** the factor equals 1, because $1000\ \mathrm{m}$ and $1\ \mathrm{km}$ are the same length. The *number* becomes 1000 times bigger, while the *unit* becomes correspondingly smaller. The physical length is unchanged.
>
> **Claim 2:** matching units are necessary but not sufficient. Pure numbers such as $2$ or $\tfrac{1}{2}$ have no units, so a wrong or missing one leaves the check unchanged. A wrong measurement with the right unit, such as a width used in place of a height, also passes.

> [!question] Exit 2: transfer to new situations  
> **Part A.** A box-shaped tank is $2\ \mathrm{m}$ long, $50\ \mathrm{cm}$ wide and filled with water to a depth of $0.4\ \mathrm{m}$. The density of the water is $\rho = 1000\ \mathrm{kg/m^3}$ ($\rho$ is the Greek letter "rho").
>
> Let $M$ be the water's mass, $L$ the length, $W$ the width and $H$ the water depth. Test these claims, choose the correct one, and calculate $M$:
>
> 1. $M = \rho \div (L W H)$
> 2. $M = \rho L W H$
> 3. $M = \tfrac{1}{2} \rho L W H$
>
> **Part B.** A student writes $F = m v$, where $F$ is in newtons, $m$ is a mass and $v$ is a speed. Can this equation be rejected?

> [!check]- Answer & Why  
> **Part A.** Convert first: $50\ \mathrm{cm} \times \dfrac{1\ \mathrm{m}}{100\ \mathrm{cm}} = 0.5\ \mathrm{m}$.
>
> - Claim 1: $\dfrac{\mathrm{kg}}{\mathrm{m^3}} \div \mathrm{m^3} = \dfrac{\mathrm{kg}}{\mathrm{m^6}}$. This is not a mass, so it is **wrong**.
> - Claim 2: $\dfrac{\mathrm{kg}}{\mathrm{m^3}} \times \mathrm{m^3} = \mathrm{kg}$. It is not ruled out.
> - Claim 3: also gives $\mathrm{kg}$, because $\tfrac{1}{2}$ has no unit.
>
> Use the physical meaning to choose between 2 and 3. The water fills $2 \times 0.5 \times 0.4 = 0.4\ \mathrm{m^3}$. Each full cubic metre has a mass of 1000 kg, so $M = 0.4 \times 1000 = 400\ \mathrm{kg}$. **Claim 2 is correct.** Claim 3 would count only half the water.
>
> **Part B.** Yes. The left side is $\mathrm{N = kg \cdot m/s^2}$. The right side is $\mathrm{kg \cdot m/s}$. They differ by one division by seconds, so $F = mv$ is **wrong**. You can prove this without yet knowing what force means physically.

**Exit standard:** you pass if you explained why the factor equals 1, converted before calculating, rejected claims from their units, and used the physical situation to choose between claims that both passed.

---

### Retention Anchors

**Core primitives**

- Quantity = number × unit.
- Base units used here: $\mathrm{m}$, $\mathrm{kg}$, $\mathrm{s}$.
- Derived units are products and quotients of base units.
- A conversion factor is a fraction equal to 1.

**Causal edges**

- Smaller unit → more copies needed → larger number, same quantity.
- Units multiply and divide with the calculation → leftover units expose a wrong operation.
- Pure numbers have no units → the check cannot detect an incorrect $2$ or $\tfrac{1}{2}$.

**Boundary conditions**

- Mismatched dimensions: the equation is **wrong**.
- Matching dimensions: the equation is **not ruled out**, which is weaker than proven.
- Same dimension but different units, such as m and km: convert before calculating.
- $d = vt$: used here only for steady speed.

## Algebra Moves: Squares, Scaling, and Two Linked Equations

## Algebra Moves: Squares, Scaling, and Two Linked Equations

### Advance Organizer

**Goal.** By the end, you can do three things on a blank page:

1. Undo a square, and decide which sign makes physical sense.
2. Predict what doubling or tripling an input does to an output.
3. Solve two equations that share two unknowns.

**What you already have (from ch00.it01).** A quantity is a number times a unit, such as $3\ \text{m}$, and both sides of an equation must have the same units (the **dimension check**). You can also rearrange a one-unknown equation by doing the same thing to both sides.

**New words**

| Word | Plain meaning | Example |
| --- | --- | --- |
| **Square** of $x$, written $x^2$ | $x$ times itself | $5^2 = 25$ |
| **Square root**, written $\sqrt{\ }$ | The non-negative number whose square is the number inside | $\sqrt{25} = 5$ |
| **Constant**, often $k$ | A number (with units) that stays fixed within one situation | mass of each metre of one rope |
| **Proportional** | $y = kx$: the output is a fixed multiple of the input | 2 kg per metre of rope |
| **System** | Equations that must all be true at the same time | two clues about two masses |
| **Substitution** | Replacing a symbol with something equal to it | if $b = 2s$, write $2s$ where $b$ was |

**When these moves apply**

| What you see | Move |
| --- | --- |
| The unknown is squared, as in $x^2 = 25$ | Square root, then choose the sign |
| "What happens if the input is doubled?" | Scaling rule |
| Two unknowns and two separate facts | Substitution |

> [!question] Entry Prediction  
> Commit to answers before reading on.
>
> 1. A square metal plate with 10 cm sides has a mass of 200 g. A second plate has the same metal and thickness, with 20 cm sides. What is its mass?
> 2. How many different numbers $x$ satisfy $x^2 = 25$?

> [!check]- Answer & Why
>
> 1. **800 g, not 400 g.** Doubling the side doubles the width *and* the height, so four of the small plates fit inside the large one. Mass follows the amount of metal, which follows area.
> 2. **Two: $5$ and $-5$.** A negative times a negative is positive, so $(-5)^2 = 25$ as well.
>
> If you guessed 400 g or "only 5", those are the two habits this unit repairs.

---

### Conceptual Why + Worked Example

#### Move 1: Undo a square

**Concrete.** You have 9 identical square tiles and lay them out as one big square. Each side is 3 tiles long. Squaring goes from side to tile count ($3 \to 9$). The square root goes back ($9 \to 3$).

**On axes.** Plot $y = x^2$:

| $x$ | $-3$ | $-2$ | $-1$ | $0$ | $1$ | $2$ | $3$ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $y$ | $9$ | $4$ | $1$ | $0$ | $1$ | $4$ | $9$ |

The height $y = 9$ appears **twice**, at $x = -3$ and at $x = 3$. Squaring erases the sign, so algebra alone cannot recover it.

**General rule.** If $x^2 = c$ and $c$ is positive, then $x = +\sqrt{c}$ or $x = -\sqrt{c}$, written $x = \pm\sqrt{c}$. You then use the situation to decide which to keep.

**Worked Example A.** A square floor panel has area $2.25\ \text{m}^2$. How long is one side, $s$?

| Step | Work | Why |
| --- | --- | --- |
| 1. Write the fact | $s^2 = 2.25\ \text{m}^2$ | Area of a square is side × side. |
| 2. Take the root of both sides | $s = \pm 1.5\ \text{m}$ | Both signs square to 2.25. |
| 3. Choose the sign | $s = 1.5\ \text{m}$ | A side length cannot be negative. |
| 4. Check | $(1.5\ \text{m})^2 = 2.25\ \text{m}^2$ | Number and unit both match. |

Notice that the root acts on the unit too: $\sqrt{\text{m}^2} = \text{m}$. If you expect a length and get $\text{m}^2$, you forgot to take the root.

#### A trap: roots do not split over addition

It is tempting to write $\sqrt{a^2 + b^2} = a + b$. Test it with $a = 3$ and $b = 4$:

$$
\sqrt{3^2 + 4^2} = \sqrt{9 + 16} = \sqrt{25} = 5, \qquad \text{but} \qquad 3 + 4 = 7
$$

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 260" width="100%" style="max-width:480px" role="img">  
<title>A 7 by 7 square is larger than a 3 by 3 block plus a 4 by 4 block (svg_diagram)</title>  
<rect x="0" y="0" width="360" height="260" fill="`#ffffff`" />  
<text x="30" y="18" font-size="12" fill="`#111111`">Why 7 is too long a side (svg_diagram)</text>  
<rect x="30" y="30" width="196" height="196" fill="`#eeeeee`" stroke="`#111111`" />  
<rect x="30" y="30" width="84" height="84" fill="`#9ecae1`" />  
<rect x="114" y="114" width="112" height="112" fill="`#fdae6b`" />  
<path d="M58 30V226 M86 30V226 M114 30V226 M142 30V226 M170 30V226 M198 30V226 M30 58H226 M30 86H226 M30 114H226 M30 142H226 M30 170H226 M30 198H226" stroke="`#777777`" stroke-width="1" fill="none" />  
<rect x="30" y="30" width="196" height="196" fill="none" stroke="`#111111`" stroke-width="2" />  
<g font-size="13" font-weight="bold" fill="`#111111`" text-anchor="middle">  
<text x="72" y="77">9 tiles</text>  
<text x="170" y="175">16 tiles</text>  
<text x="170" y="77">12 empty</text>  
<text x="72" y="175">12 empty</text>  
<text x="128" y="247">side = 3 + 4 = 7</text>  
</g>  
<g font-size="12" fill="`#111111`">  
<text x="240" y="90">7 × 7 = 49</text>  
<text x="240" y="115">9 + 16 = 25</text>  
<text x="240" y="140">24 short</text>  
</g>  
</svg>

A side of 7 needs 49 tiles, and you only have 25. Those 25 tiles fill a $5 \times 5$ square exactly. So **add first, then take the root**.

#### Move 2: Scaling

**Concrete.** Keep the tile the same size and make the side longer.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 170" width="100%" style="max-width:480px" role="img">  
<title>Squares with side 1, 2 and 3 contain 1, 4 and 9 tiles (svg_diagram)</title>  
<rect x="0" y="0" width="360" height="170" fill="`#ffffff`" />  
<text x="12" y="18" font-size="12" fill="`#111111`">Longer side, many more tiles (svg_diagram)</text>  
<g fill="`#9ecae1`" stroke="`#111111`" stroke-width="1.5">  
<rect x="30" y="90" width="30" height="30" />  
<rect x="110" y="60" width="60" height="60" />  
<rect x="220" y="30" width="90" height="90" />  
<path d="M140 60V120 M110 90H170 M250 30V120 M280 30V120 M220 60H310 M220 90H310" fill="none" />  
</g>  
<g font-size="12" fill="`#111111`" text-anchor="middle">  
<text x="45" y="140">side 1: 1 tile</text>  
<text x="140" y="140">side 2: 4 tiles</text>  
<text x="265" y="140">side 3: 9 tiles</text>  
</g>  
</svg>

**In numbers**, with $k = 3$:

| $x$ | $1$ | $2$ | $3$ | $4$ |
| --- | --- | --- | --- | --- |
| $y = 3x$ | $3$ | $6$ | $9$ | $12$ |
| $y = 3x^2$ | $3$ | $12$ | $27$ | $48$ |

Going from $x = 2$ to $x = 4$, the first row doubles ($6 \to 12$) while the second becomes four times as large ($12 \to 48$).

**Why.** Multiply the input by any factor $f$:

- Proportional: $k(fx) = f \times (kx)$, so the output is multiplied by $f$.
- Square law: $k(fx)^2 = k \cdot fx \cdot fx = f^2 \times (kx^2)$, so the output is multiplied by $f^2$.

The factor appears once for each time $x$ appears in the multiplication. The constant $k$ does not affect the multiplier.

**Worked Example B.** A dense ball is dropped. When air resistance is small enough to ignore, near Earth's surface the height fallen $h$ after time $t$ is

$$
h = kt^2, \qquad k = 4.9\ \text{m/s}^2
$$

This is an experimental result that we use here as given. Find the height fallen in $1\ \text{s}$ and in $2\ \text{s}$, then find the time needed to fall $19.6\ \text{m}$.

| Step | Work | Why |
| --- | --- | --- |
| 1. At 1 s | $h = 4.9 \times 1^2 = 4.9\ \text{m}$ | Direct use of the rule. Units: $\text{m/s}^2 \times \text{s}^2 = \text{m}$. |
| 2. At 2 s | $h = 2^2 \times 4.9 = 19.6\ \text{m}$ | Time doubled, so height is multiplied by 4. |
| 3. Reverse: set up | $19.6\ \text{m} = (4.9\ \text{m/s}^2)\,t^2$ | Now $t$ is the unknown. |
| 4. Isolate the square | $t^2 = 4\ \text{s}^2$ | Divide both sides by $k$. |
| 5. Take the root | $t = \pm 2\ \text{s}$ | Two numbers square to 4. |
| 6. Choose | $t = 2\ \text{s}$ | We asked about time *after* release, and $-2\ \text{s}$ is before it. |

#### Move 3: Substitution

**Concrete.** A big crate and a small crate together have a mass of $17\ \text{kg}$. The big crate's mass is $2\ \text{kg}$ more than twice the small one's.

**Picture.** Let $S$ be the small mass and $B$ the big mass.

| Object | What it is made of |
| --- | --- |
| Small crate | $S$ |
| Big crate | $S + S + 2\ \text{kg}$ |
| Both together | $S + S + S + 2\ \text{kg} = 17\ \text{kg}$ |

So three small crates' worth is $15\ \text{kg}$, giving $S = 5\ \text{kg}$ and $B = 12\ \text{kg}$.

**In symbols**, the facts are $B = 2S + 2$ and $B + S = 17$ (all masses in kg). You did substitution in the picture: you replaced "big crate" with what it equals. This is allowed because **equal things can be swapped without changing the truth of an equation**. The payoff is that one unknown disappears.

```mermaid
flowchart TD
    A["Two equations, two unknowns"] --> B["In one equation, get one unknown by itself"]
    B --> C["Substitute it, in brackets, into the OTHER equation"]
    C --> D["Solve the one-unknown equation"]
    D --> E["Put that value back to find the second unknown"]
    E --> F{"Do both original equations hold?"}
    F -->|Yes| G["State answers with units"]
    F -->|No| H["Find the slip and redo from that step"]
```

**Worked Example C.** Three identical bolts and two identical brackets have a mass of $190\ \text{g}$. One bolt and one bracket have a mass of $80\ \text{g}$. Find each mass.

Let $a$ be the bolt mass and $b$ the bracket mass, both in grams.

| Step | Work | Why |
| --- | --- | --- |
| 1. Translate | $3a + 2b = 190$ and $a + b = 80$ | One equation per fact. |
| 2. Isolate | $a = 80 - b$ | The second equation is the easier one. |
| 3. Substitute | $3(80 - b) + 2b = 190$ | Brackets: all of $a$ is tripled. |
| 4. Expand | $240 - 3b + 2b = 190$ | 3 multiplies both terms. |
| 5. Solve | $240 - b = 190$, so $b = 50$ | Only one unknown remains. |
| 6. Back-substitute | $a = 80 - 50 = 30$ | Recovers the other unknown. |
| 7. Check | $3(30) + 2(50) = 190$ | The first equation holds. |

**Answer:** each bolt is $30\ \text{g}$ and each bracket is $50\ \text{g}$.

---

### Faded Example

Fill every blank on paper before opening a key. Support decreases from A to C.

> [!question] Faded A: all three moves together  
> A rectangular sheet is 4 times as long as it is wide. Its area is $36\ \text{m}^2$. Find its width $w$ and length $L$.
>
> 1. Length fact: $L = 4w$
> 2. Area fact: $L \times w = 36\ \text{m}^2$
> 3. Substitute: $(\_\_\_) \times w = 36\ \text{m}^2$
> 4. Isolate the square: $w^2 = \_\_\_$
> 5. Candidates: $w = \_\_\_$
> 6. Keep $w = \_\_\_$ because $\_\_\_$
> 7. Back-substitute: $L = \_\_\_$

> [!check]- Answer & Why  
> 3. $(4w) \times w$, because $4w$ equals $L$.  
> 4. $4w^2 = 36\ \text{m}^2$, so $w^2 = 9\ \text{m}^2$.  
> 5. $w = \pm 3\ \text{m}$.  
> 6. $w = 3\ \text{m}$, because a width cannot be negative.  
> 7. $L = 4 \times 3 = 12\ \text{m}$.
>
> Check: $12\ \text{m} \times 3\ \text{m} = 36\ \text{m}^2$. Substitution works even when the result contains a square.

> [!question] Faded B: a linear system  
> Two parcels of type A and one of type B have a mass of $23\ \text{kg}$. One A parcel is $1\ \text{kg}$ heavier than one B parcel.
>
> 1. Equations (in kg): $2A + B = 23$ and $\_\_\_$
> 2. Isolate: $A = \_\_\_$
> 3. Substitute and solve for $B$: $\_\_\_$
> 4. Find $A$ and check: $\_\_\_$

> [!check]- Answer & Why
>
> 1. $A - B = 1$. A is the heavier one, so A minus B is positive.
> 2. $A = B + 1$.
> 3. $2(B + 1) + B = 23$, so $3B + 2 = 23$ and $B = 7$. The brackets ensure the extra 1 kg is counted for both A parcels.
> 4. $A = 8$. Check: $2(8) + 7 = 23$. So A is $8\ \text{kg}$ and B is $7\ \text{kg}$.

> [!question] Faded C: scaling without finding $k$  
> A square plate with $0.50\ \text{m}$ sides has a mass of $3.0\ \text{kg}$. Find the mass of a plate of the same material and thickness with $1.5\ \text{m}$ sides. Name the input factor, the output factor, and the answer.

> [!check]- Answer & Why  
> Input factor: $1.5 \div 0.50 = 3$. Output factor: $3^2 = 9$, because width and height are both tripled. Mass: $9 \times 3.0 = 27\ \text{kg}$.
>
> You did not need $k$ because it is the same for both plates.

---

### Boundary Conditions & Failure Modes

#### Choosing the sign

The square root gives **candidates**. The situation picks among them.

| Situation | $x^2 = 16$ gives | Keep |
| --- | --- | --- |
| $x$ is a side length in m | $\pm 4$ | $+4$ only |
| $x$ is a coordinate known to be left of zero on an axis | $\pm 4$ | $-4$ only |
| $x$ is any coordinate where the curve $y = x^2$ has height 16 | $\pm 4$ | both |

"Always discard the negative" is therefore wrong. Also, if you reach $x^2 = -16$, no ordinary (real) number works. Recheck your equations, or conclude that the described situation cannot happen.

#### When the scaling rule breaks

- **A fixed extra amount.** A chain with a hook has total mass $M = 2\ \text{kg} + (3\ \text{kg/m})L$, where $L$ is the chain length. At $L = 1\ \text{m}$, $M = 5\ \text{kg}$. At $L = 2\ \text{m}$, $M = 8\ \text{kg}$, not 10 kg. The hook does not double, so $M$ is not proportional to $L$.
- **A "constant" that changes.** If the larger plate is also thicker, $k$ has changed and the factor $f^2$ alone is not enough.
- **Running a square law backwards.** To double the output of $y = kx^2$, multiply $x$ by $\sqrt{2} \approx 1.41$, not by 2.

#### When substitution stalls

| Symptom | Meaning | Fix |
| --- | --- | --- |
| You get $0 = 0$ after substituting into the *same* equation you rearranged | You reused one fact | Substitute into the other equation |
| You get $0 = 0$ using the other equation | Both equations state the same fact, so many pairs work | Find another independent fact |
| You get something false, such as $0 = 5$ | The facts contradict each other | Check the translation and the data |

For example, $x + y = 4$ and $2x + 2y = 8$ are one fact written twice. The equations $x + y = 4$ and $x + y = 9$ cannot both be true.

---

### Exit Check (Unassisted Problem & Transfer)

Close your notes and start with a blank page.

> [!question] Unassisted 1: two unknowns  
> Three identical red blocks and one blue block have a mass of $22\ \text{kg}$. One red block and two blue blocks have a mass of $19\ \text{kg}$. Find the mass of each colour.

> [!check]- Answer & Why  
> Equations (kg): $3r + b = 22$ and $r + 2b = 19$.
>
> From the first, $b = 22 - 3r$. Substitute into the second: $r + 2(22 - 3r) = 19$, so $44 - 5r = 19$, giving $r = 5$. Then $b = 22 - 15 = 7$.
>
> **Red is 5 kg and blue is 7 kg.** Check the second equation: $5 + 14 = 19$. Isolating $b$ was convenient because it had no number in front of it.

> [!question] Unassisted 2: square law  
> A stone falls $44.1\ \text{m}$ from rest. Use $h = kt^2$ with $k = 4.9\ \text{m/s}^2$ and ignore air resistance.  
> (a) How long does the fall take?  
> (b) Without using $k$ again, how far had it fallen after half that time?

> [!check]- Answer & Why  
> (a) $t^2 = 44.1 \div 4.9 = 9\ \text{s}^2$, so $t = \pm 3\ \text{s}$. Keep $3\ \text{s}$, since the landing happens after release.
>
> (b) The time factor is $\tfrac{1}{2}$, so the height factor is $\left(\tfrac{1}{2}\right)^2 = \tfrac{1}{4}$. The height is $44.1 \div 4 \approx 11.0\ \text{m}$. Half the time covers only a quarter of the height.

> [!question] Transfer 1: a new combination  
> A square hatch and a square solar panel have a combined area of $40\ \text{m}^2$. The panel's side is 3 times the hatch's side.  
> (a) Find both side lengths.  
> (b) A student writes "hatch side + panel side $= \sqrt{40}\ \text{m}$". Explain the error.

> [!check]- Answer & Why  
> (a) Let the hatch side be $s$, so the panel side is $3s$. Then $s^2 + (3s)^2 = 40$. Since $(3s)^2 = 9s^2$, this is $10s^2 = 40$, so $s^2 = 4$. Keep $s = 2\ \text{m}$. The panel side is $6\ \text{m}$. Check: $4 + 36 = 40\ \text{m}^2$.
>
> (b) The student has turned the root of a sum of squares into a sum of sides. Areas add here, but side lengths do not combine into the side of the total area. The student's version gives $4s = \sqrt{40}$ and $s \approx 1.58\ \text{m}$, for a total area of only about $25\ \text{m}^2$.

> [!question] Transfer 2: which sign?  
> On x–y axes, find every point on the curve $y = 2x^2$ that has height $y = 18$.

> [!check]- Answer & Why  
> $2x^2 = 18$, so $x^2 = 9$ and $x = \pm 3$. **Both** points count: $(-3, 18)$ and $(3, 18)$. Nothing in the question excludes negative coordinates, unlike a length.

**Pass standard:** all four correct unaided, with a reason for every sign choice. If you miss one, redo the matching Faded Example and retry tomorrow on a blank page.

---

### Retention Anchors

**Decision triggers**

- Unknown is squared → isolate the square → write $\pm$ → ask what the situation allows.
- "Input multiplied by $f$" → for $kx$ use $f$; for $kx^2$ use $f^2$.
- Two unknowns → find two independent facts → isolate one → substitute into the **other**.

**Invariants**

- Doing the same valid operation to both sides must respect every possible sign.
- In one scaling comparison, $k$ must stay the same.
- A solution must satisfy **both** original equations.
- Units must match, just as in ch00.it01: $\sqrt{\text{m}^2} = \text{m}$.

**Error traps**

| Trap | Quick counter-test |
| --- | --- |
| "Double the input, double the output" | Double a square's side and count 4 copies. |
| $\sqrt{a^2 + b^2} = a + b$ | 3 and 4 give 5, not 7. |
| $x^2 = 25$ means only $x = 5$ | $(-5)^2$ is also 25. |
| Dropping brackets in substitution | $3(80 - b)$ is $240 - 3b$. |

## Rate of Change as Slope

## Rate of Change as Slope

**Refreshers**

- **Units (ch00.it01):** every quantity is a number × a unit, and both sides of an equation must have matching dimensions.
- **Graphs:** the point $(2, 60)$ means "go 2 along the horizontal axis, then 60 up the vertical axis".

### Advance Organizer

Mechanics keeps asking **"how fast is this changing?"** This unit builds one tool that answers it for any quantity: water in a tank, the reading on a car's trip-meter, the mass of a leaking bag.

It also matters for conservation laws later. A **conserved** quantity is one whose total stays the same, so its rate of change is zero at every moment.

| Question | Tool in this unit |
| --- | --- |
| How fast did it change over a stretch of time? | average rate |
| How fast is it changing right now? | instantaneous rate |
| Is it going up or down? | the sign of the slope |

> [!question] Entry Prediction  
> Write down both answers before reading on.
>
> 1. Tank A holds 200 L, with the tap shut and no leak. Tank B holds 15 L, with a hose running into it. Which tank's amount of water is changing faster?
> 2. A bus's trip-meter goes from 0 km to 6 km in 15 minutes. Must it have been climbing by 0.4 km per minute at minute 7?

> [!check]- Answer & Why
>
> 1. **Tank B.** Its contents are changing. Tank A holds more water, but that amount is not changing at all. *How much there is* and *how fast it changes* are different questions.
> 2. **No.** The value $6 \div 15 = 0.4$ km per minute summarises the whole 15 minutes. At minute 7 the bus might have been stopped, or moving much faster.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: A concrete tank

In this unit, a tank's **level** means the amount of water in it, in litres (L).

A tank starts with 20 L. A tap fills it for 2 minutes, everything is shut for 3 minutes, and then a drain is open for 4 minutes. We assume the flow is steady within each stage.

| Moment | A | B | C | D |
| --- | --- | --- | --- | --- |
| Time $t$ (min) | 0 | 2 | 5 | 9 |
| Level (L) | 20 | 60 | 60 | 20 |

#### Step 2: The same story as a picture

**Figure 1 (svg_diagram): tank level against time**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 300" width="100%" role="img">  
<title>Tank level against time (svg_diagram)</title>  
<g stroke="currentColor" stroke-opacity="0.2"><path d="M60 200H500M60 150H500M60 100H500M60 50H500M156 250V40M300 250V40M492 250V40" /></g>  
<path d="M60 30V250H505" fill="none" stroke="currentColor" stroke-width="1.5" />  
<polyline points="60,200 156,100 300,100 492,200" fill="none" stroke="`#2563eb`" stroke-width="3" />  
<g fill="`#2563eb`"><circle cx="60" cy="200" r="4" /><circle cx="156" cy="100" r="4" /><circle cx="300" cy="100" r="4" /><circle cx="492" cy="200" r="4" /></g>  
<g fill="currentColor" font-size="13" font-family="sans-serif">  
<text x="68" y="217">A</text><text x="150" y="90">B</text><text x="298" y="90">C</text><text x="494" y="190">D</text>  
<text x="56" y="268">0</text><text x="152" y="268">2</text><text x="296" y="268">5</text><text x="488" y="268">9</text>  
<text x="36" y="254">0</text><text x="32" y="204">20</text><text x="32" y="154">40</text><text x="32" y="104">60</text><text x="32" y="54">80</text>  
<text x="245" y="290">time (min)</text><text x="66" y="30">level (L)</text>  
</g>  
</svg>

#### Step 3: Worked example, rate over a stretch

The symbol $\Delta$ (Greek "delta") means **"change in"**, always worked out as **later value − earlier value**.

**Find the rate from A to B.**

1. Change in level: $\Delta \text{level} = 60 - 20 = +40$ L. *Why: a rate describes change, so the starting 20 L must be subtracted off.*
2. Change in time: $\Delta t = 2 - 0 = 2$ min. *Why: 40 L in 2 minutes is very different from 40 L in 2 hours.*
3. Divide: $40 \text{ L} \div 2 \text{ min} = +20$ L/min. *Why: dividing gives the change for each single minute.*

**Find the rate from C to D.**

$$
\frac{20 - 60}{9 - 5} = \frac{-40 \text{ L}}{4 \text{ min}} = -10 \text{ L/min}
$$

The minus sign comes out of "later − earlier". It says the level is **falling**.

**Find the rate from B to C:** $(60 - 60) \div 3 = 0$ L/min. The level is high, but it is not changing.

#### Step 4: The abstract rule

$$
\text{average rate} = \frac{\Delta \text{quantity}}{\Delta t}
$$

On a graph, $\Delta \text{quantity}$ is the **rise** and $\Delta t$ is the **run**. Rise ÷ run is called the **slope** of the straight line joining the two points. So an average rate *is* a slope.

| Line goes (left to right) | Sign of slope | Tank meaning |
| --- | --- | --- |
| uphill | positive | filling |
| flat | zero | level unchanged |
| downhill | negative | draining |

A steeper line on the *same axes* means a faster change. Stretching an axis can change how steep a line looks, so always calculate from the numbers and units.

> [!question] Faded Example  
> A second tank holds 50 L at $t = 3$ min and 38 L at $t = 7$ min. Fill in the blanks.
>
> 1. $\Delta \text{level} = \_\_\_ - \_\_\_ = \_\_\_$ L
> 2. $\Delta t = \_\_\_$ min
> 3. Average rate $= \_\_\_$, which means the tank is, overall, $\_\_\_$.

> [!check]- Answer & Why
>
> 1. $38 - 50 = -12$ L (later − earlier).
> 2. $7 - 3 = 4$ min. The time is a change too, not the clock reading 7.
> 3. $-12 \div 4 = -3$ L/min, so the tank is draining overall. It lost 3 L per minute *on average*. Two readings cannot tell you what happened in between.

---

#### Step 5: What about one single instant?

Now water flows in faster and faster. In this example the level follows $\text{level} = 5t^2$, with level in litres and $t$ in minutes (the 5 carries the unit L/min²).

**How fast is the tank filling at exactly $t = 2$ min?**

At one instant, $\Delta t = 0$ and $\Delta \text{level} = 0$, and $0 \div 0$ has no value. So we use short stretches next to $t = 2$ and make them **shorter and shorter**.

| Stretch after 2 min | Average rate (L/min) | Stretch before 2 min | Average rate (L/min) |
| --- | --- | --- | --- |
| 2 to 3 | 25 | 1 to 2 | 15 |
| 2 to 2.5 | 22.5 | (not needed) |  |
| 2 to 2.1 | 20.5 | 1.9 to 2 | 19.5 |
| 2 to 2.01 | 20.05 | 1.99 to 2 | 19.95 |

A sample row: from 2 to 2.1 min, the level goes from $20$ to $5 \times 2.1^2 = 22.05$ L, so the rate is $2.05 \div 0.1 = 20.5$ L/min.

Both sides close in on **20 L/min**. That shared value is the **instantaneous rate** at $t = 2$.

#### Step 6: The picture of zooming in

If you magnify a smooth curve around one point, it looks more and more like a straight line. That line is the **tangent line** at the point. Its slope is the instantaneous rate.

**Figure 2 (svg_diagram): curve, one-minute joining line (dashed) and tangent line at 2 min**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 300" width="100%" role="img">  
<title>Tangent line and joining line on a filling curve (svg_diagram)</title>  
<g stroke="currentColor" stroke-opacity="0.2"><path d="M60 164H500M60 68H500M200 260V20M340 260V20M480 260V20" /></g>  
<path d="M60 15V260H505" fill="none" stroke="currentColor" stroke-width="1.5" />  
<path d="M60 260Q270 260 480 44" fill="none" stroke="`#2563eb`" stroke-width="3" />  
<line x1="200" y1="260" x2="480" y2="68" stroke="`#dc2626`" stroke-width="2" />  
<line x1="340" y1="164" x2="480" y2="44" stroke="currentColor" stroke-width="1.5" stroke-dasharray="6 5" />  
<circle cx="340" cy="164" r="5" fill="`#2563eb`" />  
<g fill="currentColor" font-size="13" font-family="sans-serif">  
<text x="56" y="277">0</text><text x="196" y="277">1</text><text x="336" y="277">2</text><text x="476" y="277">3</text>  
<text x="36" y="264">0</text><text x="32" y="168">20</text><text x="32" y="72">40</text>  
<text x="240" y="295">time (min)</text><text x="66" y="22">level (L)</text>  
<text x="415" y="135">tangent</text><text x="365" y="90">2 to 3 min</text>  
</g>  
</svg>

**Worked example: reading a tangent line**

1. Pick two points **on the tangent line**, far apart: $(1, 0)$ and $(3, 40)$. *Why the line: its slope is what we want. Why far apart: a small reading error then matters less.*
2. Calculate the slope: $(40 - 0) \div (3 - 1) = +20$ L/min. *Why this matches the table: the tangent is what the shrinking joining lines settle towards.*

On a hand-drawn graph, a tangent gives an **estimate**, because you judge by eye how the line should lie.

> [!question] Faded Example  
> For the same tank, find the rate at $t = 1$ min, where the level is 5 L.
>
| Stretch | Average rate (L/min) |
| --- | --- |
| 1 to 2 | 15 |
| 1 to 1.1 | 10.5 |
| 1 to 1.01 | ___ |
| 0.99 to 1 | ___ |
>
> Instantaneous rate at 1 min ≈ ___. The tangent there passes through $(3, \_\_\_)$.

> [!check]- Answer & Why
>
> - 1 to 1.01: $(5.1005 - 5) \div 0.01 = 10.05$
> - 0.99 to 1: $(5 - 4.9005) \div 0.01 = 9.95$
> - Both sides close in on **10 L/min**.
> - The tangent starts at $(1, 5)$ and rises 10 L per minute for 2 minutes, so it passes through $(3, 25)$.
>
> The level at 1 min is 5 L, while the rate is 10 L/min. They are different quantities with different units.

---

### First-Principles Mechanism & Misconceptions

#### Why the method works

A rate compares two changes, so it needs two different moments. An instantaneous rate is the value those comparisons **approach** as the two moments squeeze together. It works for a smooth graph because, up close, the curve is nearly straight, so every tiny stretch gives nearly the same slope.

```mermaid
flowchart TD
    Q["How fast is a quantity changing?"] --> W{"Over a stretch, or at one instant?"}
    W -->|"Stretch"| A["Average rate: change in quantity ÷ change in time"]
    W -->|"Instant"| Z{"Zoomed in, is it one straight line through the point?"}
    Z -->|"Yes"| T["Instantaneous rate: slope of the tangent line"]
    Z -->|"No: corner or jump"| N["No single instantaneous rate"]
    A --> S["Sign: positive is net rise, negative is net fall, zero is no net change"]
    T --> S2["Sign: positive is rising, negative is falling, zero is momentarily level"]
```

#### Misconception 1: "A large value means a large rate"

> [!question] Predict  
> A full 1000 L tank sits undisturbed all night. What is its rate of change at midnight?

> [!check]- Answer & Why  
> **Refute:** the rate is **0 L/min**, despite the large value. Every stretch of time around midnight has $\Delta \text{level} = 0$.
>
> **Repair:** the *value* is the height of the graph. The *rate* is the slope of the graph. Ask "is it changing?", not "is there a lot?"

#### Misconception 2: "The average rate holds at every instant"

A car's trip-meter (distance counter) gives this simplified record, with a steady climb while moving and a stop at a red light.

| Time (min) | 0 | 4 | 6 | 10 |
| --- | --- | --- | --- | --- |
| Trip-meter (km) | 0 | 2.4 | 2.4 | 4.8 |

> [!question] Predict  
> Find the average rate over all 10 minutes. Then find the rate at minute 5.

> [!check]- Answer & Why  
> The average is $4.8 \div 10 = 0.48$ km/min. At minute 5 the rate is $0$ km/min, because the car is stopped.
>
> **Refute:** in this record the meter climbs at 0.6 km/min while moving and 0 while stopped. It *never* climbs at 0.48 km/min.
>
> **Repair:** an average is the single steady rate that *would* give the same total change in the same total time. It uses only the end readings and hides everything between them.

#### Boundary: where the model breaks

At point **B** in Figure 1, stretches just before give $+20$ L/min and stretches just after give $0$ L/min. Zooming in never removes the bend. The two sides disagree, so **there is no single instantaneous rate at a sharp corner**. You can still state the rate just before and just after.

A **jump** is worse. Suppose the graph is modelled as leaping by 30 L in no time when a bucket is dumped in. A 0.1 min stretch containing the jump gives 300 L/min, and a 0.01 min stretch gives 3000 L/min. The values never settle.

Real pouring takes some time. Corners and jumps are features of a simplified model, and a finer record might show a smooth but very quick change.

---

### Contrasting Cases

| Case | Value | Rate | What it shows |
| --- | --- | --- | --- |
| Full tank, tap shut | high (200 L) | 0 L/min | large value, no change |
| Nearly empty tank, hose on | low (15 L) | +12 L/min | small value, fast change |
| Tank P filling | any | +4 L/min | the **larger filling rate** |
| Tank Q draining | any | −6 L/min | the **faster change** |
| Tank in Figure 1, A to D | 20 L at both ends | average 0 L/min | zero average, yet not constant |
| **Non-example:** point B | 60 L | no single value | a corner has no one tangent line |

Two phrases need care. **"Largest filling rate"** means the most positive value, and $+4$ is greater than $-6$. **"Fastest change"** compares sizes and ignores the sign, and 6 is greater than 4.

---

### Exit Check (Unassisted Production)

Answer all four without looking back.

> [!question] 1. Mechanism recall  
> Why can't you find an instantaneous rate by setting $\Delta t = 0$? What do you do instead, and when does that fail?

> [!check]- Answer & Why  
> With $\Delta t = 0$, the quantity has had no time to change, giving $0 \div 0$, which has no value. Instead, find average rates over shorter and shorter stretches on both sides, and take the value they approach. On a graph, this is the slope of the tangent line.
>
> It fails at a corner, where the two sides approach different values, and at a jump, where the ratios grow without settling.

**Figure 3 (svg_diagram): a tank over 10 minutes, with tangent lines at P and R**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 310" width="100%" role="img">  
<title>Tank level curve with moments P, Q, R and S (svg_diagram)</title>  
<g stroke="currentColor" stroke-opacity="0.18"><path d="M60 246H500M60 222H500M60 198H500M60 174H500M60 150H500M60 126H500M60 102H500M60 78H500M60 54H500M60 30H500M104 270V30M148 270V30M192 270V30M236 270V30M280 270V30M324 270V30M368 270V30M412 270V30M456 270V30M500 270V30" /></g>  
<path d="M60 20V270H505" fill="none" stroke="currentColor" stroke-width="1.5" />  
<path d="M60 246C118.67 246 177.33 54 236 54C294.67 54 353.33 150 412 150L500 150" fill="none" stroke="`#2563eb`" stroke-width="3" />  
<g stroke="`#dc2626`" stroke-width="2"><line x1="104" y1="222" x2="192" y2="78" /><line x1="236" y1="30" x2="412" y2="174" /></g>  
<g fill="`#2563eb`"><circle cx="148" cy="150" r="5" /><circle cx="236" cy="54" r="5" /><circle cx="324" cy="102" r="5" /><circle cx="456" cy="150" r="5" /></g>  
<g fill="currentColor" font-size="13" font-family="sans-serif">  
<text x="155" y="162">P</text><text x="232" y="72">Q</text><text x="327" y="94">R</text><text x="452" y="140">S</text>  
<text x="56" y="287">0</text><text x="144" y="287">2</text><text x="232" y="287">4</text><text x="320" y="287">6</text><text x="408" y="287">8</text><text x="493" y="287">10</text>  
<text x="36" y="274">0</text><text x="32" y="226">20</text><text x="32" y="178">40</text><text x="32" y="130">60</text><text x="32" y="82">80</text><text x="25" y="34">100</text>  
<text x="245" y="305">time (min)</text><text x="66" y="18">level (L)</text>  
</g>  
</svg>

> [!question] 2. Discrimination  
> Use Figure 3.
>
> 1. At which of P, Q, R, S is the filling rate positive, negative or zero?
> 2. Estimate the rates at P and at R.
> 3. A classmate says, "The filling rate is largest at Q, because the tank is fullest there." Correct this.

> [!check]- Answer & Why
>
> 1. P is **positive** (uphill). R is **negative** (downhill). Q and S are **zero** (the tangent is flat).
> 2. At P, the tangent passes through $(1, 20)$ and $(3, 80)$: $60 \div 2 = +30$ L/min. At R, it passes through $(4, 100)$ and $(8, 40)$: $-60 \div 4 = -15$ L/min.
> 3. Q has the highest *level* (90 L), but its *rate* is 0. The largest filling rate among these moments is at **P**, where the curve is steepest uphill.
>
> The tangent at P crosses the curve. That is allowed: a tangent is defined by matching the curve's direction up close, not by staying on one side of it. Q is a smooth peak rather than a corner, so it does have a rate.

> [!question] 3. Novel transfer  
> Sand leaks from a bag. There is no graph, only readings. Assume the change is smooth.
>
| Time (s) | 8 | 9 | 10 | 11 |
| --- | --- | --- | --- | --- |
| Mass of bag and sand (g) | 540 | 521 | 500 | 477 |
>
> Estimate the rate of change of mass at 10 s. Explain your choice of readings and what the sign means.

> [!check]- Answer & Why  
> Use the shortest stretches on each side of 10 s:
>
> - 9 to 10 s: $(500 - 521) \div 1 = -21$ g/s
> - 10 to 11 s: $(477 - 500) \div 1 = -23$ g/s
>
> A good estimate is **about −22 g/s**, which also equals the average from 9 to 11 s: $(477 - 521) \div 2 = -22$ g/s. The negative sign means the mass is decreasing.
>
> The 8 to 10 s average ($-20$ g/s) reaches farther from the moment you care about. The mass itself, 500 g, is not the rate.

> [!question] 4. Spiral link: dimension check  
> A student writes: "Filling rate $= \Delta t \div \Delta \text{level} = 0.05$." Separately, another writes: "The filling rate is 30 L." Use units to diagnose both.

> [!check]- Answer & Why
>
> - The first ratio has units of **min/L**. It gives the minutes needed per litre, not the litres gained per minute. A filling rate must be $\Delta \text{level} \div \Delta t$, and the bare number 0.05 also needs its unit.
> - "30 L" is an **amount**, not a rate. A rate needs amount ÷ time, such as 30 L/min.
>
> The unit check from ch00.it01 catches both errors. It cannot catch a wrong sign or wrong readings, so check those separately.

---

### Retention Anchors

**Primitives**

- $\Delta$ = later − earlier.
- Average rate = $\Delta \text{quantity} \div \Delta t$ = slope of the line joining two points.
- Instantaneous rate = slope of the tangent line, approached by shrinking the stretch.
- Rate units = quantity units ÷ time units.

**Causal edges**

- Quantity increasing → positive slope.
- Quantity decreasing → negative slope.
- Smooth curve → nearly straight up close → one instantaneous rate.
- Corner → two sides disagree → no single rate.
- Jump → ratios never settle → no single rate.

**Refuted misconceptions**

- ✗ "A large value means a large rate." → Height is the value and slope is the rate.
- ✗ "The average rate holds at every instant." → The average hides stops, speed-ups and reversals.

## Accumulation as Signed Area

## Accumulation as Signed Area

### Advance Organizer

**Refresher (ch00.it03):** the slope of a volume–time graph is the rate at which the volume changes, and the slope's sign says whether the volume is rising or falling.

This unit runs that idea **backwards**: you are given the rate and must recover how much the volume changed. Later mechanics repeatedly asks the same question: given how fast something is changing, how much has it changed altogether?

Terms used throughout:

| Term | Meaning |
| --- | --- |
| Volume $V$ | Amount of water in the tank, in litres (L). 1 L fills a cube 10 cm on each side. |
| Flow rate $r$ | Litres gained or lost per minute (L/min). |
| Sign convention | $r > 0$ means water enters the tank. $r < 0$ means water leaves it. |
| Change $\Delta V$ | Final volume minus starting volume. |
| Flow-rate graph | $r$ on the vertical axis, time $t$ on the horizontal axis. |

```mermaid
flowchart LR
    V["Volume-time graph (L)"] -->|"take the slope"| R["Flow-rate graph (L/min)"]
    R -->|"take the signed area"| D["Change in volume (L)"]
    S["Starting volume (L), supplied separately"] --> E["Final volume (L)"]
    D --> E
```

> [!question] Entry Prediction  
> A tank starts with **50 L**. A tap adds 6 L/min for 4 minutes. Everything is then shut for 2 minutes. Finally a drain removes 3 L/min for 4 minutes.
>
> How much water is in the tank at the end: **86 L, 62 L, 36 L or 12 L**? Commit to one, and write one sentence saying why.

> [!check]- Answer & Why  
> **62 L.** The tap adds $6 \times 4 = 24$ L, the pause adds nothing, and the drain removes $3 \times 4 = 12$ L. So $50 + 24 - 12 = 62$ L.
>
> - **86 L** counts the drained water as added.
> - **36 L** counts the drained water as added and also forgets the starting water.
> - **12 L** is the correct *change*, reported as if it were the final amount.

### Intuition to Formalism (Concreteness Fading)

#### Stage 1: Concrete

A tap runs at 6 L/min for 4 minutes. Each minute delivers 6 L, so four minutes deliver $6 + 6 + 6 + 6 = 24$ L.

The units confirm it:

$$
\frac{\text{L}}{\text{min}} \times \text{min} = \text{L}
$$

#### Stage 2: Representational

On the flow-rate graph, the 6 L/min is a **height** and the 4 minutes is a **width**. Height × width is the area of a rectangle, so the 24 L appears as an area. Its unit comes from the axes (L/min × min), not from square centimetres of screen.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 500 250" width="100%" style="max-width:500px" role="img" aria-label="(svg_diagram) Flow rate against time with signed areas">  
<title>(svg_diagram) Flow rate against time with signed areas</title>  
<rect x="0" y="0" width="500" height="250" fill="`#ffffff`" />  
<rect x="60" y="60" width="160" height="90" fill="`#9ecbff`" stroke="`#1f5fa8`" />  
<rect x="300" y="150" width="160" height="45" fill="`#ffc09f`" stroke="`#a8481f`" />  
<line x1="60" y1="35" x2="60" y2="215" stroke="#222" />  
<line x1="60" y1="150" x2="480" y2="150" stroke="#222" stroke-width="2" />  
<line x1="220" y1="150" x2="300" y2="150" stroke="`#1f5fa8`" stroke-width="5" />  
<g font-family="sans-serif" font-size="13" fill="#111">  
<text x="10" y="22">(svg_diagram) flow rate r (L/min)</text>  
<text x="38" y="65">+6</text>  
<text x="45" y="155">0</text>  
<text x="38" y="200">−3</text>  
<text x="140" y="110" text-anchor="middle">+24 L</text>  
<text x="260" y="140" text-anchor="middle">0 L</text>  
<text x="380" y="177" text-anchor="middle">−12 L</text>  
<text x="220" y="167" text-anchor="middle">4</text>  
<text x="300" y="142" text-anchor="middle">6</text>  
<text x="460" y="142" text-anchor="middle">10</text>  
<text x="480" y="170" text-anchor="end">t (min)</text>  
</g>  
</svg>

Area **above** the $r = 0$ line counts as positive. Area **below** it counts as negative. This is **signed area**.

#### Worked Example 1: rectangles with signs

**Problem:** the tank above starts at 50 L. Find the volume at $t = 10$ min.

| Step | Action | Why |
| --- | --- | --- |
| 1 | Split the time into 0–4, 4–6 and 6–10 min. | The rate is constant within each piece, so each piece is a rectangle. |
| 2 | 0–4 min: $(+6)(4) = +24$ L | Water enters, so the height is positive. |
| 3 | 4–6 min: $(0)(2) = 0$ L | Time passes but no water moves. |
| 4 | 6–10 min: $(-3)(4) = -12$ L | Water leaves, so the height is negative. The width (elapsed time) stays positive. |
| 5 | $\Delta V = 24 + 0 - 12 = +12$ L | The total change is all the gains and losses combined. |
| 6 | $V_{\text{end}} = 50 + 12 = 62$ L | The graph supplies only the change. The 50 L comes from the problem statement. |

#### When the rate keeps changing: thin strips

Now the tap is closed gradually: $r$ falls steadily from 6 L/min to 0 over 4 minutes. No single rate applies, so height × width cannot be used on the whole interval.

Cut the time into **thin strips**. Within one strip, pretend the rate stays at its value at the strip's start, find that rectangle's area, and add all the rectangles.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 400 220" width="100%" style="max-width:400px" role="img" aria-label="(svg_diagram) Four strips over a falling flow rate">  
<title>(svg_diagram) Four strips over a falling flow rate</title>  
<rect x="0" y="0" width="400" height="220" fill="`#ffffff`" />  
<g fill="`#9ecbff`" stroke="`#1f5fa8`">  
<rect x="60" y="50" width="60" height="120" />  
<rect x="120" y="80" width="60" height="90" />  
<rect x="180" y="110" width="60" height="60" />  
<rect x="240" y="140" width="60" height="30" />  
</g>  
<line x1="60" y1="35" x2="60" y2="170" stroke="#222" />  
<line x1="60" y1="170" x2="340" y2="170" stroke="#222" />  
<line x1="60" y1="50" x2="300" y2="170" stroke="`#c0392b`" stroke-width="3" />  
<g font-family="sans-serif" font-size="13" fill="#111">  
<text x="10" y="22">(svg_diagram) r (L/min): red line is the true rate</text>  
<text x="42" y="55">6</text>  
<text x="42" y="175">0</text>  
<text x="90" y="188" text-anchor="middle">0–1</text>  
<text x="150" y="188" text-anchor="middle">1–2</text>  
<text x="210" y="188" text-anchor="middle">2–3</text>  
<text x="270" y="188" text-anchor="middle">3–4</text>  
<text x="340" y="207" text-anchor="end">t (min)</text>  
</g>  
</svg>

With 1-minute strips, the estimate is $6(1) + 4.5(1) + 3(1) + 1.5(1) = 15$ L. This is too big: every rectangle pokes above the red line. Using each strip's **end** rate gives rectangles that are too small.

| Strip width | Using start rates (too big) | Using end rates (too small) | Gap |
| --- | --- | --- | --- |
| 1 min | 15 L | 9 L | 6 L |
| 0.5 min | 13.5 L | 10.5 L | 3 L |
| 0.1 min | 12.3 L | 11.7 L | 0.6 L |

The true change is trapped between the two estimates, and both close in on **12 L**.

**Triangle shortcut:** the region under the red line is a triangle. A second copy of it, turned half a turn, completes a rectangle 4 wide and 6 high. One triangle is therefore half that rectangle:

$$
\Delta V = \tfrac{1}{2} \times \text{base} \times \text{height} = \tfrac{1}{2}(4)(6) = 12 \text{ L}
$$

#### Stage 3: Abstract invariant

$$
\Delta V = \text{signed area between the flow-rate graph and the line } r = 0
$$

$$
V_{\text{end}} = V_{\text{start}} + \Delta V
$$

- Straight graph pieces: add rectangle and triangle areas, each with its sign.
- Curved graph: add thin strips. The sum is approximate and improves as the strips narrow.

#### Faded Example

A tank starts at **40 L**. Its flow rate is:

- 0–3 min: constant $+4$ L/min
- 3–7 min: falls steadily from $+4$ to $-4$ L/min
- 7–9 min: constant $-4$ L/min

**Given:** the first piece is a rectangle, $(+4)(3) = +12$ L.

> [!question] Complete the trace
>
> 1. At what time does $r$ cross zero?
> 2. What are the two signed triangle areas between 3 and 7 min?
> 3. What is the area from 7 to 9 min?
> 4. What is the volume at 9 min?
> 5. At what time was the tank fullest?

> [!check]- Answer & Why
>
> 1. The rate drops 8 L/min over 4 min, which is 2 L/min each minute. Starting at $+4$, it reaches zero after 2 min, at **$t = 5$ min**.
> 2. 3–5 min: $+\tfrac{1}{2}(2)(4) = +4$ L. 5–7 min: $-\tfrac{1}{2}(2)(4) = -4$ L. Split at the crossing because the sign changes there.
> 3. $(-4)(2) = -8$ L.
> 4. $\Delta V = 12 + 4 - 4 - 8 = +4$ L, so $V = 40 + 4 = 44$ L.
> 5. At **$t = 5$ min**, holding $40 + 12 + 4 = 56$ L. The volume rises while $r > 0$, even when $r$ is shrinking, and falls only once $r < 0$.

### First-Principles Mechanism & Misconceptions

#### Why area gives the change

1. A flow rate states how many litres move **per minute**.
2. Multiplying by the number of minutes gives the litres moved.
3. A changing rate hardly changes within a very short strip, so treating it as constant there causes only a small error.
4. Adding the strips combines every small gain and loss. A negative height times a positive width gives a negative contribution.

#### Slope and area are reverse operations

Track the volume in Worked Example 1:

| $t$ (min) | 0 | 4 | 6 | 10 |
| --- | --- | --- | --- | --- |
| $V$ (L), found using area | 50 | 74 | 74 | 62 |

Now take slopes of these volume values:

| Interval | Slope of $V$ | Original $r$ |
| --- | --- | --- |
| 0–4 min | $(74-50)/4 = +6$ L/min | $+6$ |
| 4–6 min | $(74-74)/2 = 0$ L/min | $0$ |
| 6–10 min | $(62-74)/4 = -3$ L/min | $-3$ |

Area takes you from rate to change, and slope takes you from volume back to rate. The round trip has one gap: slope uses only **differences** in volume, so it discards the starting level. Area cannot restore information that the rate graph never held.

#### Misconception 1: "Area is always positive"

> [!question] Predict  
> A tank holds 20 L and drains at 5 L/min for 3 min. A student says: "The area is $5 \times 3 = 15$, so the tank now holds 35 L." What does the tank actually hold?

> [!check]- Answer & Why  
> **Refute:** a draining tank cannot gain water. It holds 5 L.
>
> **Repair:** the flow rate is $-5$ L/min, so the signed area is $(-5)(3) = -15$ L and $V = 20 - 15 = 5$ L. A shape's size is positive, but a graph area used for change carries the sign of the rate.

#### Misconception 2: "The area is the final value"

> [!question] Predict  
> Tanks P and Q have **identical** flow-rate graphs with a signed area of $+12$ L. P starts at 10 L and Q starts at 80 L. Do they finish with the same volume?

> [!check]- Answer & Why  
> **Refute:** P finishes at 22 L and Q at 92 L. One graph, two different final volumes, so the graph alone cannot determine the final volume.
>
> **Repair:** the area is what **happened to** the tank (+12 L). Add it to what the tank **already had**. The area equals the final volume only in the special case of an empty start.

#### Boundary conditions

| Situation | What to do |
| --- | --- |
| Starting volume unknown | Report only $\Delta V$. The final volume cannot be found. |
| Tap and drain open together | Add the signed rates first. $+6$ and $-2$ give a net $+4$ L/min. |
| Unrecorded leak | The area misses it. The graph must include every flow. |
| Tank overflows or runs dry | The graph stops describing the water in the tank from that moment. Split the problem there. |
| Rate in L/min, time in seconds | Convert to matching units before multiplying. |
| Vertical axis does not start at zero | Measure height from $r = 0$, not from the bottom of the plot. |

### Contrasting Cases

Each tank starts at 30 L and is observed for 4 minutes.

| Case | Flow rate | Signed area | Final volume | What it shows |
| --- | --- | --- | --- | --- |
| A | Constant $+3$ | $+12$ L | 42 L | Steady filling |
| B | Falls steadily $+6 \to 0$ | $+12$ L | 42 L | A **falling** rate graph can still mean a **rising** volume |
| C | Falls steadily $+3 \to -3$ | $+3 - 3 = 0$ L | 30 L | Zero net change does not mean nothing happened |
| D | Constant $-3$ | $-12$ L | 18 L | Same shape size as A, opposite effect |

A and B reach the same final volume by different histories: the total area does not tell you the shape of the journey.

**Non-example:** a graph of **volume** (not flow rate) stays at 30 L for 4 minutes. The area under it is $30 \times 4 = 120$ L·min. That unit is not litres, so it is not a change in volume. The actual change is zero. The area rule applies when the vertical axis is a **rate of the quantity you want**.

### Exit Check (Unassisted Production)

Work without looking back.

> [!question] 1. Mechanism recall  
> A flow rate falls along a curve. At $t = 0, 1, 2$ min it reads 8, 5 and 3 L/min.  
> (a) Estimate the change from 0 to 3 min using 1-minute strips and start rates.  
> (b) Explain why each product is measured in litres.  
> (c) Is your estimate too big or too small, and how would you improve it?

> [!check]- Answer & Why  
> (a) $8(1) + 5(1) + 3(1) = 16$ L.  
> (b) L/min × min = L: each product is the water moved during that strip.  
> (c) **Too big.** The rate is falling, so each strip's start rate is the highest rate within it. Narrower strips follow the curve more closely and shrink the error.

> [!question] 2. Discrimination  
> A tank starts at 15 L. Its flow rate falls steadily from $+8$ to $+2$ L/min over 4 min. Is the volume rising or falling, and what is the final volume?

> [!check]- Answer & Why  
> **Rising throughout**, because $r$ stays positive. It rises more slowly as time goes on.
>
> Split the area into a rectangle, $(2)(4) = 8$ L, and a triangle on top, $\tfrac{1}{2}(4)(6) = 12$ L. So $\Delta V = +20$ L and the final volume is **35 L**. The downward slope of the *rate* graph says the filling is slowing, not that water is leaving.

> [!question] 3. Novel transfer  
> A phone battery reads 35%. Its charge changes at $+20$ percentage points per hour for 2 h. It is then unplugged, and the rate slides steadily from 0 to $-10$ points per hour over 3 h. After that it stays at $-10$.  
> (a) What is the reading at 5 h?  
> (b) How much longer until it is back to 35%?

> [!check]- Answer & Why  
> (a) Charging: $(+20)(2) = +40$. Sliding drain: $-\tfrac{1}{2}(3)(10) = -15$. Reading: $35 + 40 - 15 = $ **60%**.  
> (b) Let $T$ be the extra hours: $60 - 10T = 35$, so $T = $ **2.5 h**.
>
> The method carries over because the graph shows the rate of change of the quantity you want.

> [!question] 4. Spiral link: slope, then area  
> A tank's volume goes in straight lines through these points (min, L): $(0, 12)$, $(3, 30)$, $(5, 30)$, $(9, 10)$.  
> (a) Find the three flow rates.  
> (b) Check that their signed areas reproduce the total change.  
> (c) Which fact about the tank could you not recover from the flow rates alone?

> [!check]- Answer & Why  
> (a) Slopes: $(30-12)/3 = +6$, then $0$, then $(10-30)/4 = -5$ L/min.  
> (b) $(6)(3) + (0)(2) + (-5)(4) = 18 + 0 - 20 = -2$ L, which matches $10 - 12 = -2$ L.  
> (c) The **starting volume of 12 L**. Slopes record only changes, so the same rates fit a tank starting at any level with enough water and room.

### Retention Anchors

**Primitives**

- Rate × time = change (constant rate).
- Signed area between the rate graph and zero = change.
- Changing rate: sum thin strips. For straight pieces, use rectangles and triangles.
- Final value = starting value + change.

**Causal edges**

- $r > 0$ → volume rises.
- $r = 0$ → volume holds.
- $r < 0$ → volume falls.
- Narrower strips → smaller error.
- Slope: volume graph → rate graph. Area: rate graph → change.

**Refuted**

- "Area is always positive." Negative rates contribute negative change.
- "Area is the final value." It is only the change.
- "A falling rate graph means a falling quantity." The **sign** of the rate decides that.

## Triangles: Similarity, Pythagoras, Sine and Cosine

## Triangles: Similarity, Pythagoras, Sine and Cosine

### Advance Organizer

**Where you are.** Chapter 0 builds the small toolkit that every mechanics problem later leans on. Units, rates, and graphs are done. This unit adds **triangles**, because slanted things (ramps, strings, ladders, slopes) show up everywhere in mechanics. To handle them we must turn one slanted length into two plain measurements: how far *across* and how far *up*.

**What you already have.** From *Algebra Moves* (ch00.it02): scaling a shape by a factor $k$ multiplies every length by $k$, a square root undoes a square, and two linked equations can be solved by substitution. All three get used below.

**The problem this unit solves.** You are told a ramp is 5.0 m long and tilted at 30°. How high does it climb, and how far along the ground does it reach? You will answer this by drawing a triangle and using one fixed ratio, not by recalling a formula.

**What you will be able to do afterwards:**

1. Explain why a small triangle can predict a big one.
2. Use the Pythagorean theorem to find a missing side.
3. Use sine, cosine, and tangent to go from (length, angle) to (rise, run), and the inverse buttons to go from (rise, run) to angle.
4. Check any answer against the 0° and 90° limits.

**Words to pre-train.** A *degree* (°) is a unit for tilt: 0° is flat and 90° is straight up. A *right angle* is a 90° corner, like a table corner. A *right triangle* has one right angle. A *ratio* is one quantity divided by another, such as $\dfrac{\text{rise}}{\text{length}}$.

---

> [!question] Entry Prediction  
> A tape measure shows that a 2.0 m ramp at some fixed tilt (30°) rises 1.0 m.
>
> (a) A 10.0 m ramp with the *same* 30° tilt rises how high?  
> (b) A 10.0 m ramp tilted at **60°** (twice the angle) rises how high?
>
> Commit to two numbers before opening the answer.
>
> > [!check]- Answer & Why  
> > (a) **5.0 m.** The 10 m ramp is the 2 m ramp scaled up by $k = 5$, and the same tilt means the same shape, so the rise scales by 5 too.
> >
> > (b) **About 8.7 m**, not 10 m. Doubling the angle does *not* double the rise. If it did, a 60° ramp would rise a full 10.0 m, which would make it a vertical wall (a 90° ramp). The rise grows with the angle but more slowly than in proportion. You will see exactly how by the end of this unit.

---

### Concrete-to-Abstract Model

#### 1. A grounded case: three ramps, one tilt

Take three ramps tilted at the same 30°. You measure the smallest one with a tape and then scale up. Each row has the same shape, only bigger.

| Ramp | Length $L$ | Rise | Run (distance along the ground) | Rise ÷ $L$ | Run ÷ $L$ |
| --- | --- | --- | --- | --- | --- |
| Small (measured) | 2.00 m | 1.00 m | 1.73 m | 0.500 | 0.865 |
| Medium ($k=2$) | 4.00 m | 2.00 m | 3.46 m | 0.500 | 0.865 |
| Large ($k=5$) | 10.00 m | 5.00 m | 8.65 m | 0.500 | 0.865 |

Every length in the triangle got multiplied by $k$, so *dividing one length by another cancels the $k$*. The ratio columns never change.

#### 2. The structure: similar triangles

Two triangles are **similar** when they have the same angles, so they are the same shape at different sizes. For similar triangles:

> **Invariant 1.** Corresponding sides are all scaled by the same $k$, so the **ratio of any two sides stays fixed**, depending only on the angles.

That is why a 2 m measurement can predict a 40 m cable. The tilt $\theta$ (the Greek letter *theta*, a standard name for an angle) fixes the shape, and the shape fixes the ratios.

(svg_diagram)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 440 260" width="100%" role="img" aria-labelledby="t1 d1" font-family="sans-serif" font-size="13">  
 <title id="t1">Ramp triangle with a smaller similar triangle inside it (svg_diagram)</title>  
 <desc id="d1">A right triangle with the angle theta at the lower left. A dashed vertical line cuts out a smaller triangle with the same angle theta. Sides are labelled run, rise, and ramp length.</desc>  
 <polygon points="40,210 300,210 300,80" fill="none" stroke="currentColor" stroke-width="2" />  
 <line x1="170" y1="210" x2="170" y2="145" stroke="currentColor" stroke-width="2" stroke-dasharray="6 4" />  
 <path d="M288,210 L288,198 L300,198" fill="none" stroke="currentColor" stroke-width="1.5" />  
 <path d="M80,210 A40,40 0 0 0 75.8,192.1" fill="none" stroke="currentColor" stroke-width="1.5" />  
 <text x="88" y="204" fill="currentColor">θ</text>  
 <text x="170" y="232" text-anchor="middle" fill="currentColor">run (next to θ)</text>  
 <text x="312" y="150" fill="currentColor">rise (across</text>  
 <text x="312" y="167" fill="currentColor">from θ)</text>  
 <text x="95" y="160" fill="currentColor" transform="rotate(-26.6 95 160)">ramp length (hypotenuse)</text>  
 <text x="176" y="188" fill="currentColor" font-size="12">smaller triangle,</text>  
 <text x="176" y="203" fill="currentColor" font-size="12">same θ</text>  
 <text x="270" y="195" fill="currentColor" font-size="12">90°</text>  
</svg>

*The dashed triangle is a scaled-down copy of the big one: same angle $\theta$, so every side ratio matches.*

#### 3. Naming the sides and the ratios

Stand at the angle $\theta$ and label the sides **from its point of view**:

- **Hypotenuse**: the longest side, opposite the right angle (the ramp length $L$).
- **Opposite**: the side across from $\theta$ (the rise).
- **Adjacent**: the side next to $\theta$ that is not the hypotenuse (the run).

Because ratios depend only on the angle, each one gets a name:

$$
\sin\theta=\frac{\text{opposite}}{\text{hypotenuse}},\qquad \cos\theta=\frac{\text{adjacent}}{\text{hypotenuse}},\qquad \tan\theta=\frac{\text{opposite}}{\text{adjacent}}
$$

*Sine*, *cosine*, and *tangent* are just names for three fixed ratios. Note that $\tan\theta=\dfrac{\text{rise}}{\text{run}}$ is exactly the **slope** you already know. You never need to compute them by hand: a calculator has $\sin$, $\cos$, $\tan$ buttons. Make sure it is in **degree mode**, or every answer will be wrong.

Solving for a side is the "rearrange one linear equation" move you already have: $\text{rise}=L\sin\theta$ and $\text{run}=L\cos\theta$.

#### 4. Sanity limits and special angles

| $\theta$ | $\sin\theta$ | $\cos\theta$ | Ramp picture |
| --- | --- | --- | --- |
| 0° | 0 | 1 | flat: rise 0, run = whole length |
| 30° | 0.500 | 0.866 |  |
| 45° | 0.707 | 0.707 | rise = run |
| 60° | 0.866 | 0.500 |  |
| 90° | 1 | 0 | wall: rise = whole length, run 0 |

Any answer you compute must pass these checks: the rise can never exceed $L$, and it goes to 0 as the ramp flattens.

#### 5. The Pythagorean theorem

For a right triangle with legs $a$ and $b$ (the two sides touching the right angle) and hypotenuse $c$:

$$
a^2+b^2=c^2
$$

**Why it is true (no algebra, just area).** Draw a big square and place four copies of the triangle inside it.

- *Arrangement 1:* the four triangles sit in the corners and leave a tilted square with side $c$ in the middle. The leftover area is $c^2$.
- *Arrangement 2:* shuffle the same four triangles to two corners as pairs. The leftover area is now one square of side $a$ and one of side $b$, so $a^2+b^2$.

The big square and the four triangles are identical in both arrangements, so the leftovers must be equal: $c^2=a^2+b^2$. Check with a 3-4-5 triangle: $9+16=25$ ✓. To find a side, undo the square with a square root: $c=\sqrt{a^2+b^2}$.

**Units check:** length² = length² + length², so the dimensions match.

#### 6. Going backwards: inverse functions

If you know the sides and want the angle, use the **inverse** button: $\tan^{-1}$ (also written *arctan*), $\sin^{-1}$, $\cos^{-1}$. It undoes the ratio the way a square root undoes a square: $\tan\theta=0.5 \;\Rightarrow\; \theta=\tan^{-1}(0.5)\approx 26.6^\circ$.

```mermaid
flowchart LR
  A["Same angles<br/>(similar triangles)"] --> B["Side ratios fixed<br/>(independent of size)"]
  B --> C["Name the ratios:<br/>sin, cos, tan"]
  C --> D["(L, angle) → rise, run"]
  C --> E["(sides) → angle<br/>via inverse"]
  F["Right angle present"] --> G["a² + b² = c²<br/>checks any answer"]
  D --> G
```

**Boundary condition.** The ratio definitions above apply directly **only to right triangles**, since "opposite", "adjacent", and "hypotenuse" all need a right angle to exist. A triangle without one must be cut into right triangles first.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: the 5.0 m ramp at 30°

**Goal:** find the rise and run of a 5.0 m ramp tilted at 30°.

1. **Draw and label.** Sketch a right triangle with the right angle at the ground below the top of the ramp. Mark $\theta=30^\circ$ at the bottom of the ramp and $L=5.0$ m as the slanted side. *Why:* a labelled picture turns a word problem into a geometry problem and prevents mixing up which side is which.
2. **Label from $\theta$'s point of view.** Rise is opposite $\theta$, run is adjacent, and $L$ is the hypotenuse. *Why:* the ratio names only make sense relative to the chosen angle.
3. **Pick the ratio that links known and wanted.** Known: hypotenuse. Wanted: opposite. The ratio with opposite and hypotenuse is **sine**. So $\sin\theta=\dfrac{\text{rise}}{L}$, and rearranging gives

   $$
   \text{rise}=L\sin\theta=5.0\ \text{m}\times 0.500=2.5\ \text{m}.
   $$
4. **Same for the run.** Adjacent over hypotenuse is **cosine**:

   $$
   \text{run}=L\cos\theta=5.0\ \text{m}\times 0.866=4.3\ \text{m}.
   $$
5. **Check three ways.**
   - *Pythagoras:* $2.5^2+4.33^2=6.25+18.75=25.0=5.0^2$ ✓
   - *Units:* meters × pure number = meters ✓
   - *Limits:* at 0° the formula gives rise $=0$ and run $=5.0$ (flat); at 90° it gives rise $=5.0$ and run $=0$ (wall). Both make physical sense ✓

#### Faded example A: from sides to angle

A ramp climbs 1.5 m while covering 4.0 m along the ground. Find its length and tilt.

> [!question] Faded Step A  
> (1) Which Pythagoras rearrangement gives the ramp length?  
> (2) Which ratio links rise and run, and what is the angle?
>
> > [!check]- Answer & Why  
> > (1) The ramp is the hypotenuse, so $L=\sqrt{1.5^2+4.0^2}=\sqrt{2.25+16}=\sqrt{18.25}\approx 4.3$ m.
> >
> > (2) Rise and run are opposite and adjacent, so use **tangent**: $\tan\theta=\dfrac{1.5}{4.0}=0.375$, and the inverse gives $\theta=\tan^{-1}(0.375)\approx 20.6^\circ$.
> >
> > *Check:* $\sin\theta=\dfrac{1.5}{4.27}=0.351$, and $\sin 20.6^\circ\approx 0.352$ ✓. The angle is between 0° and 90°, so it is plausible for a gentle ramp.

#### Faded example B: Pythagoras with substitution (spiral to ch00.it02)

A 10.0 m ramp has $\dfrac{\text{rise}}{\text{run}}=0.75$. Find rise and run *without* sine or cosine.

> [!question] Faded Step B  
> Use the ratio to write rise in terms of run, substitute into $\text{rise}^2+\text{run}^2=10.0^2$, then solve.
>
> > [!check]- Answer & Why  
> > The ratio gives $\text{rise}=0.75\,\text{run}$. Substituting eliminates one unknown:
> >
> > $$
> > (0.75\,\text{run})^2+\text{run}^2=100\;\Rightarrow\;1.5625\,\text{run}^2=100\;\Rightarrow\;\text{run}^2=64.
> > $$
> >
> > Undo the square: **run $=8.0$ m**, then **rise $=0.75\times 8.0=6.0$ m**. Check: $36+64=100$ ✓. This is the 3-4-5 triangle scaled by 2, which has $\sin\theta=0.6$ and $\theta=\tan^{-1}(0.75)\approx 36.9^\circ$.

#### Misconception repair 1: "Cosine always gives the horizontal distance and sine the vertical"

**Refutation.** Sine and cosine are tied to the **angle you measured from**, not to "across" or "up". Cosine is *adjacent* over hypotenuse and sine is *opposite* over hypotenuse. If you measure the angle from the vertical instead of the horizontal, the sides that are "adjacent" and "opposite" swap, and so do the roles of sine and cosine.

> [!question] Check: ladder against a wall  
> A 6.0 m ladder leans so that it makes **30° with the wall** (angle measured from the vertical). How high up the wall does it reach, and how far is its foot from the wall?
>
> > [!check]- Answer & Why  
> > Relative to the 30° angle at the top, the side *along the wall* is **adjacent** (it touches the angle), so height $=6.0\cos30^\circ\approx 5.2$ m. The distance from the wall is **opposite**, so $6.0\sin30^\circ=3.0$ m. The usual pairing (cosine for horizontal, sine for vertical) would have given the opposite assignment and the wrong answer. Check: $5.2^2+3.0^2=27.0+9.0=36.0=6.0^2$ ✓.

#### Misconception repair 2: "Sine grows in proportion to the angle"

**Refutation.** If $\sin\theta\propto\theta$, then since $\sin30^\circ=0.500$, we would get $\sin60^\circ=1.00$ and a 10 m ramp at 60° would rise the full 10 m, i.e. be a vertical wall. In truth $\sin60^\circ=0.866$, and a 10 m ramp at 60° rises 8.66 m. Sine grows quickly at first and then flattens as it approaches 1 at 90°, because the rise can never exceed the ramp length. Use the calculator, not mental scaling, for angles.

---

### Exit Check (Production & Transfer)

> [!question] Exit Check  
> A zip line cable is 40.0 m long and slopes down at 15° below the horizontal.
>
> (a) How far does the lower end drop, and how far apart are the two end posts along the ground?  
> (b) A shorter cable of the same tilt is 20.0 m long. Without recalculating the angles, what is the ratio $\dfrac{\text{drop}}{\text{length}}$ for it, and why?  
> (c) A hiking trail climbs 30 m while covering 200 m on the ground. What is its tilt angle?  
> (d) *Explain in one or two sentences:* why can the same angle button on your calculator serve a 2 m ramp and a 2 km mountain?
>
> > [!check]- Answer & Why  
> > (a) The drop is opposite the 15° angle and the cable is the hypotenuse, so drop $=40.0\sin15^\circ=40.0\times0.259\approx 10.4$ m. The ground distance is adjacent, so $40.0\cos15^\circ=40.0\times0.966\approx 38.6$ m. Check: $10.4^2+38.6^2\approx 108+1490=1600=40.0^2$ ✓. Limits: 15° is close to flat, so a small drop and a large run are plausible ✓.
> >
> > (b) The ratio is **$\sin15^\circ\approx0.259$**, unchanged. Same angles mean similar triangles, and similar triangles keep side ratios fixed. The 20 m cable drops about 5.2 m.
> >
> > (c) Rise and run are opposite and adjacent, so $\tan\theta=\dfrac{30}{200}=0.15$ and $\theta=\tan^{-1}(0.15)\approx 8.5^\circ$. Both numbers are in meters, so the units cancel and the tangent is a pure ratio ✓.
> >
> > (d) Size scales every side by the same factor, which cancels in a ratio. So the ratio depends only on the angle, and one table of ratios covers every size of right triangle.

---

### Retention Anchors

**Core primitives**

- **Similar triangles:** same angles ⇒ same shape ⇒ all side ratios fixed, whatever the size.
- **Pythagoras:** in a right triangle, $a^2+b^2=c^2$, where $c$ is the hypotenuse (the longest side). Solve for a side with a square root.
- **Sine, cosine, tangent:** $\dfrac{\text{opp}}{\text{hyp}}$, $\dfrac{\text{adj}}{\text{hyp}}$, $\dfrac{\text{opp}}{\text{adj}}$. Tangent is the slope. Inverse buttons turn a ratio back into an angle.
- **Recipe:** draw → label sides from the angle's viewpoint → pick the ratio that contains the known and wanted sides → rearrange → check.

**Causal edges**

- Fixed angle ⇒ fixed shape ⇒ fixed ratios ⇒ one small measurement predicts any size.
- Which side is "opposite" or "adjacent" depends on which angle you measure from, so measuring from the vertical swaps the roles of sine and cosine.
- Sine rises with angle but not in proportion; $\sin30^\circ=0.5$ and $\sin60^\circ=0.866$.

**Boundary conditions and checks**

- The side-ratio definitions apply directly **only to right triangles**.
- Calculator must be in **degree mode**.
- Always test your result: rise $\le L$, Pythagoras holds, rise → 0 at 0°, and run → 0 at 90°.

**Next:** *Vectors as Arrows* (ch00.it06) puts arrows on triangles like these, so a slanted arrow can be described by two plain, signed measurements.

## Vectors as Arrows: Components, Sums, and Changes

## Vectors as Arrows: Components, Sums, and Changes

### Advance Organizer

**Where you are:** Chapter 0, unit 6 of 52, the pre-training toolkit for mechanics.

**Refresher from the triangles unit:** in a right triangle, Pythagoras links the three sides, while sine, cosine and tangent link an angle to ratios of those sides.

**Problem this unit solves:** some quantities need a direction as well as a size. "Walk 3 m" does not say where you end up, but "walk 3 m east" does.

| Term | Plain meaning | Example |
| --- | --- | --- |
| **Scalar** | A quantity with size only | a mass of 2 kg |
| **Vector** | A quantity with size and direction, drawn as an arrow | 3 m east |
| **Magnitude** | The size of a vector (the length of its arrow), never negative | the "3 m" in "3 m east" |

A vector is written with a small arrow on top, $\vec A$. Its magnitude is written as plain $A$.

> [!question] Entry Prediction  
> Commit to both answers before reading on.
>
> 1. You walk 3 m east, then 4 m north. How far are you from where you started, in a straight line?
> 2. A puck slides at 5 m/s east, bounces, and slides at 5 m/s west. How big is the change?

> [!check]- Answer & Why
>
> 1. **5 m**, not 7 m. The two walks are at right angles, so the straight line back to the start is the longest side of a right triangle: $\sqrt{3^2+4^2}=5$ m.
> 2. **10 m/s, toward the west**, not zero. The size stayed the same, but the direction reversed. Getting from "5 east" to "5 west" takes a change of 10 toward the west.

### Concrete-to-Abstract Model

#### 1. A walk drawn as arrows

Draw each walk as an arrow whose length matches its size. Start the second arrow where the first one ends. The single arrow from the very start to the very end is the **sum**.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 290" width="100%" style="max-width:420px" role="img">  
<title>Walking 3 m east then 4 m north, added tip to tail (svg_diagram)</title>  
<line x1="60" y1="250" x2="200" y2="250" stroke="`#2f7fd1`" stroke-width="3" />  
<polygon points="210,250 198,244 198,256" fill="`#2f7fd1`" />  
<line x1="210" y1="250" x2="210" y2="60" stroke="`#d9730d`" stroke-width="3" />  
<polygon points="210,50 204,62 216,62" fill="`#d9730d`" />  
<line x1="60" y1="250" x2="204" y2="58" stroke="`#2e9e5b`" stroke-width="3" />  
<polygon points="210,50 207.6,63.2 198,56" fill="`#2e9e5b`" />  
<text x="135" y="272" text-anchor="middle" font-size="13" fill="currentColor">3 m east</text>  
<text x="220" y="155" font-size="13" fill="currentColor">4 m north</text>  
<text x="120" y="140" text-anchor="end" font-size="13" fill="currentColor">sum: 5 m</text>  
<line x1="290" y1="250" x2="332" y2="250" stroke="currentColor" stroke-width="2" />  
<polygon points="340,250 330,245 330,255" fill="currentColor" />  
<line x1="290" y1="250" x2="290" y2="208" stroke="currentColor" stroke-width="2" />  
<polygon points="290,200 285,210 295,210" fill="currentColor" />  
<text x="342" y="268" text-anchor="middle" font-size="13" fill="currentColor">x̂</text>  
<text x="276" y="206" text-anchor="middle" font-size="13" fill="currentColor">ŷ</text>  
</svg>

Your feet covered 7 m of ground, yet you ended only 5 m from the start.

#### 2. Components: describing any arrow with two signed numbers

Choose two reference arrows of length 1, at right angles. These are **basis vectors**, the same idea as in linear algebra. Here $\hat x$ points east and $\hat y$ points north.

Any flat arrow can be built from some amount of $\hat x$ plus some amount of $\hat y$:

$$
\vec A = A_x\,\hat x + A_y\,\hat y
$$

The two amounts, $A_x$ and $A_y$, are the **components**. They carry the arrow's unit (m, m/s, and so on). The sign gives the direction: $A_x=-8$ m means 8 m **opposite** to $\hat x$, which is west.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 260" width="100%" style="max-width:420px" role="img">  
<title>A 10 m arrow at 36.9 degrees north of west split into components (svg_diagram)</title>  
<line x1="300" y1="220" x2="70" y2="220" stroke="`#2f7fd1`" stroke-width="3" stroke-dasharray="7 4" />  
<polygon points="60,220 72,214 72,226" fill="`#2f7fd1`" />  
<line x1="60" y1="220" x2="60" y2="50" stroke="`#d9730d`" stroke-width="3" stroke-dasharray="7 4" />  
<polygon points="60,40 54,52 66,52" fill="`#d9730d`" />  
<line x1="300" y1="220" x2="68" y2="46" stroke="`#2e9e5b`" stroke-width="3" />  
<polygon points="60,40 73.2,42.4 66,52" fill="`#2e9e5b`" />  
<path d="M255,220 A45,45 0 0,1 264,193" fill="none" stroke="currentColor" stroke-width="1.5" />  
<text x="232" y="212" text-anchor="middle" font-size="13" fill="currentColor">36.9°</text>  
<text x="180" y="244" text-anchor="middle" font-size="13" fill="currentColor">Ax = −8.0 m</text>  
<text x="68" y="168" font-size="13" fill="currentColor">Ay = +6.0 m</text>  
<text x="196" y="118" font-size="13" fill="currentColor">A = 10 m</text>  
</svg>

You need to travel both ways between the arrow and its components.

**Arrow to components.** Use the angle $\theta$ between the arrow and the east-west line. The side next to the angle uses cosine, and the side across from it uses sine. Then attach signs by looking at where the arrow points.

$$
A_x = \pm A\cos\theta \qquad A_y = \pm A\sin\theta
$$

For the picture: $A_x=-10\cos 36.9^\circ=-8.0$ m and $A_y=+10\sin 36.9^\circ=+6.0$ m.

**Components to arrow.** Pythagoras gives the length, and inverse tangent gives the angle from the east-west line. Feed in the sizes without signs, then use the signs to name the direction.

$$
A=\sqrt{A_x^2+A_y^2} \qquad \theta=\tan^{-1}\left(\frac{\text{size of }A_y}{\text{size of }A_x}\right)
$$

For the picture: $\sqrt{(-8)^2+6^2}=10$ m and $\tan^{-1}(6/8)=36.9^\circ$. West and north signs give "36.9° north of west".

#### 3. Adding: tip to tail

To find $\vec A+\vec B$, put the tail (blunt end) of $\vec B$ on the tip (pointed end) of $\vec A$. The sum runs from the first tail to the last tip.

In numbers, add matching components:

$$
(\vec A+\vec B)_x = A_x+B_x \qquad (\vec A+\vec B)_y = A_y+B_y
$$

**Why this works:** moving east or west never changes how far north you are, and the reverse is also true. Each perpendicular direction keeps its own separate tally.

#### 4. Subtracting: the change arrow Δ

You already know that a change is $\Delta = \text{after} - \text{before}$. Arrows follow the same rule:

$$
\Delta\vec A = \vec A_{\text{after}} - \vec A_{\text{before}}
$$

This is the same statement as $\vec A_{\text{before}} + \Delta\vec A = \vec A_{\text{after}}$. So, graphically, draw "before" and "after" **from the same tail**. Then $\Delta\vec A$ runs from the **tip of before** to the **tip of after**.

Subtracting an arrow is also the same as adding its reverse: $-\vec B$ has the length of $\vec B$ and points the opposite way.

#### The invariant

Components on the same basis add and subtract like ordinary signed numbers. Magnitudes generally do not.

```mermaid
flowchart LR
  A["Arrows: size and direction"] -->|"cosine, sine, signs"| B["Signed x and y components"]
  B -->|"add or subtract x with x, y with y"| C["Result components"]
  C -->|"Pythagoras, inverse tangent, signs"| D["Result arrow: size and direction"]
```

### Worked -> Faded Practice + Misconception Repair

#### Worked example 1: adding two arrows

**Problem:** walk $\vec A$ = 10 m at 36.9° north of east, then $\vec B$ = 10 m at 53.1° north of west. Where do you end up?

**Step 1. Sketch first**, so you know which signs and roughly what size to expect. To solve it purely by drawing, use a scale such as 1 cm = 2 m, draw both arrows tip to tail with a protractor, then measure the sum.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 340 290" width="100%" style="max-width:400px" role="img">  
<title>Tip-to-tail sum of two 10 m arrows (svg_diagram)</title>  
<line x1="130" y1="260" x2="242" y2="176" stroke="`#2f7fd1`" stroke-width="3" />  
<polygon points="250,170 244,182 236.8,172.4" fill="`#2f7fd1`" />  
<line x1="250" y1="170" x2="165" y2="57" stroke="`#d9730d`" stroke-width="3" />  
<polygon points="160,50 172,56 162.4,63.2" fill="`#d9730d`" />  
<line x1="130" y1="260" x2="158.5" y2="60" stroke="`#2e9e5b`" stroke-width="3" />  
<polygon points="160,50 164.2,62.7 152.4,61" fill="`#2e9e5b`" />  
<text x="200" y="236" font-size="13" fill="currentColor">A: 10 m</text>  
<text x="215" y="102" font-size="13" fill="currentColor">B: 10 m</text>  
<text x="134" y="150" text-anchor="end" font-size="13" fill="currentColor">A + B</text>  
</svg>

**Step 2. Split each arrow**, because only components can be added directly.

| Arrow | x (east +) | y (north +) |
| --- | --- | --- |
| $\vec A$ | $+10\cos36.9^\circ=+8.0$ m | $+10\sin36.9^\circ=+6.0$ m |
| $\vec B$ | $-10\cos53.1^\circ=-6.0$ m | $+10\sin53.1^\circ=+8.0$ m |
| **Sum** | $+2.0$ m | $+14.0$ m |

**Step 3. Rebuild the arrow**, because the question asks where you end up.

$$
R=\sqrt{2.0^2+14.0^2}=14.1\text{ m} \qquad \theta=\tan^{-1}(14.0/2.0)=81.9^\circ
$$

The result is **14.1 m at 81.9° north of east**.

**Step 4. Check.** The answer points almost due north, matching the sketch. It is also shorter than $10+10=20$ m, as it must be for arrows that are not aligned.

#### Worked example 2: finding a change

**Problem:** a wind changes from 6.0 m/s east to 8.0 m/s north. What is $\Delta$?

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 275" width="100%" style="max-width:400px" role="img">  
<title>Change arrow from the tip of before to the tip of after (svg_diagram)</title>  
<line x1="110" y1="240" x2="250" y2="240" stroke="`#2f7fd1`" stroke-width="3" />  
<polygon points="260,240 248,234 248,246" fill="`#2f7fd1`" />  
<line x1="110" y1="240" x2="110" y2="50" stroke="`#d9730d`" stroke-width="3" />  
<polygon points="110,40 104,52 116,52" fill="`#d9730d`" />  
<line x1="260" y1="240" x2="116" y2="48" stroke="`#2e9e5b`" stroke-width="3" />  
<polygon points="110,40 122,46 112.4,53.2" fill="`#2e9e5b`" />  
<text x="185" y="262" text-anchor="middle" font-size="13" fill="currentColor">before: 6 m/s</text>  
<text x="102" y="145" text-anchor="end" font-size="13" fill="currentColor">after: 8 m/s</text>  
<text x="195" y="130" font-size="13" fill="currentColor">Δ: 10 m/s</text>  
</svg>

1. **Write components**, so direction is carried by signs: before $=(+6.0,\ 0)$ and after $=(0,\ +8.0)$ m/s.
2. **Take after minus before**, in that order, because a change describes what must be added to the starting arrow: $\Delta=(0-6.0,\ 8.0-0)=(-6.0,\ +8.0)$ m/s.
3. **Rebuild:** $\sqrt{6^2+8^2}=10$ m/s at $\tan^{-1}(8/6)=53.1^\circ$ north of west.
4. **Check** that before + Δ gives after: $(6-6,\ 0+8)=(0,\ 8)$. It does.

The magnitude grew by only 2 m/s, but the change arrow is 10 m/s long.

#### Faded practice

> [!question] Faded step A: addition  
> Three walks: $\vec A$ = 13 m at 22.6° north of east, $\vec B$ = 4.0 m west, $\vec C$ = 11 m south.  
> You are given $\vec A=(+12,\ +5.0)$ m. Write $\vec B$ and $\vec C$ in components, add all three, and state the result as a length and direction.

> [!check]- Answer & Why  
> $\vec B=(-4.0,\ 0)$ m and $\vec C=(0,\ -11)$ m. An arrow lying along one basis direction has zero component along the other.
>
> Sum: $(12-4+0,\ \ 5+0-11)=(+8.0,\ -6.0)$ m.
>
> Length $\sqrt{8^2+6^2}=10$ m, angle $\tan^{-1}(6/8)=36.9^\circ$. Positive x and negative y mean **36.9° south of east**.

> [!question] Faded step B: change  
> A cart moving at 3.0 m/s north ends up moving at 4.0 m/s west. Before $=(0,\ +3.0)$ m/s. Find $\Delta$ as a magnitude and direction.

> [!check]- Answer & Why  
> After $=(-4.0,\ 0)$ m/s, so $\Delta=(-4.0-0,\ \ 0-3.0)=(-4.0,\ -3.0)$ m/s.
>
> Magnitude 5.0 m/s, **36.9° south of west**. The change must remove all the northward part (hence south) and create the westward part (hence west).

#### Misconception repair

**Wrong idea 1: "Magnitudes add like ordinary numbers."** Take the same 3 m and 4 m walks in different arrangements:

| Arrangement | Length of the sum |
| --- | --- |
| Both east (parallel, same way) | 7 m |
| East, then north (right angle) | 5 m |
| East, then west (parallel, opposite ways) | 1 m |

Only the first arrangement gives $3+4$. For two arrows, the sum's length always lies between the difference and the total of their lengths, here between 1 m and 7 m.

**Wrong idea 2: "Equal lengths mean equal vectors."** 5 m/s east is $+5\,\hat x$ and 5 m/s west is $-5\,\hat x$. They have equal magnitudes but are **different vectors**, and they differ by 10 m/s. Two vectors are equal only when both length and direction match. Where you draw the arrow on the page does not matter.

### Exit Check (Production & Transfer)

Answer without looking back.

> [!question] 1. Explain the cause  
> Why can you add x-components as ordinary signed numbers, but not the magnitudes of two arbitrary arrows?

> [!check]- Answer & Why  
> All x-components lie along one line, so each either reinforces or cancels another, and its sign records which. The y-direction is perpendicular and has no effect on that tally. Arbitrary arrows point along different lines, so part of their lengths may act in different directions or cancel. Adding magnitudes throws that direction information away.

> [!question] 2. New situation: a bouncing puck  
> A puck moving at 10 m/s, 36.9° north of east, bounces off a wall that runs north-south. It leaves at 10 m/s, 36.9° north of west. Find the change arrow.

> [!check]- Answer & Why  
> Before $=(+8.0,\ +6.0)$ m/s and after $=(-8.0,\ +6.0)$ m/s.
>
> $\Delta=(-16,\ 0)$ m/s, so the change is **16 m/s due west**.
>
> Only the component pointing into the wall reversed. The component along the wall stayed the same, so it cancels in the subtraction. The magnitude was 10 m/s both times, yet the change is far from zero.

> [!question] 3. Work backwards  
> A robot drives 10 m at 53.1° south of east, then 3.0 m west. What single third drive returns it to its start?

> [!check]- Answer & Why  
> First drive $=(+6.0,\ -8.0)$ m and second $=(-3.0,\ 0)$ m, giving a total of $(+3.0,\ -8.0)$ m.
>
> Returning to the start means all three sum to zero, so the third drive is the reverse of that total: $(-3.0,\ +8.0)$ m.
>
> Length $\sqrt{73}=8.5$ m, angle $\tan^{-1}(8/3)=69.4^\circ$, direction **69.4° north of west**.
>
> Typing $8/(-3)$ into a calculator's inverse tangent gives $-69.4^\circ$, which would point south of east, exactly backwards. The ratio alone cannot tell opposite directions apart, so always check the component signs.

### Retention Anchors

**Core primitives**

- A vector is a magnitude plus a direction.
- Components are signed amounts along chosen basis vectors.
- A sum is drawn tip to tail.
- $\Delta$ is after minus before, drawn from the tip of before to the tip of after when both share a tail.

**Causal edges**

- Perpendicular basis directions do not affect each other → add each component separately.
- Components form the two short sides of a right triangle → Pythagoras and trigonometry convert both ways.
- A change in direction alone changes the components → $\Delta\vec A$ can be nonzero while the magnitude is constant.

**Boundary conditions**

- Magnitudes add directly only for parallel arrows pointing the same way.
- $\sqrt{A_x^2+A_y^2}$ requires perpendicular basis vectors.
- Add or subtract only the same kind of quantity, in the same units, on the same basis.
- Inverse tangent gives an angle, and the component signs tell you which way it faces.

## Time-Stepping: Trace It, Then Write It

## Time-Stepping: Trace It, Then Write It

### Advance Organizer

**Goal.** By the end you can fill in an update table by hand, write the matching program from a blank file, and predict what a smaller time step does to the error.

**What you bring (refreshers):**

- **Rate as slope (ch00.it03):** an average rate is $\Delta\text{quantity} \div \Delta t$, the change in something divided by the time it took.
- **Accumulation as area (ch00.it04):** the total change is the signed area under the rate graph, which you can build from thin strips.

**When this procedure applies:** you know the **starting amount** and a **rule that gives the rate at any moment**, and you want the amount later.

**Three new terms:**

| Term | Plain meaning |
| --- | --- |
| **State variables** | The values you carry from one row to the next, so that the next row can be computed |
| **Update rule** | new = old + rate × Δt |
| **Loop** | An instruction to repeat the same lines many times |

Here Δt ("delta t") is the **time step**, the length of one small slice of time that you choose.

> [!question] Entry Prediction  
> A tank holds 5 L at $t = 0$. Water flows in at 8 L/s at first, and that inflow rate falls steadily by 2 L/s every second: $r = 8 - 2t$.
>
> You estimate the water at $t = 4$ s using two big steps of 2 s each. In each step you pretend the rate stays at its value from the **start** of the step. Will your estimate be too high, too low, or exact?

> [!check]- Answer & Why  
> **Too high.** The inflow is always falling, so the rate at the start of a step is the largest rate in that step. Holding it for the whole step pours in extra water.
>
> You will get 29 L. The true value is 21 L.

---

### Conceptual Why + Worked Example

#### Why the update rule works

Start with the average rate and rearrange it:

$$
\text{average rate} = \frac{\Delta V}{\Delta t} \quad\Longrightarrow\quad \Delta V = \text{average rate} \times \Delta t
$$

So the new amount is the old amount plus that change:

$$
V_{\text{new}} = V_{\text{old}} + r \times \Delta t
$$

The units agree: L = L + (L/s × s).

**Here is the catch.** The formula is exact if $r$ is the *average* rate over the step. While stepping, we do not know that average. We use the rate at the **start** of the step as a stand-in. That substitution is the approximation.

#### Trace one coarse table (Δt = 2 s)

The state is $t$ and $V$. The rate is worked out fresh from the state in each row, and Δt is a setting that stays fixed.

| Step | t at start | V at start | **Rate READ** (at start) | Rate at end (**not used**) | V at end |
| --- | --- | --- | --- | --- | --- |
| 1 | 0 | 5 | **8** | 4 | 5 + 8×2 = 21 |
| 2 | 2 | 21 | **4** | 0 | 21 + 4×2 = 29 |

**Misconception: "A step already uses the end-of-step rate."** It does not. Step 1 read 8 L/s, the value at $t = 0$. The value 4 L/s at $t = 2$ played no part until step 2 began.

#### See the error

The true change is the area under the rate line. That is a triangle: $\tfrac12 \times 4 \times 8 = 16$ L, so the true final amount is $5 + 16 = 21$ L.

Each step instead adds a **rectangle**. The picture uses Δt = 1 s.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 340" width="100%" style="max-width:520px" role="img">  
<title>Start-of-step rectangles overshoot a falling rate line (svg_diagram)</title>  
<g fill="`#3b82f6`" fill-opacity="0.25" stroke="`#3b82f6`">  
<rect x="60" y="50" width="100" height="240" />  
<rect x="160" y="110" width="100" height="180" />  
<rect x="260" y="170" width="100" height="120" />  
<rect x="360" y="230" width="100" height="60" />  
</g>  
<g fill="`#ef4444`" fill-opacity="0.65">  
<polygon points="60,50 160,50 160,110" />  
<polygon points="160,110 260,110 260,170" />  
<polygon points="260,170 360,170 360,230" />  
<polygon points="360,230 460,230 460,290" />  
</g>  
<line x1="60" y1="50" x2="460" y2="290" stroke="currentColor" stroke-width="2.5" />  
<line x1="60" y1="290" x2="480" y2="290" stroke="currentColor" />  
<line x1="60" y1="290" x2="60" y2="40" stroke="currentColor" />  
<g fill="currentColor">  
<circle cx="60" cy="50" r="5" />  
<circle cx="160" cy="110" r="5" />  
<circle cx="260" cy="170" r="5" />  
<circle cx="360" cy="230" r="5" />  
</g>  
<g fill="currentColor" font-family="sans-serif" font-size="13">  
<text x="120" y="20">Rate graph, Δt = 1 s (svg_diagram)</text>  
<text x="8" y="34">r (L/s)</text>  
<text x="40" y="55">8</text>  
<text x="40" y="115">6</text>  
<text x="40" y="175">4</text>  
<text x="40" y="235">2</text>  
<text x="40" y="295">0</text>  
<text x="56" y="308">0</text>  
<text x="156" y="308">1</text>  
<text x="256" y="308">2</text>  
<text x="356" y="308">3</text>  
<text x="456" y="308">4</text>  
<text x="240" y="330">time t (s)</text>  
<text x="300" y="55">Dot: rate that was read</text>  
<text x="300" y="75">Line: true rate</text>  
<text x="300" y="95">Red: overshoot, 1 L each</text>  
</g>  
</svg>

Each red triangle is extra water that never entered the tank. Four of them make 4 L, so this run gives 25 L instead of 21 L.

#### Turn the table into a loop

Every row does the same three things, so a computer can repeat them.

```mermaid
flowchart TD
    A["Set the step size dt and the starting state t, V"] --> B{"Any steps left?"}
    B -- yes --> C["1. Read the rate from the CURRENT state"]
    C --> D["2. Update V: V + rate * dt"]
    D --> E["3. Update t: t + dt"]
    E --> B
    B -- no --> F["Report V"]
```

This unit uses the programming language **Python 3**.

```python
dt = 1.0                  # step size in seconds (a setting)
steps = round(4 / dt)     # how many steps fit into 4 s
t = 0.0                   # state: time in seconds
V = 5.0                   # state: water in litres

for i in range(steps):    # repeat the indented lines `steps` times
    rate = 8 - 2 * t      # 1. read the rate at the START of the step
    V = V + rate * dt     # 2. update the water
    t = t + dt            # 3. update the time

print(dt, V)              # shows: 1.0 25.0
```

| Code | Meaning and reason |
| --- | --- |
| `=` | Work out the right side, **then** store it under the name on the left. So `V = V + ...` means "new V from old V". It is not an algebra equation. |
| `dt` | The typed name for Δt. `*` means multiply and `/` means divide. |
| `#` | A note for humans, which Python ignores. |
| `round(...)` | Gives the nearest whole number, because a loop needs a whole count. |
| `for i in range(steps):` | The loop. `i` is a counter that we do not need here. |
| Indentation | The 4 spaces mark which lines are repeated. |
| `print(...)` | Shows values on screen. It sits outside the loop, so it runs once. |

To run it, save the text as `tank.py` and type `python3 tank.py` in a terminal (on Windows, often `python tank.py`).

#### Change Δt and watch the answer move

| Δt (s) | Steps | Printed V (L) | Error (L), true value 21 |
| --- | --- | --- | --- |
| 2 | 2 | 29 | 8 |
| 1 | 4 | 25 | 4 |
| 0.5 | 8 | 23 | 2 |

> [!question] Predict before running  
> What will `dt = 0.25` print? Will any choice of Δt in this pattern print exactly 21?

> [!check]- Answer & Why  
> It prints **22.0**. Halving Δt halved the error again, from 2 L to 1 L.
>
> No step size above zero gives exactly 21 here. Each red triangle has width Δt and height 2Δt, so its area is $\Delta t^2$. There are $4/\Delta t$ triangles. The total error is therefore $4\,\Delta t$ litres: smaller and smaller, but not zero.

**Misconception: "Computer output is exact."** The same program printed 29, 25 and 23 for the same tank. The computer carried out your approximation faithfully. It did not check it against the real tank.

---

### Faded Example

A second tank starts with **20 L**. Its rate is $r = -6 + 2t$ (L/s). A negative rate means water is leaving. Step from $t = 0$ to $t = 3$ s with Δt = 1 s.

> [!question] Fill the blanks
>
| Step | t at start | V at start | Rate read | V at end |
| --- | --- | --- | --- | --- |
| 1 | 0 | 20 | −6 | 14 |
| 2 | 1 | 14 | ___ | ___ |
| 3 | 2 | ___ | ___ | ___ |
>
> 
>
```python
dt = 1.0
t = 0.0
V = 20.0
for i in range(____):
    rate = ____
    V = ____
    t = t + dt
print(V)
```
>
> Then use the area under the rate graph to find the true value. Is your estimate high or low, and why?

> [!check]- Answer & Why
>
| Step | t at start | V at start | Rate read | V at end |
| --- | --- | --- | --- | --- |
| 2 | 1 | 14 | −4 | 10 |
| 3 | 2 | 10 | −2 | 8 |
>
> The blanks are `range(3)`, `-6 + 2 * t` and `V + rate * dt`. The program prints `8.0`.
>
> **True value:** the triangle under the time axis has signed area $\tfrac12 \times 3 \times (-6) = -9$ L, so $V = 20 - 9 = 11$ L.
>
> **The estimate is 3 L too low.** The rate rises from −6 toward 0, so draining slows down. Each step holds the start value, which is the fastest draining in that step, and so removes too much water.
>
> So start-of-step reading does not always overshoot. For a rate that keeps rising it undershoots, and for a rate that keeps falling it overshoots.

---

### Boundary Conditions & Failure Modes

Stepping is an approximation. Its error depends on **Δt** and on **how quickly the rate changes**.

| Situation | What happens | What to do |
| --- | --- | --- |
| Constant rate | No stepping error, because the start rate equals the average rate | Any Δt that lands on the end time works |
| Rate changes slowly | Small error | A moderate Δt may be enough |
| Rate changes quickly | Larger error for the same Δt | Use a smaller Δt |
| Rate jumps (a tap shuts partway through a step) | The step keeps using the old rate after the jump | End one step exactly at the jump |
| Δt far too large for a draining tank | Can predict **negative water** | Reject the result and shrink Δt |
| Δt does not divide the total time (0.3 s into 4 s) | `round` gives 13 steps, which ends at 3.9 s | Choose a Δt that divides the time exactly |

**How to judge a result when the true value is unknown:** run with Δt, then with Δt/2. If the answer moves by more than you can accept, halve again. A small movement is good evidence, though not proof, that you are close.

**Order trap.** If `t = t + dt` is placed *above* the `rate` line, the program reads the end-of-step rate. In the first worked tank with Δt = 1, it would read 6, 4, 2, 0 and print 17 instead of 25. This is a different method from the one you intended.

**Computer decimals.** Many decimals, such as 0.1, are stored only approximately. Starting at 0 and repeating `while t < 1:` with `t = t + 0.1` runs **11** times, not 10. Counting steps with `range` avoids this.

**Very small Δt** costs more steps and therefore more computing time. Extremely small values can also let tiny rounding errors pile up.

---

### Exit Check (Unassisted Problem & Transfer)

Close the code above. Start from an empty file and a blank sheet of paper.

> [!question] Unassisted problem  
> A tank holds 2 L at $t = 0$. The inflow rate is $r = 3t$ (L/s).
>
> 1. Hand-trace a table from 0 to 4 s with Δt = 1 s.
> 2. Write the program from a blank file.
> 3. Find the true value from the rate graph.
> 4. **Before** running it again, predict the output for Δt = 0.5 s.

> [!check]- Answer & Why
>
| t at start | V at start | Rate read | V at end |
| --- | --- | --- | --- |
| 0 | 2 | 0 | 2 |
| 1 | 2 | 3 | 5 |
| 2 | 5 | 6 | 11 |
| 3 | 11 | 9 | 20 |
>
> 
>
```python
dt = 1.0
steps = round(4 / dt)
t = 0.0
V = 2.0
for i in range(steps):
    rate = 3 * t
    V = V + rate * dt
    t = t + dt
print(V)
```
>
> The program prints `20.0`.
>
> **True value:** $2 + \tfrac12 \times 4 \times 12 = 26$ L. The estimate is 6 L low because the rate is rising.
>
> **Δt = 0.5:** the error should halve to 3 L, giving **23 L**. The rate line is straight, so there are twice as many error triangles, each with a quarter of the area.

> [!question] Transfer: two tanks  
> Tank A holds 80 L and tank B is empty. Water drains from A **into B** at a rate of $0.5 \times A$ (L/s), where $A$ is the litres currently in A.
>
> 1. What are the state variables?
> 2. Trace two steps with Δt = 1 s.
> 3. Write the loop.
> 4. What quantity should never change, and what does Δt = 3 s do?

> [!check]- Answer & Why  
> **State:** $A$ and $B$. The flow depends on the water in A, not on the time, so `t` is not needed here. The loop count tracks how far we have gone.
>
| Step | A, B at start | Flow read | A, B at end | A + B |
| --- | --- | --- | --- | --- |
| 1 | 80, 0 | 40 | 40, 40 | 80 |
| 2 | 40, 40 | 20 | 20, 60 | 80 |
>
> 
>
```python
dt = 1.0
A = 80.0
B = 0.0
for i in range(round(2 / dt)):
    flow = 0.5 * A          # read once, from the old state
    A = A - flow * dt
    B = B + flow * dt
    print(A, B, A + B)
```
>
> **Why compute `flow` first:** both tanks must use the same transfer. If you recalculated `0.5 * A` after changing A, then in step 1 A would lose 40 L but B would gain only 20 L. Water would vanish on paper.
>
> **What stays fixed:** $A + B = 80$ L, because water only moves between the tanks. A quantity that stays constant like this is called **conserved**.
>
> **Δt = 3 s:** one step gives $A = -40$ and $B = 120$. The total is still 80, yet negative water is impossible. A conserved total catches some mistakes, but it cannot show that Δt is small enough.
>
> **Accuracy:** at $t = 2$ s, Δt = 1 gives A = 20 and Δt = 0.5 gives about 25.3. Smaller steps approach about 29.4, so the coarse answers are noticeably off even though the totals are perfect.

---

### Retention Anchors

**Decision trigger:** "I know where it starts and I have a rule for its rate" means you can step it.

**Blank-file shape:**

1. **Set** Δt, the step count and the starting state.
2. **Loop.**
3. Inside the loop: **read** all rates from the old state, then **update** the state.
4. **Report.**

**Invariants to check:**

- Every term in an update has the same units: L = L + (L/s)(s).
- Step count × Δt equals the total time.
- Anything that should be conserved stays constant, apart from tiny computer rounding.

**Error traps:**

- The rate comes from the **start** of the step in this method (often called **Euler's method**).
- Printed digits show what was calculated, not how accurate it is.
- For smoothly changing rates and small steps, halving Δt **roughly halves** the error. It halved exactly in the straight-line rate examples above.

**Connection back:** each update adds one thin strip, rate × Δt. The loop is your area-summing from ch00.it04, performed one strip at a time.

## Chapter 0 Synthesis: Pre-training: Units, Rates, Triangles, Arrows and Time Steps

The chapter builds one skill: **describe how something is now, say how fast it is changing, and work out what it becomes.** Units check each step, algebra rearranges it, and triangles and arrows handle direction.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    U["Units: quantity = number x unit"]
    A["Algebra: rearrange, square, substitute"]
    R["Rate: slope of a quantity graph"]
    S["Accumulation: signed area of a rate graph"]
    T["Triangles: Pythagoras, sine, cosine"]
    V["Vectors: signed components"]
    E["Time-stepping: read old state, update"]
    F["Predicted final state"]

    U -->|"rate unit = quantity unit / time unit"| R
    U -->|"every added term must match"| E
    U -->|"mismatch exposes a wrong equation"| A
    R -->|"reverse question: given rate, find change"| S
    A -->|"solve rate x time = change"| S
    A -->|"squares and square roots"| T
    T -->|"size and angle to and from components"| V
    V -->|"after minus before, divided by time"| R
    R -->|"rate at the start of each step"| E
    S -->|"one thin strip per step"| E
    V -->|"update each component separately"| E
    S -->|"starting value + change"| F
    E -->|"starting value + summed steps"| F
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure if mixed up | Quick test |
| --- | --- | --- | --- | --- |
| **Value** vs **rate** | Asked "how much is there?" (graph height) | Asked "how fast is it changing?" (graph slope) | A large amount is read as fast change | A full tank with the tap off has a large value and zero rate |
| **Average** vs **instantaneous rate** | You care about a whole stretch | You care about one moment | Stops and reversals get hidden | A round trip can have zero average velocity |
| **Slope** vs **area** | Going from a quantity graph to its rate | Going from a rate graph to a change | Answer has the wrong units | Slope divides the axis units; area multiplies them |
| **Change** vs **final value** | Asked what was gained or lost | Asked what is there at the end | The starting amount is forgotten | Did you use the initial value? |
| **Linear** vs **square scaling** | The relation is $kx$ | The relation is $kx^2$ | Doubling predicts $2\times$ instead of $4\times$ | Put in $x=1$, then $x=2$ |
| **Sine** vs **cosine** | You want the side opposite the angle | You want the side adjacent to the angle | Components are swapped | Set the angle to $0^\circ$ and see which side vanishes |
| **Adding sizes** vs **adding components** | Arrows are parallel and point the same way | Any other case | The total comes out too large | 3 east plus 4 north has size 5 |
| **Change in size** vs **size of the change** | Asked how much longer or shorter the arrow got | Asked how big $\Delta\vec A$ is | A turn is reported as "no change" | Same length with a new direction gives nonzero $\Delta\vec A$ |
| **Units match** vs **equation correct** | Ruling out a wrong equation | Proving it needs another argument | A missing $\tfrac12$ slips through | Test a simple case or find the area |

### Interleaved Practice Set

> [!question] Problem 1: The tank that changes its mind  
> A tank starts with $200\ \text{L}$. The net flow rate into it starts at $+12\ \text{L/min}$ and falls in a straight line to $-6\ \text{L/min}$ over $6$ minutes.
>
> (a) When is the tank fullest, and how much does it hold then?  
> (b) How much does it hold at $6$ minutes?  
> (c) What is the average rate of change of volume, in $\text{L/s}$?

> [!check]- Answer & Why  
> The slope of the rate graph is $(-6-12)/6 = -3\ \text{L/min}$ per minute, so the rate reaches zero at $t = 4\ \text{min}$.
>
> **(a)** The volume rises while the rate is positive, so it peaks at $4$ min. The area is $\tfrac12(4)(12) = 24\ \text{L}$, giving $224\ \text{L}$.
>
> **(b)** From $4$ to $6$ min the area is $\tfrac12(2)(-6) = -6\ \text{L}$, giving $218\ \text{L}$.
>
> **(c)** The change is $+18\ \text{L}$ in $360\ \text{s}$, which is $0.05\ \text{L/s}$.
>
> **Why:** The rate graph falls the whole time, yet the volume rises for the first four minutes. The sign of the rate decides which way the volume goes.

> [!question] Problem 2: Same speed, new direction  
> A scooter moves east at $10\ \text{m/s}$. Four seconds later it moves north at $10\ \text{m/s}$. A student says, "The speed didn't change, so the average rate of change of velocity is zero." Find the correct size and direction.

> [!check]- Answer & Why  
> Take east as $x$ and north as $y$.
>
> $$
> \Delta \vec v = (0, 10) - (10, 0) = (-10, +10)\ \text{m/s}
> $$
>
> Its size is $\sqrt{(-10)^2 + 10^2} \approx 14.1\ \text{m/s}$. Dividing by $4\ \text{s}$ gives about $3.54\ \text{m/s}^2$, pointing **northwest**.
>
> **Why:** Velocity is an arrow, so turning it changes it. The student found the change in the arrow's size, which is a different quantity.

> [!question] Problem 3: Stopping distance  
> A car travelling at $72\ \text{km/h}$ slows steadily, losing $5\ \text{m/s}$ of speed each second.
>
> (a) How far does it travel before stopping?  
> (b) A classmate proposes $d = v^2/a$. Can a dimension check reject it?  
> (c) What happens to $d$ if the starting speed doubles?

> [!check]- Answer & Why  
> **(a)** $72\ \text{km/h} = 20\ \text{m/s}$, and stopping takes $20/5 = 4\ \text{s}$. The area under the speed graph is a triangle: $\tfrac12(4)(20) = 40\ \text{m}$.
>
> **(b)** No. $(\text{m/s})^2 \div (\text{m/s}^2) = \text{m}$, so the units match. The area shows that the correct formula is $d = v^2/(2a)$. The proposed one is twice too large.
>
> **(c)** $d$ becomes four times as large, or $160\ \text{m}$. Both the stopping time and the starting height of the triangle double.

> [!question] Problem 4: Launch and step  
> A ball leaves the origin at $5\ \text{m/s}$, angled $53.13^\circ$ above horizontal. Its horizontal velocity stays constant. Its vertical velocity changes by $-10\ \text{m/s}$ each second.
>
> (a) Step it to $t = 0.4\ \text{s}$ with $\Delta t = 0.2\ \text{s}$, using the velocity at the start of each step.  
> (b) Compare the height with the area under the vertical velocity graph.  
> (c) Predict the height error for $\Delta t = 0.1\ \text{s}$.

> [!check]- Answer & Why  
> The components are $v_x = 5\cos 53.13^\circ = 3\ \text{m/s}$ and $v_y = 5\sin 53.13^\circ = 4\ \text{m/s}$.
>
> **(a)**
>
| $t$ (s) | $x$ (m) | $y$ (m) | $v_y$ (m/s) |
| --- | --- | --- | --- |
| 0 | 0 | 0 | 4 |
| 0.2 | 0.6 | 0.8 | 2 |
| 0.4 | 1.2 | 1.2 | 0 |
>
> **(b)** The exact area is $\tfrac12(0.4)(4) = 0.8\ \text{m}$. Stepping gives $1.2\ \text{m}$, which is $0.4\ \text{m}$ too high, because each strip uses the larger starting velocity.
>
> **(c)** About $0.2\ \text{m}$. Checking: $0.1(4+3+2+1) = 1.0\ \text{m}$, so the error is exactly half here.

### Novel Transfer Challenge

> [!question] The river with a lazy edge  
> A river is $60\ \text{m}$ wide. The current flows parallel to the banks. It is zero at each bank and rises in a straight line to $1.5\ \text{m/s}$ at the middle. A model boat moves at a steady $2.5\ \text{m/s}$ **relative to the water**.
>
> (a) The boat points straight across. How long does it take, and how far downstream does it land?  
> (b) You want it to land directly opposite while holding **one fixed heading**. What angle upstream from straight across should it point, and how long will the crossing take?  
> (c) With that heading, does it travel in a straight line? Find its position along the river a quarter of the way through the crossing time.  
> (d) A teammate calculates drift as (peak current) × (river width). What is wrong?

> [!check]- Answer & Why  
> Split the motion into **across** and **along** the river. The current affects only the along part.
>
> **(a)** The time is $60/2.5 = 24\ \text{s}$. The current felt by the boat rises and then falls over that time, so the current-time graph is a triangle:
>
> $$
> \text{drift} = \tfrac12(24)(1.5) = 18\ \text{m}
> $$
>
> **(b)** The average current over the crossing is half the peak, $0.75\ \text{m/s}$, however long the crossing takes. The boat's upstream component must cancel it:
>
> $$
> 2.5\sin\theta = 0.75 \;\Rightarrow\; \sin\theta = 0.3 \;\Rightarrow\; \theta \approx 17.5^\circ
> $$
>
> The across component is $2.5\cos 17.5^\circ \approx 2.38\ \text{m/s}$, so the time is about $25.2\ \text{s}$. Aiming upstream spends some of the boat's speed, so the crossing takes longer.
>
> **(c)** No. The along-river rate is (current − $0.75$). It starts at $-0.75\ \text{m/s}$ and reaches zero at a quarter of the crossing time, about $6.3\ \text{s}$. The signed area is
>
> $$
> \tfrac12(6.3)(-0.75) \approx -2.4\ \text{m}
> $$
>
> The boat is about $2.4\ \text{m}$ **upstream** there. It returns to the straight-across line at midstream, swings $2.4\ \text{m}$ downstream, and comes back. The path is an S shape.
>
> **(d)** $(\text{m/s}) \times \text{m} = \text{m}^2/\text{s}$, which is not a distance. Drift is current multiplied by **time**, summed as the current changes.
>
> **Units used together:** components and triangles, signed area, a changing rate, and the dimension check.


# Kinematics: Describing Motion

## Frames, Position, and Displacement

## Frames, Position, and Displacement

### Advance Organizer

**Where this sits.** Mechanics is the study of how objects move and why. You are at the start of **kinematics**, which means *describing* motion without yet asking what causes it.

**The problem it solves.** Suppose a friend texts, "I'm at 6 metres." You cannot find them. Six metres from where, in which direction, and at what time? This unit gives you a way to make position numbers mean something, and to tell which numbers depend on your choices and which do not.

**Refresher (ch00.it06).** A vector is an arrow with a length and a direction, which you can write as signed components along axes, add tip-to-tail, and subtract to get the change arrow Δ.

You will learn three ideas:

1. **Reference frame**: the agreement that turns a location into numbers.
2. **Displacement and distance travelled**: two different answers to "how far?"
3. **Point-particle model**: when you may treat a whole object as one dot.

---

> [!question] Entry Prediction  
> A straight hallway runs west to east. A water fountain is 4 m east of a door.
>
> Ben measures positions from the **door**. Cara measures from the **fountain**. Both count eastward as positive.
>
> Ana starts 2 m east of the door, walks to 9 m east of the door, turns around, and stops 6 m east of the door.
>
> Which of these will Ben and Cara **disagree** about? Write down your choices before reading on.
>
> 1. The number for Ana's start
> 2. The number for Ana's finish
> 3. How far, and which way, her finish is from her start
> 4. The total metres she walked

> [!check]- Answer & Why  
> They disagree about **1 and 2** and agree about **3 and 4**.
>
> Items 1 and 2 are measured *from each person's zero*, so different zeros give different numbers. Items 3 and 4 are about Ana's start, finish and route. Moving a zero mark on a ruler does not move Ana or her footsteps.

---

### Intuition to Formalism (Concreteness Fading)

#### Worked Example 1: one walk, two rulers

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 220" width="100%" role="img" aria-label="Two rulers, one walk (svg_diagram)" fill="currentColor" font-family="sans-serif" font-size="13">  
<title>Two rulers, one walk (svg_diagram)</title>  
<text x="10" y="18" font-weight="bold">Two rulers, one walk (svg_diagram)</text>  
<line x1="210" y1="55" x2="552" y2="55" stroke="currentColor" stroke-width="2" />  
<polygon points="560,55 550,50 550,60" />  
<text x="385" y="47" text-anchor="middle">leg 1: +7 m</text>  
<line x1="560" y1="85" x2="418" y2="85" stroke="currentColor" stroke-width="2" />  
<polygon points="410,85 420,80 420,90" />  
<text x="485" y="78" text-anchor="middle">leg 2: −3 m</text>  
<line x1="210" y1="118" x2="400" y2="118" stroke="currentColor" stroke-width="4" stroke-dasharray="8 5" />  
<polygon points="410,118 398,111 398,125" />  
<text x="310" y="108" text-anchor="middle">displacement: +4 m</text>  
<line x1="100" y1="145" x2="625" y2="145" stroke="currentColor" />  
<path d="M110 140v10M160 140v10M210 140v10M260 140v10M310 140v10M360 140v10M410 140v10M460 140v10M510 140v10M560 140v10M610 140v10" stroke="currentColor" fill="none" />  
<text x="10" y="167">Ben (m)</text>  
<g text-anchor="middle"><text x="110" y="167">0</text><text x="160" y="167">1</text><text x="210" y="167">2</text><text x="260" y="167">3</text><text x="310" y="167">4</text><text x="360" y="167">5</text><text x="410" y="167">6</text><text x="460" y="167">7</text><text x="510" y="167">8</text><text x="560" y="167">9</text><text x="610" y="167">10</text></g>  
<text x="10" y="187">Cara (m)</text>  
<g text-anchor="middle"><text x="110" y="187">−4</text><text x="160" y="187">−3</text><text x="210" y="187">−2</text><text x="260" y="187">−1</text><text x="310" y="187">0</text><text x="360" y="187">1</text><text x="410" y="187">2</text><text x="460" y="187">3</text><text x="510" y="187">4</text><text x="560" y="187">5</text><text x="610" y="187">6</text></g>  
<text x="110" y="210" text-anchor="middle">door</text>  
<text x="310" y="210" text-anchor="middle">fountain</text>  
</svg>

**Step 1. Declare the frame before writing any position.** *Why:* a number like "2" has no meaning until you say what it is measured from and which way counts as positive.

- **Origin** (the zero point): the door for Ben, the fountain for Cara.
- **Axis** (the line you measure along): the hallway, called $x$.
- **Positive direction**: east.
- **Clock**: $t = 0$ when Ana starts walking.

**Step 2. Record the position at each key moment.** *Why:* the turnaround matters, because her direction changes there. Say she turns at $t = 7$ s and stops at $t = 10$ s.

| Moment | $t$ | Ben's $x$ | Cara's $x$ |
| --- | --- | --- | --- |
| Start | 0 s | +2 m | −2 m |
| Turnaround | 7 s | +9 m | +5 m |
| Finish | 10 s | +6 m | +2 m |

**Step 3. Compare finish with start.** *Why:* "change" always means final minus initial. The letter $i$ marks initial and $f$ marks final.

- Ben: $\Delta x = x_f - x_i = 6 - 2 = +4$ m
- Cara: $\Delta x = 2 - (-2) = +4$ m

**Step 4. Add up the ground covered.** *Why:* her feet covered both legs, and walking back does not un-walk anything. So add the *sizes* of the legs, ignoring their signs.

$$
\text{distance} = 7 + 3 = 10 \text{ m}
$$

#### Naming what you just did

A **reference frame** is your declared origin, axes, positive directions and clock. **Position** is where something is, as measured in that frame.

**Displacement** is the change in position, from start to finish. It has a direction.

**Distance travelled** is the total length of the route. It has no direction and is never negative.

We also drew Ana as a single location, ignoring her arms, legs and width. That is the **point-particle model**: replace an object with one dot that has a position but no size, shape or facing direction. A *model* is a deliberately simplified stand-in that keeps what your question needs.

#### Worked Example 2: the same idea on a flat floor

A delivery cart moves across a warehouse floor. It drives 6 m east, then 8 m north.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 420 380" width="70%" role="img" aria-label="Path and displacement on a floor (svg_diagram)" fill="currentColor" font-family="sans-serif" font-size="13">  
<title>Path and displacement on a floor (svg_diagram)</title>  
<line x1="60" y1="340" x2="395" y2="340" stroke="currentColor" />  
<line x1="60" y1="340" x2="60" y2="25" stroke="currentColor" />  
<text x="290" y="362">x, east (m)</text>  
<text x="66" y="22">y, north (m)</text>  
<text x="40" y="362">origin (0, 0)</text>  
<line x1="90" y1="280" x2="262" y2="280" stroke="currentColor" stroke-width="2" />  
<polygon points="270,280 260,275 260,285" />  
<line x1="270" y1="280" x2="270" y2="48" stroke="currentColor" stroke-width="2" />  
<polygon points="270,40 265,50 275,50" />  
<line x1="90" y1="280" x2="262" y2="51" stroke="currentColor" stroke-width="3" stroke-dasharray="8 5" />  
<polygon points="270,40 266,55 257,48" />  
<circle cx="90" cy="280" r="4" />  
<text x="90" y="299" text-anchor="middle">start (1, 2)</text>  
<text x="195" y="299" text-anchor="middle">6 m east</text>  
<text x="278" y="165">8 m north</text>  
<text x="180" y="140" text-anchor="end">displacement</text>  
<text x="278" y="36">finish (7, 10)</text>  
<text x="60" y="15" font-weight="bold">Path and displacement (svg_diagram)</text>  
</svg>

**Step 1. Frame.** Origin at the south-west corner, $+x$ east, $+y$ north, $t = 0$ at departure.

**Step 2. Positions as vectors.** A position is the arrow from the origin to the object, written $\vec r = (x, y)$. Here $\vec r_i = (1, 2)$ m and $\vec r_f = (7, 10)$ m.

**Step 3. Displacement.** Subtract component by component, because east-west and north-south changes are separate pieces of the arrow.

$$
\Delta\vec r = \vec r_f - \vec r_i = (7-1,\; 10-2) = (6, 8) \text{ m}
$$

**Step 4. Its length and direction.** The components are the two legs of a right triangle.

$$
|\Delta\vec r| = \sqrt{6^2 + 8^2} = 10 \text{ m}, \qquad \theta = \tan^{-1}\!\left(\tfrac{8}{6}\right) \approx 53^\circ \text{ north of east}
$$

The bars $|\;|$ mean "length of the arrow", also called its **magnitude**.

**Step 5. Distance.** Follow the route: $6 + 8 = 14$ m.

#### Faded Example: you finish the steps

A cleaning robot uses a frame with $+x$ east and $+y$ north. It starts at $(-3, 1)$ m, drives straight to $(5, 1)$ m, then straight to $(5, -5)$ m.

> [!question] Faded step A  
> The east-west change is done for you: $\Delta x = 5 - (-3) = +8$ m. Find $\Delta y$, then the magnitude of the displacement.

> [!check]- Answer & Why  
> $\Delta y = -5 - 1 = -6$ m. The minus sign says the robot ended further south than it began.
>
> $|\Delta\vec r| = \sqrt{8^2 + (-6)^2} = 10$ m. Squaring removes the sign because a length cannot be negative.

> [!question] Faded step B  
> Find the distance travelled. Then move the origin to the robot's starting point and recompute all three positions and $\Delta\vec r$.

> [!check]- Answer & Why  
> Distance is $8 + 6 = 14$ m, the sum of the two leg lengths.
>
> The new positions are $(0,0)$, $(8,0)$ and $(8,-6)$ m. So $\Delta\vec r = (8, -6)$ m, exactly as before. Every position shifted by the same amount, and subtraction removed that shift.

#### The abstract rule

Place a second origin at $\vec d$, as measured in the first frame, keeping the same axis directions. Every new position is $\vec r\,' = \vec r - \vec d$. Then:

$$
\Delta\vec r\,' = (\vec r_f - \vec d) - (\vec r_i - \vec d) = \vec r_f - \vec r_i = \Delta\vec r
$$

The $\vec d$ cancels. A quantity that stays the same when you change your description is called **invariant**. Displacement is invariant under a move of origin, and position is not.

```mermaid
flowchart TD
    F["Declare frame: origin, axes, positive directions, clock"] --> P["Positions at start and finish"]
    P -->|"subtract"| D["Displacement"]
    W["Route actually taken"] -->|"add every step length"| S["Distance travelled"]
    O["Move the origin"] -.->|"changes"| P
    O -.->|"leaves unchanged"| D
    O -.->|"leaves unchanged"| S
```

---

### First-Principles Mechanism & Misconceptions

#### Why the two "how far" answers differ

Picture the route chopped into many tiny steps, each a small arrow. You can total them in two ways:

- **Add the arrows** tip-to-tail. All the in-between points join up, leaving one arrow from start to finish. That is displacement.
- **Add the lengths** of the arrows. Nothing can cancel, because lengths are never negative. That is distance.

As a loop over the steps:

- new displacement = old displacement + step arrow
- new distance = old distance + step length

A straight line is the shortest route between two points, so distance is always at least $|\Delta\vec r|$. The two are equal only when every step points the same way.

#### Misconception 1: "Displacement is just the distance travelled"

> [!question] Predict  
> A runner completes exactly one lap of a 400 m track, finishing where she started. What is her distance travelled, and what is her displacement?

> [!check]- Answer & Why  
> **Refute:** distance is 400 m, but displacement is **zero**. Since $\vec r_f = \vec r_i$, the difference is $(0,0)$. If the two quantities were the same, this would require $400 = 0$.
>
> **Repair:** displacement compares only the two end positions. Distance keeps a running total along the route. Zero displacement does not mean "did not move".

#### Misconception 2: "A negative position means moving backwards"

> [!question] Predict  
> You stand at $x = -5$ m and walk 3 m in the $+x$ direction. Is your final position positive or negative? Is your displacement positive or negative?

> [!check]- Answer & Why  
> **Refute:** you finish at $x = -2$ m, a negative position. Yet $\Delta x = -2 - (-5) = +3$ m, which is positive. You walked forwards the whole time while your position stayed negative.
>
> **Repair:** the sign of $x$ says **which side of the origin you are on**. The sign of $\Delta x$ says **which way you ended up shifting**.

#### Boundary conditions: where these ideas stop working

**Origin independence** assumes the two origins stay fixed relative to each other during the motion. If one origin rides on a moving train and the other sits on the platform, the offset $\vec d$ changes between start and finish. It no longer cancels, and the two observers get different displacements.

**The particle model** works when size, shape and turning do not affect the answer you need. It fails when they do. The test is to ask, "Would my answer change depending on which part of the object I tracked, or how it was turned?"

**Classical mechanics**, the whole framework of this course, is extremely accurate for everyday objects. It fails for motion near the speed of light, where *relativity* is needed, and at the scale of atoms, where *quantum mechanics* is needed.

---

### Contrasting Cases

#### Same hallway, different routes

All positions use Ben's frame (origin at the door, east positive).

| Case | Route ($x$ in m) | Distance | $\Delta x$ | What to notice |
| --- | --- | --- | --- | --- |
| One way east | 2 → 9 | 7 m | +7 m | Sizes match |
| Partial return | 2 → 9 → 6 | 10 m | +4 m | Reversal separates them |
| Out and back | 2 → 9 → 2 | 14 m | 0 m | Large distance, zero displacement |
| One way west | 9 → 2 | 7 m | −7 m | Sign carries direction |

#### Same walk, different frame choices

This is Ana's walk (2 → 9 → 6 in Ben's frame) with one choice changed at a time.

| Change | Positions | $\Delta x$ | Distance | Elapsed time |
| --- | --- | --- | --- | --- |
| Ben's original | 2, 9, 6 | +4 m | 10 m | 10 s |
| Move origin to fountain | −2, 5, 2 | +4 m | 10 m | 10 s |
| Make **west** positive | −2, −9, −6 | **−4 m** | 10 m | 10 s |
| Start clock 60 s earlier | 2, 9, 6 | +4 m | 10 m | 10 s |

Flipping the positive direction changes the sign of $\Delta x$, but not the physical fact: −4 m with west positive still means "4 m east". Resetting the clock changes the readings (60, 67 and 70 s) but not the elapsed time $\Delta t = t_f - t_i$.

#### Particle or not?

| Question | Particle model? | Reason |
| --- | --- | --- |
| Example: how far does a 12 m bus get on a 50 km trip? | Yes | 12 m is tiny compared with 50 km |
| Example: what path does Earth follow around the Sun in a year? | Yes | Earth spins, but the spin does not affect this answer |
| **Non-example:** will that bus fit in a 13 m parking bay at an angle? | No | Length, width and orientation decide it |
| **Non-example:** how does a point on a spinning wheel's rim move while the axle stays still? | No | One dot at the centre would report no motion at all |

---

### Exit Check (Unassisted Production)

Answer each one on paper before opening its key.

> [!question] 1. Mechanism recall  
> Without looking back, show with symbols why moving the origin leaves displacement unchanged. State the condition this relies on.

> [!check]- Answer & Why  
> With the new origin at $\vec d$, each position becomes $\vec r - \vec d$. Then $(\vec r_f - \vec d) - (\vec r_i - \vec d) = \vec r_f - \vec r_i$.
>
> The shift appears in both positions and cancels on subtraction. This needs $\vec d$ to be the **same at start and finish**, so the two origins must not move relative to each other.

> [!question] 2. Discrimination: particle or not?  
> For which of these is the particle model adequate?
>
> - (a) How far a cyclist is from home after a 20 km ride
> - (b) Whether a long ladder can be turned through a narrow corner
> - (c) How many somersaults a diver completes

> [!check]- Answer & Why  
> Only **(a)**. The bicycle's size is negligible next to 20 km.
>
> In (b) the ladder's length and angle are the whole question. In (c) you are counting turns, and a dot has no facing direction to turn.

> [!question] 3. Discrimination: two kinds of "how far"  
> A lift starts in a basement 6 m below ground level, rises to 9 m above ground level, then comes down to 3 m above. Declare a frame, then find the displacement and distance. Was the position ever negative while the lift was moving in the positive direction?

> [!check]- Answer & Why  
> One good frame: origin at ground level, $+y$ upward, $t = 0$ at departure. The positions are $-6$, $+9$ and $+3$ m.
>
> Displacement is $\Delta y = 3 - (-6) = +9$ m, meaning 9 m upward. Distance is $15 + 6 = 21$ m.
>
> Yes. During the first 6 m of the climb, $y$ was negative (below the origin) while $y$ was increasing. With a different origin your positions would differ, but +9 m and 21 m would not.

> [!question] 4. Novel transfer  
> Observer P records a rover moving from $x = +3$ m to $x = -5$ m. Observer Q uses the same positive direction and records its start as $x = +10$ m. Both origins are fixed. What does Q record for the finish, and where is Q's origin in P's frame?

> [!check]- Answer & Why  
> Displacement is shared: $\Delta x = -5 - 3 = -8$ m. So Q's finish is $10 + (-8) = +2$ m.
>
> For the origin, use $x_Q = x_P - d$. At the start, $10 = 3 - d$, so $d = -7$ m. Q's origin is at $x_P = -7$ m.
>
> Check the finish: $-5 - (-7) = 2$ m.

> [!question] 5. Spiral link: vectors as arrows  
> A drone flies $(+3, +4)$ m, then $(+5, -2)$ m, where the first number is east and the second is north. What third leg returns it to its start? After that leg, what are its total displacement and distance travelled?

> [!check]- Answer & Why  
> Tip-to-tail, the first two legs add to $(8, 2)$ m. To close the loop, the third leg must be the opposite arrow, $(-8, -2)$ m.
>
> Total displacement is $(0, 0)$ m. Distance adds the three lengths:
>
> $$
> \sqrt{3^2+4^2} + \sqrt{5^2+2^2} + \sqrt{8^2+2^2} \approx 5 + 5.39 + 8.25 \approx 18.6 \text{ m}
> $$
>
> You add *components* to get displacement and *lengths* to get distance.

---

### Retention Anchors

**Primitives**

- **Frame:** origin, axes, positive directions, clock. Declare it first.
- **Position** $\vec r$: the arrow from the origin to the object.
- **Displacement** $\Delta\vec r = \vec r_f - \vec r_i$: final minus initial.
- **Distance travelled:** the sum of all step lengths along the route.
- **Particle:** an object treated as one dot.

**Causal edges**

- Choosing a frame → positions get numbers.
- Subtracting two positions → a fixed origin shift cancels.
- Route bends or reverses → distance exceeds $|\Delta\vec r|$.
- Size, shape or turning affects the answer → the particle model fails.

**Refuted**

- "Displacement equals distance." One lap gives 0 m versus 400 m.
- "Negative position means moving backwards." Walking from −5 m to −2 m is motion in the $+x$ direction.

## Velocity and Acceleration as Rates of Change

## Velocity and Acceleration as Rates of Change

### Advance Organizer

**Where this fits.** In `ch01.it01` you built the stage for describing motion: a reference frame (an origin, an axis with a positive direction, and a clock), a *position* $x$ measured along it, and *displacement* $\Delta x = x_{\text{final}} - x_{\text{initial}}$, a signed change in position. In `ch00.it03` you learned that a rate of change is a slope, and in `ch00.it04` that accumulated change is signed area under a rate graph.

**The problem this unit solves.** A table of positions tells you *where* something was. It does not tell you *how fast* it was moving, or *how that speed was itself changing*. This unit gives you two precise quantities for those two questions, and a stacked three-graph picture that connects them. Later chapters ask *why* motion changes. Before that, you need an exact language for *how* it changes.

**Terms we will use (all built here):**

- **Velocity:** how fast position changes, with a sign for direction along the axis. Its unit is m/s ("metres per second").
- **Acceleration:** how fast *velocity* changes. Its unit is (m/s)/s, written $\text{m/s}^2$ ("metres per second, per second").
- **Speed:** velocity with the sign dropped (the size only).

> [!question] Entry Prediction  
> A cart is shoved up a long, gentle ramp. Take "up the ramp" as the positive $x$ direction. It rolls up, stops for an *instant* at its highest point, then rolls back down. At that exact instant of being stopped, is its acceleration **zero**, **positive**, or **negative**? Commit to an answer and a one-line reason before reading on.

> [!check]- Answer & Why  
> It is **negative** (about $-2\ \text{m/s}^2$ in the data below), not zero. At the top, the *velocity* is zero, but it is not *staying* zero. It is passing through zero on its way from positive (rising) to negative (descending). Acceleration measures how fast velocity is changing, and velocity is changing the whole time. "Velocity is zero" and "acceleration is zero" are two different statements about two different quantities.

### Intuition to Formalism (Concreteness Fading)

#### Stage 1 — Concrete: the cart's logbook

A sensor logs the cart's position once per second. Positive $x$ is up the ramp, and $x = 0$ is where the cart was shoved.

| $t$ (s) | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $x$ (m) | 0 | 7 | 12 | 15 | 16 | 15 | 12 | 7 | 0 |

Read the table as a story. The cart gains 7 m in the first second but only 1 m in the fourth, so it is slowing. Between $t=4$ and $t=5$ it loses 1 m (it is now coming *back*), and it loses 7 m in the last second, so it is speeding up on the return.

#### Stage 2 — Representational: three stacked graphs

The same trip is drawn below three times, sharing one clock. The vertical dashed line marks $t = 4$ s, so you can read all three graphs at the same moment.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 505" role="img" font-family="sans-serif" font-size="12" fill="currentColor">  
<title>(svg_diagram) Linked x–t, v–t and a–t graphs for the cart: position rises then falls, velocity falls steadily through zero, acceleration stays constant and negative</title>  
<g stroke="currentColor" fill="none" stroke-width="1.5">  
<line x1="60" y1="30" x2="60" y2="150" /><line x1="60" y1="150" x2="480" y2="150" />  
<line x1="60" y1="235" x2="60" y2="365" /><line x1="60" y1="300" x2="480" y2="300" />  
<line x1="60" y1="405" x2="60" y2="475" /><line x1="60" y1="430" x2="480" y2="430" />  
</g>  
<line x1="270" y1="20" x2="270" y2="480" stroke="currentColor" stroke-dasharray="4 4" stroke-width="1" />  
<polyline fill="none" stroke="`#2a6fdb`" stroke-width="2.5" points="60,150 112.5,97.5 165,60 217.5,37.5 270,30 322.5,37.5 375,60 427.5,97.5 480,150" />  
<line x1="60" y1="240" x2="480" y2="360" stroke="`#d9531e`" stroke-width="2.5" />  
<line x1="60" y1="460" x2="480" y2="460" stroke="`#2a8a4a`" stroke-width="2.5" />  
<text x="8" y="25">x (m)</text><text x="68" y="45">peak: 16 m</text>  
<text x="8" y="240">v (m/s)</text><text x="68" y="252">+8</text><text x="440" y="352">−8</text>  
<text x="278" y="292">v = 0 at t = 4 s</text>  
<text x="8" y="408">a (m/s²)</text><text x="278" y="452">a = −2, never zero</text>  
<text x="66" y="445">0</text>  
<text x="56" y="495">0</text><text x="266" y="495">4</text><text x="476" y="495">8</text><text x="495" y="495">t (s)</text>  
</svg>

Notice that the position graph is a hill, the velocity graph is a straight sloping line that crosses zero at the hilltop, and the acceleration graph is flat but *below* the axis.

### Stage 3 — Abstract: the invariant rules

Over a time window from $t_1$ to $t_2$:

$$
v_{\text{avg}} = \frac{\Delta x}{\Delta t}, \qquad a_{\text{avg}} = \frac{\Delta v}{\Delta t}
$$

These are the "average rate = Δquantity ÷ Δtime" rule from `ch00.it03`, applied twice. **Instantaneous** velocity is the slope of the $x$–$t$ graph at one moment, found by shrinking the window until the curve looks straight. **Instantaneous** acceleration is the same move one level up, on the $v$–$t$ graph.

```mermaid
graph LR
  X["x–t graph<br/>position"] -->|"slope: ÷ Δt"| V["v–t graph<br/>velocity"]
  V -->|"slope: ÷ Δt"| A["a–t graph<br/>acceleration"]
  A -->|"signed area: × Δt"| V
  V -->|"signed area: × Δt"| X
```

Slope takes you *down* the chain, and signed area takes you back *up*. Both are the reverse-operation pair from `ch00.it04`.

#### Worked Example: the cart, turned into all three graphs

**Step 1: velocity from position (slope direction).** Take each 1 s window of the table and divide the change in $x$ by 1 s.

| window (s) | 0–1 | 1–2 | 2–3 | 3–4 | 4–5 | 5–6 | 6–7 | 7–8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $\Delta x$ (m) | +7 | +5 | +3 | +1 | −1 | −3 | −5 | −7 |
| $v_{\text{avg}}$ (m/s) | +7 | +5 | +3 | +1 | −1 | −3 | −5 | −7 |

*Why:* with $\Delta t = 1$ s the division changes nothing numerically, but the *unit* becomes m/s. Each value is the velocity of the window's midpoint (0.5 s, 1.5 s, …), since an average best describes the middle of its window.

**Step 2: acceleration from velocity (slope again).** Between consecutive midpoints, $v$ changes by $5-7 = -2$, then $3-5 = -2$, and so on, always $-2$ m/s every 1 s. So $a = \dfrac{-2\ \text{m/s}}{1\ \text{s}} = -2\ \text{m/s}^2$ throughout. *Why:* acceleration is defined as the rate of change of velocity, so we subtract velocities and divide by the time between them.

**Step 3: zoom in to confirm.** A finer sensor gives $x(3.9) = 15.99$ m and $x(4.1) = 15.99$ m. The slope across this short 0.2 s window is $\dfrac{0}{0.2} = 0$, so $v(4) = 0$ m/s. *Why:* a shorter window hugs the curve more tightly, so the average approaches the instantaneous value.

**Step 4: area direction (reverse check).** Along the $a$–$t$ graph, the signed area is $(-2\ \text{m/s}^2)(8\ \text{s}) = -16\ \text{m/s}$. That is the total change in velocity, from $+8$ m/s at $t=0$ to $-8$ m/s at $t=8$ s. For position, add the 1 s strips under the $v$–$t$ graph: $7+5+3+1 = +16$ m going up and $-1-3-5-7 = -16$ m coming down, for a net $0$ m, matching $x(8) - x(0) = 0$. *Why:* signed area accumulates the rate, and each strip's area is rate × time, which has the unit of the quantity below it.

### First-Principles Mechanism & Misconceptions

**Mechanism.** Velocity is a *signed* rate. Its sign tells you the direction along your axis, and its size tells you how quickly position changes. Acceleration is a signed rate of the *velocity*. A positive $a$ means $v$ is moving toward more positive values, and a negative $a$ means toward more negative values. The sign of $a$ describes the direction of the *change in $v$*, not whether the object is "slowing."

**What decides speeding up or slowing down:** compare the signs of $v$ and $a$.

- **Same sign** → the velocity arrow is getting longer → **speeding up**.
- **Opposite signs** → the velocity arrow is getting shorter → **slowing down**.

#### Misconception 1: "Negative acceleration always means slowing down"

> [!question] Predict  
> In the cart's logbook, look at the window $t = 6$ to $7$ s: $v = -5$ m/s and $a = -2\ \text{m/s}^2$. Is the cart speeding up or slowing down?

> [!check]- Answer & Why  
> **Speeding up.** Its speed rises from 4 m/s to 6 m/s across this stretch, since the velocity is more negative at the end. Both $v$ and $a$ are negative (same sign), so $a$ pushes $v$ further in the direction it already points.

**Refute.** The same $a = -2\ \text{m/s}^2$ gave *slowing down* during the first four seconds (when $v>0$) and *speeding up* in the last four (when $v<0$). The sign of $a$ alone cannot decide the outcome.

**Repair.** Use the two-sign rule above. "Negative" is a *direction* on your axis, not a verdict on speed.

#### Misconception 2: "Faster means larger acceleration"

> [!question] Predict  
> A jet cruises in a perfectly straight line at a constant 250 m/s. A cart on a track sits at rest at the instant it starts to move, and in the next second its velocity grows to 2 m/s. Which one has the larger acceleration?

> [!check]- Answer & Why  
> **The cart**: $a = \dfrac{2\ \text{m/s}}{1\ \text{s}} = 2\ \text{m/s}^2$, while the jet has $a = 0$ because its velocity is not changing at all. Acceleration compares velocity *now* with velocity *a moment later*, not how big the velocity is.

**Repair.** Velocity answers "how fast is the position changing?" and acceleration answers "how fast is the velocity changing?" Neither implies the other.

**Boundary conditions.**

- Everything here is **one-axis (straight-line) motion**. Signs stand in for direction.
- **Averages over long windows hide reversals.** The cart's *whole-trip* average velocity is $\dfrac{0\ \text{m}}{8\ \text{s}} = 0$, even though it reached 8 m/s. Use windows short enough that the motion doesn't reverse or change character inside them.
- Zooming in only works for smooth motion. A sudden jump in velocity has no single well-defined slope at the jump itself.

### Contrasting Cases

| Case | $v$ | $a$ | Sign comparison | What happens |
| --- | --- | --- | --- | --- |
| A. Jet cruising straight | $+250$ m/s | $0$ | (no change) | Fast, **zero** acceleration |
| B. Cart at the top ($t=4$ s) | $0$ | $-2\ \text{m/s}^2$ | $v$ crossing zero | Stopped for an instant, **still accelerating** |
| C. Cart rising ($t=1.5$ s) | $+5$ m/s | $-2\ \text{m/s}^2$ | opposite | Slowing down |
| D. Cart returning ($t=6.5$ s) | $-5$ m/s | $-2\ \text{m/s}^2$ | same | Speeding up |
| E. Cyclist leaving a stop | $+0.5$ m/s | $+0.5\ \text{m/s}^2$ | same | Speeding up (see Faded Example) |
| **Non-example:** "the car is going fast" | large $\lvert v\rvert$ | unknown | none | Describes speed, **says nothing** about $a$ |

**What varies and what stays fixed.** Cases B, C and D share *the same* $a$, yet they differ in what the motion looks like. Cases A and B show that "fast" and "accelerating" can separate in *both* directions: A is fast with no acceleration, B is stationary with acceleration. The two-sign rule explains C versus D, and the non-example reminds you that a phrase like "going fast" never answers an acceleration question.

#### Faded Example: a cyclist pulling away

A cyclist starts at rest on a straight path, with east as positive. Positions are logged every 2 s:

| $t$ (s) | 0 | 2 | 4 | 6 |
| --- | --- | --- | --- | --- |
| $x$ (m) | 0 | 1 | 4 | 9 |

**Step 1 (given).** $\Delta x$ per 2 s window: $1,\ 3,\ 5$ m. So $v_{\text{avg}} = 0.5,\ 1.5,\ 2.5$ m/s at midpoints $t = 1,\ 3,\ 5$ s.

> [!question] Step 2  
> Find the acceleration between the first two midpoints. Watch the time gap: it is *not* 1 s.

> [!check]- Answer & Why  
> $a = \dfrac{1.5 - 0.5\ \text{m/s}}{3 - 1\ \text{s}} = \dfrac{1.0}{2} = 0.5\ \text{m/s}^2$. The midpoints are 2 s apart, so we divide by 2 s. The next pair gives $\dfrac{2.5-1.5}{2} = 0.5\ \text{m/s}^2$ also, so $a$ is steady.

> [!question] Step 3  
> Is the cyclist speeding up or slowing down? Use the sign rule, then say what the $v$–$t$ graph looks like.

> [!check]- Answer & Why  
> $v>0$ and $a>0$ (same sign) → **speeding up**. The $v$–$t$ graph is a straight line sloping upward, with a slope of $0.5\ \text{m/s}^2$.

> [!question] Step 4  
> If $a$ stays $0.5\ \text{m/s}^2$, what is the velocity 2 s after the last midpoint ($t=7$ s)? Use signed area under the $a$–$t$ graph.

> [!check]- Answer & Why  
> Area $= 0.5\ \text{m/s}^2 \times 2\ \text{s} = 1.0$ m/s of velocity change, so $v = 2.5 + 1.0 = 3.5$ m/s. The area under a rate graph is the accumulated change in the quantity it measures.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In your own words: (a) why is the *slope* of an $x$–$t$ graph a velocity? (b) Why is the unit of acceleration $\text{m/s}^2$, and what does "$2\ \text{m/s}^2$" mean in plain language?

> [!check]- Answer & Why  
> (a) Slope is "rise ÷ run." On an $x$–$t$ graph, the rise is a change in position (m) and the run is a change in time (s), so slope has the unit m/s and measures how fast position changes. (b) Acceleration is a change in velocity (m/s) divided by the time it took (s), giving (m/s)/s $=\text{m/s}^2$. "$2\ \text{m/s}^2$" means velocity grows by 2 m/s every second.

> [!question] 2. Discrimination  
> Using the two-sign rule, classify each case as speeding up, slowing down, or constant speed: (i) $v=+5$ m/s, $a=+2\ \text{m/s}^2$; (ii) $v=-5$ m/s, $a=-2\ \text{m/s}^2$; (iii) $v=-5$ m/s, $a=+2\ \text{m/s}^2$; (iv) $v=+5$ m/s, $a=0$.

> [!check]- Answer & Why  
> (i) speeding up (same sign). (ii) speeding up (same sign, despite $a<0$). (iii) **slowing down** (opposite signs, despite $a>0$). (iv) constant speed ($a=0$ means $v$ is not changing). Case (iii) shows that positive acceleration can mean slowing, the mirror image of Misconception 1.

> [!question] 3. Novel transfer  
> A skater glides along a straight rink, east positive. Her positions at $t = 0,\ 1,\ 2,\ 3$ s are $0,\ 2,\ 6,\ 12$ m. (a) Find $v_{\text{avg}}$ for each 1 s window. (b) Find her acceleration. (c) Is she speeding up or slowing down?

> [!check]- Answer & Why  
> (a) $\Delta x = 2,\ 4,\ 6$ m, so $v_{\text{avg}} = 2,\ 4,\ 6$ m/s. (b) Velocity rises 2 m/s each second, so $a = +2\ \text{m/s}^2$. (c) $v>0$ and $a>0$ (same sign), so speeding up. Each step is a slope: first of $x$–$t$, then of $v$–$t$.

> [!question] 4. Boundary check  
> A cart rolls from $x=0$ out to $x=10$ m and back to $x=0$ over 20 s. (a) What is its average velocity over the whole 20 s? (b) Does that mean it was never moving fast? (c) How would you detect the reversal?

> [!check]- Answer & Why  
> (a) $\Delta x = 0$, so $v_{\text{avg}} = 0$. (b) No: the long window averaged a positive stretch against a negative stretch, so they cancelled. (c) Use short windows (for example 1 s), where the average velocity changes sign at the turnaround. Long-window averages can hide a reversal, so instantaneous values need a short enough window.

> [!question] 5. Spiral link (accumulation as signed area)  
> A cart has $v=+2$ m/s at $t=0$. Its $a$–$t$ graph shows $a=+3\ \text{m/s}^2$ for 5 s. What is its velocity at $t=5$ s? Then say which direction of the slope/area pair you used and why it works.

> [!check]- Answer & Why  
> Signed area $=3\ \text{m/s}^2\times 5\ \text{s}=15$ m/s of velocity change, so $v = 2+15 = 17$ m/s. This is the *area* direction: acceleration is the rate of change of $v$, so accumulating (rate × time) over the window recovers the total change in $v$, the reverse of taking a slope.

### Retention Anchors

- **Primitives:** velocity $= \dfrac{\Delta x}{\Delta t}$ (m/s, signed); acceleration $= \dfrac{\Delta v}{\Delta t}$ ($\text{m/s}^2$, signed); speed $= |v|$.
- **Causal edges:** $x$–$t$ slope → $v$; $v$–$t$ slope → $a$; $a$–$t$ signed area → $\Delta v$; $v$–$t$ signed area → $\Delta x$. Slope and area are reverse operations.
- **Speeding up or slowing down:** same sign for $v$ and $a$ → speeding up; opposite signs → slowing down.
- **Refuted:** "negative $a$ means slowing" ($v<0$, $a<0$ speeds up); "faster means more acceleration" (a jet at constant velocity has $a=0$); "stopped means $a=0$" (the cart at the top has $v=0$ but $a=-2\ \text{m/s}^2$).
- **Boundary:** one axis only; long averages can hide reversals, so use short windows for instantaneous values.
- **Next:** `ch01.it03` rebuilds the case where $a$ is constant, using just these graphs.

## Constant Acceleration, Rebuilt from One Graph

## Constant Acceleration, Rebuilt from One Graph

### Advance Organizer

**Goal.** Rebuild the equations for steadily changing velocity from one sketch, then pick the right one for an unseen problem. You do not need to memorise a formula sheet.

**Two refreshers.**

- **Algebra moves:** you can square a number, undo a square with a square root (remembering both signs, $\pm$), and substitute one equation into another to remove an unknown.
- **Velocity and acceleration:** velocity $v$ is the slope of the position–time graph, and acceleration $a$ is the slope of the velocity–time (v–t) graph.

**When this procedure applies.** It applies when the acceleration is **constant**: the velocity changes by the same amount in every equal slice of time, so the v–t graph is one straight line. We treat the moving object as a point moving along a straight line.

**The five quantities.** Choose a positive direction and start a clock at the beginning of the motion you are studying.

| Symbol | Meaning | SI unit |
| --- | --- | --- |
| $v_0$ | velocity when the clock reads zero ("v-nought") | m/s |
| $v$ | velocity at the end of the interval | m/s |
| $a$ | constant acceleration | m/s² |
| $t$ | time elapsed since the clock started | s |
| $\Delta x$ | displacement: final position minus starting position | m |

> [!question] Entry Prediction  
> A cyclist speeds up steadily from 2 m/s to 10 m/s in 4 s.
>
> 1. How far does she travel: 8 m, 24 m or 40 m?
> 2. When she has covered **half that distance**, is her velocity below 6 m/s, exactly 6 m/s, or above 6 m/s?
>
> Commit to both answers before opening the key.

> [!check]- Answer & Why
>
> 1. **24 m.** 8 m assumes she stays at her slowest velocity, and 40 m assumes she stays at her fastest. A steady climb from 2 to 10 m/s averages 6 m/s, and $6 \times 4 = 24$ m.
> 2. **Above 6 m/s.** She reaches 6 m/s at half the *time* (2 s). In those 2 s she averages only 4 m/s and covers 8 m, which is short of 12 m. She reaches the 12 m mark later, when she is faster. Half the time is not half the distance.

---

### Conceptual Why + Worked Example

#### Start with numbers

A cart starts at 3 m/s and gains 2 m/s every second.

| Time (s) | 0 | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- | --- |
| Velocity (m/s) | 3 | 5 | 7 | 9 | 11 |

Cut the motion into 1 s strips. Each strip has a straight top, so its area is exactly the average of its two end heights times 1 s: $4 + 6 + 8 + 10 = 28$ m.

#### Now draw it

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 540 290" role="img" aria-label="Velocity-time line split into a rectangle and a triangle (svg_diagram)" style="max-width:100%;height:auto">  
<title>Velocity-time line split into a rectangle and a triangle (svg_diagram)</title>  
<rect x="60" y="196" width="360" height="54" fill="`#4a90d9`" fill-opacity="0.25" />  
<polygon points="60,196 420,196 420,52" fill="`#e0912f`" fill-opacity="0.3" />  
<line x1="60" y1="250" x2="465" y2="250" stroke="currentColor" stroke-width="1.5" />  
<line x1="60" y1="250" x2="60" y2="30" stroke="currentColor" stroke-width="1.5" />  
<line x1="60" y1="196" x2="420" y2="52" stroke="currentColor" stroke-width="3" />  
<line x1="60" y1="196" x2="420" y2="196" stroke="currentColor" stroke-dasharray="5 4" />  
<line x1="60" y1="52" x2="420" y2="52" stroke="currentColor" stroke-dasharray="5 4" />  
<line x1="420" y1="250" x2="420" y2="52" stroke="currentColor" />  
<g fill="currentColor" font-size="13" font-family="sans-serif">  
<text x="60" y="20" text-anchor="middle">v (m/s)</text>  
<text x="472" y="254">t (s)</text>  
<text x="52" y="200" text-anchor="end">v₀ = 3</text>  
<text x="52" y="56" text-anchor="end">v = 11</text>  
<text x="60" y="268" text-anchor="middle">0</text>  
<text x="150" y="268" text-anchor="middle">1</text>  
<text x="240" y="268" text-anchor="middle">2</text>  
<text x="330" y="268" text-anchor="middle">3</text>  
<text x="420" y="268" text-anchor="middle">4</text>  
<text x="240" y="228" text-anchor="middle">rectangle: 3 × 4 = 12 m</text>  
<text x="325" y="170" text-anchor="middle">triangle: ½ × 4 × 8 = 16 m</text>  
<text x="175" y="118" text-anchor="middle">slope = a = 2 m/s²</text>  
<text x="430" y="128">rise = a·t = 8</text>  
</g>  
</svg>

The whole shape is a **trapezium** (a four-sided shape with one pair of parallel sides, also called a trapezoid). Here the parallel sides are the two vertical edges, of heights $v_0$ and $v$.

#### Relation 1: read the slope

Slope is rise divided by run, so $a = \dfrac{v - v_0}{t}$. Multiply by $t$ and add $v_0$:

$$
v = v_0 + at
$$

**Why it works:** you start with $v_0$, and every second adds another $a$. Check: $3 + 2 \times 4 = 11$ m/s.

#### Relation 2: measure the area

The area under a v–t line is the displacement, because each thin strip is (velocity) × (small time). The trapezium is as wide as $t$, and its average height is halfway between its ends:

$$
\Delta x = \frac{v_0 + v}{2}\,t
$$

**Why halfway:** the part of the line above the middle height exactly fills the gap below it.

You can also add the rectangle $v_0 t$ to the triangle $\tfrac12 \times t \times at$:

$$
\Delta x = v_0 t + \tfrac12 a t^2
$$

Both are the same area. Check: $\frac{3 + 11}{2} \times 4 = 28$ m, and $12 + 16 = 28$ m.

#### Relation 3: remove the clock

Sometimes you neither know the time nor need it. Relation 1 gives $t = \dfrac{v - v_0}{a}$ (when $a \neq 0$). Substitute this into Relation 2:

$$
\Delta x = \frac{(v + v_0)}{2}\cdot\frac{(v - v_0)}{a}
$$

Multiply out the top: $(v + v_0)(v - v_0) = v^2 - v v_0 + v_0 v - v_0^2 = v^2 - v_0^2$. The middle terms cancel, so:

$$
v^2 = v_0^2 + 2a\,\Delta x
$$

Check: $11^2 = 121$, and $3^2 + 2 \times 2 \times 28 = 121$.

> [!question] Close the loop  
> For the cyclist ($v_0 = 2$ m/s, $a = 2$ m/s², moving forward), what is her velocity at 12 m?

> [!check]- Answer & Why  
> $v^2 = 2^2 + 2 \times 2 \times 12 = 52$, so $v \approx 7.2$ m/s. We take the positive root because she is moving in the positive direction. It is above 6 m/s, as the graph argument predicted.

#### Choosing a relation

Each relation leaves one quantity out. Pick the one that leaves out what you neither know nor want.

```mermaid
flowchart TD
    A{"Is a constant for the whole interval?"}
    A -->|"No, it jumps between steady values"| B["Split into stages and treat each one"]
    B --> A
    A -->|"No, it keeps changing"| C["Use the area under the actual v-t graph"]
    A -->|"Yes"| D["List knowns and wanted: v0, v, a, t, Δx"]
    D --> E{"Which quantity is the spare?"}
    E -->|"Δx"| F["v = v0 + at"]
    E -->|"a"| G["Δx = (v0 + v)t / 2"]
    E -->|"t"| H["v² = v0² + 2aΔx"]
    E -->|"v, and t is known"| I["Δx = v0 t + at² / 2"]
    E -->|"v, but t is wanted"| J["First find v from v² relation, then t from v = v0 + at"]
```

The last branch matters. Solving $\Delta x = v_0 t + \tfrac12 a t^2$ for $t$ gives a **quadratic** (the unknown appears both squared and unsquared). Two simple solves avoid it.

#### Worked example: finding an unknown time

*A motorcycle moving at 6 m/s speeds up at a constant 2 m/s² over the next 40 m. How long does this take?*

| Step | Work | Why this step |
| --- | --- | --- |
| 1. Set the frame | Forward is positive; clock and position start at zero where the speeding up begins | Signs and $t$ have no meaning without this |
| 2. List | $v_0 = 6$, $a = 2$, $\Delta x = 40$; want $t$; $v$ unknown | Three knowns are enough |
| 3. Choose | $t$ is wanted but sits squared in the direct route, so find $v$ first | Avoids $40 = 6t + t^2$ |
| 4. First solve | $v^2 = 36 + 2(2)(40) = 196$, so $v = \pm 14$ | Squaring hides the sign |
| 5. Pick the sign | $v = +14$ m/s | It started forward and only gained forward velocity |
| 6. Second solve | $t = \dfrac{14 - 6}{2} = 4$ s | Velocity gained divided by gain per second |
| 7. Check by area | $\dfrac{6 + 14}{2} \times 4 = 40$ m ✓ | An independent relation recovers the given distance |

---

### Faded Example

> [!question] Fill the blanks  
> A car moving at 20 m/s brakes with a steady acceleration of size 4 m/s². How long does it take to travel the next 42 m?
>
> 1. Forward is positive, so $a =$ ______ m/s². (Why that sign?)
> 2. Known: $v_0 = 20$, $\Delta x = 42$. Wanted: $t$. First find ______ using the relation ______.
> 3. $v^2 =$ ______, so $v = \pm$ ______.
> 4. The physical choice is $v =$ ______ because ______.
> 5. $t =$ ______ s.
> 6. Check with the trapezium area: ______.

> [!check]- Answer & Why
>
> 1. $a = -4$. The acceleration points opposite to the forward velocity, so the car slows.
> 2. Find $v$ using $v^2 = v_0^2 + 2a\,\Delta x$, which does not contain $t$.
> 3. $v^2 = 400 + 2(-4)(42) = 64$, so $v = \pm 8$.
> 4. $v = +8$ m/s. A braking car slows toward a stop and has not reversed.
> 5. $t = \dfrac{8 - 20}{-4} = 3$ s.
> 6. $\dfrac{20 + 8}{2} \times 3 = 42$ m ✓.
>
> **About the other root:** $v = -8$ gives $t = 7$ s. It describes an object that keeps the same acceleration, stops, reverses and passes the 42 m mark again. A braking car does not do that: at 5 s it stops and its acceleration is no longer $-4$ m/s².

---

### Boundary Conditions & Failure Modes

#### Misconception 1: "These equations fit any motion"

A tricycle starts from rest, speeds up for 5 s to 10 m/s, holds that velocity for 10 s, then slows to rest in 5 s.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 195" role="img" aria-label="Stop-and-go velocity-time graph in three stages (svg_diagram)" style="max-width:100%;height:auto">  
<title>Stop-and-go velocity-time graph in three stages (svg_diagram)</title>  
<polygon points="60,150 160,50 360,50 460,150" fill="`#4a90d9`" fill-opacity="0.25" stroke="currentColor" stroke-width="2" />  
<line x1="160" y1="50" x2="160" y2="150" stroke="currentColor" stroke-dasharray="5 4" />  
<line x1="360" y1="50" x2="360" y2="150" stroke="currentColor" stroke-dasharray="5 4" />  
<line x1="60" y1="150" x2="490" y2="150" stroke="currentColor" />  
<line x1="60" y1="150" x2="60" y2="30" stroke="currentColor" />  
<g fill="currentColor" font-size="13" font-family="sans-serif">  
<text x="60" y="20" text-anchor="middle">v (m/s)</text>  
<text x="52" y="54" text-anchor="end">10</text>  
<text x="60" y="168" text-anchor="middle">0</text>  
<text x="160" y="168" text-anchor="middle">5</text>  
<text x="360" y="168" text-anchor="middle">15</text>  
<text x="460" y="168" text-anchor="middle">20 s</text>  
<text x="127" y="130" text-anchor="middle">25 m</text>  
<text x="260" y="105" text-anchor="middle">100 m</text>  
<text x="393" y="130" text-anchor="middle">25 m</text>  
</g>  
</svg>

> [!question] Test the shortcut  
> Someone uses $v_0 = 0$, $v = 0$, $t = 20$ s in $\Delta x = \frac{v_0 + v}{2}t$. What do they get, and what does the graph say?

> [!check]- Answer & Why  
> The shortcut gives **0 m**. The graph area gives $25 + 100 + 25 =$ **150 m**. The shortcut assumes one straight line from the first velocity to the last, which here runs flat along zero. The acceleration was $+2$, then $0$, then $-2$ m/s², so each stage needs its own calculation.

#### Misconception 2: "Average velocity is always $(v_0 + v)/2$"

Here is a velocity that does **not** change steadily.

| Time (s) | 0 | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- | --- |
| Actual velocity (m/s) | 0 | 1 | 4 | 9 | 16 |
| Straight line between the ends | 0 | 4 | 8 | 12 | 16 |

> [!question] Is the average 8 m/s?  
> Estimate the displacement using 1 s strips, then divide by 4 s.

> [!check]- Answer & Why  
> **No.** The strips give $0.5 + 2.5 + 6.5 + 12.5 = 22$ m, an average of about 5.5 m/s. Thinner strips settle near 21.3 m, or about 5.3 m/s. The curve stays below the straight line between the ends, so it encloses less area. The halfway rule is guaranteed only when the v–t graph is straight.

#### Other places to stop and think

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| A braking object reaches $v = 0$ and stays stopped | The equations carry on and predict backward motion | Find the stopping time first and end the stage there |
| An object really does reverse with the same $a$ | $\Delta x$ is displacement, which can be less than distance travelled | Split at $v = 0$ to total the distance |
| $v^2$ comes out negative | No real velocity exists | The object never reaches that position under this acceleration |
| $a = 0$ | You cannot divide by $a$ | Use $\Delta x = v_0 t$ |
| Several stages | Each clock and displacement restarts | The final velocity of one stage is $v_0$ for the next; add the displacements |

---

### Exit Check (Unassisted Problem & Transfer)

Close the notes. For each problem, sketch the v–t graph first.

> [!question] A. Unassisted  
> A tram passes a signpost at 5 m/s and speeds up at a constant 1.5 m/s². How long does it take to reach a second post 32 m ahead, and how fast is it going there?

> [!check]- Answer & Why  
> Find $v$ first, because going straight for $t$ would give a quadratic.  
> $v^2 = 25 + 2(1.5)(32) = 121$, so $v = +11$ m/s (still moving forward).  
> $t = \dfrac{11 - 5}{1.5} = 4$ s.  
> Check: $\dfrac{5 + 11}{2} \times 4 = 32$ m ✓.

> [!question] B. Transfer: two stages  
> A driver moving at 18 m/s sees a stalled truck 40 m ahead. For 0.8 s she has not yet touched the brake, so the velocity stays the same. She then brakes at a constant $-5$ m/s². Does she stop in time? If not, how fast is she going at impact?

> [!check]- Answer & Why  
> **Stage 1** ($a = 0$): $\Delta x = 18 \times 0.8 = 14.4$ m, leaving $25.6$ m.  
> **Stage 2** ($a = -5$): stopping needs $0 = 18^2 + 2(-5)\Delta x$, so $\Delta x = 32.4$ m. That exceeds 25.6 m, so **she hits the truck**.  
> At 25.6 m of braking: $v^2 = 324 - 10(25.6) = 68$, so $v \approx 8.2$ m/s.  
> The stages must be separate because $a$ changes when the brake is applied.

> [!question] C. Transfer: not about motion  
> Water flows into an empty drum. The flow rate starts at 2 litres per second and increases steadily by 0.5 litres per second, every second. How long until the drum holds 96 litres?

> [!check]- Answer & Why  
> The structure is identical: flow rate plays the role of $v$, its steady rate of increase plays the role of $a$, and volume (the area under the rate graph) plays the role of $\Delta x$.  
> Final rate: $q^2 = 2^2 + 2(0.5)(96) = 100$, so $q = 10$ L/s.  
> Time: $t = \dfrac{10 - 2}{0.5} = 16$ s.  
> Check: $\dfrac{2 + 10}{2} \times 16 = 96$ L ✓. The relations come from the geometry of a straight rate line, so they work for any steadily changing rate.

---

### Retention Anchors

**Rebuild in three moves:** draw one straight v–t line, then take its **slope** ($v = v_0 + at$), take its **area** (trapezium), and **remove $t$** ($v^2 = v_0^2 + 2a\,\Delta x$).

| Trigger | Action |
| --- | --- |
| "Steadily", "uniformly", "constant acceleration" | These relations apply |
| Distance given, time wanted, final velocity unknown | Find $v$ first, then $t$ |
| "Then brakes", "then cruises", "after a delay" | Split into stages |
| Curved v–t graph | Use the area under the curve |

**Invariants.**

- Within one stage, $a$ is the same at every instant.
- Displacement is the signed area under the v–t line.
- From rest, doubling the time gives four times the displacement. At the same braking acceleration, doubling the speed gives four times the stopping distance.

**Error traps.**

- Giving $a$ a positive sign automatically when the object is slowing while moving in the positive direction.
- Taking the positive square root without checking the direction of motion.
- Using one equation across a change in acceleration.
- Running a braking calculation past the moment the object stops.

## Free Fall

## Free Fall

### Advance Organizer

**Where you are.** This is Chapter 1, Kinematics, which describes *how* things move and leaves *why* for later. You apply your constant-acceleration tools to the most common real case: something dropped or thrown straight up or down.

**Refresher.** With constant acceleration, the velocity–time ($v$–$t$) graph is a straight line, so $v = v_0 + at$, the displacement is the trapezium-shaped area under that line, and removing $t$ gives $v^2 = v_0^2 + 2a\,\Delta y$.

**Problem solved.** You will find how high a thrown object goes, when it lands, and how fast it is moving, all from one set of equations.

**Words for this unit**

| Term | Plain meaning |
| --- | --- |
| **Free fall** | Motion after release when Earth's gravity is the only influence counted, even while the object is still going up |
| **Apex** | The highest point of the flight |
| **Air resistance** (or **drag**) | The way air hinders an object moving through it |
| **Idealisation** | A deliberate simplification that leaves out a small effect |

> [!question] Entry Prediction  
> A ball is thrown straight up. At the apex it is momentarily not moving.
>
> 1. What is its acceleration at that instant: zero, $9.8\ \text{m/s}^2$ downward, or something else?
> 2. A $1\ \text{kg}$ steel ball and a $5\ \text{kg}$ steel ball are dropped together from $2\ \text{m}$. Which lands first?
>
> Write down an answer **and a reason** before opening.

> [!check]- Answer & Why
>
> 1. **$9.8\ \text{m/s}^2$ downward.** Acceleration measures how fast velocity is *changing*, not how big the velocity is. At the apex the velocity is zero but is in the middle of changing from upward to downward.
> 2. **They land essentially together.** Air hardly affects either ball over $2\ \text{m}$, and without air, the rate of fall does not depend on how heavy the object is.
>
> If you guessed otherwise, keep your reason in mind. Both ideas are tested below.

### Concrete-to-Abstract Model

#### Case 1: a coin and a sheet of paper

Try this now.

1. Drop a coin and a flat sheet of paper from shoulder height. The coin lands well before the paper.
2. Crumple the same sheet into a tight ball and drop both again. They now land nearly together.

The paper did not get any heavier. Only its **shape** changed, so the lag in step 1 came from the air.

This suggests the idealisation we will use: **treat air resistance as negligible**. It works well for small, dense objects moving fairly slowly, such as a coin or stone over a few metres.

With the air ignored, every object near Earth's surface has the same downward acceleration, called $g$:

$$
g \approx 9.8\ \text{m/s}^2
$$

Read this as "each second, the velocity changes by $9.8\ \text{m/s}$ in the downward direction."

#### Case 2: a ball thrown straight up at 19.6 m/s

Choose **up as positive**, put the origin at the release point, and start the clock at release. Each second, subtract $9.8$ from the velocity. For each one-second step, the change in height is the average velocity times $1\ \text{s}$.

| $t$ (s) | $v$ (m/s) | Height $y$ (m) | $a$ (m/s²) | What is happening |
| --- | --- | --- | --- | --- |
| 0 | $+19.6$ | $0$ | $-9.8$ | Just released, rising |
| 1 | $+9.8$ | $14.7$ | $-9.8$ | Rising, slowing |
| 2 | $0$ | $19.6$ | $-9.8$ | Apex |
| 3 | $-9.8$ | $14.7$ | $-9.8$ | Falling, speeding up |
| 4 | $-19.6$ | $0$ | $-9.8$ | Back at release height |

#### The same data as pictures

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 370" role="img" font-family="sans-serif" font-size="12">  
<title>Thrown ball: height snapshots and velocity-time graph (svg_diagram)</title>  
<text x="10" y="16" fill="currentColor" font-weight="bold">Snapshots, heights to scale (svg_diagram)</text>  
<text x="10" y="34" fill="`#1c7ed6`">solid = velocity</text>  
<text x="130" y="34" fill="`#e8590c`">dashed = acceleration</text>  
<g stroke="currentColor" stroke-opacity="0.25">  
<line x1="10" y1="60" x2="310" y2="60" />  
<line x1="10" y1="115" x2="310" y2="115" />  
<line x1="10" y1="280" x2="310" y2="280" />  
</g>  
<g fill="currentColor" font-size="10">  
<text x="8" y="56">19.6 m</text>  
<text x="8" y="111">14.7 m</text>  
<text x="8" y="276">0 m</text>  
</g>  
<g fill="currentColor">  
<circle cx="50" cy="280" r="6" />  
<circle cx="105" cy="115" r="6" />  
<circle cx="160" cy="60" r="6" />  
<circle cx="215" cy="115" r="6" />  
<circle cx="270" cy="280" r="6" />  
</g>  
<g stroke="`#1c7ed6`" stroke-width="2.5" marker-end="url(#ff-v)">  
<line x1="50" y1="280" x2="50" y2="230" />  
<line x1="105" y1="115" x2="105" y2="90" />  
<line x1="215" y1="115" x2="215" y2="140" />  
<line x1="270" y1="280" x2="270" y2="330" />  
</g>  
<g stroke="`#e8590c`" stroke-width="2" stroke-dasharray="4 3" marker-end="url(#ff-a)">  
<line x1="66" y1="280" x2="66" y2="310" />  
<line x1="121" y1="115" x2="121" y2="145" />  
<line x1="176" y1="60" x2="176" y2="90" />  
<line x1="231" y1="115" x2="231" y2="145" />  
<line x1="286" y1="280" x2="286" y2="310" />  
</g>  
<g fill="currentColor" text-anchor="middle">  
<text x="160" y="50">v = 0</text>  
<text x="50" y="348">0 s</text>  
<text x="105" y="348">1 s</text>  
<text x="160" y="348">2 s</text>  
<text x="215" y="348">3 s</text>  
<text x="270" y="348">4 s</text>  
</g>  
<text x="10" y="366" fill="currentColor" font-size="10">Motion is purely vertical; columns are spread out only so you can see them.</text>  
<text x="350" y="50" fill="currentColor" font-weight="bold">Velocity (m/s) against time (s)</text>  
<line x1="380" y1="62" x2="380" y2="300" stroke="currentColor" />  
<line x1="380" y1="180" x2="615" y2="180" stroke="currentColor" />  
<line x1="380" y1="70" x2="600" y2="290" stroke="`#1c7ed6`" stroke-width="2.5" />  
<g fill="`#1c7ed6`">  
<circle cx="380" cy="70" r="4" />  
<circle cx="435" cy="125" r="4" />  
<circle cx="490" cy="180" r="4" />  
<circle cx="545" cy="235" r="4" />  
<circle cx="600" cy="290" r="4" />  
</g>  
<g fill="currentColor">  
<text x="375" y="74" text-anchor="end">+19.6</text>  
<text x="375" y="184" text-anchor="end">0</text>  
<text x="375" y="294" text-anchor="end">−19.6</text>  
<text x="435" y="196" text-anchor="middle">1</text>  
<text x="486" y="196" text-anchor="middle">2</text>  
<text x="545" y="196" text-anchor="middle">3</text>  
<text x="600" y="196" text-anchor="middle">4</text>  
<text x="500" y="170">apex: v = 0</text>  
<text x="455" y="105">same slope everywhere:</text>  
<text x="455" y="121">−9.8 m/s²</text>  
</g>  
</svg>

The velocity arrows shrink, vanish, then flip. The acceleration arrow **never changes**. On the graph, that is one straight line passing through zero without bending.

#### The invariant (what stays the same)

With **up positive**, $a = -g$ for the whole flight: rising, at the apex, and falling. Put this into your constant-acceleration equations, with $y_0$ and $v_0$ the starting height and velocity:

$$
v = v_0 - gt
$$

$$
y - y_0 = \tfrac{1}{2}(v_0 + v)\,t = v_0 t - \tfrac{1}{2}gt^2
$$

$$
v^2 = v_0^2 - 2g\,(y - y_0)
$$

The second form of the height equation comes from substituting $v = v_0 - gt$ into the trapezium area.

#### One sign convention, start to finish

A **sign convention** is your choice of which direction counts as positive. Choose once and do not switch at the apex.

| Phase | Sign of $v$ | Sign of $a$ | Speed |
| --- | --- | --- | --- |
| Rising | $+$ | $-$ | Decreasing (signs oppose) |
| Apex | $0$ | $-$ | Momentarily zero |
| Falling | $-$ | $-$ | Increasing (signs agree) |

A negative acceleration does **not** automatically mean "slowing down."

### Worked -> Faded Practice + Misconception Repair

#### Worked example: throw from a balcony

A ball is thrown straight up at $14.7\ \text{m/s}$ from a balcony $19.6\ \text{m}$ above the ground. Find (a) the time to the apex, (b) the apex height, and (c) the velocity and time just before it hits the ground.

**Step 0: set up.** Up is positive, the origin is on the ground, and the clock starts at release. So $y_0 = +19.6\ \text{m}$, $v_0 = +14.7\ \text{m/s}$, $a = -9.8\ \text{m/s}^2$.  
*Why:* fixing the signs first means the algebra tracks direction for you.

**Step 1: time to apex.** The apex is the instant when $v = 0$.

$$
0 = 14.7 - 9.8t \;\Rightarrow\; t = 1.5\ \text{s}
$$

*Why:* "highest point" is a statement about velocity, and it gives the missing number.

**Step 2: apex height.** Use the area under the $v$–$t$ graph.

$$
y = 19.6 + \tfrac{1}{2}(14.7 + 0)(1.5) = 30.6\ \text{m (rounded)}
$$

*Why:* the height equals the starting height **plus** the displacement.

**Step 3: velocity at the ground.** The ground is $y = 0$. Time is unknown, so use the equation without $t$.

$$
v^2 = 14.7^2 - 2(9.8)(0 - 19.6) = 600.25
$$

$$
v = -24.5\ \text{m/s}
$$

*Why the minus sign:* a square root gives $\pm 24.5$. The ball is moving downward just before landing, so choose the negative value.

**Step 4: landing time.**

$$
-24.5 = 14.7 - 9.8t \;\Rightarrow\; t = 4.0\ \text{s}
$$

*Why:* one equation covers the whole flight, so there is no need to split it at the apex.

**Check:** $y(4) = 19.6 + 14.7(4) - 4.9(4)^2 = 0$. ✓

#### Faded practice: you finish it

> [!question] Complete steps 3 to 5  
> A ball is thrown straight up from ground level at $24.5\ \text{m/s}$. Describe it at $t = 4.0\ \text{s}$.
>
> - **Step 1 (given):** up positive, $y_0 = 0$, $v_0 = +24.5\ \text{m/s}$, $a = -9.8\ \text{m/s}^2$.
> - **Step 2 (given):** the apex occurs when $0 = 24.5 - 9.8t$, so $t = 2.5\ \text{s}$.
> - **Step 3:** $v(4.0) = \ ?$
> - **Step 4:** $y(4.0) = \ ?$
> - **Step 5:** Is the ball rising or falling? How do you know?

> [!check]- Answer & Why
>
> - **Step 3:** $v = 24.5 - 9.8(4.0) = -14.7\ \text{m/s}$.
> - **Step 4:** $y = \tfrac{1}{2}(24.5 + (-14.7))(4.0) = 19.6\ \text{m}$. The signed average handles the rise and the partial fall together.
> - **Step 5:** Falling, because $v$ is negative. This agrees with $4.0\ \text{s}$ being later than the apex at $2.5\ \text{s}$. A positive $y$ only says the ball is still above its starting point, not which way it is moving.

#### Misconception 1: "Heavier objects fall faster"

Suppose it were true, so a heavy stone naturally falls faster than a light one. Now **tie them together** and ask how the pair falls.

- **Argument A:** the slower light stone holds back the faster heavy one, so the pair falls *slower* than the heavy stone alone.
- **Argument B:** the pair is heavier than the heavy stone alone, so it must fall *faster*.

One starting idea gives two opposite answers, so the idea is faulty. Equal rates of fall remove the contradiction, and experiments where air is removed confirm this. On the airless Moon in 1971, an Apollo 15 astronaut dropped a hammer and a feather, and they landed together. (The Moon's $g$ is smaller than Earth's, but it is the same for both objects.)

**Why the belief feels right:** in air, light and spread-out objects really do lag. The cause is how much the air affects them compared with their heaviness, as your crumpled paper showed.

#### Misconception 2: "Acceleration is zero at the apex"

Look $0.1\ \text{s}$ on either side of the apex:

| Instant | Velocity (m/s) |
| --- | --- |
| $0.1\ \text{s}$ before | $+0.98$ |
| Apex | $0$ |
| $0.1\ \text{s}$ after | $-0.98$ |

$$
a = \frac{\Delta v}{\Delta t} = \frac{-0.98 - 0.98}{0.2} = -9.8\ \text{m/s}^2
$$

The velocity is passing **through** zero, not resting there. If acceleration switched off when $v$ reached zero, nothing would change the velocity again, and the ball would hang in mid-air.

#### Where the model applies and where it breaks

| Condition | Model works | Model breaks |
| --- | --- | --- |
| Time window | After release, before impact | While in the hand, or during the landing |
| Air | Drag is negligible (dense, compact, fairly slow) | Feather, parachute, skydiver at high speed |
| Height | Tiny compared with Earth's radius (about $6400\ \text{km}$) | Hundreds of kilometres up, where $g$ is noticeably smaller |

### Exit Check (Production & Transfer)

Answer both without looking back.

> [!question] 1. Explain the cause  
> A classmate uses $a = -9.8$ on the way up and $a = +9.8$ on the way down, keeping up as positive. Explain what is wrong. Then say what would change if someone chose **down** as positive from the start.

> [!check]- Answer & Why  
> Gravity's acceleration points **downward in every phase**. With up positive it is $-9.8\ \text{m/s}^2$ throughout. The switch from rising to falling is a change in the sign of **velocity**, not acceleration. Using $+9.8$ on the way down would mean a falling ball's upward-positive velocity is increasing, so it would slow its fall and turn back up.
>
> With down positive, $a = +9.8\ \text{m/s}^2$ throughout, a rising ball has negative $v$, and positions above the origin are negative. The signs of the numbers flip, but times, speeds and heights above the ground are physically the same.

> [!question] 2. New situation: the sandbag  
> A hot-air balloon is **rising** at a steady $4.9\ \text{m/s}$. When it is $98\ \text{m}$ above the ground, a sandbag is released (not thrown). Ignore air resistance. Treat the bag as a point.
>
> 1. What are the bag's velocity and acceleration just after release?
> 2. How high does it get?
> 3. How fast is it moving just before landing, and how long after release does it land?

> [!check]- Answer & Why  
> Up positive, origin on the ground.
>
> 1. $v_0 = +4.9\ \text{m/s}$, $a = -9.8\ \text{m/s}^2$. The bag was already moving with the balloon, so it keeps that velocity at the instant of release. "Released" means no *extra* velocity, not zero velocity.
> 2. At the apex $v = 0$: $0 = 4.9^2 - 2(9.8)(y - 98)$, so $y = 99.2\ \text{m}$ (rounded). It rises a little before falling.
> 3. $v^2 = 4.9^2 - 2(9.8)(0 - 98) = 1944.81$, so $v = -44.1\ \text{m/s}$, a speed of $44.1\ \text{m/s}$. Then $-44.1 = 4.9 - 9.8t$ gives $t = 5.0\ \text{s}$.
>
> **Boundary note:** at speeds this high, drag on a real sandbag may be noticeable, so expect a somewhat longer fall and a lower landing speed than the model predicts.

### Retention Anchors

**Core primitives**

- $g \approx 9.8\ \text{m/s}^2$, directed downward.
- Up positive means $a = -g$ in every phase of free fall.
- $v = v_0 - gt$
- $y - y_0 = v_0 t - \tfrac{1}{2}gt^2$
- $v^2 = v_0^2 - 2g(y - y_0)$

**Causal edges**

```mermaid
flowchart TD
    A["Air resistance negligible, near Earth's surface"] --> B["Acceleration is constant: 9.8 m/s² downward"]
    B --> C["v-t graph is one straight line"]
    C --> D["Velocity: positive, then zero, then negative (up positive)"]
    C --> E["Signed area under the line gives change in height"]
    D --> F["Apex occurs where v = 0, with a still -9.8"]
    E --> F
```

**Boundary conditions**

- Valid only between release and impact.
- Needs negligible drag.
- Needs heights small compared with Earth's radius.

**One-line test:** "Which way is positive, what is $v_0$ with its sign, and what do I know at the instant I care about?"

**Next:** *Projectiles: Two Motions, One Clock* extends these tools to objects that also travel sideways.

## Projectiles: Two Motions, One Clock

## Projectiles: Two Motions, One Clock

### Advance Organizer

**Goal.** Given a thrown, kicked or launched object you haven't seen before, you will find where it goes and when, by building one table for sideways motion and one for up-and-down motion.

**Two words first.**

- A **projectile** is an object that has been let go and is then influenced only by gravity.
- **Air drag** is the air's resistance to something moving through it. In this unit we ignore it.

**What you already have**

- **Vectors as arrows:** one slanted arrow can be replaced by a horizontal arrow and a vertical arrow that, placed tip-to-tail, rebuild it.
- **Free fall:** with air drag ignored, an object in flight has a downward acceleration of $9.8\ \text{m/s}^2$ while rising, at the top and while falling.

**When this applies:** after release, before the object touches anything, near Earth's surface, with air drag small enough to ignore.

> [!question] Entry Prediction  
> Two coins leave a table edge at the same instant. Coin A simply drops. Coin B is flicked off horizontally.
>
> 1. Which lands first?
> 2. While B is in the air, what is pushing it forward?
>
> Write down both answers and a reason before opening the key.

> [!check]- Answer & Why
>
> 1. **They land together.** Both start with zero *vertical* velocity, fall the same height and have the same downward acceleration. B's sideways motion does not appear anywhere in that list.
> 2. **Nothing.** The flick acted only while something was touching the coin. After that, B keeps its sideways velocity because nothing is changing it.
>
> If you said B lands later because it travels farther, you were right that its path is longer. It also moves faster along that path, since it has sideways velocity as well as falling velocity.

**Try it.** Lay a ruler flat at a table corner with one end sticking out past the edge. Put coin A on that overhanging end and coin B on the table just beside the ruler, near the edge. Flick the ruler sideways into B. The ruler slides out from under A while knocking B outward. Listen for the landings: you should hear them almost as one click.

### Conceptual Why + Worked Example

#### See it first: a dropped ball and a launched ball

One ball is dropped. Another leaves the same point horizontally at $3\ \text{m/s}$. Take $x$ positive forward, $y$ positive **up**, and the clock at zero on release.

| $t$ (s) | Launched $x$ (m) | Launched $v_x$ (m/s) | Both balls $v_y$ (m/s) | Both balls $y$ (m) |
| --- | --- | --- | --- | --- |
| 0.0 | 0.00 | 3.0 | 0.00 | 0.00 |
| 0.1 | 0.30 | 3.0 | −0.98 | −0.05 |
| 0.2 | 0.60 | 3.0 | −1.96 | −0.20 |
| 0.3 | 0.90 | 3.0 | −2.94 | −0.44 |
| 0.4 | 1.20 | 3.0 | −3.92 | −0.78 |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 440 290" width="100%" style="max-width:440px" role="img">  
<title>(svg_diagram) Dropped and launched balls are at the same height at the same instant</title>  
<g stroke="currentColor" stroke-width="1" stroke-dasharray="4 4" opacity="0.4">  
<line x1="60" y1="40" x2="360" y2="40" /><line x1="60" y1="52" x2="360" y2="52" /><line x1="60" y1="89" x2="360" y2="89" /><line x1="60" y1="150" x2="360" y2="150" /><line x1="60" y1="236" x2="360" y2="236" />  
</g>  
<g fill="none" stroke="currentColor" stroke-width="2">  
<circle cx="60" cy="52" r="6" /><circle cx="60" cy="89" r="6" /><circle cx="60" cy="150" r="6" /><circle cx="60" cy="236" r="6" />  
</g>  
<g fill="currentColor">  
<circle cx="60" cy="40" r="6" /><circle cx="135" cy="52" r="6" /><circle cx="210" cy="89" r="6" /><circle cx="285" cy="150" r="6" /><circle cx="360" cy="236" r="6" />  
</g>  
<g fill="currentColor" font-size="12">  
<text x="372" y="44">0.0 s</text><text x="372" y="58">0.1 s</text><text x="372" y="93">0.2 s</text><text x="372" y="154">0.3 s</text><text x="372" y="240">0.4 s</text>  
<text x="60" y="262" text-anchor="middle">dropped</text><text x="340" y="262" text-anchor="middle">launched</text>  
<text x="210" y="22" text-anchor="middle">equal sideways steps: 0.30 m every 0.1 s</text>  
<text x="220" y="283" text-anchor="middle">(svg_diagram) Same instant, same height</text>  
</g>  
</svg>

Read across any dashed line: the two balls have **identical vertical tables**. So a horizontally launched ball cannot land later than a dropped one from the same height.

#### Why the two directions don't interfere

Gravity's acceleration points straight down. So in any short time $\Delta t$, the change in velocity $\Delta \vec v = \vec a\,\Delta t$ is a **straight-down arrow**. Add a straight-down arrow tip-to-tail onto the velocity arrow and only its vertical part changes. The horizontal part is left as it was.

This is **independent horizontal and vertical motion**:

|  | Horizontal ($x$) | Vertical ($y$, up positive) |
| --- | --- | --- |
| Acceleration | $0$ | $-9.8\ \text{m/s}^2$ |
| Velocity | $v_x = v_{0x}$ (constant) | $v_y = v_{0y} - 9.8t$ |
| Displacement | $\Delta x = v_{0x}t$ | $\Delta y = v_{0y}t - 4.9t^2$ |

The subscript $0$ means "at the start". You can rebuild every entry from a velocity–time graph. Horizontally, the area is a rectangle. Vertically, it is a rectangle $v_{0y}t$ plus a triangle $\tfrac12(-9.8t)(t)$.

> **Misconception: "the throw keeps pushing the ball, then wears off."**  
> Ask what is touching the ball after release. The hand is gone, and we are ignoring the air. Nothing is there to push it. The hand gave the ball a **starting velocity**, which is not a stored push. The equal sideways steps in the diagram show that nothing is wearing off.

#### Splitting a slanted launch

A ball is often launched at an angle, but your tables need separate starting values. Splitting the launch arrow into those two values is called **resolving the launch velocity**.

Take $25\ \text{m/s}$ at $53.1^\circ$ above horizontal. The arrow is the longest side of a right triangle.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 260 205" width="100%" style="max-width:260px" role="img">  
<title>(svg_diagram) Launch velocity split into horizontal and vertical components</title>  
<g stroke="currentColor" stroke-width="2" fill="none">  
<line x1="40" y1="170" x2="145" y2="30" /><line x1="40" y1="170" x2="145" y2="170" stroke-dasharray="6 3" /><line x1="145" y1="170" x2="145" y2="30" stroke-dasharray="6 3" /><path d="M70 170 A30 30 0 0 0 58 146" />  
</g>  
<g fill="currentColor">  
<polygon points="145,30 141.8,42.6 133.8,36.6" /><polygon points="145,170 133,165 133,175" /><polygon points="145,30 140,42 150,42" />  
</g>  
<g fill="currentColor" font-size="12">  
<text x="30" y="90">25 m/s</text><text x="73" y="159">53.1°</text><text x="55" y="188">v₀ₓ = 15 m/s</text><text x="153" y="105">v₀ᵧ = 20 m/s</text>  
<text x="130" y="202" text-anchor="middle">(svg_diagram) Resolving the launch</text>  
</g>  
</svg>

- Side next to the angle: $v_{0x} = 25\cos 53.1^\circ = 15\ \text{m/s}$
- Side opposite the angle: $v_{0y} = 25\sin 53.1^\circ = 20\ \text{m/s}$
- Pythagoras check: $\sqrt{15^2 + 20^2} = 25$ ✓

The $25$ itself goes into **neither** table. Only its components do.

#### Time is the bridge

Both tables describe the same ball, so a given instant has the same $t$ in both. This is **time as the link between axes**: find $t$ using whichever table has enough information, then carry it to the other.

```mermaid
flowchart TD
    A["1. Choose origin, positive directions, clock"] --> B["2. Split the launch velocity"]
    B --> X["x table: a = 0"]
    B --> Y["y table: a = -9.8"]
    X --> Q{"3. Which table has enough to give t?"}
    Y --> Q
    Q --> T["4. Solve for t there"]
    T --> C["5. Use the same t in the other table"]
    C --> K["6. Check signs, units and size"]
```

#### Worked example: a kick on flat ground

The ball above is kicked from ground level. Find its time in the air, landing distance and greatest height.

**Step 1: Frame.** Origin at the kick, $x$ forward, $y$ up. *Why:* this fixes every sign before any numbers go in.

**Step 2: Split.** $v_{0x} = 15$, $v_{0y} = +20\ \text{m/s}$. *Why:* each table needs its own starting velocity.

**Step 3: Choose the table for $t$.** "Lands" means $\Delta y = 0$, a vertical fact. *Why:* we don't yet know the horizontal distance, so the $x$ table can't give $t$.

**Step 4: Find landing $v_y$, then $t$.** From the link between $v^2$ and displacement:

$$
v_y^2 = v_{0y}^2 + 2a_y\,\Delta y = 20^2 + 2(-9.8)(0) = 400
$$

So $v_y = \pm 20$. *Why choose $-20\ \text{m/s}$:* at landing the ball is moving down. ($+20$ is the launch instant.) Then

$$
-20 = 20 - 9.8t \quad\Rightarrow\quad t = \frac{40}{9.8} = 4.08\ \text{s}
$$

**Step 5: Carry $t$ across.**

$$
\Delta x = 15 \times 4.08 = 61.2\ \text{m}
$$

**Greatest height.** At the top $v_y = 0$. *Why:* the ball has stopped rising and not yet started falling.

$$
0 = 20^2 - 19.6\,\Delta y \quad\Rightarrow\quad \Delta y = 20.4\ \text{m}
$$

**Step 6: Check with a trace.**

| $t$ (s) | $x$ (m) | $y$ (m) | $v_x$ (m/s) | $v_y$ (m/s) |
| --- | --- | --- | --- | --- |
| 0 | 0 | 0 | 15 | +20.0 |
| 1 | 15 | 15.1 | 15 | +10.2 |
| 2 | 30 | 20.4 | 15 | +0.4 |
| 3 | 45 | 15.9 | 15 | −9.4 |
| 4.08 | 61.2 | 0 | 15 | −20.0 |

Near the top, $v_y$ is almost zero but $v_x$ is still $15\ \text{m/s}$. The ball is **not** at rest there.

### Faded Example

> [!question] Ball toward a wall  
> A ball is thrown from $1.5\ \text{m}$ above the ground at $10\ \text{m/s}$, $36.9^\circ$ above horizontal. A wall stands $4.0\ \text{m}$ away. How high up does the ball hit, and is it rising or falling?
>
> **Frame (given):** origin on the ground below the hand, so $y_0 = 1.5\ \text{m}$; $x$ toward the wall, $y$ up.
>
> 1. $v_{0x} = $ ______ and $v_{0y} = $ ______
> 2. The table that can give $t$ is ______ because ______
> 3. $t = $ ______
> 4. $y = y_0 + $ ______ $= $ ______
> 5. $v_y = $ ______, so the ball is ______

> [!check]- Answer & Why
>
> 1. $v_{0x} = 10\cos36.9^\circ = 8.0\ \text{m/s}$ and $v_{0y} = 10\sin36.9^\circ = 6.0\ \text{m/s}$.
> 2. The **$x$ table**, because the distance to the wall is known and $v_x$ is constant. This is the reverse of the kick: "hits the wall" is a horizontal condition.
> 3. $t = 4.0/8.0 = 0.50\ \text{s}$.
> 4. $y = 1.5 + 6.0(0.50) - 4.9(0.50)^2 = 3.3\ \text{m}$. The starting height is added because the ball did not start at $y=0$.
> 5. $v_y = 6.0 - 9.8(0.50) = +1.1\ \text{m/s}$, so it is still **rising**. The sign tells you the direction.

### Boundary Conditions & Failure Modes

| Situation | What breaks | What to do |
| --- | --- | --- |
| Shuttlecock, feather, hard-hit ping-pong ball | Air drag is too large to ignore | Include drag and step both motions together |
| Still in the hand, sliding on a ramp, engine firing | Gravity is not the only influence | Start the tables once it is coasting freely |
| Bounce or collision | Velocity changes suddenly | End the tables; start new ones afterwards |
| Flights over a very large part of Earth | "Down" changes direction and gravity may weaken | This flat, constant-gravity model no longer fits |

**Why drag ruins independence.** For a typical thrown ball, drag acts against the motion and grows with the **total** speed $\sqrt{v_x^2 + v_y^2}$. So how quickly $v_x$ shrinks depends partly on $v_y$. The axes are now **coupled**: you can't fill one table without the other. You would use your update rule, new = old + rate × $\Delta t$, on both at each small time step.

**A shortcut that often misfires.** "Time up equals time down" holds here only when the ball lands at its launch height. For a cliff or balcony, use the landing $\Delta y$, including its sign.

### Exit Check (Unassisted Problem & Transfer)

Close your notes. Draw the launch, write both tables, then solve. Use $g = 9.8\ \text{m/s}^2$ and ignore air drag.

> [!question] Unassisted: the cliff throw  
> A stone is thrown from a cliff edge $25\ \text{m}$ above flat ground at $20\ \text{m/s}$, $36.9^\circ$ above horizontal. Find:
>
> 1. its time in the air
> 2. how far from the cliff base it lands
> 3. its speed just before landing
> 4. A friend says, "At the top the stone has stopped, and then the leftover throw runs out." Correct this.

> [!check]- Answer & Why  
> **Setup:** origin at the launch point, up positive. $v_{0x} = 16\ \text{m/s}$, $v_{0y} = 12\ \text{m/s}$, and at landing $\Delta y = -25\ \text{m}$ (below the start).
>
> 1. $v_y^2 = 12^2 + 2(-9.8)(-25) = 634$, so $v_y = -25.2\ \text{m/s}$ (moving down). Then $-25.2 = 12 - 9.8t$ gives $t = 3.79\ \text{s}$.
> 2. $\Delta x = 16 \times 3.79 = 60.7\ \text{m}$. The vertical table set the duration; the horizontal table used it.
> 3. Speed is the length of the velocity arrow: $\sqrt{16^2 + 25.2^2} = 29.8\ \text{m/s}$.
> 4. At the top only $v_y$ is zero. The stone still moves sideways at $16\ \text{m/s}$. Nothing touches it after release, so there is no leftover push to run out.
>
> **If you got a different time:** check the sign of $\Delta y$, and check that you did not use $20\ \text{m/s}$ as a component.

> [!question] Transfer: the leaking pipe  
> Water shoots horizontally from a hole $0.80\ \text{m}$ above the floor and lands $1.20\ \text{m}$ out.
>
> 1. How fast does it leave the hole?
> 2. If it left twice as fast from the same hole, what would happen to the time of fall and the landing distance?

> [!check]- Answer & Why  
> Treat each drop as a projectile.
>
> 1. Horizontal launch means $v_{0y} = 0$. With up positive, $-0.80 = -4.9t^2$, so $t = 0.404\ \text{s}$. Then $v_{0x} = 1.20/0.404 = 2.97\ \text{m/s}$. The height acts as a timer, and the distance then reveals the speed.
> 2. The fall time is **unchanged**, since neither the height nor $v_{0y}$ changed. The distance **doubles** to $2.40\ \text{m}$, since $\Delta x = v_{0x}t$ with the same $t$.

### Retention Anchors

**Decision triggers**

| When you read | Write down |
| --- | --- |
| "Launched at angle $\theta$ above horizontal" | $v_0\cos\theta$ and $v_0\sin\theta$ |
| "Launched horizontally" | $v_{0y} = 0$ |
| "Highest point" | $v_y = 0$ |
| "Hits the ground" | A known $\Delta y$, with its sign |
| "Reaches a wall" | A known $\Delta x$ |

**Invariants** (true throughout one flight in this model)

- $v_x$ stays constant.
- $a_y$ stays $-9.8\ \text{m/s}^2$, including at the top.
- Both tables share one clock.

**Error traps**

- Putting the full launch speed into a table.
- Mixing a horizontal quantity into a vertical equation.
- Setting the whole velocity to zero at the top.
- Losing the negative sign on a downward velocity or drop.
- Inventing a forward push after release.

**Rebuild it from one sentence:** *gravity changes only the vertical velocity, and both directions run on the same clock.*

## Circular Motion: Accelerating at Constant Speed

## Circular Motion: Accelerating at Constant Speed

### Advance Organizer

**Where this fits.** So far this chapter has described motion along a line and the curved arcs of projectiles, using position, velocity, acceleration and their graphs. Now the speed stays at one number while the *direction* keeps changing: a car on a roundabout, the tip of a clock hand, the Moon circling Earth.

**The problem it solves.** We defined acceleration as the rate of change of *velocity*, and velocity is an arrow with a length and a direction. Does turning the arrow count as a change? If so, how big is it and which way does it point? You already have every tool needed to answer.

**Three-sentence refreshers:**

- *ch00.it05:* Triangles with the same shape ("similar") have equal ratios between corresponding sides.
- *ch00.it06:* A vector is an arrow with a length and a direction. The change $\Delta$ is "final minus initial", drawn from the tip of the initial arrow to the tip of the final arrow when their tails sit together.
- *ch01.it02:* Acceleration is $\Delta v \div \Delta t$, the rate at which the velocity changes.

**Words pre-trained for this unit:**

- *Radius* $r$: the distance from the centre of a circle to its edge.
- *Chord*: a straight segment joining two points on a circle.
- *Constant speed*: the *length* of the velocity arrow never changes.
- *Uniform circular motion*: moving around a circle at constant speed.

**New ideas (three):** the velocity arrow points along the path (the *tangent*). At constant speed on a circle, $\Delta v$ is still not zero and points inward. Similar triangles give its size, $v^2/r$.

### Entry Prediction

> [!question] Commit before reading on  
> A toy train runs around a circular track of radius $2.0\ \text{m}$ at a steady $4.0\ \text{m/s}$ on the speedometer, seen from above.
>
> 1. Is its acceleration zero or not zero?
> 2. If not zero, which way does it point: forward along the track, backward, outward away from the centre, or inward toward the centre?
> 3. Which size is closest: $0$, $2$, $8$, or $32\ \text{m/s}^2$?

> [!check]- Answer & Why  
> Not zero. It points **inward** toward the centre, and it is about $8\ \text{m/s}^2$ (just under $g$). The speedometer reports only the *length* of the velocity arrow. Acceleration depends on the whole arrow, and the arrow keeps turning. You will build all three answers below instead of taking them on trust.

### Intuition to Formalism (Concreteness Fading)

#### Step 1 (concrete): the velocity arrow lies along the path

Velocity is displacement divided by a time $\Delta t$. Take $\Delta t$ very small. In that instant the train moves a tiny distance, and the tiny piece of track it covers looks almost straight, like a zoomed-in curve (the slope idea from ch01.it01). So the velocity arrow points along that tiny straight piece. The straight line a curve *looks like* when you zoom in on one point is called the **tangent** there.

Take the train running counterclockwise seen from above, speed $4.0\ \text{m/s}$:

| Train at | Velocity arrow (length $4.0\ \text{m/s}$) points |
| --- | --- |
| 3 o'clock (east side) | north |
| 12 o'clock (north side) | west |
| 9 o'clock (west side) | south |
| 6 o'clock (south side) | east |

All four arrows have the same length but different directions. Subtracting two equal-length arrows that point different ways cannot give zero.

#### Step 2 (concrete numbers): a worked example of subtracting two arrows

**Worked Example 1.** Use a reference frame with its origin at the centre of the track, $+x$ east and $+y$ north. The train starts at 3 o'clock, $(2.0,\,0)\ \text{m}$, and a quarter-turn later it is at 12 o'clock, $(0,\,2.0)\ \text{m}$.

1. **Write both velocity arrows as components.** At 3 o'clock the train heads north, so $\vec v_1 = (0,\ +4.0)\ \text{m/s}$. At 12 o'clock it heads west, so $\vec v_2 = (-4.0,\ 0)\ \text{m/s}$. *Why:* components let us subtract arrows with plain signed arithmetic.
2. **Subtract: $\Delta\vec v = \vec v_2 - \vec v_1$.** $\Delta\vec v = (-4.0 - 0,\ 0 - 4.0) = (-4.0,\ -4.0)\ \text{m/s}$. *Why:* this is the "change arrow" from ch00.it06, final minus initial.
3. **Size and direction of $\Delta\vec v$.** Pythagoras gives $\sqrt{4.0^2 + 4.0^2} = 5.66\ \text{m/s}$. Both components are negative and equal, so it points southwest.
4. **Find the time taken.** The circumference is $2\pi r = 2\pi(2.0) = 12.57\ \text{m}$, so a quarter is $3.14\ \text{m}$. Speed is constant, so $\Delta t = 3.14 \div 4.0 = 0.785\ \text{s}$.
5. **Average acceleration.** $\Delta v \div \Delta t = 5.66 \div 0.785 = 7.2\ \text{m/s}^2$, pointing southwest.
6. **Direction check.** Halfway through the quarter-turn the train is at $(1.41,\ 1.41)$, northeast of the centre. Southwest from there points straight at the centre. The acceleration points **inward**.

Why $7.2$ and not the $8$ we predicted? A quarter-turn is a big step, and the inward direction itself rotates during it (west at the start, south at the end), so the average blurs. Shrinking the step, with each row computed the same way, shows the trend:

| Turn angle used | Average acceleration |
| --- | --- |
| $90^\circ$ | $7.20\ \text{m/s}^2$ |
| $45^\circ$ | $7.80\ \text{m/s}^2$ |
| $10^\circ$ | $7.99\ \text{m/s}^2$ |
| tiny step (limit) | $8.0\ \text{m/s}^2 = 4.0^2 \div 2.0$ |

#### Step 3 (abstract): why the limit is $v^2/r$ for *any* circle

Zoom in on two close moments, A and B. The left panel shows the positions. The right panel shows the two velocity arrows moved so their tails touch, with $\Delta\vec v$ drawn between their tips.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 285" width="100%" style="max-width:600px;font-family:sans-serif;font-size:13px" role="img" aria-label="Left: top view of a circle with positions A and B, two radii to the centre O, and a dashed chord. Right: the two velocity arrows drawn tail to tail with the change arrow between their tips.">  
<title>Position triangle and velocity triangle in circular motion (svg_diagram)</title>  
<text x="150" y="14" text-anchor="middle" font-weight="bold" fill="currentColor">Positions (top view)</text>  
<text x="420" y="14" text-anchor="middle" font-weight="bold" fill="currentColor">Velocity arrows, tails together</text>  
<circle cx="150" cy="150" r="100" fill="none" stroke="#888" stroke-width="1.5" />  
<line x1="150" y1="150" x2="200" y2="63.4" stroke="#888" stroke-width="1.5" />  
<line x1="150" y1="150" x2="100" y2="63.4" stroke="#888" stroke-width="1.5" />  
<line x1="200" y1="63.4" x2="100" y2="63.4" stroke="#888" stroke-width="1.5" stroke-dasharray="4 3" />  
<line x1="200" y1="63.4" x2="156.7" y2="38.4" stroke="`#2563eb`" stroke-width="2.5" marker-end="url(#hb)" />  
<line x1="100" y1="63.4" x2="56.7" y2="88.4" stroke="`#2563eb`" stroke-width="2.5" marker-end="url(#hb)" />  
<path d="M191.3 58.4 L186.3 67.1 L195 72.1" fill="none" stroke="#888" stroke-width="1" />  
<path d="M91.3 68.4 L96.3 77.1 L105 72.1" fill="none" stroke="#888" stroke-width="1" />  
<path d="M176 135 A30 30 0 0 0 124 135" fill="none" stroke="currentColor" stroke-width="1" />  
<circle cx="200" cy="63.4" r="3.5" fill="currentColor" />  
<circle cx="100" cy="63.4" r="3.5" fill="currentColor" />  
<circle cx="150" cy="150" r="3.5" fill="currentColor" />  
<text x="208" y="62" fill="currentColor">A</text>  
<text x="86" y="62" fill="currentColor">B</text>  
<text x="150" y="167" text-anchor="middle" fill="currentColor">O</text>  
<text x="150" y="112" text-anchor="middle" fill="currentColor">θ</text>  
<text x="150" y="80" text-anchor="middle" fill="currentColor">s</text>  
<text x="178" y="112" fill="currentColor">r</text>  
<text x="122" y="112" text-anchor="end" fill="currentColor">r</text>  
<text x="162" y="32" fill="`#2563eb`">v<tspan dy="3" font-size="10">A</tspan></text>  
<text x="26" y="104" fill="`#2563eb`">v<tspan dy="3" font-size="10">B</tspan></text>  
<text x="150" y="272" text-anchor="middle" fill="currentColor">Triangle O-A-B: sides r, r and chord s</text>  
<line x1="420" y1="120" x2="359.4" y2="85" stroke="`#2563eb`" stroke-width="2.5" marker-end="url(#hb)" />  
<line x1="420" y1="120" x2="359.4" y2="155" stroke="`#2563eb`" stroke-width="2.5" marker-end="url(#hb)" />  
<line x1="359.4" y1="85" x2="359.4" y2="155" stroke="`#dc2626`" stroke-width="2.5" marker-end="url(#hr)" />  
<path d="M398.35 107.5 A25 25 0 0 0 398.35 132.5" fill="none" stroke="currentColor" stroke-width="1" />  
<circle cx="420" cy="120" r="3.5" fill="currentColor" />  
<text x="381" y="124" text-anchor="middle" fill="currentColor">θ</text>  
<text x="390" y="92" fill="`#2563eb`">v<tspan dy="3" font-size="10">A</tspan></text>  
<text x="390" y="156" fill="`#2563eb`">v<tspan dy="3" font-size="10">B</tspan></text>  
<text x="350" y="124" text-anchor="end" fill="`#dc2626`">Δv</text>  
<text x="300" y="225" fill="currentColor">Triangle of arrows: sides v, v and |Δv|</text>  
<text x="300" y="245" fill="currentColor">Same apex angle θ ⇒ same shape,</text>  
<text x="300" y="263" fill="currentColor">so |Δv| / v = s / r</text>  
</svg>

**The derivation, one cause per step:**

1. **Position triangle O-A-B.** It is isosceles (two sides equal to $r$) with chord $s$ and apex angle $\theta$ at the centre.
2. **Each velocity arrow is perpendicular to its radius.** The base angle at A of the position triangle is $(180^\circ-\theta)/2$. As B slides toward A, $\theta \to 0$, so this angle approaches $90^\circ$. The chord AB turns into the tangent, so the tangent meets the radius at $90^\circ$. This is the right-angle mark in the diagram.
3. **The velocity triangle is the position triangle turned a quarter-turn.** Turning both arrows $90^\circ$ keeps the angle between them, so the angle between $\vec v_A$ and $\vec v_B$ is also $\theta$. The velocity triangle is isosceles (sides $v$, $v$, $|\Delta v|$) with the same apex angle, so it has the same shape.
4. **Similar triangles keep ratios.** $\dfrac{|\Delta v|}{v} = \dfrac{s}{r}$.
5. **Chord to distance.** For a tiny $\Delta t$ the chord is almost the distance travelled, $s \approx v\,\Delta t$.
6. **Combine.** $|\Delta v| = v\cdot\dfrac{v\,\Delta t}{r}$, so

   $$
   a = \frac{|\Delta v|}{\Delta t} = \frac{v^2}{r}.
   $$
7. **Direction.** In the velocity triangle the base angles are also $(180^\circ-\theta)/2 \to 90^\circ$. So $\Delta\vec v$ is perpendicular to $\vec v$ (the tangent), which means it lies along the radius. The picture shows it pointing toward O: **inward**. An inward acceleration like this is called **centripetal** ("centre-seeking").

**Dimension check:** $\text{m}^2/\text{s}^2 \div \text{m} = \text{m/s}^2$, which is the unit of acceleration.

#### Faded Example

**Faded Example.** A point on the rim of a spinning disc has $r = 0.50\ \text{m}$ and speed $3.0\ \text{m/s}$. The disc turns counterclockwise seen from above. Use the 3 o'clock point.

*Step 1 (given):* the radius runs east, the tangent is perpendicular to it, and the motion is counterclockwise, so $\vec v$ points **north**.

> [!question] Step 2: Which way does the acceleration point at that moment?

> [!check]- Answer & Why  
> **West**, toward the centre. $\Delta\vec v$ is perpendicular to the tangent and lies along the radius, and it points to the side the velocity arrow is turning toward, which is inward.

> [!question] Step 3: How big is it? Include a dimension check.

> [!check]- Answer & Why  
> $a = v^2/r = 3.0^2/0.50 = 9.0/0.50 = 18\ \text{m/s}^2$. Units: $\text{m}^2/\text{s}^2 \div \text{m} = \text{m/s}^2$ ✓.

> [!question] Step 4: The disc speeds up until the rim moves at $6.0\ \text{m/s}$ (assume that speed is then steady). Predict $a$ *without* a calculator, then confirm.

> [!check]- Answer & Why  
> Doubling $v$ gives $2^2 = 4$ times the acceleration. That gives $72\ \text{m/s}^2$, and $6.0^2/0.50 = 72$ ✓. Doubling $v$ makes the chord $s = v\Delta t$ twice as long *and* makes each arrow twice as long, so $|\Delta v|$ grows by $2\times 2$.

### First-Principles Mechanism & Misconceptions

```mermaid
flowchart LR
  A["Velocity arrow is tangent, so it turns as the object goes round"] --> B["Two arrows of equal length v but different directions"]
  B --> C["Δv = v_B − v_A is not zero"]
  C --> D["Velocity triangle is the position triangle turned 90°, so they are similar"]
  D --> E["|Δv| / v = s / r"]
  E --> F["Short Δt: s ≈ v·Δt"]
  F --> G["a = |Δv| / Δt = v² / r, pointing to the centre"]
```

**Scaling in both variables.** $|\Delta v| = v\cdot(s/r)$ with $s = v\Delta t$. Doubling $v$ doubles both $v$ and $s$, so $a$ becomes $4\times$. Doubling $r$ leaves $v$ and $s$ unchanged but halves $s/r$, so $a$ becomes $\tfrac12\times$. A bigger circle bends the path more gently, so the arrow turns less per metre travelled.

**Boundary conditions.**

- The formula assumes **constant speed**. If the speed also changes, there is an extra acceleration *along* the track, a tangential piece equal to the rate of change of speed. The inward piece is still $v^2/r$, but the total acceleration is the arrow sum of both.
- It is exact only in the small-$\Delta t$ limit (the table of shrinking steps showed this).
- This unit only *describes* the acceleration. It does not say what in the surroundings produces it. That is the next chapter's question.

#### Misconception 1: "Constant speed means zero acceleration"

> [!question] Predict  
> The train's speedometer is steady at $4.0\ \text{m/s}$. A classmate says: "Nothing is speeding up or slowing down, so the acceleration is zero." Which step in the Worked Example would break first if they were right?

> [!check]- Answer & Why (Refute → Repair)  
> **Refute:** Step 2 breaks. If $a$ were zero then $\Delta\vec v$ would be $(0,0)$, but we computed $(-4.0,\,-4.0)\ \text{m/s}$. The speedometer reports only the *length* of $\vec v$. **Repair:** acceleration is the rate of change of the whole velocity *arrow*. A change in length *or* a change in direction counts. Constant speed means the length is fixed, not that the arrow is unchanged.

#### Misconception 2: "A released object flies radially outward"

> [!question] Predict  
> A hammer thrower spins the hammer head in a horizontal circle (seen from above, ignoring its fall and air). At the instant of release the head is at the thrower's right-hand side. Which way does it fly: straight outward along the radius, or some other direction?

> [!check]- Answer & Why (Refute → Repair)  
> **Refute:** it flies along the **tangent**. At the instant of release the velocity arrow is tangent to the circle, and an arrow does not "remember" the radius. Once nothing is changing the arrow, $a = 0$ and the rate definition says $\vec v$ stays the same, in direction and in length. **Repair:** an outward path would need an *outward* velocity component, and the arrow had none (a tangent is perpendicular to the radius). The inward acceleration was what kept bending the arrow. Remove it and the bending stops.

### Contrasting Cases

| Case | $v$ | $r$ | Does the velocity arrow change? | Acceleration |
| --- | --- | --- | --- | --- |
| **A.** Toy train | $4.0\ \text{m/s}$ | $2.0\ \text{m}$ | direction only | $8.0\ \text{m/s}^2$ inward |
| **B.** Hammer head (illustrative values) | $25\ \text{m/s}$ | $1.8\ \text{m}$ | direction only | $\approx 347\ \text{m/s}^2$ inward ($\approx 35\,g$) |
| **C.** Moon around Earth (nearly circular) | $\approx 1.0\times10^{3}\ \text{m/s}$ | $\approx 3.8\times10^{8}\ \text{m}$ | direction only | $\approx 2.7\times10^{-3}\ \text{m/s}^2$ inward |
| **D.** Train on the same circle, doubled speed | $8.0\ \text{m/s}$ | $2.0\ \text{m}$ | direction only | $32\ \text{m/s}^2$ ($4\times$) |
| **E.** Train at original speed on a circle of double radius | $4.0\ \text{m/s}$ | $4.0\ \text{m}$ | direction only | $4.0\ \text{m/s}^2$ ($\tfrac12\times$) |
| **Non-example 1.** Train on a straight track | $4.0\ \text{m/s}$ | no circle | no | $0$ |
| **Non-example 2.** Train on the circle, speeding up from $3.0$ to $5.0\ \text{m/s}$ | changing | $2.0\ \text{m}$ | direction **and** length | inward part plus a tangential part; $v^2/r$ gives only the inward part |

**What the table shows.**

- Cases A to C span toy-sized to astronomical, and the same recipe works because only $v$ and $r$ enter.
- Non-example 1 is a circle of infinite radius: $r\to\infty$ gives $a = v^2/r \to 0$, which agrees with the straight-line result.
- Non-example 2 is the boundary of the model: constant speed is what lets $v^2/r$ describe the *whole* acceleration.
- The test for any scenario is the same: *does the velocity arrow change in length or direction?* If yes, there is acceleration.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> From a blank page, sketch the velocity arrows at two close moments for an object in uniform circular motion. Show $\Delta\vec v$, explain why it points inward, and derive $a = v^2/r$ in your own words.

> [!check]- Answer & Why  
> Tangent arrows $\vec v_A$, $\vec v_B$ of equal length $v$ with angle $\theta$ between them. $\Delta\vec v = \vec v_B - \vec v_A$ runs tip to tip, and for small $\theta$ it is perpendicular to $\vec v$, so it lies along the radius toward the centre. The velocity triangle is the position triangle (sides $r$, $r$, $s$) turned $90^\circ$, so $|\Delta v|/v = s/r$. With $s \approx v\Delta t$ this gives $|\Delta v|/\Delta t = v^2/r$.

> [!question] 2. Discrimination  
> Which of these have non-zero acceleration, and in what direction? (a) A car cruising straight at $30\ \text{m/s}$. (b) A car on a circular track at a steady $10\ \text{m/s}$. (c) A ball at the very top of a vertical throw, where its speed is momentarily $0$. (d) A car on a straight road speeding up.

> [!check]- Answer & Why  
> Only (a) is zero, since its arrow is unchanged. (b) is inward, because the arrow turns. (c) is $9.8\ \text{m/s}^2$ downward: $v = 0$ for an instant, but the velocity is still changing (the slope of the $v$–$t$ graph is $-g$). Speed zero does not mean acceleration zero. (d) points forward, along the velocity, because the arrow lengthens. The test is the same in every case: does the velocity arrow change in length or direction?

> [!question] 3. Novel transfer  
> (a) A cyclist rides a curve of radius $12\ \text{m}$ at a steady $6.0\ \text{m/s}$. Find her acceleration. (b) She rides the same curve at $12\ \text{m/s}$. Predict the new value by scaling, then check. (c) A ride moves its riders on a circle at $10\ \text{m/s}$, and the designers want $a \le 20\ \text{m/s}^2$. What is the smallest allowable radius?

> [!check]- Answer & Why  
> (a) $a = 6.0^2/12 = 3.0\ \text{m/s}^2$, inward. (b) Doubling $v$ gives $4\times$, so $12\ \text{m/s}^2$, and $12^2/12 = 12$ ✓. (c) Rearrange: $r = v^2/a = 100/20 = 5.0\ \text{m}$. A smaller $r$ would bend the path more sharply and push $a$ above the limit, which is the scaling-in-$r$ result run backward.

> [!question] 4. Spiral link (vectors and rates)  
> A runner at point P moves $4.0\ \text{m/s}$ due east. $2.0\ \text{s}$ later, at point Q, she moves $4.0\ \text{m/s}$ due north. Find $\Delta\vec v$ (size and direction) and the average acceleration. Does she turn left or right, and how can you tell from $\Delta\vec v$?

> [!check]- Answer & Why  
> With $x$ east and $y$ north, $\vec v_P = (4.0,\,0)$ and $\vec v_Q = (0,\,4.0)$. Then $\Delta\vec v = (-4.0,\,+4.0)\ \text{m/s}$, so $|\Delta\vec v| = \sqrt{16+16} = 5.66\ \text{m/s}$, pointing northwest. $\Delta v\div\Delta t = 5.66/2.0 = 2.8\ \text{m/s}^2$, northwest. The acceleration points toward the inside of the turn, so the centre lies northwest of her path, which is a **left** turn (east to north). This reuses tip-to-tail subtraction (ch00.it06), Pythagoras (ch00.it05) and acceleration as $\Delta v\div\Delta t$ (ch01.it02).

### Retention Anchors

**Lean primitives**

- Velocity arrow = tangent to the path, length = speed.
- Acceleration = change of the *arrow* per time, so a change of direction counts.
- Uniform circular motion: $a = v^2/r$, directed inward (centripetal).

**Causal edges**

- Turning arrow → $\Delta\vec v \ne 0$ → inward, because $\Delta\vec v \perp \vec v$ in the small-step limit.
- Velocity triangle ∼ position triangle → $|\Delta v|/v = s/r$.
- $s \approx v\Delta t$ → $a = v^2/r$.
- Double $v$ → $4\times a$. Double $r$ → $\tfrac12\times a$.

**Refuted misconceptions**

- *"Constant speed means zero acceleration"*: speed is the arrow's length. The direction changes, so $\Delta\vec v \neq 0$.
- *"A released object flies radially outward"*: it leaves along the tangent, the direction of its velocity arrow at that instant.

**Boundary**

- If the speed also changes, there is an extra tangential piece of acceleration along the velocity.

**Next:** this chapter has described motion without asking what produces it. The next chapter starts the "why" side of mechanics.

## Chapter 1 Synthesis: Kinematics: Describing Motion

This chapter built one toolkit in layers. A **frame** gives positions signs. Changes in position give **velocity**, and changes in velocity give **acceleration**. When acceleration is constant, one graph rebuilds every equation. That graph handles **free fall**, extends sideways into **projectiles**, and bends into **circular motion**. Throughout, the same habit applies: declare the frame and signs first, then reason.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    F["Frame: origin, axes, + direction, clock"] --> P["Position"]
    P -->|"final minus initial"| D["Displacement"]
    D -->|"divide by time"| V["Velocity (signed)"]
    V -->|"divide change by time"| A["Acceleration (signed)"]
    V -->|"slope of x-t graph"| G1["Graph reading"]
    A -->|"slope of v-t graph"| G1
    G1 -->|"signed area reverses slope"| G1
    A -->|"a is constant: v-t is one straight line"| C["Constant-acceleration relations"]
    C -->|"a = -9.8 m/s2, up positive"| FF["Free fall"]
    FF -->|"add a sideways table, same clock"| PR["Projectile motion"]
    A -->|"direction change counts as acceleration"| CM["Circular motion: a = v2/r, inward"]
    CM -->|"release: leaves along the tangent"| PR
    CM --> NX["Next chapter: what produces acceleration"]
    PR --> NX
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when... | Use B when... | Failure mode if mixed up |
| --- | --- | --- | --- |
| **Displacement** vs **distance** | You need *net change of position*, with direction and sign: $\Delta\vec r = \vec r_f - \vec r_i$. | You need the *total path length*, e.g. how far the odometer ticked. | Saying one lap displaces you 400 m. It is 0 m, while the distance is 400 m. |
| **Velocity** vs **speed** | The answer needs a sign or direction (the slope of $x$–$t$). | You only need "how fast", $\lvert v\rvert$. | Treating negative velocity as "slowing down" or "going backwards in position". Negative $v$ only means motion in the $-$ direction. |
| **Velocity** vs **acceleration** | Asking *how position changes* ($v=\Delta x/\Delta t$). | Asking *how velocity changes* ($a=\Delta v/\Delta t$). | Thinking "fast means large $a$" or "stopped means $a=0$". A cart at the top of its slide has $v=0$ and $a\neq 0$. |
| **Slope** vs **area** (on graphs) | You want a rate: $x$–$t$ slope gives $v$, $v$–$t$ slope gives $a$. | You want an accumulated change: $v$–$t$ area gives $\Delta x$, $a$–$t$ area gives $\Delta v$. | Reading a height as a slope, or forgetting that area below the axis is negative. |
| **Constant-$a$ relations** vs **area under a curve** | $a$ is the same at every instant in one stage ("steadily", "uniformly"). | $a$ changes, or the $v$–$t$ graph is curved. | Using one equation across a change of acceleration, or running a braking calculation past the moment of stopping. |
| **Free fall** vs **projectile** | Motion is along one vertical line. | There is also a sideways velocity. Use two tables on one clock. | Putting the full launch speed in a table, or mixing horizontal numbers into vertical equations. |
| **Straight-line $a$** vs **circular $a$** | The speed changes along a line ($a$ along $\vec v$). | Speed is constant but the direction turns ($a=v^2/r$, inward, $\perp \vec v$). | Concluding "constant speed means $a=0$". Direction changes count. |

### Interleaved Practice Set

> [!question] **Problem 1 — Up, over, and down**  
> Take *up* as positive. A ball leaves the ground at $+14.7\ \text{m/s}$ (use $g = 9.8\ \text{m/s}^2$).  
> (a) Find $v$ at $t = 1.0\ \text{s}$ and at $t = 2.0\ \text{s}$.  
> (b) At $t = 2.0\ \text{s}$, is the ball speeding up or slowing down?  
> (c) What is the acceleration at the very top? How high is the top?

> [!check]- Answer & Why  
> (a) Use $v = v_0 - gt$. At 1.0 s, $v = 14.7 - 9.8 = +4.9\ \text{m/s}$ (still rising). At 2.0 s, $v = 14.7 - 19.6 = -4.9\ \text{m/s}$ (now falling).  
> (b) $v$ is negative and $a=-9.8$ is negative. The signs match, so it is **speeding up**, even though $a$ is "negative". This is the same-sign rule for speeding up.  
> (c) $a = -9.8\ \text{m/s}^2$, the same as at every instant, because the apex is only where $v=0$. For the height, use $v^2 = v_0^2 - 2g\,\Delta y$ with $v=0$: $\Delta y = \dfrac{14.7^2}{2(9.8)} \approx 11.0\ \text{m}$.

> [!question] **Problem 2 — Braking, and flipping the frame**  
> A car moves at $20\ \text{m/s}$ and brakes steadily at $5\ \text{m/s}^2$ (the size of its acceleration).  
> (a) Taking the direction of travel as $+x$, find the stopping distance and stopping time.  
> (b) How far does it travel in 6 s of braking?  
> (c) Redo (a) with the frame flipped so the car moves in the $-x$ direction. What are $v_0$, $a$, and the displacement?

> [!check]- Answer & Why  
> (a) Here $v_0 = +20$ and $a = -5$ (opposite signs, so slowing). Time to stop: $0 = 20 - 5t \Rightarrow t = 4\ \text{s}$. Distance: $0 = 20^2 + 2(-5)\Delta x \Rightarrow \Delta x = 40\ \text{m}$.  
> (b) The car stops at 4 s and then stays put, so the answer is **40 m**. Plugging $t=6$ into the displacement formula gives $30\ \text{m}$, which is wrong because the formula assumed braking continues and the car would begin reversing.  
> (c) Now $v_0 = -20\ \text{m/s}$ and $a = +5\ \text{m/s}^2$. The displacement is $-40\ \text{m}$. The physics is identical. Only the signs changed, and the distance travelled is still 40 m.

> [!question] **Problem 3 — Rolling off a cliff**  
> A ball rolls off the edge of a $20\ \text{m}$ high cliff, leaving horizontally at $15\ \text{m/s}$. Ignore air resistance.  
> (a) How long until it lands, and how far from the base does it land?  
> (b) What are its velocity components and speed just before impact?  
> (c) What is the magnitude of its displacement from the launch point? Is it equal to the distance travelled along the curved path?  
> (d) If launched at $30\ \text{m/s}$ instead, what changes?

> [!check]- Answer & Why  
> (a) Vertical table (down negative): $\Delta y = -20 = -\tfrac12(9.8)t^2 \Rightarrow t \approx 2.02\ \text{s}$. Horizontal: $x = 15 \times 2.02 \approx 30.3\ \text{m}$.  
> (b) $v_x = 15\ \text{m/s}$ (unchanged). $v_y = -9.8 \times 2.02 \approx -19.8\ \text{m/s}$. Speed $= \sqrt{15^2 + 19.8^2} \approx 24.8\ \text{m/s}$.  
> (c) Displacement $= \sqrt{30.3^2 + 20^2} \approx 36.3\ \text{m}$ (a straight arrow from start to finish). The curved path is longer, so **distance > $|\Delta\vec r|$**.  
> (d) The fall time stays 2.02 s because the vertical table is unchanged. The range doubles to about 60.6 m. Both directions share one clock, and the sideways speed does not affect the fall.

> [!question] **Problem 4 — Same size of acceleration, different story**  
> Car A speeds up in a straight line from rest to $10\ \text{m/s}$ in $5\ \text{s}$. Car B drives around a flat circular curve of radius $50\ \text{m}$ at a steady $10\ \text{m/s}$.  
> (a) Find each car's acceleration magnitude and direction.  
> (b) Car B completes one full lap. What are its displacement, distance, and average velocity for the lap?  
> (c) If B's speed doubles on the same curve, what happens to $a$?

> [!check]- Answer & Why  
> (a) Car A: $a = \Delta v/\Delta t = 10/5 = 2\ \text{m/s}^2$, along its velocity. Car B: $a = v^2/r = 100/50 = 2\ \text{m/s}^2$, directed **inward**, perpendicular to its velocity. The sizes match but the directions and effects differ: A changes speed, B changes direction.  
> (b) Displacement $= 0$ (back at the start). Distance $= 2\pi(50) \approx 314\ \text{m}$. Average velocity $= 0$. Average speed is still $10\ \text{m/s}$.  
> (c) $a \propto v^2$, so doubling $v$ gives $4\times$, or $8\ \text{m/s}^2$. A full-lap average hides this: the average acceleration over a lap is also zero, yet the instantaneous $a$ is never zero. Use short windows for instantaneous values.

### Novel Transfer Challenge

> [!question] **The Ferris wheel release**  
> A Ferris wheel has radius $10\ \text{m}$, and its centre is $12\ \text{m}$ above the ground. It turns at a steady rim speed of $5\ \text{m/s}$. A rider at the very top lets go of a small ball. Treat the ball as a particle and ignore air resistance.  
> (a) What is the rider's acceleration (size and direction) just before release?  
> (b) What is the ball's velocity at the moment of release? Does it fly "outward" (upward)?  
> (c) How long does the ball take to reach the ground, and how far horizontally does it travel?  
> (d) What is the ball's acceleration just after release? Compare with (a).

> [!check]- Answer & Why  
> (a) Uniform circular motion: $a = v^2/r = 25/10 = 2.5\ \text{m/s}^2$, directed toward the centre, which at the top is **downward**.  
> (b) The ball leaves along the tangent. At the top, the tangent is horizontal, so $\vec v = 5\ \text{m/s}$ horizontally and $v_y = 0$. It does **not** fly radially outward.  
> (c) The release point is $12 + 10 = 22\ \text{m}$ above ground, so this is a horizontal launch. Vertical (down negative): $-22 = -\tfrac12(9.8)t^2 \Rightarrow t \approx 2.12\ \text{s}$. Horizontal: $x = 5 \times 2.12 \approx 10.6\ \text{m}$. The ball's impact velocity is about $v_x=5$, $v_y \approx -20.8\ \text{m/s}$.  
> (d) $a = 9.8\ \text{m/s}^2$ downward, which is a jump from $2.5$ to $9.8$. While on the wheel, the rider's acceleration is set by the circular path (the seat holds them on it). Once free, only gravity sets the ball's acceleration. Horizontal velocity stays constant, and the vertical and horizontal motions run on one clock. The same toolkit covers all of it: a frame with signs, tangent velocity, $a=v^2/r$, and two projectile tables.


# Newton's Laws and the Free-Body Diagram

## Force as Interaction and the Law of Inertia

## Force as Interaction and the Law of Inertia

### Advance Organizer

**Where this fits.** Chapters 0 and 1 gave you the language of motion. Vectors are arrows with components, and velocity and acceleration are rates of change. That language only *describes* motion. This chapter asks **why** an object moves the way it does. This unit gives the first and simplest answer: what happens when nothing changes an object's motion.

**The problem it solves.** Everyday experience suggests that motion needs continuing effort: stop pushing a shopping cart and it stops. Taken at face value, that belief makes every later mechanics problem harder. This unit replaces it with a model you can check by counting arrows.

**Refreshers (one sentence each).**

- *Vectors as arrows (ch00.it06):* a vector has a length and a direction, and several vectors add tip to tail.
- *Velocity and acceleration (ch01.it02):* velocity is how fast position changes, and acceleration is how fast velocity changes, so "constant velocity" means acceleration is zero.

**Three ideas introduced here:** a *force* is a push or pull from a named agent, the *net force* is the vector sum of all forces on an object, and *Newton's first law* says what a zero net force does, and in which reference frames that holds.

> **Sourcing note.** Newton's first law (Law I in his *Principia*, 1687) and Galileo's earlier smooth-plane reasoning are standard textbook history. Every physical claim below is standard classical mechanics, so no `[Inference]` or `[Unverified]` labels are needed. Where a model is only an approximation, that is stated explicitly.

---

> [!question] Entry Prediction  
> A hockey puck sits on very smooth ice. A player taps it once, and it leaves the stick moving at $4\ \text{m/s}$. **After it has left the stick**, nobody touches it, and (to a good approximation) air resistance and ice friction are negligible. Which describes its motion best?  
> (A) It slows steadily because the "push from the stick" gets used up.  
> (B) It keeps moving at $4\ \text{m/s}$ in a straight line.  
> (C) It speeds up for a moment, then settles to $4\ \text{m/s}$.
>
> Commit to an answer and a one-sentence reason before reading on.
>
> > [!check]- Answer & Why  
> > **(B).** Once the stick loses contact, no agent pushes or pulls the puck sideways. With nothing acting along the ice, nothing changes its velocity. Option (A) is the *impetus* idea: it treats the push as a supply stored in the puck. Nothing is stored. Option (C) invents an agent that is not present. You will see below why (B) holds and how to check any similar claim.

---

### Intuition to Formalism (Concreteness Fading)

#### Stage 1: Concrete (a puck on ice)

Picture the puck gliding after the tap. **Ask who or what is touching or pulling on it.**

- **Earth** pulls it downward.
- **The ice** pushes it upward.
- Along the direction of travel, **nothing** is pushing or pulling. The stick has left, and we ignore air and friction.

Each item is a **force**: a push or pull exerted *on* the object *by* a specific other object, called the **agent**. "The puck's motion" is not an agent. A force always has a named agent, a direction and a strength.

We need a measuring scale for strength. For now, use a temporary unit, **fu** (force unit). The standard SI name for the unit arrives in a later unit, so do not worry about its definition yet.

#### Stage 2: Representational (force arrows)

Draw the puck as a dot (the point-particle model from chapter 1) and draw **one arrow per agent**, with arrow length proportional to strength.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 230" role="img" aria-labelledby="t1">  
 <title id="t1">Side view of a gliding puck: vertical force arrows cancel, no horizontal agent (svg_diagram)</title>  
 <line x1="20" y1="150" x2="540" y2="150" stroke="currentColor" stroke-width="2" />  
 <text x="440" y="175" font-size="13" fill="currentColor">ice (agent)</text>  
 <circle cx="200" cy="138" r="10" fill="currentColor" />  
 <text x="170" y="195" font-size="13" fill="currentColor">puck (point)</text>  
 <line x1="200" y1="125" x2="200" y2="55" stroke="currentColor" stroke-width="3" marker-end="url(#ah)" />  
 <text x="212" y="70" font-size="13" fill="currentColor">push by ice: 10 fu up</text>  
 <line x1="200" y1="150" x2="200" y2="220" stroke="currentColor" stroke-width="3" marker-end="url(#ah)" transform="translate(0,0)" />  
 <text x="212" y="215" font-size="13" fill="currentColor">pull by Earth: 10 fu down</text>  
 <line x1="260" y1="138" x2="380" y2="138" stroke="currentColor" stroke-width="2" stroke-dasharray="6 4" marker-end="url(#ah)" />  
 <text x="270" y="125" font-size="13" fill="currentColor">velocity 4 m/s (not a force)</text>  
</svg>

Two things to notice:

1. The dashed arrow is **velocity**, not a force. Forces and velocities are different kinds of vectors. Never draw velocity as a force arrow.
2. There is **no horizontal force arrow**, and that absence is the physical content of the diagram.

The **net force** is the vector sum of all force arrows on the object. Taking up as positive, the vertical sum is $+10 + (-10) = 0$ fu, and the horizontal sum is $0$ fu. So the **net force is zero**.

#### Stage 3: Abstract (the rule)

> **Newton's first law (law of inertia).** If the net force on an object is zero, its velocity does not change: it stays at rest or keeps moving in a straight line at constant speed.
>
> Equivalent statement (the contrapositive, which is useful for reading motion): **if an object's velocity is changing, some agent is exerting a nonzero net force on it.**

*How much* the velocity changes for a given net force is the subject of the next unit (ch02.it02). Here you only need the yes/no link: zero net force goes with constant velocity, and constant velocity tells you the net force is zero.

---

### Worked Example 1: Steady car on a straight, level road

A car cruises at a constant $25\ \text{m/s}$ eastward. Two horizontal agents act on it: the **road** pushes it forward through the tyres (the drive force), and the **air and tyres** resist its motion (a backward force). The drive force is $800$ fu. **Find the resistance force.**

1. **Set the reference frame.** The origin is the road, east is $+x$, and the clock runs forward.  
   *Why:* signs only mean something once a positive direction is fixed.
2. **List the agents, then write signed components.** Drive is $+800$ fu. Resistance is unknown, so call it $R$ (it points west, so it is negative).  
   *Why:* naming agents first prevents inventing forces such as "the car's motion."
3. **Read the motion.** Velocity is constant, so acceleration is zero (ch01.it02).  
   *Why:* this is the first law read backward: constant velocity means the net force is zero.
4. **Set the net force to zero.**

   $$
   800 + R = 0 \;\Rightarrow\; R = -800\ \text{fu}
   $$

   *Why:* one linear equation, rearranged for one unknown.
5. **Interpret.** The resistance is $800$ fu pointing west, equal in size and opposite to the drive.  
   *Why:* arrows that sum to zero must cancel, so the car cruises. It does not need an *unbalanced* forward force to keep moving.

**Sense-check.** If the driver pressed the accelerator harder, drive would exceed resistance, the net force would be nonzero, and the speed would change. That is what the contrapositive predicts.

---

### Worked Example 2: Two pushes and a third that cancels them (2D)

A puck glides across the ice in a straight line. Two sticks (agents) push on it at the same moment: stick A with $3$ fu east and stick B with $4$ fu north. A third push C is added so the puck **keeps gliding in a straight line at constant speed**. Find C.

1. **Write the known components** as $(x, y)$ with east and north positive: $A=(3,0)$ and $B=(0,4)$.
2. **Apply the first law.** Constant velocity means the net force is zero: $A + B + C = (0,0)$.
3. **Solve component by component.**

   $$
   C_x = -3,\qquad C_y = -4
   $$

   *Why:* a vector sum is zero only if each component sum is zero.
4. **Find its size** with the Pythagorean theorem: $|C| = \sqrt{3^2+4^2} = 5$ fu.
5. **Find its direction.** The angle is $\tan^{-1}(4/3)\approx 53.1^\circ$ **south of west**, because both components are negative.

The three arrows placed tip to tail should close into a loop, which is the geometric meaning of a zero sum.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 400 240" role="img" aria-labelledby="t2">  
 <title id="t2">Tip-to-tail closed triangle: A (3 east), B (4 north), C (5 at 53.1 degrees south of west) sum to zero (svg_diagram)</title>  
 <line x1="60" y1="200" x2="180" y2="200" stroke="currentColor" stroke-width="3" marker-end="url(#ah2)" />  
 <text x="105" y="222" font-size="13" fill="currentColor">A = 3 fu east</text>  
 <line x1="180" y1="200" x2="180" y2="40" stroke="currentColor" stroke-width="3" marker-end="url(#ah2)" />  
 <text x="190" y="125" font-size="13" fill="currentColor">B = 4 fu north</text>  
 <line x1="180" y1="40" x2="60" y2="200" stroke="currentColor" stroke-width="3" marker-end="url(#ah2)" />  
 <text x="52" y="110" font-size="13" fill="currentColor">C = 5 fu</text>  
</svg>

The tip of C lands exactly on the tail of A. A closed loop means a zero net force.

---

### Faded Examples (you complete more each time)

> [!question] Faded 1: Crate at steady speed  
> A crate slides east at a constant $2\ \text{m/s}$ across a floor. A worker pushes it east with $120$ fu. The only other **horizontal** agent is the floor, which resists. Taking east as positive: (a) write the net-force equation, and (b) find the floor's force on the crate, including its sign.
>
> > [!check]- Answer & Why  
> > (a) $120 + F_{\text{floor}} = 0$ (constant velocity, so the net force is zero). (b) $F_{\text{floor}} = -120$ fu, meaning $120$ fu pointing west. *Why:* the worker's push does not "make the crate move." It exactly balances the floor's resistance, so the velocity does not change.

> [!question] Faded 2: Find the missing push  
> Two agents push a puck that glides at constant velocity: $P=(6,2)$ fu and $Q=(-2,-5)$ fu. A third agent $S$ also pushes. Find the components and size of $S$.  
> *Hint: set each component of the sum to zero.*
>
> > [!check]- Answer & Why  
> > $x$: $6-2+S_x=0 \Rightarrow S_x=-4$. $y$: $2-5+S_y=0 \Rightarrow S_y=+3$. So $S=(-4,3)$ fu and $|S|=\sqrt{16+9}=5$ fu. *Why:* the first law says constant velocity implies a zero sum, and a vector sum is zero only if both component sums are zero.

> [!question] Faded 3: Read the forces from the motion  
> A box on a flat table sits at rest. List the vertical agents and their directions, and state the relation between their strengths **using only the first law**. Do not use any formula for "weight."
>
> > [!check]- Answer & Why  
> > Agents: Earth pulls down, and the table pushes up. The box is at rest, so its velocity (zero) is not changing, which means the net force is zero. Taking up as positive, $F_{\text{table}} + F_{\text{Earth}} = 0$, so the two strengths are equal. *Why:* the first law lets you deduce a force relation from the observed motion. No formula for the size of either force is needed or used.

---

### First-Principles Mechanism & Misconceptions

**Why zero net force means constant velocity.** A change in velocity is an acceleration (ch01.it02). A change needs a cause, and the only causes we recognise in mechanics are forces from agents. Take the agents away or let them cancel, and no cause for a change remains. This is a statement about nature, not a definition, and it was established by experiment and reasoning, notably Galileo's smooth-plane arguments and Newton's formulation.

#### Misconception 1: "Motion needs a force stored in the object" (impetus)

**Predict.** A puck is hit on rough ice, on smoother ice and on nearly frictionless ice. Does it travel farther, shorter or the same distance in each case?

**Refute.** Sliding distance **increases** as the surface gets smoother. Follow the trend to the limit: on ice with no resistance at all, the puck never slows, and the trend predicts it keeps its velocity indefinitely. If the "stored push" idea were right, the surface would not matter, but it matters a great deal. What stops a real puck is a **resisting agent** (friction and air), not the exhaustion of something inside it.

**Repair.** Replace "the puck has a push in it" with "the puck keeps its velocity unless an agent changes it." The tap from the stick was a force that **changed** the velocity during contact. Once contact ends, the force is gone but the velocity remains.

#### Misconception 2: "Constant velocity needs a net forward force"

**Predict.** A car cruises at steady speed. Is the forward drive force larger than, equal to, or smaller than the backward resistance?

**Refute.** Worked Example 1 gives $+800 + R = 0$, so the two are **equal and opposite**. If the drive force were *larger*, the sum would be nonzero and the speed would keep changing. That would contradict "steady speed."

**Repair.** Forces relate to **changes** in velocity, not to velocity itself. Steady motion does not mean "no forces." It means the forces **cancel**.

#### Boundary condition: inertial frames

The first law holds only in certain reference frames. An **inertial frame** is a frame in which an object with zero net force keeps a constant velocity. Any frame moving at constant velocity relative to an inertial frame is also inertial.

**Where it breaks.** Stand inside a bus that is braking hard and watch a ball on the smooth floor. Relative to the *bus*, the ball starts rolling forward, so its velocity changes, yet no agent pushes it. In the bus frame, the first law fails. The reason is that the **bus frame itself is accelerating**, so it is not inertial. Relative to the *road*, the ball keeps moving at its original velocity while the bus slows beneath it.

Earth's surface is an inertial frame only **approximately** (it rotates and orbits). For everyday-scale motions the error is tiny, and we treat the ground as inertial throughout this course.

```mermaid
flowchart TD
    A[Choose an object and an inertial frame] --> B[List every agent acting on it, one arrow each]
    B --> C[Add the arrows as vectors: net force]
    C --> D{Net force zero?}
    D -- Yes --> E[Velocity constant: at rest or straight line at steady speed]
    D -- No --> F[Velocity must be changing: how much is ch02.it02]
    F --> G[Check: is the frame accelerating? If so, relabel the frame]
```

---

### Contrasting Cases

| Case | Agents acting | Net force | Velocity behaviour | First-law reading |
| --- | --- | --- | --- | --- |
| **Gliding puck** (flat ice, negligible friction) | Earth (down), ice (up) | Zero | Constant, straight line | Fits |
| **Car cruising** at steady speed | Road (forward), air and tyres (backward), plus vertical pair | Zero | Constant | Fits: drive equals resistance |
| **Box at rest on a table** | Earth (down), table (up) | Zero | Zero (unchanging) | Fits: rest is constant velocity of zero |
| **Puck leaving a moving stick** (during contact) | Stick pushing, ice and Earth vertical pair | **Nonzero** | Velocity changing | Contrapositive: change implies a nonzero net force |
| **Ball in a braking bus (bus frame)** | None visible horizontally | Zero | Ball seems to speed up | **Non-example:** the frame is accelerating, so the law is not applicable there |

**What to extract.** The top three rows look different (moving versus resting, with and without applied forces), but all have zero net force. The fourth row shows the opposite case. The last row looks like a first-law violation, but it only shows that the bus frame is not inertial.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> State Newton's first law, and explain in two or three sentences why a puck that has left the stick keeps moving without anything "pushing it forward."
>
> > [!check]- Answer & Why  
> > If the net force on an object is zero, its velocity does not change. After the stick leaves, no agent pushes or pulls the puck horizontally. The vertical pull of Earth and push of the ice cancel. With no net force there is no cause for the velocity to change, so it persists. The forward "push" was only needed to *change* the velocity during contact.

> [!question] 2. Discrimination  
> A cyclist is moving at a constant $6\ \text{m/s}$ on a flat straight road. A friend says, "There must be a net forward force, otherwise the bicycle would not be moving." Is this correct? Give your reasoning using force arrows.
>
> > [!check]- Answer & Why  
> > It is incorrect. Constant velocity means zero acceleration, so the net force is zero. The forward drive from the road (via the tyres) is balanced by backward resistance (air and tyres) of equal strength. Forces relate to velocity *changes*, not to velocity itself. If the net force were forward, the cyclist would be speeding up.

> [!question] 3. Novel transfer  
> A puck glides at constant velocity while three agents push it horizontally: $F_1 = (5,-1)$ fu, $F_2 = (-2,4)$ fu and $F_3$. (a) Find $F_3$. (b) Find its magnitude. (c) Why would your answer be meaningless if you measured the puck's motion from a frame sitting on an accelerating train?
>
> > [!check]- Answer & Why  
> > (a) $x$: $5-2+F_{3x}=0 \Rightarrow F_{3x}=-3$. $y$: $-1+4+F_{3y}=0 \Rightarrow F_{3y}=-3$. So $F_3=(-3,-3)$ fu. (b) $|F_3|=\sqrt{9+9}=3\sqrt{2}\approx 4.24$ fu. (c) The first law holds only in inertial frames. In the accelerating-train frame, the puck would appear to change velocity even though the net force is zero, so "velocity is constant" no longer corresponds to "net force is zero" there.

> [!question] 4. Spiral link (ch01.it05, projectiles; ch00.it06, vectors)  
> In the projectile unit you treated horizontal and vertical motion independently, with a **constant horizontal velocity** and a vertical acceleration of $g$. Use the first law to explain why the horizontal velocity of an ideal projectile (negligible air resistance) is constant. Then explain why the vertical velocity is not. Name the agent(s) involved.
>
> > [!check]- Answer & Why  
> > Horizontally, after launch the only agent acting on an ideal projectile is Earth, and its pull is vertical. The horizontal force components sum to zero, so by the first law the horizontal velocity stays constant, which explains why independent horizontal motion looked like "uniform motion" in ch01.it05. Vertically, Earth's pull is unbalanced (nothing pushes up on the flying object), so the net force is nonzero and the vertical velocity must change. That matches the downward acceleration you used. *How much* it changes, and why it equals $g$, comes from the next unit. The component-splitting you used in ch00.it06 is what lets you apply the first law separately in each direction.

---

### Retention Anchors

**Primitives**

- **Force:** a push or pull *on* an object *by* a named agent. It is a vector (strength and direction).
- **Net force:** the vector sum of every force arrow on the object, added component by component or tip to tail.
- **Newton's first law:** zero net force means constant velocity (rest is constant velocity of zero).
- **Inertial frame:** a frame in which the first law holds. Frames accelerating relative to one do not qualify.

**Causal edges**

- Agents present → force arrows → vector sum → net force.
- Net force zero → velocity unchanged. Velocity changing → net force nonzero (the contrapositive).
- Frame accelerating → apparent velocity changes with no agent → the first law fails in that frame.

**Refuted misconceptions**

- ❌ Motion needs a force stored in the object (impetus) → ✅ smoother ice means longer travel, and what stops real pucks is a resisting agent.
- ❌ Steady velocity needs a net forward force → ✅ at steady cruise, drive and resistance cancel and the sum is zero.

**Next:** ch02.it02, where *how much* the velocity changes for a given nonzero net force is worked out.

## Second Law: Net Force Changes Velocity

## Second Law: Net Force Changes Velocity

### Advance Organizer

**Where this fits.** Chapter 2 is about the link between pushes and motion. Last unit (ch02.it01) gave you two tools. A *force* is a push or pull by a named agent. A *net force* is the vector sum of all the forces on an object, and if it is zero the velocity does not change.

**The problem this unit solves.** The first law only handles the case "net force is zero." Now the net force is *not* zero. How much does the velocity change, and in what direction?

**Refresher from earlier units.** Time-stepping (ch00.it07) means you rebuild motion by repeating *new = old + rate × Δt*. Circular motion (ch01.it06) showed that a constant-speed turn still has an acceleration pointing inward. We will reuse both.

**What you will build:** one rule that connects the push to the change in velocity, in numbers, step by step.

---

> [!question] Entry Prediction  
> A puck slides on slick ice at 2 m/s in the $+x$ direction. Looking down from above, you start a steady 1.0 N push in the $+y$ direction (sideways). The puck has mass 0.50 kg. Which happens?  
> (a) It immediately slides straight along $+y$.  
> (b) It keeps moving along $+x$ as if nothing happened.  
> (c) It keeps moving in $+x$ while also picking up speed in $+y$, so the path bends gradually.
>
> Commit to an answer before you scroll.

> [!check]- Answer & Why  
> **(c).** The push does not redirect the puck. It adds a little $+y$ velocity every second. The $+x$ velocity is untouched because nothing pushes in $x$. Early on the path is almost along $+x$, then it bends steadily toward $+y$. Answer (a) is a common intuition, but it assumes the puck "goes where it is pushed." The next sections show why that is wrong.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: two carts, one push

Push an empty shopping cart for one second, then push a cart full of groceries with the same effort for one second. The empty cart ends up moving noticeably faster. The full cart changed its velocity less.

This gives the first new idea. **Mass** is a measure of how strongly an object resists changes in its velocity. A bigger mass means the same push produces a smaller change in velocity. We measure mass in kilograms (kg).

The second idea is a unit. We need a unit of force so we can write numbers like "2 N." One **newton** (N) is defined as the push that changes the velocity of a 1 kg object by 1 m/s every second:

$$
1\ \text{N} = 1\ \text{kg·m/s}^2
$$

Check it against the units you already know. Force divided by mass should give acceleration, and $\dfrac{\text{kg·m/s}^2}{\text{kg}} = \text{m/s}^2$. That is exactly the unit of acceleration, so the units are consistent.

#### Worked Example: the sideways push, traced step by step

**Setup.** The puck has mass $m = 0.50$ kg, starts at the origin, and has velocity $(2.0,\ 0)$ m/s. The only horizontal force is a steady 1.0 N push in $+y$. We look at horizontal motion only, from above. Up-and-down effects are handled in a later unit, so we do not model them here. We use time steps of $\Delta t = 1$ s.

**Step 1: find the acceleration, one component at a time.**

- $x$: the net force is 0, so $a_x = 0/0.50 = 0$ m/s².
- $y$: the net force is 1.0 N, so $a_y = 1.0/0.50 = 2.0$ m/s².

*Why:* each component of the push only changes the matching component of velocity, and the mass divides the push into an acceleration.

**Step 2: update the velocity.** Use *new = old + rate × Δt*, with acceleration as the rate. Each second, $v_y$ grows by $2.0 \times 1 = 2.0$ m/s.

**Step 3: update the position.** Use the average of the old and new velocity over the step (the trapezium area from earlier). This is exact when acceleration is constant.

| Time (s) | $v_x$ (m/s) | $v_y$ (m/s) | Δ$x$ (m) | Δ$y$ (m) | Position $(x,\ y)$ (m) |
| --- | --- | --- | --- | --- | --- |
| 0 | 2 | 0 | — | — | (0, 0) |
| 1 | 2 | 2 | 2 | $\frac{0+2}{2}=1$ | (2, 1) |
| 2 | 2 | 4 | 2 | $\frac{2+4}{2}=3$ | (4, 4) |
| 3 | 2 | 6 | 2 | $\frac{4+6}{2}=5$ | (6, 9) |

*Check:* the $y$ column should follow $\tfrac12 a_y t^2 = t^2$, which gives 1, 4, 9. It does.

(svg_diagram) Representational view: the path from the table.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 400 300" role="img" aria-labelledby="pathTitle">  
 <title id="pathTitle">(svg_diagram) Puck path under a constant sideways push: the path bends gradually toward +y</title>  
 <line x1="40" y1="260" x2="330" y2="260" stroke="currentColor" stroke-width="1.5" />  
 <line x1="40" y1="260" x2="40" y2="25" stroke="currentColor" stroke-width="1.5" />  
 <text x="335" y="275" font-size="12" fill="currentColor">x (m)</text>  
 <text x="46" y="28" font-size="12" fill="currentColor">y (m)</text>  
 <polyline points="40,260 85,254 130,236 175,206 220,164 265,110 310,44" fill="none" stroke="currentColor" stroke-width="2" />  
 <circle cx="40" cy="260" r="4" fill="currentColor" />  
 <circle cx="130" cy="236" r="4" fill="currentColor" />  
 <circle cx="220" cy="164" r="4" fill="currentColor" />  
 <circle cx="310" cy="44" r="4" fill="currentColor" />  
 <text x="50" y="280" font-size="11" fill="currentColor">t=0 s, v=(2, 0)</text>  
 <text x="140" y="256" font-size="11" fill="currentColor">t=1 s, v=(2, 2)</text>  
 <text x="232" y="180" font-size="11" fill="currentColor">t=2 s, v=(2, 4)</text>  
 <text x="300" y="38" font-size="11" text-anchor="end" fill="currentColor">t=3 s, v=(2, 6)</text>  
</svg>

*Reading the picture:* the direction of motion at each dot is the direction of its velocity. It tilts from 0° to about 45°, then 63°, then 72° above the $x$ axis ($\tan^{-1}(2/2)$, $\tan^{-1}(4/2)$, $\tan^{-1}(6/2)$). The force never changed direction. The *velocity* gradually turned toward it.

#### Abstract: the invariant rule

Every step above was the same two moves:

$$
\Sigma F_x = m\,a_x,\qquad \Sigma F_y = m\,a_y
$$

Here $\Sigma F$ ("sigma F") means the net force, the vector sum of every push on the object. Each component is handled separately. Equivalently, $a = \Sigma F / m$, so acceleration points the same way as the net force and shrinks as mass grows.

```mermaid
flowchart LR
  A["Net force ΣF (vector sum of pushes)"] -->|"divide by m"| B["Acceleration a"]
  B -->|"multiply by Δt"| C["Change in velocity Δv"]
  C -->|"v_new = v_old + Δv"| D["New velocity"]
  D -->|"average velocity × Δt"| E["New position"]
  E -->|"re-check pushes, repeat"| A
```

#### Faded Example 1: you fill in the key steps

A puck of mass $m = 2.0$ kg has velocity $(0,\ 3.0)$ m/s. A steady net force of $(4.0,\ 0)$ N acts on it, and $\Delta t = 1$ s.

> [!question]  
> Find the acceleration, then the velocity after 1 s and after 2 s.

> [!check]- Answer & Why  
> $a_x = 4.0/2.0 = 2.0$ m/s² and $a_y = 0/2.0 = 0$.  
> After 1 s: $v = (0 + 2.0,\ 3.0) = (2.0,\ 3.0)$ m/s.  
> After 2 s: $v = (4.0,\ 3.0)$ m/s.  
> The $y$ velocity never changes because there is no force in $y$. The puck was moving along $+y$, got a sideways push in $+x$, and its path bends. This is the same pattern as the worked example, with the roles of $x$ and $y$ swapped.

#### Faded Example 2: you set up the components

A puck of mass 1.0 kg is at rest. Agent A pushes it with $(6.0,\ 0)$ N. Agent B pushes it with 5.0 N at 53.1° above the $+x$ axis, so B's components are $(3.0,\ 4.0)$ N, because $\cos 53.1° = 0.6$ and $\sin 53.1° = 0.8$.

> [!question]  
> Find the net force, the acceleration, and the velocity after 2 s.

> [!check]- Answer & Why  
> Net force by components: $\Sigma F_x = 6.0 + 3.0 = 9.0$ N and $\Sigma F_y = 0 + 4.0 = 4.0$ N.  
> Acceleration: $a = (9.0,\ 4.0)/1.0 = (9.0,\ 4.0)$ m/s².  
> Velocity after 2 s: $(0,0) + (9.0,\ 4.0)\times 2 = (18,\ 8)$ m/s.  
> *Why add components first:* the rule uses the *net* force. Applying $F = ma$ to each push separately and then forgetting to combine them is the usual slip.

---

### First-Principles Mechanism & Misconceptions

#### Why the rule has this shape

Think of the puck as a point carrying a velocity. A force gives it a small velocity change in every time step. A steady net force means the *same* $\Delta v$ every second. Mass sets the exchange rate: with $a = \Sigma F/m$, doubling the mass halves the velocity change per second for the same push.

The new velocity is the old velocity plus the change, so a force **modifies** velocity. It does not set it. The puck carries its old velocity forward and the force edits it step by step. That is why the path in the worked example bends gradually.

**Boundary conditions (when this model applies):**

- **Constant mass.** The form $\Sigma F = ma$ assumes the mass does not change during the motion.
- **Inertial frame.** It assumes a frame where Newton's first law holds, meaning a frame that is not itself accelerating.
- **Point particle.** It treats the object as a single point, as in the point-particle model from the kinematics chapter.

When any of these fails, the rule above gives wrong predictions.

#### Misconception 1: "Force is proportional to velocity"

**Predict.** Two 0.50 kg pucks get the same 1.0 N sideways push for 1 s. Puck P moves at 2 m/s and puck Q at 20 m/s along $+x$. Which one gets the bigger change in velocity?

> [!question]  
> Decide, then compute $\Delta v$ for each.

> [!check]- Answer & Why  
> **Refute.** Both have $a_y = 1.0/0.50 = 2.0$ m/s², so both get $\Delta v_y = 2.0$ m/s. The velocity *change* is identical.  
> Puck P ends at $(2,\ 2)$ m/s and Puck Q at $(20,\ 2)$ m/s. Q's path bends less *visibly*, but its sideways velocity gain is the same.  
> **Repair.** Force sets the *rate of change* of velocity, not the velocity. A steady net force adds the same $\Delta v$ each second at any speed. A moving object with zero net force keeps its velocity without any push (first law).

#### Misconception 2: "Objects always move in the direction of the net force"

**Predict.** You toss a ball straight up at 9.8 m/s. Ignore air. The only force is Earth's downward pull. Is the ball moving *down* during the first second?

> [!question]  
> Use "up is positive." The acceleration is $-9.8$ m/s². Compute the velocity at $t=0,\ 0.5,\ 1,\ 2$ s.

> [!check]- Answer & Why  
> $v = 9.8 - 9.8\,t$, giving $+9.8,\ +4.9,\ 0,\ -9.8$ m/s.  
> **Refute.** The force points down the entire time, yet the ball moves *up* for the first second. At $t = 0.5$ s the velocity is $+4.9$ m/s, upward, with a downward net force.  
> **Repair.** The net force sets the direction of the *change* in velocity (the acceleration), not the direction of motion. A downward $\Delta v$ added to an upward velocity first shrinks it, reaches zero at the top, and then makes it negative. At the top, $v = 0$ but the net force is still downward, because the velocity is still changing.

---

### Contrasting Cases

All cases use a 0.50 kg puck with velocity $(2,\ 0)$ m/s and a 1 s time step.

| Case | Net force (N) | $a$ (m/s²) | Velocity after 1 s (m/s) | What happened |
| --- | --- | --- | --- | --- |
| A: push along motion | (1.0, 0) | (2, 0) | (4, 0) | Speeds up, path stays straight |
| B: push against motion | (−1.0, 0) | (−2, 0) | (0, 0) | Slows to a stop (velocity can reach zero while force is nonzero) |
| C: push sideways | (0, 1.0) | (0, 2) | (2, 2) | Speed and direction both change; path bends |
| D: heavier puck, 2.0 kg, same sideways push | (0, 1.0) | (0, 0.5) | (2, 0.5) | Same push, smaller bend: more mass resists more |
| **Non-example E:** two equal opposite pushes | (1.0, 0) + (−1.0, 0) = (0, 0) | (0, 0) | (2, 0) | Pushes exist, but the *net* force is zero, so nothing changes. This is the first law |

**What varies, what stays fixed.** The direction of the net force relative to the velocity decides whether the puck speeds up (A), slows down (B), or bends (C). The mass decides how big the change is (C vs D). Case E shows that individual pushes do not change velocity unless their sum does.

*A tempting false rule* is "velocity = force × something," so that a force of 1.0 N would hold the puck at a fixed speed. Case A refutes it: the force of 1.0 N did not hold the speed fixed, it kept adding 2 m/s every second.

---

### Exit Check (Unassisted Production)

> [!question]  
> **1. Mechanism recall.** In your own words, what does a steady net force do to an object's velocity each second, and what does mass change about that?

> [!check]- Answer & Why  
> A steady net force adds the same change in velocity every second, namely $\Delta v = (\Sigma F/m)\,\Delta t$ in the direction of the net force. A larger mass divides the same force into a smaller acceleration, so the velocity changes more slowly. The velocity is edited step by step; it is never replaced by the force.

> [!question]  
> **2. Discrimination.** A ball tossed upward has just reached its highest point and is momentarily at rest (ignore air). Which is true at that instant?  
> (a) The net force is zero because the velocity is zero.  
> (b) The net force is downward and the acceleration is $-9.8$ m/s².  
> (c) The net force is upward because the ball was just moving up.

> [!check]- Answer & Why  
> **(b).** The net force depends on what is pushing or pulling right now, not on velocity. Earth's pull has not gone away, so the acceleration is still $-9.8$ m/s². Option (a) confuses "zero velocity" with "zero net force." Option (c) mixes up direction of motion with direction of force (Misconception 2).

> [!question]  
> **3. Novel transfer.** A 0.40 kg puck at the origin moves with velocity $(-3.0,\ 0)$ m/s. A steady net force of $(1.2,\ 1.6)$ N acts on it. Find its acceleration, its velocity after 1 s, and its position after 1 s. Is it moving in the direction of the force at $t = 1$ s?

> [!check]- Answer & Why  
> $a = (1.2/0.40,\ 1.6/0.40) = (3.0,\ 4.0)$ m/s².  
> Velocity at 1 s: $(-3.0 + 3.0,\ 0 + 4.0) = (0,\ 4.0)$ m/s.  
> Position: $\Delta x = \frac{-3.0 + 0}{2}\times 1 = -1.5$ m and $\Delta y = \frac{0 + 4.0}{2}\times 1 = 2.0$ m, so the puck is at $(-1.5,\ 2.0)$ m.  
> **No**, it is not moving in the force's direction. The force points up-right, but at $t=1$ s the puck is moving straight up. The force has only partly cancelled the leftward velocity so far. This is the same lesson as the rising ball.

> [!question]  
> **4. Spiral link (circular motion and time-stepping).** A 0.50 kg puck moves at a constant 4.0 m/s around a circle of radius 2.0 m. Using the inward acceleration $v^2/r$ from ch01.it06, what must the net force on it be, in size and direction? Why does that net force change the puck's *direction* without changing its *speed*?

> [!check]- Answer & Why  
> $a = v^2/r = 16/2.0 = 8.0$ m/s² toward the centre. Then $\Sigma F = ma = 0.50 \times 8.0 = 4.0$ N, directed toward the centre.  
> The net force points the same way as the acceleration, so it is sideways to the velocity at every instant. In each small time step, $\Delta v = a\,\Delta t$ is perpendicular to $v$. That turns the velocity without lengthening it, exactly like Case C but with the sideways push rotating as the puck moves. Which agents supply this 4.0 N is a question for later units. Here we only need the *net* to be 4.0 N inward.

---

### Retention Anchors

**Lean primitives**

- Mass $m$: resistance to velocity change (kg).
- $\Sigma F = ma$, applied one component at a time: $\Sigma F_x = ma_x$, $\Sigma F_y = ma_y$.
- 1 N = 1 kg·m/s².
- Boundary: constant mass, inertial frame, point particle.

**Causal edges**

- Net force → ÷ m → acceleration → × Δt → Δv → new velocity → new position → repeat.
- Net force along the velocity changes speed; net force across the velocity bends the path.
- Net force zero → Δv zero → velocity constant (first law as a special case).

**Refuted misconceptions**

- ~~Force is proportional to velocity.~~ A steady net force adds the same Δv each second at any speed.
- ~~Objects always move in the direction of the net force.~~ The force sets the direction of the *change* in velocity. A rising ball has a downward net force the whole time.

**Next:** ch02.it03 (Third Law: Pairs Act on Different Bodies).

## Third Law: Pairs Act on Different Bodies

## Third Law: Pairs Act on Different Bodies

### Advance Organizer

You already know two things:

- **A force is a push or pull by a named agent.** The *agent* does the pushing or pulling, and the *target* receives it.
- **Refresher on the Second Law:** the net force on one body sets that body's acceleration, $\Sigma\vec F = m\vec a$.

This raises a question. When the agent pushes the target, what happens to the agent?

The Third Law answers it. It lets you trace every force to a two-body interaction and stops you adding forces that belong to different bodies. The next unit uses both skills to draw free-body diagrams.

> [!question] Entry Prediction  
> A 10 000 kg truck moving at 25 m/s hits a 0.0001 kg insect hovering over the road.
>
> 1. During contact, which force is larger: the truck's on the insect, the insect's on the truck, or neither?
> 2. Which one's velocity changes more?
>
> Write down both answers, with one reason each, before opening the box.

> [!check]- Answer & Why
>
> 1. **Neither.** The two forces have the same size at every instant of contact.
> 2. **The insect's velocity changes enormously more**, because the same size of force acts on a far smaller mass.
>
> If you chose "the truck's force is larger", you probably used the visible damage as a measure of force. Damage depends on what the force does to that particular body. The experiment below separates the force from its effect.

### Intuition to Formalism (Concreteness Fading)

#### Stage 1: A concrete collision

A **force sensor** is a device that reports how hard something is pushing on its tip. Mount one on each of two carts, tips facing each other.

Cart A (2.0 kg) rolls rightward into cart B (0.5 kg), which is at rest. The track is level and smooth, so we ignore drag. Up and down forces on each cart balance, so only the horizontal push between the sensors changes its velocity.

These are idealised readings during the contact (1 ms = 0.001 s):

| Time (ms) | Size of push on A, leftward (N) | Size of push on B, rightward (N) |
| --- | --- | --- |
| 0 | 0 | 0 |
| 5 | 6 | 6 |
| 10 | 10 | 10 |
| 15 | 6 | 6 |
| 20 | 0 | 0 |

The two pushes start together, peak together and stop together. If B rolls into a resting A instead, or both carts are moving, the two readings still match each other at every instant. The shared value may be different, but it is shared.

**Try it:** hook two spring scales (such as luggage scales) together and pull. Both show the same reading, within the accuracy of the scales, even if only one person is actively pulling.

#### Stage 2: The picture at the peak

Take rightward as positive. At 10 ms:

$$
a_A = \frac{-10\ \text{N}}{2.0\ \text{kg}} = -5\ \text{m/s}^2 \qquad a_B = \frac{+10\ \text{N}}{0.5\ \text{kg}} = +20\ \text{m/s}^2
$$

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 210" width="100%" role="img" fill="currentColor" font-family="sans-serif" font-size="14" text-anchor="middle">  
<title>(svg_diagram) Colliding carts: equal and opposite forces, unequal accelerations</title>  
<rect x="170" y="55" width="150" height="75" fill="none" stroke="currentColor" />  
<rect x="320" y="55" width="80" height="75" fill="none" stroke="currentColor" />  
<text x="245" y="115">A: 2.0 kg</text>  
<text x="360" y="115">B: 0.5 kg</text>  
<line x1="318" y1="80" x2="218" y2="80" stroke="currentColor" stroke-width="3" marker-end="url(#tl-head)" />  
<line x1="322" y1="80" x2="422" y2="80" stroke="currentColor" stroke-width="3" marker-end="url(#tl-head)" />  
<text x="210" y="40">force by B on A: 10 N</text>  
<text x="440" y="40">force by A on B: 10 N</text>  
<line x1="245" y1="155" x2="205" y2="155" stroke="currentColor" stroke-width="2" stroke-dasharray="5 3" marker-end="url(#tl-head)" />  
<line x1="360" y1="155" x2="520" y2="155" stroke="currentColor" stroke-width="2" stroke-dasharray="5 3" marker-end="url(#tl-head)" />  
<text x="220" y="185">acceleration of A: 5 m/s²</text>  
<text x="450" y="185">acceleration of B: 20 m/s²</text>  
</svg>

*(svg_diagram) Solid arrows are forces and have equal length. Dashed arrows are accelerations, and B's is four times as long.*

#### Stage 3: The abstract rule

An **interaction** is one event of pushing or pulling *between two bodies*. Each interaction supplies two forces, called an **interaction pair** (or third-law pair):

$$
\vec F_{A\text{ on }B} = -\,\vec F_{B\text{ on }A}
$$

The minus sign means "same size, opposite direction". A pair always has these features:

| Feature | Meaning |
| --- | --- |
| Equal size | The same number of newtons at each instant |
| Opposite direction | The arrows point opposite ways |
| Same type | Both contact pushes, both gravity pulls, or both magnetic forces |
| Same instant | Neither force comes first |
| Different bodies | One acts on B, the other acts on A |

**The swap test:** to find a force's partner, write it as "[type] force by X on Y". Then swap X and Y and keep the type. The partner is "[type] force by Y on X".

#### Worked Example: the truck and the insect

Suppose the contact lasts 0.002 s and the force is a steady 1.25 N (illustrative values). The truck moves rightward, which we call positive.

**Step 1. Name the force, agent and target.** It is a contact push by the truck on the insect, +1.25 N.  
*Why:* you cannot swap names you have not written down.

**Step 2. Swap.** The partner is the contact push by the insect on the truck, −1.25 N.  
*Why:* one contact produces both forces.

**Step 3. Apply the Second Law to each body separately.**

$$
a_\text{insect} = \frac{+1.25}{0.0001} = +12\,500\ \text{m/s}^2 \qquad a_\text{truck} = \frac{-1.25}{10\,000} = -0.000125\ \text{m/s}^2
$$

*Why:* each body responds only to forces on itself, using its own mass. For the truck, this is the *extra* acceleration caused by the insect, on top of whatever its other forces are doing.

**Step 4. Find each velocity change**, using $\Delta v = a\,\Delta t$.

- Insect: $12\,500 \times 0.002 = +25\ \text{m/s}$. It now moves with the truck.
- Truck: $-0.000125 \times 0.002 = -0.00000025\ \text{m/s}$. This is far too small to notice.

**Conclusion:** the forces are equal. The truck has $10^8$ times the mass, so its acceleration is $10^8$ times smaller.

#### Faded Example: two skaters

Two skaters stand at rest on smooth ice. A (60 kg) is on the left and B (40 kg) is on the right. A pushes B rightward with 120 N for 0.50 s. B does not move their arms. Take rightward as positive.

Given: the contact force by A on B is +120 N.

> [!question] Fill the gaps
>
> 1. The partner force is by ____ on ____, with value ____ N.
> 2. $a_A =$ ____ and $a_B =$ ____.
> 3. After 0.50 s, $v_A =$ ____ and $v_B =$ ____.

> [!check]- Answer & Why
>
> 1. By **B on A**, **−120 N**. B needs no muscle action for this: A's hands press on B, and in that same contact B presses back on A's hands.
> 2. $a_A = -120/60 = -2.0\ \text{m/s}^2$ and $a_B = +120/40 = +3.0\ \text{m/s}^2$. Each uses its own force and its own mass.
> 3. $v_A = -1.0\ \text{m/s}$ and $v_B = +1.5\ \text{m/s}$. Both move, in opposite directions. The person who "did the pushing" rolls backward.

### First-Principles Mechanism & Misconceptions

#### Why forces come in pairs

"A pushes B" and "B pushes A" describe **one contact seen from its two sides**. When your hand presses a wall, the surfaces squash each other slightly. Your fingertip flattens because the wall is pushing on it. You cannot press hard on the wall while the wall presses only weakly on you.

This picture helps, but the exact equality is a law of nature established by experiment. It does not follow from the First or Second Law.

#### Misconception 1: "The heavier or faster body pushes harder"

> [!question] Predict  
> Make cart A much heavier and much faster, then repeat the collision. Will A's sensor and B's sensor now read differently from each other?

> [!check]- Answer & Why  
> **Refute:** no. The two colliding sensors still read equal to each other. Changing mass or speed can change *how large the shared force is*, but cannot give one side a bigger share.
>
> **Repair:** separate two questions. "How big is the force?" has one answer for both bodies. "How much does each velocity change?" depends on each body's mass and on all the forces acting on it.

#### Misconception 2: "Earth's pull and the table's push on a book are a pair"

A book rests on a table. Earth pulls it down (this pull is what we call its *weight*). The table pushes it up (a surface's push at right angles to itself is called the **normal force**).

> [!question] Predict  
> Both forces measure 5 N. Now the table and book ride in a lift that is speeding up while moving upward. Must the two forces on the book still be equal?

> [!check]- Answer & Why  
> **Refute:** no. The book accelerates upward, so the net force on it points upward. The table's push must now exceed Earth's pull. A sensor might read 6 N while Earth's pull stays 5 N. A true pair can never become unequal.
>
> **Repair:** both forces act on the **same** body (the book) and have **different** types (contact and gravity). The table's push is not automatically equal to the weight.

Here are all four forces. "Constant velocity" includes being at rest.

| Force | Lift at constant velocity | Lift accelerating upward |
| --- | --- | --- |
| Gravity by Earth on book (down) | 5 N | 5 N |
| Gravity by book on Earth (up) | 5 N | 5 N |
| Contact by table on book (up) | 5 N | 6 N |
| Contact by book on table (down) | 5 N | 6 N |

Rows 1 and 2 form one pair. Rows 3 and 4 form another. Rows 1 and 3 matched only while the book had zero acceleration.

#### Pair versus balanced forces

```mermaid
flowchart LR
    E["Earth"] <-->|"one gravity interaction = pair 1"| B["Book"]
    B <-->|"one contact interaction = pair 2"| T["Table"]
```

A **pair** is the two ends of *one* link. **Balanced forces** are forces on *one* body that add to zero, and they may arrive along *different* links, as the two forces on the resting book do.

#### Boundaries: when the rule helps and where it stops

- **On one body's force sketch, a pair never cancels**, because only one member of the pair belongs there.
- **If you add the forces on both bodies together**, the pair between them does cancel. For the carts, $-10 + 10 = 0$. Each cart still feels its own 10 N and still accelerates.
- **No agent means no partner and no force.** The backward "force" you seem to feel in a car that is speeding up has no agent. It appears because you are judging from an accelerating (non-inertial) frame.
- **Limit of the simple law:** for electric charges moving very fast or changing motion quickly, influences take time to travel, and the instant equal-and-opposite form can fail. The everyday mechanics in this course is well inside the safe range.

### Contrasting Cases

|  | Case 1: contact | Case 2: at a distance | Non-example |
| --- | --- | --- | --- |
| Situation | Your hand pushes a wall | An apple is falling | A book rests on a table |
| First force | Contact by hand on wall | Gravity by Earth on apple | Gravity by Earth on book |
| Second force | Contact by wall on hand | Gravity by apple on Earth | Contact by table on book |
| Agent and target swapped? | Yes | Yes | **No** |
| Same type? | Yes | Yes | **No** |
| Verdict | Pair | Pair, even with no touching | Balanced forces, not a pair |

Case 2 shows that Earth is pulled by the apple just as hard as the apple is pulled by Earth. Earth's mass is so large that its acceleration is undetectably small.

**Why "same type" matters:** put the book directly on the ground, so that Earth is also the supporting surface. "Gravity by Earth on book" and "contact by book on Earth" have swapped names, but they are not partners. They even point the same way, both downward. The partner of the first is "**gravity** by book on Earth", which points up.

### Exit Check (Unassisted Production)

Answer each in writing before opening its key.

> [!question] 1. Mechanism recall  
> State the Third Law, including why its two forces cannot cancel on one body's force sketch.

> [!check]- Answer & Why  
> If A exerts a force on B, then B simultaneously exerts a force of equal size, opposite direction and same type on A. The forces cannot cancel on one body's sketch because they act on **different** bodies. A sketch of B includes only the force on B.

> [!question] 2. Discrimination  
> A hand presses down with 3 N on a book resting on a table. Earth pulls the book down with 5 N, and the table pushes it up with 8 N.  
> (a) Name the partner of each of these three forces.  
> (b) Are the 8 N and 5 N forces a pair?

> [!check]- Answer & Why  
> (a) Swap agent and target, and keep the type:
>
> - Hand on book (contact, 3 N down) pairs with **book on hand** (contact, 3 N up).
> - Earth on book (gravity, 5 N down) pairs with **book on Earth** (gravity, 5 N up).
> - Table on book (contact, 8 N up) pairs with **book on table** (contact, 8 N down).
>
> (b) **No.** Both act on the book. The three forces on the book are balanced: $+8 - 5 - 3 = 0$.

> [!question] 3. Novel transfer: in space  
> An 80 kg astronaut and a 400 kg satellite are at rest relative to each other. The astronaut pushes the satellite rightward with a steady 100 N for 0.50 s. Ignore all other forces. Find both velocities afterward.

> [!check]- Answer & Why  
> Take rightward as positive. The satellite receives +100 N, so the astronaut receives −100 N.
>
> - Satellite: $a = +100/400 = +0.25\ \text{m/s}^2$, so $v = +0.125\ \text{m/s}$.
> - Astronaut: $a = -100/80 = -1.25\ \text{m/s}^2$, so $v = -0.625\ \text{m/s}$.
>
> The astronaut has one fifth of the mass and gains five times the speed. The contact time is the same for both because it is one contact.

> [!question] 4. Novel transfer: the horse's complaint  
> A horse says: "If I pull the cart with 300 N, it pulls me back with 300 N. These cancel, so we can never speed up."  
> The 200 kg cart also has a total backward force of 200 N from the road and air. Find the cart's acceleration and identify the horse's error.

> [!check]- Answer & Why  
> Only forces **on the cart** count for the cart: $+300 - 200 = +100$ N, so $a = +0.5\ \text{m/s}^2$ forward.
>
> The error is adding a force on the cart to a force on the horse to decide how one of them moves. The horse can speed up too if the ground pushes its hooves forward by more than the cart pulls it back.

> [!question] 5. Spiral link: force as interaction, and inertia  
> A puck slides at constant velocity on perfectly smooth ice after leaving the stick. A student draws a forward "force of the hit" on it. Use the agent and partner ideas to judge this, then explain why the puck keeps moving.

> [!check]- Answer & Why  
> There is no such force now. The stick is no longer touching the puck, so no agent is pushing it forward and there is no partner force to name. The stick and puck exerted a pair of forces only **during** contact.
>
> The puck keeps moving because of inertia (First Law): with zero net force, its velocity stays constant. A hit changes velocity but does not leave a stored force inside the puck.

### Retention Anchors

**Lean primitives**

- One interaction gives two forces: $\vec F_{A\text{ on }B} = -\vec F_{B\text{ on }A}$.
- **Partner:** swap agent and target, keep the type.
- **Pair:** two bodies, one interaction.
- **Balanced forces:** one body, zero net force.

**Causal edges**

- One interaction → equal and opposite forces on two bodies.
- Force on a body, plus all other forces on it → its net force.
- Net force and mass → that body's acceleration.
- Equal forces and unequal masses (with no other unbalanced forces) → unequal accelerations.

**Refuted misconceptions**

- ~~The heavier or faster body pushes harder.~~ Both sides of an interaction feel the same size of force.
- ~~Weight and normal force are a pair.~~ They act on one body, differ in type and can be unequal.
- ~~Equal and opposite means nothing can move.~~ The paired forces act on different bodies.

## Free-Body Diagrams from First Principles

## Free-Body Diagrams from First Principles

### Advance Organizer

**Goal.** Take a scene you have never seen, decide which object you are asking about, draw every force on it, and turn the drawing into two equations.

**What you already have**

- A **reference frame** (from *Frames, Position, and Displacement*) fixes which directions count as positive.
- The **Second Law** says the net force on a mass sets its acceleration: $\Sigma\vec F = m\vec a$.
- The **Third Law** says that when A pushes on B, B pushes back on A with an equal, opposite force of the same type, and the two act on *different* bodies.

**New in this unit**

1. **Choosing the system:** deciding which object the diagram is about.
2. **Force inventory:** finding every force on it.
3. **Diagram to equations:** turning arrows into signed components.

A **free-body diagram** (FBD) is a drawing of one object, shrunk to a dot, with an arrow for each force acting *on* it. "Free" means the surroundings are erased and only their pushes and pulls remain.

**When to use it.** Use it when you need an acceleration or an unknown force, the object can be treated as a point, and you watch from an **inertial frame** (a viewpoint that is not speeding up, slowing or turning, such as the ground, to a good approximation).

> [!question] Entry Prediction  
> A hockey puck has left the stick and is sliding to the right on perfectly smooth ice. Ignore air. Which forces act on it?
>
> - **A.** Gravity down, ice up, and a "force of motion" to the right
> - **B.** Gravity down and ice up only
> - **C.** Gravity down, ice up, and an arrow labelled $ma$ to the right
>
> Commit to one, and say what is causing each arrow.

> [!check]- Answer & Why  
> **B.** Earth pulls the puck down and the ice pushes it up. Nothing pushes it to the right. The stick did push it, but that push ended when contact ended.
>
> **Why A fails:** no object is supplying the "force of motion". The puck keeps moving because, by the First Law, velocity stays the same when the net force is zero.
>
> **Why C fails:** $ma$ is not a push or a pull. It is what the forces add up to. Here they add to zero, so $a = 0$.

---

### Conceptual Why + Worked Example

#### The scene

A worker pushes a 20 kg crate to the right across a level floor. Her hands push with 50 N, aimed 37° **below** horizontal. The floor rubs backward on the crate with 10 N and pushes up on it with 226 N. Earth pulls it down with 196 N. Ignore air. **Find the crate's acceleration.**

Two terms first. The floor's push at right angles to its surface is the **support push** (physicists call it the *normal force*, where "normal" means perpendicular). Its rubbing force along the surface is **friction**.

Treat all these sizes as measured values. The next unit explains where gravity's size and the support push come from.

#### Step 1: Choose the system

Draw an imaginary closed loop around the **crate alone**. What is inside is the **system**. Everything else is the surroundings.

*Why:* in $\Sigma\vec F = m\vec a$, the loop decides all three things: whose mass $m$ is, whose acceleration $\vec a$ is, and which forces go into the sum.

#### Step 2: Set the frame

Take $+x$ to the right and $+y$ up, fixed to the floor.

*Why:* every arrow needs a sign, and a sign means nothing until a positive direction is stated.

#### Step 3: Take the force inventory

First walk around the loop and ask **"What touches it?"** Each touch can supply a **contact force**. Then ask **"What acts without touching?"** These are **long-range forces**. In this unit's scenes, that means gravity.

| Force on the crate | Agent (by what?) | Kind | Direction | Size |
| --- | --- | --- | --- | --- |
| Hand push | Worker's hands | contact | 37° below $+x$ | 50 N |
| Support push | Floor | contact | $+y$ | 226 N |
| Friction | Floor | contact | $-x$ | 10 N |
| Gravity | Earth | long-range | $-y$ | 196 N |

Air also touches the crate, but we have chosen to ignore it.

*Why sweep this way:* it gives you a finite list to check, so you neither forget a force nor invent one.

#### Step 4: Draw the diagram

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 460 280" width="100%" style="max-width:460px" role="img">  
<title>Free-body diagram of the crate (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="2.5" fill="none">  
<line x1="200" y1="150" x2="200" y2="35" />  
<line x1="200" y1="150" x2="200" y2="250" />  
<line x1="200" y1="150" x2="135" y2="150" />  
<line x1="200" y1="150" x2="272" y2="204" />  
<line x1="200" y1="150" x2="290" y2="150" stroke-width="1" stroke-dasharray="4 4" />  
<path d="M230 150 A30 30 0 0 1 224 168" stroke-width="1" />  
<line x1="385" y1="60" x2="425" y2="60" stroke-width="1.5" />  
<line x1="385" y1="60" x2="385" y2="22" stroke-width="1.5" />  
</g>  
<g fill="currentColor" font-family="sans-serif" font-size="13">  
<circle cx="200" cy="150" r="6" />  
<polygon points="200,35 195,47 205,47" />  
<polygon points="200,250 195,238 205,238" />  
<polygon points="135,150 147,145 147,155" />  
<polygon points="272,204 259,201 265,193" />  
<text x="10" y="18">Crate FBD (svg_diagram)</text>  
<text x="210" y="50">floor on crate (support) 226 N</text>  
<text x="190" y="264" text-anchor="end">Earth on crate 196 N</text>  
<text x="128" y="145" text-anchor="end">floor on crate</text>  
<text x="128" y="162" text-anchor="end">(friction) 10 N</text>  
<text x="278" y="207">hands on crate 50 N</text>  
<text x="238" y="167">37°</text>  
<text x="428" y="64">+x</text>  
<text x="378" y="17">+y</text>  
</g>  
</svg>

*Arrow lengths are not to scale.* All tails start at the dot, and every label reads "**agent on system**".

#### Step 5: Split each arrow into components

Use $\cos 37^\circ \approx 0.80$ and $\sin 37^\circ \approx 0.60$.

| Force on the crate | $x$ component (N) | $y$ component (N) |
| --- | --- | --- |
| Hands | $+50(0.80) = +40$ | $-50(0.60) = -30$ |
| Support | $0$ | $+226$ |
| Friction | $-10$ | $0$ |
| Gravity | $0$ | $-196$ |
| **Sum** | $+30$ | $0$ |

*Why:* perpendicular components do not mix, so one vector equation becomes two ordinary equations.

#### Step 6: Write both equations and solve

$$
\Sigma F_x = ma_x:\qquad 40 - 10 = 20\,a_x
$$

$$
\Sigma F_y = ma_y:\qquad 226 - 30 - 196 = 20\,a_y
$$

The first gives $a_x = 1.5\ \text{m/s}^2$, to the right. Units check: $\text{N/kg} = \text{m/s}^2$.

The second gives $a_y = 0$. This matches the scene, since the crate neither sinks into the floor nor lifts off it.

Notice that the floor pushes with **226 N**, while Earth pulls with **196 N**. The floor's support is not automatically equal to gravity. Here the floor must also balance the downward part of the hand push.

#### Two arrows that do not belong

**Wrong arrow 1: the crate's push back on the hands.** The Third Law says it exists, but it acts *on the hands* and changes *their* motion. If you wrongly add it (50 N, up and to the left), the $x$ equation becomes $40 - 10 - 40 = 20a_x$, giving $a_x = -0.5\ \text{m/s}^2$. The same mistake would cancel every push anyone ever made.

**Wrong arrow 2: "$ma$" drawn as a force.** Here $ma_x = 30$ N. Adding it as an arrow gives $40 - 10 + 30 = 60 = 20a_x$, so $a_x = 3.0\ \text{m/s}^2$, double the true value. No agent supplies it. It belongs on the right side of the equation only.

Run every candidate arrow through this filter:

```mermaid
flowchart TD
    A["Candidate arrow"] --> B{"Can you name what exerts it?"}
    B -->|No| X["Reject: ma or force of motion"]
    B -->|Yes| C{"Does it act ON the system?"}
    C -->|No| Y["Reject: belongs on another diagram"]
    C -->|Yes| D{"Is the agent OUTSIDE the loop?"}
    D -->|No| Z["Reject: internal force"]
    D -->|Yes| E["Draw it"]
```

#### Moving the loop changes the diagram

Ana (50 kg) pushes Ben (75 kg) with 150 N on smooth ice. Take $+x$ from Ana toward Ben. Only horizontal forces are listed.

| Loop around | Horizontal forces on the system | Result |
| --- | --- | --- |
| Ben | Ana on Ben, $+150$ N | $a_\text{Ben} = +2.0\ \text{m/s}^2$ |
| Ana | Ben on Ana, $-150$ N | $a_\text{Ana} = -3.0\ \text{m/s}^2$ |
| Both | none from outside | the two pushes are internal |

With both inside the loop, the Third Law pair is inside too, and its two forces add to zero. To find the push, or either skater's acceleration, the loop must go around **one skater**.

---

### Faded Example

> [!question] Complete the drone diagram  
> A 2.0 kg drone is currently moving at 8 m/s toward $+x$. Earth pulls it down with 19.6 N. Its spinning rotors interact with the air, and the air pushes on the drone with 25 N, tilted 37° **from the vertical** toward $+x$. A headwind also pushes on the drone's body with 5.0 N toward $-x$. Find $a_x$ and $a_y$.
>
> **System (given):** the drone. **Frame (given):** $+x$ forward, $+y$ up.
>
| Force on the drone | $x$ (N) | $y$ (N) |
| --- | --- | --- |
| Earth on drone | $0$ | $-19.6$ |
| ______ | ______ | ______ |
| ______ | ______ | ______ |
| **Sum** | ______ | ______ |
>
> $x$ equation: ______ $= (2.0)\,a_x$
>
> $y$ equation: ______ $= (2.0)\,a_y$
>
> Also decide: does the 8 m/s add a row?

> [!check]- Answer & Why
>
| Force on the drone | $x$ (N) | $y$ (N) |
| --- | --- | --- |
| Earth on drone | $0$ | $-19.6$ |
| Air on drone (through rotors) | $25(0.60) = +15$ | $25(0.80) = +20$ |
| Air on drone (headwind) | $-5.0$ | $0$ |
| **Sum** | $+10$ | $+0.4$ |
>
> $10 = 2.0\,a_x$, so $a_x = 5.0\ \text{m/s}^2$.
>
> $0.4 = 2.0\,a_y$, so $a_y = 0.20\ \text{m/s}^2$.
>
> **Why sine gives $x$ here:** the angle is measured from the vertical, so the side next to the angle points along $y$. Read the triangle each time instead of assuming that cosine means $x$.
>
> **Why 8 m/s adds nothing:** velocity describes the drone's state. It is not a push by any agent.
>
> **Why the drone's push on the air is absent:** it acts on the air, not on the drone.

---

### Boundary Conditions & Failure Modes

#### 1. The dot forgets *where* forces act

Lay a ruler on a smooth table. Push its two ends with equal 3 N forces in opposite directions.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 460 160" width="100%" style="max-width:460px" role="img">  
<title>Top view of a ruler with opposite pushes at its two ends (svg_diagram)</title>  
<rect x="80" y="70" width="300" height="18" fill="none" stroke="currentColor" stroke-width="2" />  
<g stroke="currentColor" stroke-width="2.5">  
<line x1="95" y1="135" x2="95" y2="90" />  
<line x1="365" y1="23" x2="365" y2="68" />  
</g>  
<g fill="currentColor" font-family="sans-serif" font-size="13">  
<polygon points="95,90 90,102 100,102" />  
<polygon points="365,68 360,56 370,56" />  
<circle cx="230" cy="79" r="4" />  
<text x="105" y="128">3 N</text>  
<text x="375" y="40">3 N</text>  
<text x="230" y="150" text-anchor="middle">Top view (svg_diagram): net force is zero, yet the ruler spins</text>  
</g>  
</svg>

The point diagram correctly says that the ruler's middle does not accelerate. It cannot say that the ruler starts to spin. When rotation matters, you must also record where each force acts, which a later chapter covers.

#### 2. An accelerating viewpoint

In a braking bus you seem to be "thrown forward". No agent pushes you forward. You tend to keep your velocity while the bus loses its own. Draw the diagram from the ground frame, where the only horizontal forces on you come from things touching you, and they point backward.

#### 3. One loop, different accelerations

A single $m\vec a$ with one shared $\vec a$ needs all parts of the system to accelerate together. The two skaters do not, so draw them separately.

#### 4. Ignored forces

"Ignore air" is a modelling choice. State it. If air noticeably affects the motion, a diagram without it gives wrong numbers.

---

### Exit Check (Unassisted Problem & Transfer)

Work both on paper with a loop, a labelled diagram and both equations before opening the keys.

> [!question] Problem: the slowing trunk  
> A 40 kg trunk slides **to the right** on a level floor and loses 2.0 m/s of speed each second. A mover pushes on it with 50 N, aimed 37° below the rightward horizontal. Earth pulls the trunk with 392 N. The floor's support push is 422 N. The trunk presses down on the floor with 422 N. Ignore air.
>
> Find the size of the friction force $f$ on the trunk. Use $\cos 37^\circ \approx 0.80$ and $\sin 37^\circ \approx 0.60$.

> [!check]- Answer & Why  
> **Loop:** the trunk. **Frame:** $+x$ right, $+y$ up.
>
| Force on the trunk | $x$ (N) | $y$ (N) |
| --- | --- | --- |
| Mover | $+40$ | $-30$ |
| Floor support | $0$ | $+422$ |
| Floor friction | $-f$ | $0$ |
| Earth | $0$ | $-392$ |
>
> The trunk is slowing while moving in $+x$, so $a_x = -2.0\ \text{m/s}^2$.
>
> $$
> x:\quad 40 - f = 40(-2.0) = -80 \quad\Rightarrow\quad f = 120\ \text{N}
> $$
>
>
>
> $$
> y:\quad -30 + 422 - 392 = 0 = 40\,a_y
> $$
>
> **Why the net force points left:** net force follows acceleration, not velocity. The trunk moves right while the net force of $-80$ N points left.
>
> **Why "trunk presses on floor" is left out:** that force acts on the floor. It is the Third Law partner of the support push.

> [!question] Transfer: what pushes a car?  
> A 1200 kg car on a level road speeds up toward $+x$ at $1.5\ \text{m/s}^2$. Air pushes backward on it with 400 N. Earth pulls it down with 11 760 N, and the road's total support push is 11 760 N. The tyres grip without skidding.
>
> A friend draws a forward arrow labelled "engine force". With the loop around the whole car, is that right? Find the forward force on the car and name its agent.

> [!check]- Answer & Why  
> **The "engine force" arrow is wrong.** The engine is inside the loop, so whatever it does to other car parts is internal. The engine turns the wheels, the tyres push **backward on the road**, and the **road pushes forward on the tyres**. That outside force is friction.
>
> $$
> x:\quad F_\text{road} - 400 = (1200)(1.5) = 1800 \quad\Rightarrow\quad F_\text{road} = 2200\ \text{N}
> $$
>
>
>
> $$
> y:\quad 11\,760 - 11\,760 = 0 = 1200\,a_y
> $$
>
> **Why friction points forward:** it opposes the tyre surface slipping backward over the road, which need not be opposite to the car's motion. On very slippery ice the engine can spin the wheels while the car barely speeds up, because the road can supply very little forward push.
>
> The two vertical forces match here because no other force has a vertical part. The crate showed that this is not automatic.

---

### Retention Anchors

**Decision triggers**

| When you... | Do this |
| --- | --- |
| read a new scene | loop the object the question is about |
| have a loop | list what touches it, then add gravity |
| are about to draw an arrow | say "**by** what, **on** what?" |
| have a diagram | set axes, then write $\Sigma F_x = ma_x$ and $\Sigma F_y = ma_y$ |
| need a force between two bodies | loop just one of them |

**Invariants**

- Only outside forces acting **on** the system appear.
- Forces go on the diagram and the left side. $m\vec a$ goes on the right.
- Velocity can point one way while net force points another.

**Error traps**

- A "force of motion" has no agent.
- A force your object exerts belongs on the other object's diagram.
- A support push need not equal gravity's pull.
- A dot diagram cannot tell you whether something will spin.

**Next:** *Weight, Normal Force, and Scale Readings* examines the size of gravity's pull and how to find a support push from your diagram.

## Weight, Normal Force, and Scale Readings

## Weight, Normal Force, and Scale Readings

### Advance Organizer

**Where this fits.** In the last unit (ch02.it04) you learned the drawing rule: pick one object, draw it as a dot, and add one arrow for every push or pull on it, each from a named agent. This unit turns two of those arrows into numbers.

**The problem it solves.** A bathroom scale seems to "measure your weight." Yet in an accelerating lift the same scale shows a different number, and you haven't changed. This unit explains why, and gives a method to predict the number.

**Three new ideas:**

1. **Weight** is Earth's pull on an object. Its size is $W = mg$, with $g \approx 9.8\ \text{m/s}^2$. (Some books define "weight" as the scale reading. Here the two are kept separate.)
2. **Normal force** $N$ is the push of a surface on an object. "Normal" means perpendicular to the surface, so for a floor it points straight up. It is *solved for* using $\Sigma F = ma$, never assumed.
3. **Scale reading** is the size of the push you exert on the scale. By the third law (ch02.it03) that equals $N$. A reading of $N = 0$ means the surfaces are not pressing on each other.

**Defaults used throughout.** Up is positive, air is ignored, the person is a point-particle who stays standing on the floor, and $g = 9.8\ \text{m/s}^2$.

> [!question] Entry Prediction  
> A 60 kg person stands on a bathroom scale in a lift at rest. The scale reads 588 N, which is $60 \times 9.8$. The lift now **speeds up upward** at $2.0\ \text{m/s}^2$. Commit to a prediction: does the reading go up, go down, or stay at 588 N? Roughly by how much?
>
> > [!check]- Answer & Why  
> > It rises to **708 N**. The person is accelerating upward, so the net force must point up: $\Sigma F_y = ma_y = 60 \times 2.0 = 120$ N. Earth still pulls down with 588 N. The scale must therefore push up with $588 + 120 = 708$ N. The scale reading follows from the motion, not only from the mass.

### Intuition to Formalism (Concreteness Fading)

**Concrete: standing still.** Take the 60 kg person on the scale as the system. Two named agents touch or pull on them:

- **Earth** pulls down: $W = mg = 60 \times 9.8 = 588$ N. This is a long-range force.
- **The scale** pushes up with the unknown force $N$. This is a contact force.

With up positive, the vertical equation is $\Sigma F_y = N - W = ma_y$. At rest $a_y = 0$, so $N = W = 588$ N. These two are equal here **because the acceleration is zero**, not because they are a third-law pair. They act on the *same* body, so they cannot be a pair.

**Representational: diagram and table.**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 230" width="360" role="img" aria-label="(svg_diagram) Free-body diagram of a person on a scale">  
<title>(svg_diagram) Free-body diagram: person as a dot, N up from the scale, W down from Earth</title>  
<line x1="120" y1="104" x2="120" y2="35" stroke="currentColor" stroke-width="3" marker-end="url(#ah)" />  
<line x1="120" y1="116" x2="120" y2="185" stroke="currentColor" stroke-width="3" marker-end="url(#ah)" />  
<circle cx="120" cy="110" r="6" fill="currentColor" />  
<text x="136" y="60" fill="currentColor" font-size="14">N (scale pushes up)</text>  
<text x="136" y="170" fill="currentColor" font-size="14">W = mg (Earth pulls down)</text>  
<text x="10" y="215" fill="currentColor" font-size="12">Up is +. Arrows are equal only because a = 0.</text>  
</svg>

Now keep the same diagram but change the acceleration. Each row uses $m = 60$ kg and $W = 588$ N:

| Lift situation | $a_y$ (m/s²) | $N - 588 = 60\,a_y$ | $N$ |
| --- | --- | --- | --- |
| At rest, or steady speed | 0 | $N - 588 = 0$ | 588 N |
| Speeding up, upward | +2.0 | $N - 588 = 120$ | 708 N |
| Speeding up, downward | −2.0 | $N - 588 = -120$ | 468 N |
| Free fall | −9.8 | $N - 588 = -588$ | 0 N |

**Abstract: the rule.** Solving the vertical equation for $N$ gives

$$
N = m(g + a_y) \qquad (\text{up positive})
$$

Here $N$ is the *output* of the equation. Only $a_y$ and the other forces decide it. Velocity does not appear, so a lift moving up at steady speed gives the same $N$ as a lift at rest.

### Worked Example: Lift Speeding Up Downward

**Problem.** A 60 kg person stands on a scale in a lift that accelerates downward at $2.0\ \text{m/s}^2$. Find the scale reading in newtons.

1. **Choose the system.** Take the person as a dot. They stay on the floor, so their acceleration equals the lift's. *Why:* the equation $\Sigma F = ma$ needs the acceleration of the object we drew, and here that is known from the lift.
2. **Inventory the forces.**
   - Earth pulls down: $W = 60 \times 9.8 = 588$ N.
   - The scale pushes up with unknown $N$.
   - Nothing else touches the person. *Why:* every arrow needs a named agent, and air is ignored.
3. **Set the sign convention.** Up is positive, so $a_y = -2.0\ \text{m/s}^2$. *Why:* one convention for the whole problem prevents sign errors.
4. **Write the component equation.** $\Sigma F_y = N - 588 = 60 \times (-2.0) = -120$ N. *Why:* the net force must point down, since the acceleration points down.
5. **Solve.** $N = 588 - 120 = 468$ N.
6. **Check.** The units are newtons, as they should be. Also $N < W$, which matches a longer downward arrow in the diagram, so the net force is down. A display that shows kilograms divides by $g$ and would show about $468 / 9.8 \approx 47.8$ kg.
7. **Link to the third law.** The person pushes down on the scale with 468 N, equal to $N$ and opposite in direction. This pair acts on two *different* bodies (the scale and the person). The scale responds to the push on *itself*, so the reading is 468 N.

### Faded Example: Angled Push on a Box

**Problem.** A 10 kg box rests on a flat floor. A hand pushes it with 50 N, aimed $30^\circ$ **below** the horizontal, so it presses down and forward. The box stays on the floor. Find $N$. Only the vertical equation is needed, because components are handled one at a time (ch02.it04).

**Step 1 (given).** The system is the box. The forces are $W = 10 \times 9.8 = 98$ N down, the unknown $N$ up, and the hand's 50 N at $30^\circ$ below horizontal. The box stays on the floor, so $a_y = 0$.

> [!question] Step 2: Find the vertical component of the hand's push, with its sign (up positive).
>
> > [!check]- Answer & Why  
> > $P_y = -50 \sin 30^\circ = -25$ N. The push points partly downward. For a $30^\circ$ angle measured from the horizontal, the vertical side of the triangle uses sine. The minus sign records "downward" in our convention.

> [!question] Step 3: Write $\Sigma F_y$ with all three vertical terms and set it equal to $ma_y$.
>
> > [!check]- Answer & Why  
> > $N - 98 - 25 = 10 \times 0$. Each vertical force enters with its sign: $N$ is up (+), $W$ is down (−), and the push's vertical part is down (−). The sum is zero because the box does not accelerate vertically.

> [!question] Step 4: Solve for $N$ and say how it compares with $mg$.
>
> > [!check]- Answer & Why  
> > $N = 98 + 25 = 123$ N, which is more than $mg = 98$ N. The floor must support the box's weight *and* the downward part of the push. A scale under the box would read 123 N, even though the box's mass and Earth's pull are unchanged.

### First-Principles Mechanism & Misconceptions

**Why $N$ adjusts itself.** A surface is not perfectly rigid. When something presses on it, it squeezes by a tiny, invisible amount, and it pushes back harder the more it is squeezed. The squeeze grows until the push-back is exactly what the situation needs, and then it stops. That is why $N$ is *solved for*: the surface supplies whatever push the motion requires.

**Boundary condition: $N \ge 0$.** A surface can push but cannot pull, because there is no glue in this model. If your equation gives a negative $N$, the assumption "the object stays on the surface" has failed. Set $N = 0$ and solve the motion again.

**Misconception 1: "The normal force always equals $mg$."**

> [!question] Predict  
> Name a situation in which $N \ne mg$ for an object resting on a surface, and explain why the idea "$N$ is the reaction to weight" is wrong.
>
> > [!check]- Answer & Why (Refute)  
> > In the lift speeding up upward, $N = 708$ N while $mg = 588$ N. In the angled push, $N = 123$ N while $mg = 98$ N. As for "reaction to weight": $N$ and $W$ both act on the *same* body, so they cannot be a third-law pair. The partner of $W$ is the person's pull on *Earth*. The partner of $N$ is the person's push on the *scale*.

**Repair.** $N$ is not a copy of $mg$. It is whatever value makes $\Sigma F_y = ma_y$ true. It equals $mg$ only when nothing else acts vertically and $a_y = 0$.

**Misconception 2: "In free fall or orbit, gravity is turned off."**

> [!question] Predict  
> The scale in a freely falling lift reads 0 N. Is gravity switched off? Use $\Sigma F = ma$ to decide.
>
> > [!check]- Answer & Why (Refute)  
> > No. If gravity were off, the net force would be zero, so $a = 0$. The lift and person would drift at constant velocity instead of speeding up. In ch01.it04 free fall has $a = 9.8\ \text{m/s}^2$ downward, so the net force is $mg$ downward. That is Earth's pull *alone*. The person and the scale fall together at the same rate, so they do not squeeze each other, and $N = 0$.

**Repair.** In free fall gravity is the *only* force. What disappears is the contact force $N$. Orbiting astronauts float for the same reason: gravity still pulls on them, and they and their station are falling together. Why they curve around Earth instead of dropping straight down is a later topic.

### Contrasting Cases

In every case the method is identical: draw all forces, choose up as positive, write $\Sigma F_y = ma_y$, and solve for $N$.

| Case | Setup | $a_y$ | $N$ | Compared with $W$ | What it teaches |
| --- | --- | --- | --- | --- | --- |
| A | 60 kg in a lift at steady speed | 0 | 588 N | equal | Velocity is irrelevant, so only acceleration matters |
| B | 60 kg in a lift speeding up upward at 2.0 m/s² | +2.0 | 708 N | larger | A net upward force needs a surface push that beats $W$ |
| C | 10 kg box, 50 N push $30^\circ$ below horizontal | 0 | 123 N | larger | An extra downward force can raise $N$ with *no* acceleration |
| D | 10 kg box, hand pulls it up with 50 N at $30^\circ$ above horizontal | 0 | 73 N | smaller | An upward part of the pull *lowers* $N$: $N = 98 - 25$ |
| **Non-example** | Same box, hand pulls with 200 N at $30^\circ$ above horizontal, assuming it stays on the floor | 0 (assumed) | $98 - 100 = -2$ N | impossible | $N < 0$ is forbidden, so the assumption is false |

**Resolving the non-example.** The upward part of the pull is $200 \sin 30^\circ = 100$ N, which is more than the 98 N weight. The floor cannot pull, so $N = 0$ and the box leaves the floor. Re-solving with $N = 0$ gives $a_y = (100 - 98)/10 = 0.2\ \text{m/s}^2$ upward.

**What stays the same:** the equation. **What changes:** which forces appear and what $a_y$ is. Only the non-example breaks the "stays in contact" assumption.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> For a person on a scale in a lift, write the vertical equation (up positive), solve it for $N$, and say which quantity is the unknown and which agents supply the forces.
>
> > [!check]- Answer & Why  
> > $N - mg = ma_y$, so $N = m(g + a_y)$. $N$ is the unknown. Earth supplies $mg$ downward and the scale supplies $N$ upward. $N$ is solved from the motion, not assumed to equal $mg$.

> [!question] 2. Discrimination  
> For a person standing on a scale, is the reading greater than, equal to, or less than $W$ in each case?  
> (a) The lift moves up at a steady 3 m/s.  
> (b) The lift moves up but is slowing down at $1.5\ \text{m/s}^2$.  
> (c) The lift moves down but is slowing down at $1.5\ \text{m/s}^2$.
>
> > [!check]- Answer & Why  
> > Decide the sign of $a_y$, not the direction of motion.  
> > (a) $a_y = 0$, so the reading equals $W$.  
> > (b) Moving up (+) while slowing means the acceleration points down: $a_y = -1.5$. Then $N = m(g - 1.5) < W$, so the reading is less than $W$.  
> > (c) Moving down while slowing means the acceleration points up: $a_y = +1.5$. Then $N = m(g + 1.5) > W$, so the reading is greater than $W$.

> [!question] 3. Novel transfer: run it backward  
> A 50 kg person's scale reads 400 N in a lift. Find $a_y$, and describe two possible motions of the lift.
>
> > [!check]- Answer & Why  
> > $W = 50 \times 9.8 = 490$ N. $400 - 490 = 50\,a_y$ gives $a_y = -1.8\ \text{m/s}^2$ (downward). The lift is either moving down and speeding up, or moving up and slowing down. Both have the same downward acceleration. The reading alone cannot tell you which one is happening.

> [!question] 4. Novel transfer: angled push  
> A 5.0 kg box sits on a flat floor. A hand pushes it with 30 N aimed $40^\circ$ below the horizontal, and the box stays on the floor. Find $N$.
>
> > [!check]- Answer & Why  
> > $W = 5.0 \times 9.8 = 49$ N. The push's downward part is $30 \sin 40^\circ \approx 19.3$ N. With $a_y = 0$: $N - 49 - 19.3 = 0$, so $N \approx 68.3$ N. The floor supports the weight plus the pressing part of the push.

> [!question] 5. Spiral link: free fall (ch01.it04)  
> A ball falls and air can be ignored. Use $\Sigma F = ma$ with only its weight to find $a_y$. Why does the result not depend on the ball's mass?
>
> > [!check]- Answer & Why  
> > $-mg = ma_y$, so $a_y = -g = -9.8\ \text{m/s}^2$. The mass cancels. A heavier ball feels a larger pull but also resists velocity change more, and the two effects match exactly. This is the ch01.it04 result, now derived from forces.

> [!question] 6. Spiral link: third-law pairs (ch02.it03)  
> For the 60 kg person standing on a scale in a lift at rest, name the third-law partner of the scale's push on the person. State the body it acts on and why the pair is *not* the same as "$N$ and $W$ balance."
>
> > [!check]- Answer & Why  
> > The partner is the person's push *down on the scale*, equal in size (588 N) and opposite in direction. It acts on the scale. A third-law pair always acts on two different bodies. $N$ and $W$ both act on the person and merely happen to balance because $a_y = 0$. In the accelerating lift they do not balance, yet each third-law pair is still equal and opposite.

### Retention Anchors

**Lean primitives**

- $W = mg$: Earth's pull, always down.
- $N$: a surface's push, perpendicular to the surface, solved from $\Sigma F = ma$.
- Scale reading = size of your push on the scale = $N$ (third law).
- For a person on a scale in a lift: $N = m(g + a_y)$, with up positive.

**Causal edges**

- Acceleration is set by net force, so $N$ is set by whatever acceleration and extra forces are present.
- A downward extra force raises $N$. An upward extra force lowers $N$.
- Only the sign of $a_y$ matters, not the direction of motion.

**Boundary**

- A surface can only push, so $N \ge 0$. A negative result means contact is lost and the problem must be re-solved with $N = 0$.

**Refuted misconceptions**

- "$N = mg$ always." It is false: $N$ is solved, and $N$ and $W$ are not a third-law pair.
- "Free fall means no gravity." It is false: gravity is the *only* force, and only $N$ vanishes.

**Next Steps**

- Next is ch03.it01 (Inclines and Tilted Axes in Force Models), which asks what changes when the surface is no longer flat.

## Chapter 2 Synthesis: Newton's Laws and the Free-Body Diagram

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Choose one system: draw a loop"] --> B["List agents: what touches it, plus gravity"]
    B --> C["Free-body diagram: outside forces ON the system"]
    W["Gravity: W = mg, downward"] --> C
    I["One interaction between two bodies"] --> P["Third law: equal and opposite forces on two different bodies"]
    P -->|"keep only the force on your system"| C
    C --> S["Net force: add components on each axis"]
    R["Inertial frame"] -.->|"required for"| L
    S --> L["Second law: sum of F = m a"]
    L -->|"net force is zero"| Z["First law: velocity stays constant"]
    L -->|"net force is nonzero"| V["Velocity changes: speed, direction or both"]
    L -->|"acceleration known"| N["Solve for an unknown force such as N"]
    N -->|"third law"| Q["Scale reading = size of N"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when... | Use B when... | Failure mode and quick test |
| --- | --- | --- | --- |
| **A:** Third-law pair **B:** Balanced forces | relating the two sides of *one interaction* | adding the forces on *one body* with zero acceleration | Calling weight and normal force a pair. **Test:** swap agent and target. The partner of "Earth pulls book" is "book pulls Earth." |
| **A:** First law **B:** Second law with $a \neq 0$ | velocity is constant, so $\Sigma F = 0$ | speed or direction is changing, so $\Sigma F = ma$ | Adding a forward force just because something moves. **Test:** is the velocity *changing*? |
| **A:** Velocity **B:** Acceleration | describing which way and how fast the object moves | finding the direction of the net force | Pointing the net force along the motion. **Test:** a slowing object has acceleration opposite its velocity. |
| **A:** Mass $m$ (kg) **B:** Weight $W$ (N) | asking how hard it is to change the velocity | asking how hard Earth pulls | Putting kilograms on a force arrow. **Test:** multiply by $g$ to get newtons. |
| **A:** Weight $W = mg$ **B:** Normal force $N$ | you need gravity's pull | you need a surface's push, solved from $\Sigma F = ma$ | Assuming $N = mg$. **Test:** check for vertical acceleration or extra vertical forces. |
| **A:** Force arrow **B:** $m\vec a$ | a named agent pushes or pulls | writing the result of all the forces | Drawing "$ma$" as an extra force. **Test:** "by what, on what?" |

### Interleaved Practice Set

Use $g = 9.8\ \text{m/s}^2$. Sketch a free-body diagram before calculating.

> [!question] Problem 1: The drone  
> A 2.0 kg drone is moving **upward** at 4.0 m/s. The air pushes it upward with a steady 15 N. Ignore any other air forces.  
> (a) Find its acceleration.  
> (b) Find its velocity 1.0 s later.  
> (c) A classmate says, "It's going up, so the upward force must be bigger." What is wrong?

> [!check]- Answer & Why  
> **(a)** The forces on the drone are 15 N up (by the air) and $W = (2.0)(9.8) = 19.6$ N down (by Earth). Taking up as positive:
>
> $$
> a_y = \frac{15 - 19.6}{2.0} = -2.3\ \text{m/s}^2
> $$
>
> The acceleration is 2.3 m/s² **downward**.
>
> **(b)** $v_y = 4.0 + (-2.3)(1.0) = 1.7$ m/s, still **upward**.
>
> **(c)** The net force sets the direction of the *change* in velocity. The drone is rising and slowing, so the net force points down.

> [!question] Problem 2: The skaters  
> Marco (75 kg) and Rina (50 kg) stand at rest on nearly frictionless ice. Marco pushes Rina with a steady 150 N for 0.40 s. Rina does not actively push.  
> (a) Find each skater's acceleration during the push.  
> (b) Find each skater's speed just after it.  
> (c) Describe their motion once they separate.

> [!check]- Answer & Why  
> **(a)** Rina pushes back on Marco with 150 N, whether or not she means to, because one interaction gives two forces. Vertical forces cancel on each skater.
>
> $$
> a_R = \frac{150}{50} = 3.0\ \text{m/s}^2 \qquad a_M = \frac{150}{75} = 2.0\ \text{m/s}^2
> $$
>
> The accelerations point in opposite directions.
>
> **(b)** Rina: $(3.0)(0.40) = 1.2$ m/s. Marco: $(2.0)(0.40) = 0.80$ m/s.
>
> **(c)** Each glides at constant velocity, since the net force on each is now zero. No "leftover push" travels with them.

> [!question] Problem 3: The crate and toolbox  
> A 5.0 kg toolbox rides on top of a 20 kg crate. Ana pushes the crate horizontally with 60 N, and both move at a steady 1.5 m/s across a level floor.  
> (a) How large is the friction from the floor on the crate?  
> (b) How large is the floor's normal force on the crate?  
> (c) What horizontal force acts on the toolbox?  
> (d) What is the third-law partner of the toolbox's weight?

> [!check]- Answer & Why  
> Loop the crate and toolbox together for (a) and (b). The forces between them are then internal and stay off the diagram.
>
> **(a)** The velocity is constant, so $\Sigma F_x = 60 - f = 0$, giving $f = 60$ N, directed backward.
>
> **(b)** $\Sigma F_y = N - (25)(9.8) = 0$, giving $N = 245$ N upward.
>
> **(c)** **None.** Loop only the toolbox. Its velocity is constant, and no other horizontal force could cancel a friction force from the crate. It needs no forward force to keep moving.
>
> **(d)** The toolbox pulls **Earth** upward with 49 N. The crate's upward push on the toolbox is also 49 N, but it is not the partner. It acts on the same body and is a different type of force.

> [!question] Problem 4: The lift  
> A 60 kg student stands on a scale calibrated in newtons. The lift is moving **upward** and **slowing** at 2.0 m/s².  
> (a) What does the scale read?  
> (b) What force does the student exert on the scale?  
> (c) Name a different motion that gives the same reading.

> [!check]- Answer & Why  
> **(a)** Slowing while moving up means $a_y = -2.0$ m/s².
>
> $$
> N = m(g + a_y) = 60(9.8 - 2.0) = 468\ \text{N}
> $$
>
> **(b)** 468 N **downward**, by the third law. The student's weight is still $(60)(9.8) = 588$ N.
>
> **(c)** Moving **downward** and **speeding up** at 2.0 m/s². The acceleration is the same, so the reading is the same. The direction of motion does not set $N$.

### Novel Transfer Challenge

> [!question] The floating magnet  
> A wooden stand with a vertical rod (mass 0.10 kg) sits on a scale calibrated in newtons. A 0.30 kg ring magnet rests on the stand's base. A 0.20 kg ring magnet is threaded on the rod above it and **floats** at rest, repelled by the lower one. The rod is frictionless, and the repulsion grows stronger as the magnets get closer.
>
> (a) A classmate says, "The top magnet touches nothing underneath, so the scale reads only 0.40 kg worth of weight." Find the actual reading.  
> (b) Find the magnetic force on the top magnet, and the force of the base on the bottom magnet.  
> (c) The whole setup is in a lift accelerating upward at 2.0 m/s². After the top magnet settles, what does the scale read, and is the gap larger, smaller or unchanged?

> [!check]- Answer & Why  
> **(a)** Loop the stand and both magnets. The magnetic forces are internal, so only gravity and the scale's push remain:
>
> $$
> N = (0.10 + 0.30 + 0.20)(9.8) = 5.88\ \text{N}
> $$
>
> The classmate is wrong. The top magnet pushes down on the bottom magnet **without touching it**, and that load passes through the base to the scale.
>
> **(b)** Top magnet, at rest: the magnetic force up equals its weight, $(0.20)(9.8) = 1.96$ N.
>
> Bottom magnet: its forces are its weight (2.94 N down), the magnetic push from the top magnet (1.96 N down, the third-law partner) and the base's push $N_b$ (up).
>
> $$
> N_b = 2.94 + 1.96 = 4.90\ \text{N upward}
> $$
>
> **(c)** For the whole system:
>
> $$
> N = (0.60)(9.8 + 2.0) = 7.08\ \text{N}
> $$
>
> For the top magnet alone:
>
> $$
> F_{\text{mag}} = (0.20)(11.8) = 2.36\ \text{N}
> $$
>
> A larger repulsion requires the magnets to be closer, so the gap is **smaller**.
>
> **The synthesis:** choose a large loop to hide forces you don't need, and a small loop to reveal the one you want. Non-contact forces obey the same three laws as contact forces.


# Force Models: Slopes, Friction, Ropes, Curves, Springs and Drag

## Inclines and Tilted Axes

## Inclines and Tilted Axes

### Advance Organizer

**Goal.** For an object on a ramp, you will build the force picture yourself, find how hard the surface pushes, and find how fast the object speeds up.

**Two refreshers.**

- **Triangles:** in a right triangle with angle $\theta$, $\sin\theta$ = opposite ÷ longest side and $\cos\theta$ = adjacent ÷ longest side, and similar triangles share these ratios.
- **Weight and normal force:** weight $mg$ is Earth's pull, straight down, while the normal force $N$ is a surface's push, *perpendicular* to that surface, with a size you solve for from $\Sigma F = ma$.

**New words.**

- An **incline** is a flat, tilted surface, such as a ramp.
- $\theta$ ("theta") is the name used here for the ramp's angle above the horizontal.
- A **smooth** (frictionless) surface is perfectly slippery. It can push straight out from itself but not along itself.

**Use this procedure when** an object stays in contact with a flat incline. In this unit every surface is smooth, air resistance is ignored, the object is treated as a point, and $g = 9.8\ \text{m/s}^2$.

> [!question] Entry Prediction  
> A 10 kg crate slides down a smooth board. You make the board steeper and steeper until it is vertical.
>
> 1. Does the board's push on the crate get bigger, stay the same, or get smaller?
> 2. While the crate slides, how many forces act on it?

> [!check]- Answer & Why
>
> 1. **It gets smaller**, from 98 N when flat to zero when vertical. A vertical board is only *beside* the falling crate, so the crate does not press into it.
> 2. **Two:** Earth's pull and the board's push. Sliding downhill does not need a third "downhill force". Part of the weight already points that way.

---

### Conceptual Why + Worked Example

#### The concrete case

A 10 kg crate is released from rest at the top of a smooth ramp. The ramp rises 3 m over a horizontal run of 4 m, so its surface is 5 m long. This gives $\sin\theta = 3/5 = 0.6$ and $\cos\theta = 4/5 = 0.8$ (so $\theta \approx 36.9^\circ$).

Find the surface's push, the acceleration, and the speed at the bottom.

#### Why tilt the axes?

The crate neither sinks into the ramp nor lifts off it. Its velocity and acceleration therefore lie **along the surface**.

So choose one axis along the surface and the other perpendicular to it. The acceleration on the perpendicular axis is then exactly zero.

This choice of a new pair of perpendicular reference directions is called a **change of basis**. The force arrows stay the same. Only the numbers used to describe them change, as with the vector components you built earlier.

**Figure 1 (svg_diagram): solid arrows are the real forces, and dashed arrows are the two pieces of the weight**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 375" width="100%" role="img" font-family="sans-serif" font-size="13">  
<title>Forces on a crate on a 3-4-5 incline (svg_diagram)</title>  
<path d="M60 40L60 340L460 340Z" fill="none" stroke="currentColor" stroke-width="2" />  
<polygon points="208,151 264,193 294,153 238,111" fill="none" stroke="currentColor" stroke-width="1.5" />  
<line x1="251" y1="152" x2="251" y2="302" stroke="`#e8590c`" stroke-width="3" marker-end="url(#u19w)" />  
<line x1="251" y1="152" x2="323" y2="206" stroke="`#e8590c`" stroke-width="2.5" stroke-dasharray="7 4" marker-end="url(#u19w)" />  
<line x1="251" y1="152" x2="179" y2="248" stroke="`#e8590c`" stroke-width="2.5" stroke-dasharray="7 4" marker-end="url(#u19w)" />  
<path d="M323 206L251 302L179 248" fill="none" stroke="`#868e96`" stroke-dasharray="3 4" />  
<line x1="251" y1="152" x2="323" y2="56" stroke="`#1c7ed6`" stroke-width="3" marker-end="url(#u19n)" />  
<path d="M400 340A60 60 0 0 1 412 304" fill="none" stroke="currentColor" />  
<path d="M251 192A40 40 0 0 1 227 184" fill="none" stroke="currentColor" />  
<line x1="440" y1="90" x2="488" y2="126" stroke="`#868e96`" stroke-width="2" marker-end="url(#u19a)" />  
<line x1="440" y1="90" x2="476" y2="42" stroke="`#868e96`" stroke-width="2" marker-end="url(#u19a)" />  
<g fill="currentColor">  
<text x="383" y="330">θ</text>  
<text x="232" y="206">θ</text>  
<text x="330" y="52">N = 78.4 N</text>  
<text x="259" y="316">mg = 98 N</text>  
<text x="329" y="208">mg sin θ = 58.8 N</text>  
<text x="172" y="265" text-anchor="end">mg cos θ = 78.4 N</text>  
<text x="482" y="40">+y out of surface</text>  
<text x="482" y="143">+x down slope</text>  
<text x="68" y="200">rise 3 m</text>  
<text x="240" y="360">run 4 m</text>  
<text x="386" y="272">surface 5 m</text>  
</g>  
</svg>

#### Where does θ sit in the force triangle?

The horizontal line and the slope line have angle $\theta$ between them. Turn **both** lines by 90° and the angle between them does not change.

- The horizontal line becomes the vertical line, which is the direction of the weight.
- The slope line becomes the line perpendicular to the surface.

So the angle between the weight and the "into the surface" direction is also $\theta$. The weight triangle is therefore similar to the ramp triangle:

| Ramp triangle | Weight triangle | Ratio |
| --- | --- | --- |
| Surface, 5 m (longest side) | $mg$ (longest side) | 1 |
| Rise, 3 m (opposite $\theta$) | Piece **along** the slope | $\sin\theta$ |
| Run, 4 m (adjacent to $\theta$) | Piece **into** the surface | $\cos\theta$ |

This gives $mg\sin\theta$ along the slope and $mg\cos\theta$ into the surface. You can rebuild both from the drawing each time.

#### The procedure

```mermaid
flowchart TD
  A["1. Isolate the object"] --> B["2. List each force and the agent causing it"]
  B --> C["3. Set x along the slope, y perpendicular to it"]
  C --> D["4. Draw the weight triangle and place theta"]
  D --> E{"Is the ramp itself accelerating?"}
  E -- "No" --> F["Perpendicular acceleration is zero"]
  E -- "Yes" --> G["Find the perpendicular part of the acceleration"]
  F --> H["5. Write net force = ma on each axis"]
  G --> H
  H --> I["6. Check units, 0 degrees, 90 degrees"]
```

#### Annotated solution

**Steps 1 and 2: isolate and list.** Earth pulls the crate down with $mg = 10 \times 9.8 = 98$ N. The ramp pushes perpendicular to its surface with an unknown $N$. (Italic $N$ is the force's name, and upright N means newtons.)

**Step 3: choose axes.** $+x$ points down the slope and $+y$ points out of the surface. *Why:* this makes $a_y = 0$.

**Step 4: split the weight.** *Why:* the weight is the only force not already lined up with an axis.

$$
W_x = +98(0.6) = 58.8\ \text{N} \qquad W_y = -98(0.8) = -78.4\ \text{N}
$$

The minus sign means "into the surface".

**Step 5: apply $\Sigma F = ma$ on each axis.**

$$
x:\quad 58.8 = 10\,a_x \;\Rightarrow\; a_x = 5.88\ \text{m/s}^2
$$

$$
y:\quad N - 78.4 = 10(0) \;\Rightarrow\; N = 78.4\ \text{N}
$$

A bathroom scale lying flat on the ramp under the crate would read this 78.4 N of push, not 98 N.

**Speed at the bottom.** The acceleration is constant and the crate starts from rest:

$$
v^2 = 2a_x\,\Delta x = 2(5.88)(5) = 58.8 \;\Rightarrow\; v \approx 7.67\ \text{m/s}
$$

In symbols, step 5 says $a_x = g\sin\theta$ and $N = mg\cos\theta$. Mass cancels out of the acceleration.

#### Step 6: check the limits

A **limit check** means testing a formula at extreme cases where you already know the answer.

| Angle | Physical situation | $a_x = g\sin\theta$ | $N = mg\cos\theta$ |
| --- | --- | --- | --- |
| $0^\circ$ | Flat floor | 0, so no speeding up ✓ | $mg$, the floor carries all the weight ✓ |
| $90^\circ$ | Vertical wall beside the crate | $g$, free fall ✓ | 0, no pressing ✓ |

If you had swapped sine and cosine, a flat floor would give $a_x = g$. That is clearly wrong, so the check catches the swap.

#### Check that nothing was added or lost

In ground coordinates (right, up), an arrow of length 1 pointing down the slope is $(0.8, -0.6)$. One pointing out of the surface is $(0.6, 0.8)$. Add the two pieces of the weight:

$$
58.8\,(0.8,\,-0.6) + (-78.4)\,(0.6,\,0.8) = (0,\,-98)
$$

The result is exactly the original weight. The two pieces **replace** $mg$.

#### What if you keep horizontal and vertical axes?

The physics still works, with $+x$ to the right and $+y$ up:

$$
x:\; 0.6N = 10a(0.8) \qquad y:\; 0.8N - 98 = -10a(0.6)
$$

Substitution gives the same $a = 5.88\ \text{m/s}^2$ and $N = 78.4$ N. However, both unknowns are now tangled together in both equations. Tilted axes give one unknown per equation.

---

### Faded Example

> [!question] Complete the solution  
> A 26 kg crate is released from rest on a smooth ramp that **rises to the right**: rise 5 m, run 12 m, surface 13 m.
>
> **Given.** The weight is $26 \times 9.8 = 254.8$ N. Take $+x$ down the slope (down and to the left) and $+y$ out of the surface (up and to the left).
>
> **Your turn.** Sketch the two triangles, then fill in the blanks.
>
> 1. Along slope: $W_x = 254.8 \times$ ____ $=$ ____
> 2. Into surface: $W_y = -254.8 \times$ ____ $=$ ____
> 3. $x$ equation: ____ $= 26\,a_x$
> 4. $y$ equation: $N -$ ____ $=$ ____
> 5. $a_x =$ ____, $N =$ ____, speed after sliding 13 m $=$ ____

> [!check]- Answer & Why
>
> 1. $254.8 \times \frac{5}{13} = 98$ N. The along-slope piece matches the **rise**, the side opposite $\theta$.
> 2. $-254.8 \times \frac{12}{13} = -235.2$ N. The into-surface piece matches the **run**.
> 3. $98 = 26\,a_x$
> 4. $N - 235.2 = 0$, because the crate has no motion perpendicular to the surface.
> 5. $a_x \approx 3.77\ \text{m/s}^2$, $N = 235.2$ N, and $v^2 = 2a_x(13) = 98$, so $v \approx 9.90$ m/s.
>
> Mirroring the ramp changed which way "downhill" points on the page, but not the method. This ramp is gentler than the 3-4-5 ramp, so it gives a smaller acceleration and a surface push closer to the full weight.

---

### Boundary Conditions & Failure Modes

#### Wrong picture 1: "The normal force is $mg$"

Try it on the 3-4-5 ramp with $N = 98$ N. The perpendicular net force would be $98 - 78.4 = 19.6$ N **outward**. The crate would then accelerate off the ramp at $1.96\ \text{m/s}^2$, which does not happen.

The vertical wall exposes the same error: a surface that is not being pressed does not push with $mg$.

#### Wrong picture 2: "There is weight, and also a downhill force"

Drawing $mg$ **and** a separate 58.8 N downhill force counts that pull twice. The acceleration would come out as $11.76\ \text{m/s}^2$, so a crate on a ramp would beat a dropped stone.

Draw either $mg$ or its two pieces as the acting arrows. If you draw both, make the pieces dashed and leave the original out of your sum.

#### When $N = mg\cos\theta$ breaks

This result holds only if **no other force has a perpendicular part** and **the incline is not accelerating**.

**Another perpendicular force.** A hand pushes the 3-4-5 crate straight into the ramp with 30 N:

$$
N - 78.4 - 30 = 0 \;\Rightarrow\; N = 108.4\ \text{N}
$$

The along-slope equation is unchanged.

**Accelerating incline.** Put the ramp in a lift accelerating upward at $2\ \text{m/s}^2$. The part of that acceleration perpendicular to the surface is $2\cos\theta$:

$$
N - mg\cos\theta = m(2\cos\theta) \;\Rightarrow\; N = 10(9.8+2)(0.8) = 94.4\ \text{N}
$$

#### Other traps

| Situation | What to do |
| --- | --- |
| Angle is measured from the **vertical** | Redraw the triangle, because sine and cosine trade places relative to the angle given |
| Your solution gives $N < 0$ | The surface cannot pull, so contact has been lost and the contact assumption is false |
| Surface is rough | It can also push along itself, which is the subject of the next unit |
| Surface is curved | Its direction keeps changing, and $a_y = 0$ is generally false |

---

### Exit Check (Unassisted Problem & Transfer)

Work each one on paper before opening its key.

> [!question] 1. Unassisted problem  
> A 4.0 kg box is released from rest on a smooth $25^\circ$ ramp ($\sin 25^\circ = 0.423$, $\cos 25^\circ = 0.906$). Draw the diagram, then find $N$, the acceleration, and the time taken to slide 2.0 m. Check your two formulas at $0^\circ$ and $90^\circ$.

> [!check]- Answer & Why  
> The weight is $39.2$ N.
>
> - **Perpendicular:** $N = 39.2(0.906) \approx 35.5$ N, because $a_y = 0$.
> - **Along:** $39.2(0.423) = 4.0\,a_x$, so $a_x \approx 4.15\ \text{m/s}^2$.
> - **Time:** starting from rest, the area under the $v$–$t$ graph is $\Delta x = \tfrac12 a_x t^2$. So $t = \sqrt{2(2.0)/4.15} \approx 0.98$ s.
> - **Limits:** at $0^\circ$, $a_x = 0$ and $N = mg$. At $90^\circ$, $a_x = g$ and $N = 0$.

> [!question] 2. Transfer: going uphill  
> A puck is flicked **up** a smooth $30^\circ$ ramp at 4.9 m/s. Give the size and direction of its acceleration (a) while rising, (b) at the highest point, and (c) while returning. How far up the surface does it travel?

> [!check]- Answer & Why  
> It is $g\sin 30^\circ = 4.9\ \text{m/s}^2$ **down the slope** in all three cases. After the flick ends, the hand no longer touches the puck, so no "force of the flick" travels with it. The forces are still only weight and normal force.
>
> At the top the velocity is zero for an instant, but it is still changing, so the acceleration is not zero.
>
> With $+x$ down the slope, $v_0 = -4.9$ m/s and $v = 0$ at the top. From $v^2 = v_0^2 + 2a\Delta x$: $0 = 24.01 + 9.8\,\Delta x$, so $\Delta x = -2.45$ m. The puck travels **2.45 m up the slope**.

> [!question] 3. Transfer: a new force direction  
> A hand holds the 10 kg crate **at rest** on the smooth 3-4-5 ramp (high end on the left) by pushing **horizontally** to the left, into the ramp. Find the push $F$ and the normal force $N$. Explain why $N$ compares with $mg$ the way it does.

> [!check]- Answer & Why  
> Split $F$ along the same tilted axes. The angle between a horizontal arrow and the slope line is $\theta$, so:
>
> - $F\cos\theta = 0.8F$ points **up** the slope.
> - $F\sin\theta = 0.6F$ points **into** the surface.
>
> Both accelerations are zero:
>
> - $x$: $58.8 - 0.8F = 0$, so $F = 73.5$ N.
> - $y$: $N - 78.4 - 0.6(73.5) = 0$, so $N = 122.5$ N.
>
> Here $N$ is **larger** than $mg = 98$ N. The ramp must balance the perpendicular part of the weight and also the perpendicular part of the hand's push. Reusing $N = mg\cos\theta$ would miss 44.1 N.

---

### Retention Anchors

**Decision triggers**

- Object stays on a flat, tilted surface → put one axis along the surface and one perpendicular to it.
- Any force off those axes → draw its triangle and split it.
- Another force, or an accelerating ramp → solve for $N$ again from the perpendicular equation.

**Invariants**

- Changing axes changes the component numbers, never the force.
- The two weight pieces satisfy $(mg\sin\theta)^2 + (mg\cos\theta)^2 = (mg)^2$.
- For $\theta$ measured from the horizontal, the along-slope piece vanishes on flat ground and the into-surface piece vanishes on a vertical wall.
- $a = g\sin\theta$ applies to a smooth, non-accelerating incline with no extra force along the slope.

**Error traps**

- Writing $N = mg$ on a slope.
- Adding a "downhill force" on top of the weight.
- Memorising which piece gets sine without drawing the triangle.
- Thinking an object sliding uphill has an uphill force because it moves uphill.

## Static and Kinetic Friction

## Static and Kinetic Friction

### Advance Organizer

**Where you are.** Chapter 3 builds force models for common situations. In *Inclines and Tilted Axes* you aligned the axes with a surface and split weight into $mg\sin\theta$ along the slope and $mg\cos\theta$ into it. The only force the surface supplied was the normal force $N$, which pushes perpendicular to the surface.

**The problem this unit solves.** A real surface also pushes *along* itself. That push is **friction**: a contact force, parallel to the surface, exerted by the surface on the object. Its size is not one fixed number. A box you barely push and a box you shove hard feel different friction. We need a rule that tells us:

1. how big friction is when nothing slides,
2. how big it is when something slides,
3. how to find out which case you are in.

**Two terms, defined now.**

- **Relative sliding:** the two touching surfaces slip past each other at the contact.
- **$\mu$ ("mu", the coefficient of friction):** a pure number, the ratio of a friction force to the normal force. Newtons divided by newtons leaves no unit, which passes the dimensional check. There are two versions, $\mu_s$ (static, for sticking) and $\mu_k$ (kinetic, for sliding).

> [!question] Entry Prediction  
> A 20 kg box rests on a level floor. Between box and floor, $\mu_s = 0.50$. You push horizontally with 40 N and the box does not move. How large is the friction force on the box: **0 N, 40 N, or 98 N**? (Here 98 N is $\mu_s N$, with $N = mg = 196$ N.) Commit to one and a reason before opening the answer.
>
> > [!check]- Answer & Why  
> > **40 N**, pointing opposite to your push. The box is not accelerating, so $\Sigma F_x = 0$ (Newton's second law with $a=0$). The only horizontal forces are your 40 N push and friction, so friction must cancel the push exactly. 98 N is the *most* the floor could supply, not what it *does* supply. Pushing with 0 N would give 0 N of friction, and pushing with 70 N would give 70 N.

### Concrete-to-Abstract Model

**Concrete case.** Take the same 20 kg box ($\mu_s = 0.50$, $\mu_k = 0.40$, $g = 9.8$ m/s²) and ramp the horizontal push $P$ up slowly from zero. Vertically, $N - mg = 0$, so $N = 196$ N.

| Push $P$ (N) | Box moves? | Friction $f$ (N) | How we know |
| --- | --- | --- | --- |
| 0 | no | 0 | nothing to oppose |
| 40 | no | 40 | $a=0$ forces $f = P$ |
| 80 | no | 80 | $a=0$ forces $f = P$ |
| 98 | about to slip | 98 | the most the floor can supply |
| 120 | yes | 78.4 | sliding: $\mu_k N = 0.40 \times 196$ |

**Structural picture.** Plot the same data: push on the horizontal axis, friction on the vertical axis.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 320" width="520" height="320" role="img" font-family="sans-serif" font-size="12">  
 <title>(svg_diagram) Friction force versus applied push for a box starting at rest</title>  
 <desc>Friction rises along a straight line equal to the push until it reaches mu_s N = 98 N, then drops to a constant mu_k N = 78.4 N once sliding begins.</desc>  
 <line x1="60" y1="250" x2="480" y2="250" stroke="currentColor" stroke-width="1.5" />  
 <line x1="60" y1="250" x2="60" y2="20" stroke="currentColor" stroke-width="1.5" />  
 <text x="270" y="285" text-anchor="middle" fill="currentColor">applied push P (N)</text>  
 <text x="18" y="135" text-anchor="middle" fill="currentColor" transform="rotate(-90 18 135)">friction f (N)</text>  
 <line x1="60" y1="250" x2="305" y2="73.6" stroke="currentColor" stroke-width="2.5" />  
 <line x1="305" y1="73.6" x2="305" y2="108.9" stroke="currentColor" stroke-width="1.5" stroke-dasharray="5 4" />  
 <line x1="305" y1="108.9" x2="460" y2="108.9" stroke="currentColor" stroke-width="2.5" />  
 <line x1="60" y1="73.6" x2="305" y2="73.6" stroke="currentColor" stroke-width="1" stroke-dasharray="2 4" />  
 <circle cx="305" cy="73.6" r="4" fill="currentColor" />  
 <text x="70" y="66" fill="currentColor">max static = μs·N = 98 N</text>  
 <text x="318" y="102" fill="currentColor">sliding: μk·N = 78.4 N (constant)</text>  
 <text x="120" y="190" fill="currentColor" transform="rotate(-35 120 190)">sticking: f = P</text>  
 <text x="305" y="268" text-anchor="middle" fill="currentColor">98</text>  
</svg>

The graph assumes you start at rest and ramp the push upward. The sloped part is **static friction adjusting** to cancel whatever you apply. The flat part is **kinetic friction** with a fixed size.

**Invariant (the model in two lines).**

- **Static friction (no relative sliding):** $|f_s| \le \mu_s N$. The value is whatever $\Sigma F = ma$ demands, up to that cap.
- **Kinetic friction (relative sliding):** $f_k = \mu_k N$, directed opposite to the relative sliding. Usually $\mu_k < \mu_s$, which is why the graph drops.

$N$ is always **solved** from the perpendicular equation $\Sigma F_\perp = ma_\perp$ (as in *Weight, Normal Force, and Scale Readings*). It is never assumed to equal $mg$.

### Worked -> Faded Practice + Misconception Repair

**The procedure: assume stick, then test.**

```mermaid
flowchart TD
  A["Draw free-body diagram; solve N from the perpendicular equation"] --> B["ASSUME sticking: a = 0 along the surface"]
  B --> C["Solve the friction required, f_needed, from the parallel equation"]
  C --> D{"f_needed <= mu_s * N ?"}
  D -- "yes" --> E["Assumption holds: f = f_needed, a = 0"]
  D -- "no" --> F["Assumption contradicted: it slides"]
  F --> G["Replace f by mu_k * N, opposing the sliding"]
  G --> H["Solve a from the parallel equation: sum F = m a"]
```

**Worked example.** The 20 kg box from above ($\mu_s=0.50$, $\mu_k=0.40$). Find friction and acceleration for $P = 80$ N, then $P = 120$ N.

1. **Solve $N$.** Vertically $a_y = 0$, so $N = mg = 196$ N. Friction's rule needs $N$, so this comes first.
2. **Compute the cap.** $f_{max} = \mu_s N = 0.50 \times 196 = 98$ N.
3. **$P = 80$ N, assume sticking.** With $a_x = 0$, $P - f = 0$, so $f_{needed} = 80$ N, pointing opposite the push.
4. **Test it.** $80 \le 98$, so the assumption is consistent. The box stays put with $f = 80$ N and $a = 0$.
5. **$P = 120$ N, assume sticking.** The same step gives $f_{needed} = 120$ N.
6. **Test it.** $120 \le 98$ is false. The floor cannot supply 120 N, so the assumption is contradicted and the box slides.
7. **Switch to kinetic.** $f_k = 0.40 \times 196 = 78.4$ N, opposing the sliding.
8. **Solve for $a$.** $120 - 78.4 = 41.6 = 20a$, so $a = 2.08$ m/s² in the push direction.

*Why test at all?* Step 5's "120 N" is just what stickiness would need. The test checks whether the surfaces can actually provide it.

**Faded example.** A 5.0 kg block on a 35° incline, with $\mu_s = 0.60$ and $\mu_k = 0.45$. Axes: $x$ down the slope, $y$ perpendicular to it. Already done for you:

- $N = mg\cos\theta = 49\cos 35^\circ \approx 40.1$ N
- Weight component along the slope: $mg\sin\theta = 49\sin 35^\circ \approx 28.1$ N, pointing down the slope

> [!question] Faded Step  
> Finish it: (a) compute $f_{max}$; (b) assuming sticking, find $f_{needed}$ and its direction; (c) decide stick or slide; (d) if it slides, find $a$.
>
> > [!check]- Answer & Why  
> > (a) $f_{max} = 0.60 \times 40.1 \approx 24.1$ N.  
> > (b) Sticking means $a_x = 0$: $28.1 - f = 0$, so $f_{needed} \approx 28.1$ N, pointing **up** the slope.  
> > (c) $28.1 > 24.1$, so the assumption fails and the block **slides**.  
> > (d) $f_k = 0.45 \times 40.1 \approx 18.1$ N up the slope. Then $28.1 - 18.1 = 5.0\,a$ gives $a \approx 2.0$ m/s² down the slope.
> >
> > **Limit check:** sticking requires $mg\sin\theta \le \mu_s\, mg\cos\theta$. The mass cancels, leaving $\tan\theta \le \mu_s$. For $\mu_s = 0.60$ the critical angle is $\arctan 0.60 \approx 31^\circ$. So 35° must slide and 30° would stick, which agrees. Whether a block slips on a given surface does not depend on its mass.

**Misconception 1: "Static friction always equals $\mu_s N$."** The table refutes it. At $P=0$ the friction is 0, and at $P=80$ it is 80, not 98. $\mu_s N$ is a *ceiling* that the floor may supply, not a value it always supplies.

**Misconception 2: "Friction always opposes motion."**

> [!question] Misconception Probe  
> You walk forward on a level sidewalk without slipping. Your planted foot is momentarily at rest relative to the ground. In which direction does the sidewalk's friction push on your shoe: forward, backward, or zero? And what is the third-law partner of that force?
>
> > [!check]- Answer & Why  
> > **Forward.** Your foot pushes backward on the ground, trying to slip backward relative to it. Static friction resists that *attempted* sliding, so the ground pushes your shoe forward, and that forward push is the net horizontal force that accelerates you. The partner (equal, opposite, same type) is the friction force of your shoe on the ground, pointing backward. The correct rule is that friction opposes *relative sliding, or attempted sliding, between the two touching surfaces*. It does not oppose motion in general.

**Boundary conditions.** This model is an **empirical approximation**, a fitted rule rather than a derived law. It works well for dry, hard surfaces: wood, metal, rubber on pavement. It fails for fluids (no sticking threshold exists), for very soft or adhesive surfaces (tape, clean rubber on glass), and when $\mu$ changes with speed or surface condition.

### Exit Check (Production & Transfer)

> [!question] Exit Check 1: Causal Explanation  
> In your own words, explain why friction on a box at rest changes when you change your push, while friction on a box already sliding does not. Name what determines each.
>
> > [!check]- Answer & Why  
> > At rest, the box has $a = 0$, so the net force along the floor must be zero. Friction is whatever value cancels the other forces, so it changes when the push changes, up to the cap $\mu_s N$. Once sliding, nothing forces friction to cancel anything. Surfaces dragging over each other supply $\mu_k N$, which depends only on the normal force. The two cases are governed by different things: static friction by $\Sigma F = 0$ (limited by $\mu_s N$), kinetic friction by $\mu_k N$ directly.

> [!question] Exit Check 2: Novel Application  
> An 8.0 kg box sits on the flat bed of a truck ($\mu_s = 0.30$, $\mu_k = 0.25$). Relative to the ground, the truck accelerates forward at 2.0 m/s². (a) Does the box slide on the bed? What is the friction force's size and direction? (b) What is the largest truck acceleration for which the box does not slide?
>
> > [!check]- Answer & Why  
> > Use the ground frame (inertial). $N = mg = 78.4$ N, so $f_{max} = 0.30 \times 78.4 = 23.5$ N.  
> > (a) **Assume sticking:** the box must accelerate at 2.0 m/s² with the truck. Friction is the only horizontal force, so $f_{needed} = ma = 8.0 \times 2.0 = 16$ N, directed **forward**. $16 \le 23.5$, so the box does not slide.  
> > (b) Setting $f_{needed} = f_{max}$ gives $ma = \mu_s mg$, so $a_{max} = \mu_s g = 0.30 \times 9.8 \approx 2.9$ m/s². The mass cancels.  
> > The friction points in the direction the box is *moving*, so it is what accelerates the box, not what opposes it.

> [!question] Exit Check 3: Transfer (Normal Force Is Not Always $mg$)  
> A 10 kg crate rests on a level floor ($\mu_s = 0.50$, $\mu_k = 0.40$). You push it with a 60 N force aimed 30° **below** the horizontal. Does the crate move? Give the friction force.
>
> > [!check]- Answer & Why  
> > Vertically: $N = mg + P\sin 30^\circ = 98 + 30 = 128$ N, because your push has a downward component. Then $f_{max} = 0.50 \times 128 = 64$ N.  
> > Horizontally, assume sticking: $f_{needed} = P\cos 30^\circ \approx 52.0$ N. Since $52.0 \le 64$, the crate **does not move**, and friction is about 52.0 N, opposite the horizontal push.  
> > Had you used $N = mg = 98$ N, the cap would be 49 N and you would wrongly predict sliding. Always solve $N$ from the perpendicular equation.

### Retention Anchors

**Core primitives**

- Friction is a contact force *parallel* to the surface. $N$ is the *perpendicular* one.
- Static: $|f_s| \le \mu_s N$, and its value is set by $\Sigma F = ma$. Kinetic: $f_k = \mu_k N$ against the relative sliding.
- $\mu$ is a unitless ratio. Usually $\mu_k < \mu_s$.

**Causal edges**

- Perpendicular equation $\to$ $N$ $\to$ the friction cap and $f_k$.
- Assume $a=0$ $\to$ $f_{needed}$ $\to$ compare with $\mu_s N$ $\to$ stick or slide.
- Slide $\to$ replace $f$ by $\mu_k N$ $\to$ parallel $\Sigma F = ma$ gives $a$.
- Incline: $\tan\theta$ against $\mu_s$ decides sticking, and mass cancels.

**Boundary conditions**

- Empirical approximation, not a fundamental law.
- Fails for fluids and for very soft or adhesive surfaces.
- Friction opposes *relative (or attempted) sliding* of the surfaces, not motion in general. It can drive an object forward (walker, box on a truck bed).

**Next:** ch03.it03, *Tension and Connected Bodies*.

## Tension and Connected Bodies

## Tension and Connected Bodies

### Advance Organizer

**Goal.** Solve problems where two or more objects are joined by a rope: a block dragged along a table by a hanging weight, or two weights over a pulley. You will draw **one free-body diagram per object**, link the diagrams with two facts about the rope, and solve the pair of equations together.

**You already have:**

- $\Sigma F = ma$ applied component by component (ch02), including weight $mg$ and the normal force $N$ solved from $\Sigma F = ma$ (ch02.it05 refresher: $N$ is whatever the surface must push with so the object does not accelerate into it, and it equals $mg$ only in special cases).
- Solving **two linked equations** by substitution or adding (ch00.it02 refresher: use one equation to remove an unknown from the other).
- The third law: the two forces of an interaction pair act on **different bodies** (ch02.it03).

**Use this procedure when** two or more bodies are connected by a rope and you must find an acceleration or a rope force. It does not apply as-is when the rope goes slack or is heavy (see Boundary Conditions).

**New ideas (three):** tension as a rope's pull along itself; the ideal rope and pulley assumptions; shared acceleration linking two diagrams.

---

> [!question] Entry Prediction  
> A 4 kg block sits on a **frictionless** table. A light rope runs from the block over a frictionless pulley at the table's edge to a hanging 1 kg mass. Released from rest, the hanging mass speeds up downward. Its weight is $mg = 1 \times 9.8 = 9.8\ \text{N}$.
>
> Is the rope's tension $T$ **larger than, equal to, or smaller than** 9.8 N? Argue using only the hanging mass's diagram, before computing anything.

> [!check]- Answer & Why  
> **Smaller than 9.8 N.** The hanging mass has two forces on it: weight $mg$ down and the rope's pull $T$ up. It accelerates downward, so the net force is downward and $mg - T > 0$, which means $T < mg$. If $T$ were equal to 9.8 N, the forces would cancel and the mass could only hover or move at constant velocity. The solved value below is $T = 7.84\ \text{N}$.

---

### Conceptual Why + Worked Example

#### What tension is

**Tension** is the pull a rope exerts along its own length on whatever is attached to it. Imagine cutting the rope anywhere and clamping a force meter into the gap: the number it reads is the tension at that spot.

Three facts about tension, each tied to a named agent (the rope):

- It pulls **along the rope and away from the object**. A rope can pull but cannot push.
- The rope pulls on the block, and the block pulls back on the rope with an equal and opposite force. That is a third-law pair, and the two forces act on different bodies. The block's diagram contains only the rope's pull on it.
- The tension is **one number per rope segment**, not one number per end.

**Misconception check: "two people pulling with 100 N each make 200 N of tension."**  
Tie one end of the rope to a wall and pull the other end with 100 N. The rope is at rest, so the wall must pull back with 100 N, and a force meter in the middle reads **100 N**. Now swap the wall for a second person who pulls with 100 N. The rope's end feels exactly the same 100 N pull, so the tension is **still 100 N**. A second pull does not add; it takes over the wall's job.

#### The two ideal-rope assumptions that link the diagrams

| Assumption | What it means | What it buys you |
| --- | --- | --- |
| **Massless rope, massless frictionless pulley** | The rope and pulley have negligible mass, and the pulley only redirects the rope | **Same $T$ at both ends.** Take a piece of massless rope: $\Sigma F = m a = 0 \times a = 0$, so the two end forces must be equal in size however fast it accelerates. |
| **Rope does not stretch (and stays taut)** | The rope's length is fixed | **Same acceleration magnitude** for both bodies. If one moves 1 m along the rope, so does the other. |

Notice the first row is about the rope's mass, not the third law. The equal tensions at the two ends come from the rope being massless.

```mermaid
flowchart TD
  R["Ideal rope + pulley"] -->|"same T at both ends"| B1["Block diagram: sum of F = m1 a"]
  R -->|"same T at both ends"| B2["Hanger diagram: sum of F = m2 a"]
  R -->|"no stretch: same a"| B1
  R -->|"no stretch: same a"| B2
  B1 --> S["Two equations, two unknowns: T and a"]
  B2 --> S
  S --> X["Substitute or add: find a, then T"]
```

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 250" role="img" aria-label="Table-and-hanger setup with one free-body diagram per body" style="max-width:100%;height:auto;font-family:sans-serif;font-size:13px">  
 <title>Table-and-hanger setup and its two free-body diagrams (svg_diagram)</title>  
 <g stroke="currentColor" fill="none" stroke-width="2">  
 <rect x="20" y="100" width="220" height="16" />  
 <rect x="70" y="60" width="60" height="40" />  
 <circle cx="250" cy="92" r="12" />  
 <path d="M130,80 L250,80 A12,12 0 0 1 262,92 L262,165" />  
 <rect x="242" y="165" width="40" height="40" />  
 </g>  
 <g fill="currentColor">  
 <text x="78" y="85">m₁ = 4 kg</text>  
 <text x="288" y="190">m₂ = 1 kg</text>  
 <text x="95" y="140">frictionless table</text>  
 <text x="150" y="70">rope</text>  
 </g>  
 <g stroke="currentColor" fill="none" stroke-width="2" marker-end="url(#ah)">  
 <line x1="400" y1="90" x2="400" y2="35" />  
 <line x1="400" y1="90" x2="400" y2="150" />  
 <line x1="400" y1="90" x2="465" y2="90" />  
 <line x1="560" y1="90" x2="560" y2="35" />  
 <line x1="560" y1="90" x2="560" y2="150" />  
 </g>  
 <g fill="currentColor">  
 <circle cx="400" cy="90" r="4" />  
 <circle cx="560" cy="90" r="4" />  
 <text x="408" y="42">N</text>  
 <text x="408" y="148">m₁g</text>  
 <text x="470" y="85">T</text>  
 <text x="568" y="42">T</text>  
 <text x="568" y="148">m₂g</text>  
 <text x="365" y="20">Block diagram (a → right)</text>  
 <text x="520" y="20">Hanger (a ↓)</text>  
 <text x="330" y="190">Linked by: same T (massless rope and pulley)</text>  
 <text x="330" y="210">and same a (rope does not stretch).</text>  
 </g>  
</svg>

#### Worked example: the entry-prediction system

A 4 kg block on a frictionless table is tied over a frictionless pulley to a hanging 1 kg mass. Use $g = 9.8\ \text{m/s}^2$. Find $a$ and $T$.

**Step 1: Choose the systems.** Take two systems, the block and the hanger, with one diagram each. *Why:* the rope force $T$ is internal to a single "block + hanger" system, so it would vanish from the equations. Separate diagrams make it visible and solvable.

**Step 2: List the forces on each body.**

- Block: weight $m_1 g$ down (Earth), normal force $N$ up (table), tension $T$ to the right (rope). The table is frictionless, so no friction.
- Hanger: weight $m_2 g$ down (Earth), tension $T$ up (rope).

**Step 3: Pick axes that follow the rope.** For the block, positive is to the right, toward the pulley. For the hanger, positive is **down**. *Why:* the block moves right exactly when the hanger moves down. With these choices both bodies have the **same positive acceleration $a$**, so a single symbol serves both diagrams.

**Step 4: Write $\Sigma F = ma$ for each body.**

- Block, vertical: $N - m_1 g = 0$, so $N = 4 \times 9.8 = 39.2\ \text{N}$. This does not involve $T$ or $a$.
- Block, horizontal: $T = m_1 a$. (1)
- Hanger, vertical (down positive): $m_2 g - T = m_2 a$. (2)

**Step 5: Eliminate $T$.** Substitute (1) into (2):

$$
m_2 g - m_1 a = m_2 a \quad\Rightarrow\quad a = \frac{m_2 g}{m_1 + m_2} = \frac{1 \times 9.8}{4 + 1} = 1.96\ \text{m/s}^2
$$

**Step 6: Back-substitute for $T$.**

$$
T = m_1 a = 4 \times 1.96 = 7.84\ \text{N}
$$

**Step 7: Check.**

- *Second equation:* $m_2 g - T = 9.8 - 7.84 = 1.96 = m_2 a$. ✓
- *Units:* kg·m/s² = N. ✓
- *Prediction:* $T = 7.84\ \text{N} < 9.8\ \text{N}$. ✓
- *Limit $m_1 \to 0$:* $a \to g$ and $T \to 0$. The hanger is in free fall, as it should be with nothing to drag.
- *Limit $m_1 \to \infty$:* $a \to 0$ and $T \to m_2 g$. Only here, when the hanger does not accelerate, does tension equal the hanging weight.

**Misconception check: "tension equals the hanging weight."** This is true only when the hanger's acceleration is zero. Whenever the hanger accelerates, $T \ne m_2 g$.

---

### Faded Example

**Atwood machine.** A frictionless, massless pulley carries a light rope with a 3 kg mass on one side and a 2 kg mass on the other. Released from rest, the 3 kg mass descends. Use $g = 9.8\ \text{m/s}^2$.

Given so far:

- One diagram per mass. Each has weight down and tension $T$ up. There is no table and no normal force.
- Axes: for the 3 kg mass, positive is **down**; for the 2 kg mass, positive is **up**. Both then share the same positive acceleration $a$.
- Equation for the 3 kg mass: $3g - T = 3a$. (A)

> [!question] Your turn
>
> 1. Write the equation for the 2 kg mass (up is positive).
> 2. Combine it with (A) to find $a$.
> 3. Find $T$, and check it using (A).
> 4. Is $T$ larger or smaller than $2g$? Larger or smaller than $3g$? Explain in words.

> [!check]- Answer & Why
>
> 1. The 2 kg mass is pulled up by $T$ and down by $2g$, and it accelerates **up**: $T - 2g = 2a$. (B)
> 2. Add (A) and (B). The $T$ terms cancel: $3g - 2g = 3a + 2a$, so $a = g/5 = 1.96\ \text{m/s}^2$. Adding works because $T$ appears with opposite signs. This is the same two-linked-equations move from ch00.it02.
> 3. From (B), $T = 2(g + a) = 2(9.8 + 1.96) = 23.52\ \text{N}$. Check with (A): $3(9.8 - 1.96) = 3 \times 7.84 = 23.52\ \text{N}$. ✓
> 4. $T = 23.52\ \text{N}$, while $2g = 19.6\ \text{N}$ and $3g = 29.4\ \text{N}$, so $2g < T < 3g$. The 2 kg mass accelerates **up**, so the upward force on it ($T$) must exceed its weight. The 3 kg mass accelerates **down**, so its weight must exceed $T$. The tension is a compromise between the two weights, so it cannot equal either one.

---

### Boundary Conditions & Failure Modes

| If this assumption fails... | What breaks | What to do |
| --- | --- | --- |
| **Rope has real mass** (a heavy chain) | Tension varies along the rope: the top segment must hold up the segments below it. "Same $T$ at both ends" is false. | Treat the rope as a body with its own diagram, or avoid the ideal model. |
| **Pulley has mass or friction** | The tensions on the two sides differ, because the pulley's own turning needs a net push from the two rope forces. | This needs rotational ideas, which come later. Until then, state "ideal pulley" explicitly. |
| **Rope stretches** | The bodies no longer share one acceleration, and the link is lost. | Treat the rope as inextensible, or model the stretch separately. |
| **Rope goes slack** | A rope cannot push, so $T = 0$ and the two diagrams decouple. Each body moves on its own. | If your solved $T$ comes out **negative**, the rope-taut assumption was wrong. Redo with $T = 0$. |
| **Friction on the table** | The model still works, but the block's diagram gains a friction force. | Add kinetic friction $\mu_k N$ opposite the sliding direction. Use assume-stick-then-test first if motion is not certain. |

**Direction guess.** You pick the positive direction by guessing which way things move. If the solved $a$ is negative, the system moves the opposite way. The size is still right, but the diagrams' arrow-sign choices need flipping.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> A 6 kg block sits on a **frictionless** slope inclined at $30^\circ$. A light rope runs from the block, parallel to the slope, over a frictionless pulley at the top of the slope, to a 2 kg mass hanging freely. Use $g = 9.8\ \text{m/s}^2$ and $\sin 30^\circ = 0.5$.
>
> Draw one diagram per body. Find the acceleration, say which way the block moves, and find the tension. Show a check using the *other* body's equation.

> [!check]- Answer & Why  
> **Setup.** Block: weight resolved along the slope gives $m_1 g \sin 30^\circ = 6 \times 9.8 \times 0.5 = 29.4\ \text{N}$ down the slope. The normal force balances the into-the-slope component and does not affect the along-slope motion. The rope pulls up the slope with $T$. Hanger: weight $19.6\ \text{N}$ down, $T$ up.
>
> **Direction.** The block's pull down the slope (29.4 N) exceeds the hanger's weight (19.6 N), so the block slides **down** the slope and the hanger rises. Take "block down the slope" and "hanger up" as the positive directions so both share $a$.
>
> **Equations.**
>
> - Block: $29.4 - T = 6a$.
> - Hanger: $T - 19.6 = 2a$.
>
> Add them: $9.8 = 8a$, so $a = 1.225\ \text{m/s}^2$.
>
> **Tension.** From the hanger, $T = 19.6 + 2(1.225) = 22.05\ \text{N}$.
>
> **Check with the block.** $29.4 - 22.05 = 7.35 = 6 \times 1.225$. ✓
>
> **Why it makes sense.** $T = 22.05\ \text{N}$ lies between 19.6 N and 29.4 N, as the Atwood result did. The slope only changed the block's driving force from $m_1 g$ to $m_1 g \sin 30^\circ$ (the limit check from the slope unit). The rope-linking method was identical.

> [!question] Transfer: Tension depends on which body the rope must accelerate  
> Two crates sit on a frictionless floor, joined by a light rope: crate A (3 kg) and crate B (2 kg). A person pulls horizontally on crate B with a steady 10 N force, so the order is person, B, rope, A.
>
> 1. Find the acceleration and the tension in the rope.
> 2. Now the person pulls on crate A instead (person, A, rope, B), again with 10 N. What is the tension now?
> 3. In both cases, is the tension 10 N? Explain why or why not, using the "100 N at each end" idea.

> [!check]- Answer & Why
>
> 1. Treat both crates together to get $a$: $a = 10 / (3 + 2) = 2\ \text{m/s}^2$. Then draw crate A alone: the rope is its only horizontal force, so $T = m_A a = 3 \times 2 = 6\ \text{N}$. Check on crate B: $10 - T = 4 = 2 \times 2$, so $T = 6\ \text{N}$. ✓
> 2. The acceleration is unchanged at $2\ \text{m/s}^2$. Now the rope's job is to accelerate crate B: $T = m_B a = 2 \times 2 = 4\ \text{N}$.
> 3. **Neither is 10 N.** The rope's tension is the force needed to accelerate the crate behind it, and it differs from the applied force. The "100 N at each end" idea says a tension equals the pull at *one* end when the rope is balanced. Here the rope is not balanced by a wall; it transmits only the part of the 10 N that the trailing crate needs. The hand's 10 N is shared among all the mass being accelerated, and the rope carries only what the mass behind it needs.

---

### Retention Anchors

**Decision triggers**

- Rope joins two or more bodies and you need an internal force: **one diagram per body**, not one for the whole system.
- Choose each body's positive axis **along the rope's direction of travel** so both share the same $a$.
- Unknowns $T$ and $a$ with two equations: **add or substitute**.

**Invariants (for an ideal rope and pulley)**

- Same $T$ throughout the rope (massless rope and pulley).
- Same $a$ in magnitude for all connected bodies (inextensible rope).
- $T$ is never negative. A rope pulls, never pushes.

**Common error traps**

| Trap | Why it fails |
| --- | --- |
| "$T = m_2 g$ always" | Only true when the hanger does not accelerate. Otherwise the hanger's net force is nonzero. |
| "$N = mg$ on the block" | It happens to hold here (flat, nothing vertical but weight and $N$), but it is solved from $\Sigma F = ma$, not assumed. On a slope $N$ is not $mg$. |
| "Two 100 N pulls give 200 N tension" | The second pull replaces the wall. The tension is 100 N. |
| "Equal $T$ at both ends comes from the third law" | It comes from the rope being massless. The third law pairs each end's force with a force on the rope. |
| Different symbols for the two accelerations | An inextensible rope forces the same magnitude. Use one $a$. |
| Solved $T < 0$ | The rope-taut assumption is violated. Set $T = 0$ and the bodies move independently. |

## Circular-Motion Dynamics

## Circular-Motion Dynamics

### Advance Organizer

**Goal.** For a flat bend, a hilltop or a vertical loop, you will build the force equation from a diagram, solve it, and find when the circle can no longer be maintained.

**What you already have**

- **Circular motion:** an object moving at speed $v$ on a circle of radius $r$ has an acceleration of size $v^2/r$ toward the centre, because its velocity keeps changing direction.
- **Normal force:** $N$ is a surface's push, perpendicular to the surface. You solve for it from $\Sigma F = ma$, and it need not equal $mg$.
- **Friction:** static friction takes whatever value is needed, up to a limit of $\mu_s N$.

**Words used here**

| Word | Plain meaning |
| --- | --- |
| Radial | Along the line through the circle's centre |
| Tangential | Along the direction of travel, touching the circle |
| Centripetal | "Centre-seeking": it describes a **direction** |
| Centrifugal | "Centre-fleeing": pointing outward |
| Crest | The rounded top of a hill |

**When to use this procedure:** the object is following a curved path, and you want a force, or the speed at which something slips, goes slack or lifts off.

Throughout, $g = 9.8\ \text{m/s}^2$, air resistance is neglected, and each object is treated as a point particle.

> [!question] Entry Prediction  
> Commit to an answer for each before opening the key.
>
> 1. A car turns left, and you feel pressed against the right-hand door. What object is pushing you outward?
> 2. The door flies open and your seat is perfectly slippery. Seen from the ground, what path do you start to follow?
> 3. A car drives over a crest. Is the road's push on it greater than, equal to, or less than $mg$?

> [!check]- Answer & Why
>
> 1. **Nothing pushes you outward.** Your body tends to keep going straight while the car turns left. The door moves into your path and pushes you **left**, toward the centre.
> 2. **A straight line**, along the direction you were moving at that instant. With no sideways force, your velocity does not turn.
> 3. **Less than $mg$.** At the crest the centre of the circle is below the car, so the acceleration points down. The downward force must therefore beat the upward one. Writing $N = mg$ would mean zero net force and a car moving in a straight line.

---

### Conceptual Why + Worked Example

#### Start with one concrete case

A $0.20$ kg puck slides on a frictionless table, tied by a string to a nail. It circles at $2.0$ m/s with radius $0.50$ m.

Its acceleration is $v^2/r = (2.0)^2/0.50 = 8.0\ \text{m/s}^2$ toward the nail. So the net force toward the nail must be

$$
ma = 0.20 \times 8.0 = 1.6\ \text{N}
$$

Now ask **who** supplies it. Gravity and the table's push are vertical and cancel. The only horizontal agent is the string. Therefore the tension is $T = 1.6$ N.

That gives the central idea:

$$
\underbrace{\Sigma F_{\text{inward}}}_{\text{real forces, each with an agent}} = \underbrace{\frac{mv^2}{r}}_{\text{mass × required acceleration}}
$$

The right-hand side is **not a force**. It is the value the real forces must add up to if the object is to stay on this circle. The units agree: $\text{kg}\cdot(\text{m/s})^2/\text{m} = \text{kg}\cdot\text{m/s}^2 = \text{N}$.

> [!warning] Misconception: "Centripetal force is an extra arrow"  
> Suppose you draw the tension **and** a separate "centripetal force" $mv^2/r$. Then $T + mv^2/r = mv^2/r$, which gives $T = 0$: a limp string holding a circling puck. That is absurd. "Centripetal" names the direction of the net force. Tension, friction, gravity or $N$ does the actual pulling or pushing.

> [!warning] Misconception: "A centrifugal force throws riders outward"  
> Every real force has an agent. From the ground, no object pushes a rider outward. Inertia carries the rider straight on, and the wall, door or seat gets in the way and pushes **inward**.

#### The procedure

```mermaid
flowchart TD
    A["Freeze one instant and mark the circle's centre"] --> B["Draw real forces, each with a named agent"]
    B --> C["Radial axis: positive toward the centre"]
    C --> D["Sum of inward components = m v² / r"]
    D --> E["Add a perpendicular equation if needed"]
    E --> F{"Is N or T negative, or friction above its limit?"}
    F -- "No" --> G["The circle is possible"]
    F -- "Yes" --> H["The circle fails: lift-off, slack string or skid"]
```

| Step | Why it works |
| --- | --- |
| Freeze one instant | The inward direction changes as the object moves |
| Real forces only | $\Sigma F$ counts interactions, and $ma$ is their result |
| Radial axis toward centre | The turning acceleration lies wholly on this line. On slopes you aligned an axis with the acceleration for the same reason |
| Set inward sum to $mv^2/r$ | This is $\Sigma F = ma$ on the radial axis |
| Perpendicular equation | Supplies another unknown, often $N$ |
| Test the limits | Algebra can demand a force that the real contact cannot give |

A force toward the centre enters with a $+$ sign, a force away from it with a $-$ sign, and a force at right angles to the radius does not appear.

#### The lose-contact condition

A surface can **push but not pull**, so $N \ge 0$. A string can **pull but not push**, so $T \ge 0$. The borderline between keeping and losing contact is therefore $N = 0$, and the borderline for a string going slack is $T = 0$.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 545" font-family="sans-serif" font-size="14">  
<title>Circular-motion force diagrams (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="545" fill="`#ffffff`" />  
<line x1="320" y1="10" x2="320" y2="535" stroke="`#cccccc`" />  
<line x1="10" y1="268" x2="630" y2="268" stroke="`#cccccc`" />  
<g fill="`#222222`" text-anchor="middle" font-weight="bold">  
<text x="160" y="22">A. Flat bend (from above)</text>  
<text x="480" y="22">B. Crest (side view)</text>  
<text x="160" y="292">C. Top of loop</text>  
<text x="480" y="292">D. Bottom of loop</text>  
</g>  
<path d="M 173.6 249.6 A 130 130 0 0 0 173.6 50.4" fill="none" stroke="`#777777`" stroke-width="2" stroke-dasharray="6 4" />  
<circle cx="90" cy="150" r="4" fill="`#222222`" />  
<circle cx="220" cy="150" r="10" fill="`#555555`" />  
<line x1="208" y1="150" x2="130" y2="150" stroke="`#b03a2e`" stroke-width="3" marker-end="url(#ahF)" />  
<line x1="220" y1="138" x2="220" y2="70" stroke="`#1f618d`" stroke-width="2" stroke-dasharray="4 3" marker-end="url(#ahV)" />  
<text x="62" y="172" fill="`#222222`">centre</text>  
<text x="140" y="172" fill="`#b03a2e`">friction</text>  
<text x="228" y="82" fill="`#1f618d`">v (not a force)</text>  
<path d="M 393.4 180 A 100 100 0 0 1 566.6 180" fill="none" stroke="`#777777`" stroke-width="3" />  
<circle cx="480" cy="120" r="10" fill="`#555555`" />  
<line x1="480" y1="110" x2="480" y2="68" stroke="`#b03a2e`" stroke-width="3" marker-end="url(#ahF)" />  
<line x1="480" y1="130" x2="480" y2="200" stroke="`#b03a2e`" stroke-width="3" marker-end="url(#ahF)" />  
<circle cx="480" cy="230" r="4" fill="`#222222`" />  
<text x="490" y="82" fill="`#b03a2e`">N</text>  
<text x="490" y="198" fill="`#b03a2e`">mg</text>  
<text x="492" y="234" fill="`#222222`">centre</text>  
<text x="480" y="258" fill="`#222222`" text-anchor="middle">inward is down: mg − N = mv²/r</text>  
<circle cx="160" cy="400" r="80" fill="none" stroke="`#777777`" stroke-width="3" />  
<circle cx="160" cy="330" r="9" fill="`#555555`" />  
<line x1="153" y1="339" x2="153" y2="368" stroke="`#b03a2e`" stroke-width="3" marker-end="url(#ahF)" />  
<line x1="167" y1="339" x2="167" y2="386" stroke="`#b03a2e`" stroke-width="3" marker-end="url(#ahF)" />  
<circle cx="160" cy="400" r="4" fill="`#222222`" />  
<text x="134" y="364" fill="`#b03a2e`">N</text>  
<text x="176" y="378" fill="`#b03a2e`">mg</text>  
<text x="170" y="414" fill="`#222222`">centre</text>  
<text x="160" y="532" fill="`#222222`" text-anchor="middle">inward is down: N + mg = mv²/r</text>  
<circle cx="480" cy="400" r="80" fill="none" stroke="`#777777`" stroke-width="3" />  
<circle cx="480" cy="470" r="9" fill="`#555555`" />  
<line x1="480" y1="461" x2="480" y2="410" stroke="`#b03a2e`" stroke-width="3" marker-end="url(#ahF)" />  
<line x1="480" y1="479" x2="480" y2="512" stroke="`#b03a2e`" stroke-width="3" marker-end="url(#ahF)" />  
<circle cx="480" cy="400" r="4" fill="`#222222`" />  
<text x="490" y="440" fill="`#b03a2e`">N</text>  
<text x="490" y="508" fill="`#b03a2e`">mg</text>  
<text x="492" y="398" fill="`#222222`">centre</text>  
<text x="480" y="532" fill="`#222222`" text-anchor="middle">inward is up: N − mg = mv²/r</text>  
</svg>

*Figure 1 (svg_diagram): the method stays the same while the signs follow the direction of the centre. Arrow lengths are not to scale. In panel A, $N$ and $mg$ point out of and into the page.*

#### Worked Example A: a car on a flat bend

A $1200$ kg car takes a flat bend of radius $50$ m at a steady $14$ m/s. The coefficient of static friction is $\mu_s = 0.80$. Does it skid? What is its fastest safe speed?

**1. Forces and agents.** Gravity $mg$ (Earth, down), normal force $N$ (road, up), friction $f$ (road on tyres, sideways toward the centre).  
*Why static friction:* the car moves forward, but its tyres are not sliding **sideways** across the road.

**2. Vertical axis.** The car does not accelerate up or down:

$$
N - mg = 0 \Rightarrow N = 11760\ \text{N}
$$

*Why $N = mg$ here:* the equation says so for this flat road. It is a result, not a starting rule.

**3. Radial axis.** Friction is the only inward force:

$$
f = \frac{mv^2}{r} = \frac{1200 \times 14^2}{50} = 4704\ \text{N}
$$

**4. Test the limit.** The maximum is $\mu_s N = 0.80 \times 11760 = 9408$ N. Since $4704 < 9408$, the car **does not skid**.  
*Why not set $f = \mu_s N$ at step 3:* static friction supplies only what is needed.

**5. Fastest speed.** At the borderline, friction is at its maximum:

$$
\mu_s mg = \frac{mv^2}{r} \Rightarrow v = \sqrt{\mu_s g r} = \sqrt{0.80 \times 9.8 \times 50} \approx 19.8\ \text{m/s}
$$

The mass cancels. On a wet road with $\mu_s = 0.35$, the limit drops to about $13.1$ m/s, so the same car at $14$ m/s would skid.

#### Worked Example B: a vertical loop

A $60$ kg rider goes round a circular loop of radius $8.0$ m. Measured speeds are $12$ m/s at the top and $20$ m/s at the bottom. Find the seat's push at each point, and the slowest speed at the top that keeps contact.

Here $mg = 60 \times 9.8 = 588$ N.

**Top** (panel C). The centre is below, so inward is down. The rider is upside down, and the seat is above the rider, so it pushes **down**.

$$
N + mg = \frac{mv^2}{r} \Rightarrow N = \frac{60 \times 12^2}{8.0} - 588 = 1080 - 588 = 492\ \text{N}
$$

*Why both are positive:* both point toward the centre.

**Bottom** (panel D). The centre is above, so inward is up. Now gravity points away from the centre.

$$
N - mg = \frac{mv^2}{r} \Rightarrow N = \frac{60 \times 20^2}{8.0} + 588 = 3000 + 588 = 3588\ \text{N}
$$

*Why so large:* the seat must cancel gravity **and also** turn the rider upward. This is about $6$ times the rider's weight.

**Slowest speed at the top.** Set $N = 0$, so gravity alone does the turning:

$$
mg = \frac{mv^2}{r} \Rightarrow v = \sqrt{gr} = \sqrt{9.8 \times 8.0} \approx 8.9\ \text{m/s}
$$

**Check below the limit.** At $7.0$ m/s the equation gives $N = 367.5 - 588 = -220.5$ N. A seat cannot pull, so the rider cannot follow this circle on the seat's push and gravity. A safety harness would have to supply the pull.

---

### Faded Example

A $900$ kg car drives over a crest of radius $30$ m at $12$ m/s. Find the road's push, then the speed at which the car just leaves the road.

**Step 1 (given).** Forces: $mg$ from Earth, down; $N$ from the road, up.

**Step 2 (given).** The centre of the circle is below the car.

> [!question] Fill in Steps 3 to 6
>
> - **Step 3:** The positive radial direction is ______.
> - **Step 4:** The radial equation is ______ $= \dfrac{mv^2}{r}$.
> - **Step 5:** $N =$ ______ N.
> - **Step 6:** At lift-off, ______ $= 0$, so $v =$ ______ m/s.

> [!check]- Answer & Why
>
> - **Step 3: down**, because positive means toward the centre.
> - **Step 4: $mg - N$.** Gravity points inward and the road's push points outward. The outward push is real: the road is its agent.
> - **Step 5:** $mg = 8820$ N and $mv^2/r = 900 \times 144/30 = 4320$ N, so $N = 8820 - 4320 = 4500$ N. This is about half of $mg$, which is why you feel light on a hilltop.
> - **Step 6:** $N = 0$, so $mg = mv^2/r$ and $v = \sqrt{9.8 \times 30} \approx 17$ m/s. **Above** this speed, gravity is too weak to bend the path as sharply as the road curves, and the car leaves the ground.
>
> Compare with the loop: both limits come out as $\sqrt{gr}$. On a crest it is a **maximum** speed. At the top of a loop it is a **minimum** speed. Derive the direction of the limit from $N \ge 0$ each time.

---

### Boundary Conditions & Failure Modes

| Situation | What changes |
| --- | --- |
| **You adopt the spinning viewpoint** (a "rotating frame") | A rider at rest in that view has zero acceleration there. To balance the forces you must add an outward centrifugal term $mv^2/r$. It is bookkeeping with no agent |
| **You stay on the ground** (an inertial frame) | No centrifugal term. Never mix the two descriptions |
| **A rigid rod, or a track that grips from both sides** | It can push or pull, so $N = 0$ or $T = 0$ is no longer a point of failure |
| **Speed is changing** | The radial equation still holds at each instant using the speed at that instant. Forces along the path change the speed, so $v^2/r$ is only the radial part of the acceleration |
| **Contact is lost or the string goes slack** | The circle equation stops applying. With only gravity acting, use projectile motion |
| **The car skids** | Friction becomes kinetic, and the car no longer follows the bend |

For a vertical loop, this unit gives you no way to predict the speed at one height from the speed at another. Each speed must be given.

**Limit check:** as $r$ becomes very large, the path approaches a straight line and $mv^2/r$ approaches zero. A crest then gives $N = mg$, as a flat road should.

---

### Exit Check (Unassisted Problem & Transfer)

Close the material above. Draw a diagram before writing any equation.

> [!question] Problem 1: ball on a string  
> A $0.25$ kg ball swings in a vertical circle on a string of length $0.80$ m. Its speed is $4.0$ m/s at the top and $6.9$ m/s at the bottom.
>
> 1. Find the tension at the top and at the bottom.
> 2. Find the minimum speed at the top for the string to stay taut.
> 3. What happens if the ball is moving at only $2.0$ m/s when it is at the top?

> [!check]- Answer & Why  
> Here $mg = 2.45$ N.
>
> 1. **Top:** both forces point down, toward the centre. $T + mg = mv^2/r$, so $T = 0.25 \times 16/0.80 - 2.45 = 5.0 - 2.45 \approx 2.6$ N.  
>    **Bottom:** tension points inward and gravity outward. $T - mg = mv^2/r$, so $T = 0.25 \times 47.61/0.80 + 2.45 \approx 17.3$ N. A string is under much more strain here.
> 2. Set $T = 0$: $v = \sqrt{gr} = \sqrt{9.8 \times 0.80} = 2.8$ m/s.
> 3. The equation would need $T = 1.25 - 2.45 = -1.2$ N. A string cannot push, so it goes slack and the ball leaves the circle, moving as a projectile until the string tightens again.

> [!question] Problem 2 (transfer): the conical pendulum  
> A $0.20$ kg ball on a $1.0$ m string moves in a **horizontal** circle while the string makes a steady $37^\circ$ angle with the vertical. The string traces out a cone. Take $\sin 37^\circ = 0.60$ and $\cos 37^\circ = 0.80$.
>
> 1. Find the tension and the speed.
> 2. A classmate draws tension, gravity and an outward "centrifugal force", while working from the ground. What is wrong?

> [!check]- Answer & Why
>
> 1. The circle is horizontal and its centre is directly **below the support point**, level with the ball. So the radial axis is horizontal, not along the string. The radius is $r = 1.0 \times 0.60 = 0.60$ m.  
>    **Vertical** (no acceleration): $T\cos 37^\circ = mg$, so $T = 1.96/0.80 = 2.45$ N.  
>    **Radial:** $T\sin 37^\circ = mv^2/r$, so $1.47 = 0.20\,v^2/0.60$. This gives $v^2 = 4.41$ and $v = 2.1$ m/s.  
>    Only the inward **component** of tension turns the ball. The other component holds it up. Note that $T$ is larger than $mg$.
> 2. From the ground, the outward arrow has no agent. Including it would suggest the forces balance, and balanced forces give straight-line motion, not a circle.

**Gate:** move on when you can solve both without looking, and can say why each force has its sign. If a sign went wrong, redraw the diagram with the centre marked first. If you used $N = mg$ or $T = mg$ without an equation, redo the faded example.

---

### Retention Anchors

**Decision triggers**

| You read | You do |
| --- | --- |
| "Bend", "loop", "crest", "circle" | Mark the centre, then point the radial axis at it |
| "Just leaves", "just stays on" | Set $N = 0$ |
| "String just goes slack" | Set $T = 0$ |
| "Just skids" on a flat bend | Set friction to $\mu_s N$ |

**Invariants**

- Real inward components minus outward ones equal $mv^2/r$.
- Every force arrow has a named agent.
- $N \ge 0$ for a surface and $T \ge 0$ for a string.

**Error traps**

- Drawing $mv^2/r$ as an arrow.
- Adding an outward force while working from the ground.
- Assuming $N = mg$ on a crest, in a loop or anywhere without checking the equation.
- Pointing the radial axis along a string or a slope when the circle's centre lies elsewhere.
- Treating $\sqrt{gr}$ as always a minimum or always a maximum.

## Ideal Springs and Hooke's Law

## Ideal Springs and Hooke's Law

### Advance Organizer

**Where you are.** In this chapter you have met forces that depend on *situation*: the normal force adjusts to whatever keeps a block from sinking into a table, static friction adjusts up to a limit, and tension adjusts to whatever keeps a rope taut. Each of those forces has a size that you *solve for* from $\Sigma F = ma$. A spring is different. Its force depends on one measurable thing: **how far it has been stretched or squashed.** That gives you a force you can *predict from a measurement* instead of solving for it.

**Refresher on two earlier ideas.**

- *Rate of change as slope (ch00.it03):* the slope of a graph is "rise ÷ run", which tells you how much the vertical quantity changes for each one-unit step of the horizontal quantity.
- *Weight and scale readings (ch02.it05):* a mass hanging motionless is pulled down by its weight $mg$, so whatever holds it up must pull up with exactly $mg$. A scale (or spring) reads the force it is *actually exerting*.

**The problem this unit solves.** Given a few measurements from a hanging spring, can you predict the force it will exert for a stretch you have never tried, including its *direction*, and when should you distrust the prediction?

**Three new ideas (budget of three):**

1. **Displacement from natural length**, written $x$.
2. **Restoring force** $F = -kx$.
3. **Stiffness** $k$, read as the slope of a force-versus-stretch graph.

> [!question] Entry Prediction  
> You hang a 0.20 kg mass from a spring and it stretches 0.04 m while hanging still. Now you hang a **0.40 kg** mass (twice as heavy) from the same spring. Predict the new stretch: 0.04 m, 0.08 m, or 0.16 m? Commit to a guess and a one-sentence reason before opening the answer.
>
> > [!check]- Answer & Why  
> > **0.08 m.** At rest, the spring's upward pull must equal the weight (that is the "scale reading" idea from ch02.it05). Doubling the mass doubles the weight, so the spring must pull twice as hard. If the spring pulls twice as hard when stretched twice as far, the stretch doubles. That "twice the force, twice the stretch" pattern is exactly what the rest of this unit puts into one equation. If your guess was 0.16 m, you were probably thinking "square law"; the data below will show why that is not what a spring does.

---

### Concrete-to-Abstract Model

#### Step 1: A concrete experiment

Hang a light spring from a hook. Measure its length with nothing attached: **0.300 m**. Then add masses one at a time, wait for everything to stop moving, and measure the length again.

At rest, the net force on the mass is zero ($a = 0$), so

$$
F_{\text{spring on mass}} = mg
$$

using $g \approx 9.8\ \text{m/s}^2$. That is how you turn "hang a mass" into "measure the spring's force."

| Hanging mass $m$ (kg) | Spring force $F = mg$ (N) | Spring length (m) | Stretch from natural length (m) |
| --- | --- | --- | --- |
| 0.000 | 0.00 | 0.300 | 0.000 |
| 0.100 | 0.98 | 0.349 | 0.049 |
| 0.200 | 1.96 | 0.398 | 0.098 |
| 0.300 | 2.94 | 0.447 | 0.147 |
| 0.400 | 3.92 | 0.496 | 0.196 |

Look at the last two columns. Every extra 0.100 kg adds about 0.049 m of stretch. Force and stretch rise together in a steady, equal-step way.

#### Step 2: Define $x$ carefully (this is the first new idea)

Notice that the table has *two* length-like columns. They are not the same thing.

- **Spring length** $L$: the spring's total end-to-end size. It is 0.300 m even when the spring is doing nothing.
- **Displacement from natural length** $x$: how far the free end has moved from where it sits when the spring is relaxed.

$$
x = L - L_0
$$

where $L_0$ is the **natural length**, meaning the length when nothing pulls or pushes on the spring. Here $L_0 = 0.300$ m.

Because $x$ is a *signed displacement* (as in your kinematics work), it carries a direction:

- Stretched beyond natural length: $x > 0$ (in the "stretching" direction).
- Squashed shorter than natural length: $x < 0$.
- At natural length: $x = 0$, **and the force is zero.**

#### Step 3: The force-stretch graph

Plot force (vertical) against stretch $x$ (horizontal). The points from the table fall on a straight line through the origin.

```mermaid
flowchart LR
    A["Measure natural length L0 (no load)"] --> B["Add mass m, wait until at rest"]
    B --> C["At rest: spring force = mg (net force zero)"]
    C --> D["Measure new length L, compute x = L - L0"]
    D --> E["Plot point (x, F)"]
    E --> F["Points on a line through the origin"]
    F --> G["Slope of the line = k (stiffness)"]
```

#### Step 4: Stiffness as a slope (second and third new ideas)

You learned that slope is "rise ÷ run." Here the rise is the force and the run is the stretch:

$$
k = \frac{\Delta F}{\Delta x}
$$

Using the first and last data points:

$$
k = \frac{3.92\ \text{N} - 0\ \text{N}}{0.196\ \text{m} - 0\ \text{m}} = 20\ \text{N/m}
$$

**Units check** (dimensional consistency): force is in N, stretch is in m, so $k$ is in **N/m**. Read it as "newtons of force per metre of stretch." A stiffer spring has a *steeper* line, so a larger $k$.

#### Step 5: Direction, and the signed equation

The spring pulls the mass **back toward natural length**. If you stretch it downward, the spring pulls the mass *upward*. If you squash it, it pushes *outward*. Either way, the force points opposite to the displacement $x$. That is why the equation has a minus sign:

$$
\boxed{F = -kx}
$$

This is **Hooke's law**, and a force like this is called a **restoring force** because it tries to restore the natural length.

- $F$ and $x$ are components along the spring's axis, with one positive direction chosen (as in your reference-frame work).
- The **minus sign carries the direction**; $k$ itself is always positive.
- Magnitude only: $|F| = k|x|$.

> **The invariant to remember:** The force is zero at $x = 0$, and it grows in proportion to $x$, always pointing back toward $x = 0$.

#### Boundary conditions (when the model applies)

Hooke's law is a *model*, not a law of nature that every spring obeys everywhere.

1. **Elastic range only.** Stretch a spring too far and it permanently deforms or the line on your graph bends away from straight. Past that point $F = -kx$ no longer predicts the force.
2. **Negligible spring mass.** We treat the spring as massless so its own weight does not stretch it or add to the load. For a heavy spring this fails.
3. **Linear model.** It describes springs where the graph is a straight line. A rubber band, for instance, is not like that.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example (every step explained)

**Problem.** Using the spring above ($L_0 = 0.300$ m, $k = 20$ N/m), a mass is attached and the spring hangs at rest with total length **0.450 m**. Find the mass.

**Step 1: Find $x$.** The spring's *length* is not $x$. Subtract natural length:

$$
x = L - L_0 = 0.450 - 0.300 = 0.150\ \text{m}
$$

*Why:* Hooke's law uses displacement from natural length, so using 0.450 directly would give a force for a spring stretched 0.450 m, which is wrong by a lot.

**Step 2: Find the spring force magnitude.**

$$
|F| = k|x| = (20\ \text{N/m})(0.150\ \text{m}) = 3.0\ \text{N}
$$

*Why:* The N/m and m cancel the metres, leaving newtons, which confirms the units are consistent.

**Step 3: Direction.** The spring is stretched downward, so it pulls the mass **upward** (toward natural length).

**Step 4: Apply $\Sigma F = ma$ with $a = 0$.** Choose up as positive. Forces on the mass: spring force up ($+3.0$ N) and weight down ($-mg$):

$$
+3.0 - mg = 0 \quad\Rightarrow\quad m = \frac{3.0}{9.8} \approx 0.31\ \text{kg}
$$

*Why:* "Hangs at rest" means net force is zero. The spring is one of the two forces from your force inventory, alongside weight.

**Sanity check:** From the table, 0.300 kg gave a stretch of 0.147 m, and here the stretch is 0.150 m, so a mass just over 0.300 kg fits. ✔

#### Faded example (you finish it)

**Problem.** The same spring is now *compressed*: it is pushed so its length is **0.250 m**. (a) What is $x$, including its sign? (b) What are the size and direction of the force the spring exerts on whatever is squashing it? Take the stretching direction as positive.

> [!question] Your turn  
> Find $x$ first, then use $F = -kx$. Decide the direction of the force *before* you check the number.
>
> > [!check]- Answer & Why  
> > (a) $x = L - L_0 = 0.250 - 0.300 = -0.050$ m. The negative sign says "shorter than natural length," a displacement in the compressing direction.
> >
> > (b) $F = -kx = -(20)(-0.050) = +1.0$ N. The result is **positive**, meaning it points in the *stretching* direction, so the spring pushes outward against whatever is squashing it. Size: **1.0 N**.
> >
> > *Why this works:* the two minus signs (one in the law, one in $x$) multiply to a plus. That matches the physical picture: a squashed spring pushes back toward its natural length, so its force points opposite to the displacement. If you got $+1.0$ N but described it as "pulling inward," recheck: a positive force here means outward.

#### Misconception repair

**Misconception 1: "$x$ is the spring's total length."**

*Refutation.* At natural length the length is 0.300 m, yet the force is **zero**. If $x$ were the total length, then $F = -kx$ would give $-(20)(0.300) = -6$ N for a spring that is doing nothing. That is absurd, so $x$ must be the *change from natural length*, which is 0 in that situation. Always subtract $L_0$ first.

**Misconception 2: "A spring pulls equally hard at any stretch."**

*Refutation.* Look at the table: 0.049 m of stretch gave 0.98 N, while 0.196 m gave 3.92 N. The force is *four times as large* for four times the stretch. The sloped line on the force-stretch graph is the evidence: a spring that pulled equally hard at every stretch would give a flat horizontal line, not a rising one.

> [!question] Quick test of Misconception 1  
> A spring has natural length 0.50 m and $k = 40$ N/m. It is stretched until its total length is 0.60 m. A student writes $F = 40 \times 0.60 = 24$ N. What is the correct force magnitude, and what exactly did the student do wrong?
>
> > [!check]- Answer & Why  
> > Correct: $x = 0.60 - 0.50 = 0.10$ m, so $|F| = 40 \times 0.10 = 4.0$ N. The student used the total length (0.60 m) as if it were the stretch, which overstates the force sixfold. The fix is always the same first step: subtract the natural length.

---

### Exit Check (Production & Transfer)

> [!question] Question 1: Explain, in your own words  
> In two or three sentences, explain (a) why a hanging mass that is at rest tells you the spring's force, and (b) why the equation has a minus sign. Do not use the words "formula" or "memorize."
>
> > [!check]- Answer & Why  
> > (a) At rest the mass is not accelerating, so by $\Sigma F = ma$ the net force is zero: the spring's pull up exactly cancels the weight $mg$ pulling down. So measuring the weight tells you the spring force. (b) The spring always pushes or pulls *back toward its natural length*, so its force points opposite to the displacement $x$. The minus sign records that opposition.
> >
> > *Why this matters:* the first part is what lets you build the force-stretch graph from simple hanging masses. The second part is what lets you get the *direction* right, which a magnitude-only formula cannot do.

> [!question] Question 2: Read $k$ from new data (novel application)  
> A different spring has natural length 0.200 m. Hanging a 0.50 kg mass at rest makes its length 0.320 m. (a) Find $k$. (b) Predict the length when a **0.75 kg** mass hangs at rest on it. (c) State one condition under which your answer to (b) could be wrong.
>
> > [!check]- Answer & Why  
> > (a) Force: $F = mg = 0.50 \times 9.8 = 4.9$ N. Stretch: $x = 0.320 - 0.200 = 0.120$ m. So $k = F/x = 4.9/0.120 \approx 41$ N/m.
> >
> > (b) Force: $0.75 \times 9.8 = 7.35$ N. Stretch: $x = 7.35/41 \approx 0.18$ m. Length: $0.200 + 0.18 \approx$ **0.38 m**. (Shortcut check: 0.75 kg is 1.5 times 0.50 kg, so the stretch is 1.5 times 0.120 m $= 0.18$ m. ✔)
> >
> > (c) The prediction fails if the extra load pushes the spring beyond its elastic range, where the graph stops being a straight line, or if the spring's own mass is not actually negligible.
> >
> > *Why:* you reused the same two moves as the worked example: convert the hanging mass into a force, then subtract $L_0$ to get $x$.

> [!question] Question 3: Compression and direction (transfer)  
> A spring ($k = 100$ N/m, natural length 0.40 m) lies horizontally on a table, and a block pushes it so its length is 0.34 m. Take the **rightward direction as positive**, with the spring's free end on the right side of the spring. (a) What is $x$? (b) What are the size and direction of the force the spring exerts on the block?
>
> > [!check]- Answer & Why  
> > (a) $x = 0.34 - 0.40 = -0.06$ m. The free end has moved 0.06 m in the *negative* (leftward) direction from its natural position.
> >
> > (b) $F = -kx = -(100)(-0.06) = +6$ N. Positive means rightward, so the spring pushes the block **right**, back toward natural length, with magnitude **6 N**.
> >
> > *Why:* the block squashed the spring leftward, and the spring pushes back the opposite way. Direction comes out of the signs, with no need to guess.

---

### Retention Anchors

**Core primitives**

- **Natural length** $L_0$: the length with no load. **Displacement** $x = L - L_0$ (signed).
- **Hooke's law:** $F = -kx$. The magnitude is $k|x|$; the minus sign says "opposite to displacement."
- **Stiffness** $k$: the slope of the force-stretch graph, in N/m. Steeper line means stiffer spring.

**Causal edges (what leads to what)**

- Mass hangs at rest → net force zero → spring force equals $mg$.
- Larger $x$ → proportionally larger restoring force.
- Force always points toward $x = 0$ → so it opposes the displacement.

**Boundary conditions**

- Valid only while the spring stays in its **elastic range** (graph is straight).
- Assumes a **spring of negligible mass**.
- A spring at natural length has **zero force** even though its length is not zero.

**Spiral links**

- *ch00.it03:* $k$ is a slope, so reading $k$ uses the same "rise over run" skill.
- *ch02.it05:* a hanging mass at rest reads the spring force just like a scale reads weight.

**One-line summary:** Subtract the natural length to get $x$, multiply by $k$, and point the force back toward natural length.

## Drag and Terminal Velocity

## Drag and Terminal Velocity

### Advance Organizer

**Where this fits.** This chapter builds force models one at a time: slopes, friction, ropes, curves, springs, and now **drag**. Every force so far was either constant (weight $mg$) or set by position (spring $-kx$). Drag is new because it depends on **how fast you are already moving**.

**The problem it solves.** In free fall (ch01.it04) we ignored air and got a constant acceleration $g$. That model predicts a skydiver speeds up forever, and real skydivers don't. We need a force model that explains why.

**Quick refreshers (the three prerequisites):**

- *ch00.it07:* a time-step loop repeats "new = old + rate × Δt" in small slices of time.
- *ch02.it02:* the net force on an object sets its acceleration through $\Sigma F = ma$.
- *ch02.it05:* weight is $mg$, and each force is drawn as an arrow from a named agent.

**Three new ideas (all of them):**

1. **Drag**: the force a fluid (air or water) exerts on something moving through it, always opposite to the motion. Its size grows with speed.
2. **Terminal velocity**: the steady speed at which the forces exactly cancel.
3. **Stepping a changing acceleration**: running the time-step loop when the acceleration is recomputed every step.

---

> [!question] Entry Prediction  
> A skydiver steps out of a helicopter hovering high up, with the air really there. Predict the shape of the velocity–time (v–t) graph, and the acceleration after about 30 s of falling. Commit before reading on.
>
> - (A) A straight line rising forever (constant acceleration $g$).
> - (B) A curve that bends over and flattens to a constant speed.
> - (C) A curve that gets steeper and steeper.
> - (D) Rises, then falls back to zero speed.

> [!check]- Answer & Why  
> **(B).** At the start the skydiver moves slowly, so air pushes back weakly and the motion looks like free fall. As speed grows, the push from the air grows too, until it cancels the weight. From then on the net force is zero, so the acceleration is zero and the speed is constant. (A) is the no-air model. (C) would need the air to *help* the fall. (D) would need the net force to point upward the whole time, but the air's push only grows until it *equals* the weight, never beyond it, unless the speed is somehow pushed past that point.

---

### Intuition to Formalism (Concreteness Fading)

#### Stage 1: Concrete

Hold your hand flat out of a moving car's window. At 10 km/h you barely feel anything. At 100 km/h the air shoves your hand backward hard. **Same hand, same air, more speed, much more force.**

Why: your hand has to shove air out of the way. A faster hand meets *more* air each second, and shoves each bit of it *harder*. By Newton's third law (the interaction pair from ch02), if your hand pushes air forward, the air pushes your hand backward.

#### Stage 2: Representational

Take a skydiver of mass $m = 80$ kg. Use **down as positive** (one sign convention from start to finish). Only two forces act:

- **Weight** $mg = 80 \times 9.8 = 784$ N, down, agent: Earth.
- **Drag**, up, agent: the air. (There is no normal force, because air is not a surface pushing back at rest. Drag exists only while moving.)

Suppose the drag at various speeds is $0.25\,v^2$ (the model is explained in Stage 3). The net force down is weight minus drag:

| Speed $v$ (m/s) | Drag (N, up) | Weight (N, down) | Net force down (N) | Acceleration (m/s²) |
| --- | --- | --- | --- | --- |
| 0 | 0 | 784 | 784 | +9.8 |
| 28 | 196 | 784 | 588 | +7.35 |
| 56 | 784 | 784 | **0** | **0** |
| 70 | 1225 | 784 | −441 | −5.5 (upward) |

Two things to read off the table. First, the acceleration shrinks as speed grows. Second, the last row shows that a skydiver *faster than 56 m/s* has a net force *upward*, so they slow down toward 56. The speed 56 m/s attracts the motion from both sides.

The loop of cause and effect:

```mermaid
flowchart LR
  A["Speed v grows"] --> B["Drag grows (up)"]
  B --> C["Net force down shrinks: mg minus drag"]
  C --> D["Acceleration shrinks"]
  D --> E["Speed grows more slowly"]
  E --> A
```

This loop is a **balancing loop**. It settles where drag equals weight.

#### Stage 3: Abstract rule

**The drag model** (a model, not a law of nature; its limits come later):

$$
F_d = c\,v^2
$$

Here $c$ is a **drag constant** that bundles together the air's density, the skydiver's frontal area, and body shape. Dimensional check: $c$ has units kg/m, so $c v^2$ has units $\frac{\text{kg}}{\text{m}} \cdot \frac{\text{m}^2}{\text{s}^2} = \text{kg·m/s}^2 = \text{N}$ ✓.

Second law, down positive:

$$
mg - c v^2 = ma \quad\Longrightarrow\quad a = g - \frac{c}{m}v^2
$$

**Terminal velocity** (*terminal* = final, the speed the motion settles at): set $a = 0$:

$$
mg = c\,v_t^2 \quad\Longrightarrow\quad v_t = \sqrt{\frac{mg}{c}}
$$

With $m = 80$, $c = 0.25$: $v_t = \sqrt{784/0.25} = \sqrt{3136} = 56$ m/s ✓ (matches the table).

**Scaling (square-law reasoning):** $v_t \propto \sqrt{m}$, so quadrupling the mass doubles $v_t$. And $v_t \propto 1/\sqrt{c}$, so quadrupling $c$ (a much bigger area) halves $v_t$.

---

### Worked Example: Stepping a Changing Acceleration

**Goal:** find the skydiver's speed at 1 s, 2 s, ..., 5 s, using $\Delta t = 1$ s.

**Why a loop is needed.** The relation $v = v_0 + at$ (ch01.it03) only works if $a$ is *constant*. Here $a$ depends on $v$, and $v$ changes. So we freeze the acceleration for one short step, update the speed, then recompute the acceleration.

**Rules of the loop (each from earlier units):**

1. Compute $a$ from the current $v$ using $\Sigma F = ma$, which gives $a = 9.8 - 0.003125\,v^2$ (since $c/m = 0.25/80 = 0.003125$ per metre).
2. Update: $v_{\text{new}} = v_{\text{old}} + a\,\Delta t$.
3. Advance the clock and repeat.

```python
m, c, g, dt = 80, 0.25, 9.8, 1.0
t, v = 0.0, 0.0
while t < 5:
    a = g - (c/m) * v**2   # ΣF = ma, recomputed each step
    v = v + a * dt         # new = old + rate × Δt
    t = t + dt
    print(t, round(v, 2))
```

**The same trace by hand:**

| $t$ (s) | $v$ (m/s) | $0.003125\,v^2$ | $a = 9.8 - (\text{previous col})$ | $v_{\text{new}} = v + a\cdot 1$ |
| --- | --- | --- | --- | --- |
| 0 | 0 | 0 | 9.80 | 9.80 |
| 1 | 9.80 | 0.30 | 9.50 | 19.30 |
| 2 | 19.30 | 1.16 | 8.64 | 27.94 |
| 3 | 27.94 | 2.44 | 7.36 | 35.30 |
| 4 | 35.30 | 3.89 | 5.91 | 41.21 |

So at $t = 5$ s the speed is about 41 m/s, and the acceleration in each row is smaller than in the one above it.

**Accuracy note.** The loop uses the acceleration from the *start* of each second, which is slightly too large because $a$ falls during the second. So 41.2 m/s is a small overestimate; a finer calculation of this model gives about 39 m/s at 5 s. Smaller $\Delta t$ closes the gap.

---

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 540 310" role="img" aria-labelledby="vt-title" style="max-width:100%;height:auto;color:inherit">  
 <title id="vt-title">(svg_diagram) Schematic v–t graph: free fall (dashed straight line) versus fall with quadratic drag (curve flattening at terminal speed 56 m/s)</title>  
 <line x1="60" y1="250" x2="490" y2="250" stroke="currentColor" stroke-width="1.5" />  
 <line x1="60" y1="250" x2="60" y2="30" stroke="currentColor" stroke-width="1.5" />  
 <g font-family="sans-serif" font-size="12" fill="currentColor">  
 <text x="56" y="268">0</text>  
 <text x="161" y="268">4</text>  
 <text x="266" y="268">8</text>  
 <text x="368" y="268">12</text>  
 <text x="473" y="268">16</text>  
 <text x="250" y="290">time t (s)</text>  
 <text x="30" y="254" text-anchor="end">0</text>  
 <text x="30" y="194" text-anchor="end">20</text>  
 <text x="30" y="134" text-anchor="end">40</text>  
 <text x="30" y="74" text-anchor="end">60</text>  
 <text x="8" y="22">speed v (m/s, downward)</text>  
 <text x="300" y="75">terminal speed 56 m/s: a = 0</text>  
 <text x="200" y="58">no-air model: v = 9.8t</text>  
 <text x="330" y="125">with drag: slope shrinks toward 0</text>  
 </g>  
 <line x1="60" y1="82" x2="490" y2="82" stroke="currentColor" stroke-width="1" stroke-dasharray="2 4" />  
 <line x1="60" y1="250" x2="247" y2="40" stroke="currentColor" stroke-width="1.5" stroke-dasharray="8 5" />  
 <polyline fill="none" stroke="currentColor" stroke-width="2.5" points="60,250 86,221 112,194 139,169 165,149 191,132 217,119 270,101 322,92 375,87 427,84 480,83" />  
</svg>

*Reading the graph: the **slope** at each point is the acceleration (Established Concepts: acceleration as slope of v–t). The curve starts with slope 9.8, the same as free fall, then flattens. A flat curve means zero slope, which means zero acceleration, which means zero net force.*

---

### Faded Example 1: Opening the Parachute

The skydiver is at $v = 56$ m/s (terminal for the spread-eagle body). The canopy opens, and for an instant the drag constant becomes $c = 1.0$ kg/m. The first step is done for you.

**Step 1 (done):** Down is positive, so $v = +56$ m/s. Weight is $+784$ N. Drag opposes the *motion*, so it points up and is **negative** in this convention.

> [!question] Step 2: Drag size  
> Compute $F_d = c v^2$ at that instant.

> [!check]- Answer & Why  
> $F_d = 1.0 \times 56^2 = 3136$ N, directed upward. The speed has not had time to change, but $c$ jumped by a factor of 4, so drag jumped from 784 N to 3136 N. Drag depends on the *current speed and the shape*, and the shape changed instantly.

> [!question] Step 3: Net force and acceleration  
> Find $\Sigma F$ (down positive) and $a$, including its sign.

> [!check]- Answer & Why  
> $\Sigma F = 784 - 3136 = -2352$ N. Then $a = -2352/80 = -29.4$ m/s². The **negative** sign means the acceleration points *up* (about 3 g). The weight did not change; the upward force simply became much larger than the downward one.

> [!question] Step 4: Where does the speed settle?  
> If $c$ stayed at 1.0, what would the new terminal speed be, and will the skydiver speed up or slow down toward it?

> [!check]- Answer & Why  
> $v_t = \sqrt{784/1.0} = 28$ m/s. The current 56 m/s is above 28, so the net force is upward and the skydiver *slows down* toward 28 m/s, exactly like the "70 m/s" row of the earlier table.

### Faded Example 2: Almost Unassisted

> [!question] Acceleration part-way down  
> For the original skydiver ($m = 80$, $c = 0.25$), what is the acceleration at the instant $v = 40$ m/s? Is it larger or smaller than at $v = 28$ m/s (7.35 m/s²)?

> [!check]- Answer & Why  
> $a = 9.8 - 0.003125 \times 40^2 = 9.8 - 5.0 = 4.8$ m/s². It is smaller than at 28 m/s, as expected: higher speed means more drag, a smaller net force, and a smaller acceleration. Check against the limit: at $v = 56$ the same formula gives $9.8 - 9.8 = 0$ ✓.

---

### First-Principles Mechanism & Misconceptions

**Causal chain (no step skipped):**

1. The skydiver pushes air out of the way. The faster the motion, the more air is displaced per second and the harder each bit is shoved, so the air's push back (drag) grows with speed.
2. Drag points opposite to the velocity vector. With down positive and $v>0$, it is a negative term in $\Sigma F$.
3. Weight stays at $mg$. So the net force $mg - cv^2$ falls as $v$ rises.
4. $\Sigma F = ma$ turns a shrinking net force into a shrinking acceleration.
5. When drag equals weight, $\Sigma F = 0$, so $a = 0$ and the velocity stops changing (Newton's first law: the *velocity* is constant, and the speed is constant here).

**Boundary conditions (when this model works and when it breaks):**

- **Constant-acceleration relations break.** $v = v_0 + at$ and its relatives need constant $a$. With drag, $a$ changes at every instant, so we step the loop instead.
- **The drag law itself changes.** $F_d = cv^2$ is a good model for a fast skydiver in air. For a small bead creeping through thick syrup, drag is closer to proportional to $v$ (the next section). Different fluid, different speed, different law.
- **Moving upward flips drag's direction.** Drag always opposes velocity, so for a ball on its way *up* (negative in the down-positive convention) drag points *down*. In one dimension: $F_d = -c\,v\,|v|$ with $v$ signed.
- **In the model, the speed approaches $v_t$ but never reaches it exactly**; in a real fall it gets close enough that the difference is not measurable.

#### Misconception 1: "At terminal velocity no forces act on the skydiver."

**Predict.** A learner says: "The skydiver moves at steady speed, so nothing is pushing or pulling." Check the free-body diagram at $v_t = 56$ m/s.

**Refute.** Two forces act on the skydiver: weight 784 N down (Earth) and drag 784 N up (air). They are big, not absent. They are **equal and opposite on the same object**, so they sum to zero. (That also shows these two are *not* a third-law pair: they act on the same body and have different agents, Earth and air. The air's third-law partner is the skydiver pushing air downward.) A scale-reading analogy from ch02.it05: a book on a table has two big forces and zero net force too.

**Repair.** "Constant velocity" means **net force zero**, not **no forces**. Always list forces first, then add them.

> [!question] Misconception check  
> Cut the drag in half at $v = 56$ m/s (the skydiver turns edge-on). What happens to the net force, and in which direction does the speed change?

> [!check]- Answer & Why  
> Drag becomes 392 N up versus 784 N down, so the net force is 392 N *down* and $a = +4.9$ m/s². The speed *increases*. The forces were never absent; they were *balanced*, and halving one of them unbalances them.

#### Misconception 2: "Opening a parachute throws the skydiver upward."

**Predict.** Footage shows a skydiver appearing to jerk upward at opening. Use the Faded Example 1 result: $a = -29.4$ m/s² at the instant of opening.

**Refute.** Acceleration and velocity are different quantities (Established: acceleration as rate of change of velocity). An *upward acceleration* of 29.4 m/s² while moving *downward* at 56 m/s means the downward speed is **shrinking**. Over the next 0.1 s: $\Delta v = a\Delta t = -29.4 \times 0.1 = -2.9$ m/s, so $v \approx 53.1$ m/s, **still downward**. For the velocity to point upward, it would have to cross zero, and drag shuts off before that (as $v$ falls the drag falls too, and the net force goes to zero at the new terminal speed, which is still downward).

**Repair.** The apparent upward jerk is a camera and body effect: the skydiver's speed relative to the camera, and the harness pulling them back, give the visual. Physically, the canopy decelerates the fall. *Always give velocity and acceleration separate arrows.*

> [!question] Misconception check  
> After the canopy opens fully ($c = 20$ kg/m), what are the signs (down positive) of $v$ and $a$ right at the moment of opening (still $v = 56$), and what is the final steady speed?

> [!check]- Answer & Why  
> At opening, $v = +56$ (down) and $a$ is strongly negative (up), because $F_d = 20 \times 3136 \approx 62{,}700$ N far exceeds 784 N. (Real canopies inflate over a second or two, which keeps this deceleration survivable; this is why the $c = 1.0$ stage above is the more realistic first moment.) The final steady speed is $\sqrt{784/20} \approx 6.3$ m/s, still downward, with $a = 0$.

---

### Contrasting Cases

The same idea, "terminal speed is where speed-dependent drag cancels the push", applied to varied cases, plus one non-example.

| Case | Resisting force | Balance condition | Terminal speed | Lesson |
| --- | --- | --- | --- | --- |
| **A.** Skydiver, 80 kg, $c = 0.25$ kg/m | $cv^2$ (fast, air) | $mg = cv_t^2$ | $\sqrt{mg/c} = 56$ m/s | Square law: doubling speed quadruples drag |
| **B.** Same shape, 4× the mass (320 kg, $c$ unchanged) | $cv^2$ | $mg = cv_t^2$ | $\sqrt{4}\times 56 = 112$ m/s | Heavier falls faster in air: $v_t \propto \sqrt{m}$ |
| **C.** Small bead, $m = 0.002$ kg, in syrup, drag $= b\,v$ with $b = 0.5$ kg/s | $bv$ (slow, thick fluid) | $mg = b v_t$ | $mg/b = 0.0392$ m/s | Different drag law, same method; $v_t$ is *proportional* to $m$ here |
| **Non-example.** Block pulled along a rough floor by a constant force $F$ | Kinetic friction $\mu_k N$ (constant) | needs $F = \mu_k N$ | none if $F > \mu_k N$ | Friction does **not** grow with speed, so nothing rebalances the force. The block accelerates at the constant rate $(F-\mu_kN)/m$ |
| **Non-example.** Rock dropped on the airless Moon | none | none | none | No fluid, no drag, no terminal speed: the free-fall model of ch01.it04 is exact |

**What stays the same across A, B, C:** a speed-dependent opposing force plus a steady push, a net force that falls to zero, and the same procedure (list forces, set $\Sigma F = 0$, solve for $v_t$).

**What the non-examples show:** a terminal speed needs a resisting force that **grows with speed**. A constant force or no force never "catches up".

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Starting from "the skydiver speeds up", explain in a chain of at least four causal steps why the acceleration drops to zero. Name each force, its direction, and its agent. Then state what the net force is at terminal velocity.

> [!check]- Answer & Why  
> Chain: speed rises → drag (up, agent: air) rises as $cv^2$ → weight (down, agent: Earth) is constant, so $mg - cv^2$ shrinks → $a = (mg - cv^2)/m$ shrinks → speed rises more slowly. It stops changing when drag $=$ weight. At terminal velocity both forces are still present and the **net force is zero**. The balance is stable: above $v_t$ the net force points up and slows the skydiver, below it the net force points down and speeds them up.

> [!question] 2. Discrimination  
> Which of these has a terminal speed? (a) A bead sinking through syrup. (b) A sled pulled over snow by a constant rope force, with kinetic friction $\mu_k N$. (c) A rock dropped on the Moon. (d) A raindrop falling through air.

> [!check]- Answer & Why  
> (a) Yes, drag grows with speed. (d) Yes, same reason, in air. (b) No, because friction is constant (independent of speed), so a constant rope force larger than friction gives a constant acceleration. (c) No, because without a fluid there is no drag. A terminal speed needs a **resisting force that increases with speed**.

> [!question] 3. Novel transfer  
> The same 80 kg skydiver now dives head-down, so $c = 0.0625$ kg/m. Find (i) the terminal speed and (ii) the acceleration at the instant $v = 56$ m/s. Check your answer's units.

> [!check]- Answer & Why  
> (i) $v_t = \sqrt{784/0.0625} = \sqrt{12{,}544} = 112$ m/s. A fourfold drop in $c$ doubles $v_t$. (ii) $a = 9.8 - \frac{0.0625}{80}\times 56^2 = 9.8 - 2.45 = 7.35$ m/s², still large and downward, because at 56 m/s drag is only 196 N against 784 N weight. Units: $c v^2$ gives kg/m × m²/s² = N ✓.

> [!question] 4. Spiral link (ch00.it07, ch01.it03, ch01.it04)  
> (a) With no air, how fast is a dropped object moving at $t = 5$ s, and how does it compare to the 41.2 m/s from our loop? (b) Which single line of the Python loop encodes the new physics, and why can't $v = v_0 + at$ replace the loop here?

> [!check]- Answer & Why  
> (a) Free fall: $v = gt = 9.8\times 5 = 49$ m/s, which is well above 41.2 m/s (and above the finer ~39 m/s for the drag model). By 5 s the drag has already visibly cut the speed. (b) The line `a = g - (c/m) * v**2`. In free fall that line would simply be `a = g`, constant, so $v = v_0 + at$ is exact. With drag, $a$ depends on $v$, which changes every step, so the constant-$a$ formula no longer applies. The update rule `v = v + a * dt` is unchanged; only the *recomputation of $a$ inside the loop* is new.

---

### Retention Anchors

**Lean primitives**

- Drag = force from a fluid, opposite to velocity, growing with speed; model: $F_d = cv^2$ (units of $c$: kg/m).
- Terminal velocity: $\Sigma F = 0$ with $mg = cv_t^2$, so $v_t = \sqrt{mg/c}$.
- Stepping a changing acceleration: compute $a$ from current $v$, then $v_{\text{new}} = v + a\Delta t$, then repeat.

**Causal edges**

- Higher $v$ → larger drag → smaller net force → smaller $a$ (a balancing loop).
- Above $v_t$: net force up, slows down. Below $v_t$: net force down, speeds up.
- $v_t \propto \sqrt{m}$ and $v_t \propto 1/\sqrt{c}$ for the $cv^2$ law.

**Boundaries**

- Constant-acceleration relations fail when $a$ depends on $v$; use the loop.
- The drag law changes with speed and fluid ($v^2$ for fast motion in air, $\propto v$ for slow motion in thick fluids).
- No speed-dependent resisting force means no terminal speed (constant friction, vacuum).

**Refuted misconceptions**

- ✗ "No forces act at terminal velocity." ✓ Weight and drag both act and cancel: net force zero.
- ✗ "Opening a parachute throws you upward." ✓ Acceleration is upward while velocity stays downward; the speed shrinks.

## Chapter 3 Synthesis: Force Models: Slopes, Friction, Ropes, Curves, Springs and Drag

Every unit in this chapter uses the same method: isolate a body, name each force and its agent, choose axes that suit the motion, then apply $\Sigma F = ma$. What changes is the rule for each force and what you know about $a$.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Isolate each body<br/>and name every force"] --> B["Choose axes to suit the motion:<br/>along surface, along rope, or toward centre"]
    B --> P["Perpendicular or radial equation"]
    P --> N["Normal force N"]
    N --> F{"Surfaces sliding?"}
    F -->|"No"| FS["Static friction: solved from ΣF = ma,<br/>capped at μs N"]
    F -->|"Yes"| FK["Kinetic friction: μk N"]
    FS -->|"Required value exceeds cap"| FK
    R["Ideal rope:<br/>one T, shared size of a"] --> S["ΣF = ma<br/>along the direction of motion"]
    FS --> S
    FK --> S
    X["Spring: kx,<br/>set by position"] --> S
    D["Drag: c v²,<br/>set by speed"] --> S
    X -.->|"radial force in a circle"| P
    S --> Q{"What is known about a?"}
    Q -->|"a = 0"| E["Rest or constant velocity:<br/>forces balance, including terminal velocity"]
    Q -->|"Circle: inward part = v²/r"| C["Real inward forces supply m v²/r"]
    Q -->|"a constant"| K["Constant-acceleration relations apply"]
    Q -->|"a changes with x or v"| L["Solve instant by instant"]
    L -->|"new x or v changes the force"| S
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when | Use B when | Failure if swapped |
| --- | --- | --- | --- |
| **A:** static friction. **B:** kinetic friction | The surfaces are not sliding. Solve for $f_s$, then check $f_s \le \mu_s N$. | The surfaces are sliding. Set $f_k = \mu_k N$. | Writing $f_s = \mu_s N$ for a resting box can invent a force large enough to push it backward. |
| **A:** slope axes. **B:** radial axes | The motion or possible motion is along the slope. | The body moves in a circle, so one axis points at the centre. | On a frictionless banked curve $N = mg/\cos\theta$, not $mg\cos\theta$. |
| **A:** $T = mg$. **B:** $T$ from $\Sigma F = ma$ | The hanging body has $a = 0$ and only $T$ and weight act on it. | The hanging body accelerates. | You lose the net force that makes it accelerate. |
| **A:** kinetic friction. **B:** drag | Solid surfaces slide. In this model the force does not depend on speed. | A body moves through a fluid. The force grows with speed. | You predict a terminal speed from constant friction, or constant $a$ with drag. |
| **A:** constant force. **B:** spring force | The force keeps the same size as the body moves. | The force depends on stretch or compression. | Using the starting $a$ in $v^2 = u^2 + 2as$ overestimates the speed gained as a spring relaxes. |
| **A:** $a = 0$. **B:** $v = 0$ | Velocity is not changing, so $\Sigma F = 0$. | The body is momentarily stopped. $\Sigma F$ may be nonzero. | You claim a ball has no net force at the top of its flight. |
| **A:** real inward force. **B:** $mv^2/r$ | Drawing the free-body diagram. | Writing the right side of the radial equation. | Drawing $mv^2/r$ as an arrow counts a force that has no agent. |

### Interleaved Practice Set

Use $g = 9.8\ \text{m/s}^2$. Ropes and springs are light, and pulleys are ideal (massless and frictionless). Before calculating, say which force rules apply.

> [!question] Problem 1: Which way does friction point?  
> A $4.0\ \text{kg}$ block sits on a $30^\circ$ incline with $\mu_s = 0.40$ and $\mu_k = 0.30$. A rope runs from it up the slope, over a pulley at the top, to a hanging mass $m_2$. The system is released from rest.
>
> (a) For $m_2 = 3.0\ \text{kg}$, find the friction force and the tension.  
> (b) For $m_2 = 4.0\ \text{kg}$, find the acceleration and the tension.

> [!check]- Answer & Why  
> The perpendicular equation gives $N = (4.0)(9.8)\cos30^\circ = 33.9\ \text{N}$. The static cap is $\mu_s N = 13.6\ \text{N}$. The block's downhill weight component is $19.6\ \text{N}$.
>
> **(a)** The hanger pulls with $29.4\ \text{N}$ if at rest. To stay still, friction must supply $29.4 - 19.6 = 9.8\ \text{N}$ **down** the slope. This is under the cap, so nothing moves: $f_s = 9.8\ \text{N}$ and $T = 29.4\ \text{N}$.
>
> **(b)** Holding still would need $39.2 - 19.6 = 19.6\ \text{N}$, which exceeds the cap. The block slides up the slope, so $f_k = (0.30)(33.9) = 10.2\ \text{N}$ points down the slope.
>
> - Hanger: $39.2 - T = 4.0a$
> - Block: $T - 19.6 - 10.2 = 4.0a$
>
> Adding gives $a = 1.18\ \text{m/s}^2$, and then $T = 34.5\ \text{N}$.
>
> **Why:** friction opposes attempted or actual sliding. Here that sliding is uphill, so friction points downhill.

> [!question] Problem 2: The stretched spring on a rough floor  
> A $2.0\ \text{kg}$ block on a level floor ($\mu_s = 0.50$, $\mu_k = 0.40$) is attached to a horizontal spring with $k = 200\ \text{N/m}$. It is pulled out and released from rest.
>
> (a) What happens if the stretch is $3.0\ \text{cm}$?  
> (b) What is the initial acceleration if the stretch is $8.0\ \text{cm}$?  
> (c) In case (b), why can't you use that acceleration for the whole trip?

> [!check]- Answer & Why  
> $N = 19.6\ \text{N}$, so the static cap is $9.8\ \text{N}$.
>
> **(a)** The spring pulls with $(200)(0.030) = 6.0\ \text{N}$. Static friction matches it with $6.0\ \text{N}$, and the block stays put.
>
> **(b)** The spring pulls with $16\ \text{N}$, which beats the cap. Then $f_k = 7.84\ \text{N}$ and $a = (16 - 7.84)/2.0 = 4.1\ \text{m/s}^2$ toward natural length.
>
> **(c)** The spring force shrinks as the stretch shrinks, while kinetic friction stays the same size. So $a$ changes throughout the motion.
>
> **Why:** a spring at rest need not be at natural length when friction is present.

> [!question] Problem 3: The tension when the parachute opens  
> An $18\ \text{kg}$ crate hangs by a cord below a $2.0\ \text{kg}$ parachute. The parachute's drag is $F_d = cv^2$ with $c = 8.0\ \text{kg/m}$. Neglect drag on the crate.
>
> (a) Find the terminal speed and the cord tension at that speed.  
> (b) At an instant when both are moving down at $10\ \text{m/s}$ with the parachute fully open, find the acceleration and tension.

> [!check]- Answer & Why  
> **(a)** For the whole system, $(20)(9.8) = 8.0v_t^2$, so $v_t = 4.9\ \text{m/s}$. For the crate alone, $a = 0$, so $T = (18)(9.8) = 176\ \text{N}$.
>
> **(b)** Drag is $(8.0)(10)^2 = 800\ \text{N}$ upward. For the system, $800 - 196 = 20a$, so $a = 30\ \text{m/s}^2$ **upward**. For the crate, $T - 176 = (18)(30.2)$, so $T = 720\ \text{N}$.
>
> **Why:** the velocity is downward while the acceleration is upward. The cord must both support the crate and slow it, so its tension is about four times the crate's weight.

> [!question] Problem 4: Braking on a crest  
> A $1000\ \text{kg}$ car crosses the top of a hill of radius $40\ \text{m}$ at $15\ \text{m/s}$. The driver locks the wheels, and $\mu_k = 0.80$. Find the braking deceleration at that instant and compare it with level ground.

> [!check]- Answer & Why  
> The centre of the circle is below the car, so take downward as positive: $mg - N = mv^2/r$.
>
> This gives $N = 1000(9.8 - 15^2/40) = 4175\ \text{N}$. Friction is $f_k = (0.80)(4175) = 3340\ \text{N}$, so the deceleration is $3.3\ \text{m/s}^2$.
>
> On level ground it would be $\mu_k g = 7.8\ \text{m/s}^2$.
>
> **Why:** the radial equation sets $N$, and $N$ sets the friction. The car has less than half its usual braking on the crest.

### Novel Transfer Challenge

> [!question] The self-braking descender  
> A device lowers a $5.0\ \text{kg}$ tool bag on a cord that unwinds from a spool. Inside, two small shoes of $0.50\ \text{kg}$ each spin with the spool. Each is pulled inward by a spring. As the speed rises, the shoes move outward until they rub on a fixed circular housing.
>
> - At contact, the shoes move in a circle of radius $0.10\ \text{m}$ at the same speed $v$ as the cord.
> - Each spring ($k = 620\ \text{N/m}$) is then stretched $5.0\ \text{cm}$.
> - The coefficient of kinetic friction between shoe and housing is $0.50$.
> - At steady speed, the cord tension equals the **total** friction on the two shoes. (This follows from the spool's radius matching the shoes' circle.)
>
> Neglect the shoes' weight, the spool's inertia and any other friction.
>
> (a) At what speed do the shoes first press on the housing?  
> (b) What steady speed does the bag reach?  
> (c) If the load is doubled, does the steady speed grow by a factor of $\sqrt{2}$, as it would for $cv^2$ drag?

> [!check]- Answer & Why  
> **Set up one shoe.** The spring pulls inward with $(620)(0.050) = 31\ \text{N}$. The housing can only push, and it pushes inward with $N$:
>
> $$
> 31 + N = \frac{(0.50)v^2}{0.10} \quad\Rightarrow\quad N = 5.0v^2 - 31
> $$
>
> **(a)** Contact begins where $N = 0$: $v = \sqrt{31/5.0} = 2.5\ \text{m/s}$. Below this speed there is no braking.
>
> **(b)** At steady speed $a = 0$, so $T = mg = 49\ \text{N}$. Total friction is $2\mu_k N = (1.0)N$, so $N = 49\ \text{N}$. Then $5.0v^2 - 31 = 49$, giving $v = 4.0\ \text{m/s}$.
>
> **(c)** No. A $10\ \text{kg}$ load needs $N = 98\ \text{N}$, so $v = \sqrt{129/5.0} = 5.1\ \text{m/s}$. That is a factor of $1.27$, not $1.41$, because the spring offsets the braking force.
>
> **Why it works:** a faster spool needs more inward force on each shoe. The spring's share is fixed at this radius, so the housing supplies the rest. That raises $N$, which raises friction and slows the bag. It is the same balancing loop as terminal velocity, built from a spring, circular motion, friction and a rope, with no fluid drag.


# Work and Energy Conservation

## Work: Force Along a Displacement

## Work: Force Along a Displacement

### Advance Organizer

You can already predict motion by drawing a free-body diagram, applying $\Sigma F = ma$ and stepping forward in time. That gets long when forces change along the way. This chapter builds a shortcut that follows **what each force does along the path**. The first piece is a number called **work**.

| You already have | This unit adds | Coming next |
| --- | --- | --- |
| Forces as arrows on a free-body diagram | How much of each arrow acts *along the movement* | What that does to an object's speed |

Three tools to reload:

- **Free-body diagram:** a sketch of one chosen object showing every force on it, each from a named agent.
- **Vector components:** an arrow can be replaced by an $x$ part and a $y$ part, each with a sign.
- **Signed area:** area under a rate graph gives an accumulated change, and area below the axis counts as negative.

Two terms are new. The **point of application** is the spot where a force touches or acts on the object. **Perpendicular** means at $90^\circ$, and **parallel** means along the same line.

> [!question] Entry Prediction  
> An upward force supports a 10 kg box in three situations. In each, is the work done by that force positive, negative or zero? Commit to all three.
>
> - **A.** Your hands hold the box still for 60 s.
> - **B.** Your hands carry it 5 m horizontally at constant velocity.
> - **C.** A lift floor carries it 3 m upward at constant velocity.

> [!check]- Answer & Why  
> **A: zero.** The box does not move.
>
> **B: zero.** The force points up and the movement is sideways, so no part of the force lies along the movement.
>
> **C: positive.** The force and the movement both point up.
>
> If A or B surprised you, you were probably judging by tiredness. The physics quantity depends on the force and the movement of the point where it acts.

---

### Intuition to Formalism (Concreteness Fading)

#### 1. Concrete: pulling a crate with a slanted rope

You pull a crate with 50 N along a rope angled $36.9^\circ$ above the floor, and the crate moves 4 m horizontally. For this angle, $\cos\theta = 0.8$ and $\sin\theta = 0.6$.

Split the pull into two parts:

- Along the floor: $50 \times 0.8 = 40$ N. This part points the way the crate goes.
- Straight up: $50 \times 0.6 = 30$ N. This part is perpendicular to the movement.

Only the along-the-movement part counts:

$$
W_{\text{pull}} = (40\ \text{N})(4\ \text{m}) = 160\ \text{J}
$$

The unit **joule** (J) is one newton-metre: $1\ \text{J} = 1\ \text{N·m} = 1\ \text{kg·m}^2/\text{s}^2$.

#### 2. Representational: read the sign from the arrows

Draw the force $\vec F$ and the displacement $\vec d$ with their tails together. Then look at the "shadow" the force casts on the line of the displacement. This shadow is called the **projection**.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 240" role="img" aria-label="Sign of work from arrow geometry (svg_diagram)">  
<title>Sign of work from arrow geometry (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="240" fill="`#ffffff`" />  
<text x="320" y="22" text-anchor="middle" font-size="15" fill="`#111111`">Sign of work from arrow geometry (svg_diagram)</text>  
<line x1="40" y1="170" x2="180" y2="170" stroke="`#111111`" stroke-width="3" />  
<polygon points="180,170 168,165 168,175" fill="`#111111`" />  
<line x1="40" y1="170" x2="120" y2="110" stroke="`#1d4ed8`" stroke-width="3" />  
<polygon points="120,110 113.4,121.2 107.4,113.2" fill="`#1d4ed8`" />  
<line x1="120" y1="110" x2="120" y2="184" stroke="`#555555`" stroke-dasharray="4 4" />  
<line x1="40" y1="184" x2="120" y2="184" stroke="`#b91c1c`" stroke-width="5" />  
<text x="110" y="214" text-anchor="middle" font-size="14" fill="`#111111`">θ &lt; 90°: W &gt; 0</text>  
<line x1="260" y1="170" x2="380" y2="170" stroke="`#111111`" stroke-width="3" />  
<polygon points="380,170 368,165 368,175" fill="`#111111`" />  
<line x1="260" y1="170" x2="260" y2="70" stroke="`#1d4ed8`" stroke-width="3" />  
<polygon points="260,70 255,82 265,82" fill="`#1d4ed8`" />  
<circle cx="260" cy="184" r="4" fill="`#b91c1c`" />  
<text x="315" y="214" text-anchor="middle" font-size="14" fill="`#111111`">θ = 90°: W = 0</text>  
<line x1="510" y1="170" x2="610" y2="170" stroke="`#111111`" stroke-width="3" />  
<polygon points="610,170 598,165 598,175" fill="`#111111`" />  
<line x1="430" y1="170" x2="510" y2="170" stroke="`#555555`" stroke-dasharray="4 4" />  
<line x1="510" y1="170" x2="430" y2="110" stroke="`#1d4ed8`" stroke-width="3" />  
<polygon points="430,110 442.6,113.2 436.6,121.2" fill="`#1d4ed8`" />  
<line x1="430" y1="110" x2="430" y2="184" stroke="`#555555`" stroke-dasharray="4 4" />  
<line x1="430" y1="184" x2="510" y2="184" stroke="`#b91c1c`" stroke-width="5" />  
<text x="515" y="214" text-anchor="middle" font-size="14" fill="`#111111`">θ &gt; 90°: W &lt; 0</text>  
<text x="320" y="234" text-anchor="middle" font-size="12" fill="`#111111`">black = displacement, blue = force, red = shadow of force</text>  
</svg>

#### 3. Abstract: the rule

For a **constant** force and a **straight-line** displacement:

$$
W = F\,d\cos\theta
$$

Here $F$ and $d$ are magnitudes (never negative) and $\theta$ is the angle between the two arrows. The sign comes entirely from $\cos\theta$. Work is a **scalar**: a single number, possibly negative, with no direction.

This "multiply one arrow by the other's shadow" operation is the **dot product**:

$$
W = \vec F \cdot \vec d = F\,d\cos\theta = F_x\,\Delta x + F_y\,\Delta y
$$

**Why the component form works:** the displacement is its $x$ leg plus its $y$ leg, placed tip to tail. Their shadows on the force's line add up to the shadow of the whole displacement. The $x$ leg contributes $F_x\Delta x$ and the $y$ leg contributes $F_y\Delta y$.

**Check with numbers.** Take $\vec F = (40, 30)$ N and $\vec d = (3, 4)$ m.

- Components: $W = (40)(3) + (30)(4) = 240$ J.
- Geometry: the magnitudes are 50 N and 5 m. The arrows sit at $36.9^\circ$ and $53.1^\circ$, so $\theta = 16.2^\circ$ and $\cos\theta \approx 0.96$. Then $W = 50 \times 5 \times 0.96 = 240$ J.

#### Worked Example: every force on the crate

The same 10 kg crate is pulled 4 m to the right. The kinetic friction coefficient is $\mu_k = 0.25$.

**Step 1: find the forces.** Work needs each force's size and direction, so start with the free-body diagram. Vertically there is no acceleration:

$$
N + 30 - (10)(9.8) = 0 \Rightarrow N = 68\ \text{N}
$$

Notice that $N$ is **not** $mg = 98$ N, because the rope carries part of the load. Friction is then $f_k = 0.25 \times 68 = 17$ N.

**Step 2: compare each arrow with the displacement.** Do this before multiplying, so you know the sign to expect.

| Force | Angle to displacement | Work |
| --- | --- | --- |
| Rope pull, 50 N | $36.9^\circ$ | $50 \times 4 \times 0.8 = +160$ J |
| Friction, 17 N | $180^\circ$ | $17 \times 4 \times (-1) = -68$ J |
| Normal, 68 N | $90^\circ$ | $0$ |
| Gravity, 98 N | $90^\circ$ | $0$ |

**Step 3: add them.** Work values are signed numbers, so they add directly: $+92$ J. As a check, the net force is $40 - 17 = 23$ N forward, and $23 \times 4 = 92$ J.

#### Faded Example: a block sliding down a ramp

A 5 kg block slides 2 m **down** a fixed $36.9^\circ$ ramp with $\mu_k = 0.5$.

> [!question] Fill in the steps  
> **Given:** $N = mg\cos\theta = 49 \times 0.8 = 39.2$ N.
>
> 1. Find the friction force and its work.
> 2. Find the angle between gravity and the displacement, then gravity's work.
> 3. Find the normal force's work and the total.

> [!check]- Answer & Why
>
> 1. $f_k = 0.5 \times 39.2 = 19.6$ N, pointing up the ramp, opposite the motion. $W_f = -19.6 \times 2 = -39.2$ J.
> 2. Gravity points straight down and the motion is $36.9^\circ$ below horizontal, so the angle between them is $53.1^\circ$, with cosine $0.6$. $W_g = 49 \times 2 \times 0.6 = +58.8$ J.
> 3. $W_N = 0$ because $N$ is perpendicular to the ramp surface. The total is $+19.6$ J.
>
> The angle in $W = Fd\cos\theta$ is between **the force and the displacement**. It is not automatically the ramp angle.

---

### When the Force Changes: Area Under the Graph

You push a crate along a line. You push with 40 N for 2 m, ease off steadily to zero over the next 2 m, then pull **back** with 10 N for the last 2 m while it is still moving forward.

No single value of $F$ describes this trip. Cut it into thin steps $\Delta x$. Within one step the force is nearly constant, so that step's work is about $F_x\,\Delta x$, which is the area of a thin strip. Adding the strips gives the area under the graph. This is the same move you used to get $\Delta x$ from a $v$–$t$ graph.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 280" role="img" aria-label="Work as signed area on a force-position graph (svg_diagram)">  
<title>Work as signed area on a force-position graph (svg_diagram)</title>  
<rect x="0" y="0" width="600" height="280" fill="`#ffffff`" />  
<text x="300" y="22" text-anchor="middle" font-size="15" fill="`#111111`">Work as signed area (svg_diagram)</text>  
<polygon points="60,200 60,60 220,60 380,200" fill="`#bfdbfe`" stroke="`#1d4ed8`" stroke-width="2" />  
<rect x="380" y="200" width="160" height="35" fill="`#fecaca`" stroke="`#b91c1c`" stroke-width="2" />  
<line x1="220" y1="60" x2="220" y2="200" stroke="`#1d4ed8`" stroke-dasharray="4 4" />  
<line x1="60" y1="200" x2="570" y2="200" stroke="`#111111`" stroke-width="2" />  
<line x1="60" y1="40" x2="60" y2="250" stroke="`#111111`" stroke-width="2" />  
<text x="20" y="42" font-size="13" fill="`#111111`">Fx (N)</text>  
<text x="52" y="65" text-anchor="end" font-size="13" fill="`#111111`">40</text>  
<text x="52" y="205" text-anchor="end" font-size="13" fill="`#111111`">0</text>  
<text x="52" y="240" text-anchor="end" font-size="13" fill="`#111111`">−10</text>  
<text x="220" y="216" text-anchor="middle" font-size="13" fill="`#111111`">2</text>  
<text x="380" y="192" text-anchor="middle" font-size="13" fill="`#111111`">4</text>  
<text x="540" y="192" text-anchor="middle" font-size="13" fill="`#111111`">6</text>  
<text x="575" y="218" text-anchor="middle" font-size="13" fill="`#111111`">x (m)</text>  
<text x="140" y="135" text-anchor="middle" font-size="15" fill="`#111111`">+80 J</text>  
<text x="265" y="170" text-anchor="middle" font-size="15" fill="`#111111`">+40 J</text>  
<text x="460" y="223" text-anchor="middle" font-size="15" fill="`#111111`">−20 J</text>  
</svg>

| Segment | Shape | Signed area | Why this sign |
| --- | --- | --- | --- |
| 0 to 2 m | Rectangle | $40 \times 2 = +80$ J | Push is along the motion |
| 2 to 4 m | Triangle | $\tfrac12 \times 2 \times 40 = +40$ J | Weaker, but still along the motion |
| 4 to 6 m | Rectangle | $-10 \times 2 = -20$ J | Force opposes the motion |

The total is $W = +100$ J. Multiplying the starting force by the whole distance, $40 \times 6 = 240$ J, would be wrong.

**Invariant:** the work done by a force equals the signed area under its $F_x$–$x$ graph, where $F_x$ is the component along the line of motion. The "below the axis is negative" reading assumes motion toward increasing $x$. Travelling the other way reverses the sign of each area.

---

### First-Principles Mechanism & Misconceptions

#### Why only the parallel part?

Work is a **definition**, chosen to measure how much a force acts along a movement. The perpendicular part of a force can bend a path, as the inward force does in circular motion, but it pushes neither forward nor backward along that path.

#### Choosing a method

```mermaid
flowchart TD
    A[Pick one force on one object] --> B{Does its point of application move?}
    B -- No --> Z[W = 0]
    B -- Yes --> C{Is the force always perpendicular to the motion?}
    C -- Yes --> Z
    C -- No --> D{Constant force and straight displacement?}
    D -- Yes --> E[F d cos theta, or Fx dx + Fy dy]
    D -- No --> F[Signed area: force component along motion against distance]
```

#### Misconception 1: "Holding a heavy box does work on it"

> [!question] Predict  
> You hold a box for ten minutes and your arms burn. A shelf holds an identical box at the same height for a year. Which does more work on its box?

> [!check]- Answer & Why  
> **Refute:** neither does any. Both boxes have zero displacement. The shelf does the same supporting job with no fuel or power supply at all, so supporting a weight cannot by itself require work on it.
>
> **Repair:** your tiredness is real, but it comes from inside your muscles. Tiny molecular grips repeatedly pull, let go and grab again to keep the tension up, using fuel each time. That internal activity is not work done **on the box**.

#### Misconception 2: "The normal force never does work"

> [!question] Predict  
> A 60 kg person stands in a lift that speeds up **upward** at $1.2\ \text{m/s}^2$ while rising 3 m. How much work does the floor's normal force do?

> [!check]- Answer & Why  
> **Refute:** it is not zero. The floor pushes up and the person moves up, so the arrows are parallel.
>
> **Repair:** $N - mg = ma$ gives $N = 60(9.8 + 1.2) = 660$ N, so $W_N = 660 \times 3 = +1980$ J. Gravity does $-588 \times 3 = -1764$ J.
>
> "Normal" means perpendicular to the **surface**. It does zero work only when it is also perpendicular to the **movement**. Also, $N$ here is 660 N, not $mg = 588$ N.

#### Boundary conditions

- **$Fd\cos\theta$ needs a constant force**, in both size and direction, and a straight displacement. Otherwise use small steps.
- **Follow the point of application.** When you start walking without slipping, ground friction speeds you up, yet the planted sole does not move while friction acts on it. That friction does no work on you. Treating your whole body as one point hides this.
- **Displacement depends on the observer.** This unit measures it from the ground. Someone riding in the lift sees the box stay put and would calculate zero work.
- **Flipping your positive axis does not flip the sign of work.** Both $F_x$ and $\Delta x$ change sign, so their product does not.

---

### Contrasting Cases

| Case | Arrow geometry | Work | What it teaches |
| --- | --- | --- | --- |
| Friction on a box sliding to a stop | Opposite the motion | Negative | Force opposes displacement |
| Static friction on a 20 kg crate riding, without slipping, on a truck that speeds up at $2\ \text{m/s}^2$ for 5 m | 40 N along the motion | $+200$ J | Friction can do positive work |
| String tension on a ball in a horizontal circle | Always perpendicular to velocity | Zero | A real force and real motion can still give zero |
| **Non-example:** straining against a wall | No displacement | Zero | Effort is not work |
| **Non-example:** a "force of the throw" on a puck gliding on frictionless ice | No such force exists | Nothing to calculate | Motion does not need a forward force |

For the last row, name the agent. Nothing is pushing the puck forward after release, so that arrow does not belong on the diagram.

---

### Exit Check (Unassisted Production)

Answer each one on paper before opening it.

> [!question] 1. Mechanism recall  
> A classmate says "work is force times distance." Name two things this misses.

> [!check]- Answer & Why  
> First, only the force component **along** the displacement counts, which is why a perpendicular force gives zero. Second, the result has a **sign**, negative when that component opposes the movement. Also, the simple product only applies to a constant force. A changing force needs the area under its graph.

> [!question] 2. Discrimination  
> Give the sign of the work and a reason.
>
> - (a) Gravity on a rising ball
> - (b) Gravity on a satellite in a circular orbit
> - (c) Road's normal force on a parked car
> - (d) Air drag on a skydiver at terminal velocity

> [!check]- Answer & Why
>
> - (a) **Negative:** gravity points down and the ball moves up.
> - (b) **Zero:** the inward pull is perpendicular to the velocity at every instant.
> - (c) **Zero:** there is no displacement.
> - (d) **Negative:** drag points up and the skydiver moves down. Zero net force and constant speed do not make each individual force's work zero.

> [!question] 3. Novel transfer  
> A rope lowers a 20 kg crate 4 m. The crate speeds up downward at $1.8\ \text{m/s}^2$. Find the work done by the rope and by gravity.

> [!check]- Answer & Why  
> Taking down as positive: $mg - T = ma$, so $T = 20(9.8 - 1.8) = 160$ N.
>
> $W_T = -160 \times 4 = -640$ J, because tension points up while the crate moves down.
>
> $W_g = +196 \times 4 = +784$ J.
>
> Setting $T = mg$ would be wrong, because the crate is accelerating.

> [!question] 4. Graph transfer and spiral link  
> A motor's force on a cart falls steadily from $+30$ N at $x = 0$ to $-10$ N at $x = 8$ m. The cart moves in the $+x$ direction throughout. Find the total work. At what position is the accumulated work greatest? Which earlier graph method is this?

> [!check]- Answer & Why  
> The force drops 5 N per metre, so it crosses zero at $x = 6$ m.
>
> The positive area is $\tfrac12(6)(30) = 90$ J and the negative area is $\tfrac12(2)(10) = 10$ J, so the total is $+80$ J.
>
> Accumulated work peaks at $x = 6$ m, at 90 J, because every strip after that is negative.
>
> This is accumulation as signed area, as when you found $\Delta x$ from a $v$–$t$ graph.

> [!question] 5. Vector link  
> A constant force $(10, 8)$ N acts on an object that moves from position $(1, 5)$ m to $(7, 2)$ m in a straight line. Find the work, and explain how the $y$ parts affect it.

> [!check]- Answer & Why  
> The displacement is final minus initial: $\vec d = (6, -3)$ m.
>
> $W = (10)(6) + (8)(-3) = 60 - 24 = +36$ J.
>
> The $y$ force points up while the object moves down in $y$, so that part contributes negatively. The $x$ contribution is larger, so the total is positive.

---

### Retention Anchors

**Primitives**

- Constant force, straight path: $W = \vec F\cdot\vec d = Fd\cos\theta = F_x\Delta x + F_y\Delta y$
- Changing force: $W$ = signed area under force-along-motion against position
- $1\ \text{J} = 1\ \text{N·m}$

**Causal edges**

- Force has a part along the motion → positive work
- Force has a part against the motion → negative work
- Force perpendicular to the motion, or point of application not moving → zero work

**Refuted**

- ✗ "Tiring means work." A shelf supports a box with no fuel supply.
- ✗ "Normal force never does work." A rising lift floor does positive work.
- ✗ "Normal force equals $mg$." Solve for it from $\Sigma F = ma$.

**One-line habit:** name the force, draw it tail to tail with the displacement, predict the sign, then calculate.

## Kinetic Energy and the Work-Energy Theorem

## Kinetic Energy and the Work-Energy Theorem

### Advance Organizer

**Where you are.** In the last unit you calculated **work**: how much a force pushes *along* a movement. This unit answers the next question: **what does that work change?**

**Three tools you will reuse:**

- **Constant acceleration (ch01.it03):** from the v–t graph, $v_f^2 = v_i^2 + 2a\,\Delta x$, where $i$ means "initial" and $f$ means "final".
- **Second law (ch02.it02):** the net force changes velocity, $\Sigma F = ma$.
- **Work (ch04.it01):** work is (force component along the movement) × (displacement). It is positive if the force helps the motion, negative if it opposes it, and zero if it is sideways. Its unit is the **joule**: $1\text{ J} = 1\text{ N·m}$.

**Problem solved here.** You will be able to link forces and distances straight to speeds, without finding the time.

> [!question] Entry Prediction  
> A car moving at 10 m/s brakes and stops in 10 m. The same car, with the **same braking force**, is now moving at 20 m/s. How far does it need to stop: about 14 m, 20 m, 40 m or 80 m? Write down your choice and one reason.

> [!check]- Answer & Why  
> **40 m.** The car has twice as much speed to lose, so braking takes twice as long. Its average speed during that time is also twice as large. Twice the speed for twice the time gives **four times** the distance. If you chose 20 m, you probably counted only one of those two doublings.

### Concrete-to-Abstract Model

#### Concrete: trace the braking

Take a 1000 kg car with a 5000 N braking force. Forward is positive, so

$$
a = \frac{\Sigma F}{m} = \frac{-5000}{1000} = -5\text{ m/s}^2
$$

The car loses 5 m/s every second. Start at 20 m/s:

| Second | Speed change (m/s) | Average speed (m/s) | Distance (m) |
| --- | --- | --- | --- |
| 1st | 20 → 15 | 17.5 | 17.5 |
| 2nd | 15 → 10 | 12.5 | 12.5 |
| 3rd | 10 → 5 | 7.5 | 7.5 |
| 4th | 5 → 0 | 2.5 | 2.5 |
| **Total** | 20 → 0 |  | **40** |

The last two rows are exactly the stop from 10 m/s: **10 m**. Getting from 20 down to 10 m/s takes another **30 m**. Losing the "fast" 10 m/s costs three times the distance of losing the "slow" 10 m/s.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 500 190" width="100%" role="img">  
<title>Stopping distances drawn to scale (svg_diagram)</title>  
<text x="10" y="18" font-size="13" fill="currentColor">Motion →     Braking force 5000 N ←     (svg_diagram)</text>  
<text x="10" y="67" font-size="12" fill="currentColor">Car A</text>  
<rect x="60" y="50" width="75" height="26" fill="`#4a90d9`" fill-opacity="0.35" stroke="currentColor" />  
<rect x="135" y="50" width="25" height="26" fill="`#4a90d9`" fill-opacity="0.6" stroke="currentColor" />  
<text x="60" y="44" font-size="12" fill="currentColor">10</text>  
<text x="128" y="44" font-size="12" fill="currentColor">5</text>  
<text x="155" y="44" font-size="12" fill="currentColor">0 m/s</text>  
<text x="205" y="67" font-size="12" fill="currentColor">total 10 m</text>  
<text x="10" y="135" font-size="12" fill="currentColor">Car B</text>  
<rect x="60" y="118" width="175" height="26" fill="`#e08a3c`" fill-opacity="0.25" stroke="currentColor" />  
<rect x="235" y="118" width="125" height="26" fill="`#e08a3c`" fill-opacity="0.45" stroke="currentColor" />  
<rect x="360" y="118" width="75" height="26" fill="`#4a90d9`" fill-opacity="0.35" stroke="currentColor" />  
<rect x="435" y="118" width="25" height="26" fill="`#4a90d9`" fill-opacity="0.6" stroke="currentColor" />  
<text x="60" y="112" font-size="12" fill="currentColor">20</text>  
<text x="228" y="112" font-size="12" fill="currentColor">15</text>  
<text x="353" y="112" font-size="12" fill="currentColor">10</text>  
<text x="431" y="112" font-size="12" fill="currentColor">5</text>  
<text x="456" y="112" font-size="12" fill="currentColor">0</text>  
<text x="225" y="170" font-size="12" fill="currentColor">total 40 m</text>  
</svg>

#### Representational: why speed appears squared

For constant acceleration, distance is average speed × time, and $a\,\Delta t$ is the change in velocity. So:

$$
a\,\Delta x = a \cdot \frac{v_i+v_f}{2}\,\Delta t = (v_f - v_i)\cdot\frac{v_i+v_f}{2} = \frac{v_f^2 - v_i^2}{2}
$$

(When you expand the brackets, the two mixed terms cancel.) The **½ comes from averaging** the start and end velocities.

Now multiply both sides by $m$, and replace $ma$ with $\Sigma F$:

$$
\underbrace{\Sigma F\,\Delta x}_{\text{net work}} = \underbrace{\tfrac12 m v_f^2 - \tfrac12 m v_i^2}_{\text{change in something about motion}}
$$

#### Abstract: name the quantity

The quantity $\tfrac12 mv^2$ is called **kinetic energy**, $K$. "Kinetic" means "due to motion".

$$
K = \tfrac12 mv^2 \qquad\qquad W_{\text{net}} = \Delta K = K_f - K_i
$$

The second statement is the **work-energy theorem**. $W_{\text{net}}$, the **net work**, is the sum of the work done by *every* force on the object.

**Unit check:** $\text{kg}\cdot(\text{m/s})^2 = (\text{kg·m/s}^2)\cdot\text{m} = \text{N·m} = \text{J}$.

**Check against the car:** at 10 m/s, $K = 50{,}000$ J and the brakes do $-5000 \times 10 = -50{,}000$ J of work. At 20 m/s, $K = 200{,}000$ J, so removing it takes 40 m.

#### Does it survive changing forces and curves?

**Changing force:** cut the path into thin strips, each with a nearly constant force. Each strip's net work equals its own $\Delta K$. When you add them, each strip's final $K$ cancels the next strip's initial $K$:

$$
(K_1-K_i) + (K_2-K_1) + (K_f-K_2) = K_f - K_i
$$

So $W_{\text{net}}$ is the signed area under the net-force-versus-position graph.

**Two dimensions (constant force):** apply the result to each axis, then add:

$$
F_x\Delta x + F_y\Delta y = \tfrac12 m\,(v_{xf}^2+v_{yf}^2) - \tfrac12 m\,(v_{xi}^2+v_{yi}^2)
$$

The left side is the dot product $\vec F\cdot\Delta\vec r$, where $\vec F$ is the net force and $\Delta\vec r$ is the displacement. On the right, Pythagoras gives $v_x^2+v_y^2 = v^2$. The result is again $\Delta K$. Curved paths can be handled with thin strips too.

```mermaid
flowchart TD
    A["All forces on the particle"] --> B["Net force"]
    B --> C["Component along the motion"]
    B --> D["Component sideways to the motion"]
    C -->|"times distance, summed with sign"| E["Net work"]
    E --> F["Change in kinetic energy"]
    F --> G["Speed rises or falls"]
    D --> H["Direction turns, kinetic energy unchanged"]
```

### Worked → Faded Practice + Misconception Repair

#### Worked example: pulling a crate

A 10 kg crate is already sliding at 2.0 m/s. A rope pulls it with 50 N at 37° above the floor for 5.0 m. The kinetic friction coefficient is $\mu_k = 0.25$. Use $g = 9.8$ m/s², $\cos37^\circ \approx 0.80$ and $\sin37^\circ \approx 0.60$. **Find the final speed.**

**Step 1: split the rope force.** Only the along-floor part does work, but the upward part still matters for friction.

$$
T_x = 50(0.80) = 40\text{ N}, \qquad T_y = 50(0.60) = 30\text{ N}
$$

**Step 2: solve for the normal force.** There is no vertical acceleration, so $N + 30 - (10)(9.8) = 0$, giving $N = 68$ N. Notice that $N$ is **not** $mg = 98$ N, because the rope carries part of the weight.

**Step 3: find friction.** $f_k = \mu_k N = 0.25 \times 68 = 17$ N, backwards.

**Step 4: add the work from each force.**

| Force | Work over 5.0 m | Why |
| --- | --- | --- |
| Rope | $+40 \times 5.0 = +200$ J | helps the motion |
| Friction | $-17 \times 5.0 = -85$ J | opposes it |
| Normal force | 0 | perpendicular |
| Weight | 0 | perpendicular |
| **Net** | **+115 J** |  |

**Step 5: apply the theorem.** $K_i = \tfrac12(10)(2.0)^2 = 20$ J, so $K_f = 20 + 115 = 135$ J.

$$
v_f = \sqrt{\frac{2K_f}{m}} = \sqrt{\frac{2(135)}{10}} = \sqrt{27} \approx 5.2\text{ m/s}
$$

#### Faded example: you finish it

> [!question] Sliding down a ramp  
> A 4.0 kg box slides 3.0 m **down** a 37° ramp. It starts at 1.0 m/s and $\mu_k = 0.25$.
>
> - **Given:** the weight is 39.2 N. Its component down the ramp is $39.2 \times 0.60 = 23.52$ N.
> - **Given:** $K_i = \tfrac12(4.0)(1.0)^2 = 2.0$ J.
> - **You:** find (a) $N$, (b) $f_k$, (c) $W_{\text{net}}$, (d) $v_f$.

> [!check]- Answer & Why  
> (a) $N = 39.2 \times 0.80 = 31.36$ N, because there is no acceleration perpendicular to the ramp.  
> (b) $f_k = 0.25 \times 31.36 = 7.84$ N, pointing up the ramp because the box slides down.  
> (c) $W_{\text{net}} = (23.52 - 7.84)(3.0) = 47.04$ J. The normal force does no work.  
> (d) $K_f = 2.0 + 47.04 = 49.04$ J, so $v_f = \sqrt{2(49.04)/4.0} \approx 5.0$ m/s.
>
> Add the work to $K_i$, not to the initial speed. Speeds do not add this way.

#### Misconception repair

**✗ "Doubling the speed doubles the kinetic energy."**  
If that were true, the same brakes would need only twice the distance. The trace shows 10 m against 40 m. Since $K$ depends on $v^2$, **2× speed means 4× K**, and **3× speed means 9× K**.

**✗ "Kinetic energy points in the direction of motion."**  
Slide a 2.0 kg puck at 3.0 m/s east: $K = 9.0$ J. Slide it at 3.0 m/s west: $K = \tfrac12(2.0)(-3.0)^2 = 9.0$ J. It is the same, not −9.0 J. Kinetic energy is a **scalar** (a size only, with no direction), and because $m > 0$ and $v^2 \ge 0$, **it is never negative**.

Keep the two signs separate:

| Quantity | Can be negative? | Meaning of a negative value |
| --- | --- | --- |
| $K$ | No | (not possible) |
| $\Delta K$ | Yes | the object slowed down |
| $W_{\text{net}}$ | Yes | the net force opposed the motion overall |

Kinetic energy is also **not a force**. A puck gliding on frictionless ice keeps its $K$ with no forward force at all.

### Exit Check (Production & Transfer)

Try all three without looking back.

> [!question] 1. Explain the cause  
> Without using $\tfrac12mv^2$, explain to a friend why tripling a car's speed makes the braking distance nine times as long, for the same braking force.

> [!check]- Answer & Why  
> The same force gives the same deceleration. Three times the speed therefore takes three times as long to remove. The average speed while braking is also three times as large. Distance is average speed × time, so it grows by $3 \times 3 = 9$. This covers braking distance only, not the distance travelled while the driver is still reacting.

> [!question] 2. A new situation  
> A 2.0 kg puck slides **west** at 3.0 m/s on frictionless ice. A steady 6.0 N **eastward** force starts to act and never stops.  
> (a) How far west does the puck go before it is momentarily at rest?  
> (b) What is its speed when it gets back to where the force started?  
> (c) What is its speed 4.5 m east of that point?

> [!check]- Answer & Why  
> $K_i = \tfrac12(2.0)(3.0)^2 = 9.0$ J.  
> (a) The force opposes the westward motion, so $-6.0d = 0 - 9.0$, giving $d = 1.5$ m.  
> (b) The work is −9.0 J going out and +9.0 J coming back, so the net work is zero. $K = 9.0$ J and the speed is **3.0 m/s**, now eastward. The velocity has reversed, but $K$ has not changed.  
> (c) Only the displacement from start to finish matters for this *constant* force: $W_{\text{net}} = 6.0 \times 4.5 = 27$ J. So $K = 36$ J and $v = 6.0$ m/s. That is twice the speed and four times the $K$.

> [!question] 3. Where the simple model stops  
> A skater stands still, pushes off a wall and glides away. The point where her hand touches the wall does not move. Did the wall's force do work on her hand? Where did her kinetic energy come from?

> [!check]- Answer & Why  
> The wall's force did **no work** at the contact point, because that point had no displacement. It did provide the net force that accelerated her. Her kinetic energy came from **internal energy**, meaning energy stored inside her body and released by her muscles.
>
> She changes shape as she pushes, so she cannot be treated as a single particle for work. Writing "wall force × distance her body moved" can give the right change in the motion of her centre, but that product is not work actually delivered by the wall.

### Retention Anchors

**Core primitives**

- $K = \tfrac12mv^2$: a scalar, never negative, measured in joules.
- $W_{\text{net}}$: the signed sum of the work done by all forces.
- $W_{\text{net}} = \Delta K$.

**Causal edges**

- Net force along the motion → speed increases → $K$ increases.
- Net force against the motion → speed decreases → $K$ decreases.
- Net force only sideways → direction changes → $K$ stays the same.
- Same stopping force → stopping distance ∝ $v^2$ (∝ means "is proportional to").

**Boundary conditions**

- The theorem is exact for a **particle** in Newton's mechanics, using an inertial frame. It is an excellent model for a rigid object that slides without turning.
- **Self-propelled or deforming bodies** (a skater, a car with its engine, clay hitting a wall) also convert internal energy. Do not assume each external force's work accounts for the whole change.
- The value of $K$ depends on the **reference frame**: a seated train passenger has $K = 0$ relative to the train, but not relative to the ground.
- At speeds close to the speed of light, $\tfrac12mv^2$ is no longer accurate.

**One-line rebuild:** start with $\Sigma F = ma$, multiply by distance, use average velocity, and $\tfrac12mv^2$ appears.

## Potential Energy: Gravity and Springs

## Potential Energy: Gravity and Springs

### Advance Organizer

**Where this fits.** In the previous unit you learned that the net work on an object equals its change in kinetic energy, $W_{net} = \Delta K$. That is a bookkeeping rule for motion. This unit asks a new question: when gravity or a spring does work on an object, can that work be *stored* and later recovered, instead of being spent and gone?

**The problem it solves.** Computing work normally requires knowing the whole path and how the force changes along it. For two special forces, gravity near Earth and an ideal spring, the work depends only on where the motion starts and ends. That lets you replace the path with one number attached to the *arrangement* of things, called **potential energy** (energy stored in an arrangement of objects, written $U$). The next unit will combine $U$ with kinetic energy to follow a whole motion. Here you only build and understand $U$.

**Units reminder.** The unit of energy is the joule: $1\ \text{J} = 1\ \text{N·m} = 1\ \text{kg·m}^2/\text{s}^2$.

**Three ideas to build:**

1. **Path-independent (conservative) work:** work that depends only on start and end positions.
2. **Gravitational $mgh$** with a zero level you choose.
3. **Spring $\tfrac12 kx^2$,** found as the area of a triangle.

---

> [!question] Entry Prediction  
> You raise a 2.0 kg crate by 1.5 m, slowly and steadily, in two ways:  
> **(A)** straight up by hand;  
> **(B)** pushing it up a frictionless ramp tilted 30° above horizontal. The ramp is 3.0 m long, so it also ends up 1.5 m higher.
>
> Gravity does negative work in both cases, because it pulls down while the crate moves up. Commit to a prediction: is gravity's work (A) bigger in size, (B) bigger in size, or (C) the same? Write your guess and a one-line reason before opening the answer.

> [!check]- Answer & Why  
> **(C) the same: −29.4 J in both cases.** In (B) the path is twice as long, but gravity only pulls *straight down*, so only the *vertical* part of the motion matters. The extra length of the ramp is mostly sideways travel, where gravity does no work. Both routes climb the same 1.5 m, so gravity's work is the same. The calculation is just below.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete 1: lifting a book straight up

**Worked Example 1.** A 2.0 kg book is lifted slowly from the floor to a shelf 1.5 m up. How much work does gravity do?

1. **Choose a sign convention:** up is positive. Gravity's force is $-mg$ (weight, from the established $mg$), where $mg = (2.0)(9.8) = 19.6$ N, pointing down. *Why:* one convention for the whole trip keeps signs honest.
2. **Displacement** is $+1.5$ m (up).
3. **Work = force along the displacement × displacement:** $W_g = (-19.6\ \text{N})(+1.5\ \text{m}) = -29.4\ \text{J}$. *Why:* the force points opposite the motion, so the work is negative. Gravity is "taking" energy from the lifter's effort.

Now flip the viewpoint. Your lift put 29.4 J of work into the book–Earth pair. If you let go, gravity can give that back. We record this by defining the **change in potential energy** as minus the work the force did:

$$
\Delta U = -W_{\text{by the force}}
$$

Here $\Delta U = -(-29.4) = +29.4$ J. The minus sign matters: when the force does negative work (you pushed against it), stored energy goes *up*.

#### Concrete 2: the ramp (the entry prediction)

**Worked Example 2.** The same crate-type load, 2.0 kg, goes up a frictionless 30° ramp of length 3.0 m. Use work as a dot product (force × displacement × cosine of the angle between them).

1. Gravity points down. The displacement points up along the ramp, 30° above horizontal. The angle between "straight down" and "up the ramp" is $90° + 30° = 120°$. *Why:* straight down is 90° from horizontal, and the ramp direction sits another 30° beyond that.
2. $W_g = (19.6)(3.0)\cos 120° = (19.6)(3.0)(-0.5) = -29.4\ \text{J}$.

| Route | Path length | Height gained | Gravity's work |
| --- | --- | --- | --- |
| (A) straight up | 1.5 m | 1.5 m | −29.4 J |
| (B) 30° ramp | 3.0 m | $3.0 \sin 30° = 1.5$ m | −29.4 J |

Both routes agree. Next, the reason.

---

#### Representational: why only height matters

Any path, however winding, can be approximated by many tiny straight pieces (summing thin strips, as with area under a graph). Take a staircase path as the simplest case:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 240" role="img" aria-label="Staircase path with vertical rises h1, h2, h3 summing to total height h (svg_diagram)" font-family="sans-serif" font-size="13">  
<title>Staircase path: only vertical pieces matter for gravity (svg_diagram)</title>  
<polyline points="40,200 100,200 100,160 160,160 160,120 220,120 220,60 280,60" fill="none" stroke="currentColor" stroke-width="2.5" />  
<line x1="40" y1="200" x2="40" y2="215" stroke="currentColor" stroke-width="1" />  
<line x1="300" y1="200" x2="300" y2="60" stroke="currentColor" stroke-width="1.5" />  
<line x1="280" y1="200" x2="300" y2="200" stroke="currentColor" stroke-width="1" stroke-dasharray="3,3" />  
<line x1="280" y1="60" x2="300" y2="60" stroke="currentColor" stroke-width="1" stroke-dasharray="3,3" />  
<text x="108" y="184">h₁</text>  
<text x="168" y="144">h₂</text>  
<text x="228" y="96">h₃</text>  
<text x="306" y="135">h = h₁+h₂+h₃</text>  
<text x="48" y="217">flat pieces: gravity does no work</text>  
<text x="40" y="30">start (bottom) → end (top); gravity pulls down</text>  
</svg>

For each vertical piece of rise $h_k$, gravity's work is $-mg\,h_k$. For each flat piece, gravity is perpendicular to the motion ($\cos 90° = 0$), so its work is zero. Adding the pieces:

$$
W_g = -mg\,h_1 - mg\,h_2 - mg\,h_3 = -mg\,(h_1+h_2+h_3) = -mg\,h
$$

Nothing about the horizontal layout survives. A curved path is just a staircase with infinitely thin steps, so the result holds for any path.

---

#### Abstract: the rules

**Path-independent (conservative) work.** A force whose work between two points depends only on those points, not on the route, is called **conservative**. Gravity near Earth and an ideal spring both qualify. A quick test: if the force does *zero total work on any round trip back to the start*, it is conservative.

**Gravitational potential energy.** With $h$ measured upward from a chosen zero level:

$$
\Delta U_g = +mg\,\Delta h \qquad\Longrightarrow\qquad U_g = mgh
$$

Dimension check: $\text{kg}\cdot(\text{m/s}^2)\cdot\text{m} = \text{kg·m}^2/\text{s}^2 = \text{J}$ ✓.

#### You choose the zero

Only *differences* in $U$ ever matter, because the work (and so $\Delta U$) depends on $\Delta h$. So you may put $h=0$ wherever is convenient. For the 2.0 kg book ($mg = 19.6$ N):

| Zero level placed at | Book on shelf, $U$ | Book on floor, $U$ | Difference (shelf − floor) |
| --- | --- | --- | --- |
| the floor | $+29.4$ J | $0$ | 29.4 J |
| a table top 0.75 m up | $+14.7$ J | $-14.7$ J | 29.4 J |
| the shelf itself | $0$ | $-29.4$ J | 29.4 J |

The labels change, but the difference never does, and the difference is what produces physical effects.

---

#### Spring: concrete → picture → rule

From the previous units: an ideal spring pulls back with restoring force $F = -kx$, where $x$ is the displacement from its natural (relaxed) length and $k$ is the stiffness in N/m (the slope of the $F$–$x$ graph).

**Worked Example 3.** A spring with $k = 200$ N/m is stretched slowly from $x=0$ to $x = 0.10$ m. How much work does the spring do?

1. The spring's force *changes* as it stretches: 0 N at the start, $200 \times 0.10 = 20$ N at the end. So we cannot use "force × displacement" with one force value. Work for a variable force is the area under the $F$–$x$ graph.
2. We use the size of the force, $kx$. The spring's force points opposite the displacement, so its work is negative.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 240" role="img" aria-label="Spring force magnitude versus stretch; shaded triangle has area one half k x squared (svg_diagram)" font-family="sans-serif" font-size="13">  
<title>Spring force vs stretch: triangle area = ½kx² (svg_diagram)</title>  
<line x1="50" y1="200" x2="330" y2="200" stroke="currentColor" stroke-width="1.5" />  
<line x1="50" y1="200" x2="50" y2="20" stroke="currentColor" stroke-width="1.5" />  
<polygon points="50,200 270,200 270,60" fill="currentColor" fill-opacity="0.2" stroke="currentColor" stroke-width="2" />  
<line x1="270" y1="200" x2="270" y2="206" stroke="currentColor" stroke-width="1.5" />  
<text x="266" y="222">x</text>  
<text x="190" y="236">stretch (m)</text>  
<text x="8" y="30">F (N)</text>  
<text x="278" y="132">kx</text>  
<text x="170" y="186" text-anchor="middle">area = ½ · x · kx</text>  
<text x="56" y="52">slope = k</text>  
</svg>

3. **Triangle area** $= \tfrac12 \times \text{base} \times \text{height} = \tfrac12 (x)(kx) = \tfrac12 kx^2$. Numbers: $\tfrac12(0.10)(20) = 1.0$ J.
4. So the spring does $W = -1.0$ J, and $\Delta U = +1.0$ J. Using the rule $\Delta U = -W$:

$$
U_s = \tfrac12 k x^2 \quad(\text{zero at natural length})
$$

Dimension check: $(\text{N/m})\cdot\text{m}^2 = \text{N·m} = \text{J}$ ✓. Between two stretches $x_1$ and $x_2$: $\Delta U_s = \tfrac12 k (x_2^2 - x_1^2)$. The square-law scaling is striking: doubling the stretch makes the stored energy **four** times larger. Compression stores energy by the same formula, because $x^2$ is positive whether $x$ is positive or negative.

---

#### Faded Example 1 (gravity)

> [!question] Faded Example 1  
> A 3.0 kg bag is raised 0.80 m from a table top. Take the table top as zero height. Fill in the blanks:
>
> 1. Weight $mg = (3.0)(9.8) = \_\_\_$ N.
> 2. $\Delta h = \_\_\_$ m, so $\Delta U_g = mg\,\Delta h = \_\_\_$ J.
> 3. What would $U_g$ of the bag be if the zero were instead placed on the floor 0.90 m *below* the table top, and the bag is now at the raised position?

> [!check]- Answer & Why
>
> 1. $mg = 29.4$ N.
> 2. $\Delta h = +0.80$ m, so $\Delta U_g = (29.4)(0.80) = 23.5 \approx 24$ J. Stored energy rises because you lifted against gravity.
> 3. The raised bag is $0.90 + 0.80 = 1.70$ m above the new zero, so $U_g = (29.4)(1.70) \approx 50$ J. The value differs from before, but the change from lifting is still 24 J. The zero is a bookkeeping choice, not physics.

#### Faded Example 2 (spring)

> [!question] Faded Example 2  
> A spring with $k = 500$ N/m is *compressed* by 0.040 m. (a) Find $U_s$. (b) Find the change in $U_s$ if it is then pulled from that compression to a *stretch* of 0.040 m. (c) Sketch which $F$–$x$ shape (a triangle on which side of the axis?) applies to a compression.

> [!check]- Answer & Why  
> (a) $U_s = \tfrac12 (500)(0.040)^2 = \tfrac12 (500)(0.0016) = 0.40$ J.  
> (b) $\Delta U_s = 0$. Stretch and compression of equal size give the same $x^2$, so the spring stores the same energy.  
> (c) For compression, $x<0$ and the spring pushes in the $+x$ direction, so the force-versus-position graph lies on the opposite side of both axes, but it is still a triangle of the same area. Area, and so stored energy, is positive either way.

---

### First-Principles Mechanism & Misconceptions

**The causal chain.** Gravity (or the spring) pulls with a force that depends only on *position*. Position-only forces do work you can add up piece by piece, and for gravity and the spring the sum depends only on the end positions. When work depends only on end positions, you can *name* an amount of energy for each arrangement, so the work of any trip is just a difference of those amounts. That named amount is $U$.

**Boundary conditions (when this model works and when it breaks):**

- $mgh$ assumes **uniform $g$**: fine for heights tiny compared with Earth's 6.4 × 10⁶ m radius. For a satellite's altitude it breaks, because gravity weakens with distance.
- $\tfrac12 kx^2$ assumes an **ideal spring**, meaning $F = -kx$ holds. A spring stretched past its elastic limit no longer follows the straight-line graph.
- **Friction has no potential energy.** Its work depends on the path, so no "stored amount" exists. (Contrasting cases show this.)

#### Misconception 1: "Potential energy belongs to one object"

> [!question] Predict  
> A 2.0 kg rock is lifted 1.5 m in deep space, far from any planet. How much $U_g$ did the rock "gain"? Predict before opening.

> [!check]- Refute & Repair  
> **Refute:** None. With no Earth (or other large mass) nearby, there is no gravitational pull, so no work is done against it and nothing is stored. If $U_g$ were a property of the rock alone, the rock would have it anywhere.  
> **Repair:** $U_g$ belongs to the **Earth–rock pair**, as stored energy in their *separation*. Saying "the rock's potential energy" is shorthand for the pair. The same holds for a spring: the stored energy lives in the stretched-spring configuration, not in an attached block alone.

#### Misconception 2: "Potential energy can't be negative"

> [!question] Predict  
> A book sits on the floor. The zero level is set on the shelf above it. Is the book's $U_g$ positive, zero, or negative?

> [!check]- Refute & Repair  
> **Refute:** It is **negative**. With the zero on the shelf, the book is at $h = -1.5$ m, so $U_g = (19.6)(-1.5) = -29.4$ J.  
> **Repair:** The sign of $U$ only says "below or above my chosen zero." Negative $U$ is perfectly ordinary. The physically meaningful quantity is the *change*, $\Delta U$, which does not depend on where you set the zero.

---

### Contrasting Cases

| Case | Force | Route detail | Work by that force | Same endpoints, different route → same work? |
| --- | --- | --- | --- | --- |
| **A.** Book lifted straight up 1.5 m | gravity ($mg = 19.6$ N) | 1.5 m path | −29.4 J | ✅ yes |
| **B.** Crate up 30° ramp, 3.0 m | gravity ($mg = 19.6$ N) | 3.0 m path, same 1.5 m rise | −29.4 J | ✅ yes |
| **C.** Spring stretched 0 → 0.10 m ($k=200$ N/m) | spring | any back-and-forth path ending at 0.10 m | −1.0 J net | ✅ yes |
| **Non-example.** Block dragged on a table, $\mu_k=0.30$, $m=2.0$ kg | kinetic friction ($0.30 \times 19.6 = 5.88$ N) | straight 2.0 m vs. detour of 3.0 m between the same two points | −11.8 J vs −17.6 J | ❌ **no** |

In the non-example, friction always opposes the motion, so its work is $-5.88 \times (\text{distance slid})$. The longer detour costs more. Check the round-trip test: slide the block 2.0 m and back, and friction does $-11.8 - 11.8 = -23.5$ J, not zero. A force that does *negative work on every loop* cannot be "stored and returned," so friction has **no potential energy**. Speed-dependent drag fails the same way, since it always opposes the motion.

**What the cases share:** gravity and the spring depend on *where* things are. Friction depends on *how you got there*.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In your own words, explain why the work gravity does on an object depends only on the start and end heights, even if the path is curvy. Then state how $\Delta U$ is defined from work.

> [!check]- Answer & Why  
> Break the path into tiny straight pieces. Gravity points straight down, so it does work $-mg \times (\text{vertical rise})$ on each piece and zero on sideways pieces. Adding the rises gives the total height change $h$, so $W_g = -mg\,h$ regardless of route. Then $\Delta U = -W_{\text{by the force}}$, so lifting 1.5 m gives $+mg\,\Delta h$.

> [!question] 2. Discrimination  
> Which of these forces has a potential energy you can define? (a) gravity on a ball near Earth's surface, (b) an ideal spring's force, (c) kinetic friction of a sliding crate, (d) air drag on a falling ball (grows with speed). For each, give the deciding reason.

> [!check]- Answer & Why  
> (a) Yes and (b) yes: both depend only on position, and their round-trip work is zero. (c) No and (d) no: both always oppose the motion, so a round trip gives negative work, and the work depends on the path length, not just the endpoints.

> [!question] 3. Novel transfer  
> A 70 kg hiker climbs a winding trail from 1200 m to 1500 m elevation. (a) Find $\Delta U_g$. (b) With sea level as zero, what is $U_g$ at the start? (c) A strip chart of a spring test shows force reaching 30 N when stretched 0.15 m, along a straight-line graph from zero. Find $k$ and the stored energy $U_s$ at that stretch, using the *triangle area* directly.

> [!check]- Answer & Why  
> (a) $\Delta h = 300$ m, so $\Delta U_g = (70)(9.8)(300) = 2.06 \times 10^5 \approx 2.1 \times 10^5$ J. The winding doesn't matter, only the 300 m of climb.  
> (b) $U_g = (70)(9.8)(1200) = 8.2 \times 10^5$ J.  
> (c) $k$ = slope = $30/0.15 = 200$ N/m. Area $= \tfrac12 (0.15)(30) = 2.25$ J. Check with the formula: $\tfrac12(200)(0.15)^2 = 2.25$ J ✓. The uniform-$g$ assumption is fine over 300 m.

> [!question] 4. Spiral link (Hooke's law and work as a dot product)  
> A 5.0 kg sled is pulled 4.0 m up a frictionless 20° slope. (a) Using work as a dot product, find gravity's work along the slope. (b) Verify with $\Delta U = mg\,\Delta h$. (c) Which part of the Hooke's-law graph from ch03 told you the spring's $k$ in problem 3?

> [!check]- Answer & Why  
> (a) The angle between gravity and the displacement is $90° + 20° = 110°$. $W_g = (49)(4.0)\cos 110° = (49)(4.0)(-0.342) = -67$ J.  
> (b) $\Delta h = 4.0 \sin 20° = 1.37$ m, so $\Delta U = (49)(1.37) = 67$ J, which equals $-W_g$ ✓.  
> (c) The *slope* of the $F$–$x$ graph, which is $k$. The *area* under it is the work, which is what this unit used.

---

### Retention Anchors

**Lean primitives**

- $\Delta U = -W_{\text{by the force}}$; potential energy is defined only for forces with path-independent (conservative) work.
- Gravity near Earth: $U_g = mgh$, with $h$ from a zero level you choose.
- Spring: $U_s = \tfrac12 kx^2$ from the area of the triangle under $F = kx$, with $x$ measured from natural length.
- Energy unit: joule, $1\ \text{J} = 1\ \text{N·m}$.

**Causal edges**

- Force depends only on position → work depends only on endpoints → we can name a stored amount $U$ for each arrangement.
- Gravity pulls straight down → only vertical rise matters → $W_g = -mg\,h$.
- Spring force grows linearly with stretch → $F$–$x$ area is a triangle → $U_s \propto x^2$ (double the stretch, quadruple the energy).

**Refuted misconceptions**

- ❌ "Potential energy belongs to one object." ✅ It belongs to the *pair* (or configuration); no Earth, no gravitational $U$.
- ❌ "$U$ can't be negative." ✅ The zero is your choice; only $\Delta U$ is physical.
- ❌ "Every force has a potential energy." ✅ Friction and drag depend on path, so they have none.

**Boundaries:** $mgh$ needs uniform $g$ (near Earth); $\tfrac12 kx^2$ needs an ideal Hooke's-law spring.

## Conserving Mechanical Energy with Bar Charts

## Conserving Mechanical Energy with Bar Charts

### Advance Organizer

**Goal.** You will draw "before" and "after" energy bars for a ramp, swing or spring launcher, turn them into one equation, and solve for a speed, height or compression.

**Why this comes now.** You can already calculate each kind of energy. The new skill is comparing those energies at two moments.

**Refresher (ch04.it03).** **Potential energy** $U$ is energy stored in an arrangement: $U_g=mgh$ for height $h$ above a zero you choose, and $U_s=\tfrac12 kx^2$ for a spring stretched or compressed by $x$ from its natural length.

| You also need | Meaning |
| --- | --- |
| Kinetic energy $K=\tfrac12 mv^2$ | Energy of motion, never negative |
| Work $W=\vec F\cdot\Delta\vec r$ (constant force) | Only the part of the force along the displacement counts |
| Net work $=\Delta K$ | $\Delta$ means "final minus initial" |
| Joule (J) | $1\text{ J}=1\text{ N·m}=1\text{ kg·m}^2/\text{s}^2$ |

**When the procedure applies.** It applies when gravity and ideal springs are the only forces that do net work. An **ideal spring** has negligible mass, obeys $F=-kx$, and gives back all the energy it stores.

Throughout this unit, $g=9.8\text{ m/s}^2$ and air resistance is neglected. **Frictionless** means a surface pushes only perpendicular to itself, with no rubbing force.

> [!question] Readiness Check  
> With the floor as zero height, find: (a) $U_g$ of a 2.0 kg book 1.5 m up; (b) $U_s$ of a 100 N/m spring stretched 0.20 m; (c) $K$ of a 2.0 kg cart moving at 3.0 m/s.

> [!check]- Answer & Why  
> (a) $2.0\times9.8\times1.5=29.4$ J, because gravitational energy grows in proportion to height.  
> (b) $\tfrac12\times100\times0.20^2=2.0$ J. The stretch is squared because spring force grows as you stretch, giving a triangular area under the force graph.  
> (c) $\tfrac12\times2.0\times3.0^2=9.0$ J.  
> If any of these stalled you, revisit ch04.it03 or the kinetic energy unit first, because every bar in this unit is one of these three numbers.

---

> [!question] Entry Prediction  
> Three frictionless slides start at the same height and end at the same floor. One is long and gentle, one short and steep, one wavy (with no bump higher than the start). A child starts from rest on each.
>
> 1. Which child is fastest at the bottom?
> 2. Do they all take the same time?
>
> Write down your answers and one reason for each.

> [!check]- Answer & Why
>
> 1. All three reach the **same speed**. They drop through the same height, so gravity does the same work on each (for equal masses; you will see that mass cancels too).
> 2. The times generally **differ**. Speed at the end says nothing about how quickly each child built up that speed or how far they travelled.
>
> If you chose "steepest is fastest", you may be mixing up a larger acceleration with a larger final speed. The steep slide speeds you up faster, but for a shorter time.

---

### Conceptual Why + Worked Example

#### Watch one cart first

A 0.50 kg cart is released **from rest** at A, 2.5 m above the lowest point B of a fixed, frictionless track. It then climbs to a hilltop C, 1.6 m above B. How fast is it at B and at C?

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 230" role="img">  
<title>Cart track with snapshots A, B and C (svg_diagram)</title>  
<rect x="0" y="0" width="520" height="230" fill="`#ffffff`" />  
<line x1="20" y1="200" x2="500" y2="200" stroke="`#888888`" stroke-dasharray="5 4" />  
<line x1="20" y1="50" x2="150" y2="50" stroke="`#888888`" stroke-dasharray="5 4" />  
<line x1="300" y1="104" x2="470" y2="104" stroke="`#888888`" stroke-dasharray="5 4" />  
<path d="M40 50 C80 70 130 200 220 200 C300 200 320 104 390 104 C430 104 450 130 490 150" fill="none" stroke="`#222222`" stroke-width="3" />  
<circle cx="43" cy="43" r="8" fill="`#1f6fb2`" />  
<circle cx="220" cy="192" r="8" fill="`#1f6fb2`" />  
<circle cx="390" cy="96" r="8" fill="`#1f6fb2`" />  
<text x="56" y="38" font-size="14" fill="`#222222`">A: at rest, h = 2.5 m</text>  
<text x="175" y="218" font-size="14" fill="`#222222`">B: h = 0</text>  
<text x="350" y="80" font-size="14" fill="`#222222`">C: h = 1.6 m</text>  
</svg>

Go from A to C using only what you already know.

- Two forces act on the cart: gravity and the track's **normal force** (the perpendicular push of the surface).
- The normal force is always perpendicular to the cart's motion, so its dot product with each small step is zero. It does **no work**.
- Gravity does work through the net drop of $2.5-1.6=0.9$ m: $W=0.50\times9.8\times0.9=4.41$ J.
- Net work equals $\Delta K$, so the cart has $K=0+4.41=4.41$ J at C.

Now compare the two moments:

| Moment | $K$ (J) | $U_g$ (J) | $K+U_g$ (J) |
| --- | --- | --- | --- |
| A | 0 | 12.25 | **12.25** |
| C | 4.41 | 7.84 | **12.25** |

$U_g$ fell by exactly as much as $K$ rose. The sum $K+U$ is called **mechanical energy**, and here it stayed the same.

#### Idea 1: Choose a system and two snapshots

A **system** is the set of objects whose energy you count. Here it is **cart + Earth**. Earth must be included because gravitational potential energy belongs to the cart–Earth arrangement. With a spring launcher, include the spring too.

Anything not in the system is **external** (outside). The track is external, but its force does no work here.

A **snapshot** is one frozen instant. You pick two:

- **Initial (i):** usually where you know the most.
- **Final (f):** where the unknown you want lives.

"Released from rest" and "highest point of a vertical launch" are helpful snapshots because $K=0$ there.

You do not need to draw every moment between them. A **conservative** force (gravity, ideal spring) does work that depends only on the start and end positions.

> [!question] Checkpoint 1  
> A spring on a table launches a puck, which slides up a frictionless ramp and stops for an instant. You want the compression needed to reach a given height. Name the system and the two snapshots.

> [!check]- Answer & Why  
> System: puck + spring + Earth, so that both kinds of potential energy are counted. Initial: spring compressed, puck at rest. Final: puck momentarily at rest at the given height. Both snapshots have $K=0$, and the speed in between never needs to be found.

#### Idea 2: The energy bar chart

An **energy bar chart** shows each kind of energy at each snapshot as a bar whose height is its amount in joules. For the cart:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 215" role="img">  
<title>Energy bar chart for the cart at A, B and C (svg_diagram)</title>  
<rect x="0" y="0" width="520" height="215" fill="`#ffffff`" />  
<line x1="30" y1="170" x2="490" y2="170" stroke="`#222222`" stroke-width="2" />  
<line x1="30" y1="47.5" x2="490" y2="47.5" stroke="`#888888`" stroke-dasharray="5 4" />  
<rect x="85" y="47.5" width="30" height="122.5" fill="`#d9822b`" />  
<rect x="210" y="47.5" width="30" height="122.5" fill="`#1f6fb2`" />  
<rect x="370" y="125.9" width="30" height="44.1" fill="`#1f6fb2`" />  
<rect x="405" y="91.6" width="30" height="78.4" fill="`#d9822b`" />  
<g font-size="13" fill="`#222222`" text-anchor="middle">  
<text x="65" y="163">0</text><text x="100" y="40">12.25</text>  
<text x="225" y="40">12.25</text><text x="260" y="163">0</text>  
<text x="385" y="119">4.41</text><text x="420" y="85">7.84</text>  
<text x="65" y="186">K</text><text x="100" y="186">U</text>  
<text x="225" y="186">K</text><text x="260" y="186">U</text>  
<text x="385" y="186">K</text><text x="420" y="186">U</text>  
<text x="82" y="206">A</text><text x="242" y="206">B</text><text x="402" y="206">C</text>  
<text x="300" y="20">Dashed line: total of 12.25 J</text>  
</g>  
</svg>

Read it as moving a fixed stock of blocks between columns. The columns change; their sum does not.

The $K$ bar is **not** a forward force stored in the cart. Energy has no direction. On a level frictionless stretch, a moving cart needs no forward force to keep moving (Newton's first law).

#### Idea 3: Turn the bars into one equation

The general reason matches the cart calculation. When only gravity and ideal springs do work:

$$
W_{\text{net}}=K_f-K_i \quad\text{and}\quad W_{\text{net}}=-(U_f-U_i)
$$

The minus sign says that when the force does positive work, stored energy goes down. Set the two expressions equal and rearrange:

$$
\boxed{K_i+U_i=K_f+U_f}
$$

Here $U$ means **all** potential energies in the system added together: $U=U_g+U_s$.

```mermaid
flowchart TD
    A["1. Choose the system"] --> B{"Does friction, drag, a motor or an outside push do net work?"}
    B -- Yes --> X["Stop: this equation does not hold"]
    B -- No --> C["2. Choose snapshots i and f"]
    C --> D["3. Choose the zero of height"]
    D --> E["4. Draw bars, marking zeros and unknowns"]
    E --> F["5. Write one term for each bar"]
    F --> G["6. Solve and sanity-check"]
```

#### The complete worked solution

| Step | Work | Why this step |
| --- | --- | --- |
| System | Cart + Earth | So $U_g$ is counted |
| Check forces | Normal force does zero work; no friction | Permits the equation |
| Snapshots | i = A, f = B | A is fully known; B holds the unknown |
| Zero height | At B | Makes $U_f=0$ |
| Bars | $U_i$ and $K_f$ are nonzero | Zero bars remove terms |
| Equation | $mgh_A=\tfrac12 mv_B^2$ | One term per nonzero bar |
| Solve | $v_B=\sqrt{2\times9.8\times2.5}=7.0$ m/s | Mass cancels; square root undoes the square |

For **C**, keep the same initial snapshot and change the final one:

$$
mgh_A=\tfrac12 mv_C^2+mgh_C
$$

$$
v_C=\sqrt{2g(h_A-h_C)}=\sqrt{2\times9.8\times0.9}=4.2\text{ m/s}
$$

**Sanity check:** C is higher than B, so the cart should be slower at C. It is.

> [!question] Checkpoint 2  
> Move the zero of height to C. Recalculate $U$ at A and B, then find $K$ at B.

> [!check]- Answer & Why  
> $U_A=0.50\times9.8\times0.9=4.41$ J and $U_B=0.50\times9.8\times(-1.6)=-7.84$ J.  
> $K_B=K_A+U_A-U_B=0+4.41-(-7.84)=12.25$ J, as before.  
> Moving the zero shifts every $U$ by the same amount, so the *differences* are unchanged. A negative $U$ bar is drawn below the axis. $K$ can never be negative.

#### Why steepness does not change the final speed

Use vectors, with $y$ pointing up. Gravity is $\vec F=(0,-mg)$ and one small step along the track is $\Delta\vec r=(\Delta x,\Delta y)$:

$$
W_{\text{step}}=(0)(\Delta x)+(-mg)(\Delta y)=-mg\,\Delta y
$$

The horizontal part $\Delta x$ drops out. Add all the small steps and only the **total height change** remains. A steeper or wigglier track changes the route, but not this sum.

#### Same final speed, different travel time

Race two straight frictionless ramps, both 2.5 m high. From the incline unit, acceleration along a ramp is $a=g\sin\theta$. The length is $L=h/\sin\theta$, and from rest $t=v/a$.

| Ramp angle $\theta$ | Length | Acceleration | Final speed | Time |
| --- | --- | --- | --- | --- |
| 30° | 5.0 m | 4.9 m/s² | 7.0 m/s | 1.43 s |
| about 53° ($\sin\theta=0.8$) | 3.125 m | 7.84 m/s² | 7.0 m/s | 0.89 s |

Same speed, but the steep ramp wins by more than half a second. Curved tracks differ too: a track that dips steeply at first gains speed early, and a suitably shaped one can beat a shorter straight track.

Notice also that on the 30° ramp the normal force is $mg\cos30°$, which is less than $mg$. It still does zero work.

> [!question] Checkpoint 3  
> A classmate says, "Both carts finish at 7.0 m/s, so they arrive together." Which quantity is missing from the bar chart, and how would you find it?

> [!check]- Answer & Why  
> **Time** is missing. The bars compare two snapshots and contain no clock. Find the acceleration from the forces, then use kinematics. This is possible here because each straight ramp has a constant acceleration.

---

### Faded Example: Spring Launcher to Ramp

A spring with $k=160$ N/m is compressed 0.20 m against a 0.40 kg cart and released from rest. The cart leaves the spring on a level frictionless track, then climbs a frictionless 30° ramp.

Snapshots: **A** (spring compressed), **B** (on the level, spring relaxed), **C** (highest point). The system is cart + spring + Earth. Zero height is the level track.

> [!question] Fill in steps 1 to 4
>
| Snapshot | $K$ | $U_g$ | $U_s$ |
| --- | --- | --- | --- |
| A | 0 | 0 | **(1) ___ J** |
| B | 3.2 J? Explain: **(2)** ___ | 0 | 0 |
| C | 0 | $mgh_C$ | 0 |
>
> (3) Write the A-to-B equation and solve for $v_B$.  
> (4) Write the A-to-C equation and solve for $h_C$. Then find the distance travelled **along** the ramp.

> [!check]- Answer & Why  
> (1) $U_s=\tfrac12\times160\times0.20^2=3.2$ J.  
> (2) At B the spring is relaxed and the height is zero, so all 3.2 J must be in $K$.  
> (3) $3.2=\tfrac12\times0.40\times v_B^2$, so $v_B^2=16$ and $v_B=4.0$ m/s.  
> (4) $3.2=0.40\times9.8\times h_C$, so $h_C\approx0.82$ m. Along the ramp, $d=h_C/\sin30°\approx1.63$ m.  
> The angle affects the **distance along the ramp**, not the **height reached**. Mass does not cancel here because the spring energy contains no $m$.

> [!question] Fade further  
> The compression is doubled to 0.40 m. Without starting over, what happens to $U_s$, $v_B$ and $h_C$? Assume the ramp is long enough.

> [!check]- Answer & Why  
> $U_s$ becomes 4 times as large (12.8 J) because it depends on $x^2$. Since $K\propto v^2$, $v_B$ doubles to 8.0 m/s. Since $U_g\propto h$, $h_C$ becomes 4 times as large, about 3.27 m.

---

### Boundary Conditions & Failure Modes

**The rule:** $K_i+U_i=K_f+U_f$ holds only when no external or non-conservative force does net work. A **non-conservative** force is one whose work cannot be captured by a potential energy that depends only on position.

| Situation | Use the equation? | Reason |
| --- | --- | --- |
| Fixed frictionless track | Yes | Normal force is perpendicular to motion |
| Swing on a rope from a fixed point, no drag | Yes | Tension is perpendicular to motion |
| Kinetic friction or air drag acts while moving | No | These forces do work that $U$ does not include |
| Hand or motor pushes along the motion | No | An outside force does work |
| You need time | Not enough alone | Snapshots contain no clock |
| You need direction | Not enough alone | $v^2$ gives speed only |

**Impossible answers are information.** Could the 0.50 kg cart pass over a 3.0 m hill after starting from rest at 2.5 m? At the top, $U=14.7$ J, more than the 12.25 J available, so $K=-2.45$ J. Negative kinetic energy is impossible: the cart turns back before reaching the top.

On a track with several hills, check the **highest point on the way**, not just the destination.

When friction acts, you need more than this equation. That is the subject of the next unit.

---

### Exit Check (Unassisted Problem & Transfer)

Draw the bars before writing any equation.

> [!question] 1. Unassisted: the swing  
> A child sits on a swing with 2.0 m ropes. She is released from rest with the ropes at 60° from vertical. Neglect friction and drag, and treat her as a point. Find her speed (a) at the lowest point and (b) when the ropes are at 30° from vertical.

> [!check]- Answer & Why  
> Height above the lowest point is $h=L(1-\cos\theta)$: the pivot is $L$ above the bottom, and the seat hangs $L\cos\theta$ below the pivot.  
> At 60°, $h=1.0$ m. At 30°, $h\approx0.268$ m.  
> (a) $v=\sqrt{2\times9.8\times1.0}\approx4.4$ m/s.  
> (b) $v=\sqrt{2\times9.8\times(1.0-0.268)}\approx3.8$ m/s.  
> Tension does no work because it points along the rope, perpendicular to the velocity. Only the height change matters, even though the path is curved and the acceleration keeps changing. Mass cancels.

> [!question] 2. Novel case: a block falls onto a spring  
> A 0.50 kg block is dropped from rest above an upright ideal spring with $k=245$ N/m. The spring compresses at most 0.20 m. Assume no energy is lost at contact. (a) How far above the top of the relaxed spring was the block released? (b) How fast was it moving when it first touched the spring?

> [!check]- Answer & Why  
> Take zero height at the lowest point. There, $K=0$ and $U_g=0$, with $U_s=\tfrac12\times245\times0.20^2=4.9$ J.  
> (a) At release, $U_g=0.50\times9.8\times(h+0.20)$. Setting $4.9(h+0.20)=4.9$ gives $h=0.80$ m. The fall **includes the compression distance**.  
> (b) From release to first touch, the block drops 0.80 m and the spring is still relaxed: $v=\sqrt{2\times9.8\times0.80}\approx4.0$ m/s.

> [!question] 3. Transfer: connect to projectiles  
> From a balcony 7.5 m high, three balls are thrown at 7.0 m/s: one upward, one horizontally, one downward. (a) Compare their speeds just before hitting the ground. (b) For the horizontal throw, find the landing direction and flight time. (c) Explain why part (b) needs more than the bar chart.

> [!check]- Answer & Why  
> (a) All have $\tfrac12 mv_f^2=\tfrac12 m(7.0)^2+mg(7.5)$, so $v_f^2=49+147=196$ and $v_f=14$ m/s. Kinetic energy has no direction, so the launch angle does not enter.  
> (b) Horizontal velocity stays 7.0 m/s. By Pythagoras, the downward speed is $\sqrt{14^2-7^2}\approx12.1$ m/s. The direction is $\tan^{-1}(12.1/7.0)\approx60°$ below horizontal. From vertical motion, $t=12.1/9.8\approx1.24$ s.  
> (c) The chart gives only the speed. Direction and time came from "two motions, one clock".

**Gate to move on:** explain aloud why a steeper frictionless ramp gives the same final speed but a shorter time. If you cannot, revisit the dot product step for the speed, or the incline unit for the time.

---

### Retention Anchors

**Decision triggers**

- You are asked for a speed, height or spring compression by comparing two moments.
- Only gravity and ideal springs do net work.

**Invariant**

- $K+U_g+U_s$ is the same in both snapshots, when the condition above holds.

**Routine**

- System → force check → snapshots → zero height → bars → equation → sanity check.

**Error traps**

| Trap | Correction |
| --- | --- |
| "Steeper means faster at the bottom" | Only the height change sets the change in speed squared |
| "Same final speed means same time" | The chart has no clock |
| Using distance along the ramp as $h$ | $h$ is vertical |
| Forgetting compression in the fall distance | Measure both snapshots from one zero |
| Cancelling mass with a spring present | Cancel only if every term contains $m$ |
| Treating $K$ as a force or an arrow | Energy has no direction |

## Friction and the Full Energy Ledger

## Friction and the Full Energy Ledger

### Advance Organizer

**Goal:** Solve a problem in which something slides on a rough surface, and possibly gets pushed or driven, by keeping a complete energy ledger. The ledger should account for every joule (J, the unit of energy; $1\ \text{J} = 1\ \text{N}\cdot\text{m}$).

**Two quick refreshers:**

- **Friction (ch03.it02):** A sliding object feels kinetic friction $f_k = \mu_k N$, pointing opposite to the sliding. Here $N$ is the normal force and $\mu_k$ is the friction coefficient.
- **Bar charts (ch04.it04):** When only gravity and springs do work, we compare two snapshots with $K_i + U_i = K_f + U_f$. $K$ is kinetic energy and $U$ is stored (potential) energy.

**The problem:** That last equation silently assumes no friction and nobody pushing. Today we add three ledger entries so it works on rough surfaces and with pushers or motors:

1. **Thermal energy** from sliding, $E_{th} = f_k \times (\text{sliding distance})$
2. **External work** across the system boundary
3. **Total energy accounting**, which ties the entries into one balanced equation

**Use this procedure when** a scenario asks for a speed, distance, or height and involves sliding on a rough surface, a push or pull from something outside the objects, or both.

**Defaults used throughout:** $g = 9.8\ \text{m/s}^2$ and no air resistance.

---

> [!question] Entry Prediction  
> A 2.0 kg block slides at 6.0 m/s across a rough horizontal floor and comes to rest. Its kinetic energy goes from $\tfrac12(2.0)(6.0)^2 = 36\ \text{J}$ to $0$. The floor is level, so $U$ never changes.
>
> Try the old equation $K_i + U_i = K_f + U_f$ on this scenario. What goes wrong? Then predict: where did the 36 J go? (a) It was destroyed. (b) It went into the floor as stored push. (c) Something else.

> [!check]- Answer & Why  
> The old equation gives $36 + U = 0 + U$, which says $36 = 0$. That is impossible, so the equation is missing an entry, not wrong about nature.
>
> The 36 J is not destroyed. It becomes thermal energy, meaning the block and floor surfaces end up slightly warmer. You can feel this by rubbing your palms together hard. The *mechanical* energy ($K + U$) dropped, but the *total* energy did not. We now learn how to book the missing entry.

---

### Conceptual Why + Worked Example

#### Why friction "removes" mechanical energy

Treat force and displacement as arrows. The work done by a force is the force arrow projected onto the displacement arrow, $W = \vec F\cdot\vec d$. Kinetic friction points *opposite* to the block's motion, so the angle between the arrows is $180^\circ$ and the projection is negative:

$$
W_{\text{friction on block}} = f_k\, d \cos 180^\circ = -f_k\, d
$$

By the work–energy result, the block's kinetic energy falls by exactly $f_k d$. That is a statement about the block alone. The ledger asks the bigger question: where did that energy end up?

#### The three ledger entries

**1. Thermal energy.** Experiments with sliding and rubbing find that the surfaces warm. We book this as

$$
E_{th} = f_k \times s_{\text{slide}}
$$

where $s_{\text{slide}}$ is the distance the two surfaces slide *past each other*. $E_{th}$ is never negative. It is a bookkeeping entry for warmed surfaces, shared between block and floor in ways that depend on the materials. We never need to split it.

**2. External work.** Choose a **system**, meaning the objects whose energy you track. The **boundary** is the imaginary line around them. Anything outside that line, such as a person pushing, a motor, or a rope pulled by a winch, can transfer energy across it. We call that transfer $W_{ext} = F_\parallel\, d$ (force component along the displacement, times displacement). It is positive if the outside agent adds energy and negative if it takes energy out.

**3. Total accounting.** Put it together:

$$
\boxed{K_i + U_i + W_{ext} = K_f + U_f + E_{th}}
$$

Energy in, plus energy already there, equals energy at the end plus energy that went into heat.

> [!warning] Don't double count  
> Choose the system as **block + surface + Earth (+ spring if present)**. Gravity and spring forces are then handled by $U$, and friction is handled by $E_{th}$. Do **not** also write them as work terms. Only *outside* agents appear in $W_{ext}$.

```mermaid
flowchart LR
  OUT["Outside agent (pusher, motor)"] -->|"W_ext: + adds, - removes"| SYS
  subgraph SYS["System: block + surface + Earth + spring"]
    K["K: motion"]
    U["U: height, spring stretch"]
    TH["E_th: warmed surfaces"]
    K <-->|"gravity, spring"| U
    K -->|"sliding friction (one-way)"| TH
    U -->|"sliding friction (one-way)"| TH
  end
```

#### Anchor: the stopping block, fully booked

System: block + floor. Snapshots: *initial* (6.0 m/s) and *final* (at rest). No outside pusher, so $W_{ext} = 0$.

- $f_k = \mu_k N$. On a level floor, $N = mg$, so with $\mu_k = 0.30$: $f_k = 0.30 \times 2.0 \times 9.8 = 5.88\ \text{N}$.
- Ledger: $36 + 0 + 0 = 0 + 0 + 5.88\,s$, so $s = 36/5.88 = 6.12\ \text{m}$.

**Cross-check with Newton's second law ($\Sigma F = ma$):** $a = 5.88/2.0 = 2.94\ \text{m/s}^2$ (slowing), and $v^2 = 2as$ gives $s = 36/(2\times2.94) = 6.12\ \text{m}$. ✓ Two independent methods agree, and the ledger shows where all 36 J went.

> [!tip] Refuting the two misconceptions  
> **"Friction destroys energy."** No. The 36 J reappears as $E_{th}$, with warmer surfaces as evidence.  
> **"Energy is conserved only without friction."** No. The *total* always balances. Only the *mechanical* share ($K + U$) shrinks.

---

#### Full Worked Example: a pushed crate on a rough ramp

A 10 kg crate starts at rest at the bottom of a $30^\circ$ ramp that is 4.0 m long (measured along the slope). $\mu_k = 0.20$. A worker pushes with a constant 80 N force parallel to the slope. Find the crate's speed at the top.

**Step 1: System and snapshots.** The system is crate + ramp + Earth. *Initial:* at rest at the bottom. *Final:* at the top, moving. The worker is outside the boundary, so the worker's push is $W_{ext}$.  
*Why:* naming the boundary first tells us which forces become ledger entries and which stay as $U$.

**Step 2: Height gained.** Take the bottom as $U = 0$. $h = 4.0\sin30^\circ = 2.0\ \text{m}$, so $U_f = mgh = 10 \times 9.8 \times 2.0 = 196\ \text{J}$.  
*Why:* only height matters for gravity's stored energy, so we need the vertical part of the 4.0 m.

**Step 3: External work.** The push is parallel to the motion, so $W_{ext} = 80 \times 4.0 = 320\ \text{J}$.  
*Why:* the projection of force onto displacement is the whole force when the arrows align.

**Step 4: Thermal energy.** First, the normal force. It balances only the part of weight pressing *into* the slope: $N = mg\cos30^\circ = 98 \times 0.866 = 84.9\ \text{N}$. Then $f_k = 0.20 \times 84.9 = 16.97\ \text{N}$, and $E_{th} = 16.97 \times 4.0 = 67.9\ \text{J}$.  
*Why:* the crate slides 4.0 m relative to the ramp, so $s_{\text{slide}} = 4.0\ \text{m}$.

> [!warning] Normal force is not mg here  
> Using $N = mg = 98\ \text{N}$ would give $E_{th} = 78.4\ \text{J}$, which is about 15% too large. On a slope, $N = mg\cos\theta$.

**Step 5: Ledger.** $0 + 0 + 320 = K_f + 196 + 67.9$, so $K_f = 56.1\ \text{J}$.

**Step 6: Solve.** $\tfrac12(10)v^2 = 56.1$, so $v^2 = 11.22$ and $v = 3.35\ \text{m/s}$.

**Step 7: Cross-check with forces along the slope.** $\Sigma F = 80 - mg\sin30^\circ - f_k = 80 - 49 - 16.97 = 14.03\ \text{N}$, so $a = 1.403\ \text{m/s}^2$. Then $v^2 = 2(1.403)(4.0) = 11.22$. ✓

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 270" role="img" aria-label="(svg_diagram) Energy ledger for the pushed crate: 320 J in equals 196 J potential plus 67.9 J thermal plus 56.1 J kinetic">  
 <title>(svg_diagram) Energy ledger for the pushed crate</title>  
 <line x1="30" y1="220" x2="530" y2="220" stroke="currentColor" stroke-width="1.5" />  
 <rect x="70" y="60" width="90" height="160" fill="`#cfe3f7`" stroke="`#1f4e79`" stroke-width="1.5" />  
 <text x="115" y="145" text-anchor="middle" font-size="14" fill="#000">W_ext</text>  
 <text x="115" y="50" text-anchor="middle" font-size="14" fill="currentColor">320 J in</text>  
 <text x="245" y="150" text-anchor="middle" font-size="30" fill="currentColor">=</text>  
 <rect x="330" y="122" width="90" height="98" fill="`#d9ead3`" stroke="`#38761d`" stroke-width="1.5" />  
 <rect x="330" y="88" width="90" height="34" fill="`#f4cccc`" stroke="`#990000`" stroke-width="1.5" />  
 <rect x="330" y="60" width="90" height="28" fill="`#fff2cc`" stroke="`#7f6000`" stroke-width="1.5" />  
 <text x="430" y="76" font-size="14" fill="currentColor">K_f = 56.1 J</text>  
 <text x="430" y="109" font-size="14" fill="currentColor">E_th = 67.9 J</text>  
 <text x="430" y="175" font-size="14" fill="currentColor">U_f = 196 J</text>  
 <text x="115" y="245" text-anchor="middle" font-size="13" fill="currentColor">Energy put in</text>  
 <text x="375" y="245" text-anchor="middle" font-size="13" fill="currentColor">Where it ended up</text>  
</svg>

The left bar equals the right bar, so every joule is accounted for.

---

### Faded Example

A 3.0 kg box is released from rest at the top of a $30^\circ$ ramp that is 5.0 m long. $\mu_k = 0.25$ on both the ramp and the horizontal floor at the bottom (the box transitions smoothly onto the floor). Nobody pushes the box.

> [!question] Part (a): speed at the bottom of the ramp  
> **Step 1.** System: box + ramp + Earth. $W_{ext} = $ ___ (why?).  
> **Step 2.** Take the bottom as $U = 0$. $h = 5.0\sin30^\circ = $ ___ m, so $U_i = mgh = $ ___ J.  
> **Step 3.** $N = mg\cos30^\circ = $ ___ N, so $f_k = $ ___ N, and $E_{th} = f_k \times $ ___ $=$ ___ J.  
> **Step 4.** Ledger: $0 + U_i + W_{ext} = K_f + 0 + E_{th}$, so $K_f = $ ___ J, and $v = $ ___ m/s.

> [!check]- Answer & Why (a)  
> **Step 1:** $W_{ext} = 0$, because nothing outside the system pushes. Gravity and friction are already handled by $U$ and $E_{th}$.  
> **Step 2:** $h = 2.5\ \text{m}$, and $U_i = 3.0 \times 9.8 \times 2.5 = 73.5\ \text{J}$.  
> **Step 3:** $N = 29.4 \times 0.866 = 25.46\ \text{N}$ (not 29.4), $f_k = 6.37\ \text{N}$, and $E_{th} = 6.37 \times 5.0 = 31.8\ \text{J}$.  
> **Step 4:** $K_f = 73.5 - 31.8 = 41.7\ \text{J}$. Then $v^2 = 2(41.7)/3.0 = 27.8$, so $v \approx 5.27\ \text{m/s}$.
>
> *Why:* Of the 73.5 J of stored energy that was released, about 43% (31.8 J) became heat, and the rest became motion. Cross-check: $a = g(\sin30^\circ - \mu_k\cos30^\circ) = 9.8(0.5 - 0.2165) = 2.78\ \text{m/s}^2$, and $v^2 = 2(2.78)(5.0) = 27.8$. ✓

> [!question] Part (b): how far does the box slide along the floor before stopping?  
> Start with the box at the bottom, moving at 5.27 m/s. Write the new snapshots yourself: initial *K* = ___ J, final *K* = ___ J. On the floor, $N = $ ___ N, so $f_k = $ ___ N. Then $s = $ ___ m.

> [!check]- Answer & Why (b)  
> Initial $K = 41.7\ \text{J}$ (carried over from part (a)), and final $K = 0$. On the level floor $N = mg = 29.4\ \text{N}$, so $f_k = 0.25 \times 29.4 = 7.35\ \text{N}$ (larger than on the ramp, because $N$ is larger without the tilt). The ledger gives $41.7 = 7.35\,s$, so $s \approx 5.67\ \text{m}$.
>
> *Why:* The 73.5 J of stored energy ended up entirely as heat: 31.8 J on the ramp and 41.7 J on the floor, a total of 73.5 J. ✓ Starting from rest at height, with no outside pusher, all the initial energy has to end up as heat once the box stops.

---

### Boundary Conditions & Failure Modes

The thermal entry $E_{th} = f_k \times s_{\text{slide}}$ is a model, and it has limits.

| Situation | Does $f_k \times s$ give the thermal energy? | Why |
| --- | --- | --- |
| Block sliding on a fixed surface, constant $f_k$ | **Yes** | The standard case. |
| Surfaces in contact but **not slipping** | **No thermal term** | Static friction can push on an object, but the contact point does not slide, so this contact generates no $E_{th}$. |
| Block on a *moving* surface (like a conveyor belt) | Use **relative** sliding distance | Heat depends on how far the surfaces slide *past each other*, not on the distance measured from the ground. |
| Drag that depends on speed (air, water) | **No** | The formula needs a constant $f_k$. Speed-dependent drag needs a different approach, such as stepping through time. |
| Path goes out and back | Use **total path length** | $s_{\text{slide}}$ adds up all the sliding, not just net displacement. |

> [!question] Boundary check  
> (a) A block slides 2.0 m to the right across a rough floor, then is pushed so it slides 2.0 m back to its starting point. Its net displacement is 0. Is $E_{th}$ zero? (b) A box rides on the bed of a truck without slipping while the truck speeds up. Static friction pushes the box forward. Does that contact produce thermal energy?

> [!check]- Answer & Why  
> (a) **No, $E_{th}$ is not zero.** The block slid 4.0 m in total, so $E_{th} = f_k \times 4.0$. Friction does not return energy on the way back, because it always opposes the current motion. That is why we call it path-dependent: the thermal bill grows with the total sliding.
>
> (b) **No.** The box and truck bed do not slide past each other, so $s_{\text{slide}} = 0$ for that contact. Static friction does move energy into the box's $K$, but that is $W_{ext}$ from the truck, not a heat entry.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A 4.0 kg crate starts at rest on a level floor with $\mu_k = 0.40$. A person pushes it with a constant horizontal 30 N force for 5.0 m. Using the ledger, find the crate's speed at the end of the push. Then confirm your answer with $\Sigma F = ma$.

> [!check]- Answer & Why  
> System: crate + floor. Level floor, so $U$ doesn't change, and the person is outside, so $W_{ext} = 30 \times 5.0 = 150\ \text{J}$. $N = mg = 39.2\ \text{N}$, so $f_k = 0.40 \times 39.2 = 15.68\ \text{N}$ and $E_{th} = 15.68 \times 5.0 = 78.4\ \text{J}$.
>
> Ledger: $0 + 0 + 150 = K_f + 0 + 78.4$, so $K_f = 71.6\ \text{J}$. Then $v^2 = 2(71.6)/4.0 = 35.8$, so $v \approx 5.98\ \text{m/s}$.
>
> Check: $\Sigma F = 30 - 15.68 = 14.32\ \text{N}$, so $a = 3.58\ \text{m/s}^2$ and $v^2 = 2(3.58)(5.0) = 35.8$. ✓
>
> *Why:* The person put in 150 J. About half (78.4 J) became heat, and the rest (71.6 J) became motion.

> [!question] Transfer: a new setting  
> A 0.50 kg block slides along a rough horizontal track with $\mu_k = 0.20$ and runs into a horizontal spring (stiffness $k = 200\ \text{N/m}$, relaxed length at the point of contact). The block compresses the spring by 0.10 m and stops momentarily. The track is rough for the entire 0.10 m of compression. Recall that a spring stores $U = \tfrac12 kx^2$. Find the block's speed at the moment it touched the spring.

> [!check]- Answer & Why  
> System: block + track + spring. No outside agent, so $W_{ext} = 0$. Snapshots: *initial* at first touch (spring relaxed, so $U_i = 0$, $K_i$ unknown), and *final* at maximum compression ($K_f = 0$, $U_f = \tfrac12(200)(0.10)^2 = 1.0\ \text{J}$).
>
> Friction: $f_k = 0.20 \times 0.50 \times 9.8 = 0.98\ \text{N}$, and $E_{th} = 0.98 \times 0.10 = 0.098\ \text{J}$.
>
> Ledger: $K_i + 0 + 0 = 0 + 1.0 + 0.098$, so $K_i = 1.098\ \text{J}$. Then $v^2 = 2(1.098)/0.50 = 4.39$, so $v \approx 2.10\ \text{m/s}$.
>
> *Why:* Without friction the answer would be $v = \sqrt{2(1.0)/0.50} = 2.0\ \text{m/s}$. The extra 0.10 m/s makes up for the energy lost to heat. Same procedure, new context: system, snapshots, then the three ledger entries.

---

### Retention Anchors

**Decision triggers**

- Rough surface with sliding → add $E_{th} = f_k \times s_{\text{slide}}$ on the *right* side of the ledger.
- Pusher, motor, or rope from outside the system → add $W_{ext}$ on the *left* side.
- Smooth surface and no outside agent → the ledger collapses to $K_i + U_i = K_f + U_f$.

**Invariants**

- Total energy is always conserved. Only the *mechanical* share ($K + U$) can shrink.
- $E_{th} \ge 0$. Heat can't be negative.
- Every entry is in joules. A quick unit check ($\text{N} \cdot \text{m} = \text{J}$) catches mistakes.
- A ledger answer should match what $\Sigma F = ma$ gives. If they disagree, one of them has an error.

**Common error traps**

- Using $N = mg$ on a slope (it's $mg\cos\theta$).
- Counting friction as *both* work and heat.
- Forgetting that the thermal term uses *sliding* distance, not net displacement.
- Treating a push as a "stored force" in the crate. A force isn't stored. Work is energy transferred across the boundary, and it shows up in $K$, $U$, or $E_{th}$.

**Next:** ch04.it06 asks how *fast* energy is being delivered and how much of it ends up useful.

## Power and Efficiency

## Power and Efficiency

### Advance Organizer

**Where you are:** Chapter 4, Work and Energy Conservation. You can already track **how much** energy moves. This unit adds **how fast** it moves, which you need when choosing a motor.

**Two refreshers:**

- **Rate of change as slope:** on a graph of a quantity against time, the steepness (rise ÷ run) tells you how fast the quantity is changing.
- **Full energy ledger:** every joule that enters a process must be accounted for, including joules that friction turns into thermal energy (warming).

**One link back:** work is energy transferred by a force along a displacement, $W = Fd\cos\theta$, where $\theta$ is the angle between the force and the motion.

**Problem solved here:** "What motor do I need to lift this load, or drive this cart, at this speed, given that the motor wastes some energy?"

Throughout, $g = 9.8\ \text{m/s}^2$ and cables are ideal (massless and unstretchable).

> [!question] Entry Prediction  
> Two winches (motor-driven drums that wind in a cable) each lift a 20 kg crate 3.0 m at steady speed. Winch A takes 4.0 s. Winch B takes 12 s.
>
> 1. Which winch does more work on its crate?
> 2. What, if anything, is three times bigger for A?
>
> Commit to both answers before opening.

> [!check]- Answer & Why
>
> 1. **Neither.** Both crates gain the same gravitational energy: $mgh = 20 \times 9.8 \times 3.0 = 588\ \text{J}$.
> 2. **The rate of energy transfer.** A moves those 588 J in one third of the time, so it moves three times as many joules each second.
>
> Speed changes how quickly the bill is paid. The total bill for this lift stays the same.

### Concrete-to-Abstract Model

#### Step 1: Watch the joules arrive

| Time (s) | 0 | 2 | 4 | 6 | 8 | 10 | 12 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Energy delivered by A (J) | 0 | 294 | 588 | done | done | done | done |
| Energy delivered by B (J) | 0 | 98 | 196 | 294 | 392 | 490 | 588 |

On an energy–time graph, both would be straight lines while lifting. A's line is steeper:

- A: $588\ \text{J} \div 4.0\ \text{s} = 147\ \text{J/s}$
- B: $588\ \text{J} \div 12\ \text{s} = 49\ \text{J/s}$

That slope has a name. **Power** is the rate of energy transfer:

$$
P_{\text{avg}} = \frac{\Delta E}{\Delta t}
$$

Its unit is the **watt**: $1\ \text{W} = 1\ \text{J/s}$. A **kilowatt** (kW) is 1000 W.

So A delivers 147 W and B delivers 49 W. Going the other way, the area under a power–time graph gives the energy transferred.

#### Step 2: The same answer from force and speed

Winch A raises the crate at $3.0 \div 4.0 = 0.75\ \text{m/s}$. The velocity is constant, so the net force is zero and the cable pulls with $T = mg = 196\ \text{N}$.

Multiply force by speed:

$$
196\ \text{N} \times 0.75\ \text{m/s} = 147\ \text{W}
$$

This matches the slope, and here is why. In a tiny time $\Delta t$, a force does work $\Delta W = F\,\Delta x \cos\theta$. Divide both sides by $\Delta t$:

$$
\frac{\Delta W}{\Delta t} = F \cos\theta \,\frac{\Delta x}{\Delta t}
$$

Shrink $\Delta t$ toward zero, and $\Delta x / \Delta t$ becomes the velocity at that instant:

$$
P = \vec F \cdot \vec v = Fv\cos\theta
$$

This is the dot product you know: **only the part of the force along the motion counts.**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 215" width="100%" style="max-width:480px" role="img" aria-label="Force at an angle to velocity (svg_diagram)">  
<text x="240" y="20" text-anchor="middle" font-size="14" fill="currentColor">Only the part of F along v transfers energy (svg_diagram)</text>  
<line x1="30" y1="175" x2="450" y2="175" stroke="currentColor" stroke-width="1" />  
<rect x="60" y="125" width="80" height="50" fill="none" stroke="currentColor" stroke-width="2" />  
<text x="100" y="155" text-anchor="middle" font-size="13" fill="currentColor">sled</text>  
<line x1="140" y1="150" x2="311" y2="64.5" stroke="currentColor" stroke-width="3" />  
<polygon points="320,60 311.5,69.9 307.1,60.9" fill="currentColor" />  
<text x="205" y="98" font-size="13" fill="currentColor">F (rope)</text>  
<line x1="140" y1="150" x2="310" y2="150" stroke="currentColor" stroke-width="3" />  
<polygon points="320,150 308,145 308,155" fill="currentColor" />  
<text x="220" y="168" font-size="13" fill="currentColor">F cos θ</text>  
<line x1="320" y1="60" x2="320" y2="150" stroke="currentColor" stroke-width="1.5" stroke-dasharray="5 4" />  
<text x="330" y="108" font-size="13" fill="currentColor">F sin θ: no power</text>  
<path d="M170,150 A30,30 0 0,0 166.8,136.6" fill="none" stroke="currentColor" />  
<text x="176" y="145" font-size="12" fill="currentColor">θ</text>  
<line x1="140" y1="195" x2="250" y2="195" stroke="currentColor" stroke-width="3" />  
<polygon points="260,195 248,190 248,200" fill="currentColor" />  
<text x="270" y="200" font-size="13" fill="currentColor">v (motion)</text>  
</svg>

| Force compared with velocity | Sign of $P$ | Meaning |
| --- | --- | --- |
| Has a part along $\vec v$ | positive | force is feeding energy to the object |
| Perpendicular to $\vec v$ | zero | force transfers no energy at that instant |
| Has a part against $\vec v$ | negative | force is taking energy from the object |

Units check: $\text{N} \times \text{m/s} = \text{J/s} = \text{W}$.

#### Step 3: Real motors waste some

Suppose winch A draws 245 J of electrical energy each second but gives the crate only 147 J each second. The other 98 J warms the motor and gears.

```mermaid
flowchart LR
    S["Electrical supply<br/>245 W in"] --> M["Motor and gears"]
    M -->|"147 W useful"| U["Crate's gravitational energy"]
    M -->|"98 W wasted"| T["Thermal energy in motor and gears"]
```

**Efficiency**, written $\eta$ (the Greek letter "eta"), is the fraction of the input that does the job you wanted:

$$
\eta = \frac{\text{useful output energy}}{\text{total input energy}} = \frac{P_{\text{useful}}}{P_{\text{in}}}
$$

Here $\eta = 147/245 = 0.60$, or 60%. It has no unit and cannot exceed 1, because the ledger forbids getting out more than you put in.

To find what you must supply, **divide** by the efficiency:

$$
P_{\text{in}} = \frac{P_{\text{useful}}}{\eta}
$$

The input is always at least as large as the useful output.

### Worked -> Faded Practice + Misconception Repair

#### Worked Example 1: Driving up a ramp

A 300 kg electric cart climbs a straight ramp at a steady 2.0 m/s. The ramp angle has $\sin\theta = 0.10$. Resistive forces (axles, tyres, air) total 66 N against the motion. The motor and drive system are 80% efficient. Find the electrical input power.

Choose **up the ramp** as positive. The forces along the ramp are:

- the forward **drive force** $F$ (the ground pushes the cart forward as the motor turns the wheels),
- the weight component $mg\sin\theta$, down the ramp,
- the resistance, down the ramp.

The normal force is perpendicular to the motion, so it delivers no power.

| Step | Calculation | Why |
| --- | --- | --- |
| 1. Force balance | $F - mg\sin\theta - 66 = 0$ | Steady velocity means zero acceleration |
| 2. Drive force | $F = 300(9.8)(0.10) + 66 = 360\ \text{N}$ | The motor must match both backward forces |
| 3. Useful power | $P_{\text{useful}} = 360 \times 2.0 = 720\ \text{W}$ | $F$ is along $v$, so $\cos 0^\circ = 1$ |
| 4. Include losses | $P_{\text{in}} = 720 / 0.80 = 900\ \text{W}$ | Only 80% of the input reaches the wheels |

**Ledger check, per second:**

| Destination | Joules each second |
| --- | --- |
| Gravitational energy: $294\ \text{N} \times 2.0\ \text{m/s}$ | 588 |
| Warming caused by resistance: $66\ \text{N} \times 2.0\ \text{m/s}$ | 132 |
| Warming in motor and drive: $900 - 720$ | 180 |
| **Total input** | **900** |

Here "useful" means mechanical output at the wheels. Always state what you count as useful, since changing that choice changes the efficiency.

#### Faded Example: Your turn

> [!question] Lift with rail friction  
> A motor raises a 500 kg elevator car at a steady 1.5 m/s. The guide rails exert 600 N of friction. The motor system is 75% efficient. There is no counterweight.
>
> **Step 1 (done for you):** up is positive, and steady velocity gives $T - mg - f = 0$.
>
> **Step 2:** find the cable tension $T$.  
> **Step 3:** find the useful power, counted as the power delivered by the cable.  
> **Step 4:** find the electrical input power.

> [!check]- Answer & Why  
> **Step 2:** $T = 500(9.8) + 600 = 5500\ \text{N}$. Friction acts downward because the car moves upward, so the cable must overcome it as well as the weight.
>
> **Step 3:** $P_{\text{useful}} = Tv = 5500 \times 1.5 = 8250\ \text{W}$.
>
> **Step 4:** $P_{\text{in}} = 8250 / 0.75 = 11\,000\ \text{W} = 11\ \text{kW}$. Multiplying by 0.75 would give less input than output, which is impossible.

#### Worked Example 2: When the speed changes

Now the 20 kg crate starts from rest and accelerates upward at $0.50\ \text{m/s}^2$ for 4.0 s. Ignore motor losses and look only at the cable.

1. **Tension:** $T - mg = ma$, so $T = 20(9.8 + 0.50) = 206\ \text{N}$. The cable now exceeds the weight because the crate is speeding up.
2. **Speed:** $v = v_0 + at$, giving 1.0 m/s at 2 s and 2.0 m/s at 4 s.
3. **Power at an instant:** $P = Tv$ gives 206 W at 2 s and **412 W** at 4 s.
4. **Average power:** the rise is $\tfrac12(0.50)(4.0)^2 = 4.0\ \text{m}$, so $W = 206 \times 4.0 = 824\ \text{J}$. Then $P_{\text{avg}} = 824/4.0 = $ **206 W**.

A motor chosen using only the 206 W average would fall short near the end, where 412 W is needed. $P = \vec F\cdot\vec v$ describes **one instant**. Average power is **total energy ÷ total time**.

#### Misconception Repair

**"Power and energy are the same thing."**  
Watts describe **how fast** joules move. A 100 W lamp running for 10 h uses $100 \times 36\,000 = 3.6$ million J. A 1000 W heater running for 1 h uses $1000 \times 3600 = 3.6$ million J. The energy is equal, while the power differs tenfold. (Electricity bills call this amount 1 kilowatt-hour, which is a unit of energy.)

**"A more powerful motor does more work on the same lift."**  
For the same crate raised the same height, starting and ending at rest, with no friction on the load, the work is $mgh$. The more powerful motor can do it in **less time**. Its rating is the most it is designed to deliver, and a light or slow job may use only part of that.

**A related force trap:** "The cable must pull harder than the weight to keep the crate moving up." At constant velocity, $T = mg$ for a freely hanging crate. Extra pull is needed to **speed it up**, or to overcome friction if there is any.

### Exit Check (Production & Transfer)

Work unaided. Write your reasoning before opening each answer.

> [!question] 1. Explain the cause  
> A classmate says, "Motor B has twice the power rating of motor A, so B does twice the work raising the same load to the same floor." Correct this in two or three sentences. State what can differ.

> [!check]- Answer & Why  
> Both motors give the load the same gain in gravitational energy, $mgh$, so with no friction and the same start and end speeds, they do the same work on it. B can transfer that energy at up to twice the rate, so at full power it can finish in about half the time. The electrical energy each one draws depends on its **efficiency**, which the power rating alone does not tell you.

> [!question] 2. New setting: a water pump  
> A pump raises 5.0 kg of water every second through a height of 12 m. It is 65% efficient. Ignore the kinetic energy of the water. Find (a) the input power and (b) the input energy used in 10 minutes.

> [!check]- Answer & Why  
> **(a)** Each second the water gains $mgh = 5.0(9.8)(12) = 588\ \text{J}$, so $P_{\text{useful}} = 588\ \text{W}$. Then $P_{\text{in}} = 588/0.65 \approx 905\ \text{W}$.
>
> **(b)** $E_{\text{in}} = P_{\text{in}}\,\Delta t \approx 905 \times 600 \approx 5.4 \times 10^5\ \text{J}$.
>
> No single object is being tracked here. The definition of power as energy per time handles a steady flow directly.

> [!question] 3. Build the model: faster driving  
> A car drives on a level road at steady speed. The resisting force in newtons is $200 + 0.40v^2$, with $v$ in m/s. The first term is a constant resistance and the second is air drag. The drive system is 80% efficient.
>
> (a) Find the input power at 15 m/s and at 30 m/s.  
> (b) Find the input energy needed to travel 1.0 km at each speed.  
> (c) Explain why the two ratios differ.

> [!check]- Answer & Why  
> Steady velocity means the drive force equals the resisting force.
>
| Speed | Drive force | Useful power | Input power | Input energy for 1.0 km |
| --- | --- | --- | --- | --- |
| 15 m/s | 290 N | 4350 W | about 5.4 kW | about 360 kJ |
| 30 m/s | 560 N | 16 800 W | 21 kW | 700 kJ |
>
> Input energy is $F \times d / \eta$.
>
> **(c)** Power rises about 3.9 times because **both** the force and the speed increase: $P = Fv$. Energy per kilometre rises only about 1.9 times, the same factor as the force, because the faster car spends half as long covering that distance.

### Retention Anchors

**Core primitives**

| Idea | Relation | Plain meaning |
| --- | --- | --- |
| Average power | $P_{\text{avg}} = \Delta E/\Delta t$ | joules moved per second, over an interval |
| Instantaneous power | $P = \vec F\cdot\vec v$ | rate at which one particular force transfers energy now |
| Efficiency | $\eta = P_{\text{useful}}/P_{\text{in}}$ | fraction of the input that does the wanted job |

**Causal chain for motor problems**

Draw the forces → use $\Sigma F = ma$ to find the motor-driven force → multiply by the speed along that force → divide by $\eta$.

**Boundary conditions**

- $\vec F\cdot\vec v$ is instantaneous. It equals the average only if it stays constant over the interval.
- For changing power, use total energy ÷ total time for the average, and check the **peak** when sizing a motor.
- $P_{\text{useful}} = mgv$ applies to a vertical lift at **constant speed** with no friction. Acceleration or friction changes the required force.
- Real efficiency can change with load and speed. Treat a single value of $\eta$ as valid only for the stated operating condition.

## Which Tool: Forces or Energy?

## Which Tool: Forces or Energy?

### Advance Organizer

**Goal.** Given a mechanics scenario you have never seen, you will decide *before calculating* which principle applies, check that its conditions hold, and then chain two principles together when one is not enough. Your showcase problem is a cart on a roller-coaster loop.

**Two quick refreshers.**

- *Circular-Motion Dynamics (ch03.it04):* "centripetal force" is not a new force. It is the sum of the real forces along the inward (radial) axis, and that sum equals $m v^2/r$.
- *Friction and the Full Energy Ledger (ch04.it05):* when friction acts, the energy books must include thermal energy ($f_k \times$ sliding distance) and any external work.

**When this procedure applies.** Use it whenever a problem could plausibly be attacked with more than one tool. That is nearly every problem in this chapter and every problem you will meet from here on.

**Two new ideas in this unit.**

1. **Cue-based model selection:** reading the *wording* and *givens* of a problem to name the right principle and check its conditions first.
2. **Chaining energy with a radial force equation:** using a force equation at one point to get a speed, then using energy to connect that speed to another point.

---

> [!question] Entry Prediction  
> A frictionless cart is released from rest on a track that leads into a vertical circular loop of radius $r$. A student argues: "To get over the top, the cart only needs to *just reach* the top, where its speed is zero. The top is at height $2r$, so releasing it from $h = 2r$ is enough."
>
> Predict: does the cart make it around the loop if released from exactly $h = 2r$? If not, where does it go wrong?

> [!check]- Answer & Why  
> **No.** Released from $h = 2r$, the cart would arrive at the top with $K = 0$. That is energy-consistent, but it ignores what the *track* needs. A cart on the inside of a loop is held to the circle only because the track pushes it inward. A cart with nearly zero speed at the top cannot follow a circle of radius $r$: gravity alone would accelerate it straight down faster than the circle curves, so it would leave the track before reaching the top. The correct release height is $h = 2.5\,r$, which you will derive below. The student used energy, a valid tool, but skipped the force condition that sets the minimum speed.

---

### Conceptual Why + Worked Example

#### Why two tools exist, and what each one can and cannot do

|  | **Forces:** $\Sigma\vec F = m\vec a$ | **Energy:** $K_i + U_i = K_f + U_f$ |
| --- | --- | --- |
| **Describes** | One *instant* | A change between *two snapshots* |
| **Gives you** | Forces, acceleration | Speed, height, spring compression |
| **Conditions** | Inertial frame; point-particle model | Only conservative forces do work (gravity, spring). Other forces, such as a frictionless track's normal force, must be perpendicular to the motion so they do zero work. |
| **Weakness** | Along a curved track the force changes size and direction every instant, so the acceleration is never constant and you cannot use it to link two far-apart points | It cannot tell you any force. Energy bookkeeping has no entry for $N$ or $T$. |

The weaknesses are complementary. That is why the powerful move is to **chain** them: a force equation at one point can give a speed, and energy can carry that speed to another point.

The normal force does zero work on a frictionless track because work is force $\times$ displacement *parallel to the force* (the dot product as a projection). The normal force points perpendicular to the surface. The displacement is along the surface. The projection of one onto the other is zero.

#### The selection procedure

```mermaid
flowchart TD
  A["Read the problem: what is asked and what is given?"] --> W{"Limit phrase present: minimum, just barely, loses contact, stays taut?"}
  W -- Yes --> X["Convert phrase to N = 0 or T = 0. Write the radial equation at that point. Solve for the speed there."]
  X --> Y["Link that speed to the start or end with energy"]
  W -- No --> B{"Asks for a force or acceleration at one instant?"}
  B -- Yes --> F["Forces: radial and tangential ΣF = ma at that point. If speed is unknown, get it from energy first."]
  B -- No --> C{"Asks for speed, height or compression between two positions?"}
  C -- Yes --> D{"Do only gravity and springs do work? Other forces perpendicular to motion?"}
  D -- Yes --> E["Energy: K_i + U_i = K_f + U_f"]
  D -- No --> G["Energy ledger: add thermal energy and external work"]
  C -- No --> H["Re-read the problem and redraw the situation"]
```

#### Worked example: minimum release height for a loop

**Problem.** A frictionless cart of mass $m = 2.0\ \text{kg}$ is released from rest at height $h$ above the bottom of a vertical loop of radius $r = 5.0\ \text{m}$. Find the smallest $h$ for which the cart stays on the track all the way round.

**Step 1: Name the cue.** "Smallest $h$ for which it *stays on the track*" is a limit phrase. Staying on the track means the track still pushes on the cart, so the limiting case is the track pushing with zero force: $N = 0$.

**Step 2: Check the conditions.** The track is frictionless, so only gravity does work. $N$ is perpendicular to the motion, so it does zero work. Energy is allowed between any two points. The radial force equation holds at an instant at any point on the circle.

**Step 3: Force equation at the top.** Take the radial axis pointing toward the centre. At the top, the centre is *below* the cart, so "inward" means down. The cart is inside the loop, so the track is above it and pushes it *down*. Weight also points down. Both forces point inward:

$$
mg + N = \frac{m v_{top}^2}{r}
$$

The track can only push, so $N \ge 0$. The smallest speed corresponds to $N = 0$:

$$
mg = \frac{m v_{top}^2}{r} \;\Rightarrow\; v_{top}^2 = g r = (9.8)(5.0) = 49\ \text{m}^2/\text{s}^2, \quad v_{top} = 7.0\ \text{m/s}
$$

The mass cancelled. The minimum speed at the top is **not zero**. It is $\sqrt{gr}$.

**Step 4: Energy from release to the top.** Choose $U = 0$ at the bottom of the loop. Release: $K_i = 0$, $U_i = mgh$. Top (height $2r$): $K_f = \tfrac12 m v_{top}^2$, $U_f = mg(2r)$.

$$
mgh = mg(2r) + \tfrac12 m v_{top}^2 \;\Rightarrow\; h = 2r + \frac{v_{top}^2}{2g}
$$

$$
h = 10 + \frac{49}{19.6} = 10 + 2.5 = 12.5\ \text{m} = 2.5\,r
$$

**Step 5: Check.** Units: metres. Sensible: $h > 2r$, so there is leftover kinetic energy at the top, as required.

**Step 6: Chain the other way (energy to force).** What does the track push with at the *bottom*? Energy first: $mgh = \tfrac12 m v_b^2 \Rightarrow v_b^2 = 2gh = 2(9.8)(12.5) = 245\ \text{m}^2/\text{s}^2$. At the bottom, inward is *up*, and $N$ points up while $mg$ points down:

$$
N - mg = \frac{m v_b^2}{r} \;\Rightarrow\; N = m\left(g + \frac{v_b^2}{r}\right) = 2.0\,(9.8 + 49) \approx 118\ \text{N}
$$

That is $6mg$, since $mg = 19.6$ N. The normal force is **not** equal to $mg$ here, because the cart is accelerating inward.

(svg_diagram) The two force pictures, side by side. Note that "inward" flips direction between top and bottom:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 440 310" width="440" height="310" role="img" aria-label="(svg_diagram) Free-body forces on a cart at the top and bottom of a vertical loop">  
 <title>(svg_diagram) Forces at the top and bottom of the loop; inward direction flips</title>  
 <g fill="none" stroke="currentColor" stroke-width="2">  
 <circle cx="220" cy="155" r="90" />  
 <line x1="220" y1="155" x2="220" y2="155" stroke-width="4" />  
 </g>  
 <text x="228" y="160" font-size="12" fill="currentColor">centre</text>  
   
 <circle cx="220" cy="65" r="6" fill="currentColor" />  
 <g stroke="currentColor" stroke-width="2" fill="none" marker-end="url(#ah)">  
 <line x1="208" y1="65" x2="208" y2="105" />  
 <line x1="232" y1="65" x2="232" y2="105" />  
 </g>  
 <text x="120" y="50" font-size="13" fill="currentColor">Top: N and mg both point down (inward)</text>  
 <text x="150" y="122" font-size="12" fill="currentColor">N</text>  
 <text x="240" y="122" font-size="12" fill="currentColor">mg</text>  
   
 <circle cx="220" cy="245" r="6" fill="currentColor" />  
 <g stroke="currentColor" stroke-width="2" fill="none" marker-end="url(#ah)">  
 <line x1="208" y1="245" x2="208" y2="190" />  
 <line x1="232" y1="245" x2="232" y2="285" />  
 </g>  
 <text x="150" y="212" font-size="12" fill="currentColor">N (larger)</text>  
 <text x="240" y="275" font-size="12" fill="currentColor">mg</text>  
 <text x="110" y="302" font-size="13" fill="currentColor">Bottom: N up (inward) exceeds mg down</text>  
</svg>

---

### Faded Example

**Problem.** A small ball of mass $0.50\ \text{kg}$ is swung on a light string of length $0.80\ \text{m}$ in a *vertical* circle. What is the smallest speed it can have at the *bottom* so that the string stays taut all the way round? The first steps are done for you. Fill in the rest.

**Step 1 (given).** Cue: "smallest speed … string stays taut" is a limit phrase. The limiting case is $T = 0$ at the *top*, because that is where the string is least needed to hold the ball in the circle.

**Step 2 (given).** Conditions: gravity is the only force that does work (tension is along the string, perpendicular to the ball's motion), so energy is allowed.

**Step 3 (your turn).** Write the radial equation at the top with $T = 0$ and solve for $v_{top}^2$ in terms of $g$ and $r$.

**Step 4 (your turn).** Write the energy equation from the bottom to the top, with $U = 0$ at the bottom, and solve for $v_{bottom}^2$.

**Step 5 (your turn).** Substitute numbers and give $v_{bottom}$. Check the units.

> [!question] Faded Example: attempt Steps 3 to 5 before opening the key  
> What is $v_{bottom}$? What is the ratio $v_{bottom}^2 / (g r)$?

> [!check]- Answer & Why  
> **Step 3.** At the top, inward is down; both tension and weight point down: $T + mg = m v_{top}^2/r$. With $T = 0$: $v_{top}^2 = g r$.
>
> **Step 4.** $\tfrac12 m v_b^2 = \tfrac12 m v_{top}^2 + mg(2r)$. Cancel $m$ and multiply by 2: $v_b^2 = v_{top}^2 + 4gr = gr + 4gr = 5gr$.
>
> **Step 5.** $v_b^2 = 5(9.8)(0.80) = 39.2\ \text{m}^2/\text{s}^2$, so $v_b = \sqrt{39.2} \approx 6.3\ \text{m/s}$. The ratio is $5$.
>
> **Why this is right:** the force equation supplied the *condition* ($v_{top}^2 = gr$), and energy carried that speed down to the bottom. The same ratio, $v_b^2 = 5gr$, applies to any vertical circle with a string, regardless of mass.

---

### Boundary Conditions & Failure Modes

**The "equation passport" idea.** Having the right letters in an equation does not make it applicable. Before using any equation, state its conditions.

| Equation | Condition | Fails on the loop because… |
| --- | --- | --- |
| $v^2 = v_0^2 + 2a\Delta x$ | Acceleration is *constant* | On a circle, the acceleration's direction changes every instant, and on a loop its size changes too |
| $mgh$ as potential energy | $g$ is effectively constant (near Earth's surface) | Holds here; fine for a loop of a few metres |
| $K_i + U_i = K_f + U_f$ | Only conservative forces do work | Fails if friction acts: use the ledger from ch04.it05 |
| $N = mg$ | Zero vertical acceleration (flat, level, at rest or constant velocity) | Fails whenever the object accelerates, e.g. at the bottom of the loop, where $N = 6mg$ |
| $\Sigma F_{radial} = m v^2/r$ | Motion is *instantaneously* along a circle of radius $r$ | Fails once the cart leaves the track, because the path is no longer that circle |

**Misconception refuted: "the minimum speed at the top of a loop is zero."** Zero would require the support to hold the object on the circle with no motion, and a track that can only push inward cannot do that. Setting $N = 0$ in the radial equation gives the true minimum, $v^2 = gr$.

**The exception that proves the rule.** If the object rides on a rigid rod or inside a tube that can push both ways, $N$ can be negative (outward), and the object can reach the top with almost zero speed. "Zero speed" is correct only when the support can push in both directions. A string or an open track cannot.

**What energy cannot do:** give $N$ or $T$ at any point. **What force equations cannot do:** link two distant points on a curved path without knowing the speed. Each tool's weakness is covered by the other.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem A: Unassisted  
> A frictionless cart of mass $0.20\ \text{kg}$ sits at rest on a horizontal track against a spring of stiffness $k = 400\ \text{N/m}$. The spring is compressed by $x$ and released. The cart slides along the track into a vertical loop of radius $r = 0.50\ \text{m}$. Find the smallest compression $x$ for which the cart stays on the track at the top.
>
> Before calculating, write: (i) the cue, (ii) the principle(s) you will use, and (iii) their conditions.

> [!check]- Answer & Why  
> **(i) Cue:** "smallest compression … stays on the track" is a limit phrase, so $N = 0$ at the top. **(ii)–(iii):** radial force equation at the top (instantaneous, circular path); then energy from the compressed spring to the top (valid: spring and gravity are conservative, the frictionless track's $N$ does no work).
>
> **Force at the top:** $mg = m v_{top}^2/r \Rightarrow v_{top}^2 = gr = (9.8)(0.50) = 4.9\ \text{m}^2/\text{s}^2$.
>
> **Energy** (take $U_g = 0$ on the horizontal track, spring energy $\tfrac12 k x^2$ at the start): $\tfrac12 k x^2 = mg(2r) + \tfrac12 m v_{top}^2$ $mg(2r) = (0.20)(9.8)(1.0) = 1.96\ \text{J}, \qquad \tfrac12 m v_{top}^2 = \tfrac12(0.20)(4.9) = 0.49\ \text{J}$ $\tfrac12 k x^2 = 2.45\ \text{J} \Rightarrow x^2 = \frac{2(2.45)}{400} = 0.01225\ \text{m}^2 \Rightarrow x \approx 0.11\ \text{m}$
>
> **Why:** a compression giving only $mg(2r) = 1.96$ J would leave zero speed at the top, and that is not enough. The extra $0.49$ J is exactly the kinetic energy the force condition demands.

> [!question] Problem B: Transfer to a new case  
> A car of mass $1200\ \text{kg}$ drives over the crest of a circular hill of radius $R = 40\ \text{m}$. At the top the car is on the *outside* of the circle, with the centre of the circle below it.
>
> (a) Decide which principle gives the speed at which the tires *just lose contact* with the road, and state its condition.  
> (b) Compute that speed.  
> (c) Explain in one sentence why the sign of $N$ in the radial equation differs from the loop's top.

> [!check]- Answer & Why  
> **(a)** "Just lose contact" is a limit phrase, so $N = 0$. Use the radial force equation at the crest (energy is not needed because the speed at the crest is the quantity being asked about).
>
> **(b)** Inward is *down* (toward the centre below). Weight points inward. The road pushes *up*, which is outward. So $mg - N = m v^2/R$. Setting $N = 0$ gives $v^2 = gR = (9.8)(40) = 392\ \text{m}^2/\text{s}^2$, so $v \approx 20\ \text{m/s}$ (about $71\ \text{km/h}$). Mass cancels: $1200$ kg is irrelevant.
>
> **(c)** On the loop's top the track is above the cart and pushes *down* (inward); on the hill the road is below the car and pushes *up* (outward), so $N$ subtracts from the inward sum instead of adding to it.
>
> **Why this matters:** the same condition, $N = 0 \Rightarrow v^2 = gr$, appears in both cases. The difference is only which way $N$ points relative to the inward axis. That is why you set the radial axis and signs *before* writing the equation.

---

### Retention Anchors

**Decision triggers**

- "Minimum", "just barely", "loses contact", "stays taut" $\Rightarrow$ set $N = 0$ or $T = 0$ and write the radial force equation at that point.
- "Find the force or tension at a point" $\Rightarrow$ radial force equation; get the speed from energy if it is not given.
- "Find speed or height between two positions on a curved path" $\Rightarrow$ energy (check that only conservative forces do work).
- Both a limit phrase *and* two separate positions $\Rightarrow$ chain: force equation for the speed at the limit point, then energy to link it to the other point.

**Invariants**

- "Inward" is the positive radial direction, and it flips between the top and bottom of a loop.
- A normal force or tension perpendicular to the motion does zero work.
- Mass cancels in both the loop's minimum-speed condition and the energy relation, so these results are independent of mass.

**Common error traps**

- Using $v_{top} = 0$ as the minimum speed. The correct minimum is $v^2 = gr$, which comes from $N = 0$.
- Using $N = mg$ on a curved path. At the bottom of a loop, $N = m(g + v^2/r)$.
- Applying constant-acceleration kinematics to circular motion. The acceleration direction changes continuously.
- Writing an equation because the letters match, without stating its conditions first.
- Reading a rod or tube as a string. A support that can push both ways changes the minimum speed at the top.

## Chapter 4 Synthesis: Work and Energy Conservation

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Choose the system and draw the forces"] --> B["ΣF = ma<br/>force at an instant"]
    A --> C["Work: force along a displacement"]
    C --> D["Work-energy theorem<br/>W_net = ΔK"]
    C --> E{"Does the work depend<br/>only on the endpoints?"}
    E -->|"Yes: gravity, ideal spring"| F["Potential energy<br/>ΔU = −W"]
    E -->|"No: sliding friction, drag"| G["Thermal energy<br/>E_th = f_k × s_slide"]
    D --> H["Energy ledger<br/>K_i + U_i + W_ext = K_f + U_f + E_th"]
    F --> H
    G --> H
    H -->|"W_ext = 0 and E_th = 0"| I["K + U is constant"]
    H --> J["Speed, height or compression"]
    J --> K["Radial force equation<br/>for N or T on a curve"]
    B --> K
    B --> L["Power by one force<br/>P = F · v"]
    J --> L
    H --> M["Average power<br/>P = ΔE / Δt"]
    L --> N["Efficiency<br/>η = P_useful / P_in"]
    M --> N
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when | Use B when | Failure mode |
| --- | --- | --- | --- |
| **A:** $W_{\text{net}} = \Delta K$ vs. **B:** ledger with $U$ | You know the work done by every force on one object | Your system includes the Earth or a spring, so you track $U$ | Counting gravity twice, as work *and* as $\Delta U_g$ |
| **A:** $K+U$ constant vs. **B:** full ledger | No sliding friction or drag, and no outside agent doing work | Something rubs, pushes, pulls or drives | Dropping $E_{th}$ or $W_{ext}$ |
| **A:** energy vs. **B:** $\Sigma F = ma$ | You compare speeds or positions at two moments | You need a force or acceleration at one instant | Expecting energy alone to give tension or time |
| **A:** average power vs. **B:** instantaneous power | You have energy transferred over a time interval | You have force and velocity at one moment | Using final speed to find average power |
| **A:** energy (J) vs. **B:** power (W) | You ask *how much* is transferred | You ask *how fast* it is transferred | Thinking a more powerful motor must use more energy for the same job |
| **A:** string at loop top vs. **B:** rod at loop top | The support can only pull, so the limit is $T = 0$ and $v^2 = gr$ | The support can push or pull, so the limit is $v = 0$ | Applying one minimum speed to both |

### Interleaved Practice Set

Use $g = 10\ \text{m/s}^2$. Before calculating, say which tool you will use and why.

> [!question] 1. The ramp winch  
> A motor-driven rope pulls a $50\ \text{kg}$ crate up a rough ramp at a constant $2.0\ \text{m/s}$. The rope is parallel to the ramp, $\sin\theta = 0.60$, $\cos\theta = 0.80$, and $\mu_k = 0.25$. The motor is $80\%$ efficient.
>
> (a) What input power does the motor need?  
> (b) For $5.0\ \text{m}$ of travel along the ramp, where does the input energy go?

> [!check]- Answer & Why  
> **(a)** Constant speed means $\Sigma F = 0$ along the ramp.
>
> - $N = mg\cos\theta = 400\ \text{N}$
> - $f_k = \mu_k N = 100\ \text{N}$
> - $T = mg\sin\theta + f_k = 300 + 100 = 400\ \text{N}$
> - $P_{\text{out}} = Tv = 800\ \text{W}$
> - $P_{\text{in}} = 800/0.80 = 1000\ \text{W}$
>
> **(b)** The trip takes $2.5\ \text{s}$, so the input is $2500\ \text{J}$.
>
> - Gravitational potential energy gained: $mgh = 50(10)(3.0) = 1500\ \text{J}$
> - Thermal energy from ramp friction: $100(5.0) = 500\ \text{J}$
> - Losses in the motor: $500\ \text{J}$
>
> **Why:** Forces give the rope tension, $Tv$ gives the power, and efficiency takes you back to the input. Using only $mgv$ would miss the friction.

> [!question] 2. The swinging ball  
> A $0.50\ \text{kg}$ ball on a $0.80\ \text{m}$ string is released from rest with the string horizontal. Ignore air resistance. Find the tension at the lowest point.

> [!check]- Answer & Why  
> **Speed from energy.** Tension is perpendicular to the motion, so it does no work.
>
> $$
> mgL = \tfrac12 mv^2 \Rightarrow v^2 = 2gL = 16\ \text{m}^2/\text{s}^2
> $$
>
> **Tension from the radial force equation.** At the bottom, inward is up.
>
> $$
> T - mg = \frac{mv^2}{L} \Rightarrow T = 5 + 10 = 15\ \text{N}
> $$
>
> **Why:** Energy links the two positions, and $\Sigma F = ma$ gives the force at one of them. The tension is $3mg$, not $mg$, because the ball is accelerating upward there.

> [!question] 3. Fastest at first touch?  
> A $2.0\ \text{kg}$ block is dropped from rest $0.40\ \text{m}$ above the top of a vertical ideal spring with $k = 600\ \text{N/m}$. Ignore air resistance and energy lost on contact.
>
> (a) Find the maximum compression.  
> (b) Is the block fastest when it first touches the spring?

> [!check]- Answer & Why  
> **(a)** The block is at rest at both ends. It falls a total of $0.40 + x$.
>
> $$
> mg(0.40 + x) = \tfrac12 kx^2
> $$
>
>
>
> $$
> 300x^2 - 20x - 8 = 0 \Rightarrow x = 0.20\ \text{m}
> $$
>
> **(b)** No. Just after contact, the spring force is still smaller than the weight, so the net force is downward and the block keeps speeding up. It is fastest where the forces balance:
>
> $$
> kx = mg \Rightarrow x \approx 0.033\ \text{m}
> $$
>
> **Why:** Energy gives the endpoint. The direction of the net force tells you whether $K$ is rising or falling.

> [!question] 4. The starting lift  
> A lift floor raises a $60\ \text{kg}$ passenger $4.0\ \text{m}$. The passenger starts from rest, accelerates uniformly and reaches $3.0\ \text{m/s}$.
>
> (a) How much work does the floor's normal force do?  
> (b) Compare its average power with its instantaneous power at the end.

> [!check]- Answer & Why  
> **(a)** The floor is an outside agent for the passenger-Earth system.
>
> $$
> W_N = \Delta K + \Delta U_g = 270 + 2400 = 2670\ \text{J}
> $$
>
> **(b)** The average speed is $1.5\ \text{m/s}$, so the time is $4.0/1.5 = 2.67\ \text{s}$.
>
> - $P_{\text{avg}} = 2670/2.67 \approx 1.0\ \text{kW}$
> - $a = v^2/(2d) = 1.125\ \text{m/s}^2$
> - $N = m(g + a) = 667.5\ \text{N}$
> - $P_{\text{end}} = Nv \approx 2.0\ \text{kW}$
>
> **Why:** The force is constant but the speed rises, so the power rises too. As a check, $Nd = 667.5(4.0) = 2670\ \text{J}$.

### Novel Transfer Challenge

> [!question] The gravity lamp  
> A lamp has no battery. A $12\ \text{kg}$ sack of sand descends $1.8\ \text{m}$ over $20$ minutes, turning gears that run a small generator. Half of the released gravitational energy reaches the LED as electrical energy.
>
> (a) What electrical power does the LED receive?  
> (b) The sack moves at a nearly constant speed. What upward force does the cord exert, and why doesn't the sack speed up as it would in free fall?  
> (c) A designer wants $10$ times the power for the same $20$ minutes. Will letting the sack fall $10$ times faster achieve this?

> [!check]- Answer & Why  
> **(a)** The released energy is $mgh = 12(10)(1.8) = 216\ \text{J}$. Half of it, $108\ \text{J}$, reaches the LED.
>
> $$
> P_{\text{LED}} = \frac{108\ \text{J}}{1200\ \text{s}} = 0.090\ \text{W}
> $$
>
> **(b)** The acceleration is essentially zero, so the cord pulls up with $T = mg = 120\ \text{N}$. The gear and generator system resists the motion. The cord does negative work on the sack, transferring energy out as fast as gravity supplies it, so $K$ stays tiny.
>
> As a check, $v = 1.8/1200 = 0.0015\ \text{m/s}$ and $Tv = 0.18\ \text{W}$. Half of that is $0.090\ \text{W}$.
>
> **(c)** No. Falling $10$ times faster could raise the power, but the sack would reach the bottom in $2$ minutes. The total energy is unchanged.
>
> For $10$ times the power over the full $20$ minutes, you need $10$ times the energy (at the same efficiency). That means $mh$ must be $10$ times larger: for example, $120\ \text{kg}$ through $1.8\ \text{m}$, or $12\ \text{kg}$ through $18\ \text{m}$.
>
> **Why:** Height and mass set the energy budget. Time sets how thinly that budget is spread.


# Linear Momentum, Collisions and Centre of Mass

## Momentum and Impulse

## Momentum and Impulse

### Advance Organizer

**Where this fits.** In earlier units you used $\Sigma F = ma$ to find how an object's velocity changes when forces act on it. You also used work, force × *distance*, to find how its kinetic energy changes. This unit asks a different question about the same push: what does it do when you count it over *time* instead of over distance?

**The problem it solves.** Collisions (a car hitting a wall, a bat hitting a ball, a foot landing on the ground) last only a few thousandths of a second. The force changes wildly during that time and cannot be measured directly. Momentum and impulse let you skip the messy middle. You know the state before and after, and you get what the force must have added up to.

**Three new ideas (budget):**

1. **Momentum**, $\vec p = m\vec v$: a vector measuring "how much motion" an object carries.
2. **Impulse**: the area under a force–time graph.
3. **Impulse equals $\Delta p$**: the area equals the change in momentum.

```mermaid
flowchart LR
  A["Net force F acts on object"] --> B["Force is applied for a contact time Δt"]
  B --> C["Impulse J = area under F–t graph"]
  C --> D["Impulse equals change in momentum Δp = p_final − p_initial"]
  D --> E["Same Δp + longer Δt → smaller average force"]
```

---

> [!question] Entry Prediction  
> A crash-test dummy moving at 10 m/s must be brought to a complete stop. In Crash 1 it hits a rigid dashboard and stops in 0.02 s. In Crash 2 an airbag stops it in 0.20 s. The dummy starts at the same speed and ends at rest in both crashes.  
> **Commit to a prediction:** compared with Crash 1, is the *average force* on the dummy in Crash 2 (a) the same, (b) about 10× smaller, or (c) about 10× larger?
>
> > [!check]- Answer & Why  
> > **(b) about 10× smaller.** The dummy's velocity change is identical in both crashes, so the *total push* required to stop it is identical. The airbag only spreads that same total push over a time 10× longer. A push of fixed total size spread over 10× more time means 10× less force at each moment, on average. The rest of this unit makes "total push" precise.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete — one scenario with numbers

**Pre-training the new words.**

- **Vector**: a quantity with a size *and* a direction, which can be positive or negative once you pick a positive direction. Velocity is one.
- **Contact time** $\Delta t$: how long the colliding objects actually touch.
- **Average force**: the single constant force that would do the same total job over the same contact time.

**Momentum** is mass times velocity:

$$
\vec p = m\vec v
$$

It points the way the object moves. Its unit is kg·m/s, since mass is in kg and velocity is in m/s.

**Worked Example A: the dummy.** Mass $m = 50$ kg, initial speed 10 m/s, ending at rest.

| Step | Action | Why |
| --- | --- | --- |
| 1 | Choose + = the dummy's direction of travel. | Momentum is a vector, so signs need a frame. |
| 2 | $p_i = 50 \times (+10) = +500$ kg·m/s | Initial momentum: mass × signed velocity. |
| 3 | $p_f = 50 \times 0 = 0$ | At rest means zero velocity, so zero momentum. |
| 4 | $\Delta p = p_f - p_i = 0 - 500 = -500$ kg·m/s | Change = final − initial. The negative sign says the change points backward, against the motion. |
| 5 | Why does $\Delta p$ relate to force? Newton's second law says $F = ma$. With constant force over $\Delta t$, $a = \Delta v/\Delta t$, so $F = m\Delta v/\Delta t = \Delta p/\Delta t$. | The mass is constant, so $m\Delta v = \Delta p$. |
| 6 | Dashboard, $\Delta t = 0.02$ s: $F_{avg} = -500/0.02 = -25{,}000$ N | Negative means the force pushes backward on the dummy. |
| 7 | Airbag, $\Delta t = 0.20$ s: $F_{avg} = -500/0.20 = -2{,}500$ N | Same $\Delta p$, 10× the time, so 1/10 the force. |

For scale, the dummy's weight is $mg \approx 490$ N. The dashboard force is about 51× its weight and the airbag force about 5×. The units also check out: N·s = (kg·m/s²)·s = kg·m/s, the same unit as momentum.

*Idealisation:* during the very short contact, the stopping force is far larger than the weight, so we ignore weight here.

#### Step 2: Representational — the force–time graph

Plot the stopping force against time for both crashes. For simplicity I drew each as a triangle, rising to a peak and falling back to zero.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 500 230" role="img" aria-label="Force versus time (svg_diagram)" width="100%" style="max-width:560px">  
 <title>F–t graph (svg_diagram): hard stop is tall and narrow, airbag is low and wide, both enclose the same area of 500 N·s</title>  
 <line x1="50" y1="170" x2="470" y2="170" stroke="currentColor" stroke-width="1.5" />  
 <line x1="50" y1="170" x2="50" y2="15" stroke="currentColor" stroke-width="1.5" />  
 <text x="470" y="190" font-size="11" text-anchor="end" fill="currentColor">time (s)</text>  
 <text x="12" y="20" font-size="11" fill="currentColor">|F| (N)</text>  
 <polygon points="50,170 70,20 90,170" fill="currentColor" fill-opacity="0.35" stroke="currentColor" />  
 <text x="95" y="40" font-size="11" fill="currentColor">Dashboard: peak 50,000 N, lasts 0.02 s, area 500 N·s</text>  
 <polygon points="50,170 250,155 450,170" fill="currentColor" fill-opacity="0.12" stroke="currentColor" stroke-dasharray="5 3" />  
 <text x="250" y="145" font-size="11" text-anchor="middle" fill="currentColor">Airbag: peak 5,000 N, lasts 0.20 s, area 500 N·s</text>  
 <text x="50" y="200" font-size="10" text-anchor="middle" fill="currentColor">0</text>  
 <text x="250" y="200" font-size="10" text-anchor="middle" fill="currentColor">0.10</text>  
 <text x="450" y="200" font-size="10" text-anchor="middle" fill="currentColor">0.20</text>  
</svg>

Check the areas. A triangle's area is ½ × base × height:

- Dashboard: ½ × 0.02 × 50,000 = **500**
- Airbag: ½ × 0.20 × 5,000 = **500**

The shapes are completely different, but the areas match. That matches your earlier rule that **change = signed area under a rate graph**. Here the "rate" is force and the horizontal axis is time.

*Caveat:* triangles are my assumption. The area (500) is forced by the physics, but real force curves have other shapes, so the peak heights shown are illustrative.

#### Step 3: Abstract — the invariant rule

Cut the contact time into thin strips of width $dt$. In each strip the force is nearly constant, so by the second law $F\,dt = m\,dv$. Summing all strips gives:

$$
\underbrace{\int F\,dt}_{\text{area under the F–t graph}} = \Delta p
$$

The area is called the **impulse**, $J$. Its unit is N·s, which equals kg·m/s.

$$
J = \Delta p = p_f - p_i = m v_f - m v_i
$$

For a constant force this is $F\,\Delta t = \Delta p$. For a varying force, $F_{avg}$ means total area ÷ $\Delta t$.

*Condition:* $J$ here means the **net** force's impulse, and the mass is constant. If a force is balanced by another, it adds nothing to $\Delta p$.

#### Step 4: Faded practice

**Faded Example 1: area to velocity.** A 2 kg cart on a frictionless track starts at rest. A net force rises steadily from 0 to 40 N over 0.15 s, then falls steadily to 0 at 0.30 s. *Step 1 is done for you:* the F–t graph is a triangle with base 0.30 s and height 40 N.

> [!question] Complete steps 2–4  
> 2. Find the impulse (area).  
> 3. Convert impulse into $\Delta p$.  
> 4. Find the final speed.
>
> > [!check]- Answer & Why  
> > 2. Area = ½ × 0.30 × 40 = **6 N·s**.  
> > 3. $\Delta p = J = 6$ kg·m/s. The cart began at rest ($p_i = 0$), so $p_f = 6$ kg·m/s.  
> > 4. $v_f = p_f/m = 6/2 = $ **3 m/s**, in the direction of the force.  
> > *Why it works:* the area under the force–time graph is the total "push over time", and dividing by mass converts that total push into a velocity change, exactly as in the second law.

**Faded Example 2: a bounce.** A tennis ball (0.058 kg) arrives at 30 m/s and leaves in the *opposite* direction at 40 m/s. Contact lasts 0.005 s. *Steps 1–2 are done:* take the incoming direction as +. Then $p_i = 0.058 \times (+30) = +1.74$ kg·m/s.

> [!question] Complete steps 3–5  
> 3. Find $p_f$ (watch the sign).  
> 4. Find $\Delta p$.  
> 5. Find the average force and say which way it points.
>
> > [!check]- Answer & Why  
> > 3. $p_f = 0.058 \times (-40) = -2.32$ kg·m/s. The ball moves in the − direction, so its velocity is negative.  
> > 4. $\Delta p = -2.32 - 1.74 = $ **−4.06 kg·m/s**.  
> > 5. $F_{avg} = -4.06 / 0.005 \approx $ **−812 N**, pointing opposite to the incoming direction.  
> > *Why the size is bigger than 1.74:* the ball does not just stop, it reverses. Its momentum must go from +1.74 down through zero and out to −2.32, which takes a larger total push than merely stopping.

---

### First-Principles Mechanism & Misconceptions

#### The causal "why"

An object's velocity changes only while a net force acts, and by $\Sigma F = ma$ the size of the change depends on *both* how hard and for how long. Momentum bookkeeping says the same thing with the time dependence built in.

**Boundary conditions (when this model works):**

- It uses $p = mv$ with **constant mass** for the object you picked.
- $\Delta p$ and $\Delta t$ give only the **average** force. They tell you nothing about the **peak** force, which depends on the unknown shape of the F–t curve. The curve could be a triangle, a square, or a sharp spike, all with the same area. For an airbag, "the average force is cut tenfold" is what you can claim. You cannot claim the peak is exactly one tenth.
- Impulse is **signed**. Direction matters as much as size.

#### Misconception 1: "Sticking and bouncing balls receive equal impulse"

**Predict.** A 0.20 kg ball hits a wall at 6 m/s. In Trial S it sticks and stops. In Trial B it rebounds at 6 m/s. Many people say, "same incoming speed and same wall, so the same impulse."

**Refute with numbers.** Take + = toward the wall, so $p_i = 0.20 \times 6 = +1.2$ kg·m/s.

| Trial | $p_f$ | $\Delta p = J$ |
| --- | --- | --- |
| S (sticks) | $0.20 \times 0 = 0$ | $0 - 1.2 = -1.2$ N·s |
| B (bounces) | $0.20 \times (-6) = -1.2$ | $-1.2 - 1.2 = -2.4$ N·s |

> [!question] Check yourself  
> Which trial needs the larger-magnitude impulse, and what is the ratio?
>
> > [!check]- Answer & Why  
> > **Trial B, exactly 2×.** Sticking only removes the ball's momentum (1.2 → 0). Bouncing must remove it *and then* build the same amount again the other way (0 → −1.2). Both changes need the wall's push in the same direction, so they add. This is why a rubber ball knocks over a block more easily than a clay ball of equal mass and speed.

**Repair.** Always compute **final minus initial with signs**. Never judge impulse from the incoming motion alone.

#### Misconception 2: "Momentum is kinetic energy by another name"

**Predict.** Cart X: 1 kg at 4 m/s. Cart Y: 4 kg at 1 m/s. Do they share equal "amounts of motion" by both measures?

| Cart | $p = mv$ | $K = \tfrac12 mv^2$ |
| --- | --- | --- |
| X | $1 \times 4 = 4$ kg·m/s | $\tfrac12 (1)(16) = 8$ J |
| Y | $4 \times 1 = 4$ kg·m/s | $\tfrac12 (4)(1) = 2$ J |

**Refute.** The momenta are equal but the kinetic energies differ by a factor of 4, so they are different quantities.

**Repair with the structural differences:**

- $p$ is a **vector** (signed, direction matters). $K$ is a **non-negative scalar**.
- $p$ scales **linearly** with speed. $K$ scales with the **square**.
- They respond to different accumulations. Force summed over *time* gives $\Delta p$. Force summed over *distance* gives $\Delta K$, as in the work–energy theorem from the earlier unit.

---

### Contrasting Cases

All cases use the same wall or stopper and are judged by $J = p_f - p_i$.

| Case | Setup | $\Delta p$ | Lesson |
| --- | --- | --- | --- |
| **A: clay** | 0.5 kg, 4 m/s → stops | $0 - 2.0 = -2.0$ N·s | Stopping only |
| **B: rubber, same speed back** | 0.5 kg, 4 m/s → −4 m/s | $-2.0 - 2.0 = -4.0$ N·s | Reversal doubles it |
| **C: rubber, slower return** | 0.5 kg, 4 m/s → −2 m/s | $-1.0 - 2.0 = -3.0$ N·s | Between A and B |
| **D: airbag vs dashboard** | Same $\Delta p$, 10× the $\Delta t$ | Unchanged | Only the average force changes |
| **Non-example: book on table** | At rest on a table for 10 s | **0** | Weight and normal force cancel, so net force is 0 and impulse is 0 |

**What the contrast shows.** A–C differ in $\Delta p$ because they differ in how far the velocity changes. D has the same $\Delta p$ but different average force, because $\Delta t$ differs. The non-example shows that large individual forces for a long time do not give impulse: the *net* force's impulse is what counts, and when forces balance there is no change in momentum.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In your own words, explain why an airbag lowers the average force on a passenger. Then state what an airbag's $\Delta p$ and contact time do *not* let you calculate.
>
> > [!check]- Answer & Why  
> > The passenger's momentum goes from some value to zero whether or not there is an airbag, so $\Delta p$, the impulse needed, is fixed. Since $F_{avg} = \Delta p / \Delta t$, a longer contact time means a smaller average force. What these two numbers do *not* give is the **peak** force, because many different F–t curves have the same area and the same duration.

> [!question] 2. Discrimination  
> (a) A 0.40 kg ball hits a wall at 5 m/s. It rebounds at 3 m/s. Take the incoming direction as +. Compute $\Delta p$ with its sign.  
> (b) Puck P: 2 kg at 3 m/s. Puck Q: 6 kg at 1 m/s. Compare their momenta and kinetic energies.
>
> > [!check]- Answer & Why  
> > (a) $p_i = 0.40 \times 5 = +2.0$. $p_f = 0.40 \times (-3) = -1.2$. $\Delta p = -1.2 - 2.0 = $ **−3.2 N·s**. The sign is negative because the wall's push is opposite the incoming motion, and the size exceeds 2.0 because the ball reversed.  
> > (b) $p_P = 2 \times 3 = 6$ and $p_Q = 6 \times 1 = 6$: **equal momenta**. $K_P = \tfrac12 (2)(9) = 9$ J and $K_Q = \tfrac12 (6)(1) = 3$ J: **unequal energies**. Equal $p$ does not mean equal $K$.

> [!question] 3. Novel transfer  
> A 0.15 kg baseball moves toward a bat at 40 m/s. After being hit it travels back the way it came at 50 m/s. Contact lasts 0.0007 s. Find the impulse and the average force. Does this tell you the *peak* force?
>
> > [!check]- Answer & Why  
> > Take the incoming direction as +. $p_i = 0.15 \times 40 = +6.0$. $p_f = 0.15 \times (-50) = -7.5$. $\Delta p = -7.5 - 6.0 = $ **−13.5 N·s**. $F_{avg} = -13.5/0.0007 \approx $ **−19,300 N** (backward relative to the pitch). It does **not** give the peak. The average is just area ÷ time, and the force curve could spike well above 19,300 N for a fraction of the contact.

> [!question] 4. Spiral link (kinetic energy and work–energy)  
> A constant 8 N net force pushes two carts from rest for 2 s each: cart 1 has mass 1 kg and cart 2 has mass 4 kg. (a) Compare their impulses and momenta. (b) Compare their kinetic energies. (c) If instead each cart were pushed over the *same distance*, which quantity would be equal, and why?
>
> > [!check]- Answer & Why  
> > (a) Impulse $= F\Delta t = 8 \times 2 = 16$ N·s for both, so both end with $p = 16$ kg·m/s. Speeds: 16 m/s and 4 m/s.  
> > (b) $K_1 = \tfrac12(1)(16)^2 = 128$ J and $K_2 = \tfrac12(4)(4)^2 = 32$ J: **different**.  
> > (c) **Kinetic energy** would be equal, because the work $F \times d$ is the same, and work sets $\Delta K$ (the work–energy theorem). Same force over equal *time* equalizes $\Delta p$. Same force over equal *distance* equalizes $\Delta K$.

---

### Retention Anchors

**Primitives**

- Momentum: $\vec p = m\vec v$, a signed vector in kg·m/s.
- Impulse: $J = \int F\,dt$, the area under the F–t graph, in N·s = kg·m/s.
- Impulse–momentum: $J = \Delta p = p_f - p_i$.

**Causal edges**

- Net force × time → change in momentum.
- Longer contact time, same $\Delta p$ → lower average force (the airbag principle).
- Reversal of direction → larger $|\Delta p|$ than stopping alone.

**Boundaries**

- Gives *average* force only, never the peak.
- Net force, constant mass, and a chosen sign convention are assumed.

**Refuted misconceptions**

- Sticking and bouncing receive equal impulse → refuted ($-1.2$ vs $-2.4$ N·s).
- Momentum is kinetic energy by another name → refuted (equal $p = 4$, but $K = 8$ J vs $2$ J).

## Momentum Conservation from the Third Law

## Momentum Conservation from the Third Law

### Advance Organizer

**Where this fits.** Last unit you met momentum, $p = mv$, and impulse, the area under a force–time graph, with the rule *impulse = change in momentum*. This unit asks a bigger question: when does the **total** momentum of several bodies stay the same, and why?

**The problem it solves.** In many real situations (skaters pushing off, a launched ball, a quick bump) the forces between bodies are complicated and change from instant to instant. Conservation lets you skip those details entirely and still find final velocities.

**Refresher (two prerequisites).**

- *Third law pairs:* if body A pushes on body B, then B pushes back on A with an equal-size, opposite-direction force of the same type. The two forces act on **different bodies**, so they never cancel inside one body's $\Sigma F$.
- *Impulse and momentum:* impulse (force × time, or the area under the $F$–$t$ graph) equals the change in that body's momentum, $\Delta p$.

**Three new ideas** (defined as they appear):

1. Internal versus external forces
2. Cancellation of internal impulses
3. The axis-by-axis conservation condition

---

> [!question] Entry Prediction  
> Asha (50 kg) and Ben (80 kg) stand face to face on perfectly slippery (frictionless) ice, both at rest. Ben pushes Asha, and both glide apart.
>
> 1. Who ends up with the larger speed?
> 2. Take "right" as positive. Asha's momentum is $+200$ kg·m/s afterwards. What is Ben's momentum, and what is the **sum** of the two?
>
> Commit to an answer before reading on.

> [!check]- Answer & Why
>
> 1. Asha, the lighter skater, ends up faster ($4.0$ m/s versus $2.5$ m/s).
> 2. Ben's momentum is $-200$ kg·m/s and the sum is $0$, the same as before the push. The reasons come below. The key point is that Ben's push on Asha and Asha's push on Ben are a third-law pair, equal and opposite for exactly the same duration.

---

### Intuition to Formalism (Concreteness Fading)

#### Stage 1: Concrete scenario

Picture the push as a story. Ben's hands press on Asha for $0.5$ s. At every instant Asha's hands press back on Ben just as hard. Asha speeds up to the right, and Ben, who also feels a push, speeds up to the left.

#### Stage 2: Representational (the F–t graph)

Both skaters feel a force for the same stretch of time, the time their hands are in contact. The force changes during the push, but at every instant the pair is equal and opposite. So the two graphs are mirror images, and their areas (the impulses) are equal in size and opposite in sign.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 270" role="img" aria-labelledby="t1 d1" style="max-width:480px;width:100%;height:auto">  
 <title id="t1">(svg_diagram) Equal and opposite impulses during a third-law pair</title>  
 <desc id="d1">Force on Asha is a positive hump above the time axis; force on Ben is the same hump mirrored below it. The areas are equal in size and opposite in sign.</desc>  
 <line x1="40" y1="135" x2="450" y2="135" stroke="currentColor" stroke-width="1.5" />  
 <line x1="40" y1="20" x2="40" y2="250" stroke="currentColor" stroke-width="1.5" />  
 <text x="455" y="139" font-size="12" fill="currentColor">t</text>  
 <text x="44" y="16" font-size="12" fill="currentColor">F (N)</text>  
 <polygon points="80,135 130,75 190,55 250,75 300,135" fill="`#3b82f6`" fill-opacity="0.35" stroke="`#3b82f6`" stroke-width="1.5" />  
 <polygon points="80,135 130,195 190,215 250,195 300,135" fill="`#ef4444`" fill-opacity="0.35" stroke="`#ef4444`" stroke-width="1.5" />  
 <text x="165" y="105" font-size="12" fill="currentColor">on Asha: area = +J</text>  
 <text x="165" y="175" font-size="12" fill="currentColor">on Ben: area = −J</text>  
 <text x="80" y="152" font-size="11" fill="currentColor">contact begins</text>  
 <text x="245" y="152" font-size="11" fill="currentColor">contact ends</text>  
 <text x="310" y="60" font-size="12" fill="currentColor">Δp(Asha) = +J</text>  
 <text x="310" y="215" font-size="12" fill="currentColor">Δp(Ben) = −J</text>  
</svg>

#### Stage 3: Abstract invariant

Let $J$ be the area under Asha's graph. Then:

$$
\Delta p_{\text{Asha}} = +J, \qquad \Delta p_{\text{Ben}} = -J \quad\Longrightarrow\quad \Delta p_{\text{Asha}} + \Delta p_{\text{Ben}} = 0.
$$

The **total** momentum $p_{\text{Asha}} + p_{\text{Ben}}$ does not change, even though each individual momentum does.

---

### Worked Example: Full Reasoning, Every Step Justified

Take **right as positive**. Suppose Ben pushes with an average force of $400$ N for $0.5$ s.

| Step | What we do | Why |
| --- | --- | --- |
| 1. Choose system | System = Asha + Ben | Their pair of pushes will then lie *inside* the system. |
| 2. Impulse on Asha | $J = 400 \times 0.5 = 200$ N·s | Impulse is the area under the $F$–$t$ graph. |
| 3. Impulse on Ben | $-200$ N·s | Third law: same size, opposite direction, same duration. |
| 4. Convert to $\Delta p$ | Asha $+200$, Ben $-200$ kg·m/s | Impulse equals $\Delta p$. Check units: N·s = (kg·m/s²)·s = kg·m/s. |
| 5. Velocities | $v_A = 200/50 = +4.0$ m/s, $v_B = -200/80 = -2.5$ m/s | They started at rest, so $\Delta p$ equals the final $p$, and $v = p/m$. |
| 6. Total | $(+200) + (-200) = 0$ | The same as the initial total, $0 + 0$. |

Tip-to-tail, this is a $+200$ arrow followed by a $-200$ arrow, and it lands back where you started.

---

### First-Principles Mechanism & Misconceptions

#### The causal chain

```mermaid
flowchart TD
    A["Third law: force on A by B = minus force on B by A (at every instant)"] --> B["Both forces last exactly as long as the contact"]
    B --> C["Impulse on A = minus impulse on B (equal areas, opposite signs)"]
    C --> D["Impulse = change in momentum, so Δp_A = minus Δp_B"]
    D --> E["Sum of Δp over the system = 0 for these internal forces"]
    F["External forces (from outside the system)"] --> G["Net external impulse along the axis"]
    G --> H{"Is it zero or negligible?"}
    H -- "yes" --> I["Total momentum along that axis is conserved"]
    H -- "no" --> J["Total momentum along that axis changes by that impulse"]
    E --> H
```

#### Three definitions

- **System:** the collection of bodies you decide to track. You choose it.
- **Internal force:** a force exerted by one body in the system on another body in the system. Its third-law partner is also inside the system.
- **External force:** a force from anything *outside* the system. Its partner acts on something outside, so it is not cancelled by anything inside.

For Asha + Ben on frictionless ice:

| Force | Internal or external? |
| --- | --- |
| Ben's push on Asha, and Asha's push on Ben | Internal (both bodies are in the system) |
| Gravity on each skater (Earth pulls) | External (Earth is outside) |
| Normal force from the ice on each skater | External (the ice is outside) |

#### The condition, axis by axis

Momentum is a vector, so check **one axis at a time**. For a chosen system and axis:

$$
\Delta p_{\text{total},x} = J_{\text{ext},x} + \underbrace{J_{\text{int},x}}_{=\,0 \text{ (pairs cancel)}}.
$$

So total momentum along $x$ is conserved when the external force along $x$ is zero. Here the vertical forces (gravity and normal) cancel each other and act along a different axis from the pushes. The horizontal axis has no external force at all.

**Boundary conditions.**

- If an external force is present, the external impulse (force × time) simply adds to the total. It is not "ignored".
- If the interaction is very brief, a modest external force has almost no time to build up impulse. Two carts touch for $0.02$ s. The internal push averages $150$ N, so each cart receives about $3$ N·s. Track friction totals about $1.0$ N, giving $1.0 \times 0.02 = 0.02$ N·s, under $1\%$ of $3$ N·s. During that brief contact the external impulse is negligible.

#### Misconception 1: "Each body's momentum is conserved separately"

> [!question] Predict  
> Asha and Ben both started with momentum $0$. After the push, is *Asha's* momentum still $0$? Is *Ben's*? What does that say about "each body keeps its own momentum"?

> [!check]- Answer & Why  
> Asha ends at $+200$ and Ben at $-200$ kg·m/s, so neither stayed at $0$. Each one received an impulse from the other. Only the **sum** is unchanged. **Repair:** conservation applies to the *total of a system* whose internal impulses cancel, not to each body.

#### Misconception 2: "Momentum is conserved for any system you pick"

> [!question] Predict  
> A $0.50$ kg ball is dropped from rest. After $1.0$ s its momentum is $p = mgt = 0.50 \times 9.8 \times 1.0 = 4.9$ kg·m/s downward. If you include the Earth in the system, what is the total momentum then? (Earth's mass is about $6.0 \times 10^{24}$ kg, meaning 6.0 followed by 24 powers of ten.)

> [!check]- Answer & Why  
> With the ball alone, gravity is an **external** force. Its impulse $mg \times 1.0$ s changes the ball's momentum, so the ball's momentum is not conserved. With ball + Earth, gravity becomes an **internal** third-law pair, so the Earth gains $4.9$ kg·m/s *upward*. The total stays $0$. The Earth's speed is $4.9/(6.0\times10^{24}) \approx 8.2\times10^{-25}$ m/s, far too small to notice. This assumes the ball and Earth are the only things interacting. **Repair:** momentum conservation is a statement about a *well-chosen system*. A bad choice leaves an external impulse out of the books.

---

### Faded Example: You Take Over

Two carts, A ($2.0$ kg) and B ($3.0$ kg), sit at rest on a frictionless horizontal track with a compressed spring between them. When released, A moves left at $3.0$ m/s. Take **right as positive**. Find B's velocity.

*Step 1 (done for you):* system = both carts, axis = horizontal. The spring forces are internal.

> [!question] Faded Step 2: List the external forces and decide whether the horizontal momentum is conserved  
> Which forces act on the system from outside, and do any have a horizontal component?

> [!check]- Answer & Why  
> Gravity and the track's normal force are external, and both are vertical, so they have no horizontal component. The track is frictionless, so no horizontal external force exists. Horizontal momentum is therefore conserved. The spring pushes are an internal pair and contribute zero net impulse.

> [!question] Faded Step 3: Write and solve the conservation equation  
> Total initial momentum is $0$. Write final total momentum $= 0$ and solve for $v_B$.

> [!check]- Answer & Why  
> $m_A v_A + m_B v_B = 0 \Rightarrow 2.0(-3.0) + 3.0\,v_B = 0 \Rightarrow v_B = +2.0$ m/s. The sign is positive because A went left, so B must go right to cancel. The result also shows that the lighter cart is faster.

> [!question] Faded Step 4: Sanity check  
> Compare the *sizes* of the two final momenta, and check the sign of each velocity.

> [!check]- Answer & Why  
> $|p_A| = 2.0 \times 3.0 = 6.0$ and $|p_B| = 3.0 \times 2.0 = 6.0$ kg·m/s, equal in size and opposite in direction, so they sum to $0$ as they must. This is the same pattern as the skaters: equal and opposite momenta, with the lighter body faster.

---

### Contrasting Cases

| # | System | Axis | External force along that axis? | Total momentum conserved? |
| --- | --- | --- | --- | --- |
| 1 | Asha + Ben on frictionless ice | horizontal | None (gravity and normal are vertical) | **Yes** |
| 2 | Asha alone, same event | horizontal | Yes: Ben's push is now external | **No** (changes by $+200$ kg·m/s) |
| 3 | Ben pushes off a fixed wall, system = Ben alone | horizontal | Yes: the wall's push | **No**: Ben gains momentum |
| 4 | Falling ball alone | vertical | Gravity | **No** |
| 5 | Falling ball + Earth | vertical | None (gravity is now internal) | **Yes** |
| 6 | Flying ball, no air drag, system = ball | horizontal | None | **Yes** (horizontal velocity is constant) |
| 7 | Same ball | vertical | Gravity | **No** (vertical velocity changes) |

**What varies, and what stays the same.** Cases 1 and 2 are the *same physical event* with different system choices and opposite verdicts. Rows 6 and 7 are the *same system* with different axes and opposite verdicts. The deciding question each time is: **is there a net external force on this system, along this axis?**

**Non-example worth noticing (case 3).** The wall does not "have" momentum to give. The wall pushes Ben, so it is external to a Ben-only system. Include the wall and the Earth it is attached to, and the pair is again internal, with the Earth recoiling negligibly.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In your own words, explain why the internal forces between two skaters cannot change the total momentum of the pair. Use three linked facts: the third law, the equal contact time, and impulse = $\Delta p$.

> [!check]- Answer & Why  
> At every instant the force on A by B equals the force on B by A in size but points opposite, and both last exactly as long as the contact. Equal sizes and equal durations mean equal and opposite impulses. Impulse equals $\Delta p$, so the two changes in momentum are equal and opposite and sum to zero. **Why it works:** it relies on the pair acting on *different* bodies, which is exactly what lets them cancel in a system containing both.

> [!question] 2. Discrimination  
> For each case, is total momentum along the stated axis conserved? Answer yes or no and name the deciding force.  
> (a) A book slides to rest on a rough table; system = book; horizontal.  
> (b) A skater on frictionless ice throws a ball horizontally; system = skater + ball; horizontal.  
> (c) Same event as (b); system = skater + ball; vertical.  
> (d) A ball thrown straight upward, rising; system = ball; vertical.

> [!check]- Answer & Why  
> (a) No. Table friction is an external force opposing the motion.  
> (b) Yes. The throw forces are an internal pair, and there is no external horizontal force.  
> (c) Yes. Gravity and the ice's normal force are external but cancel, so the net external vertical force is zero. Vertical momentum stays at its initial value of $0$, assuming the throw is horizontal and nobody jumps.  
> (d) No. Gravity is external and acts along this axis, so the ball's momentum changes steadily.

> [!question] 3. Novel transfer  
> An astronaut (88 kg including suit) floats at rest far from any planet. She throws a 2.0 kg wrench so that it moves at $15$ m/s away from her, measured in the frame where she started at rest. Take the wrench's direction as positive. What happens to the astronaut?

> [!check]- Answer & Why  
> System = astronaut + wrench. With no external forces in this idealisation, momentum is conserved and the initial total is $0$. $2.0(15) + 88\,v = 0 \Rightarrow v = -30/88 \approx -0.34$ m/s. She drifts backward at about $0.34$ m/s. Her recoil is small because her mass is large, so the same-size momentum gives a small speed.

> [!question] 4. Spiral link (ch02.it03 and ch02.it04)  
> Sketch the free-body diagram for **Asha alone** during the push, then for the **two-skater system**. For each, state whether the net horizontal force is zero and which third-law partner forces are visible.

> [!check]- Answer & Why  
> Asha alone: weight down, normal force up, and Ben's push horizontally. The net horizontal force is nonzero, so her momentum changes. Two-skater system: only the external forces appear (two weights, two normals), all vertical, so the net horizontal force is zero. The pair "Ben pushes Asha / Asha pushes Ben" does not appear, because both forces are internal. The pair never cancels in either one skater's $\Sigma F$ (different bodies). It cancels only when both skaters are in the system.

---

### Retention Anchors

**Lean primitives**

- System = what you choose to track. Internal force = the exerter and receiver are both in the system. External force = anything from outside.
- $\Delta p_{\text{total}} = J_{\text{ext}}$ (external impulse only), checked **one axis at a time**.

**Causal edges**

- Third law (different bodies, equal and opposite) → equal contact time → equal and opposite impulses → $\Delta p$ cancel in the sum.
- Zero or negligible *external* impulse along an axis → total momentum along that axis is conserved.
- Brief interaction → small external force × tiny time = negligible external impulse.

**Refuted misconceptions**

- ✗ "Each body keeps its own momentum." Both skaters start at $0$ and end moving. Only the total is unchanged.
- ✗ "Any system conserves momentum." A falling ball alone gains momentum, because gravity is external. Add the Earth and the total is conserved.

## Collisions and Explosions in One Dimension

## Collisions and Explosions in One Dimension

### Advance Organizer

**Goal.** By the end you can take a short, violent event along a straight line (two carts bumping, a skater pushing off a wall of another skater, a block bursting apart) and find the unknown velocities. You do this by building a before-and-after table and applying the right conservation rule, with no memorised formula.

**What you already own (one-line refreshers).**

- *Algebra moves (ch00.it02):* when two equations share two unknowns, solve one for an unknown and substitute it into the other.
- *Kinetic energy (ch04.it02):* $K = \tfrac12 m v^2$. It is a scalar, so it is never negative and has no direction.
- *Momentum conservation (ch05.it02):* momentum $p = mv$ is signed, and the forces two objects exert on each other are an equal-and-opposite pair, so their impulses cancel inside the system.

**When this procedure applies.** The event is brief, it happens along one line, and outside forces (friction, gravity along the track) are negligible *during* the event. Choose a positive direction first. Every velocity then carries a sign: $+$ means "with the arrow", $-$ means "against it".

**New ideas this unit adds.**

1. *Perfectly inelastic* events (objects end up moving together) and *explosive* events (one object bursts into pieces).
2. *Elastic* collisions, which conserve kinetic energy as well as momentum.
3. The *relative-velocity reversal* rule, which turns a messy quadratic into a simple linear equation.

---

> [!question] Entry Prediction  
> Two identical 1 kg carts sit on a frictionless track. Cart A moves at $+4$ m/s and hits cart B, which is at rest. Velcro on the bumpers makes them stick. A student says: "Nothing outside pushes on the carts, so *everything* is conserved, so the pair keeps moving at 4 m/s and keeps all its energy."
>
> (a) What is the true final speed? (b) How much kinetic energy do the carts have before and after?

> [!check]- Answer & Why  
> (a) Momentum before is $1\times 4 + 1\times 0 = 4$ kg·m/s. After sticking, the 2 kg pair has $2\,v_f = 4$, so $v_f = +2$ m/s. The speed halves because the same momentum is now shared by twice the mass.
>
> (b) Before: $\tfrac12(1)(4)^2 = 8$ J. After: $\tfrac12(2)(2)^2 = 4$ J. Half the kinetic energy is gone.
>
> The student's mistake is lumping two different conserved-or-not quantities together. Momentum *is* conserved, because the internal forces cancel. Kinetic energy is not, because the Velcro deformed and warmed. The energy became thermal energy and sound, which is the same kind of "lost to heat" bookkeeping you used for friction in ch04.it05.

---

### Conceptual Why + Worked Example

#### Why one rule always works and the other sometimes does

During the collision, A pushes on B and B pushes on A with an equal-and-opposite pair of forces for exactly the same time. Their impulses ($F\Delta t$) are equal and opposite, so what A gains in momentum B loses. The system's total momentum cannot change. This holds for *any* collision, sticky or bouncy, because it relies only on the third-law pair.

Kinetic energy has no such guarantee. The forces do work, and that work can go into squashing, heating, or making sound. So kinetic energy has to be checked case by case.

| Event type | What happens | Momentum | Kinetic energy |
| --- | --- | --- | --- |
| **Perfectly inelastic** | Objects stick, one common final velocity | conserved | drops (the maximum possible loss) |
| **Explosive** | One object starts whole, then bursts into pieces | conserved | *rises* (stored energy is released) |
| **Elastic** | Objects bounce, nothing is lost to heat | conserved | conserved |

#### The method, every time

1. Pick a positive direction and draw a **before / after table** with mass, velocity (signed), and momentum for each object.
2. Write **total $p_{\text{before}} = p_{\text{after}}$**.
3. Add a second condition *only if the problem type gives one* (stick, or elastic).
4. Solve. Then check units and sanity.

```mermaid
flowchart TD
    A[Brief event along a line] --> B[Choose + direction, build before/after table]
    B --> C[Always write: total p before = total p after]
    C --> D{What kind of event?}
    D -->|Objects stick| E[One common final velocity v]
    D -->|One piece bursts apart| F[p before often 0, so pieces' momenta cancel]
    D -->|Bounce, no energy lost| G[Add: relative velocity reverses]
    E --> H[Solve; K drops]
    F --> I[Solve; K rises]
    G --> J[Solve two linear equations; K unchanged]
```

#### Worked Example 1: perfectly inelastic (head-on, opposite directions)

A 2 kg cart moves at $+3$ m/s toward a 4 kg cart moving at $-1$ m/s. They stick. Find the common velocity and the kinetic energy lost.

|  | mass (kg) | $v_{\text{before}}$ (m/s) | $p_{\text{before}}$ | $v_{\text{after}}$ |
| --- | --- | --- | --- | --- |
| Cart 1 | 2 | $+3$ | $+6$ | $v$ |
| Cart 2 | 4 | $-1$ | $-4$ | $v$ |

- **Step 1: total momentum before.** $+6 + (-4) = +2$ kg·m/s. The minus sign matters: cart 2's momentum partly cancels cart 1's.
- **Step 2: conservation.** $(2+4)\,v = +2$. Both carts share one velocity because they are stuck.
- **Step 3: solve.** $v = \dfrac{2}{6} = +0.33$ m/s. It is positive, so the pair drifts the way cart 1 was going, which makes sense because cart 1 had more momentum.
- **Step 4: energy ledger.** $K_{\text{before}} = \tfrac12(2)(3)^2 + \tfrac12(4)(1)^2 = 9 + 2 = 11$ J. $K_{\text{after}} = \tfrac12(6)(0.33)^2 \approx 0.33$ J. About **10.7 J** became heat, sound, and deformation.

Notice that nearly all the kinetic energy vanished while the momentum total stayed at $+2$ kg·m/s the whole time. *Momentum is not lost in inelastic collisions. Kinetic energy is.*

---

### Explosions and Elastic Collisions

#### Worked Example 2: an explosion

A 3 kg cart is at rest with a compressed spring between two halves, held by a thread. The thread burns. The 1 kg piece flies off at $-6$ m/s. Find the velocity of the 2 kg piece and the kinetic energy released.

|  | mass (kg) | $v_{\text{before}}$ | $p_{\text{before}}$ | $v_{\text{after}}$ | $p_{\text{after}}$ |
| --- | --- | --- | --- | --- | --- |
| Piece 1 | 1 | 0 | 0 | $-6$ | $-6$ |
| Piece 2 | 2 | 0 | 0 | $v$ | $2v$ |

- **Step 1: conservation.** Everything started at rest, so total $p_{\text{before}} = 0$. Then $-6 + 2v = 0$.
- **Step 2: solve.** $v = +3$ m/s. The pieces move in opposite directions because their momenta must cancel.
- **Step 3: energy.** $K_{\text{after}} = \tfrac12(1)(36) + \tfrac12(2)(9) = 18 + 9 = 27$ J, from $K_{\text{before}} = 0$. The 27 J came from energy stored in the spring. An explosion is an inelastic collision played in reverse: kinetic energy *increases*, but momentum is still conserved.
- **Pattern worth remembering.** The lighter piece got the bigger speed (6 vs 3 m/s). Equal and opposite momenta with half the mass means twice the speed.

#### Why elastic collisions need an extra idea

For an elastic collision, momentum and kinetic energy are both conserved. That gives one linear equation and one *quadratic* equation (velocities squared). Solving quadratics is clumsy and gives an extra answer that means "nothing happened". A short trick removes the quadratic.

Let object 1 (mass $m_1$) go from $u_1$ to $v_1$, and object 2 (mass $m_2$) go from $u_2$ to $v_2$.

**Momentum:** $m_1u_1 + m_2u_2 = m_1v_1 + m_2v_2$. Collect each object's terms on its own side:

$$
m_1(u_1 - v_1) = m_2(v_2 - u_2) \quad (A)
$$

**Kinetic energy:** $\tfrac12m_1u_1^2 + \tfrac12m_2u_2^2 = \tfrac12m_1v_1^2 + \tfrac12m_2v_2^2$. Cancel the halves and collect the same way:

$$
m_1(u_1^2 - v_1^2) = m_2(v_2^2 - u_2^2)
$$

Use the fact that $a^2 - b^2 = (a-b)(a+b)$. (Quick check: $5^2 - 3^2 = 16$ and $(5-3)(5+3) = 2\times 8 = 16$.) Then:

$$
m_1(u_1 - v_1)(u_1 + v_1) = m_2(v_2 - u_2)(v_2 + u_2) \quad (B)
$$

Divide (B) by (A). This is allowed whenever the objects actually collide, because then $u_1 \neq v_1$. Everything common cancels:

$$
u_1 + v_1 = v_2 + u_2 \quad\Longrightarrow\quad \boxed{u_1 - u_2 = v_2 - v_1}
$$

In words: **the velocity of 1 relative to 2 before the collision equals the velocity of 2 relative to 1 after it.** The two objects approach each other at some relative speed and separate at the *same* relative speed. This is the **relative-velocity reversal** rule. It is linear, so together with momentum you have two linear equations and can substitute.

#### Worked Example 3: elastic collision

A 1 kg cart at $+6$ m/s hits a 2 kg cart at rest. The collision is elastic. Find both final velocities.

- **Step 1: reversal rule.** $u_1 - u_2 = 6 - 0 = 6$, so $v_2 - v_1 = 6$, which gives $v_2 = v_1 + 6$.
- **Step 2: momentum.** $(1)(6) + (2)(0) = 1\cdot v_1 + 2\cdot v_2$, so $6 = v_1 + 2v_2$.
- **Step 3: substitute** (the ch00.it02 move). $6 = v_1 + 2(v_1 + 6) = 3v_1 + 12$, so $v_1 = -2$ m/s and $v_2 = +4$ m/s.
- **Step 4: check with energy.** $K_{\text{before}} = \tfrac12(1)(36) = 18$ J. $K_{\text{after}} = \tfrac12(1)(4) + \tfrac12(2)(16) = 2 + 16 = 18$ J. ✓

The light cart bounces *backwards* ($-2$ m/s) off the heavier one, and the heavy cart moves forward. The sign tells you the direction without any extra reasoning.

---

### Faded Example

> [!question] Faded Example A: explosion (you finish it)  
> A 4 kg block rests on a frictionless surface and splits into a 1 kg piece and a 3 kg piece. The 1 kg piece moves at $-9$ m/s.
>
> - Total $p_{\text{before}} = \;?$
> - Write the conservation equation and solve for the 3 kg piece's velocity $v$.
> - Find the total kinetic energy after.
>
> Where did that energy come from?

> [!check]- Answer & Why  
> $p_{\text{before}} = 0$ because the block was at rest. Then $(1)(-9) + 3v = 0$, so $v = +3$ m/s. The pieces must carry equal and opposite momenta ($-9$ and $+9$ kg·m/s).
>
> $K_{\text{after}} = \tfrac12(1)(81) + \tfrac12(3)(9) = 40.5 + 13.5 = 54$ J.
>
> The energy was stored inside the block (compressed spring, chemical energy of an explosive). The explosion converts it to kinetic energy. Momentum bookkeeping never needs to know how much was stored. It only constrains the *ratio* of the pieces' velocities.

> [!question] Faded Example B: elastic catch-up (you finish it)  
> A 3 kg cart at $+4$ m/s catches a 1 kg cart ahead of it moving at $+2$ m/s. The bump is elastic.
>
> - Relative velocity before: $u_1 - u_2 = \;?$ So $v_2 - v_1 = \;?$
> - Write the momentum equation.
> - Substitute and solve for $v_1$ and $v_2$.
> - Verify with kinetic energy.

> [!check]- Answer & Why  
> $u_1 - u_2 = 4 - 2 = 2$, so $v_2 = v_1 + 2$.
>
> Momentum: $3(4) + 1(2) = 14 = 3v_1 + v_2$.
>
> Substitute: $14 = 3v_1 + v_1 + 2 = 4v_1 + 2$, so $v_1 = 3$ m/s and $v_2 = 5$ m/s.
>
> Check: $K_{\text{before}} = \tfrac12(3)(16) + \tfrac12(1)(4) = 24 + 2 = 26$ J. $K_{\text{after}} = \tfrac12(3)(9) + \tfrac12(1)(25) = 13.5 + 12.5 = 26$ J. ✓
>
> The catch-up makes physical sense: the rear cart slows (4 to 3) and the front cart speeds up (2 to 5), and the front one ends up faster, so they separate. If you had got $v_2 < v_1$, they would still be overlapping, which is impossible.

---

### Boundary Conditions & Failure Modes

**The ideals are endpoints, not the whole story.** Look at the *relative velocity after* the collision:

| Case | Relative velocity after | Kinetic energy |
| --- | --- | --- |
| Perfectly inelastic | 0 (they move together) | maximum possible loss |
| Real collisions (car bumpers, rubber balls, tennis balls) | smaller than before, but not 0 | partly lost |
| Elastic | exactly reverses | none lost |

Most real collisions fall in the middle. For those, momentum conservation still holds, but you need extra information (such as measured final speeds) to finish. Elastic is an excellent approximation for hard steel balls or air-track gliders with magnetic bumpers.

**Failure modes.**

- **"Every collision conserves kinetic energy."** Refuted by Worked Example 1 and the entry prediction. Two clay lumps that stick lose most of their kinetic energy. Only use the reversal rule if the problem says *elastic*.
- **Using the reversal rule for a stick-together collision.** There the relative velocity afterward is 0, not reversed.
- **Sign slips.** Forgetting the minus on a leftward velocity changes total momentum and gives a wrong answer. Always write the table with signs.
- **Hidden external impulse.** A ball bouncing off a wall changes its own momentum, because the wall pushes on it and the wall is bolted to the Earth. The ball alone is not an isolated system, so don't apply conservation to the ball alone. The same applies if friction or a strong external force acts for a long time *during* the event.
- **Dividing by zero.** The reversal derivation assumed $u_1 \neq v_1$. If nothing changes, there was no collision to analyse.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A 4 kg cart moves at $+3$ m/s toward a 2 kg cart moving at $-3$ m/s on a frictionless track.
>
> (a) They stick together. Find the common velocity and the kinetic energy lost.
>
> (b) Now suppose the same carts instead collide *elastically*. Find both final velocities and show that kinetic energy is unchanged.
>
> (c) In which case (a or b) is the lost-energy answer zero, and why?

> [!check]- Answer & Why  
> **(a)** $p_{\text{before}} = 4(3) + 2(-3) = 12 - 6 = +6$. Then $(4+2)v = 6$, so $v = +1$ m/s. $K_{\text{before}} = \tfrac12(4)(9) + \tfrac12(2)(9) = 18 + 9 = 27$ J. $K_{\text{after}} = \tfrac12(6)(1) = 3$ J. Lost: **24 J**, nearly 90% of it, because the carts nearly cancel each other's motion.
>
> **(b)** $u_1 - u_2 = 3 - (-3) = 6$, so $v_2 = v_1 + 6$. Momentum: $6 = 4v_1 + 2v_2 = 4v_1 + 2v_1 + 12$, so $v_1 = -1$ m/s and $v_2 = +5$ m/s. Check: $K_{\text{after}} = \tfrac12(4)(1) + \tfrac12(2)(25) = 2 + 25 = 27$ J ✓.
>
> **(c)** In (b), the elastic case. The bumpers return the energy that a sticky bumper would dissipate. Momentum is $+6$ kg·m/s in both cases.

> [!question] Transfer: a heavy truck and a light ball  
> A 1000 kg truck moves at $+10$ m/s and hits a stationary 1 kg ball in a perfectly elastic collision. Estimate the ball's speed afterward. Is it more than, less than, or equal to the truck's original speed? Give your reasoning with the reversal rule, then compute it.

> [!check]- Answer & Why  
> Reversal rule: $u_1 - u_2 = 10$, so $v_{\text{ball}} - v_{\text{truck}} = 10$. The truck is so heavy that its velocity barely changes, so $v_{\text{truck}} \approx 10$ and the ball leaves at about $10 + 10 = 20$ m/s: **roughly twice the truck's speed**.
>
> Exactly: $v_{\text{ball}} = v_{\text{truck}} + 10$ and $10{,}000 = 1000\,v_{\text{truck}} + v_{\text{ball}}$, so $1001\,v_{\text{truck}} = 9990$, giving $v_{\text{truck}} \approx 9.98$ m/s and $v_{\text{ball}} \approx 19.98$ m/s.
>
> Why the factor of two: relative to the truck, the ball approaches at 10 m/s and must recede at 10 m/s, and the truck is essentially moving at 10 m/s the whole time. This is the same reason a tennis ball leaves a racket faster than the racket's own speed.

---

### Retention Anchors

**Decision triggers.**

- "Stick together" or "move off together" → one common final velocity.
- "Bursts apart" or "released spring" from rest → total momentum is 0, so the pieces' momenta cancel.
- "Elastic" or "bounce with no energy loss" → add the relative-velocity reversal equation $u_1 - u_2 = v_2 - v_1$.
- Anything else → conserve momentum, then ask what extra information the problem gives.

**Invariants.**

- Total momentum (with signs) is the same before and after, provided no net external impulse acts during the event.
- Kinetic energy is conserved *only* in elastic collisions. It falls in inelastic ones and rises in explosions.

**Common error traps.**

1. Dropping the sign on a negative velocity.
2. Using kinetic energy conservation on a collision that sticks.
3. Applying conservation to a single object that a wall or the ground is pushing on.
4. Getting a final answer where the objects would pass through each other. Always check the physical sense.

**Next:** in the next unit the objects will no longer move along a single line, and the conservation rule will need to be applied direction by direction.

## Momentum in Two Dimensions

## Momentum in Two Dimensions

### Advance Organizer

**Goal:** Solve a collision or break-up that happens on a flat surface, where objects can end up moving in *different directions* from where they started. You will find unknown final speeds and directions using only conservation of momentum, applied one axis at a time.

**Prerequisites, one line each:**

- **Triangles and trigonometry (ch00.it05):** In a right triangle, $a^2 + b^2 = c^2$, and an angle comes from the ratio of two sides via $\tan^{-1}$.
- **Vectors as arrows (ch00.it06):** An arrow can be split into an x-part and a y-part (its *components*), and arrows add by placing them tip to tail.
- **Collisions in one dimension (ch05.it03):** Momentum $p = mv$ is conserved in a collision because the two objects' pushes on each other are equal and opposite.

**Three new ideas:**

1. **Component-wise conservation:** Momentum is conserved separately along x and along y.
2. **Momentum arrow diagram:** A sketch of momentum arrows laid tip to tail, which shows whether your answer is believable.
3. **Speed and direction from components:** Turning final $(v_x, v_y)$ back into one speed and one angle.

**Where this applies:** A *glancing collision* is one where the objects meet off-centre, so they leave in directions different from how they arrived. This unit's procedure also covers cars meeting at an intersection and objects that burst apart. It works when the interaction is brief and nothing external pushes sideways during it.

```mermaid
flowchart TD
    A[Pick axes x and y, and a before/after snapshot] --> B[Write each object's momentum as x and y components]
    B --> C[Equation 1: total px before = total px after]
    B --> D[Equation 2: total py before = total py after]
    C --> E[Solve for at most TWO unknowns]
    D --> E
    E --> F[Speed = sqrt of vx squared plus vy squared; angle = inverse tan of vy over vx]
    F --> G[Check with the arrow diagram]
```

> [!question] Entry Prediction  
> Car A (1000 kg) drives east at 20 m/s. Car B (1500 kg) drives north at 10 m/s. They meet at an intersection and lock together. A student reasons: "Momentum of A is 20 000, momentum of B is 15 000, total is 35 000. The wreck has mass 2500 kg, so it moves at 35 000 ÷ 2500 = 14 m/s." Without calculating anything new, predict: is 14 m/s too big, too small, or right? And which way does the wreck slide?
>
> > [!check]- Answer & Why  
> > **Too big**, and the direction is **between east and north** (north-east). The student added two *magnitudes* as if both arrows pointed the same way. Momentum is a vector, so a car heading east and a car heading north contribute along different axes. Their sum is the diagonal of a right triangle, which is shorter than the two sides added. The correct speed is 10 m/s, found below.

### Conceptual Why + Worked Example

**Why each axis is conserved separately.** In 1D you saw that the two objects push on each other with equal and opposite forces, so their *impulses* (force × time) cancel and total momentum stays fixed. In 2D that push is an arrow, and an arrow that is equal and opposite to another cancels in *every* component. The x-parts cancel and the y-parts cancel. So if nothing outside pushes sideways during the collision:

$$
p_{x,\text{before}} = p_{x,\text{after}}, \qquad p_{y,\text{before}} = p_{y,\text{after}}
$$

This is the same idea as projectiles (ch01.it05). There, horizontal and vertical motion ran independently and time linked them. Here, x-momentum and y-momentum are bookkept independently, and the single event linking them is the collision.

**Refuting "magnitudes just add."** Take two identical 1000 kg cars meeting *head-on* at 20 m/s each. Choose east as $+x$:

$$
p_{\text{total}} = (+20\,000) + (-20\,000) = 0
$$

If magnitudes simply added you would get 40 000, yet we know the locked-together wreck stops dead. Direction is part of the quantity, so the signs carry it.

#### Worked Example: the intersection crash

**Step 1: Frame and snapshot.** East is $+x$, north is $+y$. "Before" is just before contact and "after" is just after the cars lock. The crash is brief, so friction from the road has no time to change momentum noticeably.

**Step 2: Components of each object.**

| Object | Mass | Velocity | $p_x = mv_x$ | $p_y = mv_y$ |
| --- | --- | --- | --- | --- |
| Car A | 1000 kg | $(+20, 0)$ m/s | $+20\,000$ | $0$ |
| Car B | 1500 kg | $(0, +10)$ m/s | $0$ | $+15\,000$ |
| **Total before** |  |  | **+20 000** | **+15 000** (kg·m/s) |

*Why a table:* it keeps the two axes from mixing and makes every sign visible.

**Step 3: One equation per axis.** After locking, the wreck has mass $2500$ kg and unknown velocity $(v_x, v_y)$.

$$
x:\; 2500\,v_x = 20\,000 \;\Rightarrow\; v_x = +8.0 \text{ m/s}
$$

$$
y:\; 2500\,v_y = 15\,000 \;\Rightarrow\; v_y = +6.0 \text{ m/s}
$$

*Why this works:* each equation holds one unknown, so there is nothing to eliminate.

**Step 4: Speed and direction from components.** The wreck's velocity is an arrow with an 8.0 east part and a 6.0 north part:

$$
v = \sqrt{8.0^2 + 6.0^2} = \sqrt{100} = 10 \text{ m/s}, \qquad \theta = \tan^{-1}\!\left(\frac{6.0}{8.0}\right) = 36.9^\circ \text{ north of east}
$$

**Step 5: Check with the arrow diagram.** Lay the momentum arrows tip to tail. The total must close the triangle.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 420 260" role="img" aria-labelledby="t1 d1" style="max-width:100%;height:auto">  
 <title id="t1">Momentum arrow diagram for the intersection crash (svg_diagram)</title>  
 <desc id="d1">Arrow p_A of 20000 points east. From its tip, arrow p_B of 15000 points north. The total arrow from the start to the tip of p_B has magnitude 25000 at 36.9 degrees above east.</desc>  
 <line x1="60" y1="200" x2="260" y2="200" stroke="`#2b6cb0`" stroke-width="3" marker-end="url(#aBlue)" />  
 <line x1="260" y1="200" x2="260" y2="50" stroke="`#c05621`" stroke-width="3" marker-end="url(#aOrange)" />  
 <line x1="60" y1="200" x2="260" y2="50" stroke="`#2f855a`" stroke-width="3" stroke-dasharray="6 4" marker-end="url(#aGreen)" />  
 <text x="130" y="225" fill="currentColor" font-size="13" font-family="sans-serif">p_A = 20 000 (east)</text>  
 <text x="272" y="130" fill="currentColor" font-size="13" font-family="sans-serif">p_B = 15 000</text>  
 <text x="272" y="146" fill="currentColor" font-size="13" font-family="sans-serif">(north)</text>  
 <text x="62" y="110" fill="currentColor" font-size="13" font-family="sans-serif">total = 25 000</text>  
 <text x="62" y="126" fill="currentColor" font-size="13" font-family="sans-serif">at 36.9°</text>  
 <text x="60" y="20" fill="currentColor" font-size="12" font-family="sans-serif">Scale: 10 px per 1000 kg·m/s</text>  
</svg>

The 3-4-5 shape gives $|p_{\text{total}}| = \sqrt{20\,000^2 + 15\,000^2} = 25\,000$ kg·m/s. Divide by $2500$ kg to get $10$ m/s, matching Step 4. The unit is also right: $\text{kg·m/s} \div \text{kg} = \text{m/s}$. Finally, the diagonal (25 000) is shorter than the 35 000 the student got by adding magnitudes.

*Energy sanity check:* kinetic energy before is $\tfrac12(1000)(20)^2 + \tfrac12(1500)(10)^2 = 275\,000$ J. After it is $\tfrac12(2500)(10)^2 = 125\,000$ J. Locking together loses energy, which is allowed. A result with *more* energy afterwards would signal an error.

### Faded Example

**Scenario:** Two identical pucks (2.0 kg each) sit on frictionless ice. Puck B is at rest. Puck A slides along $+x$ at 4.0 m/s and strikes B off-centre. Afterwards A moves with velocity $(+2.0, +1.5)$ m/s. Find B's velocity (speed and direction).

| Step | Work |
| --- | --- |
| 1. Frame | $+x$ along A's original path, $+y$ perpendicular on the ice. Snapshot: just before and just after contact. *(done)* |
| 2. Before | $p_x = 2.0(4.0) + 2.0(0) = 8.0$; $p_y = 0$ kg·m/s *(done)* |
| 3. x-equation | $8.0 = 2.0(2.0) + 2.0\,v_{Bx}$, so $v_{Bx} =$ **___** |
| 4. y-equation | $0 = 2.0(\_\_\_) + 2.0\,v_{By}$, so $v_{By} =$ **___** |
| 5. Speed and direction of B | **___** |
| 6. Check | Compare kinetic energy before and after. |

> [!question] Fill in Steps 3 to 6, then open the key.
>
> > [!check]- Answer & Why  
> > **Step 3:** $8.0 = 4.0 + 2.0\,v_{Bx}$, so $v_{Bx} = +2.0$ m/s.  
> > **Step 4:** A's y-velocity is $+1.5$, so $0 = 2.0(1.5) + 2.0\,v_{By}$, giving $v_{By} = -1.5$ m/s. The minus sign matters: the puck started with zero y-momentum, so if A leaves with upward (+y) momentum, B must carry away an equal *downward* amount.  
> > **Step 5:** $v_B = \sqrt{2.0^2 + 1.5^2} = 2.5$ m/s, at $\tan^{-1}(1.5/2.0) = 36.9^\circ$ **below** the +x axis. Here the signs of the components give the quadrant, so the angle must be stated relative to an axis.  
> > **Step 6:** Before, $K = \tfrac12(2.0)(4.0)^2 = 16$ J. After, $K = \tfrac12(2.0)(2.5)^2 \times 2 = 12.5$ J. Energy decreased, so the collision is possible and slightly inelastic. The pucks leave symmetrically about the original line, just as the sideways momenta cancel.

### Boundary Conditions & Failure Modes

**1. Two equations fix only two unknowns.** In the crash, "locking together" removed two unknowns because both cars shared one velocity. In a non-sticking glancing collision there are four unknowns ($v_{Ax}, v_{Ay}, v_{Bx}, v_{By}$) but still only two momentum equations. You need more information: *one* final angle or speed, or elasticity (kinetic energy conserved, which adds a third equation), plus one more fact. Without enough information the problem has many valid answers.

**2. An external push on one axis.** If a puck hits a smooth fixed wall, the wall pushes the puck *perpendicular* to itself. Momentum along the wall is still conserved, but momentum perpendicular to it is not, because the wall is an outside force on that axis. Conservation holds only for axes along which no outside impulse acts.

**3. A slow collision.** If friction or another outside force acts for a long time during the contact, the "brief collision" assumption fails and the before/after totals no longer match.

**4. Typical slips.**

| Slip | Symptom | Fix |
| --- | --- | --- |
| Adding magnitudes | Final speed larger than the arrow-diagram diagonal | Add components, not lengths |
| Dropped minus sign | B moves the wrong way | Write the sign next to every component in the table |
| Bare $\tan^{-1}$ | Angle in the wrong quadrant | State the angle relative to a named axis, using the signs |
| Using speed in $mv$ | Wrong $p_x$, $p_y$ | Use components $mv_x$, $mv_y$ |

> [!question] Quick Boundary Check  
> Two 1.0 kg pucks collide on ice and do *not* stick. You know both initial velocities and B's final speed only. Can momentum conservation alone give A's final velocity?
>
> > [!check]- Answer & Why  
> > **No.** You would have 3 unknowns left ($v_{Ax}, v_{Ay}$, and B's direction) but only 2 equations. A third relation, such as B's exit angle or elasticity, is required. Counting unknowns against equations before solving tells you if the problem is solvable.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> A 0.20 kg puck slides east at 3.0 m/s. A 0.40 kg puck slides *south* at 2.0 m/s. They collide at a point and stick together. Using east as $+x$ and north as $+y$, find the speed and direction of the combined pucks. Draw the momentum arrow diagram and check it.
>
> > [!check]- Answer & Why  
> > **Before:** $p_x = 0.20(3.0) = +0.60$; $p_y = 0.40(-2.0) = -0.80$ kg·m/s.  
> > **After** (mass $0.60$ kg): $v_x = 0.60/0.60 = +1.0$ m/s; $v_y = -0.80/0.60 = -1.33$ m/s.  
> > **Speed:** $\sqrt{1.0^2 + 1.33^2} = 1.67$ m/s. **Direction:** $\tan^{-1}(1.33/1.0) = 53.1^\circ$ **south of east**. The minus sign on $p_y$ is what puts the result in the south-east quadrant.  
> > **Arrow check:** the legs 0.60 (east) and 0.80 (south) form a 3-4-5 triangle, so $|p| = 1.00$ kg·m/s, and $1.00/0.60 = 1.67$ m/s. This agrees with the component result.

> [!question] Transfer: A Break-up  
> A 4.0 kg object floats at rest in space and bursts into three pieces. A 1.0 kg piece flies off along $+x$ at 6.0 m/s. A 2.0 kg piece flies off along $+y$ at 3.0 m/s. Find the speed and direction of the remaining 1.0 kg piece.
>
> > [!check]- Answer & Why  
> > The object started at rest, so total momentum before is $(0, 0)$ and must stay $(0, 0)$ after, even though this is an explosion rather than a collision. The same axis-by-axis conservation applies.  
> > **x:** $0 = 1.0(6.0) + 2.0(0) + 1.0\,v_x$, so $v_x = -6.0$ m/s.  
> > **y:** $0 = 1.0(0) + 2.0(3.0) + 1.0\,v_y$, so $v_y = -6.0$ m/s.  
> > **Speed:** $\sqrt{6.0^2 + 6.0^2} = 8.5$ m/s, directed $45^\circ$ below the $-x$ axis (toward negative x and negative y), i.e. exactly opposite to the combined direction of the other two pieces' momenta. The 1.0 kg piece must carry away the momentum that balances the other two. Two unknowns, two equations: the procedure holds.

### Retention Anchors

**Decision triggers:**

- *Objects meet, lock, or burst apart on a flat surface, briefly, with no outside sideways push?* Use two conservation equations, one per axis.
- *Need a final speed or angle?* Get $(v_x, v_y)$ first, then $\sqrt{v_x^2 + v_y^2}$ and $\tan^{-1}(|v_y|/|v_x|)$, with the angle named relative to an axis.
- *More than two unknowns?* Stop and ask which extra fact you have (sticking, elasticity, an angle).

**Invariants:**

- For each axis with no outside impulse, total momentum before equals total momentum after.
- Components are signed; magnitudes alone never add.
- The total-momentum arrow closes the tip-to-tail triangle.

**Common error traps:**

- "Magnitudes just add" fails whenever directions differ, and head-on equal cars sum to zero.
- Two equations cannot pin down four unknowns.
- A wall or other outside force destroys conservation along its own axis.

## Centre of Mass

## Centre of Mass

### Advance Organizer

**Where this fits.** Earlier in this chapter you used momentum conservation to compare two snapshots: just before and just after a collision. That tells you the velocities afterwards, but not where the whole system travels as time passes. This unit gives you one tracking point for an entire system, the **centre of mass**. That point moves simply even when the insides are chaotic.

**The problem it solves.** A firework shell bursts into dozens of fragments flying in every direction. Following each fragment is hopeless. Yet one special point, an average of all the fragments' positions, keeps flying along the same smooth curve the intact shell would have followed.

**Two refreshers (one sentence each).**

- *ch01.it05:* Horizontal and vertical motion of a projectile run independently on one shared clock, so fall time depends only on the vertical motion.
- *ch05.it02:* Third-law pair forces are equal, opposite and last equally long, so total momentum of the interacting bodies changes only if something outside pushes.

**Three ideas this unit adds.**

1. **Mass-weighted average position**: the centre of mass is a calculated point, found by averaging positions with heavier bodies counting more.
2. **Total momentum = $M\vec v_{cm}$**: the system's momentum equals that of one particle with the total mass moving at the centre's velocity.
3. **Only external force accelerates the centre**: pushes between members of the system cannot change the centre's motion.

### Entry Prediction

> [!question] Commit before reading on  
> A 2 kg shell flies along a parabola over flat ground. Air resistance is negligible. Had it not burst, it would have landed **80 m** from the launch point. At the very top of its flight it bursts into two equal 1 kg pieces. Piece **A** has no horizontal motion after the burst, so it drops straight down and lands **40 m** from the launch point. Piece **B** keeps flying forward.
>
> Where does B land?  
> (a) 80 m, as if nothing happened to it  
> (b) 120 m  
> (c) 160 m  
> (d) It can't be determined without knowing the burst speeds

> [!check]- Answer & Why  
> **(b) 120 m.** The intact shell would have landed at 80 m. The pieces' average landing position stays at 80 m, and A landed 40 m short of that. So B must land 40 m beyond it: $(40 + 120)/2 = 80$. Option (d) is the tempting trap. The burst speeds look necessary, but the average-position idea lets you skip them entirely. Section 4b rebuilds this carefully, including the conditions under which it holds.

### Intuition to Formalism (Concreteness Fading)

#### Step 1. Concrete: two masses on a ruler

Take a very light ruler, which we treat as massless. Fix a 2 kg lump at the 0 m mark and a 6 kg lump at the 4 m mark. Rest the ruler on a fingertip. By experiment it balances at the **3 m** mark, three metres from the light lump and only one metre from the heavy one.

Now compute a *mass-weighted average position*. Multiply each position by its mass, add, and divide by the total mass:

$$
x_{cm} = \frac{2\cdot 0 + 6\cdot 4}{2+6} = \frac{24\ \text{kg·m}}{8\ \text{kg}} = 3\ \text{m}
$$

The units work: kg·m ÷ kg = m. The result is pulled toward the heavier lump. The distances also follow a pattern: $2\times 3 = 6\times 1 = 6$ kg·m.

*Why does balancing follow this arithmetic?* The honest answer needs rotation ideas that come in a later chapter. For now, treat the balance as a pointer and the **formula as the definition**. This unit tests what that definition predicts about *motion*.

#### Step 2. Representational: a worked table in two dimensions

**Worked example.** Three lumps sit at 2 kg at $(0,0)$, 3 kg at $(4,0)$ and 5 kg at $(0,6)$, with coordinates in metres. Find the centre of mass.

| Body | $m$ (kg) | $x$ (m) | $y$ (m) | $m\,x$ (kg·m) | $m\,y$ (kg·m) |
| --- | --- | --- | --- | --- | --- |
| 1 | 2 | 0 | 0 | 0 | 0 |
| 2 | 3 | 4 | 0 | 12 | 0 |
| 3 | 5 | 0 | 6 | 0 | 30 |
| **Sum** | **10** |  |  | **12** | **30** |

1. **List each body's mass and coordinates.** Positions are vectors, so each component (x and y) is averaged separately.
2. **Multiply mass × coordinate in each row.** This is the weighting step: a body with more mass counts more.
3. **Add each column.** This gives $M = 10$ kg, $\sum m x = 12$ kg·m and $\sum m y = 30$ kg·m.
4. **Divide each sum by $M$.** $x_{cm} = 12/10 = 1.2$ m and $y_{cm} = 30/10 = 3.0$ m.
5. **Sense-check.** An average must lie between the smallest and largest value in each axis. $1.2$ is between 0 and 4, and $3.0$ is between 0 and 6. The point is pulled up toward the 5 kg lump, as expected.

> [!question] Faded example: finish the table  
> Three lumps sit at 1 kg at $(0,0)$, 1 kg at $(4,0)$ and 2 kg at $(0,3)$. Steps 1–3 are done: $M = 4$ kg and $\sum m x = 4$ kg·m. Complete $\sum m y$, then find $(x_{cm}, y_{cm})$ and run the sense-check.

> [!check]- Answer & Why  
> $\sum m y = 1\cdot 0 + 1\cdot 0 + 2\cdot 3 = 6$ kg·m. So $x_{cm} = 4/4 = 1$ m and $y_{cm} = 6/4 = 1.5$ m, giving $(1,\ 1.5)$. Sense-check: 1 is between 0 and 4, and 1.5 is between 0 and 3. The point sits closer to the heavy 2 kg lump than the midpoint of the three would. Each component is averaged on its own, which is why the work stays arithmetic.

#### Step 3. Abstract: the rule

For bodies with masses $m_1, m_2, \dots$ at position vectors $\vec r_1, \vec r_2, \dots$ and total mass $M = m_1 + m_2 + \cdots$:

$$
\vec r_{cm} = \frac{m_1\vec r_1 + m_2\vec r_2 + \cdots}{M} = \frac{\sum m_i \vec r_i}{M}
$$

In components, $x_{cm} = \sum m_i x_i / M$ and $y_{cm} = \sum m_i y_i / M$. For a continuous object, slice it into thin strips, each treated as a small mass, and add up as before. For a *uniform* object with a centre of symmetry, such as a uniform rod's middle, the average lands on that centre.

### First-Principles Mechanism & Misconceptions

#### 4a. From a position average to a force law

Ask what happens as time passes. Over a short interval $\Delta t$, each body's position changes by its own $\Delta\vec r_i$ (new minus old). The masses stay fixed. Rearrange the definition to $M\vec r_{cm} = \sum m_i\vec r_i$. Then the changes obey

$$
M\,\Delta\vec r_{cm} = \sum m_i\,\Delta\vec r_i.
$$

Divide both sides by $\Delta t$. Each side becomes a rate of change of position, which is a velocity:

$$
M\vec v_{cm} = \sum m_i\vec v_i = \vec P
$$

**Concept 2: total momentum $= M\vec v_{cm}$.**

Apply the same move to velocities. The rate of change of velocity is acceleration, and Newton's second law gives each body's $m_i\vec a_i$ as the net force on it:

$$
M\vec a_{cm} = \sum m_i\vec a_i = \sum(\text{net force on body } i)
$$

Split each body's net force into two kinds. **External** forces are pushes or pulls from agents outside the chosen system, such as Earth's gravity, the ground or a hand. **Internal** forces are pushes between members of the system. Internal forces come in third-law pairs: A pushes B with $\vec F$, and B pushes A with $-\vec F$. Both bodies are in your sum, so each pair adds to zero.

$$
\boxed{M\vec a_{cm} = \vec F_{ext,\,total}}
$$

**Concept 3: only external force accelerates the centre.** This is the same fact as ch05.it02. If $\vec F_{ext,total} = 0$, then $\vec v_{cm}$ and $\vec P$ are constant.

```mermaid
graph TD
  A["Each body: m_i a_i = external force + internal force"] --> B["Add up over all bodies in the chosen system"]
  B --> C["Internal forces are third-law pairs: equal, opposite, both inside the sum, so they total zero"]
  B --> D["External forces do not pair up inside the system, so they remain"]
  C --> E["M a_cm = total external force"]
  D --> E
  E --> F["No external force: v_cm constant and P constant"]
  E --> G["Only gravity: a_cm = g, so the centre follows a parabola"]
```

A subtlety from ch02.it03 matters here. Third-law partners act on *different bodies*, so they never cancel on a single body. That is exactly why each piece of an exploding shell speeds up. They cancel only after you choose a system that contains *both* bodies.

#### 4b. Worked trace: the entry-prediction shell

**Given** (take $g = 9.8$ m/s²): a 2 kg shell with horizontal speed 20 m/s, an apex 19.6 m up and 40 m from launch, and an intact range of 80 m. At the apex it bursts into two 1 kg pieces. Piece A has horizontal speed 0, and both pieces have zero vertical speed right after the burst.

1. **Check that the burst fits momentum.** Before the burst, horizontal momentum is $2\times 20 = 40$ kg·m/s. After it, $1\cdot 0 + 1\cdot v_B = 40$, so $v_B = 40$ m/s forward.
2. **Check the centre's velocity.** $v_{cm} = (1\cdot 0 + 1\cdot 40)/2 = 20$ m/s. The burst did not change it, because the burst forces are internal.
3. **Find the external force.** Only gravity acts, with $m g$ on each piece. The sum is $(1+1)g = M g$, so $\vec a_{cm} = \vec g$, exactly the intact shell's acceleration. The centre also starts at the same point with the same velocity, so it follows the same parabola.
4. **Compare fall times.** Both pieces start 19.6 m up with zero vertical speed, so both fall for $t = \sqrt{2(19.6)/9.8} = 2$ s. This is the shared clock from ch01.it05.
5. **Landing points.** A lands at 40 m. B lands at $40 + 40\times 2 = 120$ m. Their average is $(40+120)/2 = 80$ m, the intact landing point.

**Payoff.** Once you know the centre lands at 80 m and A lands at 40 m, B's landing follows without any burst speeds. Solve $(40 + x_B)/2 = 80$ to get $x_B = 120$ m.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 240" role="img" aria-label="(svg_diagram) Shell burst at apex: pieces A and B, with centre of mass on the original parabola" style="max-width:100%;height:auto;font-family:sans-serif">  
<title>(svg_diagram) Shell burst at apex: the centre of mass stays on the intact shell's parabola</title>  
<line x1="10" y1="200" x2="350" y2="200" stroke="currentColor" stroke-opacity="0.5" />  
<path d="M20 200 Q120 44 220 200" fill="none" stroke="currentColor" stroke-opacity="0.6" stroke-dasharray="5 4" />  
<path d="M120 122 Q220 122 320 200" fill="none" stroke="`#2b6cb0`" stroke-width="1.5" />  
<line x1="120" y1="122" x2="120" y2="200" stroke="`#c05621`" stroke-width="1.5" />  
<line x1="120" y1="141" x2="220" y2="141" stroke="currentColor" stroke-opacity="0.5" stroke-dasharray="2 3" />  
<circle cx="120" cy="122" r="4" fill="currentColor" />  
<circle cx="120" cy="141" r="4" fill="`#c05621`" />  
<circle cx="220" cy="141" r="4" fill="`#2b6cb0`" />  
<circle cx="170" cy="141" r="4" fill="none" stroke="currentColor" stroke-width="2" />  
<circle cx="120" cy="200" r="4" fill="`#c05621`" />  
<circle cx="320" cy="200" r="4" fill="`#2b6cb0`" />  
<circle cx="220" cy="200" r="4" fill="none" stroke="currentColor" stroke-width="2" />  
<text x="120" y="110" font-size="10" text-anchor="middle" fill="currentColor">burst at apex</text>  
<text x="170" y="164" font-size="10" text-anchor="middle" fill="currentColor">centre, 1 s after burst</text>  
<text x="120" y="216" font-size="10" text-anchor="middle" fill="currentColor">A: 40 m</text>  
<text x="220" y="216" font-size="10" text-anchor="middle" fill="currentColor">centre: 80 m</text>  
<text x="320" y="216" font-size="10" text-anchor="middle" fill="currentColor">B: 120 m</text>  
<text x="190" y="20" font-size="10" fill="currentColor">dashed: path of the intact shell</text>  
<text x="190" y="34" font-size="10" fill="`#c05621`">orange: piece A</text>  
<text x="190" y="48" font-size="10" fill="`#2b6cb0`">blue: piece B</text>  
</svg>

*Reading the diagram:* at any instant, the open circle (centre) sits on the dashed path, midway between A and B because their masses are equal. At landing, A and B are 40 m behind and 40 m ahead of the intact landing point.

#### 4c. Boundary conditions: when the prediction stops working

| Assumption behind $M\vec a_{cm} = \vec F_{ext}$ | If it fails |
| --- | --- |
| Every piece is included in the system | A piece you left out pushes the others from outside, so its pushes count as external. |
| Total mass in the system stays constant | Mass leaving the system carries momentum away, so keep the exhaust and the rocket in the same system. |
| Only gravity (the known external force) acts | Ground contact, drag or wind pushes pieces differently, so the centre leaves the parabola. |

#### 4d. Misconception 1: "the centre of mass must lie inside the material"

> [!question] Predict  
> Four equal 1 kg beads form a ring: at $(1,0)$, $(0,1)$, $(-1,0)$ and $(0,-1)$ m. A friend says the centre of mass must be on one of the beads, or at least on the ring. Where does the definition put it?

> [!check]- Answer & Why  
> $\sum m x = 1(1 + 0 - 1 + 0) = 0$ and $\sum m y = 1(0 + 1 + 0 - 1) = 0$, so the centre is at $(0,0)$, which is empty space in the middle of the ring. The rule is an average of positions, and averages need not coincide with any sample. The average of 1 and 3 is 2, not a number you started with.

**Refute with a second case.** Treat a right-angle boomerang as two uniform 1 kg arms along the x and y axes, each 4 m long. By symmetry, each arm acts like a point at its middle, at $(2,0)$ and $(0,2)$. The average is $(1,1)$, which has $x \neq 0$ and $y \neq 0$, so it is off both arms, in the crook.

**Repair.** The centre of mass is a *calculated position*, not a piece of material. A thrown hoop tumbles, but its empty centre follows a smooth parabola (the tumbling itself belongs to the rotation chapters). The laws $\vec P = M\vec v_{cm}$ and $M\vec a_{cm} = \vec F_{ext}$ apply to that empty point just as well.

#### 4e. Misconception 2: "internal forces can shift an isolated system's centre"

> [!question] Predict  
> A 60 kg person stands at the left end of a 6 m, 120 kg uniform raft floating on still water, with water drag negligible. The person walks to the right end. The raft slides backward. A classmate argues: "Her feet pushed the raft, so the system's centre must have moved." Using the centre-of-mass rule, how far does the raft slide?

> [!check]- Answer & Why  
> **2 m backward.** The system is person + raft. The vertical external forces (weight and the water's upward push) cancel, and drag is negligible, so there is no horizontal external force. Put the raft's middle at $x = 0$, so the person starts at $-3$ m. $x_{cm} = (60(-3) + 120(0))/180 = -1$ m. After the walk, the raft's middle is at $d$ and the person is at $d + 3$, so $x_{cm} = (60(d+3) + 120d)/180 = d + 1$. The centre cannot move, so $d + 1 = -1$ and $d = -2$ m. The person ends at $x = +1$ m, a net 4 m, not 6 m, relative to the water. Check: $60 \times 4 = 120 \times 2 = 240$ kg·m.

**Repair.** The foot-raft push is a third-law pair. It moves *parts* in opposite directions (the raft back, the person forward) while the mass-weighted average stays put. The centre moves only with an external force. If the water dragged on the raft, the centre would move and this result would fail.

### Contrasting Cases

Ask one question of every case: *besides gravity, does any push on the chosen system come from outside it?*

| Case | Internal event | External forces besides gravity | What the centre does |
| --- | --- | --- | --- |
| **1. Burst sideways at apex** (worked in 4b) | A drops, B shoots forward at 40 m/s | None | Stays on the intact shell's parabola; lands at 80 m |
| **2. Burst up/down at apex**: A goes down at 10 m/s, B goes up at 10 m/s, both keep 20 m/s horizontally | Vertical ±10 m/s kick | None until a piece lands | Still on the parabola: the $\pm 10t$ vertical shifts cancel in the average |
| **3. Two skaters pull on a rope on frictionless ice** | Rope tension (internal pair) | Weight and ice push cancel vertically; no horizontal force | Stays exactly where it began |
| **Non-example: Case 2 after A lands** (about 1.2 s after the burst; B lands about 3.3 s after) | Same burst | **Ground pushes A**, which is external | The prediction ends. The ground's force changes $\vec a_{cm}$, and B's landing no longer follows the simple rule |

**Pattern.** Cases 1–3 never meet an outside push, so internal chaos drops out. In the non-example, a fragment touches the ground, and the target mental model ends. Wind drag would end it too: it acts differently on a flat fragment than on a compact one, and it is external.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> From memory, write the 3–4 line chain that leads from "each body obeys $m_i\vec a_i = $ net force" to $M\vec a_{cm} = \vec F_{ext}$. Say where the third law enters and why cancellation needs a system containing both bodies of a pair.

> [!check]- Answer & Why  
> Add the equations: $\sum m_i\vec a_i = M\vec a_{cm}$ equals the sum of all net forces. Split each body's net force into external and internal parts. Internal forces come in third-law pairs: equal and opposite. Because both bodies are in your sum, each pair totals zero. Only external forces remain: $M\vec a_{cm} = \vec F_{ext,total}$. A pair never cancels on a single body, because its two forces act on different bodies. It cancels only when both bodies belong to the system you add over.

> [!question] 2. Discrimination  
> For each case, is the stated system's centre-of-mass velocity constant (ignoring gravity)? Give the one-line reason.  
> (i) An astronaut drifts in deep space, tosses a wrench, and the system is astronaut + wrench.  
> (ii) A firework's fragments fly after one fragment hits a tree, and the system is all fragments.  
> (iii) A car speeds up on a level road, and the system is the car.

> [!check]- Answer & Why  
> (i) **Constant.** The toss force is an internal pair, and no outside force acts. (ii) **Not constant.** The tree's push on one fragment is external to the fragment system. (iii) **Not constant.** The engine's forces are internal to the car, so the car accelerates only because the road pushes it forward on the tyres, and the road is external. In each case, ask what is outside the chosen system and pushing it.

> [!question] 3. Novel transfer  
> Two skaters on frictionless ice, 50 kg at $x = 0$ and 70 kg at $x = 6$ m, are at rest. They pull toward each other on a rope until they meet. At what $x$ do they meet, and how far does each travel?

> [!check]- Answer & Why  
> $x_{cm} = (50\cdot 0 + 70\cdot 6)/120 = 3.5$ m. Rope tension is internal, weight and ice push cancel vertically, and no horizontal external force exists. The centre starts at rest, so it stays at 3.5 m. They meet there. The 50 kg skater travels 3.5 m and the 70 kg skater 2.5 m. The lighter skater moves further. Check: $50 \times 3.5 = 70 \times 2.5 = 175$ kg·m.

> [!question] 4. Spiral link  
> A 3 kg shell would land 90 m from launch. At its apex it bursts into a 2 kg piece that drops straight down and a 1 kg piece that continues forward. (a) Where does each piece land? (b) Why do both reach the ground at the same time? (c) The burst pushes the 2 kg piece with force $\vec F$ and the 1 kg piece with $-\vec F$. These act on different bodies, so why do they not change $\vec a_{cm}$?

> [!check]- Answer & Why  
> (a) The apex is at 45 m, so the 2 kg piece lands at **45 m**. The centre lands at 90 m, so $(2\cdot 45 + 1\cdot x)/3 = 90$, giving $x = \mathbf{180\ m}$ for the 1 kg piece. (b) Both start at apex height with zero vertical speed, and vertical motion does not depend on horizontal speed, so they fall for the same time on the same clock (ch01.it05). (c) Each force is real and unbalanced *on its own piece*, which is why the pieces' motions change (ch02.it03: pairs act on different bodies). Add both pieces into one system and the pair sums to $\vec F + (-\vec F) = 0$, so only gravity remains in $\vec F_{ext}$.

### Retention Anchors

**Lean primitives**

- $\vec r_{cm} = \sum m_i\vec r_i / M$ is a *calculated* mass-weighted average, and it can lie in empty space.
- $\vec P = \sum m_i\vec v_i = M\vec v_{cm}$.
- $M\vec a_{cm} = \vec F_{ext,total}$: only outside pushes accelerate the centre.

**Causal edges**

- Position average, taken as a rate of change, gives $\vec P = M\vec v_{cm}$. Taken again, it gives $M\vec a_{cm} = \vec F_{ext}$.
- Third-law pairs inside one chosen system sum to zero, so internal forces drop out.
- Only gravity acting means $\vec a_{cm} = \vec g$, so the centre keeps the intact object's parabola, even through a burst.

**Refuted misconceptions**

- The centre of mass need not lie inside the material (ring: $(0,0)$; boomerang: $(1,1)$).
- Internal forces move the parts but not the centre (raft: the person gains 4 m, the raft loses 2 m, and the centre stays at $-1$ m).

**Boundary:** the parabola prediction ends when a fragment touches the ground or anything external, or when drag matters. The pieces must all be in the system, and the mass must stay constant.

**Bridge:** ch05.it06 chains momentum and energy by choosing which conservation law applies to each event.

## Chaining Momentum and Energy

## Chaining Momentum and Energy

### Advance Organizer

**Goal:** Solve a problem that has two phases by splitting it into **stages** and choosing **one conservation law per stage**, with a reason for each choice. The classic example is a *ballistic pendulum*: a bullet embeds in a hanging block, and the block swings up.

**Quick refreshers.** From "Which Tool: Forces or Energy?": energy suits motion where only gravity or springs do work, and forces suit everything else. From "Collisions and Explosions in One Dimension": when objects interact only with each other, total momentum $\sum m\vec v$ stays the same, and a perfectly inelastic collision is one where the objects stick together.

**Two ideas introduced here:**

1. **Splitting a process into stages.** Cut the story at the moment the physics *changes character*.
2. **One justified law per stage.** Each stage gets the law that its forces actually allow, and you must say why.

**Use this procedure when** a problem has a sudden, short event (a collision or a catch) followed by a slower motion (a swing, a slide, or a spring compression), and you want a speed or height.

---

### Entry Prediction

A 0.010 kg bullet moving at 400 m/s embeds in a 1.990 kg block hanging on a string. A student says: "The bullet carried $\tfrac12 mv^2 = 800\ \text{J}$ of kinetic energy, and the swing turns all of it into gravitational potential energy $(m+M)gh$." Using the student's claim, how high does the block rise? Is that believable for a string 1.5 m long?

> [!question] Predict, then open  
> Compute $h$ from the student's claim before opening the answer.
>
> > [!check]- Answer & Why  
> > The total mass is $2.000\ \text{kg}$, so $h = \dfrac{800}{2.000 \times 9.8} \approx 40.8\ \text{m}$. A 1.5 m string cannot lift the block even 3.0 m (a full swing to the top). The claim fails because it uses *one* law (energy) across the *whole* event. The embedding is a violent, messy process that does not preserve mechanical energy. The worked example below shows where the energy went.

---

### Conceptual Why + Worked Example

#### Why each law belongs to its stage

```mermaid
flowchart LR
  A["BEFORE impact<br/>bullet at 400 m/s<br/>block at rest"] -->|"STAGE 1: impact (very brief)<br/>use MOMENTUM<br/>K is NOT conserved"| B["JUST AFTER impact<br/>bullet + block move together<br/>at shared speed V"]
  B -->|"STAGE 2: swing (slower)<br/>use ENERGY<br/>momentum is NOT conserved"| C["TOP OF SWING<br/>momentarily at rest<br/>height h"]
```

The shared speed $V$ is the **handoff quantity**. Stage 1 produces it and stage 2 consumes it.

|  | Stage 1: impact | Stage 2: swing |
| --- | --- | --- |
| System | bullet + block | bullet-in-block + Earth |
| Forces acting from outside | gravity and string tension, both **vertical** at this instant | gravity (vertical) and tension (along the string, tilting as it swings) |
| Law that works | Horizontal momentum is conserved | Mechanical energy is conserved |
| Why | No outside force has a horizontal part, so the axis-by-axis condition holds. The bullet-block forces are internal and cancel. | Tension is perpendicular to the motion, so it does zero work. Gravity is conservative. No sliding friction. |
| Law that fails | Energy: embedding generates thermal energy and deforms material | Momentum: once the string tilts, tension has a horizontal part that changes the block's horizontal momentum |

#### Worked example

Bullet $m = 0.010\ \text{kg}$ at $v = 400\ \text{m/s}$ embeds in a block of mass $M = 1.990\ \text{kg}$. Find the rise height $h$.

**Step 1: Mark the stages.** The cut falls between "bullet just finished embedding" and "block begins to rise." We pick this cut because the physics changes there: before it, bullet and block exchange internal forces, and after it, only gravity and tension act.

**Step 2: Stage 1 uses horizontal momentum.** Take $+x$ as the bullet's direction.

$$
mv = (m+M)V \;\Rightarrow\; V = \frac{(0.010)(400)}{2.000} = 2.0\ \text{m/s}
$$

Check units: kg·m/s ÷ kg = m/s. ✓

**Step 3: Stage 2 uses energy.** Draw a bar chart for the snapshot just after impact and the snapshot at the top, with zero height at the lowest point:

| Snapshot | Kinetic $K$ | Potential $U$ |
| --- | --- | --- |
| Just after impact | $\tfrac12(2.000)(2.0)^2 = 4.0\ \text{J}$ | $0$ |
| Top of swing | $0$ | $(2.000)(9.8)h$ |

Setting $K_i + U_i = K_f + U_f$ gives

$$
4.0 = (2.000)(9.8)\,h \;\Rightarrow\; h = \frac{4.0}{19.6} \approx 0.20\ \text{m}
$$

Equivalently, $h = V^2/2g$, and the mass cancels.

**Step 4: Audit the energy.** Before impact the bullet had $800\ \text{J}$. Just after impact the pair has $4.0\ \text{J}$. The embedding converted $800 - 4.0 = 796\ \text{J}$ into thermal energy, deformation and sound. That is $99.5\%$ of the original. This refutes the student's claim directly: the bullet's kinetic energy does not become the swing's potential energy, because almost all of it is gone before the swing starts.

**Step 5: Limit check.** The kinetic energy remaining after the impact is the fraction $\dfrac{m}{m+M}$ of the original: $\dfrac{0.010}{2.000} = 0.5\%$ ✓. A heavy block means most energy is lost, and as $M \to 0$ nothing is lost. That is the sensible direction.

---

### Faded Example

Same apparatus, new question: a 0.020 kg bullet embeds in a 0.980 kg block. The block rises $h = 0.20\ \text{m}$. Find the bullet's speed $v$ before impact. Work *backward* through the stages. The handoff speed $V$ is the link between them.

> [!question] Fill in the blanks
>
> 1. Stage 2 law: __________. Equation for $V$: __________. Value: __________
> 2. Stage 1 law: __________. Equation for $v$: __________. Value: __________
> 3. How much kinetic energy was lost in the impact?
>
> > [!check]- Answer & Why
> >
> > 1. **Energy** (swing: tension does no work, gravity conservative). Setting $\tfrac12(m+M)V^2 = (m+M)gh$ gives $V = \sqrt{2gh} = \sqrt{2(9.8)(0.20)} \approx 1.98\ \text{m/s}$. The mass cancels, so you need no mass to find $V$ from $h$.
> > 2. **Horizontal momentum** (impact: no horizontal outside force). Setting $mv = (m+M)V$ gives $v = \dfrac{(1.000)(1.98)}{0.020} \approx 99\ \text{m/s}$. Here the total mass $1.000\ \text{kg}$ matters, because momentum depends on mass.
> > 3. Before: $\tfrac12(0.020)(99)^2 \approx 98\ \text{J}$. After: $\tfrac12(1.000)(1.98)^2 \approx 1.96\ \text{J}$. Lost $\approx 96\ \text{J}$ (98%, matching $1 - m/(m+M) = 0.98$).

---

### Boundary Conditions & Failure Modes

The two-law chain works only when its assumptions hold.

- **The impact must be brief and finished before the swing starts.** If the bullet takes a long time to stop inside the block, gravity and tension act during the impact and the clean momentum cut blurs.
- **The string must be vertical at impact.** If it were tilted, tension would have a horizontal part and horizontal momentum would not be conserved even for a brief event.
- **The swing must lack sliding friction or heavy drag.** Air resistance makes the computed $h$ a slight overestimate.
- **The string must stay taut.** The rise $h$ cannot exceed the string length for a simple swing. If the block would go much higher, use the radial force equation at the top to check that tension stays positive.
- **A bullet that passes through** still conserves momentum, but the block and bullet no longer share a speed, so you need an extra piece of data.
- **One law stretched across both stages fails in both directions.** Energy through the impact overshoots by about 40 m. Momentum through the swing fails because momentum drops from $4.0\ \text{kg·m/s}$ to zero at the top, which proves an outside force (tension's horizontal part) changed it.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A 0.050 kg bullet at 120 m/s embeds in a 2.950 kg block hanging from a 2.0 m string. Find (a) the shared speed just after impact, (b) the maximum angle $\theta$ the string reaches from vertical, using $h = L(1-\cos\theta)$, and (c) the kinetic energy lost in the impact. Name the law for each stage and justify it.
>
> > [!check]- Answer & Why  
> > (a) Momentum, because no horizontal outside force acts in the brief impact: $V = \dfrac{(0.050)(120)}{3.000} = 2.0\ \text{m/s}$.  
> > (b) Energy, because tension does no work and gravity is conservative: $h = \dfrac{V^2}{2g} = \dfrac{4.0}{19.6} \approx 0.204\ \text{m}$. Then $\cos\theta = 1 - \dfrac{0.204}{2.0} \approx 0.898$, so $\theta \approx 26^\circ$.  
> > (c) Before: $\tfrac12(0.050)(120)^2 = 360\ \text{J}$. After: $\tfrac12(3.000)(2.0)^2 = 6.0\ \text{J}$. Lost: $354\ \text{J}$ ($98\%$, which matches $M/(m+M) = 2.95/3.00$).

> [!question] Transfer: three stages  
> A 1.0 kg clay lump starts from rest at the top of a frictionless curved ramp, 1.8 m above a frictionless horizontal track. At the bottom it hits a stationary 3.0 kg cart head-on and sticks. The cart then compresses a spring (stiffness $k = 400\ \text{N/m}$) attached to a wall. Find the maximum compression, and name the law for each of the three stages.
>
> > [!check]- Answer & Why  
> > *Stage 1, ramp (energy):* the normal force is perpendicular to motion and does no work, so $v = \sqrt{2gh} = \sqrt{2(9.8)(1.8)} \approx 5.94\ \text{m/s}$.  
> > *Stage 2, sticking (horizontal momentum):* no horizontal outside force during the brief collision, so $V = \dfrac{(1.0)(5.94)}{4.0} \approx 1.49\ \text{m/s}$. Kinetic energy drops from $17.6\ \text{J}$ to $4.41\ \text{J}$, a loss of $13.2\ \text{J}$, which is $75\% = M/(m+M)$.  
> > *Stage 3, spring (energy):* the track is frictionless, so $\tfrac12 kx^2 = 4.41\ \text{J}$ gives $x = \sqrt{\dfrac{2(4.41)}{400}} \approx 0.15\ \text{m}$.  
> > Using energy straight from the ramp to the spring would give $x \approx 0.30\ \text{m}$, double the correct value, because it ignores the 13.2 J lost in stage 2.

---

### Retention Anchors

**Decision triggers**

- "Sticks," "embeds," or "catches" means a collision: use **momentum** for that stage.
- "Swings," "slides," "rises," or "compresses" with only gravity or springs doing work means **energy** for that stage.
- Always write the handoff quantity ($V$) first, then say which stage produces it and which consumes it.

**Invariants**

- Momentum is a vector, so check it axis by axis, and only where no outside force has a component on that axis.
- Mechanical energy is conserved only when outside forces do no work and nothing is converted to thermal energy.
- When a perfectly inelastic collision starts with one object at rest, the surviving fraction of kinetic energy is $\dfrac{m}{m+M}$.

**Error traps**

- Using $\tfrac12 mv^2$ of the bullet as the swing's energy. The impact has already dissipated most of it.
- Using the bullet's mass alone in the swing equations. After impact, the moving mass is $m+M$.
- Conserving momentum through the swing. Tension, an outside force, changes it.
- Skipping the justification. A law without a stated reason is a guess.

## Chapter 5 Synthesis: Linear Momentum, Collisions and Centre of Mass

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Force acting over time: impulse J = F x t"] --> B["Impulse-momentum: J = change in p"]
    B --> C["Longer contact time means smaller average force"]
    B --> D["Choose a system: internal vs external forces"]
    E["Third law: equal and opposite forces on different bodies"] --> F["Internal impulses cancel in the sum"]
    D --> F
    F --> G["No external impulse on an axis: total p conserved on that axis"]
    G --> H["1D events: collisions and explosions"]
    G --> I["2D events: one conservation equation per axis"]
    H --> J{"What extra fact is given?"}
    J -->|"Sticks together"| K["One common final velocity. KE is lost"]
    J -->|"Elastic"| L["Add relative-velocity reversal. KE kept"]
    J -->|"Bursts from rest"| M["Momenta cancel. KE is gained"]
    I --> N["Signed components, then speed and angle"]
    F --> O["Centre of mass: M a_cm = external force only"]
    O --> P["Internal bursts do not move the centre of mass"]
    K --> Q["Handoff velocity V"]
    Q --> R["Energy stage: swing, slide, rise or compress"]
    G -. "fails when a wall, ramp or string pushes" .-> S["Momentum not conserved across that stage"]
    S --> R
```

### Side-by-Side Discrimination Table

| Confusable pair | Use **A** when… | Use **B** when… | Typical failure mode |
| --- | --- | --- | --- |
| **A:** Impulse–momentum ($J=\Delta p$) vs **B:** Conservation of total momentum | A: you track *one* body and a net force acts on it (wall, bat, airbag). | B: you track a *system* of bodies and only internal forces act during the event. | Applying conservation to a single ball that a wall is pushing on. |
| **A:** Momentum vs **B:** Kinetic energy | A: you need a signed vector that adds up over a system, or you are working with impulse. | B: you need the energy "budget", or a stage with only gravity or springs doing work. | Treating them as the same thing (equal $p=4$ can mean $K=8$ J or $2$ J). |
| **A:** Perfectly inelastic collision vs **B:** Elastic collision | A: "stick," "embed" or "move off together", giving one final velocity. | B: "bounce with no energy loss", so you add $u_1-u_2=v_2-v_1$. | Conserving KE in a collision that sticks. |
| **A:** Collision vs **B:** Explosion | A: objects start moving and meet (KE falls or stays the same). | B: objects start together, often at rest, and burst apart (KE rises). | Forgetting that the total momentum of a burst from rest is $0$, so the pieces' momenta cancel. |
| **A:** 1D (one equation) vs **B:** 2D (one equation per axis) | A: all motion is along one line. | B: directions differ. Split into $x$ and $y$ and check each axis separately. | Adding magnitudes (head-on equal cars sum to zero, not double). |
| **A:** Momentum stage vs **B:** Energy stage (chained problems) | A: the "sticks / embeds / catches" moment. | B: the "swings / slides / rises / compresses" moment with only gravity or springs doing work. | Using the bullet's $\tfrac12 mv^2$ for the swing, or conserving momentum through the swing. |
| **A:** Motion of each part vs **B:** Motion of the centre of mass | A: you need where a particular piece goes. | B: you need the "average" motion of the whole system (only external forces matter). | Expecting an internal burst to change the centre's path. |

### Interleaved Practice Set

> [!question] Problem 1: The Bouncing Ball  
> A 0.5 kg ball hits a wall moving at 6 m/s (toward the wall is positive) and bounces back at 4 m/s. Contact lasts 0.02 s.  
> (a) Find the impulse on the ball and the average force.  
> (b) Would the ball receive more or less impulse if it had stuck to the wall instead of bouncing?  
> (c) Is the ball's momentum conserved? Is its kinetic energy?
>
> > [!check]- Answer & Why  
> > (a) $\Delta p = (0.5)(-4) - (0.5)(6) = -2 - 3 = -5$ N·s. So $J=-5$ N·s, and $F_{avg} = J/\Delta t = -5/0.02 = -250$ N. The force is 250 N directed *away* from the wall. It is an *average*, not the peak.  
> > (b) Less. If the ball sticks, $\Delta p = 0 - 3 = -3$ N·s. Reversing direction needs a bigger $|\Delta p|$ than just stopping.  
> > (c) The ball's momentum is not conserved, because the wall is an outside force and the ball alone is not a suitable system. Kinetic energy also drops, from $\tfrac12(0.5)(36)=9$ J to $\tfrac12(0.5)(16)=4$ J, so the bounce is inelastic.

> [!question] Problem 2: Carts, Then a Ramp  
> A 2 kg cart moving at 3 m/s hits a 1 kg cart at rest on a frictionless track. They stick together and then roll up a frictionless ramp.  
> (a) Find their speed just after the collision.  
> (b) How much kinetic energy is lost?  
> (c) How high up the ramp do they go? (Use $g=9.8$ m/s².)  
> (d) What is the centre-of-mass velocity *before* the collision?
>
> > [!check]- Answer & Why  
> > (a) The collision is a momentum stage: $2(3)+1(0) = 3V$, so $V = 2$ m/s.  
> > (b) Before: $\tfrac12(2)(9)=9$ J. After: $\tfrac12(3)(4)=6$ J. So 3 J is lost. This matches the surviving fraction $\frac{m}{m+M}=\frac{2}{3}$ of 9 J.  
> > (c) The climb is an energy stage, using the handoff velocity $V=2$ m/s and the *combined* mass: $h = V^2/2g = 4/19.6 \approx 0.20$ m. The mass cancels, but the $V$ must come from the collision, not from the 3 m/s.  
> > (d) $v_{cm} = P/M = 6/3 = 2$ m/s. The centre of mass already moves at the speed the stuck carts will have, because the collision (internal forces only) cannot change it.

> [!question] Problem 3: Cars at an Intersection  
> A 1000 kg car heading east at 10 m/s collides with a 500 kg car heading north at 20 m/s on a flat road. The cars lock together. Ignore friction during the crash.  
> (a) Find the speed and direction of the wreck just after the crash.  
> (b) A student gets $\frac{10{,}000 + 10{,}000}{1500} \approx 13.3$ m/s. What is wrong?  
> (c) Is kinetic energy conserved?
>
> > [!check]- Answer & Why  
> > (a) Conserve momentum on each axis. East: $1000(10) = 1500\,v_x$, so $v_x = 6.67$ m/s. North: $500(20) = 1500\,v_y$, so $v_y = 6.67$ m/s. Speed $=\sqrt{6.67^2+6.67^2} \approx 9.4$ m/s, at $\tan^{-1}(6.67/6.67)=45^\circ$ north of east.  
> > (b) The student added the two momentum *magnitudes* as if both were along one line. Momenta in different directions combine by components, and the resulting speed is smaller.  
> > (c) No. Before: $\tfrac12(1000)(100)+\tfrac12(500)(400)=150{,}000$ J. After: $\tfrac12(1500)(88.9)\approx 66{,}700$ J. The cars locked together, so this is a perfectly inelastic collision.

> [!question] Problem 4: The Firework  
> A 4 kg firework is at the top of its flight, moving horizontally east at 5 m/s. It bursts into a 1 kg piece and a 3 kg piece. The 1 kg piece flies west at 5 m/s.  
> (a) Find the velocity of the 3 kg piece.  
> (b) Where is the centre of mass of the two pieces while both are still in the air?  
> (c) What changed in the kinetic energy, and where did that energy come from?  
> (d) When does the centre-of-mass prediction stop working?
>
> > [!check]- Answer & Why  
> > (a) Explosion with an outside force (gravity) that is negligible over a very brief burst, so horizontally $4(5) = 1(-5) + 3v$. That gives $v = 25/3 \approx 8.3$ m/s east.  
> > (b) It stays on the original parabola, because the only external force is gravity, so $\vec a_{cm}=\vec g$. Check: $(1(-5)+3(8.33))/4 = 5$ m/s east, unchanged by the burst.  
> > (c) KE rises from $\tfrac12(4)(25)=50$ J to $\tfrac12(1)(25)+\tfrac12(3)(69.4)\approx 116.7$ J. A burst *adds* kinetic energy, which comes from the firework's stored chemical energy, not from momentum.  
> > (d) It stops working once a piece touches the ground (an outside force), or if air drag becomes important.

### Novel Transfer Challenge

> [!question] The Spring Carts and the Ramp  
> On a frictionless horizontal track, a 1 kg cart **A** and a 3 kg cart **B** sit at rest, pressed against a compressed spring that stores 24 J. The spring is released. **A** shoots left, **B** shoots right.  
> (a) Find the speeds of A and B just after release.  
> (b) A slides up a frictionless ramp on the left. How high does it rise? (Use $g=9.8$ m/s².) Then it slides back down and heads right.  
> (c) Was the total momentum of A + B conserved during the ramp stage? Explain.  
> (d) A, now moving right at its original speed, catches B (still moving right) and sticks to it. Find their final speed and the kinetic energy lost in this last collision.
>
> > [!check]- Answer & Why  
> > (a) This is an explosion from rest, so the momenta cancel: $1\,v_A = 3\,v_B$, so $v_A = 3v_B$. Energy gives $\tfrac12(1)v_A^2 + \tfrac12(3)v_B^2 = 24$. Substituting, $4.5v_B^2 + 1.5v_B^2 = 6v_B^2 = 24$, so $v_B = 2$ m/s and $v_A = 6$ m/s.  
> > (b) The ramp is an energy stage (frictionless, only gravity does work): $h = v_A^2/2g = 36/19.6 \approx 1.84$ m.  
> > (c) No. The ramp is an outside object pushing on A. Total momentum started at $0$, but afterwards A has $+6$ and B has $+6$ (kg·m/s, rightward), so the total is $+12$. The ramp's external impulse supplied the change. Momentum is only conserved where no outside force acts, and that was true for the spring burst and will be true for the final collision, but not during the ramp.  
> > (d) The final collision is a momentum stage: $1(6) + 3(2) = 4V$, so $V = 3$ m/s. Kinetic energy before: $\tfrac12(1)(36)+\tfrac12(3)(4) = 24$ J (the same 24 J the spring stored, since the ramp conserves energy). After: $\tfrac12(4)(9)=18$ J. So $6$ J is lost to the sticking collision.
> >
> > The chapter's moves appear in order: explosion (momentum plus energy), energy-only stage, an outside force breaking momentum conservation, then a perfectly inelastic collision.

**Next Steps:** Re-do Problem 4 using only centre-of-mass reasoning, then move on to the rotational-motion chapter, where "where the force acts" starts to matter.


# Rotation: Torque and Moment of Inertia

## Angular Kinematics and Radians

## Angular Kinematics and Radians

### Advance Organizer

**Where you are.** You have spent five chapters describing motion of a point (position, velocity, acceleration), what causes it (forces), and what is conserved (energy, momentum). Chapter 6 asks a new question: how do we describe and explain a *spinning* object, where different parts move at different speeds? This unit builds the **description** of rotation (the kinematics). Later units ask what causes it.

**Two refreshers you will use:**

- *Constant acceleration, rebuilt from one graph (ch01.it03):* on a velocity-time graph, acceleration is the slope, and the change in position is the area under the line. A straight-line graph gives a trapezium area.
- *Circular motion (ch01.it06):* a point moving in a circle at constant speed $v$ on radius $r$ still accelerates, because its velocity arrow keeps turning. That acceleration points inward with size $v^2/r$.

**The problem this unit solves.** A spinning disc has thousands of points, each with a different speed. Tracking each one is hopeless. We want **one number for the whole disc**, plus a rule that converts it into the speed at any chosen radius.

**New terms (each defined where it appears):** radian, angular velocity $\omega$, angular acceleration $\alpha$, tangential acceleration $a_t$.

> [!question] Entry Prediction  
> A flat disc turns steadily, making exactly one full turn every 2.0 s. Ant A sits 0.10 m from the centre. Ant B sits 0.40 m from the centre. Both ride the disc without slipping.
>
> Commit to a prediction before reading on: (a) Which ant moves faster along its path, A, B, or the same? (b) By what factor?

> [!check]- Answer & Why  
> **(a) Ant B is faster. (b) Exactly 4 times faster.** In one turn, each ant travels once around its own circle. The circle's length is $2\pi r$, so B covers 4 times as much path (because $0.40 / 0.10 = 4$) in the *same* 2.0 s. Same time and 4 times the distance means 4 times the speed. What the two ants share is *how fast the whole disc turns*, not how fast they move along their paths. This is the central idea of the unit.

---

### Concrete-to-Abstract Model

#### Step 1: Concrete case, with numbers

Take the disc from the prediction. In one full turn (2.0 s):

|  | Radius $r$ | Path in one turn $2\pi r$ | Speed = path ÷ time |
| --- | --- | --- | --- |
| Ant A | 0.10 m | 0.628 m | 0.314 m/s |
| Ant B | 0.40 m | 2.51 m | 1.26 m/s |

The turn is the same for both. The path length and the speed scale with $r$. We need a way to say "how much the disc has turned" that does not depend on which ant we look at.

#### Step 2: Representation. An angle measured by arc ÷ radius

Look at two points on the same two spokes of a disc: one near the centre, one far out. The arcs between the spokes differ in length, but they are the *same fraction* of their circles. Two sectors with the same opening are scaled copies of each other, so the **ratio arc ÷ radius is fixed** (the same "similar shapes keep side ratios" idea you used for similar triangles).

(svg_diagram) Same turn, two radii: the arc grows with $r$, the ratio arc ÷ radius does not.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 320 190" width="100%" role="img" aria-labelledby="t1 d1" style="max-width:520px;color:inherit">  
 <title id="t1">(svg_diagram) Arcs at two radii for the same angle</title>  
 <desc id="d1">Two rays from a centre O separated by one radian. An inner arc at radius r1 and an outer arc at radius r2 span the same angle; the outer arc is longer by the ratio r2 over r1.</desc>  
 <g fill="none" stroke="currentColor" stroke-width="1.5">  
 <line x1="60" y1="150" x2="190" y2="150" />  
 <line x1="60" y1="150" x2="138" y2="29" />  
 <path d="M 120 150 A 60 60 0 0 0 92.4 99.5" stroke-width="3" />  
 <path d="M 180 150 A 120 120 0 0 0 124.8 49.1" stroke-width="3" />  
 </g>  
 <g fill="currentColor" font-family="sans-serif" font-size="12">  
 <circle cx="60" cy="150" r="3" />  
 <text x="46" y="168">O</text>  
 <text x="84" y="166">r₁</text>  
 <text x="144" y="166">r₂</text>  
 <text x="118" y="132">θ</text>  
 <text x="70" y="112" text-anchor="end">s₁</text>  
 <text x="108" y="64" text-anchor="end">s₂</text>  
 <text x="196" y="154">s₂ / r₂ = s₁ / r₁ = θ</text>  
 </g>  
</svg>

**Definition.** The angle $\theta$ (theta) that a turn opens is

$$
\theta = \frac{s}{r}
$$

where $s$ is the arc length and $r$ is the radius. The unit is the **radian (rad)**. One radian is the angle whose arc is exactly one radius long. Because $s$ and $r$ are both lengths, the radian is a length ÷ length ratio, a pure number. "rad" is a label that tells you which angle unit you used.

Rearranged, this is the link between angle and distance travelled:

$$
s = r\theta \qquad (\theta \text{ in radians})
$$

#### Step 3: Invariant. A full turn is $2\pi$ rad

One full turn has arc $s = 2\pi r$ (the circumference), so

$$
\theta_{\text{full turn}} = \frac{2\pi r}{r} = 2\pi \approx 6.28\ \text{rad}
$$

The $r$ cancels, which is why a full turn is $2\pi$ rad for *every* circle.

| Turn | Degrees | Radians |
| --- | --- | --- |
| Full turn | 360° | $2\pi \approx 6.28$ |
| Half turn | 180° | $\pi \approx 3.14$ |
| Quarter turn | 90° | $\pi/2 \approx 1.57$ |
| One radian | ≈ 57.3° | 1 |

To convert, multiply degrees by $\pi/180$.

---

#### Step 4: Rates of turning, from the graph argument you already own

You already know that an average rate is a change divided by a time, and that an instantaneous rate is the slope of a zoomed-in curve. Apply the same idea to angle. Pick a positive turning direction (say counterclockwise), exactly as you chose a positive direction for $x$. A turn the other way is then negative.

- **Angular velocity** $\omega$ (omega) is the rate of change of angle: $\omega = \Delta\theta / \Delta t$, the slope of a $\theta$–$t$ graph. Unit: rad/s.
- **Angular acceleration** $\alpha$ (alpha) is the rate of change of $\omega$: $\alpha = \Delta\omega / \Delta t$, the slope of an $\omega$–$t$ graph. Unit: rad/s².

Now the constant-acceleration argument transfers line by line. Take an $\omega$–$t$ graph that is a straight line from $\omega_0$ (starting value) to $\omega$ (value at time $t$):

- Slope is $\alpha$, so $\omega = \omega_0 + \alpha t$.
- The area under the line is a trapezium, which is the angle turned: $\Delta\theta = \tfrac12(\omega_0 + \omega)\,t$.
- Eliminating $t$ between those two statements gives $\omega^2 = \omega_0^2 + 2\alpha\,\Delta\theta$.

| Straight-line motion (ch01.it03) | Rotation (this unit) |
| --- | --- |
| $x$ | $\theta$ |
| $v$ | $\omega$ |
| $a$ | $\alpha$ |
| $v = v_0 + at$ | $\omega = \omega_0 + \alpha t$ |
| $\Delta x = \tfrac12(v_0+v)t$ | $\Delta\theta = \tfrac12(\omega_0+\omega)t$ |
| $v^2 = v_0^2 + 2a\Delta x$ | $\omega^2 = \omega_0^2 + 2\alpha\Delta\theta$ |

You do not need to memorise this table. It is the *same graph*, with new symbols on the axes. If you forget a line, redraw the straight-line $\omega$–$t$ graph and read the slope and area. These relations hold only while $\alpha$ is constant, which is when the graph is a straight line.

#### Step 5: Rim relations, from $s = r\theta$

Now connect to the speeds of the ants. On a **rigid** disc (one that does not stretch or bend, so every point keeps its distance from the centre), a point at radius $r$ stays at that radius. In a short time $\Delta t$ the disc turns by $\Delta\theta = \omega\,\Delta t$, so the point travels an arc

$$
s = r\,\Delta\theta = r\omega\,\Delta t \quad\Rightarrow\quad v = \frac{s}{\Delta t} = r\omega
$$

The same step for the *change* in speed, with $r$ fixed:

$$
\Delta v = r\,\Delta\omega \quad\Rightarrow\quad a_t = \frac{\Delta v}{\Delta t} = r\alpha
$$

Here $a_t$ is the **tangential acceleration**: the part of a point's acceleration that points along its path and changes its *speed*. Check it against the ants: $\omega = 2\pi/2.0 = 3.14$ rad/s, so $v_A = 0.10 \times 3.14 = 0.314$ m/s and $v_B = 0.40 \times 3.14 = 1.26$ m/s. These match the table. ✔

**Directions (vector geometry).** A point's velocity vector is *tangent* to its circle, which means perpendicular to the radius arrow drawn from the centre to the point. A point has two perpendicular acceleration components:

- $a_t = r\alpha$ along the tangent (changes speed), and
- the inward (centripetal) component $a_c = v^2/r$ (changes direction). Substituting $v = r\omega$ gives $a_c = r\omega^2$.

Because the two are perpendicular, the total size is $\sqrt{a_t^2 + a_c^2}$ (Pythagorean theorem).

```mermaid
graph LR
  TH["θ (rad): how far the disc has turned"] -->|slope of θ-t| OM["ω (rad/s): turning rate, shared by every point"]
  OM -->|slope of ω-t| AL["α (rad/s²): change in turning rate"]
  TH -->|"× r  (s = rθ)"| S["s: arc length at radius r"]
  OM -->|"× r"| V["v = rω: speed at radius r, tangent to path"]
  AL -->|"× r"| AT["a_t = rα: speed-changing acceleration"]
  OM -->|"v²/r with v = rω"| AC["a_c = rω²: inward, direction-changing"]
```

---

### Worked → Faded Practice + Misconception Repair

#### Worked example

A disc starts from rest and speeds up with constant $\alpha = 3.0$ rad/s² for 4.0 s. A point sits 0.25 m from the centre. Find (i) $\omega$ at 4.0 s, (ii) the number of full turns, (iii) the point's speed, tangential acceleration, and inward acceleration at 4.0 s, and (iv) the size of its total acceleration.

**Step 1: Choose a positive direction and list what we know.** Counterclockwise is positive. $\omega_0 = 0$ (starts from rest), $\alpha = +3.0$ rad/s², $t = 4.0$ s, $r = 0.25$ m.  
*Why:* a single sign convention keeps every later sign meaningful, as it did for straight-line motion.

**Step 2: Final turning rate.** $\omega = \omega_0 + \alpha t = 0 + (3.0)(4.0) = 12$ rad/s.  
*Why:* the slope of the $\omega$–$t$ graph is $\alpha$, so $\omega$ climbs by 3.0 rad/s every second. After 4 s it has climbed by 12.

**Step 3: Angle turned.** $\Delta\theta = \tfrac12(\omega_0+\omega)t = \tfrac12(0+12)(4.0) = 24$ rad.  
*Why:* this is the area of the triangle under the $\omega$–$t$ line. Turns $= 24 / 2\pi = 3.8$ turns. Dividing by $2\pi$ converts radians into full turns, since one turn is $2\pi$ rad.

**Step 4: Rim quantities at 4.0 s.**

- Speed: $v = r\omega = (0.25)(12) = 3.0$ m/s.
- Tangential acceleration: $a_t = r\alpha = (0.25)(3.0) = 0.75$ m/s².
- Inward acceleration: $a_c = r\omega^2 = (0.25)(144) = 36$ m/s².

*Why:* the rim relations apply because the disc is rigid, so $r$ is fixed. *Cross-check:* $v^2/r = 9.0/0.25 = 36$ m/s², which agrees with $r\omega^2$. ✔ *Dimension check:* rad/s × m gives m/s, because rad carries no dimension.

**Step 5: Total acceleration.** The components are perpendicular, so $a = \sqrt{0.75^2 + 36^2} \approx 36$ m/s².  
*Why:* tangent and inward directions are at 90°, so we add them with the Pythagorean theorem. The result is almost entirely inward, because at 12 rad/s the point is already moving fast and its direction is changing quickly, while its speed is changing slowly.

#### Faded example

A fan blade tip is 0.30 m from the axis. The fan is turning at $\omega_0 = +8.0$ rad/s when the power is cut, and it slows with constant $\alpha = -2.0$ rad/s² (negative because it opposes the positive turning direction). Steps 1 and 2 are done for you.

1. **Setup:** positive direction = the fan's current turning direction; $\omega_0 = +8.0$ rad/s, $\alpha = -2.0$ rad/s², final $\omega = 0$.
2. **Stopping time:** $\omega = \omega_0 + \alpha t \Rightarrow 0 = 8.0 + (-2.0)t \Rightarrow t = 4.0$ s.
3. **Your turn:** how many radians does the fan turn before stopping, and what was the blade tip's speed just as the power was cut?

> [!question] Faded Step  
> Finish step 3. Give $\Delta\theta$ in radians (and in turns) and the tip's initial speed. Use the trapezium-area idea, not a memorised formula.

> [!check]- Answer & Why  
> $\Delta\theta = \tfrac12(\omega_0 + \omega)t = \tfrac12(8.0 + 0)(4.0) = 16$ rad, which is $16 / 2\pi \approx 2.5$ turns. The $\omega$–$t$ graph is a straight line falling from 8.0 to 0 over 4.0 s, so the area is a triangle with base 4.0 and height 8.0. The tip's initial speed is $v = r\omega_0 = (0.30)(8.0) = 2.4$ m/s. *Cross-check with the elimination formula:* $\omega^2 = \omega_0^2 + 2\alpha\Delta\theta \Rightarrow 0 = 64 + 2(-2.0)\Delta\theta \Rightarrow \Delta\theta = 16$ rad ✔. The negative $\alpha$ is why the blade slows. Dropping the sign would give a fan that speeds up forever.

#### Misconception repair

**Misconception 1: "Every point on a spinning disc moves at the same linear speed."**

*Refutation:* compare arc lengths in one turn. Ant A (0.10 m) travels $2\pi(0.10) = 0.63$ m, and Ant B (0.40 m) travels $2\pi(0.40) = 2.5$ m, in the *same* time. They cannot have the same speed. What every point on a rigid disc shares is the **angle turned per second**, $\omega$. Speed is $v = r\omega$, so it grows in proportion to the distance from the axis. At the centre ($r = 0$) the speed is zero, which makes sense, because that point only spins in place.

**Misconception 2: "Degrees work in $s = r\theta$."**

*Refutation:* test it with a full turn. If $\theta = 360$ (degrees), the formula gives $s = 360\,r$. The true arc of a full turn is the circumference, $2\pi r \approx 6.28\,r$. The formula is off by a factor of about 57. Test it with a small angle too: a 1° arc on a 1 m radius is about 0.0175 m, but "$s = r\theta$" with $\theta = 1$ would say 1 m. The relation $s = r\theta$ is true *because* a radian is *defined* as arc ÷ radius. Degrees are a different unit, defined as $1/360$ of a turn, and they carry a hidden conversion factor of $\pi/180$.

**Boundary conditions (when this model works and when it breaks):**

- $s = r\theta$ and $v = r\omega$ require **radians**.
- A single shared $\omega$ requires a **rigid body**. A stretching rubber band or swirling water has no one $\omega$ for the whole object.
- The "$\omega_0 + \alpha t$" family of equations requires **constant $\alpha$** (a straight-line $\omega$–$t$ graph).
- These are *descriptions* of turning. Nothing yet says what *causes* $\alpha$. That is the next unit's question.

---

### Exit Check (Production & Transfer)

> [!question] Question 1 (causal explanation)  
> In two or three sentences and without looking back: why does a point farther from the centre of a spinning disc move faster, even though the whole disc completes each turn in the same time? Then say why the formula $s = r\theta$ would give a wrong answer if $\theta$ were in degrees.

> [!check]- Answer & Why  
> In one turn the disc turns through the same angle at every radius, but the outer point's circle is longer ($2\pi r$ grows with $r$), so it covers more path in the same time. That means a larger speed, $v = r\omega$, with the same $\omega$ for everyone. The formula $s = r\theta$ comes from the definition of the radian as arc ÷ radius. With $\theta$ in degrees, a full turn would give $360\,r$ instead of the true $2\pi r$, so the result would be wrong by a factor of $180/\pi \approx 57$.

> [!question] Question 2 (novel application)  
> A playground roundabout starts from rest and speeds up uniformly at $\alpha = 0.20$ rad/s² for 5.0 s. Child P sits 2.5 m from the axis, and child Q sits 1.0 m from the axis. At $t = 5.0$ s, find: (a) $\omega$; (b) the angle turned, in radians and turns; (c) the speeds of P and Q; (d) P's tangential and inward accelerations.

> [!check]- Answer & Why  
> **(a)** $\omega = \omega_0 + \alpha t = 0 + (0.20)(5.0) = 1.0$ rad/s. The roundabout is rigid, so P and Q share this value.  
> **(b)** $\Delta\theta = \tfrac12(0 + 1.0)(5.0) = 2.5$ rad, which is $2.5 / 2\pi \approx 0.40$ turn. This is the area of the triangle under the $\omega$–$t$ line.  
> **(c)** $v_P = r\omega = (2.5)(1.0) = 2.5$ m/s and $v_Q = (1.0)(1.0) = 1.0$ m/s. The ratio 2.5 : 1.0 matches the ratio of their radii, as the rigid-disc model predicts.  
> **(d)** $a_t = r\alpha = (2.5)(0.20) = 0.50$ m/s² along the path, and $a_c = r\omega^2 = (2.5)(1.0)^2 = 2.5$ m/s² inward. *Check:* $v^2/r = 6.25/2.5 = 2.5$ ✔. The speed-changing part ($a_t$) is smaller than the direction-changing part ($a_c$), and the two are perpendicular.

> [!question] Question 3 (spot the error)  
> A student says: "The arc of a 90° turn at a radius of 2.0 m is $s = r\theta = (2.0)(90) = 180$ m." Find the error and give the correct value.

> [!check]- Answer & Why  
> The student used degrees in a formula that requires radians. Convert first: $90° = \pi/2 \approx 1.57$ rad. Then $s = (2.0)(1.57) = 3.1$ m. Sanity check: a quarter of the circumference $2\pi(2.0) = 12.6$ m is $3.1$ m ✔. A 180 m arc would be bigger than 14 whole circles of this size, which is clearly impossible for a quarter turn.

---

### Retention Anchors

**Core primitives**

- **Radian:** $\theta = s/r$. A ratio of two lengths, so the unit is a pure number labelled "rad". One full turn is $2\pi$ rad.
- **Angular velocity** $\omega = \Delta\theta/\Delta t$ (rad/s) and **angular acceleration** $\alpha = \Delta\omega/\Delta t$ (rad/s²). They are the slopes of the $\theta$–$t$ and $\omega$–$t$ graphs.
- **Rim relations:** $s = r\theta$, $v = r\omega$, $a_t = r\alpha$, each one the angular quantity multiplied by $r$.

**Causal edges**

- The same graph argument (slope = rate, area = change) that gave $v = v_0 + at$ gives $\omega = \omega_0 + \alpha t$ and $\Delta\theta = \tfrac12(\omega_0+\omega)t$.
- Similar sectors keep arc ÷ radius fixed, so one $\theta$ describes every radius at once.
- One shared $\omega$ plus a radius gives the speed at that radius, and speed grows in proportion to $r$.
- Spiral link to ch01.it06: $a_c = v^2/r$ becomes $a_c = r\omega^2$ once $v = r\omega$ is substituted. A point on a speeding-up disc has both an inward component and a tangential component, perpendicular to each other.

**Boundary conditions**

- Radians are required for $s = r\theta$, $v = r\omega$, and $a_t = r\alpha$.
- One shared $\omega$ requires a rigid body.
- The constant-$\alpha$ equations require a straight-line $\omega$–$t$ graph.
- Signs follow one chosen positive turning direction. A slowing disc has $\alpha$ opposite to $\omega$.

**Next:** ch06.it01 gave you the *language* of rotation. The next unit, ch06.it02, begins asking what a push must look like to change a spinning object's $\omega$.

## Torque and the Lever Arm

## Torque and the Lever Arm

### Advance Organizer

**Where this fits.** Earlier in this chapter you learned to *describe* spinning: angle in radians, angular velocity $\omega$, angular acceleration $\alpha$, and the rim relations $v = r\omega$ and $a_t = r\alpha$. Those describe what a spin looks like. They do not say what makes a spin start, speed up or reverse.

**The problem this unit solves.** A force arrow has a size and a direction, but it does not say *where* it acts. Yet the same 50 N pull on a wrench behaves very differently at the tip, near the bolt, or along the handle. We need one signed number for "how strongly does this force try to turn things about a chosen point?" That number is **torque**.

**Three terms, defined before use:**

- **Axis**: the fixed point (in our flat x–y pictures, a line sticking out of the page through that point) that the object turns about. A bolt, a hinge and a wheel's centre are axes.
- **Line of action**: the infinitely long straight line that runs along a force arrow, extended forwards and backwards through the point where the force is applied.
- **Rigid**: an object that does not bend, so pushing at one point moves the whole object as one piece.

**One-sentence refreshers of what you need:**

- *Triangles (ch00.it05):* in a right triangle, $\sin\theta$ = opposite ÷ hypotenuse, and the shortest distance from a point to a line is the perpendicular one.
- *Vectors (ch00.it06):* an arrow splits into an x-part and a y-part, and the parts have signs.
- *Free-body diagrams (ch02.it04):* each force is drawn as an arrow starting at the place where it acts.

**Conventions for this unit.** All positions and forces lie in the x–y plane, and the axis is perpendicular to that plane. **Counterclockwise (CCW) is positive**, the same direction in which angles are measured when you use sine and cosine. When no axis is named, it is the origin.

```mermaid
flowchart LR
  A["Chosen axis O"] --> R["Position vector r: arrow from O to the point where the force acts"]
  B["Force vector F"] --> L["Line of action: infinite line along F through that point"]
  A --> D["Lever arm d: shortest distance from O to the line of action"]
  L --> D
  R --> P["Part of F perpendicular to r"]
  B --> P
  D --> T["Torque tau = F times d, sign by rotation sense"]
  P --> T2["Torque tau = r times F-perpendicular, same sign rule"]
  R --> X["Torque tau = r_x F_y minus r_y F_x"]
  B --> X
  T <-->|"always the same number"| X
  T2 <-->|"always the same number"| X
```

### Entry Prediction

> [!question] Entry Prediction  
> A wrench is 0.30 m long, with the bolt at one end (the axis). You apply the same 50 N force at the other end, three different ways:
>
> **A.** perpendicular to the handle (a sideways pull),  
> **B.** at 30° away from the handle's own direction (mostly along it, slightly sideways),  
> **C.** straight along the handle, directly away from the bolt.
>
> Commit before reading on: rank A, B, C from "turns the bolt hardest" to "least". Then say what would happen in case C if you pulled with 500 N instead.

> [!check]- Answer & Why  
> Ranking: **A > B > C**. A is hardest because the whole pull is sideways, which is the only kind that tries to swing the handle's tip around the bolt. B has only part of its pull sideways (half of it, because $\sin 30° = 0.5$). C is zero. A pull straight along the handle can only drag the tip directly away from the bolt, and a rigid wrench cannot swing that way. In C, 500 N gives *still zero*: its line of action runs straight through the bolt, so no amount of force makes it turn. This foreshadows the key idea: **direction and location matter, not just size.**

### Intuition to Formalism (Concreteness Fading)

#### Stage 1: Concrete (a door)

Push a door at its handle, 0.8 m from the hinge, with a modest 20 N perpendicular to the door. It swings easily. Now push at a spot 0.05 m from the hinge with the *same* 20 N. It barely responds. You need around 16 times the force there to match the effect.

Two more experiences:

- Push at the handle but aim your push *along the door's face*, toward the hinge. The door does nothing, however hard you shove.
- Push perpendicular at the handle in the opposite direction, and the door swings the opposite way.

So three things control the turning effect: **how far** from the axis you push, **how sideways** your push is, and **which way** it turns. The next stage encodes all three in one picture.

#### Stage 2: Representational (the angled wrench pull)

Set the bolt at the origin O and lay the wrench along $+x$, so the handle tip is at $\vec r = (0.30,\,0)$ m. Pull with 50 N at 30° above the handle direction.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 330" role="img" aria-label="Angled wrench pull showing position vector r, force F, line of action, and the perpendicular lever arm d" style="max-width:480px;width:100%;height:auto">  
<title>(svg_diagram) Lever arm of a 30-degree wrench pull: d is the perpendicular distance from the axis O to the line of action of F</title>  
<line x1="60" y1="180" x2="260" y2="180" stroke="currentColor" stroke-width="8" stroke-linecap="round" opacity="0.35" />  
<circle cx="60" cy="180" r="7" fill="currentColor" />  
<text x="38" y="168" font-size="14" fill="currentColor">O (axis)</text>  
<line x1="60" y1="198" x2="260" y2="198" stroke="currentColor" stroke-width="1.5" marker-end="url(#ah)" />  
<text x="130" y="216" font-size="14" fill="currentColor">r = 0.30 m</text>  
<line x1="110" y1="266.6" x2="400" y2="99.2" stroke="currentColor" stroke-width="1.5" stroke-dasharray="6 5" />  
<text x="300" y="250" font-size="13" fill="currentColor">line of action of F</text>  
<line x1="260" y1="180" x2="364" y2="120" stroke="currentColor" stroke-width="3" marker-end="url(#ah)" />  
<text x="340" y="108" font-size="14" fill="currentColor">F = 50 N</text>  
<path d="M300,180 A40,40 0 0 0 294.6,160" fill="none" stroke="currentColor" stroke-width="1.5" />  
<text x="304" y="176" font-size="13" fill="currentColor">30°</text>  
<line x1="60" y1="180" x2="110" y2="266.6" stroke="currentColor" stroke-width="2.5" />  
<path d="M104,256.2 L114.4,250.2 L120.4,260.6" fill="none" stroke="currentColor" stroke-width="1.5" />  
<text x="14" y="236" font-size="14" fill="currentColor">d = 0.15 m</text>  
<text x="14" y="254" font-size="12" fill="currentColor">(d = r sin 30°)</text>  
</svg>

Read the picture in three steps:

1. Extend the force arrow into its dashed line of action.
2. Drop the shortest segment from O to that line. It meets the line at a right angle, and its length is the **lever arm** $d$.
3. The triangle O–P–foot has hypotenuse $r = 0.30$ m and angle 30° at P, so $d = r\sin 30° = 0.15$ m.

#### Stage 3: Abstract (the invariant rule)

**Torque** about O is the force's size times its lever arm, with a sign for the turning sense:

$$
|\tau| = F\,d \qquad\text{where}\qquad d = r\sin\theta,
$$

with $\theta$ the angle between $\vec r$ and $\vec F$. In components, with $\vec r = (r_x, r_y)$ and $\vec F = (F_x, F_y)$:

$$
\tau = r_x F_y - r_y F_x
$$

The unit is the **newton-metre (N·m)**, which is force × distance. **Sign rule:** $\tau>0$ if the force tends to turn things counterclockwise about the axis, and $\tau<0$ if clockwise.

### Worked Example 1: One torque, three routes

*Setup:* $\vec r = (0.30,\,0)$ m, and $\vec F = (50\cos30°,\; 50\sin30°) = (43.30,\; 25.0)$ N.

**Route 1: Lever arm.**

- *Step:* find $d$ from the geometry. *Why:* torque depends only on the line of action, and $d$ is the distance from O to that line. $d = 0.30\sin30° = 0.15$ m.
- *Step:* multiply. $|\tau| = 50 \times 0.15 = 7.5$ N·m.

**Route 2: Perpendicular component.**

- *Step:* split $\vec F$ into a part along $\vec r$ and a part perpendicular to it. *Why:* only the perpendicular part can swing the tip around the bolt. $F_\perp = 50\sin30° = 25$ N, and the along-handle part, 43.3 N, contributes nothing.
- *Step:* $|\tau| = r\,F_\perp = 0.30 \times 25 = 7.5$ N·m.

**Route 3: Components.**

- *Step:* $\tau = r_xF_y - r_yF_x = (0.30)(25.0) - (0)(43.30) = 7.5$ N·m.

**Sign:** the pull points up from a handle lying to the right of the axis, so it tends to swing the tip CCW, and $\tau = +7.5$ N·m. This agrees with Route 3, whose output is already signed. In the first two routes you attach the sign by looking at the picture.

**Check:** all three routes give 7.5 N·m, which is half of the perpendicular-pull value (15 N·m) because $\sin30° = 0.5$. That is consistent with the entry prediction.

### Why the Components Formula Equals the Area of a Parallelogram

Place $\vec r$ and $\vec F$ tail-to-tail at the axis and complete the parallelogram. Its area is base × height. Take $\vec r$ as the base, so the base is $r$. The height is the part of $\vec F$ standing perpendicular to $\vec r$, which is $F\sin\theta$. So:

$$
\text{area} = r \cdot F\sin\theta = |\tau|
$$

The components formula $r_xF_y - r_yF_x$ is the determinant of the 2×2 table with rows $(r_x, r_y)$ and $(F_x, F_y)$. It gives this signed area: positive when turning from $\vec r$ toward $\vec F$ is counterclockwise, negative when clockwise.

**Numeric check.** Take $\vec r = (2, 1)$ m and $\vec F = (3, 4)$ N.

- Components: $\tau = (2)(4) - (1)(3) = 5$ N·m, positive, so CCW.
- Geometry: $|\vec r| = \sqrt5 = 2.236$ m, and $|\vec F| = 5$ N. The angle of $\vec r$ is $\tan^{-1}(1/2) = 26.57°$ and the angle of $\vec F$ is $\tan^{-1}(4/3) = 53.13°$, so $\theta = 26.57°$. Then $2.236 \times 5 \times \sin26.57° = 2.236 \times 5 \times 0.4472 = 5.00$. ✓

The determinant is an arithmetic shortcut to the same lever-arm number. It needs no angle and no picture, and it handles the sign automatically.

### Faded Examples

> [!question] Faded Example A (one step is yours)  
> *Top view of a door.* The hinge (axis) is at the origin, the closed door lies along $+x$, and you push at a point 0.9 m from the hinge with 30 N, aimed in the $-y$ direction (pressing the door shut).
>
> 1. Vectors: $\vec r = (0.9,\,0)$ m, $\vec F = (0,\,-30)$ N. *(given)*
> 2. Formula: $\tau = r_xF_y - r_yF_x$. *(given)*
> 3. **Your step:** compute $\tau$ with its sign, and say in words which way it turns the door.

> [!check]- Answer & Why  
> $\tau = (0.9)(-30) - (0)(0) = -27$ N·m. The negative sign means **clockwise**: the door tip at $+x$ is pushed toward $-y$, which swings it clockwise as seen from above. Cross-check by lever arm: the line of action is the vertical line $x = 0.9$, so $d = 0.9$ m and $|\tau| = 30 \times 0.9 = 27$. ✓ The sign comes from the direction of the push, not from the size of any number.

> [!question] Faded Example B (set up and finish it yourself)  
> The axis is at the origin. A force of 40 N pointing in the $+x$ direction acts at the point $\vec r = (0,\,0.25)$ m, straight above the axis.
>
> 1. Write $\vec F$ in components.
> 2. Compute $\tau$ (value and sign).
> 3. Find the lever arm $d$ by drawing the line of action. Check $|\tau| = Fd$.

> [!check]- Answer & Why  
> $\vec F = (40,\,0)$ N. $\tau = r_xF_y - r_yF_x = (0)(0) - (0.25)(40) = -10$ N·m, which is **clockwise**. The line of action is the horizontal line $y = 0.25$, whose distance from the origin is $d = 0.25$ m, so $|\tau| = 40 \times 0.25 = 10$ N·m. ✓ Sense check: pushing right on the *top* of a wheel turns it clockwise. Notice that $r_x = 0$ and $F_y = 0$, so only the second product survived. Here $r_y$ is the perpendicular distance from the axis to a horizontal force's line of action.

### First-Principles Mechanism & Misconceptions

#### Why only the perpendicular part of the force counts

The wrench is rigid, so its tip stays a fixed distance from O. The tip can only travel along a circle around O, and that path's direction at any instant is tangent to the circle, perpendicular to $\vec r$ (velocity is tangent to the path). Split the force into two parts:

- **Along $\vec r$:** this pushes the tip toward or away from O. A rigid object forbids that motion, so this part has no turning effect.
- **Perpendicular to $\vec r$:** this points along the path the tip *can* follow. It carries the turning effect.

The multiplication by $r$ reflects an experimental fact about levers: for the same sideways push, the turning effect grows in proportion to the distance from the axis. Doubling the distance doubles it, and this is the proportional scaling you already know. Torque is *defined* as the product that matches this behaviour. Later units show what it predicts.

#### Why only the line of action matters

Slide the point of application along the force's own line by a multiple $s$ of the force, so $\vec r' = \vec r + s\vec F$. Then:

$$
\tau' = (r_x + sF_x)F_y - (r_y + sF_y)F_x = r_xF_y - r_yF_x + s(F_xF_y - F_yF_x) = \tau
$$

The extra terms cancel exactly. *Check:* with $\vec r = (2,1)$, $\vec F = (3,4)$, $s=1$, we get $\vec r' = (5,5)$ and $\tau' = (5)(4)-(5)(3) = 5$ ✓. So the same pull applied anywhere along its line of action gives the same torque. That is why we draw lines of action.

#### Boundary conditions

- **A torque is meaningful only about a stated axis.** Change the axis and the same force gives a different torque (see the contrasting cases).
- This unit stays in 2D: forces and positions in one plane, axis perpendicular to it. That is why one signed number suffices.
- The "perpendicular part" argument assumed a rigid object held at the axis.

#### Misconception 1: "A bigger force always gives a bigger torque"

> [!question] Predict  
> You push on a door with 100 N applied exactly at the hinge edge, and then with only 20 N applied perpendicular at the handle, 0.8 m from the hinge. Which gives the larger torque about the hinge?

> [!check]- Answer & Why (Refute → Repair)  
> **Refute.** The handle push wins. At the hinge, $\vec r = (0,0)$, so $\tau = r_xF_y - r_yF_x = 0$ no matter how large $\vec F$ is. The handle push gives $(0.8)(20) = 16$ N·m. The 100 N push has a lever arm of zero because its line of action passes through the axis.  
> **Repair.** Force size is only *one* of three ingredients: size, direction (how sideways it is), and distance (lever arm). A force that passes through the axis, such as the 500 N pull along the handle in the entry prediction, has zero torque about it.

#### Misconception 2: "Torque is work, because both are N·m"

> [!question] Predict  
> You pull perpendicular on a 0.30 m wrench with 50 N, but the bolt is rusted solid and does not move at all. What are the torque about the bolt and the work done by your force?

> [!check]- Answer & Why (Refute → Repair)  
> **Refute.** The torque is $0.30 \times 50 = 15$ N·m, but the work is **zero**, because the point where you pull has not displaced. Work needs a displacement and uses the part of the force **parallel to that displacement**. Torque needs no motion and uses the part of the force **perpendicular to $\vec r$**, which measures distance from an axis. Matching units are a necessary check, not proof of same identity. Newton-metres count as joules only for energy. We write torque as N·m and never as J.  
> **Repair.** Think of two different measurements of the same pair of vectors, as the table in the next section shows.

### Contrasting Cases

All torques are about the origin unless stated. Positive means CCW.

| # | Situation | $\vec r$ (m) | $\vec F$ (N) | Lever arm $d$ (m) | $\tau$ (N·m) | What it teaches |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Wrench, sideways pull | (0.30, 0) | (0, 50) | 0.30 | **+15** | Full force is perpendicular; maximum for these numbers |
| 2 | Wrench, 30° pull | (0.30, 0) | (43.3, 25.0) | 0.15 | **+7.5** | Same force and place, less sideways, less torque |
| 3 | Wrench, pull along handle | (0.30, 0) | (50, 0) | 0 | **0** | Line of action passes through the axis |
| 4 | 20 N at door handle | (0.8, 0) | (0, 20) | 0.8 | **+16** | Small force, large arm |
| 5 | 100 N at hinge | (0, 0) | (0, 100) | 0 | **0** | Large force, no arm |
| 6 | Sideways pull, reversed | (0.30, 0) | (0, −50) | 0.30 | **−15** | Opposite sense gives opposite sign |

**One force, three axes.** A fixed 10 N downward force $\vec F = (0,-10)$ acts at the point $(1, 0)$. The position vector is measured from the axis to the point, so it changes with the axis:

| Axis at | $\vec r$ = point − axis | $\tau = r_xF_y - r_yF_x$ |
| --- | --- | --- |
| (0, 0) | (1, 0) | $-10$ N·m |
| (1, 0) | (0, 0) | $0$ |
| (2, 0) | (−1, 0) | $+10$ N·m |

The force never changed, yet torque went negative, zero, then positive. This is why *every* torque statement must name its axis.

**Non-example.** Two different products of the same vectors:

| Product | Formula | Picks out | Value for $\vec r=(2,1)$, $\vec F=(3,4)$ |
| --- | --- | --- | --- |
| Dot (the work-style projection; ch04.it01) | $r_xF_x + r_yF_y$ | the *parallel* part of $\vec F$ | 10 |
| 2D cross (torque) | $r_xF_y - r_yF_x$ | the *perpendicular* part of $\vec F$ | 5 |

*Check:* $10^2 + 5^2 = 125 = |\vec r|^2|\vec F|^2 = 5 \times 25$ ✓. The two products share the same magnitudes ($rF$) and split it with cosine and sine. An along-the-handle pull has dot = $rF$ and cross = 0. A sideways pull has the reverse.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In your own words, explain why a pull directed straight along a wrench handle (away from the bolt) produces zero torque, using the words *line of action* and *lever arm*. Then write the components formula for torque and state the sign rule.

> [!check]- Answer & Why  
> The line of action of that pull passes through the bolt (the axis), so the shortest distance from the axis to the line, the lever arm, is 0 and $\tau = Fd = 0$. Physically, the force can only drag the rigid tip toward or away from the axis, never around it. Formula: $\tau = r_xF_y - r_yF_x$, with $\vec r$ measured from the axis to where the force acts. Positive is counterclockwise and negative is clockwise. Getting the signs correct is a matter of the order of the product: $r_xF_y$ first, $r_yF_x$ subtracted.

> [!question] 2. Discrimination  
> Which of these has the largest **magnitude** of torque about the axis? Compute each.  
> (a) 10 N perpendicular to $\vec r$, at $r = 2.0$ m.  
> (b) 40 N at $r = 1.0$ m, with 60° between $\vec r$ and $\vec F$.  
> (c) 100 N perpendicular to $\vec r$, at $r = 0.10$ m.  
> (d) 500 N directed along $\vec r$, at $r = 3.0$ m.

> [!check]- Answer & Why  
> (a) $10 \times 2.0 = 20$; (b) $40 \times 1.0 \times \sin60° = 34.6$; (c) $100 \times 0.10 = 10$; (d) $500 \times 3.0 \times \sin0° = 0$. **(b) is largest**, at 34.6 N·m. The trap is (d), which has by far the largest force but a line of action through the axis, so its torque is zero. Torque combines force, distance and angle, and no single one of them decides it.

> [!question] 3. Novel transfer  
> A crank has its axis at the origin. A force of $\vec F = (20,\,10)$ N acts at the point $\vec r = (-0.30,\,0.40)$ m.  
> (a) Find the torque (value and sense).  
> (b) Verify using $|\vec r|$, $|\vec F|$ and the angle between them.  
> (c) What is the torque of this same force about an axis located *at the point of application*?

> [!check]- Answer & Why  
> (a) $\tau = r_xF_y - r_yF_x = (-0.30)(10) - (0.40)(20) = -3 - 8 = -11$ N·m, so **11 N·m clockwise**. Sense check: the point is to the upper left, and pushing right on the upper side of an axis turns things clockwise.  
> (b) $|\vec r| = 0.5$ m and $|\vec F| = 22.36$ N. $\vec r$ points at $126.87°$ and $\vec F$ at $26.57°$, so $\vec F$ lies $100.3°$ clockwise from $\vec r$. Then $0.5 \times 22.36 \times \sin(-100.3°) = -11.0$ N·m ✓.  
> (c) With the axis at the point, $\vec r = (0,0)$, so $\tau = 0$. The torque depends on the axis chosen.

> [!question] 4. Spiral link (vectors and work)  
> A 50 N perpendicular pull acts at the tip of a 0.30 m wrench, so $\vec r = (0.30, 0)$ and $\vec F = (0, 50)$.  
> (a) Compute $\vec r\cdot\vec F = r_xF_x + r_yF_y$ and $\tau = r_xF_y - r_yF_x$.  
> (b) The wrench rotates the bolt, and the tip moves 0.01 m along the direction of the force. Using the work idea from ch04.it01, find the work done by the force over that displacement, and compare its unit with the torque's.

> [!check]- Answer & Why  
> (a) The dot product is $(0.30)(0) + (0)(50) = 0$, and the torque is $(0.30)(50) - (0)(0) = 15$ N·m. A perpendicular pull has no part along $\vec r$ (dot = 0) and all of its size perpendicular (cross at its maximum). The two products are complementary projections of $\vec F$ relative to $\vec r$.  
> (b) Work is the force's parallel part times displacement: $50 \times 0.01 = 0.5$ J. This is a different quantity from the 15 N·m torque. Torque exists even when the displacement is zero (the rusted bolt), and work does not. The work here uses the displacement of the point, parallel to the force, whereas the torque uses the distance from the axis, perpendicular to the force.

### Retention Anchors

**Lean primitives**

- *Axis*: the chosen point (axis perpendicular to the page) about which turning is measured.
- *Line of action*: the infinite line along a force through where it acts.
- *Lever arm $d$*: the shortest (perpendicular) distance from the axis to the line of action.
- *Torque*: $|\tau| = F\,d = r\,F_\perp = rF\sin\theta$, with units N·m.
- *Signed form*: $\tau = r_xF_y - r_yF_x$, which is the signed area of the parallelogram built from $\vec r$ and $\vec F$. CCW is positive, CW is negative.

**Causal edges**

- Only the part of $\vec F$ perpendicular to $\vec r$ can swing a rigid tip around the axis, so only that part counts.
- Torque depends on the line of action alone, so sliding the force along its line changes nothing.
- Changing the axis changes $\vec r$ and so changes $\tau$, even though the force is unchanged.
- Swapping the force's turning sense flips the sign.

**Refuted misconceptions**

- *"Bigger force always means bigger torque"*: a force through the axis has zero torque however large it is. Size, direction and distance all matter.
- *"Torque is work because both are N·m"*: torque needs no displacement and uses the part of $\vec F$ perpendicular to $\vec r$, while work needs displacement and uses the part parallel to it. Quote torque in N·m, never in J.

**Boundary:** a torque is meaningful only about a stated axis. In this unit all forces and positions lie in one plane and the axis is perpendicular to it. The next unit (ch06.it03) places several of these signed torques on one object.

## Static Equilibrium

## Static Equilibrium

### Advance Organizer

**Goal.** You will find the forces that hold a beam or ladder still, and find the moment it starts to tip or slip.

**Terms you need**

| Term | Plain meaning |
| --- | --- |
| **Static** | At rest, and staying at rest |
| **Rigid body** | An object whose bending or squashing is small enough to ignore |
| **Support force** | A force from whatever holds the object: floor, wall, hinge, cable |
| **Pivot** | The point you choose to measure torques about |
| **Line of action** | The straight line through a force arrow, extended both ways |
| **Uniform** beam | Mass spread evenly along its length |

**Refreshers**

- **Two linked equations:** solve one equation for an unknown, then substitute it into the other.
- **Centre of mass:** it is the mass-weighted average position, $x_{cm}=\sum m_i x_i / \sum m_i$.
- **Torque:** it is force × perpendicular lever arm, counterclockwise positive, or in components $\tau = xF_y - yF_x$ with $x, y$ measured from the pivot.

**When to use this procedure:** an object is at rest, forces act at *different places* on it, and you want an unknown force, position or limit.

> [!question] Entry Prediction  
> You hold a steering wheel at 9 o'clock and 3 o'clock. Your left hand pushes **up** with 10 N and your right hand pushes **down** with 10 N. The two pushes add to zero. Does the wheel stay still?

> [!check]- Answer & Why  
> **No. It turns clockwise.** Zero net force means the wheel's centre does not accelerate. It says nothing about turning. Each hand twists the wheel the same way, so the two torques add even though the two forces cancel.

---

### Conceptual Why + Worked Example

#### Why one condition is not enough

Put numbers on the steering wheel, with radius 0.18 m and the pivot at the centre.

| Hand | $x$ (m) | $F_y$ (N) | $\tau = xF_y$ (N·m) |
| --- | --- | --- | --- |
| Left | $-0.18$ | $+10$ | $-1.8$ |
| Right | $+0.18$ | $-10$ | $-1.8$ |
| **Total** |  | **0** | **$-3.6$** |

A flat rigid body can move in three ways: shift sideways, shift up or down, and turn. To stay still, it needs one condition for each:

$$
\sum F_x = 0 \qquad \sum F_y = 0 \qquad \sum \tau = 0
$$

This changes how you draw. A point-particle free-body diagram puts every force on one dot. An **extended free-body diagram** draws the object's shape and puts each arrow *where that force acts*, because location decides torque.

#### Where to draw the weight

Gravity pulls on every piece of an object. Take a very light rod with 1 kg at $x=0.5$ m and 3 kg at $x=1.5$ m, and measure torques about $x=0$.

- Piece by piece: $-(0.5)(9.8) - (1.5)(29.4) = -49$ N·m
- All 4 kg at the centre of mass, $x_{cm}=1.25$ m: $-(1.25)(39.2) = -49$ N·m

They match because $\sum m_i g x_i = g\sum m_i x_i = Mg\,x_{cm}$. So **draw the whole weight as one arrow at the centre of mass**. This holds when $g$ is the same across the object, which is true for everyday sizes.

#### Worked Example 1: a loaded beam

A uniform 20 kg beam, 4.0 m long, rests on supports A (left end) and B (right end). A 30 kg box sits 1.0 m from A. Find both support forces.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 245" width="520" role="img">  
<title>Extended free-body diagram of the loaded beam (svg_diagram)</title>  
<rect x="0" y="0" width="520" height="245" fill="`#ffffff`" />  
<text x="260" y="24" text-anchor="middle" font-size="14" fill="`#111111`">Loaded beam: extended free-body diagram (svg_diagram)</text>  
<rect x="60" y="90" width="400" height="12" fill="`#dddddd`" stroke="`#111111`" />  
<circle cx="260" cy="96" r="4" fill="`#111111`" />  
<line x1="60" y1="165" x2="60" y2="114" stroke="`#1d4ed8`" stroke-width="3" />  
<polygon points="60,102 54,115 66,115" fill="`#1d4ed8`" />  
<line x1="460" y1="165" x2="460" y2="114" stroke="`#1d4ed8`" stroke-width="3" />  
<polygon points="460,102 454,115 466,115" fill="`#1d4ed8`" />  
<line x1="160" y1="102" x2="160" y2="150" stroke="`#b91c1c`" stroke-width="3" />  
<polygon points="160,162 154,149 166,149" fill="`#b91c1c`" />  
<line x1="260" y1="102" x2="260" y2="150" stroke="`#b91c1c`" stroke-width="3" />  
<polygon points="260,162 254,149 266,149" fill="`#b91c1c`" />  
<text x="60" y="182" text-anchor="middle" font-size="13" fill="`#1d4ed8`">N_A</text>  
<text x="460" y="182" text-anchor="middle" font-size="13" fill="`#1d4ed8`">N_B</text>  
<text x="160" y="180" text-anchor="middle" font-size="13" fill="`#b91c1c`">box 294 N</text>  
<text x="260" y="180" text-anchor="middle" font-size="13" fill="`#b91c1c`">beam 196 N</text>  
<line x1="60" y1="207" x2="460" y2="207" stroke="`#111111`" />  
<path d="M60 202V212 M160 202V212 M260 202V212 M460 202V212" stroke="`#111111`" />  
<text x="60" y="229" text-anchor="middle" font-size="12" fill="`#111111`">0</text>  
<text x="160" y="229" text-anchor="middle" font-size="12" fill="`#111111`">1.0 m</text>  
<text x="260" y="229" text-anchor="middle" font-size="12" fill="`#111111`">2.0 m</text>  
<text x="460" y="229" text-anchor="middle" font-size="12" fill="`#111111`">4.0 m</text>  
</svg>

**Step 1: choose the pivot.** Put it at A. $N_A$ then has zero lever arm and drops out of the torque equation, leaving one unknown.

**Step 2: torques about A.** Weights twist clockwise (negative) and $N_B$ twists counterclockwise (positive).

$$
-(1.0)(294) - (2.0)(196) + (4.0)N_B = 0 \;\Rightarrow\; N_B = 171.5\text{ N}
$$

**Step 3: vertical forces.** This gives the other unknown.

$$
N_A + 171.5 - 294 - 196 = 0 \;\Rightarrow\; N_A = 318.5\text{ N}
$$

**Step 4: sense check.** The box is nearer A, so A should carry more. It does. The supports do *not* simply share the weight equally.

#### The pivot does not have to be a hinge

A common belief is that torques must be measured about a real hinge or support. Test it by solving the same beam about B:

$$
-(4.0)N_A + (3.0)(294) + (2.0)(196) = 0 \;\Rightarrow\; N_A = 318.5\text{ N}
$$

Now use the point under the box, where there is no support at all:

$$
-(1.0)(318.5) - (1.0)(196) + (3.0)(171.5) = 0 \;\checkmark
$$

**Why any point works:** nothing is turning about *any* point. In algebra, moving the pivot changes the total torque only by (shift distance) × (net force), and the net force is zero.

So pick the pivot for convenience: **put it where the lines of action of the most unknown forces cross.** A second pivot gives a useful check, but never a fourth independent equation.

#### Worked Example 2: the tipping point

Move support B inward to $x = 3.0$ m. A 30 kg child walks right, past B. How far can the child go before the beam tips?

**Key idea:** support A can only *push up*. It cannot pull the beam down. As the child moves out, $N_A$ shrinks. The tipping point is where $N_A = 0$.

**Pivot at B**, which removes the unknown $N_B$. The beam's weight acts 1.0 m left of B. The child is $d$ metres right of B.

$$
-(3.0)N_A + (1.0)(196) - d\,(294) = 0
$$

**Set $N_A = 0$:** $d = 196/294 = 0.67$ m, so the child can reach $x = 3.67$ m.

Beyond that point the equation demands a negative $N_A$. That is the mathematics telling you the support would have to pull, so the beam lifts off A.

#### Worked Example 3: a ladder

A uniform 12 kg ladder, 5.0 m long, leans on a frictionless wall (it can only push straight out). Its base is on a rough floor, 3.0 m from the wall, with $\mu_s = 0.40$. Does it hold?

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 440 350" width="440" role="img">  
<title>Extended free-body diagram of a leaning ladder (svg_diagram)</title>  
<rect x="0" y="0" width="440" height="350" fill="`#ffffff`" />  
<text x="220" y="22" text-anchor="middle" font-size="14" fill="`#111111`">Ladder: extended free-body diagram (svg_diagram)</text>  
<line x1="40" y1="293" x2="340" y2="293" stroke="`#777777`" stroke-width="3" />  
<line x1="283" y1="40" x2="283" y2="293" stroke="`#777777`" stroke-width="3" />  
<line x1="100" y1="290" x2="280" y2="50" stroke="`#111111`" stroke-width="6" />  
<line x1="280" y1="50" x2="220" y2="50" stroke="`#1d4ed8`" stroke-width="3" />  
<polygon points="208,50 221,44 221,56" fill="`#1d4ed8`" />  
<line x1="100" y1="290" x2="100" y2="224" stroke="`#1d4ed8`" stroke-width="3" />  
<polygon points="100,212 94,225 106,225" fill="`#1d4ed8`" />  
<line x1="100" y1="290" x2="155" y2="290" stroke="`#15803d`" stroke-width="4" />  
<polygon points="168,290 154,283 154,297" fill="`#15803d`" />  
<line x1="190" y1="170" x2="190" y2="222" stroke="`#b91c1c`" stroke-width="3" />  
<polygon points="190,235 184,221 196,221" fill="`#b91c1c`" />  
<text x="210" y="42" font-size="13" fill="`#1d4ed8`">N_w</text>  
<text x="66" y="220" font-size="13" fill="`#1d4ed8`">N_f</text>  
<text x="166" y="278" font-size="13" fill="`#15803d`">f</text>  
<text x="198" y="232" font-size="13" fill="`#b91c1c`">117.6 N</text>  
<text x="190" y="325" text-anchor="middle" font-size="13" fill="`#111111`">3.0 m (base to wall)</text>  
<text x="293" y="170" font-size="13" fill="`#111111`">4.0 m high</text>  
</svg>

**Step 1: find the geometry.** By Pythagoras, the top is $\sqrt{5^2-3^2}=4.0$ m high. The centre of mass is halfway up, at $(1.5, 2.0)$.

**Step 2: forces.** Friction $f$ points toward the wall, because the base would otherwise slide away from it.

$$
\sum F_x:\; f - N_w = 0 \qquad \sum F_y:\; N_f - 117.6 = 0
$$

**Step 3: torques about the base.** This removes both $N_f$ and $f$. The wall force has $F_x=-N_w$ at height $y=4.0$, so $-yF_x = +4.0N_w$.

$$
-(1.5)(117.6) + (4.0)N_w = 0 \;\Rightarrow\; N_w = 44.1\text{ N} = f
$$

**Step 4: assume it sticks, then test.** The most friction available is $\mu_s N_f = 0.40 \times 117.6 = 47.0$ N. We need only 44.1 N, so **the ladder holds**.

#### The procedure

```mermaid
flowchart TD
    A["Choose the rigid body"] --> B["Draw each force where it acts"]
    B --> C{"More unknowns than useful equations?"}
    C -- Yes --> D["Look for a limit condition; otherwise deformation model needed"]
    D -- Limit found --> E
    C -- No --> E["Pivot where most unknown force lines cross"]
    E --> F["Torque equation, then force equations"]
    F --> G["Test limits: push-only supports, friction maximum"]
    G --> H["Check with a second pivot"]
```

---

### Faded Example

> [!question] How high can the painter climb?  
> A 60 kg painter (weight 588 N) climbs the ladder from Worked Example 3. When the painter is a distance $s$ *along the ladder*, their position is $(0.6s,\; 0.8s)$. Find the value of $s$ at which the ladder is about to slip.
>
> 1. Vertical forces: $N_f = $ ______
> 2. Maximum friction: $f_{max} = $ ______
> 3. Torques about the base: -(1.5)(117.6) - (\text{______})(588) + \text{______} = 0
> 4. At the slipping point, $N_w = f = $ ______
> 5. Solve: $s = $ ______

> [!check]- Answer & Why
>
> 1. $N_f = 117.6 + 588 = 705.6$ N. The floor now supports both weights.
> 2. $f_{max} = 0.40 \times 705.6 = 282.2$ N. It must be recalculated, because $N_f$ changed.
> 3. The blanks are $0.6s$ and $4.0N_w$. A vertical force's lever arm is its *horizontal* distance from the pivot, so it is $0.6s$, not $s$.
> 4. $N_w = f_{max} = 282.2$ N. "About to slip" means friction is at its limit.
> 5. $-176.4 - 352.8s + 1128.96 = 0$, so $s = 2.70$ m.
>
> The painter can climb just over halfway. Higher up, their clockwise torque grows, so the wall must push harder, and friction must match that push.

---

### Boundary Conditions & Failure Modes

| Situation | What breaks | What to do |
| --- | --- | --- |
| Beam on **three** vertical supports | Only two useful equations ($\sum F_y$, $\sum\tau$) for three unknowns | A model of how the beam and supports deform is needed |
| Ladder with a **rough** wall too | Four unknown forces, three equations | At the slipping point, both friction limits add equations; below it, deformation matters |
| Push-only support comes out **negative** | It cannot pull | It has lost contact; the object is tipping |
| Hinge component comes out **negative** | Nothing is broken; a hinge can push or pull | The force points opposite to your drawn arrow |
| Object is accelerating | It is not static, and $\sum F = 0$ may fail | Do not use this procedure |
| Object bends a lot | Lever arms change under load | Use the bent shape, which needs a deformation model |

"Three equations" is a maximum for a flat rigid body. It is not a promise that every setup with three unknowns can be solved: forces that are all parallel leave you only two useful equations.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: a hanging sign  
> A uniform 10 kg beam, 3.0 m long, sticks out horizontally from a wall, attached by a hinge. A cable runs from the far end up to the wall, making $30^\circ$ with the beam. A 15 kg sign hangs 2.0 m from the hinge. Find the cable tension and the horizontal and vertical hinge forces. Check your answer with a second pivot.

> [!check]- Answer & Why  
> **Setup.** Take $+x$ away from the wall and $+y$ up. The weights are 98 N at 1.5 m and 147 N at 2.0 m. The unknowns are $T$, $H_x$ and $H_y$.
>
> **Pivot at the hinge**, which removes $H_x$ and $H_y$:
>
> $$
> (3.0)(T\sin30^\circ) - (1.5)(98) - (2.0)(147) = 0 \Rightarrow T = 294\text{ N}
> $$
>
> **Horizontal:** $H_x - 294\cos30^\circ = 0$, so $H_x = 255$ N, away from the wall.
>
> **Vertical:** $H_y + 294\sin30^\circ - 98 - 147 = 0$, so $H_y = 98$ N, upward.
>
> **Check about the far end:** $-(3.0)(98) + (1.5)(98) + (1.0)(147) = 0$ ✓
>
> **Why the tension exceeds the total load (245 N):** only the vertical part of the cable force, 147 N, holds weight up. Its horizontal part squeezes the beam into the wall, and the hinge pushes back.

> [!question] Problem 2 (transfer): tip or slide?  
> A 40 kg crate is 0.60 m wide and 1.20 m tall, with its mass spread evenly. You push horizontally on one side at a height of 1.0 m, slowly increasing the push. With $\mu_s = 0.50$, does the crate slide or tip first? Below what push height would it slide instead?

> [!check]- Answer & Why  
> **Sliding limit.** Here $N = mg = 392$ N, because no other force has a vertical part. Sliding needs $P = 0.50 \times 392 = 196$ N.
>
> **Tipping limit.** The floor touches the whole base, and its normal force can act anywhere along it. As you push harder, that point moves toward the far edge. At tipping it is *at* the edge. Pivot there, which removes both $N$ and friction:
>
> $$
> -(1.0)P + (0.30)(392) = 0 \Rightarrow P = 118\text{ N}
> $$
>
> (This takes the push as left to right, with counterclockwise positive.)
>
> **It tips first**, since 118 N is less than 196 N.
>
> **Critical height:** the two limits are equal when $196h = (0.30)(392)$, so $h = 0.60$ m. Push below 0.60 m and the crate slides.
>
> **Why this is the same method as the beam:** tipping is again the point where the supporting contact can no longer shift or pull to supply the torque needed.

**Pass standard:** both problems solved without looking back, with a diagram showing where each force acts.

---

### Retention Anchors

**Decision triggers**

- "At rest" and "forces at different places" → draw an extended free-body diagram.
- "About to tip" → the force at the lifting support is zero.
- "About to slip" → friction equals $\mu_s N$.
- Too many unknowns in one equation → move the pivot.

**Invariants**

- $\sum F_x = 0$, $\sum F_y = 0$ and $\sum\tau = 0$ must all hold.
- If the forces balance and torques vanish about one point, they vanish about every point.
- Weight acts at the centre of mass when $g$ is uniform.

**Error traps**

| Trap | Correction |
| --- | --- |
| "Forces cancel, so it can't turn" | Remember the steering wheel: check torque separately |
| "The pivot must be the hinge" | Any point works, even one in empty space |
| "Each support takes half" | Solve for each; load position matters |
| Using distance along a ladder as the lever arm | Use the distance *perpendicular* to the force |
| "Friction is $\mu_s N$" | Static friction is only *as large as needed*, up to that limit |

## Moment of Inertia: Where the Mass Sits

## Moment of Inertia: Where the Mass Sits

### Advance Organizer

**Where this fits.** In this chapter you have measured angles in radians, learned that a torque is a force times its perpendicular lever arm, and seen that a point on a spinning body has tangential acceleration $a_t = r\alpha$. All three are ingredients for a single question: *how hard is it to make something spin faster?*

**Quick refreshers** (you have met these already):

- **Second law (ch02.it02):** net force sets acceleration through $\Sigma F = ma$, so mass is the resistance to changing velocity.
- **Angular kinematics (ch06.it01):** angular acceleration $\alpha$ is how fast the spin rate changes, in rad/s², and a point at distance $r$ from the spin line has tangential acceleration $a_t = r\alpha$.
- **Torque (ch06.it02):** torque is force × perpendicular lever arm, signed by rotation sense, in N·m.

**The problem this unit solves.** In straight-line motion, mass tells you how much force a given acceleration costs. For spinning, you need the equivalent number, and a bare mass will not do. Two bodies with identical mass can need very different torques to spin up. Here is a map of what you know and what is missing:

| Straight-line world | Spinning world |
| --- | --- |
| force $F$ | torque $\tau$ |
| acceleration $a$ | angular acceleration $\alpha$ |
| mass $m$ (resistance to speeding up) | **? (this unit)** |

**Terms used below, defined now:**

- **Axis:** the fixed line a body turns about, like a hinge pin. In diagrams it points straight out of the page.
- **Rigid:** every piece keeps its distance from every other piece.
- **Light (massless) stick:** an idealisation. The stick holds the masses in place but contributes no mass of its own.
- **Tangential:** along the circular path at that instant, perpendicular to the line joining the piece to the axis.

---

> [!question] Entry Prediction  
> Two identical 0.50 kg clay balls are fixed on a light 1.0 m stick that is pivoted at its middle.
>
> - **Setup A:** balls 0.10 m either side of the pivot.
> - **Setup B:** balls at the two ends (0.50 m either side).
>
> You apply the same torque to each setup from rest. Commit to a prediction before reading on. Which setup gains spin faster? Is the difference tiny (about the same), modest (about 2×) or large (10× or more)?

> [!check]- Answer & Why  
> Setup A spins up faster, by a factor of **25**. The mass is the same in both, so mass alone cannot explain the difference. What changes is how far each ball sits from the axis. Below we derive that the torque needed scales with mass × (distance)², and $(0.50/0.10)^2 = 25$. If you guessed "about the same," you were using the mass-only picture from straight-line motion, which is the picture this unit replaces.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1 (Concrete): one ball on a stick

**Try it yourself.** Tape two coins near the middle of a ruler and twirl it about its centre. Then move the coins to the ends and twirl again. The ruler's mass has not changed, but the second twirl is far harder to start and to stop.

(svg_diagram) The same two balls, near the axis versus at the ends:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 255" width="100%" role="img" aria-label="(svg_diagram) Same stick and balls, near the axis versus at the ends">  
<title>(svg_diagram) Same light stick, same two 0.50 kg balls: near the axis (A) versus at the ends (B)</title>  
<text x="20" y="25" font-size="14" font-family="sans-serif" fill="currentColor">A: balls near the axis, r = 0.10 m, I = 0.010 kg·m²</text>  
<line x1="120" y1="60" x2="520" y2="60" stroke="currentColor" stroke-width="3" />  
<circle cx="280" cy="60" r="10" fill="`#c0504d`" />  
<circle cx="360" cy="60" r="10" fill="`#c0504d`" />  
<circle cx="320" cy="60" r="5" fill="`#2f6fb5`" />  
<line x1="320" y1="88" x2="360" y2="88" stroke="currentColor" stroke-width="1.5" />  
<line x1="320" y1="82" x2="320" y2="94" stroke="currentColor" stroke-width="1.5" />  
<line x1="360" y1="82" x2="360" y2="94" stroke="currentColor" stroke-width="1.5" />  
<text x="334" y="108" font-size="13" font-family="sans-serif" fill="currentColor">r</text>  
<text x="20" y="140" font-size="14" font-family="sans-serif" fill="currentColor">B: balls at the ends, r = 0.50 m, I = 0.25 kg·m²</text>  
<line x1="120" y1="175" x2="520" y2="175" stroke="currentColor" stroke-width="3" />  
<circle cx="120" cy="175" r="10" fill="`#c0504d`" />  
<circle cx="520" cy="175" r="10" fill="`#c0504d`" />  
<circle cx="320" cy="175" r="5" fill="`#2f6fb5`" />  
<line x1="320" y1="203" x2="520" y2="203" stroke="currentColor" stroke-width="1.5" />  
<line x1="320" y1="197" x2="320" y2="209" stroke="currentColor" stroke-width="1.5" />  
<line x1="520" y1="197" x2="520" y2="209" stroke="currentColor" stroke-width="1.5" />  
<text x="414" y="223" font-size="13" font-family="sans-serif" fill="currentColor">r</text>  
<text x="20" y="246" font-size="12" font-family="sans-serif" fill="currentColor">Blue dot = axis (points out of the page). Red = balls. Stick length 1.0 m, drawn to scale. "I" is defined below.</text>  
</svg>

**Worked Example 1: derive what one ball needs.** A ball of mass $m$ sits at distance $r$ from the axis on a light stick. A force $F$ pushes it perpendicular to the stick (along its circular path). Take counter-clockwise as positive.

1. **Second law along the path:** $F = m\,a_t$. The ball moves on a circle, and the push along its path is what changes its speed. The stick supplies the inward pull that keeps it on the circle, but that is a separate, radial matter.
2. **Rim relation:** $a_t = r\alpha$. A ball farther out must change its speed faster to keep up with the same spin-up.
3. **Substitute step 2 into step 1:** $F = m\,r\,\alpha$.
4. **Torque is force × lever arm.** The push is perpendicular to the stick, so the lever arm is $r$:

$$
\tau = F\,r = (m\,r\,\alpha)\,r = m\,r^{2}\,\alpha
$$

```mermaid
flowchart LR
  A["Second law along the path: F = m·a_t"] --> C["F = m·r·α"]
  B["Rim relation: a_t = r·α"] --> C
  C --> D["Torque = F × lever arm r"]
  D --> E["τ = m r² α"]
```

**Numbers.** Take $m = 2.0$ kg, $r = 0.50$ m and $\alpha = 3.0$ rad/s².

- $a_t = r\alpha = 0.50 \times 3.0 = 1.5$ m/s².
- $F = m a_t = 2.0 \times 1.5 = 3.0$ N.
- $\tau = F r = 3.0 \times 0.50 = 1.5$ N·m.
- Check with the formula: $m r^2 \alpha = 2.0 \times 0.25 \times 3.0 = 1.5$ N·m ✓.

**Dimension check.** kg·m²·(1/s²) = kg·m²/s². A newton-metre is (kg·m/s²)·m = kg·m²/s², so the units match. (The radian is arc ÷ radius, a length ÷ a length, so it carries no unit of its own.)

**Why $r^2$ and not $r$?** Double the distance and two things happen. The ball must accelerate twice as hard along its path, so the force doubles. That doubled force also acts at twice the lever arm, so its torque is $2\times 2 = 4$ times as large.

> [!question] Faded Example 1  
> Same 2.0 kg ball, same $\alpha = 3.0$ rad/s², but now at $r = 1.00$ m. Fill in the blanks:
>
> 1. $F = m a_t$.
> 2. $a_t = (\;\_\_\;)\times\alpha = (\;\_\_\;)$ m/s².
> 3. $F = (\;\_\_\;)$ N, so $\tau = F r = (\;\_\_\;)$ N·m.
>
> How does this torque compare with the 1.5 N·m from Worked Example 1?

> [!check]- Answer & Why  
> 2. $a_t = r\alpha = 1.00 \times 3.0 = 3.0$ m/s².  
> 3. $F = 2.0 \times 3.0 = 6.0$ N, so $\tau = 6.0 \times 1.00 = 6.0$ N·m.
>
> This is **4 times** the earlier torque. The force doubled (6.0 N vs 3.0 N) and the lever arm doubled (1.00 m vs 0.50 m). Check: $m r^2 \alpha = 2.0 \times 1.00 \times 3.0 = 6.0$ ✓.

#### Step 2 (Representational): many balls, one shared $\alpha$

In a rigid body, every piece turns through the same angle in the same time, so every piece has the **same $\alpha$**. Each piece $i$ then needs its own torque $m_i r_i^2\alpha$. Add the pieces up. The shared $\alpha$ factors out:

$$
\text{torque the pieces collectively need} = \left(m_1 r_1^2 + m_2 r_2^2 + \dots\right)\alpha
$$

Here is the stick from the entry prediction, with a target of $\alpha = 4.0$ rad/s²:

| Setup | $r$ of each ball | $m r^2$ per ball | Sum over both balls | Torque needed at $\alpha = 4.0$ |
| --- | --- | --- | --- | --- |
| A (near) | 0.10 m | $0.50 \times 0.0100 = 0.0050$ | 0.010 kg·m² | 0.040 N·m |
| B (ends) | 0.50 m | $0.50 \times 0.250 = 0.125$ | 0.25 kg·m² | 1.0 N·m |

The ratio $0.25/0.010 = 25$ matches the prediction.

> [!question] Faded Example 2  
> A light stick carries a 1.0 kg ball at 0.30 m and a 0.50 kg ball at 0.60 m from the axis (same side, same axis). Work out the bracket $\sum m r^2$ and the torque needed for $\alpha = 2.0$ rad/s². Show each ball's $m r^2$ separately first.

> [!check]- Answer & Why
>
> - Ball 1: $1.0 \times 0.30^2 = 0.090$ kg·m².
> - Ball 2: $0.50 \times 0.60^2 = 0.50 \times 0.36 = 0.18$ kg·m².
> - Sum: $0.27$ kg·m². Torque needed: $0.27 \times 2.0 = 0.54$ N·m.
>
> The lighter ball contributes twice as much as the heavier one because it sits twice as far out and distance counts squared. Mass counts once, distance counts twice over.

#### Step 3 (Abstract): the rule

The bracket depends only on how the mass is arranged around the axis, so it gets a name, the **moment of inertia** $I$:

$$
I = \sum_i m_i\, r_i^{2}\qquad (\text{unit: kg·m}^2)
$$

where $r_i$ is the **perpendicular distance from the axis** to piece $i$, and the axis must always be stated.

With this name, the torque the pieces collectively need for a spin-up $\alpha$ is $I\alpha$. This unit uses that only as bookkeeping: how much torque a given $\alpha$ costs. The next unit turns it into the working law for rotation, with ropes, pulleys and external torques.

---

### First-Principles Mechanism & Misconceptions

**Why the formula looks like this.** Each piece resists a change in its spin for one reason only: Newton's second law makes it resist a change in velocity. The farther out a piece sits, the more its speed has to change for a given $\alpha$ (the rim relation), and the longer the lever arm on which its force acts. Mass supplies the second-law resistance once. Distance enters twice, giving $r^2$.

**Boundary conditions (when this model applies, and when it does not):**

- $I$ belongs to a **body and an axis together**. Change the axis and $I$ changes.
- $r$ is measured **perpendicular to the axis line**, not to a point or the body's centre. A ball high up on a vertical axis counts only by its horizontal distance from that line.
- A piece **on the axis** ($r = 0$) contributes nothing, however heavy.
- The "light stick" is an idealisation. A real stick has its own mass and adds its own terms to the sum.
- The model assumes a **rigid** body, so that all pieces share one $\alpha$.
- For continuous shapes, the sum becomes a sum over very many thin pieces. The resulting coefficients are given as **supplied data** below, not something to memorise.

#### Misconception 1: "Moment of inertia depends only on mass"

> [!question] Predict  
> Setup A and Setup B above hold the same total mass (1.0 kg of balls) on the same stick about the same axis. If $I$ depended only on mass, what would you expect for their torque requirements? What did the table actually give?

> [!check]- Answer & Why (Refute → Repair)  
> **Predicted by the mass-only idea:** identical $I$ and identical torque needs. **Observed:** $I = 0.010$ vs $0.25$ kg·m², a factor of 25, and the coin-on-ruler twirl feels it.
>
> **Repair:** $I = \sum m r^2$ has two ingredients, how much mass and **where it sits** relative to the axis. Mass is the weight of each term. The squared distance decides how much that term counts. In straight-line motion position does not matter, which is why mass alone worked there.

#### Misconception 2: "A body has a single moment of inertia"

> [!question] Predict  
> A uniform rod of mass $M$ and length $L$ can be spun about its middle or about one end (both axes perpendicular to the rod). Which axis is harder to spin about, and roughly by what factor? Estimate by chopping the rod into four equal pieces of mass $M/4$, treating each as a point at its own midpoint, and summing $m r^2$.

> [!check]- Answer & Why (Refute → Repair)  
> Measure $r$ from each axis to the middle of each piece, in units of $L$:
>
| Axis | Piece distances ($L$) | $r^2$ values ($L^2$) | Sum of $r^2$ | $I \approx \tfrac{M}{4}\times$ sum |
| --- | --- | --- | --- | --- |
| Centre | 3/8, 1/8, 1/8, 3/8 | 9/64, 1/64, 1/64, 9/64 | 20/64 | $0.078\,ML^2$ |
| End | 1/8, 3/8, 5/8, 7/8 | 1/64, 9/64, 25/64, 49/64 | 84/64 | $0.328\,ML^2$ |
>
> The end axis is harder by a factor of about 4. Supplied exact values for a thin uniform rod are $\tfrac{1}{12}ML^2$ about the centre and $\tfrac13 ML^2$ about the end (ratio exactly 4). Four pieces already land close, and thinner strips would converge on the exact values.
>
> **Repair:** the same rod, same mass, same shape, has different $I$ about different axes. Always write "$I$ **about** this axis." Why the end axis costs more: about the end, all the mass lies on one side and the far half sits up to $L$ away, while about the centre nothing is farther than $L/2$.

---

### Contrasting Cases

**Supplied data** (not for memorisation): for a body of mass $M$ and radius $R$ spun about an axis through its centre, $I = kMR^2$, where $k$ depends only on the shape. Take $M = 2.0$ kg and $R = 0.30$ m throughout, so $MR^2 = 0.18$ kg·m².

| Case | Where the mass sits relative to the axis | $k$ | $I = kMR^2$ | What it teaches |
| --- | --- | --- | --- | --- |
| **Hoop** (thin ring, axis through centre, perpendicular to the ring) | **All** at distance $R$ | 1 (derived below) | 0.18 kg·m² | The upper bound, since nothing is farther out |
| **Solid disc** (same axis) | Spread evenly from $0$ to $R$ | 1/2 (supplied) | 0.090 kg·m² | Mass near the axis lowers $I$ |
| **Solid sphere** (axis through a diameter) | Bulges around the axis, little far out | 2/5 (supplied) | 0.072 kg·m² | Even more of the mass is near the axis |
| *Non-example:* a 2.0 kg lump **on** the axis | $r = 0$ | 0 | 0 | Mass without distance adds nothing |

**Deriving the hoop.** Cut the ring into many tiny pieces of masses $\Delta m_1, \Delta m_2, \dots$. Each sits at distance $R$, so

$$
I = \sum \Delta m_i R^2 = R^2\sum \Delta m_i = MR^2.
$$

**Limit check.** If every piece of a body lies within distance $R$ of the axis, then every $r_i^2 \le R^2$, so $I \le MR^2$ and $k \le 1$. The hoop reaches this ceiling because it has no mass nearer in.

**Ranking recipe (same $M$, same $R$, same axis type):**

1. Confirm the axis is the same kind for each body.
2. Ask what fraction of each body's mass sits **far** from the axis.
3. More mass far out means larger $I$. Hoop > disc > solid sphere.

Mass alone ties all three at 2.0 kg, so the ranking shows the mass-only rule failing again.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, derive $\tau = m r^2\alpha$ for one ball of mass $m$ on a light stick, pushed perpendicular to the stick. Name each law or relation you use at each step.

> [!check]- Answer & Why
>
> 1. Second law along the path: $F = m a_t$.
> 2. Rim relation: $a_t = r\alpha$.
> 3. Substitute: $F = m r\alpha$.
> 4. Torque = force × perpendicular lever arm $r$: $\tau = F r = m r^2\alpha$.
>
> Two factors of $r$ appear for two different reasons: one from the rim relation (more force for the same $\alpha$) and one from the lever arm. That is why the dependence is squared.

> [!question] 2. Discrimination: which is "harder to spin"?  
> On the same light stick and axis, Ball P has mass 3.0 kg at 0.40 m and Ball Q has mass 1.0 kg at 0.80 m. Which gives the larger $I$? For the same $\alpha$, which needs more torque, and what is the ratio?

> [!check]- Answer & Why  
> $I_P = 3.0 \times 0.40^2 = 0.48$ kg·m²; $I_Q = 1.0 \times 0.80^2 = 0.64$ kg·m². The **lighter** ball Q has the larger $I$. Q needs more torque, and the ratio of torques equals the ratio of $I$: $0.64/0.48 \approx 1.33$ (P needs 0.75 of Q's torque). Tripling the mass multiplies its term by 3, but halving the distance divides it by 4, so distance wins.

> [!question] 3. Discrimination: rank by mass distribution  
> Four bodies share $M = 2.0$ kg and $R = 0.30$ m, each spun about an axis through its centre. Supplied coefficients: hoop 1, thin hollow sphere 2/3, solid disc 1/2, solid sphere 2/5. Rank them from largest to smallest $I$ and give one sentence of reasoning for the hollow sphere. Then find the torque the solid sphere needs for $\alpha = 10$ rad/s².

> [!check]- Answer & Why  
> Order: hoop (0.18) > hollow sphere (0.12) > disc (0.090) > solid sphere (0.072), all in kg·m². Hollow sphere: all of its mass is at distance $R$ from the *centre*, but only a belt around its equator is that far from the *axis*. The rest sits closer to the axis, so it falls below the hoop but above the filled shapes. Solid sphere torque: $\tau = 0.072 \times 10 = 0.72$ N·m. This works because the coefficient only ranks bodies sharing the same axis type and the same $M$ and $R$.

> [!question] 4. Novel transfer: one hoop, two axes  
> A thin hoop (bicycle rim, ignore spokes) has $M = 2.0$ kg and $R = 0.35$ m. (a) What torque is needed for $\alpha = 5.0$ rad/s² about its axle (axis through its centre, perpendicular to the hoop)? (b) The same hoop is flipped like a spinning coin about a **diameter**. Supplied: $I = \tfrac12 MR^2$ about a diameter. What torque is needed for the same $\alpha$? Explain in words why (b) is smaller.

> [!check]- Answer & Why  
> (a) $I = MR^2 = 2.0 \times 0.1225 = 0.245$ kg·m², so $\tau = 0.245 \times 5.0 \approx 1.2$ N·m.  
> (b) $I = \tfrac12 \times 0.245 = 0.1225$ kg·m², so $\tau \approx 0.61$ N·m.
>
> About the axle, every piece is a full $R$ from the axis. About a diameter, a piece's perpendicular distance from the axis line is $R$ times a number between 0 and 1. Pieces near the axis line contribute little, so the sum is smaller. Same hoop, different axis, different $I$.

> [!question] 5. Spiral link: second law and lever arm  
> A 2.0 kg ball is on a light stick at $r = 0.50$ m. A 4.0 N force pulls on the ball at 30° to the stick's own line (not perpendicular). (a) What is the lever arm and the torque? (b) Use $\tau = m r^2\alpha$ to find $\alpha$. (c) Confirm by applying $F = m a_t$ to the tangential part of the force.

> [!check]- Answer & Why  
> (a) Lever arm $= r\sin30° = 0.25$ m, so $\tau = 4.0 \times 0.25 = 1.0$ N·m.  
> (b) $m r^2 = 2.0 \times 0.25 = 0.50$ kg·m², so $\alpha = 1.0/0.50 = 2.0$ rad/s².  
> (c) The tangential component is $4.0\sin30° = 2.0$ N, so $a_t = 2.0/2.0 = 1.0$ m/s² and $\alpha = a_t/r = 2.0$ rad/s² ✓.
>
> The lever-arm picture and the second-law picture agree because the perpendicular component of the force is exactly the part that speeds the ball along its path. The component along the stick only stretches or compresses it and gives no torque.

---

### Retention Anchors

**Lean primitives**

- One ball: $\tau = m r^2\alpha$, from $F = m a_t$, $a_t = r\alpha$ and $\tau = F r$.
- Rigid body: all pieces share one $\alpha$, so the pieces collectively need $\left(\sum m_i r_i^2\right)\alpha$.
- Moment of inertia: $I = \sum m_i r_i^2$ **about a stated axis**, in kg·m².
- Shapes: $I = kMR^2$ with supplied $k$ (hoop 1, hollow sphere 2/3, disc 1/2, solid sphere 2/5). If everything lies within $R$ of the axis, $k \le 1$.

**Causal edges**

- Mass farther from the axis → bigger $r^2$ weight → larger $I$ → more torque for the same $\alpha$.
- Doubling $r$ quadruples that piece's contribution (force doubles, and acts at twice the lever arm).
- Changing the axis changes every $r_i$, hence $I$.
- Mass on the axis ($r = 0$) contributes zero.

**Refuted misconceptions**

- ✗ "$I$ depends only on mass." ✓ It depends on mass **and where it sits**, via $m r^2$.
- ✗ "A body has one $I$." ✓ It has one $I$ **per axis** (rod: $\tfrac{1}{12}ML^2$ about its centre, $\tfrac13ML^2$ about its end).

**Next:** ch06.it05 uses $I$ to build the working law of rotational dynamics and applies it to pulleys that have mass.

## Rotational Dynamics and Massive Pulleys

## Rotational Dynamics and Massive Pulleys

### Advance Organizer

**Goal.** By the end you can set up and solve any problem where a rope runs over a wheel that has real mass and the wheel speeds up as the hanging masses move. You will find the acceleration and the rope pulls (tensions) on both sides.

**Where this applies.** Pulleys, winches, fishing reels and elevator drums all have a rope driving a wheel that turns around a fixed axle. In earlier units the wheel was treated as weightless, a mere direction-changer.

**Quick refreshers (things you already own):**

- *Tension and connected bodies (ch03.it03).* A rope pulls along itself, and masses joined by a taut rope share one acceleration, so each mass gets its own force diagram.
- *Moment of inertia (ch06.it04).* $I=\sum m r^2$ measures how hard a body is to spin up about a stated axis. Mass far from the axis counts more.
- *Torque and angular acceleration (ch06.it01–03).* Torque is force times perpendicular lever arm. Angular acceleration $\alpha$ is how quickly the spin rate changes, in rad/s². Points on a rim obey $a_t=r\alpha$.

**New terms, pre-trained.**

- A **fixed axis** is a line through the wheel that does not move, like an axle held in bearings.
- A **rigid body** keeps its shape, so every piece of it has the same $\alpha$.
- A **massive pulley** is one whose $I$ is not negligible.

**Three new ideas.** (1) $\Sigma\tau=I\alpha$ for a body on a fixed axis. (2) The two rope pulls on a massive pulley are *unequal*. (3) A link equation, $a=R\alpha$, ties the straight-line motion of the masses to the spin of the wheel.

**A concrete picture first.** Wrap a rope around a bicycle wheel and another around a heavy iron flywheel of the same size, and pull each with the same force. The bicycle wheel spins up quickly and the flywheel barely stirs. The same pull produces the same torque, but the flywheel's $I$ is larger, so its $\alpha$ is smaller. Now hang a mass on each rope. The falling mass must "drag" the wheel up to speed, so it cannot fall as freely.

---

> [!question] Entry Prediction  
> A 2.0 kg mass and a 1.0 kg mass hang on opposite sides of a pulley. If the pulley is weightless, the heavier mass accelerates downward at $9.8/3\approx 3.27$ m/s². Now swap in a heavy pulley, a solid wheel that has to be spun up.
>
> (a) Is the acceleration of the masses larger than, smaller than, or the same as 3.27 m/s²?  
> (b) Is the rope's pull on the 2.0 kg side the same as, larger than, or smaller than its pull on the 1.0 kg side?
>
> *Hint for (b):* what must be true of the net torque on a wheel for it to go from rest to spinning?
>
> > [!check]- Answer & Why  
> > (a) **Smaller.** Some of the "falling effort" goes into spinning up the wheel, so the masses speed up more slowly. The wheel acts like extra inertia in the system.
> >
> > (b) **Larger on the 2.0 kg side.** The wheel starts at rest and ends up spinning, so it has an angular acceleration, which requires a nonzero net torque. Each rope segment pulls the rim at the same distance $R$ from the axis, so the torques differ only if the pulls differ. If the tensions were equal, their torques would cancel and the wheel could never speed up. The belief "tension is the same on both sides of a pulley" holds only when the pulley's $I$ is negligible.

---

### Conceptual Why + Worked Example

#### Why $\Sigma\tau=I\alpha$ works

Mentally slice the wheel into tiny pieces of mass $m_i$ at distances $r_i$ from the axis. In an earlier unit you showed that for *one* point mass, $\tau=mr^2\alpha$. The pieces of a rigid wheel are locked together, so they all share the same $\alpha$. The pushes the pieces exert on each other come in equal-and-opposite pairs (third law) and cancel in the total, so only outside torques remain. Adding the torque equations of all pieces gives:

$$
\Sigma\tau_{\text{external}}=\Big(\sum m_i r_i^2\Big)\alpha = I\,\alpha
$$

This is the rotational partner of $\Sigma F=ma$. Torque plays the role of force, $I$ of mass, and $\alpha$ of acceleration.

#### Why the two tensions differ

The rope touches the rim on the left and on the right. Each segment pulls *along itself*, tangent to the rim, so each lever arm is exactly $R$. The two pulls tend to turn the wheel in opposite senses, so the net torque is

$$
\Sigma\tau=(T_1-T_2)\,R
$$

with the sign set by which way the wheel actually turns. The axle's force and the wheel's own weight both act *at the axis*, where the lever arm is zero, so they add no torque.

#### Why $a=R\alpha$ links the two worlds

If the rope does not slide on the rim, a point of rope touching the rim moves along with the rim. The rope's acceleration $a$ is therefore the rim's tangential acceleration, and you already know $a_t=r\alpha$ from the rim relations. At the rim, $r=R$, so

$$
a=R\alpha
$$

This single equation makes both hanging masses (which share $a$ through the ideal rope) and the wheel one connected system.

(svg_diagram)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 330" width="100%" role="img" aria-label="Massive pulley with unequal tensions">  
<title>(svg_diagram) Massive pulley: heavier side moves down, T1 greater than T2, wheel turns clockwise</title>  
<g fill="none" stroke="currentColor" stroke-width="2">  
<circle cx="260" cy="80" r="45" />  
<line x1="215" y1="80" x2="215" y2="200" />  
<line x1="305" y1="80" x2="305" y2="200" />  
<rect x="190" y="200" width="50" height="40" />  
<rect x="275" y="200" width="60" height="50" />  
<path d="M238 60 A30 30 0 0 1 282 60" marker-end="url(#ah)" />  
<line x1="203" y1="200" x2="203" y2="165" marker-end="url(#ah)" />  
<line x1="215" y1="240" x2="215" y2="269" marker-end="url(#ah)" />  
<line x1="317" y1="200" x2="317" y2="153" marker-end="url(#ah)" />  
<line x1="305" y1="250" x2="305" y2="309" marker-end="url(#ah)" />  
</g>  
<g fill="currentColor" font-family="sans-serif" font-size="14">  
<circle cx="260" cy="80" r="3" />  
<text x="268" y="98">I, R</text>  
<text x="252" y="40">α (clockwise = +)</text>  
<text x="172" y="180">T₂</text>  
<text x="326" y="170">T₁ &gt; T₂</text>  
<text x="222" y="275">m₂g</text>  
<text x="312" y="295">m₁g</text>  
<text x="200" y="224">m₂</text>  
<text x="297" y="230">m₁</text>  
</g>  
</svg>

*Arrow lengths are drawn to scale for the numbers below. The heavy side's tension is smaller than its weight, so that mass speeds up downward, and the light side's tension is larger than its weight, so that mass speeds up upward.*

#### The procedure as a map

```mermaid
graph TD
  A["Mass 1 (heavy, moves down): m1 g - T1 = m1 a"] --> E["Unknowns: a, T1, T2, alpha"]
  B["Mass 2 (light, moves up): T2 - m2 g = m2 a"] --> E
  C["Pulley: (T1 - T2) R = I alpha"] --> E
  D["Link: a = R alpha"] --> E
  E --> F["4 equations, 4 unknowns: substitute to eliminate"]
```

Counting unknowns against equations is your completeness check. Here there are four of each.

---

#### Worked Example

**Problem.** A 2.0 kg mass ($m_1$) and a 1.0 kg mass ($m_2$) hang from a rope over a pulley of radius $R=0.10$ m and moment of inertia $I=0.020$ kg·m². The rope does not slip and the axle is frictionless. Released from rest, find $a$, $T_1$ and $T_2$. Use $g=9.8$ m/s².

**Step 1: Direction convention.** The heavier mass will go down, so call "$m_1$ down", "$m_2$ up" and "clockwise" all positive. *Why:* if every sign matches the actual motion, a single positive $a$ and a single positive $\alpha$ describe the whole machine, which is the same one-convention rule from earlier kinematics.

**Step 2: Force equation for each mass, with its own tension.**

$$
m_1g-T_1=m_1a \qquad\qquad T_2-m_2g=m_2a
$$

*Why separate tensions:* the rope is one rope, but the wheel is in the way, so it is not "one tension" any more. Each segment gets its own symbol.

**Step 3: Torque equation for the pulley.** The right rope pulls the rim in the clockwise (+) sense and the left rope in the counterclockwise (−) sense:

$$
(T_1-T_2)R=I\alpha
$$

**Step 4: Link.** $\alpha=a/R$, so the torque equation becomes $(T_1-T_2)R=I\,a/R$, i.e.

$$
T_1-T_2=\frac{I}{R^2}\,a
$$

*Dimension check:* $I/R^2$ has units kg·m²/m² = kg, so $(I/R^2)a$ is kg·m/s², a force. ✓

**Step 5: Eliminate the tensions by substitution.** From Step 2, $T_1=m_1g-m_1a$ and $T_2=m_2g+m_2a$. Subtract:

$$
T_1-T_2=(m_1-m_2)g-(m_1+m_2)a
$$

Set this equal to $(I/R^2)a$:

$$
(m_1-m_2)\,g=\Big(m_1+m_2+\frac{I}{R^2}\Big)\,a
$$

*Why this reads well:* the left side is the net "pulling weight". The right side is total inertia times $a$, where the wheel contributes an *effective mass* of $I/R^2$.

**Step 6: Numbers.** $I/R^2=0.020/0.010=2.0$ kg, so

$$
a=\frac{(1.0)(9.8)}{2.0+1.0+2.0}=1.96\ \text{m/s}^2
$$

A weightless pulley would give 3.27 m/s², so the wheel really does slow the motion, as you predicted.

**Step 7: Back-substitute for the tensions.**

$$
T_1=2.0(9.8-1.96)=15.68\ \text{N}\qquad T_2=1.0(9.8+1.96)=11.76\ \text{N}
$$

**Step 8: Independent check.** $\alpha=a/R=19.6$ rad/s². Then $I\alpha=0.020\times19.6=0.392$ N·m and $(T_1-T_2)R=3.92\times0.10=0.392$ N·m. ✓ Also $T_1\lt m_1g=19.6$ N and $T_2\gt m_2g=9.8$ N, matching the motion directions.

---

### Faded Example

Now you fill in the key steps. The first part is done for you.

**Problem.** A 3.0 kg block sits on a frictionless table. A rope runs from it over a pulley at the table's edge to a 2.0 kg mass hanging freely. The pulley has $R=0.20$ m and $I=0.12$ kg·m². The rope does not slip. Find $a$ and both tensions.

*Given (done):* call the block's motion toward the pulley, the hanging mass moving down, and clockwise rotation all positive. Table-side tension is $T_a$ and hanging-side tension is $T_b$.

- Block, horizontal: $T_a=Ma$ with $M=3.0$ kg. *(The normal force and weight cancel vertically, so they do not matter.)*
- Hanging mass: $mg-T_b=ma$ with $m=2.0$ kg.

> [!question] Your steps
>
> 1. Write the pulley's torque equation in terms of $T_a$, $T_b$, $R$, $I$ and $\alpha$. (Which tension turns the wheel in the positive sense?)
> 2. Use $a=R\alpha$ to remove $\alpha$.
> 3. Combine all three equations to get $a$ as a single formula, then compute it.
> 4. Find $T_a$ and $T_b$.
> 5. Check with the torque equation.
>
> > [!check]- Answer & Why
> >
> > 1. The hanging side pulls the rim in the positive sense and the table side pulls oppositely: $(T_b-T_a)R=I\alpha$.
> > 2. With $\alpha=a/R$: $T_b-T_a=\dfrac{I}{R^2}a$, and $I/R^2=0.12/0.04=3.0$ kg.
> > 3. Substitute $T_a=Ma$ and $T_b=mg-ma$: $mg-ma-Ma=\dfrac{I}{R^2}a$, so $mg=\Big(M+m+\dfrac{I}{R^2}\Big)a$. Then $a=\dfrac{(2.0)(9.8)}{3.0+2.0+3.0}=\dfrac{19.6}{8.0}=2.45$ m/s².
> > 4. $T_a=Ma=3.0\times2.45=7.35$ N. $T_b=m(g-a)=2.0\times7.35=14.7$ N.
> > 5. $\alpha=2.45/0.20=12.25$ rad/s². $I\alpha=0.12\times12.25=1.47$ N·m, and $(T_b-T_a)R=7.35\times0.20=1.47$ N·m. ✓
> >
> > **Why it works:** the structure is identical to the worked example. Every body that moves in a line gets a force equation, the wheel gets a torque equation, and $a=R\alpha$ stitches them together. The table block just replaces the lifted mass. Here $T_b\gt T_a$ again, because the hanging side drives the wheel. The effective inertia in the denominator is the sum of all three: block, hanging mass, and the wheel's $I/R^2$.

---

### Boundary Conditions & Failure Modes

This procedure is only as good as its assumptions. Check each one before you trust an answer.

| Assumption | Why it is needed | What breaks if false |
| --- | --- | --- |
| **Fixed axis** | $\Sigma\tau=I\alpha$ as used here needs the axis to stay put, so the axle force and weight have zero lever arm. | If the wheel itself can fall or roll away, those forces matter and this single equation is not enough. |
| **Rigid body** | One $\alpha$ for the whole wheel. | A flexible or stretching wheel has different $\alpha$ in different parts. |
| **Rope does not slip** | Rope acceleration equals rim acceleration, so $a=R\alpha$. | If the rope slides, $a\neq R\alpha$ and friction between rope and rim becomes a new unknown. |
| **Ideal rope** (light, no stretch) | Both masses share one $a$, and each segment has one tension along its length. | A heavy or stretchy rope needs extra modelling. |
| **Frictionless axle** | Only rope torques act. | Axle friction adds a third torque, $(T_1-T_2)R-\tau_{\text{fric}}=I\alpha$. |
| **Rope stays taut** | Tension cannot be negative. | If a computed tension comes out negative, the rope has gone slack and the model has failed. |

**Common failure modes**

- Using $T_1=T_2$ "because it is the same rope". This forces $\alpha=0$.
- Using the wrong $I$. It must be about *this* axis and given for *this* wheel. Never substitute $mR^2$ unless the problem says all the mass is on the rim.
- Mixing sign conventions, for example calling a mass moving up positive while the wheel's clockwise motion is also positive.
- Forgetting the weight terms when converting the equations to $a$.

**Limit check.** If $I\to0$, the effective mass $I/R^2\to0$ and $T_1-T_2\to0$, recovering the weightless-pulley result from earlier units. If $I$ is very large, $a\to0$ and the wheel barely turns.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> A 5.0 kg mass ($m_1$) and a 3.0 kg mass ($m_2$) hang from a rope over a pulley of radius $R=0.25$ m with $I=0.50$ kg·m². The rope does not slip and the axle is frictionless. Released from rest, find the acceleration of the masses and the tension on each side. Use $g=9.8$ m/s². Then verify your answer using the torque equation.
>
> > [!check]- Answer & Why  
> > **Setup.** The heavier mass goes down, so use the convention "heavy down, light up, clockwise positive". $m_1g-T_1=m_1a$, $T_2-m_2g=m_2a$, $(T_1-T_2)R=I\alpha$, and $\alpha=a/R$.
> >
> > **Effective mass of the wheel:** $I/R^2=0.50/0.0625=8.0$ kg.
> >
> > **Solve:** $(m_1-m_2)g=(m_1+m_2+I/R^2)\,a$, so $a=\dfrac{2.0\times9.8}{5.0+3.0+8.0}=\dfrac{19.6}{16}=1.225\approx1.2$ m/s².
> >
> > **Tensions:** $T_1=5.0(9.8-1.225)=42.875\approx42.9$ N and $T_2=3.0(9.8+1.225)=33.075\approx33.1$ N.
> >
> > **Check:** $\alpha=1.225/0.25=4.9$ rad/s², so $I\alpha=0.50\times4.9=2.45$ N·m. And $(T_1-T_2)R=9.8\times0.25=2.45$ N·m. ✓ Also $T_1\lt m_1g=49$ N and $T_2\gt m_2g=29.4$ N, as the motion requires.
> >
> > **Why:** the wheel adds the equivalent of an 8.0 kg mass to the moving inertia. A weightless pulley would give $a=19.6/8.0=2.45$ m/s², twice as large.

> [!question] Novel Case (Transfer)  
> A rope is wound around a wheel of radius $R=0.50$ m and $I=1.0$ kg·m², mounted on a fixed horizontal axle. A 2.0 kg mass hangs from the free end of the rope and is released from rest. There is only *one* rope segment between the wheel and the mass. Find $a$ and the tension $T$.
>
> > [!check]- Answer & Why  
> > **Equations.** Mass: $mg-T=ma$. Wheel: $TR=I\alpha$ (a single tension, one sense of torque). Link: $\alpha=a/R$.
> >
> > **Solve.** $T=\dfrac{I}{R^2}a$, with $I/R^2=1.0/0.25=4.0$ kg. Then $mg=(m+I/R^2)\,a$, so $a=\dfrac{19.6}{2.0+4.0}\approx3.27$ m/s².
> >
> > **Tension:** $T=m(g-a)=2.0\times6.53\approx13.1$ N, which is less than the weight 19.6 N, as expected for a mass that accelerates downward.
> >
> > **Check:** $\alpha=a/R=6.53$ rad/s², so $I\alpha=6.53$ N·m, and $TR=13.07\times0.50\approx6.53$ N·m ✓.
> >
> > **Why it is the same procedure:** the "other side" of the rope simply does not exist, so there is only one tension and one torque. The method (force equation, torque equation, link) does not change. This also shows that a hanging mass never "just hangs" when it is attached to a wheel: its tension is less than $mg$ whenever it is speeding up the wheel.

---

### Retention Anchors

**Decision triggers (when to reach for this)**

- A rope or cable runs over or around a wheel that has real mass, and the wheel's $I$ is given or can be found: use a torque equation for the wheel.
- The problem says "the pulley has mass", "moment of inertia", or "solid disc" rather than "ideal pulley": expect $T_1\neq T_2$.
- Count unknowns before solving. A two-mass machine needs $a$, $\alpha$, $T_1$, $T_2$ and four equations, one fewer if there is a single rope segment.

**Invariants (always true in this model)**

- Each rope segment pulls tangentially, with lever arm $R$.
- Rope acceleration equals rim acceleration: $a=R\alpha$.
- The wheel's effective extra inertia in a straight-line equation is $I/R^2$ (units: kg).
- Tension on the side the wheel is being driven *from* exceeds tension on the side being driven *toward*.

**Error traps**

| Trap | Fix |
| --- | --- |
| "Same rope means same tension." | A massless pulley allows equal tensions. A massive one needs a net torque, so they must differ. |
| Setting $\Sigma\tau=0$ for a pulley that is speeding up. | $\Sigma\tau=0$ only if $\alpha=0$. Use $\Sigma\tau=I\alpha$. |
| Writing $T=mg$ for a hanging mass that accelerates. | Use the full equation $mg-T=ma$. |
| Mixed sign conventions between masses and wheel. | Pick positive directions that match the actual motion, once, at the start. |
| Forgetting the link $a=R\alpha$ and leaving $\alpha$ unsolved. | Always write the link as the last equation before eliminating. |
| Using $I=mR^2$ by default. | Use the $I$ given for the actual wheel and axis. |

## Chapter 6 Synthesis: Rotation: Torque and Moment of Inertia

The chapter comes down to one chain: **a force acting at a distance from an axis makes a torque, moment of inertia resists it, and the result is angular acceleration.**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    AX["Choose an axis and a positive turning direction"]
    F["Forces, each drawn where it acts"]
    LEV["Lever arm d: perpendicular distance from axis to line of action"]
    TAU["Torque: τ = F d = r F sin θ"]
    NET["Net torque Στ"]
    MASS["Mass and its distance from the axis"]
    I["Moment of inertia: I = Σ m r²"]
    LAW["Rotational law: Στ = I α"]
    EQ["Static equilibrium: ΣFx = 0, ΣFy = 0, Στ = 0"]
    ALPHA["Angular acceleration α"]
    KIN["If α is constant: ω = ω₀ + α t and Δθ = ½(ω₀ + ω) t"]
    RIM["Rigid body, radians: s = r θ, v = r ω, a_t = r α"]
    IN["Inward acceleration: a_c = r ω²"]
    ROPE["Rope on a wheel: a = R α, plus ΣF = m a for each hanging mass"]

    AX --> LEV
    F --> LEV
    LEV --> TAU
    TAU --> NET
    AX --> I
    MASS --> I
    NET --> LAW
    I --> LAW
    LAW -->|"at rest, so α = 0"| EQ
    F --> EQ
    LAW -->|"turning rate changes"| ALPHA
    ALPHA --> KIN
    ALPHA --> RIM
    KIN -->|"gives ω"| IN
    RIM --> ROPE
    ROPE -->|"tensions feed back as torques"| TAU
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when... | Use B when... | Failure mode |
| --- | --- | --- | --- |
| **A:** $\sum F = 0$ **B:** $\sum \tau = 0$ | Asking whether the object's centre of mass accelerates | Asking whether its turning rate changes | "Forces cancel, so it can't spin." Two opposite forces on a steering wheel still turn it. |
| **A:** distance $r$ **B:** lever arm $d$ | Using $rF\sin\theta$, with the angle included | Using $Fd$, with $d$ perpendicular to the force's line | Using the length of a rod or ladder as $d$ when the force is not perpendicular to it |
| **A:** $\sum\tau = 0$ **B:** $\sum\tau = I\alpha$ | $\alpha = 0$ (at rest or turning steadily) | The turning rate is changing | Balancing torques on a pulley that is speeding up |
| **A:** mass $m$ **B:** moment of inertia $I$ | Linear motion: $\sum F = ma$ | Rotation about a stated axis: $\sum\tau = I\alpha$ | Thinking equal masses must have equal $I$ |
| **A:** $a_t = r\alpha$ **B:** $a_c = r\omega^2$ | Finding how fast the *speed* changes | Finding how fast the *direction* changes | Saying a point has no acceleration because $\alpha = 0$ |
| **A:** torque (N·m) **B:** work (J) | Turning effect, using the perpendicular part of $\vec F$ | Energy transfer over a displacement, using the parallel part | Quoting torque in joules |
| **A:** $T = mg$ **B:** $mg - T = ma$ | The hanging mass has $a = 0$ | The hanging mass is accelerating | Using the weight as the tension in a moving system |
| **A:** ideal pulley **B:** massive pulley | Pulley mass is negligible and its axle frictionless, so $T_1 = T_2$ | Pulley has $I$, so $(T_1 - T_2)R = I\alpha$ | "Same rope, same tension" |

### Interleaved Practice Set

Before calculating, decide for each problem: **is anything changing its turning rate, and about which axis?** Use $g = 10\ \text{m/s}^2$.

> [!question] Problem 1: The shop sign arm  
> A uniform rod (mass $6.0\ \text{kg}$, length $2.0\ \text{m}$) is hinged to a wall and held horizontal by a cable attached to its free end. The cable makes $30^\circ$ with the rod.  
> (a) Find the cable tension.  
> (b) The cable snaps. Find the angular acceleration and the tip's acceleration at that instant. Use $I_{\text{end}} = \tfrac13 ML^2$.  
> (c) Can you use $\omega = \omega_0 + \alpha t$ for the rest of the swing?

> [!check]- Answer & Why  
> **(a)** The rod is at rest, so take torques about the hinge. This removes the unknown hinge force.
>
> $$
> T(2.0)\sin 30^\circ = (60)(1.0) \Rightarrow T = 60\ \text{N}
> $$
>
> **(b)** Now only the weight has a torque about the hinge: $\tau = 60\ \text{N·m}$. With $I = \tfrac13(6.0)(2.0)^2 = 8.0\ \text{kg·m}^2$:
>
> $$
> \alpha = \frac{60}{8.0} = 7.5\ \text{rad/s}^2, \qquad a_t = L\alpha = 15\ \text{m/s}^2
> $$
>
> The inward part is zero at this instant because $\omega = 0$. The tip accelerates faster than a freely falling object, because the rest of the rigid rod pulls it along.
>
> **(c)** No. As the rod swings down, the weight's lever arm shrinks, so $\tau$ and $\alpha$ change.

> [!question] Problem 2: The adjustable spinner  
> Two $1.0\ \text{kg}$ balls sit on a light rod, each $0.20\ \text{m}$ from a central axle. A motor supplies a constant torque of $0.40\ \text{N·m}$.  
> (a) Find $\alpha$.  
> (b) Both balls are moved out to $0.40\ \text{m}$. Find the new $\alpha$.  
> (c) At the same $\omega$ as before, how do each ball's speed and inward acceleration compare?  
> (d) A student suggests pushing very hard straight toward the axle to help it spin up. Does this work?

> [!check]- Answer & Why  
> **(a)** $I = 2(1.0)(0.20)^2 = 0.080\ \text{kg·m}^2$, so $\alpha = 0.40/0.080 = 5.0\ \text{rad/s}^2$.
>
> **(b)** $I = 0.32\ \text{kg·m}^2$, so $\alpha = 1.25\ \text{rad/s}^2$. Doubling $r$ makes $I$ four times larger, so $\alpha$ is one quarter as large.
>
> **(c)** Both double, since $v = r\omega$ and $a_c = r\omega^2$ are each proportional to $r$ at fixed $\omega$.
>
> **(d)** No. A force whose line passes through the axis has zero lever arm and therefore zero torque.

> [!question] Problem 3: The well bucket  
> A $2.0\ \text{kg}$ bucket hangs from a rope wound on a solid disc pulley (mass $4.0\ \text{kg}$, radius $0.10\ \text{m}$, $I = \tfrac12 MR^2$). It is released from rest and falls $2.5\ \text{m}$. Find the acceleration, the tension, the fall time, and the number of turns the pulley makes.

> [!check]- Answer & Why  
> Write one equation for the bucket, one for the wheel, and the link between them:
>
> $$
> mg - T = ma, \qquad TR = I\alpha, \qquad a = R\alpha
> $$
>
> The wheel's effective inertia is $I/R^2 = M/2 = 2.0\ \text{kg}$. So:
>
> $$
> a = \frac{20}{2.0 + 2.0} = 5.0\ \text{m/s}^2, \qquad T = 2.0(10 - 5.0) = 10\ \text{N}
> $$
>
> The acceleration is constant, so $2.5 = \tfrac12(5.0)t^2$ gives $t = 1.0\ \text{s}$.
>
> The pulley turns $\theta = s/R = 25\ \text{rad}$, which is about $4.0$ turns.
>
> **Check:** $T$ is only half the bucket's weight. If you had set $T = mg$, the bucket could not accelerate.

> [!question] Problem 4: The grinding wheel  
> A solid disc (mass $4.0\ \text{kg}$, radius $0.50\ \text{m}$) starts from rest. A constant $3.0\ \text{N}$ force acts tangentially at its rim. After $2.0\ \text{s}$, find $\omega$, the angle turned, and the size of the total acceleration of a point on the rim.

> [!check]- Answer & Why  
> $I = \tfrac12(4.0)(0.50)^2 = 0.50\ \text{kg·m}^2$ and $\tau = (3.0)(0.50) = 1.5\ \text{N·m}$, so $\alpha = 3.0\ \text{rad/s}^2$.
>
> Then $\omega = 6.0\ \text{rad/s}$ and $\Delta\theta = \tfrac12(0 + 6.0)(2.0) = 6.0\ \text{rad}$.
>
> The rim point has two perpendicular accelerations:
>
> - Tangential: $a_t = r\alpha = 1.5\ \text{m/s}^2$
> - Inward: $a_c = r\omega^2 = 18\ \text{m/s}^2$
>
> $$
> a = \sqrt{18^2 + 1.5^2} \approx 18\ \text{m/s}^2
> $$
>
> They combine by Pythagoras, not by simple addition. The inward part already dominates after only two seconds.

### Novel Transfer Challenge

> [!question] The two-radius drum  
> A drum has two grooves of radius $0.20\ \text{m}$ and $0.10\ \text{m}$ joined rigidly on one frictionless axle, with total $I = 0.040\ \text{kg·m}^2$. Mass A hangs from the large groove and mass B ($4.0\ \text{kg}$) from the small groove, on opposite sides, so they turn the drum in opposite directions.  
> (a) What mass A keeps the system at rest?  
> (b) A is replaced by a $3.0\ \text{kg}$ mass. Find $\alpha$, both accelerations and both tensions.  
> (c) Which tension is larger? Does this agree with your pulley intuition?

> [!check]- Answer & Why  
> **(a)** At rest, each tension equals the weight it holds. Balance torques, not forces:
>
> $$
> m_A g(0.20) = (4.0)g(0.10) \Rightarrow m_A = 2.0\ \text{kg}
> $$
>
> **(b)** A now moves down. The drum has one shared $\alpha$, but the ropes have different accelerations: $a_A = 0.20\,\alpha$ and $a_B = 0.10\,\alpha$.
>
> - A: $30 - T_A = 3.0(0.20\,\alpha)$
> - B: $T_B - 40 = 4.0(0.10\,\alpha)$
> - Drum: $0.20\,T_A - 0.10\,T_B = 0.040\,\alpha$
>
> Substituting the first two into the third gives $2.0 = 0.20\,\alpha$. So:
>
> - $\alpha = 10\ \text{rad/s}^2$
> - $a_A = 2.0\ \text{m/s}^2$ downward
> - $a_B = 1.0\ \text{m/s}^2$ upward
> - $T_A = 24\ \text{N}$ and $T_B = 44\ \text{N}$
>
> **(c)** $T_B$ is larger, even though A's side drives the motion. The rule "the driving side has the larger tension" holds only when **both ropes act at the same radius**. The general rule compares torques: $T_A(0.20) = 4.8\ \text{N·m}$ exceeds $T_B(0.10) = 4.4\ \text{N·m}$. The difference, $0.40\ \text{N·m}$, equals $I\alpha$.
>
> **Takeaway:** when a setup is unfamiliar, go back to the basics. Choose the axis, find each lever arm, write one equation per body, then link the motions through each radius.


# Rolling and Angular Momentum

## Spin Energy and Rolling

## Spin Energy and Rolling

### Advance Organizer

**Where you are.** Chapter 7 begins here. You can already track energy with bar charts, find where an object's mass balances, and describe how hard an object is to spin. This unit combines those skills.

**The problem this unit solves.** A ball rolling down a ramp is moving forward *and* turning. Both motions need energy. Your energy bar chart from before has one kinetic bar. A rolling object needs that bar split in two, and the split decides who wins a race.

**Four quick refreshers (one sentence each):**

- **Friction** (ch03.it02): static friction adjusts up to $\mu_s N$ to stop surfaces sliding, and kinetic friction $\mu_k N$ opposes sliding that is already happening.
- **Energy bar charts** (ch04.it04): total energy before equals total energy after, $K_i + U_i = K_f + U_f$, when nothing leaks out.
- **Centre of mass** (ch05.it05): the mass-weighted average position of an object, which moves as if all the mass sat there.
- **Moment of inertia** (ch06.it04): $I = \sum m r^2$ measures how hard an object is to spin, and mass far from the axis counts more.

**New terms, pre-trained.** *Rolling without slipping* ("no-slip") means the spot of the wheel touching the ground never skids along it. *Spin energy* is the kinetic energy an object has because it turns, apart from any motion of its centre.

> [!question] Entry Prediction  
> A thin hoop (a bicycle rim) and a solid disc (a coin-shaped slab) are released from rest at the top of the same ramp, side by side. The hoop is heavier and bigger than the disc. Both roll without slipping.
>
> Before any algebra, commit to one answer: (a) the hoop wins, (b) the disc wins, or (c) they tie. Then say in one sentence what you think decides it.

> [!check]- Answer & Why  
> **(b) The disc wins, whatever the masses and radii are.** Both objects convert the same amount of height energy per unit of mass, but the hoop has all its mass at the rim. Rim mass moves fastest when spinning, so the hoop stores more of its energy as spin and has less left for forward motion. Mass and radius cancel out of the race (you will see this in the worked example). Only the *shape* of the mass distribution matters.

---

### Concrete-to-Abstract Model

#### Step 1: Why a rolling wheel has $v = R\omega$

Picture a roll of tape on a table. As it turns through an angle $\theta$ (in radians), the tape unwinds a length equal to the arc, $R\theta$. The roll's centre moves forward by exactly that much:

$$
\Delta x_{\text{centre}} = R\,\Delta\theta \quad\Longrightarrow\quad v = R\omega
$$

Dividing both sides by $\Delta t$ gives the **no-slip constraint**. Forward speed and spin rate are locked together, so a rolling object has one unknown speed, not two.

#### Step 2: See it in velocity arrows

Each point on a rolling wheel has two velocities that add tip-to-tail. The whole wheel moves forward at $v$. The wheel also spins, and the spin velocity of a rim point has size $R\omega = v$, pointing along the rim.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 440 270" role="img" aria-label="Velocities of three points on a wheel rolling right without slipping">  
<title>Velocities of three points on a wheel rolling right without slipping (svg_diagram)</title>  
<line x1="20" y1="215" x2="420" y2="215" stroke="currentColor" stroke-width="2" />  
<circle cx="160" cy="145" r="70" fill="none" stroke="currentColor" stroke-width="2" />  
<path d="M130,125 A32,32 0 0 1 190,125" fill="none" stroke="currentColor" stroke-width="1.5" marker-end="url(#ah)" />  
<text x="153" y="100" font-size="14" fill="currentColor">ω</text>  
<circle cx="160" cy="145" r="3" fill="currentColor" />  
<line x1="160" y1="145" x2="235" y2="145" stroke="currentColor" stroke-width="2" marker-end="url(#ah)" />  
<text x="242" y="150" font-size="14" fill="currentColor">v (centre)</text>  
<circle cx="160" cy="75" r="3" fill="currentColor" />  
<line x1="160" y1="75" x2="310" y2="75" stroke="currentColor" stroke-width="2" marker-end="url(#ah)" />  
<text x="318" y="80" font-size="14" fill="currentColor">2v (top)</text>  
<circle cx="160" cy="215" r="5" fill="currentColor" />  
<text x="172" y="240" font-size="14" fill="currentColor">contact point: velocity 0</text>  
</svg>

- **Top:** forward $v$ plus forward spin $v$ gives $2v$.
- **Centre:** only the forward $v$ (the spin velocity of the centre is zero, since it sits on the axis).
- **Contact point:** forward $v$ plus *backward* spin $v$ gives **zero**. For that instant, the patch touching the ground is at rest relative to the ground.

Keep that last fact in mind. It settles the friction question later in this unit.

---

#### Step 3: The energy of spinning

Start with a hoop of mass $M$ and radius $R$ spinning on a fixed axle. Every bit of the hoop sits at the rim, so every bit moves at speed $R\omega$ (the rim relation you already know):

$$
K = \tfrac12 M (R\omega)^2 = \tfrac12 (MR^2)\,\omega^2 = \tfrac12 I\omega^2
$$

For any shape, slice it into small pieces of mass $m_i$ at distance $r_i$ from the axis. Each piece moves at $r_i\omega$, so

$$
K_{\text{spin}} = \sum \tfrac12 m_i (r_i\omega)^2 = \tfrac12 \Big(\sum m_i r_i^2\Big)\omega^2 = \tfrac12 I\omega^2
$$

This is **rotational kinetic energy**. It has the same form as $\tfrac12 mv^2$, with $I$ standing in for mass and $\omega$ for speed.

#### Step 4: Rolling energy is two accounts

A rolling object's pieces move with the centre *and* turn about it. Write each piece's velocity as (centre velocity) + (spin velocity relative to the centre) and square it. The cross term is proportional to $\sum m_i \vec u_i$, where $\vec u_i$ is each piece's velocity relative to the centre. That sum is zero because the centre of mass is, by definition, the mass-weighted average position. What remains is clean:

$$
K_{\text{total}} = \underbrace{\tfrac12 M v_{\text{cm}}^2}_{\text{translation}} + \underbrace{\tfrac12 I\omega^2}_{\text{spin}}
$$

With $I = cMR^2$ and $\omega = v/R$, the spin term becomes $\tfrac12 cMv^2$, and the radius vanishes:

$$
K_{\text{total}} = \tfrac12 M v^2\,(1 + c)
$$

The shape number $c$ comes from where the mass sits. Taking these from your moment-of-inertia unit:

| Shape (uniform, about its centre axis) | $c$ in $I = cMR^2$ | Where the mass sits |
| --- | --- | --- |
| Sliding block (no spin) | 0 | not spinning at all |
| Solid sphere | 2/5 | mass near the middle |
| Solid disc | 1/2 | mass spread evenly |
| Thin hoop | 1 | all mass at the rim |

```mermaid
flowchart TD
  A["Top of ramp: energy stored as Mgh"] -->|"no thermal leak while rolling"| B["Bottom: K_total = Mgh"]
  B --> C["Translation account: ½ M v²"]
  B --> D["Spin account: ½ I ω²"]
  E["No-slip: v = Rω"] -->|"ties spin rate to speed"| D
  F["Shape number c: I = cMR²"] -->|"sets the spin share c/(1+c)"| D
```

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: the hoop–disc–sphere race

**Problem.** A hoop, a solid disc, a solid sphere, and a frictionless sliding block start from rest at height $h = 0.50$ m on a ramp. The rolling objects do not slip. Find each one's speed at the bottom, and decide who wins.

**Step 1: Choose the system and snapshots.** The system is one object plus Earth. Snapshot i is at rest at the top, and snapshot f is at the bottom with speed $v$. *Why:* the ramp's normal force does no work, because it is perpendicular to the motion.

**Step 2: Account for friction.** The ball needs static friction to turn, but friction acts at the contact point, which is momentarily at rest (Step 2 above). A force at a point that does not move does zero work. *Why this matters:* no thermal bar appears on the chart.

**Step 3: Write the energy chart.** Bars are rounded to 12 blocks:

| Object | Start: $U = Mgh$ | End: translation $\tfrac12Mv^2$ | End: spin $\tfrac12I\omega^2$ |
| --- | --- | --- | --- |
| Block | ████████████ | ████████████ | none |
| Sphere | ████████████ | █████████ | ███ |
| Disc | ████████████ | ████████ | ████ |
| Hoop | ████████████ | ██████ | ██████ |

**Step 4: Write the equation and solve.**

$$
Mgh = \tfrac12Mv^2 + \tfrac12(cMR^2)\Big(\tfrac{v}{R}\Big)^2 = \tfrac12Mv^2(1+c)
\quad\Longrightarrow\quad v = \sqrt{\frac{2gh}{1+c}}
$$

*Why the cancellation matters:* $M$ and $R$ both vanished. Mass and radius cannot affect the race, but $c$ can.

**Step 5: Put in numbers.** Here $gh = 9.8 \times 0.50 = 4.9\ \text{m}^2/\text{s}^2$.

| Object | $c$ | $v = \sqrt{2(4.9)/(1+c)}$ | Spin share $c/(1+c)$ |
| --- | --- | --- | --- |
| Block | 0 | 3.13 m/s | 0 |
| Sphere | 0.4 | 2.65 m/s | 29% |
| Disc | 0.5 | 2.56 m/s | 33% |
| Hoop | 1 | 2.21 m/s | 50% |

**Step 6: Convert speed to finishing order.** Each object starts from rest and speeds up steadily, so $v^2 = 2ad$ over the same ramp length. A bigger final $v$ means a bigger $a$ and an earlier finish. The order is **block, sphere, disc, hoop**. The "predict before calculating" rule: *the more mass sits far from the axis, the bigger $c$, and the slower the object.*

**Step 7: Check the limits.** At $c = 0$ the formula gives $\sqrt{2gh}$, the plain sliding result. Units: $\sqrt{(\text{m/s}^2)(\text{m})}$ = m/s. ✓

---

#### Faded example 1

> [!question] Faded Step: Rolling Down a Longer Ramp  
> A solid sphere ($c = 2/5$) of radius 0.10 m rolls without slipping from rest down a ramp of height $h = 1.2$ m.
>
> 1. Write the energy equation with the unknown $v$ (Steps 1–4 are done for you: one system, no thermal term, $v = R\omega$).
> 2. Solve for $v$.
> 3. Find $\omega$.
> 4. What fraction of the energy at the bottom is spin?

> [!check]- Answer & Why
>
> 1. $Mgh = \tfrac12Mv^2(1 + \tfrac25)$, so $gh = 0.7\,v^2$.
> 2. $v = \sqrt{\dfrac{9.8 \times 1.2}{0.7}} = \sqrt{16.8} \approx 4.10$ m/s. Radius and mass never entered.
> 3. $\omega = v/R = 4.10 / 0.10 \approx 41$ rad/s. The no-slip constraint is what lets you recover $\omega$.
> 4. Spin share $= c/(1+c) = 0.4/1.4 = 2/7 \approx 29\%$, so about 71% is translation. The fraction does not depend on $h$ or $M$.

#### Misconception repair 1: "All shapes rolling down the same height arrive equally fast"

**Why it feels right.** In free fall, mass and shape do not matter, and Galileo's lesson is that everything lands together. It is tempting to carry that over to ramps.

**Why it fails.** Free fall has one place for energy to go (forward motion). A rolling object has two. The hoop's table row shows 50% of its energy locked in spin, while the sphere puts only 29% there. Same height, same total energy, but the hoop has less left for speed: 2.21 m/s against 2.65 m/s. You can try this at home with a can of soup and a can of ice cream rolling down a tilted board.

#### Misconception repair 2: "Friction in pure rolling drains energy"

**Why it feels right.** Friction is the thing that "drains" energy when you slide a box across the floor.

**Why it fails here.** Friction removes energy only by working *at a point that moves*. Kinetic friction does work against sliding and produces heat equal to $f_k \times$ sliding distance. In pure rolling the contact point has zero velocity, so no sliding distance is accumulated and no heat is made. Friction still *exists*, and it does something useful:

- it slows the centre's gain in translational energy by $f\,d$ (where $d$ is the distance the centre travels);
- it feeds the spin account by exactly the same $f\,d$.

You can check that the amounts match. Torque about the centre gives $fR = I\alpha = cMR^2(a/R)$, so $f = cMa$. Then $f\,d = cM\,(a d) = cM\cdot\tfrac{v^2}{2} = \tfrac12 I\omega^2$, which is the spin energy gained. Friction **moves** energy between accounts without destroying any.

#### Boundary: when the model stops working

| Situation | What changes |
| --- | --- |
| Steep ramp or slick surface | Needed friction exceeds $\mu_s N$, so the object **skids**: $v \ne R\omega$, kinetic friction produces heat, and the clean formula $\sqrt{2gh/(1+c)}$ no longer applies. |
| Moving or deforming surface | Contact point is not at rest relative to the ground, so friction can do work. |
| Check for staying in no-slip | Friction needed $f = Mg\sin\theta\,\dfrac{c}{1+c}$ must be $\le \mu_s Mg\cos\theta$, so we need $\mu_s \ge \tan\theta\,\dfrac{c}{1+c}$. For a hoop that is $\mu_s \ge \tfrac12\tan\theta$. |

The last row is the assume-stick-then-test procedure from friction, applied to rolling.

---

### Exit Check (Production & Transfer)

> [!question] Exit 1: Causal Explanation  
> Two hoops, one of mass 1 kg and radius 0.1 m, the other of mass 5 kg and radius 0.5 m, roll side by side down the same ramp. A friend says the heavy one must win because it "has more energy to spend." Explain in your own words why the race is a tie, and what you would change about the objects to make one of them win.

> [!check]- Answer & Why  
> Each object's total energy $Mgh$ and its energy needs, $\tfrac12Mv^2(1+c)$, both scale with $M$, so mass cancels. Radius cancels too: spin energy is $\tfrac12 cMR^2(v/R)^2 = \tfrac12 cMv^2$. Both hoops have $c = 1$, so both have $v = \sqrt{gh}$ and tie. The heavy one has more energy, but it also has more to move, and the two effects match. To make a winner, change the **shape** so $c$ differs, for example swap one hoop for a solid disc ($c = 0.5$). A smaller $c$ means a smaller spin share and a faster object.

> [!question] Exit 2: Novel Application (Rolling *Up*)  
> A solid sphere ($c = 2/5$) rolls without slipping along a flat floor at 2.0 m/s and then up a ramp, still without slipping. How high above the floor does it get before it stops momentarily? A rule of thumb is "an object moving at $v$ can rise $v^2/2g$." Does that give the right answer here, and why or why not?

> [!check]- Answer & Why  
> At the start, all energy is kinetic with both parts: $K = \tfrac12Mv^2(1+c)$. At the top the sphere is momentarily at rest and *not spinning* ($v = 0 \Rightarrow \omega = 0$ by no-slip), so all of it is $Mgh$:
>
> $$
> h = \frac{v^2(1+c)}{2g} = \frac{(2.0)^2(1.4)}{2(9.8)} \approx 0.29\ \text{m}
> $$
>
> The shortcut $v^2/2g = 0.204$ m is **too low**, because it forgot the spin energy that also gets converted into height. For a sliding block ($c = 0$) the shortcut would be right.

> [!question] Exit 3: Boundary Judgment  
> A solid sphere is slid (not rolled) onto a very rough floor with speed 4.0 m/s and zero spin. For the first moments, is $v = R\omega$ true? Is energy conserved? Name the process that eventually brings the sphere to rolling, and say what happens to the energy that is lost.

> [!check]- Answer & Why  
> No to both. At the start $\omega = 0$ but $v = 4.0$ m/s, so $v \ne R\omega$: the contact point slides forward relative to the floor. The floor therefore exerts kinetic friction. It slows the centre and spins the sphere up until $v = R\omega$. During this skidding the contact point *moves* relative to the floor, so friction does work there and turns mechanical energy into thermal energy equal to $f_k \times$ sliding distance. Once $v = R\omega$ is reached, sliding stops, the contact point is at rest, and the energy leak ends. The no-slip energy model only applies *after* this point.

---

### Retention Anchors

**Core primitives**

- No-slip: $v = R\omega$ (centre speed equals spin speed times radius).
- Spin energy: $K_{\text{spin}} = \tfrac12 I\omega^2$, from summing $\tfrac12 m_i(r_i\omega)^2$.
- Rolling kinetic energy = translation + spin: $\tfrac12Mv_{\text{cm}}^2 + \tfrac12I\omega^2$.
- With $I = cMR^2$: $K_{\text{total}} = \tfrac12Mv^2(1+c)$ and, from rest, $v = \sqrt{2gh/(1+c)}$.

**Causal edges**

- More mass far from the axis → larger $c$ → larger spin share $c/(1+c)$ → less energy left for speed → slower finish.
- Mass and radius cancel; only the shape number $c$ matters.
- Contact point at rest → friction does no work in pure rolling → no thermal term on the chart.
- Friction moves energy from the translation account to the spin account by equal amounts.

**Boundary conditions**

- No-slip rolling needs $\mu_s \ge \tan\theta\,\dfrac{c}{1+c}$ on a ramp. Steeper or slicker means skidding.
- Skidding breaks $v = R\omega$ and dissipates energy as $f_k \times$ sliding distance.
- The "static friction does no work" claim holds only on a **fixed surface** where the contact point is truly at rest.

## Angular Momentum

## Angular Momentum

### Advance Organizer

For straight-line motion you have a two-link chain: a push (force $F$) changes the quantity of motion (momentum $p = mv$), by $F = \Delta p/\Delta t$. For spinning you built a matching link: a twist (torque $\tau$) speeds up a rigid body, by $\Sigma\tau = I\alpha$. This unit adds the missing quantity on the spinning side, **angular momentum** ($L$). *Angular* means measured around a point, and *momentum* means quantity of motion. It is the "about-a-point" version of $p$, and its rate of change is torque.

It solves a gap: $\Sigma\tau = I\alpha$ only covers a rigid body turning on a fixed axle. A ball flying through the air has no axle, yet it can still push a door around. $L$ describes both.

Three one-line refreshers:

- **ch05.it01:** Momentum $p = mv$ is a vector, and a force changes it by $\Delta p = F\,\Delta t$.
- **ch06.it02:** Torque is force times perpendicular lever arm, signed by rotation sense, and equals the 2D cross product $\tau = xF_y - yF_x$.
- **ch06.it05:** For a rigid body on a fixed axis, $\Sigma\tau = I\alpha$ with $I = \Sigma m r^2$.

Three ideas are new here: particle $L$ = momentum × perpendicular distance, rigid-body $L = I\omega$, and external torque = $\Delta L \div \Delta t$.

```mermaid
flowchart LR
  subgraph S1["Straight-line world"]
    F["Force F"] -->|"F = Δp / Δt"| P["Momentum p = m v"]
  end
  subgraph S2["About-a-point world"]
    T["Torque τ = x·F_y − y·F_x"] -->|"τ = ΔL / Δt"| L["Angular momentum L = x·p_y − y·p_x"]
  end
  F -->|"× perpendicular distance"| T
  P -->|"× perpendicular distance"| L
```

> [!question] Entry Prediction  
> A closed door is hinged on its left side and is 0.9 m wide. You throw the same 0.5 kg ball at the same 10 m/s twice, always perpendicular to the door. Throw A hits the door's free edge, 0.9 m from the hinge. Throw B hits the door right next to the hinge. Which throw swings the door more? The ball's mass and speed are identical, so what is different about the two throws?

> [!check]- Answer & Why  
> Throw A swings the door much more. Throw B barely moves it, because a push near the hinge has almost no lever arm. The ball's momentum $mv = 5$ kg·m/s is the same in both, so momentum alone cannot explain the difference. What differs is how far the ball's line of motion passes from the hinge. Angular momentum is the quantity that builds that distance in.

### Intuition to Formalism (Concreteness Fading)

#### Step 1 — Concrete: a puck sliding past you

A 2 kg puck slides on frictionless ice at 3 m/s in the $+x$ direction along the line $y = 4$ m. You stand at the origin $O$. Its momentum is $p = (6, 0)$ kg·m/s.

#### Step 2 — Representational: a table and a picture

Take the 2D cross product of position with momentum, the same pattern as torque: $L = x\,p_y - y\,p_x$.

| Puck position $(x, y)$ | Distance $r$ to you | $L = x\cdot 0 - 4\cdot 6$ |
| --- | --- | --- |
| $(-6, 4)$ | 7.2 m | −24 kg·m²/s |
| $(0, 4)$ | 4.0 m | −24 kg·m²/s |
| $(6, 4)$ | 7.2 m | −24 kg·m²/s |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 440 240" width="100%" role="img" font-family="sans-serif" font-size="13">  
<title>Perpendicular distance d versus straight-line distance r for a moving puck (svg_diagram)</title>  
<line x1="20" y1="60" x2="420" y2="60" stroke="currentColor" stroke-dasharray="4 4" opacity="0.5" />  
<text x="24" y="48" fill="currentColor">line of motion of the puck</text>  
<circle cx="80" cy="190" r="5" fill="currentColor" />  
<text x="64" y="214" fill="currentColor">O (you)</text>  
<line x1="80" y1="190" x2="80" y2="60" stroke="currentColor" stroke-width="2" />  
<path d="M80,74 L94,74 L94,60" fill="none" stroke="currentColor" />  
<text x="88" y="135" fill="currentColor">d = 4 m</text>  
<line x1="80" y1="190" x2="260" y2="60" stroke="currentColor" stroke-width="1.5" opacity="0.7" />  
<text x="178" y="148" fill="currentColor">r (keeps changing)</text>  
<circle cx="260" cy="60" r="7" fill="currentColor" />  
<line x1="268" y1="60" x2="350" y2="60" stroke="currentColor" stroke-width="2.5" marker-end="url(#arr)" />  
<text x="285" y="84" fill="currentColor">p = 6 kg·m/s</text>  
<text x="200" y="214" fill="currentColor">clockwise about O, so L = −24</text>  
</svg>

The distance $r$ to the puck changes from 7.2 m to 4.0 m and back, but $L$ never moves. The number that matters is $d$, the **perpendicular distance** (the shortest, right-angle distance) from $O$ to the line the momentum points along.

#### Step 3 — Abstract: the rule

$$
L = x\,p_y - y\,p_x = \pm\, p\, d = \pm\, m v d
$$

Counterclockwise is $+$ and clockwise is $-$. The units are kg·m/s × m = kg·m²/s. The cross product is the signed area of the parallelogram built on $\vec r$ and $\vec p$, and area = base × height gives $p \times d$. This is the same trick that gave torque its lever arm.

For this puck nothing pushes it, so $p$ and $d$ stay fixed and $L$ stays at −24 kg·m²/s. That is a direct computation, not a new law.

> **Worked Example 1 — one particle, several origins.** Same puck, $p = 6$ kg·m/s along $+x$ on the line $y = 4$.
>
| Origin placed at | Perpendicular distance $d$ | Rotation sense | $L$ |
| --- | --- | --- | --- |
| $(0, 0)$ | 4 m | clockwise | −24 |
| $(0, 1)$ | 3 m | clockwise | −18 |
| $(2, 4)$ (on the line) | 0 m | none | 0 |
| $(0, 6)$ (below the line) | 2 m | counterclockwise | +12 |
>
> *Why each row:* moving the origin changes $d$ because $d$ is measured from the origin. Putting the origin on the line makes $d = 0$, since the line passes straight through you. Putting it on the other side flips the apparent rotation sense, so the sign flips. The puck never changed, yet $L$ took four different values.

#### Rigid bodies: $L = I\omega$

> **Worked Example 2 — circling particle.** A 3 kg mass moves counterclockwise at 4 m/s on a circle of radius 2 m about $O$ at the centre.
>
> 1. The velocity is perpendicular to the radius, so the perpendicular distance equals $r = 2$ m. *Reason:* the line of motion is tangent to the circle, and a tangent meets the radius at a right angle.
> 2. $L = mvd = 3 \times 4 \times 2 = +24$ kg·m²/s.
> 3. Cross-check with spin: $\omega = v/r = 2$ rad/s and $I = mr^2 = 12$ kg·m², so $I\omega = 24$. ✓

A rigid body is many tiny masses $m_i$ at distances $r_i$, all turning at the same $\omega$ about an axis through $O$. Each speed is $v_i = r_i\omega$ and each is perpendicular to its radius, so each contributes $m_i r_i (r_i \omega)$. Adding them gives

$$
L = \Big(\sum m_i r_i^2\Big)\omega = I\omega
$$

> [!question] Faded Example A — dumbbell  
> Two 1 kg balls sit at the ends of a light 1 m rod, spinning counterclockwise at $\omega = 6$ rad/s about the rod's midpoint (the origin). **Step 1 (given):** each ball is 0.5 m from the axis. Fill in the rest:  
> (a) the speed $v$ of each ball;  
> (b) $L$ of each ball from $mvd$, and the total;  
> (c) $I$ and then $I\omega$, to compare with (b);  
> (d) the vector sum of the two momenta.

> [!check]- Answer & Why  
> (a) $v = r\omega = 0.5 \times 6 = 3$ m/s each, in opposite directions.  
> (b) Each ball has $L = 1 \times 3 \times 0.5 = 1.5$ kg·m²/s, counterclockwise. Both are $+$ because both turn the same way about $O$, so the total is **3.0**.  
> (c) $I = 2 \times 1 \times 0.5^2 = 0.5$ kg·m², so $I\omega = 3.0$ kg·m²/s, which matches (b).  
> (d) The momenta are +3 and −3 m/s in the same line direction, so the total momentum is **0**. Opposite velocities cancel in $p$, but opposite sides of the axis do not cancel in $L$. The two quantities are independent.

### First-Principles Mechanism & Misconceptions

#### Why torque equals the rate of change of $L$

Take one particle and let a tiny time $\Delta t$ pass. Its position changes by $(\Delta x, \Delta y) = (v_x\Delta t,\ v_y\Delta t)$ and its momentum by $(\Delta p_x, \Delta p_y) = (F_x\Delta t,\ F_y\Delta t)$, since $F = \Delta p/\Delta t$. Expanding the new $L$:

$$
L_{\text{new}} = (x+\Delta x)(p_y+\Delta p_y) - (y+\Delta y)(p_x+\Delta p_x)
$$

$$
\Delta L = \underbrace{(\Delta x\,p_y - \Delta y\,p_x)}_{\text{motion term}} + \underbrace{(x\,\Delta p_y - y\,\Delta p_x)}_{\text{force term}} + (\text{products of two tiny changes})
$$

- **The motion term vanishes.** It equals $(v_x\Delta t)(m v_y) - (v_y\Delta t)(m v_x) = 0$. Velocity and momentum point the same way, so their cross product is zero.
- **The products of two tiny changes** shrink faster than $\Delta t$, so they drop out as $\Delta t$ shrinks.
- **The force term** is $(xF_y - yF_x)\Delta t = \tau\,\Delta t$.

$$
\boxed{\tau = \frac{\Delta L}{\Delta t}}
$$

For many particles, add the equations. The pushes between two particles are equal and opposite (third law). If each push points along the line joining the pair, the two torques have the same lever arm and cancel. Only external torques are left, so $\Sigma\tau_{\text{external}} = \Delta L_{\text{total}}/\Delta t$.

For a rigid body whose $I$ is a fixed number, $\Delta L/\Delta t = I\,\Delta\omega/\Delta t = I\alpha$, so this contains $\Sigma\tau = I\alpha$.

> **Worked Example 3 — pushing the door.** A hand pushes the door perpendicular to its surface with 40 N, 0.9 m from the hinge, for 0.05 s. The door starts at rest, and its $I$ about the hinge is given as 3.0 kg·m². Take the origin at the hinge.
>
> 1. $\tau = F\,d = 40 \times 0.9 = 36$ N·m. *Reason:* the force is perpendicular to the door, so the lever arm is the full 0.9 m. The unknown hinge force acts at the origin, so its lever arm is zero and it adds no torque. That is why the hinge makes a good origin.
> 2. $\Delta L = \tau\,\Delta t = 36 \times 0.05 = 1.8$ kg·m²/s.
> 3. $L_{\text{start}} = 0$, so $L_{\text{end}} = 1.8 = I\omega$, giving $\omega = 1.8/3.0 = 0.6$ rad/s.
> 4. Units: N·m·s = kg·m²/s ✓.

> [!question] Faded Example B — spinning up a wheel  
> A wheel with $I = 0.4$ kg·m² starts at rest. A steady 2 N force acts tangentially on its rim (radius 0.5 m) for 3 s. **Step 1 (given):** $\tau = F d = 2 \times 0.5 = 1.0$ N·m.  
> Step 2: find $\Delta L$.  
> Step 3: find the final $\omega$.  
> Step 4: check it independently with $\alpha = \tau/I$ and $\omega = \alpha t$.

> [!check]- Answer & Why  
> Step 2: $\Delta L = \tau\Delta t = 1.0 \times 3 = 3.0$ kg·m²/s.  
> Step 3: $L_{\text{end}} = I\omega$, so $\omega = 3.0/0.4 = 7.5$ rad/s.  
> Step 4: $\alpha = 1.0/0.4 = 2.5$ rad/s², and $\omega = 2.5 \times 3 = 7.5$ rad/s ✓. The two routes agree because $\Delta L/\Delta t = I\alpha$ when $I$ is a fixed number.

#### Boundary conditions

- **Fixed origin.** The derivation assumed the origin $O$ does not move. Measure $L$ and $\tau$ about the same fixed point.
- **Cancelling internal torques** assumed the forces between particles point along the line joining them.
- **$L = I\omega$** gives the component of $L$ along a fixed axis. For a symmetric body spinning about its axis, $L$ points along $\omega$. In general 3D motion, $L$ need not be parallel to $\omega$. A dumbbell mounted slantwise on an axle has an $L$ that tilts away from the axle, and $I\omega$ gives only its axle component. This unit stays in a plane, where $L$ is a signed number.

#### Misconception 1: "Only rotating objects have angular momentum"

> [!question] Predict  
> A 0.5 kg ball flies straight at 10 m/s and is not spinning at all. Its path is perpendicular to the door and passes 0.9 m from the hinge. What is its $L$ about the hinge? What would it be if the same throw were aimed straight at the hinge?

> [!check]- Refute & Repair  
> **Refute:** $L = mvd = 0.5 \times 10 \times 0.9 = 4.5$ kg·m²/s for the edge throw. The ball has no spin, yet $L \ne 0$. Aimed at the hinge, $d = 0$ and $L = 0$, even though the momentum is the same. This is exactly the difference you predicted at the start.  
> **Repair:** $L$ measures how far the motion's line passes from a chosen point, not whether the object spins. Any moving particle has $L$ about almost every point. How the ball's 4.5 and the door's spin are linked is left for the next unit. For now, the door's spin comes from the push it receives, as in Example 3.

#### Misconception 2: "L belongs to the object, like mass, with no reference point needed"

> [!question] Predict  
> In Worked Example 1, one unchanged puck had four different $L$ values. Does the puck "have" a single angular momentum? What must you always state when giving a value?

> [!check]- Refute & Repair  
> **Refute:** the same puck gave −24, −18, 0 and +12, with a sign flip, depending only on where $O$ was placed. Mass does not change when you move your origin, so $L$ is not like mass.  
> **Repair:** always say "$L$ about point $O$." It is like writing a coordinate, which means nothing without an origin. A related slip is using the distance $r$ to the particle instead of the perpendicular distance $d$. The table showed that $r$ varies while $L$ is constant.

### Contrasting Cases

| Case | Setup | $L$ about the stated point | Why |
| --- | --- | --- | --- |
| A | 2 kg puck, 3 m/s straight, line 4 m from $O$ | −24, same everywhere on the path | $p$ and $d$ both fixed |
| B | Same puck aimed straight at $O$ | 0 | $d = 0$, so the line passes through $O$ |
| C | 3 kg mass circling $O$ at 2 m, 4 m/s | +24 | $d = r$, and it equals $I\omega$ |
| D | Dumbbell, 6 rad/s about its midpoint | +3.0 | $L = \Sigma m r^2\omega = I\omega$ |
| **Non-example** | The dumbbell's total momentum | $p_{\text{total}} = 0$, yet $L = 3.0$ | $p$ and $L$ measure different things, so "momentum is zero" does not mean "$L$ is zero" |

Cases A and B have the same speed and mass, so only the geometry ($d$) differs. Cases C and D are the same physics, one particle versus many. The non-example is the trap: a zero total momentum tells you nothing about $L$.

### Exit Check (Unassisted Production)

> [!question] Exit 1 — Mechanism recall  
> Starting from $F = \Delta p/\Delta t$, explain in two or three sentences why $\Delta L/\Delta t$ equals torque for one particle. Which term disappears, and why?

> [!check]- Answer & Why  
> When $\Delta t$ passes, $L = xp_y - yp_x$ changes through both the position change and the momentum change. The position-change term is $\Delta x\,p_y - \Delta y\,p_x$, which is zero because velocity points along momentum and the cross product of parallel vectors is zero. The momentum-change term is $x\Delta p_y - y\Delta p_x = (xF_y - yF_x)\Delta t = \tau\Delta t$. So $\Delta L/\Delta t = \tau$.

> [!question] Exit 2 — Discrimination  
> Which of these have $L = 0$ about the point $O$?  
> (a) A 1,200 kg car at 20 m/s on a straight road passing 30 m from $O$.  
> (b) The same car driving straight toward $O$, on a line through $O$.  
> (c) A wheel spinning on a fixed axle through $O$, with $O$ at its centre.  
> (d) A rock at rest 5 m from $O$.

> [!check]- Answer & Why  
> **(b) and (d) are zero.** (a) is $1200 \times 20 \times 30 = 720{,}000$ kg·m²/s, not zero, even though the car is not rotating. (b) has $d = 0$. (c) has $L = I\omega \ne 0$, even though the wheel's centre is stationary and its total momentum is zero. (d) has $p = 0$, so $L = 0$.

> [!question] Exit 3 — Novel transfer (geometry)  
> A 2 kg particle is at $(3, 2)$ m with velocity $(1, 4)$ m/s. Find its $L$ about the origin, and its $L$ about the point $(3, 2)$.

> [!check]- Answer & Why  
> About the origin: $L = m(xv_y - yv_x) = 2(3\cdot4 - 2\cdot1) = 2(10) = +20$ kg·m²/s, counterclockwise. About $(3, 2)$ the particle's position relative to that origin is $(0, 0)$, so $L = 0$. The particle sits at the origin and a zero-length lever arm gives nothing.

> [!question] Exit 4 — Novel transfer (rigid body)  
> A disc with $I = 0.4$ kg·m² spins counterclockwise at 5 rad/s. A brake applies a steady clockwise torque of 2 N·m for 1.5 s. Find the final $\omega$, with its direction.

> [!check]- Answer & Why  
> $L_{\text{start}} = I\omega = 0.4 \times 5 = +2.0$. $\Delta L = \tau\Delta t = (-2)(1.5) = -3.0$. $L_{\text{end}} = -1.0$, so $\omega = -1.0/0.4 = -2.5$ rad/s. The disc is now spinning **clockwise** at 2.5 rad/s: the brake stopped it and then kept going. Keeping signs is what makes this come out right.

> [!question] Exit 5 — Spiral link (ch05.it01 and ch06.it02)  
> A 1 kg particle starts at rest at $(2, 0)$ m. A steady force of 5 N in the $+y$ direction acts for 0.4 s. Find $\Delta L$ about the origin in two ways: (i) from torque, and (ii) from the particle's final momentum and position.

> [!check]- Answer & Why  
> (i) $\tau = xF_y - yF_x = 2 \times 5 - 0 = 10$ N·m. The force has no $x$-component and $x$ stays 2 m, so $\tau$ stays 10, giving $\Delta L = 10 \times 0.4 = 4.0$ kg·m²/s.  
> (ii) The impulse gives $p_y = F\Delta t = 2$ kg·m/s and $p_x = 0$. Then $L = x\,p_y - y\,p_x = 2 \times 2 - y \times 0 = 4.0$. ✓  
> Both routes agree. Torque is just the force's version of the same cross product that defines $L$.

### Retention Anchors

**Lean primitives**

- $L$ is always about a named point $O$. Particle: $L = x p_y - y p_x = \pm\, m v d$, where $d$ is the perpendicular distance from $O$ to the line of motion.
- Rigid body turning on a fixed axis: $L = I\omega$, because $L = \Sigma m_i r_i^2 \omega$. Units are kg·m²/s.
- External torque about a fixed point: $\tau = \Delta L/\Delta t$.

**Causal edges**

- $F = \Delta p/\Delta t$, crossed with position, becomes $\tau = \Delta L/\Delta t$. The motion term vanishes because $v \parallel p$.
- Internal pair torques cancel, leaving only external torques (for forces along the line joining the pair).
- For a rigid body with fixed $I$, $\Delta L/\Delta t$ reduces to $I\alpha$.
- A free particle's $L$ stays fixed by direct computation: $p$ and $d$ do not change.

**Refuted misconceptions**

- "Only spinning things have $L$": a non-spinning ball has $L = mvd$.
- "$L$ is like mass and needs no reference point": one puck gave −24, −18, 0 and +12 depending on the origin.
- Also remember: $r$ is not $d$, and $p_{\text{total}} = 0$ does not imply $L = 0$.

## Conservation of Angular Momentum

## Conservation of Angular Momentum

### Advance Organizer

**Goal.** By the end of this unit you can:

- choose an axis about which the unknown outside forces have no twisting effect,
- use "angular momentum before = angular momentum after" to find a new spin rate, and
- account for what happens to kinetic energy ($K$).

**Concrete starting point.** Sit on a swivel chair with a heavy book in each outstretched hand and get someone to spin you. Pull the books into your chest and you spin faster. Push them out and you slow down. Nobody touched you in between, so the speed-up came from rearranging your own mass.

**Prerequisites in one line each.**

- *ch04.it05:* friction turns ordered kinetic energy into thermal energy, and an energy ledger must account for it.
- *ch07.it01:* a spinning rigid body has kinetic energy $K = \tfrac12 I\omega^2$, where $I = \sum m r^2$ is its moment of inertia about the axis.
- *ch07.it02:* a rigid body has angular momentum $L = I\omega$, a moving point mass has $L = $ momentum × perpendicular distance, and an outside torque changes $L$ at the rate $\tau = \Delta L/\Delta t$.

**When this procedure applies.**

- The scene has rotation, and something is unknown (a hinge force, an axle force, a skater's muscle forces) that you do not want to solve for.
- The question asks for a spin rate before or after something changes: mass moves in or out, a lump sticks on, or a projectile hits a pivoted body.

**Concepts introduced (three).**

1. Zero outside torque about a chosen axis.
2. Changing $I$ changes $\omega$.
3. Rotational collisions about a pivot.

---

> [!question] Entry Prediction  
> A skater on frictionless ice spins at $\omega_i = 2.0\ \text{rad/s}$ with arms out, where her moment of inertia is $I_i = 4.0\ \text{kg·m}^2$. She pulls her arms in, so $I_f = 1.0\ \text{kg·m}^2$.
>
> Two friends predict her new spin rate:
>
> - **Ana:** "Energy is conserved, so $K$ stays the same."
> - **Ben:** "The spin quantity $I\omega$ stays the same."
>
> Predict $\omega_f$ under each rule. Which prediction makes $K$ larger, and by how much?

> [!check]- Answer & Why
>
> - **Ana's rule** ($K$ constant): $\tfrac12(4.0)(2.0)^2 = \tfrac12(1.0)\omega_f^2$ gives $\omega_f = 4.0\ \text{rad/s}$.
> - **Ben's rule** ($I\omega$ constant): $(4.0)(2.0) = (1.0)\omega_f$ gives $\omega_f = 8.0\ \text{rad/s}$.
>
> Real skaters reach Ben's number. Under Ben's rule, $K_i = \tfrac12(4.0)(2.0)^2 = 8.0\ \text{J}$ and $K_f = \tfrac12(1.0)(8.0)^2 = 32\ \text{J}$, so kinetic energy quadruples. That is only possible because her arm muscles feed energy in. Ana's "$K$ is conserved" is wrong here because the body is not an isolated, passive system. Ben's rule holds because nothing outside twists her.

---

### Conceptual Why + Worked Example

#### Why $L$ stays fixed

From ch07.it02, an outside torque changes angular momentum at the rate $\tau_{\text{ext}} = \Delta L/\Delta t$. If $\tau_{\text{ext}} = 0$ about an axis, then $\Delta L = 0$ about that axis. Forces *between parts* of the system do not count as outside. Each such force has an equal and opposite partner (the third-law pair you met in ch05.it02), so their twisting effects cancel in the total, just as internal pushes cancel in total momentum. This unit assumes the usual case where the pair forces act along the line joining the two parts.

A force has **zero torque about an axis** in two situations:

- its line of action passes through the axis, so the lever arm is zero (a hinge force, taking the axis through the hinge), or
- it points parallel to the axis.

In the 2D vector picture, a particle at position $(x, y)$ with momentum $(p_x, p_y)$ has

$$
L = x\,p_y - y\,p_x,
$$

which is the signed area of the parallelogram built from the position arrow and the momentum arrow. It equals momentum × perpendicular distance. Counterclockwise is positive.

#### The procedure

```mermaid
flowchart TD
  A["1. Name the system: everything that moves in the event"] --> B["2. List outside forces; mark any with unknown size"]
  B --> C["3. Put the axis where the unknown force acts, so its lever arm is zero"]
  C --> D{"Net outside torque about this axis ~ 0 during the event?"}
  D -- "yes" --> E["4. Write L_before = L_after about that axis"]
  D -- "no" --> F["Change the axis, or L is not conserved. Stop."]
  E --> G["5. Evaluate L: I times omega for rigid pieces, x*p_y - y*p_x for particles"]
  G --> H["6. Solve for omega, then check K = L squared over 2I"]
```

---

#### Worked Example A: the skater, step by step

**Step 1: System.** The skater's whole body.

**Step 2: Outside forces.** Gravity and the ice's normal force, both vertical. Friction is negligible. Her arm and leg muscle forces are internal.

**Step 3: Axis.** Take the vertical line through her spine. Gravity and the normal force both run parallel to it, so their torque about it is zero. The net outside torque is zero.

**Step 4: Conserve.**

$$
L_i = I_i\omega_i = (4.0)(2.0) = 8.0\ \text{kg·m}^2/\text{s}.
$$

*Why this works:* she changes $I$, but $\Delta L = 0$.

**Step 5: Solve.**

$$
\omega_f = \frac{L}{I_f} = \frac{8.0}{1.0} = 8.0\ \text{rad/s}.
$$

**Step 6: Energy ledger.** Substitute $\omega = L/I$ into $K = \tfrac12 I\omega^2$:

$$
K = \frac{L^2}{2I}.
$$

With $L$ fixed, shrinking $I$ by a factor of 4 raises $K$ by a factor of 4.

|  | $I$ (kg·m²) | $\omega$ (rad/s) | $L = I\omega$ | $K = L^2/2I$ |
| --- | --- | --- | --- | --- |
| Arms out | 4.0 | 2.0 | 8.0 | 8.0 J |
| Arms in | 1.0 | 8.0 | 8.0 | 32 J |
| Change |  |  | 0 | **+24 J** |

The extra 24 J comes from her muscles, which pull the hands and arms inward while they are still circling. Chemical energy in her body pays for it. Spinning faster is not free.

---

### Worked Example B: clay hits a hinged rod

**Situation (top view).** A uniform rod of mass $M = 2.0\ \text{kg}$ and length $\ell = 1.2\ \text{m}$ lies on a frictionless horizontal table. One end is pinned by a hinge, and the rod can swing freely about it. A clay ball ($m = 0.30\ \text{kg}$) moves at $v = 5.0\ \text{m/s}$, perpendicular to the rod, and sticks to the free end. The rod's moment of inertia about the hinge is given as $I_{\text{rod}} = \tfrac13 M\ell^2 = 0.96\ \text{kg·m}^2$ (this comes from summing $mr^2$ over thin strips).

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 230" role="img" aria-labelledby="t1" style="max-width:100%;height:auto">  
<title id="t1">Top view of clay hitting the free end of a hinged rod (svg_diagram)</title>  
<rect x="60" y="104" width="400" height="12" fill="none" stroke="currentColor" stroke-width="2" />  
<circle cx="60" cy="110" r="7" fill="currentColor" />  
<text x="20" y="145" font-size="13" fill="currentColor">hinge</text>  
<text x="20" y="162" font-size="11" fill="currentColor">(unknown force,</text>  
<text x="20" y="176" font-size="11" fill="currentColor">lever arm 0)</text>  
<circle cx="460" cy="190" r="9" fill="currentColor" />  
<line x1="460" y1="178" x2="460" y2="128" stroke="currentColor" stroke-width="2" />  
<polygon points="460,122 454,134 466,134" fill="currentColor" />  
<text x="474" y="160" font-size="13" fill="currentColor">clay, v = 5.0 m/s (+y)</text>  
<line x1="60" y1="84" x2="460" y2="84" stroke="currentColor" stroke-width="1" stroke-dasharray="5,4" />  
<text x="200" y="76" font-size="13" fill="currentColor">perpendicular distance d = 1.2 m</text>  
<text x="60" y="30" font-size="12" fill="currentColor">Axis through the hinge. L_clay = x·p_y − y·p_x = (1.2)(1.5) − 0 = +1.8 (counterclockwise)</text>  
</svg>

**Step 1: System.** Rod + clay.

**Step 2: Outside forces.** The table's normal force and gravity cancel and are vertical. The **hinge force** is large and unknown during the hit.

**Step 3: Axis.** Take it through the hinge. The hinge force acts *at* the axis, so its lever arm is zero. The impact is very brief (a tiny $\Delta t$), so any finite torque from other forces adds a negligible $\Delta L$. Conserve $L$ about the hinge.

**Step 4: $L$ before** (only the clay moves):

$$
L_i = m v d = (0.30)(5.0)(1.2) = 1.8\ \text{kg·m}^2/\text{s}.
$$

**Step 5: $L$ after** (rod and clay turn together at $\omega_f$):

$$
I_f = I_{\text{rod}} + m\ell^2 = 0.96 + 0.30(1.2)^2 = 0.96 + 0.432 = 1.392\ \text{kg·m}^2,
$$

$$
\omega_f = \frac{1.8}{1.392} \approx 1.29\ \text{rad/s}.
$$

**Step 6: Energy ledger.** Before the hit, $K_i = \tfrac12(0.30)(5.0)^2 = 3.75\ \text{J}$. After, $K_f = \tfrac12 L\omega_f = \tfrac12(1.8)(1.293) \approx 1.16\ \text{J}$. About 2.6 J (69%) became thermal energy and deformation in the clay. This is the same kind of loss you saw in sticking collisions in ch05.it06.

---

### The momentum trap

Does ordinary momentum survive too? Check it.

|  | Calculation | $p$ (kg·m/s) |
| --- | --- | --- |
| Before | clay: $0.30 \times 5.0$ | 1.50 |
| After, rod | CM speed $= \omega(0.6) = 0.776$ m/s; $2.0 \times 0.776$ | 1.55 |
| After, clay | speed $= \omega(1.2) = 1.55$ m/s; $0.30 \times 1.55$ | 0.47 |
| After, total |  | **2.02** |

Total momentum *rose* by about 0.52 kg·m/s. The hinge pushed the rod forward during the hit. $L$ about the hinge is conserved because that push has no lever arm about the hinge. $p$ is not conserved because the hinge force is an outside force.

> **Misconception refuted.** "If $L$ is conserved, then $p$ must be too." These are separate laws with separate conditions. $L$ about an axis needs zero outside *torque* about that axis. $p$ needs zero outside *force*. A pivot can satisfy the first while breaking the second.

---

### Faded Example

> [!question] Faded Example: clay dropped on a turntable  
> A turntable (disc) has $I_T = 1.5\ \text{kg·m}^2$ and spins at $\omega_i = 4.0\ \text{rad/s}$ on a frictionless axle. A lump of clay, $m = 0.50\ \text{kg}$, is dropped straight down from rest onto the rim, $R = 0.60\ \text{m}$ from the axis. It sticks.
>
> **Given for you:**
>
> - *Step 1–2 (done):* System is turntable + clay. The axle force acts on the axis and gravity is vertical.
> - *Step 3 (done):* Take the vertical axis through the axle. Net outside torque is zero.
> - *Step 4 (done):* $L_i = I_T\omega_i = (1.5)(4.0) = 6.0\ \text{kg·m}^2/\text{s}$.
>
> **Your turn:**  
> (a) Why does the falling clay contribute nothing to $L_i$?  
> (b) Find $I_f$ and $\omega_f$.  
> (c) Find $K_i$, $K_f$, and the percentage of $K$ lost. Where does it go?

> [!check]- Answer & Why  
> **(a)** The clay's velocity is vertical, parallel to the axis. Its position arrow from the axis and its momentum arrow, viewed from above, span zero area, so $x\,p_y - y\,p_x = 0$. It has no tendency to circle.
>
> **(b)** $I_{\text{clay}} = mR^2 = 0.50(0.60)^2 = 0.18$, so $I_f = 1.5 + 0.18 = 1.68\ \text{kg·m}^2$. Then $\omega_f = L/I_f = 6.0/1.68 \approx 3.57\ \text{rad/s}$. Adding mass at the rim raises $I$, so $\omega$ drops.
>
> **(c)** $K_i = \tfrac12(1.5)(4.0)^2 = 12.0\ \text{J}$. $K_f = \tfrac12 L\omega_f = \tfrac12(6.0)(3.57) \approx 10.7\ \text{J}$. The loss is about 1.3 J, roughly 11%. Sticking is a friction process: the clay slides against the moving disc until it matches its speed, and that sliding warms both. Check: $K_f/K_i = I_T/I_f = 1.5/1.68 \approx 0.89$.

---

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | Fix |
| --- | --- | --- |
| Axle or hinge has real friction | A frictional torque acts about the axis, so $L$ is not conserved | Include that torque, or treat only the brief collision |
| Axis chosen *away* from the hinge (e.g. the rod's centre) | The hinge force now has a lever arm, so there is outside torque and $L$ changes | Move the axis to the hinge |
| Someone pushes off the ground or a wall (a skater's blade digging in, a hand on a post) | An outside torque is applied | $L$ is not conserved for that system |
| Long swing after the hit | Gravity's torque over a long time changes $L$ | Conservation covers only the brief impact; the swing is a separate matter, taken up when ch07.it04 compares the three ledgers |
| "$K$ is the same before and after" | Not true for sticking collisions or internal energy sources | Do the $K = L^2/2I$ ledger and name the source or sink |
| Mixed sign conventions | The clay's $L$ is counted positive while the rod's is negative | Pick counterclockwise positive and keep it |

**Scope in this unit.** All rotation here is about a single fixed axis seen from above, so $L$ is a signed number rather than a full 3D arrow.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> The rod from Example B is now $M = 1.5\ \text{kg}$, $\ell = 1.2\ \text{m}$, hinged at one end, so $I_{\text{rod}} = \tfrac13 M\ell^2$. A clay ball, $m = 0.20\ \text{kg}$ at $v = 6.0\ \text{m/s}$, strikes perpendicular to the rod at $0.80\ \text{m}$ from the hinge and sticks.
>
> (a) Find $\omega_f$.  
> (b) How much kinetic energy is lost?  
> (c) Calculate the total momentum before and after the hit. What does the comparison say about the hinge force during the impact?

> [!check]- Answer & Why  
> **(a)** Axis at the hinge, so the hinge force has zero lever arm. $L_i = mvd = 0.20(6.0)(0.80) = 0.96$. $I_{\text{rod}} = \tfrac13(1.5)(1.44) = 0.72$ and $I_{\text{clay}} = 0.20(0.80)^2 = 0.128$, so $I_f = 0.848\ \text{kg·m}^2$. Then $\omega_f = 0.96/0.848 \approx 1.13\ \text{rad/s}$.
>
> **(b)** $K_i = \tfrac12(0.20)(6.0)^2 = 3.6\ \text{J}$. $K_f = \tfrac12 L\omega_f = \tfrac12(0.96)(1.132) \approx 0.54\ \text{J}$. Loss $\approx 3.06\ \text{J}$ (85%).
>
> **(c)** $p_i = 0.20(6.0) = 1.20$. After the hit, the rod's CM moves at $\omega(0.60)$ and the clay at $\omega(0.80)$, so $p_f = 1.132\,(1.5 \times 0.60 + 0.20 \times 0.80) = 1.132 \times 1.06 = 1.20$. The momenta match, so the hinge delivered **no impulse**. This is not a coincidence: $0.80\ \text{m}$ is exactly two-thirds of the rod's length. Striking at that point makes the hinge's push vanish. Struck farther out (as in Example B, at the free end), the hinge must push forward. This also shows that zero hinge impulse is a special result, while $L$ conservation about the hinge holds for *any* strike point.

> [!question] Transfer: a person walks inward  
> A turntable with $I_T = 200\ \text{kg·m}^2$ turns freely on a frictionless axle at $\omega_i = 0.50\ \text{rad/s}$. A 50 kg person stands at the rim, $R = 2.0\ \text{m}$ from the axis (treat her as a point mass). She walks slowly to the exact centre.
>
> (a) Find the final $\omega$.  
> (b) Find the change in the system's kinetic energy.  
> (c) Where does the energy come from, and why can't you use "momentum conserved" for the person alone?

> [!check]- Answer & Why  
> **(a)** System = person + turntable. The axle force acts on the axis and gravity and the normal force are vertical, so $\tau_{\text{ext}} = 0$ about the axle. Her foot forces on the turntable are an internal pair. $I_i = 200 + 50(2.0)^2 = 400\ \text{kg·m}^2$, so $L = 400(0.50) = 200$. At the centre her $I = 0$, so $I_f = 200$ and $\omega_f = 200/200 = 1.0\ \text{rad/s}$.
>
> **(b)** $K_i = \tfrac12(400)(0.50)^2 = 50\ \text{J}$ and $K_f = \tfrac12(200)(1.0)^2 = 100\ \text{J}$. So $\Delta K = +50\ \text{J}$.
>
> **(c)** The energy comes from her muscles, as with the skater: the same $L^2/2I$ rise from a smaller $I$. The person alone is not a closed system. The turntable pushes on her with friction at her feet, so her own angular momentum changes while the *pair's* total stays fixed.

---

### Retention Anchors

**Decision triggers (when to reach for this procedure):**

- A hinge, axle, or pivot exerts an unknown force: put the axis there.
- Mass moves in or out while spinning with no outside twisting: use $L = I\omega$, fixed.
- A lump sticks to, or a projectile hits, a rotating or pivoted body: conserve $L$ about the pivot, then run the $K$ ledger.

**Invariants:**

- $L_i = L_f$ about the *same* axis, and only if the net outside torque about it is zero.
- $K = \dfrac{L^2}{2I} = \tfrac12 L\omega$, so $K$ rises when $I$ falls at fixed $L$.
- A pivot can leave $L$ conserved while changing $p$.

**Common error traps:**

1. Treating "$K$ stays constant" as the spin rule for a skater or turntable. $L$ is the conserved quantity, and $K$ changes.
2. Assuming $p$ must be conserved because $L$ is. A hinge push breaks it.
3. Choosing the axis at the centre of mass when the hinge force is unknown, which makes the hinge torque appear.
4. Forgetting the clay's own $m\ell^2$ when computing $I_f$.
5. Counting a vertically falling object as having angular momentum about a vertical axis. It has none.
6. Applying conservation across a long swing, where gravity's torque matters.

**Next:** ch07.it04 places energy, momentum, and angular momentum side by side and asks which ledger answers which question.

## Three Ledgers: Energy, Momentum, Angular Momentum

## Three Ledgers: Energy, Momentum, Angular Momentum

### Advance Organizer

**Goal.** Given a scene where several things happen in sequence, decide *before any algebra* which of three running tallies you are allowed to treat as unchanged in each stage. The three tallies are energy, straight-line momentum, and spin momentum. You must also say for which system and about which axis, and then use only those.

**Three quick refreshers.**

- *ch05.it06:* Momentum conservation handles a sudden collision, energy conservation handles the smooth motion afterward, and the answer of one stage feeds the next.
- *ch07.it01:* A spinning rigid body stores kinetic energy $\tfrac12 I\omega^2$, where $I=\sum m r^2$ about the stated axis.
- *ch07.it03:* If the net external torque about an axis is zero, the angular momentum $L=I\omega$ about that axis stays fixed.

**New words, pre-trained.**

- A **ledger** is a running tally, like a bank balance, that changes only through its own deposit-and-withdrawal channels.
- The **system** is the set of objects you decide to count. Anything outside it is *external*.
- A law is **admissible** for a stage if the stage meets that law's conditions, so you are *allowed* to use it.

**Two ideas introduced here (and only these).**

1. The **admissibility test**: three yes/no questions about *work*, *external force*, and *external torque*.
2. **Stage-by-stage law selection with rotation**: each stage gets its own verdict, and the winning ledger can change from one stage to the next.

**When this applies.** Use it whenever a scene mixes a sudden event (catch, hit, jump-on, stick) with a smooth motion (swing, slide, spin). It widens the choice you made in ch04.it07 ("forces or energy?") from two tools to three.

---

> [!question] Entry Prediction  
> A lump of clay (0.50 kg) flies horizontally at 5.0 m/s and sticks to the bottom end of a uniform rod (2.0 kg, 1.2 m long). The rod hangs at rest from a frictionless hinge at its top. Treat "clay + rod" as the system.
>
> A classmate says: *"Nothing from outside pushes sideways on this self-contained clay-and-rod system, so energy, momentum and angular momentum are all the same just before and just after the hit."*
>
> Which of the three, if any, is actually the same before and after? Commit to a guess, and say what the classmate might be forgetting.

> [!check]- Answer & Why  
> Only **angular momentum about the hinge** is unchanged.
>
> - **Energy fails.** The clay squashes and sticks, which turns motion energy into heat and deformation. Here $K$ falls from 6.25 J to about 2.68 J.
> - **Momentum fails.** The classmate forgot the hinge. It is *outside* the system and it pushes on the rod during the hit. Momentum goes from 2.5 kg·m/s before to about 3.21 kg·m/s after, so the hinge supplied the difference.
> - **Angular momentum survives** because the hinge's push has *zero lever arm about the hinge*, so it exerts no torque about that axis.
>
> "Self-contained-looking" is a feeling, not a test. The rest of this unit replaces the feeling with three explicit questions.

---

### Conceptual Why + Worked Example

#### Why there are three separate ledgers

Each ledger changes through exactly one channel:

| Ledger | What it tallies | Only channel that changes it | Admissibility question |
| --- | --- | --- | --- |
| Mechanical energy $K+U$ | motion energy + stored position energy | **work** by external forces, or conversion to heat | Does an external force do work on the system? Does sliding, squashing or sticking turn $K$ into heat? |
| Linear momentum $\vec p$ (checked axis by axis) | $m\vec v$ | **external force × time** (impulse) | Is the net external force along this axis zero, or is its impulse negligible? |
| Angular momentum $L$ (about a *chosen* axis) | $I\omega$ for a rigid body, or momentum × perpendicular distance for a particle | **external torque × time** | Is the net external torque about this axis zero, or negligible? |

The channels are independent. One force can be shut on one channel and wide open on another. The hinge in our scene is exactly that case:

- **Work channel:** shut, because the hinge's contact point does not move, so $W=0$.
- **Impulse channel:** open, because it pushes sideways for a few milliseconds with a large force.
- **Torque channel about the hinge:** shut, because lever arm = 0.

The diagram shows the geometry that matters. Angular momentum of the clay is momentum times *perpendicular distance*, which is the signed-area (2D cross product) idea from ch07.it03. A force applied *at the axis* encloses zero area, so it gives zero torque.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 260" role="img" aria-labelledby="svgt1" font-family="sans-serif" font-size="12">  
<title id="svgt1">(svg_diagram) Clay hitting a hinged rod: lever arms about the hinge for the clay's momentum, the hinge force and the rod's weight</title>  
<line x1="150" y1="24" x2="270" y2="24" stroke="currentColor" stroke-width="3" />  
<rect x="204" y="30" width="12" height="180" fill="currentColor" fill-opacity="0.15" stroke="currentColor" />  
<circle cx="210" cy="30" r="5" fill="none" stroke="currentColor" stroke-width="2" />  
<circle cx="60" cy="210" r="9" fill="currentColor" fill-opacity="0.5" stroke="currentColor" />  
<line x1="75" y1="210" x2="190" y2="210" stroke="currentColor" stroke-width="2" marker-end="url(#ah)" />  
<text x="78" y="198">clay, v = 5.0 m/s</text>  
<line x1="120" y1="30" x2="120" y2="210" stroke="currentColor" stroke-dasharray="4 3" />  
<line x1="114" y1="30" x2="210" y2="30" stroke="currentColor" stroke-dasharray="2 3" stroke-opacity="0.6" />  
<text x="112" y="125" text-anchor="end">lever arm ℓ = 1.2 m</text>  
<text x="112" y="141" text-anchor="end">(clay's L = m·v·ℓ)</text>  
<line x1="216" y1="30" x2="290" y2="30" stroke="currentColor" stroke-width="2" marker-end="url(#ah)" />  
<text x="296" y="34">hinge force: arm 0, torque 0</text>  
<line x1="210" y1="110" x2="210" y2="165" stroke="currentColor" stroke-width="2" marker-end="url(#ah)" />  
<text x="228" y="150">weight Mg: line passes</text>  
<text x="228" y="166">through hinge, torque 0</text>  
</svg>

#### Worked example, step by step

**Scene.** Same as the prediction: clay $m=0.50$ kg at $v=5.0$ m/s hits the end of the hanging rod ($M=2.0$ kg, $\ell=1.2$ m) and sticks. Idealisations: clay is a point, the hinge is frictionless, the hit lasts a few milliseconds. The rod's inertia about the hinge is $I_{\text{rod}}=\tfrac13 M\ell^2=0.96\ \text{kg·m}^2$ (given; it comes from adding $mr^2$ over thin slices of the rod). **Find the largest angle the rod swings to.** Use $g=9.8$ m/s².

**Step 1: Cut the scene into stages by the clock.** The few-millisecond hit and the slow swing-up obey different physics, so they get separate verdicts.

```mermaid
flowchart LR
  A["Before: clay flying, rod at rest"] -->|"Stage 1: the hit (milliseconds), use L about hinge"| B["Just after: clay and rod rotate together with speed w"]
  B -->|"Stage 2: swing-up (slow), use K plus U"| C["Highest point: rotation momentarily stops"]
```

**Step 2: Run the admissibility test on Stage 1** (system = clay + rod; axis = through the hinge).

| Ledger | Test | Verdict |
| --- | --- | --- |
| $K+U$ | Sticking squashes the clay and makes heat. | ✗ not admissible |
| $p$ | The hinge is external and pushes for milliseconds with a large force. | ✗ not admissible |
| $L$ about hinge | The hinge force has arm 0. At the instant of the hit, the weights act along vertical lines through the hinge (arm 0). | ✓ admissible |

*Why choose the hinge as the axis?* The unknown hinge force can never be found from this data, and about the hinge it simply drops out.

**Step 3: Solve Stage 1.** Before the hit only the clay has $L$, and after the hit everything spins together.

$$
m v \ell = (I_{\text{rod}}+m\ell^2)\,\omega
$$

- Left side: $0.50\times5.0\times1.2=3.0\ \text{kg·m}^2/\text{s}$.
- Total inertia: $I=0.96+0.50\times1.2^2=0.96+0.72=1.68\ \text{kg·m}^2$.
- $\omega = 3.0/1.68 \approx 1.79$ rad/s. Units check: $\text{kg·m}^2/\text{s}\div\text{kg·m}^2=1/\text{s}$, and radians are unitless ratios.

**Step 4: Confirm the failed ledgers really fail.**

- Energy: $K_{\text{before}}=\tfrac12(0.50)(5.0)^2=6.25$ J. $K_{\text{after}}=\tfrac12(1.68)(1.786)^2\approx2.68$ J. About 57% went to heat and deformation.
- Momentum: after the hit the rod's centre moves at $\omega\ell/2$ and the clay at $\omega\ell$, so $p=\omega\,(M\ell/2+m\ell)=1.786\times1.8\approx3.21$ kg·m/s, versus 2.5 before. The hinge delivered about 0.71 kg·m/s *forward*. The hinge force is whatever the momentum bookkeeping demands, so it is not "just holding up the rod's weight" (the same family of error as "normal force = mg").
- No impetus hand-off: the clay does *not* pour its 5.0 m/s into the rod. It ends moving at $\omega\ell\approx2.14$ m/s. What was handed over is a share of $L$, not speed.

**Step 5: Run the test on Stage 2** (system = clay + rod + Earth, so gravity's energy is stored in $U$).

| Ledger | Test | Verdict |
| --- | --- | --- |
| $K+U$ | The hinge force does no work (its point does not move) and nothing slides or squashes. | ✓ admissible |
| $p$ | The hinge pushes for the whole swing, a long time. | ✗ |
| $L$ about hinge | As the rod tilts, the weights' lines of action no longer pass through the hinge, so gravity exerts a torque. | ✗ |

The verdicts have swapped. The ledger that won in Stage 1 fails in Stage 2, and the reverse.

**Step 6: Solve Stage 2.** All of the $K$ just after the hit turns into $U$. The rod's centre rises by $\tfrac{\ell}{2}(1-\cos\theta)$ and the clay by $\ell(1-\cos\theta)$.

$$
2.68 = \left(Mg\tfrac{\ell}{2}+mg\ell\right)(1-\cos\theta) = (11.76+5.88)(1-\cos\theta)=17.64\,(1-\cos\theta)
$$

So $1-\cos\theta\approx0.152$, giving $\cos\theta\approx0.848$ and $\theta\approx32^\circ$.

**Cost of the classmate's mistake.** Using energy through the hit would give $K=6.25$ J and $\theta\approx50^\circ$, about 18° too high. The error is silent because the algebra looks fine.

---

### Faded Example

**Scene.** A horizontal turntable (a disk) of mass $M=4.0$ kg and radius $R=0.50$ m spins freely on a frictionless vertical axle at $\omega_0=6.0$ rad/s. Its inertia about the axle is $I_{\text{disk}}=\tfrac12MR^2=0.50\ \text{kg·m}^2$ (given). A lump of putty ($m=1.0$ kg) is dropped from rest straight down onto the rim and sticks. Find the final spin rate and the energy lost.

**Stage list (done for you).** There is one stage: the putty lands and sticks. System = disk + putty; axis = the axle.

**Test for $L$ about the axle (done for you).** The axle's force passes through the axis (arm 0). Gravity and the contact force at landing are parallel to the axis, so they have no turning effect about it. The falling putty has no sideways motion around the axle, so it adds zero to $L$. ✓ admissible. Hence $I_{\text{disk}}\,\omega_0=(I_{\text{disk}}+mR^2)\,\omega_f$.

> [!question]  
> Fill in the missing steps:  
> (a) Give the verdicts for **$p$** and **$K$** in this stage, each with a one-line reason.  
> (b) Compute $\omega_f$.  
> (c) Compute the kinetic energy before and after, and the fraction lost.

> [!check]- Answer & Why  
> (a) **$p$ ✗:** the axle is external and pushes on the disk, and the disk's centre does not move at all, so the axle's force must be cancelling things. Momentum "before" (putty falling) and "after" (nothing moving sideways) differ vertically too, because the support absorbs the putty's downward momentum. **$K$ ✗:** the putty lands and slips against the spinning rim until it sticks, so friction turns motion energy into heat.
>
> (b) $I_f=0.50+1.0\times0.50^2=0.75\ \text{kg·m}^2$. Then $L=I_{\text{disk}}\omega_0=0.50\times6.0=3.0\ \text{kg·m}^2/\text{s}$, so $\omega_f=3.0/0.75=4.0$ rad/s.
>
> (c) $K_i=\tfrac12(0.50)(6.0)^2=9.0$ J and $K_f=\tfrac12(0.75)(4.0)^2=6.0$ J. A third (3.0 J) is lost.
>
> *Why this works:* more mass far from the axle raises $I$, and since $L$ is fixed, $\omega$ must drop. The energy must drop too ($K=L^2/2I$ with fixed $L$), so a "sticking" event always costs energy, and a spin law alone tells you by how much.

---

### Boundary Conditions & Failure Modes

A law that is admissible for one system or axis can fail for another. Check these before trusting a verdict.

| Situation | What breaks | Fix |
| --- | --- | --- |
| **Wrong axis.** Take $L$ about the rod's *centre* in the worked example. | The hinge force now has a lever arm, so it exerts a torque. $L$ is not conserved about that axis. | Choose the axis through the unknown force's point of application. |
| **Wrong system.** Remove the hinge (the same rod floating on ice). | The external horizontal force vanishes, so $p$ *becomes* admissible, and $L$ is conserved about any fixed axis. $K$ is still not conserved. | Re-run the three questions whenever the boundary or supports change. |
| **Not-short event.** A slow, squishy hit, or a hit with the rod far from vertical. | Gravity's torque × time is no longer negligible compared with $L$. | Only treat "short" events as torque-free if the other torques really are small. |
| **Real hinge friction.** | Stage 2 loses mechanical energy to heat. | Include thermal energy ($f_k\times$ sliding distance) or drop the energy shortcut. |
| **"Total energy is always conserved."** | True *if heat is counted*, but the heat amount is unknown, so the tally is useless for solving. | Use the $K+U$ ledger only when no dissipation occurs, and state that you are doing so. |

**A boundary that comes from the problem statement.** Sometimes admissibility is *declared* by the scene's wording. A "perfectly elastic" bounce makes the $K$ ledger admissible for the collision, whereas "sticks" makes it inadmissible. Read the verbs.

**What the test cannot do.** Passing the test means a ledger *may* be used, not that it will be enough to solve the problem. Count unknowns against admissible equations.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question]  
> **Problem 1 (unassisted).** A block ($m=0.50$ kg, treat as a point) is released from rest at the top of a smooth curved ramp, 0.80 m above its bottom. At the bottom it slides horizontally into the **midpoint** of a uniform rod ($M=2.0$ kg, $\ell=1.2$ m, $I_{\text{rod}}=0.96\ \text{kg·m}^2$ about its top hinge) hanging at rest from a frictionless hinge, and sticks there. Use $g=9.8$ m/s².
>
> (a) For each of the **three** stages (ramp, hit, swing-up), name the admissible ledger(s), the system and the axis, and give a one-line reason for each rejected ledger.  
> (b) Find the largest swing angle of the rod.

> [!check]- Answer & Why  
> **Stage 1, ramp.** $K+U$ ✓: gravity is conservative, the normal force is perpendicular to the motion so it does no work, and nothing rubs. ($p$ fails because the ramp pushes sideways.) $mgh=\tfrac12mv^2$ gives $v=\sqrt{2(9.8)(0.80)}\approx3.96$ m/s.
>
> **Stage 2, the hit.** $L$ about the hinge ✓ (hinge force has arm 0; the weights act through the hinge at that instant). $K$ ✗ (sticking makes heat). $p$ ✗ (the hinge pushes).
>
> - The block's perpendicular distance is the *midpoint* distance, $d=0.60$ m, not $\ell$.
> - $L=mvd=0.50\times3.96\times0.60\approx1.19$ kg·m²/s.
> - $I=0.96+0.50\times0.60^2=1.14$ kg·m².
> - $\omega=1.19/1.14\approx1.04$ rad/s, so $K_{\text{after}}=\tfrac12(1.14)(1.04)^2\approx0.62$ J, compared with 3.92 J going in (84% lost).
>
> **Stage 3, swing-up.** $K+U$ ✓ (the hinge does no work). $L$ ✗ (gravity torque appears once the rod tilts), $p$ ✗.
>
> $$
> 0.62=\left(Mg\tfrac{\ell}{2}+mg\,d\right)(1-\cos\theta)=(11.76+2.94)(1-\cos\theta)=14.7(1-\cos\theta)
> $$
>
> So $\cos\theta\approx0.958$ and $\theta\approx16.7^\circ$.
>
> *Common traps:* using $\ell$ instead of $d$ in $L$ or in the height gain of the block, or carrying the ramp's 3.92 J through the hit.

> [!question]  
> **Problem 2 (transfer).** Same hanging rod as in the worked example, but now a *hard steel ball* ($m=0.50$ kg, $v=5.0$ m/s) hits its bottom end and **bounces back elastically** instead of sticking.
>
> (a) Which of the three ledgers are admissible for the collision, and which fact in the wording decides each one?  
> (b) Write the equations and find the ball's velocity just after (signed, with forward as positive) and the rod's $\omega$.

> [!check]- Answer & Why  
> (a) **$L$ about the hinge ✓** (same reasoning as before). **$K$ ✓** because the problem says *elastic*: nothing is turned to heat. **$p$ ✗** because the hinge still pushes. Two admissible ledgers match the two unknowns (ball's velocity $u$ after, and $\omega$).
>
> (b)
>
> - $L$: $m v\ell=m u\ell+I_{\text{rod}}\omega$, so $3.0=0.60\,u+0.96\,\omega$, i.e. $\omega=0.625\,(5-u)$.
> - $K$: $\tfrac12 m(v^2-u^2)=\tfrac12 I_{\text{rod}}\omega^2$, i.e. $0.25\,(25-u^2)=0.48\,\omega^2$.
> - Substituting $\omega$ and cancelling the common factor $(5-u)$ gives $0.5\,(5+u)=0.375\,(5-u)$, so $u\approx-0.71$ m/s.
> - Then $\omega=0.625\times5.71\approx3.57$ rad/s. Check: the rod's end moves at $\omega\ell\approx4.29$ m/s and the ball at $-0.71$ m/s, so they separate at $4.29-(-0.71)=5.0$ m/s, the same as the approach speed (relative-velocity reversal).
>
> *Why it matters:* the ball does **not** rebound at 5.0 m/s, because the rod can absorb momentum and angular momentum through the hinge. The same rod gives a different set of admissible ledgers when the contact is sticky versus elastic.

---

### Retention Anchors

**Decision triggers (ask before any algebra)**

- Write the stage list first, one stage per change in what is happening (sudden vs slow).
- For each stage, ask the three questions: *external work? external force (impulse)? external torque about my axis?*
- For the axis, pick the point where an unknown external force acts. Its torque drops out.
- Match admissible equations to unknowns, and if there are too few, re-read the wording (elastic? sticks?).

**Invariants to keep in mind**

- $K$, $p$ and $L$ are separate ledgers with separate channels: work, impulse, angular impulse.
- A force with zero work can still have a large impulse (the hinge).
- A force with a large impulse can still have zero torque about a well-chosen axis (the hinge about the hinge).
- Sticking, squashing and sliding always cost mechanical energy, but not necessarily $p$ or $L$.

**Error traps**

- ✗ "Self-contained-looking, so everything is conserved." Replace this with the three questions.
- ✗ Carrying $K$ through a sticky collision. Check the verb.
- ✗ Using $p$ when a hinge, pivot or axle is external.
- ✗ Measuring the lever arm to the object's centre instead of the *perpendicular* distance to its line of motion.
- ✗ Treating the hinge force as "just $Mg$" (the same family as "normal force = $mg$"). It is set by the bookkeeping demand.
- ✗ Thinking the clay "hands over its speed" (impetus). What transfers is a share of $L$.

## Chapter 7 Synthesis: Rolling and Angular Momentum

This chapter ran on two ideas. Shape decides how energy is shared between moving and spinning, and the choice of ledger and axis decides which equation you can trust. The map, table and problems below mix the units together on purpose.

### Cross-Unit Mental Model Map

```mermaid
graph TD
  A["Shape number c<br/>I = c M R²"] --> B["Spin energy<br/>K_spin = ½ I ω²"]
  N["No-slip contact<br/>v = R ω"] --> B
  B --> C["Rolling K = ½ M v² (1 + c)"]
  A --> D["From rest: v = √(2gh / (1 + c))<br/>mass and radius cancel"]
  C --> D
  F["Static friction at a fixed contact point"] --> G["Moves energy from translation to spin<br/>no net work, no heat"]
  G --> C
  S["Too steep or too slick<br/>μs < tanθ · c/(1 + c)"] --> K["Skid: v ≠ R ω<br/>heat = f_k × sliding distance"]
  K -. "breaks" .-> N

  P["Name a point O"] --> L["L about O<br/>particle: m v d<br/>rigid axis: I ω"]
  L --> T["τ_ext = ΔL / Δt"]
  T --> CL["τ_ext = 0 about O<br/>so L_i = L_f"]
  CL --> KK["K = L² / 2I<br/>I changes, so K changes"]

  H["Unknown external force<br/>hinge, axle, friction"] --> P
  CL --> LED["Three ledgers"]
  LED --> W["Work → K"]
  LED --> J["Impulse → p"]
  LED --> AJ["Torque about O → L"]
  K --> LED
```

**How to read it.** The top cluster is the energy story for rolling. The bottom cluster is the angular momentum story. They meet at the ledgers, where you ask which channel (work, impulse or torque) an outside agent can use. An unknown force such as a hinge, axle or contact friction tells you where to put the axis. Its torque then drops out.

### Side-by-Side Discrimination Table

| Confusable pair | Reach for A when… | Reach for B when… | Failure mode if you mix them up |
| --- | --- | --- | --- |
| **Translation-only $K$** vs **rolling $K$** | A: the object only slides or falls, with no spin | B: the object rolls, so use $\tfrac12Mv^2(1+c)$ | Using $\tfrac12Mv^2$ for a rolling object gives a speed that is too high. You forget the spin share $c/(1+c)$. |
| **No-slip rolling** vs **skidding** | A: $\mu_s \ge \tan\theta\,\frac{c}{1+c}$, so $v=R\omega$ and friction does no net work | B: friction is too weak, so $v\ne R\omega$ and heat $=f_k\times$ sliding distance | Using $v=\sqrt{2gh/(1+c)}$ on a skidding object. The formula needs no-slip. |
| **$K$ conserved** vs **$L$ conserved** (skater) | A: only when no energy-changing process occurs, which is rare in spin problems | B: when external torque about the axis is zero, even while $I$ changes | Saying "$K$ stays constant" when the skater pulls in. In fact $K=L^2/2I$ rises as $I$ falls. |
| **$p$ conserved** vs **$L$ conserved** (hinge) | A: no external force at all | B: an external force acts at the pivot but has zero torque about it | Using $p$ when a hinge, pivot or axle is external. The hinge's impulse changes $p$ while $L$ about the hinge survives. |
| **Axis at the centre of mass** vs **axis at the unknown force** | A: when all external forces are known | B: when a hinge, axle or friction force is unknown. Put the axis there so its torque vanishes | Choosing the centre of mass and letting the unknown force's torque creep in. |
| **$r$** vs **$d$** (lever arm) | A: $r$ is the distance from $O$ to the object | B: $d$ is the perpendicular distance from $O$ to the line of motion, and $L=mvd$ | Using $r$ for $d$. A ball moving straight at $O$ has large $r$ but $d=0$, so $L=0$. |

**Quick rule of thumb.** Before any algebra, split the problem into stages. For each stage ask three questions: is there external work, is there an external force (impulse), and is there an external torque about my axis? Only a ledger whose answer is "no" is conserved.

### Interleaved Practice Set

> [!question] **Problem 1: Race and grip**  
> A solid cylinder ($c=\tfrac12$) and a thin hoop ($c=1$) are released from rest at the same height, $h=0.90\ \text{m}$, on a $30^\circ$ ramp. Take $g=9.8\ \text{m/s}^2$.  
> (a) If both roll without slipping, which wins, and what are the bottom speeds? Does their mass matter?  
> (b) Find the minimum $\mu_s$ each needs to roll without slipping. The ramp has $\mu_s=0.25$. Which object skids?

> [!check]- Answer & Why  
> **(a)** The cylinder wins. Use $v=\sqrt{2gh/(1+c)}$:
>
> - Cylinder: $\sqrt{17.64/1.5}\approx 3.43\ \text{m/s}$.
> - Hoop: $\sqrt{17.64/2}\approx 2.97\ \text{m/s}$.
>
> Mass and radius cancel, so they do not matter. Only the shape number $c$ does. The hoop puts more mass far from the axis, so a larger share of its energy goes into spin ($c/(1+c)=\tfrac12$ versus $\tfrac13$), leaving less for forward speed.
>
> **(b)** The requirement is $\mu_s\ge\tan\theta\,\frac{c}{1+c}$, with $\tan30^\circ\approx0.577$:
>
> - Cylinder: $0.577\times\tfrac13\approx0.19$, which is below $0.25$, so it rolls.
> - Hoop: $0.577\times\tfrac12\approx0.29$, which is above $0.25$, so it skids.
>
> The hoop needs more grip because friction must supply a bigger spin share. Once it skids, $v=R\omega$ is broken and heat appears, so the $2.97\ \text{m/s}$ formula no longer applies.

> [!question] **Problem 2: The skater's extra energy**  
> A skater spins with arms out: $I=3.0\ \text{kg·m}^2$, $\omega=2.0\ \text{rad/s}$. She pulls her arms in so that $I=1.5\ \text{kg·m}^2$. Ice friction is negligible.  
> (a) Find her new $\omega$.  
> (b) Compare her kinetic energy before and after. Is $K$ conserved? Where does any change come from?

> [!check]- Answer & Why  
> **(a)** No outside torque acts about her axis, so $L$ is conserved. $L=3.0\times2.0=6.0\ \text{kg·m}^2/\text{s}$, so $\omega_f=6.0/1.5=4.0\ \text{rad/s}$.
>
> **(b)** $K_i=\tfrac12(3.0)(2.0)^2=6\ \text{J}$ and $K_f=\tfrac12(1.5)(4.0)^2=12\ \text{J}$. As a check, $K=L^2/2I=36/3=12\ \text{J}$.
>
> $K$ doubled, so it is **not** conserved. Her muscles do internal work pulling her arms inward against the "outward" tendency of the spinning arms. The energy is not mysterious. The conserved quantity in a spin problem is $L$, not $K$.

> [!question] **Problem 3: Clay on a hinged rod**  
> A uniform rod ($M=2.0\ \text{kg}$, $\ell=1.0\ \text{m}$) hangs at rest from a frictionless hinge at its top end. About the hinge, $I_{\text{rod}}=\tfrac13M\ell^2\approx0.667\ \text{kg·m}^2$. A $0.50\ \text{kg}$ lump of clay moving horizontally at $4.0\ \text{m/s}$ hits the bottom tip and sticks. The swing is so brief that gravity's torque can be ignored.  
> (a) Which axis do you choose, and why?  
> (b) Find the rod's angular speed just after impact.  
> (c) How much kinetic energy is lost?  
> (d) Is $p$ conserved? Check numerically.

> [!check]- Answer & Why  
> **(a)** Put the axis at the hinge. The hinge force is unknown, and its torque about the hinge is zero, so it drops out.
>
> **(b)** $L_i=mv\ell=0.50\times4.0\times1.0=2.0\ \text{kg·m}^2/\text{s}$. Afterwards the clay's own $m\ell^2$ joins the rotating mass: $I_f=0.667+0.50(1.0)^2\approx1.167\ \text{kg·m}^2$. So $\omega=2.0/1.167\approx1.71\ \text{rad/s}$.
>
> **(c)** $K_i=\tfrac12(0.50)(4.0)^2=4.0\ \text{J}$ and $K_f=L^2/2I=4.0/2.33\approx1.71\ \text{J}$. About $2.3\ \text{J}$ is lost, which is the cost of sticking.
>
> **(d)** No. Just before impact $p=0.50\times4.0=2.0\ \text{kg·m/s}$. Just after, the rod's centre moves at $\omega\ell/2\approx0.86\ \text{m/s}$ and the clay at $\omega\ell\approx1.71\ \text{m/s}$, so $p_f=2.0(0.86)+0.50(1.71)\approx2.57\ \text{kg·m/s}$. The extra $\approx0.57\ \text{N·s}$ came from the hinge's impulse. The hinge changed $p$ but left $L$ about itself alone, which is why we chose it as the axis.

> [!question] **Problem 4: Name the ledger**  
> For each situation, say which ledger answers the question (energy, momentum or angular momentum), name the axis if one is needed, and say what is *not* conserved.  
> (a) A solid ball ($c=\tfrac25$) rolls without slipping from rest down a ramp of height $1.4\ \text{m}$. What is its bottom speed?  
> (b) A lump of clay is dropped vertically onto a spinning horizontal turntable and sticks. What is the turntable's new spin rate?  
> (c) A ball hits a door near the handle, and the door swings on its hinges.

> [!check]- Answer & Why  
> **(a) Energy ledger.** Rolling friction does no work on a fixed surface, so no heat term appears. $v=\sqrt{2gh/(1+c)}=\sqrt{27.44/1.4}\approx4.43\ \text{m/s}$. No axis is needed. Nothing needs to be conserved about a point here.
>
> **(b) Angular momentum ledger**, with the axis through the turntable's axle. The axle's force has zero torque about the axle. The falling clay has no angular momentum about a vertical axis, so only the turntable's $L$ is counted. Afterwards the clay adds its own $mr^2$ to $I$, so $\omega$ drops. $K$ is not conserved because sticking costs mechanical energy.
>
> **(c) Angular momentum ledger**, with the axis at the hinge. The hinge force is unknown and its torque about the hinge is zero. $p$ is not conserved because the hinge pushes. $K$ is not conserved if the ball sticks or the door squashes it.

### Novel Transfer Challenge

> [!question] **The bowling ball that starts without spin**  
> A solid ball ($I=\tfrac25MR^2$, so $c=\tfrac25$) slides onto a rough lane at $v_0=5.0\ \text{m/s}$ with no spin. Kinetic friction at the contact point spins it up until it rolls without slipping.  
> Friction's size is unknown, and you are not told how long the skid lasts.  
> (a) Find the ball's final rolling speed.  
> (b) What fraction of the initial kinetic energy ends up in the rolling motion? Where does the rest go?  
> (c) Is $p$ conserved? Is $K$?
>
> *Hint:* take your axis at a point on the floor, in line with the ball's centre. About that point, treat the ball's total angular momentum as $L = MvR + I\omega$. The first term is the whole mass moving with $d=R$, and the second is the spin.

> [!check]- Answer & Why  
> **Axis choice.** Friction is the unknown force. It acts along the floor, so its line of action passes through our floor point and its torque about that point is zero. Gravity and the normal force both act along the same vertical line through the ball's centre, so they cancel in torque. With no net external torque, $L$ about that floor point is conserved. We never need to know the friction.
>
> **(a)** Initially there is no spin, so $L_i=Mv_0R$. At the end (pure rolling, $\omega=v/R$): $L_f=MvR+\tfrac25MR^2\cdot\frac vR=MvR(1+\tfrac25)$. Setting $L_i=L_f$ gives $v=\dfrac{v_0}{1+c}=\dfrac{5.0}{1.4}\approx3.57\ \text{m/s}$.
>
> **(b)** $K_f=\tfrac12Mv^2(1+c)=\dfrac{\tfrac12Mv_0^2}{1+c}$, so the fraction kept is $\dfrac1{1+c}=\tfrac1{1.4}\approx71\%$. The other $\approx29\%$ is dissipated as heat during the skid, equal to $f_k\times$ sliding distance. Once the ball is rolling, friction stops doing net work and nothing more is lost. A hoop ($c=1$) would end at $v_0/2$ and keep only $50\%$ of its energy.
>
> **(c)** $p$ is not conserved. Friction is an external horizontal force, and the ball's momentum drops from $Mv_0$ to about $0.71\,Mv_0$. $K$ is not conserved either, because of the skid. Only $L$ about the friction line survives, and choosing the axis where the unknown force acts is what made the problem solvable.


# Oscillations and Cold-Scenario Synthesis

## Simple Harmonic Motion: The Restoring Pattern

## Simple Harmonic Motion: The Restoring Pattern

### Advance Organizer

**Where this fits.** Earlier units asked: given the forces, what does the motion do? Here we apply that question to motion that *repeats*, such as a mass on a spring or a vibrating string. Repeating back-and-forth motion is called **oscillation**. The problem for this unit is a spring-and-block system that bounces back and forth. Where is it fastest? Where does its speed change most? Does the time for one round trip depend on how far you pulled it?

**Two refreshers (one sentence each):**

- **Time-stepping (ch00.it07):** to follow something that keeps changing, repeat tiny steps of *new = old + rate × Δt*.
- **Hooke's law (ch03.it05):** an ideal spring exerts $F = -kx$, where $x$ is the displacement from its natural length, $k$ is the stiffness in N/m, and the minus sign means "opposes the displacement."

**Why these first.** We need time-stepping because "how long?" is a question about many steps added up. We need Hooke's law because it supplies the force for every step.

> [!question] Entry Prediction  
> A 1 kg block rests on a frictionless table, attached to a spring. You pull it 0.10 m to the right, hold it still, and release it. Commit to two guesses before reading on:
>
> 1. Where is the block moving fastest: far right, centre, or far left?
> 2. Next time you pull it 0.20 m instead. Is the time for one full back-and-forth longer, the same, or shorter?

> [!check]- Answer & Why
>
> 1. **Centre.** The spring force is biggest at the ends, but force sets how fast the speed *changes*, not the speed itself. The block keeps gaining speed all the way to the centre.
> 2. **The same.** A longer pull means a longer trip, but it also means a stronger force and a faster block. The trace below shows these effects cancel exactly. If you guessed otherwise, you are in good company; the unit tests that guess directly.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: A concrete scenario

**Defaults for this unit.** Block mass $m = 1$ kg, spring stiffness $k = 4$ N/m, frictionless horizontal table, time step $\Delta t = 0.1$ s. Right is positive. We put $x = 0$ where the spring is at its natural length. That position is the **equilibrium**: the place where the net force on the block is zero (the spring is neither stretched nor squeezed, and weight and normal force cancel).

The figure shows the force at three positions.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 760 300" role="img" aria-label="Horizontal spring and block shown at +A, at equilibrium, and at minus A, with the spring force always pointing toward equilibrium" style="max-width:100%;height:auto" font-family="sans-serif" font-size="13">  
<title>Restoring force at +A, 0 and −A for a horizontal spring and block (svg_diagram)</title>  
<line x1="30" y1="25" x2="30" y2="275" stroke="currentColor" stroke-width="5" />  
<line x1="340" y1="20" x2="340" y2="280" stroke="currentColor" stroke-dasharray="5 4" opacity="0.6" />  
<text x="340" y="14" text-anchor="middle" fill="currentColor">equilibrium (x = 0)</text>  
<polyline points="30,60 50,60 85,50 120,70 155,50 190,70 225,50 260,70 295,50 330,70 365,50 400,60 420,60" fill="none" stroke="currentColor" stroke-width="2" />  
<rect x="420" y="42" width="40" height="36" fill="none" stroke="currentColor" stroke-width="2" />  
<line x1="440" y1="32" x2="360" y2="32" stroke="currentColor" stroke-width="2.5" marker-end="url(#ah)" />  
<text x="400" y="26" text-anchor="middle" fill="currentColor">F</text>  
<text x="480" y="56" fill="currentColor">x = +A = +0.10 m</text>  
<text x="480" y="74" fill="currentColor">F = −0.40 N (leftward), v = 0</text>  
<polyline points="30,150 50,150 75,140 100,160 125,140 150,160 175,140 200,160 225,140 250,160 275,140 300,150 320,150" fill="none" stroke="currentColor" stroke-width="2" />  
<rect x="320" y="132" width="40" height="36" fill="none" stroke="currentColor" stroke-width="2" />  
<text x="480" y="146" fill="currentColor">x = 0 (equilibrium)</text>  
<text x="480" y="164" fill="currentColor">F = 0, but v is at its largest</text>  
<polyline points="30,240 50,240 65,230 80,250 95,230 110,250 125,230 140,250 155,230 170,250 185,230 200,240 220,240" fill="none" stroke="currentColor" stroke-width="2" />  
<rect x="220" y="222" width="40" height="36" fill="none" stroke="currentColor" stroke-width="2" />  
<line x1="240" y1="212" x2="320" y2="212" stroke="currentColor" stroke-width="2.5" marker-end="url(#ah)" />  
<text x="280" y="206" text-anchor="middle" fill="currentColor">F</text>  
<text x="480" y="236" fill="currentColor">x = −A = −0.10 m</text>  
<text x="480" y="254" fill="currentColor">F = +0.40 N (rightward), v = 0</text>  
</svg>

A force that always points back toward equilibrium, and grows the farther the block is from it, is a **restoring force**. Hooke's law $F = -kx$ is exactly that: at $x = +0.10$ m, $F = -(4)(0.10) = -0.40$ N. Check the units: N/m × m = N ✓.

#### Step 2: Representational. A worked trace of the loop

Each step of the loop does four things, in this order. Velocity updates first, then position uses the *new* velocity.

```mermaid
flowchart LR
  X["position x"] -->|"F = -k x"| F["force F"]
  F -->|"a = F / m"| A["acceleration a"]
  A -->|"v = v + a Δt"| V["velocity v"]
  V -->|"x = x + v Δt"| X
```

**Worked example, step 1** (start $x = 0.1000$, $v = 0$):

1. Force: $F = -kx = -(4)(0.1000) = -0.400$ N. The negative sign means toward equilibrium.
2. Acceleration: $a = F/m = -0.400/1 = -0.400$ m/s².
3. Velocity first: $v = 0 + (-0.400)(0.1) = -0.0400$ m/s. The force acts during the step, so the block picks up its push before it moves.
4. Then position: $x = 0.1000 + (-0.0400)(0.1) = 0.0960$ m.

**Step 2** repeats with the new $x$: $a = -4(0.0960) = -0.384$; $v = -0.0400 + (-0.384)(0.1) = -0.0784$; $x = 0.0960 + (-0.0784)(0.1) = 0.0882$.

Notice that the acceleration *shrank* ($-0.400 \to -0.384$) while the speed *grew* ($0.0400 \to 0.0784$). Acceleration is how fast the speed changes, not the speed itself. Continuing the loop gives this table (each row's $a$ comes from that row's $x$):

| $t$ (s) | $x$ (m) | $a = -4x$ (m/s²) | $v$ (m/s) |
| --- | --- | --- | --- |
| 0.0 | 0.1000 | −0.400 | 0 |
| 0.1 | 0.0960 | −0.384 | −0.0400 |
| 0.2 | 0.0882 | −0.353 | −0.0784 |
| 0.3 | 0.0768 | −0.307 | −0.1137 |
| 0.4 | 0.0624 | −0.249 | −0.1444 |
| 0.5 | 0.0454 | −0.182 | −0.1693 |
| 0.6 | 0.0267 | −0.107 | −0.1875 |
| 0.7 | 0.0069 | −0.027 | −0.1982 |
| 0.8 | −0.0132 | +0.053 | −0.2009 |

**Reading the table.** The block crosses $x = 0$ between 0.7 s and 0.8 s. Straight-line interpolation puts that at about 0.73 s. (A smaller $\Delta t$ shifts this value slightly. We only compare it across cases, so that doesn't matter.)

> [!question] Faded Example 1: one more row  
> Using the same loop, compute the row at $t = 0.9$ s. Start from $x = -0.0132$, $v = -0.2009$, $a = +0.053$. Do velocity first, then position, then the acceleration for the new row. Does the speed rise or fall?

> [!check]- Answer & Why  
> $v = -0.2009 + (+0.053)(0.1) = -0.1956$ m/s. Then $x = -0.0132 + (-0.1956)(0.1) = -0.0328$ m. Then $a = -4(-0.0328) = +0.131$ m/s².
>
> The speed fell from 0.2009 to 0.1956. Once $x$ is negative, $a$ is positive and opposes the leftward motion. The block is past the centre, so the restoring force now slows it.

#### Step 3: Abstract. Naming the pattern

The table shows the pattern in three parts:

- **Speed** rises while $x$ keeps one sign, because $a$ keeps the same sign as the push toward the centre. It peaks as $x$ crosses 0.
- **Acceleration** is largest at the ends (−0.400 at release) and passes through zero at the centre.
- **At the centre** the force is zero, so $v$ stops *changing* but is not zero. Newton's first law carries the block through.

Now we name the quantities we need to describe a repeating motion:

- **Amplitude** $A$: the largest distance from equilibrium. Here $A = 0.10$ m, because the block starts from rest at $x = +0.10$ m.
- **Period** $T$: the time for one full **cycle**, meaning back to the same position *and* moving in the same direction. We need "same direction" because the block passes $x = 0.05$ m once going left and once going right, and those are different moments in the cycle.
- **Frequency** $f = 1/T$: cycles per second. Its unit is the **hertz** (Hz), where 1 Hz = 1 cycle/s.

> [!question] Checkpoint: new words  
> A student counts 5 full cycles of a bouncing block in 12.0 s. Find $T$ and $f$, and confirm they are consistent.

> [!check]- Answer & Why  
> $T = 12.0\text{ s}/5 = 2.4$ s per cycle. $f = 1/T = 1/2.4 \approx 0.42$ Hz, which is the same as $5/12$ cycles per second. Consistency check: $f \times T = 0.42 \times 2.4 \approx 1$, as it must be, because "cycles per second" times "seconds per cycle" leaves a pure count of 1 cycle.

### First-Principles Mechanism & Misconceptions

**The causal chain.** The displacement $x$ sets the force. The force sets the acceleration (Newton's second law). The acceleration changes the velocity. The velocity changes the displacement, which sets a new force. This is a feedback loop, and the *sign* of the feedback is what makes it repeat. Because the force always opposes the displacement, a positive $x$ pushes the velocity negative, and a negative $x$ pushes it positive. The block can never run away, and it can never rest anywhere except $x = 0$ with $v = 0$.

**Misconception 1: "Speed is greatest at the extremes, where the force is biggest."**

- **Predict.** The force is largest at $x = \pm A$, so surely the block is fastest there.
- **Refute.** Look at the table's first row. At $t = 0$ the force is the largest it ever gets (−0.400 N), yet $v = 0$. For the block to turn around, its velocity must go from one sign to the other, so it must pass through zero. The turning points are the *slowest* moments. A ball tossed upward does the same thing: at the apex $v = 0$ while $a = -g$ is still acting.
- **Repair.** Force is not speed. Force sets the *rate of change* of speed. The speed accumulates all the acceleration the block has had so far, so it is largest where the accumulating stops, at the centre. This also refutes the impetus idea that motion is "stored force." Here the force is zero exactly when the speed peaks.

**Misconception 2: "A bigger amplitude means a longer period, because there is farther to go."** We test this by timing two amplitudes in the loop.

> [!question] Faded Example 2: time a bigger swing  
> Run the loop from $x = 0.2000$ m, $v = 0$ (same $m$, $k$, $\Delta t$). Fill in the rows for $t = 0.1$ and $t = 0.2$ (compute $a$, then $v$, then $x$). Then compare each number with the $A = 0.10$ table. What do you notice?

> [!check]- Answer & Why
>
| $t$ (s) | $x$ (m) | $a$ (m/s²) | $v$ (m/s) |
| --- | --- | --- | --- |
| 0.0 | 0.2000 | −0.800 | 0 |
| 0.1 | 0.1920 | −0.768 | −0.0800 |
| 0.2 | 0.1763 | −0.705 | −0.1568 |
>
> Every entry is **twice** the matching entry from the $A = 0.10$ table (0.1763 is 2 × 0.08816 before rounding). Twice the displacement gives twice the force, twice the acceleration, twice the velocity change per step, and twice the position change per step.

**Why the period cannot change.** Each loop rule is linear: scale the input by 2 and the output scales by 2. So the whole $A = 0.20$ trace is the $A = 0.10$ trace with every number doubled, row by row. The block crosses $x = 0$ when $x$ changes sign, and doubling a number does not change its sign. The crossing therefore happens in the *same* step. The bigger swing travels twice as far but moves twice as fast; peak speed is about 0.40 m/s instead of about 0.20 m/s.

- **Repair.** Period is independent of amplitude *because the force is proportional to displacement*. In the loop this is exact, not approximate.

**Boundary conditions.** The model needs (1) a restoring force proportional to displacement on both sides of equilibrium, and (2) negligible damping, meaning friction and drag are ignored. A vertical spring qualifies if you measure $x$ from the hanging-at-rest position, as the next section shows.

### Contrasting Cases

| Scenario | Force vs. position | Time to reach centre when $A$ doubles | Does our model apply? |
| --- | --- | --- | --- |
| **A.** Block on horizontal ideal spring ($k = 4$, $m = 1$) | $F = -kx$ | Unchanged (same step count) | **Yes** |
| **B.** Mass hanging on a vertical ideal spring ($k = 98$ N/m, $m = 1$ kg, $g = 9.8$) | Net force $= -k\,(\text{distance below hanging position})$ | Unchanged | **Yes**, with $x$ measured from the hanging position |
| **C.** Non-example: a track that pushes the block toward the centre with a *constant* 0.40 N | Magnitude does not grow with $x$ | Changes: 0.71 s for $A = 0.10$, 1.00 s for $A = 0.20$ | **No**. Restoring, but not proportional |
| **D.** Non-example: spring plus strong drag (ch03.it06) | Spring term plus a speed-dependent term | Amplitude shrinks each swing | **No**. Damping is not negligible |

**Checking B.** At rest the spring stretches $mg/k = 9.8/98 = 0.10$ m, where spring pull cancels weight. Pull the mass 0.05 m lower, to a stretch of 0.15 m. The net upward force is $98(0.15) - 9.8 = 4.9$ N, which equals $k \times 0.05$. Weight and spring cancel at the hanging position, so moving away from it changes only the spring's part. The same pattern appears with $x$ measured from there.

**Checking C.** With constant $a_0 = 0.40$ m/s², starting from rest, $\Delta x = \tfrac{1}{2}a_0t^2$ (the trapezium area under a rising $v$–$t$ line). Setting $\Delta x = A$ gives $t = \sqrt{2A/a_0}$, which is 0.71 s for $A = 0.10$ and 1.00 s for $A = 0.20$. A constant force does not double when the distance doubles, so the speed-up does not keep pace with the longer trip. The spring does keep pace, and that is the difference.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Same system ($k = 4$ N/m, $m = 1$ kg). At one instant $x = -0.05$ m and the block is moving to the right. (a) Find the force and acceleration, with signs. (b) Is the speed rising or falling? (c) What changes about this once the block passes $x = 0$?

> [!check]- Answer & Why  
> (a) $F = -4(-0.05) = +0.20$ N, so $a = +0.20$ m/s². Positive means rightward, toward equilibrium. (b) The velocity is rightward (positive) and the acceleration is positive, so they agree and the speed is **rising**. (c) Past $x = 0$, $x$ is positive, so $a$ is negative while $v$ is still positive. They now disagree, so the speed **falls**. At $x = 0$ the acceleration is zero, so the speed is at its peak there.

> [!question] 2. Discrimination  
> Double the amplitude in each system. Which keep the same time to reach the centre? (i) horizontal ideal spring; (ii) constant 0.40 N push toward a centre line; (iii) mass hanging on an ideal spring, with $x$ measured from the hanging position.

> [!check]- Answer & Why  
> **(i) and (iii).** In both, the net force is proportional to the distance from equilibrium, so the whole trace scales and the sign change happens in the same step. In (ii) the force does not grow with distance, so the time grows by about 1.41 (the square root of 2).

> [!question] 3. Novel transfer  
> A 2 kg block is attached to a spring with $k = 8$ N/m on a frictionless table and released from rest at $x = 0.30$ m. (a) Find the initial acceleration. (b) Find $v$ and $x$ after the first $\Delta t = 0.1$ s step. (c) Without running the loop further, estimate the time to reach $x = 0$ and the peak speed, using the $A = 0.10$ table. Explain your reasoning.

> [!check]- Answer & Why  
> (a) $a = -kx/m = -(8)(0.30)/2 = -1.2$ m/s². (b) $v = -0.12$ m/s, and $x = 0.30 + (-0.12)(0.1) = 0.288$ m. (c) The acceleration rule is $a = -4x$, the same as before: doubling $m$ exactly cancels doubling $k$. So this trace is the $A = 0.10$ table multiplied by 3 (check: $3 \times 0.0960 = 0.288$ ✓). The time to the centre is therefore the same, about 0.73 s, and the peak speed is about $3 \times 0.20 = 0.60$ m/s.

> [!question] 4. Spiral link: drag versus restoring force  
> In the terminal-velocity loop (ch03.it06), $a$ was zero once the drag balanced the pull, and the object stayed that way. In the spring loop, $a$ is also zero at $x = 0$ while $v$ is nonzero. Why does the spring-mass not "settle" at that moment the way the falling object does? Also say which input of the $a$-line differs between the two loops.

> [!check]- Answer & Why  
> In the drag loop, $a$ depends on $v$. When $a = 0$, $v$ stays unchanged, so the balance persists and the object coasts at constant speed. In the spring loop, $a$ depends on $x$. At $x = 0$, $a = 0$ only for an instant, because the nonzero $v$ moves the block to $x \neq 0$ on the very next step, and a force reappears. That force opposes the motion and slows the block, then reverses it. The balance is momentary, not sustained, so nothing holds the block at the centre.

### Retention Anchors

**Lean primitives**

- Equilibrium: the position where the net force is zero. Measure $x$ from there.
- Restoring force: always points toward equilibrium and grows with distance, as $F = -kx$.
- Amplitude $A$: the largest distance from equilibrium. Period $T$: the time for one cycle (same place, same direction). Frequency $f = 1/T$ in Hz.

**Causal edges**

- $x \to F \to a \to v \to x$, a loop whose opposing sign makes the motion repeat.
- Force is zero at the centre, so $v$ stops changing there and sits at its peak.
- Force is proportional to $x$, so the whole trace scales and the period is independent of amplitude.

**Refuted misconceptions**

- "Fastest at the extremes": no. $v = 0$ at the turning points even though $|a|$ is largest there.
- "Bigger swing, longer period": no. A doubled swing takes the same time to reach the centre, because the force doubles too (valid only for a force proportional to $x$ and negligible damping).

**Next:** ch08.it02 offers a second way to see this same motion. Today we used only the force-and-loop view.

## Oscillation as the Shadow of Circular Motion

## Oscillation as the Shadow of Circular Motion

### Advance Organizer

**Where this fits.** Chapter 8 is about motion that goes back and forth. In ch08.it01 you met the restoring pattern: push an object away from equilibrium and a force pulls it back, so it swings through the middle, overshoots, and returns. This unit gives you a way to *draw* and *read* that motion, with no new force law and no calculus.

**Problem it solves.** In a cold scenario you may be told "a mass oscillates with amplitude $A$" and asked for its position, velocity, and acceleration at some instant. The method here lets you rebuild all three from geometry you already own.

**Three refreshers (one sentence each):**

- **ch01.it06:** An object moving at constant speed $v$ on a circle of radius $r$ still accelerates, toward the centre, with magnitude $v^2/r$.
- **ch06.it01:** An angle in radians is arc ÷ radius, and angular velocity $\omega=\Delta\theta/\Delta t$ is radians turned per second, so the rim moves at $v=r\omega$.
- **ch08.it01:** *Equilibrium* is the rest position, *amplitude* $A$ is the largest distance from it, and the restoring force points back toward it.

**New in this unit:** (1) cosine and sine of *any* angle as the shadows of a rotating arrow; (2) the formula $x=A\cos(\omega t+\varphi)$; (3) the phase relations between $x$, $v$, and $a$.

**Defaults used here (stated, not asked):** the arrow turns counterclockwise, angles are measured counterclockwise from the $+x$ axis, and the oscillator is a mass on a frictionless horizontal line. This unit takes $\omega$ as *given*. What sets $\omega$ for a real system is the next unit's job.

---

> [!question] Entry Prediction  
> A peg is fixed to the rim of a turntable (radius $A$) that spins counterclockwise at a *constant* rate. A lamp far above shines straight down, so the peg's shadow falls on a ruler laid along the turntable's $x$-axis through the centre. Commit to answers before reading on:
>
> 1. Does the shadow slide along the ruler at constant speed?
> 2. Where along the ruler is the shadow fastest? Where does it momentarily stop?

> [!check]- Answer & Why
>
> 1. **No.** The peg's speed is constant, but the shadow records only the *sideways part* of the peg's motion, and that part keeps changing.
> 2. **Fastest at the centre of the ruler:** the peg is passing the top or bottom of its circle, moving parallel to the ruler, so all of its motion is sideways. **Stopped at the two ends:** the peg is at the far left or right, moving straight along the lamp's rays, so none of its motion is sideways. The shadow slows, stops, and reverses. That is the look of back-and-forth motion, and you will make it exact below.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the lamp and the turntable

Watch the shadow over one full turn of the peg:

- Peg at far right → shadow at the right end, $+A$.
- Peg at the top → shadow at the centre, moving left.
- Peg at far left → shadow at the left end, $-A$.
- Peg at the bottom → shadow at the centre, moving right.
- Peg back at far right → one full cycle of the shadow.

One full turn of the peg equals one full back-and-forth of the shadow. The shadow is a mass oscillating on a line, and the peg is the "hidden" circular motion behind it.

#### Representational: arrow, angle, shadow

Replace the peg with an *arrow* of length $A$ from the centre $O$ to the peg. Its angle $\theta$ is measured counterclockwise from $+x$. The lamp's rays are vertical, so the shadow sits straight below the arrow tip, on the $x$-axis.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 205" width="100%" style="max-width:420px" fill="currentColor" font-size="11" role="img" aria-label="Reference arrow of length A at angle theta from the positive x axis; a dashed drop line lands on the x axis at x equals A cos theta">  
<title>Reference arrow and its shadow on the x axis (svg_diagram)</title>  
<circle cx="150" cy="110" r="80" fill="none" stroke="currentColor" stroke-opacity="0.35" />  
<line x1="30" y1="110" x2="330" y2="110" stroke="currentColor" stroke-opacity="0.6" />  
<line x1="150" y1="110" x2="201.4" y2="48.7" stroke="currentColor" stroke-width="2" marker-end="url(#ah1)" />  
<line x1="201.4" y1="48.7" x2="201.4" y2="110" stroke="currentColor" stroke-dasharray="4 3" />  
<circle cx="201.4" cy="110" r="4" />  
<path d="M175,110 A25,25 0 0 0 166.1,90.9" fill="none" stroke="currentColor" />  
<text x="181" y="102">θ</text>  
<text x="166" y="72" text-anchor="end">A</text>  
<text x="143" y="126" text-anchor="end">O</text>  
<text x="201.4" y="128" text-anchor="middle">shadow: x = A cos θ</text>  
<text x="326" y="104" text-anchor="end">+x</text>  
<text x="350" y="16" text-anchor="end">light shines straight down</text>  
</svg>

The shadow's position is the arrow's **signed horizontal component**, the same "signed components" idea you used for vectors. In vector language, $x=\vec{A}\cdot\hat{x}$, the projection of the arrow onto the $x$ direction. This *defines* $\cos\theta$ for **any** angle: it is the horizontal shadow of a length-1 arrow, and $\sin\theta$ is its vertical shadow.

---

For angles past $90^\circ$, build a right triangle against the nearest $x$-axis direction (similar triangles keep the ratios) and take the sign from where the arrow points.

| $\theta$ | arrow points | $\cos\theta$ (shadow on $x$) | $\sin\theta$ (shadow on $y$) |
| --- | --- | --- | --- |
| $0^\circ$ | right | $+1$ | $0$ |
| $30^\circ$ | up-right | $+0.866$ | $+0.5$ |
| $60^\circ$ | up-right | $+0.5$ | $+0.866$ |
| $90^\circ$ | up | $0$ | $+1$ |
| $120^\circ$ | up-left | $-0.5$ | $+0.866$ |
| $150^\circ$ | up-left | $-0.866$ | $+0.5$ |
| $180^\circ$ | left | $-1$ | $0$ |

For $120^\circ$, the triangle sits $60^\circ$ from the *left* axis, so the size is $\cos 60^\circ=0.5$ and the sign is negative.

#### Abstract: the rule

The arrow turns at constant $\omega$ (rad/s). Using *new = old + rate × Δt*, the angle at time $t$ is the starting angle plus $\omega t$:

$$
\theta=\omega t+\varphi\qquad\Longrightarrow\qquad x=A\cos(\omega t+\varphi)
$$

- **Phase** is the arrow's angle $\theta$ at a given instant.
- **Phase constant** $\varphi$ is the arrow's angle at $t=0$. It records *how the motion was started*.

**Dimension check:** $\omega t$ is (rad/s)(s) = rad, which is a pure angle, so the cosine gets a legitimate input. $A$ carries the metres.

---

#### Worked Example 1: position at an instant

**Problem.** $A=0.10\ \text{m}$, $\omega=2.0\ \text{rad/s}$, $\varphi=0$. Find $x$ at $t=1.0\ \text{s}$.

1. **Arrow angle.** $\theta=\omega t+\varphi=(2.0)(1.0)+0=2.0\ \text{rad}$. *Why:* the arrow turns at a steady rate from its start angle.
2. **Picture it in degrees.** One radian is $180^\circ/\pi\approx57.3^\circ$ (arc ÷ radius), so $\theta\approx114.6^\circ$. *Why:* past $90^\circ$ the arrow points up-left, so the shadow is left of centre and $x<0$.
3. **Size via reference triangle.** Angle from the left axis: $180^\circ-114.6^\circ=65.4^\circ$. Horizontal leg: $0.10\cos65.4^\circ=0.10(0.416)=0.0416\ \text{m}$.
4. **Attach the sign.** $x=-0.0416\ \text{m}\approx-4.2\ \text{cm}$.

**Check:** $|x|\le A$ ✓, and a calculator in radian mode gives $\cos(2.0)=-0.416$ ✓.

> [!question] Faded Example 1  
> Same oscillator ($A=0.10$ m, $\omega=2.0$ rad/s, $\varphi=0$). Step 1 is done for you: at $t=3.0$ s, $\theta=6.0$ rad. Finish it: (2) convert $\theta$ to degrees and say which way the arrow points, (3) find the reference angle and size, (4) give $x$ with its sign.

> [!check]- Answer & Why  
> (2) $6.0\times57.3^\circ\approx343.8^\circ$, which is just $16.2^\circ$ *short* of a full turn, so the arrow points right and slightly down. (3) The reference angle from the $+x$ axis is $360^\circ-343.8^\circ=16.2^\circ$, and $0.10\cos16.2^\circ=0.0960$ m. (4) The arrow points right, so $x=+0.096\ \text{m}$. The shadow is close to the right end, which makes sense: the arrow is nearly back at its starting direction.

---

### First-Principles Mechanism & Misconceptions

#### The velocity shadow

The mass's velocity is the *shadow of the tip's velocity*. The tip moves around the circle at speed $r\omega=A\omega$ (from ch06.it01), tangent to the circle, which means **perpendicular to the position arrow**. So the velocity arrow has length $A\omega$ and sits at angle $\theta+90^\circ$.

Turning an arrow by $90^\circ$ counterclockwise swaps its legs: the old vertical leg becomes the new horizontal leg, and the arrow now points left (for a first-quadrant start), so a minus sign appears. The horizontal shadow is therefore

$$
v=-A\omega\sin(\omega t+\varphi)
$$

#### The acceleration shadow

From ch01.it06, the tip accelerates toward the centre with magnitude $v^2/r=(A\omega)^2/A=A\omega^2$. "Toward the centre" is *opposite* to the position arrow, so this arrow sits at $\theta+180^\circ$, and its horizontal shadow is

$$
a=-A\omega^2\cos(\omega t+\varphi)
$$

But $A\cos(\omega t+\varphi)$ is exactly $x$. Therefore:

$$
\boxed{a=-\omega^2x}
$$

The acceleration is always opposite to the displacement and proportional to it. That is the restoring pattern from ch08.it01, now read straight off a circle.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 235" width="100%" style="max-width:420px" fill="currentColor" font-size="11" role="img" aria-label="Position, velocity and acceleration arrows at the tip of the rotating arrow, with their horizontal shadows drawn below the circle">  
<title>Three locked arrows and their shadows (svg_diagram)</title>  
<circle cx="150" cy="110" r="80" fill="none" stroke="currentColor" stroke-opacity="0.35" />  
<line x1="30" y1="110" x2="330" y2="110" stroke="currentColor" stroke-opacity="0.5" />  
<line x1="150" y1="110" x2="201.4" y2="48.7" stroke="currentColor" stroke-opacity="0.6" stroke-width="2" marker-end="url(#ah2)" />  
<line x1="201.4" y1="48.7" x2="166.9" y2="19.8" stroke="currentColor" stroke-width="2" marker-end="url(#ah2)" />  
<line x1="201.4" y1="48.7" x2="178.3" y2="76.3" stroke="currentColor" stroke-width="2" stroke-dasharray="5 3" marker-end="url(#ah2)" />  
<line x1="201.4" y1="48.7" x2="201.4" y2="224" stroke="currentColor" stroke-opacity="0.4" stroke-dasharray="2 3" />  
<circle cx="201.4" cy="110" r="4" />  
<line x1="201.4" y1="207" x2="166.9" y2="207" stroke="currentColor" stroke-width="2" marker-end="url(#ah2)" />  
<line x1="201.4" y1="224" x2="178.3" y2="224" stroke="currentColor" stroke-width="2" stroke-dasharray="5 3" marker-end="url(#ah2)" />  
<text x="162" y="17" text-anchor="end">v (tangent)</text>  
<text x="188" y="90">a (to centre)</text>  
<text x="158" y="94" text-anchor="end">A</text>  
<text x="208" y="126">x &gt; 0</text>  
<text x="212" y="210">shadow of v: points left</text>  
<text x="212" y="227">shadow of a: points left</text>  
</svg>

---

#### Phase relations and a full readout

The three arrows (position at $\theta$, velocity at $\theta+90^\circ$, acceleration at $\theta+180^\circ$) are **locked together** and rotate as one. Locked arrows keep fixed time offsets between their shadows. With $\varphi=0$ and counterclockwise turning:

| arrow angle $\theta=\omega t$ | $x$ | $v$ | $a$ |
| --- | --- | --- | --- |
| $0^\circ$ | $+A$ | $0$ | $-A\omega^2$ |
| $90^\circ$ | $0$ | $-A\omega$ | $0$ |
| $180^\circ$ | $-A$ | $0$ | $+A\omega^2$ |
| $270^\circ$ | $0$ | $+A\omega$ | $0$ |
| $360^\circ$ | $+A$ | $0$ | $-A\omega^2$ |

Read the table as phase relations:

- **$a$ is in antiphase with $x$** (half a turn apart): when $x$ is at its maximum, $a$ is at its most negative.
- **$v$ runs a quarter turn ahead of $x$:** $v$ is at its extreme when $x$ is passing through zero, and $v$ is zero when $x$ is at an extreme.

#### Worked Example 2: full readout

**Problem.** Same oscillator as Example 1 ($A=0.10$ m, $\omega=2.0$ rad/s, $\varphi=0$), at $t=1.0$ s. Find $v$ and $a$.

1. **Tip speed and tip acceleration.** $A\omega=0.20\ \text{m/s}$; $A\omega^2=0.10(4.0)=0.40\ \text{m/s}^2$. *Dimension check:* m·(rad/s) → m/s, m·(rad/s)² → m/s², since the radian is a ratio.
2. **Velocity arrow angle.** $114.6^\circ+90^\circ=204.6^\circ$, pointing left and slightly down.
3. **Velocity shadow.** Reference angle from the left axis: $24.6^\circ$. $v=-0.20\cos24.6^\circ=-0.182\ \text{m/s}$.
4. **Acceleration shadow via the rule.** $a=-\omega^2x=-(4.0)(-0.0416)=+0.166\ \text{m/s}^2$.
5. **Cross-check with geometry.** The acceleration arrow is at $294.6^\circ$, which is $65.4^\circ$ short of a full turn: $0.40\cos65.4^\circ=+0.166$ ✓.

**Sense check:** $x<0$ and $v<0$, so the mass is left of centre and still moving left, away from the centre. $a>0$ points back toward the centre, so the mass is slowing down. ✓

> [!question] Faded Example 2  
> $A=0.20$ m, $\omega=3.0$ rad/s, $\varphi=0$. At the instant the arrow is at $\theta=60^\circ$, find $x$, $v$, $a$. Start with the tip's speed and acceleration, then use shadows or $a=-\omega^2x$.

> [!check]- Answer & Why  
> Tip speed $A\omega=0.60$ m/s; tip acceleration $A\omega^2=1.8$ m/s². $x=0.20\cos60^\circ=+0.10$ m. $v=-0.60\sin60^\circ=-0.52$ m/s (moving left, toward the centre). $a=-\omega^2x=-(9.0)(0.10)=-0.90$ m/s², which also equals $-1.8\cos60^\circ$ ✓. The arrow is in the first quadrant, so $x>0$ with the shadow moving toward the centre, and $a$ pulls left too: the mass is *speeding up* as it heads toward the middle.

---

#### Misconception 1: "Zero velocity means zero force"

> [!question] Predict  
> At the instant the mass is momentarily at rest at its far right end ($v=0$), what is the net force on it: zero, small, or the largest it ever gets? Use the table above to decide.

> [!check]- Refute & Repair  
> **Refute.** The table shows $v=0$ exactly when $|a|=A\omega^2$ is **largest**. By $\Sigma F=ma$, the net force is largest there too; the spring is stretched the most, so it pulls the hardest. Meanwhile at the centre, $v$ is largest but $a=0$, so the net force is zero. **Repair.** Force tells you how velocity is *changing*, not what velocity *is* (the impetus fallacy treats force as something carried by the motion). At a turning point the velocity is zero *because* the large force has used up the outward motion and is about to reverse it.

#### Misconception 2: "The mass is really moving in a circle"

> [!question] Predict  
> A mass slides on a straight frictionless track attached to a spring. Is there a circle anywhere in the physical setup? What does the tip of the rotating arrow do that the mass cannot?

> [!check]- Refute & Repair  
> **Refute.** There is no circle. The mass moves on a *line*, with no sideways or vertical motion at all. The arrow's tip moves at constant speed $A\omega$; the mass's speed ranges from $0$ at the ends up to $A\omega$ at the centre. **Repair.** The circle is a *drawing tool*: the mass and the arrow's shadow obey the same equation, $x=A\cos(\omega t+\varphi)$. That is all they share.

---

#### Boundary conditions

A single sinusoid describes motion **only if**:

1. The restoring force is proportional to displacement and always points back to equilibrium.
2. Nothing drains or feeds energy (speed-dependent drag would shrink $A$ over time, so the fixed-$A$ formula would fail).
3. One steady oscillation is present, not a mixture of several.

---

### Contrasting Cases

| Case | Situation | $\varphi$ | $x(0)$ | $v(0)$ | $a(0)$ | Single sinusoid? |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Mass pulled to $+A$ and released from rest | $0^\circ$ | $+A$ | $0$ | $-A\omega^2$ | ✓ |
| 2 | Same mass at rest at equilibrium, struck so it moves right | $-90^\circ$ | $0$ | $+A\omega$ | $0$ | ✓ |
| 3 | Turntable peg starting at the top, shadow heading left | $+90^\circ$ | $0$ | $-A\omega$ | $0$ | ✓ |
| 4 (non-example) | Puck bouncing at constant speed between two walls | none | varies | $\pm$ constant | $0$ between walls, huge at walls | ✗ |

**What to notice.**

- Cases 1–3 differ **only in how they were started**, which means only in $\varphi$. The rest of the formula is the same.
- In Case 2: $x=A\cos(\omega t-90^\circ)=A\sin\omega t$, which starts at zero and rises ✓.
- Case 4 fails every test: its speed is constant, its acceleration is zero (not $-\omega^2x$), and it jolts at the walls. A back-and-forth path alone does not make motion sinusoidal; the *restoring pattern* does.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without notes, explain in three steps why the acceleration of the oscillating mass satisfies $a=-\omega^2x$, starting from an arrow of length $A$ turning at rate $\omega$.

> [!check]- Answer & Why  
> (1) The tip moves at speed $A\omega$ on a circle of radius $A$, so its acceleration points to the centre with magnitude $v^2/r=A\omega^2$. (2) "To the centre" is opposite to the position arrow, so its horizontal shadow is $-A\omega^2\cos\theta$. (3) Since $x=A\cos\theta$, this equals $-\omega^2x$. The minus sign comes from the acceleration arrow pointing opposite to the position arrow.

> [!question] 2. Discrimination  
> Which of these snapshots **cannot** occur in ideal simple harmonic motion?  
> (a) $x=+0.05$ m and $a=+3$ m/s²  
> (b) $x=0$, $v=-0.4$ m/s, $a=0$  
> (c) $x=+A$, $v=0$, $a=-A\omega^2$  
> Then: at which snapshot is the net force largest?

> [!check]- Answer & Why  
> **(a) cannot occur.** $a$ must have the *opposite* sign to $x$ ($a=-\omega^2x$). (b) is the centre crossing at full speed with zero force ✓. (c) is a turning point ✓. The net force is largest at (c), the turning point, because $|a|=\omega^2|x|$ is greatest at maximum displacement.

> [!question] 3. Novel transfer  
> A mass oscillates with $A=0.050$ m, $\omega=8.0$ rad/s, $\varphi=+90^\circ$. (i) Find its maximum speed and maximum acceleration. (ii) Which way is it moving at $t=0$? (iii) After the arrow has turned a further $30^\circ$ ($\theta=120^\circ$), find $x$, $v$, $a$ and the time elapsed.

> [!check]- Answer & Why  
> (i) $v_{\max}=A\omega=0.40$ m/s; $a_{\max}=A\omega^2=3.2$ m/s². (ii) At $\theta=90^\circ$: $x=0$, $v=-0.40$ m/s, so it moves toward $-x$ through the centre. (iii) $x=0.050\cos120^\circ=-0.025$ m; $v=-0.40\sin120^\circ=-0.35$ m/s; $a=-\omega^2x=-(64)(-0.025)=+1.6$ m/s² (check: $3.2\cos60^\circ=1.6$ ✓). The turn of $30^\circ=0.524$ rad takes $0.524/8.0=0.065$ s. The signs say: left of centre, moving left, with the acceleration pointing right, so the mass is slowing as it nears the left end.

> [!question] 4. Spiral link (ch00.it05, ch01.it06, ch06.it01)  
> For $A=0.050$ m and $\omega=8.0$ rad/s: (a) how long does the arrow take to turn $90^\circ$? (b) What is the tip's speed? (c) What is the tip's centripetal acceleration $v^2/r$, and does it equal $A\omega^2$? (d) Draw the reference triangle for a $150^\circ$ arrow and give $\cos150^\circ$ and $\sin150^\circ$.

> [!check]- Answer & Why  
> (a) $90^\circ=\pi/2=1.571$ rad, so $t=1.571/8.0=0.196$ s (radians ÷ rate). (b) $v=r\omega=0.050\times8.0=0.40$ m/s. (c) $v^2/r=0.16/0.050=3.2$ m/s², which equals $A\omega^2=0.050(64)=3.2$ ✓, because $(A\omega)^2/A$ simplifies to $A\omega^2$. (d) The triangle sits $30^\circ$ from the left axis: $\cos150^\circ=-0.866$ (left), $\sin150^\circ=+0.5$ (up).

> [!question] 5. Graph reading  
> An $x$–$t$ graph starts at $+A$ at $t=0$ and first crosses zero at a quarter of a cycle. At what instants (as fractions of a cycle) is $v$ most negative, and $a$ most positive?

> [!check]- Answer & Why  
> $v$ is most negative at the **quarter-cycle mark**, where $x$ crosses zero heading downward (arrow at $90^\circ$, $v=-A\omega$). $a$ is most positive at the **half-cycle mark**, where $x=-A$ (arrow at $180^\circ$, $a=-\omega^2(-A)=+A\omega^2$). This matches "$v$ runs a quarter turn ahead of $x$; $a$ is opposite to $x$".

---

### Retention Anchors

**Primitives**

- $\cos\theta$ and $\sin\theta$ for any angle are the horizontal and vertical shadows of a unit arrow.
- $x=A\cos(\omega t+\varphi)$: $\omega$ is the turning rate, $\varphi$ is the starting angle, $A$ is the arrow length.
- Three locked arrows: position at $\theta$, velocity ($A\omega$) at $\theta+90^\circ$, acceleration ($A\omega^2$) at $\theta+180^\circ$. Their shadows are $x$, $v$, $a$.

**Causal edges**

- Tip moves on a circle → tip accelerates inward → its shadow acceleration is opposite to the shadow position → $a=-\omega^2x$.
- $v$ is largest where $x=0$ and zero where $|x|$ is largest; $|a|$ is largest where $|x|$ is largest.

**Refuted misconceptions**

- "Zero velocity means zero force" is false: the restoring force is largest at the turning points.
- "The mass moves in a circle" is false: it moves on a line, and the circle is a construction.

**Boundary:** a single sinusoid describes only ideal restoring-force motion with no drag. **Next:** ch08.it03, where you ask what sets $\omega$ and how long one cycle takes.

## Deriving the Oscillation Period

## Deriving the Oscillation Period

### Advance Organizer

**Goal.** Start from a free-body diagram and work out how long one back-and-forth cycle takes, then predict what changing the mass or the spring does to that time.

**Two refreshers**

- **Weight and normal force:** you draw every force on the object and solve $\Sigma F = ma$, so a support force is *calculated* and is not automatically equal to $mg$.
- **Shadow of circular motion:** the shadow of an arrow turning at angular velocity $\omega$ moves as $x = A\cos(\omega t + \varphi)$, and its acceleration is always $a = -\omega^2 x$.

**When this procedure applies.** An object moves back and forth about an **equilibrium position** (where the net force is zero). When it is displaced, the net force points back and grows *in proportion* to the displacement. Such a system is called a **linear oscillator**.

**One word to know.** In $a = -400x$, the number multiplying $x$ (here $-400$, with units) is the **coefficient** of $x$. This unit is about finding that number.

> [!question] Entry Prediction  
> Two carts sit on frictionless tracks, each attached to an identical spring of stiffness $k = 200\ \text{N/m}$. Cart A has mass $0.50\ \text{kg}$ and cart B has mass $2.0\ \text{kg}$. Both are pulled $0.10\ \text{m}$ from rest position and released.
>
> Which cart takes longer per cycle? By what factor: the same, 2 times, or 4 times? Commit to an answer before opening.

> [!check]- Answer & Why  
> **Cart B takes 2 times as long.**
>
> At $0.10\ \text{m}$, both springs pull with the same $20\ \text{N}$. Cart B has 4 times the mass, so it has one quarter of the acceleration ($10$ instead of $40\ \text{m/s}^2$). This is true at every matching position.
>
> Why 2 and not 4? If you play a motion in slow motion, taking twice as long, every velocity is halved *and* takes twice as long to change. So every acceleration is divided by $2 \times 2 = 4$.
>
> **Misconception refuted:** "a heavier mass oscillates faster." The spring force does not grow with mass, but the inertia does.

---

### Conceptual Why + Worked Example

#### Part 1: A concrete cart

Take cart A: $m = 0.50\ \text{kg}$, $k = 200\ \text{N/m}$. Let $x$ be the displacement from equilibrium, positive to the right. Weight and normal force are vertical and cancel, so the only horizontal force is the spring's, $F = -kx$.

| Position $x$ (m) | Spring force $F = -kx$ (N) | Acceleration $a = F/m$ (m/s²) | $a \div x$ (s⁻²) |
| --- | --- | --- | --- |
| $+0.10$ | $-20$ | $-40$ | $-400$ |
| $+0.05$ | $-10$ | $-20$ | $-400$ |
| $-0.10$ | $+20$ | $+40$ | $-400$ |

The last column never changes. For this cart, at every position, $a = -400x$.

#### Why this fixes the period

You now have two statements about acceleration:

| Source | Statement |
| --- | --- |
| Forces (free-body diagram) | $a = -\dfrac{k}{m}\,x$ |
| Shadow of circular motion | $a = -\omega^2 x$ |

The shadow is allowed to *be* the cart's motion, for this reason. A starting position, a starting velocity and the rule $a = -(k/m)x$ fix every later step of the update loop, so only one motion is possible. A shadow can be given any starting position and velocity by choosing $A$ and $\varphi$. If its acceleration rule also matches, it is that one motion.

The rules match at every $x$ only if the coefficients are equal:

$$
\omega^2 = \frac{k}{m} \qquad\Rightarrow\qquad \omega = \sqrt{\frac{k}{m}}
$$

One cycle is one full turn of the arrow, which is $2\pi$ radians. Time equals angle divided by angular velocity:

$$
T = \frac{2\pi}{\omega} = 2\pi\sqrt{\frac{m}{k}}
$$

**For cart A:** $\omega = \sqrt{400} = 20\ \text{rad/s}$ and $T = 2\pi/20 = 0.31\ \text{s}$.

**Unit check:** $\dfrac{\text{N/m}}{\text{kg}} = \dfrac{\text{kg/s}^2}{\text{kg}} = \text{s}^{-2}$. The square root gives $\text{s}^{-1}$, so $T$ comes out in seconds.

#### Part 2: The same method on a hanging spring

A $0.40\ \text{kg}$ block hangs from a spring with $k = 100\ \text{N/m}$. Now gravity acts along the direction of motion. Does it change the period?

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 620 375" width="100%" font-family="sans-serif" font-size="13" fill="currentColor" role="img">  
<title>Hanging spring at natural length, at equilibrium, and displaced (svg_diagram)</title>  
<line x1="35" y1="30" x2="500" y2="30" stroke="currentColor" stroke-width="4" />  
<line x1="35" y1="130" x2="500" y2="130" stroke="currentColor" stroke-dasharray="5 4" opacity="0.6" />  
<line x1="180" y1="200" x2="510" y2="200" stroke="currentColor" stroke-dasharray="5 4" opacity="0.6" />  
<polyline fill="none" stroke="currentColor" stroke-width="2" points="80,30 80,40 90,45 70,55 90,65 70,75 90,85 70,95 90,105 70,115 80,120 80,130" />  
<polyline fill="none" stroke="currentColor" stroke-width="2" points="270,30 270,40 280,49 260,68 280,87 260,106 280,124 260,143 280,162 260,181 270,190 270,200" />  
<polyline fill="none" stroke="currentColor" stroke-width="2" points="450,30 450,40 460,52 440,77 460,102 440,127 460,152 440,177 460,202 440,227 450,240 450,250" />  
<rect x="55" y="130" width="50" height="34" fill="none" stroke="currentColor" stroke-width="2" />  
<rect x="245" y="200" width="50" height="34" fill="none" stroke="currentColor" stroke-width="2" />  
<rect x="425" y="250" width="50" height="34" fill="none" stroke="currentColor" stroke-width="2" />  
<line x1="120" y1="147" x2="120" y2="189" stroke="currentColor" stroke-width="2" />  
<polygon points="115,181 125,181 120,191" />  
<text x="127" y="188">mg</text>  
<line x1="310" y1="217" x2="310" y2="175" stroke="currentColor" stroke-width="2" />  
<polygon points="305,183 315,183 310,173" />  
<line x1="310" y1="217" x2="310" y2="259" stroke="currentColor" stroke-width="2" />  
<polygon points="305,251 315,251 310,261" />  
<text x="317" y="186">F spring</text>  
<text x="317" y="256">mg</text>  
<line x1="490" y1="267" x2="490" y2="195" stroke="currentColor" stroke-width="2" />  
<polygon points="485,203 495,203 490,193" />  
<line x1="490" y1="267" x2="490" y2="309" stroke="currentColor" stroke-width="2" />  
<polygon points="485,301 495,301 490,311" />  
<text x="497" y="232">F spring</text>  
<text x="497" y="306">mg</text>  
<path d="M214 130 H226 M220 130 V200 M214 200 H226" fill="none" stroke="currentColor" />  
<text x="212" y="169" text-anchor="end">s₀ = mg/k</text>  
<path d="M394 200 H406 M400 200 V250 M394 250 H406" fill="none" stroke="currentColor" />  
<text x="392" y="229" text-anchor="end">x</text>  
<text x="505" y="126">natural length</text>  
<text x="515" y="197">equilibrium</text>  
<text x="80" y="340" text-anchor="middle">A. spring unstretched</text>  
<text x="270" y="340" text-anchor="middle">B. forces balance</text>  
<text x="450" y="340" text-anchor="middle">C. displaced by x</text>  
<text x="310" y="366" text-anchor="middle">Hanging spring (svg_diagram): downward is positive</text>  
</svg>

**Step 1: Find equilibrium** (picture B). *Why:* this is the centre of the oscillation, so displacement should be measured from here. Let $s_0$ be the stretch from natural length at this point.

$$
mg - ks_0 = 0 \;\Rightarrow\; s_0 = \frac{(0.40)(9.8)}{100} = 0.039\ \text{m}
$$

**Step 2: Displace by $+x$ and write the net force** (picture C). *Why:* we need to see how the net force depends on $x$. The total stretch is now $s_0 + x$.

$$
\Sigma F = mg - k(s_0 + x) = \underbrace{(mg - ks_0)}_{=\,0} - kx = -kx
$$

**Step 3: Read off the coefficient.** *Why:* it equals $-\omega^2$.

$$
a = -\frac{k}{m}x = -250x \;\Rightarrow\; \omega = \sqrt{250} = 15.8\ \text{rad/s}
$$

**Step 4: Convert to period.**

$$
T = \frac{2\pi}{15.8} = 0.40\ \text{s}
$$

**Misconception refuted:** "hanging a spring vertically changes its period." Gravity cancelled in Step 2. It moves the centre of the motion down by $s_0$ but leaves the coefficient of $x$ alone. On the Moon, $s_0$ would be smaller and $T$ would still be $0.40\ \text{s}$.

#### The general rule: effective stiffness

Sometimes several forces act, or the force does not come from a single spring. Measure $x$ from equilibrium and simplify the net force. If it takes the form

$$
\Sigma F = -k_{\text{eff}}\,x \qquad (k_{\text{eff}} > 0)
$$

then $k_{\text{eff}}$ is the **effective stiffness**: the stiffness of the one spring that would behave the same way. On a graph of net force against position, it is the steepness of the downward-sloping line, just as $k$ was for a Hooke's law spring. Then

$$
\omega = \sqrt{\frac{k_{\text{eff}}}{m}}, \qquad T = 2\pi\sqrt{\frac{m}{k_{\text{eff}}}}
$$

```mermaid
flowchart TD
    A["Draw the free-body diagram"] --> B["Find equilibrium: net force = 0"]
    B --> C["Displace by +x from there"]
    C --> D["Simplify the net force"]
    D --> E{"Is it a negative constant times x?"}
    E -- "yes" --> F["That constant gives k_eff"]
    F --> G["omega = sqrt of k_eff / m, then T = 2 pi / omega"]
    E -- "no" --> H["This method does not apply"]
```

> [!question] Quick check  
> A $0.75\ \text{kg}$ puck has net force $F = 12 - 48X$ (in newtons), where $X$ is its distance in metres from a mark on the track. Where is its equilibrium, and what is its period?

> [!check]- Answer & Why  
> Equilibrium: $12 - 48X = 0$, so $X = 0.25\ \text{m}$.
>
> Let $x = X - 0.25$. Then $F = 12 - 48(x + 0.25) = -48x$, so $k_{\text{eff}} = 48\ \text{N/m}$.
>
> $\omega = \sqrt{48/0.75} = 8.0\ \text{rad/s}$ and $T = 2\pi/8.0 = 0.79\ \text{s}$.
>
> **Why:** the constant $12\ \text{N}$ only decides *where* the centre is. The part that changes with position decides the period.

---

### Faded Example

A $1.5\ \text{kg}$ cart sits between two walls on a frictionless track. A spring with $k_1 = 100\ \text{N/m}$ joins it to the left wall, and a spring with $k_2 = 50\ \text{N/m}$ joins it to the right wall. At equilibrium both springs are stretched, by $s_1$ and $s_2$. Take right as positive.

**Step 1 (done): Equilibrium.** The left spring pulls left and the right spring pulls right:

$$
\Sigma F = -k_1 s_1 + k_2 s_2 = 0
$$

**Step 2 (done): Displace the cart right by $x$.** The left stretch becomes $s_1 + x$. The right stretch becomes $s_2 - x$.

> [!question] Your turn  
> 3. Write $\Sigma F$ at displacement $x$ and simplify it.  
> 4. State $k_{\text{eff}}$.  
> 5. Find $\omega$ and $T$.  
> 6. Predict $T$ if the cart's mass is doubled.

> [!check]- Answer & Why  
> **3.** $\Sigma F = -k_1(s_1 + x) + k_2(s_2 - x) = (-k_1 s_1 + k_2 s_2) - (k_1 + k_2)x = -(k_1 + k_2)x$.  
> The bracket is zero because of Step 1.
>
> **4.** $k_{\text{eff}} = 150\ \text{N/m}$. The stiffnesses **add**, although the springs are on opposite sides. Moving right makes the left spring pull harder left *and* the right spring pull less to the right. Both changes push the net force leftward.
>
> **5.** $\omega = \sqrt{150/1.5} = 10\ \text{rad/s}$ and $T = 2\pi/10 = 0.63\ \text{s}$.
>
> **6.** $T$ grows by $\sqrt{2}$ to $0.89\ \text{s}$. It does not double, because $T$ depends on the square root of mass.
>
> **Common slip:** subtracting the stiffnesses because the forces point in opposite directions. What matters is which way each force *changes*.

---

### Boundary Conditions & Failure Modes

The method needs a net force that is **linear** in $x$: doubling the displacement must exactly double the restoring force.

#### Failure 1: The stiffness is not constant

Suppose a spring obeys $F = -100x - 10\,000x^3$ (newtons, with $x$ in metres).

| $x$ (m) | Size of force (N) | Force ÷ displacement (N/m) |
| --- | --- | --- |
| $0.01$ | $1.01$ | $101$ |
| $0.10$ | $20$ | $200$ |

There is no single coefficient, so there is no single $\omega$ from this method. Large swings are faster than small ones. For very small swings, $k_{\text{eff}} \approx 100\ \text{N/m}$ is a good approximation.

#### Failure 2: A contact or cord lets go

A block rests on a platform that a motor drives up and down with $\omega = 14\ \text{rad/s}$. Taking up as positive, $\Sigma F = ma$ gives

$$
N - mg = -m\omega^2 x \;\Rightarrow\; N = m(g - \omega^2 x)
$$

The normal force is not $mg$: it is smaller above the centre and larger below it. It reaches zero at $x = g/\omega^2 = 0.050\ \text{m}$. With a larger amplitude, the block leaves the platform and stops following it. A surface can push but cannot pull.

The same applies to an object hanging on an elastic cord. If the amplitude exceeds $s_0$, the cord goes slack and the force is no longer linear. So gravity does not affect the period *while the force stays linear*, but it does affect how large a swing can be before that fails.

#### Other limits

| Situation | What goes wrong |
| --- | --- |
| Friction or air drag | An extra force depends on the direction or speed of motion, and the swings shrink. A fixed $A$ no longer describes them. |
| Force pushes *away* from equilibrium | The coefficient has the wrong sign. The object runs away instead of oscillating. |
| Spring mass comparable to the object's mass | The spring's own inertia matters, so using only the object's $m$ gives too short a period. |

---

### Exit Check (Unassisted Problem & Transfer)

Work both on paper before opening the keys.

> [!question] Problem 1: Spring on a slope  
> A $0.80\ \text{kg}$ block sits on a frictionless $30^\circ$ slope. It is held by a spring with $k = 180\ \text{N/m}$ fixed at the top of the slope.
>
> (a) How far is the spring stretched at equilibrium?  
> (b) Starting from the free-body diagram, show what the net force is at displacement $x$, and find $T$.  
> (c) The slope is raised to $60^\circ$. What happens to the equilibrium stretch and to $T$?

> [!check]- Answer & Why  
> Take down-slope as positive. The forces along the slope are $mg\sin\theta$ (down) and the spring force (up). The normal force is perpendicular to the motion.
>
> **(a)** $mg\sin 30^\circ = ks_0$, so $s_0 = 3.92/180 = 0.022\ \text{m}$.
>
> **(b)** $\Sigma F = mg\sin\theta - k(s_0 + x) = -kx$. Then $\omega = \sqrt{180/0.80} = 15\ \text{rad/s}$ and $T = 2\pi/15 = 0.42\ \text{s}$.
>
> **(c)** The stretch rises to $0.038\ \text{m}$. $T$ is **unchanged**.
>
> **Why:** the along-slope part of gravity is constant along the path. A constant force shifts the centre and cancels out of the coefficient of $x$.

> [!question] Problem 2: Weighing an astronaut  
> In orbit, an astronaut and a bathroom scale float together. To measure mass, the astronaut is strapped into a chair that oscillates on a spring. The empty $22\ \text{kg}$ chair has a period of $0.90\ \text{s}$. With the astronaut in it, the period is $1.80\ \text{s}$.
>
> (a) Why does the bathroom scale fail?  
> (b) Why does the chair still work?  
> (c) Find the astronaut's mass.

> [!check]- Answer & Why  
> **(a)** A scale reads the normal force. The astronaut and scale are falling together, so they do not press on each other and $N = 0$.
>
> **(b)** The spring force depends on how far the spring is deformed, and inertia depends on mass. Neither needs gravity.
>
> **(c)** The spring is the same, so $T \propto \sqrt{m}$, which means $m \propto T^2$.
>
> $$
> \frac{m_{\text{total}}}{22} = \left(\frac{1.80}{0.90}\right)^2 = 4 \;\Rightarrow\; m_{\text{total}} = 88\ \text{kg}
> $$
>
> The astronaut's mass is $88 - 22 = 66\ \text{kg}$.
>
> **Why it matters:** you never needed $k$. Comparing two cases cancels what they share. NASA used this principle to measure body mass aboard the Skylab space station.

---

### Retention Anchors

**Decision triggers**

- "Period", "frequency" or "how long per cycle" for something moving about a rest point: find the coefficient of $x$.
- Constant forces such as weight along the motion: find the new equilibrium, then measure $x$ from it.

**Invariants**

- $a = -\omega^2 x$, so $\omega^2$ is the size of the coefficient of $x$.
- $\omega^2 = k_{\text{eff}}/m$ and $T = 2\pi/\omega$.
- More mass means a longer period. More stiffness means a shorter one. Both act through a square root: 4 times the mass doubles $T$, and 4 times the stiffness halves it.

**Error traps**

| Trap | Correction |
| --- | --- |
| Measuring $x$ from natural length | Measure from equilibrium, or constants will be left over. |
| "Heavier oscillates faster" | Same spring force, more inertia, so it is slower. |
| "Gravity changes a hanging spring's period" | It only moves the centre, as long as the force stays linear. |
| Writing $T = 2\pi\sqrt{k/m}$ | A stiffer spring must give a *shorter* $T$, so $k$ goes underneath. |
| Treating $\omega$ as cycles per second | $\omega$ is in rad/s. Cycles per second is $f = 1/T = \omega/2\pi$. |

## Energy in Oscillation

## Energy in Oscillation

### Advance Organizer

**Where you are.** Earlier in this chapter you described a block on a spring by its motion, $x = A\cos(\omega t+\varphi)$ with $\omega=\sqrt{k/m}$. This unit looks at the same motion through the **energy ledger**, a running account of where the system's energy is stored. The ledger answers "how fast is the block going *here*?" without needing the time at all.

**Two quick refreshers.**

- *ch04.it04:* An energy bar chart lists each stored form of energy at a snapshot. If nothing outside does work and nothing turns into heat, the bars add to the same total at every snapshot: $K_i+U_i=K_f+U_f$.
- *ch08.it03:* Matching $a=-(k/m)x$ with $a=-\omega^2x$ gave $\omega=\sqrt{k/m}$ and $T=2\pi/\omega$.

**Problems this unit solves.**

1. Find the speed at any position of a spring oscillation.
2. Audit a time-stepped simulation (the "new = old + rate × Δt" loop from ch00.it07) by checking whether its energy stays constant.

> [!question] Entry Prediction  
> A block on a frictionless horizontal spring is released from rest at $x=+A$. At the centre ($x=0$) it reaches its top speed, with kinetic energy $K_{max}$. When the block is only **halfway** to the centre ($x=A/2$), is its kinetic energy  
> (a) less than half of $K_{max}$, (b) exactly half, or (c) more than half?  
> Commit to one and a reason before opening the answer.

> [!check]- Answer & Why  
> **(c) more than half. The kinetic energy is $\tfrac34K_{max}$.** Spring energy $\tfrac12kx^2$ depends on the *square* of the stretch. At half the stretch, only $\tfrac14$ of the starting spring energy is still stored, so $\tfrac34$ has already become kinetic. The speed is then $\sqrt{3/4}\approx0.87$ of the top speed. Halfway in *position* is not halfway in *energy*. The model below shows exactly why.

### Concrete-to-Abstract Model

**Step 1: a concrete case.** A block of mass $m=0.50$ kg sits on a frictionless horizontal table, attached to a spring of stiffness $k=200$ N/m. You pull it to $x=+0.10$ m and release it from rest.

Choose the system as block plus spring. The table's normal force and Earth's pull are perpendicular to the motion, so they do zero work (work is the force component *parallel* to the displacement, times the displacement). There is no friction, so nothing becomes heat. The ledger has only two entries: kinetic energy $K=\tfrac12mv^2$ and spring energy $U=\tfrac12kx^2$.

A **turning point** is where the block momentarily stops and reverses direction. At the release point, $v=0$, so $K=0$ and all the energy is in the spring:

$$
E=\tfrac12kA^2=\tfrac12(200)(0.10)^2=1.00\ \text{J}
$$

Because nothing enters or leaves, $K+U$ must equal $1.00$ J at every snapshot (one block ≈ 0.1 J, rounded):

| Snapshot | $x$ (m) | $U=\tfrac12kx^2$ | $K=E-U$ | Bars (U / K) |
| --- | --- | --- | --- | --- |
| Release (turning point) | +0.10 | 1.00 J | 0 | `UUUUUUUUUU` / |
| Partway in | +0.06 | 0.36 J | 0.64 J | `UUUU` / `KKKKKK` |
| Centre | 0 | 0 | 1.00 J | / `KKKKKKKKKK` |
| Partway out | −0.06 | 0.36 J | 0.64 J | `UUUU` / `KKKKKK` |
| Far turning point | −0.10 | 1.00 J | 0 | `UUUUUUUUUU` / |

**Step 2: the structure.** In the picture below, the curve is $U(x)$. The flat dashed line is the constant total $E$. At any position, the gap between the curve and the line is $K$.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 400 262" role="img" font-family="sans-serif" font-size="12">  
<title>Energy versus position for a spring-block system (svg_diagram)</title>  
<line x1="28" y1="30" x2="28" y2="210" stroke="currentColor" stroke-width="1" />  
<line x1="28" y1="210" x2="370" y2="210" stroke="currentColor" stroke-width="1" />  
<text x="28" y="14" fill="currentColor">energy (J)</text>  
<text x="24" y="34" text-anchor="end" fill="currentColor">1.0</text>  
<text x="24" y="214" text-anchor="end" fill="currentColor">0</text>  
<line x1="40" y1="30" x2="360" y2="30" stroke="currentColor" stroke-width="1.5" stroke-dasharray="6 4" />  
<text x="360" y="22" text-anchor="end" fill="currentColor">E = ½kA² = 1.0 J (constant)</text>  
<path d="M40,30 Q200,390 360,30" fill="none" stroke="`#d9822b`" stroke-width="2.5" />  
<text x="62" y="120" fill="`#d9822b`">U = ½kx²</text>  
<line x1="296" y1="30" x2="296" y2="145" stroke="`#2a7de1`" stroke-width="4" />  
<line x1="296" y1="145" x2="296" y2="210" stroke="`#d9822b`" stroke-width="4" />  
<circle cx="296" cy="145" r="4" fill="currentColor" />  
<text x="288" y="90" text-anchor="end" fill="`#2a7de1`">K = 0.64 J</text>  
<text x="304" y="195" fill="`#d9822b`">U = 0.36 J</text>  
<text x="200" y="150" text-anchor="middle" fill="currentColor">centre: K = E, U = 0</text>  
<text x="40" y="228" text-anchor="middle" fill="currentColor">−A</text>  
<text x="200" y="228" text-anchor="middle" fill="currentColor">0</text>  
<text x="296" y="228" text-anchor="middle" fill="currentColor">+0.06</text>  
<text x="360" y="228" text-anchor="middle" fill="currentColor">+A</text>  
<text x="200" y="250" text-anchor="middle" fill="currentColor">position x (m)</text>  
</svg>

**Step 3: the invariant and the speed formula.** Since $K+U=\tfrac12kA^2$ always:

$$
\tfrac12mv^2+\tfrac12kx^2=\tfrac12kA^2\quad\Longrightarrow\quad v^2=\frac{k}{m}\,(A^2-x^2)
$$

Dimension check: $(\text{N/m})/\text{kg}\times\text{m}^2=\text{m}^2/\text{s}^2$, so $v$ has units of m/s. ✓

For the block at $x=0.06$ m: $v^2=\frac{200}{0.50}(0.0100-0.0036)=400(0.0064)=2.56$, so $v=1.6$ m/s. Check: $K=\tfrac12(0.50)(2.56)=0.64$ J ✓. The ledger gives only the **speed**. The direction comes from where the block is heading (inward after release, then reversing at each turning point).

**Cross-check with the cosine model.** With $\varphi=0$, $x=A\cos\omega t$ and $v=-A\omega\sin\omega t$. Using $m\omega^2=k$:

$$
K=\tfrac12kA^2\sin^2\omega t,\qquad U=\tfrac12kA^2\cos^2\omega t
$$

Since $\cos^2+\sin^2=1$ (Pythagorean theorem on the rotating arrow), $K+U=\tfrac12kA^2$ ✓. Each form peaks exactly when the other is zero. The block crosses the centre twice per period, so $K$ peaks twice per period.

### Worked → Faded Practice + Misconception Repair

**Worked Example: energy audit of a time-stepped spring.** Use the update rule from ch00.it07 with **old values** for both updates. Let $m=1$ kg, $k=1$ N/m, $\Delta t=0.5$ s, start at $x=1$ m, $v=0$. Each step does:

$$
a=-x_{old},\qquad x_{new}=x_{old}+v_{old}\Delta t,\qquad v_{new}=v_{old}+a\,\Delta t
$$

*Step A: set the ledger target.* $E_0=\tfrac12(1)(0)^2+\tfrac12(1)(1)^2=0.5$ J. A frictionless spring must stay at $0.5$ J forever.

*Step B: run the loop and record the energy each time.*

| $n$ | $x$ (m) | $v$ (m/s) | $E=\tfrac12v^2+\tfrac12x^2$ (J) | $E_n/E_{n-1}$ |
| --- | --- | --- | --- | --- |
| 0 | 1.000 | 0.000 | 0.500 |  |
| 1 | 1.000 | −0.500 | 0.625 | 1.25 |
| 2 | 0.750 | −1.000 | 0.781 | 1.25 |
| 3 | 0.250 | −1.375 | 0.977 | 1.25 |
| 4 | −0.4375 | −1.500 | 1.221 | 1.25 |

*Step C: read the audit.* The energy climbs by exactly the same factor each step, which means a rule is at work, not random rounding. Since no outside agent adds energy, the simulation is **wrong**, and the error is systematic.

*Step D: find the cause.* Use $(a+b)^2=a^2+2ab+b^2$. For $m=k=1$ the energy is $\tfrac12(x^2+v^2)$, and the new values are $x'=x+v\Delta t$, $v'=v-x\Delta t$:

$$
x'^2+v'^2=\big(x^2+2xv\Delta t+v^2\Delta t^2\big)+\big(v^2-2xv\Delta t+x^2\Delta t^2\big)=(x^2+v^2)(1+\Delta t^2)
$$

The cross terms $\pm2xv\Delta t$ cancel, but the leftover $\Delta t^2$ terms do not. With $\Delta t=0.5$, the factor is $1.25$ ✓. For a general spring the factor is $1+(k/m)\Delta t^2$.

*Step E: the geometry.* Treat $(x,v)$ as an arrow whose length squared is $2E$. The step moves the arrow's tip by $(v\Delta t,\,-x\Delta t)$. This is perpendicular to the arrow itself (dot product $xv\Delta t-vx\Delta t=0$). Stepping along a tangent always lands *outside* the circle, and the Pythagorean theorem gives the new length as $r\sqrt{1+\Delta t^2}$.

*Boundary.* A smaller $\Delta t$ slows the growth but never removes it. Covering 2 s takes 4 steps at $\Delta t=0.5$ (energy ×$1.25^4\approx2.44$) or 10 steps at $\Delta t=0.2$ (×$1.04^{10}\approx1.48$). A common repair is to update $v$ first and then use the *new* $v$ for the position. The energy then wobbles slightly instead of climbing without limit.

> [!question] Faded Step 1: audit one more run  
> Same spring ($m=k=1$), same start ($x=1$, $v=0$), but $\Delta t=0.2$ s. (i) Do one old-value step and compute $E_1$. (ii) Without computing a second step, predict $E_2$.

> [!check]- Answer & Why  
> (i) $a=-1$, so $x_1=1+0=1$ and $v_1=0+(-1)(0.2)=-0.2$. Then $E_1=\tfrac12(0.04)+\tfrac12(1)=0.52$ J. (ii) The factor per step is $1+\Delta t^2=1.04$, so $E_2=0.52\times1.04=0.5408$ J. Direct check: $x_2=1+(-0.2)(0.2)=0.96$, $v_2=-0.2-0.2=-0.4$, giving $E_2=0.08+0.4608=0.5408$ ✓. The prediction works because the cause (a step perpendicular to the radius) is the same every step.

> [!question] Faded Step 2: speed from the ledger  
> A block ($m=2.0$ kg) on a spring ($k=50$ N/m) is released from rest at $x=0.20$ m.  
> *Given:* $E=\tfrac12kA^2=\tfrac12(50)(0.20)^2=1.0$ J, and at $x=0.12$ m, $U=\tfrac12(50)(0.12)^2=0.36$ J.  
> *Your turn:* find $K$ and the speed at $x=0.12$ m.

> [!check]- Answer & Why  
> $K=E-U=1.0-0.36=0.64$ J. Then $\tfrac12(2.0)v^2=0.64$, so $v^2=0.64$ and $v=0.8$ m/s. Cross-check: $\omega=\sqrt{50/2}=5$ rad/s, and $v=\omega\sqrt{A^2-x^2}=5\sqrt{0.0400-0.0144}=5(0.16)=0.8$ m/s ✓. Subtracting the known spring energy from the fixed total is the whole method.

**Misconception 1: "Doubling the amplitude doubles the stored energy."** The energy is the area of the triangle under the force-stretch line $F=kx$, with base $A$ and height $kA$:

$$
E=\tfrac12\cdot A\cdot kA=\tfrac12kA^2
$$

Doubling $A$ doubles the base *and* the height, so the area grows by $2\times2=4$. With the block above, $A=0.10$ m stores $1.0$ J and $A=0.20$ m stores $4.0$ J. The extra $0.10$ m of stretch costs $3.0$ J, three times the first $0.10$ m, because the spring pushes back harder the further it is stretched. The top speed only doubles ($v_{max}=A\omega$), but kinetic energy goes as $v^2$, so it quadruples.

**Misconception 2: "At the centre the spring force is zero, so nothing is happening energetically."** Zero force means *zero spring energy* ($U=0$), not zero energy. At $x=0$ the entire $E$ is kinetic and the block moves fastest.

### Exit Check (Production & Transfer)

> [!question] Question 1 (production)  
> A block ($m=0.20$ kg) on a spring ($k=80$ N/m) is released from rest at $x=+0.15$ m on a frictionless table. Find (a) the total energy, (b) the speed at $x=+0.09$ m, (c) the top speed.

> [!check]- Answer & Why  
> (a) $E=\tfrac12(80)(0.15)^2=0.90$ J. (b) $U=\tfrac12(80)(0.09)^2=0.324$ J, so $K=0.576$ J, and $v^2=2(0.576)/0.20=5.76$, giving $v=2.4$ m/s. (c) At the centre $K=E$, so $v^2=2(0.90)/0.20=9$ and $v_{max}=3.0$ m/s. Check: $\omega=20$ rad/s gives $\omega\sqrt{0.0225-0.0081}=20(0.12)=2.4$ ✓ and $\omega A=3.0$ ✓. The total is fixed by the release point, and every other speed follows by subtraction.

> [!question] Question 2 (causal explanation, simulation)  
> A simulated spring has $m=1$ kg, $k=4$ N/m, starts at $x=0.5$ m, $v=0$, and uses old-value updates with $\Delta t=0.1$ s. (a) Compute $x_1$, $v_1$ and $E_1$ after one step, and compare with $E_0$. (b) In one or two sentences, explain why a real frictionless spring could never behave this way.

> [!check]- Answer & Why  
> (a) $E_0=\tfrac12(4)(0.5)^2=0.50$ J. Then $a=-4(0.5)=-2$ m/s², so $x_1=0.5+0=0.5$ m and $v_1=0+(-2)(0.1)=-0.2$ m/s. $E_1=\tfrac12(1)(0.04)+\tfrac12(4)(0.25)=0.52$ J, which is $E_0\times1.04$, matching $1+(k/m)\Delta t^2=1+4(0.01)$. (b) The system has no outside work and no friction, so $K+U$ must stay at $0.50$ J. The simulation gains energy because each step moves the state along a tangent that lies outside the constant-energy circle, so the energy audit exposes a flaw in the method, not in the physics.

> [!question] Question 3 (transfer: the damping boundary)  
> The original block ($m=0.50$ kg, $k=200$ N/m) is released from $x=+0.10$ m, but now the table has kinetic friction. It slides to the far side and stops momentarily at $x=-0.09$ m. (a) How much energy has left the spring-block ledger? (b) What constant friction force does this imply? (c) Why will the amplitude keep shrinking on later swings?

> [!check]- Answer & Why  
> (a) Start: $\tfrac12(200)(0.10)^2=1.00$ J. At the far turning point $v=0$, so only spring energy remains: $\tfrac12(200)(0.09)^2=0.81$ J. The missing $0.19$ J became thermal energy. (b) The sliding distance was $0.10+0.09=0.19$ m, and thermal energy $=f_k\times$ distance, so $f_k=0.19/0.19=1.0$ N. (c) Each pass converts more mechanical energy into heat, so $E$ falls, and since $E=\tfrac12kA^2$ the amplitude $A$ must fall too. The $K+U$ total is no longer constant, so the bar chart needs a third bar for thermal energy.

### Retention Anchors

**Core primitives**

- Energy ledger for a frictionless spring-block: $K=\tfrac12mv^2$, $U=\tfrac12kx^2$, and $K+U=E$.
- Total energy $E=\tfrac12kA^2$, set at a turning point where $v=0$.
- Speed at any position: $v=\sqrt{\tfrac{k}{m}(A^2-x^2)}=\omega\sqrt{A^2-x^2}$. The ledger gives speed only; direction comes from the motion.

**Causal edges**

- No outside work and no heat → $K+U$ is constant → $K$ and $U$ trade off, with each peaking when the other is zero.
- $U\propto x^2$ and $E\propto A^2$ → doubling $A$ quadruples the energy (the $F$–$x$ triangle scales in both base and height).
- Old-value updating steps along a tangent → each step lands outside the constant-energy circle → simulated energy grows by $1+(k/m)\Delta t^2$ per step.

**Boundary conditions**

- **Damping:** friction or drag moves energy to thermal; $E$ and amplitude decay, and the ledger needs a thermal bar.
- **Spring range:** $U=\tfrac12kx^2$ holds only while $F=-kx$ holds.
- **Vertical spring:** measure $x$ from the new equilibrium, and the same formulas apply with the effective stiffness.
- **Simulations:** a smaller $\Delta t$ reduces the energy drift but does not remove it. Use the energy check as an audit tool.

Next unit (ch08.it05): you will test where this spring-based model stops applying when the restoring effect comes from a different setup.

## Pendulums and the Small-Angle Boundary

## Pendulums and the Small-Angle Boundary

### Advance Organizer

**Where this fits.** In the last unit you found that a mass on a spring has the restoring force $F = -kx$. That leads to $a = -\omega^2 x$ and a period $T = 2\pi/\omega$ that does not depend on amplitude. Here you test whether the same machinery explains a **pendulum**: a small heavy object (the *bob*) hanging from a light string and swinging back and forth.

**The problem it solves.** A pendulum has no spring, and gravity pulls straight down, not along the swing. You need to find which part of gravity pushes the bob back toward the middle, and whether that push behaves like $-kx$.

**What you will meet (three new ideas):**

1. The tangential restoring force $mg\sin\theta$.
2. The approximation $\sin\theta \approx \theta$ for small angles measured in radians.
3. The period $T \approx 2\pi\sqrt{L/g}$.

**Prerequisite refreshers (one line each).**

- *Circular-motion dynamics:* an object moving on a circle has a net inward force equal to $mv^2/r$ along the radius, and any force component along the path changes its speed.
- *Angular kinematics:* an angle in radians is arc length divided by radius, so an arc of length $s$ on a circle of radius $L$ spans $\theta = s/L$.
- *Oscillation period:* if $a = -(\text{constant})\times x$, then the constant equals $\omega^2$ and $T = 2\pi/\omega$.

**Model boundary (used throughout).** The bob is a *point* (all its mass at one spot). The string is *light* (negligible mass) and *taut* (never slack). Air resistance is ignored.

---

> [!question] Entry Prediction  
> Commit to answers before reading on.  
> **(a)** Two pendulums have the same string length. One bob is 1 kg and the other is 3 kg. Both are released from the same small angle at the same instant. Which reaches the bottom first, or is it a tie?  
> **(b)** A pendulum released from a small angle swings with some period. If you instead release it from 90° (string horizontal), will the period be shorter, the same, or longer?
>
> > [!check]- Answer & Why  
> > **(a)** A tie. **(b)** Longer, by about 18%.  
> > Many people guess the heavy bob wins because it has "more pull." The heavy bob also has more inertia, and the two effects cancel exactly. You will see the cancellation on paper below. For (b), the spring result (period independent of amplitude) tempts you to say "the same." The pendulum only behaves like a spring for small swings, and 90° is not small.

---

### Intuition to Formalism (Concreteness Fading)

#### Stage 1: Concrete scenario

Hold a 1.00 m string with a small steel ball on the end. Pull the ball aside, so the string makes an angle $\theta$ with the vertical, and let go. The ball speeds up as it swings toward the bottom, passes through it, slows on the far side, and repeats.

Two forces act on the ball. Both are pushes or pulls from a named agent:

- **Weight** $mg$, pulled by Earth, straight down.
- **Tension** $T_s$, pulled by the string, along the string toward the pivot. (We write $T_s$ for tension so it is not confused with the period $T$.)

Why does the ball move *along the arc* and not straight down? The string cannot stretch, so the ball must stay on a circle of radius $L$. The string takes care of the part of gravity that points along it. Only the part of gravity *along the path* can change the ball's speed.

#### Stage 2: Representational diagram

The diagram shows the bob at 30° with weight split into two perpendicular parts. One part lies along the string, and the other lies along the path (the *tangent*, the direction the bob is moving at that instant).

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 340 260" role="img" aria-labelledby="pend-title" style="max-width:420px;width:100%;height:auto;font-family:sans-serif;font-size:12px">  
 <title id="pend-title">(svg_diagram) Free-body diagram of a pendulum bob at 30 degrees: tension along the string, weight split into a radial part mg cos theta and a tangential restoring part mg sin theta</title>  
 <g stroke="currentColor" fill="none" stroke-width="1.5" color="currentColor">  
 <line x1="120" y1="20" x2="180" y2="20" stroke-width="3" />  
 <line x1="150" y1="20" x2="225" y2="150" />  
 <line x1="150" y1="20" x2="150" y2="175" stroke-dasharray="4 4" />  
 <path d="M150,60 A40,40 0 0 1 170,55" />  
 <circle cx="225" cy="150" r="9" fill="currentColor" fill-opacity="0.25" />  
 <line x1="225" y1="150" x2="190" y2="89" marker-end="url(#arr)" />  
 <line x1="225" y1="150" x2="225" y2="230" marker-end="url(#arr)" />  
 <line x1="225" y1="150" x2="260" y2="210" stroke-dasharray="5 3" marker-end="url(#arr)" />  
 <line x1="225" y1="150" x2="190" y2="170" stroke-dasharray="5 3" marker-end="url(#arr)" />  
 </g>  
 <g fill="currentColor">  
 <text x="178" y="56">θ</text>  
 <text x="158" y="110">L</text>  
 <text x="150" y="85" dx="-60" dy="10">tension T_s</text>  
 <text x="232" y="228">weight mg</text>  
 <text x="266" y="214">mg cos θ</text>  
 <text x="100" y="188">mg sin θ</text>  
 <text x="100" y="202" font-size="11">(toward bottom)</text>  
 </g>  
</svg>

Because the weight arrow makes angle $\theta$ with the string line, you can read off the components with the same triangle used for a slope (spiral link to similar triangles, sine and cosine):

- **Along the string (outward):** $mg\cos\theta$.
- **Along the path, toward the bottom:** $mg\sin\theta$.

**Limit checks.** At $\theta = 0°$ (hanging at rest), $mg\sin 0° = 0$, so there is no sideways push at the bottom. At $\theta = 90°$ (string horizontal), $mg\sin 90° = mg$, so the whole weight acts along the path. Both match intuition.

#### Stage 3: Abstract rule

Choose the positive direction along the arc as the direction of increasing $\theta$ (to the right). The tangential component of weight always points back toward the bottom, opposite to the displacement. Writing $\Sigma F = ma$ along the tangent:

$$
m\,a_t = -mg\sin\theta
$$

The minus sign marks it as a **restoring force**. The string tension does not appear because it points along the string, perpendicular to the path.

---

### First-Principles Mechanism & Misconceptions

#### Worked Example 1: From the free-body diagram to the period

**Goal:** find the period of a pendulum of length $L$ and mass $m$ released from a small angle.

**Step 1: Write the tangential equation.** $m a_t = -mg\sin\theta$. *Why:* only the tangential component changes the bob's speed along its path.

**Step 2: Cancel the mass.** $a_t = -g\sin\theta$. *Why:* $m$ multiplies both sides. Gravity's pull and the bob's inertia are both proportional to $m$.

**Step 3: Express $\theta$ as arc length.** The bob's displacement along the arc from the bottom is $s = L\theta$, so $\theta = s/L$. *Why:* the radian is arc divided by radius, so we can measure the position in metres as before.

**Step 4: Replace $\sin\theta$ by $\theta$ (the small-angle step).** For small $\theta$ in radians, $\sin\theta \approx \theta$. Then

$$
a_t = -g\,\frac{s}{L} = -\frac{g}{L}\,s
$$

**Step 5: Match the oscillation pattern.** This has the form $a = -\omega^2 x$ with $x \to s$, so $\omega^2 = g/L$ and

$$
\boxed{T \approx 2\pi\sqrt{\frac{L}{g}}}
$$

**Step 6: Check dimensions.** $L/g$ has units m ÷ (m/s²) = s². The square root gives seconds, and $2\pi$ has no units. ✓

**Reading it as a spring.** Multiplying the Step 4 result by $m$ gives $F_t = -\dfrac{mg}{L}\,s$. So the pendulum behaves like a spring with *effective stiffness* $k_{\text{eff}} = mg/L$. Then $\omega = \sqrt{k_{\text{eff}}/m} = \sqrt{g/L}$, and the $m$ cancels again. The heavier bob has a stiffer "spring" and more inertia, in exactly equal proportion.

---

#### Why $\sin\theta \approx \theta$ works (and where it stops)

On a circle, the arc length for angle $\theta$ is $\theta$ (in radians, radius 1), while the straight vertical rise of the endpoint is $\sin\theta$. For a tiny angle, the arc and its straight-line shadow are almost the same length.

| Angle | $\theta$ (rad) | $\sin\theta$ | $\theta$ is too big by |
| --- | --- | --- | --- |
| 5° | 0.0873 | 0.0872 | about 0.13% |
| 30° | 0.5236 | 0.5000 | about 4.7% |
| 90° | 1.5708 | 1.0000 | about 57% |

When $\theta > \sin\theta$, the true restoring force $mg\sin\theta$ is *weaker* than the spring-like force $mg\theta$ would suggest. A weaker push means slower turnaround, so the true period is *longer* than $2\pi\sqrt{L/g}$.

These are established results from the exact pendulum solution, which this unit does not derive. The period is longer than the formula by roughly:

| Release angle | Period longer by |
| --- | --- |
| 5° | about 0.05% |
| 30° | about 1.7% |
| 90° | about 18% |

---

#### Worked Example 2: A number

A pendulum has $L = 0.50$ m and is released from 4°. Use $g = 9.8$ m/s².

1. $L/g = 0.50/9.8 = 0.0510$ s². *Why:* the formula needs this ratio first.
2. $\sqrt{0.0510} = 0.226$ s. *Why:* undo the square.
3. $T = 2\pi \times 0.226 \approx 1.42$ s. *Why:* the factor $2\pi$ converts $1/\omega$ into a full cycle.

4° is well inside the small-angle region, so the answer is trustworthy to better than 0.1%.

---

#### Faded Example 1 (you finish it)

A pendulum swings with $T = 3.0$ s at a small angle. Find $L$.

> [!question] Fill in the blanks  
> Rearrange $T = 2\pi\sqrt{L/g}$ for $L$. Then compute.  
> **Step A:** Divide by $2\pi$: $T/2\pi = \sqrt{L/g}$.  
> **Step B:** Square both sides: $L/g = (T/2\pi)^2$, so $L = g\,(T/2\pi)^2$.  
> **Step C:** Evaluate.
>
> > [!check]- Answer & Why  
> > $T/2\pi = 3.0/6.283 = 0.477$ s. Squared: $0.228$ s². Then $L = 9.8 \times 0.228 \approx 2.2$ m.  
> > Squaring undoes the square root, and the period is large because the string is long. This also fits the scaling rule: $T \propto \sqrt{L}$, so quadrupling $L$ would double $T$.

#### Faded Example 2 (more of it is yours)

> [!question] Same pendulum, on the Moon  
> A 1.00 m pendulum swings through a small angle where $g = 1.6$ m/s². Find $T$ and compare it with Earth's (about 2.01 s). Explain in one sentence why the answer goes the way it does.
>
> > [!check]- Answer & Why  
> > $T = 2\pi\sqrt{1.00/1.6} = 2\pi \times 0.791 \approx 4.97$ s, about 2.5 times the Earth value ($\sqrt{9.8/1.6} \approx 2.5$).  
> > Weaker gravity gives a weaker tangential restoring force ($mg\sin\theta$ is smaller), so the bob accelerates more slowly. The mass is the same on the Moon, so only $g$ changes the period.

---

#### Misconception 1: "A heavier bob swings faster"

> [!question] Predict  
> You hang a 3 kg and a 1 kg bob from identical strings, both released from the same small angle. Using only the equation $m\,a_t = -mg\sin\theta$, say what happens to the accelerations.
>
> > [!check]- Refute & Repair  
> > **Refute:** $m$ appears on both sides and cancels, so $a_t = -g\sin\theta$ for *every* bob. Both reach the bottom together.  
> > **Repair:** the heavier bob has a bigger restoring force *and* proportionally more inertia. (This is the same cancellation that makes light and heavy objects fall together.)  
> > **Honest nuance:** in a real room, a very light, bulky bob (a feather) is slowed more by air drag, which is not in our model. That is a boundary of the model, not an effect of mass in the pendulum equation.

#### Misconception 2: "The period formula holds at any amplitude"

> [!question] Predict  
> A pendulum is released from horizontal (90°). Does $T = 2\pi\sqrt{L/g}$ still work?
>
> > [!check]- Refute & Repair  
> > **Refute:** at 90°, $\sin\theta = 1$ but $\theta = 1.57$. The spring-like force overestimates the restoring force by 57%, and the true period is about 18% longer than the formula.  
> > **Repair:** treat the formula as a *small-swing* result. For the pendulum, amplitude independence is only approximate. A real spring ($F = -kx$ exactly) is amplitude-independent exactly, but a pendulum's $mg\sin\theta$ is only roughly linear in $\theta$.

---

#### Why tension doesn't set the period (radial equation)

Along the string, the bob moves on a circle, so the net inward force provides the centripetal acceleration:

$$
T_s - mg\cos\theta = \frac{mv^2}{L}
$$

Tension adjusts itself to whatever the circle demands, and it does no work along the path because it is perpendicular to it. The period comes from the tangential equation only.

---

### Contrasting Cases

| Case | Restoring force | Does $m$ matter? | Period formula | Valid? |
| --- | --- | --- | --- | --- |
| **A.** Spring-mass | $-kx$ (exact) | Yes: $T = 2\pi\sqrt{m/k}$ | exact at any amplitude | ✓ |
| **B.** Pendulum, 5° | $-mg\sin\theta \approx -(mg/L)s$ | No (cancels) | $2\pi\sqrt{L/g}$ | ✓ (error ≈ 0.05%) |
| **C.** Pendulum, 30° | same, approximation weaker | No | $2\pi\sqrt{L/g}$ | Usable (about 1.7% low) |
| **D.** Pendulum, 90° | $-mg\sin\theta$, far from linear | No | formula undershoots | ✗ about 18% low |
| **Non-example 1.** Bob on a string released *above* horizontal | the string can go slack; it cannot push | n/a | none of the above | ✗ |
| **Non-example 2.** A swinging metre stick (mass spread along its length) | torque, not a point-mass force | n/a | different formula | ✗ |

**What varies and what stays fixed.** In cases A and B the same pattern $a = -\omega^2 x$ appears, but the source of the stiffness differs. A spring supplies $k$ directly, so $m$ stays in the formula. In the pendulum, gravity supplies a stiffness $mg/L$ that is itself proportional to $m$, so $m$ drops out. D and the non-examples show where the point-bob, taut-string, small-swing model fails.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Starting from a labelled free-body diagram of a bob at angle $\theta$, explain in words and symbols why the period does not depend on the bob's mass, and name the step that limits the result to small swings.
>
> > [!check]- Answer & Why  
> > Forces: weight $mg$ (down) and tension (along the string). Weight's tangential component is $mg\sin\theta$ toward the bottom, so $m a_t = -mg\sin\theta$ and the mass cancels, giving $a_t = -g\sin\theta$. The limiting step is $\sin\theta \approx \theta$ (θ in radians), which turns it into $a_t = -(g/L)s$ and gives $\omega^2 = g/L$.  
> > Tension is perpendicular to the path and is not part of the tangential equation, so it plays no role in $T$.

> [!question] 2. Discrimination  
> Which of these can reasonably use $T \approx 2\pi\sqrt{L/g}$? (i) A 0.5 kg bob on a light string swinging through 3°. (ii) The same pendulum released from 80°. (iii) A 2 m rod of uniform mass swinging about one end. Explain each.
>
> > [!check]- Answer & Why  
> > Only (i). (ii) fails because 80° is far outside the region where $\sin\theta \approx \theta$, so the period is noticeably longer than predicted. (iii) fails the point-bob assumption: the mass is spread along the rod, and rotation about the pivot depends on how that mass is distributed.

> [!question] 3. Novel transfer  
> A student has a 2.0 m pendulum and pulls the bob sideways by 1.0 m horizontally (so $\sin\theta = 1.0/2.0$) before release. She measures a period of 2.89 s. The formula gives $2\pi\sqrt{2.0/9.8} = 2.84$ s. Does her measurement contradict the formula?
>
> > [!check]- Answer & Why  
> > No. $\sin\theta = 0.5$ means $\theta = 30°$, where the true period is about 1.7% longer than the formula: $2.84 \times 1.017 \approx 2.89$ s. The "disagreement" is the expected amplitude effect, so the measurement supports the model once you apply its boundary.

> [!question] 4. Spiral link (circular-motion dynamics)  
> A 2.0 kg bob on a 1.0 m string passes the lowest point at 2.0 m/s. Find the tension there, and say whether it equals $mg$.
>
> > [!check]- Answer & Why  
> > At the bottom, $\theta = 0$, so the radial equation is $T_s - mg = mv^2/L$. Then $T_s = 2.0(9.8) + 2.0(2.0)^2/1.0 = 19.6 + 8.0 = 27.6$ N.  
> > It does *not* equal $mg$ (19.6 N). The net force must point up, toward the centre of the circle, to bend the path. This is the same reasoning as the "normal force is not always $mg$" cases.

---

### Retention Anchors

**Lean primitives**

- Tangential force on the bob: $-mg\sin\theta$ (toward the bottom).
- Small angle (in radians): $\sin\theta \approx \theta$, with $s = L\theta$.
- Result: $a_t \approx -(g/L)s$, $\omega^2 = g/L$, $T \approx 2\pi\sqrt{L/g}$.

**Causal edges**

- String is perpendicular to the path → tension does not change speed, so it is absent from the tangential equation.
- Gravity and inertia are both proportional to $m$ → $m$ cancels → period independent of mass.
- Small swing → arc ≈ straight offset → force nearly proportional to displacement → spring-like oscillation.
- Larger swing → $mg\sin\theta$ weaker than $mg\theta$ → longer period (about 1.7% at 30°, 18% at 90°).

**Refuted misconceptions**

- "Heavier bob swings faster": false; $m$ cancels.
- "$T = 2\pi\sqrt{L/g}$ at any amplitude": false; a swing released at 90° takes about 18% longer.

**Boundary:** point bob, light taut string or rod, negligible air resistance, small swings.

## Cold-Scenario Synthesis

## Cold-Scenario Synthesis

### Advance Organizer

**Where you are.** This is the last unit of classical mechanics. You already have the tools: forces, energy, momentum, angular momentum and oscillations.

**The problem solved here.** A new problem does not announce which tool it needs. You will practise choosing a model, rebuilding its equations and checking your own answer.

**Refreshers**

- **Static equilibrium:** an object that stays at rest has zero net force ($\Sigma F=0$) and zero net torque, or turning effect ($\Sigma\tau=0$).
- **Massive pulleys:** $\Sigma\tau=I\alpha$, and the rope tensions on the two sides can differ, where $I$ measures resistance to spin change and $\alpha$ is angular acceleration.
- **Three ledgers:** energy, momentum and angular momentum each have their own condition for staying constant.
- **Oscillation energy:** with no friction, energy passes back and forth between motion and spring while the total stays fixed.
- **Pendulums:** the simple timing result relies on $\sin\theta\approx\theta$, which works only for small angles in radians.

> [!question] Entry Prediction  
> Two frictionless ramps each drop 2.5 m. One is straight and one is scoop-shaped. A block starts from rest at the top of each.
>
> Which is the same on both ramps: the **bottom speed**, the **travel time**, both or neither? Write down your reason.

> [!check]- Answer & Why  
> Only the **bottom speed** is necessarily the same. The height drop fixes how much gravitational energy becomes motion energy. The shape decides *when* the block gets fast. A steep start builds speed early, so the travel time can differ.

### Concrete-to-Abstract Model

#### Two look-alike problems

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 200" role="img">  
 <title>Straight ramp and curved ramp with equal height (svg_diagram)</title>  
 <g fill="none" stroke="#888" stroke-width="3">  
 <path d="M30,40 L220,150 L30,150 Z" />  
 <path d="M320,40 C330,125 390,150 510,150 L320,150 Z" />  
 </g>  
 <rect x="34" y="28" width="16" height="16" fill="`#e08a2e`" transform="rotate(30 42 36)" />  
 <rect x="320" y="26" width="16" height="16" fill="`#e08a2e`" />  
 <g fill="#888" font-family="sans-serif" font-size="14">  
 <text x="36" y="110">2.5 m</text>  
 <text x="150" y="143">30°</text>  
 <text x="326" y="110">2.5 m</text>  
 <text x="30" y="175">A: length 5.0 m. Find the TIME.</text>  
 <text x="320" y="175">B: curved. Find the bottom SPEED.</text>  
 <text x="30" y="195">(svg_diagram)</text>  
 </g>  
</svg>

**Ramp A needs forces, because time is asked.** The slope is constant, so the acceleration is constant.

- Along the ramp: $mg\sin30^\circ = ma$, so $a = 4.9\ \text{m/s}^2$.
- From rest, distance is the area under the speed–time graph: $L=\tfrac12 at^2$.
- So $t=\sqrt{2L/a}=\sqrt{10/4.9}\approx 1.43\ \text{s}$.

Perpendicular to the ramp there is no acceleration, so $N=mg\cos30^\circ$. Here $N$ is the surface's push at right angles to itself. For a 1.0 kg block it is 8.5 N, not the 9.8 N weight.

**Ramp B needs energy, because the slope keeps changing.** There is no single acceleration to use.

- The surface push is always at right angles to the motion, so it does no work.
- Gravity's stored energy becomes motion energy: $mgh=\tfrac12 mv^2$.
- So $v=\sqrt{2gh}=\sqrt{49}=7.0\ \text{m/s}$.

The energy equation contains no time. It cannot tell you how long the trip takes.

#### The choosing procedure

Three words first. The **system** is the set of objects you keep accounts for. A **snapshot** is one chosen instant. **External** means coming from outside the system.

```mermaid
flowchart TD
    S{"Is the scene inside our models?"}
    S -->|no| Z["Stop and name what is missing"]
    S -->|yes| A["Name the system, snapshots and unknown. Split into stages"]
    A --> B{"For this stage: brief hit, stick or burst?"}
    B -->|yes| C{"External impulse negligible?"}
    C -->|yes| D["Linear momentum. Add kinetic energy only if elastic"]
    C -->|no| E{"External angular impulse about some axis negligible?"}
    E -->|yes| F["Angular momentum about that axis"]
    E -->|no| X["The outside impulse must be known"]
    B -->|no| G{"What is asked or happening?"}
    G -->|"force, acceleration or time"| H["Net force = ma, net torque = I alpha"]
    G -->|"speed, height or stretch without time"| I["Energy ledger with work and heat"]
    G -->|"object stays at rest"| J["Net force = 0 and net torque = 0"]
    G -->|"back-and-forth timing"| K["Restoring force, then angular frequency"]
```

An **impulse** is force accumulated over time, and it changes momentum. An **angular impulse** is torque accumulated over time, and it changes angular momentum. A hit is **elastic** if the total motion energy is unchanged. A **restoring force** pushes back toward the resting position.

The diagram is a starting guide. Some questions need two tools in a row, such as energy for a speed and then forces for the push on a curved track.

**The invariant:** the unknown, and what stays constant during each stage, choose the model. The picture does not.

#### Rebuild, don't recall

Remember a small kit and derive the rest when you need it.

| Start from | You can rebuild |
| --- | --- |
| Velocity and acceleration as slopes, change as area | Motion with constant acceleration |
| $\Sigma F=ma$ and work $=F_{\parallel}\Delta x$ | Motion energy $\tfrac12mv^2$ |
| $\Sigma F=ma$ and equal, opposite interaction forces | Momentum conservation |
| $\Sigma\tau=I\alpha$ and $I=\Sigma mr^2$ | Angular momentum changes |
| $\Sigma F=ma$ and spring force $-kx$ | Oscillation timing |

You also need the force rules themselves: weight $mg$, spring force $-kx$, sliding friction $\mu_kN$ and the static friction limit $\mu_sN$.

**Sample rebuild (constant net force along a line).** Start with distance as average velocity times time:

$$
\Delta x=\frac{v_0+v}{2}\,t,\qquad t=\frac{v-v_0}{a}
$$

Substitute for $t$, then multiply both sides by $ma$:

$$
\Sigma F\,\Delta x=\tfrac12mv^2-\tfrac12mv_0^2
$$

The left side is net work. The right side is the change in motion energy.

#### Audit every answer: ULSS

Apply it to Ramp A's result, $t=\sqrt{2L/(g\sin\theta)}$.

| Check | Question | Ramp A |
| --- | --- | --- |
| **Units** | Do they match the unknown? | $\sqrt{\text{m}/(\text{m/s}^2)}=\text{s}$ |
| **Limits** | Do extreme cases behave? | Flat ramp: time grows without limit. Vertical: free fall |
| **Signs** | Does direction make sense? | Time is positive |
| **Size** | Is it believable? | 5 m at an average 3.5 m/s takes about 1.4 s |

Passing an audit does not prove an answer right. Failing one tells you something is wrong.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: slide, stick, squash

A 1.0 kg block slides from rest down a frictionless curved ramp of height 2.5 m. On the flat, frictionless floor it hits and sticks to a resting 1.0 kg block. That block is attached to a relaxed, light spring fixed to a wall, with $k=200$ N/m.

**Find** the greatest compression and the time from impact to reach it.

**Plan.** There are three stages: slide, hit, squash. Each gets its own justification.

**Stage 1: slide.** Take the block and Earth as the system. There is no friction and no time is asked, so use energy.

$$
m_1gh=\tfrac12m_1v^2\quad\Rightarrow\quad v=7.0\ \text{m/s}
$$

**Stage 2: hit.** Take both blocks. The hit is so brief that the spring barely compresses, so its impulse is negligible. Sticking creates heat and dents, so use momentum, not motion energy.

$$
m_1v=(m_1+m_2)V\quad\Rightarrow\quad V=3.5\ \text{m/s}
$$

**Stage 3: squash.** Take the blocks and spring. Now no energy leaves, so motion energy becomes spring energy. Call the greatest compression $A$, the amplitude.

$$
\tfrac12(2.0)(3.5)^2=\tfrac12(200)A^2\quad\Rightarrow\quad A=0.35\ \text{m}
$$

**Timing.** Energy has no clock, so return to force: $-kx=Ma$, with $M=2.0$ kg. This gives $a=-(k/M)x$. Matching $a=-\omega^2x$ gives $\omega=\sqrt{k/M}=10$ rad/s. Here $\omega$ is the angular frequency, the rate at which the oscillation's cycle angle advances.

Going from the relaxed point to greatest compression is one quarter cycle:

$$
t=\frac{\pi/2}{\omega}\approx0.157\ \text{s}
$$

**Audit.** $A=V\sqrt{M/k}$ has units of metres. A stiffer spring gives less compression. Both results are positive, and 35 cm is believable for this speed and mass.

**The tempting shortcut.** Writing $m_1gh=\tfrac12kA^2$ gives 0.49 m, which is too large. It skips the sticking hit, where 24.5 J of motion energy drops to 12.25 J. The other half becomes heat and deformation.

#### Faded example: the heavy pulley

A string wraps around a pulley and holds a hanging 2.0 kg block. The pulley has mass 3.0 kg, all at its rim (outer edge). Its axle is frictionless and the string does not slip. The block falls 1.96 m from rest.

Given setup, with down positive for the block and $R$ the pulley radius:

- Block: $mg-T=ma$
- Pulley: $TR=I\alpha$
- Link: $a=R\alpha$

> [!question] Finish it  
> Rebuild $I$. Then find $a$, the string tension $T$ and the fall time. Check the result with a second method.

> [!check]- Answer & Why  
> All the pulley mass $M$ is at distance $R$, so $I=\Sigma mr^2=MR^2$.
>
> The pulley equation becomes $TR=MR^2(a/R)$, so $T=Ma$. Adding this to the block equation gives:
>
> $$
> a=\frac{mg}{m+M}=3.92\ \text{m/s}^2,\qquad T=Ma\approx11.8\ \text{N}
> $$
>
> From $1.96=\tfrac12at^2$, we get $t=1.00$ s and $v=3.92$ m/s.
>
> **Energy check:** $mgh\approx38.4$ J. The block's $\tfrac12mv^2$ plus the pulley's $\tfrac12I\omega^2=\tfrac12Mv^2$ also totals 38.4 J.
>
> **Why $T$ is less than 19.6 N:** the block accelerates downward, so the upward pull must be smaller than its weight. A massless pulley would give $a=g$ and $T=0$.

#### Misconception repair

**"It's a ramp, so I use the ramp method."** There is no single ramp method. Ramp A asked for time and had constant acceleration, so forces worked. Ramp B asked for speed on a changing slope, so energy worked.

**"A moving block carries a forward force."** This is the *impetus fallacy*. Test it on a block sliding *up* a frictionless ramp after release. The only forces are Earth's pull and the ramp's push. No agent pushes it up the slope. It keeps moving because it already has velocity, while gravity's along-slope part reduces that velocity.

### Exit Check (Production & Transfer)

Use blank paper and no formula sheet.

> [!question] 1. The struck pendulum  
> A light rod 1.0 m long hangs from a frictionless pivot, with a 1.0 kg ball at its bottom end. A 1.0 kg lump of clay moving horizontally at 7.0 m/s hits the rod **halfway down** and sticks. Treat the ball and clay as points and ignore the rod's mass.
>
> 1. Which law applies during the hit? Explain why linear momentum does or does not work.
> 2. Find the greatest swing angle.
> 3. Later, friction has reduced the swinging to a tiny amount. Find its period.
> 4. Would that period be accurate for the first swing?
>
> Audit your answers.

> [!check]- Answer & Why  
> **1. Angular momentum about the pivot.** The pivot can deliver a sideways impulse, so the linear momentum of rod, ball and clay need not stay constant. That force acts *at* the pivot, so it has no lever arm and no torque there. Gravity also has no torque while the rod hangs vertically.
>
> $$
> I=(1.0)(1.0)^2+(1.0)(0.5)^2=1.25\ \text{kg·m}^2
> $$
>
>
>
> $$
> mur=I\omega\quad\Rightarrow\quad(1.0)(7.0)(0.5)=1.25\,\omega\quad\Rightarrow\quad\omega=2.8\ \text{rad/s}
> $$
>
> Linear momentum falls from 7.0 to 4.2 kg·m/s, which shows that the pivot did push.
>
> **2. Energy, after the hit.** The ball rises $1.0(1-\cos\theta)$ and the clay rises $0.5(1-\cos\theta)$.
>
> $$
> \tfrac12(1.25)(2.8)^2=(9.8)(1.0+0.5)(1-\cos\theta)
> $$
>
> This gives $\cos\theta=2/3$, so $\theta\approx48^\circ$. Energy is valid here because the sticking is over and the pivot is frictionless.
>
> **3. Restoring torque.** $-14.7\sin\theta=1.25\,\alpha$. For small angles, $\alpha\approx-11.76\,\theta$. Matching this to $\alpha=-\Omega^2\theta$ gives $\Omega=3.43$ rad/s, where $\Omega$ is the oscillation's angular frequency. The period is $2\pi/\Omega\approx1.83$ s.
>
> **4. Not fully.** At $48^\circ$, or 0.84 rad, $\sin\theta$ is noticeably smaller than $\theta$. The restoring torque is weaker than the approximation assumes, so the true period is somewhat longer.
>
> **Audit:** a faster lump would swing higher, as expected. The hit loses most of the motion energy (24.5 J to 4.9 J), so a start-to-finish energy equation would fail.

> [!question] 2. Is it in scope?  
> Which of these can you solve with this course's models? Say why.
>
> - (a) The average force on a puck, given its mass, velocity change and contact time.
> - (b) The flow pattern of water swirling down a drain.
> - (c) The momentum of a particle at 90% of light speed.
> - (d) How a car's metal crumples during a crash.
> - (e) The behaviour of an electron inside an atom.

> [!check]- Answer & Why  
> **Only (a).** Impulse equals change in momentum, so average force is that change divided by contact time.
>
> - (b) is **fluid flow**: neighbouring parts of a liquid move differently and interact continuously.
> - (c) is **relativistic**, meaning near light speed, where $p=mv$ is no longer accurate.
> - (d) involves **strong deformation**. Momentum can relate speeds before and after a crash, but it cannot predict the crumpled shape.
> - (e) is **quantum**, the physics of very small systems, where a particle following one definite path is not an adequate model.

### Retention Anchors

**Core primitives**

- System, snapshots, stages and unknown.
- Force rules, $\Sigma F=ma$, $\Sigma\tau=I\alpha$ and equal, opposite interactions.
- Energy, momentum and angular momentum ledgers.

**Causal edges**

- Net force changes momentum.
- Net torque changes angular momentum.
- Work and other energy transfers across the system boundary change its total energy.
- A restoring force proportional to displacement produces sinusoidal (sine-shaped) oscillation.

**Boundary conditions**

- Constant-acceleration relations need constant acceleration.
- Each conservation law needs its own condition, checked for each stage.
- The small-angle pendulum result needs small swings.
- Fluid flow, strong deformation, near-light speeds and quantum systems need other models.

**Final habit:** choose, justify, rebuild, solve, audit.

## Chapter 8 Synthesis: Oscillations and Cold-Scenario Synthesis

### Cross-Unit Mental Model Map

**Start with one picture.** A lump of clay hits a block on a spring and sticks, and the block then swings back and forth. The hit and the swing are two different **stages**, so each needs its own rule.

**Check these words before you continue:**

- **Equilibrium:** the position where the net force is zero.
- **Amplitude ($A$):** the largest distance from equilibrium.
- **Period ($T$):** the time for one full cycle.
- **Angular frequency ($\omega$):** the turning rate of the matching circle, in rad/s, with $T = 2\pi/\omega$.
- **Stiffness ($k$):** the restoring force per metre of displacement.
- **Ledger:** a before-and-after account of momentum, angular momentum or energy.

```mermaid
flowchart TD
    A["Cold scenario: choose system, snapshots, stages, unknown"] --> B{"What happens in this stage?"}
    B -->|"Brief hit or sticking"| C["Momentum or angular momentum ledger<br/>(check its condition)"]
    B -->|"Back-and-forth motion"| D["Find equilibrium<br/>measure x from there"]
    D --> E["Restoring force proportional to displacement<br/>F = -kx"]
    P["Pendulum: tangential force -mg sin θ"] -->|"small angles only"| E
    E --> F["ΣF = ma gives a = -ω²x"]
    F --> G["Circle shadow<br/>x = A cos(ωt + φ)"]
    F --> H["Timing<br/>ω² = k/m, T = 2π/ω"]
    E --> I["Energy ledger<br/>K + U = ½kA²"]
    C -->|"gives the starting speed"| I
    I --> J["Amplitude, and speed at any x"]
    J --> G
    H --> G
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure mode |
| --- | --- | --- | --- |
| **Momentum** vs **mechanical energy** ledger | A brief hit has negligible outside impulse (force × time) | No energy turns into heat or deformation, and no unaccounted outside work is done | Using energy across a sticking hit |
| **Linear** vs **angular** momentum | Outside forces give negligible impulse along a line | Outside torques give negligible angular impulse about an axis | Conserving a quantity without checking the axis or direction |
| **Energy** vs **$x(t)$** | You want speed at a *position* | You want position or direction at a *time* | Expecting energy to give the sign of $v$ or the time |
| **Maximum speed** vs **maximum acceleration** | At equilibrium: $v_{max}=\omega A$ | At turning points: $a_{max}=\omega^2 A$ | Saying "it stops, so the force is zero" |
| **$\omega$** vs **$f$** | You are working inside $\cos(\omega t+\varphi)$ | You are counting cycles per second: $f=\omega/2\pi$ | Using rad/s as if it were Hz |
| **Spring** vs **pendulum** period | $T=2\pi\sqrt{m/k}$: depends on mass and stiffness | $T\approx 2\pi\sqrt{L/g}$: depends on length and gravity | Putting bob mass into the pendulum period |
| **Energy** vs **small-angle formula** for a pendulum | Any release angle, for speed (with negligible drag) | Small swings, for period | Assuming both have the same angle limit |
| **Natural length** vs **equilibrium** | Finding the spring's actual stretch | Measuring $x$ for the oscillation | Leftover constant force in $a=-\omega^2x$ |

### Interleaved Practice Set

Try each problem before opening its answer. For each stage, say **which rule you chose and why** before calculating.

> [!question] Problem 1: Clay and block  
> A 0.50 kg block rests at equilibrium on a frictionless table, attached to a spring with $k = 60$ N/m. A 0.10 kg clay lump moving at 6.0 m/s along the spring's line hits the block and sticks. Find the amplitude, the period, and the time until the block first stops.

> [!check]- Answer & Why  
> **Stage 1, the hit (momentum).** The hit is brief, so the spring has almost no time to push.
>
> $$
> (0.10)(6.0) = (0.60)V \quad\Rightarrow\quad V = 1.0 \text{ m/s}
> $$
>
> **Stage 2, the swing (energy and timing).** The table is frictionless.
>
> $$
> \omega=\sqrt{60/0.60}=10 \text{ rad/s}
> $$
>
> The hit happens at equilibrium, so $V$ is the maximum speed.
>
> $$
> A = V/\omega = 0.10 \text{ m}, \qquad T = 2\pi/10 \approx 0.63 \text{ s}
> $$
>
> The first stop is a quarter cycle later: $T/4 \approx 0.16$ s.
>
> **Audit.** Kinetic energy falls from 1.8 J to 0.30 J during the hit. Setting 1.8 J equal to $\tfrac12kA^2$ would give about 0.24 m, which is too large.
>
> **If stuck:** separate "during the hit" from "after the hit".

> [!question] Problem 2: Hanging spring and a matching pendulum  
> A 0.40 kg mass hangs at rest from a light spring, stretching it 0.10 m. You pull it down another 0.030 m and release it. Use $g = 9.8$ m/s². Assume no damping and that the spring obeys $F=-kx$ in both stretch and compression.
>
> 1. Find the period, maximum speed and maximum acceleration.
> 2. What length of simple pendulum has the same period for small swings?
> 3. Both are taken to the Moon ($g = 1.6$ m/s²). What happens to each period?

> [!check]- Answer & Why  
> **Static stage (force balance).**
>
> $$
> k(0.10)=(0.40)(9.8) \quad\Rightarrow\quad k = 39.2 \text{ N/m}
> $$
>
> **Motion about the new equilibrium.** Here $A = 0.030$ m and $\omega^2 = k/m = 98$ s⁻².
>
> 1. $T = 2\pi/\sqrt{98} \approx 0.63$ s, $v_{max}=\omega A \approx 0.30$ m/s, and $a_{max}=\omega^2A \approx 2.9$ m/s².
> 2. $g/L = 98$, so $L = 0.10$ m. This equals the static stretch because both $k/m$ and $g/L$ equal $g/0.10$ here.
> 3. The spring period stays about 0.63 s because $m$ and $k$ are unchanged. The pendulum period becomes $\sqrt{9.8/1.6}\approx 2.5$ times longer, about 1.57 s.
>
> **Why.** Gravity moves the spring's centre but does not set its period. Gravity *is* the pendulum's restoring effect.
>
> **If stuck:** draw the forces at rest first, then displace the mass.

> [!question] Problem 3: Read the equation  
> A 2.0 kg block on a frictionless spring moves as $x = 0.20\cos(5t)$, with $x$ in metres and $t$ in seconds. When does it first reach $x = +0.10$ m? What is its velocity there, and how is the energy split?

> [!check]- Answer & Why  
> **Time (circle shadow).** $\cos(5t)=0.5$, so $5t=\pi/3$ and $t\approx 0.21$ s.
>
> **Speed (energy).**
>
> $$
> v_{\text{speed}}=\omega\sqrt{A^2-x^2}=5\sqrt{0.20^2-0.10^2}\approx 0.87 \text{ m/s}
> $$
>
> It started at $+0.20$ m and is heading toward the centre, so $v \approx -0.87$ m/s.
>
> **Energy.** $k=m\omega^2=50$ N/m and $E=\tfrac12kA^2=1.0$ J. At this point $U=0.25$ J and $K=0.75$ J.
>
> **Trap.** Half the distance does not mean one eighth of a period. The time here is $T/6$ because the speed changes along the way.
>
> **If stuck:** sketch the arrow on its circle at $60^\circ$.

> [!question] Problem 4: A large swing  
> A small bob on a light 1.0 m string is released from rest at $60^\circ$. Ignore drag and use $g = 9.8$ m/s². Find the speed and string tension at the bottom. Can you use $T=2\pi\sqrt{L/g}$ for the period?

> [!check]- Answer & Why  
> **Speed (energy, valid at this large angle).** The drop in height is $h=L(1-\cos60^\circ)=0.50$ m.
>
> $$
> v=\sqrt{2gh}\approx 3.1 \text{ m/s}
> $$
>
> **Tension (net force toward the pivot).** At the bottom the bob is moving on a circle.
>
> $$
> F_T - mg = \frac{mv^2}{L} \quad\Rightarrow\quad F_T = 2mg
> $$
>
> **Period.** The formula gives about 2.01 s, but this is only a small-angle estimate. At $60^\circ$ the ideal pendulum's period is about 7% longer, roughly 2.15 s.
>
> **Why.** The energy ledger never used $\sin\theta\approx\theta$. The period formula did.
>
> **If stuck:** ask which approximation each equation depends on.

### Novel Transfer Challenge

This uses a new setup, a **torsion pendulum**: a disc hanging from a wire that twists back and forth. You need torque (turning effect), rotational inertia $I$ (resistance to changes in spin) and $\Sigma\tau=I\alpha$. If any of these is shaky, review it first.

> [!question] The twisting disc and the dropped ring  
> A horizontal disc ($I=0.020$ kg·m²) hangs from a vertical wire. Twisting it by angle $\theta$ produces a restoring torque $\tau=-\kappa\theta$, where $\kappa = 0.50$ N·m/rad is the wire's twisting stiffness. It oscillates with angular amplitude 0.40 rad and no damping.
>
> A non-spinning ring ($I=0.060$ kg·m²) is lowered until it barely clears the disc, then dropped centrally onto it. It sticks quickly.
>
> Find the new period and amplitude if the drop happens:
>
> - **Case A:** as the disc passes through equilibrium
> - **Case B:** when the disc is momentarily at a turning point
>
> *Hint: which spring-block quantities do $\theta$, $I$ and $\kappa$ resemble?*

> [!check]- Answer & Why  
> **Map the pattern.** $x\to\theta$, $m\to I$, $k\to\kappa$. So $\omega=\sqrt{\kappa/I}$.
>
|  | Before | After |
| --- | --- | --- |
| $I$ (kg·m²) | 0.020 | 0.080 |
| $\omega$ (rad/s) | 5.0 | 2.5 |
| $T$ (s) | 1.26 | 2.51 |
>
> The new period is the **same in both cases**: four times the inertia doubles $T$.
>
> **Case A.** The disc's spin rate $\Omega$ is at its maximum: $\Omega=\omega\theta_{max}=2.0$ rad/s. (Here $\Omega$ is how fast the disc turns, while $\omega$ sets the timing of the oscillation.)
>
> Angular momentum about the wire is conserved through the brief sticking. Friction between disc and ring is internal, gravity gives no torque about this axis, and the wire torque is zero at equilibrium.
>
> $$
> (0.020)(2.0)=(0.080)\Omega' \quad\Rightarrow\quad \Omega'=0.50 \text{ rad/s}
> $$
>
>
>
> $$
> \theta'_{max}=\Omega'/\omega' = 0.50/2.5 = 0.20 \text{ rad}
> $$
>
> Energy falls from 0.040 J to 0.010 J. The missing 0.030 J leaves the mechanical ledger while the surfaces slip and stick.
>
> **Case B.** The disc and ring both have zero spin, so there is no slipping. The amplitude stays **0.40 rad** and the energy stays 0.040 J.
>
> **Audit.** The same ring changes the timing equally in both cases, but the energy loss depends on *when* it lands.
>
> **Ready to move on?** Explain without equations why A loses amplitude and B does not. Then predict what a spring-block does when clay drops vertically onto it at each of those two moments.

