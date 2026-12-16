## Capstone II: From Environmental Perturbation to Response

### Advance Organizer

**Where you are.** This is the final unit. You have followed information from DNA to RNA to protein, through the switches that set how much of each product a cell makes, and out to how allele frequencies move in populations. Here you use all of it on one question: *when the environment changes, what happens to a cell, and what happens to a population?*

**What you already have (one sentence each).**

- *Signals, Stress, and Control After Transcription (ch06.it07):* cells read signals and adjust the amount of a gene's product, and amount always equals production minus removal.
- *Variation First, Selection Second (ch08.it01):* heritable variants arise by mutation before any pressure appears, and need does not steer mutation.
- *Natural Selection and Relative Fitness (ch08.it02):* relative fitness compares offspring numbers and updates allele frequencies one generation at a time.
- *Genetic Drift (ch08.it04):* in small populations chance alone moves frequencies and can erase variants.
- *Gene Flow, Mating Patterns, and Mutation Pressure (ch08.it05):* alleles arriving from outside, and recurring mutation, also shift frequencies.
- *Capstone I (ch08.it08):* you traced one mutation from nucleotide to population outcome.

**The problem this unit solves.** Faced with an antibiotic, a heat wave, or an insecticide, people merge two different events: a living cell adjusting, and a population changing. The two run on different clocks, have different causes, and reverse at very different speeds. Merging them produces confident wrong predictions.

#### The two new ideas

- **Physiological response** (when sustained, called *acclimation*): a change in what an individual's existing genes are doing, such as how much product they make. A signal triggers it, and the DNA sequence does not change. It fades when the signal goes away.
- **Evolutionary change**: a change in the frequencies of heritable variants in a population from one generation to the next. It happens to the population, never to one cell.
- **Perturbation-to-prediction protocol**: a five-step routine, defined in the model section, for predicting both kinds of change separately for any new perturbation.

---

### Entry Prediction

> [!question] Entry Prediction: one flask, three questions  
> A flask holds $10^9$ *E. coli* cells in rich medium, each dividing about every 30 minutes. 99% of the cells lack a two-gene "tet module" and 1% carry it. The module has three parts: the *tetR* gene (makes a repressor protein, TetR), the *tetO* operator (a DNA site where TetR can bind), and the *tetA* gene (makes TetA, a pump that exports tetracycline). Tetracycline can bind TetR.
>
> At hour 0 you add tetracycline. At hour 6 you wash it out and keep growing for 10 more drug-free hours.
>
> 1. At hour 1, a module-carrying cell is making lots of TetA. Did that cell's DNA sequence change?
> 2. By hour 6 (12 generations) nearly every cell carries the module. Is this the same *kind* of change as in question 1? What exactly changed, and in what?
> 3. After the wash-out and 10 more drug-free hours, is the share of module carriers back near 1%? Commit to yes or no, with one reason.

> [!check]- Answer & Why
>
> 1. **No.** The genes were already there. The drug acts as an inducer: it binds TetR, TetR changes shape (allostery) and lets go of *tetO*, and the cell transcribes *tetA*. That is a change in expression from unchanged DNA, a physiological response.
> 2. **Different kind.** No cell's DNA was edited. The *mix* of cells changed because carriers left more offspring than non-carriers. What changed is a genotype frequency in a population, which is evolutionary change.
> 3. **No, it stays near 100%.** Carrying the module without the drug costs only a little, so selection against carriers is weak. The worked example below shows that undoing a fast rise takes over 1,000 generations. Selection can rise fast and fall slowly.

---

### Concrete-to-Abstract Model

#### Concrete: two clocks in one flask

**Tetracycline** is an antibiotic, a chemical that stops bacteria from growing. It enters the cell, binds the small ribosomal subunit, and blocks charged tRNAs from entering the A site. Elongation halts, so the cell cannot make protein. **TetA** is an *efflux pump*, a membrane protein that exports a molecule out of the cell. Here the stressor is itself the inducer, so no relay is needed between sensing and response.

| Time after drug | What happens | Clock | DNA sequence changed? | Undone by removing the signal? |
| --- | --- | --- | --- | --- |
| Minutes | Drug binds TetR; TetR leaves *tetO*; *tetA* is transcribed and translated; pump appears | Cell | No | Yes, within a few generations as the pump is diluted |
| Hours (about 12 generations) | Module-carrying cells out-reproduce the others; the mix shifts | Generation | No cell is edited; frequencies change | Only slowly, by selection against a small cost |
| Rare, any time | A new mutation breaks *tetR* in one lineage | Generation (supply of variants) | Yes, in that lineage | Only by another rare mutation or by selection |

