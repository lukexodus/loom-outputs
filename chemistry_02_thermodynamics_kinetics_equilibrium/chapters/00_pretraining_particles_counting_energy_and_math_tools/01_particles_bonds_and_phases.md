## Particles, Bonds, and Phases

### Advance Organizer

**Where this fits.** This course teaches you to look at an unfamiliar chemical system and predict whether a reaction happens, how fast, how far it goes, how acidic a solution is, and what a battery does. Every one of those predictions starts from one question: *what particles are actually present, and what is holding them together?* A formula such as NaCl(aq) is a compressed picture. This unit teaches you to unpack it.

**What problem it solves.** Without this picture, formulas are just letters. With it, you can draw what a system looks like at the scale of its particles. In later chapters you will contrast reactions that are fast but not the most stable outcome (*kinetic control*) with reactions that reach the most stable outcome (*thermodynamic control*). Those ideas are about what particles do, so you need the picture first.

**Defaults used in this unit.** "Dissolved" always means dissolved in water. No temperature numbers or counting appear yet. How much heating something takes is a question for later units. Here we only ask what changes and what stays intact.

**Prerequisites.** None. The only math is adding positive and negative numbers, which you already have.

#### Vocabulary you need (pre-training)

| Term | Plain meaning | Example |
| --- | --- | --- |
| **Atom** | The smallest piece of an element that is still that element: a tiny positive center (protons) with negative electrons around it. A proton carries charge $+1$, an electron $-1$. | O, H, Na, Cl |
| **Ion** | An atom (or bonded group of atoms) with unequal numbers of protons and electrons, so it carries a net charge. | Na has 11 protons and 10 electrons: $11 + (-10) = +1$, so $\text{Na}^+$. Cl with 17 protons and 18 electrons: $17 + (-18) = -1$, so $\text{Cl}^-$. |
| **Molecule** | A group of atoms joined by bonds into one electrically neutral unit. | $\text{H}_2\text{O}$: the subscript 2 means two H atoms and one O atom in each molecule. |
| **Bond** | A strong link holding atoms together *inside* one particle. In a *covalent bond*, atoms share electrons. | each O–H link in water |
| **Attraction between particles** | A pull between *separate* particles, such as opposite charges drawing together. | $\text{Na}^+$ pulling on $\text{Cl}^-$ |

> [!question] Entry Prediction  
> Commit to answers before reading on.  
> **(a)** A pot of water boils and bubbles of gas rise. Is each bubble made of intact $\text{H}_2\text{O}$ molecules spread far apart, or of hydrogen gas and oxygen gas produced by tearing the molecules apart?  
> **(b)** You stir table salt into water and it seems to vanish. Which picture is closer: (i) tiny intact "NaCl molecules" drifting around, or (ii) something else? If something else, what?

> [!check]- Answer & Why  
> **(a)** Intact $\text{H}_2\text{O}$ molecules, spread far apart. Steam condenses back into liquid water on a cold surface, which could not happen if the molecules had been split into hydrogen and oxygen gas.  
> **(b)** Neither molecules nor nothing. Salt separates into individual $\text{Na}^+$ and $\text{Cl}^-$ ions surrounded by water molecules. A test confirms this: salt water carries an electric current, which needs mobile charged particles. Any answer you gave that differed from this is useful data. The next sections explain why.

---

### Intuition to Formalism (Concreteness Fading)

#### Stage 1: Concrete (a kitchen and a lab bench)

Four observations are enough to build the model:

1. **Steam on a cold lid.** Hold a cold lid over boiling water and droplets of *water* form. The steam was water all along.
2. **Salt crystals.** Table salt is hard, brittle, and made of tiny cubes. Salt does not melt on a stove.
3. **Salt water.** It is clear, tastes salty, and you cannot see the salt. If you boil the water away, white salt crystals remain.
4. **A lab test.** Dry salt crystals do not conduct electricity. Salt dissolved in water does. (This is a lab test, not a kitchen experiment.)

Observations 3 and 4 tell us the salt is still there after dissolving, but it is arranged differently and has become free to carry charge.

#### Stage 2: Representational (draw the particles)

In the sketches below, `–` is a **bond inside** one molecule and `···` is an **attraction between** molecules.

