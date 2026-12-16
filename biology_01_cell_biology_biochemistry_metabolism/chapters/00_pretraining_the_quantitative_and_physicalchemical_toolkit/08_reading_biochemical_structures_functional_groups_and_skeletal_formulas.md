## Reading Biochemical Structures: Functional Groups and Skeletal Formulas

### Advance Organizer

**Position:** Chapter 0, Unit 8 of 53. This is the last chemical "alphabet" you need for reading biomolecules.

**Problem solved:** Biology draws molecules in shorthand. To predict what a molecule can do, you must see the hidden atoms, find the reactive spots and know their charge in water.

**The state-machine view:** A biomolecule is a **carbon frame** carrying a few **reactive clusters**. Much of metabolism consists of making, breaking and moving the links at those clusters.

**Three refreshers:**

- **Bonds:** A covalent bond is a shared electron pair. Neutral carbon makes 4 bonds, nitrogen 3, oxygen 2 and hydrogen 1.
- **Polarity:** Oxygen and nitrogen pull shared electrons more strongly than carbon or hydrogen do, which makes a bond **polar** (unevenly shared).
- **pH and pKa:** When pH is below a group's pKa, the group mostly holds its proton (H⁺). Above the pKa, it mostly has given it up.

Unless stated otherwise, this unit uses water at pH 7 and 25 °C, with flat drawings that ignore 3-D orientation.

> [!question] Entry Prediction  
> Commit to both answers before reading on.
>
> 1. A drawing shows two straight strokes joined at one corner, with no letters. How many carbons and hydrogens does it represent?
> 2. You dissolve two amino acids in water at pH 7 and leave them for a week. Separately, you leave an already joined pair (a dipeptide) in water for a week. Which happens?
>    - A. The amino acids join, and the dipeptide stays whole.
>    - B. The amino acids stay apart, and the dipeptide quickly falls apart.
>    - C. Almost nothing visibly happens in either tube.
>    - D. Both tubes end up half joined.

> [!check]- Answer & Why
>
> 1. **3 carbons and 8 hydrogens** (propane). The two ends and the corner are each a carbon, and hydrogens fill every unused bond: 3 + 2 + 3.
> 2. **C.** Water favors the split form, so the amino acids do not join to any large extent. The dipeptide *should* split, but the reaction is extremely slow without help. Direction and speed are separate questions.

### Concrete-to-Abstract Model

#### Step 1: One molecule, two drawings

