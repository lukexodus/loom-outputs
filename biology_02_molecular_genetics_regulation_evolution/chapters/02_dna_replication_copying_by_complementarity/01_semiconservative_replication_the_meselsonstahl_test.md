## Semiconservative Replication: The Meselson–Stahl Test

### Advance Organizer

**Where this fits:** You know that DNA carries hereditary information and that a cell passes it on when it divides. This unit asks: **when one DNA double helix becomes two, where do the old strands go?**

Three refreshers:

- **Testing models:** A useful test is one where rival explanations predict *different* observations, with controls showing what each observation looks like.
- **Double helix:** Two antiparallel strands (their 5′→3′ orientations point opposite ways) are held together by hydrogen bonds between partner bases, A with T and G with C.
- **Genes and chromosomes:** A chromosome carries a very long DNA molecule, and genes are regions along it.

**Plan:** copy a short sequence by hand, color old and new strands, predict what three rival models would show, then let the data eliminate models.

> [!question] Entry Prediction  
> Both strands of a bacterium's DNA are painted **orange**. It copies its DNA once, using only **blue** raw material, then divides. What do the two daughter double helices look like?
>
> - **A.** One is all orange and the other is all blue.
> - **B.** Each has one orange strand and one blue strand.
> - **C.** Every strand in both is a patchwork of orange and blue pieces.
>
> Choose one, and write down your reason.

> [!check]- Answer & Why  
> **B** is what happens, but logic about base pairing alone cannot prove it. A, B, and C could each end with the correct base sequence. They differ only in **where the old material ends up**, so we need a way to see old and new material. That is what the experiment below provides.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Copy a real sequence

Here is a short double helix. Call its strands **Old-1** and **Old-2**.

```text
Old-1   5'- A T G C C G T A -3'
| | | | | | | |
Old-2   3'- T A C G G C A T -5'
```

Separate the strands. Then build a partner on each one, following the pairing rules.

```text
Daughter A
Old-1   5'- A T G C C G T A -3'
New     3'- T A C G G C A T -5'

Daughter B
New     5'- A T G C C G T A -3'
Old-2   3'- T A C G G C A T -5'
```

**Why each move works:**

1. Hydrogen bonds are weak, so the two strands can come apart while each strand's covalent backbone stays intact.
2. Each exposed base accepts only its complementary partner, so the old strand dictates the new sequence.
3. Both daughters therefore read the same as the parent.

This is **template-directed copying**. A **template** is an existing strand whose base order determines the base order of a new strand. The new strand is the template's complement, not a duplicate of it.

> [!question] Faded Example: finish the copy  
> Parent: `5'-GGATCA-3'` paired with `3'-CCTAGT-5'`.
>
> 1. Write both daughter double helices and mark each strand old or new.
> 2. Copy both daughters once more. How many of the four resulting double helices contain a strand from the *original* parent?

> [!check]- Answer & Why
>
> 1. Daughter A: old `5'-GGATCA-3'` + new `3'-CCTAGT-5'`. Daughter B: new `5'-GGATCA-3'` + old `3'-CCTAGT-5'`.
> 2. **Two of the four.** There are only two original strands. Each serves as a template again and stays inside one double helix. The other two double helices are built from first-round and second-round strands.
>
> This trace assumed that old strands separate and each pairs with a new one. Next, we treat that assumption as only one of three models.

#### Step 2: Three rival models

