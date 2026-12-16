## Meiosis: Halving and Reshuffling

### Advance Organizer

**Goal.** By the end of this unit you can do three things without help:

1. Draw a cell with 2n = 4 chromosomes through both meiotic divisions, using colored homologs.
2. List its gamete types with probabilities.
3. Show how crossing over adds gamete types that independent assortment alone cannot make.

**Quick refreshers (one line each).**

- *Cell cycle (ch00.it04):* a cell copies its DNA, then splits, and mitosis makes two cells that match the parent.
- *Chance as proportion (ch00.it05):* a probability is the long-run share of trials with a given outcome. The AND rule multiplies independent probabilities, and the OR rule adds mutually exclusive ones.
- *Genes and chromosomes (ch01.it04):* a gene sits at a fixed place on a chromosome, and homologous chromosomes are a matched pair carrying the same genes in the same order.
- *Semiconservative replication (ch02.it01):* copying DNA makes two double helices, each with one old strand and one new strand.
- *Mutation origins (ch05.it01):* a mutation is a change in the base sequence itself that was not repaired, caused by a copying error or damage.

**Three new ideas.** Meiosis makes cells with half the chromosomes (haploid gametes). Independent assortment shuffles whole chromosomes. Crossing over shuffles pieces of chromosomes.

**New words, pre-trained.**

- **Gamete:** an egg or sperm cell.
- **Diploid (2n):** a cell with two full sets of chromosomes, so its chromosomes form homologous pairs.
- **Haploid (n):** a cell with one chromosome from each pair.
- **Zygote:** the first cell formed when a sperm and an egg fuse.
- **Sister copies** (technically *sister chromatids*): the two identical copies of one chromosome made by replication. A **centromere** holds them together, and you count chromosomes by counting centromeres.

**When this applies.** Meiosis happens in the special cells of sexually reproducing eukaryotes that make gametes. Ordinary body cells divide by mitosis.

> [!question] Entry Prediction  
> A diploid cell has 2n = 4: a long pair and a short pair of chromosomes. Suppose gametes were made the way body cells divide, by mitosis.
>
> 1. How many chromosomes would each gamete have?
> 2. What would the zygote have after two gametes fuse, and what happens to the count over several generations?
> 3. If instead the cell has a way to make 2-chromosome gametes, how many *different* gametes can it make? Guess before reading on.

> [!check]- Answer & Why
>
> 1. Mitosis gives each daughter cell a full set, so each gamete would have 4 chromosomes.
> 2. The zygote would have 4 + 4 = 8, then 16, then 32, doubling every generation. The only way to hold the count steady is for gametes to carry half the full number, so meiosis exists to cancel the doubling caused by fertilization.
> 3. Most people guess 2 (one "maternal" gamete, one "paternal"). The real answer is at least 4, as the worked example shows. Guessing 2 treats the whole maternal set as one inseparable block, and chromosomes are separate objects.

### Conceptual Why + Worked Example

#### Why meiosis copies once and divides twice

Halving needs a trick. A cell cannot halve its chromosomes by dividing once, because replication first doubles the DNA, and a single division only takes it back to where it started. So meiosis **copies the DNA once** and then **divides twice**. This copying is the same semiconservative process from the Meselson–Stahl unit, with no extra round of copying before the second division. We track "DNA molecules" (double helices) per cell:

| Stage | Cells | Chromosomes per cell (centromeres) | Double helices per cell |
| --- | --- | --- | --- |
| Starting cell (2n = 4) | 1 | 4 | 4 |
| After copying | 1 | 4 | 8 |
| After Division I | 2 | 2 | 4 |
| After Division II | 4 | 2 | 2 |

The final 2 is half the starting 4. The trick is what each division separates:

- **Mitosis** lines up every chromosome individually and pulls *sister copies* apart.
- **Meiosis Division I** lines up *homologous pairs* and pulls the *homologs* apart.
- **Meiosis Division II** then pulls sister copies apart.

