## Amino Acids and the Polypeptide Chain

### Advance Organizer

**Where you are.** This is the start of the protein story. Proteins do much of the cell's work, and every one is built as a chain of small units called **amino acids**.

**What you already have:**

- **Acids, bases and pKa:** a group mostly *holds* its H⁺ when pH is below its pKa and has mostly *lost* it when pH is above.
- **Functional groups:** carboxyl (–COOH), amino (–NH₂), hydroxyl (–OH) and others are reusable parts with predictable behaviour.
- **Polarity:** unequal electron sharing creates partial charges, which let a group hydrogen-bond with water.

**The problem this unit solves.** Given an unfamiliar piece of a protein, can you predict whether it is charged, polar or nonpolar, and how it gets joined to or cut from its neighbours?

### Entry Prediction

> [!question] Commit before reading
>
> 1. You dissolve the amino acid glycine in water at pH 7 and 25 °C and wait one day. How much of it has linked into pairs: most, about half, or essentially none?
> 2. A part of a molecule reads –CH₂–COOH (pKa about 4). What is its charge at pH 7: +1, 0 or −1?

> [!check]- Answer & Why
>
> 1. **Essentially none.** Joining two amino acids in water is uphill in free energy, and without help it is also extremely slow. Meeting is not the same as bonding.
> 2. **−1.** pH 7 is about 3 units above the pKa, so roughly 999 of every 1000 groups have lost H⁺, leaving –CH₂–COO⁻.

### Concrete-to-Abstract Model

#### Start with one molecule: glycine

At pH 7, glycine looks like this:

$$
^{+}\text{H}_3\text{N} - \text{CH}_2 - \text{COO}^{-}
$$

It has an amino group, a central carbon and a carboxyl group. Why are both ends charged?

| Group | Approximate pKa | At pH 7 | Why | Charge |
| --- | --- | --- | --- | --- |
| Carboxyl | 2 | has lost H⁺ (–COO⁻) | pH is above pKa | −1 |
| Amino | 9.5 | holds an extra H⁺ (–NH₃⁺) | pH is below pKa | +1 |

The total is zero, but the molecule carries two full charges. Such a molecule is called a **zwitterion**.

#### The general pattern: shared backbone, variable side chain

Swap one hydrogen on glycine's central carbon for another group and you get a different amino acid:

$$
^{+}\text{H}_3\text{N} - \text{CH(R)} - \text{COO}^{-}
$$

- The **α-carbon** (alpha carbon) is the central carbon.
- The **backbone** is the amino group, α-carbon and carboxyl group. It is the shared part.
- The **side chain**, or **R group**, is the variable part.

For glycine, R is just H. For alanine, R is –CH₃. The backbone tells you how amino acids *connect*. The side chain tells you how each one *behaves*.

#### Four side-chain behaviours

Ask two questions, in order.

```mermaid
flowchart TD
    A["Look at the side chain R"] --> B{"Is it mostly charged at pH 7?<br/>(compare pH with pKa)"}
    B -- "Yes, +1" --> P["POSITIVE"]
    B -- "Yes, -1" --> N["NEGATIVE"]
    B -- "No" --> C{"Does a polar group dominate it?<br/>(can it hydrogen-bond well with water?)"}
    C -- "Yes" --> U["POLAR UNCHARGED"]
    C -- "No, mostly C and H" --> H["NONPOLAR"]
```

To find the sign of a charge, identify what kind of group you have:

- An **acidic group** goes from 0 to **−1** when it loses H⁺ (example: –COOH becomes –COO⁻).
- A **basic group** goes from **+1** to 0 when it loses H⁺ (example: –NH₃⁺ becomes –NH₂).

| Class | Example side chain | The clue |
| --- | --- | --- |
| Nonpolar | Leucine: –CH₂–CH(CH₃)₂ | Only C–H and C–C bonds, which share electrons almost evenly |
| Polar uncharged | Serine: –CH₂–OH | O–H hydrogen-bonds with water, but holds its H⁺ at pH 7 |
| Positive | Lysine: –(CH₂)₄–NH₃⁺ | Basic group with pKa about 10.5 |
| Negative | Aspartate: –CH₂–COO⁻ | Acidic group with pKa about 4 |

(A name ending in **-ate**, such as aspartate, means the form that has lost H⁺.)

