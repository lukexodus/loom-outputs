## Fidelity: Proofreading, Repair, and Error Arithmetic

### Advance Organizer

**Where we are.** Chapter 2 explains how a cell copies its DNA by complementarity: each old strand is a template, and a new strand is built against it. This is the last unit of the chapter's core mechanism. So far the copying has looked perfect. This unit asks how perfect it really is, and what happens at the rare moments it isn't.

**What you already have (one line each):**

- *Expected count and luck (ch00.it06):* the expected number of events is opportunities × rate, and an average like 0.6 does not mean every trial gives 0.6.
- *Polymerase rulebook (ch02.it02):* a polymerase extends a strand only at a free 3′ hydroxyl, adding one triphosphate nucleotide at a time, 5′→3′.
- *Replication fork (ch02.it03):* both strands are copied at the fork, the lagging one in Okazaki fragments that ligase seals.

**The problem this unit solves.** Pairing by complementary shape is good but not flawless. A human cell copies about 6 billion base pairs (bp) each time it divides. A tiny per-base error rate, multiplied by an enormous number of bases, would swamp the cell with changes. This unit introduces three ideas:

| New term | Plain meaning |
| --- | --- |
| **Proofreading** | The polymerase itself checks the base it just added and removes it if it is wrong, while copying continues. |
| **Mismatch repair** | After copying, separate proteins scan the new DNA for mispaired spots and replace the wrong stretch. |
| **Per-base error rate at genome scale** | The chance that one copied base ends up wrong, multiplied by the number of bases copied, gives the expected new errors per division. |

A *mutation* here means a permanent change in a DNA sequence. A *mispair* is two bases facing each other that are not a complementary pair.

---

> [!question] Entry Prediction  
> Base selection by shape alone, with no extra checks, gives a wrong base about once in 100,000 insertions ($10^{-5}$). A human cell copies about $6\times10^{9}$ base pairs per division.
>
> 1. Using expected count = opportunities × rate, how many wrong bases would a division leave behind if nothing else checked the work?
> 2. Commit to a guess: are real cells likely to be doing this well or badly? Write your guess before opening the answer.

> [!check]- Answer & Why  
> $6\times10^{9}\times10^{-5}=6\times10^{4}=60{,}000$ wrong bases per division. A cell cannot sustain tens of thousands of new sequence changes every time it divides, and real human cells average closer to **about one or fewer**. So there must be additional filters that remove almost all of the errors. This unit is about what they are and how their effects multiply.

---

### Concrete-to-Abstract Model

#### Step 1: A grounded case (one mispair, three possible fates)

We trace one short stretch. Sequences are written as strings of single letters (A, T, G, C), and the new strand always grows 5′→3′, antiparallel to the template. Here we are only tracking which letter pairs with which.

```
Template (old)       3'- T A C G G C A T -5'
Correct new strand   5'- A T G C C G T A -3'
Position               1 2 3 4 5 6 7 8
```

Suppose that at position 4 the polymerase inserts **T** instead of **C**, so a T faces the template's G. The new strand reads `5'-A T G T…` The error sits at the growing 3′ end, the only place the polymerase can add more.

**Fate A: caught by proofreading.** A mispair has the wrong shape, so the end of the new strand does not sit properly in the polymerase's active site. Extension stalls, because the polymerase needs a correctly positioned 3′ hydroxyl to keep adding. The stall gives the end time to shift into a second site on the same enzyme, an **exonuclease** site. An exonuclease is an enzyme that removes nucleotides one at a time from the end of a strand, by hydrolysis of the bond to the last nucleotide. The wrong T is clipped off, the end shifts back, a C is added, and copying resumes.

**Fate B: escapes proofreading, caught by mismatch repair.** If the polymerase extends past the T, the chain continues `5'-A T G T C G T A-3'`. The T·G mispair is now buried in the helix, where it distorts the double helix slightly. Surveillance proteins travelling along the new DNA detect that distortion. They must then decide which strand is the wrong one. They cut out a stretch of the **new** strand around the error, and a polymerase refills it correctly. Ligase seals the nick (the same sealing enzyme you met at the lagging strand).

**Fate C: escapes both, and becomes permanent.** At the next division, each strand of the mispaired duplex is copied.

- The old template strand (`3'-TACGGCAT-5'`) again gives `5'-ATGCCGTA-3'`, which is the original sequence, so position 4 is the pair G·C.
- The error strand (`5'-ATGTCGTA-3'`) is now a template. Its partner is `3'-TACAGCAT-5'`, so position 4 is the pair T·A.

The second duplex has no mispair at all, so nothing is left for any checker to detect. The change is now a mutation, passed on to that daughter cell and all of its descendants.

#### Step 2: The structural picture

```mermaid
flowchart TD
  A["10,000,000,000 bases copied (10^10)"] --> B["Filter 1: base selection by shape. Lets through 1 wrong base per 100,000"]
  B --> C["100,000 wrong bases inserted"]
  C --> D["Filter 2: proofreading, during copying. Misses 1 in 100"]
  D --> E["1,000 wrong bases remain"]
  E --> F["Filter 3: mismatch repair, after copying. Misses 1 in 1,000"]
  F --> G["1 wrong base remains. Permanent after the next copy"]