In bacteria the two clocks overlap in real time: a six-hour course spans about 12 generations. That overlap is exactly why they get confused, and why you separate them on paper.

#### Three genotypes, one environment dial

| Genotype | *tetR* | *tetO* | *tetA* | Phenotype, no drug | Phenotype, drug present |
| --- | --- | --- | --- | --- | --- |
| **S** (susceptible) | absent | absent | absent | No pump; grows normally | No pump; growth badly slowed |
| **I** (inducible) | intact | intact | intact | Pump off | Pump induced; grows |
| **C** (constitutive) | broken | intact | intact | Pump always on (wasteful) | Pump on; grows |

The same genotype I gives different phenotypes in different environments. A gene sets a *range* of possible responses, not a fixed outcome.

#### Representational: the switch

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 310" role="img" aria-labelledby="tet-title tet-desc" font-family="sans-serif" font-size="13" fill="currentColor">  
 <title id="tet-title">Tet module with and without tetracycline (svg_diagram)</title>  
 <desc id="tet-desc">Panel A: repressor TetR sits on the tetO operator between the tetR and tetA genes, so tetA is off. Panel B: tetracycline binds TetR, TetR leaves tetO, and tetA is transcribed to make the pump.</desc>  
 <text x="10" y="20" font-weight="bold">A. No tetracycline: pump gene OFF</text>  
 <rect x="20" y="80" width="130" height="34" fill="none" stroke="currentColor" />  
 <text x="85" y="102" text-anchor="middle">tetR gene</text>  
 <rect x="165" y="80" width="40" height="34" fill="currentColor" fill-opacity="0.35" stroke="currentColor" />  
 <text x="185" y="132" text-anchor="middle" font-size="12">tetO</text>  
 <rect x="220" y="80" width="170" height="34" fill="none" stroke="currentColor" />  
 <text x="305" y="102" text-anchor="middle">tetA gene (pump)</text>  
 <circle cx="185" cy="58" r="17" fill="none" stroke="currentColor" stroke-width="2" />  
 <text x="185" y="62" text-anchor="middle" font-size="11">TetR</text>  
 <line x1="185" y1="75" x2="185" y2="80" stroke="currentColor" stroke-width="2" />  
 <text x="410" y="88">TetR sits on tetO;</text>  
 <text x="410" y="106">RNA polymerase blocked;</text>  
 <text x="410" y="124">little TetA made</text>  
 <line x1="10" y1="150" x2="630" y2="150" stroke="currentColor" stroke-opacity="0.3" />  
 <text x="10" y="172" font-weight="bold">B. Tetracycline present: pump gene ON</text>  
 <rect x="20" y="232" width="130" height="34" fill="none" stroke="currentColor" />  
 <text x="85" y="254" text-anchor="middle">tetR gene</text>  
 <rect x="165" y="232" width="40" height="34" fill="currentColor" fill-opacity="0.35" stroke="currentColor" />  
 <text x="185" y="284" text-anchor="middle" font-size="12">tetO (empty)</text>  
 <rect x="220" y="232" width="170" height="34" fill="none" stroke="currentColor" />  
 <text x="305" y="254" text-anchor="middle">tetA gene (pump)</text>  
 <circle cx="290" cy="198" r="17" fill="none" stroke="currentColor" stroke-width="2" />  
 <text x="290" y="202" text-anchor="middle" font-size="11">TetR</text>  
 <circle cx="312" cy="187" r="5" fill="currentColor" />  
 <text x="324" y="190" font-size="12">tetracycline</text>  
 <line x1="215" y1="298" x2="395" y2="298" stroke="currentColor" stroke-width="2" marker-end="url(#arr)" />  
 <text x="410" y="240">Drug-bound TetR changes</text>  
 <text x="410" y="258">shape and leaves tetO;</text>  
 <text x="410" y="276">tetA is transcribed;</text>  
 <text x="410" y="294">pump is made</text>  
</svg>

Read the diagram as the repressor–operator logic you already know: binding by complementary shape, released by an inducer that reshapes the repressor.

