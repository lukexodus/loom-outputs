## Oxidation Numbers and Electron Bookkeeping

### Advance Organizer

**Where you are:** This is the first unit of Chapter 8. Chapters 1–7 asked whether a reaction can happen (Gibbs energy), how fast it goes (rate laws, activation energy), and where it ends (equilibrium, acid-base). Chapter 8 handles a family of reactions where the main event is **electrons changing owners**. Electrochemistry (batteries, plating) is built on these reactions, but you first need a reliable way to track electrons.

**Two refreshers you need:**

- *Particles, bonds, and phases:* atoms bond into molecules or ions, and the bonds *inside* a particle differ from the attractions *between* particles. Atoms also carry electrons, tiny negatively charged particles, and a neutral atom has equal numbers of protons (+) and electrons (−).
- *Balanced equations:* a balanced equation conserves atoms and also conserves **charge**, so nothing is created or destroyed on the way from reactants to products.

**The problem this unit solves:** Given an unfamiliar equation, which species *lost* electrons, which *gained* them, and which species *caused* each change? Some bonds share electrons instead of handing them over, so you cannot always see the electrons move. You need a consistent bookkeeping method.

**New ideas (three):** oxidation and reduction as electron loss and gain; oxidation numbers assigned by electronegativity; oxidizing and reducing agents.

> [!question] Entry Prediction  
> A zinc strip is dropped into blue copper(II) solution. After a while the strip is coated with reddish copper metal and the blue color fades:
>
> $\text{Zn(s)} + \text{Cu}^{2+}\text{(aq)} \rightarrow \text{Zn}^{2+}\text{(aq)} + \text{Cu(s)}$
>
> Using only charge conservation, predict: (a) Which particle lost electrons, and how many per particle? (b) Where did those electrons go?

> [!check]- Answer & Why  
> (a) Each Zn atom went from charge 0 to +2. A neutral atom has equal protons and electrons, so ending up +2 means it lost **two electrons**. (b) Each Cu²⁺ went from +2 to 0, so it gained two electrons. Electrons are not created or destroyed, so every electron one species loses must be gained by another. Losing and gaining always come as a pair.

### Concrete-to-Abstract Model

#### Step 1: Name the two events

Chemists use two words for the electron moves you just predicted:

- **Oxidation** = a species *loses* electrons (Zn above).
- **Reduction** = a species *gains* electrons (Cu²⁺ above). The word fits because Cu²⁺'s charge is *reduced* from +2 to 0.

A common mnemonic is **OIL RIG**: Oxidation Is Loss, Reduction Is Gain. Because electrons are conserved, **oxidation never happens without reduction**.

#### Step 2: When electrons are shared, not handed over

In Zn/Cu²⁺ the electrons really moved, and the charges (+2, 0) are real. In H–Cl or C–H bonds the electrons are **shared**, so no particle has simply lost or gained one. You can still decide which atom is *winning* the sharing.

**Electronegativity** is a measure of how strongly an atom pulls on the electrons it shares in a bond. Higher values mean a stronger pull.

| Atom | F | O | Cl | N | Br | S | C | H | Zn | Mg | Na |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Electronegativity (Pauling scale) | 3.98 | 3.44 | 3.16 | 3.04 | 2.96 | 2.58 | 2.55 | 2.20 | 1.65 | 1.31 | 0.93 |

Nonmetals in the upper right of the periodic table pull hardest, and metals pull weakest.

#### Step 3: The bookkeeping convention

An **oxidation number** is the charge an atom *would* have if every shared electron were given entirely to the more electronegative atom of each bond. Identical atoms sharing a bond split the electrons evenly.

The rules, in priority order:

1. An atom in an uncombined element has oxidation number **0** (Zn(s), O₂, H₂).
2. A monatomic ion's oxidation number equals its charge (Cu²⁺ is +2).
3. The oxidation numbers in a species **sum to its overall charge** (0 for a neutral molecule). This is the same charge conservation you used when balancing.
4. Fluorine is −1. Group 1 metals are +1 and Group 2 metals are +2.
5. Hydrogen is +1 (with nonmetals). Oxygen is −2 (except in peroxides such as H₂O₂, where it is −1).
6. Cl, Br, and I are −1 when bonded to less electronegative atoms (metals, H).
7. Solve for the one remaining unknown atom using rule 3.

### Worked → Faded Practice + Misconception Repair