| Model | Rule for sharing out old DNA |
| --- | --- |
| **Conservative** | The two old strands serve as templates, then rejoin each other. The two new strands pair together. |
| **Semiconservative** ("half-kept") | Each daughter double helix gets one old strand and one new strand. |
| **Dispersive** | Old DNA is broken into pieces and spread among all daughter strands, mixed with new pieces. |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 285" width="100%" role="img">  
<title>One round of copying under three models (svg_diagram)</title>  
<rect x="0" y="0" width="660" height="285" fill="`#ffffff`" />  
<g font-family="sans-serif" font-size="14" fill="`#111111`" text-anchor="middle">  
<text x="330" y="20" font-weight="bold">One round of copying under three models (svg_diagram)</text>  
<text x="330" y="44">Generation 0: parent</text>  
<text x="115" y="106" font-weight="bold">Conservative</text>  
<text x="330" y="106" font-weight="bold">Semiconservative</text>  
<text x="545" y="106" font-weight="bold">Dispersive</text>  
<text x="115" y="225">1 all old, 1 all new</text>  
<text x="330" y="225">both half old, half new</text>  
<text x="545" y="225">both patchwork</text>  
<text x="240" y="264">old</text>  
<text x="420" y="264">new</text>  
</g>  
<g stroke="`#d55e00`" stroke-width="6" fill="none">  
<path d="M270 58H390 M270 72H390" />  
<path d="M55 130H175 M55 144H175" />  
<path d="M270 130H390" />  
<path d="M270 190H390" />  
<path d="M485 130H515 M545 130H575 M515 144H545 M575 144H605" />  
<path d="M515 176H545 M575 176H605 M485 190H515 M545 190H575" />  
<path d="M160 260H215" />  
</g>  
<g stroke="`#0072b2`" stroke-width="6" stroke-dasharray="9 4" fill="none">  
<path d="M55 176H175 M55 190H175" />  
<path d="M270 144H390" />  
<path d="M270 176H390" />  
<path d="M515 130H545 M575 130H605 M485 144H515 M545 144H575" />  
<path d="M485 176H515 M545 176H575 M515 190H545 M575 190H605" />  
<path d="M340 260H395" />  
</g>  
</svg>

#### Step 3: Make old and new visible

Real DNA has no paint, so Matthew Meselson and Franklin Stahl used mass.

- An **isotope** is a version of an element with a different mass. Ordinary nitrogen is $^{14}$N. The heavier $^{15}$N is not radioactive and behaves almost the same chemically.
- DNA bases contain nitrogen. Cells grown with only $^{15}$N build **heavy** DNA.
- **Density** is mass per unit volume.
- A **centrifuge** spins tubes very fast. Spinning a cesium chloride (a dense salt) solution for many hours creates a **density gradient**: the liquid is denser toward the bottom.
- DNA drifts until it reaches the level matching its own density, then collects there as a visible **band**.

**Density labeling** means giving old strands a density tag, then tracking where that tag goes.

**How big is the tag?** An A–T pair has 7 nitrogen atoms and a G–C pair has 8. Each $^{15}$N adds about 1 mass unit, and a base pair weighs about 650 mass units:

$$
\frac{7.5}{650}\approx 0.012 = 1.2\%
$$

The difference is small, but the gradient can separate it.

**The procedure:**

1. Grow the bacterium *E. coli* in $^{15}$N for many generations, so essentially all its DNA is heavy. A **generation** here is one round of doubling.
2. Abruptly switch to a large excess of $^{14}$N. Every strand made from now on is light.
3. Take samples over time, extract the DNA, and spin it.

We write **HH** for two heavy strands, **HL** for one of each (a **hybrid**, with intermediate density), and **LL** for two light strands.

#### Step 4: Worked Example (semiconservative, generations 0–2)

The letters O1 and O2 are the original strands. Letters A–F are new strands.

```mermaid
flowchart TD
    P["Gen 0 — O1 : O2 (HH)"]
    P --> D1["Gen 1 — O1 : A (HL)"]
    P --> D2["Gen 1 — O2 : B (HL)"]
    D1 --> G1["Gen 2 — O1 : C (HL)"]
    D1 --> G2["Gen 2 — A : D (LL)"]
    D2 --> G3["Gen 2 — O2 : E (HL)"]
    D2 --> G4["Gen 2 — B : F (LL)"]
```

| Generation | Reasoning | Molecules | Bands |
| --- | --- | --- | --- |
| 0 | All nitrogen is $^{15}$N. | 1 HH | all heavy |
| 1 | O1 and O2 each receive a light partner. | 2 HL | all intermediate |
| 2 | All 4 strands are templates. The 2 heavy ones make HL, and the 2 light ones make LL. | 2 HL, 2 LL | ½ intermediate, ½ light |

**The method:** list the strands, give each a new light partner, classify each pair, then count. A band's position tells you the **type** of molecule. Its thickness tells you the **share** of DNA of that type.

> [!question] Faded Example 1: semiconservative, generation 3  
> Start from 2 HL and 2 LL. How many molecules of each type are there after one more round, and what are the band shares?

> [!check]- Answer & Why  
> The 4 molecules contain 2 H strands and 6 L strands. Each gets a light partner, giving **2 HL and 6 LL**. The shares are ¼ intermediate and ¾ light. The number of hybrids stays at 2 because there are only 2 original heavy strands, while the total number of molecules keeps doubling.