#### Structural: the two clocks and where they touch

```mermaid
flowchart TB
  P["Perturbation: tetracycline added to the flask"]
  subgraph CELL["Cell clock: one cell, minutes to hours, DNA unchanged"]
    A1["Drug binds TetR"] --> A2["TetR leaves tetO"] --> A3["tetA transcribed, pump made"] --> A4["Drug exported, ribosomes resume"]
  end
  subgraph POP["Generation clock: many divisions, allele frequencies change"]
    B1["Heritable variants S, I, C exist before the drug"] --> B2["Drug sets relative fitness of each"] --> B3["Higher fitness leaves more offspring"] --> B4["Genotype frequencies shift"]
  end
  P --> A1
  P --> B2
  A4 -.->|"capacity to respond is inherited, the response is not"| B2
  B4 -.->|"fraction of cells able to respond changes"| A1
```

#### Abstract: the invariant and the protocol

**Invariant.** Every perturbation raises two separate questions.

- **Cell question:** same genome, so what do the control points change? The change is reversible when the signal leaves, and it is limited to responses the genome already encodes.
- **Population question:** different genomes, so who leaves more offspring? This needs heritable variation. It changes frequencies, and it is undone only by selection, mutation, drift, or gene flow, at the speed their strengths allow.

The two clocks touch at one point: the *capacity* to respond (intact *tetR*, *tetO*, *tetA*) is a heritable trait that selection can favor, but the response itself is not inherited.

**Boundary.** Expression states can be remembered through cell division by marks on the same DNA (methylation, chromatin). That memory fades or persists without changing the sequence, so allele frequencies stay the same. Do not count it as evolutionary change.

**The Perturbation-to-Prediction Protocol**

1. **Name the perturbation and both clocks.** What changed? Which events fit inside one cell's life, and which need generations?
2. **Cell clock: trace the response.** Signal → control point → amount of product → cell phenotype. State what removes the product once the signal leaves.
3. **Generation clock, supply.** Which heritable variants already exist, arise by mutation (expected count = opportunities × rate), or arrive by transfer? Trace each through the gene-map checklist to a phenotype *in this environment*.
4. **Generation clock, selection.** Assign relative fitness in this environment and update frequencies. Flag drift if the population is small.
5. **Lift the pressure and state the claim.** Consider the cost of each variant, the variation remaining, compensatory mutations, and gene flow or transfer. End with: "I predict X, unless Y; evidence that would prove me wrong is Z."

---

### Worked → Faded Practice + Misconception Repair

#### Worked Example 1: the protocol on the anchor flask

**Step 1, perturbation and clocks.** Tetracycline is added at hour 0 and removed at hour 6. At 30 minutes per generation, the drug course lasts 12 generations. Cell-clock events (minutes) and generation-clock events (12 divisions) overlap, so we track them separately.

**Step 2, cell clock (an I cell).**

- **Signal:** drug enters and binds TetR.
- **Control point:** TetR changes shape and leaves *tetO*, so transcription initiation resumes.
- **Amount:** *tetA* mRNA is made, then TetA, which is inserted into the membrane.
- **Phenotype:** the drug is exported, ribosomes resume, and growth resumes.
- **Genotype:** unchanged.
- **Removal after washout:** once the drug is gone, TetR rebinds *tetO* and synthesis stops. In this teaching model TetA is stable, so it is removed only by dilution, and each division halves each cell's pump content.

*Why this matters:* amount = production − removal. When production stops, the only removal is dilution, so physiological reversal takes a few generations at most.

**Step 3, supply.** The variants are S (no module) and I, with I at 1% from earlier history. The drug did not create I. S cells exposed for any length of time cannot make a pump, because they have no *tetA* gene to switch on.

#### Worked Example 1, continued: selection and the ratio rule

**Step 4, selection.** Invented, illustrative relative fitness with drug: $w_I = 0.90$, $w_S = 0.30$. With $p$ the fraction of I cells and $q = 1-p$, the one-generation update is

$$
p' = \frac{p\,w_I}{p\,w_I + q\,w_S}
$$

First generation: $p' = \dfrac{0.01 \times 0.90}{0.01 \times 0.90 + 0.99 \times 0.30} = \dfrac{0.0090}{0.3060} \approx 0.029$.

