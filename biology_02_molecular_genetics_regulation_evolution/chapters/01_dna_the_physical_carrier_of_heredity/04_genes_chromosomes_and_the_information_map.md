## Genes, Chromosomes, and the Information Map

### Advance Organizer

**Where this fits.** Biology 01 showed that DNA carries heredity. This unit zooms out from that fact. It asks where DNA sits inside a cell, how it is divided up, and what it means for a cell to "read" it. The rest of the course (replication, transcription, translation, regulation, evolution) is built from arrows on one map. This unit draws that map, so each later unit adds detail to an arrow you already know.

**Quick refreshers (one line each):**

- **ch00.it04:** Before a cell divides, it copies all its DNA. Mitosis then splits the copies so each daughter cell gets a full set.
- **ch01.it01:** Transformation and selective-destruction/labeling experiments showed that DNA, not protein, carries heredity.
- **ch01.it03:** DNA is two antiparallel strands held together by complementary base pairing (A with T, G with C). One strand's letter order therefore fixes the other's.

**What is new.** There are three ideas: *gene*, *genome/chromosome/homologous pair*, and *information flow*. We also need one helper word, *codon*, to do sequence tracing.

> [!question] Entry Prediction  
> Commit to answers before reading on.
>
> 1. A human genome is about 3.1 billion DNA letters. If you highlighted every letter that specifies a *protein*, roughly what fraction would be highlighted: nearly all, about half, or a small sliver?
> 2. A cell reads one of its genes to make a protein. Afterward, is that stretch of DNA (a) used up, (b) still intact, or (c) changed into the protein?

> [!check]- Answer & Why
>
> 1. A small sliver, about 1–2%. Most human DNA is not a protein recipe. Section 4 gives the numbers.
> 2. (b) Still intact. Reading makes a separate working copy and leaves the original unchanged. A cell that could read each gene only once would be out of instructions almost immediately.
>
> If you guessed otherwise, that is normal. These are the two most common wrong intuitions, and the unit addresses both directly.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1 — Concrete: zoom into one skin cell

Imagine one human skin cell under a very strong microscope.

1. **The cell** contains a **nucleus**, a membrane-bound compartment (you met it in Biology 01) that holds the DNA.
2. **Inside the nucleus**, the DNA is not one long thread. It is divided into **46 pieces**, each a single long DNA double helix wrapped with proteins. Each piece is a **chromosome**. Cells that are not dividing keep chromosomes loosened and tangled, so you cannot see them as separate objects. At mitosis they coil tight enough to see as the familiar rods and X-shapes.
3. **Along one chromosome**, the letter sequence contains **genes** at particular locations. Each gene is a stretch of letters, with long gaps between genes.

