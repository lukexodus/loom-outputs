## Gene Flow, Mating Patterns, and Mutation Pressure

### Advance Organizer

**Where you are.** Hardy–Weinberg is the no-change baseline: in a very large, randomly mating population with no selection, mutation, or migration, allele frequencies stay constant and genotypes settle at $p^2, 2pq, q^2$. You have already broken two of those conditions. Natural selection is unequal reproductive success tied to heritable differences, and genetic drift is chance change in a finite population.

**The problem this unit solves.** Three conditions remain to examine: no migration, random mating, and no mutation. When one fails, what moves?

| Question to ask | What it tracks |
| --- | --- |
| Did the **allele frequencies** change? | The share of each allele among all gene copies |
| Did the **genotype proportions** change? | How those copies are packaged into AA, Aa, and aa individuals |

These are different questions. Keeping them apart is the main skill here.

Throughout, one autosomal gene (a gene on a chromosome that is not a sex chromosome) has two alleles, $A$ and $a$. The frequency of $A$ is $p$, and the frequency of $a$ is $q = 1-p$.

---

> [!question] Entry Prediction  
> Commit to an answer before reading on.
>
> 1. Beetles from an island where allele $A$ is common move to an island where it is rare, and breed there. Does $p$ on the receiving island change?
> 2. A plant population switches from mating at random to fertilizing itself. Every plant still leaves the same number of seeds. Does $p$ change? Does the share of $aa$ plants change?

> [!check]- Answer & Why
>
> 1. **Yes, $p$ rises.** The newcomers add gene copies with a different mix of alleles, so the overall tally changes.
> 2. **$p$ stays the same, but the share of $aa$ rises.** Self-fertilization changes which copies end up together in one individual. It does not change how many copies of each allele are passed on.
>
> If you predicted that $p$ changes in case 2, hold on to that thought. The counting below tests it.

---

### Intuition to Formalism (Concreteness Fading)

#### Part A: Gene flow (two islands)

**Gene flow** is the transfer of alleles from one population into another population's breeding pool. A **migrant** is an individual that arrives from elsewhere. Gene flow can also happen without whole organisms moving, as when wind carries pollen.

```mermaid
flowchart LR
    N["North island<br/>p = 0.80"]
    S["South island<br/>p = 0.20"]
    N -->|"10% of South's breeders<br/>come from North"| S
    S -->|"10% of North's breeders<br/>come from South"| N
```

**Worked example: count the copies on South.** South has 1,000 breeding adults after the exchange: 900 residents and 100 arrivals. Each beetle is diploid, so it carries 2 copies.

| Group | Adults | Total copies | Frequency of $A$ | $A$ copies |
| --- | --- | --- | --- | --- |
| South residents | 900 | 1,800 | 0.20 | 360 |
| Arrivals from North | 100 | 200 | 0.80 | 160 |
| **New South pool** | **1,000** | **2,000** | **0.26** | **520** |

**Representation to rule.** Let $m$ be the fraction of the breeding population that are migrants. The new frequency $p'$ (read "p-prime", meaning "p afterwards") is a weighted average:

$$
p' = (1-m)\,p_{\text{resident}} + m\,p_{\text{source}}
$$

$$
p' = (0.90)(0.20) + (0.10)(0.80) = 0.26
$$

Rearranged, the change is $\Delta p = m\,(p_{\text{source}} - p_{\text{resident}})$, where $\Delta p$ means "change in $p$". Change is larger when **more migrants breed** or the **two populations differ more**.

**Both directions, repeated.** Assume equal island sizes, equal exchange, random mating, and no selection or drift.

| Generation | North $p$ | South $p$ | Gap | Average |
| --- | --- | --- | --- | --- |
| 0 | 0.800 | 0.200 | 0.600 | 0.50 |
| 1 | 0.740 | 0.260 | 0.480 | 0.50 |
| 2 | 0.692 | 0.308 | 0.384 | 0.50 |
| 3 | 0.654 | 0.346 | 0.307 | 0.50 |

Gene flow makes the islands **more alike**. The average does not move, because copies are being redistributed, not created.

**What about genotypes?** Suppose each group was in Hardy–Weinberg proportions before mixing.

