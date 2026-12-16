## The lac Operon I: A Repressor and Its Inducer

### Advance Organizer

**Where you are:** Chapter 6, *One Genome, Many Behaviors*. The last unit showed that a gene's expression is a level a cell can turn up or down. This unit shows one complete physical mechanism that does it.

**The problem:** The gut bacterium *Escherichia coli* (*E. coli*) can use lactose, the sugar in milk, as food. Doing so requires particular proteins, and building proteins costs energy and raw material. How can a cell with no brain make those proteins mainly when lactose is there?

**What you need from earlier:**

- **Weak bonds:** many weak interactions between matching surfaces let two molecules recognize each other, stick, and later separate.
- **Protein shape:** what a protein can bind or catalyze depends on its folded shape.
- **Expression level:** the amount of a gene product reflects the balance between making it and removing it.
- **Reading a gene:** RNA polymerase (the enzyme that makes RNA) starts at a **promoter**, copies DNA into RNA, and stops at a **terminator**.

**By the end**, you should be able to say what each molecule is doing, with and without lactose, and predict what a mutation will change.

---

> [!question] Entry Prediction  
> *E. coli* has been growing without lactose and contains very little of the enzyme that splits lactose. You add lactose, and within minutes the amount of enzyme climbs steeply. Which explanation do you predict?
>
> - **A.** Lactose sticks to the DNA beside the gene and switches it on.
> - **B.** Lactose makes the cell stop producing a blocking protein.
> - **C.** A molecule made from lactose sticks to a blocking protein that is already there, and the protein lets go of the DNA.
> - **D.** Lactose changes the DNA sequence so that the gene starts working.
>
> Choose one and give a reason before opening the answer.

> [!check]- Answer & Why  
> **C.** The signal acts on a *protein*, and that protein acts on the DNA.
>
> - **A** skips the protein and names the wrong molecule.
> - **B** confuses changing a protein's *amount* with changing its *shape*.
> - **D** confuses using a gene with mutating it. The DNA sequence is the same before and after.
>
> If you chose A or B, you hold a very common idea. Both are tested below.

---

### Concrete-to-Abstract Model

#### Step 1: Start with what you can measure

One enzyme, **β-galactosidase** ("beta-gal"), splits lactose into two smaller sugars, glucose and galactose. Here is the same strain of *E. coli* in two broths.

| Broth | β-galactosidase per cell |
| --- | --- |
| No lactose | A few molecules |
| Lactose as the only sugar | Thousands of molecules |

The DNA is the same in both. What differs is how often one stretch of it is transcribed.

#### Step 2: Look at the DNA

A naming rule helps here. Italic names such as *lacZ* mean a **gene**. Capitalized names such as LacZ mean its **protein**.

```mermaid
flowchart LR
    PI["promoter<br/>of lacI"] --- I["lacI<br/>repressor gene"] --- P["lac<br/>promoter"] --- O["operator"] --- Z["lacZ"] --- Y["lacY"] --- A["lacA"] --- T["terminator"]
```

*The lines mean "next to each other on one DNA molecule." Sizes are not to scale. The separate terminator of lacI is left out, and the operator actually overlaps the start of the transcribed region.*

| Part | What it is | Job |
| --- | --- | --- |
| *lacZ* | Gene for β-galactosidase (LacZ) | Splits lactose |
| *lacY* | Gene for permease (LacY), a membrane transporter | Brings lactose into the cell |
| *lacA* | Gene for a third enzyme (LacA) | Not needed for this switch |
| **Operator** | A short DNA stretch; it codes for no protein | Landing site for the repressor |
| *lacI* | Gene with its **own** promoter | Makes the repressor, LacI |

#### Step 3: Name the operon

*lacZ*, *lacY*, and *lacA* share one promoter and one terminator. RNA polymerase copies all three into **one** messenger RNA (mRNA). Each coding region on that mRNA has its own start and stop codons, so ribosomes build three separate proteins.