#### Step 2 — Representational: the zoom, drawn and tabulated

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 760 190" role="img" aria-labelledby="zt">  
<title id="zt">(svg_diagram) Zoom from a human cell to the nucleus, a chromosome, and one gene</title>  
<rect x="8" y="30" width="150" height="120" rx="14" fill="`#eef3fb`" stroke="`#4a6fa5`" />  
<circle cx="83" cy="90" r="34" fill="`#cfdcf2`" stroke="`#4a6fa5`" />  
<text x="83" y="20" text-anchor="middle" font-size="13" fill="#222">Cell</text>  
<text x="83" y="94" text-anchor="middle" font-size="12" fill="#222">nucleus</text>  
<line x1="160" y1="90" x2="198" y2="90" stroke="#444" stroke-width="1.5" marker-end="url(#ar)" />  
<rect x="200" y="30" width="150" height="120" rx="14" fill="`#f3f7ea`" stroke="`#6b8e23`" />  
<text x="275" y="20" text-anchor="middle" font-size="13" fill="#222">Nucleus</text>  
<text x="275" y="82" text-anchor="middle" font-size="12" fill="#222">46 chromosomes</text>  
<text x="275" y="100" text-anchor="middle" font-size="12" fill="#222">= 23 homologous pairs</text>  
<line x1="352" y1="90" x2="390" y2="90" stroke="#444" stroke-width="1.5" marker-end="url(#ar)" />  
<rect x="392" y="30" width="170" height="120" rx="14" fill="`#fdf3e4`" stroke="`#c97b1a`" />  
<text x="477" y="20" text-anchor="middle" font-size="13" fill="#222">One chromosome</text>  
<rect x="412" y="85" width="130" height="10" fill="`#e6c48f`" stroke="`#c97b1a`" />  
<rect x="436" y="82" width="22" height="16" fill="`#c97b1a`" />  
<rect x="490" y="82" width="16" height="16" fill="`#c97b1a`" />  
<text x="477" y="122" text-anchor="middle" font-size="11" fill="#222">long DNA double helix;</text>  
<text x="477" y="137" text-anchor="middle" font-size="11" fill="#222">dark blocks = genes</text>  
<line x1="564" y1="90" x2="602" y2="90" stroke="#444" stroke-width="1.5" marker-end="url(#ar)" />  
<rect x="604" y="30" width="148" height="120" rx="14" fill="`#fbeaf0`" stroke="`#b03a6a`" />  
<text x="678" y="20" text-anchor="middle" font-size="13" fill="#222">One gene</text>  
<text x="678" y="85" text-anchor="middle" font-size="12" fill="#222">...TAC CAC GTG GAC...</text>  
<text x="678" y="105" text-anchor="middle" font-size="11" fill="#222">a stretch of letters that</text>  
<text x="678" y="120" text-anchor="middle" font-size="11" fill="#222">yields a functional product</text>  
</svg>

| Zoom level | What it is | Human numbers (approximate) |
| --- | --- | --- |
| Cell | Unit of life, contains a nucleus | — |
| Nucleus | Compartment holding the DNA | 46 chromosomes |
| Chromosome | One very long DNA double helix (plus packaging proteins) | about 50 to 250 million letters each |
| Gene | A region of a chromosome with a functional product | roughly 20,000 protein-coding genes in the whole genome |

Here "letters" means base pairs counted along the helix. The **genome** (one complete set) is about 3.1 billion letters.

#### Step 3 — Abstract: three definitions

- **Gene:** a region of DNA whose sequence yields a *functional RNA or protein*.
- **Genome:** the complete set of an organism's DNA instructions. A human body cell carries two genomes' worth, one set inherited from each parent.
- **Chromosome:** one DNA molecule (with packaging) carrying many genes.
- **Homologous pair:** two chromosomes, one maternal and one paternal, that carry the *same genes in the same order*. They may carry different versions of a gene. Humans have 23 pairs, which is the 46 chromosomes. The X and Y sex chromosomes in males match only partly, so they are an exception to the pairing rule.

---

#### Step 4 — Worked Example: trace one real gene from DNA to protein

Now we need the third idea, **information flow**. The cell does not build proteins directly from the DNA in the nucleus. It reads DNA to make a **message**, a molecule of **RNA** (a nucleic acid chain related to DNA), and **ribosomes** read that message to build a protein chain. This is a simplified trace. How the cell finds where to start and which strand to read comes in later units. Here we start at the first letters and follow the rules.

**Stage 1: DNA → RNA message.** The message is built by matching letters one at a time against the DNA being read, using the pairing rules you know. RNA's alphabet differs slightly from DNA's (why, and how, comes later). For now use this lookup:

| DNA letter read | → RNA message letter |
| --- | --- |
| A | U |
| T | A |
| G | C |
| C | G |

We trace the first four triplets of the human beta-globin gene, which builds part of hemoglobin. (The gene sits on chromosome 11, so both copies of chromosome 11 carry it.)

|  | Triplet 1 | Triplet 2 | Triplet 3 | Triplet 4 |
| --- | --- | --- | --- | --- |
| DNA being read | T A C | C A C | G T G | G A C |
| RNA message | A U G | G U G | C A C | C U G |

