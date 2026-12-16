## Chapter 4 Synthesis: Translation and the Genetic Code

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    M["Processed mRNA, 5' to 3'"] --> S["Start site found: scan from cap, or ribosome-binding site"]
    S --> F["Reading frame fixed: consecutive triplets"]
    AAx["Synthetase joins amino acid to matching tRNA, using ATP"] --> CH["Charged tRNA: the code is carried here"]
    F --> P["Codon in A site pairs with anticodon; limited wobble"]
    CH --> P
    P --> B["Peptide bond: chain passes to A-site tRNA"]
    B --> TL["Translocation: ribosome moves one codon"]
    TL --> Q{"Stop codon in A site?"}
    Q -- "No" --> P
    Q -- "Yes" --> R["Release factor frees the chain"]
    R --> SEQ["Amino-acid sequence"]
    SEQ --> FO["Fold"]
    SEQ --> MOD["Modifications"]
    SEQ --> SIG["Signal sequence sets destination"]
    COND["Conditions such as temperature"] --> FO
    CHP["Chaperones"] --> FO
    FO --> W["Working molecules in the right place"]
    MOD --> W
    SIG --> W
    W --> PH["Phenotype"]
```

The arrows show what depends on what, not strict timing. Folding and targeting can begin while the chain is still being made.

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when… | Use the second when… | Failure if confused |
| --- | --- | --- | --- |
| **Codon** vs **anticodon** | Reading the mRNA to find the amino acid | Describing which tRNA pairs with that codon | Looking up the anticodon in the codon table gives the wrong amino acid |
| **Ribosome loading site** vs **start codon** | Asking where the ribosome attaches (5' cap or bacterial binding site) | Asking where the chain and reading frame begin | Translating from the first base, or from any `AUG` |
| **Synthetase** vs **ribosome** | Asking which amino acid gets attached to a tRNA | Asking whether anticodon pairs with codon, and joining amino acids | Expecting the ribosome to catch a wrongly charged tRNA |
| **Redundancy** vs **wobble** | Several codons specify one amino acid (a property of the code) | One anticodon pairs with more than one codon (a property of pairing) | Assuming one tRNA reads *every* codon for its amino acid |
| **Peptide bond** vs **translocation** | The chain moves onto the A-site tRNA | The ribosome moves one codon, shifting tRNAs from A to P and P to E | Placing the chain on the wrong tRNA in a trace |
| **tRNA** vs **release factor** | A sense codon is in the A site | A stop codon is in the A site | Writing "Stop" as an amino acid |
| **Translation error** vs **DNA change** | One protein copy is built wrongly | The template itself is altered and can be passed on | Claiming a one-off wrong residue is inherited |
| **Folding failure** vs **destination failure** | The protein cannot hold its working shape | The protein may fold but is in the wrong place | Expecting a lower temperature to repair a lost address label |

### Interleaved Practice Set

> [!question] 1. Trace it, then freeze the ribosome  
> A processed eukaryotic mRNA reads `5'-cap-GCCACCAUGGCUCUGAAGUGGUAAGC-3'`. Use the standard code and the first-`AUG` rule.
>
> Codons you may need: `AUG` Met, `GCU` Ala, `CUG` Leu, `AAG` Lys, `UGG` Trp, `UGA` and `UAA` stop.
>
> (a) Write the protein. (b) Give the exactly complementary anticodon for the Lys codon, 5'→3'. (c) Where is the growing chain just after Lys is bonded, and just after the next translocation?

> [!check]- Answer & Why  
> **(a)** Grouping from the start gives `AUG | GCU | CUG | AAG | UGG | UAA`, so the protein is **Met–Ala–Leu–Lys–Trp**. That is 6 codons − 1 stop = 5 amino acids.
>
> The `UGA` inside `CUGAAG` straddles two codons, so it is out of frame and does nothing.
>
> **(b)** **`5'-CUU-3'`**. Pair antiparallel with `AAG`, then write the result 5'→3'.
>
> **(c)** Just after the bond, **Met–Ala–Leu–Lys is on the A-site tRNA**, and the P-site tRNA is empty.
>
> After translocation, the tRNA carrying the chain is in the **P site** on `AAG`. The empty tRNA is in the E site, and `UGG` sits in the open A site.

> [!question] 2. A careless synthetase  
> A tRNA with anticodon `5'-GAG-3'` normally carries Leu. A 5' G in an anticodon can pair with C or U. A cell has an altered synthetase that sometimes puts Asp (charged) on this tRNA.
>
> (a) Which codons can now receive Asp? (b) What happens if one such Leu sits in a protein's core? (c) A classmate says, "Translation errors are never inherited, so this trait cannot be inherited." Correct them.

> [!check]- Answer & Why  
> **(a)** **`CUC` and `CUU`**. The other Leu codons need other tRNAs, so redundancy does not mean they are all affected.
>
> **(b)** Only the copies that receive Asp are affected. A charged residue in an oily core should lower stability, so fewer of those copies stay folded, especially when warm. The ribosome does not catch the error because it checks only pairing.
>
> **(c)** A particular wrong protein is not inherited. But **if the altered synthetase is encoded by altered DNA, that gene can be passed on**, and daughter cells will keep making errors of this kind. The *tendency* is inherited, while each individual mistake is not.

> [!question] 3. Stuck in place  
> A cell is making a secreted protein. Its signal sequence is at the amino end.
>
> (a) A drug blocks translocation just after a peptide bond forms. What holds the chain, and why can no more amino acids be added? (b) In a separate, untreated cell, the gene lacks the signal-sequence codons but the rest stays in frame. Would cooling the cell restore secretion?

> [!check]- Answer & Why  
> **(a)** The chain stays on the **A-site tRNA**. The next codon cannot move into the A site, and that site is still occupied, so no new charged tRNA can enter. A supply of charged tRNA does not help.
>
> **(b)** **No.** The missing piece is the address. Cooling can help a marginally stable protein stay folded, but it does not recreate a signal sequence. The chain can be made yet fail to be secreted.

> [!question] 4. Moving a gene  
> Part of a human mitochondrial mRNA reads `5'-AUGUUCUGAGGCUAA-3'`. Codons: `AUG` Met, `UUC` Phe, `GGC` Gly, `UAA` stop. `UGA` means Trp in human mitochondria and stop in the standard code.
>
> A researcher puts a copy of this coding sequence in the nucleus. Assume it is transcribed and processed normally, then translated in the cytosol. The protein must work inside mitochondria. What goes wrong, and what two changes are needed?

> [!check]- Answer & Why  
> In the mitochondrion the product is **Met–Phe–Trp–Gly**. In the cytosol it is only **Met–Phe**, because `UGA` now ends the chain.
>
> 1. **Recode** `UGA` to `UGG`, which means Trp in the standard code.
> 2. **Add a mitochondrial import signal** in frame, because the protein is now made outside its destination.
>
> Fixing only the code gives a full chain in the wrong place. These changes are necessary for this design, but function would still need to be tested.

### Novel Transfer Challenge

> [!question] The second change that helps  
> Here is a shortened model of a bacterial enzyme's mRNA.
>
> - Normal: `5'-AUG GCU AAA CAG GGU GAA UGG UAA-3'`
> - Mutant: `5'-AUG GCU AAA UAG GGU GAA UGG UAA-3'`
>
> Codons: `AUG` Met, `GCU` Ala, `AAA` Lys, `CAG` Gln, `GGU` Gly, `GAA` Glu, `UGG` Trp, `UAC` and `UAU` Tyr, `UAG` and `UAA` stop.
>
> The mutant has no activity. A descendant has a second DNA change: in *one* of several Tyr tRNA genes, the anticodon changes from `5'-GUA-3'` to `5'-CUA-3'`. The Tyr synthetase still charges this tRNA. The descendant has some activity at 30 °C and almost none at 42 °C.
>
> Explain (a) the original loss, (b) the rescue, (c) why rescue could be partial and temperature-sensitive, and (d) one cost to the cell.

> [!check]- Answer & Why  
> **(a)** `UAG` is an in-frame stop. A release factor ends the chain at **Met–Ala–Lys**.
>
> **(b)** The new anticodon `CUA` pairs with `UAG`, so this tRNA can put **Tyr** there. Translation then continues to `UAA`, giving **Met–Ala–Lys–Tyr–Gly–Glu–Trp**. The enzyme gene still contains `UAG`; what changed is an adapter that reads it. Other Tyr tRNA genes still serve `UAC` and `UAU`.
>
> **(c)** Two limits can act together:
>
> - The new tRNA **competes with the release factor**, so only some ribosomes make full-length chains.
> - Full-length chains have **Tyr where Gln belongs**. This may make the fold less stable, lowering the fraction folded at 42 °C.
>
> The second explanation is a hypothesis. Test it by writing a Tyr codon (`UAC`) directly at that position in a strain with normal tRNAs, then compare it with the normal enzyme at both temperatures. This separates the effect of Tyr from the effect of incomplete read-through. Heat could also affect the suppression process itself.
>
> **(d)** The tRNA can also read **normal `UAG` stops in other genes**. Some of those proteins will gain extra amino acids until another in-frame stop is reached, which may disturb their folding, function, or destination.
>
> Unlike a one-off translation error, this tRNA gene change is in the DNA and **can be inherited**.
