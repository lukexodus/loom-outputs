## Chapter 2 Synthesis: Proteins: Machines Built From Sequence

### Cross-Unit Mental Model Map

The chapter is one causal chain: **sequence → shape → binding → switching**. The surroundings (pH, heat, solvent, ligand concentration) act on it at several points.

```mermaid
flowchart TD
    AA["Amino acids: shared backbone + variable R group"]
    SEQ["Polypeptide: covalent sequence, N to C"]
    PEP["Peptide bonds: need coupling to form, slow to hydrolyse"]
    PH["pH compared with pKa"]
    CHG["Side-chain charge"]
    HYD["Hydrophobic collapse: nonpolar inward in water"]
    BB["Backbone hydrogen bonds: helix and sheet"]
    NAT["Native ensemble: marginally stable fold"]
    STRESS["Heat, extreme pH, urea"]
    SITE["Binding site: matched shape, charge, H-bonds, oily patches"]
    KD["Kd: affinity"]
    L["Free ligand concentration"]
    OCC["Occupancy = L / (L + Kd)"]
    STATES["Several shapes in rapid exchange, e.g. T and R"]
    REG["Ligand or regulator prefers one state"]
    POP["State populations shift"]
    ACT["Activity changes"]
    COOP["Several coupled sites: sigmoidal curve"]

    AA --> SEQ
    PEP --> SEQ
    PH --> CHG
    AA --> CHG
    SEQ --> HYD
    SEQ --> BB
    CHG --> NAT
    HYD --> NAT
    BB --> NAT
    STRESS -->|"disrupts weak contacts"| NAT
    STRESS -->|"changes protonation"| CHG
    NAT --> SITE
    CHG --> SITE
    SITE --> KD
    KD --> OCC
    L --> OCC
    NAT --> STATES
    OCC --> REG
    STATES --> REG
    REG --> POP
    POP --> ACT
    POP -->|"changes effective affinity"| OCC
    POP --> COOP
```

One idea repeats throughout: **whatever binds or favours a particular arrangement makes that arrangement more populated.** This applies to H⁺ on a side chain, a ligand on a site, and a regulator on a T or R state.

### Side-by-Side Discrimination Table

| Confusable pair | A | B | How to tell them apart | Failure mode |
| --- | --- | --- | --- | --- |
| **Denaturation** vs **hydrolysis** | Weak contacts are lost, sequence stays intact | Peptide bonds are broken by adding water | Removing the stress *may* restore A, but will not rejoin B | Saying boiling "cuts the protein into amino acids" |
| **α-helix** vs **β-strand** pattern | Nonpolar every 3–4 residues gives one oily face | Nonpolar every 2nd residue gives one oily face | Count the spacing between nonpolar residues | Treating a pattern as proof of structure, when it only makes it plausible |
| **$K_d$** vs **binding speed** | $K_d = k_{off}/k_{on}$ sets equilibrium occupancy | $k_{on}$ and $k_{off}$ set how fast binding changes | Ask "how much is bound?" or "how long does it stay?" | Assuming equal $K_d$ means equal residence time |
| **Affinity** vs **specificity** | How tightly one ligand binds | How differently the site treats two ligands | Compare the $K_d$ values of target and look-alike | Calling a sticky site specific when it binds everything tightly |
| **Hyperbolic** vs **sigmoidal** binding | One independent site | Several coupled sites (cooperativity) | Going from 10% to 90% bound takes an 81-fold rise in $[L]$ for A, less for positively cooperative B | Reading $K_d$ formulas straight onto a cooperative protein |
| **Same-site competitor** vs **allosteric inhibitor** | Occupies the ligand's site | Binds elsewhere and shifts state populations | Enough ligand can outcompete A, but may not fully reverse B | Assuming every inhibitor blocks the active site |
| **Allostery** vs **cooperativity** | A separate site changes behaviour at a distance | Several sites influence each other through a shared switch | Cooperativity needs more than one coupled site | Treating the two words as synonyms |

### Interleaved Practice Set

> [!question] Problem 1: A histidine in the pocket  
> A binding site uses one histidine to contact a negatively charged ligand. With the histidine protonated, $K_d = 2\ \mu\text{M}$. With it neutral, $K_d = 200\ \mu\text{M}$. Take the histidine pKa as about 6, free ligand as $20\ \mu\text{M}$, and assume the protein stays folded.
>
> Estimate the occupancy at pH 4.5 and at pH 8. What free-energy difference does the charged contact correspond to here?

> [!check]- Answer & Why
>
> - **pH 4.5** is well below the pKa, so the histidine is almost all protonated (+1). Occupancy $\approx 20/(20+2) = 91\%$.
> - **pH 8** is well above the pKa, so it is almost all neutral. Occupancy $\approx 20/(20+200) = 9\%$.
> - The $K_d$ ratio is 100-fold, or two factors of ten, so $\Delta\Delta G^\circ \approx 2 \times 5.7 = 11.4\ \text{kJ/mol}$.
>
> **Why:** pH sets charge, charge sets complementarity, complementarity sets $K_d$, and $K_d$ sets occupancy. The sequence never changed. To get back to 91% at pH 8 you would need about $2\ \text{mM}$ ligand.

> [!question] Problem 2: Two dead enzyme samples  
> Sample X is placed in 8 M urea and stops binding its ligand. After the urea is slowly removed, binding returns. Sample Y is heated in strong acid for a day and stops binding. After cooling and neutralising, binding does not return.
>
> What happened to each? Why did the peptide bonds in X survive, even though hydrolysis is thermodynamically favoured?