Dividing the I share of the new generation by the S share gives a shortcut. Let $k = p/q$ be I cells per S cell. Each generation $k$ is multiplied by $w_I/w_S$, so

$$
k_n = k_0\left(\frac{w_I}{w_S}\right)^n, \qquad p = \frac{k}{1+k}
$$

Here $k_0 = 1/99 \approx 0.0101$ and $w_I/w_S = 3$.

| Generation $n$ | $k_n$ | Fraction I ($p$) |
| --- | --- | --- |
| 0 | 0.0101 | 0.010 |
| 1 | 0.030 | 0.029 |
| 3 | 0.27 | 0.214 |
| 5 | 2.45 | 0.711 |
| 8 | 66 | 0.985 |
| 12 | 5,367 | 0.9998 |

**Step 5, lift the pressure.**

- **Cell clock:** pump content per cell goes 100% → 50% → 25% → 12.5% → 6.25% over four generations. It is under 1% by generation 7 (3.5 hours).
- **Generation clock:** without drug, carrying the module costs a little. Take invented values $w_I = 0.99$, $w_S = 1.00$. Then $k$ is multiplied by 0.99 per generation. After 20 drug-free generations, $k = 5{,}367 \times 0.99^{20} \approx 4{,}390$, so $p$ is still about 0.9998. For $k$ to fall to 1 (equal numbers) takes about 850 generations. To return to 1% carriers ($k \approx 0.0101$) takes about 1,300 generations, roughly four weeks of nonstop growth.

**Claim:** "After wash-out, individual cells lose their pumps within hours, yet the population stays almost entirely module-carrying for weeks, unless the module's cost is larger than about 1% or S cells re-enter. Evidence that would prove me wrong: carriers declining by tens of percent within a few dozen drug-free generations."

*Asymmetry:* the drug set a threefold fitness gap, so the gain took a handful of generations. The cost set a 1% gap, so the loss takes over a thousand.

#### Worked Example 2: tracing a mutation to the population

**Teaching fragment (invented, not the real *tetR* sequence).** We write the coding strand 5'→3'. The mRNA is the same sequence with U in place of T. Positions count from the A of ATG.

| Codon | Amino acid | Codon | Amino acid |
| --- | --- | --- | --- |
| AUG | Met (start) | AUA | Ile |
| UCU | Ser | GUA | Val |
| AGA | Arg | AAG | Lys |
| UUA | Leu | UGA | Stop |
| GAU | Asp | UAA | Stop |
| AAA | Lys | GUG | Val |
| AGU | Ser | AUU | Ile |
| AAC | Asn |  |  |

**Original, 33 bases = 11 codons:**

| Codon # | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Coding DNA | ATG | TCT | AGA | TTA | GAT | AAA | AGT | AAA | GTG | ATT | AAC |
| Amino acid | Met | Ser | Arg | Leu | Asp | Lys | Ser | Lys | Val | Ile | Asn |

**Mutation: delete the G at position 13** (first base of codon 5). The reading frame is set by the start codon and read in threes, so every triplet after the deletion shifts. Regroup the remaining string:

| Codon # | 1–4 | 5 | 6 | 7 | 8 | 9 |
| --- | --- | --- | --- | --- | --- | --- |
| Coding DNA | ATG TCT AGA TTA | ATA | AAA | GTA | AAG | TGA |
| Amino acid | Met Ser Arg Leu | Ile | Lys | Val | Lys | Stop |

Result: Met-Ser-Arg-Leu-Ile-Lys-Val-Lys, then stop. Four correct residues are followed by four wrong ones and a premature stop. About 3 of the 64 codons are stops, so a shifted frame hits one after roughly 20 codons on average. Ours came after 5.

**Gene-map consequence.** This is a frameshift with a downstream premature stop, so the TetR protein is truncated and non-functional, a loss of function. Losing a repressor *raises* output of its target: *tetA* is now transcribed with or without drug. This is a C cell.

**Cell clock.** The C cell has no response to wait for, so it has no lag. It also pays continuously for a pump it does not always need, which wastes energy and crowds the membrane.

**Generation clock.** Invented fitness values:

| Environment | $w_I$ | $w_C$ | C:I ratio multiplied by |
| --- | --- | --- | --- |
| Drug | 0.90 | 1.00 | 1.11 per generation |
| No drug | 0.99 | 0.85 | 0.86 per generation |