```mermaid
flowchart TD
  A["Starting cell: 2n = 4<br/>2 homologous pairs"] --> B["Copy DNA once<br/>each chromosome becomes 2 sister copies<br/>still counted as 4 chromosomes"]
  B --> C["Division I<br/>homologs pair up, crossing over happens,<br/>then each pair is pulled apart"]
  C --> D["2 cells, each n = 2<br/>each chromosome still has 2 sister copies"]
  D --> E["Division II (no new copying)<br/>sister copies pulled apart"]
  E --> F["4 gametes, each n = 2<br/>one single-copy chromosome from each pair"]
```

| Feature | Mitosis | Meiosis |
| --- | --- | --- |
| Rounds of copying | 1 | 1 |
| Divisions | 1 | 2 |
| Cells made | 2 | 4 |
| Chromosomes per final cell | 2n | n |
| Homologs pair up with each other? | No | Yes (Division I) |
| Products identical to the parent cell? | Yes (barring mutation) | No |

#### Worked Example 1: Independent assortment in a 2n = 4 cell

**Setup.** The long pair carries gene A: the red homolog (from the mother) has version **A**, and the blue homolog (from the father) has version **a**. The short pair carries gene B: red has **B**, blue has **b**. Capital and lowercase letters are only labels for "version 1" and "version 2".

1. **Copy.** Every chromosome becomes two identical sister copies. *Why:* the cell needs enough DNA for four cells.
2. **Pair up at the middle.** At Division I, each homologous pair lines up together. Each pair can face either way: the red homolog on the left or on the right. *Why independent:* the long pair and the short pair are separate physical objects, so how one faces has no effect on the other. Each pair has a 1/2 chance of each facing.
3. **Pull the pairs apart.** One homolog of each pair goes to each side. *Why:* this is the step that halves the count, because each new cell gets one chromosome of each pair, and so one version of each gene.
4. **Division II.** The sister copies separate. No new copying happens.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 650 240" width="100%" role="img" aria-label="Two possible orientations of two homologous pairs at Division I (svg_diagram)">  
<title>Division I orientations for a 2n = 4 cell (svg_diagram)</title>  
<g font-family="sans-serif" font-size="13" text-anchor="middle" fill="currentColor">  
<text x="160" y="18" font-weight="bold">Orientation 1</text>  
<line x1="160" y1="26" x2="160" y2="200" stroke="#888" stroke-dasharray="5 4" />  
<rect x="125" y="34" width="14" height="64" fill="`#d9534f`" /><text x="132" y="114">A</text>  
<rect x="181" y="34" width="14" height="64" fill="`#337ab7`" /><text x="188" y="114">a</text>  
<rect x="125" y="134" width="14" height="36" fill="`#d9534f`" /><text x="132" y="186">B</text>  
<rect x="181" y="134" width="14" height="36" fill="`#337ab7`" /><text x="188" y="186">b</text>  
<text x="160" y="226">Left cell: A B | Right cell: a b</text>  
<text x="490" y="18" font-weight="bold">Orientation 2</text>  
<line x1="490" y1="26" x2="490" y2="200" stroke="#888" stroke-dasharray="5 4" />  
<rect x="455" y="34" width="14" height="64" fill="`#d9534f`" /><text x="462" y="114">A</text>  
<rect x="511" y="34" width="14" height="64" fill="`#337ab7`" /><text x="518" y="114">a</text>  
<rect x="455" y="134" width="14" height="36" fill="`#337ab7`" /><text x="462" y="186">b</text>  
<rect x="511" y="134" width="14" height="36" fill="`#d9534f`" /><text x="518" y="186">B</text>  
<text x="490" y="226">Left cell: A b | Right cell: a B</text>  
</g>  
</svg>

*(Each rod stands for one chromosome. In the real cell each is two sister copies, and the dashed line is where the cell pinches in two.)*

**Reading the gametes.** In Orientation 1, one meiosis makes gametes AB, AB, ab, ab. In Orientation 2 it makes Ab, Ab, aB, aB. Each orientation occurs in half of all meioses, so over many meioses each gamete type's share follows from the AND rule:

| Gamete | Long chromosome is red (1/2) AND short is... | Probability |
| --- | --- | --- |
| A B | red (1/2) | 1/4 |
| a b | blue (1/2) | 1/4 |
| A b | blue (1/2) | 1/4 |
| a B | red (1/2) | 1/4 |

A *single* meiosis shows only two types here. The full list of four is a property of the cell over many meioses, which is sampling variation applied to gametes.

**General rule.** A cell with $n$ homologous pairs has $2^n$ possible chromosome combinations in its gametes, each with probability $(1/2)^n$. A human cell has $n = 23$ pairs, so $2^{23} = 8{,}388{,}608$, about $8.4 \times 10^6$ combinations from independent assortment alone.

> [!warning] Misconception: "A gamete carries both versions of every gene"  
> **Refutation.** Step 3 sends one homolog of each pair to each side, so a gamete gets one chromosome per pair and therefore one version of each gene (A *or* a, never both). After Division I a cell still holds two sister copies of its chromosome, but they are identical copies (A with A), not two different versions. Halving the chromosome number halves the versions too.

#### Worked Example 2: Crossing over adds combinations

Independent assortment only recombines whole chromosomes, so genes on the *same* chromosome always travel together. Add a gene C on the long chromosome, further along it than A: red carries **A C** and blue carries **a c**. Without crossing over, the long chromosome can only give AC or ac.

During Division I, while the homologs are paired side by side, gene by gene, cell enzymes can cut the sugar–phosphate backbones of one red copy and one blue copy at the *same position* and rejoin them crosswise. This is **crossing over**. Take a cut between A and C:

| Copy (long chromosome) | Before | After a crossover between A and C |
| --- | --- | --- |
| Red copy 1 | A C | **A c** (right-hand piece swapped) |
| Red copy 2 | A C | A C (not involved) |
| Blue copy 1 | a c | **a C** (right-hand piece swapped) |
| Blue copy 2 | a c | a c (not involved) |

Division II sends each of the four copies to a different gamete, so this one meiosis makes four different long chromosomes: AC, Ac, aC, ac. The swap is exact, with the same position and the same length, so no DNA is gained or lost.

To keep the arithmetic simple, assume a crossover falls between A and C in *every* meiosis (the Boundary section removes this assumption). The long chromosome then gives four versions at 1/4 each. Independent assortment with the short pair (B or b, 1/2 each) gives:

$$
\tfrac14 \times \tfrac12 = \tfrac18 \text{ for each of 8 gamete types}
$$

Crossing over doubled the list from 4 types to 8.

#### Worked Example 3: Reshuffling is not mutation (a base-level trace)

Here are 12 bases of the coding strand, written 5'→3', from the same gene region on the two homologs. They are two versions of the gene. Read it as mRNA by swapping T for U, then translate with the table.

| Position | 1–3 | 4–6 | 7–9 | 10–12 |
| --- | --- | --- | --- | --- |
| Red | ATG | GAA | CTT | AAA |
| Blue | ATG | AAA | CTT | ACA |

| Codon | AUG | GAA | AAA | CUU | ACA | CCU |
| --- | --- | --- | --- | --- | --- | --- |
| Amino acid | Met | Glu | Lys | Leu | Thr | Pro |

- **Red** reads AUG GAA CUU AAA, which is Met–Glu–Leu–Lys.
- **Blue** reads AUG AAA CUU ACA, which is Met–Lys–Leu–Thr.

They differ at position 4 (G vs A) and position 11 (A vs C). Now a crossover cuts both homologs after position 9 and swaps the tails (the complementary strand swaps as a unit, so we track one strand):

- **Recombinant 1** = red positions 1–9 + blue positions 10–12 = ATG GAA CTT ACA, which reads Met–Glu–Leu–**Thr**.
- **Recombinant 2** = blue positions 1–9 + red positions 10–12 = ATG AAA CTT AAA, which reads Met–Lys–Leu–**Lys**.

Neither recombinant matches either parent, so these are two new combinations. Yet check each position of each recombinant against the parents: every base equals the base found at that same position in the red or the blue chromosome. **No new base appeared anywhere.**