> [!check]- Answer & Why
>
> - **X was denatured.** Urea weakened the non-covalent contacts that hold the fold, so the binding site came apart. The sequence stayed intact and encoded the same fold again.
> - **Y was hydrolysed** (and also unfolded). Strong acid and prolonged heat break peptide bonds. Neutralising does not rebuild them, because bond formation is uphill and needs coupling.
> - **Why X's bonds survived:** hydrolysis has a high activation barrier. "Favoured" describes where equilibrium lies, not how fast you get there.
>
> **Caution:** failure to recover does not by itself prove hydrolysis. A denatured protein can also aggregate and stay inactive, as in a cooked egg.

> [!question] Problem 3: Can more ligand rescue it?  
> A protein has T and R states with baseline weights 100 and 1. Ligand L binds R with $K_d = 1\ \mu\text{M}$ and T with $K_d = 100\ \mu\text{M}$. Inhibitor I binds only T, at a separate site, with $K_d = 10\ \mu\text{M}$. Activity follows the R fraction.
>
> 1. At $[L] = 100\ \mu\text{M}$, find the R fraction without I and with $40\ \mu\text{M}$ I.
> 2. If $[L]$ becomes enormous while I stays at $40\ \mu\text{M}$, does activity fully recover?

> [!check]- Answer & Why  
> **1.** Without I:
>
> - $W_R = 1 \times (1 + 100) = 101$
> - $W_T = 100 \times (1 + 1) = 200$
> - R fraction $= 101/301 \approx 34\%$
>
> With I, $W_T$ gains a factor of $(1 + 40/10) = 5$, giving 1000. R fraction $= 101/1101 \approx 9\%$.
>
> **2.** No. At very high $[L]$, $W_R \approx [L]$ and $W_T \approx 100 \times ([L]/100) \times 5 = 5[L]$. The R fraction approaches $1/6 \approx 17\%$, compared with $1/2 = 50\%$ without I.
>
> **Why:** L and I occupy different sites, so L cannot push I off by competing for space. I still adds its factor to the T weight. A same-site competitor would instead be outcompeted at high $[L]$.

> [!question] Problem 4: Read the pattern
>
> - Segment A: `LKELLKKLLEEL`
> - Segment B: `VKVEVKVEVK`
>
> (L and V are nonpolar, K is positive, E is negative.)
>
> Which is more plausibly a helix and which a strand? What is each one's approximate net charge at pH 7, including the ends? What would you predict if the L at position 8 of A became D (aspartate)?

> [!check]- Answer & Why
>
> - **A: helix.** Its L residues sit at positions 1, 4, 5, 8, 9 and 12, spaced 3–4 apart, which puts them on one face.
> - **B: β-strand.** V occupies every second position, so one face is oily and the other charged.
> - **Charges:** the free N-terminus (+1) and C-terminus (−1) cancel. A has three K and three E, for a net of about 0. B has three K and two E, for a net of about +1.
> - **L8 → D:** if that face is buried, this places a negative charge in an oily environment, so folding becomes less favourable. Whether the protein actually unfolds depends on its starting stability margin. If position 8 were exposed instead, the effect would probably be smaller.

### Novel Transfer Challenge

> [!question] The inhibitor that increases activity  
> A patient has a mutant enzyme with a normal catalytic site but an unstable fold. In the cell, unfolded molecules get destroyed before the enzyme reaches its compartment. A proposed treatment is a small molecule that **binds the active site and blocks it**.
>
> Use this simplified model: unfolded (U) and folded (F) exchange rapidly, with baseline weights 9 : 1. The drug binds only F, with $K_d = 1\ \mu\text{M}$.
>
> 1. What fraction is folded without the drug, and with $9\ \mu\text{M}$ free drug?
> 2. While the drug is present, what fraction of all molecules is folded **and** free to work?
> 3. How could this drug raise total activity in a patient? What conditions must hold?
> 4. Would it help if the mutation had removed an essential catalytic side chain?

> [!check]- Answer & Why  
> **1.** Without drug, the folded fraction is $1/10 = 10\%$. With drug, $W_F = 1 \times (1 + 9) = 10$ and $W_U = 9$, so the folded fraction is $10/19 \approx 53\%$.
>
> **2.** Only the drug-free folded weight can work: $1/19 \approx 5\%$. That is *lower* than the original 10%, so in a closed test tube at equilibrium the drug looks like a plain inhibitor.
>
> **3.** The cell is not a closed tube:
>
> - While the drug is bound, more enzyme is folded, escapes destruction and reaches its compartment.
> - There the drug must **come off**. Possible reasons include a falling drug concentration between doses, abundant substrate competing for the site, or a local pH that weakens binding.
> - The enzyme must also stay folded long enough after release to do useful work.
>
> The gain in delivered enzyme has to outweigh the time it spends blocked, so dose and timing matter.
>
> **4.** No. The drug can help the fold, but it cannot restore missing chemistry. It also needs a site that the mutant can still form and that the drug can still recognise.
>
> **The synthesis:** sequence change → lower fold stability → ligand binds only one state → state populations shift. This is the logic of allostery applied to folding itself. Such drugs are called **pharmacological chaperones**. Migalastat, used for certain mutations in Fabry disease, is a real example.
