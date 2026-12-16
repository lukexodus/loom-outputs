## Origins, Chromosome Ends, and Telomeres

### Advance Organizer

**Two refreshers**

- **Copy-then-split (ch00.it04):** a cell copies all its DNA and then divides, so each daughter cell receives a full set.
- **The fork (ch02.it03):** DNA polymerase adds only to a free 3' hydroxyl, so at a fork one new strand (**leading**) grows continuously while the other (**lagging**) is built as short Okazaki fragments, each started by an RNA primer.

**Where this fits:** base pairing → semiconservative copying → polymerase rule → replication fork → **where copying starts and what happens at the ends** → accuracy of copying.

**The problems this unit solves**

1. A chromosome is enormously long. How does a cell copy it in time?
2. A polymerase needs something to extend from. What happens where the DNA runs out?

| New word | Plain meaning |
| --- | --- |
| **Origin** | A place on DNA where copying starts |
| **Replication bubble** | The opened region spreading out from an origin |
| **Base pair (bp), kilobase (kb)** | One paired "rung" of DNA; 1 kb is 1,000 bp |
| **Overhang** | An end where one strand sticks out without a partner |
| **Repeat** | A short sequence written many times in a row |
| **Telomere** | Repeated DNA, with its bound proteins, at the end of a linear chromosome |
| **Telomerase** | An enzyme that adds repeats to a chromosome end |

> [!question] Entry Prediction  
> A straight (linear) piece of double-stranded DNA is copied once using the fork machinery you know. At the very tips, will the new strands be:  
> (a) all complete, (b) all short, or (c) some complete and some short?  
> Would a circular DNA behave the same way? Commit to both answers before reading on.

> [!check]- Answer & Why  
> **(c).** At each tip, one new strand can be finished and the other ends up short, because its last primer is removed and nothing can extend into that space. A circle has no tips, so there is always a 3' end behind any gap that can be extended to fill it.

### Intuition to Formalism (Concreteness Fading)

**Concrete problem: one start point is too slow**

Human chromosome 1 is about 249 million bp long. Take a human fork speed of roughly 25 bp per second. DNA is copied during **S phase** (the copying stage of the cell cycle), which lasts about 8 hours, or 28,800 seconds.

**Worked Example 1**

1. An origin opens the DNA, and two forks travel away from it in **opposite directions**. Together they copy $2 \times 25 = 50$ bp per second.
2. With only one origin, the time needed would be $249{,}000{,}000 / 50 = 4{,}980{,}000$ seconds, about **58 days**.
3. One origin working for all of S phase copies $50 \times 28{,}800 = 1{,}440{,}000$ bp.
4. So the chromosome needs at least $249{,}000{,}000 / 1{,}440{,}000 \approx 173$ origins.

**Why this matters:** more origins means more forks working at the same time. Real human cells use many more than this minimum, partly because not all origins start at once.

> [!question] Faded Example  
> A chromosome is 60 million bp long, with the same fork speed and S phase. Step 1: two forks copy ___ bp per second. Step 2: one origin would need ___ seconds. Step 3: the minimum number of origins is ___.

> [!check]- Answer & Why  
> 50 bp per second; $60{,}000{,}000 / 50 = 1{,}200{,}000$ seconds (about 14 days); $60{,}000{,}000 / 1{,}440{,}000 = 41.7$, so **42 origins**. Round up, because 41 origins would leave some DNA uncopied.

