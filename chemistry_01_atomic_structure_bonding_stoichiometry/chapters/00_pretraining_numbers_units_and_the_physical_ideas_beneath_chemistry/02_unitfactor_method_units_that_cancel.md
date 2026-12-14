## Unit-Factor Method: Units That Cancel

### Advance Organizer

**Goal.** By the end you can change a measurement from one unit to another (for example 90 km/h into m/s, or 2.5 g/cm³ into kg/m³) by writing every step as a fraction and cancelling units until only the wanted unit is left.

**Prerequisite refresher.** In the previous unit you learned to write numbers as $a \times 10^n$ and to read SI prefixes: kilo means $10^3$, centi means $10^{-2}$, milli means $10^{-3}$, micro means $10^{-6}$, and so on.

**When to use this.** Use it whenever the same kind of quantity (length, mass, time, or a combination such as speed or density) is given in one unit and needed in another. Later in this course, turning an amount of a substance into a mass, or a mass into a number of particles, is the same procedure with different units.

> [!question] Entry Prediction  
> You need to convert $4500\ \text{s}$ into hours. Student A multiplies by $3600$ and gets $16{,}200{,}000$. Student B divides by $3600$ and gets $1.25$. Without relying on "which number looks reasonable", what could tell you which student is right *before* you do any arithmetic?

> [!check]- Answer & Why  
> Student B is right, but the reason is not that $1.25$ looks smaller or more sensible. The units decide. A unit-factor setup tracks the units as well as the numbers, and only one setup leaves **hours** as the unit. Plausibility is a useful last check, but it cannot choose the setup, because in a new situation both answers can look believable. The rest of this unit shows how to let the units choose.

---

### Conceptual Why + Worked Example

#### Concrete first: counting eggs

Suppose you have $3$ dozen eggs and want the number of single eggs. You know $1\ \text{dozen} = 12\ \text{eggs}$.

$$
3\ \text{dozen} \times \frac{12\ \text{eggs}}{1\ \text{dozen}} = 36\ \text{eggs}
$$

The word "dozen" appears once above the line and once below it, so it cancels, just as the $3$ in $\frac{3 \times 5}{3}$ cancels. Only "eggs" remains.

#### Why this works

1. **A unit behaves like a letter in algebra.** $3\ \text{m} \times 2\ \text{m} = 6\ \text{m}^2$, because $\text{m} \times \text{m} = \text{m}^2$. Likewise $\frac{10\ \text{m}}{2\ \text{m}} = 5$, with no unit left, because $\frac{\text{m}}{\text{m}} = 1$.
2. **A conversion factor is a fraction equal to 1.** $1\ \text{km}$ and $1000\ \text{m}$ are two names for the same length. So

   $$
   \frac{1000\ \text{m}}{1\ \text{km}} = 1 \qquad \text{and also} \qquad \frac{1\ \text{km}}{1000\ \text{m}} = 1.
   $$

   Multiplying by $1$ changes the *name* of the quantity but not the amount.
3. **Choose which of the two fractions to use by looking at the units.** Put the unit you want to remove in the *opposite* position (top versus bottom) from where it currently sits, so it cancels.

This is why Student B was right: to remove seconds from $4500\ \text{s}$, you need seconds in the denominator.

#### Worked example 1: 90 km/h into m/s (a chained conversion)

**Step 1. Write the start and the target.** Start: $90\ \frac{\text{km}}{\text{h}}$. Target: $\frac{\text{m}}{\text{s}}$. The top unit must change from km to m, and the bottom unit from h to s.

**Step 2. List true equalities you know.** $1\ \text{km} = 1000\ \text{m}$, $1\ \text{h} = 60\ \text{min}$, $1\ \text{min} = 60\ \text{s}$. There is no single fact that links h and s directly here, so we **chain** two factors.

**Step 3. Write each factor so the unwanted unit cancels.**

$$
90\ \frac{\text{km}}{\text{h}} \times \frac{1000\ \text{m}}{1\ \text{km}} \times \frac{1\ \text{h}}{60\ \text{min}} \times \frac{1\ \text{min}}{60\ \text{s}}
$$

