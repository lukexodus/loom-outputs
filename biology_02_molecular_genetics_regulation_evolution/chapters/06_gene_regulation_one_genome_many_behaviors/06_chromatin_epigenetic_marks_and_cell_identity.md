## Chromatin, Epigenetic Marks, and Cell Identity

### Advance Organizer

**Where this fits.** So far in Chapter 6 you have seen how a cell decides *which genes to use*. In bacteria, repressors and activators act at an operon. In eukaryotes, transcription factors (proteins that bind specific DNA sites) work in combinations through enhancers. Those tools explain a decision at one moment, but they leave two puzzles.

1. **Reach.** A human cell holds about 2 metres of DNA inside a nucleus roughly $10^{-5}$ m across, so the DNA is packed to be several hundred thousand times shorter than its stretched-out length. If a binding site is buried in that packing, can a transcription factor still reach it?
2. **Memory.** A liver cell divides into two liver cells. The copy-then-split cycle copies DNA letters faithfully, but nothing in the letters says "I am liver." How does the *pattern of gene use* get passed on?

**What this unit solves:** how one genome produces many stable cell types.

**Quick refreshers (one sentence each):**

- *Testing models (ch00.it07):* a model earns trust by making a prediction that could fail, checked against a control.
- *Gene map (ch01.it04):* each chromosome carries genes in a fixed order, and every body cell carries the same map.
- *Enhancers and combinations (ch06.it05):* transcription factors bind DNA sites, sometimes far from the gene, and the *combination* bound decides whether a gene is on.

**Three new ideas** (each defined where it first appears): *chromatin accessibility*, *DNA methylation and histone marks*, and *expression states remembered through cell division*.

> [!question] Entry Prediction  
> In 1996 a team removed the nucleus from a sheep egg cell, then inserted the nucleus of an **adult mammary-gland cell** (a specialized milk-gland cell) into that emptied egg. They gave the egg a small electric pulse and implanted the resulting embryo in a ewe.
>
> Commit to one prediction before reading on:  
> (a) Nothing develops, because a mammary nucleus has thrown away every gene not needed for milk glands.  
> (b) A whole lamb can develop, though only rarely, because the nucleus still holds the full gene map.  
> (c) A whole lamb develops easily, because specialized cells are no different from embryo cells.
>
> Write one sentence on why.

> [!check]- Answer & Why  
> **(b).** A lamb (Dolly) was born, but only after hundreds of attempts. That outcome rules out (a), because the nucleus must have held the complete gene map. It also rules out (c), because the low success rate says something about the mammary nucleus was hard to turn back into an embryo nucleus. This unit explains that "something."

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete

The experiment is called **nuclear transfer**. It was first shown in frogs, where nuclei from tadpole gut cells were put into egg cells and produced tadpoles, and later in sheep. Two facts follow from it:

- **Fact 1:** the adult body-cell nucleus contained *every* gene needed to build a whole animal. Specialization did not remove genes.
- **Fact 2:** the nucleus had to be put in an egg's cytoplasm to restart the embryo program, and it usually failed. Something in the specialized nucleus was "set," and the egg's cytoplasm had to reset it.

That "something" cannot be the letter sequence, because Fact 1 says the letters are all there. It must be a second layer of information sitting *on top of* the sequence. The Greek prefix *epi-* means "on top of," which is where the word **epigenetic** comes from.

#### Step 2: Representational

Here is a simplified picture of three genes in two cell types. The DNA letters are identical in both columns, and only the state differs.

| Gene | Liver cell | Neuron |
| --- | --- | --- |
| Albumin (a blood protein the liver makes) | **open**, active marks, expressed | **closed**, repressive marks, silent |
| A neuron-specific gene (for example, one for a nerve-ending protein) | **closed**, silent | **open**, expressed |
| A ribosomal-protein gene (every cell needs ribosomes) | open, expressed | open, expressed |
| DNA sequence of all three genes | same | same |