**Supply (spiral to ch02.it05).** After proofreading and mismatch repair, errors occur at about $10^{-10}$ per base per generation (order of magnitude). Suppose about 300 positions in *tetR* would wreck the repressor when changed. The rate per cell is $300 \times 10^{-10} = 3 \times 10^{-8}$ per generation. With $10^9$ I cells, expected new C cells = $10^9 \times 3 \times 10^{-8} = 30$ per generation. These arise whether or not drug is present, so mutation did not respond to need.

Selection acts on *differences*. Because I cells already resist, C's edge is only 1.11-fold per generation. After 12 generations, $1.11^{12} \approx 3.5$, so C stays rare during the course.

**Boundary: transfer.** In real bacteria, resistance genes like these often ride on mobile DNA such as a *plasmid*, a small circular DNA that replicates separately from the chromosome. It can be passed to a neighbor by contact (conjugation), and cells can also take up DNA from their surroundings (the transformation you met in Biology 01). An S cell can therefore become an I cell in one step, with no mutation and no selection acting on that cell's lineage.

---

#### Faded Step 1: trace a different mutation

> [!question] Faded Step 1: nonsense instead of frameshift  
> A different I cell has a single substitution: position 16 changes from A to T. (Same fragment and position counting as above.)
>
> 1. Position 16 is in codon 6. Original codon AAA → new codon **TAA** (given).
> 2. mRNA codon: ___. From the table: ___.
> 3. Protein made: Met-Ser-Arg-Leu-Asp-___.
> 4. Gene-map category: ___.
> 5. Cell clock, no drug present: what happens to *tetA* output, and why?
> 6. Generation clock: which fitness row from Worked Example 2 applies, and how does this protein differ from the frameshift mutant's protein?

> [!check]- Answer & Why  
> 2. UAA, a stop codon.  
> 3. Met-Ser-Arg-Leu-Asp (five residues, then the ribosome terminates).  
> 4. Nonsense substitution (premature stop).  
> 5. No functional repressor is made, so *tetO* stays empty and *tetA* is transcribed without any signal, the same constitutive phenotype as a C cell.  
> 6. The same fitness values apply (1.00 vs 0.90 with drug; 0.85 vs 0.99 without), because fitness follows the *phenotype* (no repressor), not the molecular route. The proteins differ: the nonsense protein is five correct residues, while the frameshift protein is four correct plus four wrong. Two different DNA changes reach the same phenotype and the same population consequences.

#### Faded Step 2: production minus removal

> [!question] Faded Step 2: how fast does the cell clock reverse?  
> At hour 6 the drug is gone and TetR re-binds *tetO*, so new TetA synthesis stops within minutes. TetA is stable and is removed only by dilution at division. A cell starts with 100 units of pump.  
> Fill in: after 1 generation ___ units; after 3 generations ___ units. After how many generations is it under 1 unit (1%), and how many hours is that at 30 minutes per generation?

> [!check]- Answer & Why  
> 50 units; 12.5 units. After 6 generations it is $100/64 \approx 1.6$ units, still above 1. After 7 it is $100/128 \approx 0.78$, below 1. So **7 generations, or 3.5 hours.** Production is zero, so removal by dilution alone sets the pace. This is far faster than the roughly 1,300 generations needed to undo the *population* change, because the cell clock needs no change in genotype frequencies.

---

#### Misconception Repair

**Misconception 1: "The cells acclimated, so they adapted."**

*Why it feels right.* Both processes fit organism to environment, and in bacteria both appear within hours. Some people go further and say the cells "learned" to resist the drug.

*What the evidence says.*

- An induced I cell's DNA is unchanged, and its pump content is gone within about 7 generations of washout.
- S cells exposed for any length of time never make a pump, because they have no *tetA* gene. Exposure does not write new genes. Replica-plating evidence (ch08.it01) shows resistant variants exist *before* exposure, so a Lamarckian "need-driven" prediction fails.
- What is inherited is the DNA of the module, the *capacity* to respond. Selection favored that capacity.
- The same genotype I gives pump-on or pump-off depending on the environment. A genotype sets possibilities, not a deterministic outcome.

*Repair:* **response is a phenotype of the cell clock; adaptation, in the evolutionary sense, is a frequency change on the generation clock.**

