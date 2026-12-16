## Segregation, Crosses, and Dominance

### Advance Organizer

**Goal:** Given two parents' genotypes for a single gene, compute the probability of each genotype and phenotype in their child. Then explain from enzyme amounts why one working copy of a gene is often enough.

**Prerequisites (one-line refreshers):**

- **Chance as proportion (ch00.it05):** A probability is the long-run share of times an outcome occurs. Independent events combine with the AND rule (multiply), and mutually exclusive outcomes combine with the OR rule (add).
- **Loss or gain of function (ch05.it05):** A change in a gene can leave its product unable to do its job (loss) or give it a new activity (gain). The sickle-cell chain traced a one-base change through hemoglobin shape, red-cell shape, and the person.
- **Meiosis (ch07.it01):** Meiosis separates the two members of each homologous pair so that every gamete (egg or sperm) receives one copy of each chromosome pair.

**New terms (3):**

- **Homozygous:** the two copies of a gene in one individual are the same allele.
- **Heterozygous:** the two copies are different alleles.
- **Segregation:** the two copies in a heterozygote separate into different gametes. A Punnett square is the grid that tracks which gametes can combine.

**Dominance** is a fourth idea that follows from these. It describes which phenotype the heterozygote shows, and we will explain it as a dose effect.

**When this applies:** one gene, two alleles, a trait you can score as present or absent. Section 5 lists where it breaks.

> [!question] Entry Prediction  
> A gene encodes an enzyme. The working allele is $E$ and a nonfunctional allele is $e$. Two parents are both healthy, and each has one $E$ and one $e$ (they are called **carriers**: heterozygotes with one working and one nonfunctional copy).
>
> 1. Can this couple have a child who lacks working enzyme entirely?
> 2. If they have exactly 4 children, do you predict exactly 1 affected child?

> [!check]- Answer & Why
>
> 1. **Yes.** Each parent passes on one of their two copies. A child gets $e$ from both parents with probability $\tfrac12 \times \tfrac12 = \tfrac14$. Neither parent needed to be affected, because one working copy kept each of them healthy.
> 2. **Not necessarily.** The $\tfrac14$ is a chance for each child, and each child's chance is independent of the others. "Exactly 1 in 4" is only the most likely single outcome (about 42%). It is not guaranteed. The full table is in the next section.

---

### Conceptual Why + Worked Example

#### Step 0: Molecule level (what is an $e$ allele?)

Take a toy gene with 5 codons. The working allele $E$ gives this coding strand and mRNA (codon table lookup: AUG = Met, GCU = Ala, UGG = Trp, AAA = Lys, UAG = stop):

|  | Sequence (5'→3') | Translation |
| --- | --- | --- |
| $E$ coding strand | `ATG GCT TGG AAA TAG` |  |
| $E$ mRNA | `AUG GCU UGG AAA UAG` | Met–Ala–Trp–Lys, then stop |
| $e$ coding strand | `ATG GCT TGA AAA TAG` | (one base changed: `TGG`→`TGA`) |
| $e$ mRNA | `AUG GCU UGA AAA UAG` | Met–Ala, then stop at codon 3 |

The change is a **nonsense substitution**. The ribosome stops after 2 amino acids, so the chain is far too short to fold into a working active site. This is a **loss-of-function allele**. A real enzyme has hundreds of codons, but the logic is identical.

#### Step 1: Genotype → enzyme dose → phenotype

The next table uses illustrative numbers. Each working copy makes 1 unit of enzyme, and the body needs at least 0.5 unit to clear the enzyme's substrate. This is a production-versus-removal balance.

| Genotype | Type | Working copies | Enzyme (units) | Phenotype |
| --- | --- | --- | --- | --- |
| $EE$ | homozygous | 2 | 2 | substrate cleared: unaffected |
| $Ee$ | heterozygous (carrier) | 1 | 1 | still above 0.5: unaffected |
| $ee$ | homozygous | 0 | 0 | substrate accumulates: affected |

**Dominance is exactly this pattern.** The allele whose phenotype shows in the heterozygote is called **dominant** ($E$ here), and the other is **recessive** ($e$). The names label a *phenotype relationship*. They are a consequence of enzyme dose exceeding the body's need, not a property of the allele itself.

