## Reading a Gene: Promoter to Terminator

### Advance Organizer

**Where this sits.** Information flows DNA → RNA → protein. This unit covers the first arrow and answers three questions about any bacterial gene: **where does copying start, which way does it go, and where does it stop?**

**Two refreshers**

- **Enzymes:** an enzyme is usually a protein whose shaped active site holds specific molecules in position and speeds a specific reaction.
- **Template strand:** RNA is built antiparallel and complementary to the DNA *template strand*, so it reads like the other (*coding*) strand, with U in place of T.

**Terms used below**

| Term | Plain meaning |
| --- | --- |
| RNA polymerase | The enzyme that builds RNA by copying DNA |
| Transcription / transcript | The copying process / the RNA it produces |
| bp / nt | Base pair (double-stranded length) / nucleotide (single-stranded length) |
| NTP | RNA building block carrying three phosphates (ATP, UTP, GTP, CTP) |
| +1 | The DNA position that gives the RNA its first nucleotide |
| Downstream / upstream | The direction transcription travels / the opposite direction |

Positions downstream of the start are numbered +1, +2, +3. Positions upstream are −1, −2, −3. There is no position 0.

> [!question] Entry Prediction  
> Coding strand of a bacterial gene, 5'→3':
>
> `TTGACA` (17 bp) `TATAAT` (6 bp) `ACGGAGCATGGC...`
>
> 1. Where does the RNA begin: at `TTGACA`, at `TATAAT`, at the `A` after the 6 bp, or at `ATG`?
> 2. If the DNA from `TTGACA` through `TATAAT` were cut out, turned around, and pasted back, what would happen to this gene's RNA?
>
> Commit to both answers before continuing.

> [!check]- Answer & Why
>
> 1. **At the `A` after the 6 bp.** `TTGACA` and `TATAAT` are landing signals that position the polymerase. It starts copying a short, set distance downstream of them. `ATG` lies further inside the RNA.
> 2. **The gene's RNA is no longer made from this signal.** The landing signals now point the other way, so the polymerase heads away from the gene.

### Concrete-to-Abstract Model

#### The anchor gene

This is **Gene A**, a short invented bacterial gene built for tracing. Real genes are usually hundreds to thousands of bp long.

| Region | Positions | Coding strand, 5'→3' | Copied into RNA? |
| --- | --- | --- | --- |
| Upstream DNA | −39 to −36 | `GCGC` | No |
| **−35 box** | −35 to −30 | `TTGACA` | No |
| Spacer (17 bp) | −29 to −13 | `GGCTAGCGCCTGCTCGG` | No |
| **−10 box** | −12 to −7 | `TATAAT` | No |
| Gap (6 bp) | −6 to −1 | `GCGCCT` | No |
| Message region | +1 to +19 | `ACGGAGCATGGCTAAAGAA` | **Yes** |
| **Terminator** | +20 to +41 | `GCCGCC TTCG GGCGGC TTTTTT` | **Yes** |
| Downstream DNA | +42 onward | `CAGTA` | No |

(Spaces in the terminator only mark its parts. The DNA is continuous.)

```mermaid
flowchart LR
    A["−35 box"] --- B["17 bp spacer"] --- C["−10 box"] --- D["6 bp gap"] --- E["+1 to +19<br/>message region"] --- F["+20 to +41<br/>terminator"] --- G["downstream DNA"]
    E ==> R["RNA: +1 through +41"]
    F ==> R
```

#### Concept 1: The promoter sets the start site and the direction

The **promoter** is the stretch of DNA where RNA polymerase docks to begin. In a typical bacterial promoter, its two key parts are the −35 and −10 boxes.

Bacterial polymerase has a **core enzyme**, which builds RNA, plus a detachable protein called a **sigma factor**, which finds promoters. Sigma has one part whose shape and charge fit the −35 box and another that fits the −10 box.

- **Start site:** docking at both boxes places the active site at a set distance downstream, so copying begins at +1.
- **Direction:** the two boxes are different sequences in a fixed order and orientation. Sigma fits only one way around, so the polymerase faces one way.
- **Opening the DNA:** the −10 box is rich in A–T pairs, which are relatively easy to separate. This helps the polymerase open the double helix there.

`TTGACA` and `TATAAT` are **consensus sequences**: the most common base at each position across many promoters read by the main *E. coli* sigma factor. Real promoters often differ by a few bases. Closer matches, with about 17 bp between boxes, generally support more frequent starts, although other factors also matter.

**What flipping does.** A turned-around segment is read as its *reverse complement* (swap each base for its partner, then reverse the order).

|  | Top strand, left → right | Which way the polymerase goes |
| --- | --- | --- |
| Normal | `TTGACA` ... `TATAAT` | Right, into Gene A |
| Flipped | `ATTATA` ... `TGTCAA` | Left, away from Gene A |

After the flip, `TTGACA ... TATAAT` still exists, but on the **bottom** strand, read 5'→3' from right to left.

#### Concept 2: RNA polymerase starts without a primer

In *The Polymerase Rulebook*, DNA polymerase could only extend an existing free 3' hydroxyl. RNA polymerase is different at the start: it holds the first two NTPs against the template and joins them itself.