**Misconception 2: "Remove the pressure and the population returns to how it was."**

*Why it feels right.* Selection really does reverse direction when the environment reverses.

*What the evidence says.* Direction reverses, but speed and completeness do not follow. Four things set them:

- **Cost.** A 1% cost took about 1,300 generations to undo in Worked Example 1. A 10% cost is much faster, and a 0% cost never reverses.
- **Remaining variation.** At hour 6 the S fraction is $1/(1+5367) \approx 0.000186$. Restart a flask from a random 1,000-cell sample and the chance of picking up no S cell at all is $(1-0.000186)^{1000} \approx 0.83$ (the AND rule for independent picks). A bottleneck can erase what selection would have restored.
- **Compensatory mutations.** A second mutation can cut the cost without losing resistance. For example, a weaker *tetA* promoter might raise a C cell's drug-free fitness from 0.85 toward 0.98 while it still resists. These mutations can occur at many sites, so they are far more likely than an exact reversal of the original change.
- **Transfer and flow.** Resistance genes on mobile elements can arrive from other cells, so the population can regain resistance without any local mutation or selection history.

*Repair:* **reversal is conditional: it depends on cost, remaining variation, compensation, and what arrives from outside.**

> [!question] Diagnose two new claims  
> Claim A: "A yeast culture heated to 40 °C raises chaperone production within an hour, so the yeast have evolved heat tolerance."  
> Claim B: "After a hospital stops using an antibiotic for five years, its bacteria will be as susceptible as before."  
> For each, say true, false, or partly true, and give the evidence you would check.

> [!check]- Answer & Why  
> **A is false as stated.** Chaperones refold proteins that heat has damaged (the condition-dependent stability from earlier units). Turning up their genes through a transcription factor is a physiological response of the same genome, and it reverses when the heat ends. It would count as evolution only if heritable variants differing in heat tolerance (or in the ability to respond) changed in frequency across generations. Check allele frequencies or whether tolerance persists after removing the heat for several generations.  
> **B is partly false.** Reversal is possible but not automatic. If the resistance carries a real cost, susceptible cells will gradually take over. If the cost is near zero, has been compensated, or the gene sits on a plasmid that is kept or re-imported, resistance can persist. Predict slow and incomplete return unless the cost is large. Measure the cost, the compensatory changes, and the mobile-element content.

---

### Exit Check (Production & Transfer)

> [!question] Exit 1: explain the anchor  
> In the anchor flask, the population is about 99.98% I cells at hour 6. Grow it drug-free until hour 16, then add tetracycline again.  
> (a) Describe what each I cell does in the first hour after re-dosing, and why no new mutation is needed.  
> (b) Compare how this population grows with a flask that was never exposed and contains only S cells. Answer in terms of genotypes and relative fitness.  
> (c) A colleague says "those cells remembered the drug from before." Give one piece of evidence from this unit that refutes this, and name what *is* inherited.

> [!check]- Answer & Why  
> (a) By hour 16 the old pump has been diluted to under 1% (it was gone by about hour 9.5), and TetR sits on *tetO*. The drug enters, binds TetR, TetR leaves *tetO*, and *tetA* is transcribed, so the pump is rebuilt and the drug exported. This is the same response as the first time, and it needs no mutation because every component is already encoded in each cell's DNA.  
> (b) Almost every cell is I, so growth continues at roughly the I rate (relative fitness about 0.90 under drug). A flask of only S cells, with fitness about 0.30, stalls, because S cells have no *tetA* gene and no regulatory response can create one. A single mutation cannot build the whole module, so recovery in that flask would need gene transfer.  
> (c) The pump content fell below 1% within about 7 generations of washout, so no pump "memory" is stored in the cells. S cells never developed a pump despite exposure. What is inherited is the DNA module (*tetR*, *tetO*, *tetA*), the capacity to respond, not the response itself.

