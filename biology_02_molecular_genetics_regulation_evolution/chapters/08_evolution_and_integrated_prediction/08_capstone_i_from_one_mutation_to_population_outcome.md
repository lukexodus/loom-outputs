## Capstone I: From One Mutation to Population Outcome

### Advance Organizer

**Where you are.** You have studied DNA, gene expression, regulation, inheritance and population change as separate tools. Here you join them into one line of reasoning.

**Refreshers**

- **Splice and regulatory sites:** a change outside the codons can still alter how RNA is cut or how much of it is made.
- **Enhancers:** an enhancer is a DNA stretch where proteins called transcription factors bind to raise a gene's transcription, even from far away.
- **Beyond one gene, one trait:** a genotype's visible effect can depend on other genes and on the environment.
- **Selection:** differences in reproductive success shift allele frequencies.
- **Drift:** in a finite population, chance sampling of gametes also shifts them.

**Problem solved.** Someone shows you one changed DNA letter. What can you honestly forecast about a population many generations later?

**Two new ideas**

1. **Nucleotide-to-population causal chain:** a series of linked claims running from the DNA letter to the allele's frequency.
2. **Conditional prediction with falsifying evidence:** a forecast that states its conditions and names the observation that would overturn it.

> [!question] Entry Prediction  
> Babies make **lactase**, the enzyme that splits the milk sugar **lactose**. In many people, production falls after weaning (the end of breastfeeding). A single C→T change, 13,910 nucleotides before the start of the lactase gene (*LCT*), keeps production high in adults.
>
> Commit to answers: (a) Does the lactase protein's amino-acid sequence change? (b) If the change is beneficial, must it spread?

> [!check]- Answer & Why  
> (a) **No.** The change lies outside *LCT*'s codons. It affects how much *LCT* is transcribed, not which amino acids are used.
>
> (b) **No.** A carrier may, by chance, pass it to no children. Benefit changes the odds, not the certainty.

### Concrete-to-Abstract Model

#### The grounded case: read the letters

Here is the short DNA window around the change, written in the same direction as *LCT*'s coding strand:

```text
                              ↓ position -13,910
Ancestral:  5'-AGATAAGATAATGTAGCCCCTGGC-3'
Variant:    5'-AGATAAGATAATGTAGTCCCTGGC-3'
```

Protein-binding experiments have used short DNA probes carrying these sequences. "Ancestral" means the version present before the new change arose. The minus sign means "upstream", or before the gene's start. [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC3044188)

> [!question] Strand check  
> Some databases report this same variant as **G→A**, not C→T. Using base pairing, explain how both can be correct.

> [!check]- Answer & Why  
> They describe opposite strands of one DNA molecule. C pairs with G, and T pairs with A. Changing a C·G base pair to a T·A pair reads as C→T on one strand and G→A on the other. It is one mutation, not two.

The variant sits inside an intron of a neighbouring gene, *MCM6*. An intron is a stretch removed from RNA during splicing. It can still contain an enhancer for a different gene. Because the change is far from *MCM6*'s splice sites, *MCM6* splicing is expected to be unaffected [Inference].

#### The structural model

```mermaid
flowchart TD
    A["1. DNA: C to T in an enhancer"] --> B["2. Molecule: Oct-1 binds more strongly, more LCT transcription"]
    B --> C["3. Cell: adult intestinal cells keep making lactase"]
    C --> D["4. Organism: adult digests lactose"]
    D --> E["5. Fitness: more surviving offspring?"]
    E --> F["6. Inheritance: copy passed on through gametes"]
    F --> G["7. Population: allele frequency changes"]
    H["Environment: milk, famine, disease"] --> E
    I["Population size, gene flow, mating pattern"] --> G
```

**Invariant:** each arrow is a separate claim with its own conditions and its own possible test. Knowing link 1 does not give you link 7.

### Worked → Faded Practice + Misconception Repair

#### Worked example, links 1–4: from letter to phenotype

**Link 1, DNA.** C→T in a cis-acting site, meaning it affects the gene on the same DNA molecule.  
*Why check this first?* Location decides which tools apply. This is not in a codon, so the codon table cannot give the effect.

