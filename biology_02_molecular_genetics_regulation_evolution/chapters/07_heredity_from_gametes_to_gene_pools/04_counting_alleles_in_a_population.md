## Counting Alleles in a Population

### Advance Organizer

**Goal.** Turn a list of individuals into genotype frequencies and allele frequencies, then use allele frequencies to decide whether a population has evolved at one gene.

**What you already know**

- **Segregation and dominance:** an `Aa` individual passes `A` to about half its gametes (sex cells) and `a` to the other half, and under complete dominance `AA` and `Aa` look the same.
- **Fractions, decimals, percentages:** $12/20 = 0.60 = 60$ percent.

**Three new ideas**

| Term | Plain meaning |
| --- | --- |
| **Population gene pool** | All the gene copies carried by a **population** (members of one species in one place that can interbreed). Here we look at one gene at a time. |
| **Genotype frequency** | The fraction of **individuals** that have a particular genotype |
| **Allele frequency** | The fraction of **gene copies** that are a particular allele |

**When to use this procedure.** Use it when you know the genotypes of individuals and want to describe a population or compare generations. The basic version assumes a **diploid** organism (two copies of each chromosome) and a gene with two alleles that is not on a sex chromosome.

> [!question] Entry Prediction  
> A meadow has 10 wildflowers. In this made-up species, purple (allele `A`) is completely dominant over white (allele `a`). You see 8 purple plants and 2 white plants.
>
> 1. What is the frequency of allele `A`?
> 2. One purple plant is shaded and later produces paler flowers. Has the population evolved?

> [!check]- Answer & Why  
> **1. You cannot tell from colour alone.** The tempting answer is 0.8, but that is the frequency of the purple **phenotype** (visible trait).
>
> There are 20 gene copies. The 2 white plants are `aa`, giving 4 copies of `a`. Each purple plant could be `AA` or `Aa`:
>
> - If all 8 are `Aa`, there are 8 copies of `A`, so its frequency is $8/20 = 0.4$.
> - If all 8 are `AA`, there are 16 copies of `A`, so its frequency is $16/20 = 0.8$.
>
> The true value lies from 0.4 to 0.8.
>
> **2. No.** One plant's appearance changed in response to its environment. Nothing shows that any allele count changed from one generation to the next.

### Conceptual Why + Worked Example

#### Why count copies instead of plants?

A parent does not hand its whole genotype to its offspring. Meiosis separates the two copies, so each gamete carries only one. Genotypes are taken apart and rebuilt every generation, while alleles are what get copied and passed on. To track inheritance across a population, we therefore count allele copies.

#### Start with the DNA

Suppose the flower gene encodes a pigment-making enzyme. Here are the first five codons of its **coding strand** (the DNA strand that matches the mRNA, with T in place of U).

| Allele | Coding strand, 5'→3' | mRNA, 5'→3' | Translation |
| --- | --- | --- | --- |
| `A` | ATG GCT **C**AA GGT TAC | AUG GCU **C**AA GGU UAC | Met–Ala–Gln–Gly–Tyr… |
| `a` | ATG GCT **T**AA GGT TAC | AUG GCU **U**AA GGU UAC | Met–Ala–**Stop** |

The single C→T change turns a glutamine codon into a stop codon. This **nonsense substitution** cuts the protein short. We will assume the short protein does not work and that one working copy makes enough pigment, which is why `Aa` plants are purple.

#### Read all 10 plants

Each plant is sequenced at that one position. C marks an `A` allele and T marks an `a` allele.

| Plant | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Two bases | C C | C T | T T | C C | T C | C C | C T | T T | C C | T C |
| Genotype | AA | Aa | aa | AA | Aa | AA | Aa | aa | AA | Aa |

#### Run the procedure

**Step 1. Tally genotypes.** `AA` = 4, `Aa` = 4, `aa` = 2.  
*Why:* checking that $4+4+2 = 10$ catches a skipped or double-counted plant.

**Step 2. Divide by the number of individuals.**