| South adults | AA | Aa | aa |
| --- | --- | --- | --- |
| 900 residents ($p=0.2$) | 36 | 288 | 576 |
| 100 arrivals ($p=0.8$) | 64 | 32 | 4 |
| Mixed group, observed | 100 | 320 | 580 |
| Expected at $p=0.26$ | about 68 | about 385 | about 548 |

The mixed adults have **too few heterozygotes**, because two differently composed groups are standing side by side and have not yet interbred. After one round of random mating, the offspring return to $p^2, 2pq, q^2$ at the **new** $p = 0.26$.

> [!question] Faded Example A  
> A resident population has $p = 0.90$. Migrants from a source with $p = 0.40$ make up 20% of the breeders.  
> Fill in: $p' = (\_\_)(0.90) + (\_\_)(0.40) = \_\_$. What is $\Delta p$?

> [!check]- Answer & Why  
> $p' = (0.80)(0.90) + (0.20)(0.40) = 0.72 + 0.08 = 0.80$, so $\Delta p = -0.10$.
>
> The weights are the shares of the breeding pool: 80% residents and 20% migrants. $p$ falls because the source has less $A$ than the residents. Gene flow has no built-in "upward" direction.

---

#### Part B: Non-random mating

**Non-random mating** means that some pairings happen more or less often than chance would give. One form is **inbreeding**, mating between relatives. Its most extreme version is **self-fertilization** ("selfing"), where one individual supplies both gametes.

**Worked example: selfing, with equal seed output.**

```mermaid
flowchart TD
    P1["AA parents: 0.25"] -->|all| O1["AA offspring"]
    P2["Aa parents: 0.50"] -->|one quarter| O1
    P2 -->|one half| O2["Aa offspring"]
    P2 -->|one quarter| O3["aa offspring"]
    P3["aa parents: 0.25"] -->|all| O3
```

- $AA$ offspring: $0.25 + (0.50)(1/4) = 0.375$
- $Aa$ offspring: $(0.50)(1/2) = 0.25$
- $aa$ offspring: $0.25 + (0.50)(1/4) = 0.375$
- Frequency of $A$: all of $AA$ plus half of $Aa$, so $0.375 + 0.125 = 0.50$

| Generation | AA | Aa | aa | $p$ |
| --- | --- | --- | --- | --- |
| 0 | 0.25 | 0.50 | 0.25 | **0.50** |
| 1 | 0.375 | 0.25 | 0.375 | **0.50** |
| 2 | 0.4375 | 0.125 | 0.4375 | **0.50** |

Heterozygotes halve each generation, homozygotes pile up, and $p$ never moves. Milder inbreeding pushes in the same direction, only more slowly.

A second form is **assortative mating**: individuals choose partners with a similar trait. It raises homozygosity mainly at genes affecting that trait, whereas inbreeding affects genes across the whole genome.

> [!question] Faded Example B  
> Start with $AA = 0.36$, $Aa = 0.48$, $aa = 0.16$. Apply one generation of complete selfing with equal reproduction. Find the three new proportions and the new $p$.

> [!check]- Answer & Why  
> $AA = 0.36 + 0.48/4 = 0.48$. $Aa = 0.48/2 = 0.24$. $aa = 0.16 + 0.48/4 = 0.28$.
>
> $p = 0.48 + 0.24/2 = 0.60$, the same as before $(0.36 + 0.24)$. Each heterozygote passes $A$ and $a$ in equal shares, so sorting its offspring into homozygotes does not favor either allele.

**Now change one thing: unequal mating success.** When a heritable trait gets some individuals more matings than others, this is **sexual selection**. It is a kind of selection, because it changes reproductive success.

**Worked example.** There are 100 males: 25 $AA$, 50 $Aa$, 25 $aa$. Each $aa$ male gets half as many matings as each other male. All females reproduce equally, with $p = 0.50$.

1. Weight the males by success: $AA = 25$, $Aa = 50$, $aa = 12.5$, for a total of 87.5.
2. Frequency of $A$ in successful sperm: $(25 + 50/2)/87.5 \approx 0.571$.
3. Offspring get half their copies from each parent: $p' = (0.500 + 0.571)/2 \approx 0.536$.

