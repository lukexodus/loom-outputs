## Cells and the Copy-then-Split Cycle

### Advance Organizer

**Where you are.** You have built up from bonds to polymers (long chains of repeating units) to proteins. This unit places those molecules inside a **cell**, the smallest unit that can live and reproduce on its own terms.

**Refresher.** A protein is a folded chain of amino acids whose shape determines what it can bind and do, and an enzyme is a protein catalyst that speeds up a particular reaction. (Some catalysts are not proteins, but that does not matter here.)

**The problem this unit solves.** One cell becomes two, and both need working instructions. Where are the instructions kept, where are proteins built, and how does each new cell get what it needs?

Two terms to learn first:

- **DNA** is a very long polymer. The order of its building units stores the cell's instructions, including those for the order of amino acids in proteins. Its chemical structure comes later.
- A **cell membrane** is a thin, oily boundary around the cell. The hydrophobic effect holds it together.

> [!question] Entry Prediction  
> Write down your answers before reading on.
>
> 1. A bacterium has no nucleus (no wrapped compartment for DNA). Does it have DNA?
> 2. A cell splits into two. What must happen to its DNA **before** the split, and why?

> [!check]- Answer & Why
>
> 1. **Yes.** A nucleus is a *wrapper* around DNA. Lacking the wrapper does not mean lacking the contents.
> 2. The DNA must be **copied**. Splitting only shares out what is already there. Without a copy, at least one new cell would be missing instructions, so it could not make some of the proteins it needs.

---

### Concrete-to-Abstract Model

#### 1. Concrete: two real cells

Take *E. coli*, a bacterium that lives in your gut, and one of your own skin cells.

A **micrometre** (µm) is one thousandth of a millimetre.

|  | *E. coli* | Human skin cell |
| --- | --- | --- |
| Typical size | about 2 µm long | often 10–30 µm across |
| DNA | one main circular molecule | 46 separate long molecules (plus a little in mitochondria) |
| DNA length if stretched out | about 1.5 mm | about 2 metres in total |

Look at *E. coli*: 1.5 mm is 1,500 µm, and $1500 \div 2 = 750$. Its DNA is about 750 times longer than the cell, so it must be tightly folded to fit.

#### 2. Representational: side-by-side maps

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 760 410" role="img" aria-label="Side-by-side maps of an E. coli cell and a human cell (svg_diagram)" style="max-width:100%;height:auto;font-family:sans-serif">  
<title>Side-by-side maps of an E. coli cell and a human cell (svg_diagram)</title>  
<rect x="0" y="0" width="760" height="410" fill="`#ffffff`" />  
<g font-size="15" font-weight="bold" fill="`#111111`" text-anchor="middle">  
<text x="180" y="28">E. coli: prokaryote</text>  
<text x="560" y="24">Human body cell: eukaryote</text>  
</g>  
<rect x="50" y="115" width="260" height="130" rx="65" fill="`#eef6ee`" stroke="`#2f6b3a`" stroke-width="4" />  
<path d="M130 180 C140 145,175 155,170 180 S200 220,215 190 S200 145,232 165 M140 195 C160 220,190 165,175 155" fill="none" stroke="`#1f4e9a`" stroke-width="3" />  
<ellipse cx="560" cy="205" rx="160" ry="135" fill="`#fdf3e7`" stroke="`#8a5a1f`" stroke-width="3" />  
<circle cx="540" cy="195" r="64" fill="`#e8eefc`" stroke="`#333333`" stroke-width="2" />  
<circle cx="540" cy="195" r="58" fill="none" stroke="`#333333`" stroke-width="2" />  
<path d="M505 180 C520 150,545 210,565 170 M510 215 C535 190,550 245,575 210 M520 165 C540 150,560 160,570 190" fill="none" stroke="`#1f4e9a`" stroke-width="3" />  
<g fill="`#f6d5c8`" stroke="`#a0412d`" stroke-width="2">  
<ellipse cx="655" cy="240" rx="34" ry="18" />  
<ellipse cx="500" cy="300" rx="34" ry="18" />  
</g>  
<g fill="none" stroke="`#1f4e9a`" stroke-width="2">  
<circle cx="655" cy="240" r="7" />  
<circle cx="500" cy="300" r="7" />  
</g>  
<g fill="`#222222`">  
<circle cx="80" cy="170" r="4" /><circle cx="95" cy="205" r="4" /><circle cx="112" cy="140" r="4" /><circle cx="260" cy="145" r="4" /><circle cx="285" cy="180" r="4" /><circle cx="262" cy="215" r="4" /><circle cx="220" cy="230" r="4" /><circle cx="125" cy="228" r="4" /><circle cx="205" cy="132" r="4" />  
<circle cx="440" cy="170" r="4" /><circle cx="450" cy="245" r="4" /><circle cx="590" cy="290" r="4" /><circle cx="640" cy="175" r="4" /><circle cx="690" cy="200" r="4" /><circle cx="580" cy="100" r="4" /><circle cx="465" cy="120" r="4" /><circle cx="560" cy="318" r="4" />  
</g>  
<g stroke="`#555555`" stroke-width="1">  
<line x1="180" y1="82" x2="175" y2="155" />  
<line x1="85" y1="282" x2="95" y2="209" />  
<line x1="255" y1="282" x2="275" y2="200" />  
<line x1="180" y1="323" x2="180" y2="247" />  
<line x1="540" y1="52" x2="540" y2="131" />  
<line x1="425" y1="362" x2="450" y2="249" />  
<line x1="655" y1="362" x2="655" y2="258" />  
</g>  
<g font-size="13" fill="`#111111`" text-anchor="middle">  
<text x="180" y="75">Nucleoid: DNA, no wrapper</text>  
<text x="85" y="297">Ribosomes (dots)</text>  
<text x="255" y="297">Cytoplasm</text>  
<text x="180" y="338">Membrane (with wall outside)</text>  
<text x="540" y="46">Nucleus: DNA inside a double membrane</text>  
<text x="645" y="130">Cytoplasm</text>  
<text x="425" y="377">Ribosomes</text>  
<text x="648" y="377">Mitochondrion: own DNA</text>  
<text x="380" y="402" font-style="italic">Simplified and not to scale: the human cell is really much larger.</text>  
</g>  
</svg>

