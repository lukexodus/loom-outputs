## The Ribosome Cycle

### Advance Organizer

**Goal.** By the end of this unit you can step a short mRNA through a ribosome one frame at a time. After any step you will be able to say which tRNAs sit where, how long the chain is, and which tRNA holds it. You will also be able to predict what stalls when a drug blocks one stage.

**What you already have.**

- **From ch00.it04:** before a cell divides, it copies its DNA and builds enough machinery, ribosomes included, for two cells. Ribosomes are where proteins get made.
- **From ch04.it02:** a tRNA is an adapter. One end carries an **anticodon** that pairs with an mRNA codon, and the other end is loaded with the matching amino acid by its synthetase. That loading, called charging, stores chemical energy in the tRNA–amino acid bond.
- **From ch03.it03:** a finished eukaryotic mRNA has a 5' cap, a poly-A tail, and its introns removed.

**New ideas, three in total:**

1. **Initiation**: getting a ribosome onto the right start codon.
2. **Elongation through the A, P, and E sites**: adding one amino acid per cycle.
3. **Termination by release factors**: ending the chain at a stop codon.

**Pre-training the new words.**

- A **ribosome** is built from two parts, a **small subunit** (a sub-piece) and a **large subunit**. They sit apart until a start signal brings them together on an mRNA.
- The assembled ribosome has three **tRNA slots**, called the **A site** (arriving), the **P site** (peptide-holding), and the **E site** (exit). All three face the mRNA, which is read in the 5'→3' direction.
- A **peptide bond** is the covalent bond joining two amino acids. It forms by condensation between one amino acid's carboxyl group and the next one's amino group, so water is released.

**Lookup tables used in this unit** (mRNA codons are written 5'→3', and the paired anticodon is written 3'→5'):

| Codon | Amino acid | Matching tRNA anticodon |
| --- | --- | --- |
| AUG | Met (also the start signal) | 3'-UAC-5' |
| GCU | Ala | 3'-CGA-5' |
| UUC | Phe | 3'-AAG-5' |
| GGC | Gly | 3'-CCG-5' |
| AAA | Lys | 3'-UUU-5' |
| UAA, UAG, UGA | none (stop) | none |

> [!question] Entry Prediction  
> An mRNA reads 5'-AUG GCU UUC UAA-3'. It has four codons.  
> (a) How many amino acids are in the finished chain?  
> (b) The last codon is UAA. Which tRNA, carrying which amino acid, pairs with it?  
> Commit to an answer before opening the key.

> [!check]- Answer & Why  
> **(a) Three.** The chain is Met–Ala–Phe. UAA is a stop signal and adds nothing to the chain. A tidy rule is that finished chain length = number of codons − 1 stop.
>
> **(b) No tRNA at all.** The table has no anticodon entry for UAA. The cell makes no tRNA that carries an amino acid to a stop codon. A protein called a *release factor* reads the stop codon instead. The steps below show how.
>
> If you said "four" or "a special tRNA," you applied the rule "every codon gets a tRNA." That rule holds for start and sense codons. It fails at stop codons.

### Conceptual Why + Worked Example

#### The cycle in one picture

Each ribosome step has to do three jobs, and the three sites divide the labor. Charged tRNAs **arrive** in the A site. The growing chain is **held** by the tRNA in the P site. Spent tRNAs **exit** through the E site. The ribosome ratchets forward exactly one codon (3 nucleotides) per cycle.

```mermaid
flowchart TD
  I["Initiation: small subunit lands on mRNA; initiator tRNA sits on the start codon in the P site; large subunit joins"] --> A1["Step 1: a charged tRNA with the matching anticodon enters the empty A site"]
  A1 --> A2["Step 2: peptide bond forms; chain moves from the P-site tRNA onto the A-site amino acid"]
  A2 --> A3["Step 3: translocation; ribosome shifts 3 nt toward the 3' end; A-site tRNA goes to P, P-site tRNA goes to E, E-site tRNA leaves"]
  A3 --> Q{"Is the codon now in the A site a stop codon?"}
  Q -- "no" --> A1
  Q -- "yes" --> T["Termination: release factor enters the A site; water cuts the chain from the P-site tRNA; chain and ribosome parts are released"]
```

#### Why each step works

