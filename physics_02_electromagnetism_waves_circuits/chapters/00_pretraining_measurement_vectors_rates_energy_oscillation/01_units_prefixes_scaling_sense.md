## Units, Prefixes & Scaling Sense

### Advance Organizer

**Where you are.** This is the first unit of the pre-training chapter for Physics 02 (Electromagnetism, Waves & Circuits). Every later calculation, such as a capacitor charging or a wire's field, depends on the habits built here.

**What you already have.**

- *Signed numbers, fractions and ratios:* you can add, multiply and divide numbers like $-3$ or $\tfrac{1}{4}$, and compare two quantities as a ratio.
- *Squares and whole-number powers:* $2^2 = 4$ and $10^3 = 1000$, meaning "multiply the number by itself that many times."

**The problem this unit solves.** Circuit and field problems mix numbers like 2 mm, 5 µs and 3 km. If you drop a prefix or trust a wrong formula, your answer can be off by a factor of a million and still look reasonable. You will learn four tools:

1. SI units and metric prefixes
2. Scientific notation
3. The dimensional consistency check
4. Linear and inverse-square scaling

> [!question] Entry Prediction  
> **(a)** A pulse lasts 5 µs. A student types `5` into a calculator and treats it as seconds. Roughly how wrong is the answer: a factor of 5, 1000, or about a million?  
> **(b)** Two small charged objects push on each other with some force. If you move them to *twice* the distance apart, does the force halve, quarter, or stay the same?
>
> Commit to a guess for each before opening the answer.
>
> > [!check]- Answer & Why  
> > **(a)** About a million. The prefix µ ("micro") is not a label. It means "multiply by $10^{-6}$," so 5 µs is $0.000005$ s, and typing `5` overstates it by $10^{6}$.  
> > **(b)** The force drops to one quarter. Pushes and pulls between point-like charges weaken with the *square* of the distance, so doubling the distance divides the force by $2^2 = 4$. Both answers are developed below.

### Concrete-to-Abstract Model

**Concrete case.** Three real measurements: a **2 mm** gap between two metal plates, a **5 µs** voltage pulse, and a **3 km** cable. Each number carries a prefix that must be turned into the base unit.

The **SI system** (the international standard set of units) gives each kind of measurement one base unit. The ones we need now are:

| Measures | Base unit | Symbol |
| --- | --- | --- |
| length | metre | m |
| time | second | s |
| electric current | ampere | A |

A **metric prefix** is a multiplier written in front of a unit symbol:

| Prefix | Symbol | Means | Example |
| --- | --- | --- | --- |
| giga | G | $10^{9}$ | 1 GHz |
| mega | M | $10^{6}$ | 2.2 MΩ |
| kilo | k | $10^{3}$ | 3 km |
| milli | m | $10^{-3}$ | 2 mm |
| micro | µ | $10^{-6}$ | 5 µs |
| nano | n | $10^{-9}$ | 22 nF |
| pico | p | $10^{-12}$ | 470 pF |

Here $10^{-3}$ means $\tfrac{1}{10^{3}} = \tfrac{1}{1000}$. Case matters: **mΩ** (milliohm, $10^{-3}$) and **MΩ** (megaohm, $10^{6}$) differ by a factor of $10^{9}$.

**Converting the anchor numbers:**

- $2\ \text{mm} = 2\times10^{-3}\ \text{m}$
- $5\ \mu\text{s} = 5\times10^{-6}\ \text{s}$
- $3\ \text{km} = 3\times10^{3}\ \text{m}$

This is **scientific notation**: a number between 1 and 10 times a power of ten. It makes arithmetic easy because when you *multiply*, you multiply the front numbers and **add** the exponents. When you *divide*, you **subtract** them.

#### Structural model: the check loop

```mermaid
flowchart LR
  A["Raw value with prefix, e.g. 5 us"] --> B["Replace prefix by a power of ten, 5 x 10^-6 s"]
  B --> C["Compute with the formula"]
  C --> D{"Do the units reduce to the unit you want?"}
  D -->|No| X["Reject: conversion or formula is wrong"]
  D -->|Yes| E["Scaling check: double an input, predict the output factor"]
  E --> F["Accept the answer"]
```

#### Dimensional consistency check

Every formula must have the same units on both sides, and you can only add or subtract quantities with the same unit. A few derived units we will use are:

- volt, V
- ohm, $\Omega = \text{V/A}$
- coulomb, $\text{C} = \text{A}\cdot\text{s}$
- farad, $\text{F} = \text{C/V}$

#### Scaling sense: two patterns

If an output is proportional to an input raised to a power $n$, then multiplying the input by a factor $k$ multiplies the output by $k^{n}$.