Read the maps using these terms:

- **Cytoplasm:** the watery, crowded interior inside the cell membrane. In cells with a nucleus, it means everything between the membrane and the nucleus.
- **Nucleus:** a compartment wrapped in a double membrane (the **nuclear envelope**) that holds most of a eukaryotic cell's DNA. The envelope has pores (gateways).
- **Nucleoid:** the region of a bacterium where the DNA sits, with no membrane around it.
- **Ribosome:** a molecular machine that joins amino acids into protein chains. Both kinds of cell have many.
- **Mitochondrion** (plural *mitochondria*): a membrane-wrapped compartment that helps release usable energy from food. It has its own small DNA and its own ribosomes.

#### 3. Two cell plans

| Question | **Prokaryote** (bacteria, and a group called archaea) | **Eukaryote** (animals, plants, fungi, and others) |
| --- | --- | --- |
| Nucleus? | No | Yes, in most cells |
| Where is the main DNA? | Nucleoid, within the cytoplasm | Nucleus |
| Where are proteins made? | Ribosomes in the cytoplasm | Ribosomes in the cytoplasm (and a few inside mitochondria) |
| How does the cell divide? | Usually **binary fission** (copy the DNA while growing, then pinch in two) | Body cells use **mitosis**, then split the cytoplasm |

In a eukaryote, DNA and most protein-building are in **separate places**. A later unit explains how the instructions get from one to the other.

#### 4. Why copying must come first

Pretend a cell's instructions are this string of placeholder symbols (not real DNA letters):

`K M K R M R`

| Plan | New cell 1 | New cell 2 | Result |
| --- | --- | --- | --- |
| Split without copying | `K M K` | `R M R` | Each is missing half |
| Copy, then split | `K M K R M R` | `K M K R M R` | Each is complete |

Real cells do not cut their instructions down the middle like this, but the accounting point holds: **two complete sets cannot come from one set unless a copy is made.**

The copying is enzyme work. Enzymes join small building units (monomers) into new DNA polymer by condensation, the bond-forming, water-releasing reaction you already know.

#### 5. The cell cycle

The **cell cycle** is the repeating series of stages from one division to the next. Call the amount of DNA in a newly formed cell's nucleus **1 unit**.

```mermaid
flowchart LR
    G1["G1: grow<br/>DNA = 1 unit"] --> S["S: copy DNA<br/>1 unit becomes 2"]
    S --> G2["G2: grow, check, prepare<br/>DNA = 2 units"]
    G2 --> M["M: mitosis, then<br/>cytoplasm splits"]
    M --> D["Two daughter cells<br/>DNA = 1 unit each"]
    D -->|divide again| G1
    D -->|stop dividing| G0["G0: working, not dividing"]
```

- **G1, S, and G2** together are called **interphase**. S stands for *synthesis*, meaning building new DNA.
- **Checkpoints** are control points that normally halt the cycle if something is wrong, such as unfinished copying.
- Each "daughter cell" is simply one of the two new cells. The word says nothing about sex.

#### 6. Mitosis: handing out the copies

**Mitosis** is the division of the nucleus. After S, each DNA molecule and its copy remain stuck together as a **joined pair**. The **spindle**, a set of fibres built from protein subunits, pulls each pair apart.