Here $p$ **did** change, because some copies were transmitted more often than others.

---

#### Part C: Mutation pressure

**Start with where a new allele comes from.** A replication error or unrepaired damage becomes a mutation once it is fixed into the DNA sequence. It can reach offspring only if it is in the **germline** (the cells that give rise to eggs or sperm).

Here is a short, made-up gene. The mRNA matches the coding strand, with U in place of T.

| mRNA codon | AUG | GCA | CAG | UGG | AAA | UAA, UAG, UGA |
| --- | --- | --- | --- | --- | --- | --- |
| Meaning | Met (start) | Ala | Gln | Trp | Lys | Stop |

**Worked trace.**

|  | Allele $A$ | Allele $a$ (C → T in codon 3) |
| --- | --- | --- |
| Coding DNA, 5'→3' | `ATG GCA CAG TGG AAA TAA` | `ATG GCA TAG TGG AAA TAA` |
| mRNA, 5'→3' | `AUG GCA CAG UGG AAA UAA` | `AUG GCA UAG UGG AAA UAA` |
| Protein | Met–Ala–Gln–Trp–Lys | Met–Ala (stops early) |

This is a nonsense substitution, and the shortened product is very likely to have lost its function.

**Why the two directions differ.** Many different changes can break this gene: early stops, frameshifts, damaging missense changes. Restoring a particular broken copy takes one of a much smaller set of changes at or near the damaged site. So the forward rate ($A$ to nonfunctional $a$) is typically higher than the back rate.

**Mutation pressure** is the steady shift in allele frequency caused by mutation converting one allele into another, generation after generation.

- $\mu$ ("mu") is the chance that one $A$ copy becomes $a$ in one generation.
- $\nu$ ("nu") is the chance that one $a$ copy becomes $A$.

$$
p' = p - \mu p + \nu q
$$

**Worked numbers** (illustrative rates): $p = 0.90$, $\mu = 1\times10^{-5}$, $\nu = 1\times10^{-6}$.

1. Share of the pool lost from $A$: $(0.90)(10^{-5}) = 0.000009$
2. Share gained back: $(0.10)(10^{-6}) = 0.0000001$
3. New value: $p' = 0.90 - 0.000009 + 0.0000001 = 0.8999911$

The change is tiny. With forward mutation alone, halving $p$ at this rate would take roughly 69,000 generations. Mutation is the **source of new alleles**, but usually a **weak force for changing frequencies**.

> [!question] Faded Example C
>
> 1. In allele $A$ above, codon 4 changes from `TGG` to `TGA`. Write the mRNA and the protein, and name the mutation type.
> 2. Let $\mu = 4\times10^{-5}$ and $\nu = 1\times10^{-5}$. At what $p$ do losses and gains cancel? Start from $\mu p = \nu(1-p)$.

> [!check]- Answer & Why
>
> 1. mRNA: `AUG GCA CAG UGA AAA UAA`. Protein: Met–Ala–Gln. It is a **nonsense** substitution, because a Trp codon became a stop codon. This is a second, independent way to break the same gene.
> 2. $p = \nu/(\mu+\nu) = 1/5 = 0.20$. At that point, $A$ loses $(0.2)(4\times10^{-5}) = 8\times10^{-6}$ and gains $(0.8)(1\times10^{-5}) = 8\times10^{-6}$. Mutation still happens in both directions, but the two flows balance.

---

### First-Principles Mechanism & Misconceptions

#### The causal "why": keep a ledger of copies

$p$ is simply $A$ copies divided by all copies. To change $p$, a process must change that ratio.

| Process | What happens to the ledger | $p$ | Genotype proportions | Condition broken |
| --- | --- | --- | --- | --- |
| Gene flow | Copies enter or leave | Changes if migrants differ from the rest | Follow the new $p$; a freshly mixed group may also lack heterozygotes | No migration |
| Inbreeding with equal reproduction | Same copies, paired differently | **Unchanged** | Fewer heterozygotes than $2pq$ | Random mating |
| Unequal mating success | Some copies transmitted more | Changes if success is linked to genotype | Follow the unequal transmission | Random mating and no selection |
| Mutation | Copies are converted | Changes, usually very slowly | Follow the new $p$ | No mutation |

