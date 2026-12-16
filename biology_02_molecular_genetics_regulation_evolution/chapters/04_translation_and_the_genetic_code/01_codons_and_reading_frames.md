## Codons and Reading Frames

### Advance Organizer

**Goal.** Given a messenger RNA (mRNA) and a codon table, you will find where the protein-coding message starts, split it into the correct groups of bases, and write the protein it specifies.

**Three quick refreshers:**

- **Proteins:** a protein is a chain of amino acids, and its amino-acid order affects how it folds and therefore what it can do.
- **mRNA:** it is written $5' \to 3'$ and matches the DNA **coding strand**, with U in place of T, because it was built against the other (**template**) strand.
- **Processed mRNA:** in eukaryotes (cells with a nucleus), the cap and poly-A tail have been added and the introns (non-kept stretches) removed before the message is read.

**One new word.** **Translation** is the ribosome reading an mRNA and building the matching amino-acid chain.

**When this procedure applies:** you have an mRNA (or DNA that you can correctly convert to mRNA) and want the amino-acid sequence.

> [!question] Entry Prediction  
> RNA has only 4 bases (A, U, G, C), but proteins are built from 20 standard amino acids.
>
> 1. What is the smallest number of bases per "word" that could give every amino acid its own word?
> 2. A student reads `GGAUGUUUGGAUAAC` by cutting it into threes from the very first base. What assumption is the student making?

> [!check]- Answer & Why
>
> 1. **Three.** One base gives $4$ words and two give $4 \times 4 = 16$, both fewer than 20. Three give $4 \times 4 \times 4 = 64$, which is enough.
> 2. The student assumes the message begins at base 1. An mRNA usually has extra bases before the message, so the reader needs a signal showing where to begin.

---

### Conceptual Why + Worked Example

#### Why three bases

| Bases per word | Possible words | Enough for 20 amino acids? |
| --- | --- | --- |
| 1 | $4^1 = 4$ | No |
| 2 | $4^2 = 16$ | No |
| 3 | $4^3 = 64$ | Yes, with 44 to spare |

A three-base word in mRNA is a **codon**. The counting shows that three is the *minimum*; experiments established that cells really do use three. For example, an artificial RNA made only of U produced a chain made only of the amino acid phenylalanine, linking `UUU` to that amino acid.

#### The codon table

To look up a codon, find its **first two bases** in the left column, then move across to its **third base**.

| First two | …U | …C | …A | …G |
| --- | --- | --- | --- | --- |
| **UU** | Phe | Phe | Leu | Leu |
| **UC** | Ser | Ser | Ser | Ser |
| **UA** | Tyr | Tyr | **Stop** | **Stop** |
| **UG** | Cys | Cys | **Stop** | Trp |
| **CU** | Leu | Leu | Leu | Leu |
| **CC** | Pro | Pro | Pro | Pro |
| **CA** | His | His | Gln | Gln |
| **CG** | Arg | Arg | Arg | Arg |
| **AU** | Ile | Ile | Ile | **Met (start)** |
| **AC** | Thr | Thr | Thr | Thr |
| **AA** | Asn | Asn | Lys | Lys |
| **AG** | Ser | Ser | Arg | Arg |
| **GU** | Val | Val | Val | Val |
| **GC** | Ala | Ala | Ala | Ala |
| **GA** | Asp | Asp | Glu | Glu |
| **GG** | Gly | Gly | Gly | Gly |

The three-letter labels are short names: Ala alanine, Arg arginine, Asn asparagine, Asp aspartate, Cys cysteine, Gln glutamine, Glu glutamate, Gly glycine, His histidine, Ile isoleucine, Leu leucine, Lys lysine, Met methionine, Phe phenylalanine, Pro proline, Ser serine, Thr threonine, Trp tryptophan, Tyr tyrosine, Val valine.

#### Three ideas in the table

**1. Redundancy.** 61 codons specify amino acids, so most amino acids have more than one codon. Leucine has six; tryptophan has one. This is called **redundancy**.

Redundancy does *not* mean ambiguity. In the standard table, `CUG` means Leu, but knowing "Leu" does not tell you which of six codons was used. You can read forward with certainty, but not backward.

