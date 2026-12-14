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