> [!question] Faded Example 2: conservative, generations 1–3  
> Rule: the original HH stays together, and every newly made molecule is LL. Generation 1 is 1 HH and 1 LL. Fill in generations 2 and 3.

> [!check]- Answer & Why  
> Generation 2 is **1 HH and 3 LL** (¼ heavy, ¾ light). Generation 3 is **1 HH and 7 LL** (⅛ heavy, ⅞ light). No intermediate band can ever appear, because this model never puts a heavy strand and a light strand in the same molecule.

> [!question] Faded Example 3: dispersive, generations 1–3  
> Old material is spread evenly over all molecules. At generation 1, every molecule is ½ heavy material. What are generations 2 and 3? How many bands does each show?

> [!check]- Answer & Why  
> Every molecule is **¼ heavy** at generation 2 and **⅛ heavy** at generation 3. Each generation shows **one band**, which creeps toward the light position. All molecules have the same mix, so they all stop at the same level.

#### Step 5: Compare with the data

Commit to your three sets of predictions before reading the figure.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 270" width="100%" role="img">  
<title>Schematic of the observed band pattern (svg_diagram)</title>  
<rect x="0" y="0" width="660" height="270" fill="`#ffffff`" />  
<g font-family="sans-serif" font-size="14" fill="`#111111`">  
<text x="330" y="22" text-anchor="middle" font-weight="bold">Schematic of the observed bands (svg_diagram)</text>  
<text x="20" y="82">Light (LL)</text>  
<text x="20" y="137">Intermediate</text>  
<text x="20" y="192">Heavy (HH)</text>  
<text x="210" y="240" text-anchor="middle">Gen 0</text>  
<text x="330" y="240" text-anchor="middle">Gen 1</text>  
<text x="450" y="240" text-anchor="middle">Gen 2</text>  
<text x="570" y="240" text-anchor="middle">Gen 3</text>  
<text x="330" y="262" text-anchor="middle">Thicker band = larger share of the DNA. Denser is lower.</text>  
</g>  
<g fill="none" stroke="`#555555`" stroke-width="2">  
<path d="M175 45V210Q210 230 245 210V45" />  
<path d="M295 45V210Q330 230 365 210V45" />  
<path d="M415 45V210Q450 230 485 210V45" />  
<path d="M535 45V210Q570 230 605 210V45" />  
</g>  
<g fill="`#222222`">  
<rect x="180" y="179" width="60" height="16" />  
<rect x="300" y="124" width="60" height="16" />  
<rect x="420" y="128" width="60" height="8" />  
<rect x="420" y="73" width="60" height="8" />  
<rect x="540" y="130" width="60" height="4" />  
<rect x="540" y="71" width="60" height="12" />  
</g>  
</svg>

In the real experiment, samples included about 1.0 and 1.9 generations. At about 1.9, the intermediate and light bands held roughly equal amounts of DNA.

| Observation | Conservative predicted | Semiconservative predicted | Dispersive predicted |
| --- | --- | --- | --- |
| Gen 1: one intermediate band | two bands ✗ | ✓ | ✓ |
| Gen 2: intermediate + light | heavy + light ✗ | ✓ | one band, ¼ heavy ✗ |

Generation 1 removes the conservative model. Generation 2 removes the dispersive model.

> [!question] A second, independent test  
> Heating separates the two strands (**melting**). Take the generation-1 hybrid DNA, melt it, and spin the single strands. What do the semiconservative and dispersive models each predict?

> [!check]- Answer & Why
>
> - **Semiconservative:** two bands, one of all-heavy strands and one of all-light strands.
> - **Dispersive:** one intermediate band, because every strand is a mixture.
>
> The experiment found **two components**, one containing $^{15}$N and one containing $^{14}$N. Single strands settle at different levels from double helices, so they must be compared with melted all-heavy and all-light reference DNA. The 1958 paper cautiously called these components "subunits". Later work supported identifying them as the two single strands.

---

### First-Principles Mechanism & Misconceptions

#### Why the result comes out this way

The causal chain has four links:

1. Weak hydrogen bonds let the two strands separate.
2. Each separated strand presents a sequence of bases that selects complementary partners.
3. Covalent bonds hold each old strand, and its $^{15}$N, together.
4. So each old strand ends up intact inside one daughter double helix.