**Representation: one bubble, two forks**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 270" width="100%" role="img">  
<title>Replication bubble with two forks (svg_diagram)</title>  
<rect width="640" height="270" fill="`#ffffff`" />  
<text x="320" y="22" text-anchor="middle" font-size="14" fill="`#111111`">Replication bubble (svg_diagram)</text>  
<path d="M40,125 L170,125 L220,70 L420,70 L470,125 L600,125" fill="none" stroke="`#555555`" stroke-width="4" />  
<path d="M40,145 L170,145 L220,200 L420,200 L470,145 L600,145" fill="none" stroke="`#555555`" stroke-width="4" />  
<line x1="320" y1="90" x2="226" y2="90" stroke="`#1565c0`" stroke-width="4" />  
<polygon points="218,90 230,84 230,96" fill="`#1565c0`" />  
<line x1="370" y1="90" x2="336" y2="90" stroke="`#c62828`" stroke-width="4" />  
<polygon points="328,90 340,84 340,96" fill="`#c62828`" />  
<line x1="420" y1="90" x2="386" y2="90" stroke="`#c62828`" stroke-width="4" />  
<polygon points="378,90 390,84 390,96" fill="`#c62828`" />  
<line x1="320" y1="180" x2="414" y2="180" stroke="`#1565c0`" stroke-width="4" />  
<polygon points="422,180 410,174 410,186" fill="`#1565c0`" />  
<line x1="220" y1="180" x2="254" y2="180" stroke="`#c62828`" stroke-width="4" />  
<polygon points="262,180 250,174 250,186" fill="`#c62828`" />  
<line x1="270" y1="180" x2="304" y2="180" stroke="`#c62828`" stroke-width="4" />  
<polygon points="312,180 300,174 300,186" fill="`#c62828`" />  
<line x1="320" y1="55" x2="320" y2="215" stroke="`#111111`" stroke-width="1" stroke-dasharray="4 4" />  
<text x="320" y="48" text-anchor="middle" font-size="13" fill="`#111111`">origin</text>  
<text x="22" y="130" font-size="13" fill="`#111111`">5'</text>  
<text x="606" y="130" font-size="13" fill="`#111111`">3'</text>  
<text x="22" y="150" font-size="13" fill="`#111111`">3'</text>  
<text x="606" y="150" font-size="13" fill="`#111111`">5'</text>  
<text x="100" y="105" text-anchor="middle" font-size="13" fill="`#111111`">← fork moves</text>  
<text x="540" y="105" text-anchor="middle" font-size="13" fill="`#111111`">fork moves →</text>  
<text x="320" y="245" text-anchor="middle" font-size="13" fill="`#111111`">Gray: old strands. Blue: leading. Red: lagging. Arrows point 5' to 3'.</text>  
</svg>

Follow the top new strand: it is **leading** left of the origin and **lagging** right of it. The bottom new strand is the reverse.

| Feature | Typical bacterium (*E. coli*) | Human nuclear chromosome |
| --- | --- | --- |
| Shape | Circle | Linear |
| Origins | One, at a specific sequence | Many; start sites are less strictly set by sequence |
| Forks per origin | Two | Two |
| Where copying finishes | The two forks meet on the far side of the circle | Forks meet neighboring forks, or reach a chromosome end |

**Worked Example 2: follow the last primer at one end**

Here is the right-hand tip of a linear chromosome. To keep things simple, both old strands start out the same length.

```text
                                        tip
                                         ↓
old top      5'-…GCTA TTAGGG TTAGGG TTAGGG-3'
old bottom   3'-…CGAT AATCCC AATCCC AATCCC-5'
```

A fork arrives from the left and the two old strands separate.

**Step 1: copy the bottom strand.** The new strand grows 5'→3' toward the tip, in the same direction as the fork. It is leading and can run to the last base.

```text
new          5'-…GCTA TTAGGG TTAGGG TTAGGG-3'
old bottom   3'-…CGAT AATCCC AATCCC AATCCC-5'    complete
```

**Step 2: copy the top strand.** This copy is lagging. Suppose its last primer (`pppppp`) sits right at the tip.

```text
old top      5'-…GCTA TTAGGG TTAGGG TTAGGG-3'
new          3'-…CGAT AATCCC AATCCC pppppp-5'
```

**Step 3: remove the primer.**

```text
old top      5'-…GCTA TTAGGG TTAGGG TTAGGG-3'
new          3'-…CGAT AATCCC AATCCC-5'           short: a 3' overhang is left
```

**Why the gap stays:** the new bottom strand grows right to left. Filling the gap would require a free 3' hydroxyl on the **right** side of it. In the middle of a chromosome, the next Okazaki fragment provides one. At the tip, there is no further fragment and no template beyond it. The fragment on the left shows the gap only its 5' end, which polymerase cannot extend.

**Step 4: three divisions.** Use a toy telomere of 48 nucleotides (8 repeats) and a 6-nucleotide primer gap. These numbers are chosen for easy counting. At each division, follow the descendant that carries the loss forward.

| Division | Template followed | How its partner is made | Result (top / bottom) | What happened |
| --- | --- | --- | --- | --- |
| Start | none | none | 48 / 48 | Intact |
| 1 | Top, 48 | Lagging | 48 / **42** | Gap created |
| 2 | Short bottom, 42 | Leading, to the end of its template | **42** / 42 | Loss is now in both strands |
| 3 | Top, 42 | Lagging | 42 / **36** | A further gap |

A polymerase cannot copy bases that its template no longer has. That is why the loss accumulates. The other daughter at each division may lose nothing in this simple model, so different descendants end up with different lengths.

> [!question] Faded Example: the left-hand tip
>
> 
>
```text
tip
 ↓
old top      5'-CCCTAA CCCTAA CCCTAA GGCA…-3'
old bottom   3'-GGGATT GGGATT GGGATT CCGT…-5'
```
>
> A fork arrives from the right. (1) Which old strand has its 3' end at this tip? (2) Is its copy leading or lagging? (3) With a 6-nucleotide gap, write that daughter molecule.

