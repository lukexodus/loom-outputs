## Chapter 5 Synthesis: Mutation: From Sequence Change to Phenotype

This chapter follows one chain: **a DNA change arises → it alters an RNA or protein (or neither) → that may alter a trait.** Each link has to be checked, because one step does not guarantee the next.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Copying error or DNA damage<br/>(mutagens raise the rate)"] --> B["Lesion: outcome undecided"]
    B -->|"correct repair"| C["Original sequence restored"]
    B -->|"copied first, or repaired the wrong way"| D["Mutation: locked-in sequence change"]

    D --> W{"Which cell?"}
    W -->|"germline"| W1["Can pass to offspring"]
    W -->|"somatic"| W2["Passes only to descendant cells"]

    D --> L{"Where is the edit?"}
    L -->|"coding sequence"| S{"What kind of edit?"}
    L -->|"splice signal"| SP["mRNA contents may change"]
    L -->|"regulatory site"| R["Product amount may change"]
    L -->|"other noncoding"| N["May or may not matter"]

    S -->|"substitution"| SUB["Synonymous, missense or nonsense"]
    S -->|"indel, multiple of 3"| IF["Frame kept downstream"]
    S -->|"indel, not multiple of 3"| FS["Frame shifted downstream"]
    S -.->|"also check splicing"| SP

    SUB --> P["Protein: amount, shape or activity"]
    IF --> P
    FS --> P
    SP --> P
    R --> P
    N -.->|"test it"| P

    P --> F["No detectable change,<br/>loss of function, or gain of function"]
    F --> E["Conditions + cell type + other allele"]
    E --> PH["Phenotype"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Call it A when | Call it B when | Failure mode to avoid |
| --- | --- | --- | --- |
| **A: Lesion** vs **B: Mutation** | The damage or mismatch can still be corrected | The sequence change is locked in and copyable | Treating every damaged base as a mutation |
| **A: Germline** vs **B: Somatic** | The cell leads to gametes | The cell does not lead to gametes | Saying a new skin mutation passes to children |
| **A: Missense** vs **B: Nonsense** | A codon now means a different amino acid | A codon for an amino acid becomes a stop | Assuming nonsense is always worse |
| **A: Synonymous** vs **B: No effect** | The codon still means the same amino acid | RNA, protein and trait evidence show no detectable difference | Skipping the splicing check |
| **A: In-frame indel** vs **B: Frameshift** | The net change is a multiple of 3 | The net change is not a multiple of 3 | Judging severity by the number of bases |
| **A: Splice-site** vs **B: Regulatory** | A cut-and-join signal changes, so mRNA *contents* may change | A control sequence changes, so product *amount* may change | Looking only at codons |
| **A: Loss of function** vs **B: Gain of function** | Less of the normal job gets done | There is a new property or too much activity | Reading "gain" as "good for the organism" |
| **A: Genotype** vs **B: Phenotype** | You mean the DNA versions carried | You mean the trait that results under given conditions | Thinking a new condition must mean a new mutation |

### Interleaved Practice Set

Try each one before opening the answer. Use the routine: **locate, rewrite, look up, classify, then justify severity.**

> [!question] Problem 1: The damaged base  
> In a skin cell, one coding-strand codon reads 5′-CAG-3′. Chemical damage turns the C into U, which pairs like T. The cell copies its DNA before repairing it.
>
> Codons: CAG = Gln, UAG = stop.
>
> a) What can each of the two daughter DNA molecules carry?  
> b) Classify the resulting substitution.  
> c) Could the person's future children inherit it?

> [!check]- Answer & Why  
> **a)** The molecule built from the undamaged strand keeps the original C–G pair. The molecule built from the damaged strand gets an A opposite the U. After another round of copying, that position can become a locked-in T–A pair.
>
> **b)** The coding codon changes from CAG to TAG, so the mRNA reads UAG instead of CAG. Gln becomes stop: **nonsense**.
>
> **c)** No. A skin cell is **somatic**. Only its descendant cells can inherit the change.
>
> **Why it matters:** the damage came first, and copying before repair allowed it to become a mutation.

> [!question] Problem 2: Three bases or one?  
> A normal mRNA begins:
>
> 5′-AUG CUG AAC GUA GGC …-3′
>
> Variant A deletes the three bases AAC. Variant B deletes only the C at position 4.
>
> Codons: AUG = Met (start), CUG = Leu, AAC = Asn, GUA = Val, GGC = Gly, UGA = stop.
>
> Translate both. Which is likely to damage the protein more?