- **Step 1 is selective.** Only a tRNA whose anticodon pairs with the A-site codon (complementary, antiparallel) stays bound. This is the lookup from the last unit, now happening inside the ribosome.
- **Step 2 is energetically free of extra input.** The bond holding the chain to its tRNA is a high-energy bond made during charging. Moving the chain onto the new amino acid lets that stored energy pay for the peptide bond. The ribosome's own RNA forms the catalytic site that speeds this reaction.
- **Step 3 is what makes the cycle repeat.** Shifting by exactly 3 nucleotides keeps the reading frame set at the start codon. Helper proteins that spend GTP, a triphosphate nucleotide like the ones you met in replication, drive this shift.

#### Worked example: mRNA 5'-AUG GCU UUC UAA-3'

The chain is always written with its first amino acid (Met) at the left. It grows by adding to the right end, the end carrying the free carboxyl group. "Empty" below means a tRNA with no chain attached.

| Frame | Event | E site | P site | A site | Codon in A | Why this is the result |
| --- | --- | --- | --- | --- | --- | --- |
| 0 | End of initiation | none | tRNA-Met holding **Met** | open | GCU | The initiator tRNA enters the P site directly, so the A site is free to receive the next tRNA. |
| 1 | tRNA arrives | none | tRNA-Met holding Met | tRNA-Ala (anticodon 3'-CGA-5') carrying Ala | GCU | 3'-CGA-5' pairs with 5'-GCU-3'. No bond has formed yet. |
| 2 | Peptide bond | none | tRNA-Met, now empty | tRNA-Ala holding **Met–Ala** | GCU | The chain moved from P to the A-site amino acid, so the chain now hangs on the A-site tRNA. |
| 3 | Translocation | tRNA-Met (empty) | tRNA-Ala holding Met–Ala | open | UUC | The shift moved every tRNA one slot (A→P, P→E). The ribosome now exposes the next codon. |
| 4 | tRNA arrives | tRNA-Met (empty) | tRNA-Ala holding Met–Ala | tRNA-Phe carrying Phe | UUC | 3'-AAG-5' pairs with 5'-UUC-3'. |
| 5 | Peptide bond | tRNA-Met (empty) | tRNA-Ala, now empty | tRNA-Phe holding **Met–Ala–Phe** | UUC | The chain again moves onto the newest amino acid. |
| 6 | Translocation | tRNA-Ala (empty) | tRNA-Phe holding Met–Ala–Phe | open | UAA | The old E-site tRNA-Met leaves. The stop codon now sits in the A site. |
| 7 | Release factor binds | tRNA-Ala (empty) | tRNA-Phe holding Met–Ala–Phe | release factor | UAA | The release factor is a protein, not a tRNA. It carries no amino acid. |
| 8 | Termination |  |  |  |  | Water cuts the bond between the chain and the P-site tRNA (hydrolysis). Met–Ala–Phe is released and the ribosome falls apart into subunits. |

*Convention:* we use the textbook rule that an E-site tRNA leaves at the next translocation. Real ribosomes may release it slightly earlier, when the next tRNA reaches the A site. Chain and A/P-site answers are unaffected.

Three **invariants** hold in every frame. The ribosome holds at most three tRNAs. Right after a peptide bond, the chain is on the A-site tRNA. Right after translocation, the chain is on the P-site tRNA.

#### Initiation: how the right AUG gets picked

A ribosome can't start anywhere, because starting at a wrong AUG would set the wrong reading frame. In bacteria, the small subunit's RNA base-pairs with a **ribosome-binding site** on the mRNA, a short stretch a few nucleotides upstream of the start codon. In eukaryotes, the small subunit loads at the **5' cap** (the cap you saw in ch03.it03) and slides toward the 3' end until it meets the first suitable AUG. In both cases the initiator tRNA ends up in the P site, and then the large subunit joins.

#### Many ribosomes at once

A new ribosome can start at the 5' end as soon as the first has moved out of the way. An mRNA is therefore usually crowded with ribosomes, a string of them called a **polysome**. Each is at a different stage:

| Ribosome | Position on mRNA | Chain length so far |
| --- | --- | --- |
| #1 | near the 3' end | longest, about to terminate |
| #2 | middle | medium |
| #3 | just past the start codon | 1–2 amino acids |

