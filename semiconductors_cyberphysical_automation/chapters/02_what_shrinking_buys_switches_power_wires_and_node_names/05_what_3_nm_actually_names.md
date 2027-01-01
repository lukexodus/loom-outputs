## What '3 nm' actually names

### Advance Organizer

You already know what shrinking is supposed to buy, and where it stopped delivering:

| Earlier idea | What it showed |
| --- | --- |
| Millimetres to nanometres | 1 mm is 1,000,000 nm. |
| The free lunch and why it ended | Leakage stopped voltage from falling much, so shrinking stopped giving easy speed within a fixed power budget. |
| Wires and memory don't keep up | Thinner wires resist more, and on-chip memory and analog circuits shrink less than logic. |

This unit adds one habit. **When you see a node name, ask for measurements.** A *node name* is the label a chipmaker gives a manufacturing generation, such as "5 nm" or "3 nm".

> [!question] Entry Prediction  
> Suppose "5 nm" and "3 nm" were real widths, and everything on a chip shrank in that proportion. What would a 100 mm² die shrink to?

> [!check]- Answer & Why  
> Each side scales by 3 ÷ 5 = 0.6. Area scales with the square, so 0.6 × 0.6 = 0.36, giving **36 mm²**.
>
> The arithmetic is right, but the starting assumption is wrong. Real chips shrink far less than this, as you will calculate below.

### Chunked Structure & Dual Coding

#### Chunk 1: A node name is a product label

A US "2×4" piece of lumber does not measure 2 by 4 inches. The finished board is about 1.5 by 3.5 inches. The name identifies a product, and a tape measure tells you its size.

<!-- tapestry-visual:start id=ch02.it05.v1 -->
![A board sold as 2 by 4 measures 1.5 by 3.5 inches. Beside it, a chip sold as 3 nm has repeating gate spacing of about 48 nm and wire spacing of about 24 nm.](Attachments/ch02_it05_v1.jpg)
*The name picks out a product. The ruler tells you the size.*
<!-- tapestry-visual:end id=ch02.it05.v1 -->

**What carries over:** the number in the name is not what the ruler reads.

**Where the comparison breaks:**

