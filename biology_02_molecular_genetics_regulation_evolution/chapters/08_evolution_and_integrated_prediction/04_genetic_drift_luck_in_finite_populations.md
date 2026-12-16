## Genetic Drift: Luck in Finite Populations

### Advance Organizer

**Where you are.** In earlier units you learned how mutations create new alleles (variant versions of a gene) and how selection changes allele frequencies when one allele helps its carriers reproduce more. This unit asks what changes frequencies when *no* allele is better.

**Two prerequisites, one sentence each.**

- *Small-sample luck (ch00.it06):* a few coin flips rarely give exactly half heads, while thousands come very close, because the random miss shrinks as the number of flips grows.
- *Hardy–Weinberg (ch07.it05):* in a very large population with no selection, the allele frequency $p$ stays exactly where it started.

**The problem this unit solves.** Real populations are finite, so the "stays put" baseline fails. Frequencies wobble even when every allele is equally good. You will learn three new ideas:

1. **Random sampling of gametes:** the next generation is a small random sample of the parents' gene copies.
2. **Fixation and loss:** the wobbling ends when an allele reaches frequency 1 (fixed) or 0 (lost).
3. **Bottleneck and founder effects:** a population that passes through a few survivors or starts from a few colonists gets a sample that can differ sharply from its source.

**Working defaults (stated so nothing is hidden).**

- We count **gene copies**. A diploid population of $N$ individuals has $n = 2N$ copies of a gene.
- Everyone is equally likely to contribute offspring, and there is no selection unless stated.
- Real populations often behave as if $n$ were smaller than the head count, because breeding is uneven. We ignore that here.

> [!question] Entry Prediction  
> Two jars each hold beads that are half red and half blue. Jar A holds **10** beads and Jar B holds **1,000**. Each "generation," you draw beads at random with replacement (put each one back) until you have a new jar of the same size, so a new jar is built from the old jar's color mix.
>
> 1. After many generations, which jar's red fraction wanders farther from 50%?
> 2. In Jar A, red starts at 30% (3 of 10 beads). Nothing favors red. What is your gut estimate of the chance that red eventually becomes the *only* color?

> [!check]- Answer & Why
>
> 1. Jar A wanders far faster. Ten draws are a tiny sample, so the red fraction can easily land at 30% or 70% by luck. A thousand draws average out and land near 50%.
> 2. The chance is **30%**, the starting frequency. Nothing favors red, so every bead is equally likely to be the one whose descendants eventually fill the jar. Red owns 3 of the 10 beads, so it wins 3 times in 10. The sections below build this argument carefully.

### Concrete-to-Abstract Model

**Concrete case: the bead jar is a gamete pool.** Each parent makes enormous numbers of gametes, but only a small number of them meet to make the next generation. Whichever gametes happen to meet are a random sample of the parents' gene copies. That sample is the jar draw.

A tiny version first. A carrier $Aa$ passes $A$ or $a$ to each child with probability $\tfrac12$ (segregation). With two children, the chance neither child gets $a$ is $\tfrac12 \times \tfrac12 = \tfrac14$ (the AND rule). One in four times, this lineage loses $a$ from pure luck, with no selection involved.

**Representational model: the sampling loop.**

```mermaid
flowchart LR
  A["Generation t: n gene copies, red fraction p"] --> B["Gamete pool: still fraction p red"]
  B --> C["Only n gametes meet: draw n beads at random"]
  C --> D["Generation t+1: p' = reds drawn / n"]
  D --> E{"p' equals 0 or 1?"}
  E -->|no| A
  E -->|yes| F["Fixed or lost: no variation left, no way back"]
```

**Illustrative traces** (made-up but typical runs, red count per generation):

| Generation | 0 | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- | --- |
| Jar A ($n=10$) | 5 | 7 | 6 | 8 | 9 | **10** |
| Jar B ($n=1000$) | 500 | 512 | 497 | 505 | 489 | 503 |