#### Step 2: Segregation (gametes from a carrier)

In an $Ee$ parent, meiosis separates the two homologs, so each gamete receives one copy. In the long run half of the gametes carry $E$ and half carry $e$.

```mermaid
flowchart TD
  P1["Parent 1: Ee"] -->|"1/2"| G1E["gamete E"]
  P1 -->|"1/2"| G1e["gamete e"]
  P2["Parent 2: Ee"] -->|"1/2"| G2E["gamete E"]
  P2 -->|"1/2"| G2e["gamete e"]
  G1E --> EE["EE  (1/4)"]
  G2E --> EE
  G1E --> Ee1["Ee  (1/4)"]
  G2e --> Ee1
  G1e --> Ee2["eE  (1/4)"]
  G2E --> Ee2
  G1e --> ee["ee  (1/4)"]
  G2e --> ee
```

#### Step 3: The Punnett square

Rows are Parent 1's gametes and columns are Parent 2's. Each cell is one equally likely pairing.

|  | **E** (½) | **e** (½) |
| --- | --- | --- |
| **E** (½) | $EE$ (¼) | $Ee$ (¼) |
| **e** (½) | $eE$ (¼) | $ee$ (¼) |

**Check with the probability rules.** For $EE$, AND rule: $\tfrac12\times\tfrac12=\tfrac14$. For a heterozygote, there are two exclusive routes ($E$ from Parent 1 and $e$ from Parent 2, or the reverse), so OR rule: $\tfrac14+\tfrac14=\tfrac12$.

#### Step 4: Read off both ratios

- **Genotype probabilities:** $EE:Ee:ee = \tfrac14 : \tfrac12 : \tfrac14$, a 1:2:1 ratio.
- **Phenotype probabilities:** unaffected = $EE$ or $Ee$ = $\tfrac14+\tfrac12=\tfrac34$, affected = $ee$ = $\tfrac14$, a 3:1 ratio.

#### Step 5: Per-child chance, not a guarantee

Each child is an independent trial with $P(\text{affected})=\tfrac14$. For a family of 4:

| Affected children | Probability | Working |
| --- | --- | --- |
| 0 | 81/256 ≈ 0.316 | $(\tfrac34)^4$ |
| 1 | 108/256 ≈ 0.422 | 4 orderings × $\tfrac14(\tfrac34)^3$ |
| 2 | 54/256 ≈ 0.211 | 6 orderings × $(\tfrac14)^2(\tfrac34)^2$ |
| 3 | 12/256 ≈ 0.047 | 4 orderings × $(\tfrac14)^3\tfrac34$ |
| 4 | 1/256 ≈ 0.004 | $(\tfrac14)^4$ |

Zero affected children is about as likely as one, and the table sums to 256/256. A small family is a small sample, and sampling variation means it routinely misses 3:1. The ratio emerges only over many offspring.

#### Two misconceptions refuted

**"Dominant alleles are stronger, better, or more common."**

- **Stronger:** In the table above, $E$ is dominant only because 1 unit of enzyme already exceeds the 0.5 needed. Nothing about the allele is "forceful".
- **Better:** The allele that causes Huntington's disease is dominant and harmful. Dominance says nothing about benefit.
- **More common:** Dominance is about the heterozygote's phenotype. How many people carry an allele is a separate question, and some dominant alleles are rare.

**"A 3:1 ratio guarantees three of every four children show the trait."** Refuted by the Step 5 table. The 3:1 is a per-child probability, not a quota.

---

### Faded Example

A carrier ($Ee$) has children with an affected partner ($ee$).

|  | **?** | **?** |
| --- | --- | --- |
| **e** | ? | ? |
| **e** | ? | ? |

> [!question]
>
> 1. What two gametes can the $Ee$ parent make, and with what probabilities? What gametes can the $ee$ parent make?
> 2. Fill in the square, then state the genotype probabilities and the phenotype probabilities.
> 3. Can any child be $EE$? Explain using the gametes.