The diagram below shows what "open" and "closed" mean physically.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 230" role="img" aria-label="Closed chromatin hides a binding site; open chromatin exposes it">  
<title>(svg_diagram) Closed versus open chromatin at one transcription-factor site</title>  
<text x="10" y="20" font-size="13" font-family="sans-serif" font-weight="bold">CLOSED: site hidden, factor blocked</text>  
<text x="330" y="20" font-size="13" font-family="sans-serif" font-weight="bold">OPEN: site exposed, factor binds</text>  
<g stroke-width="4" fill="none" stroke="`#d97706`">  
<circle cx="50" cy="130" r="33" /><circle cx="110" cy="130" r="33" /><circle cx="170" cy="130" r="33" /><circle cx="230" cy="130" r="33" />  
<circle cx="360" cy="130" r="33" /><circle cx="560" cy="130" r="33" />  
<line x1="393" y1="130" x2="527" y2="130" />  
</g>  
<g fill="`#e5e7eb`" stroke="`#374151`" stroke-width="1.5">  
<circle cx="50" cy="130" r="26" /><circle cx="110" cy="130" r="26" /><circle cx="170" cy="130" r="26" /><circle cx="230" cy="130" r="26" />  
<circle cx="360" cy="130" r="26" /><circle cx="560" cy="130" r="26" />  
</g>  
<rect x="162" y="92" width="16" height="8" fill="`#16a34a`" />  
<rect x="452" y="123" width="16" height="14" fill="`#16a34a`" />  
<rect x="150" y="40" width="40" height="26" rx="6" fill="`#3b82f6`" />  
<text x="170" y="58" font-size="13" font-family="sans-serif" fill="`#ffffff`" text-anchor="middle">TF</text>  
<line x1="170" y1="66" x2="170" y2="86" stroke="`#dc2626`" stroke-width="2" />  
<text x="184" y="82" font-size="16" font-family="sans-serif" fill="`#dc2626`">X</text>  
<rect x="440" y="60" width="40" height="26" rx="6" fill="`#3b82f6`" />  
<text x="460" y="78" font-size="13" font-family="sans-serif" fill="`#ffffff`" text-anchor="middle">TF</text>  
<line x1="460" y1="86" x2="460" y2="118" stroke="`#16a34a`" stroke-width="2" />  
<text x="140" y="195" font-size="11" font-family="sans-serif" text-anchor="middle">histone cores (gray) packed with DNA (orange) wrapped tight</text>  
<text x="460" y="195" font-size="11" font-family="sans-serif" text-anchor="middle">bare DNA between spaced cores; green = binding site</text>  
</svg>

#### Step 3: Abstract invariant

> **Cell identity = same DNA sequence + a cell-type-specific pattern of accessibility, held in place by chemical marks that are copied when the cell divides.**
>
> Marks change **how the sequence is used**, not **what the sequence is**.

### First-Principles Mechanism & Misconceptions

#### 1. Chromatin accessibility (new idea 1)

DNA in a eukaryotic nucleus is not bare. It is wrapped around protein spools called **histones**, a **histone** being a small protein with many positively charged side chains. About 147 base pairs wrap around a core of eight histones, and one wrapped unit is a **nucleosome**. The whole DNA-plus-protein material is **chromatin**.

Why does packaging matter? Recall that transcription factors work by *specific binding*: complementary shape and charge at a particular DNA site. If the site is wound onto a histone spool, the factor cannot get its surface against the bases.

- **Accessibility** is how physically reachable a DNA stretch is.
- **Closed** chromatin is tightly packed, so factors cannot bind and the gene stays off.
- **Open** chromatin leaves sites exposed, so factors *can* bind.

Accessibility is **permissive, not sufficient**. An open enhancer still needs the right factor combination (ch06.it05) to turn the gene on. A closed one prevents that combination from even trying.

#### 2. DNA methylation (new idea 2, part A)

A **methyl group** is a small carbon-and-three-hydrogens unit ($-\text{CH}_3$). **DNA methylation** is the attachment of one to a cytosine base, written **mC**. In mammals this happens almost entirely at **C followed by G** on the same strand (a "CG" site, read 5'→3').

Two causal consequences follow:

- The methyl sits on the outer face of C, *not* on the edge that hydrogen-bonds to G. So **mC still pairs with G**, and the DNA letters, codons, and transcript are unchanged.
- At a gene's promoter, dense methylation is generally associated with silencing. Some factors cannot bind a methylated site, and "reader" proteins that bind methylated DNA recruit enzymes that pack chromatin more tightly. (Boundary: methylation inside gene bodies behaves differently, so this "methyl = off" rule is for promoters.)

#### 3. Histone marks (new idea 2, part B)