- **Linear ($n=1$):** double the input and the output doubles. Example: the voltage across a fixed resistor is $V = IR$, so doubling the current $I$ doubles $V$.
- **Inverse-square ($n=-2$):** a negative power means "divide." $2^{-2} = \tfrac{1}{2^{2}} = \tfrac14$.

**Why inverse-square?** Picture a flashlight shining through a square opening onto a wall. Move the wall twice as far away and the lit square is twice as wide *and* twice as tall, so it covers $2\times2 = 4$ times the area. The same light is spread over 4 times the area, so each patch gets $\tfrac14$ as much.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 190" role="img" aria-label="Doubling the distance quadruples the lit area (svg_diagram)" style="max-width:100%;height:auto;font-family:sans-serif;font-size:12px">  
 <title>Doubling distance gives 4x the area, so 1/4 the brightness per patch (svg_diagram)</title>  
 <rect x="20" y="70" width="60" height="60" fill="currentColor" fill-opacity="0.25" stroke="currentColor" />  
 <text x="20" y="150" fill="currentColor">distance d: 1 patch</text>  
 <text x="20" y="166" fill="currentColor">brightness = 1</text>  
 <rect x="170" y="30" width="120" height="120" fill="currentColor" fill-opacity="0.08" stroke="currentColor" />  
 <line x1="230" y1="30" x2="230" y2="150" stroke="currentColor" />  
 <line x1="170" y1="90" x2="290" y2="90" stroke="currentColor" />  
 <text x="170" y="170" fill="currentColor">distance 2d: 4 patches</text>  
 <text x="170" y="186" fill="currentColor">brightness = 1/4 per patch</text>  
</svg>

Coulomb's law, the push or pull between two point charges, follows the same pattern, $F \propto \frac{1}{r^{2}}$, where $r$ is the distance between them.

### Worked → Faded Practice + Misconception Repair

#### Worked example: a circuit's time constant

A resistor $R = 4.7\ \text{k}\Omega$ and a capacitor $C = 22\ \text{nF}$ are wired together. A later unit shows that the time scale of their charging is $\tau = R\,C$ (the Greek letter tau). Find $\tau$ in seconds.

**Step 1: Convert to base units.** The prefix is a multiplier, so it must be replaced before computing.  
$R = 4.7\times10^{3}\ \Omega$ and $C = 22\times10^{-9}\ \text{F}$.

**Step 2: Multiply front numbers, add exponents.**  
$4.7 \times 22 = 103.4$, and the exponents give $3 + (-9) = -6$.  
So $\tau = 103.4\times10^{-6}\ \text{s}$.

**Step 3: Tidy the form.** $103.4\times10^{-6}\ \text{s} = 103.4\ \mu\text{s} \approx 1.03\times10^{-4}\ \text{s}$.

**Step 4: Unit check.** We need $\Omega\cdot\text{F}$ to equal seconds:

$$
\Omega\cdot\text{F} = \frac{\text{V}}{\text{A}}\cdot\frac{\text{C}}{\text{V}} = \frac{\text{C}}{\text{A}} = \frac{\text{A}\cdot\text{s}}{\text{A}} = \text{s}
$$

The volts cancel and the amperes cancel, leaving seconds, so the formula passes. The same check *rejects* the guess $\tau = R/C$, since $\frac{\text{V}}{\text{A}}\Big/\frac{\text{C}}{\text{V}} = \frac{\text{V}^2}{\text{A}\cdot\text{C}}$ is not seconds. It also rejects $R + C$, because ohms and farads cannot be added.

**Step 5: Scaling check.** $\tau$ is linear in each input, so doubling $C$ should double $\tau$ to about 207 µs.

You can confirm the arithmetic by running a short script:

```python
R = 4.7e3    # ohms  (4.7 kilo-ohm, prefix replaced by a power of ten)
C = 22e-9    # farads (22 nano-farad)
tau = R * C
print(f"{tau:.3e} s")   # about 1.034e-04 s
```

#### Faded example

> [!question]  
> Now try one with the exponent step left to you. $R = 2.2\ \text{M}\Omega$ and $C = 470\ \text{pF}$. Find $\tau = RC$ in seconds, then state the answer in a convenient prefix.
>
> 1. Convert: $R = 2.2\times10^{6}\ \Omega$, $C = 470\times10^{-12}\ \text{F}$.
> 2. Multiply the front numbers: $2.2\times470 = $ ___
> 3. Add the exponents: $6 + (-12) = $ ___
> 4. Write $\tau$ in seconds and with a prefix.
>
> > [!check]- Answer & Why  
> > $2.2\times470 = 1034$ and the exponent is $6-12 = -6$, so $\tau = 1034\times10^{-6}\ \text{s} = 1.034\times10^{-3}\ \text{s} \approx 1.03\ \text{ms}$.  
> > The units reduce to seconds by the same cancellation shown above, so the formula is accepted. A sanity check on size: a megaohm is huge and a picofarad is tiny, and they roughly offset, leaving a millisecond-scale answer.