```plaintext
H2O(s): fixed grid           H2O(l): touching, sliding     H2O(g): far apart, free
H-O-H···H-O-H···H-O-H         H-O-H···H-O-H                 H-O-H          H-O-H
  ·       ·       ·              ···H-O-H···                       H-O-H
H-O-H···H-O-H···H-O-H        H-O-H···    H-O-H···           H-O-H         H-O-H
```

Notice that the H–O–H units are identical in all three. Only the spacing and the `···` change. Now the salt:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 270" role="img" aria-labelledby="nacl-title" style="max-width:100%;height:auto">  
<title id="nacl-title">NaCl(s) versus NaCl(aq): ions in a lattice versus ions surrounded by water (svg_diagram)</title>  
<rect x="10" y="10" width="300" height="250" rx="8" fill="none" stroke="currentColor" opacity="0.4" />  
<text x="160" y="34" text-anchor="middle" font-size="15" fill="currentColor">NaCl(s)</text>  
<g font-size="14" text-anchor="middle" fill="#111">  
<circle cx="93" cy="75" r="12" fill="`#7aa6e0`" /><text x="93" y="80">+</text>  
<circle cx="138" cy="75" r="17" fill="`#7fcf8a`" /><text x="138" y="80">−</text>  
<circle cx="183" cy="75" r="12" fill="`#7aa6e0`" /><text x="183" y="80">+</text>  
<circle cx="228" cy="75" r="17" fill="`#7fcf8a`" /><text x="228" y="80">−</text>  
<circle cx="93" cy="120" r="17" fill="`#7fcf8a`" /><text x="93" y="125">−</text>  
<circle cx="138" cy="120" r="12" fill="`#7aa6e0`" /><text x="138" y="125">+</text>  
<circle cx="183" cy="120" r="17" fill="`#7fcf8a`" /><text x="183" y="125">−</text>  
<circle cx="228" cy="120" r="12" fill="`#7aa6e0`" /><text x="228" y="125">+</text>  
<circle cx="93" cy="165" r="12" fill="`#7aa6e0`" /><text x="93" y="170">+</text>  
<circle cx="138" cy="165" r="17" fill="`#7fcf8a`" /><text x="138" y="170">−</text>  
<circle cx="183" cy="165" r="12" fill="`#7aa6e0`" /><text x="183" y="170">+</text>  
<circle cx="228" cy="165" r="17" fill="`#7fcf8a`" /><text x="228" y="170">−</text>  
</g>  
<text x="160" y="212" text-anchor="middle" font-size="12" fill="currentColor">ions locked in a repeating grid,</text>  
<text x="160" y="230" text-anchor="middle" font-size="12" fill="currentColor">held by + / − attractions between neighbors</text>  
<rect x="350" y="10" width="300" height="250" rx="8" fill="none" stroke="currentColor" opacity="0.4" />  
<text x="500" y="34" text-anchor="middle" font-size="15" fill="currentColor">NaCl(aq)</text>  
<g font-size="14" text-anchor="middle" fill="#111">  
<circle cx="410" cy="100" r="12" fill="`#7aa6e0`" /><text x="410" y="105">+</text>  
<circle cx="560" cy="100" r="17" fill="`#7fcf8a`" /><text x="560" y="105">−</text>  
<circle cx="540" cy="195" r="12" fill="`#7aa6e0`" /><text x="540" y="200">+</text>  
<circle cx="430" cy="195" r="17" fill="`#7fcf8a`" /><text x="430" y="200">−</text>  
</g>  
<g stroke="currentColor" stroke-width="1" fill="`#e07a7a`">  
<circle cx="410" cy="78" r="6" /><circle cx="432" cy="100" r="6" />  
<circle cx="540" cy="173" r="6" /><circle cx="562" cy="195" r="6" />  
<circle cx="560" cy="62" r="6" /><circle cx="522" cy="100" r="6" />  
<circle cx="430" cy="157" r="6" /><circle cx="392" cy="195" r="6" />  
</g>  
<g stroke="currentColor" stroke-width="1" fill="`#ffffff`">  
<circle cx="401" cy="65" r="3.5" /><circle cx="419" cy="65" r="3.5" />  
<circle cx="445" cy="91" r="3.5" /><circle cx="445" cy="109" r="3.5" />  
<circle cx="531" cy="160" r="3.5" /><circle cx="549" cy="160" r="3.5" />  
<circle cx="575" cy="186" r="3.5" /><circle cx="575" cy="204" r="3.5" />  
<circle cx="552" cy="74" r="3.5" /><circle cx="568" cy="74" r="3.5" />  
<circle cx="534" cy="92" r="3.5" /><circle cx="534" cy="108" r="3.5" />  
<circle cx="422" cy="169" r="3.5" /><circle cx="438" cy="169" r="3.5" />  
<circle cx="404" cy="187" r="3.5" /><circle cx="404" cy="203" r="3.5" />  
</g>  
<text x="500" y="232" text-anchor="middle" font-size="12" fill="currentColor">red = O, white = H of water; O ends face Na+,</text>  
<text x="500" y="248" text-anchor="middle" font-size="12" fill="currentColor">H ends face Cl−. No "NaCl molecule" anywhere.</text>  
</svg>