Histones have flexible "tails" that stick out of the spool. Enzymes attach small chemical groups to **lysine** side chains on those tails. Lysine is a positively charged amino-acid side chain, and DNA's phosphate backbone is negatively charged.

- **Acetylation** (adding an acetyl group) *neutralizes* lysine's positive charge, so the tail grips DNA less tightly and chromatin loosens.
- **Methylation of lysine** does not change the charge. It acts as a *landing tag* that reader proteins recognize by shape. Which lysine is tagged, and with how many methyl groups, decides the meaning.

Names encode the position. For example, **H3K27me3** means histone H3, lysine number 27, with three methyl groups, and it typically marks silenced regions. **H3K9ac** means an acetyl group on lysine 9 of H3, typically found at active regions.

```mermaid
flowchart TD
    A["Marks on DNA and histones"] --> B["Chromatin open or closed"]
    B --> C["Transcription factors can or cannot bind"]
    C --> D["Gene expressed or silent"]
    D --> E["Cell behavior: liver, neuron, skin..."]
    F["DNA letter sequence"] -.unchanged.-> A
```

#### 4. Memory through cell division (new idea 3)

A cell cannot keep its state if the marks vanish at each copy-then-split cycle. Think through what replication does to a methylated site.

**Worked Example A: tracing methylation through replication.**

*Step 1: Set up the starting site.* Both strands are methylated at the CG sites. Top strand 5'→3' is `A mC G T T mC G A`. The bottom strand is its complement, antiparallel:

```
5'- A mC G T T mC G A -3'   (top)
3'- T  G mC A A  G mC T -5'  (bottom)
```

*Why the bottom has marks too:* read the bottom 5'→3': `T C G A A C G T`. It also contains CG at the same two places. CG reads the same on both strands, so each site carries *two* Cs, one per strand, both marked.

*Step 2: Replicate (semiconservative).* Each daughter duplex keeps one old strand and builds one new strand by complementary pairing. New DNA is made from ordinary C, with no methyl.

```
Daughter 1: old top (marked)     5'- A mC G T T mC G A -3'
            new bottom (unmarked) 3'- T  G  C A A  G  C T -5'

Daughter 2: new top (unmarked)    5'- A  C G T T  C G A -3'
            old bottom (marked)   3'- T  G mC A A  G mC T -5'
```

Each daughter is **hemi-methylated** (one strand marked, the other not).

*Step 3: Restore.* A **maintenance methyltransferase** (an enzyme that adds the methyl group) recognizes a CG site with a mark on only one strand and methylates the unmarked partner C. This works *because* CG is the same on both strands: the old mark tells the enzyme exactly where the new mark belongs. Both daughters are now fully methylated, so the state is copied along with the sequence.

*Step 4: Without maintenance.* Tracking one site across all descendants, the two old marked strands are diluted by newly made unmarked ones. The fraction of strands carrying the mark is $1/2^n$ after $n$ divisions: 100%, 50%, 25%, 12.5%, and so on.

**Maintenance is not perfect.** Suppose (illustrative number) the enzyme restores a site correctly 99% of the time per division. By the AND rule for independent events, the chance the site is still marked after 10 divisions is $0.99^{10} \approx 0.90$. Marks are stable but not eternal, and errors slowly accumulate.

**Histone marks** are copied less cleanly. Old histones, carrying their marks, split between the two new DNA copies. Reader enzymes can then add the same mark to nearby new histones. The evidence for faithful passing is strongest for DNA methylation. For histone marks, how accurately they are inherited is still actively studied.

**Faded Example B: your turn.** Right after a replication, one daughter has this hemi-methylated site (the top strand is old and marked):

```
5'- T mC G mC G A -3'   (top, old)
3'- A  G C  G C T -5'   (bottom, new)
```

> [!question] Faded Example B, Step 1 (given as a model)  
> Which Cs on the top strand are in CG sites?

> [!check]- Answer & Why  
> Reading 5'→3' the top is T-C-G-C-G-A, so the Cs at positions 2 and 4 are each followed by G. Both are in CG sites and both carry a mark, which is why this strand is "old and marked."

> [!question] Faded Example B, Step 2  
> Which bottom-strand letters pair with the top G's at positions 3 and 5? Write the full bottom strand 5'→3' and find its CG sites.

