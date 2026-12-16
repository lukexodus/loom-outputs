## Shapes of Selection and Balancing Forces

### Advance Organizer

You already know that **natural selection** changes allele frequencies when heritable differences affect reproductive success. This unit asks what *kind* of change results:

1. When a trait varies along a scale (such as body size), which part of the range does selection favor?
2. Can selection keep a harmful allele in a population?
3. Why is a rare harmful **recessive** allele (one whose effect needs two copies) so hard to remove?

**Terms used throughout**

| Term | Plain meaning |
| --- | --- |
| $A$, $S$ | The usual β-globin allele and the sickle allele |
| $p$, $q$ | Frequency of $A$ and of $S$, with $p + q = 1$ |
| Carrier ($AS$) | A person with one $S$ copy who does not have sickle cell disease |
| $w$ | Relative fitness: reproductive success compared with the best genotype, which gets 1 |
| $\bar{w}$ | Average fitness of the whole population |
| $q'$ | "q prime", the value of $q$ one generation later |

Throughout, assume a very large population, so luck can be ignored.

> [!question] Entry Prediction  
> In a region with malaria, the sickle allele has frequency $q = 0.20$. Malaria is then completely eliminated. After 10 generations, will $q$ be (a) zero, (b) still 0.20, or (c) lower but well above zero?
>
> Write down your choice and one reason.

> [!check]- Answer & Why  
> **(c).** With the illustrative fitness values used below, $q$ falls to about 0.08. It falls because the advantage that offset the harm of $S$ has gone. It does not reach zero because many $S$ copies sit in healthy carriers, where selection does not act against them.

### Intuition to Formalism (Concreteness Fading)

#### Scene 1: three islands of beetles

Each island starts with 100 beetles in five body-size classes (1 = smallest, 5 = largest). Body size is heritable. Only the pattern of survival differs.

| Size class | 1 | 2 | 3 | 4 | 5 | Total |
| --- | --- | --- | --- | --- | --- | --- |
| Start | 10 | 20 | 40 | 20 | 10 | 100 |
| Island X: fraction surviving | 0.2 | 0.4 | 0.5 | 0.7 | 0.9 |  |
| Island X survivors | 2 | 8 | 20 | 14 | 9 | 53 |
| Island Y: fraction surviving | 0.2 | 0.5 | 0.9 | 0.5 | 0.2 |  |
| Island Y survivors | 2 | 10 | 36 | 10 | 2 | 60 |
| Island Z: fraction surviving | 0.9 | 0.4 | 0.1 | 0.4 | 0.9 |  |
| Island Z survivors | 9 | 8 | 4 | 8 | 9 | 38 |

**Worked reading**

- **X:** The average class among survivors is $179/53 \approx 3.4$, up from 3.0. The population shifted toward one end.
- **Y:** The average stays 3.0, but the middle class rises from 40% to $36/60 = 60\%$. The spread narrowed.
- **Z:** The average also stays 3.0, but the middle class falls to $4/38 \approx 11\%$. Both ends became more common.

