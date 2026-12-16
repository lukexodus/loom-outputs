# Course Blueprint: Biology 02 — Molecular Genetics, Regulation & Evolution

- **Expertise Level:** `novice`
- **Learning Goal:** Trace DNA replication, transcription, translation, gene regulation, and population-genetic change from first principles, and predict the phenotypic or evolutionary consequence of a concrete mutation or environmental perturbation — unaided.
- **Assumed Prerequisites:** Reading English technical prose and simple labeled diagrams, Basic arithmetic with fractions, decimals, and percentages, Rearranging a single equation to solve for one unknown, Treating text as an ordered sequence of symbols and looking up an entry in a table
- **Detected Pre-Training Gaps:** Strong covalent bonds versus weak, reversible interactions and specific binding, Monomers, polymers, reactive groups, and chain directionality, Protein shape–function relationship and enzyme catalysis, Cell organization, the cell cycle, and mitosis, Probability as proportion and the AND/OR rules, Powers of ten, square roots, expected counts, and sampling variation, Using controlled experiments to separate competing hypotheses

## Learner Baseline

Target Expertise Level: novice
General Background: Computer Science student and software engineer with broad, mostly reading-level exposure across software engineering, computer systems, mathematics, natural sciences, economics, accounting, political science, history, and systems thinking. I have just started using constitutional Loom Weave; there may still be gaps in my foundations, so treat me as a novice in every domain and explicitly teach and reinforce prerequisites and fundamentals from first principles rather than assuming mastery.
Do NOT Assume (teach from scratch if needed): Mastery of any domain's foundations or prerequisites — reinforce fundamentals explicitly even if I have encountered the domain before, Syntax-level code recall — I audit code but cannot write it unaided; make me produce it, never assume it, Manual derivation of formulas, Algebraic manipulation beyond rearranging a single equation, Calculus as an active tool (limits, derivatives, integrals), Probability and statistics formalism (distributions, estimators, hypothesis tests), Formal proof technique and abstraction hierarchies, Tutorial-style step-following that never requires unaided production
Domain [Biology | novice]: known=none specified (Prior exposure only; treat as novice and reinforce foundations from first principles.)

## Prerequisite Flow

