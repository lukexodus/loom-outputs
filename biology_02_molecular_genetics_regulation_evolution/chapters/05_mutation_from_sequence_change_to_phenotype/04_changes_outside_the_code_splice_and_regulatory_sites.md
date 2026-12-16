## Changes Outside the Code: Splice and Regulatory Sites

### Advance Organizer

**Where you are:** Chapter 5, Mutation: From Sequence Change to Phenotype (Unit 27 of 49). You have traced what substitutions, insertions and deletions do to codons. Now you will look at DNA that the ribosome normally never reads.

**What you bring:**

- **Promoter to terminator:** the promoter sets where transcription starts and in which direction, and the terminator marks where it ends.
- **RNA processing:** in eukaryotes the first RNA copy gets a 5' cap and a poly-A tail, and splicing removes **introns** and joins **exons**.
- **Insertions and deletions:** adding or removing a number of coding letters that is not a multiple of 3 shifts the reading frame, often creating an early stop.

**The problem this unit solves:** given a changed DNA letter, will the protein's amino-acid order change, its amount, both, or neither?

> [!question] Entry Prediction  
> One DNA letter changes in a part of a gene that is normally **never translated into amino acids**. Which do you predict?
>
> A. It cannot affect the protein.  
> B. It can affect only how much protein is made.  
> C. It can affect the amount or the amino-acid order, depending on what that DNA does.
>
> Commit to a letter and give one reason.

> [!check]- Answer & Why  
> **C.** DNA can matter without being translated. Some untranslated letters help the cell decide *where to start making RNA*. Others tell it *where to cut and join RNA*. Changing the first kind can change amount. Changing the second kind can change which letters the ribosome eventually reads.

---

### Concrete-to-Abstract Model

#### A real case first

The human β-globin gene encodes one of the protein chains of hemoglobin. β-thalassemia is a blood disorder in which too little normal β-globin is made. Two of its known causes are single-letter changes outside the codons:

- A change in the promoter lowers how much RNA is made.
- A change at the first letter of an intron disrupts normal splicing.

#### A gene map you can trace

The toy gene below is much shorter than a real one. The sequences are the **coding strand**, so the mRNA reads the same with U in place of T.

```mermaid
flowchart LR
    P["Promoter<br/>TATAAA"] --> E1["Exon 1<br/>ATG GCT AAA"]
    E1 --> I1["Intron 1<br/>GTAAGTCCTTTCAG"]
    I1 --> E2["Exon 2<br/>GAA TGG CTG"]
    E2 --> I2["Intron 2<br/>GTAAGTTGACTTTCAG"]
    I2 --> E3["Exon 3<br/>TCA CGT TAA"]
```

`TATAAA` is called a **TATA box**. It is a short sequence in many (not all) eukaryotic promoters that helps position the transcription machinery.

Almost every intron **begins with GT and ends with AG** (GU and AG in the RNA). These border letters are part of the **splice sites**, the signals that mark where to cut. Real splicing also needs other signals nearby.

#### Codon table for this unit (mRNA letters)

| Codon | Meaning | Codon | Meaning |
| --- | --- | --- | --- |
| AUG | Met (start) | CCA | Pro |
| GCU, GCA | Ala | CAU | His |
| AAA, AAG | Lys | UCA, AGU | Ser |
| GAA | Glu | CGU | Arg |
| GAC | Asp | AUA | Ile |
| UGG | Trp | UUC | Phe |
| UGC | Cys | UAA, UGA | Stop |
| CUG, CUA | Leu |  |  |

**Normal result:** splicing joins exons 1, 2 and 3.

`AUG GCU AAA | GAA UGG CUG | UCA CGU UAA` → **Met-Ala-Lys-Glu-Trp-Leu-Ser-Arg**

#### Two new ideas

A **splice-site mutation** changes a signal used for cutting and joining. The intron letters themselves are not normally translated, but the change alters *which letters end up in the mRNA*. Three common outcomes are:

- **Exon skipping:** an exon is left out along with its neighboring introns.
- **Intron retention:** an intron stays in the mRNA.
- **Cryptic site use:** the machinery cuts at a nearby look-alike signal that it normally ignores.

A **regulatory mutation** changes *how much* gene product is made, not the instructions for amino-acid order. In this unit the example is a promoter mutation. It may lower the amount, raise it, or have no detectable effect.

