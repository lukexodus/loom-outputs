## Hardy–Weinberg: The No-Change Baseline

### Advance Organizer

**Where you are.** Chapter 7, Unit 40. You have followed genes from DNA to protein, and from parents to children through meiosis and Punnett squares. Now you zoom out from one family to a whole population.

**What you already have (one-line refreshers).**

- *Chance as proportion (ch00.it05):* a probability is the long-run share of times something happens; "A **and** B" means multiplying, and "A **or** B" (when both cannot happen together) means adding.
- *Big numbers, rates, and small-sample luck (ch00.it06):* expected count = opportunities × rate, and small samples wobble around that expectation.
- *Counting alleles (ch07.it04):* an **allele frequency** is the share of all gene copies in a population that are a given allele; each person carries two copies.
- *Rearranging an equation:* to find an unknown, do the same operation to both sides until it stands alone.

**The problem this unit solves.** A doctor can see only who has a recessive condition. She cannot see the many people who carry one copy of the allele and look perfectly healthy. This unit gives you a *baseline model* that turns "how many people are affected" into "how many carry the allele." It also gives you a way to notice when a real population does **not** behave like the baseline.

> [!question] Entry Prediction  
> Picture a huge pool of all the eggs and sperm in a population. Of the gametes, 70% carry allele **A** (dominant) and 30% carry allele **a** (recessive). Gametes pair up by chance, with no regard for which allele they carry. Predict, before reading on: what fraction of newborns will be **aa**? Commit to a number and a one-sentence reason.

> [!check]- Answer & Why  
> **0.09 (9%).** Getting aa takes two independent events: the egg is *a* **and** the sperm is *a*. The AND rule multiplies: 0.3 × 0.3 = 0.09. Common wrong answers: 0.3 (confusing the allele share with the genotype share) and 0.15 (halving 0.3 as if only one parent mattered). A newborn needs an *a* from **both** parents, so the genotype is rarer than the allele.

---

### Concrete-to-Abstract Model

#### Concrete: a recessive allele you can trace to a stop codon

Take a gene whose working protein contains the amino acid tryptophan. Compare two alleles, reading the coding strand 5'→3' and transcribing to mRNA:

| Allele | Coding strand (DNA) | mRNA codons | Protein |
| --- | --- | --- | --- |
| **A** | 5'-GCC TGG AAG-3' | GCC · UGG · AAG | Ala – Trp – Lys |
| **a** | 5'-GCC TGA AAG-3' | GCC · UGA · AAG | Ala – **stop** |

One G→A change turns a tryptophan codon (UGG) into a stop codon (UGA). The *a* allele makes only a short, useless fragment, and this is a nonsense substitution. A person with **AA** makes full-dose protein. A person with **Aa** makes half-dose, which is typically enough, so we call *a* recessive (dominance as a gene-dose effect). Only **aa** people make none and show the condition.

So "how many people are aa?" is the number a doctor can count. Next we connect that to allele frequencies.

#### Representational: the gene-pool Punnett square

In ch07.it02 you crossed two **Aa** parents, where each gamete was 50% *A* and 50% *a*, and got ¼ AA, ½ Aa, ¼ aa. Now keep the same square but let the gametes be 70% *A* and 30% *a*. Write $p$ for the frequency of *A* and $q$ for the frequency of *a*. Every gamete is one or the other, so $p + q = 1$. Here $p = 0.7$ and $q = 0.3$.

|  | **Sperm A** (0.7) | **Sperm a** (0.3) |
| --- | --- | --- |
| **Egg A** (0.7) | **AA**: 0.7 × 0.7 = 0.49 | **Aa**: 0.7 × 0.3 = 0.21 |
| **Egg a** (0.3) | **Aa**: 0.3 × 0.7 = 0.21 | **aa**: 0.3 × 0.3 = 0.09 |

Each cell uses the AND rule. The two Aa cells are different, mutually exclusive ways to get the same genotype (the *A* came from the egg, or from the sperm), so the OR rule adds them: 0.21 + 0.21 = 0.42.