Base pairing explains how **sequence** can be copied. The experiment shows how **strands** are distributed.

#### The abstract invariant

Start with one HH double helix and copy it for $n$ rounds with light material. There are $2^n$ double helices and $2^{n+1}$ strands, and 2 of those strands are original. So for $n\ge 1$:

$$
\text{hybrid share}=\frac{2}{2^n},\qquad \text{light share}=1-\frac{2}{2^n}
$$

The overall fraction of heavy material is

$$
\frac{2}{2^{n+1}}=\frac{1}{2^n}
$$

This **average** is the same in all three models. What separates them is how the heavy material is **distributed among molecules**.

#### Misconception 1: "Each daughter gets an entirely old or an entirely new double helix"

> [!question] Predict  
> If this were true, what would you see at generation 1?

> [!check]- Answer & Why  
> **Predict:** two bands, one HH and one LL.
>
> **Refute:** there was a single intermediate band, and no band at the heavy or light position.
>
> **Repair:** what is kept intact is the **strand**, not the double helix. After one round, every double helix is half old and half new. In later rounds some double helices are entirely new (LL), but none is entirely original (HH).

#### Misconception 2: "After two rounds, the original strands have disappeared"

> [!question] Predict  
> Out of the four double helices at generation 2, how many hold an original strand? What about out of the 1,024 at generation 10?

> [!check]- Answer & Why  
> **Predict correctly:** 2 of 4, and 2 of 1,024.
>
> **Refute:** if the original strands were gone, no intermediate band could remain at generation 2. The data show about half the DNA still there.
>
> **Repair:** old strands are **diluted, not destroyed**. A band too faint to see does not mean the strands no longer exist.

#### Boundary conditions

- **What it shows:** how strands are shared out. It does **not** show which enzymes do the copying or how they work.
- **Organism:** this experiment tested *E. coli*. Claims about other organisms need their own evidence.
- **Fragments:** extraction broke the long DNA into pieces. Each band reports on double-stranded fragments, not whole chromosomes.
- **Ideal counts:** exact fractions assume every molecule is copied once per round, all in step, with no old DNA broken down or swapped between molecules. Real cultures only approximate this.
- **Dispersive prediction:** a single sharp band assumes the old and new pieces are small and evenly mixed.

---

### Contrasting Cases

**Case A** is Meselson and Stahl's test above.

**Case B** is a different organism with a different label. Taylor, Woods, and Hughes (1957) studied root cells of the broad bean. They supplied radioactive thymidine, a building block that goes into DNA, and detected it with photographic film. A replicated chromosome consists of two joined copies called **sister chromatids**, each containing one double helix.

> [!question] Case B  
> Cells copy their DNA once in radioactive material, then once more in non-radioactive material. After the second copying, what label pattern should the two sister chromatids show under semiconservative replication?

> [!check]- Answer & Why  
> **One chromatid labeled and one unlabeled.** After the first round, each double helix has one labeled strand. When its strands separate again, the labeled strand goes into one chromatid. The other chromatid is built from the unlabeled strand. This is what was largely observed, apart from occasional segments swapped between sisters.

**Non-example:** mix equal amounts of HH and LL DNA fragments, melt them, then cool slowly so that strands pair again (**re-annealing**). No new strand is made.

> [!question] The deceptive hybrid  
> Assume each heavy strand is equally likely to find a heavy or a light complementary partner, and likewise for each light strand. What shares of HH, HL, and LL appear? Has replication occurred?

> [!check]- Answer & Why  
> Choosing strand types at random, HH has probability $\tfrac12\times\tfrac12=\tfrac14$, and so does LL. HL can arise in two ways, giving $\tfrac14+\tfrac14=\tfrac12$. The ratio is **1 : 2 : 1**.
>
> A hybrid band appears with **no replication**. A hybrid shows only that a heavy and a light strand are paired. In the replication experiment, the meaning comes from the whole design: living cells, a timed switch, and the pattern across generations.

| Feature | Case A | Case B | Non-example |
| --- | --- | --- | --- |
| New strands made? | yes | yes | **no** |
| Label | heavy nitrogen | radioactive thymidine | heavy nitrogen |
| Readout | density bands | film spots on chromatids | density bands |
| Supports semiconservative copying? | yes | yes | no test of it |

---

### Exit Check (Unassisted Production)

Answer on paper without scrolling up, then open each key.

