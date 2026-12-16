## Chapter 3 Synthesis: Transcription and RNA Processing

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    P["Promoter: DNA signal"] -->|"positions and orients"| POL["RNA polymerase starts at +1"]
    POL -->|"direction determines"| T["Which strand is the template"]
    T -->|"antiparallel pairing, U pairs with A"| RNA["RNA grows 5' to 3'"]

    RNA -->|"bacteria"| TERM["Terminator causes release"]
    TERM --> BM["mRNA, usually needs no splicing"]

    RNA -->|"eukaryotes"| PRE["pre-mRNA with exons and introns"]
    PRE --> CAP["Add 5' cap"]
    PRE --> SPL["Splice: remove introns marked GU to AG"]
    PRE --> TAIL["Cut RNA, then add poly-A tail"]
    REG["Regulator proteins"] -->|"influence splice site choice"| SPL

    CAP --> MM["Mature mRNA"]
    SPL --> MM
    TAIL --> MM

    BM --> NEXT["Next: read bases to specify a protein"]
    MM -->|"export from nucleus"| NEXT
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when... | Use the second when... | Failure mode |
| --- | --- | --- | --- |
| **Coding strand vs template strand** | You want to write the RNA quickly (copy it, T→U) | You want to check base pairing (RNA pairs with it) | RNA comes out complementary to what it should be |
| **Promoter vs +1 start site** | Asking where polymerase docks and which way it faces | Asking which base is first in the RNA | Treating the whole promoter as part of the transcript |
| **+1 vs AUG** | Finding where **transcription** starts | Finding where protein reading usually starts (next unit) | Cutting off the RNA's beginning by starting at AUG |
| **Promoter vs terminator** | Explaining why an RNA is or isn't started | Explaining why an RNA ends where it does | Predicting "no RNA" when the real result is a longer RNA |
| **Exon vs intron** | The segment stays in the mature RNA | The segment is transcribed, then removed | Thinking introns are never transcribed, or every exon is translated |
| **Cap vs poly-A tail** | Modified G joined backwards at the 5′ end | A's added at the 3′ end after cutting | Looking for a run of T's in the DNA to explain the tail |
| **RNA splicing vs DNA deletion** | Sequence is missing from the RNA only | Sequence is missing from the gene itself | Claiming alternative splicing changes the genome |

### Interleaved Practice Set

> [!question] Problem 1: Which way is it going?  
> A gene is transcribed **right to left**. This is part of its transcribed region:
>
> 
>
```plaintext
5'-GCTTACGGAT-3'
3'-CGAATGCCTA-5'
```
>
> (a) Which strand is the coding strand? (b) Write the RNA 5'→3'. (c) On which side of this segment is the promoter?
>
> > [!check]- Answer & Why  
> > **(a)** The **bottom** strand. Read right to left, it runs 5'→3', matching the gene's direction.
> >
> > **(b)** `5'-AUCCGUAAGC-3'`. Read the bottom strand from right to left and replace T with U.
> >
> > **(c)** To the **right**. The promoter is on the starting side of the gene.
> >
> > **Check:** this RNA pairs antiparallel with the top strand, which is the template.

> [!question] Problem 2: Count the message  
> A eukaryotic gene has this layout from +1 to the point where the RNA is cut:
>
> `Exon 1 (100 bp) - Intron 1 (400 bp) - Exon 2 (60 bp) - Intron 2 (300 bp) - Exon 3 (140 bp)`
>
> A tail of 200 A's is added, and all three exons are kept. How long is (a) the uncut-intron pre-mRNA before tailing, and (b) the mature mRNA, not counting the cap? (c) How long is this stretch of DNA afterwards?
>
> > [!check]- Answer & Why  
> > **(a)** 100 + 400 + 60 + 300 + 140 = **1,000 nucleotides**. Introns are transcribed.
> >
> > **(b)** 100 + 60 + 140 + 200 = **500 nucleotides**. Introns are removed, and the tail is added.
> >
> > **(c)** Still **1,000 bp**. Splicing changes the RNA, not the DNA.

> [!question] Problem 3: The missing stop signal  
> Two bacterial genes sit next to each other and **face each other**:
>
> 
>
```plaintext
promoter X → [ gene X ] terminator    [ gene Y ] ← promoter Y
```
>
> The terminator of gene X is deleted, and polymerase continues into gene Y. Does the extra part of X's RNA have the same sequence as Y's normal RNA?
>
> > [!check]- Answer & Why  
> > **No. It is complementary to it.**
> >
> > Losing the terminator causes read-through. The polymerase keeps its direction, so it keeps using the same DNA strand as its template. Because Y faces the opposite way, Y uses the **other** strand as its template.
> >
> > So the two RNAs copy opposite strands over the shared region. If X and Y had faced the same way, the extra sequence would have matched Y's RNA over that region.

> [!question] Problem 4: Two broken genes  
> A eukaryotic gene has three exons. In mutant A, its promoter is deleted. In mutant B, the GU at the start of intron 2 is destroyed. A student says, "Both mutants will make no RNA from this gene." Evaluate the claim.
>
> > [!check]- Answer & Why  
> > **It is right for mutant A but wrong for mutant B**, based on what these signals do.
> >
> > - **Mutant A:** polymerase has no proper place to be positioned, so this gene's normal transcript is not made.
> > - **Mutant B:** transcription can still start and proceed. The problem comes during splicing. Possible results are exon skipping, intron retention, or use of a nearby cryptic splice site.
> >
> > The sequence change alone does not tell you which splicing outcome occurs. You would need to examine the RNA experimentally.

### Novel Transfer Challenge

> [!question] A human gene in a bacterium  
> A team wants *E. coli* to make a human protein. They insert the human gene exactly as it appears in human chromosomes: its own promoter, several introns, and all its exons. No correct protein appears.
>
> Using only ideas from this chapter, identify **two likely problems** and propose a fix for each. Then name one more feature of the DNA construct you would check.
>
> > [!check]- Answer & Why  
> > **Problem 1: the promoter.** Bacterial RNA polymerase with its sigma factor generally does not recognize a human promoter properly.  
> > **Fix:** place a bacterial promoter in front of the gene, pointing in the correct direction.
> >
> > **Problem 2: the introns.** *E. coli* lacks the machinery to splice them out, so they stay in the RNA and disrupt the protein-coding message.  
> > **Fix:** insert a DNA copy made from the **mature** human mRNA (called cDNA). The introns are already gone.
> >
> > **Also check: the terminator.** Add a bacterial terminator so the RNA is released at the right place and polymerase does not read into neighboring DNA.
> >
> > **Why the order of reasoning helps:** follow the path of the information. Can transcription start? Is it going the right way? Does it stop properly? Is the RNA in a usable form?
> >
> > A working system also needs signals that let bacterial ribosomes read the message. That belongs to the study of translation, which comes next.
