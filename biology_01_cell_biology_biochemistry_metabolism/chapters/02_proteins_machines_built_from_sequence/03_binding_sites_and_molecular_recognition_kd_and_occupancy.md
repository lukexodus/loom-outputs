## Binding Sites and Molecular Recognition: Kd and Occupancy

### Advance Organizer

**Where this sits.** Chapter 2 asks how a chain of amino acids becomes a working machine. The previous unit showed that a sequence folds into a specific shape by minimizing free energy. This unit asks what that shape is *for*: grabbing one particular molecule out of the thousands drifting through a cell. Later chapters on membrane transport and on how fast reactions run will reuse the exact curve you build here.

**Prerequisites in one sentence each.**

- *Folding (ch02.it02):* a protein's sequence folds into a compact 3D shape whose surface and pockets have specific chemistry, because the arrangement of side chains that minimizes free energy is the stable one.
- *Saturating curves (ch00.it02):* $y = y_{max}\,x/(K+x)$ rises steeply at low $x$, reaches half of $y_{max}$ exactly when $x = K$, and flattens toward a plateau.
- *K versus Q (ch00.it05):* at equilibrium the forward and reverse rates are equal, and $K$ is the ratio of products to reactants at that balance point. At equilibrium $\Delta G = 0$, so $\Delta G^{\circ\prime} = -RT\ln K$.

**Problem solved.** A cell holds thousands of kinds of small molecules, and a protein must respond to one of them. You need two tools: a *number* that says how tightly a protein holds its partner, and a *mechanism* that explains how a protein can be picky using only weak forces.

**Terms, pre-trained.**

- **Ligand (L):** any molecule that a protein binds, such as a hormone, a drug, or a nutrient.
- **Binding site:** the pocket or surface patch on the protein where the ligand fits.
- **Complex (PL):** the protein and ligand stuck together.
- **Occupancy:** the fraction of protein molecules that currently have a ligand in the site.

> [!question] Entry Prediction  
> A protein has a binding site for ligand L. You prepare a solution in which the *free* ligand concentration is held at 10 nM, and you measure that exactly half of the protein molecules carry a ligand. Predict:  
> (a) What fraction would be occupied if you raised free ligand to 20 nM?  
> (b) Roughly how much ligand would you need to get above 90% occupancy?  
> Commit to numbers before reading on.

> [!check]- Answer & Why  
> (a) About **67%**, not 100%. Doubling ligand does not double occupancy, because the response saturates rather than staying proportional. (b) About **90 nM**, which is nine times the 10 nM that gave 50%. The last few percent of occupancy are expensive. Both answers fall out of one formula derived below, and the "10 nM for half" in the setup is the protein's $K_d$.

### Concrete-to-Abstract Model

#### Concrete case: a pocket and a matching ligand

Imagine a pocket lined with four side chains (treated here as a fixed shape; the next unit relaxes that):

| Pocket feature | Chemistry (from Chem 01 and ch02.it01) | Ligand group that matches it |
| --- | --- | --- |
| Aspartate side chain | Negative charge at pH 7 | A positively charged amine (opposites attract) |
| Serine −OH | Polar, hydrogen-bond donor and acceptor | A carbonyl O (accepts the hydrogen bond) |
| Leucine and valine cluster | Nonpolar | A methyl or ring group (hydrophobic contact) |
| Wall of backbone atoms | Close packing | Any atom at the right distance (London dispersion) |

Each match is a weak contact worth a few kJ/mol. Roughly 5 kJ/mol is a useful round number, though real values vary with context. Each contact is individually fragile, because thermal energy at body temperature, $RT \approx 2.5$ kJ/mol, is of the same order. Only when *all* of them line up at once is the ligand held. A ligand with the wrong shape misses several contacts at once. One with the wrong charge is actively repelled, because like charges repel.

This is **complementarity**: the ligand and site match in shape, charge, hydrogen-bond pattern, and hydrophobic surface. The hydrophobic contact is the same effect you met in folding. Burying a nonpolar group frees ordered water and raises total entropy.

#### Structural model: binding is a two-way traffic

```mermaid
flowchart LR
    A["Free protein P + free ligand L"] -->|"association: rate = kon x [P] x [L]"| B["Complex PL"]
    B -->|"dissociation: rate = koff x [PL]"| A
    B -.-|"at equilibrium the two rates are equal"| A
```

Setting the rates equal, $k_{on}[P][L] = k_{off}[PL]$, and rearranging gives the **dissociation constant**:

$$
K_d = \frac{[P][L]}{[PL]} = \frac{k_{off}}{k_{on}}
$$

