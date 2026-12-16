## Chapter 8 Synthesis: Evolution and Integrated Prediction

This chapter built one chain of reasoning: **a DNA change appears, the environment decides what it is worth, and populations change through selection, chance, movement, and separation.** The sections below link the units, separate the ideas that are easy to confuse, and make you switch between them.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    MUT["Mutation: random and undirected, can exist before any need"] --> VAR["Heritable variation in the gene pool"]
    VAR --> TRAIT["Trait difference, via protein or expression, in one environment"]
    ENV["Environment or perturbation"] --> TRAIT
    ENV --> PHYS["Physiological response: same DNA, cell clock, not inherited"]
    PHYS -.->|"capacity is heritable, response is not"| VAR
    TRAIT --> FIT["Relative fitness: unequal reproductive success"]
    FIT --> SEL["Selection: directional, stabilizing, disruptive, or heterozygote advantage"]
    SEL --> FREQ["Allele frequency change across generations"]
    DRIFT["Drift: random sampling of gene copies, strongest when n is small"] --> FREQ
    FLOW["Gene flow and mutation pressure"] --> FREQ
    MATING["Non-random mating, e.g. inbreeding"] --> GENO["Genotype proportions: who holds copies together, p unchanged"]
    FREQ --> GENO
    FREQ --> POOL["Gene pool differences between populations"]
    BARRIER["Barrier: gene flow stops"] --> POOL
    POOL --> ISO["Reproductive isolation: product of stage pass rates"]
    ISO --> SPEC["Separate biological species"]
    POOL --> SEQ["Accumulated sequence differences"]
    SEQ --> TREE["Tree: shared derived letters, outgroup, fewest changes"]
    SEQ --> CONSTRAINT["Few amino-acid-changing differences means constraint"]
    TREE --> DESCENT["Common descent"]