> [!check]- Answer & Why  
> (1) The **bottom** strand. (2) **Lagging**, because its copy grows 5'→3' to the right, away from the leftward-moving fork.
>
> 
>
```text
new                 5'-CCCTAA CCCTAA GGCA…-3'
old bottom   3'-GGGATT GGGATT GGGATT CCGT…-5'
```
>
> The other daughter is complete at this tip. So in this model, each daughter molecule is short at one end, and the two are short at **opposite** ends.

**The abstract rules**

1. Each origin produces two forks moving in opposite directions.
2. At a linear end, the new strand copied from the template whose **3' end is at that tip** is short at its **5' end**.
3. Copying a shortened strand gives a shortened double helix.
4. A circle has no tip, so it has no end gap.

### First-Principles Mechanism & Misconceptions

**Telomeres: a buffer and a cap**

Human chromosomes end in thousands of copies of **TTAGGG**, typically about 5 to 15 kb in total. These repeats do not code for proteins, and they do two jobs:

- **Buffer:** shortening removes spare repeats before it reaches any gene.
- **Cap:** proteins bound to the repeats stop the cell from treating a natural end as a broken piece of DNA that needs joining.

When a telomere becomes too short to work as a cap, the cell typically stops dividing or dies.

**Worked Example 3: estimating a division limit**

Assume a telomere starts at 10,000 bp, loses 100 bp per division, and the cell stops at 4,000 bp. These are illustrative values.

$$
n = \frac{L_0 - L_{\text{stop}}}{\text{loss per division}} = \frac{10{,}000 - 4{,}000}{100} = 60 \text{ divisions}
$$

**Where the simple primer model breaks:** cultured human cells lose roughly 50 to 200 bp per division, far more than one primer of about 10 nucleotides. Real telomeres already have a 3' overhang, enzymes trim ends after copying to restore it on both daughters, and the last primer need not sit at the very tip. The primer model explains why ends are a problem, but it underestimates the loss.

**Telomerase: bring your own template**

Telomerase carries a short built-in template made of RNA. It still obeys the polymerase rule, because it adds DNA nucleotides to an existing **3' end**.

```mermaid
flowchart TD
    A["Short telomere with a 3' overhang"] --> B["Telomerase's built-in template pairs with the overhang"]
    B --> C["Telomerase adds one repeat to the 3' end"]
    C --> D["It shifts along and may add more repeats"]
    D --> E["Primase primes on the lengthened strand"]
    E --> F["DNA polymerase fills in the partner strand and ligase seals it"]
    F --> G["Longer telomere, still with a small 3' overhang"]
```

```text
Before             5'-…TTAGGG TTAGGG-3'
                   3'-…AATCCC-5'

After telomerase   5'-…TTAGGG TTAGGG TTAGGG TTAGGG-3'
                   3'-…AATCCC-5'

After fill-in      5'-…TTAGGG TTAGGG TTAGGG TTAGGG-3'
                   3'-…AATCCC AATCCC AATCCC-5'
```

Telomerase does **not** fill the gap directly. It lengthens the longer strand, which gives the ordinary machinery more template for building the partner.

**Misconception 1: "Every body cell has equally active telomerase."**

- **Predict:** if this were true, telomeres in cultured human skin cells should hold steady over many divisions.
- **Refute:** they shorten, and the cells eventually stop dividing. When researchers switched telomerase on in such cells, they kept dividing well past the usual limit, compared with untreated cells.
- **Repair:** telomerase activity depends on cell type. It is active in egg- and sperm-producing cells, many stem cells (self-renewing cells that supply new cells), and most cancer cells. It is low or absent in most other human cells.

**Misconception 2: "Telomeres are ordinary genes, so any shortening immediately removes a protein."**

- **Predict:** if this were true, the very first division should change which proteins the cell can make.
- **Refute:** cells can divide many times while their telomeres shorten, without losing a protein-coding gene.
- **Repair:** telomeres are a repeated buffer and cap. The main effect is **delayed**: once they are critically short, division stops.

**Boundary conditions**

- The end problem depends on **DNA shape**, not on the kind of organism. Some bacteria have linear chromosomes, and human mitochondria contain circular DNA.
- Not all linear chromosomes use telomerase. Fruit flies use a different method, as do a minority of cancers.
- Cells that no longer divide are not losing telomere length through end replication.
- Telomere length is one influence on cell aging. It does not by itself fix how long a person will live.
- Shortening in a skin cell is not inherited by children. Only DNA passed through eggs and sperm reaches the next generation.