```mermaid
flowchart LR
  GP["Gene pool<br/>A = p = 0.7<br/>a = q = 0.3"] --> EA["Egg A: 0.7"]
  GP --> Ea["Egg a: 0.3"]
  EA -->|"Sperm A: 0.7"| AA["AA = 0.49"]
  EA -->|"Sperm a: 0.3"| Aa1["Aa = 0.21"]
  Ea -->|"Sperm A: 0.7"| Aa2["Aa = 0.21"]
  Ea -->|"Sperm a: 0.3"| aa["aa = 0.09"]
  Aa1 --> HET["Aa total = 0.42 = 2pq"]
  Aa2 --> HET
```

#### Abstract: the invariant

Replace the numbers with letters and the same arithmetic gives the **Hardy–Weinberg proportions**:

$$
p^2 + 2pq + q^2 = 1
$$

These are the genotype shares AA, Aa, and aa. They sum to 1 because they are the expansion of $(p+q)^2 = 1^2$, and the four square cells cover every possible pairing. The factor of 2 appears only because there are two ways to make a heterozygote. Check with ch07.it02: for $p = q = 0.5$ the formula gives 0.25, 0.50, 0.25, exactly your old square.

#### The equilibrium assumptions

The square gives these proportions only if the population behaves like an idealized gene pool. **Hardy–Weinberg equilibrium** means all five conditions below hold. In that case allele frequencies stay constant from generation to generation, and genotype shares follow $p^2$, $2pq$, $q^2$. For this reason it is called the *no-change baseline*.

| # | Assumption (plain words) | Why the square needs it |
| --- | --- | --- |
| 1 | No new alleles arise by mutation | Otherwise the *a* share of the pool is being altered from outside the model |
| 2 | No one moves into or out of the population | Newcomers would bring a different mix of alleles |
| 3 | The population is large | Small groups wobble by luck (sampling variation), so shares drift from $p^2$, $2pq$, $q^2$ |
| 4 | Partners pair up as if by chance for this gene | The AND-rule multiplication assumes the egg's allele and the sperm's allele are independent |
| 5 | Every genotype is equally likely to survive and have children | Otherwise the gene pool of the next generation is not a fair copy of this one |

---

### Worked → Faded Practice + Misconception Repair

#### Worked Example A: from incidence to carriers

**Setup.** A recessive condition (caused by *aa*) affects about 1 in 2,500 people. This is a rounded figure of the kind reported for cystic fibrosis in some European-ancestry populations, used here for practice. Estimate the share of people who carry one *a* and are unaffected.

| Step | Work | Why |
| --- | --- | --- |
| 1. Name what you counted | Affected = aa, so $q^2 = 1/2500 = 0.0004$ | Only aa people show the condition, and $q^2$ is the aa share |
| 2. Undo the square | $q = \sqrt{0.0004} = 0.02$ | Check: 0.02 × 0.02 = 0.0004 ✓ |
| 3. Get the other allele | $p = 1 - q = 0.98$ | Every gamete is *A* or *a*, so $p + q = 1$ |
| 4. Compute carriers | $2pq = 2 \times 0.98 \times 0.02 = 0.0392$ | Heterozygotes have two orderings, hence the 2 |
| 5. Sanity check | $0.9604 + 0.0392 + 0.0004 = 1.0000$ ✓ | The three shares must sum to 1 |
| 6. Translate | $0.0392 \approx 0.04 = 1/25$ | About **1 in 25** people carry one *a* |

**Reading the result.** Among 100,000 people, expected count = opportunities × rate gives about 3,920 carriers and 40 affected. That is roughly **98 carriers for every affected person**. A condition that looks rare is still common as an allele.

**Boundary.** Step 1 treats aa as exactly $q^2$, which is true only if the five assumptions hold. "1 in 25" is the answer *of the model*, and it is only as trustworthy as the match between model and population.

> [!question] Faded Step  
> A different recessive condition affects 1 in 10,000 people. Steps 1–2 are done for you: $q^2 = 0.0001$, so $q = 0.01$. Finish: (a) find $p$, (b) find the carrier share $2pq$ and express it as "1 in ___", (c) in 1,000,000 people, how many carriers and how many affected are expected?