**Link 2, molecule.** The T version interacts with a transcription factor called Oct-1 and raises activity from the lactase promoter in laboratory tests. The increase is about twofold in cultured human intestinal-type cells.  
*Why is Oct-1 not the whole story?* In those tests, Oct-1 boosted expression only when a second factor, HNF1α, was also supplied. This is combinatorial control. [nih.gov +2](https://pubmed.ncbi.nlm.nih.gov/16301215/)

**Link 3, cell.** Adult cells lining the small intestine keep transcribing *LCT*, so they keep translating the same lactase protein.  
*Why only these cells?* Every body cell carries the T, but only cells with the right factor combination and open chromatin use this gene.

**Link 4, organism.** Lactose is split in the small intestine. One T copy is generally enough, so persistence is inherited as a dominant trait.  
*Why does dose matter?* The chromosome carrying T supplies enough enzyme even if the other chromosome's *LCT* is turned down. [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC3116366)

**What could overturn link 2?** Take a person with one C and one T. Use a harmless letter difference inside the mRNA to tell the two chromosomes' transcripts apart. The model predicts more *LCT* mRNA from the T chromosome. Equal amounts in adult intestine would count strongly against the claimed cis effect.

#### Worked example, links 5–7: from phenotype to forecast

Use these **invented teaching numbers**. Relative fitness $w$ compares reproductive success: TT = 1.00, CT = 1.00, CC = 0.95. The T allele starts at $p=0.10$, so C is at $q=0.90$. The T is in the germline, so gametes can carry it.

| Genotype | Frequency before selection | × fitness | Weighted share |
| --- | --- | --- | --- |
| TT | $p^2=0.01$ | 1.00 | 0.0100 |
| CT | $2pq=0.18$ | 1.00 | 0.1800 |
| CC | $q^2=0.81$ | 0.95 | 0.7695 |

The average fitness is the sum, $\bar w = 0.9595$. All TT gametes and half of CT gametes carry T:

$$
p'=\frac{0.0100+\tfrac12(0.1800)}{0.9595}\approx 0.104
$$

*Why divide by $\bar w$?* It turns the weighted shares back into proportions of a whole.

Now add population size. $N$ is the number of individuals, each with two copies, so there are $2N$ copies. The typical chance wobble in the number of T copies is about $\sqrt{2N\,p'(1-p')}$. Treat this standard result as a ruler for drift.

| Population | Expected extra T copies from selection | Typical chance wobble | Reading |
| --- | --- | --- | --- |
| $N=50$ | about 0.4 of 100 | about 3 | Drift can easily hide or reverse the rise |
| $N=50{,}000$ | about 420 of 100,000 | about 97 | A rise is strongly expected |

**The conditional prediction:**

> **If** T carriers keep this fitness advantage, the population stays large, and migration does not swamp the change, **then** T should tend to rise. **I would reject or revise this** if large, well-controlled samples showed carriers leaving no more offspring than non-carriers, or if frequencies across generations failed to rise beyond what drift and migration explain.

#### Misconception repair 1: "The DNA change alone predicts evolution"

**Wrong.** The DNA letter is identical in every row below, but the forecast is not.

| Situation | Forecast |
| --- | --- |
| No lactose in the adult diet, and no other effect of T | No selection from milk digestion; drift and migration govern T |
| Lactose eaten, digestion affects survival, large population | T tends to rise |
| Same advantage, very small population | Rise, fall or loss all remain realistic |

The environment also did not write the T. Mutation is not directed by need: milk could change which existing carriers reproduced more, not cause the useful mutation to appear.

#### Misconception repair 2: "A beneficial new allele is guaranteed to spread"

**Wrong.** Suppose one CT person has the only T, has a CC partner, and has two children. Each child misses T with probability $\tfrac12$. By the AND rule:

$$
P(\text{T is not passed on})=\tfrac12\times\tfrac12=\tfrac14
$$

The allele has a 25% chance of disappearing in one generation in this family, however useful it might have been.

#### Boundary: what is still debated

The link from T to lactase expression is much better supported than the historical reason T spread.

