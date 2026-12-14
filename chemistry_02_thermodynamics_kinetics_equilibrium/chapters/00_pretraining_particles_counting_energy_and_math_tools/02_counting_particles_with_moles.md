## Counting Particles with Moles

### Advance Organizer

**Goal:** Convert among three quantities for any substance: its **mass in grams**, its **amount in moles**, and its **number of particles**. You do this by letting units cancel, so no formula needs memorizing.

**Prerequisites (one-sentence refresher):** From *Particles, Bonds, and Phases*, you know matter is made of atoms, molecules (atoms joined by bonds), and ions (charged atoms), and that the phase labels (s, l, g, aq) describe how those particles are arranged. You also know how to multiply, divide, and round decimals.

**When this procedure applies:** Any time a problem gives you a mass but you need to know how many particles are involved, or the reverse. Every later topic in this course (energy changes, reaction rates, equilibrium, pH, electrochemistry) is reported per mole. This unit makes that unit of counting reliable.

**New ideas (three):** the **mole**, **molar mass**, and **unit-tracked conversion**.

---

> [!question] Entry Prediction  
> You have a 10.0 g pile of carbon atoms and a 10.0 g pile of iron atoms. A single iron atom is heavier than a single carbon atom. Which pile contains more atoms, or do they contain the same number? Commit to a prediction before opening the answer.

> [!check]- Answer & Why  
> The **carbon pile has more atoms.** Both piles weigh the same, but each carbon atom weighs less. It takes more light atoms than heavy atoms to add up to 10.0 g. Equal masses of different substances do **not** contain equal numbers of particles. Mass tells you how heavy a sample is, not how many particles it holds, so we need a separate way to count.

---

### Conceptual Why + Worked Example

#### Why we need a counting unit

You cannot count atoms one by one. They are far too small, and even a pinch of salt holds an enormous number of them. Everyday life solves this by grouping. Eggs are sold by the **dozen**, which means exactly 12 of them, whatever they are. A dozen eggs and a dozen watermelons have the same count and very different masses.

Chemists group particles the same way. One **mole** (symbol mol) is the number

**602,200,000,000,000,000,000,000 particles**

That is about 602 thousand billion billion. This is **Avogadro's number**. It was chosen so the grouping links to mass, as the next section shows. A later unit will give a compact way to write such large numbers. For now, we write them out in full.

Two points to hold on to:

- A mole is a **count**, like a dozen. It is **not** a unit of mass. One mole of carbon and one mole of iron contain the same number of atoms but weigh very different amounts.
- "Particle" means whatever you choose to count: atoms, molecules, or ions. You must always say which.

#### Molar mass: the bridge from grams to counts

The **molar mass** of a substance is the mass in grams of one mole of its particles, written in units of g/mol. You can read it off the periodic table. Carbon is 12.01 g/mol, which means 12.01 g of carbon contains 602,200,000,000,000,000,000,000 carbon atoms. Iron is 55.85 g/mol, so 55.85 g of iron contains the same number of iron atoms.

This is why your entry prediction came out the way it did. Iron atoms are heavier, so a mole of them weighs more.

For a molecule, add up the molar masses of its atoms. Water, H₂O, has two H atoms and one O atom:

$$
2(1.008) + 15.999 = 18.015 \approx 18.02\ \text{g/mol}
$$

#### The conversion map

```mermaid
flowchart LR
  G["mass (g)"] -- "divide by molar mass (g per mol)" --> M["amount (mol)"]
  M -- "multiply by 602,200,000,000,000,000,000,000 particles per mol" --> P["number of particles"]
  P -- "divide by 602,200,000,000,000,000,000,000 particles per mol" --> M
  M -- "multiply by molar mass (g per mol)" --> G
```

The mole sits in the middle. You can never go directly from grams to particles. You always pass through moles.

#### Worked Example: How many water molecules are in 9.01 g of water?

**Step 1: Name the particle.** Water is a molecular substance, so the particle is the molecule.  
*Why:* Molar mass and the count of 602,200,000,000,000,000,000,000 both refer to a specific kind of particle. Naming it first prevents mixing up atoms and molecules.