#### Misconception 1: "A prefix is decoration, so 5 µs can be entered as 5"

A prefix is a number. Entering `5` for 5 µs makes the value $10^{6}$ times too large, which is the gap between 5 seconds and 5 millionths of a second.

```python
t_wrong = 5          # treats "5 us" as 5 s
t_right = 5e-6       # 5 x 10^-6 s
print(t_wrong / t_right)   # 1000000.0, a factor of one million
```

In a circuit, that error could mean predicting a one-second delay when the real delay is a microsecond. Always replace the prefix with its power of ten *before* any other step.

#### Misconception 2: "If the units match, the formula must be right"

A unit check is a *filter*, not a proof. It catches formulas with wrong *kinds* of quantities. It cannot see **pure numbers**, which have no units: 2, $\tfrac12$, $\pi$.

Take the area of a triangle with base $b$ and height $h$. The wrong formula $A = b\,h$ and the correct formula $A = \tfrac12 b\,h$ both come out in square metres. The check passes both, and only the second is true. The same trap appears later: the energy stored in a capacitor is $\tfrac12 C V^{2}$, and writing $C V^{2}$ also passes a unit check.

**Boundary:** a unit check *rejects* a wrong formula when the units fail to match, but it can never *confirm* a formula or catch a missing factor like 2 or $\pi$. Those need a derivation, a known limiting case, or a test with real numbers.

### Exit Check (Production & Transfer)

> [!question]  
> **1. Causal explanation.** Explain in your own words (a) why a prefix must be replaced by a power of ten *before* computing, and (b) what a passing unit check does and does *not* tell you.
>
> > [!check]- Answer & Why  
> > (a) A prefix is a hidden multiplier. If you skip it, the arithmetic is done on a number that is $10^{n}$ times off, and every later step carries that error forward.  
> > (b) A pass shows the units on both sides are consistent, which rules out formulas that combine the wrong kinds of quantities. It does *not* prove the formula is correct, because pure numbers such as $\tfrac12$ or $\pi$ have no units and the check cannot see them.

> [!question]  
> **2. Novel application.** A resistor of $33\ \text{k}\Omega$ is used with a capacitor of $6.8\ \mu\text{F}$.  
> **(a)** Find $\tau = RC$ in seconds.  
> **(b)** A classmate's answer is "0.2244 V". Reject it using units only.  
> **(c)** Two point charges feel a force of 90 mN when 3 cm apart. Assuming the inverse-square pattern, what is the force at 9 cm? At 1.5 cm?
>
> > [!check]- Answer & Why  
> > **(a)** $33\times10^{3}\times6.8\times10^{-6}$: front numbers $33\times6.8 = 224.4$, exponents $3-6=-3$, so $\tau = 224.4\times10^{-3}\ \text{s} = 0.2244\ \text{s} \approx 224\ \text{ms}$.  
> > **(b)** The unit of $\tau$ must reduce to seconds, as shown in the worked example. Volts is a different unit, so the answer is rejected no matter how good the digits look.  
> > **(c)** 9 cm is $3\times$ the distance, so the force is multiplied by $3^{-2} = \tfrac19$: $90\ \text{mN}\times\tfrac19 = 10\ \text{mN}$. 1.5 cm is $\tfrac12\times$ the distance, so the factor is $\left(\tfrac12\right)^{-2} = 4$: $90\times4 = 360\ \text{mN}$. Only the *ratio* of distances matters, so you do not even need to convert the centimetres.

### Retention Anchors

**Core primitives**

- A prefix is a multiplier: µ $=10^{-6}$, m $=10^{-3}$, k $=10^{3}$, M $=10^{6}$, G $=10^{9}$, n $=10^{-9}$, p $=10^{-12}$.
- Scientific notation turns multiplication into "multiply front numbers, add exponents."
- Both sides of a formula must reduce to the same unit, and only like units can be added.
- Output $\propto$ input$^{n}$ means scaling the input by $k$ scales the output by $k^{n}$.

**Causal edges**

- Skipping a prefix leads to an answer off by a power of ten, which leads to a wrong-sized prediction.
- A unit mismatch means the formula is wrong, so reject it immediately.
- Doubling the distance quadruples the spread-out area, which makes the effect per patch $\tfrac14$ as large (inverse-square).

**Boundary conditions**

- A passing unit check never proves a formula, and it cannot detect missing pure numbers such as $\tfrac12$, 2 or $\pi$.
- The inverse-square pattern describes a point-like source spreading freely in all directions. A tightly directed beam, or a source stretched along a wire, does not follow it, and you will meet other power laws later.
- Case-sensitive symbols matter: mΩ and MΩ differ by $10^{9}$.

**Next:** ch00.it02 adds the geometry of triangles and round objects, which you will need before fields and waves can be described.