$$
f(AA)=\frac{4}{10}=0.4 \qquad f(Aa)=\frac{4}{10}=0.4 \qquad f(aa)=\frac{2}{10}=0.2
$$

*Why:* a genotype belongs to a whole individual, so the denominator is individuals.

**Step 3. Open each plant and count copies.**

| Genotype | Plants | `A` copies | `a` copies |
| --- | --- | --- | --- |
| AA | 4 | 8 | 0 |
| Aa | 4 | 4 | 4 |
| aa | 2 | 0 | 4 |
| **Total** | **10** | **12** | **8** |

*Why:* a homozygote (two matching alleles) adds two copies of one allele. A heterozygote (two different alleles) adds one of each.

**Step 4. Divide by the number of gene copies.** We call the frequency of `A` $p$ and the frequency of `a` $q$.

$$
p=\frac{12}{20}=0.6 \qquad q=\frac{8}{20}=0.4
$$

**Step 5. Check.** With only two alleles, every copy is one or the other, so $p+q=1$. Here $0.6+0.4=1$.

```mermaid
flowchart TD
    I["10 plants"] --> G["Genotype tally: AA 4, Aa 4, aa 2"]
    G -->|"divide by 10 individuals"| GF["Genotype frequencies: 0.4, 0.4, 0.2"]
    G -->|"count 2 copies per plant"| C["Gene pool: 20 copies, A 12 and a 8"]
    C -->|"divide by 20 copies"| AF["Allele frequencies: A 0.6, a 0.4"]
```

#### The general rule

If $N_{AA}$, $N_{Aa}$, and $N_{aa}$ are the numbers of individuals and $N$ is their total:

$$
p=\frac{2N_{AA}+N_{Aa}}{2N} \qquad q=\frac{2N_{aa}+N_{Aa}}{2N}
$$

Splitting the first fraction gives a shortcut from genotype frequencies:

$$
p=f(AA)+\tfrac{1}{2}f(Aa)=0.4+0.2=0.6
$$

The half appears because only one of a heterozygote's two copies is `A`.

#### Compare generations

**Evolution**, in population genetics, is a change in a population's allele frequencies across generations.

The next generation of 10 plants has 6 `AA`, 2 `Aa`, and 2 `aa`.

| Measure | First generation | Next generation |
| --- | --- | --- |
| Purple phenotype frequency | 0.8 | 0.8 |
| Frequency of `A` | $12/20=0.6$ | $14/20=0.7$ |

The meadow looks just as purple, yet `A` rose by 0.1. If these 10 plants are the **whole** population, it evolved at this gene.

If they are only a **sample** from a large meadow, be cautious. The difference is just 2 copies out of 20, and picking a different 10 plants could easily produce a gap that large. A larger sample would give a more reliable estimate.

Notice also what the counts do not tell you: **why** the frequency changed.

#### Why one plant's change is not evolution

| Change during one plant's life | Effect on the next generation's allele counts |
| --- | --- |
| Shade makes its flowers paler | None from this change itself, because the DNA sequence passed on is the same |
| A **somatic** mutation (in a body cell) makes one petal white, and the changed cells produce no gametes | None, because the new allele is not passed on |
| A **germline** mutation (in the cell line that makes gametes) creates a new allele | Can add it to the next generation, if a gamete carrying it forms an offspring |

The third row is where new alleles come from: DNA copying errors or damage that escape repair. A new allele starts as a single copy. Among 10 diploid plants that is $1/20=0.05$, but among a million plants it is $1/2{,}000{,}000=0.0000005$.

### Faded Example

A made-up beetle population has two alleles, `D` and `d`. All individuals are counted.