```mermaid
flowchart TD
    ch00_it01["ch00.it01: Strong Bonds Hold, Weak Bonds Recognize"]
    ch00_it02["ch00.it02: Chains from Parts: Monomers, Polymers, and Direction"]
    ch00_it01 --> ch00_it02
    ch00_it03["ch00.it03: Proteins and Enzymes: Shape Does the Work"]
    ch00_it01 --> ch00_it03
    ch00_it02 --> ch00_it03
    ch00_it04["ch00.it04: Cells and the Copy-then-Split Cycle"]
    ch00_it03 --> ch00_it04
    ch00_it05["ch00.it05: Chance as Proportion"]
    ch00_it06["ch00.it06: Big Numbers, Rates, and Small-Sample Luck"]
    ch00_it05 --> ch00_it06
    ch00_it07["ch00.it07: Testing Models: Predictions and Controls"]
    ch01_it01["ch01.it01: How We Know DNA Carries Heredity"]
    ch00_it02 --> ch01_it01
    ch00_it03 --> ch01_it01
    ch00_it04 --> ch01_it01
    ch00_it07 --> ch01_it01
    ch01_it02["ch01.it02: Nucleotides and the Directional Backbone"]
    ch00_it01 --> ch01_it02
    ch00_it02 --> ch01_it02
    ch01_it03["ch01.it03: The Double Helix: Pairing and Antiparallel Strands"]
    ch00_it01 --> ch01_it03
    ch01_it02 --> ch01_it03
    ch01_it04["ch01.it04: Genes, Chromosomes, and the Information Map"]
    ch00_it04 --> ch01_it04
    ch01_it01 --> ch01_it04
    ch01_it03 --> ch01_it04
    ch02_it01["ch02.it01: Semiconservative Replication: The Meselson–Stahl Test"]
    ch00_it07 --> ch02_it01
    ch01_it03 --> ch02_it01
    ch01_it04 --> ch02_it01
    ch02_it02["ch02.it02: The Polymerase Rulebook: Primers and 5'→3' Growth"]
    ch00_it03 --> ch02_it02
    ch01_it02 --> ch02_it02
    ch02_it01 --> ch02_it02
    ch02_it03["ch02.it03: The Replication Fork: Leading and Lagging Strands"]
    ch01_it03 --> ch02_it03
    ch02_it02 --> ch02_it03
    ch02_it04["ch02.it04: Origins, Chromosome Ends, and Telomeres"]
    ch00_it04 --> ch02_it04
    ch02_it03 --> ch02_it04
    ch02_it05["ch02.it05: Fidelity: Proofreading, Repair, and Error Arithmetic"]
    ch00_it06 --> ch02_it05
    ch02_it02 --> ch02_it05
    ch02_it03 --> ch02_it05
    ch03_it01["ch03.it01: RNA and the Template Strand"]
    ch01_it03 --> ch03_it01
    ch01_it04 --> ch03_it01
    ch03_it02["ch03.it02: Reading a Gene: Promoter to Terminator"]
    ch00_it03 --> ch03_it02
    ch03_it01 --> ch03_it02
    ch03_it03["ch03.it03: Eukaryotic RNA Processing: Cap, Tail, and Splicing"]
    ch00_it04 --> ch03_it03
    ch03_it02 --> ch03_it03
    ch04_it01["ch04.it01: Codons and Reading Frames"]
    ch00_it03 --> ch04_it01
    ch03_it01 --> ch04_it01
    ch03_it03 --> ch04_it01
    ch04_it02["ch04.it02: tRNA Adapters and Charging"]
    ch00_it03 --> ch04_it02
    ch01_it03 --> ch04_it02
    ch04_it01 --> ch04_it02
    ch04_it03["ch04.it03: The Ribosome Cycle"]
    ch00_it04 --> ch04_it03
    ch04_it02 --> ch04_it03
    ch04_it04["ch04.it04: From Chain to Function: Folding, Conditions, and Destination"]
    ch00_it03 --> ch04_it04
    ch04_it03 --> ch04_it04
    ch05_it01["ch05.it01: Where Mutations Come From: Errors, Damage, and Repair"]
    ch00_it04 --> ch05_it01
    ch02_it05 --> ch05_it01
    ch05_it02["ch05.it02: Substitutions: Silent, Missense, Nonsense"]
    ch03_it01 --> ch05_it02
    ch04_it01 --> ch05_it02
    ch04_it04 --> ch05_it02
    ch05_it01 --> ch05_it02
    ch05_it03["ch05.it03: Insertions, Deletions, and Frameshifts"]
    ch04_it01 --> ch05_it03
    ch05_it02 --> ch05_it03
    ch05_it04["ch05.it04: Changes Outside the Code: Splice and Regulatory Sites"]
    ch03_it02 --> ch05_it04
    ch03_it03 --> ch05_it04
    ch05_it03 --> ch05_it04
    ch05_it05["ch05.it05: Loss or Gain of Function: The Sickle-Cell Chain"]
    ch04_it04 --> ch05_it05
    ch05_it02 --> ch05_it05
    ch06_it01["ch06.it01: Expression Is a Controllable Level"]
    ch00_it04 --> ch06_it01
    ch03_it02 --> ch06_it01
    ch04_it03 --> ch06_it01
    ch06_it02["ch06.it02: The lac Operon I: A Repressor and Its Inducer"]
    ch00_it01 --> ch06_it02
    ch00_it03 --> ch06_it02
    ch06_it01 --> ch06_it02
    ch06_it03["ch06.it03: The lac Operon II: Two Signals, One Output"]
    ch06_it02 --> ch06_it03
    ch06_it04["ch06.it04: Breaking the Switch: cis and trans Mutations"]
    ch00_it07 --> ch06_it04
    ch05_it04 --> ch06_it04
    ch06_it03 --> ch06_it04
    ch06_it05["ch06.it05: Eukaryotic Switchboards: Enhancers and Combinatorial Control"]
    ch00_it04 --> ch06_it05
    ch03_it02 --> ch06_it05
    ch06_it02 --> ch06_it05
    ch06_it06["ch06.it06: Chromatin, Epigenetic Marks, and Cell Identity"]
    ch00_it07 --> ch06_it06
    ch01_it04 --> ch06_it06
    ch06_it05 --> ch06_it06
    ch06_it07["ch06.it07: Signals, Stress, and Control After Transcription"]
    ch04_it04 --> ch06_it07
    ch06_it05 --> ch06_it07
    ch07_it01["ch07.it01: Meiosis: Halving and Reshuffling"]
    ch00_it04 --> ch07_it01
    ch00_it05 --> ch07_it01
    ch01_it04 --> ch07_it01
    ch02_it01 --> ch07_it01
    ch05_it01 --> ch07_it01
    ch07_it02["ch07.it02: Segregation, Crosses, and Dominance"]
    ch00_it05 --> ch07_it02
    ch05_it05 --> ch07_it02
    ch07_it01 --> ch07_it02
    ch07_it03["ch07.it03: Beyond One Gene, One Trait"]
    ch06_it07 --> ch07_it03
    ch07_it02 --> ch07_it03
    ch07_it04["ch07.it04: Counting Alleles in a Population"]
    ch07_it02 --> ch07_it04
    ch07_it05["ch07.it05: Hardy–Weinberg: The No-Change Baseline"]
    ch00_it05 --> ch07_it05
    ch00_it06 --> ch07_it05
    ch07_it04 --> ch07_it05
    ch08_it01["ch08.it01: Variation First, Selection Second"]
    ch00_it07 --> ch08_it01
    ch05_it01 --> ch08_it01
    ch06_it07 --> ch08_it01
    ch08_it02["ch08.it02: Natural Selection and Relative Fitness"]
    ch07_it05 --> ch08_it02
    ch08_it01 --> ch08_it02
    ch08_it03["ch08.it03: Shapes of Selection and Balancing Forces"]
    ch05_it05 --> ch08_it03
    ch08_it02 --> ch08_it03
    ch08_it04["ch08.it04: Genetic Drift: Luck in Finite Populations"]
    ch00_it06 --> ch08_it04
    ch07_it05 --> ch08_it04
    ch08_it05["ch08.it05: Gene Flow, Mating Patterns, and Mutation Pressure"]
    ch07_it05 --> ch08_it05
    ch08_it02 --> ch08_it05
    ch08_it04 --> ch08_it05
    ch08_it06["ch08.it06: Speciation: When Gene Pools Separate"]
    ch07_it01 --> ch08_it06
    ch08_it03 --> ch08_it06
    ch08_it05 --> ch08_it06
    ch08_it07["ch08.it07: Reading Common Descent from Sequences"]
    ch05_it02 --> ch08_it07
    ch08_it06 --> ch08_it07
    ch08_it08["ch08.it08: Capstone I: From One Mutation to Population Outcome"]
    ch05_it04 --> ch08_it08
    ch06_it05 --> ch08_it08
    ch07_it03 --> ch08_it08
    ch08_it03 --> ch08_it08
    ch08_it04 --> ch08_it08
    ch08_it09["ch08.it09: Capstone II: From Environmental Perturbation to Response"]
    ch06_it07 --> ch08_it09
    ch08_it01 --> ch08_it09
    ch08_it02 --> ch08_it09
    ch08_it04 --> ch08_it09
    ch08_it05 --> ch08_it09
    ch08_it08 --> ch08_it09
```