#### Worked example: carbon in methane versus carbon dioxide

**CH₄:** C (2.55) is more electronegative than H (2.20), so C takes the shared electron in each of 4 bonds. Each H is +1 (four H make +4), so C must be **−4** for the total to be 0.

**CO₂:** O (3.44) outpulls C, so O takes all 4 shared electrons in each C=O double bond. Each O is −2 (two O make −4), so C is **+4**.

| Species | C | H | O | Sum check |
| --- | --- | --- | --- | --- |
| CH₄ | −4 | +1 (×4) | — | −4 + 4 = 0 ✓ |
| CO₂ | +4 | — | −2 (×2) | +4 − 4 = 0 ✓ |

Now the whole reaction, $\text{CH}_4 + 2\text{O}_2 \rightarrow \text{CO}_2 + 2\text{H}_2\text{O}$:

- **C:** −4 → +4. The number went *up*, so C is **oxidized**.
- **O:** 0 (in O₂) → −2 (in CO₂ and H₂O). The number went *down*, so O is **reduced**.
- **H:** +1 → +1. Nothing changed, so H is a bystander.

#### Step 4: Agents

An **agent** is named for what it does *to the other species*:

- The **reducing agent** makes another species gain electrons by *supplying* them. It is the species containing the atom that gets **oxidized**: CH₄.
- The **oxidizing agent** makes another species lose electrons by *taking* them. It is the species containing the atom that gets **reduced**: O₂.

```mermaid
flowchart LR
  R["Reducing agent<br/>atom's oxidation number RISES<br/>(it is OXIDIZED)"] -- "electrons, real or apparent, shift toward" --> O["Oxidizing agent<br/>atom's oxidation number FALLS<br/>(it is REDUCED)"]
```

#### Worked example 2: iron ore to iron

$\text{Fe}_2\text{O}_3 + 3\,\text{CO} \rightarrow 2\,\text{Fe} + 3\,\text{CO}_2$

1. **Fe(s)** is an element, so it is **0** (rule 1).
2. **Fe₂O₃** is neutral. Three O at −2 give −6, so the two Fe must total +6, which makes each Fe **+3**.
3. **CO:** O is −2, so C is **+2**. **CO₂:** C is **+4**, as before.
4. **Compare:** Fe goes +3 → 0 (down, **reduced**). C goes +2 → +4 (up, **oxidized**). O stays −2.
5. **Agents:** the reducing agent is the species holding the oxidized atom, **CO**. The oxidizing agent holds the reduced atom, **Fe₂O₃**.

Notice that the iron ore *lost* oxygen and was reduced, so oxygen was not what mattered. Counting exactly how many electrons move is the job of the next unit.

#### Faded example

$\text{Zn(s)} + 2\,\text{HCl(aq)} \rightarrow \text{ZnCl}_2\text{(aq)} + \text{H}_2\text{(g)}$

Given: Zn is 0 as an element and +2 in ZnCl₂, and Cl is −1 throughout (rule 6).

> [!question] Faded Step  
> Find the oxidation number of H in HCl and in H₂. Then state: which atom is oxidized, which is reduced, and what are the oxidizing and reducing agents?

> [!check]- Answer & Why  
> H in HCl is +1 (the Cl is −1, so the neutral molecule needs +1). H in H₂ is 0 (rule 1). Zn rises 0 → +2, so Zn is **oxidized** and is the **reducing agent**. H falls +1 → 0, so H is **reduced** and **HCl** (through its hydrogen) is the **oxidizing agent**. Cl stays −1 and is a bystander. Note that no oxygen appears anywhere in this reaction.

#### Misconception repair

**Myth 1: "Oxidation requires oxygen."** The word does come from oxygen, because early chemists saw metals burning in it. Oxygen is just very electronegative, so gaining it usually drags electrons away from the atom that bonded to it. Electron loss is the general idea, and oxygen is one special case.

> [!question] Test the Myth  
> Magnesium burns in chlorine gas: $\text{Mg} + \text{Cl}_2 \rightarrow \text{MgCl}_2$. Is anything oxidized? What about oxygen?

> [!check]- Answer & Why  
> Yes. Mg goes 0 → +2 (oxidized) and Cl goes 0 → −1 (reduced), and there is no oxygen at all. The oxidation number changes, so oxidation happened without oxygen.

