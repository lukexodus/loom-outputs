## Reading Common Descent from Sequences

### Advance Organizer

**Where you are.** Last unit showed that once gene flow stops, two gene pools collect different mutations and drift apart (speciation). This unit runs that story backward. Given the DNA of today's lineages (a *lineage* is a line of descent, here one living species), can we work out who split from whom, and which positions in a gene selection has been protecting?

**Refreshers (one sentence each).**

- A *silent* substitution changes a codon without changing its amino acid, a *missense* substitution changes the amino acid, and a *nonsense* substitution creates a stop codon (ch05.it02).
- Codons are read as non-overlapping triplets, so an insertion or deletion of one or two letters would shift every later codon. Every sequence below is an in-frame stretch of the same length, so codons line up across lineages (ch04.it01).

**Why these first.** The method counts changes and then sorts them into "amino acid changed" and "amino acid unchanged." That sorting needs codon-level reading.

**Three new ideas this unit adds:**

| New idea | Plain meaning |
| --- | --- |
| Sequence homology and shared derived changes | *Homology* is similarity inherited from a common ancestral sequence. A *shared derived change* is a letter that differs from the ancestral letter and is carried by two or more lineages, because the change happened once in their shared ancestor. |
| Evolutionary tree | A diagram of branching ancestry that shows which lineages split from a common ancestor more recently. |
| Selective constraint | A shortage of amino-acid-changing differences at some positions, because selection removed most such mutations before they spread. |

> [!question] Entry Prediction  
> Four hand-copied versions of a recipe. Copy **R** comes from a separate, much older chain of copying and is our reference. Copies **A**, **B**, and **C** descend from one shared parent copy.
>
| Copy | Word 1 | Word 2 | Word 3 |
| --- | --- | --- | --- |
| R | flour | sugar | butter |
| A | flower | sugr | butter |
| B | flower | sugr | buter |
| C | flour | sugar | buttr |
>
> 1. Which two of A, B, C were most likely copied from a common intermediate copy, rather than separately from the shared parent?
> 2. What is your reason?
> 3. What could make that reason misleading?
>
> Commit to an answer before opening the key.

> [!check]- Answer & Why
>
> 1. **A and B.**
> 2. Both contain two unusual errors ("flower," "sugr") that neither R nor C has. One slip made once in an intermediate copy, then copied faithfully by A and B, explains both errors. Making the same two slips independently would be a coincidence, and two independent coincidences are much less likely than one event ($\text{AND}$ rule: multiply the small chances).
> 3. If the error is one many people make, two scribes could make it independently. DNA has only four letters, so independent changes at the same spot can easily match. A single shared error is weaker evidence than two.
>
> This is the whole logic of the unit: **shared mistakes point to shared ancestors, but only if a matching mistake is hard to produce twice by accident.**

### Concrete-to-Abstract Model

#### Step 1: a concrete case, four short genes

These sequences are **invented for teaching, not real genes.** *Aligned* means written so that each column is the same position in the gene. A *site* is one column, numbered 1 to 15 from the left. **O** is the *outgroup*: a lineage known from other evidence to have split off *before* A, B, and C shared an ancestor. Its letters serve as a stand-in for the ancestral letters.

| Lineage | Codon 1 (sites 1–3) | Codon 2 (4–6) | Codon 3 (7–9) | Codon 4 (10–12) | Codon 5 (13–15) |
| --- | --- | --- | --- | --- | --- |
| O (outgroup) | GCT | AAA | GGT | CTG | GAA |
| A | GCC | AAA | GGC | CTA | GAA |
| B | GCC | AAA | GGC | CTG | GAG |
| C | GCT | GAA | GGT | CTA | GAA |

Codon key for this gene:

| Amino acid | Codons used here |
| --- | --- |
| Ala (alanine) | GCT, GCC |
| Lys (lysine) | AAA |
| Glu (glutamate) | GAA, GAG |
| Gly (glycine) | GGT, GGC |
| Leu (leucine) | CTG, CTA |

Translating each row codon by codon:

- **O:** Ala–Lys–Gly–Leu–Glu
- **A:** Ala–Lys–Gly–Leu–Glu
- **B:** Ala–Lys–Gly–Leu–Glu
- **C:** Ala–**Glu**–Gly–Leu–Glu

The DNA texts differ in several places, yet the proteins differ in only one amino acid (C, codon 2). Hold onto that gap, because it is the raw material for the constraint idea.

#### Step 2: the structure, what a tree is

A tree is a hypothesis about branching ancestry. Time runs from the top (past) to the bottom (present). The labels here are placeholders, not our data.

