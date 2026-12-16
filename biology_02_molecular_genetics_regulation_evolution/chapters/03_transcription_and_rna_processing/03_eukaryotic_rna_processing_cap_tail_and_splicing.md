## Eukaryotic RNA Processing: Cap, Tail, and Splicing

### Advance Organizer

**Where you are.** You can read a gene from its **promoter** (the DNA signal that sets where transcription begins) to its **terminator** (the signal for where it ends). You also know the copy-then-split cycle: before a cell divides, it copies all its DNA, and each daughter cell receives a full set.

**The problem this unit solves.** In **eukaryotes** (cells with a nucleus), the first RNA copy of a protein-coding gene is usually not ready to use. It is called **pre-mRNA**, meaning "precursor messenger RNA." It must be edited into **mature mRNA**, the finished message that leaves the nucleus for a ribosome.

The information flow you learned gains one step:

$$
\text{DNA} \rightarrow \text{pre-mRNA} \rightarrow \text{mature mRNA} \rightarrow \text{protein}
$$

This edit explains how one gene can yield more than one protein, and how a base change in a discarded segment can still cause disease.

---

> [!question] Entry Prediction  
> Part of a pre-mRNA is cut out and thrown away. Suppose the DNA is altered so that just two bases at the edge of that discarded part are different. What happens to the finished mRNA?
>
> **A.** Nothing, because those bases are thrown away anyway.  
> **B.** The finished mRNA is two bases different.  
> **C.** The finished mRNA may gain or lose a large block of bases.
>
> Commit to one answer and give a one-sentence reason.

> [!check]- Answer & Why  
> **C.** The bases at the edges of a discarded segment are the signals that say *where to cut*. If a signal is destroyed, the cutting machinery may cut somewhere else or fail to cut. A segment can be discarded and still carry essential instructions.

---

### Concrete-to-Abstract Model

#### A real case: the β-globin gene

β-globin is one of the protein chains in hemoglobin, which carries oxygen in your blood. Its human gene has this layout (lengths in bases of the RNA copy):

| Segment | Exon 1 | Intron 1 | Exon 2 | Intron 2 | Exon 3 |
| --- | --- | --- | --- | --- | --- |
| Length (about) | 142 | 130 | 223 | 850 | 261 |
| In mature mRNA? | yes | **no** | yes | **no** | yes |

- An **exon** is a segment that stays in the mature RNA.
- An **intron** is a segment that is transcribed and then removed from the RNA.

The pre-mRNA is about $142+130+223+850+261 = 1606$ bases. The joined exons are $142+223+261 = 626$ bases. Only $626/1606 \approx 39\%$ of the copy is kept.

#### The picture

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 740 270" width="100%" role="img" aria-label="RNA processing of a three-exon gene (svg_diagram)" font-family="sans-serif" font-size="13">  
<title>RNA processing of a three-exon gene (svg_diagram)</title>  
<rect x="0" y="0" width="740" height="270" fill="`#ffffff`" />  
<text x="10" y="20" font-weight="bold" fill="`#111111`">RNA processing (svg_diagram), not to scale</text>  
<text x="10" y="55" fill="`#111111`">DNA (gene)</text>  
<g stroke="`#1a202c`" stroke-width="1">  
<rect x="130" y="38" width="80" height="26" fill="`#2b6cb0`" /><rect x="210" y="38" width="110" height="26" fill="`#e2e8f0`" /><rect x="320" y="38" width="90" height="26" fill="`#2b6cb0`" /><rect x="410" y="38" width="150" height="26" fill="`#e2e8f0`" /><rect x="560" y="38" width="100" height="26" fill="`#2b6cb0`" />  
<rect x="130" y="112" width="80" height="26" fill="`#2b6cb0`" /><rect x="210" y="112" width="110" height="26" fill="`#e2e8f0`" /><rect x="320" y="112" width="90" height="26" fill="`#2b6cb0`" /><rect x="410" y="112" width="150" height="26" fill="`#e2e8f0`" /><rect x="560" y="112" width="100" height="26" fill="`#2b6cb0`" />  
<rect x="158" y="190" width="80" height="26" fill="`#2b6cb0`" /><rect x="238" y="190" width="90" height="26" fill="`#2b6cb0`" /><rect x="328" y="190" width="100" height="26" fill="`#2b6cb0`" /><rect x="428" y="190" width="150" height="26" fill="`#276749`" />  
<circle cx="145" cy="203" r="13" fill="`#c05621`" />  
</g>  
<g fill="`#ffffff`" text-anchor="middle">  
<text x="170" y="56">Exon 1</text><text x="365" y="56">Exon 2</text><text x="610" y="56">Exon 3</text>  
<text x="170" y="130">Exon 1</text><text x="365" y="130">Exon 2</text><text x="610" y="130">Exon 3</text>  
<text x="198" y="208">Exon 1</text><text x="283" y="208">Exon 2</text><text x="378" y="208">Exon 3</text><text x="503" y="208">AAAA…AAA tail</text>  
</g>  
<g fill="`#111111`" text-anchor="middle">  
<text x="265" y="56">Intron 1</text><text x="485" y="56">Intron 2</text>  
<text x="227" y="130" font-weight="bold">GU</text><text x="265" y="130">I1</text><text x="303" y="130" font-weight="bold">AG</text>  
<text x="427" y="130" font-weight="bold">GU</text><text x="485" y="130">I2</text><text x="543" y="130" font-weight="bold">AG</text>  
<text x="145" y="234">cap</text><text x="115" y="130">5′</text><text x="675" y="130">3′</text>  
</g>  
<g fill="`#111111`">  
<text x="10" y="129">pre-mRNA</text><text x="10" y="208">mature mRNA</text>  
<text x="408" y="92">transcription: DNA is only read</text>  
<text x="408" y="167">cap, splice, cut and tail (in the nucleus)</text>  
<text x="130" y="258">Introns leave the RNA. The DNA still contains all five segments.</text>  
</g>  
<g stroke="`#111111`" stroke-width="2" fill="`#111111`">  
<line x1="395" y1="70" x2="395" y2="100" /><polygon points="390,98 400,98 395,107" />  
<line x1="395" y1="144" x2="395" y2="178" /><polygon points="390,176 400,176 395,185" />  
</g>  
</svg>