> [!warning] Misconception: "Meiotic reshuffling is the same thing as mutation"  
> **Refutation.** Reshuffling rearranges versions that already exist. A mutation changes the base sequence itself, so a base appears that neither parent chromosome had at that position. The base-by-base check above separates them: reshuffling passes it, and mutation fails it. A copying error in the replication step before meiosis can still cause a mutation, but that is a separate event from the shuffling.

### Faded Example

**Part 1: gamete counting (three pairs).** A cell has 2n = 6: a long pair, a medium pair, and a short pair. Red homologs carry A, B, D and blue homologs carry a, b, d. There is no crossing over.

- Step 1 (done): each pair faces either way independently, so each pair contributes a factor of 2 to the count of types.
- Step 2 (done): the total number of gamete types is $2 \times 2 \times 2 = 8$.
- Step 3 (yours): what is the probability of each single type, such as A B D?
- Step 4 (yours): what is the probability that a gamete gets the blue chromosome from at least... *exactly* two pairs and the red chromosome from the third? Count which types qualify, then add.

> [!question] Faded Part 1: fill in Steps 3 and 4  
> Write the probability of A B D, and the probability of a gamete containing exactly two blue chromosomes.

> [!check]- Answer & Why  
> **Step 3:** each pair gives red with probability 1/2 independently, so by the AND rule $\tfrac12 \times \tfrac12 \times \tfrac12 = \tfrac18$. Each of the 8 types has probability 1/8, and the eight probabilities sum to 1.  
> **Step 4:** the qualifying types have two blue chromosomes and one red: A b d, a B d, a b D. That is 3 types, and the OR rule applies because they are mutually exclusive, so $3 \times \tfrac18 = \tfrac38$.

**Part 2: where the cut falls.** Use the Worked Example 3 sequences. This time the crossover cuts after position 3 (the end of ATG).

- Step 1 (done): swap the tails after position 3. Recombinant X = red 1–3 + blue 4–12. Recombinant Y = blue 1–3 + red 4–12.
- Step 2 (yours): write X and Y and translate each.
- Step 3 (yours): are X and Y new combinations? Explain why or why not.

> [!question] Faded Part 2: fill in Steps 2 and 3  
> Write X and Y as codons and as amino acids, then compare them with the parents.

> [!check]- Answer & Why  
> **Step 2:** X = ATG + AAA CTT ACA = ATG AAA CTT ACA = Met–Lys–Leu–Thr. Y = ATG + GAA CTT AAA = ATG GAA CTT AAA = Met–Glu–Leu–Lys.  
> **Step 3:** X is identical to the blue chromosome and Y is identical to the red one. The cut fell before both differing positions (4 and 11), so the pieces that swapped were identical (ATG in both). A crossover creates a new combination only when it lands *between* two positions where the homologs differ.

### Boundary Conditions & Failure Modes

**1. Linkage: genes close together tend to travel together.** The "every meiosis" assumption in Example 2 fails for nearby genes. If a crossover lands between two genes in only a fraction $f$ of meioses, then only those meioses make recombinant gametes, and even then only 2 of the 4 gametes are recombinant. So:

$$
\text{recombinant gametes} = f \times \tfrac12
$$

With $f = 0.20$, recombinant gametes are $0.20 \times 0.5 = 10\%$ (5% each type), and parental types AC and ac are 45% each. The maximum is 50%, which is exactly what independent assortment gives for genes on different chromosomes. Genes far apart on a chromosome, with a crossover between them in nearly every meiosis, behave as if they were on different chromosomes.

**2. Independent assortment applies across different pairs**, not between genes on the same chromosome.

**3. Crossing over adds nothing** if it lands outside the interval between differing positions (Faded Part 2), and it adds no extra types for a gene whose two homologs carry the same version.

**4. Halving can fail.** Rarely, a pair or a sister-copy set fails to separate, and the gamete ends up with the wrong chromosome number. "Each gamete gets one per pair" is the normal outcome, not a guarantee.