**Step 2: Find the molar mass.** From above, H₂O is 18.02 g/mol, which we can write as the ratio $\frac{18.02\ \text{g}}{1\ \text{mol}}$.  
*Why:* This ratio is the exchange rate between grams and moles for this substance.

**Step 3: Convert grams to moles.** Place the ratio so that grams cancel:

$$
9.01\ \cancel{\text{g}} \times \frac{1\ \text{mol}}{18.02\ \cancel{\text{g}}} = 0.500\ \text{mol}
$$

*Why the ratio is flipped:* We want grams on the bottom so they cancel and moles are left on top. If the units do not cancel, the setup is wrong.

**Step 4: Convert moles to molecules.**

$$
0.500\ \cancel{\text{mol}} \times \frac{602{,}200{,}000{,}000{,}000{,}000{,}000{,}000\ \text{molecules}}{1\ \cancel{\text{mol}}} = 301{,}100{,}000{,}000{,}000{,}000{,}000{,}000\ \text{molecules}
$$

*Why:* Each mole holds 602,200,000,000,000,000,000,000 molecules, so half a mole holds half that.

**Step 5: Sanity check.** 9.01 g is about half of 18.02 g, so we expect about half a mole. That matches Step 3. Half of Avogadro's number is 301,100,000,000,000,000,000,000, which matches Step 4.

---

### Faded Example

> [!question] Your Turn: A sample of iron contains 1,204,000,000,000,000,000,000,000 iron atoms. What is its mass in grams? (Fe is 55.85 g/mol; give 3 significant figures.)
>
> **Step 1 (done for you):** The particle is the atom. Iron is a metal made of single atoms.  
> **Step 2 (done for you):** The molar mass is $\frac{55.85\ \text{g}}{1\ \text{mol}}$.  
> **Step 3 (you):** Convert atoms to moles. Which ratio goes where so that "atoms" cancels?  
> **Step 4 (you):** Convert moles to grams. Which ratio goes where so that "mol" cancels?  
> **Step 5 (you):** Does your answer pass a sanity check against the 55.85 g of one mole?

> [!check]- Answer & Why  
> **Step 3:** The count 1,204,000,000,000,000,000,000,000 is about twice 602,200,000,000,000,000,000,000, so the sample is about **2.00 mol**. The setup is $1{,}204{,}000{,}000{,}000{,}000{,}000{,}000{,}000\ \cancel{\text{atoms}} \times \frac{1\ \text{mol}}{602{,}200{,}000{,}000{,}000{,}000{,}000{,}000\ \cancel{\text{atoms}}}$. Atoms go on the bottom so they cancel.  
> **Step 4:** $2.00\ \cancel{\text{mol}} \times \frac{55.85\ \text{g}}{1\ \cancel{\text{mol}}} = 111.7\ \text{g} \approx$ **112 g**. Moles go on the bottom so they cancel.  
> **Step 5:** Two moles should weigh about twice 55.85 g, which is about 112 g. ✓
>
> This time the path ran backward through the map, from particles to moles to grams. The steps are the same. Only the direction of each ratio flips, and cancelling units tells you which way it goes.

---

### Boundary Conditions & Failure Modes

**1. Molar mass describes bulk samples, not one atom.** Molar mass is an **average over the isotopes** (versions of an element whose atoms differ slightly in mass) found in nature. Chlorine's table value is 35.45 g/mol, yet no individual chlorine atom has that mass. About three out of every four chlorine atoms are a lighter type, and the rest are a heavier type. The table value is the blend. Use molar mass for grams-to-counts conversions on samples you can weigh, never to claim what one particular atom weighs.

**2. Name the particle, or the answer can be off by a factor.** Oxygen atoms (O) are 16.00 g/mol, but oxygen gas exists as molecules (O₂) at 32.00 g/mol. A mole of O₂ contains 602,200,000,000,000,000,000,000 *molecules* but twice that many *atoms*. If a problem says "oxygen," ask which particle it means.