```mermaid
graph TD
  ROOT["Root: ancestor of all four lineages"] --> OUT["Tip: outgroup"]
  ROOT --> N1["Node: ancestor of tips 1, 2, 3"]
  N1 --> T1["Tip 1"]
  N1 --> N2["Node: ancestor of tips 2 and 3"]
  N2 --> T2["Tip 2"]
  N2 --> T3["Tip 3"]
```

- A **tip** is a living lineage we sequenced.
- A **node** is a split, standing for an ancestral population that no longer exists as such.
- A **branch** is the line between nodes or tips. Mutations that happen along a branch are inherited by everything below it.
- Tips 2 and 3 are **sister** lineages: they share a node that tip 1 does not.

#### Step 3: the invariant

1. **Shared derived letter, one event.** A letter that two lineages share and the outgroup lacks is best explained by *one* mutation in their common ancestor, not two separate ones.
2. **Fewest-changes rule.** Of all possible trees, prefer the one that needs the fewest total mutations to produce the observed letters. (The formal name is *parsimony*.)
3. **Constraint is a shortage.** Mutation strikes silent and amino-acid-changing positions blindly, with no regard to need. Selection then filters what survives. If amino-acid-changing differences are scarcer than expected, selection has probably protected those positions.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: the full trace on the four genes

**Step 1: find the variable sites.** Compare columns. Sites 3, 4, 9, 12, and 15 vary. All other sites are identical in all four lineages.

| Site | O | A | B | C |
| --- | --- | --- | --- | --- |
| 3 | T | C | C | T |
| 4 | A | A | A | G |
| 9 | T | C | C | T |
| 12 | G | A | G | A |
| 15 | A | A | G | A |

**Step 2: sort the sites.** A site where *one* lineage differs (4 and 15) is a *private* change. It costs exactly one mutation on *every* possible tree, so it cannot help choose between trees. A site where two lineages share a letter the other two lack (3, 9, and 12) is *informative*. Its cost depends on the tree, and that is what distinguishes them.

**Step 3: score the three possible groupings.** With O as the outgroup, the question is which pair of A, B, C is sister.

| Sisters | Site 3 | Site 9 | Site 12 | Sites 4 + 15 | Total changes |
| --- | --- | --- | --- | --- | --- |
| A + B | 1 | 1 | 2 | 2 | **6** |
| A + C | 2 | 2 | 1 | 2 | 7 |
| B + C | 2 | 2 | 2 | 2 | 8 |

For example, at site 3, A and B both carry C while C and O carry T. If A and B are sister, one T→C change on the branch to their shared ancestor explains both. If they are not sister, the C must arise twice.

**Step 4: place the changes on the winning tree.**

```mermaid
graph TD
  ROOT["Root"] --> O["O (outgroup)"]
  ROOT --> N1["Ancestor of A, B, C"]
  N1 -->|"site 4: A to G (Lys to Glu)<br/>site 12: G to A (silent)"| C["C"]
  N1 -->|"site 3: T to C (silent)<br/>site 9: T to C (silent)"| N2["Ancestor of A and B"]
  N2 -->|"site 12: G to A (silent)"| A["A"]
  N2 -->|"site 15: A to G (silent)"| B["B"]
```

Sites 3 and 9 are shared derived changes that support grouping A and B. The other four changes are private to single branches.

**Step 5: where this tree could mislead.** Site 12 favors a different grouping (A + C), and our tree explains it as two independent G→A changes. From the data alone we cannot tell whether that is a repeated mutation or a sign our tree is wrong. [Unverified]

| Threat | What it does | Seen here? |
| --- | --- | --- |
| Short sequences | Few informative sites, so one extra change can flip the answer | Only 3 informative sites |
| Repeated mutation | Same letter arises twice, mimicking shared ancestry | Site 12 |
| Horizontal gene transfer | A gene moves between lineages (as in bacterial transformation), so the gene's history differs from the species' history | Not testable with this data |
| Outgroup as ancestor stand-in | O has also evolved since the root, so some of its letters may be derived, not ancestral | Assumed, not checked |

**Step 6: read constraint.** Tally the six mutation events on the tree.

- **Silent events:** site 3 (1), site 9 (1), site 12 (2), site 15 (1). That is 5.
- **Amino-acid-changing events:** site 4 (1). That is 1.

If mutation were blind and nothing filtered it, about 3 in 4 events would change an amino acid. That is a rounded teaching figure. For example, the codon GCT has 9 possible one-letter changes. The 3 at position 3 all give Ala (silent), and the 6 at positions 1–2 all change the amino acid. Other codons have fewer silent options, so the average across the code is about 1 silent in 4.