**2. The start codon.** `AUG` specifies Met and usually marks where the message begins. It also sets the **reading frame**: the particular way the following bases are grouped into threes.

**3. Stop codons.** `UAA`, `UAG`, and `UGA` specify no amino acid. When one is reached *in the reading frame*, the chain ends.

**Working rule for this unit:** start at the first `AUG` counting from the $5'$ end. This is a simplification that usually holds for eukaryotic mRNA; its limits are given below.

#### Worked example

Translate `5'-GGAUGUUUGGAUAAC-3'`.

**Step 1: Check what you have.** It contains U, so it is RNA, and it is written $5' \to 3'$. *Why:* reading direction matters; backward text gives different codons.

**Step 2: Hunt for the first AUG, checking every position.**

| Window starts at base | Three bases | AUG? |
| --- | --- | --- |
| 1 | GGA | No |
| 2 | GAU | No |
| 3 | AUG | **Yes** |

*Why:* the start can sit at any position, so you cannot skip by threes yet.

**Step 3: From that A, jump three bases at a time.**

`GG | AUG | UUU | GGA | UAA | C`

*Why:* each base belongs to only one codon in this frame.

**Step 4: Look up each codon.** `AUG` → Met (row AU, column G). `UUU` → Phe. `GGA` → Gly.

**Step 5: End at the stop.** `UAA` adds nothing. The final `C` is not read.

**Result: Met–Phe–Gly.** Met is at the chain's amino end and Gly at its carboxyl end.

The `GG` before the start and the `C` after the stop are **untranslated flanks**: parts of the mRNA that do not become amino acids.

#### Seeing the frames

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 700 200" width="100%" role="img" aria-label="Three reading frames of one mRNA (svg_diagram)">  
<title>Three reading frames of one mRNA (svg_diagram)</title>  
<rect x="0" y="0" width="700" height="200" fill="`#ffffff`" />  
<g font-family="monospace" font-size="13" fill="`#111111`" text-anchor="middle">  
<text x="45" y="20">base</text><text x="110" y="20">1</text><text x="150" y="20">2</text><text x="190" y="20">3</text><text x="230" y="20">4</text><text x="270" y="20">5</text><text x="310" y="20">6</text><text x="350" y="20">7</text><text x="390" y="20">8</text><text x="430" y="20">9</text><text x="470" y="20">10</text><text x="510" y="20">11</text><text x="550" y="20">12</text><text x="590" y="20">13</text><text x="630" y="20">14</text><text x="670" y="20">15</text>  
<text x="45" y="49">5'→3'</text><text x="110" y="49">G</text><text x="150" y="49">G</text><text x="190" y="49">A</text><text x="230" y="49">U</text><text x="270" y="49">G</text><text x="310" y="49">U</text><text x="350" y="49">U</text><text x="390" y="49">U</text><text x="430" y="49">G</text><text x="470" y="49">G</text><text x="510" y="49">A</text><text x="550" y="49">U</text><text x="590" y="49">A</text><text x="630" y="49">A</text><text x="670" y="49">C</text>  
<g fill="`#eeeeee`" stroke="`#555555`">  
<rect x="92" y="70" width="116" height="26" /><rect x="212" y="70" width="116" height="26" /><rect x="332" y="70" width="116" height="26" /><rect x="452" y="70" width="116" height="26" /><rect x="572" y="70" width="116" height="26" />  
<rect x="132" y="110" width="116" height="26" /><rect x="252" y="110" width="116" height="26" /><rect x="372" y="110" width="116" height="26" /><rect x="492" y="110" width="116" height="26" />  
</g>  
<g fill="`#cdeccd`" stroke="`#1f6f1f`">  
<rect x="172" y="150" width="116" height="26" /><rect x="292" y="150" width="116" height="26" /><rect x="412" y="150" width="116" height="26" /><rect x="532" y="150" width="116" height="26" />  
</g>  
<text x="45" y="88">frame 1</text><text x="150" y="88">Gly</text><text x="270" y="88">Cys</text><text x="390" y="88">Leu</text><text x="510" y="88">Asp</text><text x="630" y="88">Asn</text>  
<text x="45" y="128">frame 2</text><text x="190" y="128">Asp</text><text x="310" y="128">Val</text><text x="430" y="128">Trp</text><text x="550" y="128">Ile</text>  
<text x="45" y="168">frame 3</text><text x="230" y="168">Met</text><text x="350" y="168">Phe</text><text x="470" y="168">Gly</text><text x="590" y="168">Stop</text>  
</g>  
</svg>