#### Stage 3: Abstract (the invariant rule)

To read any formula-plus-label, ask two questions:

1. **Which bonds are *inside* each particle?** These are strong, and they survive melting, boiling, and dissolving.
2. **Which attractions act *between* particles?** These are what phase changes and dissolving rearrange.

The phase label tells you the arrangement:

| Label | Stands for | Particle arrangement |
| --- | --- | --- |
| (s) | solid | touching, fixed positions, vibrating in place |
| (l) | liquid | touching, but sliding past one another |
| (g) | gas | far apart, moving freely, barely attracting each other |
| (aq) | aqueous: dissolved in water | solute particles spread out, each surrounded by water molecules |

**Test for "same particles, new arrangement":** if the particles themselves (the atoms in their bonds) are unchanged, it is a phase change or dissolving. If atoms regroup into *new* particles, it is a chemical reaction.

---

### Worked Example (complete)

**Task:** Draw and explain $\text{H}_2\text{O}(l) \rightarrow \text{H}_2\text{O}(g)$ and $\text{NaCl}(s) \rightarrow \text{NaCl}(aq)$.

**Part A: boiling water**

| Step | Action | Reason |
| --- | --- | --- |
| 1 | Name the particle: $\text{H}_2\text{O}$ is a molecule (2 H atoms + 1 O atom). | The formula lists which atoms are in each particle. |
| 2 | Name the bonds inside: two covalent O–H bonds per molecule. | Shared electrons hold each H to the O. |
| 3 | Name the attractions between: weak pulls between neighboring water molecules (`···`). | The molecules are separate and neutral, so their mutual pulls are weaker than the bonds inside them. |
| 4 | Read the labels: (l) means touching and sliding, (g) means far apart. | The label gives arrangement only. |
| 5 | Find what changed: the spacing, and the `···` pulls are overcome. Find what did not: every H–O–H unit. | Heating makes particles jostle hard enough to pull free of their neighbors. It does not tear atoms out of their bonds. |
| 6 | Verify with the formula: the right side is still $\text{H}_2\text{O}$. | If the O–H bonds had broken, the product formulas would differ (hydrogen gas and oxygen gas, not water). |

**Part B: dissolving salt**

| Step | Action | Reason |
| --- | --- | --- |
| 1 | Name the particles in the solid: $\text{Na}^+$ and $\text{Cl}^-$ ions, equal numbers of each. | Charges must add to zero: $(+1) + (-1) = 0$. |
| 2 | Name the attractions between: each ion attracted to oppositely charged neighbors. | Opposite charges attract. |
| 3 | In water: the slightly negative O end of water points at $\text{Na}^+$, and the slightly positive H ends point at $\text{Cl}^-$. | See "Water is lopsided" in the next section. |
| 4 | Find what changed: ion–ion attractions replaced by ion–water attractions. | The grid falls apart because water offers competing attractions. |
| 5 | Find what did not change: each ion is still the same $\text{Na}^+$ or $\text{Cl}^-$. | No atoms were rearranged, so the ions persist. |

### Faded Example 1

**Task:** Describe $\text{CO}_2(s) \rightarrow \text{CO}_2(g)$ (dry ice turning to gas). The particle and the bonds are given. Fill in the rest.

*Given:* $\text{CO}_2$ is a molecule with two covalent bonds (O=C=O) inside it.

> [!question] Faded Step  
> (i) What is held together *between* the particles in the solid? (ii) What changes on becoming a gas? (iii) What is the right-hand formula's test result: same particles or new?

> [!check]- Answer & Why  
> (i) Attractions between separate $\text{CO}_2$ molecules hold the solid grid in place. (ii) Only the arrangement: the molecules go from a fixed grid to far apart and free. (iii) Same particles, because the right side is still $\text{CO}_2$ and the O=C=O units are intact. This is a phase change, not a reaction.

