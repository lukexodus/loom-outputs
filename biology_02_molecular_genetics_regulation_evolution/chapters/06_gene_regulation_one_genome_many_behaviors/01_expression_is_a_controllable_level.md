## Expression Is a Controllable Level

### Advance Organizer

**Where you are.** You can already read a gene and follow it from DNA to RNA to protein. That tells you **what** a cell can make. This unit asks **how much** of it is present, and why that amount changes.

**The problem it solves.** With a few exceptions, the cells of your body carry the same genome (your full set of DNA). Mature red blood cells have no nucleus, for example, and some immune cells rearrange bits of their DNA. Yet cells with the same genes can look and act very differently.

**Three prerequisite refreshers:**

- **Copy-then-split cycle:** a cell copies its DNA and then divides, sharing its contents between two daughter cells.
- **Reading a gene:** RNA polymerase (the enzyme that builds RNA) starts at a promoter (the "start here" DNA region) and stops at a terminator.
- **Ribosome cycle:** a ribosome starts on an mRNA (messenger RNA, the copy that carries the protein recipe), adds amino acids one codon (three RNA letters) at a time, and releases the finished chain at a stop codon.

**The order of ideas.** We need the idea of an **amount set by two opposing flows** first, because without it you cannot say what "controlling a gene" changes. Then we find **where** control can act, and finally **what triggers** it.

---

> [!question] Entry Prediction  
> A cell starts with zero copies of a protein. It then makes 100 new copies every minute. Every minute it also destroys 10% of the copies present. (These are made-up numbers for easy arithmetic.)
>
> After a long time, does the number of copies (a) rise forever, (b) level off, or (c) rise and then fall back to zero? Commit to an answer and a reason before opening the block.

> [!check]- Answer & Why  
> **(b) It levels off, at 1,000 copies.** Production stays at 100 per minute, but destruction grows as copies pile up, because 10% of a bigger number is a bigger number. At 1,000 copies the cell destroys 100 per minute, exactly matching production.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: A concrete picture

Picture a bucket with a hole near the bottom, sitting under a running tap.

- The **tap** is **synthesis**: the making of new molecules.
- The **leak** is **degradation**: the breaking down of molecules.
- The **water level** is the amount of mRNA or protein present right now.

In this unit, **expression level** means that water level: how much of a gene's product is present. (Some writers use "expression" to mean the rate of production, so check which is meant.)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 460 270" width="100%" style="max-width:460px" role="img">  
<title>Leaky bucket model of expression level (svg_diagram)</title>  
<text x="230" y="18" text-anchor="middle" font-size="14" fill="currentColor">Leaky bucket model (svg_diagram)</text>  
<path d="M40 50 H150 V75" fill="none" stroke="currentColor" stroke-width="8" />  
<path d="M150 82 V135" fill="none" stroke="`#3b82f6`" stroke-width="5" stroke-dasharray="9 6" />  
<text x="168" y="60" font-size="13" fill="currentColor">TAP = synthesis (molecules made per minute)</text>  
<path d="M100 105 L118 230 H212 L230 105" fill="none" stroke="currentColor" stroke-width="3" />  
<path d="M107 155 H223 L212 230 H118 Z" fill="`#3b82f6`" opacity="0.35" />  
<text x="165" y="195" text-anchor="middle" font-size="13" fill="currentColor">LEVEL</text>  
<path d="M214 215 Q250 218 262 250" fill="none" stroke="`#3b82f6`" stroke-width="5" stroke-dasharray="9 6" />  
<text x="272" y="230" font-size="13" fill="currentColor">LEAK = degradation</text>  
<text x="272" y="248" font-size="12" fill="currentColor">more water, faster leak</text>  
</svg>

#### Step 2: Worked example, traced minute by minute

Rule for each minute: **new level = old level + made − removed**. Here 100 are made, and 10% of the old level is removed. Values are rounded.

| Minute | Level at start | Made | Removed (10% of start) | Level at end | Why |
| --- | --- | --- | --- | --- | --- |
| 1 | 0 | +100 | −0 | 100 | Nothing exists yet to remove |
| 2 | 100 | +100 | −10 | 190 | Removal has begun |
| 3 | 190 | +100 | −19 | 271 | Still making more than removing |
| 4 | 271 | +100 | −27 | 344 | The rise is slowing |
| much later | 1,000 | +100 | −100 | 1,000 | Made equals removed |