**Myth 2: "The oxidizing agent is the species that gets oxidized."** The name describes what the agent does *to something else*. It oxidizes another species by taking its electrons, so the agent itself is **reduced**.

> [!question] Test the Myth  
> A student says: "In the Zn/HCl reaction, Zn is oxidized, so Zn is the oxidizing agent." Find the error.

> [!check]- Answer & Why  
> Zn is oxidized, but that makes it the **reducing agent**, because it supplies the electrons that reduce H. The species that is oxidized is always the reducing agent, and the species that is reduced is always the oxidizing agent.

### Boundary Conditions: What the Bookkeeping Can and Cannot Do

- **Oxidation numbers are not real charges.** In CO₂ the carbon is not +4. The electrons are shared, and the real charge on C is far smaller. The number is an accounting device that stays consistent from one equation to the next.
- **They can be fractional averages.** In Fe₃O₄, four O at −2 total −8, so three Fe total +8, giving +8/3 each. The fraction is an average over atoms that are not identical (a mix of +2 and +3 [Inference: based on the standard description of this compound]).
- **They say what changes, not whether it will.** A mixture of H₂ and O₂ at room temperature sits unreacted for years. Forming water has a negative ΔG, so it is thermodynamically favored, but the activation barrier is high, so the system is under **kinetic control** and stuck in a metastable state. A spark lowers nothing permanently, but it gets molecules over the barrier, and then **thermodynamic control** takes over and the mixture goes to water. Redox bookkeeping identifies the electron movers, while ΔG, K, and Ea still decide direction, extent, and speed. A reaction with changing oxidation numbers can also stop at an equilibrium mixture, because it does not have to run to completion.

### Exit Check (Production & Transfer)

> [!question] Causal Explanation  
> Explain in your own words why we can say carbon is "oxidized" going from CH₄ to CO₂ even though no electron fully leaves a carbon atom in either molecule. What does an oxidation number represent, and what does it not represent?

> [!check]- Answer & Why  
> The convention gives all shared electrons in a bond to the more electronegative atom. In CH₄, C holds electrons from four bonds, giving −4. In CO₂, C has given up its share of four bonds, giving +4. The oxidation number *rose*, so C has effectively lost electron control, which is oxidation in the bookkeeping sense. The number is a consistent accounting charge for tracking electron control, not the actual charge on the atom, which is much smaller because the bonds are shared.

> [!question] Novel Application  
> Here is a reaction you have not seen: $\text{SO}_2 + 2\,\text{H}_2\text{S} \rightarrow 3\,\text{S} + 2\,\text{H}_2\text{O}$. Assign oxidation numbers to S in each species, then identify what is oxidized, what is reduced, the oxidizing agent, and the reducing agent. Is oxygen involved in the electron change?

> [!check]- Answer & Why
>
> - **SO₂:** O is −2, two O give −4, so S is **+4**.
> - **H₂S:** H is +1, two H give +2, so S is **−2**.
> - **S(s):** element, so **0**.
> - The S in SO₂ goes +4 → 0 (down, **reduced**), so **SO₂ is the oxidizing agent**.
> - The S in H₂S goes −2 → 0 (up, **oxidized**), so **H₂S is the reducing agent**.
> - H stays +1 and O stays −2, so oxygen is a bystander, even though SO₂ contains it. Two different S atoms end up at the same oxidation number, which shows that one element can be oxidized in one species and reduced in another.

### Retention Anchors

**Core primitives**

- Oxidation = electron loss (oxidation number rises). Reduction = electron gain (oxidation number falls).
- Oxidation number = the charge an atom would have if shared electrons went to the more electronegative atom.
- Oxidizing agent = the species that takes electrons, so it is reduced. Reducing agent = the species that supplies electrons, so it is oxidized.

**Causal edges**

- Electrons are conserved → oxidation and reduction always occur together.
- Electronegativity difference → decides who "wins" each shared electron pair → determines the oxidation numbers.
- Charge conservation in a species → oxidation numbers must sum to its overall charge.

**Boundary conditions**

- Oxidation numbers are bookkeeping, not real charges, and can be fractional averages.
- Oxygen is not required for oxidation, and it is often a bystander whose oxidation number does not change.
- Bookkeeping says what changes. ΔG, K, and activation energy (kinetic versus thermodynamic control) still decide whether and how fast.

**Next:** ch08.it02 counts the electrons exactly and uses that count to balance redox equations.