> [!warning] Misconception 1: "A special tRNA delivers an amino acid at the stop codon."  
> No tRNA with an amino acid pairs with a stop codon. A release factor sits in the A site and triggers hydrolysis of the chain from the P-site tRNA. The last amino acid of the chain is whatever the final sense codon coded for.

> [!warning] Misconception 2: "Only one ribosome can translate an mRNA at a time."  
> The table above shows the opposite. One mRNA can serve many ribosomes at once, so one transcript yields many protein copies per minute.

### Faded Example

Same procedure, new mRNA: **5'-AUG UUC GCU UGA-3'**. Frames 0–2 are done for you. Fill in the rest before opening the key.

| Frame | Event | E | P | A | Codon in A |
| --- | --- | --- | --- | --- | --- |
| 0 | End of initiation | none | tRNA-Met holding Met | open | UUC |
| 1 | tRNA arrives | none | tRNA-Met holding Met | tRNA-Phe | UUC |
| 2 | Peptide bond | none | tRNA-Met, empty | tRNA-Phe holding Met–Phe | UUC |
| 3 | Translocation | ? | ? | ? | ? |
| 4 | tRNA arrives | ? | ? | ? | ? |
| 5 | Peptide bond | ? | ? | ? | ? |
| 6 | Translocation | ? | ? | ? | ? |
| 7–8 | Termination | Which factor acts, and what is released? |  |  |  |

> [!question] Faded Step A  
> Fill in frames 3–8. Then state the chain's length and its first and last amino acids.

> [!check]- Answer & Why
>
| Frame | E | P | A | Codon in A |
| --- | --- | --- | --- | --- |
| 3 | tRNA-Met (empty) | tRNA-Phe holding Met–Phe | open | GCU |
| 4 | tRNA-Met (empty) | tRNA-Phe holding Met–Phe | tRNA-Ala | GCU |
| 5 | tRNA-Met (empty) | tRNA-Phe, empty | tRNA-Ala holding Met–Phe–Ala | GCU |
| 6 | tRNA-Phe (empty) | tRNA-Ala holding Met–Phe–Ala | open | UGA |
| 7–8 | Release factor in A site reads UGA; water cuts the chain from tRNA-Ala |  |  |  |
>
> The released chain is **Met–Phe–Ala**: 3 amino acids (4 codons − 1 stop), first Met, last Ala. Frame 3 is a translocation, so every tRNA moves one slot and the chain hops from the A-site tRNA to the P-site tRNA. Frame 5's chain gets longer on the right because each new amino acid joins at the carboxyl end.

> [!question] Faded Step B  
> A drug blocks **only translocation** (step 3 of the cycle). Peptide bond formation still works. Using the same mRNA, say where the ribosome freezes. Give the contents of the E, P, and A sites and the chain. Say whether a new charged tRNA can enter, and what a second ribosome loaded behind it can do.

> [!check]- Answer & Why  
> The ribosome freezes at **frame 2**, right after the first peptide bond.
>
> - **E:** none. **P:** empty tRNA-Met. **A:** tRNA-Phe holding **Met–Phe**. The codon in the A site is still UUC.
> - **New tRNA?** No. The A site is still occupied by tRNA-Phe, and without translocation it never frees up, so tRNA-Ala can't enter.
> - **The ribosome behind it** can load and move up to its trailing edge, but it can't pass the stalled one. The mRNA is blocked and the polysome queues up behind the stall.
> - **Consequence:** the chain is stuck at two amino acids, nothing is released, and the stalled ribosomes can't be reused. Blocking any single stage halts the whole cycle, because the next step needs the previous one's product.

### Boundary Conditions & Failure Modes

**When the tracing procedure is reliable.** It works whenever the mRNA's start codon is known, the reading frame is set there, and the right charged tRNAs are available.

**Where it breaks or needs adjusting:**

