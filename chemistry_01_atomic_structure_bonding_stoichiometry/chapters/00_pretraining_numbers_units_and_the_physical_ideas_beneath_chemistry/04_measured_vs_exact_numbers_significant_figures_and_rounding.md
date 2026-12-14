## Measured vs Exact Numbers: Significant Figures and Rounding

### Advance Organizer

**Goal.** By the end you can (1) say which numbers in a problem are *measured* and which are *exact*, (2) count the **significant figures** in any value (the digits that carry real information about a measurement), (3) report a product or quotient to the fewest significant figures and a sum or difference to the least precise decimal place, and (4) carry extra digits through a calculation and round only once, at the end.

**Prerequisite refresher.** Scientific notation (ch00.it01) writes a number as $a \times 10^n$, where $a$ holds the digits and $10^n$ only sets the size. You will use that to settle an ambiguity with trailing zeros below.

**When this applies.** Any time you combine numbers that came from instruments: a balance, a ruler, a thermometer, a measuring cylinder. In later chapters every mass and volume you calculate will start this way, so the bookkeeping has to be automatic.

---

> [!question] Entry Prediction  
> Two balances weigh the same pebble. Balance A shows **5 g**. Balance B shows **5.00 g**.
>
> 1. Are these two reports saying the same thing?
> 2. You compute $8.54 \div 3.00$ on a calculator and it shows `2.846666667`. How many of those digits are real information?
>
> Write a guess for each before opening the answer.

> [!check]- Answer & Why
>
> 1. **No.** 5 g says "about 5, to the nearest whole gram." 5.00 g says "5, to the nearest hundredth of a gram." The two zeros after the decimal point are *measured readings*, not decoration. Deleting them throws away information.
> 2. **Only three.** Both inputs have three meaningful digits, and a calculator cannot know that. It prints as many digits as its screen holds. The extra digits are arithmetic leftovers, not knowledge.
>
> Naive steps fail in two places. Zeros after a decimal point look removable, and a long calculator display looks trustworthy. Both instincts are wrong.

---

### Conceptual Why + Worked Example

#### Concrete: reading a ruler

Every measurement is a reading from a scale, and no scale is infinitely fine. The ruler below is marked every 0.1 cm. An object's edge lands between two marks.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 190" role="img" aria-label="Ruler reading (svg_diagram)">  
<title>Ruler reading: certain digits versus the estimated digit (svg_diagram)</title>  
<rect x="40" y="80" width="520" height="40" fill="none" stroke="currentColor" stroke-width="2" />  
<g stroke="currentColor" stroke-width="2">  
<line x1="60" y1="80" x2="60" y2="108" />  
<line x1="180" y1="80" x2="180" y2="108" />  
<line x1="300" y1="80" x2="300" y2="108" />  
<line x1="420" y1="80" x2="420" y2="108" />  
<line x1="540" y1="80" x2="540" y2="108" />  
</g>  
<g fill="currentColor" font-family="sans-serif" font-size="14" text-anchor="middle">  
<text x="60" y="140">4.4</text>  
<text x="180" y="140">4.5</text>  
<text x="300" y="140">4.6</text>  
<text x="420" y="140">4.7</text>  
<text x="540" y="140">4.8</text>  
<text x="300" y="165">length in cm</text>  
</g>  
<line x1="216" y1="30" x2="216" y2="78" stroke="currentColor" stroke-width="3" />  
<polygon points="216,78 210,66 222,66" fill="currentColor" />  
<g fill="currentColor" font-family="sans-serif" font-size="14">  
<text x="228" y="40">edge: 4.5 is certain (read off the marks)</text>  
<text x="228" y="60">the next digit, 3, is an estimate by eye: 4.53 cm</text>  
</g>  
</svg>

The digits **4** and **5** are read straight off the marks. The **3** is your eyeball estimate of how far past the 4.5 mark the edge sits. Another person might say 4.52 or 4.54. A reported measurement keeps all the certain digits plus **one** estimated digit, and those are its significant figures. Here 4.53 has three.

#### Which numbers are exact?

Some numbers are not readings at all:

- **Counted:** 12 eggs, 3 beakers. You can't have 12.3 eggs by miscounting a fraction.
- **Defined:** 1 kg = 1000 g, 1 min = 60 s, and the 100 in "percent." Humans chose these values, so nothing was measured.

Exact numbers have no uncertainty. They never limit how many figures an answer keeps. This is why conversion factors from ch00.it01 are "free": multiplying by $\frac{1000\ \text{g}}{1\ \text{kg}}$ does not make your answer less sharp.

#### Counting significant figures

```mermaid
flowchart TD
  A["Is the number counted or defined?"] -->|yes| B["Exact: never limits the answer"]
  A -->|"no, it was measured"| C["Find the first nonzero digit"]
  C --> D["Count it and every digit to its right"]
  D --> E{"Zeros at the far end with no decimal point?"}
  E -->|yes| F["Ambiguous: rewrite in scientific notation"]
  E -->|no| G["Those zeros count too"]
```

**Why leading zeros don't count.** 0.0052 g and 5.2 mg are the same measurement. The zeros in 0.0052 only slide the decimal point, like the $10^n$ in scientific notation. Both forms show two significant figures.

**Why trailing zeros after a decimal point do count.** Writing 5.00 g means the balance's display read 5.00. That last zero is a reading, the same way the 3 was in 4.53.

**The ambiguous case.** In 1200 g, are the zeros readings or place-holders? Without a decimal point you cannot tell. Scientific notation settles it:

| Written | Significant figures |
| --- | --- |
| $1.2 \times 10^3$ | 2 |
| $1.20 \times 10^3$ | 3 |
| $1.200 \times 10^3$ | 4 |

---

#### Why the two arithmetic rules work

A measurement's uncertainty is roughly half a step of its last digit (a convention, not a law). We can compare "sharpness" as a percent, using part ÷ whole × 100:

- 5 g: $\frac{0.5}{5} \times 100 = 10\%$
- 5.00 g: $\frac{0.005}{5.00} \times 100 = 0.1\%$

Same pebble, but the second report is 100 times sharper.

- **Multiply or divide:** the result can only be as sharp (in percent terms) as the *least* sharp input, so keep the **fewest significant figures**.
- **Add or subtract:** uncertainty lives in a *place* (tenths, hundredths). If one number is only known to the tenths place, the sum cannot be known past the tenths place. Keep the **fewest decimal places**. A *decimal place* is a digit position after the decimal point.

#### Worked Example 1: density of a small metal piece

*Density* is mass per volume, $\text{density} = \frac{\text{mass}}{\text{volume}}$, so g/mL tells you how many grams fit in each mL.

Data: a balance gives mass **25.40 g**. A *graduated cylinder* (a tall tube with volume marks) reads **8.0 mL** of water. After the metal piece is dropped in, the level reads **11.5 mL**.

**Step 1: classify and count.** All three values are measured. 25.40 has 4 sig figs (the final 0 counts because of the decimal point). 8.0 has 2. 11.5 has 3.

**Step 2: find the piece's volume (a difference).**  
$11.5 - 8.0 = 3.5$ mL.  
Both are known to the tenths place, so the answer keeps one decimal place: **3.5 mL**. *Rationale:* the rule for subtraction is about places. Notice 3.5 has only 2 sig figs, fewer than 11.5 had. Subtracting can cost significant figures.

**Step 3: divide.**  
$\frac{25.40\ \text{g}}{3.5\ \text{mL}} = 7.257142857\ldots\ \text{g/mL}$ on the calculator.  
Inputs have 4 and 2 sig figs, so the quotient keeps the fewest: **2**. *Rationale:* the volume is the least sharp measurement ($\frac{0.05}{3.5} \approx 1.4\%$ versus $\frac{0.005}{25.40} \approx 0.02\%$ for the mass), so it controls the sharpness of the result.

**Step 4: round once.** Keep 7.2 and look at the next digit, 5. Digits 5 and above round up (the convention used here), giving **7.3 g/mL**.

#### Worked Example 2: why you round only once

Problem: a liquid sample has mass 8.54 g and volume 3.00 mL. Find the mass of 5.04 mL of the same liquid. All three values are measured with 3 sig figs.