> [!check]- Answer & Why  
> (a) $p = 1 - 0.01 = 0.99$.  
> (b) $2pq = 2 \times 0.99 \times 0.01 = 0.0198 \approx 0.02$, about **1 in 50**.  
> (c) Carriers: 1,000,000 × 0.0198 ≈ **19,800**. Affected: 1,000,000 × 0.0001 = **100**. About 198 carriers per affected person.  
> *Why:* the recipe is always aa share → square root → subtract from 1 → $2pq$. When $q$ is small, $p$ is close to 1, so $2pq \approx 2q$. Here $2q = 0.02$, and that shortcut matches.

#### Worked Example B: observed versus expected

**Setup.** You genotype 200 people and count AA = 98, Aa = 84, aa = 18.

1. **Count alleles to get $p$.** *A* copies = 2 × 98 + 84 = 280. *a* copies = 84 + 2 × 18 = 120. Total = 400 copies. So $p = 280/400 = 0.7$ and $q = 0.3$.
2. **Build the expected counts** with expected count = opportunities × rate: AA = 200 × 0.49 = 98, Aa = 200 × 0.42 = 84, aa = 200 × 0.09 = 18.
3. **Compare.** Observed and expected agree exactly. This sample is consistent with the baseline.

Now a second sample of 200: AA = 110, Aa = 60, aa = 30. Counting alleles again gives *A* = 220 + 60 = 280 and *a* = 60 + 60 = 120, so $p = 0.7$, $q = 0.3$, the same as before. The expected counts are therefore the same (98, 84, 18), but the observed counts are not. Heterozygotes fall short by 24 (60 against 84), and both homozygous classes are too large. Gaps of a few counts are ordinary sampling variation; a gap this size is much bigger than luck usually produces in 200 people.

> [!question] Faded Step  
> Name two different real-world situations, each breaking one of the five assumptions, that could produce the second sample's shortage of heterozygotes. Can the numbers alone tell you which one is operating?

> [!check]- Answer & Why  
> Examples: (i) **Assumption 4**: partners tend to pair up with similar genotypes, which makes homozygotes more common than the square predicts. (ii) **Assumption 4, in effect**: the sample lumps two groups that each mate mostly within themselves and have different allele frequencies, so the pooled counts show too few heterozygotes. (iii) **Assumption 5**: Aa people are less likely to survive or have children. A non-biological possibility is that the genotyping method misreads some Aa people as homozygotes.  
> *Why numbers alone cannot decide:* a mismatch tells you **that at least one assumption fails**, not **which** one. Several different causes produce the same shortage. Telling them apart needs more information, such as family records, data on separate subgroups, or survival data.

#### Misconception Repair 1: "Dominant alleles automatically become more common"

**The claim.** Because *A* is dominant, its frequency should rise each generation.

**Test it with the gene pool above.** The gametes of the next generation come from the genotypes in the table:

| Genotype | Share | Gametes it contributes |
| --- | --- | --- |
| AA | 0.49 | all *A* |
| Aa | 0.42 | half *A*, half *a* |
| aa | 0.09 | all *a* |

*A* share of the new gamete pool = 0.49 + ½(0.42) = 0.49 + 0.21 = **0.70**. In general, $p^2 + pq = p(p + q) = p \times 1 = p$. The frequency does not move, even though 91% of people (AA + Aa) show the dominant phenotype.

**The repair.** Dominance describes *how two alleles behave inside one body* (the gene-dose effect). It says nothing about how common an allele is or which way its frequency heads. A dominant allele at $p = 0.001$ is rare: only $1 - q^2 = 1 - 0.999^2 \approx 0.002$, about 0.2% of people, show it.

#### Misconception Repair 2: "Matching Hardy–Weinberg proves nothing is happening"

**The claim.** If observed genotype counts match $p^2$, $2pq$, $q^2$, no evolutionary force can be acting.

**Why it fails.** The logic runs in only one direction.

- **Mismatch → at least one assumption is broken.** This is a strong inference.
- **Match → the data are *consistent with* the baseline.** This is weak, for three reasons: (a) two forces can push in opposite directions and cancel, (b) a weak force may shift counts less than sampling variation can hide, and (c) the proportions are calculated from the allele frequencies *of the moment*, so a single snapshot looks tidy even if those frequencies are slowly changing. Only measurements across many generations can reveal change.

