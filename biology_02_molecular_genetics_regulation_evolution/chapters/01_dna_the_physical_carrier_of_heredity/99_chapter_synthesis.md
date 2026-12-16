## Chapter 1 Synthesis: DNA: The Physical Carrier of Heredity

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    subgraph U1["Unit 1: How we know DNA carries heredity"]
        G["Genotype: heritable instructions"]
        E["Environment"]
        P["Phenotype: observable traits"]
        T["Transformation: dead S material taken up by living R cells"]
        D["DNase destroys DNA, so transformation is lost"]
        PH["Phage infection: mostly DNA enters, new phage are made"]
        CARRIER["Conclusion: DNA is the carrier of heredity in cells"]
        G -->|"plus"| P
        E -->|"plus"| P
        T --> CARRIER
        D --> CARRIER
        PH --> CARRIER
    end

    subgraph U2["Unit 2: Nucleotides and the directional backbone"]
        N["Nucleotide: phosphate, deoxyribose, base"]
        BB["Backbone: phosphodiester links, 3' OH joined to 5' phosphate"]
        DIR["Strand has a direction: 5' end and 3' end"]
        SEQ["Sequence order distinguishes molecules"]
        N -->|"linked covalently"| BB
        BB --> DIR
        DIR --> SEQ
    end

    subgraph U3["Unit 3: The double helix"]
        BP["Base pairing: A-T has 2 H-bonds, G-C has 3 H-bonds"]
        AP["Antiparallel strands"]
        DUP["Stable duplex: pairing plus stacking"]
        TM["Tm rises with more G-C and more salt; falls with mismatches"]
        MELT["Melting separates strands, backbone stays intact"]
        BP --> AP
        AP --> DUP
        DUP --> TM
        DUP --> MELT
    end

    subgraph U4["Unit 4: Genes, chromosomes, information map"]
        CHR["Chromosome: one DNA molecule carrying many genes"]
        GENE["Gene: DNA region giving a functional RNA or protein"]
        RNA["Short-lived RNA copy"]
        PROT["Protein: codon order sets amino-acid order, which sets folding and function"]
        CHR --> GENE
        GENE -->|"read without destroying DNA"| RNA
        RNA -->|"codons read in threes"| PROT
    end

    CARRIER -->|"what is DNA made of?"| N
    SEQ -->|"how is sequence kept and read?"| BP
    DUP -->|"one strand fixes the other"| GENE
    DUP -.->|"next chapter: copying DNA"| REP["Replication"]
    PROT -->|"shapes traits"| P
    PROT -.->|"no arrow back into DNA"| GENE