- km sits on top in the first term and on the bottom in the second, so it cancels. Only m is left on top.
- h sits on the bottom in the first term and on top in the third, so it cancels.
- min sits on the bottom of the third factor and on top of the fourth, so it cancels. Only s is left on the bottom.

**Step 4. Check the leftover unit before touching numbers.** The leftover is $\frac{\text{m}}{\text{s}}$, which matches the target. If it did not, the setup would be rejected here.

**Step 5. Do the arithmetic.**

$$
\frac{90 \times 1000}{60 \times 60}\ \frac{\text{m}}{\text{s}} = \frac{90000}{3600}\ \frac{\text{m}}{\text{s}} = 25\ \frac{\text{m}}{\text{s}}
$$

---

#### Squared and cubed units

A length unit raised to a power needs a conversion factor raised to *the same power*, and the power applies to the **whole** factor, number and unit together. The picture below shows why for a square.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 440 210" role="img" aria-label="(svg_diagram) A 1 m by 1 m square is 100 cm by 100 cm">  
<title>(svg_diagram) A 1 m by 1 m square equals 100 cm by 100 cm, so its area is 100 × 100 = 10,000 cm², not 100 cm²</title>  
<rect x="40" y="25" width="140" height="140" fill="none" stroke="currentColor" stroke-width="2" />  
<rect x="40" y="145" width="140" height="6" fill="currentColor" opacity="0.35" />  
<text x="110" y="186" text-anchor="middle" font-size="13" fill="currentColor">1 m = 100 cm</text>  
<text x="32" y="100" text-anchor="end" font-size="13" fill="currentColor">1 m =</text>  
<text x="32" y="116" text-anchor="end" font-size="13" fill="currentColor">100 cm</text>  
<text x="205" y="60" font-size="13" fill="currentColor">Shaded strip: 1 cm × 100 cm = 100 cm²</text>  
<text x="205" y="90" font-size="13" fill="currentColor">The square holds 100 such strips.</text>  
<text x="205" y="120" font-size="13" fill="currentColor">1 m² = 100 × 100 cm² = 10⁴ cm²</text>  
<text x="205" y="150" font-size="13" fill="currentColor">A third edge multiplies by 100 again:</text>  
<text x="205" y="170" font-size="13" fill="currentColor">1 m³ = 100 × 100 × 100 cm³ = 10⁶ cm³</text>  
</svg>

Each added length dimension multiplies the count by another $100$. Since $10^2 \times 10^2 \times 10^2 = 10^{2+2+2} = 10^6$, the cubed factor is

$$
\left(\frac{100\ \text{cm}}{1\ \text{m}}\right)^3 = \frac{100^3\ \text{cm}^3}{1^3\ \text{m}^3} = \frac{10^6\ \text{cm}^3}{1\ \text{m}^3}.
$$

**This refutes the common slip "$1\ \text{m}^3 = 100\ \text{cm}^3$".** That would mean a cube 1 m on each side holds only 100 one-centimetre cubes. In fact a single row along one edge already has 100.

#### Worked example 2: 2.5 g/cm³ into kg/m³

**Step 1. Target.** The top unit changes from g to kg. The bottom unit changes from $\text{cm}^3$ to $\text{m}^3$.

**Step 2. Mass factor.** $1\ \text{kg} = 1000\ \text{g}$. Grams are on top in the start, so grams go on the *bottom* of the factor: $\frac{1\ \text{kg}}{1000\ \text{g}}$.

**Step 3. Volume factor.** $\text{cm}^3$ is on the bottom in the start, so $\text{cm}^3$ must go on the *top* of the factor, and $\text{m}^3$ goes on the bottom. Start from $\frac{100\ \text{cm}}{1\ \text{m}}$ and cube the whole fraction.

$$
2.5\ \frac{\text{g}}{\text{cm}^3} \times \frac{1\ \text{kg}}{1000\ \text{g}} \times \left(\frac{100\ \text{cm}}{1\ \text{m}}\right)^3
$$

**Step 4. Check the leftover unit.** g cancels. $\text{cm}^3$ cancels. The leftover is $\frac{\text{kg}}{\text{m}^3}$, which is correct.

**Step 5. Arithmetic.**