$K_d$ is the equilibrium constant for *coming apart*, which is why it has units of concentration (M). Here $k_{off}$ is in 1/s and $k_{on}$ is in 1/(M·s), so their ratio is in M.

#### From $K_d$ to occupancy

Occupancy is $\dfrac{[PL]}{[P]+[PL]}$. Rearranging $K_d$ gives $[PL]/[P] = [L]/K_d$. Divide top and bottom of occupancy by $[P]$:

$$
\text{fraction bound} = \frac{[L]/K_d}{1 + [L]/K_d} = \frac{[L]}{[L] + K_d}
$$

This is $y = y_{max}\,x/(K+x)$ with $y_{max} = 1$ and $K = K_d$. Setting $[L] = K_d$ gives $\tfrac12$, so **$K_d$ is the ligand concentration at half occupancy.**

(svg_diagram)  
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 460 290" role="img" aria-labelledby="occ-title" style="max-width:100%;height:auto;font-family:sans-serif;font-size:12px">

<title id="occ-title">Occupancy versus ligand concentration in units of Kd (svg_diagram)</title>  
<line x1="50" y1="230" x2="440" y2="230" stroke="currentColor" stroke-width="1.5" />  
<line x1="50" y1="30" x2="50" y2="230" stroke="currentColor" stroke-width="1.5" />  
<line x1="50" y1="30" x2="430" y2="30" stroke="currentColor" stroke-dasharray="3 4" opacity="0.5" />  
<text x="440" y="26" text-anchor="end" fill="currentColor" opacity="0.8">plateau: 100% (every site full)</text>  
<polyline fill="none" stroke="currentColor" stroke-width="2.5" points="50,230 59.5,190 69,163.3 88,130 107,110 126,96.7 164,80 202,70 240,63.3 278,58.6 316,55 354,52.2 392,50 430,48.2" />  
<line x1="50" y1="130" x2="88" y2="130" stroke="currentColor" stroke-dasharray="4 3" />  
<line x1="88" y1="130" x2="88" y2="230" stroke="currentColor" stroke-dasharray="4 3" />  
<circle cx="88" cy="130" r="4" fill="currentColor" />  
<text x="96" y="122" fill="currentColor">[L] = Kd gives 50%</text>  
<circle cx="430" cy="48.2" r="4" fill="currentColor" />  
<text x="425" y="70" text-anchor="end" fill="currentColor">[L] = 10 Kd gives 91%</text>  
<text x="44" y="234" text-anchor="end" fill="currentColor">0%</text>  
<text x="44" y="134" text-anchor="end" fill="currentColor">50%</text>  
<text x="44" y="34" text-anchor="end" fill="currentColor">100%</text>  
<text x="50" y="246" text-anchor="middle" fill="currentColor">0</text>  
<text x="88" y="246" text-anchor="middle" fill="currentColor">1</text>  
<text x="240" y="246" text-anchor="middle" fill="currentColor">5</text>  
<text x="430" y="246" text-anchor="middle" fill="currentColor">10</text>  
<text x="240" y="268" text-anchor="middle" fill="currentColor">free ligand concentration, in multiples of Kd</text>  
<text x="14" y="130" transform="rotate(-90 14 130)" text-anchor="middle" fill="currentColor">fraction of protein occupied</text>  
</svg>

The curve climbs steeply at first, where many empty sites are available, and flattens as sites fill. Beyond the plateau there is nothing left to occupy.

#### The four reference points

| $[L]/K_d$ | Calculation | Occupancy |
| --- | --- | --- |
| 0.1 | 0.1 / 1.1 | **9%** |
| 1 | 1 / 2 | **50%** |
| 10 | 10 / 11 | **91%** |
| 100 | 100 / 101 | **99%** |

Spiral back to ch00.it01. Each row is a tenfold step, so equal steps on a log axis. Going from 9% to 50% costs 10×, going from 50% to 91% costs 10× more, and going from 91% to 99% costs another 10× for only 8 percentage points. On a semi-log plot this same hyperbola looks S-shaped, but that is only the log axis stretching the low end. It is one site with one $K_d$.

#### Reading $K_d$ as a tightness scale

| $K_d$ | Prefix | Reading (order of magnitude) |
| --- | --- | --- |
| $10^{-3}$ M | mM | Weak; needs enormous ligand levels to fill |
| $10^{-6}$ M | µM | Moderate |
| $10^{-9}$ M | nM | Tight; typical of well-optimized drugs and antibodies |
| $10^{-14}$ M | ~10 fM | Extreme; biotin held by the protein streptavidin |

**Smaller $K_d$ means tighter binding**, because less ligand is needed to reach half occupancy.

#### Where specificity comes from: adding up weak contacts

