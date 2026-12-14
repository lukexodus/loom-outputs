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