```

**How to read the map:** Experiments show that DNA carries heredity. Its chemistry (nucleotides, backbone, direction) explains how it can hold ordered information. Base pairing explains how that information is stably held, recognized and copied. Genes are the regions that are read to build proteins, and proteins shape phenotype.

### Side-by-Side Discrimination Table

| Confusable pair | Use A when... | Use B when... | Failure mode to avoid |
| --- | --- | --- | --- |
| **Genotype** vs **Phenotype** | The question is about the heritable instructions (the sequence). | The question is about an observable trait (capsule, height, color). | Assuming genotype alone fixes every trait. Environment also shapes phenotype. |
| **Transformation** vs "**revival of dead cells**" | A heritable change appears in *living* cells after they take up genetic material. | Never. Dead cells stay dead. | Saying dead S bacteria came back to life. Living R cells were changed and passed it to descendants. |
| **Identification by destruction** vs **by labeling** | You remove a candidate (DNase, protease) and see whether the function is lost. | You tag a candidate (such as DNA or protein) and follow where it goes (phage). | Using protein's chemical variety as an argument. Experiments decide, not "variety." |
| **Backbone link** vs **base pair** | You mean the strong covalent phosphodiester bond holding each strand together. | You mean the weak hydrogen bonds holding the two strands together. | Thinking that melting cuts the backbone. It only separates the strands. |
| **5′ / 3′** vs **left / right** | You are naming sugar carbons (5′ phosphate end, 3′ hydroxyl end). | You are describing how the page is drawn. | Treating 5′ as "left." The drawing can be flipped, but the chemistry cannot. |
| **Linear strand** vs **circular strand** | There are 2 different ends and $n-1$ links. | There are no free ends and $n$ links. | Counting links wrongly. A circle has one more link than a line of the same length. |
| **A–T pair** vs **G–C pair** | The pair has 2 H-bonds, so it contributes less stability. | The pair has 3 H-bonds, so it contributes more stability. | Comparing G+C fractions without holding length, salt and pairing quality the same. |
| **Equal A/T and G/C amounts** vs **proof of two strands** | The numbers match what a two-stranded duplex predicts. | You need additional evidence (such as melting behavior) to be sure. | Treating equal amounts alone as proof. Single-stranded DNA does not have to match. |
| **Gene** vs **chromosome** vs **genome** | Gene: one DNA region that yields a functional RNA or protein. | Chromosome: one whole DNA molecule with many genes. Genome: one complete set of DNA instructions. | Thinking a human body cell has one genome. It has two (46 chromosomes in 23 homologous pairs). |
| **DNA → RNA → protein** vs **protein → DNA** | Information flows between nucleic acids, and from RNA to protein. | No arrow runs from protein sequence into DNA. | Lamarckian reasoning: "body changes from use are written back into DNA." |

### Interleaved Practice Set

> [!question] Problem 1: Two duplexes in a test tube  
> Two DNA duplexes have the same length and are in the same salt solution. Duplex X is 75% G+C and Duplex Y is 25% G+C.  
> (a) Which duplex has the higher $T_m$, and why?  
> (b) You now lower the salt in X's tube. What happens to X's $T_m$?  
> (c) When you heat X until it is fully single-stranded, has any phosphodiester link been broken?

> [!check]- Answer & Why  
> (a) **Duplex X.** G–C pairs have 3 hydrogen bonds, and A–T pairs have only 2, so more G–C usually means a more stable duplex that needs more heat to separate. This holds because length, salt and pairing quality are the same.  
> (b) **$T_m$ goes down.** Less salt means more repulsion between the negatively charged phosphate backbones, so the strands separate more easily.  
> (c) **No.** Melting separates the two strands by breaking weak hydrogen bonds. The strong covalent backbone links inside each strand stay intact.

> [!question] Problem 2: Dead S, living R, three tubes  
> Heat-killed S bacteria are broken open to make an extract. Each tube of extract is then mixed with living R bacteria: Tube 1 gets no treatment, Tube 2 is treated with DNase, and Tube 3 is treated with an enzyme that destroys protein.  
> (a) In which tubes would you expect S-type (capsule-forming) descendants?  
> (b) At the molecular level, what did DNase do to the extract?  
> (c) A classmate says "the dead S cells were brought back to life." Correct this.

> [!check]- Answer & Why  
> (a) **Tubes 1 and 3.** DNA is the transforming material, so destroying protein does not stop transformation. Tube 2 loses the ability to produce S descendants because its DNA is destroyed.  
> (b) DNase **cuts the backbone**, breaking the phosphodiester links (3′ hydroxyl joined to 5′ phosphate) between neighboring nucleotides, so the strands fall apart into fragments and cannot carry intact information.  
> (c) The dead cells stayed dead. **Living R cells took up S genetic material** and were changed. They made a capsule and passed that change to their descendants.

> [!question] Problem 3: Reading a short strand  
> A single strand is written 5′-GATTACA-3′.  
> (a) Write the partner strand in 5′→3′ form.  
> (b) How many backbone links does the single strand have if it is linear? What if its 7 nucleotides were joined into a circle?  
> (c) How many hydrogen bonds hold the full duplex together?  
> (d) Is the partner strand the same direction as the original on the page? Explain in terms of 5′ and 3′.

> [!check]- Answer & Why  
> (a) First complement each base: G→C, A→T, T→A, T→A, A→T, C→G, A→T gives CTAATGT. Then reverse it. The partner is **5′-TGTAATC-3′**.  
> (b) Linear: $n-1 = 6$ links. Circular: $n = 7$ links, with no free ends.  
> (c) The pairs are G–C, A–T, T–A, T–A, A–T, C–G, A–T. That is 2 G–C pairs (3 bonds each = 6) and 5 A–T pairs (2 bonds each = 10), so **16 hydrogen bonds**.  
> (d) The strands are **antiparallel**. The partner runs in the opposite 5′→3′ direction. "5′" and "3′" name sugar carbons, not left and right on the page.

> [!question] Problem 4: Evaluate three student claims  
> A student says:  
> **Claim A:** "This sample has A = T and G = C, so it is proven to be double-stranded DNA."  
> **Claim B:** "Nearly all human DNA codes for protein."  
> **Claim C:** "A marathon runner's strong leg muscles will be written back into her DNA and passed to her children."  
> Decide whether each claim is correct, and fix any that are wrong. Then answer: how many DNA molecules are in one human body cell?

> [!check]- Answer & Why  
> **Claim A: not proven.** Equal A/T and G/C amounts are *expected* in two-stranded DNA, but equal amounts alone do not prove two strands. Other evidence, such as melting behavior, is needed.  
> **Claim B: wrong.** Only about 1–2% of human DNA codes for protein.  
> **Claim C: wrong.** There is **no protein → DNA arrow**. Body changes from use are not written back into DNA, so they are not passed on this way. Information moves between nucleic acids, and from RNA to protein.  
> **Bonus:** A human body cell has 46 chromosomes, and each chromosome is one DNA molecule, so **46 DNA molecules** (23 homologous pairs, two genomes).

### Novel Transfer Challenge

> [!question] A microbe from a hot spring  
> A researcher studies a newly found microbe, "Strain Z," that grows well in a spring at about 90 °C. Her results:
>
> - Extract from heat-killed Strain Z, mixed with living non-heat-tolerant relatives, produces heat-tolerant descendants that pass the trait on. If the extract is first treated with DNase, no heat-tolerant descendants appear.
> - Strain Z's DNA is about 70% G+C. A purified sample shows A = 15%, T = 15%, G = 35%, C = 35%.
> - One lab member says: "The heat tolerance is in the genotype alone, so Strain Z will look and behave the same at any temperature."
>
> (a) What do the first results show, and what do they *not* show?  
> (b) Why might a high G+C content help the DNA stay paired at 90 °C, and what must be held the same for that comparison to be fair?  
> (c) What do the base percentages tell you, and what can't they prove?  
> (d) Evaluate the lab member's claim.  
> (e) A short stretch of Strain Z DNA reads 5′-GGCCA-3′ on one strand. Give its partner in 5′→3′ form and the number of hydrogen bonds in the duplex.

> [!check]- Answer & Why  
> (a) The extract carries a **heritable change** into living cells, which is transformation, and DNase destroying it points to **DNA as the transforming material**. It does *not* show that the dead cells came back to life. The living relatives were changed, and their descendants inherited the change.  
> (b) G–C pairs have 3 hydrogen bonds versus 2 for A–T, so high G+C generally gives a higher $T_m$, helping the duplex stay together at high temperature. The comparison is fair only if length, salt and pairing quality (no mismatches) are held the same.  
> (c) A = T and G = C is what a **two-stranded duplex predicts**, so the data are consistent with double-stranded DNA. Equal amounts alone **do not prove** it, because other evidence such as melting behavior would be needed.  
> (d) The claim is **wrong**. Genotype plus environment gives phenotype. The genotype supplies the heritable instructions, but temperature and other conditions can still change what is observed, so the microbe need not look or behave identically everywhere.  
> (e) Complement GGCCA to get CCGGT, then reverse it: **5′-TGGCC-3′**. The pairs are G–C, G–C, C–G, C–G and A–T, so 4 × 3 + 1 × 2 = **14 hydrogen bonds**.