> [!check]- Answer & Why  
> Each top G pairs with C. The bottom (3'→5') is A-G-C-G-C-T, and reversed it reads 5'→3' as T-C-G-C-G-A. It has CG at positions 2-3 and 4-5, mirroring the top. The bottom Cs that sit across from the top Gs (positions 3 and 5 on the 3'→5' reading) are the ones that must be marked.

> [!question] Faded Example B, Step 3  
> What does the maintenance enzyme do here, and what would the cell lose if it were absent?

> [!check]- Answer & Why  
> It methylates the two unmarked Cs on the new bottom strand, so the daughter matches the parent. If it were absent, this daughter would stay half-marked and the next division would produce a daughter with no mark at this site, which loses the memory.

**Worked Example C: marks versus mutations at the codon level.** A coding strand reads 5'-ATG GCG CGA AAA TAA-3'. The mRNA codons are AUG GCG CGA AAA UAA.

| Scenario | Codons | Protein |
| --- | --- | --- |
| Baseline | AUG GCG CGA AAA UAA | Met-Ala-Arg-Lys-stop |
| Both CG-site Cs methylated | same codons (mC still pairs as C) | Met-Ala-Arg-Lys-stop |
| **Mutation** C→T in GCG | AUG GUG CGA AAA UAA | Met-**Val**-Arg-Lys-stop (missense) |
| **Mutation** C→T in CGA | AUG GCG **UGA** ... | Met-Ala-**stop** (nonsense) |

Marks leave the amino-acid sequence unchanged. If a mark sits in a *regulatory* region, it changes **how much** product is made, like a regulatory mutation, but without touching the letters.

#### Misconception refutation: Predict → Refute → Repair

**Misconception 1: "Different cell types carry different sets of genes."**

> [!question] Predict  
> If a neuron had permanently lost the albumin gene, what would nuclear transfer from a neuron nucleus into an emptied egg be able to build?

> [!check]- Answer & Why  
> It could never build a whole animal, because it would lack the liver gene and many others. But the sheep experiment, and its frog predecessors, *did* build whole animals from specialized nuclei. That prediction failed, so the model "cells lose genes" fails.

**Refute:** Dolly's nucleus came from a differentiated mammary cell and still directed a whole body. **Repair:** every body cell holds the same gene map (ch01.it04). Different cell types use different parts of it.

**Misconception 2: "Epigenetic marks change the DNA base sequence."**

> [!question] Predict  
> You sequence the same promoter from a liver cell where it is methylated and a neuron where it is not. Do the letters differ?

> [!check]- Answer & Why  
> No. Ordinary sequencing reads a methylated C as a C, so the two cells give identical letters. Seeing the mark requires special chemistry, such as chemically converting only *unmarked* C so the difference shows up. The mark is an *attachment on* the base, not a different base.

**Refute:** mC pairs with G exactly like C (Worked Example C). **Repair:** marks are chemical decorations on DNA and histones that change *use* and not *content*. A real sequence change is a mutation.

#### Boundary conditions (when this model stops applying)

- **Some cells do change their DNA.** Immune B and T cells cut and rejoin gene segments to build their receptor and antibody genes, so their DNA sequence really is different from other cells. "Every cell has the same DNA" is the rule for most body cells, not an absolute law.
- **Some cells discard DNA.** Mature mammalian red blood cells lose their nucleus.
- **Most marks are reset between generations.** In the cells that give rise to eggs and sperm, and in the early embryo, most mammalian marks are erased and re-set. A few regions escape, and how much that matters for traits is debated. This is also why the egg's cytoplasm can reset a transferred nucleus.
- **Methylation is not a universal "off" switch.** The "dense promoter methylation silences" rule is typical but not absolute.

### Contrasting Cases

| Case | DNA letters differ? | What differs | Copied at division? | Resettable? |
| --- | --- | --- | --- | --- |
| **A.** Liver vs neuron (albumin open vs closed) | No | marks and accessibility | Yes (maintenance) | Yes, by egg cytoplasm or erasing marks |
| **B.** Nuclear transfer (mammary nucleus into egg) | No | marks reset by egg cytoplasm | n/a (restart embryo) | Mostly; incompletely, so success is rare |
| **Non-example C.** B-cell antibody gene | **Yes** (segments rejoined) | the sequence itself | Yes, as sequence | No (irreversible) |
| **Non-example D.** C→T point mutation | **Yes** | one base | Yes, as sequence | No, unless repaired |