$$
\text{expected amino-acid-changing events} = 6 \times \tfrac{3}{4} = 4.5 \quad\text{vs. observed } 1
$$

**[Inference]** Selection has likely removed most amino-acid-changing mutations in this gene. Six events is a tiny sample, so this is a hint, not proof.

The pattern also shows up by site class:

| Site class | Number of sites | Variable sites |
| --- | --- | --- |
| 1st and 2nd codon positions (these set the amino acid) | 10 | 1 (site 4) |
| 3rd codon positions (often silent) | 5 | 4 (sites 3, 9, 12, 15) |

**[Inference]** The first and second positions are the likelier candidates for constraint. One changing event did survive (Lys→Glu in C). Constraint lowers the rate of such changes but does not forbid them.

None of this means silent mutations were "needed" or that mutations arose "to fix" anything. Both kinds arose blindly, and selection filtered which ones remained.

#### Faded example: you finish the trace

Steps 1 and 2 are done for you. Invented data again.

| Lineage | Codon 1 (sites 1–3) | Codon 2 (4–6) | Codon 3 (7–9) | Codon 4 (10–12) |
| --- | --- | --- | --- | --- |
| O (outgroup) | TTT | CCG | GAT | AAA |
| P | TTC | CCA | GAT | AAA |
| Q | TTC | CCA | GAC | AAA |
| R | TTT | CCG | GAT | AGA |

| Amino acid | Codons used |
| --- | --- |
| Phe | TTT, TTC |
| Pro | CCG, CCA |
| Asp | GAT, GAC |
| Lys | AAA |
| Arg | AGA |

**Done for you:** the variable sites are 3, 6, 9, and 11. Sites 3 and 6 are informative (P and Q share a letter that O and R lack). Sites 9 (Q only) and 11 (R only) are private.

> [!question]  
> (a) Score the three groupings (P+Q, P+R, Q+R sister) with total changes, as in the worked example.  
> (b) State the winning tree and place all four changes on its branches.  
> (c) Tally silent versus amino-acid-changing events, and compute how many changing events you would expect if about 3 in 4 events change an amino acid.  
> (d) What do you conclude about constraint, and how confident are you?

> [!check]- Answer & Why  
> (a) **P+Q: 4. P+R: 6. Q+R: 6.** Sites 3 and 6 each cost 1 if P and Q are sister and 2 otherwise. The two private sites cost 1 each on every tree.
>
> (b) **Tree: ((P, Q), R) with O outside.**
>
> - On the shared branch to P and Q's ancestor: site 3 T→C (silent) and site 6 G→A (silent).
> - On Q's branch: site 9 T→C (silent).
> - On R's branch: site 11 A→G (AAA→AGA, Lys→Arg, a missense change).
>
> (c) **3 silent, 1 changing.** Expected changing: $4 \times \tfrac{3}{4} = 3$. Observed: 1.
>
> (d) **[Inference]** This is a mild hint of constraint, since changing events fall short of expectation. Four events is far too few to be confident. The one surviving changing event, Lys→Arg, swaps one positively charged side chain for another, so it is the mildest kind of amino-acid change and selection may well tolerate it. No informative site conflicts here, which makes the P+Q grouping more secure than in the worked example, though it still rests on only two informative sites.

#### Misconception repair

**Misconception 1: "Humans evolved from chimpanzees."** Use the tree logic. In our worked tree, A and B are sister lineages joined at a node. That node is an ancestral population that was *neither* A *nor* B, and A did not come from B. C also carries a change (site 4) that A and B lack. If A had descended from C, it would have to carry that change, or have it reversed exactly, which is unlikely. Humans and chimpanzees stand in the same relationship. They are each other's closest living relatives, meaning sister lineages that share an ancestral population neither of them is. Each lineage has accumulated its own private changes since the split, and living chimpanzees are a *tip*, not an ancestor.

**Misconception 2: "Some living species are more evolved than others."** Every tip on a tree sits at the end of the same elapsed time since the root. In our tree, C's branch has 2 recorded changes and B's has 1, but that count reflects mutation rate, selection, and chance, not rank or progress. The outgroup O has also had as much time since the root as A, B, or C, so it is no "primitive" version of the others. It is simply a lineage that branched off earlier.

### Exit Check (Production & Transfer)

> [!question]  
> **Part 1: explain in your own words (3–4 sentences).**  
> (i) Why does a letter shared by two lineages and absent from the outgroup support their being sister lineages?  
> (ii) A friend says: "C has more private changes than B, so C is more evolved." What is wrong with that?

