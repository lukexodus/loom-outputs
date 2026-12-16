## tRNA Adapters and Charging

### Advance Organizer

**Where this fits.** Information flows DNA → RNA → protein. The previous unit (*Codons and Reading Frames*) showed that mRNA is read as non-overlapping triplets called **codons**, starting at the start codon, and that the code is redundant (several codons can name one amino acid). It never said what physically does the reading. mRNA is a string of bases and proteins are strings of amino acids, and a base has no natural attraction to an amino acid.

**The problem this unit solves.** Something must connect a codon, which is a pattern of bases, to an amino acid, which is a different kind of molecule. That something is a small RNA called **transfer RNA (tRNA)**. A tRNA is an *adapter*: one end carries an amino acid, and the other end carries three bases that pair with a codon.

**Quick refreshers (one line each):**

- *Proteins and enzymes:* an enzyme's active site binds particular molecules by shape and charge, and that selectivity is what lets it do one job.
- *Double helix:* base pairs form by hydrogen bonds between complementary bases (A with U or T, G with C), and paired strands run **antiparallel** (one 5'→3', the other 3'→5').
- *Codons and reading frames:* codons are read in order, 5'→3', from the start codon.

**This unit introduces three ideas:**

1. **Anticodon pairing:** how a tRNA recognizes its codon.
2. **Charging:** how an enzyme attaches the correct amino acid to the correct tRNA.
3. **Wobble:** why a cell needs fewer tRNA types than codons.

---

> [!question] Entry Prediction  
> Commit to answers before reading on. (a) Fresh protein is being built from mRNA, and a tRNA carrying serine arrives at a codon that actually means leucine. What do you think detects the mismatch: the ribosome, the tRNA, or nothing? (b) There are 61 codons that specify amino acids. Does a cell need 61 different tRNAs, fewer, or more?

> [!check]- Answer & Why  
> (a) **Nothing detects it.** The tRNA's anticodon pairs with the codon, and the ribosome only checks that this pairing is correct. It never inspects the amino acid on the tRNA. Whatever amino acid that tRNA carries gets added.  
> (b) **Fewer.** Cells typically have roughly 40–50 distinct anticodon types, because one tRNA can read more than one codon. Both points are built up below. If you guessed otherwise, the tracing in the next section will show where the reasoning goes.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete scenario

Picture a travel adapter. One end fits the wall socket (the codon). The other end fits your device's plug (the amino acid). The wall socket knows nothing about your device, and the device knows nothing about the wall. All the "translation" is in the adapter.

A tRNA is that adapter, and it has two ends:

- **The 3' end (acceptor end)** ends in the bases C-C-A. The amino acid is attached to the 3' hydroxyl group of the last A. The attachment is made by a condensation reaction, so it is a strong covalent link (an *ester* bond).
- **The anticodon loop** is a stretch of the tRNA that exposes **three bases**, the **anticodon**. These pair with a codon by weak hydrogen bonds, the same kind that hold a double helix together.

This follows the spiral link from *Strong Bonds Hold, Weak Bonds Recognize*: the strong covalent bond holds the amino acid on, and the weak, reversible hydrogen bonds do the recognizing, so the tRNA can let go of the codon afterward.

#### Step 2: Representational diagram