| Feature | DNA polymerase | RNA polymerase |
| --- | --- | --- |
| Needs a primer? | Yes | **No** |
| Growth direction | 5'→3' | 5'→3' |
| Template read | 3'→5' | 3'→5' |
| Building blocks | DNA triphosphates | NTPs |
| Opens the helix | Relies on helicase | Opens it itself |
| Amount copied | Whole chromosome | Selected stretches |

After the first bond, every step is the same: the 3' hydroxyl of the growing RNA joins the next NTP, and two phosphates are released. The first nucleotide had nothing added before it, so a new bacterial transcript starts with **three phosphates** on its 5' end.

As the polymerase moves, it opens DNA ahead and lets it close behind, carrying a small "bubble" along. Only the newest 8–9 nt or so of RNA remain paired to the template. Sigma usually lets go once the RNA is about 10 nt long, and the core enzyme carries on.

#### Concept 3: The terminator stops transcription

A **terminator** is a sequence that makes the polymerase release the RNA. The type in Gene A works *after it has been copied into RNA*:

1. `GCCGCC` and `GGCGGC` are complementary when antiparallel. The RNA folds back and pairs with itself, forming a **hairpin** (a paired stem with a small loop).
2. The hairpin forms just behind the active site, stalls the polymerase, and disrupts its grip on the RNA.
3. At that moment the RNA is held to the template largely by a run of U–A pairs, which are unusually weak.
4. The RNA comes off, and the polymerase leaves the DNA.

#### The invariant

```mermaid
flowchart TD
    A["Sigma + core enzyme recognize −35 and −10"] --> B["DNA opens near −10"]
    B --> C["Two NTPs joined at +1, no primer"]
    C --> D["RNA grows 5' to 3'; sigma usually leaves"]
    D --> E["Terminator RNA forms a hairpin"]
    E --> F["Weak U–A pairing gives way"]
    F --> G["RNA and polymerase released"]
```

**The promoter is read as DNA and decides where and which way. The terminator shown here acts as RNA and decides where to stop.**

### Worked -> Faded Practice + Misconception Repair

#### Worked example: read Gene A

| Step | Action | Why |
| --- | --- | --- |
| 1. Find the boxes | `TTGACA`, then `TATAAT` downstream of it | Their order and orientation show the direction: rightward here |
| 2. Check spacing | 17 bp between them | Both contacts of sigma must reach their boxes |
| 3. Mark +1 | Skip 6 bp after `TATAAT`; +1 is `A` | The docked enzyme's active site sits a set distance downstream |
| 4. Copy | Coding `ACGGAGC`, template 3'-`TGCCTCG`-5', RNA 5'-`ACGGAGC`-3' | RNA pairs with the template, so it matches the coding strand (T → U) |
| 5. Find the end | Inverted repeat followed by a T run | The RNA will form a hairpin followed by U's |
| 6. State the RNA | Runs from +1 to the last U at +41: **41 nt** | Boxes and gap lie upstream of +1, so they are absent |

`5'-ACGGAGCAUGGCUAAAGAAGCCGCCUUCGGGCGGCUUUUUU-3'`

**Exercise convention:** in this unit, +1 follows a 6 bp gap, and the RNA ends at the last U of the run. In real genes both positions can shift by a few nucleotides and are determined experimentally.

#### Faded example: finish Gene B

Coding strand, 5'→3' (spaces separate the parts):

`GGTA TTGACT ACGGCATCCGGCTGCAG TATAAT CCGTGC AGGCTCACAATGCCT CGCCGG TTCG CCGGCG TTTTTT GCAAT`

Steps already done:

1. The boxes are `TTGACT` (one base off consensus) and `TATAAT`. Direction is rightward.
2. The spacer is 17 bp.

> [!question] Your steps  
> 3. Which base is +1?  
> 4. Which sequences form the hairpin stem?  
> 5. Write the full RNA, 5'→3', and give its length.

> [!check]- Answer & Why  
> 3. **+1 is the `A` beginning `AGGCTC...`**, after the 6 bp gap `CCGTGC`. The promoter sets this position.  
> 4. **`CGCCGG` and `CCGGCG`** (`CGCCGG` and `CCGGCG` in RNA too, since neither contains T). They are reverse complements, so the RNA can fold back and pair them.  
> 5. `5'-AGGCUCACAAUGCCUCGCCGGUUCGCCGGCGUUUUUU-3'`, **37 nt**: 15 nt of message region plus 22 nt of terminator. Everything upstream of +1 and downstream of the last U is left out.

#### Misconception repair

**Wrong idea 1: "Transcription begins at the AUG."**

AUG is a three-letter signal used later, when protein is made from the RNA. RNA polymerase does not use it as a start signal. In Gene A, the RNA starts at +1, while `AUG` occupies +8 to +10, so seven nucleotides precede it. Deleting the matching `ATG` from the DNA would leave the start at +1 and shorten the RNA from 41 to 38 nt.

*Boundary:* a few bacterial transcripts do begin directly with AUG. The promoter still set that start.