$$
2.5 \times \frac{1}{10^3} \times 10^6\ \frac{\text{kg}}{\text{m}^3} = 2.5 \times 10^{3}\ \frac{\text{kg}}{\text{m}^3} = 2500\ \frac{\text{kg}}{\text{m}^3}
$$

This uses the exponent rule from the previous unit: $10^6 \times 10^{-3} = 10^{6-3} = 10^3$.

**What a wrong setup looks like.** Suppose someone cubes nothing and writes

$$
2.5\ \frac{\text{g}}{\text{cm}^3} \times \frac{1\ \text{kg}}{1000\ \text{g}} \times \frac{100\ \text{cm}}{1\ \text{m}}.
$$

The number comes out as $0.25$, which looks harmless. The units tell the truth: the leftover is $\frac{\text{kg}}{\text{cm}^2 \cdot \text{m}}$, a unit that is neither kg/m³ nor anything we asked for. The setup is rejected without ever judging whether $0.25$ "seems right". This refutes the first misconception: **unit cancellation, not the look of the number, decides the setup.**

---

### Faded Example

Now convert in the opposite direction. Some steps are left for you.

$$
4.0 \times 10^{3}\ \frac{\text{kg}}{\text{m}^3} \times \frac{[\ ?\ ]\ \text{g}}{[\ ?\ ]\ \text{kg}} \times \left(\frac{[\ ?\ ]\ \text{m}}{[\ ?\ ]\ \text{cm}}\right)^{[\ ?\ ]}
$$

Target: $\frac{\text{g}}{\text{cm}^3}$. Fill every $[\ ?\ ]$ with a number or an exponent, then finish the arithmetic.

> [!question] Faded step: complete the setup and the result  
> Fill in the blanks so that kg and $\text{m}^3$ both cancel and the leftover is $\frac{\text{g}}{\text{cm}^3}$. Then compute the final value.

> [!check]- Answer & Why
>
> $$
> 4.0 \times 10^{3}\ \frac{\text{kg}}{\text{m}^3} \times \frac{1000\ \text{g}}{1\ \text{kg}} \times \left(\frac{1\ \text{m}}{100\ \text{cm}}\right)^{3}
> $$
>
> - kg is on top in the start, so it goes on the bottom of the mass factor, and grams go on top.
> - $\text{m}^3$ is on the bottom in the start, so $\text{m}$ goes on the *top* of the length factor, and cm on the bottom. The power is $3$ because the unit being removed is cubed.
> - Cubing the whole fraction gives $\frac{1\ \text{m}^3}{10^6\ \text{cm}^3}$.
>
> Arithmetic: $4.0 \times 10^{3} \times 10^{3} \times 10^{-6} = 4.0 \times 10^{3+3-6} = 4.0 \times 10^{0} = 4.0\ \frac{\text{g}}{\text{cm}^3}$.
>
> This is the reverse of worked example 2, and the result shows it: $2.5\ \text{g/cm}^3$ became $2.5 \times 10^3\ \text{kg/m}^3$, and here $4.0 \times 10^3\ \text{kg/m}^3$ becomes $4.0\ \text{g/cm}^3$. Going between these two density units always shifts the number by $10^3$.

---

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| The factor is a "rule of thumb", such as "a mile is about 1.6 km" | The factor must be an **equality**, two names for the same amount, so a rough "about" breaks the claim that the fraction equals $1$ | Use only true equalities, such as $1\ \text{km} = 1000\ \text{m}$ or $1\ \text{in} = 2.54\ \text{cm}$ (the inch is defined this way) |
| Only the unit is cubed: $\frac{100\ \text{cm}^3}{1\ \text{m}^3}$ | The number was not cubed, which is the "$1\ \text{m}^3 = 100\ \text{cm}^3$" error | Cube the **whole** fraction: $\left(\frac{100\ \text{cm}}{1\ \text{m}}\right)^3$ |
| The leftover unit is wrong | The setup is wrong or a needed fact is missing | Reject it and flip or reorder the factors until the leftover matches |
| Converting between different kinds of quantity (m to s, or g to cm³) | No single equality connects them, so the method cannot change the *kind* of quantity | The method only renames the same kind of quantity; the problem needs a different kind of information |
| Temperature, such as °C to K | The two scales start from different zero points, so it is not a pure multiplication by a fraction equal to $1$ | Do not use this method here |

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Exit Check: do these without looking back  
> **A. Unassisted.** Convert $108\ \frac{\text{km}}{\text{h}}$ into $\frac{\text{cm}}{\text{s}}$. Write every factor as a fraction, and cross out units before you calculate.
>
> **B. Transfer.** Convert $5.0\ \mu\text{m}^2$ into $\text{m}^2$, using $1\ \mu\text{m} = 10^{-6}\ \text{m}$.
>
> **C. Diagnose.** A student converts $3.0\ \frac{\text{g}}{\text{cm}^3}$ to $\frac{\text{kg}}{\text{m}^3}$ with
>
> $$
> 3.0\ \frac{\text{g}}{\text{cm}^3} \times \frac{1\ \text{kg}}{1000\ \text{g}} \times \frac{100\ \text{cm}}{1\ \text{m}}.
> $$
>
> Name the leftover unit, say what is wrong, and write the correct setup and result.

