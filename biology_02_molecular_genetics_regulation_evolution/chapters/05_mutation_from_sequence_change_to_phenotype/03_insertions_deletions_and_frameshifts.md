## Insertions, Deletions, and Frameshifts

### Advance Organizer

**Goal.** Given a small insertion or deletion, you will translate the changed message and say exactly how far the damage extends.

**Refresher: codons and reading frames (ch04.it01).** A ribosome reads messenger RNA (mRNA) in non-overlapping groups of three bases called **codons**. The start codon AUG fixes where the grouping begins, and no punctuation marks the later boundaries.

**Refresher: substitutions (ch05.it02).** A substitution swaps one base for another, so the number of bases stays the same and every codon boundary stays put.

**What is new here.** An **insertion** adds bases and a **deletion** removes them. Either one is often called an **indel**. Use this procedure when a small indel lies in the **coding sequence**, the stretch read as codons from the start codon to the stop codon.

**Codon table** (keep it handy; N means any of U, C, A, G):

| First base | Second U | Second C | Second A | Second G |
| --- | --- | --- | --- | --- |
| **U** | UUU, UUC Phe UUA, UUG Leu | UCN Ser | UAU, UAC Tyr UAA, UAG **Stop** | UGU, UGC Cys UGA **Stop** UGG Trp |
| **C** | CUN Leu | CCN Pro | CAU, CAC His CAA, CAG Gln | CGN Arg |
| **A** | AUU, AUC, AUA Ile AUG Met | ACN Thr | AAU, AAC Asn AAA, AAG Lys | AGU, AGC Ser AGA, AGG Arg |
| **G** | GUN Val | GCN Ala | GAU, GAC Asp GAA, GAG Glu | GGN Gly |

> [!question] Entry Prediction  
> Two copies of a 300-codon message are damaged near codon 10. Copy A loses **one** base. Copy B loses **three** neighboring bases. Which protein is likely to be more damaged? Commit to an answer and a reason.

> [!check]- Answer & Why  
> **Copy A, usually by far.** Counting lost bases suggests that three is worse than one. What matters more is what happens to the grouping. Losing three bases removes one codon's worth of letters, so later codons keep their boundaries. Losing one base shifts every later boundary, so nearly 290 codons are read differently, until a stop appears.

---

### Conceptual Why + Worked Example

#### Step 1: Delete one base

Here is the original mRNA, grouped from the start codon:

```text
Position:  123 456 789 ...
mRNA:      AUG GCU UCA CUG GCC UUG ACC GAA UAA
Protein:   Met Ala Ser Leu Ala Leu Thr Glu Stop
```

Now delete the **U at position 7**. Close the gap, then regroup from AUG.

```text
mRNA:      AUG GCU CAC UGG CCU UGA CCG AAU AA
Protein:   Met Ala His Trp Pro STOP
                   └── changed ──┘
```

- **Codons 1 and 2 are unchanged** because they are read before the ribosome reaches the edit.
- **Codon 3 onward is regrouped** because each later base has moved one place toward the start.
- **UGA now appears as codon 6.** These letters were present before, split between two codons. The new grouping brings them together.
- **The protein shrinks from 8 amino acids to 5**, and 3 of those 5 are wrong.