#### Boundary conditions

- Migrants who **do not breed** cause no gene flow.
- Migrants with the **same** allele frequencies as residents cause no change in $p$.
- "Inbreeding leaves $p$ unchanged" means inbreeding **alone**. If $aa$ individuals then reproduce less, selection changes $p$.
- The island formula gives the effect of migration only. Selection, drift, or mutation can act at the same time and add to it or oppose it.
- "Mutation pressure" names a rate, not a purpose. Needing an allele does not make that mutation more likely.

#### Misconception 1: "Inbreeding creates harmful alleles"

**Predict.** A recessive harmful allele has $q = 0.01$. One generation of complete selfing occurs. How many copies of the allele are new?

**Refute.** None are created by the mating pattern. Compare the two cases:

|  | Share of $aa$ | Frequency of $a$ |
| --- | --- | --- |
| Random mating | $q^2 = 0.0001$ | 0.01 |
| After one generation of selfing | $0.0001 + (0.0198)/4 \approx 0.0051$ | 0.01 |

**Repair.** Affected individuals become about 50 times more common while the allele stays equally common. Inbreeding **exposes** recessive alleles that were already hidden in heterozygous carriers, by bringing two copies together.

#### Misconception 2: "Any departure from Hardy–Weinberg proportions proves natural selection"

**Predict.** A sample has far too few heterozygotes. Is selection the only explanation?

**Refute.** No. Inbreeding does this, and so does sampling a freshly mixed group, as on South island. A small sample can also depart by chance.

The reverse fails too. In the mating-success example, $p$ moved from 0.50 to 0.536, yet the offspring proportions are about 0.286, 0.500, 0.214. Hardy–Weinberg expects about 0.287, 0.497, 0.216. Selection acted, and the genotypes barely show it.

**Repair.** A departure says that **something** in the baseline assumptions, or in the sampling, needs explaining. It does not say which. You need extra information: who migrated, who mated with whom, who reproduced, and how $p$ changed over time.

---

### Contrasting Cases

| Case | What happens | Diagnosis | $p$ | Genotypes |
| --- | --- | --- | --- | --- |
| 1 | Wind carries pollen from a field with mostly $A$ into a field with mostly $a$ | Gene flow | Rises in the receiving field | Shift with it |
| 2 | A plant population mostly selfs, and all plants set equal seed | Inbreeding | Same | Fewer heterozygotes |
| 3 | Females mate more often with males carrying a heritable bright color | Sexual selection | Color allele rises | Shift with it |
| 4 | A persistent mutagen raises the germline rate of $A \to a$ | Stronger mutation pressure | Falls faster, though still slowly in most cases | Follow $p$ |
| Non-example | Birds visit an island, feed, and leave without breeding | **Not** gene flow | No change from the visit | No change from breeding |
| Non-example | A mutation arises in one skin cell | **Not** a contribution to mutation pressure | No change in the gene pool | No change in offspring |

**The key contrast is 2 versus 3.** Both break random mating. Only case 3 makes some individuals pass on more copies than others.

---

### Exit Check (Unassisted Production)

Answer without looking back.

> [!question] 1. Mechanism recall  
> Explain, by counting gene copies, why inbreeding alone leaves $p$ unchanged while sexual selection can change it.

> [!check]- Answer & Why  
> $p$ changes only if the share of $A$ among transmitted copies changes. Inbreeding decides which copies end up together. With equal reproduction, each individual still passes on its copies in the usual shares, so the total tally is preserved. Sexual selection gives some individuals more offspring, so their alleles are over-represented in the next generation.

> [!question] 2. Discrimination  
> For each case, name the process and say whether allele frequencies, genotype proportions, or both shift.
>
> a. In a small village, cousins marry often. Family size does not depend on genotype.  
> b. Fish from an upstream lake with a different allele mix are washed downstream and breed there.  
> c. In a frog species, males with a heritable deeper call father more tadpoles.

> [!check]- Answer & Why  
> a. **Inbreeding:** genotype proportions only. Heterozygotes fall below $2pq$, because relatives are more likely to carry copies inherited from a shared ancestor.  
> b. **Gene flow:** both. New copies change $p$, and the genotypes follow.  
> c. **Sexual selection:** both, for alleles affecting the call. Unequal reproduction changes the tally.