> [!check]- Answer & Why  
> (i) A shared derived letter is best explained by **one** mutation in the lineages' common ancestor, which both then inherit. Producing the same letter twice independently is a less likely coincidence, and several shared derived letters make the coincidence story less likely still.  
> (ii) Count of private changes measures how many mutations were recorded along one branch. It depends on mutation rate, selection, and chance. Both C and B have had the same elapsed time since their shared ancestor, so neither is "more evolved." There is no ladder, only branching.

> [!question]  
> **Part 2: transfer to new data (invented).**
>
| Lineage | Codon 1 (1–3) | Codon 2 (4–6) | Codon 3 (7–9) | Codon 4 (10–12) |
| --- | --- | --- | --- | --- |
| O (outgroup) | GTT | AAT | TCT | ACT |
| W | GTC | AAC | TCT | ACT |
| X | GTC | AAC | TCC | ACT |
| Y | GTT | AAT | TCC | ACC |
>
| Amino acid | Codons used |
| --- | --- |
| Val | GTT, GTC |
| Asn | AAT, AAC |
| Ser | TCT, TCC |
| Thr | ACT, ACC |
>
> (a) Which pair of W, X, Y is sister? Show the change counts for all three groupings.  
> (b) Which site conflicts with your answer, and what is one explanation for it? Classify every change as silent or amino-acid-changing.  
> (c) Two genes are compared between the *same* pair of species, and the genes have the same length. Gene P has 9 silent and 21 amino-acid-changing differences. Gene Q has 9 silent and 1 amino-acid-changing difference. Using "about 3 changing for every 1 silent if unconstrained," which gene looks constrained, and what does the equal silent count tell you?

> [!check]- Answer & Why  
> (a) **W and X are sister** (tree: ((W, X), Y) with O outside). Informative sites: 3 and 6 (W and X share C; O and Y have T) and 9 (X and Y share C; O and W have T). Site 12 is private to Y and costs 1 everywhere.
>
| Sisters | Site 3 | Site 6 | Site 9 | Site 12 | Total |
| --- | --- | --- | --- | --- | --- |
| W + X | 1 | 1 | 2 | 1 | **5** |
| X + Y | 2 | 2 | 1 | 1 | 6 |
| W + Y | 2 | 2 | 2 | 1 | 7 |
>
> (b) **Site 9** conflicts, since it groups X with Y. The winning tree explains it as two independent T→C changes (in X and in Y). That could be a repeated mutation, though the data alone cannot confirm it. [Unverified] Every change is silent: GTT/GTC Val, AAT/AAC Asn, TCT/TCC Ser, and ACT/ACC Thr. That is 5 silent events and 0 changing events. About 3.75 changing events would be expected at 3 in 4, but with only 5 events this is a hint, not proof. [Inference]
>
> (c) **Gene Q looks constrained.** Equal silent counts (9 each) suggest the same mutation supply and elapsed time. At about 3 changing per silent, 9 silent events would predict about 27 changing differences if unconstrained. Gene P shows 21, which is close to expectation and suggests little constraint. Gene Q shows only 1. The most likely reading is that selection removed nearly all amino-acid-changing mutations in Q. [Inference] It does *not* mean Q mutated less, because the matching silent counts say mutation supply was similar.

### Retention Anchors

**Core primitives**

- Homology means similarity inherited from a common ancestral sequence.
- A shared derived change is a changed letter carried by two or more lineages.
- An outgroup is a lineage that branched off earlier, used as a stand-in for ancestral letters.
- A tree has tips (living lineages), nodes (ancestral splits), branches (where changes accumulate), and sister lineages.
- The fewest-changes rule picks the tree needing the fewest total mutations. Private changes never help choose.
- The silent versus amino-acid-changing tally compares observed counts against about 3 in 4 expected to change an amino acid.

**Causal edges**

- Mutation in a common ancestor → inherited by all descendants → a shared derived letter in sister lineages.
- Blind mutation → selection filters it → fewer amino-acid-changing differences than expected = constraint.
- More informative sites that agree → a more secure tree.

**Boundary conditions**

- Short sequences give few informative sites, so one extra change can flip the tree.
- Repeated mutation can mimic shared ancestry (four letters only).
- Horizontal gene transfer makes a gene's history differ from the species' history.
- The outgroup's letters are a proxy for ancestral letters, not certain ones.
- Constraint is a tendency, not an absolute, and small counts give only hints.

**Spiral links**

- Silent, missense, and nonsense (ch05.it02) are the categories that let us sort every change.
- Codons and reading frames (ch04.it01) are what make columns in an alignment comparable.