For reference, here is where the 20 standard amino acids usually sit. **Do not memorise this table.** Use it to test your classification rule.

| Class | Members (one-letter code) |
| --- | --- |
| Nonpolar (9) | Glycine G, Alanine A, Valine V, Leucine L, Isoleucine I, Methionine M, Proline P, Phenylalanine F, Tryptophan W |
| Polar uncharged (6) | Serine S, Threonine T, Cysteine C, Asparagine N, Glutamine Q, Tyrosine Y |
| Positive (3) | Lysine K, Arginine R, Histidine H (a special case, below) |
| Negative (2) | Aspartate D, Glutamate E |

#### Joining two units: the peptide bond

The carboxyl carbon of one amino acid can bond to the amino nitrogen of the next. One water molecule is released. This is **condensation**, and the new C–N link is the **peptide bond** (chemically, an *amide* bond). The reverse, adding water to split it, is **hydrolysis**.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 390" width="100%" style="max-width:560px" font-family="sans-serif" font-size="17" fill="currentColor" stroke-linecap="round">  
<title>Formation and hydrolysis of a dipeptide (svg_diagram)</title>  
<text x="280" y="17" text-anchor="middle" font-size="14">Two amino acids ⇌ dipeptide + water (svg_diagram)</text>  
<g text-anchor="middle">  
<text x="50" y="90">⁺H₃N</text><text x="112" y="90">CH</text><text x="170" y="90">C</text><text x="222" y="90">O⁻</text><text x="170" y="45">O</text><text x="112" y="138">R₁</text>  
<text x="285" y="90">+</text>  
<text x="350" y="90">⁺H₃N</text><text x="412" y="90">CH</text><text x="470" y="90">C</text><text x="522" y="90">O⁻</text><text x="470" y="45">O</text><text x="412" y="138">R₂</text>  
</g>  
<g stroke="currentColor" stroke-width="1.5">  
<line x1="76" y1="84" x2="96" y2="84" /><line x1="128" y1="84" x2="160" y2="84" /><line x1="181" y1="84" x2="208" y2="84" /><line x1="167" y1="50" x2="167" y2="70" /><line x1="173" y1="50" x2="173" y2="70" /><line x1="112" y1="96" x2="112" y2="120" />  
<line x1="376" y1="84" x2="396" y2="84" /><line x1="428" y1="84" x2="460" y2="84" /><line x1="481" y1="84" x2="508" y2="84" /><line x1="467" y1="50" x2="467" y2="70" /><line x1="473" y1="50" x2="473" y2="70" /><line x1="412" y1="96" x2="412" y2="120" />  
</g>  
<g fill="none" stroke="`#d97706`" stroke-width="1.5" stroke-dasharray="4 3">  
<ellipse cx="222" cy="84" rx="18" ry="17" /><ellipse cx="338" cy="84" rx="20" ry="17" />  
<line x1="229" y1="100" x2="265" y2="150" /><line x1="332" y1="101" x2="305" y2="150" />  
</g>  
<text x="285" y="166" text-anchor="middle" font-size="14" fill="`#d97706`">one O + two H leave as H₂O</text>  
<g stroke="currentColor" stroke-width="1.5">  
<line x1="270" y1="180" x2="270" y2="218" /><line x1="300" y1="182" x2="300" y2="220" />  
</g>  
<polygon points="265,214 275,214 270,224" /><polygon points="295,186 305,186 300,176" />  
<text x="258" y="204" text-anchor="end" font-size="14">condensation: −H₂O</text>  
<text x="312" y="204" font-size="14">hydrolysis: +H₂O</text>  
<g text-anchor="middle">  
<text x="90" y="290">⁺H₃N</text><text x="152" y="290">CH</text><text x="210" y="290">C</text><text x="274" y="290">NH</text><text x="332" y="290">CH</text><text x="390" y="290">C</text><text x="442" y="290">O⁻</text><text x="210" y="245">O</text><text x="390" y="245">O</text><text x="152" y="338">R₁</text><text x="332" y="338">R₂</text>  
</g>  
<g stroke="currentColor" stroke-width="1.5">  
<line x1="116" y1="284" x2="136" y2="284" /><line x1="168" y1="284" x2="200" y2="284" /><line x1="290" y1="284" x2="316" y2="284" /><line x1="348" y1="284" x2="380" y2="284" /><line x1="401" y1="284" x2="428" y2="284" /><line x1="207" y1="250" x2="207" y2="270" /><line x1="213" y1="250" x2="213" y2="270" /><line x1="387" y1="250" x2="387" y2="270" /><line x1="393" y1="250" x2="393" y2="270" /><line x1="152" y1="296" x2="152" y2="320" /><line x1="332" y1="296" x2="332" y2="320" />  
<line x1="65" y1="352" x2="225" y2="352" /><line x1="255" y1="352" x2="460" y2="352" />  
</g>  
<line x1="221" y1="284" x2="258" y2="284" stroke="`#d97706`" stroke-width="5" />  
<g text-anchor="middle" font-size="13">  
<text x="241" y="312" fill="`#d97706`">peptide bond</text><text x="80" y="315">N-terminus</text><text x="450" y="315">C-terminus</text><text x="145" y="370">residue 1</text><text x="357" y="370">residue 2</text>  
</g>  
</svg>