An **operon** is a group of neighboring genes transcribed together as one mRNA under shared control. One decision therefore governs all three genes. The *lacI* gene sits nearby but is **not** part of the lac operon, because it has its own promoter.

#### Step 4: The repressor holds the operator

A **repressor** is a protein that lowers transcription of a gene. LacI does this by binding the operator. One strand of the main lac operator reads:

$$
\text{5'-AATTGTGAGCGGATAACAATT-3'}
$$

LacI's surface fits this sequence in shape and charge. While LacI sits there, RNA polymerase is blocked from starting transcription.

The contacts are weak bonds, so binding is **reversible**. LacI holds the operator most of the time, but now and then it comes off and is soon replaced.

#### Step 5: The signal changes the repressor's shape

When lactose is present inside the cell, β-galactosidase mostly splits it. As a side reaction, it also turns some lactose into **allolactose**, which has the same two sugar units joined at a different position.

Allolactose fits into a pocket on LacI. This pocket is **separate from** the surface that grips DNA. Filling the pocket changes the protein's shape, including the DNA-gripping part, and LacI's hold on the operator becomes much weaker.

This is **allostery**: binding at one place on a protein changes its behavior at another place. A small molecule that raises expression in this way is called an **inducer**.

#### Step 6: See both states

**Without lactose**

```mermaid
flowchart TB
    G["lacI gene"] -->|"expressed steadily"| R["LacI in its<br/>DNA-gripping shape"]
    R -->|"binds"| O["Operator occupied"]
    O -->|"blocks"| POL["RNA polymerase<br/>rarely starts"]
    POL --> OUT["Very little LacZ, LacY, LacA"]
```

**With lactose**

```mermaid
flowchart TB
    L["Lactose outside"] -->|"carried in by LacY"| IN["Lactose inside"]
    IN -->|"side reaction of LacZ"| AL["Allolactose"]
    G["lacI gene"] -->|"still expressed"| R["LacI"]
    AL -->|"fills pocket on"| R
    R --> S["LacI changes shape and<br/>grips operator weakly"]
    S --> F["Operator mostly free"]
    F --> M["Much more lacZYA mRNA"]
    M --> PR["Much more LacZ, LacY, LacA"]
    PR -->|"more transport and conversion"| IN
```

The bottom arrow shows that the response builds on itself: more LacY brings in more lactose, and more LacZ can make more allolactose.

**The invariant (the rule that holds in both pictures):**

> The inducer controls the repressor's shape. The shape controls how often the operator is occupied. Occupancy controls how often *lacZYA* is transcribed.

Notice the logic: lactose turns the genes up by **disabling a brake**.

#### Boundary: "off" is not zero

Because LacI sometimes comes off the operator, a little transcription happens even without lactose. This is **leaky** (or **basal**) expression.

The leak matters. It supplies the first few LacY molecules to bring lactose in and the first few LacZ molecules to make allolactose. A perfectly sealed switch would have no way to receive its own signal.

A simplified way to estimate output is:

$$
\text{output (\% of maximum)} \approx \text{percentage of time the operator is free}
$$

If the operator is free 0.1% of the time without inducer and close to 100% with it, output rises about $100 \div 0.1 = 1000$-fold. These round numbers illustrate the roughly thousandfold range of the lac operon.

> [!question] Quick Check: a looser grip  
> A mutant LacI leaves the operator free **4%** of the time without inducer. With inducer, the operator is free close to 100% of the time. Using the estimate above, how does its basal output compare with normal (0.1%), and how many fold can it be induced?

> [!check]- Answer & Why  
> Basal output is $4 \div 0.1 = 40$ times higher than normal. Induction is $100 \div 4 = 25$-fold instead of 1000-fold.
>
> **Why:** maximum output is unchanged, but the "off" state has risen. A weaker brake wastes protein without lactose and leaves less difference between the two states.

---

### Worked -> Faded Practice + Misconception Repair

#### The four-question trace

Use these in order for any lac problem:

1. Is a repressor made that can grip DNA?
2. Is an inducer bound to it?
3. Can the operator hold the repressor?
4. So how often is the operator free, and what follows for the cell?