The diagram shows one tRNA docked on the codon 5'-GCA-3'. The anticodon is drawn 3'→5' (left to right) so it lines up under the codon, which makes the antiparallel pairing visible.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 440 270" role="img" aria-label="tRNA docking antiparallel on its codon (svg_diagram)" font-family="sans-serif" font-size="14">  
<title>tRNA docking antiparallel on its codon (svg_diagram)</title>  
<circle cx="220" cy="30" r="20" fill="`#f4d58d`" stroke="#333" />  
<text x="220" y="35" text-anchor="middle">Ala</text>  
<line x1="220" y1="50" x2="220" y2="75" stroke="#333" stroke-width="3" />  
<text x="232" y="68" font-size="11">strong ester bond (3' end)</text>  
<rect x="150" y="75" width="140" height="60" rx="18" fill="`#cfe3f5`" stroke="#333" />  
<text x="220" y="110" text-anchor="middle">tRNA body</text>  
<text x="130" y="168" text-anchor="end" font-size="12">3'</text>  
<rect x="150" y="145" width="40" height="32" fill="`#bfe3c0`" stroke="#333" /><text x="170" y="167" text-anchor="middle">C</text>  
<rect x="200" y="145" width="40" height="32" fill="`#bfe3c0`" stroke="#333" /><text x="220" y="167" text-anchor="middle">G</text>  
<rect x="250" y="145" width="40" height="32" fill="`#bfe3c0`" stroke="#333" /><text x="270" y="167" text-anchor="middle">U</text>  
<text x="310" y="168" font-size="12">5' anticodon</text>  
<line x1="170" y1="177" x2="170" y2="203" stroke="#333" stroke-dasharray="4 3" />  
<line x1="220" y1="177" x2="220" y2="203" stroke="#333" stroke-dasharray="4 3" />  
<line x1="270" y1="177" x2="270" y2="203" stroke="#333" stroke-dasharray="4 3" />  
<text x="330" y="196" font-size="11">weak hydrogen bonds</text>  
<rect x="150" y="203" width="40" height="32" fill="`#f5c6c6`" stroke="#333" /><text x="170" y="225" text-anchor="middle">G</text>  
<rect x="200" y="203" width="40" height="32" fill="`#f5c6c6`" stroke="#333" /><text x="220" y="225" text-anchor="middle">C</text>  
<rect x="250" y="203" width="40" height="32" fill="`#f5c6c6`" stroke="#333" /><text x="270" y="225" text-anchor="middle">A</text>  
<text x="130" y="226" text-anchor="end" font-size="12">5'</text>  
<text x="310" y="226" font-size="12">3' mRNA codon</text>  
</svg>

Pairs from left to right: G–C, C–G, A–U. The codon reads 5'→3' left to right and the anticodon reads 3'→5' left to right, so the two strands are antiparallel. Written the usual 5'→3' way, this anticodon is **5'-UGC-3'**.

---

#### Step 3: Abstract invariant rule

> **Anticodon rule:** To find the anticodon that pairs perfectly with a codon, take the **reverse complement**: swap each base for its partner (A↔U, G↔C), then flip the order so both are written 5'→3'.

#### Worked Example (complete trace)

**Task:** Find the perfect-match anticodon for the codon 5'-GCA-3'.

1. **Write the codon 5'→3':** G C A.
2. **Complement each base** (the pairing partner at each position): G→C, C→G, A→U. This gives C G U, which is 3'→5' because each partner sits opposite its codon base.
3. **Flip to 5'→3'**, the standard way to write RNA: **U G C**.
4. **Verify by lining them up antiparallel:**

|  | position 1 | position 2 | position 3 |
| --- | --- | --- | --- |
| codon (5'→3') | G | C | A |
| anticodon (3'→5') | C | G | U |
| pair | G–C ✓ | C–G ✓ | A–U ✓ |

**Why this order matters:** If you only complement and forget to flip, you write 5'-CGU-3', which is the *wrong* molecule. It would pair with codon 5'-ACG-3' instead.

#### Faded Example 1 (you do the last two steps)

**Task:** Find the perfect-match anticodon for the codon 5'-UUC-3'. Step 1 (write the codon) and step 2 (complement each base, giving A A G, read 3'→5') are done for you.

> [!question] Step 3 and 4  
> Flip the complement to 5'→3', then verify the three pairs.

> [!check]- Answer & Why  
> Flipped: **5'-GAA-3'**. Verification, codon over anticodon (3'→5'): U–A ✓, U–A ✓, C–G ✓. The flip is needed because the strand that pairs with a 5'→3' codon must run the opposite way, so its first-written base (its 5' end) pairs with the codon's *last* base.

#### Faded Example 2 (you do more)

> [!question] Full trace  
> Find the perfect-match anticodon for 5'-UGG-3' and list the three pairs.

> [!check]- Answer & Why  
> Complement: A C C (3'→5'). Flip: **5'-CCA-3'**. Pairs: U–A, G–C, G–C. The rule is the same every time, and only the letters change.

---

### First-Principles Mechanism & Misconceptions

#### Charging: how the right amino acid gets on the right tRNA

A tRNA's anticodon says nothing chemically about which amino acid belongs on the other end, so something else must enforce the match. That something is a family of enzymes called **aminoacyl-tRNA synthetases** (one for each amino acid, so typically 20; a few organisms use an indirect route for one or two). Attaching an amino acid to its tRNA is called **charging**.

Each synthetase has an active site, as in any enzyme (shape and charge matching). Its active site holds two things:

- the correct amino acid, selected by the shape and charge of its side chain;
- the correct tRNA(s), selected by recognizing features of the tRNA's shape, often including the anticodon.

```mermaid
flowchart LR
  A["Amino acid + ATP"] -->|"synthetase active site binds the right amino acid"| B["Amino acid joined to AMP (enzyme-bound) + PPi released"]
  B -->|"tRNA 3' hydroxyl attacks; synthetase also recognizes its own tRNA"| C["Charged tRNA (amino acid on 3' end) + AMP released"]
  C --> D["Anticodon pairs with codon on mRNA (hydrogen bonds)"]
```

Chemically, step 1 uses a triphosphate nucleotide, ATP, as monomer-and-energy source: the amino acid is joined to AMP and a pyrophosphate (PPi) is released. In step 2 the amino acid is moved onto the tRNA's 3' hydroxyl, and AMP leaves. The cell then breaks down the released PPi (hydrolysis), which helps pull the process forward. The energy ends up stored in the ester bond holding the amino acid on the tRNA. A later unit covers how the ribosome uses that stored energy.

**Proofreading:** Similar amino acids, such as valine and isoleucine, can both fit a pocket, so some synthetases have a second site that removes wrongly attached amino acids. Charging errors are still not zero. Treat a rate of about $1$ wrong amino acid per $10^{4}$ chargings as **illustrative**, since real values vary by synthetase and conditions.

#### Why the ribosome cannot catch charging mistakes

The ribosome (the protein-and-RNA machine holding mRNA and tRNAs together) can only "see" the anticodon–codon pairing. The amino acid is at the far end of the tRNA, away from the codon. So the codon-matching step cannot examine the cargo.

**Evidence (Chapeville et al., 1962):** Cys-tRNA(Cys), a tRNA with the cysteine anticodon, was charged with cysteine and then *chemically converted* to carry alanine instead. The tRNA's anticodon was untouched. In a cell-free translation system, alanine was inserted wherever cysteine codons appeared. Competing hypotheses make different predictions: if the ribosome checked the amino acid, alanine should be rejected; if the ribosome reads only the anticodon, alanine goes in. Alanine went in, which supports the second hypothesis.

---

#### Misconception 1: "The ribosome checks that each amino acid matches its codon"

**Predict:** A synthetase loads alanine onto the tRNA whose anticodon pairs with the codon UGU (a cysteine codon). Which amino acid is added at UGU?

**Refute:** Alanine. The ribosome sees only the anticodon pairing, and the Chapeville experiment shows exactly this.

**Repair:** The genetic code is enforced at **charging**, not at the ribosome. The "dictionary" lives in the synthetases. Codon-to-amino-acid correctness depends on whether the synthetase attached the right amino acid *before* the tRNA reached the codon.

#### Misconception 2: "There are exactly 64 tRNAs, one per codon"

**Predict:** If 61 codons specify amino acids, how many tRNA types should be needed?

**Refute:** Fewer than 61, typically about 40–50 anticodon types, because wobble (below) lets one tRNA read several codons. Also, no ordinary tRNA reads the three stop codons. So 64 is wrong on both counts.

**Repair:** Number of codons ≠ number of tRNAs. Codons are the mRNA's symbols, and tRNAs are adapters whose anticodons can each match one or more codons.

#### Misconception 3 (genetic/evolutionary link): "A wrong amino acid caused by a charging error gets passed on to offspring"

**Predict:** A cell's synthetase loads the wrong amino acid, so its proteins carry a wrong residue. Is the next generation's protein sequence changed?

**Refute:** No. The error is in the reading, not in the genome. The DNA instruction is unchanged, so daughter cells translate the gene using their own, normally correct, synthetases. A change that appears in a protein because of how it was *made* is not written back into DNA. (A change to the synthetase's own gene would be a separate matter, treated in a later chapter.)

**Repair:** Information flows DNA → RNA → protein, not backward. Experiences or errors in making a protein do not rewrite the genome, which is the opposite of the Lamarckian idea that acquired changes are inherited.

---

#### Wobble: relaxed pairing at one position, for some combinations

The first two codon positions must pair exactly. At the **third codon position**, the tRNA's anticodon base opposite it (the anticodon's **5' base**, which sits at the flexible end of the loop) can pair in non-standard ways. This is **wobble**.

| Anticodon 5' base | Can read codon 3rd base |
| --- | --- |
| C | G only |
| A | U only |
| U | A or G |
| G | C or U |
| I (inosine, a chemically altered A) | U, C, or A |

**Boundary conditions:**

- Wobble applies **only to the third codon position** (the anticodon's 5' base). Positions 1 and 2 must match exactly.
- Wobble is **not "anything pairs with anything"**: only the combinations in the table work.
- Wobble explains why one tRNA can cover several codons for the same amino acid, but it does not let a tRNA read codons for a *different* amino acid.

---

### Contrasting Cases

|  | Case A: tRNA(Phe) | Case B: tRNA(Ala) | Case C: tRNA(Trp) | **Non-example** |
| --- | --- | --- | --- | --- |
| Anticodon (5'→3') | GAA | IGC | CCA | GAA vs. codon UUA |
| 5' anticodon base | G | I | C | G |
| Codons read | UUC, UUU | GCU, GCC, GCA | UGG only | **none** |
| Amino acid | Phe | Ala | Trp | (UUA is Leu) |
| Why | G pairs with C (exact) or U (wobble) | I pairs with U, C, or A | C pairs with G only | G cannot pair with A |

**What the cases show:**

- Same anticodon, two codons, one amino acid (A and B): wobble creates a tRNA that covers a family of codons.
- Only one codon (C): not every tRNA wobbles. The 5' base C gives only an exact match.
- Non-example: UUA also begins with UU, but its third base A cannot pair with the anticodon's 5' base G. A different tRNA (carrying Leu) reads it. Wobble cannot make a tRNA read a codon with a different meaning.

**Checking Case B on paper:** codon 5'-GCU-3' over anticodon 3'-CGI-5' gives G–C ✓, C–G ✓, U–I ✓ (wobble).

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Using the terms *synthetase*, *ATP*, *3' hydroxyl*, and *anticodon*, explain in 3–4 sentences how a tRNA ends up carrying the correct amino acid and how it then finds its codon.

> [!check]- Answer & Why  
> A synthetase's active site binds the correct amino acid and uses ATP to activate it (releasing PPi). The activated amino acid is attached to the tRNA's 3' hydroxyl by an ester bond, and the synthetase recognizes the correct tRNA as well. This charged tRNA then pairs by its anticodon with a complementary codon on the mRNA. Correct pairing comes from the anticodon; correct amino acid comes from the synthetase.

> [!question] 2. Discrimination  
> For each, say whether the pairing is allowed (codon 5'→3' vs. anticodon 5'→3'): (a) codon GGC with anticodon GCC; (b) codon AUA with anticodon CAU; (c) codon CUU with anticodon GAG; (d) codon GUG with anticodon UAC.

> [!check]- Answer & Why  
> Antiparallel pairing means the anticodon's first (5') base pairs with the codon's third base.  
> (a) **Allowed.** Codon G-G-C vs. anticodon read backward C-C-G: G–C, G–C, C–G, all exact.  
> (b) **Not allowed.** Anticodon CAU read backward is U-A-C, which pairs exactly with codon AUG, not AUA. At the third position, the anticodon base C would need to pair with A, and C reads only G.  
> (c) **Not allowed.** Exact partner of 5'-CUU-3' is 5'-AAG-3'; GAG is wrong, and G pairs with C or U, not with the first two codon positions' requirements.  
> (d) **Allowed.** UAC read backward is C-A-U, pairing with codon G-U-A exactly at positions 1–2 (G–C, U–A), and the anticodon's 5' U pairs with codon third base G by wobble.

> [!question] 3. Novel transfer (trace and predict)  
> A synthetase that should load glycine onto tRNA(Gly) (anticodon 5'-GCC-3', reads GGC and GGU) mistakenly loads alanine onto it every time. A short mRNA is read from its start codon: 5'-AUG GGC UUU GGU-3'. Use this mini-table: AUG = Met, UUU = Phe, GGC/GGU = Gly. (a) Write the intended protein. (b) Write the protein actually made, assuming all other tRNAs are charged correctly. (c) Which codons gave the change, and how many of the four residues are affected?

> [!check]- Answer & Why  
> (a) Met–Gly–Phe–Gly.  
> (b) Met–**Ala**–Phe–**Ala**. Only tRNA(Gly) is affected, so it delivers Ala wherever it pairs.  
> (c) GGC and GGU (both read by the same tRNA, GCC anticodon, via wobble at the third base), so **2 of 4** residues change. The ribosome doesn't detect it, because it only checks anticodon pairing. The wrong residue sits at *every* Gly position because every Gly codon is read by that one mis-charged tRNA.

> [!question] 4. Novel transfer (consequence)  
> In Question 3, would the protein's *genes* (the DNA) differ from normal? Would the daughter cells' proteins carry the same changes if their synthetase works normally? Explain in terms of information flow.

> [!check]- Answer & Why  
> The DNA is unchanged. The change came from reading mRNA with a faulty charging step, not from a change to the gene. Daughter cells use the same DNA with a normally functioning synthetase and make normal protein. Information flows DNA → RNA → protein, so a translation error does not write itself back into DNA.

> [!question] 5. Spiral link and arithmetic  
> (a) Which kind of bond (strong or weak, as in *Strong Bonds Hold, Weak Bonds Recognize*) holds the amino acid on the tRNA, and which pairs the anticodon with the codon? Why does each bond type suit its job? (b) If the charging error rate is $1$ in $10^{4}$ per residue, about how many wrong residues do you expect in a 300-residue protein, and about what fraction of copies carry at least one?

> [!check]- Answer & Why  
> (a) The amino acid is held by a strong covalent ester bond, so it stays on until it is used. The codon–anticodon contact uses weak hydrogen bonds, so the tRNA can recognize the codon and then release it. The pairing is also antiparallel, as in the double helix.  
> (b) Expected count = opportunities × rate $=300 \times 10^{-4} = 0.03$ wrong residues per protein. Since 0.03 is small, the fraction of copies with at least one error is about $3\%$ (roughly $1-(1-10^{-4})^{300}\approx 0.03$). The rate is illustrative, but the logic is general: tiny per-residue rates still produce occasional faulty copies.

---

### Retention Anchors

**Lean primitives**

- **tRNA** = adapter: amino acid on the 3' end, anticodon in the loop.
- **Anticodon** = reverse complement of its codon (antiparallel, written 5'→3').
- **Charging** = a synthetase attaches an amino acid to a tRNA, using ATP.
- **Wobble** = anticodon 5' base may pair loosely with codon 3rd base, only for certain base combinations.

**Causal edges**

- Synthetase specificity (shape and charge) → right amino acid on right tRNA → code enforced.
- Anticodon–codon hydrogen bonding → amino acid delivered where the codon says.
- Wobble at position 3 → fewer tRNA types than codons.
- Wrong amino acid on tRNA → wrong residue at every codon that tRNA reads.

**Refuted misconceptions**

- ✗ The ribosome checks amino-acid/codon match → ✓ it only checks anticodon pairing; the synthetase makes the match.
- ✗ One tRNA per codon (64) → ✓ about 40–50 anticodon types; wobble, and none for stop codons.
- ✗ A translation error is inherited → ✓ DNA unchanged, so the error is not passed on.

**Boundary:** Wobble relaxes pairing only at the third codon position, and only for the combinations in the table.

**Next:** *The Ribosome Cycle in Translation and the Genetic Code* (ch04.it03) follows how charged tRNAs are used to build a chain.