**Wrong idea 2: "The promoter is part of the protein-coding message."**

The promoter lies upstream of +1 in Gene A. Neither box appears in the 41 nt RNA, so neither can carry protein instructions from it. Deleting the promoter leaves every base of the message region intact, yet that RNA is no longer made. The promoter is the **signal to copy**, not the copied message.

A gene's full functional stretch of DNA can include signals that never appear in its RNA.

#### Where this model applies and where it breaks

| Situation | What changes |
| --- | --- |
| Other bacterial promoters | The same core enzyme can pair with **different sigma factors**, which recognize different sequences. The −35/−10 consensus above applies to the main *E. coli* sigma. |
| Other bacterial terminators | Some need a protein called **Rho**, which binds the RNA and pulls it free. Lacking a hairpin plus U run does not prove there is no terminator. |
| Eukaryotes | **Several RNA polymerases** divide the work: I makes most ribosomal RNA, II makes protein-coding transcripts, and III makes various small RNAs. They rely on **general transcription factors**, helper proteins that assemble at promoters. |
| Eukaryotic sequences | Do not search for bacterial −35/−10 boxes or assume the bacterial hairpin explains stopping. |
| Neighboring genes | Different genes on one chromosome can use different strands as templates. Each promoter's orientation determines the choice locally. |

### Exit Check (Production & Transfer)

Answer without looking back.

**Gene C**, bacterial DNA, coding strand 5'→3' (spaces separate the parts):

`CATGCC TTGACA CGCTGGACCGTCAGCCG TATGAT CGGCTC GTTCAGGAGATACCATGAGC GGGCGC GAAA GCGCCC TTTTTT GACTG`

> [!question] 1. Produce  
> Mark the direction, +1, and the end of transcription. Write the RNA and its length. Does the `ATG` near the far left appear in it?

> [!check]- Answer & Why
>
> - **Direction:** rightward, because `TTGACA` then `TATGAT` (one base off consensus) reads 5'→3' on this strand.
> - **+1:** the `G` beginning `GTTCAG...`, after the 6 bp gap `CGGCTC`.
> - **End:** the last T of `TTTTTT`, position +42.
> - **RNA:** `5'-GUUCAGGAGAUACCAUGAGCGGGCGCGAAAGCGCCCUUUUUU-3'`, **42 nt**.
> - **Left-hand `ATG`:** absent. It is upstream of +1. The `AUG` inside the RNA is at +15 to +17 and did not set the start.

> [!question] 2. Transfer  
> Predict the effect of each change separately, and give the cause. Assume there is no other promoter or terminator nearby.
>
> a. Delete everything from the −35 box through the −10 box.  
> b. Cut out the −35 box through +1, turn it around, and paste it back.  
> c. Delete only the `TTTTTT`.

> [!check]- Answer & Why
>
> - **a. No Gene C transcript** in this model. Sigma has no docking site, so the polymerase is not positioned to start, even though the message region is intact.
> - **b. No Gene C transcript.** The boxes now read 5'→3' on the other strand, so the polymerase travels left, using the former coding strand as template and copying the DNA on that side.
> - **c. A longer RNA (read-through).** The hairpin can still form and may pause the polymerase, but the weak U–A stretch is gone, so the RNA tends to stay attached and copying continues into downstream DNA. The start site is unchanged.

> [!question] 3. Explain  
> A classmate says: "The promoter is RNA polymerase's primer." Correct this causally.

> [!check]- Answer & Why  
> A **primer** is a short strand with a free 3' hydroxyl that gets extended and becomes attached to the new chain. A **promoter** is a DNA docking signal: it positions and orients the polymerase, contributes no nucleotide to the RNA, and offers no 3' end to extend. RNA polymerase needs no primer because it can join the first two NTPs itself.

> [!question] 4. Boundary  
> Unchanged Gene C DNA is placed in a human cell nucleus. Should you expect the same start and stop?

> [!check]- Answer & Why  
> **No.** The −35 and −10 boxes are recognized by a bacterial sigma factor. Human polymerases depend on their own promoter sequences and general transcription factors, and they do not necessarily respond to this bacterial terminator in the same way. The DNA's base-pairing rules carry over, but the proteins that read its control signals differ.

### Retention Anchors

**Core primitives**

- **Promoter:** DNA signal that sets the start site and direction.
- **RNA polymerase:** starts without a primer and grows RNA 5'→3'.
- **Terminator:** sequence that causes release of the RNA.

**Causal edges**

- Sigma fits the two boxes one way → polymerase is positioned and oriented → copying starts at +1.
- Promoter deleted → no docking → no transcript from it.
- Promoter flipped → polymerase travels the opposite way.
- RNA hairpin + weak U–A pairing → release.
- Terminator lost → read-through.

**Boundary conditions**

- −35/−10 describes promoters for a main bacterial sigma factor, not all genes.
- Not every bacterial terminator is a hairpin plus U run.
- Eukaryotes use several polymerases plus general transcription factors.

**One-line reading rule:** find the promoter, follow its direction, start at +1 (not at AUG), and stop at the terminator.