#### Three edits

Processing happens in the nucleus, much of it while the RNA is still being transcribed.

**1. The 5′ cap.** A modified G nucleotide is added to the 5′ end, joined "backwards" (5′ end to 5′ end). The cap:

- shields that end from RNA-degrading enzymes,
- helps the mRNA get out of the nucleus, and
- helps a ribosome find and load onto the mRNA.

**2. Splicing.** **Splicing** means removing introns and joining the neighboring exons. A large machine made of RNA and protein (the **spliceosome**) does this. It recognizes each intron's borders, partly by complementary base pairing:

- The **5′ splice site** is where an intron begins, almost always with **GU**.
- The **3′ splice site** is where it ends, almost always with **AG**.

GU and AG are necessary marks, but they are not enough on their own. Surrounding bases matter too, so not every GU or AG in an RNA is a splice site.

**3. The poly-A tail.** The RNA is cut at a signal near its 3′ end. An enzyme then adds a long run of A nucleotides, the **poly-A tail** (roughly 200 in mammals). No DNA template is used for these A's. The tail protects the 3′ end and also helps with export and ribosome use.

So the 3′ end of this mRNA is made by **cutting**, not by the exact spot where RNA polymerase falls off the DNA.

For β-globin, the mature mRNA is about $626 + 200 = 826$ nucleotides, plus the cap.

#### One gene, more than one message

In many genes, the cell does not always join the same exons. **Alternative splicing** means producing different mature mRNAs from the same kind of pre-mRNA.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 740 200" width="100%" role="img" aria-label="Alternative splicing of exon 2 (svg_diagram)" font-family="sans-serif" font-size="13">  
<title>Alternative splicing of exon 2 (svg_diagram)</title>  
<rect x="0" y="0" width="740" height="200" fill="`#ffffff`" />  
<g stroke="`#1a202c`" fill="none" stroke-width="2">  
<line x1="210" y1="48" x2="320" y2="48" /><line x1="410" y1="48" x2="520" y2="48" />  
<path d="M210,36 Q265,4 320,36" /><path d="M410,36 Q465,4 520,36" />  
<path d="M210,60 Q365,105 520,60" stroke-dasharray="6,4" />  
</g>  
<g stroke="`#1a202c`" stroke-width="1" fill="`#2b6cb0`">  
<rect x="130" y="36" width="80" height="24" /><rect x="320" y="36" width="90" height="24" fill="`#c05621`" /><rect x="520" y="36" width="100" height="24" />  
<rect x="130" y="106" width="80" height="24" /><rect x="210" y="106" width="90" height="24" fill="`#c05621`" /><rect x="300" y="106" width="100" height="24" />  
<rect x="130" y="156" width="80" height="24" /><rect x="210" y="156" width="100" height="24" />  
</g>  
<g fill="`#ffffff`" text-anchor="middle">  
<text x="170" y="53">E1</text><text x="365" y="53">E2</text><text x="570" y="53">E3</text>  
<text x="170" y="123">E1</text><text x="255" y="123">E2</text><text x="350" y="123">E3</text>  
<text x="170" y="173">E1</text><text x="260" y="173">E3</text>  
</g>  
<g fill="`#111111`">  
<text x="10" y="53">pre-mRNA</text><text x="10" y="123">variant A</text><text x="10" y="173">variant B</text>  
<text x="420" y="123">solid joins: exon 2 kept</text><text x="420" y="173">dashed join: exon 2 skipped</text>  
</g>  
</svg>

