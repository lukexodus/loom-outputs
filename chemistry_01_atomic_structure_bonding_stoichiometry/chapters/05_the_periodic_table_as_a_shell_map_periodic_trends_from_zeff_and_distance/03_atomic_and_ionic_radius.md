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
