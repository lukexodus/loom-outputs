## Speciation: When Gene Pools Separate

### Advance Organizer

**Where this fits.** So far in this chapter, each force you met (mutation, selection, drift, gene flow, non-random mating) changed allele frequencies *inside one population's gene pool*. A gene pool is the full set of alleles carried by a population's breeding members. This unit asks what happens when one gene pool is cut into two.

**The problem it solves.** Dogs of wildly different shapes still interbreed, but a horse and a donkey produce only sterile offspring. What makes two groups separate "kinds," and how does one kind become two?

**Three new ideas** (each is built from a concrete case below):

1. **Divergence after gene flow stops:** two cut-apart gene pools drift apart over time.
2. **Reproductive isolation:** traits of the organisms themselves that keep genes from passing between groups, even when the groups live together.
3. **Biological species concept:** a way of defining a "kind" by who can exchange genes.

**One-sentence refreshers.**

- *Meiosis (ch07.it01):* meiosis halves the chromosome number and reshuffles alleles through independent assortment and crossing over, so every gamete is a new mix.
- *Shapes of selection (ch08.it03):* selection can push a trait one way, hold it in the middle, or split it, depending on which alleles raise reproductive success locally.
- *Gene flow, mating, mutation (ch08.it05):* gene flow carries alleles between populations and pulls their gene pools together, while mutation keeps adding brand-new alleles.

> [!question] Entry Prediction  
> A single population of leaf beetles fills one valley. A lava flow splits the valley into a north half and a south half, and no beetle can cross it. The two halves then reconnect, and the beetles meet again.
>
> - **Scenario 1:** the reconnection happens after only 10 generations.
> - **Scenario 2:** the reconnection happens after 100,000 generations.
>
> For each scenario, predict whether the two groups merge back into one gene pool or stay distinct. Write your guess and one reason before opening the answer.

> [!check]- Answer & Why  
> **Scenario 1: they merge.** On the day of the split, both halves held the same alleles at the same frequencies. Ten generations is too short for many differences to build up, so when contact returns, gene flow quickly blends them.
>
> **Scenario 2: they *may* stay distinct, but it is not guaranteed.** Over 100,000 generations, each side collects its own changes. If any of those changes affect mate choice or hybrid health, gene flow stays near zero after contact.
>
> The lava flow did not make a new species. It only stopped gene flow. The differences that pile up *during* the separation decide the outcome.

### Intuition to Formalism (Concreteness Fading)

#### Stage 1, Concrete: the valley beetles

Day one after the split: north (**Pool A**) and south (**Pool B**) hold identical allele frequencies. They are one gene pool that happens to be cut in two.

Early beetle embryos need a two-protein complex built from protein X and protein Y. In the ancestral beetles, **codon 4 of X** touches **codon 3 of Y**. Both are alanine (Ala), a small non-polar amino acid, with a little room to spare.

Use this lookup table for every trace in this unit (mRNA codons, read 5'→3').

| mRNA codon | Amino acid | Side chain (what matters here) |
| --- | --- | --- |
| AUG | Met | start codon; sets the reading frame |
| GAA | Glu | negatively charged |
| AAA | Lys | positively charged |
| CUG | Leu | non-polar, large |
| GCU, GCC | Ala | non-polar, small |
| GUU | Val | non-polar, one size bigger than Ala |
| GGU | Gly | smallest side chain (one hydrogen) |
| UAA, UGA | stop | ends the protein |

**Worked Example 1: a tolerable change in each pool.**

**Step 1. Baseline.** Both pools carry the same ancestral alleles. A template strand is written 3'→5', so reading it left to right gives the letters that pair with the coding strand. The mRNA matches the coding strand, with U in place of T.