## Chapter 0: Pre-training: Molecules, Cells, Chance, and Evidence *(Pre-Training)*

Rebuild the Biology 01 essentials, plus the counting and experimental tools that every later molecular and population argument reuses.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch00.it01` | Strong Bonds Hold, Weak Bonds Recognize | `conceptual` | Covalent bonds, Weak interactions (hydrogen bonds, hydrophobic effect), Specific binding by complementary shape and charge | - | Hydrogen bonds are as strong as covalent bonds; Molecules seek out partners on purpose instead of colliding at random and sticking when they fit |
| `ch00.it02` | Chains from Parts: Monomers, Polymers, and Direction | `conceptual` | Monomer and polymer, Reactive groups (hydroxyl, phosphate, amino, carboxyl), Condensation and hydrolysis, Chain directionality | ch00.it01 | A chain is the same molecule whichever end you read from; Breaking a polymer releases water, just as building it does |
| `ch00.it03` | Proteins and Enzymes: Shape Does the Work | `conceptual` | Amino-acid side-chain classes, Folding and shape–function, Enzyme active site and catalysis | ch00.it01, ch00.it02 | Enzymes are used up by the reactions they speed up; Denaturation chops a protein into separate amino acids |
| `ch00.it04` | Cells and the Copy-then-Split Cycle | `mixed` | Prokaryotic versus eukaryotic organization, Nucleus, cytoplasm, and ribosomes, Cell cycle and mitosis | ch00.it03 | Bacteria have no DNA because they have no nucleus; Mitosis gives each daughter cell only half the genetic information |
| `ch00.it05` | Chance as Proportion | `procedural` | Probability as long-run proportion, AND rule for independent events, OR rule for mutually exclusive events | Basic arithmetic with fractions, decimals, and percentages | After several heads, tails is due; A 1-in-4 chance means exactly one success in every four trials |
| `ch00.it06` | Big Numbers, Rates, and Small-Sample Luck | `procedural` | Powers of ten, squares, and square roots, Expected count = opportunities × rate, Sampling variation | ch00.it05 | A tiny rate means the event essentially never happens, however many opportunities there are; Small samples mirror the source as faithfully as large ones |
| `ch00.it07` | Testing Models: Predictions and Controls | `conceptual` | Competing hypotheses make different predictions, Controls and manipulated variables | - | One result that fits a hypothesis proves it; A control is just a repeat of the experiment |

## Chapter 1: DNA: The Physical Carrier of Heredity

A paired, directional polymer stores information in its sequence, which is why it can be copied and read.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch01.it01` | How We Know DNA Carries Heredity | `conceptual` | Genotype versus phenotype, Bacterial transformation, Identifying genetic material by selective destruction or labeling | ch00.it02, ch00.it03, ch00.it04, ch00.it07 | Protein must carry genes because it is more chemically varied than DNA; In Griffith's experiment the heat-killed bacteria came back to life |
| `ch01.it02` | Nucleotides and the Directional Backbone | `mixed` | Nucleotide (phosphate, sugar, base), Sugar–phosphate backbone, 5' and 3' ends | ch00.it01, ch00.it02 | 5' and 3' are arbitrary labels like left and right; The bases form the backbone that holds a strand together |
| `ch01.it03` | The Double Helix: Pairing and Antiparallel Strands | `mixed` | Complementary base pairing, Antiparallel strands, Melting and re-annealing | ch00.it01, ch01.it02 | The base-by-base complement can be read 5'→3' in the same direction as the original; Hydrogen bonds alone hold the helix together, so base stacking does not matter |
| `ch01.it04` | Genes, Chromosomes, and the Information Map | `conceptual` | Gene as a DNA region yielding a functional RNA or protein, Genome, chromosomes, and homologous pairs, Information flow DNA → RNA → protein | ch00.it04, ch01.it01, ch01.it03 | Nearly all human DNA codes for protein; DNA is used up or converted into RNA when a gene is read |

