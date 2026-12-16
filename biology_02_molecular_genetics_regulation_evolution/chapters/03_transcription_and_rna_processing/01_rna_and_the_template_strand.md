## RNA and the Template Strand

### Advance Organizer

**Goal.** By the end you can take a stretch of double-stranded DNA and a statement of which way a gene runs, and write the RNA copy of that gene, 5'→3', without looking anything up.

**Prerequisites, one line each.**

- *(ch01.it03)* The two strands of DNA are **antiparallel**. One runs 5'→3' while its partner runs 3'→5', and A pairs with T and C pairs with G by hydrogen bonds.
- *(ch01.it04)* A **gene** is a region of DNA that yields a functional RNA or protein. Information flows DNA → RNA → protein.

**Three ideas introduced here.**

1. **RNA versus DNA**: what the copy is made of.
2. **Template strand versus coding strand**: which DNA strand is copied and which is not.
3. **The antiparallel 5'→3' transcript**: the copy runs the opposite way from the strand it was copied from.

**When this procedure applies.** Any time you must predict the RNA produced from a known DNA gene. It is the first step of nearly every question later in this chapter.

---

### What RNA is, compared with DNA

RNA (**ribonucleic acid**) is built like DNA: a chain of nucleotides, each a phosphate, a sugar and a base, joined into a sugar–phosphate backbone with a 5' end and a 3' end. Three things differ.

| Feature | DNA | RNA |
| --- | --- | --- |
| Sugar | **Deoxyribose** ("de-oxy" = one oxygen missing) | **Ribose**, which has an extra hydroxyl (–OH) group |
| Bases | A, **T**, G, C | A, **U** (uracil), G, C |
| Usual form | Two antiparallel strands | One strand |

Uracil (U) is a close chemical relative of thymine. It pairs with A the same way T does, so **wherever DNA would use T, RNA uses U**. The extra –OH is the reason a cell can tell the two kinds of chain apart.

When an RNA copy of a gene is made, it is assembled one nucleotide at a time against one DNA strand by complementary base pairing. The chain grows by adding each new nucleotide to the free 3' hydroxyl of the chain so far, just as in replication. The transcript therefore grows **5'→3'**. The enzyme that does this is called **RNA polymerase**; how it starts and stops is the next unit's topic.

---

> [!question] Entry Prediction  
> A short stretch of a chromosome, with the gene running left to right:
>
> 
>
```
5'-ATGCCTAAG-3'   (top strand)
3'-TACGGATTC-5'   (bottom strand)
```
>
> The cell makes an RNA copy of this gene. Before reading on, predict: **(a)** will the RNA's *sequence* look like the top strand, the bottom strand, or neither? **(b)** Which strand does the RNA actually *pair with* while it is being built?

> [!check]- Answer & Why  
> **(a)** It looks like the **top** strand (with U in place of T): 5'-AUGCCUAAG-3'. **(b)** It pairs with the **bottom** strand.
>
> Both answers follow from one fact. The RNA is built by complementary pairing against one DNA strand, so its sequence is the *complement* of that strand. The complement of the bottom strand is, by the double helix's own pairing rule, the top strand's sequence. Many learners guess that the RNA copies "the strand it pairs with." Copying by pairing produces the *opposite* sequence, so the RNA matches the strand it did *not* pair with.

---

### Conceptual Why + Worked Example

**Why only one strand is used.** The two strands of DNA carry complementary sequences, not identical ones. If the cell copied both strands into RNA, it would make two different RNAs, and one of them would be the wrong sequence. For each gene the cell therefore picks one strand as the guide.

- The **template strand** is the DNA strand the RNA is built against. The RNA is complementary to it.
- The **coding strand** is the other DNA strand. It is not copied, but its sequence matches the RNA, with T written as U.

(The coding strand is also called the *non-template* or *sense* strand. This unit uses "coding strand.")

**Why the direction flips.** The RNA grows 5'→3' and pairs antiparallel to its template, so the template must be read 3'→5'. The enzyme moves along the template in that direction while the RNA lengthens in the opposite sense.