```text
Gene X, ancestral allele
coding strand   5'-ATG GAA CTG GCT AAA TAA-3'
template strand 3'-TAC CTT GAC CGA TTT ATT-5'
mRNA            5'-AUG GAA CUG GCU AAA UAA-3'
protein         Met - Glu - Leu - Ala - Lys - stop      (codon 4 = Ala)

Gene Y, ancestral allele
coding strand   5'-ATG AAA GCT CTG GAA TGA-3'
template strand 3'-TAC TTT CGA GAC CTT ACT-5'
mRNA            5'-AUG AAA GCU CUG GAA UGA-3'
protein         Met - Lys - Ala - Leu - Glu - stop      (codon 3 = Ala)
```

**Step 2. Pool A mutates gene X.** Coding-strand codon 4 changes from GCT to GTT. This is one base (C→T) in the middle of the codon. The mRNA codon becomes GUU, so Ala becomes Val, which is a **missense** change. The reading frame is untouched. Val is only slightly bigger than Ala, and Y's pocket has room, so X-Val still fits next to Y-Ala. Suppose this allele spreads through all of Pool A by drift.

**Step 3. Pool B mutates gene Y.** Y codon 3 changes from GCT to GTT, giving Ala→Val. Y-Val fits next to X-Ala, so this allele also spreads through all of Pool B. Each pool's beetles are healthy, because each change was only ever "tested" beside an Ala partner.

**Step 4. Contact and hybrids.** Pool A beetles are X-Val/X-Val with Y-Ala/Y-Ala. Pool B beetles are X-Ala/X-Ala with Y-Val/Y-Val. An F1 hybrid (the offspring of an A×B cross) is X-Val/X-Ala and Y-Ala/Y-Val. Its cells can still build working Val+Ala and Ala+Ala complexes, so it is healthy, as a simplifying assumption.

The trouble comes in the F2, the offspring of two F1 hybrids. An F2 embryo can build only the clashing **Val+Val** complex when it is Val/Val at **both** genes. Each Punnett square gives $\tfrac14$ for Val/Val. Assume the two genes sit on different chromosomes, so they assort independently. The AND rule then gives:

$$
\tfrac14 \times \tfrac14 = \tfrac1{16}
$$

Of 160 F2 embryos, the expected failures are $160 \times \tfrac1{16} = 10$. With $k$ independent clashing pairs, the survival fraction is $(15/16)^k$. For $k=2$ this is $225/256 \approx 88\%$.

**The key insight:** no beetle was ever "tested" with Val at both positions, because gene flow was cut off before the two changes could meet. Biologists call this a *Dobzhansky–Muller incompatibility*, after two of the researchers who described it.