Lactate is the molecule behind "lactic acid". On the left, every atom is written. On the right is its **skeletal (line-angle) formula**, a drawing that leaves carbon and its hydrogens unlabeled.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 490 215" width="100%" style="max-width:600px" role="img">  
<title>Lactate as a full drawing and a skeletal drawing (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="2" fill="none">  
<path d="M40 110H60 M70 80V100 M70 120V140 M80 110H120 M130 100V80 M130 120V140 M140 110H180 M186 100V80 M194 100V80 M200 110H230" />  
<path d="M320 130L363 105L406 130L438 111 M363 105V67 M402 130V168 M410 130V168" />  
</g>  
<g fill="currentColor" font-family="sans-serif" font-size="16" text-anchor="middle">  
<text x="70" y="116">C</text><text x="130" y="116">C</text><text x="190" y="116">C</text>  
<text x="30" y="116">H</text><text x="70" y="74">H</text><text x="70" y="158">H</text><text x="130" y="158">H</text>  
<text x="136" y="74">OH</text><text x="190" y="74">O</text><text x="244" y="116">O⁻</text>  
<text x="363" y="60">OH</text><text x="406" y="185">O</text><text x="452" y="111">O⁻</text>  
<text x="308" y="148" font-style="italic">a</text><text x="363" y="128" font-style="italic">b</text><text x="424" y="144" font-style="italic">c</text>  
<text x="130" y="200">full drawing</text><text x="380" y="208">skeletal drawing (svg_diagram)</text>  
</g>  
</svg>

**Reading rules:**

1. Every unlabeled **end or corner** (vertex) is a carbon.
2. Each line is one bond, and a double line is two.
3. Other atoms (O, N, S, P) are always written.
4. Hydrogens on a neutral carbon are hidden: **H = 4 − bonds drawn**.

| Vertex | Bonds drawn | Hidden H |
| --- | --- | --- |
| *a* | 1 (to *b*) | 3 |
| *b* | 3 (to *a*, *c*, OH) | 1 |
| *c* | 4 (1 to *b*, 2 to =O, 1 to O⁻) | 0 |

Add the H written in OH, and lactate is **C₃H₅O₃⁻**.

#### Step 2: Functional groups are the reactive vocabulary

A **functional group** is a small cluster of atoms that behaves in a similar way in whatever molecule carries it.

| Group | Form at pH 7 | Polar? | Charge at pH 7 | Why |
| --- | --- | --- | --- | --- |
| Hydroxyl | –OH | Yes | 0 | pKa about 16, so it keeps its H |
| Carbonyl | C=O, with only C or H as the carbon's other neighbors | Yes | 0 | O pulls electrons |
| Carboxyl | –COO⁻ | Yes | −1 | pKa about 2 to 5, so H⁺ is gone |
| Amino | –NH₃⁺ | Yes | +1 | pKa about 9 to 10, so it holds an extra H⁺ |
| Phosphate (on a carbon chain) | –O–PO₃²⁻ | Yes | mostly −2 | second pKa about 6 |
| Thioester | –C(=O)–S–C | Yes, mainly at C=O | 0 | no readily released H⁺ |

For contrast, plain C–C and C–H regions are **nonpolar** and uncharged.

Lactate therefore has one **hydroxyl** and one **carboxyl**. Its carboxyl has a pKa near 3.9, so at pH 7 the charged form outnumbers the uncharged one by more than 1000 to 1.

A **thiol** (–SH) is the sulfur version of a hydroxyl. A thioester is what you get when a thiol is linked to a carboxyl.

**Do not name every C=O "carbonyl".** Check what else is attached to that carbon:

| Also attached to the C=O carbon | Name the whole cluster |
| --- | --- |
| only C or H | carbonyl |
| O⁻ or OH | carboxyl |
| O leading to another carbon | **ester** |
| N | **amide** |
| S leading to another carbon | thioester |

An amide nitrogen does **not** pick up H⁺ at pH 7. Its spare electron pair is partly shared with the neighboring C=O, so amides are polar but uncharged.

#### Step 3: Two generic reactions

- **Condensation:** two pieces join, and one water molecule is removed.
- **Hydrolysis:** one water molecule is added, and a link splits.

$$
\text{A–OH} + \text{H–B} \rightleftharpoons \text{A–B} + \text{H}_2\text{O}
$$

```mermaid
flowchart LR
    S["State 1: two separate pieces<br/>A–OH and H–B"]
    L["State 2: linked molecule A–B<br/>plus water"]
    S -->|"condensation: remove water<br/>uphill in water, needs coupling"| L
    L -->|"hydrolysis: add water<br/>downhill in water, slow without catalyst"| S
```

**Invariant:** atoms and total charge are the same before and after. These "uphill" and "downhill" labels apply to the biological links below, in dilute water under ordinary cell conditions.

| Link split by water | ΔG°′ of hydrolysis (kJ/mol) |
| --- | --- |
| Peptide (amide), glycylglycine | −9.2 |
| Phosphate ester, glucose 6-phosphate | −13.8 |
| Thioester, acetyl-CoA (a carrier of two-carbon units) | −31.4 |

### Worked → Faded Practice + Misconception Repair

#### Worked example: join two amino acids

An **amino acid**, for this unit, is a molecule carrying both an amino group and a carboxyl group. Join glycine's carboxyl to alanine's amino group.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 460 390" width="100%" style="max-width:560px" role="img">  
<title>Condensation of glycine and alanine into glycylalanine (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="2" fill="none">  
<path d="M58 90L83 75L126 100L157 82 M122 100V132 M130 100V132" />  
<path d="M288 90L313 75L356 100L387 82 M352 100V132 M360 100V132 M313 75V35" />  
<path d="M220 185V215 M213 207L220 217L227 207" />  
<path d="M78 290L103 275L146 300 M142 300V332 M150 300V332 M198 280L232 300L275 275L307 294 M232 300V340 M271 275V245 M279 275V245 M189 266V258" />  
<path d="M146 300L180 280" stroke-width="5" />  
<ellipse cx="173" cy="76" rx="18" ry="15" stroke-dasharray="4 3" />  
<ellipse cx="267" cy="100" rx="25" ry="15" stroke-dasharray="4 3" />  
</g>  
<g fill="currentColor" font-family="sans-serif" font-size="16" text-anchor="middle">  
<text x="40" y="106">⁺H₃N</text><text x="126" y="148">O</text><text x="173" y="81">O⁻</text>  
<text x="218" y="96">+</text>  
<text x="270" y="106">⁺H₃N</text><text x="356" y="148">O</text><text x="403" y="81">O⁻</text>  
<text x="220" y="173">circled: 1 O and 2 H leave</text>  
<text x="305" y="206">condensation (− H₂O)</text>  
<text x="60" y="306">⁺H₃N</text><text x="146" y="348">O</text><text x="189" y="281">N</text><text x="189" y="254">H</text><text x="275" y="240">O</text><text x="323" y="304">O⁻</text>  
<text x="395" y="295">+ H₂O</text>  
<text x="200" y="378">thick line = new amide bond (svg_diagram)</text>  
</g>  
</svg>

1. **Read the pieces.** Glycine is C₂H₅NO₂ and alanine is C₃H₇NO₂. *Why:* a starting count lets you check the result.
2. **Find the reacting groups.** Use glycine's –COO⁻ and alanine's –NH₃⁺. *Why:* these two will form the amide.
3. **Remove water.** Take one O from the carboxyl and two H from the amino group. *Why:* this frees a bonding position on both C and N.
4. **Join C to N.** The product is **glycylalanine**. An amide joining two amino acids is called a **peptide bond**.
5. **Audit.** The product C₅H₁₀N₂O₃ plus H₂O gives C₅H₁₂N₂O₄, matching the reactants. Total charge stays 0. The joined groups lose their charges, while the two far ends keep theirs.

**Hydrolysis runs this backward:** water supplies O to the carbon and H to the nitrogen, and both charged groups reappear at pH 7.

Order matters. Joining alanine's carboxyl to glycine's amino group gives a different molecule, alanylglycine.

This is atom bookkeeping. It does not show the actual sequence of electron movements.

#### Faded example: attach phosphate to glucose

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 430 255" width="100%" style="max-width:540px" role="img">  
<title>Skeletal glucose and free phosphate before condensation (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="2" fill="none">  
<path d="M155 87H115L90 130L115 173H165L190 130L170 95" />  
<path d="M190 130H222 M165 173L182 202 M115 173L98 202 M90 130H58 M115 87L95 55H68" />  
<path d="M346 120V98 M354 120V98 M340 130H316 M360 130H386 M350 140V160" />  
</g>  
<g fill="currentColor" font-family="sans-serif" font-size="16" text-anchor="middle">  
<text x="165" y="93">O</text><text x="236" y="136">OH</text><text x="192" y="218">OH</text><text x="88" y="218">HO</text><text x="44" y="136">HO</text><text x="54" y="61">HO</text>  
<text x="350" y="136">P</text><text x="350" y="92">O</text><text x="302" y="136">HO</text><text x="398" y="136">O⁻</text><text x="350" y="178">O⁻</text>  
<text x="268" y="136">+</text>  
<g font-size="12"><text x="176" y="134">1</text><text x="159" y="164">2</text><text x="121" y="164">3</text><text x="104" y="134">4</text><text x="121" y="102">5</text><text x="102" y="46">6</text></g>  
<text x="140" y="245">glucose</text><text x="350" y="245">phosphate, HPO₄²⁻ (svg_diagram)</text>  
</g>  
</svg>

The numbers label the carbons. Carbon 6 is an unlabeled vertex outside the ring.

- **Step 1, given:** Glucose is C₆H₁₂O₆, with 5 hydroxyls and no charge.
- **Step 2, given:** The hydroxyl on carbon 6 will react with phosphate.

> [!question] Faded steps: you finish  
> 3. Which atoms leave as water?  
> 4. Draw or write the product, then name the new link.  
> 5. State its formula and its main charge at pH 7. Is making it uphill or downhill under standard conditions?

> [!check]- Answer & Why  
> 3. **H from the carbon 6 hydroxyl and OH from phosphate.** Together they make H₂O.  
> 4. **Glucose 6-phosphate:** ring–CH₂–O–PO₃²⁻. The link is a **phosphate ester**, the phosphorus counterpart of the ester in the naming table: an O joins a carbon to the phosphate.  
> 5. **C₆H₁₁O₉P²⁻**, mostly charge −2, because pH 7 is about one unit above the second pKa of about 6. Making it is **uphill**, ΔG°′ = +13.8 kJ/mol, the reverse of the hydrolysis value.

#### Misconception 1: "An unlabeled vertex is empty"

It is a **carbon with enough hydrogens to make four bonds**. If you treated glucose's carbon 6 vertex as empty, you would lose one C and two H. Always count vertices first, then fill in hydrogens.

#### Misconception 2: "Joining and splitting are equally easy in water"

Here they are not. For glucose + phosphate → glucose 6-phosphate, set ΔG = 0 at equilibrium:

$$
K = e^{-\Delta G^{\circ\prime}/RT} = e^{-13.8/2.48} \approx 0.0038\ \text{M}^{-1}
$$

With glucose and phosphate each held at 5 mM:

$$
[\text{G6P}]_{eq} = 0.0038 \times 0.005 \times 0.005 \approx 1 \times 10^{-7}\ \text{M}
$$

That is only about **0.1 µM** of product. Water is left out of the expression because its concentration barely changes, and ΔG°′ already accounts for it.

Suppose a cell holds 0.1 mM product with those reactant levels. Then $Q = 4$, and ΔG = 13.8 + 2.48 ln 4 ≈ **+17.2 kJ/mol**. The net direction is hydrolysis.

**How cells build it anyway: coupling.** ATP is a molecule carrying a chain of three phosphate groups. Splitting off the end one (leaving ADP) releases free energy.

| Reaction | ΔG°′ (kJ/mol) |
| --- | --- |
| glucose + phosphate → G6P + water | +13.8 |
| ATP + water → ADP + phosphate | −30.5 |
| **Net: glucose + ATP → G6P + ADP** | **−16.7** |

The addition works because the two share phosphate and water, which cancel. Physically, a catalyst protein (an **enzyme**) passes the phosphate straight from ATP to glucose's oxygen. Simply hydrolyzing ATP nearby, as a separate event, would only release heat.

"Downhill" still does not mean "fast". Uncatalyzed peptide bonds in neutral water can last for years to centuries.

### Exit Check (Production & Transfer)

> [!question] 1. Causal explanation and perturbation  
> A tube holds 10 mM glycine and 10 mM alanine. You add a catalyst that speeds both making and breaking of peptide bonds.
>
> - Estimate the glycylalanine concentration at equilibrium. Use −9.2 kJ/mol for its hydrolysis and RT = 2.48 kJ/mol.
> - Explain what the catalyst changes and what it does not.
> - What would doubling the catalyst do to the final amount?

> [!check]- Answer & Why  
> Condensation is the reverse of hydrolysis, so ΔG°′ = +9.2 and $K = e^{-9.2/2.48} \approx 0.025\ \text{M}^{-1}$.
>
> [Dipeptide] ≈ 0.025 × 0.01 × 0.01 = **2.5 × 10⁻⁶ M**, or 2.5 µM. That is about 0.025% of the starting glycine. [Inference] The glycylglycine value is only a stand-in for this pair.
>
> The catalyst lowers the barrier for **both directions**, so equilibrium arrives sooner but K is unchanged. Doubling it can raise speed but **not the final amount**. Other dipeptides (such as alanylglycine) can also form, each in small amounts.
>
> To get much more product, the joining must be coupled to a downhill reaction, or the product must be continually removed.

Now apply your reading rules to a molecule you have not seen.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 165" width="100%" style="max-width:460px" role="img">  
<title>Unknown skeletal molecule for the transfer question (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="2" fill="none">  
<path d="M30 100L73 75L107 95 M69 75V45 M77 75V45 M125 95L159 75L202 100L236 80 M245 66V59 M254 80L288 100L331 75 M284 100V130 M292 100V130" />  
</g>  
<g fill="currentColor" font-family="sans-serif" font-size="16" text-anchor="middle">  
<text x="73" y="37">O</text><text x="116" y="106">S</text><text x="245" y="81">N</text><text x="245" y="54">H</text><text x="288" y="148">O</text>  
<text x="180" y="160">mystery molecule (svg_diagram)</text>  
</g>  
</svg>

> [!question] 2. Transfer  
> a. Count all carbons and hydrogens.  
> b. Name each functional group, and state whether it is polar and charged at pH 7.  
> c. Write the products when water splits the sulfur-containing link.  
> d. Both that link and the nitrogen-containing link have favorable hydrolysis. Can ΔG°′ tell you which splits first?

> [!check]- Answer & Why  
> a. **6 carbons and 11 hydrogens** (C₆H₁₁NO₂S). From left to right the H count is 3, 0, 2, 2, 1 (on N), 0, 3.
>
> b. One **thioester** and one **amide**. Both are polar and uncharged. Neither C=O is a separate "carbonyl", because each belongs to a larger group.
>
> c. Break the C–S bond. Water's O goes to the carbon side, giving **acetate, CH₃–COO⁻**. The sulfur side gains H, giving the **thiol HS–CH₂–CH₂–NH–CO–CH₃**. One **H⁺** is also released, because the new carboxyl gives up its proton at pH 7. The thiol, with a pKa near 9.5, keeps its H. Total charge is still 0.
>
> d. **No.** ΔG°′ gives the direction and equilibrium position under standard conditions, not the speed. Speed depends on each reaction's activation barrier. (Experimentally, thioesters do react much faster than amides, but you cannot infer that from ΔG°′ alone.)

### Retention Anchors

**Core primitives**

- Unlabeled vertex = carbon, and hidden H = 4 − bonds drawn (neutral carbon).
- Name a C=O by what else is on its carbon.
- At pH 7: carboxyl −1, amino +1, attached phosphate mostly −2; hydroxyl, carbonyl, amide and thioester 0.
- Condensation removes water, and hydrolysis adds it.

**Causal edges**

- pH compared with pKa → protonation → charge.
- Water favors splitting these biological links → building them needs coupling.
- Catalyst → faster approach to the same equilibrium.

**Boundary conditions**

- This is a reading vocabulary for biomolecules, not a full organic chemistry course.
- Flat drawings hide 3-D differences: some distinct sugars look identical without them.
- pKa values shift with neighboring atoms. Free phosphate, with a second pKa near 7, is a mix of −1 and −2 at pH 7.
- Equilibrium results here do not tell you reaction speed or mechanism.