```mermaid
flowchart LR
  T["Template strand
3'-TACGGATTC-5'"] -->|"pairs base by base
T→A, A→U, C→G, G→C"| R["RNA transcript
5'-AUGCCUAAG-3'"]
  C["Coding strand
5'-ATGCCTAAG-3'"] -.->|"same sequence,
U in place of T"| R
  T <-->|"antiparallel partners
in the double helix"| C
```

#### Worked Example A: template strand given

**Problem.** Template strand: 3'-TACGGATTC-5'. Write the RNA 5'→3'.

| Step | Action | Result | Why |
| --- | --- | --- | --- |
| 1 | Write the template with its ends labeled. | 3'-T A C G G A T T C-5' | The ends tell us the direction. |
| 2 | Pair each base: T→A, A→U, C→G, G→C, G→C, A→U, T→A, T→A, C→G. | 5'-A U G C C U A A G-3' | RNA uses U opposite A. |
| 3 | Label the RNA ends. | The RNA's 5' end sits across from the template's 3' end. | Antiparallel pairing. |
| 4 | Check against the coding strand, 5'-ATGCCTAAG-3'. | Identical except T→U. | The RNA matches the coding strand. |

**Result:** 5'-AUGCCUAAG-3'.

#### Worked Example B: gene direction given, strand not labeled

**Problem.** A stretch of chromosome, with the gene running **right to left**:

```
5'-TTGAACTGC-3'   (top)
3'-AACTTGACG-5'   (bottom)
```

| Step | Action | Result | Why |
| --- | --- | --- | --- |
| 1 | The RNA's 5' end is made first, at the gene's **starting side**, so it sits at the **right**. | RNA 5' end at right. | The RNA grows 5'→3', i.e. away from the start. |
| 2 | The RNA pairs antiparallel to its template, so the template's **3' end** must be at the right too. | Top strand has its 3' end at the right. | Antiparallel rule. |
| 3 | Template = **top** strand. Coding strand = bottom. |  |  |
| 4 | Read the template from its 3' end: 3'-C G T C A A G T T-5'. Pair each base. | 5'-G C A G U U C A A-3' | Complement, read in the gene's direction. |
| 5 | Check with the coding strand: the bottom, read 5'→3' (from the right), is 5'-GCAGTTCAA-3'. | Matches, T→U. | ✔ |

**Result:** 5'-GCAGUUCAA-3'.

A shortcut falls out of the table: **the coding strand is the strand that runs 5'→3' in the gene's direction.** Copy it, swapping T for U, and you are done. Use step 4's full pairing as a check.

---

### Faded Example

**Problem.** The gene runs left to right.

```
5'-GATTACCGT-3'   (top)
3'-CTAATGGCA-5'   (bottom)
```

Fill in the blanks, then expand the key.

1. The RNA's 5' end is at the **____** (left/right).
2. So the template strand must have its 3' end at the **____**. The template is the **____** strand.
3. Pair the template base by base, reading from its 3' end. The RNA is 5'-**____**-3'.

> [!question] Try it, then open the key  
> Complete steps 1–3, then compare with the key below.

> [!check]- Answer & Why
>
> 1. **Left.** The gene runs left to right, so the RNA's 5' end is made first, on the left.
> 2. The template's 3' end must be on the **left**. The **bottom** strand, 3'-CTAATGGCA-5', has its 3' end at the left, so it is the template.
> 3. Pair its bases from the 3' end: C→G, T→A, A→U, A→U, T→A, G→C, G→C, C→G, A→U. The RNA is **5'-GAUUACCGU-3'**.
>
> Check: the top strand is 5'-GATTACCGT-3', the coding strand, and the RNA matches it with U for T. If you got a *complementary-looking* result such as 5'-CUAAUGGCA-3', you paired with the wrong strand or forgot that the RNA is complementary to the *template*, not the coding strand.

---

### Boundary Conditions & Failure Modes

**Misconception 1: "One strand of a chromosome is the template for every gene."**  
This is false. The template strand is chosen **gene by gene**. Return to Worked Examples A and B. In A the bottom strand is the template. In B the top strand is. A single chromosome can hold both kinds of gene, some running one way and some the other, so no strand of a chromosome can be labeled "the template strand" as a whole.