Each row is a random walk, and each new generation starts from wherever the last one ended.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 230" role="img" width="100%">  
<title>Schematic allele-frequency paths for a small and a large population (svg_diagram)</title>  
<line x1="50" y1="20" x2="50" y2="180" stroke="currentColor" stroke-width="1.5" />  
<line x1="50" y1="180" x2="490" y2="180" stroke="currentColor" stroke-width="1.5" />  
<text x="8" y="24" font-size="11" fill="currentColor">p = 1</text>  
<text x="8" y="104" font-size="11" fill="currentColor">p = 0.5</text>  
<text x="8" y="184" font-size="11" fill="currentColor">p = 0</text>  
<text x="230" y="205" font-size="11" fill="currentColor">generations →</text>  
<polyline points="50,100 90,76 130,92 170,60 210,68 250,40 290,28 330,20 490,20" fill="none" stroke="currentColor" stroke-width="2" />  
<polyline points="50,100 90,120 130,104 170,136 210,150 250,168 290,180 490,180" fill="none" stroke="currentColor" stroke-width="2" stroke-dasharray="6 3" />  
<polyline points="50,100 90,98 130,103 170,99 210,96 250,101 290,104 330,100 370,97 410,101 450,99 490,102" fill="none" stroke="currentColor" stroke-width="2" stroke-dasharray="2 3" />  
<text x="340" y="14" font-size="11" fill="currentColor">solid: n = 10, fixed</text>  
<text x="300" y="196" font-size="11" fill="currentColor">dashed: n = 10, lost</text>  
<text x="330" y="124" font-size="11" fill="currentColor">dotted: n = 1000, hovering</text>  
<text x="60" y="224" font-size="10" fill="currentColor">Schematic only, not measured data. Both n = 10 paths start at p = 0.5.</text>  
</svg>

### Abstract Invariants

**How big is the wobble?** Treat the following as a tool (it comes from the statistics of sampling). In one generation, the typical miss of the new red fraction from the old one is

$$
\text{typical miss} = \sqrt{\frac{p(1-p)}{n}}
$$

For $p = 0.5$:

- $n=10$: $\sqrt{0.25/10} = \sqrt{0.025} \approx 0.16$. The red fraction typically lands within about 16 percentage points of 50%, so roughly 3.4 to 6.6 red beads.
- $n=1000$: $\sqrt{0.25/1000} = \sqrt{0.00025} \approx 0.016$, or about 16 beads out of 1,000.

The ratio is $\sqrt{1000/10} = \sqrt{100} = 10$. **A population 100 times larger wobbles 10 times less per generation.**

**Three invariants:**

1. **No direction.** The expected new frequency equals the old one: expected reds $= n \times p$. Drift adds random scatter around "no change," never a push toward a color.
2. **Absorbing ends.** Once $p = 0$ or $p = 1$, a draw cannot recreate the missing color. Variation is gone.
3. **Neutral fixation chance equals current frequency.** If no allele is favored, every gene copy now present is equally likely to be the ancestor of *all* copies in the far future. The red allele owns the fraction $p$ of today's copies, so it wins with probability $p$.

### Worked → Faded Practice + Misconception Repair

#### Worked Example 1: Is the allele neutral, and will it fix?

A gene has two alleles whose template strands read, 3'→5':

- Allele $X$: 3'-CTT-5'
- Allele $Y$: 3'-CTC-5'

**Step 1: Transcribe.** The mRNA pairs against the template and is read 5'→3'. $X$ pairs C→G, T→A, T→A, giving 5'-GAA-3'. $Y$ pairs C→G, T→A, C→G, giving 5'-GAG-3'.

**Step 2: Look up the codons.**

| Codon | Amino acid |
| --- | --- |
| GAA | Glu |
| GAG | Glu |
| UAA | Stop |
| UUU | Phe |
| UUC | Phe |

*Why this step matters:* both codons give glutamic acid, a silent substitution. The proteins are identical, so carriers should reproduce equally well. That makes the alleles **approximately neutral**, meaning that nothing about them changes reproductive success. This is an assumption to check, since in some genes silent changes can still affect how much protein is made.

**Step 3: Apply the invariant.** $Y$ has frequency $p = 0.2$ in a population of 50 diploid individuals ($n = 100$ copies, so 20 copies of $Y$).

- $P(\text{Y fixes}) = 0.2$.
- $P(\text{Y is lost}) = 1 - 0.2 = 0.8$.

*Why:* all 100 copies are equally likely to be the ancestor of everyone later, and $Y$ holds 20 of those tickets.

**A brand-new copy.** A single new $Y$ in 100 copies has $p = 1/100$, so it fixes with probability 1%. It is lost with probability 99%, by luck alone.

#### Worked Example 2: A bottleneck

A huge population carries a rare neutral allele $r$ at $p = 0.05$. A storm leaves only 5 diploid survivors, which is $n = 10$ gene copies. Each surviving copy is, in effect, a random draw from the old gene pool.

**Step 1:** The chance a single draw is *not* $r$ is $1 - 0.05 = 0.95$.

**Step 2:** All ten draws miss $r$ (AND rule for independent events):

$$
0.95^{10} \approx 0.60
$$

(Check: $0.95^2 = 0.9025$, $0.95^4 \approx 0.815$, $0.95^8 \approx 0.663$, and $0.663 \times 0.9025 \approx 0.60$.)