How is the choice made? Regulator proteins bind particular sequences on the pre-mRNA, by complementary shape and charge. They encourage or block the use of nearby splice sites. Different cell types contain different regulators, so the same gene can give different mixtures of messages.

More than 90% of human genes with multiple exons show alternative splicing. **[Unverified]** How many of those variants make a protein with a distinct, useful job is still debated.

**The invariant:** splicing removes segments from an RNA copy and joins what remains **in its original 5′→3′ order**. In the splicing described here, exons can be left out, but they are not shuffled, and the gene's DNA is unchanged.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: splice a sequence

This sequence is invented and far shorter than a real gene. Only the borders shown by spacing are normal splice sites.

```
      Exon 1    Intron 1     Exon 2    Intron 2     Exon 3
5'-  ACCGAUC  GUAACCUUCAG   GAUAGCC  GUACCAUUCAG   CCAUUGC  -3'
        7          11           7          11           7     (43 bases)
```

| Step | Action | Why |
| --- | --- | --- |
| 1 | Mark each intron from its GU to its AG. | These are the border signals. |
| 2 | Remove both introns. | Introns do not stay in the message. |
| 3 | Join Exon 1–2–3 in order. | The backbone is re-linked, preserving 5′→3′ direction. |
| 4 | Add the cap at the left and the A tail at the right. | Both ends need protection and processing marks. |

```
cap-ACCGAUCGAUAGCCCCAUUGC-AAAA…A        (21 bases between cap and tail)
```

Exon 2 contains an **AG** (`GAUAGCC`) that is normally ignored. Remember it.

#### Worked example: destroy a splice site

Change the AG ending intron 1 to **AC**. The machinery can no longer use that 3′ splice site. **[Inference]** From the splicing rules, there are three candidate outcomes:

| Outcome | What the machinery does | Message (cap and tail omitted) | Length |
| --- | --- | --- | --- |
| **Exon skipping** | Joins the GU of intron 1 to the AG of intron 2, so exon 2 is lost. | `ACCGAUC CCAUUGC` | 14 |
| **Intron retention** | Leaves intron 1 in place. | `ACCGAUC GUAACCUUCAC GAUAGCC CCAUUGC` | 32 |
| **Cryptic site use** | Uses the hidden AG in exon 2 as the intron's end, so `GAUAG` is lost. | `ACCGAUC CC CCAUUGC` | 16 |

(Spaces only show where the pieces came from.) A **cryptic splice site** is a sequence that resembles a splice site and is normally ignored.

A cell may produce one of these or a mixture. The sequence tells you what is **possible**. An experiment tells you what **happens**.

> [!question] Faded step: your turn  
> Start again from the normal 43-base sequence. Change the **GU** at the start of **intron 2** to **AU**.
>
> 1. Which message results if exon 2 is skipped? Give its length.
> 2. Which results if the affected intron is retained? Give its length.
> 3. Is there another GU in exon 2 or intron 2 that could serve as a cryptic site?

> [!check]- Answer & Why
>
> 1. **Skipping:** `ACCGAUCCCAUUGC`, **14 bases**. Without the GU of intron 2, exon 2 is not properly recognized, and the GU of intron 1 can join the AG of intron 2.
> 2. **Retention:** `ACCGAUC GAUAGCC AUACCAUUCAG CCAUUGC`, $7+7+11+7 = $ **32 bases**. Intron 1 is still removed because its own signals are intact.
> 3. **No.** After the change, neither exon 2 nor intron 2 contains a GU. This toy offers no nearby cryptic 5′ site. A real gene has far more sequence, so you would have to check.
>
> Notice that 32 bases matches the length of intron 1 retention above. Length alone cannot always identify a product, so you may need its sequence.

#### Misconception repair 1: "Every base of every exon becomes protein"

**Wrong.** "Exon" means *kept in the mature RNA*, not *translated into protein*.

In the 626 exon bases of β-globin mRNA, only about 444 in the middle are read by the ribosome. About 50 bases at the 5′ end and 132 at the 3′ end are **untranslated regions**: they stay in the message but do not code for protein. The cap and A tail are not translated either. How a ribosome finds the stretch to read comes in the next chapter.

#### Misconception repair 2: "Introns are cut out of the DNA"

**Wrong.** Splicing cuts **RNA**. The DNA keeps every intron, is copied with introns included during the cell cycle, and passes them to daughter cells.