One string has **three possible reading frames**. Moving the starting point by one base regroups every codon. Moving it by three brings you back to the same grouping.

#### Refuting two tempting ideas

> **Misconception: "Translation starts at base 1."** In the example, starting at base 1 gives Gly–Cys–Leu–Asp–Asn, which is the wrong protein. The position of the start codon, not the edge of the mRNA, sets the frame.

> **Misconception: "Codons overlap, because the ribosome advances one base at a time."** If it did, `AUGUUU…` would be read as `AUG`, `UGU`, `GUU`, and so on. The codon after `AUG` would *have* to begin with `UG`, allowing only Cys, Trp, or Stop. Real proteins have many other amino acids after Met. The ribosome advances **three bases** per amino acid.

---

### Faded Example

A DNA **coding strand** reads:

`5'-CCACATGGCTAAAGAATGACGT-3'`

Assume this stretch has no introns. Complete the blanks.

**Step 1 (done).** Make the mRNA by replacing T with U, since this is the coding strand:

`5'-CCACAUGGCUAAAGAAUGACGU-3'`

**Step 2.** The first `AUG` starts at base number ____.

**Step 3.** Codons: `AUG | GCU | ____ | ____ | ____`

**Step 4.** Amino acids: Met – Ala – ____ – ____

**Step 5.** Untranslated flanks: before = ____, after = ____.

> [!question] Fill the blanks  
> Complete steps 2–5. Then explain why the `AUG` formed by bases 16–18 does not begin a new word in this protein.

> [!check]- Answer & Why
>
> - **Step 2:** base **5**. Check every position until `AUG` first appears.
> - **Step 3:** `AUG | GCU | AAA | GAA | UGA`. After the start, move in threes.
> - **Step 4:** Met–Ala–**Lys–Glu**. `UGA` is a stop and adds no amino acid.
> - **Step 5:** before = `CCAC`; after = `CGU`.
> - **The later AUG:** it uses the last base of `GAA` plus the first two bases of `UGA`. It straddles two codons, so it is not a codon in this frame. Finding the letters `AUG` somewhere does not by itself change the frame.

---

### Boundary Conditions & Failure Modes

#### When the simple procedure can fail

| Situation | What to do, and why |
| --- | --- |
| You have DNA | Work out the mRNA first. Do not translate the template strand as if it were the message. |
| You have unprocessed eukaryotic RNA | Remove introns first; otherwise you may group bases that are not in the final message. |
| No `AUG` is present | Under this unit's rule, report no identified protein. The sequence may also be only a fragment. |
| No in-frame stop appears | Report the amino acids read and state that the sequence ends without a stop. |
| The first `AUG` is not the real start | Surrounding sequence affects which `AUG` is used, so some are passed over. |
| Bacterial mRNA | One mRNA can have several start sites, chosen using nearby signals. Some starts are `GUG` or `UUG`. |

#### Nearly universal, not perfectly universal

Most organisms use the standard table, which is strong evidence that they inherited it from a common ancestor. There are variations. In **human mitochondria** (energy-releasing compartments that have their own DNA and ribosomes):

| Codon | Standard meaning | Human mitochondrial meaning |
| --- | --- | --- |
| UGA | Stop | Trp |
| AUA | Ile | Met |
| AGA, AGG | Arg | Stop |

So always ask **where** the mRNA is being read. In some special messages, `UGA` can also specify an additional amino acid, selenocysteine, instead of stopping.

#### How often would a stop appear by chance?

Treat bases as independent, with each of the four equally likely. This is a model, not a description of every real genome. Three of 64 codons are stops:

$$
P(\text{stop}) = \frac{3}{64} \approx 4.7\%
$$