The last row is the **steady level**: molecules are still being made and destroyed, but the total holds still.

#### Step 3: Disturb the steady level

Start at 1,000 and change **one** thing.

| Change | Next minute | Direction | New steady level |
| --- | --- | --- | --- |
| Tap doubled (200 made) | 1,000 + 200 − 100 = 1,100 | up | 2,000 |
| Leak doubled (20% removed) | 1,000 + 100 − 200 = 900 | down | 500 |

#### Step 4: Faded example (you finish it)

> [!question] Fill in the blanks  
> Another protein is made at 40 copies per minute, and 20% is removed per minute. It is steady at 200. A change then cuts removal to 10% per minute.
>
| Minute after change | Start | Made | Removed | End |
| --- | --- | --- | --- | --- |
| 1 | 200 | +40 | −20 | **220** |
| 2 | 220 | +40 | ___ | ___ |
>
> What is the new steady level, and why did the level rise even though the tap did not change?

> [!check]- Answer & Why  
> Minute 2: remove 22, end at **238**. The new steady level is **400**, because 10% of 400 is 40, which matches production. The level rose because less was leaving each minute. **A rise in level does not prove that production rose.**

#### Step 5: The abstract rule

- Made > removed → level **rises**.
- Made < removed → level **falls**.
- Made = removed → level **holds steady**.

Let $s$ be the number made per minute, $k$ the fraction removed per minute, and $N$ the level. At the steady level:

$$
s = kN \quad\Rightarrow\quad N = \frac{s}{k}
$$

So raising $s$ raises the steady level, and raising $k$ lowers it.

---

### First-Principles Mechanism & Misconceptions

#### Why the level settles

Each molecule present has some chance of being destroyed. More molecules therefore mean more destruction events per minute (expected count = opportunities × rate). Removal climbs until it matches production.

"Removal" covers more than breakdown. When a cell divides, its molecules are shared between two daughters, so the amount **per cell** is diluted. For very long-lasting proteins in fast-growing bacteria, this dilution can be the main form of removal.

#### Two buckets in a row

mRNA has its own bucket. Its water level then helps set the tap of the protein bucket, because more mRNA copies give ribosomes more places to work.

Worked example, with made-up numbers:

| Step | Calculation | Result | Why |
| --- | --- | --- | --- |
| mRNA steady level | 2 made per min ÷ 0.2 | 10 mRNAs | $N = s/k$ |
| Protein tap | 10 mRNAs × 5 proteins each per min | 50 per min | Each mRNA is an opportunity |
| Protein steady level | 50 ÷ 0.05 | 1,000 proteins | $N = s/k$ again |

Now double only mRNA removal, from 0.2 to 0.4. The mRNA level falls to 5, the protein tap falls to 25 per minute, and the protein level heads to 500. Transcription (RNA making) never changed.

#### Control points from gene to protein

A **control point** is any step where changing a rate or a property changes how much **working** product the cell has.

```mermaid
flowchart TD
    G["Gene in DNA"] -->|"1. start transcription"| P["First RNA copy"]
    P -->|"2. cap, splice, add tail"| M["Finished mRNA in nucleus"]
    M -->|"3. export from nucleus"| C["mRNA in cytoplasm"]
    C -->|"4. remove mRNA"| X["mRNA gone"]
    C -->|"5. translate"| R["Protein chain"]
    R -->|"6. fold, modify, deliver"| A["Working protein in the right place"]
    A -->|"7. remove or dilute protein"| Y["Protein gone"]
```

This map is for a eukaryotic cell (one with a nucleus). Bacteria have no nucleus, so step 3 does not exist for them, their genes generally need no splicing, and translation can begin while the mRNA is still being made.

Steps 1 to 5 and 7 change **amounts**. Step 6 can change whether a protein **works**, or where it is, without changing how many copies exist.

> [!question] Checkpoint  
> A cell has plenty of a gene's mRNA but almost none of its protein. Name two control points that could explain this.