#### Worked Example 1: a normal cell receives lactose

| Question | State | Causal reason |
| --- | --- | --- |
| Before lactose arrives | LacI is on the operator most of the time | No inducer, so LacI keeps its DNA-gripping shape |
| 1. Repressor made? | Yes | *lacI* has its own promoter |
| First entry | A little lactose gets in | Leaky expression has already produced some LacY |
| 2. Inducer bound? | Yes | Leaky LacZ converts some lactose to allolactose, which binds LacI |
| 3. Operator holds LacI? | Only weakly now | The shape change spoils the fit |
| 4. Output | High | The free operator lets RNA polymerase start often |
| Consequence | Cell takes up and splits lactose | More LacY and LacZ are built |

#### Worked Example 2: one base changes in the operator

A mutant has this operator, with one G replaced by A:

$$
\text{5'-AATTGTAAGCGGATAACAATT-3'}
$$

Assume this change strongly weakens LacI binding. The broth has **no lactose**.

1. **Repressor made?** Yes, and it is normal, because *lacI* did not change.
2. **Inducer bound?** No, because there is no lactose.
3. **Operator holds it?** Poorly. The DNA surface no longer matches well.
4. **Output:** high, even without lactose.

This is **constitutive** expression, meaning the genes stay on whether or not the signal is present. The mutation changes the **amount** of protein made, not the amino-acid sequences of LacZ, LacY, or LacA. Losing a binding site causes *more* expression, because the lost site was part of a brake.

#### Faded Practice: trace a change in *lacI*

This short sequence is invented for practice. It shows the **coding strand** at the start of a repressor gene.

$$
\text{5'-ATG AAA CCA CAG GTA-3'}
$$

A mutation changes base number 10 from C to T.

| mRNA codon | Meaning |
| --- | --- |
| AUG | Met (start) |
| AAA | Lys |
| CCA | Pro |
| CAG | Gln |
| GUA | Val |
| UAG | Stop |

> [!question] Complete the trace  
> Steps 1 and 2 are started for you.
>
> 1. Base 10 is the first base of codon number ___, so the DNA codon changes from CAG to ___.
> 2. The mRNA matches the coding strand with U in place of T, so the new mRNA codon is ___, meaning ___.
> 3. The protein made is ___.
> 4. The operator is therefore ___.
> 5. Output without lactose is ___, and with lactose is ___.

> [!check]- Answer & Why
>
> 1. Codon **4**, which becomes **TAG**.
> 2. **UAG**, meaning **stop**. This is a nonsense mutation.
> 3. Only **Met–Lys–Pro**, a fragment far too short to fold into a working repressor.
> 4. **Unoccupied**, even though its own sequence is normal.
> 5. **High in both cases.**
>
> **Why:** with no working brake, there is nothing for the inducer to disable. The result is constitutive expression, like Worked Example 2, but the broken part is the protein and not the DNA landing site.

#### Misconception Repair

**Misconception 1: "Lactose binds the operator to switch the genes on."**

There are two errors. The inducer is **allolactose**, not lactose itself, and it binds the **LacI protein**, not the operator.

The two ideas make different predictions for a cell with no working LacI and no lactose:

| Idea | Prediction | What is observed |
| --- | --- | --- |
| Sugar must bind DNA to switch genes on | Genes stay off | Not observed |
| Sugar only removes a repressor's grip | Genes are already on | **Observed** |

**Misconception 2: "The repressor is made only when lactose is absent."**

LacI is made steadily, **with or without** lactose, at a low level of roughly ten copies of the finished protein per cell. Nothing in this circuit switches *lacI* off when lactose arrives. Lactose changes the repressor's **shape**, not its rate of production. Because the protein is already there, it can grip the operator again soon after the inducer is gone.

**Two related traps**

- **"The cell needed the enzyme, so lactose changed its DNA."** Induction is not mutation. Lactose changes which proteins are bound where, and leaves the sequence alone. Need does not write new DNA instructions.
- **"Identical genes mean identical behavior."** Binding and release happen by chance. Genetically identical cells can contain different amounts of these enzymes, especially when inducer is scarce.