|  | Path A: carry digits, round once | Path B: round at every step |
| --- | --- | --- |
| Density | $8.54 \div 3.00 = 2.84667\ldots$ (keep on calculator) | $2.84667 \to$ **2.85** |
| Mass of 5.04 mL | $2.84667 \times 5.04 = 14.3472$ | $2.85 \times 5.04 = 14.364$ |
| Final (3 sig figs) | **14.3 g** | **14.4 g** |

The paths disagree in the last digit. The rounding in step 1 injected a tiny error (2.84667 became 2.85, about 0.1% too big), and the next multiplication carried that error forward. Rounding is a final act of reporting, not a mid-calculation habit. **Carry at least one extra digit (better: the whole calculator value) and round once at the end.**

---

### Faded Example

A student weighs a bottle filled with a liquid: **152.46 g**. The empty bottle weighs **98.3 g**. The liquid's volume is **50.0 mL**. Find the density of the liquid.

**Step 1: mass of liquid (a difference).**  
$152.46 - 98.3 = 54.16$ g on the calculator. Decimal places of the inputs: ___ and ___. So the limiting place is the ___ place.

**Step 2: divide.**  
Carry 54.16 (do not round yet). $\frac{54.16}{50.0} = $ ___ on the calculator.

**Step 3: significant figures.**  
The reportable mass has ___ sig figs (its last good digit is in the ___ place) and the volume 50.0 has ___. The quotient keeps ___.

**Step 4: round once and state the unit.** Density = ___ g/mL.

> [!question] Fill in the blanks, then check.

> [!check]- Answer & Why
>
> 1. Decimal places: **2** (152.46) and **1** (98.3). The limiting place is the **tenths** place, so the mass of liquid is good to 54.2 g. Carry 54.16 for now.
> 2. $\frac{54.16}{50.0} = 1.0832$.
> 3. The mass 54.2 has **3** sig figs (last good digit in the tenths place), and 50.0 has **3**. The quotient keeps **3**.
> 4. **1.08 g/mL.**
>
> *Why this works:* the bottle weighings are sharp to different places, so the empty bottle's tenths place sets the limit on the difference. The volume 50.0 has a trailing zero after a decimal point, so all three digits count. Rounding 54.16 to 54.2 *before* dividing would give $54.2 \div 50.0 = 1.084$, which also rounds to 1.08 here. That is luck, as Worked Example 2 showed. Carrying the digit is the habit that is always safe.

---

### Boundary Conditions & Failure Modes

These rules are a **bookkeeping shortcut** for tracking uncertainty. They are not real error analysis. Know where they bend:

- **Edge effects.** 9.9 (2 sig figs, about 1% uncertain) and 10.1 (3 sig figs, about 0.5% uncertain) are close to the same value, but the rules treat them as having different sharpness. Real error analysis would not jump like that. Treat the rules as a conservative approximation.
- **Subtracting nearly equal numbers wipes out figures.** $12.4 - 12.1 = 0.3$. Three sig figs in, one out. The result may be 10% uncertain.
- **Exact numbers do not limit.** Treating the 12 in "12 beakers" or the 1000 in 1000 g/kg as 2 or 4 sig figs is a common mistake. They are infinitely sharp.
- **Whole numbers ending in zero without a decimal point are ambiguous.** Use scientific notation when it matters.
- **Mixed operations.** In a chain with a subtraction followed by a division (as in Worked Example 1), apply the matching rule at each step *in your head*, track the limit, and still round only once at the end.
- **Instruments differ.** If a value is stated with an explicit uncertainty ("5.00 ± 0.02 g"), the stated uncertainty beats the shortcut rules.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> **(a)** State the number of significant figures in each value: 0.00470 g; 5.00 g; 1200 g (no decimal point); $1.200 \times 10^3$ g; 0.0305 mL; "24 students."
>
> **(b)** Compute $12.11 + 0.3 + 1.027$ and report with correct precision.
>
> **(c)** A liquid has density 0.789 g/mL. A student pours out 125 mL and puts it in a container whose mass is 34.28 g. What is the total mass? Work it in two steps, carrying digits, and round only at the end.