Binding free energy converts to $K_d$ through the same relation you know from equilibrium. With $K_d$ as the equilibrium constant for dissociation, $\Delta G^\circ_{bind} = RT\ln K_d$ (1 M standard state), so each tenfold change in $K_d$ is $RT\ln 10 \approx 5.7$ kJ/mol.

Worked trace with $RT \approx 2.5$ kJ/mol and illustrative contact values (net of the entropy cost of pinning the ligand down):

1. **Matched ligand.** Ten contacts at about 5 kJ/mol each gives $\Delta G^\circ \approx -50$ kJ/mol.
2. Convert: $\ln K_d = -50/2.5 = -20$, so $K_d = e^{-20} \approx 2\times10^{-9}$ M, which is **about 2 nM**.
3. **Look-alike decoy** that misses 3 contacts (wrong shape or charge) gives $\Delta G^\circ \approx -35$ kJ/mol.
4. Convert: $\ln K_d = -14$, so $K_d \approx 8\times10^{-7}$ M, which is **about 0.8 µM**.
5. Ratio: $e^{6} \approx 400$, so the decoy binds about 400-fold more weakly.

Losing three weak contacts out of ten is a small change in total energy, yet it costs a factor of hundreds in $K_d$, because $K_d$ depends *exponentially* on free energy. Specificity is not a strong lock. It is a bulk match that many weak interactions only add up to when the whole surface fits.

**Invariant:** $K_d$ is set by the total of many weak contacts, and occupancy follows $[L]/([L]+K_d)$.

### Worked → Faded Practice + Misconception Repair

#### Worked example: occupancy from $K_d$

*A protein has $K_d = 20$ nM. Find the occupancy at free ligand = 5, 20, 80, and 2000 nM.*

1. **Same units first.** Everything is already in nM, so no conversion is needed. Mixing nM and µM is the most common slip, so check units before computing.
2. **Use the plug-in formula** $\dfrac{[L]}{[L]+K_d}$, since the ligand is in large excess over protein, so free ≈ total.
3. **5 nM:** $5/(5+20) = 5/25 = 20\%$. This is below $K_d$, so under half full.
4. **20 nM:** $20/40 = 50\%$. This is the definition of $K_d$ and works as a sanity check.
5. **80 nM:** $80/100 = 80\%$. At $4\times K_d$ the answer sits between the 50% and 91% reference points, which is plausible.
6. **2000 nM:** $2000/2020 \approx 99\%$. This is $100\times K_d$, and the table says 99%.

#### Worked example: same $K_d$, different dynamics

Protein A has $k_{on} = 10^{6}$ M⁻¹s⁻¹ and $k_{off} = 0.01$ s⁻¹. Protein B has $k_{on} = 10^{8}$ M⁻¹s⁻¹ and $k_{off} = 1$ s⁻¹.

- $K_d(A) = 0.01/10^{6} = 10^{-8}$ M = 10 nM.
- $K_d(B) = 1/10^{8} = 10^{-8}$ M = 10 nM.
- A ligand stays on for an average of about $1/k_{off}$: roughly **100 s** on A and **1 s** on B.

Both proteins have identical occupancy at any ligand concentration, but on B each ligand exchanges 100 times faster. $K_d$ reports the balance of the traffic, not the speed of it. Even on A, a ligand leaves after a minute or two on average and is replaced.

#### Faded step

> [!question]  
> A protein has $K_d = 250$ nM. Complete the table, converting units first where needed.
>
| Free [L] | $[L]/K_d$ | Occupancy |
| --- | --- | --- |
| 25 nM | 0.1 | 9% *(given)* |
| 250 nM | ? | ? |
| 2.5 µM | ? | ? |
>
> Then answer: what free [L] gives about 90% occupancy?

> [!check]- Answer & Why  
> 250 nM gives ratio 1 and **50%**. For 2.5 µM, first convert: 2.5 µM = 2500 nM, so the ratio is 10 and occupancy is 10/11 ≈ **91%**. For 90% occupancy, solve $[L]/([L]+K_d) = 0.9$. That gives $[L] = 9K_d = 9\times250 = $ **2250 nM (≈ 2.25 µM)**. The "9×" rule comes from the algebra: 90% bound means 10% unbound, so bound-to-unbound is 9:1, and $[PL]/[P] = [L]/K_d$ must equal 9. The units step is where errors usually happen. 2.5 µM is *not* 2.5 nM.

#### Misconception repair

**Misconception 1: "Once a ligand locks in, it is bound permanently."**  
*Refutation:* Binding is the equilibrium $P + L \rightleftharpoons PL$ with both arrows always active. The held-together state persists only for about $1/k_{off}$, and the contacts are each about as strong as thermal jostling, so complexes constantly break and reform. A protein at 50% occupancy is not half the molecules "locked" and half "empty" forever. Each molecule is flicking between the two, and 50% is the fraction of time spent bound. This reversibility is what lets cells *turn signals off* when ligand levels drop.