- A 2×4 has a published standard size. Chipmakers have no shared definition of what numbers make a 3 nm node. [wikiwand](https://wikiwand.com/en/3_nanometer)
- The board is somewhat *smaller* than its name. The chip's repeating spacings are many times *larger* than its name.

In commercial use, "3 nm" mainly serves as a marketing term for a newer, improved generation. It does not mean the transistors are 3 nm across. [Wikipedia](https://www.wikipedia.org/wiki/3nm)

#### Chunk 2: Two spacings you can ask for

**Pitch** is the distance from one feature to the next identical one, measured centre to centre. It covers one width plus one gap.

- **Gate pitch:** from one transistor gate to the next, with room for an electrical contact between them.
- **Metal pitch:** from one metal wire to the next, usually quoted for the most tightly packed wiring layer.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 320" role="img" style="max-width:100%;height:auto">   
<title>Gate pitch and metal pitch (svg_diagram)</title>   
<g fill="currentColor" font-family="sans-serif" font-size="14">   
<rect x="100" y="60" width="24" height="190" opacity="0.6" />   
<rect x="196" y="60" width="24" height="190" opacity="0.6" />   
<rect x="292" y="60" width="24" height="190" opacity="0.6" />   
<rect x="388" y="60" width="24" height="190" opacity="0.6" />   
<rect x="70" y="82" width="370" height="16" opacity="0.2" />   
<rect x="70" y="130" width="370" height="16" opacity="0.2" />   
<rect x="70" y="178" width="370" height="16" opacity="0.2" />   
<rect x="70" y="226" width="370" height="16" opacity="0.2" />   
<path d="M112 46H208M112 40V58M208 40V58" stroke="currentColor" stroke-width="2" fill="none" />   
<text x="160" y="30" text-anchor="middle">gate pitch 48 nm</text>   
<path d="M456 90H456V138M448 90H464M448 138H464" stroke="currentColor" stroke-width="2" fill="none" />   
<text x="470" y="110">metal pitch</text>   
<text x="470" y="128">24 nm</text>   
<rect x="208" y="138" width="96" height="48" fill="none" stroke="currentColor" stroke-width="2" stroke-dasharray="6 4" />   
<text x="256" y="167" text-anchor="middle">48 × 24</text>   
<rect x="112" y="262" width="6" height="16" />   
<text x="126" y="275">this sliver is 3 nm wide at the same scale</text>   
<text x="70" y="305">Upright bars: gates. Flat strips: metal wires.</text>   
</g>   
</svg>

This is a simplified top view. The values are for the "3 nm" entry in the International Roadmap for Devices and Systems (IRDS), an industry planning forecast rather than a measurement of one product. At 48 nm per step, about 20,000 gate pitches fit across 1 mm.

#### Worked Example 1: Check the label against the spacings

The IRDS figures are 51 nm gate pitch and 30 nm metal pitch for "5 nm", and 48 nm and 24 nm for "3 nm". [Wikipedia](https://www.wikipedia.org/wiki/2_nm)

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. What the names suggest | (3 ÷ 5)² = 0.36 of the area | States the naive expectation so you can test it. |
| 2. Change in each spacing | 48 ÷ 51 = 0.94; 24 ÷ 30 = 0.80 | The two directions shrink by different amounts. |
| 3. Change in the pitch rectangle | (48 × 24) ÷ (51 × 30) = 1152 ÷ 1530 = 0.75 | Both directions together set the area. |
| 4. Turn area into packing | 1 ÷ 0.75 = about 1.33× | Less area per item means more items per mm². |

The names suggest about 2.8 times the packing (1 ÷ 0.36). The spacings suggest about 1.33 times.

The pitch rectangle is only a **first check**. Changes in how each circuit is laid out can also save area, so you still need the measured density.

#### Chunk 3: Density depends on the kind of circuit

**Transistor density** is the number of transistors divided by the area they occupy, often given in millions per mm². One chip contains several kinds of circuit, and each packs differently.

TSMC, a large Taiwanese chip manufacturer, compared its "3 nm" version called N3E with its "5 nm" generation, N5. These are the company's own figures:

- Logic was about 1.6 times as dense, and analog circuits about 1.1 times. [fuse.wikichip.org](https://fuse.wikichip.org/?p=7048)
- SRAM (the common form of on-chip memory) had a cell of 0.021 µm², the same size as on N5. A *cell* is the small circuit that stores one bit. [anandtech](https://www.anandtech.com/show/18833)

#### Worked Example 2: How much does a whole die shrink?

Take a 100 mm² die on the old node: 50 mm² logic, 30 mm² SRAM and 20 mm² analog. This mix is an assumption chosen for the example.

| Circuit | Old area | Density factor | New area = old ÷ factor |
| --- | --- | --- | --- |
| Logic | 50 mm² | 1.6 | 31.3 mm² |
| SRAM | 30 mm² | 1.0 | 30.0 mm² |
| Analog | 20 mm² | 1.1 | 18.2 mm² |
| **Whole die** | **100 mm²** | **100 ÷ 79.5 = 1.26** | **79.5 mm²** |

**Why add areas?** Each block shrinks separately, and the die is the sum of the blocks. Simply averaging the factors by these old-area shares gives 1.32, which overstates the gain.

#### Worked Example 3: Smaller die, so cheaper?

Use cost per good die = wafer price ÷ (gross dies × die yield). The wafer prices below are **made up**. Both nodes are given the same defect density, D = 0.1 per cm².

| Step | Old node | New node | Why |
| --- | --- | --- | --- |
| Die area | 100 mm² | 79.5 mm² | From Example 2 |
| Gross dies per wafer (given) | 640 | 815 | Smaller dies fit more often |
| Die yield, e^(−area × D) | 0.905 | 0.924 | Smaller targets catch fewer defects |
| Good dies | 579 | 753 | Gross dies × yield |
| Wafer price | $10,000 | $16,000 | New process assumed pricier |
| **Cost per good die** | **$17.27** | **$21.25** | Price ÷ good dies |

The die is smaller and yields better, yet costs about **23% more**. A young process usually has a higher D as well, which would widen the gap until yield learning brings it down.

#### Faded Example: Your turn

> [!question] Fill in the missing steps  
> A memory-heavy die of 100 mm² has 20 mm² logic, 70 mm² SRAM and 10 mm² analog. Use the factors 1.6, 1.0 and 1.1.
>
> 1. New logic area = 20 ÷ 1.6 = 12.5 mm²
> 2. New SRAM area = ______
> 3. New analog area = ______
> 4. New die area and whole-die density factor = ______
>
> Then return to Worked Example 3. What new wafer price would make the two cost per good die figures equal?

> [!check]- Answer & Why  
> SRAM: 70 ÷ 1.0 = **70 mm²**. Analog: 10 ÷ 1.1 = **9.1 mm²**. Total: 12.5 + 70 + 9.1 = **91.6 mm²**, a factor of only **1.09**. Most of the die is the part that did not shrink.
>
> Break-even price: price ÷ 753 = $17.27, so price = $17.27 × 753 ≈ **$13,000**. That is 1.3 times the old wafer price. Above it, this example's new die costs more. This price applies to the 79.5 mm² die from Example 3, not the memory-heavy die, which would need a lower price to break even.

### Discriminative Contrast

| Confusable pair | First | Second |
| --- | --- | --- |
| Node name vs measured spacing | "3 nm": a generation label | 48 nm gate pitch: a distance |
| Pitch vs width | Pitch: width **plus** gap | Width: the feature alone |
| Logic density vs whole-die density | 1.6× for logic blocks | 1.26× for the mixed die above |
| Denser vs faster | Density: how tightly circuits pack | Speed: how quickly signals switch and travel |
| Smaller vs cheaper | Smaller: less area per die | Cheaper: lower cost per good die |

**"A smaller number means proportionally faster."** A label gives you none of the quantities in switching delay (C × V ÷ I), and nothing about wire RC delay. A newer node may well be faster, but going from "5" to "3" does not tell you by how much.

**Comparing two companies.** Real products need not match the roadmap: TSMC's first "3 nm" process was reported at 45 nm gate pitch, not the IRDS 48 nm. Compare measurements for the same kind of circuit, not names. [Wikipedia](https://www.wikipedia.org/wiki/3nm)

Four questions to put to any node claim:

1. **Which spacings?** Gate pitch and metal pitch.
2. **What density?** Measured or claimed, and by whom.
3. **Which circuit?** Logic, SRAM, analog, or a stated mix.
4. **Compared with what?** A named earlier process.

### Exit Check (Retrieval & Discrimination)

> [!question] 1. Correct the sentence  
> "Our 3 nm chip has transistors 3 nm wide, so they are tiny." Rewrite it accurately and name two spacings you would request.

> [!check]- Answer & Why  
> "Our chip is made on a generation the manufacturer calls 3 nm." Ask for **gate pitch** and **metal pitch**. The name is a product label, while pitches are distances you can compare.

> [!question] 2. Which is denser?  
> Company A sells a "4 nm" process. Company B sells a "3 nm" process. Which packs logic more tightly?

> [!check]- Answer & Why  
> **You cannot tell from the names.** Each company chooses its own labels. You need logic density for both, counted the same way, with pitches as a supporting check. B might be denser, but the labels do not establish it.

> [!question] 3. Audit the roadmap claim  
> "Logic density rises 1.6×, so our die will be 37.5% smaller." The old die is 40% logic, 40% SRAM and 20% analog by area. Using factors of 1.6, 1.0 and 1.1, what is the shrink?

> [!check]- Answer & Why  
> Per 100 mm²: 40 ÷ 1.6 + 40 ÷ 1.0 + 20 ÷ 1.1 = 25 + 40 + 18.2 = **83.2 mm²**. The die is about **17% smaller**, not 37.5%. The claim applied a logic-only figure to the whole die.

> [!question] 4. Spot the missing information  
> An investment pitch says, "The die shrinks 25%, so each chip will cost 25% less." What must you know before accepting it?

> [!check]- Answer & Why  
> You need the **old and new wafer prices**, **gross dies** for both sizes and **die yield** for both, which depends on each process's defect density. Area affects dies per wafer and yield, but it does not set the wafer price.

### Retention Anchors

- **Node name = label, not ruler.**
- **Pitch = width + gap.**
- **Density needs a circuit type.** Logic, SRAM and analog differ.
- **Die shrink = add the new block areas.**
- **Smaller ≠ cheaper** until you check wafer price and yield.
- **Ask:** which spacings, what density, which circuit, compared with what?