```

Each filter acts on whatever the previous one let through, so the chances of an error surviving are multiplied (the AND rule: it must survive filter 1 **and** 2 **and** 3):

$$
10^{-5}\times10^{-2}\times10^{-3}=10^{-10}\ \text{errors per base copied}
$$

| Filter | When it acts | What it sees | Typical improvement |
| --- | --- | --- | --- |
| Base selection | At insertion | Whether the incoming base fits the template by shape | baseline, about $10^{-5}$ |
| Proofreading | Seconds later, at the growing end | A mispair at the last base added | about 100-fold |
| Mismatch repair | After the polymerase has moved on | A distortion anywhere in new DNA | about 1,000-fold |

#### Step 3: The invariant

> **Final error rate = product of each filter's miss rate.**  
> **Expected new errors per division = bases copied × final rate.**  
> Removing one filter raises errors by exactly that filter's improvement factor.

These values are order-of-magnitude. Real rates differ between organisms, and between regions of one genome.

---

### Worked → Faded Practice + Misconception Repair

#### Worked Example: errors per division at genome scale

*Compare a bacterium with 4.6 million bp ($4.6\times10^{6}$) and a human cell with 6 billion bp ($6\times10^{9}$), both at $10^{-10}$ per bp.*

1. **Write the rule.** Expected errors = bases copied × rate. This is the same rule you used for counting rare events in ch00.it06.
2. **Bacterium:** $4.6\times10^{6}\times10^{-10}=4.6\times10^{-4}$. That is about 1 error in every 2,000 divisions, and most divisions are error-free.
3. **Human:** $6\times10^{9}\times10^{-10}=0.6$ errors per division. Individual divisions will show 0, 1, or occasionally 2. The 0.6 is a long-run average, not a count any one cell actually has.
4. **Lose mismatch repair (×1000 more errors).** Bacterium: $4.6\times10^{-4}\times10^{3}=0.46$ per division, now roughly one error every two divisions. Human: $0.6\times10^{3}=600$ per division.
5. **Why the fold change is exact.** The final rate is a product, so dropping the $10^{-3}$ factor multiplies the rate by 1,000, whatever the genome size. The *absolute* consequence is far worse for the larger genome: 600 errors per division versus 0.46.
6. **Population view.** A culture dividing $10^{9}$ bacterial cells at $4.6\times10^{-4}$ errors each produces about $4.6\times10^{5}$ new errors in one round, even though almost every individual cell is fine. Rare per cell does not mean rare in the population.

#### Faded Example 1: trace a mispair

Template: `3'-C C A T G A-5'`. The polymerase inserts a **C** (instead of the correct base) at position 3 of the new strand, and the error escapes every filter.

> [!question] Faded step  
> (a) Write the correct new strand, 5′→3′.  
> (b) Write the new strand as actually made (with the error).  
> (c) When the error strand is copied at the next division, what strand results, and how does the position-3 base pair change?

> [!check]- Answer & Why  
> (a) Complements of C C A T G A are G G T A C T, so the correct strand is `5'-G G T A C T-3'`.  
> (b) Position 3 should be T but C was inserted: `5'-G G C A C T-3'`.  
> (c) Copying `5'-GGCACT-3'` gives `3'-C C G T G A-5'`. At position 3 the original pair was A·T (template A, new T). The mutant pair is **G·C** (a C on the error strand, a G on its new partner). No mispair remains, so no filter can detect it. This is why the error has to be caught *before* the next round of copying.

#### Faded Example 2: scale the arithmetic

Yeast has about 12 million bp. Assume all three filters and a final rate of $10^{-10}$.

> [!question] Faded step  
> (a) Expected new errors per division with all filters?  
> (b) Roughly how many divisions per error, on average?  
> (c) What happens if proofreading is lost (all else normal)?

> [!check]- Answer & Why  
> (a) $12\times10^{6}\times10^{-10}=1.2\times10^{-3}$.  
> (b) $1/(1.2\times10^{-3})\approx 830$ divisions per error, on average (individual stretches vary).  
> (c) Proofreading was a 100-fold filter, so errors rise 100-fold: $1.2\times10^{-3}\times100=0.12$ per division, about one error every 8 divisions. The mismatch-repair filter still operates, but it receives 100× more errors to deal with and still misses the same fraction, so the final count rises 100-fold.

#### Misconception Repair

**Misconception 1: "Replication is error-free, so mutation requires outside damage."**  
*Why it feels right:* the unit on complementary pairing made copying sound mechanical and exact.  
*Refutation:* even after all three filters, the arithmetic gives 0.6 expected errors per human division, with no outside agent involved. Base selection alone would leave about 60,000. The cell's job is not to prevent errors but to push them down to a rate it can live with. Outside damage (from radiation or chemicals) is a separate additional source. A boundary on this point: the polymerase has no information about whether a given change would be helpful. Errors are accidents of copying, not responses to a cell's needs. They do not appear because an organism "tried" to change.

**Misconception 2: "Proofreading happens only after the whole chromosome has been copied."**  
*Why it feels right:* "checking your work" usually means reviewing a finished draft.  
*Refutation:* proofreading happens *during* copying, at the growing end, within moments of each insertion. The polymerase has a second active site on the same enzyme and checks the base it just added before moving on. Only *mismatch repair* is a separate, after-copying step, and even that works close behind the fork rather than waiting for the chromosome to finish.

**Why strand choice matters in mismatch repair.** A mismatch repair protein finds a T·G pair, but it cannot tell from the pair alone which base is wrong. If it cut the *old* strand and refilled against the new T, the result would be a correct-looking T·A pair and the error would become permanent. So the system must identify the new strand. In *E. coli* (a bacterium), the old strand carries chemical tags, called methyl groups, that the newest strand has not yet received. In eukaryotes (cells with a nucleus), the cues are thought to include the free ends and nicks present in newly made strands, such as gaps between Okazaki fragments [Inference: details are less settled than in bacteria].

---

### Exit Check (Production & Transfer)

> [!question] Exit 1: Explain  
> In 3–4 sentences, explain (a) why proofreading is cheaper to carry out than mismatch repair, and (b) why proofreading alone cannot reduce errors to $10^{-10}$ per base.

> [!check]- Answer & Why  
> (a) Proofreading removes one nucleotide at the 3′ end, where the polymerase already sits and the error is freshly made. Mismatch repair must find the distortion somewhere in a long stretch, decide which strand is new, remove a whole stretch of that strand, and resynthesize and seal it.  
> (b) Each filter has a limited improvement factor (about 100-fold for proofreading). Starting at $10^{-5}$, proofreading alone reaches $10^{-7}$. The remaining factor of 1,000 requires a second, independent filter, which is mismatch repair. The cell reaches $10^{-10}$ only because the factors multiply.

> [!question] Exit 2: Apply  
> A bacterial strain (4.6 million bp) has a mutation that removes mismatch repair, so only base selection and proofreading remain. Use the numbers from this unit.  
> (a) What is its expected number of new errors per division?  
> (b) By what fold change does this differ from the normal strain?  
> (c) In a culture of $10^{8}$ dividing cells, how many new errors appear in one round?

> [!check]- Answer & Why  
> (a) Normal rate is $10^{-10}$, so the mutant rate is $10^{-10}\times10^{3}=10^{-7}$ per base. Expected errors: $4.6\times10^{6}\times10^{-7}=0.46$ per division.  
> (b) 1,000-fold, because mismatch repair was a $10^{-3}$ filter.  
> (c) $0.46\times10^{8}=4.6\times10^{7}$ new errors in one round across the culture. Individual cells still often have none or one error, but the population as a whole accumulates tens of millions of changes in a single round.

> [!question] Exit 3: Transfer  
> Imagine a human cell whose polymerase makes a worse initial error of $10^{-4}$ per base, but whose proofreading (100-fold) and mismatch repair (1,000-fold) work normally.  
> (a) What is the final error rate?  
> (b) What are the expected errors per division for $6\times10^{9}$ bp?  
> (c) How does this compare with the normal 0.6, and what does that predict?

> [!check]- Answer & Why  
> (a) $10^{-4}\times10^{-2}\times10^{-3}=10^{-9}$ per base.  
> (b) $6\times10^{9}\times10^{-9}=6$ errors per division.  
> (c) That is 10 times the normal value (0.6). The fold change in final rate equals the fold change in the weakest step, here the starting error rate, so every division carries about ten times more new changes. Over many divisions, changes accumulate roughly ten times faster. The filters still work, but they are acting on more errors.

---

### Retention Anchors

**Core primitives**

- Base selection by complementary shape makes errors at about $10^{-5}$ per base.
- Proofreading is the polymerase's own exonuclease site clipping a mispaired 3′ end during copying (about 100-fold improvement).
- Mismatch repair is a separate after-copying system that finds a distortion, identifies the new strand, removes a stretch of it, and refills it (about 1,000-fold improvement).
- Expected new errors per division = bases copied × final per-base rate.

**Causal edges**

- Mispair → stalled extension → 3′ end moves to the exonuclease site → wrong base clipped.
- Mispair escapes → distortion detected → *new* strand cut and resynthesized.
- Mispair escapes both → copied at the next division → both strands now agree → permanent mutation, undetectable.
- Filters act in series, so their miss rates multiply; losing one filter multiplies errors by exactly its improvement factor.
- Larger genomes have more opportunities, so the same per-base rate gives more errors per division (4.6 million bp: $4.6\times10^{-4}$; 6 billion bp: 0.6).

**Boundary conditions**

- All rates are order-of-magnitude and vary by organism, cell type, and genome region.
- Mismatch repair does not catch everything, and it cannot work once a mispair has been converted into a normal-looking pair.
- Replication errors are accidents of copying, independent of whether a change would be useful, and are separate from damage caused by outside agents.
- Some polymerases lack a proofreading site and are correspondingly more error-prone.

The next chapter moves from copying the stored sequence to reading it out.