Cases A and B share one cause (marks) and one rule: the DNA letters stay put. Cases C and D change the letters. Telling them apart is the skill this unit builds.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> After DNA replication, why is the new strand unmarked at a CG site, and how does the cell restore the mark? Name the property of CG that makes the restoration possible.

> [!check]- Answer & Why  
> New strands are built from ordinary nucleotides (unmethylated C), and the methyl group is added later. A maintenance enzyme recognizes hemi-methylated CG and methylates the unmarked C. This works because CG reads the same 5'→3' on both strands: the old strand's mark shows exactly where the new strand's mark goes.

> [!question] 2. Discrimination  
> Label each change as a **mark change** (M) or a **sequence change** (S): (a) a methyl group on a C in a CG; (b) CG→TG in a promoter; (c) acetylation of H3 lysine 9; (d) joining of antibody gene segments in a B cell.

> [!check]- Answer & Why  
> (a) M, (b) S, (c) M, (d) S. A mark is an attachment on DNA or histones with the letters unchanged. A sequence change alters the letters (point mutation, or rearrangement as in B cells).

> [!question] 3. Novel transfer: erasing marks  
> A drug blocks the maintenance methyltransferase in cultured liver-derived cells for 3 divisions. (a) What fraction of strands still carry the mark at one site? (b) Predict what could happen to a neuron-specific gene that was silenced by promoter methylation. (c) You re-sequence the genome afterward. What do you expect?

> [!check]- Answer & Why  
> (a) $1/2^3 = 1/8 = 12.5\%$, since old marked strands are diluted by new unmarked ones. (b) With the mark gone, the promoter can become accessible and the gene may start to be expressed, so cell identity can drift. Whether it does depends on the right transcription factors being present, because open chromatin is permissive, not sufficient. (c) The DNA letters are unchanged, because the drug changed the marks and not the sequence. This is also the logic of why resetting marks in a nuclear-transfer egg can restart an embryo program from an unchanged genome.

> [!question] 4. Quantitative transfer  
> Suppose maintenance restores a given CG mark correctly 98% of the time per division, independently each time. What is the chance the site is still marked after 5 divisions? What does this suggest about long-term memory?

> [!check]- Answer & Why  
> By the AND rule, $0.98^5 \approx 0.90$, about 90%. Marks are stable enough to keep an identity across many divisions, but not perfect. Small error rates accumulate, so cells may need additional reinforcement.

> [!question] 5. Spiral link (ch00.it04 and ch01.it04)  
> (a) Why must marks be copied *during* the copy phase and not after the split? (b) Comparing the gene map of a liver and a neuron chromosome, what would you find the same, and what different?

> [!check]- Answer & Why  
> (a) After the split, each daughter holds one half of the old information (an old marked strand) and nothing remains to say which half of the genome is "liver." Copying the marks alongside the DNA, while old and new strands are still paired, lets the old strand serve as the template for the new mark. (b) The map (gene order and sequence) is the same in both. What differs is the state of each gene (open or closed, marked or unmarked), like a road map with different routes highlighted.

### Retention Anchors

**Primitives**

- *Chromatin* = DNA wrapped on histones. *Accessibility* = how reachable a DNA site is.
- *Methylation* adds $-\text{CH}_3$ to C at CG sites. *Histone marks* are chemical groups on lysine tails (acetyl loosens by neutralizing charge; methyl acts as a landing tag).
- *Epigenetic memory* = marks copied during replication (best established for DNA methylation).

**Causal edges**

- Marks → open or closed chromatin → factors can or cannot bind → gene on or off → cell type.
- Hemi-methylated CG after replication → maintenance enzyme → full methylation restored, because CG is the same on both strands.
- Without maintenance, the marked fraction is $1/2^n$.
- Egg cytoplasm can reset a transferred nucleus's marks, so one genome can restart a whole animal.

**Refuted misconceptions**

- Cells do **not** lose genes to specialize. Dolly's nucleus came from a mammary cell.
- Marks do **not** change DNA letters. mC pairs with G, and ordinary sequencing reads it as C.

**Boundaries:** B and T cells rearrange their DNA. Most mammalian marks are reset between generations. Methylation is not always "off."
