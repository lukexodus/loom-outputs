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