#### The invariant: a gene-map consequence checklist

Ask **all** of these for every edit, because one edit can do two things.

```mermaid
flowchart TD
    A["DNA edit: locate it on the gene map"] --> B["1. Making RNA<br/>Could it change how much RNA is made?"]
    B --> C["2. Splicing<br/>Could it change which pieces are joined?"]
    C --> D["3. Codons<br/>Translate the final mRNA.<br/>Did the amino-acid order change?"]
    D --> E["4. Verdict<br/>Sequence, amount, both,<br/>or neither predicted"]
    E --> F["5. Evidence<br/>What measurement would test it?"]
```

In the verdict:

- **Sequence** means this gene copy now yields protein with a different amino-acid order, including a shorter one.
- **Amount** means the total quantity of protein made from this gene copy changes.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: three edits, each made separately

**Edit 1, promoter: `TATAAA` → `TGTAAA`**

1. **Making RNA:** the edit is in a sequence that helps transcription start. A likely result is that transcription starts less often, so less RNA is made.
2. **Splicing:** no splice signal is touched.
3. **Codons:** the promoter is not part of the mRNA's coding letters, so the order stays Met-Ala-Lys-Glu-Trp-Leu-Ser-Arg.
4. **Verdict:** **amount** (predicted lower), sequence unchanged.
5. **Evidence:** compare the quantity of mRNA and protein from the normal and edited copies.

**Edit 2, splice border: first G of intron 2 → A (`GT...` → `AT...`)**

1. **Making RNA:** the promoter is intact.
2. **Splicing:** the signal at the downstream border of exon 2 is damaged. The machinery may then fail to recognize exon 2 and join exon 1 directly to exon 3.
3. **Codons (if exon 2 is skipped):** `AUG GCU AAA | UCA CGU UAA` → **Met-Ala-Lys-Ser-Arg**. Exactly 9 letters were lost, a multiple of 3, so this is an in-frame deletion of Glu-Trp-Leu.
4. **Verdict:** **sequence** changes. The effect on total amount cannot be read from this map.
5. **Evidence:** sequence the mature mRNA. This is essential, because the map alone does not say which splicing outcome will occur.

**Edit 3, exon: `TGG` → `TGC` in exon 2**

1. **Making RNA:** no predicted change.
2. **Splicing:** the edit is away from the last letters of the exon, so no change is predicted.
3. **Codons:** UGG (Trp) becomes UGC (Cys), a missense substitution.
4. **Verdict:** **sequence**.
5. **Evidence:** determine the protein's amino-acid order.

#### Faded step: the other splicing outcome

> [!question] Complete the trace  
> Use Edit 2 again, but now the mRNA analysis shows that **intron 2 is retained**. Intron 1 is removed normally.
>
> 1. The mRNA reads: `AUG GCU AAA GAA UGG CUG ___ ___ ___ ...`
> 2. The protein is: Met-Ala-Lys-Glu-Trp-Leu-___
> 3. Compare it with the normal protein. Is equal length enough to call it unchanged?

> [!check]- Answer & Why
>
> 1. The next codons are **AUA AGU UGA**. These are the first letters of the edited intron, which now remain in the message.
> 2. **Met-Ala-Lys-Glu-Trp-Leu-Ile-Ser**, then UGA stops translation. The ribosome never reaches exon 3's codons.
> 3. **No.** Both proteins have 8 amino acids, but the last two differ (Ile-Ser instead of Ser-Arg). Compare the order, not only the length.
>
> The same DNA edit can lead to different proteins depending on how the RNA is actually spliced.

#### Misconception repair

**Misconception 1: "Only changes inside protein-coding sequence can affect phenotype."**

Edit 2 lies in an intron, yet it changes the protein. Edit 1 lies in the promoter, yet it can change how much protein exists. Either could affect **phenotype**, the observable traits. "Not translated" is different from "has no job."

**Misconception 2: "A promoter mutation changes the protein's amino-acid sequence."**

The ribosome builds protein from mRNA codons. Edit 1 changes a signal for making that mRNA, while the codons stay the same. Fewer copies of a normal protein are not the same thing as an altered protein.

#### Boundary conditions