> [!question] Exit 2: a new perturbation, a new mechanism  
> A culture of $10^9$ haploid bacteria is exposed at hour 0 to **rifampicin**, a drug that binds the β subunit of RNA polymerase and blocks RNA synthesis. Assume no regulated response (teaching stipulation). One allele **R** changes codon 531 of the gene for that subunit (*rpoB*) from UCG to UUG. (From the standard code: UCG = Ser, UUG = Leu.) All numbers below are invented for teaching.  
> (a) Classify this mutation with the gene-map checklist. Why could a change in side-chain class weaken drug binding?  
> (b) About 20 different single-base changes in *rpoB* would give resistance, each at $10^{-10}$ per base per generation. How many new resistant cells are expected per generation in $10^9$ cells? Does the drug have to be present for them to arise?  
> (c) Which clock explains why R cells survive? Does an R cell do anything in response to the drug?  
> (d) With drug: $w_R = 1.00$, $w_S = 0.05$; at hour 0, $k_0 = 10^{-8}$ resistant cells per susceptible cell; 30-minute generations. What fraction is R after generation 6 and after generation 7? (Use $k_n = k_0(w_R/w_S)^n$ and $p = k/(1+k)$.)  
> (e) After generation 7 the drug is removed. R's RNA polymerase works more slowly: drug-free $w_R = 0.90$, $w_S = 1.00$. Predict the direction and approximate speed of return to the original composition, then name two things that could stop the return from completing.

> [!check]- Answer & Why  
> (a) UCG → UUG is a single-base substitution (C→U at the second position) that changes Ser to Leu: a **missense** change. Ser's side chain is polar with a hydroxyl group, and Leu's is hydrophobic. Drug binding is specific, by complementary shape and charge, so swapping a surface residue in the binding site can weaken it. The same change may also slow the polymerase, which sets up a cost.  
> (b) $20 \times 10^{-10} = 2 \times 10^{-9}$ per cell per generation, and $10^9 \times 2 \times 10^{-9} = 2$ new resistant cells per generation. The drug is not needed. These arise at random, so resistant cells already exist when it is added.  
> (c) The **generation clock** (selection among variants that already existed) explains survival. An R cell does nothing in response to the drug. Its target is already altered, so there is no signal, no response, and nothing to undo within its lifetime. This differs from the TetR case, but the protocol applies unchanged.  
> (d) $w_R/w_S = 20$. After 6 generations $k_6 = 10^{-8} \times 20^6 = 10^{-8} \times 6.4 \times 10^7 = 0.64$, so $p = 0.64/1.64 \approx 0.39$. After 7, $k_7 = 12.8$, so $p = 12.8/13.8 \approx 0.93$. R becomes the majority between generations 6 and 7, about 3 hours.  
> (e) Drug-free, $k$ is multiplied by 0.90 each generation, so R declines. Going from $k = 12.8$ back to $10^{-8}$ needs a factor of about $1.3 \times 10^{9}$, roughly 200 generations (about 4 days), faster than the 1% cost case because the cost is 10%. Return can be stopped by **compensatory mutations**, since with about $10^9$ R cells even a modest per-cell rate yields many compensated lineages whose cost is near zero. A **bottleneck** that removes all S cells (drift) also stops it, as does **gene flow** that brings in a different resistant lineage. Stated as a claim: "R declines toward its original level within about a week unless compensated or bottlenecked; compensated lineages would hold steady."

---

### Retention Anchors

**Core primitives**

- A *physiological response* changes amount or activity of existing gene products in one cell, with the sequence unchanged. It ends when the signal ends, at a speed set by production minus removal.
- *Evolutionary change* is a frequency shift in heritable variants across generations, requiring variation, differential reproduction, and time.
- The *capacity to respond* is heritable. The response is not.
- The protocol: (1) name the clocks, (2) trace the cell response, (3) list variants and mutation supply, (4) apply fitness, (5) lift the pressure and state a conditional claim.

**Causal edges**

- Signal → control point → product amount → phenotype (cell clock).
- Mutation (random, before the drug) → variant exists → fitness set by environment → frequency change (generation clock).
- Fitness ratio per generation $w_A/w_B$ multiplies the ratio $k$ of the two variants, so strong pressure acts fast and a small cost acts slowly: rise fast, fall slow.
- Regulatory loss of a repressor *raises* target expression, and different DNA changes (frameshift, nonsense) can lead to the same phenotype.

**Boundary conditions**

- Clocks overlap in bacteria, so separate them on paper. Remembered expression marks are not evolution.
- Reversal depends on cost, remaining variation (drift and bottlenecks), compensatory mutations, and gene flow or transfer, including resistance genes on plasmids.
- The fitness numbers here are invented. In real work, measure them.
- This is the final unit. The protocol is the reusable tool, so apply it to perturbations this course never covered.