This is a **frameshift**: an indel that changes the grouping of all bases downstream of it (toward the 3' end). A stop codon that arrives earlier than the normal one is a **premature stop**. When a frameshift creates it after the edit, it is a **downstream premature stop**.

**Why do stops tend to appear soon?** Three of the 64 codons are stops. If shifted codons were random, about 1 in 21 would be a stop. Real sequences are not random, so treat this as a rough guide and always translate.

#### Step 2: Delete three bases from the same message

Delete **U, C, A at positions 7–9**.

```text
Original:  AUG GCU UCA CUG GCC UUG ACC GAA UAA
Deleted:   AUG GCU --- CUG GCC UUG ACC GAA UAA
Protein:   Met Ala     Leu Ala Leu Thr Glu Stop
```

Only serine is missing. This is an **in-frame deletion**: the number of bases removed is a multiple of three, so the downstream grouping is preserved. An **in-frame insertion** follows the same rule for added bases.

#### The procedure

```mermaid
flowchart TD
    A[Small insertion or deletion] --> B{Inside the coding sequence?}
    B -- No --> C[No codon grouping is shifted by this rule]
    B -- Yes --> D{Net length change a multiple of 3?}
    D -- Yes --> E[In-frame: translate the junction, then check that later codons match]
    D -- No --> F[Frameshift: regroup everything downstream]
    E --> G[Read to the first stop codon]
    F --> G
    G --> H[Report unchanged part, changed part, and protein length]
```

1. **Locate** the edit. Is it inside the coding sequence?
2. **Count** the net change (bases added minus bases removed).
3. **Rewrite** the mRNA with the edit.
4. **Regroup** from the original start codon.
5. **Translate** until the first stop codon.
6. **Compare** with the original protein.

If you are given the DNA **coding strand**, write U for every T to get the mRNA.

#### Step 3: The CFTR three-base deletion

The **CFTR** gene encodes a channel protein that lets chloride ions cross cell membranes. Variants in this gene cause cystic fibrosis. The most common one removes three bases, CTT, from the DNA coding strand. In mRNA letters that is CUU.

```text
Codon number:   505 506 507 508 509 510
Normal mRNA:    AAU AUC AUC UUU GGU GUU
Normal protein: Asn Ile Ile Phe Gly Val
                          ^ ^^
                    deleted: C (from 507) + UU (from 508)

Variant mRNA:   AAU AUC AUU     GGU GUU
Variant protein:Asn Ile Ile     Gly Val
```

- **The deletion straddles two codons.** It takes one base from codon 507 and two from codon 508.
- **The leftover bases join** (AU from codon 507 and U from codon 508) to make AUU.
- **AUU still means isoleucine**, the same as the original AUC.
- **The net result is the loss of one phenylalanine** (Phe508). The frame is intact from there on. The variant is called **F508del**.

**In-frame does not mean harmless.** Without Phe508, the CFTR protein tends to fold incorrectly. The cell's quality-control system destroys most of it, so little reaches the cell surface. A person with this variant on both homologous chromosomes has cystic fibrosis. A person with one such copy and one normal copy typically does not.

> [!question] Misconception Check  
> A classmate says: "Every insertion or deletion causes a frameshift, and a frameshift changes just the amino acid where the edit happened." Correct both claims using the examples above.

> [!check]- Answer & Why  
> **First claim: false.** Deleting UCA, or the CUU in CFTR, changes the length by three and leaves downstream grouping intact. Only a net change that is *not* a multiple of three shifts the frame.
>
> **Second claim: false.** Deleting one U changed codons 3, 4 and 5 and turned codon 6 into a stop. A base has no fixed codon membership. Its group depends on how many bases lie between it and the start codon.

---

### Faded Example

Original:

```text
mRNA:     AUG CCU AAG UUG GCA CAU GAA UAA
Protein:  Met Pro Lys Leu Ala His Glu Stop
```

> [!question] Part A: insertion  
> Insert one **G** after position 6 (between codons 2 and 3). Fill the blanks.
>
> 1. Net change = ___, so this is ___.
> 2. Regrouped mRNA: AUG CCU ___ ___ ___ ___ ___ ...
> 3. Protein: Met Pro ___
> 4. The stop is now codon number ___, compared with codon ___ originally.

> [!check]- Answer & Why
>
> 1. Net change = +1. This is not a multiple of 3, so it is a **frameshift**.
> 2. `AUG CCU GAA GUU GGC ACA UGA AUA A`
> 3. **Met Pro Glu Val Gly Thr**, then stop.
> 4. Codon **7**, compared with codon **8** originally.
>
> **Why it matters:** the protein is only one amino acid shorter (6 instead of 7), yet 4 of its 6 amino acids are wrong. Length alone can hide the damage.

> [!question] Part B: deletion  
> Starting again from the original, delete **positions 9, 10 and 11** (G, U, U).
>
> 1. Which codons does the deletion touch?
> 2. What new codon forms at the junction?
> 3. Write the protein.

> [!check]- Answer & Why
>
> 1. It touches codon 3 (its last base, G) and codon 4 (its first two bases, UU).
> 2. The remaining AA from codon 3 joins the G at position 12, giving **AAG** (Lys).
> 3. **Met Pro Lys Ala His Glu**, then stop.
>
> **Why:** three bases were removed, so the frame is preserved. Although two codons were cut, the result is a clean loss of one leucine. You can know this only by translating the junction.

---

### Boundary Conditions & Failure Modes

| Situation | What goes wrong with the shortcut | What to do |
| --- | --- | --- |
| Net change is a multiple of 3 | "In-frame" gets read as "harmless" | Translate the junction. It can create a stop or remove an essential amino acid. |
| Frameshift near the normal end | "Frameshift" gets read as "whole protein ruined" | Count how many codons actually lie downstream. |
| No stop appears before the old end | You assume every frameshift shortens the protein | Keep reading into the bases past the old stop. The protein can become **longer**. |
| Two indels close together | Each is judged alone | Add their net change. +1 and −1 together restore the frame after the second edit. |
| The start codon is deleted | There is no established starting point for regrouping | Do not apply the procedure as written. Normal translation initiation is disrupted. |
| Indel outside the coding sequence | You shift a frame that is not being read there | It **need not** shift any protein's frame. |

**About that last row.** Some DNA is never read as codons: DNA between genes, the interior of introns (normally cut out of the RNA), and the **untranslated regions**, which are the stretches of mRNA before the start codon and after the stop codon. "No frameshift" does not prove "no effect." It only means this procedure cannot predict the effect. The next unit takes up changes outside the code.

**Sequence is not amount.** The procedure predicts which amino acids are specified. It does not tell you how much of the altered protein accumulates, because cells often degrade faulty messages or proteins.

---

### Exit Check (Unassisted Problem & Transfer)

Use the codon table, and cover the examples above.

```text
Position:  123 456 789 ...
mRNA:      AUG GAC UGG CAA GCU AGC AAA UUC UAG
```

> [!question] Unassisted Problem  
> First translate the original. Then, for each separate variant, state whether it is in-frame or a frameshift, write the protein, and say how far the damage extends.
>
> - **Variant 1:** insert A after position 9.
> - **Variant 2:** insert GGU after position 11.
> - **Variant 3:** delete positions 9, 10 and 11.

> [!check]- Answer & Why  
> **Original:** Met Asp Trp Gln Ala Ser Lys Phe, then stop.
>
> **Variant 1: frameshift (+1).**  
> `AUG GAC UGG ACA AGC UAG ...`  
> Met Asp Trp Thr Ser, then stop. The first three amino acids are unchanged, the next two are wrong, and a downstream premature stop removes the rest.
>
> **Variant 2: in-frame insertion (+3).**  
> `AUG GAC UGG CAG GUA GCU AGC AAA UUC UAG`  
> Met Asp Trp Gln **Val** Ala Ser Lys Phe, then stop. The insertion splits the CAA codon, but CAG still means Gln. One valine is added and everything downstream is unchanged.
>
> **Variant 3: in-frame deletion (−3) that creates a premature stop.**  
> `AUG GAC UGA ...`  
> Met Asp, then stop. The leftover UG joins the following A to form UGA. The frame is preserved, but translation ends at the junction.

> [!question] Transfer: a new situation  
> Use the same original message.
>
> 1. A cell's copy has position 10 (C) deleted. Translate as far as the sequence shown allows. What can you conclude about the protein's end?
> 2. A second copy has that same deletion **and** a G inserted after original position 18. Predict the protein and explain the extent of the damage.

> [!check]- Answer & Why  
> **1.** `AUG GAC UGG AAG CUA GCA AAU UCU AG`  
> Met Asp Trp Lys Leu Ala Asn Ser, followed by two leftover bases. No stop has appeared. The ribosome would continue into bases past those shown, so you cannot determine the protein's end without more sequence. It may well be longer than normal.
>
> **2.** `AUG GAC UGG AAG CUA GCG AAA UUC UAG`  
> Met Asp Trp **Lys Leu Ala** Lys Phe, then stop. The net change is −1 + 1 = 0. The frame is shifted only between the two edits and is restored afterward. Codons 4–6 are wrong, while codons 7 and 8 and the stop are normal. Whether the protein still works depends on how important that altered stretch is.

---

### Retention Anchors

**Decision triggers**

- See an indel? First ask: **is it in the coding sequence?**
- If yes, ask: **is the net change a multiple of three?**
- Then **translate to the first stop**, whatever the answer was.

**Invariants**

- Bases upstream of the edit keep their original grouping.
- A net change of 3, 6, 9 and so on preserves the frame downstream.
- Any other net change shifts it until a stop, unless a second indel restores it.

**Error traps**

- "Every indel is a frameshift." In-frame ones are not.
- "Only the edited amino acid changes." A frameshift regroups everything after it.
- "In-frame means mild." F508del shows otherwise.
- "No stop in view means no problem." Keep reading.
- "Fewer bases lost means less damage." One can be far worse than three.