**Three shapes of selection (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 230" width="100%" role="img">  
<title>Directional, stabilizing and disruptive selection, before and after (svg_diagram)</title>  
<g font-family="sans-serif" font-size="13" fill="currentColor" text-anchor="middle">  
<text x="110" y="20">X: Directional</text><text x="330" y="20">Y: Stabilizing</text><text x="550" y="20">Z: Disruptive</text>  
<text x="34" y="196">1</text><text x="72" y="196">2</text><text x="110" y="196">3</text><text x="148" y="196">4</text><text x="186" y="196">5</text>  
<text x="254" y="196">1</text><text x="292" y="196">2</text><text x="330" y="196">3</text><text x="368" y="196">4</text><text x="406" y="196">5</text>  
<text x="474" y="196">1</text><text x="512" y="196">2</text><text x="550" y="196">3</text><text x="588" y="196">4</text><text x="626" y="196">5</text>  
<text x="255" y="222">Outline = before</text><text x="425" y="222">Solid = survivors (% of total)</text>  
</g>  
<g stroke="#888" stroke-width="1"><line x1="12" y1="180" x2="208" y2="180" /><line x1="232" y1="180" x2="428" y2="180" /><line x1="452" y1="180" x2="648" y2="180" /></g>  
<g fill="none" stroke="#888" stroke-width="1.5">  
<rect x="20" y="156" width="14" height="24" /><rect x="58" y="132" width="14" height="48" /><rect x="96" y="84" width="14" height="96" /><rect x="134" y="132" width="14" height="48" /><rect x="172" y="156" width="14" height="24" />  
<rect x="240" y="156" width="14" height="24" /><rect x="278" y="132" width="14" height="48" /><rect x="316" y="84" width="14" height="96" /><rect x="354" y="132" width="14" height="48" /><rect x="392" y="156" width="14" height="24" />  
<rect x="460" y="156" width="14" height="24" /><rect x="498" y="132" width="14" height="48" /><rect x="536" y="84" width="14" height="96" /><rect x="574" y="132" width="14" height="48" /><rect x="612" y="156" width="14" height="24" />  
</g>  
<g fill="`#3b82c4`">  
<rect x="35" y="171" width="14" height="9" /><rect x="73" y="144" width="14" height="36" /><rect x="111" y="89" width="14" height="91" /><rect x="149" y="117" width="14" height="63" /><rect x="187" y="139" width="14" height="41" />  
<rect x="255" y="172" width="14" height="8" /><rect x="293" y="140" width="14" height="40" /><rect x="331" y="36" width="14" height="144" /><rect x="369" y="140" width="14" height="40" /><rect x="407" y="172" width="14" height="8" />  
<rect x="475" y="123" width="14" height="57" /><rect x="513" y="129" width="14" height="51" /><rect x="551" y="155" width="14" height="25" /><rect x="589" y="129" width="14" height="51" /><rect x="627" y="123" width="14" height="57" />  
</g>  
</svg>

**The abstract rule**

| Shape | Who does best | Typical effect on a heritable trait |
| --- | --- | --- |
| **Directional** | One extreme | Average shifts that way |
| **Stabilizing** | Intermediates | Spread narrows |
| **Disruptive** | Both extremes | Middle thins out |

The table of survivors describes one generation *after selection*. The offspring shift only to the extent that the differences are heritable.

#### Scene 2: a tug-of-war over one allele

Recall the chain from the sickle-cell unit: one DNA base changes, the sixth amino acid of β-globin changes from glutamate to valine, hemoglobin sticks together when it gives up oxygen, and red cells deform.

In a malaria region there is a second effect. The malaria parasite grows poorly in the red cells of $AS$ carriers.

| Genotype | $AA$ | $AS$ | $SS$ |
| --- | --- | --- | --- |
| Main problem | Severe malaria | Little of either | Sickle cell disease |
| $w$ with malaria | 0.8 | 1.0 | 0.2 |
| $w$ without malaria | 1.0 | 1.0 | 0.2 |

These numbers are **illustrative**, chosen to keep the arithmetic clean. They are not measurements from a particular population.

When the carrier is fitter than *both* other genotypes, this is **heterozygote advantage** (heterozygote means having two different alleles). It is one form of **balancing selection**, meaning selection that keeps more than one allele in the population.

```mermaid
flowchart TD
    M["Malaria present"] --> A["AA survives less well than AS"]
    A --> UP["Pushes S frequency up"]
    D["SS causes sickle cell disease"] --> DOWN["Pushes S frequency down"]
    UP --> EQ["Pushes cancel at an intermediate q"]
    DOWN --> EQ
```

### First-Principles Mechanism & Misconceptions

#### Why the direction depends on how common $S$ is

Follow **one copy** of $S$. Its fate depends on the other allele it is paired with. With random union of gametes:

- with probability $p$, the partner is $A$, so the copy is in a healthy $AS$ person;
- with probability $q$, the partner is $S$, so the copy is in an $SS$ person.

When $S$ is rare, nearly all its copies are in carriers, so it spreads. When $S$ is common, more copies land in $SS$ people, so it declines.

#### Worked Example: malaria present, $q = 0.10$

**Step 1. Make the babies** (random union of gametes gives $p^2$, $2pq$, $q^2$).

**Step 2. Weight each genotype by fitness**, because this sets its share of the next generation's gene pool.

| Genotype | Frequency | $w$ | Frequency × $w$ |
| --- | --- | --- | --- |
| $AA$ | 0.81 | 0.8 | 0.648 |
| $AS$ | 0.18 | 1.0 | 0.180 |
| $SS$ | 0.01 | 0.2 | 0.002 |
| Total | 1.00 |  | $\bar{w} = 0.830$ |

**Step 3. Count the $S$ copies.** Half of the alleles from $AS$ are $S$, and all from $SS$ are $S$. Divide by $\bar{w}$ so the new frequencies add to 1.

$$
q' = \frac{\tfrac12(0.180) + 0.002}{0.830} \approx 0.111
$$

So $S$ **rises**. The same steps starting at $q = 0.40$ give $q' = 0.272/0.800 = 0.34$, so $S$ **falls**.

#### The balance point

The frequency stops changing when an average $A$ copy and an average $S$ copy have equal fitness:

$$
\underbrace{p(0.8) + q(1.0)}_{A \text{ copy}} = \underbrace{p(1.0) + q(0.2)}_{S \text{ copy}}
$$

Substituting $p = 1 - q$ gives $0.8 + 0.2q = 1 - 0.8q$, so $q = 0.20$.

#### Faded Example: malaria eliminated

> [!question] Complete the steps  
> Start at $q = 0.20$. Now $w_{AA} = 1.0$, $w_{AS} = 1.0$, $w_{SS} = 0.2$.
>
> 1. Genotype frequencies among babies are ___, ___, ___.
> 2. $\bar{w}$ = ___.
> 3. $q'$ = ___.
> 4. Will the next drop be larger or smaller than this one? Why?

> [!check]- Answer & Why
>
> 1. 0.64, 0.32, 0.04.
> 2. $0.64 + 0.32 + 0.04(0.2) = 0.968$.
> 3. $q' = (0.16 + 0.008)/0.968 \approx 0.174$.
> 4. **Smaller.** Selection now acts against $S$ only through $SS$ people. As $q$ falls, a smaller share of $S$ copies sits in $SS$, so each generation removes less.
>
| Generation | 0 | 1 | 2 | 5 | 10 |
| --- | --- | --- | --- | --- | --- |
| $q$ | 0.200 | 0.174 | 0.153 | 0.113 | 0.078 |
>
> At an assumed 25 years per generation, 10 generations is about 250 years.

#### Recessive alleles hidden in carriers

Take 10,000 babies with $q = 0.01$, in Hardy–Weinberg proportions (the $p^2$, $2pq$, $q^2$ pattern).

| Genotype | People | $S$ copies held |
| --- | --- | --- |
| $AA$ | 9,801 | 0 |
| $AS$ | 198 | 198 |
| $SS$ | 1 | 2 |

Of 200 recessive copies, 198 (**99%**) are in carriers. In general, the share in carriers equals $p$. The rarer the allele, the better it hides.

#### Misconception 1: "Selection quickly removes every harmful allele"

> [!question] Predict  
> Suppose a recessive allele is as harmful as possible: $aa$ individuals never reproduce, while $AA$ and $Aa$ have $w = 1$. Starting at $q = 0.01$, about how many generations does it take to halve $q$?

> [!check]- Answer & Why  
> **About 100 generations**, roughly 2,500 years at 25 years each.
>
> **Refute:** Even total failure to reproduce acts only on the rare $aa$ individuals.
>
> **Repair:** Here the update is $q' = q/(1+q)$. Turning both sides upside down gives $1/q' = 1/q + 1$. So $1/q$ rises by 1 each generation, and going from 100 to 200 takes 100 generations.
>
> Compare a common allele: from $q = 0.50$, halving to 0.25 takes only 2 generations.

#### Misconception 2: "Natural selection produces perfectly designed organisms"

> [!question] Predict  
> $AS$ is the fittest genotype in the malaria region. Can selection produce a population made entirely of $AS$ people who have only $AS$ children?

> [!check]- Answer & Why  
> **No.**
>
> **Refute:** Alleles segregate into gametes. A cross $AS \times AS$ gives $\tfrac14 AA$, $\tfrac12 AS$, $\tfrac14 SS$.
>
> **Repair:** Selection works only with the variation and inheritance rules that exist. At $q = 0.20$, 4% of babies are $SS$ and 64% are $AA$ in every generation. The balance is a compromise with a continuing cost.

#### Boundary conditions

- **Fitness is local.** $q = 0.20$ belongs to *these fitness values*, not to the $S$ allele. Change the malaria risk or the medical care and the balance point moves.
- **Heterozygote advantage is required** for this kind of balance. Without it, there is no opposing push at this gene.
- **The hiding effect needs recessiveness.** If carriers were also harmed, selection would act on them too, and decline would be faster.
- **Hardy–Weinberg proportions are an assumption** about newborns here. After unequal survival, adults need not match them.
- **Malaria does not create the sickle mutation on request.** Mutation is not directed by need. Malaria changes which existing alleles are passed on.

### Contrasting Cases

| Case | What is favored | Classification | Key reason |
| --- | --- | --- | --- |
| Medium ground finches after the 1977 Galápagos drought | Deeper beaks, better with hard seeds | Directional | One end favored |
| Human birth weight before modern obstetric care | Intermediate weights | Stabilizing | Both extremes riskier |
| Black-bellied seedcracker finches in Cameroon | Small or large bills | Disruptive | Intermediates survive less well |
| Sickle allele with malaria | $AS$ carriers | Heterozygote advantage (balancing) | Both alleles retained |
| Sickle allele without malaria | $AA$ and $AS$ equally | Selection against a recessive disadvantage | $S$ declines, ever more slowly |
| **Non-example:** every beetle size survives at 0.5 | Nothing | No selection on size | Half die, but proportions are unchanged |

Two distinctions matter:

- **Stabilizing selection and heterozygote advantage are not synonyms.** The first describes which *trait values* do best. The second describes which *genotype at one gene* does best.
- **A dominant allele that completely prevents reproduction** has nowhere to hide. Every carrier shows its effect, so those copies are not passed on even once. This assumes the effect appears in everyone who carries it, before they reproduce.

### Exit Check (Unassisted Production)

Answer each from memory, on paper, before opening the key.

> [!question] 1. Mechanism recall  
> A harmful recessive allele has $q = 0.02$. What share of its copies is in carriers, and why does this make its decline slow?

> [!check]- Answer & Why  
> **98%.** Per 10,000 people there are 392 carriers (392 copies) and 4 homozygotes (8 copies), so $392/400 = 0.98$. Carriers do not show the harmful phenotype, so selection that acts only on homozygotes reaches just 2% of the copies.

> [!question] 2. Discrimination  
> Classify each case:
>
> - (a) Very small and very large insects die more often than mid-sized ones.
> - (b) On a shore with only very pale and very dark rocks, pale and dark crabs escape birds better than gray ones.
> - (c) Plants that inherit earlier flowering leave more seeds as springs warm.
> - (d) People who lift weights become stronger, and their children are born no stronger because of it.

> [!check]- Answer & Why
>
> - (a) **Stabilizing:** intermediates do best.
> - (b) **Disruptive:** both extremes do better than the middle (assuming color is heritable).
> - (c) **Directional:** one end of a heritable trait is favored.
> - (d) **No evolutionary change from the training:** the acquired strength is not inherited. Expecting it to be would be Lamarckian reasoning.

> [!question] 3. Novel transfer  
> At another gene, with a pathogen present, $w_{TT} = 0.9$, $w_{Tt} = 1.0$, $w_{tt} = 0.7$.
>
> 1. Find the balance frequency of $t$.
> 2. The pathogen is eliminated, so $w_{TT}$ becomes 1.0. Describe what happens to $t$ over time.
> 3. Instead, suppose the pathogen becomes worse, so $w_{TT} = 0.7$. What happens to the balance point?

> [!check]- Answer & Why
>
> 1. Set $p(0.9) + q(1.0) = p(1.0) + q(0.7)$. This gives $0.9 + 0.1q = 1 - 0.3q$, so $q = 0.25$.
> 2. $t$ **declines**, because only its cost in $tt$ remains. The first step is from 0.25 to about 0.236. Later steps get smaller as more $t$ copies hide in $Tt$.
> 3. $p(0.7) + q = p + q(0.7)$ gives $q = 0.50$. A larger penalty for $TT$ makes $t$ more valuable in carriers, so the balance shifts upward. The frequency depends on local fitnesses.

> [!question] 4. Spiral link: sequence to population  
> The normal coding strand for codons 5 to 7 of β-globin is 5′-CCT GAG GAG-3′. The sickle allele has 5′-CCT GTG GAG-3′.
>
> 1. Write the mutant mRNA and translate it (GUG = valine, CCU = proline, GAG = glutamate).
> 2. Name the substitution type.
> 3. Two carriers have two children. What is the probability that both have sickle cell disease?

> [!check]- Answer & Why
>
> 1. 5′-CCU GUG GAG-3′ gives **Pro–Val–Glu** in place of Pro–Glu–Glu. The mRNA matches the coding strand, with U in place of T.
> 2. **Missense:** one amino acid is replaced by another. Here a charged side chain becomes a hydrophobic one, which lets hemoglobin molecules stick together.
> 3. Each child has probability $\tfrac14$ of being $SS$. The births are independent, so $\tfrac14 \times \tfrac14 = \tfrac{1}{16}$.

### Retention Anchors

**Primitives**

- Directional favors one extreme, stabilizing favors the middle, and disruptive favors both extremes.
- Heterozygote advantage means the carrier is fitter than both homozygotes.
- Under Hardy–Weinberg proportions, the share of recessive copies in carriers is $p$.

**Causal edges**

- Rare $S$ → mostly in $AS$ → $S$ rises when carriers are favored.
- Common $S$ → more copies in $SS$ → $S$ falls.
- Malaria removed → carrier advantage gone → $S$ declines, quickly at first and then slowly.
- Rare recessive → mostly hidden → weak response to selection.

**Refuted misconceptions**

- "Harmful alleles are quickly removed." Carriers can shelter most of the copies.
- "Selection makes perfect organisms." The fittest genotype may be unable to breed true.