#### Stage 2, Representational: the same story as a picture and tables

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 350" role="img" aria-labelledby="sp-t sp-d" font-family="sans-serif" font-size="13">  
<title id="sp-t">Barrier splits one gene pool; differences accumulate; contact test (svg_diagram)</title>  
<desc id="sp-d">Top: one gene pool with gene flow. Middle: a barrier divides it into Pool A and Pool B, each changing on its own path. Bottom: the barrier disappears and the groups meet, with the question of whether they mate and leave fertile offspring. Time runs downward.</desc>  
\<style\>text{fill:currentColor;stroke:none}\</style\>  
<line x1="20" y1="20" x2="20" y2="325" stroke="currentColor" stroke-width="1.5" marker-end="url(#sp-ah)" />  
<text x="10" y="172" text-anchor="middle" transform="rotate(-90 10 172)" font-size="12">time</text>  
<ellipse cx="330" cy="40" rx="175" ry="27" fill="none" stroke="currentColor" stroke-width="2" />  
<text x="330" y="37" text-anchor="middle" font-weight="bold">One gene pool</text>  
<text x="330" y="54" text-anchor="middle" font-size="11">gene flow + meiosis mix alleles every generation</text>  
<line x1="255" y1="64" x2="195" y2="124" stroke="currentColor" stroke-width="1.5" marker-end="url(#sp-ah)" />  
<line x1="405" y1="64" x2="465" y2="124" stroke="currentColor" stroke-width="1.5" marker-end="url(#sp-ah)" />  
<line x1="330" y1="84" x2="330" y2="222" stroke="currentColor" stroke-width="4" stroke-dasharray="8 5" />  
<text x="330" y="240" text-anchor="middle" font-weight="bold">barrier: gene flow = 0</text>  
<ellipse cx="170" cy="165" rx="115" ry="40" fill="none" stroke="currentColor" stroke-width="2" />  
<text x="170" y="153" text-anchor="middle" font-weight="bold">Pool A</text>  
<text x="170" y="169" text-anchor="middle" font-size="11">own new mutations</text>  
<text x="170" y="184" text-anchor="middle" font-size="11">drift + local selection</text>  
<ellipse cx="490" cy="165" rx="115" ry="40" fill="none" stroke="currentColor" stroke-width="2" />  
<text x="490" y="153" text-anchor="middle" font-weight="bold">Pool B</text>  
<text x="490" y="169" text-anchor="middle" font-size="11">own new mutations</text>  
<text x="490" y="184" text-anchor="middle" font-size="11">drift + local selection</text>  
<line x1="150" y1="205" x2="190" y2="274" stroke="currentColor" stroke-width="1.5" marker-end="url(#sp-ah)" />  
<line x1="510" y1="205" x2="470" y2="274" stroke="currentColor" stroke-width="1.5" marker-end="url(#sp-ah)" />  
<text x="330" y="268" text-anchor="middle" font-size="12">barrier gone: groups meet</text>  
<ellipse cx="215" cy="300" rx="90" ry="24" fill="none" stroke="currentColor" stroke-width="2" />  
<text x="215" y="304" text-anchor="middle">Group A</text>  
<ellipse cx="445" cy="300" rx="90" ry="24" fill="none" stroke="currentColor" stroke-width="2" />  
<text x="445" y="304" text-anchor="middle">Group B</text>  
<line x1="308" y1="300" x2="352" y2="300" stroke="currentColor" stroke-width="1.5" marker-start="url(#sp-ah)" marker-end="url(#sp-ah)" />  
<text x="330" y="292" text-anchor="middle" font-size="11">mate?</text>  
<text x="330" y="342" text-anchor="middle" font-size="12">Merge or stay distinct? Depends on whether they mate and whether hybrids are fertile.</text>  
</svg>

**Differences pile up with time.** Use the rule *expected count = opportunities × rate*. The toy rate below is illustrative: 1 lasting difference per 50 generations between the two pools.

| Generations apart | Expected lasting differences (= generations ÷ 50) | What renewed contact would look like |
| --- | --- | --- |
| 10 | 0.2 | Essentially the same gene pool; they merge. |
| 1,000 | 20 | Differences exist, but each is a small chance of touching mating or hybrid health. Merging is still likely. |
| 100,000 | 2,000 | Many chances for a mate mismatch or a hybrid clash. Isolation is plausible, not guaranteed [Inference]. |

**Barriers multiply.** Cross-group gene flow must pass several stages in a row. Assuming the stages are independent, the AND rule multiplies their pass rates. These numbers are illustrative.

| Stage | Pass rate (relative to a within-group pair) |
| --- | --- |
| Before fertilization: a cross-group pair mates and the egg is fertilized | 0.10 |
| After fertilization: the hybrid embryo survives to adulthood | 0.50 |
| After fertilization: the hybrid adult is fertile | 0.20 |
| **All three (AND rule)** | $0.10 \times 0.50 \times 0.20 = 0.010$ |

**Worked Example 2: will they merge?** Let $m$ be the fraction of each group's gene pool that would come from the other group each generation. Suppose contact would give $m = 0.20$ with no barriers.

1. *Effective $m$ with the barriers above:* $0.20 \times 0.010 = 0.002$.
2. *One-generation update.* Pool A's allele frequency becomes $p_A' = (1-m)p_A + m\,p_B = p_A - m(p_A - p_B)$. Pool B gains the same amount.
3. *The gap shrinks by a fixed factor.* With gap $D = p_A - p_B$, $D' = D(1-2m)$.
4. *Evaluate with* $p_A = 0.90$, $p_B = 0.10$, so $D_0 = 0.80$:

| Generations after contact | Gap, no barriers ($\times 0.6$ each generation) | Gap, with barriers ($\times 0.996$ each generation) |
| --- | --- | --- |
| 0 | 0.80 | 0.80 |
| 1 | 0.48 | 0.797 |
| 5 | 0.062 | 0.784 |

Without barriers, the pools have nearly blended after 5 generations. With barriers, they barely moved. This simple model leaves selection out. Over hundreds of generations even a trickle of gene flow would blend the pools, so real isolation also relies on selection removing the clashing allele combinations [Inference].

#### Stage 3, Abstract: three rules

1. **Divergence after gene flow stops.** When gene flow is zero, each gene pool changes along its own path. Expected differences $\approx$ generations × rate of lasting change. A barrier only *starts* this clock.
2. **Reproductive isolation.** This is any trait of the *organisms* that reduces successful gene exchange between groups, and it persists when the groups live side by side. It acts **before fertilization** (the groups don't mate, or gametes don't fuse) or **after fertilization** (hybrid embryos die, or the hybrids are sterile). *Pre* means before and *post* means after; the *zygote* is the first cell formed when egg and sperm fuse. The overall strength is the product of the stage pass rates.
3. **Biological species concept.** A species is a group of populations whose members actually or potentially interbreed and produce fertile offspring, and which are reproductively isolated from other such groups.

**Faded Example A (minnows, Pool C and Pool D).** Gene P and gene Q touch, as X and Y did. P codon 3 faces Q codon 2. Both are Gly, which has the smallest possible side chain. Ala fits beside Gly but not beside another Ala. The ancestral alleles are:

- P: coding strand `5'-ATG CTG GGT TAA-3'`
- Q: coding strand `5'-ATG GGT CTG TAA-3'`

Pool C's mutation changes P codon 3 from GGT to GCT. Pool D's mutation changes Q codon 2 from GGT to GCT.

> [!question] Faded Example A: your turn  
> (a) Write the ancestral template strand and mRNA for gene P, then its protein.  
> (b) Give the mRNA codon and amino acid for Pool C's P allele, and classify the mutation.  
> (c) Why are F1 hybrids healthy, and what fraction of F2 embryos has only Ala+Ala at this contact?  
> (d) Out of 320 F2 embryos, how many do you expect to fail?

> [!check]- Answer & Why  
> (a) The template is `3'-TAC GAC CCA ATT-5'`. The mRNA is `5'-AUG CUG GGU UAA-3'`, giving Met–Leu–Gly–stop. Each template triplet pairs base-for-base with the coding strand, and U replaces T in the mRNA.  
> (b) GGU→GCU is a one-base missense change (Gly→Ala). The frame and the stop codon are unchanged.  
> (c) The F1 is heterozygous at both genes, so it still makes working Gly+Ala pairings. An F2 embryo has only Ala+Ala when it is Ala/Ala at both genes: $\tfrac14\times\tfrac14=\tfrac1{16}$, by the AND rule for independent genes.  
> (d) $320 \times \tfrac1{16} = 20$ embryos. The structure is the same as in Worked Example 1: each change worked in its own pool, and neither was ever tested alongside the other.

**Faded Example B (crickets, Pool E and Pool F).** This one is a before-fertilization barrier. A female's receptor protein (gene R, codon 3) must bind a male's song protein (gene S, codon 2). Binding happens only when the two residues have opposite charges, because opposite charges attract. These are the mRNAs (codons 1–4, 5'→3'):

```text
R, Pool E: AUG CUG AAA UAA        S, Pool E: AUG GAA CUG UAA
R, Pool F: AUG CUG GAA UAA        S, Pool F: AUG AAA CUG UAA
```