- **Many noncoding changes have no detectable effect.** Changing a C in the middle of intron 1 would most likely leave splicing and protein unchanged. It could still matter if it disrupted a needed signal or created a new splice site.
- **Position suggests a hypothesis but does not prove function.** Measurements test it.
- **"Silent" is a statement about the codon table.** Some synonymous substitutions in exons disrupt splicing, especially near exon borders.
- **An early stop can also lower amount.** Cells destroy many, though not all, mRNAs that carry a premature stop, so an edit may change both sequence and amount.
- **A protein prediction is not a trait prediction.** Body cells usually carry two copies of a gene, and this checklist describes only the edited copy. A sequence change may or may not produce a noticeable trait.

---

### Exit Check (Production & Transfer)

Work without looking back at the examples. You may use the codon table.

> [!question] 1. Causal explanation  
> Explain why a one-letter intron change can alter amino-acid order, while a one-letter promoter change that lowers transcription does not. Trace each from DNA to RNA to protein.

> [!check]- Answer & Why  
> **Intron change at a splice site:** DNA edit → the RNA copy carries a damaged splice signal → different pieces are joined, or an intron stays in → the ribosome reads different codons → amino-acid order can change.
>
> **Promoter change that lowers transcription:** DNA edit → transcription starts less often → fewer mRNAs, each with the same codons → less protein with the same amino-acid order.
>
> The key difference is whether the edit changes **what the mRNA says** or **how many copies are made**. An intron change away from important signals may do neither.

> [!question] 2. Transfer to a new gene
>
> 
>
```
Promoter -- Exon 1 -- Intron 1 -- Exon 2 -- Intron 2 -- Exon 3
            ATGCCA    GT...AG     GACTTCAAGG GT...AG    CATGCTGAATAA
```
>
> Exons are not required to end between codons. Join them first, then divide into codons. Letters after the first in-frame stop are not translated.
>
> First, write the normal protein. Then classify each separate edit as **sequence, amount, both, or neither predicted**, and state your confidence or the evidence you need.
>
> - **W:** a promoter edit. Measurements show one third as much mRNA and protein as normal.
> - **X:** the first G of intron 2 becomes A. The mature mRNA lacks exon 2, and much less total protein is made from this copy. Write the new protein.
> - **Y:** in exon 2, the codon AAG becomes AAA.
> - **Z:** one letter changes deep inside intron 1. No other data are available.

> [!check]- Answer & Why  
> **Normal:** `AUG CCA GAC UUC AAG GCA UGC UGA` → **Met-Pro-Asp-Phe-Lys-Ala-Cys**.
>
> **W: amount.** The measurements show less product, and a promoter edit leaves the codons unchanged.
>
> **X: both.** Joining exon 1 to exon 3 gives `AUG CCA CAU GCU GAA UAA` → **Met-Pro-His-Ala-Glu**. Exon 2 has 10 letters, which is not a multiple of 3, so skipping it shifts the frame and here produces an earlier stop. The sequence verdict follows from the mRNA result. The amount verdict comes from the protein measurement and could not be read from the map.
>
> **Y: neither predicted by the codon table, but not proven.** AAG and AAA both encode Lys. However, the changed letter is next to the end of exon 2, so it could disturb splicing. Sequence the mRNA and measure the amount before concluding that there is no effect.
>
> **Z: neither predicted, with uncertainty.** Most such changes are unlikely to hit a needed signal, but location alone cannot rule out a new or disrupted splice signal. Check the mRNA.
>
> **If you missed X**, rejoin the letters before grouping them into threes. **If you marked Y or Z as certainly harmless**, revisit the difference between a prediction and evidence.

---

### Retention Anchors

**Core primitives**

- **Splice-site mutation:** changes a cut-and-join signal, so the mRNA's contents can change.
- **Regulatory mutation:** changes the amount of product, not the amino-acid instructions.
- **Checklist:** making RNA → splicing → codons → verdict → evidence.

**Causal edges**

- Promoter edit → possible change in transcription → possible change in protein amount.
- Splice-signal edit → skipped exon, retained intron or cryptic site → different mRNA → possible change in protein sequence.
- Exon edit → check both the codon *and* splicing.

**Boundaries**

- Untranslated does not mean unimportant.
- Noncoding does not automatically mean harmful.
- Synonymous does not guarantee no effect.
- A DNA map gives predictions, and RNA and protein measurements test them.

**Next:** Loss or Gain of Function: The Sickle-Cell Chain follows one amino-acid change further, to what it does to a protein's behavior and beyond.