| Stage | What happens in a human cell | Why it matters |
| --- | --- | --- |
| Prophase | DNA packs tightly; the envelope then breaks down | Compact bundles tangle less, and the spindle can reach them |
| Metaphase | Joined pairs line up across the middle | Each partner is attached toward an opposite end |
| Anaphase | Partners separate and move apart | Each end receives one of every pair |
| Telophase | A new envelope forms around each group | Two nuclei now exist |

Then **cytokinesis** splits the cytoplasm, giving two cells.

**The invariant** (the thing that stays true each normal cycle):

$$
1 \text{ unit} \xrightarrow{\text{copy}} 2 \text{ units} \xrightarrow{\text{divide}} 1 \text{ unit} + 1 \text{ unit}
$$

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example A: map an unfamiliar cell

**Case.** A single cell about 2 µm long has a membrane, ribosomes, and DNA with no envelope around it.

| Step | Decision | Reason |
| --- | --- | --- |
| 1. Look for a nuclear envelope | None | This is the key visible difference between the two plans |
| 2. Classify | Prokaryote | Small size supports this, but size alone would not prove it |
| 3. Locate the DNA | Nucleoid, in the cytoplasm | No nucleus does not mean no DNA |
| 4. Locate protein-building | Ribosomes in the cytoplasm | Ribosomes do this job in both plans |
| 5. Predict division | Copy DNA, then binary fission | No mitotic spindle is used |

#### Faded example A

> [!question] Your turn  
> Baker's yeast is a single-celled organism. Each cell has a nucleus wrapped in an envelope.
>
> 1. Prokaryote or eukaryote? *(Why?)*
> 2. Where is its main DNA?
> 3. Where are most of its proteins made?
> 4. Does it share out nuclear DNA by binary fission or mitosis?

> [!check]- Answer & Why
>
> 1. **Eukaryote**, because it has a nucleus. Being single-celled does not make something a prokaryote.
> 2. In the **nucleus** (with a little in mitochondria).
> 3. On **ribosomes in the cytoplasm**.
> 4. **Mitosis**. Yeast is unlike human cells in that its nuclear envelope stays intact during mitosis, and baker's yeast divides by growing a small bud. The logic is the same: copy, then distribute.

#### Worked example B: follow 46 DNA molecules

| Point in the cycle | DNA molecules (counting each copy) | Cells | Reason |
| --- | --- | --- | --- |
| G1 | 46 | 1 | Starting state |
| After S | $46 \times 2 = 92$, held as 46 joined pairs | 1 | Every molecule is copied once |
| During G2 | 92 | 1 | No further copying |
| After mitosis and cytokinesis | $92 \div 2 = 46$ per cell | 2 | One partner from **every** pair goes to each side |

The last reason matters. Getting *any* 46 molecules is not enough, because a cell could receive two of one and none of another.

#### Faded example B

> [!question] Your turn  
> A fruit fly body cell has 8 DNA molecules in its nucleus during G1.
>
> 1. How many are there after S, and in how many joined pairs?
> 2. How many does each daughter cell get?
> 3. What rule ensures each daughter gets a complete set?

> [!check]- Answer & Why
>
> 1. $8 \times 2 = 16$, held as **8 joined pairs**, because each molecule is copied once.
> 2. **8**, since $16 \div 2 = 8$.
> 3. The two partners of **each** pair go to **opposite** daughters. The correct number alone would not guarantee the correct contents.

#### Faded example C: trace a copying slip

A **mutation** is a change in the DNA's sequence. Here, one copy of our toy string is made with an error:

- Copy 1: `K M K R M R`
- Copy 2: `K M K M M R`

> [!question] Predict the spread  
> Cell X receives Copy 1 and cell Y receives Copy 2. Each divides once more with no further errors or repair.
>
> 1. Which position changed?
> 2. How many of the four resulting cells carry the change, and what percentage is that?

> [!check]- Answer & Why
>
> 1. **Position 4**, where `R` became `M`.
> 2. **2 of 4, or 50%**: both cells descended from Y. Faithful copying reproduces whatever is there, including an earlier error. Cells descended from X never received it.
>
> **Limit of this toy model:** real cells catch and fix most copying errors. Real DNA also has a two-part structure, covered later, so a fresh error can need one more round of copying to become fixed in a cell line.

This trace tells you which cells **inherit** a change. It does not tell you what the change will **do** to them; that needs more information.

#### Misconception repair

**❌ "Bacteria have no DNA because they have no nucleus."**

✅ *E. coli* has about 1.5 mm of DNA in its nucleoid. "No nucleus" describes the **packaging**, not the contents. Without DNA, a bacterium would have no instructions to pass on when it divides.

**❌ "Mitosis gives each daughter cell only half the genetic information."**

