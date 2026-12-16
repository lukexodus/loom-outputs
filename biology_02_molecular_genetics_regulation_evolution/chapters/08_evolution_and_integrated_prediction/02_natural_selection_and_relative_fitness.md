## Natural Selection and Relative Fitness

### Advance Organizer

**Where you are:** You can count alleles and use Hardy–Weinberg to predict a population that does not change.

- **Hardy–Weinberg refresher:** when its assumptions hold, allele frequencies stay the same, and random union of gametes gives zygotes (fertilized eggs) in the proportions $p^2$, $2pq$, $q^2$.
- **Variation-first refresher:** DNA differences arise without regard to what the organism needs, and the environment then affects which variants reproduce more.

**Problem solved here:** what happens to allele frequency when one assumption breaks and some genotypes reproduce more than others?

Here $p$ is the frequency of allele $A$, $q$ is the frequency of allele $a$, and $p + q = 1$.

### Entry Prediction

> [!question] Commit before reading on  
> A large beetle population starts with $q = 0.5$. In its environment, $aa$ beetles leave **half** as many offspring as $AA$ or $Aa$ beetles.
>
> 1. After one generation, will $q$ be 0.25, somewhere between 0.25 and 0.5, or still 0.5?
> 2. Does any individual beetle's genotype change?

> [!check]- Answer & Why
>
> 1. $q$ falls to about **0.43**. Only the $aa$ beetles reproduce less. The $a$ copies inside $Aa$ beetles are passed on at the full rate, so halving the success of $aa$ does not halve $q$.
> 2. **No.** Each beetle keeps the genotype it was conceived with. What changes is the share of $a$ among the alleles of the next generation.

### Concrete-to-Abstract Model

#### Step 1: Find the heritable difference

These beetles are hypothetical. Allele $A$ encodes an enzyme that breaks down a toxin in the leaves they eat. Below are the **coding strands** of a shortened toy gene.

```plaintext
A:  5'-ATG GCT CAA TGG AAA TAA-3'
a:  5'-ATG GCT TAA TGG AAA TAA-3'
```

| mRNA codon | Meaning |
| --- | --- |
| AUG | Met (start) |
| GCU | Ala |
| CAA | Gln |
| UGG | Trp |
| AAA | Lys |
| UAA | Stop |

> [!question] Trace it  
> Translate both alleles. What kind of substitution produced $a$?

> [!check]- Answer & Why  
> $A$: Met–Ala–Gln–Trp–Lys, then stop. $a$: Met–Ala, then stop.
>
> A single C→T change turned a Gln codon into a stop codon. This is a **nonsense substitution**. The protein is cut short, so we take it to have lost its function.

Assume one working copy makes enough enzyme. Then $AA$ and $Aa$ beetles handle the toxin, while $aa$ beetles cannot and reproduce less.

This is **heritable variation**: differences between individuals that are caused, at least partly, by DNA differences passed on through gametes. A leg lost to a bird attack is variation too, but it is not heritable.

#### Step 2: Count reproductive success

Start with 1000 zygotes at $q = 0.5$. To keep the counting simple, suppose all survive to adulthood, and count the gametes each adult successfully passes into offspring.

| Genotype | Individuals | Successful gametes each | Total gametes | $a$ gametes |
| --- | --- | --- | --- | --- |
| $AA$ | 250 | 4 | 1000 | 0 |
| $Aa$ | 500 | 4 | 2000 | 1000 |
| $aa$ | 250 | 2 | 500 | 500 |
| **Total** | 1000 |  | **3500** | **1500** |

$$
q' = \frac{1500}{3500} = \frac{3}{7} \approx 0.43
$$

The mark in $q'$ (read "q prime") means "q in the next generation."

#### Step 3: Turn counts into relative fitness

**Fitness** here means average reproductive success for a genotype. It includes both surviving to reproduce and how many gametes end up in offspring.

**Relative fitness**, written $w$, compares each genotype with the most successful one:

$$
w = \frac{\text{success of this genotype}}{\text{success of the best genotype}}
$$

So $w_{AA} = 4/4 = 1$, $w_{Aa} = 1$, and $w_{aa} = 2/4 = 0.5$.

A value of 0.5 means "half as much reproductive success as the best." It does not mean each $aa$ beetle has a 50% chance of dying.

#### Step 4: See the structure of one generation

```mermaid
flowchart TD
    Z["Zygotes: AA = p², Aa = 2pq, aa = q²"] --> S["Weight each genotype by its fitness w"]
    E["Environment: toxin in leaves"] --> S
    S --> G["Gamete pool: new frequencies p' and q'"]
    G --> N["Random union: next zygotes p'², 2p'q', q'²"]
```

#### Step 5: Generalize

First find the **mean fitness** $\bar{w}$, the average fitness of the whole population, with each genotype weighted by how common it is:

$$
\bar{w} = p^2 w_{AA} + 2pq\,w_{Aa} + q^2 w_{aa}
$$

Then take the share contributed as $a$. All of the $aa$ contribution is $a$, and half of the $Aa$ contribution is $a$:

$$
q' = \frac{q^2 w_{aa} + pq\,w_{Aa}}{\bar{w}}
$$

Dividing by $\bar{w}$ makes the new proportions add to 1. This is the **one-generation frequency update**.

**Invariant:** only the *ratios* of fitnesses matter. Fitnesses of 4, 4, 2 and of 1, 1, 0.5 give the same $q'$.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: the toxin environment

Given $p = q = 0.5$, $w_{AA} = 1$, $w_{Aa} = 1$, $w_{aa} = 0.5$.

| Step | $AA$ | $Aa$ | $aa$ | Why |
| --- | --- | --- | --- | --- |
| 1. Zygote frequency | 0.25 | 0.50 | 0.25 | Random union gives $p^2, 2pq, q^2$ |
| 2. Multiply by $w$ | 0.25 | 0.50 | 0.125 | Weights each group by its success |
| 3. Divide by $\bar{w} = 0.875$ | 0.286 | 0.571 | 0.143 | Restores a total of 1 |

Step 4 is to count alleles from row 3:

$$
q' = 0.143 + \tfrac{1}{2}(0.571) \approx 0.43
$$

**Direction:** $q$ falls from 0.50 to 0.43, so $p$ rises to 0.57.

**Caution:** do not take $\sqrt{0.143}$ to get $q'$. That gives 0.38, which is wrong. Row 3 describes the contributions *after* unequal reproduction, which need not be in Hardy–Weinberg proportions. Count the alleles directly.

#### Faded example: a different food plant

Now the beetles eat a plant with a harmless compound that the working enzyme **converts into** a toxin. Assume one $A$ copy is enough to cause the harm. Start with $q = 0.4$.

|  | $AA$ | $Aa$ | $aa$ |
| --- | --- | --- | --- |
| Zygote frequency | 0.36 | 0.48 | 0.16 |
| Relative fitness | 0.5 | 0.5 | 1 |
| Product | 0.18 | 0.24 | 0.16 |

> [!question] Finish the calculation  
> Find $\bar{w}$ and $q'$, then state the direction of change.

> [!check]- Answer & Why  
> $\bar{w} = 0.18 + 0.24 + 0.16 = 0.58$
>
> $q' = \dfrac{0.16 + \tfrac{1}{2}(0.24)}{0.58} = \dfrac{0.28}{0.58} \approx 0.48$
>
> $q$ **rises** from 0.40 to 0.48. The DNA of allele $a$ is the same as before, but the environment changed which genotype reproduces most. Only half of the $Aa$ product is added because only half of those alleles are $a$.

#### Misconception 1: "Individuals evolve during their lifetimes"

Follow one $aa$ beetle on toxic leaves. Eating the toxin does not rewrite its $a$ alleles into $A$, and needing the enzyme does not cause the right mutation.

**Allele frequency belongs to a population.** It changes between generations because genotypes contribute unequally. An individual's traits can change with its environment, but that does not by itself change the alleles in its gametes.