*Rationale:* each message letter is forced by pairing with the DNA letter above it. T→A, A→U, and C→G give AUG, and so on. The **DNA row did not change**. The message is a new object.

**Stage 2: RNA → protein.** Ribosomes read the message in non-overlapping groups of three letters. Each group is a **codon**, and the cell looks each one up in a code table. Here is the part of the table we need:

| Codon | AUG | GUG | CAC | CUG | ACU | CCU | GAG | UAA |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Meaning | Met | Val | His | Leu | Thr | Pro | Glu | STOP |

AUG → GUG → CAC → CUG gives the chain **Met – Val – His – Leu**. Each amino acid is joined to the previous one, so the chain is a polymer built one monomer at a time.

*Rationale:* the lookup is the whole rule. The sequence of codons fixes the sequence of amino acids, and that sequence fixes folding and shape (Biology 01). So DNA letters determine protein shape.

#### Step 5 — Faded Examples

> [!question] Faded A: DNA → message  
> DNA being read: **TAC CTC GGA ATT**. The first triplet is done for you: TAC → AUG. Write the message for the other three triplets.

> [!check]- Answer & Why  
> **AUG GAG CCU UAA.** Apply the lookup letter by letter: CTC → G A G, GGA → C C U, ATT → U A A. Each message letter is forced by pairing, so there is no choice to make.

> [!question] Faded B: message → chain  
> Using the code table, translate **AUG GAG CCU UAA**. What chain results, and what does the last codon do?

> [!check]- Answer & Why  
> **Met – Glu – Pro, then STOP.** AUG = Met, GAG = Glu, CCU = Pro, and UAA does not add an amino acid. It tells the ribosome to end the chain. The DNA contains three amino-acid instructions plus a termination instruction, not four amino acids.

#### Step 6 — The abstract invariant: the information map

```mermaid
flowchart LR
  D["DNA (stored, long-lived)"] -->|"replication: DNA copied to DNA"| D2["new DNA for a daughter cell"]
  D -->|"transcription: DNA read into RNA"| R["RNA message (short-lived working copy)"]
  R -->|"translation: ribosome reads codons"| P["protein chain"]
  R -->|"many genes end here"| F["functional RNA (e.g. part of a ribosome)"]
  R -.->|"reverse transcription: some viruses only"| D
  P -.->|"never: protein sequence copied into nucleic acid"| D
```

*Solid arrows* are normal flow. *Dotted arrows* are an exception (reverse transcription) and a boundary (protein sequence never goes back). Replication is the "copy" step from your cell-cycle unit. Its mechanism is the whole of the next chapter.

---

### First-Principles Mechanism & Misconceptions

#### Why keep a permanent store *and* disposable copies?

Three causal reasons follow from what you already know:

1. **Protection.** DNA is the only copy of the instructions that gets passed on. Reading from a working copy means the master is not repeatedly handled.
2. **Amplification.** One gene can be read many times. If a gene is read 3 times per minute for 24 hours (an illustrative rate), the expected number of messages made is $3 \times 60 \times 24 = 4{,}320$. The DNA itself is still just one copy per chromosome.
3. **Location.** In human cells the DNA stays in the nucleus. Ribosomes work in the cytoplasm. A portable message links the two.

**Boundary conditions.**

- **Prokaryotes** have no nucleus, but the same flow holds: DNA → RNA → protein.
- **Reverse transcription** is real. Some viruses (HIV, for example) make DNA from an RNA message. It is an exception to the normal direction, but it still moves information between nucleic acids.
- **Many genes end at RNA.** A gene is defined by a *functional product*, not by protein alone.
- **Protein sequence is never copied back into DNA or RNA.** This is the boundary of the map.

#### Misconception 1: "Nearly all human DNA codes for protein"

**Predict:** From your entry prediction, did you expect most of the genome to be protein recipes?

**Refute:** Protein-coding regions are only about 1–2% of the human genome. At 1.5%:

$$
0.015 \times 3{,}100{,}000{,}000 \approx 4.7 \times 10^{7}\ \text{letters}
$$

That is about 47 million letters out of 3.1 billion. About 98–99% of human DNA is not protein-coding. That DNA includes genes whose product is RNA, stretches that control when genes are read (a topic for a later chapter), large amounts of repeated sequence (about half the genome), and stretches whose function is not known. Compare a bacterium: *E. coli* has about 4.6 million letters, roughly 85–90% of it protein-coding.

**Repair:** Genome size and "amount of protein recipe" are different quantities. Most human DNA is not wasted, but it is not protein recipe.

> [!question] Faded Arithmetic  
> *E. coli* has about 4.6 million letters and about 88% is protein-coding. About how many coding letters is that? Compare with the human figure.

> [!check]- Answer & Why  
> $0.88 \times 4{,}600{,}000 \approx 4.0$ million coding letters. The human genome has about 47 million coding letters, roughly ten times more, but it is about 670 times larger overall. The bacterium packs its genes densely and the human genome does not.

#### Misconception 2: "DNA is used up or converted into RNA when a gene is read"

**Predict:** Hold your answer to Entry question 2. If reading converted DNA into RNA, what would happen to a cell that needs the same protein over and over?

**Refute:** Reading cannot consume the DNA, for three reasons.

- A long-lived cell such as a neuron makes the same proteins for decades and still has a complete genome.
- The 4,320-messages-per-day example above would require 4,320 copies of the gene if each read used one up.
- In the trace above, the DNA row at the end was identical to the DNA row at the start.

**Repair:** Think of a reference library. You photocopy a page, and the book stays on the shelf. The analogy breaks in one place: the copy (RNA) is short-lived, while the master (DNA) is long-lived.

#### Boundary check: Lamarck and "traits are destiny"

> [!question] Predict  
> A weightlifter's muscle cells make more of certain proteins after years of training. Will the weightlifter's children be born with that extra muscle, because the body "wrote" the change back into DNA?

> [!check]- Answer & Why  
> No. The map has no arrow from protein back to DNA sequence. Training changes how much of a protein is made, and changing that is a regulation question for a later chapter. It does not rewrite the letters of the genes passed on in egg or sperm. A change to the DNA letters themselves (a mutation) happens separately. It is not driven by what the body "needs", and it is inherited only if it occurs in cells that make eggs or sperm. A genotype also does not fix the phenotype on its own, because environment also shapes how a gene's product acts. The genetic code is a recipe, not a destiny.

---

### Contrasting Cases

| Case | In DNA? | Read into RNA? | Made into protein? | Is it a gene? |
| --- | --- | --- | --- | --- |
| **A. Beta-globin gene** (protein-coding) | Yes | Yes | Yes (hemoglobin part) | **Yes** |
| **B. A gene for part of the ribosome** (RNA-end) | Yes | Yes | No. The RNA itself is the product. | **Yes** |
| **C. A repeated sequence with no known product** | Yes | Not known to yield a product | No | **No (by the definition)** |
| **D. Non-example: "protein → DNA"** | — | — | — | No such arrow exists |
| **E. Boundary: reverse transcription (HIV)** | Made from RNA | — | — | Different flow, still nucleic acid to nucleic acid |

**Takeaway:** what makes a gene a gene is a functional product, not whether it becomes a protein. Cases A and B are both genes. Case C is DNA but not a gene.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, write the information map as arrows. Name each solid arrow, say what it moves, and name one dotted arrow that is an exception and one that does not exist.

> [!check]- Answer & Why
>
> - **Replication:** DNA → DNA (the copy step before cell division).
> - **Transcription:** DNA → RNA message.
> - **Translation:** RNA message → protein chain, read by ribosomes in codons.
> - **Exception:** reverse transcription, RNA → DNA, in some viruses.
> - **Does not exist:** protein sequence → nucleic acid.
>
> Many genes also end at RNA, so "RNA end product" is a valid endpoint of transcription.

