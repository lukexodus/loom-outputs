## Signals, Stress, and Control After Transcription

### Advance Organizer

**Where you are:** Chapter 6, Gene Regulation. You know how cells decide which genes to transcribe.

**Two refreshers:**

- A protein's folded shape determines its function, and conditions such as heat can disturb that shape.
- Eukaryotic transcription factors (proteins that control transcription) bind DNA sites, including distant enhancers, and act in combinations.

**Problem this unit solves:** How does an event such as a rise in temperature reach a gene? And once an mRNA exists, what decides how much working protein results?

**The idea to carry forward:** an expression level is a balance between **production** and **removal**. A cell can change either side.

| New term | Plain meaning |
| --- | --- |
| Signal | A change the cell can respond to |
| Sensor | The molecule whose behavior first changes because of the signal |
| Signal relay | A chain of molecular changes carrying that information to a target |
| Kinase | An enzyme that adds a phosphate group to a molecule, often a protein |
| Half-life | Time for half of an existing pool to be destroyed, if nothing replaces it |

### Entry Prediction

> [!question] Entry Prediction  
> Human cells move from 37 °C to 42 °C. Soon they contain much more mRNA for HSP70, a **chaperone** (a protein that helps other proteins fold). Predict:
>
> 1. Has the DNA sequence of the *HSP70* gene changed?
> 2. What could detect the heat?
> 3. When the cells return to 37 °C, will the extra HSP70 protein vanish at once?

> [!check]- Answer & Why
>
> 1. **No.** The gene was already there. Its transcription rate rose.
> 2. **The chaperone system itself is a major sensor.** Heat unfolds proteins, which occupies chaperones and releases a transcription factor they were restraining.
> 3. **No.** Existing protein remains until it is removed, at a pace set by its half-life.

### Concrete-to-Abstract Model

#### Case 1: Signal relay in heat shock

The key transcription factor is **HSF1** (heat shock factor 1). It is present *before* the heat arrives.

1. **At 37 °C:** chaperones bind HSF1 and help keep it inactive, as single molecules.
2. **Heat arrives:** many proteins partly unfold, exposing hydrophobic patches.
3. **Chaperones are drawn away:** they bind those patches, leaving HSF1 free.
4. **HSF1 assembles:** three copies join into a **trimer**.
5. **HSF1 binds DNA:** it recognizes short sequences called **heat shock elements** near its target genes. Added phosphates help tune its activity.
6. **Transcription rises:** more chaperones are made.
7. **The loop closes:** once unfolded proteins are dealt with, spare chaperones restrain HSF1 again.

```mermaid
flowchart TD
    H["Heat: 37 °C to 42 °C"] --> U["More proteins partly unfold"]
    U --> C["Chaperones are occupied"]
    C --> F["HSF1 is released"]
    F --> T["HSF1 forms a trimer"]
    T --> B["Trimer binds heat shock elements"]
    B --> M["Chaperone gene transcription rises"]
    M --> P["More chaperone protein"]
    P --> R["Unfolded protein load falls"]
    R --> S["Spare chaperones return"]
    S -.->|"restrain HSF1 again"| F
```

This is **negative feedback**: the response produces something that reduces the response.

#### The general pattern of a relay

**Signal → sensor → relay → change in a transcription factor → target genes → cell response**

A relay can change a transcription factor by:

- releasing it from a restraining partner, as with HSF1;
- having a kinase add a phosphate;
- letting a small molecule bind and alter its shape;
- protecting it from destruction.

One factor can activate many genes that carry its binding site, which coordinates a whole response.

#### Case 2: microRNA silencing

A **microRNA** (miRNA) is an RNA about 22 nucleotides long that does not code for protein. It sits in a protein complex and guides that complex to mRNAs by base pairing.

In animals, the target site is usually in the **3′ untranslated region (3′ UTR)**: the stretch of mRNA after the stop codon. Pairing is often partial. A key part is the **seed**, roughly nucleotides 2–8 counted from the miRNA's 5′ end.

A matched target is translated less, and often loses its poly-A tail sooner and is degraded. This is **silencing**. It frequently turns expression down modestly instead of fully off.

#### Case 3: Turnover of mRNA and protein

**Turnover** is the continuing destruction and replacement of molecules.

- **mRNA:** shortening the poly-A tail commonly starts its destruction.
- **Protein:** many proteins are tagged with a small protein called **ubiquitin**. A chain of these tags can send the target to the **proteasome**, a protein-cutting machine.

Suppose production of an mRNA stops completely. Compare what remains after 4 hours:

| mRNA half-life | Half-lives elapsed | Fraction remaining |
| --- | --- | --- |
| 30 minutes | 8 | $(1/2)^8 = 1/256$, about 0.4% |
| 4 hours | 1 | $1/2$, or 50% |

**Invariant:** if each molecule has a constant chance of destruction per unit time,

$$
\text{steady level} \propto \text{production rate} \times \text{half-life}
$$

