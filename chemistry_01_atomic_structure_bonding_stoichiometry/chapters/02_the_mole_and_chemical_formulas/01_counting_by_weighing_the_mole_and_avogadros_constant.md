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