> [!question] 2. Discrimination  
> Which of these is a **gene** by the definition in this unit? Answer yes or no for each.  
> (a) A DNA region read into RNA that becomes part of a ribosome.  
> (b) A stretch of repeated letters that produces no known RNA or protein.  
> (c) A DNA region read into an RNA message that is translated into a protein.  
> (d) A protein that has been damaged by heat.

> [!check]- Answer & Why  
> (a) **Yes.** A functional RNA product is enough. (b) **No.** No functional product is known. (c) **Yes.** A protein-coding gene. (d) **No.** A protein is a *product* of a gene, not a gene. Heat damaging it does not change the DNA.

> [!question] 3. Novel transfer  
> The DNA being read for the first seven triplets of the beta-globin gene is: **TAC CAC GTG GAC TGA GGA CTC**.  
> (a) Write the RNA message and the amino-acid chain using the tables above.  
> (b) A real mutation changes the seventh triplet **CTC → CAC** (one letter). Write the new message and the new chain. Which single position in the chain changed?  
> (c) A person has one normal copy and one mutated copy of chromosome 11. What fraction of their beta-globin gene copies carries the mutation?

> [!check]- Answer & Why  
> (a) Message **AUG GUG CAC CUG ACU CCU GAG**. Chain **Met–Val–His–Leu–Thr–Pro–Glu**. Each message letter is forced by the pairing table, and each codon is looked up.  
> (b) New seventh message codon: C→G, A→U, C→G, so **GUG**. Seventh chain position becomes **Val** instead of Glu. Only position 7 changed. (Counting the starting Met as position 1 gives 7. Hemoglobin literature skips Met and calls it position 6.) Glu has a charged side chain and Val is hydrophobic, so the protein's surface properties differ. This is the mutation in sickle-cell disease, and later units trace its effect.  
> (c) **1/2.** Two copies, one mutated. The mutation is in the DNA letters themselves, so reading the gene does not create or remove it.

> [!question] 4. Spiral link — ch00.it04  
> Before a human cell divides (mitosis), it copies its DNA. (a) Which arrow on the map is that copy step? (b) After division, about how many DNA letters does each daughter cell hold, using 3.1 billion per genome? (c) How many chromosomes does each daughter cell hold?

> [!check]- Answer & Why  
> (a) **Replication**, DNA → DNA. Its mechanism is the subject of the next chapter. (b) Each daughter needs a complete body-cell DNA complement, which is two genomes' worth: $2 \times 3.1 \times 10^9 \approx 6.2$ billion letters. (c) **46 chromosomes** (23 homologous pairs). Mitosis gives each daughter the same complement as the parent cell, which is why copying must happen first.

---

### Retention Anchors

**Lean primitives**

- **Gene:** a DNA region whose sequence yields a functional RNA or protein.
- **Genome:** one complete set of an organism's DNA instructions. A human body cell carries two.
- **Chromosome:** one DNA molecule carrying many genes. Humans have 46, in 23 homologous pairs.
- **Homologous pair:** a maternal and a paternal chromosome carrying the same genes in the same order.
- **Codon:** a group of three message letters, looked up as one unit.

**Causal edges**

- DNA is a long-lived master. A short-lived RNA copy is made from it and used to build protein.
- Codon order fixes amino-acid order, which fixes folding, and folding fixes function.
- Reading DNA is non-destructive. One gene can be read thousands of times.
- Information moves between nucleic acids, and from RNA to protein. It never moves from protein sequence back into DNA.

**Refuted misconceptions**

- ~~Nearly all human DNA codes for protein.~~ Only about 1–2% does.
- ~~Reading a gene uses up or converts the DNA.~~ The DNA is unchanged and the gene can be read again.
- ~~Body changes from use are written back into DNA (Lamarck).~~ No protein → DNA arrow exists.

**Looking ahead.** The next unit, ch02.it01 (*Semiconservative Replication: The Meselson–Stahl Test*), takes the replication arrow and asks how DNA copies itself.
