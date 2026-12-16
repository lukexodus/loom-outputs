## Substitutions: Silent, Missense, Nonsense

> [Inference] **This label covers the whole unit, which contains inferences.** The short genes are invented for practice, and severity rankings are predictions from rules of thumb, not measurements. Codon meanings and the named real-world examples come from established genetics.

### Advance Organizer

**Goal:** Given a one-base change in a gene, trace it from DNA to mRNA to protein, name its type, and predict how serious it is likely to be.

A **substitution** replaces one base pair with a different one. No base is added or removed, so the DNA stays the same length.

We need these four ideas first, because each is one step of the trace:

- **Template strand:** RNA polymerase reads the template strand, so the mRNA matches the other (coding) strand, with U in place of T.
- **Reading frame:** Starting at AUG, the ribosome reads the mRNA in non-overlapping groups of three bases called **codons**, until it reaches a stop codon.
- **Shape and function:** A protein's amino-acid sequence influences how it folds, and its shape affects what it can do.
- **Origin of mutations:** A copying error or DNA damage that is not repaired before it is fixed into both strands becomes a mutation.

**When this procedure applies:** one base is substituted inside the stretch of a gene that is read as codons (the **coding region**).

> [!question] Readiness Check  
> A template strand reads 3'-TAC-5'. What is the mRNA codon, and which amino acid does it specify?

> [!check]- Answer & Why  
> The mRNA is 5'-AUG-3', which specifies methionine (Met), the usual start. RNA pairs with the template antiparallel: A with U, T with A, C with G. If this was hard, review template-directed transcription before going on.

> [!question] Entry Prediction  
> Here is the coding strand of a tiny gene:
>
> `5'-ATG CTG GAA AAG TGG GGC TAA-3'`
>
> Bases are numbered from 1, starting at the first A. Three separate copies each get one change:
>
> - Edit A: base 6, G → A
> - Edit B: base 8, A → T
> - Edit C: base 10, A → T
>
> Predict: will all three change the protein equally?

> [!check]- Answer & Why  
> No. Each edit changes one base, but what matters is what the **new codon means**. One edit keeps the same amino acid, one swaps it for another, and one ends the protein early. Counting changed bases is the naive step that fails.

### Conceptual Why + Worked Example

#### Why one base can have three different outcomes

Think of a lookup table in which several spellings can point to the same entry. Changing a letter may give:

- another spelling of the same word ("gray" → "grey")
- a different word ("cat" → "hat")
- a full stop in the middle of a sentence

The cell's lookup table is the **genetic code**. There are 64 codons but only 20 standard amino acids plus stop signals, so several codons share a meaning.

In this table, **N** means any of U, C, A or G.

| 1st base ↓, 2nd base → | U | C | A | G |
| --- | --- | --- | --- | --- |
| **U** | UUU, UUC Phe; UUA, UUG Leu | UCN Ser | UAU, UAC Tyr; UAA, UAG **Stop** | UGU, UGC Cys; UGA **Stop**; UGG Trp |
| **C** | CUN Leu | CCN Pro | CAU, CAC His; CAA, CAG Gln | CGN Arg |
| **A** | AUU, AUC, AUA Ile; AUG Met | ACN Thr | AAU, AAC Asn; AAA, AAG Lys | AGU, AGC Ser; AGA, AGG Arg |
| **G** | GUN Val | GCN Ala | GAU, GAC Asp; GAA, GAG Glu | GGN Gly |

Each amino acid has a side chain, the part that differs from one amino acid to another:

| Side-chain class | Amino acids |
| --- | --- |
| Nonpolar (tends to avoid water) | Ala, Val, Leu, Ile, Met, Phe, Trp, Pro |
| Polar, uncharged | Ser, Thr, Asn, Gln, Tyr, Cys |
| Positively charged | Lys, Arg, His (only sometimes charged) |
| Negatively charged | Asp, Glu |
| Special case | Gly (very small and flexible) |

#### The procedure

```mermaid
flowchart TD
    A["One base substituted in the coding region"] --> B["Find the codon; write old and new mRNA codons"]
    B --> S{"Is the old codon the start or a stop?"}
    S -- Yes --> X["Special case: see Boundary Conditions"]
    S -- No --> C{"Does the new codon mean stop?"}
    C -- Yes --> N["Nonsense"]
    C -- No --> D{"Same amino acid as before?"}
    D -- Yes --> Y["Synonymous (silent)"]
    D -- No --> M["Missense"]
```

#### Start with the normal gene

