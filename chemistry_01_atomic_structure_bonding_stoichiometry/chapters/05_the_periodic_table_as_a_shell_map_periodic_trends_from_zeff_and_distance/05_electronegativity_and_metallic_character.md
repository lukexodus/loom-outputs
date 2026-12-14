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