> [!question] Faded Example B: your turn  
> Translate all four, then decide for each of the four female×male crosses (E×E, F×F, E♀×F♂, F♀×E♂) whether binding occurs. What kind of barrier is this, and what do you predict on renewed contact?

> [!check]- Answer & Why  
> Pool E: receptor Lys (+), song protein Glu (−). Pool F: receptor Glu (−), song protein Lys (+).
>
> - E♀×E♂: + meets −, so they bind.
> - F♀×F♂: − meets +, so they bind.
> - E♀×F♂: + meets +, so they repel.
> - F♀×E♂: − meets −, so they repel.
>
> This is a **before-fertilization** barrier (mate recognition). On contact, females mate only with their own pool's males, so gene flow stays near zero even if hybrids would be perfectly healthy.
>
> A puzzle remains: either change *alone* would break its own pool's matching. [Inference] Plausible routes are a small founder group where chance carried both changes, or intermediate stages where females tolerated broader songs. The trace only checks the end states.

### First-Principles Mechanism & Misconceptions

**Why differences accumulate (causal links).**

1. Mutations arise **by chance in each pool**, not because the beetles "need" them. The replica-plating evidence from earlier showed this.
2. Which new alleles spread depends on **drift** (luck, strongest in small groups such as a founder group; see ch08.it04) and on **selection** if the two environments differ.
3. Gene flow is what normally erases differences. Meiosis (ch07.it01) reshuffles alleles *within* a pool only. With a barrier, nothing carries Pool A's new alleles into Pool B.
4. Every allele is therefore tested only against the alleles of its **own** pool. Untested combinations can clash in hybrids (after fertilization). Mate signals can also drift out of match (before fertilization).
5. Isolation is a **by-product** of divergence. Nothing aims at it.

**Contact decision procedure.**

```mermaid
flowchart TD
  A["Two separated groups meet again"] --> B{"Do they accept each other as mates?"}
  B -- "Rarely or never" --> F["Before-fertilization barrier holds: gene flow stays near zero"]
  B -- "Yes, freely" --> C{"Do hybrid offspring survive and breed?"}
  C -- "Yes, fully" --> D["Gene flow resumes: the gene pools merge into one"]
  C -- "Weak or sterile" --> E["After-fertilization barrier: few alleles cross, groups stay distinct"]
```

**Boundary conditions: when the biological species concept fails or bends.**

- **Asexual organisms.** A bacterium divides by splitting, with no mate. The "who can interbreed" test has nothing to measure.
- **Fossils.** Nobody can watch extinct animals mate or test their hybrids.
- **Hybridization.** Isolation comes in degrees. Some species pairs, such as polar bears and brown bears, produce occasional fertile hybrids in the wild and are still treated as distinct.
- **Plant polyploidy.** *Polyploid* means a cell with extra full sets of chromosomes. Isolation can arise in **one generation** with no geographic split. The trace below uses a toy plant with 2 kinds of chromosome.

| Step | Chromosome copies (kind 1, kind 2) | Result |
| --- | --- | --- |
| Normal diploid gametes | (1, 1) | Fertile |
| Meiosis fails; two such gametes fuse | (4, 4) | A **tetraploid** (4 copies of each kind) |
| Tetraploid gamete (2, 2) + diploid gamete (1, 1) | (3, 3) | A **triploid** offspring |
| Triploid meiosis: 3 copies can only split 2:1 per kind | Each gamete gets 1 or 2 of each kind, at random | Balanced only if every kind gets the same count |

Each kind gets 1 or 2 copies with probability $\tfrac12$ each, and the kinds assort independently. For $k=2$ kinds, the chance both get 1 (or both get 2) is $2 \times (\tfrac12)^2 = \tfrac12$. The new tetraploid can still cross with other tetraploids, so it is isolated from its diploid parents almost at once. This is a simplified model.

> [!question] Misconception 1: Predict  
> A student says: "A beetle in the south pool slowly turns into a member of a new species during its own lifetime." Predict what is wrong with this claim before opening the answer.

