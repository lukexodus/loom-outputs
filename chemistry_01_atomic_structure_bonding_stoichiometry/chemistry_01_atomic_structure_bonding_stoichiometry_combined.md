# Chemistry 01 — Atomic Structure, Bonding & Stoichiometry

## Syllabus

### Pre-training: Numbers, Units, and the Physical Ideas Beneath Chemistry
- Scientific Notation, Exponent Rules, and SI Prefixes
- Unit-Factor Method: Units That Cancel
- Ratio, Proportion, Percent, and Isolating One Unknown
- Measured vs Exact Numbers: Significant Figures and Rounding
- Solving Small Linear Systems by Substitution
- Electric Charge and Coulomb's Law
- Potential Energy, Stability, and Energy-versus-Distance Curves
- Arrows That Add: Vectors, Symmetry, and Angles
- Waves and Light: Wavelength, Frequency, and the Speed Relation

### Conservation of Mass and the Nuclear Atom
- Matter, Change, and the Closed-System Mass Ledger
- Fixed Mass Ratios: Definite and Multiple Proportions
- Dalton's Atomic Model: Explaining the Mass Laws
- Reading Formulas and Counting Atoms
- Evidence for Subatomic Structure: Electron, Nucleus, Proton, Neutron
- Atomic Number, Mass Number, and Nuclear Notation
- Isotopes, Ions, and Average Atomic Mass

### The Mole and Chemical Formulas
- Counting by Weighing: The Mole and Avogadro's Constant
- Molar Mass and the Mass ↔ Mole Bridge
- Conversion Chains: Mass, Moles, Particles, and Atoms Within a Formula
- Percent Composition, Empirical Formulas, and Molecular Formulas

### Balanced Equations and Stoichiometry
- Balancing by Inspection: The Atom Ledger
- Balancing by Algebra: Solving the Conservation System
- Mole Ratios and Mass-to-Mass Stoichiometry
- Limiting Reagent and Excess Reactant
- Theoretical, Actual, and Percent Yield

### Electron Shells and Orbitals: Quantization and Filling Rules from Electrostatics
- Line Spectra and Energy Levels: The Evidence for Quantization
- Confinement Makes Quantization: Standing Waves, Orbitals, and n
- Subshells and Orbitals: l, mₗ, mₛ and the 2n² Capacity
- Many-Electron Atoms: Shielding, Penetration, and Effective Nuclear Charge
- Building Ground-State Configurations: Aufbau, Pauli, Hund

### The Periodic Table as a Shell Map: Periodic Trends from Zeff and Distance
- The Periodic Table as a Map of Electron Configurations
- Effective Nuclear Charge Across Periods and Down Groups
- Atomic and Ionic Radius
- Ionization Energy and Electron Affinity
- Electronegativity and Metallic Character

### Chemical Bonding as Energy Minimization: Ionic, Covalent, and Lewis Structures
- Why Bonds Form: Attraction, Repulsion, and the Energy Minimum
- Ionic Bonding: Electron Transfer, Ion Charges, and the Lattice
- Ionic Formulas and Lattice Energy: Charge Neutrality and Coulomb Scaling
- Covalent Bonding: Shared Pairs, Bond Order, and the Octet Heuristic
- Drawing Lewis Structures: A Deterministic Procedure
- Formal Charge, Resonance, and Octet Exceptions

### Molecular Geometry and Polarity
- Bond Polarity and the Ionic–Covalent–Metallic Spectrum
- VSEPR Part 1: Electron-Domain Geometry
- VSEPR Part 2: Molecular Geometry with Lone Pairs (Up to Four Domains)
- VSEPR Part 3: Five and Six Domains and Lone-Pair Placement
- Molecular Polarity: Summing Bond Dipoles by Symmetry

### Intermolecular Forces, Bulk Properties, and the Integrated Capstone
- London Dispersion Forces: Fluctuating Charge Clouds and Polarizability
- Dipole–Dipole Forces and Hydrogen Bonding
- Ion–Dipole Forces, Ranking Intermolecular Forces, and Predicting Properties
- Capstone: From an Unseen Formula or Reaction to Structure and Yield

---

# Pre-training: Numbers, Units, and the Physical Ideas Beneath Chemistry

## Scientific Notation, Exponent Rules, and SI Prefixes

## Scientific Notation, Exponent Rules, and SI Prefixes

### Advance Organizer

**Goal.** By the end of this unit you can:

- write any very large or very small number in a compact form;
- multiply and divide such numbers by hand;
- replace a prefix like "nano" with its power of ten;
- say how many powers of ten separate two sizes, for example an atom and its nucleus.

**Why a chemistry course starts here.** Atoms are absurdly small and atom counts are absurdly large. An atom is about 0.0000000001 m across. Chemists count atoms in numbers like 602,000,000,000,000,000,000,000. Writing, reading, and multiplying those strings of zeros by hand invites mistakes. The tools in this unit remove the zeros without changing the value.

**Prerequisites (one-line refreshers).**

- *Basic arithmetic:* you can add, subtract, multiply, and divide whole numbers, fractions, and decimals, using a calculator when you want one.
- *Technical English and answers with units:* every measured answer carries its unit word (such as "m" for metres) written next to the number. In this unit the unit is just a label riding along. How units behave inside calculations is the next unit's job.

**When this procedure applies.** Use it whenever a number has a long run of zeros, whenever a length or amount is written with a prefix (nm, pm, µm, mm, km), and whenever you need to know "about how big is this compared with that?"

**New terms, defined as we go:**

- A **power of ten** is 10 multiplied by itself some number of times.
- The small raised number is the **exponent**. In $10^3$ the exponent is 3, and it counts how many tens are multiplied together.
- A **coefficient** is the ordinary number in front of the power of ten.

---

> [!question] Entry Prediction  
> Try these without a calculator, using only your sense of size.
>
> 1. Is $10^{-3}$ a negative number? Which is bigger, $10^{-3}$ or $10^{-6}$?
> 2. A student adds $2 \times 10^{3} + 3 \times 10^{5}$ by "adding the exponents" and gets $5 \times 10^{8}$. Does that answer look plausible?

> [!check]- Answer & Why
>
> 1. $10^{-3}$ is **not** negative. It equals 0.001, a small positive number. The minus sign in the exponent says "go the small direction" and says nothing about the sign of the number. $10^{-3}$ (0.001) is bigger than $10^{-6}$ (0.000001), because a thousandth is larger than a millionth.
> 2. It is not plausible. $2 \times 10^{3}$ is 2000 and $3 \times 10^{5}$ is 300,000, so the sum must be a little over 300,000. $5 \times 10^{8}$ is 500,000,000, off by a factor of more than a thousand. Exponents combine by adding only when numbers are *multiplied*. Why, and what to do for sums, comes below.

---

### Conceptual Why + Worked Example

#### Idea 1: A power of ten counts tens

Start with the concrete. $10^3$ means three tens multiplied: $10 \times 10 \times 10 = 1000$. The exponent equals the number of zeros after the 1.

Now extend downward. Each step down the ladder divides by 10:

| Written | Value | What the exponent does |
| --- | --- | --- |
| $10^{3}$ | 1000 | three tens multiplied |
| $10^{2}$ | 100 | two tens multiplied |
| $10^{1}$ | 10 | one ten |
| $10^{0}$ | 1 | step down again: $10 \div 10$ |
| $10^{-1}$ | 0.1 | step down again: $1 \div 10$ |
| $10^{-2}$ | 0.01 | $0.1 \div 10$ |
| $10^{-3}$ | 0.001 | $0.01 \div 10$, which is $1 \div 1000$ |

This ladder explains $10^0 = 1$ and refutes the first misconception. A negative exponent means "divide by that many tens," so the number gets small. It stays positive. $10^{-3}$ is the same as $\dfrac{1}{10^3} = 0.001$.

#### Idea 2: Scientific notation

**Scientific notation** writes a number as

$$
a \times 10^{n}, \qquad 1 \le a < 10,
$$

where $a$ is the coefficient and $n$ is a whole-number exponent (positive, negative, or zero). The rule "$a$ is at least 1 and less than 10" makes the form unique, so two people writing the same number get the same answer.

**Worked Example A: large number to scientific notation.**  
Write 602,000,000,000,000,000,000,000.

1. *Find where the decimal point is.* A whole number has its decimal point at the far right, after the last zero.
2. *Move the point so exactly one nonzero digit stands to its left.* That gives 6.02, which satisfies $1 \le a < 10$. The point passes 23 digits on the way (602 followed by 21 zeros is 24 digits, and we stop after the first).
3. *Record the number of moves as the exponent.* We moved left, which made the coefficient smaller, so the power of ten must restore the size: the exponent is positive.

Result: $6.02 \times 10^{23}$.

**Worked Example B: small number to scientific notation.**  
Write 0.00000072.

1. The decimal point sits before the first 0.
2. Move it right until one nonzero digit is on its left: 7.2. It moves 7 places (past six zeros and the 7).
3. Moving right made the coefficient bigger, so the power of ten must shrink it back: the exponent is negative.

Result: $7.2 \times 10^{-7}$.

**Direction rule, with the reason.** Moving the point left gives a positive exponent and moving it right gives a negative exponent. The power of ten always undoes what the coefficient change did.

---

#### Idea 3: Exponent rules for multiplying and dividing

**Why exponents add when multiplying.** Write the tens out:

$$
10^{2} \times 10^{3} = (10 \times 10) \times (10 \times 10 \times 10) = 10^{5}.
$$

Five tens in total, and $2 + 3 = 5$. In general, $10^{m} \times 10^{n} = 10^{m+n}$.

**Why exponents subtract when dividing.**

$$
\frac{10^{5}}{10^{2}} = \frac{10 \times 10 \times 10 \times 10 \times 10}{10 \times 10} = 10 \times 10 \times 10 = 10^{3}.
$$

Two of the tens in the top pair off with the two tens in the bottom, leaving $5 - 2 = 3$ tens. In general, $\dfrac{10^{m}}{10^{n}} = 10^{m-n}$.

The same rules hold when an exponent is negative. Adding $-24$ means stepping 24 places down the ladder.

**Worked Example C: the target calculation.**  
Compute $(6.02 \times 10^{23}) \times (1.67 \times 10^{-24})$. Treat both as plain numbers for now.

1. *Multiply the coefficients on their own:* $6.02 \times 1.67 = 10.0534$. This is the ordinary-arithmetic step.
2. *Combine the powers of ten by adding exponents:* $10^{23} \times 10^{-24} = 10^{23 + (-24)} = 10^{-1}$.
3. *Put the pieces together:* $10.0534 \times 10^{-1}$.
4. *Repair the coefficient.* 10.0534 is not between 1 and 10. Rewrite it as $1.00534 \times 10^{1}$. Then $1.00534 \times 10^{1} \times 10^{-1} = 1.00534 \times 10^{0}$. Since $10^{0} = 1$, this is about **1.01**.
5. *Sanity check by size.* Roughly, $6 \times 10^{23}$ times $1.7 \times 10^{-24}$ is about $10 \times 10^{-1} = 1$. ✓

Keep this answer in mind. These two numbers come back later in the course, and their product turns out to be remarkably tidy.

**Division works the same way (divide coefficients, subtract exponents).** For example, $\dfrac{8.0 \times 10^{6}}{2.0 \times 10^{2}} = 4.0 \times 10^{6-2} = 4.0 \times 10^{4}$.

---

#### Idea 4: SI prefixes

**SI** is the International System of Units, the standard set of metric units that scientists everywhere share. A **prefix** is a syllable placed in front of a unit that stands for a power of ten. Replacing the prefix with its power of ten is all that "converting" means in this unit.

| Prefix | Symbol | Power of ten | Everyday-scale example |
| --- | --- | --- | --- |
| pico | p | $10^{-12}$ | a typical chemical bond is on the order of 100 pm |
| nano | n | $10^{-9}$ | visible light has wavelengths of roughly 400 to 700 nm |
| micro | µ | $10^{-6}$ | a bacterium is about 1 to 2 µm |
| milli | m | $10^{-3}$ | a thickness of a few mm |
| centi | c | $10^{-2}$ | the width of a fingernail is about 1 cm |
| *(none)* |  | $10^{0}$ | a metre, m |
| kilo | k | $10^{3}$ | a short walk is about 1 km |

(Bigger prefixes such as mega and giga exist but are outside this unit.)

**Worked Example D: change the prefix by shifting exponents.**  
Express 3.2 nm in metres, then in pm.

1. *Swap the prefix for its power of ten:* 3.2 nm $= 3.2 \times 10^{-9}$ m.
2. *To reach pm, rewrite $10^{-9}$ using $10^{-12}$.* Since $3 + (-12) = -9$, we have $10^{-9} = 10^{3} \times 10^{-12}$.
3. *Substitute:* $3.2 \times 10^{3} \times 10^{-12}$ m $= 3200 \times 10^{-12}$ m $= 3200$ pm.

Smaller prefix means a bigger count. The same physical length takes 1000 times as many picometres as nanometres. ✓

---

#### Idea 5: Orders of magnitude, and a picture of the scale

The **order of magnitude** of a quantity is its power of ten, and the number of **orders of magnitude** between two sizes is the difference of their exponents. Dividing the sizes subtracts the exponents.

(svg_diagram)  
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 170" role="img" aria-label="Powers of ten ruler from 10 to the minus 15 metres up to 10 cubed metres, marking nucleus, atom, and SI prefixes" font-family="sans-serif" font-size="12" fill="currentColor">

<title>(svg_diagram) Powers of ten ruler from 10^-15 m to 10^3 m with prefixes; nucleus and atom marked five steps apart</title>  
<line x1="20" y1="100" x2="700" y2="100" stroke="currentColor" stroke-width="2" />  
<path d="M30 96V104 M66 96V104 M102 96V104 M138 96V104 M174 96V104 M210 96V104 M246 96V104 M282 96V104 M318 96V104 M354 96V104 M390 96V104 M426 96V104 M462 96V104 M498 96V104 M534 96V104 M570 96V104 M606 96V104 M642 96V104 M678 96V104" stroke="currentColor" stroke-width="1" />  
<path d="M30 90V110 M138 90V110 M246 90V110 M354 90V110 M462 90V110 M570 90V110 M678 90V110" stroke="currentColor" stroke-width="2" />  
<g text-anchor="middle">  
<text x="30" y="126">10⁻¹⁵</text>  
<text x="138" y="126">10⁻¹²</text>  
<text x="246" y="126">10⁻⁹</text>  
<text x="354" y="126">10⁻⁶</text>  
<text x="462" y="126">10⁻³</text>  
<text x="570" y="126">10⁰</text>  
<text x="678" y="126">10³</text>  
<text x="138" y="146">pico (p)</text>  
<text x="246" y="146">nano (n)</text>  
<text x="354" y="146">micro (µ)</text>  
<text x="462" y="146">milli (m)</text>  
<text x="570" y="146">1 m</text>  
<text x="678" y="146">kilo (k)</text>  
</g>  
<circle cx="30" cy="100" r="4" fill="currentColor" />  
<circle cx="210" cy="100" r="4" fill="currentColor" />  
<line x1="30" y1="54" x2="30" y2="96" stroke="currentColor" stroke-dasharray="3 3" />  
<line x1="210" y1="54" x2="210" y2="96" stroke="currentColor" stroke-dasharray="3 3" />  
<path d="M30 76H210" stroke="currentColor" stroke-width="1.5" />  
<text x="36" y="46">nucleus, ~10⁻¹⁵ m</text>  
<text x="210" y="46" text-anchor="middle">atom, ~10⁻¹⁰ m</text>  
<text x="120" y="70" text-anchor="middle">5 orders of magnitude</text>  
<text x="372" y="22" text-anchor="middle">each tick is one power of ten; each step right is ×10</text>  
</svg>

**Worked Example E: atom versus nucleus.**  
An atom is about $10^{-10}$ m across and its nucleus about $10^{-15}$ m.

1. *Divide the larger size by the smaller:* $\dfrac{10^{-10}}{10^{-15}} = 10^{-10 - (-15)} = 10^{5}$.
2. *Read the result:* the atom is about $10^{5}$ (one hundred thousand) times wider than its nucleus, so the two sizes are **five orders of magnitude** apart.
3. *Make it concrete.* If the nucleus were a 1 cm marble, the atom would be $10^{5}$ cm wide. Since centi means $10^{-2}$ m, that is $10^{5} \times 10^{-2}$ m $= 10^{3}$ m, about **1 km**. Picture a marble at the centre of a one-kilometre-wide sphere. Almost all of an atom's width is empty of nucleus.

**Boundary on this model.** Order-of-magnitude reasoning gives *scale*, not precision. Real atoms range from about 0.1 to 0.5 nm across and real nuclei vary with the element. "Five orders" is a trustworthy rough answer, not a measurement.

---

### Faded Example

**Faded 1 (most steps shown).** Compute $\dfrac{2.4 \times 10^{5}}{6.0 \times 10^{-3}}$.

> [!question] Fill in the blanks
>
> 1. Divide the coefficients: $2.4 \div 6.0 = $ ____.
> 2. Subtract the exponents: $5 - (-3) = $ ____.
> 3. Combine: ____ \times 10^{\text{____}}.
> 4. Is the coefficient between 1 and 10? If not, rewrite it and adjust the exponent. Final answer: ____.
> 5. Check the size: does your answer match roughly $240{,}000 \div 0.006$?

> [!check]- Answer & Why
>
> 1. $2.4 \div 6.0 = 0.4$.
> 2. $5 - (-3) = 8$. Subtracting a negative exponent moves you *up* the ladder, the opposite of the dividing step in the "why" section.
> 3. $0.4 \times 10^{8}$.
> 4. 0.4 is less than 1, so rewrite it as $4.0 \times 10^{-1}$. Then $4.0 \times 10^{-1} \times 10^{8} = 4.0 \times 10^{7}$. **Final: $4.0 \times 10^{7}$.**
> 5. $240{,}000 \div 0.006 = 40{,}000{,}000 = 4.0 \times 10^{7}$ ✓. The check works because dividing by a tiny number (0.006) makes the result much bigger than the starting number, and $10^{7}$ is bigger than $10^{5}$.
>
> The common slip is forgetting step 4. After you divide or multiply coefficients, look at the result and ask whether it is still between 1 and 10.

**Faded 2 (fewer steps shown).** A bond length is 45 pm. Write it in metres in scientific notation, then in nm.

> [!question] Complete it
>
> 1. Replace the prefix: 45 pm = 45 \times 10^{\text{____}} m.
> 2. Fix the coefficient so it is between 1 and 10: ____.
> 3. Rewrite the power so it uses nano, $10^{-9}$, and state the length in nm: ____.

> [!check]- Answer & Why
>
> 1. Pico is $10^{-12}$, so 45 pm $= 45 \times 10^{-12}$ m.
> 2. $45 = 4.5 \times 10^{1}$, so $4.5 \times 10^{1} \times 10^{-12} = 4.5 \times 10^{-11}$ m.
> 3. Split $10^{-11} = 10^{-2} \times 10^{-9}$ (check: $-2 + (-9) = -11$). So the length is $4.5 \times 10^{-2}$ nm $= 0.045$ nm.
>
> Sanity check: a picometre is much smaller than a nanometre, so the nm number should be *smaller* than the pm number. 0.045 is smaller than 45 ✓. Fewer big units are needed to cover the same length.

---

### Boundary Conditions & Failure Modes

**1. Adding or subtracting does not add exponents (refuting misconception 2).**  
The "add the exponents" rule comes from multiplication, where tens pile up. When you add two numbers, you are combining *amounts*, and you can only combine amounts measured in the same-sized chunks. First rewrite both numbers with the **same power of ten**, then add the coefficients and keep that power.

*Example:* $2.0 \times 10^{3} + 3.0 \times 10^{5}$.

- Rewrite $2.0 \times 10^{3}$ as $0.020 \times 10^{5}$. This is the same number, since $0.020 \times 100 = 2.0$ and $10^{5} \div 100 = 10^{3}$.
- Add the coefficients: $0.020 + 3.0 = 3.020$.
- Result: $3.02 \times 10^{5}$.
- Check: $2000 + 300{,}000 = 302{,}000$ ✓.

**2. A negative exponent does not make the number negative (refuting misconception 1).**  
$10^{-3} = 0.001$. A number is negative only if there is a minus sign in front of the whole number, as in $-3 \times 10^{-3}$. Do not confuse the two minus signs.

**3. The coefficient drifts out of range.**  
After multiplying, a result such as $10.05 \times 10^{-1}$ or $0.4 \times 10^{8}$ is a correct value but not scientific notation. Rewrite it with $1 \le a < 10$ and adjust the exponent so the value does not change.

**4. Order of magnitude is not precision.**  
$9 \times 10^{3}$ and $1 \times 10^{4}$ have different exponents but are close in size. $1 \times 10^{4}$ and $9 \times 10^{4}$ share an exponent but differ by a factor of nine. Use order of magnitude for "about how big, compared with what?" and never to report a measured value.

**5. Symbols and keys.**

- "m" by itself is metres, while "mm" is millimetres, so read symbols as a pair: prefix letter then unit letter.
- µ (micro) is not m (milli). They differ by a factor of 1000.
- On a calculator, enter $a \times 10^{n}$ using the exponent key (often labelled EXP, EE, or $\times 10^{x}$), not by typing a separate "× 10" and a power. Key layouts vary, so check your calculator's guide. If a result looks wildly off in size, recheck the exponent sign first.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> Do all four by hand, then check with your calculator.  
> a) Write 0.00000382 in scientific notation.  
> b) Compute $4.5 \times 10^{3} + 2.0 \times 10^{4}$.  
> c) Compute $(2.0 \times 10^{-3}) \times (3.5 \times 10^{-5})$.  
> d) Express 250 pm in nm.

> [!check]- Answer & Why  
> a) Move the point right 6 places to get 3.82, so $3.82 \times 10^{-6}$. Moving right means a negative exponent.  
> b) Match powers first: $4.5 \times 10^{3} = 0.45 \times 10^{4}$. Add: $0.45 + 2.0 = 2.45$, so $2.45 \times 10^{4}$. Check: $4500 + 20{,}000 = 24{,}500$ ✓. Adding the exponents here would be the misconception.  
> c) Coefficients: $2.0 \times 3.5 = 7.0$. Exponents: $-3 + (-5) = -8$. Result: $7.0 \times 10^{-8}$. The coefficient is already in range.  
> d) $250 \text{ pm} = 250 \times 10^{-12}$ m $= 2.5 \times 10^{2} \times 10^{-12}$ m $= 2.5 \times 10^{-10}$ m. Split $10^{-10} = 10^{-1} \times 10^{-9}$ to get $2.5 \times 10^{-1}$ nm $= 0.25$ nm. The nm number is smaller than the pm number, as expected for a bigger prefix.

> [!question] Transfer (novel case)  
> A virus particle is about 100 nm wide. A hydrogen atom is about $1 \times 10^{-10}$ m wide. (i) Write the virus width in metres in scientific notation. (ii) How many orders of magnitude separate the two sizes? (iii) Roughly how many hydrogen atoms would fit side by side across the virus?

> [!check]- Answer & Why  
> (i) $100 \text{ nm} = 1 \times 10^{2} \times 10^{-9}$ m $= 1 \times 10^{-7}$ m.  
> (ii) Divide the larger size by the smaller: $\dfrac{10^{-7}}{10^{-10}} = 10^{-7 - (-10)} = 10^{3}$. That is **three** orders of magnitude.  
> (iii) The ratio is $10^{3}$, so about **1000** atoms fit across the virus. Because this uses only exponent subtraction, no zeros need counting. The answer is a scale estimate and should be read as "on the order of a thousand," not exactly 1000.

---

### Retention Anchors

**Decision triggers**

- **Long string of zeros?** Move the decimal point until one nonzero digit is on its left. Left means positive exponent, right means negative.
- **Multiplying powers of ten?** Add the exponents. **Dividing?** Subtract them.
- **Adding or subtracting?** Match the powers of ten first, then work only with the coefficients.
- **Prefix in the problem?** Replace it with its power of ten: p $10^{-12}$, n $10^{-9}$, µ $10^{-6}$, m $10^{-3}$, c $10^{-2}$, k $10^{3}$.
- **"How much bigger?"** Divide the sizes and subtract the exponents. The result is the number of orders of magnitude.

**Invariants (always true)**

- Rewriting a number in a different form never changes its value.
- $10^{0} = 1$, and every step down the ladder divides by 10.
- After any multiply or divide, check that the coefficient is at least 1 and less than 10.
- The final size check is cheap: estimate with round numbers, and the exponent of your answer should match.

**Common error traps**

| Trap | Why it fails | Fix |
| --- | --- | --- |
| "$10^{-3}$ is negative" | the minus belongs to the *direction* on the ladder | $10^{-3} = 0.001 > 0$ |
| "Add the exponents in a sum" | exponents add only in *products* | match powers, add coefficients |
| Leaving coefficient as 0.4 or 10.05 | breaks the $1 \le a < 10$ form | rewrite, adjust exponent |
| Confusing m and µ, or nm and pm | factors of 1000 | read prefix symbol, look up its power |
| Treating "five orders" as exact | order of magnitude is scale, not precision | use it to judge size, not to report data |

**Next unit.** The next unit (ch00.it02) shows how to carry the *units* themselves through a calculation so you can check an answer's meaning as well as its size.

## Unit-Factor Method: Units That Cancel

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

## Ratio, Proportion, Percent, and Isolating One Unknown

## Ratio, Proportion, Percent, and Isolating One Unknown

### Advance Organizer

**Goal.** By the end you can (1) scale a recipe up or down, (2) compute a percent and run it backward, (3) turn counts of different kinds of things in a snapshot into percents, and (4) rearrange a formula such as $\rho = m/V$ or $d = v \cdot t$ to solve for whichever quantity is missing. You will use these skills constantly in chemistry: masses, amounts, and compositions are always compared by ratio and percent.

**Prerequisite refresher (ch00.it02).** A conversion factor is a fraction equal to 1, such as $\frac{1000\ \text{m}}{1\ \text{km}}$, whose units are arranged so the unwanted unit cancels.

**When this procedure applies.**

- *Ratio and proportion:* two quantities that grow together at a steady rate, starting from zero (double one, the other doubles).
- *Percent:* you want to describe a part as a share of a whole.
- *Isolating an unknown:* a formula has one letter you do not know and every other letter is given.

**Three words, defined now.**

- A **ratio** is a comparison of two quantities by division, always carrying units, such as $\frac{3\ \text{eggs}}{18\ \text{pancakes}}$.
- A **proportion** is a statement that two ratios are equal.
- A **percent** means "per hundred": 20% means 20 out of every 100, or $\frac{20}{100}$.

### Entry Prediction

> [!question] Entry Prediction  
> Try these by intuition before reading on.
>
> 1. A recipe uses 3 eggs to make 18 pancakes. A friend wants 42 pancakes and computes $42 \times \frac{18}{3} = 252$ eggs. Without calculating anything new, does 252 eggs seem believable? What went wrong?
> 2. You dissolve 10 g of salt in 40 g of water. What percent of the salt water (the solution) is salt, by mass?

> [!check]- Answer & Why
>
> 1. 252 eggs is absurd: 3 eggs already make 18 pancakes, so 42 pancakes (a bit more than double) should need a bit more than double the eggs, about 7. The friend multiplied by eggs-per-pancake *upside down*. The ratio used, $\frac{18\ \text{pancakes}}{3\ \text{eggs}}$, answers "pancakes per egg," not "eggs per pancake." Multiplying pancakes by pancakes-per-egg leaves the units as $\frac{\text{pancakes}^2}{\text{eggs}}$, which is not eggs. The unit check exposes the flip.
> 2. Many people say 25% (10 ÷ 40), using the water as the whole. But the question asks for the percent *of the solution*, and the solution weighs $10 + 40 = 50$ g. The correct answer is $\frac{10}{50} = 20\%$. The whole is whatever the question names.

---

### Conceptual Why + Worked Example

#### Part A: Ratio and proportion

**Why scaling works.** If every 3 eggs always go with 18 pancakes, then each egg accounts for the same share of pancakes every time. That steady rate is $\frac{18\ \text{pancakes}}{3\ \text{eggs}} = \frac{6\ \text{pancakes}}{1\ \text{egg}}$. A ratio like this is just a conversion factor (ch00.it02) whose "equal to 1" is a statement about this recipe: 3 eggs "are worth" 18 pancakes.

| Eggs | 3 | 1 | 7 | 12 |
| --- | --- | --- | --- | --- |
| Pancakes | 18 | 6 | 42 | 72 |
| Pancakes ÷ eggs | 6 | 6 | 6 | 6 |

The last row never changes. That constant rate is what "proportional" means.

**Worked Example 1: eggs for 42 pancakes.**

1. *Write the given and the target with units.* Given: 42 pancakes. Target: eggs.
2. *Choose the factor that cancels pancakes.* Pancakes must sit in the denominator: $\frac{3\ \text{eggs}}{18\ \text{pancakes}}$. *Why:* the unit on the factor's bottom must match the unit you are cancelling.
3. *Multiply and cancel.*

$$
42\ \cancel{\text{pancakes}} \times \frac{3\ \text{eggs}}{18\ \cancel{\text{pancakes}}} = \frac{126}{18}\ \text{eggs} = 7\ \text{eggs}
$$

4. *Sanity check.* 42 is a bit more than double 18, and 7 is a bit more than double 3. ✓

**Same answer as a proportion.** Set two ratios equal: $\frac{3}{18} = \frac{x}{42}$. Multiply both sides by 42: $x = \frac{3 \times 42}{18} = 7$. Both methods are the same move.

> **Misconception refuted: "a ratio can be flipped without changing meaning."**  
> Suppose a hypothetical recipe pairs 3 g of substance A with every 1 g of substance B. That is $\frac{3\ \text{g A}}{1\ \text{g B}}$. Flipped, it reads $\frac{1\ \text{g B}}{3\ \text{g A}}$, a *different statement* (1 g of B per 3 g of A). For 12 g of B, the correct amount is $12\ \text{g B} \times \frac{3\ \text{g A}}{1\ \text{g B}} = 36\ \text{g A}$. A flipped factor gives 4 g A, wrong by a factor of 9. Always let the units pick the orientation.

#### Part B: Percent and relative frequency

Percent is a ratio whose bottom is scaled to 100.

```mermaid
flowchart LR
  P["part (with units)"] -->|"÷ whole"| F["fraction, no units"]
  F -->|"× 100"| C["percent"]
  C -->|"÷ 100"| F
  F -->|"× whole"| P
```

Every percent question uses this loop. You enter at a different box depending on what is given. The **whole** is always the quantity the question names ("percent *of the solution*").

**Worked Example 2: percent, then in reverse.**

*Forward:* 10 g salt in a 50 g solution.

1. Part = 10 g (salt). Whole = 50 g (the solution named in the question).
2. Fraction $= \frac{10\ \text{g}}{50\ \text{g}} = 0.20$. *Why no unit:* grams cancel, so it is a pure share.
3. Percent $= 0.20 \times 100 = 20\%$.

*Reverse 1 (find the part):* how much salt is in 300 g of the same 20% solution? $0.20 \times 300\ \text{g} = 60\ \text{g}$.

*Reverse 2 (find the whole):* 60 g of salt is 20% of what solution mass? $\frac{60\ \text{g}}{0.20} = 300\ \text{g}$. *Why divide:* $\text{part} = \text{fraction} \times \text{whole}$, so the whole is the part divided by the fraction (the unknown-isolating move of Part C).

> **Misconception refuted: "any convenient whole can serve as the base."**  
> Using water (40 g) as the base gave 25%, which is a true statement about *salt relative to water* but not an answer to "percent of the solution." Changing the whole changes the number. Find the phrase "percent of ___" and use that quantity.

**Relative frequency** is the same idea applied to counts. A snapshot of 200 beads shows 150 white, 30 grey, and 20 black.

| Type | Count | Part ÷ whole | Percent |
| --- | --- | --- | --- |
| White | 150 | 150/200 | 75% |
| Grey | 30 | 30/200 | 15% |
| Black | 20 | 20/200 | 10% |
| **Total** | **200** |  | **100%** |

The percents must total 100% because the parts together make up the whole. This is a built-in error check. Later in the course, counts of different types of particles in a sample will be described exactly this way.

#### Part C: Isolating one unknown

A formula is a balance scale: whatever you do to one side, you must do to the other. To isolate a letter, undo what is being done to it.

**Density** is how much mass is packed into a volume. Its symbol is $\rho$ (Greek letter "rho"), and $\rho = \frac{m}{V}$ with $m$ = mass and $V$ = volume.

**Worked Example 3.** A metal block has mass 270 g and volume 100 cm³.

1. *Find $\rho$ (already isolated):* $\rho = \frac{270\ \text{g}}{100\ \text{cm}^3} = 2.7\ \text{g/cm}^3$.
2. *Find the mass of 250 cm³ of this metal.* Start with $\rho = \frac{m}{V}$. $m$ is being divided by $V$, so undo it by multiplying both sides by $V$: $\rho V = m$. Then $m = 2.7\ \frac{\text{g}}{\cancel{\text{cm}^3}} \times 250\ \cancel{\text{cm}^3} = 675\ \text{g}$.
3. *Find the volume of 54 g.* From $\rho V = m$, $V$ is being multiplied by $\rho$, so undo it by dividing both sides by $\rho$: $V = \frac{m}{\rho} = \frac{54\ \text{g}}{2.7\ \text{g/cm}^3} = 20\ \text{cm}^3$. Units: $\text{g} \div \frac{\text{g}}{\text{cm}^3} = \text{cm}^3$ ✓.

**Same pattern, different formula:** $d = v \cdot t$ (distance = speed × time). Time: divide both sides by $v$, so $t = \frac{d}{v}$. Speed: divide both sides by $t$, so $v = \frac{d}{t}$. For $v = 15\ \text{m/s}$ and $t = 40\ \text{s}$, $d = 15\ \frac{\text{m}}{\cancel{\text{s}}} \times 40\ \cancel{\text{s}} = 600\ \text{m}$.

Notice that density, like the egg ratio, is a conversion factor: "2.7 g per 1 cm³."

---

### Faded Example

**Faded 1: ratio (the last steps are yours).** A hypothetical recipe always uses 8 g of A with every 2 g of B. How much B goes with 36 g of A?

1. Given: 36 g A. Target: g B.
2. The factor must cancel g A, so g A goes on the bottom: $\frac{2\ \text{g B}}{8\ \text{g A}}$.
3. Set up: $36\ \cancel{\text{g A}} \times \frac{2\ \text{g B}}{8\ \cancel{\text{g A}}}$
4. Multiply and divide: **(you do this)**
5. Sanity check: **(you do this)**

> [!question] Faded 1: finish steps 4 and 5.

> [!check]- Answer & Why  
> Step 4: $\frac{36 \times 2}{8} = \frac{72}{8} = 9\ \text{g B}$. Step 5: 36 g of A is $4.5$ times the 8 g in the recipe, and 9 g of B is $4.5$ times the 2 g in the recipe. Both sides were scaled by the same factor, which is what proportional scaling requires. If you got 144 g B, you used the flipped factor $\frac{8\ \text{g A}}{2\ \text{g B}}$, and the units would not have cancelled.

**Faded 2: percent, whole unknown (you do more).** A solution is 5% sugar by mass and contains 15 g of sugar. What is the mass of the whole solution?

1. Part $=$ ? Whole $=$ ? (identify which is given and which is wanted)
2. Convert 5% to a fraction: **(you do this)**
3. Rearrange $\text{part} = \text{fraction} \times \text{whole}$ for the whole: **(you do this)**
4. Compute and check: **(you do this)**

> [!question] Faded 2: complete steps 1–4.

> [!check]- Answer & Why
>
> 1. Part $=$ 15 g (sugar, given); whole $=$ solution mass (wanted). 2. $5\% = \frac{5}{100} = 0.05$. 3. The whole is multiplied by the fraction, so divide both sides by it: $\text{whole} = \frac{\text{part}}{\text{fraction}}$. 4. $\frac{15\ \text{g}}{0.05} = 300\ \text{g}$. Check: 5% of 300 g is $0.05 \times 300 = 15$ g ✓. A common slip is multiplying ($15 \times 0.05 = 0.75$ g), which gives a "whole" smaller than its own part, an obvious impossibility.

---

### Boundary Conditions & Failure Modes

**1. Proportional scaling needs a relationship that is linear *through zero*.** Both of these break the "double one, double the other" rule:

| Situation | Why it fails | Result |
| --- | --- | --- |
| Taxi fare: flat 50 fee + 10 per km | Zero distance still costs 50 | 5 km costs 100, but 10 km costs 150, not 200 |
| Area of a square (or circle) versus its side/radius | Area grows with the *square* of the length | A square with side 3 cm has area 9 cm²; side 6 cm gives 36 cm², not 18 cm² |

**Test before scaling:** (a) does zero of one quantity go with zero of the other? (b) does the ratio stay the same at two different sizes? If either answer is "no," do not scale by simple proportion.

**2. Percents from different wholes cannot be added or compared directly.** 20% of 300 g and 20% of 50 g are different masses.

**3. A percent over 100% is possible** only when the part is bigger than the named whole. If you computed 140% and the part was supposed to be *inside* the whole, recheck which quantity is the whole.

**4. One formula, one unknown.** Isolation works when every other letter has a value. If two letters are unknown, you cannot get a single number from one formula; look for another piece of information.

**5. Rearranging does not change units.** If the units on your answer do not match the quantity you wanted, the rearrangement or the factor orientation is wrong.

---

### Exit Check (Unassisted Problem & Transfer)

**Unassisted problem.** Do all four parts by hand, with units.

> [!question] Unassisted Problem  
> a. A hypothetical recipe always pairs 7 g of A with 4 g of B. How much B goes with 21 g of A? How much A goes with 20 g of B?  
> b. 18 g of sugar is dissolved in 72 g of water. What percent of the solution is sugar?  
> c. A 250 g solution is 4% salt by mass. How many grams of salt does it hold, and how many grams of water?  
> d. Iron has density $7.8\ \text{g/cm}^3$. What is the mass of $20\ \text{cm}^3$ of iron? What volume does 39 g occupy?

> [!check]- Answer & Why  
> a. $21\ \cancel{\text{g A}} \times \frac{4\ \text{g B}}{7\ \cancel{\text{g A}}} = 12\ \text{g B}$. $20\ \cancel{\text{g B}} \times \frac{7\ \text{g A}}{4\ \cancel{\text{g B}}} = 35\ \text{g A}$. The orientation of the factor flips between the two questions because the unit to cancel flips; the *recipe* does not change.  
> b. Whole = solution = $18 + 72 = 90$ g. $\frac{18}{90} = 0.20$, so 20%. Using 72 g (water only) would give 25%, answering a different question.  
> c. Salt $= 0.04 \times 250\ \text{g} = 10\ \text{g}$. Water $= 250 - 10 = 240\ \text{g}$. The percent applies to the 250 g solution, not to the water.  
> d. $m = \rho V = 7.8\ \frac{\text{g}}{\cancel{\text{cm}^3}} \times 20\ \cancel{\text{cm}^3} = 156\ \text{g}$. $V = \frac{m}{\rho} = \frac{39\ \text{g}}{7.8\ \text{g/cm}^3} = 5\ \text{cm}^3$. Units confirm both: g and cm³.

**Novel transfer.** This one combines skills and includes a trap.

> [!question] Transfer Problem  
> Sound travels at $340\ \text{m/s}$ in air. A shout echoes back from a cliff 2.04 km away. The sound must travel out and back.  
> a. How long until the echo returns?  
> b. A student says, "A tile with side 3 cm has area 9 cm². So a tile with side 12 cm has area $4 \times 9 = 36$ cm² (four times the side, four times the area)." Is simple proportional scaling valid here? Find the correct area.

> [!check]- Answer & Why  
> a. Round-trip distance $= 2 \times 2.04\ \text{km} = 4.08\ \text{km}$. Convert: $4.08\ \cancel{\text{km}} \times \frac{1000\ \text{m}}{1\ \cancel{\text{km}}} = 4080\ \text{m}$ (unit-factor method). Isolate $t$ in $d = v \cdot t$: $t = \frac{d}{v} = \frac{4080\ \text{m}}{340\ \text{m/s}} = 12\ \text{s}$. Using only 2.04 km (forgetting the return trip) gives 6 s, an easy trap.  
> b. No. Area is not linear in side length. Area $= \text{side}^2$, so $12^2 = 144\ \text{cm}^2$. Scaling the side by 4 scales the area by $4^2 = 16$, and $16 \times 9 = 144$ ✓. The student's proportion fails the "ratio stays constant" test: $\frac{9}{3} = 3$ but $\frac{144}{12} = 12$.

---

### Retention Anchors

| Trigger you notice | What to do |
| --- | --- |
| "X per Y" or "X for every Y" | Write it as a fraction with units; orient it so the unit you want to remove cancels |
| "percent of ___" | The ___ is the whole. Fraction $=$ part ÷ whole; percent $=$ fraction × 100 |
| "what is it 20% of?" | Whole $=$ part ÷ fraction |
| Counts in a snapshot | Divide each count by the **total count**; percents must sum to 100% |
| One letter unknown in a formula | Undo what is done to it, doing the same to both sides; check the units of the result |
| Planning to scale up or down | Confirm both quantities start at zero together and the ratio is constant |

**Invariants.**

- A ratio's units are part of its meaning, so a flipped ratio is a different statement.
- The percents of all parts of one whole add to 100%.
- A correct rearrangement leaves units consistent on both sides.

**Common error traps.**

1. Flipping the ratio (check that the unit to cancel is on the bottom).
2. Using the wrong whole (re-read the "percent of ___" phrase).
3. Multiplying when you should divide in reverse-percent problems (the answer should be larger than the part).
4. Scaling a squared relationship (such as area) as if it were linear.
5. Forgetting the return leg or an unstated doubling; re-read what the problem actually says is traveling.

**Spiral forward.** Next unit (ch00.it04) examines how precisely numbers like these are known and how many digits an answer deserves. Throughout this course, ratios of masses, percent compositions, and rearranged formulas will be the main way you turn a chemical formula into a predicted quantity.

## Measured vs Exact Numbers: Significant Figures and Rounding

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

## Solving Small Linear Systems by Substitution

## Solving Small Linear Systems by Substitution

### Advance Organizer

**Goal:** Take a few "this number is related to that number" rules about unknown counts and find the smallest whole-number counts that obey all of them. You will do this by hand, with a check at the end.

**Where it applies:** Whenever you must find how many copies of several things fit together, and the only information is a handful of ratio-style rules. Later in the course this same skill will find how many copies of each ingredient a chemical recipe needs. No chemistry is needed yet; we use beads.

**Prerequisites (quick refresher):**

- *Ratio and proportion (ch00.it03):* "twice as many" means multiply by 2, and scaling every quantity by the same factor keeps the ratios the same.
- *Isolating one unknown (ch00.it03):* in a single equation, you can do the same operation to both sides until one letter stands alone.
- *Fractions:* multiplying a fraction by its denominator gives a whole number.

**Four new terms, defined now:**

- A **variable** is a letter standing for a number we don't know yet.
- An **equation** says two quantities are equal. Each rule we are given becomes one equation, which we call a **constraint**.
- To **substitute** is to replace a letter by something it is equal to.
- To **anchor** is to fix one variable at the value 1 so the others can be found relative to it.

> [!question] Entry Prediction  
> A bracelet pattern uses red beads ($a$), blue beads ($b$), and green beads ($c$). There are two rules:
>
> - Rule 1: there are twice as many red beads as green beads.
> - Rule 2: twice the number of red beads equals three times the number of blue beads.
>
> That is 2 rules but 3 unknowns. Before reading on, predict: is there (i) exactly one answer, (ii) no answer, or (iii) many answers? Then try $c = 1$ and see what you get.

> [!check]- Answer & Why  
> **(iii) Many answers.** With $c = 1$, Rule 1 gives $a = 2$. Rule 2 then gives $2 \times 2 = 3b$, so $b = \tfrac{4}{3}$, which is not a whole number of beads, so $c = 1$ cannot be a real bracelet. But try $c = 3$: then $a = 6$, $b = 4$, and both rules hold. Doubling that to $c = 6$, $a = 12$, $b = 8$ also works. Rules only fix how the counts compare, not how big the bracelet is. This is the first misconception to drop: **fewer equations than unknowns does not mean "no answer."** It means a whole family of answers, each a scaled copy of the others.

---

### Conceptual Why + Worked Example

**Why the steps work (three short ideas):**

1. **Rules are equations.** "Twice as many reds as greens" becomes $a = 2c$. The direction matters: the thing that is *twice as big* sits alone on the left. Test with numbers: if $c = 3$, then $a = 6$, and $6 = 2 \times 3$ checks out. Writing $2a = c$ instead would claim 3 greens go with 1.5 reds, which is backwards.
2. **Substitution is safe.** $a = 2c$ says $a$ and $2c$ are the same number, like two names for one person. So anywhere $a$ appears, we can write $2c$ instead and nothing changes. This lets us remove one unknown at a time.
3. **Anchoring loses nothing.** Every rule here compares counts, so if some counts $(a, b, c)$ work, scaling all of them by the same factor $k$ also works. For example, if $2a = 3b$, then $2(ka) = k(2a) = k(3b) = 3(kb)$. So we can set one variable to 1 to find the *shape* of the solution, then scale at the end.

**Worked example.** Rules: $a = 2c$ and $2a = 3b$. Find the smallest whole-number counts.

| Step | Work | Why |
| --- | --- | --- |
| 1. Name the unknowns | $a$ = reds, $b$ = blues, $c$ = greens | Each unknown count gets one letter |
| 2. Write one equation per rule | (R1) $a = 2c$ (R2) $2a = 3b$ | Each rule is a separate constraint |
| 3. Anchor one variable | Let $c = 1$ | Rules only fix ratios, so fixing the scale loses nothing |
| 4. Substitute into R1 | $a = 2(1) = 2$ | R1 mentions only $a$ and $c$, so $c = 1$ immediately gives $a$ |
| 5. Substitute into R2 | $2(2) = 3b \Rightarrow 4 = 3b$ | $a$ is now known, so R2 has one unknown left |
| 6. Isolate the last unknown | $b = \tfrac{4}{3}$ | Divide both sides by 3, as in ch00.it03 |
| 7. Clear the fraction | Multiply all three by 3: $c = 3,\ a = 6,\ b = 4$ | Scaling everything together preserves the ratios |
| 8. Verify by back-substitution | R1: $6 = 2(3)$ ✓. R2: $2(6) = 12 = 3(4)$ ✓ | Check against the original rules, not your own steps |

```mermaid
flowchart TD
  A["Anchor: c = 1"] --> B["Use R1 (a = 2c): a = 2"]
  B --> C["Use R2 (2a = 3b): 4 = 3b, so b = 4/3"]
  C --> D["Clear fractions: multiply all by 3"]
  D --> E["c = 3, a = 6, b = 4"]
  E --> F["Verify both original rules"]
```

**The second misconception, refuted.** The fraction $\tfrac{4}{3}$ at Step 6 is *not* a sign that the setup is wrong. It means the anchor value 1 was too small a scale for whole beads. Multiplying by the common denominator fixes that. The family looks like this:

| Scale | $a$ (red) | $b$ (blue) | $c$ (green) |
| --- | --- | --- | --- |
| anchor $c=1$ | 2 | $\tfrac{4}{3}$ | 1 |
| $\times 3$ | **6** | **4** | **3** |
| $\times 6$ | 12 | 8 | 6 |

All three rows obey both rules. We pick the **smallest whole-number** row, which is the one with no common factor left (here 6, 4, and 3 share no factor larger than 1).

---

### Faded Example

Rules: $p = 3r$ and $2p = 5q$. Steps 1 and 2 are done for you.

- **Step 1 (anchor):** let $r = 1$.
- **Step 2 (substitute into the first rule):** $p = 3(1) = 3$.

> [!question] Your turn: finish it  
> 3. Substitute $p = 3$ into $2p = 5q$ and solve for $q$.  
> 4. Your $q$ is a fraction. Which number do you multiply all three variables by to clear it, and what are the final whole-number values of $p$, $q$, $r$?  
> 5. Verify against both original rules.

> [!check]- Answer & Why  
> 3. $2(3) = 5q \Rightarrow 6 = 5q \Rightarrow q = \tfrac{6}{5}$.  
> 4. The denominator is 5, so multiply **all three** by 5, not just $q$. That gives $r = 5$, $p = 15$, $q = 6$. Scaling only $q$ would break the ratios, because the point of scaling is to keep them.  
> 5. $p = 3r$: $15 = 3(5)$ ✓. $2p = 5q$: $2(15) = 30 = 5(6)$ ✓.
>
> The fraction $\tfrac{6}{5}$ was a normal intermediate result, not an error.

---

### Boundary Conditions & Failure Modes

The procedure rests on one assumption: **every rule is a pure comparison, so scaling all unknowns together keeps it true.** When that holds, it works. When it does not, it breaks.

| Situation | What happens | What to do |
| --- | --- | --- |
| **Unknowns = equations + 1** (like our examples) | One anchor fixes the scale; a unique smallest whole-number answer exists | Use the procedure as shown |
| **More than one fewer equation** (e.g. 4 unknowns, 2 rules) | The family has *two* free scales, so one anchor leaves a variable undetermined | Anchor one more variable, or ask what extra rule is available |
| **A rule that isn't a pure comparison** (e.g. $a + c = 10$) | Scaling breaks it, so anchoring at 1 is invalid | Don't anchor; solve by ordinary substitution with the number given |
| **Contradictory rules** (e.g. $a = 2c$ and $a = 3c$) | Anchor $c = 1$ gives $a = 2$ and $a = 3$ at once, impossible | Only $a = c = 0$ works, so no real bracelet exists |
| **A redundant rule** (e.g. a third rule that is just the first two combined) | It adds no new information, and the family stays the same | Check it, but expect it to hold |

Notice that anchoring at 1 would fail if the true answer had $c = 0$, because no amount of scaling turns 0 into 1. That is why the contradictory case above shows up as a clash.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Do these by hand, with units (beads), before opening the key  
> **A (unassisted).** Rules: $x = 2y$ and $3y = 4z$. Find the smallest whole-number counts of $x$, $y$, $z$ and verify.
>
> **B (transfer, four unknowns).** Rules: $a = 2b$, $3b = c$, and $2c = 5d$. Find the smallest whole-number counts of $a$, $b$, $c$, $d$ and verify.
>
> **C (diagnose).** A student has the rules $a = 2c$ and $2a = 3b$ (the bracelet rules). They anchor $b = 1$, get $a = \tfrac{3}{2}$ and $c = \tfrac{3}{4}$, and say "fractions, so the setup must be wrong." Respond.

> [!check]- Answer & Why  
> **A.** Anchor $y = 1$. Then $x = 2$, and $3(1) = 4z$ gives $z = \tfrac{3}{4}$. Multiply all by 4: $y = 4$, $x = 8$, $z = 3$ beads. Check: $8 = 2(4)$ ✓ and $3(4) = 12 = 4(3)$ ✓.
>
> **B.** Anchor $b = 1$. Then $a = 2$ and $c = 3(1) = 3$. The third rule gives $2(3) = 6 = 5d$, so $d = \tfrac{6}{5}$. Multiply all by 5: $b = 5$, $a = 10$, $c = 15$, $d = 6$ beads. Check: $10 = 2(5)$ ✓, $3(5) = 15$ ✓, $2(15) = 30 = 5(6)$ ✓. The method simply chains: each rule hands you the next unknown. Four unknowns with three rules is again "one fewer equation," so one anchor is enough.
>
> **C.** The setup is fine. A fraction only means the anchor was too small for whole beads. Multiply all three by 4 to get $b = 4$, $a = 6$, $c = 3$, exactly the answer from the worked example. Anchoring a different variable changes the intermediate numbers but lands on the same smallest whole-number family.

---

### Retention Anchors

**Decision triggers:**

- *Rules that compare counts, with more unknowns than rules* → write one equation per rule, anchor a variable at 1, substitute one unknown at a time.
- *A fraction appears* → multiply **every** variable by the common denominator.
- *Finished* → verify against the **original** rules.

**Invariants (always true):**

- Scaling all unknowns together never breaks a pure-comparison rule.
- The smallest whole-number answer is the member of the family with no common factor left.

**Error traps:**

- Writing "A is twice C" as $2a = c$ (the direction is flipped). Test it with real numbers.
- Clearing a fraction by scaling only the variable that holds it.
- Reading a fraction as a sign the setup is wrong, or reading "fewer equations than unknowns" as "no answer."
- Verifying with your own derived steps instead of the original rules.
- Anchoring at 1 when a rule is not a pure comparison (like $a + c = 10$).

## Electric Charge and Coulomb's Law

## Electric Charge and Coulomb's Law

### Advance Organizer

**Where this fits:** This is Chapter 0, the physical ideas beneath chemistry. Later chapters explain why atoms bond, what shapes the results take, and why some substances boil more easily than others. Those explanations lean heavily on one rule: **charged things push and pull on each other, and the strength depends on how much charge there is and how far apart it is.**

**The problem it solves:** Given two charges, you will be able to say which way each is pushed and how the push changes when you alter the charges or the distance.

**Refresher (ch00.it03):** A ratio compares "new ÷ old", so if a quantity is multiplied by a factor, you can find the new value without rebuilding it from scratch.

**Two words first:**

- A **force** is a push or a pull. It is measured in **newtons (N)**, and holding a 100 g object takes about 1 N.
- **Electric charge** is a property of matter that lets objects push or pull on each other without touching.

> [!question] Entry Prediction  
> Two small charged balls push each other apart with a force of **36 units**. You move them so their centres are **twice** as far apart. What is the force now: 72, 36, 18, or 9 units? Write your choice and one reason before reading on.

> [!check]- Answer & Why  
> **9 units.** Doubling the distance does not halve the force. It divides the force by $2 \times 2 = 4$. If you chose 18, you assumed "twice as far, half as strong", which is a very natural guess. The picture of spreading spray below shows where the second factor of 2 comes from.

---

### Intuition to Formalism

#### Concrete: a sticky-tape experiment

This works best in dry or air-conditioned air, because humid air lets charge leak away.

1. Stick two strips of clear tape (about 15 cm, with one end folded as a handle) side by side on a smooth table. Peel both off quickly and bring them near each other.
2. Now stick one strip on the table and a second strip on top of it. Peel the pair off together, then pull the two strips apart and bring them near each other.

> [!question] Predict before you try it  
> In which case do the strips push apart, and in which do they pull together?

> [!check]- Answer & Why  
> **Case 1: they push apart.** Both strips were treated the same way, so they end up with the same kind of charge.  
> **Case 2: they pull together.** The two strips were separated *from each other*, so one took negative charge from the other. One is now negative and the other positive.

#### Representational: two kinds of charge

We call the two kinds **positive (+)** and **negative (−)**. Matter contains tiny negative particles called **electrons** and tiny positive particles called **protons**. Rubbing or peeling usually moves some electrons from one surface to another. The object that gains them becomes negative, and the object that loses them becomes positive.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 220" role="img" aria-label="Force directions between charges (svg_diagram)" style="max-width:520px;width:100%">  
<title>Force directions between charges (svg_diagram)</title>  
<g fill="none" stroke="currentColor" stroke-width="2">  
<circle cx="200" cy="40" r="18" /><circle cx="320" cy="40" r="18" />  
<path d="M178 40 H130 M130 40 l10 -6 M130 40 l10 6 M342 40 H390 M390 40 l-10 -6 M390 40 l-10 6" />  
<circle cx="200" cy="100" r="18" /><circle cx="320" cy="100" r="18" />  
<path d="M178 100 H130 M130 100 l10 -6 M130 100 l10 6 M342 100 H390 M390 100 l-10 -6 M390 100 l-10 6" />  
<circle cx="200" cy="160" r="18" /><circle cx="320" cy="160" r="18" />  
<path d="M222 160 H252 M252 160 l-10 -6 M252 160 l-10 6 M298 160 H268 M268 160 l10 -6 M268 160 l10 6" />  
</g>  
<g fill="currentColor" font-size="18" text-anchor="middle">  
<text x="200" y="46">+</text><text x="320" y="46">+</text>  
<text x="200" y="106">−</text><text x="320" y="106">−</text>  
<text x="200" y="166">+</text><text x="320" y="166">−</text>  
</g>  
<g fill="currentColor" font-size="14">  
<text x="10" y="45">repel</text><text x="10" y="105">repel</text><text x="10" y="165">attract</text>  
<text x="10" y="208" font-size="12">Arrows show the force on each charge (svg_diagram)</text>  
</g>  
</svg>

**Abstract rule:** *Like charges repel. Unlike charges attract.* This is an observed fact about nature, and we take it as a starting point.

#### Net charge: signed addition

The **net charge** of an object is the sum of all its charges, keeping the signs. The signs work like ordinary positive and negative numbers because equal amounts of + and −, sitting in the same place, have no noticeable effect on a distant charge.

**Worked example.** An object holds 5 units of positive charge and 8 units of negative charge.

| Step | Working | Why |
| --- | --- | --- |
| Attach signs | $+5$ and $-8$ | The sign records the kind of charge |
| Add | $(+5) + (-8) = -3$ | Matched + and − pairs offset each other |
| Interpret | Net charge is $-3$ units | The object acts, from far away, like 3 units of negative charge |

A **neutral** object has net charge zero. For example, $(+10) + (-10) = 0$. It still contains 20 units of charge.

The natural unit of charge is $e = 1.60 \times 10^{-19}$ C, where C means **coulomb**, the SI unit of charge. A proton carries $+e$ and an electron carries $-e$.

> [!question] Faded example  
> A neutral strip of tape loses 4 electrons to a table. Fill the blanks: $q_{net} = 0 - 4 \times (\_\_\,e) = \_\_\,e$.

> [!check]- Answer & Why  
> $q_{net} = 0 - 4 \times (-1\,e) = +4\,e$. Removing negative charge leaves a surplus of positive charge, so subtracting a negative raises the total.

#### How strong is the force?

Think of a spray-paint nozzle. The same puff of paint travels outward and covers a larger area the farther it goes.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 400 220" role="img" aria-label="Spreading over 1, 4 and 9 tiles (svg_diagram)" style="max-width:400px;width:100%">  
<title>Spreading over 1, 4 and 9 tiles (svg_diagram)</title>  
<g fill="none" stroke="currentColor" stroke-width="1.5">  
<path d="M20 110 L320 65 M20 110 L320 155" stroke-dasharray="4 4" />  
<rect x="105" y="95" width="30" height="30" />  
<rect x="190" y="80" width="60" height="60" /><path d="M220 80 V140 M190 110 H250" />  
<rect x="275" y="65" width="90" height="90" /><path d="M305 65 V155 M335 65 V155 M275 95 H365 M275 125 H365" />  
</g>  
<circle cx="20" cy="110" r="5" fill="currentColor" />  
<g fill="currentColor" font-size="13" text-anchor="middle">  
<text x="120" y="178">r: 1 tile</text><text x="220" y="178">2r: 4 tiles</text><text x="320" y="178">3r: 9 tiles</text>  
<text x="200" y="210">Schematic of spreading (svg_diagram)</text>  
</g>  
</svg>

At twice the distance, the patch is twice as wide **and** twice as tall, so each tile gets $\frac14$ as much. Electric force weakens in the same pattern. The paint is only a picture of the geometry, since charges do not spray anything. The pattern itself is established by measurement.

| Separation | $r$ | $2r$ | $3r$ | $4r$ |
| --- | --- | --- | --- | --- |
| Force | $F$ | $F/4$ | $F/9$ | $F/16$ |

**Coulomb's law** puts charge and distance together:

$$
F = k\,\frac{|q_1\, q_2|}{r^2}
$$

- $F$ is the size of the force on **each** charge.
- $q_1$ and $q_2$ are the two net charges. The bars $|\ |$ mean "drop the sign". The signs decide direction separately.
- $r$ is the distance between their centres.
- $k = 8.99 \times 10^{9}$ N·m²/C² is a measured constant.

#### Worked example: a number by hand

Charges of $+1.0\ \mu$C and $-1.0\ \mu$C are 0.10 m apart.

1. **Direction:** the signs are unlike, so they attract.
2. **Convert:** $1.0\ \mu\text{C} = 1.0 \times 10^{-6}$ C.
3. **Substitute:**

   $$
   F = \left(8.99 \times 10^{9}\ \tfrac{\text{N·m}^2}{\text{C}^2}\right)\frac{(1.0 \times 10^{-6}\ \text{C})(1.0 \times 10^{-6}\ \text{C})}{(0.10\ \text{m})^2}
   $$
4. **Compute:** the units C² and m² cancel, leaving $F = 0.899$ N, which rounds to **0.90 N**.

#### Scaling without recalculating

Multiply $q_1$ by $a$, $q_2$ by $b$, and the distance by $c$:

$$
F_{new} = k\,\frac{(a\,q_1)(b\,q_2)}{(c\,r)^2} = \frac{a\,b}{c^2}\left(k\,\frac{q_1 q_2}{r^2}\right) = \frac{ab}{c^2}\,F_{old}
$$

Here $q_1$, $q_2$, $a$ and $b$ stand for sizes, with signs dropped.

**Worked example.** A 36-unit repulsion has one charge doubled and the separation tripled. Then $a = 2$, $b = 1$, $c = 3$. The factor is $\frac{2 \times 1}{3^2} = \frac29$, so $F = 36 \times \frac29 = 8$ units. It is still repulsion, because no sign changed.

> [!question] Faded example  
> Two charges attract with 20 units of force. One charge is tripled in size, the other has its sign flipped (same size), and the separation is doubled. Fill in: $a = \_$, $b = \_$, $c = \_$, new force $= \_$, direction $= \_$.

> [!check]- Answer & Why  
> $a = 3$, $b = 1$, $c = 2$. The factor is $\frac{3}{4}$, so the force is **15 units**. The direction changes to **repulsion**: the charges started unlike, and flipping one makes them like. The flip affects direction only, not size.

---

### First-Principles Mechanism & Misconceptions

**Why a product, $q_1 q_2$?** Picture each unit of charge in one object acting on each unit in the other. With 2 units facing 3 units, there are $2 \times 3 = 6$ pairings.

**Why do both feel the same size of force?** Both are described by the same pairings and the same distance. A +10 charge and a +1 charge push each other equally hard.

#### Misconception 1: "The force grows as charges move apart"

- **Predict:** A stretched rubber band pulls harder the more you stretch it. Will two opposite tape strips do the same?
- **Refute:** Bring the strips closer and they bend toward each other more. Move them apart and the bending fades.
- **Repair:** Electric force is not a rubber band. It falls off as $1/r^2$.

#### Misconception 2: "A neutral object has no charge, so it cannot be attracted"

> [!question] Predict  
> You rub a balloon so it becomes negative, then hold it near a tiny neutral scrap of paper. What happens?

> [!check]- Answer & Why  
> **The scrap is pulled to the balloon.** The diagram below gives the cause.

```mermaid
flowchart TD
    A["Negative balloon comes near neutral paper"] --> B["Electrons in the paper shift slightly away from the balloon"]
    B --> C["Near side of paper leans positive"]
    B --> D["Far side of paper leans negative"]
    C --> E["Pull on near positive charge: closer, so stronger"]
    D --> F["Push on far negative charge: farther, so weaker"]
    E --> G["Pull beats push: paper moves to balloon"]
    F --> G
```

**Repair:** Neutral means equal amounts of + and −, and their **arrangement** can be uneven. The net charge stays zero throughout.

A simplified model shows the size of the effect. Put $+1$ unit of paper charge 1.0 cm from the balloon and $-1$ unit 1.2 cm away. Compared with the force at 1.0 cm, the pull is $1.00$ and the push is $1/1.2^2 = 0.69$. The pull wins.

#### Boundary conditions

| Situation | Does the simple law apply? |
| --- | --- |
| Small, still charges in vacuum or air | **Yes**, this is its home ground |
| Evenly charged spheres that do not disturb each other's charge | Yes, with $r$ measured centre to centre |
| Large, close, irregular objects | Not with a single $r$ |
| Charges in water | The direction rule holds, but the force is roughly 80 times weaker |
| Fast-moving charges | Extra effects appear (magnetism) |
| Inside atoms | Only as an approximate guide |

**A preview of the atom case** (you do not need to master it yet). An **atom** is a tiny building block of matter, with a small positive centre called the **nucleus** and electrons around it. Inner electrons partly hide the nucleus from outer ones, which is called **shielding**.

For a nucleus of $+3e$ with two inner electrons, signed addition suggests an outer electron "feels" about $(+3) + (-2) = +1$, in units of $e$. This is called the **effective charge**. The better value is about $+1.3$, because electrons are spread-out clouds and the outer one spends some time inside the inner ones. So there is no single exact $r$ or perfect shielding. Coulomb's law tells you the trend, and later units add the quantum rules.

---

### Contrasting Cases

Start with two positive charges and change one thing at a time.

| Case | Change | Size factor | Direction |
| --- | --- | --- | --- |
| A | Double one charge | $\times 2$ | repel |
| B | Double both charges | $\times 4$ | repel |
| C | Double the distance | $\times \frac14$ | repel |
| D | Double both charges **and** the distance | $\times 1$ | repel |
| E | Flip one sign | $\times 1$ | **attract** |

**Non-example:** Two magnets also attract "opposites" (north and south poles). A magnetic pole is **not** an electric charge, so you cannot label north as $+$ and put it into Coulomb's law.

> [!question] Contrast  
> Why does Case D leave the force unchanged, while doubling just one charge and the distance would not?

> [!check]- Answer & Why  
> In D the factor is $\frac{2 \times 2}{2^2} = 1$. With only one charge doubled it is $\frac{2 \times 1}{2^2} = \frac12$. Distance is squared, so it takes two doublings of charge to offset one doubling of distance.

---

### Exit Check (Unassisted Production)

Close the notes. Write and sketch by hand.

> [!question] 1. Mechanism recall  
> State the direction rule and Coulomb's law. Then explain in 2 or 3 sentences why a neutral scrap can be attracted to a charged rod.

> [!check]- Answer & Why  
> Like charges repel and unlike charges attract. $F = k|q_1q_2|/r^2$. The rod shifts the charge inside the scrap so that the unlike kind is nearer and the like kind is farther. The nearer pull is stronger than the farther push, even though the net charge is zero.

> [!question] 2. Discrimination  
> Give the direction for each pair and rank the forces from largest to smallest. Charges and distances are in relative units.  
> A: $+2, +2$ at $r = 2$  
> B: $+1, -6$ at $r = 3$  
> C: $-3, -1$ at $r = 1$

> [!check]- Answer & Why  
> A repels with relative size $4/4 = 1$. B attracts with $6/9 = 0.67$. C repels with $3/1 = 3$. The ranking is **C > A > B**. B has the largest product of charges but is not the strongest, because its distance is squared.

> [!question] 3. Novel transfer (with sketches)  
> Two identical small metal balls carry $+6$ and $-2$ units. Metal lets charge move freely. You touch them together, so they share the net charge equally, and then return them to their original separation. Sketch the force arrows before and after. By what factor does the force size change?

> [!check]- Answer & Why  
> **Before:** unlike charges, so the arrows point toward each other. The product is $6 \times 2 = 12$.  
> **After:** the net charge is $(+6) + (-2) = +4$, so each ball has $+2$. The arrows now point apart. The product is $2 \times 2 = 4$.  
> The distance is the same, so the force is **$\frac13$ as large** and has changed from attraction to repulsion. Each arrow in a given sketch has the same length, since both balls feel the same size of force.

> [!question] 4. Spiral link: percent and ratio (ch00.it03)  
> (a) The separation between two charges increases by 50%. What percent of the original force remains?  
> (b) The force must drop to $\frac{1}{25}$ of its original value by changing only the distance. By what factor must the distance change?

> [!check]- Answer & Why  
> (a) $c = 1.5$, so the fraction is $1/1.5^2 = 1/2.25 = 0.444$, or about **44%** remaining. It is not 50%, because the distance factor is squared.  
> (b) Solve $1/c^2 = 1/25$. This gives $c = 5$, so the separation must be **5 times** as large.

**Gate:** You are ready to move on if you can get the directions, the ×2 case and the ÷9 case (triple the distance) correct with a sketch and no notes. If not, redo the two faded examples and then question 3.

---

### Retention Anchors

**Primitives**

- There are two kinds of charge, + and −.
- Net charge is the signed sum.
- $F = k|q_1q_2|/r^2$.

**Causal edges**

- Same signs → repel. Opposite signs → attract.
- One charge ×2 → force ×2.
- Distance ×2 → force ÷4. Distance ×3 → force ÷9.
- Nearby charge → uneven arrangement in a neutral object → net attraction.

**Refuted misconceptions**

- ✗ "Farther apart means stronger." ✓ The force falls as $1/r^2$.
- ✗ "Neutral means no charge." ✓ It means equal + and −, which can be unevenly arranged.

**Boundary:** The law is exact for still point charges in vacuum. Inside atoms, treat it as an effective-charge guide.

## Potential Energy, Stability, and Energy-versus-Distance Curves

## Potential Energy, Stability, and Energy-versus-Distance Curves

### Advance Organizer

**Where this fits.** Chemistry is the study of how pieces of matter stick together, come apart, and rearrange. Every "sticking" question has the same two halves: *which arrangement is preferred?* and *how much energy does it cost to change it?* Last unit gave you the force between two charges (Coulomb's law: force ∝ q₁q₂ / r², opposite charges attract, like charges repel). A force tells you the push at one instant. This unit turns that push into an **energy picture** you can read off a graph. Later units reuse this exact graph for the pull between pieces of matter.

**Refresher (one line each).**

- *Coulomb's law:* bigger charges and shorter distances give a stronger push or pull.
- *Reading a graph:* find your x-value on the bottom axis, go straight up to the curve, then read across to the y-axis.

**Three new ideas, each defined where it first appears:**

1. Potential energy: energy stored in an arrangement.
2. Stability: tending toward lower potential energy.
3. The energy-versus-separation curve: where its lowest point sits and how deep it goes.

> [!question] Entry Prediction  
> A positive charge and a negative charge start far apart and are released. As they move toward each other, does the energy stored in the arrangement go **up** or **down**? And if it changes, where does that energy go?
>
> > [!check]- Answer & Why  
> > It goes **down**. Opposite charges attract, so they speed up as they approach. The stored energy is converted into energy of motion. When the pair meets and settles, that motion is handed to the surroundings as heat. A stored-energy decrease always shows up somewhere else, because energy is moved around, not erased.

### Intuition to Formalism (Concreteness Fading)

**Concrete: a book and a shelf.** Lift a 1 kg bag of sugar about 10 cm and you have stored roughly **1 joule (J)** in the arrangement "bag above table". Lift it 1 m and you store roughly 10 J. Let go, and the bag speeds up as it falls: the stored energy turns into motion.

Units: a **kilojoule (kJ)** is 1000 J. Converting with a factor equal to 1:

$$
10\ \text{J} \times \frac{1\ \text{kJ}}{1000\ \text{J}} = 0.010\ \text{kJ}
$$

**Potential energy** is energy stored in the *arrangement* of objects, meaning where they sit relative to each other. It is measured in J or kJ.

**Stability, concretely.** A ball in a bowl sits at the lowest point. Nudge it and it rolls back. Lift it up the side and it must be pushed against the slope. The bottom is **stable** because every nearby arrangement has *higher* potential energy. Getting there releases energy. Leaving costs energy.

**Now the charges.** Two *opposite* charges behave like the falling bag: approaching releases energy, so the arrangement gets lower. Two *like* charges behave like a squeezed spring: pushing them together stores energy.

**Zero reference.** Energy needs a starting line. We set "very far apart" to $0$. Since opposite charges release energy as they approach, every closer arrangement is *below* zero. A negative value means "lower than the far-apart reference", not "less than nothing".

**Representational: a table for a hypothetical pair, X.** Energy is in units of $10^{-19}\ \text{J}$.

| Separation $r$ (pm) | 100 | 150 | 200 | 250 | 300 | 400 | 600 | 1000 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Energy ($10^{-19}$ J) | +9.0 | −2.0 | **−5.5** | −4.7 | −4.0 | −3.0 | −2.0 | −1.2 |

Here 1 pm is $10^{-12}$ m (pico, which you already know).

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 330" role="img" aria-label="Potential energy versus separation for an attracting pair, with minimum at 200 pm and well depth 5.5e-19 J" style="max-width:100%;height:auto;font-family:sans-serif;font-size:11px">  
<title>Energy versus separation for an attracting pair (svg_diagram)</title>  
<line x1="60" y1="20" x2="60" y2="290" stroke="currentColor" />  
<line x1="60" y1="290" x2="505" y2="290" stroke="currentColor" />  
<line x1="60" y1="183" x2="505" y2="183" stroke="currentColor" stroke-dasharray="2 4" opacity="0.6" />  
<text x="52" y="187" text-anchor="end">0</text>  
<text x="52" y="64" text-anchor="end">+8</text>  
<text x="52" y="278" text-anchor="end">−6</text>  
<text x="14" y="160" transform="rotate(-90 14 160)" text-anchor="middle">Potential energy (×10⁻¹⁹ J)</text>  
<line x1="60" y1="290" x2="60" y2="295" stroke="currentColor" />  
<line x1="148" y1="290" x2="148" y2="295" stroke="currentColor" />  
<line x1="280" y1="290" x2="280" y2="295" stroke="currentColor" />  
<line x1="500" y1="290" x2="500" y2="295" stroke="currentColor" />  
<text x="60" y="308" text-anchor="middle">0</text>  
<text x="148" y="308" text-anchor="middle">200</text>  
<text x="280" y="308" text-anchor="middle">500</text>  
<text x="500" y="308" text-anchor="middle">1000</text>  
<text x="282" y="324" text-anchor="middle">Separation r (pm)</text>  
<path d="M104 45 C 115 130, 130 255, 148 267 C 165 262, 180 252, 192 244 S 220 233, 236 229 S 300 217, 324 214 S 440 203, 500 201" fill="none" stroke="currentColor" stroke-width="2" />  
<circle cx="148" cy="267" r="4" fill="currentColor" />  
<line x1="148" y1="267" x2="148" y2="290" stroke="currentColor" stroke-dasharray="3 3" />  
<line x1="148" y1="267" x2="480" y2="267" stroke="currentColor" stroke-dasharray="3 3" />  
<line x1="470" y1="186" x2="470" y2="264" stroke="currentColor" />  
<polyline points="466,192 470,184 474,192" fill="none" stroke="currentColor" />  
<polyline points="466,258 470,266 474,258" fill="none" stroke="currentColor" />  
<text x="462" y="259" text-anchor="end">well depth = 5.5 × 10⁻¹⁹ J</text>  
<text x="116" y="40">squeezed: energy climbs steeply</text>  
<text x="495" y="172" text-anchor="end">far apart: energy → 0 (reference)</text>  
<text x="156" y="282">minimum at 200 pm</text>  
</svg>

**Abstract invariant (read this every time):**

1. **Position of the minimum** = the **equilibrium separation**, the distance where the pair settles.
2. **Depth of the minimum below the zero line** = the **well depth**, the energy that must be *supplied* to pull the pair completely apart.
3. **Energy released or needed for any move** $= E_{\text{start}} - E_{\text{end}}$. A positive result means energy is released. A negative result means that much must be supplied.

### Worked Example (Reading Pair X Completely)

**Task:** Using the table above, find (a) the equilibrium separation, (b) the energy to pull the pair apart, in J and kJ, (c) the energy released when the pair moves from 600 pm to 200 pm.

**Step 1: Find the lowest value.** Scan the energy row. The most negative entry is $-5.5 \times 10^{-19}\ \text{J}$, at $r = 200\ \text{pm}$. *Why:* the lowest energy is the arrangement the pair settles into. So the equilibrium separation is **200 pm**, which is $200 \times 10^{-12}\ \text{m} = 2.00 \times 10^{-10}\ \text{m}$.

**Step 2: Well depth.** The pair must climb from $-5.5 \times 10^{-19}\ \text{J}$ up to the far-apart reference of $0$.

$$
0 - (-5.5 \times 10^{-19}\ \text{J}) = 5.5 \times 10^{-19}\ \text{J}
$$

*Why subtract:* energy needed = (energy you end at) − (energy you start at). Converting with the factor equal to 1:

$$
5.5 \times 10^{-19}\ \text{J} \times \frac{1\ \text{kJ}}{1000\ \text{J}} = 5.5 \times 10^{-22}\ \text{kJ}
$$

**Step 3: Energy released, 600 pm → 200 pm.** Start $= -2.0$, end $= -5.5$ (both $\times 10^{-19}$ J).

$$
E_{\text{start}} - E_{\text{end}} = (-2.0) - (-5.5) = +3.5 \times 10^{-19}\ \text{J}
$$

*Why the sign matters:* the result is positive, so energy is **released** (the energy dropped). Going back out from 200 pm to 600 pm would *cost* $3.5 \times 10^{-19}\ \text{J}$.

**Step 4: Sanity check against the picture.** 600 pm is on the shallow right slope and 200 pm is at the bottom. Sliding downhill releases energy, so a positive answer is what we expect.

**Faded Example 1 (you fill in two steps).** Pair X moves from 300 pm to 150 pm. Energy at 300 pm is ____ and at 150 pm is ____. The change $E_{\text{start}} - E_{\text{end}}$ is ____. Is energy released or supplied?

> [!question] Faded Example 1  
> Complete the blanks and decide: released or supplied?
>
> > [!check]- Answer & Why  
> > Start $= -4.0$, end $= -2.0$ (both $\times 10^{-19}$ J). $E_{\text{start}} - E_{\text{end}} = (-4.0) - (-2.0) = -2.0 \times 10^{-19}\ \text{J}$. The negative sign means **2.0 × 10⁻¹⁹ J must be supplied**. This move climbs the steep left slope, away from the bottom, so it costs energy.

**Faded Example 2 (you do all the steps).**

> [!question] Faded Example 2  
> Pair X sits at 400 pm. (a) What is the lowest energy it can reach on this curve? (b) How much energy is released getting there? (c) Express (b) in kJ.
>
> > [!check]- Answer & Why  
> > (a) The lowest value is $-5.5 \times 10^{-19}$ J at 200 pm. (b) $(-3.0) - (-5.5) = +2.5 \times 10^{-19}\ \text{J}$ released, positive because the energy dropped. (c) $2.5 \times 10^{-19}\ \text{J} \times \frac{1\ \text{kJ}}{1000\ \text{J}} = 2.5 \times 10^{-22}\ \text{kJ}$. Both inputs have two significant figures, so keep two.

### First-Principles Mechanism & Misconceptions

**Why do systems drift to lower energy?** It is not that objects "want" anything. The mechanism has three links:

1. Opposite charges feel a pull (Coulomb). As they approach, the pull makes them **speed up**, so stored energy becomes motion.
2. The moving pieces bump into their surroundings and hand that motion over as **heat**.
3. Once the energy has left, the pair cannot climb back out by itself. It stays low.

"Lower energy is preferred" is shorthand for "the energy has gone somewhere else and isn't coming back unaided".

**Why a minimum, not a free-fall to $r=0$?** At long range the pull dominates, and the attraction energy follows the same ingredients as Coulomb's law: bigger charges and shorter distances give more. In symbols it is proportional to $q_1 q_2 / r$, with $r$ to the *first* power (stated here without derivation). Check it on Pair X: from 600 pm to 300 pm the distance halves and the energy doubles, from −2.0 to −4.0. When the two get *very* close, they start crowding each other and push back hard. That push-back produces the steep left wall. The minimum is where pull and push-back balance.

**Boundary conditions.** "Seek lower energy" is a **tendency, not a guarantee**:

- A **barrier** can block it. A woodpile sits unlit for years even though burnt leftovers would be lower in energy. It needs a spark to start.
- A second effect you will meet later, which favours spread-out, disordered arrangements, can sometimes outweigh the energy preference.
- This unit's curve describes **one pair only**. Real situations add many pieces and many pulls.

#### Misconception 1: "Stable means unreactive"

> [!question] Predict  
> Pair X at 200 pm is "stable". Does that mean it can never be pulled apart or changed?
>
> > [!check]- Answer & Why (Refute)  
> > No. It is stable only *relative to the alternatives*: it is lower in energy than the same pair far apart. A knock delivering $5.5 \times 10^{-19}$ J would separate it. The woodpile shows the reverse case: burnt leftovers are lower in energy, so burning is "downhill", yet the wood stays put because of a barrier.

**Repair:** *stable* is a statement about **energy** (lower than the alternative). *Unreactive* is a statement about **barriers** (how hard it is to get started). The two are independent.

#### Misconception 2: "Pulling attracted objects apart releases energy"

> [!question] Predict  
> Two opposite charges sit at 200 pm. You drag them to 600 pm. Is energy released or supplied?
>
> > [!check]- Answer & Why (Refute)  
> > **Supplied**: $E_{\text{start}} - E_{\text{end}} = (-5.5) - (-2.0) = -3.5 \times 10^{-19}\ \text{J}$, so 3.5 × 10⁻¹⁹ J must come from you. This is the bag of sugar lifted back onto the shelf. Falling together released energy, so un-falling must pay it back.

**Repair:** approaching a *pulling* partner releases energy, and separating it costs the same amount.

### Contrasting Cases

All energies are in $10^{-19}$ J. Pair Y has opposite charges twice as large as X's. Pair Z has **like** charges.

|  | Pair X (opposite) | Pair Y (opposite, bigger charges) | Pair Z (like) *non-example* |
| --- | --- | --- | --- |
| Energy at 600 pm | −2.0 | −4.0 | +2.0 |
| Energy at 300 pm | −4.0 | −8.0 | +4.0 |
| Lowest listed value | −5.5 at 200 pm | −11.0 at 150 pm | none; it keeps rising as $r$ shrinks |
| Energy to pull fully apart | 5.5 | ≥ 11.0 | 0; it separates on its own |
| Behaviour | settles near 200 pm | settles near 150 pm | pushed apart, no equilibrium |

**What to notice:**

- X and Y have the same shape and differ in scale. Doubling the charge product doubles the attraction energy at a given distance (the $q_1q_2$ in the rule above). A bigger pull means a deeper well.
- Z is the **non-example**: no minimum means no preferred separation. Moving apart *releases* energy, so a like pair is not a "bound" pair at all.
- Without a minimum there is no well depth. The idea only applies to curves that dip below zero.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In your own words, explain (a) why opposite charges settle at a particular separation instead of collapsing to zero distance, and (b) where the released energy goes.
>
> > [!check]- Answer & Why  
> > (a) Long-range attraction pulls them in, but at very short range crowding pushes back steeply. The minimum is where the two balance. (b) Stored energy becomes motion, and the motion is handed to the surroundings as heat. That is why the pair stays settled rather than bouncing back out.

> [!question] 2. Discrimination  
> Energies in $10^{-19}$ J at 100, 200, 400, 800 pm. Pair P: +5, −4, −2, −1. Pair Q: +20, +6, +3, +1.5. Pair R: +8, −9, −5, −2.5 (R's lowest listed value is at 200 pm). (a) Which pair is *not* bound? (b) Which of the other two needs more energy to pull apart, and at least how much? (c) True or false: "P is stable, so it cannot be separated."
>
> > [!check]- Answer & Why  
> > (a) **Q**: its energy is positive everywhere and keeps falling as the pair separates, so there is no minimum. (b) **R**: its lowest listed value is −9 versus −4 for P, so it needs at least $9 \times 10^{-19}$ J. "At least" because the true minimum could lie between listed points. (c) **False**: stable only means lower than the separated alternative, and $4 \times 10^{-19}$ J supplied separates it.

> [!question] 3. Novel transfer  
> A pair W has its minimum at 120 pm with well depth $8.0 \times 10^{-19}$ J. (a) What energy, in J and kJ, separates one pair completely? (b) 1000 pairs fall together from far apart to 120 pm. How much energy is released in total, in J? (c) Is energy released or supplied for each pair going from 120 pm to 300 pm?
>
> > [!check]- Answer & Why  
> > (a) $8.0 \times 10^{-19}\ \text{J}$, and $8.0 \times 10^{-19}\ \text{J} \times \frac{1\ \text{kJ}}{1000\ \text{J}} = 8.0 \times 10^{-22}\ \text{kJ}$. (b) Falling to the bottom releases exactly the well depth per pair: $1000 \times 8.0 \times 10^{-19} = 8.0 \times 10^{-16}\ \text{J}$. The 1000 is a counted (exact) number, so two significant figures stay. (c) **Supplied**: moving away from the minimum raises the energy.

> [!question] 4. Spiral link: Coulomb's law (ch00.it06)  
> At a fixed separation, one charge in an opposite-charge pair is doubled. (a) What happens to the Coulomb *force*? (b) Using the rule that attraction energy ∝ $q_1q_2/r$, what happens to the attraction energy at that separation? (c) If the separation doubles instead, the force changes by what factor, and the energy by what factor? Check the energy against Pair X's 300 pm and 600 pm values.
>
> > [!check]- Answer & Why  
> > (a) The force doubles (force ∝ $q_1 q_2$). (b) The energy also doubles. This is why Pair Y is twice as deep as X in the tail. (c) Force ∝ $1/r^2$, so doubling $r$ gives $1/4$ of the force. Energy ∝ $1/r$, so it gives $1/2$. Pair X confirms this: −4.0 at 300 pm becomes −2.0 at 600 pm. Energy fades more gently than force because it accumulates the pull over the whole approach.

### Retention Anchors

**Primitives**

- Potential energy = energy stored in an arrangement (J; 1 kJ = 1000 J).
- Stable = lower in energy than the alternative arrangement.
- Equilibrium separation = position of the curve's minimum.
- Well depth = energy supplied to pull the pair from the minimum to far apart (zero reference).

**Causal edges**

- Opposite charges approach → stored energy becomes motion → heat leaves to the surroundings → the pair stays low.
- Long-range attraction + short-range push-back → a minimum.
- Bigger charge product → deeper well. Same sign → no well.
- Energy released for a move = $E_{\text{start}} - E_{\text{end}}$. Positive means released, negative means supplied.

**Refuted misconceptions**

- *Stable ≠ unreactive.* Stability is about energy. Reactivity is about barriers.
- *Pulling attracted objects apart costs energy.* It never releases it.

**Boundary:** "seek lower energy" is a tendency. Barriers and a disorder effect (a later topic) can block or reverse it.

**Next:** ch00.it08 covers how several pushes and pulls acting in different directions combine, which you will need once more than one pair is involved.

## Arrows That Add: Vectors, Symmetry, and Angles

## Arrows That Add: Vectors, Symmetry, and Angles

### Advance Organizer

**Where you are:** This is the last tool in the pre-training chapter, before we move to waves and light. Chemistry will later ask questions like "do these pushes and pulls on a molecule cancel, or is there a leftover?" You cannot answer that with plain arithmetic alone, because a push has a *direction* as well as a size.

**What you already have (quick refreshers):**

- *Basic arithmetic with a calculator:* you can add, subtract, multiply, and divide whole numbers, fractions, and decimals.
- *Reading x-y graphs:* you can find a point from its horizontal (x) and vertical (y) values.
- *Signed addition:* you have already added positive and negative charges, where $+3$ and $-3$ cancel to $0$.

**The problem this unit solves:** Two ropes pull on a ring. Does the ring move? The answer depends on both *how hard* and *which way* each rope pulls. By the end of this unit you will add arrows, predict cancellation by symmetry, and know exactly when cancellation fails.

**New terms (each defined when it first appears):** *vector*, *head-to-tail addition*, *symmetric cancellation*.

---

> [!question] Entry Prediction  
> Three friends pull on one ring with ropes lying flat on a table. Each pulls with exactly **10 newtons** (N, a unit of force). Friend A pulls to the right. Friend B pulls to the left.
>
> **(a)** What is the net pull on the ring from A and B together?  
> **(b)** A third friend C joins and pulls to the right with 10 N. What is the net pull now, and in which direction?
>
> Commit to numbers and directions before opening the answer.
>
> > [!check]- Answer & Why  
> > **(a)** The net pull is **0 N**. The two pulls have equal size and opposite directions, so each undoes the other, just like $+10$ and $-10$.
> >
> > **(b)** The net pull is **10 N to the right**. A and B still cancel, and C is left over. If you answered "30 N" you added lengths and ignored direction. This unit is about why that is wrong.

---

### Concrete-to-Abstract Model

#### Step 1: A grounded case, a walk

You walk **3 m east**, then **4 m north**. How far are you from where you started?

If you only add the distances, you get $3 + 4 = 7$ m. But that is the length of the path you walked, not your distance from the start. Picture it on graph paper: you end up at the point $(3, 4)$. The straight line from the start to that point is the hypotenuse of a right triangle with sides 3 and 4, so its length is $\sqrt{3^2 + 4^2} = \sqrt{25} = 5$ m.

So the "sum" of the two walks is **5 m in a northeast-ish direction**, not 7 m. Direction changed the answer.

#### Step 2: Name the idea

A **vector** is a quantity that has both a **magnitude** (how big, with units) and a **direction** (which way). We draw a vector as an **arrow**: the arrow's length shows the magnitude and the arrow's pointing shows the direction.

A plain number such as "10 N" has magnitude only. A vector says "10 N *at 0°*," where angles in degrees are measured counterclockwise from the positive x direction (the "3 o'clock" direction, to the right).

| Direction | Angle |
| --- | --- |
| right (east) | 0° |
| up (north) | 90° |
| left (west) | 180° |
| down (south) | 270° |

#### Step 3: Head-to-tail addition (the structural picture)

To add two vectors graphically:

1. Draw the first arrow.
2. Start the second arrow at the **head** (pointed end) of the first, which is why this is called **head-to-tail**.
3. The sum is the arrow from the **tail** of the first to the **head** of the last.

(svg_diagram) Head-to-tail addition of 3 m east and 4 m north:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 260" role="img" aria-label="(svg_diagram) Head-to-tail addition: a 3 east arrow, then a 4 north arrow, with a 5-long sum arrow from the start to the end">  
 <g stroke="currentColor" fill="none" stroke-width="2">  
 <line x1="40" y1="210" x2="190" y2="210" marker-end="url(#ah)" />  
 <line x1="190" y1="210" x2="190" y2="30" marker-end="url(#ah)" stroke-dasharray="0" />  
 <line x1="40" y1="210" x2="188" y2="34" stroke-dasharray="6 4" marker-end="url(#ah)" />  
 </g>  
 <g fill="currentColor" font-size="14" font-family="sans-serif">  
 <text x="95" y="232">A: 3 m at 0°</text>  
 <text x="198" y="125">B: 4 m at 90°</text>  
 <text x="52" y="110">Sum: 5 m</text>  
 <text x="20" y="214">start</text>  
 </g>  
</svg>

*Reading the diagram:* the solid arrows are the two walks placed head-to-tail. The dashed arrow is their sum, drawn from the very start to the very end.

#### Step 4: The same thing by numbers (x-y components)

Drawing is slow. A faster method splits every arrow into an **x part** (how far right or left) and a **y part** (how far up or down). These parts are called **components**. Then you add all the x parts together and all the y parts together, which is ordinary signed arithmetic.

For an arrow of magnitude $M$ at angle $\theta$:

$$
x = M\cos\theta \qquad y = M\sin\theta
$$

(Press the `cos` and `sin` keys on your calculator, set to **degrees**.)

For a few angles you can skip the calculator:

| Angle $\theta$ | $\cos\theta$ | $\sin\theta$ |
| --- | --- | --- |
| 0° | 1 | 0 |
| 90° | 0 | 1 |
| 180° | −1 | 0 |
| 270° | 0 | −1 |
| 120° | −0.5 | 0.866 |
| 240° | −0.5 | −0.866 |

Then the sum's magnitude comes from the right-triangle rule:

$$
|\text{sum}| = \sqrt{(\text{total } x)^2 + (\text{total } y)^2}
$$

#### Step 5: Symmetry as a shortcut

Now the key idea for chemistry. Suppose **equal** arrows (same magnitude) are spread around a point at equal angle gaps:

- **Two arrows, 180° apart:** $x$ parts are $+M$ and $-M$, $y$ parts are $0$. The sum is $0$.
- **Three arrows, 120° apart:** this is the idea we check below. The sum is $0$.
- **Four arrows, 90° apart:** opposite pairs cancel, so the sum is $0$.

**Invariant:** *Equal arrows in a perfectly symmetric arrangement sum to zero.*

**Boundary condition:** this needs **both** conditions at once. The magnitudes must be equal **and** the spacing must be exactly symmetric. Remove one arrow, shorten one arrow, or nudge one angle, and a net arrow remains.

(svg_diagram) Three equal arrows at 120° spacing:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 300 280" role="img" aria-label="(svg_diagram) Three equal arrows from one point at 0, 120 and 240 degrees; they sum to zero">  
 <g stroke="currentColor" fill="none" stroke-width="2.5">  
 <line x1="140" y1="140" x2="250" y2="140" marker-end="url(#ah2)" />  
 <line x1="140" y1="140" x2="85" y2="45" marker-end="url(#ah2)" />  
 <line x1="140" y1="140" x2="85" y2="235" marker-end="url(#ah2)" />  
 </g>  
 <g fill="currentColor" font-size="14" font-family="sans-serif">  
 <text x="255" y="145">1 at 0°</text>  
 <text x="40" y="38">2 at 120°</text>  
 <text x="40" y="255">3 at 240°</text>  
 </g>  
</svg>

---

### Worked -> Faded Practice + Misconception Repair

#### Worked Example: Add 6 N at 0° and 8 N at 90°

**Step 1: Split each arrow into components.**

- Arrow 1 (6 N at 0°): $x = 6\cos 0° = 6(1) = 6$, $y = 6\sin 0° = 0$.
- Arrow 2 (8 N at 90°): $x = 8\cos 90° = 8(0) = 0$, $y = 8\sin 90° = 8(1) = 8$.

*Why:* breaking arrows into x and y parts turns a direction problem into two separate signed-number additions.

**Step 2: Add the x parts and the y parts separately.**

- Total $x = 6 + 0 = 6$ N
- Total $y = 0 + 8 = 8$ N

*Why:* x-direction pushes cannot cancel y-direction pushes, because they are at right angles. Each direction is its own bookkeeping column.

**Step 3: Find the sum's magnitude.**

$$
|\text{sum}| = \sqrt{6^2 + 8^2} = \sqrt{36 + 64} = \sqrt{100} = 10 \text{ N}
$$

*Why:* the total x and total y form the two sides of a right triangle, and the sum is its hypotenuse.

**Step 4: Find the direction.** The sum points up and to the right, which is the upper-right quarter of the graph. Its angle from the x axis is $\tan^{-1}(8/6) \approx 53°$.

**Result:** **10 N at about 53°.** Notice that the lengths added to $6 + 8 = 14$ but the true sum is only 10, so adding lengths overcounts whenever the arrows are not pointing the same way.

#### Faded Example: Add 5 N at 0° and 5 N at 180°, plus 5 N at 0°

Steps 1 and 2 are done for you. You finish Step 3.

**Step 1 (done):** Components: Arrow 1 is $(+5, 0)$. Arrow 2 is $(-5, 0)$. Arrow 3 is $(+5, 0)$.

**Step 2 (done):** Total $x = 5 - 5 + 5 = 5$ and total $y = 0$.

> [!question] Faded Step  
> **Step 3:** What is the magnitude and direction of the sum? Then say which arrows cancelled and which did not.
>
> > [!check]- Answer & Why  
> > Magnitude $= \sqrt{5^2 + 0^2} = 5$ N, direction **0°** (to the right).
> >
> > Arrows 1 and 2 are equal and opposite, so they cancel as a pair. Arrow 3 has no partner, so it survives as the net arrow. This is the same logic as the three-friends prediction, now with components confirming it.

#### Misconception Repair

> [!question] Misconception 1: "Adding arrows means adding lengths."  
> A student says: "A 6 N pull and an 8 N pull on the same ring give 14 N." Under what condition is this true, and what is the answer when the pulls are at 90°?
>
> > [!check]- Answer & Why  
> > Lengths add only when the arrows point in the **same direction** (both at 0°, say). At 90° the answer is 10 N (worked example above). If the arrows point in **opposite** directions, the lengths *subtract*: 6 N right and 8 N left give 2 N left. Direction decides whether magnitudes add, partly cancel, or fully cancel.

> [!question] Misconception 2: "Any symmetric-looking arrangement cancels."  
> Three arrows are drawn 120° apart, but their magnitudes are 10 N, 10 N, and 5 N. Do they cancel? Use components, taking the 10 N arrows at 0° and 120° and the 5 N arrow at 240°.
>
> > [!check]- Answer & Why  
> > **No, they do not cancel.**
> >
> > - Arrow at 0°, 10 N: $(10, 0)$
> > - Arrow at 120°, 10 N: $(10 \times -0.5,\ 10 \times 0.866) = (-5,\ 8.66)$
> > - Arrow at 240°, 5 N: $(5 \times -0.5,\ 5 \times -0.866) = (-2.5,\ -4.33)$
> >
> > Total $x = 10 - 5 - 2.5 = 2.5$ and total $y = 0 + 8.66 - 4.33 = 4.33$.
> >
> > Magnitude $= \sqrt{2.5^2 + 4.33^2} = \sqrt{6.25 + 18.75} = \sqrt{25} = 5$ N.
> >
> > The angles were symmetric, but the magnitudes were not equal, so a 5 N net arrow remains. Symmetry of *angles alone* is not enough; both conditions must hold.

---

### Exit Check (Production & Transfer)

> [!question] Exit Check 1: Causal explanation (unaided)  
> Explain in your own words, in two or three sentences, why three equal arrows at 120° spacing sum to zero but the same three arrows with one of them removed do not. Use the words *components* and *cancel*.
>
> > [!check]- Answer & Why  
> > With all three arrows at 0°, 120°, and 240° and equal magnitude $M$, the x components are $M$, $-0.5M$, and $-0.5M$, which total $0$. The y components are $0$, $+0.866M$, and $-0.866M$, which also total $0$. Both component columns cancel, so the sum is zero.
> >
> > If one arrow is removed, its partners are left without the arrows that balanced them. For example, removing the 240° arrow leaves x total $0.5M$ and y total $0.866M$, giving a net arrow of magnitude $M$. Cancellation needs the *complete* symmetric set.

> [!question] Exit Check 2: Novel application (unaided)  
> Four equal pulls of 12 N act on one ring at angles 0°, 90°, 180°, and 270°. Then the 270° pull is cut, leaving three pulls.  
> **(a)** What was the net pull before the cut?  
> **(b)** What is the net pull after the cut, and which direction does it point?
>
> > [!check]- Answer & Why  
> > **(a)** 0 N. The 0° and 180° pulls cancel, and the 90° and 270° pulls cancel.
> >
> > **(b)** After the cut, 0° and 180° still cancel, but the 90° pull (12 N up) has lost its partner. The net pull is **12 N at 90°**, pointing up, which is the direction *opposite* to the missing arrow. Removing one member of a cancelling set leaves an arrow equal and opposite to the removed one.

> [!question] Exit Check 3: Boundary case (unaided)  
> Two arrows are both 10 N, with one at 0° and the other at 90°. A student claims "they're equal, so they cancel." Find the sum and say what is wrong with the claim.
>
> > [!check]- Answer & Why  
> > Components: $(10, 0) + (0, 10) = (10, 10)$. Magnitude $= \sqrt{10^2 + 10^2} = \sqrt{200} \approx 14.1$ N at 45°.
> >
> > The claim fails because equal magnitude alone does not cause cancellation. Cancellation needs the arrows to be exactly **opposite** (180° apart for two arrows). At 90° they act in separate directions, and neither undoes the other.

---

### Retention Anchors

**Core primitives**

- A **vector** has magnitude *and* direction; draw it as an arrow.
- **Head-to-tail:** place the second arrow's tail at the first arrow's head; the sum runs from the first tail to the last head.
- **Components:** $x = M\cos\theta$, $y = M\sin\theta$; add x's with x's and y's with y's, then $|\text{sum}| = \sqrt{x_{\text{tot}}^2 + y_{\text{tot}}^2}$.

**Causal edges**

- Direction decides the sum: same direction adds lengths, opposite directions subtract, right angles combine by the right-triangle rule.
- Equal arrows at 180°, 120°, or 90° spacing cancel because every x column and every y column totals zero.
- Remove one arrow from a cancelling set and the leftover is equal and opposite to the removed arrow.

**Boundary conditions**

- Cancellation needs **equal magnitudes AND exact symmetry**. One unequal, missing, or misplaced arrow leaves a net arrow.
- Lengths add only when arrows point the same way.

**Forward link:** the next unit (ch00.it09) turns to waves and light. Later, when pushes and pulls on a molecule are drawn as arrows, the question "is there a net arrow?" will be answered with exactly the tools you just practised.

## Waves and Light: Wavelength, Frequency, and the Speed Relation

## Waves and Light: Wavelength, Frequency, and the Speed Relation

### Advance Organizer

**Where you are:** this is a pre-training unit on a physical idea that chemistry borrows. Later, chemists use light given off or absorbed by matter to work out what is happening inside it.

**The problem this solves:** radio signals, the warmth you feel from a fire, the colour green and a medical X-ray seem unrelated. They are one kind of wave, and one short equation connects the numbers that describe them.

**Two refreshers:**

- **Unit-factor method:** multiply by a fraction equal to 1, arranged so that the unwanted unit cancels.
- **Isolating an unknown:** do the same operation to both sides of an equation until the unknown stands alone.

> [!question] Entry Prediction  
> Red light and violet light leave the same lamp at the same instant and cross a **vacuum** (space with nothing in it). Red has a repeat length of about 700 nm and violet about 400 nm.
>
> 1. Which one arrives first?
> 2. Which one delivers more waves to a detector each second?
>
> Write both answers and one reason before opening the key.

> [!check]- Answer & Why
>
> 1. **They arrive together.** In a vacuum, all colours of light travel at the same speed.
> 2. **Violet delivers more.** Its waves are shorter, so more of them fit into the stretch of light that arrives in one second.
>
> If you chose "violet arrives first because it has more waves", you treated the number of waves per second as a speed. The next section separates the two.

### Concrete-to-Abstract Model

#### Step 1: A concrete case (a shaken rope)

Stretch a long rope and shake one end up and down steadily. Humps travel along it. The top of each hump is a **crest**, and the bottom of each dip is a **trough**.

Now put a fixed marker beside the rope and measure two things:

- Neighbouring crests are **0.50 m** apart.
- **4.0 crests** pass the marker each second.

How fast does the pattern travel? Each passing crest means another 0.50 m of pattern has gone by.

| Time watched | Crests past the marker | Length of pattern gone by |
| --- | --- | --- |
| 1.0 s | 4 | 4 × 0.50 m = 2.0 m |
| 2.0 s | 8 | 4.0 m |
| 3.0 s | 12 | 6.0 m |

The pattern moves 2.0 m every second, so its speed is **2.0 m/s**. The rope itself does not travel to the far end. Each bit of rope moves up and down while the *pattern* moves along.

#### Step 2: The picture and its names

**Figure 1: Wave anatomy (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 700 260" width="100%" role="img">  
<title>Wave anatomy (svg_diagram)</title>  
<line x1="40" y1="140" x2="600" y2="140" stroke="currentColor" stroke-width="1" stroke-dasharray="4 4" />  
<path d="M60,140 C100,46.7 140,46.7 180,140 C220,233.3 260,233.3 300,140 C340,46.7 380,46.7 420,140 C460,233.3 500,233.3 540,140" fill="none" stroke="currentColor" stroke-width="3" />  
<line x1="120" y1="70" x2="120" y2="35" stroke="currentColor" stroke-dasharray="3 3" />  
<line x1="360" y1="70" x2="360" y2="35" stroke="currentColor" stroke-dasharray="3 3" />  
<line x1="120" y1="42" x2="360" y2="42" stroke="currentColor" stroke-width="1.5" />  
<polygon points="120,42 130,37 130,47" fill="currentColor" />  
<polygon points="360,42 350,37 350,47" fill="currentColor" />  
<text x="240" y="30" text-anchor="middle" font-size="15" fill="currentColor">wavelength λ (crest to next crest)</text>  
<line x1="360" y1="70" x2="590" y2="70" stroke="currentColor" stroke-dasharray="3 3" />  
<line x1="580" y1="70" x2="580" y2="140" stroke="currentColor" stroke-width="1.5" />  
<polygon points="580,70 575,80 585,80" fill="currentColor" />  
<polygon points="580,140 575,130 585,130" fill="currentColor" />  
<text x="590" y="102" font-size="14" fill="currentColor">amplitude</text>  
<text x="590" y="120" font-size="14" fill="currentColor">A</text>  
<text x="80" y="66" text-anchor="middle" font-size="13" fill="currentColor">crest</text>  
<text x="240" y="232" text-anchor="middle" font-size="13" fill="currentColor">trough</text>  
<text x="575" y="160" text-anchor="middle" font-size="12" fill="currentColor">rest line</text>  
<text x="330" y="254" text-anchor="middle" font-size="13" fill="currentColor">position along the rope →</text>  
</svg>

| Name | Symbol | Meaning | Unit | Rope value |
| --- | --- | --- | --- | --- |
| **Wavelength** | $\lambda$ ("lambda") | Length of one full repeat | m | 0.50 m |
| **Amplitude** | $A$ | Height from the **rest line** (undisturbed position) to a crest | depends on the wave | set by how far your hand moves |
| **Frequency** | $\nu$ ("nu") | Full repeats (**cycles**) passing a point each second | hertz, Hz | 4.0 Hz |
| **Period** | $T$ | Time for one full cycle to pass a point | s | 0.25 s |

The **hertz** is a name for "per second": $1\text{ Hz} = 1\text{ s}^{-1} = 1/\text{s}$. The Greek letter $\nu$ looks like the letter $v$, but $\nu$ is frequency and $v$ is speed.

Period and frequency are reciprocals. If 4 crests pass each second, each one takes a quarter of a second:

$$
T = \frac{1}{\nu} = \frac{1}{4.0\text{ s}^{-1}} = 0.25\text{ s}
$$

**Read the horizontal axis first.** On a snapshot (horizontal axis = position), one repeat is the wavelength. On a recording at one point (horizontal axis = time), one repeat is the period.

> [!question] Label check  
> A snapshot of a wave measures 12 cm vertically from crest to trough, and 15 cm horizontally from a crest to the *nearest trough*. Find $A$ and $\lambda$.

> [!check]- Answer & Why  
> $A = 6.0$ cm and $\lambda = 30$ cm. Amplitude is measured from the rest line, which is halfway between crest and trough. A crest to the nearest trough is only half a repeat, so the full wavelength is twice 15 cm.

#### Step 3: The invariant (what always holds)

The rope calculation was "length of one wave × number of waves per second":

$$
v = \lambda\nu \qquad \text{units: } \text{m} \times \text{s}^{-1} = \text{m/s}
$$

**Light** is also a wave, but it needs no rope, water or air. What rises and falls is the electric force that a charge would feel as the light passes, together with a matching magnetic effect. So for light, a wave drawing shows the changing strength of that force, not a wiggly path through space.

Light in a vacuum has a special speed, given the symbol $c$:

$$
c = \lambda\nu, \qquad c = 3.00 \times 10^{8}\text{ m/s}
$$

(The defined value is exactly 299 792 458 m/s. We use it rounded to three significant figures.)

Because $c$ is fixed, wavelength and frequency trade off:

| $\lambda$ | $\nu$ | $\lambda \times \nu$ |
| --- | --- | --- |
| 300 nm | $1.00 \times 10^{15}$ Hz | $3.00 \times 10^8$ m/s |
| 600 nm | $5.00 \times 10^{14}$ Hz | $3.00 \times 10^8$ m/s |
| 1200 nm | $2.50 \times 10^{14}$ Hz | $3.00 \times 10^8$ m/s |

Doubling $\lambda$ halves $\nu$. This is an **inverse** relationship.

#### Step 4: One family, the electromagnetic spectrum

All waves of this electric-and-magnetic kind are called **electromagnetic waves**. The full range, sorted by wavelength, is the **electromagnetic spectrum**. It is one continuous family, and the band names are labels for ranges of it.

| Band (longest λ first) | Approximate wavelength | Approximate frequency (Hz) | Familiar example |
| --- | --- | --- | --- |
| Radio | longer than 1 m | below $3 \times 10^{8}$ | FM broadcasts |
| Microwave | 1 mm to 1 m | $3 \times 10^{8}$ to $3 \times 10^{11}$ | microwave oven |
| Infrared | 700 nm to 1 mm | $3 \times 10^{11}$ to $4.3 \times 10^{14}$ | warmth from a fire |
| Visible | 400 to 700 nm | $4.3 \times 10^{14}$ to $7.5 \times 10^{14}$ | colours you see |
| Ultraviolet | 10 to 400 nm | $7.5 \times 10^{14}$ to $3 \times 10^{16}$ | sunburn |
| X-ray | 0.01 to 10 nm | $3 \times 10^{16}$ to $3 \times 10^{19}$ | bone images |
| Gamma ray | shorter than 0.01 nm | above $3 \times 10^{19}$ | some radioactive sources |

Going **down** the table, wavelength gets shorter and frequency gets higher. The band edges are conventions, not sharp physical walls, and some neighbouring names overlap. Microwaves are often counted as part of radio.

Within visible light the order is red (longest λ), orange, yellow, green, blue, violet (shortest λ). The names help: **infra**red lies *below* red in frequency, and **ultra**violet lies *beyond* violet.

### Worked -> Faded Practice + Misconception Repair

The value of $c$ is in metres per second, so a wavelength must be in **metres** before you use it. Otherwise nm and m will not cancel.

```mermaid
flowchart LR
    A["Wavelength in nm"] -->|"multiply by 10⁻⁹ m / 1 nm"| B["Wavelength in m"]
    B -->|"ν = c ÷ λ"| C["Frequency in s⁻¹ (Hz)"]
    C -->|"λ = c ÷ ν"| B
    B -->|"multiply by 1 nm / 10⁻⁹ m"| A
```

#### Worked Example A: wavelength to frequency

**Green light has λ = 530 nm (three significant figures). Find ν.**

**1. Convert to metres**, so that the length unit matches $c$:

$$
530\text{ nm} \times \frac{10^{-9}\text{ m}}{1\text{ nm}} = 5.30 \times 10^{-7}\text{ m}
$$

**2. Isolate the unknown.** Divide both sides of $c = \lambda\nu$ by $\lambda$:

$$
\nu = \frac{c}{\lambda}
$$

**3. Substitute with units**, so that the units can check your algebra:

$$
\nu = \frac{3.00 \times 10^{8}\text{ m/s}}{5.30 \times 10^{-7}\text{ m}} = 5.66 \times 10^{14}\text{ s}^{-1} = 5.66 \times 10^{14}\text{ Hz}
$$

Metres cancel, leaving "per second", which is right for a frequency.

**4. Check against the spectrum.** The result falls inside the visible range, as green light must.

#### Worked Example B: frequency to wavelength

**An FM station broadcasts at $9.95 \times 10^{7}$ Hz (99.5 on the dial, in millions of hertz). Find λ.**

**1. Rewrite Hz as s⁻¹** so the cancellation is visible: $9.95 \times 10^{7}\text{ s}^{-1}$.

**2. Isolate λ** by dividing both sides of $c = \lambda\nu$ by $\nu$: $\lambda = c/\nu$.

**3. Substitute:**

$$
\lambda = \frac{3.00 \times 10^{8}\text{ m/s}}{9.95 \times 10^{7}\text{ s}^{-1}} = 3.02\text{ m}
$$

**4. Check:** longer than 1 m, so it is a radio wave.

#### Faded Example 1: you supply the steps

> [!question] A microwave oven operates at $2.45 \times 10^{9}$ Hz
>
> 1. Rewrite the frequency: $\nu =$ ______ (unit: ______)
> 2. Rearranged equation: $\lambda =$ ______
> 3. Substitute and calculate: $\lambda =$ ______ m
> 4. Band check: ______

> [!check]- Answer & Why
>
> 1. $\nu = 2.45 \times 10^{9}\text{ s}^{-1}$, because Hz means per second.
> 2. $\lambda = c/\nu$, from dividing both sides by $\nu$.
> 3. $\lambda = (3.00 \times 10^{8}\text{ m/s}) \div (2.45 \times 10^{9}\text{ s}^{-1}) = 0.122$ m, about 12 cm.
> 4. Microwave, since it lies between 1 mm and 1 m.

#### Faded Example 2: less support

> [!question] A violet light has ν = $7.31 \times 10^{14}$ Hz  
> Find its wavelength **in nm**. Only the plan is given: find metres first, then convert.

> [!check]- Answer & Why
>
> $$
> \lambda = \frac{3.00 \times 10^{8}\text{ m/s}}{7.31 \times 10^{14}\text{ s}^{-1}} = 4.10 \times 10^{-7}\text{ m}
> $$
>
>
>
> $$
> 4.10 \times 10^{-7}\text{ m} \times \frac{1\text{ nm}}{10^{-9}\text{ m}} = 410\text{ nm}
> $$
>
> The conversion factor is flipped compared with Example A because now **m** must cancel. A result near 400 nm fits violet.

#### Misconception repair

**Misconception 1: "Higher frequency means longer wavelength."**

Return to the rope, where the speed stays at 2.0 m/s as long as you use the same rope at the same tightness. Shake 4 times a second and crests are 0.50 m apart. Shake 8 times a second and each new crest starts after half the time, so the previous one has moved only half as far. The spacing is now 0.25 m.

**Faster shaking packs crests closer. It does not make them travel faster.** At a fixed speed, higher ν means shorter λ.

**Misconception 2: "Different colours travel at different speeds in a vacuum."**

They do not. Compare the two ends of the visible range:

| Colour | λ | ν | λ × ν |
| --- | --- | --- | --- |
| Red | 700 nm | $4.29 \times 10^{14}$ Hz | $3.00 \times 10^{8}$ m/s |
| Violet | 400 nm | $7.50 \times 10^{14}$ Hz | $3.00 \times 10^{8}$ m/s |

Colours differ in λ and ν, while sharing $c$. The idea often comes from a glass prism spreading white light into colours. That happens because *inside glass*, different colours are slowed by slightly different amounts. Glass is not a vacuum.

#### Boundary conditions: when $c = \lambda\nu$ applies

| Situation | What to use |
| --- | --- |
| Any electromagnetic wave in a vacuum | $c = \lambda\nu$ |
| Light in air | $c = \lambda\nu$ is an excellent approximation (air slows light by about 0.03%) |
| Light in water or glass | $v = \lambda\nu$ with the slower speed $v$. Frequency stays the same, so wavelength shortens |
| Sound, rope or water waves | $v = \lambda\nu$ with **that wave's own speed**. Never use $c$ |

Sound is **not** part of the electromagnetic spectrum. It is a wave of squeezing and spreading in a material, and it travels at about 343 m/s in air at 20 °C.

### Exit Check (Production & Transfer)

Close the sections above. Use only a calculator, paper and $c = 3.00 \times 10^{8}$ m/s.

> [!question] 1. Produce from memory  
> Draw a wave and label wavelength and amplitude. Then list radio, infrared, visible, ultraviolet and X-ray from **longest to shortest wavelength**, and state what happens to frequency along your list.

> [!check]- Answer & Why
>
> - λ runs horizontally from one point to the matching point on the next wave, such as crest to crest. $A$ runs vertically from the rest line to a crest.
> - Order: **radio, infrared, visible, ultraviolet, X-ray**.
> - Frequency **increases** along the list, because all share $c$ and $\nu = c/\lambda$. A smaller divisor gives a larger result.

> [!question] 2. Explain the cause  
> Two waves travel at the same speed, and one has twice the frequency of the other. In two or three sentences, explain why its wavelength must be half as long. Do not answer with "because of the formula".

> [!check]- Answer & Why  
> The higher-frequency wave sends out a new crest after half as much time. In that time, the previous crest (moving at the same speed) covers only half the distance. So neighbouring crests are half as far apart.
>
> A complete answer mentions both the **equal speed** and the **shorter time between crests**.

> [!question] 3. New application  
> In a vacuum, source P emits at λ = 254 nm and source Q emits at ν = $2.83 \times 10^{13}$ Hz. Both switch on together, the same distance from a detector.
>
> 1. Find ν for P and λ for Q.
> 2. Name each band.
> 3. Which signal reaches the detector first?

> [!check]- Answer & Why  
> **P:** $254\text{ nm} = 2.54 \times 10^{-7}$ m, so $\nu = (3.00 \times 10^{8}) \div (2.54 \times 10^{-7}) = 1.18 \times 10^{15}$ Hz. This is **ultraviolet**.
>
> **Q:** $\lambda = (3.00 \times 10^{8}) \div (2.83 \times 10^{13}) = 1.06 \times 10^{-5}$ m, which is $1.06 \times 10^{4}$ nm. This is **infrared**.
>
> **Arrival:** at the same time. Both are electromagnetic waves in a vacuum, so both travel at $c$, however different their λ and ν are.

> [!question] 4. Find the error  
> For a 686 Hz sound in air at 20 °C, a student writes $\lambda = (3.00 \times 10^{8}) \div 686 = 4.37 \times 10^{5}$ m. Explain the mistake and correct it.

> [!check]- Answer & Why  
> The student used the speed of light for a sound wave. The relation "speed = λ × ν" holds, but the speed must belong to the wave in question:
>
> $$
> \lambda = \frac{343\text{ m/s}}{686\text{ s}^{-1}} = 0.500\text{ m}
> $$

If any item failed, redo the matching worked example on a blank page, then retry that item tomorrow without looking.

### Retention Anchors

**Core primitives**

- **Wavelength λ:** length of one repeat (m).
- **Amplitude A:** rest line to crest.
- **Frequency ν:** cycles per second (Hz = s⁻¹).
- **Period T:** seconds per cycle, $T = 1/\nu$.

**Causal edges**

- More crests per second at the same speed → crests packed closer → shorter λ.
- $v = \lambda\nu$ because (length per wave) × (waves per second) = length per second.
- nm must become m before using $c$, so that length units cancel.

**Spectrum (λ long → short, ν low → high)**

Radio → microwave → infrared → visible (red → violet) → ultraviolet → X-ray → gamma

**Boundary conditions**

- $c = 3.00 \times 10^{8}$ m/s is for electromagnetic waves in a vacuum (and, closely, in air).
- In other materials, or for other kinds of wave, use that wave's own speed.
- Amplitude does not appear in $v = \lambda\nu$.

## Chapter 0 Synthesis: Pre-training: Numbers, Units, and the Physical Ideas Beneath Chemistry

This chapter gave you two toolkits. The first is a **number toolkit**: scientific notation, unit factors, ratios and percents, significant figures, and small systems of equations. The second is a **physical-idea toolkit**: charge, Coulomb's law, potential energy curves, vectors, and waves. Chemistry will ask you to use them together. A typical question reads a measurement, converts its units, applies a physical law, and reports an answer with honest precision.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    subgraph NT["Number toolkit"]
        SN["Scientific notation<br/>+ SI prefixes<br/>(it01)"]
        UF["Unit-factor method<br/>units cancel<br/>(it02)"]
        RP["Ratio, percent,<br/>isolate one unknown<br/>(it03)"]
        SF["Significant figures<br/>carry digits, round once<br/>(it04)"]
        LS["Small linear systems<br/>substitution<br/>(it05)"]
    end

    subgraph PT["Physical-idea toolkit"]
        CL["Charge + Coulomb's law<br/>F = k|q1q2|/r²<br/>(it06)"]
        PE["Potential energy curves<br/>minimum = stable<br/>(it07)"]
        VC["Vectors + symmetry<br/>net arrow or cancel<br/>(it08)"]
        WV["Waves + light<br/>v = λν<br/>(it09)"]
    end

    SN -->|"prefix becomes power of ten"| UF
    UF -->|"leftover unit = target unit"| RP
    RP -->|"formula rearranged for one unknown"| SF
    SF -->|"every substituted value is measured"| LS
    LS -->|"balance-style counting rules"| RP

    SN -->|"k, r², and nm-to-m"| CL
    UF -->|"nm to m, kJ to J"| WV
    RP -->|"rearrange F or v = λν"| CL
    RP -->|"rearrange"| WV

    CL -->|"opposite charges attract,<br/>energy falls as they approach"| PE
    PE -->|"several pairs act at once"| VC
    CL -->|"each force is an arrow"| VC
    VC -->|"net arrow = 0 or not"| PE

    SF -.->|"final answer precision"| WV
    SF -.->|"final answer precision"| PE
```

Read the map in two directions. The number tools on the left are the **grammar** for every answer. The physical ideas on the right are the **content** of chemistry. Coulomb's law gives a force, the energy curve turns force into stability, vectors combine several forces, and waves connect light to energy changes.

### Side-by-Side Discrimination Table

| Confusable pair | Use A when... | Use B when... | Failure mode if you mix them up |
| --- | --- | --- | --- |
| **Adding exponents** vs **matching exponents** | A (add exponents): you are **multiplying** powers of ten | B (match exponents first): you are **adding or subtracting** numbers in scientific notation | Writing $3\times10^{4}+2\times10^{3}=5\times10^{7}$ |
| **Prefix m** vs **prefix µ** (and nm vs pm) | m is $10^{-3}$ | µ is $10^{-6}$ | Off by a factor of 1000 |
| **Linear factor** vs **powered factor** | Length: $1\ \text{m}=100\ \text{cm}$ | Volume: $1\ \text{m}^3=10^{6}\ \text{cm}^3$ (cube the whole factor) | Using 100 for a cubic conversion |
| **Part** vs **whole** in percent | The whole is the thing after "percent **of**" | The part is the piece you are told about | Dividing by the wrong number, or multiplying when you should divide in reverse-percent problems |
| **Measured** vs **exact** numbers | Measured: sets sig figs (a ruler reading, a balance reading) | Exact: counted or defined (12 beakers, 1000 g/kg) and never limits the answer | Rounding a result to 1 sig fig because of "1000 g/kg" |
| **Multiply/divide rule** vs **add/subtract rule** for sig figs | Multiply/divide: keep the **fewest sig figs** | Add/subtract: keep the **fewest decimal places** | Keeping too many or too few digits |
| **Attraction** vs **repulsion** | Opposite signs attract | Same signs repel | Predicting a minimum in the energy curve for like charges |
| **Force** vs **potential energy** | Force: how hard the pair pushes or pulls at distance $r$ (falls as $1/r^{2}$) | Energy: how much is stored in the arrangement (the stable arrangement is at the minimum) | Saying "stable means unreactive", or thinking far apart means stronger force |
| **Adding lengths** vs **adding vectors** | Lengths add only when arrows point the **same** way | Vectors add head-to-tail or by components | Adding the sizes of forces at an angle |
| **Cancellation** vs **no cancellation** | Cancels: equal magnitudes **and** exact symmetry | Leftover arrow: one arrow unequal, missing, or misplaced | Assuming symmetry holds when one arrow differs |
| **Wavelength** vs **frequency** (and **period**) | λ is length per repeat (m) | ν is repeats per second (Hz); $T = 1/\nu$ | Assuming a longer λ means higher ν. They move in **opposite** directions at fixed speed |
| **Amplitude** vs **frequency** | Amplitude: height of the wave | Frequency: crests per second | Putting amplitude into $v=\lambda\nu$ |

### Interleaved Practice Set

> [!question] Problem 1: Orders of magnitude, units, and precision  
> A violet light wave has a wavelength of $4.05\times10^{2}$ nm. A microwave has a wavelength of $12.2$ cm.  
> (a) Convert each wavelength to metres in scientific notation.  
> (b) How many orders of magnitude longer is the microwave wavelength than the violet one? (Estimate with the exponents.)  
> (c) Compute the frequency of the violet light using $c = 3.00\times10^{8}$ m/s, reporting the correct number of significant figures.

> [!check]- Answer & Why  
> **(a)** Violet: $4.05\times10^{2}\ \text{nm}\times\dfrac{10^{-9}\ \text{m}}{1\ \text{nm}}=4.05\times10^{-7}\ \text{m}$.  
> Microwave: $12.2\ \text{cm}\times\dfrac{10^{-2}\ \text{m}}{1\ \text{cm}}=1.22\times10^{-1}\ \text{m}$ (coefficient adjusted into $1\le a<10$).
>
> **(b)** Divide the sizes and subtract the exponents: $\dfrac{1.22\times10^{-1}}{4.05\times10^{-7}}\approx0.30\times10^{6}=3.0\times10^{5}$. The wavelengths differ by about **five orders of magnitude** (the result is roughly $3\times10^{5}$, so "about 5 orders" is an approximation, not an exact value).
>
> **(c)** From $v=\lambda\nu$, rearrange to $\nu=c/\lambda$ (isolate one unknown):  
> $\nu=\dfrac{3.00\times10^{8}\ \text{m/s}}{4.05\times10^{-7}\ \text{m}}=7.407\ldots\times10^{14}\ \text{s}^{-1}$.  
> Both inputs have **3 sig figs**, so report $7.41\times10^{14}\ \text{Hz}$.
>
> **Why:** The nm-to-m conversion has to happen before $c$ is used so that length units cancel. The prefix becomes a power of ten, the unit factor does the conversion, and the sig-fig rule for division decides the final digits. Carry the extra digits during the calculation and round once at the end.

> [!question] Problem 2: Coulomb's law with proportional reasoning  
> Two small charged spheres attract each other with a force of $0.80$ N at a separation of $r$. Without using a calculator:  
> (a) What is the force if the separation is tripled?  
> (b) What is the force if one charge is doubled **and** the separation is halved?  
> (c) A student claims, "The farther apart they are, the stronger the pull, because there is more room for the field." Identify and correct the error.

> [!check]- Answer & Why  
> **(a)** Distance ×3 → force ÷9: $0.80/9\approx0.089$ N.
>
> **(b)** One charge ×2 → force ×2. Distance ×½ → force ×4 (because $1/(\tfrac12)^2=4$). Combined factor: $2\times4=8$, so $F=8\times0.80=6.4$ N.
>
> **(c)** The claim is false. The force **falls** as $1/r^{2}$. Greater separation means a weaker pull.
>
> **Why:** Coulomb's law is a proportion. Each change to a variable multiplies the force by a factor, and you can combine the factors. The check for reasonableness is direction: closer should give a bigger force, farther a smaller one. The "ratio" thinking from the percent and proportion unit applies directly, and so does the squared-relationship warning (do not scale a squared relationship as if it were linear).

> [!question] Problem 3: Energy curve plus unit conversion  
> Two ions sit at the minimum of their energy-versus-distance curve, where $E=-450$ kJ/mol (zero reference: far apart). Pulling them apart to infinite separation requires supplying that much energy. A second pair of ions has the same charge magnitudes but the same sign.  
> (a) How many joules per mole is the well depth of the first pair, in scientific notation?  
> (b) What does the curve for the second pair look like, and why is there no stable separation?  
> (c) A student says, "The first pair is stable, so it will never react." Evaluate.

> [!check]- Answer & Why  
> **(a)** $450\ \text{kJ/mol}\times\dfrac{10^{3}\ \text{J}}{1\ \text{kJ}}=4.50\times10^{5}\ \text{J/mol}$. The well depth is the energy needed to pull the pair from the minimum to far apart.
>
> **(b)** Same-sign charges repel at every distance, so the energy only rises as they approach. There is **no minimum** and no well, hence no stable pair. Bigger charge product makes a deeper well only for **opposite** charges.
>
> **(c)** The student confuses stability with reactivity. **Stable** means lower in energy than the alternative arrangement. **Reactivity** depends on barriers. A low-energy pair can still react if a path with an accessible barrier exists.
>
> **Why:** The sign comes from Coulomb's law (opposite attract, same repel), the curve shape comes from long-range attraction plus short-range push-back, and the unit factor handles kJ to J. Positive energy released means $E_{\text{start}}-E_{\text{end}}>0$.

> [!question] Problem 4: Vectors, symmetry, and a counting rule  
> Three equal-magnitude forces of $5.0$ N pull on a central point at angles $0^{\circ}$, $120^{\circ}$, and $240^{\circ}$.  
> (a) What is the net force?  
> (b) One of the three forces is removed. What are the magnitude and direction of the leftover net force?  
> (c) Separately, a compound has atoms A, B, and C with these rules: "A has twice as many as C," and "B has three times as many as C." Find the smallest whole-number counts for A, B, C by anchoring C at 1, then explain why anchoring would be wrong if a rule were "A + C = 10."

> [!check]- Answer & Why  
> **(a)** Equal magnitudes at $120^{\circ}$ spacing cancel. The x components are $5.0(1+\cos120^{\circ}+\cos240^{\circ})=5.0(1-0.5-0.5)=0$, and the y components are $5.0(0+\sin120^{\circ}+\sin240^{\circ})=0$. **Net force = 0 N.**
>
> **(b)** Remove one arrow and the leftover is **equal in size and opposite in direction** to the removed arrow: **5.0 N**, pointing opposite to the removed force.
>
> **(c)** Anchor $c=1$. "A is twice C" gives $a=2c=2$. "B is three times C" gives $b=3c=3$. The smallest whole-number answer is **A : B : C = 2 : 3 : 1**, which has no common factor. Verify against the original rules: $2=2\times1$ ✓, $3=3\times1$ ✓.  
> Anchoring fails for "A + C = 10" because that rule is not a pure comparison. It fixes a total, so scaling all unknowns together would break it.
>
> **Why:** Cancellation needs equal magnitudes **and** exact symmetry, and removing one arrow leaves its opposite. The linear-system habit (write one equation per rule, anchor, substitute, verify against the original rules) works because pure-comparison rules survive scaling.

### Novel Transfer Challenge

> [!question] An unfamiliar scenario: a laser pointer pulling on a charged speck  
> A student models a tiny charged speck of dust, with charge $+2.0\times10^{-9}$ C, held near a second fixed speck with charge $-3.0\times10^{-9}$ C. The student also notes that the dust is lit by a laser pointer of wavelength $532$ nm.
>
> Use $k=9.0\times10^{9}\ \text{N}\,\text{m}^{2}/\text{C}^{2}$ and $c=3.00\times10^{8}$ m/s.
>
> (a) The two specks are $2.0$ mm apart. Find the magnitude of the attractive force, with correct sig figs and units. Is the force attractive or repulsive?  
> (b) The student moves the specks so that they are $4.0$ mm apart. By what factor does the force change? Verify using your answer from (a).  
> (c) Find the frequency of the laser light.  
> (d) Three identical copies of the $+2.0\times10^{-9}$ C speck are placed at $120^{\circ}$ spacing around the $-3.0\times10^{-9}$ C speck, each $2.0$ mm away. What is the net force on the central speck? Then one outer speck is removed: what is the net force now?

> [!check]- Answer & Why  
> **(a)** First convert distance: $2.0\ \text{mm}\times\dfrac{10^{-3}\ \text{m}}{1\ \text{mm}}=2.0\times10^{-3}\ \text{m}$.  
> $F=\dfrac{k|q_1q_2|}{r^{2}}=\dfrac{(9.0\times10^{9})(2.0\times10^{-9})(3.0\times10^{-9})}{(2.0\times10^{-3})^{2}}$.  
> Numerator: $9.0\times2.0\times3.0=54$, and the exponents give $10^{9-9-9}=10^{-9}$, so $54\times10^{-9}=5.4\times10^{-8}$.  
> Denominator: $(2.0\times10^{-3})^{2}=4.0\times10^{-6}$.  
> $F=\dfrac{5.4\times10^{-8}}{4.0\times10^{-6}}=1.35\times10^{-2}$ N. All inputs have 2 sig figs, so report $\mathbf{1.4\times10^{-2}\ N}$ (0.014 N). The charges have **opposite signs**, so the force is **attractive**.
>
> **(b)** Distance ×2 means force ÷4. $1.35\times10^{-2}/4\approx3.4\times10^{-3}$ N, which rounds to $3.4\times10^{-3}$ N. (Using the rounded 0.014 N would give 0.0035 N; this is why you carry digits and round once.)
>
> **(c)** $\nu=\dfrac{c}{\lambda}=\dfrac{3.00\times10^{8}}{532\times10^{-9}}=\dfrac{3.00\times10^{8}}{5.32\times10^{-7}}=5.639\ldots\times10^{14}$. Three sig figs: $\mathbf{5.64\times10^{14}\ Hz}$. This frequency lies in the visible range (the wavelength falls between red and violet in the spectrum ordering radio → … → visible → … → gamma).
>
> **(d)** Each outer speck attracts the central one with the same magnitude $1.35\times10^{-2}$ N, and the three force arrows point toward the outer specks at $120^{\circ}$ spacing. Equal magnitudes plus exact symmetry means they **cancel**: **net force = 0**. Remove one outer speck and the leftover net force is **equal in size and opposite in direction to the removed speck's pull**, so about $1.4\times10^{-2}$ N pointing **away from the removed speck's position** (that is, toward the two remaining specks' side, along the line through the removed one).
>
> **Why this works:** The answer chains four units of the chapter. The prefix and unit-factor tools convert mm and nm to metres. Scientific-notation exponent rules handle the products and the squared denominator. Coulomb's proportional reasoning gives the factor of 4 in (b) without redoing the arithmetic. Significant-figure rules set the reported digits (two for the force, three for the frequency). The wave relation $\nu=c/\lambda$ is a rearrangement for one unknown. The vector symmetry argument in (d) removes the need for any component arithmetic. The laser light in (c) is a distractor for (a), (b), and (d). Spotting which given numbers a particular question does not need is part of the skill. Note the boundary: Coulomb's law is exact for still point charges in vacuum, which is why this idealised model works.


# Conservation of Mass and the Nuclear Atom

## Matter, Change, and the Closed-System Mass Ledger

## Matter, Change, and the Closed-System Mass Ledger

### Advance Organizer

This course ends with a skill: given a reaction you have never seen, predict exactly how much product forms. That skill rests on one habit, **accounting for mass**. Before we can count anything inside a reaction, we need to know when a balance reading can be trusted and when it will mislead us.

You already know heating, boiling, dissolving, and burning from everyday life. This unit asks a sharper question about them: *where does the mass go, and where does it come from?*

Three ideas get introduced here:

1. **Element, compound, and mixture:** a way to sort kinds of matter.
2. **Physical versus chemical change:** whether a new substance forms.
3. **Conservation of mass in a closed system:** a bookkeeping rule that settles every "missing mass" puzzle.

**Pre-training the words.** *Matter* is anything that has mass and takes up space. A *substance* is one specific kind of material with its own set of properties, such as iron, water, or sugar. A *property* is something you can observe or measure about it, such as color, melting temperature, or whether it burns. *Mass* is how much matter there is, measured on a balance in grams.

> [!question] Entry Prediction  
> A clump of steel wool (nearly pure iron fibers) sits on a balance in open air and reads 4.00 g. You ignite it and it glows, crackles, and turns dark grey-black.
>
> **(a)** After it cools, will the reading be higher than, lower than, or equal to 4.00 g?  
> **(b)** Now suppose the steel wool is inside a sturdy sealed flask that sits entirely on the balance, and is ignited by a heated wire. Will the flask's total reading rise, fall, or stay the same?
>
> Commit to both answers and one sentence of reasoning before opening the key.
>
> > [!check]- Answer & Why  
> > **(a)** Higher. Burned steel wool in open air typically gains mass (an illustrative result is about 4.35 g). Many people predict "lower" because burning seems to use things up, but the burned product is a new solid that has taken something *from the air*.  
> > **(b)** The same. In a sealed flask nothing can enter or leave, so whatever the steel wool gains, the air inside loses. The rest of this unit builds the bookkeeping that makes both answers predictable.

### Intuition to Formalism (Concreteness Fading)

#### Step 1 (concrete): two experiments, four readings

| Experiment | Reading before | Reading after | What the balance "sees" |
| --- | --- | --- | --- |
| Steel wool burned in open air (weighing only the steel wool) | 4.00 g | 4.35 g | Gain of 0.35 g |
| Vinegar and baking soda in an open cup (weighing the whole cup) | 210.40 g | 209.15 g | Loss of 1.25 g |

*Illustrative numbers, though real experiments give similar patterns.* One result is a gain and the other a loss, so burning and fizzing seem to disagree. They don't, once we say precisely **what is being weighed**.

#### Step 2 (representational): draw a boundary, then keep a ledger

A **system** is whatever you choose to weigh, drawn as a mental boundary around it. A system is **closed** if no matter can cross the boundary, and **open** if matter can cross. (Heat and light may cross either kind. In chemical change, the mass they carry is far too small for any balance to detect.) The mass **ledger** works like a bank account:

|  | Mass (g) |
| --- | --- |
| Before (inside boundary) | $m_{\text{before}}$ |
| + Matter that crossed in | $+\,m_{\text{in}}$ |
| − Matter that crossed out | $-\,m_{\text{out}}$ |
| = After (inside boundary) | $m_{\text{after}}$ |

```mermaid
flowchart TD
  A["Choose what is on the balance: draw the boundary"] --> B{"Can any matter cross the boundary during the change?"}
  B -- "No: sealed and rigid" --> C["Closed system: before equals after"]
  B -- "Yes: open to the air" --> D["Open system: list what came in and what went out"]
  D --> E["Ledger: after = before + in - out"]
```

#### Step 3 (abstract): the invariant

$$
m_{\text{after}} = m_{\text{before}} + m_{\text{in}} - m_{\text{out}}
$$

For a closed system, $m_{\text{in}} = m_{\text{out}} = 0$, so $m_{\text{after}} = m_{\text{before}}$. **In chemical change, total mass is conserved.** Any change in a balance reading therefore points to matter crossing the boundary.

### Worked Examples

#### Worked Example 1: steel wool, open boundary

**Boundary:** just the steel wool. **Goal:** find $m_{\text{in}}$.

1. **Before:** 4.00 g.
2. **Out:** the products are solids that stay in place, so $m_{\text{out}} \approx 0$. (The heat and light that leave carry no detectable mass.)
3. **After:** 4.35 g, read from the balance.
4. **Solve the ledger for the unknown:** $m_{\text{in}} = m_{\text{after}} - m_{\text{before}} + m_{\text{out}} = 4.35 - 4.00 + 0 = 0.35\ \text{g}$.
5. **Interpret:** 0.35 g of matter joined the steel wool. The only available source is the air, and oxygen is the part of air that burning needs.

**Sanity check:** a 2.0 L flask holds about $2.0\ \text{L} \times 1.2\ \text{g/L} = 2.4\ \text{g}$ of air, and only part of that is oxygen. A 0.35 g gain fits inside that supply. A gain of 5 g would be impossible in such a flask.

**Same event, new boundary.** Seal the steel wool in a 2.0 L flask and draw the boundary around the *whole flask*:

|  | Mass (g) |
| --- | --- |
| Before (flask + air + steel wool) | 152.40 |
| In | 0 |
| Out | 0 |
| After | 152.40 |

Inside the flask, the steel wool gains 0.35 g and the air loses 0.35 g. The two changes cancel, so the total is unchanged.

> [!note] Safety  
> Never heat a sealed container at home. The sealed flask above is a thought experiment, or a lab demonstration with proper equipment.

#### Worked Example 2: vinegar and baking soda, open boundary

Boundary: the cup and everything in it. Before: 210.40 g. After the fizzing stops: 209.15 g.

1. **In:** nothing enters. $m_{\text{in}} = 0$.
2. **Solve for out:** $m_{\text{out}} = m_{\text{before}} - m_{\text{after}} = 210.40 - 209.15 = 1.25\ \text{g}$.
3. **Identify what left:** the bubbles are carbon dioxide, a gas, which escaped into the room.
4. **Convert mass to volume** with a conversion factor (carbon dioxide is about 1.8 g per liter at room conditions):

$$
1.25\ \text{g} \times \frac{1\ \text{L}}{1.8\ \text{g}} = 0.69\ \text{L}
$$

This is about a third of a 2 L soda bottle. The gas is roughly 0.7 L of invisible matter, and the balance registered every gram of it by its absence.

### Faded Examples

> [!question] Faded Example A: the same fizz, sealed  
> A strong zip-top bag holds a small cup of vinegar and baking soda, with room to inflate. Everything sits on the balance: 210.40 g before mixing.
>
> **Step 1:** Which way can matter cross the boundary?  
> **Step 2:** Fill in $m_{\text{in}}$ and $m_{\text{out}}$.  
> **Step 3 (you finish):** Predict $m_{\text{after}}$ and say where the 1.25 g of gas is.
>
> > [!check]- Answer & Why  
> > **Step 1:** Neither way. The bag is sealed, so the boundary is closed.  
> > **Step 2:** $m_{\text{in}} = m_{\text{out}} = 0$.  
> > **Step 3:** $m_{\text{after}} = 210.40\ \text{g}$. The 1.25 g of carbon dioxide is inside the bag, puffing it up. It is the same mass that previously escaped, now trapped.
> >
> > **Fine print:** a real flexible bag shoves aside about 0.69 L of surrounding air as it inflates. That air pushes the bag upward a little, like water holding up a swimmer, so the reading may dip by about $0.69\ \text{L} \times 1.2\ \text{g/L} \approx 0.8\ \text{g}$ even though no mass left. We idealize the container as rigid to keep the ledger clean. In a rigid container the reading would not change.

> [!question] Faded Example B: fewer hints  
> A sealed rigid flask holds steel wool and air and reads 152.40 g. After burning, the steel wool alone has gained 0.35 g.
>
> **(i)** Write the ledger for the whole flask.  
> **(ii)** By how much did the *air inside* change, and in which direction?
>
> > [!check]- Answer & Why  
> > **(i)** Before 152.40 g, in 0, out 0, so after 152.40 g.  
> > **(ii)** The air lost 0.35 g. The total is fixed, so a 0.35 g gain in one part of the system must be matched by a 0.35 g loss in another part. This is how you can "see" oxygen disappearing from the air without weighing the air at all.

### First-Principles Mechanism & Misconceptions

#### What makes mass seem to change?

In a chemical change the materials you start with turn into *different* materials, but the **total** is the same. The reading changes only when matter crosses your boundary. That is the whole mechanism: **apparent gains and losses are matter in transit, not matter created or destroyed.**

This is an **empirical law**, meaning it was established by measurement. In the 1770s Antoine Lavoisier heated tin in a sealed vessel and found the total weight unchanged. When he opened the vessel, air rushed in and the weight rose. A later unit builds a particle-level explanation of *why* the law holds. For now, the evidence and the ledger are enough.

**Boundary condition.** Conservation of mass is established for **chemical change** (and physical change). Nuclear reactions, where the identity of the core of a material changes, are outside this course.

#### Misconception 1: "Burning destroys matter."

> [!question] Predict  
> A 2.50 kg log burns in an open fire pit and leaves 0.05 kg of ash. Steel wool burned in air gets *heavier*. Can "burning destroys matter" explain both results? Decide before opening the key.
>
> > [!check]- Answer & Why  
> > **Refute.** No. If burning destroyed matter, burned steel wool could never gain mass, yet it does. A single idea must explain both a loss and a gain.  
> > **Repair.** Ledger the log: log + oxygen from air (in) = ash + gases (out). The ash is only the leftover *solid*. Most of the log's mass left as invisible gases (carbon dioxide and water vapor) that drifted away. Steel wool differs only because its products are solids that stay put, so the oxygen it takes in shows up as a gain. In both cases matter crossed the boundary; none vanished.

#### Misconception 2: "Gases weigh nothing."

> [!question] Predict  
> Open-cup fizzing lost 1.25 g. If gases weighed nothing, what *could* that loss have been? Also: would a basketball weigh more or less after you pump more air into it?
>
> > [!check]- Answer & Why  
> > **Refute.** If gases were weightless, the 1.25 g loss would have no explanation. Air has mass: about 1.2 g per liter, so a 2 L bottle of air holds roughly 2.4 g. A pumped-up ball reads heavier than a flat one because pumping adds air.  
> > **Repair.** Gases are matter with low *density* (mass per volume). They *seem* weightless because we live inside air and balances are zeroed in air, so the air's own weight is hidden. Small mass, not zero mass.

### Contrasting Cases

#### Sorting matter: element, compound, mixture

An **element** is a substance that cannot be broken into simpler substances by chemical change (118 are known). A **compound** is a substance made of two or more elements, with properties unlike those of its elements, and it can be broken down only by chemical change. A **mixture** is two or more substances combined in *any* amounts, each keeping its own properties and separable by physical means such as filtering, evaporating, or picking apart.

| Material | Class | Deciding observation |
| --- | --- | --- |
| Iron | Element | Cannot be chemically broken into simpler substances |
| Oxygen | Element | Same |
| Water | Compound | Can be chemically split into two *different* elements, and it is nothing like either |
| Iron oxide (the black product) | Compound | Made from iron and oxygen, but it is not magnetic metal and not a gas |
| Air | Mixture | Its parts (nitrogen, oxygen, others) can be separated physically, and the proportions vary |
| Salt water | Mixture | Evaporating the water leaves the salt behind |

(Steel wool is mostly iron mixed with a little carbon, so strictly it is a mixture. We treat it as iron because the carbon is a very small part.)

#### Physical versus chemical change: the test is "new substance?"

A **physical change** alters form or state but not the substance. A **chemical change** produces one or more *new* substances with new properties. Bubbles, color change, heat, and light are clues, not proof, because boiling water also bubbles and a bulb also glows.

| Case | New substance? | Type | Open or closed? | Balance reading |
| --- | --- | --- | --- | --- |
| Steel wool burned in air | Yes (iron oxide) | Chemical | Open | Up |
| Same, sealed flask | Yes | Chemical | Closed | Same |
| Vinegar + baking soda, open cup | Yes (carbon dioxide gas) | Chemical | Open | Down |
| Same, rigid sealed container | Yes | Chemical | Closed | Same |
| **Non-example:** water boiling away in an open pan | **No** (steam is still water) | **Physical** | Open | **Down** |
| **Non-example:** sugar dissolving in a sealed jar | **No** (recoverable by evaporating) | **Physical** | Closed | **Same** |

**Takeaway:** a balance reading tracks *open versus closed*, not physical versus chemical. The pan loses mass without any chemical change, and the sealed jar keeps its mass through a change we can reverse. To decide the *type* of change, ask whether a new substance formed. To decide the *reading*, ask what crossed the boundary.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> State the ledger rule in words, say what "closed" lets you simplify, and explain in two sentences why steel wool burned in open air gets heavier.
>
> > [!check]- Answer & Why  
> > Mass after = mass before + matter in − matter out. In a closed system nothing crosses the boundary, so mass after equals mass before. Burned steel wool in air gains mass because oxygen from the air joins it, so matter came *in* across the boundary. The products are solids that stay, so nothing goes out, and the balance shows the gain.

> [!question] 2. Discrimination  
> For each event, state (i) physical or chemical change, and (ii) whether the balance reading goes up, goes down, or stays the same.  
> **(a)** Sugar dissolves in water inside a sealed jar on the balance.  
> **(b)** A puddle of water evaporates from an open dish on the balance.  
> **(c)** An iron nail rusts, becoming brown flaky iron oxide, in an open dish. (Rusting takes oxygen and water from the air.)  
> **(d)** An antacid tablet fizzes in water inside a sealed rigid jar.
>
> > [!check]- Answer & Why  
> > **(a)** Physical (the sugar can be recovered by evaporating the water); same, because the jar is closed.  
> > **(b)** Physical (water vapor is still water); down, because the vapor leaves the dish.  
> > **(c)** Chemical (a new substance forms); up, because the nail takes in matter from the air.  
> > **(d)** Chemical (gas and new substances form); same, because the jar is closed.  
> > The four cases cover every combination of physical or chemical with constant or changing reading, which is why the balance reading alone cannot tell you the type of change.

> [!question] 3. Novel transfer: the log  
> A 2.50 kg log burns completely in an open fire pit, leaving 0.05 kg of ash. Using the ledger, what is the *minimum* mass of gas that left the pit? Is it more or less than the 2.45 kg of mass the log appears to have lost? Why?
>
> > [!check]- Answer & Why  
> > Ledger: log + oxygen in = ash + gas out, so gas out = $2.50 - 0.05 + m_{\text{oxygen in}} = 2.45\ \text{kg} + m_{\text{oxygen in}}$. Since the oxygen mass is positive, the gas that left weighs **more than 2.45 kg**, so the minimum is 2.45 kg and the true value is larger. The log's visible loss understates the gas mass because oxygen from the air joined the products.

> [!question] 4. Novel transfer: Lavoisier's twist  
> A sealed flask containing steel wool and air reads 152.40 g. You burn the steel wool inside it (the flask stays sealed), and then loosen the lid slightly. You hear a hiss of air *entering* the flask. Predict the reading change after loosening and say why.
>
> > [!check]- Answer & Why  
> > The reading **rises**. The burning used up some of the oxygen inside, so the pressure inside drops below the room's pressure. Loosening the lid opens the boundary, and air flows in. That is $m_{\text{in}} > 0$ for a now-open system. This is what Lavoisier observed.

> [!question] 5. Spiral link: measured numbers and uncertainty  
> **(a)** The balance reads to 0.01 g, and repeat weighings agree to about ±0.02 g. A sealed flask reads 152.40 g before burning and 152.41 g after. Is that evidence that mass changed?  
> **(b)** Compute the gas mass lost from the open cup (210.40 g to 209.15 g), and state how many decimal places the answer should carry and why.
>
> > [!check]- Answer & Why  
> > **(a)** No. The 0.01 g difference is smaller than the ±0.02 g repeatability, so the two readings agree within measurement uncertainty. A conservation test asks whether before and after agree *within the uncertainty*, never whether the digits match exactly.  
> > **(b)** $210.40 - 209.15 = 1.25\ \text{g}$. Both readings are measured to two decimal places, so the difference keeps two decimal places (for subtraction, the answer keeps the fewest decimal places among the inputs). Carry extra digits through multi-step work and round once at the end.

### Retention Anchors

**Primitives**

- **Element:** cannot be chemically broken into simpler substances. **Compound:** elements chemically combined, with new properties. **Mixture:** physically combined, any amounts, parts keep their properties.
- **Chemical change** forms a new substance. **Physical change** does not.
- **System:** what you weigh. **Closed:** no matter crosses. **Open:** matter can cross.
- **Ledger:** $m_{\text{after}} = m_{\text{before}} + m_{\text{in}} - m_{\text{out}}$.

**Causal edges**

- Matter crosses the boundary → the balance reading changes.
- Boundary is closed → total mass is the same before and after.
- Reading changed → ask what came in or went out (a gas is the usual suspect).
- Type of change (physical or chemical) ≠ behavior of the reading. Boiling in an open pan loses mass without any new substance.

**Refuted misconceptions**

- *"Burning destroys matter"* → the leftover solid is only part of the products. Gases leave, oxygen joins, and nothing vanishes.
- *"Gases weigh nothing"* → air is about 1.2 g per liter. Gases are matter of low density, and the fizzing cup's 1.25 g loss was gas.

**Boundary:** mass conservation is established for chemical and physical change. Nuclear reactions are outside this course. A flexible container shifts the reading slightly through buoyancy, but that does not change the mass.

## Fixed Mass Ratios: Definite and Multiple Proportions

## Fixed Mass Ratios: Definite and Multiple Proportions

### Advance Organizer

**Where you are.** In the previous unit you learned to keep a **mass ledger** for a closed system: total mass before a change equals total mass after. This unit uses that ledger to ask a sharper question: *when a compound forms, does the mass it takes from each ingredient follow a rule?*

**What you need (quick refreshers).**

- A **mass ledger** adds up all masses in and out of a sealed system. They must match.
- A **ratio** compares two quantities by division, and a **percent** is part ÷ whole × 100.
- A **compound** is a substance made of different elements joined chemically. A **mixture** is substances just combined, each keeping its own identity.

**Problem this unit solves.** Two things can look alike on the lab bench: a compound and a mixture of the same ingredients. Mass measurements alone can tell them apart. By the end you will:

1. Compute a **mass ratio** from data.
2. Use it as a compound's **fingerprint**, which stays fixed (the law of definite proportions).
3. Spot **small whole-number ratios** when the same ingredients form two different compounds (the law of multiple proportions).

**Terms used below.**

- *Sample*: the amount of a substance you weigh.
- *Decompose*: break a compound back into its elements, for example with electricity or strong heating.
- *Oxide*: a compound of oxygen with something else.

> [!question] Entry Prediction  
> A lab breaks down a sample of **tap water** and a sample of **melted glacier ice** into hydrogen and oxygen, weighing each element. The samples have different sizes and come from different places. Before reading on, commit to a guess: will the **oxygen mass ÷ hydrogen mass** be about the same for both samples, or could it differ? Write your guess and one sentence of reasoning.
>
> > [!check]- Answer & Why  
> > **About the same** for any pure water. If water were just hydrogen and oxygen loosely mixed, the proportions could depend on the source, as they do in a bag of mixed gases. Experiments on pure water from every source give the same ratio to within measurement precision. That sameness is the evidence that water is a *compound* with a built-in recipe, not a mixture. The data in the next section shows it.

### Concrete-to-Abstract Model

**Step 1: A grounded case.** Four water samples are decomposed. Every row also passes the mass-ledger check from the last unit (hydrogen + oxygen = water), so no mass is lost or gained.

| Sample | Source | Water (g) | Hydrogen (g) | Oxygen (g) | Oxygen ÷ hydrogen |
| --- | --- | --- | --- | --- | --- |
| A | tap water | 9.00 | 1.00 | 8.00 | 8.00 |
| B | rainwater | 4.50 | 0.50 | 4.00 | 8.00 |
| C | melted glacier ice | 18.0 | 2.00 | 16.0 | 8.0 |
| D | made by burning 2.00 g hydrogen in oxygen | 18.0 | 2.00 | 16.0 | 8.0 |

Sample sizes range from 4.5 g to 18.0 g, and the sources and methods differ (D is *built* from elements rather than *taken apart*). The ratio is still the same.

**Step 2: Contrast with a mixture.** Now weigh three bags of **unsparked** hydrogen gas and oxygen gas, simply put together:

| Bag | Hydrogen (g) | Oxygen (g) | Oxygen ÷ hydrogen |
| --- | --- | --- | --- |
| 1 | 1.00 | 3.00 | 3.00 |
| 2 | 1.00 | 8.50 | 8.50 |
| 3 | 1.00 | 20.0 | 20.0 |

You can pour any amounts together, so the ratio is whatever you choose. If you spark Bag 1, only oxygen and hydrogen in the ratio 8 : 1 turn into water. Its 3.00 g of oxygen combines with $3.00 \div 8.00 = 0.375$ g of hydrogen to give 3.375 g of water. The remaining 0.625 g of hydrogen stays unchanged. The ledger balances: $3.375 + 0.625 = 4.00$ g.

**Step 3: Structure of the test.**

```mermaid
flowchart TD
    S["Pure sample of a substance"] --> D["Separate into elements<br/>and weigh each"]
    D --> R["Compute mass ratio<br/>(mass of one element ÷ mass of the other)"]
    R --> C{"Repeat on samples of<br/>different size, source, or method.<br/>Ratio the same each time?"}
    C -- "Yes, to measurement precision" --> K["Compound: ratio is its fingerprint"]
    C -- "No, ratio varies freely" --> M["Mixture: ratio set by whoever mixed it"]
```

**Step 4: Abstract rule (law of definite proportions).** A given compound always contains its elements in the same fixed ratio **by mass**, no matter the sample size, source, or preparation method.

Because the ratio is fixed, you can use it to predict. If the oxygen-to-hydrogen mass ratio for water is $8 : 1$, then every 9 g of water contains 8 g of oxygen. That is $\frac{8}{9} \times 100 = 88.9\%$ oxygen by mass.

**Step 5: A second pattern (law of multiple proportions).** Sometimes the *same two elements* form *more than one* compound. Carbon and oxygen do, giving two different oxides, which we call Oxide I and Oxide II. A lab analyzes one sample of each, using the same mass of carbon so the comparison is fair:

| Oxide | Carbon (g) | Oxygen (g) | Oxygen per 1 g carbon |
| --- | --- | --- | --- |
| I | 3.00 | 4.00 | 1.33 |
| II | 3.00 | 8.00 | 2.67 |

Each oxide has its own fixed ratio (definite proportions still holds), but they are different compounds, so the ratios differ. Compare the two oxygen masses that combine with the *same* carbon mass:

$$
\frac{8.00\ \text{g}}{4.00\ \text{g}} = 2.00 = \frac{2}{1}
$$

A **small whole number ratio** (2 : 1) appeared, not something like 1.7381 : 1. Oxygen is not combining in smoothly adjustable amounts. It comes in **discrete chunks**, one chunk or two chunks per fixed carbon mass, and never one and a half. What those chunks are is the question the next unit answers.

### Worked → Faded Practice + Misconception Repair

#### Worked Example 1: Is it a compound?

**Task.** An unknown pure substance is decomposed in three trials. Trial 1 gives 2.40 g of element X and 3.20 g of element Y. Trial 2 gives 6.00 g of X and 8.00 g of Y. Trial 3 gives 1.50 g of X and 2.00 g of Y. Is the X-to-Y mass ratio consistent with a compound?

**Step 1: Choose the ratio and keep the direction the same.** Compute $\dfrac{\text{mass of Y}}{\text{mass of X}}$ every time. Flipping the division in one trial would make equal ratios look different.

**Step 2: Compute each trial.**

- Trial 1: $\dfrac{3.20}{2.40} = 1.333\ldots$
- Trial 2: $\dfrac{8.00}{6.00} = 1.333\ldots$
- Trial 3: $\dfrac{2.00}{1.50} = 1.333\ldots$

*Rationale:* Carry the extra digits and round once at the end. Here all three come to 1.33 at three significant figures.

**Step 3: Interpret.** The ratio is the same (1.33) across trials that differ by a factor of 4 in size, so the data fit a compound's fingerprint. In whole-number form, 1.333… = 4/3, so X : Y = 3 : 4 by mass.

**Step 4: State the limit of the conclusion.** Agreement in these trials is evidence, not proof. A mixture could match by chance, so you test different sources and methods too (as with samples A to D).

#### Worked Example 2: Prediction from a fixed ratio

**Task.** A new water sample contains 45.0 g of water. How much oxygen does it hold?

**Step 1: Turn the fingerprint into parts.** Oxygen : hydrogen = 8 : 1, so 9 parts of water contain 8 parts oxygen.

**Step 2: Use the fraction as a conversion factor.** $\dfrac{8\ \text{g oxygen}}{9\ \text{g water}}$ equals the fixed composition, so it works like any conversion factor.

**Step 3: Multiply.**

$$
45.0\ \text{g water} \times \frac{8\ \text{g oxygen}}{9\ \text{g water}} = 40.0\ \text{g oxygen}
$$

**Step 4: Ledger check.** Hydrogen is $45.0 - 40.0 = 5.0$ g, and $40.0 \div 5.0 = 8.0$. ✓

#### Faded Example 1: Compare two compounds

> [!question] Faded Step  
> Two oxides of sulfur are analyzed. Oxide P: 4.00 g sulfur combines with 4.00 g oxygen. Oxide Q: 4.00 g sulfur combines with 6.00 g oxygen. (Done for you: oxygen per gram of sulfur in P is $4.00 \div 4.00 = 1.00$.) **Complete it:** (a) find oxygen per gram of sulfur in Q, (b) divide Q's oxygen mass by P's oxygen mass for the same 4.00 g of sulfur, (c) write the result as a ratio of small whole numbers.
>
> > [!check]- Answer & Why  
> > (a) $6.00 \div 4.00 = 1.50$ g oxygen per gram of sulfur.  
> > (b) $\dfrac{6.00}{4.00} = 1.50$. Both samples hold the same 4.00 g of sulfur, so the oxygen masses compare directly.  
> > (c) $1.50 = \dfrac{3}{2}$, so oxygen masses are in the ratio **3 : 2** (Q : P).
> >
> > *Why:* Multiple proportions requires a fixed mass of one element. Without that step the ratio of 1.50 to 1.00 would still be correct, but fixing the sulfur mass at 4.00 g makes the comparison direct. The whole numbers 3 and 2 are small, as the law predicts.

#### Faded Example 2: Predict, then check

> [!question] Faded Step  
> A lab makes water from 2.50 g of hydrogen plus enough oxygen. Using the fixed ratio, (a) predict the oxygen mass used, (b) predict the water mass formed, and (c) check your numbers with the mass ledger.
>
> > [!check]- Answer & Why  
> > (a) $2.50\ \text{g hydrogen} \times \dfrac{8\ \text{g oxygen}}{1\ \text{g hydrogen}} = 20.0$ g oxygen.  
> > (b) Mass in a closed system is conserved, so water $= 2.50 + 20.0 = 22.5$ g.  
> > (c) Ledger: in $= 22.5$ g, out $= 22.5$ g ✓. Also, $22.5 \times \tfrac{8}{9} = 20.0$ g oxygen, matching (a).
> >
> > *Why:* The fixed ratio lets you predict an unmeasured mass from a measured one, and the ledger from the previous unit confirms it.

#### Misconception Repair

**Misconception 1: "A compound is just its elements mixed together."**  
*Refutation:* Compare the two tables. Mixed hydrogen and oxygen gives *any* ratio (3, 8.5, 20, or whatever you pour). Water gives *only* 8 every time. A real mixture can be separated by physical means such as sorting or filtering, while a compound can only be separated by a chemical change, and then always in the same proportions.

**Misconception 2: "A compound's mass ratio depends on how it was made."**  
*Refutation:* Samples C and D are both 18.0 g of water, one taken apart and one built up from hydrogen and oxygen, and both have a ratio of 8.0. Method, source, and size do not change the ratio. Only *which compound it is* does. A different compound of the same elements (like the two carbon oxides) has a different, but still fixed, ratio.

**Boundary conditions.**

- The law holds to *measurement precision* for ordinary compounds. A ratio like 7.94 vs 8.00 can come from uncertainty in weighing, not from a failure of the law.
- Some solids, such as certain iron oxides, vary slightly in composition, so the law is a very good rule, not an absolute one.
- Multiple proportions only applies when the *same two elements* form *two or more* compounds.

### Exit Check (Production & Transfer)

> [!question] Exit Check 1: Causal explanation  
> In your own words, explain why a fixed oxygen-to-hydrogen mass ratio across many water samples is evidence that water is a compound and not a mixture. Then explain what would convince you that a substance *is* a mixture.
>
> > [!check]- Answer & Why  
> > A mixture's ratio is set by whoever combined the ingredients, so different samples would show different ratios. Water shows the same ratio (8 : 1) across different sizes, sources, and preparation methods, so the ratio belongs to *water itself*, which is what a compound's fingerprint means. A substance whose ingredient ratio changes from sample to sample, beyond measurement uncertainty, behaves as a mixture.

> [!question] Exit Check 2: Novel application  
> Three different oxides of nitrogen are analyzed. Each sample holds exactly 7.00 g of nitrogen: Oxide 1 holds 4.00 g oxygen, Oxide 2 holds 8.00 g, and Oxide 3 holds 16.00 g. (a) Find the oxygen mass ratio Oxide 1 : Oxide 2 : Oxide 3 in smallest whole numbers. (b) What does this say about how oxygen is combining? (c) A fourth nitrogen oxide is found. With 7.00 g of nitrogen it contains 12.00 g of oxygen. Is it consistent with the pattern? Explain.
>
> > [!check]- Answer & Why  
> > (a) Divide each oxygen mass by the smallest (4.00): $4.00 : 8.00 : 16.00 = 1 : 2 : 4$.  
> > (b) Oxygen combines in whole-number multiples (1, 2, 4) of a smallest amount, not in a smooth range of values. That suggests discrete units, though we have not yet said what they are.  
> > (c) $12.00 \div 4.00 = 3$, so the ratio to Oxide 1 is 3 : 1. This is still a small whole number, so it is *consistent* with multiple proportions. It would not have been consistent if the result had been something like 2.6 : 1.
> >
> > *Why:* Fixing the nitrogen mass at 7.00 g makes the oxygen masses directly comparable. The whole-number pattern, not any single number, is the evidence.

### Retention Anchors

**Core primitives**

- **Mass ratio** = mass of one element ÷ mass of another in the same sample (keep the direction consistent).
- **Law of definite proportions:** a compound has the same mass ratio of its elements in every sample.
- **Mass ratio = fingerprint:** it identifies the compound and lets you predict unmeasured masses (use it as a conversion factor).
- **Law of multiple proportions:** when the same two elements form more than one compound, the masses of one element that combine with a fixed mass of the other are in small whole-number ratios.

**Causal edges**

- Fixed ratio across sizes, sources, and methods → the ratio belongs to the substance itself → compound, not mixture.
- A freely adjustable ratio → set by the person mixing → mixture.
- Small whole-number ratios between two compounds → oxygen (for example) comes in discrete amounts → a hint, to be explained by a model in the next unit (ch01.it03).
- The mass ledger from ch01.it01 checks every calculation: in = out.

**Boundary conditions**

- True to measurement precision for ordinary compounds; some solids (certain iron oxides) vary slightly.
- Multiple proportions needs a fixed mass of one element for the comparison.
- The laws describe *what happens by mass*, not yet *why*. The next unit gives the explanation.

## Dalton's Atomic Model: Explaining the Mass Laws

## Dalton's Atomic Model: Explaining the Mass Laws

### Advance Organizer

You already know two patterns from measurement:

- **Closed-system mass ledger:** if nothing enters or leaves a container, its total mass stays the same, even while new substances form.
- **Fixed mass ratios (refresher):** a given compound always holds its elements in the same mass ratio, and two different compounds of the same two elements differ by small whole-number steps.

These patterns are **laws**: they say *what* happens, not *why*. This unit supplies the why with a **model**, a simplified picture that explains observations. John Dalton, an English scientist, published this one in the early 1800s.

```mermaid
flowchart LR
  A["Measured patterns: mass laws"] --> B["This unit: atom pictures that explain them"]
  B --> C["Next unit: written shorthand for the pictures"]
  C --> D["Later: predicting shapes, forces and reaction yields"]
```

> [!question] Entry Prediction  
> In a sealed, strong container, 4 g of hydrogen gas reacts completely with 32 g of oxygen gas and forms water. Write down your answers before reading on.
>
> 1. What mass of water forms?
> 2. If you could see the tiniest particles, which would you see?
>    - **A.** Hydrogen and oxygen have melted together into a new, smooth kind of stuff.
>    - **B.** The same particles as before, now grouped differently.
>    - **C.** Some hydrogen particles have turned into oxygen particles.

> [!check]- Answer & Why  
> **36 g** of water, and **B**.  
> The container is sealed, so the 4 g + 32 g is all still inside. In Dalton's model, the particles only change partners. Choice A is the "blending" idea and choice C is the "transforming" idea. Both are tested below.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The concrete picture

An **atom** is a tiny particle, the building block of an element in this model. A **cluster** is a group of atoms joined together. A **particle diagram** draws atoms as balls so that you can follow them.

Experiments show that hydrogen gas and oxygen gas each travel as joined *pairs* of atoms, and that each water cluster holds two hydrogen atoms and one oxygen atom. Take these as given facts. (Dalton himself did not have them right.)

The numbers on the balls are bookkeeping tags that let you trace each atom. Real atoms carry no tags.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 270" width="100%" role="img" aria-label="Particle diagram of hydrogen and oxygen regrouping into water">  
<title>Water formation particle diagram (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="270" fill="`#ffffff`" />  
<text x="320" y="20" font-size="14" font-weight="bold" text-anchor="middle" fill="`#111111`">Same six atoms, new grouping (svg_diagram)</text>  
<text x="145" y="48" font-size="13" text-anchor="middle" fill="`#111111`">Before: 2 hydrogen pairs, 1 oxygen pair</text>  
<text x="505" y="48" font-size="13" text-anchor="middle" fill="`#111111`">After: 2 water clusters</text>  
<g stroke="`#111111`" stroke-width="2" fill="`#ffffff`">  
<circle cx="70" cy="90" r="15" /><circle cx="98" cy="90" r="15" />  
<circle cx="70" cy="160" r="15" /><circle cx="98" cy="160" r="15" />  
<circle cx="428" cy="112" r="15" /><circle cx="492" cy="112" r="15" />  
<circle cx="518" cy="173" r="15" /><circle cx="582" cy="173" r="15" />  
</g>  
<g stroke="`#111111`" stroke-width="2" fill="`#b03a2e`">  
<circle cx="180" cy="125" r="24" /><circle cx="224" cy="125" r="24" />  
<circle cx="460" cy="92" r="24" /><circle cx="550" cy="153" r="24" />  
</g>  
<g font-size="13" text-anchor="middle" fill="`#111111`">  
<text x="70" y="95">1</text><text x="98" y="95">2</text><text x="70" y="165">3</text><text x="98" y="165">4</text>  
<text x="428" y="117">1</text><text x="492" y="117">2</text><text x="518" y="178">3</text><text x="582" y="178">4</text>  
</g>  
<g font-size="14" text-anchor="middle" fill="`#ffffff`">  
<text x="180" y="130">5</text><text x="224" y="130">6</text><text x="460" y="97">5</text><text x="550" y="158">6</text>  
</g>  
<line x1="290" y1="125" x2="345" y2="125" stroke="`#111111`" stroke-width="3" />  
<polygon points="345,117 362,125 345,133" fill="`#111111`" />  
<text x="323" y="112" font-size="12" text-anchor="middle" fill="`#111111`">spark</text>  
<text x="145" y="215" font-size="13" text-anchor="middle" fill="`#111111`">Mass: 4 + 32 = 36 units</text>  
<text x="505" y="215" font-size="13" text-anchor="middle" fill="`#111111`">Mass: 18 + 18 = 36 units</text>  
<circle cx="150" cy="247" r="9" fill="`#ffffff`" stroke="`#111111`" stroke-width="2" />  
<text x="166" y="252" font-size="12" fill="`#111111`">hydrogen atom: 1 unit</text>  
<circle cx="370" cy="247" r="13" fill="`#b03a2e`" stroke="`#111111`" stroke-width="2" />  
<text x="390" y="252" font-size="12" fill="`#111111`">oxygen atom: 16 units</text>  
</svg>

Here one **unit** means the mass of one hydrogen atom. An oxygen atom has about 16 times that mass.

Trace the tags: balls 1 to 6 all appear on both sides. None is new, none is missing, and none changed kind.

#### Step 2: Why the mass ratio is fixed

Every water cluster has the same contents, so for any number $N$ of clusters:

$$
\frac{\text{hydrogen mass}}{\text{oxygen mass}} = \frac{N \times 2 \times 1}{N \times 1 \times 16} = \frac{1}{8}
$$

$N$ cancels. A raindrop and a lake therefore have the same ratio, **1 g of hydrogen to 8 g of oxygen**.

#### Step 3: The abstract rules

| Dalton's statement | In plain words |
| --- | --- |
| 1. Elements are made of atoms | Matter comes in tiny pieces |
| 2. Atoms of one element are identical; different elements have different atoms | Each element has its own ball, with its own mass |
| 3. Compounds join atoms in fixed, small whole-number ratios | Every compound has a set recipe |
| 4. Chemical change rearranges atoms | No atom is created, destroyed or turned into another element |

```mermaid
flowchart TD
  R["Atoms only regroup"] --> M["Total mass is conserved"]
  K["Each atom keeps its mass"] --> M
  K --> D["A compound has a fixed mass ratio"]
  W["Fixed whole-number recipe"] --> D
  W --> P["Two compounds differ by whole-number steps"]
  K --> P
```

#### Step 4: Worked example, building a balanced picture

**Problem:** Nitrogen pairs and hydrogen pairs form ammonia. Each ammonia cluster holds 1 nitrogen atom and 3 hydrogen atoms. Draw a before and after with nothing left over, then find the hydrogen and ammonia masses for 7.0 g of nitrogen. A nitrogen atom is about 14 units.

Key: ■ nitrogen atom, ● hydrogen atom, [ ] joined cluster.

1. **Start with what comes in whole.** Nitrogen arrives as `[■■]`. *Why:* you cannot start with half a pair in the before picture.
2. **Build the product.** Two nitrogen atoms make two ammonia clusters. *Why:* each cluster takes exactly one.
3. **Supply the hydrogen.** Two clusters need 2 × 3 = 6 hydrogen atoms, which is three pairs. *Why:* add whole starting clusters and never change the product's recipe, because a different recipe is a different substance.
4. **Draw it.**

```plaintext
Before:  [■■]   [●●] [●●] [●●]
After:   [■●●●]   [■●●●]
```

5. **Check.** There are 2 ■ and 6 ● on both sides.
6. **Weigh the picture.** Nitrogen is 2 × 14 = 28 units and hydrogen is 6 × 1 = 6 units. Ammonia is 2 × 17 = 34 units. Indeed, 28 + 6 = 34.
7. **Scale to grams.** A real sample is a huge number of copies of this picture, so the ratio 28 : 6 : 34 holds in grams too.

$$
\text{scale factor} = \frac{7.0\ \text{g}}{28\ \text{g}} = 0.25
$$

$$
\text{hydrogen} = 6\ \text{g} \times 0.25 = 1.5\ \text{g} \qquad \text{ammonia} = 34\ \text{g} \times 0.25 = 8.5\ \text{g}
$$

Ledger check: 7.0 g + 1.5 g = 8.5 g.

#### Step 5: Faded example, your turn for the second half

Methane burns in oxygen to give carbon dioxide and water. The recipes are: methane, 1 carbon and 4 hydrogen; carbon dioxide, 1 carbon and 2 oxygen; water, 2 hydrogen and 1 oxygen. A carbon atom is about 12 units.

Key: ◆ carbon, ● hydrogen, ○ oxygen. You are given the start: `[◆●●●●]` plus some number of `[○○]`.

> [!question] Faded Step A  
> The one carbon atom goes into one carbon dioxide cluster. How many water clusters can you build, and how many oxygen pairs must be in the before picture? Draw both sides.

> [!check]- Answer & Why
>
> 
>
```plaintext
Before:  [◆●●●●]  [○○] [○○]
After:   [○◆○]    [●○●] [●○●]
```
>
> Four hydrogen atoms make **two** water clusters. The products then need 2 + 2 = 4 oxygen atoms, which is **two** pairs. You work out the products first because they tell you how much oxygen is required. All 1 ◆, 4 ● and 4 ○ appear on both sides.

> [!question] Faded Step B  
> For 4.0 g of methane, find the masses of oxygen used, carbon dioxide formed and water formed. Check the ledger.

> [!check]- Answer & Why  
> Picture masses in units: methane 16, oxygen 64, carbon dioxide 44, water 36 (two clusters of 18).  
> Scale factor: 4.0 g ÷ 16 g = 0.25.  
> Oxygen = **16 g**, carbon dioxide = **11 g**, water = **9.0 g**.  
> Ledger: 4.0 + 16 = 20 g before, and 11 + 9.0 = 20 g after. The match follows from every atom in the picture appearing on both sides.

### First-Principles Mechanism & Misconceptions

#### The causal chain

A balance adds up the masses of everything on it. If a reaction only regroups atoms, and each atom keeps its mass, then the balance is adding the same numbers in a different order. The total cannot change.

A compound's ratio is fixed because its recipe is fixed. Atoms come in whole pieces, so a recipe can hold 1 or 2 oxygen atoms per carbon atom, but not 1.4 in a single cluster.

#### Misconception 1: "Atoms change into other elements during a reaction"

> [!question] Predict  
> Electric current splits 18 g of water. A student says, "Atoms can transform, so we might get 10 g of hydrogen and 8 g of oxygen." What do you predict?

> [!check]- Answer & Why  
> **Refute:** you get about **2 g of hydrogen and 16 g of oxygen**, the elements in water's fixed ratio. No chemical reaction has produced an element that was absent from the starting materials, which is why alchemists could not make gold from lead this way.  
> **Repair:** new *substances* appear because atoms change *partners*. The element each atom belongs to stays the same.

#### Misconception 2: "Atoms blend into a new material inside a compound"

> [!question] Predict  
> Water behaves nothing like hydrogen or oxygen: hydrogen burns, but water can put out fires. Does this show that the two kinds of atom have merged, like blue and yellow paint making green? What would blending predict about mass ratios?

> [!check]- Answer & Why  
> **Refute:** paint can be blended in any proportion, giving every shade in between. Compounds do not work that way. Carbon monoxide holds 16 g of oxygen per 12 g of carbon, and carbon dioxide holds 32 g. Adding a little extra oxygen to carbon monoxide does not create a slightly richer compound. Whole atoms must be added to whole clusters.  
> **Repair:** each atom is retained inside the cluster. A substance's behaviour depends on *how atoms are grouped*, much as "tea" and "eat" use the same letters to make different words.

#### Where the model applies, and where it breaks

| Dalton's claim or limit | What we now know | What to do |
| --- | --- | --- |
| Atoms cannot be divided | Atoms have internal parts (later units) | Treat them as whole balls for mass bookkeeping in reactions |
| Atoms of one element are identical | They can differ somewhat in mass (later units) | Use one typical mass per element for now |
| Elements never change | Radioactive processes can change one element into another | Apply the rule to **chemical** change only |
| Recipes are small whole numbers | A few solids, such as one iron oxide, vary slightly; some clusters are very large | Expect exceptions to "small" and, rarely, to "fixed" |
| The model gives recipes | It does not say *why* atoms join or in which numbers | Later units use electric charge to explain this |

A mass ratio alone does not reveal the recipe. You also need the mass of each kind of atom. Dalton assumed water was 1 hydrogen to 1 oxygen, which was wrong.

### Contrasting Cases

| Case | Zoomed-in picture | Hydrogen : oxygen by mass | Verdict |
| --- | --- | --- | --- |
| Water | Every cluster `[●○●]` | 2 : 16 = 1 : 8 | A compound |
| Hydrogen peroxide | Every cluster `[●○○●]` | 2 : 32 = 1 : 16 | A **different** compound of the same elements |
| **Non-example:** unreacted gases | Separate `[●●]` and `[○○]` side by side | Whatever you put in | A mixture, not a compound |

- **Water vs. peroxide:** for the same 1 g of hydrogen, the oxygen masses are 8 g and 16 g, a ratio of 1 : 2. This is the law of multiple proportions, produced by counting atoms.
- **Compound vs. mixture:** both contain hydrogen and oxygen atoms. Only the compound joins them in a set recipe.

### Exit Check (Unassisted Production)

Close the sections above. Write and draw by hand before opening any answer.

> [!question] 1. Mechanism recall  
> Explain in two or three sentences why (a) mass is conserved in a sealed reaction and (b) a compound has a fixed mass ratio.

> [!check]- Answer & Why  
> (a) Atoms are only regrouped, and each keeps its mass, so the total is the same sum before and after.  
> (b) Every cluster of the compound has the same whole-number recipe, and each element's atom has a set mass, so the ratio is the same for any number of clusters.  
> A full answer names both *what stays the same* and *why that fixes the number*. "Because mass is conserved" only restates the law.

> [!question] 2. Discrimination  
> ◆ is carbon, ○ is oxygen, ▲ is another element. Which changes are possible chemical reactions?
>
> - P: `[◆] [○○]` → `[○◆○]`
> - Q: `[◆] [○○]` → `[◆○]`
> - R: `[◆] [◆] [○○]` → `[◆○] [◆○]`
> - S: `[◆] [○○]` → `[○◆▲]`

> [!check]- Answer & Why  
> **P and R are possible.** Every atom is present on both sides. They form carbon dioxide and carbon monoxide.  
> **Q is impossible** as drawn, because one oxygen atom has vanished.  
> **S is impossible**, because an oxygen atom became a ▲ atom. The number of balls matches, but the *kinds* must match too.

> [!question] 3. Novel transfer  
> Two invented elements: ■ (10 units, single atoms) and ▲ (2 units, joined pairs). They form a compound with the recipe 1 ■ and 3 ▲. You start with 4 ■ and 8 pairs of ▲.
>
> 1. Draw before and after, with every atom accounted for.
> 2. Show that the mass in units is conserved.
> 3. A different sample makes 32 g of the compound. How many grams of each element did it use?

> [!check]- Answer & Why
>
> 
>
```plaintext
Before:  ■ ■ ■ ■   [▲▲] [▲▲] [▲▲] [▲▲] [▲▲] [▲▲] [▲▲] [▲▲]
After:   [■▲▲▲] [■▲▲▲] [■▲▲▲] [■▲▲▲]   [▲▲] [▲▲]
```
>
> The four ■ atoms allow four clusters, which use 12 of the 16 ▲ atoms. The other **4 ▲ atoms remain** as two pairs. Leftovers must be drawn, because atoms do not disappear just because they did not react.  
> **Mass:** before, 40 + 32 = 72 units. After, (4 × 16) + 8 = 72 units.  
> **Grams:** one cluster has ■ : ▲ : compound = 10 : 6 : 16. The scale factor is 32 ÷ 16 = 2, giving **20 g of ■ and 12 g of ▲**. Leftover atoms are not part of the compound, so they do not enter its ratio.

> [!question] 4. Spiral link: the open container  
> Charcoal (mostly carbon) burns on an open balance and the reading falls. Has the closed-system law failed? Explain with atoms.

> [!check]- Answer & Why  
> No. The balance is weighing an **open** system. Carbon atoms join oxygen atoms from the air and leave as gas clusters. They still exist and still have mass, but they are no longer on the pan. Collect everything that enters and leaves, and the ledger balances.

> [!question] 5. Spiral link: two compounds  
> Compound X has 7 g of nitrogen per 8 g of oxygen. Compound Y has 7 g of nitrogen per 4 g of oxygen. Nitrogen atoms are 14 units and oxygen atoms 16 units. X's cluster is 1 nitrogen and 1 oxygen. Find the simplest recipe for Y.

> [!check]- Answer & Why  
> Y is **2 nitrogen to 1 oxygen**. Check: (2 × 14) : 16 = 28 : 16 = 7 : 4.  
> Per the same nitrogen mass, Y has half as much oxygen as X. With whole atoms, you express "half an oxygen per nitrogen" as one oxygen per two nitrogens.

### Retention Anchors

**Primitives**

- **Atom:** the building block of an element; in this model, one mass per element.
- **Compound:** different atoms joined in a fixed whole-number recipe.
- **Chemical change:** the same atoms with new partners.

**Causal edges**

- Atoms only regroup, and each keeps its mass → total mass is conserved.
- Fixed recipe and fixed atom masses → fixed mass ratio.
- Atoms come in whole pieces → compounds of the same elements differ in whole-number steps.
- A balanced picture → a mass ratio → scale it to any number of grams.

**Refuted**

- ✗ "Reactions turn atoms into other elements." They regroup.
- ✗ "Atoms blend inside compounds." Each one is retained.

**Boundary:** indivisible, identical atoms are a simplification that later units refine. The regrouping logic of mass conservation in chemical change survives.

## Reading Formulas and Counting Atoms

## Reading Formulas and Counting Atoms

### Advance Organizer

**Where you are.** This is Chapter 1, Unit 13 of 50. Dalton's model (the previous unit) said two things you will lean on here: atoms are rearranged in a chemical change, never created or destroyed, and a compound is a fixed, small, whole-number ratio of atoms.

**The problem this unit solves.** Chemists write that ratio in a compact shorthand: `Al₂(SO₄)₃`, `3Fe(NO₃)₂(aq)`. Every later skill in this course starts by reading that shorthand correctly. To check that a reaction conserves atoms, you must count the atoms on each side. To predict amounts, you must first know what is in the formula. A miscount here silently breaks everything after it.

**What you will be able to do.** Given a formula with a coefficient, parentheses, and a state label, you will produce a complete atom tally (a table of how many atoms of each element are present) with no help.

This unit introduces four things:

- element symbols, subscripts, parentheses, and state labels
- the rule that a coefficient multiplies the whole formula
- the atom-tally table

By default, an unwritten subscript or coefficient means 1.

> [!question] Entry Prediction  
> The formula for slaked lime, a white powder used in mortar, is `Ca(OH)₂`. Before reading further, commit to two numbers:
>
> 1. How many oxygen (O) atoms are in one copy of `Ca(OH)₂`?
> 2. How many hydrogen (H) atoms are in `3Ca(OH)₂`?
>
> Write down a guess and the reason for it.

> [!check]- Answer & Why  
> One copy has 1 Ca, **2 O**, and 2 H. `3Ca(OH)₂` has 3 Ca, 6 O, and **6 H**.
>
> The small 2 written after the closing parenthesis multiplies *everything inside the parentheses*, so both O and H are doubled. A common wrong guess is "1 O", which assumes the 2 attaches only to H. The leading 3 then multiplies the whole formula again: $3 \times 2 = 6$ for H.
>
> If you guessed differently, that is useful: the rules below replace the guess with a procedure.

### Concrete-to-Abstract Model

#### A grounded case: water in three states

You already know water. You have boiled it, frozen it, and watched steam rise. Its formula is `H₂O`. Read it symbol by symbol:

- **Element symbol.** `H` and `O` are one- or two-letter abbreviations. The first letter is always capital and the second, if present, is lowercase. This matters: `CO` is carbon plus oxygen, but `Co` is a single element, cobalt. Some symbols come from older Latin names, such as `Fe` for iron (*ferrum*). You look symbols up in a table; you do not memorize them all today.
- **Subscript.** The small number written *low and after* a symbol says how many atoms of that element are in one copy of the formula. `H₂O` means 2 H and 1 O. No subscript means 1.

The three states of water are written `H₂O(s)` for ice, `H₂O(l)` for liquid water, and `H₂O(g)` for steam.

- **State label.** `(s)` means solid, `(l)` liquid, `(g)` gas, and `(aq)` aqueous, meaning dissolved in water (like salt stirred into a glass of water).

A state label says *what condition the substance is in*, not *what it is made of*. Ice, water, and steam have identical atom tallies, and the letters in a state label are never counted as atoms.

#### Coefficient: how many copies

A **coefficient** is a number written *full-size, in front of* a formula. It says how many copies of that whole formula you have. Think of a sandwich recipe: one sandwich is 2 slices of bread plus 1 slice of cheese. Two sandwiches is $2 \times (2 \text{ bread} + 1 \text{ cheese}) = 4$ bread and 2 cheese. The 2 multiplies *everything in the sandwich*.

Chemistry works the same way. `2H₂O` is two copies of `H₂O`: 4 H and 2 O.

| Written | Position | Meaning |
| --- | --- | --- |
| coefficient (`2` in `2H₂O`) | full-size, in front | number of copies of the whole formula |
| subscript (`₂` in `H₂O`) | small, low, after a symbol or `)` | atoms (or groups) per copy |

#### Parentheses: a bundle that travels together

Parentheses mark a bundle of atoms that appears as a unit. A subscript after the closing parenthesis multiplies every atom inside. Here is `2Mg(OH)₂(s)` (magnesium hydroxide, the active ingredient in milk of magnesia) as a structure:

```mermaid
flowchart TD
  C["Coefficient 2<br/>(2 copies of the whole formula)"] --> F["Mg(OH)₂<br/>one copy"]
  F --> Mg["Mg<br/>subscript 1 (unwritten)"]
  F --> G["(OH) bundle<br/>subscript 2 after ')'"]
  G --> O["O: 1 per bundle"]
  G --> H["H: 1 per bundle"]
  Mg --> TM["2 × 1 = 2 Mg"]
  O --> TO["2 × 2 × 1 = 4 O"]
  H --> TH["2 × 2 × 1 = 4 H"]
```

#### The invariant

For any element, multiply the numbers on the path from the coefficient down to that symbol:

$$
N_{\text{element}} = (\text{coefficient}) \times (\text{bundle subscript}) \times (\text{own subscript})
$$

If the same symbol appears in more than one place in a formula (as C does in `CH₃COOH`, acetic acid, the sour part of vinegar), compute each place and add them.

#### From one formula to one side of an equation

A side of a chemical equation is several formulas joined by `+`. Tally each term, then add by element. Take `CH₄(g) + 2O₂(g)`, the left side of methane burning:

| Element | `CH₄(g)` | `2O₂(g)` | Side total |
| --- | --- | --- | --- |
| C | 1 | 0 | **1** |
| H | 4 | 0 | **4** |
| O | 0 | $2 \times 2 = 4$ | **4** |

The tally is the tool for the question Dalton's model raises: do atoms on one side match atoms on the other? Comparing sides is a later skill. Here you build the count it depends on.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: `Al₂(SO₄)₃`

**Step 1: Mark the features.** There is no leading number, so the coefficient is 1. There is no state label. The symbols are `Al`, `S`, and `O`. The bundle `(SO₄)` has a 3 after the closing parenthesis. Inside the bundle, `S` has no subscript (1) and `O` has 4.

**Step 2: Build the table.** The bundle appears 3 times, and each bundle holds 1 S and 4 O. That is why those counts are multiplied.

| Symbol | Multiplier chain | Count |
| --- | --- | --- |
| Al | 1 copy × 2 (own subscript) | 2 |
| S | 1 × 3 (bundle) × 1 (own, unwritten) | 3 |
| O | 1 × 3 (bundle) × 4 (own) | 12 |

**Step 3: Verify by a second route.** One `(SO₄)` bundle has $1 + 4 = 5$ atoms. Three bundles give 15. Add the 2 Al atoms to get 17. The table gives $2 + 3 + 12 = 17$. ✓

**Why verify twice?** The two routes use different arithmetic, so a slip in one will not match the other. The counts are exact because you are counting, not measuring, so there is nothing to round.

#### Faded example A (one row given)

Tally `2(NH₄)₂SO₄(aq)`, ammonium sulfate dissolved in water, a common fertilizer. The `(aq)` at the end is a state label, not a bundle, because it holds only lowercase letters and no number follows it.

| Symbol | Multiplier chain | Count |
| --- | --- | --- |
| N | 2 × 2 × 1 | 4 |
| H | ? | ? |
| S | ? | ? |
| O | ? | ? |

> [!question] Faded Step  
> Complete the H, S, and O rows, then confirm your total with a second route (count the atoms in one copy, then multiply by the coefficient).

> [!check]- Answer & Why
>
> - **H:** $2 \times 2 \times 4 = 16$. The coefficient gives 2 copies, the bundle `(NH₄)` appears 2 times, and each bundle holds 4 H.
> - **S:** $2 \times 1 = 2$. There are no parentheses around S and it has no subscript, so only the coefficient multiplies it.
> - **O:** $2 \times 4 = 8$. The 4 is O's own subscript, and the coefficient doubles it.
>
> **Total:** $4 + 16 + 2 + 8 = 30$. Second route: one copy has $2 \times (1 + 4) = 10$ atoms in the `(NH₄)₂` part plus 5 in `SO₄`, which is 15 per copy, and $2 \times 15 = 30$ ✓.
>
> The `(aq)` contributes nothing because it says "dissolved in water", not "contains an atom".

#### Faded example B (unassisted table)

> [!question] Faded Step  
> Tally `3Fe(NO₃)₂(aq)`. Draw your own table with columns Symbol, Multiplier chain, and Count. Then verify the total by a second route.

> [!check]- Answer & Why
>
| Symbol | Multiplier chain | Count |
| --- | --- | --- |
| Fe | 3 × 1 | 3 |
| N | 3 × 2 × 1 | 6 |
| O | 3 × 2 × 3 | 18 |
>
> Total: $3 + 6 + 18 = 27$. Second route: one copy is $1 + 2 \times (1 + 3) = 9$ atoms, and $3 \times 9 = 27$ ✓.
>
> The common slip is forgetting the coefficient on the bundle's atoms, giving 2 N and 6 O instead of 6 N and 18 O. The chain-of-multipliers column prevents this, because each atom is multiplied by every number above it.

#### Misconception repair 1: "Changing a subscript fixes an imbalance"

Suppose you need more oxygen and write `H₂O₂` in place of `H₂O`. This feels like adding one more atom, but it is a different substance. `H₂O₂` is hydrogen peroxide, a bleach and disinfectant, not drinking water.

**Why this fails.** Dalton's definite proportions say a compound has a fixed atom ratio, and that ratio *defines* the substance. Changing a subscript changes the ratio, so it changes which substance you have written. Water and hydrogen peroxide are a textbook case of multiple proportions: for 2 H, one has 1 O and the other has 2 O, a small whole-number ratio of 1 : 2.

The legitimate tool for changing quantities is the **coefficient**. It changes how many copies you have without changing what each copy is.

#### Misconception repair 2: "A coefficient multiplies only the first symbol"

A tempting misreading of `2H₂O` is "2H₂, then one O", which gives 4 H and 1 O.

> [!question] Check the misreading  
> Under the "first symbol only" reading, `2H₂O` has 4 H and 1 O. Under the correct reading it has 4 H and 2 O. Using what you know about Dalton's model, why must the second reading be right?

> [!check]- Answer & Why  
> `2H₂O` means two separate copies of water. Each copy is `H₂O`, containing 2 H and 1 O, so the second copy needs an O too. The wrong reading would have an oxygen atom missing from the second copy. Atoms are not destroyed, so there is nowhere for it to have gone.
>
> The sandwich analogy says the same: ordering 2 sandwiches does not give you 2 slices of bread and only 1 piece of cheese. A coefficient multiplies *every* atom in the formula, including those inside parentheses.

### Exit Check (Production & Transfer)

> [!question] Production  
> Tally `2Ca₃(PO₄)₂(s)` (calcium phosphate, a solid in bone and teeth). Build the table and verify the total by a second route.

> [!check]- Answer & Why
>
| Symbol | Multiplier chain | Count |
| --- | --- | --- |
| Ca | 2 × 3 | 6 |
| P | 2 × 2 × 1 | 4 |
| O | 2 × 2 × 4 | 16 |
>
> Total: $6 + 4 + 16 = 26$. Second route: one copy has $3 + 2 \times (1 + 4) = 13$ atoms, and $2 \times 13 = 26$ ✓.
>
> `Ca₃` has its own subscript (not a bundle), so only 3 multiplies Ca. The `(PO₄)₂` bundle's 2 multiplies both P and O inside it. The `(s)` is a state label and is not counted.

> [!question] Causal explanation  
> A student has 1 O atom on the left of an equation and needs 2. They change `H₂O` to `H₂O₂` "just to fix the count". Explain in two or three sentences why this does not fix anything, and what they should adjust instead.

> [!check]- Answer & Why  
> The subscript is part of the substance's identity: it records the fixed atom ratio of that compound. Changing `H₂O` to `H₂O₂` writes hydrogen peroxide instead of water, so the student has swapped one substance for another instead of counting the original one correctly. The coefficient is the legitimate lever: `2H₂O` means two copies of water, giving 2 O without changing what each copy is.

> [!question] Transfer: tally one side and compare  
> Tally the right side of the methane-burning equation, `CO₂(g) + 2H₂O(l)`, using a table with a column per term and a total column. Then compare your totals to the left-side totals computed earlier (C 1, H 4, O 4). What do you find, and what does it say about atoms in this change?

> [!check]- Answer & Why
>
| Element | `CO₂(g)` | `2H₂O(l)` | Side total |
| --- | --- | --- | --- |
| C | 1 | 0 | **1** |
| H | 0 | $2 \times 2 = 4$ | **4** |
| O | 2 | $2 \times 1 = 2$ | **4** |
>
> The tallies match the left side (C 1, H 4, O 4). Atoms were rearranged from `CH₄` and `O₂` into `CO₂` and `H₂O`, with none created or destroyed, which is Dalton's account of conservation of mass in terms you can now count.

> [!question] Boundary condition  
> Both ethanol (the alcohol in drinks) and dimethyl ether (a gas used as a propellant) have the formula `C₂H₆O`. What does the atom tally tell you about them, and what can't it tell you?

> [!check]- Answer & Why  
> The tally says both contain 2 C, 6 H, and 1 O per copy, which is identical. It cannot say how those atoms are connected or arranged, and ethanol and dimethyl ether differ in exactly that, so they behave very differently (one is a liquid, one a gas, at room temperature). A formula gives **atom ratios only**, not connectivity or shape. Later units add the structure needed to tell such substances apart.

### Retention Anchors

**Core primitives**

- A formula is a multiset of atoms: a list of how many of each element, not a picture.
- Symbols: first letter capital, second lowercase (`Co` ≠ `CO`).
- Subscript: atoms or bundles per copy. Coefficient: copies of the whole formula. Unwritten means 1.
- Parentheses plus a subscript form a bundle whose atoms are all multiplied.
- State labels `(s)`, `(l)`, `(g)`, `(aq)` describe condition and are never counted.
- Tally by chain of multipliers: $N = \text{coefficient} \times \text{bundle subscript} \times \text{own subscript}$. Add the places if a symbol appears more than once.

**Causal edges**

- Subscript fixes atom ratio, so it fixes identity (definite proportions), so changing it changes the substance (`H₂O` → `H₂O₂`).
- Coefficient changes the number of copies, so it multiplies every atom and leaves identity unchanged.
- Counting is exact, so a tally is a reliable base for checking conservation of atoms.
- Verify every tally by a second route (atoms per copy × coefficient).

**Boundary conditions**

- The tally gives atom counts only, not bonds, shape, or arrangement (`C₂H₆O` is ethanol or dimethyl ether).
- It says nothing yet about mass or amounts. Those require ideas introduced later.
- Why bundles and ratios like 2 : 3 occur at all (for example in `Al₂(SO₄)₃`) will be explained later with the attraction of opposite charges (Coulomb's law). Here you only read them.

## Evidence for Subatomic Structure: Electron, Nucleus, Proton, Neutron

## Evidence for Subatomic Structure: Electron, Nucleus, Proton, Neutron

### Advance Organizer

**Where this fits.** In ch01.it03 you learned Dalton's model: every element is made of identical, indivisible atoms that are rearranged, never created or destroyed. That model explains conservation of mass and the fixed mass ratios of compounds. It cannot explain *why* atoms of different elements bond differently, or why some substances conduct electricity. To explain those, we need to know what an atom is made of.

**The problem this unit solves.** We cannot see atoms. So how do we learn their structure? We fire things at matter, watch how the things bend or bounce, and reason backward from the pattern. This unit follows two famous experiments of that kind and ends with a "parts list": electron, nucleus, proton, neutron.

**Prerequisite refreshers (one line each):**

- *Dalton's model (ch01.it03):* atoms are treated as indivisible lumps, a model whose limits we now test.
- *Coulomb's law (ch00.it06):* like charges repel, unlike charges attract, and the force is proportional to $q_1 q_2 / r^2$.
- *Scientific notation (ch00.it01):* a number written as $a \times 10^n$, where dividing powers of ten means subtracting exponents.

**New vocabulary, pre-taught:**

- *Cathode*: the negative metal plate in an electrical circuit. *Anode*: the positive one.
- *Cathode ray*: a glowing beam that travels from the cathode to the anode inside a sealed, nearly air-free glass tube.
- *Alpha particle*: a fast-moving, positively charged particle thrown out by certain radioactive materials. It is about 7300 times heavier than an electron.
- *Femto (f)*: the SI prefix for $10^{-15}$, like pico ($10^{-12}$) but a thousand times smaller. $1\ \text{fm} = 10^{-15}\ \text{m}$.

---

> [!question] Entry Prediction  
> Imagine a narrow beam of unknown particles travelling in a straight line between two flat metal plates. The top plate is charged **positive** and the bottom plate is charged **negative**. Experimenters see the beam's spot land *higher* than where it would land with no charge on the plates.
>
> 1. Is the beam positive, negative, or neutral?
> 2. Now suppose you fire small, fast, positive particles at a thin sheet of metal foil. If an atom were a smooth, solid ball of material, what would you expect the particles to do?
>
> Commit to both answers before reading on.

> [!check]- Answer & Why
>
> 1. **Negative.** Unlike charges attract, so a beam pulled toward the *positive* top plate must carry negative charge. A neutral beam would feel no force and go straight.
> 2. If the atom were a smooth solid ball with its positive charge spread evenly, you would expect the particles to be nudged only slightly, since no spot has concentrated force. They would all emerge slightly bent, none bouncing back. Part of the surprise of this unit is that reality differs.

---

### Intuition to Formalism (Concreteness Fading)

#### Stage 1 — Concrete: the cathode-ray tube (1897)

J. J. Thomson sealed two metal plates in a glass tube with almost all the air pumped out, then connected a high voltage across them. A glowing beam crossed the tube from the cathode to the anode. He then put a pair of charged plates beside the beam.

> **Worked Example A — predicting the bend**
>
> *Setup:* the beam travels left to right. The top plate is positive and the bottom plate is negative.
>
| Step | Reasoning | Why |
| --- | --- | --- |
| 1 | The beam starts at the *negative* cathode. | Negative charge is pushed away from the negative plate, which is why the beam leaves it. |
| 2 | The beam particles carry negative charge, so the positive top plate attracts them and the negative bottom plate repels them. | Unlike charges attract and like charges repel (Coulomb). |
| 3 | Both effects push the beam *upward*. | The two forces point the same way, so they add. |
| 4 | The beam keeps moving rightward while being pushed upward, so it curves smoothly upward. | A steady sideways push on something already moving forward bends its path, like a ball thrown across a room curving downward under gravity. |
| 5 | Swap the plate polarity (top negative, bottom positive) and the curve flips downward. | The force reverses direction. |
>
> *Result:* the beam is negative.

Thomson saw two further things:

- The beam behaved identically whichever metal the cathode was made of. So the negative particles are a **common ingredient of every kind of matter**, and Dalton's "indivisible atom" was incomplete. We call this ingredient the **electron**.
- By measuring how far the beam bent for a known field, he found the ratio of the beam particle's charge to its mass, $q/m \approx 1.76 \times 10^{11}\ \text{C/kg}$. This was about 1800 times larger than that of any charged atom previously measured. In 1909 Robert Millikan measured the electron's charge directly, $q = 1.602 \times 10^{-19}\ \text{C}$, the same magnitude as the smallest charge carried by charged atoms. A ratio about 1800 times bigger with the same charge means the mass must be about 1800 times *smaller*: $m \approx 9.109 \times 10^{-31}\ \text{kg}$.

---

#### Stage 2 — Representational: Rutherford's gold-foil scattering (1909–1911)

At that time the leading model was the "plum pudding": a smooth, sphere-wide cloud of positive charge with tiny negative electrons sprinkled through it. Ernest Rutherford's team (Geiger and Marsden did the counting) fired alpha particles at gold foil only a few hundred atoms thick.

A smooth positive cloud spreads its force thinly, so each alpha particle should be bent only a little. An electron is far too light to push a 7300-times-heavier alpha particle around, like a pea hitting a bowling ball.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 540 260" role="img" aria-label="Alpha particle paths through thin foil containing tiny nuclei (svg_diagram)" style="max-width:100%;height:auto;font-family:sans-serif;font-size:12px">  
 <title>Alpha-particle scattering from tiny nuclei in a foil (svg_diagram)</title>  
 <rect x="235" y="15" width="50" height="230" fill="none" stroke="currentColor" stroke-dasharray="5,4" />  
 <text x="228" y="10" fill="currentColor">thin foil</text>  
 <circle cx="260" cy="130" r="4" fill="#d33" />  
 <circle cx="260" cy="190" r="4" fill="#d33" />  
 <circle cx="260" cy="60" r="4" fill="#d33" />  
 <text x="272" y="64" fill="currentColor">nucleus (tiny, positive)</text>  
 <polyline points="15,40 525,40" fill="none" stroke="currentColor" stroke-width="2" />  
 <polyline points="15,100 525,102" fill="none" stroke="currentColor" stroke-width="2" />  
 <polyline points="15,150 235,150 275,162 345,225" fill="none" stroke="currentColor" stroke-width="2" />  
 <polyline points="15,192 250,192 120,244" fill="none" stroke="currentColor" stroke-width="2" />  
 <text x="15" y="32" fill="currentColor">most: straight through</text>  
 <text x="15" y="92" fill="currentColor">most: straight through</text>  
 <text x="300" y="238" fill="currentColor">few: large bend</text>  
 <text x="20" y="215" fill="currentColor">very rare: bounces back</text>  
</svg>

| Observation | Number of cases | What it implies (causal reasoning) |
| --- | --- | --- |
| Alpha particle passes through with almost no bend | The vast majority | Most of an atom exerts very weak force on a positive particle passing through, so there is no large positive lump in the way. |
| Alpha particle deflected by a large angle | A few | It passed close to something strongly positive; Coulomb force grows as $1/r^2$, so close passes give large forces. |
| Alpha particle bounces back (more than $90^\circ$) | About 1 in 8000 | It met a positive charge both heavy and tiny. A light electron or a spread-out cloud cannot reverse a fast, heavy alpha particle. |

Rutherford's famous comparison: it was as if a shell fired at tissue paper had bounced back.

---

#### Stage 3 — Abstract invariant: the nuclear atom

The rule that summarizes both experiments:

> An atom has a tiny, dense, **positive nucleus** holding nearly all its mass, with much lighter **negative electrons** outside it. The positive and negative charges together make the atom uncharged overall.

The sizes are the surprise:

- Atom radius: about $10^{-10}\ \text{m}$
- Nucleus radius: about $10^{-15}\ \text{m}$ (1 fm), an order-of-magnitude value that varies somewhat from nucleus to nucleus

> **Worked Example B — the size ratio**
>
| Step | Work | Why |
| --- | --- | --- |
| 1 | $\dfrac{r_\text{atom}}{r_\text{nucleus}} = \dfrac{10^{-10}\ \text{m}}{10^{-15}\ \text{m}}$ | We want how many times bigger one length is than the other; units cancel. |
| 2 | $= 10^{-10-(-15)} = 10^{5}$ | Dividing powers of ten subtracts exponents. |
| 3 | If the nucleus were a marble 1 cm across, the atom's width would be $10^5 \times 1\ \text{cm} = 10^5\ \text{cm}$. | Scaling a recipe: multiply the nucleus size by the ratio. |
| 4 | $10^5\ \text{cm} \times \dfrac{1\ \text{m}}{100\ \text{cm}} \times \dfrac{1\ \text{km}}{1000\ \text{m}} = 1\ \text{km}$ | Chained conversion factors, each equal to 1. |
| 5 | Volume scales as length cubed: $(10^5)^3 = 10^{15}$. | Cubed units cube the ratio. |
>
> *Result:* the atom's width is about $10^5$ times its nucleus's, so the nucleus fills only about one part in $10^{15}$ of the atom's volume. A marble-sized nucleus sits at the centre of an atom about a kilometre wide.

---

### First-Principles Mechanism & Misconceptions

#### Why does a tiny nucleus explain every observation?

1. **Coulomb's law is steep.** Halving the distance between two charges multiplies the force by $2^2 = 4$. Far from the nucleus the alpha particle feels almost nothing; very close it feels a huge repulsion.
2. **The nucleus is a very small target.** Because the ratio is $10^5$, almost every alpha particle passes at a distance that is "far" in this sense and barely bends.
3. **The nucleus is heavy.** A gentle nudge cannot reverse a fast alpha particle, so a rare head-on approach to something much heavier makes the alpha particle bounce back.
4. **Electrons are negligible.** They are too light to bend an alpha particle appreciably.

#### What is the nucleus made of?

- **Proton.** Rutherford identified it in 1919. It carries charge $+1.602 \times 10^{-19}\ \text{C}$, equal in size and opposite in sign to the electron's, and has mass $1.673 \times 10^{-27}\ \text{kg}$.
- **Neutron.** James Chadwick identified it in 1932. It carries no charge and has mass $1.675 \times 10^{-27}\ \text{kg}$. Protons repel each other by Coulomb's law, so a cluster of protons would fly apart. Neutral particles add mass, and a separate, very short-range attraction (the strong force) holds the nucleus together. This unit does not develop that force further.

| Particle | Charge (relative to proton) | Mass (kg) | Mass relative to proton |
| --- | --- | --- | --- |
| Electron | $-1$ | $9.109 \times 10^{-31}$ | about $1/1837$ |
| Proton | $+1$ | $1.673 \times 10^{-27}$ | $1$ |
| Neutron | $0$ | $1.675 \times 10^{-27}$ | about $1.001$ |

> **Worked Example C — electron versus proton mass**
>
| Step | Work | Why |
| --- | --- | --- |
| 1 | $\dfrac{m_\text{p}}{m_\text{e}} = \dfrac{1.673 \times 10^{-27}\ \text{kg}}{9.109 \times 10^{-31}\ \text{kg}}$ | A ratio shows how many times heavier; kg cancels. |
| 2 | $= \dfrac{1.673}{9.109} \times 10^{-27-(-31)} = 0.18366 \times 10^{4}$ | Divide the coefficients, subtract exponents, and carry extra digits. |
| 3 | $= 1837$ (rounded once, to 4 sig figs, matching the data) | Round only at the end. |
>
> *Result:* a proton is about 1837 times heavier than an electron. The nucleus therefore holds essentially all of the atom's mass even though it occupies almost none of its volume.

#### Misconception 1: "An atom is a solid ball."

> [!question] Predict  
> If an atom were a solid ball of matter, what would almost every alpha particle do when sent at a gold foil several hundred atoms thick?

> [!check]- Answer & Why (Refute → Repair)  
> **Predict:** most would be stopped or sharply scattered, since a solid ball would block them.  
> **Refute:** nearly all alpha particles passed straight through hundreds of atom-layers. That is possible only if most of each atom's volume contains nothing that can exert a strong force on a positive particle.  
> **Repair:** the atom is a tiny, dense, positive nucleus surrounded by electrons far lighter and spread over a much larger region. The nucleus fills only about $10^{-15}$ of the atom's volume, so "mostly empty space" is the right picture of where heavy matter is.  
> **Boundary:** "empty" means empty of nucleus-sized lumps. The region is not a literal vacuum, since the electrons are somewhere in it.

#### Misconception 2: "Electrons orbit the nucleus like planets on fixed paths."

> [!question] Predict  
> Treat an electron as a charge circling the nucleus the way Earth circles the Sun. Circular motion means constantly changing direction, which is acceleration. Classical physics says an accelerating charge gives off electromagnetic waves, so what should happen to the electron's energy, and therefore its orbit?

> [!check]- Answer & Why (Refute → Repair)  
> **Predict:** the electron radiates (loses) energy, so it moves inward in a spiral and collapses into the nucleus. Classical calculations give a collapse time of roughly $10^{-11}\ \text{s}$.  
> **Refute:** real atoms are stable and last indefinitely, so the planetary model cannot be right as a classical model.  
> **Repair:** Rutherford's experiments show *where the positive charge is*, not how electrons are arranged. A different, non-classical description (the quantum shell model) is needed. We build that in later units.  
> **Boundary:** the nuclear atom (small dense positive centre, light negative electrons) stands. The planetary picture of electron motion does not.

---

### Contrasting Cases

**Case table: how charged beams bend between a positive top plate and a negative bottom plate**

| Beam | Charge | Mass | Behavior | Why |
| --- | --- | --- | --- | --- |
| Electron beam (cathode ray) | Negative | Tiny | Bends toward the top plate, strongly | Unlike charges attract; small mass means a large bend per unit force. |
| Alpha-particle beam | Positive | About 7300 times the electron | Bends toward the bottom plate, much less | Like charges repel; the same size force acts on a far heavier particle. |
| Neutron beam | None | About 1837 times the electron | Goes straight | No charge means no Coulomb force. |
| *Non-example:* a light beam | None (a wave, not a charged particle) | none relevant | Goes straight | It carries no charge, so it is not a charged-particle beam. |

**Case table: what each model predicts for alpha particles hitting foil**

| Model | Prediction | Matches data? |
| --- | --- | --- |
| Plum pudding (positive charge spread out) | All alpha particles bent slightly; none reversed | No: a few reverse |
| Solid-ball atom | Most alpha particles blocked | No: most pass |
| Nuclear atom (tiny dense positive centre) | Most pass; rare close approaches bend a lot; very rare near-head-on bounces back | Yes |

> **Faded Example 1 — closing in on the nucleus**
>
> An alpha particle passes the nucleus at distance $r$ and feels force $F$. Fill in the blanks.
>
> - Step 1: The distance is cut to $r/3$.
> - Step 2: Force scales as $1/r^2$, so the new force is ____ $F$.
> - Step 3: This is why close passes cause ____ bends.

> [!question] Faded Example 1 — complete the blanks  
> What goes in each blank?

> [!check]- Answer & Why  
> Step 2: $\dfrac{1}{(1/3)^2} = 9$, so the new force is $9F$. Step 3: large. Dividing the distance by 3 multiplies the force by $3^2 = 9$; the force is only huge in the rare close passes, so only a few particles deflect a lot.

> **Faded Example 2 — scaling a nucleus**
>
> A model atom has a nucleus 2 cm across (a ball), using the ratio $10^5$ from Worked Example B.
>
> - Step 1: atom width $= 10^5 \times 2\ \text{cm} =$ ____ cm.
> - Step 2: convert to metres with a conversion factor.

> [!question] Faded Example 2 — finish the calculation  
> What is the model atom's width in cm and in metres?

> [!check]- Answer & Why  
> Step 1: $2 \times 10^5\ \text{cm}$. Step 2: $2 \times 10^5\ \text{cm} \times \dfrac{1\ \text{m}}{100\ \text{cm}} = 2 \times 10^3\ \text{m} = 2\ \text{km}$. The ratio of atom size to nucleus size is unchanged (still $10^5$), whatever size model you pick.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> A cathode-ray beam passes between a positive plate on the left and a negative plate on the right. Which way does it bend, and what does this tell you about the beam's charge? What did the beam's behaviour with different cathode metals tell Thomson about electrons?

> [!check]- Answer & Why  
> It bends **left**, toward the positive plate, because unlike charges attract. So the beam is negative. Since the same beam appeared whichever metal the cathode was made of, electrons must be a common ingredient of all matter, so atoms are not indivisible.

> [!question] 2. Discrimination  
> Rutherford saw (a) most alpha particles pass straight through, and (b) about 1 in 8000 bounced back. For each, state what it shows about the atom's structure. Then convert 1 in 8000 to a percent.

> [!check]- Answer & Why  
> (a) Most of an atom's volume exerts little force on a positive particle, since there is no large positive lump spread across it. (b) Some compact, heavy, positive region exists, since only that could reverse a heavy, fast alpha particle. Percent $= \dfrac{1}{8000} \times 100 = 0.0125\%$. Rare outcomes imply a tiny target; they do not mean the target is absent.

> [!question] 3. Novel transfer  
> A hypothetical particle beam is sent between the same two plates and goes straight, but when fired at a thin foil it occasionally bounces straight back. The beam may include a neutron-like neutral particle, a positive particle, or a light wave. Which of these could explain *both* behaviours, and why? (Hint: consider each behaviour separately.)

> [!check]- Answer & Why  
> Going straight between charged plates means the beam is uncharged, which excludes the positive particle. Bouncing back off a foil needs a heavy particle that collides with something dense. A light wave is not a heavy particle in this sense, so the neutron-like neutral particle fits both. For a charged beam, a plate-based test would always show bending.

> [!question] 4. Spiral link (Coulomb's law and scientific notation)  
> Atom width is $1 \times 10^{-10}\ \text{m}$ and nucleus width is $1 \times 10^{-15}\ \text{m}$. (a) How many times wider is the atom? (b) If two positive charges at separation $r$ repel with force $F$, what is the force at separation $r/10$?

> [!check]- Answer & Why  
> (a) $\dfrac{10^{-10}}{10^{-15}} = 10^{5}$, so the atom is $10^5$ (100 000) times wider. (b) Force $\propto 1/r^2$, so at $r/10$ the force is $10^2 F = 100F$. Exponents subtract when dividing, and distances scale the force by the square of the inverse.

> [!question] 5. Mass comparison  
> A neutron has mass $1.675 \times 10^{-27}\ \text{kg}$ and an electron has mass $9.109 \times 10^{-31}\ \text{kg}$. How many times heavier is a neutron than an electron? Show the unit cancellation and give 4 sig figs.

> [!check]- Answer & Why  
> $\dfrac{1.675 \times 10^{-27}\ \text{kg}}{9.109 \times 10^{-31}\ \text{kg}} = 0.18388 \times 10^{4} = 1839$. The kg cancels, leaving a pure number. A neutron is about 1839 times heavier than an electron, slightly heavier than a proton's 1837.

---

### Retention Anchors

**Primitives**

- Charged beams bend toward the plate of opposite sign; negative cathode rays bend toward the positive plate.
- Electron: negative, mass about $9.109 \times 10^{-31}$ kg, about $1/1837$ of a proton; present in all matter.
- Nucleus: tiny (about $10^{-15}$ m), dense, positive, with nearly all the atom's mass.
- Proton: $+1$ charge, mass $1.673 \times 10^{-27}$ kg. Neutron: no charge, mass about the same as a proton's.
- Atom-to-nucleus size ratio is about $10^5$ (volume ratio about $10^{15}$).

**Causal edges**

- Coulomb force $\propto 1/r^2$, so very close approach gives very large force and large deflection.
- Tiny target means rare close approach, so few alpha particles bend a lot; nucleus heavy and dense means rare reversals.
- Most alpha particles pass nearly straight, so most of an atom's volume contains no heavy lump.

**Refuted misconceptions**

- *Solid ball:* refuted by most alpha particles passing straight through; the atom is mostly space around a tiny nucleus.
- *Planetary orbits:* refuted because an accelerating charge would radiate energy and spiral in. These experiments show the nuclear atom, not electron arrangement.

**Boundary:** the nuclear atom model comes from these scattering and deflection data. How electrons are arranged is outside what they can show.

## Atomic Number, Mass Number, and Nuclear Notation

## Atomic Number, Mass Number, and Nuclear Notation

### Advance Organizer

**Goal.** From a symbol such as $^{23}\text{Na}$, find the protons, neutrons and electrons in a neutral atom. Then run it backwards, from particle counts to symbol.

**What you already have**

- **Subatomic particles:** a tiny, dense, positive nucleus holds protons (charge $+1$) and neutrons (charge $0$), each of relative mass about 1, while very light electrons (charge $-1$) occupy the space around it.
- **Formulas:** an element symbol names the kind of atom, and a subscript to its right counts atoms, so $\text{Cl}_2$ means two chlorine atoms.

Here $+1$ means "one proton-sized unit of positive charge", and $-1$ is an equal amount of negative charge.

**When to use this procedure:** whenever you need to know what one particular atom is made of.

> [!question] Entry Prediction  
> A neutral carbon atom has 6 protons, 6 neutrons and 6 electrons. Imagine three separate changes:
>
> - (a) add one neutron
> - (b) add one proton and one electron
> - (c) remove one electron
>
> Which changes turn it into a different element? Write your answer and one reason before opening the key.

> [!check]- Answer & Why  
> **Only (b).** The number of protons decides the element. With 7 protons the atom is nitrogen.
>
> In (a), the neutron has no charge, so the nucleus pulls on electrons as strongly as before. It is still carbon.
>
> In (c), the particle is no longer neutral, but its nucleus still has 6 protons. It is still carbon.

### Conceptual Why + Worked Example

#### Why protons set the element

Start with two cases. A hydrogen nucleus has 1 proton, so its charge is $+1$. A helium nucleus has 2 protons, so its charge is $+2$.

Coulomb's law says force is proportional to $q_1q_2/r^2$. At the same distance $r$, an electron is therefore pulled twice as hard by the helium nucleus as by the hydrogen nucleus. A neutral helium atom also holds two electrons instead of one. These differences change how the atom behaves chemically: hydrogen burns, while helium does not react in ordinary chemistry.

The general rule follows:

- **Atomic number, $Z$**, is the number of protons. It sets the element.
- **Mass number, $A$**, is the number of protons plus neutrons. A **nucleon** is either of these two particles, so $A$ counts nucleons.
- **Neutron number, $N$**, is therefore $N = A - Z$.
- **In a neutral atom, electrons $= Z$**, because the charges must add to zero: $Z(+1) + Z(-1) = 0$.

```mermaid
flowchart TD
    P["Protons: Z"] -->|"each carries +1"| Q["Nuclear charge: +Z"]
    Q -->|"attracts"| E["Neutral atom holds Z electrons"]
    Q -->|"sets strength of pull"| B["Chemical behaviour: element identity"]
    E --> B
    N["Neutrons: N"] -->|"charge 0"| X["No added electric pull"]
    P --> A["Mass number: A = Z + N"]
    N --> A
```

This also explains something you already know. Chemical changes rearrange atoms and move or share electrons, but they leave nuclei untouched. Every $Z$ stays the same, so no element is created or destroyed.

#### The notation

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 170" role="img" aria-label="Positions in nuclear notation for chlorine-35 (svg_diagram)" fill="currentColor" font-family="sans-serif">  
<title>Positions in nuclear notation (svg_diagram)</title>  
<text x="270" y="105" font-size="64">Cl</text>  
<text x="264" y="68" font-size="28" text-anchor="end">35</text>  
<text x="264" y="118" font-size="28" text-anchor="end">17</text>  
<line x1="190" y1="55" x2="225" y2="58" stroke="currentColor" />  
<text x="185" y="55" text-anchor="end" font-size="15">A = protons + neutrons</text>  
<line x1="190" y1="113" x2="225" y2="109" stroke="currentColor" />  
<text x="185" y="118" text-anchor="end" font-size="15">Z = protons</text>  
<line x1="335" y1="78" x2="375" y2="78" stroke="currentColor" />  
<text x="380" y="83" font-size="15">element symbol</text>  
<rect x="330" y="98" width="22" height="24" fill="none" stroke="currentColor" stroke-dasharray="4 3" />  
<line x1="352" y1="116" x2="375" y2="132" stroke="currentColor" />  
<text x="380" y="137" font-size="15">atom count goes here, as in Cl₂</text>  
</svg>

Because the symbol Cl already tells you $Z = 17$, the lower number is often left off: $^{35}\text{Cl}$, also read "chlorine-35".

#### Lookup table

| Symbol | H | He | C | N | O | F | Ne | Na | Mg |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $Z$ | 1 | 2 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |

| Symbol | Al | Si | P | S | Cl | Ar | K | Ca | Fe |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $Z$ | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 26 |

#### Worked Example 1: symbol → particles

**Find the particles in a neutral $^{23}\text{Na}$ atom.**

| Step | Work | Why this step works |
| --- | --- | --- |
| 1. Find $Z$ | Na → $Z = 11$, so **11 protons** | The symbol and $Z$ carry the same identity |
| 2. Read $A$ | $A = 23$ | Top-left counts all nucleons |
| 3. Subtract | $N = 23 - 11 = $ **12 neutrons** | Removing protons from the nucleon count leaves neutrons |
| 4. Balance charge | **11 electrons** | $11(+1) + 11(-1) = 0$ |
| 5. Check | $11 + 12 = 23$ ✓ | Protons plus neutrons must return $A$ |

#### Worked Example 2: particles → symbol

**Write the symbol for a neutral atom with 9 protons, 10 neutrons and 9 electrons.**

| Step | Work | Why this step works |
| --- | --- | --- |
| 1. Use protons only to name it | $Z = 9$ → F | Only $Z$ sets the element |
| 2. Add nucleons | $A = 9 + 10 = 19$ | Electrons are not nucleons |
| 3. Assemble | $^{19}_{9}\text{F}$ | $A$ on top, $Z$ below |
| 4. Check neutrality | $9(+1) + 9(-1) = 0$ ✓ | The counts agree with "neutral" |

### Faded Example

The first steps are supported. You supply the missing values and reasons.

> [!question] Part 1: neutral $^{35}\text{Cl}$
>
> 1. Symbol Cl gives $Z = 17$, so protons $= 17$.
> 2. $A =$ ______
> 3. Neutrons $=$ ______ $-$ ______ $=$ ______
> 4. Electrons $=$ ______ because ______

> [!check]- Answer & Why  
> 2. $A = 35$, the top-left number.  
> 3. Neutrons $= 35 - 17 = 18$, because $A$ includes both protons and neutrons.  
> 4. Electrons $= 17$, because $17(+1) + 17(-1) = 0$. Neutrons add nothing to the charge.

> [!question] Part 2: a neutral atom with 13 protons and 14 neutrons
>
> 1. Element: ______, chosen using ______
> 2. $A =$ ______
> 3. Symbol: ______
> 4. Electrons: ______

> [!check]- Answer & Why
>
> 1. **Al**, chosen using $Z = 13$ (the protons alone).
> 2. $A = 13 + 14 = 27$.
> 3. $^{27}_{13}\text{Al}$.
> 4. **13**, to cancel the nuclear charge of $+13$. Using 14 would mean matching electrons to neutrons, which have no charge to cancel.

### Boundary Conditions & Failure Modes

#### Misconception 1: "Electrons or neutrons define the element"

Cathode-ray experiments pull electrons out of atoms, yet this does not turn those atoms into a different element. Electrons can be transferred while the nucleus stays as it was. The rule "electrons $= Z$" holds **only for neutral atoms**.

Neutrons fail as an identifier too. A neutral atom with 6 protons and 8 neutrons is carbon, while one with 7 protons and 7 neutrons is nitrogen. Carbon with 6 neutrons is still carbon.

The earlier model treated all atoms of one element as identical. What equal $Z$ guarantees is that they are the same element; it does not by itself fix $N$.

#### Misconception 2: "Mass number is the mass in grams"

$A = 23$ means 23 nucleons. It has no unit of grams. One proton or neutron has a mass of about $1.67 \times 10^{-24}\ \text{g}$, so you can **estimate** the mass of a sodium-23 atom:

$$
23\ \text{nucleons} \times \frac{1.67 \times 10^{-24}\ \text{g}}{1\ \text{nucleon}} \approx 3.84 \times 10^{-23}\ \text{g}
$$

That is far less than 23 g. The measured mass is about $3.82 \times 10^{-23}\ \text{g}$. The estimate is close but not exact: protons and neutrons differ slightly in mass, electrons add a little, and a bound nucleus weighs slightly less than its separate parts.

#### Where the procedure breaks

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| The atom is not stated or known to be neutral | Electrons may not equal $Z$ | Do not assume the electron count |
| Only "Cl" is given | $Z$ is known, but $A$ and $N$ are not | Ask for the mass number |
| A periodic table shows a decimal beside the symbol | That decimal is not the mass number of an atom | Do not round it to get $A$; the next unit explains it |
| You invent any pairing of protons and neutrons | Not every combination holds together as a nucleus | Treat "add a neutron" as a thought experiment about identity |

### Exit Check (Unassisted Problem & Transfer)

Close the worked examples. You may use the lookup table. To pass, get every count and symbol right and give a cause for each explanation.

> [!question] Problem 1: unassisted production
>
> 1. Give the protons, neutrons and electrons in a neutral $^{56}\text{Fe}$ atom.
> 2. A neutral atom has 15 electrons and 16 neutrons. Write its full nuclear symbol.

> [!check]- Answer & Why
>
> 1. **26 protons, 30 neutrons, 26 electrons.** Fe gives $Z = 26$. Then $N = 56 - 26 = 30$. Neutrality requires 26 electrons.
> 2. $^{31}_{15}\text{P}$. Neutrality means 15 electrons require 15 protons, so $Z = 15$, which is phosphorus. Then $A = 15 + 16 = 31$. The electrons help you find $Z$ only because the atom is neutral, and they are not counted in $A$.

> [!question] Problem 2: transfer  
> A student sees neutral atoms $^{40}_{18}\text{Ar}$ and $^{40}_{20}\text{Ca}$ and says: "Both have mass number 40, so they are the same element, and each atom weighs 40 g."
>
> 1. Find the particle counts for both.
> 2. Correct both claims, using charge to explain the first.
> 3. Estimate the mass of one of these atoms in grams.

> [!check]- Answer & Why
>
> 1. **Ar:** 18 protons, 22 neutrons, 18 electrons. **Ca:** 20 protons, 20 neutrons, 20 electrons.
> 2. They are different elements because their nuclear charges differ ($+18$ and $+20$). This changes the pull on electrons and the number held in the neutral atom. Equal $A$ only means equal totals of nucleons. It is also not a mass in grams.
> 3. $40 \times 1.67 \times 10^{-24}\ \text{g} = 6.68 \times 10^{-23}\ \text{g}$, or about $6.7 \times 10^{-23}\ \text{g}$. This is an estimate for one atom.

### Retention Anchors

**Decision triggers**

- "Which element?" → look at $Z$ only.
- "How many neutrons?" → $A - Z$.
- "How many electrons?" → first check that the atom is neutral; if it is, use $Z$.
- "Write the symbol" → $Z$ picks the letters, and $Z + N$ goes top-left.

**Invariants**

- $A = Z + N$
- Neutral atom: electrons $= Z$
- Chemical change leaves every $Z$ unchanged.

**Error traps**

- Adding electrons into $A$.
- Treating $A$ as grams.
- Confusing lower-left ($Z$, protons) with lower-right (number of atoms).
- Matching electrons to neutrons.

**One-sentence recall:** protons set the nuclear charge, and so the element; neutrons add to the nucleon count without adding charge.

## Isotopes, Ions, and Average Atomic Mass

## Isotopes, Ions, and Average Atomic Mass

### Advance Organizer

**Where you are:** Chapter 1 asks what atoms are made of and why mass is conserved. You already know the nuclear atom: a tiny, dense, positive nucleus holds protons and neutrons, and electrons surround it.

**Quick refreshers (one sentence each):**

- **Nuclear notation:** in $^{A}_{Z}\mathrm{X}$, $Z$ is the number of protons (it sets the element) and $A$ = protons + neutrons.
- **Percent and unknowns:** a percent is part ÷ whole × 100, and one unknown in one equation can be isolated by algebra.
- **Significant figures:** measured numbers carry uncertainty, so carry extra digits and round once at the end.

**The problem this unit solves:** Two puzzles remain from the last unit.

1. A periodic table lists chlorine's mass as 35.45. But every atom has a whole number of protons and neutrons, so how can a mass be 35.45?
2. Atoms in chemistry gain or lose electrons. What exactly changes, what never changes, and how do you count particles afterward?

> [!question] Entry Prediction  
> Two chlorine atoms are identical except that one has 18 neutrons and the other has 20 neutrons.  
> (a) Do you expect them to react differently with sodium metal?  
> (b) The table gives chlorine's mass as 35.45. Do you expect to find a single chlorine atom with that mass?  
> Commit to an answer and a reason for each before opening the key.
>
> > [!check]- Answer & Why  
> > (a) **No, essentially identical.** Chemistry is controlled by electrons, and electrons are pulled by the nucleus's *charge*. Neutrons have zero charge, so extra neutrons barely affect how the electrons behave.  
> > (b) **No.** An atom has a whole number of protons and neutrons, so 35.45 is not the mass of any single atom. It is an *average* over a mixture of atoms. The rest of the unit builds both ideas.

### Concrete-to-Abstract Model

#### Concrete case: two kinds of chlorine

Natural chlorine is a mixture of two kinds of atoms:

| Species | $Z$ (protons) | $A$ | Neutrons $= A - Z$ | Electrons | Net charge |
| --- | --- | --- | --- | --- | --- |
| $^{35}_{17}\mathrm{Cl}$ | 17 | 35 | 18 | 17 | 0 |
| $^{37}_{17}\mathrm{Cl}$ | 17 | 37 | 20 | 17 | 0 |

Atoms with the **same $Z$ but different neutron counts** are called **isotopes** of that element. Both rows are chlorine because $Z = 17$ in both. Reading the names: "chlorine-35" and "chlorine-37" mean $A = 35$ and $A = 37$.

**Why isotopes behave the same chemically.** By Coulomb's law, the force on an electron from the nucleus is proportional to (nuclear charge × electron charge) ÷ distance². Only protons contribute to the nuclear charge. A neutron has charge 0, so adding neutrons adds nothing to that product. Both chlorines pull on their 17 electrons with the same $+17$ attraction, and the electrons settle into the same arrangement. The same arrangement means the same chemistry. The neutrons only add mass (an electron is roughly 1/1800 the mass of a proton or neutron).

This also revises Dalton's model, which said all atoms of an element have identical mass. That claim is false, but the law of definite proportions still holds. Nearly every natural sample of chlorine contains the same mix of the two isotopes, so the mass ratio in a compound stays fixed.

#### Ions: changing electrons, never protons

An **ion** is an atom (or group of atoms) with unequal protons and electrons, so it carries a net charge. Net charge is signed addition (established earlier), so:

$$
\text{ion charge} = (\text{number of protons}) - (\text{number of electrons})
$$

In ordinary chemical change (heating, dissolving, burning), electrons move between atoms but the nucleus is untouched. $Z$ never changes, so the element's identity never changes. Gaining electrons makes the charge more negative. Losing electrons makes it more positive.

```mermaid
flowchart TD
  A["Atom of element X"] --> N["Nucleus: Z protons plus N neutrons"]
  A --> E["Electron cloud: e electrons"]
  N --> Z["Z: sets the element and the nuclear charge +Z"]
  N --> M["N: changes only the mass number A = Z + N"]
  E --> C["Ion charge = Z minus e"]
  Z --> CH["Chemistry: electrons feel the pull of +Z"]
  C --> CH
  M -.-> W["Almost no chemical effect"]
```

#### Procedure: particle counts from a symbol

1. **Read $Z$** from the symbol or the periodic table (protons).
2. **Neutrons** $= A - Z$.
3. **Electrons** $= Z - \text{charge}$ (rearranged from charge $= Z - e$; subtracting a negative charge adds electrons).

### Worked -> Faded Practice + Misconception Repair

#### Worked example 1: $^{37}\mathrm{Cl}^{-}$ and $^{27}\mathrm{Al}^{3+}$

**$^{37}_{17}\mathrm{Cl}^{-}$**

1. $Z = 17$, so 17 protons. The nucleus never changes in chemistry, so this number is fixed.
2. Neutrons $= 37 - 17 = 20$.
3. Electrons $= 17 - (-1) = 18$. The ion is negative, so it has *one more* electron than protons.
4. Check: $17 - 18 = -1$. ✓

**$^{27}_{13}\mathrm{Al}^{3+}$**

1. Aluminium has $Z = 13$, so 13 protons.
2. Neutrons $= 27 - 13 = 14$.
3. Electrons $= 13 - 3 = 10$. The ion is $3+$, so it has *three fewer* electrons than protons.
4. Check: $13 - 10 = +3$. ✓

#### Faded example 1: your turn

> [!question]  
> Complete the counts for (i) $^{32}_{16}\mathrm{S}^{2-}$ and (ii) $^{56}_{26}\mathrm{Fe}^{3+}$: protons, neutrons, electrons. Check each with charge $= Z - e$.
>
> > [!check]- Answer & Why  
> > (i) Protons 16; neutrons $32 - 16 = 16$; electrons $16 - (-2) = 18$. Check: $16 - 18 = -2$ ✓.  
> > (ii) Protons 26; neutrons $56 - 26 = 30$; electrons $26 - 3 = 23$. Check: $26 - 23 = +3$ ✓.  
> > Why: the charge sign tells you the direction of the electron change, and $Z$ and $A$ are untouched by it. Only the electron count moves.

#### Concrete first: weighted average

Take a bag of 4 marbles: three weigh 10 g and one weighs 12 g. A plain average of the two *types* gives $(10 + 12)/2 = 11$ g, which is wrong because the types are not equally common. Counting each marble:

$$
\frac{3}{4}(10) + \frac{1}{4}(12) = 7.5 + 3.0 = 10.5\ \text{g}
$$

The answer sits closer to the more common marble, and no marble weighs 10.5 g. Natural elements work the same way: each isotope is a "marble type", and its **abundance** is the percent of atoms of that type (percent as part ÷ whole × 100, from ch00). Isotope masses are measured in **atomic mass units (u)**, a unit sized so that a proton or neutron is about 1 u.

**Abundance-weighted average atomic mass:**

$$
\bar m = f_1 m_1 + f_2 m_2 + \cdots, \qquad f = \frac{\text{percent}}{100}
$$

The fractions $f$ must add to 1, which is a built-in check.

An isotope's measured mass (such as 34.969 u) is close to its mass number $A$ but not exactly equal to it. $A$ is a count and measured masses are not, and the small difference comes from the energy that holds the nucleus together, which is beyond this unit.

#### Worked example 2: average mass of chlorine

Data: $^{35}\mathrm{Cl}$: 34.969 u, 75.76%. $^{37}\mathrm{Cl}$: 36.966 u, 24.24%.

1. **Fractions:** $0.7576$ and $0.2424$. Check: sum $= 1.0000$ ✓.
2. **Weighted terms:** $34.969 \times 0.7576 = 26.4925\ldots$ and $36.966 \times 0.2424 = 8.9606\ldots$. Keep the extra digits.
3. **Add:** $26.4925 + 8.9606 = 35.4531$.
4. **Round once:** the abundances have 4 significant figures, so the answer has 4: $\bar m = 35.45$ u. ✓ This matches the table.
5. **Sense check:** 35.45 lies between 34.969 and 36.966 and is closer to the more abundant isotope.

(svg_diagram) Weighted average of chlorine: the bars are isotopes (height = abundance) and the dashed line is the average, pulled toward the taller bar.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 380 250" role="img" aria-label="Chlorine isotope bars at 34.969 and 36.966 u with the average at 35.45 u" style="max-width:100%;height:auto;font-family:sans-serif;font-size:11px">  
 <line x1="50" y1="200" x2="330" y2="200" stroke="currentColor" stroke-width="1.5" />  
 <line x1="50" y1="200" x2="50" y2="30" stroke="currentColor" stroke-width="1.5" />  
 <line x1="50" y1="200" x2="50" y2="204" stroke="currentColor" /><text x="50" y="216" text-anchor="middle" fill="currentColor">34</text>  
 <line x1="120" y1="200" x2="120" y2="204" stroke="currentColor" /><text x="120" y="216" text-anchor="middle" fill="currentColor">35</text>  
 <line x1="190" y1="200" x2="190" y2="204" stroke="currentColor" /><text x="190" y="216" text-anchor="middle" fill="currentColor">36</text>  
 <line x1="260" y1="200" x2="260" y2="204" stroke="currentColor" /><text x="260" y="216" text-anchor="middle" fill="currentColor">37</text>  
 <line x1="330" y1="200" x2="330" y2="204" stroke="currentColor" /><text x="330" y="216" text-anchor="middle" fill="currentColor">38</text>  
 <text x="190" y="236" text-anchor="middle" fill="currentColor">isotope mass (u)</text>  
 <text x="14" y="115" text-anchor="middle" fill="currentColor" transform="rotate(-90 14 115)">abundance (%)</text>  
 <rect x="110" y="79" width="16" height="121" fill="currentColor" fill-opacity="0.55" />  
 <text x="118" y="72" text-anchor="middle" fill="currentColor">³⁵Cl 75.76%</text>  
 <rect x="250" y="161" width="16" height="39" fill="currentColor" fill-opacity="0.55" />  
 <text x="258" y="154" text-anchor="middle" fill="currentColor">³⁷Cl 24.24%</text>  
 <line x1="151.5" y1="200" x2="151.5" y2="100" stroke="currentColor" stroke-width="1.5" stroke-dasharray="5 4" />  
 <text x="156" y="108" fill="currentColor">average 35.45 u</text>  
 <text x="156" y="121" fill="currentColor">(no atom has this mass)</text>  
</svg>

#### Faded example 2: boron

> [!question]  
> Boron: $^{10}\mathrm{B}$ is 10.013 u at 19.9%, and $^{11}\mathrm{B}$ is 11.009 u at 80.1%.  
> (1) Write the fractions and check they sum to 1.  
> (2) Compute each weighted term, keeping extra digits.  
> (3) Add, then round once, with the significant-figure rule stated.
>
> > [!check]- Answer & Why  
> > (1) $0.199$ and $0.801$; sum $= 1.000$ ✓.  
> > (2) $10.013 \times 0.199 = 1.9926$ and $11.009 \times 0.801 = 8.8182$.  
> > (3) Sum $= 10.8108$. The abundances have 3 significant figures, so they limit the result: $\bar m = 10.8$ u.  
> > Why: the masses are known to 5 figures but the abundances only to 3, so the average cannot be more precise than its least precise input. Rounding once at the end avoids piling up rounding errors.

#### Misconception repair

**Misconception 1: "Isotopes are different elements with different chemistry."**  
*Refutation:* An element is defined by $Z$. Chlorine-35 and chlorine-37 both have $Z = 17$, the same nuclear charge, and therefore the same electron arrangement and the same reactions. They differ in mass only.  
*Boundary:* The mass difference is tiny relative to the whole atom for heavy elements, but for hydrogen, deuterium ($^{2}\mathrm{H}$) has twice the mass of $^{1}\mathrm{H}$. That is enough to give small, measurable differences in rates and boiling point. "Almost identical" is the accurate statement, not "exactly identical."

**Misconception 2: "The table's atomic mass is the mass of one typical atom."**  
*Refutation:* It is a weighted average over the natural isotope mix, so it is rarely a whole number and often matches no real atom (chlorine's 35.45 u). Whole-number mass numbers belong to individual isotopes. Averages belong to elements.

**Scope boundary:** Chemical change never alters $Z$. Processes that do change $Z$ (nuclear processes) are outside this unit, and we do not use them here.

### Exit Check (Production & Transfer)

> [!question]  
> **Q1 (causal explanation).** In your own words, explain why $^{35}\mathrm{Cl}$ and $^{37}\mathrm{Cl}$ react the same way with sodium, using Coulomb's law and the role of neutrons. Then say why this does not conflict with Dalton's idea that compounds have fixed mass ratios.
>
> > [!check]- Answer & Why  
> > Both isotopes have 17 protons, so each electron feels the same attraction ($\propto$ nuclear charge × electron charge ÷ distance²). Neutrons carry zero charge and add nothing to the force, so both atoms have the same electron arrangement and the same chemistry. Fixed mass ratios survive because natural chlorine contains the same isotope mix almost everywhere, so a given compound's mass ratio is consistent. Dalton's "identical masses" was wrong, but the observation the law describes is still true.

> [!question]  
> **Q2 (novel counts).** A species has 20 protons, 20 neutrons, and 18 electrons. Give its charge, its symbol in the form $^{A}_{Z}\mathrm{X}^{\text{charge}}$ (use the periodic table), and state which of the three particle counts could change in a chemical reaction.
>
> > [!check]- Answer & Why  
> > Charge $= 20 - 18 = +2$. $Z = 20$ is calcium and $A = 20 + 20 = 40$, so the species is $^{40}_{20}\mathrm{Ca}^{2+}$. Only the electron count can change in chemistry. Protons and neutrons sit in the nucleus, which chemical change does not alter. Cancelling the charge by adding two electrons would give a neutral calcium atom of the same element.

> [!question]  
> **Q3 (transfer: find an abundance).** Copper has two isotopes: $^{63}\mathrm{Cu}$ (62.930 u) and $^{65}\mathrm{Cu}$ (64.928 u). The table's average atomic mass is 63.546 u. Let $x$ be the fraction of $^{63}\mathrm{Cu}$ and find its percent abundance. Predict first, from where 63.546 sits between the two masses, whether $^{63}\mathrm{Cu}$ should be more or less than half.
>
> > [!check]- Answer & Why  
> > **Prediction:** 63.546 is closer to 62.930 than to 64.928, so the lighter isotope is more abundant (over 50%).  
> > **Solve:** the fractions sum to 1, so $^{65}\mathrm{Cu}$ is $1 - x$.  
> > $62.930x + 64.928(1 - x) = 63.546$  
> > $64.928 - 1.998x = 63.546$ (combine the $x$ terms: $62.930 - 64.928 = -1.998$)  
> > $1.998x = 1.382$, so $x = 0.6917$.  
> > **Result:** $^{63}\mathrm{Cu}$ is about **69.17%** abundant (and $^{65}\mathrm{Cu}$ about 30.83%). This matches the prediction. Why this works: the weighted-average equation is one equation with one unknown once you use "fractions sum to 1" to eliminate the second abundance, the same isolating-one-unknown skill from ch00.

### Retention Anchors

**Core primitives**

- **Isotopes:** same $Z$, different neutron count, so different $A$ and different mass.
- **Neutrons** $= A - Z$. **Ion charge** $= Z - e$, so $e = Z - \text{charge}$.
- **Average atomic mass** $= \sum (\text{fraction} \times \text{isotope mass})$, with fractions summing to 1 and the answer rounded once to the least precise input.

**Causal edges**

- Chemistry is set by electrons, and electron arrangement is set by nuclear charge $+Z$ (Coulomb's law), so same $Z$ means same chemistry.
- Neutrons contribute mass but zero charge, so they change mass without changing chemistry.
- Chemical change moves electrons only, so ion formation changes charge but never changes the element.
- An element's table mass is an average over a mixture, so it is pulled toward the more abundant isotope and need not match any real atom.

**Boundary conditions**

- "Same chemistry" means *almost* the same. Light atoms such as hydrogen show small but measurable isotope effects.
- Nuclear processes, which change $Z$, are out of scope.
- Natural abundances differ slightly between sources, so tabulated averages are standard typical values.
- Next, you will use these averages to count atoms by weighing a sample.

## Chapter 1 Synthesis: Conservation of Mass and the Nuclear Atom

This chapter has one storyline. Mass is tracked with a ledger, and the ledger shows fixed ratios. Dalton's atoms explain those ratios, and the nuclear atom then refines what an atom is. Use the map to see how the pieces connect, the table to separate ideas that are easy to confuse, and the problems to practice them mixed together.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
  A["Closed-system mass ledger<br/>m_after = m_before + m_in - m_out"]
  B["Definite proportions<br/>fixed mass ratio = fingerprint"]
  C["Multiple proportions<br/>small whole-number ratios"]
  D["Dalton model<br/>atoms keep their mass and only regroup"]
  E["Formula as atom count<br/>subscripts and coefficients"]
  F["Evidence: cathode rays<br/>and alpha scattering"]
  G["Nuclear atom<br/>tiny dense positive nucleus plus electrons"]
  H["Z, N, A<br/>Z sets the element, A = Z + N"]
  I["Isotopes<br/>same Z, different N"]
  J["Ions<br/>same Z, different electron count"]
  K["Average atomic mass<br/>weighted over isotopes"]
  L["Next chapter<br/>count atoms by weighing"]

  A -->|"tracked masses reveal fixed ratios"| B
  B -->|"same two elements, more than one compound"| C
  A & B & C -->|"need an explanation"| D
  D -->|"recipe becomes a counted list"| E
  D -.->|"simplification tested by"| F
  F -->|"most alpha particles pass straight"| G
  G -->|"protons and neutrons in the nucleus"| H
  H -->|"neutron count varies"| I
  H -->|"electrons gained or lost"| J
  I -->|"mixture of isotopes"| K
  E -->|"atom counts need masses"| L
  K -->|"table mass links grams to atoms"| L
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when… | Use B when… | Common failure mode |
| --- | --- | --- | --- |
| **Compound** vs **mixture** | **Compound:** the mass ratio is the same in every sample and the properties are new. | **Mixture:** the ratio can be set freely and the parts keep their own properties. | Deciding by "they're together" instead of checking whether the ratio is fixed. |
| **Chemical change** vs **physical change** | **Chemical:** a new substance forms. | **Physical:** the same substance, new form or place. | Assuming the type of change predicts the balance reading. It doesn't. Boiling in an open pan loses mass with no new substance. |
| **Closed** vs **open** system | **Closed:** no matter crosses the boundary, so total mass stays the same. | **Open:** matter can cross, so the reading can rise or fall. | Saying "burning destroys matter" or "gases weigh nothing" when a gas simply left or joined. |
| **Subscript** vs **coefficient** | **Subscript:** atoms per copy, which fixes the substance (`H₂O` vs `H₂O₂`). | **Coefficient:** the number of copies, which multiplies everything and keeps the identity. | Changing a subscript to "make the count work," which creates a different substance. |
| **Definite** vs **multiple** proportions | **Definite:** one compound, many samples, same ratio every time. | **Multiple:** two or more compounds of the same two elements, compared at a fixed mass of one element. | Comparing two compounds without fixing the mass of one element first. |
| **$Z$** vs **$N$** vs **$A$** | **$Z$:** protons, which set the element. | **$N$** $= A - Z$ is the neutron count. **$A = Z + N$** is the nucleon count, a whole number of particles and not grams. | Adding electrons into $A$, reading $A$ as grams, or reading lower-left $Z$ as "number of atoms." |
| **Isotope** vs **ion** | **Isotope:** the neutron count differs, so the mass differs and the chemistry is nearly the same. | **Ion:** the electron count differs, so the charge differs and the element is unchanged. | Thinking an ion is a different element, or that isotopes behave differently because their masses differ. |
| **Isotope mass** vs **average atomic mass** | **Isotope mass:** the mass of one real kind of atom. | **Average:** a weighted mean over a natural mixture, pulled toward the more abundant isotope. | Expecting some real atom to have the table mass. |
| **Solid ball** or **planetary orbits** vs **nuclear atom** | **Nuclear atom:** what the scattering data show: mostly empty space around a tiny, dense, positive nucleus. | **Electron arrangement** is a separate question these data can't answer. | Treating "electrons orbit like planets" as something Rutherford's experiment proved. |

### Interleaved Practice Set

> [!question] **Problem 1 — The fizzing cup**  
> A student drops an antacid tablet into water in an **open** cup. Before fizzing, the whole setup reads 250.00 g. After the fizzing stops, it reads 248.75 g.
>
> (a) Use the ledger to find $m_{\text{out}}$.  
> (b) What would the balance read if the same reaction ran in a **sealed rigid** bottle?  
> (c) The gas given off is carbon dioxide. The student writes `2 CO₂(g)`. How many C and O atoms is that? Then the student wants to "fix" an atom count by rewriting it as `CO`. What goes wrong?  
> (d) A friend says, "The gas weighed nothing, so the mass just disappeared." Respond.

> [!check]- Answer & Why  
> (a) $m_{\text{after}} = m_{\text{before}} + m_{\text{in}} - m_{\text{out}}$, so $248.75 = 250.00 + 0 - m_{\text{out}}$ and $m_{\text{out}} = 1.25$ g. That is the mass of gas that crossed the boundary.
>
> (b) It would stay at **250.00 g**. The system is closed, so nothing crosses and total mass is unchanged.
>
> (c) `2 CO₂` is $2 \times 1 = 2$ C atoms and $2 \times 2 = 4$ O atoms. The `(g)` label is not counted. Changing `CO₂` to `CO` changes a **subscript**, which names a different substance, because the ratio of oxygen to carbon is different. Only a coefficient changes the number of copies without changing what the substance is.
>
> (d) Gases are matter of low density. Air is about 1.2 g per liter, so gas has mass. The reading dropped by 1.25 g because that much gas left the open cup. Nothing vanished.

> [!question] **Problem 2 — Reading a label, then an atom**  
> A bottle label shows `2 Al₂(SO₄)₃(aq)`.
>
> (a) Tally the Al, S, and O atoms, and check your total by a second route.  
> (b) One aluminum atom is written $^{27}_{13}\text{Al}$. Give its protons, neutrons, and electrons as a neutral atom, then the electrons in an $\text{Al}^{3+}$ ion.  
> (c) A student says, "$^{27}_{13}\text{Al}$ means the atom has a mass of 27 grams, and 13 is how many Al atoms there are." Fix both errors.

> [!check]- Answer & Why  
> (a) Chain of multipliers: Al $= 2 \times 2 = 4$. S $= 2 \times 3 \times 1 = 6$. O $= 2 \times 3 \times 4 = 24$. Second route: one copy has $2 + 3 + 12 = 17$ atoms, and $2 \times 17 = 34$, which matches $4 + 6 + 24 = 34$. The `(aq)` label describes the condition and is not counted.
>
> (b) $Z = 13$ gives 13 protons. $N = A - Z = 27 - 13 = 14$ neutrons. A neutral atom has electrons $= Z = 13$. For $\text{Al}^{3+}$, $e = Z - \text{charge} = 13 - 3 = 10$ electrons.
>
> (c) $A = 27$ counts nucleons (protons plus neutrons). It is a whole-number count, not grams. The lower-left 13 is $Z$, the number of protons, which also sets the element. It is not a count of atoms.

> [!question] **Problem 3 — Chlorine's two isotopes**  
> Chlorine has two natural isotopes: Cl-35 (mass 34.97, 75.76% of atoms) and Cl-37 (mass 36.97, 24.24% of atoms).
>
> (a) Before calculating, will the average be closer to 35 or to 37? Why?  
> (b) Calculate the average atomic mass.  
> (c) Give the neutrons in each isotope ($Z = 17$) and the electrons in a $\text{Cl}^-$ ion.  
> (d) A student says, "The table says 35.45, so there must be a chlorine atom with that mass." Respond.

> [!check]- Answer & Why  
> (a) Closer to **35**, because the average is a weighted mean and Cl-35 makes up about three quarters of the atoms.
>
> (b) $0.7576 \times 34.97 = 26.49$ and $0.2424 \times 36.97 = 8.96$, which sum to $35.45$. The fractions add to 1, and the answer is rounded once at the end.
>
> (c) Cl-35 has $35 - 17 = 18$ neutrons. Cl-37 has $37 - 17 = 20$ neutrons. $\text{Cl}^-$ has $e = Z - \text{charge} = 17 - (-1) = 18$ electrons. Both isotopes have 17 protons, so both are chlorine.
>
> (d) No real atom has that mass. Every chlorine atom is either Cl-35 or Cl-37. The table value is an average over a mixture of isotopes.

> [!question] **Problem 4 — Three classmates, three claims**  
> Evaluate each claim as right or wrong, and say why.
>
> (i) "Rutherford's result showed atoms are solid balls, so most alpha particles should have bounced back."  
> (ii) "Atoms have parts inside them, so the law of conservation of mass in chemical reactions must be false."  
> (iii) "Cl-35 and Cl-37 must behave very differently in reactions because their masses differ."

> [!check]- Answer & Why  
> (i) **Wrong.** Most alpha particles passed nearly straight through. A few bent a lot, and very few reversed. That shows an atom is mostly empty space with a tiny, dense, positive nucleus. A solid ball would have deflected far more of them.
>
> (ii) **Wrong.** In a chemical change the pieces (protons, neutrons, electrons) are only regrouped with new partners, and none are lost. Dalton's "indivisible atom" was a simplification that later evidence refined. The regrouping logic behind mass conservation survives. Nuclear reactions are outside this course.
>
> (iii) **Wrong.** Chemistry is set by electrons, and their arrangement is set by the nuclear charge $+Z$. Same $Z$ means the same chemistry. Extra neutrons add mass but no charge. (Light atoms like hydrogen show small but measurable isotope effects, so "same" really means "almost the same.")

### Novel Transfer Challenge

> [!question] **The hand warmer**  
> A hand-warmer packet holds iron powder and is wrapped so that air can pass through it. It reads **50.00 g** when you open its outer pouch. Six hours later, as it warms up, it reads **52.40 g**. Assume the entire gain is oxygen from the air joining the iron to make an iron oxide. A lab has measured this oxide's mass ratio as **2.33 g Fe per 1.00 g O**.
>
> (a) Where did the extra 2.40 g come from? Was matter created?  
> (b) If the packet were instead sealed inside a rigid airtight container with plenty of air, what would the container's total reading do?  
> (c) Use the mass ratio to predict how much iron reacted, and how much oxide formed.  
> (d) A second iron oxide, made in the lab, has **3.49 g Fe per 1.00 g O**. Compare the two oxides at a fixed 1.00 g of oxygen. What pattern appears, and what is it called?  
> (e) Use Dalton's model to explain why that pattern appears.  
> (f) The iron is $^{56}_{26}\text{Fe}$, and the rust contains $\text{Fe}^{3+}$. Give the protons, neutrons, and electrons in that ion. Why is iron's table mass 55.85 and not exactly 56?

> [!check]- Answer & Why  
> (a) The packet is an **open** system, so matter can cross. $m_{\text{in}} = 52.40 - 50.00 = 2.40$ g of oxygen entered from the air. Nothing was created.
>
> (b) It stays at **50.00 g**. In a closed system, oxygen moves from the air inside the container into the powder, but total mass is the same. A flexible container could shift the reading slightly through buoyancy, but the mass would not change.
>
> (c) The ratio acts as a conversion factor: iron $= 2.40\ \text{g O} \times 2.33\ \text{g Fe/g O} = 5.59$ g. The oxide formed is $5.59 + 2.40 = 7.99$ g (ledger: in = out). This works because of **definite proportions**: the oxide has the same ratio in any sample size.
>
> (d) At 1.00 g of oxygen, the iron amounts are 2.33 g and 3.49 g. Their ratio is $2.33 : 3.49 \approx 2 : 3$, a small whole-number ratio. This is the **law of multiple proportions**. It holds only because oxygen was fixed at the same mass in both. (Some iron oxides vary slightly in real life. These idealized samples follow the law to measurement precision.)
>
> (e) Atoms come in whole pieces and each element has one atom mass. So when the same two elements combine in different recipes, the mass of iron per fixed mass of oxygen changes in whole-number steps. The 2 : 3 step fits one oxide having 2 Fe per 3 O and the other having 1 Fe per 1 O. The mass data show only the 2 : 3 step, so naming the exact formulas has to wait for the explanation of counting atoms by mass later.
>
> (f) $Z = 26$ gives 26 protons. $N = 56 - 26 = 30$ neutrons. $\text{Fe}^{3+}$ has $e = 26 - 3 = 23$ electrons. The rusting changed the electron count but not $Z$, so it is still iron. The table mass 55.85 is a weighted average over iron's natural isotopes, pulled close to 56 because Fe-56 is the most abundant. No single atom has exactly that mass.


# The Mole and Chemical Formulas

## Counting by Weighing: The Mole and Avogadro's Constant

## Counting by Weighing: The Mole and Avogadro's Constant

### Advance Organizer

**Where this fits.** Chapter 1 gave you atoms with masses measured in **u** (unified atomic mass units). Chemical reactions happen between atoms, but atoms are far too small to see, count, or weigh one at a time. A lab balance reads in grams. This unit builds the bridge: a counting unit big enough to hold in your hand, called the **mole**.

**Quick refreshers (one line each):**

- **Isotopes and average mass (ch01.it07):** the atomic mass on the periodic table, such as 12.01 u for carbon, is an abundance-weighted average over that element's isotopes, so it is not the mass of any single atom.
- **Scientific notation (ch00.it01):** $a \times 10^{n}$ multiplies by adding exponents, so $10^{23} \times 10^{-24} = 10^{-1}$.
- **Unit-factor method (ch00.it02):** units multiply and cancel like algebraic quantities, so a fraction equal to 1 changes units without changing the amount.

**The problem this solves:** how do we say "this many atoms" using a mass we can actually measure?

---

> [!question] Entry Prediction  
> Imagine two sealed bags. Bag 1 holds exactly 602,200,000,000,000,000,000,000 carbon atoms. Bag 2 holds exactly the same *number* of copper atoms. Copper atoms have an average mass of 63.55 u and carbon atoms 12.01 u. Before reading on, predict: which bag is heavier, and roughly how many times heavier? Would either bag be hard to lift?
>
> > [!check]- Answer & Why  
> > Bag 2 (copper) is heavier, by about $63.55 / 12.01 \approx 5.3$ times. The count is the same, so the mass ratio is just the ratio of mass per atom. Neither bag is hard to lift: Bag 1 turns out to be about 12 g, roughly a teaspoon of charcoal. That number of atoms is enormous, but each atom is unimaginably light.

---

### Intuition to Formalism (Concreteness Fading)

#### Stage 1 — Concrete: counting by weighing

A hardware store sells tiny screws. Counting 5,000 screws by hand is slow, so the clerk weighs them. One screw weighs 0.250 g, and the pile weighs 1,250 g:

$$
\text{number of screws} = \frac{1250\ \text{g}}{0.250\ \text{g per screw}} = 5000
$$

Weighing counts the screws because every screw has the same known mass. Chemists do the same thing with atoms. The twist is that one atom weighs about $10^{-23}$ g, so the "pile" must contain a gigantic number of atoms to reach a gram-sized mass.

**The dozen analogy.** "Dozen" means 12 of anything. A dozen eggs and a dozen bricks have the same *count* but very different masses. A dozen is a *number*, not a mass or a size. The **mole** is a "dozen" for atoms, just much bigger:

$$
1\ \text{mole (mol)} = 6.022 \times 10^{23}\ \text{entities}
$$

The number $6.022 \times 10^{23}$ is called **Avogadro's constant**, written $N_A$. Like "dozen," it counts any kind of thing, so you must say which thing.

#### Stage 2 — Representational: how big is $N_A$, and why that number?

*Scale:* counting one item per second, $6.022 \times 10^{23}$ items would take about $1.9 \times 10^{16}$ years. That is roughly a million times the age of the universe.

*Why this particular number?* It is chosen so that two scales line up:

```mermaid
flowchart LR
    A["ONE atom of carbon
mass = 12.01 u"] -->|"take N_A atoms
(count x 6.022e23)"| B["ONE mole of carbon atoms"]
    A -->|"1 u = 1.6605e-24 g
(unit size shrinks by the same factor)"| C["one atom = 1.994e-23 g"]
    C -->|"x 6.022e23 atoms"| D["mole of carbon atoms
= 12.01 g"]
    B --- D
```

Multiplying the count by $N_A$ and using the gram-sized unit instead of the u-sized one cancel each other almost exactly, because $N_A \times (1.6605 \times 10^{-24}\ \text{g}) \approx 1.000\ \text{g}$.

#### Stage 3 — Worked example: why carbon's 12.01 u becomes 12.01 g per mole

**Goal:** find the mass of 1 mol of carbon atoms, starting from one atom's mass in u. We use $1\ \text{u} = 1.6605 \times 10^{-24}\ \text{g}$.

**Step 1: convert one atom's mass from u to g.**

$$
12.01\ \text{u} \times \frac{1.6605 \times 10^{-24}\ \text{g}}{1\ \text{u}} = 1.9943 \times 10^{-23}\ \text{g per atom}
$$

*Why:* the unit factor equals 1, so the "u" cancels and grams remain. We keep extra digits and round once at the end.

**Step 2: multiply by the number of atoms in a mole.**

$$
1.9943 \times 10^{-23}\ \frac{\text{g}}{\text{atom}} \times 6.022 \times 10^{23}\ \text{atoms} = 12.0097\ \text{g}
$$

*Why:* total mass is mass per atom times the number of atoms. The powers of ten combine as $10^{-23} \times 10^{23} = 10^{0}$, so only the decimal parts matter.

**Step 3: round once.** $12.0097 \to 12.01\ \text{g}$.

So 1 mol of carbon atoms has a mass of 12.01 g. The **molar mass** (mass of one mole, in g/mol) is 12.01 g/mol, the same digits as the atomic mass in u. The equality is not a coincidence: the factors $10^{23}$ and $10^{-24}$ in the two constants cancel almost exactly by design.

#### Stage 4 — Faded example: copper

Copper's average atomic mass is 63.55 u. Step 1 is done for you; complete Step 2.

**Step 1:** $63.55\ \text{u} \times 1.6605 \times 10^{-24}\ \text{g/u} = 1.0553 \times 10^{-22}\ \text{g per Cu atom}$

**Step 2:** multiply by $N_A$, then round once.

> [!question] Faded Step  
> What is the mass of 1 mol of copper atoms? Does it match the number on the periodic table?
>
> > [!check]- Answer & Why  
> > $1.0553 \times 10^{-22}\ \text{g/atom} \times 6.022 \times 10^{23}\ \text{atoms} = 63.55\ \text{g}$. It matches the periodic-table number 63.55, now read as g/mol. Copper atoms are about 5.3 times heavier than carbon atoms, so a mole of copper is about 5.3 times heavier than a mole of carbon. The *count* is identical and the *mass per entity* differs.

---

### First-Principles Mechanism & Misconceptions

**Why do atoms differ in mass at all?** From chapter 1: a proton and a neutron each weigh about 1 u, while an electron is thousands of times lighter. So an atom's mass is roughly its number of protons plus neutrons, in u. Carbon (mostly 6 + 6 = 12 particles) is about 12 u, and copper (mostly 29 protons plus about 34–36 neutrons) is about 64 u.

**Why does the mole equal "about 1 g per proton-or-neutron"?** $N_A$ is the count at which one u of mass per entity becomes one gram per mole:

$$
\underbrace{N_A}_{\text{entities per mol}} \times \underbrace{1\ \text{u}}_{\text{mass per entity}} \approx 1\ \text{g per mol}
$$

Atomic mass in u and molar mass in g/mol are the same number viewed on two scales: single atoms (u) and a countable handful (g/mol).

**The average-mass subtlety (spiral to isotopes).** Natural carbon is a mixture of ¹²C and ¹³C. A mole of it contains $N_A$ atoms with that same mixture, so its mass is $N_A$ times the *average* atom mass. That is why 12.01 g/mol, not exactly 12, is the right figure for ordinary carbon.

#### Misconception 1: "A mole is a mass (or a volume)."

> [!question] Predict  
> A student says: "A mole is 12 grams, because that's what a mole of carbon weighs." Test this claim on copper before reading the answer.
>
> > [!check]- Refute & Repair  
> > **Refute:** 1 mol of copper has a mass of 63.55 g, not 12 g, so "a mole is 12 g" fails immediately. **Repair:** a mole is a *count*, exactly like a dozen. 12 g is just what that count of *carbon atoms* happens to weigh. A dozen is not 700 g because a dozen bricks weigh 700 g.

#### Misconception 2: "A mole of any substance has the same mass."

> [!question] Predict  
> Is 1 mol of helium atoms the same mass as 1 mol of carbon atoms? (He: 4.003 u.)
>
> > [!check]- Refute & Repair  
> > **Refute:** 1 mol of helium atoms is 4.003 g and 1 mol of carbon atoms is 12.01 g, so the masses differ. **Repair:** same *count* ($6.022 \times 10^{23}$ atoms), different *mass per entity*. Equal counts give equal masses only when each entity has the same mass, as in a dozen identical eggs.

**Boundary conditions.**

1. The u-to-g/mol equality is exact far beyond this course's precision, so we treat it as exact.
2. The mole counts *entities*, and the entity must be named. 1 mol of O₂ holds $6.022 \times 10^{23}$ *molecules* but twice as many *atoms*, because each molecule contains two O atoms.

---

### Contrasting Cases

| Statement | Entity counted | What it means | Valid? |
| --- | --- | --- | --- |
| 1 mol of C atoms | atoms of C | $6.022 \times 10^{23}$ atoms, 12.01 g | ✅ |
| 1 mol of Cu atoms | atoms of Cu | $6.022 \times 10^{23}$ atoms, 63.55 g | ✅ |
| 1 mol of Na⁺ ions | ions of Na⁺ | $6.022 \times 10^{23}$ ions, about 22.99 g (an ion's mass is essentially its atom's mass, since electrons are so light) | ✅ |
| 1 mol of O₂ molecules | molecules of O₂ | $6.022 \times 10^{23}$ molecules, which is twice as many O *atoms*; its mass is not 16.00 g (finding it is the next unit's job) | ✅ |
| 1 mol of NaCl formula units | formula units of NaCl | $6.022 \times 10^{23}$ formula units, each a Na⁺ and Cl⁻ pair in the ionic crystal (the mass is also next unit's job) | ✅ |
| "1 mol of oxygen" | **unnamed** | could mean O atoms or O₂ molecules, so the count of atoms is ambiguous | ❌ (name the entity) |
| "A mole is 12.01 g" | none | confuses a count with one substance's mass | ❌ (non-example) |

**What to notice:** the first three rows share the same count and different masses, which refutes Misconception 2. The O₂ row shows that the count is in whichever entity you name. The ambiguous rows fail because they leave the entity unnamed or turn the mole into a mass.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In your own words, explain why carbon's atomic mass (12.01 u) and its molar mass (12.01 g/mol) are the same number. Use the idea that mass of one mole is $N_A$ atoms times the mass per atom.
>
> > [!check]- Answer & Why  
> > One atom weighs 12.01 u, and 1 u is $1.6605 \times 10^{-24}$ g, so one atom is $1.994 \times 10^{-23}$ g. A mole is $N_A = 6.022 \times 10^{23}$ atoms, and $N_A \times 1.6605 \times 10^{-24}\ \text{g} \approx 1.000\ \text{g}$. The factors cancel, so the mole's mass in grams carries the same digits as the atom's mass in u. $N_A$ is exactly the count that converts the u scale into the gram scale.

> [!question] 2. Discrimination  
> True or false, and give a reason for each: (a) "1 mol of any element has the same mass." (b) "1 mol of O₂ contains $6.022 \times 10^{23}$ molecules." (c) "A mole is a unit of volume."
>
> > [!check]- Answer & Why  
> > (a) **False.** The count is the same, but mass per atom differs (C: 12.01 g, Cu: 63.55 g). (b) **True.** The entity is named (molecules), and a mole is $N_A$ of them. (c) **False.** A mole is a *count*, like a dozen, not a measure of space or mass.

> [!question] 3. Novel transfer  
> Magnesium has an average atomic mass of 24.31 u. Using $1\ \text{u} = 1.6605 \times 10^{-24}\ \text{g}$ and $N_A = 6.022 \times 10^{23}$, find (i) the mass of one Mg atom in grams and (ii) the mass of 1 mol of Mg atoms. Then state which contains more atoms: 12.01 g of carbon or 24.31 g of magnesium.
>
> > [!check]- Answer & Why  
> > (i) $24.31 \times 1.6605 \times 10^{-24} = 4.037 \times 10^{-23}$ g per atom (carry $4.0367 \times 10^{-23}$ unrounded). (ii) $4.0367 \times 10^{-23} \times 6.022 \times 10^{23} = 24.31$ g. **Neither has more atoms:** 12.01 g of C and 24.31 g of Mg are each exactly 1 mol, so each holds $6.022 \times 10^{23}$ atoms. Magnesium atoms are about twice as heavy, so the same count weighs about twice as much.

> [!question] 4. Spiral link (isotopes and scientific notation)  
> Chlorine's atomic mass is 35.45 u, with two main isotopes, ³⁵Cl and ³⁷Cl. (a) Is there any single chlorine atom that weighs 35.45 u? (b) What is the mass of 1 mol of chlorine *atoms*? (c) Show the powers of ten for the step that turns grams per atom into grams per mole.
>
> > [!check]- Answer & Why  
> > (a) **No.** 35.45 u is an abundance-weighted average; individual atoms are about 35 u or 37 u. (b) A mole of natural chlorine atoms contains the natural isotope mix, so its mass is 35.45 g. (c) Mass per atom is about $5.887 \times 10^{-23}$ g. Multiplying by $6.022 \times 10^{23}$ combines the exponents as $10^{-23} \times 10^{23} = 10^{0}$, leaving $5.887 \times 6.022 = 35.45$.

---

### Retention Anchors

**Primitives**

- A **mole** is a count: $1\ \text{mol} = 6.022 \times 10^{23}$ entities (Avogadro's constant $N_A$), just as a dozen is 12.
- **Atomic mass (u) = molar mass (g/mol)** numerically, because $N_A \times 1\ \text{u} \approx 1\ \text{g}$.
- **Always name the entity:** atoms, molecules, formula units, or ions. 1 mol of O₂ has $N_A$ molecules but twice as many atoms.

**Causal edges**

- Mass per atom ≈ number of protons + neutrons in u (electrons are negligible) → atoms of different elements have different masses.
- Same count × different mass per entity → different mass for 1 mol of different substances.
- $N_A$ chosen so that $10^{23} \times 10^{-24}$ nearly cancels → the u-to-g/mol equality.
- Average atomic mass from isotopes → molar mass is a weighted average too.

**Refuted misconceptions**

- ❌ A mole is a mass or volume → ✅ a mole is a count.
- ❌ A mole of anything has the same mass → ✅ the count matches, the mass per entity differs.

**Next:** ch02.it02 uses these ideas to find the mass of one mole of compounds and to convert between mass and moles.

## Molar Mass and the Mass ↔ Mole Bridge

## Molar Mass and the Mass ↔ Mole Bridge

### Advance Organizer

**Goal.** From a formula such as CaCO₃, Al₂(SO₄)₃ or C₆H₁₂O₆, you will work out by hand the mass of one mole, then convert grams to moles and moles to grams with the units shown cancelling.

**Prerequisite refreshers**

- **The mole (ch02.it01):** a mole is a counting unit (6.022 × 10²³ of a named thing), and an element's atomic mass in u has the same number as its molar mass in g/mol.
- **Reading formulas (ch01.it04):** a subscript counts what is just before it, and a subscript after parentheses multiplies everything inside them.
- **Unit factors (ch00.it02):** a unit factor is a fraction equal to 1, turned so that the unwanted unit cancels.
- **Significant figures (ch00.it04):** counts such as subscripts are exact; a sum keeps the fewest decimal places, and a product or quotient keeps the fewest significant figures.

**Terms used here**

| Term | Symbol | Meaning | Unit |
| --- | --- | --- | --- |
| Molar mass | $M$ | mass of one mole of a stated substance | g/mol |
| Mass | $m$ | what a balance reads | g |
| Amount | $n$ | how many moles you have | mol |

A **formula unit** is the bundle of atoms written by the formula. It is the usual name for that bundle in ionic compounds such as CaCO₃.

**Use this procedure when** you know the substance's formula and need to get from mass to moles, or from moles to mass.

**Atomic molar masses used in this unit (g/mol)**

| H | C | N | O | Na | Mg | Al | S | Cl | K | Ca |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1.008 | 12.01 | 14.01 | 16.00 | 22.99 | 24.31 | 26.98 | 32.06 | 35.45 | 39.10 | 40.08 |

> [!question] Entry Prediction  
> CaCO₃ has a molar mass of about 100 g/mol. A student has 50.0 g of it and writes $50.0 \times 100.09 = 5005$ mol.  
> Before reading on, predict: should the answer be bigger or smaller than 1 mol? What unit does the student's multiplication really produce?

> [!check]- Answer & Why  
> It should be **smaller than 1 mol**, about half. One mole weighs about 100 g, and you only have 50 g.
>
> The student's units are $\text{g} \times \dfrac{\text{g}}{\text{mol}} = \dfrac{\text{g}^2}{\text{mol}}$, which is not moles. "Multiply by molar mass" is not a rule for getting moles. The units decide which way the fraction goes.

### Conceptual Why + Worked Example

#### A concrete picture first

Suppose a kit holds 1 bolt (10 g) and 3 washers (2 g each).

- One kit weighs $10 + 3(2) = 16$ g.
- A pile weighing 80 g therefore holds $80 \div 16 = 5$ kits.

You counted the kits by weighing them. You needed only the mass of **one kit**, found by adding up all its parts.

A formula works the same way. One CaCO₃ formula unit holds 1 Ca, 1 C and 3 O, so its average mass is:

$$
40.08 + 12.01 + 3(16.00) = 100.09 \text{ u}
$$

Because the number in u equals the number in g/mol, one mole of CaCO₃ formula units has a mass of **100.09 g**.

#### The structure of the bridge

```mermaid
flowchart LR
    F["Formula"] --> T["Atom tally"]
    T --> M["Molar mass M in g/mol"]
    G["Mass m in grams"] -->|"multiply by 1 mol / M grams"| N["Amount n in moles"]
    N -->|"multiply by M grams / 1 mol"| G
    M -.->|"supplies the number in both unit factors"| N
```

For CaCO₃, the statement "1 mol has a mass of 100.09 g" gives two unit factors:

$$
\frac{1 \text{ mol CaCO}_3}{100.09 \text{ g CaCO}_3} \qquad \text{or} \qquad \frac{100.09 \text{ g CaCO}_3}{1 \text{ mol CaCO}_3}
$$

Choose the one that has your **starting unit on the bottom**.

#### The procedure

1. **Tally** the atoms of each element.
2. **Sum** (count × atomic molar mass) to get $M$.
3. **Estimate** the size of the answer.
4. **Convert** with one unit factor, cancel the units, then round once.

#### Worked Example 1: CaCO₃

**Tally and sum.** This turns the formula into the mass of one mole.

| Element | Count | × g/mol | Contribution (g/mol) |
| --- | --- | --- | --- |
| Ca | 1 | 40.08 | 40.08 |
| C | 1 | 12.01 | 12.01 |
| O | 3 | 16.00 | 48.00 |
| **Total** |  |  | **100.09** |

**(a) How many moles are in 50.0 g?**

*Estimate:* 50 g is half of about 100 g, so expect about 0.5 mol.

*Convert:* grams must cancel, so grams go on the bottom.

$$
50.0 \ \cancel{\text{g CaCO}_3} \times \frac{1 \text{ mol CaCO}_3}{100.09 \ \cancel{\text{g CaCO}_3}} = 0.49955\ldots \text{ mol} \rightarrow \mathbf{0.500 \text{ mol CaCO}_3}
$$

*Round:* 50.0 has three significant figures, so the answer has three.

**(b) What is the mass of 0.250 mol?**

*Estimate:* a quarter of about 100 g is about 25 g.

*Convert:* now moles must cancel, so the factor flips.

$$
0.250 \ \cancel{\text{mol CaCO}_3} \times \frac{100.09 \text{ g CaCO}_3}{1 \ \cancel{\text{mol CaCO}_3}} = 25.02\ldots \text{ g} \rightarrow \mathbf{25.0 \text{ g CaCO}_3}
$$

#### The magnitude sanity check

Compare your mass with $M$ **before** you touch the calculator.

| If the mass is... | then the moles are... |
| --- | --- |
| less than $M$ | less than 1 |
| equal to $M$ | exactly 1 |
| more than $M$ | more than 1 |

#### Worked Example 2: Al₂(SO₄)₃ (parentheses)

**Tally.** The outer 3 multiplies *everything* inside the parentheses. There are three SO₄ groups, so there are $1 \times 3 = 3$ S atoms and $4 \times 3 = 12$ O atoms.

| Element | Count | × g/mol | Contribution (g/mol) |
| --- | --- | --- | --- |
| Al | 2 | 26.98 | 53.96 |
| S | 3 | 32.06 | 96.18 |
| O | 12 | 16.00 | 192.00 |
| **Total** |  |  | **342.14** |

**Misconception to drop: "the outside subscript can wait, or be skipped."** Ignoring it gives Al 2, S 1, O 4 and $M = 150.02$ g/mol. That is the mass of a different, incorrect bundle, and every later answer inherits the error.

**(a) Convert 17.1 g to moles.** *Estimate:* 17 out of about 340 is one twentieth, or 0.05 mol.

$$
17.1 \ \cancel{\text{g}} \times \frac{1 \text{ mol Al}_2(\text{SO}_4)_3}{342.14 \ \cancel{\text{g}}} = \mathbf{0.0500 \text{ mol Al}_2(\text{SO}_4)_3}
$$

With the wrong $M$ you would get 0.114 mol, more than double the correct amount.

**(b) Convert 0.125 mol to grams.** *Estimate:* one eighth of about 340 g is a little over 40 g.

$$
0.125 \ \cancel{\text{mol}} \times \frac{342.14 \text{ g Al}_2(\text{SO}_4)_3}{1 \ \cancel{\text{mol}}} = \mathbf{42.8 \text{ g Al}_2(\text{SO}_4)_3}
$$

### Faded Example

The substance is glucose, **C₆H₁₂O₆**. Write each step on paper before opening its key.

> [!question] Step 1: Tally and molar mass
>
| Element | Count | × g/mol | Contribution (g/mol) |
| --- | --- | --- | --- |
| C | 6 | 12.01 | ______ |
| H | ______ | 1.008 | ______ |
| O | ______ | ______ | ______ |
| **Total** |  |  | ______ |

> [!check]- Answer & Why
>
| Element | Count | × g/mol | Contribution (g/mol) |
| --- | --- | --- | --- |
| C | 6 | 12.01 | 72.06 |
| H | 12 | 1.008 | 12.096 |
| O | 6 | 16.00 | 96.00 |
| **Total** |  |  | **180.16** |
>
> The raw sum is 180.156. The counts are exact, and the sum is kept to two decimal places because 72.06 and 96.00 are known only that far.

> [!question] Step 2: 27.0 g of glucose to moles  
> Estimate first, then complete:

> [!check]- Answer & Why  
> *Estimate:* 27 out of 180 is a bit less than one sixth, about 0.15 mol.
>
> $$
> 27.0 \ \cancel{\text{g}} \times \frac{1 \text{ mol glucose}}{180.16 \ \cancel{\text{g}}} = \mathbf{0.150 \text{ mol glucose}}
> $$
>
> Grams sit on the bottom so that they cancel and leave moles.

> [!question] Step 3: 0.0750 mol of glucose to grams  
> Write the whole line yourself: estimate, unit factor, cancellation, rounded answer.

> [!check]- Answer & Why  
> *Estimate:* 0.075 of about 180 g is about 14 g.
>
> $$
> 0.0750 \ \cancel{\text{mol}} \times \frac{180.16 \text{ g glucose}}{1 \ \cancel{\text{mol}}} = \mathbf{13.5 \text{ g glucose}}
> $$
>
> Moles sit on the bottom this time. 0.0750 has three significant figures (leading zeros do not count), so the answer has three.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| **One specific isotopic molecule** | A tabulated $M$ is an average over natural isotopes. For example, no single Cl atom has a mass of 35.45 u. | Treat $M$ as describing a large natural sample. |
| **Isotopically enriched sample** | Heavy water, D₂O, is made with hydrogen-2 (D, about 2.014 g/mol). Its $M$ is about 20.03, not 18.02 g/mol. | Use the isotope masses actually present. |
| **Entity not named** | "1 mol of oxygen" could mean O atoms (16.00 g) or O₂ molecules (32.00 g). | Write the formula after "mol". |
| **Mixtures** | Air or salt water has no fixed formula, so this tally method does not apply. | Find the mass of each pure substance first. |
| **Volume given instead of mass** | 25 mL of a liquid is not automatically 25 g. | Start from a mass in grams. |
| **Molar mass rounded too early** | Using 180 instead of 180.16 can shift the third significant figure. | Carry at least one more significant figure than your data, and round at the end. |

A state label does not change $M$: H₂O(l) and H₂O(g) are both 18.02 g/mol.

### Exit Check (Unassisted Problem & Transfer)

Close the worked examples. Use only the atomic molar mass table, paper and a calculator.

> [!question] Exit 1: Magnesium nitrate, Mg(NO₃)₂  
> a. Find the molar mass, showing the atom tally.  
> b. Convert 37.1 g to moles.  
> c. Convert 0.0400 mol to grams.

> [!check]- Answer & Why  
> **a.** The outer 2 multiplies both N and O: Mg 1, N 2, O 6.
>
> $$
> M = 24.31 + 2(14.01) + 6(16.00) = \mathbf{148.33 \text{ g/mol}}
> $$
>
> **b.** *Estimate:* 37 out of about 148 is one quarter.
>
> $$
> 37.1 \ \cancel{\text{g}} \times \frac{1 \text{ mol}}{148.33 \ \cancel{\text{g}}} = \mathbf{0.250 \text{ mol Mg(NO}_3)_2}
> $$
>
> **c.** *Estimate:* 0.04 × 150 is about 6 g.
>
> $$
> 0.0400 \ \cancel{\text{mol}} \times \frac{148.33 \text{ g}}{1 \ \cancel{\text{mol}}} = \mathbf{5.93 \text{ g Mg(NO}_3)_2}
> $$
>
> If you got $M = 86.32$, you left out the outer subscript.

> [!question] Exit 2 (Transfer): The torn label  
> A jar holds a white solid that is NaCl, KCl or CaCl₂. A 0.150 mol sample has a mass of 11.18 g. Which is it? Justify your answer with a calculation.

> [!check]- Answer & Why  
> Molar mass is grams **per** mole, so divide the mass by the amount:
>
> $$
> M = \frac{11.18 \text{ g}}{0.150 \text{ mol}} = 74.5 \text{ g/mol}
> $$
>
| Candidate | $M$ (g/mol) |
| --- | --- |
| NaCl | 22.99 + 35.45 = 58.44 |
| **KCl** | 39.10 + 35.45 = **74.55** |
| CaCl₂ | 40.08 + 2(35.45) = 110.98 |
>
> It is consistent with **KCl**. The same relationship that converts mass and moles can also identify which of a set of known candidates you have. A molar mass match alone would not prove identity for a completely unknown solid, since different substances can have similar values.

> [!question] Exit 3 (Transfer): Name the entity  
> How many moles are in 8.00 g of oxygen **gas**? A classmate answers 0.500 mol. Find the correct value and the classmate's error.

> [!check]- Answer & Why  
> Oxygen gas consists of O₂ molecules, so $M = 2(16.00) = 32.00$ g/mol.
>
> $$
> 8.00 \ \cancel{\text{g}} \times \frac{1 \text{ mol O}_2}{32.00 \ \cancel{\text{g}}} = \mathbf{0.250 \text{ mol O}_2}
> $$
>
> The classmate divided by 16.00, the molar mass of O **atoms**. The arithmetic was fine, but the entity was wrong.

### Retention Anchors

**Decision triggers**

| You see... | You do... |
| --- | --- |
| a formula and need $M$ | tally, then sum count × atomic molar mass |
| grams, and want moles | use $\dfrac{1 \text{ mol}}{M \text{ g}}$ |
| moles, and want grams | use $\dfrac{M \text{ g}}{1 \text{ mol}}$ |
| mass and moles, and want $M$ | divide grams by moles |

**Invariants**

$$
n = \frac{m}{M} \qquad m = nM
$$

- The unit you start with cancels, and only the unit you want remains.
- $M$ depends on the formula (and isotope makeup), not on how much you have.

**Error traps**

- Multiplying by $M$ by habit. Check the units.
- Skipping the subscript outside parentheses. Multiply it through.
- Using O when the substance is O₂.
- Skipping the estimate. It takes seconds and catches an upside-down factor.
- Rounding $M$ early.

## Conversion Chains: Mass, Moles, Particles, and Atoms Within a Formula

## Conversion Chains: Mass, Moles, Particles, and Atoms Within a Formula

### Advance Organizer

**Goal.** Start with a mass of a compound you can weigh. Finish with a count of one named kind of particle, such as the oxygen atoms inside it. Write every conversion factor with its units, and check that the final size makes sense.

**What you already have.**

- From ch02.it02: molar mass (grams per mole) comes from tallying atoms in the formula, and it lets you convert grams to moles and back.
- From ch02.it01: one mole is $6.022 \times 10^{23}$ of whatever you are counting, just as one dozen is 12.
- From ch01.it04: subscripts count atoms, and a subscript outside parentheses multiplies everything inside.

**New in this unit (three ideas).**

1. Moles ↔ particles, using Avogadro's constant as a conversion factor.
2. Atoms per formula as a multiplier that moves you from "moles of compound" to "moles of one kind of atom."
3. Longer chains of unit factors, with significant-figure discipline.

**Use this when** a question gives a mass (or a count) of a substance and asks for a different quantity: particles, atoms of one element, or grams.

---

> [!question] Entry Prediction  
> A learner wants the number of oxygen atoms in $25.0\ \text{g}$ of aluminum sulfate, $\text{Al}_2(\text{SO}_4)_3$. They compute $25.0 \times 12 \times 6.022 \times 10^{23}$ and get about $1.8 \times 10^{26}$. Before reading on, predict two things. (a) What is wrong with the setup, as seen from the units? (b) Is the answer too big or too small, and by roughly how much?
>
> > [!check]- Answer & Why  
> > (a) Avogadro's constant converts **moles** to particles. The learner multiplied it by **grams**, so the units do not cancel: $\text{g} \times \frac{\text{particles}}{\text{mol}}$ leaves "g·particles/mol", which is not a count of anything. Grams must first become moles, using the molar mass.
> >
> > (b) The result is too big. Skipping the step "divide by 342.14 g/mol" leaves the answer too large by a factor of 342.14. The correct value is about $5.28 \times 10^{23}$, and $1.8 \times 10^{26} \div 5.28 \times 10^{23} \approx 342$. A missing molar-mass step always shows up as a wrong-sized number as well as wrong units.

---

### Conceptual Why + Worked Example

#### Why each step works

**Concrete first: wheels on bicycles.** Suppose a shop has 5 bicycles and each bicycle has 2 wheels. You find the wheel count by multiplying: $5 \text{ bikes} \times \frac{2 \text{ wheels}}{1 \text{ bike}} = 10 \text{ wheels}$. The "2 wheels per bike" fact is exact, because you counted it. It works as a conversion factor equal to 1, since 1 bike and 2 wheels describe the same package.

A formula works the same way. One formula unit of $\text{Al}_2(\text{SO}_4)_3$ is a package containing 2 Al atoms, 3 S atoms, and 12 O atoms. The 12 comes from the parentheses: each $\text{SO}_4$ group has 4 O, and there are 3 groups, so $3 \times 4 = 12$.

**The same logic holds at mole scale.** A mole is just a very large dozen. If 1 formula unit contains 12 O atoms, then 1 *mole* of formula units contains 12 *moles* of O atoms. The ratio survives scaling up because both sides are multiplied by the same $6.022 \times 10^{23}$.

**Why grams cannot jump straight to particles.** A balance measures mass, and each kind of particle has a different mass. A mole of $\text{Al}_2(\text{SO}_4)_3$ weighs $342.14\ \text{g}$, while a mole of $\text{H}_2\text{O}$ weighs $18.02\ \text{g}$. Avogadro's constant knows nothing about mass, so molar mass must come first. Grams → moles → particles. There are no shortcuts.

#### The chain as a picture

```mermaid
flowchart LR
  A["grams of compound"] -->|"÷ molar mass (g/mol)"| B["moles of compound"]
  B -->|"× atoms per formula (exact, from subscripts)"| C["moles of one kind of atom"]
  C -->|"× 6.022×10^23 per mol"| D["number of those atoms"]
  B -->|"× 6.022×10^23 per mol"| E["number of formula units"]
```

Each arrow is one unit factor. Notice that grams connect only to moles, and only through molar mass.

---

#### Worked Example: Oxygen atoms in $25.0\ \text{g}$ of $\text{Al}_2(\text{SO}_4)_3$

**Step 0: Name the target entity.** We want *oxygen atoms*, not formula units and not $\text{O}_2$ molecules. This choice decides which factor appears in step 3.

**Step 1: Molar mass from the atom tally.** Use table masses: Al $26.98$, S $32.06$, O $16.00$ g/mol.

| Element | Atoms per formula | Mass contribution |
| --- | --- | --- |
| Al | 2 | $2 \times 26.98 = 53.96$ |
| S | 3 | $3 \times 32.06 = 96.18$ |
| O | $3 \times 4 = 12$ | $12 \times 16.00 = 192.00$ |

$$
M = 53.96 + 96.18 + 192.00 = 342.14\ \text{g/mol}
$$

*Why:* the molar mass of a compound is the sum over every atom in one formula unit, with the parenthesis multiplier applied.

**Step 2: Grams → moles of compound.**

$$
25.0\ \text{g} \times \frac{1\ \text{mol Al}_2(\text{SO}_4)_3}{342.14\ \text{g}} = 0.07307\ \text{mol Al}_2(\text{SO}_4)_3
$$

*Why:* the factor is written with grams on the bottom so grams cancel. I am carrying four digits here (the true value is $0.0730696\ldots$) and will round only at the end.

**Step 3: Moles of compound → moles of O atoms.**

$$
0.07307\ \text{mol Al}_2(\text{SO}_4)_3 \times \frac{12\ \text{mol O atoms}}{1\ \text{mol Al}_2(\text{SO}_4)_3} = 0.8768\ \text{mol O atoms}
$$

*Why:* each formula unit contains 12 O atoms, so each mole of formula units contains 12 mol of O atoms.

**Step 4: Moles of O atoms → number of O atoms.**

$$
0.8768\ \text{mol O atoms} \times \frac{6.022 \times 10^{23}\ \text{O atoms}}{1\ \text{mol O atoms}} = 5.280 \times 10^{23}\ \text{O atoms}
$$

**Step 5: Significant figures.**

- $25.0\ \text{g}$ has 3 significant figures, and it is the limiting measurement.
- The molar mass (5 digits) and $6.022 \times 10^{23}$ (4 digits) are more precise than that.
- The 12 and the 1 are counted or defined, so they are exact.

Round once, to 3 significant figures: $\boxed{5.28 \times 10^{23}\ \text{O atoms}}$.

**Step 6: Magnitude check.** $25\ \text{g}$ is much less than one molar mass ($342\ \text{g}$), so we have about $\tfrac{1}{14}$ mol of compound, roughly $0.07$ mol. Times 12 gives about $0.9$ mol of O atoms. That is just under one mole, so the count should be just under $6 \times 10^{23}$. $5.28 \times 10^{23}$ fits.

**All in one line** (every factor visible, every unit cancelling):

$$
25.0\ \text{g} \times \frac{1\ \text{mol compound}}{342.14\ \text{g}} \times \frac{12\ \text{mol O atoms}}{1\ \text{mol compound}} \times \frac{6.022 \times 10^{23}\ \text{O atoms}}{1\ \text{mol O atoms}}
$$

---

#### Misconception check: "formula unit" does not mean "atom"

The same $0.07307\ \text{mol}$ of compound holds many different counts, depending on what you name:

| Entity counted | Per formula unit | Number in $25.0\ \text{g}$ |
| --- | --- | --- |
| Formula units of $\text{Al}_2(\text{SO}_4)_3$ | 1 | $4.40 \times 10^{22}$ |
| Al atoms | 2 | $8.80 \times 10^{22}$ |
| S atoms | 3 | $1.32 \times 10^{23}$ |
| O atoms | 12 | $5.28 \times 10^{23}$ |
| **All atoms together** | **17** | $7.48 \times 10^{23}$ |

Each row is the formula-units count times that row's multiplier. The atom rows add up: $0.880 + 1.320 + 5.280 = 7.480$ (in units of $10^{23}$). One formula unit is a package of **17 atoms**, so "number of formula units" and "number of atoms" differ by a factor of 17. Always write the entity name next to every number and every mole.

---

### Faded Example

**Problem.** How many nitrogen atoms are in $8.50\ \text{g}$ of magnesium nitrate, $\text{Mg}(\text{NO}_3)_2$? Use Mg $24.31$, N $14.01$, O $16.00$ g/mol.

**Step 0 (given).** Target entity: N atoms. Atoms per formula unit: 1 Mg, $1 \times 2 = 2$ N, $3 \times 2 = 6$ O.

**Step 1 (given, with one blank).** Molar mass: $24.31 + 2(14.01) + 6(16.00) = $ **______** g/mol.

**Step 2 (partly given).** Grams → moles of compound: $8.50\ \text{g} \times \dfrac{1\ \text{mol}}{\text{______ g}} = $ **______** mol $\text{Mg}(\text{NO}_3)_2$.

**Step 3 (yours).** Write the factor that gives moles of N atoms, then compute.

**Step 4 (yours).** Write the factor that gives the number of N atoms, then compute.

**Step 5 (yours).** Decide how many significant figures to keep, and do a magnitude check.

> [!question] Complete steps 1–5 by hand, then open the key.
>
> > [!check]- Answer & Why  
> > **Step 1:** $24.31 + 28.02 + 96.00 = 148.33\ \text{g/mol}$.
> >
> > **Step 2:** $8.50\ \text{g} \times \dfrac{1\ \text{mol}}{148.33\ \text{g}} = 0.05730\ \text{mol Mg(NO}_3)_2$.
> >
> > **Step 3:** $0.05730\ \text{mol compound} \times \dfrac{2\ \text{mol N atoms}}{1\ \text{mol compound}} = 0.1146\ \text{mol N atoms}$. The 2 comes from the subscript outside the parentheses applied to the single N inside.
> >
> > **Step 4:** $0.1146\ \text{mol} \times \dfrac{6.022 \times 10^{23}\ \text{N atoms}}{1\ \text{mol}} = 6.902 \times 10^{22}\ \text{N atoms}$.
> >
> > **Step 5:** $8.50\ \text{g}$ has 3 significant figures, so the answer is $\boxed{6.90 \times 10^{22}\ \text{N atoms}}$. Magnitude check: $8.5\ \text{g}$ is a bit more than $\tfrac{1}{20}$ of the $148\ \text{g}$ molar mass, so about $0.06$ mol of compound and about $0.12$ mol of N. That is about a tenth of a mole, giving roughly $7 \times 10^{22}$. This matches.
> >
> > **Common slip:** using 1 N per formula unit because the N has no visible subscript. The $2$ outside the parentheses multiplies the N inside.

---

### Boundary Conditions & Failure Modes

**1. Only count entities the formula contains.** $\text{Al}_2(\text{SO}_4)_3$ is an *ionic solid*. Its particles are charged ions packed in a repeating three-dimensional array called a **lattice**. The reason is Coulomb's law (opposite charges attract, force $\propto q_1 q_2 / r^2$): every $\text{Al}^{3+}$ attracts all the $\text{SO}_4^{2-}$ groups around it, and every sulfate group attracts the aluminum ions around it. The attractions run in all directions, so no particular small group is separated from the rest. The formula gives only the *simplest ratio* of ions that makes the total charge zero: $2 \times (+3) + 3 \times (-2) = 0$. So the countable entity is the **formula unit**, and "one molecule of aluminum sulfate" does not exist. A covalent substance such as water *is* made of separate molecules, because its atoms share electrons in small clusters, and each cluster is a real, countable entity. Say "molecules" only for those.

**2. Atoms inside a compound are not free elements.** "12 mol of O atoms" does not mean 6 mol of $\text{O}_2$ gas. The oxygen in sulfate is bonded to sulfur. Count atoms, because that is what the subscripts tell you.

**3. Grams never meet Avogadro's constant directly.** If you see grams and particles in the same factor, stop. Insert molar mass.

**4. Subscript arithmetic.** Multiply a parenthesis subscript through every element inside it. Read $\text{Al}_2(\text{SO}_4)_3$ as 2 Al, 3 S, $3 \times 4 = 12$ O.

**5. Significant figures.** Counted numbers (subscripts, "1 mol") and defined numbers are exact and never limit precision. The measured mass usually does. Do not round between steps. Round once, at the end. We use $6.022 \times 10^{23}$ as a four-digit approximation of a number that is now defined exactly.

**6. Name the entity every time.** "0.877 mol" is incomplete. Is it moles of O atoms, or moles of compound? The label decides the next factor.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1 (unassisted)  
> How many hydrogen atoms are in $6.00\ \text{g}$ of glucose, $\text{C}_6\text{H}_{12}\text{O}_6$? Use C $12.01$, H $1.008$, O $16.00$ g/mol. Write every unit factor, round once, and check the magnitude.
>
> > [!check]- Answer & Why  
> > **Molar mass:** $6(12.01) + 12(1.008) + 6(16.00) = 72.06 + 12.096 + 96.00 = 180.16\ \text{g/mol}$.
> >
> > **Chain:**
> >
> > $$
> > 6.00\ \text{g} \times \frac{1\ \text{mol C}_6\text{H}_{12}\text{O}_6}{180.16\ \text{g}} \times \frac{12\ \text{mol H atoms}}{1\ \text{mol C}_6\text{H}_{12}\text{O}_6} \times \frac{6.022 \times 10^{23}\ \text{H atoms}}{1\ \text{mol H atoms}}
> > $$
> >
> > $= 0.03330\ \text{mol glucose} \to 0.3996\ \text{mol H atoms} \to 2.407 \times 10^{23}$, which rounds to $\boxed{2.41 \times 10^{23}\ \text{H atoms}}$ (3 significant figures, from $6.00\ \text{g}$).
> >
> > **Why it is right:** glucose is a molecular (covalent) substance, so counting molecules would also be valid. Here we count atoms, using the 12 H atoms per molecule. Magnitude: $6\ \text{g}$ is about $\tfrac{1}{30}$ of $180\ \text{g}$, giving about $0.033$ mol. Times 12 is about $0.4$ mol of H, which is a bit under half of $6 \times 10^{23}$, so about $2.4 \times 10^{23}$.

> [!question] Problem 2 (transfer: run the chain backwards, and test the boundary)  
> (a) What mass of $\text{Al}_2(\text{SO}_4)_3$ contains $1.00 \times 10^{23}$ sulfur atoms?  
> (b) A student asks for "the number of NaCl molecules in $10.0\ \text{g}$ of table salt." Explain what is wrong with the question and what quantity can be asked for instead.
>
> > [!check]- Answer & Why  
> > **(a)** Reverse the chain, with the same factors inverted so units still cancel:
> >
> > $$
> > 1.00 \times 10^{23}\ \text{S atoms} \times \frac{1\ \text{mol S atoms}}{6.022 \times 10^{23}\ \text{S atoms}} \times \frac{1\ \text{mol compound}}{3\ \text{mol S atoms}} \times \frac{342.14\ \text{g}}{1\ \text{mol compound}}
> > $$
> >
> > $= 0.1661\ \text{mol S} \to 0.05535\ \text{mol compound} \to 18.94\ \text{g}$, so $\boxed{18.9\ \text{g}}$. Why the 3 is on the bottom: we are going from S atoms back to compound, and each compound unit contributes 3 S atoms. Magnitude: $10^{23}$ is about $\tfrac{1}{6}$ mol of S, about $\tfrac{1}{18}$ mol of compound, and $342/18 \approx 19\ \text{g}$.
> >
> > **(b)** NaCl is an ionic solid, a lattice of $\text{Na}^+$ and $\text{Cl}^-$ ions attracting each other in every direction, with no separate two-atom unit. The valid entity is the **formula unit** NaCl (one $\text{Na}^+$ and one $\text{Cl}^-$ in the ratio the formula gives). With $M = 22.99 + 35.45 = 58.44\ \text{g/mol}$, we get $10.0\ \text{g} \to 0.1711\ \text{mol} \to 1.03 \times 10^{23}$ formula units. You could also ask for ions: $1.03 \times 10^{23}\ \text{Na}^+$ ions and the same number of $\text{Cl}^-$ ions, giving $2.06 \times 10^{23}$ ions in total.

---

### Retention Anchors

**Decision triggers**

- Given grams and asked for any count → **grams → moles first** (÷ molar mass), then moles → count.
- Asked about *one kind of atom* inside a compound → insert the **atoms-per-formula factor** between moles of compound and the count.
- Count of formula units vs. atoms → they differ by the formula's total atom count (17 for $\text{Al}_2(\text{SO}_4)_3$).
- Ionic compound → say **formula units** and **ions**. Never "molecules."

**Invariants**

- The mole is a counting unit, like a dozen: $6.022 \times 10^{23}$ per mol, for any entity.
- Every factor equals 1 (the numerator and denominator describe the same amount), and all units cancel except the target.
- The ratio "12 O atoms : 1 formula unit" is the same at every scale, from one unit to one mole.
- Counted numbers are exact. The measured number with the fewest significant figures sets the answer's precision.

**Error traps**

- ✗ Multiplying grams by Avogadro's constant (the answer comes out too large by a factor of the molar mass).
- ✗ Forgetting to multiply a parenthesis subscript through every atom inside it.
- ✗ Reading "mol O atoms" as "mol $\text{O}_2$."
- ✗ Rounding in the middle of the chain.
- ✗ Skipping the magnitude check: compare the sample's mass to the molar mass first, to see whether you have a fraction of a mole or many moles.

## Percent Composition, Empirical Formulas, and Molecular Formulas

## Percent Composition, Empirical Formulas, and Molecular Formulas

### Advance Organizer

**Goal.** By the end, you can do these by hand:

- Start from a formula and find what share of its mass each element supplies.
- Start from measured masses or percentages and recover the formula.

**Three new terms**

| Term | Plain meaning | Example (hydrogen peroxide) |
| --- | --- | --- |
| **Percent composition** | The grams of each element in every 100 g of a compound | about 5.9% H and 94.1% O |
| **Empirical formula** | The *simplest* whole-number ratio of atoms ("empirical" means found from measurement) | HO |
| **Molecular formula** | The *actual* number of each atom in one molecule | H₂O₂ |

**What you build on**

- **Conversion chains:** dividing an element's grams by its molar mass (grams per mole) gives moles of its atoms, and a mole is a fixed count of 6.022 × 10²³.
- **Definite proportions:** a pure compound has the same mass ratio of elements in every sample, whether it is a drop or a bucket.

**When the procedure applies.** You have composition data for one pure compound, not a mixture. To get the molecular formula, you also need the compound's molar mass.

**Atomic molar masses used in this unit (g/mol)**

| H | C | N | O | P | Fe |
| --- | --- | --- | --- | --- | --- |
| 1.008 | 12.01 | 14.01 | 16.00 | 30.97 | 55.85 |

> [!question] Entry Prediction  
> A compound contains **1.00 mol of iron atoms for every 1.50 mol of oxygen atoms**. A classmate rounds 1.50 up to 2 and writes FeO₂.
>
> What formula would you write? How could a mass calculation expose the classmate's error? Commit to an answer before opening the key.

> [!check]- Answer & Why  
> **Fe₂O₃.** Multiply *both* amounts by 2: 1.00 : 1.50 becomes 2 : 3. The ratio is unchanged and both numbers are now whole.
>
> Rounding changes the ratio itself, so it describes a different substance:
>
> - FeO₂ would be 55.85 ÷ 87.85 × 100 = **63.57% Fe**.
> - Fe₂O₃ is 111.70 ÷ 159.70 × 100 = **69.94% Fe**.
>
> A sample with a 1 : 1.5 atom ratio would measure about 69.94% iron, which does not fit FeO₂.

### Conceptual Why + Worked Example

#### Formula to mass shares (the forward direction)

Start with one mole of water, H₂O. It holds 2 mol of H atoms and 1 mol of O atoms.

| Element | Moles of atoms × molar mass | Mass | Share of total |
| --- | --- | --- | --- |
| H | 2 mol × 1.008 g/mol | 2.016 g | 2.016 ÷ 18.016 × 100 = 11.19% |
| O | 1 mol × 16.00 g/mol | 16.00 g | 16.00 ÷ 18.016 × 100 = 88.81% |
| **Total** |  | **18.016 g** | **100.00%** |

Hydrogen supplies two of the three atoms but only about 11% of the mass, because each H atom is very light. **A formula counts atoms. It does not compare grams.**

The general pattern is:

$$
\%\text{ of element} = \frac{\text{subscript} \times \text{element's molar mass}}{\text{compound's molar mass}} \times 100
$$

#### Mass shares to formula (the reverse direction)

A laboratory measures mass, but subscripts count atoms. Moles are the bridge between them.

```mermaid
flowchart TD
    A["Percent of each element"] -->|"assume a 100 g sample"| B["Grams of each element"]
    B -->|"divide each by its own molar mass"| C["Moles of each kind of atom"]
    C -->|"divide all by the smallest"| D["Atom ratio"]
    D --> E{"All close to whole numbers?"}
    E -->|"no"| F["Multiply ALL by 2, then try 3, 4, 5"]
    F --> E
    E -->|"yes"| G["Empirical formula"]
    G -->|"n = molar mass ÷ empirical formula mass"| H["Molecular formula"]
    H -->|"check: recompute percentages"| A
```

#### Worked example: vitamin C

**Given:** 40.92% C, 4.58% H, 54.50% O by mass. Molar mass = 176.12 g/mol. Find both formulas.

**Step 1: Choose a 100 g sample.**  
This gives 40.92 g C, 4.58 g H and 54.50 g O.  
*Why this is allowed:* by definite proportions, every sample size has the same percentages. We pick 100 g because each percent then reads directly as grams.

**Step 2: Convert each mass to moles of atoms.**

- C: 40.92 g ÷ 12.01 g/mol = 3.407 mol
- H: 4.58 g ÷ 1.008 g/mol = 4.544 mol
- O: 54.50 g ÷ 16.00 g/mol = 3.406 mol

*Why:* atoms of different elements have different masses. Only moles compare them as *counts*.

**Step 3: Divide every amount by the smallest (3.406).**

- C: 1.000
- H: 1.334
- O: 1.000

*Why:* dividing all parts by the same number keeps the ratio and sets one element to 1, which makes the pattern easy to see.

**Step 4: Scale to whole numbers.**  
1.334 is close to 1⅓, so multiply **all three** by 3. This gives C 3.00, H 4.00, O 3.00.  
The empirical formula is **C₃H₄O₃**.  
*Why:* a formula counts whole atoms, so a subscript of 1⅓ has no meaning.

**Step 5: Find how many empirical units make one molecule.**

Mass of one mole of C₃H₄O₃ units:  
3(12.01) + 4(1.008) + 3(16.00) = 88.06 g/mol

$$
n = \frac{176.12\ \text{g/mol}}{88.06\ \text{g/mol}} = 2.000
$$

The molecular formula is 2 × (C₃H₄O₃) = **C₆H₈O₆**.  
*Why:* percentages reveal only the ratio. The molar mass reveals the size.

**Step 6: Close the mass ledger.**  
One mole of C₆H₈O₆ contains 72.06 g C + 8.064 g H + 96.00 g O = 176.12 g. This matches the given molar mass. Carbon's share is 72.06 ÷ 176.12 × 100 = 40.91%, which agrees with 40.92% within rounding.

#### Why percentages cannot tell you the size

NO₂ and N₂O₄ are two different compounds with the same empirical formula, NO₂.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 170" width="100%" role="img">  
 <title>Same mass fractions, different molar mass (svg_diagram)</title>  
 <text x="10" y="18" font-size="14" fill="currentColor">NO₂: one unit, 46.01 g/mol, 30.45% N (svg_diagram)</text>  
 <rect x="10" y="28" width="91" height="36" fill="`#9ecbff`" stroke="#333" />  
 <rect x="101" y="28" width="209" height="36" fill="`#ffc9a3`" stroke="#333" />  
 <text x="55" y="51" font-size="13" text-anchor="middle" fill="#111">N 14.01 g</text>  
 <text x="205" y="51" font-size="13" text-anchor="middle" fill="#111">O 32.00 g</text>  
 <text x="10" y="98" font-size="14" fill="currentColor">N₂O₄: two units, 92.02 g/mol, still 30.45% N</text>  
 <rect x="10" y="108" width="91" height="36" fill="`#9ecbff`" stroke="#333" />  
 <rect x="101" y="108" width="209" height="36" fill="`#ffc9a3`" stroke="#333" />  
 <rect x="310" y="108" width="91" height="36" fill="`#9ecbff`" stroke="#333" />  
 <rect x="401" y="108" width="209" height="36" fill="`#ffc9a3`" stroke="#333" />  
 <text x="55" y="131" font-size="13" text-anchor="middle" fill="#111">N 14.01 g</text>  
 <text x="205" y="131" font-size="13" text-anchor="middle" fill="#111">O 32.00 g</text>  
 <text x="355" y="131" font-size="13" text-anchor="middle" fill="#111">N 14.01 g</text>  
 <text x="505" y="131" font-size="13" text-anchor="middle" fill="#111">O 32.00 g</text>  
 <line x1="310" y1="102" x2="310" y2="152" stroke="currentColor" stroke-width="3" />  
</svg>

Doubling the unit doubles the nitrogen mass *and* the total mass, so the fraction stays the same.

This corrects a common mistake: **the empirical formula is not automatically the molecular formula.** The molecular formula is a whole-number multiple, $n$, of the empirical one. Sometimes $n = 1$, but you must find that out from the molar mass.

### Faded Example

An oxide of phosphorus is **43.64% P and 56.36% O** by mass. Its molar mass is **283.9 g/mol**.

> [!question] Fill in (a) to (f) by hand
>
| Step | P | O |
| --- | --- | --- |
| Grams in a 100 g sample | 43.64 g | 56.36 g |
| Moles of atoms | 43.64 ÷ 30.97 = 1.409 mol | **(a)** ______ |
| Divide by smallest | 1.000 | **(b)** ______ |
| Multiply by **(c)** ____ | ______ | ______ |
>
> **(d)** Empirical formula and the mass of one mole of it: ______
>
> **(e)** Value of $n$ and molecular formula: ______
>
> **(f)** Mass ledger: grams of P + grams of O in one mole = ______

> [!check]- Answer & Why  
> **(a)** 56.36 g ÷ 16.00 g/mol = **3.523 mol**. Use oxygen *atoms* (16.00), because a subscript counts atoms.
>
> **(b)** 3.523 ÷ 1.409 = **2.500**.
>
> **(c)** **× 2**, giving P 2 and O 5. A value ending in .5 is a half, and doubling clears it. Rounding to 2 or 3 would change the compound.
>
> **(d)** **P₂O₅**: 2(30.97) + 5(16.00) = **141.94 g/mol**.
>
> **(e)** $n$ = 283.9 ÷ 141.94 = **2.000**, so the molecule is **P₄O₁₀**. Multiply *every* subscript by $n$.
>
> **(f)** 4(30.97) + 10(16.00) = 123.88 + 160.00 = **283.88 g**, which matches 283.9 g/mol. Phosphorus is 123.88 ÷ 283.88 × 100 = 43.64%.

### Boundary Conditions & Failure Modes

#### Deciding whether to round or multiply

| Ratio ends near | Fraction | Multiply all by |
| --- | --- | --- |
| .50 | halves | 2 |
| .33 or .67 | thirds | 3 |
| .25 or .75 | quarters | 4 |
| .20, .40, .60, .80 | fifths | 5 |

- A value such as 2.98 or 1.02 can reasonably be read as a whole number. Being within about 0.05 is a rule of thumb, not a law.
- Larger multipliers occur. C₇H₁₆ has 2.286 H per C and needs × 7.
- Keep at least four digits until the ratio step. Early rounding can disguise a fraction.
- If no small multiplier works, check your arithmetic, the data and the purity of the sample.

#### What the method cannot tell you

**No molar mass, no molecular formula.** Composition data alone stop at the empirical formula.

**A molecular formula does not show how atoms are connected.** Compounds with the same molecular formula but different connections are called **isomers**. Each line below marks a connection between atoms:

| Compound | Connections | Molecular formula |
| --- | --- | --- |
| Ethanol | CH₃–CH₂–O–H | C₂H₆O |
| Dimethyl ether | CH₃–O–CH₃ | C₂H₆O |

Their percent compositions and molar masses are identical, so these calculations cannot separate them.

**Ionic compounds have no separate molecules.** Table salt is an extended collection of ions, and NaCl names its *formula unit* (the repeating ratio). Do not look for an $n$ there. Formula units are usually in lowest terms, with exceptions such as Na₂O₂.

**"Oxygen by difference" has a condition.** You may calculate %O as 100 minus the other percentages only if you know that no other element is present.

### Exit Check (Unassisted Problem & Transfer)

Work on paper with no notes except the molar mass table. Write units on each conversion and close the mass ledger.

> [!question] Problem 1: full derivation  
> A pure compound contains only C, H and O. It is 49.31% C and 6.90% H by mass, and its molar mass is 146.14 g/mol. Find its empirical and molecular formulas.

> [!check]- Answer & Why  
> **Oxygen by difference:** 100 − 49.31 − 6.90 = 43.79%. This works because only C, H and O are present.
>
| Step (100 g sample) | C | H | O |
| --- | --- | --- | --- |
| Moles | 49.31 ÷ 12.01 = 4.106 | 6.90 ÷ 1.008 = 6.85 | 43.79 ÷ 16.00 = 2.737 |
| ÷ 2.737 | 1.50 | 2.50 | 1.00 |
| × 2 | 3 | 5 | 2 |
>
> **Empirical formula: C₃H₅O₂**, with 73.07 g per mole of units.
>
> $n$ = 146.14 ÷ 73.07 = 2.000, so the **molecular formula is C₆H₁₀O₄**.
>
> **Ledger:** 72.06 g C + 10.08 g H + 64.00 g O = 146.14 g.
>
> **Why × 2:** both 1.5 and 2.5 are halves. Doubling clears both at once, and oxygen must be doubled too.

> [!question] Transfer A: which supplies nitrogen more efficiently?  
> Two fertilizers are urea, CO(NH₂)₂, and ammonium nitrate, NH₄NO₃. What mass of ammonium nitrate supplies the same mass of nitrogen as 1.000 kg of urea?

> [!check]- Answer & Why  
> **Urea:** the subscript 2 outside the parentheses doubles both N and H, giving 1 C, 1 O, 2 N and 4 H. Its molar mass is 60.06 g/mol, so it is 28.02 ÷ 60.06 = 46.65% N.
>
> **Ammonium nitrate:** count *both* N atoms, giving 2 N, 4 H and 3 O. Its molar mass is 80.05 g/mol, so it is 28.02 ÷ 80.05 = 35.00% N.
>
> 1.000 kg of urea carries 0.4665 kg of N. The ammonium nitrate needed is 0.4665 kg ÷ 0.3500 = **1.333 kg**.
>
> **Why:** both have 2 N atoms per formula, but ammonium nitrate spreads them over more total mass.

> [!question] Transfer B: same fingerprint, same compound?  
> Samples X and Y are each 40.00% C, 6.71% H and 53.29% O. The molar mass of X is 60.05 g/mol and that of Y is 180.16 g/mol. A student says, "Definite proportions proves they are the same compound." Evaluate this claim and find both molecular formulas.

> [!check]- Answer & Why  
> **The claim is false.** Definite proportions says that one compound always has one composition. It does not say that one composition belongs to only one compound.
>
> Moles in 100 g are C 3.331, H 6.66 and O 3.331. The ratio is 1 : 2 : 1, so both have the empirical formula **CH₂O**, with 30.03 g per mole of units.
>
> - X: $n$ = 60.05 ÷ 30.03 = 2, giving **C₂H₄O₂**.
> - Y: $n$ = 180.16 ÷ 30.03 = 6, giving **C₆H₁₂O₆**.
>
> Different molar masses prove that the molecules differ. Even a matching molecular formula would not prove identity, because of isomers.

### Retention Anchors

**Decision triggers**

| You are given | You want | First move |
| --- | --- | --- |
| A formula | Percent composition | Find each element's mass in 1 mol |
| Percentages | Empirical formula | Assume 100 g, then convert to moles |
| Element masses | Empirical formula | Convert each mass to moles |
| Empirical formula and molar mass | Molecular formula | Calculate $n$ |

**Invariants (what stays true)**

- Subscripts compare moles of atoms, not grams.
- Element masses add up to the compound's mass, and percentages add up to about 100%.
- Multiplying every subscript by $n$ changes the molar mass but not the percent composition.

**Error traps**

- Treating the percent ratio as the atom ratio. Convert to moles first.
- Rounding 1.5 to 2 or 1.33 to 1. Multiply all the ratios instead.
- Stopping at the empirical formula when a molar mass is given.
- Using 32.00 for oxygen when counting O atoms. Use 16.00.

**One line to recall:** grams → moles → simplest ratio → scale to size → check the masses.

## Chapter 2 Synthesis: The Mole and Chemical Formulas

This chapter is one idea used four ways. The **mole** is a count, **molar mass** is the bridge from grams to that count, **conversion chains** carry you to any kind of particle, and **formulas** tell you which particles you are counting. The practice below mixes these on purpose, so you have to pick the right tool each time.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
  A["Atoms differ in mass<br/>protons + neutrons, in u"] --> B["Atomic mass<br/>isotope-weighted average"]
  C["Mole = a count<br/>6.022 x 10^23 entities"] --> D["Molar mass M in g/mol<br/>same number as u"]
  B --> D
  D --> E["Formula tally<br/>sum of count x atomic molar mass"]
  E --> F["Mass and mole bridge<br/>n = m / M"]
  C --> G["Moles and particles<br/>multiply or divide by N_A"]
  F --> H["Conversion chains<br/>grams to moles to particles"]
  G --> H
  H --> I["Atoms-per-formula factor<br/>count one element inside a compound"]
  E --> J["Percent composition<br/>element mass in 1 mol / M"]
  J --> K["Empirical formula<br/>100 g, grams to moles, simplest ratio"]
  F --> K
  K --> L["Molecular formula<br/>n = M / empirical formula mass"]
  L --> E
```

**How to read it:** Everything on the left (different atom masses and a fixed count per mole) produces molar mass. Molar mass feeds the bridge $n = m/M$. The bridge feeds both the conversion chains (formula → counts) and the formula-finding path (counts → formula). The loop at the bottom shows that a molecular formula gives you a new molar mass to check against.

### Side-by-Side Discrimination Table

| Pair that gets confused | A | B | Use A when... / Use B when... | Failure mode |
| --- | --- | --- | --- | --- |
| **Mole vs. mass** | Mole: a *count* ($6.022\times10^{23}$ entities) | Mass: grams on a balance | A: you want "how many." B: you want "how heavy." Molar mass converts between them. | Thinking 1 mol of everything weighs the same. |
| **Atomic mass vs. molar mass** | Atomic mass: mass of *one* atom, in u | Molar mass: mass of *one mole*, in g/mol | A: talking about a single particle. B: weighing real samples. The numbers match; the units differ. | Using u when you need g/mol, or forgetting that they match numerically. |
| **Entity: atoms vs. molecules vs. formula units vs. ions** | Molecules (covalent) | Formula units and ions (ionic) | Name the entity before you count. 1 mol O₂ is $N_A$ molecules but $2N_A$ atoms. | Saying "molecules of NaCl," or mixing up O and O₂. |
| **Moles of compound vs. moles of one element in it** | mol of the whole formula | mol of one kind of atom | Insert the **atoms-per-formula factor** (e.g., 6 O per Ca(NO₃)₂) when asked about one element. | Forgetting to multiply the parenthesis subscript through. |
| **Percent by mass vs. atom ratio** | Mass percent (grams per 100 g) | Mole ratio (subscripts) | Percentages → convert to moles first, then take the ratio. | Reading 40% C, 53% O as "C₄₀O₅₃" or as a 1:1.3 atom ratio. |
| **Empirical vs. molecular formula** | Simplest whole-number ratio | Actual atoms per molecule | If a molar mass is given, find $n = M / M_{\text{empirical}}$. | Stopping at CH₂O when the molar mass says C₆H₁₂O₆. |
| **Grams → moles vs. moles → particles** | Divide by $M$ | Multiply by $N_A$ | You can't multiply grams by $N_A$ directly. Go grams → moles → particles. | Answer too large by a factor of $M$. |

### Interleaved Practice Set

> [!question] Problem 1: Which has more atoms?  
> Before calculating, **predict**: does 10.0 g of H₂O or 10.0 g of CO₂ contain more *atoms*? Then calculate the number of atoms in each to check. Use molar masses H₂O = 18.02 g/mol and CO₂ = 44.01 g/mol.

> [!check]- Answer & Why  
> **Prediction:** H₂O. Each H₂O molecule weighs less than a CO₂ molecule, so 10.0 g holds more molecules, and both have 3 atoms per molecule.
>
> **H₂O:** $\dfrac{10.0\ \text{g}}{18.02\ \text{g/mol}} = 0.555\ \text{mol}$ → $0.555 \times 3 = 1.665\ \text{mol atoms}$ → $1.665 \times 6.022\times10^{23} \approx 1.00\times10^{24}$ atoms
>
> **CO₂:** $\dfrac{10.0}{44.01} = 0.227\ \text{mol}$ → $\times 3 = 0.682\ \text{mol atoms}$ → $\approx 4.10\times10^{23}$ atoms
>
> **Why:** Equal masses do not mean equal counts. The same mass of a lighter entity gives more entities. Estimating first (18 is much smaller than 44) caught this in seconds.

> [!question] Problem 2: Oxygen atoms in a salt  
> A sample of calcium nitrate, Ca(NO₃)₂, has a mass of 25.0 g. How many **oxygen atoms** does it contain? (Ca 40.08, N 14.01, O 16.00 g/mol.)

> [!check]- Answer & Why  
> **Molar mass:** $40.08 + 2(14.01) + 6(16.00) = 164.10\ \text{g/mol}$ (the 2 outside the parentheses multiplies N *and* all 3 O, so 6 O)
>
> **Chain:**
>
> $$
> 25.0\ \text{g} \times \frac{1\ \text{mol}}{164.10\ \text{g}} \times \frac{6\ \text{mol O}}{1\ \text{mol Ca(NO}_3)_2} \times \frac{6.022\times10^{23}\ \text{atoms}}{1\ \text{mol O}} \approx 5.50\times10^{23}\ \text{O atoms}
> $$
>
> **Why:** Grams → moles first, then the atoms-per-formula factor (6), then $N_A$. Magnitude check: 25 g is about 0.15 of one mole of formula units, so you expect well under $6\times10^{23}$ formula units, but 6 O each brings you near $5\times10^{23}$ O atoms. ✔

> [!question] Problem 3: Diagnose the student's work  
> A student is asked, "How many molecules and how many atoms are in 32.0 g of O₂?" They write:
>
> $\dfrac{32.0\ \text{g}}{16.00\ \text{g/mol}} = 2.00\ \text{mol O}_2 \;\to\; 2.00 \times 6.022\times10^{23} = 1.20\times10^{24}\ \text{molecules}$
>
> Find the error and give the correct answers for both questions.

> [!check]- Answer & Why  
> **Error:** The student used 16.00 g/mol, the molar mass of an O *atom*, for O₂ *molecules*. The molar mass of O₂ is $2(16.00) = 32.00\ \text{g/mol}$.
>
> **Correct:**
>
> - $\dfrac{32.0}{32.00} = 1.00\ \text{mol O}_2$ → $6.02\times10^{23}$ **molecules**
> - Each molecule has 2 atoms → $1.20\times10^{24}$ **atoms**
>
> **Why it matters:** The student's number happens to equal the correct *atom* count, but it is labelled "molecules." That is the "name the entity" rule at work. A right-looking number with the wrong label is still a wrong answer.

> [!question] Problem 4: From percentages to a count  
> A compound is 40.0% C, 6.7% H, and 53.3% O by mass, and its molar mass is 180 g/mol. (a) Find its empirical formula. (b) Find its molecular formula. (c) How many molecules, and how many atoms in total, are in a 9.00 g sample?

> [!check]- Answer & Why  
> **(a)** Assume 100 g: $\dfrac{40.0}{12.01} = 3.33\ \text{mol C}$, $\dfrac{6.7}{1.008} = 6.65\ \text{mol H}$, $\dfrac{53.3}{16.00} = 3.33\ \text{mol O}$. Divide by 3.33 → **C : H : O = 1 : 2 : 1**, so the empirical formula is **CH₂O**.
>
> **(b)** Empirical formula mass $= 12.01 + 2(1.008) + 16.00 = 30.03$. $n = \dfrac{180}{30.03} \approx 6$ → **C₆H₁₂O₆**.
>
> **(c)** $\dfrac{9.00\ \text{g}}{180\ \text{g/mol}} = 0.0500\ \text{mol}$ → $0.0500 \times 6.022\times10^{23} = 3.01\times10^{22}$ **molecules**. Each has $6+12+6 = 24$ atoms → $24 \times 3.01\times10^{22} \approx 7.23\times10^{23}$ **atoms**.
>
> **Why:** This path runs grams → moles → simplest ratio → scale to size, then a conversion chain. The 16.00 for O is correct here because we are counting O *atoms* in the formula.

### Novel Transfer Challenge

> [!question] The mystery fertilizer  
> A garden-supply lab analyzes a white crystalline fertilizer salt and reports: **21.2% N, 6.10% H, 24.3% S, 48.4% O** by mass. A separate measurement gives its formula mass as about 132 g/mol. The salt is ionic and is made of ammonium ions (NH₄⁺) and sulfate ions (SO₄²⁻).
>
> (a) Find the empirical and molecular formulas. (b) For a **50.0 g** bag sample (use M = 132.14 g/mol), how many **formula units**, how many **NH₄⁺ ions**, and how many **SO₄²⁻ ions** does it contain? (c) Which is the better source of nitrogen *per kilogram*: this salt, or urea, CO(NH₂)₂ (M = 60.06 g/mol)? Support your answer with mass percent of N.

> [!check]- Answer & Why  
> **(a)** Assume 100 g:
>
> - N: $21.2/14.01 = 1.513$ mol
> - H: $6.10/1.008 = 6.052$ mol
> - S: $24.3/32.06 = 0.7579$ mol
> - O: $48.4/16.00 = 3.025$ mol
>
> Divide by 0.7579 → N ≈ 2.00, H ≈ 7.99, S = 1, O ≈ 3.99. Empirical formula: **N₂H₈SO₄**. Its formula mass is about 132 g/mol, so $n = 1$ and the molecular (formula) unit is the same. Because the salt is made of NH₄⁺ and SO₄²⁻ ions, we write it as **(NH₄)₂SO₄**. The mass data fix only the atom ratio, and the ion grouping comes from the extra information given.
>
> **(b)** $\dfrac{50.0\ \text{g}}{132.14\ \text{g/mol}} = 0.3784\ \text{mol}$ of (NH₄)₂SO₄
>
> - Formula units: $0.3784 \times 6.022\times10^{23} \approx 2.28\times10^{23}$ formula units
> - NH₄⁺ ions: 2 per formula unit → $2 \times 2.28\times10^{23} \approx 4.56\times10^{23}$ ions
> - SO₄²⁻ ions: 1 per formula unit → $\approx 2.28\times10^{23}$ ions
>
> The ionic compound is counted in **formula units and ions**, never "molecules." The atoms-per-formula factor (2 and 1) does the same job here as in Problem 2.
>
> **(c)** Mass percent of N:
>
> - (NH₄)₂SO₄: $\dfrac{2(14.01)}{132.14} = \dfrac{28.02}{132.14} \approx 21.2\%$ (matches the lab data, which is a good consistency check)
> - Urea: $\dfrac{2(14.01)}{60.06} = \dfrac{28.02}{60.06} \approx 46.7\%$
>
> Per kilogram, urea supplies about 467 g of N versus about 212 g for ammonium sulfate, so **urea is the better nitrogen source by mass**.
>
> **Why:** This uses the full chapter in one problem: percent composition → empirical formula → molar mass check → mass → moles → counts of formula units and ions → percent composition again as the comparison tool. The key habit across all of it is to convert to moles before comparing anything, and to name the entity you are counting.


# Balanced Equations and Stoichiometry

## Balancing by Inspection: The Atom Ledger

## Balancing by Inspection: The Atom Ledger

### Advance Organizer

**Goal:** Take an unbalanced reaction, add whole-number counts in front of the formulas, and prove that every atom is accounted for.

**Refreshers**

- **Closed-system mass ledger:** in a sealed container, total mass stays the same during a chemical change, because atoms are rearranged, never created or destroyed.
- **Reading formulas:** in $3\text{Ca(OH)}_2$, the 3 multiplies the whole formula, giving 3 Ca, 6 O and 6 H.

**Words you need**

Read $\text{N}_2 + \text{H}_2 \rightarrow \text{NH}_3$ as "nitrogen and hydrogen react to form ammonia."

| Term | Meaning |
| --- | --- |
| **Reactant** | A starting substance (left of the arrow) |
| **Product** | A substance formed (right of the arrow) |
| **Species** | Any one formula in the equation |
| **Subscript** | The small number *inside* a formula: the 3 in $\text{NH}_3$ |
| **Coefficient** | The number *in front of* a formula: the 2 in $2\text{NH}_3$. No number means 1 |
| **Free element** | An element that appears by itself, such as $\text{O}_2$ or $\text{Fe}$ |
| **Inspection** | Balancing by looking and counting, one element at a time |

**When this applies:** small reactions where you are already given the correct formulas of all reactants and products. This unit counts atoms only. Mass calculations from balanced equations come later.

> [!question] Entry Prediction  
> Hydrogen burns to make water: $\text{H}_2 + \text{O}_2 \rightarrow \text{H}_2\text{O}$. The left side has 2 O and the right side has 1 O.
>
> A classmate changes the product to get $\text{H}_2 + \text{O}_2 \rightarrow \text{H}_2\text{O}_2$, and every count now matches. Has the classmate solved the problem? Commit to an answer, and write what you would do instead.

> [!check]- Answer & Why  
> **No.** $\text{H}_2\text{O}_2$ is hydrogen peroxide, a different substance from water. Its atoms are in a different fixed ratio (recall the law of multiple proportions). The classmate balanced an equation for a *different reaction*.
>
> Keep the formulas and change only how many of each you have:
>
> $$
> 2\text{H}_2 + \text{O}_2 \rightarrow 2\text{H}_2\text{O}
> $$
>
> Left: 4 H, 2 O. Right: 4 H, 2 O.
>
> **Rule:** subscripts say *what the substance is*. Coefficients say *how many* of it take part.

### Conceptual Why + Worked Examples

#### A picture first

Ammonia forms from nitrogen and hydrogen. Follow the individual atoms.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 225" role="img" aria-label="One N2 and three H2 molecules regroup into two NH3 molecules">  
<title>Atom regrouping in ammonia formation (svg_diagram)</title>  
<text x="320" y="18" text-anchor="middle" font-size="14" fill="#888">(svg_diagram) Same atoms, new groups: N₂ + 3H₂ → 2NH₃</text>  
<g fill="`#9ec5ff`" stroke="`#1f4e8c`" stroke-width="2"><circle cx="50" cy="110" r="18" /><circle cx="80" cy="110" r="18" /><circle cx="420" cy="110" r="18" /><circle cx="540" cy="110" r="18" /></g>  
<g fill="`#f2f2f2`" stroke="#555" stroke-width="2"><circle cx="160" cy="60" r="12" /><circle cx="180" cy="60" r="12" /><circle cx="160" cy="110" r="12" /><circle cx="180" cy="110" r="12" /><circle cx="160" cy="160" r="12" /><circle cx="180" cy="160" r="12" /><circle cx="393" cy="110" r="12" /><circle cx="447" cy="110" r="12" /><circle cx="420" cy="137" r="12" /><circle cx="513" cy="110" r="12" /><circle cx="567" cy="110" r="12" /><circle cx="540" cy="137" r="12" /></g>  
<g font-size="12" text-anchor="middle" fill="#111"><text x="50" y="114">N</text><text x="80" y="114">N</text><text x="420" y="114">N</text><text x="540" y="114">N</text><text x="160" y="64">H</text><text x="180" y="64">H</text><text x="160" y="114">H</text><text x="180" y="114">H</text><text x="160" y="164">H</text><text x="180" y="164">H</text><text x="393" y="114">H</text><text x="447" y="114">H</text><text x="420" y="141">H</text><text x="513" y="114">H</text><text x="567" y="114">H</text><text x="540" y="141">H</text></g>  
<text x="120" y="116" text-anchor="middle" font-size="20" fill="#888">+</text>  
<line x1="230" y1="110" x2="332" y2="110" stroke="#888" stroke-width="3" />  
<polygon points="330,102 348,110 330,118" fill="#888" />  
<g font-size="13" text-anchor="middle" fill="#888"><text x="115" y="212">Left: 2 N, 6 H, in 4 molecules</text><text x="480" y="212">Right: 2 N, 6 H, in 2 molecules</text></g>  
</svg>

#### Why this works

A chemical reaction changes which atoms are held together. It does not change any nucleus. The number of protons in a nucleus sets which element an atom is, so each element's count must be the same before and after. A **balanced equation** is a written statement of that fact.

> **Misconception to drop:** "Balanced means the same number of molecules on both sides." The picture shows 4 molecules becoming 2. **Atoms** are conserved; molecule counts can change.

#### Why the order matters

- A coefficient on a formula with several elements changes several counts at once. Set the **most complex** formula first (usually the one with the most elements or atoms).
- A coefficient on a free element changes only one element's count. Save it for **last**, so adjusting it cannot undo earlier work.

This order is a helpful strategy, not a law of nature. The final recount is what decides whether you are right.

```mermaid
flowchart TD
    A["Write the correct formulas and lock the subscripts"] --> B["Make a ledger: count each element on both sides"]
    B --> C["Give the most complex formula a coefficient of 1"]
    C --> D["Match the elements it controls"]
    D --> E["Match remaining elements, free elements last"]
    E --> F{"Any fraction coefficient?"}
    F -- Yes --> G["Multiply every coefficient to remove it"]
    F -- No --> H["Recount every element, and charge if there are ions"]
    G --> H
    H --> I{"Do all rows match?"}
    I -- No --> D
    I -- Yes --> J["Use the smallest whole numbers"]
```

#### Worked Example 1: burning propane

Propane, $\text{C}_3\text{H}_8$, is a fuel used in cooking gas.

$$
\text{C}_3\text{H}_8 + \text{O}_2 \rightarrow \text{CO}_2 + \text{H}_2\text{O}
$$

In the ledger, each cell reads **left / right**.

| Step | What you do, and why | C | H | O |
| --- | --- | --- | --- | --- |
| Start | Count with all coefficients 1 | 3 / 1 | 8 / 2 | 2 / 3 |
| 1 | Hold $\text{C}_3\text{H}_8$ at 1: it is the most complex formula | 3 / 1 | 8 / 2 | 2 / 3 |
| 2 | Write $3\text{CO}_2$: it is the only product holding C | **3 / 3** | 8 / 2 | 2 / 7 |
| 3 | Write $4\text{H}_2\text{O}$: it is the only product holding H, and $4 \times 2 = 8$ | 3 / 3 | **8 / 8** | 2 / 10 |
| 4 | Write $5\text{O}_2$ last: it changes only O, and $5 \times 2 = 10$ | 3 / 3 | 8 / 8 | **10 / 10** |

$$
\text{C}_3\text{H}_8 + 5\text{O}_2 \rightarrow 3\text{CO}_2 + 4\text{H}_2\text{O}
$$

**Verify:** C: $3 = 3$. H: $8 = 4 \times 2$. O: $5 \times 2 = (3 \times 2) + 4 = 10$. There are 6 molecules on the left and 7 on the right, which is fine.

#### Worked Example 2: iron forming an oxide

$$
\text{Fe} + \text{O}_2 \rightarrow \text{Fe}_2\text{O}_3
$$

| Step | What you do, and why | Fe | O |
| --- | --- | --- | --- |
| Start | Count | 1 / 2 | 2 / 3 |
| 1 | Hold $\text{Fe}_2\text{O}_3$ at 1: it is the most complex formula | 1 / 2 | 2 / 3 |
| 2 | Write $2\text{Fe}$ to supply 2 Fe | **2 / 2** | 2 / 3 |
| 3 | Write $\tfrac{3}{2}\text{O}_2$, because $\tfrac{3}{2} \times 2 = 3$ | 2 / 2 | **3 / 3** |
| 4 | Double **every** coefficient, since you cannot have half a molecule | **4 / 4** | **6 / 6** |

$$
4\text{Fe} + 3\text{O}_2 \rightarrow 2\text{Fe}_2\text{O}_3
$$

Doubling everything keeps both sides matched, because both sides are scaled equally.

#### Worked Example 3: when ions are involved

An **ion** is a charged atom or group of atoms. In $\text{CO}_3^{2-}$ (carbonate), the charge $2-$ belongs to the whole group. Reactions move electrons around but do not create or destroy them, so **net charge** (the signed sum of all charges) must also match.

$$
\text{Ag}^+(aq) + \text{CO}_3^{2-}(aq) \rightarrow \text{Ag}_2\text{CO}_3(s)
$$

The most complex formula is $\text{Ag}_2\text{CO}_3$. It needs 2 Ag, so write $2\text{Ag}^+$. One carbonate already supplies 1 C and 3 O.

| Check | Left | Right |
| --- | --- | --- |
| Ag | 2 | 2 |
| C | 1 | 1 |
| O | 3 | 3 |
| Net charge | $2(+1) + (-2) = 0$ | 0 |

$$
2\text{Ag}^+(aq) + \text{CO}_3^{2-}(aq) \rightarrow \text{Ag}_2\text{CO}_3(s)
$$

The two sides need **equal** net charge. That value does not have to be zero.

### Faded Example

> [!question] Complete the ledger  
> Calcium hydroxide reacts with phosphoric acid to form calcium phosphate and water:
>
> $$
> \text{Ca(OH)}_2 + \text{H}_3\text{PO}_4 \rightarrow \text{Ca}_3(\text{PO}_4)_2 + \text{H}_2\text{O}
> $$
>
> **Step 1 (done):** Hold $\text{Ca}_3(\text{PO}_4)_2$ at 1. It contains 3 Ca, 2 P and 8 O.
>
> **Step 2 (done):** Only $\text{Ca(OH)}_2$ supplies Ca, so write $3\text{Ca(OH)}_2$.
>
> **Step 3:** For P, write ____ $\text{H}_3\text{PO}_4$.
>
> **Step 4:** Total H on the left is ____ , so write ____ $\text{H}_2\text{O}$.
>
> **Step 5:** Check O. Left = ____ , right = ____ .

> [!check]- Answer & Why  
> **Step 3:** $2\text{H}_3\text{PO}_4$, because the product needs 2 P and each acid molecule has 1.
>
> **Step 4:** H on the left is $(3 \times 2) + (2 \times 3) = 12$. Each water holds 2 H, so write $6\text{H}_2\text{O}$. Include the H from **both** reactants.
>
> **Step 5:** Left: $(3 \times 2) + (2 \times 4) = 14$. Right: $8 + 6 = 14$.
>
> $$
> 3\text{Ca(OH)}_2 + 2\text{H}_3\text{PO}_4 \rightarrow \text{Ca}_3(\text{PO}_4)_2 + 6\text{H}_2\text{O}
> $$
>
> Oxygen was left until the end because it sits in all four formulas. Once the other elements fixed every coefficient, O became an independent test of your work.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Wrong formula given or written | You can balance it perfectly and still describe the wrong reaction | Check formulas before counting |
| Balanced equation on paper | It does not show that the reaction actually happens, or how fast | Get that information from experiment |
| Large or tangled reaction | Each fix keeps breaking another count | Use a systematic method (the next unit) |
| Electrons transferred between substances in solution (called **redox**) | Atoms can match while charge does not. Harder cases need separate electron bookkeeping | Outside this course; always check charge |
| Nuclear reactions | Nuclei change, so one element can become another | Do not use an element ledger like this one |

**A trap to see once:**

$$
\text{Cu}(s) + \text{Ag}^+(aq) \rightarrow \text{Cu}^{2+}(aq) + \text{Ag}(s)
$$

There is 1 Cu and 1 Ag on each side, yet the net charge is $+1$ on the left and $+2$ on the right. It is **not** balanced.

### Exit Check (Unassisted Problem & Transfer)

Write out a ledger on paper before opening any answer.

> [!question] 1. Unassisted: burning ethane  
> Balance $\text{C}_2\text{H}_6 + \text{O}_2 \rightarrow \text{CO}_2 + \text{H}_2\text{O}$ and verify every element.

> [!check]- Answer & Why  
> Hold $\text{C}_2\text{H}_6$ at 1. C gives $2\text{CO}_2$. H gives $3\text{H}_2\text{O}$. O on the right is $4 + 3 = 7$, so $\text{O}_2$ needs $\tfrac{7}{2}$. Double every coefficient:
>
> $$
> 2\text{C}_2\text{H}_6 + 7\text{O}_2 \rightarrow 4\text{CO}_2 + 6\text{H}_2\text{O}
> $$
>
> C: $4 = 4$. H: $12 = 12$. O: $14 = 8 + 6$.
>
> **Why double?** An odd number of O atoms cannot come from whole $\text{O}_2$ molecules. Changing $\text{O}_2$ to $\text{O}_7$ would invent a different substance.

> [!question] 2. Transfer: one reactant breaking apart  
> Gently heated ammonium carbonate breaks down into three gases. Balance it:
>
> $$
> (\text{NH}_4)_2\text{CO}_3(s) \rightarrow \text{NH}_3(g) + \text{CO}_2(g) + \text{H}_2\text{O}(g)
> $$

> [!check]- Answer & Why  
> Hold $(\text{NH}_4)_2\text{CO}_3$ at 1. It contains 2 N, 8 H, 1 C and 3 O. N gives $2\text{NH}_3$. C gives $1\text{CO}_2$. H left for water is $8 - 6 = 2$, so $1\text{H}_2\text{O}$.
>
> $$
> (\text{NH}_4)_2\text{CO}_3 \rightarrow 2\text{NH}_3 + \text{CO}_2 + \text{H}_2\text{O}
> $$
>
> O check: $3 = 2 + 1$.
>
> **Why it works:** the subscript 2 outside the parentheses doubles both N and the 4 H inside. One molecule became four, and every atom is still counted.

> [!question] 3. Transfer: audit a claim  
> A classmate says this is balanced because each element appears once on each side:
>
> $$
> \text{Al}(s) + \text{Cu}^{2+}(aq) \rightarrow \text{Al}^{3+}(aq) + \text{Cu}(s)
> $$
>
> Are they right? Justify with numbers.

> [!check]- Answer & Why  
> **No.** Atoms match (1 Al, 1 Cu), but net charge is $+2$ on the left and $+3$ on the right. As written, one electron has gone missing from the ledger.
>
> In this small case, counts can be found that satisfy both checks:
>
> $$
> 2\text{Al} + 3\text{Cu}^{2+} \rightarrow 2\text{Al}^{3+} + 3\text{Cu}
> $$
>
> Charge: $+6 = +6$. This is a redox reaction, so do not expect inspection to handle harder ones.

### Retention Anchors

**Decision triggers**

| When you see | Do this |
| --- | --- |
| An arrow with formulas | Lock the subscripts and draw a ledger |
| One formula clearly more complex | Start there with coefficient 1 |
| A free element | Set it last |
| A fraction such as $\tfrac{7}{2}$ | Multiply **all** coefficients by the bottom number |
| Charges | Add a net-charge row |

**Invariants (must be true at the end)**

1. Each element has the same atom count on both sides.
2. Net charge is the same on both sides.
3. Every formula is unchanged from the correct starting formula.
4. Coefficients are the smallest set of whole numbers. They are exact counts, so significant figures do not limit them.

**Common error traps**

- Editing a subscript to force a match.
- Expecting equal numbers of molecules on both sides.
- Applying a coefficient to only the first element of a formula.
- Forgetting the subscript outside parentheses.
- Stopping without recounting every row, including ones that already matched earlier.

## Balancing by Algebra: Solving the Conservation System

## Balancing by Algebra: Solving the Conservation System

### Advance Organizer

**Goal.** Balance any equation whose species (the formulas written in it) you are given, even when trial and error stalls, by turning atom conservation into a few small equations and solving them.

**Refreshers.**

- *Atom ledger (ch03.it01):* count each element's atoms on the left and right of the arrow; a balanced equation has equal counts for every element.
- *Substitution (ch00.it05):* solve one equation for one unknown, then plug that result into the next equation, shrinking the problem one unknown at a time.

**When to use it.** Use algebra when inspection stalls, when fractions keep appearing, or when several elements are tangled together. It always works on a balanceable list of species, though it is slower than inspection on easy cases.

**New vocabulary, introduced as we go.**

- *Unknown coefficient:* a letter standing for "how many copies of this formula" before you know the number.
- *Anchor:* one coefficient you fix at 1 on purpose.

> [!question] Entry Prediction  
> You try to balance $\text{C}_4\text{H}_{10} + \text{O}_2 \rightarrow \text{CO}_2 + \text{H}_2\text{O}$ by inspection. Put 1 in front of $\text{C}_4\text{H}_{10}$. Balance C first, then H. Now count the O atoms needed on the right. What goes wrong when you try to choose a whole-number coefficient for $\text{O}_2$?

> [!check]- Answer & Why  
> With 1 $\text{C}_4\text{H}_{10}$, balancing C gives 4 $\text{CO}_2$ and balancing H gives 5 $\text{H}_2\text{O}$. The right side then holds $4 \times 2 + 5 = 13$ O atoms. Each $\text{O}_2$ supplies only 2 O atoms, so you need $13 \div 2 = 6.5$ copies of $\text{O}_2$, which is not a whole number.
>
> Inspection does not break here. It just hands you a fraction, and you must then rescale everything. Algebra makes that rescaling systematic instead of a guess.

---

### Conceptual Why + Worked Example

#### Why the steps work

Atoms are rearranged, never created or destroyed. So for every element, the atoms on the left must equal the atoms on the right. That gives one equation per element. If you assign one unknown coefficient to each species, the equations are the atom ledger written in algebra.

Anchoring has a concrete cause. If $2\,\text{H}_2 + \text{O}_2 \rightarrow 2\,\text{H}_2\text{O}$ is balanced, so is $4\,\text{H}_2 + 2\,\text{O}_2 \rightarrow 4\,\text{H}_2\text{O}$. This is like doubling a recipe. Conservation equations fix only the *ratios* between coefficients, never their overall size, so there are infinitely many solutions that are all multiples of each other. Setting one coefficient to 1 picks one member of that family. "No unique answer" does not mean "unsolvable". It means one choice is still free, and you make it.

```mermaid
flowchart TD
  A["1. Give each species a letter: a, b, c, d"] --> B["2. Write one equation per element: atoms left = atoms right"]
  B --> C["3. Anchor: set one letter to 1"]
  C --> D["4. Solve by substitution, one unknown at a time"]
  D --> E{"All values whole numbers?"}
  E -- "yes" --> G["6. Verify with the atom ledger"]
  E -- "no, fractions" --> F["5. Multiply every value by the smallest number that clears the fractions"]
  F --> G
```

#### Worked Example 1: a fractional intermediate

Balance $\text{C}_4\text{H}_{10} + \text{O}_2 \rightarrow \text{CO}_2 + \text{H}_2\text{O}$.

**Step 1: assign letters.** Write $a\,\text{C}_4\text{H}_{10} + b\,\text{O}_2 \rightarrow c\,\text{CO}_2 + d\,\text{H}_2\text{O}$. Each letter is an unknown whole number of copies. Remember that a coefficient multiplies the whole formula.

**Step 2: one equation per element.** Each copy of $\text{C}_4\text{H}_{10}$ carries 4 C, so $a$ copies carry $4a$. Do this for each element:

| Element | Left atoms | Right atoms | Equation |
| --- | --- | --- | --- |
| C | $4a$ | $c$ | $4a = c$ |
| H | $10a$ | $2d$ | $10a = 2d$ |
| O | $2b$ | $2c + d$ | $2b = 2c + d$ |

**Step 3: anchor.** Set $a = 1$. We choose the most complex species because the others then follow directly.

**Step 4: substitute.**

- C: $c = 4(1) = 4$.
- H: $10(1) = 2d$, so $d = 5$.
- O: $2b = 2(4) + 5 = 13$, so $b = 13/2 = 6.5$.

Rationale for the order: C and H each involve only one unknown once $a$ is known, so they come first. O involves $b$, $c$, and $d$, so it must wait until $c$ and $d$ are known.

**Step 5: clear fractions.** The solution is $(a, b, c, d) = (1,\ 6.5,\ 4,\ 5)$. Multiply every value by 2, the smallest number that makes 6.5 whole: $(2, 13, 8, 10)$. Multiply *all* of them, because scaling keeps the ratios intact.

**Step 6: verify with the atom ledger** for $2\,\text{C}_4\text{H}_{10} + 13\,\text{O}_2 \rightarrow 8\,\text{CO}_2 + 10\,\text{H}_2\text{O}$:

| Element | Left | Right |
| --- | --- | --- |
| C | $2 \times 4 = 8$ | $8 \times 1 = 8$ ✓ |
| H | $2 \times 10 = 20$ | $10 \times 2 = 20$ ✓ |
| O | $13 \times 2 = 26$ | $8 \times 2 + 10 = 26$ ✓ |

#### Worked Example 2: parentheses and a spare equation

Balance $\text{Al}_2(\text{SO}_4)_3 + \text{Ca}(\text{OH})_2 \rightarrow \text{Al}(\text{OH})_3 + \text{CaSO}_4$.

**Step 1.** $a\,\text{Al}_2(\text{SO}_4)_3 + b\,\text{Ca}(\text{OH})_2 \rightarrow c\,\text{Al}(\text{OH})_3 + d\,\text{CaSO}_4$.

**Step 2.** A subscript outside parentheses multiplies everything inside. So $\text{Al}_2(\text{SO}_4)_3$ has 2 Al, 3 S, and $4 \times 3 = 12$ O. $\text{Ca}(\text{OH})_2$ has 1 Ca, 2 O, and 2 H. $\text{Al}(\text{OH})_3$ has 1 Al, 3 O, and 3 H.

| Element | Equation |
| --- | --- |
| Al | $2a = c$ |
| S | $3a = d$ |
| Ca | $b = d$ |
| H | $2b = 3c$ |
| O | $12a + 2b = 3c + 4d$ |

**Step 3.** Anchor $a = 1$.

**Step 4.** Substitute:

- Al: $c = 2$.
- S: $d = 3$.
- Ca: $b = d = 3$.

**Step 5.** All values are whole numbers, so there is nothing to clear: $(1, 3, 2, 3)$.

**Step 6.** We used only Al, S, and Ca to find all four unknowns. H and O were not used, so they work as independent checks. H: $2(3) = 6$ and $3(2) = 6$ ✓. O: left $12 + 6 = 18$, right $6 + 12 = 18$ ✓.

Final: $\text{Al}_2(\text{SO}_4)_3 + 3\,\text{Ca}(\text{OH})_2 \rightarrow 2\,\text{Al}(\text{OH})_3 + 3\,\text{CaSO}_4$.

You will often have more equations than unknowns. The extras are not a problem. They are free verification, and if one disagrees you have made an arithmetic slip.

---

### Faded Example

Balance $\text{C}_2\text{H}_6 + \text{O}_2 \rightarrow \text{CO}_2 + \text{H}_2\text{O}$. The first steps are done for you.

**Step 1.** $a\,\text{C}_2\text{H}_6 + b\,\text{O}_2 \rightarrow c\,\text{CO}_2 + d\,\text{H}_2\text{O}$.

**Step 2.** C: $2a = c$. H: $6a = 2d$. O: $2b = 2c + d$.

**Step 3.** Anchor $a = 1$.

> [!question]  
> Complete steps 4 to 6: (i) solve for $c$, $d$, and $b$ in that order; (ii) clear any fractions; (iii) verify with a full atom ledger. Give the final balanced equation.

> [!check]- Answer & Why  
> (i) $c = 2(1) = 2$. $6(1) = 2d$ gives $d = 3$. $2b = 2(2) + 3 = 7$, so $b = 3.5$.  
> (ii) Multiply all four values by 2: $(a, b, c, d) = (2, 7, 4, 6)$.  
> (iii) $2\,\text{C}_2\text{H}_6 + 7\,\text{O}_2 \rightarrow 4\,\text{CO}_2 + 6\,\text{H}_2\text{O}$. C: $2 \times 2 = 4$ and $4 \times 1 = 4$ ✓. H: $2 \times 6 = 12$ and $6 \times 2 = 12$ ✓. O: $7 \times 2 = 14$ and $4 \times 2 + 6 = 14$ ✓.
>
> The order matters. O involves three unknowns, so it must be solved last. The fraction appears for the same reason as in Example 1: each $\text{O}_2$ supplies only an even number of O atoms, but the products need an odd total of O.

---

### Boundary Conditions & Failure Modes

> [!question]  
> A student writes $\text{CH}_4 + \text{O}_2 \rightarrow \text{CO}_2$, leaving out the water, and sets up equations. C: $a = c$. H: $4a = 0$. O: $2b = 2c$. What does the algebra give, and what does that tell you?

> [!check]- Answer & Why  
> The H equation forces $a = 0$, then $c = 0$, then $b = 0$. The only solution is "zero copies of everything", which is a meaningless balance. The algebra is telling you the species list is missing something: H atoms have nowhere to go.
>
> This refutes the first misconception. The algebra does not *predict* products. It only tests whether the species *you supplied* can balance. Whether $\text{CH}_4$ and $\text{O}_2$ actually react, and what they form, comes from chemical knowledge and experiment, not from this method.

**Misconception 1: "Algebra can tell me the products."** No. It balances a given species list. If the list is wrong but still balanceable, the algebra will balance a reaction that never happens. For example, $\text{H}_2 + \text{O}_2 \rightarrow \text{H}_2\text{O}_2$ balances as $1:1:1$, and so does the real water-forming reaction $2\,\text{H}_2 + \text{O}_2 \rightarrow 2\,\text{H}_2\text{O}$.

**Misconception 2: "If there is no unique answer, it is unsolvable."** The equations fix only ratios. Anchoring one coefficient at 1 removes the free scale factor, and the rest follows.

| Situation | Sign | What to do |
| --- | --- | --- |
| Only the all-zero solution | Species list cannot balance | Recheck formulas for typos; check whether a product or reactant is missing |
| One free scale factor | Normal | Anchor one coefficient at 1 |
| Still a free choice after anchoring | Species list can balance in more than one independent way | Reread the problem; these are separate reactions combined [Inference: typical for lists with several similar products] |
| Negative coefficient | A species is on the wrong side | Move it across the arrow |
| Charged species (ions) | Charge must also balance | Add one more equation: total charge left = total charge right |

---

### Exit Check (Unassisted Problem & Transfer)

> [!question]  
> **Problem A (unassisted).** Balance $\text{Fe}_2\text{O}_3 + \text{C} \rightarrow \text{Fe} + \text{CO}_2$ by algebra. Show the unknowns, one equation per element, the anchor, the substitution, any fraction clearing, and a full atom ledger.

> [!check]- Answer & Why  
> Unknowns: $a\,\text{Fe}_2\text{O}_3 + b\,\text{C} \rightarrow c\,\text{Fe} + d\,\text{CO}_2$.  
> Equations: Fe: $2a = c$. O: $3a = 2d$. C: $b = d$.  
> Anchor $a = 1$: $c = 2$. $3 = 2d$ gives $d = 1.5$. $b = d = 1.5$.  
> Clear fractions (multiply by 2): $(a, b, c, d) = (2, 3, 4, 3)$.  
> Result: $2\,\text{Fe}_2\text{O}_3 + 3\,\text{C} \rightarrow 4\,\text{Fe} + 3\,\text{CO}_2$.  
> Ledger: Fe: $2 \times 2 = 4$ and $4$ ✓. O: $2 \times 3 = 6$ and $3 \times 2 = 6$ ✓. C: $3$ and $3$ ✓.
>
> The fraction arises because O appears in one reactant and one product with different atom counts per formula (3 versus 2), so the anchor cannot divide evenly.

> [!question]  
> **Problem B (transfer, with a spare equation).** Balance $\text{Ca}_3(\text{PO}_4)_2 + \text{H}_2\text{SO}_4 \rightarrow \text{CaSO}_4 + \text{H}_3\text{PO}_4$. Which element equations did you actually need, and which served as checks?

> [!check]- Answer & Why  
> Unknowns: $a\,\text{Ca}_3(\text{PO}_4)_2 + b\,\text{H}_2\text{SO}_4 \rightarrow c\,\text{CaSO}_4 + d\,\text{H}_3\text{PO}_4$.  
> Equations: Ca: $3a = c$. P: $2a = d$. S: $b = c$. H: $2b = 3d$. O: $8a + 4b = 4c + 4d$.  
> Anchor $a = 1$: $c = 3$, $d = 2$, $b = c = 3$. All whole numbers.  
> Result: $\text{Ca}_3(\text{PO}_4)_2 + 3\,\text{H}_2\text{SO}_4 \rightarrow 3\,\text{CaSO}_4 + 2\,\text{H}_3\text{PO}_4$.  
> Needed: Ca, P, S. Checks: H: $2(3) = 6$ and $3(2) = 6$ ✓. O: $8 + 12 = 20$ and $12 + 8 = 20$ ✓.
>
> Five equations with four unknowns, and one free scale factor, is the normal pattern: the extras confirm the answer rather than constrain it.

---

### Retention Anchors

**Decision triggers**

- Inspection stalls or fractions appear: switch to algebra.
- Start the substitution from an element that appears in only one species per side.
- Leave the element appearing in the most species for last.

**Invariants**

- One unknown per species, one equation per element.
- Conservation fixes ratios only, so anchor one coefficient at 1.
- Multiply *all* coefficients together when clearing fractions.
- The final atom ledger is the arbiter, not the algebra.

**Error traps**

- Forgetting that a subscript outside parentheses multiplies everything inside.
- Clearing a fraction in one coefficient but not the others.
- Believing a successful balance proves the reaction occurs.
- Ignoring a "spare" equation instead of using it as a check.

**Bridge to what's next.** The next unit uses balanced equations to connect amounts of different substances (ch03.it03).

## Mole Ratios and Mass-to-Mass Stoichiometry

## Mole Ratios and Mass-to-Mass Stoichiometry

### Advance Organizer

**Goal.** Given a balanced chemical equation and the mass of *one* substance in it, calculate the mass of *any other* substance in that equation by hand. Then prove the answer is right by showing that total reactant mass equals total product mass.

**Where this applies.** You can use this procedure whenever all three of these hold:

- You have a balanced equation.
- You know the mass of one species, such as a reactant you start with or a product you want.
- You want the mass of another species in the same equation.

**Prerequisites (one-sentence refreshers).**

- *Balancing by inspection (ch03.it01):* a balanced equation has the same number of each kind of atom on both sides, and the coefficients (the big numbers in front of formulas) tell you how many of each entity take part.
- *Conversion chains (ch02.it03, ch02.it02):* you can turn grams into moles by dividing by molar mass (the mass of one mole, in g/mol, found by adding up the atom tally), and moles into grams by multiplying, with every unit written so it cancels.

**Pre-trained term.** *Stoichiometry* (stoy-key-AHM-uh-tree) is the bookkeeping of how much of each substance is used or made in a reaction. It is the "recipe arithmetic" of chemistry.

**Three ideas this unit adds.**

1. Coefficients are **mole** ratios, not mass ratios.
2. A **four-step bridge** carries you from mass of A to mass of B.
3. A **whole-reaction mass check** audits your answer.

---

> [!question] Entry Prediction  
> The balanced equation for making water is
>
> $$
> 2\,\text{H}_2(g) + \text{O}_2(g) \rightarrow 2\,\text{H}_2\text{O}(l)
> $$
>
> The coefficients say 2 : 1 : 2. Suppose $4.00\ \text{g}$ of hydrogen gas reacts completely. Using the 2 : 1 ratio of H₂ to O₂, a quick guess is "half as much O₂, so $2.00\ \text{g}$ of O₂." Is that right? If not, roughly how many grams of O₂ are needed, and what should the total mass of water formed be?

> [!check]- Answer & Why  
> $2.00\ \text{g}$ is **wrong**. About $31.7\ \text{g}$ of O₂ is needed, and about $35.7\ \text{g}$ of water forms.
>
> The 2 : 1 ratio counts *molecules* (and therefore moles), not grams. An O₂ molecule is about 16 times heavier than an H₂ molecule, so each O₂ molecule weighs far more than each H₂ molecule. The two reactants therefore weigh about $4.00 : 31.7$, roughly 1 : 8, even though they are used in a 2 : 1 ratio by count. The rest of this unit shows how to get these numbers and why the water mass equals $4.00 + 31.7$.

---

### Conceptual Why + Worked Example

#### Why coefficients count moles, not grams

Think of a sandwich recipe: **2 buns + 1 patty → 1 burger**. The ratio is 2 : 1 by *count*. A bun might weigh $50\ \text{g}$ and a patty $100\ \text{g}$. By *mass* the ratio is $100\ \text{g} : 100\ \text{g}$, or 1 : 1. A count ratio and a mass ratio are different things because the items weigh different amounts.

A chemical equation works the same way. In $2\,\text{H}_2 + \text{O}_2 \rightarrow 2\,\text{H}_2\text{O}$, the coefficients count how many molecules take part: 2 H₂ molecules per 1 O₂ molecule. A mole is just a very large, fixed count ($6.022 \times 10^{23}$ entities). If you scale a recipe by a factor, every ingredient scales by the same factor, so "2 molecules : 1 molecule" becomes "2 mol : 1 mol" or "2 × 10²³ : 1 × 10²³." The ratio of counts never changes when you scale it up. The ratio of masses is different because each species has its own molar mass.

| Species | Coefficient | Moles (from the equation) | Molar mass (g/mol) | Mass for that many moles |
| --- | --- | --- | --- | --- |
| H₂ | 2 | 2 mol | 2.016 | $2 \times 2.016 = 4.032\ \text{g}$ |
| O₂ | 1 | 1 mol | 32.00 | $1 \times 32.00 = 32.00\ \text{g}$ |
| H₂O | 2 | 2 mol | 18.02 | $2 \times 18.02 = 36.04\ \text{g}$ |

The mole ratio is 2 : 1 : 2, but the mass ratio is $4.032 : 32.00 : 36.04$, about 1 : 8 : 9.

#### Mass is still conserved even though the mole total changes

Reactants: $2 + 1 = 3$ mol of molecules. Products: $2$ mol of molecules. The mole total dropped, but the masses are $4.032 + 32.00 = 36.03\ \text{g}$ going in and $36.04\ \text{g}$ coming out (equal within rounding). This is the closed-system mass ledger from Chapter 1 applied to a reaction. Atoms are only rearranged, so atoms of H and O are all still there afterward. Mass belongs to the atoms (almost all of it sits in the nuclei), and atoms are never lost, so the *number of molecules* can change while the *total mass* cannot.

---

#### The four-step bridge

You cannot jump straight from grams of A to grams of B. Grams of different substances are not in the equation's ratio. Moles are. So you convert to moles, switch species using the coefficients, and convert back.

```mermaid
flowchart LR
  A["Step 1: mass of A (g)"] -->|"÷ molar mass of A (g/mol)"| B["Step 2: moles of A"]
  B -->|"× coefficient of B ÷ coefficient of A (mole ratio)"| C["Step 3: moles of B"]
  C -->|"× molar mass of B (g/mol)"| D["Step 4: mass of B (g)"]
```

Only the middle arrow switches from species A to species B. The two outer arrows are the grams ↔ moles conversions you already know.

---

#### Worked example: burning methane

Natural gas is mostly methane, CH₄. It burns completely in oxygen:

$$
\text{CH}_4(g) + 2\,\text{O}_2(g) \rightarrow \text{CO}_2(g) + 2\,\text{H}_2\text{O}(g)
$$

**Question.** If $10.0\ \text{g}$ of CH₄ burns completely, what mass of O₂ is used, and what masses of CO₂ and H₂O form?

**Step 0 — Check the equation is balanced.** Left side: C 1, H 4, O 4. Right side: C 1, H $2 \times 2 = 4$, O $2 + 2 = 4$. Balanced. If the atom tally did not match, every ratio below would be wrong, so this check comes first.

**Step 0.5 — Molar masses (from atom tallies).** Use C = 12.01, H = 1.008, O = 16.00 g/mol.

- CH₄: $12.01 + 4(1.008) = 16.04\ \text{g/mol}$
- O₂: $2(16.00) = 32.00\ \text{g/mol}$
- CO₂: $12.01 + 2(16.00) = 44.01\ \text{g/mol}$
- H₂O: $2(1.008) + 16.00 = 18.02\ \text{g/mol}$

**Step 1 → 2: grams of CH₄ to moles of CH₄.** We divide by the molar mass because molar mass is "grams per one mole," so grams ÷ (g/mol) leaves mol.

$$
10.0\ \text{g CH}_4 \times \frac{1\ \text{mol CH}_4}{16.04\ \text{g CH}_4} = 0.62344\ \text{mol CH}_4
$$

(Extra digits are kept on purpose and rounded once at the end.)

**Step 2 → 3: moles of CH₄ to moles of each other species.** The coefficients are the mole ratio. Write each as a fraction with the *wanted* species on top and the *given* species on the bottom so that "mol CH₄" cancels.

$$
0.62344\ \text{mol CH}_4 \times \frac{2\ \text{mol O}_2}{1\ \text{mol CH}_4} = 1.2469\ \text{mol O}_2
$$

$$
0.62344\ \text{mol CH}_4 \times \frac{1\ \text{mol CO}_2}{1\ \text{mol CH}_4} = 0.62344\ \text{mol CO}_2
$$

$$
0.62344\ \text{mol CH}_4 \times \frac{2\ \text{mol H}_2\text{O}}{1\ \text{mol CH}_4} = 1.2469\ \text{mol H}_2\text{O}
$$

The coefficients 1 and 2 are exact counted numbers, so they never limit significant figures.

**Step 3 → 4: moles back to grams.**

$$
1.2469\ \text{mol O}_2 \times \frac{32.00\ \text{g}}{1\ \text{mol O}_2} = 39.9\ \text{g O}_2
$$

$$
0.62344\ \text{mol CO}_2 \times \frac{44.01\ \text{g}}{1\ \text{mol CO}_2} = 27.4\ \text{g CO}_2
$$

$$
1.2469\ \text{mol H}_2\text{O} \times \frac{18.02\ \text{g}}{1\ \text{mol H}_2\text{O}} = 22.5\ \text{g H}_2\text{O}
$$

Each is rounded to 3 significant figures, matching the 3 in $10.0\ \text{g}$.

**Step 5 — Whole-reaction mass check.** Add up everything that goes in and everything that comes out:

|  | Mass (g) |
| --- | --- |
| Reactants: $10.0 + 39.9$ | **49.9** |
| Products: $27.4 + 22.5$ | **49.9** |

The totals match, so the arithmetic and the balancing are consistent. This check is independent of the calculation: it uses conservation of mass, not molar-mass conversions. It would fail if you used a wrong coefficient, an unbalanced equation, or a wrong molar mass.

**Sanity check on magnitudes.** The mole ratio of CH₄ : O₂ is 1 : 2, but the mass ratio is $10.0 : 39.9$, about 1 : 4. That is what we expect because O₂ (32.00 g/mol) is twice as heavy per mole as CH₄ (16.04 g/mol), so $2 \times 2 = 4$.

---

### Faded Example

Ammonia (NH₃), the raw material for most fertilizers, is made from nitrogen and hydrogen gas:

$$
\text{N}_2(g) + 3\,\text{H}_2(g) \rightarrow 2\,\text{NH}_3(g)
$$

Use N = 14.01, H = 1.008. Molar masses: N₂ = $28.02\ \text{g/mol}$, H₂ = $2.016\ \text{g/mol}$, NH₃ = $17.03\ \text{g/mol}$.

**Question.** If $50.0\ \text{g}$ of N₂ reacts completely, find (a) the mass of NH₃ formed and (b) the mass of H₂ used. Then (c) run the whole-reaction mass check.

**Given (Step 1 → 2, done for you):**

$$
50.0\ \text{g N}_2 \times \frac{1\ \text{mol N}_2}{28.02\ \text{g N}_2} = 1.7844\ \text{mol N}_2
$$

**Your turn.**

- Step 2 → 3 for NH₃: $1.7844\ \text{mol N}_2 \times \dfrac{\boxed{\ \ }\ \text{mol NH}_3}{\boxed{\ \ }\ \text{mol N}_2} = \boxed{\ \ }\ \text{mol NH}_3$
- Step 3 → 4 for NH₃: multiply by the molar mass of NH₃ → $\boxed{\ \ }\ \text{g NH}_3$
- (b) Repeat Steps 2 → 3 → 4 for H₂ → $\boxed{\ \ }\ \text{g H}_2$
- (c) Compare $\text{mass N}_2 + \text{mass H}_2$ with mass NH₃.

> [!question] Faded Example: complete (a), (b), and (c) on paper  
> Fill in every box, write all units so they cancel, and then check your totals against each other.

> [!check]- Answer & Why  
> **(a)** The ratio is $\dfrac{2\ \text{mol NH}_3}{1\ \text{mol N}_2}$ (wanted species on top, given on the bottom).
>
> $$
> 1.7844\ \text{mol N}_2 \times \frac{2\ \text{mol NH}_3}{1\ \text{mol N}_2} = 3.5688\ \text{mol NH}_3
> $$
>
>
>
> $$
> 3.5688\ \text{mol NH}_3 \times \frac{17.03\ \text{g}}{1\ \text{mol NH}_3} = 60.8\ \text{g NH}_3
> $$
>
> **(b)** The ratio is $\dfrac{3\ \text{mol H}_2}{1\ \text{mol N}_2}$.
>
> $$
> 1.7844\ \text{mol N}_2 \times \frac{3\ \text{mol H}_2}{1\ \text{mol N}_2} = 5.3532\ \text{mol H}_2
> $$
>
>
>
> $$
> 5.3532\ \text{mol H}_2 \times \frac{2.016\ \text{g}}{1\ \text{mol H}_2} = 10.8\ \text{g H}_2
> $$
>
> **(c)** Reactants: $50.0 + 10.8 = 60.8\ \text{g}$. Product: $60.8\ \text{g}$. They match.
>
> **Why this works.** Mass drops from 4 mol of gas molecules to 2, yet the grams balance, because the same N and H atoms are present on both sides. Notice that H₂ is "3 parts" by mole but only about one-fifth as much by mass as N₂ ($10.8$ vs $50.0$), because each H₂ is about 14 times lighter than an N₂. If you got about $50.0 \times 3 = 150\ \text{g}$ of H₂ by using the coefficient 3 as a mass multiplier, the mass check would have flagged it immediately: $200\ \text{g}$ in would not equal $60.8\ \text{g}$ out.

---

### Boundary Conditions & Failure Modes

The procedure is only as good as its inputs. Here is when it breaks.

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| **Equation not balanced** | The mole ratio is wrong, so every answer is wrong. | Balance first and verify the atom tally. |
| **Using coefficients as mass ratios** | You skip the molar-mass conversions and get answers off by large factors. | Always go through moles: grams → mol → mol → grams. |
| **Ratio fraction upside down** | The answer is off by the ratio squared. | Put the *wanted* species' coefficient on top, the *given* species' on the bottom. Check that "mol of given" cancels. |
| **Mass given is not pure substance** | $10\ \text{g}$ of a solution contains less than $10\ \text{g}$ of the dissolved substance. | Use only the mass of the actual reacting species. |
| **Reaction does not go all the way** | The numbers describe a reaction that runs to completion. A run that stops partway gives less product than calculated. | This unit assumes complete reaction. Later units treat what happens when it does not. |
| **Amounts of two reactants both given** | This unit tells you the amount of *one* species and treats all others as available as needed. When two amounts are given, you need a new decision rule. | That is the next unit (ch03.it04). Do not guess here. |

**An unbalanced equation shows up in the mass check.** Suppose someone uses the unbalanced $\text{H}_2 + \text{O}_2 \rightarrow \text{H}_2\text{O}$ (1 : 1 : 1) with $4.00\ \text{g}$ H₂. They get $1.984\ \text{mol}$ of each species: $63.5\ \text{g}$ O₂ and $35.7\ \text{g}$ H₂O. Reactants: $4.00 + 63.5 = 67.5\ \text{g}$, but only $35.7\ \text{g}$ of product. About $31.8\ \text{g}$ has vanished, which the closed-system mass ledger forbids. The failed check tells you the equation is the problem.

**One invariance to trust.** If you double every coefficient (e.g., $4\,\text{H}_2 + 2\,\text{O}_2 \rightarrow 4\,\text{H}_2\text{O}$), the mole *ratios* are identical (4 : 2 = 2 : 1) and your final grams are identical. If your answer changes when you scale the equation, you made an error.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> Magnesium burns in oxygen with a bright white flame:
>
> $$
> 2\,\text{Mg}(s) + \text{O}_2(g) \rightarrow 2\,\text{MgO}(s)
> $$
>
> Use Mg = 24.31, O = 16.00. If $6.00\ \text{g}$ of Mg burns completely, find the mass of O₂ used and the mass of MgO formed. Write the four-step bridge with every unit factor, then do the whole-reaction mass check.

> [!check]- Answer & Why  
> Molar masses: Mg = $24.31$, O₂ = $32.00$, MgO = $24.31 + 16.00 = 40.31\ \text{g/mol}$. The equation is balanced (Mg 2 = 2, O 2 = 2).
>
> $$
> 6.00\ \text{g Mg} \times \frac{1\ \text{mol Mg}}{24.31\ \text{g Mg}} = 0.24681\ \text{mol Mg}
> $$
>
>
>
> $$
> 0.24681\ \text{mol Mg} \times \frac{1\ \text{mol O}_2}{2\ \text{mol Mg}} = 0.12341\ \text{mol O}_2 \quad\Rightarrow\quad 0.12341 \times 32.00 = 3.95\ \text{g O}_2
> $$
>
>
>
> $$
> 0.24681\ \text{mol Mg} \times \frac{2\ \text{mol MgO}}{2\ \text{mol Mg}} = 0.24681\ \text{mol MgO} \quad\Rightarrow\quad 0.24681 \times 40.31 = 9.95\ \text{g MgO}
> $$
>
> **Mass check:** $6.00 + 3.95 = 9.95\ \text{g}$ in, and $9.95\ \text{g}$ out. ✔
>
> **Why.** The O₂ ratio is $\frac{1}{2}$ because the equation uses 1 O₂ for every 2 Mg. The MgO ratio is 1 because 2 Mg give 2 MgO. The solid gains mass ($6.00 \to 9.95\ \text{g}$) because oxygen atoms from the gas join the metal, which is the closed-system ledger at work.

> [!question] Transfer Problem (reverse direction)  
> Heating potassium chlorate decomposes it and releases oxygen gas:
>
> $$
> 2\,\text{KClO}_3(s) \rightarrow 2\,\text{KCl}(s) + 3\,\text{O}_2(g)
> $$
>
> Use K = 39.10, Cl = 35.45, O = 16.00. A student wants to collect $4.80\ \text{g}$ of O₂. What mass of KClO₃ must decompose completely, and how much KCl is left behind? Check your totals. Note that here you start from a *product*, not a reactant.

> [!check]- Answer & Why  
> Molar masses: KClO₃ = $39.10 + 35.45 + 3(16.00) = 122.55\ \text{g/mol}$; KCl = $39.10 + 35.45 = 74.55\ \text{g/mol}$; O₂ = $32.00\ \text{g/mol}$. The equation is balanced (K 2 = 2, Cl 2 = 2, O 6 = 6).
>
> $$
> 4.80\ \text{g O}_2 \times \frac{1\ \text{mol O}_2}{32.00\ \text{g O}_2} = 0.1500\ \text{mol O}_2
> $$
>
>
>
> $$
> 0.1500\ \text{mol O}_2 \times \frac{2\ \text{mol KClO}_3}{3\ \text{mol O}_2} = 0.1000\ \text{mol KClO}_3 \quad\Rightarrow\quad 0.1000 \times 122.55 = 12.3\ \text{g KClO}_3
> $$
>
>
>
> $$
> 0.1500\ \text{mol O}_2 \times \frac{2\ \text{mol KCl}}{3\ \text{mol O}_2} = 0.1000\ \text{mol KCl} \quad\Rightarrow\quad 0.1000 \times 74.55 \approx 7.46\ \text{g KCl}
> $$
>
> **Mass check:** products $7.455 + 4.80 = 12.255 \approx 12.3\ \text{g}$, equal to the reactant mass. ✔
>
> **Why.** The bridge runs in any direction. The "given" species is simply the one you start with, and the ratio fraction is always (wanted coefficient) ÷ (given coefficient). Here that gives $\frac{2}{3}$ for KClO₃ because 3 O₂ come from 2 KClO₃. Mass is conserved even though $2$ mol of solid becomes $2$ mol of solid plus $3$ mol of gas: the mole total changed from 2 to 5, but the atoms (and so the grams) did not.

---

### Retention Anchors

**Decision triggers**

- "Balanced equation + one mass, want another mass" → run the four-step bridge: **g → mol → mol → g**.
- Before any math, verify the atom tally balances.
- After the math, add up reactant masses and product masses and compare.

**Invariants (always true)**

- Coefficients give **mole** ratios (and molecule-count ratios), never mass ratios.
- Total mass of reactants = total mass of products for a complete reaction in a closed system, even when the number of moles of gas or molecules changes.
- The mole-ratio fraction is $\dfrac{\text{coefficient of wanted species}}{\text{coefficient of given species}}$, and the "given" unit cancels.
- Coefficients are exact counted numbers. Significant figures come from the measured mass and the molar masses.

**Common error traps**

- ❌ *Coefficient as mass ratio:* "2 H₂ : 1 O₂ means $2\ \text{g}$ : $1\ \text{g}$." No: that is $4.032\ \text{g} : 32.00\ \text{g}$, about 1 : 8.
- ❌ *"Mole count changed, so mass changed."* Mass tracks atoms, not molecule count; atoms are only rearranged.
- ❌ *Skipping the middle arrow:* multiplying grams of A directly by the coefficient ratio.
- ❌ *Inverting the mole ratio:* check that "mol of given" cancels.
- ❌ *Rounding early:* carry extra digits, round once at the end.

**Spiral links.** This unit is the Chapter 1 closed-system mass ledger (ch01.it01) applied to a reaction, powered by the grams ↔ moles bridge from ch02.it02. **Next:** ch03.it04 asks what changes when you are given masses of *two* reactants at once.

## Limiting Reagent and Excess Reactant

## Limiting Reagent and Excess Reactant

### Advance Organizer

**Where you are:** Chapter 3, Balanced Equations and Stoichiometry.

**Refresher:** To go from the mass of substance A to the mass of substance B, convert grams of A to moles of A, use the coefficient ratio to get moles of B, then convert to grams of B.

**The problem now:** Earlier mass-to-mass problems gave you one reactant amount and assumed there was enough of everything else. A real mixture has a fixed amount of *every* reactant. One of them usually runs out first, the reaction then stops, and some of the others is left over.

Two words for this unit:

- **Reagent** is another word for reactant, a starting substance.
- **Consumed** means used up by the reaction.

> [!question] Entry Prediction  
> You mix 10.0 g of H₂ with 40.0 g of O₂, and they react completely: $2\text{H}_2 + \text{O}_2 \rightarrow 2\text{H}_2\text{O}$.
>
> Which reactant runs out first? Write your choice and one reason before opening the answer.

> [!check]- Answer & Why  
> **O₂ runs out first**, even though you have four times more grams of it.
>
> - $10.0\ \text{g H}_2 \div 2.016\ \text{g/mol} = 4.96\ \text{mol H}_2$
> - $40.0\ \text{g O}_2 \div 32.00\ \text{g/mol} = 1.25\ \text{mol O}_2$
>
> The equation needs 2 mol of H₂ for each 1 mol of O₂. So 1.25 mol of O₂ needs only 2.50 mol of H₂, and you have 4.96 mol. Reactions use up *particles in fixed counts*, and an O₂ molecule is about 16 times heavier than an H₂ molecule.

### Concrete-to-Abstract Model

#### Step 1: A countable case

One bicycle needs 2 wheels and 1 frame. You have **8 wheels and 5 frames**.

- The wheels can supply $8 \div 2 = 4$ bicycles.
- The frames can supply $5 \div 1 = 5$ bicycles.

You can build only 4. The wheels run out, and 1 frame is left. There were more wheels than frames, yet wheels set the limit, because each bicycle uses two of them.

#### Step 2: The same logic with molecules

Put 6 H₂ molecules and 2 O₂ molecules in a sealed box.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 300" role="img" aria-label="Particles before and after reaction (svg_diagram)">  
<title>Particles before and after reaction (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="300" fill="`#ffffff`" />  
<g font-family="sans-serif" font-size="14" fill="`#111111`" text-anchor="middle">  
<text x="320" y="22" font-weight="bold">2H₂ + O₂ → 2H₂O (svg_diagram)</text>  
<text x="145" y="52">Before: 6 H₂ and 2 O₂</text>  
<text x="495" y="52">After: 4 H₂O and 2 H₂ left</text>  
<text x="320" y="142" font-size="30">→</text>  
<text x="320" y="288">Small circle = H atom, large circle = O atom</text>  
</g>  
<rect x="15" y="62" width="265" height="200" fill="none" stroke="`#555555`" />  
<rect x="360" y="62" width="265" height="200" fill="none" stroke="`#555555`" />  
<g fill="`#cfe0ff`" stroke="`#24477a`" stroke-width="1.5">  
<circle cx="50" cy="90" r="9" /><circle cx="67" cy="90" r="9" />  
<circle cx="135" cy="90" r="9" /><circle cx="152" cy="90" r="9" />  
<circle cx="220" cy="90" r="9" /><circle cx="237" cy="90" r="9" />  
<circle cx="50" cy="135" r="9" /><circle cx="67" cy="135" r="9" />  
<circle cx="135" cy="135" r="9" /><circle cx="152" cy="135" r="9" />  
<circle cx="220" cy="135" r="9" /><circle cx="237" cy="135" r="9" />  
</g>  
<g fill="`#f4a582`" stroke="`#8f2d18`" stroke-width="1.5">  
<circle cx="70" cy="205" r="15" /><circle cx="97" cy="205" r="15" />  
<circle cx="180" cy="205" r="15" /><circle cx="207" cy="205" r="15" />  
<circle cx="425" cy="95" r="15" /><circle cx="545" cy="95" r="15" />  
<circle cx="425" cy="155" r="15" /><circle cx="545" cy="155" r="15" />  
</g>  
<g fill="`#cfe0ff`" stroke="`#24477a`" stroke-width="1.5">  
<circle cx="409" cy="108" r="9" /><circle cx="441" cy="108" r="9" />  
<circle cx="529" cy="108" r="9" /><circle cx="561" cy="108" r="9" />  
<circle cx="409" cy="168" r="9" /><circle cx="441" cy="168" r="9" />  
<circle cx="529" cy="168" r="9" /><circle cx="561" cy="168" r="9" />  
<circle cx="415" cy="220" r="9" /><circle cx="432" cy="220" r="9" />  
<circle cx="535" cy="220" r="9" /><circle cx="552" cy="220" r="9" />  
</g>  
<rect x="385" y="201" width="200" height="38" fill="none" stroke="`#24477a`" stroke-dasharray="5 4" />  
<text x="485" y="255" font-family="sans-serif" font-size="12" fill="`#111111`" text-anchor="middle">excess H₂</text>  
</svg>

Count the atoms: there are 12 H and 4 O before, and the same after. Nothing is lost. The O₂ allows the equation to happen only twice, so 2 H₂ molecules find no partner.

#### Step 3: The same numbers in moles

A mole is a counted group, so the ratios do not change. Start with 6 mol H₂ and 2 mol O₂.

| Amount (mol) | H₂ | O₂ | H₂O |
| --- | --- | --- | --- |
| Initial | 6 | 2 | 0 |
| Change | −4 | −2 | +4 |
| Final | **2** | **0** | **4** |

#### Step 4: The general rule

- The **limiting reagent** is the reactant that runs out first. It stops the reaction.
- An **excess reactant** is one that still has some left when the reaction stops.

For each reactant, calculate:

$$
\text{rounds} = \frac{\text{moles available}}{\text{its coefficient}}
$$

Here "rounds" means how many times (counted in moles) that reactant could run the equation as written. **The smallest value identifies the limiting reagent.** Then, using that smallest value:

$$
\text{moles of product formed} = \text{rounds} \times \text{product coefficient}
$$

$$
\text{moles of reactant consumed} = \text{rounds} \times \text{reactant coefficient}
$$

$$
\text{excess remaining} = \text{initial} - \text{consumed}
$$

A second method gives the same choice: calculate the product each reactant *could* make if the others never ran out. The reactant giving the **smallest** amount of product is limiting.

### Worked → Faded Practice + Misconception Repair

#### Worked example

10.0 g of Al reacts with 30.0 g of Cl₂:

$$
2\text{Al} + 3\text{Cl}_2 \rightarrow 2\text{AlCl}_3
$$

Find the limiting reagent, the mass of AlCl₃ formed, and the excess left.

**1. Convert each mass to moles.** The equation compares particle counts, so grams cannot be compared directly.

$$
10.0\ \text{g Al} \times \frac{1\ \text{mol Al}}{26.98\ \text{g Al}} = 0.3706\ \text{mol Al}
$$

$$
30.0\ \text{g Cl}_2 \times \frac{1\ \text{mol Cl}_2}{70.90\ \text{g Cl}_2} = 0.4231\ \text{mol Cl}_2
$$

**2. Divide each by its coefficient.** This accounts for how fast each one is used.

- Al: $0.3706 \div 2 = 0.1853$
- Cl₂: $0.4231 \div 3 = 0.1410$ ← smallest, so **Cl₂ is limiting**

**Cross-check by product:** Al could make $0.3706 \times \tfrac{2}{2} = 0.3706$ mol of AlCl₃. Cl₂ could make $0.4231 \times \tfrac{2}{3} = 0.2821$ mol. The smaller value again points to Cl₂.

**3. Find the product from the limiting reagent only.** Once Cl₂ is gone, no more AlCl₃ can form. The molar mass of AlCl₃ is $26.98 + 3(35.45) = 133.33$ g/mol.

$$
0.4231\ \text{mol Cl}_2 \times \frac{2\ \text{mol AlCl}_3}{3\ \text{mol Cl}_2} \times \frac{133.33\ \text{g}}{1\ \text{mol AlCl}_3} = 37.6\ \text{g AlCl}_3
$$

**4. Find how much Al was consumed.** The limiting reagent also decides this.

$$
0.4231\ \text{mol Cl}_2 \times \frac{2\ \text{mol Al}}{3\ \text{mol Cl}_2} = 0.2821\ \text{mol Al} = 7.61\ \text{g Al}
$$

**5. Subtract to find the excess.** Round a leftover to the same decimal place as the starting measurement.

- Moles: $0.3706 - 0.2821 = 0.089$ mol Al
- Grams: $10.0 - 7.61 = 2.4$ g Al

**6. Check total mass.** In a sealed container, mass before must equal mass after, *including the leftover*.

$$
10.0 + 30.0 = 40.0\ \text{g} \qquad 37.6 + 2.4 = 40.0\ \text{g}\ \checkmark
$$

**One-sentence justification:** Cl₂ is limiting because it has the smaller moles ÷ coefficient value (0.141 against 0.185).

#### Faded example

> [!question] Finish the calculation  
> 10.0 g of Mg reacts with 4.00 g of O₂: $2\text{Mg} + \text{O}_2 \rightarrow 2\text{MgO}$
>
> Steps already done:
>
> - $n(\text{Mg}) = 10.0 \div 24.31 = 0.4114$ mol
> - $n(\text{O}_2) = 4.00 \div 32.00 = 0.1250$ mol
>
> Here $n$ means number of moles. Now find: (a) the limiting reagent, (b) the mass of MgO formed, (c) the excess left in moles and grams, and (d) the mass check.

> [!check]- Answer & Why  
> **(a)** Mg: $0.4114 \div 2 = 0.2057$. O₂: $0.1250 \div 1 = 0.1250$. **O₂ is limiting** because its value is smaller.
>
> **(b)** $0.1250 \times 2 = 0.2500$ mol MgO. Its molar mass is $24.31 + 16.00 = 40.31$ g/mol, so the mass is **10.1 g MgO**.
>
> **(c)** Mg consumed is $0.1250 \times 2 = 0.2500$ mol, or $6.08$ g. Mg left is $0.4114 - 0.2500 = $ **0.16 mol**, or $10.0 - 6.08 = $ **3.9 g**. No O₂ is left.
>
> **(d)** Before: $10.0 + 4.00 = 14.0$ g. After: $10.1 + 3.9 = 14.0$ g ✓
>
> **If your total was short by about 3.9 g**, you left out the unreacted Mg. It is still in the container.

#### Misconception repair

**Wrong idea 1: "The reactant with less mass is limiting."**  
In the worked example, Al had *less* mass (10.0 g against 30.0 g) but was in excess. A balanced equation counts particles, and different particles have different masses. You must convert to moles **and** divide by the coefficients. Comparing moles alone is also not enough, as the bicycle wheels showed.

**Wrong idea 2: "Both reactants get used up" or "the leftover is the difference between the starting amounts."**  
Only the limiting reagent is guaranteed to reach zero. The difference $30.0 - 10.0 = 20.0$ g has no chemical meaning, because it subtracts one substance from another. Always subtract **the same substance**: its initial amount minus its consumed amount.

#### When the rule applies

| Situation | What to do |
| --- | --- |
| Reaction goes completely | Use the method above |
| Reaction stops while all reactants remain | The calculated final amounts will not match what is in the container |
| All values of moles ÷ coefficient are equal | All reactants run out together, with no excess |
| The equation is not balanced | Balance it first, or the values are meaningless |
| One gas is freely supplied, such as O₂ from open air | Treat it as excess, unless the problem limits it |

### Exit Check (Production & Transfer)

Close the sections above and work on paper.

> [!question] Explain the cause  
> A container has a limiting reagent A and an excess reactant B. Someone doubles the amount of B only. What happens to the mass of product and to the leftover B? Explain why in two or three sentences.

> [!check]- Answer & Why  
> **The mass of product stays the same, and the leftover B increases by exactly the amount of B you added.**
>
> Product forms only while every reactant is still present. A runs out after the same number of rounds as before, so the extra B has nothing to react with.
>
> **Caution:** this holds because B was already in excess. Adding more A would increase the product, until some other reactant became limiting.

> [!question] New case with three reactants  
> A simplified equation for rusting is:
>
> $$
> 4\text{Fe} + 3\text{O}_2 + 6\text{H}_2\text{O} \rightarrow 4\text{Fe(OH)}_3
> $$
>
> A sealed flask holds 10.0 g Fe, 6.00 g O₂ and 7.00 g H₂O. Assume complete reaction. Molar masses in g/mol: Fe 55.85, O₂ 32.00, H₂O 18.016, Fe(OH)₃ 106.87.
>
> Find the limiting reagent, the mass of Fe(OH)₃ formed, and each excess in moles and grams. Check the total mass and justify your choice in one sentence.

> [!check]- Answer & Why  
> **Moles and rounds**
>
| Reactant | Moles | ÷ coefficient |
| --- | --- | --- |
| Fe | 0.1791 | **0.0448** |
| O₂ | 0.1875 | 0.0625 |
| H₂O | 0.3885 | 0.0648 |
>
> **Justification:** Fe is limiting because it has the smallest moles ÷ coefficient value, even though it has the largest mass.
>
> **Product:** $0.1791 \times \tfrac{4}{4} = 0.1791$ mol, and $0.1791 \times 106.87 = $ **19.1 g Fe(OH)₃**.
>
> **Excess**
>
| Reactant | Consumed (mol) | Left (mol) | Left (g) |
| --- | --- | --- | --- |
| O₂ | $0.1791 \times \tfrac{3}{4} = 0.1343$ | **0.0532** | $6.00 - 4.30 = $ **1.70** |
| H₂O | $0.1791 \times \tfrac{6}{4} = 0.2686$ | **0.120** | $7.00 - 4.84 = $ **2.16** |
>
> **Mass check:** before, $10.0 + 6.00 + 7.00 = 23.0$ g. After, $19.14 + 1.70 + 2.16 = 23.00$ g ✓
>
> **Why three reactants change nothing:** each one gets its own moles ÷ coefficient value, and the single smallest one controls the product *and* the consumption of all the others.

### Retention Anchors

**Core primitives**

- **Limiting reagent:** the reactant that runs out first.
- **Test:** the smallest value of moles ÷ coefficient.
- **Excess remaining:** initial − consumed, for the same substance.

**Causal chain**

Masses → moles of each → divide by coefficients → smallest value → product formed and reactants consumed → subtract for leftovers → check total mass.

**Boundary conditions**

- "Limiting" depends on mole ratios in the balanced equation, not on which mass is smallest.
- Doubling every coefficient halves every "rounds" value, so the same reactant remains limiting and the gram answers do not change.
- The method assumes complete reaction.

## Theoretical, Actual, and Percent Yield

## Theoretical, Actual, and Percent Yield

### Advance Organizer

**Goal.** After this unit you can take a recipe-style chemistry problem and do three things, unaided:

1. Compute the **theoretical yield**, the most product the reaction could possibly make, from the limiting reagent.
2. Compute the **percent yield** from a measured result, or the actual mass implied by a stated percent yield.
3. Explain what a result *below* or *above* 100% tells you.

**You already have these tools.**

- *Limiting reagent (ch03.it04):* the reactant that runs out first, found by comparing moles ÷ coefficient for each reactant. The smallest value is the limiting reagent.
- *Percent and isolating an unknown (ch00.it03):* percent is part ÷ whole × 100, and you can rearrange one formula to solve for whichever quantity is missing.
- *The four-step bridge:* mass A → moles A → moles B → mass B.

**When this procedure applies.** Use it whenever a problem gives starting amounts and then asks "how much product *should* form?" or "how efficient was the experiment?" It assumes **one reaction path to the stated product**. When competing reactions exist, yields below 100% are normal rather than a mistake.

**Three terms, defined now.**

- **Theoretical yield:** the maximum mass of product the balanced equation allows, calculated on paper.
- **Actual yield:** the mass of product you really collected and weighed. It is measured, never calculated from the equation.
- **Percent yield:** how much of the possible product you really got, as a percent.

---

> [!question] Entry Prediction  
> A sandwich recipe is: **2 slices of bread + 1 slice of cheese → 1 sandwich.** You have 10 slices of bread and 3 slices of cheese.
>
> (a) What is the most sandwiches you could possibly make, and which ingredient decides that?  
> (b) You drop one sandwich on the floor and end up with 2 intact sandwiches. What fraction of the possible sandwiches did you get?  
> (c) A friend says, "I made 4 sandwiches from those ingredients." What must be true about that claim?

> [!check]- Answer & Why  
> (a) **3 sandwiches.** Bread alone could make 10 ÷ 2 = 5 sandwiches, but cheese allows only 3 ÷ 1 = 3. The ingredient that allows the *fewest* sandwiches (cheese) is limiting and sets the ceiling. Using the bread count to say "5" would be impossible, because you would run out of cheese first.  
> (b) 2 ÷ 3 = 0.667, so **66.7%**. The "possible" amount is the ceiling from the limiting ingredient, and what you got is the measured result.  
> (c) The claim cannot be correct as stated. Four sandwiches would need 4 cheese slices and you only had 3. Something else must have been added (extra cheese from somewhere, or a miscount). Chemistry has exactly the same logic, and we will see it again below.

---

### Conceptual Why + Worked Example

#### Why the steps work

The sandwich ceiling and the chemical ceiling come from the same fact: **atoms are rearranged, never created** (conservation of mass). Once the limiting reagent is used up, no more product can form, no matter how much of the other reactant is left over. So the theoretical yield must be computed *from the limiting reagent* and from nothing else.

| Sandwich idea | Chemistry idea |
| --- | --- |
| Recipe: 2 bread + 1 cheese → 1 sandwich | Balanced equation: coefficients are **mole** ratios |
| Cheese is the ingredient that runs out | Limiting reagent |
| 3 sandwiches is the ceiling | Theoretical yield |
| 2 sandwiches actually made | Actual yield |
| 2 ÷ 3 × 100 = 66.7% | Percent yield |

The procedure (the steps below are what the worked example follows):

```mermaid
flowchart TD
  A["1. Balanced equation: coefficients are mole ratios"] --> B["2. Convert each reactant: grams to moles"]
  B --> C["3. Divide each reactant's moles by its coefficient"]
  C --> D["Smallest value = limiting reagent"]
  D --> E["4. Moles of limiting reagent to moles of product using the coefficient ratio"]
  E --> F["5. Moles of product to grams = THEORETICAL yield"]
  F --> G["6. Weigh what you really collected = ACTUAL yield"]
  G --> H["7. Percent yield = actual / theoretical x 100"]
```

The key relation, with the same "isolate one unknown" skill you used before:

$$
\%\text{ yield} = \frac{\text{actual yield}}{\text{theoretical yield}} \times 100 \qquad\Longleftrightarrow\qquad \text{actual yield} = \frac{\%\text{ yield}}{100} \times \text{theoretical yield}
$$

#### Worked Example

**Problem.** Magnesium burns in pure oxygen: $2\,\text{Mg(s)} + \text{O}_2\text{(g)} \rightarrow 2\,\text{MgO(s)}$. A student burns **6.00 g Mg** in **8.00 g O₂** and collects **8.60 g MgO**. Find the theoretical yield and the percent yield.

Molar masses: Mg = 24.31 g/mol, O₂ = 32.00 g/mol, MgO = 40.31 g/mol.

**Step 1: The equation is balanced.** Tally: left has 2 Mg and 2 O, right has 2 Mg and 2 O. ✓ The coefficients say 2 mol Mg : 1 mol O₂ : 2 mol MgO.

**Step 2: Grams to moles for each reactant.** We convert because the equation counts particles in moles, not grams.

- Mg: $6.00\ \text{g} \times \dfrac{1\ \text{mol}}{24.31\ \text{g}} = 0.2468\ \text{mol Mg}$
- O₂: $8.00\ \text{g} \times \dfrac{1\ \text{mol}}{32.00\ \text{g}} = 0.2500\ \text{mol O}_2$

**Step 3: Find the limiting reagent.** Divide each by its coefficient, which puts both on a "how many recipe-batches can I make" scale.

- Mg: 0.2468 ÷ 2 = **0.1234** batches
- O₂: 0.2500 ÷ 1 = 0.2500 batches

Mg gives the smaller number, so **Mg is limiting**. O₂ is in excess.

**Step 4: Moles of product from the limiting reagent.** The equation gives 2 mol MgO per 2 mol Mg, so the factor is 2/2 = 1:

$$
0.2468\ \text{mol Mg} \times \frac{2\ \text{mol MgO}}{2\ \text{mol Mg}} = 0.2468\ \text{mol MgO}
$$

**Step 5: Moles to grams.**

$$
0.2468\ \text{mol MgO} \times \frac{40.31\ \text{g}}{1\ \text{mol}} = 9.95\ \text{g MgO} \quad(\textbf{theoretical yield})
$$

**Step 6 and 7: Compare with what was collected.** The actual yield is the measured 8.60 g.

$$
\%\text{ yield} = \frac{8.60\ \text{g}}{9.95\ \text{g}} \times 100 = \mathbf{86.4\%}
$$

We carried extra digits through the steps and rounded once at the end, to three significant figures, matching the data.

**Mass-conservation check.** Mg consumed = 6.00 g. O₂ consumed = $0.1234\ \text{mol} \times 32.00 = 3.95$ g. Total = 9.95 g, which equals the theoretical MgO. ✓ Leftover O₂ = 8.00 − 3.95 = 4.05 g.

---

#### Refuting the two traps

**Trap 1: "Theoretical yield can come from any reactant."** Suppose you started from the O₂ instead:

$$
0.2500\ \text{mol O}_2 \times \frac{2\ \text{mol MgO}}{1\ \text{mol O}_2} \times 40.31\ \text{g/mol} = 20.2\ \text{g MgO}
$$

But you only *started* with 6.00 + 8.00 = 14.00 g of everything combined. Making 20.2 g of product would create mass from nothing. The O₂ route describes a world where Mg never runs out, and in this experiment it does. **The limiting reagent is the only reactant whose count actually caps the product.**

**Trap 2: "A yield above 100% means extra product formed."** Product mass cannot exceed the theoretical yield, because that would need more Mg atoms than were in the crucible. Mass is conserved, so the surplus on the balance did not come from the reaction. If the student had read 10.3 g, the extra 0.35 g is something else sitting in the product: moisture, leftover reactant, or a different compound. A mis-calibrated or unzeroed balance is another candidate.

---

### Why Actual Yield Falls Short

Your 86.4% is typical. The shortfall comes from three families of causes:

| Cause | What happens | Example in this experiment |
| --- | --- | --- |
| **Incomplete reaction** | The reaction stops, or runs only partly, before the limiting reagent is gone | Some Mg in the middle of the ribbon never reaches the oxygen |
| **Side reactions** | Some limiting reagent turns into a *different* product | In air, Mg also reacts with nitrogen, making Mg₃N₂ instead of MgO |
| **Physical losses** | Product is made but not collected | White MgO smoke escapes; powder sticks to the crucible or tongs |

Because each cause removes product and none adds MgO beyond the ceiling, percent yield from one reaction path normally falls between 0% and 100%.

---

### Faded Example

**Problem.** $2\,\text{Na(s)} + \text{Cl}_2\text{(g)} \rightarrow 2\,\text{NaCl(s)}$. A chemist reacts **4.60 g Na** with **10.0 g Cl₂** and collects **10.5 g NaCl**. Molar masses: Na = 22.99, Cl₂ = 70.90, NaCl = 58.44 g/mol.

Steps 1 and 2 are done for you; complete Steps 3 to 7.

1. Balanced? Na: 2 = 2; Cl: 2 = 2. ✓
2. Moles: Na = $4.60 \div 22.99 = 0.2001$ mol; Cl₂ = $10.0 \div 70.90 = $ **____** mol.
3. Moles ÷ coefficient: Na → **____**; Cl₂ → **____**. Limiting reagent: **____**.
4. Moles NaCl from the limiting reagent: **____** mol.
5. Theoretical yield in grams: **____** g.
6. Actual yield: **____** g.
7. Percent yield: **____** %.

> [!question] Faded Example: Fill in Steps 2 (Cl₂ part) through 7  
> Complete the blanks above by hand, with units, before opening the key.

> [!check]- Answer & Why
>
> - Step 2: Cl₂ = 10.0 ÷ 70.90 = **0.1410 mol**.
> - Step 3: Na: 0.2001 ÷ 2 = **0.1000**; Cl₂: 0.1410 ÷ 1 = **0.1410**. **Na is limiting** (smaller value). *Why:* Na would be gone after 0.1000 batches, but Cl₂ could support 0.1410 batches. Cl₂ is the one left over.
> - Step 4: $0.2001\ \text{mol Na} \times \dfrac{2\ \text{mol NaCl}}{2\ \text{mol Na}} = 0.2001$ mol NaCl.
> - Step 5: $0.2001 \times 58.44 = 11.7$ g NaCl (theoretical).
> - Step 6: Actual = 10.5 g (measured, given).
> - Step 7: $\dfrac{10.5}{11.69} \times 100 = 89.8\%$.
>
> *Why this works:* every number in the product calculation traces back to the Na count, since Na is what runs out. Starting from Cl₂ would give $0.1410 \times 2 \times 58.44 = 16.5$ g, more than the 14.6 g of total starting material, which is impossible. Mass check: Na 4.60 g + Cl₂ consumed ($0.1000 \times 70.90 = 7.09$ g) = 11.69 g. ✓

---

### Boundary Conditions & Failure Modes

| Situation | What breaks | What to do |
| --- | --- | --- |
| **Competing reactions** (Mg + N₂ also happens) | Equation gives the ceiling for *one* product; yield is normally below 100% | Compute theoretical yield for the product you named. Don't expect 100% |
| **Impure reactant** (e.g., "90% pure" sample) | Moles you compute are too high | Convert to mass of *pure* substance first, then start the steps |
| **Mixing up the numerator and denominator** | A theoretical-over-actual ratio gives >100% for a normal experiment | Actual (what you got) always goes on top |
| **Using the wrong species for molar mass** | Product mass uses the reactant's molar mass | Last step uses the *product's* molar mass |
| **Treating coefficients as mass ratios** | Wrong by the ratio of molar masses | Convert to moles *before* using coefficients |
| **Percent yield > 100%** | Not extra product | Suspect water or solvent still in the product (not fully dried), leftover reactant, impurities, or a weighing error; dry and reweigh |
| **Reaction that runs partly backwards** | Even a very patient experiment never reaches 100% | Percent yield is still actual ÷ theoretical; the shortfall is a real property of that reaction |

Percent yield also does **not** change which reactant is limiting. That decision is made from the starting amounts before any product is weighed.

---

### Exit Check (Unassisted Problem & Transfer)

**Problem A (unassisted).** $\text{N}_2\text{(g)} + 3\,\text{H}_2\text{(g)} \rightarrow 2\,\text{NH}_3\text{(g)}$. A reactor receives **28.0 g N₂** and **8.00 g H₂**. The process runs at a **72.0% yield**. How many grams of NH₃ are actually collected? Molar masses: N₂ = 28.02, H₂ = 2.016, NH₃ = 17.03 g/mol.

> [!question] Exit Check A: Actual mass from a stated percent yield  
> Work by hand, with units, and check mass conservation on your theoretical yield before opening the key.

> [!check]- Answer & Why  
> **24.5 g NH₃**
>
> - Moles: N₂ = 28.0 ÷ 28.02 = 0.9993 mol; H₂ = 8.00 ÷ 2.016 = 3.968 mol.
> - Moles ÷ coefficient: N₂: 0.9993 ÷ 1 = **0.9993**; H₂: 3.968 ÷ 3 = 1.323. **N₂ is limiting.**
> - Theoretical NH₃: $0.9993 \times \dfrac{2}{1} = 1.9986$ mol; $\times 17.03 = 34.04$ g.
> - Check: 34.04 g ≤ 28.0 + 8.00 = 36.0 g of starting material. ✓
> - Actual = $0.720 \times 34.04 = 24.5$ g.
>
> *Why:* the 72.0% describes losses *relative to the ceiling*, so it multiplies the theoretical yield. Using H₂ as the starting point would give $3.968 \times \tfrac{2}{3} \times 17.03 = 45.1$ g, more than the total mass present, which flags the wrong reactant.

**Problem B (transfer: working backwards, then interpreting an odd result).**  
(i) With the same reaction, same 72.0% yield, and plenty of H₂, how many grams of N₂ must you start with to *collect* 25.0 g NH₃?  
(ii) A different student precipitates a solid and reports **104%** yield. Is this evidence that the reaction made extra product? What is the most likely explanation, and what would you do?

> [!question] Exit Check B: Reverse yield and a >100% result  
> Answer both parts by hand before opening the key.

> [!check]- Answer & Why  
> **(i) 28.6 g N₂.**
>
> - Percent yield means only 72.0% of the ceiling is collected, so the ceiling must be bigger than 25.0 g: theoretical NH₃ = $25.0 \div 0.720 = 34.7$ g.
> - Moles NH₃ = $34.72 \div 17.03 = 2.039$ mol.
> - Moles N₂ = $2.039 \times \tfrac{1}{2} = 1.019$ mol.
> - Mass N₂ = $1.019 \times 28.02 = 28.6$ g.
>
> *Why:* you plan from the *theoretical* amount, because losses are taken out after the reaction. Starting from only 25.0 g NH₃ would leave you short of your target.
>
> **(ii) No, it does not mean extra product formed.** Mass is conserved, so the solid cannot contain more product than the limiting reagent allows. The most likely cause is that the solid is still *wet* (water adds mass) or contains leftover reactant or impurities. The fix is to dry it thoroughly (heat gently, weigh, repeat until the mass stops changing) and re-weigh. A weighing or unit error is the other suspect.

---

### Retention Anchors

**Decision triggers**

- Problem says "how much *should* form" → theoretical yield, computed from the **limiting reagent**.
- Problem gives a measured product mass → percent yield = **actual ÷ theoretical × 100**.
- Problem gives a percent yield and asks for the mass collected → actual = % ÷ 100 × theoretical.
- Problem asks how much reactant to *start with* for a wanted amount → divide the wanted actual yield by the fractional yield to get the theoretical amount, then work backwards.

**Invariants**

- Theoretical yield is a ceiling set by the limiting reagent; it can never be larger than the total starting mass.
- Actual yield is always measured, never derived from the equation.
- Mass is conserved: if a result exceeds the ceiling, the "extra" is not the product you want.

**Common error traps**

- ✗ Starting the product calculation from the *excess* reactant.
- ✗ Putting theoretical on top of the percent-yield fraction.
- ✗ Using reactant molar mass in the final step instead of the product's.
- ✗ Reading 104% as "the reaction made more than possible" instead of "something extra is in the sample."
- ✗ Rounding in the middle of the chain instead of once at the end.

## Chapter 3 Synthesis: Balanced Equations and Stoichiometry

This chapter is one pipeline. A balanced equation (ch03.it01, ch03.it02) gives mole ratios (ch03.it03). Those ratios identify the limiting reagent (ch03.it04), which sets the theoretical yield. A measured product mass then turns that ceiling into a percent yield (ch03.it05). Conservation of mass checks every stage.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
  A["Unbalanced equation with correct formulas"] --> B["Atom ledger: count every element, add net charge row if ions"]
  B --> C{"Does inspection resolve it?"}
  C -->|"yes"| D["Inspection: start with most complex formula, free element last"]
  C -->|"stalls or fractions appear"| E["Algebra: one unknown per species, one equation per element, anchor one coefficient at 1"]
  D --> F["Balanced equation: smallest whole-number coefficients"]
  E --> F
  F --> G["Coefficients are MOLE ratios, never mass ratios"]
  G --> H["Four-step bridge: g to mol, mol to mol, mol to g"]
  H --> I["Mass conserved: total reactant mass equals total product mass"]
  H --> J{"How many reactant amounts are given?"}
  J -->|"one, others assumed plentiful"| M["Theoretical yield from that reactant"]
  J -->|"two or more"| L["Limiting reagent: smallest moles divided by coefficient"]
  L --> M2["Theoretical yield from the LIMITING reagent only"]
  L --> X["Excess left over = initial minus consumed"]
  M --> N["Actual yield: always measured"]
  M2 --> N
  N --> O["Percent yield = actual divided by theoretical times 100"]
  I -.->|"final sanity check"| O
  X -.->|"mass check"| I
```

**How to read the map:** The atom ledger is the arbiter at the top of the chain, and the mass-conservation check is the arbiter at the bottom. Every number in between rests on one fact: the balanced coefficients are exact mole ratios.

### Side-by-Side Discrimination Table

| Confusable pair | Use A when... | Use B when... | Typical failure mode |
| --- | --- | --- | --- |
| **Inspection** vs **Algebra** | **Inspection:** few elements, small formulas, quick ledger passes work | **Algebra:** inspection stalls, fractions such as $\tfrac{7}{2}$ appear, or many species are involved | Forcing inspection until you edit a subscript; or clearing a fraction in only one coefficient |
| **Coefficient** vs **Subscript** | **Coefficient:** changes how *many* of a species there are | **Subscript:** defines *what* the species is, so it never changes while balancing | Changing H₂O to H₂O₂ to "make it balance"; forgetting a subscript outside parentheses multiplies everything inside |
| **Mole ratio** vs **Mass ratio** | **Mole ratio:** coefficients compare counted amounts of particles | **Mass ratio:** comes only from mole ratio × molar masses | Reading "2 H₂ : 1 O₂" as 2 g : 1 g (the real ratio is about 4.032 g : 32.00 g) |
| **Mole count** vs **Mass** | **Mole count:** can change in a reaction (3 mol in, 2 mol out) | **Mass:** is conserved, because atoms are only rearranged | Claiming mass was lost because molecules were lost |
| **Limiting reagent** vs **Smallest mass** | **Limiting reagent:** smallest moles ÷ coefficient | **Smallest mass:** just the lightest sample, which says nothing about which runs out first | Choosing the reactant with the smaller gram value; computing product from the excess reactant |
| **Theoretical** vs **Actual** yield | **Theoretical:** calculated from the limiting reagent, so it is a ceiling | **Actual:** measured in the lab, never derived from the equation | Putting theoretical on top of the percent-yield fraction; treating 104% as "made more than possible" instead of "extra material in the sample" |
| **Consumed** vs **Remaining** | **Consumed:** set by the limiting reagent and the mole ratio | **Remaining:** initial − consumed, for the *same* substance | Reporting consumed mass as leftover mass; skipping the total-mass check |
| **Exact counts** vs **Measured values** | **Exact counts:** coefficients never limit significant figures | **Measured values:** the given masses and molar masses set significant figures | Rounding mid-chain, or rounding to 1 sig fig because a coefficient is "2" |

### Interleaved Practice Set

> [!question] **Problem 1.**  
> Aluminum burns in oxygen to form aluminum oxide: Al + O₂ → Al₂O₃. A sample of $5.40\ \text{g}$ of Al reacts completely with plenty of oxygen.  
> (a) Balance the equation and verify with an atom ledger.  
> (b) Find the mass of Al₂O₃ formed.  
> (c) Show that the total mass is conserved, even though the reaction goes from 7 "particles" to 2 formula units.  
> (Molar masses: Al $26.98$, O $16.00$ g/mol.)

> [!check]- Answer & Why  
> **(a)** Start with the most complex formula, Al₂O₃, at coefficient 1. That fixes Al = 2 and O = 3. Put 2 Al on the left and $\tfrac{3}{2}$ O₂ on the left. A fraction appeared, so multiply *all* coefficients by 2:
>
> $$
> 4\,\text{Al} + 3\,\text{O}_2 \rightarrow 2\,\text{Al}_2\text{O}_3
> $$
>
> Ledger: Al 4 | 4; O 6 | 6. ✓ Formulas are unchanged.
>
> **(b)** Run g → mol → mol → g:
>
> $$
> 5.40\ \text{g Al}\times\frac{1\ \text{mol Al}}{26.98\ \text{g}}\times\frac{2\ \text{mol Al}_2\text{O}_3}{4\ \text{mol Al}}\times\frac{101.96\ \text{g}}{1\ \text{mol Al}_2\text{O}_3}\approx 10.2\ \text{g}
> $$
>
> (Molar mass of Al₂O₃ = $2(26.98)+3(16.00)=101.96$ g/mol.)
>
> **(c)** O₂ consumed: $0.2001\ \text{mol Al}\times\tfrac{3}{4}=0.1501\ \text{mol O}_2\approx 4.80\ \text{g}$. Then $5.40+4.80=10.20\ \text{g}$, which matches the product. Mole counts changed (7 → 2 in coefficient terms), but mass tracks atoms, and the atoms were only rearranged.
>
> **Why:** This blends inspection (with the fraction trigger), the four-step bridge, and the closed-system mass check.

> [!question] **Problem 2.**  
> $4.00\ \text{g}$ of H₂ and $16.0\ \text{g}$ of O₂ are sealed together and react completely to form water: 2 H₂ + O₂ → 2 H₂O.  
> (a) Which reactant is limiting? A classmate says "H₂, because $4.00\ \text{g}$ is not the smallest mass, so O₂ must be," so first say what is wrong with that reasoning.  
> (b) What is the theoretical yield of water?  
> (c) The chemist collects $15.3\ \text{g}$ of water. What is the percent yield?  
> (d) How many grams of the excess reactant remain?  
> (Molar masses: H₂ $2.016$, O₂ $32.00$, H₂O $18.02$ g/mol.)

> [!check]- Answer & Why  
> **(a)** The classmate's rule (smallest mass) is not the test. Convert to moles and divide by coefficients:
>
> - H₂: $4.00/2.016=1.984\ \text{mol}$, and $1.984/2=0.992$
> - O₂: $16.0/32.00=0.500\ \text{mol}$, and $0.500/1=0.500$
>
> The smallest value is O₂'s, so **O₂ is limiting**. It also has the *larger* mass, so the smallest-mass shortcut gives the wrong answer here.
>
> **(b)** Start from the limiting reagent only:
>
> $$
> 0.500\ \text{mol O}_2\times\frac{2\ \text{mol H}_2\text{O}}{1\ \text{mol O}_2}\times 18.02\ \tfrac{\text{g}}{\text{mol}}=18.0\ \text{g H}_2\text{O}
> $$
>
> **(c)** $\dfrac{15.3}{18.02}\times100\approx 84.9\%$ (actual on top, theoretical on the bottom).
>
> **(d)** H₂ consumed: $0.500\times2=1.000\ \text{mol}=2.016\ \text{g}$. Remaining: $4.00-2.02\approx 1.98\ \text{g H}_2$.  
> Mass check on the theoretical run: $16.0+2.02=18.0\ \text{g}$ ✓.
>
> **Why:** The limiting-reagent test must use moles ÷ coefficient. The ceiling comes from the limiting reagent, and percent yield compares a measured value to that ceiling.

> [!question] **Problem 3.**  
> Propane burns: C₃H₈ + O₂ → CO₂ + H₂O.  
> (a) Balance it with algebra (set the coefficient of C₃H₈ to 1).  
> (b) A chemist wants to *collect* $10.0\ \text{g}$ of CO₂ and expects only an $80.0\%$ yield, with plenty of O₂ available. How many grams of propane should be burned?  
> (Molar masses: C₃H₈ $44.10$, CO₂ $44.01$ g/mol.)

> [!check]- Answer & Why  
> **(a)** Let $a\,\text{C}_3\text{H}_8 + b\,\text{O}_2 \rightarrow c\,\text{CO}_2 + d\,\text{H}_2\text{O}$.
>
> - C: $3a=c$
> - H: $8a=2d$
> - O: $2b=2c+d$
>
> With $a=1$: $c=3$, $d=4$, so $2b=6+4=10$ and $b=5$. Each equation gives a one-species-per-element start, and O (appearing in two product species) came last. No fractions arose.
>
> $$
> \text{C}_3\text{H}_8+5\,\text{O}_2\rightarrow 3\,\text{CO}_2+4\,\text{H}_2\text{O}
> $$
>
> Ledger: C 3 | 3; H 8 | 8; O 10 | 10 ✓.
>
> **(b)** The $10.0\ \text{g}$ is an *actual* yield, so work backwards through the yield first:
>
> $$
> \text{theoretical}=\frac{10.0\ \text{g}}{0.800}=12.5\ \text{g CO}_2
> $$
>
> Then the bridge:
>
> $$
> 12.5\ \text{g CO}_2\times\frac{1\ \text{mol}}{44.01\ \text{g}}\times\frac{1\ \text{mol C}_3\text{H}_8}{3\ \text{mol CO}_2}\times\frac{44.10\ \text{g}}{1\ \text{mol}}\approx 4.18\ \text{g C}_3\text{H}_8
> $$
>
> **Why:** Algebra gave the ratio, and the percent-yield "work backwards" trigger says to divide the wanted actual yield by the fractional yield *before* running the mole bridge. Multiplying by $0.800$ instead would make you start with too little propane.

> [!question] **Problem 4.**  
> A student writes the following for burning magnesium:  
> "Mg + O₂ → MgO. To balance, I changed the product to MgO₂, so it's Mg + O₂ → MgO₂. Coefficients 1:1:1, so $6.00\ \text{g}$ of Mg gives $6.00\ \text{g}$ of MgO₂."  
> (a) Identify at least two errors.  
> (b) Correctly balance the reaction and find the theoretical yield of MgO from $6.00\ \text{g}$ of Mg.  
> (c) The student actually collects $10.3\ \text{g}$ of solid product and reports it as "104% yield, so the reaction made more than possible." Evaluate that claim.  
> (Molar masses: Mg $24.31$, O₂ $32.00$, MgO $40.31$ g/mol.)

> [!check]- Answer & Why  
> **(a)** Errors:
>
> 1. **Changed a subscript.** Magnesium oxide is MgO, and rewriting it as MgO₂ describes a different substance.
> 2. **Treated coefficients as a mass ratio.** A 1:1 *mole* ratio would never imply 6.00 g in = 6.00 g out.
> 3. **Skipped the mole step** (g → mol → mol → g).
>
> **(b)** Correct balance: $2\,\text{Mg}+\text{O}_2\rightarrow 2\,\text{MgO}$ (Mg 2 | 2; O 2 | 2 ✓).
>
> $$
> 6.00\ \text{g Mg}\times\frac{1\ \text{mol}}{24.31\ \text{g}}\times\frac{2\ \text{mol MgO}}{2\ \text{mol Mg}}\times\frac{40.31\ \text{g}}{1\ \text{mol}}\approx 9.95\ \text{g MgO}
> $$
>
> Mass check: O₂ consumed $=0.2468\times\tfrac12\times32.00\approx3.95\ \text{g}$, and $6.00+3.95=9.95\ \text{g}$ ✓.
>
> **(c)** $\dfrac{10.3}{9.95}\times100\approx 104\%$. A percent yield above 100% does not mean the reaction broke the ceiling. The theoretical yield is a ceiling set by the limiting reagent, and mass is conserved, so the extra mass is **something other than the product you want** in the sample. Examples are moisture, or other products formed from air. The correct conclusion is "the sample is not pure MgO," not "more than possible formed."
>
> **Why:** This combines the subscript trap, the coefficient-as-mass-ratio trap, and the above-100% interpretation.

### Novel Transfer Challenge

> [!question] **The Airbag Cartridge.**  
> Many airbag inflators work by decomposing solid sodium azide, NaN₃, into solid sodium metal and nitrogen gas, which fills the bag. You have not seen this reaction before, so start from the unbalanced description NaN₃ → Na + N₂.
>
> A designer needs the bag to receive $35.0\ \text{g}$ of N₂ and knows from testing that this cartridge design only delivers **90.0%** of the nitrogen the equation allows.
>
> (a) Balance the equation.  
> (b) How many grams of NaN₃ must the cartridge contain?  
> (c) A prototype cartridge holds only $50.0\ \text{g}$ of NaN₃. How many grams of N₂ will it actually deliver?  
> (d) For the cartridge in (b), the reaction runs to completion in a sealed test chamber. Show that the total mass is unchanged, even though the nitrogen ends up as a gas.  
> (Molar masses: NaN₃ $65.02$, Na $22.99$, N₂ $28.02$ g/mol.)

> [!check]- Answer & Why  
> **(a)** Start with NaN₃ at coefficient 1. Na: 1 and N: 3 on the left. Put 1 Na on the right, and N₂ must supply 3 N atoms, so $\tfrac{3}{2}$ N₂. Clear the fraction by multiplying **all** coefficients by 2:
>
> $$
> 2\,\text{NaN}_3\rightarrow 2\,\text{Na}+3\,\text{N}_2
> $$
>
> Ledger: Na 2 | 2; N 6 | 6 ✓. (This is a single-reactant case, so the "one reactant" ratio chain still applies; there is no limiting-reagent comparison.)
>
> **(b)** The $35.0\ \text{g}$ is the *actual* yield, so convert it to the theoretical yield first:
>
> $$
> \frac{35.0\ \text{g}}{0.900}=38.9\ \text{g N}_2\ \text{(theoretical)}
> $$
>
> Then the bridge:
>
> $$
> 38.9\ \text{g N}_2\times\frac{1\ \text{mol}}{28.02\ \text{g}}\times\frac{2\ \text{mol NaN}_3}{3\ \text{mol N}_2}\times\frac{65.02\ \text{g}}{1\ \text{mol}}\approx 60.2\ \text{g NaN}_3
> $$
>
> **(c)** Run the bridge forward from $50.0\ \text{g}$ to get the theoretical yield, then apply the 90.0% factor:
>
> $$
> 50.0\ \text{g NaN}_3\times\frac{1\ \text{mol}}{65.02\ \text{g}}\times\frac{3\ \text{mol N}_2}{2\ \text{mol NaN}_3}\times 28.02\ \tfrac{\text{g}}{\text{mol}}\approx 32.3\ \text{g N}_2\ \text{(theoretical)}
> $$
>
>
>
> $$
> \text{actual}=0.900\times32.3\ \text{g}\approx 29.1\ \text{g N}_2
> $$
>
> That falls short of the required $35.0\ \text{g}$, so the prototype cartridge is **too small**. This matches (b), which required about $60.2\ \text{g}$.
>
> **(d)** For the full-yield decomposition of $60.2\ \text{g}$ NaN₃: moles NaN₃ $=0.9253\ \text{mol}$, Na formed $=0.9253\times22.99\approx21.3\ \text{g}$, and N₂ formed (theoretical) $=38.9\ \text{g}$. Then $21.3+38.9=60.2\ \text{g}$, equal to the reactant mass. The mole count changed (2 mol of solid → 5 mol of products), and the nitrogen became a gas, but mass is conserved because the same atoms are only rearranged. In a sealed chamber nothing escapes, so the balance reads the same before and after.
>
> **Why:** This needs the balance with a fraction trigger (ch03.it01–it02), the g → mol → mol → g bridge in both directions (ch03.it03), and the "actual to theoretical" backward step plus percent-yield logic (ch03.it05). The mass-conservation check ties it together, and no new rule was needed for an unfamiliar reaction.


# Electron Shells and Orbitals: Quantization and Filling Rules from Electrostatics

## Line Spectra and Energy Levels: The Evidence for Quantization

## Line Spectra and Energy Levels: The Evidence for Quantization

### Advance Organizer

**The problem.** You know an atom has a tiny positive nucleus with negative electrons outside it. That does not yet say **what energies an electron is allowed to have**. Light from glowing gases answers this.

**Where it fits.** Atom parts → counting atoms in moles → **electron energies (you are here)** → how electrons are arranged → periodic trends → bonding.

**What you need first:**

| Prerequisite | One-sentence refresher | Why this unit needs it |
| --- | --- | --- |
| Atom structure | A positive nucleus attracts negative electrons. | The attraction holds the electron. |
| Potential energy | Systems tend toward lower energy, and pulling attracting charges apart takes energy. | Explains "up" and "down" jumps. |
| Waves | $c = \lambda\nu$: speed of light = wavelength × frequency. | Links colour to frequency. |
| The mole | 1 mol = $6.022\times10^{23}$ items. | Scales one atom up to lab amounts. |

**Colour as a number.** Each single colour of light has a wavelength, given in nanometres (1 nm = $10^{-9}$ m). Visible light runs from about 400 nm (violet) through blue, green, yellow and orange to about 700 nm (red). Shorter than this is ultraviolet (UV), and longer is infrared (IR).

**Your learning arc:** colour → wavelength → energy of light → energy levels in an atom. We need energy of light *before* levels, because light is how we measure the levels.

---

> [!question] Entry Prediction  
> A sealed glass tube holds a little hydrogen gas. Electricity makes it glow pinkish. You pass the glow through a prism, a device that spreads light out by wavelength. What will you see?
>
> - **A.** A smooth, unbroken rainbow
> - **B.** A few thin bright lines with darkness between them
> - **C.** One single line
>
> Write your choice and one reason before opening the answer.

> [!check]- Answer & Why  
> **B.** Hydrogen gives a few sharp lines. The pinkish glow is a *mixture* of those few colours, and your eye blends them. If you chose A, you made a very reasonable guess from everyday glowing objects. The rest of this unit shows why separate gas atoms behave differently.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Look at the light (concrete)

A **spectrum** is light spread out by wavelength. **Emission** means light given off. A **continuous spectrum** has every wavelength in a range. A **line spectrum** has only certain sharp wavelengths.

**Figure 1: Continuous spectrum compared with two line spectra (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 265" width="100%" role="img">  
<title>Continuous versus line spectra (svg_diagram)</title>  
<g font-family="sans-serif" font-size="13" fill="currentColor">  
<text x="80" y="18">Hot solid filament: continuous</text>  
<rect x="80" y="25" width="520" height="36" fill="url(#u26rainbow)" />  
<text x="80" y="88">Hydrogen gas: lines</text>  
<rect x="80" y="95" width="520" height="36" fill="`#000000`" />  
<rect x="96" y="95" width="3" height="36" fill="`#9b30ff`" />  
<rect x="138" y="95" width="3" height="36" fill="`#5a4bff`" />  
<rect x="228" y="95" width="3" height="36" fill="`#00d5ff`" />  
<rect x="522" y="95" width="3" height="36" fill="`#ff2a00`" />  
<text x="97" y="146" text-anchor="middle">410</text>  
<text x="140" y="146" text-anchor="middle">434</text>  
<text x="229" y="146" text-anchor="middle">486</text>  
<text x="524" y="146" text-anchor="middle">656</text>  
<text x="80" y="173">Sodium gas: lines</text>  
<rect x="80" y="180" width="520" height="36" fill="`#000000`" />  
<rect x="406" y="180" width="4" height="36" fill="`#ffd000`" />  
<text x="408" y="231" text-anchor="middle">589</text>  
<line x1="80" y1="240" x2="600" y2="240" stroke="currentColor" />  
<text x="80" y="257" text-anchor="middle">400</text>  
<text x="253" y="257" text-anchor="middle">500</text>  
<text x="427" y="257" text-anchor="middle">600</text>  
<text x="600" y="257" text-anchor="middle">700 nm</text>  
</g>  
</svg>

Each element has its own set of lines, so the set works as a **fingerprint**. An **emission line spectrum** identifies which element is glowing.

| Element | Main visible lines used here (nm) |
| --- | --- |
| Hydrogen | 410, 434, 486, 656 |
| Helium | 447, 502, 588, 668 |
| Sodium | 589, 590 (a very close pair) |

> [!question] Checkpoint 1  
> A glowing sample shows lines at 410, 434, 486, 589, 590 and 656 nm. What is in it, and how do you know?

> [!check]- Answer & Why  
> **Hydrogen and sodium.** Four lines match hydrogen's fingerprint and the close pair matches sodium's. In a mixture of separate atoms, each element contributes its own lines. Helium's 588 nm is near sodium's lines, but helium's other lines (447, 502, 668) are missing. Match the *whole set*, not one line.

#### Step 2: Turn colour into energy

Experiments show that light delivers energy in separate packets called **photons**. You can receive one photon or two, but never half of one. The energy of one photon is set by its frequency:

$$
E = h\nu = \frac{hc}{\lambda}
$$

The second form comes from substituting $\nu = c/\lambda$.

| Symbol | Meaning | Value |
| --- | --- | --- |
| $E$ | energy of **one** photon | in joules (J) |
| $h$ | Planck's constant, the fixed link between frequency and energy | $6.626\times10^{-34}$ J·s |
| $c$ | speed of light | $2.998\times10^{8}$ m/s |
| $\nu$ | frequency | in s⁻¹ |
| $\lambda$ | wavelength | in m |

A handy product: $hc = 1.9865\times10^{-25}$ J·m.

Because $\lambda$ is in the denominator, **shorter wavelength means more energy per photon**.

So a sharp line means that the atoms are giving out photons of **one particular energy**.

> [!question] Checkpoint 2  
> Without a calculator, which photon carries more energy, 450 nm or 650 nm? Then calculate both.

> [!check]- Answer & Why  
> **450 nm**, because $E$ is inversely proportional to $\lambda$.
>
> $$
> E_{450} = \frac{1.9865\times10^{-25}}{4.50\times10^{-7}} = 4.41\times10^{-19}\ \text{J}
> $$
>
>
>
> $$
> E_{650} = \frac{1.9865\times10^{-25}}{6.50\times10^{-7}} = 3.06\times10^{-19}\ \text{J}
> $$
>
> If your exponent was far off, check that you converted nm to m.

#### Step 3: Where does that one energy come from? (representational)

Picture a ladder with **unevenly spaced** rungs. You can stand on a rung but not between rungs.

- Each rung is an allowed electron energy, called an **energy level**, numbered $n = 1, 2, 3, \dots$
- $n = 1$ is the lowest, called the **ground state**.
- Any higher level is an **excited state**.
- A jump between levels is a **transition**.

Energy that can take only certain values is called **quantized**.

**Figure 2: Hydrogen energy levels, with heights drawn to scale (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 375" width="100%" role="img">  
<title>Hydrogen energy level ladder (svg_diagram)</title>  
<g font-family="sans-serif" font-size="12" fill="currentColor" stroke="none">  
<line x1="100" y1="30" x2="420" y2="30" stroke="currentColor" stroke-dasharray="5 4" />  
<line x1="100" y1="50" x2="420" y2="50" stroke="currentColor" />  
<line x1="100" y1="66" x2="420" y2="66" stroke="currentColor" />  
<line x1="100" y1="110" x2="420" y2="110" stroke="currentColor" />  
<line x1="100" y1="350" x2="420" y2="350" stroke="currentColor" />  
<text x="20" y="32">n = ∞</text>  
<text x="20" y="52">n = 4</text>  
<text x="20" y="70">n = 3</text>  
<text x="20" y="114">n = 2</text>  
<text x="20" y="354">n = 1</text>  
<text x="432" y="32">0</text>  
<text x="432" y="52">−1.36</text>  
<text x="432" y="70">−2.42</text>  
<text x="432" y="114">−5.45</text>  
<text x="432" y="354">−21.79</text>  
<text x="420" y="372">× 10⁻¹⁹ J</text>  
<line x1="180" y1="110" x2="180" y2="342" stroke="currentColor" stroke-width="2" />  
<polygon points="175,340 185,340 180,350" />  
<text x="192" y="235">2 → 1: 122 nm (UV)</text>  
<line x1="320" y1="66" x2="320" y2="102" stroke="currentColor" stroke-width="2" />  
<polygon points="315,100 325,100 320,110" />  
<text x="332" y="92">3 → 2: 656 nm (red)</text>  
</g>  
</svg>

**Why are the energies negative?** Zero is defined as the electron infinitely far from the nucleus and at rest. An electron held by the nucleus needs energy *added* to get there, so it sits **below** zero. The level energy is the total of the attraction's potential energy and the electron's energy of motion (kinetic energy).

#### Step 4: The invariant rule (abstract)

When an electron drops, the energy it loses leaves as one photon:

$$
E_{\text{photon}} = E_{\text{higher}} - E_{\text{lower}} = \frac{hc}{\lambda}
$$

For hydrogen, Niels Bohr's 1913 model gives each level:

$$
E_n = -\frac{2.179\times10^{-18}\ \text{J}}{n^2}
$$

The first rule is energy conservation and applies to atoms generally. The second is a specific formula with a limited range, covered below.

---

### Worked Example A: The red line of hydrogen

**Task:** For the $3 \to 2$ drop, find the wavelength and the energy per mole of photons.

| Step | Work | Why this step |
| --- | --- | --- |
| 1. Upper level | $E_3 = -2.179\times10^{-18}/9 = -2.4211\times10^{-19}$ J | Find where the electron starts. |
| 2. Lower level | $E_2 = -2.179\times10^{-18}/4 = -5.4475\times10^{-19}$ J | Find where it lands. |
| 3. Gap | $E_3 - E_2 = 3.0264\times10^{-19}$ J | The photon carries exactly what the electron lost. |
| 4. Wavelength | $\lambda = \dfrac{1.9865\times10^{-25}}{3.0264\times10^{-19}} = 6.564\times10^{-7}$ m $= 656.4$ nm | Turn energy into the measurable line position. |
| 5. Per mole | $(3.0264\times10^{-19}\ \text{J})(6.022\times10^{23}\ \text{mol}^{-1}) = 182.2$ kJ/mol | Scale one photon to 1 mol of photons. |
| 6. Sanity check | 656 nm is red | The measured line is 656.3 nm. |

Note the unit change in step 5: divide joules by 1000 to get kilojoules.

### Worked Example B: From a mass of gas to total energy

**Task:** 1.008 mg of H₂ is split into atoms. Assume, to keep the counting simple, that each atom then emits exactly one $3\to2$ photon. How much energy leaves as red light?

**1. Balance the change.** The electricity breaks molecules into atoms:

$$
\text{H}_2(g) \rightarrow 2\,\text{H}(g)
$$

Atom tally: 2 H on the left, 2 H on the right.

**2. Mass → moles of H₂** (1.008 mg = $1.008\times10^{-3}$ g):

$$
1.008\times10^{-3}\ \text{g} \times \frac{1\ \text{mol H}_2}{2.016\ \text{g}} = 5.000\times10^{-4}\ \text{mol H}_2
$$

**3. Coefficients → moles of H atoms:**

$$
5.000\times10^{-4}\ \text{mol H}_2 \times \frac{2\ \text{mol H}}{1\ \text{mol H}_2} = 1.000\times10^{-3}\ \text{mol H}
$$

**4. Atoms → photons → energy** (one photon per atom):

$$
1.000\times10^{-3}\ \text{mol photons} \times 182.2\ \frac{\text{kJ}}{\text{mol}} = 0.1822\ \text{kJ} = 182.2\ \text{J}
$$

This counts only the red light. It does not include the energy used to break the H₂ molecules.

### Faded Example: You finish it

> [!question] Faded Step: the $4 \to 2$ line  
> Fill in each blank.
>
> 1. $E_4 = -2.179\times10^{-18}/\_\_\_ = \_\_\_$ J
> 2. $E_2 = -5.4475\times10^{-19}$ J
> 3. Gap $= \_\_\_$ J
> 4. $\lambda = hc/\text{gap} = \_\_\_$ nm, colour: ___
> 5. Per mole of photons: ___ kJ/mol
> 6. Compared with $3\to2$, the gap is larger, so the wavelength is ___.

> [!check]- Answer & Why
>
> 1. $E_4 = -2.179\times10^{-18}/16 = -1.3619\times10^{-19}$ J
> 2. Gap $= 4.0856\times10^{-19}$ J (higher minus lower)
> 3. $\lambda = 486.2$ nm, blue-green
> 4. $246.0$ kJ/mol
> 5. **Shorter**, because energy and wavelength are inversely related.
>
> A negative gap means you subtracted in the wrong order. If the levels themselves feel unclear, return to Figure 2 before going on.

---

### First-Principles Mechanism & Misconceptions

#### The causal chain

```mermaid
flowchart TD
    A["Energy supplied by electricity or flame"] --> B["Electron moves to a higher level"]
    B --> C["Electron drops to a lower level"]
    C --> D["One photon carries away the energy gap"]
    E["Only certain levels exist"] --> F["Only certain gaps exist"]
    F --> D
    D --> G["Wavelength = hc / gap"]
    G --> H["A sharp line at that wavelength"]
```

The nucleus attracts the electron, so lifting the electron to a higher level costs energy. It can then fall to a lower, more stable level. Energy is conserved, so the difference must go somewhere, and here it leaves as light.

A tube contains a huge number of atoms. Different atoms make different drops at the same moment, so you see several lines at once.

**What this does not yet explain:** *why* only certain levels exist. Bohr set that up as a rule because it reproduced the measurements. The next unit gives the reason.

#### Misconception 1: "Electrons can have any energy"

> [!question] Predict  
> Suppose an electron in an atom *could* have any energy. What would the hydrogen spectrum look like?

> [!check]- Answer & Why  
> **Predict:** Drops of every size would be possible, giving photons of every energy and so a continuous spread.
>
> **Refute:** Hydrogen gas shows sharp lines with darkness between them. No photons at, for example, 550 nm come from hydrogen atoms.
>
> **Repair:** Only certain energies are allowed *inside the atom*, so only certain differences can be emitted. A hot solid does give a continuous spectrum, because its closely packed atoms affect one another and vastly more energy values become available.

#### Misconception 2: "Every downward jump gives the same colour"

> [!question] Predict  
> $2\to1$, $3\to2$ and $4\to3$ are each "one step down". Do they give the same colour?

> [!check]- Answer & Why  
> **No.**
>
| Drop | Gap (J) | Wavelength | Region | kJ/mol |
| --- | --- | --- | --- | --- |
| $2\to1$ | $1.634\times10^{-18}$ | 121.6 nm | UV | 984.1 |
| $3\to2$ | $3.026\times10^{-19}$ | 656.4 nm | red | 182.2 |
| $4\to3$ | $1.059\times10^{-19}$ | 1875 nm | IR | 63.8 |
>
> **Repair:** Colour depends on the **size of the gap**, not the number of steps. The rungs crowd together as $n$ rises. A colour belongs to a *pair* of levels, not to a single level.

#### Boundary conditions: when the model works

| Idea | Where it holds | Where it breaks |
| --- | --- | --- |
| Discrete levels; photon energy = gap | Atoms generally | Levels alone do not tell you which gap formula to use. |
| Sharp line spectrum | Thin gas of separate atoms | Hot solids give continuous light. |
| $E_n$ formula | **One-electron** species: H, He⁺, Li²⁺ | Two or more electrons also repel each other, which the formula ignores. |
| Electron circling on fixed paths | A historical picture only | It is **wrong**, even for hydrogen. Keep Bohr's energies and drop the paths. |

For one-electron species with nuclear charge $Z$ (the atomic number):

$$
E_n = -\frac{(2.179\times10^{-18}\ \text{J})\,Z^2}{n^2}
$$

A larger positive charge attracts the electron more strongly, so the levels lie deeper. In Bohr's calculation the dependence is $Z^2$. For He⁺ ($Z=2$), every gap is 4 times hydrogen's, so its $3\to2$ light is at 164.1 nm, in the UV.

---

### Contrasting Cases

| Case | What happens | Line emission from atoms? | Deciding feature |
| --- | --- | --- | --- |
| Hydrogen tube | Drops between hydrogen's levels | **Yes** | Separate gas atoms |
| Sodium in a flame | Yellow 589 and 590 nm light | **Yes** | Separate atoms with a different set of levels |
| Glowing metal filament (non-example) | Continuous spread | **No** | Atoms packed in a solid |
| H electron going $1\to2$ (non-example) | Energy is taken in | **No** | An upward jump absorbs energy |

> [!question] Checkpoint 3  
> Many hydrogen atoms have electrons excited to $n=4$. How many different emission lines can the sample produce as the electrons return to $n=1$ by all possible routes? List them.

> [!check]- Answer & Why  
> **Six:** $4\to3$, $4\to2$, $4\to1$, $3\to2$, $3\to1$, $2\to1$.  
> Each pair of levels has its own gap. One atom follows only one route, but a large sample follows all of them. Four levels therefore give six lines, so "one level, one colour" cannot be right.

---

### Exit Check (Unassisted Production)

Answer all five on paper before opening any key. You may use the constants above.

> [!question] 1. Mechanism recall  
> In three or four sentences, explain why a heated or electrified gas emits only certain colours.

> [!check]- Answer & Why  
> A complete answer links these: (1) electrons in an atom can have only certain energies; (2) supplied energy raises an electron to a higher level; (3) when it drops, one photon carries away the energy difference; (4) only certain differences exist, so only certain wavelengths $\lambda = hc/\text{gap}$ appear. If you wrote only "because energy is quantized", add the step from **gap** to **photon** to **wavelength**.

> [!question] 2. Discrimination  
> Rank hydrogen's $3\to2$ and $2\to1$ emissions by photon energy, frequency and wavelength. Which can you see?

> [!check]- Answer & Why  
> **Energy:** $2\to1 > 3\to2$. **Frequency:** $2\to1 > 3\to2$. **Wavelength:** $3\to2 > 2\to1$.  
> Only $3\to2$ (656 nm) is visible; $2\to1$ (122 nm) is UV. The $2\to1$ gap is 5.4 times larger. Frequency follows energy, while wavelength runs the opposite way.

> [!question] 3. Novel transfer  
> An **invented** atom has only three levels: $-8.0$, $-5.0$ and $-3.5$ (all $\times10^{-19}$ J). Predict every emission wavelength and say which are visible.

> [!check]- Answer & Why  
> Take each pair, higher minus lower:
>
| Drop | Gap (J) | $\lambda$ | Visible? |
| --- | --- | --- | --- |
| middle → bottom | $3.0\times10^{-19}$ | 662 nm | Yes, red |
| top → bottom | $4.5\times10^{-19}$ | 441 nm | Yes, blue-violet |
| top → middle | $1.5\times10^{-19}$ | 1300 nm | No, IR |
>
> You did not need the hydrogen formula. "Photon energy = gap" works from any set of levels. The level values themselves are not photon energies.

> [!question] 4. Mole-to-mass derivation  
> 5.040 mg of H₂ is split into atoms. Assume each atom emits exactly one $2\to1$ photon. Write the balanced equation and find the total energy emitted, in kJ.

> [!check]- Answer & Why
>
> $$
> \text{H}_2 \rightarrow 2\,\text{H}
> $$
>
>
>
> $$
> \frac{5.040\times10^{-3}\ \text{g}}{2.016\ \text{g/mol}} = 2.500\times10^{-3}\ \text{mol H}_2
> $$
>
>
>
> $$
> 2.500\times10^{-3}\ \text{mol H}_2 \times \frac{2\ \text{mol H}}{1\ \text{mol H}_2} = 5.000\times10^{-3}\ \text{mol H}
> $$
>
>
>
> $$
> 5.000\times10^{-3}\ \text{mol} \times 984.1\ \text{kJ/mol} = 4.921\ \text{kJ}
> $$
>
> If you got half this value, you skipped the 2:1 mole ratio. Each molecule gives **two** atoms.

> [!question] 5. Boundary and spiral link  
> (a) Which of He, He⁺, Li and Li²⁺ can use the $E_n$ formula?  
> (b) Find the Li²⁺ $3\to2$ wavelength.  
> (c) Using charge and potential energy, explain why it is shorter than hydrogen's.

> [!check]- Answer & Why  
> **(a)** Only **He⁺ and Li²⁺**, which have one electron each. Neutral He has 2 and neutral Li has 3.
>
> **(b)** $Z=3$, so the gap is $9 \times 3.0264\times10^{-19} = 2.724\times10^{-18}$ J, giving $\lambda = 72.9$ nm (UV).
>
> **(c)** Lithium's +3 nucleus attracts the single electron more strongly than hydrogen's +1. The levels are deeper and the gaps larger, so each photon has more energy and a shorter wavelength.

**Ready to move on?** You are ready when you can do questions 1, 3 and 4 without looking back. If not, use this repair map:

| Trouble with | Go back to |
| --- | --- |
| Wavelength and energy | Step 2 |
| Which levels to subtract | Figure 2 and Worked Example A |
| Grams to moles to photons | Worked Example B |

---

### Retention Anchors

**Primitives**

- **Line spectrum:** the set of sharp wavelengths that fingerprints an element.
- **Photon:** one packet of light, with $E = h\nu = hc/\lambda$.
- **Energy level:** an allowed electron energy, $n = 1, 2, 3, \dots$
- **Hydrogen levels:** $E_n = -2.179\times10^{-18}\ \text{J}/n^2$

**Causal edges**

- Energy supplied → electron goes up.
- Electron drops → one photon carries away the gap.
- Discrete levels → discrete gaps → discrete lines.
- Bigger gap → higher frequency → shorter wavelength.
- Per photon × $6.022\times10^{23}$ → per mole of photons.

**Refuted misconceptions**

- ✗ "Electrons can have any energy." Sharp lines show that atoms have discrete levels.
- ✗ "All downward jumps give one colour." The gap sets the colour.
- ✗ "Electrons travel on Bohr's circular paths." Only the energy results are kept.

**Open question for the next unit:** why are only certain energies allowed?

## Confinement Makes Quantization: Standing Waves, Orbitals, and n

## Confinement Makes Quantization: Standing Waves, Orbitals, and n

### Advance Organizer

The previous unit showed that hydrogen emits only certain wavelengths, so its electron can have only certain energies. *Quantized* means restricted to separate allowed values. This unit answers **why**, then replaces the picture of an electron circling on a track.

```mermaid
flowchart LR
  A["Nucleus attracts electron (Coulomb)"] --> B["Electron is confined near the nucleus"]
  B --> C["Electron behaves as a wave"]
  C --> D["Only certain standing waves fit"]
  D --> E["Only certain energies (line spectrum)"]
  D --> F["Each allowed state is an orbital: a probability map"]
  E --> G["Label n: energy and size"]
  F --> G
```

**Refresher:** line spectra show that a photon carries exactly the energy gap between two levels. Coulomb's law says opposite charges attract with force $\propto q_1q_2/r^2$.

---

> [!question] Entry Prediction  
> A hydrogen atom is in its lowest-energy state. You record where its electron is 1000 times, using a fresh identical atom each time, and plot all 1000 positions around the nucleus. Which picture appears? Commit to one and write a reason.
>
> - (a) Dots lying on one circle
> - (b) A fuzzy ball, crowded near the nucleus and thinning outward
> - (c) A ball filled evenly, with a sharp edge

> [!check]- Answer & Why  
> **(b).** The electron has no fixed track, which rules out (a). The chance of finding it in a given small volume falls smoothly with distance from the nucleus, which rules out both the even filling and the sharp edge in (c).

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1. Concrete: a clamped string

Stretch a 0.65 m guitar string and clamp both ends. Pluck it. The vibrations that persist are **standing waves**: patterns that oscillate in place instead of travelling along. A point that never moves is a **node**. Both clamped ends *must* be nodes.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 280" role="img" style="max-width:520px;width:100%">  
<title>(svg_diagram) First three standing-wave modes of a clamped string</title>  
<text x="10" y="16" font-size="13" fill="currentColor">(svg_diagram) Allowed modes of a string clamped at both ends</text>  
<g fill="none" stroke="currentColor" stroke-width="2">  
<path d="M100,65 Q250,15 400,65" />  
<path d="M100,65 Q250,115 400,65" stroke-dasharray="5 5" />  
<path d="M100,145 Q175,95 250,145 T400,145" />  
<path d="M100,145 Q175,195 250,145 T400,145" stroke-dasharray="5 5" />  
<path d="M100,225 Q150,180 200,225 T300,225 T400,225" />  
<path d="M100,225 Q150,270 200,225 T300,225 T400,225" stroke-dasharray="5 5" />  
</g>  
<g fill="currentColor">  
<circle cx="100" cy="65" r="5" /><circle cx="400" cy="65" r="5" />  
<circle cx="100" cy="145" r="5" /><circle cx="400" cy="145" r="5" /><circle cx="250" cy="145" r="4" />  
<circle cx="100" cy="225" r="5" /><circle cx="400" cy="225" r="5" /><circle cx="200" cy="225" r="4" /><circle cx="300" cy="225" r="4" />  
</g>  
<g font-size="14" fill="currentColor">  
<text x="30" y="70">k = 1</text><text x="420" y="70">λ = 2L</text>  
<text x="30" y="150">k = 2</text><text x="420" y="150">λ = L</text>  
<text x="30" y="230">k = 3</text><text x="420" y="230">λ = 2L/3</text>  
<text x="100" y="275">Dots are nodes. Solid and dashed curves are the two extremes of the swing.</text>  
</g>  
</svg>

#### Step 2. Representational: count the half-waves

A node-to-node hump is half a wavelength. Both ends must be nodes, so a **whole number** $k$ of half-waves must fit into length $L$:

$$
k\,\frac{\lambda}{2} = L \quad\Longrightarrow\quad \lambda_k = \frac{2L}{k}, \qquad k = 1, 2, 3, \dots
$$

**Worked example.** $L = 0.65$ m and the wave speed on this string is $v = 286$ m/s. The speed relation you used for light, $c = \lambda\nu$, holds here as $v = \lambda\nu$, so $\nu = v/\lambda$.

| Mode $k$ | Why this wavelength | $\lambda_k = 2L/k$ | $\nu_k = v/\lambda_k$ | Interior nodes |
| --- | --- | --- | --- | --- |
| 1 | one half-wave fills $L$ | 1.30 m | 220 Hz | 0 |
| 2 | two half-waves fill $L$ | 0.650 m | 440 Hz | 1 |
| 3 | three half-waves fill $L$ | 0.433 m | 660 Hz | 2 |

No 300 Hz mode exists. It would need $\lambda = 286/300 = 0.953$ m, which puts $2L/\lambda = 1.36$ half-waves on the string, so one end would have to move.

> [!question] Faded Example  
> A 0.50 m clamped string has $v = 200$ m/s. (1) Find $\lambda$ and $\nu$ for $k = 4$. (2) Can a 0.40 m wavelength stand on it? Show the test you used.

> [!check]- Answer & Why
>
> 1. $\lambda_4 = 2(0.50)/4 = 0.25$ m, and $\nu_4 = 200/0.25 = 800$ Hz.
> 2. No. $k = 2L/\lambda = 1.00/0.40 = 2.5$. A non-whole number of half-waves cannot leave both ends as nodes.

#### Step 3. Abstract invariant

> **A wave confined to a region can exist steadily only in certain patterns. Each pattern has its own frequency. Confinement is what produces the discreteness.**

#### Step 4. Transfer to the electron

Experiments show that a beam of electrons passing through a thin crystal makes the alternating strong-and-weak pattern that overlapping waves make. So an electron has wave behaviour. In an atom, the nucleus's attraction keeps that wave close by. The wave is therefore confined, only certain standing patterns are possible, and each has a definite energy.

| String | Hydrogen atom |
| --- | --- |
| Confined by two clamps | Confined by Coulomb attraction (no wall) |
| Wave is in one dimension | Wave fills three dimensions |
| Mode number $k$ | Principal quantum number $n$ |
| Allowed frequencies | Allowed energies |
| Shape of the swing | Orbital |

#### Step 5. What an orbital looks like

An **orbital** is one allowed standing-wave state of an electron in an atom. Its wave does not trace a route. It determines the **probability density**: the chance of finding the electron per unit volume at each place.

The lowest-energy orbital (the *ground state*) is named **1s**. The "1" means $n = 1$; treat the letter as part of the name for now. The picture below shows 40 position snapshots.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 345" role="img" style="max-width:360px;width:100%">  
<title>(svg_diagram) Forty position snapshots of a hydrogen 1s electron</title>  
<circle cx="180" cy="180" r="106" fill="none" stroke="currentColor" stroke-width="1.5" stroke-dasharray="6 5" />  
<g fill="currentColor">  
<circle cx="173" cy="174" r="3" /><circle cx="181" cy="194" r="3" /><circle cx="191" cy="166" r="3" /><circle cx="160" cy="184" r="3" /><circle cx="199" cy="192" r="3" /><circle cx="173" cy="156" r="3" /><circle cx="167" cy="204" r="3" /><circle cx="208" cy="170" r="3" /><circle cx="151" cy="168" r="3" /><circle cx="194" cy="210" r="3" />  
<circle cx="191" cy="146" r="3" /><circle cx="148" cy="199" r="3" /><circle cx="218" cy="188" r="3" /><circle cx="156" cy="146" r="3" /><circle cx="174" cy="222" r="3" /><circle cx="214" cy="151" r="3" /><circle cx="133" cy="178" r="3" /><circle cx="214" cy="214" r="3" /><circle cx="178" cy="130" r="3" /><circle cx="146" cy="220" r="3" />  
<circle cx="234" cy="173" r="3" /><circle cx="133" cy="147" r="3" /><circle cx="193" cy="237" r="3" /><circle cx="211" cy="127" r="3" /><circle cx="119" cy="199" r="3" /><circle cx="240" cy="208" r="3" /><circle cx="154" cy="117" r="3" /><circle cx="156" cy="247" r="3" /><circle cx="246" cy="146" r="3" /><circle cx="105" cy="160" r="3" />  
<circle cx="223" cy="247" r="3" /><circle cx="195" cy="97" r="3" /><circle cx="110" cy="234" r="3" /><circle cx="272" cy="188" r="3" /><circle cx="114" cy="108" r="3" /><circle cx="180" cy="283" r="3" /><circle cx="255" cy="99" r="3" /><circle cx="60" cy="190" r="3" /><circle cx="286" cy="262" r="3" /><circle cx="152" cy="20" r="3" />  
</g>  
<text x="174" y="185" font-size="16" font-weight="bold" fill="currentColor">+</text>  
<text x="10" y="318" font-size="12" fill="currentColor">(svg_diagram) Dot distance from + is to scale; direction is schematic.</text>  
<text x="10" y="336" font-size="12" fill="currentColor">Dashed circle: radius 141 pm, holds 36 of 40 dots (90%).</text>  
</svg>

#### Step 6. Counts versus density

The model predicts these counts for 1000 snapshots, sorted into spherical layers (like onion layers), each 53 pm thick. A ball's volume grows as $r^3$, so the layer volumes are in the ratio $1^3 : (2^3-1^3) : (3^3-2^3) : (4^3-3^3) = 1:7:19:37$.

| Distance from nucleus | Snapshots | Relative volume | Snapshots per unit volume |
| --- | --- | --- | --- |
| 0 to 53 pm | 323 | 1 | 323 |
| 53 to 106 pm | 439 | 7 | 63 |
| 106 to 159 pm | 176 | 19 | 9 |
| 159 to 212 pm | 48 | 37 | 1.3 |
| beyond 212 pm | 14 | (unbounded) | very small |

The density is **highest at the nucleus** and falls steadily. The second layer still collects the most snapshots because it offers seven times as much room. "Where is it densest?" and "At what distance is it most often found?" are different questions. For 1s, the most likely *distance* is 52.9 pm, called the **Bohr radius** $a_0$.

#### Step 7. What n controls

All hydrogen states with the same $n$ form a **shell** and share one energy:

$$
E_n = -\frac{2.18\times10^{-18}\ \text{J}}{n^2}, \qquad n = 1, 2, 3, \dots
$$

Zero energy means the electron is completely separated from the nucleus and at rest. Negative values mean it is bound, and you must supply energy to free it.

Size also grows with $n$. For the family 1s, 2s, 3s, the average distance is $\langle r\rangle = 1.5\,n^2a_0$, where the brackets mean "average over many snapshots".

| $n$ (orbital shown) | $E_n$ (J) | $\langle r\rangle$ (pm) |
| --- | --- | --- |
| 1 (1s) | $-2.18\times10^{-18}$ | 79 |
| 2 (2s) | $-5.45\times10^{-19}$ | 318 |
| 3 (3s) | $-2.42\times10^{-19}$ | 714 |

**Worked example, $n = 1 \to 2$.**

1. Energy: $E_2 = E_1/2^2$, so $\Delta E = E_2 - E_1 = -5.45\times10^{-19} - (-2.18\times10^{-18}) = +1.64\times10^{-18}$ J. The sign is positive because the electron moves, on average, farther from the charge attracting it, which takes energy.
2. Size: $\langle r\rangle$ scales as $n^2$, so it grows by $2^2/1^2 = 4$, from 79 pm to 318 pm.

> [!question] Faded Example  
> For the 4s orbital, find $E_4$ and $\langle r\rangle$. Then state whether the gap from $n=3$ to $n=4$ is larger or smaller than the gap from $n=1$ to $n=2$.

> [!check]- Answer & Why  
> $E_4 = -2.18\times10^{-18}/16 = -1.36\times10^{-19}$ J. $\langle r\rangle = 1.5 \times 16 \times 52.9 \approx 1.27\times10^{3}$ pm.
>
> The 3 to 4 gap is $2.42\times10^{-19} - 1.36\times10^{-19} = 1.06\times10^{-19}$ J, far **smaller** than $1.64\times10^{-18}$ J. Since $1/n^2$ changes less and less at large $n$, the levels crowd together toward zero.

---

### First-Principles Mechanism & Misconceptions

#### Why the electron does not fall into the nucleus

Two effects compete:

- **Potential energy** falls as the electron's cloud is pulled closer to the positive nucleus. This favours shrinking.
- **Energy of motion** (kinetic energy) rises as the cloud shrinks. A smaller space forces a shorter wavelength, and a shorter electron wavelength means more energy of motion. This resists shrinking.

A quantum calculation for a 1s-shaped cloud of size $x$ (in units of 53 pm) gives the values below in units of $2.18\times10^{-18}$ J. The formulas are stated here, not derived.

| Size $x$ | Energy of motion $+1/x^2$ | Potential energy $-2/x$ | Total |
| --- | --- | --- | --- |
| 0.5 | +4.00 | −4.00 | 0.00 |
| **1** | **+1.00** | **−2.00** | **−1.00 (minimum)** |
| 2 | +0.25 | −1.00 | −0.75 |
| 4 | +0.06 | −0.50 | −0.44 |

This is an energy-versus-size curve with a minimum. The position of the minimum sets the atom's size (53 pm scale), and its depth is $E_1$. The nucleus, found by alpha scattering to be tiny, is roughly 100 000 times smaller than this cloud.

#### Misconception 1: "An orbital is the path the electron travels"

> [!question] Predict  
> Someone says the 1s orbital is a circle of radius 53 pm that the electron runs around. If true, what fraction of snapshots would land closer than 27 pm?

> [!check]- Answer & Why  
> **Predicted by the path idea:** 0%, since every point of that circle is 53 pm out.
>
> **Refute:** the orbital model gives about 8% of snapshots inside 27 pm, with others well beyond 100 pm. The snapshots fill a three-dimensional cloud.
>
> **Repair:** an orbital is a *probability map*. The electron has no trajectory, so joining the dots in order would be meaningless. Bohr's circular-orbit model gets hydrogen's energies right and its motion picture wrong. His 53 pm survives only as the most likely distance.

#### Misconception 2: "The 90% surface is the wall of the atom"

> [!question] Predict  
> The 90% sphere for 1s has radius 141 pm. In 1000 snapshots, how many fall outside it? What is at the surface itself?

> [!check]- Answer & Why  
> About **100** fall outside, and nothing physical is at the surface.
>
> **Refute:** the table shows snapshots continuing past 159 pm and 212 pm. Density fades smoothly and has no jump at 141 pm.
>
> **Repair:** 90% is a drawing convention. A 99% sphere would be a different, larger, equally legitimate outline.

#### Where the model holds and where it stops

| Claim | Boundary |
| --- | --- |
| $E_n \propto -1/n^2$ | Hydrogen. Other one-electron ions keep the $1/n^2$ pattern with a different constant. Not valid for atoms with two or more electrons |
| Exact orbital solutions | One-electron atoms only (H, He⁺, Li²⁺). Larger atoms need approximations |
| $\langle r\rangle = 1.5\,n^2a_0$ | Hydrogen 1s, 2s, 3s, …; other orbitals of a shell differ somewhat but size still grows roughly as $n^2$ |
| String analogy | Explains *why* values are discrete. It does not give their spacing |

---

### Contrasting Cases

| Feature | Clamped string | Bound electron in H | **Non-example:** electron freed from the atom |
| --- | --- | --- | --- |
| Confined? | Yes, by clamps | Yes, by attraction | No |
| Allowed values | $\nu_k = k\,\nu_1$ | $E_n = E_1/n^2$ | Any energy above zero |
| Spacing | Equal steps | Steps crowd toward zero | No steps |
| Lesson | Confinement gives whole numbers | Same logic, different spacing | No confinement, no quantization |

| Feature | 1s | 2s |
| --- | --- | --- |
| Energy | Lower (more tightly bound) | Higher |
| Average distance | 79 pm | 318 pm |
| Zero-density surface | None | One sphere at 106 pm (a three-dimensional node) |
| Edge | Fades smoothly | Fades smoothly |

---

### Exit Check (Unassisted Production)

Close the material above. Write every answer before opening its key.

> [!question] 1. Mechanism recall  
> (a) In at most four sentences, explain why a hydrogen electron has only certain energies, using a string. (b) Sketch a 1s probability-density picture. (c) State how energy and average distance change as $n$ increases.

> [!check]- Answer & Why  
> **(a)** A clamped string supports only whole numbers of half-waves, so only certain frequencies. An electron behaves as a wave and is confined by attraction to the nucleus. Only certain standing patterns are therefore possible, each with a definite energy.
>
> **(b)** Required features: nucleus at the centre, dots or shading densest there, smooth fading in all directions, no track and no hard edge. A dashed circle is acceptable only if labelled as a 90% convention.
>
> **(c)** Energy rises toward zero (less negative, as $-1/n^2$). Average distance increases, roughly as $n^2$.

> [!question] 2. Discrimination  
> Mark each true or false and repair the false ones.
>
> - A. A 1s electron is never farther than 141 pm from the nucleus.
> - B. A hydrogen electron can have an energy halfway between $E_1$ and $E_2$ as a steady bound state.
> - C. The 1s density is greatest at the nucleus, yet the most likely distance is 53 pm.
> - D. A 2s electron travels a circle four times larger than a 1s electron.

> [!check]- Answer & Why
>
> - **A, false.** About 10% of snapshots are farther. The 141 pm sphere is a convention.
> - **B, false.** No standing pattern has that energy, just as no string mode has 1.5 half-waves.
> - **C, true.** Density is per unit volume; the likely distance also depends on how much volume exists at that distance.
> - **D, false.** Neither electron has a path. The 2s *average distance* is four times the 1s value.

> [!question] 3. Novel transfer  
> Some dye molecules have electrons free to spread along a chain of atoms, roughly like a wave on a string of length $L$. The chain is made longer. Predict whether the light the dye absorbs shifts to longer or shorter wavelength. Justify the full causal chain.

> [!check]- Answer & Why  
> **Longer wavelength.** Larger $L$ allows longer electron wavelengths ($\lambda_k = 2L/k$). Longer electron waves mean less energy of motion, so the levels and the gaps between them shrink. The absorbed photon matches a gap, and from $E = hc/\lambda$, a smaller $E$ means a larger $\lambda$ for the *light*.
>
> Keep the two wavelengths separate: one belongs to the electron, one to the photon. The string picture is a simplified model that gives the direction of the shift, not precise colours.

> [!question] 4. Spiral link: waves, atoms, and moles  
> Start with 1.00 g of H₂ gas. All of it is split into H atoms, $\text{H}_2(g) \rightarrow 2\,\text{H}(g)$, with every atom in $n = 1$. By hand:
>
> - (a) Find the wavelength of light that raises one atom from $n=1$ to $n=2$.
> - (b) Find the total energy, in kJ, needed to raise *every* atom to $n = 2$ (excitation only, not bond breaking). Use $M(\text{H}_2) = 2.016$ g/mol, $h = 6.626\times10^{-34}$ J·s, $c = 2.998\times10^8$ m/s.

> [!check]- Answer & Why  
> **(a)** $\Delta E = 2.18\times10^{-18}\,(1 - \tfrac14) = 1.635\times10^{-18}$ J.
>
> $\nu = \Delta E/h = 2.47\times10^{15}$ Hz, and $\lambda = c/\nu = 1.21\times10^{-7}$ m, about 121 nm (ultraviolet).
>
> **(b)** The coefficient 2 is the mole ratio of H to H₂:
>
> $$
> 1.00\ \text{g H}_2 \times \frac{1\ \text{mol H}_2}{2.016\ \text{g}} \times \frac{2\ \text{mol H}}{1\ \text{mol H}_2} = 0.992\ \text{mol H}
> $$
>
>
>
> $$
> 0.992\ \text{mol} \times 6.022\times10^{23}\ \tfrac{\text{atoms}}{\text{mol}} \times 1.635\times10^{-18}\ \tfrac{\text{J}}{\text{atom}} = 9.77\times10^{5}\ \text{J} = 977\ \text{kJ}
> $$
>
> Mass check: $0.992\ \text{mol} \times 1.008\ \text{g/mol} = 1.00$ g of H, so mass is conserved.

---

### Retention Anchors

**Primitives**

- Standing wave: an allowed pattern of a confined wave; node: a place of zero amplitude.
- String: $\lambda_k = 2L/k$.
- Orbital: an allowed electron state, pictured as a probability-density map.
- Hydrogen: $E_n = -2.18\times10^{-18}\,\text{J}/n^2$; size grows roughly as $n^2$; $a_0 = 52.9$ pm.

**Causal edges**

- Confinement → only certain wave patterns → only certain energies → line spectra.
- Smaller cloud → lower potential energy but higher energy of motion → the balance sets atomic size.
- Higher $n$ → farther on average → weaker attraction → energy closer to zero.

**Refuted**

- ✗ Orbital = path. ✓ Orbital = where the electron is likely to be found.
- ✗ 90% surface = wall. ✓ It is a chosen outline on a smoothly fading cloud.
- ✗ String levels spacing = atom level spacing. ✓ Only the reason for discreteness carries over.

**Open thread for the next unit:** hydrogen's $n = 2$ energy is one value. How many *different* standing patterns share it?

## Subshells and Orbitals: l, mₗ, mₛ and the 2n² Capacity

## Subshells and Orbitals: l, mₗ, mₛ and the 2n² Capacity

### Advance Organizer

**Where you are:** Chapter 4 explains how electrons are arranged in atoms. That arrangement later helps you predict bonding and molecular shape.

**Refresher:** An electron held by the nucleus's attraction can exist only in certain standing-wave patterns called **orbitals** (maps of where the electron is likely to be found), and the whole number $n = 1, 2, 3, \dots$ sets their size and energy level.

**The problem to solve:** The shells with $n = 1, 2, 3, 4$ can hold at most **2, 8, 18, 32** electrons. A single number $n$ does not say where those capacities come from. You need to know how many different orbitals each shell contains and what they look like.

> [!question] Entry Prediction  
> The $n = 1$ shell has one round orbital and holds at most 2 electrons. The $n = 2$ shell holds at most 8.
>
> Predict how many orbitals the $n = 2$ shell has. Do they all have the same shape? Write down a number and a reason before opening the answer.

> [!check]- Answer & Why  
> **Four orbitals, in two shapes.** One is round, and three have two lobes each, pointing along three perpendicular directions.
>
> **Why:** If each orbital holds at most 2 electrons, then 8 electrons need $8 \div 2 = 4$ orbitals. A wave in three-dimensional space can form more than one pattern at the same $n$. The rest of this unit shows how to count them.

---

### Concrete-to-Abstract Model

#### Concrete: patterns on a drum

A guitar string's standing waves can be numbered with one whole number. A drum skin is wider than a line, so it has more kinds of pattern. A **node** is a place that stays still while the rest vibrates.

- In one pattern, the whole skin moves up and down together. It looks round.
- In another, the left half rises while the right half falls. A straight node line runs across the middle.
- That node line can instead run at right angles, giving a second pattern with the **same shape in a different direction**.

So a pattern needs a label for its **shape** and another for its **direction**. An atom's waves fill three dimensions, where a two-lobed pattern has three independent directions. (The drum is only an analogy; an electron is not a vibrating skin.)

#### Representational: the outlines

Each outline below encloses most (say 90%) of the probability of finding the electron. The dot is the nucleus. The x-axis points right, y points up, and z points out of the page toward you.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 210" width="100%" role="img" aria-label="s and p orbital outlines (svg_diagram)">  
<title>s and p orbital outlines (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="1" opacity="0.5">  
<line x1="20" y1="100" x2="140" y2="100" /><line x1="80" y1="40" x2="80" y2="160" />  
<line x1="180" y1="100" x2="300" y2="100" />  
<line x1="400" y1="30" x2="400" y2="170" />  
<line x1="500" y1="100" x2="620" y2="100" /><line x1="560" y1="40" x2="560" y2="160" /><line x1="518" y1="142" x2="602" y2="58" />  
</g>  
<g fill="currentColor" fill-opacity="0.18" stroke="currentColor" stroke-width="1.5">  
<circle cx="80" cy="100" r="40" />  
<ellipse cx="210" cy="100" rx="30" ry="18" /><ellipse cx="270" cy="100" rx="30" ry="18" />  
<ellipse cx="400" cy="70" rx="18" ry="30" /><ellipse cx="400" cy="130" rx="18" ry="30" />  
<ellipse cx="581" cy="79" rx="30" ry="18" transform="rotate(-45 581 79)" /><ellipse cx="539" cy="121" rx="30" ry="18" transform="rotate(-45 539 121)" />  
</g>  
<g stroke="currentColor" stroke-width="2" stroke-dasharray="5 4">  
<line x1="240" y1="45" x2="240" y2="155" /><line x1="345" y1="100" x2="455" y2="100" />  
</g>  
<g fill="currentColor">  
<circle cx="80" cy="100" r="3" /><circle cx="240" cy="100" r="3" /><circle cx="400" cy="100" r="3" /><circle cx="560" cy="100" r="3" />  
</g>  
<g fill="currentColor" font-size="13" text-anchor="middle">  
<text x="143" y="95">x</text><text x="90" y="42">y</text><text x="303" y="95">x</text><text x="240" y="38">y</text><text x="458" y="95">x</text><text x="400" y="24">y</text><text x="512" y="155">z</text>  
<text x="80" y="195">s: sphere</text><text x="240" y="195">p_x</text><text x="400" y="195">p_y</text><text x="560" y="195">p_z</text>  
</g>  
</svg>

Dashed lines show a **nodal plane** seen edge-on: a flat surface through the nucleus where the probability is zero. For $p_z$, that plane is the page itself.

#### Abstract: four labels

A **quantum number** is a label that can take only certain values. The allowed values below come from the mathematical equation for electron waves. Take them as given here.

| Label | Name | Allowed values | What it tells you |
| --- | --- | --- | --- |
| $n$ | principal | $1, 2, 3, \dots$ | shell: size and energy level |
| $l$ | subshell | $0$ to $n-1$ | shape |
| $m_l$ | magnetic | $-l$ to $+l$, whole steps | which orientation-type within that shape |
| $m_s$ | spin | $+\tfrac12$ or $-\tfrac12$ | which of two spin states |

A **shell** is all orbitals with the same $n$. A **subshell** is all orbitals with the same $n$ **and** the same $l$.

| $l$ | 0 | 1 | 2 | 3 |
| --- | --- | --- | --- | --- |
| Letter | s | p | d | f |
| Shape | sphere | two lobes | mostly four lobes | more complex |
| Orbitals ($2l+1$) | 1 | 3 | 5 | 7 |

The letters continue g, h, … for larger $l$. A name such as **2p** means $n = 2$, $l = 1$. The value of $l$ also equals the number of nodal surfaces passing through the nucleus: none for s, one for p, two for d.

**Why $2l+1$?** Counting from $-l$ to $+l$ gives $l$ negative values, $l$ positive values, and zero.

The name "magnetic" comes from the fact that a magnetic field can separate the energies of different $m_l$ values.

#### The structure for n = 2

```mermaid
flowchart TD
  N["Shell n = 2"] --> S["l = 0 : subshell 2s"]
  N --> P["l = 1 : subshell 2p"]
  S --> S0["orbital mₗ = 0"]
  P --> P1["orbital mₗ = −1"]
  P --> P2["orbital mₗ = 0"]
  P --> P3["orbital mₗ = +1"]
  S0 --> A["mₛ = +½ or −½"]
  P1 --> B["mₛ = +½ or −½"]
  P2 --> C["mₛ = +½ or −½"]
  P3 --> D["mₛ = +½ or −½"]
```

**Capacity rule (given):** one orbital holds at most **2 electrons**, one with each value of $m_s$. The deeper reason comes later.

#### The invariant

A shell has one subshell for each $l$ from 0 to $n-1$, so its orbital count is a sum of the first $n$ odd numbers:

$$
1 + 3 + 5 + \dots + (2n-1) = n^2
$$

These numbers are evenly spaced, so their average is $\dfrac{\text{first} + \text{last}}{2} = \dfrac{1 + (2n-1)}{2} = n$. There are $n$ of them, so the total is $n \times n = n^2$.

With two spin states per orbital:

$$
\text{maximum electrons in shell } n = 2n^2
$$

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: everything in n = 3

**Step 1: List the allowed $l$.** $l$ runs from 0 to $n-1 = 2$, so $l = 0, 1, 2$.  
*Why first:* $l$ decides which $m_l$ values are allowed.

**Step 2: For each $l$, list $m_l$ from $-l$ to $+l$.**

| Subshell | $(l, m_l)$ pairs | Orbitals |
| --- | --- | --- |
| 3s | (0, 0) | 1 |
| 3p | (1, −1), (1, 0), (1, +1) | 3 |
| 3d | (2, −2), (2, −1), (2, 0), (2, +1), (2, +2) | 5 |

*Why:* each allowed pair is one distinct orbital.

**Step 3: Add the orbitals.** $1 + 3 + 5 = 9 = 3^2$.

**Step 4: Multiply by the two spin states.** $9 \times 2 = 18$ electrons at most.  
*Why:* each orbital offers one place for $+\tfrac12$ and one for $-\tfrac12$. The result matches the known capacity of 18.

> [!question] Faded step 1: finish n = 4  
> Given: $l = 0, 1, 2, 3$, and the s, p and d subshells contain 1, 3 and 5 orbitals.
>
> List the $m_l$ values for 4f. Then find the total orbitals and the maximum electrons.

> [!check]- Answer & Why  
> **4f:** $m_l = -3, -2, -1, 0, +1, +2, +3$, which is 7 orbitals.  
> **Total:** $1 + 3 + 5 + 7 = 16 = 4^2$ orbitals and $2 \times 16 = 32$ electrons.
>
> **Why:** $l = 3$ is allowed because $3 \le n - 1$. Its $m_l$ values run in whole steps from $-3$ to $+3$. The total matches the known capacity of 32.

> [!question] Faded step 2: allowed or impossible?  
> Each set is written $(n, l, m_l, m_s)$. Judge each one and name any rule it breaks.
>
> 1. $(3, 2, -2, +\tfrac12)$
> 2. $(2, 2, 0, -\tfrac12)$
> 3. $(4, 1, 2, +\tfrac12)$
> 4. $(1, 0, 0, 0)$

> [!check]- Answer & Why
>
> 1. **Allowed** (a 3d orbital): $2 \le 3-1$, and $-2$ lies between $-2$ and $+2$.
> 2. **Impossible:** for $n = 2$, $l$ can only be 0 or 1. There is no "2d".
> 3. **Impossible:** for $l = 1$, $m_l$ can only be $-1, 0, +1$.
> 4. **Impossible:** $m_s$ must be $+\tfrac12$ or $-\tfrac12$. It is never 0.
>
> **Why this order works:** check $n$, then $l$ against $n$, then $m_l$ against $l$, then $m_s$. Each limit depends on the label before it, except $m_s$, which always has the same two values.

#### Drawing an orbital

**Worked sketch of $p_x$:**

1. Draw the axes and mark the nucleus, because every shape is positioned around it.
2. Mark the y–z plane as nodal, because $l = 1$ means one nodal surface through the nucleus.
3. Draw two equal lobes along $+x$ and $-x$, pinching to the nucleus.

> [!question] Faded sketch  
> Step 1 is done: you have axes and a nucleus. On paper, sketch $p_y$. State its nodal plane and the direction of its lobes.

> [!check]- Answer & Why  
> The nodal plane is **x–z**. Two equal lobes lie along $+y$ and $-y$.
>
> **Why:** the subscript names the axis the lobes follow. The nodal plane contains the other two axes. Both lobes together are **one** orbital, so together they hold at most 2 electrons (not 2 per lobe).

**A caution about labels:** $p_x, p_y, p_z$ and $m_l = -1, 0, +1$ are two ways of describing three orbitals. They do **not** pair off one by one. $p_z$ corresponds to $m_l = 0$, while $p_x$ and $p_y$ are each mixtures of $-1$ and $+1$.

#### Misconception 1: "Spin means the electron is literally rotating"

**Test case:** In the Stern–Gerlach experiment, a beam of silver atoms passes through an uneven magnetic field. The magnetic behaviour of each atom here comes from the spin of one electron.

- A tiny spinning magnet, tilted at random, could be deflected by any amount in a range. You would expect a **continuous smear**.
- The experiment shows **two separate bands**.

**Repair:** Spin is a built-in property of the electron, like its charge, and a measurement of it along a chosen direction gives only two results. Experiments have found no size for the electron, so there is no known surface to rotate. "Spin up" and "spin down" are names for the two values, not directions of turning.

#### Misconception 2: "All subshells in a shell have the same energy"

This is true for a **one-electron** atom such as hydrogen (ignoring very tiny effects). There, 2s and 2p have the same energy.

**Test case:** Lithium has three electrons. It gives off red light of wavelength 670.8 nm when an electron drops from **2p to 2s**. Using $E = hc/\lambda$:

$$
E = \frac{(6.626 \times 10^{-34}\ \text{J·s})(2.998 \times 10^{8}\ \text{m/s})}{670.8 \times 10^{-9}\ \text{m}} = 2.961 \times 10^{-19}\ \text{J}
$$

A photon's energy equals the gap between two levels. The gap is not zero, so 2s and 2p differ in lithium.

**Repair:** With more than one electron, each electron is attracted by the nucleus **and** repelled by the other electrons. Its potential energy then depends on how its cloud is arranged relative to theirs, and different shapes are arranged differently. The next unit works out which subshell ends up lower and why.

The three 2p orbitals still match each other in an isolated atom with no external magnetic field: space has no preferred direction, so turning a p orbital to point another way cannot by itself change its energy.

---

### Exit Check (Production & Transfer)

Close your notes. Write every answer by hand.

> [!question] 1. Explain the cause  
> A classmate says, "Just memorise 2, 8, 18, 32." Explain how these numbers are built from the allowed labels. Then explain why 2s and 2p match in hydrogen but not in lithium.

> [!check]- Answer & Why  
> **Capacity:** $n$ permits $l = 0$ to $n-1$. Each $l$ gives $2l+1$ orbitals. These add to $n^2$. Each orbital takes at most 2 electrons (the two $m_s$ values), giving $2n^2$: 2, 8, 18, 32.
>
> **Energy:** Hydrogen has only the attraction between one electron and the nucleus, and for that case the energy depends on $n$ alone. Lithium also has repulsion between electrons, which affects differently shaped clouds differently. Its 670.8 nm light shows that 2p and 2s are separated.

> [!question] 2. Apply it to new cases  
> **(a)** For $n = 5$, list the subshells, the orbitals in each, the total orbitals and the maximum electrons.  
> **(b)** A certain subshell holds at most 14 electrons. Find $l$ and the smallest $n$ that has this subshell.  
> **(c)** From memory, sketch an s orbital and a $p_z$ orbital with labelled axes.

> [!check]- Answer & Why  
> **(a)** 5s (1), 5p (3), 5d (5), 5f (7), 5g (9). Total $25 = 5^2$ orbitals and $50$ electrons. $l$ reaches $n - 1 = 4$, which is why a g subshell appears. This is a count of available places; it does not say any atom fills them all.
>
> **(b)** $14 \div 2 = 7$ orbitals. From $2l + 1 = 7$, $l = 3$ (f). Since $l \le n-1$, the smallest $n$ is **4**.
>
> **(c)** s: a sphere centred on the nucleus. $p_z$: two equal lobes along $+z$ and $-z$, with the x–y plane nodal. The s shape has no preferred direction ($l = 0$, one orientation). The p shape does.

> [!question] 3. Balanced mole-to-mass transfer  
> Molten lithium chloride is split by electric current: $\text{LiCl(l)} \rightarrow \text{Li(l)} + \text{Cl}_2\text{(g)}$ (not yet balanced). Start with 4.24 g of LiCl and assume complete reaction. Molar masses in g/mol: Li 6.94, Cl 35.45.
>
> **(a)** Balance the equation and find the masses of Li and Cl₂. Check conservation of mass.  
> **(b)** Suppose every Li atom produced later emits one 670.8 nm photon ($2.961 \times 10^{-19}$ J). Find the total energy in kJ.

> [!check]- Answer & Why  
> **(a)** $2\text{LiCl(l)} \rightarrow 2\text{Li(l)} + \text{Cl}_2\text{(g)}$
>
> $$
> 4.24\ \text{g LiCl} \times \frac{1\ \text{mol LiCl}}{42.39\ \text{g LiCl}} = 0.1000\ \text{mol LiCl}
> $$
>
>
>
> $$
> 0.1000\ \text{mol LiCl} \times \frac{2\ \text{mol Li}}{2\ \text{mol LiCl}} \times \frac{6.94\ \text{g Li}}{1\ \text{mol Li}} = 0.694\ \text{g Li}
> $$
>
>
>
> $$
> 0.1000\ \text{mol LiCl} \times \frac{1\ \text{mol Cl}_2}{2\ \text{mol LiCl}} \times \frac{70.90\ \text{g Cl}_2}{1\ \text{mol Cl}_2} = 3.55\ \text{g Cl}_2
> $$
>
> Check: $0.694 + 3.55 = 4.24$ g.
>
> **(b)**
>
> $$
> 0.1000\ \text{mol Li} \times \frac{6.022 \times 10^{23}\ \text{atoms}}{1\ \text{mol}} \times \frac{2.961 \times 10^{-19}\ \text{J}}{1\ \text{atom}} \times \frac{1\ \text{kJ}}{1000\ \text{J}} = 17.8\ \text{kJ}
> $$
>
> **Why:** the coefficients convert moles to moles, never grams to grams. The photon energy is for **one atom**, so you need the number of atoms, not the mass number or the number of electrons.

---

### Retention Anchors

**Core primitives**

- $n$: shell. $l = 0$ to $n-1$: shape (s, p, d, f, …).
- $m_l = -l$ to $+l$: $2l+1$ orbitals in a subshell.
- $m_s = \pm\tfrac12$: two spin states, so at most 2 electrons per orbital.

**Causal edges**

- Allowed $l$ and $m_l$ values → $n^2$ orbitals in a shell.
- $n^2$ orbitals × 2 spin states → $2n^2$ maximum electrons.
- One electron only → subshells of a shell share one energy.
- Added electron–electron repulsion → subshells of different shape differ in energy.

**Boundary conditions**

- The allowed-value rules are taken from the wave equation, not derived here.
- $2n^2$ is a maximum capacity, not the order in which electrons occupy orbitals.
- An outline is a probability boundary, not a hard wall or a path. A 2s orbital also has an inner spherical node that the simple outline hides.
- Spin is not literal rotation.
- $p_x$ and $p_y$ do not each correspond to a single $m_l$ value.

## Many-Electron Atoms: Shielding, Penetration, and Effective Nuclear Charge

## Many-Electron Atoms: Shielding, Penetration, and Effective Nuclear Charge

### Advance Organizer

**Where this fits.** The last unit gave each electron an address: a shell $n$, a subshell $l$ (s, p, d, f), an orbital $m_\ell$, and a spin $m_s$. We have not yet said which addresses have *lower energy*. For hydrogen, which has a single electron, the answer is simple: energy depends only on $n$. For atoms with two or more electrons, subshells within one shell split apart in energy. This unit explains why, using only Coulomb's law. The next unit uses the resulting energy ordering to decide where each electron sits.

**The problem it solves.** Why is 2s below 2p in lithium, and why is 4s below 3d in potassium?

**Quick refreshers.**

- *Coulomb's law (ch00.it06):* like charges repel and unlike attract, and the force is proportional to $q_1q_2/r^2$.
- *Subshells (ch04.it03):* shell $n$ holds up to $2n^2$ electrons, and each subshell $l$ has $2l+1$ orbitals, each holding two spins.

**Three new terms, pre-trained.**

- **Shielding** (also called screening) is the cancelling of part of the nucleus's pull on one electron by the other electrons, which repel it.
- **Penetration** is how much of an orbital's probability cloud lies close to the nucleus, inside the clouds of the inner electrons.
- **Effective nuclear charge** ($Z_{\text{eff}}$) is the single positive charge that, placed at the nucleus, would reproduce the net pull one electron actually feels.

---

> [!question] Entry Prediction  
> Lithium has $Z = 3$ protons and 3 electrons. The shell $n = 1$ holds at most $2n^2 = 2$ electrons, so lithium's third electron must go to $n = 2$, where 2s and 2p are both available. In hydrogen, 2s and 2p have the same energy. Predict: in lithium, is 2s lower than, equal to, or higher than 2p? Commit to an answer and a one-sentence reason before opening the key.

> [!check]- Answer & Why  
> **2s is lower than 2p.** A lithium atom's 2s electron is, on average, as far out as the 2p electron. But the 2s cloud has some probability close to the nucleus, inside the two inner electrons' cloud, where it feels more of the +3 charge. The 2p cloud has almost none there. More net attraction means lower energy. If your reason was "same $n$, so equal," that is the hydrogen result. Hydrogen has no other electrons to cause the split.

---

### Intuition to Formalism (Concreteness Fading)

**Concrete scenario: one electron outside a cloud.** Picture lithium with its two inner electrons as a fuzzy negative ball around the +3 nucleus, and the third electron far outside that ball.

- Charges inside the ball: $+3$ (nucleus) and $-2$ (inner electrons).
- Seen from outside, the net charge is $3 + (-2) = +1$. This is the "net charge as signed addition" idea from ch00.
- By Coulomb's law the outer electron is attracted as if the nucleus had charge $+1$, not $+3$.

That is shielding, and it gives the first-pass rule:

$$
Z_{\text{eff}} \approx Z - (\text{number of inner-shell electrons})
$$

where "inner-shell" means electrons in shells with smaller $n$.

**Representational step: where does each orbital's density sit?** The diagram is schematic, not to scale. It shows the probability of finding the electron at distance $r$, where each curve's height is the density of that orbital's snapshots at that distance.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 580 300" role="img" aria-labelledby="t1 d1" font-family="sans-serif" font-size="13">  
 <title id="t1">Schematic radial probability for 1s, 2s and 2p electrons (svg_diagram)</title>  
 <desc id="d1">The 1s curve peaks close to the nucleus. The 2s curve has a small inner bump inside the 1s region and a large outer peak. The 2p curve has one peak, slightly nearer than the 2s outer peak, and no inner bump.</desc>  
 <line x1="50" y1="240" x2="550" y2="240" stroke="currentColor" stroke-width="1.5" />  
 <line x1="50" y1="240" x2="50" y2="30" stroke="currentColor" stroke-width="1.5" />  
 <text x="300" y="275" text-anchor="middle" fill="currentColor">distance r from nucleus →</text>  
 <text x="14" y="140" transform="rotate(-90 14 140)" text-anchor="middle" fill="currentColor">probability at that distance</text>  
 <path d="M50 240 C55 60 105 60 125 160 S180 238 240 240" fill="none" stroke="#777" stroke-width="2.5" />  
 <path d="M50 240 C100 238 150 120 230 105 S360 225 430 239 L550 240" fill="none" stroke="`#c0392b`" stroke-width="2.5" />  
 <path d="M50 240 C60 165 95 165 115 205 C130 236 150 238 170 225 C200 160 240 78 290 78 S400 220 450 239 L550 240" fill="none" stroke="`#2471a3`" stroke-width="2.5" />  
 <text x="130" y="60" fill="#777">1s: the inner cloud</text>  
 <text x="300" y="62" fill="`#2471a3`">2s (outer peak)</text>  
 <text x="228" y="96" fill="`#c0392b`" text-anchor="end">2p</text>  
 <text x="62" y="150" fill="`#2471a3`">2s inner bump</text>  
 <text x="62" y="166" fill="`#2471a3`">dips inside 1s cloud</text>  
</svg>

Read the diagram causally:

- The **2s** curve has a small bump inside the 1s region, so a small fraction of the time it is close to the nucleus and unshielded.
- The **2p** curve has no inner bump. A p orbital has a flat plane through the nucleus where the density is exactly zero, so the electron stays out of the inner region.
- Both curves have their main peak well outside the 1s cloud.

**Abstract invariant.** Within one shell, more penetration means less shielding, a larger $Z_{\text{eff}}$, and a lower energy. The pattern is s lowest, then p, then d, then f. In terms of the quantum number $l$, the energy of a subshell rises with $l$ at fixed $n$.

```mermaid
flowchart TD
  Z["Nucleus: charge +Z"] --> Net["Net pull felt by one electron = Zeff"]
  Inner["Inner-shell electrons: each repels it and cancels part of +Z (shielding)"] --> Net
  Pen["Penetration: share of the orbital's density inside the inner cloud"] -->|"more penetration, less cancelling"| Net
  Net -->|"larger Zeff, stronger attraction"| E["Lower energy for that orbital"]
  E --> Order["Same n: s lower than p lower than d lower than f"]
```

---

### First-Principles Mechanism & Misconceptions

**Calibrating Zeff against data.** For a one-electron ion, the Bohr-type energy of level $n$ is

$$
E = -\left(2.18\times10^{-18}\ \text{J}\right)\frac{Z^2}{n^2}
$$

(For hydrogen, $Z = 1$.) We can borrow this form for a many-electron atom by replacing $Z$ with $Z_{\text{eff}}$. This is a model fit, not an exact law [Inference: it treats the electron as hydrogen-like].

> [!question] Worked Example 1: Is the lithium outer electron's pull +3 or +1 or in between?  
> The measured energy needed to detach lithium's outer electron (the 2s one) is $8.6\times10^{-19}$ J. Find $Z_{\text{eff}}$ by comparing it with $Z_{\text{eff}} = 3$ and $Z_{\text{eff}} = 1$, with $n = 2$. Try each calculation before opening the key.

> [!check]- Answer & Why  
> **Step 1, $Z_{\text{eff}} = 3$ (no shielding):** $E = 2.18\times10^{-18}\times\dfrac{3^2}{2^2} = 4.9\times10^{-18}$ J. This is 5.7 times too large.  
> **Step 2, $Z_{\text{eff}} = 1$ (first-pass rule, $3 - 2$):** $E = 2.18\times10^{-18}\times\dfrac{1}{4} = 5.45\times10^{-19}$ J. This is about 37% too small.  
> **Step 3, solve for the data:** $Z_{\text{eff}}^2 = \dfrac{(8.6\times10^{-19})(4)}{2.18\times10^{-18}} = 1.58$, so $Z_{\text{eff}} \approx 1.3$.  
> **Why:** the answer lies *between* "no shielding" and "full shielding." The two inner electrons screen most of the charge but not all, because the 2s electron dips inside their cloud part of the time. The first-pass rule gives the right idea but **under-counts the true pull**.

**A toy model of penetration** (invented numbers, for intuition only). Suppose the 2s electron spends 13% of its time deep inside the 1s cloud, where it sees about $+3$, and 87% outside, where it sees $+1$. This is the same weighted-average idea as isotope abundances:

$$
Z_{\text{eff}} \approx 0.13(3) + 0.87(1) = 1.26
$$

That matches the measured fit of about 1.3. The 13% was chosen to match it. The real calculation integrates a continuous curve rather than splitting the electron's time into two regions.

> [!question] Faded Example 2: Now do 2p with the same toy model.  
> Suppose the 2p electron spends only 2% of its time deep inside (seeing $+3$) and 98% outside (seeing $+1$).  
> (a) Find $Z_{\text{eff}}$. (b) Find the energy of the 2p electron using $n = 2$. (c) Use the 2s value from Worked Example 1 ($8.6\times10^{-19}$ J) to find the 2s–2p gap. (d) Lithium's flame emits a red line at 671 nm. Use $E = hc/\lambda$ with $hc = 1.986\times10^{-25}$ J·m to find that photon's energy. Does it match your gap?

> [!check]- Answer & Why  
> (a) $0.02(3) + 0.98(1) = 1.04$.  
> (b) $E = 2.18\times10^{-18}\times\dfrac{1.04^2}{4} = 5.9\times10^{-19}$ J.  
> (c) Gap $= 8.6\times10^{-19} - 5.9\times10^{-19} \approx 2.7\times10^{-19}$ J, so 2s is lower.  
> (d) $E = \dfrac{1.986\times10^{-25}}{671\times10^{-9}} = 2.96\times10^{-19}$ J.  
> **Why it matches:** the red line is an electron moving between the 2p and 2s levels. A gap of about $3\times10^{-19}$ J is real spectroscopic evidence that the two levels are *not* equal in lithium. In hydrogen they are equal.

**Potassium: when penetration beats a smaller $n$.** Potassium has $Z = 19$. Experiments show that its 18 inner electrons occupy $n = 1$, $n = 2$, and the 3s and 3p subshells. The rules for assigning these come next unit. The question is where the 19th electron goes: 3d or 4s?

- First pass: $Z - 18 = 1$ for *either* choice. Shielding alone cannot decide.
- **3d** is a heavily "sideways" orbital with zero density at the nucleus. It stays outside the inner clouds and feels $Z_{\text{eff}} \approx 1$.
- **4s** is farther out on average, but its inner lobes dive through the 3-shell and 2-shell clouds. Published screening fits give $Z_{\text{eff}} \approx 2.2$ [approximate].

> [!question] Faded Example 3: Which is lower in potassium, 4s or 3d?  
> Use $E = -(2.18\times10^{-18}\ \text{J})\,Z_{\text{eff}}^2/n^2$. For 4s use $Z_{\text{eff}} = 2.2$, $n = 4$. For 3d use $Z_{\text{eff}} = 1.0$, $n = 3$. Compute both and decide.

> [!check]- Answer & Why  
> **4s:** $2.18\times10^{-18}\times\dfrac{2.2^2}{4^2} = 2.18\times10^{-18}\times\dfrac{4.84}{16} = 6.6\times10^{-19}$ J.  
> **3d:** $2.18\times10^{-18}\times\dfrac{1.0}{9} = 2.4\times10^{-19}$ J.  
> **4s is lower** (more tightly bound). Two effects compete. A bigger $n$ shrinks the energy through the $1/n^2$ factor (16 versus 9), but the larger $Z_{\text{eff}}$ enters *squared* (4.84 versus 1). Penetration wins. The measured value for potassium's outer electron, about $6.9\times10^{-19}$ J, agrees well with the 4s result.

**Misconception 1: "An outer electron feels the full nuclear charge $Z$."**

- *Predict:* lithium's outer electron feels $+3$.
- *Refute:* Worked Example 1 gave $4.9\times10^{-18}$ J for $+3$, which is 5.7 times the measured value. Two negative charges sit between the electron and the nucleus, and like charges repel.
- *Repair:* the outer electron feels $Z_{\text{eff}} = Z - \text{shielding}$, which is about 1.3 for lithium.

**Misconception 2: "Inner electrons shield perfectly and same-shell electrons not at all."**

- *Predict:* subtract every inner electron and nothing else.
- *Refute (inner):* if shielding were perfect, 2s would equal 2p ($Z_{\text{eff}} = 1$ for both). The spectrum shows a gap, and the lithium 2s fit gives 1.3, not 1.
- *Refute (same shell):* lithium's two 1s electrons share a shell, and the first-pass rule gives $Z - 0 = 3$ for each. Published fits give about 2.7 [approximate], so they shield each other a little.
- *Repair:* "$Z$ minus inner electrons" is a **first approximation**. Inner electrons screen *most* of the charge and same-shell electrons screen *some*.

**Boundary conditions.**

- $Z_{\text{eff}}$ is a **model parameter** fitted to hydrogen-like energies, not a directly measured quantity.
- The ordering heuristic "lower $n + l$ is lower in energy, with ties going to lower $n$" (s = 0, p = 1, d = 2, f = 3) gives 2s (2) below 2p (3), and 4s (4) below 3d (5). It is a heuristic for **neutral ground-state atoms**, and it can fail for ions.

---

### Contrasting Cases

| Case | Inner electrons | Shielding / penetration | Result |
| --- | --- | --- | --- |
| **H**, 2s vs 2p | none | none | $Z_{\text{eff}} = 1$ for both, so equal energy |
| **He⁺** (one electron, $Z = 2$), $n = 1$ | none | none | $Z_{\text{eff}} = Z = 2$, so $E = -2.18\times10^{-18}\times\dfrac{4}{1} = -8.7\times10^{-18}$ J, four times H's $n=1$ energy |
| **Li**, 2s vs 2p | 2 | 2s penetrates, 2p barely | $Z_{\text{eff}} \approx 1.3$ vs about 1.0, so 2s is lower |
| **K**, 4s vs 3d | 18 | 4s penetrates deeply, 3d stays out | 4s is lower despite larger $n$ |
| **Non-example: H**, 4s vs 3d | none | no inner cloud to penetrate | energy depends only on $n$, so 3d ($n=3$) is *lower* than 4s ($n=4$) |

The non-example matters. The $n + l$ heuristic and the penetration story apply only when other electrons are present. Hydrogen has none, so there is nothing to shield and nothing to penetrate.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In your own words and using Coulomb's law, explain why a 2s electron in lithium is lower in energy than a 2p electron, even though both have $n = 2$. Name shielding, penetration, and $Z_{\text{eff}}$.

> [!check]- Answer & Why  
> The two 1s electrons form a negative cloud around the +3 nucleus and cancel part of its pull (shielding). The 2s orbital's density reaches into that cloud, where the unscreened nuclear charge attracts it strongly (penetration). The 2p orbital has zero density at the nucleus and stays outside. So the 2s electron feels a larger $Z_{\text{eff}}$ (about 1.3 vs about 1.0), and a stronger Coulomb attraction means lower energy.

> [!question] 2. Discrimination  
> Which statements are correct? (a) In a one-electron ion such as He⁺, 3s and 3p have the same energy. (b) In sodium, first-pass $Z_{\text{eff}}$ for the 3s and 3p electron is the same, yet the energies differ. (c) The first-pass rule over-estimates the pull on an s outer electron. (d) $Z_{\text{eff}}$ can be read directly off a meter.

> [!check]- Answer & Why  
> **(a) and (b) are correct.** (a) With one electron there is no shielding or penetration effect, so energy depends only on $n$. (b) The first-pass count ($11 - 10 = 1$) is the same for both, but penetration differs, so the real $Z_{\text{eff}}$ differs. (c) is false: the first-pass rule *under*-counts the pull on s electrons. (d) is false: $Z_{\text{eff}}$ is a model parameter inferred from energies.

> [!question] 3. Novel transfer  
> Sodium ($Z = 11$) has 10 electrons in $n = 1$ and $n = 2$, and its 11th is in $n = 3$ (options 3s, 3p, 3d). (a) Give the first-pass $Z_{\text{eff}}$. (b) Rank 3s, 3p, 3d from lowest to highest energy. (c) Explain why the ranking cannot come from the first-pass number alone.

> [!check]- Answer & Why  
> (a) $11 - 10 = 1$. (b) 3s < 3p < 3d. (c) All three subshells have the same first-pass value. The ranking comes from penetration, which falls in the order s, p, d (the density near the nucleus drops as $l$ rises), so $Z_{\text{eff}}$ is largest for 3s and smallest for 3d.

> [!question] 4. Hand calculation  
> Compare the energy of an $n = 2$ electron in Li²⁺ (a one-electron ion, $Z = 3$) with the lithium atom's 2s electron ($8.6\times10^{-19}$ J in magnitude). How many times more tightly bound is it, and what does the factor tell you?

> [!check]- Answer & Why  
> Li²⁺: $E = 2.18\times10^{-18}\times\dfrac{9}{4} = 4.9\times10^{-18}$ J. Ratio: $\dfrac{4.9\times10^{-18}}{8.6\times10^{-19}} \approx 5.7$. The full $+3$ charge binds an $n = 2$ electron about 5.7 times as strongly as the shielded atom does. The factor is the energy cost of the inner electrons' shielding, which is partial but large.

> [!question] 5. Spiral link (ch04.it03, ch00.it06)  
> (a) Using the $2n^2$ capacity, explain why lithium's third electron cannot be in the $n = 1$ shell. (b) If a model charge doubles with the distance unchanged, what happens to the Coulomb force on the outer electron? What if the distance halves?

> [!check]- Answer & Why  
> (a) The $n = 1$ shell holds $2(1)^2 = 2$ electrons, so a third electron has to go to $n = 2$. (b) Force $\propto q_1q_2/r^2$, so doubling the effective charge doubles the force, and halving the distance quadruples it. $Z_{\text{eff}}$ plays the role of $q_1$, and penetration is, loosely, the electron spending time at small $r$ and small shielding.

---

### Retention Anchors

- **Primitives:** shielding (other electrons cancel part of $+Z$), penetration (density inside the inner cloud), and $Z_{\text{eff}} \approx Z - (\text{inner-shell electrons})$.
- **Causal edges:** more penetration leads to less screening, a larger $Z_{\text{eff}}$, a stronger Coulomb pull, and a lower energy.
- **Same-$n$ ordering:** s < p < d < f.
- **Cross-$n$ result:** in potassium, penetration of 4s outweighs its larger $n$, so 4s is below 3d. The $n + l$ rule is a heuristic that summarizes this for neutral ground-state atoms.
- **Refuted:** "outer electrons feel the full $Z$" (Li data: $Z_{\text{eff}} \approx 1.3$, not 3) and "inner electrons shield fully, same-shell not at all" (the 2s–2p gap and the 2.7 for 1s).
- **Boundaries:** $Z_{\text{eff}}$ is a fitted model parameter. The first-pass rule under-counts the pull on s electrons. Hydrogen and other one-electron ions have no splitting within a shell.

## Building Ground-State Configurations: Aufbau, Pauli, Hund

## Building Ground-State Configurations: Aufbau, Pauli, Hund

### Advance Organizer

**Goal.** By the end of this unit you can take an element (Z = 1 to 36) or a simple ion and write its full electron configuration, its noble-gas shorthand, and its orbital-box diagram. You can also count its unpaired electrons and name the rule behind each placement.

**What you already know.**

- Each shell $n$ contains subshells $s, p, d, f$ with $1, 3, 5, 7$ orbitals. Each orbital holds at most 2 electrons (the $2n^2$ capacity from ch04.it03).
- Electrons shield one another. An $s$ orbital reaches nearer the nucleus than a $p$ or $d$ orbital of the same $n$ (penetration), so it feels a larger effective nuclear charge and sits lower in energy (ch04.it04).

**When this procedure applies.** It applies to an isolated atom or simple ion in its **ground state**, the arrangement with the lowest total energy. Stability means lower potential energy, as you saw with Coulomb's law.

**Notation, pre-trained.**

- $2p^4$ means "the 2p subshell holds 4 electrons." The superscript is a count, not an exponent.
- $\uparrow$ and $\downarrow$ are the two spin values $m_s = +\tfrac12$ and $-\tfrac12$.
- A *box* is one orbital: `[↑↓]` is a full orbital, `[↑ ]` a half-filled one.

> [!question] Entry Prediction  
> Carbon has 6 electrons. Two go in 1s and two in 2s. The last two go into the 2p subshell, which has three orbitals of equal energy.
>
> **Option A:** both electrons share one 2p orbital, leaving two orbitals empty.  
> **Option B:** each electron sits in its own 2p orbital.
>
> Use what you know about like charges and potential energy to predict which option is lower in energy. How many unpaired electrons does carbon then have?

> [!check]- Answer & Why  
> **Option B**, with **2 unpaired electrons**. Two electrons in one orbital are squeezed into the same region of space. Like charges at short distance have high potential energy ($U \propto q_1q_2/r$ rises as $r$ shrinks). Separate 2p orbitals point along different axes, so the electrons are on average farther apart and the repulsion energy is lower. This is Hund's rule, which this unit builds out. Experiments on carbon's spectrum and magnetic behavior confirm two unpaired electrons.

### Conceptual Why + Worked Example

#### Concrete: a building with roommates

Picture an apartment building. Each **floor** is a shell $n$. Each floor has rooms (orbitals) grouped by size and position: one $s$ room, three $p$ rooms, five $d$ rooms. Three facts govern who lives where:

1. **Lowest floor and room first.** Tenants take the cheapest, best-located vacancy. This is *Aufbau*, German for "building up."
2. **Two beds per room, facing opposite ways.** A room never holds three people, and its two occupants must have opposite spin. This is *Pauli exclusion*.
3. **Roommates repel.** When several rooms have the same rent, each new tenant takes an empty one first, and later tenants double up. This is *Hund's rule*.

#### Representational: why the filling order is what it is

From ch04.it04, penetration lowers energy in the order $s < p < d$ within a shell. For $n = 3$ and $n = 4$ the effects overlap. The 4s orbital penetrates so well that it lies **below** 3d. This ladder, with energy rising upward, is the order the electrons fill.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 410" role="img" style="max-width:100%;height:auto" font-family="sans-serif" font-size="14">  
<title>(svg_diagram) Orbital energy ladder for Z = 1 to 36 (not to scale)</title>  
<g stroke="currentColor" fill="none" stroke-width="1.5">  
<line x1="30" y1="385" x2="30" y2="25" />  
<polyline points="24,35 30,25 36,35" />  
<rect x="100" y="360" width="34" height="18" />  
<rect x="100" y="290" width="34" height="18" />  
<rect x="100" y="240" width="34" height="18" /><rect x="140" y="240" width="34" height="18" /><rect x="180" y="240" width="34" height="18" />  
<rect x="100" y="185" width="34" height="18" />  
<rect x="100" y="150" width="34" height="18" /><rect x="140" y="150" width="34" height="18" /><rect x="180" y="150" width="34" height="18" />  
<rect x="100" y="108" width="34" height="18" />  
<rect x="100" y="85" width="34" height="18" /><rect x="140" y="85" width="34" height="18" /><rect x="180" y="85" width="34" height="18" /><rect x="220" y="85" width="34" height="18" /><rect x="260" y="85" width="34" height="18" />  
<rect x="100" y="45" width="34" height="18" /><rect x="140" y="45" width="34" height="18" /><rect x="180" y="45" width="34" height="18" />  
</g>  
<g fill="currentColor">  
<text x="14" y="20">Energy</text>  
<text x="85" y="374" text-anchor="end">1s</text><text x="320" y="374">step 1 · holds 2</text>  
<text x="85" y="304" text-anchor="end">2s</text><text x="320" y="304">step 2 · holds 2 (total 4)</text>  
<text x="85" y="254" text-anchor="end">2p</text><text x="320" y="254">step 3 · holds 6 (total 10)</text>  
<text x="85" y="199" text-anchor="end">3s</text><text x="320" y="199">step 4 · holds 2 (total 12)</text>  
<text x="85" y="164" text-anchor="end">3p</text><text x="320" y="164">step 5 · holds 6 (total 18)</text>  
<text x="85" y="122" text-anchor="end">4s</text><text x="320" y="122">step 6 · holds 2 (total 20)</text>  
<text x="85" y="99" text-anchor="end">3d</text><text x="320" y="99">step 7 · holds 10 (total 30)</text>  
<text x="85" y="59" text-anchor="end">4p</text><text x="320" y="59">step 8 · holds 6 (total 36)</text>  
</g>  
</svg>

The running totals 2, 10, 18, 36 land exactly on the electron counts of helium, neon, argon and krypton. Later units explain why these elements are special. For now they are convenient **landmarks** for shorthand.

**Compact bookkeeping rule.** Fill in order of increasing $n + l$ (with $l = 0, 1, 2$ for $s, p, d$). If two subshells tie, the lower $n$ goes first. For example, 4s ($4+0$) comes before 3d ($3+2 = 5$), and 3d comes before 4p ($4+1 = 5$, tie, lower $n$ first). This rule only summarizes the penetration results. It is not a separate law.

#### Abstract: the three rules, stated precisely

> **Aufbau.** Fill the lowest-energy available orbital first.
>
> **Pauli exclusion.** No two electrons in an atom can have the same four quantum numbers $(n, l, m_l, m_s)$. One orbital has fixed $(n, l, m_l)$ and only two values of $m_s$, so it holds at most **2** electrons, with opposite spins.
>
> **Hund's rule.** Electrons entering a set of **degenerate** orbitals (orbitals of equal energy, such as the three 2p orbitals) occupy them **singly, with parallel spins**, before any orbital is doubly occupied.

Pauli is not a consequence of Coulomb's law. It is an independent law of nature, and its test is that it reproduces the observed $2n^2$ shell capacities. Hund's rule has two parts. Separate orbitals keep electrons apart, which lowers repulsion as in your Entry Prediction. Parallel spins add a further quantum-mechanical benefit, because same-spin electrons avoid each other even more.

#### The procedure

```mermaid
flowchart TD
  A["1. Count electrons: Z for a neutral atom"] --> B["2. Fill subshells in ladder order: s holds 2, p holds 6, d holds 10"]
  B --> C{"3. Is the atom Cr or Cu?"}
  C -- "yes" --> D["Move one 4s electron into 3d"]
  C -- "no" --> E["Keep the ladder result"]
  D --> F{"4. Is it an ion?"}
  E --> F
  F -- "cation" --> G["Remove electrons from the highest n first; 4s before 3d"]
  F -- "anion" --> H["Add electrons by the ladder order"]
  F -- "neutral" --> I["5. Write shorthand: replace the start by the noble-gas symbol"]
  G --> I
  H --> I
  I --> J["6. Draw boxes for the unfinished subshell: singly first, then pair"]
  J --> K["7. Count unpaired arrows and name the rule for each placement"]
```

#### Worked Example 1: oxygen (Z = 8)

**Step 1, count.** A neutral atom has electrons = protons, so there are **8** electrons.

**Step 2, fill the ladder.**

- 1s is lowest, and one orbital holds 2 (Pauli). This gives $1s^2$, and 6 electrons remain.
- 2s is next lowest, so $2s^2$ (Aufbau, Pauli). 4 electrons remain.
- 2p is next, and it has room for 6. The remaining 4 go here: $2p^4$.

**Full configuration:** $1s^2\,2s^2\,2p^4$. Check: $2 + 2 + 4 = 8$ ✓.

**Step 5, shorthand.** The first two subshells, $1s^2$, match helium (2 electrons). So the shorthand is $[\mathrm{He}]\,2s^2\,2p^4$.

**Step 6, boxes for 2p.** The first three electrons go singly with parallel spins, one per box (Hund). Now no empty box remains. The fourth electron must share a box, and Pauli requires it to have opposite spin.

```
1s: [↑↓]
2s: [↑↓]
2p: [↑↓] [↑ ] [↑ ]
```

**Step 7, count.** Two unpaired electrons.

| Placement | Rule |
| --- | --- |
| 1s² before anything else | Aufbau (lowest energy) |
| Two arrows in a box, opposite | Pauli |
| First three 2p electrons in separate boxes, parallel | Hund |
| Fourth 2p electron pairs up | Pauli (only legal choice left) |

#### Worked Example 2: iron (Z = 26), where 3d appears

**Step 2, fill.** The ladder gives $1s^2\,2s^2\,2p^6\,3s^2\,3p^6$, a total of 18 electrons. 8 remain. Next is **4s**: $4s^2$ (total 20, 6 remaining). Then **3d**: the last 6 go in, giving $3d^6$.

**Shorthand.** The first 18 electrons match argon, so Fe is $[\mathrm{Ar}]\,4s^2\,3d^6$. Check: $18 + 2 + 6 = 26$ ✓. Many textbooks write $[\mathrm{Ar}]\,3d^6\,4s^2$, grouped by shell. Both are the same configuration. The difference is only whether you list in filling order or in order of $n$.

**Boxes for 3d (five boxes, six electrons).** The first five go singly with parallel spins (Hund). The sixth pairs with one of them (Pauli).

```
3d: [↑↓] [↑ ] [↑ ] [↑ ] [↑ ]      4s: [↑↓]
```

Iron has **4 unpaired electrons**.

### Faded Example

> [!question] Faded Example: cobalt (Z = 27) and Co²⁺  
> Complete each blank. Use the ladder and the procedure.
>
> **Step 1.** A neutral Co atom has ___ electrons.
>
> **Step 2.** The ladder fills $1s^2\,2s^2\,2p^6\,3s^2\,3p^6$ (18 electrons), then $4s^{\_}$, then $3d^{\_}$. The number of electrons left for 3d is ___.
>
> **Step 3.** Noble-gas shorthand: $[\;\_\_\;]\,4s^{\_}\,3d^{\_}$.
>
> **Step 4.** Draw the five 3d boxes, singly first and then pairing. Unpaired electrons: ___.
>
> **Step 5.** Co²⁺ has $27 - 2 = $ ___ electrons. Which subshell do the two electrons come from? Write the shorthand and the unpaired count for Co²⁺.

> [!check]- Answer & Why  
> **Step 1.** 27 electrons (neutral, so electrons = $Z$).
>
> **Step 2.** After 18, the ladder gives $4s^2$, leaving 7 electrons, so $3d^7$.
>
> **Step 3.** $[\mathrm{Ar}]\,4s^2\,3d^7$ (check: $18 + 2 + 7 = 27$).
>
> **Step 4.** Five boxes, seven electrons. Hund places the first five singly, and Pauli pairs the other two: `[↑↓] [↑↓] [↑ ] [↑ ] [↑ ]`. That is **3 unpaired**.
>
> **Step 5.** Co²⁺ has 25 electrons. Cations lose electrons from the **highest $n$** first, so both come from **4s**, not 3d. The result is $[\mathrm{Ar}]\,3d^7$, still with **3 unpaired**.
>
> The common slip is removing from 3d because "3d filled last." The ladder describes how to *build* the neutral atom. Removal follows a different bookkeeping rule (see the next section).

### Boundary Conditions & Failure Modes

#### Failure 1: "Every element follows the ladder." (Misconception)

Two elements up to Z = 36 do not follow it.

| Element | Ladder predicts | Measured | Unpaired (measured) |
| --- | --- | --- | --- |
| Cr (24) | $[\mathrm{Ar}]\,4s^2\,3d^4$ | $[\mathrm{Ar}]\,4s^1\,3d^5$ | **6** |
| Cu (29) | $[\mathrm{Ar}]\,4s^2\,3d^9$ | $[\mathrm{Ar}]\,4s^1\,3d^{10}$ | **1** |

The measured configurations come from spectra, not from the ladder. The 4s and 3d levels are very close in energy, so small differences in repulsion and spin alignment tip the balance. Do not turn this into a rule like "half-filled and filled subshells are magically stable." That slogan does not predict other cases reliably. Treat Cr and Cu as two facts to memorize. More exceptions exist beyond Z = 36 [Established]. The ladder is a good summary, not a law.

#### Failure 2: "Fill one orbital completely before the next." (Misconception)

For any subshell with several degenerate boxes, Hund says to go **singly first**. Writing nitrogen's 2p as `[↑↓] [↑ ] [ ]` is wrong. The correct form is `[↑ ] [↑ ] [↑ ]`, with 3 unpaired electrons.

#### Failure 3: ions

- **Cations** lose electrons from the subshell with the highest $n$. When both 4s and 3d are occupied, **4s goes first**. For example, Fe²⁺ is $[\mathrm{Ar}]\,3d^6$ and Ga³⁺ is $[\mathrm{Ar}]\,3d^{10}$. A rough picture is that 4s electrons are on average farther out, but a full quantitative account needs computation [Inference]. Use the bookkeeping rule.
- **Anions** gain electrons by the same ladder. For example, Cl⁻ has 18 electrons: $[\mathrm{Ne}]\,3s^2\,3p^6$.
- This unit does **not** predict which ions an element tends to form. Here the charge is always given.

#### Failure 4: scope

These rules describe an isolated atom or ion in its ground state. They do not describe excited states (an electron promoted to a higher level), and the picture changes when atoms join in compounds. Later units build on this.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Exit Problem  
> For **arsenic (Z = 33)** and for **Mn²⁺**, give:  
> (a) the full configuration (neutral As only),  
> (b) the noble-gas shorthand,  
> (c) the orbital boxes for the unfinished subshell,  
> (d) the number of unpaired electrons,  
> (e) the rule that fixes the placement of the last electron added.
>
> Mn has Z = 25.

> [!check]- Answer & Why  
> **Arsenic:** (a) $1s^2\,2s^2\,2p^6\,3s^2\,3p^6\,4s^2\,3d^{10}\,4p^3$ (sum: $2+2+6+2+6+2+10+3 = 33$ ✓).  
> (b) $[\mathrm{Ar}]\,4s^2\,3d^{10}\,4p^3$.  
> (c) 4p: `[↑ ] [↑ ] [↑ ]`.  
> (d) **3 unpaired**.  
> (e) **Hund**: three electrons, three degenerate boxes, so singly with parallel spins. 3d is full, and Pauli forbids a third electron per box.
>
> **Mn²⁺:** Neutral Mn is $[\mathrm{Ar}]\,4s^2\,3d^5$ (25 electrons). Mn²⁺ has 23 electrons, and the two removed come from **4s** (highest $n$). The result is $[\mathrm{Ar}]\,3d^5$ with boxes `[↑ ] [↑ ] [↑ ] [↑ ] [↑ ]`, so **5 unpaired**. The placement is Hund: five electrons in five degenerate boxes, all singly with parallel spins.

> [!question] Transfer Problem  
> **Part 1.** Each student drawing below breaks exactly one rule. Name the rule and fix the drawing.  
> (i) Nitrogen: `2p: [↑↓] [↑ ] [ ]`  
> (ii) Carbon: $1s^2\,2s^1\,2p^3$  
> (iii) Neon: `2p: [↑↑] [↑↓] [↑↓]`
>
> **Part 2.** Cu (Z = 29) is an exception. Give its true configuration and unpaired count. Then give the configuration and unpaired count of **Cu²⁺**. Also say what the ladder alone would have predicted for neutral Cu and whether its unpaired count differs from the true one.

> [!check]- Answer & Why  
> **Part 1.**  
> (i) Breaks **Hund**. A pair was formed while an empty degenerate box remained. Correct: `[↑ ] [↑ ] [↑ ]`, with 3 unpaired.  
> (ii) Breaks **Aufbau**. A 2p electron was placed while 2s was still not full. Correct: $1s^2\,2s^2\,2p^2$.  
> (iii) Breaks **Pauli**. Two same-spin electrons in one box would share all four quantum numbers. Correct: `[↑↓] [↑↓] [↑↓]`.
>
> **Part 2.**  
> True Cu: $[\mathrm{Ar}]\,4s^1\,3d^{10}$, **1 unpaired** (the lone 4s electron).  
> Ladder prediction: $[\mathrm{Ar}]\,4s^2\,3d^9$, also **1 unpaired** (the odd 3d electron). The *count* happens to agree, but the *configuration* is wrong. A matching count is not evidence that the ladder was right.  
> Cu²⁺ has 27 electrons. Remove the 4s electron and then one 3d electron, giving $[\mathrm{Ar}]\,3d^9$, with **1 unpaired** (nine electrons in five boxes: four pairs and one single).

### Retention Anchors

**Decision triggers**

- Need a configuration? Count electrons first ($Z$ minus the charge for a cation, plus the charge for an anion).
- Filling a subshell with several boxes? Go **singly first** (Hund). Pair only when no empty box remains (Pauli).
- Seeing 24 or 29? Use the Cr and Cu exceptions.
- Making a cation? Remove from highest $n$ first, so **4s before 3d**.

**Invariants**

- Capacities: s = 2, p = 6, d = 10.
- Ladder through Z = 36: 1s, 2s, 2p, 3s, 3p, 4s, 3d, 4p.
- Landmarks: He = 2, Ne = 10, Ar = 18, Kr = 36 electrons.
- Your answer's superscripts must sum to the electron count. Check this every time.

**Error traps**

| Trap | Fix |
| --- | --- |
| Pairing up in a p or d subshell too early | Hund: one per box first |
| Same-spin pair in one box | Pauli: opposite spins only |
| Writing 4s *after* 3d when filling | The ladder fills 4s first (writing order is a separate convention) |
| Using the Cr/Cu pattern for other elements | It applies to Z = 24 and 29 only within Z ≤ 36 |
| Removing 3d electrons to make a cation | Remove 4s first |

## Chapter 4 Synthesis: Electron Shells and Orbitals: Quantization and Filling Rules from Electrostatics

The chapter is one chain of reasoning. The nucleus attracts electrons, confinement allows only certain states, repulsion shifts their energies, and filling rules place electrons into them.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Nucleus attracts electron (Coulomb pull)"] --> B["Electron is confined"]
    B --> C["Only certain standing waves fit"]
    C --> D["Quantized states: orbitals"]
    D --> E["Labels: n, l, ml"]
    D --> F["Discrete energies"]
    F --> G["Jump between levels: one photon"]
    G --> H["Line spectrum (the evidence)"]
    E --> I["Spin ms: 2 electrons per orbital"]
    I --> J["Shell capacity 2n²"]
    A --> K["Many electrons: repulsion"]
    K --> L["Shielding lowers the pull felt"]
    E --> M["Shape sets penetration"]
    M --> L
    L --> N["Zeff differs: s below p below d"]
    N --> O["Filling order (Aufbau)"]
    I --> P["Pauli limit and Hund spreading"]
    O --> Q["Ground-state configuration"]
    P --> Q
    N --> F
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when | Use B when | Failure mode |
| --- | --- | --- | --- |
| **A:** Orbit vs **B:** orbital | Describing Bohr's historical picture | Describing where an electron is likely to be found | Drawing an orbital as a track |
| **A:** Shell vs **B:** subshell | You only need $n$ | You need $n$ and shape $l$ | Assuming all of shell 3 has one energy in every atom |
| **A:** Hydrogen formula vs **B:** shielding reasoning | One-electron H | Atoms with two or more electrons | Using $-2.179\times10^{-18}/n^2$ J for sodium |
| **A:** $Z$ vs **B:** $Z_{\text{eff}}$ | Counting protons | Estimating the pull one electron feels | Saying lithium's outer electron feels +3 |
| **A:** Shielding vs **B:** penetration | Asking how much charge is cancelled | Asking how well an electron gets inside that screen | Thinking penetration *raises* energy (it lowers it) |
| **A:** Capacity vs **B:** filling order | Asking how many electrons *can* fit | Asking where they *go* | Filling 3d before 4s in potassium |
| **A:** Pauli vs **B:** Hund | Limiting one orbital to two opposite spins | Spreading electrons over equal-energy orbitals | Pairing too early, or same-spin pairs |
| **A:** Filling vs **B:** ionizing | Building a neutral atom | Removing electrons to make a cation | Removing 3d before 4s |
| **A:** Absorption vs **B:** emission | Electron goes up | Electron drops down | Getting the direction of energy flow backwards |

### Interleaved Practice Set

Try each one before opening the answer. Useful constants: $h = 6.626\times10^{-34}$ J·s, $c = 2.998\times10^{8}$ m/s, $N_A = 6.022\times10^{23}$ mol⁻¹.

> [!question] 1. The red line  
> A hydrogen electron drops from $n = 3$ to $n = 2$.  
> (a) Find the wavelength of the emitted photon.  
> (b) How many orbitals and how many electron states belong to $n = 3$?  
> (c) Would a $3s \to 2p$ drop and a $3d \to 2p$ drop give noticeably different colours?

> [!check]- Answer & Why  
> **(a)** $\Delta E = 2.179\times10^{-18}\left(\tfrac14 - \tfrac19\right) = 3.03\times10^{-19}$ J, so $\lambda = hc/\Delta E \approx 656$ nm (red).
>
> **(b)** $n^2 = 9$ orbitals and $2n^2 = 18$ states. Hydrogen has only one electron, so it occupies just one of these at a time.
>
> **(c)** No. With one electron, 3s and 3d have the same energy (ignoring very fine splitting), so both drops have the same gap.

> [!question] 2. The yellow street lamp  
> Sodium lamps glow at about 589 nm, from a $3p \to 3s$ drop.  
> (a) Write sodium's ground-state configuration ($Z = 11$).  
> (b) Find the energy released per mole of photons.  
> (c) Why is there a 3p–3s gap in sodium but essentially none in hydrogen?

> [!check]- Answer & Why  
> **(a)** $1s^2\,2s^2\,2p^6\,3s^1$. The superscripts add to 11.
>
> **(b)** $E = hc/\lambda = 3.37\times10^{-19}$ J per photon. Multiplying by $N_A$ gives about **203 kJ/mol**.
>
> **(c)** Sodium's ten inner electrons shield the nucleus. A 3s electron penetrates that inner cloud more than a 3p electron does, so it feels a larger $Z_{\text{eff}}$ and sits lower. Hydrogen has no other electrons to do any shielding.
>
> The first-pass estimate $Z_{\text{eff}} \approx 11 - 10 = 1$ is too low for 3s, and it cannot tell 3s from 3p.

> [!question] 3. Two kinds of iron  
> Iron ($Z = 26$) commonly forms Fe²⁺ and Fe³⁺.  
> (a) Write the configurations of Fe, Fe²⁺ and Fe³⁺.  
> (b) How many unpaired electrons does each ion have?  
> (c) Which values of $n$, $l$ and $m_s$ describe the electron removed in going from Fe²⁺ to Fe³⁺?

> [!check]- Answer & Why  
> **(a)** Fe: $[\text{Ar}]\,4s^2\,3d^6$. Fe²⁺: $[\text{Ar}]\,3d^6$. Fe³⁺: $[\text{Ar}]\,3d^5$. The 4s electrons leave first.
>
> **(b)** Fe²⁺ has **4**: one d orbital holds a pair and four hold single electrons. Fe³⁺ has **5**.
>
> **(c)** $n = 3$, $l = 2$. Its $m_s$ is opposite to that of the other five d electrons, because it was the paired one. If the other five are $+\tfrac12$, it is $-\tfrac12$.

> [!question] 4. Fix the student's claim  
> "Shell 3 holds 18 electrons, so potassium's 19th electron is the first in shell 4, but only after 3d fills. So its last electron has $n = 3$, $l = 2$. A 4s electron would circle far outside and never get near the nucleus."  
> Find the errors ($Z = 19$).

> [!check]- Answer & Why
>
> - **Capacity is not filling order.** $2n^2 = 18$ says what shell 3 *can* hold. Potassium is $[\text{Ar}]\,4s^1$, so the last electron has $n = 4$, $l = 0$.
> - **An orbital is not a circular path.** It is a probability distribution.
> - **4s does reach near the nucleus.** It has some density inside the inner cloud. This penetration is why 4s lies below 3d in potassium.

### Novel Transfer Challenge

> [!question] Knocking electrons out with light  
> In **photoelectron spectroscopy**, high-energy light ejects electrons from atoms. The energy needed to remove an electron from a subshell is its **binding energy**:
>
> photon energy = binding energy + kinetic energy of the ejected electron
>
> Each subshell gives one peak, and the peak's height is proportional to the number of electrons in it. A gas of single atoms of an unknown element gives:
>
| Peak | Binding energy (MJ/mol) | Relative height |
| --- | --- | --- |
| P | 151 | 2 |
| Q | 12.1 | 2 |
| R | 7.79 | 6 |
| S | 1.09 | 2 |
| T | 0.58 | 1 |
>
> (a) Identify the element and assign each peak.  
> (b) Why is Q above R, and why is P so much larger than the rest?  
> (c) What is the longest wavelength that can eject an electron in peak P?  
> (d) Which electrons are lost to form the 3+ ion?

> [!check]- Answer & Why  
> **(a)** The heights add to $2+2+6+2+1 = 13$, so the element is **aluminium**. P = 1s, Q = 2s, R = 2p, S = 3s, T = 3p.
>
> **(b)** 2s penetrates more than 2p, so it feels a larger $Z_{\text{eff}}$ and is held more tightly. The 1s electrons are closest to the nucleus and have no inner shell shielding them, so they feel nearly the full +13 charge.
>
> **(c)** The longest wavelength supplies just enough energy, leaving zero kinetic energy.  
> $E = \dfrac{151\times10^{6}\ \text{J/mol}}{6.022\times10^{23}\ \text{mol}^{-1}} = 2.51\times10^{-16}$ J  
> $\lambda = hc/E \approx 7.9\times10^{-10}$ m, or **0.79 nm** (an X-ray).
>
> **(d)** The one 3p electron and both 3s electrons, leaving $1s^2\,2s^2\,2p^6$.
>
> **The big idea:** line spectra measure *gaps between* levels. This experiment measures the energy needed to lift an electron from a level *all the way out*. Both show that electron energies in atoms are discrete.


# The Periodic Table as a Shell Map: Periodic Trends from Zeff and Distance

## The Periodic Table as a Map of Electron Configurations

## The Periodic Table as a Map of Electron Configurations

### Advance Organizer

**Where you are.** In Chapter 4 you learned to write a ground-state electron configuration by filling orbitals from lowest energy upward (Aufbau), at most two electrons per orbital (Pauli), singly with parallel spins in equal-energy orbitals first (Hund). Chapter 5 asks a bigger question: why do elements have the properties they do, and why does the periodic table look the way it does?

**The problem this unit solves.** A configuration like $1s^2 2s^2 2p^6 3s^2 3p^4$ is a long string of symbols. The periodic table compresses that string into a single address. This unit teaches you to convert in both directions, from configuration to address and from address back to configuration, and to split every atom's electrons into two jobs: **core** and **valence**.

**Four things you will build:**

1. **Period** is the row. It tracks the shell number $n$.
2. **Block** ($s$, $p$, $d$, $f$) is the region of the table. It tracks which subshell was filled last.
3. **Group** is the column. Elements in one group share a valence configuration.
4. **Valence versus core** is the split of an atom's electrons into outer and inner.

**What this unit does not do.** It does not yet explain how any property (size, how tightly electrons are held, bonding behavior) changes across the table. That comes in the following units. Here you only learn to read the map.

---

> [!question] Entry Prediction  
> Potassium has $Z = 19$, so a neutral atom has 19 electrons. Using Aufbau, the filling order $1s, 2s, 2p, 3s, 3p, 4s, 3d, \dots$, and what you know about orbital capacity, predict:  
> (a) its configuration, (b) the highest shell number $n$ that holds electrons, and (c) how many electrons sit in that highest shell.  
> Then compare with lithium ($1s^2 2s^1$) and sodium ($1s^2 2s^2 2p^6 3s^1$). What do the *last parts* of the three configurations have in common?
>
> > [!check]- Answer & Why  
> > (a) Fill in order: $1s^2$ (2), $2s^2$ (4), $2p^6$ (10), $3s^2$ (12), $3p^6$ (18), then the 19th electron goes into $4s$ (not $3d$, because $4s$ penetrates closer to the nucleus and ends up lower in energy at this point). So K is $1s^2 2s^2 2p^6 3s^2 3p^6 4s^1$, or $[\text{Ar}]\,4s^1$.  
> > (b) The highest occupied shell is $n = 4$.  
> > (c) One electron.  
> > Li ends in $2s^1$, Na in $3s^1$, K in $4s^1$. Each has a single electron in an $s$ orbital of its outermost shell, and only the shell number changes. That repeating pattern is what a column of the periodic table records.

---

### Concrete-to-Abstract Model

#### Step 1: Concrete cases

Here are the first 20 elements of interest, written with their full configurations. Look for patterns before reading any rule.

| Element | $Z$ | Configuration | Outermost shell $n$ | Electrons in outermost shell |
| --- | --- | --- | --- | --- |
| H | 1 | $1s^1$ | 1 | 1 |
| He | 2 | $1s^2$ | 1 | 2 |
| Li | 3 | $1s^2 2s^1$ | 2 | 1 |
| C | 6 | $1s^2 2s^2 2p^2$ | 2 | 4 |
| F | 9 | $1s^2 2s^2 2p^5$ | 2 | 7 |
| Ne | 10 | $1s^2 2s^2 2p^6$ | 2 | 8 |
| Na | 11 | $[\text{Ne}]\,3s^1$ | 3 | 1 |
| P | 15 | $[\text{Ne}]\,3s^2 3p^3$ | 3 | 5 |
| Cl | 17 | $[\text{Ne}]\,3s^2 3p^5$ | 3 | 7 |
| Ar | 18 | $[\text{Ne}]\,3s^2 3p^6$ | 3 | 8 |
| K | 19 | $[\text{Ar}]\,4s^1$ | 4 | 1 |
| Ca | 20 | $[\text{Ar}]\,4s^2$ | 4 | 2 |

Two patterns stand out:

- **Down a column** (Li → Na → K, or F → Cl → Br): the *tail* of the configuration repeats ($ns^1$, or $ns^2 np^5$), and only $n$ changes.
- **Along a row** (Li → C → F → Ne): $n$ stays the same, but the number of electrons in that outer shell climbs from 1 to 8.

#### Step 2: Representational model: the table is the filling order, unrolled

The order in which subshells fill is $1s \to 2s\,2p \to 3s\,3p \to 4s\,3d\,4p \to 5s\,4d\,5p \to 6s\,4f\,5d\,6p \to \dots$. Each subshell with quantum number $l$ holds $2(2l+1)$ electrons: $s$ holds 2, $p$ holds 6, $d$ holds 10, $f$ holds 14. **Every time a new shell $n$ starts to fill, a new row of the table begins.** The width of each region of the table is the capacity of the subshell.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 250" role="img" aria-labelledby="t1" font-family="sans-serif" font-size="13">  
 <title id="t1">Block widths equal subshell capacities, periods 2 to 4 (svg_diagram)</title>  
 <text x="20" y="20" font-weight="bold">Row = shell n. Width of each block = subshell capacity 2(2l+1). (svg_diagram)</text>  
   
 <text x="20" y="62">Period 2</text>  
 <rect x="100" y="45" width="40" height="30" fill="`#cfe8ff`" stroke="#333" /><text x="104" y="65">2s (2)</text>  
 <rect x="460" y="45" width="120" height="30" fill="`#ffe0b3`" stroke="#333" /><text x="490" y="65">2p (6)</text>  
 <text x="170" y="65" fill="#555" font-size="11">(no d subshell exists in n = 2)</text>  
   
 <text x="20" y="112">Period 3</text>  
 <rect x="100" y="95" width="40" height="30" fill="`#cfe8ff`" stroke="#333" /><text x="104" y="115">3s (2)</text>  
 <rect x="460" y="95" width="120" height="30" fill="`#ffe0b3`" stroke="#333" /><text x="490" y="115">3p (6)</text>  
 <text x="170" y="115" fill="#555" font-size="11">(3d fills later, after 4s: gap stays empty here)</text>  
   
 <text x="20" y="162">Period 4</text>  
 <rect x="100" y="145" width="40" height="30" fill="`#cfe8ff`" stroke="#333" /><text x="104" y="165">4s (2)</text>  
 <rect x="140" y="145" width="320" height="30" fill="`#d9f2d9`" stroke="#333" /><text x="260" y="165">3d (10)</text>  
 <rect x="460" y="145" width="120" height="30" fill="`#ffe0b3`" stroke="#333" /><text x="490" y="165">4p (6)</text>  
   
 <text x="20" y="210">Row lengths: period 2 → 2 + 6 = 8 · period 3 → 2 + 6 = 8 · period 4 → 2 + 10 + 6 = 18</text>  
 <text x="20" y="232">Periods 6 and 7 also insert an f block (14 wide) between s and d: 2 + 14 + 10 + 6 = 32.</text>  
</svg>

#### Step 3: The abstract invariant

> **Invariant.** An element's configuration and its position in the table carry the same information.
>
> - **Period** = the highest shell number $n$ that holds electrons.
> - **Block** = the type of the *last-filled* subshell ($s$, $p$, $d$, or $f$).
> - **Group** (main groups) = determined by the number of valence electrons.

**Core versus valence.** The **valence electrons** of a main-group atom are the electrons in its outermost (highest-$n$) shell. Everything else is **core**: the electrons in inner shells, including any completely filled $d$ or $f$ subshell sitting in a lower shell. Why does this split matter? The core electrons lie, on average, closer to the nucleus and sit *between* it and the valence electrons. That is the shielding you met in Chapter 4: core electrons screen part of the nuclear charge from the electrons outside. Later chapters use the valence electrons to explain how atoms interact. For now you only need to count them correctly.

The reading procedure:

```mermaid
flowchart TD
  A["Full configuration, for example 3s2 3p4"] --> B["Find highest n that holds electrons"]
  A --> C["Find the last subshell that was filled"]
  A --> D["Count electrons in that highest shell"]
  B --> E["Period = that n"]
  C --> F["Block = s, p, d or f"]
  D --> G["Valence electrons"]
  G --> H["Group: 1 or 2 means valence count; 13 to 18 means valence count + 10"]
  A --> I["Everything not counted as valence"]
  I --> J["Core electrons, written as a noble-gas bracket"]
```

**Boundary condition.** "Group number gives the valence count" works for **main groups** only (Groups 1, 2, and 13–18). For Groups 13–18, group number minus 10 equals the valence count (for example, Group 16 has 6 valence electrons). For the $d$ block (Groups 3–12), the outer $s$ and the $d$ electrons just beneath it are both close in energy, and this simple counting does not apply. We do not use it there. **Helium** is the special case: its configuration $1s^2$ is a full shell at only 2 electrons because $n = 1$ has only one subshell. It has 2 valence electrons yet sits in Group 18 (with Ne and Ar), not in Group 2.

---

### Worked → Faded Practice + Misconception Repair

#### Worked Example: sulfur ($Z = 16$), configuration to address

**Given:** a neutral sulfur atom has 16 electrons.

**Step 1: Write the configuration.** Fill in order: $1s^2$ (2), $2s^2$ (4), $2p^6$ (10), $3s^2$ (12), then 4 more electrons into $3p$: $3p^4$ (16). Check the total: $2+2+6+2+4 = 16$ ✓. Noble-gas form: $[\text{Ne}]\,3s^2 3p^4$, because $[\text{Ne}]$ stands for $1s^2 2s^2 2p^6$ (10 electrons).

**Step 2: Period.** The highest $n$ is 3, so sulfur is in **period 3**. *Why:* a new row starts each time a new shell begins filling, so $n$ equals the row.

**Step 3: Block.** The last subshell filled is $3p$, so sulfur is in the **$p$ block**. *Why:* the table's regions are the subshells; $3p$ is the one being filled across the right-hand six columns of period 3.

**Step 4: Valence versus core.** Valence electrons are those in $n = 3$: $3s^2$ plus $3p^4$, which is $2 + 4 = 6$. The core is $[\text{Ne}]$, 10 electrons. Check: $6 + 10 = 16$ ✓.

**Step 5: Group.** Six valence electrons in a $p$-block element: group number $= 10 + 6 = $ **Group 16**.

**Result:** sulfur is period 3, $p$ block, Group 16, with 6 valence and 10 core electrons.

#### Faded Example 1: bromine ($Z = 35$), configuration to address (you finish it)

Configuration (written in filling order): $[\text{Ar}]\,4s^2 3d^{10} 4p^5$. Check: $18 + 2 + 10 + 5 = 35$ ✓.

- **Period:** highest $n$ is 4, so period 4.
- **Block:** last subshell filled is $4p$, so $p$ block.
- **Valence and core:** *your step below.*

> [!question] Faded Step  
> Bromine's $3d$ subshell is completely full ($3d^{10}$). Decide whether those 10 electrons are valence or core, then give bromine's valence count, its core description, and its group number.
>
> > [!check]- Answer & Why  
> > The $3d$ electrons have $n = 3$, which is *not* the highest occupied shell ($n = 4$). They are therefore **core**, even though $3d$ is written after $4s$. The valence electrons are those in $n = 4$: $4s^2 4p^5$, so $2 + 5 = 7$ valence electrons. The core is $[\text{Ar}]\,3d^{10}$ ($18 + 10 = 28$ electrons), and $28 + 7 = 35$ ✓. Group $= 10 + 7 = $ **Group 17**, the same group as fluorine ($2s^2 2p^5$) and chlorine ($3s^2 3p^5$). All three end in $ns^2 np^5$. The writing order of a configuration does not decide valence; the shell number $n$ does.

#### Faded Example 2: address to configuration (reverse direction)

> [!question] Faded Step  
> An unknown element is in **period 3, Group 13**. Find its valence configuration, its full noble-gas-core configuration, and its atomic number $Z$.
>
> > [!check]- Answer & Why  
> > Group 13 is a main group with $13 - 10 = 3$ valence electrons, and it is in the $p$ block. Period 3 means $n = 3$. Three valence electrons in $n = 3$ fill $3s$ first (2 electrons), then one goes into $3p$: valence configuration $3s^2 3p^1$. The core is everything below $n = 3$, which is $[\text{Ne}]$ (10 electrons). Full: $[\text{Ne}]\,3s^2 3p^1$. Electron count: $10 + 2 + 1 = 13$, so a neutral atom has $Z = 13$ (aluminum). Working backward is the same logic as working forward, just read in reverse: group gives valence count, period gives $n$, the previous noble gas gives the core.

#### Misconception Repair

**Misconception 1: "The periodic table is an arbitrary layout ordered by atomic mass."**

The table is ordered by **atomic number $Z$**, and its *shape* is the filling pattern above. If it were ordered by mass, a few elements would swap. Argon has an average atomic mass of about 39.95 u and potassium about 39.10 u. By mass, K would come before Ar, but by $Z$ (18 versus 19) argon comes first, and its configuration $[\text{Ne}]\,3s^2 3p^6$ correctly places it at the end of period 3 while K's $[\text{Ar}]\,4s^1$ begins period 4. Tellurium ($Z = 52$, about 127.6 u) and iodine ($Z = 53$, about 126.9 u) show the same reversal. Recall that average atomic mass depends on isotope abundances (Chapter 3), but $Z$ is the proton count and fixes the electron count, and electrons, filled in order, make the table's shape.

**Misconception 2: "Elements in the same period have the same number of valence electrons."**

Mix-up: periods share the **shell number**, and **groups** share the valence count. Period 2 runs Li (1 valence electron), Be (2), B (3), C (4), N (5), O (6), F (7), Ne (8): the valence count changes at every step, while $n = 2$ never does. In contrast, the column Li, Na, K shares one valence electron, and only $n$ (2, 3, 4) changes.

---

### Exit Check (Production & Transfer)

> [!question] Exit Check 1: Causal explanation  
> Period 3 contains 8 elements, but period 4 contains 18. Explain *why* from the filling order and subshell capacities, without just stating the numbers.
>
> > [!check]- Answer & Why  
> > A row of the table is the set of elements added while one shell number's subshells fill (in the order the energies dictate). Period 3 adds electrons to $3s$ (capacity 2) and $3p$ (capacity 6): $2 + 6 = 8$. Then $4s$ becomes lower in energy than $3d$ (because $4s$ penetrates nearer the nucleus), so period 4 begins with $4s$ (2), then fills $3d$ (capacity $2(2\cdot 2+1) = 10$), then $4p$ (6): $2 + 10 + 6 = 18$. The extra 10 columns are the $d$ block. Row length is the sum of the capacities of the subshells that fill during that row. (Period 2 stays at 8 because shell $n = 2$ has no $d$ subshell.)

> [!question] Exit Check 2: Novel application (unaided)  
> An element has the configuration $[\text{Kr}]\,5s^2 4d^{10} 5p^4$. Give its period, block, valence electron count, core description, group, and $Z$. ($Z$ for krypton is 36.)
>
> > [!check]- Answer & Why  
> > **Period:** highest $n$ is 5, so period 5. **Block:** last subshell filled is $5p$, so $p$ block. **Valence:** electrons in $n = 5$ are $5s^2 5p^4$, so $2 + 4 = 6$. The $4d^{10}$ electrons have $n = 4$, so they are core, and the core is $[\text{Kr}]\,4d^{10}$ ($36 + 10 = 46$ electrons). **Group:** $10 + 6 = 16$. **$Z$:** $46 + 6 = 52$, which is tellurium, the element from the mass-order exception above. The common error is counting the $4d^{10}$ as valence and getting 16 or Group 26, which doesn't exist for a main-group element; the shell-number rule avoids it.

> [!question] Exit Check 3: Boundary condition  
> Beryllium is $1s^2 2s^2$ and helium is $1s^2$. Both end in a filled $s$ subshell with 2 electrons, yet helium is placed in Group 18 above neon and Be is in Group 2. Explain why helium's placement is consistent with the rule "the table is organized by shells filling", and say what the "group number gives valence count" shortcut would wrongly predict for helium.
>
> > [!check]- Answer & Why  
> > Helium's only shell, $n = 1$, contains just one subshell ($1s$, capacity 2). Filling it with 2 electrons *completes the shell*, which is the same end-of-row situation as Ne ending period 2 ($2s^2 2p^6$, full $n = 2$ shell) and Ar ending period 3. Group 18 collects the elements that finish a row. Beryllium's $2s^2$ does not finish its shell; the $2p$ subshell is still empty. The shortcut "Group 18 means $18 - 10 = 8$ valence electrons" would wrongly give helium 8 valence electrons. Helium has exactly 2, which is why group-number counting is stated for main groups with the helium exception: the shell it fills simply cannot hold more than 2.

---

### Retention Anchors

**Core primitives**

- **Period = highest occupied $n$.** Each new row begins when a new shell starts filling.
- **Block = type of the last-filled subshell** ($s$, $p$, $d$, $f$). Widths are the capacities $2(2l+1) = 2, 6, 10, 14$.
- **Valence electrons** (main group) are those in the outermost shell; **core electrons** are all the rest, including filled inner $d$ or $f$ subshells.
- **Group** (main groups): Groups 1 and 2 → group number = valence count; Groups 13–18 → valence count = group number − 10.

**Causal edges**

- Aufbau order (set by shielding and penetration) → row lengths 2, 8, 8, 18, 18, 32, 32 → the table's shape.
- Same valence configuration ($ns^1$, $ns^2 np^5$, …) → same column.
- $Z$ fixes the electron count → ordering by $Z$ (not mass) puts every element where its configuration says it belongs.

**Boundary conditions and traps**

- Valence counting by group number is valid for **main groups only**; the $d$ block needs a more careful treatment later.
- **Helium** is Group 18 with 2 valence electrons, because $n = 1$ is full at two.
- A filled $d$ subshell in a lower shell (such as $3d^{10}$ in Br) is **core**, not valence.
- Periods share $n$; **groups** share valence count.
- This unit gives the map only. How properties *change* across rows and down columns is the subject of the next unit (ch05.it02, Effective Nuclear Charge Across Periods and Down Groups).

## Effective Nuclear Charge Across Periods and Down Groups

## Effective Nuclear Charge Across Periods and Down Groups

### Advance Organizer

**Where this fits.** Chapter 5 turns the periodic table into a prediction tool. The previous unit showed that an element's position encodes its electron configuration: the period gives the outer shell, the block gives the subshell, and the group gives the valence configuration. This unit asks a sharper question: **for two atoms, which one holds its outermost electron more tightly?**

**Two earlier ideas are the toolkit:**

- **Shielding and Zeff (ch04.it04).** An outer electron feels the nucleus's charge $+Z$ partly cancelled by the other electrons, leaving the *effective nuclear charge* $Z_{\text{eff}} \approx Z - \text{shielding}$.
- **Coulomb's law (ch00.it06).** The force between charges scales as $q_1 q_2 / r^2$: more charge means more force, and more distance means much less.

**The problem it solves.** The table has over a hundred elements, and nobody can memorize an outer-electron comparison for every pair. We want one reusable argument built from two factors.

**Three ideas introduced here:**

1. $Z_{\text{eff}}$ rises across a period, because each step adds a proton but only weak same-shell shielding.
2. $Z_{\text{eff}}$ changes little down a group, because each new inner shell adds shielding that nearly cancels the added protons.
3. The pull on an outer electron scales as $Z_{\text{eff}} / r^2$.

> [!question] Entry Prediction  
> Sodium (Z = 11) and chlorine (Z = 17) both keep their outermost electron in the **third shell**. Chlorine's nucleus has 6 more protons. Before reading on, commit to answers:  
> (a) Which atom's outer electron feels the stronger net pull from the nucleus-plus-inner-electrons system?  
> (b) Is the pull ratio roughly 1.5× (the ratio of proton counts) or something noticeably different?
>
> > [!check]- Answer & Why  
> > (a) Chlorine's outer electron is pulled harder. (b) The ratio is closer to **2.8×** than 1.5×. The ledger below shows the outer electron of Na feels only about +2.2 and that of Cl about +6.1. Both atoms have almost the same inner electron count (10 core electrons) cancelling nuclear charge. So the *difference* between Z and the shielding grows faster than Z itself. Full derivation follows.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1 — Concrete: a charge ledger for one electron

Pick one outer electron and ask what net positive charge it "sees". Think of a loudspeaker on a stage: people standing *between* you and the stage muffle the sound a lot, while people standing *beside* you muffle it much less. Electrons behave the same way.

**Pre-trained terms (one line each):**

- **Shell:** the region labelled by principal quantum number $n$ (1, 2, 3, …); higher $n$ means larger and higher energy.
- **Core electrons:** electrons in inner, filled shells.
- **Valence electrons:** the electrons in the outermost shell.
- **Shielding:** the cancelling of some of the nucleus's $+Z$ by other electrons.

**The ledger rules** (a bookkeeping recipe known as Slater's rules, a standard hand method for estimating $Z_{\text{eff}}$). For the one outer electron you are tracking:

| Other electron's location | Shielding per electron |
| --- | --- |
| Same shell as the tracked electron | 0.35 |
| One shell down | 0.85 |
| Two or more shells down | 1.00 |

$$
Z_{\text{eff}} = Z - \sum(\text{shielding})
$$

**Why the numbers decrease outward:**

- Deep core electrons sit almost entirely *between* the nucleus and the tracked electron, so they cancel nearly a full unit of charge each.
- Same-shell electrons are at about the same distance, so they are as often beside or beyond the tracked electron as between it and the nucleus, and they cancel only partly.
- The shell directly below reaches partly into the outer shell's region, which is the penetration idea from ch04.it04, so it shields a little less than fully.

These are fitted rules of thumb, so treat the outputs as good for **direction**, not for exact magnitude.

#### Step 2 — Worked Example: Na and Cl

**Goal:** the net charge felt by one outer electron of each atom.

**Sodium:** Z = 11, configuration $1s^2 2s^2 2p^6 3s^1$. Track the $3s$ electron.

1. *Same shell (n = 3):* no other electrons, so $0 \times 0.35 = 0$. (Reason: the 3s electron is alone in its shell.)
2. *One shell down (n = 2):* $2s^2 2p^6$ is 8 electrons, so $8 \times 0.85 = 6.8$.
3. *Two shells down (n = 1):* $1s^2$ is 2 electrons, so $2 \times 1.00 = 2.0$.
4. *Total shielding:* $0 + 6.8 + 2.0 = 8.8$.
5. $Z_{\text{eff}} = 11 - 8.8 = \mathbf{2.2}$.

**Chlorine:** Z = 17, configuration $1s^2 2s^2 2p^6 3s^2 3p^5$. Track one $3p$ electron.

1. *Same shell (n = 3):* 7 valence electrons in total, minus the one we track, leaves 6, so $6 \times 0.35 = 2.1$.
2. *One shell down:* $8 \times 0.85 = 6.8$ (same core layer as sodium).
3. *Two shells down:* $2 \times 1.00 = 2.0$.
4. *Total shielding:* $2.1 + 6.8 + 2.0 = 10.9$.
5. $Z_{\text{eff}} = 17 - 10.9 = \mathbf{6.1}$.

**Compare with Coulomb.** The pull on the electron is $F = k\,(Z_{\text{eff}}\,e)(e)/r^2$. Both outer electrons are in shell $n = 3$, so we treat $r$ as the same for this comparison. (The next unit measures how the distance actually shifts; here we use only the shell label.) Then $k$, $e$ and $r^2$ cancel in the ratio:

$$
\frac{F_{\text{Cl}}}{F_{\text{Na}}} \approx \frac{6.1}{2.2} \approx 2.8
$$

Notice that the proton ratio is only $17/11 \approx 1.5$, yet the pull ratio is about 2.8. Shielding removes a large, nearly constant chunk of $Z$ from both atoms, so what is left changes proportionally much more.

#### Step 3 — Representational: the whole of period 3

Across period 3, the core is identical for every atom (10 electrons, shielding 8.8 in total). Only $Z$ and the number of valence electrons $v$ change, so shielding $= 8.8 + 0.35(v-1)$.

| Atom | Z | v | Shielding | $Z_{\text{eff}}$ |
| --- | --- | --- | --- | --- |
| Na | 11 | 1 | 8.80 | 2.20 |
| Mg | 12 | 2 | 9.15 | 2.85 |
| Al | 13 | 3 | 9.50 | 3.50 |
| Si | 14 | 4 | 9.85 | 4.15 |
| P | 15 | 5 | 10.20 | 4.80 |
| S | 16 | 6 | 10.55 | 5.45 |
| Cl | 17 | 7 | 10.90 | 6.10 |
| Ar | 18 | 8 | 11.25 | 6.75 |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 540 270" role="img" aria-label="Bar chart of model Zeff for period 3 elements rising in equal steps">  
 <title>Zeff on the outer electron across period 3 (svg_diagram)</title>  
 <line x1="40" y1="210" x2="530" y2="210" stroke="currentColor" stroke-width="1.5" />  
 <rect x="50" y="148" width="40" height="62" fill="`#3b7dd8`" fill-opacity="0.85" />  
 <rect x="110" y="130" width="40" height="80" fill="`#3b7dd8`" fill-opacity="0.85" />  
 <rect x="170" y="112" width="40" height="98" fill="`#3b7dd8`" fill-opacity="0.85" />  
 <rect x="230" y="94" width="40" height="116" fill="`#3b7dd8`" fill-opacity="0.85" />  
 <rect x="290" y="76" width="40" height="134" fill="`#3b7dd8`" fill-opacity="0.85" />  
 <rect x="350" y="57" width="40" height="153" fill="`#3b7dd8`" fill-opacity="0.85" />  
 <rect x="410" y="39" width="40" height="171" fill="`#3b7dd8`" fill-opacity="0.85" />  
 <rect x="470" y="21" width="40" height="189" fill="`#3b7dd8`" fill-opacity="0.85" />  
 <g font-size="13" text-anchor="middle" fill="currentColor">  
 <text x="70" y="143">2.20</text><text x="130" y="125">2.85</text>  
 <text x="190" y="107">3.50</text><text x="250" y="89">4.15</text>  
 <text x="310" y="71">4.80</text><text x="370" y="52">5.45</text>  
 <text x="430" y="34">6.10</text><text x="490" y="16">6.75</text>  
 <text x="70" y="228">Na</text><text x="130" y="228">Mg</text>  
 <text x="190" y="228">Al</text><text x="250" y="228">Si</text>  
 <text x="310" y="228">P</text><text x="370" y="228">S</text>  
 <text x="430" y="228">Cl</text><text x="490" y="228">Ar</text>  
 <text x="280" y="255">Each step right: +1 proton (+1.00), +1 same-shell electron (−0.35) → net +0.65</text>  
 </g>  
</svg>

**Why every step is +0.65:** each element to the right adds one proton (+1.00) and one electron in the same shell, which shields only 0.35. The net gain is $1.00 - 0.35 = 0.65$. That is idea 1: **$Z_{\text{eff}}$ rises across a period because same-shell shielding is weak.**

#### Step 4 — Representational: down a group

Now hold the group fixed and add whole shells. Each full ledger below tracks one outer electron.

| Atom | Z | Same shell (×0.35) | One shell down (×0.85) | Deeper (×1.00) | Total shielding | $Z_{\text{eff}}$ |
| --- | --- | --- | --- | --- | --- | --- |
| Li | 3 | 0 | 2 → 1.70 | 0 | 1.70 | 1.30 |
| Na | 11 | 0 | 8 → 6.80 | 2 → 2.00 | 8.80 | 2.20 |
| F | 9 | 6 → 2.10 | 2 → 1.70 | 0 | 3.80 | 5.20 |
| Cl | 17 | 6 → 2.10 | 8 → 6.80 | 2 → 2.00 | 10.90 | 6.10 |
| Br | 35 | 6 → 2.10 | 18 → 15.30 | 10 → 10.00 | 27.40 | 7.60 |

**Reading the table:** from Cl to Br, $Z$ jumps by 18 but total shielding jumps by 16.5, so $Z_{\text{eff}}$ moves only from 6.1 to 7.6. The added protons are almost entirely cancelled by the 18 added core electrons. That is idea 2: **$Z_{\text{eff}}$ changes little down a group.** Compare Cl→Br: $Z$ rises by about 106% while $Z_{\text{eff}}$ rises about 25%.

**The small leftover** comes from the 18 electrons of the shell below counting only 0.85 each, and from the $3d$ electrons that first appear in bromine's core, which shield imperfectly. This is the *d-block insertion bump* from the boundary conditions below.

**A caution on magnitudes:** different calculation methods disagree on the exact numbers, which is why this unit trusts directions only.

#### Step 5 — Abstract invariant

For an outer electron in shell $n$ at typical distance $r$:

$$
\text{pull} \;\propto\; \frac{Z_{\text{eff}}}{r^2}
$$

- **Across a period:** the shell is fixed, so the comparison is $Z_{\text{eff}}$ alone, and it rises.
- **Down a group:** $Z_{\text{eff}}$ is nearly fixed, so the comparison is $r$ alone, which is set by the shell label $n$. Higher $n$ means a larger, farther shell, so the pull is weaker.
- **Diagonal comparisons:** both factors matter and you must weigh them against each other.

> [!question] Faded Example 1 — Mg vs S (finish the ledger)  
> Mg is done for you: Z = 12, $3s^2$, same shell $1 \times 0.35 = 0.35$, one shell down $8 \times 0.85 = 6.8$, deeper $2 \times 1.00 = 2.0$, total 9.15, $Z_{\text{eff}} = 2.85$.  
> Now write the ledger for S (Z = 16, $3s^2 3p^4$) and say which outer electron is pulled harder and by roughly what factor.
>
> > [!check]- Answer & Why  
> > S: same shell has 5 other electrons, $5 \times 0.35 = 1.75$; one shell down $6.8$; deeper $2.0$; total $10.55$; $Z_{\text{eff}} = 16 - 10.55 = 5.45$. Both are in shell $n = 3$, so $r$ cancels and S wins: $5.45 / 2.85 \approx 1.9$. Mechanism: S has 4 more protons than Mg, but the 4 extra same-shell electrons cancel only $4 \times 0.35 = 1.4$ of that.

> [!question] Faded Example 2 — Na vs K (more of it is yours)  
> Na has $Z_{\text{eff}} = 2.2$ (from the worked example). K has Z = 19 and configuration $[\text{Ar}]\,4s^1$. Write K's ledger by yourself, then decide which atom's outer electron is pulled harder, and name the deciding factor.
>
> > [!check]- Answer & Why  
> > K: same shell, none, so 0; one shell down is the third shell $3s^2 3p^6$, so $8 \times 0.85 = 6.8$; deeper is $1s^2 2s^2 2p^6$, so $10 \times 1.00 = 10.0$; total 16.8; $Z_{\text{eff}} = 19 - 16.8 = 2.2$. The $Z_{\text{eff}}$ values are equal, so $Z_{\text{eff}}/r^2$ is decided by $r$. K's outer electron is in $n = 4$, farther out than Na's in $n = 3$, so **Na's** electron is pulled harder. K gained 8 protons over Na and 8 shell-3 electrons shield them almost exactly.

> [!question] Faded Example 3 — F vs I (you do the whole argument)  
> F has $Z_{\text{eff}} = 5.2$ (table above) with its outer electron in $n = 2$. Iodine has Z = 53, configuration $[\text{Kr}]\,4d^{10}\,5s^2 5p^5$, outer electron in $n = 5$. Write iodine's ledger, then argue which outer electron is pulled harder. For the distance factor, assume iodine's outer electron is *at least twice* as far out as fluorine's. (In hydrogen's Bohr model, size grows as $n^2$, so $n = 5$ versus $n = 2$ would be about 6×. For many-electron atoms the exact factor differs but the direction holds [Inference]; "at least 2×" is deliberately conservative.)
>
> > [!check]- Answer & Why  
> > I: same shell $6 \times 0.35 = 2.1$; one shell down (4th shell: $4s^2 4p^6 4d^{10}$ = 18) $\times 0.85 = 15.3$; deeper (shells 1–3: $2 + 8 + 18 = 28$) $\times 1.00 = 28$; total 45.4; $Z_{\text{eff}} = 53 - 45.4 = 7.6$. Then
> >
> > $$
> > \frac{F_{\text{F}}}{F_{\text{I}}} = \frac{5.2}{7.6}\left(\frac{r_{\text{I}}}{r_{\text{F}}}\right)^2 \ge 0.68 \times 4 \approx 2.7
> > $$
> >
> > Fluorine's outer electron is pulled harder. $Z_{\text{eff}}$ grows by only ~1.5× while Z grows ~6×, and the $r^2$ in the denominator punishes the much farther shell.

---

### First-Principles Mechanism & Misconceptions

**The causal chain.** Electrons are negative, so the electrons between the nucleus and your tracked electron cancel part of the nuclear charge (like charges repel, unlike attract; net charge is signed addition). Two bookkeeping facts then explain every trend above:

- **Within one shell,** adding an element adds one proton (+1) and one electron that shields only partly (−0.35).
- **Adding a new shell** adds many protons and an almost equal number of electrons *beneath* the outer electron, which shield nearly fully.

So $Z_{\text{eff}}$ climbs steadily across a period and creeps down a group, while $r$ jumps whenever $n$ goes up.

**Boundary conditions:**

- **Reliable for directions, not magnitudes.** The 0.35, 0.85 and 1.00 values are fitted shortcuts.
- **d- and f-block insertions weaken shielding.** The first row after a filled d subshell (such as Br after the $3d$ electrons) gets a larger $Z_{\text{eff}}$ than simple core counting predicts. The ledger's 0.85 for the shell below partly captures this.
- **Subshell detail is averaged.** The ledger lumps $s$ and $p$ together, but $s$ penetrates more than $p$, so a specific $2s$ electron feels a slightly different charge than a $2p$ electron.
- **Close calls fail.** When $Z_{\text{eff}}$ rises and the shell number rises together, the two effects can nearly cancel and the shell label alone cannot decide. Cl versus Br is the example (see the exit check).

> [!question] Misconception 1 — Predict  
> A student says: "Bromine has 35 protons and chlorine has 17, so bromine's outer electron must be pulled about twice as hard." Predict what is wrong with this claim before opening the answer.
>
> > [!check]- Refute & Repair  
> > **Refute:** Bromine also has 18 more *core* electrons (the full $3d^{10} 3s^2 3p^6$ layer plus shells below), and they cancel almost all of the 18 extra protons. The ledger gives $Z_{\text{eff}}$ of 7.6 for Br versus 6.1 for Cl: about 1.25×, not 2×. And the distance to bromine's 4th shell works against it. **Repair:** replace "more protons means more pull" with "more protons *minus the electrons in the way* means more pull, divided by distance squared."

> [!question] Misconception 2 — Predict  
> A student says: "The effective nuclear charge on sodium's outer electron is Z, which is +11." Use the Na ledger to test this.
>
> > [!check]- Refute & Repair  
> > **Refute:** The ledger gives about +2.2, only a fifth of Z, because 10 core electrons sit between the nucleus and the 3s electron. Even for Cl the outer electron feels about 6.1 of the +17 (roughly 36%). **Repair:** $Z$ is the *nucleus's* charge; $Z_{\text{eff}}$ is the *net charge one outer electron feels* after shielding. They are never equal for an electron with inner electrons beneath it.

---

### Contrasting Cases

| Pair | Same shell? | $Z_{\text{eff}}$ (ledger) | Deciding factor | Verdict |
| --- | --- | --- | --- | --- |
| Na vs Cl | Yes ($n = 3$) | 2.2 vs 6.1 | $Z_{\text{eff}}$ alone | Cl pulled ~2.8× harder |
| Na vs K | No ($n = 3$ vs 4) | 2.2 vs 2.2 | $r$ alone | Na pulled harder |
| F vs I | No ($n = 2$ vs 5) | 5.2 vs 7.6 | Both; $r^2$ outweighs the $Z_{\text{eff}}$ gain | F pulled harder |
| **Non-example:** "I (Z = 53) vs F (Z = 9), so I is pulled ~6× harder" | — | uses Z, not $Z_{\text{eff}}$ | Ignores 45.4 units of shielding and the farther shell | **Invalid reasoning** (opposite of the correct verdict) |

**Pattern:** same shell → compare $Z_{\text{eff}}$; same $Z_{\text{eff}}$ → compare shell distance; both differ → weigh the $Z_{\text{eff}}$ ratio against the *square* of the distance ratio.

```mermaid
flowchart TD
  A["Pick the two outer electrons"] --> B{"Same shell n?"}
  B -- "Yes" --> C["Compare Zeff from the ledger: larger Zeff = stronger pull"]
  B -- "No" --> D{"Are the Zeff values about equal?"}
  D -- "Yes" --> E["Compare shell distance: smaller n = nearer = stronger pull"]
  D -- "No" --> F["Compare Zeff ratio against (r ratio) squared"]
  F --> G{"Shells far apart?"}
  G -- "Yes" --> H["Distance squared usually wins: call it"]
  G -- "No, adjacent shells" --> I["Model cannot call it reliably: need measured distances"]
```

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> (a) Explain, using the numbers 1.00 and 0.35, why $Z_{\text{eff}}$ rises by about 0.65 for each element across period 3. (b) Why do core electrons shield more per electron than same-shell electrons?
>
> > [!check]- Answer & Why  
> > (a) Each step adds one proton (+1.00) and one same-shell electron that shields only 0.35, so the net gain is 0.65. (b) Core electrons lie mostly between the nucleus and the outer electron, so they cancel charge almost fully. Same-shell electrons are at about the same distance, equally often beside or beyond the tracked electron rather than between it and the nucleus, so they cancel only partly.

> [!question] 2. Discrimination  
> For each pair, say which outer electron is pulled harder and what decides it. (a) Si vs Cl. (b) Mg vs Ca (Ca: Z = 20, $[\text{Ar}]\,4s^2$). (c) Cl vs Br: can the ledger alone settle it?
>
> > [!check]- Answer & Why  
> > (a) Both $n = 3$. $Z_{\text{eff}}$ is 4.15 vs 6.10, so **Cl**, by $Z_{\text{eff}}$. (b) Ca ledger: same shell $1 \times 0.35 = 0.35$, one shell down $8 \times 0.85 = 6.8$, deeper $10 \times 1.00 = 10$, total 17.15, $Z_{\text{eff}} = 2.85$, equal to Mg's. So distance decides: Ca's outer shell is $n = 4$ vs Mg's $n = 3$, so **Mg** is pulled harder. (c) No. $Z_{\text{eff}}$ is 6.1 vs 7.6 (up 25%) while the shell goes from $n = 3$ to 4. Cl wins only if $r_{\text{Br}}/r_{\text{Cl}} > \sqrt{1.25} \approx 1.12$, and the shell label alone cannot show that. This is an adjacent-shell close call; we need actual distances, which the next unit provides.

> [!question] 3. Novel transfer  
> Which outer electron is pulled harder, that of nitrogen (Z = 7, $1s^2 2s^2 2p^3$) or aluminium (Z = 13, $[\text{Ne}]\,3s^2 3p^1$)? Show the ledgers.
>
> > [!check]- Answer & Why  
> > N: same shell $4 \times 0.35 = 1.40$; one shell down $2 \times 0.85 = 1.70$; total 3.10; $Z_{\text{eff}} = 3.9$. Al: same shell $2 \times 0.35 = 0.70$; one shell down $8 \times 0.85 = 6.8$; deeper $2.0$; total 9.50; $Z_{\text{eff}} = 3.5$. $Z_{\text{eff}}$ is slightly higher for N, *and* N's outer electron is in $n = 2$, nearer than Al's in $n = 3$. Both factors favour **N**, even though Al has nearly twice the protons. This is the "more protons" misconception failing.

> [!question] 4. Spiral link (Coulomb's law and shielding)  
> An outer electron feels $Z_{\text{eff}} = 6.1$ at a distance $r$. (a) With $Z_{\text{eff}}$ unchanged but the distance now $1.5r$, by what factor does the pull change? (b) With $Z_{\text{eff}} = 7.6$ and distance $1.5r$, what is the pull relative to the original?
>
> > [!check]- Answer & Why  
> > (a) Pull scales as $1/r^2$, so $1/1.5^2 = 1/2.25 \approx 0.44$: the pull falls by more than half. (b) $\dfrac{7.6}{6.1} \times \dfrac{1}{2.25} \approx 1.25 \times 0.44 \approx 0.55$. A 25% gain in effective charge cannot beat a 50% increase in distance, because distance enters squared.

---

### Retention Anchors

**Lean primitives**

- $Z_{\text{eff}} = Z - \text{shielding}$: net charge felt by one outer electron.
- Ledger: same shell 0.35, one shell down 0.85, deeper 1.00 per electron (directional rules of thumb).
- Pull on an outer electron $\propto Z_{\text{eff}} / r^2$, with $r$ tied to the shell number $n$.

**Causal edges**

- Across a period: +1 proton, +1 weakly shielding same-shell electron → $Z_{\text{eff}}$ rises ≈ 0.65 per step.
- Down a group: added protons ≈ cancelled by added core electrons → $Z_{\text{eff}}$ nearly flat, while the shell number (distance) grows.
- Same shell → compare $Z_{\text{eff}}$; same $Z_{\text{eff}}$ → compare shell distance; both differ → $Z_{\text{eff}}$ ratio against $(r \text{ ratio})^2$.
- d- and f-block insertions weaken shielding, bumping $Z_{\text{eff}}$ up; adjacent-shell close calls need measured distances.

**Refuted misconceptions**

- "More protons always means a stronger pull" fails because core electrons shield (Br has 35 protons, yet Cl is not out-pulled by anything like 2×).
- "$Z_{\text{eff}}$ is $Z$" fails because the Na outer electron feels about +2.2, not +11.

## Atomic and Ionic Radius

## Atomic and Ionic Radius

### Advance Organizer

**Where this fits.** Chapter 5 treats the periodic table as a map of shells. Last unit gave each element one number, **Zeff** (effective nuclear charge). Zeff is the net pull an outer electron really feels, roughly the nuclear charge $Z$ minus the shielding from other electrons. It rises across a period and stays nearly flat down a group.

**What problem this unit solves.** Zeff is hard to observe, but size is something you can measure and rank. This unit turns the shell map into answers to "which is bigger, and why?", for atoms and for ions.

**Three new ideas (and nothing else):**

1. Radius shrinks across a period and grows down a group.
2. Positive ions are smaller, and negative ions larger, than the atoms they came from.
3. For ions with the same number of electrons, radius falls as $Z$ rises.

**Terms we will use, pre-trained:**

- **Picometer (pm):** $1\ \text{pm} = 10^{-12}\ \text{m}$, so $100\ \text{pm} = 1\times10^{-10}\ \text{m}$. Atoms are a few hundred pm across.
- **Cation:** a positive ion (more protons than electrons).
- **Anion:** a negative ion (more electrons than protons).
- **Parent atom:** the neutral atom an ion was made from, with the same $Z$.
- **Isoelectronic:** having the same number of electrons ("iso" = same).

**Why "radius" needs a definition.** An electron cloud has no sharp edge (you built this picture from repeated position snapshots in the orbital unit). So "size" is defined by a measurement: take a distance between two nuclei and take a share of it. In this unit, atom radii are **covalent radii**: half the distance between the nuclei of two identical atoms joined in a molecule. Ion radii are the standard table values for an ion surrounded by six neighbors in a crystal. All values are rounded, and treat them as 2–3 significant figures.

> [!question] Entry Prediction  
> Sodium (Na, $Z=11$) and chlorine (Cl, $Z=17$) sit in the same period, so their outermost electrons are in the same shell, $n=3$.
>
> 1. Which neutral atom do you predict is larger, Na or Cl?
> 2. If Na loses its one outermost electron to become Na⁺, does it grow, shrink, or stay about the same?
> 3. If Cl gains one electron into that same shell to become Cl⁻, does it grow, shrink, or stay about the same?
>
> Commit to all three before opening the answer.

> [!check]- Answer & Why
>
> 1. **Na is larger** (about 166 pm vs 102 pm). Cl has more protons and more electrons, but the extra protons pull the same $n=3$ shell inward.
> 2. **Na⁺ shrinks sharply** (about 102 pm). Removing the $3s$ electron leaves no occupied $n=3$ shell, and the remaining electrons feel the same 11 protons with fewer electrons around.
> 3. **Cl⁻ grows** (about 181 pm). The extra electron goes into the same shell and repels its neighbors, so the net pull per electron weakens.
>
> If you guessed that more protons or electrons means "bigger", the rest of this unit repairs that.

### Intuition to Formalism (Concreteness Fading)

**Stage 1 – Concrete: a fuzzy thing with a measured size.** Think of a puff of fog around a lamp. It thins out smoothly, so you cannot point to its edge. To give it a "radius" you must pick a rule, such as "the distance where the glow drops below some level." Different rules give different radii for the same fog.

An atom's outer electron cloud behaves the same way. Two things move the cloud inward or outward:

- **The shell number $n$.** A higher-$n$ shell has its cloud centered farther from the nucleus. This is the confined-wave idea: a bigger standing-wave pattern needs more room.
- **The pull, Zeff.** The outer-electron attraction scales as $Z_{\text{eff}}/r^2$. A stronger pull draws the cloud inward.

**Stage 2 – Representational: three data tables.** Zeff values are standard estimates and approximate.

**Period 3 atoms (same shell, $n=3$)**

| Atom | $Z$ | Zeff (≈) | Radius (pm) |
| --- | --- | --- | --- |
| Na | 11 | 2.20 | 166 |
| Mg | 12 | 2.85 | 141 |
| Al | 13 | 3.50 | 121 |
| Si | 14 | 4.15 | 111 |
| P | 15 | 4.80 | 107 |
| S | 16 | 5.45 | 105 |
| Cl | 17 | 6.10 | 102 |

**Period 2 atoms (same shell, $n=2$)**

| Atom | Li | Be | B | C | N | O | F |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Zeff (≈) | 1.30 | 1.95 | 2.60 | 3.25 | 3.90 | 4.55 | 5.20 |
| Radius (pm) | 128 | 96 | 84 | 76 | 71 | 66 | 57 |

**Group 1 atoms (one outer electron each, new shell each row)**

| Atom | Outer shell $n$ | Zeff (≈) | Radius (pm) |
| --- | --- | --- | --- |
| Li | 2 | 1.30 | 128 |
| Na | 3 | 2.20 | 166 |
| K | 4 | 2.20 | 203 |
| Rb | 5 | 2.20 | 220 |
| Cs | 6 | 2.20 | 244 |

Group 17 follows the same pattern: F 57, Cl 102, Br 120, I 139 pm. There Zeff creeps up modestly (about 5 to 8), but the added shell wins.

**Stage 3 – Abstract: the invariant rule.**

$$
\text{radius} \uparrow \text{ with } n \qquad\text{and}\qquad \text{radius} \downarrow \text{ with } Z_{\text{eff}}
$$

- **Across a period:** $n$ stays the same and Zeff rises, so radius shrinks.
- **Down a group:** $n$ increases and Zeff is about flat, so radius grows.

**Ranking procedure:**

1. Count protons and electrons. For ions, recompute the electron arrangement.
2. Find the outermost occupied shell $n$ and estimate Zeff on those electrons.
3. If only one factor differs, it decides. If both differ, they compete, and you need data (see Contrasting Cases).

```mermaid
flowchart LR
  A["Down a group: new shell added, n up, core electrons shield, Zeff about flat"] --> R1["Radius grows"]
  B["Across a period: n same, Z up, same-shell shielding weak, Zeff up"] --> R2["Radius shrinks"]
  C["Remove electrons: shell empties and/or less repulsion, Zeff up"] --> R3["Cation smaller than parent atom"]
  D["Add electrons to same shell: more repulsion, Zeff down"] --> R4["Anion larger than parent atom"]
  E["Same electron count, more protons: Zeff up"] --> R5["Isoelectronic series: radius falls as Z rises"]
```

#### Worked Example 1 – Rank Mg, Na, K from smallest to largest

1. **Shells.** Na is $3s^1$, so $n=3$. Mg is $3s^2$, so $n=3$. K is $4s^1$, so $n=4$.
2. **K versus Na.** Both have one outer electron shielded by a full core, so their Zeff is about equal (≈2.2). Only $n$ differs, and K has the higher $n$. K is the largest.
3. **Na versus Mg.** Both are in $n=3$, so Zeff decides. Na has 2.20 and Mg has 2.85. Mg's stronger pull draws the same shell inward, so Mg is smaller.
4. **Result.** Mg < Na < K.
5. **Check against data.** 141 < 166 < 203 pm. ✓

#### Worked Example 2 – Na → Na⁺ and Cl → Cl⁻

**Sodium.** Take a Na atom and remove one electron.

|  | Protons | Electrons | Arrangement | Outermost $n$ | Zeff on outermost electrons |
| --- | --- | --- | --- | --- | --- |
| Na | 11 | 11 | $1s^2 2s^2 2p^6 3s^1$ | 3 | ≈2.20 |
| Na⁺ | 11 | 10 | $1s^2 2s^2 2p^6$ | 2 | ≈6.85 |

Two effects point the same way. The $n=3$ shell is gone, and the same 11 protons now pull on fewer electrons.

$$
\frac{166-102}{166}\times100 \approx 39\%\ \text{smaller}
$$

**Chlorine.** Take a Cl atom and add one electron.

|  | Protons | Electrons | Arrangement | Outermost $n$ | Zeff (≈) |
| --- | --- | --- | --- | --- | --- |
| Cl | 17 | 17 | $\dots 3s^2 3p^5$ | 3 | 6.10 |
| Cl⁻ | 17 | 18 | $\dots 3s^2 3p^6$ | 3 | 5.75 |

The shell does not change. The new electron sits in $n=3$ and repels the other $n=3$ electrons, so each feels less net pull and the cloud swells.

$$
\frac{181-102}{102}\times100 \approx 77\%\ \text{larger}
$$

*Caveat:* the atom and ion radii come from different measurement conventions, so read the percentages as direction and rough size, not precise ratios.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 240" width="100%" role="img">  
<title>(svg_diagram) Na, Na⁺, Cl, Cl⁻ drawn to scale (1 px = 2 pm) as soft-edged clouds with no sharp boundary</title>  
<circle cx="95" cy="105" r="83" fill="url(#cloudNa)" />  
<circle cx="255" cy="105" r="51" fill="url(#cloudNa)" />  
<circle cx="380" cy="105" r="51" fill="url(#cloudCl)" />  
<circle cx="520" cy="105" r="90" fill="url(#cloudCl)" />  
<circle cx="95" cy="105" r="3" fill="currentColor" />  
<circle cx="255" cy="105" r="3" fill="currentColor" />  
<circle cx="380" cy="105" r="3" fill="currentColor" />  
<circle cx="520" cy="105" r="3" fill="currentColor" />  
<text x="95" y="218" text-anchor="middle" font-size="14" fill="currentColor">Na 166 pm</text>  
<text x="255" y="218" text-anchor="middle" font-size="14" fill="currentColor">Na⁺ 102 pm</text>  
<text x="380" y="218" text-anchor="middle" font-size="14" fill="currentColor">Cl 102 pm</text>  
<text x="520" y="218" text-anchor="middle" font-size="14" fill="currentColor">Cl⁻ 181 pm</text>  
</svg>

*Dots mark nuclei. The fading edges are deliberate: the cloud has no boundary, and the radius is a convention.*

#### Worked Example 3 – The isoelectronic series (all 10 electrons)

N³⁻, O²⁻, F⁻, Na⁺, Mg²⁺, and Al³⁺ all have exactly 10 electrons, arranged $1s^2 2s^2 2p^6$. Because the electron arrangement is identical, the shielding is identical (about 4.15). Only the number of protons changes.

| Ion | $Z$ | Electrons | Zeff ≈ $Z - 4.15$ | Radius (pm) |
| --- | --- | --- | --- | --- |
| N³⁻ | 7 | 10 | 2.85 | 146 |
| O²⁻ | 8 | 10 | 3.85 | 140 |
| F⁻ | 9 | 10 | 4.85 | 133 |
| Na⁺ | 11 | 10 | 6.85 | 102 |
| Mg²⁺ | 12 | 10 | 7.85 | 72 |
| Al³⁺ | 13 | 10 | 8.85 | 54 |

Reading the table:

1. Same electrons, same $n=2$ shell, same shielding.
2. Every extra proton raises Zeff by one full unit.
3. A stronger pull on the same cloud shrinks it.

So the order is O²⁻ > F⁻ > Na⁺ > Mg²⁺, and radius falls steadily as $Z$ rises.

#### Faded Example 1 – Mg versus Mg²⁺ (fill the blanks)

> [!question] Faded Step  
> Mg has 12 protons. Complete each step.
>
> 1. Mg has ___ electrons. Mg²⁺ has ___ electrons.
> 2. Outermost occupied shell of Mg: $n=$ ___. Of Mg²⁺: $n=$ ___.
> 3. Zeff on the outermost electrons: Mg ≈ 2.85. Is Mg²⁺'s Zeff larger or smaller?
> 4. Which is smaller, and what does it mean for the ranking?

> [!check]- Answer & Why
>
> 1. Mg has 12 electrons ($1s^2 2s^2 2p^6 3s^2$). Mg²⁺ has 10 (charge = protons − electrons, so $+2 = 12 - 10$).
> 2. Mg: $n=3$. Mg²⁺: $n=2$.
> 3. Larger. The Mg²⁺ Zeff is about $12 - 4.15 = 7.85$, because the same 12 protons now pull on 10 electrons in a lower shell.
> 4. **Mg²⁺ is much smaller** (about 72 pm vs 141 pm). Both levers push the same way: the outer shell is gone and the pull per electron is stronger.

#### Faded Example 2 – A new isoelectronic series

> [!question] Faded Step  
> S²⁻ ($Z=16$), Cl⁻ ($Z=17$), K⁺ ($Z=19$), and Ca²⁺ ($Z=20$) are all isoelectronic.
>
> 1. How many electrons does each have?
> 2. These have the same arrangement, so assume the same shielding of about 11.25. Compute Zeff = $Z - 11.25$ for each.
> 3. Rank them from smallest to largest radius.

> [!check]- Answer & Why
>
> 1. Each has 18 electrons ($1s^2 2s^2 2p^6 3s^2 3p^6$).
> 2. S²⁻: 4.75. Cl⁻: 5.75. K⁺: 7.75. Ca²⁺: 8.75.
> 3. **Ca²⁺ < K⁺ < Cl⁻ < S²⁻.** Same electrons and same shell, so the larger Zeff gives the smaller cloud. Data: about 100 < 138 < 181 < 184 pm. ✓ The tiny Cl⁻/S²⁻ gap shows the trend is real but approximate.

### First-Principles Mechanism & Misconceptions

**Why each trend happens.**

- **Across a period.** Each step adds one proton and one electron to the same shell. The added electron shields its same-shell neighbors only weakly, about 0.35 per electron. The added proton adds a full +1. So Zeff climbs by about 0.65 per step, and the cloud is drawn inward.
- **Down a group.** Each step adds a whole new shell farther out. The inner electrons shield the outermost electron almost completely, so Zeff barely changes. A higher $n$ with the same pull means a larger cloud.
- **Cations (remove electrons).** Either the whole outer shell empties, as in Na⁺, or there is less electron–electron repulsion in the shell. Both raise the net pull per remaining electron.
- **Anions (add electrons).** The new electron joins the same shell and adds repulsion among its electrons, so Zeff drops and the cloud swells.

> [!question] Predict → Refute → Repair: "More protons or electrons means a bigger atom"  
> **Predict.** A student claims Cl is bigger than Na because Cl has 17 protons and 17 electrons versus 11 and 11. Using Zeff, predict which is really bigger and explain what breaks in the student's reasoning.

> [!check]- Answer & Why  
> **Refute.** Na (166 pm) is bigger than Cl (102 pm). From Na to Cl, 6 protons and 6 electrons were added, but the electrons all went into the same $n=3$ shell, where they shield each other weakly. Zeff rose from about 2.20 to about 6.10.
>
> **Repair.** Size is set by *which shell* the outer electrons are in and by the *net* pull on them, not by counting particles. Adding protons and electrons together across a period shrinks the atom.

> [!question] Predict → Refute → Repair: "An atom is a hard sphere with one radius"  
> **Predict.** If a Cl atom were a hard ball, it would have one radius. The covalent radius of Cl is 102 pm. When two Cl atoms in neighboring molecules are pressed together without being joined, each Cl takes up about 175 pm. What does this say about the hard-sphere picture?

> [!check]- Answer & Why  
> **Refute.** The same atom gives two different "radii" because the cloud has no edge. Pressing joined atoms together overlaps their clouds, while pressing unjoined atoms stops sooner.
>
> **Repair.** The atom is a fuzzy probability cloud, and a radius is a **convention** tied to how it was measured. Compare radii only within one convention.

**Boundary conditions.**

- Covalent, ionic, and "unjoined-contact" (van der Waals) radii are different measuring rules. Never mix them for precise numbers.
- Ion radii shift a little with the number of neighbors around the ion. Values here assume six.
- The noble gases are left out of the atom tables because they barely join to other atoms, so the covalent-radius method does not apply.
- Past the d-block and f-block, trends weaken. Across the d-block, radii change only slightly. After the f-block, atoms are almost as small as the atom above them (the **lanthanide contraction**), because f electrons shield poorly. The rules here are cleanest for the main-group elements.

### Contrasting Cases

| Case | Change | Outer shell $n$ | Zeff on outer electrons | Net result |
| --- | --- | --- | --- | --- |
| **A: cation** Na → Na⁺ | 11 e⁻ → 10 e⁻ | 3 → 2 | 2.20 → 6.85 | **Much smaller** (≈39%) |
| **B: anion** Cl → Cl⁻ | 17 e⁻ → 18 e⁻ | 3 → 3 | 6.10 → 5.75 | **Larger** (≈77%) |
| **C: isoelectronic** F⁻ vs Mg²⁺ | both 10 e⁻, $Z$: 9 vs 12 | 2 and 2 | 4.85 vs 7.85 | **Mg²⁺ smaller** (72 vs 133 pm) |
| **Non-example: "shell number alone decides"** Li vs Cl | 3 vs 17 protons | 2 vs 3 | 1.30 vs 6.10 | **Li is larger** (128 vs 102 pm) |

**What the cases teach.**

- In A, both levers act together (the shell vanishes and Zeff rises), so the shrink is large.
- In B, only Zeff changes (the shell stays the same), so the swell is real but smaller in absolute terms.
- In C, only $Z$ changes, so the rule is clean.
- In the non-example, Cl's higher shell number would suggest it is larger. But Cl's Zeff is more than four times Li's, and that pull wins. When **both** $n$ and Zeff differ, the two effects compete and "pick the higher shell" is unsafe. Use same-shell or same-group comparisons, or check data.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In two or three sentences, explain with $n$ and Zeff why radius **falls** from Na to Cl, and why it **rises** from Li to Cs.

> [!check]- Answer & Why  
> From Na to Cl, $n$ stays at 3 while Z increases and the added electrons shield each other poorly. Zeff rises (≈2.20 → 6.10), so the cloud is pulled inward. From Li to Cs, each step adds a new shell (higher $n$) and the inner shells shield nearly completely, so Zeff stays about flat (≈2.2). The only lever that changes is $n$, so the cloud sits farther out.

> [!question] 2. Discrimination  
> For each, say which is **smaller** and name the lever(s):
>
> (a) K vs K⁺  
> (b) Br vs Br⁻  
> (c) Li ($n=2$, Zeff ≈ 1.30) vs Cl ($n=3$, Zeff ≈ 6.10). Can the shell number alone decide?

> [!check]- Answer & Why  
> (a) **K⁺ is smaller.** The $n=4$ shell empties and the same protons pull on fewer electrons, so both levers act.  
> (b) **Br is smaller.** Br⁻ gains an electron in the same shell, so repulsion raises shielding and lowers Zeff.  
> (c) **Cl is smaller** (102 pm vs 128 pm). No, the shell number alone cannot decide, because Cl's much larger Zeff outweighs its higher $n$.

> [!question] 3. Novel transfer  
> Se²⁻ ($Z=34$), Br⁻ ($Z=35$), Rb⁺ ($Z=37$), and Sr²⁺ ($Z=38$) all have 36 electrons.
>
> (a) Rank them from smallest to largest, using only $Z$ and the isoelectronic rule.  
> (b) K has a covalent radius of 203 pm and K⁺ has an ionic radius of 138 pm. Find the percent decrease. (Treat the values as 3 significant figures, but round your answer by the subtraction rule.)

> [!check]- Answer & Why  
> (a) **Sr²⁺ < Rb⁺ < Br⁻ < Se²⁻.** They are isoelectronic with the same shielding, so a higher $Z$ gives a stronger pull and a smaller cloud. Data: about 118 < 152 < 196 < 198 pm. ✓  
> (b) $\dfrac{203-138}{203}\times100 = \dfrac{65}{203}\times100 \approx 32\%$ smaller. The difference 65 has two significant figures, so round to 32%.

> [!question] 4. Spiral link: confinement, orbitals, and $n$  
> Using the idea from the standing-wave and orbital unit, explain (i) why a higher $n$ places the cloud farther out, and (ii) why that unit's cloud picture means an atom has no sharp edge.

> [!check]- Answer & Why  
> (i) A higher-$n$ standing wave has more nodes and a longer wavelength pattern, so it needs a larger confinement region. That is why $n$ sets shell size as well as energy.  
> (ii) The probability map built from many snapshots fades smoothly with distance and never drops exactly to zero. So any radius is a convention, such as the distance containing most of the density or half the distance between nuclei.

### Retention Anchors

- **Two levers:** radius grows with $n$ and shrinks with Zeff. If only one differs, it decides. If both differ, they compete and you need data (Li > Cl).
- **Across a period:** $n$ fixed, Zeff up, radius down. **Down a group:** $n$ up, Zeff about flat, radius up.
- **Cation < parent atom:** electrons removed, so the shell empties and/or repulsion drops and Zeff rises. **Anion > parent atom:** electrons added to the same shell, so repulsion rises and Zeff falls.
- **Isoelectronic:** the same electrons give the same shielding, so a higher $Z$ gives a higher Zeff and a smaller radius. For the 10-electron set: O²⁻ > F⁻ > Na⁺ > Mg²⁺.
- **Refuted misconception 1:** more protons and electrons does *not* mean bigger. Across a period, extra protons pull the same shell inward.
- **Refuted misconception 2:** an atom is *not* a hard sphere. It is a fuzzy cloud, and radius depends on the measuring convention (Cl: 102 pm covalent vs about 175 pm unjoined contact).
- **Boundaries:** compare radii only within one convention. The d- and f-block trends weaken (lanthanide contraction).

## Ionization Energy and Electron Affinity

## Ionization Energy and Electron Affinity

### Advance Organizer

You can already predict how big an atom is from its **effective nuclear charge** ($Z_{\text{eff}}$, the pull an outer electron feels after shielding) and its distance from the nucleus. This unit uses the same two ideas to answer two **energy** questions:

1. How much energy does it take to pull an electron **off** an atom?
2. What energy change happens when an atom **gains** an electron?

Three refreshers:

- **Radius:** atoms shrink across a period (row) and grow down a group (column).
- **Potential energy:** pulling opposite charges apart raises potential energy, so you must supply energy to do it.
- **Mole:** one mole is $6.022 \times 10^{23}$ of whatever entity you name.

An **ion** is an atom with a net charge. **Ionization** means removing an electron, which makes the ion more positive.

> [!question] Entry Prediction  
> Write down an answer and a one-sentence reason for each.
>
> 1. Boron (B) has one more proton than beryllium (Be). Is B's outermost electron harder or easier to remove than Be's?
> 2. When a lone sodium atom loses its outer electron, is energy absorbed or released?

> [!check]- Answer & Why
>
> 1. **Easier.** B needs 801 kJ/mol and Be needs 899 kJ/mol. B's outermost electron is in a 2p subshell, which is held less tightly than Be's 2s electrons. Counting protons alone misses this.
> 2. **Absorbed.** A negative electron is being pulled away from a positive ion, and separating opposite charges always costs energy.
>
> If you missed either one, keep your reason in mind. The sections below test it.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: knocking an electron off sodium

Shine light on a gas of separate sodium atoms. Long-wavelength light does not knock any electrons off. Once the wavelength is about **241 nm** (ultraviolet) or shorter, free electrons appear. One photon must carry at least enough energy to free one electron.

**Worked Example 1: from one atom to one mole**

*Step 1. Find the energy per atom*, because one photon acts on one atom.

$$
E = \frac{hc}{\lambda} = \frac{(6.626\times10^{-34}\ \text{J·s})(2.998\times10^{8}\ \text{m/s})}{241\times10^{-9}\ \text{m}} = 8.24\times10^{-19}\ \text{J per atom}
$$

*Step 2. Scale to one mole*, because chemists weigh out moles, not single atoms.

$$
8.24\times10^{-19}\,\frac{\text{J}}{\text{atom}} \times \frac{6.022\times10^{23}\ \text{atoms}}{1\ \text{mol}} \times \frac{1\ \text{kJ}}{1000\ \text{J}} = 496\ \text{kJ/mol}
$$

*Step 3. Write the balanced change*, so it is clear what the number belongs to.

$$
\text{Na}(g) \rightarrow \text{Na}^+(g) + e^- \qquad \Delta E = +496\ \text{kJ/mol}
$$

Check: there is 1 Na on each side. The charge is $0$ on the left and $(+1)+(-1)=0$ on the right. $\Delta E$ means "energy change", and the plus sign means energy goes **in**.

> [!question] Faded Example 1  
> Potassium needs 419 kJ/mol to lose its outer electron. Find (a) the energy in J per atom and (b) the longest wavelength that can do the job.  
> Start: $419\ \text{kJ/mol} = 4.19\times10^{5}\ \text{J/mol}$. You finish.

> [!check]- Answer & Why  
> (a) $\dfrac{4.19\times10^{5}\ \text{J/mol}}{6.022\times10^{23}\ \text{atoms/mol}} = 6.96\times10^{-19}\ \text{J per atom}$. You **divide** by Avogadro's constant because one atom gets a tiny share of the mole's energy.
>
> (b) $\lambda = hc/E = \dfrac{1.986\times10^{-25}\ \text{J·m}}{6.96\times10^{-19}\ \text{J}} = 2.85\times10^{-7}\ \text{m} = 285\ \text{nm}$. Less energy is needed than for Na, so a longer wavelength is enough.

#### The name for this quantity

The **first ionization energy** ($IE_1$) is the minimum energy needed to remove the most loosely held electron from each atom in one mole of **gaseous** atoms.

"Gaseous" matters. The atoms are far apart, so no neighbors add extra pulls, and the number describes the atom alone.

#### Representational: the pattern across a row

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 340" width="100%" role="img" font-family="sans-serif" font-size="12" fill="currentColor">  
<title>(svg_diagram) First ionization energy from lithium to sodium</title>  
<text x="320" y="18" text-anchor="middle" font-size="14">(svg_diagram) First ionization energy, Li to Na</text>  
<text x="8" y="36">IE₁ (kJ/mol)</text>  
<g stroke="currentColor" stroke-opacity="0.2"><line x1="60" y1="240.9" x2="615" y2="240.9" /><line x1="60" y1="181.8" x2="615" y2="181.8" /><line x1="60" y1="122.7" x2="615" y2="122.7" /><line x1="60" y1="63.6" x2="615" y2="63.6" /></g>  
<g text-anchor="end"><text x="52" y="245">500</text><text x="52" y="186">1000</text><text x="52" y="127">1500</text><text x="52" y="68">2000</text><text x="52" y="304">0</text></g>  
<line x1="60" y1="300" x2="615" y2="300" stroke="currentColor" />  
<line x1="60" y1="45" x2="60" y2="300" stroke="currentColor" />  
<polyline points="90,238.5 152,193.8 215,205.3 277,171.7 340,134.3 402,144.7 465,101.3 527,54.1 590,241.4" fill="none" stroke="currentColor" stroke-width="2" />  
<g><circle cx="90" cy="238.5" r="4" /><circle cx="152" cy="193.8" r="4" /><circle cx="215" cy="205.3" r="4" /><circle cx="277" cy="171.7" r="4" /><circle cx="340" cy="134.3" r="4" /><circle cx="402" cy="144.7" r="4" /><circle cx="465" cy="101.3" r="4" /><circle cx="527" cy="54.1" r="4" /><circle cx="590" cy="241.4" r="4" /></g>  
<g text-anchor="middle"><text x="90" y="228">520</text><text x="152" y="183">899</text><text x="215" y="222">801</text><text x="215" y="238">dip: 2p begins</text><text x="277" y="161">1086</text><text x="340" y="123">1402</text><text x="402" y="162">1314</text><text x="402" y="178">dip: first 2p pair</text><text x="465" y="90">1681</text><text x="527" y="43">2081</text><text x="590" y="230">496</text><text x="575" y="264">new shell (n = 3)</text><text x="90" y="318">Li</text><text x="152" y="318">Be</text><text x="215" y="318">B</text><text x="277" y="318">C</text><text x="340" y="318">N</text><text x="402" y="318">O</text><text x="465" y="318">F</text><text x="527" y="318">Ne</text><text x="590" y="318">Na</text></g>  
</svg>

Read the graph in three passes:

- **Overall climb** from Li to Ne.
- **Two small dips**, at B and at O.
- **A crash** from Ne to Na.

Going down a group also lowers $IE_1$: Li 520, Na 496, K 419 kJ/mol.

#### Abstract: the invariant rule

> A more tightly held electron costs more energy to remove. Larger $Z_{\text{eff}}$ and smaller distance $r$ mean a tighter hold. Then check **which subshell** the electron leaves and **whether it was paired**.

### First-Principles Mechanism & Misconceptions

#### Why the trend happens

```mermaid
flowchart TD
    A["Nuclear charge Z minus shielding"] --> B["Effective nuclear charge Zeff"]
    C["Shell number n"] --> D["Distance r"]
    B --> E["Attraction on outer electron, scales as Zeff / r²"]
    D --> E
    E --> F["Ionization energy"]
    G["Electron is in p rather than s: less penetration"] -->|lowers| F
    H["Electron shares an orbital: extra repulsion"] -->|lowers| F
```

**Across a period:** protons are added, but electrons in the same shell shield poorly. $Z_{\text{eff}}$ rises, $r$ shrinks, and $IE_1$ generally rises.

**Down a group:** added core shells keep $Z_{\text{eff}}$ roughly steady, while the outer electron sits farther out. $IE_1$ falls.

#### Why the two dips happen

| Atom | 2s | 2p boxes | Electron removed | $IE_1$ (kJ/mol) |
| --- | --- | --- | --- | --- |
| Be | ↑↓ | ☐ ☐ ☐ | a 2s electron | 899 |
| B | ↑↓ | ↑ ☐ ☐ | the 2p electron | 801 |
| N | ↑↓ | ↑ ↑ ↑ | an unpaired 2p electron | 1402 |
| O | ↑↓ | ↑↓ ↑ ↑ | the **paired** 2p electron | 1314 |

**Worked Example 2: Be → B**

1. B has one more proton, which by itself favors a higher $IE_1$.
2. But B's extra electron must go into 2p, since 2s is full.
3. A 2p electron penetrates toward the nucleus less than a 2s electron, so the 2s pair shields it well. It starts at a higher energy.
4. The subshell effect outweighs the extra proton, so $IE_1$ **falls**.

> [!question] Faded Example 2: N → O  
> Step 1: O has one more proton than N, which favors a higher $IE_1$.  
> Step 2: The electron removed from each is in the ______ subshell, so the cause differs from Be → B.  
> Step 3: In O, the removed electron ______.  
> Step 4: Therefore ______.

> [!check]- Answer & Why  
> Step 2: **2p** in both, so a subshell change cannot explain this dip.  
> Step 3: It **shares an orbital** with another electron. Two electrons in the same region of space repel more strongly.  
> Step 4: The repulsion raises its energy, so less added energy frees it, and $IE_1$ **falls** despite the extra proton. Hund's rule is why N has no such pair: its three 2p electrons occupy separate orbitals.

#### Removing more than one electron

The **second ionization energy** ($IE_2$) removes an electron from the $+1$ ion, $IE_3$ from the $+2$ ion, and so on. These are **successive ionization energies**. Each is larger than the one before, because the remaining electrons are held by an increasingly positive ion with less repulsion among them.

The key clue is a **huge jump**. It appears when the valence electrons run out and the next electron must come from a core shell, much closer to the nucleus and far less shielded.

**Worked Example 3: Na and Mg** (kJ/mol)

|  | $IE_1$ | $IE_2$ | $IE_3$ |
| --- | --- | --- | --- |
| Na, [Ne]3s¹ | 496 | **4562** | 6910 |
| Mg, [Ne]3s² | 738 | 1451 | **7733** |

1. Compare neighbors as ratios. For Na, $4562/496 \approx 9.2$, then $6910/4562 \approx 1.5$.
2. The big jump comes **after 1** removal, so Na has 1 valence electron.
3. For Mg, $1451/738 \approx 2.0$, then $7733/1451 \approx 5.3$. The jump comes **after 2**, so Mg has 2 valence electrons.

The cause for Na: its second electron comes from $n=2$. It is closer, and only the two $n=1$ electrons count as core shielding for it, so it feels a far larger $Z_{\text{eff}}$.

> [!question] Faded Example 3: boron  
> B has $IE_1$ to $IE_4$ = 801, 2427, 3660, 25026 kJ/mol. The first ratio is $2427/801 \approx 3.0$. Calculate the other two, locate the core jump, and give the valence count.

> [!check]- Answer & Why  
> $3660/2427 \approx 1.5$ and $25026/3660 \approx 6.8$. The largest jump is after the **3rd** removal, so B has **3 valence electrons** (2s²2p¹). The fourth comes from 1s.
>
> The ratio of 3.0 is a smaller step, partly from moving from a 2p electron to a 2s electron. That is why you compare **all** the ratios before deciding.

**Boundary:** counting valence electrons this way is reliable for s- and p-block elements. In the d-block, the subshells are close in energy and the jumps are less clear.

#### Mole-to-mass: paying for two electrons

**Worked Example 4.** How much energy converts 1.00 g of Mg(g) into Mg²⁺(g)?

*Balance by adding the two steps*, since the second electron can only leave after the first:

$$
\text{Mg}(g)\rightarrow\text{Mg}^{+}(g)+e^- \quad (+738)
$$

$$
\text{Mg}^{+}(g)\rightarrow\text{Mg}^{2+}(g)+e^- \quad (+1451)
$$

$$
\text{Mg}(g)\rightarrow\text{Mg}^{2+}(g)+2e^- \quad (+2189\ \text{kJ/mol})
$$

Check: 1 Mg on each side, and charge $0 = (+2) + 2(-1)$.

*Convert mass to moles, then moles to energy:*

$$
1.00\ \text{g Mg}\times\frac{1\ \text{mol Mg}}{24.31\ \text{g}}\times\frac{2189\ \text{kJ}}{1\ \text{mol Mg}} = 90.0\ \text{kJ absorbed}
$$

> [!question] Faded Example 4  
> What mass of Na(g) can be converted to Na⁺(g) by 25.0 kJ? Write the balanced equation, then run the chain backward: kJ → mol → g. ($M_{\text{Na}} = 22.99$ g/mol)

> [!check]- Answer & Why  
> $\text{Na}(g)\rightarrow\text{Na}^+(g)+e^-$
>
> $25.0\ \text{kJ}\times\dfrac{1\ \text{mol Na}}{496\ \text{kJ}}\times\dfrac{22.99\ \text{g}}{1\ \text{mol Na}} = 1.16\ \text{g Na}$
>
> The energy factor is flipped so that kJ cancels. The equation tells you that 496 kJ belongs to 1 mol of Na atoms.

#### Misconception 1: "Removing an electron releases energy because atoms want full shells"

**Predict:** Na⁺ has the same electron arrangement as neon. Does Na(g) therefore give off energy when it becomes Na⁺(g)?

**Refute:** No. It absorbs 496 kJ/mol. Every ionization energy of a neutral atom or positive ion is positive.

**Repair:** Atoms do not want anything. A negative electron is attracted to the positive ion left behind, so separating them costs energy. In other processes, the Na⁺ can later move close to a negative ion, and *that separate step* releases energy. Keep the two steps in separate accounts.

#### Electron affinity: adding an electron

**Electron affinity** (EA) is the energy change when each atom in one mole of gaseous atoms gains an electron:

$$
X(g) + e^- \rightarrow X^-(g)
$$

In this course, **negative EA means energy is released**, and positive means energy must be supplied. Many reference tables use the opposite sign by listing "energy released" as positive, so always check the convention.

| Atom | Li | Be | B | C | N | O | F | Ne | Cl |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| EA (kJ/mol) | −60 | >0 | −27 | −122 | >0 | −141 | −328 | >0 | −349 |

">0" means the gaseous negative ion is not stable and readily loses the extra electron.

The sign reflects a competition. The nucleus attracts the newcomer, which lowers energy. The electrons already present repel it, which raises energy. Where the newcomer must go also matters.

**Worked Example 5: two positive cases and a mass calculation**

- **Be:** 2s is full, so the newcomer must enter the higher, well-shielded 2p.
- **Ne:** shell 2 is full, so the newcomer must enter shell 3, far out and strongly shielded.

For 5.00 g of Cl atoms, with $\text{Cl}(g)+e^-\rightarrow\text{Cl}^-(g)$:

$$
5.00\ \text{g}\times\frac{1\ \text{mol Cl}}{35.45\ \text{g}}\times\frac{-349\ \text{kJ}}{1\ \text{mol Cl}} = -49.2\ \text{kJ}
$$

So 49.2 kJ is released. The entity counted is Cl **atoms**, not Cl₂ molecules.

> [!question] Faded Example 5  
> C has EA = −122, but its neighbor N has EA > 0. C is 2p² and N is 2p³. Where must the added electron go in each, and why does that matter?

> [!check]- Answer & Why  
> In **C**, it can enter an **empty** 2p orbital, and the attraction wins. In **N**, all three 2p orbitals already hold one electron, so it must **pair**. The added repulsion is enough to cancel the benefit of the attraction. This is the same pairing effect that lowers O's $IE_1$.

#### Boundary: EA is not a clean trend

$Z_{\text{eff}}$ and distance alone suggest that small F should release more energy than larger Cl. The data show the reverse: F is −328 and Cl is −349. The usual explanation is that F's compact $n=2$ shell crowds the newcomer, so repulsion is strong. Cl's $n=3$ shell is roomier.

Use $Z_{\text{eff}}$ and distance as a first guess for EA, then expect exceptions.

#### Misconception 2: "EA is just IE with the sign flipped"

**Predict:** Cl has $IE_1 = +1251$ kJ/mol. Is its EA therefore −1251 kJ/mol?

**Refute:** No. It is −349 kJ/mol.

**Repair:** The two processes end at **different species**.

```mermaid
flowchart LR
    A["Cl(g)"] -->|"remove e⁻: IE₁ = +1251"| P["Cl⁺(g) + e⁻"]
    A -->|"add e⁻: EA = −349"| N["Cl⁻(g)"]
    N -->|"remove that e⁻ again: +349"| A
```

Flipping a sign is valid only for the **exact reverse** of a process. The reverse of adding an electron to Cl is removing one from **Cl⁻**, not from Cl.

### Contrasting Cases

| Comparison | Lower removal energy | Deciding cause |
| --- | --- | --- |
| Li (520) vs Na (496) | Na | Electron is in a farther shell |
| Be (899) vs B (801) | B | 2p instead of 2s |
| N (1402) vs O (1314) | O | Paired electron |
| $IE_2$: Na (4562) vs Mg (1451) | Mg | Na must break into its core, Mg still has a valence electron |

**Non-examples: these are not ionization energies**

| Process | Why it does not qualify |
| --- | --- |
| Na(g) absorbs light and its electron moves to a higher level | The electron never leaves the atom |
| Na(s) → Na⁺(g) + e⁻ | Starts from solid, so the energy also includes freeing the atom from its neighbors |
| Cl(g) + e⁻ → Cl⁻(g) | Makes an ion by **gaining** an electron, so it is EA |

### Exit Check (Unassisted Production)

Close the sections above and write each answer by hand before opening its key.

> [!question] 1. Mechanism recall and prediction  
> Across Na → Ar, $IE_1$ mostly rises. Name the **two** neighboring pairs where you expect a drop, and give the cause of each using shielding, penetration, or pairing.

> [!check]- Answer & Why  
> **Mg → Al** (738 → 578): Al's electron leaves 3p, which penetrates less than 3s and is shielded by the 3s pair.
>
> **P → S** (1012 → 1000): S is the first in the row with a paired 3p electron, and the repulsion makes it easier to remove. This dip is small.
>
> The pattern repeats because elements in the same group share a valence configuration.

> [!question] 2. Discrimination  
> (a) Which has the larger $IE_2$, K or Ca? Why?  
> (b) Write the equations for $IE_1$ of F and EA of F. Then write the equation whose $\Delta E$ is +328 kJ/mol.

> [!check]- Answer & Why  
> (a) **K** (3052 vs 1145 kJ/mol). After one removal, K has only core electrons left, so the next comes from a closer, less shielded shell. Ca still has a 4s valence electron.
>
> (b) $IE_1$: F(g) → F⁺(g) + e⁻. EA: F(g) + e⁻ → F⁻(g), −328. The +328 process is **F⁻(g) → F(g) + e⁻**, the exact reverse of EA. It is not F's $IE_1$, which starts from a different species.

> [!question] 3. Novel transfer  
> (a) A period-3 element has $IE_1$ to $IE_5$ = 787, 1577, 3232, 4356, 16091 kJ/mol. Identify it.  
> (b) Rank the energy needed to remove one electron from Na⁺, Ne, and F⁻, and explain.

> [!check]- Answer & Why  
> (a) The successive ratios are about 2.0, 2.0, 1.3, and **3.7**. The largest jump is after the 4th removal, so there are 4 valence electrons: **silicon**.
>
> (b) **Na⁺ > Ne > F⁻** (4562, 2081, 328 kJ/mol). All three have 10 electrons in the same arrangement. More protons with the same shielding electrons means a tighter hold and a smaller radius.

> [!question] 4. Critique a claim  
> "Oxygen wants a full shell, so it releases energy when it gains its first **and** second electrons." Evaluate this claim.

> [!check]- Answer & Why  
> The first addition does release energy (−141 kJ/mol). The second, O⁻(g) + e⁻ → O²⁻(g), **requires** several hundred kJ/mol, because a negative electron is being pushed onto an already negative ion.
>
> A similar electron arrangement to neon does not guarantee an energy release. This also marks a limit on "removal always costs": an isolated O²⁻(g) is unstable and **releases** energy when it loses an electron.

> [!question] 5. Spiral link: mole-to-mass by hand  
> What mass of Ca(g) can be converted completely to Ca²⁺(g) by 75.0 kJ? How many moles of electrons come off? Use $IE_1 = 590$, $IE_2 = 1145$ kJ/mol, and $M = 40.08$ g/mol. Show the balanced equation.

> [!check]- Answer & Why  
> $\text{Ca}(g)\rightarrow\text{Ca}^{2+}(g)+2e^-$, with $\Delta E = 590+1145 = +1735$ kJ/mol. Atoms and charge balance.
>
> $75.0\ \text{kJ}\times\dfrac{1\ \text{mol Ca}}{1735\ \text{kJ}} = 0.04323\ \text{mol Ca}$
>
> $0.04323\ \text{mol}\times 40.08\ \text{g/mol} = \mathbf{1.73\ g\ Ca}$
>
> $0.04323\ \text{mol Ca}\times\dfrac{2\ \text{mol } e^-}{1\ \text{mol Ca}} = \mathbf{0.0865\ mol}\ e^-$
>
> Both energies are needed because each Ca atom loses two electrons. Using only $IE_1$ would overstate the mass about threefold.

### Retention Anchors

**Primitives**

- $IE_1$: X(g) → X⁺(g) + e⁻. It is always positive for a neutral atom.
- Successive $IE$: each removal costs more than the last.
- EA: X(g) + e⁻ → X⁻(g). It can be negative (released) or positive (required).
- $\text{kJ/mol} = (\text{J per atom}) \times N_A \div 1000$

**Causal edges**

- Higher $Z_{\text{eff}}$ and smaller $r$ → tighter hold → higher $IE$.
- p rather than s → less penetration → lower $IE$ (Be → B).
- Paired electron → more repulsion → lower $IE$ (N → O).
- Valence electrons used up → core shell → huge jump.
- Attraction versus repulsion and orbital availability → irregular EA (Cl beats F).

**Refuted**

- ✗ "Atoms release energy to lose electrons and get full shells." ✓ Removal from a neutral atom or positive ion costs energy.
- ✗ "EA is IE with a flipped sign." ✓ They connect the atom to different ions.

## Electronegativity and Metallic Character

## Electronegativity and Metallic Character

### Advance Organizer

**Where this fits.** Chapter 5 turned the periodic table into a map of electron shells. Every trend so far comes from two causes: how strongly the nucleus pulls on an outer electron ($Z_{eff}$, the nuclear charge left after shielding) and how far away that electron sits (the radius $r$). Outer-electron attraction scales as $Z_{eff}/r^2$.

**Refresher (ch05.it04).** Ionization energy (IE) is the energy needed to pull one outer electron off an *isolated* atom. Electron affinity (EA) is the energy change when an *isolated* atom adds one electron.

**The problem this unit solves.** Real substances are mostly atoms *joined to other atoms*. Pre-training: a **bond** is a lasting attachment between atoms in which outer electrons are shared. Chapter 6 asks *why* bonds form. For now we need one fact: when two atoms share electrons, both nuclei pull on the same electrons, so there is a competition. This unit gives you a way to predict the winner from the periodic table alone. That tool is **electronegativity**. Its mirror image is **metallic character**.

### Entry Prediction

> [!question] Entry Prediction  
> A fluorine atom (F) and a chlorine atom (Cl) are joined and share electrons. Commit to a prediction: which atom pulls the shared electrons harder? Give one sentence of reasoning using only $Z_{eff}/r^2$ and the radius trend. Then consider a tempting second angle: in ch05.it04, Cl's EA ($-349$ kJ/mol) is *more negative* than F's ($-328$ kJ/mol). Does that change your prediction?

> [!check]- Answer & Why  
> **Fluorine wins, and the EA values do not change that.** F sits above Cl in the same group, so it is much smaller. The shared electrons sit closer to F's nucleus, and distance enters as $r^2$. Cl has the larger $Z_{eff}$, but that gain is outweighed by its larger radius (worked out below). EA describes only one thing: an *isolated* atom taking on an electron. It says nothing about how hard an atom holds the electrons it already has (IE) or about the competition inside a bond. If you chose Cl because of its EA, you used the right data for the wrong question.

### Intuition to Formalism (Concreteness Fading)

**Concrete: a tug-of-war.** Two teams hold the ends of a rope with a flag in the middle. The flag ends up near the team that is *stronger* and *closer to it*. Map this onto atoms: the flag is the shared electrons, team strength is $Z_{eff}$, and distance to the flag is $r$. For an atom, define a teaching index

$$
P = \frac{Z_{eff}}{r^2}
$$

This is *not* the official definition of electronegativity. It is a causal stand-in that we test against the real scale.

**Worked Example 1: F versus Cl by hand.** $Z_{eff}$ values are estimates from Slater's rules (a standard shielding-counting approximation). Radii are typical tabulated atomic radii in picometers (pm, $10^{-12}$ m). Tables differ by a few pm, but the trend does not.

1. F: $Z_{eff} \approx 5.20$, $r \approx 57$ pm. $P_F = \dfrac{5.20}{57^2} = \dfrac{5.20}{3249} = 1.60 \times 10^{-3}\ \text{pm}^{-2}$.
2. Cl: $Z_{eff} \approx 6.10$, $r \approx 102$ pm. $P_{Cl} = \dfrac{6.10}{102^2} = \dfrac{6.10}{10404} = 5.86 \times 10^{-4}\ \text{pm}^{-2}$.
3. Compare: $P_F / P_{Cl} = \dfrac{1.60 \times 10^{-3}}{5.86 \times 10^{-4}} = 2.73$.
4. **Why:** Cl's $Z_{eff}$ is only $6.10/5.20 = 1.17$ times larger, but its $r^2$ is $10404/3249 = 3.20$ times larger. Net: $1.17/3.20 = 0.366$, and $1/0.366 = 2.73$ ✓. Distance beats extra charge.

**Representational: period 3, left to right.**

| Element | Na | Mg | Al | Si | P | S | Cl |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $Z_{eff}$ (Slater) | 2.20 | 2.85 | 3.50 | 4.15 | 4.80 | 5.45 | 6.10 |
| $r$ (pm) | 166 | 141 | 121 | 111 | 107 | 105 | 102 |
| $P \times 10^3$ (pm⁻²) | 0.080 | 0.143 | 0.239 | 0.337 | 0.419 | 0.494 | 0.586 |
| Pauling electronegativity | 0.93 | 1.31 | 1.61 | 1.90 | 2.19 | 2.58 | 3.16 |

Both rows rise together. Across a period, $Z_{eff}$ climbs (weak same-shell shielding) *and* $r$ shrinks, so the two effects cooperate. The index orders the elements correctly but does not reproduce the values: Na to Cl changes $P$ by about 7 times and the Pauling number by about 3.4 times. That is expected, because the scale is a convention, not a force.

(svg_diagram) Below, arrow thickness stands for pull strength.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 215" width="100%" role="img" aria-labelledby="tug-title tug-desc">  
<title id="tug-title">(svg_diagram) Two joined atoms compete for shared electrons</title>  
<desc id="tug-desc">Atom A is small with large Zeff over r squared, so its arrow toward the shared electron cloud is thick and the cloud sits close to it. Atom B is large with smaller Zeff over r squared, so its arrow is thin.</desc>  
<circle cx="70" cy="100" r="38" fill="none" stroke="currentColor" stroke-width="2" />  
<text x="70" y="106" text-anchor="middle" font-size="18" fill="currentColor">A</text>  
<ellipse cx="190" cy="100" rx="70" ry="34" fill="currentColor" fill-opacity="0.15" stroke="currentColor" stroke-dasharray="4 3" />  
<text x="190" y="52" text-anchor="middle" font-size="13" fill="currentColor">shared electrons</text>  
<circle cx="380" cy="100" r="75" fill="none" stroke="currentColor" stroke-width="2" />  
<text x="380" y="106" text-anchor="middle" font-size="18" fill="currentColor">B</text>  
<line x1="170" y1="100" x2="116" y2="100" stroke="currentColor" stroke-width="6" marker-end="url(#ah)" />  
<line x1="215" y1="100" x2="300" y2="100" stroke="currentColor" stroke-width="1.5" marker-end="url(#ah)" />  
<text x="70" y="160" text-anchor="middle" font-size="12" fill="currentColor">small r, large Zeff</text>  
<text x="70" y="176" text-anchor="middle" font-size="12" fill="currentColor">large Zeff/r²</text>  
<text x="380" y="195" text-anchor="middle" font-size="12" fill="currentColor">large r: smaller Zeff/r²</text>  
<text x="280" y="12" text-anchor="middle" font-size="12" fill="currentColor">arrow thickness = strength of pull on the shared electrons</text>  
</svg>

**Abstract: the rules.**

1. **Electronegativity** is a *relative* measure of how strongly an atom pulls on shared electrons when it is bonded. Higher $Z_{eff}/r^2$ gives higher electronegativity.
2. **Trend:** it rises left to right across a period and falls down a group. It therefore rises toward the **upper right**, and fluorine is the top (Pauling value 3.98). Noble gases are excluded (see boundaries).
3. **Metallic character** is the tendency of an atom to give up outer electrons rather than hold or pull on them. It runs the *opposite* way: it rises toward the **lower left**, so cesium and francium are the most metallic. Evidence is low IE, low electronegativity, and familiar metal behavior (shiny, conducts electricity and heat, bends without shattering). *Why* metals behave that way is outside this unit.

```mermaid
graph TD
    Z["Nuclear charge Z"] --> ZE["Zeff = Z minus shielding"]
    SH["Shielding by other electrons"] --> ZE
    ZE --> P["Pull on outer or shared electrons ~ Zeff / r squared"]
    R["Radius r"] --> P
    P --> EN["Higher electronegativity"]
    P --> IE["Outer electrons held tightly: higher IE"]
    EN --> MC["Lower metallic character"]
    IE --> MC
```

**Worked Example 2: rank Mg, Ca, Si by electronegativity and by metallic character.**

1. **Locate.** Mg is period 3, group 2. Ca is period 4, group 2. Si is period 3, group 14.
2. **Mg versus Si (same period).** Si has the larger $Z_{eff}$ (4.15 versus 2.85) and the smaller $r$ (111 versus 141 pm), so Si pulls harder.
3. **Mg versus Ca (same group).** Ca has one extra shell, so a larger $r$. The added core shell shields the extra protons, so $Z_{eff}$ changes little. Ca pulls less than Mg.
4. **Combine.** Electronegativity: Si > Mg > Ca (Pauling 1.90, 1.31, 1.00).
5. **Metallic character is the reverse:** Ca > Mg > Si. Check with IE: Ca 590, Mg 738, Si 786 kJ/mol ✓.

**Faded Example 1: rank N, O, P by electronegativity.**

Step 1 (given): N and O are in the same period, and O has more protons with the same weak shielding, so O > N.  
Step 2: Compare N with P. Same group; which is larger, and what does that do to $r^2$?  
Step 3: Combine into one ordering.

> [!question] Faded Example 1  
> Complete steps 2 and 3, then say which quantity ($Z_{eff}$ or $r$) decides the N versus P comparison.

> [!check]- Answer & Why  
> Step 2: P is in period 3, so it has an extra shell and is larger than N. Added core electrons shield the added protons, so $Z_{eff}$ barely changes while $r^2$ grows, and N pulls harder. Step 3: **O > N > P** (Pauling 3.44, 3.04, 2.19). Distance decides N versus P.

**Faded Example 2: rank K, Ca, Rb by metallic character.** Nothing is filled in.

> [!question] Faded Example 2  
> Order K, Ca, Rb from most to least metallic, with a $Z_{eff}$-and-distance justification for each comparison.

> [!check]- Answer & Why  
> **Rb > K > Ca.** Rb versus K, same group: Rb has an extra shell, so its outer electron is farther away, held more loosely, and given up more easily. K versus Ca, same period: Ca has the larger $Z_{eff}$ and smaller $r$, so it holds its outer electrons more tightly and is less metallic. IE confirms it: Rb 403, K 419, Ca 590 kJ/mol.

### First-Principles Mechanism & Misconceptions

**The causal chain.** Coulomb's law says attraction grows with charge and falls with $r^2$. In a bond, the electrons being competed for sit between two nuclei, so each atom's grip depends on its own $Z_{eff}$ and its own size. Across a period, $Z_{eff}$ rises and $r$ shrinks, so the pull grows. Down a group, a new shell is added, so $r$ grows a lot while shielding cancels most of the added charge, and the pull falls.

**A second route to the same idea.** Robert Mulliken defined electronegativity as the average of two isolated-atom quantities, $\chi = \tfrac{1}{2}(\text{IE} + \text{EA})$, with EA written as energy *released* (a positive number). IE measures how hard an atom *holds* its own electrons. EA measures how much it *wants* more. An atom that does both strongly pulls strongly.

**Boundary conditions.**

- **Not directly measurable.** No instrument reads it. Pauling built his scale from energy measurements on compounds. Mulliken used IE and EA, in kJ/mol. They agree on *order*, not on values.
- **Undefined for most noble gases.** He, Ne, and Ar form no stable compounds, so there are no shared electrons to compete for. Kr (about 3.00) and Xe (about 2.6) have values because they form a few compounds. The trend arrow "points at" helium, but the quantity does not exist there.
- **A strong tendency, not a law for close values.** Ge (2.01) sits slightly above Si (1.90), because the ten added 3d electrons shield poorly and $Z_{eff}$ creeps up.
- **Metallic character is a gradient.** Boron, silicon, germanium, arsenic, antimony, and tellurium straddle the boundary and show mixed behavior.

**Misconception 1: "Electronegativity is a fixed property of an isolated atom, like mass."**

> [!question] Predict  
> Could you measure chlorine's electronegativity by placing one lone Cl atom in a vacuum, the way you can measure its IE?

> [!check]- Answer & Why (Refute → Repair)  
> **Predict:** most learners say yes, because the table lists one number per element. **Refute:** the definition is about *shared* electrons, and a lone atom shares nothing. IE and EA are measured on isolated atoms with real instruments. Electronegativity has none, and two scale-builders using different inputs get different numbers (3.98 versus about 1000 kJ/mol for F). An atom's real pull also shifts with what it is attached to: an atom already short of electrons pulls harder than a neutral one. **Repair:** electronegativity is a *comparison* of two atoms in a bond. The tabulated number is a typical-environment shorthand, and only the ordering is robust.

**Misconception 2: "The most electronegative element has the most negative EA."**

> [!question] Predict  
> Cl's EA ($-349$ kJ/mol) is more negative than F's ($-328$ kJ/mol). Compute Mulliken's $\chi$ for both and decide which is more electronegative.

> [!check]- Answer & Why (Refute → Repair)  
> F: IE 1681, EA 328 gives $(1681 + 328)/2 = 1004.5 \approx 1.00 \times 10^3$ kJ/mol. Cl: IE 1251, EA 349 gives $(1251 + 349)/2 = 800$ kJ/mol. **F > Cl.** **Refute:** the EA prediction used only half the ingredients. F's EA is trimmed because its tiny 2p region crowds an incoming electron (the ch05.it04 anomaly). F's IE is far higher than Cl's, and that term dominates. **Repair:** electronegativity combines holding and wanting, and in the halogens, holding (small $r$) wins.

### Contrasting Cases

| Case | $Z_{eff}$ change | $r$ change | Result | Why |
| --- | --- | --- | --- | --- |
| **F → Cl → Br → I** (down a group) | small compared with $r$ | grows (57 → 139 pm) | EN falls 3.98 → 2.66; metallic character rises | $r^2$ grows about 6 times, which outweighs $Z_{eff}$ |
| **Na → Cl** (across period 3) | rises 2.20 → 6.10 | shrinks 166 → 102 pm | EN rises 0.93 → 3.16; metallic character falls | both causes cooperate |
| **Non-example: Ar** | (high) | (small) | **no EN value** | no stable compounds, so no shared electrons to compete for |

Three properties are easily confused:

| Property | What the atom is doing | Measurable? |
| --- | --- | --- |
| IE | isolated, losing an electron | yes (kJ/mol) |
| EA | isolated, gaining an electron | yes (kJ/mol) |
| Electronegativity | **bonded**, competing for shared electrons | no (relative, unitless on the Pauling scale) |

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why electronegativity rises across period 3 and falls down group 17. Name the two quantities involved and the direction each moves.

> [!check]- Answer & Why  
> Across a period, $Z_{eff}$ rises (weak same-shell shielding) and $r$ shrinks, so $Z_{eff}/r^2$ rises. Down a group, a new shell adds core electrons that shield the added protons, so $Z_{eff}$ changes little while $r$ grows, so $Z_{eff}/r^2$ falls. Both statements come from the same $Z_{eff}/r^2$ rule.

> [!question] 2. Discrimination  
> Which of these are true? (a) A lone Ne atom has an electronegativity of about 4. (b) Chlorine's electronegativity is the same in every compound, like its mass. (c) The element with the most negative EA is the most electronegative. (d) Metallic character falls from Na to Cl.

> [!check]- Answer & Why  
> Only **(d)** is true. (a) is false: Ne forms no stable compounds, so the quantity is undefined. (b) is false: the value is a relative, environment-dependent shorthand. (c) is false: F is the most electronegative, but Cl's EA is more negative. (d) is true: $Z_{eff}$ rises and $r$ shrinks, so atoms hold their electrons more tightly.

> [!question] 3. Novel transfer  
> Order Br, Se, and Sn by (i) electronegativity and (ii) metallic character, justifying each step with $Z_{eff}$ and distance. Would your answer change if one of the three were Ar?

> [!check]- Answer & Why  
> **(i) Br > Se > Sn. (ii) Sn > Se > Br.** Se → Br: same period, Br has the larger $Z_{eff}$ and smaller $r$. Sn versus Se: Sn is in period 5 (one more shell, larger $r$) and in group 14 (lower $Z_{eff}$), so both factors weaken its pull. Pauling values: 2.96, 2.55, 1.96. Ar would not fit anywhere: it has no electronegativity, so you cannot place it in the ordering.

> [!question] 4. Spiral link (ch05.it04)  
> Use $\chi = \tfrac{1}{2}(\text{IE} + \text{EA})$ with EA as a positive "energy released." For Na (IE 496 kJ/mol, EA 52.8 kJ/mol) and Cl (IE 1251 kJ/mol, EA 349 kJ/mol), compute $\chi$ for each by hand with units and decide which is more electronegative. Which term does most of the work?

> [!check]- Answer & Why  
> Na: $(496 + 52.8)/2 = 548.8/2 = 274.4 \approx 274$ kJ/mol. Cl: $(1251 + 349)/2 = 1600/2 = 800$ kJ/mol, or $8.00 \times 10^2$. **Cl is more electronegative.** The IE term does most of the work: Cl's IE is about 2.5 times Na's, while the EAs differ by far less in absolute terms. The result matches the Pauling order (3.16 versus 0.93), but the numbers are on a different scale and are not comparable.

### Retention Anchors

- **Primitives:** electronegativity = relative pull on *shared* electrons by a *bonded* atom. Metallic character = tendency to give up outer electrons. Both are set by $Z_{eff}/r^2$.
- **Causal edges:** $Z$ and shielding set $Z_{eff}$. $Z_{eff}$ and $r$ set pull. High pull means high electronegativity, high IE, and low metallic character.
- **Directions:** electronegativity rises toward the upper right (F tops it). Metallic character rises toward the lower left (Cs and Fr top it).
- **Boundaries:** not directly measurable; scales agree on order, not values. Undefined for He, Ne, and Ar. Close values can swap (Ge versus Si).
- **Refuted:** (1) electronegativity is *not* a fixed isolated-atom property. (2) The most electronegative atom does *not* have the most negative EA; IE dominates for F versus Cl.
- **Bridge:** ch06.it01 asks why atoms join at all; electronegativity will then be the tool for judging who holds the shared electrons.

## Chapter 5 Synthesis: The Periodic Table as a Shell Map: Periodic Trends from Zeff and Distance

### Cross-Unit Mental Model Map

```mermaid
graph TD
  CFG["Electron configuration (Aufbau order)"] --> PER["Period = highest occupied n"]
  CFG --> GRP["Group = valence electron count"]
  CFG --> SH["Shielding by core and same-shell electrons"]
  Z["Z = protons in nucleus"] --> ZEFF["Zeff = Z minus shielding"]
  SH --> ZEFF
  PER -->|"n grows down a group"| DIST["Distance r from nucleus"]
  ZEFF -->|"across a period: rises about 0.65 per step"| PULL["Pull on outer electron ~ Zeff / r squared"]
  ZEFF -->|"down a group: nearly flat"| PULL
  DIST --> PULL
  DIST --> RAD["Atomic radius"]
  ZEFF --> RAD
  RAD --> ION["Ionic radius: cation smaller, anion larger, isoelectronic set ordered by Z"]
  PULL --> IE["High IE1"]
  PULL --> EN["High electronegativity"]
  PULL --> MET["Low metallic character"]
  EXC["Subshell and pairing effects: Be to B, N to O"] --> IE
  PULL --> EA["Electron affinity"]
  REP["Repulsion and orbital availability"] --> EA
  IE --> MET
  IE --> EN
  EA --> EN
  EN --> NEXT["Next chapter: who holds shared electrons in a bond"]
```

**How to read it:** every trend in this chapter comes from two levers, $Z_{\text{eff}}$ and distance. Radius, IE, electronegativity, and metallic character all follow from the same pull ($Z_{\text{eff}}/r^2$). Electron affinity is the odd one out because repulsion and orbital space also matter.

### Side-by-Side Discrimination Table

| Pair | Use A when... | Use B when... | Failure mode |
| --- | --- | --- | --- |
| **Period vs. group** | **Period:** elements share the highest $n$, so compare $Z_{\text{eff}}$ | **Group:** elements share the valence count, so compare shell distance | Using the across-a-period rule ($Z_{\text{eff}}$ rises) for a down-a-group question, where $Z_{\text{eff}}$ is nearly flat |
| **$Z$ vs. $Z_{\text{eff}}$** | **$Z$:** counting protons or ordering the table | **$Z_{\text{eff}}$:** asking how hard the nucleus pulls on one outer electron | "More protons means a stronger pull." Core electrons shield, so Na's outer electron feels about +2.2, not +11 |
| **Atomic vs. ionic radius** | **Atomic:** comparing neutral atoms in the same convention | **Ionic:** comparing an atom to its own ion, or ions with the same electron count | Ranking ions by $Z$ alone. Cations are smaller than their atoms, anions are larger, and among isoelectronic ions higher $Z$ means smaller |
| **IE vs. EA** | **IE:** atom → cation, X(g) → X⁺(g) + e⁻. Always costs energy | **EA:** atom → anion, X(g) + e⁻ → X⁻(g). May release or require energy | "EA is IE with the sign flipped." They connect the atom to different ions |
| **Electronegativity vs. EA** | **Electronegativity:** an atom in a bond, pulling on *shared* electrons | **EA:** an isolated gaseous atom gaining an electron | "F is the most electronegative, so it has the most negative EA." Cl's EA is more negative, because IE dominates for F |
| **Electronegativity vs. metallic character** | **Electronegativity:** who holds the shared electrons (rises toward the upper right) | **Metallic character:** who gives up outer electrons easily (rises toward the lower left) | Treating them as unrelated, or assigning electronegativity to He, Ne, and Ar, where it is undefined |
| **Which lever decides?** | **One lever differs:** that lever decides (same $n$ → $Z_{\text{eff}}$; same $Z_{\text{eff}}$ → $n$) | **Both differ:** the levers compete, so you need data (Li > Cl in radius) | Forcing a confident answer from a rule of thumb when $n$ and $Z_{\text{eff}}$ pull in opposite directions |

### Interleaved Practice Set

> [!question] **Problem 1: Three alkali and alkaline-earth neighbors**  
> Na ($Z = 11$), Mg ($Z = 12$), and K ($Z = 19$).  
> (a) Use the shielding ledger (same shell 0.35, one shell down 0.85, deeper 1.00) to estimate $Z_{\text{eff}}$ for the outer electron of each.  
> (b) Rank the three by atomic radius and by $IE_1$.  
> (c) The $IE_1$ of Na is $8.23 \times 10^{-19}$ J per atom. Express it in kJ/mol.

> [!check]- Answer & Why  
> **(a)** Na: $11 - (8 \times 0.85 + 2 \times 1.00) = 11 - 8.8 = 2.2$. Mg: $12 - (1 \times 0.35 + 8 \times 0.85 + 2 \times 1.00) = 12 - 9.15 = 2.85$. K: $19 - (8 \times 0.85 + 8 \times 1.00 + 2 \times 1.00) = 19 - 16.8 = 2.2$.
>
> **(b)** Radius: **K > Na > Mg**. $IE_1$: **Mg > Na > K**. Na and Mg share the same shell ($n = 3$), so $Z_{\text{eff}}$ decides: Mg is higher, so it is smaller and holds its electron tighter. Na and K have the same $Z_{\text{eff}}$ (2.2), so shell distance decides: K's outer electron is in $n = 4$, so it is farther away and easier to remove.
>
> **(c)** $8.23 \times 10^{-19} \times 6.022 \times 10^{23} \approx 4.96 \times 10^{5}$ J/mol, which is about **496 kJ/mol**. Multiply by $N_A$, then divide by 1000.

> [!question] **Problem 2: An isoelectronic set and its parent atoms**  
> Consider S²⁻, Cl⁻, K⁺, and Ca²⁺.  
> (a) Rank them by radius and explain why.  
> (b) Why is K⁺ much smaller than the K atom?  
> (c) Among the parent elements K, Ca, S, and Cl, which is the most metallic and which is the most electronegative?

> [!check]- Answer & Why  
> **(a)** **S²⁻ > Cl⁻ > K⁺ > Ca²⁺.** All four have 18 electrons, so shielding is the same. Higher $Z$ means higher $Z_{\text{eff}}$, which pulls the same electron cloud in tighter.
>
> **(b)** K's single outer electron is in $n = 4$. Removing it leaves $n = 3$ as the outermost shell, so the distance drops sharply, and the remaining electrons feel a higher $Z_{\text{eff}}$ with less repulsion.
>
> **(c)** **K** is the most metallic (lower left of the four, and it needs to give up only one electron). **Cl** is the most electronegative (upper right of the four).

> [!question] **Problem 3: Spot the error**  
> A student writes: "Fluorine is the most electronegative element, so it must have the most negative electron affinity of all." Is this correct? Use the F and Cl data (EA about −328 kJ/mol for F and about −349 kJ/mol for Cl; $IE_1$ about 1681 and 1251 kJ/mol) to explain.

> [!check]- Answer & Why  
> **Incorrect.** Electronegativity is the pull on *shared* electrons by a *bonded* atom, while EA describes an *isolated* atom gaining an electron. They are different measurements, not the same quantity. Cl actually has the more negative EA. F's tiny $2p$ subshell is cramped, so an incoming electron feels extra repulsion. F still tops the electronegativity scale because it holds its own electrons very tightly (highest $IE_1$ of the two) and pulls hard on shared ones. For F versus Cl, IE dominates. This is also why "EA is IE with a flipped sign" fails: the two processes lead to different ions.

> [!question] **Problem 4: A mystery element from its ionization data**  
> An element has $IE_1 = 738$, $IE_2 = 1451$, and $IE_3 = 7733$ kJ/mol.  
> (a) How many valence electrons does it have, and which group is it in?  
> (b) Predict whether the element directly below it in the table has a larger or smaller radius and a higher or lower $IE_1$.  
> (c) Compare the radius of its 2+ ion with its neutral atom.

> [!check]- Answer & Why  
> **(a)** The huge jump comes after $IE_2$, so the third electron must come from a core shell. That means **2 valence electrons**, **Group 2** (it is Mg). Each removal costs more than the last, but the jump marks the move from valence to core.
>
> **(b)** The element below (Ca) has the same valence count and $Z_{\text{eff}}$ nearly flat, but one more shell. So it has a **larger radius** and a **lower $IE_1$**.
>
> **(c)** The 2+ ion is **much smaller**. Losing both valence electrons empties the $n = 3$ shell, so the outermost electrons are now in $n = 2$ and feel a higher $Z_{\text{eff}}$. Note that removal always costs energy; it is never "released" just because a full shell results.

### Novel Transfer Challenge

> [!question] **Element 119 on paper**  
> Imagine a lab succeeds in making element 119, which would start period 8 of the table. Using only the rules from this chapter:  
> (a) Predict its valence configuration, group, and block.  
> (b) Compared with Cs and Fr, predict its $Z_{\text{eff}}$ trend, atomic radius, $IE_1$, electronegativity, and metallic character.  
> (c) Predict what ion it would form and whether that ion would be larger or smaller than the atom.  
> (d) Name one reason your predictions should be treated as estimates rather than facts.

> [!check]- Answer & Why  
> **(a)** A new shell starts filling, so it begins period 8 with one valence electron: **$8s^1$, Group 1, $s$ block**. Ordering by $Z$ puts it below Fr.
>
> **(b)** Down a group, added protons are roughly cancelled by added core electrons, so $Z_{\text{eff}}$ stays **nearly flat** (only a modest bump from weaker $d$- and $f$-block shielding), while the shell number grows. The result: **larger radius** than Fr, **lower $IE_1$**, **lowest electronegativity** in the column, and **highest metallic character** (lower left of the table).
>
> **(c)** It would lose its one valence electron to form **119⁺**. The ion would be **much smaller** than the atom, since the $n = 8$ shell empties and the outermost electrons are in $n = 7$ with a higher $Z_{\text{eff}}$.
>
> **(d)** The ledger and trends are directional rules of thumb. $d$- and $f$-block insertions weaken shielding, and when both $n$ and $Z_{\text{eff}}$ change, only measured values can settle close calls. This element would have to be measured, not just predicted.


# Chemical Bonding as Energy Minimization: Ionic, Covalent, and Lewis Structures

## Why Bonds Form: Attraction, Repulsion, and the Energy Minimum

## Why Bonds Form: Attraction, Repulsion, and the Energy Minimum

### Advance Organizer

**Where this fits.** Chapters 1–5 built the atom: a tiny positive nucleus, electrons in shells and subshells, and a periodic table that tracks those electron arrangements. Chapter 6 asks the next question: why do atoms stick together at all, and how strongly? Almost nothing around you is made of lone atoms. Water, salt, and the air you breathe are all atoms joined in specific arrangements.

**The problem this unit solves.** "Atoms stick together" is vague. You need a physical cause and a number you can measure. The cause is a lowest-energy arrangement, and the numbers are a distance and an energy.

**Three quick refreshers (you will use all three):**

- **ch00.it07:** *Potential energy* is energy stored in an arrangement. Systems drift toward lower potential energy, and the lowest point on an energy-versus-distance curve marks the most stable separation.
- **ch05.it01:** An element's position on the periodic table tells you its valence electrons, the outermost ones. Elements in the same group share a valence configuration.
- **ch02.it01:** One mole is $6.022 \times 10^{23}$ entities. Energies quoted "per mole" must be divided by this number to get the energy for a single bond.

**New ideas this unit introduces (three):**

1. A bond is a potential-energy minimum between atoms.
2. Bond length is the *position* of that minimum, and bond energy is its *depth* in kJ/mol.
3. Lewis dot symbols are a way to count and display valence electrons.

> [!question] Entry Prediction  
> Two separate hydrogen atoms (each has one proton and one electron) start very far apart and are slowly pushed together. Define the energy as zero when they are infinitely far apart. As the distance between the two nuclei shrinks toward zero, what happens to the potential energy?
>
> **(A)** It rises steadily the whole way.  
> **(B)** It falls steadily the whole way.  
> **(C)** It falls to a lowest value at some particular distance, then rises steeply.  
> **(D)** It stays at zero until the atoms touch.
>
> Also guess where the lowest point sits (if there is one): about 1 pm, 70 pm, or 700 pm? (1 pm = one *picometer* = $10^{-12}$ m.) Commit to both answers before opening the key.

> [!check]- Answer & Why  
> **(C), and about 70 pm.** Both (A) and (B) assume only one kind of force acts. Pushing two atoms together involves *both* attractions (each nucleus pulls on the other atom's electron) and repulsions (nucleus–nucleus, electron–electron). Attraction wins at moderate distances, so energy falls. Repulsion wins at very short distances, so energy rises. The lowest point is where the two effects balance, which for hydrogen is about 74 pm. That is smaller than an atom's width (roughly 100 pm or more), so the electron clouds overlap substantially. Choice (D) is wrong because the charges never stop acting on each other at any distance.

---

### Intuition to Formalism (Concreteness Fading)

#### Part A: The energy curve of H₂

**Concrete: walk two hydrogen atoms together.** A *diatomic* molecule has exactly two atoms, and H₂ is the simplest. Each H atom has one proton and one electron. Four forces act between the two atoms, and Coulomb's law (force ∝ q₁q₂/r²) governs each one:

| Pair of particles | Charges | Effect |
| --- | --- | --- |
| Proton A ↔ electron B | unlike | attract |
| Proton B ↔ electron A | unlike | attract |
| Proton A ↔ proton B | like | repel |
| Electron A ↔ electron B | like | repel |

Here is what that does as the separation shrinks:

| Separation between nuclei | What is happening | Energy vs. far apart |
| --- | --- | --- |
| Very large | Each atom is neutral. Attractions and repulsions nearly cancel. | ≈ 0 |
| ≈ 200 pm | The electron clouds begin to overlap. Each nucleus starts to pull on the other atom's electron. | Slightly negative |
| ≈ 74 pm | Electron density piles up in the region *between* the two nuclei, where both nuclei attract it. | **Lowest** |
| ≈ 40 pm | The nuclei are too close. Their mutual repulsion (∝ 1/r²) grows steeply. | Positive |

*Electron density* is the orbital idea from chapter 4: a map of where the electron is likely to be found. It is not a tiny ball on an orbit.

**Representational: a table, then a graph.** The table below is a *simplified model curve*, rounded and set so its lowest point matches the measured value. Real values differ slightly, but the shape is the real one.

| $r$ (pm) | 40 | 50 | 60 | 74 | 90 | 110 | 150 | 200 | 300 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Energy (kJ/mol) | +50 | −250 | −390 | **−436** | −405 | −320 | −150 | −50 | −4 |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 380" width="100%" role="img" aria-label="(svg_diagram) H2 potential energy versus nuclear separation" font-family="sans-serif" font-size="13">  
<title>(svg_diagram) Potential energy of two hydrogen atoms versus the distance between their nuclei</title>  
<line x1="60" y1="20" x2="60" y2="340" stroke="currentColor" stroke-width="1.5" />  
<line x1="60" y1="340" x2="580" y2="340" stroke="currentColor" stroke-width="1.5" />  
<line x1="60" y1="120" x2="580" y2="120" stroke="currentColor" stroke-dasharray="5 4" opacity="0.6" />  
<text x="46" y="124" text-anchor="end" fill="currentColor">0</text>  
<path d="M 108 30 C 125 230, 135 300, 153 300 C 175 300, 200 230, 260 170 C 300 135, 400 123, 560 121" fill="none" stroke="`#c0392b`" stroke-width="3" />  
<circle cx="153" cy="300" r="5" fill="`#c0392b`" />  
<line x1="153" y1="300" x2="153" y2="340" stroke="currentColor" stroke-dasharray="2 3" />  
<line x1="153" y1="300" x2="330" y2="300" stroke="currentColor" stroke-dasharray="2 3" />  
<line x1="330" y1="121" x2="330" y2="300" stroke="currentColor" stroke-width="1.5" marker-start="url(#ah)" marker-end="url(#ah)" />  
<text x="342" y="203" fill="currentColor">depth = bond energy</text>  
<text x="342" y="221" fill="currentColor">436 kJ/mol</text>  
<text x="160" y="322" fill="currentColor">bond length r₀ = 74 pm</text>  
<text x="135" y="45" fill="currentColor">too close: repulsion wins</text>  
<text x="135" y="62" fill="currentColor">(energy climbs steeply)</text>  
<text x="400" y="107" fill="currentColor">far apart: energy ≈ 0</text>  
<g fill="currentColor">  
<line x1="60" y1="340" x2="60" y2="346" stroke="currentColor" /><text x="60" y="358" text-anchor="middle">0</text>  
<line x1="185" y1="340" x2="185" y2="346" stroke="currentColor" /><text x="185" y="358" text-anchor="middle">100</text>  
<line x1="310" y1="340" x2="310" y2="346" stroke="currentColor" /><text x="310" y="358" text-anchor="middle">200</text>  
<line x1="435" y1="340" x2="435" y2="346" stroke="currentColor" /><text x="435" y="358" text-anchor="middle">300</text>  
<line x1="560" y1="340" x2="560" y2="346" stroke="currentColor" /><text x="560" y="358" text-anchor="middle">400</text>  
<text x="320" y="376" text-anchor="middle">distance between nuclei, r (pm)</text>  
<text transform="translate(18 180) rotate(-90)" text-anchor="middle">potential energy (kJ/mol)</text>  
</g>  
</svg>

**Abstract: the invariant rules.**

1. Energy zero is defined as the atoms infinitely far apart.
2. The lowest point of the curve is the stable arrangement. Its horizontal position is the **bond length**.
3. Its depth below zero is the **bond energy**, the energy needed to pull one mole of bonds apart into separate atoms, or released when one mole forms.
4. Forming and breaking are the same climb in opposite directions, so they have equal size and opposite sign.

---

#### Worked Example 1: Read a bond length and energy off the table

**Problem.** Using the table, find H₂'s bond length and the energy to break one mole of H₂ bonds. Give the bond length in meters.

**Step 1: find the lowest energy.** Scan the energy row for the most negative value. It is −436 kJ/mol at $r = 74$ pm. *Why:* a system settles at the lowest potential energy, so that column is the stable separation.

**Step 2: name the two quantities.** The position is the bond length, 74 pm. The depth is the bond energy, 436 kJ/mol. *Why:* length is "where" on the horizontal axis, and energy is "how deep" on the vertical axis.

**Step 3: convert length to meters.** Pico means $10^{-12}$, so

$$
74\ \text{pm} \times \frac{10^{-12}\ \text{m}}{1\ \text{pm}} = 7.4 \times 10^{-11}\ \text{m}
$$

*Why:* the conversion factor is a fraction equal to 1, so pm cancels and meters remain.

**Step 4: check a neighbor.** At 60 pm the energy is −390, which is *higher* than −436. *Why:* higher energy means less stable, so atoms released at 60 pm slide outward toward 74 pm. Likewise at 90 pm (−405), they slide inward.

**Answer:** bond length $7.4 \times 10^{-11}$ m, bond energy 436 kJ/mol. Breaking one mole costs **+436 kJ**, and forming one mole releases 436 kJ.

---

#### Worked Example 2: Energy of a single bond

**Problem.** What energy does it take to break *one* H₂ molecule, in joules?

**Step 1: identify what 436 kJ/mol counts.** It is the energy for $6.022 \times 10^{23}$ bonds (one mole). *Why:* "per mole" is a counting-unit scale, and one bond is a tiny share of it.

**Step 2: build the chain.** Divide by Avogadro's constant, then convert kJ to J:

$$
\frac{436\ \text{kJ}}{1\ \text{mol}} \times \frac{1\ \text{mol}}{6.022\times10^{23}\ \text{bonds}} \times \frac{1000\ \text{J}}{1\ \text{kJ}}
$$

*Why:* each factor equals 1 and cancels one unit, leaving J per bond.

**Step 3: compute.** $436 / 6.022\times10^{23} = 7.24\times10^{-22}$ kJ. Multiplying by 1000 gives $7.24\times10^{-19}$ J. *Why:* 436 has three significant figures, so the answer keeps three, rounded once at the end.

**Answer:** $7.24 \times 10^{-19}$ J per bond. That is a minuscule amount, which is why chemists count bonds in moles.

---

#### Worked Example 3: Grams of H₂ to kJ (mole bridge)

**Problem.** How much energy is needed to break every bond in 5.00 g of H₂(g)?

**Step 1: write and check the atom ledger (ch03).** $\text{H}_2(g) \rightarrow 2\,\text{H}(g)$. Left: 2 H. Right: 2 H. ✓ *Why:* it must conserve atoms, and it shows that one mole of H₂ contains one mole of bonds.

**Step 2: molar mass.** $2 \times 1.008 = 2.016$ g/mol. *Why:* the atom tally is 2 H per molecule.

**Step 3: grams to moles.** $5.00\ \text{g} \times \dfrac{1\ \text{mol}}{2.016\ \text{g}} = 2.480\ \text{mol}$ (carry the extra digit). *Why:* the bond energy is per mole, so the grams must become moles first.

**Step 4: moles to energy.** $2.480\ \text{mol} \times \dfrac{436\ \text{kJ}}{1\ \text{mol}} = 1081\ \text{kJ}$, rounded to $1.08\times10^{3}$ kJ. *Why:* 5.00 has three significant figures.

**Step 5: sanity check.** About 2.5 mol × about 440 kJ/mol ≈ 1100 kJ. ✓

**Answer:** $+1.08\times10^{3}$ kJ **absorbed** (the plus sign means energy goes in).

---

**Faded Example 1** (the setup is done for you). Cl₂ has bond energy 243 kJ/mol. Find the energy to break all bonds in 10.0 g of Cl₂.

*Step 1 (given):* $\text{Cl}_2(g) \rightarrow 2\,\text{Cl}(g)$, with 2 Cl on each side, so one mole of molecules holds one mole of bonds.

> [!question] Faded Example 1: finish it  
> **Step 2:** What is the molar mass of Cl₂ (Cl = 35.45 g/mol)?  
> **Step 3:** How many moles of Cl₂ are in 10.0 g?  
> **Step 4:** How many kJ are needed, and is the sign + or −?

> [!check]- Answer & Why  
> **Step 2:** $2 \times 35.45 = 70.90$ g/mol, from the atom tally of two Cl per molecule.  
> **Step 3:** $10.0 / 70.90 = 0.1410$ mol. This is a magnitude check: 10 g is well under one molar mass, so the moles should be below 1. ✓  
> **Step 4:** $0.1410 \times 243 = 34.3$ kJ, and the sign is **+** (absorbed), because breaking bonds climbs the energy curve.

**Faded Example 2** (only the question is given).

> [!question] Faded Example 2: do it yourself  
> Br₂ has bond energy 193 kJ/mol (Br = 79.90 g/mol). How much energy is needed to break all bonds in 25.0 g of Br₂(g)? Write the equation, the molar mass, the moles, and the energy.

> [!check]- Answer & Why  
> Equation: $\text{Br}_2(g) \rightarrow 2\,\text{Br}(g)$ (2 Br on each side). Molar mass: $2 \times 79.90 = 159.8$ g/mol. Moles: $25.0/159.8 = 0.1564$ mol. Energy: $0.1564 \times 193 = 30.2$ kJ, absorbed. *Why:* the chain is always grams → moles → kJ, and the "per mole of bonds" equals "per mole of molecules" because each diatomic molecule has one bond.

---

#### Part B: Lewis dot symbols (counting the electrons that matter)

**Concrete.** When two atoms approach, the electrons that interact with the other nucleus are the outermost ones, the *valence electrons*. Core electrons sit close to their own nucleus under a strong pull (large $Z_\text{eff}/r^2$), so they stay put. Valence electrons are farther out and less tightly held, so a neighboring nucleus can attract them.

You get the valence count from the periodic table. For groups 1–2 it is the group number. For groups 13–18 it is the group number minus 10. Helium is the one exception to the pattern: it is in group 18 but has 2.

| Element | Group | Valence configuration | Valence electrons |
| --- | --- | --- | --- |
| H | 1 | 1s¹ | 1 |
| He | 18 | 1s² | 2 |
| Li | 1 | 2s¹ | 1 |
| C | 14 | 2s²2p² | 4 |
| N | 15 | 2s²2p³ | 5 |
| O | 16 | 2s²2p⁴ | 6 |
| F | 17 | 2s²2p⁵ | 7 |
| Cl | 17 | 3s²3p⁵ | 7 |
| Ne | 18 | 2s²2p⁶ | 8 |

**Representational.** A *Lewis dot symbol* is the element's symbol with one dot per valence electron on its four sides (top, right, bottom, left):

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 135" width="100%" role="img" aria-label="(svg_diagram) Lewis dot symbols for H, He, Li, C, N, O, F, Ne" font-family="sans-serif">  
<title>(svg_diagram) Lewis dot symbols: dots are valence electrons, spread to separate sides before pairing</title>  
<g font-size="26" text-anchor="middle" fill="currentColor">  
<text x="45" y="69">H</text><text x="135" y="69">He</text><text x="225" y="69">Li</text><text x="315" y="69">C</text><text x="405" y="69">N</text><text x="495" y="69">O</text><text x="585" y="69">F</text><text x="675" y="69">Ne</text>  
</g>  
<g fill="currentColor">  
<circle cx="45" cy="38" r="3.5" />  
<circle cx="130" cy="38" r="3.5" /><circle cx="140" cy="38" r="3.5" />  
<circle cx="225" cy="38" r="3.5" />  
<circle cx="315" cy="38" r="3.5" /><circle cx="341" cy="60" r="3.5" /><circle cx="315" cy="82" r="3.5" /><circle cx="289" cy="60" r="3.5" />  
<circle cx="400" cy="38" r="3.5" /><circle cx="410" cy="38" r="3.5" /><circle cx="431" cy="60" r="3.5" /><circle cx="405" cy="82" r="3.5" /><circle cx="379" cy="60" r="3.5" />  
<circle cx="490" cy="38" r="3.5" /><circle cx="500" cy="38" r="3.5" /><circle cx="521" cy="55" r="3.5" /><circle cx="521" cy="65" r="3.5" /><circle cx="495" cy="82" r="3.5" /><circle cx="469" cy="60" r="3.5" />  
<circle cx="580" cy="38" r="3.5" /><circle cx="590" cy="38" r="3.5" /><circle cx="611" cy="55" r="3.5" /><circle cx="611" cy="65" r="3.5" /><circle cx="580" cy="82" r="3.5" /><circle cx="590" cy="82" r="3.5" /><circle cx="559" cy="60" r="3.5" />  
<circle cx="670" cy="38" r="3.5" /><circle cx="680" cy="38" r="3.5" /><circle cx="701" cy="55" r="3.5" /><circle cx="701" cy="65" r="3.5" /><circle cx="670" cy="82" r="3.5" /><circle cx="680" cy="82" r="3.5" /><circle cx="649" cy="55" r="3.5" /><circle cx="649" cy="65" r="3.5" />  
</g>  
<g font-size="14" text-anchor="middle" fill="currentColor">  
<text x="45" y="118">1 e⁻</text><text x="135" y="118">2 e⁻</text><text x="225" y="118">1 e⁻</text><text x="315" y="118">4 e⁻</text><text x="405" y="118">5 e⁻</text><text x="495" y="118">6 e⁻</text><text x="585" y="118">7 e⁻</text><text x="675" y="118">8 e⁻</text>  
</g>  
</svg>

**Abstract: the drawing rule.**

1. Write the symbol.
2. Count the valence electrons from the group.
3. Place one dot on each side (top, right, bottom, left), *then* double up starting at the top.

The order of sides is a drawing convention. The "spread out before pairing" habit mirrors Hund's rule: two electrons crowded into the same region repel each other, so they spread out when they can.

> [!question] Check Part B  
> Draw the Lewis dot symbol for Cl, using only the periodic table. How many dots, and how do they compare with F's?

> [!check]- Answer & Why  
> Cl is in group 17, so it has $17 - 10 = 7$ valence electrons. The dots are drawn exactly like F's: top, right, and bottom paired, and left single. *Why:* elements in the same group share a valence configuration (3s²3p⁵ vs. 2s²2p⁵). Only the shell number differs, so the dot symbol is identical.

---

### First-Principles Mechanism & Misconceptions

**The causal chain.** The curve in Part A is the net result of competing electrostatic effects. Here is the chain:

```mermaid
flowchart TD
  A["Atoms far apart: net energy about 0"] --> B["Atoms approach: electron density builds up between the nuclei"]
  B --> C["Both nuclei attract that density: energy falls"]
  B --> D["Nucleus-nucleus and electron-electron repulsion also grow"]
  C --> E{"Which effect grows faster?"}
  D --> E
  E -->|"Attraction wins at moderate r"| F["Energy keeps falling"]
  E -->|"Repulsion wins at small r"| G["Energy rises steeply"]
  F --> H["Crossover point = energy minimum"]
  G --> H
  H --> I["Position of minimum = bond length. Depth of minimum = bond energy"]
```

**Why repulsion eventually wins.** Each nucleus is a tiny, dense point of positive charge (the alpha-scattering result). The force between two point charges grows as $1/r^2$, so halving the distance quadruples the push. The two electrons are spread out and can only partly screen the two bare protons from each other. At very small $r$ the repulsion overtakes everything else.

**Why the minimum is *lower* than separate atoms.** In the region between the nuclei, electron density is attracted to *both* positive charges at once. Putting the density there lowers the total energy more than the added repulsions raise it, but only down to a limit. The atoms don't sit frozen at the minimum. They jiggle back and forth around it, like a ball rolling in a bowl.

**Boundary conditions.**

- One curve describes **one bond between two atoms** in isolation (the gas phase). Real molecules with several bonds have more interactions, so tabulated bond energies are typically *averages* over many molecules.
- The listed bond energy is the *measured* energy to pull the atoms apart. It is slightly less than the raw depth of the curve (about 458 kJ/mol for H₂) because the atoms are never perfectly still. This does not change the picture.
- **Dots and lines are bookkeeping.** Real valence electrons are delocalized clouds of electron density, not dots at fixed positions. A Lewis symbol only counts the electrons.
- Lewis dot symbols as drawn here are for main-group elements (groups 1, 2, 13–18). Transition metals need other tools.

---

#### Misconception 1: "Breaking a bond releases energy"

> [!question] Predict  
> You see the claim "energy is released when bonds break." Use the H₂ curve. Starting from H₂ at the minimum (−436 kJ/mol), you pull the atoms apart to infinite separation. Does energy go *into* the system or *out of* it? How much, and what is the sign?

> [!check]- Answer & Why (Refute)  
> Energy goes **in**: $+436$ kJ per mole. The molecule sits at the bottom of the well, so moving up to zero means climbing, and climbing costs energy, just like lifting a ball out of a bowl (ch00.it07). Forming a bond is the reverse trip down, which **releases** 436 kJ per mole. This isn't just a convention. When H atoms recombine on a metal surface (atomic hydrogen welding), the released energy heats the metal to extreme temperatures.

**Repair.** Say it this way: **forming costs nothing and releases energy, and breaking always costs energy.** Both sentences describe the same 436 kJ with opposite signs. (Claims like "ATP releases energy when its bond breaks" confuse the whole reaction with a single bond; the net energy depends on all bonds broken *and* formed.)

---

#### Misconception 2: "A bond is a physical stick"

> [!question] Predict  
> In the H–H drawing, the line looks like a rod holding the atoms 74 pm apart. If that were true, what would happen when you push the atoms to 60 pm, and what does the energy curve say instead?

> [!check]- Answer & Why (Refute)  
> A rigid rod would not let you compress it, but the atoms *can* be pushed to 60 pm. It just costs energy (−390 instead of −436 kJ/mol), and they spring back. Nothing material connects them. What exists is **electron density between the nuclei that lowers the energy of that arrangement**. The curve is smooth and continuous with no "rod length" anywhere on it. The atoms also vibrate around 74 pm, which a stiff stick could not.

**Repair.** A "bond" is the name for the lowered-energy arrangement, and a Lewis line is a bookkeeping mark for it.

---

### Contrasting Cases

All five rows are diatomic molecules from the same family (gas-phase):

| Molecule | Bond length $r_0$ (pm) | Bond energy (kJ/mol) |
| --- | --- | --- |
| H₂ | 74 | 436 |
| F₂ | ≈143 | ≈159 |
| Cl₂ | 199 | 243 |
| Br₂ | 228 | 193 |
| I₂ | 267 | 151 |

(Values vary by a few percent between sources.)

**Non-example: two helium atoms.** Helium atoms attract each other with a well far shallower than 1 kJ/mol, whereas H₂'s well is 436. Room-temperature thermal jostling carries roughly 2.5 kJ/mol, so any pair of He atoms is knocked apart almost immediately. A minimum exists mathematically but it is far too shallow to make a lasting bond. A useful bond needs a deep well.

> [!question] Contrasting Cases: analyze  
> (a) Why does bond length increase from Cl₂ to Br₂ to I₂? (b) F₂ has the *smallest* atoms but weaker bonds than Cl₂. Suggest a reason, and say how confident you are.

> [!check]- Answer & Why  
> **(a)** Atomic radius grows down a group (added shells), so the outermost electrons sit farther from the nucleus and the atoms must stay farther apart before the repulsion takes over. For each molecule, $r_0$ is roughly twice the atom's size: for H₂ and Cl₂, half of 74 and 199 pm is 37 and 99.5 pm.  
> **(b)** A commonly given explanation is that F's tiny atoms sit so close together that the other valence electrons on each atom crowd and repel each other, partly cancelling the gain. Chemists still debate the details, so treat this as a *leading explanation*, not a settled mechanism. [Inference]

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, narrate the H₂ energy curve from large separation to very small separation. Name the three regions, say which force dominates in each, and say what the *position* and the *depth* of the minimum are called.

> [!check]- Answer & Why  
> Far apart: attractions and repulsions nearly cancel, so energy ≈ 0. At moderate distances: electron density builds up between the nuclei where both attract it, and attraction wins, so energy falls. At very small distances: nucleus–nucleus repulsion (∝ 1/r²) dominates and energy climbs steeply. The position of the minimum is the **bond length** (74 pm for H₂) and the depth is the **bond energy** (436 kJ/mol). The minimum exists because attraction and repulsion grow at different rates and cross.

> [!question] 2. Discrimination  
> A student writes: "Breaking one mole of H₂ releases 436 kJ because the bond energy is stored in a bond that acts like a stick." (a) Find and fix both errors. (b) Bond X–X has $r_0 = 120$ pm and energy 500 kJ/mol. Bond Y–Y has $r_0 = 150$ pm and energy 300 kJ/mol. Which has the deeper well, and which minimum lies at the smaller distance?

> [!check]- Answer & Why  
> (a) Breaking *absorbs* +436 kJ/mol (climbing out of the well); forming releases it. A bond is not a stick but a lowered-energy arrangement from electron density between the nuclei. (b) X–X has the deeper well (500 > 300) and the smaller bond length (120 < 150). The depth is read vertically and the position horizontally, so the two quantities are independent in principle even though they often move together in real data.

> [!question] 3. Novel transfer (HCl, a new molecule)  
> HCl(g) has bond energy 431 kJ/mol and bond length 127 pm. How much energy is needed to break every bond in 3.65 g of HCl? (H = 1.008, Cl = 35.45 g/mol.) Give the sign and the bond length in meters.

> [!check]- Answer & Why  
> Equation: $\text{HCl}(g) \rightarrow \text{H}(g) + \text{Cl}(g)$ (1 H and 1 Cl on each side). Molar mass $= 1.008 + 35.45 = 36.46$ g/mol. Moles: $3.65 / 36.46 = 0.1001$ mol. Energy: $0.1001 \times 431 = 43.1$ kJ, **absorbed** (+43.1 kJ). Length: $127 \times 10^{-12}$ m $= 1.27\times10^{-10}$ m. *Why it transfers:* the same curve logic and mole bridge work for any pair of atoms, because each molecule has one bond.

> [!question] 4. Lewis dot symbols  
> Draw the Lewis dot symbols for Na, P, and Ar using only the periodic table. State the count for each and explain why Na and Li look alike.

> [!check]- Answer & Why  
> **Na:** group 1, 1 dot. **P:** group 15, $15-10 = 5$ dots (top paired, right, bottom, left single). **Ar:** group 18, 8 dots (all four sides paired). Na and Li are both in group 1, so they share a valence configuration (ns¹), and their dot symbols are identical: one dot. Only the shell number differs, and the symbol doesn't show it.

> [!question] 5. Spiral link (ch03.it01 and ch00.it07)  
> H atoms combine to form H₂. (a) Write the balanced equation and verify it with an atom ledger. (b) How much energy is released when 1.00 g of H atoms combines? (c) Does the system end up at higher or lower potential energy, and by how much per mole of H₂?

> [!check]- Answer & Why  
> (a) $2\,\text{H}(g) \rightarrow \text{H}_2(g)$. Ledger: 2 H on the left, 2 H on the right. ✓ The coefficients are *mole* ratios: 2 mol H atoms make 1 mol H₂.  
> (b) $1.00\ \text{g H} \times \dfrac{1\ \text{mol}}{1.008\ \text{g}} = 0.9921$ mol H atoms. Then $0.9921\ \text{mol H} \times \dfrac{1\ \text{mol H}_2}{2\ \text{mol H}} = 0.4960$ mol H₂. Finally, $0.4960 \times 436 = 216$ kJ **released**. Check: ~1 mol of atoms makes ~0.5 mol of molecules, so about half of 436, which is about 218. ✓  
> (c) Lower: the system moves from zero (separated atoms) to −436 kJ/mol, so it sits 436 kJ/mol *lower*, and that difference is released to the surroundings.

---

### Retention Anchors

**Lean primitives**

- *Bond* = a potential-energy minimum between atoms, from electron density between the nuclei.
- *Bond length* = the position of the minimum (H₂: 74 pm). *Bond energy* = its depth (H₂: 436 kJ/mol).
- *Lewis dot symbol* = the element symbol with one dot per valence electron (groups 1–2: group number; groups 13–18: group − 10). Dots spread across four sides before pairing.

**Causal edges**

- Unlike charges attract and like charges repel, so four competing forces give one net curve.
- Attraction wins at moderate $r$ and repulsion (∝ 1/r²) wins at small $r$, which gives a minimum.
- Valence electrons are the ones far enough out to feel a neighboring nucleus, so they are the ones we count.
- Larger atoms give a longer $r_0$ (radius grows down a group).
- kJ/mol → per-bond energy needs ÷ $6.022\times10^{23}$; grams → kJ needs grams → moles → kJ.

**Refuted misconceptions**

- ✗ "Breaking a bond releases energy." ✓ Breaking costs energy, and forming releases the same amount.
- ✗ "A bond is a stick." ✓ A bond is a lowered-energy arrangement from electron density between the nuclei. Dots and lines are bookkeeping.

**Boundary:** One curve = one bond between two atoms in isolation. Lewis dots count electrons but are not where electrons sit.

**Next:** ch06.it02 applies the energy-minimum idea to atoms that give up electrons outright (ionic bonding).

## Ionic Bonding: Electron Transfer, Ion Charges, and the Lattice

## Ionic Bonding: Electron Transfer, Ion Charges, and the Lattice

### Advance Organizer

**Where this fits.** Chapter 6 treats every chemical bond as an *energy minimum*: atoms settle at the arrangement where the total potential energy is lowest. Unit ch06.it01 showed that attractions (opposite charges) and repulsions (like charges) balance at a bond length. Units ch05.it04 and ch05.it05 gave you two costs and a pull: ionization energy (energy needed to remove an electron from an atom), electron affinity (energy change when an atom gains an electron), and electronegativity (how strongly an atom pulls on electrons in a bond).

**The problem this unit solves.** When a metal such as sodium meets a strongly electron-pulling nonmetal such as chlorine, electrons move completely from one atom to the other. You will be able to:

1. predict the charge of a common main-group ion from the atom's electron arrangement,
2. explain why solid NaCl is an extended **lattice** (a repeating 3D pattern of ions) and not a collection of tiny NaCl molecules, and
3. explain why an ionic compound forms even though making ions costs energy.

**Boundary, stated up front.** The charge rules below work for Groups 1, 2, 13, and 15–17. Transition metals vary, tin (Sn) and lead (Pb) each form two different charges, and no real bond is 100% ionic.

---

> [!question] Entry Prediction  
> Take one **mole** of sodium atoms and one mole of chlorine atoms, both as separate gas atoms. Removing one electron from each Na atom costs 496 kJ per mole. Adding one electron to each Cl atom releases 349 kJ per mole.
>
> **Predict:** If we only turn the atoms into ions (Na⁺ and Cl⁻), does the process release energy overall, or cost energy? Then guess: does that mean NaCl should *not* form?
>
> Write your prediction before opening the answer.
>
> > [!check]- Answer & Why  
> > It **costs** energy: $+496 - 349 = +147$ kJ/mol. Making the ions alone is uphill. Yet sodium burns in chlorine gas, giving off heat and light, and leaves white NaCl. So something else must release more than 147 kJ/mol. That something is the attraction among the ions once they pack into a solid lattice, and the rest of this unit builds that argument.

---

### Intuition to Formalism (Concreteness Fading)

#### Stage 1 — Concrete scenario

Drop a small piece of hot sodium metal into a jar of yellow-green chlorine gas. It burns with a bright flame. Both the soft, shiny metal and the poisonous gas vanish, and a white, brittle, crystalline solid appears. That solid conducts electricity only after it is melted (or dissolved in water), not as a solid. This is a **chemical change**: new substances formed, and atoms were rearranged, not created or destroyed.

Balanced by atom-tally, the reaction is:

$$
2\,\text{Na}(s) + \text{Cl}_2(g) \rightarrow 2\,\text{NaCl}(s)
$$

The coefficients are mole ratios: 2 mol Na reacts with 1 mol Cl₂ to give 2 mol NaCl.

#### Stage 2 — Representational: which ion does an atom become?

The key question is *how many* electrons an atom gives up or takes on. Use the **successive ionization energies** (the energy to remove the 1st electron, then the 2nd, then the 3rd, and so on). Data in kJ/mol:

| Atom (Group) | 1st | 2nd | 3rd | 4th | Big jump appears after removing… |
| --- | --- | --- | --- | --- | --- |
| Na (1) | 496 | 4562 | — | — | 1 electron |
| Mg (2) | 738 | 1451 | 7733 | — | 2 electrons |
| Al (13) | 578 | 1817 | 2745 | 11577 | 3 electrons |

Each jump marks the point where the next electron comes from a **core shell** (an inner, already-full shell) rather than the **valence shell** (the outermost occupied shell). Two things make that core electron far harder to remove. It sits much closer to the nucleus (small $r$), and it is shielded by fewer electrons (larger effective nuclear charge $Z_{eff}$). Since the pull on an outer electron scales as $Z_{eff}/r^2$, both changes make the pull on it much stronger.

#### Stage 3 — Abstract rule

> **Main-group atoms form the ion whose electron arrangement matches the nearest noble gas, because removing or adding *more* electrons than that crosses a steep energy cliff.**

| Group | Valence electrons | Change | Ion charge | Matches |
| --- | --- | --- | --- | --- |
| 1 | 1 | lose 1 | +1 | noble gas one period earlier |
| 2 | 2 | lose 2 | +2 | noble gas one period earlier |
| 13 | 3 | lose 3 | +3 | noble gas one period earlier |
| 15 | 5 | gain 3 | −3 | noble gas in the same period |
| 16 | 6 | gain 2 | −2 | noble gas in the same period |
| 17 | 7 | gain 1 | −1 | noble gas in the same period |

Charge $=$ protons $-$ electrons, so Mg²⁺ has 12 protons and 10 electrons, the same electron count as neon.

---

#### Worked Example — Predict the Mg ion charge

**Goal:** Find the charge of the magnesium ion.

1. **Write the valence arrangement.** Mg has $Z=12$: $1s^2 2s^2 2p^6 3s^2$, which is [Ne]$3s^2$. The valence shell is $n=3$ with 2 electrons.
2. **Find the nearest noble gas.** Neon, [Ne], is reached by *losing* the two 3s electrons. Argon would need *gaining* 6 electrons, which is far more.
3. **Check with the cost data.** Removing 2 electrons costs $738 + 1451 = 2189$ kJ/mol. A third would cost 7733 kJ/mol, because it comes from the $n=2$ shell, which is closer to the nucleus and shielded only by the two $n=1$ electrons.
4. **State the result.** Mg loses 2 electrons, so protons $-$ electrons $= 12 - 10 = +2$. The ion is **Mg²⁺**.

> [!question] Faded Example — Al³⁺ (fill in the blanks)  
> **Goal:** Find the charge of the aluminum ion.
>
> 1. Al has $Z=13$. Its valence arrangement is [Ne]$3s^2 3p^1$. Valence electrons: ____.
> 2. Nearest noble gas by *losing* electrons: ____. Number lost: ____.
> 3. Cost check: $578 + 1817 + 2745 = $ ____ kJ/mol for the first three. The 4th costs 11577 kJ/mol, because ____.
> 4. Charge $=$ protons $-$ electrons $=$ ____.
>
> > [!check]- Answer & Why
> >
> > 1. Valence electrons: **3** (two 3s plus one 3p).
> > 2. Neon, losing **3** electrons.
> > 3. $578 + 1817 + 2745 = 5140$ kJ/mol. The 4th electron comes from the $n=2$ core shell (closer to the nucleus, shielded only by $n=1$), so the cost leaps to 11577 kJ/mol.
> > 4. $13 - 10 = +3$, so **Al³⁺**. Losing 3 electrons is affordable because the *next* step is so much more expensive.

---

### First-Principles Mechanism & Misconceptions

#### Why gain electrons? The nonmetal side

Oxygen is $1s^2 2s^2 2p^4$. Gaining two electrons fills the 2p subshell and reproduces neon's arrangement: **O²⁻**. Chlorine, [Ne]$3s^2 3p^5$, gains one to match argon: **Cl⁻**. An added electron lands in the valence shell, where the nucleus's $Z_{eff}$ is high (that is why Group 16 and 17 atoms have strongly negative electron affinities). Past the noble-gas arrangement, a further electron would have to start a *new* shell, far from the nucleus, so it is not held.

Why does Cl not lose 7 electrons to reach neon? Each removal costs more than the last, and the total would be enormous. Gaining one electron is much cheaper.

#### Energy ledger for NaCl (all values per mole, kJ/mol)

| Step | What happens | Energy |
| --- | --- | --- |
| 1 | Na solid → Na gas atoms (vaporizing the metal, called *sublimation*) | +107 |
| 2 | ½ Cl₂ → Cl atoms (breaking the Cl–Cl attachment) | +122 |
| 3 | Na(g) → Na⁺(g) + e⁻ (ionization energy) | +496 |
| 4 | Cl(g) + e⁻ → Cl⁻(g) (electron affinity) | −349 |
| 5 | Na⁺(g) + Cl⁻(g) → NaCl(s), ions falling into the lattice | **−787** |
|  | **Overall** | **−411** |

Check: $107 + 122 + 496 - 349 - 787 = -411$ kJ/mol. The overall change is strongly *downhill*.

```mermaid
flowchart TD
  A["Na solid + half Cl2 gas<br/>start: 0 kJ/mol"] -->|"+107 vaporize Na"| B["Na gas + half Cl2<br/>+107"]
  B -->|"+122 split Cl2 into atoms"| C["Na gas + Cl gas<br/>+229"]
  C -->|"+496 remove electron"| D["Na+ + e- + Cl<br/>+725"]
  D -->|"-349 electron joins Cl"| E["Na+ gas + Cl- gas<br/>+376 (peak: ions made, still apart)"]
  E -->|"-787 ions pack into lattice"| F["NaCl solid<br/>-411 (net downhill)"]
```

The ion-making steps (3 and 4) bring the system to its highest point (+376). The **lattice payback** (step 5, −787) more than repays the cost.

#### The lattice: why there is no "NaCl molecule" in the solid

Opposite charges attract and like charges repel, with force $\propto q_1 q_2 / r^2$. An ion has no way to "choose" one partner. Surround Na⁺ with Cl⁻ on all sides and the attraction is maximized, and the like-charged ions sit farther away, so repulsion is weaker. The result is an alternating 3D pattern.

<svg xmlns="http://www.w3.org/2000/svg" width="320" height="330" viewBox="0 0 320 330" role="img" aria-label="Two-dimensional slice of the NaCl lattice with alternating Na plus and Cl minus ions">  
 <title>(svg_diagram) Slice through the NaCl lattice: each ion is surrounded by opposite ions</title>  
 <rect width="320" height="330" fill="`#ffffff`" />  
   
 <circle cx="50" cy="50" r="22" fill="`#9ec5fe`" stroke="`#1d4ed8`" /><text x="50" y="55" text-anchor="middle" font-size="16" fill="#111">+</text>  
 <circle cx="110" cy="50" r="38" fill="`#b7e4c7`" stroke="`#2d6a4f`" /><text x="110" y="56" text-anchor="middle" font-size="20" fill="#111">−</text>  
 <circle cx="170" cy="50" r="22" fill="`#9ec5fe`" stroke="`#1d4ed8`" /><text x="170" y="55" text-anchor="middle" font-size="16" fill="#111">+</text>  
 <circle cx="230" cy="50" r="38" fill="`#b7e4c7`" stroke="`#2d6a4f`" /><text x="230" y="56" text-anchor="middle" font-size="20" fill="#111">−</text>  
   
 <circle cx="50" cy="110" r="38" fill="`#b7e4c7`" stroke="`#2d6a4f`" /><text x="50" y="116" text-anchor="middle" font-size="20" fill="#111">−</text>  
 <circle cx="110" cy="110" r="22" fill="`#9ec5fe`" stroke="`#1d4ed8`" /><text x="110" y="115" text-anchor="middle" font-size="16" fill="#111">+</text>  
 <circle cx="170" cy="110" r="38" fill="`#b7e4c7`" stroke="`#2d6a4f`" /><text x="170" y="116" text-anchor="middle" font-size="20" fill="#111">−</text>  
 <circle cx="230" cy="110" r="22" fill="`#9ec5fe`" stroke="`#1d4ed8`" /><text x="230" y="115" text-anchor="middle" font-size="16" fill="#111">+</text>  
   
 <circle cx="50" cy="170" r="22" fill="`#9ec5fe`" stroke="`#1d4ed8`" /><text x="50" y="175" text-anchor="middle" font-size="16" fill="#111">+</text>  
 <circle cx="110" cy="170" r="38" fill="`#b7e4c7`" stroke="`#2d6a4f`" /><text x="110" y="176" text-anchor="middle" font-size="20" fill="#111">−</text>  
 <circle cx="170" cy="170" r="22" fill="`#9ec5fe`" stroke="`#1d4ed8`" /><text x="170" y="175" text-anchor="middle" font-size="16" fill="#111">+</text>  
 <circle cx="230" cy="170" r="38" fill="`#b7e4c7`" stroke="`#2d6a4f`" /><text x="230" y="176" text-anchor="middle" font-size="20" fill="#111">−</text>  
   
 <circle cx="50" cy="230" r="38" fill="`#b7e4c7`" stroke="`#2d6a4f`" /><text x="50" y="236" text-anchor="middle" font-size="20" fill="#111">−</text>  
 <circle cx="110" cy="230" r="22" fill="`#9ec5fe`" stroke="`#1d4ed8`" /><text x="110" y="235" text-anchor="middle" font-size="16" fill="#111">+</text>  
 <circle cx="170" cy="230" r="38" fill="`#b7e4c7`" stroke="`#2d6a4f`" /><text x="170" y="236" text-anchor="middle" font-size="20" fill="#111">−</text>  
 <circle cx="230" cy="230" r="22" fill="`#9ec5fe`" stroke="`#1d4ed8`" /><text x="230" y="235" text-anchor="middle" font-size="16" fill="#111">+</text>  
 <text x="160" y="292" text-anchor="middle" font-size="12" fill="#111">Blue = Na⁺ (small), green = Cl⁻ (larger). Flat slice only:</text>  
 <text x="160" y="310" text-anchor="middle" font-size="12" fill="#111">in 3D each ion touches 6 opposite-charge neighbours.</text>  
</svg>

Notice that the Na⁺–Cl⁻ nearest-neighbour distance in the crystal is about 282 pm in *every* direction. No Na⁺ is closer to "its own" Cl⁻ than to any other. Each ion has six equally close opposite neighbours.

---

#### Misconception 1 — "NaCl exists as discrete NaCl molecules"

**Predict.** If solid NaCl were made of separate NaCl molecules, which should happen: it melts easily like a waxy molecular solid, and you could point to a specific Na–Cl pair?

**Refute.** Two observations contradict this.

- Solid NaCl melts at about 801 °C and boils near 1413 °C. Separating a lattice means overcoming attractions among *all* the ions, which takes a great deal of energy.
- Crystallography finds six equal-distance neighbours around each ion, so no pair is distinguished.

**Repair.** In NaCl the formula is a *ratio*: one Na⁺ for every Cl⁻, because each ion carries one unit of charge. It is a bookkeeping count, not a description of a molecule. "1 mol NaCl" means 6.022 × 10²³ Na⁺ ions together with 6.022 × 10²³ Cl⁻ ions, packed in a lattice. How to get these ratios for ions of other charges is the subject of the next unit.

#### Misconception 2 — "Atoms transfer electrons because they *want* full shells"

**Predict.** If "wanting a full shell" were the whole story, an O⁻ ion should readily accept a second electron to become O²⁻ (full 2p).

**Refute.** Measurements say otherwise. Adding the second electron to O⁻ *costs* about +750 kJ/mol, because the incoming electron is repelled by the ion's negative charge. A lone O²⁻ ion in the gas phase is not stable. In MgO, however, O²⁻ exists happily, because the lattice supplies enormous attraction. Likewise, removing Na's first electron costs 496 kJ/mol. An atom has no "desire," only energy: **whichever arrangement has lower total potential energy wins.**

**Repair.** The noble-gas arrangement is a *cost marker* that tells you which ion is cheapest to form (where the cost curve jumps). Whether the compound forms depends on the whole ledger, including lattice attraction.

---

### Contrasting Cases

|  | NaCl | MgO | Al³⁺ (Group 13 metal) | Non-example: Fe |
| --- | --- | --- | --- | --- |
| Ions | Na⁺, Cl⁻ | Mg²⁺, O²⁻ | Al³⁺ | Fe²⁺ *or* Fe³⁺ |
| Rule used | lose 1 / gain 1 | lose 2 / gain 2 | lose 3 (cheap until 4th) | No single cost jump; rule **fails** |
| Cost of making ions | +147 kJ/mol | +2189 for Mg²⁺ and +603 net for O²⁻ (−141 + 744) | 5140 kJ/mol | not predictable from groups |
| Lattice payback | −787 | −3791 | (large) | depends on compound |
| Net energy | −411 | −602 | — | — |

Full MgO ledger, per mole:

$$
148 + 738 + 1451 + 249 - 141 + 744 - 3791 = -602\ \text{kJ/mol}
$$

(148 = Mg sublimation, 249 = splitting ½ O₂ into O atoms.)

**What this contrast shows.**

- The ion-making cost for MgO is far larger than for NaCl, yet the compound is *more* stable, because the payback is larger still. Why the lattice values differ so much is the subject of ch06.it03.
- Fe is a non-example of the "nearest noble gas" rule. Transition metals form ions by removing outer s and d electrons that cost similar amounts, so more than one charge is cheap. Sn and Pb also form two charges.
- Group 14 (C, Si) mostly does *not* make simple ions: gaining or losing four electrons costs too much even with lattice payback.
- No bond is 100% ionic. In real ionic solids the electrons are still shared to a small degree, so "ionic" is an excellent model, not an exact one.

#### Worked Example — Mole-to-mass derivation for the reaction

**Problem.** 4.60 g of sodium burns completely in excess chlorine. What mass of NaCl forms?

**Balanced equation:** $2\,\text{Na} + \text{Cl}_2 \rightarrow 2\,\text{NaCl}$ (atom tally: 2 Na, 2 Cl on each side).

1. **Mass Na → mol Na.** Molar mass of Na is 22.99 g/mol:

   $$
   \frac{4.60\ \text{g}}{22.99\ \text{g/mol}} = 0.2001\ \text{mol Na}
   $$
2. **mol Na → mol NaCl (mole ratio from coefficients).**

   $$
   0.2001\ \text{mol Na} \times \frac{2\ \text{mol NaCl}}{2\ \text{mol Na}} = 0.2001\ \text{mol NaCl}
   $$
3. **mol NaCl → mass NaCl.** Molar mass NaCl $= 22.99 + 35.45 = 58.44$ g/mol:

   $$
   0.2001\ \text{mol} \times 58.44\ \text{g/mol} = 11.69\ \text{g}
   $$
4. **Round once** to 3 significant figures: **11.7 g NaCl.**
5. **Mass-conservation check.** Cl₂ needed: $0.2001 \times \tfrac{1}{2} = 0.1000$ mol $\times 70.90$ g/mol $= 7.09$ g. Then $4.60 + 7.09 = 11.69$ g, which matches. ✔

> [!question] Faded Example — Lithium and fluorine  
> **Problem.** 3.47 g Li reacts completely with excess F₂ by $2\,\text{Li} + \text{F}_2 \rightarrow 2\,\text{LiF}$. What mass of LiF forms? (Molar masses: Li 6.94 g/mol, LiF 25.94 g/mol.)
>
> 1. mol Li $= 3.47 \div$ ____ $=$ ____ mol
> 2. mol LiF $=$ ____ mol Li $\times$ (____ mol LiF / ____ mol Li) $=$ ____ mol
> 3. Mass LiF $=$ ____ mol $\times$ ____ g/mol $=$ ____ g (3 sig figs)
> 4. Mass of F₂ consumed $=$ ____ g, and the total reactant mass equals ____ g. ✔
>
> > [!check]- Answer & Why
> >
> > 1. $3.47 \div 6.94 = 0.500$ mol Li.
> > 2. $0.500 \times (2/2) = 0.500$ mol LiF. The coefficients are mole ratios, so Li and LiF are 1 : 1 here.
> > 3. $0.500 \times 25.94 = 12.97 \approx$ **13.0 g LiF**.
> > 4. F₂: $0.500 \times \tfrac12 = 0.250$ mol $\times 38.00$ g/mol $= 9.50$ g. Check: $3.47 + 9.50 = 12.97$ g ✔, so mass is conserved.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Explain, using successive ionization energies (Mg: 738, 1451, 7733 kJ/mol), why magnesium forms Mg²⁺ and not Mg³⁺. Then narrate in 2–3 sentences why NaCl forms even though turning Na and Cl atoms into ions costs +147 kJ/mol.
>
> > [!check]- Answer & Why  
> > The third electron must come from the $n=2$ core shell. It is much closer to the nucleus and shielded only by $n=1$ electrons, so the pull $\propto Z_{eff}/r^2$ is far stronger and the cost jumps to 7733 kJ/mol. The extra attraction gained in the lattice cannot pay for that. For NaCl, the ion-making steps raise the energy to +376 kJ/mol (the ledger peak), but when the gaseous ions pack into the lattice, each ion is surrounded by six opposite neighbours and the system drops by 787 kJ/mol. The overall change is −411 kJ/mol, which is why the compound forms.

> [!question] 2. Discrimination  
> For each atom, say which charge the "nearest noble gas" rule predicts, or say that the rule fails: **K, S, Ga, Fe, Sn.**
>
> > [!check]- Answer & Why  
> > **K** → K⁺ (Group 1, lose 1). **S** → S²⁻ (Group 16, gain 2 to match argon). **Ga** → Ga³⁺ (Group 13, lose 3 as Al does). **Fe** → rule fails (transition metal; Fe²⁺ and Fe³⁺ both occur). **Sn** → rule fails (two common charges, Sn²⁺ and Sn⁴⁺). The rule works where one cost jump stands out, which is not true for transition metals or Sn and Pb.

> [!question] 3. Novel transfer  
> Predict the ion charges in K + Br₂ and calculate the mass of KBr (molar mass 119.00 g/mol) formed from 7.82 g K (39.10 g/mol) with excess Br₂, using $2\,\text{K} + \text{Br}_2 \rightarrow 2\,\text{KBr}$. Show the four-step bridge and verify mass conservation.
>
> > [!check]- Answer & Why  
> > Ions: K⁺ (Group 1) and Br⁻ (Group 17, gain 1 to match krypton). Steps: mol K $= 7.82/39.10 = 0.2000$ mol; mol KBr $= 0.2000 \times 2/2 = 0.2000$ mol; mass KBr $= 0.2000 \times 119.00 = 23.8$ g. Check: Br₂ consumed $= 0.1000$ mol $\times 159.80$ g/mol $= 15.98$ g, and $7.82 + 15.98 = 23.80$ g ✔. The result matches the lattice story: the product is a solid of K⁺ and Br⁻ ions, counted in moles of "KBr" pairs, not molecules.

> [!question] 4. Spiral link (Coulomb's law, ch00.it06; ionization energy, ch05.it04)  
> In the NaCl lattice, a Na⁺ has Cl⁻ neighbours at 282 pm and next-nearest Na⁺ neighbours at about 399 pm ($282 \times \sqrt{2}$). Using $F \propto q_1 q_2/r^2$, compare the *magnitude* of the attraction between one nearest Na⁺–Cl⁻ pair and the repulsion between one next-nearest Na⁺–Na⁺ pair, and say what this implies for the lattice overall.
>
> > [!check]- Answer & Why  
> > The charges have equal magnitude, so only $1/r^2$ matters: $\dfrac{(399)^2}{(282)^2} = (\sqrt{2})^2 = 2.0$. The nearest-neighbour attraction is twice as strong as the next-nearest repulsion. Each ion has 6 attracting neighbours at 282 pm, and the repulsions come from ions farther away, so attraction outweighs repulsion overall. That net attraction is the source of the −787 kJ/mol payback that offsets the ionization cost of removing Na's outer electron (496 kJ/mol).

---

### Retention Anchors

**Primitives**

- Ion charge = protons − electrons.
- Main-group ions match the nearest noble-gas arrangement: Group 1 → +1, 2 → +2, 13 → +3, 15 → −3, 16 → −2, 17 → −1.
- Ionic solid = extended alternating lattice of ions; the formula is a ratio, not a molecule.

**Causal edges**

- Core-shell electrons are closer to the nucleus and feel higher $Z_{eff}$ → pull $\propto Z_{eff}/r^2$ jumps → the ionization cost leaps after the valence electrons are gone → the charge stops there.
- Making ions costs energy (NaCl: +147 net for atoms; ledger peak +376) → ions packing into the lattice releases more (−787) → net −411 kJ/mol → the compound forms.
- Each ion has several equal-distance opposite neighbours → no "pair" exists → melting requires breaking the whole lattice (NaCl 801 °C).

**Refuted misconceptions**

- ✘ "NaCl is made of NaCl molecules." → ✔ It is a lattice; NaCl is a ratio.
- ✘ "Atoms want full shells." → ✔ Net energy decides, including lattice payback (O²⁻ is unstable alone but exists in MgO).

**Boundaries**

- Rules hold for Groups 1, 2, 13, 15–17. Transition metals vary, Sn and Pb form two charges, Group 14 rarely makes simple ions, and no bond is 100% ionic.

**Next:** ch06.it03 uses these ions to write ionic formulas and explains why the lattice payback differs between compounds.

## Ionic Formulas and Lattice Energy: Charge Neutrality and Coulomb Scaling

## Ionic Formulas and Lattice Energy: Charge Neutrality and Coulomb Scaling

### Advance Organizer

**Goal.** Given two ions, you will (1) write the neutral formula of the compound they form, and (2) rank which of two similar ionic solids holds its ions together more strongly, using only ion charges and ion sizes.

**Prerequisites (one-line refreshers).**

- *Ionic bonding (ch06.it02):* a metal atom gives up electrons to become a positive ion (**cation**), a nonmetal atom gains them to become a negative ion (**anion**), and the ions stack in an extended alternating **lattice**.
- *Reading formulas (ch01.it04):* a subscript multiplies the atom just before it, and a subscript after parentheses multiplies everything inside, so Ca(OH)₂ contains 1 Ca, 2 O and 2 H.

**New ideas (three).**

1. **Charge-neutrality rule:** the positive and negative charge in a formula must add to zero.
2. **Formula unit:** the smallest repeating whole-number ratio of ions in an ionic solid.
3. **Lattice-energy scaling:** the attraction holding a lattice together scales as $q_1q_2/r$.

**When to use this.** Use it whenever you are told which ions are present, including polyatomic ions, which are supplied as ready-made charged units, and you must name the formula or compare attractions. It does not tell you *which* charges an element forms. That comes from valence configuration (ch06.it02), or from being told.

> [!question] Entry Prediction  
> A student combines Mg²⁺ with O²⁻ by "swapping the charges into subscripts" and writes **Mg₂O₂**. Separately, a second student combines Al³⁺ with O²⁻.
>
> 1. Is Mg₂O₂ electrically neutral? Is it still the formula you should write?
> 2. What is the smallest ratio of Al³⁺ to O²⁻ that is neutral?

> [!check]- Answer & Why
>
> 1. Mg₂O₂ is neutral: $2(+2) + 2(-2) = 0$. But it is not the right formula, because it is just MgO written twice over. The repeating pattern in the crystal is one Mg²⁺ per O²⁻, so the formula must show the **smallest** whole-number ratio: **MgO**. Neutral is necessary, but not sufficient.
> 2. Two Al³⁺ and three O²⁻ ($+6$ and $-6$), so **Al₂O₃**. No smaller pair of whole numbers balances. The swapped charges happen to give the smallest ratio here, which is why the shortcut seems to work until it hits Mg²⁺/O²⁻.

---

### Conceptual Why + Worked Example

#### Why the charges must cancel

A crystal you can hold is not measurably charged. A solid with leftover net charge would strongly repel its own surface and pull oppositely charged particles out of the air. Coulomb's law (like charges repel, unlike attract, force $\propto q_1q_2/r^2$) makes any imbalance very costly. A lower-energy solid is one where every positive charge is surrounded by enough negative charge to cancel it.

So the rule is signed addition of charge (net charge, from the earlier unit):

$$
a\,(q_+) + b\,(q_-) = 0 \quad\Longleftrightarrow\quad a\,|q_+| = b\,|q_-|
$$

where $a$ and $b$ are how many cations and anions appear in the formula, and the formula uses the **smallest whole numbers** that satisfy it. That smallest repeating ratio is the **formula unit**. NaCl is not a molecule. The crystal is a huge lattice, and "NaCl" only says that the ions come in a 1 : 1 ratio.

#### Concrete → representational → abstract

*Concrete (charge tokens):* Al³⁺ carries three "+" tokens and O²⁻ carries two "−" tokens. Pair them off.

```
Al³⁺ Al³⁺      →  + + +   + + +      (6 positive tokens)
O²⁻  O²⁻  O²⁻ →  − −   − −   − −     (6 negative tokens)   net = 0
```

*Representational (ledger):*

| Ion | Charge | Count | Contribution |
| --- | --- | --- | --- |
| Al³⁺ | +3 | 2 | +6 |
| O²⁻ | −2 | 3 | −6 |
| **Net** |  |  | **0** |

*Abstract:* find the smallest $a, b$ with $3a = 2b$. The least common multiple of 3 and 2 is 6, so $a = 2$ and $b = 3$, giving Al₂O₃.

```mermaid
flowchart TD
    A["Write each ion with its charge"] --> B["Find smallest whole numbers a, b with a x |q+| = b x |q-|"]
    B --> C{"Polyatomic ion needed more than once?"}
    C -->|"yes"| D["Put the whole ion in parentheses, subscript outside"]
    C -->|"no"| E["Write the count as a subscript; omit a subscript of 1"]
    D --> F["Verify: total positive = total negative"]
    E --> F
```

#### Worked example 1: Mg²⁺ with O²⁻ (refuting "swap without reducing")

1. **Charges:** $+2$ and $-2$.
2. **Balance:** $2a = 2b$, so the smallest whole numbers are $a = 1,\ b = 1$.
3. **Write:** MgO (a subscript of 1 is never written).
4. **Why not Mg₂O₂?** Swapping gives subscripts 2 and 2. They balance, but they share a common factor of 2, and a formula unit is the *smallest* repeating ratio. **Always reduce.**

#### Worked example 2: Ca²⁺ with OH⁻ (polyatomic ion supplied)

1. Treat OH⁻ as **one unit with charge −1**. Its internal makeup is not needed here.
2. **Balance:** $2a = 1b$, so $a = 1,\ b = 2$.
3. Two OH⁻ units are needed, so wrap the unit: **Ca(OH)₂**. Without parentheses, "CaOH₂" would mean 2 H and only 1 O, which breaks the ion apart.
4. **Check:** $+2 + 2(-1) = 0$. Atom tally: 1 Ca, 2 O, 2 H, so 5 atoms per formula unit.

#### Worked example 3: from formula to grams (mole bridge)

How much aluminium is in 25.0 g of Al₂O₃?

1. **Molar mass of one formula unit:** $2(26.98) + 3(16.00) = 101.96$ g/mol.
2. **Mass → moles of formula units:** $25.0\ \text{g} \times \dfrac{1\ \text{mol Al}_2\text{O}_3}{101.96\ \text{g}} = 0.2452$ mol (carry extra digits).
3. **Formula → ion ratio:** each formula unit has 2 Al, so $0.2452 \times 2 = 0.4904$ mol Al.
4. **Moles → grams:** $0.4904\ \text{mol} \times 26.98\ \text{g/mol} = 13.2$ g Al (3 significant figures).
5. **Sanity check:** Al is $\dfrac{53.96}{101.96} \approx 53\%$ of the mass, and half of 25 g is 12.5 g, so 13.2 g is reasonable.

---

### Why Lattice Energy Scales as $q_1q_2/r$

**Lattice energy** is the energy released when separated gaseous ions come together to form one mole of solid lattice. Equivalently, it is the energy you must supply to pull the lattice apart into free ions (kJ/mol of formula units). It is the *depth of the potential-energy well* from the energy-versus-separation curve, scaled up to a whole crystal. A deeper well means a more stable, harder-to-break solid.

For one pair of opposite charges, the stored-energy form of Coulomb's law gives

$$
\text{depth of well} \;\propto\; \frac{q_1\,q_2}{r}
$$

(force goes as $1/r^2$, but the stored energy goes as $1/r$). Here $q_1$ and $q_2$ are the ion charges in units of $e$ (1, 2, 3, …), and $r$ is the distance between the ion centres. For a touching pair, $r = r_{\text{cation}} + r_{\text{anion}}$. Two facts from ch05.it03 feed $r$: a cation is smaller than its parent atom, and ionic radius grows going down a group.

> [!question] Mid-unit Prediction  
> NaF and NaI have the same charges (+1 and −1). I⁻ is much larger than F⁻. Which solid has the larger lattice energy, and why?

> [!check]- Answer & Why  
> **NaF.** The charge product is identical, so only $r$ differs. The smaller F⁻ lets the ions sit closer, which makes $1/r$ larger and the well deeper. Bigger ions are *farther apart*, so the attraction is weaker, not stronger.

#### Worked example 4: MgO vs NaCl, and NaF vs NaI

Reference ionic radii (approximate, from standard tables): Na⁺ 102 pm, Mg²⁺ 72 pm, Cl⁻ 181 pm, O²⁻ 140 pm, F⁻ 133 pm, I⁻ 220 pm.

| Solid | $q_1q_2$ | $r = r_+ + r_-$ (pm) | $q_1q_2 / r$ (per pm) | Observed lattice energy (≈ kJ/mol) |
| --- | --- | --- | --- | --- |
| MgO | $2 \times 2 = 4$ | $72 + 140 = 212$ | 0.0189 | 3795 |
| NaCl | $1 \times 1 = 1$ | $102 + 181 = 283$ | 0.00353 | 787 |
| NaF | 1 | $102 + 133 = 235$ | 0.00426 | 923 |
| NaI | 1 | $102 + 220 = 322$ | 0.00311 | 704 |

- **MgO > NaCl.** The prediction is a ratio of $0.0189/0.00353 \approx 5.3$, and the observed ratio is about 4.8. Doubling both charges quadruples the numerator, while the smaller $r$ adds further. Charge dominates.
- **NaF > NaI.** The prediction is $322/235 \approx 1.37$, and the observed ratio is about 1.31. The ranking is correct, and the size of the gap is close.

This refutes the second misconception directly: **larger ions give weaker, not stronger, ionic attraction**, because $r$ sits in the denominator.

---

### Faded Example

**Part A.** Ba²⁺ with PO₄³⁻ (a supplied polyatomic ion). Fill the blanks.

1. Charges: Ba is ___, PO₄ is ___.
2. Smallest whole numbers with $2a = 3b$: $a = $ ___, $b = $ ___.
3. PO₄³⁻ is needed more than once, so the formula is ___.
4. Verify: $a(+2) + b(-3) = $ ___.
5. Molar mass: 3(137.33) + 2(\text{___}) + 8(\text{___}) = ___ g/mol, using P = 30.97 and O = 16.00.

> [!question] Faded Example, Part A  
> Complete steps 1–5 on paper before opening the key.

> [!check]- Answer & Why
>
> 1. $+2$ and $-3$.
> 2. $a = 3,\ b = 2$. The least common multiple of 2 and 3 is 6: three Ba²⁺ give $+6$, and two PO₄³⁻ give $-6$.
> 3. **Ba₃(PO₄)₂.** The parentheses keep the phosphate as one unit, and the 2 outside multiplies P and all four O.
> 4. $3(+2) + 2(-3) = +6 - 6 = 0$.
> 5. $3(137.33) + 2(30.97) + 8(16.00) = 411.99 + 61.94 + 128.00 = 601.93$ g/mol. The atom tally is 3 Ba, 2 P and 8 O, which gives 13 atoms per formula unit. Atoms per formula multiply the same way when counting.

**Part B.** Rank LiF and NaF. Li⁺ = 76 pm, Na⁺ = 102 pm, F⁻ = 133 pm. Fill the blanks.

1. $q_1q_2$ for both: ___.
2. $r$(LiF) = ___ pm; $r$(NaF) = ___ pm.
3. The larger lattice energy belongs to ___ because ___.

> [!question] Faded Example, Part B  
> Complete the three blanks before opening the key.

> [!check]- Answer & Why
>
> 1. Both are $1 \times 1 = 1$, so charge cannot separate them.
> 2. $76 + 133 = 209$ pm for LiF, and $102 + 133 = 235$ pm for NaF.
> 3. **LiF**, because the smaller $r$ gives a larger $q_1q_2/r$. Observed values (about 1037 vs 923 kJ/mol) agree.

---

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | Fix |
| --- | --- | --- |
| **Metal with more than one possible charge** (Fe, Cu) | Neutrality fixes the *ratio* only once the charge is known. FeO and Fe₂O₃ are both neutral, with Fe²⁺ and Fe³⁺ respectively. | Use the charge stated in the problem, for example Fe³⁺ with O²⁻ gives Fe₂O₃. |
| **Forgetting parentheses** | CaOH₂ shows the wrong atom counts. | Parenthesize a polyatomic ion whenever its count is above 1. |
| **Not reducing** | Mg₂O₂ or Ca₂O₂ are not formula units. | Divide the subscripts by their common factor. |
| **Calling NaCl a molecule** | The crystal has no isolated NaCl pairs. | Count in *formula units*; molar mass is per formula unit. |
| **Comparing unlike lattices with $q_1q_2/r$** | The simple ranking holds for **similar simple binary lattices**: the same ion-count ratio and the same crystal arrangement (NaCl and MgO are both 1 : 1). A 1 : 2 solid like MgCl₂ has a different geometry, so the pair-only estimate is unreliable. | Compare like with like. |
| **Charge and size pull opposite ways** | Ranking by "charge only" or "size only" can be wrong. | Compute $q_1q_2/r$ for both and compare the numbers. |
| **Assuming neutrality chooses the charges** | A formula can balance on paper for ions that do not form. | Take charges from valence configuration or from the problem statement. |

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> (a) Write the formula for each combination, with charges as given:  
> (i) Al³⁺ with SO₄²⁻; (ii) Mg²⁺ with NO₃⁻; (iii) Fe³⁺ with O²⁻.  
> (b) Rank KCl, NaCl and CaO from **lowest to highest** lattice energy, given Na⁺ 102 pm, K⁺ 138 pm, Ca²⁺ 100 pm, Cl⁻ 181 pm, O²⁻ 140 pm.

> [!check]- Answer & Why  
> (a) (i) **Al₂(SO₄)₃**: $3a = 2b$ gives $a = 2,\ b = 3$ ($+6$, $-6$), and the sulfate is parenthesized because there are 3 of them.  
> (ii) **Mg(NO₃)₂**: $2a = 1b$ gives $a = 1,\ b = 2$.  
> (iii) **Fe₂O₃**: the stated charge Fe³⁺ gives $3a = 2b$, so $a = 2,\ b = 3$.
>
> (b) **KCl < NaCl < CaO.** KCl and NaCl share $q_1q_2 = 1$, but $r$(KCl) $= 138 + 181 = 319$ pm is larger than $r$(NaCl) $= 283$ pm. CaO has $q_1q_2 = 4$ and $r = 240$ pm, so $4/240 = 0.0167$ against $1/283 = 0.00353$. Charge dominates. Observed values are about 715, 787 and 3414 kJ/mol.

> [!question] Transfer  
> (a) Ca²⁺ combines with N³⁻. Write the formula.  
> (b) Rank MgO and SrO (Sr²⁺ = 118 pm; use the radii above for Mg²⁺ and O²⁻).  
> (c) Calculate the mass of calcium in 50.0 g of Ca(OH)₂, with molar masses Ca 40.08, O 16.00, H 1.008 g/mol, showing the mass → mol → mol → mass chain.

> [!check]- Answer & Why  
> (a) **Ca₃N₂**: $2a = 3b$ gives $a = 3,\ b = 2$ ($+6$, $-6$). No parentheses are needed, because N³⁻ is a single-atom ion.
>
> (b) **MgO > SrO.** The charges are identical ($2 \times 2 = 4$). $r$(MgO) $= 72 + 140 = 212$ pm and $r$(SrO) $= 118 + 140 = 258$ pm, so the smaller $r$ wins. Observed values are about 3795 vs 3217 kJ/mol.
>
> (c) Molar mass of Ca(OH)₂ $= 40.08 + 2(16.00 + 1.008) = 74.10$ g/mol.
>
> - Mass → mol of formula units: $50.0\ \text{g} \div 74.10\ \text{g/mol} = 0.6748$ mol.
> - Formula → ratio: 1 Ca per formula unit, so 0.6748 mol Ca.
> - Mol → mass: $0.6748 \times 40.08 = 27.0$ g Ca.
> - Check: Ca is $40.08/74.10 \approx 54\%$ of the mass, and $0.54 \times 50.0 \approx 27$ g.

---

### Retention Anchors

**Decision triggers**

- Two ions given → write both charges → find the smallest whole numbers with total positive = total negative.
- Polyatomic ion needed more than once → parentheses, subscript outside.
- "Which solid is more stable or has the higher lattice energy?" → compare $q_1q_2/r$, with $r = r_+ + r_-$.

**Invariants**

- The net charge of a formula unit is **zero**, and the ratio is always in **smallest whole numbers**.
- Larger charge product → deeper well. Larger $r$ → shallower well.
- Subscripts count atoms per formula unit, so they set the mole ratios used in mass calculations.

**Error traps**

- ✗ Mg₂O₂, Ca₂O₂: not reduced.
- ✗ CaOH₂: missing parentheses.
- ✗ "Bigger ions bond more strongly": $r$ is in the denominator.
- ✗ Applying $q_1q_2/r$ to lattices with different ion ratios or structures.
- ✗ Guessing the charge of a variable-charge metal instead of using the stated one.

## Covalent Bonding: Shared Pairs, Bond Order, and the Octet Heuristic

## Covalent Bonding: Shared Pairs, Bond Order, and the Octet Heuristic

### Advance Organizer

**Where this fits.** Earlier in this chapter you saw that a bond is a *potential-energy minimum*: a separation at which attraction and repulsion balance and the system sits lower in energy than the separated atoms (ch06.it01). You also saw that **electronegativity** (how strongly an atom pulls on electrons it shares) rises toward the upper right of the periodic table (ch05.it05). Ionic bonding was the first answer to "how do atoms lower their energy?": a metal hands electrons to a nonmetal and the ions attract.

**The problem this unit solves.** Many familiar substances, such as O₂ and N₂ in air, H₂O, and the carbon chains in fuels and plastics, are made only of nonmetals. Two nonmetal atoms both hold their electrons tightly, so neither will hand electrons over. This unit explains what happens instead, how to predict *how many* bonds an atom forms, and why some bonds are shorter and stronger than others.

**Four ideas, in order.**

1. A shared pair of electrons lowers energy because it attracts both nuclei.
2. Single, double, and triple bonds differ in how many pairs are shared (the **bond order**), which sets length and strength.
3. The octet and duet rules are shortcuts, not laws.
4. How to turn bond energies per mole into energies for a *mass* of substance, by hand.

---

> [!question] Entry Prediction  
> Two fluorine atoms meet. Fluorine's first ionization energy (energy to remove one electron from an atom) is about **1681 kJ/mol**. Adding an electron to a fluorine atom *releases* about **328 kJ/mol** (its electron affinity).
>
> (a) Would it lower energy for one F atom to give an electron to the other, making F⁺ and F⁻? Estimate the net energy cost per mole.  
> (b) F₂ nevertheless exists as a stable molecule, with 159 kJ/mol needed to pull it apart. Predict, in one sentence, what lowers the energy *if* electrons are not transferred.
>
> Commit to answers before opening the key.

> [!check]- Answer & Why  
> (a) No. The transfer costs about $1681 - 328 = +1353$ kJ/mol. Only one ion pair forms, not an extended lattice, so there is nowhere near enough attraction to repay that cost. Neither atom will give up an electron for nothing.  
> (b) The two atoms **share** electrons. Each nucleus attracts electrons that also belong, in part, to the other atom. Sharing costs no ionization energy and still puts negative charge between two positive nuclei, which lowers the energy.

---

### Intuition to Formalism (Concreteness Fading)

#### Stage 1: Concrete (two hydrogen atoms)

Each hydrogen atom is one proton with one electron. Bring two of them together slowly and follow the electrostatic forces (Coulomb's law: like charges repel, unlike attract, force $\propto q_1 q_2 / r^2$):

| Separation | What happens | Net effect |
| --- | --- | --- |
| Far apart | Each atom is neutral overall; forces are negligible | Energy ≈ 0 (reference) |
| Closer | Each electron begins to feel the *other* proton's pull; the electron clouds overlap | Energy falls |
| At 74 pm | Gains from attraction are balanced by proton–proton and electron–electron repulsion | **Energy minimum**, 436 kJ/mol below separated atoms |
| Closer than 74 pm | The two positive nuclei repel steeply | Energy rises sharply |

At the minimum, the two electrons are most likely to be found in the region **between** the nuclei. There, each electron is attracted to *both* protons at once, a bigger lowering of energy than either electron achieves near only one proton.

**Why a pair?** An orbital (a region where an electron is likely to be found) holds at most two electrons, and Pauli exclusion says they must have opposite spins. The overlap region between two nuclei therefore holds a **pair**. A **shared pair** is this two-electron region attracted to both nuclei, and the link it forms is a **covalent bond**.

#### Stage 2: Representational

```mermaid
flowchart TD
  A["Two nonmetal atoms: both hold electrons tightly"] --> B{"Transfer an electron?"}
  B -->|"Ionization cost is large, little attraction to repay it"| C["No ions form"]
  A --> D["Each nucleus attracts electrons of the other atom"]
  D --> E["Electron density builds up between the nuclei"]
  E --> F["Attraction balances nuclear repulsion at one separation: the bond length"]
  F --> G["Energy is lower than for separate atoms: the bond energy"]
  G --> H["More shared pairs mean more density between nuclei, so shorter and stronger"]
```

Lewis dot symbols show the sharing. A dot is a valence electron, and a shared pair is written between the symbols:

- H· + ·H → **H:H** (written H–H, one shared pair)

#### Stage 3: Abstract rule

> **Covalent bond:** two atoms lower their energy by sharing electron pairs located between their nuclei. **Bond order** = number of shared pairs between the two atoms (1 = single, 2 = double, 3 = triple).

---

### First-Principles Mechanism & Misconceptions

#### Why more shared pairs means shorter and stronger

Take carbon atoms joined by one, two, or three shared pairs. Each added pair puts more negative charge between the two positive nuclei. That has two effects:

- **More attraction** pulling the nuclei together, so more energy is needed to separate them (a deeper well).
- **Better screening** of the nucleus–nucleus repulsion, so the nuclei can sit closer before repulsion balances attraction (a minimum shifted inward).

Measured average values for carbon–carbon bonds:

| Bond | Bond order | Length (pm) | Bond energy (kJ/mol) |
| --- | --- | --- | --- |
| C–C | 1 | 154 | 347 |
| C=C | 2 | 134 | 614 |
| C≡C | 3 | 120 | 839 |

(svg_diagram)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 540 420" role="img" aria-labelledby="wells-title" width="100%" style="max-width:600px">  
 <title id="wells-title">Schematic potential energy versus nuclear separation for C–C, C=C, and C≡C: higher bond order gives a deeper well at a shorter separation (svg_diagram)</title>  
 <line x1="60" y1="20" x2="60" y2="380" stroke="currentColor" stroke-width="1.5" />  
 <line x1="60" y1="380" x2="520" y2="380" stroke="currentColor" stroke-width="1.5" />  
 <line x1="60" y1="100" x2="520" y2="100" stroke="currentColor" stroke-width="1" stroke-dasharray="5,4" opacity="0.5" />  
 <text x="66" y="94" font-size="11" fill="currentColor">0 = separated atoms</text>  
 <text x="14" y="200" font-size="12" fill="currentColor" transform="rotate(-90 14 200)">Potential energy</text>  
 <text x="200" y="412" font-size="12" fill="currentColor">Separation between nuclei (pm)</text>  
 <path d="M130,40 Q140,352 150,352 Q185,352 260,100 L510,100" fill="none" stroke="`#2f855a`" stroke-width="2.5" />  
 <path d="M193,40 Q203,284 213,284 Q248,284 323,100 L510,100" fill="none" stroke="`#c05621`" stroke-width="2.5" />  
 <path d="M283,40 Q293,204 303,204 Q338,204 413,100 L510,100" fill="none" stroke="`#2b6cb0`" stroke-width="2.5" />  
 <line x1="150" y1="380" x2="150" y2="374" stroke="currentColor" /><text x="130" y="396" font-size="11" fill="currentColor">120</text>  
 <line x1="213" y1="380" x2="213" y2="374" stroke="currentColor" /><text x="194" y="396" font-size="11" fill="currentColor">134</text>  
 <line x1="303" y1="380" x2="303" y2="374" stroke="currentColor" /><text x="284" y="396" font-size="11" fill="currentColor">154</text>  
 <line x1="345" y1="262" x2="375" y2="262" stroke="`#2b6cb0`" stroke-width="3" /><text x="382" y="266" font-size="12" fill="currentColor">C–C: 154 pm, 347 kJ/mol</text>  
 <line x1="345" y1="287" x2="375" y2="287" stroke="`#c05621`" stroke-width="3" /><text x="382" y="291" font-size="12" fill="currentColor">C=C: 134 pm, 614 kJ/mol</text>  
 <line x1="345" y1="312" x2="375" y2="312" stroke="`#2f855a`" stroke-width="3" /><text x="382" y="316" font-size="12" fill="currentColor">C≡C: 120 pm, 839 kJ/mol</text>  
</svg>

The curves are schematic but the minimum positions and depths are the measured values. Notice that the triple bond is not three times the single bond (839 vs 3 × 347 = 1041): each added pair helps, but by a little less.

#### Misconception 1: "Covalent bonds always share electrons equally"

**Predict.** In H–F, hydrogen has electronegativity about 2.20 and fluorine about 3.98 (the scale from ch05.it05). Do you expect the shared pair to sit exactly midway?

**Refute.** In H₂ and F₂ the two atoms are identical, so their pull on the pair is identical and the sharing is equal. In H–F the pair is still shared, because there is still density between the nuclei, but fluorine's nucleus pulls on it far more strongly (higher effective nuclear charge acting at a short distance). The pair spends more of its time near fluorine.

**Repair.** *Shared* does not mean *shared equally*. Equal sharing happens when the two atoms have the same electronegativity. Otherwise the pair is pulled toward the more electronegative atom. A later unit puts numbers on this.

#### Misconception 2: "The octet rule is a law every atom obeys"

**Predict.** Boron has 3 valence electrons and forms three bonds in BF₃. Each shared pair counts toward boron's shell, so boron ends up with only 6 electrons around it. Do you expect nature to force a stop at 8?

**Refute.** Nothing forces it. The only "law" is that the arrangement with the lowest energy is the one that occurs. BF₃ exists, is stable, and has 6 electrons counted around boron. Other counterexamples are NO (it has an odd total number of electrons, so they cannot all be paired) and SF₆ (12 electrons counted around sulfur).

**Repair.** The octet and duet rules are **heuristics**: quick rules of thumb that are usually right but have no guarantee. The next section explains why they often work and where they stop working.

---

### Octet and Duet: Why the Heuristic Works

Valence electrons fill the outermost shell. For period-2 atoms the outer shell has one 2s orbital and three 2p orbitals, four orbitals holding two electrons each, so the shell is "full" at **8**. Hydrogen and helium have only the 1s orbital, so their shell is full at **2**. When atoms share a pair, each atom *counts* that pair toward its own shell.

#### Worked Example: counting for F₂

1. Fluorine has 7 valence electrons (group 17).
2. Two F atoms share **one** pair, so each F counts that pair as 2 electrons.
3. The other 6 valence electrons on each F stay with that atom and also count.
4. Each F counts $6 + 2 = 8$, a full shell.

The same logic gives a quick prediction for how many bonds an atom forms:

$$
\text{bonds} \approx (\text{shell capacity}) - (\text{valence electrons})
$$

with capacity 8 (octet) for C, N, O, F and 2 (duet) for H.

| Atom | Valence e⁻ | Capacity | Predicted bonds | Seen in |
| --- | --- | --- | --- | --- |
| H | 1 | 2 | 1 | H₂, HF |
| F | 7 | 8 | 1 | F₂, HF |
| O | 6 | 8 | 2 | O₂ (double), H₂O |
| N | 5 | 8 | 3 | N₂ (triple), NH₃ |
| C | 4 | 8 | 4 | CH₄, C₂H₄, C₂H₂ |

**Boundary conditions.** The heuristic is most reliable for the period-2 atoms C, N, O, and F. They are small, and their outer shell has only four orbitals, so 8 acts as a ceiling. It fails for BF₃ (too few electrons), NO (odd number of electrons), and SF₆ (more than 8). The reasons for those exceptions come in later units. For now, use the rule as a first guess and keep it humble.

---

### Worked Example: From Bond Energy to a Mass of Substance

Bond energy is given **per mole of bonds**. To find the energy for a real sample you must convert mass to moles with a unit factor, since a balance measures grams and not bonds.

**Problem.** How much energy is needed to break all the N≡N bonds in **14.0 g of N₂**? (Bond energy of N≡N ≈ 945 kJ/mol.)

**Step 1: Molar mass.** $M(\text{N}_2) = 2 \times 14.007 = 28.014$ g/mol. *Why:* molar mass converts between a mass on a scale and a count of molecules.

**Step 2: Moles of N₂.**

$$
14.0\ \text{g} \times \frac{1\ \text{mol}}{28.014\ \text{g}} = 0.49975\ \text{mol}
$$

*Why:* the grams cancel, leaving moles. *Sanity check:* 14.0 is half of 28, so about half a mole is right.

**Step 3: Moles of bonds.** Each N₂ molecule has exactly **one** N≡N link, so mol of bonds = 0.49975 mol. (Triple means three shared *pairs*, but still one bond between the two atoms, and bond energy is per bond.)

**Step 4: Energy.**

$$
0.49975\ \text{mol} \times 945\ \frac{\text{kJ}}{\text{mol}} = 472.3\ \text{kJ} \approx 472\ \text{kJ}
$$

Three significant figures follow from 14.0 g. We carried extra digits and rounded once.

**Per bond (optional).** Dividing by Avogadro's constant gives the energy of a single bond:

$$
\frac{945\,000\ \text{J/mol}}{6.022\times10^{23}\ \text{mol}^{-1}} = 1.57\times10^{-18}\ \text{J}
$$

#### Faded Example

**Problem.** How much energy is needed to break all the O=O bonds in **16.0 g of O₂**? (O=O ≈ 498 kJ/mol; each O₂ has one O=O link.)

Step 1 is done for you: $M(\text{O}_2) = 2 \times 15.999 = 31.998$ g/mol.

> [!question] Step 2  
> Convert 16.0 g of O₂ to moles. Then do a magnitude sanity check.

> [!check]- Answer & Why  
> $16.0\ \text{g} \times \frac{1\ \text{mol}}{31.998\ \text{g}} = 0.50003\ \text{mol}$. The grams cancel. Check: 16.0 is half of about 32, so about 0.5 mol is right.

> [!question] Step 3 and 4  
> How many moles of O=O bonds are there, and how much energy is needed?

> [!check]- Answer & Why  
> Each O₂ molecule has one O=O link, so mol of bonds = 0.50003 mol. Energy = $0.50003 \times 498 = 249.0$ kJ, so **249 kJ** (3 significant figures). The units mol × kJ/mol leave kJ.

---

### Worked Example: A Balanced Equation as a Mass Bridge

Nitrogen's three bonds (from the table above) are why ammonia is NH₃: N makes three single bonds, one to each H. Ammonia forms by

$$
\text{N}_2 + 3\,\text{H}_2 \rightarrow 2\,\text{NH}_3
$$

**Check the balance.** N: 2 = 2 (1 × 2 on the left, 2 × 1 on the right). H: 3 × 2 = 6 and 2 × 3 = 6. Balanced.

**Problem.** How many grams of H₂ react with 14.0 g of N₂, and how many grams of NH₃ form?

The coefficients are **mole ratios, not mass ratios**, so we use the four-step bridge: mass A → mol A → mol B → mass B.

1. **mass N₂ → mol N₂:** $14.0\ \text{g}/28.014\ \text{g/mol} = 0.49975$ mol.
2. **mol N₂ → mol H₂:** $0.49975\ \text{mol N}_2 \times \frac{3\ \text{mol H}_2}{1\ \text{mol N}_2} = 1.49925$ mol H₂.
3. **mol H₂ → mass H₂:** $1.49925 \times 2.016\ \text{g/mol} = 3.0225$ g → **3.02 g**.
4. **mol N₂ → mol NH₃ → mass NH₃:** $0.49975 \times \frac{2}{1} = 0.9995$ mol; $M(\text{NH}_3) = 14.007 + 3(1.008) = 17.031$ g/mol; $0.9995 \times 17.031 = 17.02$ g → **17.0 g**.

**Mass-conservation check:** reactants $14.0 + 3.02 = 17.02$ g, product 17.0 g. They agree, as conservation of mass requires.

---

### Contrasting Cases

| Case | Atoms | Energetics | Result | Bond order / bonds |
| --- | --- | --- | --- | --- |
| **F₂** | F + F | Ionization too costly; sharing lowers energy | Covalent, equal sharing | 1 pair; each F counts 8 |
| **O₂** | O + O | O needs 2 bonds, so shares two pairs | Covalent, shorter and stronger than a single bond | 2 pairs (498 kJ/mol) |
| **N₂** | N + N | N needs 3 bonds, so shares three pairs | Very short, very strong (945 kJ/mol); N₂ is hard to break, which is why air is mostly unreactive N₂ | 3 pairs |
| **H–F** | H + F | Sharing still lowers energy | Covalent, but pair pulled toward F | 1 pair; unequal sharing |
| **Non-example: NaCl** | Na (metal) + Cl (nonmetal) | Na's ionization cost is repaid by Cl's electron gain *and* the lattice attraction | Ionic: transfer and an extended lattice, not molecules | No shared pair |
| **Non-example: BF₃** (heuristic fails) | B + 3 F | Stable anyway | Boron counts 6, not 8 | Octet rule is not a law |

**What varies, what stays fixed.** Across F₂, O₂, N₂ the *number of shared pairs* changes (1, 2, 3), and with it the length and strength. Across the covalent cases, the common feature is that no ions form, because sharing costs nothing in ionization energy. NaCl differs because a metal's low ionization energy makes transfer affordable.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In your own words, explain why two chlorine atoms (both nonmetals) bond by sharing electrons and not by transferring one. Include what the shared pair does to the energy.

> [!check]- Answer & Why  
> Each Cl has a high ionization energy and no strongly electropositive partner, so transferring an electron would cost a lot of energy without enough attraction between a single ion pair to repay it. Sharing a pair puts negative charge between the nuclei, where it is attracted to both, and this lowers the energy below that of separated atoms. The energy minimum is the bond length and its depth is the bond energy.

> [!question] 2. Discrimination: bond order  
> Predict the order of **length** (shortest to longest) and **strength** (weakest to strongest) for N–N, N=N, and N≡N. Then choose which of the following matches the measured data: (i) N–N 145 pm, N=N 125 pm, N≡N 110 pm; (ii) N–N 110 pm, N=N 125 pm, N≡N 145 pm.

> [!check]- Answer & Why  
> Option (i). More shared pairs put more negative charge between the nuclei, increasing attraction and screening repulsion, so the bond is shorter and needs more energy to break: N≡N is shortest and strongest, N–N longest and weakest.

> [!question] 3. Discrimination: octet as heuristic  
> A student writes: "Since carbon needs 4 bonds by the octet rule, any carbon compound must have four bonds on every carbon, or it cannot exist." Give one reason this overstates the rule, using a case from this unit.

> [!check]- Answer & Why  
> The octet rule is a heuristic, not a law. It works well for C, N, O, F, but BF₃ exists with only 6 electrons counted around boron, NO has an odd number of electrons, and SF₆ has more than 8 around sulfur. Which arrangement occurs is decided by energy minimization, not by the rule.

> [!question] 4. Novel transfer: mole-to-mass derivation by hand  
> Water forms by $2\,\text{H}_2 + \text{O}_2 \rightarrow 2\,\text{H}_2\text{O}$. (a) Check that it is balanced. (b) For **4.00 g of H₂**, find the grams of O₂ needed and the grams of H₂O formed. (c) Verify conservation of mass. Use $M(\text{H}_2) = 2.016$, $M(\text{O}_2) = 31.998$, $M(\text{H}_2\text{O}) = 18.015$ g/mol.

> [!check]- Answer & Why  
> (a) H: 2 × 2 = 4 and 2 × 2 = 4; O: 2 = 2. Balanced.  
> (b) mol H₂ = $4.00/2.016 = 1.984$. mol O₂ = $1.984 \times \frac{1}{2} = 0.9921$; mass O₂ = $0.9921 \times 31.998 = 31.7$ g. mol H₂O = $1.984 \times \frac{2}{2} = 1.984$; mass = $1.984 \times 18.015 = 35.7$ g.  
> (c) $4.00 + 31.7 = 35.7$ g reactants = 35.7 g product. Coefficients give mole ratios, so we convert through moles and not directly between grams.

> [!question] 5. Novel transfer: bond energy for a sample  
> The H–H bond energy is 436 kJ/mol. How much energy is needed to break every H–H bond in 5.00 g of H₂?

> [!check]- Answer & Why  
> mol H₂ = $5.00\ \text{g} / 2.016\ \text{g/mol} = 2.480$ mol. Each H₂ has one H–H bond, so mol of bonds = 2.480. Energy = $2.480 \times 436 = 1081$ kJ ≈ **1.08 × 10³ kJ**. Units: mol × kJ/mol = kJ.

> [!question] 6. Spiral link (ch05.it05 and ch06.it01)  
> (a) In H–Cl (electronegativities about 2.20 and 3.16), which atom does the shared pair sit nearer, and why? (b) Sketch in words what the energy-versus-separation curve for H₂ looks like and where the minimum is.

> [!check]- Answer & Why  
> (a) Chlorine. Its higher electronegativity means a stronger pull on the shared pair (greater effective nuclear charge acting on the pair), so sharing is unequal.  
> (b) At large separation the energy is about 0. As the atoms approach, energy falls as attraction wins, reaches a minimum at about 74 pm (436 kJ/mol below separated atoms), then rises steeply at closer distances as nuclear repulsion dominates.

---

### Retention Anchors

- **Why share:** two nonmetals cannot pay the ionization cost, and sharing lowers energy at no such cost.
- **Mechanism:** a shared pair puts negative charge between two nuclei, so each nucleus is attracted to it. The energy minimum is the bond length and its depth is the bond energy.
- **Bond order:** number of shared pairs (1, 2, 3). More pairs means shorter and stronger, but less than proportional (C–C 154 pm/347, C=C 134/614, C≡C 120/839).
- **Bonds from the shell:** bonds ≈ capacity − valence electrons (8 for C, N, O, F; 2 for H).
- **Octet/duet:** a heuristic from filled valence shells. It is most reliable for C, N, O, F and fails for BF₃, NO, SF₆.
- **Refuted:** "covalent means equal sharing" (the pair is pulled toward the more electronegative atom) and "the octet rule is a law" (energy minimization is the law).
- **Mole-to-mass:** coefficients are mole ratios. Use mass → mol → mol → mass, and check conservation of mass.
- **Next:** ch06.it05 turns these ideas into a deterministic procedure for drawing Lewis structures.

## Drawing Lewis Structures: A Deterministic Procedure

## Drawing Lewis Structures: A Deterministic Procedure

### Advance Organizer

**Goal:** Given a molecular formula or ion (H₂O, NH₃, CO₂, HCN, NH₄⁺), produce a correct **Lewis structure** on paper using a fixed sequence of steps. A Lewis structure is a bookkeeping drawing that shows which atoms are joined and where every valence electron sits. In it, a line is a **bond** (a shared pair of electrons), and a **lone pair** is two valence electrons that stay on one atom.

**Prerequisites (one-line refreshers):**

- *ch06.it04:* A shared pair lowers energy by attracting both nuclei, and atoms tend to end up with 8 electrons around them (the octet) or 2 for hydrogen (the duet).
- *ch05.it01:* For a main-group element, the **valence electrons** (the outermost-shell electrons) equal the last digit of its group number (groups 13–18 use group − 10).
- *ch01.it04:* In a formula, a subscript multiplies the atom before it, and a charge superscript like ⁺ belongs to the whole ion.

**When this applies:** small molecules and polyatomic ions made of H, C, N, O. The formula tells you which atom is central, or you are told how the atoms connect.

| Element | Group | Valence electrons $v$ | Electrons still needed to fill (8 − $v$, or 2 − $v$ for H) |
| --- | --- | --- | --- |
| H | 1 | 1 | 1 |
| C | 14 | 4 | 4 |
| N | 15 | 5 | 3 |
| O | 16 | 6 | 2 |

---

### Entry Prediction

> [!question] Entry Prediction  
> Two students start water, H₂O.
>
> - **Student A** adds up *all* the electrons of every neutral atom: 1 + 1 + 8 = **10**.
> - **Student B** adds up only the *valence* electrons: 1 + 1 + 6 = **8**.
>
> Each student then draws O in the middle bonded to both H atoms and gives every atom a full shell. Predict what goes wrong for A, and why the two inner electrons of oxygen should not be in the drawing at all.

> [!check]- Answer & Why  
> After two bonds (4 electrons), A has 6 left. Oxygen takes 4 as two lone pairs, leaving a stray pair with nowhere sensible to go. Forcing it onto O gives oxygen 10 electrons, which no stable arrangement supports. B has 4 left, and they fit exactly as two lone pairs on O.
>
> Oxygen's 1s² electrons sit in the filled inner shell, held close to the nucleus and shielded from neighbours. Sharing happens in the outermost shell, where electrons from two atoms can overlap and be attracted to both nuclei. A Lewis structure draws only the electrons that can take part in sharing: the valence electrons.

---

### Conceptual Why + Worked Example

#### Why the steps work

Three physical facts drive the procedure.

1. **Electrons are conserved.** The drawing must contain exactly the electrons the atoms bring, like the atom tally from balancing equations. For an ion, adjust for its charge:

$$
V = \sum v_i - q
$$

Here $q$ is the ion's charge. A cation ($q=+1$) has lost an electron, so $V$ drops by 1. An anion ($q=-1$) has gained one, so $V$ rises by 1.

2. **Why 8 and 2?** The outer shell of these atoms has one s orbital and three p orbitals, and each orbital holds 2 electrons: $2 \times (1+3) = 8$. Hydrogen's only shell (n = 1) has just one orbital, so it holds 2 electrons.
3. **Every shared pair counts for both atoms.** Each atom's full shell must be accounted for. A bond pair is supplied once but fills two atoms, so each bond gives 2 "extra" counted electrons. That yields a cross-check on the number of bonds $B$:

$$
N_{\text{need}} = 8\,(\text{non-H atoms}) + 2\,(\text{H atoms}), \qquad B = \frac{N_{\text{need}} - V}{2}
$$

**Misconception refuted: "Hydrogen can sit in the middle or bond twice."** Hydrogen's single orbital is full with one shared pair (the duet). A second bond would put 4 electrons around H, which has no room for them. Hydrogen is therefore always an outer atom with exactly one bond.

**Misconception refuted: "Count all electrons."** Only valence electrons are counted, adjusted for charge (see the Entry Prediction).

#### The procedure

```mermaid
flowchart TD
  A["1. Count V: sum of valence electrons, adjusted for charge"] --> B["2. Skeleton: central atom joined to the others by single bonds; subtract 2 per bond"]
  B --> C["3. Give outer atoms lone pairs until each has an octet; H already has its duet"]
  C --> D["4. Any electrons left over go on the central atom as lone pairs"]
  D --> E{"Does every atom have an octet or duet?"}
  E -- "No" --> F["5. Promote: turn a lone pair on an outer atom into a second or third bond to the central atom"]
  F --> E
  E -- "Yes" --> G["6. Recount: electrons in the drawing must equal V"]
```

---

#### Worked Example 1: H₂O (no promotion needed)

1. **Count $V$.** $2(1) + 6 = 8$. *Why:* each H brings 1, O brings 6, and the molecule is neutral.
2. **Skeleton.** H is never central, so O is central: H–O–H. Two bonds use 4 electrons, leaving $8 - 4 = 4$.
3. **Outer atoms.** Each H already has its duet (one bond), so nothing is placed here.
4. **Leftover to the central atom.** Oxygen has 4 electrons from its two bonds and receives the remaining 4 as two lone pairs.
5. **Check shells.** O has $4 + 4 = 8$ and each H has 2, so no promotion is needed.
6. **Recount.** 2 bonds × 2 + 2 lone pairs × 2 = 8 = $V$ ✓. Bond-count check: $N_{\text{need}} = 8 + 4 = 12$, so $B = (12-8)/2 = 2$ ✓.

```
   ··
H — O — H
   ··
```

---

#### Worked Example 2: CO₂ (promotion needed)

1. **Count $V$.** $4 + 2(6) = 16$.
2. **Skeleton.** C is central: O–C–O. Two bonds use 4 electrons, leaving 12.
3. **Outer atoms first.** Each O has 2 electrons from its bond and needs 6 more, which is 3 lone pairs. That uses $2 \times 6 = 12$ electrons, so 0 remain. *Why outer first:* it is where the electrons are needed most visibly.
4. **Leftover.** None.
5. **Check shells.** Each O has $2 + 6 = 8$, but C has only 2 bonds = 4 electrons. **Promote:** one lone pair on each O becomes a second bond to C. Now C has 4 bonds (8 electrons), and each O has 2 bonds + 2 lone pairs (8 electrons).
6. **Recount.** 4 bonds × 2 + 4 lone pairs × 2 = 16 = $V$ ✓. Bond-count check: $N_{\text{need}} = 24$, so $B = (24-16)/2 = 4$ ✓.

```
 ··     ··
 O ═ C ═ O
 ··     ··
```

*Promotion moves no electrons in or out.* A pair that sat on O is now shared between O and C, so the total stays 16.

---

#### Worked Example 3: NH₄⁺ (ion charge)

1. **Count $V$.** $5 + 4(1) - (+1) = 8$. *Why subtract:* the ion has lost one electron compared with the neutral atoms.
2. **Skeleton.** N is central with four single bonds to H. That uses all 8 electrons, so 0 remain.
3. **Outer atoms.** Each H has its duet.
4. **Leftover.** None, so N has no lone pair.
5. **Check shells.** N has 4 bonds = 8 electrons, so no promotion is needed.
6. **Recount.** 4 × 2 = 8 = $V$ ✓. Bond-count check: $N_{\text{need}} = 8 + 8 = 16$, so $B = 4$ ✓.

```
     H
|
H —  N  — H      (draw the whole ion in brackets with a + charge)
|
     H
```

Neutral nitrogen usually makes 3 bonds (table above), yet here it makes 4. The electron count decides the structure, not a memorised bonding habit.

---

### Faded Example

> [!question] Faded Example: HCN  
> The connectivity is given as H–C–N. Fill in the blanks.
>
> 1. $V = 1 + 4 + 5 =$ ____.
> 2. Two single bonds use ____ electrons, leaving ____.
> 3. H already has its ____. N has 2 electrons from its bond and needs ____ more, which is ____ lone pairs. Electrons left after this: ____.
> 4. C has ____ bonds, so ____ electrons around it. It needs ____ more.
> 5. Promote ____ lone pairs from N into bonds to C. The C–N link is now a ____ bond.
> 6. Recount: ____ bond pairs × 2 + ____ lone pair(s) × 2 = ____ = $V$?
> 7. Bond-count check: $N_{\text{need}} =$ ____, so $B =$ ____.

> [!check]- Answer & Why
>
> 1. $V = 10$.
> 2. 4 electrons are used, leaving 6.
> 3. H has its duet. N needs 6 more, which is 3 lone pairs, leaving 0.
> 4. C has 2 bonds, so 4 electrons, and needs 4 more.
> 5. Promote 2 lone pairs from N, so C–N becomes a triple bond. Each promoted pair is now shared, so it counts for C and N at once. C ends with 4 pairs (8 electrons), and N keeps 1 lone pair + 3 bond pairs (8 electrons).
> 6. 4 bond pairs (1 + 3) × 2 + 1 lone pair × 2 = 10 ✓.
> 7. $N_{\text{need}} = 2 + 8 + 8 = 18$, so $B = (18-10)/2 = 4$ ✓.
>
> 
>
```
H — C ≡ N:
```
>
> The count tells you how many promotions are needed: carbon was short by 4 electrons, so two pairs had to move, giving a triple bond.

---

### Boundary Conditions & Failure Modes

The procedure produces a **candidate** structure. It is not a proof that the structure is the best one.

- **Connectivity must be given or obvious.** Two different atom arrangements can share one formula, and the electron count cannot choose between them. Here H is outer, and the unique or carbon-like atom is central.
- **Choosing between candidates is not covered.** When more than one valid-looking drawing satisfies steps 1–6, ranking them needs a tool introduced in the next unit (*ch06.it06*, starting with formal charge).
- **The count can refuse to work.** If $V$ is odd, you cannot pair every electron. If $B$ comes out fractional, or some atom cannot reach 8 however you promote, the procedure has hit its limit. Do not force a wrong answer. These are signals for the next unit's tools.
- **Not for ionic solids.** NaCl is a repeating lattice with no molecules to draw. The procedure suits molecules and polyatomic ions.
- **A Lewis structure is not a shape.** H–O–H on paper looks straight, but this drawing records only connections and electron placement. Angles come in a later unit.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Exit Check  
> Work by hand, writing all six steps and the bond-count check.
>
> **(a) Unassisted:** Draw NH₃ (N is central).
>
> **(b) Transfer, ion:** Draw H₃O⁺ (O is central).
>
> **(c) Transfer, promotion:** Draw H₂CO, with C central bonded to two H atoms and one O.
>
> **(d) Stoichiometry bridge:** Using the structure of H₂O from Worked Example 1, how many lone pairs are in 18.0 g of water? (Use molar mass 18.02 g/mol and $N_A = 6.022 \times 10^{23}$ mol⁻¹.)

> [!check]- Answer & Why  
> **(a)** $V = 5 + 3 = 8$. Three bonds use 6, leaving 2, which become one lone pair on N. N has $6 + 2 = 8$ and each H has its duet. Recount: 3 × 2 + 1 × 2 = 8 ✓. Check: $N_{\text{need}} = 8 + 6 = 14$, so $B = 3$ ✓.
>
> 
>
> ```
>    H — N — H
|        (N has one lone pair, ··)
>        H
> ```
>
> **(b)** $V = 6 + 3 - (+1) = 8$. Three bonds use 6, leaving 2, which become one lone pair on O. O has 8 electrons. The ion has the same electron count as NH₃. Check: $N_{\text{need}} = 8 + 6 = 14$, so $B = 3$ ✓. Write it in brackets with a + charge.
>
> **(c)** $V = 2(1) + 4 + 6 = 12$. Three single bonds use 6, leaving 6. O needs 6, which is 3 lone pairs, leaving 0. C has only 3 bonds (6 electrons), so promote one lone pair from O into a second C–O bond. This gives C=O with 2 lone pairs on O, and C has 4 bonds. Recount: 4 bond pairs × 2 + 2 lone pairs × 2 = 12 ✓. Check: $N_{\text{need}} = 2 + 2 + 8 + 8 = 20$, so $B = 4$ ✓.
>
> **(d)** Moles: $18.0\ \text{g} \times \dfrac{1\ \text{mol}}{18.02\ \text{g}} = 0.999\ \text{mol}$. Molecules: $0.999 \times 6.022\times10^{23} = 6.02 \times 10^{23}$. Each H₂O has 2 lone pairs, so the total is $\approx 1.20 \times 10^{24}$ lone pairs. The structure converts "one molecule" into a count that scales by the mole, just as the atom tally scales in stoichiometry.

---

### Retention Anchors

**Decision triggers**

- A formula is given → write $V = \sum v_i - q$ first.
- Hydrogen appears → it is outer, with exactly one bond.
- Electrons left after the skeleton → outer atoms to octets first, then the central atom.
- A central atom still short of 8 → promote a lone pair from a neighbour into a bond.

**Invariants**

- The electrons in the drawing always equal $V$, and promotion never changes the total.
- Each bond contributes 2 electrons to the atoms on both ends.
- Check: $B = (N_{\text{need}} - V)/2$ must match the bonds you drew, counting a double bond as 2 and a triple bond as 3.

**Error traps**

| Trap | Fix |
| --- | --- |
| Counting all electrons (e.g., 10 for H₂O) | Valence electrons only |
| Forgetting charge adjustment | Cation: subtract. Anion: add |
| Placing H in the centre or giving it 2 bonds | The duet means one bond |
| Skipping the recount | Always verify the total equals $V$ |
| Trusting "N always has 3 bonds" | The electron count decides, as in NH₄⁺ |

**Next:** *ch06.it06* handles what to do when a candidate does not fit or more than one candidate fits.

## Formal Charge, Resonance, and Octet Exceptions

## Formal Charge, Resonance, and Octet Exceptions

### Advance Organizer

**Position:** Chapter 6, chemical bonding as energy minimization (unit 41 of 50).

**Prerequisite refresher:** To draw a Lewis structure, you count the valence (outer-shell) electrons, adjust for ion charge, join the atoms with single bonds, place lone pairs (unshared pairs), and turn lone pairs into multiple bonds where an atom is short of electrons.

**The problem:** That procedure can leave you with three kinds of trouble.

| Trouble | Tool in this unit |
| --- | --- |
| Two or more different structures use the right number of electrons | **Formal charge** helps you choose |
| Several equally good structures exist, and none matches experiment alone | **Resonance** combines them |
| No sensible structure gives every atom eight electrons | **Octet exceptions** tell you when that is acceptable |

> [!question] Entry Prediction  
> A Lewis structure of ozone, O₃, shows one O=O double bond and one O–O single bond. Typical lengths are about 121 pm for the double bond and 148 pm for the single bond (1 pm = 10⁻¹² m).
>
> What will an experiment find? Commit to one answer and write your reason.
>
> - **A.** One bond near 121 pm and one near 148 pm
> - **B.** Two identical bonds with a length in between
> - **C.** Two identical bonds, both near 121 pm

> [!check]- Answer & Why  
> **B.** Both bonds measure about 128 pm. The two ends of O–O–O are equivalent, and nothing makes the left side the "double" side. A single Lewis drawing has to put the second shared pair somewhere, but the real molecule spreads it over both sides. If you chose A, you trusted the drawing as a picture of the molecule, which is the habit this unit repairs.

---

### Concrete-to-Abstract Model

#### 1. Formal charge: who gets which electron?

**Concrete case.** Carbon dioxide has 4 + 6 + 6 = 16 valence electrons. Both drawings below use all 16 and give every atom an octet (eight electrons around it).

```text
        ..          ..                              ..
 P:     O  =  C  =  O             Q:     : O  ≡  C  -  O :
        ··          ··                              ··
```

To compare them, do some bookkeeping. **Pretend every bond is shared exactly equally.** Each atom keeps all of its own lone electrons, plus one electron from each bond.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 180" role="img" style="max-width:420px;width:100%">  
<title>Splitting a bond to find formal charge (svg_diagram)</title>  
<text x="180" y="20" text-anchor="middle" font-size="12" fill="currentColor">Cut each shared pair down the middle (svg_diagram)</text>  
<circle cx="90" cy="80" r="20" fill="none" stroke="currentColor" />  
<text x="90" y="85" text-anchor="middle" font-size="16" fill="currentColor">C</text>  
<circle cx="240" cy="80" r="20" fill="none" stroke="currentColor" />  
<text x="240" y="85" text-anchor="middle" font-size="16" fill="currentColor">O</text>  
<circle cx="148" cy="80" r="4" fill="currentColor" />  
<circle cx="182" cy="80" r="4" fill="currentColor" />  
<line x1="165" y1="38" x2="165" y2="120" stroke="currentColor" stroke-dasharray="5 4" />  
<circle cx="233" cy="50" r="4" fill="currentColor" />  
<circle cx="247" cy="50" r="4" fill="currentColor" />  
<circle cx="233" cy="110" r="4" fill="currentColor" />  
<circle cx="247" cy="110" r="4" fill="currentColor" />  
<circle cx="270" cy="73" r="4" fill="currentColor" />  
<circle cx="270" cy="87" r="4" fill="currentColor" />  
<text x="180" y="145" text-anchor="middle" font-size="12" fill="currentColor">Single-bonded O in Q keeps 6 lone + 1 from the bond = 7</text>  
<text x="180" y="165" text-anchor="middle" font-size="12" fill="currentColor">A free O atom has 6, so formal charge = 6 − 7 = −1</text>  
</svg>

**The invariant.** *Formal charge* (FC) is the charge an atom would have if all bonds were shared equally:

$$
\text{FC} = V - N_{\text{nb}} - B
$$

- $V$ = valence electrons of the free atom
- $N_{\text{nb}}$ = nonbonding electrons on the atom (count electrons, not pairs)
- $B$ = number of bonds (bond lines) to the atom; a double bond counts as 2

| Atom | $V - N_{\text{nb}} - B$ | FC |
| --- | --- | --- |
| P: each O | 6 − 4 − 2 | 0 |
| P: C | 4 − 0 − 4 | 0 |
| Q: triple-bonded O | 6 − 2 − 3 | +1 |
| Q: C | 4 − 0 − 4 | 0 |
| Q: single-bonded O | 6 − 6 − 1 | −1 |

**Check every time:** the formal charges must add up to the overall charge, because each electron has been given to exactly one atom. P gives 0, and Q gives (+1) + 0 + (−1) = 0.

#### 2. Choosing the best candidate

| Guideline, in usual order | Physical reason |
| --- | --- |
| C, N, O, F never exceed 8 electrons | Their outer shell (n = 2) has one s and three p orbitals: 4 orbitals × 2 electrons = 8 |
| Prefer octets | A filled s and p set is usually a low-energy arrangement |
| Prefer the smallest formal charges | Separating + from − costs energy (Coulomb attraction) |
| Put negative FC on the more electronegative atom | That atom pulls harder on electrons, because of a higher $Z_{\text{eff}}/r^2$ |

For CO₂, **P wins**: all its formal charges are zero. Q puts +1 on oxygen, a strongly electron-attracting atom.

> [!question] Quick check  
> In the ammonium ion, NH₄⁺, nitrogen has four single bonds and no lone pairs. Find the FC on N and on each H, then verify the total.

> [!check]- Answer & Why  
> N: 5 − 0 − 4 = **+1**. Each H: 1 − 0 − 1 = **0**. The total is +1, matching the ion. Nitrogen brought 5 electrons, but equal sharing gives it only 4.

#### 3. Resonance: one structure, several drawings

**Concrete case.** Ozone has 18 valence electrons. There are two equally good ways to draw it.

```text
      ..     ..     ..                  ..     ..     ..
      O  =   O  -   O :               : O  -   O  =   O
      ··            ··                  ··            ··
              I                                 II
```

In I, the formal charges from left to right are 0, +1, −1. In II they are −1, +1, 0. Neither predicts two equal bonds.

The real molecule is a **resonance hybrid**: a single structure with features of both drawings. Each drawing is called a **contributor**. We write I ↔ II. The double-headed arrow means "these drawings together describe one thing." It is not a reaction arrow.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 150" role="img" style="max-width:420px;width:100%">  
<title>Ozone resonance hybrid (svg_diagram)</title>  
<text x="180" y="18" text-anchor="middle" font-size="12" fill="currentColor">The one real hybrid (svg_diagram)</text>  
<circle cx="60" cy="80" r="20" fill="none" stroke="currentColor" />  
<circle cx="180" cy="80" r="20" fill="none" stroke="currentColor" />  
<circle cx="300" cy="80" r="20" fill="none" stroke="currentColor" />  
<text x="60" y="85" text-anchor="middle" font-size="16" fill="currentColor">O</text>  
<text x="180" y="85" text-anchor="middle" font-size="16" fill="currentColor">O</text>  
<text x="300" y="85" text-anchor="middle" font-size="16" fill="currentColor">O</text>  
<line x1="81" y1="75" x2="159" y2="75" stroke="currentColor" stroke-width="2" />  
<line x1="81" y1="85" x2="159" y2="85" stroke="currentColor" stroke-width="2" stroke-dasharray="6 5" />  
<line x1="201" y1="75" x2="279" y2="75" stroke="currentColor" stroke-width="2" />  
<line x1="201" y1="85" x2="279" y2="85" stroke="currentColor" stroke-width="2" stroke-dasharray="6 5" />  
<text x="120" y="55" text-anchor="middle" font-size="12" fill="currentColor">order 1.5</text>  
<text x="240" y="55" text-anchor="middle" font-size="12" fill="currentColor">order 1.5</text>  
<text x="60" y="125" text-anchor="middle" font-size="12" fill="currentColor">FC −½</text>  
<text x="180" y="125" text-anchor="middle" font-size="12" fill="currentColor">FC +1</text>  
<text x="300" y="125" text-anchor="middle" font-size="12" fill="currentColor">FC −½</text>  
<text x="180" y="145" text-anchor="middle" font-size="11" fill="currentColor">Lone pairs omitted. Lines show connections, not 3D shape.</text>  
</svg>

The shared pair that moves between drawings is **delocalized**, meaning it is spread over more than two atoms.

**Why this lowers energy.** A longer guitar string can sound a lower note. In a similar way (this is an analogy), an electron wave with more room can settle into a lower-energy state. Spreading electrons out also reduces how strongly they crowd and repel each other.

**Invariant for equivalent contributors:**

$$
\text{bond order} = \frac{\text{total bonds across the equivalent links}}{\text{number of equivalent links}}
$$

For ozone this is $3/2 = 1.5$, which fits a length between single and double.

**Rules for legal contributors:** the atoms stay in the same places and the total electron count stays the same. Only lone pairs and the extra pairs in multiple bonds are reassigned.

#### 4. Octet exceptions

| Type | Example | Electrons around the central atom | FC on central atom | Cause |
| --- | --- | --- | --- | --- |
| **Incomplete** | BF₃ (24 valence e⁻) | B has 6 | 3 − 0 − 3 = 0 | B brings only 3 electrons |
| **Expanded** | SF₆ (48 valence e⁻) | S has 12 | 6 − 0 − 6 = 0 | S is in period 3, large enough for six neighbours |
| **Odd-electron** | NO (11 valence e⁻) | N has 7 | 5 − 3 − 2 = 0 | An odd total cannot all be paired |

```text
        ..                                  ..
      : F :                           .     ..
|                              N  =  O
  ..    |    ..                       ··     ··
: F  -  B  -  F :
  ··         ··                     NO: one unpaired electron on N
```

**BF₃: why not make a double bond?** A B=F bond would give boron an octet, but FC would become −1 on B and **+1 on F**, the most electronegative element. The usual choice is therefore six electrons on B. Its shortage explains why BF₃ readily accepts a lone pair: BF₃ + NH₃ → F₃B–NH₃.

**SF₆: why can sulfur do this when oxygen cannot?** Sulfur's outer electrons are in a larger shell, so more atoms fit around it. Older explanations rely heavily on sulfur's 3d orbitals, but calculations indicate that they contribute little. Simple Lewis drawings do not fully explain this bonding.

**NO: the leftover electron.** A species with an unpaired electron is called a **radical**, and many radicals are very reactive.

**Worked mass calculation.** What mass of SF₆ can form from 8.00 g of sulfur with excess fluorine?

1. Balance: S(s) + 3 F₂(g) → SF₆(g). There is 1 S and 6 F on each side.
2. Find moles of S: $8.00\ \text{g} \times \dfrac{1\ \text{mol}}{32.06\ \text{g}} = 0.2495\ \text{mol S}$
3. Use the mole ratio (1 SF₆ : 1 S), then the molar mass:

$$
0.2495\ \text{mol SF}_6 \times \frac{146.06\ \text{g}}{1\ \text{mol}} = 36.4\ \text{g SF}_6
$$

4. Check conservation: the F₂ used is $3 \times 0.2495 \times 38.00 = 28.45$ g, and 8.00 + 28.45 = 36.45 g, which agrees.

> [!question] Quick check  
> Classify CH₃, NH₃, and SF₄ as octet-obeying, incomplete, expanded, or odd-electron. Show the count around the central atom.

> [!check]- Answer & Why
>
> - **CH₃:** 7 valence electrons in total; C has 3 bonds and 1 unpaired electron, so 7 around it. **Odd-electron.**
> - **NH₃:** 3 bonds and 1 lone pair give 8. **Obeys the octet.**
> - **SF₄:** 34 valence electrons; S has 4 bonds and 1 lone pair, so 10 around it. **Expanded**, possible because S is in period 3.
>
> Counting the total first matters: after placing the F lone pairs in SF₄, two electrons remain, and they belong on S.

---

### Worked → Faded Practice + Misconception Repair

```mermaid
graph TD
    A["Draw a structure with the correct electron total"] --> B["Calculate FC on every atom"]
    B --> C{"Does the FC sum equal the overall charge?"}
    C -- "No" --> A
    C -- "Yes" --> D["Compare candidates: octets, small FC, negative FC on the more electronegative atom"]
    D --> E{"Are there several equivalent best structures?"}
    E -- "Yes" --> F["One hybrid: average bond order and FC"]
    E -- "No" --> G["Favor the best one; unequal contributors need unequal weight"]
```

#### Worked example: nitrate, NO₃⁻

| Step | Action | Why |
| --- | --- | --- |
| 1 | Count 5 + 3(6) + 1 = **24** electrons | The −1 charge means one extra electron |
| 2 | Put N in the center with three N–O bonds (6 used) | Atoms must be connected |
| 3 | Give each O three lone pairs (18 used) | All 24 are now placed |
| 4 | N has only 6, so convert one O lone pair into an N=O bond | N reaches 8 without new electrons |
| 5 | N: 5 − 0 − 4 = **+1** | Four bond lines |
| 6 | Double-bonded O: 6 − 4 − 2 = **0**; each single-bonded O: 6 − 6 − 1 = **−1** | Equal-sharing count |
| 7 | Sum: +1 + 0 − 1 − 1 = **−1** | Matches the ion |
| 8 | Draw three contributors, one with the double bond to each O | The three O atoms are equivalent |
| 9 | Bond order = 4/3 ≈ **1.33**; average FC on each O = −2/3 | Four bonds and −2 of charge are spread over three O atoms |

Could a second N=O bond remove the +1 on N? No. Nitrogen would need 10 electrons, but its n = 2 shell has room for only 8. All three measured N–O bonds are equal, about 124 pm.

#### Faded example: carbonate, CO₃²⁻

The setup is done for you: 4 + 18 + 2 = **24** electrons, C in the center, one C=O bond and two C–O bonds, with all octets complete.

> [!question] Finish it
>
> 1. Find the FC on C and on both kinds of O. Check the sum.
> 2. State the number of contributors, the C–O bond order, and the average FC on each O.
> 3. Heating calcium carbonate gives CaCO₃(s) → CaO(s) + CO₂(g). By hand, find the mass of CO₂ from 25.0 g CaCO₃. Molar masses in g/mol: CaCO₃ 100.09, CO₂ 44.01, CaO 56.08. Check mass conservation.

> [!check]- Answer & Why
>
> 1. C: 4 − 0 − 4 = **0**. Double-bonded O: **0**. Each single-bonded O: **−1**. The sum is −2, matching the ion.
> 2. **Three** contributors, because any of the three equivalent O atoms can hold the double bond. Bond order is **4/3**, and each O averages **−2/3**.
> 3. The equation is already balanced (1 Ca, 1 C, 3 O on each side).
>
>    $$
>    25.0\ \text{g} \times \frac{1\ \text{mol CaCO}_3}{100.09\ \text{g}} \times \frac{1\ \text{mol CO}_2}{1\ \text{mol CaCO}_3} \times \frac{44.01\ \text{g}}{1\ \text{mol CO}_2} = 11.0\ \text{g CO}_2
>    $$
>
>    The CaO formed is 0.2498 mol × 56.08 g/mol = 14.0 g, and 11.0 + 14.0 = 25.0 g.

#### Misconception repair

**Misconception 1: "Ozone flips back and forth between I and II."**

It does not. I and II are not molecules that exist, even briefly. A molecule that only switched between them would have, at each instant, one long bond and one short bond, with the energy of a single contributor. The real molecule has two equal bonds and lower energy than either drawing represents. A mule is a comparison: it has horse and donkey ancestry, but it does not alternate between being a horse and a donkey.

**Misconception 2: "Formal charge is the real charge on the atom."**

Formal charge assumes equal sharing. Real atoms with different electronegativities share unequally. In NH₄⁺, N has FC = +1, but N pulls the shared electrons toward itself more strongly than H does. The real positive charge is therefore not sitting entirely on N; much of it is on the H atoms. Use FC to **compare drawings**, not to report measured charge.

---

### Exit Check (Production & Transfer)

Work on paper with notes closed. Write your full answer before opening each key.

> [!question] 1. Explain the cause  
> A classmate says, "The two ozone bonds only look equal because the molecule switches too fast to catch." Correct this, and explain why the hybrid is favored in energy.

> [!check]- Answer & Why  
> Ozone is one unchanging hybrid, not two alternating molecules. The second bonding pair is delocalized over both O–O links, so each has order 1.5. Spreading those electrons over a larger region lowers their energy and reduces crowding. Speed of measurement is not the issue, because there is no switching to catch.

> [!question] 2. New species: formate, HCO₂⁻  
> C is central and bonded to H and both O atoms. Draw the best structures, give all formal charges, and find the C–O and C–H bond orders.

> [!check]- Answer & Why  
> There are 1 + 4 + 12 + 1 = **18** electrons. There are two contributors: C=O to one oxygen and C–O to the other, then swapped. The double-bonded O has two lone pairs (FC 0), the single-bonded O has three (FC −1), and C and H are 0.
>
> The **C–O order is 3/2 = 1.5**, with an average FC of −½ on each O. The **C–H order stays 1**. H can hold only two electrons, so it cannot take part in a double bond.

> [!question] 3. Unequal candidates: N₂O (connected N–N–O)  
> Rank these, using formal charges. All lone pairs are implied by octets.
>
> - **A:** N≡N–O
> - **B:** N=N=O
> - **C:** N–N≡O
>
> Can you find the N–N bond order by taking a simple average?

> [!check]- Answer & Why
>
| Structure | FC (end N, middle N, O) |
| --- | --- |
| A | 0, +1, −1 |
| B | −1, +1, 0 |
| C | −2, +1, +1 |
>
> The ranking is **A > B ≫ C**. A and B have equally small charges, but A puts the negative charge on O, the more electronegative atom. C has large charges and positive charge on O.
>
> **No simple average:** A and B are not equivalent, so they need not contribute equally. You can say that the N–N order lies between 2 and 3. The measured length, about 113 pm, fits between typical triple (about 110 pm) and double (about 125 pm) bonds.

> [!question] 4. Exception plus stoichiometry  
> Phosphorus reacts as P₄(s) + Cl₂(g) → PCl₅(s).
>
> 1. Balance the equation.
> 2. Draw PCl₅ with five P–Cl bonds. Classify the octet behavior and find the FC on P.
> 3. Starting with 12.4 g P₄ and 60.0 g Cl₂, find the limiting reagent, theoretical yield, and mass of excess left.
>
> Molar masses in g/mol: P₄ 123.88, Cl₂ 70.90, PCl₅ 208.22.

> [!check]- Answer & Why
>
> 1. **P₄ + 10 Cl₂ → 4 PCl₅** (4 P and 20 Cl on each side).
> 2. There are 40 valence electrons: 10 in bonds and 30 as lone pairs on Cl. P has 10 around it, an **expanded octet** allowed for this period-3 atom. FC on P = 5 − 0 − 5 = **0**.
> 3. Moles: P₄ = 12.4 / 123.88 = 0.1001 mol; Cl₂ = 60.0 / 70.90 = 0.8463 mol.
>    - Divide by coefficients: P₄ gives 0.1001 and Cl₂ gives 0.0846, so **Cl₂ is limiting**.
>    - Yield: 0.8463 mol Cl₂ × (4/10) × 208.22 g/mol = **70.5 g PCl₅**.
>    - P₄ used: 0.08463 mol × 123.88 g/mol = 10.48 g, so **1.9 g P₄ remains**.
>    - Conservation: 70.48 + 1.92 = 72.40 g = 12.4 + 60.0 g.
>
> Dividing by coefficients matters because one P₄ needs ten Cl₂; having more moles of Cl₂ than P₄ does not make it sufficient.

---

### Retention Anchors

**Core primitives**

- $\text{FC} = V - N_{\text{nb}} - B$, and the sum of FCs equals the overall charge.
- A resonance hybrid is **one** species drawn as several contributors.
- The octet exceptions are incomplete, expanded, and odd-electron.

**Causal chains**

- Less charge separation → usually lower energy → a better contributor.
- Higher electronegativity → stronger pull on electrons → a better home for negative FC.
- Delocalization → lower energy and intermediate bond lengths.
- Four orbitals in the n = 2 shell → a maximum of 8 electrons for C, N, O, and F.

**Boundary conditions**

- FC is equal-sharing accounting, not measured atomic charge.
- Simple bond-order averaging works only for **equivalent** contributors.
- The selection guidelines can conflict. CO is drawn C≡O, keeping both octets despite FC −1 on C and +1 on O, while BF₃ is usually drawn with an incomplete octet.
- For period-3 cases such as SO₄²⁻, textbooks differ on whether to expand the octet to reduce formal charges.
- Lewis structures can miss measured behavior. NO's bond length suggests an order above the 2 in its drawing.
- A Lewis structure shows connections and electron bookkeeping, not 3D shape.

## Chapter 6 Synthesis: Chemical Bonding as Energy Minimization: Ionic, Covalent, and Lewis Structures

**[Unverified] This label covers the entire response.** I built it from your unit anchors and my background chemistry knowledge, without checking it against an external source. The practice scenarios are newly written.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Charges: unlike attract, like repel"] --> B["Net energy curve between atoms or ions"]
    B --> C["Minimum: position = bond length, depth = bond energy"]
    V["Valence electrons (Lewis dots)"] --> D{"Which arrangement lowers energy?"}
    C --> D
    D -->|"Typical metal + nonmetal"| E["Electron transfer makes ions"]
    D -->|"Typical nonmetal + nonmetal"| F["Electron sharing makes covalent bonds"]
    E --> G["Extended lattice pays back the cost of making ions"]
    G --> H["Charge neutrality gives the formula ratio"]
    G --> I["Lattice strength scales with q1 q2 / r"]
    F --> J["Count V, build skeleton, fill octets"]
    J --> K["Bond order affects length and strength"]
    J --> L["Formal charge ranks candidate structures"]
    L --> M["Equivalent candidates: resonance hybrid"]
    J --> N["Octet exceptions"]
    H --> S["Subscripts and coefficients give mole ratios"]
    F --> S
    S --> T["grams to moles to grams or kJ"]
```

**How to read it:** energy explains *why* a bond forms. Lewis structures and formulas are the *bookkeeping* for what forms. Moles connect that bookkeeping to amounts you can weigh.

### Side-by-Side Discrimination Table

| Confusable pair | Use A when... | Use B when... | Failure mode |
| --- | --- | --- | --- |
| **A:** Ionic lattice **B:** Covalent molecule | Ions are held in an extended alternating array (NaCl) | Atoms share pairs within a distinct unit (H₂O) | Calling NaCl a molecule |
| **A:** Bond energy **B:** Lattice energy | You are separating two covalently bonded atoms | You are dealing with a whole ionic solid and its separated gaseous ions | Treating one Na–Cl "bond" as the whole story |
| **A:** Ionic charge **B:** Formal charge | You are describing an ion (Mg²⁺) | You are comparing Lewis drawings (N in NO₃⁻) | Reading formal charge as measured charge |
| **A:** q₁q₂/r comparison **B:** Bond-order comparison | Ionic solids have the same ion ratio and structure | You compare bonds between the same two elements (C–C, C=C, C≡C) | Using either rule outside its limits |
| **A:** Resonance **B:** Different compounds | Only electron positions differ between drawings | Atoms are connected differently | Picturing the molecule flipping between drawings |
| **A:** Nitride, N³⁻ **B:** Azide, N₃⁻ | One N atom has gained three electrons | Three bonded N atoms share an overall 1− charge | Confusing a charge with a subscript |
| **A:** Breaking a bond **B:** Forming a bond | Energy goes in | Energy comes out | Saying that breaking releases energy |

### Interleaved Practice Set

Try each one before opening the answer. After answering, say *why* in your own words. If you can't, use the "Stuck?" pointer to go back one step.

> [!question] Problem 1: Two claims in a lab notebook  
> A student writes: (i) "Breaking the bonds in 1.00 g of H₂ releases energy." (ii) "Pushing two H atoms closer than 74 pm keeps lowering the energy."  
> Correct both claims. Then calculate the energy involved in (i), and the energy per single H–H bond. Use H–H = 436 kJ/mol and H₂ = 2.016 g/mol.

> [!check]- Answer & Why  
> **(i)** Breaking bonds *absorbs* energy.
>
> - Moles of H₂: 1.00 g ÷ 2.016 g/mol = 0.496 mol
> - Energy absorbed: 0.496 mol × 436 kJ/mol = **216 kJ**
> - Per bond: 436,000 J/mol ÷ 6.022 × 10²³ /mol = **7.24 × 10⁻¹⁹ J**
>
> **(ii)** 74 pm is the energy minimum. Closer than that, repulsion grows faster than attraction, so the energy *rises*.
>
> **Stuck?** Sketch the energy curve first and mark the minimum.

> [!question] Problem 2: A fertilizer ingredient  
> Calcium nitrate contains Ca²⁺ and NO₃⁻ ions.  
> (a) Write its formula.  
> (b) Draw NO₃⁻ and assign formal charges.  
> (c) Are the three N–O bonds different lengths?  
> (d) How many moles of oxygen atoms are in 0.50 mol of calcium nitrate?

> [!check]- Answer & Why  
> **(a)** Ca(NO₃)₂. One 2+ ion balances two 1− ions.
>
> **(b)** V = 5 + 3(6) + 1 = **24 electrons**. N is central, with one N=O and two N–O bonds. Complete every octet.
>
> - N: 5 − 0 − 4 = **+1**
> - Double-bonded O: 6 − 4 − 2 = **0**
> - Each single-bonded O: 6 − 6 − 1 = **−1**
> - Sum: +1 + 0 − 1 − 1 = −1, which matches the ion.
>
> **(c)** No. The double bond can be placed on any of the three O atoms. The real ion is one hybrid with three equal bonds, each of average order 4/3.
>
> **(d)** Each formula unit has 2 × 3 = 6 O atoms, so 0.50 × 6 = **3.0 mol O atoms**.
>
> **Note:** this one compound has covalent bonds *inside* nitrate and ionic attraction *between* nitrate and calcium.
>
> **Stuck?** For (a), balance charges. For (b), count V before drawing anything.

> [!question] Problem 3: Burning magnesium in nitrogen  
> Magnesium reacts with N₂ to form an ionic solid.  
> (a) Predict the formula.  
> (b) Draw N₂ and explain why its bond is hard to break.  
> (c) What mass of Mg reacts with 14.0 g of N₂, and what mass of product forms? Use Mg = 24.31 g/mol and N = 14.01 g/mol.

> [!check]- Answer & Why  
> **(a)** Mg²⁺ and N³⁻ give **Mg₃N₂** (+6 and −6).
>
> **(b)** V = 10, giving :N≡N:. Three shared pairs make a short, strong bond.
>
> **(c)** The balanced equation is 3 Mg + N₂ → Mg₃N₂.
>
> - N₂: 14.0 ÷ 28.02 = 0.500 mol
> - Mg: 3 × 0.500 = 1.50 mol, and 1.50 × 24.31 = **36.4 g**
> - Product: 0.500 mol × 100.95 g/mol = **50.4 g**
> - Check: 14.0 g + 36.4 g = 50.4 g, so mass is conserved.
>
> **Stuck?** Get the formula right, then balance the equation, then convert to moles.

> [!question] Problem 4: Same partner, different behavior  
> (a) Rank NaF, MgO, and KBr by lattice strength. All three have the same 1:1 structure type. Approximate values of r₊ + r₋ are: NaF 235 pm, MgO 212 pm, KBr 334 pm.  
> (b) CO also has a 1:1 formula. Why doesn't it belong in this ranking? Draw it and assign formal charges.

> [!check]- Answer & Why  
> **(a)** **MgO > NaF > KBr**
>
> - MgO: (2 × 2)/212 = 0.0189
> - NaF: (1 × 1)/235 = 0.0043
> - KBr: (1 × 1)/334 = 0.0030
>
> These numbers are for comparison only. They are not energies in kJ/mol.
>
> **(b)** CO is a covalent molecule, not an ionic lattice. V = 10, giving :C≡O:.
>
> - C: 4 − 2 − 3 = **−1**
> - O: 6 − 2 − 3 = **+1**
>
> This drawing keeps both octets even though the formal charges look unfavorable. It does not mean that O carries a measured +1 charge.
>
> **Stuck?** First ask whether you have ions in a lattice or atoms sharing electrons.

### Novel Transfer Challenge

> [!question] Inside an airbag  
> Some airbag designs have used sodium azide, NaN₃, which rapidly decomposes:
>
> 2 NaN₃(s) → 2 Na(s) + 3 N₂(g)
>
> The azide ion, N₃⁻, has its three N atoms in a row.  
> (a) What kinds of bonding or attraction are present in solid NaN₃?  
> (b) Compare the drawings [N=N=N]⁻ and [N≡N−N]⁻, with lone pairs added to complete the octets. Which contributes more?  
> (c) What mass of N₂ forms from 65.0 g of NaN₃ (65.02 g/mol)?  
> (d) The reaction releases energy. What does that tell you about the energy spent compared with the energy recovered?

> [!check]- Answer & Why  
> **(a)** There is ionic attraction between Na⁺ and N₃⁻, and covalent bonding within N₃⁻.
>
> **(b)** V = 3(5) + 1 = **16 electrons**.
>
| Drawing | Formal charges, left to right | Assessment |
| --- | --- | --- |
| [N=N=N]⁻ | −1, +1, −1 | Less charge separation, so it contributes more |
| [N≡N−N]⁻ | 0, +1, −2 | Contributes less |
>
> The mirror image, [N−N≡N]⁻, is also a contributor. The ion is a single hybrid of these drawings.
>
> **(c)**
>
> - NaN₃: 65.0 ÷ 65.02 = 1.00 mol
> - N₂: 1.00 × 3/2 = 1.50 mol
> - Mass: 1.50 × 28.02 = **42.0 g of N₂**
>
> **(d)** More energy is released in forming the products than is spent pulling the reactant apart. Breaking still costs energy.
>
> **Boundary:** this chapter's tools don't tell you *how much* energy is released or *how fast* the reaction goes. Those need more data and later ideas.
>
> **Stuck?** Work in this order: identify the ions, count electrons, compare formal charges, then use mole ratios.

**Ready to move on?** You should be able to explain, without notes, why NaCl, H₂, and NO₃⁻ each need a somewhat different description even though energy lowering underlies all three.


# Molecular Geometry and Polarity

## Bond Polarity and the Ionic–Covalent–Metallic Spectrum

## Bond Polarity and the Ionic–Covalent–Metallic Spectrum

### Advance Organizer

**Where this fits.** Chapter 7 is about predicting the shape of whole molecules and, later, the forces between them. A molecule's behavior is built from its individual bonds, so before anything else you need a verdict on each bond. Given any two atoms, you should be able to say what kind of bond they form, which end is slightly negative, and how that bond ranks against others.

**Quick refreshers (the three ideas this unit connects):**

- **Electronegativity (ch05.it05):** the relative pull an atom has on electrons it shares, highest toward the upper right of the table (fluorine) and lowest toward the lower left (cesium).
- **Ionic bonding (ch06.it02):** a metal's electrons end up on a nonmetal, and the resulting ions are held in an alternating lattice by Coulomb attraction.
- **Covalent bonding (ch06.it04):** two nuclei both attract a shared electron pair, and that sharing lowers the energy of the system.

**The gap this unit closes.** "Ionic" says electrons are transferred and "covalent" says they are shared, but real bonds do not always fit one box. Metals such as sodium fit neither box.

**New ideas (three):**

1. **Bond dipole:** a bond whose shared pair sits off-center, marked with δ⁺/δ⁻ and an arrow.
2. **The continuum:** nonpolar covalent → polar covalent → ionic is one dial, not three separate bond types.
3. **Metallic bonding:** valence electrons shared among many nuclei at once.

> [!question] Entry Prediction  
> In Cl₂ two identical atoms share a pair. In HCl a hydrogen atom and a chlorine atom share a pair, and chlorine is the more electronegative atom. Commit to answers before reading on:  
> (a) Is the shared pair centered between H and Cl?  
> (b) Does either atom end up with a slight charge? If so, which atom and what sign?  
> (c) Is HCl better called "covalent" or "ionic"?

> [!check]- Answer & Why  
> (a) No. Chlorine pulls harder, so the pair is shifted toward Cl. (b) Cl gets a slight negative charge and H a slight positive one, because the pair's negative charge sits mostly near Cl. (c) Neither label fits perfectly: HCl is *polar covalent*, a point between the extremes. The rest of the unit makes each of these answers precise.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a knot on a tug-of-war rope

Picture two people pulling on a rope with a knot in the middle. The knot stands for the shared electron pair.

- **Equal pullers:** the knot stays in the center. This is Cl–Cl.
- **One person stronger:** the knot slides toward the stronger puller but is still on the rope, so both people still hold it. This is H–Cl.
- **One person overwhelmingly stronger:** the knot ends up in that person's hands. This is Na–Cl.

Nothing switches from "sharing" to "transfer" at a particular strength. The knot just moves further as the mismatch grows.

#### Representational: the pair's position and a table of pulls

(svg_diagram) Position of the bonding pair as the electronegativity difference grows:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 200" role="img" aria-label="(svg_diagram) Shared-pair position in Cl–Cl, H–Cl and Na–Cl" width="100%">  
<title>(svg_diagram) Where the bonding pair sits as the electronegativity difference grows</title>  
<g font-family="sans-serif" font-size="13" fill="currentColor" stroke="currentColor" stroke-width="1.5">  
<circle cx="70" cy="70" r="36" fill="none" /><circle cx="150" cy="70" r="36" fill="none" />  
<ellipse cx="110" cy="70" rx="30" ry="14" fill="currentColor" fill-opacity="0.3" stroke="none" />  
<text x="70" y="75" text-anchor="middle" stroke="none">Cl</text><text x="150" y="75" text-anchor="middle" stroke="none">Cl</text>  
<text x="110" y="135" text-anchor="middle" stroke="none">Cl–Cl, ΔEN = 0</text>  
<text x="110" y="153" text-anchor="middle" stroke="none">pair centered</text>  
<circle cx="270" cy="70" r="22" fill="none" /><circle cx="350" cy="70" r="36" fill="none" />  
<ellipse cx="322" cy="70" rx="34" ry="14" fill="currentColor" fill-opacity="0.3" stroke="none" />  
<text x="270" y="75" text-anchor="middle" stroke="none">H</text><text x="350" y="75" text-anchor="middle" stroke="none">Cl</text>  
<text x="270" y="35" text-anchor="middle" stroke="none">δ⁺</text><text x="350" y="25" text-anchor="middle" stroke="none">δ⁻</text>  
<line x1="270" y1="112" x2="350" y2="112" marker-end="url(#ah)" />  
<text x="310" y="135" text-anchor="middle" stroke="none">H–Cl, ΔEN = 0.96</text>  
<text x="310" y="153" text-anchor="middle" stroke="none">pair shifted toward Cl</text>  
<circle cx="490" cy="70" r="16" fill="none" /><circle cx="575" cy="70" r="40" fill="none" />  
<ellipse cx="578" cy="70" rx="30" ry="26" fill="currentColor" fill-opacity="0.3" stroke="none" />  
<text x="490" y="75" text-anchor="middle" stroke="none">Na⁺</text><text x="575" y="75" text-anchor="middle" stroke="none">Cl⁻</text>  
<text x="532" y="135" text-anchor="middle" stroke="none">Na–Cl, ΔEN = 2.23</text>  
<text x="532" y="153" text-anchor="middle" stroke="none">pair almost entirely on Cl</text>  
</g>  
</svg>

**Reference values** (Pauling scale, a relative scale with no units; use this table for every problem in this unit):

| Atom | EN | Atom | EN | Atom | EN |
| --- | --- | --- | --- | --- | --- |
| Cs | 0.79 | Be | 1.57 | N | 3.04 |
| K | 0.82 | Al | 1.61 | Br | 2.96 |
| Na | 0.93 | Si | 1.90 | Cl | 3.16 |
| Li | 0.98 | P | 2.19 | O | 3.44 |
| Mg | 1.31 | H | 2.20 | F | 3.98 |
|  |  | C | 2.55 | S | 2.58 |

#### Abstract: the invariant rule

Define the **electronegativity difference** of a bond:

$$
\Delta\text{EN} = |\text{EN}_A - \text{EN}_B|
$$

Two new terms come with it:

- **Dipole:** "di" means two and "pole" means an end with a charge, so a dipole has two oppositely charged ends.
- **δ (lowercase delta):** "a small fraction of a full charge." δ⁻ is read "delta minus."

A **bond dipole** is drawn as an arrow with its tail (marked +) at the δ⁺ atom and its head at the δ⁻ atom, so the arrow points toward the atom the pair is pulled to. Each arrow belongs to one bond.

```mermaid
flowchart TD
  A["Two bonded atoms"] --> B{"Both metals?"}
  B -- yes --> M["Metallic: valence electrons delocalized over many nuclei"]
  B -- no --> C{"One metal, one nonmetal?"}
  C -- yes --> D{"ΔEN above about 1.7?"}
  D -- yes --> I["Ionic: nearly full transfer, lattice"]
  D -- no --> E["Polar covalent despite the metal: AlCl3, BeCl2"]
  C -- no --> F{"ΔEN below about 0.4?"}
  F -- yes --> G["Nonpolar covalent"]
  F -- no --> H["Polar covalent: mark δ+ and δ-, arrow toward δ-"]
```

*Stated default:* textbooks vary, and this unit uses 0.4 and 1.7 as the rule-of-thumb cut-offs. They are fuzzy guides to where a dial reads, not walls between kinds of bond.

#### Worked Example: classify C–O, then rank four bonds

**Task:** Classify the C–O bond, mark its δ labels, then rank C–H, C–O, O–H and Na–Cl from least to most polar.

1. **Look up EN.** C = 2.55 and O = 3.44. We need the numbers because the shift of the pair depends on how unequal the two pulls are.
2. **Subtract.** ΔEN = 3.44 − 2.55 = 0.89.
3. **Classify.** Carbon and oxygen are both nonmetals, so the pair is shared, not handed over. Since 0.89 is between 0.4 and 1.7, the bond is polar covalent.
4. **Find the direction.** Oxygen has the larger EN, so the pair's density is lopsided toward O. That puts extra negative charge near O (δ⁻) and leaves C with less (δ⁺).
5. **Draw it.** C +→ O, with the arrowhead at the δ⁻ end.

**Ranking.** Repeat steps 1–2 for the other bonds:

| Bond | Calculation | ΔEN | Verdict |
| --- | --- | --- | --- |
| C–H | 2.55 − 2.20 | 0.35 | nonpolar (borderline, just under 0.4) |
| C–O | 3.44 − 2.55 | 0.89 | polar covalent |
| O–H | 3.44 − 2.20 | 1.24 | polar covalent |
| Na–Cl | 3.16 − 0.93 | 2.23 | ionic (metal + nonmetal, above 1.7) |

**Result:** C–H < C–O < O–H < Na–Cl. Larger ΔEN means a larger shift of the pair, so the ranking is the ΔEN ranking.

#### Faded Example 1 (you finish the steps)

Steps 1–2 are done. For H–Br: H = 2.20, Br = 2.96, so ΔEN = 0.76.

> [!question] Faded Example 1  
> Complete steps 3–5: (3) classify the bond, (4) say which atom is δ⁻, (5) say where the arrow's tail and head go.

> [!check]- Answer & Why  
> (3) Both atoms are nonmetals and 0.76 lies between 0.4 and 1.7, so the bond is polar covalent. (4) Br has the larger EN, so the pair shifts toward Br and Br is δ⁻, leaving H as δ⁺. (5) The tail (+) is on H and the head is on Br, which gives H +→ Br. The head always marks the δ⁻ end, because that is where the pair's density has moved.

#### Faded Example 2 (you do more)

> [!question] Faded Example 2  
> Rank from least to most polar: Cl–Cl, C–H, N–H, F–H. Show each ΔEN, and say whether F–H counts as ionic.

> [!check]- Answer & Why  
> Cl–Cl: 3.16 − 3.16 = 0. C–H: 0.35. N–H: 3.04 − 2.20 = 0.84. F–H: 3.98 − 2.20 = 1.78. The order is Cl–Cl < C–H < N–H < F–H. F–H exceeds 1.7, but both atoms are nonmetals, so the pair is still shared and F–H is polar covalent. HF boils at about 20 °C because it forms separate molecules, not a lattice. The 1.7 cut-off only decides ionic versus covalent for metal–nonmetal pairs.

### First-Principles Mechanism & Misconceptions

#### Why does the pair shift?

A shared pair feels two attractions, one from each nucleus. By Coulomb's law (force ∝ q₁q₂ / r²), the stronger net attraction wins. Electronegativity packages that idea. From ch05.it05, the pull on an outer electron scales as Zeff / r², so it rises with effective nuclear charge and falls with distance. That is why fluorine (large Zeff, small atom) sits at the top of the scale and cesium near the bottom.

Because systems drift toward lower potential energy, the pair's density settles closer to the nucleus that attracts it more. An atom's net charge is its core charge minus the share of electrons near it, so the atom where the density piles up becomes δ⁻.

**Why it is a continuum.** The shift grows smoothly with ΔEN, and there is no threshold where sharing flips to transfer. For HCl, experiments put the shift at roughly one-fifth of a full electron charge (an approximate value). Even gas-phase Na–Cl, the textbook ionic pair, shows about 80% of a full transfer, not 100% [approximate]. "Ionic" is the name we give the far end of the dial, where the ions' mutual attraction dominates and the lattice from ch06.it02 forms.

#### Metallic bonding: where ΔEN stops being the right tool

Consider two sodium atoms. Their ΔEN is 0, but they do not form a "nonpolar covalent pair" like Cl₂, for two reasons:

- Sodium's EN is low, so each atom holds its single valence electron loosely.
- In a solid, each Na atom has many nearest neighbors, and the electron lowers its energy by being attracted to several nuclei at once.

The valence electrons therefore **delocalize**, meaning they spread over many nuclei instead of staying between one pair. The result is a lattice of positive cores sharing a common electron cloud. This is **metallic bonding**.

Coulomb's law explains two familiar metal properties:

- **Conduction:** the electrons are not tied to any one atom, so they can move.
- **Bending without shattering:** the electron "glue" has no fixed direction, so layers of cores can slide and the attraction persists. In an ionic crystal, a one-ion slip lines up like charges, which repel and crack the crystal.

*Model limit:* the "shared cloud" picture is a simplification, and it only describes the trends here.

#### Misconception 1: "A bond is either ionic or covalent"

> [!question] Predict  
> Is the bond in HCl (ΔEN = 0.96) ionic or covalent? And does Na–Cl, at 2.23, involve a *complete* transfer?

> [!check]- Refute  
> Neither question has a clean either/or answer. HCl has a measurable shift of about a fifth of an electron, so it is neither a perfectly even share nor a full transfer. NaCl, the model ionic bond, still shows roughly 80% transfer, not 100%. If bonds really came in two pure types, no intermediate cases like HCl and AlCl₃ could exist.

**Repair:** treat the bond type as a reading on a dial. ΔEN is the dial, and the labels "nonpolar covalent," "polar covalent" and "ionic" mark regions along it.

#### Misconception 2: "The more electronegative atom becomes partially positive"

> [!question] Predict  
> In H–F, fluorine has the larger EN. Which atom is δ⁺: the one that "wins" the pair, or the one that loses it?

> [!check]- Refute  
> Fluorine is δ⁻. Winning the pair means the pair's negative charge sits near F. Since F's nucleus has not changed, the extra electron density makes F's net charge more negative. The mistake comes from reading "pulling" as "giving away." Pulling on the pair increases the electrons near that atom.

**Repair:** the arrowhead and the δ⁻ always sit on the same atom, the one with the larger EN.

#### Boundary conditions (where the model bends)

- **The cut-offs are rules of thumb.** Metal–nonmetal pairs with modest ΔEN are strongly covalent. AlCl₃ has ΔEN = 3.16 − 1.61 = 1.55 and sublimes near 180 °C, while NaCl melts at 801 °C. BeCl₂ (ΔEN = 1.59) behaves similarly.
- **Nonmetal–nonmetal pairs above 1.7 are still covalent,** as in HF.
- **Noble gases are excluded,** because EN is not assigned to atoms that do not bond in these ways.
- **ΔEN describes one bond at a time.** What a whole molecule's polarity is, given all its bonds, is a separate question for later in the chapter.

### Contrasting Cases

| Case | ΔEN | Where the pair/electrons are | Verdict | Bulk signature |
| --- | --- | --- | --- | --- |
| Cl–Cl | 0 | centered | nonpolar covalent, no δ, no arrow | separate molecules, gas |
| H–Cl | 0.96 | shifted toward Cl | polar covalent, H δ⁺ → Cl δ⁻ | separate molecules, gas |
| Na–Cl | 2.23 | almost entirely on Cl | ionic | alternating lattice, melts at 801 °C |
| Al–Cl (in AlCl₃) | 1.55 | substantially shared | polar covalent despite the metal | sublimes near 180 °C |
| Na–Na (solid Na) | not the right tool | delocalized over many nuclei | metallic | conducts as a solid, soft, bends |
| Ne···Ne (**non-example**) | no EN assigned | not bonded | none | monatomic gas |

**What to notice.** Reading left to right across the first three rows, the pair slides from centered to nearly gone. Row 4 shows that "contains a metal" does not guarantee "ionic." Row 5 shows that "ΔEN = 0" does not guarantee "covalent," since metals are a separate category. The non-example shows what the ΔEN dial cannot describe: atoms that form no bond.

### Exit Check (Unassisted Production)

> [!question] Q1. Mechanism recall  
> In H–F, explain from nuclear charge and distance why the pair shifts toward F. Say which atom is δ⁻ and where the arrowhead goes.

> [!check]- Answer & Why  
> F's outer electrons feel a much larger effective nuclear charge than hydrogen's single electron does, at a similarly small bonding distance, because F has 9 protons and only 2 inner-core electrons plus weak same-shell shielding. The pair is therefore pulled harder toward F, so its density sits near F. F is δ⁻, H is δ⁺, and the arrowhead points at F. The shift comes from a stronger Zeff / r² pull, not from F "owning" the pair.

> [!question] Q2. Discrimination  
> Using the reference table, rank from least to most polar and classify each: Br–Br, C–F, H–F, K–Br.

> [!check]- Answer & Why  
> Br–Br: 0, nonpolar covalent. C–F: 3.98 − 2.55 = 1.43, polar covalent (C δ⁺, F δ⁻). H–F: 1.78, polar covalent because both atoms are nonmetals. K–Br: 2.96 − 0.82 = 2.14, ionic because it is a metal–nonmetal pair above 1.7. The order is Br–Br < C–F < H–F < K–Br.

> [!question] Q3. Boundary case  
> Compute ΔEN for Mg–Cl and Al–Cl. Classify each with the rule from this unit and say how confident you are in each verdict.

> [!check]- Answer & Why  
> Mg–Cl: 3.16 − 1.31 = 1.85, which is above 1.7 and metal–nonmetal, so ionic. Al–Cl: 3.16 − 1.61 = 1.55, below 1.7, so polar covalent. Both verdicts match real behavior (MgCl₂ is a lattice solid that melts near 714 °C; AlCl₃ sublimes near 180 °C). The two ΔEN values are only about 0.3 apart, so the sorting depends on the rule-of-thumb cut-off and neither verdict is certain from ΔEN alone.

> [!question] Q4. Novel transfer  
> An unknown solid is made of a single element, bends under a hammer without shattering, and conducts electricity as a solid. Name the bond type and explain every observation from the electrons' behavior. Why does ΔEN not help?

> [!check]- Answer & Why  
> It is metallic bonding. Delocalized valence electrons can move, which explains conduction. The electron "glue" is not directional, so layers of positive cores slide past each other without losing attraction, which explains bending. An ionic crystal would shatter, because a slip puts like charges next to each other and they repel. ΔEN = 0 for a single element, which would suggest "nonpolar covalent," but that scale describes sharing between a pair of atoms, not electrons spread over many nuclei.

> [!question] Q5. Spiral link (ch05.it05 and ch06.it02, with stoichiometry)  
> Sodium burns in chlorine: 2 Na + Cl₂ → 2 NaCl.  
> (a) Label the bonding in Na, Cl₂ and NaCl, and use ΔEN to say why chlorine takes sodium's electron.  
> (b) For 4.60 g of Na, derive by hand the mass of NaCl formed, then check conservation of mass. Use molar masses Na 22.99, Cl₂ 70.90, NaCl 58.44 g/mol.

> [!check]- Answer & Why  
> (a) Na is metallic. Cl₂ is nonpolar covalent (ΔEN = 0). NaCl is ionic, a lattice of Na⁺ and Cl⁻ with neutral formula unit NaCl. Chlorine takes the electron because ΔEN = 3.16 − 0.93 = 2.23 is large, so the pair ends up almost entirely on Cl, giving a Cl⁻ ion.  
> (b) 4.60 g Na × (1 mol / 22.99 g) = 0.2001 mol Na. By the coefficients (2 mol NaCl per 2 mol Na), that gives 0.2001 mol NaCl. Then 0.2001 mol × 58.44 g/mol = 11.69 g, so **11.7 g NaCl** to three significant figures (extra digits carried, rounded once). Check: Cl₂ used = 0.2001 mol Na × (1 mol Cl₂ / 2 mol Na) = 0.1000 mol × 70.90 g/mol = 7.09 g, and 4.60 g + 7.09 g = 11.69 g, which equals the product mass. The coefficients are mole ratios, which is why the mole bridge was needed.

### Retention Anchors

**Primitives**

- ΔEN = |EN_A − EN_B|, and a bigger ΔEN means a bigger shift of the shared pair.
- δ⁻ sits where the pair's density is, which is the more electronegative atom; the arrow tail (+) is on δ⁺ and the head is on δ⁻.
- Rule-of-thumb cut-offs: below 0.4 nonpolar, 0.4 to 1.7 polar covalent, above 1.7 ionic (metal–nonmetal only).
- Metallic bonding is valence electrons delocalized over many nuclei.

**Causal edges**

- Larger Zeff / r² at bonding distance → stronger pull on the pair → pair shifts → larger bond dipole.
- Very large shift → nearly separate ions → lattice attraction dominates → ionic.
- Delocalized electrons → mobile (conduct) and non-directional (layers slide, metals bend).

**Refuted misconceptions**

- "Bonds are either ionic or covalent": they lie on one continuum, and HCl and AlCl₃ are in between.
- "The more electronegative atom becomes δ⁺": it pulls the pair toward itself, so it becomes δ⁻.

**Next Steps**

- Next unit (ch07.it02, VSEPR Part 1: Electron-Domain Geometry) uses these bond verdicts as inputs while working out how atoms are arranged in space around a central atom.
- Before moving on, redo Faded Example 2 and Exit Check Q2 from a blank page, without the table's answers visible.

## VSEPR Part 1: Electron-Domain Geometry

## VSEPR Part 1: Electron-Domain Geometry

### Advance Organizer

**Where you are:** Chapter 7 of 9, unit 43 of 50. A Lewis structure tells you *which* atoms are bonded and where the lone pairs sit. It is flat bookkeeping and does not tell you the directions in 3D space.

**What you need (quick refreshers):**

- **Lewis structures:** count valence electrons (adjusted for charge), join the skeleton with single bonds, place lone pairs, then form multiple bonds if needed.
- **Arrows and angles:** an arrow has a length and a direction, and equal arrows arranged symmetrically can add to zero.

**The problem this unit solves:** given a Lewis structure, where do the electrons around one atom point, and what are the angles between them?

The model is called **VSEPR** (Valence-Shell Electron-Pair Repulsion). The *valence shell* is the atom's outer shell. A **geometry** is an arrangement in space.

> [!question] Entry Prediction  
> Methane, CH₄, is usually drawn on paper as a flat cross, with 90° between neighbouring C–H bonds. Is the real H–C–H angle smaller than 90°, equal to 90°, or larger? Write your choice and one reason before opening.

> [!check]- Answer & Why  
> **Larger: 109.5°.** The four bonding pairs repel one another and are not restricted to the flat page. Moving two of them above and below a plane lets all four get farther apart than a flat cross allows.

### Concrete-to-Abstract Model

#### Concrete: tied balloons

Picture identical long balloons tied together at their knots. Each one needs its own space, so they push one another apart:

| Balloons tied | How they settle |
| --- | --- |
| 2 | Point in opposite directions |
| 3 | A flat, three-way Y |
| 4 | Spread into 3D, not a flat cross |

The knot stands for the central atom's nucleus and inner electrons. Each balloon stands for a region of valence electrons.

The analogy has a limit: balloons push by touching. Electrons stay apart because like charges repel and because the **Pauli exclusion principle** restricts electrons of the same spin from crowding into the same region.

#### The new unit of counting: the electron domain

An **electron domain** is one region of valence electrons around a central atom. It is either:

- **one bonding region** to a neighbouring atom (single, double, *or* triple bond), or
- **one lone pair** on the central atom.

A double bond holds four electrons, but all of them are shared between the same two nuclei. They point the same way, so they form **one** domain.

#### Why maximum separation: an energy check by hand

The nucleus keeps the domains close, but they can still move *around* it. Treat four domains as four equal charges on a ball of radius 1. Potential energy from repulsion is proportional to $1/r$ for each pair, where $r$ is their separation. There are six pairs.

| Arrangement | Pair separations | Sum of $1/r$ |
| --- | --- | --- |
| Flat cross | 4 pairs at 1.414, 2 pairs at 2.000 | $4/1.414 + 2/2.000 = 3.83$ |
| Tetrahedron | 6 pairs at 1.633 | $6/1.633 = 3.67$ |

The **tetrahedron** (a solid with four triangular faces and four corners) has the lower repulsion energy. Systems tend toward lower energy, so four domains point to its corners.

**Invariant:** the domains around a central atom take the directions that keep them as far apart as possible, which lowers their repulsion energy.

#### Reading 3D drawings

**Figure: wedge-and-dash key (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 100" width="100%" role="img">  
<title>Wedge-and-dash key (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="2" fill="none">  
<line x1="40" y1="35" x2="140" y2="35" />  
<line x1="452" y1="33" x2="452" y2="37" />  
<line x1="466" y1="31.5" x2="466" y2="38.5" />  
<line x1="480" y1="30" x2="480" y2="40" />  
<line x1="494" y1="28.5" x2="494" y2="41.5" />  
<line x1="508" y1="27" x2="508" y2="43" />  
<line x1="522" y1="25.5" x2="522" y2="44.5" />  
<line x1="536" y1="24" x2="536" y2="46" />  
</g>  
<polygon points="250,35 350,25 350,45" fill="currentColor" />  
<g fill="currentColor" font-size="14" text-anchor="middle">  
<text x="90" y="80">line: in the page</text>  
<text x="300" y="80">solid wedge: toward you</text>  
<text x="495" y="80">hashed wedge: away from you</text>  
</g>  
</svg>

The narrow end of a wedge sits at the central atom. In this unit, a lone pair is drawn as two dots at the end of its direction.

#### The five arrangements

In the figure, **A** is the central atom and each **X** is one domain.

**Figure: electron-domain geometries for 2 to 6 domains (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 460" width="100%" role="img">  
<title>Electron-domain geometries, 2 to 6 domains (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="2" fill="none">  
<line x1="98" y1="110" x2="58" y2="110" /><line x1="122" y1="110" x2="162" y2="110" />  
<line x1="330" y1="98" x2="330" y2="60" /><line x1="340" y1="116" x2="374" y2="136" /><line x1="320" y1="116" x2="286" y2="136" />  
<line x1="550" y1="98" x2="550" y2="56" /><line x1="539" y1="114" x2="498" y2="130" />  
<path d="M563.7 113.6L562.1 117.2 M573.3 116.4L571.1 122 M582.9 119.3L579.9 126.7 M592.6 122.3L588.8 131.5 M602.2 125.2L597.6 136.2" />  
<line x1="190" y1="328" x2="190" y2="284" /><line x1="190" y1="352" x2="190" y2="398" /><line x1="178" y1="340" x2="134" y2="340" />  
<path d="M201.2 331.4L203.2 334.8 M209.4 325.6L212.4 330.8 M217.6 319.8L221.6 326.8 M226 314L230.8 322.8 M234.2 308.3L240 318.7" />  
<line x1="470" y1="328" x2="470" y2="284" /><line x1="470" y1="352" x2="470" y2="398" />  
<path d="M481.2 331.4L483.2 334.8 M489.4 325.6L492.4 330.8 M497.6 319.8L501.6 326.8 M506 314L510.8 322.8 M514.2 308.3L520 318.7" />  
<path d="M458.8 331.4L456.8 334.8 M450.6 325.6L447.6 330.8 M442.4 319.8L438.4 326.8 M434 314L429.2 322.8 M425.8 308.3L420 318.7" />  
</g>  
<g fill="currentColor">  
<polygon points="555,120 585,158 572,166" />  
<polygon points="200,346 242,363 235,375" />  
<polygon points="480,346 521,361 514,373" />  
<polygon points="460,346 419,361 426,373" />  
</g>  
<g fill="currentColor" font-size="16" text-anchor="middle" dominant-baseline="middle">  
<text x="110" y="110">A</text><text x="46" y="110">X</text><text x="174" y="110">X</text>  
<text x="330" y="110">A</text><text x="330" y="48">X</text><text x="386" y="143">X</text><text x="274" y="143">X</text>  
<text x="550" y="110">A</text><text x="550" y="44">X</text><text x="487" y="135">X</text><text x="586" y="173">X</text><text x="613" y="137">X</text>  
<text x="190" y="340">A</text><text x="190" y="272">X</text><text x="190" y="411">X</text><text x="123" y="340">X</text><text x="249" y="376">X</text><text x="249" y="308">X</text>  
<text x="470" y="340">A</text><text x="470" y="272">X</text><text x="470" y="411">X</text><text x="529" y="374">X</text><text x="411" y="374">X</text><text x="529" y="308">X</text><text x="411" y="308">X</text>  
<text x="110" y="205">2: linear</text>  
<text x="330" y="205">3: trigonal planar</text>  
<text x="550" y="205">4: tetrahedral</text>  
<text x="190" y="442">5: trigonal bipyramidal</text>  
<text x="470" y="442">6: octahedral</text>  
</g>  
</svg>

| Domains | Electron-domain geometry | Ideal angles | How to draw it |
| --- | --- | --- | --- |
| 2 | Linear | 180° | 2 lines, opposite |
| 3 | Trigonal planar (flat triangle) | 120° | 3 lines in a Y |
| 4 | Tetrahedral | 109.5° | 2 lines, 1 wedge, 1 hash |
| 5 | Trigonal bipyramidal | 90° and 120° | 3 lines, 1 wedge, 1 hash |
| 6 | Octahedral | 90° | 2 lines, 2 wedges, 2 hashes |

A **bipyramid** is two pyramids joined base to base. Here, three domains form a flat triangle, one points straight up and one straight down. An **octahedron** has eight faces but *six corners*, which is why it goes with six domains. In the 5 and 6 arrangements, directly opposite domains are also 180° apart.

**Arrow check:** draw equal arrows from A toward every domain. In all five arrangements they add to zero. This checks balance, but it does not prove maximum separation: a flat cross also adds to zero and still loses to the tetrahedron.

#### The procedure

```mermaid
flowchart TD
    A["Formula or ion"] --> B["Draw the Lewis structure"]
    B --> C["Choose ONE central atom"]
    C --> D["Count bonded neighbours: single, double or triple = 1 each"]
    C --> E["Count lone pairs on that atom: 1 each"]
    D --> F["Add to get the number of domains"]
    E --> F
    F --> G["Name the geometry and its ideal angles"]
    G --> H["Draw with lines, wedges and hashes"]
```

### Worked → Faded Practice + Misconception Repair

#### Worked example: ammonia, NH₃

**Step 1. Count valence electrons.** N gives 5 and three H give 3, for a total of 8. *Why:* only these electrons are available to form domains.

**Step 2. Build the Lewis structure.** Three N–H bonds use 6 electrons. The remaining 2 form a lone pair on N, because each H already has its duet.

```
    ..
H — N — H
|
    H
```

**Step 3. Count domains on N.** 3 bonded neighbours + 1 lone pair = **4**. *Why:* the lone pair is negative charge in N's valence shell, so it repels the bonding pairs and needs its own direction.

**Step 4. Name it.** Four domains are **tetrahedral**, with an ideal angle of **109.5°**.

**Step 5. Draw it.** Use two lines, one wedge and one hash, with the lone pair in one of the four directions.

**Figure: the four domains of NH₃ (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 220 180" width="55%" role="img">  
<title>NH3 electron domains (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="2" fill="none">  
<line x1="110" y1="78" x2="110" y2="36" /><line x1="99" y1="94" x2="58" y2="110" />  
<path d="M123.7 93.6L122.1 97.2 M133.3 96.4L131.1 102 M142.9 99.3L139.9 106.7 M152.6 102.3L148.8 111.5 M162.2 105.2L157.6 116.2" />  
</g>  
<g fill="currentColor">  
<polygon points="115,100 145,138 132,146" />  
<circle cx="104" cy="25" r="3" /><circle cx="116" cy="25" r="3" />  
</g>  
<g fill="currentColor" font-size="16" text-anchor="middle" dominant-baseline="middle">  
<text x="110" y="90">N</text><text x="47" y="115">H</text><text x="146" y="155">H</text><text x="173" y="117">H</text>  
</g>  
</svg>

> [!question] Faded Example 1: methanal, CH₂O  
> The Lewis structure has C in the middle, a double bond to O, two single bonds to H, and two lone pairs on O. Find (a) the number of domains on **C**, (b) the geometry and ideal angle, and (c) a drawing.

> [!check]- Answer & Why  
> (a) **3 domains:** C=O counts once, plus two C–H bonds. C has no lone pairs. O's lone pairs belong to O, so they do not count around C.  
> (b) **Trigonal planar, 120°**, because three directions are farthest apart in a flat Y.  
> (c) Three lines from C at about 120°: one double line to O and one single line to each H. No wedges are needed because everything lies in one plane.

> [!question] Faded Example 2: ozone, O₃  
> Draw the Lewis structure yourself. Then give the domain count, geometry and ideal angle for the **central** O.

> [!check]- Answer & Why  
> There are $3 \times 6 = 18$ valence electrons. One valid structure is O=O–O, with two lone pairs on the double-bonded end O, three on the single-bonded end O and **one on the central O**.  
> Central O: 2 bonded neighbours + 1 lone pair = **3 domains**, so **trigonal planar** with an ideal angle of **120°**.  
> The other resonance contributor swaps the double bond to the other side, and the count is still 3.

> [!question] Faded Example 3: sulfur hexafluoride, SF₆  
> Starting from the formula only, find the domain count on S, name the geometry, give the angle and draw it.

> [!check]- Answer & Why  
> There are $6 + 6(7) = 48$ valence electrons. Six S–F bonds use 12, and the other 36 give three lone pairs to each F, leaving none on S.  
> **6 domains: octahedral, 90°** (opposite pairs 180°). Draw F straight up and down with lines, two F on wedges and two on hashes. S has an expanded octet, which is why six domains are possible.

#### Misconception repair

**Wrong idea 1: "A double bond is two domains, and a triple bond is three."**

CO₂ (O=C=O) would then have four domains on C and be tetrahedral. In fact it is **linear**. C has two bonding regions, so two domains. In HCN (H–C≡N), C also has two domains and a 180° angle. The pairs within a multiple bond are held between the same two nuclei, so they cannot swing off in separate directions.

**Wrong idea 2: "The geometry follows the number of attached atoms."**

| Molecule | Atoms attached to centre | Lone pairs on centre | Domain geometry | Ideal angle |
| --- | --- | --- | --- | --- |
| CO₂ | 2 | 0 | Linear | 180° |
| H₂O | 2 | 2 | Tetrahedral | 109.5° |
| BF₃ | 3 | 0 | Trigonal planar | 120° |
| NH₃ | 3 | 1 | Tetrahedral | 109.5° |

Equal numbers of atoms can give different geometries. **Count domains, lone pairs included.**

### Exit Check (Production & Transfer)

Answer all four on paper before opening any key.

> [!question] 1. Explain the cause  
> A classmate says, "CO₂ has four shared pairs on carbon, so its angle is 109.5°." Correct this in two or three sentences using charge and energy.

> [!check]- Answer & Why  
> The four pairs are grouped into two double bonds, and each group is confined between C and one O, giving only **two domains**. Two negative regions have the lowest repulsion energy when they are farthest apart, on opposite sides of carbon. The angle is **180°**.

> [!question] 2. Transfer: more than one central atom  
> Ethanoic acid gives vinegar its sour taste. Name the domain geometry and ideal angle at each of the two carbons and at the O that carries the H.
>
> 
>
> ```
>       H      :O:
|       ‖      ..
>   H — C ————— C ———— O — H
|              ..
>       H
> ```

> [!check]- Answer & Why
>
> - **Left C:** 4 bonding regions, so **tetrahedral, 109.5°**.
> - **Middle C:** 3 bonding regions (C, double-bonded O, single-bonded O), so **trigonal planar, 120°**.
> - **O of O–H:** 2 bonds + 2 lone pairs, so **tetrahedral**, with an ideal C–O–H angle of **109.5°**.
>
> VSEPR handles one central atom at a time, so one molecule can contain several geometries.

> [!question] 3. Transfer: an unfamiliar formula  
> Xenon difluoride, XeF₂, has two F atoms bonded to Xe. Find the domain count on Xe and name the domain geometry.

> [!check]- Answer & Why  
> There are $8 + 2(7) = 22$ valence electrons. Two bonds use 4 and the lone pairs on F use 12, leaving 6, or **three lone pairs**, on Xe.  
> $2 + 3 = 5$ domains, so **trigonal bipyramidal** (ideal angles 90° and 120°). Counting only the two atoms would miss three of the five domains.

> [!question] 4. Connect to stoichiometry  
> $6.87\ \text{g}$ of PCl₃ reacts with excess Cl₂: PCl₃ + Cl₂ → PCl₅ (all gases at reaction temperature).  
> (a) By hand, find the theoretical mass of PCl₅. Use P = 30.97 and Cl = 35.45 g/mol.  
> (b) How does the domain geometry on P change?

> [!check]- Answer & Why  
> **(a)** The equation is balanced (1 P and 5 Cl on each side), so the mole ratio PCl₃ : PCl₅ is 1 : 1. Molar masses are 137.32 and 208.22 g/mol.
>
> $$
> 6.87\ \text{g PCl}_3 \times \frac{1\ \text{mol PCl}_3}{137.32\ \text{g PCl}_3} \times \frac{1\ \text{mol PCl}_5}{1\ \text{mol PCl}_3} \times \frac{208.22\ \text{g PCl}_5}{1\ \text{mol PCl}_5} = 10.4\ \text{g PCl}_5
> $$
>
> **(b)** In PCl₃, P has 3 bonds + 1 lone pair = 4 domains (**tetrahedral**). In PCl₅ it has 5 bonds = 5 domains (**trigonal bipyramidal**). The lone pair's electrons become part of the new bonding.

### Retention Anchors

**Core primitives**

- One **domain** = one bonding region (single, double or triple) **or** one lone pair on the central atom.
- 2 linear (180°), 3 trigonal planar (120°), 4 tetrahedral (109.5°), 5 trigonal bipyramidal (90°, 120°), 6 octahedral (90°).
- Line = in the page; solid wedge = toward you; hashed wedge = away from you.

**Causal chain**

Valence electrons are negative and obey Pauli exclusion → domains repel → they move as far apart as they can around the nucleus → lower energy → a predictable geometry.

**Boundary conditions**

- Apply VSEPR to **one central atom at a time**.
- The angles here are **ideal** values that treat all domains as alike. Measured angles can differ.
- It is **least reliable for transition-metal and heavy centres**. For example, [PtCl₄]²⁻ is a flat cross, and [TeCl₆]²⁻ is a regular octahedron even though counting predicts seven domains.
- It does not describe the packing of ions in a solid such as NaCl.
- Species with an unpaired electron, such as NO₂, need more care than this counting rule gives.

## VSEPR Part 2: Molecular Geometry with Lone Pairs (Up to Four Domains)

## VSEPR Part 2: Molecular Geometry with Lone Pairs (Up to Four Domains)

### Advance Organizer

**Goal.** Starting from a formula, you will work out where the *atoms* sit around a central atom, name that shape, and estimate the **bond angle** (the angle between two bonds that meet at the same atom).

**Refresher from Part 1.** Each **electron domain** (one bond of any order, or one lone pair) pushes the others as far away as possible, giving a linear arrangement for two domains, trigonal planar (a flat triangle) for three, and tetrahedral (the four corners of a triangular pyramid) for four.

**Two words to keep separate:**

- A **bonding pair** is shared between two atoms. In a double or triple bond, all the shared pairs together count as one domain.
- A **lone pair** is a pair of valence (outer-shell) electrons that belongs to one atom and is not shared.

**When this applies.** Use it for a central atom from the main groups with two, three, or four domains.

> [!question] Entry Prediction  
> NH₃ and BF₃ each have one central atom joined to three outer atoms. Do they have the same shape? Write a yes or no, a predicted angle for each, and your reason before opening the answer.

> [!check]- Answer & Why  
> **No.** BF₃ is flat, with 120° angles. NH₃ is a low pyramid, with angles of about 107°.
>
> Boron brings 3 valence electrons and uses all of them in three bonds, so it has **3 domains**. Nitrogen brings 5, uses 3 in bonds, and keeps 2 as a lone pair, so it has **4 domains**. Counting only the atoms misses that fourth domain.

### Conceptual Why + Worked Example

#### Start with something you can picture

Tie four equal balloons together at their necks. They settle pointing toward the corners of a tetrahedron. Now make one balloon fatter. It takes more room, and the other three crowd closer together.

A lone pair behaves like the fatter balloon, for an electrical reason:

| Pair | What pulls on it | How it spreads | Effect on neighbours |
| --- | --- | --- | --- |
| Bonding pair | **Two** positive nuclei | Drawn out between the atoms, so it is narrower near the central atom | Takes less angular room |
| Lone pair | **One** positive nucleus | Stays close to the central atom and spreads more widely | Takes more angular room |

Electrons repel because they are all negative. The Pauli rule also limits how much two pairs can occupy the same region. The usual strength ranking is:

$$
\text{lone–lone} > \text{lone–bonding} > \text{bonding–bonding}
$$

The balloons are only a model. Electron pairs are spread-out probability clouds, not objects with surfaces.

#### Worked example 1: water, H₂O

| Step | Work | Why this step |
| --- | --- | --- |
| 1. Count valence electrons | O gives 6, two H give 2, total **8** | Only outer-shell electrons form bonds and lone pairs |
| 2. Draw the skeleton | H–O–H uses 4 electrons | Each H can hold only one bond |
| 3. Place the rest | 4 electrons become **2 lone pairs on O** | This completes oxygen's octet |
| 4. Count domains on O | 2 bonds + 2 lone pairs = **4** | Every domain repels, with or without an atom on it |
| 5. Electron geometry | **Tetrahedral** | Four domains separate as far as possible |
| 6. Molecular geometry | **Bent** | Name the shape using atom positions only |
| 7. Angle | Below 109.5°; measured **≈104.5°** | Two wide lone pairs squeeze the H–O–H angle |

Steps 5 and 6 give the key distinction:

- **Electron geometry** is the arrangement of *all domains*.
- **Molecular geometry** is the arrangement of the *atoms*. Lone pairs are left out of the name, but their push stays in the shape.

#### Compare three molecules with four domains

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 250" width="100%" role="img" aria-label="CH4, NH3 and H2O with four electron domains (svg_diagram)" fill="currentColor" stroke="currentColor" font-family="sans-serif" font-size="15" text-anchor="middle">  
<title>Four domains: CH4, NH3, H2O (svg_diagram)</title>  
<text x="300" y="18" stroke="none" font-weight="bold">Four domains, three visible shapes (svg_diagram)</text>  
<g stroke="none"><text x="100" y="115">C</text><text x="100" y="49">H</text><text x="44" y="145">H</text><text x="124" y="183">H</text><text x="164" y="137">H</text></g>  
<path d="M100 95 L100 56 M87 117 L55 135" stroke-width="2" fill="none" />  
<polygon points="105,124 113,164 125,160" />  
<path d="M116.5 117.6 L117.7 113.8 M123.8 121 L125.6 115.4 M131 124.5 L133.6 116.9 M138.3 128 L141.5 118.6 M145.6 131.5 L149.4 120.1" stroke-width="2" fill="none" />  
<g stroke="none"><text x="300" y="115">N</text><text x="243" y="152">H</text><text x="312" y="189">H</text><text x="366" y="145">H</text></g>  
<ellipse cx="300" cy="68" rx="15" ry="28" fill="none" stroke-width="1.5" />  
<circle cx="295" cy="62" r="3" /><circle cx="305" cy="62" r="3" />  
<path d="M287 118 L254 139" stroke-width="2" fill="none" />  
<polygon points="302.6,125 304.5,170 316.3,168" />  
<path d="M315.6 119.2 L317.2 115.6 M322.5 123.4 L324.9 118 M329.4 127.6 L332.6 120.4 M336.2 131.9 L340.4 122.7 M343.1 136.1 L348.1 125.1" stroke-width="2" fill="none" />  
<g stroke="none"><text x="500" y="115">O</text><text x="447" y="163">H</text><text x="553" y="163">H</text></g>  
<ellipse cx="475" cy="75" rx="13" ry="28" transform="rotate(-36 475 75)" fill="none" stroke-width="1.5" />  
<ellipse cx="525" cy="75" rx="13" ry="28" transform="rotate(36 525 75)" fill="none" stroke-width="1.5" />  
<circle cx="471" cy="75" r="3" /><circle cx="479" cy="69" r="3" /><circle cx="521" cy="69" r="3" /><circle cx="529" cy="75" r="3" />  
<path d="M488 120 L458 147 M512 120 L542 147" stroke-width="2" fill="none" />  
<g stroke="none"><text x="100" y="215">CH₄: 0 lone pairs</text><text x="100" y="237">109.5°</text><text x="300" y="215">NH₃: 1 lone pair</text><text x="300" y="237">≈107°</text><text x="500" y="215">H₂O: 2 lone pairs</text><text x="500" y="237">≈104.5°</text></g>  
</svg>

*Schematic, not to scale. A solid wedge points toward you, a dashed wedge points away, and a loop with two dots is a lone pair.*

All three central atoms have four domains. What changes is how many of those domains are wide lone pairs:

- **CH₄** has four identical bonding pairs, so nothing is unbalanced: 109.5°.
- **NH₃** has one lone pair pushing the three N–H bonds together: about 107°.
- **H₂O** has two lone pairs squeezing the two O–H bonds: about 104.5°.

NH₃ is called **trigonal pyramidal**: three H atoms form a triangular base, with N above it.

#### Worked example 2: carbon dioxide, CO₂

1. **Electrons:** $4 + 2(6) = 16$.
2. **Structure:** O=C=O, with two lone pairs on each O.
3. **Count at carbon:** 2 neighbouring atoms and 0 lone pairs. Each double bond is **one** domain. Lone pairs on the outer O atoms do not count toward carbon's shape.
4. **Result:** electron geometry linear, molecular geometry linear, angle **180°**.

#### The shorthand: AXE notation

**A** is the central atom, **X** counts the atoms bonded to it, and **E** counts the lone pairs *on A*. The number of domains is X + E.

| AXE code | Domains | Electron geometry | Molecular geometry | Approximate angle |
| --- | --- | --- | --- | --- |
| AX₂ | 2 | linear | linear | 180° |
| AX₃ | 3 | trigonal planar | trigonal planar | 120° |
| AX₂E | 3 | trigonal planar | bent | a little under 120° |
| AX₄ | 4 | tetrahedral | tetrahedral | 109.5° |
| AX₃E | 4 | tetrahedral | trigonal pyramidal | about 107° |
| AX₂E₂ | 4 | tetrahedral | bent | about 104.5° |

The angles for lone-pair shapes are typical values, not exact constants. "Bent" appears twice with different angles, so always give the domain count too.

#### The whole procedure

```mermaid
flowchart TD
    A["Formula and charge"] --> B["Count valence electrons"]
    B --> C["Draw the Lewis structure"]
    C --> D["At the central atom, count X and E"]
    D --> F["Add X + E to get the domain count"]
    F --> G["Name the electron geometry"]
    G --> H["Name the shape from atom positions only"]
    H --> I{"Any lone pairs on the central atom?"}
    I -->|Yes| J["Expect an angle below the ideal value"]
    I -->|No| K{"All bonds and outer atoms identical?"}
    K -->|Yes| L["Use the ideal angle"]
    K -->|No| M["Near ideal, shifted by a few degrees"]
```

### Faded Example

Fill every blank on paper before opening each key.

> [!question] Faded 1: sulfur dioxide, SO₂
>
> - Valence electrons: $6 + 2(6) = 18$
> - Structure: S is central, bonded to two O atoms, with **one lone pair on S**
> - AXE code: ______
> - Electron geometry: ______
> - Molecular geometry: ______
> - Angle compared with the ideal: ______, because ______

> [!check]- Answer & Why
>
> - **AX₂E**, so there are 3 domains.
> - Electron geometry: **trigonal planar**.
> - Molecular geometry: **bent**.
> - Angle: **a little under 120°** (measured about 119°), because the lone pair takes more room and pushes the two S–O bonds together.
>
> You may draw SO₂ as two resonance forms (one S=O and one S–O) or with two S=O bonds (an expanded octet). Both give X = 2 and E = 1, so the shape prediction is the same.

> [!question] Faded 2: ammonium ion, NH₄⁺
>
> - Valence electrons (watch the charge): ______
> - AXE code: ______
> - Electron geometry and molecular geometry: ______
> - Angle: ______
> - Why does the angle differ from the angle in NH₃? ______

> [!check]- Answer & Why
>
> - Electrons: $5 + 4(1) - 1 = 8$. A +1 charge means one electron has been removed.
> - **AX₄**.
> - Both geometries are **tetrahedral**.
> - Angle: **109.5°**.
> - NH₃'s lone pair is now shared with a fourth H⁺, making it a bonding pair. All four domains are identical, so the angle opens from about 107° to 109.5°.

### Boundary Conditions & Failure Modes

#### Two misconceptions to remove

**"Water and ammonia have tetrahedral shapes."** Only their *electron geometry* is tetrahedral. Water's molecular geometry is bent, and ammonia's is trigonal pyramidal. A quick check for ammonia: a flat molecule would have three angles adding to 360°, but NH₃ gives about $3 \times 107° = 321°$.

**"Lone pairs are not atoms, so they cannot affect angles."** Repulsion comes from electron charge, not from whether an atom is attached. The drop from 109.5° to 104.5° in water is the effect of those pairs.

#### Where the estimates shift or break

| Situation | What happens | Cause or caution |
| --- | --- | --- |
| Multiple bond next to single bonds | In H₂C=O, H–C–H is about 116°, not 120° | The double bond has more electron density and takes more room |
| Very electronegative outer atoms | NF₃ is about 102°, compared with 107° for NH₃ | F pulls bonding electrons away from N, so those pairs crowd less near N |
| Larger central atoms bonded to H | H₂S is about 92°, and PH₃ about 94° | The "slightly under 109.5°" estimate fails badly here |
| Only two atoms, as in HCl | The molecule is a line | There is no bond angle to predict |
| More than one central atom | Apply the procedure to each one separately | One shape name does not describe the whole molecule |
| Many transition-metal compounds | VSEPR is often unreliable | Their d electrons need a different model |

The steps of about 2.5° from CH₄ to NH₃ to H₂O describe this series only. Do not subtract 2.5° per lone pair as a general rule.

### Exit Check (Unassisted Problem & Transfer)

Close the sections above. Use a periodic table and paper.

> [!question] 1. Unassisted: seven species  
> For **CO₂, BF₃, SO₂, CH₄, NH₃, H₂O and NH₄⁺**, give the AXE code, electron geometry, molecular geometry, and approximate angle. Then explain in two or three sentences why the angles fall in the order CH₄ > NH₃ > H₂O.

> [!check]- Answer & Why
>
| Species | Code | Electron geometry | Molecular geometry | Angle |
| --- | --- | --- | --- | --- |
| CO₂ | AX₂ | linear | linear | 180° |
| BF₃ | AX₃ | trigonal planar | trigonal planar | 120° |
| SO₂ | AX₂E | trigonal planar | bent | about 119° |
| CH₄ | AX₄ | tetrahedral | tetrahedral | 109.5° |
| NH₃ | AX₃E | tetrahedral | trigonal pyramidal | about 107° |
| H₂O | AX₂E₂ | tetrahedral | bent | about 104.5° |
| NH₄⁺ | AX₄ | tetrahedral | tetrahedral | 109.5° |
>
> **Why the order:** a lone pair is held by only one nucleus, so it spreads wider near the central atom than a bonding pair. CH₄, NH₃ and H₂O have 0, 1 and 2 lone pairs, so their bonds are squeezed progressively closer.

> [!question] 2. Transfer: ozone, O₃  
> Ozone is a chain of three oxygen atoms. Draw its Lewis structure, then give both geometries and estimate the angle.

> [!check]- Answer & Why  
> Electrons: $3 \times 6 = 18$. The central O has one lone pair, one single bond and one double bond. The two resonance forms swap which side has the double bond.
>
> The central atom is **AX₂E**: electron geometry **trigonal planar**, molecular geometry **bent**, angle **under 120°** (measured about 117°). Ozone is not linear just because its atoms form a "chain". The central lone pair bends it.

> [!question] 3. Transfer: shape change plus mass calculation  
> Ammonia gas reacts with excess hydrogen chloride gas to form solid ammonium chloride, which contains NH₄⁺ and Cl⁻ ions.
>
> (a) Write the balanced equation with state labels.  
> (b) Calculate by hand the theoretical mass of product from 5.11 g of NH₃. Use N = 14.007, H = 1.008, Cl = 35.45 g/mol.  
> (c) State how the shape and H–N–H angle around nitrogen change.

> [!check]- Answer & Why  
> **(a)** $\mathrm{NH_3(g) + HCl(g) \rightarrow NH_4Cl(s)}$. Each side has 1 N, 4 H and 1 Cl.
>
> **(b)** Molar masses: NH₃ = 17.031 g/mol, and NH₄Cl = 53.489 g/mol.
>
> $$
> 5.11\ \mathrm{g\ NH_3} \times \frac{1\ \mathrm{mol\ NH_3}}{17.031\ \mathrm{g\ NH_3}} \times \frac{1\ \mathrm{mol\ NH_4Cl}}{1\ \mathrm{mol\ NH_3}} \times \frac{53.489\ \mathrm{g\ NH_4Cl}}{1\ \mathrm{mol\ NH_4Cl}} = 16.0\ \mathrm{g\ NH_4Cl}
> $$
>
> The answer has three significant figures, matching 5.11 g. HCl is in excess, so NH₃ is the limiting reagent.
>
> **(c)** Nitrogen changes from **trigonal pyramidal, about 107°**, to **tetrahedral, 109.5°**. The lone pair becomes a bonding pair to the added H⁺. Atoms are rearranged, and the electron geometry around N stays tetrahedral.

### Retention Anchors

**Decision triggers**

- Asked for a shape? Draw the Lewis structure **before** naming anything.
- See a charge? Adjust the electron count: add for negative, subtract for positive.
- See a double or triple bond? Count it as **one** domain.

**Invariants**

- Domains = X + E, counted at the central atom.
- Domain count sets the electron geometry. Atom positions set the molecular geometry's name.
- A lone pair is left out of the shape name but still pushes on the bonds.

**Common traps**

| Trap | Correction |
| --- | --- |
| "Three outer atoms means flat triangle" | Check for a lone pair: compare BF₃ with NH₃ |
| "Water is tetrahedral" | Tetrahedral domains, **bent** molecule |
| "Every bent molecule is near 104.5°" | AX₂E is near 120°; AX₂E₂ is often near 104.5°, with exceptions such as H₂S |
| "Lone pairs on outer atoms count" | Only the central atom's lone pairs set its geometry |

## VSEPR Part 3: Five and Six Domains and Lone-Pair Placement

## VSEPR Part 3: Five and Six Domains and Lone-Pair Placement

### Advance Organizer

**Goal.** Starting from a formula such as ClF₃ or XeF₄, you will name the 3D arrangement of electrons and of atoms, explain where the lone pairs go, and give the bond angles.

**Two refreshers**

- **Lone-pair geometry (up to four domains):** you count all domains around the central atom, arrange them as far apart as possible, then name the shape using only the atom positions.
- **Formal charge and octet exceptions:** formal charge = valence electrons − nonbonding electrons − bonds, and some atoms from period 3 onward are drawn with more than eight electrons.

**Words used throughout**

| Term | Meaning |
| --- | --- |
| Domain | One region of electrons on the central atom: a bond (single, double or triple) or a lone pair |
| LP / BP | Lone pair / bonding pair (a bonding domain) |
| AXE | A = central atom, X = bonded atoms, E = lone pairs |
| Site | A position that a domain can occupy |

**When to use this procedure:** a single main-group central atom with five or six domains.

> [!question] Entry Prediction  
> PCl₅ has five chlorine atoms on one phosphorus atom, and no lone pair on P. All five bonds join the same two elements. Do you predict that all five P–Cl bonds have the same length? Write down your answer and a reason.

> [!check]- Answer & Why  
> No. In gaseous PCl₅, three bonds are about **202 pm** long and two are about **214 pm** long (1 pm = 10⁻¹² m). The atoms are identical, but the **positions** are not. Five points cannot be spread around a centre so that every point has the same surroundings in this shape. The next section shows the difference with arithmetic.

### Conceptual Why + Worked Example

#### 1. Five domains make two kinds of site

Five domains spread out into a **trigonal bipyramid**: two three-sided pyramids joined base to base.

- **Equatorial** sites are the three positions around the middle, like points on Earth's equator. They are 120° apart.
- **Axial** sites are the two positions at the top and bottom, on the axis. Each is 90° from all three equatorial sites.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 420 310" role="img" style="max-width:420px;width:100%;font-family:sans-serif">  
<title>Figure 1 (svg_diagram): PCl5 trigonal bipyramid with axial and equatorial sites</title>  
<rect width="420" height="310" fill="`#ffffff`" />  
<ellipse cx="200" cy="150" rx="120" ry="52" fill="none" stroke="`#999999`" stroke-dasharray="3 4" />  
<line x1="200" y1="150" x2="200" y2="40" stroke="`#c0392b`" stroke-width="4" />  
<line x1="200" y1="150" x2="200" y2="260" stroke="`#c0392b`" stroke-width="4" />  
<line x1="200" y1="150" x2="80" y2="150" stroke="`#1f5fa8`" stroke-width="4" />  
<polygon points="200,150 264,189 256,201" fill="`#1f5fa8`" />  
<line x1="200" y1="150" x2="260" y2="105" stroke="`#1f5fa8`" stroke-width="4" stroke-dasharray="6 5" />  
<path d="M200 132 L182 132 L182 150" fill="none" stroke="`#222222`" />  
<g fill="`#ffffff`" stroke="`#222222`" stroke-width="2">  
<circle cx="200" cy="150" r="19" /><circle cx="200" cy="40" r="17" /><circle cx="200" cy="260" r="17" /><circle cx="80" cy="150" r="17" /><circle cx="260" cy="195" r="17" /><circle cx="260" cy="105" r="17" />  
</g>  
<g fill="`#222222`" font-size="14" text-anchor="middle">  
<text x="200" y="155">P</text><text x="200" y="45">Cl</text><text x="200" y="265">Cl</text><text x="80" y="155">Cl</text><text x="260" y="200">Cl</text><text x="260" y="110">Cl</text><text x="166" y="126">90°</text>  
</g>  
<g font-size="13">  
<text x="224" y="44" fill="`#c0392b`">axial</text><text x="224" y="265" fill="`#c0392b`">axial</text><text x="44" y="182" fill="`#1f5fa8`">equatorial</text><text x="283" y="200" fill="`#1f5fa8`">equatorial (front)</text><text x="283" y="110" fill="`#1f5fa8`">equatorial (back)</text><text x="12" y="298" fill="`#222222`">Equatorial–equatorial: 120°. Axial–axial: 180°.</text>  
</g>  
</svg>

*Figure 1 (svg_diagram). Solid wedge: toward you. Dashed line: away from you.*

#### 2. Why the two sites differ: distance

Treat each domain as a point of negative charge at distance $r$ from the centre. Geometry gives the distance between two domains:

| Angle apart | Distance apart | Repulsion by Coulomb's law, $1/d^2$ (relative) |
| --- | --- | --- |
| 90° | $1.41r$ | $1/2 = 0.50$ |
| 120° | $1.73r$ | $1/3 = 0.33$ |
| 180° | $2r$ | $1/4 = 0.25$ |

Now add up the pushes felt at each site:

$$
\text{axial: } 3(0.50) + 1(0.25) = 1.75
$$

$$
\text{equatorial: } 2(0.50) + 2(0.33) = 1.67
$$

An axial site is **more crowded**, which fits the longer axial bonds in PCl₅.

This point-charge model understates the effect. The Pauli exclusion principle also keeps electrons of the same spin out of the same region. That extra repulsion grows very sharply as domains get close. So, as a shortcut, **count the 90° contacts first**.

**Misconception to drop:** "All five sites are equivalent." An axial site has **three** neighbours at 90°. An equatorial site has only **two**.

#### 3. Where lone pairs go

A lone pair is attracted by only one nucleus, so it spreads wider than a bonding pair. The strength of repulsion therefore ranks:

$$
\text{LP–LP} > \text{LP–BP} > \text{BP–BP}
$$

With five domains, a lone pair takes an **equatorial** site, where it has fewer close neighbours.

#### 4. Six domains make one kind of site

Six domains spread into an **octahedron**: four sites in a square, one above and one below.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 420 280" role="img" style="max-width:420px;width:100%;font-family:sans-serif">  
<title>Figure 2 (svg_diagram): octahedron showing six equivalent sites</title>  
<rect width="420" height="280" fill="`#ffffff`" />  
<polygon points="120,160 240,170 280,100 160,90" fill="none" stroke="`#999999`" stroke-dasharray="3 4" />  
<line x1="200" y1="130" x2="200" y2="30" stroke="`#222222`" stroke-width="4" />  
<line x1="200" y1="130" x2="200" y2="230" stroke="`#222222`" stroke-width="4" />  
<polygon points="200,130 117,154 123,167" fill="`#222222`" />  
<polygon points="200,130 245,165 235,175" fill="`#222222`" />  
<line x1="200" y1="130" x2="280" y2="100" stroke="`#222222`" stroke-width="4" stroke-dasharray="6 5" />  
<line x1="200" y1="130" x2="160" y2="90" stroke="`#222222`" stroke-width="4" stroke-dasharray="6 5" />  
<g fill="`#ffffff`" stroke="`#222222`" stroke-width="2">  
<circle cx="200" cy="130" r="18" /><circle cx="200" cy="30" r="16" /><circle cx="200" cy="230" r="16" /><circle cx="120" cy="160" r="16" /><circle cx="240" cy="170" r="16" /><circle cx="280" cy="100" r="16" /><circle cx="160" cy="90" r="16" />  
</g>  
<g fill="`#222222`" font-size="14" text-anchor="middle">  
<text x="200" y="135">A</text><text x="200" y="35">T</text><text x="200" y="235">B</text><text x="120" y="165">1</text><text x="240" y="175">2</text><text x="280" y="105">3</text><text x="160" y="95">4</text>  
<text x="210" y="268">T touches 1, 2, 3, 4 at 90° and faces B at 180°</text>  
</g>  
</svg>

*Figure 2 (svg_diagram). Turn the shape and any site can become "the top".*

Every site has four neighbours at 90° and one at 180°. So the **first** lone pair can go anywhere. A second lone pair has a real choice, which you will work out in Faded Example B.

SF₆ is the case with no lone pairs: six bonds, an octahedral shape, and angles of 90° and 180°.

#### 5. Shape names

Name the shape traced by the **atoms**. Lone pairs affect it but are not part of the name.

| Name | What the atoms look like |
| --- | --- |
| See-saw | A plank (two atoms in a near-straight line) on two legs |
| T-shaped | The letter T |
| Linear | Three atoms in a straight line |
| Square pyramidal | A square base with one atom on top |
| Square planar | Four atoms at the corners of a flat square around the centre |

#### 6. The procedure

```mermaid
flowchart TD
    A["Count valence electrons, adjust for charge"] --> B["Draw Lewis structure"]
    B --> C["Count domains on central atom: X + E"]
    C -->|5| D["Trigonal bipyramid"]
    C -->|6| F["Octahedron"]
    D --> G["Put lone pairs in equatorial sites"]
    F --> H["First lone pair anywhere, second opposite or adjacent: compare"]
    G --> I["Name the shape from atoms only"]
    H --> I
    I --> J["State ideal angles, then how lone pairs distort them"]
```

#### Worked Example: ClF₃

**Step 1. Count electrons.** Each atom has 7 valence electrons: $4 \times 7 = 28$.  
*Why: the structure must account for every outer electron, no more and no fewer.*

**Step 2. Draw the Lewis structure.** Three Cl–F bonds use 6 electrons. Three lone pairs on each F use 18. The remainder is $28 - 6 - 18 = 4$, giving **2 lone pairs on Cl**.  
*Check: formal charge on Cl is $7 - 4 - 3 = 0$. Cl holds 10 electrons, which is allowed in the Lewis convention because Cl is in period 3.*

**Step 3. Count domains.** 3 bonds + 2 lone pairs = 5 (AX₃E₂). The electron geometry is **trigonal bipyramidal**.  
*Why: lone pairs take up space, so they must be counted.*

**Step 4. Test the placements.** Count each type of 90° contact.

| Placement of the two lone pairs | LP–LP | LP–BP | BP–BP |
| --- | --- | --- | --- |
| Both equatorial | 0 | 4 | 2 |
| One axial, one equatorial | **1** | 3 | 2 |
| Both axial | 0 | **6** | 0 |

*Why: reject the LP–LP contact first, because it is the strongest repulsion. Of the other two, "both equatorial" has fewer LP–BP contacts (4 against 6).*

**Step 5. Name the shape.** The atoms left are two axial F and one equatorial F: **T-shaped**.

**Step 6. Angles.** The ideal angles are 90° and 180°. The measured F(axial)–Cl–F(equatorial) angle is about 87.5°.  
*Why: the broad lone pairs push the axial bonds toward the third F.*

**Mass link.** How much F₂ is needed to make 5.00 g of ClF₃?

$$
\mathrm{Cl_2(g) + 3F_2(g) \rightarrow 2ClF_3(g)}
$$

Molar masses: ClF₃ = $35.45 + 3(19.00) = 92.45$ g/mol; F₂ = 38.00 g/mol.

$$
5.00\ \mathrm{g\ ClF_3} \times \frac{1\ \mathrm{mol\ ClF_3}}{92.45\ \mathrm{g}} \times \frac{3\ \mathrm{mol\ F_2}}{2\ \mathrm{mol\ ClF_3}} \times \frac{38.00\ \mathrm{g\ F_2}}{1\ \mathrm{mol\ F_2}} = 3.08\ \mathrm{g\ F_2}
$$

### Faded Example

> [!question] Faded Example A: SF₄  
> Given: S has 6 valence electrons and each F has 7, for a total of 34.
>
> 1. How many lone pairs are on S, and what is the electron geometry?
> 2. Fill in the 90° contact counts.
>
| Lone-pair site | LP–BP | BP–BP |
| --- | --- | --- |
| Equatorial | ___ | ___ |
| Axial | ___ | ___ |
>
> 3. Choose a site, name the molecular shape, and give the ideal angles.

> [!check]- Answer & Why
>
> 1. Four bonds use 8 electrons and the F lone pairs use 24. $34 - 8 - 24 = 2$, so there is **one lone pair**. Five domains give a **trigonal bipyramidal** electron geometry.
> 2. Equatorial: LP–BP = **2**, BP–BP = **4**. Axial: LP–BP = **3**, BP–BP = **3**. Each row totals 6 contacts.
> 3. **Equatorial** wins, because it has fewer of the stronger LP–BP contacts. The shape is **see-saw**, with ideal angles of 90°, 120° and 180°. The measured angles are about 102° (between the equatorial F atoms, down from 120°) and 173° (between the axial F atoms, down from 180°). Both shrink because the lone pair pushes the bonds away from itself.

> [!question] Faded Example B: XeF₄  
> Given: Xe has 8 valence electrons, and the total is 36.
>
> 1. Find the lone pairs on Xe and the formal charge on Xe.
> 2. Name the electron geometry.
> 3. Compare two lone pairs placed **adjacent** (90° apart) with two placed **opposite** (180° apart).
> 4. Name the molecular shape and give the angles.

> [!check]- Answer & Why
>
> 1. $36 - 8 - 24 = 4$ electrons, so there are **2 lone pairs**. Formal charge is $8 - 4 - 4 = 0$.
> 2. Six domains: **octahedral**.
> 3. Adjacent placement creates one LP–LP contact at 90°. Opposite placement creates none. The lone pairs go **opposite**.
> 4. The four F atoms remain in one flat square: **square planar**, with angles of 90° and 180°. The angles stay ideal because the lone pairs above and below push equally in opposite directions.
>
> **Misconception to drop:** "The two lone pairs sit side by side." Side by side is the most crowded choice for them.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to remember |
| --- | --- | --- |
| Period 2 central atom (C, N, O, F) | It cannot take five or six domains as described here | The second shell has only one s and three p orbitals, and the atom is small |
| "Expanded octet" read literally | It suggests that d orbitals do much of the bonding | It is a Lewis bookkeeping convention; quantum calculations show d orbitals contribute little in these molecules |
| Heavy central atoms | A lone pair may not distort the shape | [TeCl₆]²⁻ is a regular octahedron, although counting predicts seven domains |
| Solid instead of gas | The species itself can change | Solid PCl₅ consists of [PCl₄]⁺ and [PCl₆]⁻ ions |
| Molecules in motion | Axial and equatorial atoms can trade places | In PF₅ the swap is so fast that NMR (a method that probes each nucleus's surroundings) records only an average F |
| Transition-metal (d-block) centres | Simple counting is often unreliable | Keep this procedure for main-group centres |

VSEPR is a rule of thumb that predicts many shapes well. It does not calculate energies or exact angles.

### Exit Check (Unassisted Problem & Transfer)

Close the sections above and work by hand.

> [!question] Problem 1: BrF₅, shape and mass  
> Liquid bromine (Br₂) reacts with fluorine gas (F₂) to form liquid BrF₅.
>
> 1. Name the electron geometry and molecular geometry of BrF₅, and give the ideal angles. Justify the lone-pair position.
> 2. Balance the equation. Find the masses of F₂ and Br₂ needed to make 10.0 g of BrF₅.
>
> Molar masses of atoms (g/mol): F = 19.00, Br = 79.90.

> [!check]- Answer & Why  
> **Shape.** Total electrons: $7 + 5(7) = 42$. Then $42 - 10 - 30 = 2$, so Br has one lone pair and six domains. The electron geometry is **octahedral** and the molecular geometry is **square pyramidal**. All six sites are equivalent, so the lone pair can be drawn in any one. The ideal angles are 90° (and 180° across the base). Measured angles are near 85°, because the lone pair pushes the four base F atoms toward the top F.
>
> **Equation.**
>
> $$
> \mathrm{Br_2(l) + 5F_2(g) \rightarrow 2BrF_5(l)}
> $$
>
> **Masses.** BrF₅ = 174.90 g/mol, so $10.0/174.90 = 0.05718$ mol.
>
> F₂: $0.05718 \times \tfrac{5}{2} = 0.1429$ mol, and $0.1429 \times 38.00 = \mathbf{5.43\ g}$.
>
> Br₂: $0.05718 \times \tfrac{1}{2} = 0.02859$ mol, and $0.02859 \times 159.80 = \mathbf{4.57\ g}$.
>
> **Why check:** $5.43 + 4.57 = 10.00$ g, so mass is conserved.

> [!question] Problem 2: XeF₂  
> Predict both geometries and the bond angle. Use 90° contacts to explain why your lone-pair placement beats putting one lone pair in an axial site.

> [!check]- Answer & Why  
> Total electrons: $8 + 14 = 22$. Then $22 - 4 - 12 = 6$, so there are **3 lone pairs** and 5 domains. The electron geometry is **trigonal bipyramidal**.
>
> All three lone pairs go **equatorial**. They are then 120° apart, with no LP–LP contact at 90°. Moving one to an axial site puts it at 90° to the two lone pairs still on the equator, creating two LP–LP contacts.
>
> The F atoms occupy the axial sites, so the molecule is **linear** (180°). The three equatorial pushes balance, so the angle is not bent.

> [!question] Transfer: unfamiliar cases
>
> 1. Predict the shape of the triiodide ion, I₃⁻ (a chain of three iodine atoms).
> 2. A student says: "N is in the same group as P, so NF₅ is a trigonal bipyramid just like PCl₅." Evaluate the claim.

> [!check]- Answer & Why
>
> 1. Total electrons: $3(7) + 1 = 22$. The extra 1 comes from the negative charge. Two bonds use 4 and the outer I atoms hold 12 as lone pairs, leaving 6, or **3 lone pairs** on the central I. This is AX₂E₃: trigonal bipyramidal electron geometry and a **linear** ion. It has the same domain pattern as XeF₂, although it uses different elements and carries a charge.
> 2. The claim fails. Sharing a group gives N and P the same number of valence electrons, but not the same size or available orbitals. N is in period 2: its outer shell has four orbitals, and the atom is too small for five neighbours in this arrangement. NF₅ is not known as a molecule. NF₃ is.

### Retention Anchors

**Decision triggers**

- Central atom from period 3 or later, with many F or Cl neighbours or a noble-gas centre: check for five or six domains.
- Five domains: lone pairs go equatorial.
- Six domains with two lone pairs: place them opposite.

**Invariants**

- Electron geometry depends on the total number of domains.
- Molecular shape names only the atom positions.
- Every Lewis structure must use exactly the counted electrons.

**Shape map**

| Domains | Lone pairs | Molecular shape | Example |
| --- | --- | --- | --- |
| 5 | 0 | Trigonal bipyramidal | PCl₅ |
| 5 | 1 | See-saw | SF₄ |
| 5 | 2 | T-shaped | ClF₃ |
| 5 | 3 | Linear | XeF₂ |
| 6 | 0 | Octahedral | SF₆ |
| 6 | 1 | Square pyramidal | BrF₅ |
| 6 | 2 | Square planar | XeF₄ |

**Error traps**

- Treating axial and equatorial sites as the same.
- Forgetting the lone pairs on the central atom.
- Naming the electron geometry when asked for the molecular shape.
- Placing two octahedral lone pairs next to each other.

**Next:** Molecular Polarity builds directly on these 3D shapes.

## Molecular Polarity: Summing Bond Dipoles by Symmetry

## Molecular Polarity: Summing Bond Dipoles by Symmetry

### Advance Organizer

**Where you are:** Chapter 7, Molecular Geometry and Polarity, unit 46 of 50.

**What you bring:**

- **Bond polarity (ch07.it01):** when two bonded atoms differ in electronegativity, the shared electrons sit closer to the stronger puller, giving that end a partial negative charge (δ⁻) and the other a partial positive charge (δ⁺).
- **Five and six domains (ch07.it04):** electron domains spread as far apart as possible, and in five-domain shapes lone pairs take the equatorial (around-the-middle) sites.
- **Adding arrows (ch00.it08):** arrows add head to tail, and equal arrows in a symmetric arrangement add to zero.

**Problem solved here:** you can already tell whether each *bond* is lopsided. Now you will decide whether the *whole molecule* is lopsided.

Two terms to learn first:

- A **polar molecule** has one side that is δ⁻ overall and another that is δ⁺ overall. A **nonpolar molecule** does not.
- A **dipole** is a separation of positive and negative charge. We draw it as an arrow pointing toward the δ⁻ end.

> [!question] Entry Prediction  
> CO₂ and SO₂ each have one central atom and two oxygen atoms. All their bonds are polar (electronegativity differences: C–O = 0.89, S–O = 0.86).
>
> Are both molecules polar, both nonpolar, or one of each? Write your choice **and a one-sentence cause** before opening the answer.

> [!check]- Answer & Why  
> **One of each: CO₂ is nonpolar and SO₂ is polar.**
>
> Carbon in CO₂ has two electron domains and no lone pair, so the molecule is linear. The two bond arrows point in opposite directions and cancel.
>
> Sulfur in SO₂ has three domains, one of them a lone pair, so the molecule is bent (about 119°). The two bond arrows no longer point opposite ways, so something is left over.
>
> If you predicted from the pattern "XO₂" alone, you skipped the step that decides the answer: **shape**.

---

### Concrete-to-Abstract Model

#### 1. Concrete: a ring and two ropes

Put a ring on a table. Two people pull it with equal strength.

- **Pulling in exactly opposite directions:** the ring stays put. The pulls cancel.
- **Pulling at an angle to each other:** the ring slides along the middle line between the ropes. The sideways parts cancel, but the forward parts add.

Bond dipole arrows add the same way. They are not ropes, but both are **vectors** (quantities with a size and a direction).

#### 2. Representational: CO₂ versus H₂O

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 230" width="100%" role="img" font-family="sans-serif" font-size="15" fill="currentColor" stroke="currentColor">  
 <title>Bond dipoles cancel in linear CO2 and add in bent water (svg_diagram)</title>  
 <g stroke="none" text-anchor="middle">  
 <text x="110" y="25">CO₂ (linear)</text>  
 <text x="40" y="105">O</text><text x="110" y="105">C</text><text x="180" y="105">O</text>  
 <text x="110" y="145">arrows cancel: net = 0</text>  
 <text x="320" y="25">H₂O (bent)</text>  
 <text x="320" y="85">O</text><text x="255" y="145">H</text><text x="385" y="145">H</text>  
 <text x="320" y="180">net arrow points to O</text>  
 <text x="530" y="25">Water, head to tail</text>  
 <text x="568" y="140">1</text><text x="568" y="85">2</text><text x="505" y="110">sum</text>  
 <text x="530" y="180">sideways parts cancel</text>  
 </g>  
 <g stroke-width="2" fill="none">  
 <path d="M52,97 H98 M52,103 H98 M122,97 H168 M122,103 H168" />  
 <path d="M310,87 L265,130 M330,87 L375,130" />  
 <path d="M100,75 H52" marker-end="url(#ah)" />  
 <path d="M120,75 H168" marker-end="url(#ah)" />  
 <path d="M248,118 L299,78" marker-end="url(#ah)" />  
 <path d="M392,118 L341,78" marker-end="url(#ah)" />  
 <path d="M320,150 V100" stroke-width="5" marker-end="url(#ah)" />  
 <path d="M530,150 L581,110" marker-end="url(#ah)" />  
 <path d="M581,110 L530,70" marker-end="url(#ah)" />  
 <path d="M530,150 V70" stroke-width="5" marker-end="url(#ah)" />  
 </g>  
</svg>

**Figure 1 (svg_diagram).** Thin arrows are bond dipoles, each pointing toward δ⁻. Thick arrows are their sum.

The adding-up of all these arrows is called the **molecular dipole** (or net dipole).

#### 3. Why this works: where the charge is centred

Think of two "balance points": the average position of all the positive charge (nuclei) and the average position of all the negative charge (electrons).

- In CO₂, both oxygens pull electron density outward equally, in opposite directions. The negative balance point stays on the carbon, on top of the positive one. Neither side of the molecule is δ⁻ overall.
- In H₂O, both pulls have a part aimed toward the oxygen side. The negative balance point shifts that way, away from the positive one. The molecule has a δ⁻ side (O) and a δ⁺ side (the H's).

The net arrow is a record of that separation.

#### 4. The procedure

```mermaid
flowchart TD
    A["Formula"] --> B["Lewis structure: count valence electrons"]
    B --> C["3D shape: count domains, place lone pairs"]
    C --> D["Bond arrows: point to the more electronegative atom"]
    D --> E["Add arrows in 3D, noting lone pairs on the centre"]
    E --> F{"Anything left over?"}
    F -- "No" --> G["Nonpolar"]
    F -- "Yes" --> H["Polar: net arrow points to the δ− side"]
```

#### 5. The invariant

$$
\vec{\mu}_{\text{molecule}} = \vec{\mu}_1 + \vec{\mu}_2 + \vec{\mu}_3 + \dots
$$

Here $\vec{\mu}$ ("mu") means a dipole arrow. A nonpolar molecule has $\vec{\mu}_{\text{molecule}} = 0$.

A **lone pair** on the central atom is negative charge sitting off to one side of that nucleus. In our model it gets its own arrow, pointing from the nucleus toward the pair.

#### 6. When symmetry gives exactly zero

If all outer atoms are the **same element** and sit in one of these arrangements, the arrows cancel:

| Shape | Example | Why the sum is zero |
| --- | --- | --- |
| Linear | CO₂ | two opposite arrows |
| Trigonal planar | BF₃ | three equal arrows 120° apart |
| Tetrahedral | CCl₄ | four equal arrows toward the corners (proof below) |
| Trigonal bipyramidal | PCl₅ | an opposite pair, plus a 120° set of three |
| Octahedral | SF₆ | three opposite pairs |
| Square planar | XeF₄ | two opposite pairs; its two lone pairs are also opposite |

**The tetrahedron, checked by hand.** Point one C–Cl arrow straight up, with length 1. The other three tilt downward. On a 3D model, each has a downward part equal to ⅓ of its length.

$$
\text{up: } 1 \qquad \text{down: } \tfrac13 + \tfrac13 + \tfrac13 = 1
$$

Up and down cancel. The three sideways parts are equal and 120° apart, so they cancel too.

**What breaks the symmetry:**

1. **A lone pair** that leaves the atoms arranged unevenly (H₂O, NH₃, SF₄).
2. **Unlike outer atoms** (substituents) that give unequal arrows with nothing equal to oppose them (CHCl₃).

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: CHCl₃ compared with CCl₄

| Step | CHCl₃ | Cause or reason |
| --- | --- | --- |
| 1. Valence electrons | 4 + 1 + 3(7) = **26** | C gives 4, H gives 1, each Cl gives 7 |
| 2. Lewis structure | C bonded to 1 H and 3 Cl; 3 lone pairs on each Cl | 8 electrons in bonds, 18 in lone pairs |
| 3. Shape | AX₄, **tetrahedral** | four domains repel to the corners; no lone pair on C |
| 4. C–Cl arrows | point **C → Cl** | Cl (3.16) pulls harder than C (2.55) |
| 5. C–H arrow | points **H → C** | C (2.55) pulls harder than H (2.20) |

**Step 6, add the arrows.** Put H at the top. Let each C–Cl arrow have length $c$ and the C–H arrow length $h$.

- The three C–Cl sideways parts cancel.
- Their downward parts give $\tfrac13 c + \tfrac13 c + \tfrac13 c = c$.
- The C–H arrow runs from H down to C, so it adds another $h$ downward.

$$
\text{net} = c + h \text{ (downward)} \neq 0
$$

**Verdict:** CHCl₃ is **polar**. The net arrow runs from the H side toward the three-Cl face.

**CCl₄ for contrast:** the top atom is now Cl, so the top arrow points *up* with length $c$. It exactly cancels the $c$ downward from the other three. CCl₄ is **nonpolar**, although all four of its bonds are polar.

#### Faded example 1: NH₃

Given: 8 valence electrons, three N–H bonds, one lone pair on N. Electronegativities: N = 3.04, H = 2.20.

> [!question] Complete steps 3 to 6  
> Put the lone pair at the top. State the shape, the direction of each bond arrow, the direction of the lone-pair arrow, and the verdict.

> [!check]- Answer & Why
>
> - **Shape:** AX₃E, trigonal pyramidal. Four domains, one of them a lone pair.
> - **Bond arrows:** H → N, because N pulls harder. All three tilt **upward**.
> - **Lone-pair arrow:** from N toward the pair, also **upward**.
> - **Sum:** sideways parts cancel; all upward parts add.
> - **Verdict:** **polar**, with δ⁻ on the lone-pair side of N.
>
> Three identical atoms did not give cancellation, because they all sit on the same side of N.

#### Faded example 2: SF₄ (less support)

> [!question] Run the whole procedure  
> Find the Lewis structure, the shape, and whether SF₄ is polar. Name the line the net arrow must lie along.

> [!check]- Answer & Why
>
> - **Electrons:** 6 + 4(7) = 34. Four bonds use 8, the F lone pairs use 24, and 2 remain as **one lone pair on S**.
> - **Shape:** AX₄E, **see-saw**. The lone pair takes an equatorial site, where it has more room.
> - **Arrows:** all S–F bond arrows point toward F. The two axial arrows point almost opposite ways and nearly cancel; their small leftover lies on the symmetry line. The two equatorial arrows add to an arrow pointing away from the lone pair. The lone-pair arrow points the opposite way.
> - **Verdict:** **polar**. The net arrow lies on the line through S that splits the equatorial F–S–F angle in half.
>
> Bond arrows and the lone-pair arrow compete along that line. Symmetry gives you the line, but not the size of the result.

#### Misconception repair

**Misconception 1: "Polar bonds always make a polar molecule."**

False. BF₃ has very polar bonds (difference 1.94) and is nonpolar. The arrows are large, but their sum is zero.

A related trap is "a lone pair always means polar." XeF₄ has two lone pairs on Xe and is nonpolar, because they sit opposite each other and the F arrows cancel in pairs.

**Misconception 2: "The formula pattern tells you the polarity."**

False. Compare pairs with matching patterns:

| Pattern | Nonpolar | Polar | What differs |
| --- | --- | --- | --- |
| XO₂ | CO₂ (linear) | SO₂ (bent) | lone pair on S |
| XF₃ | BF₃ (flat) | NF₃ (pyramid) | lone pair on N |
| XY₄ | CCl₄ (tetrahedral) | SF₄ (see-saw) | lone pair on S |

#### Boundary conditions

**Symmetry decides zero or nonzero, not how big.** Dipole size is measured in **debye (D)**; a larger number means a more lopsided molecule.

| Molecule | Measured dipole | Arrows in the model |
| --- | --- | --- |
| NH₃ | about 1.47 D | bond arrows and lone pair **reinforce** |
| NF₃ | about 0.23 D | bond arrows and lone pair **oppose** |

The two have the same shape, and N–F bonds are slightly more polar than N–H bonds (0.94 against 0.84). Yet NF₃ has a much smaller dipole. You cannot get this from bond polarity alone.

**Unlike atoms do not guarantee polarity.** If matching atoms still sit opposite each other, their arrows can cancel (see the exit check).

**Bond arrows from electronegativity are a simplified model.** Ozone, O₃, has bonds between identical atoms, yet it is polar (about 0.53 D). Its central and end atoms carry different formal charges, which electronegativity differences alone miss.

---

### Exit Check (Production & Transfer)

Work on paper, without looking back.

> [!question] 1. Causal explanation  
> CCl₄ and CH₂Cl₂ are both tetrahedral. Explain, using arrows and charge position, why only one is polar.

> [!check]- Answer & Why  
> In **CCl₄**, four equal arrows point to the corners and sum to zero. The centres of positive and negative charge coincide, so it is **nonpolar**.
>
> In **CH₂Cl₂**, the two C–Cl arrows point from C toward the Cl side. The two C–H arrows point from H toward C, which is also toward the Cl side, since the H's lie opposite. All four reinforce along that direction, and the sideways parts cancel in pairs. It is **polar**, with δ⁻ toward the Cl atoms.
>
> A flat drawing with the Cl atoms "across" from each other is misleading: in a tetrahedron, no two positions are 180° apart.

> [!question] 2. Unseen formulas  
> For BCl₃, PCl₃ and XeF₂, give the shape and decide polar or nonpolar.

> [!check]- Answer & Why
>
| Molecule | Electrons | Shape | Verdict and cause |
| --- | --- | --- | --- |
| BCl₃ | 24 | AX₃, trigonal planar | **Nonpolar:** three equal arrows 120° apart |
| PCl₃ | 26 | AX₃E, trigonal pyramidal | **Polar:** the three bond arrows share a direction; the lone pair opposes them but does not cancel them exactly |
| XeF₂ | 22 | AX₂E₃, linear | **Nonpolar:** two F arrows are opposite; three equatorial lone pairs are 120° apart |

> [!question] 3. Transfer: same formula, two arrangements  
> SF₄Cl₂ is octahedral. In arrangement A the two Cl atoms are opposite each other. In arrangement B they are next to each other (90° apart). Which is polar, and which way does its net arrow point?

> [!check]- Answer & Why  
> **A is nonpolar.** The Cl arrows cancel each other, and the four F arrows form two opposite pairs.
>
> **B is polar.** Of the three opposite pairs, one is F/F and cancels. The other two are each F opposite Cl. The S–F arrow is larger (difference 1.40 against 0.58), so each of these pairs leaves a piece pointing toward F. The net arrow points between those two F atoms, away from the two Cl atoms.
>
> The formula is identical; **position** decides the sum.

> [!question] 4. By hand: mass, limiting reagent, then polarity  
> 12.4 g of P₄ reacts with 35.5 g of Cl₂ to form PCl₃. Balance the equation. Find the limiting reagent, the theoretical yield of PCl₃, and the mass of excess reactant left. Is the product polar?
>
> Molar masses (g/mol): P₄ = 123.90, Cl₂ = 70.90, PCl₃ = 137.32.

> [!check]- Answer & Why  
> **Balance:**
>
> $$
> \text{P}_4 + 6\,\text{Cl}_2 \rightarrow 4\,\text{PCl}_3
> $$
>
> **Moles:**
>
> $$
> n(\text{P}_4) = \frac{12.4}{123.90} = 0.10008 \text{ mol} \qquad n(\text{Cl}_2) = \frac{35.5}{70.90} = 0.50071 \text{ mol}
> $$
>
> **Limiting reagent** (moles ÷ coefficient): P₄ gives 0.1001 and Cl₂ gives 0.0835. **Cl₂ is limiting.**
>
> **Yield:**
>
> $$
> 0.50071 \times \frac{4}{6} \times 137.32 = 45.8 \text{ g PCl}_3
> $$
>
> **Excess P₄:**
>
> $$
> 12.4 - \left(\frac{0.50071}{6} \times 123.90\right) = 12.4 - 10.34 = 2.1 \text{ g}
> $$
>
> **Mass check:** 35.5 g + 10.34 g = 45.84 g, which matches the product.
>
> **Polarity:** PCl₃ is **polar**. The lone pair on P makes it a pyramid, so the three P–Cl arrows cannot cancel.

---

### Retention Anchors

**Core primitives**

- Bond dipole: an arrow toward the atom that pulls electrons harder.
- Molecular dipole: the vector sum over the 3D molecule.
- Nonpolar: the sum is zero. Polar: the sum is not zero.

**Causal chain**

Valence electrons → Lewis structure → domain repulsion → shape → arrow directions → sum → polarity

**Symmetry shortcuts**

- Identical outer atoms in a linear, trigonal planar, tetrahedral, trigonal bipyramidal, octahedral or square planar arrangement: **nonpolar**.
- An uneven lone pair or an unopposed unlike atom: **check for a leftover arrow**.

**Boundaries**

- Symmetry tells you zero or nonzero, not magnitude.
- Lone pairs can reinforce the bond arrows (NH₃) or oppose them (NF₃).
- Never judge from the formula alone or from a flat drawing.

## Chapter 7 Synthesis: Molecular Geometry and Polarity

### Cross-Unit Mental Model Map

Read the map from top to bottom. Each arrow means "this determines that."

```mermaid
flowchart TD
    A["Effective nuclear charge and distance set each atom's pull on shared electrons"] --> B["Electronegativity difference"]
    B --> C["Bonding spectrum: nonpolar covalent, polar covalent, ionic"]
    A --> M["Weakly held valence electrons in metals delocalize: metallic bonding"]
    C --> D["Bond dipole: size and direction"]
    E["Valence electron count, adjusted for charge"] --> F["Lewis structure"]
    F --> G["Electron domains on the central atom"]
    G --> H["Repulsion and Pauli exclusion push domains apart"]
    H --> I["Electron-domain geometry"]
    I --> J["Lone-pair placement: equatorial for five, opposite for two in six"]
    J --> K["Molecular shape: atom positions only"]
    D --> L["Vector sum of dipoles in three dimensions"]
    K --> L
    J --> L
    L --> N["Sum is zero: nonpolar"]
    L --> P["Sum is not zero: polar"]
```

The chapter has two branches that meet at the end. **Electronegativity** tells you which way each arrow points. **Geometry** tells you how the arrows are arranged. You need both to decide polarity.

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure mode |
| --- | --- | --- | --- |
| **Bond polarity** vs **molecular polarity** | Judging one pair of bonded atoms | Judging the whole 3D molecule | "It has polar bonds, so it is polar" (CO₂ is not) |
| **Electron-domain geometry** vs **molecular geometry** | Counting bonding regions and lone pairs | Naming where the atoms are | Calling water "tetrahedral" |
| **Domain** vs **bond** | Predicting shape: a double bond is one domain | Counting shared pairs: a double bond is two | Giving CO₂ four domains |
| **AX₂E** vs **AX₂E₂** (both bent) | Three domains, ideal angle 120° | Four domains, ideal angle 109.5° | Assigning 104.5° to every bent molecule |
| **AX₂** vs **AX₂E₃** (both linear) | Two domains, no central lone pairs | Five domains, three equatorial lone pairs | Assuming linear means two domains |
| **AX₄**, **AX₄E**, **AX₄E₂** | AX₄ is tetrahedral | AX₄E is see-saw; AX₄E₂ is square planar | Deciding shape from the formula XY₄ |
| **Axial** vs **equatorial** (five domains) | Axial: three neighbours at 90° | Equatorial: two neighbours at 90° | Putting a lone pair axial, where it is more crowded |
| **Polar covalent** vs **ionic** | Electrons are shared unequally | A metal and nonmetal are close to fully charge-separated | Treating the 1.7 cut-off as a law |

### Interleaved Practice Set

Draw each Lewis structure before naming a shape. Pauling electronegativities: B 2.04, C 2.55, N 3.04, O 3.44, F 3.98, S 2.58, Cl 3.16, I 2.66, Xe 2.60.

> [!question] Problem 1: Similar bonds, different outcomes  
> CO₂ and SO₂ each have two oxygen atoms on a central atom. Compare their bond polarities, then decide which molecule is polar. Explain the difference in terms of electron repulsion.

> [!check]- Answer & Why  
> **Bonds:** ΔEN is 0.89 for C–O and 0.86 for S–O. Both are polar covalent, with δ⁻ on O.
>
> **CO₂:** Carbon has two domains and no lone pair. The domains repel to opposite sides (180°). Two equal arrows point in opposite directions, so the molecule is **nonpolar**.
>
> **SO₂:** Sulfur has three domains: two bonding regions and one lone pair. The lone pair repels the bonding electrons, so the molecule is **bent** (near 120°). The two arrows no longer cancel, so it is **polar**.
>
> **Why:** The bonds are almost equally polar. The difference comes from the geometry.

> [!question] Problem 2: Three trifluorides  
> For BF₃, NF₃ and ClF₃:
>
> 1. Give each molecular shape.
> 2. Decide whether each molecule is polar.
> 3. Identify which has the most polar bonds. Is it also the most polar molecule?

> [!check]- Answer & Why
>
| Molecule | Valence electrons | Domains (bonding + lone) | Shape | Polarity | Bond ΔEN |
| --- | --- | --- | --- | --- | --- |
| BF₃ | 24 | 3 + 0 | Trigonal planar | Nonpolar | 1.94 |
| NF₃ | 26 | 3 + 1 | Trigonal pyramidal | Polar | 0.94 |
| ClF₃ | 28 | 3 + 2 | T-shaped | Polar | 0.82 |
>
> BF₃ has the **most polar bonds** but **no molecular dipole**, because three equal arrows at 120° sum to zero.
>
> In NF₃, the lone pair's contribution opposes the N–F bond arrows, so the dipole is small but not zero.
>
> In ClF₃, the two lone pairs sit equatorially. The two axial Cl–F arrows nearly cancel, leaving the equatorial Cl–F arrow and the lone-pair effects unbalanced.
>
> **Boundary check:** B–F exceeds the 1.7 cut-off, yet BF₃ is a covalent molecule. That ionic rule of thumb is for metal–nonmetal pairs, and boron is not a metal.

> [!question] Problem 3: Find the error  
> A student writes: "CF₄, SF₄ and XeF₄ are all AX₄, so all three are tetrahedral and nonpolar." Correct the claim.

> [!check]- Answer & Why  
> The formula counts only outer atoms. It misses lone pairs on the central atom.
>
| Molecule | Lone pairs on centre | Shape | Polarity |
| --- | --- | --- | --- |
| CF₄ | 0 | Tetrahedral | Nonpolar |
| SF₄ | 1 (equatorial) | See-saw | Polar |
| XeF₄ | 2 (opposite) | Square planar | Nonpolar |
>
> **Why:** A lone pair occupies space because it is a region of negative charge that repels the bonds. In SF₄, one lone pair leaves an uneven arrangement. In XeF₄, two lone pairs sit 180° apart, which keeps them as far from each other as possible. The four Xe–F arrows then cancel in a plane.
>
> Having lone pairs therefore does **not** automatically make a molecule polar.

> [!question] Problem 4: One electron pair changes the shape  
> Compare [ICl₂]⁺ and [ICl₂]⁻. For each, find the electron count, domain count and shape. Do the I–Cl bond dipoles cancel?

> [!check]- Answer & Why
>
| Ion | Valence electrons | Domains on I | Shape | Bond dipoles |
| --- | --- | --- | --- | --- |
| [ICl₂]⁺ | 7 + 14 − 1 = 20 | 2 bonding + 2 lone = 4 | Bent | Do not cancel |
| [ICl₂]⁻ | 7 + 14 + 1 = 22 | 2 bonding + 3 lone = 5 | Linear | Cancel |
>
> Each I–Cl bond is polar covalent (ΔEN = 0.50), with δ⁻ on Cl.
>
> **Why:** Adding two electrons going from the cation to the anion adds one lone pair. With five domains, all three lone pairs sit equatorially, leaving the Cl atoms axial and opposite.
>
> For [ICl₂]⁺, the 109.5° value is only ideal. Real angles around heavy centres such as iodine can be noticeably smaller.

### Novel Transfer Challenge

> [!question] The silent xenon compounds  
> A chemist models four xenon compounds: **XeF₂, XeF₄, XeO₄ and XeOF₄**. A microwave spectrometer detects the rotation of a gas molecule only if the molecule has a **permanent dipole moment**. The oscillating electric field needs uneven charge to push on.
>
> 1. Which of the four should give a signal?
> 2. Does your verdict on XeOF₄ depend on knowing exactly where the O atom sits?

> [!check]- Answer & Why  
> **Only XeOF₄ should give a signal.**
>
| Molecule | Valence electrons | Domains on Xe (bonding + lone) | Shape | Signal? |
| --- | --- | --- | --- | --- |
| XeF₂ | 22 | 2 + 3 | Linear | No |
| XeF₄ | 36 | 4 + 2 | Square planar | No |
| XeO₄ | 32 | 4 + 0 | Tetrahedral | No |
| XeOF₄ | 42 | 5 + 1 | Square pyramidal | **Yes** |
>
> **Placement of O:** The verdict does not depend on it.
>
> - If O is opposite the lone pair, the four F arrows cancel in the square base. The Xe–O bond and the lone pair lie on one axis but are unlike, so they are not expected to cancel.
> - If O were next to the lone pair, the arrangement would be even less balanced.
>
> The observed structure has **O opposite the lone pair**. This fits the electrostatic picture: the lone pair and the electron-rich double bond are the two bulkier domains, so they stay farthest apart.
>
> **Why this works:** You linked electron counting, domain repulsion, shape, dipole addition and a physical measurement. An electric field exerts a turning force on separated δ⁺ and δ⁻ charge. When the dipoles cancel by symmetry, there is no net handle for the field to turn.


# Intermolecular Forces, Bulk Properties, and the Integrated Capstone

## London Dispersion Forces: Fluctuating Charge Clouds and Polarizability

## London Dispersion Forces: Fluctuating Charge Clouds and Polarizability

### Advance Organizer

**Where this fits.** In earlier units you built atoms, then bonds, then 3D shapes, then molecular polarity. All of that describes what holds atoms together *inside* a molecule (**intramolecular**, "within the molecule"). This chapter turns to what holds molecules to *each other* (**intermolecular**, "between molecules"). Those between-molecule attractions decide whether a substance is a gas, liquid or solid, and how hot you must make it to boil.

**The problem this unit solves.** In the polarity unit you showed that a symmetric molecule like CH₄ has no net dipole (the bond dipoles cancel). If it has no charge imbalance, there should be nothing for neighbouring CH₄ molecules to attract each other with. Yet CH₄ becomes a liquid when cooled to about −162 °C. Something attracts neutral, symmetric, nonpolar molecules.

**Two terms to pre-train.**

- **Boiling point** is the temperature at which a liquid turns to gas (at normal air pressure). A *higher* boiling point means molecules are *harder to pull apart*, so the attraction between them is *stronger*.
- **Polarizability** (new) means how easily a molecule's electron cloud can be pushed out of shape.

> [!question] Entry Prediction  
> Cl₂ and Br₂ are both nonpolar molecules made of two identical atoms, with the same bond type and the same shape. At 25 °C, Cl₂ is a gas and Br₂ is a liquid.
>
> 1. Which has the higher boiling point?
> 2. Using only Coulomb's law (opposite charges attract, force ∝ q₁q₂ / r²) and what you know about atom size, propose *why* the two differ.
>
> Commit to a guess before opening the answer.
>
> > [!check]- Answer & Why  
> > **1.** Br₂ has the higher boiling point (about 59 °C versus about −34 °C for Cl₂). Being liquid at 25 °C already tells you its molecules cling together more strongly.  
> > **2.** The molecules cannot be attracting through a permanent charge imbalance, because both are symmetric. So any attraction must come from *temporary* charge imbalance. Br is a bigger atom with more electrons, farther from the nucleus. A bigger, looser cloud should be easier to distort and should produce stronger temporary charges. This unit builds that idea carefully.

---

### Intuition to Formalism (Concreteness Fading)

#### Stage 1: Concrete (a case with no bonds at all)

Noble gases are single atoms. They have no bonds to break, no shared electrons and no polarity (a sphere is perfectly symmetric). Yet every one of them liquefies if you cool it enough.

| Atom | Electrons | Boiling point (°C, rounded) |
| --- | --- | --- |
| He | 2 | −269 |
| Ne | 10 | −246 |
| Ar | 18 | −186 |
| Kr | 36 | −153 |
| Xe | 54 | −108 |

*Data note: values are rounded from standard reference tables (e.g., the NIST Chemistry WebBook); the last digit can differ by a degree between sources.*

Two facts need explaining:

1. Neutral, spherical, nonpolar atoms *do* attract each other, because otherwise they could never condense.
2. The attraction grows with atom size, from He to Xe.

#### Stage 2: Representational (a snapshot picture)

Recall how an orbital was built: take many position snapshots of an electron and overlay them. The *overlay* is a symmetric cloud, but any *single snapshot* is not. Electrons are moving, so at one instant there may be slightly more electron charge on one side of the atom than the other.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 200" role="img" font-family="sans-serif" font-size="13">  
<title>(svg_diagram) Averaged picture versus one snapshot: a lopsided cloud in one atom induces an opposite shift in its neighbour so that facing sides attract</title>  
<text x="150" y="24" text-anchor="middle">A. Average of many snapshots</text>  
<circle cx="90" cy="100" r="42" fill="none" stroke="currentColor" />  
<circle cx="90" cy="100" r="30" fill="currentColor" fill-opacity="0.15" />  
<circle cx="90" cy="100" r="4" fill="currentColor" />  
<circle cx="210" cy="100" r="42" fill="none" stroke="currentColor" />  
<circle cx="210" cy="100" r="30" fill="currentColor" fill-opacity="0.15" />  
<circle cx="210" cy="100" r="4" fill="currentColor" />  
<text x="150" y="170" text-anchor="middle">cloud centred on nucleus</text>  
<text x="150" y="188" text-anchor="middle">no net dipole, no attraction</text>  
<text x="450" y="24" text-anchor="middle">B. One instant (snapshot)</text>  
<circle cx="390" cy="100" r="42" fill="none" stroke="currentColor" />  
<circle cx="378" cy="100" r="30" fill="currentColor" fill-opacity="0.15" />  
<circle cx="390" cy="100" r="4" fill="currentColor" />  
<text x="352" y="105">δ⁻</text>  
<text x="410" y="105">δ⁺</text>  
<circle cx="510" cy="100" r="42" fill="none" stroke="currentColor" />  
<circle cx="498" cy="100" r="30" fill="currentColor" fill-opacity="0.15" />  
<circle cx="510" cy="100" r="4" fill="currentColor" />  
<text x="472" y="105">δ⁻</text>  
<text x="530" y="105">δ⁺</text>  
<text x="450" y="170" text-anchor="middle">left atom's δ⁺ side faces</text>  
<text x="450" y="188" text-anchor="middle">right atom's induced δ⁻ side: attract</text>  
</svg>

Here δ⁺ and δ⁻ mean a *partial* positive or negative charge (a small, incomplete imbalance). The dot is the nucleus and the shaded disc is the electron cloud. In panel B the left atom's cloud has slid left, exposing its nucleus on the right. That exposed δ⁺ side pulls the neighbour's electrons toward it, so the neighbour's cloud also shifts left. Its near side becomes δ⁻.

```mermaid
flowchart TD
  A["Electrons move: at one instant the cloud is lopsided"] --> B["Temporary partial + side and partial - side (instantaneous dipole)"]
  B --> C["Neighbour's electrons are pulled toward the + side and pushed from the - side"]
  C --> D["Neighbour gains an opposite-facing dipole (induced dipole)"]
  D --> E["Opposite charges face each other: net attraction (Coulomb)"]
  F["Bigger, looser cloud"] --> G["Easier to distort (higher polarizability)"]
  G --> B
  G --> C
```

#### Stage 3: Abstract invariant

> **London dispersion force:** the attraction between an *instantaneous dipole* in one particle and the *dipole it induces* in a neighbour. It acts between **every** pair of atoms or molecules, polar or not.
>
> - **Polarizability** rises with electron-cloud size, so bigger clouds give stronger dispersion.
> - Dispersion acts across **contact area**, so shape matters.

---

### First-Principles Mechanism & Misconceptions

#### Why the attraction doesn't average to zero

If the two temporary dipoles were independent, half the orientations would attract and half would repel, and the net would be zero. The key is that the neighbour's dipole is not independent. It is *caused by* the first dipole, and its direction is always the attracting one. Here is a toy calculation (unit charges ±1 on a line, with the force between charges in units of $kq^2$, where $k$ is Coulomb's constant and $q$ the unit charge):

- Atom A: charge −1 at position 0 (far side) and +1 at position 1 (near side).
- Atom B: charge −1 at position 3 (near side) and +1 at position 4 (far side).

| Pair | Type | Distance r | Force $1/r^2$ |
| --- | --- | --- | --- |
| A(+) at 1 and B(−) at 3 | attract | 2 | +0.250 |
| A(−) at 0 and B(+) at 4 | attract | 4 | +0.0625 |
| A(+) at 1 and B(+) at 4 | repel | 3 | −0.111 |
| A(−) at 0 and B(−) at 3 | repel | 3 | −0.111 |

$$
\text{net} = 0.250 + 0.0625 - 0.111 - 0.111 \approx +0.090 \quad(\text{attractive})
$$

The attractions are *closer together* than the repulsions, and Coulomb's $1/r^2$ makes close pairs count more. Real dispersion energy drops off even more steeply with distance (the textbook result is energy ∝ $1/r^6$), so only atoms that are almost touching contribute.

#### Why bigger clouds are more polarizable

Recall that an outer electron feels a pull of roughly $Z_{eff}/r^2$. In a larger atom, $r$ is bigger and added inner shells shield the nucleus, so the grip on outer electrons is weaker and a neighbour's field can shift them more easily. More electrons also means more charge that can shift. We use electron count as a convenient *proxy* for cloud size. It is a correlation, not an exact law.

#### Misconception 1: "Nonpolar molecules don't attract each other"

> [!question] Predict  
> A student says: "CH₄ is nonpolar, so its molecules have nothing to attract them to each other." Name one observation that makes this claim impossible.
>
> > [!check]- Answer & Why  
> > CH₄ condenses to a liquid at about −162 °C (and Ar at −186 °C). If molecules truly exerted *no* attraction, cooling would only slow them down and they would still never stick together into a liquid. Condensation is direct evidence of attraction.

**Repair.** "Nonpolar" describes the *time-averaged* charge picture (panel A). Dispersion comes from *instantaneous* snapshots (panel B). Zero *average* dipole does not mean zero *instantaneous* dipole.

#### Misconception 2: "Boiling water, bromine or pentane breaks covalent bonds"

> [!question] Predict  
> Bromine boils: Br₂(l) → ?. Write the product if bonds break and the product if only the molecules separate, then decide which needs less energy per mole.
>
> > [!check]- Answer & Why  
> > **Bonds break:** Br₂(l) → 2 Br(g) (single atoms). **Molecules only separate:** Br₂(l) → Br₂(g). Both balance (2 Br on each side), so balancing cannot tell them apart. Energy can. Pulling one mole of liquid Br₂ molecules apart takes about 30.0 kJ/mol, while breaking one mole of Br–Br bonds takes about 193 kJ/mol. Boiling happens at the lower energy cost, so it only separates molecules.

**Repair with a by-hand mole-to-mass-to-energy derivation.** How much energy does it take to boil 100.0 g of Br₂, compared with breaking all its bonds?

1. **Molar mass (atom tally):** 2 Br × 79.904 g/mol = 159.81 g/mol.
2. **Grams → moles:** $100.0\ \text{g} \times \dfrac{1\ \text{mol}}{159.81\ \text{g}} = 0.6257\ \text{mol}$. Sanity check: 100 g is less than the mass of one mole (159.81 g), so less than 1 mol is right.
3. **Energy to separate molecules:** $0.6257\ \text{mol} \times 30.0\ \text{kJ/mol} = 18.8\ \text{kJ}$.
4. **Energy to break the bonds:** $0.6257\ \text{mol} \times 193\ \text{kJ/mol} = 121\ \text{kJ}$.

Breaking bonds would cost about 6.4 times more ($193/30.0$). The vapour is still Br₂, so the covalent bond survives. Only intermolecular dispersion was overcome.

---

### Worked Examples: Ranking Boiling Points

**Worked Example 1: CH₄ < C₂H₆ < C₅H₁₂.** All three are treated as nonpolar (symmetric shapes, nearly nonpolar C–H bonds), so dispersion is the main attraction.

1. **Tally electrons** (C has 6, H has 1): CH₄ has $6 + 4 = 10$; C₂H₆ has $12 + 6 = 18$; C₅H₁₂ has $30 + 12 = 42$.
2. **Link to cloud size:** more electrons, and a longer chain with more atoms near neighbours, means a more polarizable cloud and a larger contact length.
3. **Predict:** stronger dispersion gives a higher boiling point, so CH₄ < C₂H₆ < C₅H₁₂.
4. **Check against data:** −162 °C, −89 °C and 36 °C, so the prediction holds.

| Substance | Electrons | Molar mass (g/mol) | Boiling point (°C) |
| --- | --- | --- | --- |
| CH₄ | 10 | 16.04 | −162 |
| C₂H₆ | 18 | 30.07 | −89 |
| C₅H₁₂ (n-pentane) | 42 | 72.15 | 36 |

**Worked Example 2: F₂ < Cl₂ < Br₂ < I₂.**

1. **Tally electrons:** F₂ has 18, Cl₂ 34, Br₂ 70, I₂ 106.
2. **Cause:** going down the group, the outer electrons sit in higher shells, so $r$ grows and the grip $Z_{eff}/r^2$ weakens (the shielding and radius trends you already know). Polarizability rises.
3. **Predict and check:** −188, −34, 59, 184 °C. That is the same order, and it explains why they are gas, gas, liquid and solid at room temperature.

#### Shape: same atoms, different boiling point

**Worked Example 3.** The three isomers of C₅H₁₂ (same formula, different arrangement) have the same electron count (42) and the same molar mass (72.15 g/mol).

| Isomer | Shape | Boiling point (°C) |
| --- | --- | --- |
| n-pentane | long straight chain | 36.1 |
| isopentane | one branch | 27.7 |
| neopentane | compact, nearly spherical | 9.5 |

**Reasoning.** Dispersion acts mostly between atoms that nearly touch. Picture a bundle of pencils versus a bag of tennis balls. Pencils lie side by side and touch along their whole length, while balls touch at points. A long chain lines up with its neighbours along its full length, and a compact molecule touches neighbours at only a few spots. Electron count and mass are *equal* here, so they cannot be the cause. Contact area is.

> [!question] Faded Example A (shape done for you, now the size reasoning)  
> CH₄, SiH₄ and GeH₄ are all tetrahedral and nonpolar. Boiling points are −162, −112 and −88 °C, in that order.  
> **Given:** all three have the same shape, so shape cannot explain the order.  
> **Your task:** (1) State the electron count of each. (2) Name the feature that explains the order, and say which part of the periodic-trend story it comes from.
>
> > [!check]- Answer & Why  
> > (1) CH₄ has 6 + 4 = 10, SiH₄ has 14 + 4 = 18, and GeH₄ has 32 + 4 = 36 electrons. (2) The central atom's valence electrons sit in shells farther out (C is in period 2, Si in period 3, Ge in period 4). A larger radius and a weaker $Z_{eff}/r^2$ grip make the cloud more polarizable, so dispersion is stronger and the boiling point is higher.

> [!question] Faded Example B (almost no scaffolding)  
> n-Butane and isobutane (2-methylpropane) both have the formula C₄H₁₀. One boils at −0.5 °C and the other at −11.7 °C. (1) Which is which? (2) Compute the molar mass of C₄H₁₀ (C = 12.011, H = 1.008 g/mol) and say whether mass helps decide.
>
> > [!check]- Answer & Why  
> > (1) n-Butane (straight chain, more contact area) boils at −0.5 °C and isobutane (branched, more compact) at −11.7 °C. (2) $4(12.011) + 10(1.008) = 48.044 + 10.080 = 58.124$ g/mol, about 58.12 g/mol for both. Equal mass cannot separate them, so shape (contact area) does.

---

### Contrasting Cases

| Case | Compared with | What changes | What stays the same | Outcome | Lesson |
| --- | --- | --- | --- | --- | --- |
| Br₂ vs Cl₂ | each other | cloud size (70 vs 34 electrons) | nonpolar, same shape | Br₂ boils higher (59 vs −34 °C) | bigger cloud gives higher polarizability |
| n-pentane vs neopentane | each other | shape and contact area | formula, electrons, mass | straight chain boils higher (36.1 vs 9.5 °C) | contact area matters, not just mass |
| CF₄, CCl₄, CBr₄ | each other | halogen size | tetrahedral, nonpolar | −128, 77, 190 °C | trend holds across different families |
| **Non-example:** burning CH₄ | boiling CH₄ | covalent bonds *do* break and new substances form | still starts from CH₄ | CH₄ + 2 O₂ → CO₂ + 2 H₂O (a chemical change) | boiling only separates molecules; burning rearranges atoms |

**Boundary conditions.**

- Rank by dispersion alone only when the molecules are similar (same kind of substance, no other attraction differing). Comparing CH₄ with F₂, for example, is not a clean test.
- Dispersion is weak per contact but **additive**. In very large molecules, many contacts can add up to more than the attraction between the permanent partial charges of polar molecules, a topic the next unit develops.
- Electron count is a proxy for polarizability, not a measurement of it.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Explain in a chain of steps why two argon atoms attract each other. Use these terms: *snapshot*, *instantaneous dipole*, *induced dipole*, *Coulomb's law*. Say why the attraction does not cancel out on average.
>
> > [!check]- Answer & Why  
> > (a) Electrons move, so in a single snapshot Ar's cloud is slightly lopsided: an instantaneous dipole. (b) Its δ⁺ side pulls the neighbour's electrons toward it, so the neighbour gets an induced dipole whose facing side is δ⁻. (c) The opposite charges that face each other are closer than the like charges that are far apart, and Coulomb's $1/r^2$ makes the close pairs count more, so the net force is attractive. (d) It does not cancel because the second dipole is *caused by* the first and always points in the attracting direction, so the two are correlated rather than random.

> [!question] 2. Discrimination  
> (a) Which of these involve breaking covalent bonds: Br₂(l) → Br₂(g); CH₄ burning in O₂; C₅H₁₂(l) → C₅H₁₂(g); Ar(l) → Ar(g)? (b) In each pair, pick the higher boiling point and give a one-line reason: (i) Kr vs Ar; (ii) CCl₄ vs CH₄; (iii) n-hexane vs 2,2-dimethylbutane (same formula, C₆H₁₄, the second being a compact branched isomer).
>
> > [!check]- Answer & Why  
> > (a) Only the burning of CH₄ breaks covalent bonds (atoms are rearranged into CO₂ and H₂O). The other three are physical changes that only overcome intermolecular attraction (Ar has no bonds at all). (b)(i) Kr: bigger, more electrons, more polarizable. (ii) CCl₄: far more electrons (74 vs 10) and a bigger cloud. (iii) n-Hexane: the straight chain has more contact area, since the two have equal mass and electrons.

> [!question] 3. Novel transfer  
> The tetrahedral, nonpolar molecules CF₄, CCl₄ and CBr₄ have not been ranked for you. (a) Rank them by boiling point and justify. (b) CCl₄ takes about 29.8 kJ/mol to boil. By hand, find the energy to boil 25.0 g of CCl₄ (Cl = 35.45 g/mol, C = 12.011 g/mol), showing the mole step.
>
> > [!check]- Answer & Why  
> > (a) CF₄ < CCl₄ < CBr₄, because the halogen gets larger and the cloud more polarizable (real values: −128, 77, 190 °C). (b) Molar mass of CCl₄ = 12.011 + 4(35.45) = 153.81 g/mol. Moles = $25.0 \div 153.81 = 0.1625$ mol. Energy = $0.1625 \times 29.8 = 4.84$ kJ (three significant figures, from the given data). The mole step is needed because the energy is quoted per mole, not per gram, and the answer is less than one mole's worth, so it is sensible.

> [!question] 4. Spiral link (Coulomb's law and polarity)  
> (a) CO₂ is symmetric and its bond dipoles cancel (net dipole zero). Yet it forms a solid ("dry ice") at low temperature. Explain this without using the idea of a permanent dipole. (b) Which earlier idea about atomic size explains why bigger atoms are more polarizable?
>
> > [!check]- Answer & Why  
> > (a) A zero net dipole is a *time-averaged* statement. In any snapshot the cloud of a CO₂ molecule is momentarily lopsided, inducing a dipole in a neighbour, so dispersion attraction exists and, when strong enough relative to thermal motion, holds molecules in a solid. (b) The outer-electron pull scales as $Z_{eff}/r^2$, and radius grows down a group, so outer electrons are held more loosely and shift more easily.

---

### Retention Anchors

**Primitives**

- *Instantaneous dipole:* a momentary lopsided electron cloud (one snapshot of the cloud).
- *Induced dipole:* the dipole a neighbour's cloud develops in response.
- *Polarizability:* how easily the cloud distorts. It rises with cloud size.
- *London dispersion force:* attraction between an instantaneous dipole and an induced dipole. It exists in every substance.

**Causal edges**

- Electrons move → lopsided snapshot → neighbour shifts oppositely → opposite charges face each other → net Coulomb attraction.
- Bigger radius and more electrons → weaker $Z_{eff}/r^2$ grip and more mobile charge → higher polarizability → stronger dispersion → higher boiling point.
- Longer, flatter molecule → more contact area → stronger dispersion. Compact, branched molecule → less contact area → weaker dispersion.

**Refuted misconceptions**

- ❌ "Nonpolar means no attraction" → ✅ Nonpolar means zero *average* dipole. Snapshots are still lopsided, so every molecule has dispersion (proof: CH₄ and Ar liquefy).
- ❌ "Boiling breaks covalent bonds" → ✅ Boiling overcomes intermolecular attraction only. Br₂(l) → Br₂(g) costs about 30 kJ/mol, against about 193 kJ/mol to break the Br–Br bond.

**Boundary:** dispersion is weak per contact but additive, and in large molecules it can outweigh other attractions (next unit).

## Dipole–Dipole Forces and Hydrogen Bonding

## Dipole–Dipole Forces and Hydrogen Bonding

### Advance Organizer

**Where this fits.** Chapter 8 asks one question: *what holds separate molecules to each other, and how much heat does it take to pull them apart?* Last unit (ch08.it01) gave you **dispersion**, a flickering, temporary charge imbalance that every molecule has, larger when the electron cloud is larger and more polarizable. Before that (ch07.it05) you learned to add bond dipoles as vectors, so you can tell whether a whole molecule is polar.

**The problem this unit solves.** H₂O has 10 electrons and H₂S has 18. Dispersion says the larger cloud of H₂S should hold its molecules together *more* tightly. Yet water boils at **100 °C** and H₂S at **−60 °C**. Something besides dispersion is acting in water.

**Terms we will use, defined once:**

| Term | Meaning |
| --- | --- |
| Intramolecular / intermolecular | *Inside* one molecule (covalent bonds) / *between* separate molecules |
| Partial charge, δ⁺ and δ⁻ | A fraction of a full charge left on an atom when shared electrons sit closer to its partner |
| Permanent dipole | A molecule whose net dipole is not zero, so it has a δ⁺ end and a δ⁻ end *all the time* (dispersion dipoles are temporary) |
| Lone pair | A pair of valence electrons not shared in any bond |
| Boiling | Molecules gaining enough energy to leave their neighbours; stronger attractions mean more energy needed, so a higher boiling temperature |

**By the end you can:** (1) decide whether a molecule has permanent-dipole attractions; (2) decide whether it has a hydrogen-bond *donor* and *acceptor*; (3) count donors and acceptors to explain why water outdoes HF.

> [!question] Entry Prediction  
> Commit to an answer before reading on. H₂S (34 u, 18 electrons) is heavier than H₂O (18 u, 10 electrons), and both are bent, polar molecules. Dispersion grows with electron-cloud size. **Which should boil higher, H₂S or H₂O? By roughly how much do you expect them to differ, and what single feature of water might be responsible?** Write your guess, then open the answer.

> [!check]- Answer & Why  
> Dispersion alone predicts H₂S boils higher, since its cloud is bigger and more polarizable. Reality is reversed: water boils about **160 °C higher**. So water must have a *stronger extra attraction* that dispersion cannot supply. The feature is the hydrogen atoms bonded directly to oxygen, which the rest of this unit builds up. If you guessed "H₂O is more polar", you were partly right, since polarity helps, but polarity alone is too small an effect to explain 160 °C.

### Intuition to Formalism (Concreteness Fading)

#### Part A. Dipole–dipole attraction

**Concrete.** Three liquids of nearly equal mass, so dispersion is roughly the same:

| Liquid | Formula | Molar mass (u) | Boiling point (°C) |
| --- | --- | --- | --- |
| Butane | C₄H₁₀ | 58.1 | −1 |
| Acetone | (CH₃)₂C=O | 58.1 | 56 |

Same mass and similar size, but acetone needs about **57 °C more** heat to boil. Something other than dispersion holds acetone molecules together.

**Representational.** Butane has only C–H and C–C bonds (electronegativity difference, ΔEN, about 0.35 or less), so it is essentially nonpolar. Acetone has a C=O bond (C 2.55, O 3.44, ΔEN ≈ 0.89). The oxygen end carries δ⁻ and the carbon end δ⁺. Acetone's three groups around the carbon (O, CH₃, CH₃) are unlike, so by your symmetry rules the bond dipoles do **not** cancel. Acetone has a permanent dipole.

Two permanent dipoles can meet in two ways:

```plaintext
Attractive (unlike ends adjacent):  (δ−  δ+) ··· (δ−  δ+)
Repulsive  (like ends adjacent):    (δ−  δ+) ··· (δ+  δ−)
```

**Abstract rule.** In a liquid, molecules tumble and jostle, but arrangements with unlike ends nearer have *lower potential energy* (Coulomb: unlike charges attract), so the molecules spend more time in them. The average is a net attraction between neighbours, called **dipole–dipole attraction**. It requires a permanent net dipole, and it falls off steeply with distance, so only near neighbours feel it.

**Worked Example 1. CO₂ or SO₂: which has dipole–dipole attraction?**

1. *Count valence electrons.* CO₂: 4 + 2(6) = 16. SO₂: 6 + 2(6) = 18. *Why:* the shape depends on how many electron domains surround the centre.
2. *Count domains on the central atom.* CO₂: carbon has two double bonds, no lone pairs, so 2 domains and **linear**. SO₂: sulfur has two S=O bonds and one lone pair, so 3 domains, trigonal planar electrons, **bent** molecule.
3. *Add bond dipoles as vectors.* CO₂: two equal arrows point opposite ways, so they cancel and the net dipole is zero. SO₂: two arrows point from S toward O at an angle, so they add to a nonzero sum.
4. *Conclude.* SO₂ has dipole–dipole attraction. CO₂ has dispersion only.

**Faded Example 1.** Do CH₂Cl₂ and CCl₄. Steps 1 and 2 are given. Complete steps 3 and 4.

1. Both are tetrahedral around carbon (4 domains, no lone pairs on C).
2. C–Cl bonds are polar (C 2.55, Cl 3.16), with the arrow toward Cl.
3. *You:* decide whether the four arrows in each molecule cancel.
4. *You:* state which molecule has dipole–dipole attraction.

> [!question] Faded Example 1: your turn  
> Complete steps 3 and 4 for CH₂Cl₂ and CCl₄ before opening the answer.

> [!check]- Answer & Why  
> **CCl₄:** four identical C–Cl arrows point to the corners of a regular tetrahedron, an equal-arrow symmetric arrangement, so the vector sum is zero. It is nonpolar, with dispersion only. **CH₂Cl₂:** two H and two Cl are *unlike* substituents, so the pull toward the Cl side is not balanced by the weakly polar C–H bonds. It has a nonzero net dipole and therefore dipole–dipole attraction (plus dispersion).

#### Part B. Hydrogen bonding

**Concrete.** Two molecules with the *same formula*, C₂H₆O, and the same mass, 46.1 u:

| Liquid | Structure | Boiling point (°C) |
| --- | --- | --- |
| Dimethyl ether | CH₃–O–CH₃ | −24 |
| Ethanol | CH₃CH₂–O–H | 78 |

Both are polar (polar C–O bonds, bent at oxygen). The difference is **about 100 °C**, far more than ordinary dipole–dipole attraction explains. The one structural difference is that ethanol has a hydrogen bonded to oxygen.

**Representational.** Look at the diagram. It shows two water molecules and the attraction between them.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 460 245" role="img" font-family="sans-serif" font-size="13">  
<title>(svg_diagram) Hydrogen bond between two water molecules: solid lines are covalent O–H bonds inside a molecule, the dotted line is the hydrogen bond between molecules</title>  
<line x1="100" y1="140" x2="180" y2="140" stroke="currentColor" stroke-width="3" />  
<line x1="100" y1="140" x2="80" y2="63" stroke="currentColor" stroke-width="3" />  
<line x1="330" y1="140" x2="379" y2="77" stroke="currentColor" stroke-width="3" />  
<line x1="330" y1="140" x2="379" y2="203" stroke="currentColor" stroke-width="3" />  
<line x1="191" y1="140" x2="300" y2="140" stroke="currentColor" stroke-width="2.5" stroke-dasharray="3 6" />  
<ellipse cx="310" cy="140" rx="11" ry="8" fill="currentColor" opacity="0.3" />  
<circle cx="100" cy="140" r="18" fill="none" stroke="currentColor" stroke-width="2" />  
<circle cx="180" cy="140" r="11" fill="none" stroke="currentColor" stroke-width="2" />  
<circle cx="80" cy="63" r="11" fill="none" stroke="currentColor" stroke-width="2" />  
<circle cx="330" cy="140" r="18" fill="none" stroke="currentColor" stroke-width="2" />  
<circle cx="379" cy="77" r="11" fill="none" stroke="currentColor" stroke-width="2" />  
<circle cx="379" cy="203" r="11" fill="none" stroke="currentColor" stroke-width="2" />  
<text x="100" y="145" text-anchor="middle" fill="currentColor">O</text>  
<text x="180" y="145" text-anchor="middle" fill="currentColor">H</text>  
<text x="80" y="68" text-anchor="middle" fill="currentColor">H</text>  
<text x="330" y="145" text-anchor="middle" fill="currentColor">O</text>  
<text x="379" y="82" text-anchor="middle" fill="currentColor">H</text>  
<text x="379" y="208" text-anchor="middle" fill="currentColor">H</text>  
<text x="180" y="120" text-anchor="middle" fill="currentColor">δ⁺</text>  
<text x="100" y="178" text-anchor="middle" fill="currentColor">δ⁻</text>  
<text x="330" y="178" text-anchor="middle" fill="currentColor">δ⁻</text>  
<text x="252" y="128" text-anchor="middle" fill="currentColor">H-bond</text>  
<text x="300" y="112" text-anchor="middle" fill="currentColor">lone pair</text>  
<text x="10" y="222" fill="currentColor" font-size="12">Solid line = covalent bond inside a molecule (about 460 kJ/mol).</text>  
<text x="10" y="238" fill="currentColor" font-size="12">Dotted line = hydrogen bond between molecules (about 20 kJ/mol). Schematic, flat.</text>  
</svg>

**Abstract rule.** A **hydrogen bond** is an attraction between

- a **donor**: a hydrogen atom covalently bonded to **N, O, or F**, and
- an **acceptor**: a **lone pair on N, O, or F** of a *neighbouring* molecule.

Two checks decide it. *Is there an H bonded directly to N, O, or F? Is there an N, O, or F lone pair available?* Dimethyl ether has the acceptor (oxygen lone pairs) but no donor, because every H is on carbon. Ethanol has both.

### First-Principles Mechanism & Misconceptions

**Why N, O, F, and why H?** Three electrostatic facts combine. Coulomb's law says force ∝ q₁q₂/r², so the attraction is large when charges are large *and* close.

1. **H is almost a bare nucleus.** Hydrogen has one electron and no inner shell. When N, O, or F pulls that electron toward itself, almost nothing shields the proton. The charge is large and concentrated.
2. **H is tiny, so the acceptor gets very close.** The H···O distance in water is about 180 pm. Because force scales as 1/r², small *r* boosts the attraction a lot.
3. **The acceptor is a concentrated δ⁻.** A lone pair on a small, high-Zeff atom like N, O, or F packs negative charge into a small space, pointing outward and not shared with any other nucleus.

```mermaid
flowchart LR
  A["N, O or F bonded to H<br/>(high ΔEN, small atom)"] --> B["Bond pulls electron<br/>density off H"]
  B --> C["H is nearly a bare nucleus:<br/>strong exposed δ+"]
  C --> D["H is tiny, so acceptor<br/>can approach very close"]
  E["Lone pair on N, O or F:<br/>concentrated δ−"] --> D
  D --> F["Large Coulomb attraction<br/>(q1·q2 / r², small r)"]
  F --> G["Hydrogen bond:<br/>roughly 10-25 kJ/mol,<br/>far below a covalent bond"]
```

**Why not C–H or S–H?** The ΔEN for C–H is 0.35 and for S–H is 0.38, so the H is barely exposed. **Why not Cl–H?** Cl has an electronegativity (3.16) close to N (3.04), but its atom is much larger, so a Cl lone pair is spread over more space and attracts δ⁺ weakly. That is why HCl (−85 °C) has no anomaly. **Direction matters too:** the bond is strongest when O–H···O is nearly in a straight line, with H directly between the two heavy atoms.

#### Misconception 1: "A hydrogen bond is a covalent bond to hydrogen"

**Predict.** When liquid water boils to steam, what separates: the O–H bonds inside molecules, or the attachments between molecules? Decide, then compare numbers.

**Refute with numbers.**

- Boiling 1.00 mol of water costs about **40.7 kJ**.
- Breaking both O–H covalent bonds in 1.00 mol H₂O would cost 2 × 463 kJ ≈ **926 kJ**.
- Steam is still H₂O. If O–H bonds had broken, you would have new substances (H₂, O₂), a chemical change, not boiling.

**Repair.** Each H stays attached to its *own* oxygen by a shared pair. The hydrogen bond is a purely electrostatic attraction *between* molecules with no shared pair, at a longer distance (about 180 pm versus 96 pm for the covalent O–H) and about **20 times weaker**.

#### Misconception 2: "Any molecule containing hydrogen can hydrogen-bond"

**Predict.** CH₄ has four hydrogens. Does it hydrogen-bond?

**Refute.** CH₄ boils at **−162 °C**, essentially a dispersion-only value. Its H atoms are bonded to carbon (ΔEN 0.35), so they are not exposed. Likewise H₂S contains H and boils at −60 °C.

**Repair.** The H must be **bonded to N, O, or F**. In this model C–H is never a donor. [Inference: extremely weak C–H···O contacts are detected in special cases such as chloroform, but they are far too weak to matter for boiling points, so we set them aside.]

> [!question] Check on the mechanism  
> Acetone, (CH₃)₂C=O, has an oxygen with two lone pairs and six hydrogens. Can acetone molecules hydrogen-bond *with each other*? Decide using the two-check rule.

> [!check]- Answer & Why  
> No. Acetone has acceptors (oxygen lone pairs) but **no donor**: all six H atoms are on carbon, and a C–H is never a donor. A hydrogen bond needs both a donor and an acceptor. Acetone's attraction to its own kind is dipole–dipole plus dispersion, which is why it boils at 56 °C, not near 97 °C like an alcohol of the same size.

### Counting Donors and Acceptors: Why Water Beats HF

Each hydrogen bond uses **one donor H** and **one acceptor lone pair**. In a sample of *N* molecules, with *D* donor hydrogens and *A* acceptor lone pairs per molecule, there are *D·N* donors and *A·N* acceptors. The number of bonds cannot exceed the smaller supply:

$$
\text{maximum H-bonds per molecule} = \min(D, A)
$$

(Each bond is shared by two molecules and is counted once.)

**Worked Example 2. Count for H₂O, HF, and NH₃.**

1. *H₂O.* Oxygen has 6 valence electrons: two used in bonds, four left as 2 lone pairs. **D = 2, A = 2, min = 2.** Every donor H and every lone pair finds a partner.
2. *HF.* Fluorine has 7 valence electrons: one used in the bond, six left as 3 lone pairs. **D = 1, A = 3, min = 1.** Two of the three lone pairs on each F have no H to receive.
3. *NH₃.* Nitrogen has 5 valence electrons: three used in bonds, two left as 1 lone pair. **D = 3, A = 1, min = 1.** Two of the three N–H hydrogens have no lone pair to reach.

| Molecule | Donors D | Acceptors A | Max H-bonds per molecule | Boiling point (°C) |
| --- | --- | --- | --- | --- |
| H₂O | 2 | 2 | **2** | 100 |
| HF | 1 | 3 | 1 | 20 |
| NH₃ | 3 | 1 | 1 | −33 |

**Reading the result.** HF's F–H bond is the *most* polar (ΔEN 1.78 versus 1.24 for O–H), and each F–H···F bond is comparable in strength to a water bond. Yet HF is limited by donors, with only one per molecule, so it forms chains. NH₃ is limited by acceptors. Water is balanced, so up to twice as many bonds are formed per molecule and a three-dimensional network results. The counts are maxima. In real liquids bonds constantly break and re-form, and molecular size and shape also matter (later units).

**Faded Example 2.** Count for methanol, CH₃OH. Step 1 is given.

1. Oxygen is bonded to one C and one H, so it has 2 lone pairs.
2. *You:* count D (only H atoms on N, O, or F count).
3. *You:* count A, and state min(D, A).

> [!question] Faded Example 2: your turn  
> Finish steps 2 and 3 for CH₃OH. Then predict whether its liquid has H-bonds as extensive as water's.

> [!check]- Answer & Why  
> D = **1**, because only the O–H hydrogen counts and the three C–H hydrogens do not. A = **2** (the two lone pairs on O). min(D, A) = **1**. Methanol hydrogen-bonds, but with one bond per molecule it forms chains, not water's fuller network. Its boiling point (65 °C) is far above same-mass nonpolar molecules but below water's.

#### Resolving the opening puzzle: H₂O versus H₂S

| Factor | H₂S | H₂O | Favours |
| --- | --- | --- | --- |
| Dispersion (18 vs 10 electrons) | larger | smaller | H₂S |
| Dipole–dipole | smaller | larger | H₂O (modestly) |
| N/O/F–H donor and acceptor? | no (S–H, ΔEN 0.38; S is large) | **yes** (D = 2, A = 2) | **H₂O** |
| Energy to vaporize 1 mol | about 19 kJ | **40.7 kJ** | H₂O |

The hydrogen bonds supply an attraction that outweighs H₂S's dispersion advantage, so water needs more energy to separate and a higher temperature to boil.

**Group trend in boiling points (°C, approximate):**

| Group 14 |  | Group 15 |  | Group 16 |  | Group 17 |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CH₄ | −162 | NH₃ | **−33** | H₂O | **100** | HF | **20** |
| SiH₄ | −112 | PH₃ | −88 | H₂S | −60 | HCl | −85 |
| GeH₄ | −89 | AsH₃ | −62 | H₂Se | −41 | HBr | −67 |
| SnH₄ | −52 | SbH₃ | −17 | H₂Te | −2 | HI | −35 |

Going down any column, boiling points rise as electron clouds grow (dispersion). Only NH₃, H₂O, and HF break the pattern, and they are the three hydrogen-bonding hydrides. Group 14 (carbon, no N/O/F–H) follows dispersion all the way up.

### Contrasting Cases

| Species | Molar mass (u) | Net dipole? | N/O/F–H donor? | N/O/F lone-pair acceptor? | Strongest attraction | Boiling point (°C) |
| --- | --- | --- | --- | --- | --- | --- |
| Butane, C₄H₁₀ | 58.1 | No | No | No | Dispersion only | −1 |
| Acetone, (CH₃)₂CO | 58.1 | Yes | **No** (all H on C) | Yes (O) | Dipole–dipole | 56 |
| Propan-1-ol, C₃H₇OH | 60.1 | Yes | **Yes** (O–H) | Yes (O) | **Hydrogen bonding** | 97 |
| Dimethyl ether, CH₃OCH₃ | 46.1 | Yes | No | Yes | Dipole–dipole | −24 |
| Ethanol, C₂H₅OH | 46.1 | Yes | **Yes** | Yes | **Hydrogen bonding** | 78 |
| Chloroform, CHCl₃ (**non-example**) | 119.4 | Yes | **No** (C–H) | No (Cl is not an acceptor in this model) | Dipole–dipole | 61 |

**What to notice.**

- Rows 1–3 hold mass nearly constant, so the boiling-point ladder (−1, 56, 97 °C) isolates what each added feature contributes: a permanent dipole, then a donor plus acceptor.
- Rows 4–5 have the *same formula*. Moving one H from carbon to oxygen turns a donor on and adds about 100 °C.
- The **non-example** (chloroform) contains hydrogen and is polar, but its H is on carbon. Containing H, being polar, and having lone pairs are all *insufficient* alone. The N/O/F–H donor is the deciding feature.
- Acetone has a lone-pair acceptor yet no donor, so a molecule needs **both** to hydrogen-bond with its own kind.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In your own words, explain why a hydrogen attached to oxygen attracts a neighbouring molecule's lone pair strongly, but a hydrogen attached to carbon does not. Use the three electrostatic ingredients and Coulomb's law. Then state why the hydrogen bond is much weaker than the O–H covalent bond.

> [!check]- Answer & Why  
> (i) O pulls the one electron off H (ΔEN 1.24 versus 0.35 for C–H), leaving a nearly unshielded proton with concentrated δ⁺. (ii) H is tiny, so the acceptor can approach to a small distance *r*, and force ∝ q₁q₂/r² grows rapidly as *r* shrinks. (iii) The acceptor lone pair on a small N, O, or F is a concentrated δ⁻. C–H fails at (i), because its H stays shielded and weakly charged. The hydrogen bond is weaker than the covalent bond because the covalent bond shares an electron pair between two nuclei at short range (about 96 pm), while the hydrogen bond is only an electrostatic attraction at longer range (about 180 pm) with partial charges, about 20 versus about 460 kJ/mol.

> [!question] 2. Discrimination  
> For each species, state whether its own molecules can hydrogen-bond with each other, and name the strongest attraction between its molecules: **(a)** CH₃NH₂ **(b)** H₂C=O (formaldehyde) **(c)** CHCl₃ **(d)** CF₄

> [!check]- Answer & Why  
> **(a)** Yes. Donors: two N–H (D = 2). Acceptor: N lone pair (A = 1), so min = 1. Hydrogen bonding. **(b)** No. It has O lone pairs but both H are on C (no donor). It is polar (C=O, planar but unlike substituents), so dipole–dipole. **(c)** No. Its H is on C, so no donor, but it is polar (tetrahedral with unlike substituents), so dipole–dipole. **(d)** No. It has F lone pairs but **no H at all**, so no donor. It is tetrahedral with identical C–F dipoles that cancel, so it is nonpolar and has dispersion only. The F in CF₄ shows that having N/O/F is not enough without an H on it.

> [!question] 3. Novel transfer (stoichiometry plus counting)  
> Ammonia is made by N₂ + 3 H₂ → 2 NH₃. **(a)** Verify the equation is balanced. **(b)** From 3.00 g H₂ with excess N₂, calculate the mass of NH₃ formed. Show the chain mass H₂ → mol H₂ → mol NH₃ → mass NH₃. **(c)** How many N–H hydrogens (potential donors) and how many N lone pairs (potential acceptors) are in that NH₃? Which supply limits the number of hydrogen bonds? Use M(H) = 1.008 and M(N) = 14.007 g/mol.

> [!check]- Answer & Why  
> **(a)** N: 2 = 2. H: 3 × 2 = 6 = 2 × 3. ✓ Balanced.  
> **(b)** M(H₂) = 2.016 g/mol; M(NH₃) = 14.007 + 3(1.008) = 17.031 g/mol.  
> mol H₂ = 3.00 g ÷ 2.016 g/mol = 1.4881 mol.  
> mol NH₃ = 1.4881 mol H₂ × (2 mol NH₃ / 3 mol H₂) = 0.99206 mol. *The coefficients are mole ratios, not mass ratios, so the conversion goes through moles.*  
> mass NH₃ = 0.99206 mol × 17.031 g/mol = 16.896 g → **16.9 g** (rounded once, to 3 significant figures).  
> *Check:* N₂ needed = 1.4881 ÷ 3 = 0.49603 mol × 28.014 = 13.9 g, and 3.00 g + 13.9 g = 16.9 g. ✓ Mass is conserved.  
> **(c)** Molecules = 0.99206 × 6.022 × 10²³ = 5.97 × 10²³. Donor hydrogens = 3 × 5.97 × 10²³ = **1.79 × 10²⁴**. Lone pairs = **5.97 × 10²³**. The lone pairs are the scarcer supply, so they limit the network to at most about one hydrogen bond per molecule (min(D, A) = 1). About two-thirds of the N–H hydrogens have no lone pair to reach, which is why NH₃ boils (−33 °C) so far below water.

> [!question] 4. Spiral link (dispersion, ch08.it01)  
> Using the hydride table, explain why boiling points rise smoothly from CH₄ to SnH₄. Then say what a dispersion-only trend would predict for NH₃ relative to PH₃ (−88 °C), and what the actual value tells you.

> [!check]- Answer & Why  
> From CH₄ to SnH₄ the electron count and cloud size grow, so polarizability and dispersion grow. None of these molecules has a permanent dipole or an N/O/F–H, so dispersion is the only trend-setting force. Extending that trend upward, NH₃ (the smallest, fewest electrons) should boil *below* PH₃, at less than −88 °C. The actual −33 °C is more than 55 °C higher, which measures the extra attraction from hydrogen bonding.

> [!question] 5. Spiral link (bond polarity, ch07.it01)  
> Rank the bonds C–H, N–H, O–H, and F–H by electronegativity difference (C 2.55, N 3.04, O 3.44, F 3.98, H 2.20). Which leaves H most exposed? Does any of them make HF a pair of separate ions in liquid HF?

> [!check]- Answer & Why  
> ΔEN: C–H 0.35 < N–H 0.84 < O–H 1.24 < F–H 1.78. F–H leaves H the most exposed. Even 1.78 is a **polar covalent** bond, not a full electron transfer. HF is still a molecule with a shared pair and partial charges, and the hydrogen bond is an attraction *between* such molecules. Only the nonpolar-to-polar-to-ionic continuum's far end, with much larger differences, gives separate ions.

### Retention Anchors

**Lean primitives**

- **Dipole–dipole attraction:** a permanent net dipole (δ⁺ and δ⁻ ends) lines up unlike ends near each other, lowering potential energy on average. Needs a net dipole; short range.
- **Hydrogen bond:** donor (H on **N, O, or F**) plus acceptor (**lone pair on N, O, or F** of a neighbour). Strength roughly 10–25 kJ/mol versus about 460 kJ/mol for O–H.
- **Counting:** each bond uses one donor H and one lone pair, so the maximum is min(D, A) per molecule. H₂O: 2, 2 → **2**. HF: 1, 3 → 1. NH₃: 3, 1 → 1.

**Causal edges**

- High ΔEN on a small atom → H nearly bare → strong δ⁺, plus a concentrated lone pair → small *r* → large q₁q₂/r² → hydrogen bond.
- Stronger intermolecular attraction → more energy to separate molecules → higher boiling point.
- Water outdoes HF because water's supply of donors and acceptors is balanced (2, 2), while HF wastes two of its three lone pairs.
- Dispersion still acts in every molecule, but N/O/F–H hydrides add a large extra term that breaks the size trend.

**Refuted misconceptions**

- ✗ "A hydrogen bond is a covalent bond to H." ✓ It is an *intermolecular* electrostatic attraction, about 20 times weaker, with O–H bonds staying intact when water boils (40.7 kJ versus about 926 kJ per mole).
- ✗ "Any molecule with H can hydrogen-bond." ✓ The H must sit on **N, O, or F**. C–H and S–H never qualify (CH₄: −162 °C; H₂S: −60 °C), and a molecule needs both a donor and an acceptor.

**Boundary conditions**

- Hydrogen bonds are far weaker than covalent bonds, and in a liquid they constantly break and re-form.
- The donor–acceptor count is a *maximum*; molecular size and shape also affect attraction (developed in later units).
- Only N, O, and F qualify in this model, because the atom must be both highly electronegative and small. Cl is similar in electronegativity but too large.

**Next:** ch08.it03 adds one more type of attraction and shows how to compare all the forces to predict properties.

## Ion–Dipole Forces, Ranking Intermolecular Forces, and Predicting Properties

## Ion–Dipole Forces, Ranking Intermolecular Forces, and Predicting Properties

### Advance Organizer

**Goal.** By the end you will be able to take a formula you have never seen, list *every* attraction between its molecules, rank its boiling point against others, and decide whether it dissolves in water or in hexane (C₆H₁₄, a nonpolar liquid fuel component), with a reason for each call.

**What you already have (one-line refreshers).**

- *Dipole–dipole and hydrogen bonding (ch08.it02):* a molecule with a net dipole has a δ⁺ end and a δ⁻ end that attract neighbours, and an H bonded to N, O, or F can line up with a lone pair on a neighbouring N, O, or F for an extra-strong attraction.
- *Ionic formulas and lattice energy (ch06.it03):* an ionic solid is a lattice of alternating ions, and the energy holding it together scales with $q_1 q_2 / r$, so higher charges and smaller ions hold tighter.
- *London dispersion (ch08.it01):* every molecule has fleeting dipoles that grow with the size of the electron cloud, so more electrons and more contact area mean stronger dispersion.

**New in this unit (three ideas):** (1) *ion–dipole attraction*, the force that lets water pull a crystal apart; (2) a *five-question ladder* for listing forces; (3) turning that list into *boiling-point and solubility* predictions.

**When it applies:** molecular substances and ionic solids in common liquids. Boundaries come later in the unit.

> [!question] Entry Prediction  
> Two puzzles, using only what you know so far.  
> (a) Chloromethane, CH₃Cl, is polar and has a molar mass of 50.5 g/mol. Hexane, C₆H₁₄, is nonpolar and has a molar mass of 86.2 g/mol. Which boils at the higher temperature?  
> (b) Table salt dissolves in water, but not in hexane. Hexane molecules have dispersion forces. Why can't those forces pull the salt crystal apart?

> [!check]- Answer & Why  
> (a) **Hexane boils higher** (69 °C versus −24 °C for CH₃Cl). "Polar boils higher" is a tempting rule, but it fails here. Hexane has 50 electrons against 26 in CH₃Cl, and it is a long chain with a lot of contact area, so its dispersion attraction outweighs the modest dipole–dipole attraction in CH₃Cl.  
> (b) Dissolving means pulling ions out of a lattice held by full ±1 charges. Hexane has no charged or partly charged ends to cling to the ions, so nothing repays the energy cost of separating them. Water does have such ends, which the next section develops.

### Conceptual Why + Worked Example

#### Why boiling point and solubility track attractions

Boiling means molecules leave their neighbours and become separate gas molecules. Each molecule sits in an energy well (recall the energy-versus-separation curve), and stronger attraction means a deeper well. A deeper well needs more thermal energy to escape, so the boiling point is higher. Dissolving is a swap: attractions among solute particles and among solvent particles (the *solute* is what dissolves; the *solvent* is the liquid doing the dissolving) are traded for attractions *between* solute and solvent. If the new attractions pay back about what was lost, the substance dissolves.

#### Ion–dipole: the new force

An **ion–dipole attraction** is the pull between an ion and the oppositely charged end of a polar molecule. Coulomb's law says force grows with the product of the charges. The ion carries a full charge, while the end of a polar molecule carries only a *fraction* of one electron's charge. Illustrative numbers (not measurements): if a water oxygen carries −0.4 and the ion is +1, the product is 0.4; two water ends attracting each other give 0.4 × 0.4 = 0.16. Ion–dipole is therefore stronger than dipole–dipole, by a factor of about 2.5 in this illustration. Surrounding an ion with water molecules is called **hydration**.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 270" role="img" aria-label="(svg_diagram) Water molecules orient their oxygen ends toward Na+ and their hydrogen ends toward Cl-">  
<title>(svg_diagram) Water orientation around Na⁺ (O end inward) and Cl⁻ (H end inward)</title>  
<g stroke="currentColor" stroke-width="1.5" font-family="sans-serif" font-size="13" fill="currentColor">  
<circle cx="160" cy="125" r="22" fill="rgba(80,120,220,0.25)" /><text x="160" y="130" text-anchor="middle" stroke="none">Na⁺</text>  
<circle cx="160" cy="55" r="13" fill="rgba(220,60,60,0.3)" /><circle cx="146" cy="32" r="6" fill="rgba(150,150,150,0.3)" /><circle cx="174" cy="32" r="6" fill="rgba(150,150,150,0.3)" />  
<circle cx="160" cy="195" r="13" fill="rgba(220,60,60,0.3)" /><circle cx="146" cy="218" r="6" fill="rgba(150,150,150,0.3)" /><circle cx="174" cy="218" r="6" fill="rgba(150,150,150,0.3)" />  
<circle cx="90" cy="125" r="13" fill="rgba(220,60,60,0.3)" /><circle cx="67" cy="111" r="6" fill="rgba(150,150,150,0.3)" /><circle cx="67" cy="139" r="6" fill="rgba(150,150,150,0.3)" />  
<circle cx="230" cy="125" r="13" fill="rgba(220,60,60,0.3)" /><circle cx="253" cy="111" r="6" fill="rgba(150,150,150,0.3)" /><circle cx="253" cy="139" r="6" fill="rgba(150,150,150,0.3)" />  
<circle cx="480" cy="125" r="28" fill="rgba(80,180,120,0.25)" /><text x="480" y="130" text-anchor="middle" stroke="none">Cl⁻</text>  
<circle cx="480" cy="50" r="13" fill="rgba(220,60,60,0.3)" /><circle cx="468" cy="77" r="6" fill="rgba(150,150,150,0.3)" /><circle cx="492" cy="77" r="6" fill="rgba(150,150,150,0.3)" />  
<circle cx="480" cy="200" r="13" fill="rgba(220,60,60,0.3)" /><circle cx="468" cy="173" r="6" fill="rgba(150,150,150,0.3)" /><circle cx="492" cy="173" r="6" fill="rgba(150,150,150,0.3)" />  
<circle cx="405" cy="125" r="13" fill="rgba(220,60,60,0.3)" /><circle cx="431" cy="113" r="6" fill="rgba(150,150,150,0.3)" /><circle cx="431" cy="137" r="6" fill="rgba(150,150,150,0.3)" />  
<circle cx="555" cy="125" r="13" fill="rgba(220,60,60,0.3)" /><circle cx="529" cy="113" r="6" fill="rgba(150,150,150,0.3)" /><circle cx="529" cy="137" r="6" fill="rgba(150,150,150,0.3)" />  
<text x="160" y="252" text-anchor="middle" stroke="none">O end (δ⁻, red) faces the cation</text>  
<text x="480" y="252" text-anchor="middle" stroke="none">H ends (δ⁺, grey) face the anion</text>  
</g>  
</svg>

#### Worked Example 1: Why NaCl dissolves in water but not in hexane

**Step 1. Write the change and check it.** NaCl(s) → Na⁺(aq) + Cl⁻(aq). Recount: 1 Na and 1 Cl on each side; net charge 0 = (+1) + (−1). *Rationale:* dissolving rearranges attractions, but atoms and charge are conserved.

**Step 2. Cost: pull the lattice apart.** Lattice energy of NaCl is about +787 kJ/mol (approximate textbook value; the scale follows $q_1q_2/r$ from ch06.it03).

**Step 3. Payback in water.** Ion–dipole attractions from hydration return about −783 kJ/mol for the pair of ions (approximate). Net: 787 − 783 ≈ +4 kJ/mol, nearly a wash. Since cost and payback nearly cancel, dissolving happens (the spreading-out of ions among many water molecules also favours it; we do not quantify that here).

**Step 4. Payback in hexane.** Hexane offers only dispersion, which is far weaker than ion–dipole, so the payback is a small fraction of 787 kJ/mol. The crystal stays intact.

**Step 5. Scale it by hand.** Take 5.00 g NaCl. Molar mass: 22.99 + 35.45 = 58.44 g/mol.

$$
5.00\ \text{g}\times\frac{1\ \text{mol}}{58.44\ \text{g}}=0.0856\ \text{mol NaCl}
$$

Each formula unit gives 2 ions (an exact count):

$$
0.0856\ \text{mol}\times 2 = 0.171\ \text{mol ions},\qquad 0.171\times6.022\times10^{23}=1.03\times10^{23}\ \text{ions}
$$

Cost to separate: $0.0856 \times 787 = 67.4$ kJ, and hydration returns about $0.0856\times 783 = 67.0$ kJ. *Sanity check:* 5 g is under a tenth of a mole, so under about 10²³ formula units × 2 is plausible.

### The Five-Question Ladder

Each question *adds* a force to your list. You never stop early, because dispersion is always present.

```mermaid
flowchart TD
  Q1["Q1 Ions present? If yes, add ion-dipole with polar solvents"] --> Q2["Q2 Net dipole? Draw shape, add bond dipoles. If yes, add dipole-dipole"]
  Q2 --> Q3["Q3 H on N, O or F, plus a lone pair on N, O or F nearby? If yes, add hydrogen bonding"]
  Q3 --> Q4["Q4 Size: count electrons. More electrons, stronger dispersion"]
  Q4 --> Q5["Q5 Shape: long chain has more contact than compact"]
  Q5 --> R["Rank: compare strongest type, but check for a large size gap"]
```

**Ranking rule of thumb** (a heuristic, not a law): for similar size, order is hydrogen bonding > dipole–dipole > dispersion only. If one molecule has roughly 1.5 to 2 times the electrons of the other, dispersion can override the type.

**Solubility rule ("like dissolves like"):** a substance dissolves when the new attractions with the solvent roughly match the ones given up. Polar and ionic solutes suit water; nonpolar solutes suit hexane.

#### Worked Example 2: Rank propane, dimethyl ether, and ethanol

|  | Propane CH₃CH₂CH₃ | Dimethyl ether CH₃OCH₃ | Ethanol CH₃CH₂OH |
| --- | --- | --- | --- |
| Q1 Ions? | no | no | no |
| Q2 Net dipole? | C–H bonds nearly nonpolar → essentially none | O has 2 bonds + 2 lone pairs → bent; C–O dipoles don't cancel → **yes** | bent at O → **yes** |
| Q3 H on N/O/F? | no | no (H only on C) | **O–H plus O lone pairs → yes** |
| Q4 Electrons | 3(6)+8 = 26 | 2(6)+6+8 = 26 | 2(6)+6+8 = 26 |
| Forces | dispersion | dispersion + dipole–dipole | dispersion + dipole–dipole + H bonding |

**Rationale.** All three have 26 electrons and similar shapes, so dispersion is about equal and the *type* decides. Predicted order: propane < dimethyl ether < ethanol. Measured: −42 °C, −24 °C, 78 °C. ✔

**Solubility in water.** Ethanol can donate and accept hydrogen bonds with water and mixes in any proportion. Dimethyl ether cannot donate (no O–H) but its O lone pairs accept H bonds from water, so it is moderately soluble. Propane has nothing to pair with water and is only slightly soluble.

### Faded Example

Rank butane (C₄H₁₀), acetone ((CH₃)₂C=O), and propan-1-ol (CH₃CH₂CH₂OH) by boiling point, and decide each one's solubility in water. Butane is done for you.

> [!question] Fill in the blanks  
> **Butane:** no ions; C–H bonds, no net dipole; no N/O/F–H; electrons = 4(6)+10 = 34; forces: dispersion only.  
> **Acetone:** Q1: ___. Q2: the carbon of C=O has 3 domains, so its shape is ___; does the dipole cancel? ___. Q3: any H on O? ___. Q4: electrons = ___. Forces: ___.  
> **Propan-1-ol:** Q3: ___. Q4: electrons = ___. Forces: ___.  
> **Rank (lowest to highest bp):** ___. **Water solubility** of each: ___.

> [!check]- Answer & Why  
> **Acetone:** no ions; trigonal planar around the carbonyl carbon; the C=O dipole is large and the two CH₃ groups do not cancel it, so net dipole *yes*; no O–H, so no hydrogen bonding in the pure liquid; electrons = 3(6)+6+8 = 32; forces: dispersion + dipole–dipole.  
> **Propan-1-ol:** O–H with O lone pairs → hydrogen bonding; electrons = 3(6)+8+8 = 34; forces: dispersion + dipole–dipole + H bonding.  
> **Rank:** butane (−0.5 °C) < acetone (56 °C) < propan-1-ol (97 °C). Electron counts are within about 6%, so the force *type* decides, as in Example 2.  
> **Water:** butane is nearly insoluble (nothing to pair with water). Acetone is miscible because its O lone pairs accept hydrogen bonds from water. Propan-1-ol is miscible because its O–H both donates and accepts.

### Boundary Conditions & Failure Modes

1. **Size can beat polarity (refutes "polar always boils higher").** CCl₄ is nonpolar (tetrahedral, four equal C–Cl dipoles cancel) with 74 electrons and boils at 77 °C. CHCl₃ is polar (the H breaks the symmetry) with 58 electrons and boils at 61 °C. The nonpolar molecule wins because it has more electrons.
2. **Not every ionic solid dissolves (refutes "ionic compounds are always water-soluble").** NaCl dissolves to about 360 g/L. AgCl dissolves to only about 2 mg/L, and CaCO₃ to well under 0.1 g/L. In CaCO₃ the 2+ and 2− charges roughly quadruple the $q_1q_2$ term in lattice energy compared with 1+ and 1−, so the lattice cost is huge and hydration does not fully repay it. This procedure shows you *what competes*, but the final verdict for borderline salts needs measured data or a solubility table.
3. **Large nonpolar parts reduce water solubility.** Ethanol mixes with water; a long-chain alcohol such as 1-octanol (eight carbons) is only slightly soluble, because the long chain disrupts water's hydrogen bonds without repayment.
4. **Network solids and metals are not covered.** Diamond and SiO₂ are held by covalent bonds throughout, and metals by metallic bonding. Neither has "molecules" for this ladder to rank.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> Using the five-question ladder, for each of ethane (CH₃CH₃), fluoromethane (CH₃F), methylamine (CH₃NH₂), and methanol (CH₃OH): (i) list every intermolecular force; (ii) rank the boiling points from lowest to highest; (iii) say whether each should dissolve well in water. Write your electron counts.

> [!check]- Answer & Why  
> **Electrons:** ethane 2(6)+6 = 18; CH₃F 6+3+9 = 18; CH₃NH₂ 6+7+5 = 18; CH₃OH 6+8+4+... = 6+8+4 = 18. Counting H: CH₃NH₂ has 5 H, CH₃OH has 4 H, CH₃F has 3 H, ethane has 6 H; each totals 18 electrons, so dispersion is about equal and *type* decides.  
> **Forces:** ethane: dispersion only. CH₃F: dispersion + dipole–dipole (polar C–F, but its H's are on carbon, so no hydrogen bonding). CH₃NH₂: dispersion + dipole–dipole + H bonding (N–H with an N lone pair). CH₃OH: all three, and the O–H bond is more polar than N–H.  
> **Rank:** ethane (−89 °C) < CH₃F (−78 °C) < CH₃NH₂ (−6 °C) < CH₃OH (65 °C). The ethane/CH₃F gap is small because only a modest dipole is added.  
> **Water:** ethane is only slightly soluble. CH₃F is slightly to moderately soluble (its F can accept H bonds, but it cannot donate). Methylamine and methanol are very soluble, since both donate and accept H bonds with water.

> [!question] Transfer  
> (a) Iodine, I₂, is nonpolar with 106 electrons and is a solid at room temperature, while Cl₂ (34 electrons) is a gas. Which force explains this, and would you expect I₂ to dissolve better in water or in hexane? (b) A student predicts that NaCl will dissolve in CCl₄ "because CCl₄ has polar C–Cl bonds." Is the reasoning sound?

> [!check]- Answer & Why  
> (a) Dispersion. I₂ has roughly three times the electrons of Cl₂, hence a much more polarizable cloud and stronger attraction, which keeps it solid. Being nonpolar, I₂ replaces its dispersion attractions with similar dispersion attractions in hexane, so it dissolves far better there than in water, where it would have to break water's hydrogen bonds for little gain.  
> (b) No. Each C–Cl bond is polar, but the tetrahedral shape makes the four dipoles cancel, so the molecule has no net dipole and no δ⁻/δ⁺ ends to hydrate ions. CCl₄ offers essentially only dispersion, so NaCl stays undissolved. Bond polarity does not equal molecular polarity.

### Retention Anchors

| Trigger | Action |
| --- | --- |
| Ions in the formula | Add ion–dipole (with polar solvents); expect very high melting point as a solid |
| Bonds to different elements | Draw the 3D shape before calling the molecule polar |
| H directly on N, O, or F | Add hydrogen bonding (needs an N/O/F lone pair nearby) |
| Electron counts differ by more than about 1.5× | Let dispersion dominate the ranking |

**Invariants.** Boiling point rises with total attraction among neighbours; dissolving trades old attractions for new ones; dispersion acts between *all* molecules.

**Error traps.**

- Declaring a molecule polar from bond polarity alone (CCl₄, CO₂ are nonpolar).
- Ranking by "polar versus nonpolar" without comparing electron counts.
- Assuming every ionic compound dissolves (AgCl, CaCO₃).
- Calling an H on carbon a hydrogen-bond donor.
- Forgetting that each formula unit gives more than one ion when converting moles to particles.

## Capstone: From an Unseen Formula or Reaction to Structure and Yield

## Capstone: From an Unseen Formula or Reaction to Structure and Yield

### Advance Organizer

**Where you are:** This is the last unit of the course. Everything so far has been one of two toolkits:

- **Structure toolkit:** valence electrons → Lewis structure → shape → polarity → intermolecular forces.
- **Quantity toolkit:** atom tally → molar mass → mole ratios → limiting reagent → yield.

**The problem this unit solves:** Real questions use both toolkits at once. For example: *"I mix 10.0 g of ammonia with 20.0 g of fluorine. What forms, what are those substances like, and how much should I get?"* Here you answer that kind of question from the formulas alone, unaided.

**Two refreshers you need first (one sentence each):**

- *Forces (ch08.it03):* Dispersion acts between all molecules, dipole–dipole adds to it for polar molecules, and hydrogen bonding (an H on N, O, or F attracted to a lone pair on a nearby N, O, or F) is stronger still. Ion–dipole attraction is what dissolves ionic solids in polar solvents.
- *Yield (ch03.it05):* Percent yield is actual ÷ theoretical × 100, and it falls below 100% because of incomplete reaction, side reactions, and losses.

**Earlier units this one reuses:** the closed-system mass ledger (ch01.it01), formula → composition (ch02.it04), the Lewis procedure (ch06.it05), polarity by symmetry (ch07.it05), and mole ratios (ch03.it03).

**Three new ideas (all about how the pieces connect):**

1. One end-to-end workflow from formula to yield.
2. A self-audit built on conservation of atoms, charge, and mass.
3. Flagging species and reactions that fall outside the model, instead of forcing an answer.

**Defaults used here:** Atomic masses (g/mol) are H 1.008, C 12.01, N 14.01, F 19.00, Cl 35.45, Xe 131.3. Carry extra digits and round once, at the end.

---

> [!question] Entry Prediction  
> Ammonia (NH₃, molar mass 17.03 g/mol) and nitrogen trifluoride (NF₃, molar mass 71.01 g/mol) have the same basic shape: a pyramid with a lone pair on the nitrogen. Predict which has the higher boiling point, and name the one intermolecular force that decides it.

> [!check]- Answer & Why  
> **NH₃ boils higher** (about −33 °C, versus about −129 °C for NF₃), even though NF₃ is more than four times heavier. NH₃ has N–H bonds and a lone pair on N, so its molecules hydrogen-bond to each other. NF₃ has no H atom, so it cannot hydrogen-bond. Its dipole is also small (the reason is in Part A below), so it has only weak dipole–dipole attraction plus dispersion. Mass raises dispersion but does not automatically win. Getting this right requires the structure toolkit (shape, polarity, forces). Mass requires the quantity toolkit. The two toolkits meet in one formula.

---

### Concrete-to-Abstract Model

**The grounded case.** Ammonia and fluorine react to make nitrogen trifluoride (a gas) and ammonium fluoride (a solid):

$$
\text{NH}_3(g) + \text{F}_2(g) \rightarrow \text{NF}_3(g) + \text{NH}_4\text{F}(s)\quad\text{(coefficients to be found)}
$$

Treat it as unseen: you are given only the formulas and the reagent masses.

**The structure of the workflow.** In the diagram, the formula is the single source for both branches. Dashed lines show where the audit checks your work.

```mermaid
flowchart TD
  F["Formula and atom tally"] --> V["Valence electrons → Lewis structure"]
  F --> MM["Molar mass"]
  F --> BAL["Balanced equation: atoms and charge conserved"]
  V --> G["Electron domains → molecular geometry"]
  G --> P["Bond dipoles plus symmetry → polarity"]
  P --> IMF["Force ranking → state, boiling point, solubility"]
  MM --> STO["Moles → limiting reagent → theoretical yield"]
  BAL --> STO
  STO --> PY["Percent yield"]
  AUD["Audit: atoms, charge, mass"] -.-> V
  AUD -.-> BAL
  AUD -.-> STO
```

**The invariant (true for every problem in this unit):**

1. Everything is read from the formula. The same atom tally gives you the molar mass (quantity branch) and the valence-electron count (structure branch).
2. Nothing is finished until it passes three audits:
   - atoms in = atoms out;
   - net charge in = net charge out;
   - mass consumed = mass produced, with no reactant consumed in more than the amount supplied.

**Boundary conditions.** The toolkit has limits. A good chemist says so instead of forcing a number.

| Situation | Inside the toolkit? | What to do |
| --- | --- | --- |
| Main-group molecules and ions (NH₃, XeF₄, NH₄⁺) | Yes | Full workflow |
| Simple ionic compounds (NH₄F, CaCl₂) | Yes | Charge neutrality, formula unit, lattice and ion–dipole ideas |
| Transition-metal complexes, e.g. [Fe(CN)₆]³⁻ | **Flag** | Atom and charge tally still work; the shape rules do not |
| Redox equations that need electron bookkeeping | **Flag** | Run the atom and charge audit to detect imbalance; do not force a fix |
| Aqueous equilibria (pH, how much dissolves) | **Flag** | The toolkit assumes reactions go to completion |
| Network solids (SiO₂), three-center bonds (B₂H₆) | **Flag** | Atom tally and molar mass still work |
| Whether the reaction actually occurs, how fast, what catalyst | **Flag** | Rates and conditions are outside the model; you take the reaction as written |

---

### Worked → Faded Practice + Misconception Repair

#### Worked Example, Part A: Structure of Every Species

**Step A1: valence electrons.** Count the outer-shell electrons of each atom, because those are the ones that bond. N has 5 (2s²2p³), H has 1, and F has 7 (2s²2p⁵).

**Step A2: Lewis structure, domains, shape.** Follow the procedure from ch06: total electrons, skeleton, lone pairs, formal charge. Then count electron domains (each bonding region or lone pair is one domain). Domains spread out to maximize separation, and lone pairs take more room than bonding pairs.

| Species | Valence e⁻ | Bonds and lone pairs | Domains (AXE) | Shape | Polarity | Strongest force |
| --- | --- | --- | --- | --- | --- | --- |
| NH₃ | 5 + 3 = 8 | N–3H; 1 lone pair on N | 4 (AX₃E) | Trigonal pyramidal (about 107°) | Polar | Hydrogen bonding |
| F₂ | 7 + 7 = 14 | F–F; 3 lone pairs on each F | Diatomic | Linear | Nonpolar | Dispersion |
| NF₃ | 5 + 21 = 26 | N–3F; 1 lone pair on N, 3 on each F | 4 (AX₃E) | Trigonal pyramidal (about 102°) | Weakly polar | Dispersion plus weak dipole–dipole |
| NH₄⁺ (in NH₄F) | 5 + 4 − 1 = 8 | N–4H; no lone pair | 4 (AX₄) | Tetrahedral | Ion | Ionic bonding to F⁻ |
| F⁻ (in NH₄F) | 7 + 1 = 8 | 4 lone pairs | Single ion | None | Ion | Ionic bonding to NH₄⁺ |

**Step A3: why the polarities come out this way.** Electronegativity is the pull on shared electrons, and it scales as Zeff / r². N and F are both in shell n = 2, so their outer electrons sit at similar distances. F has two more protons, and the two 1s core electrons shield both atoms about equally. A crude estimate (Zeff ≈ Z − core electrons) gives roughly 5 for N and 7 for F. This estimate ignores the weaker shielding among same-shell electrons, but it captures the direction: F pulls harder, and its smaller radius makes the pull harder still. The usual relative scale puts F at 3.98, N at 3.04, and H at 2.20. So the N–H bond dipoles point *toward* N, and the N–F bond dipoles point *away from* N, toward F.

(svg_diagram)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 860 300" width="100%" role="img" aria-label="(svg_diagram) Dipole directions in NH3 and NF3">  
<title>(svg_diagram) Dipole directions in NH3 versus NF3</title>  
<g fill="none" stroke="currentColor" stroke-width="1.5" font-family="sans-serif">  
<text x="170" y="24" text-anchor="middle" fill="currentColor" stroke="none" font-size="16">NH₃</text>  
<ellipse cx="170" cy="66" rx="22" ry="14" />  
<line x1="161" y1="121" x2="107" y2="190" />  
<line x1="179" y1="121" x2="233" y2="190" />  
<circle cx="170" cy="110" r="14" />  
<text x="170" y="115" text-anchor="middle" fill="currentColor" stroke="none" font-size="14">N</text>  
<circle cx="100" cy="200" r="11" />  
<text x="100" y="205" text-anchor="middle" fill="currentColor" stroke="none" font-size="13">H</text>  
<circle cx="240" cy="200" r="11" />  
<text x="240" y="205" text-anchor="middle" fill="currentColor" stroke="none" font-size="13">H</text>  
<line x1="118" y1="176" x2="146" y2="141" stroke-width="3" marker-end="url(#ah)" />  
<line x1="222" y1="176" x2="194" y2="141" stroke-width="3" marker-end="url(#ah)" />  
<line x1="330" y1="190" x2="330" y2="90" stroke-width="3" marker-end="url(#ah)" />  
<text x="330" y="212" text-anchor="middle" fill="currentColor" stroke="none" font-size="12">all contributions point up:</text>  
<text x="330" y="228" text-anchor="middle" fill="currentColor" stroke="none" font-size="12">they add, large net dipole</text>  
<text x="600" y="24" text-anchor="middle" fill="currentColor" stroke="none" font-size="16">NF₃</text>  
<ellipse cx="600" cy="66" rx="22" ry="14" />  
<line x1="591" y1="121" x2="537" y2="190" />  
<line x1="609" y1="121" x2="663" y2="190" />  
<circle cx="600" cy="110" r="14" />  
<text x="600" y="115" text-anchor="middle" fill="currentColor" stroke="none" font-size="14">N</text>  
<circle cx="530" cy="200" r="11" />  
<text x="530" y="205" text-anchor="middle" fill="currentColor" stroke="none" font-size="13">F</text>  
<circle cx="670" cy="200" r="11" />  
<text x="670" y="205" text-anchor="middle" fill="currentColor" stroke="none" font-size="13">F</text>  
<line x1="582" y1="134" x2="554" y2="169" stroke-width="3" marker-end="url(#ah)" />  
<line x1="618" y1="134" x2="646" y2="169" stroke-width="3" marker-end="url(#ah)" />  
<line x1="740" y1="100" x2="740" y2="170" stroke-width="3" marker-end="url(#ah)" />  
<text x="740" y="192" text-anchor="middle" fill="currentColor" stroke="none" font-size="12">bond dipoles</text>  
<line x1="815" y1="170" x2="815" y2="100" stroke-width="3" marker-end="url(#ah)" />  
<text x="815" y="192" text-anchor="middle" fill="currentColor" stroke="none" font-size="12">lone pair</text>  
<text x="780" y="228" text-anchor="middle" fill="currentColor" stroke="none" font-size="12">opposed: largely cancel, small net</text>  
</g>  
<text x="430" y="275" text-anchor="middle" fill="currentColor" font-family="sans-serif" font-size="12">Arrows point toward the δ⁻ end. Third bond in each molecule omitted for clarity.</text>  
</svg>

In NH₃ the bond dipoles and the lone pair point the same way, so they add. In NF₃ they oppose, so they largely cancel. Measured dipole moments (in debye, D, a unit of molecular dipole size) are about 1.47 D for NH₃ and about 0.23 D for NF₃. That explains the entry prediction.

**Step A4: the ionic product.** F⁻ has 9 protons and 10 electrons (2s²2p⁶, the same configuration as the nearest noble gas, neon), so its charge is −1. In NH₄⁺, the formal charge on N is 5 − 0 − 4 = +1. Charge neutrality at 1:1 gives the formula unit NH₄F. Inside the ion the bonds are covalent. Between ions, the bonding is ionic, in an extended lattice. Solid NH₄F is not made of separate NH₄F molecules. If you dissolved it in water, ion–dipole attraction would pull the ions apart.

> [!question] Checkpoint A  
> N, O, and F are the three atoms that enable hydrogen bonding, and NF₃ contains both N and F. Why doesn't NF₃ hydrogen-bond?

> [!check]- Answer & Why  
> Hydrogen bonding requires an **H atom bonded to N, O, or F** (the donor) and a lone pair on a nearby N, O, or F (the acceptor). NF₃ has acceptors (lone pairs on N and F) but no H, so it has no donor. NH₃ has both, which is why it hydrogen-bonds. Counting donors and acceptors, rather than checking whether N, O, or F appears in the formula, is what keeps this prediction correct.

---

#### Worked Example, Part B: Balance, Limiting Reagent, Yield

**Problem:** 10.0 g NH₃ is mixed with 20.0 g F₂. The collected NF₃ weighs 8.1 g. Find the limiting reagent, the theoretical yield of NF₃, the leftover excess, and the percent yield.

**Step B1: balance by unknown coefficients.** Write $a\,\text{NH}_3 + b\,\text{F}_2 \rightarrow c\,\text{NF}_3 + d\,\text{NH}_4\text{F}$. Each element gives one equation (atoms left = atoms right):

$$
\text{N: } a = c + d \qquad \text{H: } 3a = 4d \qquad \text{F: } 2b = 3c + d
$$

Anchor $c = 1$. Then $a = 1 + d$, so $3(1 + d) = 4d$, which gives $d = 3$ and $a = 4$. Then $2b = 3 + 3 = 6$, so $b = 3$. All are whole numbers, so no clearing of fractions is needed:

$$
4\,\text{NH}_3 + 3\,\text{F}_2 \rightarrow \text{NF}_3 + 3\,\text{NH}_4\text{F}
$$

**Verify by recounting:**

| Element | Left | Right |
| --- | --- | --- |
| N | 4 | 1 + 3 = 4 |
| H | 4 × 3 = 12 | 3 × 4 = 12 |
| F | 3 × 2 = 6 | 3 + 3 = 6 |
| Net charge | 0 | 0 (each NH₄F is +1 and −1) |

**Step B2: molar masses from the atom tally.**

- NH₃: 14.01 + 3(1.008) = 17.03 g/mol
- F₂: 2(19.00) = 38.00 g/mol (the entity is a *molecule* of two atoms, not one atom)
- NF₃: 14.01 + 3(19.00) = 71.01 g/mol
- NH₄F: 14.01 + 4(1.008) + 19.00 = 37.04 g/mol

**Step B3: grams to moles.**

$$
n_{\text{NH}_3} = 10.0\ \text{g}\times\frac{1\ \text{mol}}{17.03\ \text{g}} = 0.5872\ \text{mol}\qquad n_{\text{F}_2} = 20.0\ \text{g}\times\frac{1\ \text{mol}}{38.00\ \text{g}} = 0.5263\ \text{mol}
$$

Magnitude check: 10 is a little over half of 17, and 20 is a little over half of 38. ✓

**Step B4: limiting reagent.** Coefficients are *mole* ratios. One "batch" of the reaction uses 4 NH₃ and 3 F₂, so divide each amount by its coefficient:

- NH₃: 0.5872 ÷ 4 = 0.1468 batches
- F₂: 0.5263 ÷ 3 = 0.1754 batches

NH₃ supports fewer batches, so **NH₃ is limiting**. Why: after 0.1468 batches the NH₃ is gone, and the reaction stops.

**Step B5: theoretical yield (the four-step bridge: mass A → mol A → mol B → mass B).**

$$
10.0\ \text{g NH}_3\times\frac{1\ \text{mol NH}_3}{17.03\ \text{g NH}_3}\times\frac{1\ \text{mol NF}_3}{4\ \text{mol NH}_3}\times\frac{71.01\ \text{g NF}_3}{1\ \text{mol NF}_3} = 10.4\ \text{g NF}_3
$$

Cross-check from the other reagent: $0.5263 \times \tfrac{1}{3} \times 71.01 = 12.5\ \text{g}$. The limiting reagent gives the *smaller* theoretical yield, so 10.4 g stands.

**Step B6: percent yield.**

$$
\frac{8.1\ \text{g}}{10.424\ \text{g}}\times 100 = 78\%
$$

Two significant figures, because the 8.1 g is the least precise input.

**Step B7: audit.**

- NH₃ consumed: all 10.0 g (it is limiting).
- F₂ consumed: $0.5872\times\tfrac{3}{4} = 0.4404$ mol × 38.00 = 16.7 g. Excess F₂ remaining: 20.0 − 16.7 = **3.3 g**.
- NH₄F made: $0.4404$ mol × 37.04 = 16.3 g.
- Mass ledger: consumed 10.0 + 16.7 = 26.7 g. Produced 10.4 + 16.3 = 26.7 g. ✓
- Availability: 16.7 g F₂ used ≤ 20.0 g supplied. ✓

**Flag.** The reaction as written involves electrons shifting toward the more electronegative F. We balanced it by atom count, which is valid. Explaining *why* this reaction goes, and the conditions it needs, is outside the toolkit.

---

#### Faded Example: A New Species and a New Reaction

Xenon reacts with fluorine: Xe(g) + 2 F₂(g) → XeF₄(s). Start with 5.00 g Xe and 5.00 g F₂. (The equation is balanced; verify it yourself.)

> [!question] Faded Step 1: structure of XeF₄  
> XeF₄ has 8 + 4(7) = 36 valence electrons. Xe is the central atom with four single bonds to F, and each F has 3 lone pairs. (a) How many electrons remain for Xe, and where do they go? (b) Give the number of domains, the AXE label, the shape, and the polarity. (c) Name the strongest intermolecular force.

> [!check]- Answer & Why  
> (a) 36 − 8 (four bonds) − 24 (four F with three lone pairs each) = **4 electrons = 2 lone pairs on Xe**. (b) Domains = 4 bonds + 2 lone pairs = **6** (AX₄E₂, electron geometry octahedral). Lone pairs repel more strongly than bonding pairs, so they sit opposite each other, 180° apart. The four F atoms then lie in one plane: **square planar**. The four equal Xe–F bond dipoles are symmetric and cancel, so the molecule is **nonpolar**. (c) Only **dispersion** acts, and Xe is large with a polarizable cloud. Xe also has 12 electrons around it (four bonding pairs and two lone pairs), which is an expanded octet. That is an exception the model already handles.

> [!question] Faded Step 2: quantities for XeF₄  
> Using the Xe + 2 F₂ equation and 5.00 g of each reagent, find the limiting reagent, the theoretical yield of XeF₄, the mass of excess reagent left, and the percent yield if 6.20 g of XeF₄ is collected. Finish with a mass audit.

> [!check]- Answer & Why  
> Molar masses: Xe 131.3; F₂ 38.00; XeF₄ = 131.3 + 4(19.00) = 207.3 g/mol.  
> Moles: Xe = 5.00 ÷ 131.3 = 0.03808 mol; F₂ = 5.00 ÷ 38.00 = 0.1316 mol.  
> Moles ÷ coefficient: Xe 0.03808 ÷ 1 = 0.03808; F₂ 0.1316 ÷ 2 = 0.0658. **Xe is limiting.**  
> Theoretical yield: 0.03808 mol × (1 mol XeF₄ / 1 mol Xe) × 207.3 g/mol = **7.89 g**.  
> F₂ used: 2 × 0.03808 = 0.07616 mol × 38.00 = 2.89 g, so **2.11 g F₂ remains**.  
> Percent yield: 6.20 ÷ 7.894 × 100 = **78.5%**.  
> Audit: consumed 5.00 + 2.894 = 7.894 g = mass of XeF₄ produced. ✓ F₂ used (2.89 g) ≤ 5.00 g supplied. ✓  
> Why Xe, even though it has fewer moles of "stuff": the coefficient of F₂ is 2, so each unit of reaction needs two F₂ per Xe. Comparing raw moles without dividing by coefficients would mislead you.

---

#### Misconception Repair

**Misconception 1: "Structure and stoichiometry are separate toolkits."** The diagram showed the repair: both branches start from the same formula and atom tally. In NF₃ the tally gave 71.01 g/mol for the quantity branch and 26 valence electrons for the structure branch. Their conclusions also meet. The structure branch says NF₃ is a gas of weakly attracting molecules and NH₄F is an ionic solid. That is exactly why the equation carries the labels (g) and (s). A gas product leaves the mixture and can be lost. An ionic solid stays behind, and that affects how product is collected and where percent-yield losses occur. Treating the toolkits separately also invites entity errors, such as using F (19.00) where the reagent is F₂ (38.00).

**Misconception 2: "A plausible final number proves the setup is right."** Suppose a student compares raw moles (0.5872 for NH₃ against 0.5263 for F₂), picks F₂ as "limiting", and computes $0.5263\times\tfrac{1}{3}\times 71.01 = 12.5$ g. This number has the correct units, sits below the 30.0 g total input, and gives a believable 65% yield from 8.1 g. Nothing about it looks wrong. The audit catches it. If F₂ really ran out, the reaction would need $0.5263\times\tfrac{4}{3} = 0.7018$ mol NH₃, which is 11.95 g, and only 10.0 g exists. A wrong setup can produce a believable number, and two errors can even offset each other and land on the right answer by coincidence. So the audit checks each constraint of the *process*, never the size of the answer.

---

### Exit Check (Production & Transfer)

> [!question] Exit Check 1: causal explanation  
> A classmate answers the NH₃ + F₂ problem with a theoretical yield of 12.5 g NF₃ and writes "reasonable, less than 30.0 g total input." (a) Identify the most likely slip. (b) Write the single audit line that shows 12.5 g is impossible. (c) State which two things the formula NF₃ supplied to this problem, one for each toolkit.

> [!check]- Answer & Why  
> (a) The classmate chose F₂ as limiting by comparing raw moles instead of moles ÷ coefficient. (b) Using up all 0.5263 mol F₂ requires $0.5263\times\tfrac{4}{3} = 0.7018$ mol NH₃ = 11.95 g, but only 10.0 g was supplied, so a reactant would be consumed in more than the supplied amount. (c) NF₃'s formula gave the molar mass 71.01 g/mol (quantity branch) and the 26 valence electrons that fix its Lewis structure (structure branch). The size check "less than 30.0 g" is too loose to catch any error smaller than a factor of about two.

> [!question] Exit Check 2: unaided transfer  
> Chlorination of methane (given, balanced): CH₄(g) + 4 Cl₂(g) → CCl₄(l) + 4 HCl(g). You have 8.00 g CH₄ and 40.0 g Cl₂, and you collect 18.2 g CCl₄. Use C 12.01, H 1.008, Cl 35.45. (a) Give the shape and polarity of all four species, and name each one's strongest force. (b) Which species has the highest boiling point, and how can a nonpolar molecule win? (c) Verify the balance by atom tally. (d) Find the limiting reagent, the theoretical yield of CCl₄, the excess CH₄ remaining, and the percent yield. (e) Run the mass audit.

> [!check]- Answer & Why  
> **(a)** CH₄: 8 e⁻, AX₄, tetrahedral, nonpolar (the small C–H dipoles cancel by symmetry), dispersion. Cl₂: diatomic, identical atoms, nonpolar, dispersion. CCl₄: 32 e⁻, AX₄, tetrahedral. The four polar C–Cl dipoles cancel by symmetry, so it is nonpolar, with dispersion only. HCl: diatomic, linear, polar (the bond dipole points toward Cl), dipole–dipole. It does **not** hydrogen-bond, because Cl is not N, O, or F.  
> **(b)** CCl₄ has the highest boiling point (about 77 °C; the other three are gases at room temperature). Dispersion grows with the number of electrons and the size of the cloud, and CCl₄ has by far the most. Polarity is not the only thing that matters, and size can outweigh a weak dipole.  
> **(c)** C: 1 = 1. H: 4 = 4 (in 4 HCl). Cl: 8 = 4 + 4. ✓ All species are neutral, so charge is 0 = 0. ✓  
> **(d)** Molar masses: CH₄ = 12.01 + 4(1.008) = 16.04; Cl₂ = 70.90; CCl₄ = 12.01 + 4(35.45) = 153.8; HCl = 36.46 g/mol. Moles: CH₄ = 8.00 ÷ 16.04 = 0.4988; Cl₂ = 40.0 ÷ 70.90 = 0.5642. Moles ÷ coefficient: CH₄ 0.4988 ÷ 1 = 0.4988; Cl₂ 0.5642 ÷ 4 = 0.1410. **Cl₂ is limiting.** Theoretical CCl₄ = 0.5642 × ¼ × 153.8 = **21.7 g**. CH₄ used = 0.1410 mol × 16.04 = 2.26 g, so **5.74 g CH₄ remains**. Percent yield = 18.2 ÷ 21.69 × 100 = **83.9%**.  
> **(e)** Consumed: 40.0 + 2.26 = 42.3 g. Produced: CCl₄ 21.7 g + HCl (0.5642 mol × 36.46 = 20.6 g) = 42.3 g. ✓ CH₄ used (2.26 g) ≤ 8.00 g supplied. ✓

> [!question] Exit Check 3: flagging  
> Which of these should you flag instead of forcing with this toolkit, and what, if anything, can you still do? (i) The shape of [Fe(CN)₆]³⁻. (ii) Balancing MnO₄⁻ + Fe²⁺ → Mn²⁺ + Fe³⁺ in acid. (iii) The pH of 0.10 M HF(aq). (iv) The mass of CaCl₂ from 5.00 g Ca and excess Cl₂ (Ca + Cl₂ → CaCl₂).

> [!check]- Answer & Why  
> **(i), (ii), (iii) are flagged; (iv) is inside.** (i) The complex has a transition-metal center, so the main-group shape rules are not reliable. You can still do the atom and charge tally. (ii) The atoms balance in the skeleton, but the charge audit fails: left = −1 + 2 = +1, right = +2 + 3 = +5. Fixing it needs electron bookkeeping and acid species, which are outside the toolkit. The audit's value here is detecting that the skeleton is *unbalanced*. (iii) HF is a weak acid, so only part of it reacts, and the extent depends on an equilibrium constant. The toolkit assumes complete reactions. (iv) Ca forms Ca²⁺ and Cl forms Cl⁻, charge neutrality gives CaCl₂, the equation balances by inspection, and the bridge applies directly. Saying "flagged" is a correct answer, not a failure.

---

### Retention Anchors

**Core primitives**

- The formula is the single source: the atom tally gives both the molar mass and the valence-electron count.
- Structure chain: valence e⁻ → Lewis structure → electron domains → shape → bond dipoles + symmetry → polarity → force ranking.
- Quantity chain: balanced equation → moles ÷ coefficient → limiting reagent → mass A → mol A → mol B → mass B → percent yield.
- Three audits: atoms, charge, and mass (including consumed ≤ supplied for every reactant).

**Causal edges**

- Electronegativity differences come from Zeff / r² within a shell: F pulls harder than N because it has more protons and a smaller radius with similar core shielding.
- Lone pairs and unlike substituents break symmetry. In NH₃ the lone pair and bond dipoles add; in NF₃ they oppose.
- Hydrogen bonding needs an N/O/F–H donor and a lone-pair acceptor. Mass alone does not set boiling points.
- Coefficients are mole ratios, so you divide moles by the coefficient to find the limiting reagent. The reagent that gives the smaller product amount limits the reaction.
- A plausible number is never proof of a correct setup. Only the audits check the process.

**Boundary conditions**

- The toolkit covers main-group molecular and simple ionic species, with expanded octets, incomplete octets, and odd-electron molecules treated as known exceptions.
- Flag, do not force: transition-metal complexes, redox balancing that needs electrons, aqueous equilibria, network solids, and questions of rate, catalysis, or whether a reaction occurs.
- When you flag something, say what you can still do (usually the atom tally, the molar mass, and the charge audit).

## Chapter 8 Synthesis: Intermolecular Forces, Bulk Properties, and the Integrated Capstone

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    F["Chemical formula"] --> VE["Valence electron count"]
    F --> MM["Molar mass"]
    F --> EC["Total electrons and molecular size"]

    VE --> LS["Lewis structure"]
    LS --> SH["Electron domains and 3D shape"]
    SH --> POL["Bond dipoles plus symmetry give molecular polarity"]

    EC --> PZ["Polarizability and contact area"]
    PZ --> LDF["London dispersion, in every substance"]
    POL --> DD["Dipole-dipole, needs a net dipole"]
    LS --> HB["Hydrogen bond, needs H on N, O or F plus a lone pair on N, O or F"]
    F --> ION["Ions present"]
    ION --> IDP["Ion-dipole, with a polar solvent"]
    ION --> II["Ion-ion lattice attraction"]

    LDF --> TOT["Total attraction between particles"]
    DD --> TOT
    HB --> TOT
    II --> TOT
    TOT --> BP["Boiling point and melting point"]
    TOT --> SOL["Solubility: old attractions traded for new"]
    IDP --> SOL

    MM --> MOL["Mass to moles"]
    EQ["Balanced equation"] --> LR["Moles divided by coefficient gives limiting reagent"]
    MOL --> LR
    LR --> TY["Theoretical yield"]
    TY --> PY["Percent yield"]

    BP --> SEP["Which product condenses or distils first"]
    PY --> AUD["Audit atoms, charge and mass"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when | Use B when | Failure mode |
| --- | --- | --- | --- |
| **A:** intermolecular attraction / **B:** covalent bond | Boiling, melting or evaporating a molecular substance | A reaction changes which atoms are connected | Claiming that boiling water produces $H_2$ and $O_2$ |
| **A:** bond polarity / **B:** molecular polarity | Asking how one bond shares its electrons ($\Delta EN$) | Predicting forces between whole molecules (shape and vector sum) | Calling $CO_2$ or $CCl_4$ polar |
| **A:** dispersion / **B:** dipole–dipole | Comparing molecules with very different electron counts or contact areas | Comparing molecules of similar size where one has a net dipole | Assuming any polar molecule outboils any nonpolar one |
| **A:** dipole–dipole / **B:** hydrogen bond | A net dipole exists but no H sits on N, O or F | A donor H on N, O or F meets a lone pair on N, O or F | Counting a C–H hydrogen as a donor |
| **A:** hydrogen bond acceptor only / **B:** donor and acceptor | An N, O or F lone pair but no N/O/F–H (ethers, aldehydes) | Both features are present (alcohols, water) | Saying an ether cannot hydrogen-bond to water, or that pure ether hydrogen-bonds to itself |
| **A:** ion–ion / **B:** ion–dipole | Ions attract ions, as in a solid lattice | Ions attract the oppositely charged end of polar solvent molecules | Using ion–dipole to explain the melting point of dry NaCl |
| **A:** formula units / **B:** ions | The question asks for moles of compound | The question asks for particles in solution | Reporting 1 mol of particles for 1 mol of $CaCl_2$ |
| **A:** mass supplied / **B:** moles ÷ coefficient | Recording what was weighed out | Deciding the limiting reagent | Picking the smaller mass as limiting |

### Interleaved Practice Set

> [!question] Problem 1: One product, three boiling points  
> A reactor makes ammonia: $N_2 + 3H_2 \rightarrow 2NH_3$. It is charged with $28.0\ g$ of $N_2$ and $9.00\ g$ of $H_2$, and $25.5\ g$ of $NH_3$ is collected.
>
> 1. Find the limiting reagent and the percent yield.
> 2. The exit gas is cooled. Explain which of $N_2$, $H_2$ and $NH_3$ liquefies first.

> [!check]- Answer & Why  
> **Limiting reagent**
>
> $$
> n_{N_2} = \frac{28.0}{28.02} = 0.999\ mol \qquad n_{H_2} = \frac{9.00}{2.016} = 4.46\ mol
> $$
>
> Divide by the coefficients: $N_2$ gives $0.999/1 = 0.999$ and $H_2$ gives $4.46/3 = 1.49$. **$N_2$ is limiting.**
>
> **Yield**
>
> $$
> m_{NH_3,\,theo} = 0.999 \times 2 \times 17.03 = 34.0\ g
> $$
>
>
>
> $$
> \%\ yield = \frac{25.5}{34.0} \times 100 = 74.9\%
> $$
>
> **Mass audit:** $H_2$ consumed is $3 \times 0.999 \times 2.016 = 6.04\ g$, which is no more than the $9.00\ g$ supplied. Then $28.0 + 6.04 = 34.0\ g$, matching the theoretical product.
>
> **Condensation:** $NH_3$ liquefies first. It has a net dipole and an N–H donor with a lone-pair acceptor, so it hydrogen-bonds. $N_2$ and $H_2$ are nonpolar and have only dispersion, so they need far lower temperatures.

> [!question] Problem 2: Same size, different behaviour  
> Rank these from lowest to highest boiling point and justify each step: ethanol ($CH_3CH_2OH$), propane ($CH_3CH_2CH_3$), acetaldehyde ($CH_3CHO$), dimethyl ether ($CH_3OCH_3$).

> [!check]- Answer & Why
>
> $$
> \text{propane} < \text{dimethyl ether} < \text{acetaldehyde} < \text{ethanol}
> $$
>
> The boiling points are about $-42$, $-25$, $20$ and $78\ ^\circ C$.
>
> - **Size check first:** the electron counts are 26, 26, 24 and 26. Dispersion is similar in all four, so it cannot decide the order.
> - **Propane:** essentially nonpolar, so dispersion is nearly all it has.
> - **Dimethyl ether:** bent at O, so the C–O dipoles do not cancel. It adds a modest dipole–dipole attraction.
> - **Acetaldehyde:** the polar $C{=}O$ bond gives a larger dipole. Its H atoms are all on carbon, so it has no donor.
> - **Ethanol:** the O–H group supplies both donor and acceptor, so it hydrogen-bonds.
>
> Ethanol and dimethyl ether share the formula $C_2H_6O$. The formula fixes the molar mass, but the **connectivity** fixes the forces.

> [!question] Problem 3: Counting what is in the beaker  
> $5.55\ g$ of $CaCl_2$ dissolves completely in water.
>
> 1. How many ions are released?
> 2. Which end of a water molecule faces each ion?
> 3. Why does no covalent bond in water break during this process?

> [!check]- Answer & Why  
> **Ion count**
>
> $$
> n_{CaCl_2} = \frac{5.55}{110.98} = 0.0500\ mol
> $$
>
> Each formula unit gives one $Ca^{2+}$ and two $Cl^-$, so there are $0.150\ mol$ of ions:
>
> $$
> 0.150 \times 6.022 \times 10^{23} = 9.03 \times 10^{22}\ \text{ions}
> $$
>
> **Orientation:** the $\delta^-$ oxygen faces $Ca^{2+}$, and a $\delta^+$ hydrogen faces $Cl^-$.
>
> **Bonds:** dissolving separates ions from the lattice and rearranges the attractions between water molecules. The new ion–dipole attractions help pay for those losses. The water molecules stay intact as $H_2O$.
>
> **Charge audit:** $(+2) + 2(-1) = 0$.

> [!question] Problem 4: Find the flaw  
> A student argues: "$NF_3$ has far more electrons than $NH_3$, and F is more electronegative than H. So $NF_3$ has stronger attractions and the higher boiling point." Measured values are $-129\ ^\circ C$ for $NF_3$ and $-33\ ^\circ C$ for $NH_3$. Repair the argument.

> [!check]- Answer & Why
>
> - **Structure:** both molecules have four electron domains on N (three bonds, one lone pair) and are trigonal pyramidal.
> - **Polarity:** in $NH_3$ the bond dipoles point toward N and reinforce the lone pair. In $NF_3$ they point toward F and oppose it. $NF_3$ therefore has only a small net dipole, despite very polar bonds.
> - **Hydrogen bonding:** $NH_3$ has N–H donors. $NF_3$ has no H, so it has no donor.
> - **Dispersion:** $NF_3$ does have more (34 electrons against 10), but here it is not enough to outweigh the hydrogen bonding in $NH_3$.
>
> **Repair:** the "larger electron count wins" shortcut is a heuristic. Check for hydrogen bonding before applying it.

### Novel Transfer Challenge

> [!question] Making antifreeze  
> Ethylene oxide, $C_2H_4O$ (a three-membered ring of two $CH_2$ groups and one O), reacts with water to give ethylene glycol, $HOCH_2CH_2OH$:
>
> $$
> C_2H_4O + H_2O \rightarrow C_2H_6O_2
> $$
>
> A batch uses $22.0\ g$ of ethylene oxide and $12.0\ g$ of water, and yields $27.9\ g$ of glycol.
>
> 1. Find the limiting reagent and the percent yield.
> 2. How many valence electrons does glycol have, and what is the shape at each O?
> 3. Ethylene oxide boils at $11\ ^\circ C$, water at $100\ ^\circ C$ and glycol at $197\ ^\circ C$. Explain the order.
> 4. The product mixture is distilled. What comes off first, and why does glycol mix so well with water?

> [!check]- Answer & Why  
> **1. Stoichiometry**
>
> $$
> n_{C_2H_4O} = \frac{22.0}{44.05} = 0.499\ mol \qquad n_{H_2O} = \frac{12.0}{18.02} = 0.666\ mol
> $$
>
> Both coefficients are 1, so **ethylene oxide is limiting**, even though it has the larger mass.
>
> $$
> m_{theo} = 0.499 \times 62.07 = 31.0\ g \qquad \%\ yield = \frac{27.9}{31.0} \times 100 = 90.0\%
> $$
>
> **Mass audit:** water consumed is $0.499 \times 18.02 = 9.00\ g$, leaving $3.00\ g$ unreacted. Then $22.0 + 9.00 = 31.0\ g$.
>
> **2. Structure**
>
> Valence electrons are $2(4) + 6(1) + 2(6) = 26$. Each O has two bonds and two lone pairs, giving four domains and a **bent** shape.
>
> **3. Boiling points**
>
> - **Ethylene oxide:** polar, with dipole–dipole and dispersion. It has no O–H, so it cannot hydrogen-bond to itself.
> - **Water:** hydrogen-bonds extensively, with 2 donors and 2 lone pairs per molecule.
> - **Glycol:** has two O–H groups, so it can form several hydrogen bonds. It also has many more electrons than water (34 against 10), so its dispersion is much stronger.
>
> **4. Separation and mixing**
>
> The leftover water distils first because it needs less energy to separate its molecules than glycol does. Glycol mixes well with water because both can donate and accept hydrogen bonds, so the attractions lost on mixing are largely replaced.