**Step 3: Interpret.** There is about a 60% chance the bottleneck erases $r$ entirely, even though no one "chose" against it. If it survives, it is probably in 1 or 2 of the 10 copies, so its frequency is 10% or 20%, far above 5%. When the survivors breed and the population regrows to millions, **the changed frequency stays**. A **founder effect** is the same mechanism: a new colony begun by a few individuals carries a small random sample of the source population's gene copies.

#### Faded Practice A

> [!question] Faded Step A (codon trace → fixation)  
> Allele $R$ has template 3'-AAA-5' and allele $S$ has template 3'-AAG-5'. In a population of 20 diploid individuals, 12 of the 40 gene copies are $S$.
>
> 1. Transcribe each allele to mRNA (5'→3').
> 2. Using the table above (GAA, GAG, UAA, UUU, UUC), are the proteins the same?
> 3. If neutral, what is $P(S \text{ fixes})$ and $P(S \text{ is lost})$?

> [!check]- Answer & Why
>
> 1. $R$: A→U for each base gives 5'-UUU-3'. $S$: A→U, A→U, G→C gives 5'-UUC-3'.
> 2. UUU and UUC both code for Phe, a silent substitution, so the proteins are identical and the alleles are approximately neutral.
> 3. $p = 12/40 = 0.30$. So $P(\text{fixes}) = 0.30$ and $P(\text{lost}) = 0.70$. Neutral copies all have equal odds of being the eventual ancestor, so the allele's share of copies is its winning probability.

#### Faded Practice B