**Misconception 2: "The mRNA is complementary to the coding strand."**  
This is also false. The RNA is complementary to the **template** strand. It is *identical in sequence* to the coding strand, apart from U in place of T. The name "coding strand" refers to this sequence match.

**Where this procedure breaks or needs more information.**

- **No direction, no answer.** Given only a double-stranded stretch, you cannot tell which strand is the template. The cell's marking of a gene's direction is the next unit's topic. Here it is always given to you.
- **Labels matter.** Without 5' and 3' labels, reading "left to right" can silently reverse your answer. Always write the ends before you pair.
- **Raw copy only.** What you write is the transcript as it is made. The cell may alter an RNA after it is made, and later units in this chapter cover that. Do not assume the final RNA equals the raw copy.
- **Scope.** The procedure applies to any gene that yields an RNA, including RNAs that are themselves the functional product. This unit says nothing yet about what the RNA is *used for*.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: Unassisted  
> The gene runs **right to left** on this stretch:
>
> 
>
```
5'-AGGCTTACG-3'   (top)
3'-TCCGAATGC-5'   (bottom)
```
>
> (a) Which strand is the template? (b) Write the RNA 5'→3'. (c) Name the strand whose sequence the RNA matches.

> [!check]- Answer & Why  
> (a) The RNA's 5' end is at the right, so the template needs its 3' end at the right. That is the **top** strand (5'-AGGCTTACG-3', 3' end at right).  
> (b) Read the top strand from its 3' end: 3'-G C A T T C G G A-5'. Pair each base: **5'-CGUAAGCCU-3'**.  
> (c) The **bottom** strand, the coding strand. Read 5'→3' (from the right), it is 5'-CGTAAGCCT-3', matching the RNA with T→U.
>
> Common errors: writing the pairing result left-to-right without reversing (giving 5'-UCCGAAUGC-3', which is the bottom strand's complement written the wrong way), or naming the bottom strand as the template.

> [!question] Problem 2: Transfer (working backward)  
> An RNA is 5'-GGAUCCA-3'. (a) Write the **template** strand 5'→3'. (b) Write the **coding** strand 5'→3'. (c) A classmate says the RNA is "complementary to the coding strand." Use your answers to explain what is wrong.

> [!check]- Answer & Why  
> (a) The template is the complement of the RNA, running antiparallel. Pair 5'-GGAUCCA-3' with 3'-CCTAGGT-5', then flip it to write 5'→3': **5'-TGGATCC-3'**.  
> (b) The coding strand has the RNA's sequence with T for U: **5'-GGATCCA-3'**.  
> (c) The RNA is built against the template (5'-TGGATCC-3'), so it is complementary to the *template*. Against the coding strand, 5'-GGATCCA-3', it is identical apart from U for T. Complementary would mean A↔U, G↔C opposite each other, which is not the case here.

---

### Retention Anchors

**Decision triggers**

- Given a **gene direction**: the RNA's 5' end is at the starting side.
- Given **a strand**: ask "does this strand run 5'→3' in the gene's direction?" If yes, it is the coding strand. If no, it is the template.
- Need the RNA fast: copy the coding strand, T→U. Need to verify: pair the template.

**Invariants**

- The RNA grows 5'→3' and is antiparallel to its template.
- RNA sequence = coding strand sequence with U for T. RNA is complementary to the template.
- RNA has ribose, uracil, and is usually single-stranded.

**Error traps**

- Pairing with the wrong strand, which yields the template's complement written backward.
- Forgetting that the written ends matter: reverse before you label.
- Assuming one strand of a chromosome is always the template. It is chosen per gene.
- Writing T in an RNA.

**Spiral link.** The antiparallel rule you used here is the one from ch01.it03. A transcript pairs with its template exactly as two DNA strands pair with each other, with U standing in for T.

**Next:** ch03.it02, *Reading a Gene: Promoter to Terminator in Transcription and RNA Processing*.