> [!question] Fill the blanks  
> **Parent generation:** 22 `DD`, 12 `Dd`, 16 `dd`.
>
> 1. Total individuals: 50. Total gene copies: ____
> 2. Genotype frequencies: `DD` = $22/50 = 0.44$, `Dd` = ____, `dd` = ____
> 3. `D` copies: $2(22) + 12 = 56$. `d` copies: ____
> 4. Frequency of `D` = ____ and of `d` = ____
>
> **Offspring generation:** 10 `DD`, 24 `Dd`, 6 `dd`.
>
> 5. Frequency of `D` = ____
> 6. `D` is completely dominant. How did the dominant phenotype frequency change, and how did the frequency of `D` change?

> [!check]- Answer & Why
>
> 1. **100 copies**, because each of the 50 diploid beetles has two.
> 2. `Dd` = $12/50=$ **0.24** and `dd` = $16/50=$ **0.32**. The three genotype frequencies sum to 1.
> 3. $2(16)+12=$ **44**. As a check, $56+44=100$.
> 4. `D` = **0.56** and `d` = **0.44**.
> 5. There are 40 offspring and 80 copies: $(2\times10+24)/80 = 44/80=$ **0.55**.
> 6. The dominant phenotype rose from $34/50=0.68$ to $34/40=0.85$, while `D` fell from 0.56 to 0.55.
>
> **Why they can move in opposite directions:** phenotype counts individuals with at least one `D`. Allele frequency counts every copy. More heterozygotes and fewer `DD` individuals can raise the first while lowering the second. Because every beetle was counted, the small drop is a real change and meets the definition of evolution.

### Boundary Conditions & Failure Modes

#### Change the denominator when copy number changes

The invariant is: **copies of one allele divided by all copies of that gene**. The number $2N$ applies only when every individual has two copies.

| Case | Copies per individual | Denominator |
| --- | --- | --- |
| Diploid, gene on a non-sex chromosome | 2 | $2N$ |
| **Haploid** organism, such as a bacterium with one chromosome copy | 1 | $N$ |
| **X-linked** gene (on the X chromosome, absent from the Y) in an XX/XY species | XX has 2, XY has 1 | $2\times\text{XX} + \text{XY}$ |

For more than two alleles, count each one separately. For example, 9, 8, and 3 copies out of 20 give frequencies of 0.45, 0.40, and 0.15, which sum to 1.

#### Worked X-linked case

There are 6 XX females (3 $X^AX^A$, 2 $X^AX^a$, 1 $X^aX^a$) and 4 XY males (3 $X^AY$, 1 $X^aY$).

- Total copies: $2(6)+4=16$. The Y adds none because it lacks this gene.
- `A` copies: females give $2(3)+2=8$ and males give $3$, for a total of 11.
- Frequency of `A`: $11/16 \approx 0.69$.

#### Where the method can mislead you

| Failure | Why it breaks | What to do |
| --- | --- | --- |
| Only dominant and recessive phenotypes are known | `AA` and `Aa` look alike | Get genotypes, for example by sequencing |
| A genotype does not always produce its trait (**incomplete penetrance**) | Phenotype is not a fixed readout of genotype | Count alleles from DNA |
| Environment changes the trait | Similar genotypes can look different | Do not infer genetic change from appearance alone |
| Sample is small | Chance in who was sampled can shift the estimate | Sample more individuals and report the sample size |
| Different life stages are compared | The groups may not be comparable across generations | Compare like with like, such as seedlings with seedlings |

Dominance describes what a **heterozygote looks like**. It does not tell you how common an allele is. A population with 1 `Aa` and 9 `aa` individuals has a dominant allele at a frequency of only $1/20=0.05$.

### Exit Check (Unassisted Problem & Transfer)

Work each problem on paper before opening its key.

> [!question] Unassisted Problem: snails  
> Two alleles of a made-up snail gene begin as follows on the coding strand:
>
> - `B`: 5'-ATG AAA GAG TGC-3'
> - `b`: 5'-ATG AAA GTG TGC-3'
>
> Codon table: AUG = Met, AAA = Lys, GAG = Glu, GUG = Val, UGC = Cys.
>
> Parents (all counted): 30 `BB`, 50 `Bb`, 20 `bb`.  
> Offspring (all counted): 98 `BB`, 84 `Bb`, 18 `bb`.
>
> 1. Translate both alleles and classify the mutation that distinguishes them.
> 2. Find the parents' genotype frequencies and allele frequencies.
> 3. Find the offspring's allele frequencies.
> 4. Did the population evolve? What can you not conclude?