> [!check]- Answer & Why  
> **(a)**
>
> - 0.00470 g: **3** (leading zeros don't count; the final 0 follows a decimal point and counts).
> - 5.00 g: **3** (trailing zeros after the decimal point are readings).
> - 1200 g: **ambiguous (2 to 4)** because without a decimal point you can't tell.
> - $1.200 \times 10^3$ g: **4**.
> - 0.0305 mL: **3** (the zero between 3 and 5 counts; leading zeros do not).
> - "24 students": **exact**, with unlimited sig figs.
>
> **(b)** $12.11 + 0.3 + 1.027 = 13.437$. The least precise addend is 0.3 (tenths), so the answer is **13.4**.
>
> **(c)** Mass of liquid: $0.789 \times 125 = 98.625$ g. The factors have 3 and 3 sig figs, so the product is good to **3** sig figs: 98.6, last good digit in the tenths place. Carry 98.625. Add the container: $98.625 + 34.28 = 132.905$. The limiting place is the *tenths* (from 98.6), so the total is **132.9 g**.
>
> *Why:* the product limits itself to the tenths place, and 34.28 is sharper than that, so the sum is limited by the product, not by the container.

> [!question] Transfer problem (new setting)  
> A solution has density 1.18 g/mL. A student measures **0.2500 L** of it. (i) Find the mass in grams. (ii) Express that mass in kilograms. (iii) Express it in milligrams using scientific notation. Use $1\ \text{L} = 1000\ \text{mL}$, $1\ \text{kg} = 1000\ \text{g}$, and $1\ \text{g} = 1000\ \text{mg}$. Say which numbers are exact and how many sig figs each answer keeps.

> [!check]- Answer & Why  
> **Exact numbers:** all the 1000s in the three defined conversions (each pairs a unit with its defined value, so none limits the answer). **Measured:** 0.2500 L (4 sig figs; leading zero doesn't count, trailing zeros do) and 1.18 g/mL (3 sig figs).
>
> (i) $0.2500\ \text{L} \times \frac{1000\ \text{mL}}{1\ \text{L}} \times \frac{1.18\ \text{g}}{1\ \text{mL}}$: first $250.0$ mL (the exact factor doesn't reduce sig figs), then $250.0 \times 1.18 = 295.0$. The fewest sig figs is 3 (from 1.18), so **295 g**.
>
> (ii) $295\ \text{g} \times \frac{1\ \text{kg}}{1000\ \text{g}} = $ **0.295 kg**. The sig figs stay at 3; moving the decimal point and adding a leading zero changes nothing about the information.
>
> (iii) $295\ \text{g} \times \frac{1000\ \text{mg}}{1\ \text{g}} = 295000\ \text{mg}$, which as a plain number looks ambiguous. In scientific notation it is **$2.95 \times 10^5$ mg**, and only that form makes it clear the figure has exactly 3 sig figs.
>
> *Why this matters:* unit conversions only move the decimal point and the power of ten. The sharpness of the measurement is set at the instrument, never by the unit.

---

### Retention Anchors

| Trigger you notice | What to do |
| --- | --- |
| "How many sig figs?" | Skip leading zeros; count from the first nonzero digit. Trailing zeros count if there is a decimal point. |
| Number is counted (12 beakers) or defined (1000 g/kg) | Treat as exact. It never limits the answer. |
| Multiplying or dividing | Keep the fewest sig figs. |
| Adding or subtracting | Keep the fewest decimal places. |
| Whole number ending in zeros, no decimal point | Rewrite in scientific notation if you need the count. |
| Mid-calculation | Carry extra digits (calculator memory). Round once, at the end. |

**Invariants.**

- Sig figs record the sharpness of a measurement, not the size of the number.
- Changing units never changes how many sig figs a measurement has. Only the instrument does.
- Reported digits should be all the certain ones plus one estimated digit.

**Common error traps.**

- Deleting "unneeded" zeros from 5.00 g.
- Rounding after every step and drifting in the last digit.
- Treating a counted or defined number as limiting.
- Copying the calculator display.
- Forgetting that a difference can lose sig figs.

**Bridge.** Next unit (ch00.it05) solves small systems of equations by substitution. Every number you substitute will arrive as a measured value, so hold the habit: carry digits, round once, and state the unit.