- A 2022 study found that milk use was widespread in Europe from the early farming period, and that varying selection with the amount of milk use explained the genetic data no better than constant selection. [discovery.ucl.ac.uk](https://discovery.ucl.ac.uk/cgi/export/eprint/10155389/Refer/discovery-eprint-10155389.refer)
- Its authors proposed that famine and infectious disease made milk harmful to people without persistence. This is a supported proposal, not a settled cause. [discovery.ucl.ac.uk](https://discovery.ucl.ac.uk/cgi/export/eprint/10155389/Refer/discovery-eprint-10155389.refer)
- For warmer regions, other researchers argue that milk as a fairly germ-free fluid is a more plausible explanation. [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC7615474)

Also, one phenotype can have several genetic routes. Other nearby variants, at positions -13907, -13915 and -14010, show similar activity in laboratory work. So a persistent adult without -13910 T does not disprove what T does. [discovery-pp.ucl.ac.uk](https://discovery-pp.ucl.ac.uk/1524821/1/Liebert_In-vitro-functional-analyses.pdf)

#### Faded practice: a coding change on pale sand

This case is invented. Gene *D* encodes an enzyme needed to make dark fur pigment in mice. The coding strand begins:

```text
Ancestral: 5'-ATG AAA TGG GGC CAG ...-3'   (about 400 codons in total)
Variant:   5'-ATG AAA TGA GGC CAG ...-3'
```

Given: one working copy makes a mouse dark. The mice live on pale sand where owls hunt. Fitness is DD = 0.80, Dd = 0.80, dd = 1.00. The variant allele d starts at $q=0.20$. The population is large and closed to migration.

| Link | Your task |
| --- | --- |
| 1. DNA | *Done:* G→A in codon 3, germline |
| 2. Molecule | **Fill in** |
| 3–4. Cell and organism | **Fill in** for Dd and dd |
| 5. Fitness | *Done:* pale mice are favoured here |
| 6. Inheritance | *Done:* gametes can carry d |
| 7. Population | **Calculate $q'$ and write a falsifier** |

> [!question] Complete the missing links  
> Give the codon effect, both phenotypes, $q'$, and one observation that would overturn your forecast.

> [!check]- Answer & Why  
> **Molecule:** the mRNA codon UGG (tryptophan) becomes UGA (stop). The protein ends after two amino acids, so loss of function is expected.
>
> **Phenotype:** Dd mice are dark because one working copy is enough. dd mice are pale because neither copy supplies the enzyme.
>
> **Population:** with $p=0.8$, the genotype shares are DD 0.64, Dd 0.32 and dd 0.04.
>
> $$
> \bar w=0.64(0.8)+0.32(0.8)+0.04(1)=0.808
> $$
>
>
>
> $$
> q'=\frac{\tfrac12(0.32)(0.8)+0.04}{0.808}\approx 0.208
> $$
>
> The rise is small because most d copies are hidden in dark carriers, where selection on fur colour cannot distinguish them.
>
> **Falsifiers:** dd mice survive or reproduce no better than dark mice on pale sand, or dd mice turn out to have normal dark pigment. The second breaks an earlier link, so the forecast built on it must be rebuilt.

### Exit Check (Production & Transfer)

Answer without looking back.

> [!question] 1. Causal explanation  
> Two populations carry the same persistence variant at the same starting frequency. Explain why its frequency could rise in one and disappear in the other.

> [!check]- Answer & Why  
> The same DNA change can raise *LCT* expression in both, but fitness depends on the environment. Where digesting lactose affects survival or reproduction, selection can favour T. Where it does not, that advantage is absent.
>
> Population size also matters. Even with the same advantage, random gamete sampling in a small population can remove every T copy. Migration can also raise or lower its frequency. A good answer separates **what the variant does** from **what happens to its frequency**.

> [!question] 2. Unaided transfer  
> This case is invented. In a lake fish, gene *A* is needed to build protective body plates. A germline G→A change hits the **first nucleotide of intron 2**:
>
> 
>
```text
Ancestral: ...exon 2 ...AAG | GTAAGT... intron 2
Variant:   ...exon 2 ...AAG | ATAAGT... intron 2
```
>
> Call the variant allele a. Assume Aa fish have fewer plates than AA, and aa fish have almost none. The lake has no plate-relevant predators, and building plates is costly. Fitness is AA = 0.90, Aa = 0.95, aa = 1.00. The a frequency is 0.05, and there are 40 breeding fish.
>
> Write every link from sequence to forecast, calculate the expected frequency after selection, judge the effect of drift, and name evidence that would overturn your claims.

> [!check]- Answer & Why  
> **1. DNA:** the change destroys the usual GT at the start of an intron. It is in the germline.
>
> **2. Molecule:** splicing is expected to fail at that site. Possible results include a skipped exon, a retained intron or use of another site. The sequence alone does not tell you which.
>
> **3–4. Cell and organism:** plate-building cells receive less working protein, giving fewer plates in Aa and almost none in aa, as stated.
>
> **5. Fitness:** in this lake, saving the cost of plates favours a.
>
> **6. Inheritance:** gametes can transmit a.
>
> **7. Population:** genotype shares are AA 0.9025, Aa 0.095 and aa 0.0025.
>
> $$
> \bar w=0.9025(0.90)+0.095(0.95)+0.0025(1)=0.905
> $$
>
>
>
> $$
> q'=\frac{\tfrac12(0.095)(0.95)+0.0025}{0.905}\approx 0.0526
> $$
>
> **Drift:** there are 80 copies. Selection raises the expected number from 4 to about 4.2, while the typical chance wobble is about $\sqrt{80(0.0526)(0.947)}\approx 2$. Chance is much larger than the one-generation push, so a may fall or even be lost.
>
> **Conditional forecast:** if these fitness values persist and no fish migrate, a is favoured on average, but its actual path is uncertain.
>
> **Overturning evidence:** normal splicing of the variant's RNA breaks link 2. Normal plates in aa fish break link 4. No reproductive advantage, or a disadvantage, breaks link 5. A single generation in which a falls would **not** by itself overturn the forecast, because drift predicts that this can happen.

### Retention Anchors

**Core primitives**

- **Chain:** DNA → molecule → cell → organism → fitness → inheritance → population.
- **Conditional prediction:** *if* these conditions hold, *then* this is expected; *revise if* this is observed.

**Causal edges**

- Location in the DNA tells you which molecular question to ask.
- Expression in particular cells connects a molecular change to a trait.
- Environment connects a trait to fitness.
- Only heritable copies reach the next generation.
- Selection gives a direction on average; drift adds chance.

**Boundary conditions**

- A sequence change suggests an effect; experiments test it.
- Fitness values belong to a particular environment and time.
- The one-generation calculation used here assumes random gamete union and, by itself, leaves out drift, migration and new mutation.
- Good evidence for what a variant does is not automatically evidence for why it spread.