> [!check]- Answer & Why
>
> 1. `B` gives Met–Lys–**Glu**–Cys and `b` gives Met–Lys–**Val**–Cys. This is a **missense substitution**: one base change swaps one amino acid. The reading frame is unchanged.
> 2. Genotype frequencies are 0.30, 0.50, and 0.20. There are 200 copies, so `B` = $(60+50)/200=$ **0.55** and `b` = **0.45**.
> 3. There are 400 copies, so `B` = $(196+84)/400=$ **0.70** and `b` = $(36+84)/400=$ **0.30**.
> 4. **Yes.** `B` rose by 0.15 across a generation. The counts do not show the cause. The sequences alone also do not show whether the Glu→Val change affects the protein's function or the snail's phenotype.

> [!question] Transfer A: an X-linked gene  
> In an XX/XY species, a population has:
>
> - 50 females: 20 $X^RX^R$, 20 $X^RX^r$, 10 $X^rX^r$
> - 50 males: 35 $X^RY$, 15 $X^rY$
>
> Find the frequency of $X^R$. A classmate divides by 200. What is wrong?

> [!check]- Answer & Why  
> Total copies are $2(50)+50=150$. The number of $X^R$ copies is $2(20)+20+35=95$, so its frequency is $95/150 \approx$ **0.63**. The frequency of $X^r$ is $55/150\approx0.37$.
>
> Dividing by 200 assumes each male has two copies of the gene. A male has one X, and his Y lacks this gene. Changing the denominator to 200 without adding copies would also make the two allele frequencies fail to sum to 1.

> [!question] Transfer B: bacteria and lactose  
> A large culture of haploid bacteria contains a promoter variant `m` (a change in the DNA where transcription starts). In a sample of 1,000 cells, 20 carry `m`.
>
> Lactose is added. Within minutes, before the cells divide, they switch on the *lac* operon (a group of genes for using lactose, transcribed together).
>
> After many generations in lactose, a new sample of 1,000 cells contains 300 with `m`.
>
> 1. Did the population evolve at the moment the operon switched on?
> 2. What was the frequency of `m` before and after many generations, and did evolution occur?

> [!check]- Answer & Why
>
> 1. **No.** Switching on the operon changes gene **expression** within existing cells. It does not by itself change their DNA sequences or the counts of `m`, and it happens within one generation.
> 2. The organism is haploid, so divide by cells: $20/1000=$ **0.02**, then $300/1000=$ **0.30**. This is evidence that the population **evolved** at this site. The values are sample estimates, but the difference is far larger than chance in sampling 1,000 cells would normally produce. The counts alone do not show why `m` became more common.

### Retention Anchors

**Decision triggers**

| When you see… | Do this |
| --- | --- |
| "What fraction of individuals are `Aa`?" | Divide by individuals |
| "What is the frequency of allele `a`?" | Count copies, then divide by all copies |
| Only phenotypes under complete dominance | State that exact allele frequencies cannot be counted |
| A haploid organism or X-linked gene | Recalculate the number of copies first |
| "Did it evolve?" | Compare allele frequencies across generations |

**Invariants**

- Genotype frequencies sum to 1.
- Allele frequencies for one gene sum to 1.
- For a two-allele diploid count, a heterozygote adds one copy to each allele.

**Error traps**

- **"80 percent look dominant, so the dominant allele is at 0.8."** Phenotypes count individuals, not allele copies.
- **"The organism changed, so it evolved."** Evolution is measured in a population across generations.
- **"The phenotype frequency stayed the same, so nothing changed."** Allele frequencies can shift while appearances stay the same.
- **"A sample changed, so the whole population certainly did."** Check the sample size first.