That averages about one stop per 21 codons. By the AND rule, the chance of 100 codons in a row with no stop is

$$
\left(\frac{61}{64}\right)^{100} \approx 0.8\%
$$

Therefore a long stretch without an in-frame stop is a useful clue that it may code for protein. It is a clue, not proof.

---

### Exit Check (Unassisted Problem & Transfer)

Work without looking at the worked solution. You may use the codon table.

> [!question] Unassisted Problem  
> An mRNA reads:
>
> `5'-CUGACAAUGCCAUGGAAAUCUUAGGCA-3'`
>
> 1. Give the protein and identify both untranslated flanks.
> 2. Now force reading to begin **one base after the A of the start codon**. Give the new amino acids through the end of the sequence.
> 3. Explain what this comparison shows.

> [!check]- Answer & Why  
> **1.** The first `AUG` begins at base 7:
>
> `CUGACA | AUG | CCA | UGG | AAA | UCU | UAG | GCA`
>
> Protein: **Met–Pro–Trp–Lys–Ser**. Flanks: `CUGACA` before and `GCA` after. The letters `UGA` at bases 2–4 do not stop anything, because reading has not started and they are not in the frame set later.
>
> **2.** Starting at base 8:
>
> `UGC | CAU | GGA | AAU | CUU | AGG | CA`
>
> Result: **Cys–His–Gly–Asn–Leu–Arg**, with two bases left over and no stop reached.
>
> **3.** A one-base offset regroups every downstream codon. Here it changes the amino acids and removes the original stop from the frame. The bases are identical; only their grouping differs.

> [!question] Transfer: A Different Reading Environment  
> A hypothetical mRNA reads `5'-AUGAUAUGAGGCAGA-3'`.
>
> 1. Translate it with the standard code.
> 2. Translate it with the human mitochondrial code.
> 3. Suppose a mitochondrial message with this coding pattern were read using the standard code. Predict the consequence for the protein.

> [!check]- Answer & Why  
> Codons: `AUG | AUA | UGA | GGC | AGA`
>
> **1. Standard:** **Met–Ile**, because `UGA` is a stop. `GGC` and `AGA` are not read.
>
> **2. Human mitochondrial:** **Met–Met–Trp–Gly**, because `AUA` is Met, `UGA` is Trp, and `AGA` is a stop.
>
> **3.** The chain would end early, after two amino acids. A protein missing part of its chain would very likely fail to fold into its usual working shape. The RNA letters have not changed; the rules used to read them have.

---

### Retention Anchors

```mermaid
flowchart TD
    A["Sequence"] --> B{"Is it the processed mRNA, written 5' to 3'?"}
    B -- "No" --> C["Convert, orient, or remove introns"]
    C --> D
    B -- "Yes" --> D["Choose the code table for this location"]
    D --> E["Find the start: first AUG under the working rule"]
    E --> F["Read the next three bases"]
    F --> G{"Stop codon?"}
    G -- "No" --> H["Add one amino acid"]
    H --> I{"Three more bases available?"}
    I -- "Yes" --> F
    I -- "No" --> J["Report: no stop reached"]
    G -- "Yes" --> K["End the chain; add nothing"]
```

**Decision triggers**

- "Translate this" → check strand, direction, and processing before using the table.
- "Where do I begin?" → find the start codon.
- "Which organism or compartment?" → confirm which code applies.

**Invariants** (for the usual reading covered in this unit)

- Codons are three bases, consecutive, and non-overlapping.
- One start position fixes the grouping of what follows.
- Under the standard table, each sense codon (one that specifies an amino acid) gives one amino acid; many amino acids have several codons.

**Common error traps**

| Trap | Correction |
| --- | --- |
| Cutting from base 1 | Find `AUG` first. |
| Sliding by one after the start | Jump by three. |
| Writing "Stop" as an amino acid | A stop only ends the chain. |
| Stopping at out-of-frame `UAA`, `UAG`, or `UGA` | Only in-frame stops count. |
| Working backward from protein to one exact RNA | Redundancy allows several possibilities. |

**One-sentence memory:** *Start sets the frame, threes spell the chain, stop ends it.*