```

**How to read it.** Everything flows down from mutation. Selection, drift, and gene flow all feed the same box, allele frequency. Inbreeding is the exception: it only rearranges genotypes. A perturbation can act on two clocks, a fast cell clock and a slow generation clock, and only the slow one is evolution.

### Side-by-Side Discrimination Table

| Pair | Use A when… | Use B when… | Failure mode if confused |
| --- | --- | --- | --- |
| **Mutation** vs **selection** | A is the source of new DNA variants. It is random with respect to need. | B is the filter. It changes how common existing variants are, depending on the environment. | "Bacteria mutate because they need resistance." Resistant cells can exist before exposure, as replica plating shows. |
| **Selection** vs **drift** | Fitness differences are real and the population is large. Frequency moves in a consistent direction on average. | Sampling luck dominates: small $n$, or selection weak compared with $1/n$. There is no direction and no "need." | Calling every change adaptation, or assuming a good new allele always wins. It can be lost by chance. |
| **Gene flow** vs **mutation pressure** | Alleles arrive from another breeding pool: $p' = (1-m)p_{\text{resident}} + m\,p_{\text{source}}$. | Alleles are converted into each other inside one pool: $p' = p - \mu p + \nu q$. This is usually slow. | Assuming a tiny change in $p$ came from migration when it was mutation, or the reverse. |
| **Inbreeding (non-random mating)** vs **selection** | Pairings differ from chance but alleles are not favored. $p$ is unchanged and heterozygotes drop. | Genotypes differ in transmission, so $p$ changes. | Concluding that inbreeding creates harmful alleles. It only pairs up existing ones. |
| **Physiological response** vs **evolutionary change** | Existing gene products go up or down in one cell with the sequence unchanged. It ends when the signal ends (cell clock). | Variant frequencies shift across generations, requiring variation, differential reproduction, and time. | Treating a remembered expression mark or a quick adjustment as evolution. |
| **Heterozygote advantage** vs **directional selection on a recessive** | The carrier beats both homozygotes. A rare allele rises and a common one falls, giving a stable middle. | One homozygote is least fit. The recessive allele declines, slowly when rare because carriers shelter it. | Predicting that a harmful allele vanishes quickly, or that "the best" genotype breeds true. |
| **Barrier** vs **reproductive isolation** | A is a physical or ecological cause that stops gene flow. | B is a trait of organisms: the product of stage pass rates (mating, hybrid survival, hybrid fertility). | Declaring two species the moment a river forms. Time and differences must still accumulate. |
| **Shared derived letter** vs **private change** | Two or more lineages carry the same changed letter, so it is informative for grouping. | A change in one lineage only. It adds one change to every tree and never helps choose. | Counting all differences as evidence for relatedness. |
| **Silent differences** vs **amino-acid-changing differences** | Silent changes are roughly neutral, so drift decides their fate. | Amino-acid-changing differences face selection. Fewer than the ~3 in 4 expected means constraint. | Reading constraint from tiny counts, or assuming silent means exactly neutral. |
| **Evidence for what a variant does** vs **evidence for why it spread** | Experiments test the variant's effect on molecule, cell, and organism. | Fitness in a particular environment, plus ruling out drift, flow, and mutation, supports an explanation for spread. | Assuming that a function that makes sense must have been selected. |

### Interleaved Practice Set

> [!question] **Problem 1: A hidden recessive in two population sizes**  
> A recessive allele *a* has frequency $q = 0.20$. Fitnesses are $w_{AA} = 1$, $w_{Aa} = 1$, $w_{aa} = 0.5$. Assume random mating.  
> **(a)** Find $q'$ after one generation of selection.  
> **(b)** Use $\sqrt{p(1-p)/n}$ to find the typical one-generation drift miss when the population has $n = 50$ gene copies, and again when $n = 5000$. Compare each with the selection change.  
> **(c)** What share of *a* copies sits in carriers, and why does that matter for the speed of response?

> [!check]- Answer & Why  
> **(a)** Zygotes: $AA = 0.64$, $Aa = 0.32$, $aa = 0.04$. Mean fitness: $\bar{w} = 0.64 + 0.32 + 0.04(0.5) = 0.98$. Then $q' = (q^2 w_{aa} + pq\,w_{Aa})/\bar{w} = (0.02 + 0.16)/0.98 \approx 0.184$. That is a drop of only about 0.016, even though *aa* has half the fitness.  
> **(b)** $n = 50$: $\sqrt{0.2 \times 0.8/50} \approx 0.057$, about 3.5× larger than the selection step. Drift can easily overpower this selection. $n = 5000$: $\sqrt{0.16/5000} \approx 0.0057$ (10× smaller for 100× more copies), and selection is about 3× larger than the chance miss, so the direction is reliable.  
> **(c)** Under Hardy–Weinberg proportions the share in carriers is $p = 0.8$. Eighty percent of *a* copies sit in *Aa* individuals, where they are not exposed to the fitness cost. That is why selection against a rare recessive is slow.  
> **Conditional claim:** *If* fitnesses stay constant and the population is large, *then* $q$ falls slowly. *Revise if* $q$ jumps erratically, which points to drift in a small population.

> [!question] **Problem 2: Two islands, a land bridge, and then a gap**  
> Allele *A* has $p = 0.9$ on Island 1 and $p = 0.3$ on Island 2. Each generation, a fraction $m = 0.1$ of each breeding pool comes from the other island.  
> **(a)** Find both new frequencies and the new gap. By what factor did the gap shrink?  
> **(b)** A habit of sibling mating begins on Island 1. Does $p$ change? What does change?  
> **(c)** Later the land bridge sinks and $m = 0$. Hybrid crosses pass stages with rates: mate acceptance 0.8, hybrid survival 0.5, hybrid fertility 0.5. Are these now separate species?

> [!check]- Answer & Why  
> **(a)** Island 1: $0.9(0.9) + 0.1(0.3) = 0.84$. Island 2: $0.9(0.3) + 0.1(0.9) = 0.36$. The gap went from 0.60 to 0.48, a factor of $0.8 = 1 - 2m$. Gene flow makes the populations more alike.  
> **(b)** $p$ does not change. Sibling mating changes who holds the copies together: fewer heterozygotes and more homozygotes, so recessive alleles are exposed. It creates no new alleles.  
> **(c)** The pass-rate product is $0.8 \times 0.5 \times 0.5 = 0.20$, so 20% of attempted crosses get through every stage. Isolation is real but incomplete. Gene flow $= 0$ only starts divergence, and the gap now has time to grow through separate mutation, drift, and selection. Calling them species depends on how isolated they have become and whether hybrids still exchange genes. The barrier alone does not decide it.

> [!question] **Problem 3: Who is the sister lineage, and is the gene constrained?**  
> Three living lineages (P, Q, R) and an earlier-branching outgroup (O) have these letters at six sites:
>
| Site | O | P | Q | R |
| --- | --- | --- | --- | --- |
| 1 | A | G | G | A |
| 2 | C | T | T | C |
| 3 | G | G | A | A |
| 4 | T | T | T | C |
| 5 | A | A | G | A |
| 6 | C | T | C | C |
>
> **(a)** Which sites are informative, and which pair does each support?  
> **(b)** Count total changes for the trees ((P,Q),R), ((Q,R),P), and ((P,R),Q).  
> **(c)** How secure is the result?  
> **(d)** In a coding gene, P and R differ at 12 positions: 8 silent and 4 amino-acid-changing. What does this suggest?

> [!check]- Answer & Why  
> **(a)** Sites 1 and 2 are informative: P and Q share a changed letter that O and R lack, so both support (P,Q). Site 3 is informative: Q and R share a changed letter, so it supports (Q,R). Sites 4, 5, and 6 are private changes (one lineage only) and cannot help choose.  
> **(b)** ((P,Q),R): sites 1 and 2 need 1 change each, site 3 needs 2, and the three private sites need 1 each, for a total of **7**. ((Q,R),P): $2 + 2 + 1 + 3 = $ **8**. ((P,R),Q): $2 + 2 + 2 + 3 = $ **9**. The fewest-changes rule picks ((P,Q),R).  
> **(c)** Weakly. The margin is a single extra change, with only 2 informative sites against 1. Short sequences give few informative sites, so one more change could flip the tree. Repeated mutation at the same site can also mimic shared ancestry, and the outgroup is only a proxy for the ancestral letters. More agreeing informative sites would make the tree more secure.  
> **(d)** About 3 in 4 changes are expected to alter an amino acid, which is about 9 of 12. Observing only 4 suggests **constraint**: selection removed many amino-acid-changing mutations, while silent ones, being roughly neutral, were left to drift. With counts this small, treat it as a hint, not a conclusion.

> [!question] **Problem 4: Fast response, slow evolution**  
> A drug is added to a bacterial flask. Within minutes, cells turn up an existing efflux-pump gene. Separately, about 1 cell in a million carries a nonsense mutation in the pump's repressor gene, so the pump is always on. Under the drug, $w_R = 1$ and $w_S = 0.1$. (These numbers are invented.)  
> **(a)** Which change is physiological and which is evolutionary? Is the quick speed-up inherited?  
> **(b)** Starting at 1 resistant per million sensitive cells, how many generations until the ratio R : S reaches 1 : 1?  
> **(c)** The drug is removed and the resistant cells now have a 2% cost ($w_R = 0.98$, $w_S = 1$). Roughly how many generations until R : S falls from 1 : 1 to 1 : 2?  
> **(d)** Name two reasons real reversal might stall.

> [!check]- Answer & Why  
> **(a)** Turning up the pump is a **physiological response**: same sequence, a cell-clock change in amount, ending when the signal ends. The repressor mutation is **evolutionary raw material**. It arose randomly before the drug and is passed to descendants. The *capacity* to respond is heritable, but the response itself is not.  
> **(b)** The ratio multiplies by $w_R/w_S = 10$ each generation, so it goes $10^{-6} \to 10^{-3} \to 1$ in **6 generations**.  
> **(c)** The ratio multiplies by 0.98 each generation. Solving $0.98^n = 0.5$ gives $n \approx 0.693/0.0202 \approx$ **34 generations**. A strong pressure acts fast and a small cost acts slowly: rise fast, fall slow.  
> **(d)** Any two of these: the remaining variation may be lost or fixed by drift or a bottleneck; compensatory mutations can erase the cost; gene flow or transfer (e.g., resistance genes on plasmids) can resupply resistance. In real work, the fitness values would be measured, not assumed.

### Novel Transfer Challenge

> [!question] **Beetles on a new lava field**  
> On Mountain H, a flightless-looking beetle has a recessive allele *a* for pale color at $q = 0.90$. A storm carries 10 beetles (20 gene copies) to a newly cooled dark lava field, Mountain N. By chance the founders carry 16 copies of *a*, so $q = 0.80$. On dark rock, birds find pale beetles more easily: $w_{AA} = 1$, $w_{Aa} = 1$, $w_{aa} = 0.7$. The colony later grows to thousands. Each generation, a small fraction $m = 0.05$ of N's breeding pool is replaced by beetles from H (where $q = 0.90$).  
> **(a)** Explain why founders can differ from the source population, and give the typical miss for 20 gene copies from H.  
> **(b)** Predict $q'$ after one generation of selection on N, and compare the step with the drift miss for the founders. How does the comparison change when $n$ is 2000 copies?  
> **(c)** After many generations, N's resident $q = 0.30$. Find the change from selection alone and from gene flow alone. Which is larger, and what does that predict for the long run?  
> **(d)** Write a conditional claim and name one observation that would make you revise it.

> [!check]- Answer & Why  
> **(a)** This is a **founder effect**: a small random sample of gene copies becomes the new starting point. The typical miss from H is $\sqrt{0.9 \times 0.1/20} \approx 0.067$. The founders' 0.80 is 0.10 below H, about 1.5 typical misses, so it is quite plausible and needs no special cause. The shift persists after regrowth.  
> **(b)** Zygotes at $q = 0.8$: $AA = 0.04$, $Aa = 0.32$, $aa = 0.64$. $\bar{w} = 0.04 + 0.32 + 0.64(0.7) = 0.808$. $q' = (0.64 \times 0.7 + 0.16 \times 1)/0.808 = 0.608/0.808 \approx 0.75$, a drop of about 0.05. Drift for the founders is $\sqrt{0.8 \times 0.2/20} \approx 0.089$, so selection is only about half the chance wobble and both matter early on. At $n = 2000$ the drift miss is $\sqrt{0.16/2000} \approx 0.009$, and selection is about 5× larger, so selection dominates once the colony is large.  
> **(c)** At $q = 0.30$ ($p = 0.7$): $AA = 0.49$, $Aa = 0.42$, $aa = 0.09$. $\bar{w} = 0.49 + 0.42 + 0.063 = 0.973$. $q' = (0.063 + 0.21)/0.973 \approx 0.281$, a fall of about 0.019. Gene flow: $0.95(0.30) + 0.05(0.90) = 0.33$, a rise of 0.03. Gene flow is larger, so $q$ rises from 0.30. Near $q \approx 0.35$–$0.4$, the two roughly balance. So selection will **not** drive *a* to zero: the pale allele is held in the population by gene flow and by being hidden in carriers.  
> **(d)** **Conditional claim:** *If* fitnesses on dark rock stay constant, the colony stays large, and migration from H continues at about 5%, *then* $q$ on N should fall from 0.80 and settle at a middle value (roughly 0.35–0.4 in this simple approximation) rather than reach zero. *Revise if* $q$ keeps falling to zero (gene flow lower than assumed or an additional cost to pale), swings erratically (drift, so the colony is effectively smaller than its headcount), or fitness values change with the birds or the rock. Also remember that a pale allele's effect on color is an experimental question, and that evidence for what it does is not automatically evidence for why it spread. If migration stopped for a long time, N and H would diverge through separate mutation, drift, and selection. Calling them separate species would require measuring isolation by stage pass rates, and a tree built from their sequences would still place them as sister lineages because the founders came from H.
