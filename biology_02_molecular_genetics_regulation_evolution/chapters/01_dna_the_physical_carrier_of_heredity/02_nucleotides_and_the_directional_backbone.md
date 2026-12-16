## Nucleotides and the Directional Backbone

### Advance Organizer

**Where you are.** Earlier work showed *which* substance carries hereditary information: DNA. This unit asks what one strand of DNA is made of, and how its order of parts can be read without ambiguity.

**Two refreshers.**

- **Strong bonds hold, weak bonds recognize:** covalent bonds (shared electrons) keep a molecule in one piece, while weak interactions form and break easily.
- **Chains from parts:** a polymer is built from monomers joined by condensation (water released) and split by hydrolysis (water used), and a chain can have two ends that differ.

**The problem to solve.** DNA can store information because it holds different units in a particular order. An order is only meaningful if you know where to start reading.

**Two terms before we begin.**

- A **hydroxyl** is an –OH group.
- A **prime mark** (') labels a carbon atom in the sugar. "5'" is read "five prime" and means "carbon number 5 of the sugar."

> [!question] Entry Prediction  
> A short DNA chain carries three units, labelled by the letters A, T, G in that order. A second chain carries G, T, A.
>
> 1. Are these necessarily the same molecule read from opposite sides?
> 2. What do you think holds each chain together: links between the letter parts, or something else?
>
> Commit to both answers before opening.

> [!check]- Answer & Why
>
> 1. **Not necessarily.** The two ends of a strand are chemically different. Until you know which end each sequence starts from, you cannot compare them. If both are read from the same kind of end, ATG and GTA are different molecules.
> 2. **Something else.** The letter parts (bases) hang off the side. A repeating chain of sugars and phosphates holds the strand together.
>
> If you predicted otherwise, watch for the step in the model where your picture changes.

### Concrete-to-Abstract Model

#### Step 1: One unit, the nucleotide

The monomer of DNA is the **nucleotide**. It has three parts joined by covalent bonds.

| Part | What it is | Same in every DNA nucleotide? |
| --- | --- | --- |
| Phosphate | A phosphorus atom surrounded by oxygens, negatively charged in the cell | Yes |
| Sugar (deoxyribose) | A sugar with five carbons | Yes |
| Base | A flat, nitrogen-containing ring structure | **No:** adenine (A), thymine (T), guanine (G), or cytosine (C) |

**One nucleotide with numbered sugar carbons (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 310" role="img" style="max-width:100%;height:auto">  
<title>One nucleotide with numbered sugar carbons (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="2" fill="none">  
<path d="M260 108 L210 145 L233 215 L307 215 L330 145 L280 108" />  
<path d="M210 145 L175 95 L142 95" />  
<path d="M118 95 L104 95" />  
<path d="M330 145 L390 112" />  
<path d="M233 215 L233 255" />  
<path d="M307 215 L307 255" />  
</g>  
<circle cx="75" cy="95" r="29" fill="none" stroke="`#d9822b`" stroke-width="3" />  
<rect x="390" y="75" width="100" height="45" rx="6" fill="none" stroke="`#3b8fd9`" stroke-width="3" />  
<g fill="currentColor" font-family="sans-serif" font-size="16" text-anchor="middle">  
<text x="270" y="105">O</text>  
<text x="130" y="101">O</text>  
<text x="75" y="101">P group</text>  
<text x="440" y="103">Base</text>  
<text x="348" y="158">1'</text>  
<text x="325" y="217">2'</text>  
<text x="215" y="217">3'</text>  
<text x="192" y="152">4'</text>  
<text x="180" y="83">5'</text>  
<text x="233" y="275">OH</text>  
<text x="307" y="275">H</text>  
<text x="75" y="145">phosphate</text>  
<text x="260" y="165">sugar</text>  
<text x="233" y="298">hydroxyl</text>  
<text x="335" y="298">no OH here</text>  
</g>  
</svg>

Each corner or bend labelled with a number is a carbon atom. Three carbons matter most:

| Sugar carbon | What is attached | Job |
| --- | --- | --- |
| **1'** | Base | Carries the variable "letter" |
| **3'** | Hydroxyl (–OH) | Can link to the *next* nucleotide's phosphate |
| **5'** | Phosphate | Can link back to the *previous* nucleotide's sugar |

Carbon 2' carries only hydrogen. The related sugar ribose has an –OH there. "Deoxy" means one oxygen fewer.

#### Step 2: Join the units

Take the 3' hydroxyl of one nucleotide and the phosphate on the 5' carbon of the next. Join them and count one water molecule released. This is condensation. (Cells reach this product by a more energetic route, which comes later.)

The result is a bridge: **3' carbon – O – phosphate – O – 5' carbon**. It is called a **phosphodiester link**: one phosphate held to two sugars by covalent bonds.

#### Step 3: Three units make a short strand

This strand carries A, then T, then G. Every line is a covalent connection.

```mermaid
flowchart TD
    P1(["Phosphate: 5' END"]) ---|"5' carbon"| S1["Sugar 1"]
    S1 ---|"1' carbon"| B1{{"Base A"}}
    S1 ---|"3' carbon"| P2(["Phosphate"])
    P2 ---|"5' carbon"| S2["Sugar 2"]
    S2 ---|"1' carbon"| B2{{"Base T"}}
    S2 ---|"3' carbon"| P3(["Phosphate"])
    P3 ---|"5' carbon"| S3["Sugar 3"]
    S3 ---|"1' carbon"| B3{{"Base G"}}
    S3 ---|"3' carbon"| OH(["Hydroxyl: 3' END"])
```

Trace from top to bottom without touching a base: phosphate, sugar, phosphate, sugar, phosphate, sugar. That unbroken path is the **sugar–phosphate backbone**. The bases are side branches.

#### Step 4: Name the ends

- The **5' end** is the end where the last sugar's 5' carbon is not linked to another nucleotide. Here it carries a free phosphate.
- The **3' end** is the end where the last sugar's 3' carbon is not linked to another nucleotide. Here it carries a free hydroxyl.

The strand above is written **5'-ATG-3'**. By convention, a DNA sequence shown without labels is read 5' to 3'.

#### The invariant

In an unbroken linear strand of $n$ nucleotides:

- The backbone repeats sugar and phosphate, whatever the bases are.
- There are $n - 1$ phosphodiester links.
- There is exactly one 5' end and exactly one 3' end.

The **backbone is the constant part**. The **base order is the variable part**.

### Worked → Faded Practice + Misconception Repair

#### Worked example: build 5'-GCA-3'

| Step | Action | Why |
| --- | --- | --- |
| 1 | Read the labels: G is at the 5' end, A is at the 3' end. | The labels tell you where the sequence starts. |
| 2 | Draw three sugars. | Each nucleotide contributes one sugar. |
| 3 | Attach G, C, A to the 1' carbons, in order. | Bases always sit on carbon 1'. |
| 4 | Put a phosphate on each 5' carbon. | Each nucleotide brings one phosphate. |
| 5 | Link G's 3' carbon to C's phosphate, and C's 3' carbon to A's phosphate. | Neighbours are joined 3' to 5' through a phosphate. |
| 6 | Mark the unused ends. | G's phosphate links only one sugar. A's 3' –OH links nothing further. |

```text
5' end                                        3' end
   P ─── sugar ─── P ─── sugar ─── P ─── sugar ─── OH
           │               │               │
           G               C               A
```

**Count the covalent connections between parts:**

- 3 base-to-sugar connections
- 3 phosphate-to-5'-carbon connections
- 2 connections from a 3' carbon to the next phosphate

That totals $3 + 3 + 2 = 8$. Two phosphates sit inside phosphodiester links, and one sits at the 5' end. (Each part also has covalent bonds *inside* it, which we are not counting.)

#### Faded practice 1

> [!question] Complete the trace for 5'-TACG-3'  
> Steps 1 and 2 are done: T is at the 5' end, and there are four sugars. You supply:
>
> 1. Which base is at the 3' end?
> 2. How many phosphodiester links are there?
> 3. Which group is free at each end, and on which sugar?
> 4. How many covalent connections between parts are there?

> [!check]- Answer & Why
>
> 1. **G**, because the sequence is written from 5' to 3', so the last letter is at the 3' end.
> 2. **3**, because four units in a line have three gaps between them ($n - 1$).
> 3. A **phosphate** on the 5' carbon of T's sugar, and a **hydroxyl** on the 3' carbon of G's sugar.
> 4. $4 + 4 + 3 = 11$: four base-to-sugar, four phosphate-to-5'-carbon, and three 3'-carbon-to-phosphate.

#### Faded practice 2

> [!question] Fix the reading direction  
> A strand is written 3'-CAT-5'. Rewrite it in the standard 5' to 3' form.

> [!check]- Answer & Why  
> **5'-TAC-3'.** You reverse the order of the letters *and* carry each end label with its end. T was at the 5' end before and is still there. Nothing about the molecule changed, only the way you wrote it.

#### Misconception 1: "The bases form the backbone"

The mistake is understandable: sequences are written as strings of letters, so the letters look like the chain. Test the idea by breaking things in 5'-GCA-3'.

| What you break | Prediction if bases were the backbone | What actually happens |
| --- | --- | --- |
| The bond holding base C to its sugar | Strand splits in two | Strand stays connected, with one sugar missing its base |
| One phosphodiester link | Little effect | Strand splits in two |

This happens in real cells: A and G bases come off their sugars spontaneously, thousands of times per day in a human cell. The backbone does not break at that moment, although the empty site is more fragile afterwards.

**Repair:** bases carry the *variation*; sugar and phosphate provide the *continuity*.

#### Misconception 2: "5' and 3' are arbitrary labels, like left and right"

Left and right depend on the viewer. Turn your drawing upside down and they swap. The 5' and 3' labels do not swap, because they name particular carbon atoms inside the molecule. The 5' carbon is still the one outside the sugar ring, wherever you view it from.

| Comparison | Same molecule? | Reason |
| --- | --- | --- |
| 5'-ATG-3' and 3'-GTA-5' | Yes | Same ends on the same bases, written in the opposite direction |
| 5'-ATG-3' and 5'-GTA-3' | No | A sits at the 5' end in one and at the 3' end in the other |

#### Boundary conditions

**Circular DNA has direction but no free ends.** Many bacteria carry small DNA circles called *plasmids*. In each circular strand, every 3' carbon is linked onward to the next 5' phosphate. You can still travel 5' to 3' around it, but there is no 5' end or 3' end. A circle of $n$ nucleotides has $n$ phosphodiester links, not $n - 1$.

**An end is named by its carbon, not by its chemical group.** A 5' end often carries a phosphate and a 3' end often carries a hydroxyl. Some ways of cutting DNA leave the reverse arrangement (5' hydroxyl, 3' phosphate). The 5' end is still the 5' end.

**This unit describes one strand.** How two strands fit together comes next.

### Exit Check (Production & Transfer)

Work on paper with the unit hidden.

> [!question] 1. Produce a strand  
> Draw 5'-CTGA-3'. Mark the 5' phosphate and the 3' hydroxyl. Circle the backbone. State which connections between parts are covalent and count them.

> [!check]- Answer & Why
>
> 
>
```text
5' end                                                        3' end
   P ── sugar ── P ── sugar ── P ── sugar ── P ── sugar ── OH
          │              │              │              │
          C              T              G              A
```
>
> The backbone is the horizontal sugar and phosphate line, **excluding** the bases. **All** the drawn connections are covalent: 4 base-to-sugar, 4 phosphate-to-5'-carbon, and 3 from a 3' carbon to the next phosphate, for 11 in total. If you marked any connection along the strand as a weak interaction, revisit Step 2: a strand stays in one piece because of covalent bonds.

> [!question] 2. Explain the cause  
> Explain why 5'-AG-3' and 5'-GA-3' are different molecules, even though both contain one A and one G. Refer to sugar carbons.

> [!check]- Answer & Why  
> In 5'-AG-3', the sugar carrying A has its 3' carbon linked onward and keeps the free 5' position. G's sugar keeps the free 3' hydroxyl. In 5'-GA-3', these roles are exchanged. The link always runs from one sugar's 3' carbon to the next sugar's 5' carbon, so swapping which base comes first changes which atoms are connected to what. Saying only "the letters are in a different order" is incomplete: the order matters because the two ends differ chemically.

> [!question] 3. Transfer: predict the result of a perturbation  
> Two identical linear strands each have 100 nucleotides.
>
> - Treatment X removes 2 bases but leaves the backbone intact.
> - Treatment Y hydrolyzes 2 different phosphodiester links.
>
> For each, predict the number of pieces and the number of bases still attached.

> [!check]- Answer & Why
>
> - **X: 1 piece, 98 bases attached.** Bases are side branches, so removing them does not interrupt the sugar–phosphate path.
> - **Y: 3 pieces, 100 bases attached.** Each cut in a linear chain adds one piece. No base-to-sugar bond was touched.
>
> Y destroys continuity; X destroys information at two positions.

> [!question] 4. Transfer: cut a circle  
> A circular strand reads, going 5' to 3': A, G, T, C, C, A, and then back to the first A. One link is hydrolyzed between T and the first C, leaving the phosphate on the 5' carbon.
>
> How many pieces result? Write the sequence 5' to 3' and give the number of phosphodiester links left.

> [!check]- Answer & Why  
> **One** linear piece: **5'-CCAAGT-3'**, with **5** phosphodiester links.
>
> Cutting a circle once only opens it. The C after the cut now has the free 5' phosphate, so reading starts there. You continue around the circle and finish at T, which has the free 3' hydroxyl. A second cut would be needed to make two pieces.

**Gate to move on:** you can draw question 1 from memory and get the piece counts in questions 3 and 4 by reasoning about the backbone.

### Retention Anchors

**Core primitives**

- **Nucleotide** = phosphate + sugar (deoxyribose) + base (A, T, G, or C).
- **Carbon addresses:** base on 1', hydroxyl on 3', phosphate on 5'.
- **Backbone** = alternating sugar and phosphate, joined covalently.

**Causal edges**

- 3' hydroxyl of one unit joined to 5' phosphate of the next → phosphodiester link.
- Each unit is linked in the same 3'-to-5' way → the strand has a direction.
- A direction → sequence order distinguishes one molecule from another.
- A broken backbone link → a linear strand splits, or a circle opens.
- A lost base → information is missing at that site, but the strand is initially still connected.

**Boundary conditions**

- A linear strand has $n - 1$ links and two different ends.
- A circular strand has $n$ links, a direction, and no free ends.
- "5'" and "3'" refer to sugar carbons, not to left and right on the page.