**Boundary.** Hardy–Weinberg is a null model. It states what we expect if nothing disturbs the gene pool, so that departures stand out. It is not a certificate that a population is undisturbed.

---

### Exit Check (Production & Transfer)

> [!question] Exit 1: Causal Explanation  
> (a) Explain, from the Punnett square, why the heterozygote share is $2pq$ and not $pq$. (b) A population has $p = 0.7$ and 91% of people show the dominant phenotype. A classmate says "the dominant allele will keep rising." Using numbers, rebut this in two sentences.

> [!check]- Answer & Why  
> (a) Aa can form two ways: *A* from the egg with *a* from the sperm (0.7 × 0.3) or *a* from the egg with *A* from the sperm (0.3 × 0.7). These are mutually exclusive, so the OR rule adds them: $pq + qp = 2pq$.  
> (b) In the next gamete pool, *A* = $p^2 + pq$ = 0.49 + 0.21 = 0.70, which is unchanged. Dominance controls which phenotype a heterozygote shows, not how frequently an allele is passed on, and under the baseline assumptions its frequency stays at $p$.

> [!question] Exit 2: Novel Application  
> A recessive condition caused by a nonsense substitution affects 1 in 40,000 newborns in a large population in which people pair up as if by chance. (a) Estimate $q$, $p$, and the carrier share, and say "about 1 in ___." (b) State one assumption on which your answer depends.

> [!check]- Answer & Why  
> (a) $q^2 = 1/40{,}000 = 0.000025$, so $q = 0.005$ (check: 0.005 × 0.005 = 0.000025). Then $p = 0.995$ and $2pq = 2 \times 0.995 \times 0.005 = 0.00995 \approx 0.01$, about **1 in 100**.  
> (b) Any of the five works, for example no one moving in or out. If a subgroup with a different $q$ moved in, the population is no longer one gene pool and the aa share would no longer equal $q^2$ for the pooled $q$.  
> *Why:* the recipe is aa share → square root → $p = 1-q$ → $2pq$, and the answer inherits whatever is wrong with the assumptions.

> [!question] Exit 3: Interpreting Observed versus Expected  
> In 500 people you count genotypes MM = 180, MN = 240, NN = 80. (a) Find $p$ (frequency of M) and $q$. (b) Compute expected counts. (c) Does the match show that no force is acting on this gene? Answer in two sentences.

> [!check]- Answer & Why  
> (a) M copies = 2 × 180 + 240 = 600; N copies = 240 + 2 × 80 = 400; total = 1,000. So $p = 0.6$, $q = 0.4$.  
> (b) MM = 500 × 0.36 = 180; MN = 500 × 0.48 = 240; NN = 500 × 0.16 = 80. All three match exactly.  
> (c) No. A match means the data are consistent with the baseline, but forces that cancel, forces too weak to show in 500 people, or slow change that a single snapshot cannot detect would all leave the same counts. Only a *mismatch* is conclusive, and what it shows is that at least one assumption fails.

---

### Retention Anchors

**Core primitives**

- $p + q = 1$ for two alleles; the genotype shares are $p^2$ (AA), $2pq$ (Aa), $q^2$ (aa), and they sum to 1.
- The shares come from the AND rule (independent gametes) and the OR rule (two ways to make Aa).
- Recipe for carriers: aa share → $q$ by square root → $p = 1 - q$ → $2pq$. Anchor: 1 in 2,500 gives $q = 0.02$ and carriers near 1 in 25.
- Expected count = number of people × expected share, compared against observed count.

**Causal edges**

- Chance pairing of independent gametes → $p^2$, $2pq$, $q^2$.
- All five assumptions hold → allele frequencies stay put (the no-change baseline).
- Mismatch between observed and expected → at least one assumption is broken (which one needs more data).
- Dominance is a gene-dose effect inside a body; it neither raises an allele's frequency nor makes it common.

**Boundary conditions**

- Carrier estimates are only as good as the assumptions for *that* population.
- A match is consistent with the baseline but does not prove that nothing is acting.
- Small samples wobble; judge gaps against sampling variation, not against exact equality.
- Next unit (ch08.it01) asks where the variation in a population comes from and what shapes it.