### Faded Example 2

**Task:** Describe $\text{C}_6\text{H}_{12}\text{O}_6(s) \rightarrow \text{C}_6\text{H}_{12}\text{O}_6(aq)$ (sugar dissolving). *Given:* glucose is a molecule, with all its atoms joined by covalent bonds.

> [!question] Faded Step  
> Does dissolving glucose produce ions? Predict what a conductivity test on the solution would show, and say why.

> [!check]- Answer & Why  
> No ions form. The attractions between glucose molecules are replaced by attractions between glucose and water molecules, and each glucose molecule stays intact. With no mobile charged particles, the solution does not conduct. Dissolving does not automatically mean ions. That depends on whether the dissolving substance was made of ions in the first place.

---

### First-Principles Mechanism & Misconceptions

#### Why bonds inside are tougher than attractions between

Inside a covalent bond, two atoms share electrons that sit between two positive centers, and that shared pair pulls both atoms into a single unit. *Between* neutral molecules, the pulls come only from slight, uneven charge, so they are weaker. This is why a stove can separate water molecules from each other, while splitting water into hydrogen and oxygen needs something far more demanding, such as an electric current driven through the liquid. (The bookkeeping of "how much" belongs to a later unit.)

#### Water is lopsided

In an O–H bond the electrons are shared *unevenly*, so the O end is slightly negative ($\delta^-$) and the H ends slightly positive ($\delta^+$). That lopsidedness is what lets water pull on ions: the $\delta^-$ end of water turns toward $\text{Na}^+$ and the $\delta^+$ ends turn toward $\text{Cl}^-$.

#### Why NaCl(s) has no "NaCl molecule"

In the crystal, every $\text{Na}^+$ is surrounded by $\text{Cl}^-$ neighbors and vice versa, in a grid with no obvious boundary between "one particle" and the next. "NaCl" only records the ratio of ions, $1:1$. Ionic solids are hard and do not melt easily because attractions between full charges are strong.

#### Misconception 1: "Boiling water breaks the O–H bonds"

> [!question] Predict  
> If boiling broke the O–H bonds, what would the bubbles contain, and what would happen when you cool the gas? Compare that with the lid observation.

> [!check]- Answer & Why (Refute)  
> Broken O–H bonds would give hydrogen gas and oxygen gas, which would *not* condense back into water on a cold lid. Water droplets form instead, so the water molecules were intact. The stove only overcame attractions between molecules.

**Repaired model:** Boiling overcomes the `···` attractions *between* molecules. The bonds *inside* each molecule stay.

#### Misconception 2: "Dissolved NaCl drifts around as intact NaCl molecules"

> [!question] Predict  
> If dissolved salt were neutral "NaCl molecules," what would a conductivity test show? What does the real test show?

> [!check]- Answer & Why (Refute)  
> Neutral particles cannot carry a current, so the solution would not conduct. The real solution *does* conduct, so it contains mobile charged particles: separated $\text{Na}^+$ and $\text{Cl}^-$ ions. The crystal never contained "NaCl molecules" either.

**Repaired model:** NaCl(aq) is separate $\text{Na}^+$ and $\text{Cl}^-$ ions, each surrounded by water.

#### Boundary conditions: the model is a model

- **Covalent versus ionic is a continuum.** Electrons are shared evenly in $\text{H}_2$, unevenly in water's O–H bonds, and very unevenly in NaCl, but even NaCl is not a perfect transfer of one electron. Chemists call it ionic because the ion picture predicts its behavior well.
- **"Inside" versus "between" gets blurry** in giant grids such as the NaCl crystal, where no particle boundary exists.
- **The (aq) picture is simplified.** Real ions in salty water can briefly cluster. We use the clean picture because it predicts conductivity and dissolving well.

---

### Contrasting Cases