The symbol $\propto$ means "is proportional to." A *steady level* is reached when production and removal match. The half-life also sets how fast the pool moves to a new level: each half-life closes half of the remaining gap.

#### Where each control acts

```mermaid
flowchart LR
    G["Gene (DNA)"] -->|"transcription control"| R["mRNA"]
    R -->|"translation control"| P["Protein"]
    P -->|"folding, modification, location"| A["Active protein"]
    R -->|"mRNA destruction"| X["Nucleotides"]
    P -->|"protein destruction"| Y["Amino acids"]
```

### Worked → Faded Practice + Misconception Repair

#### Worked Example 1: Trace a microRNA target

Here is a shortened teaching mRNA:

```plaintext
5' cap - AUG GCU GAA UGG UAA GCACUACCUCAGGA - poly-A 3'
```

The miRNA, called let-7, is:

```plaintext
5' UGAGGUAGUAGGUUGUAUAGUU 3'
```

**Step 1: Find the coding sequence.** Read codons from AUG until a stop.

| AUG | GCU | GAA | UGG | UAA |
| --- | --- | --- | --- | --- |
| Met | Ala | Glu | Trp | Stop |

*Why:* this separates the protein-coding part from the 3′ UTR.

**Step 2: Take the seed.** Nucleotides 2–8 are `GAGGUAG`.

**Step 3: Find its pairing partner.** Pair A with U and G with C, then reverse the result so it reads 5′→3′. The target is `CUACCUC`.

*Why:* paired RNA strands are antiparallel.

```plaintext
mRNA   5'  C U A C C U C  3'
| | | | | | |
let-7  3'  G A U G G A G  5'
```

**Step 4: Predict.** `CUACCUC` occurs in the 3′ UTR. When let-7 is present, expect less Met-Ala-Glu-Trp to be made.

**Step 5: Mutate the site.** Change the DNA so the mRNA reads `CUACGUC` instead.

- The seed pairing is disrupted.
- The amino-acid sequence is unchanged.
- With let-7 present, expect **more** of the same protein.
- With let-7 absent, expect little effect through this mechanism.

This is a regulatory mutation: a real DNA change that alters amount. A seed match predicts a *candidate* target; an experiment is needed to confirm that it works in a given cell.

#### Faded Example 1: Your trace

> [!question] Complete the missing steps
>
> 
>
```plaintext
mRNA:   5' cap - AUG UCU CCA AAG UGA GGACAUUCCAGC - poly-A 3'
miR-1:  5' UGGAAUGUAAAGAAGUAUGUAU 3'
```
>
> Codons: AUG = Met, UCU = Ser, CCA = Pro, AAG = Lys, UGA and UAG = Stop.
>
> 1. Write the protein, the seed (nucleotides 2–8), and the matching mRNA site.
> 2. Variant X changes the site to `ACAAUCC`. With miR-1 present, predict protein sequence and amount.
> 3. Variant Y changes the codon `AAG` to `UAG`. Is this the same kind of change?

> [!check]- Answer & Why
>
> 1. Protein: **Met-Ser-Pro-Lys**. Seed: `GGAAUGU`. Site: `ACAUUCC`, found in the 3′ UTR. It is the antiparallel complement of the seed.
> 2. **Same sequence, more protein.** The broken seed match weakens silencing, and the coding region is untouched.
> 3. **No.** It is a nonsense mutation that gives the shorter Met-Ser-Pro. It changes the product. The miRNA site is still present, so the shortened product's mRNA remains a candidate for silencing.

#### Worked Example 2: Oxygen falls

A transcription-factor subunit called **HIF-1α** is made continually. When oxygen is plentiful, oxygen-using enzymes add hydroxyl groups to it. This marks it for ubiquitin tagging and destruction, with a half-life of only a few minutes.

Predict what low oxygen does.

| Question | Reasoning |
| --- | --- |
| What senses the change? | The hydroxylating enzymes, which need oxygen |
| Which layer changes first? | Protein destruction slows |
| What follows? | HIF-1α accumulates, pairs with a partner subunit, and activates target genes |
| Is it fast? | The factor can rise quickly because it is already being made; target proteins take longer |
| Is it reversible? | Yes: restored oxygen restarts marking and destruction |
| Does DNA sequence change? | No |

**Numerical version (simplified values):** let the half-life rise from 5 to 60 minutes, with production unchanged. The steady level rises by $60/5 = 12$ times. Starting at 1 unit, the target is 12 units. After one 60-minute half-life, half the gap is closed:

$$
1 + \frac{12 - 1}{2} = 6.5 \text{ units}
$$

#### Faded Example 2: Oxygen returns

> [!question] Predict the fall  
> HIF-1α is at 12 units. Oxygen returns, the half-life immediately becomes 5 minutes again, and the final level is 1 unit. What is the level after 15 minutes? Fill in: number of half-lives → fraction of the gap remaining → level.

> [!check]- Answer & Why  
> $15/5 = 3$ half-lives. The gap remaining is $(1/2)^3 = 1/8$ of $11$ units, or about $1.4$. The level is $1 + 1.4 \approx 2.4$ units.
>
> The **new** half-life sets the speed, so the fall is much faster than the rise. Proteins already made from HIF target genes can persist after HIF-1α has fallen.