> [!check]- Answer & Why  
> **Translation (step 5)** could be slow, so the protein tap is weak. **Protein removal (step 7)** could be fast, so the protein leak is large. Slow transcription is a poor explanation, because the mRNA is plentiful.

#### Signal-responsive expression

A **signal** is a change inside or outside a cell that the cell can detect, such as heat, a nutrient, or a chemical message from another cell. **Signal-responsive expression** means the signal leads to a change at one or more control points:

**signal → cell detects it → a rate changes → level changes → cell behaves differently**

Example: when cells are heated above their normal temperature, they make much more of certain chaperones (proteins that help other proteins fold). This helps them cope with heat-damaged, misfolded proteins. How the cell detects the signal stays a closed box for now.

#### Misconception 1: "All of a cell's genes are expressed all the time"

> [!question] Predict  
> Insulin is a protein that certain pancreas cells, called beta cells, make in large amounts. Compare a beta cell with a skin cell from the same person. Which has the insulin **gene**? Which makes much insulin **protein**?

> [!check]- Answer & Why  
> **Refute:** both have the gene, but only the beta cell makes insulin in quantity. If every gene were always expressed, the two cells would be making the same set of proteins.
>
> **Repair:** the genome is a set of available instructions, and each cell uses a selection of them at a given time. Some genes, often called **housekeeping genes**, are expressed in nearly all cells because every cell needs their products, such as parts of ribosomes.

#### Misconception 2: "A gene is only ever fully on or fully off"

> [!question] Predict  
> *E. coli* bacteria have an enzyme that splits the sugar lactose. If they are grown on a different food, with no lactose, do they contain exactly zero copies of it?

> [!check]- Answer & Why  
> **Refute:** no. They typically contain a few copies per cell. With lactose as the only sugar offered, they contain thousands.
>
> **Repair:** think "low" and "high". How **often** RNA polymerase starts on a gene can take many values, and so can the later rates. A gene can therefore be expressed weakly, moderately, or strongly. Some genes in some cells are effectively silent, so "off" can be a useful shorthand, but it is not the only alternative to "fully on."

#### Where the bucket model breaks

- It predicts **direction** well, but not exact timing or amounts. Real rates can change over time, and molecules are made in irregular bursts.
- It assumes a fixed **fraction** is removed each minute. If the removal machinery is overloaded, that assumption fails.
- It leaves out **feedback**, where a product changes its own production or removal.
- If $s$ and $k$ **both rise**, the direction depends on which rose proportionally more. You need numbers.
- A **population average** can mislead. A half-high reading could mean every cell is at half level, or half the cells are high and half are low. Only single-cell measurements can tell these apart.

---

### Contrasting Cases

| Case | What changes | Does the protein **amount** change? | Verdict |
| --- | --- | --- | --- |
| Heated cells make more chaperone | Production of chaperone rises | Yes, up | Signal-responsive expression |
| *E. coli* given lactose makes more lactose-splitting enzyme | Production of enzyme rises | Yes, up | Signal-responsive expression, with a different signal |
| A phosphate group is added to an existing enzyme, switching it on | Enzyme shape and activity | No | **Non-example** of a level change; it is control of activity |

#### Sequence trace: changing "how much" versus changing "what"

The **coding strand** is the DNA strand that reads like the mRNA, with T in place of U. Here is a tiny invented gene.

Coding strand: `5'-ATG GCT AAA TGG TAA-3'`

| Codon (mRNA) | AUG | GCU | GUU | AAA | UGG | UAA |
| --- | --- | --- | --- | --- | --- | --- |
| Meaning | Met (start) | Ala | Val | Lys | Trp | stop |

The normal gene gives mRNA `AUG GCU AAA UGG UAA`, and so the protein **Met–Ala–Lys–Trp**.

| Mutation | Trace | Consequence |
| --- | --- | --- |
| **A:** a change in the promoter that makes polymerase start less often | Coding sequence is untouched: Met–Ala–Lys–Trp | Same protein, **less** of it |
| **B:** `GCT → GTT` in the coding region | `GCU → GUU`: Met–**Val**–Lys–Trp | **Different** protein; the transcription tap is unchanged |