> [!check]- Answer & Why
>
> 1. The $Ee$ parent makes $E$ (½) and $e$ (½) by segregation. The $ee$ parent has only $e$ to give, so every gamete is $e$ (probability 1).
> 2. Columns are $E$ and $e$ from the carrier, and both rows are $e$. All four cells are $Ee, ee, Ee, ee$. Genotypes: $Ee = \tfrac12$, $ee=\tfrac12$. Phenotypes: unaffected (carriers) = ½, affected = ½.
> 3. **No.** $EE$ would require an $E$ from the affected parent, who has none. A child can only receive what a parent's gametes contain.

---

### Boundary Conditions & Failure Modes

The simple dominant/recessive picture assumes **one gene, two alleles, and a phenotype read through an enzyme dose threshold**. It breaks in these cases:

| Situation | What changes | Result |
| --- | --- | --- |
| **Incomplete dominance** | The body needs more than 1 working copy's output, so the heterozygote falls short | Heterozygote shows an intermediate phenotype, and the 1:2:1 genotype ratio shows up in phenotypes |
| **Codominance** | Both alleles make working but different products and both are detectable | Heterozygote shows both (e.g., human blood type AB) |
| **Dominant-negative allele** | The mutant product interferes with the normal product | One mutant copy can cause the trait. Example: if a protein is a dimer of two subunits and half the subunits are mutant, only $\tfrac12\times\tfrac12=\tfrac14$ of dimers are fully normal |
| **Gain-of-function allele** | The mutant gains a harmful new activity | Dose is not the explanation, and one copy suffices |

Further failure modes:

- **Unknown parental genotypes.** A parent counts as a carrier only if the evidence says so, such as a previously affected child or a direct test. Do not assume it.
- **Small families.** Expect variation around the predicted proportions.
- **Gene identity.** This unit treats one gene at a time. A trait that does not track a single gene needs a different model (next unit).

---

### Exit Check (Unassisted Problem & Transfer)

> [!question]  
> **Unassisted problem.** Two carriers ($Ee \times Ee$) plan a family.
>
> 1. What is the probability a given child is a carrier?
> 2. What is the probability a given child is affected?
> 3. What is the probability that two children are both unaffected?
> 4. Among their *unaffected* children, what fraction are carriers?
>
> **Transfer.** A different enzyme $G$ gives 1 unit per working copy, but the body needs at least 1.5 units to be fully healthy (anything less causes a deficiency whose severity grows with the shortfall). Parents are both $Gg$.  
> 5. Predict the phenotype of $GG$, $Gg$, and $gg$ children and their probabilities.  
> 6. Is $G$ "dominant"? Explain.

> [!check]- Answer & Why
>
> 1. **½** (two routes to $Ee$, OR rule: ¼ + ¼).
> 2. **¼** (AND rule: $e$ from both parents).
> 3. **9/16** (each child unaffected with ¾, independent children so $\tfrac34\times\tfrac34$).
> 4. **2/3.** Of the four equally likely cells, three are unaffected ($EE$, $Ee$, $eE$), and two of those are carriers. Knowing the child is unaffected removes the $ee$ cell from consideration.
> 5. $GG$: 2 units ≥ 1.5, fully healthy (¼). $Gg$: 1 unit < 1.5, mild deficiency (½). $gg$: 0 units, severe deficiency (¼). Phenotype ratio **1:2:1** (incomplete dominance).
> 6. **Not in the simple sense.** One copy no longer reaches the threshold, so the heterozygote differs from $GG$. Dominance depends on the dose the phenotype requires, not on the allele alone.

---

### Retention Anchors

**Decision triggers**

- Two heterozygous parents → draw the 2×2 grid before answering anything.
- "Probability of a child with X" → AND rule within one child. "Probability of a family pattern" → AND across independent children, OR across exclusive orderings.
- "Why is a carrier healthy?" → compare the carrier's enzyme dose against the body's threshold.

**Invariants**

- Each gamete carries one copy of each gene (segregation).
- Each child is an independent trial.
- Genotype ratios (1:2:1) and phenotype ratios (3:1) are different ratios of the same four cells.

**Error traps**

- "Dominant = strong/good/common" → dominance is a phenotype relationship from dose.
- "3:1 means three of every four children" → it is a per-child probability, and small families vary widely.
- "Carriers are partly affected" → only if the threshold is not met. Check the dose first.
- "The $Ee$ parent's children must be half $Ee$" → proportions emerge over many children, not within a single family.