> [!check]- Answer & Why  
> **Refute.** An individual's alleles are fixed at fertilization. A *somatic* mutation (in body cells), such as an Ala→Val change in one gut cell, never reaches the gametes. Even a *germline* mutation changes one gamete, and the child still belongs to the same interbreeding pool as its parents. A species is a relationship among *groups* (who exchanges genes with whom), so no single beetle has the property.
>
> **Repair.** Populations change and individuals do not. A "first member of a new species" is never a single transformed organism. Gene pools drift apart gradually, and the isolation builds across generations.

> [!question] Misconception 2: Predict  
> A student says: "The moment the lava flow split the valley, two species existed." Use Scenario 1 from the Entry Prediction to say what would happen if the lava channel were bridged a week later.

> [!check]- Answer & Why  
> **Refute.** On day one both pools hold identical allele frequencies. If the barrier vanished a week later, the beetles would mix as one gene pool, because no isolating differences had appeared yet.
>
> **Repair.** A barrier is only the *starting condition*. Speciation needs two things: no gene flow, and time during which mutation, drift, and selection build differences that matter for mating or hybrid health. Those differences are not directed by need, so no amount of "wanting" to adapt speeds them up.

### Contrasting Cases

| Case | What separates gene flow after contact | Outcome | Lesson |
| --- | --- | --- | --- |
| **1. Valley beetles, 100,000 generations** | Mate mismatch and/or hybrid clash | Distinct | Accumulated differences created isolation. |
| **2. Valley beetles, 10 generations** (non-example of speciation) | Nothing; the barrier was physical only | Merge | A barrier without divergence is not isolation. |
| **3. Horse × donkey** | After fertilization: the mule is healthy but sterile, because the horse and donkey chromosome sets don't pair evenly at meiosis | Distinct | Mating success does not equal gene flow. |
| **4. New tetraploid plant** | After fertilization: triploid offspring are nearly sterile | Distinct from diploid parents in one generation | Isolation can arise instantly, without a barrier. |
| **5. Labrador × Poodle** (non-example of isolation) | None; hybrids are fully fertile | One species | Big differences in appearance do not mean isolation. |
| **6. Soil bacteria lineages** | No mating at all | Concept does not apply | Species concept boundary: asexual reproduction. |

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> (a) After a barrier splits a gene pool, what has changed on day one and what has not? (b) Name the three processes that create differences between the separated pools. (c) Why can a hybrid clash arise even though every allele worked fine in its own pool?

> [!check]- Answer & Why  
> (a) Gene flow has stopped, but the allele frequencies are still identical. The barrier starts the divergence clock and does not do the diverging itself.  
> (b) Mutation (chance new alleles), drift (chance changes in which alleles spread), and selection (when the environments differ).  
> (c) Each allele was only ever tested against its own pool's alleles. Combining untested alleles, as in a Val+Val contact, can break a protein complex.

> [!question] 2. Discrimination  
> Label each scenario as **before fertilization**, **after fertilization**, or **not reproductive isolation**:  
> (a) Two cricket groups share a meadow, and females ignore the other group's song.  
> (b) A river separates two mouse populations.  
> (c) Hybrid embryos from a fish cross die early in development.  
> (d) A horse×donkey cross yields a healthy but sterile mule.  
> (e) Two fish groups spawn in the same pond, but one group's sperm cannot enter the other's eggs.

> [!check]- Answer & Why  
> (a) Before fertilization (mate recognition). (b) **Not** reproductive isolation: a river is a physical barrier, and if it disappears the mice mix. Isolation must be a trait of the organisms. (c) After fertilization. (d) After fertilization (hybrid sterility). (e) Before fertilization: the gametes never fuse, so no zygote forms.