## Chapter 2: DNA Replication: Copying by Complementarity

Each old strand templates a new one, and polymerase chemistry dictates the fork's choreography, the fate of chromosome ends, and the error rate.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch02.it01` | Semiconservative Replication: The Meselson–Stahl Test | `conceptual` | Template-directed copying, Conservative, semiconservative, and dispersive models, Density labeling to track strands | ch00.it07, ch01.it03, ch01.it04 | Each daughter cell receives either an entirely old or an entirely new double helix; After two rounds the original parental strands have disappeared |
| `ch02.it02` | The Polymerase Rulebook: Primers and 5'→3' Growth | `mixed` | Extension only from a free 3' hydroxyl, RNA primer made by primase, Triphosphate nucleotides supply monomer and energy | ch00.it03, ch01.it02, ch02.it01 | DNA polymerase can start a new strand from nothing; Polymerase can add nucleotides to either end of a strand |
| `ch02.it03` | The Replication Fork: Leading and Lagging Strands | `mixed` | Leading versus lagging strand, Okazaki fragments and ligation, Helicase and fork-support proteins | ch01.it03, ch02.it02 | The lagging strand is built 3'→5' to keep up with the fork; One parental strand templates leading-strand synthesis along the whole chromosome |
| `ch02.it04` | Origins, Chromosome Ends, and Telomeres | `conceptual` | Replication origins and bidirectional forks, End-replication problem, Telomeres and telomerase | ch00.it04, ch02.it03 | Telomerase is equally active in every body cell; Telomeres are ordinary genes whose shortening immediately removes a protein |
| `ch02.it05` | Fidelity: Proofreading, Repair, and Error Arithmetic | `mixed` | Proofreading, Mismatch repair, Per-base error rate at genome scale | ch00.it06, ch02.it02, ch02.it03 | Replication is error-free, so mutation requires outside damage; Proofreading happens only after the whole chromosome has been copied |