---

### Exit Check (Production & Transfer)

Answer from memory, in writing, before opening each key.

> [!question] A. Explain the full cycle  
> A normal cell is moved into broth with lactose as the only sugar. Later the lactose runs out. Narrate what LacI, the operator, RNA polymerase, and the enzyme levels do at each stage. Include how the first lactose gets in and is detected.

> [!check]- Answer & Why
>
> - **Start:** LacI mostly occupies the operator, so transcription is low but not zero.
> - **First detection:** the leak has supplied a few LacY and LacZ molecules. LacY brings in lactose, and LacZ converts some to allolactose.
> - **Induction:** allolactose binds LacI and changes its shape. The operator is mostly free, RNA polymerase starts often, and all three proteins increase.
> - **Lactose runs out:** allolactose is no longer made, and what remains is broken down. LacI returns to its gripping shape and binds the operator.
> - **After:** new transcription falls to basal level. The existing mRNA is soon removed. The proteins last longer and are diluted as cells divide.
>
> **Why it matters:** turning production off does not instantly remove what has already been made.

> [!question] B. New case: a dead enzyme  
> A mutation destroys only the catalytic site of β-galactosidase, leaving no activity. Expression of *lacY* and *lacA* is otherwise unaffected. **IPTG** is a lab-made molecule that binds LacI the way allolactose does, but β-galactosidase is not needed to make it and does not break it down.
>
> Predict the amount of LacY after adding (i) lactose and (ii) IPTG.

> [!check]- Answer & Why  
> **(i) Lactose: LacY stays low.** A little lactose can enter, but the dead enzyme cannot turn it into allolactose. LacI never receives the signal and stays on the operator.
>
> **(ii) IPTG: LacY rises strongly.** IPTG binds LacI directly. LacZ protein and LacA are made too, but the LacZ still cannot split lactose.
>
> **Why:** this separates the sugar the cell eats from the molecule that controls the switch. An enzyme made by the operon is also needed to produce the natural inducer.

> [!question] C. New case: a deaf repressor  
> A change in *lacI* leaves the DNA-gripping surface normal but destroys the inducer pocket, so neither allolactose nor IPTG can bind. Predict expression with each, and say whether the cell can grow well with lactose as its only sugar. Then contrast this with your faded-practice mutant.

> [!check]- Answer & Why  
> Expression stays **low** with lactose and with IPTG. LacI keeps gripping the operator because nothing can change its shape through the missing pocket. The cell **cannot grow well on lactose**, since the leak supplies too little LacY and LacZ.
>
> The faded-practice mutant was **always high**, and this one is **stuck low**. Both changes are in *lacI*.
>
> **Why:** knowing which gene mutated is not enough to predict the outcome. You must ask which *function* changed: gripping DNA or sensing the inducer.

---

### Retention Anchors

**Core primitives**

- **Operon:** neighboring genes transcribed into one mRNA under shared control.
- **Operator:** the DNA landing site. **Repressor:** the protein that lands there and lowers transcription.
- **Allostery:** binding at one site changes a protein's behavior at another.
- **Inducer:** here, allolactose, which weakens LacI's grip on the operator.

**Causal chain**

lactose enters → some becomes allolactose → allolactose binds LacI → LacI changes shape → operator is freed → *lacZYA* transcription rises → LacZ, LacY, and LacA increase

**Boundary conditions**

- The switch is **leaky**: repressed does not mean zero.
- The natural inducer is **allolactose**, made from lactose. IPTG is a laboratory substitute.
- This model follows **one signal**, with lactose as the only sugar when present. It does not by itself predict output when other sugars are available; the next unit adds a second control.
- It is simplified to **one operator**. The real lac region has two additional, weaker sites that strengthen repression.
- Do not assume every gene works this way. Many genes are not in operons or use other controls.

**One-line test:** for any change, ask whether the repressor can grip, whether it can sense, and whether the operator can hold it.