### Contrasting Cases

| Case | Ends? | Telomerase | Outcome over many divisions |
| --- | --- | --- | --- |
| *E. coli* circular chromosome | No | Not needed | No end-related loss |
| Human skin cell | Yes | Low or absent | Telomeres shorten; division eventually stops |
| Sperm-producing stem cell | Yes | Active | Length is largely maintained |
| **Non-example:** a primer gap in the middle of a chromosome | Not at an end | Not involved | The neighboring 3' end is extended, ligase seals, nothing is lost |

The last row is the key contrast. **Removing a primer is not the problem.** Removing one where no 3' end can reach the gap is.

### Exit Check (Unassisted Production)

Answer each from memory before opening its key.

> [!question] 1. Mechanism recall  
> Explain in two or three sentences why one new strand is left short at a linear chromosome end.

> [!check]- Answer & Why  
> The lagging-strand copy starts from RNA primers, and the primer nearest the tip is removed. Polymerase can fill a gap only by extending a 3' end next to it, and beyond the tip there is no fragment to provide one. The new strand is therefore short at its 5' end.

> [!question] 2. Sequence tracing
>
> 
>
```text
old top      5'-…GATC TTAGGG TTAGGG-3'
old bottom   3'-…CTAG AATCCC AATCCC-5'
```
>
> With a 6-nucleotide gap, write both daughters. Then copy the **short new strand** in the next round and write that molecule.

> [!check]- Answer & Why
>
> 
>
```text
Daughter A    5'-…GATC TTAGGG TTAGGG-3'   (new, leading)
              3'-…CTAG AATCCC AATCCC-5'   (old)

Daughter B    5'-…GATC TTAGGG TTAGGG-3'   (old)
              3'-…CTAG AATCCC-5'          (new, lagging)

Next round    5'-…GATC TTAGGG-3'          (new, leading)
              3'-…CTAG AATCCC-5'          (template)
```
>
> The last molecule is one repeat shorter in **both** strands, since its template had already lost that repeat.

> [!question] 3. Discrimination  
> A linear DNA is drawn with its top strand running 5'→3' from left to right. At which tip is the new copy of the **bottom** strand short? What changes if the DNA is a circle?

> [!check]- Answer & Why  
> The **left** tip. The bottom template has its 3' end there, so its copy has its 5' end there. In a circle there is no tip, and a 3' end behind every gap can be extended to close it.

> [!question] 4. Predict a perturbation  
> A drug completely blocks telomerase. Predict the effect on (a) a tumor that depends on telomerase, (b) nerve cells that no longer divide, and (c) *E. coli*.

> [!check]- Answer & Why  
> (a) Telomeres shorten with each division until cells stop dividing or die. The effect is delayed, and some cells might escape by another lengthening method. (b) Little effect through this route, since no DNA copying means no end loss. (c) No effect through this route, since its circular chromosome has no telomeres.

> [!question] 5. Predict a mutation  
> Mice engineered to lack telomerase can look normal at first, with problems appearing only after several generations of breeding. Why?

> [!check]- Answer & Why  
> These mice start with long telomeres, which give a large buffer. Without telomerase in egg- and sperm-producing cells, each generation inherits shorter telomeres. Defects appear once they become critically short, especially in tissues that divide often.

> [!question] 6. Origin transfer  
> Compare destroying the single origin of a bacterial chromosome with destroying one origin among the many on a human chromosome.

> [!check]- Answer & Why  
> In the simple model, the bacterium cannot start copying, so it cannot complete its cycle. In the human cell, forks from neighboring origins can usually travel through and copy that region, though it may be copied later.

> [!question] 7. Spiral link: copy-then-split  
> At which stage of the cell cycle is the end gap created, and who inherits it?

> [!check]- Answer & Why  
> It is created while DNA is copied, in **S phase**. Division then distributes the copied chromosomes, so a daughter cell receives whichever shortened ends are on its copies.

### Retention Anchors

**Primitives**

- Origin: where copying starts, giving two forks in opposite directions.
- Telomere: repeated, protein-bound buffer and cap.
- Telomerase: extends a 3' end using its own built-in template.

**Causal edges**

- Many origins → many forks → long chromosomes are copied in time.
- Terminal primer removed + no 3' end to extend → short new strand.
- Short strand used as template → shorter chromosome.
- Critically short telomere → cell stops dividing or dies.
- Telomerase extends the long strand → ordinary machinery builds its partner → length restored.

**Refuted**

- Telomerase is **not** equally active in all cells.
- Telomeres are **not** ordinary genes, and shortening does **not** immediately remove a protein.
- A primer gap inside a chromosome does **not** cause loss.