## Chapter 3: Transcription and RNA Processing

Selected genes are copied from one DNA strand into RNA working copies, which eukaryotes often edit before use.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch03.it01` | RNA and the Template Strand | `procedural` | RNA versus DNA, Template versus coding strand, Antiparallel 5'→3' transcript | ch01.it03, ch01.it04 | One strand of a chromosome is the template for every gene; The mRNA is complementary to the coding strand |
| `ch03.it02` | Reading a Gene: Promoter to Terminator | `mixed` | Promoter sets start site and direction, Primer-free RNA polymerase initiation and elongation, Terminator | ch00.it03, ch03.it01 | Transcription begins at the AUG start codon; The promoter is part of the protein-coding message |
| `ch03.it03` | Eukaryotic RNA Processing: Cap, Tail, and Splicing | `mixed` | 5' cap and poly-A tail, Exons, introns, and splice sites, Alternative splicing | ch00.it04, ch03.it02 | Every base of every exon is translated into protein; Introns are cut out of the DNA itself |

## Chapter 4: Translation and the Genetic Code

Adapter molecules and ribosomes convert an mRNA reading frame into a chain whose fold determines what it can do.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch04.it01` | Codons and Reading Frames | `procedural` | Triplet codons and redundancy, Start codon sets the reading frame, Stop codons | ch00.it03, ch03.it01, ch03.it03, Treating text as an ordered sequence of symbols and looking up an entry in a table | Codons overlap, or the ribosome advances one base at a time; Translation starts at the first base of the mRNA |
| `ch04.it02` | tRNA Adapters and Charging | `conceptual` | tRNA anticodon pairing, Aminoacyl-tRNA synthetase charging, Wobble pairing | ch00.it03, ch01.it03, ch04.it01 | The ribosome checks that each amino acid matches its codon; There is exactly one tRNA for each of the 64 codons |
| `ch04.it03` | The Ribosome Cycle | `procedural` | Initiation, Elongation through A, P, and E sites, Termination by release factors | ch00.it04, ch04.it02 | A tRNA carries a special amino acid to the stop codon; Only one ribosome can translate an mRNA at a time |
| `ch04.it04` | From Chain to Function: Folding, Conditions, and Destination | `conceptual` | Folding with chaperone help, Condition-dependent stability, Protein modification and targeting | ch00.it03, ch04.it03 | A given sequence works identically under all conditions; Any single amino-acid change destroys function |

## Chapter 5: Mutation: From Sequence Change to Phenotype