| System | Particles | Bonds inside | Attractions between | On dissolving or heating |
| --- | --- | --- | --- | --- |
| NaCl(s) | $\text{Na}^+$, $\text{Cl}^-$ ions in a grid | none to break (each ion is a single atom) | strong, between full opposite charges | dissolves into separate ions; conducts |
| $\text{H}_2\text{O}(l)$ | $\text{H}_2\text{O}$ molecules | two O–H bonds per molecule | weaker pulls between neutral molecules | boils to $\text{H}_2\text{O}(g)$; molecules stay intact |
| $\text{C}_6\text{H}_{12}\text{O}_6(s)$ | glucose molecules | covalent bonds throughout | weak pulls between neutral molecules | dissolves as intact molecules; does not conduct |
| **Non-example:** water split into hydrogen gas and oxygen gas | new particles ($\text{H}_2$, $\text{O}_2$) | O–H bonds *broken*, new H–H and O=O bonds *formed* | n/a | a **chemical reaction**, not a phase change |

**What to notice:**

1. Intact particles in both columns of NaCl and glucose: dissolving moves particles around but does not rewrite them.
2. Dissolving only gives ions if the solid was ionic.
3. The non-example is the only row where bonds *inside* particles change. That is the signature of a reaction.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> For $\text{H}_2\text{O}(l) \rightarrow \text{H}_2\text{O}(g)$, state in two sentences what changes and what stays the same, using the terms "bonds inside" and "attractions between."

> [!check]- Answer & Why  
> The attractions *between* water molecules are overcome, and the molecules go from touching and sliding to far apart and free. The covalent O–H bonds *inside* each molecule stay intact, which is why the gas is still $\text{H}_2\text{O}$ and condenses back to liquid water.

> [!question] 2. Discrimination  
> Classify each as "same particles, new arrangement" or "new particles formed (reaction)": (a) $\text{KBr}(s)$ dissolving in water; (b) ethanol liquid evaporating to ethanol gas; (c) water split into hydrogen gas and oxygen gas; (d) $\text{CO}_2(s)$ turning to $\text{CO}_2(g)$.

> [!check]- Answer & Why  
> (a) Same particles: $\text{K}^+$ and $\text{Br}^-$ ions separate, and no atoms regroup. (b) Same particles: ethanol molecules move apart. (c) Reaction: bonds inside the water molecules break and new $\text{H}_2$ and $\text{O}_2$ molecules form. (d) Same particles: $\text{CO}_2$ molecules separate. The test is whether atoms end up in new particles.

> [!question] 3. Novel transfer  
> Methane ($\text{CH}_4$, a neutral molecule) is a gas at room conditions, while NaCl is a solid that melts only in a very hot furnace. Explain the difference using attractions between particles.

> [!check]- Answer & Why  
> Methane molecules are neutral and attract each other only weakly, so room conditions are enough to keep them far apart as a gas. NaCl consists of ions with full opposite charges, attracting strongly across the whole grid, so a great deal of heating is needed before the ions can slide past one another. In both cases the bonds inside the particles are not what decides the outcome.

> [!question] 4. Spiral link (established arithmetic)  
> There is no earlier chemistry unit to revisit, so apply the charge arithmetic you already have. $\text{CaCl}_2$ contains $\text{Ca}^{2+}$ and $\text{Cl}^-$. (i) Show that the subscript 2 makes the total charge zero. (ii) Describe the particles in $\text{CaCl}_2(aq)$.

> [!check]- Answer & Why  
> (i) One $\text{Ca}^{2+}$ and two $\text{Cl}^-$: $(+2) + 2 \times (-1) = 0$. (ii) Separate $\text{Ca}^{2+}$ and $\text{Cl}^-$ ions (twice as many $\text{Cl}^-$ as $\text{Ca}^{2+}$), each surrounded by water. There are no $\text{CaCl}_2$ molecules, and the solution conducts.

---

### Retention Anchors

- **Primitives:** atoms, molecules (neutral, bonded groups), and ions (charged). Labels (s), (l), (g), (aq) describe arrangement, not identity.
- **Core distinction:** bonds *inside* particles are strong and survive phase changes and dissolving. Attractions *between* particles are what melting, boiling, and dissolving rearrange.
- **Causal edges:** weak between-particle pulls $\rightarrow$ easy to melt, boil, or dissolve. Strong ion-ion attractions $\rightarrow$ hard, high-melting solids. Lopsided water $\rightarrow$ ions get pulled out of the grid $\rightarrow$ NaCl(aq) is separate ions.
- **Refuted:** boiling water does *not* break O–H bonds. Dissolved NaCl is *not* intact NaCl molecules, and NaCl(s) never contained them.
- **Boundary:** covalent versus ionic is a continuum, and the (aq) picture is simplified.
- **Next:** ch00.it02 asks how to count particles in a sample too large to count one by one.