> [!question] 1. Mechanism recall  
> A strand reads `5'-TCAGGT-3'`. Write its partner with end labels. Then explain (a) why this strand can specify its partner and (b) why its $^{15}$N stays with it during copying.

> [!check]- Answer & Why  
> Partner: `3'-AGTCCA-5'`.
>
> (a) Each base pairs specifically (A–T, G–C), so the order of the template fixes the order of the partner. (b) The nitrogen is covalently built into the strand's bases. Copying separates weak hydrogen bonds between strands but leaves the old strand intact.

> [!question] 2. Full production  
> Draw a table of band positions **and shares** for generations 0, 1, 2, and 3 under all three models. Start with all HH and switch to $^{14}$N at generation 0.

> [!check]- Answer & Why
>
| Gen | Conservative | Semiconservative | Dispersive (one band) |
| --- | --- | --- | --- |
| 0 | all HH | all HH | fully heavy |
| 1 | ½ HH, ½ LL | all HL | ½ heavy |
| 2 | ¼ HH, ¾ LL | ½ HL, ½ LL | ¼ heavy |
| 3 | ⅛ HH, ⅞ LL | ¼ HL, ¾ LL | ⅛ heavy |
>
> Conservative keeps one molecule intact, semiconservative keeps two strands intact, and dispersive spreads old material across every molecule.

> [!question] 3. Discrimination  
> A student says, "The single intermediate band at generation 1 proves semiconservative replication." Evaluate this claim.

> [!check]- Answer & Why  
> It is **too strong**. That band rules out the conservative model, but the dispersive model predicts it too. You need generation 2 (two bands rather than one shifted band) or the melting test (two kinds of strand rather than one mixed kind).

> [!question] 4. Choosing a measurement  
> A new instrument reports only the average fraction of $^{15}$N in *all* the DNA in a sample. Can it distinguish the three models?

> [!check]- Answer & Why  
> **No.** All three models predict an average of $1/2^n$, because none creates or destroys the original heavy material. You need a method that sorts molecules or strands, so that the distribution is visible.

> [!question] 5. Novel transfer  
> Start with HH DNA. Copy it **twice in $^{14}$N**, then **once in $^{15}$N**. Predict the bands and shares under semiconservative replication.

> [!check]- Answer & Why  
> After two light rounds there are 2 HL and 2 LL, containing **2 H strands and 6 L strands**. In the heavy round, every new strand is H. The 2 H templates give HH, and the 6 L templates give HL.
>
> Result: **¼ heavy and ¾ intermediate, with no light band.** Every molecule must contain the newly made heavy strand.

> [!question] 6. Spiral link: testing models and tracking heredity  
> (a) What was deliberately changed in this experiment, and why are all-heavy and all-light samples needed? (b) How does this use of labels resemble, and differ from, using labels to identify the genetic material?

> [!check]- Answer & Why  
> (a) The **manipulated variable** was the nitrogen isotope supplied, switched at a known time. Samples then followed the effect over generations. The all-heavy and all-light samples are **references** that show where known kinds of DNA band, so that unknown bands can be interpreted.
>
> (b) Both follow tagged material to choose between explanations. Labeling in the genetic-material experiments asked **which kind of molecule** carries hereditary information, for example DNA versus protein. Here the molecule is already known to be DNA, and the label asks **which strands are old and which are new**.

---

### Retention Anchors

**Lean primitives**

- **Template:** an old strand that dictates its partner's sequence.
- **Semiconservative:** each daughter double helix has one old and one new strand.
- **Density label:** a mass tag that separates DNA by old and new content.
- **Band position** shows the type of molecule, and **band thickness** shows its share.

**Causal edges**

- Complementary pairing → sequence can be copied from each strand.
- Old strand stays covalently intact → its label stays in one daughter double helix.
- Switch from $^{15}$N to $^{14}$N → gen 1 all hybrid → gen 2 half hybrid, half light.
- Gen 1 rejects conservative → gen 2 rejects dispersive.

**Refuted misconceptions**

- ✗ "A daughter helix is all old or all new." At generation 1, every one is half and half.
- ✗ "Original strands vanish after two rounds." They persist and are diluted.
- ✗ "Any hybrid band proves replication." Re-annealing can make hybrids without copying.

**Next:** you now know *where old strands go*. The next unit asks what rules the copying enzyme must follow to build the new ones.