> [!question] Faded Step B (founder effect)  
> Ten colonists (20 gene copies are tempting, but only 10 copies reach the new island's breeding pool after a rough crossing) carry samples from a mainland where neutral allele $q$ has $p = 0.10$.
>
> 1. What is the chance one drawn copy is *not* $q$?
> 2. What is the chance that none of the 10 copies is $q$? (Hint: $0.9^2 = 0.81$.)
> 3. What happens if a colony of 10 copies later grows to 100,000?

> [!check]- Answer & Why
>
> 1. $1 - 0.10 = 0.90$.
> 2. $0.9^{10} = (0.9^2)^5 = 0.81^5$. Stepping through, $0.81^2 \approx 0.656$, $0.81^4 \approx 0.430$, and $0.430 \times 0.81 \approx 0.35$. So there is about a **35%** chance $q$ is absent from the founders.
> 3. The colony's allele frequency stays near whatever the founders happened to carry (0%, 10%, 20%...). Growth to 100,000 makes later wobble tiny, but it does *not* undo the founder sample.

#### Misconception Repair

**Misconception 1: "Drift pushes populations toward better-adapted traits."** This is a Lamarckian-style idea, as if the population senses what it needs. Drift has *no direction* and does not read the environment. The two hypotheses make different predictions when you run many replicate populations from the same start:

|  | Selection for allele $A$ | Drift (alleles neutral) |
| --- | --- | --- |
| Replicate populations end up... | mostly the same, with $A$ fixed | different from one another |
| Fraction ending at $A$ | near 100% | about $p$ (e.g., 50% when $p=0.5$) |

Experiments follow the drift pattern. In a classic experiment with many small fruit-fly lines (Buri, 1956), lines started at $p=0.5$ and wandered apart, with some fixing each allele in roughly similar numbers [Inference: figures recalled approximately; check the original source for exact counts].

Drift also overrides "good is guaranteed." A *new* allele with a 1% advantage is lost most of the time, roughly 98% of the time in a large population, because a single new copy is easily lost by luck before selection can spread it.

**Misconception 2: "Drift only happens in small populations or after disasters."** Drift acts in **every** finite population, **every** generation. Size only sets how big each step is. At $n = 1000$ the typical miss is about 0.016 per generation, and independent random steps accumulate as a random walk. Over 100 generations, that is roughly $0.016 \times \sqrt{100} \approx 0.16$ [Inference: an approximation valid away from 0 and 1]. A large population is not immune. It is just slow.

**Boundary: drift versus weak selection.** Suppose red has a 1% advantage ($s=0.01$) at $p=0.5$. One generation of selection shifts $p$ by about $s\,p(1-p)/(1+sp) \approx 0.0025$. Compare that with drift's typical miss:

- $n=10$: 0.16, about 60 times larger. Drift wins massively.
- $n=1000$: 0.016, about 6 times larger per step. But selection's steady push grows like $0.0025\,t$ while drift's scatter grows like $0.016\sqrt{t}$, so selection overtakes after roughly 40 generations. [Inference: back-of-envelope.]

The rule of thumb: when selection is weak and the population is small, drift can overpower it.

### Exit Check (Production & Transfer)

> [!question] Exit Check 1: Causal explanation  
> In 3 to 4 sentences and without using the formula, explain (a) why a 10-copy population's allele frequencies wobble more per generation than a 1,000-copy population's, and (b) why a neutral allele's wobble favors neither increase nor decrease.

> [!check]- Answer & Why  
> (a) The next generation is a random sample of the parents' gene copies. A tiny sample (10 draws) can easily deviate from the parental mix by several beads, while a big sample (1,000 draws) averages out toward it. The relative miss shrinks as the sample grows.  
> (b) Each copy is equally likely to be drawn, so the expected new frequency equals the old frequency. Random deviations are as likely to go up as down, so drift has no direction. Only the absorbing ends (0 and 1) stop it.

> [!question] Exit Check 2: Novel application  
> Five birds (10 gene copies) found a colony on an island. On the mainland, neutral allele $b$ has $p=0.20$. Its template strand reads 3'-CTC-5', while the common allele $B$ reads 3'-CTT-5'.
>
> 1. Confirm $b$ is silent using the codon table above.
> 2. Expected number of $b$ copies among the founders?
> 3. Chance that $b$ is absent from the founders? (Hint: $0.8^2 = 0.64$.)
> 4. If the colony has exactly 2 copies of $b$ at 10 copies total and later grows to 10,000 copies, what is the chance $b$ eventually fixes? What does that say about founder effects?

> [!check]- Answer & Why
>
> 1. $B$ transcribes to 5'-GAA-3' (Glu) and $b$ to 5'-GAG-3' (Glu). They are identical in protein, so the alleles are approximately neutral.
> 2. Expected copies $= 10 \times 0.20 = 2$.
> 3. $0.8^{10} = (0.8^2)^5 = 0.64^5$. Stepping through, $0.64^2 \approx 0.410$, $0.64^4 \approx 0.168$, and $0.168 \times 0.64 \approx 0.11$. So there is about an **11%** chance $b$ is missing.
> 4. $p = 2/10 = 0.20$ in the founding sample, so the eventual fixation chance is about 20%, and the founding sample's frequency persists after growth. The founders' random sample sets the starting point that drift then continues from, even though the mainland $p$ was also 0.20 here. If the founders had drawn 0 or 5 copies, the colony would differ from the mainland for a long time.

> [!question] Exit Check 3: Boundary (drift versus selection)  
> An allele with a 1% advantage sits at $p=0.5$, where selection shifts frequency by about 0.0025 per generation. Compute drift's typical miss at (a) $n=100$ and (b) $n=100{,}000$. In which population would you expect replicate populations to reliably favor the better allele?

> [!check]- Answer & Why  
> (a) $\sqrt{0.25/100} = \sqrt{0.0025} = 0.05$, which is 20 times larger than selection's 0.0025 per generation, so drift dominates and replicates scatter, with some losing the better allele.  
> (b) $\sqrt{0.25/100{,}000} = \sqrt{2.5\times10^{-6}} \approx 0.0016$, which is smaller than 0.0025, so selection's steady push beats the wobble and replicates should mostly converge on the favored allele.  
> The large population is the one where selection reliably wins. Drift is still present there, but much weaker.

### Retention Anchors

**Core primitives**

- Next generation = random sample of $n$ gene copies drawn from the parents' gene copies.
- Typical one-generation miss $=\sqrt{p(1-p)/n}$, which shrinks by 10× when $n$ grows 100×.
- **Fixation** ($p=1$) and **loss** ($p=0$) are absorbing: variation cannot return without new mutation.
- **Bottleneck** and **founder effect:** a small random sample of gene copies becomes the new starting point.

**Causal edges**

- Small $n$ → large random sampling error → fast wandering → quick fixation or loss.
- Neutral allele: expected change is zero, so $P(\text{fixation}) = p_{\text{now}}$.
- Bottleneck or founding event → shifted or erased alleles → the shift persists after regrowth.
- Silent substitution (same amino acid) → approximately no fitness difference → drift decides the allele's fate.

**Boundary conditions**

- Drift acts in every finite population, not only small ones or after disasters. Size sets how fast, not whether.
- Drift has no direction and no sense of "need," so it does not produce adaptation.
- When selection is weak relative to $1/n$, drift can overpower it, especially in small populations. A new beneficial allele can still be lost.
- Real populations may behave as if smaller than their headcount because of uneven breeding (ignored here).
- Silent changes are only *approximately* neutral. Check the assumption before using $P(\text{fix}) = p$.