> [!question] 3. Novel transfer: merge or stay distinct?  
> Groups G and H have pass rates of 0.5 (mating), 0.4 (hybrid survival), and 0.5 (hybrid fertility). Without barriers, contact would give $m = 0.30$. Allele frequencies are $p_G = 0.70$ and $p_H = 0.20$. Assume no selection or drift acts on this allele. Compute the effective $m$, the new $p_G$ after one generation, and the gap after 10 generations. Do the groups stay distinct?

> [!check]- Answer & Why  
> Effective $m = 0.30 \times (0.5\times0.4\times0.5) = 0.30 \times 0.10 = 0.03$. Then $p_G' = 0.70 - 0.03\times0.50 = 0.685$. The gap shrinks by $1-2(0.03) = 0.94$ per generation, so $D_{10} = 0.50 \times 0.94^{10} \approx 0.27$. The gap halves in about 11 generations.
>
> This isolation is too weak to keep the groups distinct for long. They would blend within tens of generations unless extra barriers or selection against hybrids keep removing crossing alleles.

> [!question] 4. Novel codon trace (two lake-snail populations)  
> The template strands (3'→5') of a short gene are:
>
> - Pool G: `3'-TAC TTT CGA GAC ATT-5'`
> - Pool H: `3'-TAC TTT CGG GAC ATT-5'`
>
> The table gains one row: GCC codes for Ala. (a) Give each pool's mRNA and protein. (b) Classify the change. (c) Could Pool H's change contribute to a Val+Val-style clash? (d) What if H's template codon 3 were CAA instead of CGG?

> [!check]- Answer & Why  
> (a) Pool G: `5'-AUG AAA GCU CUG UAA-3'`, giving Met–Lys–Ala–Leu–stop. Pool H: `5'-AUG AAA GCC CUG UAA-3'`, giving Met–Lys–Ala–Leu–stop.  
> (b) CGA→CGG gives mRNA GCU→GCC, a **synonymous (silent)** change.  
> (c) No. The protein is identical, so no side-chain clash can arise from the amino acids. (Silent changes can occasionally matter through other routes, but not through protein shape.)  
> (d) CAA gives mRNA GUU, which is Val. That is the same missense Ala→Val change as in the worked example, and it could contribute to a clash if the partner protein also changes in the other pool.

> [!question] 5. Spiral links  
> (a) *Drift (ch08.it04):* Pool B began from 12 founder beetles. Pool A kept 5,000 breeders. Which pool's allele frequencies are more strongly affected by drift, and why does that speed up divergence? (b) *Meiosis (ch07.it01):* A triploid plant has 3 kinds of chromosome with 3 copies of each. What fraction of its gametes get the same number of copies of every kind?

> [!check]- Answer & Why  
> (a) Pool B drifts more. Random sampling of gametes causes bigger swings in a small group, so each pool takes its own random path and the pools separate faster.  
> (b) Each kind gets 1 or 2 copies with probability $\tfrac12$ each. All three kinds match with probability $2 \times (\tfrac12)^3 = \tfrac14$. With 10 kinds this falls to $(\tfrac12)^9 = 1/512 \approx 0.2\%$, which is why triploids are nearly sterile.

### Retention Anchors

**Lean primitives**

- Gene flow = 0 starts divergence, and divergence grows with time.
- Reproductive isolation is a trait of organisms, measured as the product of stage pass rates.
- Biological species: groups that can exchange genes, isolated from other such groups.

**Causal edges**

- Barrier → no gene flow → separate mutation, drift, selection → differences accumulate → untested allele combinations → mate mismatch or hybrid failure → isolation.
- Contact result = effective gene flow versus the forces keeping pools different. The gap shrinks by $(1-2m)$ per generation.

**Refuted misconceptions**

- Individuals do not become new species. Gene pools diverge, and species are about relationships among groups.
- A barrier does not instantly make two species. It only stops gene flow; time and differences do the rest.

**Boundaries.** The species concept fails for asexual organisms and fossils. Hybridization occurs. Plant polyploidy can isolate a lineage in one generation.

**Next unit (ch08.it07):** reading the accumulated differences in DNA sequences to ask how living groups are related.