**5. Meiosis is not the only source of change.** Reshuffling makes new combinations. New versions of a gene come only from mutation.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> A cell has 2n = 4. The long pair carries genes P and Q: the red homolog has **P Q** and the blue has **p q**. The short pair carries gene R: red has **R**, blue has **r**.  
> (a) With no crossing over, list every gamete type and its probability.  
> (b) A crossover falls between P and Q in every meiosis. List the types and probabilities now.  
> (c) How many gamete types did crossing over add?

> [!check]- Answer & Why  
> **(a)** The long chromosome gives PQ or pq (1/2 each), and the short gives R or r (1/2 each). Four types, each $\tfrac12 \times \tfrac12 = \tfrac14$: PQR, PQr, pqR, pqr.  
> **(b)** The long chromosome now gives PQ, Pq, pQ, pq at 1/4 each. Combined with R or r at 1/2 each, there are eight types at $\tfrac14 \times \tfrac12 = \tfrac18$ each: PQR, PQr, PqR, Pqr, pQR, pQr, pqR, pqr.  
> **(c)** Four more types (8 − 4). Pq and pQ are new on the long chromosome, and each pairs with R or r.

> [!question] Transfer: New Cases
>
> 1. A species has 2n = 8. How many chromosome combinations can its gametes carry from independent assortment alone, and what is the probability that a gamete carries all four red chromosomes?
> 2. For two genes on one chromosome, a crossover falls between them in 30% of meioses. What proportion of gametes are recombinant, and what is the probability of each single recombinant type?
> 3. A student says, "This gamete carries P and p, so it carries both versions." Diagnose the error.
> 4. The parents' 12-base stretches are Red ATG GAA CTT AAA and Blue ATG AAA CTT ACA. Two gamete chromosomes show ATG GAA CTT ACA and ATG GAA CCT ACA. Classify each as reshuffling or mutation, and give the protein change for the second.

> [!check]- Answer & Why
>
> 1. 2n = 8 means 4 pairs, so $2^4 = 16$ combinations. The chance of all four red is $(\tfrac12)^4 = \tfrac1{16}$, the same as any other single combination.
> 2. Recombinant gametes are $0.30 \times \tfrac12 = 0.15 = 15\%$, because only half the gametes from a crossover meiosis are recombinant. Each of the two recombinant types is 7.5%. Parental types total 85%, which is 42.5% each.
> 3. Division I sends one homolog of each pair to each side, so a gamete gets one chromosome per pair and one version of the gene. If a cell appears to hold P and p after Division I, that only describes the cell before Division II, and the gametes still end up with one version each (barring a rare failure to separate).
> 4. ATG GAA CTT ACA is **reshuffling**: positions 1–9 match red and 10–12 match blue, so every base matches one parent at that position. ATG GAA CCT ACA is **mutation**: position 8 is C, but both parents have T there, so a base appeared that neither parent had. Codon 3 changed from CUU (Leu) to CCU (Pro), a missense change.

### Retention Anchors

| Trigger | Action |
| --- | --- |
| "List the gamete types" | Count pairs $n$, then $2^n$ types at $(1/2)^n$ each. Add crossover types for genes on the same chromosome. |
| Two genes on different chromosomes | Independent assortment applies, so multiply 1/2 × 1/2 by the AND rule. |
| Two genes on the same chromosome | A crossover between them is needed to separate their versions. Recombinant share = $f \times \tfrac12$, capped at 50%. |
| "Is this new sequence a mutation?" | Check every position against both parents. A base that matches neither parent is a mutation. |
| Counting DNA at each stage | Copy once (double the helices), Division I (separates homologs), Division II (separates sister copies). |

**Invariants.**

- Meiosis copies once and divides twice, giving 4 haploid cells from 1 diploid cell.
- Gametes carry one version of each gene.
- The crossover swap is exact, so no bases are gained or lost.

**Error traps.**

- Counting only 2 gamete types for a 2n = 4 cell, which treats the maternal chromosomes as one block.
- Confusing "two sister copies" with "two versions".
- Calling a new combination of existing versions a mutation.
- Assuming a crossover always creates a new combination (not if it lands outside the differing positions).

**Next:** ch07.it02 uses these gamete lists to follow one pair of versions through crosses.