> [!check]- Answer & Why  
> **A.**
>
> $$
> 108\ \frac{\text{km}}{\text{h}} \times \frac{1000\ \text{m}}{1\ \text{km}} \times \frac{100\ \text{cm}}{1\ \text{m}} \times \frac{1\ \text{h}}{60\ \text{min}} \times \frac{1\ \text{min}}{60\ \text{s}}
> $$
>
> km, m, h and min all cancel, leaving $\frac{\text{cm}}{\text{s}}$. Arithmetic: $\frac{108 \times 10^3 \times 10^2}{3600} = \frac{1.08 \times 10^7}{3600} = 3.0 \times 10^3\ \frac{\text{cm}}{\text{s}}$. This is a chain of four factors, so more than one intermediate unit must cancel.
>
> **B.**
>
> $$
> 5.0\ \mu\text{m}^2 \times \left(\frac{10^{-6}\ \text{m}}{1\ \mu\text{m}}\right)^2 = 5.0 \times 10^{-12}\ \text{m}^2
> $$
>
> The unit is squared, so the whole fraction is squared. $(10^{-6}) \times (10^{-6}) = 10^{-12}$ by the exponent rule for multiplying powers of ten. Using $10^{-6}$ once would give $5.0 \times 10^{-6}\ \text{m}^2$ with a leftover unit of $\frac{\text{m}}{\mu\text{m}}$, so the setup would fail the unit check.
>
> **C.** The leftover unit is $\frac{\text{kg}}{\text{cm}^2 \cdot \text{m}}$. The student used $100\ \text{cm}$ once, but the volume unit is $\text{cm}^3$, so the length factor must be cubed.  
> Correct: $3.0\ \frac{\text{g}}{\text{cm}^3} \times \frac{1\ \text{kg}}{1000\ \text{g}} \times \left(\frac{100\ \text{cm}}{1\ \text{m}}\right)^3 = 3.0 \times 10^{-3} \times 10^{6}\ \frac{\text{kg}}{\text{m}^3} = 3.0 \times 10^{3}\ \frac{\text{kg}}{\text{m}^3}.$

---

### Retention Anchors

**Decision triggers**

- You are given a number with a unit and need a different unit of the same kind of quantity → write the start, write the target, and build factors until the leftover unit matches.
- The unit you want to remove is on top → the factor needs it on the bottom. The reverse also holds.
- The unit is squared or cubed → put the factor in parentheses and raise **the whole thing** to that power.

**Invariants**

- A conversion factor is a fraction equal to $1$ because its top and bottom are the same amount in different names.
- The leftover unit is checked **before** the arithmetic, and it decides whether the setup is accepted.
- Cancelling is the same rule for units as for numbers: something on top cancels the same thing on the bottom.

**Common error traps**

| Trap | Correction |
| --- | --- |
| "Pick multiply or divide by whatever looks sensible" | Let the units cancel; plausibility is only a final check |
| "$1\ \text{m}^3 = 100\ \text{cm}^3$" | $1\ \text{m}^3 = 10^6\ \text{cm}^3$, because $(100)^3 = 10^6$ |
| Cubing only the unit or only the number | Cube the whole fraction: number and unit |
| Stopping when the number "looks done" | Read the leftover unit out loud and compare it to the target |