✅ Each daughter gets half of the **copied** total, which is one complete set: $(1 \times 2) \div 2 = 1$. The idea goes wrong by picturing the split while forgetting the S stage. The cytoplasm is shared roughly equally in many cells, and the daughters can regrow it. (A different kind of division, used in making eggs and sperm, does reduce the DNA content. It is not mitosis.)

#### Where the simple model needs care

| Case | What breaks | What to say instead |
| --- | --- | --- |
| Bacteria | "All cells divide by mitosis" | Bacteria do not; most use binary fission. Fast-growing *E. coli* can even start a new round of DNA copying before the last division ends. |
| Mature human red blood cells | "All eukaryotic cells have a nucleus and DNA" | These lose their nucleus and mitochondria as they mature, so they have no DNA and cannot divide. New ones come from dividing cells in bone marrow. |
| Mitochondria | "All of a human cell's DNA is in the nucleus" | Mitochondria carry their own small DNA. They copy it and divide separately from mitosis. |

---

### Exit Check (Production & Transfer)

Close the sections above and answer in writing before opening any key. **Move on when all four answers, including the reasons, match.**

> [!question] 1. Rebuild the maps  
> Sketch an *E. coli* cell and a human cell from memory. Mark where DNA sits and where proteins are made. Then explain in two sentences why DNA must be copied before division.

> [!check]- Answer & Why
>
> - ***E. coli*:** DNA in the nucleoid with no envelope; proteins made on ribosomes in the cytoplasm.
> - **Human cell:** main DNA in the nucleus and a little in mitochondria; proteins made mainly on ribosomes in the cytoplasm, with a few made inside mitochondria.
> - **Why copy:** division produces two cells, and each needs a complete set of instructions. Splitting an uncopied set would leave at least one cell unable to make some necessary proteins.

> [!question] 2. Block the copying  
> A drug stops the enzymes that copy DNA. Predict its direct effect on (a) actively dividing skin cells and (b) mature red blood cells.

> [!check]- Answer & Why
>
> - **(a)** The cells stall in **S** with copying incomplete. Checkpoints normally stop them from entering mitosis, because dividing now would give incomplete sets.
> - **(b)** **No direct effect through this target.** Mature red cells have no DNA and do not copy any.
>
> The key step is asking whether the cell actually uses the process being blocked.

> [!question] 3. Break the machinery
>
> - **Drug A** binds the protein subunits of spindle fibres so that the spindle cannot form.
> - **Drug B** lets mitosis finish but blocks cytokinesis.
>
> For each, predict the number of cells and nuclei, and the DNA amount.

> [!check]- Answer & Why
>
> - **Drug A:** **one cell**, stalled in mitosis, with **2 units** of DNA and no two new nuclei. Copying already happened in S, but the joined pairs cannot be properly separated. The drug works by specific binding: occupying a protein's surface can stop it assembling. (Some cells eventually die or slip out of the stall abnormally.)
> - **Drug B:** **one cell with two nuclei**, each holding **1 unit**, for 2 units in total. Mitosis divides the nucleus; cytokinesis divides the cell. They are separate events.

> [!question] 4. New application: an antibiotic  
> A drug fits a pocket on bacterial ribosomes and stops them working. It does not fit the ribosomes in human cytoplasm. Predict the effect on *E. coli* and on human cells. Then suggest why some such drugs still cause side effects in people.

> [!check]- Answer & Why
>
> - ***E. coli*:** it cannot make new proteins, including enzymes needed to grow and copy DNA, so growth and division stall. Whether the bacteria die or merely stop depends on the particular drug.
> - **Human cytoplasm:** protein-building continues, because the drug's shape does not fit those ribosomes.
> - **Side effects:** **mitochondrial ribosomes resemble bacterial ones** in important ways, so some antibiotics also interfere with them.

---

### Retention Anchors

**Core primitives**

- **Prokaryote:** no nucleus; DNA in a nucleoid.
- **Eukaryote:** cell plan with a nucleus; most DNA is inside it.
- **Ribosome:** builds protein chains from amino acids.
- **Cell cycle:** G1 → S → G2 → M, then cytokinesis.
- **Mitosis:** shares already-copied DNA into two complete nuclear sets.

**Causal edges**

- Two cells need two complete sets → DNA is copied **before** division.
- Partners of every joined pair go to opposite ends → both daughters get a complete set.
- A copying change that is not repaired → it is passed to that cell's descendants.
- Ribosomes blocked → no new proteins → growth and division stall.

**Boundary conditions**

- Bacteria: binary fission, not mitosis.
- Mature human red blood cells: no nucleus and no DNA.
- Mitochondria: their own DNA and ribosomes.

**One-line recall:** *Copy once, share evenly, then split.*

**Next unit:** Chance as Proportion.