Read the bottom molecule from left to right:

- A **dipeptide** is two amino acids joined. A **polypeptide** is a long chain of them.
- A **residue** is what remains of each amino acid inside the chain.
- The end with a free amino group is the **N-terminus**. The end with a free carboxyl group is the **C-terminus**.
- The amide nitrogen does *not* pick up H⁺ at pH 7, because the neighbouring C=O draws away the electron pair it would need. Joining therefore removes one + charge and one − charge.

#### The invariant: a directed string

Every standard link uses the same backbone groups, so the chain repeats –N–Cα–C– and only the R groups vary. It is written **N → C**, like a string over a 20-letter alphabet.

Order matters. Ala–Ser has a free amino group on alanine; Ser–Ala has it on serine. They have the same atoms but are different molecules.

A chain of $n$ residues has $n-1$ peptide bonds and releases $n-1$ waters when formed. The number of possible sequences is $20^n$: 400 dipeptides, and about $10^{130}$ chains of length 100.

### Worked -> Faded Practice + Misconception Repair

#### Worked Example 1: is histidine positive?

Histidine's side chain is –CH₂– attached to a five-membered ring containing two nitrogens (an *imidazole* ring). The ring is basic, with pKa about 6.

**Step 1. Decide what charge each state has.** *Why first:* pKa tells you who holds H⁺, not the sign. This is a basic group, so protonated (holding H⁺) is +1 and deprotonated is 0.

**Step 2. Compare pH with pKa.** *Why:* this sets which state dominates. pH 7 is one unit above 6, so most rings have lost H⁺.

**Step 3. Get the ratio.** *Why:* one unit is not far enough to ignore the minority.

$$
\frac{[\text{deprotonated}]}{[\text{protonated}]} = 10^{\,\text{pH}-\text{p}K_a} = 10^{1} = 10
$$

So 1 part in 11, about **9%**, is positive.

**Step 4. Classify.** By the numbers, histidine is mostly *polar uncharged* at pH 7. It is conventionally filed under positive because a small drop in pH charges it: 50% at pH 6 and about 91% at pH 5. Report both the label and the fraction.

#### Faded Example 1

> [!question] Your turn: glutamate's side chain  
> The uncharged form is –CH₂–CH₂–COOH, pKa about 4.
>
> - Step 1 (charge of each state): ______
> - Step 2 (pH 7 compared with pKa): ______
> - Step 3 (ratio): ______
> - Step 4 (class): ______

> [!check]- Answer & Why
>
> 1. Acidic group: protonated is 0, deprotonated is −1.
> 2. pH is 3 units above pKa, so the H⁺ is mostly lost.
> 3. Deprotonated : protonated $= 10^{3} = 1000 : 1$.
> 4. **Negative.** Unlike histidine, the minority form is only about 0.1%, so the simple label is safe.

#### Worked Example 2: build Ala–Ser

Alanine has R = –CH₃. Serine has R = –CH₂OH.

**Step 1. Put alanine on the left.** *Why:* the name is read N → C, so the first residue keeps its free amino group.

**Step 2. Join alanine's carboxyl carbon to serine's nitrogen.** *Why:* these backbone groups form the peptide bond. Side chains are left alone.