Trace any edit through the expression pipeline to decide whether protein sequence, amount, behavior, or nothing changes.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch05.it01` | Where Mutations Come From: Errors, Damage, and Repair | `conceptual` | Spontaneous damage and mutagens, Repair versus fixation as a mutation, Allele as a variant version of a gene, Germline versus somatic mutation | ch00.it04, ch02.it05 | Mutations arise because an organism needs a particular trait; A new mutation in a human skin cell can be passed to children |
| `ch05.it02` | Substitutions: Silent, Missense, Nonsense | `procedural` | Synonymous (silent) substitution, Missense substitution, Nonsense substitution | ch03.it01, ch04.it01, ch04.it04, ch05.it01 | Every mutation is harmful; A synonymous change can never affect phenotype |
| `ch05.it03` | Insertions, Deletions, and Frameshifts | `procedural` | Frameshift, In-frame insertion or deletion, Downstream premature stop | ch04.it01, ch05.it02 | Every insertion or deletion causes a frameshift; A frameshift changes only the amino acid at the edited site |
| `ch05.it04` | Changes Outside the Code: Splice and Regulatory Sites | `mixed` | Splice-site mutation, Regulatory mutation alters amount rather than amino-acid sequence, Gene-map consequence checklist | ch03.it02, ch03.it03, ch05.it03 | Only changes inside protein-coding sequence can affect phenotype; A promoter mutation changes the protein's amino-acid sequence |
| `ch05.it05` | Loss or Gain of Function: The Sickle-Cell Chain | `mixed` | Loss versus gain of function, Molecule → cell → organism causal chain, Environment-dependent phenotype | ch04.it04, ch05.it02 | A mutant protein is always simply non-functional; A mutation has the same effect in every environment |

## Chapter 6: Gene Regulation: One Genome, Many Behaviors

Signals act through molecules that bind DNA and RNA to set which genes are expressed, where, when, and how much.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch06.it01` | Expression Is a Controllable Level | `conceptual` | Expression level as a production–removal balance, Control points from gene to protein, Signal-responsive expression | ch00.it04, ch03.it02, ch04.it03 | All of a cell's genes are expressed all the time; A gene is only ever fully on or fully off |
| `ch06.it02` | The lac Operon I: A Repressor and Its Inducer | `mixed` | Operon, Repressor–operator binding, Inducer changes repressor shape (allostery) | ch00.it01, ch00.it03, ch06.it01 | Lactose binds the operator to switch the genes on; The repressor is made only when lactose is absent |
| `ch06.it03` | The lac Operon II: Two Signals, One Output | `mixed` | Activator (CAP–cAMP), Glucose status read through cAMP, Two-signal combinatorial logic | ch06.it02 | Glucose represses the operon by binding the lac repressor; Without lactose there is exactly zero expression |
| `ch06.it04` | Breaking the Switch: cis and trans Mutations | `mixed` | cis-acting DNA site, trans-acting diffusible product, Partial-diploid test | ch00.it07, ch05.it04, ch06.it03 | A working operator on one DNA molecule can rescue a broken operator on another; Every regulatory mutation turns genes off |
| `ch06.it05` | Eukaryotic Switchboards: Enhancers and Combinatorial Control | `conceptual` | Eukaryotic transcription factors, Enhancers acting at a distance, Combinatorial cell-type control | ch00.it04, ch03.it02, ch06.it02 | A regulatory sequence must sit immediately beside its gene; Each gene has one dedicated switch used identically by all cells |
| `ch06.it06` | Chromatin, Epigenetic Marks, and Cell Identity | `conceptual` | Chromatin accessibility, DNA methylation and histone marks, Expression states remembered through cell division | ch00.it07, ch01.it04, ch06.it05 | Different cell types in one body carry different sets of genes; Epigenetic marks change the DNA base sequence |
| `ch06.it07` | Signals, Stress, and Control After Transcription | `mixed` | Signal relay to transcription factors, microRNA silencing, Regulated mRNA and protein turnover | ch04.it04, ch06.it05 | The environment rewrites genes so that an organism can adapt; If an mRNA is present, its protein must be abundant and active |

## Chapter 7: Heredity: From Gametes to Gene Pools