**Misconception 2: "A larger $K_d$ means tighter binding."**  
*Refutation:* $K_d$ is the concentration needed to fill half the sites. If you need a lot of ligand (large $K_d$), the protein holds it weakly. A $K_d$ of 1 nM is a million times tighter than a $K_d$ of 1 mM. A mnemonic: **D** is for *dissociation*, so a big $K_d$ means it comes apart easily.

**Boundary conditions for the hyperbola:**

- It assumes **one binding site per protein, independent of any other site**. Proteins with several interacting sites, where binding at one changes how tightly another holds, are *cooperative* and deviate from this curve (taken up next unit).
- It assumes **equilibrium** and **ligand in large excess**, so that the free concentration is about the total.
- The fixed-pocket picture used here is a simplification. The next unit shows how proteins can change shape.

### Exit Check (Production & Transfer)

> [!question]  
> **1. Causal explanation.** In your own words: (a) why can a protein pick out one molecule from many similar ones using only weak interactions, and (b) why does a protein with $K_d$ = 1 nM *not* hold its ligand forever?

> [!check]- Answer & Why  
> (a) Each contact (hydrogen bond, charge pairing, hydrophobic contact, close packing) is only a few kJ/mol, so no single one decides anything. But the contributions *add*, and the sum depends on the ligand matching the pocket in shape, charge, and hydrogen-bond pattern all at once. A look-alike that misses a few contacts loses a few multiples of $RT$, and because $K_d \propto e^{\Delta G^\circ/RT}$, that becomes a factor of tens to hundreds in $K_d$. (b) Binding is a reversible equilibrium, $K_d = k_{off}/k_{on}$. A very small $K_d$ means $k_{off}$ is very small relative to $k_{on}$, so the ligand stays on for a long time, but $k_{off}$ is never zero. Each contact is thermally breakable, so the ligand eventually leaves.

> [!question]  
> **2. Novel application.** A drug binds its target with $K_d = 2$ nM. Drug B binds the same target with $K_d = 200$ nM. In a patient the free concentration of each drug is 20 nM.  
> (a) Compute the occupancy for each drug.  
> (b) Which is tighter, and by what factor?  
> (c) If drug A's free level falls to 2 nM, what is its occupancy, and what would it take to restore 99%?

> [!check]- Answer & Why  
> (a) Drug A: $20/(20+2) = 20/22 \approx$ **91%**. Drug B: $20/(20+200) = 20/220 \approx$ **9%**. (b) Drug A is tighter by $200/2 = $ **100-fold**, since the smaller $K_d$ means tighter binding. (c) At 2 nM, $[L] = K_d$, so occupancy is **50%**. To reach 99% you need $[L] = 99\,K_d \approx 198$ nM, about 100 times higher than 2 nM. Part (a) is the 10× and 0.1× reference points in action. Part (c) shows the plateau: driving the last few percent takes a disproportionate rise in ligand. This is why dose and $K_d$ must be considered together.

### Retention Anchors

**Core primitives**

- **Binding site complementarity:** match of shape, charge, hydrogen-bond pattern, and hydrophobic surface. Many weak contacts (a few kJ/mol each) sum to specific binding.
- **Reversible binding:** $P + L \rightleftharpoons PL$, with $K_d = [P][L]/[PL] = k_{off}/k_{on}$, in units of concentration.
- **Occupancy:** $\text{fraction bound} = [L]/([L]+K_d)$, which is the hyperbola from ch00.it02 with $K = K_d$.
- **Reference points:** $[L]/K_d = 0.1, 1, 10, 100$ gives about 9%, 50%, 91%, 99%.

**Causal edges**

- Smaller $K_d$ → less ligand needed for half occupancy → **tighter** binding.
- More matching contacts → more negative $\Delta G^\circ$ → exponentially smaller $K_d$ ($\approx$ tenfold per 5.7 kJ/mol).
- Missing even a few contacts → large loss of affinity → **specificity** against look-alikes.
- Weak individual contacts → ligands constantly leave and return → binding is **dynamic**, never permanent.
- Same $K_d$ can come from fast on/fast off or slow on/slow off: $K_d$ gives equilibrium occupancy, not speed.

**Boundary conditions**

- Hyperbola requires one independent site, equilibrium, and free ligand ≈ total ligand.
- Cooperative proteins (several interacting sites) deviate from this curve.
- $K_d$ values and per-contact energies quoted here are order-of-magnitude illustrations, and real values depend on the system.