$$
^{+}\text{H}_3\text{N}-\text{CH(CH}_3)-\underbrace{\text{CO}-\text{NH}}_{\text{peptide bond is C–N}}-\text{CH(CH}_2\text{OH)}-\text{COO}^{-}
$$

**Step 3. Balance water.** *Why:* atoms cannot vanish.

$$
\text{Ala} + \text{Ser} \rightleftharpoons \text{Ala–Ser} + \text{H}_2\text{O}
$$

**Step 4. Add the charges.** N-terminus (+1), C-terminus (−1), neither side chain charged. Net charge is **0**.

#### Faded Example 2

> [!question] Your turn: Lys–Asp at pH 7  
> Lysine R = –(CH₂)₄–NH₃⁺. Aspartate R = –CH₂–COO⁻.
>
> 1. Draw the dipeptide and mark the peptide bond.
> 2. Write its hydrolysis as a balanced reaction.
> 3. Find the net charge.

> [!check]- Answer & Why
>
> 1. ⁺H₃N–CH((CH₂)₄NH₃⁺)–CO–NH–CH(CH₂COO⁻)–COO⁻. The peptide bond is the C–N link in the middle CO–NH. It uses backbone groups, not the charged groups in the side chains.
> 2. Lys–Asp + H₂O ⇌ Lys + Asp. Water supplies the O that restores the carboxyl group and the H atoms that restore the amino group.
> 3. N-terminus +1, Lys side chain +1, Asp side chain −1, C-terminus −1. Net **0**, although it carries four charged groups. "Net zero" does not mean "uncharged".

#### Worked Example 3: will the bond form by itself?

For 2 Gly ⇌ Gly–Gly + H₂O, $\Delta G^{\circ\prime} \approx +9.2$ kJ/mol. Take 1 mM glycine at 25 °C.

**Step 1. Find K.** *Why:* K says where the reaction settles.

$$
K = e^{-\Delta G^{\circ\prime}/RT} = e^{-9.2/2.48} \approx 0.024
$$

**Step 2. Solve for the dipeptide at equilibrium.** Water is the solvent, so it is left out of the expression.

$$
[\text{Gly–Gly}] = K[\text{Gly}]^2 = 0.024 \times (10^{-3})^2 = 2.4 \times 10^{-8}\ \text{M}
$$

That is 24 nM, so only about 0.005% of the glycine is paired.

**Step 3. Ask about speed separately.** *Why:* the sign of ΔG sets direction, never speed. The reverse reaction, hydrolysis, is favoured, yet a simple peptide bond at neutral pH and 25 °C has a half-life of **hundreds of years**. The barrier is high in both directions.

#### Misconception Repair

**Misconception 1: "Learning proteins means memorising 20 structures."**  
It fails because memorised pictures do not tell you what happens when pH changes or when a side chain is modified. A shared backbone, two classification questions and pKa comparison cover most of the reasoning. Names become familiar through use.

**Misconception 2: "Amino acids that meet in water will form peptide bonds."**  
Worked Example 3 shows that they barely do. A cell makes the bond by **coupling**: the uphill job is linked to a strongly downhill one through a shared intermediate molecule. The downhill job uses **ATP** (adenosine triphosphate), a molecule whose loss of phosphate releases much free energy.

```mermaid
stateDiagram-v2
    Free: Free amino acids
    Active: Activated amino acid (high in free energy)
    Chain: Peptide-bonded chain + water
    Free --> Chain: direct route, uphill
    Chain --> Free: hydrolysis, downhill but very slow
    Free --> Active: ATP is spent
    Active --> Chain: joining is now downhill
```

As a simplified ledger, forming the bond costs about +9.2 kJ/mol and splitting ATP to ADP plus phosphate gives about −30.5 kJ/mol, for a sum of −21.3 kJ/mol. The real cellular route has more steps and spends more than this. Its joining machine is called the **ribosome**.

### Exit Check (Production & Transfer)

Answer on paper, without looking back, before opening each key.

> [!question] 1. Causal explanation  
> Peptide bond hydrolysis is favourable in water. Why does your body not dissolve into free amino acids overnight, and why can it not rebuild a chain just by mixing them?