**3. Ionic solids count formula units.** Table salt (NaCl) is a lattice of ions with no separate molecules. The smallest repeating unit is one Na⁺ and one Cl⁻, called a **formula unit**. Its molar mass is $22.99 + 35.45 = 58.44\ \text{g/mol}$, and the "particle" is the formula unit.

**4. Phase does not change the arithmetic.** A mole of water as ice, liquid, or vapor has the same count and the same 18.02 g. Only how the particles are arranged differs.

**5. Misconception check: "A mole is a mass."** A mole is a count, just as a dozen is a count. The *mass* of a mole is the molar mass, and that differs for every substance.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1 (unassisted)  
> A 10.0 g sample of water and a 10.0 g sample of carbon dioxide (CO₂, which you must find the molar mass of using C = 12.01 g/mol and O = 16.00 g/mol) are compared. Which sample contains more molecules, and about how many times more? Show the unit cancellations.

> [!check]- Answer & Why  
> **CO₂ molar mass:** $12.01 + 2(16.00) = 44.01\ \text{g/mol}$.  
> **Water:** $10.0\ \cancel{\text{g}} \times \frac{1\ \text{mol}}{18.02\ \cancel{\text{g}}} = 0.555\ \text{mol}$.  
> **CO₂:** $10.0\ \cancel{\text{g}} \times \frac{1\ \text{mol}}{44.01\ \cancel{\text{g}}} = 0.227\ \text{mol}$.  
> **Water has more molecules**, about $0.555 / 0.227 \approx 2.44$ times as many.  
> *Why:* The molecule counts are proportional to the mole amounts, because every mole holds the same number of particles. Each CO₂ molecule weighs more than each H₂O molecule, so 10.0 g of CO₂ holds fewer of them. The two samples have equal mass but unequal counts.

> [!question] Problem 2 (transfer to a new substance)  
> Ethanol (C₂H₆O) is the alcohol in many hand sanitizers. A 4.607 g sample of liquid ethanol is measured out. Using C = 12.01, H = 1.008, O = 16.00 g/mol, how many ethanol molecules are in the sample? Give your answer as a full written-out number.

> [!check]- Answer & Why  
> **Particle:** molecule.  
> **Molar mass:** $2(12.01) + 6(1.008) + 16.00 = 24.02 + 6.048 + 16.00 = 46.07\ \text{g/mol}$.  
> **Moles:** $4.607\ \cancel{\text{g}} \times \frac{1\ \text{mol}}{46.07\ \cancel{\text{g}}} = 0.1000\ \text{mol}$.  
> **Molecules:** $0.1000\ \cancel{\text{mol}} \times \frac{602{,}200{,}000{,}000{,}000{,}000{,}000{,}000\ \text{molecules}}{1\ \cancel{\text{mol}}} = 60{,}220{,}000{,}000{,}000{,}000{,}000{,}000\ \text{molecules}$.  
> *Why:* The sample is one tenth of the 46.07 g molar mass, so it holds one tenth of a mole and one tenth of the molecules. The procedure worked for a substance you had never seen. You only needed its formula and the periodic table.

---

### Retention Anchors

**Decision triggers**

- Given grams and need a count (or the reverse)? Go through **moles**. Never jump directly.
- Before computing, **name the particle** (atom, molecule, or formula unit).
- Set up each ratio so the unit you want to remove ends up on the bottom.

**Invariants**

- One mole always means the same count: 602,200,000,000,000,000,000,000 particles.
- Molar mass is the mass of one mole. It changes with the substance.
- Equal moles means equal particle counts. Equal grams does not.

**Common error traps**

- ❌ "Equal masses hold equal numbers of particles." Lighter particles give a higher count.
- ❌ "A mole is a unit of mass." It is a count, like a dozen.
- ❌ Using the molar mass of O (16.00) when the sample is O₂ (32.00).
- ❌ Treating a table molar mass as the mass of a single atom.
- ❌ Flipping a ratio the wrong way. If the units do not cancel, redo the setup.

**Looking ahead:** Next, in *Balanced Equations and Limiting Reactants*, you will use moles to compare how much of each substance takes part in a reaction.