| Situation | What changes |
| --- | --- |
| Bacteria vs. eukaryotes (initiation) | Bacteria use the ribosome-binding site. Eukaryotes usually scan from the 5' cap, so an uncapped eukaryotic mRNA is poorly translated. |
| Bacterial coupling | A bacterial cell has no nucleus, so ribosomes can load onto the 5' end of an mRNA while RNA polymerase is still transcribing its 3' end. Eukaryotes finish capping, splicing, and the tail in the nucleus first, so translation comes after export. |
| More than one AUG | Only the AUG chosen by the ribosome-binding site or the scan is the start. An internal AUG is read as an ordinary Met codon. |
| A needed tRNA is missing or uncharged | The A site waits. The trace's "tRNA arrives" frame doesn't happen until a correctly charged tRNA shows up. |
| Wobble pairing | The table lists exact pairs. Real cells have fewer tRNA types than codons, so one anticodon may read more than one codon (last unit's wobble). The chain written from the codon table is unchanged. |
| Selective drugs | Bacterial and eukaryotic ribosomes differ in structure. Some antibiotics, such as tetracycline, block aminoacyl-tRNA entry on bacterial ribosomes and spare ours. The same stalling logic applies once you know which stage is blocked. |

**Speed (illustrative).** A bacterial ribosome adds roughly 15 amino acids per second. A 300-codon coding region therefore takes about $300 \div 15 = 20$ seconds to finish. Eukaryotic ribosomes are slower.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Exit Check  
> Use the codon table from the Advance Organizer, with no further hints. The mRNA is **5'-AUG GGC AAA UAG-3'**.
>
> **1. Unassisted trace.** Stop the ribosome right after the **second peptide bond** and before the next translocation. State the contents of the E, P, and A sites and the chain.
>
> **2. Transfer to a new drug.** A drug lets the ribosome run normally up to the stop codon but **prevents the release factor from acting**. Predict what accumulates on the mRNA and why this harms the cell.
>
> **3. Transfer to counting ribosomes.** A bacterial mRNA has a 300-codon coding region. Ribosomes load onto it about once every 3 seconds, and each takes 20 seconds to finish. About how many ribosomes are on this mRNA at any moment once it is running steadily?

> [!check]- Answer & Why  
> **1.** *E:* tRNA-Met (empty). *P:* tRNA-Gly, empty. *A:* tRNA-Lys holding **Met–Gly–Lys**. The codon in the A site is AAA. Trace: initiation puts Met in the P site, then Gly enters and the chain becomes Met–Gly on tRNA-Gly in the A site. Translocation moves tRNA-Gly to P and tRNA-Met to E, then Lys enters and the second bond makes Met–Gly–Lys. By our convention tRNA-Met stays in the E site until the next translocation.
>
> **2. Ribosomes stall at the stop codon.** The stop codon sits in the A site and the finished chain stays attached to the P-site tRNA. No chain is released, so the cell makes no finished protein from these mRNAs. Each stalled ribosome stays on the mRNA instead of separating, so the cell's pool of free ribosomes shrinks and other mRNAs get translated less. Ribosomes behind the stalled one queue up.
>
> **3. About 6–7.** The expected count is rate × time: loading rate $\frac{1}{3}$ ribosome per second times 20 seconds is $\frac{20}{3} \approx 6.7$. The number fluctuates around that value from moment to moment, because loading is a chance process. The answer also confirms Misconception 2: many ribosomes work on one mRNA together.

### Retention Anchors

**Decision triggers** (if you see this, do this):

- *A trace question →* write the E/P/A table and move one event at a time: enter, bond, shift.
- *A stop codon in the A site →* a release factor acts, not a tRNA. Hydrolysis frees the chain.
- *A drug question →* name the blocked stage first, then ask what the next step needed from it.
- *"Which AUG?" →* the ribosome-binding site (bacteria) or the scan from the 5' cap (eukaryotes) decides, not any AUG.

**Invariants:**

- The ribosome reads the mRNA 5'→3', one codon per cycle.
- At most three tRNAs are on the ribosome at once.
- After a bond, the chain is on the A-site tRNA. After translocation, it is on the P-site tRNA.
- Chain length = number of codons − 1 stop, counting the start codon.
- The chain grows by adding amino acids at its carboxyl end.

**Common error traps:**

| Trap | Fix |
| --- | --- |
| "The stop codon recruits a tRNA with a special amino acid." | No such tRNA exists. A release factor does the job. |
| "One mRNA, one ribosome at a time." | A polysome has many ribosomes, each at a different step. |
| "The chain stays on the same tRNA the whole time." | It moves to the A-site tRNA at each bond and to the P site at each shift. |
| "The initiator tRNA enters the A site like the others." | It enters the P site directly. |

The released chain is a plain string of amino acids. The next unit, ch04.it04, follows what that string becomes.