> [!check]- Answer & Why  
> **Variant A:** AUG CUG GUA GGC → Met–Leu–Val–Gly. One amino acid (Asn) is missing and the frame is preserved.
>
> **Variant B:** AUG UGA → Met, then **stop**. A one-base deletion shifts the frame and creates an immediate stop.
>
> **B is likely far worse**, although it removes fewer bases. Variant A still needs testing, because losing one amino acid can be serious, as F508del shows.

> [!question] Problem 3: Same gene, two different clues
>
> - **Variant X** changes CUG to CUA (both Leu) near the end of an exon. The mRNA from this allele is 120 nucleotides shorter than normal, matching the loss of that whole exon.
> - **Variant Y** changes the promoter. The mRNA has normal length and sequence, but there is only 30% as much of it from this allele.
>
> For each, explain the likely mechanism. What happens to the reading frame in X?

> [!check]- Answer & Why  
> **Variant X:** the codon change is synonymous, but the RNA evidence points to **disrupted splicing** that skips the exon. Because 120 is a multiple of 3, the downstream frame is preserved. If this is all coding sequence, the predicted protein lacks 40 amino acids.
>
> **Variant Y:** a **regulatory** change that likely lowers transcription. The protein's amino-acid instructions are unchanged, but less protein may be made.
>
> **Function:** both could cause loss of function, by different routes. Measuring protein amount and activity would test this.

> [!question] Problem 4: Did the mountain do it?  
> In the β-globin gene, a template-strand triplet reads 3′-CAC-5′ instead of the usual 3′-CTC-5′. A person with two copies of this allele has a painful episode at high altitude and says, "The low oxygen mutated my blood."
>
> Codons: GAG = Glu, GUG = Val.
>
> Classify the change and correct the claim.

> [!check]- Answer & Why  
> **Write the mRNA first.** The usual template 3′-CTC-5′ gives 5′-GAG-3′. The altered template 3′-CAC-5′ gives 5′-GUG-3′. Glu becomes Val: **missense**.
>
> **Correcting the claim:** low oxygen did not create this mutation. The person inherited two copies. Low oxygen changes hemoglobin's **shape**. The oxygen-free form with the Val knob can stick together into fibers, which stiffen red cells. Stiff cells can block capillaries and cause pain.
>
> This is an **environment-dependent** effect: the genotype stays the same while the conditions change the outcome.

### Novel Transfer Challenge

> [!question] The rabbit with cold-colored fur  
> Consider a simplified case. A rabbit has white fur on its body but dark fur on its ears, nose and feet, which are cooler than the rest of it. It has two copies of an allele with one amino-acid change in a pigment-making enzyme. The altered enzyme works when cool but fails at core body temperature.
>
> A researcher shaves a patch on its back and keeps that patch cool while the fur regrows. The new fur is dark.
>
> 1. What kind of substitution and what kind of functional change is this?
> 2. Did cooling mutate the skin cells? How do you know?
> 3. If this rabbit passes the allele to offspring, will they inherit the dark patch?
> 4. A different allele has a one-base deletion near the start of the same enzyme's coding sequence. Predict the fur of a rabbit with two copies, including a cooled patch.

> [!check]- Answer & Why  
> **1.** A **missense** change causing a **temperature-dependent loss of function**. The enzyme can do its job in cool tissue but not in warm tissue.
>
> **2.** Cooling gives no reason to suspect a new mutation. The same enzyme, made from the same allele, can now work. The pattern follows temperature, so this is an **environment-dependent phenotype**.
>
> **3.** No. Offspring can inherit the **allele** through germline cells, but not a patch produced by local cooling. Their fur will depend on both alleles they receive and on their skin temperature.
>
> **4.** A one-base deletion near the start causes a **frameshift**, which will probably produce an early stop or a badly altered protein. The expected result is white fur everywhere, **including the cooled patch**, because cooling cannot restore the missing part of an enzyme. This assumes no other enzyme can do the job. RNA, protein and activity measurements would test the prediction.

**Chapter takeaway:** for any mutation, ask *where it arose, what sequence changed, what happened to the RNA and protein, under which conditions that matters, and what evidence shows it.*