Meiosis deals alleles by chance, genotype maps to phenotype conditionally, and counting alleles gives a baseline for detecting change.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch07.it01` | Meiosis: Halving and Reshuffling | `procedural` | Meiosis yields haploid gametes, Independent assortment, Crossing over | ch00.it04, ch00.it05, ch01.it04, ch02.it01, ch05.it01 | A gamete carries both alleles of every gene; Meiotic reshuffling is the same thing as mutation |
| `ch07.it02` | Segregation, Crosses, and Dominance | `procedural` | Homozygous versus heterozygous, Segregation in a Punnett square, Dominance as a gene-dose effect | ch00.it05, ch05.it05, ch07.it01 | Dominant alleles are stronger, better, or more common; A 3:1 ratio guarantees that three of every four children show the trait |
| `ch07.it03` | Beyond One Gene, One Trait | `conceptual` | Polygenic traits and pleiotropy, Penetrance and expressivity, Norm of reaction (gene × environment) | ch06.it07, ch07.it02 | Genes fix traits deterministically; If a trait is genetic, changing the environment cannot change it |
| `ch07.it04` | Counting Alleles in a Population | `procedural` | Population gene pool, Allele frequency, Genotype frequency | ch07.it02, Basic arithmetic with fractions, decimals, and percentages | The frequency of the dominant phenotype equals the frequency of the dominant allele; Evolution is change within one individual's lifetime |
| `ch07.it05` | Hardy–Weinberg: The No-Change Baseline | `mixed` | Random gamete union gives p², 2pq, q², Equilibrium assumptions, Observed-versus-expected comparison | ch00.it05, ch00.it06, ch07.it04, Rearranging a single equation to solve for one unknown | Dominant alleles automatically increase in frequency over generations; Matching Hardy–Weinberg proportions proves that no evolutionary force is acting |

## Chapter 8: Evolution and Integrated Prediction

Variation, selection, drift, and gene flow reshape gene pools, and one causal-tracing method predicts outcomes from a nucleotide or an environment.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch08.it01` | Variation First, Selection Second | `conceptual` | Mutation is not directed by need, Lamarckian versus Darwinian predictions, Replica-plating evidence | ch00.it07, ch05.it01, ch06.it07 | Bacteria mutate in response to an antibiotic in order to resist it; Traits acquired by use during life, such as built muscle, are inherited |
| `ch08.it02` | Natural Selection and Relative Fitness | `mixed` | Heritable variation, Relative fitness as reproductive success, One-generation frequency update | ch07.it05, ch08.it01 | Individuals evolve during their lifetimes; Fittest means strongest or longest-lived |
| `ch08.it03` | Shapes of Selection and Balancing Forces | `conceptual` | Directional, stabilizing, and disruptive selection, Heterozygote advantage, Recessive alleles hidden in carriers | ch05.it05, ch08.it02 | Selection quickly removes every harmful allele; Natural selection produces perfectly designed organisms |
| `ch08.it04` | Genetic Drift: Luck in Finite Populations | `mixed` | Random sampling of gametes, Fixation and loss, Bottleneck and founder effects | ch00.it06, ch07.it05 | Drift pushes populations toward better-adapted traits; Drift happens only in small populations or after disasters |
| `ch08.it05` | Gene Flow, Mating Patterns, and Mutation Pressure | `conceptual` | Gene flow, Non-random mating, Mutation pressure | ch07.it05, ch08.it02, ch08.it04 | Inbreeding creates harmful alleles; Any departure from Hardy–Weinberg proportions proves natural selection |
| `ch08.it06` | Speciation: When Gene Pools Separate | `conceptual` | Reproductive isolation, Divergence after gene flow stops, Biological species concept | ch07.it01, ch08.it03, ch08.it05 | An individual organism transforms into a new species; Geographic separation instantly produces two species |
| `ch08.it07` | Reading Common Descent from Sequences | `mixed` | Sequence homology and shared derived changes, Evolutionary tree as branching ancestry, Selective constraint from synonymous versus nonsynonymous differences | ch05.it02, ch08.it06 | Humans evolved from chimpanzees; Some living species are more evolved than others |
| `ch08.it08` | Capstone I: From One Mutation to Population Outcome | `mixed` | Nucleotide-to-population causal chain, Conditional prediction with falsifying evidence | ch05.it04, ch06.it05, ch07.it03, ch08.it03, ch08.it04 | The DNA change alone is enough to predict the evolutionary outcome; A beneficial new allele is guaranteed to spread |
| `ch08.it09` | Capstone II: From Environmental Perturbation to Response | `mixed` | Physiological response versus evolutionary change, Perturbation-to-prediction protocol | ch06.it07, ch08.it01, ch08.it02, ch08.it04, ch08.it05, ch08.it08 | Acclimation within a lifetime is the same as adaptation; Removing a selective pressure automatically restores the original population |
