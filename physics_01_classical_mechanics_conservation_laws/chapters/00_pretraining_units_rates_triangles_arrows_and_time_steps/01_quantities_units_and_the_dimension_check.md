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