```text
bases        1-3  4-6  7-9  10-12  13-15  16-18  19-21
coding  5'   ATG  CTG  GAA  AAG    TGG    GGC    TAA   3'
template 3'  TAC  GAC  CTT  TTC    ACC    CCG    ATT   5'
mRNA    5'   AUG  CUG  GAA  AAG    UGG    GGC    UAA   3'
protein      Met  Leu  Glu  Lys    Trp    Gly    stop
```

This gives a **peptide** (a short chain of amino acids) six units long.

#### Edit A: base 6, G → A

1. **Find the codon.** 6 ÷ 3 = 2, so it is codon 2. *Why:* each codon takes three bases.
2. **Rewrite it.** Coding CTG → CTA, template GAC → GAT, mRNA CUG → CUA. *Why:* the fixed mutation changes both DNA strands, and the mRNA copies the change.
3. **Look up both.** CUG is Leu, and CUA is also Leu.
4. **Classify.** This is a **synonymous (silent) substitution**: the codon changes but the amino acid does not.

Result: Met–Leu–Glu–Lys–Trp–Gly, the same as before.

#### Edit B: base 8, A → T

1. **Find the codon.** 8 ÷ 3 is about 2.7. Round up to codon 3.
2. **Rewrite it.** Coding GAA → GTA, template CTT → CAT, mRNA GAA → GUA.
3. **Look up both.** GAA is Glu, and GUA is Val.
4. **Classify.** This is a **missense substitution**: one amino acid is replaced by a different one.
5. **Compare side chains.** A negatively charged side chain has become a nonpolar one. *Why this matters:* it can disrupt the interactions that hold the protein's shape or let it bind a partner.

Result: Met–Leu–**Val**–Lys–Trp–Gly.

A real case is **sickle-cell disease**. In the human β-globin gene, GAG → GTG swaps Glu for Val. The new nonpolar patch on the surface lets hemoglobin molecules that have released their oxygen stick together into long fibres, which distort red blood cells.

#### Edit C: base 10, A → T

1. **Find the codon.** 10 ÷ 3 is about 3.3. Round up to codon 4.
2. **Rewrite it.** Coding AAG → TAG, template TTC → ATC, mRNA AAG → UAG.
3. **Look up both.** AAG is Lys, and UAG is stop.
4. **Classify.** This is a **nonsense substitution**: an amino-acid codon becomes a stop codon.
5. **Trace translation.** A release factor acts at UAG and frees the chain. *Why:* the ribosome ends there, so the later codons are not translated, even though they are still in the mRNA.

Result: Met–Leu–Glu.

#### Rank them

[Inference] If this protein needs its full length and its original Glu to work, the likely order of severity is **C > B > A**. C removes half the chain, B changes one chemical property, and A leaves the sequence unchanged.

> [!question] Checkpoint  
> Without looking back, explain why Edit A changes the DNA and mRNA but not the protein.

> [!check]- Answer & Why  
> CUG and CUA are two codons for the same amino acid, leucine. The code has this **redundancy**. It often shows up at the third base, where some tRNAs can also pair less strictly (wobble pairing). "Often" is not "always", as the next example shows.

### Faded Example

Use the same normal gene. Each edit is separate.

> [!question] Fill the Gaps  
> **Edit D: base 15, G → A**
>
> 1. Codon number: 15 ÷ 3 = 5
> 2. mRNA codon: UGG → ____
> 3. Meaning: Trp → ____
> 4. Type: ____
> 5. Peptide: ____
>
> **Edit E: base 11, A → G** (less help this time)
>
> 1. Codon and mRNA change: ____
> 2. Type and side-chain comparison: ____
>
> **Then:** which is likely more severe, and why?

> [!check]- Answer & Why  
> **Edit D:** UGG → **UGA**, so Trp → **stop**. It is **nonsense**, and the peptide is Met–Leu–Glu–Lys. This change is at a third base and is far from silent, so always look it up.
>
> **Edit E:** 11 ÷ 3 rounds up to codon 4. AAG → AGG changes Lys → Arg. It is **missense**, but both side chains are positively charged.
>
> [Inference] D is likely more severe: it removes the last two amino acids, while E swaps one for a chemically similar one. E could still matter if that exact lysine does a specific job, because Arg has a different shape.

### Boundary Conditions & Failure Modes

#### Misconception 1: "A synonymous change can never affect phenotype"

"Silent" describes **only the amino-acid sequence**. Other cell machinery also reads the nucleotides.

- **Splicing can change.** Some sequences inside exons help the splicing machinery recognize them. In the human *SMN2* gene, a C → T difference in exon 7 (compared with its near-twin *SMN1*) still spells phenylalanine. Yet it causes exon 7 to be left out of most *SMN2* mRNAs.
- **Protein production can change.** Some codons are read more slowly than their synonyms, often because the matching tRNA is scarcer. In some genes this affects how much protein is made or how it folds.