> [!question] 3. Novel transfer  
> After a flood, a pond has 200 breeding frogs. Of these, 50 came from a pond with $p = 0.20$. The other 150 are residents with $p = 0.60$. Each group was in Hardy–Weinberg proportions.
>
> a. Find the new $p$.  
> b. Find the genotype proportions in the mixed adults.  
> c. Find them in the offspring after random mating, assuming no other forces.

> [!check]- Answer & Why  
> a. $m = 50/200 = 0.25$, so $p' = (0.75)(0.60) + (0.25)(0.20) = 0.50$.
>
> b. Average the two groups' proportions, weighted 0.75 and 0.25:
>
> - $AA = (0.75)(0.36) + (0.25)(0.04) = 0.28$
> - $Aa = (0.75)(0.48) + (0.25)(0.32) = 0.44$
> - $aa = (0.75)(0.16) + (0.25)(0.64) = 0.28$
>
> Heterozygotes are below the 0.50 expected, because the two groups have not yet interbred.
>
> c. 0.25, 0.50, 0.25. One round of random mating reshuffles the copies into Hardy–Weinberg proportions at the new $p$.

> [!question] 4. Sequence trace and spiral link to the origin of mutations  
> Allele $A$ has the coding strand `ATG TGC GAA TTA TAG`. Codons: AUG = Met, UGC and UGU = Cys, GAA = Glu, UUA = Leu, UAA and UAG = Stop.
>
> One sperm carries a change in codon 3 from `GAA` to `TAA`. Another carries a change in codon 2 from `TGC` to `TGT`.
>
> a. Give each protein and mutation type.  
> b. Each sperm produces one offspring, in a population of 10,000 diploid adults. What is the starting frequency of each new sequence? Assume it was absent before and the population size stays the same.

> [!check]- Answer & Why  
> a. `TAA` gives mRNA `UAA`, so the protein is Met–Cys. This is a **nonsense** substitution. `TGT` gives `UGU`, which still codes Cys, so the protein remains Met–Cys–Glu–Leu. This is a **synonymous** substitution.
>
> b. Each is 1 copy in 20,000, or 0.00005. The effect on protein differs greatly, but the starting count is the same. What happens next depends on transmission: chance, and any effect on reproduction.

> [!question] 5. Spiral link to Hardy–Weinberg and drift  
> A student samples 20 snails, finds fewer heterozygotes than $2pq$, and concludes: "Natural selection is acting against heterozygotes." Give two other explanations, and one piece of information that would help test each.

> [!check]- Answer & Why  
> Any two of these:
>
> - **Chance sampling:** 20 snails is a small sample. Test with a much larger sample.
> - **Inbreeding or selfing:** check who mates with whom, and whether genes across the genome show the same shortage.
> - **Recently mixed groups:** check where the snails were born and whether the source groups differ in $p$.
>
> Selection remains possible. It needs evidence that genotypes differ in survival or reproduction, which a single snapshot of proportions does not supply. Note that drift concerns chance change in the population itself, while sampling error concerns which individuals the student happened to measure.

---

### Retention Anchors

**Primitives**

- **Gene flow:** alleles move into a breeding pool. $p' = (1-m)\,p_{\text{resident}} + m\,p_{\text{source}}$
- **Non-random mating:** pairings differ from chance.
- **Mutation pressure:** repeated conversion between alleles. $p' = p - \mu p + \nu q$

**Causal edges**

- Breeding migrants with a different allele mix → $p$ changes → populations become more alike.
- Inbreeding → fewer heterozygotes → recessive alleles are exposed, with $p$ unchanged.
- Unequal mating success tied to genotype → unequal transmission → $p$ changes.
- Germline mutation → new allele copies → usually a slow change in frequency.

**Refuted**

- Inbreeding does not create harmful alleles. It pairs up existing ones.
- A Hardy–Weinberg departure does not prove selection. Matching proportions do not prove that nothing changed.

**One question to carry forward:** did the process change **which copies exist and how often**, or only **who holds them together**?