#### Misconception 2: "Fittest means strongest or longest-lived"

| Genotype | Typical lifespan | Survive to breed | Successful gametes per breeder | Fitness | Relative fitness |
| --- | --- | --- | --- | --- | --- |
| K | 12 weeks | 0.9 | 2 | $0.9 \times 2 = 1.8$ | 0.6 |
| L | 5 weeks | 0.5 | 6 | $0.5 \times 6 = 3.0$ | 1.0 |

L dies sooner and more often before breeding, yet has the **higher** fitness. Strength or lifespan matters only as far as it changes reproductive success. A very strong, long-lived, sterile individual has a fitness of zero.

#### When the model applies and when it breaks

- **Fitness is a genotype average.** One particular $aa$ beetle may still out-reproduce one particular $AA$ beetle. Genotype does not fix an individual's outcome.
- **Fitness depends on environment.** On leaves with neither toxin nor compound, all three genotypes might have equal fitness, and then $q' = q$.
- **The calculation assumes** constant fitness values, a large population, random union of contributed gametes, and that the other Hardy–Weinberg assumptions still hold. If fitness changes next generation, use the new values.

### Exit Check (Production & Transfer)

Work all three without looking back.

> [!question] 1. Calculate and predict  
> In a large population of a hypothetical plant, $p = 0.8$ and $q = 0.2$. Under drought, the average numbers of successful gametes per zygote are $AA = 5$, $Aa = 4$, $aa = 3$. Find $q'$ and state the direction of change.

> [!check]- Answer & Why  
> Relative fitnesses: $1$, $0.8$, $0.6$, found by dividing each by 5.
>
> Zygote frequencies: $0.64$, $0.32$, $0.04$.
>
> Products: $0.64$, $0.256$, $0.024$, so $\bar{w} = 0.92$.
>
> $q' = \dfrac{0.024 + \tfrac{1}{2}(0.256)}{0.92} = \dfrac{0.152}{0.92} \approx 0.165$
>
> $q$ **falls** from 0.20 to about 0.165, because each added copy of $a$ lowers reproductive success in this environment. These numbers already include survival, since they are averaged per zygote.

> [!question] 2. Explain the cause  
> A student says: "The drought made each plant adapt, and the adapted plants passed that change on." Using question 1, give a correct causal explanation.

> [!check]- Answer & Why  
> The genetic differences are among individuals, and the drought did not create them on demand. Under drought, genotypes with more $A$ copies left more successful gametes. $A$ therefore made up a larger share of the next generation's alleles. No plant had to change its genotype. The population's allele frequency changed.

> [!question] 3. Novel case  
> Plants beside a stream make twice as many seeds as plants on a dry slope. $AA$, $Aa$, and $aa$ are spread equally across both places, and within each place all three genotypes reproduce equally well. Does $q$ change?

> [!check]- Answer & Why  
> **No.** Reproductive success differs between *places*, not between *genotypes*. Each genotype has the same average success, so $w_{AA} = w_{Aa} = w_{aa}$ and $q' = q$. Unequal reproduction changes allele frequency in this model only when it is linked to heritable differences.

### Retention Anchors

**Core primitives**

- **Heritable variation:** differences partly caused by DNA passed to offspring.
- **Relative fitness:** a genotype's average reproductive success divided by that of the best genotype.
- **Frequency update:** $q' = (q^2 w_{aa} + pq\,w_{Aa}) / \bar{w}$

**Causal edges**

- DNA difference → protein or expression difference → trait difference in a given environment
- Trait difference → unequal reproductive success → unequal gamete contribution → new allele frequency

**Procedure:** zygote frequencies → multiply by $w$ → divide by $\bar{w}$ → count alleles → compare $q'$ with $q$.

**Boundary conditions**

- Equal fitnesses give no change from selection.
- Fitness belongs to a genotype **in a particular environment**.
- The numerical prediction assumes constant fitness and a large population.