**Test that separates the two ideas:** examine the β-globin gene in the DNA of a young red blood cell that is making this message. If introns were cut from DNA, the gene would be shortened there. Instead, the DNA still has both introns, while the mature mRNA lacks them.

**A real consequence:** in some people with the blood disorder β-thalassemia, a single base change in the GU at the start of intron 1 prevents normal splicing there. The machinery uses cryptic sites instead, and normal β-globin is not made from that copy of the gene.

#### Where the model breaks

- **Bacteria:** most bacterial genes have no introns of this kind and receive no cap. Some bacterial RNAs do get short A tails, which tend to promote breakdown rather than protect.
- **Eukaryotes are not uniform:** some genes have no introns. Many histone mRNAs (histones are the proteins DNA wraps around) have no poly-A tail.
- **Rare borders:** a small minority of introns use signals other than GU…AG.
- **Prediction limits:** sequence rules do not tell you the proportions of the different products in a particular cell.

---

### Exit Check (Production & Transfer)

Close the sections above and answer in writing before opening each key.

> [!question] 1. Causal explanation  
> A student says: "Liver cells and brain cells make different versions of a protein from one gene because each cell type cut different exons out of its DNA." Correct this, and explain what actually causes the difference.

> [!check]- Answer & Why  
> Both cell types descend from one cell by copy-then-split divisions, and both normally keep the whole gene. They transcribe it into pre-mRNA and then **splice the RNA differently**. Their different regulator proteins bind the pre-mRNA and favor or block particular splice sites, so different exons are joined.

> [!question] 2. Produce and predict  
> A new invented pre-mRNA:
>
> 
>
```
5'- GCAUC  GUCCACAG  UUCAAC  GUAACCAG  CGAUU -3'
    Exon 1 Intron 1  Exon 2  Intron 2  Exon 3
```
>
> a. Exon 2 is alternatively spliced. Write both mature mRNAs, including cap and tail.  
> b. The GU of intron 2 is changed to CU. List the possible results, with sequences.

> [!check]- Answer & Why  
> **a.**
>
> - Exon 2 kept: `cap-GCAUCUUCAACCGAUU-AAAA…A` (16 bases between cap and tail)
> - Exon 2 skipped: `cap-GCAUCCGAUU-AAAA…A` (10 bases)
>
> Introns are removed and the remaining exons stay in order.
>
> **b. [Inference]**
>
> - **Skipping exon 2:** `GCAUCCGAUU` (10 bases).
> - **Retaining intron 2:** `GCAUC UUCAAC CUAACCAG CGAUU` (24 bases).
> - **Cryptic 5′ site:** none is visible here, because there is no other GU in exon 2 or intron 2.
> - **A mixture** of skipping and retention is also possible.
>
> The full 16-base message can no longer be made by the normal route, because one of its required cut sites is gone.

> [!question] 3. Transfer  
> You transform a bacterium with a human gene, introns included, placed behind a bacterial promoter. It is transcribed.  
> a. Will the bacterium make the normal human protein? Why?  
> b. What DNA would you supply instead?  
> c. How would you check how a human cell had actually spliced this gene?

> [!check]- Answer & Why  
> **a.** **No, not as expected.** The bacterium has no spliceosome, so the introns stay in the RNA. A ribosome would read a message containing extra sequence that human cells remove.
>
> **b.** An **intron-free DNA copy made from the mature mRNA**, with bacterial control signals. The splicing has then already been done. This does not guarantee a working protein, but it removes the intron problem.
>
> **c.** Collect the mature mRNA from the human cells and determine its length and sequence (for example, by copying it back into DNA and reading that copy). Compare it with the gene to see which segments were joined. The DNA sequence alone shows the options, not the choice the cell made.

---

### Retention Anchors

**Core primitives**

- **5′ cap:** a modified G joined backwards to the 5′ end.
- **Poly-A tail:** A's added after the RNA is cut, with no DNA template.
- **Exon:** kept in mature RNA (not necessarily translated).
- **Intron:** transcribed, then removed from the RNA.
- **Splice sites:** GU marks the intron's start and AG its end, with help from surrounding bases.
- **Alternative splicing:** different exon combinations from the same gene.

**Causal edges**

- Cap and tail → protected ends, export, and ribosome use.
- Recognized splice sites → intron removed and exons joined.
- Different regulator proteins → different splice sites used → different mRNAs → possibly different proteins.
- Destroyed splice site → exon skipping, intron retention, or cryptic site use.

**Boundary conditions**

- Splicing changes RNA, not the gene's DNA.
- Most bacterial genes lack this processing, and not every eukaryotic gene has introns or a tail.
- Sequence predicts the possibilities; experiment determines the outcome.

**Next:** you have the finished message. The next unit asks how its sequence of bases is read to specify a protein.