Mutation B is a missense substitution (one amino acid swapped for another). Whether it harms function depends on what that swap does to folding, activity, or stability. The sequence alone, in this invented example, does not settle that.

---

### Exit Check (Unassisted Production)

Answer each one from memory before opening its key.

> [!question] 1. Mechanism recall  
> Production is constant and starts from zero. Why does the level stop rising?

> [!check]- Answer & Why  
> Removal depends on how much is present. As the level grows, more molecules are removed per minute, until removal equals production. Production has not stopped; the two flows are balanced.

> [!question] 2. Discrimination  
> For each change, say what happens to (i) mRNA level and (ii) protein level. Each starts at a steady level, and only the stated thing changes.
>
> - (a) Polymerase starts less often at the promoter.
> - (b) The mRNA is destroyed more slowly.
> - (c) Ribosomes start on the mRNA less often.
> - (d) Existing protein is switched off by an added chemical group.

> [!check]- Answer & Why
>
| Change | mRNA | Protein | Why |
| --- | --- | --- | --- |
| (a) | falls | falls | A weaker mRNA tap lowers the protein tap too |
| (b) | rises | rises | A smaller mRNA leak gives more templates |
| (c) | unchanged in this model | falls | The change is downstream of mRNA |
| (d) | unchanged | total unchanged, **working** amount falls | Activity changed, not the number of copies |

> [!question] 3. Novel transfer  
> After a hormone (a chemical message) reaches some cells, protein X rises from 400 to 1,200 copies per cell. Its mRNA stays at 20 copies. What could have changed? Design a test that separates your explanations.

> [!check]- Answer & Why  
> Either **translation** increased or **protein removal** decreased. (In the simple model, one threefold change in either would be enough, or two smaller changes could combine.)
>
> **Test:** treat cells with and without the hormone using a drug that blocks new protein synthesis, then measure how fast X disappears. With the tap shut, you are watching the leak alone.
>
> - X disappears by a **smaller fraction per minute** with hormone → removal decreased.
> - The fraction is the **same** in both → removal did not change, which points to increased translation.
>
> Compare the groups under otherwise identical conditions. The drug can have side effects, so a second method would strengthen the conclusion.

> [!question] 4. Spiral link: from the gene map to a consequence  
> Return to the invented gene `5'-ATG GCT AAA TGG TAA-3'`. A mutation changes `TGG` to `TGT`. UGU codes for Cys (cysteine). Translate the new gene, name the mutation type, and say whether it directly changes the promoter's transcription tap.

> [!check]- Answer & Why  
> mRNA: `AUG GCU AAA UGU UAA`, giving **Met–Ala–Lys–Cys**. It is a **missense** substitution. It does not directly change the promoter's tap, because the change is in the coding region. It changes **what** is made. It could still affect **how much** accumulates, for instance if the altered protein is less stable.

> [!question] 5. Spot the flaw  
> A student says: "When lactose appeared, the bacterium rewrote its gene so that it could make more enzyme." What is wrong?

> [!check]- Answer & Why  
> In this response the **DNA sequence stays the same**. The signal changes how much the existing gene is used. When the signal is removed, production falls again and the extra enzyme is gradually removed or diluted. A need for a product does not write a matching mutation into the DNA. Changing a **level** and changing a **sequence** are different events.

---

### Retention Anchors

**Primitives**

- **Expression level:** the amount of a gene's product present.
- **Steady level:** production equals removal; in the simple model, $N = s/k$.
- **Control point:** a step where regulation can change the amount or activity of a product.
- **Signal-responsive expression:** a detected change alters a rate, which alters a level.

**Causal edges**

- More synthesis → level rises.
- Faster removal, including dilution → level falls.
- mRNA level → protein production rate → protein level.
- Signal → rate change → level change → change in cell behavior.
- Promoter mutation can change **how much**; coding mutation can change **what**.

**Refuted misconceptions**

- ~~All genes are expressed all the time.~~ Cells use different selections of their genes.
- ~~A gene is only fully on or fully off.~~ Expression can take a range of levels.

**Next:** *The lac Operon I* opens the closed box for the lactose example and shows how that signal changes gene use.