> [!check]- Answer & Why  
> **Not falling apart:** favourable describes direction only. Uncatalysed hydrolysis has a high activation energy, so very few molecules cross the barrier in a given time. (Cells and your gut use catalysts to cut peptide bonds when needed.)
>
> **Not self-building:** condensation has a positive $\Delta G^{\circ\prime}$, so equilibrium strongly favours free amino acids. A catalyst would only reach that equilibrium faster. Building long chains requires coupling to a downhill process such as ATP use.

> [!question] 2. Direction under given conditions  
> A solution at 25 °C holds 1 mM glycine and 1 µM Gly–Gly. Use $\Delta G = \Delta G^{\circ\prime} + RT\ln Q$ to find the direction of net change. Will you see it happen today?

> [!check]- Answer & Why  
> $Q = 10^{-6} / (10^{-3})^2 = 1$, so $\ln Q = 0$ and $\Delta G = +9.2$ kJ/mol for formation. Net change therefore runs toward **hydrolysis**. Equivalently, $Q = 1$ is greater than $K = 0.024$. You will not see it today without a catalyst, because the rate is extremely slow. A small-looking 1 µM is still far above the 24 nM equilibrium value.

> [!question] 3. New sequence, two pH values  
> For the tripeptide His–Glu–Val (Val R = –CH(CH₃)₂):
>
> 1. How many peptide bonds are there, and how many waters are needed to hydrolyse it fully?
> 2. Classify each side chain.
> 3. Estimate the net charge at pH 7 and at pH 5, and explain what changed.

> [!check]- Answer & Why
>
> 1. Two peptide bonds, so two waters ($n-1$).
> 2. His is mostly neutral and polar at pH 7 (conventionally "positive"), Glu is negative and Val is nonpolar.
>
| Group | pH 7 | pH 5 |
| --- | --- | --- |
| N-terminus | +1 | +1 |
| His side chain (pKa 6) | about 0 (+0.1) | about +1 (+0.9) |
| Glu side chain (pKa 4) | −1 | about −1 (−0.9) |
| C-terminus | −1 | −1 |
| **Net** | **about −1** | **about 0** |
>
> The main change is histidine gaining H⁺, because pH crossed from above its pKa to below it. The sequence and covalent chain are unchanged.

> [!question] 4. Transfer: a sweetener  
> Aspartame is Asp–Phe with its C-terminal carboxyl joined to methanol (CH₃OH) as a *methyl ester*, an ester being a carboxyl and hydroxyl joined by condensation. Phe's side chain is –CH₂– plus a flat six-carbon ring of C and H.
>
> 1. Classify both side chains.
> 2. What is the net charge at pH 7?
> 3. What are the products of complete hydrolysis, and how much water is used?

> [!check]- Answer & Why
>
> 1. Asp is negative. Phe is nonpolar, since its side chain has only C and H.
> 2. N-terminus +1 and Asp side chain −1, giving net **0**. The C-terminus contributes nothing: the ester has no acidic H⁺ to lose and carries no charge.
> 3. Aspartate, phenylalanine and methanol, using **two** waters: one for the peptide bond and one for the ester. The same add-water logic applies to both links.

### Retention Anchors

**Core primitives**

- Amino acid = shared backbone (amino group, α-carbon, carboxyl group) plus a variable R group.
- Four behaviours: nonpolar, polar uncharged, positive, negative.
- Polypeptide = directed sequence, written N → C, joined by peptide bonds.

**Causal edges**

- pH compared with pKa → protonation state → charge.
- Condensation removes water and makes the bond; hydrolysis adds water and breaks it.
- Uphill formation → needs coupling. High barrier → hydrolysis is slow although favoured.

**Boundary conditions**

- The four classes are a first approximation. Glycine's side chain is only H, proline's loops back to bond its own backbone nitrogen, and tyrosine, tryptophan, cysteine and methionine are borderline enough that sources may group them differently.
- **Histidine, cysteine (–SH, pKa about 8) and tyrosine (ring –OH, pKa about 10) can change charge with their surroundings.** A nearby positive charge, for instance, favours losing H⁺ and so lowers the pKa.
- The pKa values here are approximate. Terminal and side-chain values shift once residues are in a chain.
- The +9.2 kJ/mol figure is for Gly–Gly under biochemical standard conditions. Other peptide bonds differ.
- "20 amino acids" means the standard set. A few rare extras exist, and residues can be chemically modified after the chain is built.

**Next:** how a chain's sequence determines its three-dimensional shape.