#### Misconception 2: "Every mutation is harmful"

Many substitutions have no detectable effect, and some help under particular conditions. For example, certain missense changes in the bacterial ribosome protein gene *rpsL* let cells survive the antibiotic streptomycin.

The antibiotic does not instruct the cell to make the useful change. The change arises without regard to need, and the drug affects which cells survive.

#### Where the method breaks or needs care

| Situation | What to do |
| --- | --- |
| You put template-strand letters into the codon table | Convert to mRNA first. The table reads mRNA. |
| The edit changes the start codon AUG | Do not stop at "missense". Translation may fail to start at the normal place. |
| A stop codon becomes another stop | The protein sequence is unchanged, so it is synonymous. |
| A stop codon becomes an amino-acid codon | None of the three labels fits. Translation runs past the normal end. |
| The edit lies in an intron or a promoter | These labels do not apply, but the edit can still matter. |
| Two edits hit one codon | Apply both before looking up the codon. |
| The gene is in a mitochondrion | Check which code applies. In human mitochondria, UGA means Trp. |

#### Severity is not fixed by the label

A missense change can range from undetectable to destructive. A nonsense change very near the normal end may remove little. In eukaryotic cells, many mRNAs with an early stop are also destroyed by a quality-control system, so little of the short protein builds up.

### Exit Check (Unassisted Problem & Transfer)

Do both without looking at the worked examples. You may use the codon and side-chain tables.

> [!question] Problem: Trace and Classify  
> A tiny gene has this **template** strand:
>
> `3'-TAC GTC TTC CCA ATA ATC-5'`
>
> (a) Write the coding strand, mRNA and peptide.
>
> (b) Trace and classify each separate edit. Positions are numbered along the coding strand.
>
> - E1: coding base 6, G → A
> - E2: coding base 11, G → A
> - E3: on the **template** strand, the base paired with coding position 15 changes from A to C

> [!check]- Answer & Why  
> **(a)** Coding: 5'-ATG CAG AAG GGT TAT TAG-3'. mRNA: 5'-AUG CAG AAG GGU UAU UAG-3'. Peptide: Met–Gln–Lys–Gly–Tyr.
>
> **E1:** CAG → CAA, Gln → Gln. **Synonymous**, because both codons mean Gln.
>
> **E2:** GGU → GAU, Gly → Asp. **Missense**. A tiny flexible residue is replaced by a larger, negatively charged one.
>
> **E3:** A template C pairs with G, so coding base 15 changes T → G. The mRNA codon goes UAU → UAG. **Nonsense**, giving Met–Gln–Lys–Gly. If you wrote a C into the mRNA, you skipped the strand conversion.

> [!question] Transfer: Rank and Defend  
> An enzyme normally has 300 amino acids. An Asp in its active site is essential for catalysis. Rank these separate edits from most to least likely severe, and give reasons.
>
> - P: codon 12 becomes a stop
> - Q: codon 299 becomes a stop
> - R: the essential Asp becomes Val
> - S: a synonymous change in the middle of the gene
>
> Then state what you **cannot** promise about S.

> [!check]- Answer & Why  
> [Inference] A sound ranking is **P ≥ R > Q > S**.
>
> - **P** leaves only 11 amino acids, so the enzyme is essentially missing.
> - **R** removes a side chain required for catalysis. The full-length protein may be made but be inactive, so ranking R level with P for activity is reasonable.
> - **Q** loses only the last two amino acids. This is often tolerated, unless that tail is needed for folding, stability or delivery to the right place.
> - **S** keeps the amino-acid sequence.
>
> You cannot promise that S has **no effect**, because splicing, translation speed or the amount of protein could change. Testing the mRNA and protein would settle it.
>
> The key lesson: type alone does not set the rank. A missense change (R) can outrank a nonsense change (Q).

**Move on when** you can classify all of E1–E3 correctly and defend your ranking using what changed and where.

### Retention Anchors

**Decision triggers**

- Same amino acid: **synonymous**
- Different amino acid: **missense**
- Amino acid becomes stop: **nonsense**

**Invariants**

- A substitution keeps the DNA length the same.
- The label compares what the old and new codons mean.
- The label describes the sequence change. Phenotype is a further prediction.

**Common traps**

- "Third base, so it must be silent." Look it up.
- "Silent, so it is harmless." Check the boundary conditions.
- "Nonsense always beats missense." Check where it falls and what the missense change hits.
- "I can read the template strand directly." Write the mRNA first.

**One-line routine:** locate, rewrite, look up, classify, then justify severity.