#### Misconception Repair 1

**Wrong idea:** "The environment rewrites genes so that the organism can adapt."

The two explanations make different predictions:

| Test in the same cells | If heat rewrote the gene | Signal-responsive regulation |
| --- | --- | --- |
| Sequence *HSP70* before and during heat | A response-causing sequence change appears | Sequence matches |
| Cool the cells | New expression follows the altered sequence | Transcription falls as HSF1 is restrained |

The observed pattern of the heat shock response fits regulation.

Cells given mild heat can also survive a later, stronger heat better. This looks like learning written into genes, but lingering chaperones can explain much of this temporary protection.

**Boundary:** some agents, such as certain radiation and chemicals, can damage DNA and lead to mutations. That is a different process from the regulatory response traced here. Likewise, chromatin marks can help maintain some expression states without changing the base sequence.

#### Misconception Repair 2

**Wrong idea:** "If its mRNA is present, the protein must be abundant and active."

| mRNA is present, but... | Result |
| --- | --- |
| translation is blocked | little new protein |
| protein is destroyed quickly | low protein level, as with HIF-1α in ample oxygen |
| protein is held inactive | protein present, little activity, as with HSF1 before stress |
| protein is misfolded or in the wrong place | function may be missing |

An mRNA measurement answers "Is the message here?" It does not by itself answer "How much protein is working?"

### Exit Check (Production & Transfer)

Answer from memory before opening each key.

> [!question] 1. Causal explanation  
> Explain how heat switches chaperone genes on, and how the response switches itself down, without a DNA sequence change.

> [!check]- Answer & Why  
> Heat unfolds proteins. Chaperones bind them and release HSF1. HSF1 forms trimers, binds heat shock elements, and raises transcription. The new chaperones help reduce the unfolded protein load, and spare chaperones restrain HSF1 again.
>
> The information was already in the DNA; the **activity of a regulator** changed. A complete answer includes both the activation chain and the feedback.

> [!question] 2. New perturbation  
> A drug blocks the proteasome while cells stay at 37 °C with ample oxygen. Predict what happens to HIF-1α and to heat shock genes. Name the control layer, speed, reversibility, and effect on DNA sequence.

> [!check]- Answer & Why
>
> - **HIF-1α:** protein destruction is blocked, so it accumulates, potentially within minutes to an hour. This does not guarantee full activity; some studies find that proteasome blockers impair HIF's gene activation despite the buildup.
> - **Heat shock genes:** damaged or misfolded proteins that would be destroyed accumulate and occupy chaperones. HSF1 is released and the genes turn on **without heat**. This takes longer because transcription and translation must follow.
> - **Layers:** protein turnover first, then signal-responsive transcription.
> - **Reversibility:** recovery is possible if the drug's block can be undone and the cells are not too damaged. Its pace depends on restoring destruction and on half-lives.
> - **DNA:** this regulatory response requires no sequence change.

> [!question] 3. Sequence, level, and time  
> A signal switches on a miRNA. Its target mRNA encodes an enzyme with a 24-hour protein half-life. Assume, as a simplification, that new translation stops completely and at once, and that cells do not divide.
>
> 1. How much old enzyme remains after 1 day and after 2 days?
> 2. A researcher sees almost no change after 1 hour and concludes that silencing failed. Evaluate this.
> 3. What kind of DNA change could let this mRNA escape without changing the enzyme?

> [!check]- Answer & Why
>
> 1. **50% after 1 day; 25% after 2 days.** These are one and two protein half-lives.
> 2. **The conclusion is unsupported.** Stopping translation does not destroy existing protein. One hour is a small part of its half-life. Measuring new protein synthesis would test silencing more directly.
> 3. A change in the DNA encoding the **seed-matching site in the 3′ UTR** could disrupt pairing while leaving the codons unchanged.

### Retention Anchors

**Core primitives**

- **Signal relay:** information travels from a sensor to a transcription factor.
- **microRNA silencing:** a guide RNA pairs with target mRNA and reduces its expression.
- **Turnover:** molecule levels depend on both production and destruction.

**Causal edges**

- Heat → unfolded proteins → occupied chaperones → free HSF1 → chaperone genes
- Low oxygen → less HIF-1α marking → less destruction → target genes
- Seed pairing → less translation and/or faster mRNA loss
- Longer half-life → higher steady level and slower approach to it

**Prediction routine:** What changed? What senses it? Which layer acts first? Does production or removal change? How fast? Can it reverse? Did the DNA sequence change?

**Boundary conditions**

- The environmental responses here are physiological regulation, not gene rewriting.
- The half-life rules assume a constant chance of destruction. Cell division also dilutes molecules.
- "Reversible" refers to the cell's state; a destroyed molecule must be replaced by a new one.
- A blocked mRNA may sometimes resume translation, but a degraded mRNA cannot.
- A level change does not guarantee an equal change in activity.
